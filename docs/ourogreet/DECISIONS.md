# OuroGreet Decisions & Open Owner Decision Briefs

**Date:** 2026-11-29
**Tracking issues:** `Moins-Technologies-Inc/OuroGreet#1`, `Moins-Technologies-Inc/OuroHub#258`

This file separates **confirmed owner decisions** (binding) from **open owner decision briefs** (`OD-1`..`OD-5`). Agents never decide open questions for the owner.

---

## Confirmed Owner Decisions (2026-11-29)

1. **Public GPL-3.0-only fork:** OuroGreet is a public GitHub fork of `tuigreet/tuigreet` under `GPL-3.0-only`. It retains upstream GPLv3 notices and attribution, never claims FCL, and never links private commercial `libs/shared/*` crates.
2. **Branch model:** `main` mirrors upstream (`tuigreet/tuigreet` `master`); `ouro/main` is the protected product branch (merge-only); feature work branches from `ouro/main`.
3. **Product scope:** `greetd` session login (`ouro-greet`), Wayland screen locking preserving the running session via `ext-session-lock-v1` (`ouro-lock`), all sleep types (`Suspend`, `Hibernate`, `HybridSleep`, `SuspendThenHibernate`) via `logind` D-Bus + lock-before-sleep inhibitor, `fprintd` fingerprint auth, offline YubiKey auth (FIDO2 touch/PIN first, then challenge-response and PIV; online Yubico OTP skipped per OD-4), and Visage face unlock on **the workstation** (gated per OD-3).
4. **Target platform:** Linux `x86_64` only.
5. **Privileged boundary:** Agents never apply PAM, polkit, `greetd`, or system installs; the owner builds and installs packages and system configs.
6. **OD-1 (2026-11-29 — Option C):** Single `iced` binary for both greeter (booted inside `cage` Wayland compositor) and Wayland screen locker (`ext-session-lock-v1`), keeping `tuigreet` TTY mode available as an emergency fallback / upstream fork baseline.
7. **OD-2 (2026-11-29 — Option B):** Parallel `fprintd` D-Bus + password-only PAM in the screen locker (zero-keystroke fingerprint unlock like `hyprlock`), keeping `OuroPamSelector` in the `greetd` login stack.
8. **OD-3 (2026-11-29 — Option A):** Defer live Visage enablement until upstream fixes `v0.5.1`'s passive-liveness spoof failure and ~2.27 s verification latency.
9. **OD-4 (2026-11-29 — Option C):** Skip online Yubico OTP (M5 withdrawn/skipped) and stick to offline FIDO2 + challenge-response + PIV.
10. **OD-5 (2026-11-29 — Option A):** Dedicated minimal `/etc/pam.d/greetd-greeter` separate from user `/etc/pam.d/greetd`.

---

## Decision Brief Archive (All Answered 2026-11-29)

### OD-1: Wayland Locker (`ouro-lock`) UI Stack
**Blocks:** `M3` (`GRT-M3-2`, `GRT-M3-3`)
**Context:** A TTY TUI (`tuigreet`) cannot cover Wayland outputs or block Hyprland input inside a live session; `ouro-lock` must be a native Wayland client implementing `ext-session-lock-v1`.

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A (Recommended)** | **`iced` + `iced_sessionlock` (`0.19.1`, MIT, `wgpu`)** for `ouro-lock`, keeping `ratatui`/`crossterm` for `ouro-greet` TTY | Aligns with Ouro `iced + wgpu` UI standard; clean `ext-session-lock-v1` bindings targeting `iced 0.14`; zero compositor required at boot for TTY greeter | Two UI frontends (`ratatui` in TTY greeter, `iced` in Wayland locker) sharing `ouro-greet-core` |
| **B** | **`rat-wgpu` (`1.0.4`) / TUI-in-Wayland-surface** | Visual parity with `tuigreet` TUI | Diverges from Ouro's `iced + wgpu` UI standard; still requires custom `ext-session-lock-v1` Wayland host and output hotplug plumbing |
| **C** | **Single `iced` binary for both** (boot greeter inside `cage` compositor + locker via `ext-session-lock-v1`) | Single UI codebase | Requires launching a Wayland compositor (`cage`) at boot just to show a login prompt; heavier failure surface than TTY `tuigreet` |

**Consequence:** Determines `ouro-lock` dependencies, Wayland test harness, and theme sharing.
**Recommendation:** **Option A** — `iced` + `iced_sessionlock` for `ouro-lock`, validated first by spike `GRT-M3-1`, while keeping `tuigreet` TUI for boot reliability.
**Evidence that would change it:** If `GRT-M3-1` reveals blocking `iced_sessionlock` multi-output/hotplug bugs on Hyprland/sway that cannot be fixed cleanly.

---

### OD-2: Biometric & Hardware Auth Orchestration (`OuroPamSelector` vs. Parallel `fprintd` D-Bus)
**Blocks:** `M4` (`GRT-M4-2`, `GRT-M4-3`)
**Context:** `fprintd` enforces an exclusive device claim (`Claim()`). Mixing `pam_fprintd.so` inside a PAM stack while the locker *also* calls `fprintd` over D-Bus causes `Device is already open` / `PermissionDenied` failures.

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A (Recommended initially)** | **Single sequential PAM flow via `OuroPamSelector` (`pam_workstation_choose.so`)** in both `ouro-greet` and `ouro-lock` | Reuses audited `OuroPamSelector`; zero `fprintd` claim races; identical auth mental model across greeter and locker | Requires pressing a selector key (`k`/`f`/`p`) before hardware scan instead of zero-keystroke parallel fingerprint + password |
| **B** | **Parallel `fprintd` D-Bus + password-only PAM** in `ouro-lock` (like `hyprlock`), keeping `OuroPamSelector` in `ouro-greet` | Zero-keystroke unlock (touch finger or type password immediately) | Requires a separate password-only `/etc/pam.d/ouro-lock` without `pam_fprintd.so`; adds `fprintd` D-Bus state machine and suspend/resume race surface |

**Consequence:** Sets `/etc/pam.d/ouro-lock` structure and whether `ouro-lock` directly speaks `net.reactivated.Fprint.Device`.
**Recommendation:** **Option A initially** for M4 to eliminate claim races and reuse `OuroPamSelector`; revisit Option B as a follow-up if zero-keystroke unlock is needed.
**Evidence that would change it:** Owner preference for zero-keystroke fingerprint unlock in `ouro-lock` from day one.

---

### OD-3: Visage Face Unlock Gating & Assurance Policy (Workstation)
**Blocks:** `M6` (`GRT-M6-2`)
**Context:** Upstream `visage` `v0.5.1` (`2026-11-13`, MIT) documents in `docs/STATUS.md` that passive liveness anti-spoofing **failed** hardware validation (a phone-screen photo matched at `0.9013` with higher landmark displacement than live attempts), median CPU verify latency is **2,273 ms** (vs `< 500 ms` target), raw match rate was ~62% in `v0.4.0`, and Arch packaging is pending.

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A (Recommended)** | **Defer live Visage enablement** until upstream fixes passive-liveness anti-spoofing and `< 500 ms` latency (keep M6 planned/gated) | Avoids shipping a known photo-spoofable unlock path; avoids 2.3 s unlock lag | Face unlock is not active on **the workstation** until upstream matures |
| **B** | **Ship opt-in workstation-only `pam_visage` UX** (`visage.enabled = false` default) with explicit spoof warning and mandatory password fallback | Delivers experimental face unlock on **the workstation** sooner; lets owner evaluate `v0.5.1` telemetry | Accepts photo-spoof risk if enabled on an unattended machine; requires manual Arch packaging of `visaged` |

**Consequence:** Determines whether `GRT-M6-2` is scheduled after M4 or held behind an upstream security gate.
**Recommendation:** **Option A** until upstream resolves passive-liveness anti-spoofing.
**Evidence that would change it:** Upstream Visage release with passing hardware anti-spoofing validation, or owner explicit acceptance of Option B's convenience-only threat model on **the workstation**.

---

### OD-4: Online YubiKey OTP Validation Endpoint & Archived `pam_yubico` Replacement
**Blocks:** `M5` (`GRT-M5-2`)
**Context:** `Yubico/yubico-pam` was archived on `2025-02-20`, and `yubico-val`, `yubico-ksm`, `yubico-c-client`, and YubiCloud 1.0 are EOL. YubiCloud 2.0 (`api.yubico.com/wsapi/2.0/verify`) remains operational (checked `2026-11-27`).

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A (Recommended)** | **Maintained Rust wsapi 2.0 client** (evaluate `yubico_ng 1.0.0` or minimal audited verifier) targeting YubiCloud 2.0 by default with configurable URL + strict offline fallback | Zero dependency on archived `pam_yubico` / EOL `yubico-val`; supports self-hosted wsapi 2.0 later; clean offline fallback to FIDO2/password | Requires API client ID/secret key management and dual crypto review of HMAC/nonce verification |
| **B** | **Self-hosted validation server only** | No external network call to YubiCloud | Operational burden of running/maintaining a non-EOL wsapi 2.0 server; still fails when offline |
| **C** | **Defer or drop online Yubico OTP** in favour of offline FIDO2/U2F (`pam_u2f`) + challenge-response | Minimal attack surface; 100% offline | Does not satisfy the requested online YubiKey OTP phase |

**Consequence:** Defines M5 architecture, crate selection, and credential storage for wsapi 2.0 keys.
**Recommendation:** **Option A** — Rust wsapi 2.0 client with configurable endpoint (defaulting to YubiCloud 2.0 when enabled), strict TLS + HMAC verification, and automatic offline fallback.
**Evidence that would change it:** If the owner prefers to run a self-hosted wsapi 2.0 server (Option B) or skip online OTP (Option C).

---

### OD-5: Dedicated `/etc/pam.d/greetd-greeter` Service vs. Shared `/etc/pam.d/greetd`
**Blocks:** `M1` (`GRT-M1-3`)
**Context:** `greetd` uses `/etc/pam.d/greetd-greeter` for the greeter process itself (running as `greeter` user) if that file exists, otherwise it falls back to `/etc/pam.d/greetd`.

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A (Recommended)** | **Dedicated minimal `/etc/pam.d/greetd-greeter`** (e.g., `pam_permit` + session setup) separate from user `/etc/pam.d/greetd` | Guarantees greeter startup never triggers `OuroPamSelector`, `pam_u2f`, or `pam_fprintd` for the `greeter` user | One extra PAM file for the owner to install |
| **B** | **Share `/etc/pam.d/greetd`** for both greeter and user sessions | One fewer file in `/etc/pam.d/` | Risk of greeter boot hanging or failing if hardware/biometric PAM modules run for the `greeter` user |

**Consequence:** Shapes the owner-run installation guide and troubleshooting surface for `greetd`.
**Recommendation:** **Option A** — document and recommend a dedicated minimal `/etc/pam.d/greetd-greeter` for owner installation.
**Evidence that would change it:** Distro packaging that already ships an incompatible `greetd-greeter` PAM policy.
