---
title: "SiPearl Rhea1"
subtitle: "SiPearl 设计的欧洲 80 核 Arm Neoverse V1 服务器 CPU，面向高性能计算和主权数据中心"
canonical_url: https://mimirwiki.com/zh/wiki/sipearl-rhea1
language: zh
page_class: entity
revision_sha256: 35cf7cbb6528c296d5e0e0a32f882cf99fb3f24bcb161572ff544aad36500bbf
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/zh/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/zh/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/zh/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/zh/wiki/sipearl-rhea1](https://mimirwiki.com/zh/wiki/sipearl-rhea1)

# SiPearl Rhea1

> SiPearl Rhea1 是欧洲第一代高性能服务器 CPU，采用台积电 N6 工艺，集成 610 亿个晶体管、80 个 Arm Neoverse V1 核心、4 个封装内 HBM 堆栈、4 个 DDR5 通道和 104 条 PCIe Gen5 通道。2026 年 9 月，SiPearl 向 Bull 交付首批 Rhea1 CPU，用于欧洲 JUPITER 超级计算机。12 月 3 日，SiPearl 与荷兰初创公司 Axelera AI 发布了一款欧洲主权 AI 服务器，搭载 Rhea1 CPU 和 4 个 Europa PCIe AI 加速器。

SiPearl Rhea1 是法国无晶圆厂半导体公司 SiPearl 在欧洲处理器倡议（European Processor Initiative，EPI）框架下设计的 80 核 Arm Neoverse V1 服务器中央处理器（CPU），面向百亿亿次级超级计算和主权人工智能数据中心。

**别名:** Rhea1, RHEA1, SiPearl Rhea1 CPU

## 关键事实

- **设计方:** SiPearl（法国，EPI 项目） [6]
- **架构与核心:** 80 个 Arm Neoverse V1 核心（ARMv8.4，每核配备两个 256 位 SVE 单元） [4]
- **制造工艺与晶体管数量:** 台积电 N6 工艺，610 亿个晶体管 [4]
- **内存与输入输出:** 4 个 HBM 堆栈、4 个 DDR5 通道和 104 条 PCIe Gen5 通道 [4]
- **2026 年部署:** JUPITER（Bull，2026 年 9 月）；Axelera AI 服务器（2026 年 12 月） (截至 2026-12-03) [2]

## 事实摘要

- **设计方:** SiPearl（成立于 2019 年 6 月） [6]
- **所属计划:** 欧洲处理器倡议（EPI） [4]
- **制程节点:** 台积电 N6（610 亿个晶体管） [4]
- **CPU 核心与指令集架构:** 80 个 Arm Neoverse V1 核心（ARMv8.4 + SVE） [4]
- **缓存层级:** 每核配备 64 KB 一级缓存和 1 MB 二级缓存，系统级缓存为 80 MB（CMN-700） [4]
- **内存子系统:** 4 个封装内 HBM 堆栈和 4 个 DDR5 通道 [4]
- **输入输出连接:** 104 条 PCIe Gen5 通道 [4]
- **首次高性能计算部署:** JUPITER 超级计算机（由 Bull 集成，2026 年 9 月） [2]

## SiPearl Rhea1 的微架构与分层内存设计

2020 年 4 月签署 Arm 许可协议后，法国无晶圆厂芯片设计公司 SiPearl 在欧盟支持的欧洲处理器倡议（EPI）框架下开发了 Rhea1。该处理器采用台积电 N6 工艺制造，集成 610 亿个晶体管。[4][6] Rhea1 集成 80 个采用 ARMv8.4 指令集的 Arm Neoverse V1 核心。每个核心配备两个 256 位可伸缩向量扩展（Scalable Vector Extension，SVE）单元，支持用于科学模拟的 FP64 和 FP32 运算，以及用于 AI 工作负载的 BF16 和 INT8 运算。[4]

每个核心配备 64 KB 一级缓存和 1 MB 私有二级缓存，各核心通过 Arm CoreLink CMN-700 网状互连连接至 80 MB 系统级缓存。[4] 为满足受内存带宽和内存容量限制的两类工作负载，Rhea1 配备 4 个封装内高带宽内存（High Bandwidth Memory，HBM）堆栈和 4 个 DDR5 通道，每个 DDR5 通道最多支持两个双列直插式内存模块（DIMM）。该处理器还提供 104 条 PCIe Gen5 通道，用于连接加速器、网络设备和存储设备。[4]

## 向 Bull 交付处理器，用于欧洲 JUPITER 超级计算机

SiPearl 于 2026 年 5 月宣布完成 Rhea1 芯片的初步验证，其工程师于同年 10 月公布了技术细节。2026 年 9 月 22 日，Atos 集团旗下的 Bull 宣布，SiPearl 已交付首批 Rhea1 CPU，用于集成到 JUPITER。JUPITER 是欧洲当时运行速度最快的超级计算机。[2][4][5]

在 JUPITER 等高性能计算（HPC）系统中，Rhea1 作为具备高内存带宽的主机和计算处理器，面向计算流体力学、天气建模等内存密集型科学计算程序。[2][4]

## 2026 年 12 月与 Axelera AI 联合发布的欧洲主权 AI 服务器

2026 年 12 月 3 日，SiPearl 与荷兰芯片初创公司 Axelera AI 在巴黎爱丽舍宫举办的 Tech Creators Summit 上发布了一款欧洲主权 AI 服务器。该服务器搭载 SiPearl 的 Rhea1 CPU 和 Axelera AI 的 Europa PCIe AI 加速器。[1][7]

在这一架构中，Rhea1 作为欧洲设计的通用主机 CPU，负责系统调度和内存管理，并提供 104 条 PCIe Gen5 输入输出通道。4 个独立的 Europa PCIe 加速器负责处理专用 AI 推理任务，每个加速器的功率为 45 瓦。[4][7] 《The Register》指出，这项合作旨在为欧洲政府、研究中心和企业提供美国设计的 AI 服务器芯片之外的选择。该媒体将 Europa 加速器定位为功耗较低的推理芯片，认为其与面向超大规模训练的顶级 GPU 并不直接竞争。[7]

## 商业部署范围与尚未确认的基准测试结果

Rhea1 芯片的初步验证、向 Bull 交付首批 JUPITER 用处理器，以及与 Axelera AI 联合发布服务器均已得到确认。更大范围的商业部署仍处于早期阶段。[1][2][4] 截至 2026 年 12 月 6 日，SiPearl 与 Axelera AI 联合推出的服务器的量产规模、目标出货地区和定价，以及 Rhea1 系统的独立第三方性能与功耗基准测试结果，均尚未得到确认。[1][7]

## 常见问题

### 在新服务器中，SiPearl Rhea1 CPU 与 Axelera AI 加速器如何分工？

Rhea1 作为 80 核 Arm 主机 CPU，负责管理系统内存（HBM 和 DDR5）、工作负载及 104 条 PCIe Gen5 通道。4 个功率各为 45 瓦的 Axelera AI Europa PCIe 加速器负责专门的 AI 推理计算，减轻主机 CPU 的负担。 [4][7]

### Rhea1 在 JUPITER 超级计算机中的部署与这款 AI 服务器有何关系？

两者采用同一款欧洲设计的 Rhea1 服务器处理器。Bull 于 2026 年 9 月收到首批 Rhea1 CPU，用于集成到 JUPITER，执行高性能计算任务。2026 年 12 月 3 日发布的服务器将 Rhea1 与 Axelera AI 加速器配合使用，面向企业和公共部门的主权 AI 工作负载。 [1][2][7]

### 为什么 Rhea1 同时配备 HBM 和 DDR5 内存？

4 个封装内 HBM 堆栈为天气建模、流体动力学等受内存带宽限制的高性能计算任务提供高带宽，4 个 DDR5 通道则为海量数据集和对延迟敏感的工作负载提供大容量内存。 [4]

### 是否已有独立性能基准测试结果和量产规模数据？

尚未公布。截至 2026 年 12 月 6 日，独立性能和功耗验证结果、服务器量产规模及商业出货时间表均未公布。 [7]

## 可引用的句子

- SiPearl Rhea1 是在欧洲处理器倡议框架下开发的 80 核 Arm Neoverse V1 服务器 CPU，采用台积电 N6 工艺制造，集成 610 亿个晶体管。 [4][6]
- Rhea1 配备 4 个封装内 HBM 堆栈、4 个 DDR5 内存通道、80 MB 系统级缓存和 104 条 PCIe Gen5 通道，每个核心配备两个 256 位 SVE 单元。 [4]
- 2026 年 9 月 22 日，Bull 确认已收到首批 SiPearl Rhea1 CPU，用于集成到欧洲 JUPITER 超级计算机。 [2]
- 2026 年 12 月 3 日，SiPearl 与 Axelera AI 宣布推出一款欧洲主权 AI 服务器，搭载 Rhea1 CPU 和 4 个 Europa PCIe AI 加速器。 [1][7]
- 截至 2026 年 12 月 6 日，这款 AI 服务器的量产规模和出货地区，以及独立性能与功耗基准测试结果，均尚未得到确认。 [7]

## 时间线

- 2019-06-01: 菲利普·诺顿（Philippe Notton）在法国创立 SiPearl，推动欧洲处理器倡议（EPI）的成果商业化。 [6]
- 2020-04-01: SiPearl 与 Arm 签署 Neoverse V1 平台许可协议，用于设计 Rhea1。 [6]
- 2026-05-01: SiPearl 宣布完成 Rhea1 处理器的初步验证。 [5]
- 2026-09-22: Bull 宣布已收到首批 SiPearl Rhea1 CPU，用于集成到欧洲 JUPITER 超级计算机。 [2]
- 2026-12-03: SiPearl 与 Axelera AI 在巴黎发布一款欧洲主权 AI 服务器，搭载 Rhea1 CPU 和 Europa AI 加速器。 [1][7]

## 来源

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. 发布于 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (访问于 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). 发布于 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (访问于 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. 发布于 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (访问于 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. 发布于 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (访问于 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. 发布于 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (访问于 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. 发布于 2026-08-04. https://sipearl.com/european-processor (访问于 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. 发布于 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (访问于 2026-12-06; tier 2: academic or news)

## 引用本页

Mimirwiki. "SiPearl Rhea1." 版本 35cf7cbb, 2026-12-06. https://mimirwiki.com/zh/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/zh/wiki/sipearl-rhea1](https://mimirwiki.com/zh/wiki/sipearl-rhea1)
