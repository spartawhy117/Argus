# Argus 测试流程调研

本页说明 Argus 的测试体系：测试覆盖哪些功能、在什么阶段怎样执行，以及运行测试的机器与工具由谁提供。读者是维护者、贡献者和希望了解项目质量保障方式的技术读者。

调研基线为 `main` 提交 `aa631b7c`（2026-12-19），下文只描述仓库当前实现。

## 速读结论

| 问题 | 结论 |
| --- | --- |
| 测试在哪里运行 | 本地检查在开发机；拉取请求、夜间和发布检查在 GitHub 提供的托管运行器；会改动系统的实机测试只在一次性环境运行 |
| 谁提供运行环境 | GitHub Actions 提供触发、调度、虚拟机、日志和制品存储；仓库提供全部测试代码、脚本和步骤文件 |
| 什么时候运行 | 拉取请求运行 `check.yml`；每天北京时间 02:23 运行 `nightly.yml`；推送 `v*` 标签后 `release.yml` 先调用 `check.yml` |
| 开发阶段怎样测试 | `pnpm verify` 按改动选择检查；需要完整检查时使用 `start.bat check`；界面改动运行受影响的界面步骤文件 |
| 关键边界 | 推送到普通分支不触发 CI；安装程序不能在开发机上运行；没有自建运行器 |

## 测试功能清单

测试按代价和执行环境分层。仓库没有用一个命令包办所有测试，而是把检查拆到本地、拉取请求、夜间和发布四个入口。

| 层次 | 管什么 | 入口 | 执行位置 |
| --- | --- | --- | --- |
| 静态检查 | Biome、文案、文档、`rustfmt`、x64 与 ARM64 的 Clippy、macOS 目标的便携 crate Clippy | `start.bat check`、`check.yml` | 本地或托管运行器 |
| 脚本测试 | 构建、发布、文档、界面、官网与 triage 等 61 个 Node 测试文件 | `pnpm test` | 本地或托管运行器 |
| Rust 测试 | 工作区各 crate 的单元测试与集成测试，使用英文环境模拟 CI | `cargo test --workspace`、`pnpm verify` | 本地或托管运行器 |
| 依赖安全 | npm 与 Cargo 漏洞审计、第三方许可声明核对 | `check.yml`、`pnpm check:security` | 本地或托管运行器 |
| 安装包冒烟 | 未签名安装包与免安装程序；静默安装、核对卸载项和更新类型、静默卸载 | `package.yml` | 托管运行器 |
| 升级冒烟 | 安装最新正式版，再用当晚构建覆盖安装，核对设置、日志和历史 | `nightly.yml` | 托管运行器 |
| 特权与替换 | 特权服务安装、更新、修复、卸载；任务管理器替换与恢复 | `nightly.yml` | 托管运行器 |
| 实机测试 | 15 组标有 `#[ignore]`、需要真实机器或管理员的测试 | `scripts/live-tests.mjs` | 托管运行器或一次性虚拟机 |
| 界面检查 | 界面冒烟、滚动像素对照、113 个步骤文件的截图与文字审计 | `ui-smoke.mjs`、`ui-steps.mjs` | 本地或托管运行器 |
| 发布接受 | 新构建与更新通道当前提供的版本核对安装包、清单和更新内容签名 | `scripts/update-acceptance.mjs` | 托管运行器 |

`check.yml` 始终以 macOS 目标检查三个便携 crate；`pnpm verify` 在 `argus-core`、`argus-view-logic` 或 `argus-app` 有改动时运行同一项检查。

数量是调研基线的快照，新增文件后以仓库实际内容为准。

## 流程

### 本地开发检查

`pnpm verify` 从工作区改动或指定文件出发，按路径选择检查：[scripts/lib/verify.mjs](scripts/lib/verify.mjs) 把文案、脚本、Rust、界面与文档映射到命令，[scripts/verify.mjs](scripts/verify.mjs) 负责执行并汇总结果。

```text
修改文件
  -> pnpm verify [文件…]
       -> 文案：Biome + 译文检查
       -> 脚本：语法检查 + 脚本测试
       -> Rust：rustfmt + Clippy + 英文环境测试
       -> 界面：受影响的步骤文件
       -> 文档：文档检查
  -> 需要完整检查时：start.bat check
  -> 界面改动：开发构建 + ui-shots / ui-smoke / ui-steps
```

`start.bat check` 调用 [package.json](package.json) 的 `check` 脚本，包含 Biome、文档检查、译文检查、脚本测试、`cargo fmt --check`、工作区 Clippy 与 `cargo test --workspace`。它不在开发机上强制执行安装与卸载测试。

会改动机器的 `upgrade-smoke.mjs`、`privileged-smoke.mjs` 与 `live-tests.mjs` 只在 GitHub Actions 中，或设置了 `ARGUS_DISPOSABLE_MACHINE=1` 的一次性虚拟机中运行，说明见 [环境变量](docs/development/environment.md#构建与发布)。

### 拉取请求检查

[check.yml](.github/workflows/check.yml) 由 `pull_request`、`workflow_dispatch` 和 `workflow_call` 触发，普通分支推送不触发。它有两个任务：

- `commits` 在 `ubuntu-latest` 上检查提交信息与拉取请求标题是否符合 Conventional Commits。
- `check` 在 `windows-latest` 上安装 Node、pnpm 与 Rust stable MSVC，运行 npm 与 Cargo 安全审计、Biome、文档与译文检查、脚本测试、`rustfmt`、x64 Clippy、Rust 测试、第三方许可声明、ARM64 Clippy，以及以 macOS 目标检查三个便携 crate。

`check.yml` 把 `pnpm check` 的步骤拆开，失败时能指出具体工具；两边的对应关系写在 workflow 注释中，修改任一边时需要同步另一边。

本地改动在推送前已按 [开发指南](docs/development/README.md#按改动运行检查)完成对应检查；CI 使用英文 Windows 与不同工具链，补足本地环境的差异。

### 夜间测试

[nightly.yml](.github/workflows/nightly.yml) 每天北京时间 02:23 运行，也可手动触发。`changes` 任务比较 `main` 当前提交与上一次成功夜间运行的提交：相同则只运行安全审计、外部链接检查和 issue 整理；手动运行默认强制运行全部任务。

| 任务 | 运行器 | 内容 |
| --- | --- | --- |
| `check` | 调用 `check.yml` | 与拉取请求相同的检查 |
| `audit` | `ubuntu-latest` | `main` 无变化时单独运行 npm 与 Cargo 安全审计 |
| `links` | `ubuntu-latest` | 用 lychee 检查文档外部链接 |
| `triage` | `ubuntu-latest` | issue 超时、锁定与每周维护摘要 |
| `package` | 调用 `package.yml` | 构建 x64 与 ARM64 未签名安装包和免安装程序 |
| `upgrade` | `windows-latest` | 安装最新正式版，再用当晚安装包覆盖安装并卸载 |
| `privileged` | `windows-latest`、`windows-2022` | 特权服务与任务管理器替换的安装、更新、修复、恢复和卸载 |
| `live` | `windows-latest`、`windows-2022`、`windows-11-arm` | 按组运行 15 组实机测试 |
| `arm64` | `windows-11-arm` | 原生运行 `cargo test --workspace` |
| `ui` | `windows-latest`、`windows-2022` | 界面冒烟、滚动复制对照和步骤文件 |

`check`、`package`、`live`、`arm64` 与 `ui` 只在 `main` 有变化时运行；`upgrade` 与 `privileged` 依赖 `package`。所有报告、日志和截图作为制品保留 7 天。

托管运行器没有显卡，界面测试使用软件渲染；Windows.Graphics.Capture 在运行器上拒绝测试窗口，静态截图改用 `PrintWindow`，录制步骤跳过；滚动后的像素对照允许每个通道相差不超过 2。详细调整见 [发布文档](docs/development/release.md#界面检查)。

### 发布检查

推送 `v*` 标签后，[release.yml](.github/workflows/release.yml) 先运行 `verify`，再调用 `check.yml`。后续构建步骤在 x64 与 ARM64 原生运行器上分别执行，静默安装、卸载和更新类型检查在推送标签后运行，结果通过才发布 GitHub Release。流程与门禁见 [发布文档](docs/development/release.md#发布工作流中的检查)。

发布前的更新器接受检查会运行新构建和历史更新通道提供的程序，确认它们接受本次清单、安装包和更新内容；具体顺序见 [发布前的接受检查](docs/development/release.md#发布前的接受检查)。

### 界面测试

界面测试由仓库的窗口探针与测试实例完成，不依赖人工点击桌面：

- [ui-smoke.mjs](scripts/ui-smoke.mjs) 检查固定样本下的各页面、主题、语言、窄窗口和滚动像素对照。
- [ui-shots.mjs](scripts/ui-shots.mjs) 按步骤文件驱动隔离、不激活的测试窗口，截图、录制、执行文字审计并写出结果。
- [ui-steps.mjs](scripts/ui-steps.mjs) 依次运行 `tools/window-probe/steps` 下的 113 个步骤文件，汇总失败、豁免和过期项。

测试实例以 `--test` 启动，使用独立标识；窗口探针只抓取目标窗口，测试实例不接收系统指针。模拟快照、测试控制与断言格式见 [界面验证](docs/development/gpui/verification.md)。

## 机器与工具由谁提供

| 提供方 | 提供什么 | 在本项目中的体现 |
| --- | --- | --- |
| GitHub | Actions 事件触发、调度、托管虚拟机、日志、制品和缓存服务 | 工作流里的 `runs-on` 使用 `ubuntu-latest`、`windows-latest`、`windows-2022`、`windows-11-arm`；仓库未配置 self-hosted 运行器 |
| 仓库维护者 | 测试脚本、步骤文件、模拟快照、断言、豁免清单与工作流定义 | `scripts/`、`tools/window-probe/`、`.github/workflows/`、`docs/development/` |
| 开发机 | 本地编译、单元测试、界面测试与实验 | `start.bat check`、`pnpm verify`、`ui-shots.mjs` 等 |
| 一次性虚拟机 | 会改动系统或需要管理员权限的测试 | `ARGUS_DISPOSABLE_MACHINE=1` 的实验虚拟机 |
| 上游工具 | 编译器、运行时、检查器与打包工具 | Rust/Cargo、Node.js、pnpm、Biome、AutoCorrect、markdownlint、cargo-audit 等 |

GitHub 为每个作业分配一台新的托管虚拟机，作业结束后自动销毁；[GitHub 文档](https://docs.github.com/en/actions/how-tos/manage-runners/github-hosted-runners/use-github-hosted-runners)说明每个作业在独立虚拟机上执行。公开仓库的标准托管运行器免费且不限用量，私有仓库按套餐的包含额度与分钟费率计费，见 [GitHub Actions 计费说明](https://docs.github.com/en/actions/concepts/billing-and-usage)。

测试工具本身不由 GitHub 提供：Rust、Node 等由上游项目发布，仓库脚本在运行器中安装或复用缓存。nightly 的 `upgrade-smoke.mjs`、`privileged-smoke.mjs` 与 `live-tests.mjs` 会改动运行器，因此只放在一次性环境中运行。

## 设计特点与限制

- 测试按修改范围和风险分层：日常用 `pnpm verify` 控制反馈时间，完整检查在需要时运行，发布与夜间承担安装、升级、特权和实机验证。
- 普通推送没有 CI 检查，合并到 `main` 后才由每晚的 nightly 补跑；需要立即确认的改动应在本地运行对应检查。
- 界面测试使用软件渲染和运行器字体，结果只与同一运行器上的结果比较，不与开发机截图比较。
- 实机测试在托管运行器上以管理员身份运行，部分需要标准权限或分离令牌的组会被跳过并记录原因。
- ARM64 任务在原生 ARM64 运行器上运行测试；macOS 目标只跑便携 crate 的 Clippy，不构建 macOS 应用。

## 证据与延伸阅读

- [持续集成与 nightly 说明](docs/development/release.md#持续集成)：各工作流的职责和夜间任务。
- [开发指南](docs/development/README.md#按改动运行检查)：本地按改动运行检查与完整检查。
- [check.yml](.github/workflows/check.yml)、[nightly.yml](.github/workflows/nightly.yml)、[package.yml](.github/workflows/package.yml)、[release.yml](.github/workflows/release.yml)：测试入口与运行器。
- [界面验证](docs/development/gpui/verification.md)：界面测试脚本、步骤文件、输出与对照。
- [实机测试分组](scripts/lib/live-tests.mjs)：15 组测试及其环境要求。
- [GitHub Actions 运行器参考](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) 与 [GitHub Actions 计费说明](https://docs.github.com/en/actions/concepts/billing-and-usage)：机器来源与计费规则。