---
title: "Proton Translate"
subtitle: "由 Lumo AI 驱动、支持 75 种语言的注重隐私的网页翻译工具"
canonical_url: https://mimirwiki.com/zh/wiki/proton-translate
language: zh
page_class: entity
revision_sha256: 49f2021afb7b564cad5f3c2fe73f6fee3edc9eca9fefc6a4a6a7693f3cf057ee
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/proton-translate.md
  txt: https://mimirwiki.com/zh/wiki/proton-translate.txt
  json: https://mimirwiki.com/zh/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/zh/wiki/proton-translate.jsonld
translations:
  en: https://mimirwiki.com/wiki/proton-translate
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  ja: https://mimirwiki.com/ja/wiki/proton-translate
  es: https://mimirwiki.com/es/wiki/proton-translate
  de: https://mimirwiki.com/de/wiki/proton-translate
  fr: https://mimirwiki.com/fr/wiki/proton-translate
  pt: https://mimirwiki.com/pt/wiki/proton-translate
  ru: https://mimirwiki.com/ru/wiki/proton-translate
  it: https://mimirwiki.com/it/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/zh/wiki/proton-translate](https://mimirwiki.com/zh/wiki/proton-translate)

# Proton Translate

> 未注册用户可免费翻译，每次最多 2,000 个字符；注册免费用户每次最多 5,000 个字符；付费 Proton 用户每次最多 10,000 个字符。API 通过 Lumo API 积分计费，每 100 万个字符 5 积分（5 美元）。Proton 对传输中的数据进行加密，Lumo 运行于瑞士和欧洲，不保留服务器端请求日志，也不使用用户输入训练 AI 模型。但由于 Lumo 服务器必须解密内容才能完成翻译，该服务并非端到端加密。

Proton Translate 是 Proton 于 2026 年 12 月 21 日推出的网页机器翻译服务，由其 Lumo AI 助手提供技术支持。它支持 75 种语言，涵盖文本、语音听写、图片和文档（PDF、Word、PowerPoint），在浏览器端重建文档版式，并提供与 Google Translate 和 DeepL 兼容的开发者 API。

**别名:** Proton Translate API, translate.proton.me

## 关键事实

- **Launch date:** 2026 年 12 月 21 日（仅限网页） [1]
- **Engine & languages:** Lumo AI；75 种语言 [1]
- **Char limits:** 每次请求 2,000 / 5,000 / 10,000 字符 [1]
- **API pricing:** 5 积分（5 美元）/ 100 万字符 [1]
- **Encryption caveat:** 非端到端加密（服务器需解密以完成翻译） [5]

## 事实摘要

- **Service:** Proton Translate [2]
- **Developer:** Proton [1]
- **Launch date:** 2026 年 12 月 21 日 [1]
- **Platform:** 网页（translate.proton.me）；API [1]
- **AI backend:** Lumo（瑞士与欧洲基础设施） [1]
- **Languages:** 75 种语言 [1]
- **Document formats:** 照片/图片、PDF、Word、PowerPoint [1]
- **API compatibility:** 兼容 Google Translate 与 DeepL API [1]

## Proton Translate 概述与功能

Proton Translate 于 **2026 年 12 月 21 日**推出，在网页端（`translate.proton.me`）提供 **75 种语言**的机器翻译服务，由 Proton 的 **Lumo** AI 助手提供支持。[1][2][3][4] 除输入或粘贴的文本（可自动检测语言）外，它还支持**语音听写**转写、图片、**PDF**、**Word** 和 **PowerPoint** 文件，并以并排方式展示译文，保留原始版式。[1]

控制选项包括**谨慎模式**（为复杂文本分配额外的 Lumo 分析时间）、**风格**选项（直译与意译、正式程度、性别偏好以及自定义受众语境），以及在长文档中保持术语一致。[1]

## Proton Translate 隐私模型与端到端加密的局限

Proton 表示，浏览器会在传输前加密文本或文件，将其发送至位于瑞士和欧洲、受瑞士隐私法律约束的 **Lumo 基础设施**，返回加密的输出结果，并在**浏览器内存中**重建文档版式，**不会将文件写入磁盘**。[1][6] Proton 还于 2026 年 12 月 21 日更新了隐私政策，新增专门的 Proton Translate 政策条款，承诺**不保留服务器端请求日志**，且**不会使用提交的内容训练 AI 模型**。[1][2][7]

但正如 **Superpower Daily** 所指出的，**Lumo 服务器仍须先解密输入内容才能进行翻译**，然后再对结果重新加密。从严格的零服务器访问加密意义上说，Proton Translate **并非端到端加密**。[5]

## Proton Translate 层级与开发者 API

Proton 为网页端的三个层级设置了单次请求的字符上限（并附有防滥用速率限制），此外还提供与 **Lumo API 积分余额**共用的开发者 API：[1][3][4]

| 层级 / 访问方式 | 上限或价格 | 说明 |
| --- | --- | --- |
| 无账户（网页） | 最多 2,000 字符 | 免费，无需注册 |
| 免费 Proton 账户 | 最多 5,000 字符 | 适用防滥用速率限制 |
| 任何付费 Proton 套餐 | 最多 10,000 字符 | 网页端最高字符层级 |
| 开发者 API | 5 积分（5 美元）/ 100 万字符 | 兼容 Google Translate 与 DeepL |

在 Proton 自行开展的**盲测**中，共涉及 **13 个语言对**和 **187 组正面对比**（按 1 至 5 分评分），参与者对 Proton Translate 译文的偏好频率**超过 Google Translate 的两倍**。[1] 发布时暂不提供专用移动应用，但 Proton 表示，如果用户需求足够，可能会推出移动应用。[1]

## Proton Translate 尚未证实的事项

截至 2026 年 12 月 22 日，在已审阅的资料来源中，尚未发布以下内容：除 Proton 自己 187 组对比盲测之外的**独立第三方翻译质量基准测试**、**确切的每分钟或每日防滥用速率限制**、**移动应用发布时间表**，以及涵盖 Lumo 服务器解密环节的**第三方安全审计报告**。[1][5]

## 常见问题

### Proton Translate 何时推出，支持多少种语言？

Proton Translate 于 2026 年 12 月 21 日在网页端推出，支持 75 种语言，涵盖文本、语音听写、图片、PDF、Word 和 PowerPoint 文件。 [1][3]

### Proton Translate 是端到端加密的吗？

不是。虽然浏览器会在传输中加密提交的内容，Proton 也承诺不保留服务器端日志且不用于训练 AI，但 Lumo 服务器必须先解密文本才能完成翻译，然后再将加密的输出结果返回浏览器。 [1][5]

### 使用 Proton Translate 是否需要 Proton 账户？

不需要。未注册访客每次可免费翻译最多 2,000 个字符；注册免费账户后上限提高到 5,000 个字符；付费 Proton 套餐最多可翻译 10,000 个字符。 [1][4]

### Proton Translate API 的价格是多少？

每 100 万个字符消耗 5 积分，与 Lumo API 使用同一积分余额，即 5 美元可翻译 100 万个字符。该 API 兼容 Google Translate 和 DeepL API。 [1]

### Proton Translate 有移动应用吗？

发布时 Proton Translate 仅支持网页端。Proton 表示，如果用户需求足够，可能会推出专用移动应用。 [1]

## 可引用的句子

- Proton 于 2026 年 12 月 21 日在网页端推出 Proton Translate，由 Lumo AI 驱动，支持 75 种语言。 [1][3][4]
- 该服务可翻译文本、语音听写、图片、PDF、Word 和 PowerPoint 文件，并在浏览器内存中重建文档版式，不写入磁盘。 [1]
- 网页端单次请求的字符上限为：无账户 2,000 字符，免费账户 5,000 字符，付费 Proton 套餐 10,000 字符。 [1][3][4]
- Proton Translate API 兼容 Google Translate 和 DeepL API，每 100 万个字符收费 5 积分（5 美元）。 [1]
- Proton 在瑞士和欧洲运行 Lumo，不保留请求日志，也不用于 AI 训练，但服务器必须解密内容才能翻译，因此该服务并非端到端加密。 [1][5]
- 在 Proton 自行开展的 13 个语言对、187 组对比盲测中，参与者对 Proton Translate 的偏好频率超过 Google Translate 的两倍。 [1]

## 时间线

- 2026-12-21: Proton 推出基于 Lumo AI 的 Proton Translate 网页服务及 Proton Translate API。 [1][3][4]
- 2026-12-21: Proton 更新隐私政策，新增专门的 Proton Translate 政策条款。 [7]

## 来源

1. Proton Translate: Free, private AI translator. Proton. 发布于 2026-12-21. https://proton.me/blog/proton-translate (访问于 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (访问于 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. 发布于 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (访问于 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. 发布于 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (访问于 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. 发布于 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (访问于 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (访问于 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. 发布于 2026-12-21. https://proton.me/legal/privacy (访问于 2026-12-22; tier 3: official site)

## 引用本页

Mimirwiki. "Proton Translate." 版本 49f2021a, 2026-12-22. https://mimirwiki.com/zh/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/zh/wiki/proton-translate](https://mimirwiki.com/zh/wiki/proton-translate)
