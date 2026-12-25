# Ballocator design decisions

Blood version: 0.0.22. This file records agreed decisions, not proposals. Unresolved
questions are listed at the end.

## Scope

- v0.1: runtime-sized fixed bump allocator. Static (inline compile-time-sized)
  bump allocators are dropped from the milestone until Blood supports comptime
  value generics / generic array lengths.
- v0.2: growable bump arena (one-page initial segment, geometric growth, reset
  retains the largest segment).
- v0.3: scratch allocators over the fixed and growable allocators.
- Typed slices/views and allocator-aware collections are deferred until Blood
  exposes a suitable typed-memory/provenance primitive. Keep a seam between
  allocator mechanics and that future typed layer; do not clone std `Vec`/`String`
  now.

## Raw allocator interface

- Allocation returns an opaque `Block` handle with private `offset`/length fields,
  not a raw address or borrowed slice. Byte access goes through the allocator:
  `bytes(block)` returns a read-only view, and `with_bytes_mut(block, f)` gives
  scoped mutable access inside a callback so no mutable slice escapes and the
  allocator is borrowed for the duration. Optional copy/fill helpers can layer on
  these later.
- Raw addresses/FFI pointers are an optional later escape hatch, not the core raw
  contract.
- `Block` handles are caller-validity-scoped: reset/rewind invalidates affected
  handles by contract. Access is bounds-checked against currently live storage so
  stale handles are memory-safe, though they may alias reused memory. Debug
  scrubbing/poisoning can expose stale reads in tests; no runtime generation table
  in the normal path.
- `Block` is copyable (`@derive(Copy)`) with private fields (`offset`, `len`).
  `bytes(block)` and `with_bytes_mut(block, f)` bounds-check against the
  allocator's live used extent (not full capacity) using non-wrapping arithmetic;
  an out-of-live-range block traps as a programming error. A block from another
  allocator or a stale block still inside the live extent aliases bytes by
  contract and is not detectable at runtime.
- `Block.offset` is a **global virtual byte offset** across backing segments:
  segment 0 covers `[0, cap0)`, segment 1 `[cap0, cap0 + cap1)`, etc.; an
  allocation never spans segments. The allocator's private segment table maps a
  block offset to its segment and checks the segment's live used extent.
  Virtual-base addition is overflow-checked (`TooLarge`). Reset retaining one
  segment rebases it to virtual base 0 (old blocks stale by contract); scratch
  rewind keeps surviving segments' virtual bases. Zero-length blocks shortcut
  access to an empty slice without a segment lookup.
- Growable-arena segment metadata is a private host-heap
  `Vec<SegmentEntry<S>>` table outside provider storage. Each entry keeps the
  owned provider storage `S`, virtual base, capacity, and used cursor; entries
  are in allocation order, current segment last. Metadata representation stays
  hidden. Host-OOM during metadata Vec growth can trap until Blood exposes a
  fallible Vec; benchmark this table against intrusive in-segment metadata
  (option 2) after implementation and revisit if metadata overhead matters.
- `Block` stays `{ offset, len }` for fixed, growable, and scratch allocators so
  handles and access methods are uniform. The global-virtual-offset scheme is
  chosen for its uniformity/safety but is performance-sensitive: benchmark its
  segment lookup against alternatives once implemented and revisit if needed.
- Growable-arena segment policy:
  - initial segment size: configurable page size, default 4096 bytes;
  - geometric growth factor: 1.5x (`grow(c) = c + (c + 1)/2`);
  - lazy first segment: no provider call at construction and zero-size allocations
    do not create a segment; only the first non-empty allocation requests one;
  - growth base: the actual capacity (`Storage.len`) of the most recently added
    segment, not the requested target;
  - next-size function: `grow(c) = c + (c + 1)/2` (integer ceil 1.5x; strictly
    larger for every positive `c`); target begins at `page_bytes` for the first
    segment, otherwise at `grow(previous_actual_capacity)`, and is repeatedly
    advanced with `grow` until it is `>= bytes` for the allocation that needs a
    new segment. Oversized requests therefore stay on the same geometric sequence
    and do not use `max(target, bytes)`. Overflow returns `TooLarge` without
    mutating state.
  - no allocator-level fallback on provider failure: if `provider.alloc(target,
    align)` fails, propagate its error and leave all state unchanged; no exact-fit
    or smaller-segment retry. Growth sizes remain strictly geometric.
- Growable-arena alignment is provider-driven per allocation:
  - validate zero/non-power-of-two -> `InvalidAlignment`;
  - use current segment only when `align <= current_storage.base_align` and the
    rounded local offset plus `bytes` fits;
  - otherwise request a new segment from the provider with the growth-rule
    target and `align`; provider must return storage with `base_align >= align`
    and `len >= target` (violation traps); fresh segment allocation starts at
    payload offset 0 with no padding; `Block.offset` is its virtual base;
  - provider errors (`UnsupportedAlignment`, `OutOfMemory`, ...) propagate and
    leave state unchanged;
  - zero-size growable allocations validate only power-of-two/nonzero
    (`InvalidAlignment`) and return an empty block without consulting a segment
    or provider (no storage guarantee applies yet).
- Growable arena is generic over provider and segment storage:
  `GrowableArena<B, S>` with `B: Backing<S>`, `S: Storage` bounds on
  constructors/methods (type alias/typedefs can hide the pair for callers).
  Constructors: `GrowableArena.with_provider(move provider)` (default 4096
  page) and `GrowableArena.with_provider_page(move provider, page_bytes)`
  (`page_bytes > 0` precondition), both infallible/lazy.
- Growable-arena ownership and lifecycle:
  - `GrowableArena` is a linear resource (private linear guard, as in
    `std.arena.SlabArena`) with a consuming `free(move arena)`.
  - `free` calls `provider.dealloc` for every owned segment (including the
    retained one), closes the guard, and drops the provider; use-after-free and
    forgetting free are compile-time errors.
  - `reset(mut arena)` keeps the newest segment (used=0, virtual base=0, capacity
    retained), calls `provider.dealloc` exactly once for every earlier segment,
    leaves byte contents unwiped, and invalidates old blocks; it cannot fail.
  - reset release order is deterministic but not part of provider semantics.
  - `GrowableArena` public surface:
    - `alloc(mut self, bytes: u64, align: u64) -> Block fails { Error }`
    - `bytes(self, block: Block) -> [u8]`
    - `with_bytes_mut<R, E>(mut self, block: Block,
      f: |mut [u8]| -> R fails E) -> R fails E`
    - `reset(mut self)` and `free(move self)` as recorded above
    - metrics: `segments(self) -> u64`, `capacity(self) -> u64`,
      `used(self) -> u64`; omit `remaining()` because nonzero abandoned tails in
      older segments are counted by `capacity - used` but cannot satisfy a new
      allocation without growth.
  - Providers are expected to be droppable normal values; a provider owning
    linear resources needs a shared/pool handle or a future release hook.
- Note: because actual capacity strictly increases under the growth rule, the
  newest/current segment is always the largest; `reset` can keep the last segment
  with no capacity tie-breaking.

## Failure contract

- Allocating methods use Blood's failure mechanism:
  `fails { ballocator.Error }`.
- Shared error enum variants:
  - `Exhausted`: fixed-capacity storage/scratch-over-fixed has no room.
  - `OutOfMemory`: a backing allocation failed (growable arena growth).
  - `InvalidAlignment`: alignment is zero or not a power of two.
  - `UnsupportedAlignment`: a valid power-of-two alignment exceeds the
    storage/segment's guaranteed base alignment.
  - `TooLarge`: size/alignment arithmetic overflows or exceeds limits.
- Every failure guarantees allocator state is unchanged (cursor, segments, marks,
  and earlier blocks untouched). Failed growth must not attach a partial segment.

- Growable-arena segment backing is a pluggable backing allocator/provider:
  the arena requests segments from a provider that returns owned byte storage or
  `Error.OutOfMemory`; the arena's growth/reset logic and failure handling do not
  depend on a specific host allocator.
- Backing-provider trait contract:
  ```blood
  pub trait Backing<S: Storage> {
      fn alloc(mut b: Self, bytes: u64, align: u64) -> S fails { Error };
      fn dealloc(mut b: Self, move segment: S);
  }
  ```
  `alloc` returns owned storage with `len >= bytes` and `base_align >= align`
  (provider violation traps in the arena); `dealloc` returns the segment to the
  provider (free/pool) and cannot fail. `release` stays reserved for Blood's
  lifecycle/handle convention. A standard heap-backed default provider type/name
  for GrowableArena remains open; tests use a custom provider.

## Fixed bump storage model

- v0.1 fixes the bump allocator as a concrete runtime-sized `FixedBump` with no
  generic storage parameter:
  - `FixedBump.with_capacity(bytes: u64) -> FixedBump` owns heap-backed storage
    (`std.bytes.Bytes`/`buf<u8>`-backed). Capacity is set at runtime; capacity 0
    is allowed. Host OOM during construction traps until Blood has fallible
    allocation (no `fails` on the constructor). Owned storage guarantees
    16-byte alignment, so valid alignments above 16 fail `UnsupportedAlignment`.
  - `FixedBump.from_bytes(move bytes: std.bytes.Bytes) -> FixedBump` adopts
    caller-provided owned storage with no allocation/failure: bytes.len is the
    capacity, used starts at 0, existing contents untouched, alignment 16;
    storage ownership transfers to FixedBump and drops with it.
- The `Storage` trait remains the byte-backing abstraction for owned runtime
  storage, growable-provider segments, and custom/test storage. Borrowed
  caller-buffer storage can be added if Blood's view/mut-slice rules make it clean.
- Allocation validation/order and zero-size rule:
  - validate alignment first: zero or non-power-of-two -> `InvalidAlignment`;
    power-of-two above storage guarantee -> `UnsupportedAlignment` (applies even
    when `bytes == 0`);
  - `bytes == 0` succeeds without consuming capacity or padding (even when full
    or capacity 0) and returns an empty `Block`;
  - non-empty requests round `used` up to alignment, charge padding, and return
    `Block { offset: aligned_start, len: bytes }` with uninitialized memory;
  - `Block.len` is exactly the requested byte count (no overallocation slack);
  - a request that does not fit is `Exhausted` with state unchanged; `TooLarge`
    is reserved for overflow/limits in growth/segment arithmetic.
- Storage types expose a guaranteed minimum base alignment (a power of two,
  at least 1), which is part of the storage contract. Offset-only bump alignment
  is valid only up to that guarantee; a valid alignment above it fails
  `UnsupportedAlignment`, while zero/non-power-of-two fails `InvalidAlignment`.
  Behavior for borrowed storage without a known alignment is still open (it
  would declare alignment 1 unless an API establishes a guarantee).
- `Storage` trait contract:
  - `len(s: Self) -> u64`
  - `base_align(s: Self) -> u64`
  - `view_of(s: Self) -> [u8]` / `view_of_mut(mut s: Self) -> [u8]`
  - whole-buffer views; allocator owns all range/alignment validation and
    sub-slicing. Implementors promise `view_of(s).len == len(s)`, mutable edits
    are visible through read views, storage does not relocate while alive,
    views are contiguous, and `base_align` is a power two at least the actual
    base-address alignment (minimum 1).
- `FixedBump` v0.1 public surface:
  - `FixedBump.with_capacity(bytes: u64) -> FixedBump`
  - `FixedBump.from_bytes(move bytes: std.bytes.Bytes) -> FixedBump`
  - `FixedBump.alloc(mut self, bytes: u64, align: u64) -> Block fails { Error }`
  - `FixedBump.bytes(self, block: Block) -> [u8]`
  - `FixedBump.with_bytes_mut<R, E>(mut self, block: Block,
    f: |mut [u8]| -> R fails E) -> R fails E` (callback may fail; propagates `E`)
  - `FixedBump.reset(mut self)`: rewind to 0, retain storage/capacity, no wipe,
    cannot fail
  - `FixedBump.used(self) -> u64`, `FixedBump.capacity(self) -> u64`,
    `FixedBump.remaining(self) -> u64`
  - `Block.len(self) -> u64`, `Block.is_empty(self) -> bool`
  - no individual free/resize/realloc/alloc_zeroed in v0.1; no explicit `free`
    on `FixedBump` (storage drops with it).
- Note for cleanup: the `Storage` trait/generic storage plumbing can be
  simplified once Blood has comptime value generics (e.g. `StaticBump<N>`),
  because static buffer types can then embed `[u8; N]` directly without a
  wrapper trait. See `BLOOD_SHORTCOMINGS.md`.

- Single-owner concurrency policy: all allocators (`FixedBump`,
  `GrowableArena`, `Scratch`, providers, and storage wrappers) are explicitly
  not thread-safe and must not implement `std.Shareable` or otherwise be shared
  across threads. No internal locks/atomics. One allocator per task/worker;
  concurrent variants/mutex adapters can be separate future types. `Block` is
  `Copy` but access goes through the single owner.
- Shared raw allocator trait: `ballocator.Allocator` with exactly
  `alloc(mut self, bytes, align) -> Block fails { Error }`,
  `bytes(self, block) -> [u8]`, and
  `with_bytes_mut<R, E>(mut self, block, f: |mut [u8]| -> R fails E) -> R fails E`.
  Implemented by `FixedBump`, `GrowableArena<B, S>`, and `Scratch<A>` by
  delegation. No reset/free/metrics/scratch-specific operations in the trait;
  generic linear allocator parameters use `?Discard`. Generic trait method
  closure/origin syntax needs compile validation in the reference implementation.

## Scratch allocator

- `Scratch<A>` is an owning linear wrapper that consumes its parent allocator
  `A` via `Scratch.start(move parent)` and returns it via
  `Scratch.finish(move scratch) -> A` after rewinding to the mark taken at
  `start`.
- A sealed `Scratchable` checkpoint/rewind trait (private token/methods) with an
  opaque copyable `Mark` (`segments`, `used`) backs `start`/`finish`. Implemented
  for `FixedBump`, `GrowableArena<B, S>`, and recursively for `Scratch<A>` so
  nested scratches (`Scratch<Scratch<A>>`) work. `Scratch` always carries a
  linear guard (even over affine `FixedBump`); generic bounds allow linear
  parents via `?Discard`.
- Parent is inaccessible while scratch owns it, so its reset/free/growth can't
  invalidate the mark; `finish` cannot fail. Linear guard/parent ensures finish is
  called (no silent forget).
- FixedBump mark: saved `used`; finish restores it. GrowableArena mark: saved
  live segment count and current segment used; finish deallocates segments added
  since the mark via `provider.dealloc` exactly once, truncates the segment
  table, and restores the earlier segment's `used`.
- Nesting (`Scratch<Scratch<A>>`) works by having Scratch itself provide the
  same checkpoint/rewind operations as its parent. Blocks allocated in scratch
  are stale after finish; earlier blocks remain valid; nothing is wiped.
- Optional scoped/callback convenience and explicit per-scratch reset are
  deferred.
- There is no user-defined Drop/RAII hook in Blood 0.0.22, and stored exclusive
  borrows are unavailable; Scratch does not auto-reset on implicit drop. It is
  an explicit linear terminal scope: `finish(move)` is required/enforced.
  Automatic reset-on-scope-exit would need either a scoped helper around finish
  or upstream language support (see `BLOOD_SHORTCOMINGS.md` gap 7).

## Open questions / implementation validation

- Runtime owned-storage reuse/fallibility details (see
  `BLOOD_SHORTCOMINGS.md` gap 3/5).
- A standard heap-backed default provider for `GrowableArena` (reference spike
  can use a custom/test provider).
- Package/module layout and public namespace organization (e.g. root
  `ballocator` namespace).
- Compile-time validation of trait signatures in reference implementations:
  `Storage` views, `Allocator` generic callback origins, linear generic bounds,
  sealed `Scratchable` / private-op syntax.
- Typed slices/views and allocator-aware collections remain deferred
  (see Scope).
