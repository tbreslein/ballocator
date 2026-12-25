# Ballocator plan

## Goal

Create `ballocator`, a Blood allocator library whose API and allocators are
informed by bumpalo and other systems languages' allocator abstractions. The
library should use Blood's ownership, region, and type-system features well
rather than imitating Rust mechanically.

## Milestones (tentative; API design follows research)

- **v0.1 — fixed-size bump allocators**
  - Static (capacity known at compile time) and runtime-sized variants.
  - Typed allocation, alignment, reset, and metrics/inspection basics as the
    design requires.
- **v0.2 — growable bump arena**
  - Starts with one page and grows geometrically.
  - `reset` frees every segment except the largest, which is retained and reused.
- **v0.3 — scratch allocators**
  - Layered on the fixed bump allocator and the growable bump arena.
  - Mark current position on entry; reset to the mark when the scratch ends.
- **Later, after v0.3**
  - Allocator-aware strings/vectors if needed; likely by wrapping/re-exporting
    std types with an allocator reference, to be decided from the research.
  - Decide whether to add fallible allocation, allocation failure policies,
    thread-safety, or additional allocators.

## Step 0 — Research

Research these six languages with two subagents each (one API/ecosystem angle,
one implementation/test angle):

1. **Rust** — bumpalo, the Rust allocator API, plus typed-arena/allocator-api2
   where they clarify patterns or tradeoffs.
2. **Zig** — `std.heap` allocators, especially `ArenaAllocator`,
   `FixedBufferAllocator`, and allocator interface conventions.
3. **Odin** — `core:mem` allocators and arena/scratch patterns.
4. **C3** — allocator interface and standard-library allocator implementations.
5. **C++** — `std::pmr` (`memory_resource`, `monotonic_buffer_resource`,
   `polymorphic_allocator`), `allocator_traits`, and Boost pool/allocator
   precedents where relevant.
6. **D** — `std.experimental.allocator` building blocks (`IAllocator`,
   `ArenaAllocator`, `ScratchAllocator`, `RegionAllocator`, etc.), added because
   it has unusually direct analogues to scratch and growable bump allocators.

Go, Swift, Nim, and C are not getting dedicated agents because they do not have
a comparable first-class user-facing allocator abstraction; we will fold in any
relevant precedent if it surfaces.

### Agent A — API and ecosystem

Cover:

- Public types, traits/interfaces, constructors, and core methods for bump,
  arena, fixed-buffer, and scratch allocators.
- How typed allocation, borrowing/lifetimes/ownership, reset/clear/free, and
  checkpoint/scratch semantics are expressed.
- Alignment, zero-sized types, zero-byte allocations, fallible allocation, and
  allocation-failure behavior.
- Integration with strings/vectors/collections and any allocator parameter or
  context-passing convention.
- Documentation, stated design rationale, and known limitations.
- Concrete API examples from primary sources and links to exact docs/source/tests.

### Agent B — Implementation and tests

Cover:

- Data structures and algorithms: headers, alignment rounding, pointer math,
  inline/static storage, segment layout, anisotropic/geometric growth choices,
  free/reset strategy, retain-largest-segment behavior, and zero-copy reuse.
- Ownership/drop/destructor behavior, thread-safety or concurrency properties,
  and safety invariants the API relies on.
- Test-suite inventory and high-value cases: wraparound/overflow, bad alignment,
  exhaustion, growth boundaries, reset reuse, scratch nesting, ZSTs, drop
  behavior, double-free/use-after-reset hazards, concurrency, and property/fuzz
  tests.
- Benchmarks, perf goals, and known bugs or limitations documented in source,
  issues, or release notes.
- Concrete source links and snippets for test cases we should adapt, plus a
  shortlist of tests that fit Blood's capabilities.

## Synthesis and next step

1. Consolidate the 12 reports into a cross-language comparison and research
   notes in this repo.
2. Extract concrete design decisions and edge cases for Ballocator, then design
   the Blood API together before implementation.
3. Build a couple of reference implementations to pressure-test the design.
4. Guide the user through the final implementation with tests.

## Outcome

Research is consolidated in [`RESEARCH.md`](RESEARCH.md). One correction to the
pre-research hypothesis: Phobos has no standard `ArenaAllocator`, `ScratchAllocator`,
or `RegionAllocator`; its closest pieces are `Region`, `BorrowedRegion`,
`InSituRegion`, `AllocatorList`, `ScopedAllocator`, and the compiler-internal
`dmd.root.region.Region` checkpoint API.

The agreed API/design decisions are in [`DESIGN.md`](DESIGN.md), with Blood
toolchain/upstream gaps in [`BLOOD_SHORTCOMINGS.md`](BLOOD_SHORTCOMINGS.md).
Reference implementation orchestration is in [`HANDOFF.md`](HANDOFF.md).
