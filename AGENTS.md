# OuroGreet: agent instructions

Public `GPL-3.0-only` fork of `tuigreet/tuigreet` providing a unified Linux `x86_64` `greetd` TTY greeter (`ouro-greet`), Wayland `ext-session-lock-v1` session locker (`ouro-lock`), and shared `ouro-greet-core` (`logind` sleep/power, PAM/IPC state machine).

Full hub rules: OuroHub [AGENTS.md](https://github.com/Moins-Technologies-Inc/OuroHub/blob/main/AGENTS.md). When this file and the hub differ, the stricter rule wins.

**Start here:** read `CURRENT_WORK.md`, `FEATURES.md`, and `docs/ourogreet/README.md`.

## Branch Model & Licence Boundary

- **Public `GPL-3.0-only` fork:** Retain upstream `LICENSE` and `tuigreet` copyright/attribution notices. Never claim FCL. Never link, import, or copy code from private commercial `libs/shared/*` crates or OuroNexus.
- **Branches:**
  - `main` mirrors upstream `tuigreet/tuigreet` `master` (fast-forward only via 7-day delayed sync).
  - `ouro/main` is the protected product branch (merge-only; never squash or rebase `main` into `ouro/main`).
  - Feature work branches from `ouro/main` in a separate git worktree (`<type>/<issue>-<slug>`).
- **Upstream sync hygiene:** Keep `release.yml` (upstream) disabled on the fork; keep diffs against upstream `crates/tuigreet*` minimal and additive where possible.

## Standards

- **Toolchain (after M0):** `rust-toolchain.toml` pinned to `channel = "1.100.0"`; every workspace crate `rust-version = "1.100"`, edition `2024`.
- **Lints:** `cargo clippy --all-targets --all-features -- -D warnings`, plus `unwrap_used`, `expect_used`, `panic`, `todo`, `dbg_macro`, `indexing_slicing`, `missing_docs` in non-test code.
- **Cargo hygiene:** `[workspace.lints.cargo] unused_dependencies = "deny"` and `.cargo/config.toml` `[registry] global-min-publish-age = "7 days"`; never override the cooldown without explicit owner security approval.
- **D-Bus:** Use `zbus >= 6.0` with `default-features = false, features = ["tokio"]` (avoiding `zbus 5` RustSec advisories and `async-io` conflicts).
- **File size:** Hard cap of 800 lines on every new or changed text file (excluding `.github/workflows/*.yml` and `Cargo.lock`).
- **Errors & secrets:** Typed error enums in `ouro-greet-core`, `anyhow` in binaries; `zeroize::Zeroizing` with redacted `Debug` for all secrets; `tracing` with structured fields — never log passwords, PINs, OTPs, raw `greetd` error text, or biometric data.
- **Reviews:** Fresh reviewer for every change; **two independent reviewers** for PAM, crypto, YubiKey, `fprintd`, `ext-session-lock-v1` fail-closed paths, or any `unsafe` block.

## Build Host & Testing

- **Workstation only:** All `cargo build`, `cargo clippy`, full `cargo test`, `cargo-deny`, `cargo-machete`, flamegraphs, and headless `sway` Wayland tests run on **the workstation**, never on **the laptop**.
- **Live display safety:** Never attach `ouro-lock` tests to the owner's live desktop session; use a private headless `sway` with its own `XDG_RUNTIME_DIR`.
- **Single-tenant target:** Linux `x86_64` local OS users only.

## Hooks & Privacy

- **Hub tier:** Configure `git config core.hooksPath "<hub checkout>/scripts/hooks"` once per checkout. Never use `--no-verify`.
- **Roles, not names:** Never commit real machine names, usernames, emails, LAN IPs, private hostnames, or absolute home paths; use roles (**the owner**, **the workstation**, **the laptop**, `<hub checkout>`).
- No `__pycache__/`, `*.pyc`, or credentials anywhere.

## Never

- Run `sudo`, `pkexec`, or polkit-authorised applies, or install/modify `/etc/pam.d/*`, `/etc/greetd/*`, or `/etc/polkit-1/*` on the owner's machines (owner-run privileged installation only).
- Decide open owner questions (`docs/ourogreet/DECISIONS.md`) for the owner.
- Force-push, rewrite published history, bypass hooks, weaken tests/lints, or run heavy work on **the laptop**.
