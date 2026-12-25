# Ballocator research synthesis

Snapshot: December 2026. Findings are from two agents per language (API/ecosystem and
implementation/tests). Versions move quickly: Rust 1.100 stabilized the core
`Allocator` API in November 2026; bumpalo notes are 3.20.4 plus `main`; Zig is
master commit `18ce961`; Odin master `4a2547a`; C3 master `309cd58`; D is Phobos
2.114 (still `std.experimental.allocator`); C++ wording is the current draft with
libstdc++/libc++/Boost `develop` implementation notes. Re-check specifics before
freezing compatibility claims.

## Executive conclusions

1. **Split raw bytes+alignment from typed helpers.** The most portable core interface
   takes a size and alignment (plus old layout/alignment for resize) and returns
   storage; typed allocation, slices, strings, and container adapters sit on top.
   C++ PMR has the cleanest form of this split; Rust's `Layout` bundles the two.
2. **Three lifecycles are not one operation.** Keep distinct:
   - individual release/resize (often unsupported or top-most-only for bump allocators),
   - checkpoint/rewind (scratch; LIFO scope or token),
   - reset retaining capacity, and full release/destroy.
   Names like "free_all" or "reset" hide materially different retention policies
   across the surveyed libraries.
3. **Retaining the largest segment is a strong, unusual policy.** Bumpalo documents
   "keep the largest" but actually keeps the current/last chunk; Zig keeps tails that
   may not be largest and resizes them; Odin retains the first block or pools all
   fixed blocks; C3's dynamic arena currently pools every page; C++ `release()`
   frees every upstream chunk; D drops the whole child list. We must define exactly
   what "largest" means (largest ever, largest currently used, tie-breaking, behavior
   when a later smaller segment is allocated) and test it explicitly.
4. **Geometric growth is not universal.** Bumpalo doubles with halving fallback on
   allocation failure; Zig grows about 1.5x with an exact-fit retry; C++ uses 1.5
   (libstdc++) or 2 (libc++); Odin/C3 dynamic arenas use fixed or demand-sized blocks.
   The plan's one-page initial segment + geometric growth is our policy to specify
   and test, including oversized requests and failed backing allocations.
5. **Scratch checkpoints need unforgeable, stack-disciplined tokens.** Only Odin's
   arena temp marks and the compiler-internal D `RegionPos` expose checkpoint/rewind.
   Public D/C++/Zig/Rust stable APIs do not. Raw saved offsets can be misused across
   arenas or orderings; Blood linear/region-scoped types can make pairing and
   staleness part of the API.
6. **Destruction is the biggest semantic fork.** Bumpalo, Zig, Odin, C3, and C++
   monotonic resources do not run value destructors on reset/release. Rust typed-arena
   drops all values only when the arena drops; bumpalo's `Box`/collections run
   destructors individually; C++ containers destroy elements before deallocation.
   Blood must decide whether Ballocator allocates raw storage only or owns typed values
   with some drop policy, especially for linear/resource-bearing types.
7. **Make allocation failure explicit and distinguishable at the core.** Rust uses
   `Result<_, AllocError>` with aborting collection methods; Zig uses one
   `error{OutOfMemory}`; Odin/C3 have small error enums; C++ throws from `memory_resource`
   and has fallible raw pool APIs; D returns null. Blood should separate capacity
   exhaustion, backing OOM, arithmetic overflow, invalid size/alignment, and unsupported
   operations where practical, and choose one fallible core plus optional aborting helpers.
8. **Zero-size/ZST and alignment rules must be chosen once.** Zig bypasses the allocator
   for zero-size requests and returns an aligned dangling pointer; bumpalo returns an
   aligned dangling pointer without touching chunks; C3 rejects zero at the interface;
   D allows null; C++ leaves zero allocation unspecified/mostly distinct pointer.
   Over-alignment is supported by bumpalo, Zig, Odin, modern C++ PMR, and Rust layouts;
   libstdc++/libc++ use different header placement/rounding and over-alignment strategies.
9. **Thread safety is opt-in or per-type.** Most bump arenas are unsynchronized.
   Rust bumpalo is `Send + !Sync`; Zig's arena allocation is thread-safe if the child is
   but reset/deinit are not; Odin has separate synchronized virtual arena and
   `Mutex_Allocator`; C3 leaves synchronization to wrappers/TLS; C++ PMR is not
   thread-safe; D uses `SharedRegion`/`ISharedAllocator`.
10. **Allocator-aware collections need an explicit propagation rule.** Rust puts the
    allocator in the collection type (`Vec<T, A>`); Zig containers take an allocator per
    operation; Odin uses `context.allocator` plus allocators stored in dynamic arrays;
    C3 containers store an `Allocator` and use explicit `mem`/`tmem` defaults; C++ uses
    `allocator_traits`/`uses_allocator`/PMR propagation; D's std containers are not
    allocator-aware. Rust 1.100 stabilizes `Vec<T, A>` but not `String`, maps, or
    `collect` for custom allocators, so expect staging of collection support.

## Cross-language comparison

| Aspect | Rust (1.100 + bumpalo) | Zig | Odin | C3 | C++ (PMR/allocator model) | D |
|---|---|---|---|---|---|---|
| Core interface | `Allocator` trait: allocate/deallocate `Layout`, provided grow/shrink, `Result<NonNull<[u8]>, AllocError>` | `Allocator` handle+vtable: alloc/resize/remap/free with len, alignment, ret_addr; `error{OutOfMemory}` | `Allocator{procedure,data}` with mode enum + size/align/old ptr/old size; error enum | `Allocator` interface: acquire/resize/release, optional error; aligned variants separate | `allocator_traits<A>`/`Allocator<T>` or PMR `memory_resource::allocate(bytes, align)` virtual; throws | `IAllocator`: allocate/alignedAllocate/expand/reallocate/deallocate/deallocateAll/owns/empty; `void[]`; null failure |
| Fixed-capacity bump | No std fixed-buffer bump; bumpalo is chunked (limit can bound growth) | `FixedBufferAllocator` over caller `[]u8`, end index, top-only free | `mem.Arena` over `[]byte`; `virtual.Arena.Buffer` embeds header in caller buffer | `ArenaAllocator` over `char[]`, per-allocation header | `monotonic_buffer_resource` with optional caller initial buffer + upstream | `Region`/`BorrowedRegion`/`InSituRegion`, caller or embedded storage |
| Growable bump | bumpalo chunks from global allocator | `ArenaAllocator` chunk list from child allocator | `virtual.Arena` growing list; `Dynamic_Arena` fixed pages + out-of-band | `BackedArenaAllocator` inline+spill pages; `DynamicArenaAllocator` page list | `monotonic_buffer_resource` upstream chunks | `AllocatorList` of `Region`s from factory |
| Growth strategy | 2x current capacity, halving fallback if backing fails; 4096-rounding at large sizes | ~1.5x previous + exact-fit fallback; first chunk not forced to page | virtual: `max(request, min_block)`, commit heuristic; dynamic: fixed 64 KiB blocks | dynamic: `max(configured, need)`; no geometric growth | libstdc++ 1.5x, libc++ 2x; implementation-defined; headers/rounding affect usable capacity | user factory decides (examples fixed size) |
| Reset retains | current/last chunk (docs say largest; not guaranteed after fallback) | tail node of used and free lists, resized toward previous capacity; not necessarily largest | virtual retains first block; dynamic pools all blocks | dynamic pools all pages (doc says first); backed retains inline buffer | caller initial buffer only if provided; frees all upstream chunks; resets next size | Region retains its single chunk; AllocatorList frees all children |
| Individual free | bumpalo: no-op except last; grow copies if needed | only newest allocation; shrink older does not reclaim; resize only last | only last allocation for in-place resize; free is unsupported for mem.Arena | only top allocation releases; older release true/no-op behavior varies | `deallocate` no-op in monotonic; pool frees fixed-size chunks | `Region.deallocate` only most recent; others false |
| Scratch / checkpoint | Stable: none; bumpalo `main` has unsafe raw checkpoints; bump-scope/fastarena crates | Arena has no nested checkpoint; only reset modes | `mem.Arena_Temp`/`virtual.Arena_Temp` begin/end, LIFO asserts; `Scratch` is rolling wrap, not checkpoint | `@pool`/temp allocator scoped push/pop; no arbitrary user token | lexical fresh monotonic resource; no checkpoint token | Standard: none; dmd internal `Region` has `savePos`/`release` |
| Destruction on reset | None; bumpalo Box/collections drop values individually; typed-arena drops at arena drop | None | None | None | PMR dealloc is no-op; container destroys elements; monotonic doesn't call destructors | `dispose` destroys; allocator reset just moves pointers |
| Collections | `Vec<T,A>` stable; `String`/maps not yet; bumpalo collections borrow `&Bump` | Unmanaged containers take allocator per call; managed wrappers deprecated | `context.allocator`/`temp_allocator`; dynamic arrays store allocator; slices don't | Containers store allocator; explicit init/tinit; `mem`/`tmem` TLS defaults | PMR containers + `polymorphic_allocator`; propagation via uses_allocator; copy/swap pitfalls | std containers not allocator-aware |
| Thread safety | bumpalo `Send`, `!Sync`; `Global` allocator types vary | Alloc thread-safe if child supports; reset/deinit not; separate threadSafe FBA | mem arenas unsynchronized; virtual arena atomics+mutex; `Mutex_Allocator` wrapper | arenas unsynchronized; TLS mem/tmem; Tracking wrapper has mutex | PMR monotonic not thread-safe | ordinary not thread-safe; Shared variants/ISharedAllocator |
| Zero-size / ZST | Allocator accepts ZST, collections bypass; bumpalo aligned dangling ptr, zero bytes consumed | bypasses vtable, aligned dangling ptr; zero-bit create/free/remap no-ops | virtual arena returns nil,nil; mem arena may consume padding | interface requires size > 0; helpers return null for zero; no Type[0] | allocate(0) unspecified; libstdc++ uses 1 byte for distinct pointers | `allocate(0)` may return null; no standard guarantee |

## Language notes and source anchors

### Rust and bumpalo

- Stable `Allocator` trait (Rust 1.100, Nov 2026): `allocate(&self, Layout) ->
  Result<NonNull<[u8]>, AllocError>` and `unsafe fn deallocate(&self, ptr,
  Layout)`, with provided `allocate_zeroed`/`grow`/`grow_zeroed`/`shrink`.
  `Vec<T, A>` has `new_in`/`with_capacity_in`/`allocator()`; `Box<T, A>` supports
  `new_in`. `String`, maps, and collection `collect()` for custom allocators are
  not stable yet. Sources: [Allocator](https://doc.rust-lang.org/stable/std/alloc/trait.Allocator.html),
  [Rust 1.100 release](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/),
  [Vec APIs](https://doc.rust-lang.org/stable/std/vec/struct.Vec.html).
- bumpalo 3.20.4: `Bump<const MIN_ALIGN = 1>`; `alloc`, `alloc_slice_copy`,
  `alloc_slice_clone`, `alloc_str`, `alloc_layout`, `alloc_with`, plus `try_*`
  variants; `reset(&mut self)` requires unique access; `alloc` returns `&mut T`
  borrowing the bump; collections (`bumpalo::collections::{Vec,String}`) and
  `bumpalo::boxed::Box` borrow/hold the bump; `Send` but not `Sync`. Chunks have
  a footer at the end, bump downward; new chunk target is 2x capacity with
  successive halving fallback; ZSTs return aligned dangling pointers without
  touching chunks; reset keeps the current chunk, not necessarily largest.
  Limits (`set_allocation_limit`) only govern new chunks and are indistinguishable
  from OOM. `Bump::new()` allocates no chunk until first use. Sources:
  [Bump docs](https://docs.rs/bumpalo/latest/bumpalo/struct.Bump.html),
  [v3.20.4 lib.rs](https://github.com/fitzgen/bumpalo/blob/v3.20.4/src/lib.rs),
  [CHANGELOG](https://github.com/fitzgen/bumpalo/blob/main/CHANGELOG.md).
- Checkpoint ecosystem: `bumpalo` `main` has unreleased unsafe raw checkpoints;
  `bump-scope` provides child scopes with checkpoint/reset_to and owning
  `BumpBox`; `fastarena` offers safe `checkpoint`/`rewind(&mut self, cp)`.
  `typed-arena::Arena<T>` is single-type, no reset/checkpoint, drops at arena drop.
  Sources: [bump-scope](https://docs.rs/bump-scope/latest/bump_scope/),
  [fastarena](https://docs.rs/fastarena/latest/fastarena/), [typed-arena](https://docs.rs/typed-arena/latest/typed_arena/struct.Arena.html).
- Tests worth adapting: bumpalo `test_reset` (post-reset allocation reuses old end),
  `quickchecks.rs` random size/alignment/reset/limit model,
  `oom_instead_of_bump_pointer_overflow`, `small_size_and_large_align`,
  `force_new_chunk_fits_well`, `try_alloc.rs` failure injection, `allocator_api.rs`
  grow/shrink preservation and alignment changes, `alloc_fill.rs` zero-length and
  failed-init rewind, ZST concurrency regression from GHSA-j7wg-xg3h-2pr6.
  Bumpalo's `main` unreleased fix (#365) is a useful bug lesson: failed init after
  a new checkpoint chunk could leak exponentially growing chunks.

### Zig

- `std.mem.Allocator` is a two-word handle with vtable (`alloc`, `resize` returning
  bool, `remap` returning optional pointer, `free`); every operation carries length,
  alignment, and call-site address; all errors collapse to `error{OutOfMemory}`.
  Zero-sized requests bypass the vtable and return aligned dangling pointers;
  zero-bit create/free/remap are no-ops. `Allocator` is passed explicitly; modern
  containers are unmanaged (no allocator stored), deprecated managed wrappers exist.
  Sources: [Allocator.zig](https://github.com/ziglang/zig/blob/18ce961fca33704095d3d09ddbc34703164812d0/lib/std/mem/Allocator.zig).
- `ArenaAllocator` state is used/free chunk lists; each chunk has node header with
  size bitpacked with resizing flag and end index. Growth target is previous
  capacity + request + 16, then +50%, even-rounded; if that allocation fails it
  retries exact fit. `reset(mode)` modes: `free_all`, `retain_capacity`,
  `retain_with_limit`; retains tail of used list and tail of free list (up to two
  chunks), resizing/shrinking toward retained capacity; reset reports failure
  while leaving arena usable. `resize` only extends newest chunk; `free` only pops
  newest allocation. Sources:
  [ArenaAllocator.zig](https://github.com/ziglang/zig/blob/18ce961fca33704095d3d09ddbc34703164812d0/lib/std/heap/ArenaAllocator.zig).
- `FixedBufferAllocator` is just buffer + end index; alignment padding is consumed;
  non-last frees are no-ops; shrink non-last reports success without reclaiming;
  grow only last; reset sets end index to 0; separate `threadSafeAllocator()` uses
  CAS and must not be mixed with plain allocator. Sources:
  [FixedBufferAllocator.zig](https://github.com/ziglang/zig/blob/18ce961fca33704095d3d09ddbc34703164812d0/lib/std/heap/FixedBufferAllocator.zig).
- `std.testing.SafeAllocator` tracks leaks, double-free, mismatched lengths/alignment,
  foreign allocator use, optional write-after-free checks; `checkAllAllocationFailures`
  reruns a test with each allocation index failed. Tests to adapt: generic
  `testAllocator`, `testAllocatorAligned`, `testAllocatorLargeAlignment`,
  `testAllocatorAlignedShrink`; FBA `reset` and `reuse memory on realloc`; Arena
  `reset with preheating`, `reset while retaining a buffer`, exact-fit fallback,
  threaded fuzz with backed failure injection. Sources:
  [SafeAllocator.zig](https://github.com/ziglang/zig/blob/18ce961fca33704095d3d09ddbc34703164812d0/lib/std/heap/SafeAllocator.zig),
  [testing.zig](https://github.com/ziglang/zig/blob/18ce961fca33704095d3d09ddbc34703164812d0/lib/std/testing.zig).

### Odin

- `Allocator` is `{procedure, data}` with mode enum (`Alloc`, `Free`, `Free_All`,
  `Resize`, `Query_Features`, `Query_Info`, `Alloc_Non_Zeroed`, `Resize_Non_Zeroed`);
  `size == 0` is a no-op; alignment must be power of two; default alignment 16 on
  64-bit; `Mutex_Allocator` and `Tracking_Allocator` compose as wrappers. Allocators
  are explicit parameters often defaulting to `context.allocator`; `context.temp_allocator`
  is thread-local default scratch; `make`/dynamic arrays store allocator, slices and
  strings do not. Sources:
  [alloc.odin](https://github.com/odin-lang/Odin/blob/4a2547a34b21a37615d1b800aea5021c1959f91b/core/mem/alloc.odin),
  [allocators.odin](https://github.com/odin-lang/Odin/blob/4a2547a34b21a37615d1b800aea5021c1959f91b/core/mem/allocators.odin).
- `mem.Arena` is caller buffer + offset; `arena_alloc_bytes_non_zeroed` aligns
  absolute address and checks padding/size with overflow-safe ordering; `free_all`
  sets offset=0 but keeps `peak_used`, no zeroing; `Free` unsupported. Temp memory:
  `begin_arena_temp_memory`/`end_arena_temp_memory`, saved offset + temp_count, nested
  LIFO. `virtual.Arena` supports growing/static/buffer modes; growing uses blocks with
  page-committed grow heuristic, not geometric segment doubling; reset keeps first
  block; temp marks free newer blocks and zero rewound range; synchronized by default.
  `Dynamic_Arena` uses fixed 64 KiB blocks plus out-of-band allocation; reset pools
  blocks in `unused_blocks`. `mem.Scratch` is a rolling buffer that resets to 0 when
  next allocation doesn't fit, silently invalidating old allocations; oversized go to
  backup allocator and are leaked until scratch free. Sources:
  [allocators.odin](https://github.com/odin-lang/Odin/blob/4a2547a34b21a37615d1b800aea5021c1959f91b/core/mem/allocators.odin),
  [virtual/arena.odin](https://github.com/odin-lang/Odin/blob/4a2547a34b21a37615d1b800aea5021c1959f91b/core/mem/virtual/arena.odin),
  [overview](https://odin-lang.org/docs/overview/#allocators).
- Tests to adapt: `test_align_bumping_block_limit`,
  `test_large_minimum_block_size`, `test_virtual_arena_static_reset_to_forward`,
  `test_virtual_arena_temp_end_without_block`, `test_scratch_memory_reuse`,
  `test_mem_resize.odin` (preservation, re-align move, scratch leaked resize,
  shrink-in-temp), `test_core_mem_leaks.odin` (huge request table, OOM injection,
  multiplication overflow), dynamic arena per-allocation failure injection and
  exhaustive alignments 1..64, virtual arena eight-thread randomized tests.
  Source links are pinned in the raw research reports at
  [Odin tests](https://github.com/odin-lang/Odin/tree/4a2547a34b21a37615d1b800aea5021c1959f91b/tests/core/mem).

### C3

- `Allocator` interface: `void*? acquire(sz size, AllocInitType, sz alignment = 0)`,
  `void*? resize(void* ptr, sz new_size, sz alignment = 0)`, `void release(void* ptr,
  bool aligned)`. Failure errors `OUT_OF_MEMORY` / `INVALID_ALLOC_SIZE`; `size > 0`
  required at interface level; aligned helpers are separate and must pair with aligned
  free; convenience `*_try` vs aborting `!!` wrappers; zero-size wrappers return null.
  Sources:
  [alloc.c3](https://github.com/c3lang/c3c/blob/309cd58fe7a20f4000083ff92e117b0bfdd1ee1e/lib/std/core/alloc.c3).
- `ArenaAllocator` is fixed `char[]`, with per-allocation size header before payload,
  alignment padding consumed; `mark() -> sz`, `reset(mark)`, `clear()`, `release` only
  top-most allocation; `resize` only last block in place, otherwise allocate-copy.
  `BackedArenaAllocator` has inline buffer + page list, mark/reset frees pages after
  mark, inline poisoning in safe builds. `DynamicArenaAllocator` uses pages with min
  128 bytes, new page `max(page_size, need)`, reset moves all pages to unused list
  (docs claim only first retained—mismatch at inspected commit). `TempAllocator` +
  `@pool` are scoped temp; push/pop pool with reserve headroom, fallback implementation
  and platform Vmem variant. Collections store allocator and use explicit
  `init(mem)`/`tinit()`; `mem`/`tmem` are thread-local aliases; allocator-first
  convention. Sources:
  [arena_allocator.c3](https://github.com/c3lang/c3c/blob/309cd58fe7a20f4000083ff92e117b0bfdd1ee1e/lib/std/core/allocators/arena_allocator.c3),
  [dynamic_arena.c3](https://github.com/c3lang/c3c/blob/309cd58fe7a20f4000083ff92e117b0bfdd1ee1e/lib/std/core/allocators/dynamic_arena.c3),
  [temp_allocator.c3](https://github.com/c3lang/c3c/blob/309cd58fe7a20f4000083ff92e117b0bfdd1ee1e/lib/std/core/allocators/temp_allocator.c3).
- Tests are thin for arena: only error-path arena test; backed arena reset/destroy
  ASAN smoke; dynamic arena resize/alias/release-top tests; temp nested pool tests;
  leak assertion helper. High-value gaps to cover ourselves: exact capacity,
  header/padding, alignment, backing OOM, stale release, growth boundaries, scratch
  reserve/fallback/nesting, leak checking. Issue #3378 was a real exact-full release
  bug fixed recently—add regression for it.

### C++

- Standard allocator model: `Allocator<T>` has `allocate(n)`/`deallocate(p,n)`,
  rebound via `allocator_traits::rebind_alloc`, optional `allocate_at_least` (C++23,
  returns pointer + count >= n), `construct`/`destroy` hooks; failure throws
  `std::bad_alloc`/`bad_array_new_length`; `allocate(0)` unspecified. PMR separates
  `memory_resource::allocate(bytes, alignment)` from containers:
  `polymorphic_allocator<T>` stores `memory_resource*`; uses-allocator construction
  propagates resource to nested elements; copy uses default resource, unequal swap is
  UB, resource must outlive users. Sources:
  [Allocator requirements](https://en.cppreference.com/w/cpp/named_req/Allocator),
  [allocator_traits](https://en.cppreference.com/w/cpp/memory/allocator_traits),
  [memory_resource](https://en.cppreference.com/w/cpp/memory/memory_resource),
  [polymorphic_allocator](https://en.cppreference.com/w/cpp/memory/polymorphic_allocator),
  [P0401R6 allocate_at_least](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0401r6.html).
- `std::pmr::monotonic_buffer_resource` starts with optional caller buffer and/or
  initial upstream size; new chunks from upstream `max(bytes, next_buffer_size)`,
  growth implementation-defined; `do_deallocate` no-op; `release()` frees all upstream
  chunks, retains/reuses caller initial buffer, resets next size; not thread-safe.
  libstdc++ uses 16-byte trailing header, 64-byte chunk rounding, 1.5x growth, default
  initial 128 words; libc++ bumps downward from 4-word footer, 2x growth, default
  1024 bytes, over-aligned chunks allocated with requested alignment. Boost.Pool is a
  fixed-size free-list pool (not monotonic; block doubling, release_memory/purge_memory,
  natural alignment only), useful for release/purge and lifetime/thread tests only.
  Sources:
  [monotonic_buffer_resource](https://en.cppreference.com/w/cpp/memory/monotonic_buffer_resource),
  [libstdc++ memory_resource.cc](https://github.com/gcc-mirror/gcc/blob/master/libstdc++-v3/src/c++17/memory_resource.cc),
  [libc++ memory_resource.cpp](https://github.com/llvm/llvm-project/blob/main/libcxx/src/memory_resource.cpp),
  [Boost.Pool](https://github.com/boostorg/pool/blob/develop/include/boost/pool/pool.hpp).
- Test ideas from libstdc++/libc++: exact chunk growth sequences and after-release
  reset of growth; `allocate_with_initial_size` across 1..1e6; alignment sweep with
  misaligning allocations between; over-aligned request then normal request; null
  upstream failure leaving arena consistent and release freeing only successful chunks;
  overflow request cannot wrap to small success; zero-byte repeated allocations
  distinct; no-op deallocate makes no upstream calls; release reuses initial buffer.
  ASan container annotations can false-positive on vector in stack buffer; keep
  allocator invariant tests separate from container tests.

### D

- `std.experimental.allocator` uses `IAllocator` with `void[]` returns and explicit
  sizes (no per-block header by contract; wrong size/allocator is UB), `allocate`,
  `alignedAllocate`, `expand`, `reallocate`, `deallocate`, `deallocateAll`, `owns`
  (ternary yes/no/unknown), `empty`, `goodAllocSize`; `allocate(0)` may be null;
  `make`/`dispose` handle construction/destruction; fallible raw returns null, `make`
  returns null on OOM; allocator state passed explicitly or stored in objects;
  `.instance` for stateless; `theAllocator`/`processAllocator` TLS/global defaults.
  Sources:
  [IAllocator](https://dlang.org/library/std/experimental/allocator/i_allocator.html),
  [package.d](https://github.com/dlang/phobos/blob/master/std/experimental/allocator/package.d).
- Actual building blocks: `Region` is fixed bump from one parent chunk, alignment
  padding charged, `deallocateAll` rewinds/retains chunk; `BorrowedRegion` borrowed
  storage; `InSituRegion` embedded storage; `SharedRegion` atomic CAS; `AllocatorList`
  is growable via factory-created Regions, MRU search, `deallocateAll` destroys all
  children; `ScopedAllocator` is scope-lifetime freeing each allocation individually,
  not LIFO bump. There is **no** standard `ArenaAllocator`, `ScratchAllocator`, or
  `RegionAllocator`. Checkpointing exists in compiler-internal `dmd.root.region.Region`:
  `savePos() -> RegionPos` + `release(pos)` sets chunk index/offset, chunks retained for
  reuse, no ordering checks. Sources:
  [building_blocks](https://dlang.org/phobos/std_experimental_allocator_building_blocks.html),
  [region.d](https://github.com/gcc-mirror/gcc/blob/master/libphobos/src/std/experimental/allocator/building_blocks/region.d),
  [dmd region.d](https://github.com/dlang/dmd/blob/master/compiler/src/dmd/root/region.d).
- Tests/harness: `testAllocator` in Phobos `common.d` asserts alignment power-of-two,
  non-overlap, zeroed, aligned allocation, expand/reallocate invariants,
  `owns` behavior, and `deallocateAll -> empty`; region tests expand/free and
  grow-down; allocator_list node reuse; compiler Region savePos/release. Useful
  patterns: hand-written tracking allocator asserting no live allocations, module
  stats collector.

## Blood-side constraints and opportunities (from prior Blood research)

- `provide { std.mem.Arena }` is a lexically scoped, compiler-managed per-thread bump
  stack. `std.slice.new<T>` and other `needs { std.mem.Arena }` functions allocate
  slices that cannot escape the block (`region_escape_return`); no named handle or
  explicit reset. Good for scratch/scoped allocation idioms, but we cannot borrow its
  state as an object through the standard API.
- `std.arena.SlabArena` is an explicit resettable raw bump allocator: 1 MiB segments,
  `alloc_bytes(bytes, align) -> u64`, `reset` frees overflow segments and rewinds base,
  linear `free`; metrics `segments/used/capacity`. Its API exposes only raw `u64`
  addresses; no public typed-slice/object constructor.
- `std.arena.Arena<Id, T>` is unrelated to bump allocation: a dense typed-ID table
  backed by a `Vec`, with `clear()` retaining capacity.
- Standard `Vec`/`String`/maps are heap-allocated and take no allocator parameter.
  Blood has `std.ffi.Ptr`/`MutPtr` but `from_raw` requires `std.Unsafe`;
  `@intrinsic("rt_slice_from_parts")` and `@intrinsic("region_slice_new")` are used
  internally/privately. We need to decide whether Ballocator can/ought to use compiler
  intrinsics or an allocator service, or whether we need Blood language/std support
  for typed slices over raw memory. This is a prerequisite for any typed bump API.

## Consolidated test matrix to adapt

### Shared arithmetic, alignment, and allocation contract

- Exact fit, one byte short/over; failed allocation leaves cursor and all state unchanged.
- Alignment sweep `1..4096` (plus over-aligned requests) from deliberately misaligned
  bases; verify pointer alignment and that padding is charged consistently; exact
  capacity accounting including any header.
- Huge requests and arithmetic overflow: `MAX`, `MAX - align + 2`, size multiplication,
  segment-size doubling; never wrap into success; return explicit error or documented trap.
- Zero-size/ZST: establish one convention and test all allocator kinds: whether offset
  moves, whether pointer is non-null and aligned, whether backing allocation is touched,
  zero-length slices/strings, zero-length resize/free.
- Backing allocation failure injected at every internal allocation/resize/segment
  metadata point; old allocations remain intact; retry works; no leaks; distinguish
  capacity exhaustion from backing OOM.
- Reset/rewind invariants and reuse addresses; repeated cycles stable; stale handles
  rejected or invalidated per design; whether bytes are cleared (normal vs debug scrub).

### v0.1 fixed-size bump allocators

- Static-capacity and runtime-capacity construction; capacity 0/1/small/page/oversized;
  runtime buffer ownership rules (borrowed vs owned/free on destroy).
- Inline storage alignment and capacity loss due to header/first-alignment; misaligned
  caller buffers.
- Exact boundary allocations, top-only release/resize if offered, metrics (`used`,
  remaining, capacity) and no-allocation guarantees.
- Reset with live/freed chunks; buffer remains reusable; free/destroy ownership behavior.

### v0.2 growable bump arena

- First segment one page; exact geometric segment size sequence; oversized request gets
  its own segment (and updates growth capacity appropriately); growth factor consistency.
- Pointers from all earlier segments remain valid across growth; new segment alignment.
- `reset` frees exactly every segment except the selected retained segment (define
  largest-ever/largest-used/current; tie rule; later smaller segment case); retained
  segment reused without backing calls; repeated grow/reset cycles no leaks; forced
  backing failure during growth and reset; possible exact-fit fallback if adopted.
- Segment metadata accounting; no hidden allocation before first allocation (if adopted).

### v0.3 scratch allocators

- Checkpoint/rewind over both fixed bump and growable arena, including checkpoints
  before/after growth and across segment boundaries.
- Nested LIFO checkpoints: rewind to outer discards inner; rewind inner restores exact
  cursor/segment state; abandon/reopen after rewind; checkpoint at zero; rewind at same
  point no-op; out-of-order, double-end, and stale-after-reset rejected (compile-time
  via linear token or runtime error/trap, defined and tested).
- Reuse of rewound space; mixed-size alignment after rewind; live scratch prevents
  invalidating operations; escape/copy-to-outer behavior; no destructor surprises.

### Later: typed values and collections

- Destructor-exactly-once tests for container operations (push/pop/clear/truncate/
  replace/drop), move/copy/reset behavior, failed construction/initialization unwind.
- Random model oracle mixing sizes, alignments, reset, growth, checkpoints, backing
  failures against a reference cursor/segment model.
- Sanitizer/poison debug mode checks and optional concurrency/compile-fail linearity
  checks.

## Design questions to settle together before coding

1. **Core allocator contract and Blood type-system shape.**
   - Raw bytes+alignment interface (like C++ PMR/Odin) with typed helpers, or typed
     generic allocator trait/interface first (like Rust `Allocator<T>`)? Static generic
     dispatch vs runtime vtable/any-like handle?
   - How do allocator handles express ownership/borrowing and linearity? Does an
     allocator live as a value with `mut`/linear operations, as a capability in
     `needs`, or as a reference embedded in collections?
   - Prerequisite: how does Ballocator obtain typed values/slices from its own raw
     buffers in Blood? Compiler intrinsic, new std API, `std.Unsafe`, or raw-only
     first version? This affects every milestone.
2. **Allocation result and metadata.**
   - What does allocate return (raw address, typed slice, handle with size/layout)? Does
     it return capacity (allocate_at_least) and require layout on free?
   - Are individual `deallocate`/`resize` in the base interface at all, or separate
     capability traits? For bump allocators, is top-only rewind/resize exposed?
   - Zero-size and ZST rule; alignment validation/failure; maximum size/overflow policy.
3. **v0.1 fixed bump API.**
   - Two explicit types vs one generic over storage/backing; static inline storage
     layout in Blood; runtime buffer lifetime (borrowed slice vs owns allocation) and
     who frees it; header/padding overhead; reset/free method names; metrics.
4. **v0.2 growable arena policy.**
   - Page size (Blood/host page? 4 KiB vs 16 KiB? configurable?); growth factor
     1.5x vs 2x; oversized requests; alignment of segments; fallback when backing
     allocation fails (halve target/exact-fit or fail cleanly?).
   - Exact reset retention: "largest" meaning and tie rule; what if current segment
     smaller than largest; does reset reset growth size; what happens to segment
     metadata and accounting; can reset fail?
5. **v0.3 scratch design.**
   - Explicit checkpoint token (linear/affine, arena-tied) vs scope-based API (enter/exit
     blocks, `defer`-like guard) vs both. How is token invalidation after rewind/reset
     enforced? Does scratch allocate through its own allocator interface layered over
     parent bump, or is it a guard/context that redirects child allocations?
   - Rewind semantics for live values/collections; does a live checkpoint pin segments
     / prevent reset/growth trimming; escaping scratch results (copy/allocate into parent).
6. **Value lifetime and destruction.**
   - Raw memory only (caller handles construct/destroy) or typed owning allocation with
     drop integration? If typed, what happens on reset/rewind/scratch end and what types
     are allowed (Copy, Drop-enabled, linear resources)? Do we support uninitialized
     allocation and fallible initialization rewind?
7. **Failure and diagnostics.**
   - Error type with distinct causes (capacity exhausted, backing OOM, invalid size/
     alignment, unsupported, overflow) vs one allocation error; fallible core + explicit
     aborting helpers; debug scrubbing/poisoning/leak detection hooks behind build flags.
8. **Threading.**
   - Per-type thread-confinement (e.g., non-shareable ownership) vs shared atomic bump
     variants vs wrapper (mutex). Where does thread-safety live in the type?
9. **Allocator-aware collections.**
   - Whether to reexport/wrap std `Vec`/`String` and how allocator state is carried
     (type parameter vs field vs explicit argument); propagation on clone/move/swap;
     provenance checks so allocations return to the right allocator; stage containers
     after core allocators or alongside v0.1.
10. **Package layout and naming.**
   - Namespace/modules for allocator interface, fixed bump, growable arena, scratch,
     errors, and collection wrappers; public vs private API and testability hooks.
