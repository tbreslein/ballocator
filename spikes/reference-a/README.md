# Reference spike A — syntax/API probe and `FixedBump`

Self-contained Ballocator Step 1 spike, originally validated on Blood 0.0.22
and revalidated on Blood 0.0.28 (`blood check` ok, 19/19 tests). It implements
the low-risk v0.1 core and probes the planned trait signatures from
`DESIGN.md`.

Files:

- `package.blood` — package `ballocator-reference-a` with `ffi: Ffi {}` so
  tests can provide `std.test.TrapChild` for trap assertions.
- `ballocator.blood` — `ballocator.Error`, `Block`, `Storage`, `Allocator`,
  `FixedBump`, `impl Storage for std.bytes.Bytes`, and `impl Allocator for
  FixedBump`.
- `ballocator_tests.blood` — 19 tests, the private test helper
  `exercise_allocator<A: Allocator + ?Discard>`, and private probe definitions
  (`LinearAlloc` linear `Allocator` implementor and `StorageMut` callback trait)

No files outside `spikes/reference-a/` are modified.

Review fixes applied in this pass:

- `ballocator.blood`: mask-based alignment padding
  (`used & (align - 1)`); shared `live_range` validation and deliberate
  `trap_block_bounds` helper used by both `bytes` and `with_bytes_mut`; single
  owner for the 16-byte storage alignment through `impl Storage for Bytes`;
  removed the public `exercise_allocator` helper.
- `ballocator_tests.blood`: moved `exercise_allocator` here as a private
  helper with `A: Allocator + ?Discard` and `assert` self-checks; reset test
  now asserts the retained `0x42` byte at offset 0 after rewind and reuse.
- `README.md`: recorded probe results, review notes, and remaining blockers.
- Re-review pass: committed both probe results as passing tests in
  `ballocator_tests.blood` (`linear Allocator probe uses generic helper with
  ?Discard` and `StorageMut callback probe mutates Bytes through generic
  consumer`) so removing `?Discard` or the callback workaround fails the suite;
  public API remains unchanged.
- Final review pass: `FixedBump.remaining` uses direct `cap - used` (invariant
  `used <= capacity` by construction, no silent clamp); the linear probe uses
  `?` propagation with `defer LinearAlloc.release(move lin)` for cleanup on
  failure paths.
- Latest review pass: added tests for padding-only overflow (`start > cap`),
  `Allocator` trait/helper `Exhausted` propagation with unchanged state,
  non-unit callback result forwarding (`R = u64`, returns 42), and the linear
  `?` failure path with `defer` release; added origin/escape compile-probe
  evidence below. Public API unchanged.

## Checks and tests

Run from the repository root:

```sh
cd spikes/reference-a
nix develop --command env BLOOD_TOOLCHAIN=local blood check
nix develop --command env BLOOD_TOOLCHAIN=local blood test
```

Final results on macOS arm64, Blood `0.0.22 (#609f4152, store vintage #97d9c993)`,
using `BLOOD_NO_VERDICT_CACHE=1 nix develop --command blood check` and
`BLOOD_NO_VERDICT_CACHE=1 nix develop --command blood test` from
`spikes/reference-a`:

- `blood check`: `ok: check`
- `blood test`: `ok listed=0 picked=19 executed=19 passed=19 failed=0 skipped=0
  refused=0`

Test coverage: exact-fit and one-byte-over, alignment sweep 1/2/4/8/16 and
rejection above 16, invalid alignments (zero and non-powers of two, including
above 16), zero-size requests on full and zero-capacity storage, padding
accounting, padding-only overflow, reset/rewind reuse, metrics, `from_bytes`,
state unchanged on every failure, `Allocator` trait/helper failure propagation,
callback error propagation, non-unit callback result forwarding, stale/out-of-
live-extent block traps (forked child, `bounds_check`), `Storage` methods,
generic use through `Allocator`, the linear `Allocator` + `?Discard` probe, the
linear `?` failure path with `defer` release, and the `StorageMut` callback
probe.

## Implemented API

- `ballocator.Error`: `Exhausted`, `OutOfMemory`, `InvalidAlignment`,
  `UnsupportedAlignment`, `TooLarge` (`@derive(Copy, Eq, Show)`).
- `Block`: `@derive(Copy)`, private `offset: u64`/`len: u64`, `Block.len`,
  `Block.is_empty`.
- `Storage` trait: `len(s: Self) -> u64`, `base_align(s: Self) -> u64`,
  `view_of(s: Self) -> [u8]`, `view_of_mut(mut s: Self) -> [u8]`.
  Implemented for `std.bytes.Bytes` (`base_align` 16, matching `Bytes`'s
  documented 16-byte-aligned backing buffer).
- `Allocator` trait: `alloc(mut a: Self, bytes: u64, align: u64) -> Block fails
  { Error }`, `bytes(a: Self, block: Block) -> [u8]`, and the workaround
  `with_bytes_mut(mut a: Self, block: Block, f: |mut [u8]| -> ())` (see
  deviations below).
- `FixedBump`:
  - `with_capacity(bytes)` owns `std.bytes.Bytes`; capacity 0 allowed; host OOM
    traps through `Bytes` as expected.
  - `from_bytes(move bytes)` adopts `Bytes`, uses `bytes.len` as capacity,
    starts `used` at 0, leaves contents untouched, base alignment 16.
  - `alloc` validates alignment first (`InvalidAlignment` for 0 or non-power of
    two; `UnsupportedAlignment` for power of two above the storage's
    `base_align`, including on zero-size requests), then returns an empty block
    for `bytes == 0` without consuming capacity or padding, otherwise rounds
    `used` up to `align` using power-of-two masking (`used & (align - 1)`, no
    runtime division), charges padding, and returns `Exhausted` unchanged if it
    does not fit. The 16-byte limit has one owner: `impl Storage for Bytes`
    (`base_align` returns 16), read by `check_alignment`; no second hardcoded
    limit exists.
  - `bytes` / `with_bytes_mut` share one `live_range(used, block)` helper:
    zero-length blocks return `(0, 0)` without a live-extent lookup, non-empty
    blocks validate with non-wrapping `offset > used || len > used - offset`,
    and invalid/stale blocks trap `bounds_check` through the deliberate
    `trap_block_bounds()` helper. No duplicate validation/re-slicing; the
    callback may fail (`fails E`), propagates `E`, and scopes mutable access
    inside the callback.
  - `reset(mut b)` rewinds `used` to 0, retains storage/capacity and does not
    wipe bytes; `used`, `capacity`, `remaining` metrics.
  - `FixedBump.with_bytes_mut<R, E>(mut b, block, f: |mut [u8]| -> R fails E) ->
    R fails E` keeps the planned generic fallible signature on the concrete
    type; callback errors propagate and allocator state is unchanged.
  - `TooLarge` is present in `Error` and guarded in the alignment-padding add
    (`used > u64::MAX - pad`), but is unreachable through the public API on a
    real `Bytes` storage (capacity cannot approach `u64::MAX`); oversized
    requests on small storage return `Exhausted`.
- Test-local private helper: `exercise_allocator<A: Allocator + ?Discard>(mut
  a: A) -> u64 fails { Error }` (in `ballocator_tests.blood`, not public API)
  allocates, exercises `with_bytes_mut` and `bytes`, checks zero-size
  allocation, uses `assert` for its own invariant checks, and propagates
  allocator failures with `?`.

## Blood 0.0.22 syntax/API findings

### Working syntax

- Trait methods are free-function signatures whose first parameter is the
  receiver (`mut a: Self`); `Self` is the receiver type inside the trait.
- `from` clauses are elided when a bodiless trait op has one borrowable input:
  the planned `Storage` and `Allocator.alloc/bytes` signatures compile without
  writing `from { ... }`. An explicit `from { s }` on a trait op is accepted
  (e.g. `std.crypto.SecretBytes` writes one), and impls may omit it.
- Closure parameter failure forwarding is the literal marker `fails E` on the
  closure type: `f: |mut [u8]| -> R fails E`. This `E` is not a named error type
  and does not bind to a generic parameter named `E`; writing a concrete error
  name gives `syntax_error: a closure type forwards `fails E``. A function
  whose direct closure parameter forwards `fails E` may write `-> R fails E`
  (unbraced) to forward the callback's failure row. This is how the concrete
  `FixedBump.with_bytes_mut<R, E>` compiles.
- Trait/bodiless method failure rows use braces: `fails { Error }`. Unbraced
  `fails E` on a trait op is rejected with `syntax_error: expected `{`,
  found `E``.
- Failure rows resolve nominal definitions, not generic type parameters:
  `fails { E }` with a trait/function generic `E` gives `unbound_name: E is not
  bound; did you mean std.f32.E or std.f64.E?`.
- `.blood` method definitions use `pub fn Type.method(...)`; trait impl methods
  are written `fn method(...)` inside `impl Trait for Type`. Trait calls are
  qualified (`Allocator.alloc(mut a, ...)`, `Storage.len(b)`); inherent generic
  methods take type arguments after the method name
  (`FixedBump.with_bytes_mut<(), std.Malformed>(...)`). A non-failing callback
  passed to a generic method whose only `E` use is the forwarded closure
  failure leaves `E` uninferable: compiler error `type_argument: this target
  takes 2 type arguments, but 1 was written`; pass `<R, E>` explicitly (tests
  use `<(), CallbackErr>` / `<u64, CallbackErr>`), or include a failing path
  so `E` is inferred.
- Locals are mutable by default (`let`; `let mut` is `old_syntax`).
- Trap tests work with `provide { std.test.TrapChild }` around
  `std.test.expect_trap_msg("bounds_check", || -> () { ... })`; the child traps
  and reports `blood trap: bounds_check`. This requires `ffi: Ffi {}` in
  `package.blood`; without it: `service_wiring: cannot provide
  std.test.TrapChild: package does not declare capability .Ffi`.
- Trap primitives usable in non-test library code were probed with forked trap
  tests:
  - `assert ok` compiles in library code and traps `assertion_failed`.
  - `fn f(ok: bool) requires ok {}` traps `requires_violation`.
  - An explicit out-of-range slice index traps `bounds_check`.
  - No public explicit `trap`/`unreachable` primitive with a chosen trap code
    was found. Because the block contract/tests require a `bounds_check` trap,
    `live_range` keeps one clearly commented deliberate empty-array index in
    `trap_block_bounds()`; no silent empty-slice fallback remains.
- `?Discard` probe for future linear allocators: `ballocator_tests.blood`
  defines `priv linear struct LinearAlloc` implementing `ballocator.Allocator`
  by delegating to owned `FixedBump`. The success test schedules `defer
  LinearAlloc.release(move lin)`, instantiates `exercise_allocator(mut lin)?`
  (errors propagate), and asserts the checksum and `used == 16` (`linear
  Allocator probe uses generic helper with ?Discard`). A separate failure test
  creates `LinearAlloc.with_capacity(8)` and calls helper `run_linear_probe(move
  a)`, which has `defer LinearAlloc.release(move a)` and returns
  `exercise_allocator(mut a)?`; with capacity 8 the `?` early-returns after
  `Error.Exhausted`, and the test catches/asserts that error (`linear ?
  propagates Exhausted through defer release`). This verifies compile-time
  linear consumption via `defer` on the failure path and runtime `Exhausted`
  propagation; `release` has no separately observable runtime side effect beyond
  dropping the wrapper (no counter).
  A generic helper taking it must write `<A: Allocator + ?Discard>` (or
  `?Discard + Allocator`); `?Discard` is accepted alongside other bounds.
  Without `?Discard`, calling it with the linear type fails with `[check]
  rejected type_argument: exercise_allocator requires `Discard` on type
  argument 1, but found a linear type`. Plain `trait Allocator` needed no header
  change for a linear implementor; generic function/impl headers that accept
  linear allocator parameters need `?Discard`. Removing `?Discard` from the
  committed helper now fails `blood check` because of this test.
- `Storage.view_of_mut` callback workaround probe: `ballocator_tests.blood`
  defines test-local `priv trait StorageMut { fn with_view_mut(mut s: Self, f:
  |mut [u8]| -> ()); }`, implements it for `std.bytes.Bytes` using `slice_mut`,
  and exercises it through generic `priv fn storage_mut_fill<S: StorageMut>(mut
  s: S)`. The test `StorageMut callback probe mutates Bytes through generic
  consumer` writes bytes in the callback and verifies them via `Storage.view_of`.
  This is a private probe for the Step 2 design decision, not a change to the
  public `Storage` trait or public API. The non-failing, unit-result callback
  shape works; adding it to `Storage` would be a public API change and still
  cannot support generic-result/fallible callbacks (see deviation 1). Remains
  an unresolved design decision before Step 2.

### Origin/escape compile probes

Temporary file `probe_origin.blood` (namespace `ballocator`) was checked with
`nix develop --command blood check` to probe the DESIGN access/origin contract
and then removed; no failing probe code is committed.

a. Callback `[u8]` view returned through generic `R`:

```blood
priv fn probe_a(mut b: FixedBump) -> [u8] fails { Error } {
    let blk: Block = FixedBump.alloc(mut b, 8u64, 8u64)?
    FixedBump.with_bytes_mut<[u8], std.Malformed>(mut b, blk, |mut v| -> [u8] { v })
}
```

Result: rejected at compile time:

```text
[access] rejected view_escapes: the closure's result holds an argument it does not take `move`, which its callback contract does not allow (ballocator-reference-a:ballocator.probe_a) at probe_origin.blood:5:81 (expr 10)
```

b. View kept live across later `FixedBump.reset` / `with_bytes_mut`:

```blood
priv fn probe_b_reset() -> u8 fails { Error } {
    let b = FixedBump.with_capacity(16u64)
    let blk: Block = FixedBump.alloc(mut b, 8u64, 8u64)?
    let view: [u8] = FixedBump.bytes(b, blk)
    FixedBump.reset(mut b)
    view[0u64]
}
priv fn probe_b_write() -> u8 fails { Error } {
    let b = FixedBump.with_capacity(16u64)
    let blk: Block = FixedBump.alloc(mut b, 8u64, 8u64)?
    let view: [u8] = FixedBump.bytes(b, blk)
    FixedBump.with_bytes_mut<(), std.Malformed>(mut b, blk, |mut v| -> () { v[0u64] = 1u8 })
    view[0u64]
}
```

Results: both rejected at compile time:

```text
[access] rejected live_view: cannot mutate or move `b` while view `view` borrows it (borrowed at expr 10) — finish using `view` first or `.clone()` it (ballocator-reference-a:ballocator.probe_b_reset) at probe_origin.blood:12:5 (expr 14)
[access] rejected live_view: cannot mutate or move `b` while view `view` borrows it (borrowed at expr 10) — finish using `view` first or `.clone()` it (ballocator-reference-a:ballocator.probe_b_write) at probe_origin.blood:20:5 (expr 14)
```

c. `Storage.view_of` view across mutation (trait call and concrete `slice_mut`):

```blood
priv fn probe_c_trait() -> u8 {
    let bytes = std.bytes.Bytes.zeroed(4u64)
    let view: [u8] = Storage.view_of(bytes)
    let mutable: [u8] = Storage.view_of_mut(mut bytes)
    mutable[0u64] = 1u8
    view[0u64]
}
priv fn probe_c_concrete() -> u8 {
    let bytes = std.bytes.Bytes.zeroed(4u64)
    let view: [u8] = Storage.view_of(bytes)
    let mutable: [u8] = bytes.slice_mut(0u64, 4u64)
    mutable[0u64] = 1u8
    view[0u64]
}
```

Results: both rejected at compile time:

```text
[access] rejected live_view: cannot mutate or move `bytes` while view `view` borrows it (borrowed at expr 4) — finish using `view` first or `.clone()` it (ballocator-reference-a:ballocator.probe_c_trait) at probe_origin.blood:27:25 (expr 8)
[access] rejected live_view: cannot mutate or move `bytes` while view `view` borrows it (borrowed at expr 4) — finish using `view` first or `.clone()` it (ballocator-reference-a:ballocator.probe_c_concrete) at probe_origin.blood:35:25 (expr 8)
```

Implications: returning the callback's slice view through generic `R` is
compile-rejected (`view_escapes`); keeping read views from `FixedBump.bytes` or
`Storage.view_of` live across reset, `with_bytes_mut`, `Storage.view_of_mut`,
or concrete `slice_mut` is compile-rejected (`live_view`). These origin/escape
guarantees are enforced at compile time; stale `Block` handles (not views) still
trap `bounds_check` at runtime (covered by tests). No new DESIGN gap found for
these paths.

### Deviations forced by Blood 0.0.22 (design mismatches flagged)

1. **`Allocator.with_bytes_mut<R, E>` cannot be a trait method.**
   - Generic methods on traits are not built: declaring
     `fn with_bytes_mut<R, E>(...) -> R fails { E };` fails with
     `not_built_yet: trait_call` at the trait declaration and again at the
     `impl` method. (The compiler's `item_trait`/`item_impl_body` explicitly
     reject non-empty method generics with `Feature.TraitCall`.)
   - Fallible closure parameters in trait ops are also rejected by the
     contract checker even without method generics:
     `[contract] unsupported closure: a closure is second-class: ...` for
     `fn h(a: Self, f: |mut [u8]| -> R fails E)` or `|u64| -> u64 fails E`.
     Non-failing concrete callbacks like `|mut [u8]| -> ()` are accepted
     (tested; same for generic result `R` without failure).
   - Parameterizing the trait as `Allocator<R, E>` with `fails { E }` fails
     `unbound_name: E is not bound` because failure rows only hold nominal
     definitions.
   - **Workaround in this spike:** `Allocator` keeps the planned `alloc` and
     `bytes` signatures and has a non-generic, non-failing
     `with_bytes_mut(mut a: Self, block: Block, f: |mut [u8]| -> ())`.
     `FixedBump` keeps the full generic fallible inherent method
     `FixedBump.with_bytes_mut<R, E>(..., f: |mut [u8]| -> R fails E) -> R fails
     E`. Generic helpers over `Allocator` can allocate, read, and mutate bytes
     but cannot run a fallible/generic-result callback through the trait.
   - A trait-head-generic + `Result<R, E>`-returning callback variant was
     probed but changes the error channel/signature and needs escape-ceiling
     handling; not adopted. This needs a design decision (per-allocator
     inherent generic methods + trait basic ops vs. a redesigned trait).
2. **`Storage.view_of_mut` returns a read-only trait view.**
   - The planned signature compiles verbatim (`fn view_of_mut(mut s: Self) ->
     [u8]`), but trait op results are tracked as `LoanKind.View`; writing
     through the returned slice (`let v = Storage.view_of_mut(mut b); v[0] =
     1u8`) is rejected with `cannot_mutate_immutable_borrow: cannot mutate local
     `v` through an immutable borrow`. Adding explicit `from { s }` does not
     change this, and `-> mut [u8]` is a syntax error (`mutability goes before
     the parameter name: write `mut x: T` instead of `x: mut T``).
   - Concrete `std.bytes.Bytes.slice_mut` writes work and are visible through
     `Storage.view_of`; tests verify that. A trait-level workaround would be a
     callback op such as `fn with_view_mut(mut s: Self, f: |mut [u8]| -> ())`
     (still non-fallible/generic-result limits as above). This must be decided
     before `GrowableArena<S: Storage>` needs generic mutable access; the
     planned `view_of_mut` trait contract is not sufficient in Blood 0.0.22.
3. **`with_capacity` zeroes storage.** `std.bytes.Bytes` has no public way to
   produce `len == capacity` without filling (`zeroed` or `resize`), so
   `FixedBump.with_capacity` uses `Bytes.zeroed(bytes)` and pays a memset.
   Allocation semantics remain "uninitialized" to callers. Note for later
   optimization if `Bytes` gets an uninitialized length/capacity constructor.

No other planned public method behavior was weakened. `DESIGN.md`,
`README.md`, `BLOOD_SHORTCOMINGS.md`, and `HANDOFF.md` were not edited.
