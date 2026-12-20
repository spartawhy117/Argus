# Argus 分支管理与发布编排调研

本页说明 Argus 当前的分支管理方式、它与打包发布的衔接，以及这些做法中哪些来自社区通行约定、哪些是维护者自己的选择。读者是维护者、贡献者和需要判断项目流程惯例来源的技术读者。

调研基线为原仓库 `Ray-lea/Argus` 的 `main` 提交 `aa631b7c`（2026-12-19），仓库的 GitHub 规则与最近发布记录读取于 2026-12-20。

## 速读结论

| 问题 | 结论 |
| --- | --- |
| 采用什么分支模型 | 接近 GitHub Flow：只有一个长期分支 `main`，功能与修复在短命分支或 fork 中完成，经拉取请求回到 `main` |
| 有没有 develop、release 长期分支 | 当前远端没有；发布直接从 `main` 上的提交打 `v*` 标签触发 |
| 日常 PR 如何进入 `main` | 贡献者从 fork 或临时分支提交 PR，由维护者合入；最近查看的多提交 PR 在 `main` 上留下带 PR 编号的单提交，即使用 squash 合并 |
| 有哪些强制保护 | 仓库规则集禁止删除或强制推送 `main`，也限制删除、创建或更新 `v*` 版本标签；没有必需评审、必需状态检查或线性历史规则 |
| 打包与分支怎样衔接 | 推送到普通分支不构建；PR 只跑 `check.yml`，合入 `main` 后夜间构建未签名包，推送 `v*` 标签才进入正式发布流水线 |
| 是社区约定还是自己设计 | 分支模型、Conventional Commits、SemVer 与 GitHub Flow 是行业约定；标签即发布、只有 `main`、版本标签触发完整发布和 nightly 补跑等具体编排是维护者的设计 |

## 分支模型

### 远端分支现状

原仓库 `Ray-lea/Argus` 的远端当前只有 `main` 一个分支。拉取请求来自贡献者的 fork 分支，或维护者本地的临时分支；合入后这些临时分支不再保留在原仓库远端。维护者本地可以使用独立工作树保持主工作区不被其他改动打断。

| 对象 | 实际用途 |
| --- | --- |
| `main` | 唯一的长期开发与发布基线；每个已合入的改动都在这里，标签也指向这里的提交 |
| fork 或临时分支 | 功能、修复、翻译和文档改动；例如 `feat/`、`fix/`、`docs/` 前缀，也有 `agent/`、`claude/`、`codex/` 等工具生成的名称 |
| 标签 `vX.Y.Z` | 指向 `main` 上某次提交的附注标签，创建前通常有一个 `chore(release): vX.Y.Z` 发布提交 |
| 本地工作树 | `node scripts/worktree.mjs add` 在 `target/worktrees/` 下创建，用于隔离构建和改动，不是远端分支模型的一部分 |

贡献指南没有强制分支命名前缀或规定必须从 `main` 切出；PR 只要求一个 PR 处理一件事、标题和提交信息遵循 Conventional Commits。远端没有 `develop`、`release/*`、`hotfix/*` 等长期分支，因此不属于 GitFlow，也没有单独的预发布分支。

### 日常工作流

```text
贡献者 fork 或用临时分支
  -> 在分支上提交（Conventional Commits）
  -> 推送分支并向 main 开拉取请求
       -> 自动运行 check.yml
       -> 填写模板、截图与验证记录
  -> 维护者审查并合并到 main
  -> 删除临时分支
  -> main 等待 nightly 或下一次发版
```

最近的合并记录里，名为 `fix/…`、`feat/…`、`docs/…` 的 fork 分支通常由一个维护者合并，而且主分支上留下的是带 `(#编号)` 的单个提交，说明采用了 squash 合并。也有维护者自己用本地分支或工具分支直接合并的合并提交，这说明分支和合并方式不是强制统一的。

### 评审与保护

根据 GitHub 仓库规则集与分支 API 的读取结果：

- `main` 规则集处于 active 状态，规则是禁止删除（deletion）和禁止非快进更新（non_fast_forward），即不能删除 `main`，也不能强制推送改写历史。
- `main` 上没有配置必需评审、必需状态检查、线性历史、必需签名或合并队列等规则。
- `release tags` 规则集针对 `refs/tags/v*`，规则是创建（creation）、更新（update）和删除（deletion），实际效果是普通贡献者不能随意创建、移动或删除版本标签。
- 读取所用的凭据只有只读权限，GitHub API 未返回规则集的 bypass actors，因此不能据此列出具体绕过名单。不过 `v0.9.0` 的发布运行记录显示：标签 `v0.9.0` 先在 `68659c5a` 上触发过一次失败运行，随后指向 `0a5d6c93` 并成功发布，说明维护者仍能按发布文档的流程移动尚未发布的标签。
- 因此评审主要靠维护者的协作约定和 PR 流程，而不是由 GitHub 强制阻断合入。

`AGENTS.md` 对代理另有明确约定：推送、打标签和发布须等用户明确要求；推送 `v*` 标签即视为正式发布。这是维护者对自动化代理和协作流程的额外约束，不是 GitHub 的通用规则。这里的 `v*` 标签指形如 `v0.9.1` 的版本标签；本地 fork（`origin`）还有用于拉取请求截图的 `assets/pr721-screenshots` 分支，它不在原仓库的发布分支模型中。

## 分支、标签与打包发布的衔接

项目的发布不靠长期分支，而靠 `main` 上的提交加版本标签：

| 阶段 | 触发 | 做了什么 | 是否产出正式发布 |
| --- | --- | --- | --- |
| 分支推送 | `push` 到普通分支 | 没有 CI 检查；检查在本地或 PR 上完成 | 否 |
| 拉取请求 | `pull_request` | `check.yml` 检查提交信息、测试、Clippy、安全审计与许可声明 | 否 |
| 合并到 `main` | merge 或 squash merge | 不触发 CI 检查，等待每晚 nightly 补跑 | 否 |
| 夜间 | 每天北京时间 02:23 | `nightly.yml` 调用检查和打包，做升级、特权、实机与界面冒烟 | 上传 7 天制品，不是 Release |
| 发版准备 | 维护者本地 | 审查改动、更新文档和更新日志、在虚拟机验证候选安装包，执行 `pnpm release` 生成版本提交与本地标签 | 否，本地准备 |
| 推送版本标签 | `push` `v*` 标签 | `release.yml` 先跑 `check.yml`，再构建双架构、做应用内更新签名、静默安装卸载、清单与接受检查，最后发布 Release | 是 |

这里有两个值得注意的设计：

1. **合入 `main` 不等于立即发布**。`main` 的最新生效版本由夜间运行和下一次标签发布前的人工检查覆盖；正式版本必须由标签触发。
2. **标签是发布开关，不是分支开关**。`release.yml` 只监听 `v*` 标签的 push；它还会核对标签在 `main` 上，并核对版本文件、更新日志和更新公钥，然后才进入构建。失败发生在“Publish release”之前时，可以修复后移动尚未发布过的标签重新触发；已发布标签不再移动。

`package.yml` 是手动或 nightly 调用的测试打包入口，它从当前检出构建未签名安装包，不依赖发布分支，也不会因为普通分支推送而触发。

## 这些做法是社区约定还是自己设计的

### 属于社区通行约定的部分

| 做法 | 来源与性质 | Argus 的采用方式 |
| --- | --- | --- |
| `main` 作为默认分支，临时分支加 PR 后 squash 或合并 | [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) 是 GitHub 推广的轻量分支工作流；功能分支、PR 审查、合并后删除分支是常见实践 | 单长期分支、fork PR、PR 模板与审查协作 |
| Conventional Commits 提交格式 | [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) 是公开规范；`fix`、`feat`、`!` 与 `BREAKING CHANGE` 的语义是规范定义的 | PR 标题和提交信息都使用该格式，并接入自动 lint |
| SemVer 版本号与版本标签 | [Semantic Versioning 2.0.0](https://semver.org/) 定义 `X.Y.Z`、预发布和构建元数据 | 版本号由 `pnpm release` 维护，标签使用 `vX.Y.Z` |
| 标签保护与分支保护 | [GitHub 规则集](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)是平台提供的标准能力 | 用规则集限制 `main` 的删除与强制推送、限制 `v*` 标签的创建、更新和删除 |
| PR 中附验证、截图和性能对照 | 常见开源协作约定，具体选项是各项目自定义 | 模板要求 UI 改动附实际截图，性能改动附对照数据 |
| 发布前在隔离环境验证安装程序 | 桌面软件和需要提权的项目的常见做法；GitHub 也为公开仓库提供免费托管运行器 | nightly 和 release 在一次性 Windows 运行器上做安装、升级和特权测试 |

社区约定不等于 GitHub 强制规则。例如，GitHub Flow 本身并不要求 nightly，Conventional Commits 也不规定版本号的 bump 策略或 changelog 生成方式。

### 属于维护者自己设计的部分

- **只有 `main`、没有 develop 或 release 分支**：这是维护者在 GitHub Flow 与 GitFlow 等模型之间的选择，仓库中没有在 `main` 外长期维护的发布分支。
- **标签即发布**：推送 `v*` 标签直接启动正式构建和发布，并且标签必须先落在 `main` 上；失败时区分“未发布的标签可移动重推”和“已发布版本不再移动”。这个具体规则来自仓库文档和维护流程，而不是 Git 或平台的默认行为。
- **合并不触发 CI、夜间统一补跑**：通常很多项目会在 push 到 `main` 时跑 CI；Argus 故意不在普通分支推送时检查，而由 nightly 在一次性托管环境补跑会改动机器的测试。因此在合并之后到夜间之间，`main` 可能暂时没有被完整验证。
- **发布前不重复完整本地检查**：完整检查交给发布工作流；维护者本地重点做发布前审查、文档、更新日志同步和虚拟机验证。这是为了不在本地和 CI 重复跑同一套检查而做的流程取舍。
- **受保护标签与维护者本地发布并存**：标签规则限制普通贡献者，但维护者仍需先创建本地附注标签、在本地核对后再推送。保护范围、发布提交与标签的创建顺序由项目自己维护。
- **具体工作流拆分**：`check.yml`、`package.yml`、`nightly.yml`、`release.yml`、`signing.yml` 的职责、触发条件和成功门禁由仓库根据自己的测试成本与风险设计。

因此，分支管理和发布方式的结论可以概括为：**基础模型沿用社区常见的 GitHub Flow、Conventional Commits 和 SemVer；围绕 Argus 的 Windows 提权、安装验证、更新签名和一次性运行器特点，具体自动化编排由维护者自行设计。**

## 设计特点与限制

- PR 阶段的 GitHub 校验是 `check.yml`，没有在 `main` 的普通 push 上再跑一次；合入后要等到 nightly，或在发布标签 workflow 中确认。
- `main` 规则集只禁止删除与非快进更新，没有强制 PR 评审或必需状态检查；协作质量主要依靠贡献指南、PR 模板和维护者审查。
- `v*` 标签有创建、更新和删除限制；项目文档规定已发布标签不得移动或删除，未发布且发布前置步骤失败的标签才可按流程覆盖重推。
- 发布工作流会检查标签是否位于 `main` 的历史中，避免在未合入主线的提交上发布；构建本身从标签指向的提交开始。
- 克隆或 fork 可以使用自己的分支，例如本地 fork 中用于 PR 截图附件的 `assets/pr721-screenshots` 和实验分支；这些不是原仓库长期维护的发布分支。

## 证据与延伸阅读

- [参与贡献](.github/CONTRIBUTING.md) 与 [PR 模板](.github/pull_request_template.md)：分支、PR 说明和提交规范。
- [提交与发布](docs/development/release.md)：版本号、发布步骤、失败重试和更新通道。
- [check.yml](.github/workflows/check.yml)、[nightly.yml](.github/workflows/nightly.yml)、[package.yml](.github/workflows/package.yml)、[release.yml](.github/workflows/release.yml)：分支与标签触发的自动化。
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)、[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) 与 [Semantic Versioning 2.0.0](https://semver.org/)：分支、提交与版本的公开约定。
- [GitHub 规则集说明](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) 与 [PR 合并方式](https://docs.github.com/en/pull-requests/reference/pull-request-merges)：分支保护、标签保护与合并策略。
- 参照对比：[GitFlow](https://nvie.com/posts/a-successful-git-branching-model/) 与 [Trunk Based Development](https://trunkbaseddevelopment.com/) 是其他常见模型。