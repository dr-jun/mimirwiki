---
title: "Kanana-2-o-1.3b"
subtitle: "Kakao 的轻量级端侧全模态 AI 模型，可处理文本、图像和音频并以文本作答"
canonical_url: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
language: zh
page_class: entity
revision_sha256: ccd2b9238d48ecc7684bed8de65034d01bc922e5f4d80507ddca6f6c80c4b41c
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/kanana-2-o-1-3b
  ko: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
  ja: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
  es: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
  de: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
  fr: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
  pt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  it: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b](https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b)

# Kanana-2-o-1.3b

> Kanana-2-o-1.3b 是 Kakao 于 2026 年 12 月 11 日依据 Kanana 开放许可证发布的轻量级端侧全模态模型，同期发布的还有 W4A16 4 位量化版本和用于推测解码的 DFlash2 草稿模型。它由 Kakao 的 12.9 亿参数语言模型和轻量级视觉、音频编码器等组件组成，共有 15.3 亿个参数，支持韩英流式语音转写与翻译、最多 7 人且最长 20 分钟的说话人区分，以及工具调用。

Kanana-2-o-1.3b 是 Kakao 于 2026 年 12 月 11 日在 Hugging Face 上依据 Kanana 开放许可证发布的轻量级端侧全模态 AI 模型。其语言、视觉和音频组件合计约有 15.3 亿个参数，支持韩语和英语，可组合接收文本、图像及音频输入，并生成文本输出。

**别名:** kanana-2-o-1.3b, Kakao Kanana-2-o-1.3b

## 关键事实

- **开发者:** Kakao 公司 [1]
- **发布日期:** 2026-12-11（Hugging Face） [1]
- **参数总量:** 15.3 亿（含 12.9 亿参数的大语言模型及视觉、音频编码器） [3]
- **输入与输出模态:** 输入为文本、图像和音频，输出为文本 [3]
- **许可证:** Kanana 开放许可证（有条件允许商用） [4]

## 事实摘要

- **模型名称:** Kanana-2-o-1.3b [3]
- **开发者:** Kakao 公司 [1]
- **发布日期:** 2026-12-11 [1]
- **支持语言:** 韩语、英语 [3]
- **参数总量:** 15.3 亿（大语言模型 12.9 亿，编码器 2.385 亿） [3]
- **已发布版本:** 基础版（BF16）、W4A16 4 位量化版、DFlash2 草稿模型 [1]
- **多说话人自动语音识别:** 最多 7 名说话人，音频最长 20 分钟 [3]
- **许可证:** Kanana 开放许可证（日期为 2025-07-17） [4]
- **模型仓库:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## Kanana-2-o-1.3b 的架构与已发布版本

Kakao 于 2026 年 10 月在 if(kakao)26 上公布路线图，并先后于同年 10 月和 12 月单独发布视觉编码器和音频编码器，随后于 2026 年 12 月 11 日在 Hugging Face 上发布 Kanana-2-o-1.3b。[1][2][3] 该模型由五个模块组成，参数总量为 15.3 亿，设计用于在智能手机及其他资源受限设备上本地运行，无需将照片或录音传送到外部服务器。[1][3]

| 组件 | 模块名称 | 参数量 |
| --- | --- | --- |
| 语言模型 | kanana-2-1.3b-instruct | 12.9 亿 |
| 视觉编码器 | kanana-2-vision-encoder-tiny | 9870 万 |
| 视觉投影模块 | 2×2 图像块合并器（MLP） | 680 万 |
| 音频编码器 | kanana-2-audio-encoder-tiny | 1.22 亿 |
| 音频投影模块 | 一维 C-Abstractor | 1100 万 |
| 合计 | Kanana-2-o-1.3b | 15.3 亿 |

除 BF16 基础权重外，Kakao 还发布了 4 位量化分支（`w4a16`）和辅助分支 `dflash2`。前者将内存占用降至约三分之一，后者提供用于推测解码的草稿模型，以加快生成速度。[1][3][5][6]

## Kanana-2-o-1.3b 的全模态能力与语音功能

Kanana-2-o-1.3b 可在一次请求中同时处理文本、图像和音频，并以韩语或英语生成文本回复。[1][3] 例如，用户可以在提交一张告示照片时附上语音提问，让模型结合图像和语音理解问题，也可以输入文字指令，要求模型处理指定的音频片段。[1][3]

根据 Hugging Face 上的官方模型卡，Kanana-2-o-1.3b 支持流式语音转文字（STT）和韩英翻译，可在持续接收音频时分段输出文本。它还支持多说话人自动语音识别（ASR），可为最多 7 名说话人、最长 20 分钟的音频生成带说话人标签和时间戳的转写文本。文字或语音请求均可通过 OpenAI 工具接口触发函数或工具调用。[3] 该模型可通过 Hugging Face Transformers（`trust_remote_code=True`）加载，也可使用 vLLM 部署。[3]

## Kanana-2-o-1.3b 的评测结果与韩语语音基准

Kakao 在 2026 年 12 月 11 日的发布公告中称，公司使用涵盖 6 个领域的 52 项基准对 Kanana-2-o-1.3b 进行了评测。在 Kakao 的对比中，该模型在韩语图像理解方面平均得分为 74.1，比 Naver 的 HyperCLOVAX-SEED-Omni-8B 高 13.1 分，在韩语音频理解方面平均得分为 65.6，比 Krafton 的 Raon-Speech-9B 高 0.3 分。[1]

官方模型卡引用了两篇韩语语音评测论文。一篇介绍 KVoiceBench、KOpenAudioBench 和 KMMAU（arXiv:2605.27984），涵盖韩语口语问答和音频理解，共有 12,345 个样本。另一篇介绍 KoALa-Bench（arXiv:2604.19782），发表于 EMNLP 2026，涵盖韩语语音理解、忠实性、韩国文化及韩国大学修学能力考试（CSAT）听力题等六项任务。[3][7][8]

## Kanana-2-o-1.3b 的许可条款与待核实事项

Kanana-2-o-1.3b 根据日期为 2025 年 7 月 17 日的《Kanana 开放许可协议》分发。协议授予一项非独占、全球适用、免许可费的有限许可，允许使用、修改和再分发模型，条件是遵守 Kakao 的《负责任 AI 指南》、保留声明、标明修改，并在相关界面或文档中显示“Powered by Kanana”。[4] 根据协议第 4.1 条，通过 API 或云服务向第三方提供或转售模型访问权限、将模型嵌入面向第三方的系统集成或本地部署方案，或者向第三方提供或转售嵌入该模型的端侧产品，均须另行取得 Kakao 的商业许可。对于第 4.1 条所列情形以外的用途，第 4.2 条允许使用该模型开发和运营自有服务，无需另行取得商业许可。[4] Kakao 不主张对生成内容享有任何权利。[4]

截至 2026 年 12 月 12 日，仍有以下事项有待核实：不同智能手机上的推理速度、内存占用和电池耗电量的独立实测结果，模型在实际处理长录音和韩语地方方言时的表现，以及具体商业模式是否需要另行取得商业许可。[1][3][4]

## 常见问题

### Kanana-2-o-1.3b 支持哪些输入和输出？

Kanana-2-o-1.3b 支持韩语和英语，可单独接收文本、图像或音频，也可在一次请求中接收多种输入，并以文本作答。它支持文档和照片理解、流式语音转写与翻译、多说话人转写，以及通过文字或语音调用工具。 [1][3]

### Kanana-2-o-1.3b 为端侧部署提供了哪些版本？

Kakao 发布了 15.3 亿参数的 BF16 基础权重，以及将内存占用降至约三分之一的 W4A16 4 位量化分支和通过推测解码加快生成速度的 DFlash2 草稿模型分支。 [1][5][6]

### Kanana-2-o-1.3b 的多说话人转写有哪些限制？

根据 Kakao 的官方模型卡，Kanana-2-o-1.3b 支持带说话人标签和时间戳的多说话人自动语音识别，可处理最多 7 人参与、最长 20 分钟的对话。 [3]

### 根据 Kanana 开放许可证，Kanana-2-o-1.3b 可以商用吗？

可以，但须满足条件。第 4.2 条允许在遵守署名和负责任 AI 规定的前提下，使用 Kanana-2-o-1.3b 开发和运营自有服务，无需另行取得商业许可。根据第 4.1 条，通过 API、云服务、系统集成、本地部署方案或嵌入模型的端侧产品向第三方提供或转售该模型，须另行取得 Kakao 的商业许可。 [4]

### Kanana-2-o-1.3b 的韩语音频评测引用了哪些基准？

Kakao 称评测涵盖 6 个领域的 52 项基准，其中韩语图像理解得分为 74.1，韩语音频理解得分为 65.6。其 Hugging Face 模型卡引用了 KVoiceBench、KOpenAudioBench、KMMAU（arXiv:2605.27984）和 KoALa-Bench（arXiv:2604.19782）。 [1][3][7][8]

## 可引用的句子

- Kakao 于 2026 年 12 月 11 日在 Hugging Face 上发布了端侧全模态模型 Kanana-2-o-1.3b。该模型接收文本、图像和音频输入，并生成文本输出。 [1][3]
- Kanana-2-o-1.3b 共有 15.3 亿个参数，由 12.9 亿参数的 kanana-2-1.3b-instruct 语言模型、轻量级视觉编码器（9870 万参数）、轻量级音频编码器（1.22 亿参数）以及投影模块组成。 [3]
- 除 BF16 基础权重外，Kakao 还发布了将内存占用降至约三分之一的 W4A16 4 位量化分支，以及用于推测解码的 DFlash2 草稿模型分支。 [1][5][6]
- Kanana-2-o-1.3b 支持韩英流式语音转写与翻译，也支持对最多 7 名说话人、最长 20 分钟的音频进行说话人区分。 [3]
- 在 Kakao 涵盖 6 个领域、共 52 项基准的评测中，Kanana-2-o-1.3b 的韩语图像理解平均得分为 74.1，韩语音频理解平均得分为 65.6。 [1]
- 根据 Kanana 开放许可证，使用该模型运营自有服务无需另行取得商业许可。通过 API、云服务、系统集成、本地部署方案或嵌入模型的端侧产品向第三方提供或转售该模型，须另行取得 Kakao 的商业许可。 [4]

## 时间线

- 2025-07-17: Kakao 为适用于 Kanana 模型发布的《Kanana 开放许可协议》标注日期。 [4]
- 2026-10: Kakao 在 if(kakao)26 上公布全模态模型开源路线图，并发布视觉编码器。 [1]
- 2026-12: Kakao 在集成式全模态模型发布前单独发布音频编码器。 [1]
- 2026-12-11: Kakao 在 Hugging Face 上发布 Kanana-2-o-1.3b 的 BF16、W4A16 和 DFlash2 分支，并同期发表一篇技术博客文章。 [1][2][3]

## 来源

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. 发布于 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (访问于 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. 发布于 2026-12-11. https://tech.kakao.com/posts/853 (访问于 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). 发布于 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (访问于 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. 发布于 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (访问于 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). 发布于 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (访问于 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). 发布于 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (访问于 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. 发布于 2026-05-27. https://arxiv.org/abs/2605.27984 (访问于 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. 发布于 2026-03-30. https://arxiv.org/abs/2604.19782 (访问于 2026-12-12; tier 2: academic or news)

## 引用本页

Mimirwiki. "Kanana-2-o-1.3b." 版本 ccd2b923, 2026-12-12. https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b](https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b)
