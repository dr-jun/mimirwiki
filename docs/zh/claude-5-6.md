---
title: "Claude Opus 5.6 与 Claude Sonnet 5.6"
subtitle: "Anthropic 发布的旗舰级与中端语言模型，API 词元定价维持不变"
canonical_url: https://mimirwiki.com/zh/wiki/claude-5-6
language: zh
page_class: entity
revision_sha256: 09deaffc7786d9ab1b974523a68f830fe1a3fe838b11db5ddaac989391ebefd2
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

> Opus 5.6 与 Sonnet 5.6 于 2026 年 12 月 21 日在 Anthropic 各平台、Claude Duet 及 AWS Bedrock 上线，支持 100 万词元上下文窗口，并采用统一费率计费（每百万词元分别为 4 美元/20 美元与 2 美元/10 美元；通过 Batch API 可享五折优惠）。两款模型均采用结构化输出 v2（Structured Outputs v2），不再保证严格匹配模式（schema），并在匹配失败时使用停止原因 `schema_enforcement_failed`（Claude API 返回 HTTP 200；Bedrock 目前返回 400 错误）。此外，Opus 5.6 须执行为期 30 天的“受管模型”（Covered Model）数据保留政策。

Claude Opus 5.6 与 Claude Sonnet 5.6 是 Anthropic 于 2026 年 12 月 21 日发布的旗舰级和中端大语言模型。两款模型沿用了上一代 5.5 系列的标准 API 定价（每百万词元分别为 4 美元/20 美元与 2 美元/10 美元），同时扩展了编程、科学及空间推理能力，并引入了结构化输出 v2（Structured Outputs v2）。

**别名:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6, 结构化输出 v2 (Structured Outputs v2)

## 关键事实

- **发布日期:** 2026 年 12 月 21 日 (截至 2026-12-21) [1]
- **Opus 5.6 API 价格:** 每百万词元 4 美元（输入）/ 20 美元（输出） [3]
- **Sonnet 5.6 API 价格:** 每百万词元 2 美元（输入）/ 10 美元（输出） [3]
- **结构化输出 v2:** schema_enforcement_failed（API 返回 200 / Bedrock 返回 400） (截至 2026-12-21) [9]
- **AAII v5.1（AI Times）:** Opus 5.6：65 分（第 1 名）/ Sonnet 5.6：59 分 (截至 2026-12-22) [7]

## 事实摘要

- **模型:** Claude Opus 5.6 与 Claude Sonnet 5.6 [1]
- **开发商:** Anthropic [1]
- **发布日期:** 2026 年 12 月 21 日 [1]
- **AWS Bedrock ID:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Opus 5.6 快速模式:** 每百万词元 8 美元 / 40 美元（最高提速 2.5 倍，GCP） [1]
- **Batch API 折扣:** 输入与输出词元均享五折（50% off） [3]
- **结构化输出 v2:** 不保证模式匹配；schema_enforcement_failed [9]
- **Opus 5.6 数据保留:** 30 天受管模型（Covered Model）安全保留 [6]
- **免费版默认模型:** claude.ai 上的 Claude Sonnet 5.6 [1]

## Claude Opus 5.6 与 Claude Sonnet 5.6 概述及发布

2026 年 12 月 21 日，Anthropic 在 claude.ai、Claude Platform API、**Claude Duet** 以及亚马逊云科技（AWS）Bedrock（模型 ID 为 `global.anthropic.claude-opus-5-6` 和 `global.anthropic.claude-sonnet-5-6`）上同步发布了旗舰级模型 **Claude Opus 5.6** 与中端模型 **Claude Sonnet 5.6**。[1][2] Anthropic 将 **Sonnet 5.6** 设为 claude.ai **免费版（Free plan）**的新默认模型，并推出了全新的工件（Artifact）类型 **Claude 3D Builds**，利用增强的空间推理能力，通过自然语言提示词创建并优化 3D 模型。[1][7]

在发布新模型的同时，Anthropic 宣布了一项节日促销活动：自 2026 年 12 月 21 日起至 2027 年 1 月 3 日太平洋时间下午 4 点止，符合条件的 Pro、Max、Ultra、Team 以及按席位计费的 Enterprise 订阅计划（限太平洋时间 12 月 21 日上午 10 点前创建的账户）可享受最高翻倍的使用额度上限，此外还可在 12 月 24 日前兑换一次免费的使用额度重置。[1]

## Claude 5.6 定价、数据保留与 API 变更

标准 API 词元价格与 5.5 代保持一致，且适用于完整的 **100 万词元上下文窗口**（超过 20 万词元的部分仍按相同的单词元费率计费）。[3][7] **Claude Opus 5.6** 的定价为**每百万输入词元 4 美元**、**每百万输出词元 20 美元**；**Claude Sonnet 5.6** 的定价为**每百万输入词元 2 美元**、**每百万输出词元 10 美元**。[3] 异步批处理接口 **Batch API** 对输入和输出词元均提供**五折（50%）优惠**。[3] Opus 5.6 还提供可选的**快速模式（fast mode）**，运行速度最高可提升至 2.5 倍，价格为**每百万词元 8 美元（输入）/ 40 美元（输出）**（首发时已在 Google Cloud 上线，随后将登陆原生 Claude Platform；该模式与 Batch API 不兼容）。[1][3]

多项迁移细节会影响升级至 Claude 5.6 的开发者。Anthropic 针对 `claude-sonnet-5-6` 的**迁移指南**指出：思考（thinking）功能无法禁用；默认推理强度（effort）从 `high` 调整为 `medium`；编辑早期对话轮次默认会返回错误；并且会对早期的思考块执行**保留思考（preserved thinking）**校验。[4][5] 此外，2026 年 12 月 21 日的一条更新日志指出，Opus 5.6 和 Sonnet 5.6 上的**思考摘要（thinking summaries）不再支持流式传输**，每段摘要会在推理结束后一次性完整返回。[4][9] 同时，Anthropic 根据其 2026 年 6 月 9 日发布的安全政策，将 **Claude Opus 5.6** 指定为**受管模型（Covered Model）**，要求在所有平台上对提示词和输出内容执行为期 **30 天的数据保留**（面向消费者的网页端、桌面端及移动端计划此前已执行保留，因此不受影响）。[6]

## Claude 5.6 结构化输出 v2 破坏性变更

2026 年 12 月 21 日，Anthropic 宣布将**结构化输出 v2（Structured Outputs v2）**作为 **Claude Opus 5.6** 和 **Claude Sonnet 5.6** 的一项破坏性变更推出，涵盖 **JSON 输出**与**严格工具调用（`strict: true`）**。[9] 与早期版本不同，API **不再保证**响应内容一定符合所提供的 JSON 模式（JSON schema）；在极少数无法匹配的情况下，响应将以新的停止原因 **`schema_enforcement_failed`** 结束。[9][11]

| 平台或功能 | 模式不匹配时的行为 | 计费与重试说明 |
| --- | --- | --- |
| Claude API（直连） | 返回 **HTTP 200**（非错误状态）；`stop_reason: "schema_enforcement_failed"`，`stop_details: null`；流式传输时通过 `message_delta` 传递；`content` 可能为空或被截断 [11] | 该次响应正常计费；官方 SDK **不会**自动重试 [10][11] |
| Amazon Bedrock | 返回 **400 错误**（“目前如此”），或流式传输以错误终止；JSON 400 错误信息说明“无法完成响应以匹配模式”（流式错误可能省略原因） [9][11] | 需同时处理该停止原因与 400 错误 [9] |
| Batch API 结果 | 结果类型为 **`succeeded`** [11] | 解析前需检查每条结果内部的 `stop_reason` [11] |
| OpenAI SDK 兼容模式 | `finish_reason` 映射为 **`length`** [11] | 与达到词元上限时返回的值相同 [11] |
| 消息线程（Message threads） | 响应可能会保留在线程中 [11] | 需开启不包含该失败消息的新线程 [11] |

Anthropic 的故障排查指南建议开发者：仅在 `stop_reason` 为 `end_turn` 时解析 JSON（选取最后一个 `text` 块），且仅在 `stop_reason` 为 `tool_use` 时运行严格工具；同时需注意，未匹配的严格工具调用及其后续调用会被省略，而此前的调用可能会保留。[11] 遇到 `schema_enforcement_failed` 结果时，开发者应丢弃该响应并在应用层代码中重新发起请求，同时需注意**服务端工具（server tools）可能已经执行，且在重试时可能会再次运行**。[11] 官方 SDK 辅助函数（如 `parse()` 和流式辅助函数）在遇到截断的 JSON 时会抛出 `pydantic.ValidationError`（Python）或 `AnthropicError`（TypeScript），而不会指明该停止原因。[4][10][11] 官方文档还建议：在 `max_tokens` 中预留大约两倍于预期输出的空间（包含思考词元）；将可能缺失的值标记为必填且可为空（在 `anyOf` 中使用 `{"type": "null"}`）；丢弃缺少 `content_block_stop` 的流式工具调用；并调高较短的空闲超时设置，因为流式 `ping` 事件与输出片段之间的间隔**最长可达 30 秒**。[4][10][11]

相比之下，**Claude Mythos Preview 以及版本号为 5.5 或更早的模型**均**不会**返回 `schema_enforcement_failed`。[12] 官方文档指出，这些早期模型可能会更改 `enum`/`const` 的大小写、跳过排在必填属性之前的可选属性、以更小的分块进行流式传输，并接受 OpenAPI 的 `nullable` 等非标准关键字（后续新模型会拒绝此类关键字并报错）。[12]

## Claude 5.6 基准测试与能力表现

在 AI Times 援引的基准测试报告中（参考 Artificial Analysis 智力指数 **AAII v5.1**，采用最高推理强度），**Claude Opus 5.6** 以 **65 分**位居第一，领先于 Claude Fable 5.2（62 分）、GPT-6.3 Astra（61 分）以及 Opus 5.5（55 分）。[7] **Claude Sonnet 5.6** 较 Sonnet 5.5（52 分）提升了 7 分，达到 **59 分**，与 Google Gemini 4 Neon 并列。[7] AI Times 还报道称，Opus 5.6 在 Artificial Analysis 编程智能体指数中排名第一（得分为 60 分，而 Gemini 4 Neon 为 59 分，Opus 5.5 为 58 分），将 **FrontierPhysics** 成绩从 24% 提升至 34%，并将 **AA-Omniscience** 的幻觉率从 50% 降至 31%，但在 AutomationBench 1.5 上落后于 Gemini 4 Neon（63% 对 71%）。[7]

根据 Anthropic 公布的数据表，Opus 5.6 在 Terminal-Bench 4.1 上取得了 **73.0%** 的成绩，在 Terminal-Bench-Science 0.1 上取得了 **79.3%** 的成绩（较此前的 58.7% 大幅提升，并微弱领先于得分为 78.9% 的 GPT-6.3 Astra）。[1][7] Anthropic 指出，在 Claude Code 中，由于默认设置下 Opus 5.6 会将更多工具拉入上下文，其使用成本可能增加约 10%；而处于低推理强度（Low effort）下的 Sonnet 5.6 则在降低成本的同时，表现优于 Sonnet 5.5。[1] AI Times 补充称，在一项 540 页文档的测试中，Sonnet 5.6 找出了 94% 被刻意植入的错误（其前代模型为 65%）。[7]

## Claude 5.6 安全防护机制与待确认事项

基于联合创始人兼负责任扩展官（Responsible Scaling Officer）Sam McCandlish 于 **2026 年 12 月 18 日**发布的政策文章，Anthropic 自 Opus 5.6 起启用了扩展的安全防护机制，拦截**大语言模型（LLM）预训练研究**，同时结合自 Fable 5.2 以来实施的训练调整，防止模型的 LLM 研发能力大幅超越 Opus 5.5。[8] 常规软件工程及非 LLM 机器学习（如推荐系统或反欺诈）不在限制范围内。[8] 发布时，Anthropic 表示涵盖网络安全、受限人工智能研究及密码学领域的防护机制通常会将**特定请求重定向至早期模型**，并承认这些机制较为保守，初期可能会产生误报（false positives）。[1]

截至 2026 年 12 月 24 日，Anthropic 尚未公布 `schema_enforcement_failed` 在实际应用中的触发频率、平均重试成本，也未明确 Amazon Bedrock 目前返回 400 错误的行为日后是否会调整为与 Claude API 的停止原因一致（更新日志中注明“目前如此”）。[9][11] 此外，LLM 预训练拦截机制的实际误报率，以及快速模式在原生 Claude Platform 上的确切上线日期仍有待确认。[1][8]

## 常见问题

### Claude Opus 5.6 和 Claude Sonnet 5.6 是何时发布的？

Anthropic 于 2026 年 12 月 21 日在 claude.ai、Claude Platform API、Claude Duet 和 AWS Bedrock 上同步发布了这两款模型。 [1][2]

### 在 Claude 5.6 上，结构化输出 v2（Structured Outputs v2）如何处理模式不匹配？

在直连 Claude API 上，极少数不匹配情况会返回 HTTP 200，且 stop_reason 为 "schema_enforcement_failed"（正常计费，SDK 不会自动重试）。在 Amazon Bedrock 上，目前会返回 400 错误或流式错误。早期模型（5.5 及更早版本）不会返回 schema_enforcement_failed。 [9][11][12]

### Claude Opus 5.6 和 Sonnet 5.6 的 API 价格是多少？

标准定价与 5.5 系列一致：在完整的 100 万词元上下文窗口内，Opus 5.6 为每百万输入词元 4 美元、每百万输出词元 20 美元；Sonnet 5.6 为每百万输入词元 2 美元、每百万输出词元 10 美元。Batch API 对输入和输出词元均提供五折优惠。 [3]

### 现在 claude.ai 免费版（Free plan）的默认模型是什么？

Claude Sonnet 5.6 是目前 claude.ai 免费版的新默认模型。 [1]

### Claude Opus 5.6 在 API 上是否需要保留数据 30 天？

是的。Anthropic 根据其 2026 年 6 月 9 日的安全政策将 Claude Opus 5.6 指定为受管模型（Covered Model），要求在提供该模型的所有平台上保留提示词和输出内容 30 天。 [6]

### Opus 5.6 适用哪些人工智能研究安全防护机制？

自 Opus 5.6 起，Anthropic 会拦截大语言模型（LLM）预训练研究，并将涉及网络安全、受限 AI 研究和密码学的特定请求重定向至早期模型。通用编程和非 LLM 机器学习不在限制范围内。 [1][8]

## 可引用的句子

- Anthropic 于 2026 年 12 月 21 日在 Anthropic 各平台、Claude Duet 及 AWS Bedrock 上发布了 Claude Opus 5.6 和 Claude Sonnet 5.6。 [1][2]
- 在完整的 100 万词元上下文窗口内，标准 API 定价为 Opus 5.6 每百万词元 4 美元/20 美元、Sonnet 5.6 每百万词元 2 美元/10 美元，通过 Batch API 可享五折优惠。 [3]
- Claude Opus 5.6 和 Sonnet 5.6 上的结构化输出 v2（Structured Outputs v2）不再保证模式匹配；直连 Claude API 会返回带有 stop_reason schema_enforcement_failed 的 HTTP 200（正常计费，SDK 不自动重试），而 Amazon Bedrock 目前返回 400 错误。 [9][11]
- 根据 Claude 官方故障排查文档，针对 schema_enforcement_failed 的 Batch API 结果其结果类型为 succeeded，且服务端工具在重试前可能已经执行。 [11]
- Claude Mythos Preview 以及版本号为 5.5 或更早的模型不会返回 schema_enforcement_failed 停止原因。 [12]
- Opus 5.6 快速模式在 Google Cloud 上的运行速度最高可提升至 2.5 倍，价格为每百万输入词元 8 美元、每百万输出词元 40 美元。 [1]
- 据 AI Times 援引 AAII v5.1 数据，Opus 5.6 以 65 分位列第一，Sonnet 5.6 得分为 59 分，与 Gemini 4 Neon 并列。 [7]
- Claude Opus 5.6 被指定为受管模型（Covered Model），在所有平台上均须对提示词和输出内容执行为期 30 天的安全数据保留。 [6]

## 时间线

- 2026-06-09: Anthropic 针对受管模型（Covered Models）的 30 天数据保留政策正式生效。 [6]
- 2026-12-18: Anthropic 宣布自下一代 Opus 模型起启用扩展的安全防护机制，拦截 LLM 预训练研究。 [8]
- 2026-12-21: Claude Opus 5.6 与 Claude Sonnet 5.6 正式发布，同步上线结构化输出 v2（schema_enforcement_failed）以及非流式思考摘要。 [1][2][9]
- 2027-01-03: Anthropic 节日双倍使用额度上限促销活动按计划结束（太平洋时间下午 4 点）。 [1]

## 来源

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 发布于 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (访问于 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. 发布于 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (访问于 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (访问于 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (访问于 2026-12-24; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (访问于 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (访问于 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). 发布于 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (访问于 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. 发布于 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (访问于 2026-12-22; tier 3: official site)
9. Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 发布于 2026-12-21. https://claude.com/changelog/structured-outputs-v2 (访问于 2026-12-24; tier 3: official site)
10. Structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md (访问于 2026-12-24; tier 3: official site)
11. Troubleshooting structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting.md (访问于 2026-12-24; tier 3: official site)
12. Structured outputs on Claude 5.5 and earlier - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models.md (访问于 2026-12-24; tier 3: official site)

## 引用本页

Mimirwiki. "Claude Opus 5.6 与 Claude Sonnet 5.6." 版本 09deaffc, 2026-12-24. https://mimirwiki.com/zh/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/zh/wiki/claude-5-6](https://mimirwiki.com/zh/wiki/claude-5-6)
