# Argus 打包构建流程调研

本页说明 Argus 的打包与构建流程：哪些功能负责编译、安装包、签名和发布，各步骤如何衔接，以及机器、工具和密钥由谁提供。读者是维护者、贡献者和需要评估发布流程的技术读者。

调研基线为 `main` 提交 `aa631b7c`（2026-12-19），下文只描述仓库当前实现。

## 速读结论

| 问题 | 结论 |
| --- | --- |
| 打包机器是谁的 | GitHub 提供的托管虚拟机；仓库未配置 self-hosted 运行器 |
| 谁真正执行打包 | 仓库脚本、Cargo 与 NSIS；GitHub Actions 只负责触发、调度、制品传递和发布 |
| 哪些平台 | Windows x64 与 Windows ARM64，分别在 `windows-latest` 与 `windows-11-arm` 原生运行器上构建 |
| 什么时候打包 | `package.yml` 手动或 nightly 调用时构建未签名包；推送 `v*` 标签后 `release.yml` 构建、签名并发布 |
| 签哪些东西 | 应用内更新签名由 `argus-update-signer` 完成；Authenticode 代码签名只在 `signing.yml` 验证，正式发布目前仍未做 Authenticode 签名 |
| 多平台软件通常怎么做 | 主流工具在原生操作系统运行器上并行构建各平台产物，部分纯 Rust 项目用交叉编译补充；Argus 属于前者 |

## 打包功能清单

打包不是单个 action，而是由多个脚本和工具串成的流水线。

| 功能 | 做什么 | 提供方与入口 |
| --- | --- | --- |
| 编译 | 先编译 `argus-service` 的任务管理器启动器与恢复程序，再编译并嵌入 `argus.exe` | Cargo；[scripts/build.mjs](scripts/build.mjs) 编排 |
| 收集与校验程序 | 读取版本信息、校验 PE 架构、核对 `comctl32.dll` 导入 | [scripts/bundle.mjs](scripts/bundle.mjs)、[scripts/lib/windows-target.mjs](scripts/lib/windows-target.mjs)、[scripts/lib/pe-imports.mjs](scripts/lib/pe-imports.mjs) |
| 生成安装包 | 渲染 NSIS 模板，生成多语言安装脚本并调用 `makensis.exe` | [installer-template.nsi](packaging/windows/installer-template.nsi)、NSIS；[scripts/install-nsis.ps1](scripts/install-nsis.ps1) 安装固定版本 |
| 免安装程序 | 发布构建的 `argus.exe` 直接作为免安装版 | Cargo 产物 |
| 更新签名 | 为安装包与多语言更新内容生成 Minisign 签名，可选附加 ML-DSA-65 签名 | [tools/update-signer](tools/update-signer/src/main.rs)；密钥来自仓库 Secrets |
| 签名校验 | 用仓库内置公钥核对签名与版本号 | [scripts/release.mjs](scripts/release.mjs) 的 `check-signature` |
| 更新清单 | 生成旧版兼容清单与按语言拆分内容的 `-v2` 清单 | [scripts/release.mjs](scripts/release.mjs) 的 `manifest`、`notes-envelopes` |
| 安装冒烟 | 静默安装，核对卸载项、版本、更新类型，再静默卸载 | 工作流中的 PowerShell；[scripts/uninstall-smoke.mjs](scripts/uninstall-smoke.mjs) |
| 升级与特权冒烟 | 从最新正式版覆盖安装；安装、更新、修复、卸载特权服务并替换任务管理器 | [scripts/upgrade-smoke.mjs](scripts/upgrade-smoke.mjs)、[scripts/privileged-smoke.mjs](scripts/privileged-smoke.mjs)；仅限一次性环境 |
| 接受检查 | 新构建与更新通道当前提供的版本核对清单、安装包和更新内容签名 | [scripts/update-acceptance.mjs](scripts/update-acceptance.mjs) |
| Authenticode 验证 | 构建、用 `evsign` 签署 5 类 PE 文件、验证证书链与 8 个落盘副本，再安装卸载 | [signing.yml](.github/workflows/signing.yml)、[scripts/evsign.mjs](scripts/evsign.mjs)；手动触发，不发布 Release |
| 发布与分发 | 创建 GitHub Release；按仓库变量决定是否部署官网和提交 WinGet | [release.yml](.github/workflows/release.yml)、[website.yml](.github/workflows/website.yml)、[winget.yml](.github/workflows/winget.yml) |

## 流程

### 测试打包：package.yml

[package.yml](.github/workflows/package.yml) 可手动运行，也可由 nightly 调用。它按架构生成未签名的安装包与免安装程序，并上传制品，不发布 Release。

```text
触发 package.yml（arch: arm64 / x64 / all）
  -> 选择 windows-latest、windows-11-arm 运行器与对应 Rust 工具链
  -> 安装 Node、pnpm、NSIS 3.13 与 Rust
  -> pnpm install
  -> node scripts/build.mjs --installer --arch <arch>
       -> cargo build argus-service 辅助程序
       -> cargo build argus.exe
       -> scripts/bundle.mjs 渲染 NSIS 并调用 makensis
  -> 静默安装、检查卸载项与更新类型、静默卸载
  -> 收集安装包、免安装程序与 SHA256SUMS.txt
  -> actions/upload-artifact 上传制品
```

构建阶段不注入应用内更新私钥，产物不带签名。nightly 调用时制品保留 7 天，手动运行默认保留 14 天。

### 正式发布：release.yml

推送 `v*` 标签后，[release.yml](.github/workflows/release.yml) 按依赖顺序执行：

```text
push v* 标签
  -> verify：核对标签、版本号、更新日志、更新公钥，确认标签在 main 上
  -> check：调用 check.yml 完整检查
  -> build（x64 / arm64 各自原生运行器）
       -> 安装 NSIS、Node、pnpm 与 Rust
       -> node scripts/build.mjs --installer --arch <arch>
       -> cargo build argus-update-signer
       -> 为安装包与更新内容执行 argus-update-signer
       -> 用仓库公钥校验签名
       -> 静默安装与卸载冒烟
  -> manifest：汇总双架构产物，生成清单与校验和
  -> accept：新构建与当前更新通道版本核对清单和安装包
  -> publish：发布 GitHub Release；预发布只更新测试版清单
  -> website / winget：按仓库变量决定是否部署官网与提交 WinGet
```

发布流程不在构建步骤中执行 Authenticode 签名；`argus-update-signer` 只为安装包和更新内容生成应用内更新签名（Minisign，配置后另含 ML-DSA）。

### 代码签名验证：signing.yml

[signing.yml](.github/workflows/signing.yml) 手动运行，支持 `x64`、`arm64` 或 `all`。它在双架构运行器上从干净源码构建，按阶段用 [`evsign`](https://www.evsign.cn/) CLI 签名，并验证签名链与落盘副本：

```text
构建并签署 2 个任务管理器辅助程序
  -> 嵌入辅助程序，编译 argus.exe，NSIS 生成未签名 uninstall.exe
  -> 签署 argus.exe 与 uninstall.exe
  -> NSIS 回填已签卸载器，生成并签署安装包
  -> 校验 5 类 PE 目标与 8 个安装或运行时副本
  -> 安装、启用特权服务与任务管理器替换、恢复、卸载
  -> 上传验证制品，不发布 Release
```

签名范围、阶段与密钥配置见 [Windows 代码签名](docs/development/signing.md)。

## 机器、工具与密钥由谁提供

| 提供方 | 提供什么 | 在本项目中的体现 |
| --- | --- | --- |
| GitHub | Actions 触发与调度、每次作业新建的托管虚拟机、制品上传下载、Release 与 Secrets 存储 | `runs-on` 使用 GitHub 标准运行器标签；没有 self-hosted 运行器 |
| GitHub Actions 官方与社区 action | 检出、安装 Node 与 pnpm、缓存 Rust、上传下载制品 | `actions/checkout`、`actions/setup-node`、`pnpm/action-setup`、`Swatinem/rust-cache`、`actions/upload-artifact`、`actions/download-artifact`，均固定到提交 SHA |
| Rust 与 Cargo | 编译器、构建与打包 Rust 程序 | 工作区各 crate 与 `argus-update-signer` |
| Node.js、pnpm 与 npm 包 | 运行仓库脚本、校验与测试工具 | `scripts/` 中的构建、清单与校验脚本 |
| NSIS | 生成 Windows 安装程序 | [scripts/install-nsis.ps1](scripts/install-nsis.ps1) 从 SourceForge 下载 NSIS 3.13 并校验 SHA-256 |
| Tauri 模板 | NSIS 安装脚本模板 | [installer-template.nsi](packaging/windows/installer-template.nsi) 注明改编自 Tauri 模板 |
| evsign | Windows Authenticode 签名 CLI 与签名服务 | [scripts/evsign.mjs](scripts/evsign.mjs) 下载并调用；凭据来自仓库 Secrets |
| 维护者 | 仓库脚本、工作流、模板、签名策略与密钥保管 | `.github/workflows/`、`scripts/`、`packaging/`、`resources/app.json` |

`resources/app.json` 中的更新公钥随客户端分发；对应的安装包签名私钥和 Authenticode 凭据存放在仓库 Secrets 中，只在单独的签名步骤注入。GitHub 提供运行器和 Secret 机制，不提供项目自己的签名密钥。

## 多平台软件通常如何打包

多平台项目的常见做法是：源码与打包脚本在仓库中，CI 平台提供各操作系统的运行器并行构建，最后汇总产物并发布。具体工具侧重点不同：

| 做法 | 代表工具或项目 | 工作方式 | 取舍 |
| --- | --- | --- | --- |
| 原生运行器矩阵 | [electron-builder 的 GitHub Actions 示例](https://www.electron.build/docs/features/github-actions)、[tauri-action](https://github.com/tauri-apps/tauri-action) | 在 `macos-latest`、`windows-latest`、`ubuntu-latest` 组成的矩阵中，各自运行打包命令并上传或发布产物 | 每类安装包都由目标系统生成，系统依赖与签名工具可用；成本是消耗多个运行器的配额 |
| 自动生成 CI 的发布工具 | [cargo-dist](https://github.com/axodotdev/cargo-dist) | 根据配置生成 GitHub Actions，规划构建矩阵，生成归档、安装包和清单，再发布 | 配置集中、产物统一；自定义签名或特殊安装器仍需扩展 |
| 在一种系统上交叉编译 | [ripgrep 的发布工作流](https://github.com/BurntSushi/ripgrep/blob/master/.github/workflows/release.yml) | 在 Ubuntu 上用 `cross`、QEMU 等构建多个 Linux 架构，同时仍为 macOS 与 Windows 使用原生运行器 | 纯 Rust、少原生依赖时高效；原生依赖、系统签名或安装器往往仍需目标系统 |

electron-builder 文档还说明，macOS 代码签名只能在 macOS 上完成，带原生依赖的应用通常要求目标平台，Windows 目标可借助 Wine 或 Docker 交叉构建。参见 [electron-builder 多平台构建说明](https://www.electron.build/docs/features/multi-platform-build)。

Argus 采用原生运行器矩阵：x64 在 `windows-latest`，ARM64 在 `windows-11-arm`；安装包格式只有 NSIS，构建依赖 Windows 上的 MSVC 与 NSIS，因此不为其他平台交叉编译。

## 设计特点与限制

- GitHub 托管运行器按作业新建并销毁，安装、升级和特权服务测试不会留下状态；开发机不需要成为构建或发布机器。
- 公开仓库的标准托管运行器免费且不限用量；私有镜像若使用相同流程，需按 GitHub 的套餐与分钟费率计费，见 [GitHub Actions 计费说明](https://docs.github.com/en/actions/concepts/billing-and-usage)。
- 未签名的测试包由 `package.yml` 提供，适合验证，不对外发布；正式安装包、更新签名与更新清单只在标签发布流程生成。
- 正式发布的 Authenticode 签名尚未启用，`signing.yml` 只做验证；应用内更新签名与 Authenticode 是两套独立机制。
- 签名步骤与构建步骤分开，私钥只进入签名工具进程；签名工具与校验逻辑的设计见 [更新签名密钥](docs/development/release.md#更新签名密钥)。
- 工作流中的第三方 action 固定到提交 SHA；NSIS 下载固定版本与 SHA-256，降低供应链替换风险。

## 证据与延伸阅读

- [发布与提交](docs/development/release.md)：持续集成、发布步骤、更新签名与发布产物。
- [Windows 代码签名](docs/development/signing.md)：`evsign` 配置、签名范围与验证工作流。
- [构建与缓存](docs/development/build.md)：工具链、构建脚本参数、quick 构建与缓存。
- [package.yml](.github/workflows/package.yml)、[release.yml](.github/workflows/release.yml)、[signing.yml](.github/workflows/signing.yml)：工作流定义。
- [scripts/build.mjs](scripts/build.mjs)、[scripts/bundle.mjs](scripts/bundle.mjs)、[scripts/evsign.mjs](scripts/evsign.mjs)：打包与签名实现。
- [GitHub 托管运行器文档](https://docs.github.com/en/actions/how-tos/manage-runners/github-hosted-runners/use-github-hosted-runners) 与 [计费说明](https://docs.github.com/en/actions/concepts/billing-and-usage)：运行器来源、生命周期与计费。