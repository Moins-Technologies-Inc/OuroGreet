# OuroGreet Roadmap

**Tracking issues:** `Moins-Technologies-Inc/OuroGreet#1`, `Moins-Technologies-Inc/OuroHub#258`
**Status:** Planning only (no product code merged yet; no fabricated calendar dates)

Milestones are ordered strictly by technical and decision dependencies. Implementation slices do not start until their blocking owner decision (`OD-*`) is answered and recorded in [DECISIONS.md](DECISIONS.md).

## Dependency Graph

```text
M0 (Governance & Toolchain)
 ├──▶ M1 (ouro-greet-core & Greetd Auth UX) ──▶ M4 (FIDO2 & fprintd) ──▶ M5 (Online YubiKey OTP)
 │                                              │                         └──▶ M7 (CR + PIV + Packaging)
 │                                              ├──▶ M6 (Visage — Workstation, gated by OD-3)
 │                                              └──▶ M7 (CR + PIV + Packaging)
 └──▶ M2 (logind Power & All Sleep Types) ─────▶ M3 (ouro-lock Wayland Locker) ──▶ M4 / M7
```

---

## M0: Governance, Fork Hygiene & Toolchain Alignment
**Goal:** Establish a clean, policy-compliant public `GPL-3.0-only` fork of `tuigreet/tuigreet` before writing product code.
**Issues:** `GRT-M0-1`, `GRT-M0-2`, `GRT-M0-3`
**Requirements:** `GRT-001`, `GRT-002`, `GRT-020`
**Exit criteria:**
- [ ] `main` mirrors `tuigreet/tuigreet` `master` and `ouro/main` is protected (merge-only).
- [ ] 7-day delayed upstream sync workflow (`main` -> PR to `ouro/main`) merged with unit tests; upstream `release.yml` disabled.
- [ ] `rust-toolchain.toml` pinned to `1.100.0`, `rust-version = "1.100"`, `[workspace.lints.cargo] unused_dependencies = "deny"`, `.cargo/config.toml` 7-day publish cooldown, and `cargo-deny` config verified on **the workstation**.
- [ ] `AGENTS.md` landed, hub-tier hooks configured, `GPL-3.0-only` attribution verified, and `scripts/leakguard.py` exits 0.

## M1: Shared Core (`ouro-greet-core`) & Greetd Auth UX
**Goal:** Extract a pure, tested authentication/IPC core and polish multi-step PAM/hardware prompts in `ouro-greet`.
**Depends on:** `M0`
**Issues:** `GRT-M1-1`, `GRT-M1-2`, `GRT-M1-3` (`OD-5`)
**Requirements:** `GRT-003`, `GRT-004`, `GRT-005`, `GRT-006`
**Exit criteria:**
- [ ] `crates/ouro-greet-core` compiles with typed errors, pure `AuthStateMachine`, and `SecretBuffer` (`zeroize`, redacted `Debug`).
- [ ] `ouro-greet` renders a dedicated non-blocking hardware-wait state on `AuthMessageType::Info` (`OuroPamSelector`, `pam_u2f`, `pam_fprintd`) instead of dropping awkwardly into generic `Mode::Action`.
- [ ] Owner decision `OD-5` resolved and `/etc/pam.d/greetd-greeter` reference documentation reviewed.
- [ ] Mock `greetd` conversation tests and zero-secret logging tests pass on **the workstation**.

## M2: Power & All Sleep Types via `logind` D-Bus
**Goal:** Replace/extend shell-out power commands with a `zbus >= 6.0` `logind` D-Bus client supporting all four sleep modes and lock-before-sleep inhibitors.
**Depends on:** `M0`
**Issues:** `GRT-M2-1`, `GRT-M2-2`, `GRT-M2-3`
**Requirements:** `GRT-007`, `GRT-008`, `GRT-009`
**Exit criteria:**
- [ ] `ouro-greet-core` implements `org.freedesktop.login1.Manager` (`CanSuspend`, `CanHibernate`, `CanHybridSleep`, `CanSuspendThenHibernate`, and all four sleep actions) using `zbus >= 6.0` (`default-features = false, features = ["tokio"]`).
- [ ] `ouro-greet` power menu exposes all supported sleep types (gated by `Can*`), with command fallback and reviewed polkit docs for the `greeter` user.
- [ ] Delay inhibitor (`Inhibit("sleep", ..., "delay")`), `PrepareForSleep`, and `Session.Lock`/`SetLockedHint` controller verified against a private mock D-Bus daemon.

## M3: Wayland Session Locker (`ouro-lock`)
**Goal:** Ship a fail-closed `ext-session-lock-v1` Wayland locker that preserves running Hyprland sessions across lock/unlock and sleep/resume.
**Depends on:** `M1`, `M2`
**Blocking decision:** `OD-1` (Locker UI stack)
**Issues:** `GRT-M3-1`, `GRT-M3-2`, `GRT-M3-3`
**Requirements:** `GRT-008`, `GRT-010`, `GRT-011`, `GRT-012`
**Exit criteria:**
- [ ] Spike `GRT-M3-1` passes and owner answers `OD-1`.
- [ ] `ouro-lock` locks every `wl_output` (including hotplugged monitors), fails closed if killed, authenticates via PAM, and exposes capability-gated sleep/power actions.
- [ ] `PrepareForSleep(true)` acquires `ext_session_lock_v1::locked` before releasing the sleep inhibitor FD.
- [ ] Headless `sway` test harness passes on **the workstation** (zero live-session outputs).

## M4: Fingerprint (`fprintd`) & FIDO2 First-Class Auth
**Goal:** Deliver reliable offline FIDO2/U2F (`pam_u2f`) and fingerprint (`fprintd`) authentication across `ouro-greet` and `ouro-lock` with mandatory password fallback.
**Depends on:** `M1`, `M3`
**Blocking decision:** `OD-2` (Biometric/hardware orchestration)
**Issues:** `GRT-M4-1`, `GRT-M4-2`, `GRT-M4-3`
**Requirements:** `GRT-013`, `GRT-014`
**Exit criteria:**
- [ ] Owner answers `OD-2` (`OuroPamSelector` everywhere vs parallel `fprintd` D-Bus in `ouro-lock`).
- [ ] FIDO2 touch, FIDO2 PIN, unplugged key, and timeout paths are tested end-to-end with password fallback.
- [ ] `fprintd` exclusive-claim conflict prevention is enforced by architecture and tested; suspend/resume `fprintd` recovery runbook is documented.

## M5: Online YubiKey OTP Validation
**Goal:** Add optional online YubiKey OTP validation (wsapi 2.0) without any dependency on archived `pam_yubico` or EOL `yubico-val`, always preserving offline operation.
**Depends on:** `M4`
**Blocking decision:** `OD-4` (Validation endpoint & replacement strategy)
**Issues:** `GRT-M5-1`, `GRT-M5-2`
**Requirements:** `GRT-015`
**Exit criteria:**
- [ ] Owner answers `OD-4` after wsapi 2.0 crate/security spike (`GRT-M5-1`).
- [ ] Verified Rust wsapi 2.0 client validates HMAC signatures, nonces, and TLS certificates against a configurable endpoint, passes dual crypto review, and falls back cleanly to offline FIDO2/password when unreachable.

## M6: Visage Face Unlock (Workstation)
**Goal:** Integrate Visage face unlock for **the workstation** only, respecting owner security gating and honest documentation of current upstream limitations.
**Depends on:** `M4`
**Blocking decision:** `OD-3` (Visage gating & assurance policy)
**Issues:** `GRT-M6-1`, `GRT-M6-2`
**Requirements:** `GRT-016`
**Exit criteria:**
- [ ] Owner answers `OD-3` (defer until upstream fixes passive-liveness anti-spoofing and latency, or proceed with opt-in convenience factor + explicit warning).
- [ ] If enabled: workstation-only opt-in config (`visage.enabled = false` by default), non-blocking scanning indicator accommodating ~2.27 s median latency, instant keystroke cancel to password, and Arch packaging notes.

## M7: Extended YubiKey (Challenge-Response & PIV) + Packaging & Release
**Goal:** Add offline YubiKey HMAC-SHA1 challenge-response and PIV/smartcard modes, plus Arch Linux `x86_64` packaging and owner-run installation docs.
**Depends on:** `M4`, `M5`
**Issues:** `GRT-M7-1`, `GRT-M7-2`, `GRT-M7-3`
**Requirements:** `GRT-017`, `GRT-018`, `GRT-019`, `GRT-020`
**Exit criteria:**
- [ ] Offline HMAC-SHA1 challenge-response implemented with maintained `yubikit` (never archived `pam_yubico`), dual crypto review PASS, password fallback verified.
- [ ] Offline PIV/smartcard (X.509 + PIN) verified with mock PC-SC/PAM tests, dual crypto review PASS, password fallback verified.
- [ ] Arch `PKGBUILD`, `GPL-3.0-only` attribution/source checklist, and owner-run PAM/polkit/`greetd`/`hypridle` install runbook reviewed and verified.
