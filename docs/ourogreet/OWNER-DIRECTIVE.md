# OuroGreet Owner Directive & Requirements Traceability Matrix

**Date:** 2026-11-29
**Tracking issues:** `Moins-Technologies-Inc/OuroGreet#1`, `Moins-Technologies-Inc/OuroHub#258`
**Upstream baseline:** `tuigreet/tuigreet` (`1587ae832582dac339e852041fc95fbdee8fb2df`, GPL-3.0-only)
**Target platform:** Linux `x86_64` only

This document records the confirmed owner requirements for **OuroGreet** and traces every requirement (`GRT-001`..`GRT-020`) to its milestone, GitHub issue key, and verification gate. Open design questions are kept separate in [DECISIONS.md](DECISIONS.md) and are never pre-decided here.

## Confirmed Scope Summary

- **Repository & Licence:** Public GitHub fork of `tuigreet/tuigreet` under `GPL-3.0-only` (retains upstream licence and attribution; never claims FCL; never links private `libs/shared/*` crates).
- **Branch Model:** `main` mirrors upstream (`tuigreet/tuigreet` `master`); `ouro/main` is the protected product branch (merge-only); feature work branches from `ouro/main`.
- **Capabilities:**
  1. `greetd` session login (`ouro-greet` TTY greeter).
  2. Wayland screen locking (`ouro-lock`) preserving the running Hyprland/Wayland session via `ext-session-lock-v1`.
  3. All sleep types (`Suspend`, `Hibernate`, `HybridSleep`, `SuspendThenHibernate`) plus power actions via `logind` D-Bus with lock-before-sleep delay inhibitor.
  4. Fingerprint authentication via `fprintd`.
  5. Phased YubiKey authentication: offline FIDO2 touch/PIN first, then online Yubico OTP validation, then offline HMAC-SHA1 challenge-response and PIV/smartcard later — always preserving offline operation and password fallback.
  6. Visage face unlock on **the workstation** only, with honest disclosure of `v0.5.1` passive-liveness spoof failure and ~2.27 s median latency, gated by owner assurance policy.

## Requirements Traceability Matrix

| Req ID | Requirement | Milestone | Issue Key(s) | Verification Gate |
|---|---|---|---|---|
| `GRT-001` | Public `GPL-3.0-only` fork governance, `main`/`ouro/main` branch model, 7-day delayed upstream sync workflow, disabled upstream `release.yml`, intact GPLv3 attribution | M0 | `GRT-M0-1` | Sync decision unit tests pass; `release.yml` verified disabled; `LICENSE` & SPDX check pass |
| `GRT-002` | Ouro Rust toolchain & Cargo hygiene (`1.100.0` pin, `rust-version = "1.100"`, unused-deps deny, 7-day publish cooldown, `cargo-deny`, hub-tier hooks) | M0 | `GRT-M0-2`, `GRT-M0-3` | `cargo check` + negative unused-dep test + `cargo update --dry-run` cooldown check on workstation; leak-guard clean |
| `GRT-003` | Shared `ouro-greet-core` library crate decoupling `greetd` IPC, PAM conversation state machine, and `logind` client from UI frontends | M1 | `GRT-M1-1` | Unit tests for state machine transitions; `cargo clippy --all-targets -- -D warnings`; `cargo doc --no-deps` |
| `GRT-004` | `greetd` login and multi-step PAM UX in `ouro-greet`, including explicit hardware-wait rendering for `AuthMessageType::Info` prompts (`OuroPamSelector`, `pam_u2f`, `pam_fprintd`) | M1 | `GRT-M1-2` | Mock `greetd` integration tests covering chooser -> `Info` wait -> `Secret`/PIN -> `Success`/`AuthError` |
| `GRT-005` | Dedicated `/etc/pam.d/greetd-greeter` reference configuration and owner decision so greeter startup never triggers user biometric/hardware prompts | M1 | `GRT-M1-3` | Owner decision `OD-5` recorded; PAM reference doc reviewed by two independent reviewers |
| `GRT-006` | Secret hygiene and structured `tracing` (`zeroize` on all secret buffers; never log passwords, PINs, OTPs, PAM responses, or biometric data) | M1 | `GRT-M1-1`, `GRT-M1-2` | Redaction/no-secret log tests with synthetic secrets; static audit of `tracing` call sites |
| `GRT-007` | `logind` D-Bus power client (`zbus >= 6.0`, `tokio` feature, no `async-io` conflict) with `CanSuspend`/`CanHibernate`/`CanHybridSleep`/`CanSuspendThenHibernate` capability checks | M2 | `GRT-M2-1` | Private mock D-Bus integration tests for all four `Can*` states (`yes`, `no`, `challenge`, `na`); `cargo-deny` clean |
| `GRT-008` | Expose all sleep types (`Suspend`, `Hibernate`, `HybridSleep`, `SuspendThenHibernate`) plus Shutdown/Reboot in `ouro-greet` and `ouro-lock`, gated by `Can*`, with greeter polkit docs | M2, M3 | `GRT-M2-2`, `GRT-M3-2` | UI action filtering tests against mock `logind`; polkit rule reference reviewed |
| `GRT-009` | `logind` sleep delay inhibitor (`Inhibit("sleep", ..., "delay")`), `PrepareForSleep` handling, and `Session.Lock` / `SetLockedHint` lifecycle primitives | M2 | `GRT-M2-3` | Mock `logind` signal tests verifying FD hold until lock ack and release before sleep |
| `GRT-010` | Wayland session locker (`ouro-lock`) using `ext-session-lock-v1` to lock and preserve a running Wayland/Hyprland session (UI stack per `OD-1`) | M3 | `GRT-M3-1`, `GRT-M3-2` | Spike `GRT-M3-1` pass + owner decision `OD-1`; `ouro-lock` lock/unlock cycle test on headless sway |
| `GRT-011` | Multi-output coverage, hotplugged monitor locking, fail-closed crash semantics, and race-free lock-before-sleep inhibitor handoff | M3 | `GRT-M3-2`, `GRT-M3-3` | Headless sway multi-output + hotplug + kill-client fail-closed test + `PrepareForSleep` ordering test |
| `GRT-012` | Headless Wayland (`sway`) protocol and visual verification harness for `ouro-lock` run on **the workstation** (never live session or laptop) | M3 | `GRT-M3-3` | Workstation headless sway harness passes with real test counts and zero live-session outputs |
| `GRT-013` | First-class offline FIDO2/U2F (`pam_u2f`) touch and PIN authentication in `ouro-greet` and `ouro-lock`, with mandatory password fallback | M4 | `GRT-M4-2` | Simulated PAM conversation tests for FIDO2 touch, PIN, unplugged key, timeout, and password fallback |
| `GRT-014` | First-class fingerprint (`fprintd`) authentication with exclusive-claim conflict prevention (`OD-2`) and suspend/resume `fprintd` recovery docs | M4 | `GRT-M4-1`, `GRT-M4-3` | Owner decision `OD-2` recorded; mock `fprintd`/PAM conflict-avoidance tests; suspend/resume runbook |
| `GRT-015` | Online YubiKey OTP validation (wsapi 2.0) without archived `pam_yubico` / EOL `yubico-val`, preserving offline operation and password/FIDO2 fallback (`OD-4`) | M5 | `GRT-M5-1`, `GRT-M5-2` | Owner decision `OD-4` recorded; mock wsapi 2.0 HMAC/nonce/TLS tests + network-down fallback test |
| `GRT-016` | Visage face unlock integration for **the workstation**, gated by `OD-3` with honest disclosure of `v0.5.1` spoof failure & ~2.27 s latency, non-blocking UI, and password fallback | M6 | `GRT-M6-1`, `GRT-M6-2` | Owner decision `OD-3` recorded; mock PAM slow-verify (2.5 s) + cancel-to-password UI test |
| `GRT-017` | Offline YubiKey HMAC-SHA1 challenge-response authentication via maintained Rust `yubikit` (never archived `pam_yubico`), preserving password fallback | M7 | `GRT-M7-1` | Unit/integration tests with mock challenge-response transport + key-absent fallback; dual crypto review |
| `GRT-018` | Offline YubiKey PIV/smartcard (X.509 + PIN) authentication via `yubikey`/PC-SC or `p11-kit`/`opensc`, preserving password fallback | M7 | `GRT-M7-2` | Mock PC-SC/PAM conversation tests for cert/PIN verification and fallback; dual crypto review |
| `GRT-019` | Linux `x86_64` Arch `PKGBUILD`, `GPL-3.0-only` compliance check, and owner-run privileged setup runbook (PAM, polkit, `greetd`, `hypridle`) | M7 | `GRT-M7-3` | `namcap`/packaging check on workstation; licence audit; runbook contains zero agent-run root steps |
| `GRT-020` | Single-tenant local OS user boundary and `GPL-3.0-only` isolation (no `libs/shared/*` links, no telemetry, privacy-safe docs/logs) | M0, M7 | `GRT-M0-1`, `GRT-M0-3`, `GRT-M7-3` | `cargo tree` verifies zero private crates; `scripts/leakguard.py` exits 0 |

## Coverage Check

- Total requirements: **20** (`GRT-001` through `GRT-020`).
- Every requirement maps to at least one milestone (`M0`–`M7`) and at least one issue key (`GRT-M0-1`..`GRT-M7-3`).
- All open owner decisions (`OD-1`..`OD-5`) are explicitly tracked as `decision` issues before dependent implementation issues begin.
