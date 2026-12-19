---
title: "Muse Glimmer 1.5"
subtitle: "Meta 推出的 300 亿参数 Apache 2.0 开放权重多模态模型，专为本地智能体与编程工作流打造"
canonical_url: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
language: zh
page_class: entity
revision_sha256: 7dd0d1c6dbc785ba504c355b9b247dafd2f367b119a867d596f63b2a43a69bfb
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/zh/wiki/muse-glimmer-1-5](https://mimirwiki.com/zh/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta 在 Hugging Face 和 dev.meta.ai 上发布了 Muse Glimmer 1.5，提供 BF16 全精度版本（59.6 GB），以及经量化感知训练的 4 位检查点（GGUF、NVFP4、INT4）、ExecuTorch 导出版本、DFlash-2 推测解码草稿模型，并开源了 muse-inference 推理引擎。该模型支持文本、图像和视频输入，推理强度可在 low 至 xhigh 之间调节。在 4 位 KV 缓存量化下，它可在 32 GB 内存中容纳 100 万 token 的上下文窗口，但其在各类消费级设备上的实际速度仍有待更广泛的独立测试验证。

Muse Glimmer 1.5 是 Meta 于 2026 年 12 月 18 日发布的一款 300 亿参数稠密多模态开放权重语言模型，采用 Apache 2.0 许可证，面向消费级硬件上的本地编程和多步骤智能体工作流。

**别名:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## 关键事实

- **发布日期:** 2026 年 12 月 18 日 [1]
- **架构与规模:** 300 亿参数稠密多模态（文本、图像、视频） [1]
- **许可证:** Apache 2.0（开放权重） [1]
- **上下文与内存:** 100 万 token 约占用 21.8-22.1 GiB（权重 + 4 位 KV 缓存） [1]
- **本地运行时:** muse-inference、llama.cpp、ExecuTorch、vLLM、SGLang [1]

## 事实摘要

- **开发者:** Meta [1]
- **发布日期:** 2026 年 12 月 18 日 [1]
- **参数量:** 300 亿（稠密） [1]
- **模态:** 文本、图像、视频输入 [8]
- **许可证:** Apache 2.0 [1]
- **量化格式:** BF16、GGUF Q4_K、NVFP4、INT4、ExecuTorch [8]
- **推测解码草稿模型:** DFlash-2（assistant 检查点） [8]

## 模型设计与发布范围

Muse Glimmer 1.5 于 2026 年 12 月 18 日推出，保留了 Muse Glimmer 1.0 相同的 300 亿参数稠密架构，同时大幅提升了编程、推理和多步骤智能体能力。[1][6] 它原生支持文本、图像和视频输入，支持从 `low` 到 `xhigh` 的可调推理强度，并与 Muse Glimmer 1.0 的脚手架和工具框架保持兼容。[1][8]

Meta 以宽松的 Apache 2.0 许可证在 Hugging Face 和 `dev.meta.ai` 上发布了权重，并同时发布了 `muse-inference`，这是一款基于 PyTorch、ExecuTorch 和 Helion 构建的开源本地推理引擎。[1] Meta 表示，该模型已依据 Meta 超级智能扩展框架（Meta Superintelligence Scaling Framework）完成评估，并在发布前达到了发布阈值。[1]

## 分发格式与硬件内存

Meta 在 Muse Glimmer 1.5 合集中发布了八个仓库，方便开发者根据自身的运行时和 GPU 选择合适的格式。[8]

| 检查点 | 格式 | 大小（模型 + DFlash-2 草稿模型） | 主要用途 |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17.4 GB + 1.9 GB | 在 Apple Silicon、CPU、AMD/Intel 以及 Blackwell 之前的 GPU 上使用 `llama.cpp` [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | NVIDIA ModelOpt safetensors | 17.4 GB + 1.9 GB | 在 NVIDIA Blackwell 及更新架构的 GPU 上使用 `SGLang` / `vLLM` [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | 打包 INT4 safetensors | 16.0 GB + 1.8 GB | 引擎开发者和自定义转换工具（不支持标准直接加载）[5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | ExecuTorch 导出 | 因目标平台而异 | `muse-inference` 本地部署 [8] |
| `Muse-Glimmer-1.5-30B` | BF16 safetensors | 59.6 GB + 5.5 GB | 全精度研究与微调 [2][8] |

根据 Meta 的量化表，权重加上 100 万 token 的 4 位 KV 缓存，在 INT4 下约占用 22.1 GiB（16 项基准的平均准确率下降 2.0%），在 NVFP4 下约占用 21.8 GiB（准确率下降 1.3%），此外还需约 2.5 至 3.5 GiB 的运行时计算和激活缓冲区。[1] Meta 指出，24 GiB 显存的 GPU 可容纳 512K 上下文；若将视觉编码器卸载到 CPU，则可支持 1M 上下文。32 GB 内存可容纳完整的 1M 上下文。[1]

## 公布的基准测试得分

在 `xhigh` 推理强度下，Meta 报告称，在智能体、编程、多模态和多语言评估中，Muse Glimmer 1.5 相比 Muse Glimmer 1.0（`high`）有显著提升。[1][6]

| 基准测试 | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1（编程） | 74.1 | 4.4 | 63.0 |
| Terminal-Bench 4.1-AA | 34.9 | 0.5 | 21.2 |
| FrontierCode-AA 2.0 | 26.2 | 1.3 | 16.1 |
| AutomationBench-AA | 65.0 | 6.8 | 57.9 |
| Agents' Last Exam v1.1 | 39.7 | 13.2 | 28.9 |
| AA-Briefcase v1.1（Elo） | 1,547 | 480 | 1,485 |
| OSWorld v2.1（多模态） | 32.1 | 1.9 | 17.2 |
| VideoMME v2 | 66.0 | 52.3 | 62.8 |

Meta 的评估方法说明指出，第三方模型采用通用设置进行评估，并未针对各提供商做专门调优，因此分数可能无法反映提供商优化后的性能。[7] 在 Artificial Analysis 公布的智能指数中，Meta 博客引用的是 v5.0.2 版本的分数（输出 88.65M token 时为 34 分），而 TestingCatalog 引用 Artificial Analysis 的报告称 v5.1 版本得分为 31 分。[1][6]

## 吞吐量声明与未经验证的限制

Meta 公布了 NVIDIA RTX 5090（NVFP4 和 INT4）、A100、AMD MI300X 和 Apple M5 Max 的预填充与解码吞吐量曲线，其中 RTX 5090（NVFP4）在 128 个输入 token 时达到 258.6 解码 tok/s，在 2K 输入 token 时达到 12.9K 预填充 tok/s。[1] 但 Meta 的 `GETTING_STARTED.md` 提醒，各推理引擎对该模型的上游支持仍在通过草稿拉取请求（draft pull request）逐步合入，因此在这些更改合并之前，用户不应期待最佳速度。[8]

在 Meta 公布的基准测试之外，各类消费级笔记本电脑、旧款 GPU 和纯 CPU 设备上的实际速度、持续内存占用以及工具调用可靠性仍未经验证。

## 常见问题

### Muse Glimmer 1.5 使用哪种许可证？

Meta 以 Apache 2.0 开放权重许可证发布了 Muse Glimmer 1.5。 [1][6]

### 消费级用户应选择哪个 Hugging Face 检查点？

Meta 推荐：在 Apple Silicon、CPU、AMD/Intel 以及 Blackwell 之前的 GPU 上使用 llama.cpp 时，选择 Muse-Glimmer-1.5-30B-GGUF（17.4 GB + 1.9 GB 捆绑草稿模型）；在 NVIDIA Blackwell 及更新架构的 GPU 上使用 SGLang 或 vLLM 时，选择 NVFP4。INT4 检查点面向引擎开发者和自定义转换工具。 [3][4][5][8]

### 100 万 token 上下文需要多少内存？

使用 4 位 KV 缓存量化时，权重加 1M KV 缓存约占用 21.8 GiB（NVFP4）至 22.1 GiB（INT4），另需约 2.5-3.5 GiB 的运行时缓冲区。Meta 表示，32 GB 内存可容纳 1M 上下文；24 GiB 显存的 GPU 可容纳 512K 上下文，若卸载视觉编码器到 CPU，则可支持 1M 上下文。 [1]

### 目前是否已有独立的硬件基准测试？

在这些发布当日的资料中尚无。Meta 也指出，推理引擎的上游集成仍在进行中，待相关更改合并后速度可能会有所提升。 [8]

## 可引用的句子

- 2026 年 12 月 18 日，Meta 以 Apache 2.0 许可证发布了 Muse Glimmer 1.5，这是一款 300 亿参数的稠密多模态模型（支持文本、图像、视频）。 [1][8]
- Meta 提供五种主要变体：BF16（59.6 GB）、GGUF Q4_K（17.4 GB）、NVFP4（17.4 GB）、打包 INT4（16.0 GB）和 ExecuTorch，并搭配 DFlash-2 推测解码草稿模型。 [2][3][4][5][8]
- 在 4 位 KV 缓存量化下，权重加 100 万 token 上下文约占用 21.8 GiB（NVFP4，准确率下降 1.3%）或 22.1 GiB（INT4，准确率下降 2.0%），另需约 2.5-3.5 GiB 的运行时缓冲区。 [1]
- 在 xhigh 推理强度下，Meta 报告 DeepSWE v1.1 得分为 74.1，Terminal-Bench 4.1-AA 为 34.9，AutomationBench-AA 为 65.0。 [1]
- Meta 的评估方法说明指出，第三方基线采用的是通用设置，并未针对各提供商做专门调优。 [7]
- Meta 在 GETTING_STARTED.md 中提醒，上游引擎支持仍在推进中，目前不应期待最佳速度。 [8]

## 时间线

- 2026-12-04: Meta 采用了 Artificial Analysis 智能指数 v5.0.2 版本的分数，并将其用于发布对比图表。 [7]
- 2026-12-18: Meta 以 Apache 2.0 许可证发布了 Muse Glimmer 1.5 的权重（BF16、GGUF、NVFP4、INT4、ExecuTorch）、DFlash-2 草稿模型以及 muse-inference。 [1][2][8]

## 来源

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. 发布于 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (访问于 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). 发布于 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (访问于 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). 发布于 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (访问于 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). 发布于 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (访问于 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). 发布于 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (访问于 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. 发布于 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (访问于 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (访问于 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). 发布于 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (访问于 2026-12-19; tier 3: official site)

## 引用本页

Mimirwiki. "Muse Glimmer 1.5." 版本 7dd0d1c6, 2026-12-19. https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/zh/wiki/muse-glimmer-1-5](https://mimirwiki.com/zh/wiki/muse-glimmer-1-5)
