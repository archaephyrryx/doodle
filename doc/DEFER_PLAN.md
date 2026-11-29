# Plan: deferred parsing (`Defer` / `Force`)

Status: design draft. Nothing is implemented.

Convention: lines in ALLCAPS are decisions the user has confirmed. Everything else is a draft
proposal and may change; the open questions are collected at the end.

## Goal

DaeDaLus parses PDF objects lazily: the xref table gives each object's location, and an object is
parsed only when something resolves a reference to it. An object that nothing references is never
parsed, so damage to it cannot fail the parse.

Doodle has no in-grammar laziness. `experiments/doodle-pdf/src/pdf/host.rs` gets the same effect
with a host-driven second pass: `Host::resolve` compiles and runs `pdf.resolve_ref` (and
`pdf.obj_stream_entry`, `pdf.flate_decode`) on demand, passing the first pass's values back in as
`Expr` literals (`value_to_expr`). `Defer`/`Force` moves that pattern into the grammar: a
deferred parse is a value, and forcing it is a format.

## Semantics

### `Defer`

`Defer` produces a thunk: a parse of a named format, with given arguments, over a given view, to
be run later.

- It consumes no input, like `ParseFromView`.
- It evaluates the thunk's arguments and its view when the `Defer` runs, exactly as `parse_call`
  evaluates a call's arguments (`src/decoder.rs`). Only the parse itself is delayed.
- A called format sees only its arguments: `parse_call` binds them in a fresh scope rooted at
  `Scope::Empty`. A thunk therefore needs no snapshot of the surrounding scope. Its "context" is
  exactly its evaluated arguments.

`Defer(v, f, args, views)` is a delayed `ParseFromView(v, ItemVar(f, args, views))`.

### `Force`

`Force(e)`, where `e : Defer<T>`, runs the thunk's parse (or returns its memoized result) and
yields `T`. It consumes no input at the force site: the deferred parse runs over the thunk's own
view, wherever the `Force` happens to be.

A FAILED FORCE BEHAVES AS `Format::Fail` AT THE FORCE SITE, apart from side effects. Depending on
the bracketing, the outcome is one of:

1. ANOTHER BRANCH IS TRIED THAT DOES NOT FORCE THE SAME THUNK, e.g.
   `do { sz <- do { x <- defer v f; First { force x; compute 0 } }; $$ <- with_view vv $ capture_bytes sz }`.
2. THE PARSE FALLS BACK TO A BRANCH OUTSIDE THE SCOPE OF THE `Defer`, when no parallel branch
   avoids the `Force`, e.g.
   `First { do { x <- defer v f; sz <- force x; with_view vv $ capture_bytes sz }; with_view vv $ capture_bytes 0 }`.
3. THE WHOLE PARSE FAILS, outside any alternation (e.g. `doodle file --as-format` with a top
   format that isn't a union).

The examples are in DaeDaLus-style notation. DaeDaLus `First` is biased choice with backtracking,
which in doodle is `UnionNondet` (compiled to `Decoder::Parallel`). A plain `Union` compiles to
`Decoder::Branch(MatchTree, ..)`, which commits to the branch its lookahead chooses. A `Force`
failure in that branch then fails the union, as a `Fail` would. Grammars porting `First` around a
`Force` use `UnionNondet`.

### Memoization

A thunk's parse depends only on its captured arguments, its view, the immutable input and the
program, so forcing is idempotent and deterministic. Each thunk holds one shared memo, and every
copy of the thunk sees it.

A FAILED FORCE IS MEMOIZED, AND EVERY LATER FORCE OF THE SAME THUNK (E.G. ON A FALLBACK BRANCH)
FAILS IMMEDIATELY WITHOUT RUNNING THE PARSE, SINCE THE FAILURE IS GUARANTEED TO RECUR.

Two kinds of failure depend on where the thunk is forced from, not only on what it captured. They
are not memoized:

- **Recursion limit.** Depth is the thread-local `RECURSION_DEPTH`, counted by `RecursionGuard`
  (`src/decoder.rs`) across the whole call stack. A forced parse starts at the force site's depth,
  so a thunk can hit the limit when forced from deep inside a structure and succeed when forced
  from a shallow fallback. Proposal: a limit failure leaves the memo empty, and the next force
  retries. (The alternative, running each forced parse at a fresh depth, makes the result a
  property of the thunk, but then chains of forces are no longer bounded by the limit and need a
  separate guard.)
- **Cycles.** Each thunk has an in-progress flag, and forcing a thunk while it is already being
  forced is an error. If A forces B and B forces A, B's failure comes from the forcing order, not
  from B itself: forced later, after A has finished, B could succeed. Proposal: a cycle is a fatal
  error that no union can recover from, so a run that hits one memoizes nothing. For PDF this is
  enough: resolving a reference does not resolve the references nested inside the object, so a
  real cycle comes only from something like an indirect `/Length` that leads back to its own
  object, which is a malformed file. (The alternative is a flag on `DecodeError` marking failures
  that a cycle error caused, directly or not, and never memoizing those. That is exact, but every
  error-wrapping site has to carry the flag along.)

The thunk being forced never stores a cycle error in its own memo: only the outermost force of a
thunk writes its memo.

### Warnings

A successful parse also returns warnings (`WithErr`, unwrapped by `extract_warn` in
`Program::run`). The memo stores a successful force's warnings next to its value. Proposal: report
them at the first force only, matching how a single parse reports them.

### Acceptance

Deferral accepts strictly more than eager parsing: a thunk that is never forced never fails. That
is the point for PDF (unreferenced damaged objects), and tests state it explicitly.

## Representation by layer

### `Format`

```rust
Format::Defer(ViewExpr, usize, Vec<Expr>, Vec<ViewExpr>)  // view, level, args, view args
Format::Force(Box<Expr>)
```

The deferred body is restricted to a call of a named format, the same shape as
`Format::ItemVar(usize, Vec<Expr>, Vec<ViewExpr>)`. An arbitrary `Format` body would need the
compiler to find its free variables and snapshot them, and that body can always be lifted into a
named format first, so the general form adds nothing that matters for now.

### Types

`ValueType::Defer(Box<ValueType>)` is a distinct type, with no implicit coercion to or from `T`.
Registration and the `TypeChecker` type `Defer` like a call to its level, wrapped in `Defer`, and
`Force(e)` by requiring `e : Defer<T>` and producing `T`.

### Forcing is explicit

Only `Format::Force` forces. Expressions never force. `Expr` evaluation (`eval_generic` in
`src/decoder/eval.rs`) has only a scope: no program and no input. Forcing inside expressions would
mean adding both to every expression evaluation. It would also turn a decode failure into an
expression error and lose the backtracking behaviour above. `Force` runs inside `Decoder::parse`,
which already has both.

To an expression, a thunk is opaque. It can be bound, stored in records and sequences, and passed
as an argument, including into another thunk.

### `Decoder`

`Decoder::Defer` and `Decoder::Force` mirror the `Format` variants, in both `src/decoder.rs` and
`src/loc_decoder.rs`.

### `Value`

```rust
Value::Defer(Rc<Thunk>)

struct Thunk {
    level: usize,
    args: Vec<(Label, Value)>,
    view_args: Vec<(Label, ThunkView)>,
    view: ThunkView,
    forcing: Cell<bool>,
    result: OnceCell<Result<(Value, Warnings), Rc<DecodeError>>>,
}

struct ThunkView { offset: usize, end: usize, kind: BufferKind }  // relative to the root buffer
```

- `OnceCell` rather than `RefCell`: `OnceCell::get` returns a `&Value` tied to the `Rc`, which
  fits doodle's borrowing accessors (`coerce_mapped_value` returns `Coerced<&Self>`). A `RefCell`
  would hand back a guard instead.
- `Value` derives `Clone, PartialEq, Eq, Hash, Debug, Serialize` (`src/decoder/value.rs`).
  `OnceCell` has no `Hash` or `Serialize`, so `Thunk` implements these by hand; `Value` keeps its
  derives. Proposal: equality and hashing compare `(level, args, view_args, view)`, not the memo.
  `Value::Numeric(Rc<TypedConst>)` is the existing precedent for `Rc` inside `Value`.
- View arguments are captured as `ThunkView`s, not `Value::View { offset }`. A reified view keeps
  only its offset (`parse_reify_view`), and that is not enough to rebuild a `ReadCtxt`.

`loc_decoder.rs` (`ParsedValue`) needs the same variant.

### Output

The tree and flat printers never force. A thunk prints as a marker, e.g.
`[lazy #id: <level name>@<offset>]`, plus its value if something has already forced it. A thunk is
forced or not depending on evaluation order, but the interpreter is deterministic, so output stays
reproducible. `#id` comes from a per-run counter, not a pointer address, so snapshots stay stable.

### Codegen and prelude

213 of the 586 structs in `generated/gencode.rs` already have an `'input` lifetime and hold
`View<'input>` or `&'input [u8]`. A generated thunk can do the same:

```rust
pub struct Lazy<'input, T> { /* Rc of: level-specific args, View<'input>, OnceCell<PResult<T>> */ }
impl<'input, T> Lazy<'input, T> {
    pub fn force(&self, p: &mut Parser<'input>) -> PResult<&T>;
}
```

`Lazy` lives in the prelude, with the memo shared through `Rc`, and hand-written `Clone`/`Debug`/
`PartialEq`/`Serialize`. Each `Defer` site generates code that builds the thunk from a closure over
its owned arguments, calling that level's decode function. The rules on buffers and memoization
below apply to it unchanged.

## Buffers and lifetimes

### Where buffers are created

The input to `Program::run::<'input>` lives for all of `'input`, longer than any local in a
`Decoder::parse` call. Every `ReadCtxt` derived from it by `split_at` keeps its start pointer and
counts its offset from that start; `split_at` only cuts off the end (`src/read.rs`). `Slice`,
`ParseFromView`, `WithRelativeOffset` and view `Offset` all derive their buffers this way, so any
such view can be rebuilt from `(offset, end)` and the root buffer.

Exactly two decoders create a new buffer, in each interpreter:

| Decoder | Interpreter | `loc_decoder` | Buffer |
|---|---|---|---|
| `DecodeBytes` | `parse_decode_bytes`: `ReadCtxt::from_value(&bytes)` | same | local `Vec<u8>` |
| `Bits` | `parse_bits`: `ReadCtxt::new(&bits)` | same | local `Vec<u8>` |

`Bits` builds its buffer with `ReadCtxt::new`, so its `BufferKind` reads as `Input`, and `kind`
cannot tell it apart from the root.

A thunk over one of these buffers would dangle once the decoder that made it returned, for example
`LetFormat(DecodeBytes(e, LetView(ident, Defer(vvar(ident), f, ..))), binding, Force(binding))`.
A thunk over a view of the root buffer can never dangle.

### What PDF needs

Every grammar call `Host` makes runs from `ReadCtxt::new(self.input)`, the root buffer at offset 0.
Decoded bytes always cross as owned values (`Seq<u8>`), never as buffers: `pdf.obj_stream_entry`
takes the decoded `bytes` as an argument and does its own `decode_bytes`
(`experiments/doodle-pdf/src/pdf/decl.rs`). The in-grammar version therefore needs only:

- root-view thunks of `pdf.resolve_ref`, and
- thunks whose body runs its own `DecodeBytes` over a `Seq<u8>` argument. The decoded buffer
  exists only during the forced parse, and the result is an owned `Value`.

To inflate an object stream only once, its decompression can be a root-view thunk of its own,
passed as an argument to each entry's thunk. Each entry still copies the bytes, because
`parse_decode_bytes` turns `Seq<Value>` into a `Vec<u8>` on every run. That is a copy per entry,
not a re-inflate.

PDF never needs a thunk over a decoded buffer, so thunks are restricted to root-derived views.

### Reaching the root at force time

Proposal: add `root: &'a [u8]` to `ReadCtxt` (`#[serde(skip)]`).

- `ReadCtxt::new` sets `root = input`. `split_at`, `as_view` and the other copies (`..*self`)
  carry it along unchanged.
- `DecodeBytes` and `Bits` give their new buffer the outer `root`. A `&'input [u8]` coerces to the
  shorter lifetime, so no `unsafe` is needed.
- `Defer` checks `view.input.as_ptr() == view.root.as_ptr()`. Both buffers are alive at that
  moment, so comparing pointers is sound. If the check fails, it is a decode error ("`Defer` over a
  non-root buffer").
- `Force` rebuilds `ReadCtxt { input: &root[..end], offset, kind }` from whatever buffer it is
  handed, even one inside some other `DecodeBytes`.

This changes `ReadCtxt`'s constructors and two sites per interpreter. A separate `root_buffer`
parameter would change the signature of every per-variant parse function in both interpreters. The
cost is 16 more bytes in a type that is passed through every parse frame, which is worth measuring
given the frame-size comment in `Decoder::parse`. Codegen's `View<'a> { buffer, start_offset }`
(`src/parser/view.rs`) can carry the same field.

If thunks over decoded buffers are ever needed: a linked stack of live buffers, with a fresh id
for each `DecodeBytes`/`Bits` buffer taken from a counter (not a pointer, since freed addresses are
reused). A thunk records its buffer's id, and a `Force` whose id is no longer on the stack fails.

## Variant under #364 (B)

yeslogic/doodle#364 proposes reading `Bits` lazily instead of expanding the input into a `Vec`
of 0/1 bytes. Its variant (B) leaves `ReadCtxt` unchanged and runs both interpreters on an internal
`ReadStream { ctxt: ReadCtxt, mode: Mode }`, where `Mode` is `Bytes` or `Bits { pos, end }`. If
(B) is adopted, this section replaces the parts of "Buffers and lifetimes" and `ThunkView` that it
contradicts. The semantics, the variants, the types, the analyses, the output and codegen stay as
they are. (#364 leaves codegen out of scope.)

### `Bits` no longer creates a buffer

A bit-mode `ReadStream` keeps its `ctxt` pointing into the outer buffer and adds a bit cursor.
`DecodeBytes` is then the only decoder that creates a new buffer. The `Bits` row of the table goes
away, and so does the caveat about its `BufferKind` reading as `Input`. (#364 (A) has the same
effect.)

### The root lives on `ReadStream`

Proposal: `ReadStream { ctxt, mode, root: &'a [u8] }`, with `ReadCtxt` left as it is.

- `ReadCtxt`'s fields are all `pub`, so adding `root` to it would change the public layout and
  break struct-literal construction downstream. Avoiding that is the main reason for (B).
- (B) already changes every `parse_*` / `loc_parse_*` signature to take a `ReadStream`, so the
  field reaches every parse frame at no extra cost. The "parameter on every parse function"
  alternative in open question 3 no longer applies.
- `ReadStream::from_ctxt` (used in `Program::run` and `run_with_loc`) sets `root = ctxt.input`.
  This is correct even for a ctxt that has already been split, because `split_at` keeps the start
  pointer.
- `DecodeBytes` builds its stream from the outer stream, so that the new buffer inherits the
  outer `root`: `outer.decode_buffer(&bytes)`, or `ReadStream::from_value(&bytes, outer.root)`.
  `&'input [u8]` coerces to the local lifetime, as before.
- The 16 bytes are added to `ReadStream`, which is already larger than `ReadCtxt` because of
  `Mode`. The frame-size measurement still applies.

### `ThunkView` records the mode

Under (B), `View<'a>` (`src/scope.rs`) becomes `ReadStream<'a>`, so a view taken inside `Bits`
keeps bit addresses. A captured view therefore records its mode:

```rust
struct ThunkView { offset: usize, end: usize, kind: BufferKind, mode: Mode }
```

`Force` rebuilds `ReadStream { ctxt: ReadCtxt { input: &root[..end], offset, kind }, mode, root }`.
The `Defer`-time check `ctxt.input.as_ptr() == root.as_ptr()` passes in bit mode, because the
bit-mode `ctxt` still points into the root buffer.

The mode at a `Force` site has no effect on the forced parse. A byte-mode thunk forced inside a
`Bits` parse runs in byte mode over its own view, because `Force` takes only `root` from the stream
at the force site.

Open: whether `Defer` over a bit-mode view is allowed.

- Allowing it costs only the `mode` field, and the rule stays uniform: only views inside
  `DecodeBytes` are rejected.
- Forbidding it keeps `ThunkView` byte-only, with the check `mode == Bytes && ptr == root`.

PDF needs neither, so this is not a PDF requirement. Proposal: allow it, because the rebuild is
already exact.

### Memoized failures and the `Fail` buffer

`DecodeErrorKind::fail` / `loc_fail` copy the whole current buffer (`input.input.to_owned()`) on
every `Fail`. A memoized `Fail` from a root-view thunk keeps that copy, roughly `root[..end]`, for
as long as the thunk lives. For PDF, that is close to the whole file for each failed object.

#364 has to choose what `snapshot_buffer()` records anyway. Recording `(offset, end)` against the
root, or raw bytes plus a flag, would make memoized errors cheap. That choice is made together with
#364's choice for the `Fail` buffer. (This cost exists under the main proposal as well, but (B)
provides the place to fix it.)

### Fallback for decoded buffers

The linked stack of live buffers (see "Reaching the root at force time") now has to cover only
`DecodeBytes`. Each buffer's id would be another `ReadStream` field.

### Order

If (B) lands first, `Defer`/`Force` adds only the `root` field and the change to the `DecodeBytes`
constructor. If `Defer` lands first with `ReadCtxt::root`, (B) later has to move that field to
`ReadStream`. Landing #364 (B) first is cleaner.

## Analyses

- **Lookahead (`MatchTree`):** `Defer` is an epsilon that produces a value, and lookahead never
  looks inside it. `Force` consumes nothing but can fail, like a `Where` condition, and lookahead
  cannot see through it. In a `Union`, two branches that differ only by a `Force` are reported as
  ambiguous; the grammar uses `UnionNondet` there.
- **Void judgement:** neither `Defer` nor `Force` is judged void.
- **Recursion:** `Defer` of a format's own level is not left recursion, since nothing is parsed at
  the `Defer`. `Force` goes through the same recursion-limit guard as `Decoder::Recursive`, so
  chains of forces are bounded. The `Seq` of visited references that `pdf.resolve_ref` takes can
  be replaced by the in-progress flag; its budget argument (256 in `Host::resolve`) can stay.

## Scope of the change

`Format::ParseFromView` is matched at about 25 sites: typecheck, registration (`src/lib.rs`,
`src/format.rs`), `src/alt.rs`, `src/helper.rs`, the tree and flat printers, codegen
(`src/codegen/mod.rs`, `typed_format.rs`) and the `doodle-formats` CLI. Expect about that many for
each of `Defer` and `Force`, plus both interpreters, the prelude's `Lazy`, and the `ReadCtxt` field.

## Open questions

1. **Explicit `Force`:** confirm that only `Format::Force` forces, and expressions never do.
2. **Restricted body:** confirm that `Defer` takes a level and arguments, not an arbitrary `Format`.
3. **Root buffer:** a `ReadCtxt::root` field, or a parameter on every parse function? Either way,
   are thunks restricted to root-derived views? Under #364 (B), a `ReadStream::root` field
   instead (see "Variant under #364 (B)"), and whether bit-mode views can be deferred.
4. **Recursion-limit failures:** not memoized (proposed), or run each forced parse at a fresh
   depth with its own guard?
5. **Cycles:** a fatal error (proposed), or a flag on `DecodeError` that keeps cycle-caused
   failures out of the memo?
6. **Warnings:** reported at the first force only (proposed), or at every force?
7. **Output marker:** the exact form of `[lazy #id: ...]`, and whether a forced thunk prints its
   value or only the marker.
8. **Thunk equality:** structural `(level, args, view_args, view)` (proposed), or identity of the
   `Rc`?
