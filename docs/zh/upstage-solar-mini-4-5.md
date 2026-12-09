---
title: "Upstage Solar Mini 4.5"
subtitle: "Upstage 的混合专家（MoE）语言模型，总参数量 340 亿，激活参数量 30 亿（2026 年 12 月 3 日正式发布）"
canonical_url: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
language: zh
page_class: entity
revision_sha256: a22f155ed8a3b1db95ac5014065e590d35a23b59d004d23300143d37e9347bcb
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

> Canonical page: [https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5)

# Upstage Solar Mini 4.5

> Upstage 于 2026 年 11 月 23 日推出 Solar Mini 4.5 预览版，当时标注的总参数量和激活参数量分别为 350 亿和 30 亿。12 月 3 日发布的正式版规格为总参数量 340 亿、激活参数量 30 亿、上下文窗口 512K（OpenRouter 标为 524K）、最大输出 128K、知识截止日期为 2026 年 8 月，支持英语、韩语和日语。发往 solar-mini-4-5-preview 和 solar-mini-4 的请求会自动转发至 solar-mini-4-5-261203。固定版本 solar-mini-4-260922 在 2026 年 12 月 30 日（韩国标准时间）完全停用前仍可调用。发布促销提供 90% 的折扣，每百万输入和输出词元分别为 0.01 和 0.04 美元，截至 2026 年 12 月 15 日（UTC）。

Upstage Solar Mini 4.5（solar-mini-4-5-261203）是 Upstage 于 2026 年 12 月 3 日正式发布的混合专家（MoE）语言模型，总参数量为 340 亿，激活参数量为 30 亿。

**别名:** Solar Mini 4.5, solar-mini-4-5, solar-mini-4-5-261203, solar-mini-4-5-preview

## 关键事实

- **开发商:** Upstage [1]
- **正式发布日期:** 2026 年 12 月 3 日（11 月 23 日发布预览版） [3]
- **参数量（正式版）:** 混合专家（MoE）模型，总参数量 340 亿，激活参数量 30 亿 [2]
- **上下文窗口与最大输出:** 上下文窗口 512K（OpenRouter 标为 524K），最大输出 128K [2]
- **促销价格:** 输入 0.01 美元，输出 0.04 美元（截至 12 月 15 日，UTC） [1]
- **标准定价:** 输入 0.10 美元，输出 0.40 美元，缓存输入 0.01 美元 [2]

## 事实摘要

- **开发商:** Upstage [1]
- **预览版发布日期:** 2026 年 11 月 23 日 [3]
- **正式版发布日期:** 2026 年 12 月 3 日（solar-mini-4-5-261203） [3]
- **参数量:** 总参数量 340 亿，激活参数量 30 亿（预览版标注总参数量为 350 亿） [2]
- **上下文窗口:** 512K 个词元（OpenRouter 标为 524K） [5]
- **支持语言:** 英语、韩语、日语 [2]
- **知识截止日期:** 2026 年 8 月 [2]

## 从预览版到正式版

Upstage 于 2026 年 11 月 23 日首次以 `solar-mini-4-5-preview` 为标识推出 Solar Mini 4.5。预览资料将其描述为总参数量 350 亿、激活参数量 30 亿的混合专家（MoE）模型。[1][3] 2026 年 12 月 3 日，Upstage 正式发布该模型，版本标识为 `solar-mini-4-5-261203`，别名为 `solar-mini-4-5`。[2][3]

正式版官方文档列出的规格为总参数量 340 亿、每个词元激活 30 亿个参数、上下文窗口 512K 个词元（OpenRouter 标为 524K）、最大输出长度 128K 个词元，知识截止日期为 2026 年 8 月。模型支持英语、韩语和日语。[2][5] Upstage 表示，该模型采用 FP8 精度时可在单张 NVIDIA A100 80GB GPU 上运行。[1]

## API 路由、推理控制与版本停用

正式版发布时，Upstage 将 `solar-mini-4-5-preview` 标记为弃用，并将 `solar-mini-4-5-preview` 和旧版别名 `solar-mini-4` 的请求均自动转发至 `solar-mini-4-5-261203`。[3] 仍需使用旧版快照的客户，可在该版本于 2026 年 12 月 30 日（韩国标准时间）完全停用前，直接调用固定版本标识 `solar-mini-4-260922`。[3] 在聊天和推理 API 中，Upstage 恢复了对 `reasoning_effort='minimal'` 的支持，该设置与 `'none'` 一样可用于关闭扩展推理。Upstage 还在文档中说明了对结构化工具调用的支持。[4][6][7]

## 定价与发布促销

Solar Mini 4.5 的标准定价为每百万输入词元 0.10 美元、每百万输出词元 0.40 美元、每百万缓存输入词元 0.01 美元。[2] 为配合正式发布，Upstage 和 OpenRouter 提供 90% 的促销折扣，截至 2026 年 12 月 15 日（UTC）。促销期间，每百万输入词元降至 0.01 美元、每百万输出词元降至 0.04 美元、每百万缓存输入词元降至 0.001 美元。[1][2][5]

## 已公布的基准测试成绩与待披露信息

Upstage 在 2026 年 12 月 3 日的正式发布博文中披露，该模型在 Terminal-Bench 2.1 中获得 82.4 分，并指出此前的预览版在 Artificial Analysis Intelligence Index v5.0.1 中位列参数量不超过 1000 亿的模型之首。[1] Upstage 表示，正式版的最终基准测试成绩和详细架构说明计划于 2026 年 12 月 8 日发布。[1] 截至 2026 年 12 月 7 日，正式版的最终基准测试结果表和完整架构细节仍未公开，也尚未得到确认。

## 常见问题

### 为何正式版文档标注的总参数量是 340 亿，而预览版标注的是 350 亿？

Upstage 在 11 月 23 日发布的预览资料中标注总参数量为 350 亿、激活参数量为 30 亿。12 月 3 日的正式版文档则将 solar-mini-4-5-261203 的总参数量列为 340 亿，激活参数量仍为 30 亿。 [1][2]

### 使用 solar-mini-4 或 solar-mini-4-5-preview 的现有 API 调用会如何处理？

这两个别名的请求都会自动转发至 solar-mini-4-5-261203。仍需使用旧版模型的应用必须显式调用 solar-mini-4-260922，该版本在 2026 年 12 月 30 日（韩国标准时间）停用前仍可使用。 [3]

### Solar Mini 4.5 的 90% 发布折扣持续多久？

Upstage Console 和 OpenRouter 的 90% 折扣持续至 2026 年 12 月 15 日（UTC）。促销期间，每百万输入词元为 0.01 美元、每百万输出词元为 0.04 美元、每百万缓存输入词元为 0.001 美元。促销结束后恢复标准定价。 [1][2][5]

### Solar Mini 4.5 正式版的最终基准测试成绩公布了吗？

Upstage 在发布时公布了 Terminal-Bench 2.1 的 82.4 分成绩。正式版的完整基准测试成绩和详细架构说明计划于 2026 年 12 月 8 日发布。 [1]

## 可引用的句子

- Upstage 于 2026 年 12 月 3 日正式发布 Solar Mini 4.5，版本标识为 solar-mini-4-5-261203。正式版的总参数量为 340 亿，由预览版标注的 350 亿更新而来，激活参数量为 30 亿。 [1][2][3]
- 发往 solar-mini-4-5-preview 和 solar-mini-4 这两个别名的请求都会自动转发至 solar-mini-4-5-261203。固定版本 solar-mini-4-260922 在 2026 年 12 月 30 日（韩国标准时间）停用前仍可调用。 [3]
- Upstage Console 和 OpenRouter 提供 90% 的促销折扣，截至 2026 年 12 月 15 日（UTC）。每百万输入词元为 0.01 美元、每百万输出词元为 0.04 美元、每百万缓存输入词元为 0.001 美元。 [1][2][5]
- Upstage 计划于 2026 年 12 月 8 日公布正式版的最终基准测试成绩和完整架构细节。截至 2026 年 12 月 7 日，这些信息仍未得到确认。 [1]

## 时间线

- 2026-11-23: Upstage 推出 solar-mini-4-5-preview，当时将其列为总参数量 350 亿、激活参数量 30 亿的混合专家（MoE）模型。 [1][3]
- 2026-12-03: Upstage 正式发布 Solar Mini 4.5（solar-mini-4-5-261203），总参数量为 340 亿，激活参数量为 30 亿，上下文窗口为 512K。预览版别名和 solar-mini-4 的请求自动转发至正式版，90% 的促销折扣持续至 12 月 15 日（UTC）。 [1][2][3][5]
- 2026-12-30: 固定版本的旧版快照 solar-mini-4-260922 计划于当日完全停用（韩国标准时间）。 [3]

## 来源

1. Solar Mini 4.5 Official Release Blog. Upstage. 发布于 2026-12-03. https://www.upstage.ai/blog/en/solar-mini-4-5 (访问于 2026-12-07; tier 3: official site)
2. Solar Mini 4.5 Model Documentation. Upstage Console Docs. 发布于 2026-12-03. https://console.upstage.ai/docs/models/solar-mini-4-5 (访问于 2026-12-07; tier 3: official site)
3. Upstage Console Changelog. Upstage Console Docs. 发布于 2026-12-03. https://console.upstage.ai/docs/resources/changelog (访问于 2026-12-07; tier 3: official site)
4. Upstage Chat Generation API Documentation. Upstage Console Docs. 发布于 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/chat (访问于 2026-12-07; tier 3: official site)
5. Upstage: Solar Mini 4.5 on OpenRouter. OpenRouter. 发布于 2026-12-03. https://openrouter.ai/upstage/solar-mini-4-5 (访问于 2026-12-07; tier 2: academic or news)
6. Upstage Reasoning Capabilities Documentation. Upstage Console Docs. 发布于 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/reasoning (访问于 2026-12-07; tier 3: official site)
7. Upstage Tool Calling Documentation. Upstage Console Docs. 发布于 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/tool-calling (访问于 2026-12-07; tier 3: official site)

## 引用本页

Mimirwiki. "Upstage Solar Mini 4.5." 版本 a22f155e, 2026-12-07. https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
---

Canonical page: [https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5)
