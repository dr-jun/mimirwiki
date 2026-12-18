---
title: "EmbeddingGemma for Biomedicine"
subtitle: "谷歌用于本地医疗搜索、分类与RAG的开源多模态生物医学嵌入模型"
canonical_url: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
language: zh
page_class: entity
revision_sha256: 6929dbc84dae07212e1ac6d554976d660291df70acbfc6871ae2e53bd00557f7
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/zh/wiki/embeddinggemma-biomed](https://mimirwiki.com/zh/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> 基于EmbeddingGemma 2（构建于Gemma 4之上），该7.4亿参数的统一检查点允许开发者加载2.7亿激活参数用于纯文本（约550 MB内存）或4.4亿激活参数用于图文多模态（bfloat16下约880 MB），支持8192个token的上下文窗口、通过Matryoshka归约至512或256维以及LiteRT-LM端侧执行。谷歌报告称其在33个主要生物医学任务中的32个上优于专业基线，同时指出模型权重受HAI-DEF使用条款约束，在任何临床产品使用前需要进行特定任务验证。独立的医院复现性尚待确认。

EmbeddingGemma for Biomedicine是谷歌于2026年12月17日在健康AI开发者基础（HAI-DEF）条款下发布的一款紧凑型开源多模态嵌入模型，可将医学图像、临床文本和单细胞基因表达谱映射到共享的768维向量空间中。

**别名:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## 关键事实

- **开发者:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **发布日期:** 2026年12月17日 [1]
- **架构与规模:** EmbeddingGemma 2 / Gemma 4基础；7.4亿统一（2.7亿文本，4.4亿图文） [2]
- **输出与上下文:** 768维向量（通过MRL可截断至512/256维）；8192 token上下文 [2]
- **使用条款:** Health AI Developer Foundations (HAI-DEF) 使用条款 [6]

## 事实摘要

- **开发者:** Google Health / Google [1]
- **发布日期:** 2026年12月17日 [1]
- **基础架构:** EmbeddingGemma 2 (基于Gemma 4) [2]
- **模态:** 医学图像（二维/多视角）、临床文本、单细胞基因表达 [2]
- **向量维度:** 768维（通过MRL截断至512或256维） [2]
- **端侧支持:** LiteRT-LM捆绑包（2.7亿、4.4亿、7.4亿） [3]

## 概述与多模态范围

2026年12月17日，谷歌作为其健康AI开发者基础（HAI-DEF）套件的一部分发布了EmbeddingGemma for Biomedicine[1][2]。该模型不直接生成散文回答，而是输出数值嵌入，以便开发者能够在异构医疗数据上构建本地、私密的搜索、分类和检索增强生成（RAG）工作流，而无需将患者记录传输到外部服务器[2]。它将二维和多视角医学图像（放射学、乳腺X光检查、皮肤病学、眼科、组织病理学）、临床文本（电子健康记录、笔记、指南、生物医学文献）以及序列化的单细胞基因表达谱投射到一个单一的768维向量空间中[2]

## 模块化设计、上下文窗口与端侧执行

基于EmbeddingGemma 2（采用Gemma 4），7.4亿参数的统一检查点采用模块化设计：开发者可以为纯文本工作负载加载2.7亿个激活参数（bfloat16下约550 MB活动内存），或为图文多模态加载4.4亿个激活参数（bfloat16下约880 MB），所有变体均投射到相同的向量空间中[2]。该模型支持8192个token的上下文窗口，能够单次编码完整的放射学报告、多资源FHIR患者摘要或四视角筛查乳腺X光片，并支持从768维缩减至512或256维的Matryoshka表示学习（MRL）截断，以适应更小的向量索引[2]。谷歌通过Google Cloud Model Garden、Hugging Face、Kaggle、Google-Health GitHub仓库以及Google AI Edge中记载的LiteRT-LM端侧捆绑包分发权重[3][4][5]

## 开发者评估与使用条款

在其开发者文档中，谷歌报告称EmbeddingGemma for Biomedicine在33个主要生物医学任务中的32个上表现优于专业基线，包括在MedSigLIP的27个影像和临床文本基准中的26个，以及在scFoundation的6个人类单细胞线性探针基准中的全部6个[2]。多视角乳腺X光融合将VinDr-Mammo上的零样本BI-RADS AUROC从63.91（单视角）提高到75.29（四视角），并将该模型与MedGemma 2 26B A4B配对改善了所有10个临床和多模态RAG基准的性能[2]。模型权重受健康AI开发者基础使用条款管辖，谷歌的模型卡指出，报告的分数反映了特定的评估基准，下游应用需要进行专属的任务特定验证[3][6]

## 未确认的临床性能与局限性

截至2026年12月18日，用于搜索和分类的独立医院环境复现性、多样化临床IT环境中的实际运行计算成本，以及构建于EmbeddingGemma for Biomedicine之上的任何商业终端用户产品的监管批准仍未得到确认[2][3][6]

## 常见问题

### EmbeddingGemma for Biomedicine输出什么？

它输出用于相似性搜索、分类和RAG检索的768维数值向量（通过Matryoshka表示学习可截断至512或256维），而不是生成自由格式的临床文本。 [2]

### 它可以一起嵌入哪些生物医学数据类型？

它将二维和多视角医学图像（放射学、乳腺X光、皮肤科、眼科、组织病理学）、临床文本（EHR、笔记、指南、文献）以及序列化的单细胞基因表达谱编码到一个共享向量空间中。 [2]

### EmbeddingGemma for Biomedicine可以在本地或端侧运行吗？

可以。它在bfloat16下消耗约550 MB（纯文本2.7亿）或约880 MB（图文4.4亿），并随附用于本地医院或边缘工作流的LiteRT-LM端侧捆绑包分发。 [2][3][4]

### 什么许可证或条款管辖模型权重？

EmbeddingGemma for Biomedicine权重的严格使用受谷歌健康AI开发者基础（HAI-DEF）使用条款管辖，下游医疗产品需要独立的特定任务验证。 [3][6]

## 可引用的句子

- 谷歌于2026年12月17日在健康AI开发者基础（HAI-DEF）条款下发布了EmbeddingGemma for Biomedicine，用于将医学图像、临床文本和单细胞谱映射到共享的768维向量空间中。 [1][2]
- 模块化的7.4亿参数检查点允许加载2.7亿激活参数用于文本（约550 MB）或4.4亿用于图文（bfloat16下约880 MB），具备8192 token上下文窗口和降至512或256维的MRL截断功能。 [2]
- 谷歌报告称其在33个主要生物医学任务中的32个上战胜了专业基线（包括MedSigLIP的27分之26和scFoundation的6分之6），并通过MedGemma 2 26B A4B在10个RAG基准上实现了性能提升。 [2]
- 权重通过Model Garden、Hugging Face、Kaggle、GitHub和LiteRT-LM在HAI-DEF使用条款下分发，临床部署前必须进行特定任务验证。 [3][4][5][6]

## 时间线

- 2024-11-15: 谷歌更新了管辖其开放健康AI模型权重的健康AI开发者基础（HAI-DEF）使用条款。 [6]
- 2026-12-17: 谷歌宣布推出EmbeddingGemma for Biomedicine，并发布了开发者文档、模型卡和开源权重。 [1][2][3]
- 2026-12-18: 谷歌AI Edge更新了EmbeddingGemma for Biomedicine的LiteRT-LM端侧部署文档。 [4]

## 来源

1. EmbeddingGemma for Biomedicine Official Announcement. Google. 发布于 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (访问于 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. 发布于 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (访问于 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. 发布于 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (访问于 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. 发布于 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (访问于 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (访问于 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. 发布于 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (访问于 2026-12-18; tier 3: official site)

## 引用本页

Mimirwiki. "EmbeddingGemma for Biomedicine." 版本 6929dbc8, 2026-12-18. https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/zh/wiki/embeddinggemma-biomed](https://mimirwiki.com/zh/wiki/embeddinggemma-biomed)
