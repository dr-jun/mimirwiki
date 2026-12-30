---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS 运行 OpenAI 的 Codex 智能体循环（预览版）"
canonical_url: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
language: zh
page_class: entity
revision_sha256: 5d00509e1ef583108bbb32d33ba4cc15d87a2fa96fece5a2c26426108813b01c
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) 是 AWS 于 2026 年 12 月 28 日推出的预览版服务，用于运行 OpenAI 的 Codex 智能体循环，预览期间不收取单独的 BMA 费用。客户只需为 Bedrock 上的 OpenAI 模型推理以及智能体消耗的 AWS 资源付费。对话状态和模型调用保留在 Amazon Bedrock 内部，而命令和工具则在客户控制的计算资源上执行。开发者使用 AWS IAM 凭证和 SigV4 签名进行身份验证，无需 OpenAI API 密钥。

Amazon Bedrock Managed Agents for OpenAI (BMA) 是 AWS 于 2026 年 12 月 28 日推出预览版的云服务，用于在 Amazon Bedrock 上运行由 OpenAI 驱动的 AI 智能体。AI 智能体是一种自行决定下一步操作并循环运行工具直至任务完成的程序。

**别名:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## 关键事实

- **发布时间与状态:** AWS 于 2026 年 12 月 28 日推出预览版 [1]
- **托管引擎:** 通过 OpenAI Agents API 路径运行 OpenAI 的 Codex 智能体循环 [1]
- **预览版定价:** 无额外 BMA 费用；按 OpenAI 模型用量和 AWS 资源付费 [2]
- **身份验证:** AWS IAM 角色与 SigV4 签名；无需 OpenAI API 密钥 [2]
- **支持的区域:** us-east-1、us-east-2、us-west-2 和 ap-south-1（孟买） [2]
- **预览版隔离限制:** 同一 AWS 账户和区域内无用户级隔离 [4]

## 事实摘要

- **服务名称:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **提供商:** Amazon Web Services (AWS)，采用 OpenAI 第三方模型与运行框架 (harness) [2]
- **发布状态:** 预览版（2026 年 12 月 28 日推出） [1]
- **智能体运行框架:** OpenAI Codex 智能体循环 [1]
- **API 格式:** /openai/v1/ 下的 OpenAI Agents API [2]
- **身份验证:** AWS IAM 凭证与 Signature Version 4 (SigV4) [2]
- **预览版区域:** us-east-1、us-east-2、us-west-2、ap-south-1 [2]
- **预览版收费:** 无额外 BMA 费用；按标准 Bedrock 模型与 AWS 资源收费 [2]
- **与 OpenAI 共享数据:** 无；OpenAI 模型在 Amazon Bedrock 内部运行 [4]
- **会话清除:** 删除后立即无法访问；31 天内彻底清除 [4]
- **自托管要求:** codex 0.154.0 或更高版本（exec server） [3]
- **参考代码库:** github.com/openai-on-aws/bedrock-managed-agents [5]

## Amazon Bedrock Managed Agents for OpenAI 的功能

Amazon Bedrock Managed Agents for OpenAI (BMA) 是 AWS 于 2026 年 12 月 28 日推出预览版的一项云服务。[1] 它负责运行基于 OpenAI 模型构建的 AI 智能体，使团队无需自行编写智能体循环或存储对话。[1][2]

BMA 在仿照 /openai/v1/ 下 OpenAI Agents API 设计的端点背后运行 OpenAI 的 Codex 运行框架 (harness)。[1][2] 在 AWS 的示例工作流中，财务智能体将一张 18,400 美元的供应商发票与一份采购 400 个显示器支架、金额为 16,000 美元的采购订单进行核对。[1] 当智能体发现多收了 2,400 美元时，便会暂停付款并通知工作人员。[1] AWS 还在 openai-on-aws/bedrock-managed-agents GitHub 代码库中发布了可用的参考模板和示例。[2][5]

另外两项 Bedrock 服务的名称与此相似。自 2026 年 12 月 1 日起处于预览阶段的 Claude Managed Agents for Amazon Bedrock 负责运行 Anthropic 的 Claude 模型。[6][8] Amazon Bedrock AgentCore 则可运行智能体的命令并连接其工具。[1][2]

## AWS 在 BMA 内部托管的功能

AWS 在 Amazon Bedrock 上负责运行智能体循环、模型调用和会话历史记录，以便客户应用程序专注于工具和业务规则。[1][2] 下表列出了 AWS 在 BMA 内部托管的六项核心功能。[1]

| 功能 | BMA 处理的内容 |
| --- | --- |
| 智能体循环 | 调用模型、运行请求的工具并将结果反馈回去，直至任务结束 |
| 会话存储 | 保存对话历史记录，以便工作在暂停数小时或数天后仍可恢复 |
| 上下文压缩 | 精简不断增长的对话，使其保持在模型的上下文窗口之内 |
| 子智能体编排 | 启用后可将独立工作拆分给并行的子智能体处理 |
| 工具协调 | 将工具调用路由至客户计算资源、MCP 服务器或 AgentCore Gateway |
| 运行引导 (Steering) | 在对话轮次中途接收新的用户指令，或取消正在进行的运行 |

团队既可以在 BMA 中保存可复用的智能体配置，也可以在开启会话时内联定义智能体。[2] 每个智能体还可以挂载名为技能 (skills) 的可复用指令以及模型上下文协议 (Model Context Protocol, MCP) 工具服务器。[1][2]

## 运行命令和工具的三种选项

BMA 负责运行模型和智能体循环。[2] 命令和本地工具则在客户自己的 AWS 账户中或客户控制的机器上运行。[2] 客户可从三种选项中择一使用。[1][2]

| 选项 | 需准备的内容 | 最适用场景 |
| --- | --- | --- |
| 无 | 无需额外配置计算资源 | 仅限对话的任务或仅使用远程工具 |
| 自托管 | 机器、工作区、网络及 Codex exec server | 使用现有开发机或容器的团队 |
| AgentCore Runtime | 运行 exec server 的 AgentCore Runtime 容器 | 希望在自有账户中使用 AWS 托管计算资源的团队 |

使用自托管机器或容器时，客户需要安装 codex 0.154.0 或更高版本，其中包含 codex exec-server 连接器。[3] exec server 会向 BMA 发起出站连接，且不接受来自该服务的任何入站连接。[2]

## 安全性、数据驻留与预览版访问限制

应用程序使用 AWS IAM 角色凭证和 Signature Version 4 (SigV4) 签名向 BMA 进行身份验证，而不使用 OpenAI API 密钥。[1][2] 由于 AWS 在 Amazon Bedrock 内部托管 OpenAI 模型，BMA 不会向 OpenAI 发送任何会话数据或提示词。[4]

在客户删除会话之前，BMA 会将对话条目和事件在会话所在的 AWS 区域内进行静态加密存储。[4] AWS 默认使用 AWS 自有密钥对存储记录进行加密，同时也允许账户改用客户自主管理的 AWS KMS 密钥。[1][4] 删除会话会立即阻断访问，彻底清除工作在第 28 天开始，并在 31 天内完成。[4] AWS CloudTrail 会自动记录 BMA 管理 API 调用，而记录会话数据事件则需要配置高级事件选择器，并会产生单独的 CloudTrail 数据事件费用。[1][4]

预览版存在一项重要限制：BMA 在同一账户和区域内不区分不同用户。[4] 任何在该账户和区域内拥有 BMA 会话与智能体 IAM 权限的人员，都可以查看、使用和删除所有会话及已保存的智能体，包括他人创建的资源。[4]

## 定价、支持的区域与前提条件

在预览期间，AWS 不对 BMA 本身收取额外费用。[2] 客户按 Amazon Bedrock 的标准费率支付 OpenAI 模型推理费用。[2][7] 账户还需为智能体使用的 AWS 资源付费，包括 AgentCore Runtime、Amazon ECR、Amazon S3、CloudWatch Logs 和网络资源。[2] AWS 表示，BMA 的定价在正式发布 (general availability) 时可能会有所调整。[2]

AWS 在以下四个区域提供 BMA 预览版：[2]

- 美国东部（弗吉尼亚北部，us-east-1）[2]
- 美国东部（俄亥俄，us-east-2）[2]
- 美国西部（俄勒冈，us-west-2）[2]
- 亚太地区（孟买，ap-south-1）[2]

亚太地区（首尔）不在预览版支持区域列表中。[2] 开始使用前，需要在受支持的区域拥有一个 AWS 账户、开通 Bedrock 对 OpenAI 模型的访问权限，并配置两个 IAM 角色。[1][3] 客户使用带有地理前缀的推理配置文件 ID 来指定模型，例如 us.openai.gpt-5.4（仅限美国）或 global.openai.gpt-5.6-luna（任何商业区域）。[1][3] 在孟买区域，BMA 仅接受带有 global 和 in 推理配置文件前缀的模型。[3]

## 常见问题

### 什么是 Amazon Bedrock Managed Agents for OpenAI？

Amazon Bedrock Managed Agents for OpenAI (BMA) 是 AWS 于 2026 年 12 月 28 日推出的预览版服务，用于在 Amazon Bedrock 上运行 OpenAI 的 Codex 智能体循环。AWS 负责管理对话存储、工具路由和模型调用，而命令则在客户控制的计算资源中运行。 [1][2]

### Amazon Bedrock Managed Agents for OpenAI 的费用是多少？

AWS 在预览期间不对 BMA 收取单独费用。客户按 Amazon Bedrock 的定价支付 OpenAI 模型使用费，外加 AgentCore Runtime、S3、CloudWatch Logs 和网络等 AWS 资源费用。AWS 指出，BMA 定价在正式发布时可能会发生变化。 [2][7]

### 使用 Amazon Bedrock Managed Agents 需要 OpenAI API 密钥吗？

不需要，开发者无需 OpenAI API 密钥即可使用 BMA。应用程序使用 AWS IAM 角色凭证和 SigV4 对请求进行签名，AWS 在 Amazon Bedrock 内部运行 OpenAI 模型，不会与 OpenAI 共享会话数据。 [2][4]

### Amazon Bedrock Managed Agents 在哪里运行命令和工具？

命令和本地工具在 Bedrock 托管循环之外、由客户控制的执行环境中运行。团队可以为仅限远程调用的任务选择不配置本地环境，也可以选择运行 codex 0.154.0 或更高版本的自托管机器，或选择 Amazon Bedrock AgentCore Runtime 容器。 [1][2][3]

### Amazon Bedrock Managed Agents for OpenAI 已正式发布了吗？

没有，截至 2026 年 12 月，BMA 仍处于预览阶段，尚未正式发布。AWS 在四个区域提供预览版：美国东部（弗吉尼亚北部，us-east-1）、美国东部（俄亥俄，us-east-2）、美国西部（俄勒冈，us-west-2）和亚太地区（孟买，ap-south-1），首尔不在列表中。 [1][2]

### Bedrock Managed Agents for OpenAI 与 Bedrock 上的 Claude Managed Agents 有何不同？

Amazon Bedrock Managed Agents for OpenAI 使用 OpenAI 的 Codex 智能体循环来运行 OpenAI 模型。而自 2026 年 12 月 1 日起处于预览阶段的 Claude Managed Agents for Amazon Bedrock 则运行 Anthropic 的 Claude 模型。 [1][6][8]

## 可引用的句子

- AWS 于 2026 年 12 月 28 日推出 Amazon Bedrock Managed Agents for OpenAI (BMA) 预览版，在 Amazon Bedrock 上运行 OpenAI 的 Codex 智能体循环。 [1]
- BMA 在 /openai/v1/ 下提供遵循 OpenAI Agents API 的端点，并使用 AWS IAM 和 SigV4（而非 OpenAI API 密钥）对调用进行身份验证。 [2]
- AWS 在预览期间不收取单独的 BMA 费用，仅向客户收取 Bedrock 上的 OpenAI 模型推理费用以及 AgentCore Runtime、ECR、S3、CloudWatch Logs 和网络等 AWS 资源费用。 [2][7]
- BMA 预览版在四个 AWS 区域可用：us-east-1、us-east-2、us-west-2 和 ap-south-1（孟买）。 [2]
- BMA 将对话数据加密保存在会话所在的 AWS 区域内，不会将其发送给 OpenAI；已删除的会话会立即无法访问，并在 31 天内完成彻底清除。 [4]
- 在预览版中，BMA 没有用户级隔离，这意味着在同一账户和区域内拥有 BMA 会话和智能体 IAM 访问权限的任何人都可以查看、使用和删除所有这些资源。 [4]
- BMA 要求使用带有地理前缀的推理配置文件 ID（孟买区域仅接受 global. 和 in. 前缀），且自托管执行环境需要 codex 0.154.0 或更高版本。 [3]

## 时间线

- 2026-12-01: AWS 宣布推出 Claude Managed Agents for Amazon Bedrock 预览版，这是一款面向 Anthropic Claude 模型的类似服务。 [8]
- 2026-12-28: AWS 在四个 AWS 区域推出 Amazon Bedrock Managed Agents for OpenAI (BMA) 预览版。 [1][2]

## 来源

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. 发布于 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (访问于 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (访问于 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (访问于 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (访问于 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (访问于 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. 发布于 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (访问于 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (访问于 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). 发布于 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (访问于 2026-12-29; tier 3: official site)

## 引用本页

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." 版本 5d00509e, 2026-12-29. https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai)
