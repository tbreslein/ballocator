# Blood shortcomings for custom allocators

Observed against Blood 0.0.22. Upstream issue/PR status checked on GitHub on
2026-12-25. This is a working list of gaps that make a library like Ballocator
harder or impossible, workarounds we can use today, and possible Blood changes
(ideas only, not commitments).

## Priority summary

| # | Gap | Current impact |
|---|-----|----------------|
| 1 | No comptime value generics / array-length parameters | Static capacity needs `Storage` type-param + trait workaround |
| 2 | No public typed memory/provenance primitive | Blocks typed allocator API, views, and collections |
| 3 | No public writable raw/page backing allocator (FFI mmap possible) | Blocks portable fallible growable arena backing and owned runtime storage |
| 4 | No public address/alignment inspection of Buffers | Blocks arbitrary alignment, FFI pointer access, raw adapters |
| 5 | Std buffers/`Vec`/`str` are heap-only and non-allocator-aware | Blocks allocator-aware collections and fallible buffer growth |
| 6 | Unsafe/FFI capability leaks into library boundaries | Complicates raw/unsafe adapters for consumers |
| 7 | No user-defined Drop/RAII hook or stored exclusive borrows | Scratch must be an explicit linear `finish` wrapper, not auto-reset on scope exit |

## 1. No comptime value generics / array-length parameters

**Observed.** Blood has fixed arrays `[T; N]` with literal `N`, and `@align(...)`
on types, but generic parameters are type-only (`SurfaceGeneric` has bounds and a
type default; there are no value/const parameters). You cannot write
`StaticBump<N: u64>` or `StaticBump<[u8; N]>` for arbitrary `N`.

**Affects.** A single compile-time-capacity bump type. Also prevents generic
helpers over array lengths and makes std APIs enumerate fixed sizes.

**Upstream.** [#234](https://github.com/anomalyco/blood/issues/234) is open
(`enhancement`, `area/compiler`) and proposes exactly `const` generic parameters
`<const N: u64>` on structs/enums/fns/traits/impls, with `SmallVec<T, CAP>`,
fixed arrays, SIMD and refinement examples. [#863](https://github.com/anomalyco/blood/issues/863)
is open and asks for the narrower first step of accepting a named `const` as a
fixed array size (`[T; KINDS]`). Neither has a linked PR yet.

**Workaround.** `Storage` trait + `StaticBump<S: Storage>`, with inline wrappers
for common capacities and user-defined wrappers containing `[u8; N]`.
Recorded as temporary cleanup in `DESIGN.md`.

**Possible Blood fixes.**
- Comptime/value generic parameters usable in array lengths, e.g.
  `struct Fixed<const N: u64> { bytes: [u8; N], ... }`.
- A built-in array-length generic or trait support so storage traits can be
  implemented uniformly for `[u8; N]`.
- Until then, library-side wrapper types or code generation for common sizes.

## 2. No public typed memory or provenance primitive

**Observed.** Typed memory comes from compiler/std-managed paths:
`provide { std.mem.Arena }` + `std.slice.new<T>`, or `buf<T>`/`str` built-ins.
The slice/buffer constructors (`rt_slice_from_parts`, `region_slice_new`,
`buf_*`, `str_from_utf8_unchecked`, `buf_into_str_unchecked`) are private or
`@intrinsic` sealed to std/compiler. A library cannot turn its own byte storage
into `view T`, `[T]`, `str`, or `buf<T>`.

**Affects.** Typed allocation, borrowed typed views from an allocator, `str`
returns, and allocator-aware collections. Raw v0.1–v0.3 avoid this only by
returning untyped `Block` handles.

**Upstream.** [#4032](https://github.com/anomalyco/blood/issues/4032) is open
(`enhancement`, `area/compiler`): it asks to let a scratch service express which
arena lends its returned slice, with nested-provider escape checks; this is the
closest language-level request for custom arena/provider provenance. It points
back to the broader Odin/Jai discussion
[#3953](https://github.com/anomalyco/blood/issues/3953). [#3687](https://github.com/anomalyco/blood/pull/3687)
is an open (unmerged) PR adding compiler intrinsics `raw_slice_from_parts`,
`raw_slice_mut_from_parts`, `read_unaligned_at`, and `write_unaligned_at` behind
`Cap.Unsafe`; it targets plain/`Storable` data and still does not provide
allocator provenance or owning types. [#1182](https://github.com/anomalyco/blood/issues/1182)
is an open std issue asking for a read-only `[T]`-as-`[u8]` view of plain values;
the maintainer response says the contract and safety boundary are still open.

**Possible Blood fixes.**
- A minimal capability-gated `std.mem` primitive that constructs a typed
  view/slice from allocator storage with provenance and bounds/alignment checks.
- Generalize `provide { std.mem.Arena }` into a provider protocol that libraries
  can implement, so the existing region/escape checker tracks custom allocators.
- Public allocator-backed constructors/APIs for std types (`buf<T>`, `str`) that
  participate in Blood's loan/provenance checks.

## 3. No public writable raw/page backing allocator (mmap/slabs)

**Observed.**
- `std.os.mmap_ro*`, `std.sys.Fs.mmap_ro_os`, and `std.ReadMap` expose read-only
  file mappings (`ReadMap` is linear and provides read views), not general
  writable/anonymous page allocation for allocator segments.
- A package can call libc `mmap`/`munmap` itself through a local `extern service`
  plus `ffi` declaration and access the result via raw pointers under
  `std.Unsafe` (examples in [#1309](https://github.com/anomalyco/blood/issues/1309)
  and [#4157](https://github.com/anomalyco/blood/issues/4157)). That is a
  platform-specific FFI workaround, not a portable safe/fallible std API, and it
  returns a bare `u64`. The runtime itself uses anonymous `mmap` internally for
  Linux/Android per-thread arenas ([#3094](https://github.com/anomalyco/blood/pull/3094),
  merged); it is not exposed to packages as an allocator API.
- `std.rt.arena_alloc`, `std.rt.slab_*`, `buf_alloc_checked`, `cell_alloc_aligned`,
  etc. are runtime internals; `std.rt.*` is sealed outside std/compiler and these
  paths trap on failure/budget limits rather than returning recoverable errors.
- `std.arena.SlabArena` is public and wraps slab allocation, but its `alloc_bytes`
  returns a bare `u64`, has no public writable byte access for arbitrary types, and
  traps on OOM.
- `std.bytes.Bytes`/`Vec`/`buf` backing allocation traps on OOM; there is no
  fallible `reserve`/allocation API to obtain writable heap pages and report
  `Error.OutOfMemory`.

**Affects.** Growable arena segment allocation with our `fails { Error.OutOfMemory }`
contract, runtime-owned fixed bump storage, and any allocator that wants to manage
its own segments/pages (via `mmap`/`VirtualAlloc`/slab or a backing allocator).
Without this, growth either traps instead of reporting OOM or requires
preallocated/borrowed storage only (or a platform-specific FFI mmap backend).

**Upstream.** No issue found asking for a public portable writable/page backing
allocator with fallible results. Related: [#4157](https://github.com/anomalyco/blood/issues/4157)
(open, `area/std`) asks for atomics on `mmap`-mapped raw pointers and confirms
package-level `extern` mmap is possible; [#1309](https://github.com/anomalyco/blood/issues/1309)
(open, `area/std`, `perf`) covers raw `std.ffi.Ptr` access costs and is queued for
`std.ffi` API review; [#532](https://github.com/anomalyco/blood/issues/532) (open,
`area/std`) asks for opt-in 64/128-byte aligned `Vec` allocations and huge-page
advice. Runtime-only mmap work: [#3094](https://github.com/anomalyco/blood/pull/3094)
merged, [#2910](https://github.com/anomalyco/blood/issues/2910) closed, and
[#5309](https://github.com/anomalyco/blood/issues/5309) open (macOS freed-buffer
retention).

**Possible Blood fixes.**
- Public fallible page/backing allocator in `std.mem`: allocate writable storage
  with size/alignment, release it, and expose a safe storage/view handle; map
  anonymous pages or a portable page allocator returning `fails { ... }`.
- A backing-allocator service/protocol that allocators can depend on/provide, with
  user-supplied fallback.
- Fallible `buf`/`Bytes` capacity/reserve APIs at minimum.
- Expose aligned raw allocation with an explicit safety/capability boundary rather
  than forcing libraries through sealed `std.rt` internals.

## 4. No public address/alignment inspection or pointer conversion

**Observed.**
- A library cannot get the base address or runtime alignment of a `[u8]`, `Bytes`,
  or `buf<u8>` through public APIs (`rt_slice_ptr` and related helpers are
  private/sealed).
- `std.ffi.Ptr`/`MutPtr` can be made from a `u64` only under `std.Unsafe` + ffi,
  but there is no public slice-to-pointer or pointer-to-slice conversion; `Ptr.read`
  and `Ptr.write` are limited to `T: std.Copy`.
- Offset-only alignment math can only guarantee alignment up to the backing
  buffer's known base alignment. Plain `[u8; N]` has alignment 1 unless wrapped in
  an `@align(...)` type; `std.bytes.Bytes` documents 16-byte-aligned data.

**Affects.** Supporting over-aligned allocations (e.g. 64/4096-byte alignment
from arbitrary storage), FFI interop, pointer-based escape hatches, and verifying
storage alignment.

**Upstream.** No dedicated issue found for slice base-address/alignment queries
or a general public pointer-to-slice conversion. Related open items:
[#1182](https://github.com/anomalyco/blood/issues/1182) (read-only `[T]` to
`[u8]` view), [#3687](https://github.com/anomalyco/blood/pull/3687) (unmerged raw
slice/unaligned intrinsics under `Cap.Unsafe`), [#532](https://github.com/anomalyco/blood/issues/532)
(opt-in aligned `Vec` allocations), [#1309](https://github.com/anomalyco/blood/issues/1309)
and [#4157](https://github.com/anomalyco/blood/issues/4157) (raw pointer API
shape/perf and atomics on mmap memory).

**Possible Blood fixes.**
- Public `std.mem` query for slice/buffer base address and alignment (possibly
  under an explicit unsafe/capability gate).
- Public aligned allocation/storage constructors with declared alignment.
- Capability-gated slice/view construction from raw parts (with provenance), so
  allocator memory can be exposed to FFI and back.

## 5. Std buffers, `Vec`, and `str` are heap-only and not allocator-aware

**Observed.**
- `std.Vec<T>` wraps built-in `buf<T>`, whose operations bottom out in sealed
  `buf_*` intrinsics using the runtime heap.
- `std.bytes.Bytes`/`Vec` growth uses `reserve` with no fallible variant; allocation
  failure traps.
- `str` is built-in, and there is no public allocator-backed string or constructor
  from custom bytes.
- `std.mem.Arena` is a compiler service with lexical `provide` semantics; a
  library cannot implement or provide an alternative arena for it.

**Affects.** Allocator-aware `Vec`/`String`/maps and reusing std collection code
over custom storage. Also affects fallible OOM behavior when std buffers are used
as backing storage.

**Upstream.** [#2582](https://github.com/anomalyco/blood/issues/2582) is open
(`enhancement`, `area/std`) and directly asks to allow per-collection allocator
selection for `Vec`, starting with `Vec.with_capacity_in<u8>(256, pool)` and a
built-in pool with a safe lifetime model; it cites Rust 1.100's allocator API and
has no linked PR yet. No separate allocator-aware `String` issue found.
[#2208](https://github.com/anomalyco/blood/issues/2208) (open, `area/std`,
`perf`) notes growing `str` copies instead of reallocating; that is a runtime
allocation efficiency issue, not an allocator-parametrization request.
[#531](https://github.com/anomalyco/blood/issues/531) (open, `area/std`) and PR
[#2765](https://github.com/anomalyco/blood/pull/2765) ask for safe disjoint
mutable sub-slices (`split_at_mut`), relevant to scratch/contiguous backing
storage.

**Possible Blood fixes.**
- Make `buf<T>`/`Vec<T>`/string types allocator-parametric (like Rust's
  `Vec<T, A>`) or provide a storage interface for them to target.
- Expose a public fallible allocation/reserve surface on `buf`/`Vec`/`Bytes` and
  constructors accepting an allocator/backing storage.
- Make `std.mem.Arena` extensible as a provider protocol or expose an allocator
  trait integrated with Blood's ownership/region checking.
- Public validated `str` construction from allocator-backed bytes (or an
  allocator-aware string type accepted by `str` views where safe).

## 6. Unsafe/FFI capability boundary is awkward for libraries

**Observed.** Raw pointer operations (`from_raw`, read/write, arithmetic) need
`std.Unsafe` and a package/root `ffi` configuration; a local `ffi` package can
provide it, and external consumers need grants (`allow_ffi`). Even raw read/write
is limited to `Copy` data with no slice/view construction. This makes a normal
library's "unsafe internals, safe API" pattern leak capability/manifest concerns
or restrict utility to `Copy` types.

**Affects.** Any eventual raw-address/FFI escape hatch and any implementation of
typed memory over raw storage before a safe primitive exists.

**Upstream.** No direct issue found about encapsulating `std.Unsafe` inside a
library package. Related API-review items: [#1309](https://github.com/anomalyco/blood/issues/1309)
(maintainer reply says raw pointer/non-null API shape is queued for `std.ffi`
API review), [#4157](https://github.com/anomalyco/blood/issues/4157) (raw-pointer atomics behind `std.Unsafe`), and [#3687](https://github.com/anomalyco/blood/pull/3687)
(new raw-memory intrinsics requiring `Cap.Unsafe`).

**Possible Blood fixes.**
- Make libraries able to encapsulate unsafe memory operations behind a safe,
  checked API without pushing `std.Unsafe`/`ffi` grants to every caller (trusted
  library capability or reviewed allocator/memory interface).
- Preferably remove the need for unsafe FFI in the core by exposing the public
  typed-memory/storage primitives above; keep unsafe only in explicit FFI/adapter
  modules.

## 7. No user-defined Drop/RAII hook or stored exclusive borrows

**Observed.** Blood 0.0.22 has no `Drop` trait/custom destructor hook for user
types, and no stored mutable-borrow/reference-lifetime type; `defer`/`errdefer`
run explicit cleanup calls and linear values must be consumed explicitly
(`linear_not_consumed`). Automatic cleanup in `provide` frames exists only for
vouched standard-library linear sync holders. A library cannot make a scoped
scratch guard automatically rewind/reset its parent when a value goes out of
scope, nor store an exclusive borrow of its parent in a wrapper.

**Affects.** RAII-style scratch scopes over `FixedBump`/`GrowableArena`; automatic
returning a parent after a scope; borrowing-scratch designs without moving the
parent.

**Workaround.** Owning linear `Scratch<A>` that takes the parent by move, exposes
allocator operations, and requires a consuming `finish(move) -> A` that rewinds
and returns the parent; `defer` can call explicit cleanup where the returned
parent need not be recovered.

**Possible Blood fixes.**
- A destructor/drop hook for user-defined affine types or automatic
  cleanup/finalizers for scoped linear guards (including on failure paths).
- First-class scoped borrow handles/lifetimes allowing a scratch guard to hold
  a mutable borrow and auto-close via `defer`/drop semantics.
- A standard scoped-region/capability mechanism extensible by libraries.

## What works today without upstream changes

- Fixed-size bump logic over caller storage: via `Storage` trait + inline wrappers
  and owned/borrowed byte storage (watch alignment guarantees and runtime
  fallibility).
- Growable segment bookkeeping and scratch marks over preallocated/borrowed storage.
- Raw `Block` handles, byte access, reset/rewind, errors, and tests.

## Blocked or degraded today

- Growable arena backing allocation with a recoverable `OutOfMemory` error
  (unless Blood exposes a fallible backing allocator or we accept traps).
- Over-aligned allocations beyond storage's guaranteed alignment without address
  inspection.
- FFI raw pointer/address escape hatch from allocator blocks.
- Typed allocation, `view T`/`[T]` returns, allocator-aware `Vec`/strings, and
  reusing std collections over Ballocator storage.
