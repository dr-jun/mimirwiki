---
title: "GPT-6.3 Astra"
subtitle: "OpenAI 的通用人工智能模型，新增原生视频和音频理解及测试版持续推理功能"
canonical_url: https://mimirwiki.com/zh/wiki/gpt-6-3-astra
language: zh
page_class: entity
revision_sha256: 3fd9812711de262aa570d8e98e4e3c4a485423c5859b9e0a895ba79980ce1151
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/gpt-6-3-astra.md
  txt: https://mimirwiki.com/zh/wiki/gpt-6-3-astra.txt
  json: https://mimirwiki.com/zh/wiki/gpt-6-3-astra.json
  jsonld: https://mimirwiki.com/zh/wiki/gpt-6-3-astra.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-3-astra
  ko: https://mimirwiki.com/ko/wiki/gpt-6-3-astra
  ja: https://mimirwiki.com/ja/wiki/gpt-6-3-astra
  es: https://mimirwiki.com/es/wiki/gpt-6-3-astra
  de: https://mimirwiki.com/de/wiki/gpt-6-3-astra
  fr: https://mimirwiki.com/fr/wiki/gpt-6-3-astra
  pt: https://mimirwiki.com/pt/wiki/gpt-6-3-astra
  ru: https://mimirwiki.com/ru/wiki/gpt-6-3-astra
  it: https://mimirwiki.com/it/wiki/gpt-6-3-astra
  hi: https://mimirwiki.com/hi/wiki/gpt-6-3-astra
  ar: https://mimirwiki.com/ar/wiki/gpt-6-3-astra
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gpt-6-3-astra](https://mimirwiki.com/zh/wiki/gpt-6-3-astra)

# GPT-6.3 Astra

> GPT-6.3 Astra 是 OpenAI 于 2026 年 12 月 11 日在 ChatGPT、Codex 和 OpenAI API 推出的旗舰人工智能模型，API 模型标识符为 gpt-6.3-astra。它新增原生视频和音频理解能力，将 Plus、Pro 和 Business 用户的使用额度提高至 GPT-6.2 Astra 的 3 倍，并在 Responses API 中推出时限为 24 小时的测试版持续推理功能。输入少于 27.2 万个词元时，API 基础价格维持在每百万输入词元 8 美元、每百万输出词元 40 美元。

GPT-6.3 Astra 是 OpenAI 于 2026 年 12 月 11 日发布的通用人工智能模型，适用于编程、视觉设计和专业工作流程。它可以直接理解上传的视频和音频文件中的动作与声音，并引入测试版持续推理模式，支持为 API 任务设置最长 24 小时的完成时限。

**别名:** gpt-6.3-astra, OpenAI GPT-6.3 Astra

## 关键事实

- **开发者:** OpenAI [1]
- **发布日期:** 2026-12-11 [1]
- **API 模型标识符:** gpt-6.3-astra [1]
- **API 价格（输入少于 27.2 万个词元）:** 每百万词元：输入 8 美元，缓存输入 0.40 美元，输出 40 美元 (截至 2026-12-12) [1]
- **持续推理模式时限:** 24 小时（测试版，Responses API） (截至 2026-12-12) [4]

## 事实摘要

- **模型名称:** GPT-6.3 Astra [1]
- **开发者:** OpenAI [1]
- **发布日期:** 2026-12-11 [1]
- **前代模型:** GPT-6.2 Astra [1]
- **API 标识符:** gpt-6.3-astra [1]
- **适用的 ChatGPT 和 Codex 套餐:** Plus、Pro、Business、Edu、Enterprise (截至 2026-12-11) [1]
- **媒体分析:** 视频（MP4 或 WebM，最高 512 MB）和音频 (截至 2026-12-12) [5]
- **长时任务模式:** 持续推理（测试版，时限 24 小时） (截至 2026-12-12) [4]
- **API 分档价格:** 输入少于 27.2 万个词元：输入 8 美元、输出 40 美元；输入超过 27.2 万个词元：输入 16 美元、输出 60 美元（均按每百万词元计） (截至 2026-12-11) [7]

## GPT-6.3 Astra 的发布、开放范围与 API 定价

OpenAI 于 2026 年 12 月 11 日发布 GPT-6.3 Astra，开始在 ChatGPT 和 Codex 中向 Plus、Pro、Business、Edu 和 Enterprise 套餐用户逐步开放，同时以 `gpt-6.3-astra` 为标识符在 API 中提供该模型。[1][2][8] OpenAI 表示，与同等套餐下的 [GPT-6.2](https://mimirwiki.com/zh/wiki/gpt-6-2) Astra 相比，ChatGPT Plus、Pro 和 Business 用户的使用额度增至原来的 3 倍，API 在标准模式和快速模式下的响应速度均提高了 25%。[1]

对于输入少于 27.2 万个词元的请求，GPT-6.3 Astra 在 OpenAI API 中的基础价格与 GPT-6.2 Astra 相同：每百万输入词元 8 美元、每百万缓存输入词元 0.40 美元、每百万输出词元 40 美元。[1][7] 据 Artificial Analysis，GPT-6.3 Astra 对长上下文采用分档计费：当输入超过 27.2 万个词元时，整次请求按每百万输入词元 16 美元和每百万输出词元 60 美元计费。[7]

## GPT-6.3 Astra 的视频和音频理解能力

GPT-6.3 Astra 是 Astra 系列中首个能够直接感知动作和声音的版本，可以结合分析语音、背景声音和画面中的动作，突破了仅凭转录文本或静态画面进行分析的限制。[1] 开发者可通过 Responses API 和 Agents API 使用视频和音频理解功能，终端用户则可在 ChatGPT Work 和 Codex 中使用这两项功能。[1][5][6]

根据 OpenAI 帮助中心文档，Plus、Pro、Business 和 Enterprise 用户可在 ChatGPT Work 和 Codex 中使用视频理解和音频理解功能。实际可用性取决于受管理工作区的设置，同一账号在 Work 和 Codex 中的可用情况也可能不同。[5][6] 视频理解支持上传不超过 512 MB 的 MP4 或 WebM 文件，在临时聊天（Temporary Chat）中或启用锁定模式（Lockdown Mode）时不可用。[5] OpenAI 指出，时间戳、语音识别、低音量或相互重叠的声音以及说话人识别的结果可能存在遗漏或误差，建议用户对照原始录音或录像核实关键细节。[5][6]

## GPT-6.3 Astra 的持续推理模式

OpenAI 在发布模型的同时推出了测试版持续推理（persistent reasoning）功能，在 Codex 设置中也称为持续模式（persistent mode）。该功能让 GPT-6.3 Astra 可以花更长时间处理复杂的多步骤任务，例如代码迁移、游戏开发或监控长时间运行的作业。[1][2][4]

在 Responses API 中，持续推理取代标准推理强度设置，以后台模式运行，并要求启用托管的 `clock` 工具，将 `reasoning.experimental.persistent.deadline` 设为 `"24h"`。OpenAI 文档将其列为测试期间唯一支持的时限值。[4][7] OpenAI 指出，测试期间的 API 规范可能变更。[4]

## GPT-6.3 Astra 的基准评测与尚未核实的事项

OpenAI 和独立评测机构 Artificial Analysis 于 2026 年 12 月 11 日公布了 GPT-6.3 Astra 的基准评测结果。[1][7] 在最高推理强度下，Artificial Analysis 测得 GPT-6.3 Astra 在 Intelligence Index v5.0.2 上得分为 64，较 GPT-6.2 Astra 高 2 分，位居第二，仅次于 Claude Fable 5.2（65 分），领先于 Gemini 4 Neon（62 分）。GPT-6.3 Astra 每项任务的成本为 6.13 美元，Claude Fable 5.2 为 26.54 美元。[1][7]

| 基准测试 | GPT-6.3 Astra | 对比情况 | 来源 |
| --- | --- | --- | --- |
| AA Intelligence Index v5.0.2（最高推理强度） | 64.0 | 每项任务 6.13 美元；Claude Fable 5.2 为 64.8 / 65 分，每项任务 26.54 美元 | [1][7] |
| Terminal-Bench 4.1（智能体编程） | 67.3% | 每项任务 4.40 美元；Claude Fable 5.2 为 65.8%，每项任务 49.98 美元 | [1] |
| FrontierCode-AA 2.0 | 48.4% | 落后 Claude Fable 5.2（48.8%）1 个百分点 | [1][7] |
| AA Intelligence Index（持续推理模式） | 63 | 得分介于 xhigh 和 max 推理强度之间，成本为 max 强度的 3 倍 | [7] |
| AA-Omniscience 幻觉率 | 64% | 比 GPT-6.2 Astra 和 Claude Fable 5.2（59%）高 5 个百分点 | [7] |

Artificial Analysis 还报告称，GPT-6.3 Astra 在 Terminal-Bench-Science 0.1 上取得 83% 的成绩，在 AA-Briefcase 上取得 1755 的 Elo 评分，在 AutomationBench-AA 上下降 1 个百分点至 76%，在 AA-Omniscience 上的幻觉率则升至 64%。[7] 截至 2026 年 12 月 12 日，各账号或地区的具体开放时间、多小时持续推理任务在实际使用中的典型完成率和成本，以及视频和音频理解准确性是否已由独立评测复现，均尚未得到核实。[1][5][7]

## 常见问题

### 用户可以在哪里使用 GPT-6.3 Astra 及其视频和音频功能？

OpenAI 于 2026 年 12 月 11 日开始在 ChatGPT 和 Codex 中向 Plus、Pro、Business、Edu 和 Enterprise 用户逐步开放 GPT-6.3 Astra，并在 API 中以 gpt-6.3-astra 提供该模型。根据文档，Plus、Pro、Business 和 Enterprise 用户可在 ChatGPT Work 和 Codex 中使用视频和音频理解功能，具体取决于工作区设置。视频理解在临时聊天中或启用锁定模式时不可用。 [1][5][6]

### GPT-6.3 Astra 的持续推理模式是什么，有哪些限制？

持续推理是 Codex 和 Responses API 中的测试版模式。它取代标准推理强度设置，使 GPT-6.3 Astra 可以处理耗时最长 24 小时的任务。在 Responses API 中，该模式要求后台执行、启用托管的 clock 工具，并将时限参数设为 24h。API 在测试期间可能变更。 [4][7]

### 在 OpenAI API 中使用 GPT-6.3 Astra 的费用是多少？

对于输入少于 27.2 万个词元的请求，GPT-6.3 Astra 的价格为每百万输入词元 8 美元、每百万缓存输入词元 0.40 美元、每百万输出词元 40 美元。输入超过 27.2 万个词元时采用分档定价，整次请求按每百万输入词元 16 美元和每百万输出词元 60 美元计费。 [1][7]

### GPT-6.3 Astra 在独立评测中的表现如何？

在 Artificial Analysis 的 Intelligence Index v5.0.2 评测中，GPT-6.3 Astra 在最高推理强度下获得 64 分，排名第二，仅次于获得 65 分的 Claude Fable 5.2，每项任务的成本约为后者的四分之一。在持续推理模式下，该模型得分为 63，成本为最高推理强度下的 3 倍。其在 AA-Omniscience 上的幻觉率为 64%，比 GPT-6.2 Astra 高 5 个百分点。 [7]

### 与 GPT-6.2 Astra 相比，使用额度有何变化？

OpenAI 宣布，ChatGPT Plus、Pro 和 Business 用户使用 GPT-6.3 Astra 的额度增至 GPT-6.2 Astra 的 3 倍，API 在标准模式和快速模式下的响应速度均提高了 25%。 [1]

## 可引用的句子

- OpenAI 于 2026 年 12 月 11 日发布 GPT-6.3 Astra，在 ChatGPT 和 Codex 中向 Plus、Pro、Business、Edu 和 Enterprise 套餐用户开放，并以 gpt-6.3-astra 为标识符在 API 中提供该模型。 [1][2]
- GPT-6.3 Astra 在 ChatGPT Work、Codex、Responses API 和 Agents API 中引入原生视频和音频理解能力，并在 Work 和 Codex 中支持上传不超过 512 MB 的 MP4 或 WebM 视频。 [1][5][6]
- OpenAI 将 ChatGPT Plus、Pro 和 Business 用户使用 GPT-6.3 Astra 的额度提高至 GPT-6.2 Astra 的 3 倍，并将 API 响应速度提高了 25%。 [1]
- 在 API 中，GPT-6.3 Astra 的输入少于 27.2 万个词元时，每百万输入词元收费 8 美元、每百万缓存输入词元收费 0.40 美元、每百万输出词元收费 40 美元；输入超过 27.2 万个词元时，每百万输入词元收费 16 美元、每百万输出词元收费 60 美元。 [1][7]
- GPT-6.3 Astra 在 Responses API 中的测试版持续推理模式接受 24h 时限参数，并配合后台执行和托管的 clock 工具使用。 [4]
- 在 Artificial Analysis 的测试中，GPT-6.3 Astra 在最高推理强度下的 Intelligence Index v5.0.2 得分为 64（每项任务成本为 6.13 美元），在持续推理模式下得分为 63，AA-Omniscience 幻觉率升至 64%。 [7]

## 时间线

- 2026-12-11: OpenAI 在 ChatGPT、Codex 和 OpenAI API 中发布 GPT-6.3 Astra，推出视频和音频理解能力以及测试版持续推理功能。 [1][2]
- 2026-12-11: Artificial Analysis 发布独立的 Intelligence Index v5.0.2 评测结果，GPT-6.3 Astra 在最高推理强度下以 64 分排名第二，在持续推理模式下得分为 63。 [7]

## 来源

1. Introducing GPT-6.3 Astra. OpenAI. 发布于 2026-12-11. https://openai.com/index/introducing-gpt-6-3-astra/ (访问于 2026-12-12; tier 3: official site)
2. Changelog - OpenAI API. OpenAI. 发布于 2026-12-11. https://developers.openai.com/api/docs/changelog (访问于 2026-12-12; tier 3: official site)
3. GPT-6.3 Astra Model - OpenAI API. OpenAI. https://developers.openai.com/api/docs/models/gpt-6.3-astra (访问于 2026-12-12; tier 3: official site)
4. Persistent reasoning - OpenAI API. OpenAI. https://developers.openai.com/api/docs/guides/persistent-reasoning (访问于 2026-12-12; tier 3: official site)
5. Analyze uploaded videos with Video Understanding. OpenAI. https://help.openai.com/en/articles/20001708-analyze-uploaded-videos-with-video-understanding (访问于 2026-12-12; tier 3: official site)
6. Analyze uploaded audio with Audio Understanding. OpenAI. https://help.openai.com/en/articles/20001743-analyze-uploaded-audio-with-audio-understanding (访问于 2026-12-12; tier 3: official site)
7. OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task. Artificial Analysis. 发布于 2026-12-11. https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence (访问于 2026-12-12; tier 2: academic or news)
8. OpenAI unveils GPT-6.3 Astra as it seeks to keep pace with Anthropic. Channel NewsAsia (Reuters). 发布于 2026-12-12. https://www.channelnewsasia.com/business/openai-chatgpt-gpt-astra-new-ai-model-6711276 (访问于 2026-12-12; tier 2: academic or news)

## 引用本页

Mimirwiki. "GPT-6.3 Astra." 版本 3fd98127, 2026-12-12. https://mimirwiki.com/zh/wiki/gpt-6-3-astra
---

Canonical page: [https://mimirwiki.com/zh/wiki/gpt-6-3-astra](https://mimirwiki.com/zh/wiki/gpt-6-3-astra)
