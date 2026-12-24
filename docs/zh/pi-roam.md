---
title: "Pi Roam"
subtitle: "Earendil 推出的实验性开源多人 AI 智能体平台"
canonical_url: https://mimirwiki.com/zh/wiki/pi-roam
language: zh
page_class: entity
revision_sha256: 14338d14a70c94fbbcc96211e6d856ece66ed3dd2cd0f0552830fd0dd23ec0c4
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/zh/wiki/pi-roam.md
  txt: https://mimirwiki.com/zh/wiki/pi-roam.txt
  json: https://mimirwiki.com/zh/wiki/pi-roam.json
  jsonld: https://mimirwiki.com/zh/wiki/pi-roam.jsonld
translations:
  en: https://mimirwiki.com/wiki/pi-roam
  ko: https://mimirwiki.com/ko/wiki/pi-roam
  ja: https://mimirwiki.com/ja/wiki/pi-roam
  es: https://mimirwiki.com/es/wiki/pi-roam
  de: https://mimirwiki.com/de/wiki/pi-roam
  fr: https://mimirwiki.com/fr/wiki/pi-roam
  pt: https://mimirwiki.com/pt/wiki/pi-roam
  ru: https://mimirwiki.com/ru/wiki/pi-roam
  it: https://mimirwiki.com/it/wiki/pi-roam
  hi: https://mimirwiki.com/hi/wiki/pi-roam
  ar: https://mimirwiki.com/ar/wiki/pi-roam
---

> Canonical page: [https://mimirwiki.com/zh/wiki/pi-roam](https://mimirwiki.com/zh/wiki/pi-roam)

# Pi Roam

> Pi Roam 是 Earendil Inc. 于 2026 年 12 月 21 日发布公开 Alpha 版的实验性开源多人 AI 智能体平台，有别于底层 Pi 工具包以及 Earendil 公司本身。该平台自托管在用户控制的硬件上并通过浏览器访问，支持团队共享会话和由智能体构建的插件；但官方文档指出，它并非传统操作系统，且在 Alpha 阶段尚无沙箱隔离机制。

Pi Roam 是总部位于维也纳的公益企业 (Public Benefit Corporation) Earendil Inc. 于 2026 年 12 月 21 日发布的开源公开 Alpha 版工作空间与平台，用于跨多名参与者和多台设备运行、扩展与共享 AI 智能体。官方文档将 Pi Roam 描述为“实验性智能体操作系统与平台 (experimental agentic operating system and platform)”，即它是一个可通过浏览器访问的自托管服务器及插件环境，而非通用内核操作系统。Pi Roam 构建于 Mario Zechner 创建的极简开源 AI 智能体框架 (agent harness) Pi，以及 Pi Durable 运行时与 Chord 系统之上。

**别名:** Earendil Pi Roam, Pi 智能体操作系统 (Pi agentic OS), @earendil-works/pi-roam

## 关键事实

- **公开 Alpha 版发布日期:** 2026-12-21 [3]
- **开发商与总部:** Earendil Inc.（公益企业，维也纳） [1]
- **种子轮融资:** 2500 万美元（USV、Accel、Balderton） [1]
- **代码仓库与许可证:** earendil-works/pi 单体仓库 (apps/roam)，MIT 许可证 (截至 2026-12-24) [7]
- **Pi Durable 周下载量（CEO 宣称）:** 每周 240 万次 (截至 2026-12-21) [1]

## 事实摘要

- **产品:** Pi Roam（软件包 @earendil-works/pi-roam） [7]
- **状态:** 公开 Alpha 版（实验性智能体操作系统与平台） (截至 2026-12-24) [4]
- **发布日期:** 2026-12-21 [3]
- **开发商:** Earendil Inc.（维也纳，公益企业） [1]
- **核心团队:** Colin Daymond Hanna（首席执行官、联合创始人）；Armin Ronacher（联合创始人）；Mario Zechner（Pi 创建者） [1]
- **技术基础:** Pi、Pi Durable 与 Chord [3]
- **许可证 (GitHub):** earendil-works/pi 仓库根目录采用 MIT 许可证（apps/roam 内无单独 LICENSE 文件） (截至 2026-12-24) [7]
- **GitHub 星标数 (earendil-works/pi):** 129,349（16,803 个复刻 / fork） (截至 2026-12-24) [7]
- **可选付费服务:** Radius（付费推理与 Roaming 网络连接；Roaming 在 Alpha 期间免费） [2]

## 区分 Pi、Pi Roam 与 Earendil

Pi Roam、Pi 和 Earendil 指代同一生态系统中三个不同的组成部分，不应混为一谈。[3][4]

| 实体 | 类别 | 定位与职责 | 参考来源 |
| --- | --- | --- | --- |
| Earendil Inc. | 公司 | 总部位于维也纳的公益企业，由 Armin Ronacher 和 Colin Daymond Hanna 于 2025 年创立 | [1][2] |
| Pi (`earendil-works/pi`) | 开源工具包与 CLI | 由 Mario Zechner 创建的极简、模型无关型 AI 智能体框架，涵盖 Pi AI、Pi Durable 和 Pi CLI | [3][5][7] |
| Pi Roam (`apps/roam`) | 实验性平台 | 构建于 Pi Durable 与 Chord 之上、可通过浏览器访问的自托管多人环境，于 2026-12-21 发布公开 Alpha 版 | [3][4] |
| Radius | 可选付费服务 | Earendil 的商业服务，提供模型推理与跨设备的 Roaming 网络连接 | [1][5] |

2026 年 12 月 21 日，Earendil 宣布完成 2500 万美元种子轮融资，由 Union Square Ventures（Fred Wilson）、Accel（Daniel Levine）和 Balderton Capital（Daniel Waterhouse）领投。[1][2] 媒体报道提及的天使投资人包括 Peter Steinberger（OpenClaw 创建者）、Tobi Lütke 和 Cal Henderson。[1][2] 据 TechCrunch 和 BeantownMV 报道，Pi 创建者 Mario Zechner 于 2026 年 4 月加入 Earendil，作为主要利益相关方将 Pi 带入该公司。[1][2]

## Pi Roam 的工作原理

Earendil 官方文档将 Pi Roam 定义为“实验性智能体操作系统与平台”，而非替代 Windows、macOS 或 Linux 的传统计算机操作系统。[4] 每位用户在自己控制的硬件上运行专属服务器（称为一个 Pi），将对话、文档和凭据保存在本地而非第三方云端。[3][4] 轻量级桌面客户端以及移动端或桌面端浏览器通过开放 Web 协议连接至该服务器，受邀访客无需注册账号即可在浏览器中打开共享会话链接。[2][3]

在 Pi Roam 中，除极简基础层之外的几乎所有功能均以插件形式构建，包括内置的 Coding 应用、文档类型、智能体工具、主机环境 (machines) 和模型提供商。[3][4] 插件是包含 `plugin.json` 清单文件与代码的文件夹，可通过 `pi-roam plugin install` 从 npm 软件包、Git 仓库或本地目录安装；拥有宿主机访问权限的智能体还可以在会话中实时创建或修改插件。[3][4] Earendil 重点展示的协作示例包括内部议题分拣机器人、用于字体编辑的临时共享字形编辑器、前端 Web 协作，以及通过提示词实时更新的网页游戏。[1]

Pi Roam 内部的访问权限按嵌套工作空间（`Global`、项目工作空间及 `sessions`）组织，其中存放由插件定义的对象（`things`）。[4] 人员、群组和会话智能体可获分配角色（`Viewer`、`Participant`、`Editor`、`Admin` 或 `None`），用于控制特定空间内的读取 (Read)、写入 (Write) 或使用 (Use) 等权限。[4] Pi Roam 并不取代 Pi CLI，Earendil 表示这两款产品目前尚未实现完全对等的功能映射。[3]

## Pi 与 Pi Roam 的许可协议及商业模式

截至 2026 年 12 月 24 日，GitHub 上的 Pi Roam 没有独立代码仓库，其源代码位于 `earendil-works/pi` 单体仓库的 `apps/roam` 目录内（`apps/roam/package.json` 中的版本号为 `1.11.0`）。[7] `earendil-works/pi` 根目录的 `LICENSE` 文件采用 MIT 许可证（`Copyright (c) 2026 Earendil Inc.`），而 `apps/roam` 既未包含单独的 `LICENSE` 文件，也未在其 `package.json` 中声明单独的 `license` 字段。[7] 截至 2026 年 12 月 24 日，`earendil-works/pi` 仓库共获得 129,349 颗 GitHub 星标和 16,803 个复刻 (fork)。[7]

Pi 和 Pi Roam 均可免费下载和自托管，无需订阅，而 Earendil 则将 Radius 作为可选的付费基础设施服务运营。[2][5] Radius 支持通过单一账户调用多种模型进行推理，并提供 Roaming 网络层，以便用户从其他设备远程访问自托管的 Pi Roam 服务器或向外部共享链接。[2][5] 据 BeantownMV 报道，Roaming 在公开 Alpha 期间免费，首席执行官 Colin Daymond Hanna 计划后续加入备份、存储和远程计算功能，同时确保 Pi Roam 在不使用 Radius 的情况下仍可正常运行。[2] Hanna 还在 TechCrunch 的报道中表示，于 2026 年 10 月发布的用于故障可恢复型长时运行智能体的 Pi Durable，每周下载量达 240 万次；该下载数据为首席执行官单方面披露的说法，报道中未引用独立审计予以证实。[1]

## 针对 Pi 框架的研究与基准测试

2026 年发表的两项外部评估考察了底层的 Pi 框架（而非 2026 年 12 月 21 日发布的多人平台 Pi Roam）：[8][9]

- **Databricks 内部基准测试（2026-07-08）：** Databricks 利用其涵盖 Python、Go、TypeScript、Scala 和 Rust 的数百万行代码库中已合并的人工编写拉取请求 (PR)，构建了一套内部编程基准测试，并采用保留测试集而非大语言模型评判器 (LLM judge) 对完成结果评分。[9] Databricks 报告称，在相同思考强度下通过不同框架（`Claude Code`/`Codex` 对比 `Pi`）运行同一模型时，部分案例的任务成本差异超过 2 倍，而输出质量相近，并指出 Pi 每轮发送的上下文内容大约少 3 倍。[9]
- **HarnessTax 预印本论文（`arXiv:2612.05657`，2026-12-03）：** 研究人员 Melissa Z. Pan、Shuo Yang、Negar Arabzadeh、Wei-Lin Chiang、Ion Stoica 和 Matei Zaharia 在四个基准测试（SWE-bench Lite、Terminal-Bench 2.0、Terminal-Bench 4.0 和 Terminal-Bench Science 0.1）上，对三种框架（Claude Code、Codex 和 Pi）搭配八款模型的表现进行了评估。[8] 在这篇未经同行评审的预印本论文中，在 Terminal-Bench 4.0 上运行 Claude Fable 5 时，Claude Code 的成本是 Pi 的 2.1 倍，而成功率不存在统计学上可检出的差异；作者将额外成本主要归因于系统提示词、未使用的工具定义，以及每次调用模型时重复发送的累积上下文。[8]

TechCrunch 还报道称，DeepSeek、Cloudflare、Vercel 和 Hugging Face 等公司均基于 Pi 进行开发，而微软 (Microsoft)、Salesforce、英伟达 (Nvidia) 和 Adobe 已将其集成。[1] 上述基准测试结论适用于 Pi 框架上的单用户编程工作负载，并未衡量 Pi Roam 的多用户服务器性能。[8][9]

## Pi Roam 公开 Alpha 版的局限性

Earendil 列出了 2026 年 12 月 21 日发布的 Pi Roam 公开 Alpha 版存在的若干局限性：[2][3]

- **无智能体沙箱隔离：** 目前智能体在运行时拥有完整的宿主机访问权限（Earendil 称之为“yolo 模式”）。角色（`Viewer`、`Participant`、`Editor`、`Admin`）仅限制用户和智能体在 Pi Roam 内部可访问的对象，而不限制智能体在宿主机 shell 中可执行的命令。[3][4]
- **跨平台支持差距：** Windows 桌面构建版本仍处于实验阶段，进度落后于 macOS，且目前尚无 Linux 桌面客户端，不过 Web 应用可在桌面端和移动端浏览器上运行。[3]
- **功能缺失与终端体验差异：** Pi Roam 尚未内置备份或定时任务功能，且尚未与 Pi CLI 终端界面完全对齐。[3]

截至 2026 年 12 月 24 日，Radius 未来功能（备份、存储、远程计算）的商业定价、企业安全认证，以及针对 Pi Roam 本身的独立基准测试均尚未得到确认。[2]

## 常见问题

### Pi Roam 是传统意义上的操作系统吗？

不是。官方文档将 Pi Roam 称为“实验性智能体操作系统与平台”。它是构建在 Pi Durable 和 Chord 之上的自托管、可通过浏览器访问的服务器及插件环境，而非替代 Windows、macOS 或 Linux 的内核操作系统。 [3][4]

### Pi、Pi Roam 与 Earendil 之间是什么关系？

Earendil Inc. 是该生态系统背后总部位于维也纳的公益企业。Pi 是由 Mario Zechner（于 2026 年 4 月加入 Earendil）创建的极简开源 AI 智能体工具包与命令行界面 (CLI)。Pi Roam 则是构建在 Pi Durable 和 Chord 之上的独立多人平台，于 2026 年 12 月 21 日发布公开 Alpha 版。 [1][3]

### Pi Roam 有自己独立的 GitHub 仓库和许可证吗？

截至 2026 年 12 月 24 日，Pi Roam 位于 `earendil-works/pi` 单体仓库的 `apps/roam` 目录内，没有独立代码仓库。该仓库根目录采用 MIT 许可证（`Copyright (c) 2026 Earendil Inc.`），`apps/roam` 下没有单独的 `LICENSE` 文件。 [7]

### HarnessTax 和 Databricks 的研究实际测试了什么？

这两项研究测试的都是底层 Pi 框架，而非 Pi Roam。2026 年 7 月 8 日，Databricks 报告称，在使用相同模型和思考强度的情况下，Claude Code/Codex 与 Pi 在部分内部 PR 基准测试案例中的任务成本差异超过 2 倍。2026 年 12 月 3 日的 HarnessTax 预印本论文（`arXiv:2612.05657`）报告称，在 Terminal-Bench 4.0 上运行 Claude Fable 5 时，Claude Code 的成本是 Pi 的 2.1 倍，而成功率无统计学上可检出的差异。 [8][9]

### Pi Roam 在公开 Alpha 阶段有沙箱隔离吗？

没有。Earendil 表示，在 2026 年 12 月 21 日发布的 Alpha 版中，智能体在无沙箱隔离的状态下运行，拥有宿主机的完整访问权限。Pi Roam 内部的角色仅控制工作空间对象的访问权限，无法限制智能体在宿主机 shell 中运行的操作。 [2][3]

## 可引用的句子

- 2026 年 12 月 21 日，总部位于维也纳的公益企业 Earendil Inc. 发布了 Pi Roam 公开 Alpha 版，并宣布完成由 USV、Accel 和 Balderton 领投的 2500 万美元种子轮融资。 [1][3]
- 官方文档将 Pi Roam 描述为作为自托管服务器运行、通过 Web 浏览器访问的“实验性智能体操作系统与平台”。 [4]
- Pi 创建者 Mario Zechner 于 2026 年 4 月加入 Earendil，Armin Ronacher 为联合创始人，Colin Daymond Hanna 担任首席执行官。 [1][2]
- Earendil 首席执行官 Colin Daymond Hanna 向 TechCrunch 表示，Pi Durable 每周下载量达 240 万次。 [1]
- Pi Roam 的源代码位于 `earendil-works/pi` GitHub 仓库内的 `apps/roam` 目录中，该仓库根目录采用 MIT 许可证。 [7]
- 在 2026 年 12 月 3 日的 HarnessTax 预印本论文（`arXiv:2612.05657`）中，在 Terminal-Bench 4.0 上运行 Claude Fable 5 时，Claude Code 的成本是 Pi 的 2.1 倍，且成功率无统计学上可检出的差异。 [8]

## 时间线

- 2025-08-09: `earendil-works/pi` GitHub 仓库创建。 [7]
- 2026-04-01: TechCrunch 与 BeantownMV 报道称 Pi 创建者 Mario Zechner 携 Pi 加入 Earendil 的月份。 [1][2]
- 2026-07-08: Databricks 发布内部编程智能体基准测试，对比了包括 Pi、Claude Code 和 Codex 在内的多种框架。 [9]
- 2026-12-03: 研究人员提交 HarnessTax 预印本论文（`arXiv:2612.05657`），在四个基准测试上对比了 Claude Code、Codex 和 Pi。 [8]
- 2026-12-21: Earendil 发布 Pi Roam 公开 Alpha 版，并宣布完成 2500 万美元种子轮融资。 [1][3]

## 来源

1. Earendil releases Pi Roam, an open source agentic operating system. TechCrunch. 发布于 2026-12-21. https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/ (访问于 2026-12-24; tier 2: academic or news)
2. Earendil raises $25 million seed and opens Pi Roam to public testing. Seed Stories (Beantown Media Ventures). 发布于 2026-12-21. https://beantownmv.com/earendil-25m-seed-pi-roam/ (访问于 2026-12-24; tier 2: academic or news)
3. Pi Goes Roaming | Earendil. Earendil. 发布于 2026-12-21. https://earendil.com/posts/pi-roam/ (访问于 2026-12-24; tier 3: official site)
4. Pi Roam · Pi · Earendil Docs. Earendil. 发布于 2026-12-21. https://docs.earendil.com/pi/latest/roam (访问于 2026-12-24; tier 3: official site)
5. Pi: the agent harness that's yours. Earendil. https://pi.dev/ (访问于 2026-12-24; tier 3: official site)
6. Pi Roam: craft anything, with anyone, anywhere. Earendil. https://pi.dev/roam (访问于 2026-12-24; tier 3: official site)
7. GitHub - earendil-works/pi. GitHub / Earendil. https://github.com/earendil-works/pi (访问于 2026-12-24; tier 3: official site)
8. HarnessTax: How Much Does the Harness Matter for Coding Agents?. arXiv. 发布于 2026-12-03. https://arxiv.org/abs/2612.05657 (访问于 2026-12-24; tier 2: academic or news)
9. Benchmarking Coding Agents on Databricks' Multi-Million Line Codebase. Databricks. 发布于 2026-07-08. https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase (访问于 2026-12-24; tier 2: academic or news)

## 引用本页

Mimirwiki. "Pi Roam." 版本 14338d14, 2026-12-24. https://mimirwiki.com/zh/wiki/pi-roam
---

Canonical page: [https://mimirwiki.com/zh/wiki/pi-roam](https://mimirwiki.com/zh/wiki/pi-roam)
