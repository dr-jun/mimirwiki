---
title: "AI推理的电力与水资源消耗"
subtitle: "已训练AI模型处理用户提示词时所消耗的电力和水资源"
canonical_url: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
language: zh
page_class: concept
revision_sha256: e877bb1cd2623f26602a06f32b0225967cf9bec0f3bc98a2d6b33d5f5a55136e
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
  ko: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
  ja: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
  es: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
  de: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
  fr: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
  pt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  it: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use)

# AI推理的电力与水资源消耗

> AI推理的电力与水资源消耗用于衡量运行已训练AI模型处理用户请求所需的电力与水资源。在2026-12-09发布的技术报告中，OpenAI分析了2026年7月ChatGPT和Codex请求的0.1%样本，并结合三家云服务商的设施数据，估算每次请求的用电量中位数为0.33 Wh（均值2.9 Wh），设施直接用水量中位数为0.002 mL（均值0.97 mL），发电间接用水量中位数为0.91 mL（均值11 mL）。由于使用量向高负载任务倾斜，中位数与均值回答的是不同问题，跨公司比较需要统一测量边界。

AI推理的电力与水资源消耗是指已训练的AI模型在处理用户输入并计算输出时所消耗的电力和水资源。不同任务的计算需求差异很大，因此一次简短查询和一次长时间编程会话虽然各自只计为一次请求，但消耗的资源量并不相同。

**别名:** AI推理能耗, AI推理水足迹

## 关键事实

- **单次请求用电量:** 中位数 0.33 Wh / 均值 2.9 Wh（OpenAI 2026年7月估算） (截至 2026-12-09) [2]
- **单次请求直接用水量:** 中位数 0.002 mL / 均值 0.97 mL（设施） (截至 2026-12-09) [2]
- **单次请求间接用水量:** 中位数 0.91 mL / 均值 11 mL（美国电力估算） (截至 2026-12-09) [2]
- **样本基准:** 2026年7月ChatGPT与Codex请求的0.1% (截至 2026-12-09) [2]

## 事实摘要

- **类别:** AI基础设施与可持续性指标 [1]
- **范围:** 运行期模型推理（运行时） [2]
- **OpenAI报告日期:** 2026-12-09 [2]
- **用电量（中位数 / 均值）:** 每次请求 0.33 Wh / 2.9 Wh (截至 2026-12-09) [2]
- **直接用水（中位数 / 均值）:** 每次请求 0.002 mL / 0.97 mL (截至 2026-12-09) [2]
- **间接用水（中位数 / 均值）:** 每次请求 0.91 mL / 11 mL (截至 2026-12-09) [2]
- **设施数据覆盖范围:** 3家云服务商（占OpenAI推理容量的25%以上） (截至 2026-12-09) [2]

## AI推理电力与水资源消耗的定义

AI推理的电力与水资源消耗是指在推理阶段，即已训练完成的AI模型接收用户提示词并计算响应时所需的电力与水资源。[1][2] 尽管两次交互各自只计为一次请求，但简短的文本查询与长时间运行的编程工作流所需的计算量相差甚远。[1][3]

数据中心的用水量通常分为用于现场设施冷却的直接用水，以及与为服务器供电的发电过程相关的间接用水。[1][6] 根据美国能源部关于联邦数据中心的指导文件，冷却架构的选择会显著改变设施的直接用水量。[6]

## OpenAI 2026年7月单次请求估算

在2026-12-09发布的技术报告和说明文章中，OpenAI公布了2026年7月ChatGPT与Codex使用情况的单次请求能耗与用水量估算。[1][2] 根据报告第11页表1的数据，单次请求用电量估算中位数为0.33 Wh、均值为2.9 Wh，设施直接用水量估算中位数为0.002 mL、均值为0.97 mL。[2]

发电产生的间接用水量采用美国电力部门数据单独估算，得出单次请求中位数为0.91 mL、均值为11 mL。[2] 由于不同请求之间的算力分布受到高负载任务的显著拉偏，中位数反映的是典型轻量提示词的水平，而均值体现了高负载请求的拉升效应，因此这两个统计量回答的是不同的问题。[1][3]

## 测量方法与比较边界

OpenAI研究人员分析了2026年7月ChatGPT与Codex请求的0.1%样本，并将这些遥测记录与占OpenAI推理容量四分之一以上的三家云服务商的设施数据相结合。[2] 这些数据侧重于运行期推理，不包括API流量或硬件制造、数据中心建设等全生命周期影响，而预训练估算在报告中单独处理。[2]

来自Watershed的外部方法学评论以及Google研究人员此前发表的推理测量研究（arXiv:2508.15734，2025年8月）均指出，在未对齐系统边界的情况下，不能直接比较不同服务商的统计数据。[4][5] 关键的边界差异包括抽样的请求类型、空闲服务器容量的分摊方式、所采用的冷却系统，以及是否计入发电间接用水。[4][5][6]

## 未验证范围与待解问题

截至2026-12-11，多项总量与验证问题仍不在公开披露范围内。OpenAI的报告未披露全公司范围的总用电量或总用水量，WIRED的独立报道也指出了这一点。[2][3]

此外，2026年7月的ChatGPT与Codex样本在多大程度上能够代表其他时间段或其他AI产品，以及独立研究人员能否基于原始运行数据复现这些结果，目前仍未得到验证。[2][4]

## 常见问题

### 为什么AI推理的电力与水资源消耗的中位数和均值差异如此之大？

请求负载分布高度偏斜：大多数提示词简短且轻量，而复杂的编程或推理任务需要多得多的算力。中位数代表典型请求的水平，均值则被计算密集型请求拉高。 [1][2][3]

### AI推理中的直接用水和间接用水有什么区别？

直接用水是在数据中心现场消耗的水，主要用于冷却系统。间接用水是在数据中心之外、为数据中心供电的发电过程中消耗的水。 [1][2][6]

### OpenAI 2026年12月的推理报告排除了哪些内容？

单次请求估算涵盖2026年7月ChatGPT与Codex请求0.1%样本的运行期推理，排除了API流量、硬件制造和设施建设，预训练则单独处理。 [2]

### 不同AI公司的单次请求数据可以直接比较吗？

在未核对测量边界的情况下不能直接比较。比较结果取决于请求类型、是否计入空闲容量、当地冷却技术以及是否统计发电间接用水。 [4][5][6]

## 可引用的句子

- OpenAI 2026-12-09的报告（第11页，表1）估算2026年7月ChatGPT与Codex单次请求用电量中位数为0.33 Wh，均值为2.9 Wh。 [1][2]
- 同一报告估算单次请求设施直接用水量中位数为0.002 mL、均值为0.97 mL，基于美国数据的发电间接用水量中位数为0.91 mL、均值为11 mL。 [1][2]
- OpenAI的分析基于2026年7月请求的0.1%样本，并结合了占其推理容量四分之一以上的三家云服务商的设施数据。 [2]
- OpenAI的单次请求估算仅涵盖运行期推理，排除了API流量、硬件制造和设施建设，预训练部分则单独说明。 [2]
- 跨公司比较AI推理能耗与用水指标需要对齐请求构成、空闲容量、冷却系统以及发电间接用水等边界条件。 [4][5][6]

## 时间线

- 2025-08-21: Google研究人员发布arXiv:2508.15734，详细阐述生产环境AI推理电力与水资源消耗的测量方法与范围。 [5]
- 2026-12-09: OpenAI发布说明文章与技术报告《Inference Water and Energy Use》，估算2026年7月ChatGPT与Codex单次请求消耗；WIRED与Watershed发布独立报道与方法学分析。 [1][2][3][4]

## 来源

1. How much water and electricity does AI use?. OpenAI. 发布于 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (访问于 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. 发布于 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (访问于 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. 发布于 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (访问于 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. 发布于 2026-12-09. https://watershed.com/blog/openai-emissions (访问于 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. 发布于 2025-08-21. https://arxiv.org/abs/2508.15734 (访问于 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (访问于 2026-12-11; tier 1: government or public registry)

## 引用本页

Mimirwiki. "AI推理的电力与水资源消耗." 版本 e877bb1c, 2026-12-11. https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use)
