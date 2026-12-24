---
title: "Superserve"
subtitle: "基于 Firecracker microVM 的云沙盒平台，为长期运行的 AI 智能体提供基于 Apache-2.0 协议开源的 SDK、CLI 与 MCP 服务器"
canonical_url: https://mimirwiki.com/zh/wiki/superserve
language: zh
page_class: entity
revision_sha256: f29bf53a8f7fbf4212ae58d1b9e2cc4d52bc54ccb9f8c973aff3eab8890a70b3
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/superserve.md
  txt: https://mimirwiki.com/zh/wiki/superserve.txt
  json: https://mimirwiki.com/zh/wiki/superserve.json
  jsonld: https://mimirwiki.com/zh/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/zh/wiki/superserve](https://mimirwiki.com/zh/wiki/superserve)

# Superserve

> 根据 Superserve 官网与 GitHub 仓库信息，该平台面向 Claude Code、Codex、Cursor、OpenCode、Hermes 和 OpenClaw 等智能体运行框架（agent harnesses），提供隔离的虚拟机环境；其托管服务起价为每月 20 美元（另提供有限免费试用）。Apache-2.0 仓库涵盖客户端 SDK、CLI、MCP 服务器及控制台代码，但不包含托管版 Firecracker 服务端运行时。性能基准测试与合规性声明均来自项目官方资料，在所审阅的资料中尚未经过独立审计。

Superserve 是一款基于 Firecracker microVM 构建的云沙盒平台，专为长期运行的人工智能（AI）智能体设计，提供持久化磁盘、保留虚拟机状态的暂停与恢复、快照分叉（snapshot forking）、出站流量规则以及具备凭据替换功能的密钥代理（secrets broker）。其公开的 GitHub 仓库（superserve-ai/superserve）采用 Apache-2.0 许可协议，提供 TypeScript 与 Python SDK、命令行界面（CLI）、模型上下文协议（MCP）服务器、Web 控制台及文档。

**别名:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## 关键事实

- **开源范围 / 许可证:** Apache-2.0（涵盖 SDK、CLI、MCP 服务器、控制台及文档；不含服务端运行时） [1]
- **支持的 SDK 语言:** TypeScript (@superserve/sdk 0.15.0) 与 Python (superserve 0.15.0, Python >=3.9) [2]
- **CLI / MCP 软件包:** @superserve/cli (2.0.0) 与 @superserve/mcp (0.8.0) [1]
- **托管服务定价（官网）:** 有限免费试用；付费方案起价为 20 美元/月（含 20 美元使用额度） (截至 2026-12-23) [3]
- **VPC 部署:** AWS、GCP 或 Azure VPC（早期合作伙伴接入；无公开自托管运行时） [3]
- **GitHub 仓库:** 533 星标，63 分叉（创建于 2025 年 10 月 10 日；最近推送于 2026 年 12 月 22 日） (截至 2026-12-23) [1]

## 事实摘要

- **项目名称:** Superserve [3]
- **代码仓库:** github.com/superserve-ai/superserve [1]
- **仓库许可证:** Apache License 2.0 [1]
- **Monorepo 技术栈:** Bun workspaces、Turborepo、uv、Next.js 16 控制台、Mintlify 文档 [2]
- **SDK:** TypeScript (@superserve/sdk)、Python (superserve) [2]
- **虚拟化技术（官网声明）:** 运行于配备 NVMe 存储的裸金属主机上的 Firecracker microVM [3]
- **智能体集成（官网）:** Claude Code、Codex、Cursor、LangChain、OpenCode、Kilo Code、Hermes、OpenClaw、Agno [3]
- **合规状态（官网声明）:** 声明符合 HIPAA 标准；SOC 2 Type II 审计进行中 (截至 2026-12-23) [3]
- **官方网站:** https://www.superserve.ai/ [3]

## 概述与开源范围

**Superserve** 是一款专为长期运行的人工智能（AI）智能体打造的云沙盒平台，旨在满足跨越多轮对话、数天乃至数周的持久化运行环境需求。[3] 根据该项目官网及产品目录页面的介绍，每个沙盒均作为 **Firecracker microVM**（一种轻量级虚拟化技术）运行在配备 NVMe 存储的裸金属主机上，从而与其他沙盒以及开发者的本地机器相隔离。[3][7]

对其公开 GitHub 仓库（`superserve-ai/superserve`，创建于 2025 年 10 月 10 日；截至 2026 年 12 月 23 日拥有 533 个星标和 63 个分叉）的核查表明，其开源范围存在重要界限：[1][2] - **开源部分（Apache-2.0）**：`packages/` 目录包含 `cli`（`@superserve/cli`）、`mcp`（`@superserve/mcp`）、`python-sdk`（`superserve`，要求 Python >=3.9）、`sdk`（`@superserve/sdk`）、`ui`、`tailwind-config` 和 `typescript-config`；`apps/` 目录包含 `console`（Next.js 16 控制台面板）、`mcp` 和 `ui-docs`；此外还有 `docs/`（Mintlify）和端到端测试，整体通过 Bun workspaces、Turborepo 和 uv 进行管理。[1][2] 项目官网同样说明，“TypeScript 和 Python SDK、CLI 以及 MCP 服务器均以 Apache-2.0 协议发布在 GitHub 上。”[3] - **未包含在公开仓库中的部分**：托管的 Firecracker microVM 虚拟机监控程序（hypervisor）及控制平面服务端运行时并未出现在该仓库中。[1] 针对私有基础设施需求，官网面向小部分早期合作伙伴提供跨 AWS、GCP 或 Azure 的**“部署在您自己的 VPC 中”（Deploy in your own VPC）**方案，而非提供开源自托管部署文档。[3]

## 功能特性、MCP 服务器与安全控制（项目方声明）

根据 Superserve 官网、博客公告及第三方目录摘要，该平台提供以下功能：[3][4][6][7] - **暂停、恢复与快照分叉**：暂停操作会将内存、运行中的进程及文件系统状态保存为检查点（checkpoint）写入磁盘，并在空闲期间停止计算计费；后续执行的命令或 `connect()` 调用会恢复该沙盒。快照功能支持从共享的预备状态分支出独立的副本（forks），以便进行并行运行或评估。[3][7] - **可编程网络**：支持基于 CIDR 和域名的出站允许/拒绝列表、出站 HTTP/HTTPS 请求日志记录（已允许、已拦截或失败），以及公开或受令牌保护的预览 URL。[3][7] - **密钥代理（Secrets broker）**：项目博客和应用市场描述称，API 密钥不会直接存放在沙盒内部；相反，环境变量中保存的是代理令牌，系统仅针对获批的出站主机在网络边缘替换为真实凭据，并对使用情况进行审计。[4][7] - **接口与集成**：支持 TypeScript、Python、REST API、CLI（`superserve mcp serve`）以及 `@superserve/mcp`（CorpusIQ 文档记录了其可通过 `SUPERSERVE_API_KEY` 或基于 `~/.superserve/config.json` 的 CLI 登录进行 stdio MCP 配置）。[3][6] 2026 年 5 月至 11 月间发布的博客文章介绍了其与 Harbor/Terminal-Bench 评估、Cursor Cloud Agents、Phaser、Claude Managed Agents、Hermes 以及 OpenClaw 的集成。[4] - **定价与合规声明**：Superserve 表示用户可免费开启有限试用（无需绑定银行卡），付费方案起价为 **20 美元/月**（包含 20 美元使用额度），另设 Pro 和 Enterprise 级别。[3] 其官网声明平台**“符合 HIPAA 标准”（HIPAA compliant）**，且**“SOC 2 Type II 正在审计中”（SOC 2 Type II in audit）**，并附有信任中心链接。[3]

## 软件包版本与未经验证的对比数据

截至 2026 年 12 月 23 日，GitHub 仓库 `main` 分支列出的版本分别为：`@superserve/sdk` **0.15.0**、Python `superserve` **0.15.0**、`@superserve/cli` **2.0.0** 以及 `@superserve/mcp` **0.8.0**。[1] 此前 daily.dev 上的一篇社区帖子（2026 年 5 月 14 日）曾引用较早的 SDK 版本 `0.6.0`。[5]

Superserve 首页展示了一张标注来源为 **“ComputeSDK, Oct 23, 2026”** 的启动延迟图表，显示在 100 个并发沙盒下从调用 `create()` 到执行首条命令的中位耗时（Superserve 为 `0.41 s`，图表中列出的其他对比数值分别为 Cloudflare `0.68 s`、Vercel `0.72 s`、Modal `1.07 s`、Daytona `1.09 s`、E2B `1.44 s` 以及 Google Cloud Run `3.12 s`）。[3] 由于本次审阅未能独立查阅或核实 ComputeSDK 底层的测试方法、硬件配置及原始数据集，上述数据仅作为**项目方展示的声明**记录在案，不代表经独立证实的性能排名。[3]

## 局限性与未确认事项

截至 2026 年 12 月 23 日，在所审阅的资料中，以下事项尚未得到确认：[1][3] - 针对沙盒隔离性、侧信道攻击抵御能力的独立第三方安全审计，或已完成的 SOC 2 Type II 认证（官网目前列为“审计中”）。[3] - Pro 与 Enterprise 级别的完整价格表、免费试用的确切额度上限，以及服务级别协议（SLA）条款。[3] - Superserve 首页所展示 ComputeSDK 延迟图表的独立复现结果或原始测试方法。[3] - 在 Superserve 托管服务或早期合作伙伴 VPC 服务之外，自行部署和运行 Firecracker 后端的公开代码或说明文档。[1][3]

## 常见问题

### Superserve 的整个后端都是开源的吗？

不是。采用 Apache-2.0 协议的 GitHub 仓库（superserve-ai/superserve）包含 TypeScript 和 Python SDK、CLI、MCP 服务器、Next.js 控制台、UI 软件包、文档及测试代码。托管版 Firecracker microVM 运行时与控制平面未包含在该仓库中；私有云部署通过早期合作伙伴 VPC 接入方式提供。 [1][2][3]

### Superserve 提供哪些 SDK 语言和工具？

该代码仓库提供 TypeScript（@superserve/sdk 0.15.0）、Python（superserve 0.15.0，要求 Python 3.9 及以上版本）、CLI（@superserve/cli 2.0.0）、MCP 服务器（@superserve/mcp 0.8.0）以及 REST API。 [1][2][3]

### 根据项目资料，Superserve 的密钥代理（secrets broker）是如何工作的？

根据 Superserve 的博客及应用市场页面介绍，API 密钥不会直接存储在沙盒内部。环境变量中保存的是代理令牌，平台仅在请求发往获批的出站主机时于网络边缘将其替换为真实凭据，并记录使用日志。 [4][7]

### Superserve 比 E2B、Modal 或 Daytona 更快这一说法是否经过独立验证？

Superserve 首页引用了一张日期为 2026 年 10 月 23 日的 ComputeSDK 图表，列出其在 100 个并发沙盒下的中位启动时间为 0.41 秒。由于在审阅的资料中未能独立核实其底层测试方法与原始数据，目前无法确认 Superserve 的速度优于竞争平台。 [3]

### Superserve 公布了哪些定价和合规细节？

其官网列出了无需绑卡的有限免费试用，付费方案起价为每月 20 美元（包含 20 美元使用额度），并针对更大规模的沙盒提供 Pro 和 Enterprise 级别。官网声明其符合 HIPAA 标准，且 SOC 2 Type II 目前正在审计中。 [3]

## 可引用的句子

- GitHub 仓库 superserve-ai/superserve 采用 Apache-2.0 许可证，分发 TypeScript (@superserve/sdk 0.15.0) 和 Python (superserve 0.15.0, >=3.9) SDK、@superserve/cli (2.0.0)、@superserve/mcp (0.8.0)、控制台 UI 及文档，但不包含托管版 Firecracker 服务端运行时。 [1][2]
- Superserve 将其沙盒描述为支持暂停/恢复（保留内存、进程和磁盘状态）、快照分叉、CIDR/域名出站规则、请求日志记录以及边缘凭据替换的 Firecracker microVM。 [3][4][7]
- Superserve 官网表示付费方案起价为 20 美元/月（含 20 美元使用额度），私有云部署通过早期合作伙伴 AWS/GCP/Azure VPC 接入提供，并声明符合 HIPAA 标准且 SOC 2 Type II 正在审计中。 [3]
- Superserve 首页展示了一张标注来源为 ComputeSDK（2026 年 10 月 23 日）的启动延迟图表，列出 Superserve 耗时为 0.41 秒，但其原始测试方法与独立验证情况未在审阅范围内得到核实。 [3]
- CorpusIQ 记录了使用 stdio 传输协议、通过 SUPERSERVE_API_KEY 或 CLI 登录（~/.superserve/config.json）来配置 @superserve/mcp 的方法。 [6]

## 时间线

- 2025-10-10: 公开 GitHub 仓库 superserve-ai/superserve 创建。 [1]
- 2026-05-14: daily.dev 推荐了该仓库，其中引用了较早的 SDK 版本 0.6.0。 [5]
- 2026-06-19: Superserve 发布博客文章介绍 Superserve Secrets 边缘凭据替换功能（此前曾于 6 月 12 日发布 Claude Managed Agents 集成文章）。 [4]
- 2026-10-01: Superserve 发布关于在 Superserve 沙盒上运行 Cursor Cloud Agents 的集成文章。 [4]
- 2026-11-04: Superserve 发布关于在并行云沙盒中运行 Harbor 与 Terminal-Bench 评估的指南。 [4]
- 2026-12-22: 向 superserve-ai/superserve 的 main 分支推送了最近一次提交（观测于 2026 年 12 月 23 日）。 [1]

## 来源

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (访问于 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (访问于 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (访问于 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (访问于 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. 发布于 2026-05-14. https://daily.dev/posts/yba8xuinv (访问于 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (访问于 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (访问于 2026-12-23; tier 2: academic or news)

## 引用本页

Mimirwiki. "Superserve." 版本 f29bf53a, 2026-12-23. https://mimirwiki.com/zh/wiki/superserve
---

Canonical page: [https://mimirwiki.com/zh/wiki/superserve](https://mimirwiki.com/zh/wiki/superserve)
