# Current Work — OuroGreet

**Stream:** `docs/1-product-roadmap` (planning only)
**Tracking issues:** `Moins-Technologies-Inc/OuroGreet#1`, `Moins-Technologies-Inc/OuroHub#258`
**Upstream base:** `tuigreet/tuigreet` at `1587ae832582dac339e852041fc95fbdee8fb2df` (`GPL-3.0-only`)
**Updated:** 2026-11-29

## Status

- **Phase:** Product roadmap, architecture, requirements matrix, feature matrix, and owner decision briefs drafted.
- **Code / builds:** None executed yet (`not run` — planning-only branch on **the laptop**; no Cargo builds, tests, commits, or pushes performed here).
- **Upstream files untouched:** `Cargo.toml`, `README.md`, `LICENSE`, `rust-toolchain.toml`, and `crates/*` remain at upstream `1587ae8` until M0 begins.

## Completed Planning Deliverables

- [docs/ourogreet/OWNER-DIRECTIVE.md](docs/ourogreet/OWNER-DIRECTIVE.md) — `GRT-001`..`GRT-020` traceability matrix
- [docs/ourogreet/PLAN.md](docs/ourogreet/PLAN.md) — 9-step architecture and engineering plan
- [docs/ourogreet/ROADMAP.md](docs/ourogreet/ROADMAP.md) — `M0`–`M7` dependency-ordered milestones
- [docs/ourogreet/DECISIONS.md](docs/ourogreet/DECISIONS.md) — confirmed decisions + open decision briefs `OD-1`..`OD-5`
- [docs/ourogreet/RESEARCH.md](docs/ourogreet/RESEARCH.md) — verified upstream & ecosystem research summary
- [docs/ourogreet/README.md](docs/ourogreet/README.md) — documentation index
- [FEATURES.md](FEATURES.md) — feature matrix (`GRT-001`..`GRT-020`, status `Planned`)
- [BUILD-GUIDE.md](BUILD-GUIDE.md) — honest planning-only build/test/install guide
- `.github/ISSUE_TEMPLATE/ouro-feature.yml` and `.github/ISSUE_TEMPLATE/ouro-bug.yml`

## Open Owner Decisions Blocking Later Milestones

1. `OD-1` (blocks `M3`): `ouro-lock` UI stack — recommended Option A (`iced` + `iced_sessionlock`).
2. `OD-2` (blocks `M4`): Biometric orchestration — recommended Option A (`OuroPamSelector` everywhere initially).
3. `OD-3` (blocks `M6`): Visage face unlock gating — recommended Option A (defer live enablement until upstream fixes passive-liveness anti-spoofing).
4. `OD-4` (blocks `M5`): Online YubiKey OTP endpoint & `pam_yubico` replacement — recommended Option A (Rust wsapi 2.0 client with configurable endpoint & offline fallback).
5. `OD-5` (blocks `M1`): Dedicated `/etc/pam.d/greetd-greeter` — recommended Option A.

## Next Steps

1. Independent review of this planning PR and merge into `ouro/main`.
2. Create GitHub milestones (`M0`–`M7`) and issues (`GRT-M0-1`..`GRT-M7-3`) from the prepared payload.
3. Begin `M0` (`GRT-M0-1`, `GRT-M0-2`, `GRT-M0-3`) on **the workstation** for Rust toolchain & Cargo hygiene verification.
