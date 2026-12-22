---
title: "Claude Opus 5.6 与 Claude Sonnet 5.6"
subtitle: "Anthropic 的旗舰与中端大语言模型，以不变的 API token 价格发布"
canonical_url: https://mimirwiki.com/zh/wiki/claude-5-6
language: zh
page_class: entity
revision_sha256: d97141882d2c2393594aa72b741dff3d0abd465ca1df7297f4a1eb2336e5303e
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/claude-5-6.md
  txt: https://mimirwiki.com/zh/wiki/claude-5-6.txt
  json: https://mimirwiki.com/zh/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/zh/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/zh/wiki/claude-5-6](https://mimirwiki.com/zh/wiki/claude-5-6)

# Claude Opus 5.6 与 Claude Sonnet 5.6

> Opus 5.6 和 Sonnet 5.6 于 2026 年 12 月 21 日在 Anthropic 各平台、Claude Duet 和 AWS Bedrock 上线，提供 100 万 token 上下文窗口，标准单价不变（每百万 token 为 4 美元/20 美元和 2 美元/10 美元；通过 Batch API 可享五折）。Sonnet 5.6 成为 claude.ai 免费套餐的默认模型。两者均强制启用保留思考（preserved thinking）；Opus 5.6 属于 30 天 Covered Model 数据留存范围；网络安全、密码学和 LLM 预训练研究相关的保守型请求重定向防护措施也已生效。

Claude Opus 5.6 和 Claude Sonnet 5.6 是 Anthropic 的旗舰与中端大语言模型，于 2026 年 12 月 21 日发布。它们沿用上一代 5.5 的标准 API 定价（每百万 token 输入/输出分别为 4 美元/20 美元和 2 美元/10 美元），同时扩展了编程、科学研究、空间推理和安全防护能力。

**别名:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## 关键事实

- **发布日期:** 2026 年 12 月 21 日 (截至 2026-12-21) [1]
- **Opus 5.6 API 价格:** 输入 4 美元 / 输出 20 美元（每百万 token） [3]
- **Sonnet 5.6 API 价格:** 输入 2 美元 / 输出 10 美元（每百万 token） [3]
- **AAII v5.1（AI Times）:** Opus 5.6：65 分（第 1）/ Sonnet 5.6：59 分 (截至 2026-12-22) [7]
- **上下文窗口:** 100 万 token，按标准价格计费 [3]

## 事实摘要

- **模型:** Claude Opus 5.6 与 Claude Sonnet 5.6 [1]
- **开发者:** Anthropic [1]
- **发布日期:** 2026 年 12 月 21 日 [1]
- **AWS Bedrock ID:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Opus 5.6 快速模式:** 每百万 token 8 美元 / 40 美元（速度最高提升 2.5 倍，GCP） [1]
- **Batch API 折扣:** 输入和输出 token 均五折 [3]
- **Opus 5.6 数据留存:** 30 天 Covered Model 安全留存 [6]
- **免费套餐默认模型:** claude.ai 上的 Claude Sonnet 5.6 [1]

## Claude Opus 5.6 与 Claude Sonnet 5.6 概述及发布

2026 年 12 月 21 日，Anthropic 同步发布了 **Claude Opus 5.6**（旗舰）和 **Claude Sonnet 5.6**（中端），覆盖 claude.ai、Claude Platform API、**Claude Duet** 以及亚马逊网络服务（AWS）Bedrock（`global.anthropic.claude-opus-5-6` 和 `global.anthropic.claude-sonnet-5-6`）。[1][2] Anthropic 将 **Sonnet 5.6** 设为 claude.ai **免费套餐**的新默认模型，并推出了 **Claude 3D Builds**，这是一种新的 artifact 类型，利用改进的空间推理能力，根据自然语言提示创建和修改 3D 模型。[1][7]

发布的同时，Anthropic 还宣布了一项节日促销：2026 年 12 月 21 日至 2027 年 1 月 3 日太平洋时间下午 4 点（适用于 12 月 21 日太平洋时间上午 10 点前创建的账户），符合条件的 Pro、Max、Ultra、Team 以及按席位计费的 Enterprise 套餐可享受最高两倍的使用额度；此外还提供一次性免费用量重置，可在 12 月 24 日前兑换。[1]

## Claude 5.6 定价、数据留存与 API 变更

标准 API token 价格与 5.5 代保持不变，包括完整的 **100 万 token 上下文窗口**（超过 20 万 token 的部分按相同单价计费）。[3][7] **Claude Opus 5.6** 的价格为每百万输入 token **4 美元**、每百万输出 token **20 美元**，**Claude Sonnet 5.6** 为每百万输入 token **2 美元**、输出 token **10 美元**。[3] 异步 **Batch API** 对输入和输出 token 均提供 **50% 折扣**。[3] Opus 5.6 的可选**快速模式**速度最高提升 2.5 倍，价格为每百万输入 token **8 美元**、输出 token **40 美元**（发布时在 Google Cloud 上可用，即将登陆 Anthropic 原生 Claude Platform；与 Batch API 不兼容）。[1][3]

有两项技术迁移细节会影响开发者。第一，Anthropic 针对 `claude-sonnet-5-6` 的**迁移指南**指出：思考功能无法关闭，默认 effort 从 `high` 变为 `medium`，默认情况下编辑较早的对话轮次会返回错误，并会检查较早思考块的**保留思考（preserved thinking）**。[4][5] 第二，Anthropic 根据其 2026 年 6 月 9 日的安全政策，将 **Claude Opus 5.6** 指定为 **Covered Model**（受覆盖模型），要求所有平台对提示词和输出保留 **30 天**（消费者网页、桌面和移动端套餐原本就有留存，不受影响）。[6]

## Claude 5.6 基准测试与能力

据 AI Times 引用 Artificial Analysis Intelligence Index（**AAII v5.1**，最大推理强度）的基准报告，**Claude Opus 5.6** 以 **65 分**排名第一，领先于 Claude Fable 5.2（62 分）、GPT-6.3 Astra（61 分）和 Opus 5.5（55 分）。[7] **Claude Sonnet 5.6** 较 Sonnet 5.5（52 分）提升 7 分，达到 **59 分**，与 Google Gemini 4 Neon 并列。[7] AI Times 还报道，Opus 5.6 在 Artificial Analysis 编程智能体指数上居首（60 分，Gemini 4 Neon 为 59 分，Opus 5.5 为 58 分），将 **FrontierPhysics** 从 24% 提升至 34%，并将 **AA-Omniscience** 的幻觉率从 50% 降至 31%；但在 AutomationBench 1.5 上落后于 Gemini 4 Neon（63% 对 71%）。[7]

在 Anthropic 公布的表格中，Opus 5.6 在 Terminal-Bench 4.1 上得分 **73.0%**，在 Terminal-Bench-Science 0.1 上得分 **79.3%**（从 58.7% 提升，略高于 GPT-6.3 Astra 的 78.9%）。[1][7] Anthropic 指出，在 Claude Code 中，Opus 5.6 默认设置下的成本可能高出约 10%，因为它会将更多工具纳入上下文；而 Sonnet 5.6 在 Low effort 下成本更低，且表现优于 Sonnet 5.5。[1] AI Times 补充道，在一项 540 页文档测试中，Sonnet 5.6 发现了 94% 的人为植入错误（前代产品为 65%）。[7]

## Claude 5.6 安全防护与未经证实的事项

基于联合创始人兼负责任扩展官（Responsible Scaling Officer）Sam McCandlish 于 **2026 年 12 月 18 日**发布的政策文章，Anthropic 从 Opus 5.6 开始，对**大语言模型（LLM）预训练研究**实施扩展的防护措施，并自 Fable 5.2 起进行了训练调整，旨在防止 LLM 研发能力大幅超越 Opus 5.5。[8] 普通软件工程和非 LLM 机器学习（如推荐系统或欺诈防范）不在限制范围内。[8] 发布时，Anthropic 指出，涵盖网络安全、受限 AI 研究和密码学的防护措施通常会将某些请求**重定向至较早的模型**，并承认这些措施较为保守，初期可能出现误判。[1]

截至 2026 年 12 月 22 日，验证时访问 Artificial Analysis 原始发布文章返回 HTTP 404，因此 AAII v5.1 及任务成本对比依赖于 AI Times 引用 Artificial Analysis 的报道。[7] 针对边界性微调或研究任务的 LLM 预训练拦截的实际误判率，以及快速模式在 Anthropic 原生 Claude Platform 上的确切上线日期，目前引用的来源中均未证实。[1][8]

## 常见问题

### Claude Opus 5.6 和 Claude Sonnet 5.6 是什么时候发布的？

Anthropic 于 2026 年 12 月 21 日同步发布了两款模型，覆盖 claude.ai、Claude Platform API、Claude Duet 和 AWS Bedrock。 [1][2]

### Claude Opus 5.6 和 Sonnet 5.6 的 API 价格是多少？

标准价格与 5.5 保持不变：Opus 5.6 每百万输入 token 4 美元、输出 token 20 美元；Sonnet 5.6 在完整的 100 万 token 上下文窗口内，输入 2 美元、输出 10 美元。Batch API 对输入和输出 token 均提供五折优惠。 [3]

### claude.ai 免费套餐现在的默认模型是什么？

Claude Sonnet 5.6 是 claude.ai 免费套餐的新默认模型。 [1]

### Claude Opus 5.6 在 API 上是否需要 30 天数据留存？

需要。Anthropic 根据其 2026 年 6 月 9 日的安全政策，将 Claude Opus 5.6 指定为 Covered Model，要求其提供的每个平台都保留提示词和输出 30 天。 [6]

### Opus 5.6 适用哪些 AI 研究防护措施？

从 Opus 5.6 开始，Anthropic 禁止 LLM 预训练研究，并将网络安全、受限 AI 研究和密码学中的某些请求重定向至较早的模型。通用编程和非 LLM 机器学习不在限制范围内。 [1][8]

## 可引用的句子

- Anthropic 于 2026 年 12 月 21 日在 Anthropic 各平台、Claude Duet 和 AWS Bedrock 上发布了 Claude Opus 5.6 和 Claude Sonnet 5.6。 [1][2]
- 标准 API 定价为：Opus 5.6 每百万 token 4 美元/20 美元，Sonnet 5.6 每百万 token 2 美元/10 美元，适用于完整的 100 万 token 上下文窗口，通过 Batch API 可享五折优惠。 [3]
- Opus 5.6 快速模式在 Google Cloud 上速度最高提升 2.5 倍，价格为每百万输入 token 8 美元、输出 token 40 美元。 [1]
- 据 AI Times 引用 AAII v5.1 的数据，Opus 5.6 得 65 分（第 1），Sonnet 5.6 得 59 分，与 Gemini 4 Neon 并列。 [7]
- Claude Opus 5.6 被指定为 Covered Model，需在所有平台对提示词和输出进行 30 天安全留存。 [6]
- 从 Opus 5.6 开始，Anthropic 实施防护措施，禁止 LLM 预训练研究，并将被标记的网络安全、密码学和 AI 研究请求重定向至较早的模型。 [1][8]

## 时间线

- 2026-06-09: Anthropic 的 Covered Model 30 天数据留存政策生效。 [6]
- 2026-12-18: Anthropic 宣布从下一代 Opus 模型起实施扩展的 LLM 预训练研究拦截防护措施。 [8]
- 2026-12-21: Claude Opus 5.6 和 Claude Sonnet 5.6 在 Anthropic、Claude Duet 和 AWS Bedrock 上线。 [1][2]
- 2027-01-03: Anthropic 节日双倍用量限额促销结束（太平洋时间下午 4 点）。 [1]

## 来源

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 发布于 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (访问于 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. 发布于 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (访问于 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (访问于 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (访问于 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (访问于 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (访问于 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). 发布于 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (访问于 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. 发布于 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (访问于 2026-12-22; tier 3: official site)

## 引用本页

Mimirwiki. "Claude Opus 5.6 与 Claude Sonnet 5.6." 版本 d9714188, 2026-12-22. https://mimirwiki.com/zh/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/zh/wiki/claude-5-6](https://mimirwiki.com/zh/wiki/claude-5-6)
