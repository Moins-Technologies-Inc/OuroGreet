# OuroGreet: Product Architecture & Master Plan

Status: Planned
Owner app/crate: `OuroGreet` (`ouro-greet-core`, `ouro-greet`, `ouro-lock`)
Matrix row: `FEATURES.md#GRT-001`..`FEATURES.md#GRT-020`
Tracking issues: `Moins-Technologies-Inc/OuroGreet#1`, `Moins-Technologies-Inc/OuroHub#258`

---

## 1. Plan

### Purpose and user-visible behaviour
OuroGreet is a `GPL-3.0-only` public fork of `tuigreet/tuigreet` that delivers a unified Linux `x86_64` login and session-locking suite built around one shared Rust core (`ouro-greet-core`) and two focused binaries:
1. **`ouro-greet` (TTY greeter):** Runs on a Linux VT under `greetd` before any Wayland compositor starts. Retains `tuigreet`'s zero-compositor boot reliability (`ratatui`/`crossterm`), adds full `logind` power/sleep actions (`Suspend`, `Hibernate`, `HybridSleep`, `SuspendThenHibernate`, `Shutdown`, `Reboot`), and provides explicit multi-step PAM/hardware-wait UX for `OuroPamSelector`, `pam_u2f`, `fprintd`, and (later) YubiKey OTP/CR/PIV and workstation Visage.
2. **`ouro-lock` (Wayland session locker):** Runs inside a live Hyprland/Wayland session using the `ext-session-lock-v1` protocol so the running desktop session is preserved across lock/unlock and sleep/resume. Covers all outputs (including hotplugged monitors), holds a `logind` sleep delay inhibitor to guarantee lock-before-sleep, and authenticates via PAM (and optional parallel `fprintd` D-Bus if approved in `OD-2`).

### Non-goals
- No X11 screen locker (`i3lock`/`xsecurelock` equivalents are out of scope).
- No macOS, Windows, or ARM targets (Linux `x86_64` only).
- No linking or importing of private commercial `libs/shared/*` crates or OuroNexus code (`GPL-3.0-only` boundary).
- No unattended installation or mutation of `/etc/pam.d/*`, `/etc/greetd/config.toml`, or polkit rules by agents (owner-run privileged installation only).
- No claim of anti-spoofing security for Visage face unlock until upstream resolves its documented passive-liveness failure.

### Tenants (multi-tenancy)
OuroGreet is **single-tenant local OS software**: it authenticates local Linux user accounts (NSS/UIDs on one machine) via `greetd` and PAM. There is no multi-tenant SaaS backend, no customer database, no cross-tenant network API, and no regulated healthcare/patient data path. Local biometric templates remain inside system daemons (`fprintd`, `visaged`) and are never read, stored, transmitted, or logged by OuroGreet.

### Workspace layout & interfaces
```text
crates/
├── ouro-greet-core/      # Shared library (GPL-3.0-only): typed errors, greetd/PAM state machine, logind D-Bus client, secret zeroize wrappers
├── tuigreet/             # Forked TTY greeter binary (`ouro-greet` / `tuigreet` compat)
├── tuigreet-config/      # Existing upstream config crate (extended additively)
├── tuigreet-locales/     # Existing upstream i18n crate
├── tuigreet-system/      # Existing upstream NSS/DRM/session discovery crate
├── tuigreet-theme/       # Existing upstream theme crate
├── tuigreet-types/       # Existing upstream shared types crate
└── ouro-lock/            # New Wayland ext-session-lock-v1 locker binary (M3, UI stack per OD-1)
```

Key `ouro-greet-core` interfaces (planned):
- `AuthStateMachine`: pure synchronous state machine modelling `Username -> ChooseMethod -> AwaitingHardware { prompt } -> SecretInput { masked } -> Verifying -> Authenticated | Failed { retryable }`.
- `LogindClient` (`zbus >= 6.0` on shared `tokio` runtime):
  - `capabilities() -> Result<PowerCapabilities, CoreError>` (`CanSuspend`, `CanHibernate`, `CanHybridSleep`, `CanSuspendThenHibernate`).
  - `trigger_power(action: PowerAction, interactive: bool) -> Result<(), CoreError>`.
  - `inhibit_sleep(who: &str, why: &str) -> Result<OwnedFd, CoreError>`.
  - `subscribe_prepare_for_sleep() -> Result<SleepStream, CoreError>` and `subscribe_session_lock() -> Result<LockStream, CoreError>`.
  - `set_locked_hint(locked: bool) -> Result<(), CoreError>`.
- `SecretBuffer`: `zeroize::Zeroizing<String>` wrapper with redacted `Debug` / `Display` preventing accidental formatting into logs or error strings.

### Config keys (additive over upstream `tuigreet` TOML)
| Key | Type | Default | Layer |
|---|---|---|---|
| `power.backend` | `"logind" \| "command"` | `"logind"` | system / user / CLI |
| `power.show_hybrid_sleep` | `bool` | `true` (if `CanHybridSleep == yes`) | system / user |
| `power.show_suspend_then_hibernate` | `bool` | `true` (if `CanSuspendThenHibernate == yes`) | system / user |
| `auth.pam_service` (`ouro-lock`) | `String` | `"ouro-lock"` | system / user / CLI |
| `auth.hardware_wait_hint` | `bool` | `true` | system / user |
| `locker.lock_before_sleep` | `bool` | `true` | system / user |
| `locker.inhibit_timeout_ms` | `u64` | `3000` | system / user |
| `yubikey.otp_endpoint` (M5) | `Option<String>` | `None` (disabled until configured) | system / user |
| `visage.enabled` (M6, workstation) | `bool` | `false` | system / user |

### Acceptance criteria & target tests
Mapped per requirement in [OWNER-DIRECTIVE.md](OWNER-DIRECTIVE.md) and [FEATURES.md](../../FEATURES.md):
- Unit tests: pure auth/PAM state machine, secret redaction, power capability gating, config parsing.
- Integration tests: mock `greetd` socket conversations, private D-Bus mock `org.freedesktop.login1` (`Can*`, `Inhibit`, `PrepareForSleep`, `Session.Lock`), mock wsapi 2.0 HTTP/TLS server (M5), mock challenge-response/PC-SC transports (M7).
- Protocol/visual tests (workstation headless `sway` only): `ext-session-lock-v1` multi-output coverage, hotplug monitor lock, fail-closed kill test, lock-before-sleep FD release ordering.

---

## 2. Skip (reuse)

| Candidate crate / app / IPC | Maturity (version, release, maintainers) | Licence | Already in graph? | Decision |
|---|---|---|---|---|
| `tuigreet` workspace (`0.11.2` / `1587ae8`) | Active (`apognu`, `NotAShelf`, 2026-11-25), ed. 2024 | `GPL-3.0-only` | Yes (base repo) | **Reuse** as TTY greeter base; keep fork diff minimal/additive |
| `greetd_ipc` `0.10.3` (`tokio-codec`) | Stable, used by upstream `tuigreet` | `GPL-3.0-only` | Yes | **Reuse** for `greetd` socket IPC |
| `ratatui` `0.30.2` + `crossterm` `0.29.0` | Actively maintained | `MIT` | Yes | **Reuse** in `ouro-greet` TTY frontend |
| `tokio` `1.54.1` | Actively maintained | `MIT` | Yes | **Reuse** (single shared runtime per binary) |
| `zeroize` `1.9.1` | Actively maintained (RustCrypto) | `Apache-2.0 OR MIT` | Yes | **Reuse** for all secret buffers |
| `tracing` `0.1.44` + `tracing-subscriber` `0.3.23` | Actively maintained | `MIT` | Yes | **Reuse** for structured logging |
| `zbus` `>= 6.0` (`6.5.0`, `default-features = false, features = ["tokio"]`) | Active (`6.0.0` 2026-10-16); merges `zvariant`/`zbus_names` avoiding `RUSTSEC-2026-0370/371/372` | `MIT` | No (add in M2) | **Adopt** for `logind` (and optional `fprintd`) D-Bus |
| `iced_sessionlock` `0.19.1` + `iced` `0.14` | Active (`waycrate/exwlshelleventloop`, ed. 2024) | `MIT` | No (spike M3) | **Proposed** for `ouro-lock` pending `OD-1` |
| `OuroPamSelector` (`pam_workstation_choose.so`) | Maintained in-org (`apps/ouro-pam-selector`) | Public tier | External PAM | **Reuse** via PAM conversation (no Rust link needed) |
| `pam-u2f` `v1.4.0` (Yubico) | Actively maintained (2025-03-25) | `BSD-2-Clause` | System PAM | **Reuse** for offline FIDO2/U2F (M4) |
| `yubico_ng` `1.0.0` (or minimal wsapi 2.0 client) | Maintained crates.io client for wsapi 2.0 | `MIT/Apache-2.0` | No (spike M5) | **Evaluate in M5**; **reject** archived `pam_yubico` / EOL `yubico-val` |
| `yubikit` `1.0.0-beta.0` (Yubico) | Official `Yubico/yubikey-manager` Rust crate, MSRV 1.88 | `Apache-2.0` | No (M7) | **Adopt** for offline HMAC-SHA1 challenge-response (M7) |
| `yubikey` `0.8.0`/`0.9.0-rc.0` or `p11-kit`/`opensc` | Active (`pcsc` / PKCS#11) | `BSD-2-Clause` / `LGPL-2.1` | No (M7) | **Evaluate in M7** for PIV/smartcard |
| `visage` (`visaged` + `pam_visage` `v0.5.1`) | Active (2026-11-13), ed. 2021; **caveat:** passive liveness spoof failed, ~2.27 s CPU latency | `MIT` | External daemon | **Gate behind `OD-3`**; workstation-only opt-in in M6 |

**Custom code that remains and why:** `ouro-greet-core` state machine bridging `greetd` multi-step PAM prompts (`OuroPamSelector` -> hardware `Info` wait -> `Secret` fallback), `logind` sleep inhibitor coordination with `ext-session-lock-v1` `locked` acknowledgement, and `ouro-lock` UI/lifecycle glue.

---

## 3. Remove (cascade and refactor)

- **Systems affected:** `crates/tuigreet/src/ipc.rs` and `crates/tuigreet/src/power.rs` currently couple UI state (`Greeter`), `greetd` IPC, and `loginctl`/`shutdown` shell-outs.
- **Repeated code to extract:** Move `greetd` PAM conversation state transitions and `logind` power/sleep logic into `ouro-greet-core` so `ouro-greet` and `ouro-lock` share one tested core.
- **Simplest design chosen:** Keep `tuigreet`'s existing crates untouched where possible; extend additively so upstream `main -> ouro/main` merges stay clean.
- **Rollback / migration:** Default `power.backend = "logind"` falls back to configurable commands if a system lacks `logind` polkit rules; `ouro-lock` is an additive binary that does not replace `hyprlock` until the owner opts in via `hypridle` config.

---

## 4. Optimize

- **Data layout and ownership:** Synchronous pure state machine in `ouro-greet-core`; single `tokio` runtime per binary (`ouro-greet` and `ouro-lock`); PAM and hardware waits run off the UI render thread so the lock screen never freezes.
- **Allocation / I/O budget:** Zero polling loops when idle (event-driven `crossterm` / Wayland / D-Bus streams); static lock screen targets zero wakeups per second when no clock tick or animation is active.
- **Hot paths:** First locked frame presentation on `PrepareForSleep` (must complete well inside `logind`'s `InhibitDelayMaxSec`, default 5 s) and output hotplug surface creation in `ouro-lock`.

---

## 5. Failure

| Failure | Cause | Detection | Handling | User message |
|---|---|---|---|---|
| `ouro-lock` crashes while locked | Internal bug / GPU reset | Compositor detects client disconnect | `ext-session-lock-v1` fails closed (outputs stay blanked); owner recovers via VT/SSH or restart policy | N/A (compositor fail-closed) |
| `PrepareForSleep` lock takes too long | Slow GPU init / hung output | Inhibitor timer (`inhibit_timeout_ms`) | Log error, still acquire lock before releasing FD or let `logind` timeout; never unlock | `"Locking before sleep..."` |
| `fprintd` device already claimed | PAM `pam_fprintd` + direct D-Bus conflict | D-Bus `Error.Internal` / `PermissionDenied` | Enforce single owner per `OD-2`; never mix `pam_fprintd` and D-Bus on same PAM service | `"Fingerprint unavailable; use password or key"` |
| `fprintd` stale handle after resume | USB reader suspend quirk | `VerifyStart` error after `PrepareForSleep(false)` | Surface fallback immediately; document systemd `try-restart fprintd.service` hook | `"Fingerprint reader resetting; use password"` |
| YubiKey unplugged / FIDO2 timeout | External hardware | PAM `AuthError` / timeout | Cancel hardware wait cleanly, offer password fallback | `"Security key timed out; enter password"` |
| Network offline during YubiKey OTP | No route / DNS / TLS error | HTTP/TLS error (short timeout) | Fail closed on OTP, immediately fall back to offline FIDO2 or password | `"Offline: OTP unavailable; use FIDO2 or password"` |
| Visage slow (~2.27 s) or no match | CPU ONNX / IR lighting | Timeout / PAM `AuthError` | Allow immediate keystroke cancel to password; never block password entry | `"Face scan did not match; enter password"` |
| `greetd` greeter lacks polkit for sleep | Missing polkit rule for `greeter` user | `Can*` returns `"no"` / D-Bus `AccessDenied` | Hide or disable unsupported actions; surface non-secret error | `"Sleep requires system permission"` |

### Trust boundaries & privileged operations
- **Untrusted / sensitive inputs:** Keyboard input (passwords, PINs, OTPs), `greetd` IPC messages, PAM prompts, D-Bus signals, USB HID / PC-SC device responses, and V4L2/Visage daemon outcomes.
- **Least privilege:** `ouro-greet` runs as unprivileged `greeter` user; `ouro-lock` runs as the logged-in user (no setuid). Privileged PAM verification happens inside `greetd` or PAM helpers (`unix_chkpwd`), never by elevating `ouro-lock`.
- **Owner-run privileged boundary:** Agents **never** run `sudo`, `pkexec`, or modify `/etc/pam.d/*`, `/etc/polkit-1/rules.d/*`, or `/etc/greetd/config.toml`. OuroGreet ships reviewed reference configs and an owner-run `PKGBUILD`/runbook.
- **Lockout recovery:** Mandatory password fallback (`pam_unix`) is always reachable in every auth phase; documentation includes TTY (`Ctrl+Alt+F2`) and SSH recovery steps if a locker or PAM configuration fails.

---

## 6. Logging

| Level | Event | Structured Fields (zero secrets) |
|---|---|---|
| `info` | Auth phase transition | `phase`, `method_hint`, `outcome` (never username/password/PIN/OTP/PAM text) |
| `info` | `logind` power/sleep action | `action`, `capability`, `result` |
| `info` | `ext-session-lock-v1` lifecycle | `event` (`locked`/`unlocked`/`output_added`/`output_removed`), `output_count` |
| `warn` | Recoverable auth/device failure | `subsystem` (`pam`/`fprintd`/`u2f`/`otp`/`visage`), `error_kind` |
| `error` | Protocol or D-Bus failure | `subsystem`, `error_code` |

**Hard rule:** Never log passwords, PINs, OTP strings, raw `Response::Error` messages from `greetd` (which upstream warns may echo entered text), U2F challenges, or biometric frames/scores. Every secret buffer uses `zeroize::Zeroizing` with redacted `Debug`.

---

## 7. Performance traces (proposed budgets — not yet measured)

| Span / counter | Where | Proposed Budget | Multicore candidate? |
|---|---|---|---|
| `greeter.startup` | `ouro-greet` main -> first TUI frame | `< 100 ms` (proposed, not run) | No |
| `locker.first_locked_frame` | `ouro-lock` start -> `ext_session_lock_v1::locked` | `< 100 ms` overall / `< 50 ms` NVIDIA (proposed, not run) | No (GPU submit) |
| `locker.prepare_for_sleep_handoff` | `PrepareForSleep(true)` -> inhibitor FD closed | `< 500 ms` (proposed, not run) | No |
| `locker.idle_wakeups` | Static locked screen (no animation) | `0 wakeups/s` (proposed, not run) | No |
| `visage.verify` | External `visaged` daemon (workstation) | Baseline `~2,273 ms` median (upstream observed) | External daemon |

---

## 8. Study (wiki entries)

- [README.md](README.md) — OuroGreet documentation index
- [OWNER-DIRECTIVE.md](OWNER-DIRECTIVE.md) — `GRT-001`..`GRT-020` traceability matrix
- [ROADMAP.md](ROADMAP.md) — `M0`–`M7` milestone plan
- [DECISIONS.md](DECISIONS.md) — confirmed decisions and `OD-1`..`OD-5` owner decision briefs
- [RESEARCH.md](RESEARCH.md) — upstream baseline, crate/licence audit, and caveats

---

## 9. Finish (per-slice gate checklist)

- [ ] Workstation checks green: `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo doc --no-deps`, `cargo test`
- [ ] Supply-chain & hygiene green: `cargo-deny`, `cargo-machete`, 800-line file cap, `scripts/leakguard.py`
- [ ] Headless `sway` verification green on workstation (for `ouro-lock` slices)
- [ ] Flamegraph attached for hot-path changes (`ouro-lock` startup / sleep handoff)
- [ ] Fresh reviewer PASS (two independent reviewers for PAM, crypto, or `unsafe` paths)
- [ ] Public items documented with runnable examples; `docs/ourogreet/` and `FEATURES.md` updated
- [ ] Issue closed on merge into `ouro/main`
