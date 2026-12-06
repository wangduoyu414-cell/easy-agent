<div align="center">

<img src="assets/branding/easy-agent-icon-512.png" width="116" alt="奇米智能助手应用图标" />

<h1>奇米智能助手 · Easy Agent</h1>

<p>
  <strong>简体中文</strong> | <a href="README.en.md">English</a>
</p>

<p>
  <strong>一键下载、验签并安装 6 款常用 AI 与效率桌面客户端（Windows &amp; macOS）</strong><br />
  <sub>自动识别本机版本 · 直连官方渠道 · 校验签名与芯片架构 · 告别仿冒网站与装错安装包</sub>
</p>

<p>
  <a href="https://github.com/wangduoyu414-cell/easy-agent/releases/tag/v0.1.0-preview.6"><img src="https://img.shields.io/badge/release-v0.1.0--preview.6-2563eb?style=flat-square" alt="v0.1.0-preview.6" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS-0ea5e9?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/built%20with-Rust-ea580c?style=flat-square" alt="Rust" />
  <img src="https://img.shields.io/badge/status-validation--gated-d97706?style=flat-square" alt="Validation gated" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-475569?style=flat-square" alt="MIT license" /></a>
</p>

<p>
  <a href="#项目简介">项目简介</a> ·
  <a href="#支持的客户端">支持的 6 款应用</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#安全工作流程">工作流程</a> ·
  <a href="#平台验证状态">平台状态</a> ·
  <a href="#本地开发与构建">开发构建</a> ·
  <a href="https://www.wangduoyu.online/">奇米科技官网 ↗</a>
</p>

</div>

---

## 项目简介

**奇米智能助手（Easy Agent）** 是一款轻量、开源、默认失败关闭（Fail-Closed）的桌面安装助手，专为 **Claude Desktop、ChatGPT、WorkBuddy、Hermes Agent、CC Switch、Clash Verge Rev** 这 6 款常用 AI 与效率客户端打造。

日常安装这些工具时，最容易遇到**搜到仿冒下载站、分不清 Intel / Apple Silicon / ARM64 架构、不知道本机是否有新版**的问题。奇米智能助手把官方入口、包类型、签名主体与架构规则固定在本地应用中：打开即可自动识别本机已装版本，直连官方渠道下载并逐项校验签名与芯片架构，一键完成安全安装或更新；任一校验不通过自动中止，不执行远端脚本，不做软件捆绑。

| 核心特性 | 解决什么问题 |
| --- | --- |
| **本机状态一眼看清** | 启动自动检测操作系统、芯片架构、已装版本与安装位置，明确展示“可安装 / 可更新 / 已是最新 / 暂不可用”。 |
| **直连官方 + 严格验签** | 固定官方入口优先；下载后校验 SHA-256、平台签名、Bundle/Package 身份与架构，拒绝来路不明的安装包。 |
| **安全执行 + 安装后复检** | 在私有临时目录暂存并二次绑定文件，使用本地结构化安装命令，完成后复检实际安装结果，不伪装成功。 |
| **多任务隔离与可取消** | 不同客户端任务互不阻塞，下载与验证阶段可随时单独取消，失败原因透明可查。 |

## 支持的客户端

应用内固定管理以下 **6 款桌面客户端**，方便按需安装与更新：

| 图标 | 客户端 | 分类 | 一句话简介 | Windows 支持 | macOS 支持 |
| :---: | --- | :---: | --- | --- | --- |
| <img src="assets/icons/official/claude.png" width="28" alt="Claude Desktop" /> | **Claude Desktop** | `AI 对话` | Anthropic 官方桌面客户端，擅长深度推理、长文写作与代码辅助 | x64 / ARM64 官方完整 MSIX（不可用时使用同版本签名回退） | Intel / Apple Silicon Universal DMG 自动安装与更新 |
| <img src="assets/icons/official/chatgpt.png" width="28" alt="ChatGPT" /> | **ChatGPT** | `AI 对话` | OpenAI 官方桌面客户端，支持多模态对话、语音交互与全局快捷唤起 | x64 / ARM64 固定微软安装器（失败时自动切换官方完整 MSIX） | Intel / Apple Silicon 官方 Sparkle / ZIP 自动安装与更新 |
| <img src="assets/icons/official/workbuddy.png" width="28" alt="WorkBuddy" /> | **WorkBuddy** | `AI 办公` | 腾讯推出的桌面 AI 办公助手，覆盖日常写作、文档处理与高效协作 | x64 官方更新接口、腾讯签名与最终 EXE 复检 | Intel / Apple Silicon 官方 ZIP 与 Apple 身份复检 |
| <img src="assets/icons/official/cc-switch.png" width="28" alt="CC Switch" /> | **CC Switch** | `配置工具` | 开源 AI 编程配置切换工具，方便管理与切换 Claude Code 等环境配置 | x64 官方签名更新清单、minisign 验签与 MSI 安装 | Intel / Apple Silicon 签名归档、minisign 与 `.app` 复检 |
| <img src="assets/icons/official/clash-verge-rev.png" width="28" alt="Clash Verge Rev" /> | **Clash Verge Rev** | `网络代理` | 开源跨平台网络代理客户端，帮助稳定访问海外官方应用与服务 | x64 官方 GitHub 清单、minisign 验签与 NSIS 身份复检 | Intel / Apple Silicon 自动下载、验签、安装并复检稳定版 |
| <img src="assets/icons/official/hermes.png" width="28" alt="Hermes Agent" /> | **Hermes Agent** | `AI 代理` | Nous Research 开源桌面 AI Agent，支持自主规划任务与本地工具协作 | x64 官方 bootstrap，桌面与 runtime 状态分离检测 | Apple Silicon 验签后自动打开官方安装向导（Intel 不支持） |

> <sub>说明：“支持”表示对应安全分发合同已启用，不代表正式发布签名、全部真机或账号业务测试均已完成。详见 [实现与验证状态](docs/implementation-status.md)。</sub>

## 下载与安装

当前公开测试版本：[**`v0.1.0-preview.6`**](https://github.com/wangduoyu414-cell/easy-agent/releases/tag/v0.1.0-preview.6)（全部版本见 [GitHub Releases](https://github.com/wangduoyu414-cell/easy-agent/releases)）

| 适用系统 | 下载链接 | 当前验证范围与限制 |
| --- | --- | --- |
| **Windows x64** | [下载便携 EXE](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-windows-x64.exe) | 干净 Windows 11 虚拟机中原五款客户端首次安装、复检与独立启动通过；Claude 当前用户更新与 Clash Verge Rev 验签提权安装已走通；EXE 未签名。 |
| **Windows ARM64** | [下载便携 EXE](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-windows-arm64.exe) | 当前仅启用 Claude 与 ChatGPT；构建与 PE 资源检查通过，待 ARM64 真机验收，EXE 未签名。 |
| **macOS（Intel / Apple Silicon）** | [下载 Universal 验证 DMG](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/easy-agent-macos-universal-UNNOTARIZED-VALIDATION.dmg) | 通用包兼容 Intel 与 Apple Silicon；M1 原生构建与助手运行已验证；尚未经过 Apple 公证，仅用于受控验证。 |
| **完整性校验** | [下载 SHA256SUMS.txt](https://github.com/wangduoyu414-cell/easy-agent/releases/download/v0.1.0-preview.6/SHA256SUMS.txt) | 运行前建议核对文件 SHA-256 摘要。 |

> [!IMPORTANT]
> `奇米智能助手` 目前处于**测试预览阶段**，不是已签名的正式发行版：Windows EXE 尚未做 Authenticode 签名，macOS DMG 尚未经过 Apple 公证。**请勿关闭 Gatekeeper、删除 quarantine 或忽略系统签名警告来绕过验证。** 完整步骤、校验命令与排错请查看 [完整安装指南](docs/installation.md)。

> [!NOTE]
> `v0.1.0-preview.6` 两端已统一为「奇米智能助手」品牌与圆角图标：Clash Verge Rev 支持 macOS 自动安装；Apple Silicon 上的 Hermes 会自动验签并打开官方安装向导（仍需用户在向导中手动确认）。

## 安全工作流程

```mermaid
flowchart LR
    A[检测平台与本机已装版本] --> B[解析内置官方分发合同]
    B --> C[私有暂存下载 + 受控重定向]
    C --> D[校验摘要 / 签名 / 身份 / 架构]
    D --> E[执行前二次文件绑定]
    E --> F[Windows 结构化安装 / macOS 原子替换 .app]
    F --> G[安装后精确复检]
```

### 安全边界（Fail-Closed）

- **固定管理名单**：只管理上述 6 款客户端；远端响应无法新增主机、包类型、签名主体或产品身份。
- **拒绝远端脚本**：不执行服务器返回的 PowerShell、Shell 或安装参数，所有平台命令均由本地编译的 Rust 代码构造。
- **私有暂存与二次绑定**：在私有临时目录完成下载并限制重定向、文件名与大小；执行阶段严格使用已绑定的校验副本。
- **原生签名与身份校验**：Windows 校验 Authenticode、AppX/MSIX 身份与 PE 架构；macOS 校验 Bundle ID、Developer Team ID、Mach-O 架构、`codesign` 与 Gatekeeper。
- **证据不足即停止**：任一摘要、签名、身份、架构、版本合同或安装后复检缺失时默认中止。

## 平台验证状态

| 平台 | 当前启用范围 | 当前结论 |
| --- | --- | --- |
| **Windows x64** | WorkBuddy、Hermes、CC Switch、Claude、ChatGPT、Clash Verge Rev | 干净 Windows 11 中原有五款真实首次安装、复检与启动通过；Windows 10 中 CC Switch 通过；Clash Verge Rev 验签提权安装已走通，干净机回归与全量更新矩阵持续完善中。 |
| **Windows ARM64** | Claude、ChatGPT | 单文件 EXE、PE 架构、图标与版本资源已验证；其余客户端暂禁用，需 ARM64 真机整机验证。 |
| **macOS Intel** | WorkBuddy、CC Switch、Claude、ChatGPT、Clash 自动安装（Hermes 不支持） | 直接应用包的下载、Apple 身份校验、临时安装、更新与回滚链已验证；验证 DMG 尚未公证。 |
| **macOS Apple Silicon** | WorkBuddy、CC Switch、Claude、ChatGPT、Clash 自动安装；Hermes 启动官方向导 | ARM64 / Universal 包身份与架构链已验证，M1 原生构建与助手运行通过；待 Apple Silicon 真机完整使用验收与 Apple 公证。 |

<details>
<summary>查看已知使用限制与详细验证记录</summary>

- **WorkBuddy Mac 身份迁移**：已修复两种 Mac 架构的 Bundle ID 迁移并验证官方包临时安装与回滚；详见 [安装来源审计](evidence/distribution-source-audit-2026-09-06.md)。
- **Hermes Mac 安装边界**：官方 Apple Silicon 安装器默认追踪 `main`，缺少固定稳定版本与最终应用复检，因此仅提供验签后启动官方向导；固定源码在 M1 上的联调记录见 [真实运行证据](evidence/hermes-fixed-source-runtime-2026-09-06.md)。
- **图形驱动要求**：图形界面需要 OpenGL 2.0 或更高版本；缺少可用图形驱动的旧电脑或受限虚拟机可能无法启动。
- **ChatGPT Windows 版本检查**：会从固定 OpenAI MSIX 的受校验响应元数据读取最新版本；本机版本相同或更高时显示“已是最新版本”并禁用更新按钮，网络暂时无法确认时显示“检查更新”。
- **Hermes Windows 环境要求**：官方安装器会自动准备 Node、Python、Git 等依赖，无需预装；干净环境建议预留约 5 GB 可用内存、数 GB 磁盘空间及约 30 分钟安装时间。
- 详细测试证据与未关闭发布 Gate 请见 [实现与验证状态](docs/implementation-status.md) 与 [多环境测试报告](evidence/multi-environment-test-2026-08-21.md)。

</details>

## 本地开发与构建

前提环境：Rust stable（版本固定于 `rust-toolchain.toml`）；Windows 需 Visual Studio C++ Build Tools，macOS 需 Xcode Command Line Tools。

```bash
# 本地直接启动桌面应用
cargo run --release

# 格式化、测试与静态检查
cargo fmt --all -- --check
cargo test --all-targets
cargo clippy --all-targets --all-features -- -D warnings
```

完整构建脚本（Windows 便携 EXE、macOS Universal DMG）与制品校验命令见 [安装指南](docs/installation.md)。

## 相关文档

- [安装指南](docs/installation.md) — 下载、环境要求、构建、校验与排错
- [实现与验证状态](docs/implementation-status.md) — 平台支持矩阵、真实测试结果与剩余发布 Gate
- [维护手册](docs/maintenance.md) — 信任根、官方来源、回退服务与发布维护规则
- [GitHub 首页设计记录](docs/github-homepage-design.md) — 主页信息架构的调研与取舍
- [品牌资源说明](assets/branding/README.md) — 应用图标与多端资源规范
- [安全政策](SECURITY.md) — 漏洞私有报告通道与核心安全边界说明
- [参与贡献](CONTRIBUTING.md) — 本地检查要求、文档规范与安全变更流程

## 许可

本项目基于 [MIT License](LICENSE) 开源。第三方客户端及其商标、安装包和服务条款归各自权利人所有；本仓库不提交或托管任何第三方安装包。
