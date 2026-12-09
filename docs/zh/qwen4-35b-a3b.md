---
title: "Qwen4-35B-A3B"
subtitle: "阿里巴巴通义千问团队的开放权重多模态混合注意力混合专家模型"
canonical_url: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
language: zh
page_class: entity
revision_sha256: d2a357298e1ca6188ffdca978c982c00555a61e1ab5292ac840d2cb298d530fd
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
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

> Canonical page: [https://mimirwiki.com/zh/wiki/qwen4-35b-a3b](https://mimirwiki.com/zh/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Qwen4-35B-A3B 通过 Hugging Face、GitHub 和 QwenCloud 发布，支持文本、图像和视频输入，原生上下文窗口为 100 万个词元。其 40 层混合架构包含 30 层 Gated DeltaNet 和 10 层通义千问稀疏注意力，设有 256 个路由专家（每个词元激活 8 个）及 1 个共享专家。ISTA-DASLab 发布了适用于 16 GB 显存显卡的 GGUF 量化版本。Atomic Chat 发布演示，称通过将部分数据卸载至闪存，在 iPhone 16 Pro 上本地运行了 2 位量化版本。

Qwen4-35B-A3B 是阿里巴巴通义千问团队于 2026 年 12 月 4 日发布的开放权重、原生多模态混合专家（MoE）语言模型，采用 Apache 2.0 许可证。

**别名:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## 关键事实

- **开发团队:** 阿里巴巴通义千问团队 [1]
- **发布日期:** 2026-12-04 [2]
- **许可证:** Apache 2.0 [2]
- **上下文窗口:** 1,000,000 个词元（原生） [2]
- **API 定价:** 每百万词元：输入 0.06 美元，输出 0.36 美元 (截至 2026-12-08) [5]

## 事实摘要

- **开发团队:** 阿里巴巴通义千问团队 [1]
- **首次发布:** 2026-12-04 [2]
- **架构:** 采用 Gated DeltaNet 与通义千问稀疏注意力的混合专家架构 [4]
- **参数量（官方）:** 约 350 亿主模型参数（约 30 亿激活）+ 200 亿 n-gram 嵌入参数 + 20 亿多词元预测（MTP）参数 [2]
- **专家配置:** 256 个路由专家（激活 8 个）+ 1 个共享专家 [2]
- **输入与输出模态:** 输入为文本、图像和视频，输出为文本 [2]
- **许可证:** Apache 2.0 [3]
- **端侧运行演示:** ISTA-DASLab 的 16 GB 显存 GGUF 版本及 Atomic Chat 的 iPhone 演示 [7]

## Qwen4-35B-A3B 概述与发布

阿里巴巴通义千问团队于 2026 年 12 月 4 日推出 Qwen4-35B-A3B，在 Hugging Face 上公开标准格式和 FP8 格式的模型权重，同时在 GitHub 上发布 `QwenLM/Qwen4` 仓库，并在 QwenCloud 上提供托管 API 端点。[1][2][3][6] Qwen4-35B-A3B 采用 Apache 2.0 许可证，是一款原生多模态基础模型，可接收文本、图像和视频输入并生成文本，支持标准生成和扩展思考模式。[2][5]

## Qwen4-35B-A3B 的架构与参数统计口径

Qwen4-35B-A3B 采用 40 层混合注意力架构，将 30 层 Gated DeltaNet 线性注意力与 10 层通义千问稀疏注意力（Qwen Sparse Attention，QSA）按 3:1 的比例交错排列，支持原生 100 万词元的上下文窗口。[1][2][4] 每个混合专家模块将词元分配给 256 个路由专家中的 8 个，并为每个词元启用 1 个共享专家。[2]

各官方渠道采用不同的参数统计口径。Hugging Face 模型卡和 QwenCloud 模型页面列出约 350 亿主模型参数（约 30 亿激活）、200 亿 n-gram 嵌入参数和 20 亿多词元预测（MTP）参数。Hugging Face 技术博客则列出约 38 亿激活参数、205 亿逐层嵌入（PLE）参数以及约 560 亿总参数。[2][4][5]

## Qwen4-35B-A3B 的部署与 API 定价

为支持自行部署推理，阿里巴巴在 Hugging Face 上提供了 Qwen4-35B-A3B 的标准权重和官方 `Qwen4-35B-A3B-FP8` 检查点。相关文档介绍了如何使用 vLLM 和 SGLang 提供推理服务。[2][3] 截至 2026 年 12 月 8 日，QwenCloud 托管 API 上该模型的最大输入长度为 991,000 个词元，标准输出上限为 128,000 个词元，思考输出上限为 256,000 个词元。每百万词元的价格为输入 0.06 美元、输出 0.36 美元、缓存输入 0.003 美元。[5][6]

## Qwen4-35B-A3B 的社区量化版本与端侧运行演示

2026 年 12 月 6 日，ISTA-DASLab 发布了使用其 GSQ-RCO 方法制作的 Qwen4-35B-A3B 低比特 GGUF 量化版本，包括 `IQ2_S`、`Q2_K_XL`、`IQ3_XXS` 和 `IQ3_S`。[7] 在 `IQ3_XXS` 配置中，驻留在 GPU 上的权重占用 14.03 GB 显存，词元嵌入和 n-gram 嵌入则卸载至系统内存，以适配配备 16 GB 显存的消费级 GPU。当前模型卡列出的五项任务平均性能恢复率为 100.2%，其可复现性尚未得到独立第三方确认。[7]

同日 18:41（UTC），Atomic Chat 团队发布了一段视频，称其在 iPhone 16 Pro 上本地运行了 Qwen4-35B-A3B。[8][9] 据 Atomic Chat 发帖介绍，开发者将模型量化为 24 GB 的 2 位 GGUF 版本，声称保留了原模型 80% 的准确率，并将专家权重和一张 12 GB 的 Engram 表卸载至闪存，使模型能在 8 GB 内存限制下运行。[8] 目前没有证据表明 Atomic Chat 的演示文件与 ISTA-DASLab 发布的 GGUF 版本使用同一检查点。截至 2026 年 12 月 8 日，关于 80% 准确率的测算方法、演示文件是否可公开下载、词元吞吐量、发热与电池表现，以及对更多设备的兼容性，均未得到独立验证。[7][8]

## 常见问题

### 为什么不同来源称 Qwen4-35B-A3B 有 350 亿或 560 亿参数？

阿里巴巴的模型卡和 QwenCloud 将约 350 亿主模型参数（约 30 亿激活）与 200 亿 n-gram 嵌入参数、20 亿多词元预测参数分别列出。Hugging Face 博客则将主模型参数与 205 亿逐层嵌入参数相加，得出约 560 亿总参数（约 38 亿激活）。 [2][4][5]

### Qwen4-35B-A3B 能否在配备 16 GB 显存的消费级 GPU 上运行？

可以，可使用 ISTA-DASLab 的 IQ3_XXS 等低比特 GGUF 量化版本。该版本将 14.03 GB 权重保留在 GPU 显存中，并将词元嵌入和 n-gram 嵌入卸载至系统内存。不同工作负载下的模型质量仍缺乏充分的独立验证。 [7]

### Atomic Chat 声称如何在 iPhone 16 Pro 上本地运行 Qwen4-35B-A3B？

Atomic Chat 的开发者在 2026 年 12 月 6 日发布的 X 帖文中称，他们使用了一个 24 GB 的 2 位 GGUF 量化版本，并将专家权重和一张 12 GB 的 Engram 表卸载至闪存，使模型能在 8 GB 内存限制下运行。其声称的 80% 准确率、运行速度和文件可获取性均未得到独立验证。 [8][9]

### Qwen4-35B-A3B 采用什么许可证？QwenCloud API 如何收费？

Qwen4-35B-A3B 和 Qwen4-35B-A3B-FP8 均采用 Apache 2.0 许可证。QwenCloud 公布的 API 价格按每百万词元计算，输入为 0.06 美元，输出为 0.36 美元，缓存输入为 0.003 美元。 [2][3][5][6]

## 可引用的句子

- Qwen4-35B-A3B 共有 40 层，由 30 层 Gated DeltaNet 线性注意力和 10 层通义千问稀疏注意力按 3:1 的比例排列而成，原生上下文窗口为 100 万个词元。 [1][2][4]
- 官方文档列出约 350 亿主模型参数（约 30 亿激活）、200 亿 n-gram 嵌入参数和 20 亿多词元预测（MTP）参数。Hugging Face 博客统计的激活参数约为 38 亿，总参数约为 560 亿。 [2][4][5]
- QwenCloud 公布的 Qwen4-35B-A3B API 价格按每百万词元计算，输入为 0.06 美元，输出为 0.36 美元，缓存输入为 0.003 美元。 [5][6]
- ISTA-DASLab 的 IQ3_XXS GGUF 版本将 14.03 GB 权重存放在 GPU 显存中，嵌入则存放在系统内存中。其模型卡列出的五项任务平均性能恢复率为 100.2%。 [7]
- 2026 年 12 月 6 日，Atomic Chat 声称，通过将专家权重和一张 12 GB 的 Engram 表卸载至闪存，在 8 GB 内存限制下，它在 iPhone 16 Pro 上运行了 Qwen4-35B-A3B 的 24 GB 2 位 GGUF 版本。准确率和性能仍是开发者自行报告的结果。 [8][9]

## 时间线

- 2026-12-04: 阿里巴巴通义千问团队以 Apache 2.0 许可证通过 Hugging Face、GitHub 和 QwenCloud 发布 Qwen4-35B-A3B 与 Qwen4-35B-A3B-FP8。 [1][2][3][6]
- 2026-12-04: Hugging Face 发布技术概述，详述由 Gated DeltaNet 和通义千问稀疏注意力组成的 40 层架构。 [4]
- 2026-12-06: ISTA-DASLab 发布采用 GSQ-RCO 方法的 GGUF 量化版本，将 14.03 GB 权重存放在 16 GB 显存的显卡上，并将嵌入存放在系统内存中。 [7]
- 2026-12-06: Atomic Chat 发布演示，称通过将部分数据卸载至闪存，在 iPhone 16 Pro 上本地运行了 Qwen4-35B-A3B 的 24 GB 2 位 GGUF 版本。 [8]

## 来源

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). 发布于 2026-12-04. https://github.com/QwenLM/Qwen4 (访问于 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. 发布于 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (访问于 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. 发布于 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (访问于 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. 发布于 2026-12-04. https://huggingface.co/blog/qwen4 (访问于 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. 发布于 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (访问于 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. 发布于 2026-12-04. https://docs.qwencloud.com/changelog/models (访问于 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). 发布于 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (访问于 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). 发布于 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (访问于 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. 发布于 2026-12-08. https://atomic.chat/ (访问于 2026-12-08; tier 3: official site)

## 引用本页

Mimirwiki. "Qwen4-35B-A3B." 版本 d2a35729, 2026-12-08. https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/zh/wiki/qwen4-35b-a3b](https://mimirwiki.com/zh/wiki/qwen4-35b-a3b)
