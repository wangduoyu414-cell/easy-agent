<div align="center">

<img src="assets/branding/easy-agent-icon-512.png" width="108" alt="奇米智能助手应用图标" />

<h1>奇米智能助手 · Easy Agent</h1>

<p>
  <strong>简体中文</strong> | <a href="README.en.md">English</a>
</p>

<p>
  <strong>一键直连官方、自动验签安装 6 款常用 AI 与效率桌面客户端（Windows &amp; macOS）</strong><br />
  <sub>自动识别本机版本 · 校验签名与芯片架构 · 不跑远端脚本 · 不捆绑任何软件</sub>
</p>

<p>
  <a href="https://github.com/wangduoyu414-cell/easy-agent/releases/tag/v0.1.0-preview.6"><img src="https://img.shields.io/badge/release-v0.1.0--preview.6-2563eb?style=flat-square" alt="v0.1.0-preview.6" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS-0ea5e9?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/built%20with-Rust-ea580c?style=flat-square" alt="Rust" />
  <img src="https://img.shields.io/badge/status-validation--gated-d97706?style=flat-square" alt="Validation gated" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-475569?style=flat-square" alt="MIT license" /></a>
</p>

<p>
  <a href="#界面预览">界面预览</a> ·
  <a href="#支持的客户端">支持的 6 款应用</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#安全机制">安全机制</a> ·
  <a href="#平台验证状态">平台状态</a> ·
  <a href="#本地开发与构建">开发构建</a> ·
  <a href="https://www.wangduoyu.online/">奇米科技官网 ↗</a>
</p>

</div>

---

## 界面预览

<div align="center">
  <img src="assets/screenshots/macos-home.png" width="760" alt="奇米智能助手 macOS 实机界面" />
</div>

## 为什么做这个工具？

平时帮身边的同事和朋友装 AI 桌面客户端，最常遇到三件事：**搜到山寨下载站、分不清 Intel / Apple Silicon / ARM64 安装包、装完不知道本机是不是最新版**。

**奇米智能助手（Easy Agent）** 用 Rust 写了一个轻量桌面工具，只管下面 6 款常用软件：官方入口、包类型、签名主体和芯片架构规则全部写死在本地程序里。打开自动检测本机已装版本，直连官方下载并逐项验签，有一项对不上就直接中止，绝不跑远端脚本，也不做软件捆绑。

## 支持的客户端

| 图标 | 客户端 | 分类 | 一句话说明 | Windows | macOS |
| :---: | --- | :---: | --- | --- | --- |
| <img src="assets/icons/official/claude.png" width="28" alt="Claude Desktop" /> | **Claude Desktop** | `AI 对话` | Anthropic 官方桌面客户端，适合写作、推理与编程 | x64 / ARM64 官方完整 MSIX（受限时走同版本签名回退） | Intel / Apple Silicon Universal DMG 自动安装与更新 |
| <img src="assets/icons/official/chatgpt.png" width="28" alt="ChatGPT" /> | **ChatGPT** | `AI 对话` | OpenAI 官方桌面客户端，支持多模态对话与语音 | x64 / ARM64 微软安装器（失败时自动切换官方 MSIX） | Intel / Apple Silicon 官方 Sparkle / ZIP 自动安装与更新 |
| <img src="assets/icons/official/workbuddy.png" width="28" alt="WorkBuddy" /> | **WorkBuddy** | `AI 办公` | 腾讯桌面 AI 办公助手，覆盖文档与日常协作 | x64 官方更新接口、腾讯签名与 EXE 复检 | Intel / Apple Silicon 官方 ZIP 与 Apple 身份复检 |
| <img src="assets/icons/official/cc-switch.png" width="28" alt="CC Switch" /> | **CC Switch** | `配置工具` | 开源 AI 编程配置切换工具，方便管理 Claude Code 等环境 | x64 官方签名清单、minisign 验签与 MSI 安装 | Intel / Apple Silicon 签名归档、minisign 与 `.app` 复检 |
| <img src="assets/icons/official/clash-verge-rev.png" width="28" alt="Clash Verge Rev" /> | **Clash Verge Rev** | `网络代理` | 开源跨平台网络代理客户端，保障稳定访问海外服务 | x64 官方 GitHub 清单、minisign 验签与注册表复检 | Intel / Apple Silicon 自动下载、验签、安装并复检 |
| <img src="assets/icons/official/hermes.png" width="28" alt="Hermes Agent" /> | **Hermes Agent** | `AI 代理` | Nous Research 开源桌面 AI Agent，支持本地工具协作 | x64 官方 bootstrap，桌面与 runtime 分离检测 | Apple Silicon 验签后启动官方安装向导（Intel 不支持） |

> <sub>“支持”表示对应安全合同已在 [`config/trust-registry.toml`](config/trust-registry.toml) 中启用，不代表正式发布签名或全部真机矩阵均已收口。详见 [实现与验证状态](docs/implementation-status.md)。</sub>

## 下载与安装

当前公开测试版本：[**`v0.1.0-preview.6`**](https://github.com/wangduoyu414-cell/easy-agent/releases/tag/v0.1.0-preview.6)（全部版本见 [GitHub Releases](https://github.com/wangduoyu414-cell/easy-agent/releases)）

| 系统 | 下载 | 说明与限制 |
| --- | --- | --- |
| **Windows x64** | [下载便携 EXE](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-windows-x64.exe) | 干净 Win11 中原五款首次安装、复检与启动通过；Claude 更新与 Clash 验签安装已走通；EXE 未签名。 |
| **Windows ARM64** | [下载便携 EXE](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-windows-arm64.exe) | 当前启用 Claude 与 ChatGPT；构建与 PE 检查通过，待 ARM64 真机验收；EXE 未签名。 |
| **macOS（Intel / Apple Silicon）** | [下载 Universal 验证 DMG](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-macos-universal-UNNOTARIZED-VALIDATION.dmg) | 兼容 Intel 与 Apple Silicon；M1 构建与运行已验证；尚未经 Apple 公证，仅用于受控验证。 |
| **完整性校验** | [下载 SHA256SUMS.txt](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/SHA256SUMS.txt) | 运行前建议核对 SHA-256 摘要。 |

> [!IMPORTANT]
> 本项目目前是**测试预览版**，不是已签名的正式发行版：Windows EXE 尚未做 Authenticode 签名，macOS DMG 尚未经 Apple 公证。**请勿关闭 Gatekeeper、删除 quarantine 或忽略系统警告来绕过校验。** 详细校验命令与排错见 [安装指南](docs/installation.md)。

## 安全机制

```mermaid
flowchart LR
    A[扫描本机已装版本] --> B[匹配内置官方合同]
    B --> C[私有暂存下载]
    C --> D[校验摘要 / 签名 / 身份 / 架构]
    D --> E[执行前二次文件绑定]
    E --> F[安全安装 / 原子替换]
    F --> G[安装后精确复检]
```

- **固定名单**：只管上述 6 款软件，远端接口无法新增域名、包型、签名主体或产品身份。
- **不跑远端脚本**：不执行服务器下发的 PowerShell / Shell，所有安装命令由本地 Rust 代码构造。
- **原生验签 + 二次绑定**：私有目录暂存下载并限制重定向与大小；Windows 核对 Authenticode / MSIX / PE 架构，macOS 核对 Bundle ID / Team ID / Mach-O / `codesign` / Gatekeeper。
- **默认失败关闭（Fail-Closed）**：任一校验或安装后复检缺失直接中止，不把未知状态伪装成成功。

## 平台验证状态

| 平台 | 启用范围 | 当前状态 |
| --- | --- | --- |
| **Windows x64** | 全部 6 款 | 干净 Win11 原五款首次安装与启动通过；Win10 中 CC Switch 通过；Clash 验签提权安装已走通。 |
| **Windows ARM64** | Claude、ChatGPT | 便携 EXE、PE 架构与图标资源已校验；待 ARM64 真机整机测试。 |
| **macOS Intel** | 除 Hermes 外 5 款 | 直接应用包下载、Apple 身份、临时安装/更新/回滚链已验证；DMG 待公证。 |
| **macOS Apple Silicon** | 5 款自动安装 + Hermes 官方向导 | M1 原生构建、运行及直接包校验链已验证；待全量真机矩阵与 Apple 公证。 |

<details>
<summary>查看已知限制与历史测试证据</summary>

- **WorkBuddy Mac 身份迁移**：已适配新 Bundle ID `com.tencent.workbuddy.mac`，详见 [安装来源审计](evidence/distribution-source-audit-2026-09-06.md)。
- **Hermes Mac 边界**：官方 Apple Silicon DMG 默认追踪 `main`，仅验签后自动启动官方向导；M1 源码联调见 [真实运行证据](evidence/hermes-fixed-source-runtime-2026-09-06.md)。
- **图形要求**：GUI 需要 OpenGL 2.0+，缺少图形驱动的受限虚拟机可能无法启动。
- **Hermes Windows 开销**：官方安装器会自动准备 Node/Python/Git，干净环境建议预留约 5 GB 内存与约 30 分钟。
- 完整记录见 [实现与验证状态](docs/implementation-status.md) 与 [多环境测试报告](evidence/multi-environment-test-2026-08-21.md)。

</details>

## 本地开发与构建

需要 Rust stable（版本见 [`rust-toolchain.toml`](rust-toolchain.toml)），macOS 需 Xcode Command Line Tools，Windows 需 Visual Studio C++ Build Tools。

```bash
cargo run --release                                            # 启动本地应用
cargo fmt --all -- --check                                     # 格式检查
cargo test --all-targets                                       # 124 项单元与安全边界测试
cargo clippy --all-targets --all-features -- -D warnings       # 静态检查
```

打包脚本与制品校验见 [安装指南](docs/installation.md)。

## 相关文档

- [安装指南](docs/installation.md) · [实现与验证状态](docs/implementation-status.md) · [维护手册](docs/maintenance.md)
- [安全政策](SECURITY.md) · [参与贡献](CONTRIBUTING.md) · [品牌资源说明](assets/branding/README.md) · [主页设计记录](docs/github-homepage-design.md)

## 许可

基于 [MIT License](LICENSE) 开源。第三方客户端及其商标与安装包归各自权利人所有，本仓库不托管任何第三方安装包。
