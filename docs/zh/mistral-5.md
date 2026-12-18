---
title: "Mistral 5"
subtitle: "Mistral AI的NemoChonk开源多模态MoE模型家族，以Nano和Flash版本预览发布"
canonical_url: https://mimirwiki.com/zh/wiki/mistral-5
language: zh
page_class: entity
revision_sha256: 637f78aa33aa5a4fa982a86738604e074779c899a0c506554cc2f1e836da51c2
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/mistral-5.md
  txt: https://mimirwiki.com/zh/wiki/mistral-5.txt
  json: https://mimirwiki.com/zh/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/zh/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/zh/wiki/mistral-5](https://mimirwiki.com/zh/wiki/mistral-5)

# Mistral 5

> 通过Nemotron联盟与NVIDIA联合预训练，两个预览模型均接受文本和图像输入、产生文本输出、支持100万token上下文窗口，并提供可调节的推理计算量（低、高、最大）。Mistral 5 Nano拥有952亿总参数和67亿激活参数，可在单个H100或H200 GPU上运行；而Mistral 5 Flash扩展至4221亿总参数和241亿激活参数。两者均采用Mistral 5生态系统开源权重许可证，对于提供Model-as-a-Service服务或连续12个月总收入超过10亿美元的组织，需要单独的商业协议。

Mistral 5（也被称为NemoChonks）是由法国AI公司Mistral AI于2026年12月17日预览发布的一系列开源多模态混合专家（MoE）AI模型，首发包含Mistral 5 Nano和Mistral 5 Flash。

**别名:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, 米斯特拉尔 5

## 关键事实

- **开发者:** Mistral AI（通过Nemotron联盟与NVIDIA联合预训练） [2]
- **预览发布日期:** 2026年12月17日（Nano与Flash预览版） [1]
- **Mistral 5 Nano 规模:** 95.2B 总参数 / 6.7B 激活参数（1x H100 或 H200） [2]
- **Mistral 5 Flash 规模:** 422.1B 总参数 / 24.1B 激活参数（8x H100 / 4x H200 / 2x B200 或 B300） [3]
- **上下文与模态:** 1M token上下文窗口；支持文本和图像输入，文本输出 [2]

## 事实摘要

- **开发者:** Mistral AI（与NVIDIA合作） [1]
- **预览日期:** 2026年12月17日 [1]
- **预览模型:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **架构:** 混合专家（MoE）, n4-v6分词器（约262k词表） [2]
- **上下文窗口:** 1,000,000 token [2]
- **许可证:** Mistral 5生态系统开源权重许可证（修改版MIT） [4]

## 概述与2026年12月预览

2026年12月17日，法国AI实验室Mistral AI宣布预览其Mistral 5模型家族（官方昵称为NemoChonks），并发布了Mistral 5 Nano和Mistral 5 Flash的开源权重[1][6]。这两个模型通过Nemotron联盟与NVIDIA联合预训练，旨在以比竞争开源前沿模型更小的激活参数规模，提供前沿级的推理和编码能力[1][2][3]。TechCrunch的独立报道援引Mistral科学副总裁Pierre Stock的话称，此次发布是在Mistral Flash 4发布四个月后推出的，旨在针对包括DeepSeek在内的中国主要AI实验室展开开源权重竞争[6]。

## 模型架构与规格

Mistral 5的两个预览版本均采用稀疏混合专家（MoE）架构，配有n4-v6分词器（约26,2000词表），接受文本和图像输入并输出文本，支持100万token上下文窗口，并提供请求级别的推理计算控制（低、高、最大，默认高）[2][3]。Mistral 5 Nano Preview（NemoChonk-Nano-95B-A7B-Preview）包含952亿总参数和67亿激活参数（采用MXFP4精度），其尺寸适合在单张NVIDIA H100或H200 GPU上运行[2]。Mistral 5 Flash Preview（NemoChonk-Flash-422B-A24B-Preview）扩展至4221亿总参数和241亿激活参数，面向8x H100、4x H200、2x B200或2x B300硬件上的智能体与多步编码工作负载[3]。Mistral还发布了一个专属的GitHub仓库，支持两个预览检查点的自托管部署[5]。

## Mistral 5生态系统开源权重许可证

与宽松的Apache 2.0发布不同，Mistral 5预览版采用Mistral 5 Ecosystem Open-Weight License（修改版MIT许可证）分发[4]。该许可证允许大多数开发者免费使用、修改、微调和分发，但如果被许可方或其关联公司运营Model-as-a-Service业务（通过API或由第三方控制输入、参数或训练数据的托管端点公开模型），或者在任何连续12个月内总收入超过10亿美元，则在使用前必须获得Mistral的单独商业许可证[4]。该许可证将模型功能完全嵌入特定功能中的最终用户产品从Model-as-a-Service定义中排除，并允许根据各自的条款通过Mistral自身的托管服务进行使用[4]。

## 未确认的细节与开放性问题

截至2026年12月18日，Mistral AI尚未公布最终预览后Mistral 5检查点的通用可用性发布日期[1][2][3]。跨不同硬件配置的独立第三方基准测试测量以及根据修改后的开源权重许可证作出的组织特定法律判定尚待确认[4][6]。

## 常见问题

### Mistral 5 Nano和Mistral 5 Flash有什么区别？

Mistral 5 Nano拥有95.2B总参数和6.7B激活参数，适合单张H100或H200 GPU；而Mistral 5 Flash拥有422.1B总参数和24.1B激活参数，旨在应对多GPU设置下更重的智能体和编码工作负载。 [2][3]

### Mistral 5预览模型支持哪些输入和上下文长度？

Mistral 5 Nano和Mistral 5 Flash均接受文本和图像输入、生成文本输出、支持100万token上下文窗口，并允许每个请求采用低、高或最大的推理计算量。 [2][3]

### 谁与Mistral AI合作进行了Mistral 5的预训练？

Mistral AI通过Nemotron联盟与NVIDIA联合预训练了Mistral 5 Nano Preview和Mistral 5 Flash Preview。 [1][2][3]

### 任何公司都可以免费自托管Mistral 5吗？

大多数开发者可以在Mistral 5 Ecosystem Open-Weight License下免费使用和修改权重，但Model-as-a-Service提供商以及连续12个月总收入超过10亿美元的组织必须从Mistral获取单独的商业许可证。 [4]

## 可引用的句子

- Mistral AI于2026年12月17日推出了Mistral 5（NemoChonk）预览家族，发布了Mistral 5 Nano和Mistral 5 Flash的开源权重，并通过Nemotron联盟与NVIDIA联合预训练。 [1][2][3]
- Mistral 5 Nano Preview拥有95.2B总参数和6.7B激活参数并在一个H100或H200 GPU上运行，而Mistral 5 Flash Preview拥有422.1B总参数和24.1B激活参数。 [2][3]
- 两个预览模型均支持1M token上下文窗口、文本和图像输入与文本输出、n4-v6分词器（约262k词表），以及可调节的低/高/最大推理计算量。 [2][3]
- Mistral 5 Ecosystem Open-Weight License是一个修改版的MIT许可证，要求Model-as-a-Service提供商或连续12个月总收入超过10亿美元的被许可方签署单独的商业协议。 [4]

## 时间线

- 2026-12-17: Mistral AI在其博客、Hugging Face和GitHub上公布了Mistral 5 Nano和Mistral 5 Flash预览版（NemoChonks）。 [1][2][3][5][6]

## 来源

1. Mistral 5. Nano and Flash. Mistral AI. 发布于 2026-12-17. https://mistral.ai/news/mistral-5/ (访问于 2026-12-18; tier 3: official site)
2. Mistral 5 Nano - NemoChonk 95B (Preview) 模型卡. Mistral AI (Hugging Face). 发布于 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (访问于 2026-12-18; tier 3: official site)
3. Mistral 5 Flash Preview (NemoChonk 422B) 模型卡. Mistral AI (Hugging Face). 发布于 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (访问于 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (访问于 2026-12-18; tier 3: official site)
5. Mistral5-NemoChonk-Preview 官方仓库. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (访问于 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. 发布于 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (访问于 2026-12-18; tier 2: academic or news)

## 引用本页

Mimirwiki. "Mistral 5." 版本 637f78aa, 2026-12-18. https://mimirwiki.com/zh/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/zh/wiki/mistral-5](https://mimirwiki.com/zh/wiki/mistral-5)
