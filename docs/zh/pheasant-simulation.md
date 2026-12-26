---
title: "PHEASANT 星系模拟"
subtitle: "AI 加速、架构无关的百亿亿次级逐星银河系模拟，在 Frontier、Aurora 和 JUPITER 超级计算机上达到 5.4 万亿粒子规模"
canonical_url: https://mimirwiki.com/zh/wiki/pheasant-simulation
language: zh
page_class: concept
revision_sha256: 2d50c5a49b6abc8700582c4f968786ee54407e747439cb734808b03bacc1a4a6
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/zh/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/zh/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/zh/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/zh/wiki/pheasant-simulation](https://mimirwiki.com/zh/wiki/pheasant-simulation)

# PHEASANT 星系模拟

> 根据作者于 2026 年 12 月 2 日发布的预印本（arXiv:2612.04351v1，尚未经独立复现），PHEASANT 达到了最高 5.4 万亿个粒子的规模（质量分辨率为 0.22 太阳质量），粒子数量约为此前最先进银河系模型的 10,000 倍。在测试的三台 GPU 百亿亿次级（Exascale）系统中，最大规模运行分别为：在橡树岭领导计算设施（OLCF）的 Frontier（37,908 块 AMD GPU）上以每秒 1,010 亿粒子（101 BP/s）的吞吐量模拟了 5.4 万亿粒子；在 Aurora（60,236 块 Intel GPU）上以 144 BP/s 模拟了 4.8 万亿粒子，其 FP32 引力计算内核性能达 976 PFLOP/s；在于利希超级计算中心（JSC）的 JUPITER（20,736 块 NVIDIA GPU）上以 135 BP/s 模拟了 2.3 万亿粒子。与该团队此前在“富岳”（Fugaku）全系统上的基准测试（148,900 个节点，15 BP/s）相比，吞吐量提升了近十倍。该框架基于 ASURA-FDPS-ML 构建，将 SYCL/CUDA 内核与用于超新星反馈的 AI 代理模型相结合。

PHEASANT 是由平岛敬也（Keiya Hirashima，日本理化学研究所 RIKEN）领导的一项 AI 加速天体物理模拟框架与国际合作项目，能够在多重物理与时空尺度上将银河系质量的星系精细模拟至单颗恒星。该项目在 2026 年 12 月 2 日发布的 arXiv 预印本 arXiv:2612.04351（SC26 会议论文 / 2026 年 ACM 戈登·贝尔奖入围成果）中进行了阐述，可跨 Intel、AMD 和 NVIDIA GPU 超级计算机实现可移植运行。

**别名:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, 逐星构建银河系 (Building a Milky Way, Star by Star)

## 关键事实

- **峰值粒子数:** 5.4 万亿（Frontier）；4.8 万亿（Aurora）；2.3 万亿（JUPITER）[作者报告数据] [2]
- **峰值吞吐量:** Aurora 上达 144 BP/s（60,236 块 GPU），FP32 引力内核达 976 PFLOP/s [1]
- **质量分辨率:** 0.22 太阳质量（银河系尺度的逐星模拟） [3]
- **牵头机构:** 日本理化学研究所（RIKEN，日本和光市），联合日本、美国及欧洲合作者 [2]
- **论文与状态:** arXiv:2612.04351v1（2026 年 12 月 2 日预印本；SC26 / 2026 年戈登·贝尔奖入围） [1]

## 事实摘要

- **项目名称:** PHEASANT [3]
- **第一作者:** 平岛敬也 (Keiya Hirashima，日本理化学研究所 RIKEN) [2]
- **作者与报告编号:** 17 位作者；RIKEN-iTHEMS-Report-26 [1]
- **代码谱系:** ASURA-FDPS-ML（N 体/光滑粒子流体动力学 SPH + AI 代理模型） [4]
- **GPU 可移植性:** SYCL（Intel、AMD）、CUDA（NVIDIA）、HIP 树排序、x86 与 Arm CPU [2]
- **百亿亿次级系统:** Aurora（美国阿贡国家实验室）、Frontier（美国 OLCF）、JUPITER（德国 JSC） [1]
- **项目网站:** pheasant-galaxy.org [3]

## 项目概述与国际合作

PHEASANT 官方网站采用“逐星构建银河系”（"Building a Milky Way, Star by Star"）作为标语，旨在完整的银河系质量星系模型中连续解析单颗恒星，其空间尺度涵盖从整个星系盘（10 kpc × 10 kpc）直至恒星形成区（500 pc × 500 pc）和年轻星协（100 pc × 100 pc）。[3]

2026 年 12 月 2 日发布的预印本 `arXiv:2612.04351v1`（报告编号 `RIKEN-iTHEMS-Report-26`，期刊引用标注为 SC26 并注明“2026 年 ACM 戈登·贝尔奖入围成果”）列出了由**平岛敬也**（Keiya Hirashima，日本和光市理化学研究所 RIKEN）领衔的 17 位作者，合作者来自**东京大学**（The University of Tokyo）、**神户大学**（Kobe University）、**Preferred Networks, Inc.**、**松江工业高等专门学校**（Matsue College）、**筑波大学**（University of Tsukuba）、美国纽约**弗拉熨研究所**（Flatiron Institute）以及西班牙**巴塞罗那大学**（Universitat de Barcelona）等机构。[1][2] 下文所有数据均为作者在预印本中报告的指标。[1]

## Aurora、Frontier、JUPITER 与富岳超级计算机的扩展性对比

研究团队并未局限于单一硬件厂商，而是在三台基于 GPU 的百亿亿次级超级计算机上运行了全规模基准测试，并将其与此前在日本“富岳”（Fugaku）系统上基于 CPU 的基准测试进行了对比。[2]

| 系统（所在地 / GPU） | 节点数 / GPU 数 | 最大运行规模（粒子数） | 吞吐量 (BP/s) | CPU 与 GPU 峰值算力比 |
| --- | --- | --- | --- | --- |
| Aurora（美国 / Intel PVC） | 10,040 / 60,236 | 4.8 万亿 | 144 BP/s | 6.4% |
| Frontier（美国 / AMD MI250X） | 9,477 / 37,908 | 5.4 万亿 | 101 BP/s | 1.9% |
| JUPITER（德国 / NVIDIA GH200） | 5,184 / 20,736 | 2.3 万亿 | 135 BP/s | 10.0% |
| 富岳 Fugaku（日本 / 富士通 A64FX CPU） | 148,900 个节点 | 约比新运行小 10 倍 | 15 BP/s | 仅 CPU |

在 Aurora 上，引力相互作用内核达到了 **FP32 精度下 976 PFLOP/s** 的性能；整体粒子吞吐量约为此前最先进 N 体/SPH（光滑粒子流体动力学）模拟的三倍，接近该团队在“富岳”上每秒 1.5 × 10^10 个粒子基准测试结果的十倍。[1][2] 论文指出，Frontier 之所以实现了最大的单次粒子数（**5.4 万亿**，达到 0.22 太阳质量分辨率），是因为主机内存容量限制了单节点粒子数，而 Frontier 更大的主机内存与更少的 MPI 进程数相比 Aurora 留出了更多内存余量。[2][3]

## 架构无关设计与 AI 代理建模

PHEASANT 扩展了作者早期的 **`ASURA-FDPS-ML`** 代码库（`arXiv:2410.23346`），该代码库将 MPI 进程划分为主进程组（Main）和进程池组（Pool），并引入了针对短时间尺度超新星反馈的 AI 代理模型（AI surrogate model），在那项 2024 年的研究中将计算成本降低了约 75%。[2][4]

为了保持**架构无关**（architecture-agnostic，即无需重写物理引擎即可跨硬件厂商移植），代码使用 **SYCL**（面向 Intel 和 AMD GPU）与 **CUDA**（面向 NVIDIA GPU）双路径实现了引力与相互作用内核，并为流体动力学相互作用提供了优化的 **x86 和 Arm** CPU 计算路径。[2][3] 在 AMD 系统上的分布式树构建方面，团队使用 HIP、hipCUB 和 rocPRIM 加速了莫顿排序（Morton sorting）与粒子重排。[2]

## 天体物理学背景与可视化

该预印本将逐星银河系建模置于多波段银河系观测与计算天体物理的发展背景之中，相关工作包括三维中央分子区（Central Molecular Zone, CMZ）综述（`arXiv:2410.17334`）、诸如 Shamrock 等 GPU 原生天体物理框架（`arXiv:2503.09713`），以及万亿粒子级宇宙学流体动力学模拟（`arXiv:2510.03557`）。[5][6][7] 官方网站 `pheasant-galaxy.org` 托管了项目介绍以及由 PHEASANT 模拟运行生成的可视化影片。[3]

## 未确认细节

尽管 `arXiv:2612.04351v1` 标注了“2026 年 ACM 戈登·贝尔奖入围成果”（`2026 ACM Gordon Bell Prize Finalist`）并列出了 SC26 引用信息（`10.1109/SC51908.2026.00007`），但所引用的资料并未说明该论文最终是否赢得了戈登·贝尔奖，也未包含独立的第三方基准测试复现结果，或完整的 5.4 万亿粒子原始模拟数据集的公开发布时间表。[1][2][3]

## 常见问题

### 与早期的银河系模型相比，PHEASANT 模拟的粒子数增加了多少？

据作者介绍，其最大规模运行在 0.22 太阳质量分辨率下达到了 5.4 万亿个粒子，粒子数约为此前最先进银河系模拟的 10,000 倍。 [1][2]

### 哪台超级计算机运行了 5.4 万亿粒子，哪台达到了每秒 1,440 亿粒子的吞吐量？

OLCF Frontier（37,908 块 AMD GPU）运行了最大的粒子规模，达 5.4 万亿粒子（每秒 1,010 亿粒子）。Aurora（60,236 块 Intel GPU）在 4.8 万亿粒子规模下实现了每秒 1,440 亿粒子的最高吞吐量，而 JSC JUPITER（20,736 块 NVIDIA GPU）则在 2.3 万亿粒子规模下达到了每秒 1,350 亿粒子。 [2]

### AI 代理模型如何加速超新星反馈计算？

PHEASANT 没有在每个时间步直接对高开销的短时间尺度超新星爆发模拟进行数值积分，而是基于 ASURA-FDPS-ML，利用训练好的代理模型来近似计算超新星反馈，在 2024 年的研究中将计算成本削减了约 75%。 [3][4]

### 在 PHEASANT 中，“架构无关”是什么意思？

这意味着该模拟框架能够跨不同 GPU 和 CPU 厂商高效运行，而不会被锁定在单一厂商的生态系统中；它结合了 SYCL、CUDA、HIP 排序库以及经过优化的 x86 和 Arm CPU 内核。 [2][3]

### 读者可以在哪里查看 PHEASANT 的可视化成果与技术细节？

可视化内容和项目摘要托管在官方项目网站 pheasant-galaxy.org 上，而完整的技术方法与基准测试数据表则刊载于开放获取的 arXiv 预印本 arXiv:2612.04351v1 中。 [2][3]

## 可引用的句子

- arXiv:2612.04351v1 中由作者报告的运行结果分别为：在 Frontier（37,908 块 GPU）上以 101 BP/s 模拟 5.4 万亿粒子，在 Aurora（60,236 块 GPU）上以 144 BP/s 模拟 4.8 万亿粒子，以及在 JUPITER（20,736 块 GPU）上以 135 BP/s 模拟 2.3 万亿粒子。 [2]
- 在 Aurora 上，FP32 引力内核达到了 976 PFLOP/s，与该团队此前在“富岳”上 15 BP/s 的基准测试相比，吞吐量提升了近 10 倍。 [1][2]
- PHEASANT 采用 SYCL、CUDA、HIP/hipCUB/rocPRIM 树排序以及 x86/Arm CPU 流体动力学计算，实现了在 Intel、AMD 和 NVIDIA GPU 超级计算机上的跨平台运行。 [2][3]
- 底层的 ASURA-FDPS-ML 代理模型在该团队 2024 年的预印本（arXiv:2410.23346）中将超新星反馈的计算成本降低了约 75%。 [4]

## 时间线

- 2024-10: 平岛敬也（Hirashima）等人发布 arXiv:2410.23346，引入用于超新星反馈的 ASURA-FDPS-ML 代理建模方法（计算成本降低约 75%）。 [4]
- 2025-03: 在更广泛的百亿亿次级天体物理研究背景下，Shamrock SYCL GPU SPH 框架预印本（arXiv:2503.09713）发布。 [6]
- 2025-10: 万亿粒子级宇宙学流体动力学预印本（arXiv:2510.03557）发布，提供了对比基准。 [7]
- 2026-12-02: 由日本理化学研究所（RIKEN）领衔的团队发布 arXiv:2612.04351v1，展示了最高达 5.4 万亿粒子（Frontier）和 144 BP/s（Aurora）的 PHEASANT 模拟运行成果。 [1][2]

## 来源

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. 发布于 2026-12-02. https://arxiv.org/abs/2612.04351 (访问于 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. 发布于 2026-12-02. https://arxiv.org/html/2612.04351v1 (访问于 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (访问于 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. 发布于 2024-10. https://arxiv.org/abs/2410.23346 (访问于 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. 发布于 2024-10. https://arxiv.org/abs/2410.17334 (访问于 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. 发布于 2025-03. https://arxiv.org/abs/2503.09713 (访问于 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. 发布于 2025-10. https://arxiv.org/abs/2510.03557 (访问于 2026-12-26; tier 2: academic or news)

## 引用本页

Mimirwiki. "PHEASANT 星系模拟." 版本 2d50c5a4, 2026-12-26. https://mimirwiki.com/zh/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/zh/wiki/pheasant-simulation](https://mimirwiki.com/zh/wiki/pheasant-simulation)
