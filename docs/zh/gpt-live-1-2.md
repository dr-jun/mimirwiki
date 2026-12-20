---
title: "GPT-Live-1.2"
subtitle: "OpenAI 实时语音模型，原生支持全双工实时视频与屏幕共享"
canonical_url: https://mimirwiki.com/zh/wiki/gpt-live-1-2
language: zh
page_class: entity
revision_sha256: b2d11407c36d826b67fd95a8d4702c5048cea2932498b9c8d8477030e17fc64b
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gpt-live-1-2.md
  txt: https://mimirwiki.com/zh/wiki/gpt-live-1-2.txt
  json: https://mimirwiki.com/zh/wiki/gpt-live-1-2.json
  jsonld: https://mimirwiki.com/zh/wiki/gpt-live-1-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-live-1-2
  ko: https://mimirwiki.com/ko/wiki/gpt-live-1-2
  ja: https://mimirwiki.com/ja/wiki/gpt-live-1-2
  es: https://mimirwiki.com/es/wiki/gpt-live-1-2
  de: https://mimirwiki.com/de/wiki/gpt-live-1-2
  fr: https://mimirwiki.com/fr/wiki/gpt-live-1-2
  pt: https://mimirwiki.com/pt/wiki/gpt-live-1-2
  ru: https://mimirwiki.com/ru/wiki/gpt-live-1-2
  it: https://mimirwiki.com/it/wiki/gpt-live-1-2
  hi: https://mimirwiki.com/hi/wiki/gpt-live-1-2
  ar: https://mimirwiki.com/ar/wiki/gpt-live-1-2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gpt-live-1-2](https://mimirwiki.com/zh/wiki/gpt-live-1-2)

# GPT-Live-1.2

> GPT-Live-1.2 是 OpenAI 于 2026 年 12 月 18 日推出的实时对话模型，可同时进行收听、说话以及实时摄像头或屏幕共享视频输入。它为付费版 ChatGPT 语音、Codex、Dots 以及 v1/live/sessions API 端点提供支持，计费标准为有效音频每分钟 $0.05、含视频每分钟 $0.07；仅音频的 GPT-Live-1.2 Quip 则面向免费版和 Go 版用户。

GPT-Live-1.2 是 OpenAI 于 2026 年 12 月 18 日发布的实时语音模型，原生支持全双工视频，可同时收听、说话和观看。它是付费 ChatGPT 套餐、Codex、Dots 以及 OpenAI API 的默认语音模型。仅音频的 GPT-Live-1.2 Quip 面向免费版和 Go 版用户提供服务。

**别名:** gpt-live-1.2, GPT-Live-1.2 Quip

## 关键事实

- **发布日期:** 2026-12-18 [1]
- **API 模型 ID:** gpt-live-1.2 [5]
- **API 会话定价:** 音频每分钟 $0.05，视频每分钟 $0.07，待机每分钟 $0.02 (截至 2026-12-18) [5]
- **新增语音:** ChatGPT 中新增 15 种（共 41 种），API 中新增 10 种（共 40 种） [1]
- **预备框架评级:** 生物与化学能力评级为“高” [2]

## 事实摘要

- **开发者:** OpenAI [1]
- **发布日期:** 2026 年 12 月 18 日 [1]
- **模型 ID:** gpt-live-1.2 [5]
- **前代模型:** GPT-Live-1.1 [2]
- **同系变体:** GPT-Live-1.2 Quip（仅音频，不提供 API） [2]
- **输入模态:** 文本、音频、视频（WebRTC） [5]
- **输出模态:** 文本、音频 [5]
- **API 端点:** v1/live/sessions [5]
- **API 定价（每分钟）:** 有效会话 $0.05，视频 $0.07，待机 $0.02 (截至 2026-12-18) [5]
- **ChatGPT 语音:** 41 种语音，覆盖 11 种语言（新增 15 种） [1]
- **API 语音:** 40 种语音（新增 10 种） [1]
- **生物/化学评估:** 高（独立前端模型） [2]

## GPT-Live-1.2 架构与全双工视频

GPT-Live-1.2 将 GPT-Live-1 的全双工音频架构扩展到实时视频，在生成语音回复的同时持续处理输入的语音和视频帧。[1] 据系统卡（system card）记载，GPT-Live-1.2 采用双层架构，作为前端模型运行：前端负责收听、说话和视觉感知，并将需要更深入推理或工具执行的任务委托给独立的后端模型。[2] 前端模型不能直接调用工具，其唯一操作是委托请求或结束通话。[2]

OpenAI 表示，GPT-Live-1.2 改进了嘈杂环境中的说话人分离和指令遵循能力，在不同语言间的口音表现更加一致，并支持基于摄像头的指导，例如家具组装、家电故障排查，以及翻译街道标识或菜单。[1][4] 屏幕共享功能使移动端用户能够在语音通话中讲解屏幕上可见的应用、表单或手机设置。[1] 实时视频和屏幕共享取代了 Advanced Voice，后者已于 2026 年 12 月初退役。[1]

## GPT-Live-1.2 套餐、平台与语音

截至 2026 年 12 月 18 日，GPT-Live-1.2 正作为 ChatGPT、Codex 和 Dots 语音通话的默认语音模型，面向 Plus、Pro、Business 和 Enterprise 用户推出。[1][2][3] 实时视频和手机屏幕共享仅在 ChatGPT 的 iOS 和 Android 应用中提供。OpenAI 的发布说明称，对于 Plus、Pro 和 Business 用户，开启视频不会更快消耗使用配额。[2][3]

免费版和 Go 版用户可使用 GPT-Live-1.2 Quip，这是一个仅音频的变体，不在 OpenAI API 中提供。[2][3] TechCrunch 报道称，包括视觉辅助应用 Be My Eyes 在内的多家机构正在测试 GPT-Live-1.2。[4] OpenAI 在 ChatGPT 中新增 15 种语音，涵盖英语（英国、印度、澳大利亚、爱尔兰）、埃及阿拉伯语、普通话、西班牙语（西班牙）和土耳其语，使 ChatGPT 共提供 41 种语音，覆盖 11 种语言。同时，OpenAI 在 API 中新增 10 种语音（包括韩语），API 语音总数达到 40 种。[1]

## GPT-Live-1.2 API 集成与定价

开发者可通过 `v1/live/sessions` 端点访问 GPT-Live-1.2，将会话模型设置为 `gpt-live-1.2`，同时将项目 API 密钥保留在服务器端，并通过 WebRTC 传输麦克风音频和可选视频。[5][6] 迁移指南指出，从 GPT-Live-1.1 升级的纯音频应用可保留现有的媒体配置；支持视频的客户端则需要在创建 WebRTC offer 之前添加仅发送的视频收发器（send-only video transceiver）。[7] 开发者可以调整语音积极度（speech eagerness），以控制助手在停顿时开始回复的时机。[5]

| 会话状态 | 每分钟价格（截至 2026-12-18） | 备注 |
| --- | --- | --- |
| 有效（音频） | $0.05 | 全双工音频会话 [5] |
| 有效（含视频） | $0.07 | 实时摄像头或视频输入 [5] |
| 待机 | $0.02 | 已连接但空闲的会话 [5] |

后端模型和工具使用费用与实时会话时长分开计费。[5] 流式传输和函数调用（通过委托给后端实现）均受支持。[2][5]

## GPT-Live-1.2 评估、安全性与局限

OpenAI 表示，在其评估的 5 项视频基准中，GPT-Live-1.2 有 4 项取得高于或与所有其他已评估模型持平的成绩；在 5 项语音基准中，有 4 项取得高于所有其他已评估模型的成绩。[1] 上述排名基于 OpenAI 自身的评估套件和方法。[1]

根据 OpenAI 的《预备框架》（Preparedness Framework），GPT-Live-1.2 在生物与化学能力方面被评为**高**（High）风险等级，这是 GPT-Live 模型首次在任一类别中达到“高”阈值。[2] 该评级严格适用于禁用委托功能的独立 GPT-Live-1.2 前端模型：其在多选病毒学故障排查（Multi-Select Virology Troubleshooting）上超出指示性“高”阈值 14.7 个百分点，而在 GPQA Diamond 上低于该阈值 0.5 个百分点。GPT-Live-1.2 Quip 被评为低于“高”，两个前端模型在网络安全和 AI 自我改进方面均低于“高”。[2] 在不含委托的文本输入评估中，添加生物安全系统消息后，严重生物请求的安全响应率从 96.9% 提升至 99.5%，严重越狱测试的安全响应率从 58.3% 提升至 90.3%。[2] OpenAI 指出，实时语音难以在不增加延迟的情况下进行播放前筛查，而异步安全防护无法收回已说出的信息。[2]

OpenAI 还承认视频方面的局限，包括会漏掉快速动作、误读小字，或错误地声称已完成某个被跳过的步骤。[1] 截至 2026 年 12 月 19 日，各地区和各套餐的推出完成日期，以及真实视频场景下的独立准确率基准，均尚未确认。[1][3][4]

## 常见问题

### GPT-Live-1.2 与 GPT-Live-1.2 Quip 有什么区别？

GPT-Live-1.2 支持全双工音频和实时视频，服务于付费版 ChatGPT 套餐、Codex 和 Dots，并可通过 OpenAI API 调用。GPT-Live-1.2 Quip 仅支持音频，在 ChatGPT 中面向免费版和 Go 版用户提供服务，不在 API 中提供，并且在生物与化学能力方面被评为低于“高”阈值。 [1][2]

### GPT-Live-1.2 在 OpenAI API 中的费用是多少？

截至 2026 年 12 月 18 日，OpenAI 对 v1/live/sessions 的计费标准为：有效音频每分钟 $0.05，含视频的有效音频每分钟 $0.07，待机每分钟 $0.02。后端模型和工具使用费用单独计算。 [5]

### ChatGPT 在哪些地方支持实时视频和屏幕共享？

实时摄像头视频和屏幕共享功能在 ChatGPT 的 iOS 和 Android 应用中提供，面向 Plus、Pro、Business 和 Enterprise 套餐。OpenAI 表示，对于 Plus、Pro 和 Business 用户，开启视频不会更快消耗使用配额。 [1][3]

### OpenAI 为何将 GPT-Live-1.2 的生物与化学能力评为“高”？

在禁用后端委托的情况下，独立的 GPT-Live-1.2 前端模型在多选病毒学故障排查上超出指示性“高”阈值 14.7 个百分点，而在 GPQA Diamond 上低于该阈值 0.5 个百分点。OpenAI 增加了拒绝类指令，提高了文本评估中的安全响应率，同时指出低延迟语音安全防护仍存在挑战。 [2]

## 可引用的句子

- OpenAI 于 2026 年 12 月 18 日发布了支持原生全双工实时视频的 GPT-Live-1.2。 [1][2]
- 在付费套餐用户的 ChatGPT iOS 和 Android 应用中，GPT-Live-1.2 取代了已退役的 Advanced Voice，用于实时视频和屏幕共享。 [1][3]
- GPT-Live-1.2 Quip 是面向 ChatGPT 免费版和 Go 版用户的纯音频变体，不在 OpenAI API 中提供。 [2]
- 截至 2026 年 12 月 18 日，gpt-live-1.2 的 OpenAI API 定价为：有效状态每分钟 $0.05，含视频每分钟 $0.07，待机每分钟 $0.02。 [5]
- OpenAI 在 ChatGPT 中新增 15 种语音（覆盖 11 种语言，共 41 种），在 API 中新增 10 种语音（共 40 种）。 [1]
- 根据 OpenAI 的《预备框架》，独立的 GPT-Live-1.2 前端模型是首个在生物与化学能力方面被评为“高”的 GPT-Live 模型。 [2]

## 时间线

- 2026-12-18: OpenAI 发布 GPT-Live-1.2、GPT-Live-1.2 Quip、系统卡、ChatGPT 和 API 的新语音，以及 v1/live/sessions API 访问权限。 [1][2][3]

## 来源

1. Introducing GPT-Live-1.2 with full-duplex video. OpenAI. 发布于 2026-12-18. https://openai.com/index/introducing-gpt-live-1-2/ (访问于 2026-12-19; tier 3: official site)
2. GPT-Live-1.2 system card. OpenAI Deployment Safety Hub. 发布于 2026-12-18. https://deploymentsafety.openai.com/gpt-live-1-2 (访问于 2026-12-19; tier 3: official site)
3. ChatGPT release notes. OpenAI Help Center. 发布于 2026-12-18. https://help.openai.com/en/articles/6825453-chatgpt-release-notes (访问于 2026-12-19; tier 3: official site)
4. OpenAI adds live video chat to ChatGPT. TechCrunch. 发布于 2026-12-18. https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ (访问于 2026-12-19; tier 2: academic or news)
5. GPT-Live-1.2 Model | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/models/gpt-live-1.2 (访问于 2026-12-19; tier 3: official site)
6. Getting started with GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live?site_locale=en (访问于 2026-12-19; tier 3: official site)
7. Migrate to GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live-migration (访问于 2026-12-19; tier 3: official site)

## 引用本页

Mimirwiki. "GPT-Live-1.2." 版本 b2d11407, 2026-12-19. https://mimirwiki.com/zh/wiki/gpt-live-1-2
---

Canonical page: [https://mimirwiki.com/zh/wiki/gpt-live-1-2](https://mimirwiki.com/zh/wiki/gpt-live-1-2)
