---
name: ballocator blood version update
description: Update ballocator's pinned Blood toolchain — bump flake pins, revalidate the allocator spikes, fix ownership/API breakages, and report std-lib opportunities. Use for Blood version bumps in this repo or when /update-blood delegates to it.
---

# ballocator Blood version update

Inputs: TARGET is the Blood version to move to (if absent, read the latest release tag from https://api.github.com/repos/anomalyco/blood/releases/latest and strip the leading `v`). If /update-blood delegated to you, it supplies TARGET, the extracted Blood source path (with `releases/` notes), the old-skill path, and the updated skill path. Otherwise load the `blood` skill at `~/gearflake/dotfiles/opencode/skills/blood/SKILL.md` and fetch the vTARGET release archive for its release notes. When present, the cache directory `~/Projects/.blood-versions/vTARGET/` holds `source/` release notes, `old-skill/`, `signatures.txt` and `api-diff.txt` for analysis.

Before changing anything, compare the old skill (or the previously pinned version's docs) with the updated skill and read the release notes. Work only in this repository. Check `git status` first and never commit pre-existing unrelated changes.

This repo has no `AGENTS.md`, no root package, no lockfiles, and no version tag convention. `DESIGN.md` is the agreed design: do not edit it without user approval.

If the orchestrator supplied cached hashes (`$HOME/Projects/.blood-versions/vTARGET/pins.env`), run `~/gearflake/scripts/bump-blood-flake.sh <TARGET> .` from this repo root instead of editing `flake.nix` by hand. Otherwise bump the Blood pin in `flake.nix` directly:
- set `version = "TARGET"`
- refresh `sourceHash` with `nix store prefetch-file --unpack --json https://github.com/anomalyco/blood/archive/refs/tags/vTARGET.tar.gz`
- refresh each release asset hash (`macos-arm64`, `linux-x86_64`, `linux-arm64`) with `nix store prefetch-file --json <url>`
- keep SRI `sha256-...` format; leave unrelated dependencies unchanged
- update `flake.lock` only if an input changed

## Verify and fix

Package roots are `spikes/reference-a` and `spikes/reference-b`. Verify from each root:

```sh
nix develop --command env BLOOD_TOOLCHAIN=local blood check
nix develop --command env BLOOD_TOOLCHAIN=local blood test
```

Expected current counts: reference-a 19 passed, reference-b 31 passed; reference-b also runs `blood bench` (13 benchmarks). Read the spike READMEs for current counts.

Breakages here are usually ownership/generic-bound changes in allocator code (e.g. the 0.0.28 `std.Storable` bound in `spikes/reference-b/ballocator.blood`). Fix minimally by tightening bounds or restructuring the borrow path; keep design semantics unchanged.

Update the factual revalidation notes in `README.md`, `spikes/README.md`, `spikes/reference-a/README.md`, and `spikes/reference-b/README.md` (Blood version, test/bench counts, benchmark baselines) when they state the old pin or old verification results. Treat those doc rewrites as beyond a pure bump: include them only if needed for consistency, and do not push if the commit contains them.

Commit the bump and breakage fixes only, staging explicit paths (never `git add -A` over unrelated dirty files). Use a clear message naming the Blood version.

Push only when the commit contains nothing beyond the version bump, repo-required bump bookkeeping, and breakage fixes. Use plain `git push` (git rejects non-fast-forward pushes by default; there is no `--ff-only` push option). If you changed scope, applied refactors, or left required repo bump work undone, do not push; report exactly what remains.

Read-only analysis (do not apply): compare the previously pinned Blood version with TARGET using the release notes and old-vs-new skill diff, then inspect this repo for concrete useful standard-library or language changes — a new std function replacing hand-written code, a new feature simplifying code or removing a workaround, or changed/removed API behavior the project uses. Cite file paths and line numbers, explain the change and benefit, and state explicitly when there are none.

Specific focus: revisit each gap in `BLOOD_SHORTCOMINGS.md` against the new release notes — resolved gaps may let workarounds be deleted. Also note stale benchmark numbers in READMEs.

Report back: check/test commands and results, breakage fixes made, commit hash and push status (or why not pushed and what remains), and the read-only std-lib/language findings.
