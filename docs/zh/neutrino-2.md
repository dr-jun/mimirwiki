---
title: "Neutrino-2"
subtitle: "Fermion Research于2026年12月发布的Inkling-2-Mini压缩衍生模型"
canonical_url: https://mimirwiki.com/zh/wiki/neutrino-2
language: zh
page_class: entity
revision_sha256: cbaeffd659dc8caf390a8dcd4d1316239fc54d7b4c6867394f5334ef7c225e24
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/neutrino-2.md
  txt: https://mimirwiki.com/zh/wiki/neutrino-2.txt
  json: https://mimirwiki.com/zh/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/zh/wiki/neutrino-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/neutrino-2
  ko: https://mimirwiki.com/ko/wiki/neutrino-2
  ja: https://mimirwiki.com/ja/wiki/neutrino-2
  es: https://mimirwiki.com/es/wiki/neutrino-2
  de: https://mimirwiki.com/de/wiki/neutrino-2
  fr: https://mimirwiki.com/fr/wiki/neutrino-2
  pt: https://mimirwiki.com/pt/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  it: https://mimirwiki.com/it/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/neutrino-2](https://mimirwiki.com/zh/wiki/neutrino-2)

# Neutrino-2

> Neutrino-2并非从头训练，而是Thinking Machines Lab旗下264亿参数循环推理模型Inkling-2-Mini的压缩衍生版本，由Fermion Research于2026年12月23日发布。其权重文件大小为4.80 GB（NVIDIA）或4.84 GB（Apple Silicon）；若无单独商业授权，免费商业使用仅限于年营收与累计融资总额均低于100万美元的已注册机构。

Neutrino-2并非从头训练的模型，而是基于Thinking Machines Lab旗下Inkling-2-Mini（一款264亿参数的循环推理模型）经压缩与量化而成的衍生模型。该模型由Fermion Research于2026年12月23日发布，针对NVIDIA GPU的权重文件大小为4.80 GB，针对Apple Silicon的版本为4.84 GB，旨在适配本地笔记本电脑内存；配合Fermion-KV使用时，仅需6.3 GB运行内存即可支持131K词元（token）的上下文长度。Neutrino-2公布的所有速度、内存占用及基准测试数据均为开发者自行测算结果，目前尚未确认有独立的第三方验证。与其采用Apache-2.0许可证的基础模型不同，Neutrino-2受Fermion社区许可证1.1（Fermion Community License 1.1）约束，仅限最近财年总营收与累计融资额均低于100万美元且已完成注册的机构免费用于商业用途。

**别名:** FermionResearch/Neutrino-2

## 关键事实

- **来源 / 基础模型:** Inkling-2-Mini的压缩衍生模型（264亿参数，Apache-2.0） [1]
- **发布日期:** 2026-12-23（Fermion Research） [4]
- **权重文件大小:** 4.80 GB（NVIDIA）/ 4.84 GB（Apple Silicon） [1]
- **131K上下文运行内存:** 6.3 GB（配合Fermion-KV，开发者报告数据） [1]
- **许可证:** Fermion Community License 1.1（已注册且营收与融资均低于100万美元可免费商用） [2]

## 事实摘要

- **模型名称:** Neutrino-2 [1]
- **发布方:** Fermion Research [1]
- **基础模型:** thinkingmachines/Inkling-2-Mini（2026-11-20，Apache-2.0） [7]
- **架构:** 264亿参数循环推理模型（压缩衍生版） [4]
- **发布日期:** 2026-12-23 [4]
- **权重文件大小:** 4.80 GB（NVIDIA，4,795,427,584字节）/ 4.84 GB（Apple，4,841,920,896字节） [1]
- **运行内存（131K上下文）:** 16 GB MacBook Air上占用6.3 GB（配合Fermion-KV；自测数据） [1]
- **生成速度（启用 / 未启用131 MB草稿头）:** 102.1 tok/s / 44.4 tok/s（M5 MacBook Air；自测数据） [1]
- **9项基准测试平均分:** 86.97%，对比基础模型88.01%（自测数据） [1]
- **许可证:** Fermion Community License 1.1（非Apache-2.0） [2]
- **管辖法律:** 美国特拉华州法律 [2]

## 来源、基础模型与文件体积

Neutrino-2并非从头训练而成。它是对Thinking Machines Lab旗下**Inkling-2-Mini**进行量化与压缩后的衍生版本；后者是一款264亿参数的循环推理模型（looped reasoning model），于2026年11月20日以Apache-2.0许可证发布 [6][7]。Fermion Research于2026年12月23日将Neutrino-2与其`fermion-research`运行时及`Fermion-KV`键值缓存（KV-cache）压缩工具链一同发布 [1][4][5]。

权重文件大小因目标硬件平台而异，且与运行时内存消耗属于不同概念 [1]：

- **NVIDIA GPU权重文件**：4,795,427,584字节（**4.80 GB**） [1]。
- **Apple Silicon权重文件**：4,841,920,896字节（**4.84 GB**） [1]。
- **压缩比（开发者报告）**：体积较52.14 GB的16位权重缩小至1/10.87（小10.87倍），较Inkling-2-Mini官方发布的19.53 GB版本缩小至1/4.07（小4.07倍） [1]。
- **131K上下文运行内存**：在配备16 GB内存的Apple M5 MacBook Air上配合`Fermion-KV`运行时占用**6.3 GB**（切勿将此运行时内存占用与4.80 GB或4.84 GB的权重文件大小混淆） [1]。
- **可选的推测解码草稿头**：作为**131 MB**的附加代码库（`FermionResearch/Neutrino-2-Draft`）单独分发 [1]。

## 开发者报告的速度实测数据

Neutrino-2公布的所有解码速度均为Fermion Research发布的自测数据，目前尚未确认有独立的第三方复现结果 [1][3]。生成速度在很大程度上取决于是否挂载了可选的131 MB推测解码草稿头（speculative decoding draft head） [1]：

| 硬件 / 配置 | 开发者报告速度 | 备注 |
| --- | --- | --- |
| 无风扇16 GB Apple M5 MacBook Air（**启用**131 MB草稿头） | 持续102.1 tok/s | 单步峰值最高达150 tok/s；配合Fermion-KV在32K上下文下为98.9 tok/s [1][3] |
| 无风扇16 GB Apple M5 MacBook Air（**未启用**草稿头） | 44.4 tok/s | 基础模型独立运行速度 [1][3] |
| 单卡NVIDIA H100（批大小288） | 2,073 tok/s | 服务器端开发者实测数据 [1][3] |

## 开发者报告的基准测试准确率

Fermion Research在九项基准测试（共计11,689条提示词，采用严格提示词模式的IFEval与代码执行沙箱）中，将Neutrino-2（4.80 GB）与官方19.53 GB版Inkling-2-Mini进行了对比 [1]。Fermion Research报告称，Neutrino-2在全部九项基准测试中的平均得分为**86.97%**，而Inkling-2-Mini为**88.01%**（性能保留率达98.8%）；其中降幅最明显的是研究生级别科学推理基准测试**GPQA-Diamond**（**78.79%**对比**85.61%**） [1][3]。上述分数目前尚未确认获得独立第三方验证。

| 基准测试（题目数） | Neutrino-2 (4.80 GB) | Inkling-2-Mini (19.53 GB) | 性能保留率 (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98.40% | 98.40% | 100.0% [1] |
| GSM8K (1,319) | 96.36% | 96.44% | 99.9% [1] |
| HumanEval+ (164) | 93.29% | 92.68% | 100.7% [1] |
| MGSM（11种语言，2,750） | 89.78% | 89.38% | 100.4% [1] |
| IFEval（严格提示词模式，541） | 89.65% | 92.98% | 96.4% [1] |
| MMLU-Pro (2,000) | 82.20% | 84.05% | 97.8% [1] |
| **GPQA-Diamond (396)** | **78.79%** | **85.61%** | **92.0%** [1] |
| BFCL（单轮，3,641） | 78.06% | 76.13% | 102.5% [1] |
| MBPP+ (378) | 76.19% | 76.46% | 99.6% [1] |
| **平均分** | **86.97%** | **88.01%** | **98.8%** [1] |

## Fermion社区许可证1.1条款

尽管上游基础模型Inkling-2-Mini采用Apache-2.0许可证 [6]，但Neutrino-2本身并非以无限制开源许可证分发，而是采用**Fermion社区许可证1.1**（Fermion Community License 1.1） [2]。其代码库`LICENSE.md`中的核心条款包括 [2]：

- **免费商业使用门槛**：仅允许**同时**满足以下两项条件的机构免费用于商业用途：最近一个财年的总营业收入低于**1,000,000美元**，**且**累计筹集资金总额低于**1,000,000美元**（计入股权、可转换票据、未来股权简单协议[SAFE]及类似融资工具） [2]。
- **注册要求**：符合资格的机构在投入商业使用前，必须前往`fermionresearch.com/phonon/register`完成注册 [2]。
- **评估期**：任何机构均可对Neutrino-2进行最长**30天**的评估试用 [2]。超出营收或融资门槛的机构则需另行获取商业授权 [2]。
- **管辖法律**：美国特拉华州法律（不含冲突法规则） [2]。

## 行业背景与未确认事项

Neutrino-2的推出正值业界广泛探索如何在消费级笔记本电脑上运行高能力推理模型之际。在`2026-12-22`发布的一份数据洞察报告中，**Epoch AI**指出，自2024年1月以来，体积足以装入48 GB内存MacBook的最强开放权重模型，其能力大约落后于前沿模型11个月 [8]。Epoch AI的这项分析仅作为**行业背景**参考，并未对Neutrino-2进行评测或验证 [8]。

目前仍有多项信息尚未得到确认：Fermion Research的实体总部地址（许可证中仅载明了特拉华州管辖法律条款） [2]；针对Neutrino-2基准测试成绩与运行速度的独立第三方复现结果；以及韩语评测结果（已公布的MGSM说明及模型元数据中均未包含韩语） [1]。

## 常见问题

### Neutrino-2是从头训练的模型吗？

不是。它是基于Thinking Machines Lab旗下Inkling-2-Mini（一款最初于2026年11月20日以Apache-2.0许可证发布的264亿参数循环推理模型）经压缩与量化而成的衍生模型。 [1][7]

### 为什么速度数据同时列出了102.1 tok/s和44.4 tok/s？

这两项数据均为开发者在无风扇16 GB Apple M5 MacBook Air上的自测结果。持续102.1 tok/s（峰值可达150 tok/s）是挂载了独立的131 MB推测解码草稿头后的速度；44.4 tok/s则是未启用该草稿头时的速度。 [1][3]

### 6.3 GB是该模型的下载体积吗？

不是。权重文件的下载大小分别为4.80 GB（NVIDIA）和4.84 GB（Apple Silicon）。6.3 GB是开发者报告的在16 GB MacBook Air上配合Fermion-KV运行131K词元上下文时所需的运行时内存（RAM）。 [1]

### Neutrino-2在基准测试中的表现与Inkling-2-Mini相比如何？

在Fermion Research自行报告的9项基准测试对比中，Neutrino-2的平均分为86.97%，而Inkling-2-Mini为88.01%。降幅最大的是GPQA-Diamond（78.79%对比85.61%，性能保留率为92.0%）。目前尚未确认有独立的第三方验证。 [1][3]

### 哪些机构可以免费将Neutrino-2用于商业用途？

根据Fermion社区许可证1.1（Fermion Community License 1.1），只有最近财年总营收低于100万美元且累计融资总额低于100万美元的机构方可免费将其用于商业用途，且使用前必须完成注册。所有机构均可免费评估试用最长30天。 [2]

## 可引用的句子

- Fermion Research于2026年12月23日发布的Neutrino-2并非从头训练的模型，而是Thinking Machines Lab旗下264亿参数模型Inkling-2-Mini的压缩衍生版本。 [1][4][7]
- Neutrino-2的权重文件大小为4.80 GB（NVIDIA）和4.84 GB（Apple Silicon），而配合Fermion-KV执行131K上下文任务时的报告内存占用为6.3 GB。 [1]
- 据Fermion Research报告，在无风扇16 GB M5 MacBook Air上，启用131 MB推测解码草稿头时的持续生成速度为102.1 tok/s，未启用时为44.4 tok/s。 [1][3]
- 在开发者自测的九项基准测试中，Neutrino-2的平均得分为86.97%（Inkling-2-Mini为88.01%），其中GPQA-Diamond得分从85.61%降至78.79%。 [1][3]
- 根据Fermion社区许可证1.1，免费商业使用要求机构最近年度总营收与累计融资额均低于100万美元并完成注册；所有机构均享有30天的评估试用期。 [2]
- Epoch AI于2026年12月22日发布的分析指出适配笔记本电脑规模的开放权重模型落后前沿模型约11个月，该研究仅提供行业背景，并未测试Neutrino-2。 [8]

## 时间线

- 2026-11-20: Thinking Machines Lab以Apache-2.0许可证发布264亿参数的循环推理基础模型Inkling-2-Mini。 [6][7]
- 2026-12-22: Epoch AI发布背景研究报告，估算适配笔记本电脑规模的开放权重模型在能力上落后前沿模型约11个月。 [8]
- 2026-12-23: Fermion Research以Fermion社区许可证1.1发布Neutrino-2（NVIDIA版4.80 GB / Apple Silicon版4.84 GB）。 [1][2][4]

## 来源

1. FermionResearch/Neutrino-2 (Model Card). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (访问于 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (访问于 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (访问于 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. 发布于 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (访问于 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (访问于 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (Base Model Card). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (访问于 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. 发布于 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (访问于 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. 发布于 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (访问于 2026-12-25; tier 2: academic or news)

## 引用本页

Mimirwiki. "Neutrino-2." 版本 cbaeffd6, 2026-12-25. https://mimirwiki.com/zh/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/zh/wiki/neutrino-2](https://mimirwiki.com/zh/wiki/neutrino-2)
