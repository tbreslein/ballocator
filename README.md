# Ballocator

A bump allocator library for Blood.

## Status

Design is complete for v0.1–v0.3; reference implementations are planned under
`spikes/` before the final implementation.

- [`DESIGN.md`](DESIGN.md) — agreed API/design decisions and remaining questions
- [`BLOOD_SHORTCOMINGS.md`](BLOOD_SHORTCOMINGS.md) — Blood 0.0.22 gaps and upstream issue/PR status
- [`RESEARCH.md`](RESEARCH.md) — cross-language allocator research synthesis
- [`RESEARCH_PLAN.md`](RESEARCH_PLAN.md) — original research plan
- [`HANDOFF.md`](HANDOFF.md) — implementation orchestration prompt for the next agent

Planned milestones:

- v0.1 — runtime-sized fixed bump allocator (static bump allocators deferred
  until Blood supports comptime value generics)
- v0.2 — growable bump arena
- v0.3 — scratch allocators over the bump allocators

## License

MIT — see [`LICENSE`](LICENSE). Copyright (c) 2026 Tommy Breslein.
