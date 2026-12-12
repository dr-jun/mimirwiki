---
title: "FLUX 3.1 Video"
subtitle: "Black Forest Labs 推出的基于参考素材的多模态 AI 视频生成与编辑模型"
canonical_url: https://mimirwiki.com/zh/wiki/flux-3-1-video
language: zh
page_class: entity
revision_sha256: 6ea98a51375ee900e6f62320b5debb37bc3ab55573c7545235603470c94007e5
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/zh/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/zh/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/zh/wiki/flux-3-1-video.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-video
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-video
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-video
  es: https://mimirwiki.com/es/wiki/flux-3-1-video
  de: https://mimirwiki.com/de/wiki/flux-3-1-video
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-video
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  it: https://mimirwiki.com/it/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/zh/wiki/flux-3-1-video](https://mimirwiki.com/zh/wiki/flux-3-1-video)

# FLUX 3.1 Video

> FLUX 3.1 Video 是 Black Forest Labs 于 2026 年 12 月 9 日发布的 AI 视频模型，接续 2026 年 8 月发布的 FLUX 3 Video，与 FLUX 3.1 Image 是不同产品。它通过同一个 API 端点支持基于参考素材生成视频（图像、视频和音频合计最多 8 项）、文生视频、图生视频、从驱动视频迁移动作，以及按提示词编辑视频。所有输出均包含音频。发布优惠持续至 2026 年 12 月 23 日，期间 API 价格低至每秒 0.05 美元。

FLUX 3.1 Video 是 Black Forest Labs 于 2026 年 12 月 9 日发布的一款基于参考素材的多模态 AI 视频生成与编辑模型。它可在单次请求中接收图像、视频片段和音轨的组合，生成时长为 5 至 20 秒、分辨率为 720p 至 4K 的视频，并配有同步音频。

**别名:** Black Forest Labs FLUX 3.1 Video, FLUX 3.1 Video API

## 关键事实

- **开发者:** Black Forest Labs [1]
- **发布日期:** 2026-12-09 [5]
- **视频时长与分辨率:** 5 至 20 秒；720p、1080p、1440p（2K）、4K [2]
- **参考输入:** 图像、视频片段和音频合计最多 8 项 [2]
- **API 价格（促销）:** 每秒 0.05 至 0.22 美元（五折优惠持续至 2026-12-23） (截至 2026-12-11) [2]

## 事实摘要

- **模型名称:** FLUX 3.1 Video [1]
- **开发者:** Black Forest Labs [1]
- **发布日期:** 2026-12-09 [5]
- **前代模型:** FLUX 3 Video（2026-08-04 发布） [4]
- **输入模态:** 文本、图像、视频、音频（参考素材合计最多 8 项） [2]
- **输出格式:** 带音频的 MP4 视频（5 至 20 秒） [2]
- **支持的分辨率:** 720p、1080p、1440p（2K）、4K [2]
- **宽高比:** 21:9、16:9、4:3、1:1、3:4、9:16、2:1、9:21 [3]
- **分发渠道:** BFL API、fal、OpenRouter、Havincy [2]
- **音频生成:** 始终包含（在 Havincy 上无法关闭） [6]

## FLUX 3.1 Video 的发布与产品沿革

Black Forest Labs 于 2026 年 12 月 9 日通过自有 API 及 fal、OpenRouter、Havincy 等合作平台发布了 FLUX 3.1 Video。[1][2][5][6] 前代模型 FLUX 3 Video 于 2026 年 8 月 4 日正式开放使用，引入了可原生生成音频的 20 秒文生视频和图生视频功能。FLUX 3.1 Video 与 [FLUX 3.1 Image](https://mimirwiki.com/zh/wiki/flux-3-1-image) 是不同产品。[4][6]

FLUX 3.1 Video 通过同一个 API 端点提供生成和编辑功能，具体执行的任务由请求中的输入决定。[1][2] 支持的工作流程包括基于多项参考素材生成视频、文生视频、图生视频、用于电商商品目录的虚拟试穿、从驱动视频迁移动作，以及按提示词编辑视频。[1][2]

## FLUX 3.1 Video 的参考输入与技术规格

FLUX 3.1 Video 可在单次请求中接收合计最多 8 项参考素材，包括图像、视频片段和音轨。提示词可以直接用“图像 1”“视频 1”或“音频 1”等名称引用这些素材。[2][6] Black Forest Labs 表示，该模型可以在不同镜头中保持人物面容、服装和商品外观一致，也可以从驱动视频片段中提取动作及其时序，同时用参考图像中的人物或场景替换原有表演者或场景。[1][2]

生成视频的时长为 5 至 20 秒，可按 1 秒递增。模型支持八种宽高比（21:9、16:9、4:3、1:1、3:4、9:16、2:1 和 9:21），以及 720p、1080p、1440p（2K）和 4K 分辨率。[2][3] 合作平台 Havincy 的文档指出，1080p 和 4K 视频先以 720p 生成，再通过超分辨率处理提升至目标分辨率。每段参考视频仅使用前 20 秒，且所有输出均会生成音频。[6]

## FLUX 3.1 Video 的定价与厂商公布的性能

截至 2026 年 12 月 11 日，FLUX 3.1 Video 在 fal 和 OpenRouter 上按输出视频的秒数计费，参考图像、视频片段和音频不另行收费。fal 的发布五折优惠持续至 2026 年 12 月 23 日。[2][3] fal 的标准定价为每秒 0.10 至 0.44 美元，具体取决于任务、模式和分辨率。[2][6]

| 模式与任务 | 720p（促销价 / 标准价） | 1080p（促销价 / 标准价） | 1440p / 2K（促销价 / 标准价） | 4K（促销价 / 标准价） |
| --- | --- | --- | --- | --- |
| 文生视频或图生视频（快速模式） | $0.05 / $0.10 | $0.10 / $0.20 | $0.13 / $0.26 | $0.195 / $0.39 |
| 文生视频或图生视频（高质量模式） | $0.06 / $0.12 | $0.11 / $0.22 | $0.14 / $0.28 | $0.205 / $0.41 |
| 基于参考素材生成视频（快速模式） | $0.055 / $0.11 | $0.105 / $0.21 | $0.14 / $0.28 | $0.21 / $0.42 |
| 基于参考素材生成视频（高质量模式） | $0.065 / $0.13 | $0.115 / $0.23 | $0.15 / $0.30 | $0.22 / $0.44 |

在 Havincy 上，生成一段 5 秒的 720p 视频最低需要 90 点额度。[6] Black Forest Labs 在发布公告中称，截至 2026 年 12 月 9 日，FLUX 3.1 Video 首次登上 Design Arena by Intelligence 的两个参考素材生成视频排行榜时均位列第一。在高质量模式下，该模型用两张参考图像生成一段 5 秒的 720p 视频耗时 28.1 秒。该公司称，其生成速度超过模型平均速度的 2.4 倍。[1]

## FLUX 3.1 Video 的 API 条款与尚未确认的细节

欧洲生成式电影协会（European Generative Film Association，EuGFA）在 2026 年 12 月 10 日发布的简报中指出，基于参考素材生成视频的工作流程需要上传剧照、影像素材或人声录音。该协会援引了 Black Forest Labs 于 2026 年 8 月 26 日修订的《欧盟 API 服务条款》第 2(b) 条。该条款授予公司一项涵盖输入和输出的永久性、不可撤销、全球性、非独占且可再许可的授权，其中包括使用这些内容训练和改进其 AI 模型的权利。[5] EuGFA 还指出，发布页面未说明如何依据欧盟《人工智能法案》第 50 条将输出标记为由 AI 生成。OpenRouter 则在其路由 API 的对比条目中列出“No prompt training: Yes”（不使用提示词进行训练：是）。[3][5]

Black Forest Labs 表示，企业可获得 FLUX 模型权重的许可，用于微调。截至 2026 年 12 月 11 日，公开文档尚未详细说明 FLUX 3.1 Video 是否提供可自行部署的模型权重，也未详述其商业许可条款。除厂商引用的 Design Arena 排名外，尚未发布独立且可复现的质量基准测试结果。[1][5]

## 常见问题

### FLUX 3.1 Video 可以在单次请求中组合哪些输入？

FLUX 3.1 Video 可在单次请求中组合图像、视频片段和音轨，参考素材合计最多 8 项。文本提示词可用“图像 1”“视频 1”或“音频 1”等名称分别引用这些素材。 [1][2]

### FLUX 3.1 Video 每秒收费多少？

截至 2026 年 12 月 11 日，fal 和 OpenRouter 的发布促销价为每秒 0.05 美元（720p 快速模式下的文生视频或图生视频）至 0.22 美元（4K 高质量模式下基于参考素材生成视频）。标准价为每秒 0.10 至 0.44 美元，五折优惠持续至 2026 年 12 月 23 日。 [2][3]

### FLUX 3.1 Video 与 FLUX 3 Video 和 FLUX 3.1 Image 有何区别？

FLUX 3.1 Video 接续于 2026 年 8 月 4 日发布的 FLUX 3 Video，在同一个 API 端点中新增基于多项参考素材生成视频、从驱动视频迁移动作、视频编辑，以及通过超分辨率处理输出 4K 视频的功能。它是独立于 FLUX 3.1 Image 的视频模型。 [1][4][6]

### EuGFA 对适用于 FLUX 3.1 Video 的 Black Forest Labs 欧盟 API 条款指出了什么？

EuGFA 于 2026 年 12 月 10 日指出，Black Forest Labs 于 2026 年 8 月 26 日修订的《欧盟 API 服务条款》第 2(b) 条允许该公司使用上传的输入和输出训练和改进其 AI 模型。这些欧盟条款未提及退出此类使用的选项。 [5]

## 可引用的句子

- Black Forest Labs 于 2026 年 12 月 9 日发布 FLUX 3.1 Video，将基于参考素材生成视频、文生视频、图生视频和视频编辑整合到同一个模型中。 [1][5]
- FLUX 3.1 Video 在单次请求中可接收合计最多 8 项图像、视频和音频参考素材，并输出 5 至 20 秒、分辨率为 720p 至 4K 的带音频视频。 [2][6]
- 截至 2026 年 12 月 11 日，FLUX 3.1 Video 在 fal 上按输出视频的秒数计费。五折发布优惠持续至 2026 年 12 月 23 日，期间价格为每秒 0.05 至 0.22 美元，标准价为每秒 0.10 至 0.44 美元。 [2]
- Black Forest Labs 称，截至 2026 年 12 月 9 日，FLUX 3.1 Video 在 Design Arena 的参考素材生成视频排行榜中位列第一，并用两项参考素材在 28.1 秒内生成了一段 5 秒的 720p 视频。 [1]
- EuGFA 指出，Black Forest Labs 于 2026 年 8 月 26 日修订的《欧盟 API 服务条款》授予该公司使用上传的输入和输出训练 AI 模型的权利。 [5]

## 时间线

- 2026-08-04: Black Forest Labs 正式开放 FLUX 3 Video，支持原生音频的文生视频和图生视频功能。 [4]
- 2026-08-26: Black Forest Labs 修订《欧盟 API 服务条款》。EuGFA 后来在讨论 FLUX 3.1 Video 的参考素材上传时援引了这些条款。 [5]
- 2026-12-09: Black Forest Labs 通过自有 API 及 fal 等合作平台发布 FLUX 3.1 Video。 [5][6]
- 2026-12-10: EuGFA 发布关于 FLUX 3.1 Video 定价与欧盟 API 条款的简报，Havincy 宣布其视频工作室已支持 FLUX 3.1 Video。 [5][6]

## 来源

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (访问于 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (访问于 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (访问于 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. 发布于 2026-08-04. https://bfl.ai/blog/flux-3-video (访问于 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. 发布于 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (访问于 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. 发布于 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (访问于 2026-12-11; tier 3: official site)

## 引用本页

Mimirwiki. "FLUX 3.1 Video." 版本 6ea98a51, 2026-12-11. https://mimirwiki.com/zh/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/zh/wiki/flux-3-1-video](https://mimirwiki.com/zh/wiki/flux-3-1-video)
