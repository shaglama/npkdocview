Model: Neon
Date: 2026-12-27

# `shaglama/npkdocview` Phase-0 Bootstrap Checklist

- **Upstream Repository**: `https://github.com/shaglama/npkdocview` (skeleton commit `44b2d8c543f710c2fb505d1315c0097dc992e4af`)
- **Ecosystem Build Tier**: `Tier 3` (Linux-only)
- **Scope**: `28` Work Packages | `12` Frozen Interface Ports | `22` Acceptance Gates

## Included Blueprints
- `research/NPKDOCVIEW-MASTER-BLUEPRINT.md`

## Phase-0 Seeds

Each seed compiles with `npkc --extra-picky=no-wildx`, links and exits `0` at `-O0` and `-O2`. A NIKOS pass covers the calls the seed's harness makes with its fixed arguments; it does not cover every input or Nitpick's own traps (`IntOverflow`, `ShiftRange`, ...). See the header of `scripts/verify_seed.sh`.

- `src/seed/npkdocview_seed.npk`: NIKOS `0` errors, `0` warnings (`70` checks: `42` `Ok`, `28` `Unreachable`)

## Quick Verification Command
```bash
./scripts/verify_seed.sh                  # skips NIKOS, out loud, when it is not installed
./scripts/verify_seed.sh --require-nikos  # CI and before landing
```
