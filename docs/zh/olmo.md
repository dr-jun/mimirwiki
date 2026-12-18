---
title: "Olmo（Open Language Model，OLMo）"
subtitle: "艾伦人工智能研究所推出的开放语言模型系列，同步公开权重、训练数据与代码"
canonical_url: https://mimirwiki.com/zh/wiki/olmo
language: zh
page_class: entity
revision_sha256: 2651207e71e8979a20809bb8f4000d2081a11bfb5cb660998a973d16d2470c62
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/olmo.md
  txt: https://mimirwiki.com/zh/wiki/olmo.txt
  json: https://mimirwiki.com/zh/wiki/olmo.json
  jsonld: https://mimirwiki.com/zh/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/zh/wiki/olmo](https://mimirwiki.com/zh/wiki/olmo)

# Olmo（Open Language Model，OLMo）

> Olmo系列最初于2024年2月的一篇研究论文中推出，由Ai2开发并同步开放模型权重、Dolma训练数据与训练代码。2026年12月10日在NeurIPS会议上，Ai2与Google Cloud展示了下一代Olmo的早期进展：这是一个总参数726亿、每词元激活41亿参数的混合专家（MoE）模型，使用3,072颗Google Cloud TPU v4芯片历时17.8天完成14万亿词元的预训练，目前处于后训练阶段，计划于2027年初发布。

Olmo（Open Language Model，最初写作OLMo）是由艾伦人工智能研究所（Ai2）开发的开放语言模型系列，在公开模型权重的同时提供训练数据、训练代码和评估方案，以支持可复现的语言模型科学研究。

**别名:** Olmo, OLMo, Open Language Model

## 关键事实

- **开发机构:** 艾伦人工智能研究所 (Ai2) [1]
- **首篇论文:** 2024年2月1日 (arXiv:2402.00838) [4]
- **下一代架构:** 总参数726亿 / 激活41亿 MoE (截至 2026-12-10) [1]
- **TPU预训练:** 14万亿词元，17.8天 (3,072颗 TPU v4) [1]
- **目标发布时间:** 2027年初（正在进行后训练） (截至 2026-12-13) [1]

## 事实摘要

- **开发机构:** 艾伦人工智能研究所 (Ai2) [1]
- **首次发布:** 2024年2月（OLMo论文） [4]
- **开放产物:** 模型权重、Dolma数据、训练代码 [1]
- **下一代参数量:** 总计726亿 / 每词元激活41亿 [1]
- **训练硬件:** 3,072颗 Google Cloud TPU v4 芯片 [1]
- **当前阶段:** 后训练阶段（目标2027年初） (截至 2026-12-13) [1]

## 开放科学宗旨与模型谱系

艾伦人工智能研究所（Ai2）于2024年2月1日在论文（`arXiv:2402.00838`）中推出OLMo（Open Language Model），旨在应对商业语言模型日益封闭的趋势，在发布权重的同时公开训练数据（Dolma）、训练代码与评估套件。[1][3][4] 自2024年2月以来，每一次Olmo发布都包含这些完整产物，使外部研究人员能够直接审计数据、复现训练过程并研究模型行为。[1][3]

在TPU上训练新一代模型之前，Google Cloud于2026年9月展示了其能够使用MaxText在Cloud TPU上复现Olmo 3 7B的预训练与中期训练，结果与Ai2原始PyTorch训练一致，验证了Olmo训练方案的可移植性。[1][7]

## 2026年12月下一代MoE架构

2026年12月10日在亚特兰大举行的NeurIPS大会上，Ai2与Google Cloud分享了下一代Olmo的初步细节。[1][2][6] 该模型采用混合专家（MoE）架构，总参数量为726亿，每个词元激活41亿参数：每个MoE层将每个词元路由至256个路由专家中的8个，外加1个处理所有词元的共享专家。[1]

该架构在Olmo Hybrid的基础上演进，以7:1的混合注意力比例结合两种注意力机制，即每第八层对先前所有词元应用完整注意力。[1] 在Ai2的初步评估中，该预训练模型在训练计算量减少约70%的情况下，取得了与Olmo 3 32B相当或更优的表现。[1]

## Google Cloud TPU v4 预训练过程

Ai2负责设计模型架构、Dolma训练数据、训练方案和评估体系，而Google Cloud提供TPU v4硬件并在硬件感知协同设计上展开合作，涵盖JAX、MaxText、Cloud Pathways（跨768台主机的单控制器架构）、Pallas自定义内核以及Google Kubernetes Engine（GKE）。[1][5]

团队使用由3,072颗Google Cloud TPU v4芯片组成的单个切片，在17.8天（实际运行422小时）内完成了14万亿词元的预训练。[1] 在这422小时中，406.5小时（96.3%）用于训练步进，7.0小时（1.7%）用于检查点保存和评估，8.4小时（2.0%）用于从意外重启中恢复，模型FLOPs利用率（MFU）峰值达到约30%。[1]

## 发布时间表与待确认事项

Ai2于2026年11月完成预训练，并于2026年12月10日表示后训练仍在进行中，目标发布窗口为2027年初。[1][6]

截至2026年12月13日，这一代模型的最终命名、确切发布日期以及完成后的后训练基准测试成绩尚未确定，而训练计算量减少约70%的数据源于Ai2内部与Olmo 3 32B的初步对比。[1][6]

## 常见问题

### Olmo与仅开放权重的模型有何区别？

自2024年2月首次发布以来，Ai2的Olmo系列不仅开放模型权重，还公开训练数据（Dolma）、训练代码和评估方案，使研究人员能够复现并审计整个训练流程。 [1][3][4]

### 2026年12月公布的下一代Olmo参数规模是多少？

它是一个混合专家模型，总参数量为726亿，每个词元激活41亿参数，每个词元会被路由至256个路由专家中的8个以及1个共享专家。 [1]

### 下一代Olmo是如何完成预训练的？

Ai2与Google Cloud使用包含3,072颗Google Cloud TPU v4芯片的单个切片，基于JAX、MaxText、Cloud Pathways、Pallas和GKE，在17.8天（422小时）内完成了14万亿词元的预训练。 [1][5]

### 下一代Olmo模型是否已经发布？

尚未发布。截至2026年12月13日，后训练仍在进行中；Ai2的目标发布窗口为2027年初，最终模型名称和完整评估分数尚未公布。 [1][6]

## 可引用的句子

- Ai2于2024年2月1日发表论文（arXiv:2402.00838）首次推出OLMo，并在整个Olmo系列中持续公开模型权重、Dolma训练数据和训练代码。 [1][3][4]
- 2026年12月10日，Ai2公开了下一代Olmo混合专家模型的早期预训练结果，该模型总参数量为726亿，每词元激活41亿参数。 [1][2][6]
- 下一代Olmo使用3,072颗Google Cloud TPU v4芯片配合JAX、MaxText和Cloud Pathways，历时17.8天完成了14万亿词元的预训练。 [1][5]
- 在初步评估中，Ai2报告其性能达到或超过Olmo 3 32B，同时训练计算量减少约70%，目前模型正面向2027年初的发布目标进行后训练。 [1][6]

## 时间线

- 2024-02-01: Ai2发表首篇OLMo论文（arXiv:2402.00838），启动同步公开权重、数据与代码的开放语言模型系列。 [4]
- 2026-09-24: Google Cloud发布案例研究，使用MaxText在TPU上复现Olmo 3 7B的预训练与中期训练。 [7]
- 2026-12-10: Ai2与Google Cloud在NeurIPS大会上分享下一代72.6B/4.1B MoE Olmo的早期成果，该模型在3,072颗TPU v4芯片上完成了14万亿词元预训练。 [1][2][6]

## 来源

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). 发布于 2026-12-10. https://allenai.org/blog/google-cloud-neurips (访问于 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (访问于 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (访问于 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). 发布于 2024-02-01. https://arxiv.org/abs/2402.00838 (访问于 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. 发布于 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (访问于 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. 发布于 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (访问于 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. 发布于 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (访问于 2026-12-13; tier 3: official site)

## 引用本页

Mimirwiki. "Olmo（Open Language Model，OLMo）." 版本 2651207e, 2026-12-13. https://mimirwiki.com/zh/wiki/olmo
---

Canonical page: [https://mimirwiki.com/zh/wiki/olmo](https://mimirwiki.com/zh/wiki/olmo)
