# OuroGreet Build, Test & Installation Guide

**Status:** Planning only (no OuroGreet product code merged yet; commands below document the planned workflow and current upstream baseline).
**Tracking issues:** `Moins-Technologies-Inc/OuroGreet#1`, `Moins-Technologies-Inc/OuroHub#258`
**Target platform:** Linux `x86_64` only

---

## 1. Execution Host Rules

- **Heavy work runs on the workstation only:** All `cargo build`, `cargo clippy`, full `cargo test`, `cargo-deny`, `cargo-machete`, flamegraphs, and headless `sway` Wayland tests run on **the workstation**, never on **the laptop**.
- **Local checks on the laptop:** Only lightweight read-only checks (`git`, `wc -l`, `scripts/leakguard.py`, `sh -n`).
- **Live display safety:** `ouro-lock` visual and protocol tests must **never** attach to the owner's live desktop session; they run inside a private headless `sway` instance with an isolated `XDG_RUNTIME_DIR`.

## 2. Rust Toolchain & Cargo Hygiene

- **Upstream baseline (current checkout `1587ae8`):** `rust-toolchain.toml` currently pins `nightly-2026-03-13` and `Cargo.toml` sets `rust-version = "1.95.0"` (edition `2024`).
- **Target Ouro standard (delivered in `M0` / `GRT-M0-2`):**
  - `rust-toolchain.toml` pinned to `channel = "1.100.0"` (`profile = "minimal"`, components `rustfmt`, `clippy`, `rust-src`).
  - Workspace `rust-version = "1.100"`, edition `2024`.
  - `[workspace.lints.cargo] unused_dependencies = "deny"` and `.cargo/config.toml` `[registry] global-min-publish-age = "7 days"`.
  - Never override the 7-day publish cooldown without explicit owner security approval.

## 3. Standard Verification Commands (Workstation)

Once `M0` lands, run on **the workstation** inside a synced copy with its own `CARGO_TARGET_DIR`:

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps
cargo test
```

### NSS Mock Tests (Upstream `tuigreet-system`)
Upstream user-menu tests require `libnss_wrapper` so tests do not read real host accounts:

```sh
export NSS_WRAPPER_PASSWD=contrib/fixtures/passwd
export NSS_WRAPPER_GROUP=contrib/fixtures/group
LD_PRELOAD=/usr/lib/libnss_wrapper.so cargo test --all-features
```

### Headless Wayland Tests (`ouro-lock`, M3+)
Run on **the workstation** inside an isolated headless `sway` compositor (`WLR_BACKENDS=headless`, `WLR_LIBINPUT_NO_DEVICES=1`, dedicated `XDG_RUNTIME_DIR`) to verify `ext-session-lock-v1` multi-output locking, hotplug, fail-closed crash semantics, and `PrepareForSleep` inhibitor ordering.

## 4. Hooks & Privacy Gate

OuroGreet is a **hub-tier** public fork (`GPL-3.0-only`). Configure the hub hooks once per checkout:

```sh
git config core.hooksPath "<hub checkout>/scripts/hooks"
```

Run the leak guard before any commit or push (never use `--no-verify`):

```sh
python3 "<hub checkout>/scripts/leakguard.py" check --staged
```

## 5. Privileged System Installation (Owner-Run Only)

Agents **never** run `sudo`, `pkexec`, or modify live system files (`/etc/pam.d/*`, `/etc/greetd/config.toml`, `/etc/polkit-1/rules.d/*`). The owner builds and installs:
- The Arch `x86_64` package (`PKGBUILD`, delivered in `M7` / `GRT-M7-3`).
- `/etc/greetd/config.toml` and `/etc/pam.d/greetd` (plus `/etc/pam.d/greetd-greeter` per `OD-5`).
- Polkit rules granting the `greeter` user sleep/hibernate permissions if desired (`M2`).
- `hypridle` / `ouro-lock` lock-before-sleep integration (`M3`) and `OuroPamSelector` / `pam_u2f` / `fprintd` PAM stacks (`M4`).
