---
title: "可互操作上下文"
subtitle: "跨智能体上下文可移植性概念，以及 OpenAI、Notion、微软和英伟达于 2026 年 12 月发起的行业倡议"
canonical_url: https://mimirwiki.com/zh/wiki/interoperable-context
language: zh
page_class: concept
revision_sha256: ba6841a8ec2733395d95914aa40a4b88227a0abee608341b035ed74689e51b25
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/interoperable-context.md
  txt: https://mimirwiki.com/zh/wiki/interoperable-context.txt
  json: https://mimirwiki.com/zh/wiki/interoperable-context.json
  jsonld: https://mimirwiki.com/zh/wiki/interoperable-context.jsonld
translations:
  en: https://mimirwiki.com/wiki/interoperable-context
  ko: https://mimirwiki.com/ko/wiki/interoperable-context
  ja: https://mimirwiki.com/ja/wiki/interoperable-context
  es: https://mimirwiki.com/es/wiki/interoperable-context
  de: https://mimirwiki.com/de/wiki/interoperable-context
  fr: https://mimirwiki.com/fr/wiki/interoperable-context
  pt: https://mimirwiki.com/pt/wiki/interoperable-context
  ru: https://mimirwiki.com/ru/wiki/interoperable-context
  it: https://mimirwiki.com/it/wiki/interoperable-context
  hi: https://mimirwiki.com/hi/wiki/interoperable-context
  ar: https://mimirwiki.com/ar/wiki/interoperable-context
---

> Canonical page: [https://mimirwiki.com/zh/wiki/interoperable-context](https://mimirwiki.com/zh/wiki/interoperable-context)

# 可互操作上下文

> 可互操作上下文是一种跨智能体共享上下文的方法，也是 OpenAI、Notion、微软和英伟达于 2026 年 12 月 7 日发起的行业倡议。它以 MCP、AGENTS.md、Agent Skills 和 Agent Plugins 为基础，旨在让用户在不同 AI 智能体之间共享知识库、指令、技能和文档。对话记录、个人记忆和专有系统细节可继续保密。

可互操作上下文（Interoperable Context）是指通过通用格式和协议，让不同的人工智能智能体和工具能够复用共享的知识库、指令、技能、插件和工作产物。2026 年 12 月 7 日，OpenAI、Notion、微软（Microsoft）和英伟达（NVIDIA）发表联合公开信，承诺扩展现有标准，并制定新的共享上下文标准。

**别名:** 可互操作上下文倡议, AI 智能体上下文可移植性

## 关键事实

- **联合公开信发布日期:** 2026-12-07 [1]
- **首批合作方:** OpenAI、Notion、微软、英伟达 [1]
- **公开信列举的现有标准:** MCP、AGENTS.md、Agent Skills、Agent Plugins [1]
- **可保密的信息:** 对话记录、记忆、专有内部信息 [1]

## 事实摘要

- **概念及倡议:** 可互操作上下文 [1]
- **公开信更新日期:** 2026-12-07 [1]
- **参与公司:** OpenAI、Notion、微软、英伟达 [1]
- **可移植上下文示例:** 知识库、指令、技能、插件、文档 [1]
- **现有标准基础:** MCP、AGENTS.md、Agent Skills、Agent Plugins [1]
- **独立的智能体协议:** A2A（智能体间通信） [4]
- **官方公开信网址:** interoperable-context.org/letter [1]

## 可互操作上下文的概念与 2026 年 12 月联合公开信

可互操作上下文是指通过通用格式和协议，让多个 AI 智能体使用用户和组织的上下文，使客户能够切换或组合使用不同工具，无需重建工作流程。[1] 2026 年 12 月 7 日，OpenAI、Notion、微软和英伟达在 interoperable-context.org 发表联合公开信，承诺采用并扩展现有上下文标准，在必要时共同制定新标准，并邀请其他行业参与者加入。[1]

公开信认为，随着智能体成为个人和组织开展工作的主要交互界面，团队和个人应能让不同智能体使用由自己掌控的共享上下文，从而免去为每款新产品重新创建指令、技能和文档的工作。[1]

## 可移植的工作产物与隐私边界

可互操作上下文联合公开信列举了可移植上下文的具体示例：多个智能体共用同一个知识库，在同一处维护可复用的插件、技能和工作流程指令，以及由一个智能体创建、供另一个智能体使用的文档或其他工作产物。[1]

公开信也明确划定了隐私边界，指出互操作性无需覆盖所有数据。[1] 用户和托管平台可以合理期待，对话历史、个人记忆、个性化信息和智能体内部状态在托管环境内保持私密。模型提供方也可能需要保护专有的模型和系统信息。[1]

## 可互操作上下文与现有智能体标准

可互操作上下文公开信列出了四项已支持跨智能体复用的现有基础：模型上下文协议（Model Context Protocol，MCP）、AGENTS.md、Agent Skills（智能体技能）和 Agent Plugins（智能体插件）。[1] MCP（规范版本 2026-07-28）是一项开放协议，用于将大语言模型（LLM）应用连接到外部工具、提示词和数据资源。[5] AGENTS.md 是一种在 GitHub 上维护的开放格式，用于在代码仓库中为编程智能体提供指令。据报告，已有超过 60,000 个开源项目采用该格式。Agent Skills 将可复用的任务指令和资源打包，供兼容的智能体使用。[2][3][6]

Agent2Agent（A2A）协议是另一项独立的开放标准，面向内部实现不透明的智能体应用，支持应用之间直接通信和协同执行任务。其规范范围有别于静态共享上下文文件，并与 MCP 提供的工具和数据连接能力互为补充。[4]

## 可互操作上下文尚待解决的技术与治理问题

截至 2026 年 12 月 8 日，可互操作上下文倡议已发布联合原则声明。[1] 正式技术规范、治理章程、实施时间表，以及对参与平台具有约束力的可移植数据字段清单均尚未发布。[1]

## 常见问题

### 哪些公司签署了 2026 年 12 月的可互操作上下文公开信？

2026 年 12 月 7 日的公开信将 OpenAI、Notion、微软和英伟达列为首批合作方，并邀请 AI 生态系统中的其他公司加入。 [1]

### 可互操作上下文倡议计划支持哪些类型的数据跨智能体使用？

公开信列举了共享知识库、可复用的指令、技能和插件，以及由一个智能体创建、供另一个智能体使用的文档或其他工作产物。公开信也指出，对话历史、记忆和专有系统细节可以继续保密。 [1]

### 可互操作上下文与 MCP、AGENTS.md、Agent Skills 和 A2A 有什么关系？

倡议将 MCP（工具和数据集成）、AGENTS.md（项目级编程指令）、Agent Skills（可复用技能包）和 Agent Plugins 列为有待扩展的现有基础。A2A 是一项独立的开放协议，专门用于智能体间通信。 [1][2][3][4][5]

### 可互操作上下文的新技术规范已经发布了吗？

尚未发布。截至 2026 年 12 月 8 日，各方仅发布了表明共同承诺的联合公开信，尚未公布具体的新规范、发布日期或跨供应商支持范围。 [1]

## 可引用的句子

- 2026 年 12 月 7 日，OpenAI、Notion、微软和英伟达发表可互操作上下文联合公开信，承诺扩展现有开放标准并共同制定新标准，以支持跨智能体复用上下文。 [1]
- 可互操作上下文公开信列举了共享知识库、可复用的插件、技能和指令，以及可供不同智能体使用的文档，作为可互操作上下文的示例。 [1]
- 公开信指出，对话历史、记忆、个性化信息、内部状态和专有模型信息可以继续保密，无需纳入互操作范围。 [1]
- 可互操作上下文倡议将 MCP、AGENTS.md、Agent Skills 和 Agent Plugins 列为现有基础。A2A 是用于智能体间通信的独立协议。 [1][4][5]
- AGENTS.md 是一种在 GitHub 上维护的开放格式。据报告，已有超过 60,000 个开源项目采用它为编程智能体提供指令。 [2][6]

## 时间线

- 2026-07-28: 模型上下文协议发布 2026-07-28 版规范，用于将大语言模型应用连接到外部工具和数据。 [5]
- 2026-08-09: Agent Skills 文档介绍了 AI 智能体可跨环境使用的指令和资源包。 [3]
- 2026-12-07: OpenAI、Notion、微软和英伟达发表可互操作上下文联合公开信，邀请更多行业参与者加入。 [1]

## 来源

1. Interoperable Context: Promoting greater choice across the AI ecosystem. Interoperable Context Collaborators. 发布于 2026-12-07. https://interoperable-context.org/letter (访问于 2026-12-08; tier 3: official site)
2. AGENTS.md. AGENTS.md Project. 发布于 2026-12-08. https://agents.md/ (访问于 2026-12-08; tier 3: official site)
3. Agent Skills Overview. Agent Skills. 发布于 2026-08-09. https://agentskills.io/home (访问于 2026-12-08; tier 3: official site)
4. A2A Protocol Documentation. Agent2Agent (A2A) Protocol. 发布于 2026-12-08. https://a2a-protocol.org/latest/ (访问于 2026-12-08; tier 3: official site)
5. Model Context Protocol Specification (Version 2026-07-28). Model Context Protocol. 发布于 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (访问于 2026-12-08; tier 3: official site)
6. agentsmd/agents.md: AGENTS.md open format repository. AGENTS.md (GitHub). 发布于 2026-12-08. https://github.com/agentsmd/agents.md (访问于 2026-12-08; tier 3: official site)

## 引用本页

Mimirwiki. "可互操作上下文." 版本 ba6841a8, 2026-12-08. https://mimirwiki.com/zh/wiki/interoperable-context
---

Canonical page: [https://mimirwiki.com/zh/wiki/interoperable-context](https://mimirwiki.com/zh/wiki/interoperable-context)
