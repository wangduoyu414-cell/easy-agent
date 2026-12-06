<div align="center">

<img src="assets/branding/easy-agent-icon-512.png" width="116" alt="Qimi Assistant (Easy Agent) icon" />

<h1>Easy Agent · 奇米智能助手</h1>

<p>
  <a href="README.md">简体中文</a> | <strong>English</strong>
</p>

<p>
  <strong>A fail-closed, signature-verifying official installer for 6 AI &amp; productivity desktop clients (Windows &amp; macOS)</strong><br />
  <sub>Local version detection · Official endpoints only · Cryptographic signature &amp; architecture verification · Zero remote scripts</sub>
</p>

<p>
  <a href="https://github.com/wangduoyu414-cell/easy-agent/releases/tag/v0.1.0-preview.6"><img src="https://img.shields.io/badge/release-v0.1.0--preview.6-2563eb?style=flat-square" alt="v0.1.0-preview.6" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS-0ea5e9?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/built%20with-Rust-ea580c?style=flat-square" alt="Rust" />
  <img src="https://img.shields.io/badge/status-validation--gated-d97706?style=flat-square" alt="Validation gated" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-475569?style=flat-square" alt="MIT license" /></a>
</p>

<p>
  <a href="#overview">Overview</a> ·
  <a href="#supported-clients">Supported Clients</a> ·
  <a href="#download--install">Download</a> ·
  <a href="#security-architecture">Security</a> ·
  <a href="#platform-verification-status">Platform Status</a> ·
  <a href="#build--verify-locally">Development</a> ·
  <a href="https://www.wangduoyu.online/">Website ↗</a>
</p>

</div>

---

## Overview

**Easy Agent (奇米智能助手)** is a lightweight, open-source, **fail-closed** desktop installer written in Rust for **Claude Desktop, ChatGPT Desktop, WorkBuddy, Hermes Agent, CC Switch, and Clash Verge Rev**.

Installing AI desktop clients across Windows and macOS routinely exposes everyday users to **spoofed download sites, mismatched CPU architectures (x64 / ARM64 / Intel / Apple Silicon), and silent update failures**. Easy Agent solves this by compiling strict, per-product distribution contracts directly into the binary: it detects existing local installations, downloads directly from pinned official origins into private staging directories, verifies cryptographic signatures, package identities, and CPU architectures, and aborts on any missing proof — never executing remote shell scripts or bundling third-party software.

| Capability | What It Solves |
| --- | --- |
| **Local Installation Detection** | Detects OS, CPU architecture, installed versions, and install locations on startup; clearly distinguishes *Install*, *Update*, *Up to Date*, and *Unavailable*. |
| **Pinned Official Origins & Verification** | Official endpoints first; verifies SHA-256 digests, updater signatures (minisign / Sparkle Ed25519), Authenticode / Apple `codesign` & Gatekeeper, Bundle/Package identity, and Mach-O/PE architecture. |
| **Fail-Closed Execution & Post-Check** | Private staging directories, second-stage file identity re-binding before execution, locally constructed structured install commands, and post-install verification. |
| **Isolated Per-Product Tasks** | Independent per-client tasks with safe cancellation during download/verification and transparent failure diagnostics (never masking unknown results as success). |

## Supported Clients

Easy Agent manages a **fixed allowlist of 6 desktop clients** (remote metadata can never add new hosts, package types, signers, or products):

| Icon | Client | Category | Summary | Windows | macOS |
| :---: | --- | :---: | --- | --- | --- |
| <img src="assets/icons/official/claude.png" width="28" alt="Claude Desktop" /> | **Claude Desktop** | `AI Chat` | Official Anthropic desktop app for reasoning, writing, and coding | x64 / ARM64 official full MSIX (with same-version signed fallback when region/network blocked) | Intel / Apple Silicon Universal DMG auto-install & update |
| <img src="assets/icons/official/chatgpt.png" width="28" alt="ChatGPT" /> | **ChatGPT** | `AI Chat` | Official OpenAI desktop app with multimodal chat, voice, and quick launcher | x64 / ARM64 pinned Microsoft web installer (falls back to official full MSIX + offline license) | Intel / Apple Silicon official Sparkle appcast / ZIP auto-install |
| <img src="assets/icons/official/workbuddy.png" width="28" alt="WorkBuddy" /> | **WorkBuddy** | `AI Workspace` | Tencent desktop AI workspace assistant for documents and productivity | x64 official update API, Tencent Authenticode signature & EXE post-check | Intel / Apple Silicon official ZIP & Apple identity post-check |
| <img src="assets/icons/official/cc-switch.png" width="28" alt="CC Switch" /> | **CC Switch** | `Dev Tool` | Open-source AI coding configuration switcher for Claude Code & CLI environments | x64 signed update manifest, minisign verification & MSI install | Intel / Apple Silicon signed archive, minisign & `.app` post-check |
| <img src="assets/icons/official/clash-verge-rev.png" width="28" alt="Clash Verge Rev" /> | **Clash Verge Rev** | `Proxy` | Open-source cross-platform proxy client for reliable access to global services | x64 official GitHub manifest, minisign & NSIS registry identity post-check | Intel / Apple Silicon auto-download, verify, install & post-check |
| <img src="assets/icons/official/hermes.png" width="28" alt="Hermes Agent" /> | **Hermes Agent** | `AI Agent` | Nous Research open-source desktop AI agent with autonomous local tool execution | x64 official bootstrap with separate desktop & runtime status detection | Apple Silicon verifies official DMG and launches vendor setup wizard (Intel unsupported) |

> <sub>"Supported" means the corresponding fail-closed contract is enabled in [`config/trust-registry.toml`](config/trust-registry.toml), not that production signing or full account/end-to-end matrices are closed. See [Implementation & Verification Status](docs/implementation-status.md).</sub>

## Download & Install

Latest preview release: [**`v0.1.0-preview.6`**](https://github.com/wangduoyu414-cell/easy-agent/releases/tag/v0.1.0-preview.6) (all releases: [GitHub Releases](https://github.com/wangduoyu414-cell/easy-agent/releases))

| Platform | Download | Verified Scope & Limits |
| --- | --- | --- |
| **Windows x64** | [Download Portable EXE](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-windows-x64.exe) | Verified clean Windows 11 first-install, post-check & standalone launch for the initial 5 clients; Claude current-user update & Clash Verge Rev UAC install verified. Unsigned EXE. |
| **Windows ARM64** | [Download Portable EXE](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-windows-arm64.exe) | Claude & ChatGPT enabled; PE architecture and resources verified; awaits physical ARM64 machine acceptance. Unsigned EXE. |
| **macOS (Intel / Apple Silicon)** | [Download Universal Validation DMG](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-macos-universal-UNNOTARIZED-VALIDATION.dmg) | Universal binary for Intel & Apple Silicon; M1 native build and assistant execution verified. Ad-hoc signed, unnotarized — for controlled validation only. |
| **Checksums** | [Download SHA256SUMS.txt](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/SHA256SUMS.txt) | Verify SHA-256 digests before running. |

> [!IMPORTANT]
> **Easy Agent** is currently a **validation preview**, not a signed production distribution: Windows EXEs are not Authenticode-signed and the macOS DMG is not Apple-notarized. **Never disable Gatekeeper, strip quarantine attributes, or bypass OS signature warnings.** Full setup, checksum commands, and troubleshooting are in [docs/installation.md](docs/installation.md).

## Security Architecture

```mermaid
flowchart LR
    A[Detect OS, Arch & Local Versions] --> B[Match Embedded Trust Contract]
    B --> C[Private Staged Download + Bounded Redirects]
    C --> D[Verify Digest / Signature / Identity / Arch]
    D --> E[Pre-Execution File Re-Binding]
    E --> F[Windows Structured Install / macOS Atomic .app Swap]
    F --> G[Strict Post-Install Verification]
```

### Fail-Closed Security Invariants

- **Fixed Product & Host Allowlist**: Only the 6 embedded clients are managed; remote metadata cannot introduce new hosts, package types, signing authorities, or package identities.
- **No Remote Script Execution**: Never executes server-returned PowerShell, shell scripts, or arbitrary installer flags; all OS commands are built locally in compiled Rust.
- **Private Staging & TOCTOU Re-Binding**: Downloads stream into private temporary directories with redirect, filename, and size limits; execution re-verifies the exact staged file identity before running.
- **Native Platform Verification**: Windows verifies Authenticode, AppX/MSIX publisher & family identity, and PE architecture; macOS verifies Bundle ID, Developer Team ID, Mach-O architecture, `codesign`, and Gatekeeper.
- **Stop on Missing Evidence**: Any missing digest, signature, identity, architecture, version contract, or post-install check fails closed. See [SECURITY.md](SECURITY.md) for reporting guidelines.

## Platform Verification Status

| Platform | Enabled Clients | Current Status |
| --- | --- | --- |
| **Windows x64** | All 6 clients | Clean Windows 11 first-install, post-check & launch passed for 5 clients; CC Switch passed on Windows 10; Clash Verge Rev signed install verified on host. |
| **Windows ARM64** | Claude, ChatGPT | Portable EXE, PE architecture, icon & version resources verified; physical ARM64 test matrix pending. |
| **macOS Intel** | WorkBuddy, CC Switch, Claude, ChatGPT, Clash (Hermes unsupported) | Direct `.app` download, Apple identity check, staged install, update & rollback verified; DMG unnotarized. |
| **macOS Apple Silicon** | WorkBuddy, CC Switch, Claude, ChatGPT, Clash; Hermes launches vendor wizard | ARM64/Universal identity & architecture chain verified on M1; full real-device end-to-end matrix & Apple notarization pending. |

## Build & Verify Locally

Requires Rust stable (pinned in [`rust-toolchain.toml`](rust-toolchain.toml)), plus Xcode Command Line Tools on macOS or Visual Studio C++ Build Tools on Windows.

```bash
# Run the desktop application locally
cargo run --release

# Formatting, test suite (124 tests including security-boundary contracts), and Clippy
cargo fmt --all -- --check
cargo test --all-targets
cargo clippy --all-targets --all-features -- -D warnings
```

See [docs/installation.md](docs/installation.md) for Windows portable EXE and macOS Universal DMG packaging scripts.

## Documentation

- [Installation Guide (ZH)](docs/installation.md) — downloads, requirements, local builds, and troubleshooting
- [Implementation & Verification Status (ZH)](docs/implementation-status.md) — support matrix, real test evidence, and open release gates
- [Maintenance Runbook (ZH)](docs/maintenance.md) — trust roots, official feeds, verified fallback policy, and release rules
- [Security Policy](SECURITY.md) — vulnerability reporting and trust-boundary scope
- [Contributing Guide (ZH)](CONTRIBUTING.md) — local checks and security-sensitive PR policy

## License

Released under the [MIT License](LICENSE). Third-party desktop clients, trademarks, installers, and terms of service belong to their respective owners; this repository does not host or redistribute third-party installers.
