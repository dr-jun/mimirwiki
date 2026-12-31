---
title: "ESPA（端侧 AI 助手）"
subtitle: "在笔记本电脑上运行 1.6 万亿参数模型"
canonical_url: https://mimirwiki.com/zh/wiki/espa-inference
language: zh
page_class: entity
revision_sha256: 1aa4a06875b9efad7dedb66c7e6f38c7788b93bece0f62a360cf610e010b121e
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/espa-inference.md
  txt: https://mimirwiki.com/zh/wiki/espa-inference.txt
  json: https://mimirwiki.com/zh/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/zh/wiki/espa-inference.jsonld
translations:
  en: https://mimirwiki.com/wiki/espa-inference
  ko: https://mimirwiki.com/ko/wiki/espa-inference
  ja: https://mimirwiki.com/ja/wiki/espa-inference
  es: https://mimirwiki.com/es/wiki/espa-inference
  de: https://mimirwiki.com/de/wiki/espa-inference
  fr: https://mimirwiki.com/fr/wiki/espa-inference
  pt: https://mimirwiki.com/pt/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  it: https://mimirwiki.com/it/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/zh/wiki/espa-inference](https://mimirwiki.com/zh/wiki/espa-inference)

# ESPA（端侧 AI 助手）

> ESPA 是由北京大学 DAGroup 开发的免费端侧 AI 助手，通过从 SSD 流式读取模型文件，可在配备 24 GB 显存的笔记本电脑上以约每秒 2.1 个词元（token）的速度运行 1.6 万亿参数的 DeepSeek V4 Pro 模型。在同一台笔记本电脑上，DeepSeek V4.1 Flash 的运行速度约为每秒 9 至 21 个词元。ESPA 自身的源代码采用 MIT 许可证，并提供适用于 Mac、Windows 和 Linux 的安装程序。该项测试还使用了 160 GiB 的系统内存，且运行 1.6 万亿参数模型需要 1.7 TiB 的可用磁盘空间。

ESPA（Edge-Safe Personal Assistant，边缘安全个人助手）是一款免费的 AI 助手程序，能够直接在用户自己的计算机上运行大型 AI 模型，而无需将请求发送至云服务器。北京大学 DAGroup 研究团队基于名为 LUMI 的推理引擎构建了 ESPA。ESPA 可协助用户起草电子邮件、安排会议及发送微信消息，同时将个人数据保留在本地设备上。

**别名:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## 关键事实

- **开发者:** 北京大学 DAGroup（ESPA 应用及 LUMI 引擎） [1]
- **1.6T 模型笔记本运行速度:** RTX 5090 笔记本电脑上为 2.07 tok/s（完整模式）/ 2.406 tok/s（性能模式） (截至 2026-12-31) [1]
- **748B 模型笔记本运行速度:** 完整模式下为 9.871 tok/s（官方 FP8）至 20.516 tok/s（2-bit） (截至 2026-12-31) [1]
- **所需磁盘空间:** DeepSeek V4 Pro 需 1.7 TiB；DeepSeek V4.1 Flash 需 550 GiB 至 1.1 TiB (截至 2026-12-31) [1]
- **最新 Mac 版本:** ESPA for Mac 2.3.1 (Build 35)，支持 Apple 芯片，需 macOS 26.2+ (截至 2026-12-31) [5]
- **许可证:** ESPA 自身代码与文档采用 MIT 许可证 [1]

## 事实摘要

- **全称:** Edge-Safe Personal Assistant (ESPA) [1]
- **推理引擎:** LUMI（本地超大规模模型推理引擎，Local Ultra-Large Model Inference） [1]
- **开发者:** 北京大学 DAGroup [1]
- **预印本日期:** 2026年12月17日（arXiv:2612.29160，未经同行评审） [2]
- **最新 Mac 版本:** 2.3.1（Build 35，2026年12月25日发布） [5]
- **Windows 与 Linux 版本:** 0.4.10-r2（x64 Windows、x86-64 Linux、RTX Spark ARM64） (截至 2026-12-31) [1]
- **许可证:** MIT（仅限 ESPA 代码与文档；第三方组件保留各自许可证） [1]
- **Mac 系统要求:** Apple 芯片，macOS 26.2 或更高版本（未经 Apple 公证） [5]
- **Windows 与 Linux GPU 要求:** 配备 CUDA 13 驱动的 GeForce RTX 30、40 或 50 系列显卡 (截至 2026-12-31) [1]
- **磁盘空间（DeepSeek V4 Pro）:** 1.7 TiB 可用磁盘空间 (截至 2026-12-31) [1]
- **磁盘空间（V4.1 Flash）:** 550 GiB 至 1.1 TiB 可用磁盘空间 (截至 2026-12-31) [1]
- **iPhone 支持状态:** 论文测试了 12 GB 内存手机；仅凭 GitHub 源码无法独立构建 iOS 应用 (截至 2026-12-31) [1]

## ESPA 简介

ESPA（Edge-Safe Personal Assistant，边缘安全个人助手）是一款免费的 AI 助手程序，它直接在个人计算机上运行大型 AI 模型，从而避免私人数据上传至外部服务器。[1][2] 北京大学 DAGroup 研究团队将 ESPA 与专为本地运行超大型 AI 模型而设计的引擎 LUMI 一同开发。[1]

AI 模型将学习到的知识存储在参数中，参数即训练期间调优的内部数值。[2] 参数量超过一万亿的模型通常需要大型数据中心服务器才能运行。[2] 相比之下，ESPA 将模型文件保存在高速固态硬盘（SSD）上，并仅将所需部分加载到内存中。[1][2]

ESPA 可充当个人助手，协助起草电子邮件、安排会议和发送微信消息。[1] 在访问敏感个人信息或发送网络请求之前，ESPA 会征求用户许可。[2][3] ESPA 自身的源代码和文档采用 MIT 许可证，而捆绑的第三方组件则保留各自的许可证。[1]

## ESPA 在笔记本电脑与 Mac 上的运行速度

截至2026年12月31日，ESPA 的所有速度数据和模型对比均为开发团队报告的实测结果。[1][2][6] 速度以每秒输出的词元（token）数量衡量，词元是 AI 在生成回答时产出的简短文本片段。[1] 量化（quantization）是指将模型数值压缩至更少的位数（例如 2-bit 格式），从而减小文件体积并加快读取速度。[1]

第一个表格列出了在配备 24 GB 显存并预留 160 GiB 系统内存作为缓存的 RTX 5090 笔记本电脑上测得的解码速度。[1][6]

| 模型 | 参数量 | 完整模式 (tok/s) | 性能模式 (tok/s) |
| --- | --- | --- | --- |
| DeepSeek V4 Pro | 1.6 万亿 | 2.07 | 2.406 |
| Muse Spark Open | 8160 亿 | 2.599 | 2.593 |
| DeepSeek V4.1 Flash（官方 FP8） | 7480 亿 | 9.871 | 11.162 |
| DeepSeek V4.1 Flash（2-bit 量化） | 7480 亿 | 20.516 | 22.591 |

开发者指出，与完整模式（Full mode）相比，性能模式（Performance mode）采用了近似计算捷径，可能会改变模型的输出结果。[1] 2026年11月7日的 DeepSeek V4 Pro 基准测试记录了这套基于 Linux 系统、NVMe SSD 及部分稠密量化的 24 GB 显存笔记本电脑配置。[6]

第二个表格列出了截至2026年12月31日，开发者在配备 128 GiB 统一内存的 Apple M5 Max Mac 上报告的解码速度。[1]

| 模型 | Apple M5 Max 解码速度 (tok/s) |
| --- | --- |
| DeepSeek V4 Pro | 1.52 |
| DeepSeek V4.1 Flash（官方 FP8） | 8.92 |
| DeepSeek V4.1 Flash (2-bit) | 18.31 |

在 ESPA 项目主页上，开发者说明录制的演示视频经过了加速处理，其中本地生成片段采用了 2 倍至 4 倍速播放。[4]

## ESPA 的软硬件要求

ESPA 提供适用于 Mac、Windows、Linux 和 RTX Spark 系统的桌面安装程序，而大型 AI 模型文件则需由用户另行下载。[1][5] 截至2026年12月31日，具体系统要求因操作系统而异。[1]

- **Mac：** 需要搭载 Apple 芯片并运行 macOS 26.2 或更高版本的 Mac。[1][5] 最新版本为2026年12月25日发布的 ESPA for Mac 2.3.1 (Build 35)。[5]
- **Windows x64 与 Linux x86-64：** 安装程序（版本 0.4.10-r2）面向 NVIDIA SM120 架构 GPU，支持配备 CUDA 13 驱动程序的 GeForce RTX 30、40 和 50 系列显卡。[1]
- **RTX Spark：** 独立的 0.4.10-r2 压缩包支持配备 32 GiB 统一内存的 Windows 11 ARM64 系统。[1]
- **可用磁盘空间：** 运行 DeepSeek V4.1 Flash 需要 550 GiB 至 1.1 TiB 的可用存储空间，而运行 DeepSeek V4 Pro 则需要 1.7 TiB。[1]

开发者表示，ESPA for Mac 2.3.1 未通过 Apple 公证（Apple notarization，即 Apple 官方安全检查）。[1][5] 由于该应用采用临时签名（ad hoc signing），macOS 在首次启动时可能会拦截 ESPA。[1][5]

## ESPA 与 LUMI 在本地运行超大型模型的原理

现代超大规模开源模型将其参数划分为许多称为“专家”（experts）的专用子网络，并在处理每个词元时仅激活其中一小部分。[1][3] 例如，DeepSeek V4 Pro 总共拥有 1.6 万亿个参数，每个词元仅激活其中 490 亿个参数，同时有 765.6 GiB 的路由专家数据存储在 SSD 上。[1][3]

LUMI 引擎将显存、系统 RAM 和 SSD 存储视为一个分层缓存体系。[2][3] LUMI 将常用的专家模块保留在高速内存中，并在图形芯片计算当前步骤的同时从 SSD 预取即将用到的模块，从而使磁盘读取与数学计算并行重叠。[1][2][3] 在完整模式下，LUMI 生成的输出结果与基准模型逐位完全一致（bit-exact）。[2][3]

围绕 LUMI 引擎，ESPA 加入了2026年12月17日论文中所描述的两项助手级优化。[2][3] 日志结构上下文（Log-Structured Context）使对话历史记录保持只追加（append-only）状态，以便后续轮次的对话直接复用先前的内存状态，而无需重新处理早前的文本。[2][3] 融合搜索（FusedSearch）将多步网页搜索和页面读取合并为一次有界工具调用，同时出站守卫（outbound guard）会挂起网络操作，直至获得用户批准。[2][3]

## ESPA 的 iPhone 支持情况与当前局限

在2026年12月17日发布的 arXiv 论文中，作者报告了在配备 12 GB 内存的智能手机上本地运行一个 7480 亿参数模型的结果。[2] 该论文目前为尚未经过同行评审的 arXiv 预印本。[2]

与此同时，截至2026年12月31日，开发者在 GitHub 上说明，公开的 iPhone 源代码无法独立构建出 iPhone 应用程序。[1] 该 iOS 项目配置引用了四个缺失的本地软件包（`LLMCore`、`LLMEngineMLX`、`LLMEngineLlama` 和 `LLMEngineApple`）以及一个缺失的构建脚本（`embed-qwen36-ftw.sh`）。[1]

截至2026年12月31日，桌面端的使用同样存在若干实际限制。[1][5] 用户必须另行下载庞大的模型检查点文件，并为最大的模型预留高达 1.7 TiB 的可用 SSD 空间。[1] 所有已公布的速度数据均来自开发团队自身的测试，且 Mac 版本尚未通过 Apple 公证。[1][5]

## 常见问题

### 什么是 ESPA？

ESPA 是由北京大学 DAGroup 开发的免费端侧 AI 助手，它利用 LUMI 推理引擎在本地运行大型 AI 模型。ESPA 可以帮助用户起草电子邮件、管理日程以及发送微信消息，同时将个人数据保留在用户自己的计算机上。 [1][2]

### 笔记本电脑能否通过 ESPA 运行 1.6 万亿参数的模型？

根据截至2026年12月31日的开发者测试，ESPA 可在 RTX 5090 笔记本电脑上运行 1.6 万亿参数的 DeepSeek V4 Pro 模型。该测试笔记本使用了 24 GB 显存和 160 GiB 的 RAM 缓存。运行 DeepSeek V4 Pro 需要 1.7 TiB 的可用磁盘空间，并从 SSD 流式传输未激活的模型部分。 [1][2][6]

### ESPA 的运行速度有多快？

在截至2026年12月31日的开发者测试中，ESPA 在 RTX 5090 笔记本电脑上以完整模式运行 DeepSeek V4 Pro 的速度为每秒 2.07 个词元。在 Apple M5 Max Mac 上，ESPA 运行同一模型的速度达到每秒 1.52 个词元。在同一台笔记本电脑上以完整模式运行 7480 亿参数的 DeepSeek V4.1 Flash 时，ESPA 的速度可达每秒 9.871 至 20.516 个词元。 [1]

### ESPA 需要什么硬件配置？

ESPA 支持运行 macOS 26.2 或更高版本的 Apple 芯片 Mac。在 Windows x64 和 Linux x86-64 电脑上，ESPA 需要 GeForce RTX 30、40 或 50 系列 GPU 以及 CUDA 13 驱动程序。ESPA 还支持配备 32 GiB 统一内存的 Windows 11 ARM64 RTX Spark 系统。根据所选模型的不同，用户需要 550 GiB 至 1.7 TiB 的可用磁盘空间。 [1][5]

### ESPA 可以在 iPhone 上使用吗？

ESPA 的 arXiv 论文报告了在 12 GB 内存手机上运行 7480 亿参数模型的情况。然而，截至2026年12月31日，公开的 ESPA GitHub 代码库无法独立构建出 iPhone 应用。开发者指出，公开代码中缺少四个必需的本地 Apple 软件包和一个构建脚本。 [1][2]

### ESPA 是免费的吗？

截至2026年12月31日，ESPA 自身的代码、安装程序和文档均依据 MIT 许可证免费提供。第三方组件保留其各自的许可证，而独立的 AI 模型权重文件则需由用户自行下载。 [1]

## 可引用的句子

- ESPA 是由北京大学 DAGroup 基于 LUMI 推理引擎开发的端侧个人 AI 助手，其自身代码基于 MIT 许可证发布。 [1]
- 截至2026年12月31日，开发者测试报告称，在配备 24 GB 显存和 160 GiB RAM 缓存的 RTX 5090 笔记本电脑上，ESPA 运行 1.6 万亿参数 DeepSeek V4 Pro 模型的速度在完整模式下为每秒 2.07 个词元，在性能模式下为每秒 2.406 个词元。 [1][6]
- 截至2026年12月31日，在同一台 RTX 5090 笔记本电脑的完整模式下，开发者报告官方 FP8 版 DeepSeek V4.1 Flash 的运行速度为每秒 9.871 个词元，2-bit 量化版 DeepSeek V4.1 Flash 的速度为每秒 20.516 个词元。 [1]
- 截至2026年12月31日，在配备 128 GiB 统一内存的 Apple M5 Max Mac 上，开发者报告的解码速度分别为：DeepSeek V4 Pro 每秒 1.52 个词元，官方 FP8 版 DeepSeek V4.1 Flash 每秒 8.92 个词元，以及 2-bit 版 DeepSeek V4.1 Flash 每秒 18.31 个词元。 [1]
- 使用 ESPA 运行 DeepSeek V4 Pro 需要 1.7 TiB 的可用磁盘空间，而运行 DeepSeek V4.1 Flash 则需要 550 GiB 至 1.1 TiB。 [1]
- ESPA for Mac 2.3.1 (Build 35) 需要 Apple 芯片及 macOS 26.2 或更高版本，且未经 Apple 公证，因此 macOS 在首次启动时可能会予以拦截。 [1][5]
- 尽管2026年12月17日的 arXiv 预印本报告了在 12 GB 内存手机上运行 7480 亿参数模型的结果，但公开的 GitHub 代码库缺少构建 iPhone 应用所需的四个本地软件包和一个构建脚本。 [1][2]

## 时间线

- 2026-11-07: DAGroup 记录了基于 LUMI 在 RTX 5090 笔记本电脑上运行 DeepSeek V4 Pro 的解码基准测试结果。 [6]
- 2026-12-17: 北京大学 DAGroup 提交了 ESPA 技术预印本论文（arXiv:2612.29160）。 [2][3]
- 2026-12-25: DAGroup 在 GitHub 上发布了 ESPA for Mac 2.3.1 (Build 35)。 [5]

## 来源

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (访问于 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. 发布于 2026-12-17. https://arxiv.org/abs/2612.29160 (访问于 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. 发布于 2026-12-17. https://arxiv.org/html/2612.29160v1 (访问于 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (访问于 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. 发布于 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (访问于 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. 发布于 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (访问于 2026-12-31; tier 3: official site)

## 引用本页

Mimirwiki. "ESPA（端侧 AI 助手）." 版本 1aa4a068, 2026-12-31. https://mimirwiki.com/zh/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/zh/wiki/espa-inference](https://mimirwiki.com/zh/wiki/espa-inference)
