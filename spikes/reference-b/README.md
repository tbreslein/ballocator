# Reference spike B — full v0.1–v0.3 raw design

Self-contained Blood package for Step 2 (originally validated on Blood 0.0.22;
revalidated on Blood 0.0.28). Implements `FixedBump`, `GrowableArena<B, S>`,
`Scratch<A>`, `Backing<S>`, sealed `Scratchable`, and the `Allocator` trait
over the raw `Block` design in `DESIGN.md`. No files outside
`spikes/reference-b/` were modified; `DESIGN.md` is unchanged.

## Files

- `package.blood` — package `ballocator-reference-b` with `ffi: Ffi {}` for
  `std.test.TrapChild` trap tests.
- `ballocator.blood` — library:
  - `Error`, `Block`, `Storage`, `Backing<S>`, `Allocator`;
  - `FixedBump` (ported from Spike A);
  - `GrowableArena<B, S>` with private linear `Guard`, private host-heap
    `Vec<SegmentEntry<S>>` metadata, binary-search virtual-offset lookup,
    reset/free, metrics; constructors and methods use the type's `<B, S>`
    generic order;
  - opaque copyable `Mark`, sealed `Scratchable`, `Scratch<A>`, nested
    `Scratch<Scratch<A>>`, `Allocator` / `Scratchable` impls.
- `ballocator_tests.blood` — 31 tests plus private test providers/storage:
  - `TestProvider` holds `view Shared<Mutex<ProviderState>>` so tests observe
    counters before/after free; supports injectable `OutOfMemory` at an alloc
    call, `UnsupportedAlignment` above an align limit, return more than target,
    and provider violations: mode 1 short length, mode 2 low base alignment,
    mode 3 non-power-of-two base alignment, mode 4 fake declared length
    (`u64::MAX - 8` with real bytes only) for `vbase + len` overflow.
  - `OwnedProvider` has owned counters (no `view` field) and is used for
    scratch-over-growable tests because of the Blood lowering bug documented
    below; tests read counters from `back.provider` after `Scratch.finish`.
  - `TestStorage` wraps `std.bytes.Bytes` with configurable declared
    length/base alignment; views use only actual `Bytes`, and declared length
    is separate for provider-violation/overflow tests.
- `bench.blood` — thirteen public `bench_*` functions plus a private benchmark
  provider (`Backing<std.bytes.Bytes>` directly; no duplicate storage wrapper):
  inherent generic and `Allocator` trait unit `with_bytes_mut` benchmarks plus
  alloc/lookup benchmarks.

## Build / test / benchmark commands and results

Run from `spikes/reference-b` on macOS arm64, Blood
`0.0.22 (#609f4152, store vintage #97d9c993)`:

```sh
BLOOD_NO_VERDICT_CACHE=1 nix develop --command env BLOOD_TOOLCHAIN=local blood check
BLOOD_NO_VERDICT_CACHE=1 nix develop --command env BLOOD_TOOLCHAIN=local blood test
nix develop --command env BLOOD_TOOLCHAIN=local blood bench
```

Blood 0.0.28 revalidation (`env BLOOD_TOOLCHAIN=local`, Blood 0.0.28
`#43475fb3`, store vintage `#b6a0044a`): `blood check` ok, `blood test` 31/31
passed, `blood bench` 13/13 ran. Semantics are unchanged; the ownership-rule
bound fix is deviation 12 below. `temp_copy_from` now uses
`Bytes.with_capacity(n)` + `write_spare`/`SpareWriter.push_bytes` instead of
`Bytes.zeroed(n)` + copy, removing the zero-fill pass from inherent
growable/scratch `with_bytes_mut<R,E>`. Representative 0.0.28 medians after
that change: alloc batch ~2.7 ns/alloc fixed vs ~3.4 ns/alloc growable; lookup
~5.1 ns/lookup; inherent `with_bytes_mut` ~3/37/40 ns at 256B and
~3/455/468 ns at 16384B for fixed/growable/scratch; trait unit
`with_bytes_mut` ~4.5–4.8 ns.

Original Blood 0.0.22 results:

- `blood check`: `ok: check`
- `blood test`: `ok listed=0 picked=31 executed=31 passed=31 failed=0
  skipped=0 refused=0`
- `blood bench` (-O3, default run):

| benchmark | median ns/iter | p95 ns/iter | peak RSS |
|---|---:|---:|---:|
| `ballocator.bench_fixed_bump_alloc_batch` | 2600.7 | 2645.2 | 1.5 MiB |
| `ballocator.bench_growable_alloc_batch` | 3208.7 | 3226.4 | 1.5 MiB |
| `ballocator.bench_virtual_offset_lookup` | 1277.4 | 1283.4 | 1.5 MiB |
| `ballocator.bench_fixed_with_bytes_mut_256` (inherent) | 1.96 | 1.97 | 1.5 MiB |
| `ballocator.bench_growable_with_bytes_mut_256` (inherent) | 38.31 | 39.16 | 1.4 MiB |
| `ballocator.bench_scratch_with_bytes_mut_256` (inherent) | 40.18 | 40.49 | 1.4 MiB |
| `ballocator.bench_fixed_with_bytes_mut_16384` (inherent) | 1.96 | 1.98 | 1.5 MiB |
| `ballocator.bench_growable_with_bytes_mut_16384` (inherent) | 595.9 | 600.7 | 1.6 MiB |
| `ballocator.bench_scratch_with_bytes_mut_16384` (inherent) | 595.8 | 603.0 | 1.6 MiB |
| `ballocator.bench_growable_allocator_with_bytes_mut_256` (trait) | 4.44 | 4.48 | 1.4 MiB |
| `ballocator.bench_scratch_allocator_with_bytes_mut_256` (trait) | 4.50 | 4.56 | 1.4 MiB |
| `ballocator.bench_growable_allocator_with_bytes_mut_16384` (trait) | 4.69 | 4.80 | 1.5 MiB |
| `ballocator.bench_scratch_allocator_with_bytes_mut_16384` (trait) | 4.62 | 4.70 | 1.5 MiB |

Benchmark method:

- **Alloc batches** (`bench_growable_alloc_batch` /
  `bench_fixed_bump_alloc_batch`): the growable benchmark preallocates a
  65536-byte segment before the timed loop (one 32-byte allocation followed by
  `reset`, which retains the segment), then runs `while b.step()` with one
  reset plus 1000 allocations of 32 bytes at alignment 8 per step. All 1000
  allocations fit in the retained segment; the timed loop makes no provider
  call, does not grow, and does not call `locate_block` (only current-segment
  metadata/alignment/padding/cursor work plus reset). FixedBump allocates a
  65536-byte capacity once and does the same reset + 1000 allocations per step.
  Approximate per allocation: 2.60 ns fixed vs 3.21 ns growable, i.e. about
  0.61 ns/alloc (~23%) extra steady-state bookkeeping at this batch size.
- **Virtual-offset lookup** (`bench_virtual_offset_lookup`): builds a growable
  arena with 5 segments (page 64; 8 allocations of 64 bytes at alignment 1
  produce segment capacities 64/96/144/216/324 with block counts 1/1/2/3/1),
  then per step performs 256 `GrowableArena.bytes(block)` reads cycling with a
  fixed mask `idx = j & 7` over the 8-block table (no runtime
  division/remainder and no loop-carried index dependency), covering binary
  search of the segment table, live-extent checks, and slicing. Approximate 4.99 ns per lookup including
  loop/index overhead; this is the measured virtual-offset cost on this host,
  not a comparison against intrusive metadata.
- **`with_bytes_mut` isolation**: 256-byte and 16384-byte blocks, one
  callback per step on FixedBump, GrowableArena, and Scratch<GrowableArena>.
  Functions named `bench_*_with_bytes_mut_*` measure the inherent generic
  `with_bytes_mut<R,E>` methods (callback returns `u64`; accumulates in a loop).
  Functions named `bench_*_allocator_with_bytes_mut_*` measure the
  `Allocator.with_bytes_mut` trait unit callback (`|mut [u8]| -> ()`); they
  mutate the bytes per step and read the final bytes after the loop to keep
  loop iterations observable. All callbacks do wrapping-add read-modify-write
  on the first and last byte. One iteration is one full callback call; sizes
  are block sizes. The trait unit path is in-place zero-copy (~4.4-4.7 ns
  regardless of block size for Growable and Scratch<Growable>), while inherent
  generic Growable/Scratch still pay the temp-copy overhead below.
- Copy helpers use `std.slice.copy_bytes(mut dst, src)` for bulk slice copies
  (`temp_copy_from`, `growable_write_back`, `scratch_write_back`), not
  per-byte loops; `std.slice.copy_bytes` returns the copied byte count.
- Benchmark functions are public only for `blood bench`; benchmark
  provider/storage are private.

## Implemented behavior

### `Backing<S>` and `Storage`

- `Storage`: `len`, `base_align`, `view_of`, `view_of_mut`, plus the workaround
  `with_view_mut(mut s, f: |mut [u8]| -> ())` (deviation 2 below).
  Implemented for `std.bytes.Bytes` (base alignment 16) and `TestStorage`.
- `Backing<S>`: `alloc(mut b, bytes, align) -> S fails { Error }` and
  `dealloc(mut b, move segment: S)`; trait header has no `S: Storage` bound
  (deviation 1), every use site keeps `S: Storage`.
- Provider counters observe alloc calls/targets/align, dealloc calls/bytes, and
  configurable failures/violations. Provider `alloc` receives the final growth
  target (not intermediate sequence values); oversized requests make one
  provider attempt. Target/offset arithmetic overflow (`TooLarge`) for growth
  target, alignment padding, or `vbase + target` is decided before calling the
  provider.
- A provider result whose `vbase + actual_len` would overflow is detected after
  `provider.alloc`: the rejected storage is deallocated once and `TooLarge` is
  returned without attaching it; pinned by the fake-declared-length test
  (mode 4).

### `GrowableArena<B, S>`

- Linear via a private `Guard` field (`priv linear struct Guard` in the same
  file); not declared `linear struct`, matching the `SlabArena` guard pattern.
  `free(move)` consumes the guard; `reset(mut)` retains it.
- Constructors and methods use `<B: Backing<S>, S: Storage>` matching
  `GrowableArena<B, S>`; Blood 0.0.22 accepts the forward reference to `S` in
  the bound (see finding 11).
- `with_provider` uses page 4096; `with_provider_page` has
  `requires page_bytes > 0u64` (violation traps `requires_violation`), and is
  lazy: construction performs no provider call or allocation.
- Zero-size allocations validate only `InvalidAlignment` (zero/non-power-of-two)
  and return an empty block with no segment/provider lookup and no segment
  creation; valid alignments up to and including `1 << 63` succeed. Zero-size
  `with_bytes_mut` returns the callback result, propagates callback failures,
  and leaves state unchanged.
- Growth: `grow(c) = c + (c + 1)/2` (checked overflow -> `TooLarge` without
  mutation/provider call); target starts at `page_bytes` for the first segment
  or `grow(previous actual segment len)` otherwise, and is repeatedly advanced
  while `< bytes` (no `max(target, bytes)`). Provider returning > target is
  stored with actual `Storage.len` as capacity and used as the next growth base.
- Segment metadata is a private `Vec<SegmentEntry<S>>` on the host heap,
  entries in allocation order with current last, storing owned `S`, virtual
  base, capacity, used. Global virtual base arithmetic is checked (`TooLarge`).
- Per-allocation alignment: current segment used only when
  `align <= Storage.base_align(current)` and rounded local offset + bytes fits;
  otherwise a new segment requests `align` from the provider (payload offset 0,
  no padding, block offset = segment virtual base). Provider results with
  `len < target`, `base_align < align`, or non-power-of-two `base_align` trap
  (`bounds_check`, deliberate empty-array index).
- `alloc` propagates provider errors unchanged; failure never mutates arena
  state; no retry/fallback. Provider failures injected at provider call
  numbers 1/3/5 (the first/second/third new-segment allocation attempts) and
  oversized failure pin this.
- `bytes`/`with_bytes_mut`: zero-length blocks shortcut to empty (`b""`/empty
  `Bytes` callback view) without segment lookup. Nonempty blocks binary-search
  the segment table, validate against the segment's live `used` extent with
  non-wrapping arithmetic (`local > used || len > used - local`), and trap
  `bounds_check` otherwise. Forged max-length/offset blocks and nonempty access
  on a zero-segment arena trap through this path; zero-length forged blocks
  still shortcut. Earlier segments remain valid; stale blocks inside a reused
  live extent alias by contract; stale blocks outside trap. `with_bytes_mut`
  preserves partial mutations on callback failure; generic callback results
  and failures propagate unchanged.
- `reset(mut)`: keeps the newest segment, sets its `used=0` and `vbase=0`,
  retains capacity/bytes, deallocates all earlier segments exactly once in
  deterministic reverse-allocation order, cannot fail, does not wipe storage;
  old blocks become stale. With zero segments it is a no-op.
- `free(move)`: deallocates all segments including retained once (reverse
  order), releases the guard, drops provider; no `remaining()` metric.
- Metrics: `segments`, `capacity` (sum actual segment lengths), `used` (sum
  segment used cursors).
- `Allocator` implemented for `FixedBump`, `GrowableArena<B, S>`, and
  `Scratch<A>`.

### `Scratch<A>` and sealed `Scratchable`

- `Mark` is an internal sealed `@derive(Copy)` token with private `segments:
  u64`, `used: u64`; only `scratch_mark` produces valid marks for its parent.
- `Scratchable` is a public trait whose ops are declared `priv fn`
  (`scratch_mark`, `scratch_rewind`, `scratch_seal`); `scratch_seal` takes a
  private `ScratchSeal` token type and makes external implementations fail the
  contract check. Implementations in this package use plain `fn`. Implemented
  for `FixedBump` (saves/restores `used`), `GrowableArena<B, S>` (saves live
  segment count + current `used`; rewind pops/deallocates added segments once,
  truncates table, restores earlier used), and recursively for `Scratch<A>`
  (delegates mark/rewind to parent). Rewind assumes its `Mark` came from
  `scratch_mark` for the same parent; invalid marks are unreachable internal
  state, so there are no defensive bad-mark guards or tests.
- `Scratch.start(move parent) -> Scratch<A>` stores parent + start mark +
  private linear guard; `Scratch.finish(move scratch) -> A` rewinds to start
  mark, releases guard, returns parent; cannot fail. Parent is inaccessible
  while owned; Scratch is linear even over affine `FixedBump`.
- `Scratch` delegates `alloc`/`bytes`/`with_bytes_mut` through `Allocator`;
  generic bounds use `?Discard` so linear parents (`GrowableArena`, nested
  `Scratch`) work. Nested `Scratch<Scratch<A>>` mark is the parent's current
  state, so inner finish preserves outer allocations while outer finish
  restores the outer start.
- Scratch blocks are stale after finish; earlier blocks remain valid; earlier
  reused contents are not wiped.
- Tests cover fixed/growable/empty-growable/nested rewind, dealloc counts and
  bytes, earlier valid/stale traps, generic `Allocator` helpers with `?Discard`,
  zero-size callback results/failures, and `?` failure path with `defer`
  finish/free.

### Tests and randomized model oracle

31 tests cover:

- growable lazy construction/no provider call, zero-size alignments/no segment,
  invalid alignment, page-zero `requires_violation`, default 4096 and custom
  pages, zero-size callback result/failure propagation unchanged;
- exact 1.5x growth sequence (`64 -> 96 -> 144`), oversized stepping
  (`64 -> ... -> 216`, `64 -> ... -> 1094`), provider returning extra capacity
  as next growth base;
- provider `OutOfMemory` failures at call numbers 1/3/5 (first/second/third
  segment-allocation attempts) leaving segments/capacity/used/dealloc counts
  unchanged, one-attempt oversized failure, `TooLarge` with no provider
  attempt;
- alignment-triggered new segments and align passed to provider, current
  segment alignment padding, provider `UnsupportedAlignment` propagation,
  provider violation traps (short length / low declared base alignment /
  non-power-of-two base alignment) with no attached segment, and fake declared
  length causing `vbase + len` overflow -> `TooLarge` with rejected storage
  deallocated once, then successful recovery;
- no segment spanning, virtual-offset lookup across 3 segments, exact boundary
  offsets, zero-size access on reset/scratch, stale/out-of-live-extent traps
  through inherent and `Allocator` paths, forged max blocks on FixedBump and
  GrowableArena, nonempty access on a zero-segment arena, and zero-length forged
  block shortcut;
- reset retained capacity/used=0/vbase=0, unwiped contents, dealloc counts and
  total dealloc bytes, earlier segments released once, reuse at offset 0,
  stale blocks; free all segments including retained; zero-segment reset/free;
- callback non-unit result forwarding, callback failure propagation with
  state unchanged and mutations written back, `Allocator` unit callback and
  generic `exercise_allocator<A: Allocator + ?Discard>` over `FixedBump`,
  `GrowableArena`, `Scratch<FixedBump>`, and `Scratch<GrowableArena>`;
- fixed bump regression tests ported from Spike A, including zero-size success
  on full storage for alignments 1/2/4/8/16, zero-size callback failure,
  padding-only `Exhausted` ({capacity 12, used 5, alloc(1,16)}) with unchanged
  state, and callback view lengths equal to `Block.len` for padded/nonzero-
  offset blocks;
- trait `Allocator` direct zero-length `bytes`/`with_bytes_mut` paths (empty
  view invoked, no state change, empty growable/scratch no lookup or provider
  call), forged/stale trait `with_bytes_mut` traps for FixedBump/Growable/Scratch;
- deterministic randomized model oracle (`4` seeds, `140` steps each, seeded
  LCG `x*6364136223846793005 + 1442695040888963407`) mixing alloc/bytes/reset/
  scratch over `GrowableArena<OwnedProvider, TestStorage>` with a control model
  verifying block offsets/sizes, bytes patterns, segments/capacity/used,
  alloc/dealloc counters, reset and scratch rewind/dealloc, stale scratch block
  traps, and earlier-block validity.

## Blood 0.0.22 syntax/API findings and deviations

1. **Generic trait parameter bounds are not supported.**
   `pub trait Backing<S: Storage>` makes calls/impls refuse with
   `[check] unsupported construct: generic_trait`. Workaround:
   `pub trait Backing<S>` with `S: Storage` on every function/impl using it.
   Semantics at all public entry points are unchanged; the trait declaration
   itself lacks the bound.
2. **`Storage.view_of_mut` is read-only through a trait, and trait callbacks
   cannot be generic/fallible.** The planned `view_of_mut(mut s: Self) -> [u8]`
   compiles but writes through its result fail
   (`cannot_mutate_immutable_borrow`). Spike B adds
   `Storage.with_view_mut(mut s, f: |mut [u8]| -> ())` alongside the planned
   methods. Trait method generics are `not_built_yet: trait_call`, and fallible
   closure parameters in trait ops are rejected (`[contract] unsupported
   closure`). Consequently `GrowableArena.with_bytes_mut<R,E>` and
   `Scratch.with_bytes_mut<R,E>` copy the block into a temporary
   `std.bytes.Bytes`, run the callback directly (so generic `R`/`E` propagate),
   and copy mutated bytes back via `defer` (including on failure), using the
   callback write-back path because trait ops cannot forward generic/fallible
   callbacks. Exact copy/alloc/lookup costs are quantified in finding 10.
   Blood's callback/trait limits force copy-based forwarding for generic/
   fallible inherent callbacks; GrowableArena inherent is specialized to use
   one `locate_block` and direct `Storage.with_view_mut` write-back, while the
   in-place trait unit path in GrowableArena uses its own `locate_block` +
   `Storage.with_view_mut` callback (and Scratch trait delegates to it). The
   byte-copy and temp-buffer parts share `temp_copy_from` and
   `std.slice.copy_bytes`.
3. **`Allocator` trait shape.** The planned generic/fallible
   `with_bytes_mut<R,E>` cannot be a trait method (`not_built_yet: trait_call`;
   fallible callback in trait op rejected). The trait uses
   `with_bytes_mut(mut a: Self, block: Block, f: |mut [u8]| -> ())`.
   Concrete `FixedBump`, `GrowableArena`, and `Scratch` retain the full generic
   fallible inherent method signature `with_bytes_mut<R,E>(..., f: |mut [u8]| ->
   R fails E) -> R fails E`. Generic helpers over `Allocator` can allocate,
   read, and run unit callbacks, but cannot run generic-result/fallible
   callbacks through the trait. This is a design decision needed before final
   implementation.
4. **Sealing `Scratchable`.** `@sealed` before a trait is rejected:
   `[load] rejected not_built_yet: trait_call`. A public trait with only
   `priv fn` ops was previously externally implementable (an external type can
   still write plain `fn` impls for private ops), so sealing now uses a required
   private-op method naming a private token type:

   ```blood
   priv struct ScratchSeal { priv token: u8 }
   pub trait Scratchable {
       priv fn scratch_mark(s: Self) -> Mark;
       priv fn scratch_rewind(mut s: Self, mark: Mark);
       priv fn scratch_seal(_s: ScratchSeal);
   }
   ```

   Internal impls add `fn scratch_seal(_s: ScratchSeal) {}`. Temporary external
   workspace probe (copied package as workspace member under the approved temp
   dir, removed afterwards) commands were `blood check` from the temp workspace:
   - external `impl ballocator.Scratchable for FakeParent` lacking
     `scratch_seal`:

     ```text
     [contract] rejected type_mismatch: impl is missing required method `scratch_seal` of trait `ballocator.Scratchable` (ballocator_Scratchable_for_FakeParent) at probe/probe.blood:7:1
     ```

   - trying to name the token `fn scratch_seal(_s: ballocator.ScratchSeal) {}`:

     ```text
     [load] rejected unbound_name: ballocator.ScratchSeal (probe/probe.blood) at probe/probe.blood:10:25
     ```

   - constructing/reading `Mark` fields externally:

     ```text
     [check] rejected privacy_violation: priv struct literal (sealprobe.try_mark_fields) at probe/probe.blood:4:5
     [check] rejected sealed_field_read: segments (sealprobe.read_mark_fields) at probe/probe.blood:8:5
     ```

   - external callers can still use `Scratch.start`/`finish` and a generic bound
     `fn use_scratch<A: ballocator.Scratchable + ?Discard>` on concrete
     allocators (`ok: check`). `Mark` remains public opaque `@derive(Copy)`.
5. **Linear guard pattern.** A private `linear struct Guard` with one `u8`
   field plus private `Guard.new()`/`Guard.release(move)` makes
   `GrowableArena` and `Scratch` linear through a guard field even though the
   structs are not declared `linear struct`; destructuring with wildcard in
   `release` consumes the guard. Compile-time probe results (temporary probes
   removed):
   - forgetting `free` on growable: `linear_not_consumed: linear value `a`
     must be consumed before scope exit`;
   - use after `free`: `use_after_move: use of moved value `a``;
   - forgetting `Scratch.finish`: `linear_not_consumed: linear value `s` must
     be consumed before scope exit`;
   - using parent while owned by Scratch: `use_after_move` on parent;
   - using Scratch after `finish(move s)`: `use_after_move`;
   - `?` failure paths are handled by `defer` finish/free in tests.
6. **Compiler lowering bug with view-holding providers through generic
   Scratch wrappers.** If a provider type contains a `view` field (e.g. the
   shared `TestProvider`), `Scratch.start<A>`/`Scratch.finish` for
   `A = GrowableArena<B, S>` fail at lowering with:
   `[lower] unsupported ownership: BIR ownership rule BorrowedReturn: function
   returns a borrowed register as owned`. A minimal probe confirmed this with a
   `GrowableArena<ViewProvider, PlainStorage>` passed through a generic wrapper.
   Growable-only operations (alloc/bytes/reset/free) work with such a provider.
   Workaround in spike tests: use the view-based `TestProvider` for
   growable-only observability and the owned-counter `OwnedProvider` for
   scratch-over-growable tests. This should be raised as a Blood bug/limitation
   for real providers holding shared state views.
7. **Trap primitives.** There is no public library `trap` primitive with a
   chosen trap code. Provider length/alignment violations (modes 1-3:
   short length, low base alignment, non-power-of-two base alignment),
   stale/out-of-live-range and forged blocks use a deliberate empty-array
   index, pinning `bounds_check` in tests through
   `std.test.TrapChild` / `expect_trap_msg`. `with_provider_page(..., 0)` uses
   `requires page_bytes > 0u64` and traps `requires_violation`. Mode 4
   (fake declared length causing `vbase + len` overflow) is not a trap: it
   deallocates the rejected storage once and returns `TooLarge`. `TooLarge` is
   returned for growth/offset arithmetic overflow rather than trapping.
8. **Origin/escape checks verified.** Temporary `probe_escape.blood` in
   `spikes/reference-b` was checked with `blood check` and then removed (failing
   code is not committed). Probe source:

   ```blood
   namespace ballocator;

   priv struct EProv {}
   impl Backing<std.bytes.Bytes> for EProv {
       fn alloc(mut b: EProv, bytes: u64, align: u64) -> std.bytes.Bytes fails { Error } {
           std.bytes.Bytes.zeroed(bytes)
       }
       fn dealloc(mut b: EProv, move segment: std.bytes.Bytes) {
           let _: u64 = std.bytes.Bytes.len(segment)
       }
   }

   priv fn e_arena() -> GrowableArena<EProv, std.bytes.Bytes> {
       GrowableArena.with_provider_page<EProv, std.bytes.Bytes>(EProv {}, 64u64)
   }

   priv fn escape_grow_view(mut a: GrowableArena<EProv, std.bytes.Bytes>, blk: Block) -> [u8] {
       GrowableArena.with_bytes_mut<EProv, std.bytes.Bytes, [u8], std.Malformed>(mut a, blk, |mut v| -> [u8] { v })
   }

   priv fn escape_scratch_view(mut s: Scratch<FixedBump>, blk: Block) -> [u8] {
       Scratch.with_bytes_mut<FixedBump, [u8], std.Malformed>(mut s, blk, |mut v| -> [u8] { v })
   }

   priv fn grow_view_across_alloc() -> u8 {
       let a = e_arena()
       let blk = GrowableArena.alloc<EProv, std.bytes.Bytes>(mut a, 8u64, 1u64) ?? Block { offset: 0u64, len: 0u64 }
       let v: [u8] = GrowableArena.bytes(a, blk)
       let _next = GrowableArena.alloc<EProv, std.bytes.Bytes>(mut a, 8u64, 1u64) ?? Block { offset: 0u64, len: 0u64 }
       let x = v[0u64]
       GrowableArena.free<EProv, std.bytes.Bytes>(move a)
       x
   }

   priv fn grow_view_across_reset() -> u8 {
       let a = e_arena()
       let blk = GrowableArena.alloc<EProv, std.bytes.Bytes>(mut a, 8u64, 1u64) ?? Block { offset: 0u64, len: 0u64 }
       let v: [u8] = GrowableArena.bytes(a, blk)
       GrowableArena.reset<EProv, std.bytes.Bytes>(mut a)
       let x = v[0u64]
       GrowableArena.free<EProv, std.bytes.Bytes>(move a)
       x
   }

   priv fn grow_view_across_mut() -> u8 {
       let a = e_arena()
       let blk = GrowableArena.alloc<EProv, std.bytes.Bytes>(mut a, 8u64, 1u64) ?? Block { offset: 0u64, len: 0u64 }
       let v: [u8] = GrowableArena.bytes(a, blk)
       let _ = GrowableArena.with_bytes_mut<EProv, std.bytes.Bytes, u64, std.Malformed>(mut a, blk, |mut x| -> u64 {
           x[0u64] = 1u8
           1u64
       })
       let y = v[0u64]
       GrowableArena.free<EProv, std.bytes.Bytes>(move a)
       y
   }

   priv fn grow_trait_view_across_reset() -> u8 {
       let a = e_arena()
       let blk = Allocator.alloc(mut a, 8u64, 1u64) ?? Block { offset: 0u64, len: 0u64 }
       let v: [u8] = Allocator.bytes(a, blk)
       GrowableArena.reset<EProv, std.bytes.Bytes>(mut a)
       let x = v[0u64]
       GrowableArena.free<EProv, std.bytes.Bytes>(move a)
       x
   }

   priv fn scratch_view_across_finish() -> u8 {
       let b = FixedBump.with_capacity(16u64)
       let s = Scratch.start<FixedBump>(move b)
       let blk = Scratch.alloc<FixedBump>(mut s, 8u64, 1u64) ?? Block { offset: 0u64, len: 0u64 }
       let v: [u8] = Scratch.bytes<FixedBump>(s, blk)
       let back = Scratch.finish<FixedBump>(move s)
       let x = v[0u64]
       assert FixedBump.used(back) == 0u64
       x
   }
   ```

   Exact diagnostics (`7 definition(s) refused`):

   ```text
   [access] rejected view_escapes: the closure's result holds an argument it does not take `move`, which its callback contract does not allow (ballocator-reference-b:ballocator.escape_grow_view) at probe_escape.blood:18:109 (expr 4)
   [access] rejected view_escapes: the closure's result holds an argument it does not take `move`, which its callback contract does not allow (ballocator-reference-b:ballocator.escape_scratch_view) at probe_escape.blood:22:90 (expr 4)
   [access] rejected live_view: cannot mutate or move `a` while view `v` borrows it (borrowed at expr 12) — finish using `v` first or `.clone()` it (ballocator-reference-b:ballocator.grow_view_across_alloc) at probe_escape.blood:29:17 (expr 17)
   [access] rejected live_view: cannot mutate or move `a` while view `v` borrows it (borrowed at expr 12) — finish using `v` first or `.clone()` it (ballocator-reference-b:ballocator.grow_view_across_reset) at probe_escape.blood:39:5 (expr 16)
   [access] rejected live_view: cannot mutate or move `a` while view `v` borrows it (borrowed at expr 12) — finish using `v` first or `.clone()` it (ballocator-reference-b:ballocator.grow_view_across_mut) at probe_escape.blood:49:13 (expr 16)
   [access] rejected live_view: cannot mutate or move `a` while view `v` borrows it (borrowed at expr 13) — finish using `v` first or `.clone()` it (ballocator-reference-b:ballocator.grow_trait_view_across_reset) at probe_escape.blood:62:5 (expr 18)
   [access] rejected live_view: cannot mutate or move `s` while view `v` borrows it (borrowed at expr 16) — finish using `v` first or `.clone()` it (ballocator-reference-b:ballocator.scratch_view_across_finish) at probe_escape.blood:73:47 (expr 21)
   ```

   These match the intended compile-time scoped access/lifetime guarantees.
9. **`Vec` metadata and host OOM.** Segment metadata uses `Vec<SegmentEntry<S>>`
   (host-heap metadata growth traps on host OOM; `Vec` has no fallible growth
   API). `SegmentEntry` is private. `with_bytes_mut` temporary copies use
   `std.bytes.Bytes.with_capacity(n)` + `write_spare`/`SpareWriter.push_bytes`
   (no zero-fill; host OOM still traps). Provider `alloc`/`dealloc` themselves
   are user-supplied; this spike uses `Bytes.zeroed` for test/bench provider
   allocation, so those provider segments still zero-fill.
10. **`with_bytes_mut` copy/alloc/lookup cost.** The trait unit callback
    (`Allocator.with_bytes_mut`) now runs in-place:
    - `FixedBump`: direct mutable slice; 0 temp allocations, 0 full-block
      writes/copies, 1 bounds check.
    - `GrowableArena` trait `with_bytes_mut`: 0 temp allocations, 0 full-block
      writes/copies, 1 `locate_block` lookup, then
      `Storage.with_view_mut` slice callback in place; zero-length blocks
      shortcut with no lookup.
    - `Scratch<A>` trait `with_bytes_mut`: delegates directly to
      `Allocator.with_bytes_mut(mut a.parent, block, f)`, so it is zero-copy
      and recursively in-place for FixedBump, GrowableArena, and nested
      Scratch (0 temps; Growable parent pays 1 lookup; no extra scratch copy).

    Inherent generic `with_bytes_mut<R,E>` for GrowableArena and Scratch still
    needs a temp copy because trait ops cannot forward generic/fallible
    callbacks; FixedBump is direct in-place:
    - `FixedBump.with_bytes_mut`: direct mutable slice; zero temp allocations,
      zero block copies/writes, bounds check once.
    - `GrowableArena.with_bytes_mut`: 1 temporary `Bytes` allocation
      (`Bytes.with_capacity(n)` + `write_spare`/`SpareWriter.push_bytes`, no
      zero-fill), 1 `locate_block` lookup, and 2 full-block writes: copy-in
      storage -> temp, and copy-out temp -> storage (callback edits are extra).
      The callback runs on the temp; write-back uses `defer` +
      `Storage.with_view_mut` directly (not the parent `Allocator` trait path).
    - `Scratch<FixedBump>.with_bytes_mut`: 1 temporary `Bytes` allocation
      (same no-zero-fill temp), no segment lookup (bounds checks only), and 2
      full-block writes: copy-in storage -> temp, copy-out temp -> storage via
      the parent `FixedBump` `Allocator` trait callback in place.
    - `Scratch<GrowableArena>.with_bytes_mut`: 1 temporary `Bytes`
      allocation (only the outer Scratch temp), 2 lookups (Scratch
      `Allocator.bytes` -> Growable `bytes`, then the in-place Growable trait
      `with_bytes_mut` -> `locate_block`), and 2 full-block writes (copy-in
      storage -> temp, copy-out temp -> storage in place). Nested
      `Scratch<...<GrowableArena>>` inherent calls use the same 1 temp,
      2 full-block writes, and 2 lookups because Scratch write-back goes
      through the in-place parent `Allocator` trait delegation. Inherent
      generic callbacks run on the copy; trait unit callbacks run in place.
11. **Constructor/method generic order.** Blood 0.0.22 accepts
    `fn with_provider<B: Backing<S>, S: Storage>(...)` despite `S` referenced
    before its binder position; a minimal probe `fn AR.make<B: TT<S>, S>(...)`
    compiled and ran (`ok: check` / test passed). All `GrowableArena`
    constructors, methods, and impl headers now use `<B, S>` matching
    `GrowableArena<B, S>`, and tests/bench call sites use `<B, S>` consistently.
    No compiler limitation was found here.
12. **Blood 0.0.28 `std.Storable` bound for segment storage.** Moving generic
    `S` into `provider.dealloc(move storage)` while mutating the provider now
    fails `cannot_mutate_immutable_borrow` unless Blood can prove `S` owns all
    its data: adding `S: std.Storable` fixes it. `std.Storable` means no
    `view`, slice, closure, or unbounded type parameter; provider-owned segment
    storage meets this by contract. `GrowableArena` constructors, `alloc`,
    `reset`, `free`, and its `Allocator`/`Scratchable` impl headers require
    `S: Storage + std.Storable`; non-deallocation methods and `reference-a`
    remain narrower. Consequence: borrowed-view storage types cannot be used
    as `GrowableArena` segments (consistent with provider-owned storage, but a
    design note if borrowed segments are ever added).

## Open design questions for decision

- **Allocator/Storage trait surface:** accept the unit-callback workaround
  (`Allocator.with_bytes_mut` non-generic/non-fallible, extra
  `Storage.with_view_mut`) with generic fallible inherent methods, or redesign
  the traits once Blood supports generic/fallible trait ops? The copy-based
  `with_bytes_mut` is semantically correct but not zero-copy.
- **Sealed Scratchable shape:** the private `ScratchSeal` token method works but
  adds required private boilerplate to every internal impl; is this the desired
  sealed protocol until Blood supports `@sealed`, or should `Mark`/visibility
  change? Confirmed `Mark` remains opaque but public copyable.
- **Default heap-backed provider / portable fallible backing:** still open
  (`std.bytes.Bytes` traps on OOM and has no fallible allocation; no public
  writable raw page allocator). Spike provides only custom test/bench providers.
- **`Backing<S>` bound workaround:** is `pub trait Backing<S>` without the
  trait-header `S: Storage` bound acceptable (bounds enforced on every use), or
  should the provider protocol use another shape once supported?
- **View-holding providers with `Scratch<GrowableArena<B,S>>`:** the Blood
  lowering `BorrowedReturn` failure means providers holding shared state views
  cannot currently be passed through generic `Scratch.start`/`finish`. Should
  this be tracked as a Blood blocker, and should the library avoid exposing
  providers with stored views/shared handles until fixed?
- **Namespace/layout:** single flat `namespace ballocator` with one library
  file plus `bench.blood` public benchmarks and private tests is convenient for
  the spike; final package file/module layout (and whether benchmark functions
  stay in the shipped package) needs confirmation.
- **Trap semantics/interface:** provider length/alignment violations (modes
  1-3) and block bounds traps share `bounds_check`, while mode 4 fake-length
  overflow returns `TooLarge`; no public error/trap distinction exists for
  provider contract violations. Confirm whether a distinct trap code is
  required if Blood adds a trap primitive.
- **Performance follow-up:** benchmark virtual-offset lookup against the
  intrusive-metadata option, add a growth-path benchmark (current alloc batch
  is steady-state only), and decide whether `with_bytes_mut` copy costs justify
  revisiting the callback contract or a future provenance/raw-access primitive.
