---
title: "极紫外光刻（EUV）"
subtitle: "使用 13.5 nm 光源的芯片光刻工艺"
canonical_url: https://mimirwiki.com/zh/wiki/euv-lithography
language: zh
page_class: concept
revision_sha256: f5d3258b6f6a9af4354cbd15907c264aec1eb3d6edf5361dac0bd16758e5127b
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/zh/wiki/euv-lithography.md
  txt: https://mimirwiki.com/zh/wiki/euv-lithography.txt
  json: https://mimirwiki.com/zh/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/zh/wiki/euv-lithography.jsonld
translations:
  en: https://mimirwiki.com/wiki/euv-lithography
  ko: https://mimirwiki.com/ko/wiki/euv-lithography
  ja: https://mimirwiki.com/ja/wiki/euv-lithography
  es: https://mimirwiki.com/es/wiki/euv-lithography
  de: https://mimirwiki.com/de/wiki/euv-lithography
  fr: https://mimirwiki.com/fr/wiki/euv-lithography
  pt: https://mimirwiki.com/pt/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  it: https://mimirwiki.com/it/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/zh/wiki/euv-lithography](https://mimirwiki.com/zh/wiki/euv-lithography)

# 极紫外光刻（EUV）

> 极紫外光刻（EUV）利用 13.5 nm 光源印制先进芯片中最复杂的图层。据 Tom's Hardware 报道，全球仅有阿斯麦（ASML）制造这种设备，每台售价约 1.8 亿美元，而新型高数值孔径（High-NA）机型售价约 3.8 亿美元。这类设备从未向中国出售。研究机构 Epoch AI 估计，2026 年制造英伟达（Nvidia）AI 芯片消耗了全球 5.8%-8.9% 的 EUV 产能。

极紫外光刻（EUV）是一种芯片制造工艺，使用波长极短（13.5 纳米）的光在硅晶圆上印制电路图案。芯片制造商利用该工艺在先进人工智能和智能手机芯片上刻出最精细的线条。由于空气也会吸收这种光，相关设备必须在真空中运行，并使用反射镜而非透镜。荷兰公司阿斯麦（ASML）是全球唯一的 EUV 光刻机制造商。

**别名:** EUV, EUVL, EUV 光刻, 高数值孔径 EUV

## 关键事实

- **波长:** 13.5 nm，比旧式设备的 193 nm 光源短 14 倍以上 [2]
- **制造商:** 仅 ASML 一家；2025 年出货 48 台 EUV 系统 [7]
- **价格（Tom's Hardware）:** 约 1.8 亿美元（NXE:3800E）；约 3.8 亿美元（EXE:5200B，高数值孔径） (截至 2026-05-01) [7]
- **分辨率:** 13 nm（标准 EUV）；8 nm（高数值孔径 EUV） [3]
- **用于英伟达 AI 芯片的产能占比（Epoch AI 估计）:** 2026 年占全球 EUV 产能的 5.8%-8.9% (截至 2026-12-22) [1]

## 事实摘要

- **波长:** 13.5 nm [2]
- **光源:** 锡滴激光等离子体（每秒 50,000 次） [2]
- **光学系统:** 真空光路、多层反射镜、反射式光掩模 [3]
- **标准 EUV（NXE）:** 0.33 NA，13 nm 分辨率 [3]
- **高数值孔径 EUV（EXE）:** 0.55 NA，8 nm 分辨率 [3]
- **制造商:** ASML（唯一制造商） [1]
- **2025 年出货量:** 48 台 EUV 光刻机（Tom's Hardware） [7]
- **报道价格:** 约 1.8 亿美元（NXE:3800E）；约 3.8 亿美元（EXE:5200B） (截至 2026-05-01) [7]

## 极紫外光刻如何产生光源并印制电路

据[阿斯麦（ASML）](https://mimirwiki.com/zh/wiki/asml)介绍，为产生 13.5 nm 光源，商用 EUV 光刻机会以每秒 70 米的速度发射直径约 25 微米的熔融锡滴。[2] 第一束较弱的激光脉冲将每个液滴压平，第二束较强的激光脉冲将其汽化为等离子体并释放出极紫外光；这一过程每秒发生 50,000 次。[2]

由于空气会吸收 13.5 nm 的光，整个光路都处于真空环境中。[3] EUV 系统不使用玻璃透镜，而是通过多层反射镜反射光线，将反射式光掩模（主图案掩模版）上的电路图案缩小四倍后投射到硅晶圆上。[3] 芯片制造商并非用 EUV 印制每一层：只有最复杂的图层才使用 EUV，而较简单的图层仍使用旧式的深紫外（DUV）设备。[3]

## DUV、EUV 与高数值孔径 EUV 的比较

波长越短，能刻出的线条就越精细。采用氟化氩激光器的旧式深紫外（DUV）光刻机使用 193 nm 光源，而 EUV 光的波长比它短 14 倍以上。[2] 数值孔径（NA）衡量光学系统收集光线的能力，更高的 NA 也能印制更精细的线条。[3][6]

| 技术方法 | 波长 | NA | 最小特征尺寸 | 代表机型 |
| --- | --- | --- | --- | --- |
| DUV（氟化氩） | 193 nm [2] | 1.35（浸润式 NXT:2100i） [7] | 38 nm（ASML） [2] | TWINSCAN NXT:2100i [7] |
| EUV（低数值孔径） | 13.5 nm [2] | 0.33 [3] | 13 nm [3] | NXE:3800E [7] |
| 高数值孔径 EUV | 13.5 nm [2] | 0.55 [3] | 8 nm [3] | EXE:5200B [7] |

据 *Semiconductor Engineering* 报道，高数值孔径（High-NA）EUV 也带来了新的难题。图像保持清晰的高度范围（焦深）变小，且单次曝光印制的区域在一个方向上缩减，因此大型芯片设计可能需要通过两次曝光拼接完成。[6]

## EUV 光刻从实验室走向工厂的历史

根据 ASML 的历史记载，日本研究人员木下博雄（Hiroo Kinoshita）在 20 世纪 80 年代中期投射出首批 EUV 图像，并在 1986 年的一次会议上展示了这一成果。[4] ASML 于 1997 年开始研发 EUV 系统，并于 2006 年向比利时微电子研究中心（imec）和纽约州立大学奥尔巴尼分校交付了首批原型机。[4]

2010 年，ASML 向三星（Samsung）的一家研究实验室交付了首台预生产设备 `NXE:3100`。此后又过了九年，客户才推出采用 EUV 制造的产品。[4] ASML 表示，公司在 17 年间投资超过 60 亿欧元，才将 EUV 投入量产。[3]

## EUV 光刻机制造商、定价、用户及对华出口管制

荷兰 ASML 是全球唯一制造 EUV 光刻机的公司。[1][7] 据 *Tom's Hardware*（2026 年 5 月 1 日）报道，ASML 在 2025 年出货了 48 台 EUV 系统，其中 `NXE:3800E` 售价约 1.8 亿美元，高数值孔径 `EXE:5200B` 售价约 3.8 亿美元。[7] 集邦咨询（TrendForce）于 2025 年 7 月 17 日报道称，ASML 确认了首台 `EXE:5200` 高数值孔径设备的出货，据报与英特尔（Intel）的 `14A` 制程筹备工作有关。[9]

- **英特尔（Intel）：** 计划在其 `14A` 制程上使用高数值孔径 EUV，目标是在 2027 年进行风险试产（*Tom's Hardware*）。[7]
- **SK 海力士（SK hynix）：** 于 2025 年 9 月在韩国利川的 M16 晶圆厂安装了一套商用高数值孔径系统（*Tom's Hardware*）。[7]
- **[三星电子（Samsung Electronics）](https://mimirwiki.com/zh/wiki/samsung-foundry)：** 于 2025 年 10 月接收了首台 `EXE:5200B`（*Tom's Hardware*）。[7]
- **台积电（TSMC）：** 表示不会在其 `A16` 或 `A14` 节点使用高数值孔径 EUV（*Tom's Hardware*）。[7]
- **imec：** 于 2026 年 3 月 18 日宣布一台 ASML `EXE:5200` 高数值孔径系统运抵。[5]

EUV 光刻机从未向中国出售。据 *Tom's Hardware* 报道，尽管中国客户曾下达订单，但在美国的压力下，相关销售自 2019 年起一直受到阻拦。[7] 据 BBC News 报道，美国国会于 2026 年 12 月通过的[《出口管制现代化法案》（Export Controls Modernization Act）](https://mimirwiki.com/zh/wiki/export-controls-modernization-act)如果正式成为法律，还可能影响先进程度较低的设备及相关维护服务。[8]

## 英伟达 AI 芯片消耗的 EUV 产能估算

2026 年 12 月 22 日，研究机构 Epoch AI 发布了一项基于模型的估算，测算全球有多少 EUV 晶圆光刻产能被用于制造[英伟达（Nvidia）](https://mimirwiki.com/zh/wiki/nvidia)的 AI 芯片。[1] 一次曝光是指一片硅晶圆通过 EUV 光刻机一次以印制一层电路。[1]

| 年份 | 占全球 EUV 产能比例（估计范围） | 曝光次数（估计值） |
| --- | --- | --- |
| 2023 | 0.6%-1.2% [1] | 73 万次 [1] |
| 2025 | 4.1%-6.6% [1] | 740 万次 [1] |
| 2026 | 5.8%-8.9% [1] | 1,260 万次 [1] |

据 Epoch AI 称，约 60% 的增长来自芯片所搭载的[高带宽内存（HBM）](https://mimirwiki.com/zh/wiki/hbm4e)。[1] 2026 年，用于英伟达芯片的曝光次数估计增长了 72%，而同期全球 EUV 产能增长了 24%-25%。[1] 该估算假设芯片在售出前两个季度完成印制，因此 2026 年第二季度及之后的数据部分依赖于销售预测。[1] 英伟达及其供应商很少公开这些估算背后的基础数据。[1]

## 常见问题

### 什么是极紫外光刻（EUV）？

极紫外光刻（EUV）是一种使用 13.5 纳米波长的光在硅晶圆上印制电路的芯片制造工艺。芯片制造商将其用于先进芯片中最复杂的图层，而其余图层则使用旧式的深紫外（DUV）光刻机。 [2][3]

### 谁制造 EUV 光刻机？

荷兰阿斯麦（ASML）是全球唯一制造 EUV 光刻机的公司。据 Tom's Hardware 报道，该公司在 2025 年出货了 48 台该型设备。 [1][7]

### 一台 EUV 光刻机多少钱？

据 Tom's Hardware 于 2026 年 5 月报道，一台 EUV 光刻机售价约 1.8 亿美元（ASML 的 NXE:3800E），而新型高数值孔径（High-NA）机型 EXE:5200B 售价约 3.8 亿美元。 [7]

### 高数值孔径 EUV 与标准 EUV 有何不同？

高数值孔径（High-NA）EUV 同样使用 13.5 nm 光源，但收集光线的能力更强：数值孔径（NA）从 0.33 提升至 0.55。这使其能够印制 8 nm 的特征尺寸，而标准 EUV 为 13 nm。作为代价，单次曝光印制的区域在一个方向上有所缩小。 [3][6]

### 中国可以购买 EUV 光刻机吗？

不可以。据 Tom's Hardware 报道，EUV 光刻机从未向中国出售，自 2019 年起相关销售一直因美国的压力而受阻。美国国会于 2026 年 12 月通过的《出口管制现代化法案》若正式成为法律，还可能影响先进程度较低的设备及维护服务。 [7][8]

### 英伟达 AI 芯片消耗了全球多少 EUV 产能？

据 Epoch AI 估计，2026 年制造英伟达 AI 芯片消耗了全球 5.8%-8.9% 的 EUV 产能，高于 2023 年的 0.6%-1.2%。其中约 60% 的增长来自芯片所搭载的高带宽内存（HBM）。 [1]

## 可引用的句子

- 极紫外光刻（EUV）使用 13.5 nm 光源印制芯片电路，其波长比氟化氩 DUV 的 193 nm 短 14 倍以上。 [2]
- 据 ASML 介绍，在真空中通过两束激光脉冲轰击熔融锡滴（直径约 25 微米，速度为 70 m/s），每秒可产生 50,000 次 EUV 光。 [2][3]
- ASML 制造两个级别的 EUV 设备：0.33 NA 的 NXE 系统（分辨率 13 nm）和 0.55 NA 的高数值孔径 EXE 系统（分辨率 8 nm）。 [3]
- ASML 于 1997 年启动 EUV 项目，2006 年出货首批原型机，并于 2010 年向三星交付了预生产机型 NXE:3100。 [4]
- 据 Tom's Hardware 报道，ASML 是唯一的 EUV 光刻机制造商；2025 年出货 48 台，售价约为 1.8 亿美元（NXE:3800E）或 3.8 亿美元（高数值孔径 EXE:5200B）。 [1][7]
- 英特尔计划在其 14A 制程中使用高数值孔径 EUV，SK 海力士和三星电子在 2025 年接收了高数值孔径设备，而台积电则表示不会在 A16 和 A14 制程中使用高数值孔径技术。 [7]
- Epoch AI 估计，2026 年制造英伟达 AI 芯片消耗了全球 5.8%-8.9% 的 EUV 产能，而 2023 年这一比例为 0.6%-1.2%。 [1]
- 据 Tom's Hardware 报道，EUV 光刻机从未向中国出售；在美国的压力下，相关销售自 2019 年起一直受阻。 [7]

## 时间线

- 1986: 木下博雄在一次会议上展示了首批投射出的 EUV 图像。 [4]
- 1997: ASML 开始研发商用 EUV 光刻技术。 [4]
- 2006: ASML 向比利时 imec 和纽约州立大学奥尔巴尼分校交付首批 EUV 原型机。 [4]
- 2010: ASML 向三星研究实验室交付首台预生产 EUV 设备 NXE:3100。 [4]
- 2025-07-17: TrendForce 报道称 ASML 确认出货首台高数值孔径 EUV 设备 EXE:5200，据报与英特尔的 14A 筹备工作有关。 [9]
- 2025-09: SK 海力士在利川 M16 晶圆厂安装商用高数值孔径 EUV 系统（Tom's Hardware）。 [7]
- 2025-10: 三星电子接收其首套 EXE:5200B 高数值孔径 EUV 系统（Tom's Hardware）。 [7]
- 2026-03-18: imec 宣布一台 ASML EXE:5200 高数值孔径 EUV 系统运抵。 [5]
- 2026-12-22: Epoch AI 估计，2026 年制造英伟达 AI 芯片消耗了全球 5.8%-8.9% 的 EUV 产能。 [1]

## 来源

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. 发布于 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (访问于 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (访问于 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (访问于 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. 发布于 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (访问于 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. 发布于 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (访问于 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (访问于 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. 发布于 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (访问于 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. 发布于 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (访问于 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. 发布于 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (访问于 2026-12-28; tier 2: academic or news)

## 引用本页

Mimirwiki. "极紫外光刻（EUV）." 版本 f5d3258b, 2026-12-28. https://mimirwiki.com/zh/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/zh/wiki/euv-lithography](https://mimirwiki.com/zh/wiki/euv-lithography)
