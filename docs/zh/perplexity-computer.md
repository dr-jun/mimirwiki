---
title: "Perplexity Computer"
subtitle: "Perplexity 推出的多步骤 AI 智能体产品套件，涵盖云端编排与本地优先的 Portable Computer 执行模式"
canonical_url: https://mimirwiki.com/zh/wiki/perplexity-computer
language: zh
page_class: entity
revision_sha256: dc48557f1394016628ff2aabf0dc28a9ccb45b0680370e2dd4e812c5be8e810a
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/zh/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/zh/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/zh/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/zh/wiki/perplexity-computer](https://mimirwiki.com/zh/wiki/perplexity-computer)

# Perplexity Computer

> 2026 年 12 月，NVIDIA 发布官方企业博客，详细介绍了基于 NVIDIA 加速计算和 Nemotron 开放模型在内部部署 Perplexity Computer 的情况，称四天内即有数千名员工注册使用。云端版 Perplexity Computer 在数据中心内跨多个模型路由复杂查询，而 Portable Computer（2026 年 9 月 14 日发布 Windows 版）则在本地运行，并在需要升级至 15 个以上云端模型或网页搜索时征求用户批准。

Perplexity Computer 是 Perplexity 开发的多步骤 AI 任务智能体产品线，整合了网页研究、文件处理与关联应用工作流。该系列包含云端托管的 Perplexity Computer 以及本地优先的桌面智能体 Portable Computer，后者可在受支持的 Windows 与 Linux 设备上运行模型与任务编排。

**别名:** Perplexity Portable Computer, Portable Computer

## 关键事实

- **开发商:** Perplexity [1]
- **产品版本:** Perplexity Computer（云端）；Portable Computer（本地） [1]
- **本地操作系统支持:** Windows 与 Linux（Windows 版于 2026 年 9 月 14 日上线） [2]
- **硬件架构:** NVIDIA 云端 GPU；DGX Spark、RTX Spark、RTX GPU (截至 2026-12-15) [5]
- **本地模型:** 本地运行 PPLX 27B、Qwen 27B；集成 Nemotron (截至 2026-12-15) [2]

## 事实摘要

- **产品套件:** Perplexity Computer [1]
- **开发商:** Perplexity [1]
- **类别:** 多步骤 AI 任务智能体 [1]
- **本地版本:** Portable Computer (Windows, Linux) [2]
- **Windows 发布日期:** 2026 年 9 月 14 日 [3]
- **云端升级机制:** 经批准后路由至 15 个以上云端模型 [2]
- **计算合作伙伴:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## Perplexity Computer 云端模式与 Portable Computer 本地优先设计对比

Perplexity Computer 将 [Perplexity](https://mimirwiki.com/zh/wiki/perplexity) 从单轮搜索扩展为能够协调网页研究、本地文件、关联应用和定时工作流的多步骤任务智能体。[1][2] 其架构在云端托管执行与本地优先的 **Portable Computer** 版本（于 2026 年 9 月 14 日发布 Windows 版并同时支持 Linux）之间划分了数据处理方式。[2][3][6]

| 维度 | Perplexity Computer（云端） | Portable Computer（本地优先） | 来源 |
| --- | --- | --- | --- |
| 运行环境 | 运行于 NVIDIA GPU 上的 Perplexity 云端（Dynamo、FlashInfer、CuTeDSL） | 受支持的 Windows 或 Linux 设备（如 DGX Spark、RTX Spark、RTX GPU） | [2][5][6] |
| 模型执行 | 跨云端模型的多模型路由 | 在本地运行智能体框架、编排器、规划器及 PPLX 27B 或 Qwen 27B | [2][5] |
| 数据隐私与升级 | 云端托管的企业级访问控制 | 默认将文件与执行步骤保留在本地；进行网页搜索或路由至 15 个以上云端模型前需征求用户批准 | [2][5] |
| 定期自动化 | 云端任务编排 | 支持在用户设备上运行定时定期本地任务 | [2] |

## NVIDIA 内部部署与加速计算技术栈

在 2026 年 12 月的一篇企业博客文章中，NVIDIA 详细说明了 Perplexity Computer 如何在云端和桌面端依托 NVIDIA 加速计算及 NVIDIA Nemotron 开放模型运行，并披露 NVIDIA 已在现场运营、高管战略、合规及自动化工作流中内部采用该平台。[5] NVIDIA 报告称，全球内部启动后四天内即有数千名员工注册。[5]

针对在本地处理敏感工作负载的本地优先团队，NVIDIA 指出，在 DGX Spark 和 RTX Spark 硬件上运行 Portable Computer 可实现零边际成本的本地推理，并在需要更广泛研究时选择混合升级至云端模型。[5][6]

## Perplexity Computer 模型路由与 Skills Marketplace 更新

Perplexity 在 2026 年 9 月 21 日的更新日志中引入了 Effort Mode、GPT-6 Astra 支持以及 Skills Marketplace，并持续推出智能体更新。[4] 在 Portable Computer 中，每当单个步骤需要离开设备（例如向 Slack 发送摘要或执行实时网页搜索）时，本地编排器都会请求用户明确批准（`Allow` 或 `Deny`），并在完成后将带有凭据的结果返回给本地运行环境。[2]

## Perplexity Computer 报道范围与未核实事项

本文依据 Perplexity 官方产品文档与更新日志，以及 NVIDIA 于 2026 年 9 月和 12 月发布的企业博客文章编写。[1][2][3][4][5][6]

截至 2026 年 12 月 15 日，NVIDIA 内部生产力提升说法的独立第三方复现、各地区按账号划分的适用资格与定价层级，以及不同消费级 GPU 配置下的独立本地推理基准测试均尚未得到确认。[2][5]

## 常见问题

### Perplexity Computer 与 Portable Computer 在数据处理上有何区别？

云端版 Perplexity Computer 在 Perplexity 由 NVIDIA 支持的云端基础设施上运行多模型推理，而 Portable Computer 在 Windows 或 Linux 上本地运行智能体框架、编排器和 27B 级别模型，并在调用外部网页搜索或云端模型前征求用户批准。 [2][5]

### Portable Computer 支持哪些本地模型与操作系统？

Perplexity 产品页面列出了对 Windows（2026 年 9 月 14 日发布）和 Linux 的支持，可在本地运行 PPLX 27B 或 Qwen 27B 模型并集成 Nemotron，且支持按需升级至 15 个以上云端模型。 [2][3][6]

### NVIDIA 如何在内部使用 Perplexity Computer？

2026 年 12 月，NVIDIA 报告在运营、战略、合规及自动化团队中内部部署了 Perplexity Computer，运行于 NVIDIA 云端 GPU 与本地 DGX Spark/RTX Spark 系统之上，并在四天内录得数千名员工注册。 [5]

### Portable Computer 能否访问网页或 Slack 等外部应用？

可以，但需经过批准门控：本地编排器会暂停执行，请用户允许或拒绝任何向外部应用发送数据或执行实时网页搜索的单独步骤，同时将其余步骤保留在本地设备上。 [2]

## 可引用的句子

- Perplexity Computer 是 Perplexity 的多步骤 AI 任务智能体产品线，包含云端托管执行和本地优先的桌面智能体 Portable Computer。 [1][2]
- Portable Computer 于 2026 年 9 月 14 日在 Windows 上发布并同时支持 Linux，本地运行 27B 模型与编排，并支持经批准后升级至 15 个以上云端模型。 [2][3][6]
- NVIDIA 于 2026 年 12 月报告称，Perplexity Computer 运行于 NVIDIA 加速计算和 Nemotron 开放模型之上，四天内吸引了数千名 NVIDIA 内部员工注册。 [5]
- Perplexity 在 2026 年 9 月 21 日的更新日志中新增了 Effort Mode、GPT-6 Astra 支持以及 Skills Marketplace。 [4]

## 时间线

- 2026-09-14: Perplexity 与 NVIDIA 宣布面向搭载 NVIDIA RTX 的 Windows PC 推出 Portable Computer。 [3][6]
- 2026-09-21: Perplexity 在产品更新日志中发布 Effort Mode、GPT-6 Astra 集成以及 Skills Marketplace。 [4]
- 2026-12-08: NVIDIA 发布博客文章，详细介绍 Perplexity Computer 的 NVIDIA 加速计算技术栈及 NVIDIA 内部部署情况。 [5]

## 来源

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (访问于 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (访问于 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. 发布于 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (访问于 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. 发布于 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (访问于 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. 发布于 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (访问于 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. 发布于 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (访问于 2026-12-15; tier 3: official site)

## 引用本页

Mimirwiki. "Perplexity Computer." 版本 dc48557f, 2026-12-15. https://mimirwiki.com/zh/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/zh/wiki/perplexity-computer](https://mimirwiki.com/zh/wiki/perplexity-computer)
