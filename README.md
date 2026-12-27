# Ballocator

A bump allocator library for Blood.

## Status

Design is complete for v0.1–v0.3. Reference implementations are complete under
`spikes/` (validated on Blood 0.0.22; the repo toolchain is now Blood 0.0.25, so
revalidate before final implementation). The final library implementation is
pending user decisions on the open design questions.

- [`DESIGN.md`](DESIGN.md) — agreed API/design decisions and remaining questions
- [`BLOOD_SHORTCOMINGS.md`](BLOOD_SHORTCOMINGS.md) — Blood 0.0.22 gaps and upstream issue/PR status
- [`RESEARCH.md`](RESEARCH.md) — cross-language allocator research synthesis
- [`RESEARCH_PLAN.md`](RESEARCH_PLAN.md) — original research plan
- [`spikes/README.md`](spikes/README.md) — self-contained next-agent handoff: status, revalidation steps, open decisions, and implementation instructions
- [`spikes/reference-a/README.md`](spikes/reference-a/README.md) — Step 1 spike: API probe and `FixedBump`
- [`spikes/reference-b/README.md`](spikes/reference-b/README.md) — Step 2 spike: full v0.1–v0.3 raw design and benchmarks

Planned milestones:

- v0.1 — runtime-sized fixed bump allocator (static bump allocators deferred
  until Blood supports comptime value generics)
- v0.2 — growable bump arena
- v0.3 — scratch allocators over the bump allocators

## License

MIT — see [`LICENSE`](LICENSE). Copyright (c) 2026 Tommy Breslein.
