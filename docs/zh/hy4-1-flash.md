---
title: "腾讯混元 Hy4.1 Flash (Tencent Hy4.1 Flash)"
subtitle: "腾讯混元开源权重 220B MoE 多模态模型，具备 63.5B Engram 记忆与 1M 上下文"
canonical_url: https://mimirwiki.com/zh/wiki/hy4-1-flash
language: zh
page_class: entity
revision_sha256: 42ee1abcb491dc648c6dc20e8c2271dc47eff75959df2a00eccd2e3c89456c64
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/zh/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/zh/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/zh/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/zh/wiki/hy4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hy4-1-flash
  ko: https://mimirwiki.com/ko/wiki/hy4-1-flash
  ja: https://mimirwiki.com/ja/wiki/hy4-1-flash
  es: https://mimirwiki.com/es/wiki/hy4-1-flash
  de: https://mimirwiki.com/de/wiki/hy4-1-flash
  fr: https://mimirwiki.com/fr/wiki/hy4-1-flash
  pt: https://mimirwiki.com/pt/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  it: https://mimirwiki.com/it/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/zh/wiki/hy4-1-flash](https://mimirwiki.com/zh/wiki/hy4-1-flash)

# 腾讯混元 Hy4.1 Flash (Tencent Hy4.1 Flash)

> 腾讯混元 Hy4.1 Flash（Hy4.1-flash）是腾讯混元于 2026 年 12 月 24 日发布的开源权重多模态混合专家（MoE）模型，主要面向办公编辑、前端开发和计算机操控（computer-use）任务。该模型总参数量约为 220B（包含 155.5B 语言主干网络、63.5B Engram 记忆表、0.43B ViT 视觉编码器以及 0.85B DFly2.1 草稿模型），每个 token 激活约 12B 参数，具备 1,048,576 token 的上下文窗口（在 OpenRouter 上的最大输出为 65,536 token）。OpenRouter 上的标准 API 目录定价为每百万输入 token 0.07 美元、每百万输出 token 0.281 美元、每百万缓存读取 token 0.003 美元。腾讯官方自报其在 OSWorld 2.1 基准测试中取得了 74.9% 的任务成功率（较 Hy4 flash 提升 6.8 个百分点），但该成绩尚未获得独立第三方验证。该模型采用 Tencent Hy License 1.0（非 Apache-2.0）：年总收入超过 5000 万美元或月活跃用户（MAU）超过 1 亿的模型即服务（MaaS）业务需另行获取商业许可，但仅限内部使用的情况除外。

腾讯混元 Hy4.1 Flash（Tencent Hy4.1 Flash，模型标识 tencent/Hy4.1-flash）是腾讯混元于 2026 年 12 月 24 日发布的开源权重多模态混合专家（MoE）人工智能模型。该模型接收文本和图像输入并输出文本，总参数量约为 2200 亿（220B，其中包含 63.5B Engram n-gram 记忆参数），每个 token 激活约 12B 参数，支持 100 万（1M）token 上下文窗口，并采用自定义的 Tencent Hy License, Version 1.0 许可证授权。

**别名:** Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash, 텐센트 Hy4.1 플래시

## 关键事实

- **开发方 / 发布日期:** 腾讯混元（Tencent Hunyuan）；2026 年 12 月 24 日 [7]
- **模型架构:** 220B MoE（155.5B 主干 + 63.5B Engram + 0.43B ViT + 0.85B DFly2.1）；约 12B 激活参数 [5]
- **上下文 / 最大输出:** 1M token（1,048,576）；最大补全 65,536 token（OpenRouter） [3]
- **API 目录定价 (OpenRouter):** 每百万 token：输入 $0.07 / 输出 $0.281 / 缓存读取 $0.003 (截至 2026-12-26) [3]
- **开源许可:** Tencent Hy License 1.0（收入 >5000 万美元或 MAU >1 亿的 MaaS 业务需单独授权） [6]

## 事实摘要

- **模型名称:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **开发方:** 腾讯混元 (Tencent Hunyuan) [4]
- **发布日期:** 2026 年 12 月 24 日 [3]
- **支持模态:** 文本与图像输入 -> 文本输出 [5]
- **参数构成:** 155.5B MoE + 63.5B Engram + 0.43B ViT + 0.85B DFly2.1（总计约 220B） [5]
- **激活参数:** 11.3B 文本 + 0.43B 视觉（约 12B/token；512 个路由专家中激活 16 个 + 1 个共享专家） [5]
- **上下文窗口:** 1,048,576 token（vLLM 部署方案测试上限为 131,072 token） [1]
- **API 目录定价:** 每百万 token：输入 $0.07 / 输出 $0.281 / 缓存读取 $0.003 [3]
- **官方与社区量化:** BF16 与 INT4 (tencent/Hy4.1-flash-INT4)；AngelSlim GGUF 构建版本 [8]
- **许可证:** Tencent Hy License, Version 1.0（自定义协议；非 Apache-2.0） [6]

## 发布概况、模态支持与部署生态

腾讯混元于 **2026 年 12 月 24 日**发布了 **Tencent Hy4.1 Flash**（`tencent/Hy4.1-flash`），作为此前 Hy4 flash 模型的迭代版本，重点针对日常办公编辑、前端开发以及计算机操控任务（如网页浏览、表单填写与文件整理）进行了升级。[3][5][7][10] 该模型原生接收文本与图像输入并输出文本，支持按需开启或关闭推理模式（reasoning），同时支持工具调用与结构化输出。[3][5]

除在 Hugging Face 上发布 BF16 和官方 INT4 量化权重（`tencent/Hy4.1-flash-INT4`）外，腾讯与开源社区开发者还同步发布了 GGUF 量化版本（`AngelSlim/Hy4.1-flash-GGUF`）、**vLLM** 推理部署方案以及 **SGLang** 使用指南（cookbook）。[1][2][8][9]

## 模型架构、Engram 记忆与本地部署要求

根据官方 GitHub `README.md` 与 `config.json` 文件，Hy4.1 Flash 延续了 **42 层语言主干网络**（包含 1 个稠密前馈层 + 41 个 MoE 层，隐藏层维度为 3,072，词表大小为 120,832），各层通过恒等超连接（identity Hyper-Connections，`iHC`）相连。[5][10] 与 Hy4 相比，腾讯列出了三项关键架构设计：**混合注意力机制**（IndexPool 压缩稀疏注意力与滑动窗口注意力按 1:3 交替排列）、**LatentMoE**（**512 个路由专家中激活 16 个**，外加 1 个共享专家），以及通过多头哈希查找检索的 **Engram n-gram 嵌入记忆**。[5]

| 组件 | 公布参数量 | 作用 / 说明 |
| --- | --- | --- |
| **语言主干网络 (MoE)** | 155.5B | 42 层（1 个稠密层 + 41 个 MoE 层）；每个 token **激活 11.3B** [5] |
| **Engram n-gram 记忆** | 63.5B | README 简介中四舍五入记为 64B；vLLM 中默认将**约 127 GB 记忆表**保留在主机内存中 [1][5] |
| **视觉编码器 (ViT)** | 0.43B | 改编自 `SigLIP2-So400m-Patch16-Res512`（处理视觉输入时激活） [5] |
| **DFly2.1 草稿模型** | 0.85B | 内置 5 层投机解码（speculative-decoding）草稿器，复用 KV 缓存与稀疏索引 [5] |

尽管模型权重支持 **1,048,576 token** 的上下文窗口（见于 `config.json` 与 OpenRouter），但 **vLLM 部署指南**指出，其推理示例测试的最长上下文为 `131,072` token，运行该模型必须使用**专用的 `vllm/vllm-openai:hy41-flash` Docker 镜像**（目前尚无已发布的正式版 vLLM wheel 包支持该模型），且 **127 GB 的 Engram 记忆表默认驻留在主机内存（RAM）中**，独立于 GPU 显存之外。[1][10] 在本地量化方面，`AngelSlim/Hy4.1-flash-GGUF` 提供了 `Q4_K_M`（`156.79 GiB`，总计 6.05 bpw / 不含 Engram 为 5.27 bpw）、`SPARK-4Bit`（`151.3 GiB`）、`SPARK-4Bit-Fast`（`148.6 GiB`）、`Q3_K`（`144.70 GiB`）以及 `IQ2-AH`（`125.73 GiB`）等版本。[9]

## API 定价与官方公布基准测试

在 **OpenRouter** 平台上（2026 年 12 月 26 日核实），`tencent/hy4.1-flash` 的标准 API 目录定价与 Hy4 flash 保持一致：**每百万输入 token 0.07 美元**、**每百万输出 token 0.281 美元**、**每百万缓存输入读取 token 0.003 美元**（部分供应商列出了临时促销折扣，例如腾讯云为 `$0.035 / $0.1405 / $0.0015`，DeepInfra 为 `$0.056 / $0.2248 / $0.0024`）。[3][11] OpenRouter 显示该模型上下文窗口为 `1,048,576` token，最高支持 **`65,536` 个补全输出 token**。[3]

在其 GitHub `README.md` 中，**腾讯官方自报**将 `WorkBuddy` 测试框架整合进了强化学习流程，并在 **`OSWorld 2.1` 上取得了 `74.9%` 的任务成功率**，据称比 Hy4 flash **高出 6.8 个百分点**。[5][11] 独立的第三方基准测试复现结果（如 Vals AI 或 Artificial Analysis 评测）目前尚未得到确认。[11]

## Tencent Hy License 1.0 许可协议（非 Apache-2.0）

Hy4.1 Flash **并非**以 Apache-2.0 或 MIT 许可证发布。其 `LICENSE` 文件明确声明，**`Tencent Hy License, Version 1.0`** “不是 Apache License, Version 2.0，且未获得 Apache 软件基金会（Apache Software Foundation）的背书或与其存在关联。”[6]

根据**第 10 条（附加商业条款，Additional Commercial Terms）**，经营**模型即服务（Model-as-a-Service，MaaS）**业务的运营方（即通过 API 等方式向第三方提供远程推理或微调访问服务），若满足以下**任一**门槛，在使用或继续使用该模型及其衍生作品前，必须向腾讯（`hy_partners@tencent.com`）获取**单独的书面许可**：[6]

- **收入门槛（第 10.2(a) 条）：** 在任何连续 12 个月期间内，全球合并总收入超过 **5000 万美元**（或等值货币），无论该收入是否直接来源于该模型。[6]
- **用户门槛（第 10.2(b) 条）：** 运营方提供的任何产品或服务在任何日历月内的**月活跃用户数（MAU）超过 1 亿**。[6]

**第 10.3 条（内部使用，Internal Use）**对仅限内部使用的场景予以豁免，前提是模型本身、衍生作品及其输出结果均不向第三方提供。[6]

## 待确认事项

截至 2026 年 12 月 26 日，引用来源中的以下事项仍有待确认：

- **独立基准测试：** `OSWorld 2.1`（`74.9%`）、前端开发能力表现以及 DFly2.1 的推理加速比均仅来自腾讯自身的发布材料；目前尚无经确认的独立排行榜成绩。[5][11]
- **完整 1M 上下文的推理硬件需求：** 尽管模型宣称支持 1M 上下文，但 vLLM 已发布的部署方案仅测试至 `131,072` token；在完整 1M 上下文下的显存/内存占用与延迟表现尚未确认。[1]
- **促销定价持续时间：** 引用摘要中未说明 OpenRouter 供应商临时折扣（腾讯云五折、DeepInfra 八折）的具体持续期限。[3]

## 常见问题

### Tencent Hy4.1 Flash 是基于 Apache-2.0 或 MIT 协议发布的吗？

不是。它采用自定义的 Tencent Hy License, Version 1.0 协议，其中明确声明该协议并非 Apache-2.0。第 10 条规定，连续 12 个月全球总收入超过 5000 万美元或月活跃用户超过 1 亿的 MaaS 服务提供商必须另行获取书面许可，但仅限内部使用的场景可获豁免（第 10.3 条）。 [6]

### 通过 API 调用 Tencent Hy4.1 Flash 的价格是多少？

OpenRouter 上的标准 API 目录定价为每百万输入 token 0.07 美元、每百万输出 token 0.281 美元、每百万缓存读取 token 0.003 美元，与 Hy4 flash 保持一致。截至 2026 年 12 月 26 日，部分供应商在 OpenRouter 上提供了临时促销折扣。 [3][11]

### Hy4.1 Flash 的参数量和上下文长度是多少？

该模型总参数量约为 220B（包含 155.5B MoE 主干网络、63.5B Engram 记忆、0.43B ViT 视觉编码器和 0.85B DFly2.1 草稿模型），每个 token 激活约 12B 参数（11.3B 文本 + 0.43B 视觉）。它支持 1M token（1,048,576）的上下文窗口，但 vLLM 已发布的推理部署方案目前测试至 131,072 token。 [1][5][10]

### 在本地运行 Hy4.1 Flash 需要多少硬件内存？

在 vLLM 的默认配置下，127 GB 的 Engram 记忆表独立于 GPU 显存驻留在主机内存（RAM）中，且必须使用专用 Docker 镜像（vllm/vllm-openai:hy41-flash）。社区 GGUF 量化版本的体积从 125.73 GiB（IQ2-AH）到 156.79 GiB（Q4_K_M）不等。 [1][9]

### OSWorld 2.1 上 74.9% 的得分经过独立验证了吗？

没有。OSWorld 2.1 上 74.9% 的任务成功率（较 Hy4 flash 提升 6.8 个百分点）是腾讯在 GitHub README 中自报的官方数据；独立的第三方基准评测结果尚未得到确认。 [5][11]

## 可引用的句子

- 腾讯混元于 2026 年 12 月 24 日发布了开源权重多模态 MoE 模型 Hy4.1 Flash（tencent/Hy4.1-flash），总参数量约 220B（155.5B 主干、63.5B Engram、0.43B ViT、0.85B DFly2.1；每 token 激活约 12B），上下文窗口达 1,048,576 token。 [5][7][10]
- OpenRouter 列出的标准 API 定价为每百万 token 输入 0.07 美元、输出 0.281 美元、缓存读取 0.003 美元（最大补全输出 65,536 token），与 Hy4 flash 费率一致。 [3][11]
- 腾讯自报其在 OSWorld 2.1 上的任务成功率达到 74.9%（较 Hy4 flash 提升 6.8 个百分点）；独立基准测试复现尚未确认。 [5][11]
- vLLM 部署方案指出，Hy4.1 Flash 需使用专用的 vllm/vllm-openai:hy41-flash Docker 镜像，目前已测试高达 131,072 个上下文 token，并默认将 127 GB 的 Engram 记忆表保留在主机内存中。 [1]
- Tencent Hy License, Version 1.0（非 Apache-2.0）要求连续 12 个月全球总收入超过 5000 万美元或月活跃用户（MAU）超过 1 亿的 MaaS 业务另行获取商业许可，仅限内部使用的情况可获豁免。 [6]

## 时间线

- 2026-12-24: 腾讯混元在 Hugging Face 和 GitHub 上基于 Tencent Hy License 1.0 协议发布了开源权重模型 Hy4.1 Flash（含 BF16 和 INT4 版本）。 [3][6][7][8]
- 2026-12-26: OpenRouter 上线了标准 API 定价（$0.07/$0.281/$0.003），同时相关的推理部署方案（vLLM、SGLang、AngelSlim GGUF）相继发布。 [1][2][3][9]

## 来源

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (访问于 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (访问于 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. 发布于 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (访问于 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub Repository). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (访问于 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (访问于 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (访问于 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (Model Card). Hugging Face (Tencent). 发布于 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (访问于 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (Model Card). Hugging Face (Tencent). 发布于 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (访问于 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (Quantized GGUF Builds). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (访问于 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (访问于 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. 发布于 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (访问于 2026-12-26; tier 2: academic or news)

## 引用本页

Mimirwiki. "腾讯混元 Hy4.1 Flash (Tencent Hy4.1 Flash)." 版本 42ee1abc, 2026-12-26. https://mimirwiki.com/zh/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/zh/wiki/hy4-1-flash](https://mimirwiki.com/zh/wiki/hy4-1-flash)
