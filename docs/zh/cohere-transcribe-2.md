---
title: "Cohere Transcribe 2"
subtitle: "Cohere 推出的开放权重自动语音识别模型系列，采用 Apache 2.0 许可证，支持词级时间戳"
canonical_url: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
language: zh
page_class: entity
revision_sha256: 8de9fa650f751876ceb02f467a399a72cfd2c6e3faf5c91f61de44ed0ab6d0dc
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/zh/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/zh/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/zh/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/cohere-transcribe-2](https://mimirwiki.com/zh/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere Transcribe 2 是 2026 年 12 月 7 日按 Apache 2.0 许可证发布的语音识别模型系列，包括 20 亿参数的基础版（cohere-transcribe-2.0）和 4.5 亿参数的 Nano 版（cohere-transcribe-2.0-nano）。两款模型均可转写包括韩语在内的 14 种语言，在同一次编码器前向计算中生成分辨率为 10 毫秒的词级时间戳，并提供逐字转写和精简转写两种模式。据 Cohere 报告，基础版和 Nano 版的英语词错误率（WER）分别为 4.39% 和 5.22%。

Cohere Transcribe 2 是 Cohere 于 2026 年 12 月 7 日按 Apache 2.0 许可证发布的开放权重自动语音识别（ASR）模型系列。该系列包括 20 亿参数的基础模型（cohere-transcribe-2.0）和 4.5 亿参数的轻量模型（cohere-transcribe-2.0-nano），支持包括韩语在内的 14 种语言，并提供自动语言检测和词级时间戳。

**别名:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## 关键事实

- **发布日期:** 2026-12-07 [1]
- **模型规模:** 20 亿参数（基础版）和 4.5 亿参数（Nano 版） [3]
- **许可证:** Apache 2.0 [3]
- **支持的语言:** 14 种语言（包括韩语） [3]
- **报告的英语词错误率:** 4.39%（基础版）/ 5.22%（Nano 版） [1]

## 事实摘要

- **开发者:** Cohere / Cohere Labs [5]
- **发布日期:** 2026-12-07 [1]
- **模型标识符:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **参数量:** 20 亿（基础版）、4.5 亿（Nano 版，论文摘要约为 5 亿） [3]
- **许可证:** Apache 2.0（开放权重，并提供 API） [3]
- **语言:** 14 种语言（英语、韩语、日语、中文、阿拉伯语，其余 9 种为欧洲语言及越南语） [3]
- **时间戳精度:** 词级，分辨率为 10 毫秒（无需单独的对齐器） [7]
- **API 文件大小上限:** 25 MB（FLAC、MP3、MPEG、MPGA、OGG、WAV） [3]

## Cohere Transcribe 2 的模型版本与许可

Cohere 于 2026 年 12 月 7 日发布 Cohere Transcribe 2，在 Hugging Face 上按 Apache 2.0 许可证开放模型权重，并通过 Cohere 的音频转写（Audio Transcriptions）端点提供托管 API，还支持通过 Model Vault 进行专用部署。[1][3][4][5][6] 该系列包含两款输入音频、输出文本的模型，采用相同的 API 架构定义。`cohere-transcribe-2.0`（20 亿参数）面向会议、媒体、嘈杂环境及远场录音等需要高准确率的转写场景。`cohere-transcribe-2.0-nano`（4.5 亿参数，技术论文摘要中取整为约 5 亿）面向笔记本电脑、手机、边缘设备及高吞吐量工作负载。[2][3][7]

## Cohere Transcribe 2 的功能、支持语言与局限

Cohere Transcribe 2 和 Transcribe 2 Nano 均支持 14 种语言：英语、法语、德语、意大利语、西班牙语、葡萄牙语、希腊语、荷兰语、波兰语、普通话、日语、韩语、越南语和阿拉伯语。[3] API 接受最大 25 MB 的 FLAC、MP3、MPEG、MPGA、OGG 和 WAV 音频文件。[3]

相较于第一代模型 `cohere-transcribe-03-2026`，新模型可在同一次编码器前向计算中直接生成分辨率为 10 毫秒的词级起止时间戳，无需单独的对齐器。新模型还支持自动语言检测（`language=auto`），并提供逐字转写（`verbatim`）和精简转写（`clean`）两种模式，分别保留口语中的不流畅成分和去除填充词。[2][7] 编码器的时间戳预测头还支持单独执行强制对齐。[7] 据 Cohere 官方文档，Cohere Transcribe 模型专用于语音到文本的转写，不提供说话人分离或语音翻译功能。[3]

## Cohere Transcribe 2 公布的基准测试结果与吞吐量

据 Cohere 于 2026 年 12 月 7 日发布的博客文章和技术报告，`cohere-transcribe-2.0` 在 Hugging Face Open ASR Leaderboard 的七个公开英语数据集上的平均词错误率（WER）为 4.39%，较 `cohere-transcribe-03-2026` 的 6.26% 下降了 1.87 个百分点，错误数减少约 30%。[1][2] `cohere-transcribe-2.0-nano` 的参数量约为基础版的四分之一，报告的英语词错误率为 5.22%。[1][2]

据 Cohere 报告，在 Open ASR Leaderboard 的六种欧洲语言上，20 亿参数版和 Nano 版的平均词错误率分别为 2.55% 和 3.77%。在 FLEURS 的 14 种语言上，20 亿参数版的平均词错误率为 2.99%。[1] Cohere 的技术论文称，通过在 vLLM 中将多帧打包后送入编码器处理，其吞吐量达到其他支持词级时间戳的开放 ASR 模型的 4 至 7 倍。[7] 由于不同语言的评估指标存在差异，英语词错误率无法直接用于衡量韩语转写的准确性。[1][3]

## 截至 2026 年 12 月尚未验证的项目

截至 2026 年 12 月 8 日，已公布的准确率、强制对齐（FA-Bench）和 vLLM 吞吐量指标均来自 Cohere 自己的发布材料和技术报告。[1][7] 独立第三方能否复现这些结果、韩语转写在实际生产环境中使用不同麦克风并处理不同领域内容时的准确率，以及 Transcribe 2 Nano 在各类具体消费级硬件上的端侧实测延迟，均尚未得到确认。[1][7]

## 常见问题

### Cohere Transcribe 2 与 Transcribe 2 Nano 有何区别？

Cohere Transcribe 2（cohere-transcribe-2.0）有 20 亿参数，以尽可能提高转写准确率为目标，报告的英语词错误率为 4.39%。Transcribe 2 Nano（cohere-transcribe-2.0-nano）有 4.5 亿参数，面向笔记本电脑、手机、边缘设备及大批量转写任务，报告的英语词错误率为 5.22%。两款模型支持相同的 14 种语言，并提供相同的时间戳功能。 [1][2][3]

### Cohere Transcribe 2 支持韩语和词级时间戳吗？

支持。20 亿参数版和 Nano 版均支持包括韩语在内的 14 种语言及自动语言检测，并可在同一次编码器前向计算中生成分辨率为 10 毫秒的词级起止时间戳。 [2][3][7]

### Cohere Transcribe 2 支持说话人分离或语音翻译吗？

不支持。据 Cohere 官方文档，Transcribe 系列是专用的自动语音识别模型，不提供说话人分离或语音翻译功能。 [3]

### 可以依据开放许可证自行部署 Cohere Transcribe 2 吗？

可以。cohere-transcribe-2.0 和 cohere-transcribe-2.0-nano 均在 Hugging Face 上按 Apache 2.0 许可证开放权重，支持使用 vLLM 部署推理服务。Cohere 也提供托管 API。 [3][5][6][7]

## 可引用的句子

- 2026 年 12 月 7 日，Cohere 按 Apache 2.0 许可证发布了 cohere-transcribe-2.0（20 亿参数）和 cohere-transcribe-2.0-nano（4.5 亿参数）。 [1][3][5][6]
- Cohere Transcribe 2 的两款模型均支持包括韩语在内的 14 种语言、自动语言检测、逐字转写和精简转写模式，以及分辨率为 10 毫秒的词级时间戳。 [2][3][7]
- 据 Cohere 报告，在七个英语数据集上，Transcribe 2 的平均词错误率为 4.39%，Transcribe 2 Nano 为 5.22%，cohere-transcribe-03-2026 为 6.26%。 [1][2]
- Cohere 的技术论文报告称，在 vLLM 中运行时，其吞吐量为其他支持词级时间戳的开放 ASR 模型的 4 至 7 倍，并指出该模型可单独执行强制对齐。 [7]
- Cohere 的音频转写 API 接受最大 25 MB 的 FLAC、MP3、MPEG、MPGA、OGG 和 WAV 文件。 [3]

## 时间线

- 2026-03-01: Cohere 发布第一代语音识别模型 cohere-transcribe-03-2026，参数量为 20 亿。 [3]
- 2026-07-01: Cohere 发布 cohere-transcribe-arabic-07-2026，这是基于第一代模型针对阿拉伯语微调的版本。 [3]
- 2026-12-07: Cohere 按 Apache 2.0 许可证发布 Cohere Transcribe 2（20 亿参数）和 Transcribe 2 Nano（4.5 亿参数），支持词级时间戳和自动语言检测，并同时发布技术报告。 [1][2][7]

## 来源

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. 发布于 2026-12-07. https://cohere.com/blog/transcribe-2 (访问于 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. 发布于 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (访问于 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. 发布于 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (访问于 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. 发布于 2026-12-07. https://docs.cohere.com/v2/docs/models (访问于 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). 发布于 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (访问于 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). 发布于 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (访问于 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. 发布于 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (访问于 2026-12-08; tier 2: academic or news)

## 引用本页

Mimirwiki. "Cohere Transcribe 2." 版本 8de9fa65, 2026-12-08. https://mimirwiki.com/zh/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/zh/wiki/cohere-transcribe-2](https://mimirwiki.com/zh/wiki/cohere-transcribe-2)
