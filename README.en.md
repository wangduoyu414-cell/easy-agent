<div align="center">

<img src="assets/branding/easy-agent-icon-512.png" width="108" alt="Easy Agent icon" />

<h1>Easy Agent · 奇米智能助手</h1>

<p>
  <a href="README.md">简体中文</a> | <strong>English</strong>
</p>

<p>
  <strong>A fail-closed, signature-verifying official installer for 6 AI &amp; dev desktop clients (Windows &amp; macOS)</strong><br />
  <sub>Local version detection · Pinned official origins · Native signature &amp; arch checks · Zero remote scripts</sub>
</p>

<p>
  <a href="https://github.com/wangduoyu414-cell/easy-agent/releases/tag/v0.1.0-preview.6"><img src="https://img.shields.io/badge/release-v0.1.0--preview.6-2563eb?style=flat-square" alt="v0.1.0-preview.6" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS-0ea5e9?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/built%20with-Rust-ea580c?style=flat-square" alt="Rust" />
  <img src="https://img.shields.io/badge/status-validation--gated-d97706?style=flat-square" alt="Validation gated" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-475569?style=flat-square" alt="MIT license" /></a>
</p>

<p>
  <a href="#preview">Preview</a> ·
  <a href="#supported-clients">Supported Clients</a> ·
  <a href="#download--install">Download</a> ·
  <a href="#security-model">Security</a> ·
  <a href="#platform-status">Platform Status</a> ·
  <a href="#build--verify-locally">Build</a> ·
  <a href="https://www.wangduoyu.online/">Website ↗</a>
</p>

</div>

---

## Preview

<div align="center">
  <img src="assets/screenshots/macos-home.png" width="760" alt="Easy Agent running on macOS" />
</div>

## Why Easy Agent?

Non-technical users trying to install AI desktop clients routinely hit three issues: **SEO-poisoned fake download sites, mismatched CPU builds (x64 / ARM64 / Intel / Apple Silicon), and not knowing whether their installed version is up to date**.

**Easy Agent** is a lightweight Rust desktop installer for 6 widely used AI & dev clients. Official URLs, package formats, signing authorities, and architecture rules are compiled into the binary: it scans existing installations on launch, fetches directly from official origins, verifies digests and native signatures, and fails closed if any proof is missing—with zero remote scripts and zero bundling.

## Supported Clients

| Icon | Client | Category | Summary | Windows | macOS |
| :---: | --- | :---: | --- | --- | --- |
| <img src="assets/icons/official/claude.png" width="28" alt="Claude Desktop" /> | **Claude Desktop** | `AI Chat` | Official Anthropic desktop app for writing, reasoning, and coding | x64 / ARM64 official full MSIX (same-version signed fallback if blocked) | Intel / Apple Silicon Universal DMG auto-install & update |
| <img src="assets/icons/official/chatgpt.png" width="28" alt="ChatGPT" /> | **ChatGPT** | `AI Chat` | Official OpenAI desktop app with multimodal chat and voice | x64 / ARM64 Microsoft web installer (falls back to official MSIX) | Intel / Apple Silicon official Sparkle / ZIP auto-install & update |
| <img src="assets/icons/official/workbuddy.png" width="28" alt="WorkBuddy" /> | **WorkBuddy** | `AI Workspace` | Tencent desktop AI assistant for documents and daily work | x64 official update API, Tencent Authenticode & EXE post-check | Intel / Apple Silicon official ZIP & Apple identity post-check |
| <img src="assets/icons/official/cc-switch.png" width="28" alt="CC Switch" /> | **CC Switch** | `Dev Tool` | Open-source config switcher for Claude Code & AI CLI tools | x64 signed manifest, minisign & MSI install | Intel / Apple Silicon signed archive, minisign & `.app` post-check |
| <img src="assets/icons/official/clash-verge-rev.png" width="28" alt="Clash Verge Rev" /> | **Clash Verge Rev** | `Proxy` | Open-source cross-platform proxy client | x64 official GitHub manifest, minisign & NSIS registry post-check | Intel / Apple Silicon auto-download, verify, install & post-check |
| <img src="assets/icons/official/hermes.png" width="28" alt="Hermes Agent" /> | **Hermes Agent** | `AI Agent` | Nous Research open-source desktop AI agent | x64 official bootstrap with separate desktop & runtime detection | Apple Silicon verifies official DMG and launches setup wizard (Intel unsupported) |

> <sub>"Supported" means the fail-closed contract is enabled in [`config/trust-registry.toml`](config/trust-registry.toml), not that production signing or every device matrix is closed. See [Implementation Status](docs/implementation-status.md).</sub>

## Download & Install

Latest preview: [**`v0.1.0-preview.6`**](https://github.com/wangduoyu414-cell/easy-agent/releases/tag/v0.1.0-preview.6) (all releases: [GitHub Releases](https://github.com/wangduoyu414-cell/easy-agent/releases))

| Platform | Download | Verified Scope & Limits |
| --- | --- | --- |
| **Windows x64** | [Portable EXE](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-windows-x64.exe) | Clean Win11 first-install, post-check & launch passed for 5 clients; Claude update & Clash UAC install verified. Unsigned EXE. |
| **Windows ARM64** | [Portable EXE](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-windows-arm64.exe) | Claude & ChatGPT enabled; PE build checks passed; physical ARM64 test pending. Unsigned EXE. |
| **macOS (Intel / Apple Silicon)** | [Universal Validation DMG](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-macos-universal-UNNOTARIZED-VALIDATION.dmg) | Universal binary for Intel & Apple Silicon; M1 build & runtime verified. Ad-hoc signed, unnotarized — validation only. |
| **Checksums** | [SHA256SUMS.txt](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/SHA256SUMS.txt) | Verify SHA-256 digests before running. |

> [!IMPORTANT]
> **Easy Agent** is currently an **unsigned preview build** (no Windows Authenticode certificate, no Apple notarization yet). **Never disable Gatekeeper, strip quarantine, or bypass OS warnings.** Full setup and checksum commands are in [docs/installation.md](docs/installation.md).

## Security Model

```mermaid
flowchart LR
    A[Detect Local Versions] --> B[Match Embedded Contract]
    B --> C[Private Staged Download]
    C --> D[Verify Digest / Signature / Identity / Arch]
    D --> E[Pre-Exec File Re-Binding]
    E --> F[Structured Install / Atomic .app Swap]
    F --> G[Strict Post-Check]
```

- **Fixed Allowlist**: Only the 6 embedded clients are managed; remote metadata cannot add hosts, package formats, or signers.
- **No Remote Scripts**: Never executes server-returned PowerShell or shell payloads; all install commands are built locally in Rust.
- **Native Verification & Re-Binding**: Downloads stream into private temp directories with bounded redirects/sizes; Windows checks Authenticode/MSIX/PE arch, macOS checks Bundle ID/Team ID/Mach-O/`codesign`/Gatekeeper.
- **Fail-Closed**: Any missing signature, digest, architecture match, or post-check stops execution. See [SECURITY.md](SECURITY.md) for reporting vulnerabilities.

## Platform Status

| Platform | Enabled Clients | Status |
| --- | --- | --- |
| **Windows x64** | All 6 clients | Clean Win11 first-install & launch verified for 5 clients; CC Switch verified on Win10; Clash signed install verified on host. |
| **Windows ARM64** | Claude, ChatGPT | Portable EXE, PE arch & icon resources verified; physical ARM64 testing pending. |
| **macOS Intel** | 5 clients (Hermes unsupported) | Direct `.app` verification, staged install, update & rollback verified; DMG unnotarized. |
| **macOS Apple Silicon** | 5 auto-install + Hermes wizard | M1 native build, runtime & direct bundle verification passed; full device matrix & notarization pending. |

## Build & Verify Locally

Requires Rust stable (pinned in [`rust-toolchain.toml`](rust-toolchain.toml)), plus Xcode Command Line Tools (macOS) or Visual Studio C++ Build Tools (Windows).

```bash
cargo run --release                                            # Launch app locally
cargo fmt --all -- --check                                     # Format check
cargo test --all-targets                                       # 124 unit & security-boundary tests
cargo clippy --all-targets --all-features -- -D warnings       # Lint check
```

Packaging scripts and verification commands: [docs/installation.md](docs/installation.md).

## Docs & License

- [Installation Guide (ZH)](docs/installation.md) · [Implementation Status (ZH)](docs/implementation-status.md) · [Maintenance Runbook (ZH)](docs/maintenance.md)
- [Security Policy](SECURITY.md) · [Contributing (ZH)](CONTRIBUTING.md) · [MIT License](LICENSE)

Third-party clients, trademarks, and installers belong to their respective owners; this repository does not host third-party installers.
