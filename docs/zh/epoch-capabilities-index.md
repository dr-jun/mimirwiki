---
title: "Epoch 能力指数（Epoch Capabilities Index，ECI）"
subtitle: "Epoch AI 融合 50 余项人工智能基准测试以长期追踪模型能力的综合标尺"
canonical_url: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
language: zh
page_class: concept
revision_sha256: 144d656f1c3eb2468b38b19e3f3a9827faffcf9c06ad0967abf7acd4c038594c
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/zh/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/zh/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/zh/wiki/epoch-capabilities-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/epoch-capabilities-index
  ko: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
  ja: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
  es: https://mimirwiki.com/es/wiki/epoch-capabilities-index
  de: https://mimirwiki.com/de/wiki/epoch-capabilities-index
  fr: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
  pt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  it: https://mimirwiki.com/it/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/zh/wiki/epoch-capabilities-index](https://mimirwiki.com/zh/wiki/epoch-capabilities-index)

# Epoch 能力指数（Epoch Capabilities Index，ECI）

> Epoch 能力指数（ECI）由 Epoch AI 基于 50 余项 0 至 1 量表的基准测试开发而成，利用不同模型间的统计重叠来估算通用人工智能能力，并将基准锚定为 Claude 3.5 Sonnet = 130 和 GPT-5 = 150。Epoch AI 提示，绝对数值本身没有独立意义，且分数会在重新拟合（如 2026 年 12 月 21 日的更新）时发生变动。在 2026 年 12 月 22 日基于该次重拟合的分析中，Epoch AI 估算 400 亿参数以下的顶尖开放权重模型平均落后前沿趋势 11.2 个月（90% 置信区间：9.8 至 12.2 个月），差距从 2024 年 1 月的 6.3 个月扩大至 2026 年 12 月的 16.2 个月。Muse Glimmer 1.5（30B）以 156.3 的 ECI 得分领跑该级别；Epoch 预测，若现有趋势延续，笔记本电脑规模的开源模型有望在 2027 年年中（90% 置信区间：2027 年 5 月至 11 月）达到 Claude Fable 5 水平的性能。

Epoch 能力指数（Epoch Capabilities Index，简称 ECI）是由非营利研究机构 Epoch AI 创建的一项综合能力评估指标。该指数将 50 余项不同的人工智能基准测试得分整合到单一线性标尺上，使得即便在单项测试趋于饱和后，仍能对不同模型进行比较。

**别名:** ECI, Epoch AI ECI

## 关键事实

- **创建机构:** Epoch AI（非营利研究机构） [5]
- **构成基准:** 超过 50 项不同的 0 至 1 量表基准测试 [1]
- **标尺锚点:** Claude 3.5 Sonnet = 130；GPT-5 = 150 [2]
- **<40B 开放权重模型平均滞后期:** 11.2 个月（90% 置信区间：9.8 至 12.2） (截至 2026-12-22) [4]
- **最高分 <40B 开放模型:** Muse Glimmer 1.5（30B），ECI 156.3 (截至 2026-12-22) [4]

## 事实摘要

- **全称:** Epoch 能力指数（Epoch Capabilities Index，ECI） [1]
- **创建机构:** Epoch AI [1]
- **基准测试数量:** 超过 50 项基准测试（0 至 1 量表） [1]
- **锚点:** Claude 3.5 Sonnet = 130；GPT-5 = 150 [2]
- **最低数据要求:** 4 项基准测试（通用）/ 2 项归一化后处于 5%-95% 区间的测试（特定领域） [3]
- **领域指数:** 数学、软件工程、网络安全 [7]
- **2026 年 12 月总榜最高分:** GPT-Ada，ECI 177.4（2026 年 12 月 21 日重拟合） (截至 2026-12-22) [4]
- **2026 年 12 月 <40B 开放模型最高分:** Muse Glimmer 1.5（30B），ECI 156.3 (截至 2026-12-22) [4]

## 概述与起源

**Epoch 能力指数（Epoch Capabilities Index，ECI）**是由数据优先的非营利研究机构 **Epoch AI** 构建的综合指标，该机构专注于研究人工智能进展、规模扩展及影响。[1][5] Epoch AI 创建 ECI 旨在概括跨多项任务的广泛底层能力（理念上类似于通用智力测试），从而使研究人员即便在单项基准测试达到饱和后，也能在较长时间跨度内追踪人工智能的发展进展。[1][2]

其技术基础奠定于报告及论文《人工智能基准测试的罗塞塔石碑》（*A Rosetta Stone for AI Benchmarks*），该研究由 Google DeepMind 资助，并与其通用人工智能安全与对齐（AGI Safety & Alignment）团队的研究人员共同撰写。[1] Epoch AI 指出，ECI 本身是 Epoch AI 拥有全部权利的独立产品。[1] 底层代码仓库以及可下载的 CSV 数据集（包含模型得分与基准测试结果，更新于 2026 年 12 月 27 日）均已在 Epoch AI 网站上公开发布。[1][3]

## 方法论与 ECI 分数解读

ECI 将超过 50 项按 0 至 1 量表计分的独立基准测试结果拼接在一起，利用不同模型在多项测试上的重叠表现，通过统计学方法推断每项基准测试的相对难度，并为包含更多信号的基准测试赋予更高权重。[1][2][7] 受限于 0 至 1 量表的要求，诸如 WebDev Arena 等基于 Elo 等级分的竞技场测试被排除在通用拟合之外。[7] Epoch AI 要求模型至少具备四项基准测试评估结果方可纳入通用 ECI，而特定领域 ECI 则要求模型在该领域内至少两项基准测试中的归一化得分处于 5% 至 95% 之间。[3]

Epoch AI 对原始估算值进行了重新缩放，设定 **Claude 3.5 Sonnet = 130** 且 **GPT-5 = 150**，并不设上限（类似于 Elo 等级分）。[2][3] 解读该数值的关键指南包括：

- **仅作相对比较：** Epoch AI 指出，孤立的绝对 ECI 分数没有意义，仅应用于模型间的横向比较；同样，斜率的绝对值也没有意义，但斜率的相对变化可反映进步速度的加快或放缓。[2]
- **线性指数与非线性现实度量：** 尽管该指数本身设计为线性（从 100 到 110 的 10 分跃升与从 140 到 150 代表相同的模型规模跨度），但下游实际指标在 ECI 单位下未必呈线性关系。在 ECI 发布之初，5 分的增长大致对应于 METR 时间跨度（time horizon）翻倍。[2]
- **特定领域 ECI 分数：** 对于**数学**（Math）、**软件工程**（Software Engineering）及其他标准领域指数，Epoch AI 会复用通用拟合中的基准测试难度和斜率参数，仅重新拟合模型能力参数。[3][7] **网络安全 ECI**（Cyber ECI）的构建方式则有所不同，因为它纳入了通用 ECI 之外的网络安全专用基准测试，且更新频率较低。[3]

独立基准测试目录 **evals.report** 汇总了 ECI 分数以便与其他排行榜对照比较；其数据快照展示了不同拟合版本带来的影响，例如其中列出的早期数据显示 GPT-5.5 Pro 为 159.3，而非 2026 年 12 月 21 日重拟合后的 163.0。[4][6]

## 2026 年 12 月笔记本电脑规模开放权重模型分析

**2026 年 12 月 22 日**，Epoch AI 研究员 Avery Yen 发表了一篇“数据洞察”（Data Insight），探讨了**400 亿参数以下的开放权重模型**（体量适合在 48GB 内存的 MacBook Pro 上本地运行）在 ECI 上追平整体前沿性能的速度。[4] 在自 2024 年 1 月起的统计周期内，400 亿参数以下的顶尖开放权重模型达到前沿趋势 ECI 水平的时间**平均滞后 11.2 个月**（90% 置信区间：9.8 至 12.2 个月）。[4]

| 指标（2026 年 12 月 21 日重拟合） | 前沿模型 | 开放权重模型（<40B） | 备注 |
| --- | --- | --- | --- |
| **ECI 年均增长率** | **17.2 分/年**（90% CI: 16.6-17.8） | **约 13.5 分/年**（90% CI: 10.9-14.9） | <40B 刷新纪录的模型较少，扩大了不确定性 [4] |
| **较前沿趋势的滞后期** | 基准线 | **6.3 个月**（2024 年 1 月）至 **16.2 个月**（2026 年 12 月） | 平均 11.2 个月（90% CI: 9.8-12.2） [4] |
| **最高 ECI 纪录保持者（2026 年 12 月）** | **GPT-Ada**：177.4（2026 年 12 月 21 日） | **Muse Glimmer 1.5**（30B）：**156.3**（2026 年 12 月 18 日） | 接近 Claude Opus 4.6 与 Gemini 3.1 Pro（2026 年 2 月） [4] |

截至 2026 年 12 月 21 日的时点对比显示，不同任务类型的进展分化显著：[4]

- **智能体编程与 STEM 推理：** 在 **Terminal-Bench 4.1**、**FrontierCode 2.0** 和 **CritPt v2** 上，小型开放模型大约落后 **5 至 7 个月**。[4] Epoch AI 同时指出了限制条件：**FrontierCode 2.0** 缺少该时期内数个前沿模型的得分（这使得该差距仅为下界）；而 **CritPt v2**（Muse Glimmer 1.5 在该测试中取得 62.0% 的成绩，领先于 Qwen4 35B-A3B）截至 2026 年 12 月 22 日尚未公布同期的匹配前沿模型得分。[4]
- **离线事实回忆：** 在 **SimpleQA Verified** 测试中，小型开放模型落后约 **28 个月**，反映出该能力与参数规模高度绑定，而非取决于推理技术。[4]

2026 年早些时候，400 亿参数以下类别的领先模型全部出自四家实验室：Google DeepMind 的 **Gemma**（Gemma 4 31B IT，ECI 145.9）、阿里巴巴的**通义千问（Qwen）**（Qwen 3.8 27B，150.7）、Thinking Machines 的 **Inkling Mini**（Inkling 2 Mini，151.0），以及 Meta AI 的 **Muse Glimmer**（Muse Glimmer 1.5，156.3）。[4] 如果拟合趋势在相同的 48GB 笔记本电脑级别上得以延续，Epoch AI 估计开放模型有望在 **2027 年年中**左右（90% 置信区间：**2027 年 5 月至 11 月**）追平 **Claude Fable 5**（ECI 163.6）。[4]

## 局限性、重拟合与可比性

Epoch AI 与独立观察者指出了使用 ECI 评估模型时存在的若干结构性局限：[2][7]

- **重拟合漂移与跨版本不可比性：** 由于 ECI 对基准测试难度和模型能力进行联合拟合，补充新数据或执行重新拟合都会改变历史得分，即便某模型没有任何新的测试结果也是如此。[7] **2026 年 12 月 21 日 ECI 重拟合**后的分数不能与重拟合前的数据快照进行一对一直接对比，而且 Claude 3.5 Sonnet（130）和 GPT-5（150）这两个锚点本身在未来也可能被重新调整。[2][4]
- **专精领域盲区：** 针对狭窄领域微调的模型尽管在专门任务上表现优异，但在宽泛的综合指标上得分可能偏低。[7]
- **选择性偏差与刷榜调优：** 开发者可能仅报告有利的分数，或针对热门测试专门优化模型；Epoch AI 引入了自主开展的评估以减轻此类偏差，但仍可能存在一定程度的高估。[7]
- **预测中的硬件与数据假设：** 关于笔记本电脑端开放模型在 2027 年年中达到 Claude Fable 5 水平的预测，建立在 48GB 笔记本电脑仍适用于 400 亿参数以下模型的假设之上；内存效率、量化技术或笔记本电脑内存容量的变化都可能改变这一时间线。[4]

## 常见问题

### 什么是 Epoch 能力指数（ECI）？

ECI 是由 Epoch AI 开发的综合人工智能能力评分体系，它将 50 余项独立基准测试的结果整合到单一线性标尺上，以便即便在单项基准测试趋于饱和的情况下，仍能跨长周期比较各类模型。 [1][2]

### ECI 评分标尺是如何锚定的，是否存在最高分上限？

Epoch AI 对原始分数进行了重新缩放，设定 Claude 3.5 Sonnet 等于 130、GPT-5 等于 150，且不设上限（类似于 Elo 等级分）。绝对数值本身没有独立意义，仅用于在同一拟合版本内对不同模型进行比较。 [2][3]

### 2026 年 12 月 21 日 ECI 重拟合前后的分数可以直接比较吗？

不可以。由于 ECI 会在所有纳入的数据上联合拟合模型能力与基准测试难度，即便某个模型自身的基准测试结果未发生变化，重新拟合也会改变既有分数，因此不应直接对比重拟合前后的数值。 [4][7]

### 根据 Epoch AI 的分析，笔记本电脑规模的开放权重模型落后前沿模型多远？

在 2026 年 12 月 22 日的分析（基于 12 月 21 日重拟合）中，Epoch AI 发现 400 亿参数以下的顶尖开放权重模型平均落后前沿趋势 11.2 个月（90% 置信区间：9.8 至 12.2 个月），差距从 2024 年 1 月的 6.3 个月扩大至 2026 年 12 月的 16.2 个月。在智能体编程和 STEM 测试上的差距约为 5 至 7 个月，但在离线事实回忆（SimpleQA Verified）上的差距约为 28 个月。 [4]

### Epoch AI 预计笔记本电脑规模的开放模型何时能达到 Claude Fable 5 的性能？

假设当前趋势与 48GB 笔记本电脑硬件条件保持相当，Epoch AI 预测 400 亿参数以下的开放权重模型有望在 2027 年年中左右追平 Claude Fable 5（ECI 163.6），其 90% 置信区间为 2027 年 5 月至 11 月。 [4]

### ECI 的数据集和代码是公开可用的吗？

是的。Epoch AI 以可下载 CSV 文件的形式公开发布 ECI 模型得分和基准测试结果，并维护着公开的代码仓库，同时提供通用得分与特定领域得分的交互式视图。 [1][3]

## 可引用的句子

- Epoch 能力指数（ECI）将超过 50 项按 0 至 1 量表计分的独立人工智能基准测试得分整合到单一线性标尺上。 [1][7]
- ECI 源于论文《人工智能基准测试的罗塞塔石碑》（A Rosetta Stone for AI Benchmarks，由 Google DeepMind 资助并与其 AGI 安全与对齐研究人员合著），而 ECI 本身是 Epoch AI 的独立产品。 [1]
- Epoch AI 将 ECI 分数锚定为 Claude 3.5 Sonnet = 130 和 GPT-5 = 150，且无最高分上限；在发布之初，5 分的增长大致对应于 METR 时间跨度翻倍。 [2][3]
- 根据 2026 年 12 月 21 日的 ECI 重拟合数据，Epoch AI 估算 400 亿参数以下的开放权重模型平均落后前沿模型 11.2 个月（90% 置信区间：9.8 至 12.2），差距从 6.3 个月（2024 年 1 月）扩大至 16.2 个月（2026 年 12 月）。 [4]
- 前沿模型的 ECI 年均增长率估计为每年 17.2 分（90% 置信区间：16.6 至 17.8），而 400 亿参数以下开放权重模型约为每年 13.5 分（90% 置信区间：10.9 至 14.9）。 [4]
- Muse Glimmer 1.5（30B，2026 年 12 月 18 日发布）取得了 156.3 的 ECI 成绩，是截至 2026 年 12 月 22 日 400 亿参数以下开放权重模型中的最高分。 [4]
- 小型开放模型在 Terminal-Bench 4.1、FrontierCode 2.0 和 CritPt v2 上落后约 5 至 7 个月，而在 SimpleQA Verified 上落后约 28 个月。 [4]
- 若拟合趋势延续，Epoch AI 预计笔记本电脑规模的开放模型有望在 2027 年年中左右（90% 置信区间：2027 年 5 月至 11 月）追平 Claude Fable 5（ECI 163.6）。 [4]

## 时间线

- 2024-01-25: Epoch AI 2026 年 12 月滞后分析统计窗口的起点（当时估算的前沿模型与 <40B 开放权重模型差距为 6.3 个月）。 [4]
- 2026-12-06: HoneyHive Engineering 发布更新版技术综述，涵盖 ECI 的基准测试要求与局限性。 [7]
- 2026-12-18: Meta AI 发布 Muse Glimmer 1.5（30B），以 156.3 分创下 400 亿参数以下开放权重模型的 ECI 纪录。 [4]
- 2026-12-21: Epoch AI 执行 ECI 重拟合，作为其 12 月 22 日开放权重差距分析的基础；GPT-Ada 达到 177.4 分。 [4]
- 2026-12-22: Epoch AI 发布“数据洞察”，指出 400 亿参数以下开放权重模型的平均滞后期为 11.2 个月（从 6.3 个月扩大至 16.2 个月）。 [4]
- 2026-12-27: Epoch AI 公开的 ECI 模型得分与基准测试结果 CSV 文件标注的更新日期为 2026 年 12 月 27 日。 [3]

## 来源

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (访问于 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (访问于 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (访问于 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. 发布于 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (访问于 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (访问于 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (访问于 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. 发布于 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (访问于 2026-12-27; tier 3: official site)

## 引用本页

Mimirwiki. "Epoch 能力指数（Epoch Capabilities Index，ECI）." 版本 144d656f, 2026-12-27. https://mimirwiki.com/zh/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/zh/wiki/epoch-capabilities-index](https://mimirwiki.com/zh/wiki/epoch-capabilities-index)
