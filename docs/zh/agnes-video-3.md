---
title: "Agnes Video 3.0 Preview"
subtitle: "Agnes AI 推出的文本生成视频预览模型，可通过 API 输出 1080p 音画同步视频"
canonical_url: https://mimirwiki.com/zh/wiki/agnes-video-3
language: zh
page_class: entity
revision_sha256: c24f7128c4df0cb3fc287f518282294b7e9b3fbc9af57b9ac27f4e732bc81692
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/zh/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/zh/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/zh/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/zh/wiki/agnes-video-3](https://mimirwiki.com/zh/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> 2026 年 12 月，Agnes AI 宣布 Agnes Video 3.0 Preview 在 Artificial Analysis 的 AA-Video-T2V v2.1 文本生成视频排行榜上以 6,362 份盲测两两对比投票获得 1,178 的 Elo 评分并位列第一。官方 API 文档列出 1080p 文本生成视频的标价为每秒 0.08 美元（每分钟 4.80 美元），而独立开发者分析则指出了异步轮询和速率限制等实际运行约束。

Agnes Video 3.0 Preview（模型 ID：agnes-video-3.0-preview）是由 Agnes AI 开发的文本生成视频预览模型，能够通过异步 API 根据文本提示词生成带有同步音频的 1080p 视频。

**别名:** agnes-video-3.0-preview, Agnes Video 3.0

## 关键事实

- **开发商:** Agnes AI [1]
- **API 模型 ID:** agnes-video-3.0-preview [1]
- **分辨率与标价:** 1080p，每秒 0.08 美元 [1]
- **公布的榜单排名:** AA-Video-T2V v2.1 第一名（Elo 1,178） [2]
- **模态:** 文本生成带音频视频 [2]

## 事实摘要

- **模型名称:** Agnes Video 3.0 Preview [1]
- **模型 ID:** agnes-video-3.0-preview [1]
- **开发商:** Agnes AI [1]
- **输出格式:** 带声音的 1080p 视频（最长 15 秒） [4]
- **标准定价:** 0.08 美元/秒（4.80 美元/分钟） [1]
- **发布时间:** 2026 年 12 月 [2]

## 模型能力与 API 规格

Agnes Video 3.0 Preview（API 标识符 `agnes-video-3.0-preview`）是 Agnes AI 处于预览阶段的文本生成视频模型，可根据文本提示词生成带有声音的 1080p 视频。[1][2] 官方文档列出的标准价格为每秒 0.08 美元（相当于 5 秒片段 0.40 美元或每分钟 4.80 美元），并通过按标准价格折算的 Agent Plan 额度提供优先访问权限。[1][4][6]

该 API 以异步方式运行：开发者提交文本生成视频的创建任务后，需轮询任务完成状态以获取生成的视频输出。[1] Agnes AI 的发布资料称该模型可生成最长 15 秒的带音频视频，而独立技术评测指出预览版 API 目前仅支持文本生成视频。[4][5]

## Artificial Analysis 排行榜结果

在 2026 年 12 月 11 日通过 PR Newswire 发布的新闻稿中，Agnes AI 表示截至 2026 年 12 月 9 日，Agnes Video 3.0 Preview 在 Artificial Analysis 的 AA-Video-T2V v2.1 文本生成视频排行榜中基于 6,362 份盲测两两对比投票获得 1,178 的 Elo 评分，排名第一。[2][3] 在该基准测试中，评审人员在不知道模型名称的情况下，对比由同一文本提示词生成的两段带声音视频。[2]

Agnes AI 报告称，在发布时该模型的 Elo 评分领先 Utopai X 和 Wan 3.0 各 6 分，并在光照与材质（Lighting & Materials）、音频同步（Audio Synchronization）以及 10 个评估用例类别中的 4 个类别中位居第一。[2] 由于 Artificial Analysis 排行榜会随着新模型和新投票的加入而持续更新，已公布的排名仅代表测量时的快照结果。[3]

## 生产环境约束与开发者评测

2026 年 12 月 10 日和 12 月 12 日发表的独立开发者分析探讨了基准测试排名与生产环境 API 表现之间的差异。[4][6] 相关评测重点指出了排行榜榜首接近的 Elo 分差、不同类别间的排名波动、API 速率限制（据报道依套餐级别为每分钟 2 至 5 次请求）、异步轮询超时以及 Agent Plan 条款下的额度折算计费方式。[1][4][6]

## 尚未确认的正式上线与长期条款

截至 2026 年 12 月 13 日，Agnes AI 尚未确认外部视频评测套件中的独立可复现性、预览阶段的结束日期，以及预览期结束后的定价、速率限制和功能扩展（例如图像生成视频支持）。[1][4]

## 常见问题

### Agnes Video 3.0 Preview 可以生成什么内容，定价如何？

Agnes Video 3.0 Preview 通过 agnes-video-3.0-preview API 根据文本提示词生成带同步音频的 1080p 视频，标准定价为每秒 0.08 美元（5 秒 0.40 美元）。 [1][4]

### Artificial Analysis 排行榜衡量了什么？

AA-Video-T2V v2.1 排行榜采用人类对带音频文本生成视频输出进行盲测两两对比的方式。Agnes AI 报告其在 2026 年 12 月获得了基于 6,362 票的 1,178 Elo 评分。 [2][3]

### 生产环境 API 使用条件与排行榜排名有何不同？

排行榜衡量的是盲测两两对比下的视觉与音频偏好，而生产环境 API 的使用则受限于异步任务轮询、速率限制、Agent Plan 额度规则以及仅支持文本生成视频的输入约束。 [1][4][6]

### Agnes Video 3.0 何时会结束预览阶段？

截至 2026 年 12 月 13 日，Agnes AI 尚未公布预览结束日期，也未确定预览期之后的定价与可用性安排。 [1][4]

## 可引用的句子

- Agnes Video 3.0 Preview（agnes-video-3.0-preview）是 Agnes AI 的 1080p 文本生成视频预览模型，官方 API 文档标价为每秒 0.08 美元。 [1][4]
- Agnes AI 宣布 Agnes Video 3.0 Preview 在 Artificial Analysis AA-Video-T2V v2.1 排行榜中以 6,362 份盲测投票获得 1,178 Elo 评分并排名第一。 [2][3]
- 在公布的 AA-Video-T2V v2.1 榜单快照中，Agnes Video 3.0 Preview 领先 Utopai X 和 Wan 3.0 共 6 个 Elo 积分，并在光照与材质及音频同步类别中位列第一。 [2]
- 独立开发者评测指出，生产环境使用涉及异步轮询、API 速率限制、Agent Plan 额度折算以及仅支持文本生成视频等限制。 [1][4][6]

## 时间线

- 2026-12-09: Agnes AI 宣布 Agnes Video 3.0 Preview 在 Artificial Analysis 文本生成视频排行榜位列第一（Elo 1,178）。 [2]
- 2026-12-10: 科技媒体和开发者出版物评测 Agnes Video 3.0 Preview 的 API 参数、定价（0.08 美元/秒）和速率限制。 [5][6]
- 2026-12-11: Agnes AI 通过 PR Newswire 发布新闻稿，详细介绍基于 6,362 票的 AA-Video-T2V v2.1 基准测试细分结果。 [2]
- 2026-12-12: Nureta 发布关于 Agnes Video 3.0 Preview API 定价、限制和内容政策条款的独立解析。 [4]

## 来源

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (访问于 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). 发布于 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (访问于 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (访问于 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. 发布于 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (访问于 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. 发布于 2026-12-10. https://www.ithome.com/1/039/640.htm (访问于 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. 发布于 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (访问于 2026-12-13; tier 2: academic or news)

## 引用本页

Mimirwiki. "Agnes Video 3.0 Preview." 版本 c24f7128, 2026-12-13. https://mimirwiki.com/zh/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/zh/wiki/agnes-video-3](https://mimirwiki.com/zh/wiki/agnes-video-3)
