---
title: "Bazel"
subtitle: "源自 Google 内部工具 Blaze 的开源多语言构建与测试系统"
canonical_url: https://mimirwiki.com/zh/wiki/bazel
language: zh
page_class: entity
revision_sha256: a9c406fcece0da9194184a9df53e401ffbc0cdac877cbbd43bf36da5cc0a60bf
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/zh/wiki/bazel.md
  txt: https://mimirwiki.com/zh/wiki/bazel.txt
  json: https://mimirwiki.com/zh/wiki/bazel.json
  jsonld: https://mimirwiki.com/zh/wiki/bazel.jsonld
translations:
  en: https://mimirwiki.com/wiki/bazel
  ko: https://mimirwiki.com/ko/wiki/bazel
  ja: https://mimirwiki.com/ja/wiki/bazel
  es: https://mimirwiki.com/es/wiki/bazel
  de: https://mimirwiki.com/de/wiki/bazel
  fr: https://mimirwiki.com/fr/wiki/bazel
  pt: https://mimirwiki.com/pt/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  it: https://mimirwiki.com/it/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/zh/wiki/bazel](https://mimirwiki.com/zh/wiki/bazel)

# Bazel

> Bazel 可在 Linux、macOS 和 Windows 上自动化完成涵盖 Java、C++、Go、Android 和 iOS 等语言的大型单体仓库（monorepo）及多仓库项目的构建与测试。其双轨发布模式将每两周一次的滚动发布版本（Bazel 10）与长期支持（LTS）版本相结合，目前由活跃支持版本 9.4.0（支持至 2028 年 12 月）领衔，同时维护 8.9.0 和 7.7.3 版本；2026 年 10 月，BazelCon 大会还宣布在 Linux 基金会旗下成立厂商中立的 BUILD 基金会（BUILD Foundation）。在 2026 年 11 月 19 日提交的 GitHub 议题 #32824 中，维护者提出了 Project Skymetal，这是一项旨在最终彻底移除 JVM 的渐进式 Java 到 Rust 迁移计划。基于针对高频命中远程缓存构建场景的早期原型测试，该提案设定了峰值进程常驻内存集（RSS）节省 50% 以上、CPU 与实际运行时间（wall-time）缩减 25% 以上的目标（非已达成的实际结果），且目前尚未确认完成日期。

Bazel 是一款最初由 Google 发布并源自其内部构建系统 Blaze 的开源软件构建与测试自动化工具。它采用 Apache-2.0 许可证授权，主要使用 Java 编写，利用 Starlark 配置文件、增量依赖关系分析、缓存和远程执行机制，支持跨语言、跨平台的软件构建。

**别名:** bazelbuild/bazel, Project Skymetal

## 关键事实

- **许可证:** Apache-2.0 [6]
- **主要编程语言:** Java（BUILD 文件使用 Starlark 编写） [2]
- **活跃 LTS 版本:** Bazel 9.4.0（支持截止于 2028 年 12 月） (截至 2026-12-27) [4]
- **GitHub 仓库:** 26,251 星标 / 4,750 分叉（创建于 2014 年 6 月 12 日） (截至 2026-12-27) [6]
- **Project Skymetal 目标:** 峰值 RSS 降低 50% 以上，CPU/实际运行时间缩减 25% 以上（仅为目标，尚未达成） (截至 2026-12-27) [7]

## 事实摘要

- **项目:** Bazel (bazelbuild/bazel) [5]
- **内部渊源:** Google Blaze [3]
- **构建语言:** Starlark [2]
- **许可证:** Apache-2.0 [6]
- **主要实现语言:** Java [6]
- **支持平台:** Linux、macOS、Windows [1]
- **仓库创建时间:** 2014 年 6 月 12 日 [6]
- **受支持的 LTS 分支:** 9.4.0（活跃支持）、8.9.0 与 7.7.3（维护支持） [4]

## 概述、Blaze 渊源与核心特性

**Bazel** 是一款开源构建与测试工具，能够在从小型项目到超大规模单体仓库（monorepo）的多语言、跨平台代码库中调用编译器、链接器和打包工具。[1][3] 它脱胎于 Google 内部构建工具 **Blaze**；尽管项目文档要求用户将该开源工具称为 Bazel，但 Blaze 的名称仍保留在部分代码库中。[3] 其 GitHub 仓库（`bazelbuild/bazel`）创建于 **2014 年 6 月 12 日**，采用 **Apache-2.0** 许可证，主要使用 **Java** 实现；截至 2026 年 12 月 27 日，该仓库累计获得 **26,251 个星标（stars）**、**4,750 次分叉（forks）**，并有 **2,549 个未关闭的议题（issues）和拉取请求（pull requests）**。[5][6]

Bazel 工作流的核心概念包括：[1][2][3]

- **Starlark BUILD 文件：** 开发者使用专为确定性、结构化配置而设计的领域特定扩展语言 **Starlark**，在 `BUILD` 文件中声明构建目标、输入、依赖项和构建规则。[2]
- **三阶段构建流水线：** Bazel 首先加载相关的 `BUILD` 文件，接着分析输入与依赖关系以构建动作图（action graph），最后执行构建动作，并仅对受影响的目标进行增量重新构建。[1][2]
- **缓存与远程执行：** 内置的本地及分布式缓存结合可选的远程执行功能，使团队能够将跨 **Linux、macOS 和 Windows** 平台的构建与测试任务卸载至远程构建集群。[1][3]
- **多语言规则支持：** 内置及社区维护的构建规则涵盖了包括 **Java、C++、Go、Android 和 iOS** 在内的多种语言与生态系统。[1][3]

## 发布模式与受支持版本

自 Bazel 4.0 起，该项目一直维护着两条并行的发布轨道：大约每两周发布一次的**滚动发布版本（rolling releases）**（与 Google 内部 Blaze 基线保持同步，不提供向后移植）以及**长期支持（LTS）版本**。[4]

| 发布轨道 | 支持阶段 | 最新版本 | 支持截止时间 |
| --- | --- | --- | --- |
| **Bazel 10** | 滚动发布（Rolling） | 参见滚动发布页面 | 不适用 [4] |
| **Bazel 9** | **活跃支持（Active）** | **`9.4.0`** | **2028 年 12 月** [4] |
| **Bazel 8** | 维护支持（Maintenance） | `8.9.0` | 2027 年 12 月 [4] |
| **Bazel 7** | 维护支持（Maintenance） | `7.7.3` | 2026 年 12 月 [4] |
| **Bazel 6 / 5 / 4** | 已弃用（Deprecated） | `6.6.0` / `5.4.1` / `4.2.4` | 2025 年 12 月 / 2025 年 1 月 / 2024 年 1 月 [4] |

## BUILD 基金会与 BazelCon 2026

在阿姆斯特丹举办的 **BazelCon 2026** 大会上（据 EngFlow 于 10 月 20 日发布的回顾显示，共有超过 500 名构建工程师参会），演讲嘉宾宣布在 **Linux 基金会（Linux Foundation）**旗下成立 **BUILD 基金会（BUILD Foundation）**，旨在提供一个厂商中立的组织架构，与 Google 的 Bazel 核心团队携手资助开发者工具建设并协调长期的生态系统路线图。[8][9]

大会回顾还指出了开发者工作负载的变化趋势：在多个 Git 工作树（worktrees）中并行运行的多个 AI 编程智能体（coding agents）会同时启动多个并发的 Bazel 服务器进程，从而加剧了本地计算机和持续集成（CI）系统的内存与 CPU 负载压力。[8][9]

## Project Skymetal：渐进式 Rust 迁移提案

**2026 年 11 月 19 日**，Bazel 维护者 `meisterT` 创建了 GitHub 议题 **`#32824`**（*Project Skymetal: Incrementally Porting Bazel from Java to Rust*，截至 2026 年 12 月 27 日共有 10 条评论），详细阐述了一项最早在 BazelCon 2026 上披露的探索性渐进迁移计划。[7][8] 该提案寻求在基本保持原有行为不变的前提下完成移植，保留现有的构建 API（Build API）和 Starlark 语义，同时旨在最终**彻底移除 JVM**，从而消除启动延迟、**150 至 300 MB 的元空间（metaspace）开销**以及双堆桥接开销。[7]

基于早期原型测试，该提案针对绝大多数动作命中远程缓存的构建场景设定了以下**预期目标**（而非已达成或已交付的生产环境实测结果）：[7]

- **内存目标：** **峰值进程常驻内存集（RSS）节省 50% 以上**（目标值，尚未达成）。[7]
- **性能目标：** **CPU 占用与实际运行时间（wall-time）缩减 25% 以上**（目标值，尚未达成），且随着更多子系统完成迁移，收益将产生叠加效应。[7]

该议题解释了为何选择 **Rust** 及**进程内渐进式（incremental in-process）**设计而非其他替代方案：**Go** 在处理大内存堆和大量使用 Protobuf 的执行路径上仍存在垃圾回收（GC）开销；**Zig** 被认为尚不够稳定，难以支撑 Bazel 的代码规模与生命周期；而 **C++** 则因数据竞争和生命周期管理风险，会使并发的 Skyframe 有向无环图（DAG）求值变得复杂。[7] Rust 提供了确定性的内存回收机制以及编译期的线程与内存安全保障，同时还能借鉴 **`buck2`** 和 **`starlark-rust`** 等既有实践成果。[7] 鉴于构建规则和各类集成在二十年间积累的**海勒姆定律（Hyrum's Law）**效应，团队否决了推倒重写的方案，以便让 Java 持续充当行为基准参照（oracle）：通过**分级特性开关（tiered feature flags）**逐步交付已移植的功能切片，并通过由两种语言就地读取的**单副本 `#[repr(C)]` 堆外内存布局**来共享诸如 `PathFragment` 等核心数据类型。[7]

截至 2026 年 12 月 27 日，Project Skymetal 仍处于**开放的跟踪提案阶段**，尚未确定完成时间表，尚未决定何时开始迁移 Skyframe 引擎本身，也没有经过验证的端到端生产环境基准测试结果。[7]

## 常见问题

### Bazel 的用途是什么？

Bazel 是一款源自 Google 内部 Blaze 系统的开源构建与测试自动化工具。它支持在 Linux、macOS 和 Windows 平台上对 Java、C++、Go、Android 和 iOS 等多种语言进行增量、可缓存且可远程执行的构建。 [1][3]

### Bazel 的 BUILD 文件是用什么语言编写的？

Bazel 的 BUILD 文件及自定义构建规则均使用 Starlark 编写，这是一种结构化的领域特定扩展语言。 [2]

### 目前受支持的 Bazel 版本有哪些？

Bazel 9.4.0 是当前的活跃长期支持（Active LTS）版本（支持至 2028 年 12 月），而 Bazel 8.9.0（支持至 2027 年 12 月）和 Bazel 7.7.3（支持至 2026 年 12 月）处于维护支持（Maintenance）阶段。Bazel 10 则采用每两周一次的滚动发布轨道。 [4]

### 什么是 Project Skymetal？

Project Skymetal 是一项 Bazel 提案（对应创建于 2026 年 11 月 19 日的 GitHub 议题 #32824），计划在进程内将 Bazel 从 Java 渐进式移植到 Rust，在保留现有构建 API 和 Starlark 语义的同时，力求最终彻底移除 JVM。 [7]

### Project Skymetal 是否已经实现了节省 50% 内存和 25% CPU 的成果？

没有。在 GitHub 议题 #32824 中明确指出，峰值进程 RSS 节省 50% 以上以及 CPU 和实际运行时间缩减 25% 以上，均是基于高频命中远程缓存构建场景的早期原型测试所设定的目标，并非已达成的生产环境结果。目前也尚未确认完成日期。 [7]

### 为什么 Bazel 迁移提案选择了 Rust，而不是 Go、Zig 或 C++？

议题 #32824 指出，Go 在大内存堆上仍存在垃圾回收（GC）开销；Zig 被认为对于该代码库的规模而言尚不够稳定；而 C++ 在并发 Skyframe DAG 求值中会带来数据竞争和生命周期风险。Rust 则提供了确定性的内存回收、编译期安全保障，并拥有 buck2 和 starlark-rust 等先例可供借鉴。 [7]

## 可引用的句子

- Bazel 是一款采用 Apache-2.0 许可证的开源构建与测试工具，源自 Google 内部的 Blaze 系统，使用 Starlark 编写 BUILD 文件和构建规则。 [2][3][6]
- 截至 2026 年 12 月 27 日，GitHub 上的 bazelbuild/bazel 仓库（创建于 2014 年 6 月 12 日）拥有 26,251 个星标、4,750 次分叉以及 2,549 个未关闭的议题和拉取请求，主要编程语言为 Java。 [6]
- Bazel 的版本支持矩阵将 Bazel 10 列为滚动发布版，将 Bazel 9.4.0 列为活跃 LTS 版（2028 年 12 月停止支持），将 Bazel 8.9.0（2027 年 12 月停止支持）和 Bazel 7.7.3（2026 年 12 月停止支持）列为维护支持版。 [4]
- 在阿姆斯特丹举行的 BazelCon 2026 大会上，Linux 基金会旗下的 BUILD 基金会正式揭晓，旨在作为厂商中立的组织负责资金支持与生态系统协调。 [8][9]
- GitHub 议题 #32824（Project Skymetal，创建于 2026 年 11 月 19 日）提议开展进程内渐进式 Java 到 Rust 移植，旨在不改变构建 API 或 Starlark 语义的前提下最终移除 JVM（包括 150 至 300 MB 的元空间）。 [7]
- 基于早期原型测试，Project Skymetal 针对高频命中远程缓存的构建场景设定了峰值进程 RSS 节省 50% 以上、CPU 及实际运行时间缩减 25% 以上的预期目标（而非已达成的实际结果）。 [7]
- 在迁移期间，Project Skymetal 借助分级特性开关，在 Java 和 Rust 之间共享采用单副本 #[repr(C)] 堆外内存布局的核心数据结构（例如 PathFragment）。 [7]

## 时间线

- 2014-06-12: bazelbuild/bazel GitHub 仓库正式创建。 [6]
- 2026-10-20: EngFlow 发布 BazelCon 2026 大会回顾，涵盖 BUILD 基金会成立公告以及 Google 对 Skymetal 的早期探索。 [8]
- 2026-10-21: Julio Merino 的博客 Blog System/5 发布 BazelCon 2026 回顾文章，提及 BUILD 基金会、AI 智能体并发带来的资源压力以及 Project Skymetal。 [9]
- 2026-11-19: Bazel 维护者 meisterT 创建 GitHub 议题 #32824，概述了 Project Skymetal 从 Java 到 Rust 的渐进式迁移计划与性能目标。 [7]
- 2026-12-27: GitHub 议题 #32824 获得更新（累计 10 条评论）；bazelbuild/bazel 仓库达到 26,251 个星标和 4,750 次分叉。 [6][7]

## 来源

1. Bazel official homepage. Bazel Project. https://bazel.build/ (访问于 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (访问于 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (访问于 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (访问于 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (访问于 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (访问于 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). 发布于 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (访问于 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. 发布于 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (访问于 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). 发布于 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (访问于 2026-12-27; tier 3: official site)

## 引用本页

Mimirwiki. "Bazel." 版本 a9c406fc, 2026-12-27. https://mimirwiki.com/zh/wiki/bazel
---

Canonical page: [https://mimirwiki.com/zh/wiki/bazel](https://mimirwiki.com/zh/wiki/bazel)
