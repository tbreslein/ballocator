# Ballocator handoff for the next agent

You are taking over the Ballocator project in `/Users/tommy/Projects/ballocator`.
This file is the complete prompt: start here and proceed in the phases below.

## Mission and current state

Design is agreed for v0.1–v0.3 in `DESIGN.md` (authoritative; do **not** edit it
without the user's explicit approval). Two self-contained reference spikes are
complete in `spikes/reference-a/` and `spikes/reference-b/`, validated on Blood
**0.0.22** with fresh five-angle review rounds:

- `spikes/reference-a/` — Step 1: API/syntax probe + `FixedBump` (`Error`,
  `Block`, `Storage`, `Allocator`). Last result: `blood check` ok, `blood test`
  15/15 passed.
- `spikes/reference-b/` — Step 2: full raw v0.1–v0.3 design (`Backing`,
  linear `GrowableArena<B,S>`, sealed `Scratchable` / `Mark`, `Scratch<A>` over
  fixed/growable/nested, model oracle, 13 benchmarks). Last result:
  `blood check` ok, `blood test` 31/31 passed, `blood bench` 13/13 ran.

The final library has **not** been implemented. The repository toolchain has
since moved to Blood **0.0.25** (`blood 0.0.25`, store vintage `#e480e909`); all
recorded results/diagnostics below are from 0.0.22.

## Files to read first

1. `README.md` — project overview and index.
2. `DESIGN.md` — authoritative API/semantics. Do not edit without approval.
3. `BLOOD_SHORTCOMINGS.md` — Blood 0.0.22 gaps/upstream issue status.
4. `spikes/reference-a/README.md` and `spikes/reference-a/*.blood` — validated
   Step 1 code, syntax findings, probes.
5. `spikes/reference-b/README.md` and `spikes/reference-b/*.blood` — validated
   full design, deviations, probes, benchmark method/results, open questions.

Use the repository Blood toolchain (`nix develop --command blood ...`). Keep
changes in this repo; do not modify `~/Projects/tyxt` or Blood upstream.

## Phase 1 — Revalidate on Blood 0.0.25 (do this first)

From each spike directory run:

```sh
BLOOD_NO_VERDICT_CACHE=1 nix develop --command blood check
BLOOD_NO_VERDICT_CACHE=1 nix develop --command blood test
# reference-b only:
nix develop --command blood bench
```

If diagnostics, compile limitations, probe results, or behavior changed under
0.0.25, record exact new diagnostics/behavior in the relevant spike `README.md`
(and update this file's status/counts if needed) and report them to the user.
Do not guess or silently weaken `DESIGN.md`; document any Blood blocker and the
smallest workaround. If the toolchain fails to run, report the exact blocker.

## Phase 2 — Get the open design decisions before final implementation

The spikes surfaced these decisions; ask the user in one concise batch (with
options and a recommendation each) before implementing the final library:

1. **Trait surface:** keep the Blood workarounds validated in the spikes
   (`Allocator.with_bytes_mut` as a unit callback + generic fallible inherent
   methods on concrete allocators; extra `Storage.with_view_mut` alongside the
   planned but trait-read-only `view_of_mut`), or redesign/wait for Blood
   generic/fallible trait ops? Inherent growable/scratch
   `with_bytes_mut<R,E>` currently pays an O(block) temporary copy/allocation.
2. **`Backing<S>` bound:** accept `pub trait Backing<S>` without the header
   `S: Storage` bound (bounds enforced at every use site), or change shape once
   Blood supports generic trait bounds?
3. **Sealing / `Mark` shape:** accept `pub trait Scratchable` sealed via the
   private `ScratchSeal` token method, with opaque public copyable `Mark`,
   until Blood supports `@sealed` (or change when supported)?
4. **View-holding providers through generic `Scratch<GrowableArena>`:** Blood
   0.0.22 hit a lowering failure (`BorrowedReturn`) when a provider type held a
   `view` field; tests use an owned-counter provider for scratch-over-growable.
   Track as an upstream blocker and constrain such providers, or design around
   it?
5. **Default heap/fallible provider:** no portable fallible std allocation/page
   provider exists in 0.0.22; spikes supply custom providers only. Stay
   provider-only, or plan/add a default provider once Blood exposes a fallible
   writable allocation API? (`FixedBump.with_capacity` also pays `Bytes.zeroed`
   memset for lack of an uninitialized capacity constructor.)
6. **Traps:** with no public trap primitive, provider contract violations/stale
   blocks use a deliberate `bounds_check` trap, and post-provider virtual-base
   overflow returns `TooLarge` after deallocating once. Confirm this error/trap
   split or specify a different contract if Blood adds a trap primitive.
7. **Package/layout:** confirm final namespace/module layout and whether the
   public `bench_*` functions belong in the shipped package.
8. **Representation follow-up:** decide whether to keep global virtual-offset
   block lookup with host-heap `Vec<SegmentEntry<S>>` metadata, revisit against
   intrusive metadata, and whether to reduce inherent `with_bytes_mut` copy
   cost before final implementation.

Do not proceed to final implementation until the user's choices are recorded.
Do not edit `DESIGN.md` unless the user explicitly approves doc changes.

## Phase 3 — Implement the final library

After decisions and a successful 0.0.25 revalidation:

- Build the final Ballocator package/tests/benchmarks from `DESIGN.md` and the
  validated spike code, following the user's engineering principles in
  `AGENTS.md` and the agreed decisions. Keep the spikes unless the user says to
  remove them.
- Preserve documented semantics: failure leaves allocator state unchanged;
  allocator/block contracts, alignment/zero-size rules, growth formula
  `grow(c) = c + (c+1)/2`, virtual-offset blocks, reset/free/scratch rewind/
  dealloc rules, linear guard consumption, sealed scratch semantics, and
  generic `?Discard` bounds.
- Use Blood features appropriately (ownership/views/origins, linear guards,
  `fails`/`?`, `requires`, sealed trait) and document any remaining Blood
  0.0.25 limitation/workaround with exact diagnostics. Flag deviations from
  `DESIGN.md` rather than silently weakening them.
- Tests must cover the Step 1/Step 2 edge cases already pinned in the spikes
  (provider failures/violations, growth sequence/oversized requests, alignment,
  virtual lookup/stale/forged blocks, reset/free/scratch dealloc counts,
  nested scratch, callback errors/results, model oracle, linear failure paths,
  origin/escape constraints) plus final API/package coverage. Run
  `blood check`, `blood test`, and `blood bench`.
- Use the existing orchestration discipline if delegating: at most one
  implementor active at a time; after implementation run fresh read-only review
  rounds with five angles (performance, minimalism, using Blood features well,
  good architecture, engineering principles) until all five report no
  actionable findings in the same round. Consolidate/de-duplicate findings and
  resolve real ones with the implementor.
- Do not commit unless the user asks. Report final paths, exact build/test/bench
  commands and pass counts, any Blood 0.0.25 findings/deviations, review
  outcomes, benchmark numbers, and any remaining decisions/risks.

## Consolidated Blood 0.0.22 findings (revalidate on 0.0.25)

- Trait results are read-only views: `Storage.view_of_mut(mut s) -> [u8]`
  compiles but writes fail `cannot_mutate_immutable_borrow`; callback
  `with_view_mut(mut s, f: |mut [u8]| -> ())` works.
- `Allocator.with_bytes_mut<R,E>` is not expressible as a trait method:
  generic trait methods fail `not_built_yet: trait_call`; fallible closure
  params in trait ops fail `[contract] unsupported closure...`; generic trait
  error rows fail `unbound_name: E is not bound`. Trait workaround is a
  non-generic unit callback; concrete types retain generic fallible inherent
  methods.
- Generic trait header bounds fail (`pub trait Backing<S: Storage>` ->
  `unsupported construct: generic_trait`); use `Backing<S>` with `S: Storage`
  on uses.
- `@sealed` fails `not_built_yet: trait_call`; public traits with only `priv
  fn` ops were externally implementable. Sealing workaround: required
  `priv fn scratch_seal(_s: ScratchSeal)` naming a private token; external
  impls fail `impl is missing required method scratch_seal`. `Mark` fields are
  opaque (`privacy_violation`/`sealed_field_read`).
- Generic linear helpers need `?Discard` (`<A: Allocator + ?Discard>`).
  Private `linear struct Guard` field enforces consumption
  (`linear_not_consumed`, `use_after_move`).
- Closure failure forwarding uses literal `fails E`; trait failure rows use
  braces (`fails { Error }`); non-failing generic callbacks need explicit type
  args (e.g. `<(), CallbackErr>`); `requires page_bytes > 0u64` traps
  `requires_violation`. No public trap primitive: deliberate empty-array index
  traps `bounds_check`; `assert` traps `assertion_failed`. `ffi: Ffi {}` is
  needed for `TrapChild` trap tests.
- Origin/escape checks compile-enforced: returning a callback view fails
  `view_escapes`; keeping views live across reset/alloc/mutation/finish fails
  `live_view`.
- Lowering bug: providers with a `view` field passed through generic
  `Scratch.start`/`finish` for `GrowableArena` fail `[lower] unsupported
  ownership: BIR ownership rule BorrowedReturn...`. Tests use an owned-counter
  provider for scratch-over-growable.
- `std.bytes.Bytes` lacks an uninitialized length/capacity constructor in
  0.0.22; `with_capacity` uses `Bytes.zeroed`.

## Review fixes already applied in the spikes

Both spikes passed five fresh five-angle review rounds. Main fixes made along
the way: mask-based alignment arithmetic; shared alignment-padding helper;
shared live-range validation with deliberate bounds trap; single alignment
owner; private generic test helper using asserts; linear `?Discard` and
storage-mutability callback probes pinned as tests; removed unreachable
bad-`Mark` guards/tests (sealed trait + opaque mark make invalid marks
unreachable); observable model-oracle zero-size and linear failure-cleanup
tests; trait `with_bytes_mut` in-place/zero-copy paths with trait benchmarks;
removed duplicate `BenchStorage`/dead metrics/duplicate helpers/tautological
assertions; fake-length provider test for virtual-base overflow dealloc-once;
non-power-of-two alignment violation; forged/stale trait block traps;
FixedBump padding-only overflow and callback view-length parity tests; README
cost/benchmark/probe/claim corrections; external `ScratchSeal` probe; origin/
escape probes with exact diagnostics; constructor generic order aligned to
`<B,S>`.

## Benchmark snapshot (Blood 0.0.22, arm64 macOS, `blood bench` -O3)

Representative run (varies slightly; exact recorded table is in
`spikes/reference-b/README.md`):

- Growable steady-state alloc batch (1000×32B after preallocating 65,536B; no
  growth/provider call/lookup in loop): ~2.5 ns/alloc fixed vs ~3.1 ns/alloc
  growable (~0.6 ns/alloc metadata/alignment overhead).
- Virtual-offset lookup (8 blocks across 5 segments, 256 reads/iter including
  loop/index overhead): ~5 ns/lookup; not compared with intrusive metadata.
- Inherent generic `with_bytes_mut<R,E>` (temporary copies for growable/
  scratch): 256B fixed ~2 ns, growable ~38 ns, scratch ~40 ns; 16384B fixed
  ~2 ns, growable ~592–596 ns, scratch ~595–600 ns.
- `Allocator.with_bytes_mut` trait unit callback (in-place): ~4.5 ns at both
  256B and 16384B for growable and scratch.
