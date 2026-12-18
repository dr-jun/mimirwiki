---
title: "Gemini Decision 2"
subtitle: "Google DeepMind 推出的多模态决策模型，可在单次运行中输出文本、图像、音频、视频和 PDF 的概率及评分规则分数"
canonical_url: https://mimirwiki.com/zh/wiki/gemini-decision-2
language: zh
page_class: entity
revision_sha256: 95418ca4ef0481e71db023c2b4fc86bc79ac592b3e33524b47f4781ad157aa8b
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/zh/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/zh/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/zh/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gemini-decision-2](https://mimirwiki.com/zh/wiki/gemini-decision-2)

# Gemini Decision 2

> Gemini Decision 2 于 2026 年 12 月 15 日作为 Gemini Decision 1（于 2026 年 11 月 11 日推出）的后继版本发布，支持三种问题类型（是/否、多项选择和评分规则打分），定价为每 100 万输入 Token 0.10 美元，且不收取输出 Token 费用。它通过 Google AI Studio 中的 Gemini Decisions API、面向企业的 Gemini（公开预览版）以及 Vercel AI Gateway 等网关提供，并要求开发者在升级时重新校准概率阈值。

Gemini Decision 2 是由 Google DeepMind 发布的一款多模态人工智能决策模型，它针对用户定义的分类或评分问题评估共享输入（文本、图像、音频、视频或 PDF），并在单次运行中返回结构化的概率分数，而不生成自由格式的文本。

**别名:** Google Gemini Decision 2, google/gemini-decision-2

## 关键事实

- **开发者:** Google DeepMind [1]
- **发布日期:** 2026 年 12 月 15 日 (截至 2026-12-17) [1]
- **支持的输入:** 原生文本、图像、音频、视频和 PDF [1]
- **API 定价:** 每 1M 输入 Token 0.10 美元；输出 Token 费用为 0 美元 (截至 2026-12-16) [1]
- **问题类型:** 是/否（布尔值）、多项选择和评分规则打分 [6]

## 事实摘要

- **模型名称:** Gemini Decision 2 [1]
- **开发者:** Google DeepMind [1]
- **发布日期:** 2026 年 12 月 15 日 [1]
- **前代模型:** Gemini Decision 1（2026 年 11 月 11 日） [6]
- **输出类型:** 单次运行的概率和评分规则分数（无散文文本） [6]
- **定价:** 每 1M 输入 Token 0.10 美元；输出 Token 为 0 美元（AI Studio 中提供免费层） [6]
- **可用性:** Google AI Studio、面向企业的 Gemini（预览版）、Vercel AI Gateway [1]

## 单次概率评分与生成式聊天机器人的对比

与逐个 Token 生成回复的对话式聊天机器人不同，Gemini Decision 2 将共享输入（文本、图像、音频、视频或 PDF）与一组固定的用户定义问题结合读取，并在单次运行中为每个选项输出结构化的概率分数 [1][4][6]。Decisions API 支持三种问题格式：二元是/否判断、多项选择路由（`choice`）以及数字评分规则打分（`score`）[4][5][6]。

在 2026 年 12 月 15 日的发布文章中，Google DeepMind 报告称，Gemini Decision 2 在 Artificial Analysis 决策指数上比 Gemini Decision 1 提高了 13 分，同时运行速度更快；并指出自 Decision 1 于 2026 年 11 月 11 日推出以来，已有超过 300 亿次决策通过 Gemini Decisions API 进行了评分 [1][6]。

## 定价模型、平台可用性与阈值重新校准

Gemini Decision 2 保留了 Gemini Decision 1 的定价，即每 100 万输入 Token 0.10 美元，输出 Token 费用为 0 美元（外加 Google AI Studio 中的免费层），无论附加多少问题，每次请求只对共享输入 Token 计费一次；不支持批处理和上下文缓存 [1][6]。

| 集成 / 方面 | 记录的行为 | 来源 |
| --- | --- | --- |
| 谷歌平台 | 在 Google AI Studio 中可用，并通过面向企业版 Gemini / Google Cloud 提供公开预览 | [1][2][3] |
| 第三方网关 | 通过 Vercel AI Gateway (`google/gemini-decision-2`)、OpenRouter、LangChain、LiteLLM、Pydantic AI 等支持 | [5][6] |
| 阈值校准 | Vercel 指出，布尔概率现在跨越完整的 0 到 1 范围，分数置信度反映了预测聚类，因此升级团队必须重新检查现有的阈值 | [5] |

## 独立技术评估说明

上海纽约大学研究 IT 服务部门（Research IT Services）在 2026 年 12 月 16 日的技术审查中强调，Gemini Decision 2 以 123 毫秒的延迟在决策指数上获得了最高分，同时指出其每百万输入 Token 0.10 美元的成本约为在同一基准测试得分中并列的竞争模型的 2.4 倍 [6]。谷歌官方文档和第三方分析均强调，概率校准和决策阈值取决于每个部署环境的容错能力 [4][5]。

## Gemini Decision 2 的范围与未验证要素

本文基于 Google DeepMind 2026 年 12 月 15 日的公告、Google Cloud Gemini Decision 2 及 Decisions API 文档与发行说明、Vercel 12 月 15 日的更新日志以及上海纽约大学 RITS 12 月 16 日的技术分析编写 [1][2][3][4][5][6]。

截至 2026 年 12 月 17 日，高风险生产部署中特定领域的真实错误率、独立的长期基准测试审计，以及第三方 API 网关之间的定价或模态差异仍未得到证实 [5][6]。

## 常见问题

### Gemini Decision 2 与标准 Gemini 聊天机器人有何不同？

与生成逐字文本回复不同，Gemini Decision 2 针对固定的 是/否、多项选择或评分规则问题评估共享输入，并在单次运行中返回概率分数，不收取输出 Token 费用。 [1][6]

### Gemini Decision 2 适用于哪些输入和定价？

它原生支持文本、图像、音频、视频和 PDF 输入，定价为每 100 万输入 Token 0.10 美元，输出 Token 费用为 0 美元（Google AI Studio 中提供免费层）；共享输入 Token 每次请求计费一次。 [1][6]

### 从 Gemini Decision 1 升级时，开发者应该检查什么？

Vercel 的更新日志指出，尽管请求格式保持不变，但布尔概率现在跨越了完整的 0 到 1 范围，并且分数置信度反映了预测聚类，因此应重新检查现有的概率和置信度阈值。 [5]

### Gemini Decision 2 在哪里可用？

它可通过 Google AI Studio 中的 Gemini Decisions API 获取，在面向企业的 Gemini / Google Cloud 上提供公开预览，并通过 Vercel AI Gateway、LangChain 和 OpenRouter 等第三方集成提供。 [1][3][5][6]

## 可引用的句子

- 2026 年 12 月 15 日，Google DeepMind 发布了 Gemini Decision 2，这是一个支持原生文本、图像、音频、视频和 PDF 输入的多模态决策模型。 [1][2]
- Gemini Decision 2 在单次运行中针对固定的 是/否、多项选择或评分规则打分问题评估共享输入，定价为每 100 万输入 Token 0.10 美元，输出 Token 费用为 0 美元。 [1][4][6]
- Google DeepMind 报告称，在 Artificial Analysis 决策指数上比 Gemini Decision 1 提高了 13 分，并指出自 2026 年 11 月 11 日 Decisions API 推出以来，已有超过 300 亿次决策进行了评分。 [1][6]
- Vercel 于 2026 年 12 月 15 日将 google/gemini-decision-2 添加到 AI Gateway，并建议开发者在从 Decision 1 迁移时重新检查现有的概率和置信度阈值。 [5]
- 截至 2026 年 12 月 17 日，跨专业领域的生产错误率以及跨第三方部署网关的独立验证仍未得到证实。 [5][6]

## 时间线

- 2026-11-11: 谷歌推出带有 Gemini Decision 1 的 Gemini Decisions API。 [6]
- 2026-12-15: Google DeepMind 在 Google AI Studio 和面向企业的 Gemini（公开预览版）中发布了 Gemini Decision 2，并同时在 Vercel AI Gateway 上线。 [1][3][5]

## 来源

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). 发布于 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (访问于 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (访问于 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. 发布于 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (访问于 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (访问于 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. 发布于 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (访问于 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. 发布于 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (访问于 2026-12-17; tier 2: academic or news)

## 引用本页

Mimirwiki. "Gemini Decision 2." 版本 95418ca4, 2026-12-17. https://mimirwiki.com/zh/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/zh/wiki/gemini-decision-2](https://mimirwiki.com/zh/wiki/gemini-decision-2)
