# Security Policy / 安全政策

## Reporting a Vulnerability / 漏洞报告

**Easy Agent (奇米智能助手)** is designed as a fail-closed desktop installer assistant. If you discover a security vulnerability—especially any bypass of URL allowlists, redirect checks, signature/digest verification, archive extraction boundaries, TOCTOU file binding, or privilege escalation—please **do not** disclose it in a public GitHub issue.

Please report vulnerabilities privately via:

1. **GitHub Private Vulnerability Reporting**: use the **Security → Advisories → Report a vulnerability** button on this repository (`https://github.com/wangduoyu414-cell/easy-agent/security/advisories/new`).
2. **Maintainer Website**: [https://www.wangduoyu.online/](https://www.wangduoyu.online/)

When reporting, please include:
- Affected platform and architecture (`Windows x64/ARM64` or `macOS Intel/Apple Silicon`)
- Exact release tag or commit SHA
- Minimal reproduction steps and expected vs. actual fail-closed behavior

We aim to acknowledge reports within 72 hours and provide a fix or mitigation plan as quickly as possible.

---

## Security Boundaries & Scope / 安全边界与范围

The following invariants are strictly enforced and covered by [`tests/security_boundaries.rs`](tests/security_boundaries.rs):

- **Fixed trust registry** ([`config/trust-registry.toml`](config/trust-registry.toml)): remote responses cannot expand allowed hosts, package formats, signing subjects, or product identities.
- **No remote script execution**: installer commands are constructed locally in Rust; remote PowerShell/Shell payloads are never executed.
- **Private staging & pre-execution binding**: artifacts download into private temporary directories with bounded redirects and size limits, and file identity (SHA-256 + metadata) is re-verified before execution.
- **Platform-native verification**:
  - Windows: Authenticode signer, MSIX/AppX publisher & package family, PE architecture.
  - macOS: Bundle ID, Apple Developer Team ID, Mach-O architecture, `codesign`, and Gatekeeper checks.
- **Release artifact honesty**: preview builds (`v*-preview.*`) are currently unsigned/unnotarized for validation only; users should never disable Gatekeeper or remove quarantine flags to bypass OS protections.
