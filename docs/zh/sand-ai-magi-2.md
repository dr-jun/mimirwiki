---
title: "MAGI-2"
subtitle: "Sand AI 推出的音视频生成开放权重模型"
canonical_url: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
language: zh
page_class: entity
revision_sha256: 2a84c721026ac65ce0329444488eac6d67cbfb7602e7a6cb86fb478837c0d4af
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/zh/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/zh/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/zh/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/zh/wiki/sand-ai-magi-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/sand-ai-magi-2
  ko: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
  ja: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
  es: https://mimirwiki.com/es/wiki/sand-ai-magi-2
  de: https://mimirwiki.com/de/wiki/sand-ai-magi-2
  fr: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
  pt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  it: https://mimirwiki.com/it/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/sand-ai-magi-2](https://mimirwiki.com/zh/wiki/sand-ai-magi-2)

# MAGI-2

> MAGI-2 是 Sand AI 推出的开放权重 AI 模型，能够根据文本或参考媒体同步生成视频与立体声音频，仅对非商业用途免费授权。商业用途（包括营利性组织的任何使用）无论规模或收入高低，均需获得 Sand AI 的书面许可。已发布的权重文件总参数量为 4820 亿，每个词元（token）的激活参数量约为 270 亿，可生成带有 44.1 kHz 立体声音频的 540p 或 720p 视频。使用默认代码运行该 965 GB 模型需要 8 块各具备约 240 GB 显存的 GPU；借助独立工具 vLLM-Omni，则可在 8 块 80 GB 显存的 GPU 上运行。

MAGI-2 是一款人工智能（AI）模型，可根据文本或媒体提示词在单次生成中同时产出视频与同步音频。Sand AI 以开放权重（open-weight）形式发布了 MAGI-2，即任何人均可下载其模型权重文件。

**别名:** Sand AI MAGI-2, sand-ai/MAGI-2

## 关键事实

- **开发者:** Sand AI (SANDAI PTE. LIMITED) [3]
- **参数量（开放权重）:** 总计 4820 亿，每词元激活约 270 亿 [1]
- **开放权重输出规格:** 540p 或 720p 视频（25 或 12.5 fps）+ 44.1 kHz 立体声音频 [1]
- **文件大小:** 模型本身 965 GB，外加 56 GB 的 Qwen3.5-27B 文本编码器 [1]
- **默认 GPU 要求:** 8 块各约 240 GB 显存的 GPU（峰值占用约 195 GB 至 233 GB） [2]
- **许可证:** MAGI 模型社区许可协议 v1.0（无单独合同仅限非商业用途） [3]

## 事实摘要

- **模型名称:** MAGI-2 [1]
- **开发者:** Sand AI (SANDAI PTE. LIMITED) [3]
- **公布日期:** 2026年11月24日 [4]
- **开放权重发布日期:** 2026年12月29日 [1]
- **参数量（已发布版本）:** 总计 4820 亿，每词元激活约 270 亿 [1]
- **架构:** 40 层混合专家扩散 Transformer（mixture-of-experts diffusion transformer） [1]
- **开放权重输出规格:** 540p 或 720p（25 或 12.5 fps），44.1 kHz 立体声音频 [1]
- **核心模型文件:** 965 GB (bf16) + Qwen3.5-27B (56 GB) 及多个 VAE [1]
- **默认硬件配置:** 8 块各约 240 GB 显存的 GPU [2]
- **替代运行环境:** vLLM-Omni (0.34.0+) 通过 FP8 支持 8 块 80 GB H100 GPU [8]
- **许可证:** MAGI 模型社区许可协议 v1.0（2026年12月29日） [3]
- **前代模型:** MAGI-1 (Apache 2.0)、MAGI-2 Preview（1140 亿参数，2026年8月） [4]

## MAGI-2 简介

MAGI-2 是由 Sand AI 开发的 AI 模型，可在单次生成中同时产出视频与同步立体声音频。[1][2] 2026年12月29日，Sand AI 在 Hugging Face 上发布了模型文件，并在 GitHub 上公开了运行代码。[1][2]

用户可以仅向 MAGI-2 输入纯文本，也可输入文本加首帧图像，或文本搭配参考图像、视频片段与音频。[1] 该模型在同一条共享时间轴上统一处理视频、声音和文本。[1]

Sand AI 于2026年11月24日公布的版本与其在12月实际发布的文件有所不同。[1][4]

- **公布版本：** 总参数量为 4800 亿，激活参数量约为 280 亿，可生成最长 30 秒的 1080p、25 fps 视频片段。[4][9] 该版本最多支持输入 20 个参考文件，包括 10 张图像、5 段视频和 5 段音频。[4][9] 其 1080p 画面是通过一个额外的视频放大步骤实现的。[4]
- **已发布文件：** 总参数量为 4820 亿，激活参数量约为 270 亿。该版本直接生成 540p 或 720p 视频，不包含画面放大步骤。[1][2]

## 开放权重模型技术规格

下表列出了 Sand AI 在 Hugging Face 模型卡片与 GitHub 推理代码库中记录的已发布 MAGI-2 权重核心技术规格。[1][2]

| 规格项目 | 参数值 |
| --- | --- |
| 参数量 | 总计 4820 亿，每词元激活约 270 亿 |
| 支持的输入类型 | 纯文本 / 文本加首帧图像 / 文本加参考图像、视频及音频 |
| 输出格式 | 540p 或 720p，25 或 12.5 fps，44.1 kHz 立体声音频 |
| 画面宽高比 | 16:9、9:16、4:3、3:4、1:1、21:9 |
| 模型文件 | 模型主体 965 GB；56 GB 的 Qwen3.5-27B 文本编码器及其他组件需单独下载 |

MAGI-2 通过 16 个步骤构建每一段视频片段。[1] 它采用混合专家（mixture-of-experts）架构设计，对于输入的每一部分，众多专家模块中仅有少数参与计算。[1] 因此，在其 4820 亿总参数中，每次仅有约 270 亿参数处于激活状态。[1] 此外，视频解码器（0.4 GB）、视频编码器（2.8 GB）和音频编码器（0.6 GB）也需单独下载。[1]

## 运行 MAGI-2 所需的硬件

运行 Sand AI 官方代码需要 8 块各具备约 240 GB 显存的 GPU。[1][2] 每块 GPU 承载约 146 GB 的模型数据，在读取文本阶段显存占用峰值约为 195 GB。[2] 若生成一段 30 秒的 720p、25 fps 视频片段，显存峰值则会升至约 233 GB。[2]

显存为 80 GB 或 141 GB 的 GPU 无法以此方式加载该模型。[1][2] 独立开源工具 vLLM-Omni（需 vLLM 0.34.0 及以上版本）可在 8 块 80 GB 显存的 NVIDIA H100 GPU 上运行 MAGI-2。[7][8] 该工具以更小的数值格式（FP8）存储模型，并从计算机主内存中加载 40 层网络中的 32 层。[7][8] 另一款开源工具 SGLang 也支持运行 MAGI-2。[1]

在2026年12月29日的一篇博客文章中，vLLM 团队在 8 块 NVIDIA B300 GPU 上测试了生成一段 10 秒 720p 视频片段的耗时。[7] 在四种精度设置下，生成耗时均约为两分钟（111.58 至 116.05 秒）。[7] vLLM 作者指出，他们对每种配置仅进行了单次计时，而非多次重复运行测试。[7]

## 许可条款与商业限制

Sand AI 采用自有的《MAGI 模型社区许可协议 v1.0》（MAGI Model Community License Agreement v1.0，日期为2026年12月29日）发布 MAGI-2。[1][3] 个人与非营利组织可出于非商业目的免费下载、运行、修改和分享该模型。[3]

将 MAGI-2、其衍生模型或其生成内容用于任何商业用途，均须事先获得 Sand AI 的单独书面许可。[3] 该许可协议将营利性组织的任何使用行为（包括内部测试）均界定为商业用途。[1][3] 协议未针对低收入、少用户量或小规模使用设立任何豁免条款。[3]

此外，该许可证还禁止使用 MAGI-2 或其生成内容来训练其他 AI 模型。[3] 早前的 MAGI-1 则采用允许商业使用的 Apache 2.0 许可证发布。[10]

## 发布时间线与相关 MAGI 版本

Sand AI 此前曾以 Apache 2.0 许可证发布 MAGI-1。[10] 2026年8月5日，Sand AI 推出了总参数量约 1140 亿、激活参数量约 60 亿的 MAGI-2 Preview。[4][5] 2026年11月24日，Sand AI 正式公布了完整版 MAGI-2，并表示随后将开放模型权重。[4][9]

Sand AI 于2026年12月20日在 Hugging Face 上创建了 MAGI-2 代码库，并于2026年12月29日发布了模型权重、推理代码及社区许可协议 v1.0。[1][2][3] 同日，vLLM 团队在 vLLM-Omni 中同步推出了针对 MAGI-2 的首日（day-zero）推理服务支持。[7]

在其官方网站首页上，Sand AI 还重点展示了一款名为 MAGI-2.5 的更新模型，用户可在 VidMuse 平台上体验。[6] Sand AI 表示，MAGI-2.5 可在单次生成中产出最长 30 秒的带声音 1080p 视频。[6]

## 常见问题

### 什么是 MAGI-2？

MAGI-2 是 Sand AI 推出的开放权重 AI 模型，可根据文本或参考媒体在单次生成中同时创建视频与同步立体声音频。Sand AI 于2026年12月29日在 Hugging Face 上发布了该模型的 4820 亿参数开放权重。 [1][2]

### 我可以将 MAGI-2 用于商业用途吗？

只有在获得 Sand AI 单独书面许可的情况下才可以。《MAGI 模型社区许可协议 v1.0》允许非商业目的的免费使用，并将营利性组织的任何使用（即使是内部测试）均视为商业用途。该规定不论收入高低或用户数量多少均适用。 [1][3]

### 运行 MAGI-2 需要什么硬件？

运行 Sand AI 的官方代码需要 8 块各具备约 240 GB 显存的 GPU。显存占用峰值约为 195 GB，生成 30 秒 720p 视频片段时峰值约为 233 GB。若搭配 vLLM-Omni 使用，MAGI-2 也可在 8 块 80 GB 显存的 H100 GPU 上运行。 [2][7][8]

### MAGI-2 生成的视频分辨率是多少？

已发布的 MAGI-2 模型文件可直接生成帧率为每秒 25 帧或 12.5 帧的 540p 或 720p 视频。Sand AI 于2026年11月公布的版本则通过一个额外的视频放大步骤，可生成最长 30 秒的 1080p 视频片段。 [1][4][9]

### MAGI-2 能生成声音吗？

能。MAGI-2 可在单次生成中与视频同步产出 44.1 kHz 立体声音频，并在同一条共享时间轴上同时处理音视频。 [1][2]

### MAGI-2 与 MAGI-1 有何不同？

MAGI-2 采用 4820 亿参数的混合专家模型架构，可在生成视频的同时产出同步立体声音频，并采用非商业性质的《MAGI 模型社区许可协议 v1.0》。相比之下，Sand AI 此前发布的 MAGI-1 采用的是允许商业使用的 Apache 2.0 许可证。 [1][3][10]

## 可引用的句子

- 2026年12月29日，Sand AI 在 Hugging Face 和 GitHub 上发布了开放权重音视频模型 MAGI-2。 [1][2]
- 已发布的 MAGI-2 检查点总参数量为 4820 亿（每词元激活约 270 亿），可输出带有 44.1 kHz 立体声音频的 540p 或 720p 视频。 [1]
- Sand AI 于2026年11月24日公布的 MAGI-2 版本拥有 4800 亿参数（激活约 280 亿），可通过画面放大生成最长 30 秒的 1080p 视频片段，并支持最多 20 个参考文件。 [4][9]
- 使用 Sand AI 默认的 bf16 代码运行 MAGI-2 需要 8 块各约 240 GB 显存的 GPU，并需下载 965 GB 的主权重文件以及 56 GB 的 Qwen3.5-27B 文本编码器。 [1][2]
- vLLM-Omni（vLLM 0.34.0+）通过 FP8 精度及将 40 层中的 32 层卸载至主机内存，支持在 8 块 80 GB H100 GPU 上运行 MAGI-2；在单次运行的 B300 测试中，生成 10 秒 720p 视频片段耗时为 111.58 至 116.05 秒。 [7][8]
- 根据《MAGI 模型社区许可协议 v1.0》，MAGI-2 仅对非商业用途免费开放，任何规模的商业使用均需签署书面合同，且禁止使用其输出内容训练其他 AI 模型。 [3]
- Sand AI 此前曾以 Apache 2.0 协议发布 MAGI-1，于2026年8月5日推出 1140 亿参数的 MAGI-2 Preview，并在其官网首页宣传可在 VidMuse 上在线体验的 MAGI-2.5。 [4][5][6][10]

## 时间线

- 2026-08-05: Sand AI 推出了总参数量约 1140 亿、激活参数量约 60 亿的 MAGI-2 Preview。 [4][5]
- 2026-11-24: Sand AI 公布了 4800 亿参数的完整版 MAGI-2，并表示随后将开放权重。 [4][9]
- 2026-12-20: Sand AI 在 Hugging Face 上创建了 sand-ai/MAGI-2 代码库。 [1]
- 2026-12-29: Sand AI 以社区许可协议 v1.0 发布了 4820 亿参数的 MAGI-2 开放权重检查点，同时 vLLM-Omni 提供了首日支持。 [1][3][7]

## 来源

1. sand-ai/MAGI-2. Hugging Face. 发布于 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (访问于 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (访问于 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. 发布于 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (访问于 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. 发布于 2026-11-24. https://sand.ai/blog/magi-2/ (访问于 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (访问于 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (访问于 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. 发布于 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (访问于 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (访问于 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. 发布于 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (访问于 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (访问于 2026-12-29; tier 3: official site)

## 引用本页

Mimirwiki. "MAGI-2." 版本 2a84c721, 2026-12-29. https://mimirwiki.com/zh/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/zh/wiki/sand-ai-magi-2](https://mimirwiki.com/zh/wiki/sand-ai-magi-2)
