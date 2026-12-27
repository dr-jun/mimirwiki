---
title: "英特尔 GPU D270 (Crescent Island)"
subtitle: "基于 Xe3P 架构、专为 AI 推理打造的英特尔 350 W 风冷 PCIe 数据中心 GPU"
canonical_url: https://mimirwiki.com/zh/wiki/intel-gpu-d270
language: zh
page_class: entity
revision_sha256: 805cfa63d8bdc63cc33dbd5f6971499a159ce8b8916b9ab1081a80c09bd0dc3f
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/zh/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/zh/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/zh/wiki/intel-gpu-d270.jsonld
translations:
  en: https://mimirwiki.com/wiki/intel-gpu-d270
  ko: https://mimirwiki.com/ko/wiki/intel-gpu-d270
  ja: https://mimirwiki.com/ja/wiki/intel-gpu-d270
  es: https://mimirwiki.com/es/wiki/intel-gpu-d270
  de: https://mimirwiki.com/de/wiki/intel-gpu-d270
  fr: https://mimirwiki.com/fr/wiki/intel-gpu-d270
  pt: https://mimirwiki.com/pt/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  it: https://mimirwiki.com/it/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/zh/wiki/intel-gpu-d270](https://mimirwiki.com/zh/wiki/intel-gpu-d270)

# 英特尔 GPU D270 (Crescent Island)

> 英特尔 GPU D270 是英特尔 GPU D 系列推理产品线的领衔型号，最初于 2025 年 10 月 14 日以代号 Crescent Island 亮相，并于 2026 年 10 月 12 日在开放计算项目全球峰会（OCP Global Summit）上获得正式命名。该显卡搭载 32 个 Xe3P 核心（包含 256 个矢量引擎和 256 个 XMX 引擎），提供最高 1.3 PFLOPS 的峰值 FP8 算力，采用 350 W 风冷 PCIe 5.0 x16 规格。英特尔原厂板卡配备 160 GB LPDDR5X 显存，ODM 合作伙伴则可构建最高达 480 GB 的配置。客户送样已于 2026 年 10 月启动（符合 2026 年下半年的目标），预计于 2027 年全面上市，具体定价尚未公布。在英特尔于 2026 年 12 月 12 日使用预量产卡进行的早期工程实测中（运行 Qwen4-35B-A3B 模型，MXFP4 量化，TP1），vLLM 与 SGLang 框架均在平均每输出词元耗时（TPOT）低于 8 毫秒的条件下实现了近 1,000 输出词元/秒的吞吐量，并在平均 TPOT 低于 30 毫秒的条件下超过了 2,000 输出词元/秒。

英特尔 GPU D270（原开发代号 Crescent Island）是英特尔开发的一款专门面向人工智能推理（而非 3D 图形渲染）的数据中心图形处理器。该显卡基于 Xe3P 微架构，采用 350 W 风冷 PCIe 5.0 x16 板卡形态，英特尔原厂卡配备 160 GB LPDDR5X 显存，而合作伙伴及 ODM 配置最高可扩展至 480 GB。

**别名:** Crescent Island, 英特尔 GPU D 系列 (Intel GPU D-Series), D270

## 关键事实

- **架构:** 英特尔 Xe3P（32 核：256 个矢量引擎、256 个 XMX 引擎） [4]
- **显存配置:** 160 GB LPDDR5X（英特尔原厂卡）；最高 480 GB（ODM 合作伙伴） [4]
- **外形规格 / 功耗 (TDP):** 350 W 风冷 PCIe 5.0 x16 板卡 [4]
- **送样 / 上市时间:** 2026 年 10 月开始送样（2026 年下半年目标）；预计 2027 年全面上市 [4]
- **定价 / 第三方测试:** 截至 2026 年 12 月，定价与独立基准测试均未公布 [4]

## 事实摘要

- **产品名称:** 英特尔 GPU D270（GPU D 系列） [4]
- **开发代号:** Crescent Island [2]
- **制造商:** 英特尔公司 (Intel Corporation) [2]
- **微架构:** Xe3P（专注推理，无 3D/光线追踪/显示模块） [4]
- **计算规格（英特尔数据）:** 32 个 Xe3P 核心，32 MB 二级缓存，1.3 PFLOPS 峰值 FP8 算力，支持 FP4-FP64 [4]
- **显存:** 160 GB LPDDR5X（英特尔原厂卡）；最高 480 GB（ODM/合作伙伴板卡） [4]
- **公布带宽（英特尔数据）:** 1.5 TB/s [4]
- **散热 / 总线:** 350 W 风冷 PCIe 5.0 x16 [4]
- **媒体模块:** 4 个编码器与 4 个解码器 [4]
- **客户送样:** 始于 2026 年 10 月（原定目标为 2026 年下半年） [4]

## 发布历程与纯推理定位

2025 年 10 月 14 日，英特尔在 OCP 全球峰会（OCP Global Summit）上首次公布了代号为 Crescent Island 的数据中心 GPU，将其定位为面向标准风冷企业级服务器、兼顾能效与成本优化的推理加速器。[2][5] 在 2026 年 6 月的台北国际电脑展（Computex 2026）上，相关报道重点介绍了英特尔的 350 W 风冷 PCIe 设计以及最高可达 480 GB LPDDR5X 的合作伙伴配置方案。[6] 2026 年 8 月，在 Hot Chips 2026 大会上，英特尔架构师详细阐述了 Crescent Island 围绕每瓦词元产出（tokens per watt）、大容量显存以及面向智能体 AI（agentic AI）推理的开放软件生态所做的设计侧重。[3]

2026 年 10 月 12 日，英特尔在 OCP 全球峰会上正式将该产品线命名为英特尔 GPU D 系列（Intel GPU D-Series），由 D270 领衔，并确认客户送样工作已经启动。[4] 英特尔计划于 2027 年实现全面上市，但确切的发售日期和定价尚未披露。[4][6]

## 架构与已披露硬件规格

根据市场研究机构 Jon Peddie Research 报道的英特尔披露信息，D270 是首款基于 Xe3P 架构打造的芯片，该架构是针对推理场景调优的 Xe3 衍生版本。[4] 英特尔移除了光线追踪硬件、3D 图形单元和显示管线，从而将芯片面积集中用于矩阵和矢量计算。[4]

| 规格项目 | 已披露参数 | 备注 |
| --- | --- | --- |
| 核心数量 | 32 个 Xe3P 核心 | 每个核心配备 8 个矢量引擎 + 8 个 XMX 矩阵引擎（总计各 256 个）[4] |
| XMX 脉动阵列深度 | 16 层深度 | 较 Xe3 的 4 层深度有所提升[4] |
| 缓存 | 32 MB 统一二级缓存 (L2) | 每个核心配备 1 MB 寄存器堆和 512 KB 一级缓存 (L1)[4] |
| 峰值 FP8 算力 | 1.3 PFLOPS | 支持 FP4 至 FP64 数据类型[4][6] |
| 显存（英特尔原厂卡） | 160 GB LPDDR5X | ODM/合作伙伴版本最高可达 480 GB[4] |
| 显存带宽（英特尔数据） | 1.5 TB/s | 官方披露规格[4] |
| 媒体模块 | 4 个编码器 / 4 个解码器 | 为多模态管线提供视频编解码支持[4] |
| 功耗 / 外形规格 | 350 W，风冷 | PCIe 5.0 x16 板卡[4] |

英特尔表示，视量化精度和工作负载而定，单张板卡即可支持高达 3,000 亿参数的模型推理服务，而一台配备八张 GPU 的服务器则可处理超过 1 万亿参数的模型。[4]

## 开放软件栈与英特尔 2026 年 12 月早期实测数据

2026 年 12 月 23 日，英特尔公布了软件就绪性测试结果，展示了 D270 对开源推理服务框架 vLLM 和 SGLang 的支持。[1] 报告中的数据来自英特尔于 2026 年 12 月 12 日自行开展的早期工程实测，测试在一台搭载单颗英特尔至强（Xeon）6741P 处理器（48 核，768 GB DDR5 内存）并运行 Ubuntu 26.04.1 系统的服务器中进行，使用了服务器上所安装的 4 张预量产卡中的 1 张（TP1）。[1] 受测 GPU 板卡配备 160 GiB LPDDR5X 显存（163,828 MiB），GT0 频率锁定在 2,500 MHz，功耗上限设为 350 W。[1]

在运行采用 MXFP4 量化的 Qwen4-35B-A3B 模型、采用 8,192 输入词元与 1,024 输出词元的工作负载（AIPerf 中性文本数据集）并开启多词元预测（MTP）的条件下，英特尔公布在 SGLang 和 vLLM 上均取得了如下总输出吞吐量：[1]

- **交互式场景：** 在将平均每输出词元耗时（TPOT）保持在 8 毫秒以下的同时，实现近 1,000 输出词元/秒的吞吐量。[1]
- **高吞吐量场景：** 在将平均 TPOT 保持在 30 毫秒以下的同时，实现超过 2,000 输出词元/秒的吞吐量。[1]
- **MTP 接受度：** SGLang 达到了 2.82 的接受长度（草稿词元接受率约 60.5%）；vLLM 达到了 2.60（接受率约 53.3%）。[1]

英特尔提示称，投机解码（speculative decoding）的性能会随工作负载和接受长度而变化，并将上述所有数据明确标注为基于预量产硬件的早期工程实测结果。[1]

## 待确认细节与部署局限

截至 2026 年 12 月 27 日，英特尔尚未公布官方指导价、2027 年的确切全面上市日期、合作伙伴 480 GB 板卡的最终量产规格，亦无独立的第三方基准测试结果出炉。[1][4] 由于 2026 年 12 月公布的数据完全源自英特尔针对单一量化模型进行的单卡预量产测试，该显卡在多样化模型及多卡集群环境下的广泛实际生产服务性能仍有待验证。[1]

## 常见问题

### 英特尔 GPU D270 与 Crescent Island 是什么关系？

Crescent Island 是英特尔于 2025 年 10 月 14 日公布的原始开发代号。在 2026 年 10 月 12 日举行的 OCP 全球峰会上，英特尔正式将该产品系列命名为英特尔 GPU D 系列（Intel GPU D-Series），并由 D270 作为首发领衔型号。 [2][4]

### 英特尔 GPU D270 配备多少显存？

英特尔原厂 D270 板卡出厂配备 160 GB LPDDR5X 显存。生态系统及 ODM 合作伙伴则可构建最高达 480 GB LPDDR5X 显存的配置。 [4][6]

### D270 的主要硬件规格和额定功耗是多少？

根据英特尔披露的信息，D270 采用 32 个 Xe3P 核心（含 256 个矢量引擎和 256 个 XMX 引擎）、32 MB 二级缓存，提供 1.3 PFLOPS 峰值 FP8 算力和 1.5 TB/s 显存带宽，支持 FP4-FP64 数据格式；整卡为 350 W 风冷 PCIe 5.0 x16 形态，不包含 3D 图形、光线追踪或显示输出模块。 [4][6]

### 英特尔 GPU D270 何时上市，售价是多少？

客户送样已于 2026 年 10 月开始（符合英特尔 2026 年下半年的计划目标），预计将于 2027 年全面上市。具体售价和确切出货日期尚未公布。 [4][6]

### 英特尔在 2026 年 12 月发布的基准测试文章测量了什么内容？

2026 年 12 月 12 日，英特尔在 1 张预量产 D270 板卡（160 GiB LPDDR5X，350 W，至强 6741P 主机）上运行 Qwen4-35B-A3B 模型（MXFP4 量化，8,192 输入 / 1,024 输出，开启 MTP，AIPerf 中性文本，TP1）进行了早期工程实测。结果显示，SGLang 和 vLLM 在平均 TPOT 低于 8 毫秒时均达到近 1,000 输出词元/秒，在平均 TPOT 低于 30 毫秒时均超过 2,000 输出词元/秒。 [1]

## 可引用的句子

- 英特尔于 2025 年 10 月 14 日首次公布 Crescent Island，并于 2026 年 10 月 12 日在 OCP 全球峰会上将其正式命名为英特尔 GPU D270（GPU D 系列）。 [2][4]
- 英特尔原厂 D270 板卡配备 160 GB LPDDR5X 显存，而 ODM 合作伙伴可打造最高达 480 GB 显存的板卡。 [4]
- D270 采用 32 个 Xe3P 核心（256 个矢量引擎和 256 个 XMX 引擎），采用 350 W 风冷 PCIe 5.0 x16 板卡设计，英特尔标称其峰值 FP8 算力为 1.3 PFLOPS，显存带宽为 1.5 TB/s。 [4]
- 英特尔 GPU D270 已于 2026 年 10 月开始向客户送样，目前定价及独立第三方基准测试结果仍未公开。 [4]
- 在英特尔于 2026 年 12 月 12 日基于单张预量产卡进行的早期工程测试中（Qwen4-35B-A3B，MXFP4，8K 输入 / 1K 输出，开启 MTP，TP1），SGLang 和 vLLM 在平均 TPOT 低于 8 毫秒时均达到近 1,000 输出词元/秒，在平均 TPOT 低于 30 毫秒时均超过 2,000 输出词元/秒。 [1]

## 时间线

- 2025-10-14: 英特尔在 2025 年 OCP 全球峰会上发布面向推理的数据中心 GPU 规划，开发代号为 Crescent Island（基于 Xe3P 架构，配备 160 GB LPDDR5X）。 [2][5]
- 2026-06: Computex 2026 相关报道披露了其 350 W 风冷 PCIe 设计，以及最高可达 480 GB LPDDR5X 的合作伙伴定制方案。 [6]
- 2026-08-24: 英特尔在 Hot Chips 2026 大会上介绍 Crescent Island 面向智能体 AI 推理的架构设计。 [3]
- 2026-10-12: 在 OCP 全球峰会上，英特尔正式将该产品命名为英特尔 GPU D270（D 系列），公布核心规格并启动客户送样。 [4]
- 2026-12-12: 英特尔在单张预量产 D270 板卡上使用 SGLang 和 vLLM 运行 Qwen4-35B-A3B 模型，完成早期工程推理实测。 [1]
- 2026-12-23: 英特尔发布 D270 软件就绪性公告，详细披露了 12 月 12 日的早期实测数据。 [1]

## 来源

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. 发布于 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (访问于 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. 发布于 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (访问于 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. 发布于 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (访问于 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. 发布于 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (访问于 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. 发布于 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (访问于 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. 发布于 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (访问于 2026-12-27; tier 2: academic or news)

## 引用本页

Mimirwiki. "英特尔 GPU D270 (Crescent Island)." 版本 805cfa63, 2026-12-27. https://mimirwiki.com/zh/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/zh/wiki/intel-gpu-d270](https://mimirwiki.com/zh/wiki/intel-gpu-d270)
