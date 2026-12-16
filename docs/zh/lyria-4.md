---
title: "Lyria 4"
subtitle: "Google DeepMind 推出的生成式音乐模型，可根据文本与音频输入规划、创作并编辑曲目"
canonical_url: https://mimirwiki.com/zh/wiki/lyria-4
language: zh
page_class: entity
revision_sha256: a10ca525d8662e607b72f43418d4e538ed834d9eae0e7caed293e6089e023163
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/lyria-4.md
  txt: https://mimirwiki.com/zh/wiki/lyria-4.txt
  json: https://mimirwiki.com/zh/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/zh/wiki/lyria-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/lyria-4
  ko: https://mimirwiki.com/ko/wiki/lyria-4
  ja: https://mimirwiki.com/ja/wiki/lyria-4
  es: https://mimirwiki.com/es/wiki/lyria-4
  de: https://mimirwiki.com/de/wiki/lyria-4
  fr: https://mimirwiki.com/fr/wiki/lyria-4
  pt: https://mimirwiki.com/pt/wiki/lyria-4
  ru: https://mimirwiki.com/ru/wiki/lyria-4
  it: https://mimirwiki.com/it/wiki/lyria-4
  hi: https://mimirwiki.com/hi/wiki/lyria-4
  ar: https://mimirwiki.com/ar/wiki/lyria-4
---

> Canonical page: [https://mimirwiki.com/zh/wiki/lyria-4](https://mimirwiki.com/zh/wiki/lyria-4)

# Lyria 4

> 作为 Lyria 3.5 的继任模型，Lyria 4 于 2026 年 12 月 15 日发布，支持生成与编辑时长 45 秒至约 5 分钟的音频曲目（默认输出时长最长 3 分钟），并嵌入 Google 的 SynthID 水印。该模型已在 Google Flow Music、Gemini API、Google AI Studio、面向符合条件 Google AI Ultra 订阅用户的 Gemini 应用以及处于私密预览阶段的 Gemini 企业版中陆续推出。

Lyria 4 是由 Google DeepMind 开发的生成式音乐模型，可根据文本提示词和音频输入创作并编辑音乐曲目。与单次生成的片段模型不同，它在音频合成前会先规划结构化的歌曲大纲，使用户无需重新生成整首曲目即可修改特定段落或乐器分轨。

**别名:** Google DeepMind Lyria 4, Google Lyria 4

## 关键事实

- **开发方:** Google DeepMind（基于 TPU 与 JAX、ML Pathways 训练） [2]
- **发布日期:** 2026 年 12 月 15 日 (截至 2026-12-16) [1]
- **曲目时长:** 45 秒至约 5 分钟（默认最长 3 分钟） (截至 2026-12-16) [2]
- **支持输入:** 仅限文本与音频（不支持图像或视频输入） [2]
- **数字水印:** 在生成音频中嵌入 SynthID [2]

## 事实摘要

- **模型名称:** Lyria 4 [1]
- **开发方:** Google DeepMind [1]
- **发布日期:** 2026 年 12 月 15 日 [1]
- **前代模型:** Lyria 3.5（2026 年 7 月） [2]
- **输入模态:** 文本与音频（哼唱旋律、人声、乐器即兴段） [2]
- **输出时长:** 45 秒至约 5 分钟（默认最长 3 分钟） [2]
- **分发渠道:** Google Flow Music、Gemini API、AI Studio、Gemini 应用 [2]

## Lyria 4 的歌曲规划、音频输入与定向编辑功能

Google DeepMind 于 2026 年 12 月 15 日推出 Lyria 4，将其定位为从单次音乐生成向迭代式工作室协同制作转变的新阶段。[1][4] 在合成音频之前，Lyria 4 会先构建一份带时间戳的结构化歌曲大纲，涵盖前奏、渐强、主歌、副歌、桥段和尾奏，以及节奏（BPM）、乐器编配、风格和歌词。[1][5]

由于生成过程锚定于该结构，用户可以上传自己哼唱的旋律、人声录音、鼓点循环或乐器即兴段，并围绕这些素材构建完整的编曲。[1][3][5][6] Lyria 4 还支持定向段落局部重绘（inpainting）、分轨（stems，如替换鼓组、贝斯、键盘或人声）的生成与替换，以及在不重新生成整首曲目的情况下进行跨语言歌词翻译或曲风适配。[1][3][6]

## 模型卡规格、训练架构与安全控制

根据 Google DeepMind 发布的官方 Lyria 4 模型卡，该模型基于 Google 张量处理器（TPU），使用 JAX 和 ML Pathways 训练而成。[2] 在与 Lyria 3.5 对比的内部人工及自动化评估中，DeepMind 报告称模型在整体偏好度、音频保真度和连贯性方面均有所提升，同时减少了人声幻觉和发音错误。[2]

| 规格项目 | 官方模型卡详情 | 来源 |
| --- | --- | --- |
| 曲目长度 | 45 秒至约 5 分钟（默认输出最长 3 分钟） | [2] |
| 输入模态 | 仅支持文本和音频（当前不支持图像和视频） | [2] |
| 人声上传政策 | 根据地区与安全规则，真人人声上传可能受到限制，包括对未成年人声音的限制 | [2] |
| 来源标识 | 采用 SynthID 水印以识别生成音频 | [2] |

## 在 Google Flow Music、Gemini 与开发者 API 的推出情况

在 2026 年 12 月 15 日发布时，Google 开始通过五个渠道推出 Lyria 4：Google Flow Music（伴随产品改版）、Gemini API、Google AI Studio、面向符合条件 Google AI Ultra 订阅用户的 Gemini 应用，以及通过 API 提供私密预览的 Gemini 企业版。[1][2][3][5] 9to5Google 和 Android Authority 的独立报道指出，继 2026 年 3 月的 Lyria 3 Pro 和 2026 年 7 月的 Lyria 3.5 之后，模型迭代节奏明显加快，并将基于音频的创作与分轨编辑视为最主要的变化。[5][6]

## Lyria 4 的信息范围与未确认事项

本文依据 Google DeepMind 于 2026 年 12 月 15 日发布的公告、官方 Lyria 4 模型卡、产品概览、Google Labs 的 Flow Music 公告，以及 9to5Google 和 Android Authority 的独立报道编写。[1][2][3][4][5][6]

截至 2026 年 12 月 16 日，各 Google 产品的具体地区覆盖范围、第三方独立盲听评测基准，以及实际使用中的段落或分轨编辑成功率仍未得到确认。[1][2]

## 常见问题

### Lyria 4 可以生成多长时间的歌曲？

根据 Google DeepMind 的模型卡，Lyria 4 支持生成和编辑时长在 45 秒至约 5 分钟之间的曲目，默认输出时长最长为 3 分钟。 [2][5]

### Lyria 4 与早期 Lyria 版本有何不同？

Lyria 4 会在生成音频前先规划带时间戳的歌曲大纲，支持接收用户上传的哼唱旋律或乐器即兴段等音频录音，并可在不重新生成整首歌曲的情况下对特定段落进行局部重绘或替换乐器分轨。 [1][5][6]

### Lyria 4 可在哪些平台使用？

在 2026 年 12 月 15 日发布时，Lyria 4 已开始在 Google Flow Music、Gemini API、Google AI Studio、面向符合条件 Google AI Ultra 订阅用户的 Gemini 应用以及处于私密预览阶段的 Gemini 企业版中推出。 [1][2][3]

### Lyria 4 有哪些输入限制与安全管控？

Lyria 4 仅接受文本和音频输入（不支持图像或视频），会嵌入 SynthID 水印，并根据地区与安全政策限制真人人声上传，其中包括针对未成年人声音的保护限制。 [2]

## 可引用的句子

- 2026 年 12 月 15 日，Google DeepMind 发布了音乐生成与协同制作模型 Lyria 4，该模型会在合成音频前先规划结构化的歌曲大纲。 [1][5]
- Google DeepMind 的模型卡指出，Lyria 4 可生成和编辑 45 秒至约 5 分钟的音频曲目，默认输出时长最长为 3 分钟。 [2]
- Lyria 4 支持哼唱旋律或人声录音等参考音频输入、定向段落局部重绘、分轨替换以及跨语言歌词翻译，且无需重新生成整首曲目。 [1][3][6]
- Lyria 4 使用 JAX 和 ML Pathways 在 Google TPU 上训练，嵌入 SynthID 水印，且仅接受文本和音频输入。 [2]
- 发布时，Lyria 4 开始在 Google Flow Music、Gemini API、Google AI Studio、面向符合条件 Google AI Ultra 订阅用户的 Gemini 应用以及处于私密预览阶段的 Gemini 企业版中推出。 [1][2][3]

## 时间线

- 2026-07: Google 在 Google Flow Music 中推出 Lyria 3.5，作为 Lyria 4 的前代模型。 [5][6]
- 2026-12-15: Google DeepMind 与 Google Labs 发布 Lyria 4，在 Flow Music、Gemini API、AI Studio 和 Gemini 应用中带来歌曲规划、音频输入与分轨编辑功能。 [1][2][3][5][6]

## 来源

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). 发布于 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (访问于 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. 发布于 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (访问于 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). 发布于 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (访问于 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (访问于 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. 发布于 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (访问于 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. 发布于 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (访问于 2026-12-16; tier 2: academic or news)

## 引用本页

Mimirwiki. "Lyria 4." 版本 a10ca525, 2026-12-16. https://mimirwiki.com/zh/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/zh/wiki/lyria-4](https://mimirwiki.com/zh/wiki/lyria-4)
