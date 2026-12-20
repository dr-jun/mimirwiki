---
title: "CANOS电网模型"
subtitle: "谷歌DeepMind推出的图神经网络模型家族，用于快速交流潮流计算与电网阻塞优化"
canonical_url: https://mimirwiki.com/zh/wiki/canos-power-grid
language: zh
page_class: concept
revision_sha256: ac1967f0eb6aefd2396a9bd7e11c96a93de50752a130c564dec7fe5514a45b15
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/zh/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/zh/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/zh/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/zh/wiki/canos-power-grid](https://mimirwiki.com/zh/wiki/canos-power-grid)

# CANOS电网模型

> CANOS是谷歌DeepMind用于电网优化的、受物理约束的图神经网络模型家族。该系列于2024年3月发表，用于交流最优潮流（AC-OPF）。2026年12月，它扩展出CANOS-PST（控制移相变压器，合成测试中过载减少31%）和CANOS-Switch（重构变电站开关，合成测试中过载减少21%），速度可达毫秒级。

CANOS是谷歌DeepMind推出的一组图神经网络研究模型，可在遵循电网物理规律的前提下求解交流电网优化问题。在2024年交流最优潮流（AC-OPF）求解器的基础上，DeepMind于2026年12月11日推出了CANOS-PST和CANOS-Switch，分别利用移相变压器和变电站开关来缓解线路阻塞。

**别名:** CANOS, CANOS-PST, CANOS-Switch

## 关键事实

- **CANOS原始论文:** 2024年3月26日（arXiv:2403.17660） [4]
- **CANOS-PST/Switch博客文章:** 2026年12月11日（谷歌DeepMind） [1]
- **CANOS-PST控制设备:** 移相变压器（PST） [1]
- **CANOS-Switch控制设备:** 变电站开关（拓扑结构） [1]
- **合成测试过载降低幅度:** 31%（PST）/ 21%（Switch） (截至 2026-12-11) [1]

## 事实摘要

- **开发者:** 谷歌DeepMind（Google DeepMind） [1]
- **模型类型:** 图神经网络 + 可微分潮流计算 [1]
- **基础模型（2024）:** CANOS（交流最优潮流，最多10,000个母线） [4]
- **CANOS-PST论文:** arXiv:2612.08029（提交于2026年10月15日） [2]
- **CANOS-Switch论文:** arXiv:2612.11860（提交于2026年12月7日） [3]
- **DeepMind发布时间:** 2026年12月11日 [1]
- **引用的美国阻塞成本:** 2025年超过170亿美元（Switch论文） [3]
- **评估数据集:** 模拟美国电网的合成数据与ARPA-E GO数据 [1]

## CANOS电网模型背景与2024年交流最优潮流基础

输电网阻塞是指特定输电线路达到容量上限，而相邻线路仍有余量的情况，这迫使电网运营者依赖代价高昂的发电机再调度或削减出力。[1][3] CANOS-Switch预印本指出，仅在美国，2025年的输电阻塞成本就超过170亿美元。[3]

2024年3月，研究人员发表了原始的**CANOS**模型（`arXiv:2403.17660`）。这是一种为交流最优潮流（AC-OPF）训练的图神经网络，在最多含10,000个母线的电网上，包括在N-1拓扑扰动下，它能在33至65毫秒内预测出成本与真实AC-OPF解相差不超过1%的解。[4] 该研究方向与更广泛的物理信息潮流计算研究，以及拓扑感知神经代理模型相关。[5][6][7]

## CANOS-PST与CANOS-Switch对比

2026年12月11日，谷歌DeepMind联合发布了两款阻塞管理模型。二者均扩展自CANOS，并嵌入了可微分潮流求解器，使预测的设置符合交流功率平衡的物理规律。[1][2]

| 模型 | 受控设备 | 问题类别 | 合成测试结果（2026年12月） |
| --- | --- | --- | --- |
| CANOS（2024年基础模型） | 发电机出力调度 | 交流最优潮流 | 成本误差在1%以内，33至65毫秒，最多10,000个母线 [4] |
| CANOS-PST（`2612.08029`） | 移相变压器（PST） | 潮流控制（混合整数非线性规划，MINLP，分接头设置） | 过载减少31%（29台PST），速度快2至3个数量级 [1][2] |
| CANOS-Switch（`2612.11860`） | 变电站开关 | 拓扑优化（MINLP） | 过载减少21%（15个开关），对比快速近似方法的10%和较慢优化器的20% [1][3] |

DeepMind在两款新模型上的评估，使用了模拟美国输电系统的合成电网（包括CANOS-Switch论文中的37、617和2,000母线网络，以及博客摘要中超过1,000座变电站的电网），并使用了ARPA-E电网优化竞赛的数据。[1][3]

## CANOS电网模型的潜在规划与运行用途

由于传统混合整数非线性规划（MINLP）优化器在真实电网规模下速度较慢，DeepMind指出，毫秒级推理可使运营者在日常阻塞管理和长期规划中评估数千种候选方案。[1][2] 例如，规划人员在筛选拟建的太阳能或风电场时，可以检验PST分接头调整或开关重构能否释放现有输电余量，而不必直接否决项目。[1]

## CANOS电网模型的局限性与未经证实的事项

谷歌DeepMind明确将CANOS-PST和CANOS-Switch定性为基于合成数据集评估的研究模型，而非基于实际电网的评估。[1] 目前，这两款模型分别优化PST和变电站开关，而真实的调度控制室需要协调多种类型的设备。[1] DeepMind表示，在任何实际运行部署之前，领域专家必须进行严格的离线测试，并与实时运行结果进行对比。截至2026年12月20日，实际安全性验证、经济节约效果以及电力公司的采用时间表仍未得到证实。[1]

## 常见问题

### CANOS-PST与CANOS-Switch有何区别？

CANOS-PST优化移相变压器（PST）的离散分接头设置，以引导线路间的潮流分布；CANOS-Switch则优化变电站开关的开合配置，以重构电网拓扑结构。 [1][2][3]

### CANOS-PST和CANOS-Switch在DeepMind的测试中表现如何？

在模拟美国电网、包含1,000多座变电站的合成网络上，CANOS-PST使线路总过载减少了31%，与传统优化器结果相当，但速度快2至3个数量级。CANOS-Switch使过载减少了21%，而快速近似求解器为10%，较慢的优化器为20%。 [1]

### 原始CANOS模型是何时发表的？

原始CANOS交流最优潮流论文（arXiv:2403.17660）提交于2024年3月26日。CANOS-PST预印本（arXiv:2612.08029）记录的提交日期为2026年10月15日，CANOS-Switch（arXiv:2612.11860）为2026年12月7日。 [2][3][4]

### CANOS-PST和CANOS-Switch是否已部署在实际商业电网上？

目前没有报告任何已确认的实际部署。谷歌DeepMind表示，两款模型均仅在合成数据集上测试，在进入调度控制室部署之前，需要经过严格的离线测试和领域专家评估。 [1]

## 可引用的句子

- 谷歌DeepMind于2026年12月11日推出了CANOS-PST和CANOS-Switch，它们扩展了2024年3月发布的CANOS交流最优潮流求解器。 [1][4]
- CANOS-PST预测移相变压器的离散分接头设置，而CANOS-Switch预测变电站开关的配置。 [1][2][3]
- 两款模型都将图神经网络与嵌入式可微分潮流求解器相结合，以确保满足交流功率平衡的物理约束。 [1][2]
- 在包含1,000多座变电站的合成电网中，DeepMind报告称CANOS-PST（29台PST）使过载减少31%，CANOS-Switch（15个开关）使过载减少21%。 [1]
- CANOS-Switch预印本引用的数据显示，2025年美国输电阻塞成本超过170亿美元。 [3]
- 截至2026年12月20日，CANOS-PST和CANOS-Switch仍是基于合成数据评估的研究模型，尚无确认的实际电网部署时间表。 [1]

## 时间线

- 2024-03-26: 原始CANOS神经网络交流最优潮流求解器论文（arXiv:2403.17660）提交。 [4]
- 2026-10-15: CANOS-PST论文（arXiv:2612.08029）在arXiv上提交。 [2]
- 2026-12-07: CANOS-Switch论文（arXiv:2612.11860）在arXiv上提交。 [3]
- 2026-12-11: 谷歌DeepMind发布博客文章，同时介绍CANOS-PST和CANOS-Switch。 [1]

## 来源

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. 发布于 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (访问于 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. 发布于 2026-10-15. https://arxiv.org/abs/2612.08029 (访问于 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. 发布于 2026-12-07. https://arxiv.org/abs/2612.11860 (访问于 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. 发布于 2024-03-26. https://arxiv.org/abs/2403.17660 (访问于 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (访问于 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. 发布于 2026-10-09. https://arxiv.org/abs/2610.13495 (访问于 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. 发布于 2021-10-06. https://arxiv.org/abs/2110.02672 (访问于 2026-12-20; tier 2: academic or news)

## 引用本页

Mimirwiki. "CANOS电网模型." 版本 ac1967f0, 2026-12-20. https://mimirwiki.com/zh/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/zh/wiki/canos-power-grid](https://mimirwiki.com/zh/wiki/canos-power-grid)
