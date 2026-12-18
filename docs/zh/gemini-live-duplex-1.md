---
title: "Gemini Live Duplex 1"
subtitle: "谷歌的全双工视听对话式人工智能模型"
canonical_url: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1
language: zh
page_class: entity
revision_sha256: a1ba6ea756be9f0b4cc07672583e47a0bc8b75001b526fb69ad7bff3d05715f4
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1.md
  txt: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1.txt
  json: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1.json
  jsonld: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-live-duplex-1
  ko: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1
  ja: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1
  es: https://mimirwiki.com/es/wiki/gemini-live-duplex-1
  de: https://mimirwiki.com/de/wiki/gemini-live-duplex-1
  fr: https://mimirwiki.com/fr/wiki/gemini-live-duplex-1
  pt: https://mimirwiki.com/pt/wiki/gemini-live-duplex-1
  ru: https://mimirwiki.com/ru/wiki/gemini-live-duplex-1
  it: https://mimirwiki.com/it/wiki/gemini-live-duplex-1
  hi: https://mimirwiki.com/hi/wiki/gemini-live-duplex-1
  ar: https://mimirwiki.com/ar/wiki/gemini-live-duplex-1
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gemini-live-duplex-1](https://mimirwiki.com/zh/wiki/gemini-live-duplex-1)

# Gemini Live Duplex 1

> 作为 v1beta 研究预览版通过谷歌的 Live Interactions API 与 Gemini Live 1 一同发布，Duplex 1 移除了死板的轮流发言边界，允许用户进行伴随性应答、顺畅打断，并通过实时的每秒 1 帧（1 FPS）摄像头或屏幕画面进行协作。该模型针对英语进行了优化，在 Google AI Studio 免费版和付费版中提供（带有并发会话上限），同时也通过 Vercel AI Gateway 提供。谷歌警告反对将其用于全天候常开（always-on）场景，因为持续监听可能会捕获旁观者的音频和视频。

Gemini Live Duplex 1 (gemini-live-duplex-1) 是谷歌（Google）于 2026 年 12 月 16 日发布的一款全双工视听对话式人工智能模型，能够在单一连续时间轴上同时接收实时语音和视频输入并进行说话。

**别名:** gemini-live-duplex-1, Google Gemini Live Duplex 1

## 关键事实

- **Developer:** Google / Google DeepMind [1]
- **Release Date:** December 16, 2026 (v1beta research preview) [1]
- **Core Mode:** Full-duplex live audio and 1 FPS camera/screen input [3]
- **API Access:** Live Interactions API (Google AI Studio) and Vercel AI Gateway [3]
- **Language Focus:** English-optimized research preview [3]

## 事实摘要

- **开发者:** 谷歌 / 谷歌深度思维（Google / Google DeepMind） [2]
- **模型 ID:** gemini-live-duplex-1 [3]
- **发布日期:** 2026 年 12 月 16 日 [1]
- **API 阶段:** v1beta (Live Interactions API) [3]
- **模态:** 同时进行的音频加 1 FPS 实时摄像头/屏幕输入与语音输出 [3]
- **第三方网关:** Vercel AI Gateway（2026 年 12 月 16 日添加） [5]

## 全双工架构与轮流发言机制的区别

传统的语音助手采用基于轮次的循环运行模式，即用户说完话后模型才进行处理和响应。谷歌于 2026 年 12 月 16 日与 Gemini Live 1 一同发布的 Gemini Live Duplex 1 (gemini-live-duplex-1) 运行于单一的连续时间轴上，能够同时进行聆听、观看、思考和说话[1][3]。这种全双工设计允许用户提供简短的语言确认（伴随性应答）、在句中进行打断或重定向（强行插话），并通过实时的每秒 1 帧（1 FPS）摄像头或屏幕画面进行协作，而没有死板的轮流发言边界[3][4]。其全双工行为和语言优化应与同伴模型 Gemini Live 1 分别进行核对[1][2]。

## 开发者访问与网关支持

谷歌在 v1beta 版本中通过 Live Interactions API 和 Google AI Studio 提供 Gemini Live Duplex 1，支持免费版和付费版，并受分级并发会话限制的约束[3][4]。开发者指南记录了 WebRTC 快速入门、WebSocket 静音保持连接、滚动字幕（Rolling Captions）UI 模式，以及针对伴随性应答和打断行为的调整参数[3][4]。在 2026 年 12 月 16 日，Vercel 也将 Gemini Live 1 和 Gemini Live Duplex 1 添加到了其 AI Gateway 中，不过定价和功能条款可能会因平台提供商而异[5][6]。

## 有记载的限制与隐私警告

Google AI Studio 的官方模型文档重点指出了 v1beta 预览版的明确运营限制。开发者被警告不得将 gemini-live-duplex-1 部署在全天候常开（always-on）应用中，因为持续监听可能会捕获旁观者的音频和视频，这需要明确的最终用户通知和法律要求的同意[3]。该文档还指出，该模型已针对英语进行了优化，强制执行并发会话上限，并且不支持语音复制或跨会话恢复等功能[3][4]。

## 未经证实的路线图细节

由于 Gemini Live Duplex 1 作为针对英语优化的 v1beta 研究预览版于 2026 年 12 月 16 日发布，针对非英语语言的独立质量评估、通用可用性（GA）发布时间表，以及在现有谷歌消费级服务中的迁移或集成范围仍未得到证实[1][2][3]。

## 常见问题

### Gemini Live Duplex 1 与标准的基于轮次的语音模型有何不同？

Gemini Live Duplex 1 不用等待严格的轮流发言边界，而是在一个连续的时间轴上同时聆听、观看、思考和说话，从而允许自然的伴随性应答和句中打断。 [1][3][4]

### 开发者可以在哪里访问 Gemini Live Duplex 1？

开发者可以通过谷歌的 Live Interactions API 和 Google AI Studio（提供带有并发会话上限的免费版和付费版）在 v1beta 上访问 gemini-live-duplex-1，也可以通过 Vercel 的 AI Gateway 进行访问。 [3][5][6]

### 为什么谷歌警告反对将 Duplex 1 用于全天候常开（always-on）部署？

因为该模型会持续监听并可能捕获旁观者的音频和视频，谷歌建议不要将其用于全天候常开场景，并声明开发者必须通知最终用户并获得法律要求的同意。 [3]

### Gemini Live Duplex 1 是否针对所有语言进行了优化？

没有。谷歌将该 v1beta 研究预览版描述为针对英语进行了优化，针对非英语语言的独立质量评估尚未建立。 [2][3]

## 可引用的句子

- Google announced Gemini Live Duplex 1 (gemini-live-duplex-1) alongside Gemini Live 1 on December 16, 2026 as a full-duplex audio-visual conversational model. [1][2]
- Gemini Live Duplex 1 processes live audio and 1 FPS camera or screen feeds on a continuous timeline so users can backchannel and barge in without strict turn boundaries. [3][4]
- Google offers gemini-live-duplex-1 on v1beta via the Live Interactions API across Free and Paid tiers with concurrent-session caps, and warns against always-on use. [3]
- Vercel added both Gemini Live 1 and Gemini Live Duplex 1 to its AI Gateway on December 16, 2026. [5][6]

## 时间线

- 2026-12-16: Google announces Gemini Live Duplex 1 and Gemini Live 1 and publishes the DeepMind model card and AI Studio v1beta documentation. [1][2][3]
- 2026-12-16: Vercel adds Gemini Live 1 and Gemini Live Duplex 1 to Vercel AI Gateway. [5][6]

## 来源

1. Gemini Live 1 and Gemini Live Duplex 1. Google. 发布于 2026-12-16. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ (访问于 2026-12-17; tier 3: official site)
2. Gemini Live Duplex 1 - Model Card. Google DeepMind. 发布于 2026-12-16. https://deepmind.google/models/model-cards/gemini-live-duplex-1/ (访问于 2026-12-17; tier 3: official site)
3. Gemini Live Duplex 1 Developer Documentation. Google AI Studio. https://aistudio.google.com/docs/models/gemini-live-duplex-1.md (访问于 2026-12-17; tier 3: official site)
4. Full-duplex audio and video with Duplex 1. Google AI Studio. https://aistudio.google.com/docs/live-api/duplex.md (访问于 2026-12-17; tier 3: official site)
5. Gemini Live 1 and Gemini Live Duplex 1 now available on AI Gateway. Vercel. 发布于 2026-12-16. https://vercel.com/changelog/gemini-live-1-and-gemini-live-duplex-1-now-available-on-ai-gateway (访问于 2026-12-17; tier 2: academic or news)
6. Gemini Live Duplex 1 API, Pricing & Playground. Vercel AI Gateway. 发布于 2026-12-16. https://vercel.com/ai-gateway/models/google/gemini-live-duplex-1 (访问于 2026-12-17; tier 2: academic or news)

## 引用本页

Mimirwiki. "Gemini Live Duplex 1." 版本 a1ba6ea7, 2026-12-17. https://mimirwiki.com/zh/wiki/gemini-live-duplex-1
---

Canonical page: [https://mimirwiki.com/zh/wiki/gemini-live-duplex-1](https://mimirwiki.com/zh/wiki/gemini-live-duplex-1)
