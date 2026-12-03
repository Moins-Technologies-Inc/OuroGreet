# OuroGreet Research Summary

**Research date:** 2026-11-29
**Upstream baseline:** `https://github.com/tuigreet/tuigreet` at commit `1587ae832582dac339e852041fc95fbdee8fb2df` (post-`0.11.2`, dated 2026-11-25)

This document summarizes the verified upstream baseline, protocol mechanics, crate/licence audit, and hardware caveats that inform [PLAN.md](PLAN.md) and [DECISIONS.md](DECISIONS.md). All URLs are public; no local paths or host identifiers are recorded.

---

## 1. Upstream `tuigreet` Baseline

- **Repository & Maintainers:** `https://github.com/tuigreet/tuigreet` (redirect from `apognu/tuigreet`). Active maintainers: `apognu` and `NotAShelf`. Latest release `0.11.2` (2026-11-25); `master` at `1587ae832582dac339e852041fc95fbdee8fb2df`.
- **Licence:** `GPL-3.0-only` (`Cargo.toml` and `LICENSE`). All derivative binaries linking or incorporating `tuigreet` code remain `GPL-3.0-only` and must never link private commercial `libs/shared/*` crates.
- **Edition & Toolchain:** Edition `2024`. Workspace `Cargo.toml` sets `rust-version = "1.95.0"` (was `1.91.0` in `0.11.2`), while upstream `rust-toolchain.toml` currently pins `nightly-2026-03-13` (observed in checkout; M0 aligns this to Ouro's pinned `1.100.0`).
- **Workspace Crates:** 6 crates under `crates/` (`tuigreet`, `tuigreet-config`, `tuigreet-locales`, `tuigreet-system`, `tuigreet-theme`, `tuigreet-types`) plus `xtask`.
- **Key Dependencies on `master`:** `ratatui 0.30.2` (aliased as `tui`), `crossterm 0.29.0` (`event-stream`), `greetd_ipc 0.10.3` (`tokio-codec`), `tokio 1.54.1`, `nix 0.31.3`, `zeroize 1.9.1`, `tracing 0.1.44`, `i18n-embed 0.16.0`, `toml 1.2.1`.
- **Observed Coupling & Power Baseline:**
  - `crates/tuigreet/src/ipc.rs` couples `greetd_ipc` directly to the `Greeter` UI struct. On `AuthMessageType::Info`, it sets `greeter.mode = Mode::Action` and replies `Response: None`, which works functionally with `pam_u2f`/`pam_fprintd` but lacks a dedicated hardware-wait UI state.
  - `crates/tuigreet/src/power.rs` on `master` supports `Shutdown`, `Reboot`, `Suspend`, and `Hibernate` by shelling out to `shutdown -h/-r now` and `loginctl suspend`/`loginctl hibernate`. It does **not** query `logind` `Can*` capabilities, does **not** support `HybridSleep` or `SuspendThenHibernate`, and has no `logind` sleep delay inhibitor.

---

## 2. Wayland Session Locking (`ext-session-lock-v1`)

- **Why TTY cannot lock Wayland:** `tuigreet` runs on a Linux VT launched by `greetd` before any Wayland compositor starts. Inside a live Hyprland session, a TTY client cannot cover Wayland outputs or block compositor input.
- **Protocol (`https://wayland.app/protocols/ext-session-lock-v1`):**
  - Client binds `ext_session_lock_manager_v1`, calls `lock()`, creates an `ext_session_lock_surface_v1` for every `wl_output` (including hotplugged outputs), acks `configure`, and commits non-null matching buffers.
  - Compositor emits `locked` only after all outputs present a locked frame, preventing sleep/resume frame leaks.
  - Fail-closed: if the locker crashes, the compositor keeps the session locked.
  - On unlock, client calls `unlock_and_destroy()` + `wl_display.sync` before exit.
  - Hyprland supports `ext-session-lock-v1` natively.
- **Candidate Rust UI Crates:**
  - `iced_sessionlock` `0.19.1` (`MIT`, `https://github.com/waycrate/exwlshelleventloop`, edition 2024, targets `iced 0.14`) — aligns with Ouro's `iced + wgpu` standard (`OD-1` Option A).
  - `rat-wgpu` `1.0.4` — renders `ratatui` cells on `wgpu`, but diverges from Ouro's `iced` standard and still needs custom `ext-session-lock-v1` plumbing (`OD-1` Option B).

---

## 3. `logind` Power, Sleep & Inhibitors

- **D-Bus API (`org.freedesktop.login1.Manager`):**
  - Methods: `Suspend(b)`, `Hibernate(b)`, `HybridSleep(b)`, `SuspendThenHibernate(b)` (and `*WithFlags`).
  - Capability queries: `CanSuspend`, `CanHibernate`, `CanHybridSleep`, `CanSuspendThenHibernate` -> `"yes"`, `"no"`, `"challenge"`, or `"na"`.
  - Polkit: `HybridSleep` and `SuspendThenHibernate` require the `org.freedesktop.login1.hibernate` privilege.
- **Lock-Before-Sleep Pattern (`https://systemd.io/INHIBITOR_LOCKS/`):**
  - Hold `Manager.Inhibit("sleep", "OuroGreet", "Lock screen before sleep", "delay")` pipe FD.
  - On `PrepareForSleep(true)`, acquire `ext-session-lock-v1` and wait for `locked` before closing the inhibitor FD.
  - Listen for `Session.Lock()` (`loginctl lock-session`) and report lock state via `Session.SetLockedHint(bool)`.
- **`zbus` Crate Policy:** Use `zbus >= 6.0` (`6.5.0`, `MIT`; `6.0.0` released 2026-10-16) with `default-features = false, features = ["tokio"]`. `zbus 6.0` merged `zvariant`, `zvariant_derive`, and `zbus_names` into `zbus`; standalone `5.x` crates carry RustSec unmaintained advisories (`RUSTSEC-2026-0370`, `RUSTSEC-2026-0371`, `RUSTSEC-2026-0372`).

---

## 4. YubiKey Modes & Ecosystem Status

| Mode | Offline / Online | Maintenance Status | Candidate Rust Crates / Stack |
|---|---|---|---|
| **FIDO2 / U2F** (`pam_u2f`) | Offline | Active: `Yubico/pam-u2f` `v1.4.0` (2025-03-25), `BSD-2-Clause` | System `pam_u2f` + `OuroPamSelector`; Rust `ctap-hid-fido2` `3.6.1` (`MIT`, MSRV 1.89) |
| **Yubico OTP** (wsapi 2.0) | Online | YubiCloud 2.0 operational (checked 2026-11-27); **`Yubico/yubico-pam` archived 2025-02-20**; `yubico-val`/`yubico-ksm`/`yubico-c-client`/YubiCloud 1.0 **EOL** | `yubico_ng` `1.0.0` / `yubico` `0.11.0` or minimal audited wsapi 2.0 client (never archived `pam_yubico`) |
| **HMAC-SHA1 Challenge-Response** | Offline | `yubico-pam` archived/EOL | `yubikit` `1.0.0-beta.0` (`Apache-2.0`, official `Yubico/yubikey-manager`, MSRV 1.88) |
| **PIV / Smartcard** | Offline (optional CRL/OCSP) | `opensc` / `p11-kit` active; `pam_pkcs11` legacy | `yubikey` `0.8.0`/`0.9.0-rc.0` (`BSD-2-Clause`, PC-SC) or `p11-kit`/`opensc` |

---

## 5. `fprintd` & `greetd` PAM Mechanics

- **`fprintd` Exclusive Claim:** `net.reactivated.Fprint.Device.Claim(username)` is exclusive. Running `pam_fprintd.so` inside PAM while a locker simultaneously calls `fprintd` over D-Bus causes `Device is already open` / `PermissionDenied` errors (`OD-2`).
- **Suspend/Resume Quirk:** Some USB fingerprint readers hold stale `libusb` handles across suspend/resume, requiring a systemd `try-restart fprintd.service` hook on resume.
- **`greetd` PAM Services:** `greetd` uses `/etc/pam.d/greetd-greeter` for the greeter session if present, else falls back to `/etc/pam.d/greetd` (`OD-5`).
- **`OuroPamSelector` (`pam_workstation_choose.so`):** Sends one `PAM_PROMPT_ECHO_OFF` (`AuthMessageType::Secret`); selecting `k`/`f` jumps to `pam_u2f`/`pam_fprintd`, whose instructions arrive as `AuthMessageType::Info`.

---

## 6. Visage Face Unlock Caveats

- **Project:** `https://github.com/sovren-software/visage` (`MIT`, `v0.5.1` released 2026-11-13, edition 2021, MSRV 1.89).
- **Architecture:** `visaged` daemon (V4L2 + IR emitter quirks DB, SCRFD + ArcFace via `ort` ONNX Runtime, AES-256-GCM embeddings in SQLite) + `pam_visage` over system D-Bus.
- **Documented Limitations (`docs/STATUS.md`):**
  - **Anti-spoofing failure (2026-08-17):** Passive liveness failed hardware validation — a phone-screen photo matched identity at `0.9013` with higher landmark displacement (`0.681 px`) than live attempts (`0.263 px`). Upstream README warns to keep a password fallback and not use it as the sole factor.
  - **Latency:** Median **2,273 ms** CPU-only verify (vs `< 500 ms` target); reference PAM timeout was raised to 6 s.
  - **Reliability & Packaging:** ~62% raw match rate over 4 weeks of `v0.4.0` logs; Arch/AUR packaging is pending.
