---
title: "Google LiteRT"
subtitle: "Google 推出的跨平台端侧机器学习与生成式 AI 运行时，于 2026 年 12 月 17 日更新了桌面硬件加速器"
canonical_url: https://mimirwiki.com/zh/wiki/google-litert
language: zh
page_class: entity
revision_sha256: 4c85a95de0d7e76574b64b9556507cfd88b8851e5d6216015b733bbbedc8bb8f
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/google-litert.md
  txt: https://mimirwiki.com/zh/wiki/google-litert.txt
  json: https://mimirwiki.com/zh/wiki/google-litert.json
  jsonld: https://mimirwiki.com/zh/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/zh/wiki/google-litert](https://mimirwiki.com/zh/wiki/google-litert)

# Google LiteRT

> 2026 年 12 月 17 日，Google 在 LiteRT 中推出三个原生桌面硬件加速器，用于在本地运行 Gemma 4：NVIDIA TensorRT RTX（Windows/Linux）、基于苹果神经网络引擎的 Apple Core AI（macOS），以及基于英特尔 NPU 的 Intel OpenVINO（Windows）。Google 的内部基准测试显示，在部分设备上，相较基线路径，长上下文的预填充与解码速度更快，能耗也大幅降低；但独立的跨硬件测试尚未证实这些提升能在多大范围内普遍适用。

Google LiteRT 是由 Google AI Edge 开发的端侧机器学习与生成式 AI 运行时，面向移动、桌面和边缘平台提供高性能部署。

**别名:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## 关键事实

- **开发者:** Google AI Edge [4]
- **桌面端更新日期:** 2026 年 12 月 17 日 [1]
- **新增后端:** NVIDIA TensorRT RTX、Apple Core AI、Intel OpenVINO [1]
- **代表性演示模型:** Gemma 4 26B-A4B、Gemma 4 E2B、Gemma 4 12B [1]
- **源代码仓库:** github.com/google-ai-edge/LiteRT 与 LiteRT-LM [6]

## 事实摘要

- **开发者:** Google AI Edge [4]
- **类别:** 端侧机器学习与生成式 AI 推理运行时 [6]
- **大语言模型配套项目:** LiteRT-LM [7]
- **桌面后端（2026 年 12 月）:** TensorRT RTX 1.7、Core AI、OpenVINO [1]
- **操作系统目标:** Windows、Linux、macOS、移动端与边缘设备 [1]
- **基准测试说明:** Google 内部测试（2026 年 12 月）；结果因工作负载而异 [1]

## LiteRT 与 LiteRT-LM 的功能

LiteRT 是 Google 用于在各类边缘平台上运行机器学习与生成式 AI 模型的端侧运行时，提供可移植的 API，无需编写针对特定厂商的定制编译代码。[1][6] 除通用运行时文档外，Google 还专门维护 LiteRT-LM，用于在本地运行大语言模型。[7]

2026 年 12 月 17 日，Google 宣布与 NVIDIA、Apple 和 Intel 联合研发原生桌面硬件加速器，以加速开源权重 Gemma 4 模型在 GPU 和 NPU 上的本地运行。[1]

## 2026 年 12 月 17 日推出的三个桌面后端

| 后端 | 操作系统 / 硬件目标 | 测试的 Gemma 4 模型 | Google 内部基准测试结果 |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows 与 Linux（RTX GPU，例如 RTX 5080 / RTX Spark） | Gemma 4 26B-A4B（MoE） | 64k 预填充速度 7,157 tok/s（相较 llama.cpp 为 1.6 倍；首 token 时间（TTFT）由 15.1 秒降至 9.0 秒），解码速度 159.8 tok/s（1.4 倍，提升 48%）[1] |
| Apple Core AI（ANE） | macOS（MacBook Pro M4 Pro 神经网络引擎） | Gemma 4 E2B | 摘要任务速度提升 1.5 倍，能耗降低 13.2 倍（约 92%），相较 LiteRT 默认 GPU 后端 [1][2] |
| Intel OpenVINO 工具包 | Windows（Core Ultra Series 3 NPU，例如 386H） | Gemma 4 12B | 解码速度约提升 1.3 倍，每个 token 的 SoC 解码能耗约为集成 GPU（WebGPU）的一半 [1] |

每个后端都针对不同的设备类别和模型变体，在首次加载时编译或针对性优化模型，并将结果缓存在本地。[1]

## 长上下文内存与可移植性说明

对于 16 GB 显存的 NVIDIA GeForce RTX 5080 上的 Gemma 4 26B-A4B，Google 指出专家权重约占 11.6 GB，因此 LiteRT 将 KV 缓存保留在显存中，并通过 CUDA 主机映射内存流式传输溢出的权重，从而支持最长 256k 上下文（128k 和 256k 需要至少 20 GiB 可用主机内存）。[1] 在搭载 NVIDIA RTX Spark 的 Microsoft Surface Laptop Ultra 上，使用 32k 上下文时，Google 报告预填充速度为 3,687 tok/s（首 token 时间由 14.8 秒降至 8.6 秒，减少 42%），解码速度为 72.7 tok/s。[1]

Google 还指出，TensorRT RTX 可作为需主动启用的后端，用于其 Antigravity SDK 编程代理工具包，同时提供独立的 Windows 与 Linux 集成指南。[1]

## 基准测试范围与未经验证的因素

2026 年 12 月 17 日公布的所有加速与能效数据均来自 Google 的内部基准测试，测试条件包括特定硬件、Windows 11 电源计划、量化方式以及热缓存设置（例如 LiteRT-LM TensorRT RTX 1.7 分块 INT4 QAT，对比 llama.cpp v1.1.1 Unsloth QAT UD-Q4_K_XL，且未使用 MTP 草稿器）。[1] 这些结果能否在其他 GPU、驱动程序、操作系统、工作负载以及冷缓存运行中同样成立，仍有待更广泛的独立基准测试予以确认。

## 常见问题

### Google 在 2026 年 12 月为 LiteRT 新增了哪些桌面加速器？

Google 新增了 NVIDIA TensorRT RTX（Windows/Linux）、面向苹果神经网络引擎的 Apple Core AI（macOS），以及面向英特尔 Core Ultra Series 3 NPU 的 Intel OpenVINO（Windows）。 [1]

### 三个后端是否针对同一个 Gemma 4 模型？

否。Google 分别展示了：NVIDIA TensorRT RTX 运行 Gemma 4 26B-A4B，Apple Core AI 与神经网络引擎运行 Gemma 4 E2B，Intel OpenVINO 与 NPU 运行 Gemma 4 12B。 [1]

### 1.6 倍加速和 13.2 倍能耗降低是否经过独立验证？

没有。这些数字来自 Google 2026 年 12 月的内部基准测试，使用了特定模型、量化格式、电源设置和硬件；结果因工作负载和设备而异。 [1]

### 在 RTX 5080 上运行 256k 上下文需要多少系统内存？

Google 的基准测试脚注指出，在 16 GB 显存的 RTX 5080 上运行 128k 和 256k 上下文，需要至少 20 GiB 可用主机内存。 [1]

## 可引用的句子

- Google LiteRT 是一款端侧机器学习与生成式 AI 运行时，与 LiteRT-LM 搭配，用于本地部署大语言模型。 [6][7]
- 2026 年 12 月 17 日，Google 宣布为 LiteRT 推出 NVIDIA TensorRT RTX、Apple Core AI 和 Intel OpenVINO 桌面加速器后端。 [1]
- 在 Google 内部针对 Gemma 4 26B-A4B、基于 RTX 5080 的 64k 上下文基准测试中，TensorRT RTX 1.7 的预填充速度达到 7,157 tok/s（首 token 时间 9.0 秒，llama.cpp 为 15.1 秒），解码速度达到 159.8 tok/s（提升 48%）。 [1]
- Google 报告称，在搭载 M4 Pro 的 MacBook Pro 上，通过 Core AI 在苹果神经网络引擎运行的 Gemma 4 E2B，相较 LiteRT 默认 GPU 后端速度提升 1.5 倍，能耗降低 13.2 倍。 [1][2]
- Google 报告称，在英特尔 Core Ultra 9 386H 的 NPU 上通过 OpenVINO 运行 Gemma 4 12B 时，相较集成 GPU（WebGPU），解码速度约提升 1.3 倍，每个 token 的 SoC 解码能耗约为其一半。 [1]
- Google 指出，所有 2026 年 12 月的桌面端数据均反映其在特定量化与热缓存条件下的内部基准测试结果。 [1]

## 时间线

- 2026-12-17: Google 开发者博客宣布，为在桌面端运行 Gemma 4 的 LiteRT 推出 TensorRT RTX、Apple Core AI 和 Intel OpenVINO 加速器。 [1]
- 2026-12-18: 行业媒体报道重点介绍了所报告的 RTX 5080 延迟数据以及 M4 Pro 神经网络引擎的能耗降低数据。 [2]

## 来源

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. 发布于 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (访问于 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. 发布于 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (访问于 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (访问于 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (访问于 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (访问于 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (访问于 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (访问于 2026-12-19; tier 3: official site)

## 引用本页

Mimirwiki. "Google LiteRT." 版本 4c85a95d, 2026-12-19. https://mimirwiki.com/zh/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/zh/wiki/google-litert](https://mimirwiki.com/zh/wiki/google-litert)
