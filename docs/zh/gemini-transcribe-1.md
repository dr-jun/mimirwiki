---
title: "Gemini Transcribe 1"
subtitle: "Google 面向录音与实时音频的自动语音识别模型系列"
canonical_url: https://mimirwiki.com/zh/wiki/gemini-transcribe-1
language: zh
page_class: entity
revision_sha256: 48e3c0848f45fed564b7346bbc586274e79ce1ed45ff004f96c6a405b874f131
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/zh/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/zh/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/zh/wiki/gemini-transcribe-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-transcribe-1
  ko: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
  ja: https://mimirwiki.com/ja/wiki/gemini-transcribe-1
  es: https://mimirwiki.com/es/wiki/gemini-transcribe-1
  de: https://mimirwiki.com/de/wiki/gemini-transcribe-1
  fr: https://mimirwiki.com/fr/wiki/gemini-transcribe-1
  pt: https://mimirwiki.com/pt/wiki/gemini-transcribe-1
  ru: https://mimirwiki.com/ru/wiki/gemini-transcribe-1
  it: https://mimirwiki.com/it/wiki/gemini-transcribe-1
  hi: https://mimirwiki.com/hi/wiki/gemini-transcribe-1
  ar: https://mimirwiki.com/ar/wiki/gemini-transcribe-1
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gemini-transcribe-1](https://mimirwiki.com/zh/wiki/gemini-transcribe-1)

# Gemini Transcribe 1

> Gemini Transcribe 1 是 Google 于 2026-12-10（17:00 UTC）推出的自动语音识别（ASR）模型系列，包含面向录音音频的 Gemini Transcribe 1（单次输入最长 8 小时、词级时间戳、93 种语言）以及面向实时流式音频的 Gemini Transcribe Live 1（单次连接最长 10 分钟并支持会话恢复、88 种语言）。说话人分离在文档规定的限制下仅支持短音频片段中的最多 8 位说话人。

Gemini Transcribe 1 是 Google 于 2026-12-10 17:00 UTC 发布的自动语音识别（ASR）模型系列。Gemini Transcribe 1 可转录单次最长 8 小时的预录音频并提供词级时间戳，而 Gemini Transcribe Live 1 面向实时音频流式输出中间与最终转录结果。该系列支持 93 种录音语言与 88 种实时语言，其中包括韩语。

**别名:** Gemini Transcribe Live 1, Google Gemini Transcribe 1

## 关键事实

- **开发者:** Google / Google DeepMind [1]
- **发布日期:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **最大输入时长:** 8 小时（录音）；10 分钟/连接（实时） (截至 2026-12-11) [2]
- **语言覆盖:** 93 种录音 / 88 种实时（含韩语） (截至 2026-12-11) [3]

## 事实摘要

- **模型系列:** Gemini Transcribe 1 / Live 1 [1]
- **开发者:** Google / Google DeepMind [3]
- **任务类型:** 自动语音识别（ASR） [1]
- **发布时间:** 2026-12-10 17:00 UTC [1]
- **录音输入上限:** 单次输入最长 8 小时 (截至 2026-12-11) [2]
- **实时连接上限:** 单次连接最长 10 分钟 (截至 2026-12-11) [2]
- **支持语言数:** 93 种（录音），88 种（实时） (截至 2026-12-11) [3]
- **分发渠道:** Google Cloud 与 Gemini API [7]

## Gemini Transcribe 1 概述

Gemini Transcribe 1 是 Google 于 2026-12-10 17:00 UTC（2026-12-11 02:00 KST）发布的自动语音识别（ASR）模型系列。[1][7] 该系列包含两个专用版本：面向预录音频文件的 Gemini Transcribe 1，以及面向实时流式语音的 Gemini Transcribe Live 1。[1][7]

Google 通过 Google Cloud 与 Gemini API 分发这些模型，平台可用性、模型标识符以及 API 音频输入与文本输出的定价均由各自独立的文档加以说明。[2][4][7]

## Gemini Transcribe 1 录音音频与说话人分离

Gemini Transcribe 1 可处理单次最长 8 小时的录音音频输入，并生成词级时间戳。[2] 根据 Google 的模型卡与技术文档，录音模型支持包括韩语在内的 93 种语言，但其中部分语言仍处于实验阶段。[2][3]

说话人分离（按说话人区分语音内容）仅在较短的录音中支持最多 8 位说话人。[1][2][3] Google 的发布博文和模型卡将该限制描述为少于 15 分钟，而 Google Cloud 文档则写明最长 15 分钟，并将 3 位及以上说话人的分离标注为实验性功能。[1][2][3]

## Gemini Transcribe Live 1 实时转录

Gemini Transcribe Live 1 可实时转录正在进行的语音，并在说话过程中同时返回中间转录结果与最终转录结果。[1][2] 该实时模型支持包括韩语在内的 88 种语言，部分语言被标注为实验性支持。[3]

Google Cloud 文档规定，单次流式连接的最长持续时间为 10 分钟，并给出了延长实时会话所需的会话恢复要求。[2]

## Gemini Transcribe 1 外部评估与未验证范围

独立基准追踪机构 Artificial Analysis 在其非流式语音转文本排行榜中收录了 Gemini Transcribe 1，并公开了包含词错率（WER）测试范围在内的语音转文本评估方法。[5][6]

截至 2026-12-11，不同语言、口音与电话信道条件下的实际转录准确率，以及各类部署路径下客户的实际账单总额，均不能仅依据基准数据集或标价假设进行泛化推断。[4][6]

## 常见问题

### Gemini Transcribe 1 与 Gemini Transcribe Live 1 有什么区别？

Gemini Transcribe 1 用于转录单次最长 8 小时的预录音频，提供词级时间戳并支持 93 种语言；Gemini Transcribe Live 1 则用于处理实时流式音频，提供中间与最终结果并支持 88 种语言。 [1][2][3]

### Gemini Transcribe 1 的说话人分离有哪些限制？

最多 8 位说话人的分离仅适用于较短的录音（博文与模型卡称少于 15 分钟，Google Cloud 文档称最长 15 分钟），且 Cloud 文档将 3 位及以上说话人的分离标注为实验性功能。 [1][2][3]

### Gemini Transcribe Live 1 的单次流式连接可以持续多久？

Google Cloud 文档规定单次连接最长 10 分钟，并提供超出该时长后继续会话所需的会话恢复要求。 [2]

### Gemini Transcribe 1 是否支持韩语？

支持。韩语包含在 Gemini Transcribe 1 支持的 93 种语言以及 Gemini Transcribe Live 1 支持的 88 种语言之中，但部分受支持语言仍属于实验性支持。 [3]

## 可引用的句子

- Google 于 2026-12-10 17:00 UTC 发布了自动语音识别模型 Gemini Transcribe 1 与 Gemini Transcribe Live 1。 [1][7]
- Gemini Transcribe 1 支持单次最长 8 小时的录音音频输入与词级时间戳，覆盖包括韩语在内的 93 种语言。 [2][3]
- 最多 8 位说话人的说话人分离仅适用于短音频片段（模型卡称少于 15 分钟，Cloud 文档称最长 15 分钟），Cloud 文档将 3 位及以上说话人标注为实验性功能。 [1][2][3]
- Gemini Transcribe Live 1 在 88 种语言中返回中间与最终流式转录结果，Google Cloud 文档规定了单次连接 10 分钟上限及会话恢复规则。 [2][3]
- Artificial Analysis 依据其公开的 ASR 评估方法，在非流式语音转文本排行榜中列出了 Gemini Transcribe 1。 [5][6]

## 时间线

- 2026-12-10: Google 于 17:00 UTC 发布 Gemini Transcribe 1 与 Gemini Transcribe Live 1，并更新 Google Cloud 文档及 Gemini API 变更日志。 [1][2][7]

## 来源

1. Gemini Transcribe 1 launch announcement. Google. 发布于 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (访问于 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. 发布于 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (访问于 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (访问于 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (访问于 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (访问于 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (访问于 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. 发布于 2026-12-10. https://aistudio.google.com/docs/changelog (访问于 2026-12-11; tier 3: official site)

## 引用本页

Mimirwiki. "Gemini Transcribe 1." 版本 48e3c084, 2026-12-11. https://mimirwiki.com/zh/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/zh/wiki/gemini-transcribe-1](https://mimirwiki.com/zh/wiki/gemini-transcribe-1)
