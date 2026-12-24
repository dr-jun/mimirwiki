---
title: "Ideogram 4.6 Layerize"
subtitle: "将平面设计拆分为可编辑图层的图像分解模型与 API"
canonical_url: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
language: zh
page_class: entity
revision_sha256: 7f3dd82e94a1a952a317bd7a0569bd799f6d666f8a2a99fb7acd0d60d879433f
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize.jsonld
translations:
  en: https://mimirwiki.com/wiki/ideogram-4-6-layerize
  ko: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
  ja: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
  es: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
  de: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
  fr: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
  pt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  it: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize](https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize)

# Ideogram 4.6 Layerize

> Ideogram 4.6 Layerize 是 Ideogram 于 2026-12-22 发布的图像分解模型与 API，可将单张平面 JPEG、PNG 或 WebP 图像（最大 50 MB）拆分为补全后的背景与包含坐标及叠放顺序的透明对象图层。启用可选参数 `editable_text=true` 可将受支持的字样提取为可编辑文本图层，但不保证输出完整设计的 SVG 文件。

Ideogram 4.6 Layerize 是位于多伦多的生成式人工智能公司 Ideogram 于 2026-12-22 发布的图像分解模型与 API。它可将单张合并后的光栅图像（JPEG、PNG 或 WebP 格式，最大 50 MB）拆分为补全重构后的背景图层以及带有位置元数据的独立透明前景对象图层。默认情况下，文本仍嵌入在图像图层中；将参数设为 `editable_text=true` 时，则会将可重构的字样提取为可编辑文本图层。Ideogram 还通过其网页应用程序以及 Runware 等第三方 API 平台分发该模型。

**别名:** Ideogram Layerize, Ideogram 4.6

## 关键事实

- **发布日期:** 2026-12-22 [6]
- **API 端点:** POST /v2/design/layerize/ideogram-4-6 [2]
- **最大输入文件:** 50 MB（JPEG、PNG 或 WebP） [2]
- **API 定价（api-pricing 定价表）:** /features/api-pricing 页面暂未列出（截至 2026-12-24）；模型页面标明每张图像 0.04 美元 + 每个前景图层 0.03 美元，上限为 0.94 美元 (截至 2026-12-24) [1]
- **可编辑文本默认值:** false（除非启用，否则文本保留在图像图层中） [2]

## 事实摘要

- **开发者:** Ideogram, Inc.（加拿大多伦多） [1]
- **类型:** 图像分解模型与 API [2]
- **发布日期:** 2026-12-22 [6]
- **API 端点:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **输入格式与上限:** JPEG、PNG、WebP（最大 50 MB） [2]
- **HTML 导出端点:** GET /v2/design/html/{layerize_id} [2]
- **SVG 输出:** 可用时按单文本图层提供 svg_url；不保证提供完整设计的 SVG [2]
- **API 定价状态:** api-pricing 页面无 4.6 Layerize 条目；模型页面列出每张图像 0.04 美元 + 每个前景图层 0.03 美元（封顶 0.94 美元） (截至 2026-12-24) [4]
- **第三方可用性:** Runware 模型 API 目录 (截至 2026-12-24) [5]

## Ideogram 4.6 Layerize 与 Ideogram 概述

Ideogram 4.6 Layerize 是 Ideogram, Inc. 于 2026-12-22 发布的图像分解模型，旨在无需原始分层源文件的情况下，将已完成的平面图形拆分为结构化图层。[1][6] Ideogram 将该模型定位于广告素材改编、标题翻译、海报元素重排以及从平面插图中分离对象等工作流。[1] 除 Ideogram 自身的网页应用程序和 API 外，该模型也收录于 Runware 等第三方模型 API 文档中。[1][5]

Ideogram 于 2023 年 8 月在多伦多创立，由首席执行官穆罕默德·诺鲁齐（Mohammad Norouzi）领衔的前 Google Brain 研究人员组建。[8] 2023 年 8 月，安德森·霍洛维茨（Andreessen Horowitz）与 Index Ventures 领投了 Ideogram 的种子轮融资，AIX Ventures、Golden Ventures 和 Two Small Fish Ventures 参投；奥斯勒律师事务所（Osler, Hoskin & Harcourt）与《Semiconductor Reports》报道该种子轮融资额为 2230 万美元，而《Private Equity International》则报道该笔种子轮交易金额为 1650 万美元。[7][8][9] 2024 年 3 月，据《Semiconductor Reports》报道，Ideogram 完成了由安德森·霍洛维茨领投的 8000 万美元 A 轮融资，Index Ventures、红点创投（Redpoint Ventures）、Pear VC 和 SV Angel 跟投。[8]

## Ideogram 4.6 Layerize API 规范与输出

根据 Ideogram v2 API 参考文档，请求须携带 `Api-Key` 身份验证标头，并以 `multipart/form-data` 格式发送至 `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6`。[2] 源文件可提供最大 50 MB 的 JPEG、PNG 或 WebP 图像。[2] 可选的 `prompt` 字段用于指示模型应分离或合并保留哪些对象或视觉效果（例如让瓶贴依附在瓶身上，或保留自行车的阴影）；若省略 `prompt`，模型将自动选择分层方式。[1][2]

API 规范记录了以下核心参数与输出行为：[2]

- **可编辑文本（`editable_text`）：** 默认为 `false`，将所有文字保留在光栅图像图层内。设置 `editable_text=true` 会将可重构的文本作为可编辑文本图层返回，其中包含字词内容、字体详情、排版、填充颜色及坐标；无法重建的字样则继续保留在图像图层中。[2]
- **同步与异步模式：** 默认情况下，该端点会等待处理完成并在 `data[0]` 中返回分层设计。设置 `async=true` 或提供 HTTPS `webhook_url`（采用 Ed25519 签名）会返回一个 `generation_id`，用于轮询 `GET /v2/generations/{generation_id}`。查询参数 `dry_run=true` 可在不执行生成或计费的情况下验证请求并计算价格。[2]
- **结构化图层文档（`schema_version: 1`）：** 每个完成的响应都会描述画布像素尺寸（`canvas.width`、`canvas.height`），以及按从后到前绘制顺序排列的 `layers` 数组（涵盖 `image`、`text` 和 `container` 类型），各图层使用像素边界框（`box.x`、`box.y`、`box.width`、`box.height`）和可选的旋转角度定位。[2]
- **HTML 与 SVG 导出：** 将 `data[0].layerize_id` 传入 `GET /v2/design/html/{layerize_id}` 即可下载包含图像和字体的独立 HTML 文件。单个 `text` 图层可能附带仅针对该文本图层且具有时效性的 `svg_url`；虽然响应中有时会出现代表完整设计的 `data[0].svg_url`，但 Ideogram 的 API 文档明确指出，Ideogram 4.6 不保证提供完整设计的 SVG。[2]

Ideogram 还为 `Layerize text` 维护了一个独立的 Studio 文档页面，该页面明确针对 API 中由 Ideogram 3.0 驱动的测试版纯文本提取功能，而非 Ideogram 4.6 Layerize 的完整对象与背景分解功能。[3]

## Ideogram 4.6 Layerize 定价信息

截至 2026-12-24，Ideogram 的集中式 API 定价表（`ideogram.ai/features/api-pricing`）尚未列出 `/v2/design/layerize/ideogram-4-6` 的对应条目。[4] 该定价表仅列出了早期的 Layerize 端点。[4]

| 端点 / 条目 | 来源页面 | 标示费率（截至 2026-12-24） | 适用范围 |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | 表中未列出 | Ideogram 4.6 Layerize（尚未在集中式定价表确认） [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | 每张图像 0.04 美元 + 每个前景图层 0.03 美元，上限 0.94 美元 | 1K 与 2K 分辨率标示费率相同；超过 30 个前景图层后停止叠加计费 [1] |
| `/v2/design/layerize/ideogram-3`（`Layerize Text`） | `ideogram.ai/features/api-pricing` | 0.09 美元 | 早期 Ideogram 3.0 文本图层端点 [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | 0.09 美元 | 旧版 v1 端点 [4] |

在 Ideogram 4.6 Layerize 模型页面上，Ideogram 还展示了一个包含 1,000 张广告、每张含 8 个前景图层的计费示例，总费用为 280 美元（每张图像 0.28 美元），并与其自行估算的 Nano Banana 3（0.4536 美元以上）和 Seedream 5.5（0.323 美元）成本进行了对比。[1] 由于这些对比依赖于 Ideogram 自述的按图层计费公式以及对竞品模型计费单位的假设，集中式定价表中尚未列出针对 Ideogram 4.6 Layerize 在各类工作负载下的独立计费核实信息。[1][4]

## Ideogram 4.6 Layerize 已公布的基准测试与独立实测

在其官方产品页面上，Ideogram 公布了 Ideogram 4.6 Layerize 在 2K 分辨率下的多项内部及引用指标。[1] 这些数据均由公司自行报告或引用，尚未在统一条件下经独立复现：[1]

- **可靠性与延迟（Ideogram 内部测试）：** 在 75 张 2K 测试图像中，Ideogram 报告称 Layerize 为全部 75 次请求成功返回了图层（100%），而 Nano Banana 3 成功 72 次（96%），Seedream 5.5 成功 70 次（93.3%）。[1] Ideogram 指出，其标称约 37 秒的 Layerize 处理时间源自另一次优化后的更新测试，并提醒该耗时数据不能与早期在 67 张共有图像上测得的竞品中位耗时（Nano Banana 3 为 111.6 秒，Seedream 5.5 为 112.8 秒）直接换算为同台对比的速度比例。[1]
- **人类偏好（Ideogram 引用的 Rapidata 基准测试）：** Ideogram 引用了 2026-12-21 的一项涵盖 7 款模型、约 125,000 份反馈的 Rapidata 评估，报告 Layerize 的综合得分为 1117（±16），而 Seedream 5.0 Pro 为 1085（±16）。[1]
- **内部海报示例：** 在从 57 张内部图像中选出的一张铁路海报测试中，Ideogram 报告提取出 26 个图层，重构得分为 4.33（满分 5 分）。[1]

在 Ideogram 外部，开发者伊万·穆尔扎克（Ivan Murzak）于 2026-12-23 在 AI Game Dev 上发布了针对游戏美术的实测报告，对使用 Ideogram 4.6 生成的 4 张平面图像执行了 6 次 2K 调用。[6] 包含上传、排队和下载在内，每次运行耗时 42 至 99 秒，按目录价格计算共计花费 1.71 美元。[6] 其中，一张游戏菜单设计稿被干净地分离为 13 个前景图层，全部 7 项文本均被准确识别，且有 6 项匹配到了 Cinzel 字体；一个横版卷轴场景则生成了可用的双平面视差拆分结果（重新叠放后，仅 0.44% 的像素差异超过约 10%）。[6] 然而在要求更精细的切分时，悬崖平面出现了破损孔洞；另一项角色骨骼绑定测试则因边缘参差不齐、遮挡处填充色块平涂、盾牌后方手臂缺失以及颈部出现断裂空隙而被评为不可用。[6] 该测试还指出，输入尺寸为 2048 × 1152 的图像返回在了 2730 × 1536 的输出画布上，且匹配出的字体（如横幅上的 Lilita One）只是近似替代，而非还原原始标志字体。[6]

## Ideogram 4.6 Layerize 的已知局限性

Ideogram 自身的文档指出，移开对象后显露出的被遮挡背景区域是由 AI 估算生成的填充内容，而非恢复的原始像素，因此建议在遮挡严重的情况下对精细细节与阴影进行人工核查。[1] 同样，通过 `editable_text=true` 进行文本提取时，高度风格化或无法还原的字样仍会保留在光栅图像图层内，并不能保证转换每一个字符。[2]

独立的 AI Game Dev 评测补充指出，Ideogram 4.6 Layerize 处理轮廓清晰的对象时表现较为可靠，但在跨柔和边缘或雾气进行人为切分时效果欠佳，且在角色测试的纯色背景上观察到了细小的杂散伪影。[6] 该评测还强调，应从 API 响应中读取画布尺寸，而不应假设输出尺寸与输入像素尺寸一致。[6] 截至 2026-12-24，除 Ideogram 引用的 Rapidata 摘要及单一作者的实测外，专门针对 Ideogram 4.6 Layerize 的广泛多模型第三方基准测试结果尚未得到确认。[1][6]

## 常见问题

### Ideogram 4.6 Layerize 有什么功能？

Ideogram 4.6 Layerize 可接收单张合并后的 JPEG、PNG 或 WebP 图像（最大 50 MB），并将其拆分为由 AI 重构补全的背景，以及带有像素坐标和绘制顺序的独立透明前景图层。启用 `editable_text=true` 后，可重构的字样还会作为可编辑文本图层返回。 [1][2]

### Ideogram 4.6 Layerize 默认会将文本保持为可编辑状态吗？

不会。在 v2 API 中，`editable_text` 默认为 `false`，这意味着除非显式设置 `editable_text=true`，否则文本会保留在图像图层内。即使启用了该选项，模型无法重构的字样仍会留在图像图层中。 [2]

### Ideogram 4.6 Layerize 能否将完整的分层设计导出为 SVG 或 HTML？

HTML 可以：您可通过 `GET /v2/design/html/{layerize_id}` 下载独立的 HTML 文件。至于 SVG，单个文本图层可提供具有时效性的 `svg_url`，但 Ideogram 的 API 文档明确指出，Ideogram 4.6 不保证提供完整设计的 SVG。 [2]

### Ideogram 4.6 Layerize 的官方 API 价格是多少？

截至 2026-12-24，Ideogram 的集中式 API 定价表（`ideogram.ai/features/api-pricing`）尚未列出 `/v2/design/layerize/ideogram-4-6`，表中仅列有定价为 0.09 美元的旧版 `ideogram-3` 和 v1 Layerize 条目。另一方面，Ideogram 官方模型页面标明的价格为每张图像 0.04 美元加每个前景图层 0.03 美元，超过 30 个前景图层后按 0.94 美元封顶。 [1][4]

### Ideogram 4.6 Layerize 处理角色骨骼绑定等复杂编辑任务的表现如何？

在 AI Game Dev 于 2026-12-23 发布的独立游戏美术测试中，该模型能够有效分离清晰的 UI 设计稿和简单的前景对象，但在被要求将角色切分为可供骨骼绑定的部件，或将雾气笼罩的悬崖拆分为多个平面时，生成了不可用的结果。 [6]

## 可引用的句子

- Ideogram 于 2026-12-22 发布了 Ideogram 4.6 Layerize，用于将平面图像拆分为重构背景与透明前景图层。 [1][6]
- Ideogram 4.6 Layerize API 端点（`POST /v2/design/layerize/ideogram-4-6`）支持最大 50 MB 的 JPEG、PNG 或 WebP 文件。 [2]
- 在 Ideogram 4.6 Layerize API 中，`editable_text` 默认为 `false`，除非显式启用，否则文本将保留在光栅图像图层中。 [2]
- Ideogram 的 API 文档指出，Ideogram 4.6 Layerize 支持通过 `GET /v2/design/html/{layerize_id}` 下载独立 HTML 文件并提供单文本图层 SVG 链接，但不保证提供完整设计的 SVG。 [2]
- 截至 2026-12-24，`/v2/design/layerize/ideogram-4-6` 尚未出现在 `ideogram.ai/features/api-pricing` 页面上，而官方模型页面标明每张图像 0.04 美元加每个前景图层 0.03 美元，最高 0.94 美元封顶。 [1][4]
- Ideogram 报告称，在 2026-12-21 一项涵盖 7 款模型、约 125,000 份反馈的 Rapidata 评估中，Ideogram 4.6 Layerize 获得了 1117（±16）的评分。 [1]

## 时间线

- 2023-08-24: Ideogram 在多伦多推出其生成式人工智能平台，并获得由安德森·霍洛维茨（Andreessen Horowitz）与 Index Ventures 领投的种子轮融资。 [7][9]
- 2024-03-01: 《Semiconductor Reports》报道 Ideogram 完成由安德森·霍洛维茨领投的 8000 万美元 A 轮融资。 [8]
- 2026-12-21: Ideogram 所引用的对比 7 款图像分层模型的 Rapidata 人类评估日期。 [1]
- 2026-12-22: Ideogram 推出 Ideogram 4.6 Layerize。 [6]
- 2026-12-23: AI Game Dev 发布针对 Ideogram 4.6 Layerize 在 2K 分辨率下的游戏美术实测报告。 [6]

## 来源

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (访问于 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (访问于 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (访问于 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (访问于 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. 发布于 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (访问于 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. 发布于 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (访问于 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. 发布于 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (访问于 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. 发布于 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (访问于 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. 发布于 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (访问于 2026-12-24; tier 2: academic or news)

## 引用本页

Mimirwiki. "Ideogram 4.6 Layerize." 版本 7f3dd82e, 2026-12-24. https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize](https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize)
