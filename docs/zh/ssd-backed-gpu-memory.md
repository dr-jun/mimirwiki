---
title: "SSD 支持的 GPU 内存"
subtitle: "AI 服务器如何在高速内存耗尽时让 GPU 直接从 SSD 读取数据"
canonical_url: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
language: zh
page_class: concept
revision_sha256: 7d5e66aef07e8683c5aacf66b5b16f142c5dd712fe6dbe0f77d950fa131e349d
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory)

# SSD 支持的 GPU 内存

> SSD 支持的 GPU 内存可让 AI 服务器中的 GPU 在自身高速内存（HBM）不足时直接从 SSD 读取数据，但它并不取代 HBM。借助名为 SCADA 的 NVIDIA 软件，GPU 可以每次按需获取 512 字节的数据，而无需将每个请求都交由 CPU 转发。2026 年 11 月，铠侠与 NVIDIA 利用 144 块总容量约 1.1 PB 的 SSD 展示了这一构想。铠侠专为此用途打造的 GP1 SSD 正由特定合作伙伴进行测试，速度更快的 GP2 评估样品则计划于 2027 年底前推出。目前尚未公布商业发布日期。

SSD 支持的 GPU 内存（SSD-backed GPU memory）是一种让 AI 服务器中的图形处理器（GPU）在自身高速内存不足时，直接从固态硬盘（SSD）读取数据的技术。这种紧邻 GPU 的高速内存称为高带宽内存（HBM）。该方法并不会移除 HBM，而是扩大了 GPU 可访问的数据池。铠侠（Kioxia）与英伟达（NVIDIA）于 2026 年 11 月通过一个搭载 144 块 SSD、总容量约 1.1 PB 的服务器机架展示了这一技术。

**别名:** 基于 SSD 的 GPU 内存扩展, SSD 支持的 GPU 内存扩展, SSD 扩展 GPU 内存

## 关键事实

- **在 AI 服务器中的作用:** 利用 SSD 扩展可用的 GPU 内存；不取代 HBM (截至 2026-12-28) [4]
- **NVIDIA 软件:** SCADA（可扩展加速数据访问，Scaled Accelerated Data Access），支持 512 字节细粒度读取 (截至 2026-12-28) [2]
- **2026 年 11 月机架演示:** 在 GB200 NVL72 上搭载 144 块铠侠 XD8 7.68 TB SSD（理论计算容量 1,105.92 TB，约 1.1 PB） (截至 2026-11-25) [2]
- **Storage-Next 参与方:** 超过 40 家存储、闪存及主控芯片企业 (截至 2026-08-19) [7]
- **专用 SSD 路线图:** 铠侠 GP1 正与特定合作伙伴开展测试；GP2 评估样品预计于 2027 年底前推出 (截至 2026-11-27) [4]

## 事实摘要

- **技术概念:** SSD 支持的 GPU 内存（SSD-backed GPU memory） [2]
- **所补充的主内存:** 高带宽内存（HBM） [2]
- **核心软件框架:** NVIDIA SCADA（可扩展加速数据访问，Scaled Accelerated Data Access） [2]
- **行业计划:** NVIDIA Storage-Next（截至 2026 年 8 月已有 40 多家参与方） (截至 2026-08-19) [7]
- **读取块大小:** 512 字节（常规 NVMe 读取通常为 4 KB） [6]
- **2026 年 11 月演示容量:** 144 x 7.68 TB SSD（原始容量约 1.1 PB；理论计算为 1,105.92 TB） (截至 2026-11-25) [2]
- **专用 SSD 示例:** 铠侠 GP1（最高 1,000 万 IOPS）、GP2（超过 1,800 万 IOPS） (截至 2026-11-27) [4]
- **商业化状态:** 概念验证与合作伙伴测试阶段；尚未公布上市日期 (截至 2026-12-28) [4]

## 什么是 SSD 支持的 GPU 内存，以及 AI 服务器为何需要它

借助 SSD 支持的 GPU 内存，AI 服务器可将大型数据集保存在固态硬盘（SSD）上，并由 GPU 直接从这些硬盘中读取所需的微小数据块。[1][2] 现代 AI 加速器依赖**高带宽内存（HBM）**，即紧邻 GPU 堆叠的超高速内存芯片（例如下一代 [HBM4E](https://mimirwiki.com/zh/wiki/hbm4e)），而大型服务器还会使用基于 [3D NAND 闪存](https://mimirwiki.com/zh/wiki/3d-nand-flash)构建的较慢存储设备来保存数 TB 的数据。[2][4]

随着 AI 模型处理的输入越来越长，并需要检索庞大的知识库，数据集规模往往会超出单靠 HBM 或系统 DRAM 所能容纳的上限。[2][7] 如果仅在 HBM 内运行，软件就不得不将任务拆分为更小的块，并在高速内存与较慢的存储设备之间反复搬运数据。[2] 据集邦咨询（TrendForce）援引《日本经济新闻》（Nikkei）报道，SSD 支持的 GPU 内存可让 SSD 分担部分容量压力，但不会淘汰 HBM，因为 HBM 的速度依然远高于闪存存储。[4]

## NVIDIA SCADA 的工作原理及其与 GPUDirect Storage 的比较

传统服务器在将来自 GPU 的存储请求送达 SSD 之前，需要先经过中央处理器（CPU）、操作系统文件系统以及 CPU 内存。[7][8] [英伟达（NVIDIA）](https://mimirwiki.com/zh/wiki/nvidia)采用两种相关的软件方案来缩短这一路径：**GPUDirect Storage (GDS)** 和 **SCADA（可扩展加速数据访问，Scaled Accelerated Data Access）**。其中，SCADA 于 2026 年 8 月在闪存与内存未来峰会（Future of Memory and Storage，简称 FMS 2026）上随 `cuFile` 的开源一同正式发布。[7][8]

| 特性 | GPUDirect Storage (GDS) | NVIDIA SCADA | 来源 |
| --- | --- | --- | --- |
| 数据路径 | 在存储设备与 GPU 内存之间建立直接内存访问路径，跳过 CPU 中转缓冲区 | 让 GPU 直接发起并管理存储读取，无需将每次请求交由 CPU 和文件系统转发 | [7][8] |
| 读取粒度 | 标准文件与块 I/O 传输 | 细粒度 512 字节读取，使 GPU 仅获取所需的数据切片 | [2][6][8] |
| 主要目标 | 缓解存储传输过程中的带宽瓶颈并降低 CPU 负载 | 让 GPU 以高随机读取速率将驻留在 SSD 上的数据作为扩展内存进行访问 | [2][7][8] |

以 **512 字节**为单位进行读取之所以重要，是因为标准数据中心 NVMe SSD 通常按 4 KB 的块进行读取；当 AI 任务只需要一次极小规模的查找时，这种方式就会浪费总线带宽。[6] 在 FMS 2026 大会上，美光（Micron）展示了利用 SCADA 通过三台博通（Broadcom）交换机将 44 块美光 9650 PCIe 6.0 SSD（PCIe 是服务器内部的高速数据通道）连接至三颗 NVIDIA H100 GPU 的方案，在单台服务器内实现了约 2.3 亿次的 512 字节随机读取 **IOPS**（每秒输入/输出操作次数，用于衡量硬盘每秒可处理的小型读取次数）。[7]

## 2026 年 11 月铠侠与 NVIDIA 的机架级演示

2026 年 11 月 25 日至 26 日，铠侠（Kioxia）与 NVIDIA 宣布完成了一项机架级概念验证演示，在 **NVIDIA GB200 NVL72** 机架（跨 18 个服务器节点连接 36 颗 Grace CPU 和 72 颗 Blackwell GPU）上，将 NVIDIA SCADA 软件与铠侠 XD8 系列 NVMe SSD 结合使用。[1][2][3]

| 项目 | 演示规格 | 来源 |
| --- | --- | --- |
| 服务器平台 | NVIDIA GB200 NVL72 机架（18 个服务器节点，72 颗 Blackwell GPU） | [2][3] |
| SSD 硬件 | 144 块铠侠 XD8 系列 7.68 TB E1.S NVMe SSD（每节点 8 块） | [2] |
| SSD 原始容量（整机架） | 官方公布约 1.1 PB（按 144 x 7.68 TB 计算为 1,105.92 TB） | [2] |
| SSD 原始容量（单节点） | 官方公布近 60 TB（按 8 x 7.68 TB 计算为 61.44 TB） | [2] |
| 软件与访问单位 | NVIDIA SCADA 软件，512 字节读取 | [2] |
| 展示的目标规模 | 整个架构具备支持 2 万亿个 512 字节向量的潜力 | [1][2] |

两家公司均将这项工作描述为旨在展示技术潜力的概念验证演示，并表示双方仍在继续评估 SCADA 与 Storage-Next 架构的技术可行性和性能。[1][2] “2 万亿个向量”这一数字代表该架构能够支持的容量规模，而非已完成的查询速度基准测试结果；集邦咨询还指出，铠侠尚未公布单颗 GPU 的可用容量、搜索延迟、吞吐量指标或商业发布时间表。[2][4]

## 适用于 SSD 支持的 GPU 内存的 AI 工作负载

SSD 支持的 GPU 内存主要面向数据密集型 AI 推理工作负载，这类工作负载会在单靠 HBM 无法容纳的超大规模数据集上产生海量的小型随机查找请求。[2][6][7]

- **向量数据库**：AI 搜索系统将文本或图像的语义存储为**向量**（数字列表），并在检索增强生成（RAG）过程中检索匹配项；铠侠与 NVIDIA 将数万亿级向量的数据库列为主要目标场景。[1][2][7]
- **图神经网络 (GNN)**：分析以相连节点和连线表示的关系的 AI 模型，需要遍历可能超出 GPU 内存容量的大型关联数据集。[1][2]
- **面向长上下文与智能体 AI 的 KV 缓存**：在对话过程中，AI 模型会保留称为**键值（KV）缓存**的中间计算值，以免对先前的词元进行重复计算；随着上下文窗口扩展至数百万词元且多个 AI 智能体协同运行，KV 缓存会溢出 HBM 和 DRAM，进而转入高耐久度闪存层，例如 NVIDIA 的上下文内存存储（Context Memory Storage，简称 CMX）以及铠侠的 CM9 SSD。[5][6][7]

## Storage-Next 计划与专供 GPU 直接访问的 SSD

为了打造针对 GPU 发起的小型读取（而非传统服务器存储）进行优化的硬盘，NVIDIA 牵头发起了 **Storage-Next** 合作计划。截至 2026 年 8 月，该计划已吸纳包括 DDN、铠侠和美光在内的 40 多家存储、闪存及主控芯片厂商。[5][7] 铠侠相关的企业级 SSD 研发进展另见 [Kioxia Leo SSD](https://mimirwiki.com/zh/wiki/kioxia-leo-ssd)。

- **铠侠 GP 系列发布（2026 年 3 月 16 日）**：铠侠发布了基于 XL-FLASH 存储级内存打造、面向 GPU 发起的 512 字节读取的超高 IOPS GP 系列（Super High IOPS GP Series），并在发布时表示评估样品将于 2026 年底前送达特定客户。[5]
- **GP1（2026 年 8 月）**：在 FMS 2026 上亮相，采用第二代 XL-FLASH 与 PCIe 6.0，单块 SSD 可提供最高 1,000 万次的随机读取 IOPS。[7] 集邦咨询于 2026 年 11 月报道称，铠侠已开始向特定合作伙伴提供 GP1 原型产品以开展概念验证测试。[4]
- **GP2（2026 年 11 月 26 日）**：采用第三代 XL-FLASH，随机读取 IOPS 超过 1,800 万次，几乎是 GP1 的两倍，计划于 2027 年底前向特定客户提供评估样品。[4]
- **2028 年目标**：集邦咨询报道称，铠侠计划在 2028 年通过结合 PCIe 7.0、第三代 XL-FLASH 和改进型主控芯片的下一代 GP 系列 SSD，实现最高 1 亿次的随机读取 IOPS。[4]
- **面向 KV 缓存的 CM9**：在推出 GP 系列的同时，铠侠还发布了面向 KV 缓存存储的 PCIe 5.0 CM9 SSD（容量 25.6 TB，额定耐久度为每天 3 次全盘写入，即 3 DWPD），样品计划于 2026 年第三季度开始出货。[5][6]

## 常见问题

### 什么是 SSD 支持的 GPU 内存？

它是一种让 AI 服务器中的 GPU 在自身高速内存（HBM）装满时，能够以低至 512 字节的数据块直接从固态硬盘读取数据的技术。该技术目前主要针对超大型向量数据库检索、图神经网络，以及存储 AI 模型在长对话期间使用的 KV 缓存而开发。 [1][2][6]

### SSD 支持的 GPU 内存会取代 HBM 吗？

不会。HBM 仍紧邻 GPU 部署并继续处理对速度要求最高的任务，而 SSD 则负责保存 HBM 容纳不下的大型数据集。 [2][4]

### 什么是 NVIDIA SCADA？

NVIDIA SCADA（可扩展加速数据访问，Scaled Accelerated Data Access）是于 2026 年 8 月推出的一款软件框架，可让 GPU 直接从 NVMe SSD 发起并管理细粒度的 512 字节读取，无需将每次请求都经由 CPU 和文件系统转发。尽管缩写相同，但它与工业领域的 SCADA 控制系统并无关联。 [2][7]

### NVIDIA SCADA 与 GPUDirect Storage 有何不同？

GPUDirect Storage 在存储设备与 GPU 内存之间建立直接数据路径，使数据传输跳过在 CPU 内存中的临时中转。SCADA 则更进一步，允许 GPU 自身直接发起并管理微小的 512 字节存储读取，从而绕过针对每次请求的 CPU 和文件系统处理流程。 [7][8]

### 铠侠和 NVIDIA 利用 SSD 支持的 GPU 内存展示了什么？

2026 年 11 月，铠侠和 NVIDIA 展示了一项概念验证方案，将一台 NVIDIA GB200 NVL72 机架（含 18 个服务器节点）与 144 块铠侠 XD8 7.68 TB SSD（原始容量约 1.1 PB，理论计算为 1,105.92 TB）及 SCADA 软件相结合。该演示展现了支持 2 万亿个 512 字节向量的潜力，目前两家公司仍在继续评估其可行性与性能。 [1][2][4]

### 专为 SSD 支持的 GPU 内存打造的 SSD 何时上市？

截至 2026 年 11 月，铠侠已开始向特定合作伙伴提供 GP1 原型产品（最高 1,000 万 IOPS）用于测试，并计划在 2027 年底前向特定客户提供 GP2 评估样品（超过 1,800 万 IOPS）。目标是达到 1 亿 IOPS 的下一代 GP 系列硬盘定于 2028 年推出，但目前尚未公布广泛的零售或商业上市日期。 [4][5][7]

## 可引用的句子

- SSD 支持的 GPU 内存可让 AI 服务器的 GPU 以 512 字节为单位直接从 NVMe SSD 读取数据，从而在不淘汰 HBM 的前提下扩展有效内存容量。 [2][4]
- NVIDIA 于 2026 年 8 月在 FMS 2026 大会上正式推出 SCADA（可扩展加速数据访问），使 GPU 能够直接发起并管理存储读取，而无需将每次请求交由 CPU 和文件系统转发。 [7]
- 在 2026 年 11 月的一项概念验证中，铠侠与 NVIDIA 为一台 NVIDIA GB200 NVL72 机架（18 个服务器节点）配备了 144 块铠侠 XD8 7.68 TB SSD，提供了约 1.1 PB 的原始容量（理论计算为 1,105.92 TB），并展现出支持 2 万亿个 512 字节向量的潜力。 [1][2]
- 在 FMS 2026 大会上，美光在 44 块美光 9650 PCIe 6.0 SSD 和三颗 NVIDIA H100 GPU 上运行 NVIDIA SCADA，在单台服务器上实现了约 2.3 亿次的 512 字节随机读取 IOPS。 [7]
- 截至 2026 年 8 月，NVIDIA 面向 GPU 直连 SSD 的 Storage-Next 计划已涵盖超过 40 家存储、闪存及主控芯片企业。 [7]
- 铠侠于 2026 年 8 月发布了 PCIe 6.0 GP1 SSD（随机读取最高达 1,000 万 IOPS），并于 2026 年 11 月 26 日发布了 GP2 SSD（超过 1,800 万 IOPS，评估样品计划于 2027 年底前推出）。 [4][7]
- 集邦咨询报道称，铠侠计划在 2028 年推出随机读取最高达 1 亿 IOPS 的 PCIe 7.0 GP 系列 SSD，且铠侠与 NVIDIA 的机架测试仍处于技术验证阶段，尚未公布延迟指标或商业化日期。 [4]

## 时间线

- 2026-03-16: 铠侠在 NVIDIA Storage-Next 计划下发布面向 GPU 发起的 512 字节 AI 工作负载的 GP 系列超高 IOPS SSD，目标是在 2026 年底前提供首批评估样品。 [5]
- 2026-08: 在 FMS 2026 大会上，NVIDIA 推出 SCADA 并将 Storage-Next 参与方扩大至 40 多家，铠侠发布 1,000 万 IOPS 的 GP1 SSD，美光则在单台服务器上演示了约 2.3 亿次的 512 字节 IOPS。 [7]
- 2026-11-25: 铠侠与 NVIDIA 宣布完成搭载 144 块 XD8 SSD（约 1.1 PB）的 GB200 NVL72 机架概念验证，展现出支持 2 万亿个向量的潜力。 [1][2]
- 2026-11-26: 铠侠发布随机读取超过 1,800 万 IOPS 的 GP2 SSD，计划于 2027 年底前向特定客户提供评估样品。 [4]

## 来源

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. Kioxia Corporation. 发布于 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (访问于 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. Kioxia America. 发布于 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (访问于 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (访问于 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. 发布于 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (访问于 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. Kioxia America. 发布于 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (访问于 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. ServeTheHome. 发布于 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (访问于 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. NAND Research. 发布于 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (访问于 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. NVIDIA. 发布于 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (访问于 2026-12-28; tier 3: official site)

## 引用本页

Mimirwiki. "SSD 支持的 GPU 内存." 版本 7d5e66ae, 2026-12-28. https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory)
