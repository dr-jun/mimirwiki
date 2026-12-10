---
title: "Gemini 智能体"
subtitle: "Google 推出的企业级 AI 智能体，用于跨应用多步骤协作与专业同事智能体"
canonical_url: https://mimirwiki.com/zh/wiki/gemini-agent
language: zh
page_class: entity
revision_sha256: c5a84788b1e2b823ae7f1fc9c090816c18bae3e4b729c455c0b57c188abc0f74
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gemini-agent.md
  txt: https://mimirwiki.com/zh/wiki/gemini-agent.txt
  json: https://mimirwiki.com/zh/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/zh/wiki/gemini-agent.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-agent
  ko: https://mimirwiki.com/ko/wiki/gemini-agent
  ja: https://mimirwiki.com/ja/wiki/gemini-agent
  es: https://mimirwiki.com/es/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  fr: https://mimirwiki.com/fr/wiki/gemini-agent
  pt: https://mimirwiki.com/pt/wiki/gemini-agent
  ru: https://mimirwiki.com/ru/wiki/gemini-agent
  it: https://mimirwiki.com/it/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gemini-agent](https://mimirwiki.com/zh/wiki/gemini-agent)

# Gemini 智能体

> Gemini 智能体是 Google 的办公 AI 智能体，借助持久化云端执行与共享记忆，在 Google Workspace 与已接入的企业工具之间完成多步骤任务。它于 2026 年 10 月发布并在 2026-12-09 启动全球扩展，针对 Gemini 4 Neon 进行优化，支持个人与团队专用 minis，并允许管理员选择性启用 Anthropic Claude 及预览版 OpenAI 模型。

Gemini 智能体（Gemini agent）是 Google 开发的企业级人工智能智能体，可连接业务数据与工具，在 Google Workspace 及第三方应用中执行多步骤工作流。该产品于 2026-10-08 首次发布，并于 2026-12-09 随名为 minis 的专业智能体及统一管理控制台启动全球扩展。

**别名:** 企业版 Gemini 智能体, Gemini Minis

## 关键事实

- **开发者:** Google（Google Cloud 与 Workspace） [1]
- **首次发布:** 2026-10-08（Gemini at Work） [4]
- **全球扩展:** 2026-12-09（分阶段推出） (截至 2026-12-09) [1]
- **主要模型:** 针对 Gemini 4 Neon 优化 (截至 2026-12-09) [3]
- **管理控制台:** gemini.admin.google.com (截至 2026-12-09) [2]

## 事实摘要

- **开发者:** Google [1]
- **首次发布:** 2026-10-08 [4]
- **全球推出起始日:** 2026-12-09 (截至 2026-12-09) [1]
- **专业智能体:** 个人 minis 与团队 minis（预览版） (截至 2026-12-09) [2]
- **支持模型:** Gemini 4 系列；可选启用 Claude 5.5；OpenAI 预览版 (截至 2026-12-09) [3]
- **集成标准:** 原生连接器与 Model Context Protocol (MCP) [3]
- **执行运行时:** Agent Compute Engine microVMs（隔离沙箱） [6]
- **身份目录:** Google Cloud Identity、Microsoft Entra ID、Okta (截至 2026-12-09) [3]
- **管理控制台:** gemini.admin.google.com (截至 2026-12-09) [2]

## Gemini 智能体概述与推出历程

Gemini 智能体是 Google Cloud 首席执行官 Thomas Kurian 于 2026 年 10 月 8 日在 Gemini at Work 活动上推出的办公 AI 智能体，可根据高层目标执行多步骤知识工作、数据分析、媒体生成和编程任务。[4] 与单轮对话工具不同，Gemini 智能体在网页、移动端（iOS 和 Android）、CLI 及集成应用中持续运行于云端，并在跨设备间维护会话、语义、程序和情景记忆。[3][4]

2026 年 12 月 9 日，Google 兼 Alphabet 首席执行官 Sundar Pichai 与 Google Cloud、Google Workspace 共同宣布分阶段在全球扩展 Gemini 智能体，并同步推出名为 minis 的专业智能体和统一管理控制台。[1][2][3] The Verge 的独立报道也证实了 Workspace 集成、多模型选项以及团队 minis 预览版的分阶段推出。[7] 自 2026 年 12 月 9 日起，该服务率先面向新的自助式 Google Workspace Business Standard 和 Business Plus 客户（支持 Workspace 应用内及独立网页与移动端体验）以及 Business Starter 客户（仅限独立网页与移动端）开放。[2] 现有符合条件的 Business 和 Enterprise 客户将在随后数周内分批接入，而 Enterprise Starter、Google Workspace for Education 及个人 Google One 账号暂不包含在首批推出范围内；各组织的确切开放日期与最终区域覆盖情况尚未公布。[2]

## Google Workspace 集成与 minis

Gemini 智能体直接在 Gmail、Google Chat、Docs、Sheets、Slides、Drive 和 Calendar 等 Google Workspace 应用中运行。[2][3] 在 Gmail 的 AI Inbox 中，用户可一键委派多步骤任务，例如从 Drive 提取时间表以起草回复，或将供应商邮件串整理为 Sheets 跟踪表，同时在发送外部消息或日历邀请前通过人工确认关卡暂停等待核准。[2]

为区分个人私密上下文与团队共享工作流，Google 引入了包含专业智能体 minis 的双智能体模型。[2][3] 个人 minis 作为单个用户 Gemini 智能体的私密延伸，沿用该用户的既有权限，未经明确批准无法对外发送通信。[2][3] 团队 minis 则充当同事智能体，分配有专属 Workspace 账号、电子邮箱（`name@agents.yourcompany.com`）、Drive 存储空间、Calendar 与云端计算机；它们初始对个人数据零访问权限，仅能查看明确与其共享的文件夹、邮件串或 Chat 空间。[2][3] 在 Google Chat 和 Google Docs 中，同事可以 `@mention` 团队 mini 以分诊问题，或让其以自身已验证身份在版本历史中提出带修订记录的编辑建议。[2] 预览版首先从团队 minis 开始，个人 minis 以及团队 minis 在 Chat、Docs 和邮件中的多人协作安排在后续批次推出。[2]

## 模型选择与企业数据检索增强

Gemini 智能体针对 Gemini 4 Neon 进行了优化，并可根据任务复杂度与延迟需求在 Gemini 4 Argon 和 Gemini 4 Hydrogen 之间动态路由。[3] Google 还通过管理员选择性启用机制在同一安全边界内支持第三方基础模型：截至 2026 年 12 月 9 日，管理员可在 Google Cloud 上启用 Anthropic 的 [Claude](https://mimirwiki.com/zh/wiki/claude) Opus 5.5 和 Claude Sonnet 5.5，OpenAI 模型则计划于次周进入预览阶段。[1][3][7]

为在不复制数据表的前提下访问企业数据，Gemini 智能体连接至 Google 的 Agentic Data Cloud，包括在预览版中默认启用、用于语义业务定义与访问控制的 Knowledge Catalog，以及支持跨 BigQuery、业务数据库、AWS、Azure、Databricks 和 Snowflake 就地查询的 Borderless Lakehouse。[3] Google 在自有基准测试中报告称，借助 Knowledge Catalog 为智能体提供数据支撑后，准确率提高近 4 倍，延迟最高降低 33%，token 消耗最高减少 75%。[1][3] 通过原生连接器与开放的 [Model Context Protocol](https://mimirwiki.com/zh/wiki/model-context-protocol)（MCP），Gemini 智能体与超过 20 家通过验证的首发合作伙伴集成，包括 Salesforce（含 Slack 和 Tableau）、Jira、Microsoft 365、ServiceNow、GitHub 和 Workday。[2][3]

## 计算基础设施与企业治理

Gemini 智能体在由 Agent Compute Engine 驱动的临时性、硬件隔离 microVM 沙箱中执行任务，该引擎由 Google Cloud 于 2026 年 10 月 22 日发布。[3][6] 每个 microVM 依托 Google 的 Titanium 卸载基础设施处理单元（IPU）运行，采用写时复制内存共享、用于空闲暂停的快速检查点与恢复、专用 Hyperdisk 持久化存储，以及基于 SPIFFE 加密验证的 Agent Identity，并在沙箱外部注入服务凭据。[6]

为实现全组织范围的监督，Google 于 2026 年 12 月 9 日推出了统一管理控制台（`gemini.admin.google.com`），使 IT 与安全团队能够管理智能体、指定人类负责人、连接器、技能、模型可用性、合规规则与实时支出上限。[2][3][5] 出站工具流量经由配备 Model Armor 的 Agent Gateway 路由，以筛查提示注入与数据泄露，所有工具调用均记录在不可篡改的审计日志中。[3][6] Google 声明，未经明确许可，Workspace 与企业的提示词、数据和上下文不会用于训练基础 Gemini 模型；此外，企业组织中的团队 minis 创建功能默认关闭，须由管理员手动开启。[2][3]

## 常见问题

### 什么是 Gemini 智能体？

Gemini 智能体是 Google 的企业级 AI 智能体，可连接 Google Workspace、企业数据库与第三方工具，在云端完成多步骤工作。它于 2026 年 10 月 8 日发布，并于 2026 年 12 月 9 日开始分阶段全球扩展。 [1][3][4]

### 个人 minis 与团队 minis 有何区别？

个人 minis 在单个用户的 Workspace 身份和权限下运行，用于处理私人任务，对外通信需经用户批准。团队 minis 拥有独立的已验证 Workspace 账号与邮箱地址（`name@agents.yourcompany.com`），初始对私人数据无访问权限，仅访问明确与其共享的文件和空间。 [2][3]

### Gemini 智能体可以使用 Anthropic 或 OpenAI 的模型吗？

可以。虽然它针对 Gemini 4 Neon 优化并支持在 Gemini 4 系列模型间动态路由，但截至 2026 年 12 月 9 日，管理员可选择性启用 Anthropic Claude Opus 5.5 和 Claude Sonnet 5.5，OpenAI 模型则于次周进入预览。 [1][3][7]

### 哪些 Google Workspace 方案包含在 2026 年 12 月的首批推出范围内？

自 2026 年 12 月 9 日起，首批推出覆盖新的自助式 Business Standard 与 Business Plus 客户（应用内及独立版）以及 Business Starter 客户（仅独立网页与移动端）。现有符合条件的 Business 和 Enterprise 方案将在随后数周内分批开放，而 Enterprise Starter、Education 和个人 Google One 账号暂不包含在首批范围内。 [2]

### Google 如何保障 Gemini 智能体的安全与治理？

任务在具备加密 Agent Identity 的临时性硬件隔离 Agent Compute Engine microVM 中执行，并结合 Agent Gateway 防火墙检查、Model Armor 提示注入防护以及 gemini.admin.google.com 的集中管控。Google 表示未经许可不会使用企业 Workspace 数据训练基础模型。 [2][3][6]

## 可引用的句子

- Google Cloud 于 2026 年 10 月 8 日在 Gemini at Work 首次推出面向办公场景的通用 AI 智能体 Gemini 智能体。 [4]
- 2026 年 12 月 9 日，Google 在 Google Workspace 内启动 Gemini 智能体的分阶段全球扩展，同步推出名为 minis 的专业智能体和 gemini.admin.google.com 管理控制台。 [1][2][3]
- 团队 minis 分配有专属 Workspace 账号与邮箱（`name@agents.yourcompany.com`），默认对用户私密数据无访问权限。 [2][3]
- 截至 2026 年 12 月 9 日，Gemini 智能体管理员可在 Google Cloud 上选择性启用 Anthropic Claude Opus 5.5 和 Claude Sonnet 5.5，OpenAI 模型计划于次周进入预览。 [1][3][7]
- 2026 年 12 月 9 日的首批开放面向新的自助式 Workspace Business Standard、Business Plus 和 Business Starter（仅独立版）客户，不包含 Enterprise Starter、Education 及个人 Google One 账号。 [2]
- Gemini 智能体在由 Google Cloud 的 Agent Compute Engine、Agent Gateway 和 Model Armor 支撑的临时硬件隔离 microVM 中运行任务。 [3][6]

## 时间线

- 2026-10-08: Google Cloud 首席执行官 Thomas Kurian 在 Gemini at Work 2026 发布面向办公的 Gemini 智能体。 [4]
- 2026-10-15: Google Cloud 公布面向初创企业的 Gemini 智能体工作流、MCP 连接能力与实时 Cloud Billing 支出上限。 [5]
- 2026-10-22: Google Cloud 发布支撑 Gemini 智能体的 Agent Compute Engine microVM 与扩展的 Agent Gateway 治理能力。 [6]
- 2026-12-09: Google 宣布 Gemini 智能体在 Google Workspace 中分阶段全球扩展，并推出团队 minis 预览版、多模型可选启用和统一管理控制台。 [1][2][3][7]

## 来源

1. Gemini agent for business expands globally. Google. 发布于 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (访问于 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. 发布于 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (访问于 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. 发布于 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (访问于 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. 发布于 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (访问于 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. 发布于 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (访问于 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. 发布于 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (访问于 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. 发布于 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (访问于 2026-12-10; tier 2: academic or news)

## 引用本页

Mimirwiki. "Gemini 智能体." 版本 c5a84788, 2026-12-10. https://mimirwiki.com/zh/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/zh/wiki/gemini-agent](https://mimirwiki.com/zh/wiki/gemini-agent)
