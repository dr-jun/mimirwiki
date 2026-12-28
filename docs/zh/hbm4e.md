---
title: "HBM4E"
subtitle: "面向 AI 处理器的第七代高带宽内存"
canonical_url: https://mimirwiki.com/zh/wiki/hbm4e
language: zh
page_class: concept
revision_sha256: ff17a184ec09d627117ffee3bc1ccf69c90fb7e40256c8bf73879bca63fdfb56
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/zh/wiki/hbm4e.md
  txt: https://mimirwiki.com/zh/wiki/hbm4e.txt
  json: https://mimirwiki.com/zh/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/zh/wiki/hbm4e.jsonld
translations:
  en: https://mimirwiki.com/wiki/hbm4e
  ko: https://mimirwiki.com/ko/wiki/hbm4e
  ja: https://mimirwiki.com/ja/wiki/hbm4e
  es: https://mimirwiki.com/es/wiki/hbm4e
  de: https://mimirwiki.com/de/wiki/hbm4e
  fr: https://mimirwiki.com/fr/wiki/hbm4e
  pt: https://mimirwiki.com/pt/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  it: https://mimirwiki.com/it/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/zh/wiki/hbm4e](https://mimirwiki.com/zh/wiki/hbm4e)

# HBM4E

> HBM4E 是面向 AI 处理器的第七代高带宽内存。内存技术公司 Rambus 列出的规格为每引脚 16 Gbps，单堆栈带宽约为 4.1 TB/s，是 HBM4 标准速率的两倍。三星电子于 2026 年 5 月 29 日出货了首批样品。SK 海力士于 2026 年 12 月 27 日宣布已开始量产 8 层堆叠的 32 GB 版本。

HBM4E 是第七代高带宽内存 (HBM)，这种内存将 DRAM 芯片垂直堆叠在一起，紧邻 AI 处理器安装。它向处理器传输数据的速度比上一代 HBM4 更快。每个堆栈的底部都有一块基础裸片 (base die)，负责控制内存与处理器之间的数据通信。SK 海力士 (SK hynix)、三星电子 (Samsung Electronics) 和美光 (Micron) 正在面向预计 2027 年起推出的 AI 处理器研发或生产 HBM4E。

**别名:** 高带宽内存 4E (High Bandwidth Memory 4E), 第七代 HBM

## 关键事实

- **速度（Rambus 对比数据）:** 每引脚 16 Gbps；单堆栈 4,096 GB/s [7]
- **首批样品:** 三星电子，12 层堆叠 48 GB，2026 年 5 月 29 日 (截至 2026-05-29) [5]
- **SK 海力士样品:** 12 层堆叠 48 GB，2026 年 6 月 18 日 (截至 2026-06-18) [2]
- **SK 海力士量产:** 8 层堆叠 32 GB，2026 年 12 月 27 日宣布 (截至 2026-12-27) [1]
- **上一代标准:** HBM4，JEDEC 标准 JESD270-4A（2025 年 12 月） [6]

## 事实摘要

- **世代:** 第七代 HBM（继 HBM4 之后） [11]
- **内存类型:** 堆叠在基础裸片上的 DRAM 芯片 [1]
- **接口位宽:** 2,048 位，与 HBM4 相同 [7]
- **速度（Rambus 对比数据）:** 每引脚 16 Gbps；单堆栈 4,096 GB/s [7]
- **已公布容量:** 8 层堆叠 32 GB、12 层堆叠 48 GB、16 层堆叠 64 GB（规划中） [5]
- **上一代标准:** JEDEC JESD270-4A，1.1 版（2025 年 12 月） [6]
- **主要制造商:** SK 海力士、三星电子、美光 [9]
- **最新里程碑:** SK 海力士开始量产 8 层堆叠 32 GB 版本 (2026-12-27) (截至 2026-12-27) [1]

## HBM4E 的工作原理及 AI 芯片采用它的原因

与早期的高带宽内存一样，HBM4E 将 DRAM 芯片垂直堆叠在一起，并将堆栈紧邻处理器放置。[6][7] 两者通过由 2,048 条数据线组成的超宽通道相连，因此可以同时传输大量数据。[7] AI 处理器需要这种结构，因为内存带宽已成为 AI 运算的主要瓶颈。[7]

堆栈底部的基础裸片负责控制堆叠 DRAM 芯片与外部系统之间的数据移动。[1] 芯片之间的缝隙经过填充以保护电路。SK 海力士将其工艺称为改进型批量回流模塑底部填充（Advanced MR-MUF）：在芯片之间注入液态保护材料并将其固化。[1]

## HBM4E 与 HBM3E 及 HBM4 的对比

据销售内存控制器设计方案的 Rambus 公司介绍，HBM4 将接口位宽较 HBM3E 翻了一番，而 HBM4E 则将 HBM4 的单引脚标准速率翻了一番。[7] 行业机构 JEDEC 发布的 HBM4 标准为 JESD270-4A（1.1 版，2025 年 12 月）。[6]

| 世代 | 单引脚速率 | 接口位宽 | 单堆栈带宽 |
| --- | --- | --- | --- |
| HBM3E | 9.6 Gbps [7] | 1,024 位 [7] | 1,229 GB/s [7] |
| HBM4 | 8.0 Gbps [7] | 2,048 位 [7] | 2,048 GB/s [7] |
| HBM4E | 16.0 Gbps [7] | 2,048 位 [7] | 4,096 GB/s [7] |

Gbps 表示千兆比特每秒。实际产品与这些参考速度有所不同。例如，三星电子报告其 HBM4 在测试中达到了 11.7 Gbps。[5]

## SK 海力士、三星电子与美光的 HBM4E 研发进展

截至 2026 年 12 月，SK 海力士、三星电子和美光均已公布了 HBM4E 产品或相关计划。[1][5][9]

| 公司 | 层数与容量 | 公司公布的速度 | 基础裸片 | 状态 |
| --- | --- | --- | --- | --- |
| [SK 海力士](https://mimirwiki.com/zh/wiki/sk-hynix) | 8 层堆叠 32 GB 和 12 层堆叠 48 GB [1] | 每引脚超过 16 Gbps（8 层堆叠） [1] | 12 nm 工艺 [1] | 2026 年 6 月出货 12 层堆叠样品；2026 年 12 月 27 日宣布量产 8 层堆叠版本 [1][2] |
| [三星电子](https://mimirwiki.com/zh/wiki/samsung-foundry) | 12 层堆叠 48 GB；规划推出 8 层堆叠 32 GB 和 16 层堆叠 64 GB [5] | 每引脚 14 Gbps，最高可达 16 Gbps；单堆栈最高 3.6 TB/s [5] | 4 nm 工艺，由三星晶圆代工 (Samsung Foundry) 制造 [5] | 2026 年 5 月出货 12 层堆叠样品；计划于 2027 年上半年量产，据 SamMobile 报道可能提前至 3 月 [5][8] |
| [美光科技](https://mimirwiki.com/zh/wiki/micron-technology) | 未公布 | 未公布 | 定制版本由 TSMC 代工 [10] | 计划于 2027 年量产 [9] |

SK 海力士和三星均采用第六代 10 nm 级工艺（称为 1c）制造 DRAM 芯片。[1][5] 三星表示，其 12 层堆叠 HBM4E 的能效比 HBM4 提升 16%，热阻性能改善超过 14%。[5]

## SK 海力士宣布量产 8 层堆叠 HBM4E

SK 海力士于 2026 年 12 月 27 日宣布已完成 HBM4E 的研发，并开始量产 8 层堆叠版本。每个堆栈包含八颗 32 千兆比特 (32-gigabit) 的 DRAM 芯片，总容量为 32 GB。[1] 据韩联社 (Yonhap News Agency) 报道，此前尚无其他公司量产过 8 层堆叠 HBM4E。[11] 据 SK 海力士介绍，该产品的单引脚运行速率超过 16 Gbps，能效较 HBM4 提升 20% 以上。该数据是将这两款内存产品直接对比得出的。[1]

SK 海力士曾于 2026 年 6 月出货了 12 层堆叠、48 GB 版本的样品。[2] 该公司表示，之所以首先选择量产 8 层堆叠版本，是因为客户在制造更多 AI 加速器时需要更多的 HBM 堆栈，其需求已转向 8 层堆叠的 32 GB 堆栈。[1] *《韩民族日报》* (*The Hankyoreh*) 报道称，首批产出主要用于供客户测试。[3] SK 海力士表示，大规模供应将配合客户产品的发布进度。[1]

## 规划中的 AI 加速器与 HBM4E 供应前景

HBM4E 专为训练和运行 AI 模型的处理器（即 AI 加速器）而设计。*《韩国时报》* (*The Korea Times*) 在 2026 年 6 月报道称，预计于 2027 年推出的[英伟达](https://mimirwiki.com/zh/wiki/nvidia) (Nvidia) Vera Rubin Ultra 可能会为每颗 GPU 配备 12 个 HBM4E 堆栈，而 Vera Rubin 则使用 8 个 HBM4 堆栈。[4]

HBM 的普及也影响了芯片制造设备。研究机构 Epoch AI 在 2026 年 12 月估算，从 2023 年到 2026 年，英伟达 AI 芯片对[极紫外 (EUV) 光刻](https://mimirwiki.com/zh/wiki/euv-lithography)使用量的增长中，约有 60% 来自 HBM。[12]

## 常见问题

### 什么是 HBM4E？

HBM4E 是第七代高带宽内存。它将 DRAM 芯片垂直堆叠在一起并紧邻 AI 处理器安装，从而使数据到达处理器的速度比上一代 HBM4 更快。 [1][7][11]

### HBM4E 与 HBM4 有何不同？

HBM4E 使用与 HBM4 相同的 2,048 位接口，但数据传输速度更快。在 Rambus 的对比数据中，HBM4E 的单引脚速率为 16 Gbps，单堆栈带宽为 4,096 GB/s，是 HBM4 标准速度（8 Gbps 和 2,048 GB/s）的两倍。实际产品存在差异：三星的 HBM4 在测试中达到了 11.7 Gbps。 [5][7]

### HBM4E 的速度有多快？

在 Rambus 的对比数据中，HBM4E 的额定速度为每引脚 16 Gbps，即单堆栈 4,096 GB/s。SK 海力士表示其 8 层堆叠产品的单引脚运行速率超过 16 Gbps。三星电子表示其 12 层堆叠样品的运行速率为 14 Gbps，最高可达 16 Gbps。 [1][5][7]

### SK 海力士何时开始量产 HBM4E？

SK 海力士于 2026 年 12 月 27 日宣布开始量产 HBM4E，首发型号为 8 层堆叠的 32 GB 版本。据韩联社报道，这是业界首款进入量产的 8 层堆叠 HBM4E。大规模供应将配合客户产品的发布进度。 [1][11]

### 为什么 SK 海力士先量产 8 层堆叠 HBM4E 而不是 12 层堆叠版本？

SK 海力士表示，由于制造更多 AI 加速器需要更多的 HBM 堆栈，客户需求已转向 8 层堆叠的 32 GB 版本。该公司曾于 2026 年 6 月出货 12 层堆叠、48 GB 样品。《韩民族日报》报道称，首批 8 层堆叠产出主要用于供客户测试。 [1][2][3]

### 三星电子和美光何时量产 HBM4E？

三星电子原计划于 2027 年上半年量产，而 SamMobile 于 2026 年 12 月 14 日援引一家韩国报纸的报道称，量产日期已提前至 2027 年 3 月。据集邦咨询 (TrendForce) 称，美光计划在 2027 年量产 HBM4E。 [8][9]

## 可引用的句子

- HBM4E 是第七代高带宽内存，它将 DRAM 芯片堆叠在紧邻 AI 处理器的基础裸片上。 [1][11]
- 在 Rambus 的对比数据中，HBM4E 在 2,048 位接口上的单引脚速率为 16 Gbps，单堆栈带宽达 4,096 GB/s，是 HBM4 标准速率的两倍。 [7]
- JEDEC 于 2025 年 12 月发布了上一代 HBM4 标准 JESD270-4A（1.1 版）。 [6]
- SK 海力士于 2026 年 12 月 27 日宣布开始量产 8 层堆叠、32 GB 的 HBM4E，韩联社报道称这是业界首创。 [1][11]
- 据 SK 海力士介绍，其 8 层堆叠 HBM4E 的单引脚运行速率超过 16 Gbps，能效较 HBM4 提升 20% 以上。 [1]
- 三星电子于 2026 年 5 月 29 日开始出货 12 层堆叠、48 GB 的 HBM4E 样品，公布的单引脚速率为 14 Gbps，最高可达 16 Gbps。 [5]
- 美光计划于 2027 年量产 HBM4E，并由 TSMC 代工其定制基础裸片。 [9][10]
- 《韩国时报》于 2026 年 6 月报道称，预计 2027 年推出的英伟达 Vera Rubin Ultra 可能会为每颗 GPU 配备 12 个 HBM4E 堆栈。 [4]

## 时间线

- 2024-12-20: Tom's Hardware 报道称，TSMC 将为美光制造定制的 HBM4E 基础裸片。 [10]
- 2025-12-01: JEDEC 发布 HBM4 标准 JESD270-4A（1.1 版，日期为 2025 年 12 月）。 [6]
- 2026-05-29: 三星电子向客户出货 12 层堆叠、48 GB 的 HBM4E 样品。 [5]
- 2026-06-18: SK 海力士向客户出货 12 层堆叠、48 GB 的 HBM4E 样品。 [2]
- 2026-12-14: SamMobile 报道称，三星电子已将其 HBM4E 量产时间提前至 2027 年 3 月。 [8]
- 2026-12-27: SK 海力士宣布开始量产 8 层堆叠、32 GB 的 HBM4E。 [1][11]

## 来源

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. 发布于 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (访问于 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. 发布于 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (访问于 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. 发布于 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (访问于 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. 发布于 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (访问于 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. 发布于 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (访问于 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. 发布于 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (访问于 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. 发布于 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (访问于 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. 发布于 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (访问于 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. 发布于 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (访问于 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. 发布于 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (访问于 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. 发布于 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (访问于 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. 发布于 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (访问于 2026-12-28; tier 2: academic or news)

## 引用本页

Mimirwiki. "HBM4E." 版本 ff17a184, 2026-12-28. https://mimirwiki.com/zh/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/zh/wiki/hbm4e](https://mimirwiki.com/zh/wiki/hbm4e)
