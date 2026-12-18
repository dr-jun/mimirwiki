---
title: "Claude Managed Agents for Amazon Bedrock"
subtitle: "Amazon Bedrock 的公开预览服务，负责管理 Claude 智能体的执行循环和会话，并在客户账户中运行工具"
canonical_url: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
language: zh
page_class: entity
revision_sha256: 05e31071bb27dee6d9bd0f38bfc375d814534d1f9f19c3a181764ad5e14c7df4
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock)

# Claude Managed Agents for Amazon Bedrock

> AWS 于 2026 年 12 月 1 日宣布该服务进入公开预览，并于 12 月 11 日发布技术详解。该服务覆盖北美、南美、欧洲和亚太地区的 14 个 AWS 区域，提供针对 Claude 优化的智能体运行框架和会话生命周期管理。Amazon Bedrock 负责协调对话轮次、重试、记忆存储和事件流。Bash 和文件操作等内置工具在客户 AWS 账户中的工具运行器内执行，运行器可部署在 AgentCore Runtime 上，也可由客户自行托管，并使用 IAM 角色、Amazon S3 和 AgentCore Gateway。

Claude Managed Agents for Amazon Bedrock 是亚马逊云科技（Amazon Web Services，AWS）与 Anthropic 推出的公开预览服务。该服务在 Amazon Bedrock 中管理基于 Claude 的自主智能体的执行循环、会话、事件和模型调用，并在客户控制的工具运行器中执行内置工具。

**别名:** Claude Managed Agents on Bedrock, Bedrock Claude Managed Agents

## 关键事实

- **服务提供方:** 亚马逊云科技（AWS）与 Anthropic [1]
- **预览上线日期:** 2026 年 12 月 1 日（公开预览） [1]
- **支持区域:** 横跨四大洲的 14 个 AWS 区域 (截至 2026-12-12) [5]
- **工具执行环境:** AgentCore Runtime 或自行托管的工具运行器 [7]
- **发布阶段:** 公开预览（正式可用日期尚未公布） (截至 2026-12-12) [5]

## 事实摘要

- **服务名称:** Claude Managed Agents for Amazon Bedrock [1]
- **平台:** Amazon Bedrock（AWS） [1]
- **模型合作伙伴:** Anthropic（Claude） [3]
- **预览公布日期:** 2026 年 12 月 1 日 [1]
- **区域覆盖:** 14 个 AWS 区域（预览阶段） [5]
- **会话状态:** 空闲（idle）、运行中（running）、已终止（terminated） [6]

## 架构与执行模式

AWS 于 2026 年 12 月 1 日宣布 Claude Managed Agents for Amazon Bedrock 进入公开预览。随后，Anthropic 于 12 月 2 日发布产品概述，AWS 于 12 月 11 日发布介绍技术架构的博客文章。[1][2][3] 该服务提供可组合的 API 和专为 Claude 模型优化的智能体运行框架，在 AWS 基础设施内管理工具调用、上下文处理、重试、协调智能体对子智能体的调用，以及持久化记忆存储。[3][4][5]

在 Bedrock 部署模式下，Amazon Bedrock 负责运行智能体执行循环和调用模型，Bash 和文件操作等内置工具则在客户自己的 AWS 账户内通过工具运行器执行。[7] 客户可以在 Amazon Bedrock AgentCore Runtime 上为每个会话部署一个工具运行器容器，使用名为 cma-tool-runner 的 Amazon ECR 存储库，也可以接入在自有设备上托管的工具运行器。[5][7] 所需的 IAM 资源包括 ClaudeManagedAgentsSessionRole、CmaToolRunnerRuntimeRole（或 CmaSelfHostedToolRunnerRole），以及 ClaudeManagedAgentsCaller 策略。[7]

## 会话、事件与可用区域

每个会话对应与一个智能体的一次对话，并跨对话轮次保留状态，直至会话被归档或删除。[6] 会话有三种状态：idle（空闲，等待用户输入、工具调用获批或自定义工具返回结果）、running（运行中，正在执行一轮对话或运行内置工具）和 terminated（已终止，因归档或故障而结束，不再接收后续事件）。[6] 一轮对话结束时，session.status_idle 事件通过 stop_reason.type 报告停止原因，取值为 end_turn、requires_action 或 retries_exhausted。模型拒绝执行的情况会记录在 stop_details 中。[6]

公开预览期间，Claude Managed Agents for Amazon Bedrock 在 14 个 AWS 区域可用：美国东部（弗吉尼亚北部）、美国东部（俄亥俄州）、美国西部（俄勒冈州）、加拿大（中部）、南美洲（圣保罗）、欧洲（法兰克福）、欧洲（爱尔兰）、欧洲（伦敦）、欧洲（斯德哥尔摩）、亚太地区（孟买）、亚太地区（首尔）、亚太地区（新加坡）、亚太地区（悉尼）和亚太地区（东京）。[5]

## 预览阶段的限制与待确认事项

AWS 文档列出了该服务在预览阶段相较于 Anthropic 独立 API 的若干限制。[5] 必须通过 Amazon Bedrock 推理配置文件 ID（例如 us.anthropic.claude-sonnet-5-5）指定模型。仅提供 Claude 模型名称的请求会被拒绝，且无法直接设置 inference_geo。[5] 内置的 web_fetch 和 web_search 工具不可用，网页搜索需经由 AgentCore Gateway。MCP 服务器也必须通过 AgentCore Gateway 接入。服务未提供 environments API、Anthropic skills API、files API 或 vaults API。客户可在运行时挂载 Amazon S3 文件夹或文件，并从 AWS Secrets Manager 获取短期凭证。[5]

项目内的用户访问控制依赖项目级 IAM 权限，服务没有额外的内置用户级隔离。基于 JWT 或代表最终用户（on-behalf-of）的身份机制仅在私有预览中提供。[5] 截至 2026 年 12 月 12 日，正式可用（GA）日期、预览结束后的定价或服务等级协议（SLA）变更，以及独立的生产规模基准测试结果均尚未确认。[1][5]

## 账户配置前提与 IAM 角色

AWS 提供控制台配置流程和 AWS CloudFormation 模板，用于在客户账户中创建所需的 IAM 资源并配置运行环境。[7] 托管工具执行使用 ClaudeManagedAgentsSessionRole（由服务代入，作为智能体的 execution_identity）、供 AgentCore 容器使用的 CmaToolRunnerRuntimeRole、名为 cma-tool-runner 的 Amazon ECR 存储库、名为 cma_tool_runner 的 AgentCore Runtime，以及 ClaudeManagedAgentsCaller 策略。[7]

如果客户只在自有设备上运行工具，可省去 ECR 存储库和 AgentCore Runtime，改为配置 CmaSelfHostedToolRunnerRole，同时保留会话角色和调用方策略。调用方策略显式拒绝 bedrock:CreateAnthropicSessionConnection 操作，因此应用调用方无法直接接入工具运行器。[7]

## 常见问题

### Claude Managed Agents for Amazon Bedrock 管理哪些功能？

Amazon Bedrock 管理针对 Claude 优化的智能体执行循环、会话、事件、重试、记忆存储和模型调用。Bash 和文件操作等内置工具通过客户 AWS 账户内或客户自行托管的设备上的工具运行器执行。 [3][4][7]

### 哪些 AWS 区域支持公开预览？

公开预览覆盖 14 个 AWS 区域：弗吉尼亚北部、俄亥俄州、俄勒冈州、加拿大（中部）、圣保罗、法兰克福、爱尔兰、伦敦、斯德哥尔摩、孟买、首尔、新加坡、悉尼和东京。 [5]

### 与 Anthropic 的独立 API 相比，预览阶段有哪些主要限制？

必须使用 Bedrock 推理配置文件 ID 指定模型。内置的 web_fetch 和 web_search 不可用，网页搜索可通过 AgentCore Gateway 进行。MCP 服务器须通过 AgentCore Gateway 接入。文件和凭证分别使用 Amazon S3 和 AWS Secrets Manager，取代 Anthropic 的 files API 和 vaults API。 [5]

### 会话如何报告执行状态？

会话在 idle（空闲）、running（运行中）和 terminated（已终止）三种状态之间转换。一轮对话停止时，session.status_idle 事件通过 stop_reason.type 报告停止原因，取值为 end_turn、requires_action 或 retries_exhausted。 [6]

## 可引用的句子

- AWS 于 2026 年 12 月 1 日宣布 Claude Managed Agents for Amazon Bedrock 进入公开预览，并于 2026 年 12 月 11 日发布技术架构详解。 [1][2][3]
- 公开预览覆盖北美、南美、欧洲和亚太地区的 14 个 AWS 区域，包括亚太地区（首尔）。 [5]
- Amazon Bedrock 负责智能体执行循环和模型调用。内置工具通过由客户控制的工具运行器执行，运行器部署在客户 AWS 账户内的 AgentCore Runtime 或客户自行托管的设备上，并使用 IAM 角色。 [4][5][7]
- 预览阶段要求使用 Bedrock 推理配置文件 ID，MCP 连接和网页搜索均经由 AgentCore Gateway，使用 Amazon S3 和 AWS Secrets Manager 取代 Anthropic 的 files API 和 vaults API，并将基于 JWT 的身份机制限定在私有预览中。 [5]

## 时间线

- 2026-12-01: AWS 宣布 Claude Managed Agents for Amazon Bedrock 进入公开预览。 [1]
- 2026-12-02: Anthropic 在介绍 Claude Platform on AWS 的同时，发布 Claude Managed Agents for Amazon Bedrock 的产品概述。 [3]
- 2026-12-11: AWS 在其机器学习博客上发布技术详解，介绍预览版的架构、会话和部署在客户账户中的工具运行器。 [2]

## 来源

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). 发布于 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (访问于 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). 发布于 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (访问于 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). 发布于 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (访问于 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (访问于 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (访问于 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (访问于 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (访问于 2026-12-12; tier 3: official site)

## 引用本页

Mimirwiki. "Claude Managed Agents for Amazon Bedrock." 版本 05e31071, 2026-12-12. https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock)
