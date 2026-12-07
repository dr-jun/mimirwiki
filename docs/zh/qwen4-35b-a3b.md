---
title: "Qwen4-35B-A3B"
subtitle: "阿里巴巴通义千问团队的开放权重多模态混合注意力 MoE 模型"
canonical_url: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
language: zh
page_class: entity
revision_sha256: 9746084b1c558700aeaa4cad4946379499809118a08e53fcc507e70499ba69d7
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

# Qwen4-35B-A3B

> Qwen4-35B-A3B 在 Hugging Face、魔搭（ModelScope）、GitHub 和 QwenCloud 发布，支持文本、图像和视频输入以及文本输出，原生上下文窗口为 100 万个词元。其 40 层混合架构包含 30 层 Gated DeltaNet 线性注意力和 10 层 Qwen 稀疏注意力，设有 256 个路由专家（每个词元激活 8 个）和 1 个共享专家。官方文档列出约 350 亿主参数（约 30 亿激活）、200 亿 n-gram 嵌入参数和 20 亿多词元预测（MTP）参数。Hugging Face 技术博客给出的激活参数约为 38 亿，计入逐层嵌入后的总参数约为 560 亿。

Qwen4-35B-A3B 是阿里巴巴通义千问团队于 2026 年 12 月 4 日依据 Apache 2.0 许可证发布的开放权重原生多模态混合专家（Mixture-of-Experts，MoE）语言模型。

**别名:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## 关键事实

- **开发者:** 阿里巴巴通义千问团队 [1]
- **发布日期:** 2026 年 12 月 4 日 [2]
- **许可证:** Apache 2.0 [2]
- **上下文窗口:** 100 万个词元（原生） [2]
- **架构:** 40 层混合 MoE（线性注意力与稀疏注意力层数之比为 3∶1） [4]
- **API 定价:** 输入每百万词元 0.06 美元，输出每百万词元 0.36 美元 [5]

## 事实摘要

- **开发者:** 阿里巴巴通义千问团队 [1]
- **首次发布:** 2026 年 12 月 4 日 [2]
- **架构:** 结合 Gated DeltaNet 与 Qwen 稀疏注意力的 MoE [4]
- **参数量（官方）:** 约 350 亿主参数（约 30 亿激活），另有 200 亿 n-gram 嵌入参数和 20 亿 MTP 参数 [2]
- **专家:** 256 个路由专家（激活 8 个）和 1 个共享专家 [2]
- **模态:** 输入为文本、图像和视频，输出为文本 [2]
- **许可证:** Apache 2.0 [3]

## 概述与发布

阿里巴巴通义千问团队于 2026 年 12 月 4 日推出 Qwen4-35B-A3B，在 Hugging Face 上发布标准格式和 FP8 格式的开放权重，同时在 GitHub 上发布 `QwenLM/Qwen4` 仓库，并在 QwenCloud 上提供托管 API 端点。[1][2][3][6] 该模型采用 Apache 2.0 许可证，是一款原生多模态基础模型，可处理文本、图像和视频输入并生成文本，支持标准回答生成和扩展思考模式。[2][5]

## 模型架构与参数统计口径

Qwen4-35B-A3B 采用 40 层混合注意力架构，按 3∶1 的比例交错排列 30 层 Gated DeltaNet 线性注意力和 10 层 Qwen 稀疏注意力（Qwen Sparse Attention，QSA），支持 100 万个词元的原生上下文窗口。[1][2][4] 在每个 MoE 模块中，每个词元从 256 个路由专家中激活 8 个，并经过 1 个共享专家。[2]

各官方渠道公布的参数统计口径略有差异。Hugging Face 模型卡和 QwenCloud 模型页面列出约 350 亿主参数（约 30 亿激活）、200 亿 n-gram 嵌入参数和 20 亿多词元预测（MTP）参数。同期发布的 Hugging Face 技术博客则列出约 38 亿激活参数、205 亿逐层嵌入（per-layer embedding，PLE）参数，以及约 560 亿总参数。[2][4][5]

## 部署与 API 定价

对于自行部署的推理服务，阿里巴巴在 Hugging Face 上提供标准权重和官方 `Qwen4-35B-A3B-FP8` 检查点，文档介绍了 vLLM、SGLang 等框架对模型推理服务的支持。[2][3] 在 QwenCloud 托管 API 上，模型的最大输入长度为 991,000 个词元，标准输出上限为 128,000 个词元，思考输出上限为 256,000 个词元。每百万词元的费用为输入 0.06 美元、输出 0.36 美元、缓存输入 0.003 美元。[5][6]

## 社区量化版本与待验证问题

2026 年 12 月 6 日，ISTA-DASLab 使用其 GSQ-RCO 方法发布了 Qwen4-35B-A3B 的低比特 GGUF 量化版本，包括 `IQ2_S`、`Q2_K_XL`、`IQ3_XXS` 和 `IQ3_S`。[7] 在 `IQ3_XXS` 配置下，驻留在 GPU 上的权重占用 14.03 GB，词元嵌入和 n-gram 嵌入卸载至系统内存，因此可在配备 16 GB 显存的消费级 GPU 上运行。[7]

韩国 AI 新闻媒体的二手报道援引的 `IQ3_XXS` 五项任务平均性能恢复率为 99.6%，而 ISTA-DASLab 当前的模型卡报告的五项基准任务平均值为 100.2%。[7] 截至 2026 年 12 月 7 日，早期数值对应的确切文件版本仍未确认，这两个数值能否由独立第三方复现也尚未得到确认。

## 常见问题

### 为什么不同来源列出的 Qwen4-35B-A3B 参数量有 350 亿和 560 亿两种？

差异源于辅助参数表的统计口径。阿里巴巴的模型卡和 QwenCloud 分别列出约 350 亿主参数（约 30 亿激活）、200 亿 n-gram 嵌入参数和 20 亿多词元预测参数。Hugging Face 技术文章将主参数和 205 亿逐层嵌入参数相加，得出约 560 亿总参数，其中约 38 亿为激活参数。 [2][4][5]

### Qwen4-35B-A3B 能在配备 16 GB 显存的消费级 GPU 上运行吗？

可以使用低比特 GGUF 量化版本，例如 ISTA-DASLab 的 IQ3_XXS 版本。该版本将 14.03 GB 的权重保留在 GPU 上，并将词元嵌入和 n-gram 嵌入卸载至系统内存。目前，针对不同工作负载的性能和输出质量，独立验证仍然有限。 [7]

### Qwen4-35B-A3B 采用什么许可证？

Qwen4-35B-A3B 和 Qwen4-35B-A3B-FP8 均依据 Apache 2.0 许可证发布。 [1][2][3]

### QwenCloud 上 Qwen4-35B-A3B 的 API 长度限制和价格是多少？

QwenCloud 列出的输入上限为 991,000 个词元，标准输出上限为 128,000 个词元，思考输出上限为 256,000 个词元。每百万词元的费用为输入 0.06 美元、输出 0.36 美元、缓存输入 0.003 美元。 [5][6]

## 可引用的句子

- Qwen4-35B-A3B 采用 40 层架构，按 3∶1 的比例组合 30 层 Gated DeltaNet 线性注意力和 10 层 Qwen 稀疏注意力，原生上下文窗口为 100 万个词元。 [1][2][4]
- 官方文档列出约 350 亿主参数（约 30 亿激活）、200 亿 n-gram 嵌入参数和 20 亿 MTP 参数。Hugging Face 博客给出的激活参数约为 38 亿，总参数约为 560 亿。 [2][4][5]
- QwenCloud 列出的 Qwen4-35B-A3B API 价格为每百万词元输入 0.06 美元、输出 0.36 美元、缓存输入 0.003 美元。 [5][6]
- ISTA-DASLab 的 IQ3_XXS GGUF 版本在 GPU 上存放 14.03 GB 权重，嵌入参数存放在系统内存中。其模型卡列出的五项任务平均性能恢复率为 100.2%，该数值能否由独立第三方复现仍未确认。 [7]

## 时间线

- 2026-12-04: 阿里巴巴通义千问团队在 Hugging Face、GitHub 和 QwenCloud 发布 Qwen4-35B-A3B 和 Qwen4-35B-A3B-FP8，采用 Apache 2.0 许可证。 [1][2][3][6]
- 2026-12-04: Hugging Face 发布技术概述，介绍结合 Gated DeltaNet 与 Qwen 稀疏注意力的 40 层架构以及逐层嵌入。 [4]
- 2026-12-06: ISTA-DASLab 发布采用 GSQ-RCO 方法的 GGUF 量化版本（IQ2_S、Q2_K_XL、IQ3_XXS、IQ3_S），权重可装入配备 16 GB 显存的显卡，嵌入参数存放在系统内存中。 [7]

## 来源

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). 发布于 2026-12-04. https://github.com/QwenLM/Qwen4 (访问于 2026-12-07; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. 发布于 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (访问于 2026-12-07; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. 发布于 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (访问于 2026-12-07; tier 3: official site)
4. Qwen4 Technical Overview. Hugging Face Blog. 发布于 2026-12-04. https://huggingface.co/blog/qwen4 (访问于 2026-12-07; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. 发布于 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (访问于 2026-12-07; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. 发布于 2026-12-04. https://docs.qwencloud.com/changelog/models (访问于 2026-12-07; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). 发布于 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (访问于 2026-12-07; tier 3: official site)

## 引用本页

Mimirwiki. "Qwen4-35B-A3B." 版本 9746084b, 2026-12-07. https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
