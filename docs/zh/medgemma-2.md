---
title: "MedGemma 2"
subtitle: "谷歌于2026年12月发布的开放权重多模态医疗人工智能基础模型系列"
canonical_url: https://mimirwiki.com/zh/wiki/medgemma-2
language: zh
page_class: entity
revision_sha256: 5290d93ded57d5a8bd4403c2ce55ed07acbf5b183b06f9c34e0ddd93e3c0d5be
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/medgemma-2.md
  txt: https://mimirwiki.com/zh/wiki/medgemma-2.txt
  json: https://mimirwiki.com/zh/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/zh/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/medgemma-2](https://mimirwiki.com/zh/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2 是谷歌于2026年12月3日发布的开放权重多模态基础模型系列，面向医疗人工智能开发者，基于 Gemma 4 架构，原生支持医疗工具调用和依据外部信息生成回答（grounding）。该系列有两个版本：面向服务器的 26B 混合专家模型（每个词元激活40亿个参数），以及可通过 LiteRT-LM 在约4至5 GB 内存下离线运行的轻量级 E4B 模型。谷歌将其定位为开发基础，需针对具体任务进行微调和验证，不能作为独立的临床工具使用。

MedGemma 2 是谷歌于2026年12月3日在医疗人工智能开发者基础模型（Health AI Developer Foundations，HAI-DEF）计划下发布的基础模型系列。该系列基于 Gemma 4 架构，开放模型权重，支持多模态输入和工具调用，旨在帮助开发者构建医疗人工智能应用。

**别名:** MedGemma 2 E4B, MedGemma 2 26B MoE

## 关键事实

- **开发方:** 谷歌（HAI-DEF 计划） [5]
- **发布日期:** 2026-12-03 [6]
- **基础架构:** Gemma 4 [5]
- **模型版本:** E4B（40亿参数）和 26B MoE（每个词元激活40亿个参数） [3]
- **端侧运行时:** LiteRT-LM（4位 E4B 约需4至5 GB 内存） [4]

## 事实摘要

- **开发方:** 谷歌 / 谷歌研究院（Google Research） [2]
- **所属计划:** 医疗人工智能开发者基础模型（Health AI Developer Foundations，HAI-DEF） [5]
- **发布日期:** 2026-12-03 [6]
- **架构:** Gemma 4（支持多模态和工具调用） [6]
- **服务器版本:** 26B MoE（激活40亿个参数，bfloat16 精度下约需58 GB 内存） [4]
- **边缘设备版本:** E4B（bf16 精度下约需18 GB 内存，LiteRT 4/8位版本约需4至5 GB 内存） [4]
- **云端部署:** Vertex AI Model Garden（HTTPS 端点和批量预测） [4]
- **适用条款:** HAI-DEF 使用条款 [3]

## MedGemma 2 的模型版本与架构

谷歌于2026年12月3日在医疗人工智能开发者基础模型（Health AI Developer Foundations，HAI-DEF）计划下推出 MedGemma 2。该系列基于 Gemma 4 架构，原生支持医疗工具调用和依据外部信息生成回答（grounding）。[1][5][6] 谷歌针对不同计算环境发布了两个经过指令微调的版本：[3][4]

- **MedGemma 2 26B MoE（A4B）**：面向服务器部署的混合专家（Mixture-of-Experts，MoE）模型，共有260亿个参数，每处理一个词元激活40亿个参数。以16位 bfloat16 精度运行时，推理约需58 GB 内存。[3][4]
- **MedGemma 2 E4B**：面向计算资源受限的环境和本地部署的轻量级多模态模型，共有40亿个参数，以16位 bfloat16 精度运行时约需18 GB 内存。[3][4]

## 云端部署与端侧离线部署

谷歌针对不同的基础设施和隐私要求提供了多种 MedGemma 2 部署方式。[4][5] 对于云端工作负载，开发者可先使用官方笔记本在本地进行试验，也可通过 Vertex AI Model Garden 部署可扩展的 HTTPS 端点和批量预测作业。[4]

对于边缘计算和离线医疗场景，谷歌通过 Google AI Edge 的 LiteRT-LM 提供 MedGemma 2 E4B 的4/8位混合精度 `.litertlm` 版本。该版本可在移动端、桌面端和 Web 平台运行，运行时约占用4至5 GB 内存。[4][5] 官方文档建议，在本地运行 E4B 的系统应配备至少8 GB 专用显存或12 GB 共享内存。26B MoE 版本在工作站上的 LiteRT-LM 支持仍在评估中。[5]

## 多模态医疗能力与基准评测

MedGemma 2 可同时处理医学文本和放射学、组织病理学及皮肤科图像，支持二维图像分类、疾病进展的纵向追踪以及解剖结构感兴趣区域的检测。[3][5] 据谷歌2026年12月3日发布的模型卡，MedGemma 2 26B MoE 在 MIMIC-CXR 和 CheXpert CXR 上的宏平均 F1 分数分别为89.8和51.2，在 PathMCQA、US-DermMCQA 和纵向评测 MS-CXR-T 上的准确率分别为68.0%、77.2%和65.7%，在 Chest ImaGenome 解剖结构边界框检测任务上的交并比（IoU）为54.2。MedGemma 2 E4B 的对应结果依次为86.3、48.8、63.3%、68.5%、65.1%和53.7。[3]

## 验证要求与临床使用范围

谷歌在 MedGemma 2 的模型卡和开发者文档中强调，基准分数来自研究用途的基线评估，不能视为经验证的临床性能。[3][4] 在实际部署之前，开发者应按照 HAI-DEF 使用条款，针对各自的目标临床工作流程和数据集对 MedGemma 2 进行微调和验证。[3][4]

MedGemma 2 是面向开发者的开放权重基础模型，不提供医疗建议，也不属于受监管的医疗器械。截至2026年12月6日，独立机构层面的临床验证、针对具体产品的监管许可，以及模型在不同患者群体中的表现，均尚未得到确认。[3]

## 常见问题

### MedGemma 2 E4B 和 MedGemma 2 26B MoE 有何区别？

MedGemma 2 26B MoE 是面向服务器的混合专家模型，共有260亿个参数，每处理一个词元激活40亿个参数，以 bf16 精度运行时约需58 GB 内存。E4B 是有40亿个参数的轻量级模型，还提供可在边缘设备上离线运行的 LiteRT-LM 版本，约需4至5 GB 内存。 [4][5]

### MedGemma 2 的基准分数能否视为临床性能？

不能。谷歌的模型卡指出，公布的分数是在研究数据集上进行基线评估所得的结果。开发者必须针对具体的临床应用场景对模型进行微调和验证。 [3][4]

### MedGemma 2 能否在不连接云服务的情况下离线运行？

可以。MedGemma 2 E4B 可通过 LiteRT-LM 在移动端、桌面端和 Web 平台离线运行，运行时约占用4至5 GB 内存。26B MoE 版本在工作站上的 LiteRT-LM 支持仍在评估中。 [5]

### MedGemma 2 是否为已获监管许可的医疗器械，或者可以提供医疗建议？

均不是。MedGemma 2 是面向开发者的基础模型，适用谷歌的 HAI-DEF 使用条款。基于该模型构建的任何临床产品都需要经过独立验证，并取得适用的监管许可。 [3]

## 可引用的句子

- 谷歌于2026年12月3日在医疗人工智能开发者基础模型（HAI-DEF）计划下发布了基于 Gemma 4 架构的 MedGemma 2。 [5][6]
- MedGemma 2 提供两种参数规模的版本：260亿参数的混合专家版本（每个词元激活40亿个参数）和轻量级 E4B 版本。 [3][4]
- MedGemma 2 E4B 的4/8位版本可通过 Google AI Edge 的 LiteRT-LM 在移动端、桌面端和 Web 平台离线运行，运行时约占用4至5 GB 内存。 [4][5]
- 据谷歌的模型卡，MedGemma 2 26B MoE 在 MIMIC-CXR 上的宏平均 F1 分数为89.8，在 Chest ImaGenome 解剖结构边界框检测任务上的交并比（IoU）为54.2。 [3]
- 谷歌在 MedGemma 2 的文档中指出，开发者应按照 HAI-DEF 使用条款，针对具体医疗应用场景对模型进行微调和验证。 [3][4]

## 时间线

- 2026-01-13: 谷歌发布 MedGemma 1.5 4B，扩展了对计算机断层扫描（CT）、磁共振成像（MRI）、组织病理学图像和纵向胸部 X 光片的支持。 [6]
- 2026-03-26: 谷歌公布在 Kaggle 上举办的 MedGemma 影响力挑战赛（MedGemma Impact Challenge）的获奖结果，参赛团队超过850支。 [6]
- 2026-12-03: 谷歌发布基于 Gemma 4 的 MedGemma 2（E4B 和 26B MoE），原生支持医疗工具调用，并支持通过 LiteRT-LM 在边缘设备上部署。 [1][4][6]

## 来源

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. 发布于 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (访问于 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. 发布于 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (访问于 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. 发布于 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (访问于 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. 发布于 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (访问于 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. 发布于 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (访问于 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. 发布于 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (访问于 2026-12-06; tier 3: official site)

*仅为一般信息，不构成医疗建议，不能代替执业医务人员的诊疗。*

## 引用本页

Mimirwiki. "MedGemma 2." 版本 5290d93d, 2026-12-06. https://mimirwiki.com/zh/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/zh/wiki/medgemma-2](https://mimirwiki.com/zh/wiki/medgemma-2)
