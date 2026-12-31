---
title: "Qwen-Image-3.5"
subtitle: "阿里巴巴用于生成与编辑图像的 AI 模型：定价与限制"
canonical_url: https://mimirwiki.com/zh/wiki/qwen-image-3-5
language: zh
page_class: entity
revision_sha256: b06ef55921a2ae066ebb2b14ef04158f982109cf39e52b151f7e59d5a78cb9d0
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/qwen-image-3-5.md
  txt: https://mimirwiki.com/zh/wiki/qwen-image-3-5.txt
  json: https://mimirwiki.com/zh/wiki/qwen-image-3-5.json
  jsonld: https://mimirwiki.com/zh/wiki/qwen-image-3-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen-image-3-5
  ko: https://mimirwiki.com/ko/wiki/qwen-image-3-5
  ja: https://mimirwiki.com/ja/wiki/qwen-image-3-5
  es: https://mimirwiki.com/es/wiki/qwen-image-3-5
  de: https://mimirwiki.com/de/wiki/qwen-image-3-5
  fr: https://mimirwiki.com/fr/wiki/qwen-image-3-5
  pt: https://mimirwiki.com/pt/wiki/qwen-image-3-5
  ru: https://mimirwiki.com/ru/wiki/qwen-image-3-5
  it: https://mimirwiki.com/it/wiki/qwen-image-3-5
  hi: https://mimirwiki.com/hi/wiki/qwen-image-3-5
  ar: https://mimirwiki.com/ar/wiki/qwen-image-3-5
---

> Canonical page: [https://mimirwiki.com/zh/wiki/qwen-image-3-5](https://mimirwiki.com/zh/wiki/qwen-image-3-5)

# Qwen-Image-3.5

> Qwen-Image-3.5 是阿里巴巴于 2026 年 12 月 30 日发布的图像生成与编辑 AI 模型，在阿里云新加坡国际站（Singapore International）层级定价为每张 1K 输出图像 0.012 美元、每张输入照片 0.008 美元。用户可在单次请求中合并最多 10 张照片，并输出透明背景。阿里巴巴声称未编辑区域在超过 100 次编辑后仍保持不变，但该说法目前尚无独立验证。阿里巴巴尚未发布模型权重，因此用户无法在本地安装运行。

Qwen-Image-3.5 是阿里巴巴于 2026 年 12 月 30 日发布的用于生成与编辑图像的 AI 模型。用户可通过文本描述场景来生成新图像，或传入现有照片并附上文字指令对其进行修改。阿里云以托管 API 而非可下载文件的形式提供 Qwen-Image-3.5。

**别名:** Qwen Image 3.5, qwen-image-3.5

## 关键事实

- **发布日期:** 2026 年 12 月 30 日 [1]
- **开发商:** 阿里巴巴（阿里云百炼 / Alibaba Cloud Model Studio） [1]
- **新加坡国际站价格:** 输入 0.008 美元，1K 输出每张 0.012 美元，2K 输出每张 0.024 美元 (截至 2026-12-30) [1]
- **最大参考输入数量:** 单次请求最多 10 张输入图像 (截至 2026-12-30) [1]
- **开放权重:** 仅限闭源 API；模型权重未公开发布 (截至 2026-12-31) [5]
- **发布首日编辑排名:** Artificial Analysis 第 5 名（Elo 1,197）；Arena 并列第 3 名（1,481） (截至 2026-12-30) [6]

## 事实摘要

- **开发商:** 阿里巴巴（通义千问 / Qwen 团队） [5]
- **服务平台:** 阿里云百炼（Alibaba Cloud Model Studio） [1]
- **发布日期:** 2026 年 12 月 30 日 [1]
- **模型 ID:** qwen-image-3.5 [1]
- **分发方式:** 仅限托管 API（未发布权重） (截至 2026-12-31) [5]
- **输入价格（新加坡国际站）:** 每张输入图像 0.008 美元 (截至 2026-12-30) [1]
- **输出价格（新加坡国际站）:** 每张图像 0.012 美元（1K）/ 0.024 美元（2K） (截至 2026-12-30) [1]
- **输出价格（全球及北京）:** 每张图像 0.011307 美元（1K）/ 0.022613 美元（2K） (截至 2026-12-30) [1]
- **最高输出规格:** 2K（约 2,048 像素） (截至 2026-12-30) [2]
- **单次调用参考图像数量:** 1 至 10 张图像 (截至 2026-12-30) [2]
- **透明背景:** 通过 force_rgba 支持（与 consistent_edit 互斥） (截至 2026-12-30) [2]
- **反向提示词:** 不支持 (截至 2026-12-30) [1]
- **速率限制:** 每分钟 60 次请求；10 个并发异步任务 (截至 2026-12-30) [1]
- **输出 URL 保留时长:** 24 小时 (截至 2026-12-30) [2]

## 什么是 Qwen-Image-3.5

Qwen-Image-3.5 是阿里巴巴于 2026 年 12 月 30 日发布的统一图像生成与编辑 AI 模型。[1] 用户提供文字描述即可生成新图片，或提供现有照片并附上文本指令以对其进行编辑。[1][2]

阿里巴巴于 2026 年 12 月 30 日将 Qwen-Image-3.5 添加至阿里云百炼（Alibaba Cloud Model Studio）新发布模型列表。[3] 开发者通过 API（即其他软件向托管模型发送请求的方式）调用该模型。[2] 输出分辨率分为 1K（单边约 1,024 像素）和 2K（单边约 2,048 像素）两档。[1][2]

## Qwen-Image-3.5 API 定价与费用示例

截至 2026 年 12 月 30 日，阿里云百炼对每张输入照片和每张生成的输出图像分别计费。[1] 下表按部署范围列出了官方单张图像费率。[1]

| 范围 | 输入照片（每张） | 1K 输出（每张） | 2K 输出（每张） |
| --- | --- | --- | --- |
| 新加坡，国际站（Singapore, International） | $0.008 | $0.012 | $0.024 |
| 全球（新加坡、弗吉尼亚、香港、法兰克福、东京） | $0.007067 | $0.011307 | $0.022613 |
| 中国（北京） | $0.007067 | $0.011307 | $0.022613 |

由于每一轮编辑都会将一张输入图像重新送回模型，多次重复编辑会在每一轮都收取输入费用。[2][6] 下表展示了 OrcaRouter 根据截至 2026 年 12 月 30 日的新加坡国际站费率计算的示例总费用。[6]

| 任务 | 预估费用 |
| --- | --- |
| 根据文本生成一张 1K 图像 | $0.012 |
| 将一张照片编辑为 1K 输出 | $0.020 |
| 将 10 张照片合并为一张 2K 输出 | $0.104 |
| 对一张照片连续编辑 100 次（1K） | 约 $2.00 |

第三方平台也以各自的费率提供 Qwen-Image-3.5。[5] Venice.ai 对 1K 输出图像收费 0.02 美元起，2K 图像收费 0.03 美元起，编辑时每张输入照片另加 0.01 美元。[5]

## Qwen-Image-3.5 的功能

阿里云文档列出了 Qwen-Image-3.5 在图像生成与编辑方面的五项主要功能。[1][2]

- **多图融合：** 用户可在单次请求中提交 1 至 10 张参考照片，以组合人物、产品、背景和风格。[1][2]
- **局部编辑控制：** 用户可通过区域选择、蒙版（masks）和画笔标注来指定编辑区域。[1]
- **透明背景：** 开启 `force_rgba` 可生成透明背景，即空白背景，使产品、标志或图标能够干净地叠加在其他图形之上。[1][2]
- **迭代编辑：** 开启 `consistent_edit` 会将模型切换至迭代编辑模式，用于连续多次修改同一张图片。[2]
- **多语言图像内文字：** 该模型可在图像内部渲染数十种语言的文字。[1]

OrcaRouter 的发布报道列出了图像内文字支持的十种语言：中文、英语、日语、韩语、西班牙语、葡萄牙语、德语、法语、阿拉伯语和印地语。[6] 阿里巴巴声称 Qwen-Image-3.5 在超过 100 轮连续编辑中仍能保持像素级一致性，但目前尚无独立验证结果发表。[1][6]

`force_rgba` 和 `consistent_edit` 默认均处于关闭状态，且用户无法在同一次请求中同时启用这两个选项。[2] 生成图像的 URL 有效期为 24 小时，因此用户必须及时下载文件。[2] 可见水印默认关闭。[2]

## Qwen-Image-3.5 的限制与访问方式

截至 2026 年 12 月 31 日，阿里云与第三方评测人员记录了 Qwen-Image-3.5 的多项技术与访问限制。[1][5][6] 最高输出规格为 2K，因此该模型无法生成 4K 输出。[1][5][6] Qwen-Image-3.5 也不支持反向提示词（negative prompts，即专门告知 AI 应排除哪些内容的独立指令）。[1][2]

阿里云在所有列出的地域均设定了每分钟 60 次请求和 10 个并发异步任务的速率限制。[1] OrcaRouter 在发布首日指出，阿里巴巴未公布 Qwen-Image-3.5 的参数规模，也未发布技术报告。[6]

阿里巴巴尚未发布模型权重（即在本地运行模型所需的文件），因此用户无法将 Qwen-Image-3.5 下载到自己的计算机上。[5][6] 相比之下，阿里巴巴通义千问团队此前曾在 Hugging Face 上依据 Qwen Research License 发布了 Qwen-Image-2.1 的权重。[4] 目前，用户可通过阿里云百炼或 Venice.ai 等第三方 API 托管服务访问 Qwen-Image-3.5。[1][3][5]

## Qwen-Image-3.5 发布首日排名

独立盲测投票排行榜于 2026 年 12 月 30 日公布了 Qwen-Image-3.5 的初步排名，投票者在盲测中对未标注来源的图像进行并排对比。[6] 声明自身不销售 Qwen-Image-3.5 的 AI 模型路由服务商 OrcaRouter 报道了截至 2026 年 12 月 30 日的发布首日数据如下。[6]

| 排行榜 | 类别 | 排名 | 得分 |
| --- | --- | --- | --- |
| Artificial Analysis | 图像编辑（Image Editing） | 第 5 名 | 1,197 |
| Artificial Analysis | 对象级编辑（Object-Level Edit：添加、移除、替换） | 第 1 名 | 1,231 |
| Artificial Analysis | 文生图（Text-to-Image） | 第 8 名 | 1,190 |
| Arena | 单图编辑（Single-Image Edit） | 并列第 3 名 | 1,481 |
| Arena | 多图编辑（Multi-Image Edit） | 第 4 名 | 1,476 |
| Arena | 文生图（Text-to-Image） | 第 8 名 | - |

Artificial Analysis 与 Arena 的得分采用了不同的投票群体和计分尺度，因此读者无法直接对比两者的数值分数。[6] 在 Artificial Analysis 上，发布首日的图像编辑排名基于约 6,000 张选票，约为早期领先模型票数的三分之一，这意味着随着更多选票汇入，排名可能会发生变化。[6]

## 常见问题

### 什么是 Qwen-Image-3.5？

Qwen-Image-3.5 是阿里巴巴于 2026 年 12 月 30 日发布的托管 AI 模型，用于根据文本生成图像以及编辑现有照片。用户可通过阿里云百炼在单次请求中提交最多 10 张参考照片，并生成带有透明背景的图像。 [1][2]

### Qwen-Image-3.5 每张图像的费用是多少？

截至 2026 年 12 月 30 日，在阿里云新加坡国际站范围内，Qwen-Image-3.5 每张 1K 输出图像收费 0.012 美元，每张 2K 输出图像收费 0.024 美元，每张输入照片收费 0.008 美元。将一张照片编辑为 1K 图像的费用为 0.020 美元；全球或北京范围收费为每次输入 0.007067 美元、每张 1K 输出 0.011307 美元。 [1][6]

### Qwen-Image-3.5 能生成透明背景吗？

Qwen-Image-3.5 可通过启用 force_rgba 选项生成四通道 RGBA 输出，从而实现透明背景。用户不能在同一次 API 请求中同时开启 force_rgba 和 consistent_edit 选项，且这两个选项默认均为关闭状态。 [1][2]

### 我可以下载 Qwen-Image-3.5 并在自己的电脑上运行吗？

用户无法下载 Qwen-Image-3.5 在本地运行，因为截至 2026 年 12 月 31 日，阿里巴巴尚未公开发布其模型权重。与早期的 Qwen-Image-2.1 模型不同，该模型目前仅通过阿里云百炼和 Venice.ai 等托管 API 提供。 [4][5][6]

### Qwen-Image-3.5 在多次编辑后能保持照片其余部分不变吗？

阿里巴巴声称，在使用 consistent_edit 时，Qwen-Image-3.5 能在超过 100 轮连续编辑中保持未修改区域的一致性。该数据是阿里巴巴在发布演示中自行提出的说法，截至 2026 年 12 月 30 日，尚无独立的多轮基准测试对此加以验证。 [1][2][6]

### 与其他图像编辑模型相比，Qwen-Image-3.5 排名如何？

截至 2026 年 12 月 30 日，Qwen-Image-3.5 在 Artificial Analysis 的图像编辑（Image Editing）榜位列第 5 名（1,197），在对象级编辑（Object-Level Edit）榜位列第 1 名（1,231）。在 Arena 上，Qwen-Image-3.5 在单图编辑（Single-Image Edit）榜并列第 3 名（1,481）。Artificial Analysis 上的这些发布首日排名基于约 6,000 张选票，随着更多投票增加，排名可能会有所变动。 [6]

## 可引用的句子

- 阿里巴巴于 2026 年 12 月 30 日在阿里云百炼上发布了作为统一图像生成与编辑 API 的 Qwen-Image-3.5。 [1][3]
- 截至 2026 年 12 月 30 日，在阿里云新加坡国际站范围内，Qwen-Image-3.5 的收费标准为每张输入图像 0.008 美元、每张 1K 输出图像 0.012 美元以及每张 2K 输出图像 0.024 美元。 [1]
- Qwen-Image-3.5 单次请求接受 1 至 10 张参考图像，最高输出限制为 2K 分辨率，不支持反向提示词，并将账户速率限制为每分钟 60 次请求。 [1][2]
- Qwen-Image-3.5 支持通过 force_rgba 输出透明 RGBA 图像，并支持通过 consistent_edit 进行连续编辑，但这两个参数互斥，且生成的 URL 会在 24 小时后过期。 [2]
- 阿里巴巴声称 Qwen-Image-3.5 可在超过 100 轮连续编辑中维持像素级一致性，截至 2026 年 12 月 30 日，这一厂商说法尚无独立验证。 [1][6]
- 截至 2026 年 12 月 31 日，阿里巴巴尚未发布 Qwen-Image-3.5 的权重，而早期的 Qwen-Image-2.1 权重已在 Hugging Face 上依据 Qwen Research License 发布。 [4][5][6]
- 截至 2026 年 12 月 30 日，OrcaRouter 报道称 Qwen-Image-3.5 在 Artificial Analysis 图像编辑榜排名第 5（1,197）、对象级编辑榜排名第 1（1,231），在 Arena 单图编辑榜并列第 3（1,481），并在两个排行榜的文生图类别中均排名第 8。 [6]

## 时间线

- 2026-12-30: 阿里巴巴在阿里云百炼及第三方 API 平台上发布 Qwen-Image-3.5。 [1][3][5]

## 来源

1. qwen-image-3.5. Alibaba Cloud. 发布于 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5 (访问于 2026-12-31; tier 3: official site)
2. Qwen-Image image generation and editing text-to-image image-to-image API calling methods. Alibaba Cloud. 发布于 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference (访问于 2026-12-31; tier 3: official site)
3. Explore Qwen3, Wan2.6 & Latest Models on Model Studio. Alibaba Cloud. 发布于 2026-12-31. https://www.alibabacloud.com/help/en/model-studio/newly-released-models (访问于 2026-12-31; tier 3: official site)
4. Qwen/Qwen-Image-2.1 · Hugging Face. Qwen. https://huggingface.co/Qwen/Qwen-Image-2.1 (访问于 2026-12-31; tier 3: official site)
5. Qwen Image 3.5: Pricing, Specs & Access | Venice. Venice.ai. https://venice.ai/models/qwen-image-3-5 (访问于 2026-12-31; tier 2: academic or news)
6. Qwen-Image-3.5 Lands at #5 in Image Editing on Artificial Analysis. OrcaRouter. 发布于 2026-12-30. https://www.orcarouter.ai/blog/qwen-image-3-5-launch-image-editing-rank (访问于 2026-12-31; tier 2: academic or news)

## 引用本页

Mimirwiki. "Qwen-Image-3.5." 版本 b06ef559, 2026-12-31. https://mimirwiki.com/zh/wiki/qwen-image-3-5
---

Canonical page: [https://mimirwiki.com/zh/wiki/qwen-image-3-5](https://mimirwiki.com/zh/wiki/qwen-image-3-5)
