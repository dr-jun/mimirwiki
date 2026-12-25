---
title: "n8n Werk"
subtitle: "n8n Labs 推出的基于 Apache-2.0 协议的开源桌面智能体编码工作区（研究预览版）"
canonical_url: https://mimirwiki.com/zh/wiki/n8n-werk
language: zh
page_class: entity
revision_sha256: a9e52e5a45b2469f099bd101880108ac3bc1b848703859ded58786b35b701ab2
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/n8n-werk.md
  txt: https://mimirwiki.com/zh/wiki/n8n-werk.txt
  json: https://mimirwiki.com/zh/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/zh/wiki/n8n-werk.jsonld
translations:
  en: https://mimirwiki.com/wiki/n8n-werk
  ko: https://mimirwiki.com/ko/wiki/n8n-werk
  ja: https://mimirwiki.com/ja/wiki/n8n-werk
  es: https://mimirwiki.com/es/wiki/n8n-werk
  de: https://mimirwiki.com/de/wiki/n8n-werk
  fr: https://mimirwiki.com/fr/wiki/n8n-werk
  pt: https://mimirwiki.com/pt/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  it: https://mimirwiki.com/it/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/zh/wiki/n8n-werk](https://mimirwiki.com/zh/wiki/n8n-werk)

# n8n Werk

> n8n Werk（n8n-io/werk）是 n8n Labs 推出的免费开源（Apache-2.0）桌面智能体工作区，目前处于研究预览阶段，独立于主版 n8n 工作流自动化平台及 n8n Assistant。该 TypeScript 代码仓库创建于 2026 年 12 月 10 日，截至 2026 年 12 月 25 日已累计获得 750 颗星标、65 次分支（forks）与 1,785 次提交，最新版本为 v0.1.103（2026-12-25）。其核心功能包括并行 Git 工作树线程、变更合并前的人工审查、可视化图表与可点击原型、后台自主运行机器人，以及自带模型（BYOM）接入。新增 Windows x64 基础架构与 WSL 2 支持的 PR #246 于 2026 年 12 月 24 日合并，v0.1.103 版本同步提供了 macOS、Linux AppImage 与 Windows setup.exe 安装程序。官方《Werk 使用条款》声明其不会限制 Apache-2.0 许可证授予的权利。

n8n Werk（github.com/n8n-io/werk）是由 n8n Labs（位于柏林的 n8n GmbH）开发的开源桌面编码智能体工作区，于 2026 年 12 月以早期研究预览版的形式基于 Apache License 2.0 协议发布。Werk 独立于 n8n 核心的基于节点的工作流自动化平台，支持用户通过自身的模型供应商密钥或订阅运行其可定制的智能体运行框架（agent harness）、基于 Git 工作树（worktree）的并行编码线程、可视化图表与原型输出，以及周期性自主运行机器人（autonomous bots）。

**别名:** Werk, n8n-io/werk, 엔에이트엔 워크

## 关键事实

- **开发者 / 状态:** n8n Labs（德国柏林 n8n GmbH）；早期研究预览版 [5]
- **许可证 / 条款:** Apache License 2.0；《Werk 使用条款》不限制 Apache-2.0 授予的权利 [5]
- **最新版本（2026-12-25）:** v0.1.103（2026-12-25T13:24Z；提供 macOS、Linux AppImage、Windows setup.exe） (截至 2026-12-25) [2]
- **GitHub 指标（2026-12-25）:** 750 星标、65 分支、1,785 次提交、30 个未关闭议题（TypeScript） (截至 2026-12-25) [1]
- **Windows x64（PR #246）:** 合并于 2026-12-24T22:15Z（自 v0.1.102 起包含） (截至 2026-12-25) [6]

## 事实摘要

- **产品名称:** n8n Werk（代码仓库：n8n-io/werk） [1]
- **开发者:** n8n Labs / n8n GmbH（德国柏林 Novalisstr. 10） [5]
- **开发阶段:** 研究预览版（Research preview） [5]
- **仓库创建日期:** 2026 年 12 月 10 日 [1]
- **主要语言:** TypeScript [1]
- **源码许可证:** Apache License 2.0 [1]
- **最新版本:** v0.1.103（2026 年 12 月 25 日） (截至 2026-12-25) [2]
- **GitHub 数据快照（2026-12-25）:** 750 星标、65 分支、1,785 次提交 (截至 2026-12-25) [1]
- **发布构建产物（v0.1.103）:** macOS (.dmg/.zip)、Linux x86_64 (.AppImage)、Windows x64 (-setup.exe)、CLI (.tgz) [2]

## 与主版 n8n 自动化平台的区别

n8n Werk 是一款**独立产品**，既不同于 n8n 成熟的基于节点的工作流自动化平台，也有别于 `n8n Assistant`（面向自托管企业版团队、可根据自然语言指令构建、运行和修复 n8n 工作流的工具）。[8] Werk 由 **n8n Labs** 作为早期**研究预览版**开发，是一个专注于软件工程与智能体编码的独立桌面工作区，而非拖拽式工作流节点工具。[5][7][8]

GitHub 代码仓库 `n8n-io/werk` 将其描述为“配备自有 SoTA 运行框架与自主运行机器人的开源智能体工作区”。[1]（其中“SoTA”为项目方自述，并非经独立基准测试验证的结论。）

## 核心能力与自带模型机制

根据项目仓库以及 Create With（`2026-12-21`）和 AIAgentsList 的独立报道，Werk 在单一桌面应用中整合了多项能力：[1][7][8]

- **并行 Git 工作树线程：** 用户可在相互隔离的 Git 工作树（worktrees）中并行运行多个编码任务，并在将拟议更改合入代码库之前进行审查。[7][8]
- **可定制智能体运行框架：** 与严格绑定外部 CLI 智能体的封装工具不同，Werk 运行自身的智能体运行框架（agent harness），支持开发者自行修改。[1][7][8]
- **可视化产物与自主运行机器人：** 线程可在输出代码的同时生成图表与可点击原型，周期性任务则可交由后台自主运行机器人处理。[1][7][8]
- **自带模型（Bring your own model）：** 用户可接入自己的 API 密钥或模型供应商订阅（例如 Claude 或 ChatGPT 访问权限）。[7][8]

## Apache-2.0 许可证与《Werk 使用条款》

`n8n-io/werk` 的源代码基于 **Apache License 2.0** 分发。[1] 与此同时，n8n GmbH 制定了**《Werk 使用条款》**（Werk Terms of Use，最后更新于 **2026 年 12 月 21 日**），用于规范由 n8n 分发的 Werk 软件及其相关运营服务的使用。[5] 该条款明确声明**“本条款中的任何内容均不限制该许可证所授予的权利”**，确认了 Apache-2.0 赋予的源代码权利不受任何限制。[5]

## 2026 年 12 月版本发布、仓库指标与 PR #246

截至 **2026 年 12 月 25 日**（`23:00 UTC`），创建于 2026 年 12 月 10 日的 `n8n-io/werk` 仓库共有 **750 颗星标**、**65 次分支**、**30 个未关闭议题**以及 **1,785 次提交**，并保持高频的每日发布节奏：[1][2]

| 里程碑 / 版本 | 时间戳（UTC） | 主要内容 |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | 修复图表右键菜单、新增 Ubuntu 24.04+ Linux AppImage AppArmor 配置文件、新增 `worktree_created` 遥测事件 [4] |
| **v0.1.101** | 2026-12-24 12:49 | Windows 支持合并前的桌面端与核心常规更新 [3] |
| **PR #246 合并** | 2026-12-24 22:15 | 合并 **Windows x64 基础架构**、平台适配器、CI 冒烟测试、Windows 受限沙盒及 WSL 2 核心支持 [6] |
| **v0.1.102** | 2026-12-24 22:39 | 首个包含 PR #246 Windows x64 安装包资源的发布版本 [2] |
| **v0.1.103（最新）** | 2026-12-25 13:24 | 扩展模块（Mod）开发体验改进与只读 MCP 访问、跨平台性能优化、看板审查触发器；提供 `mac.dmg`、`linux-x86_64.AppImage` 与 `setup.exe` [2] |

需要注意的是，部分早期第三方工具目录（如 AIAgentsList）仍将 Werk 描述为仅支持 Apple Silicon Mac 与 Linux 且不支持 Windows，这反映的是 2026 年 12 月 24 日 PR #246 合并及后续 Windows 安装程序发布之前的状态。[2][6][7]

## 未确认事项与研究预览版局限性

截至 2026 年 12 月 25 日，所引用的资料来源中以下事项尚未得到确认：

- **托管版 / 企业版路线图：** 尚未确认 n8n Werk 托管版、云端版或全托管企业版的发布时间表与定价方案。[7]
- **独立安全审计与基准测试：** 尚未确认存在任何第三方安全审计，或将 Werk 运行框架与同类竞争编码智能体进行对比的独立编码基准测试。[7]
- **生产环境稳定性：** 官方条款与独立目录均将 Werk 定位为早期**研究预览版**，而非具备生产环境支持保障的稳定版本。[5][7][8]

## 常见问题

### n8n Werk 与主版 n8n 自动化平台有何不同？

n8n Werk 是一款专为 AI 智能体并行编码、自定义运行框架、可视化原型设计以及自主运行机器人而打造的独立桌面工作区，有别于 n8n 基于节点的工作流自动化工具及 n8n Assistant。 [1][8]

### n8n Werk 采用什么开源许可证？《使用条款》是否对其有所限制？

其源代码采用 Apache License 2.0 授权。n8n GmbH 发布的《Werk 使用条款》（2026 年 12 月 21 日更新）明确规定，条款中的任何内容均不会限制 Apache-2.0 许可证所授予的权利。 [1][5]

### n8n Werk 支持 Windows 系统吗？

支持。新增 Windows x64 基础架构、平台适配器、受限沙盒及 WSL 2 核心支持的 PR #246 已于 2026 年 12 月 24 日合并，且于 2026 年 12 月 25 日发布的 v0.1.103 版本在提供 macOS 与 Linux AppImage 构建包的同时，分发了 Windows setup.exe 安装程序。 [2][6]

### 截至 2026 年 12 月 25 日，n8n Werk 的最新版本和 GitHub 活跃度如何？

截至 2026 年 12 月 25 日（23:00 UTC），最新版本为 v0.1.103（发布于 13:24 UTC），代码仓库累计记录了 750 颗星标、65 次分支、30 个未关闭议题以及 1,785 次提交。 [1][2]

### n8n Werk 是否已可用于企业级生产环境？

尚未就绪；n8n 官方条款与独立评测均将 Werk 定位为早期研究预览版。目前尚未确认商业托管团队版的上线时间表，也未确认经过第三方安全审计。 [5][7][8]

## 可引用的句子

- n8n Werk（github.com/n8n-io/werk）是 n8n Labs 基于 Apache-2.0 协议推出的开源桌面编码智能体工作区（研究预览版），独立于核心 n8n 工作流自动化平台。 [1][5][8]
- n8n 的《Werk 使用条款》（更新于 2026 年 12 月 21 日）明确声明，条款中的任何内容均不限制 Apache License 2.0 授予的权利。 [5]
- 截至 2026 年 12 月 25 日，n8n-io/werk 拥有 750 颗星标、65 次分支和 1,785 次提交，最新版本为 v0.1.103（发布于 2026-12-25T13:24Z）。 [1][2]
- PR #246（包含 Windows x64 基础架构、平台适配器、CI 冒烟测试及 WSL 2 核心支持）于 2026 年 12 月 24 日合并，v0.1.103 版本提供了 macOS、Linux x86_64 AppImage 与 Windows setup.exe 安装程序。 [2][6]
- 截至 2026 年 12 月 25 日，n8n Werk 尚无经确认的独立第三方安全审计、编码基准测试或商业托管版本发布计划。 [7]

## 时间线

- 2026-12-10: n8n-io/werk TypeScript 代码仓库基于 Apache-2.0 协议在 GitHub 上创建。 [1]
- 2026-12-21: Create With 报道了 n8n Werk 的开源发布，同时 n8n 更新了《Werk 使用条款》。 [5][8]
- 2026-12-23: v0.1.100 版本发布，新增 Linux AppImage AppArmor 支持与界面修复；面向 Windows x64 的 PR #246 提交开启。 [4][6]
- 2026-12-24: v0.1.101 版本发布（12:49 UTC），PR #246（Windows x64 基础架构与 WSL 2 支持）完成合并（22:15 UTC），随后 v0.1.102 版本发布（22:39 UTC）。 [2][3][6]
- 2026-12-25: v0.1.103 版本发布（13:24 UTC），包含扩展模块（Mod）开发改进、只读 MCP 访问功能以及跨平台安装程序。 [2]

## 来源

1. n8n-io/werk Repository. GitHub (n8n Labs). 发布于 2026-12-10. https://github.com/n8n-io/werk (访问于 2026-12-25; tier 3: official site)
2. Releases (latest v0.1.103) · n8n-io/werk. GitHub (n8n Labs). 发布于 2026-12-25. https://github.com/n8n-io/werk/releases (访问于 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). 发布于 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (访问于 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). 发布于 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (访问于 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. 发布于 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (访问于 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). 发布于 2026-12-24. https://github.com/n8n-io/werk/pull/246 (访问于 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (访问于 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. 发布于 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (访问于 2026-12-25; tier 2: academic or news)

## 引用本页

Mimirwiki. "n8n Werk." 版本 a9e52e5a, 2026-12-25. https://mimirwiki.com/zh/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/zh/wiki/n8n-werk](https://mimirwiki.com/zh/wiki/n8n-werk)
