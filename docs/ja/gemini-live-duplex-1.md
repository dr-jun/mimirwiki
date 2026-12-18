---
title: "Gemini Live Duplex 1"
subtitle: "Googleの全二重音声・視覚対話型AIモデル"
canonical_url: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1
language: ja
page_class: entity
revision_sha256: fe6cdae6fad3c01d7bfc768483ad7ba9f8a688f0c50c855deb5e5b4c61ce4d74
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1.md
  txt: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1.txt
  json: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1.json
  jsonld: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-live-duplex-1
  ko: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1
  zh: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1
  es: https://mimirwiki.com/es/wiki/gemini-live-duplex-1
  de: https://mimirwiki.com/de/wiki/gemini-live-duplex-1
  fr: https://mimirwiki.com/fr/wiki/gemini-live-duplex-1
  pt: https://mimirwiki.com/pt/wiki/gemini-live-duplex-1
  ru: https://mimirwiki.com/ru/wiki/gemini-live-duplex-1
  it: https://mimirwiki.com/it/wiki/gemini-live-duplex-1
  hi: https://mimirwiki.com/hi/wiki/gemini-live-duplex-1
  ar: https://mimirwiki.com/ar/wiki/gemini-live-duplex-1
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gemini-live-duplex-1](https://mimirwiki.com/ja/wiki/gemini-live-duplex-1)

# Gemini Live Duplex 1

> GoogleのLive Interactions APIおよびGemini Live 1と共にv1betaのリサーチプレビューとしてリリースされたDuplex 1は、厳格な発話交代の境界をなくし、ユーザーが相槌を打ったり、スムーズに割り込んだり、1 FPSのライブカメラや画面フィードを通じて共同作業を行ったりすることを可能にします。英語に最適化されており、Google AI Studioの無料および有料プラン（同時セッション数制限あり）のほか、VercelのAI Gateway経由でも提供されています。Googleは、常時接続型での使用について、周囲の第三者の音声や映像を拾う可能性があるため注意を促しています。

Gemini Live Duplex 1（gemini-live-duplex-1）は、Googleが2026年12月16日に発表した全二重音声・視覚対話型AIモデルであり、単一の連続したタイムライン上で発話しながら、同時に音声や映像のライブ入力を受け取ることができます。

**別名:** gemini-live-duplex-1, Google Gemini Live Duplex 1

## 主要な事実

- **Developer:** Google / Google DeepMind [1]
- **Release Date:** December 16, 2026 (v1beta research preview) [1]
- **Core Mode:** Full-duplex live audio and 1 FPS camera/screen input [3]
- **API Access:** Live Interactions API (Google AI Studio) and Vercel AI Gateway [3]
- **Language Focus:** English-optimized research preview [3]

## ファクトシート

- **開発元:** Google / Google DeepMind [2]
- **モデルID:** gemini-live-duplex-1 [3]
- **リリース日:** 2026年12月16日 [1]
- **APIステージ:** v1beta（Live Interactions API） [3]
- **モダリティ:** 同時音声＋1 FPSライブカメラ・画面入力および音声出力 [3]
- **サードパーティ製ゲートウェイ:** Vercel AI Gateway（2026年12月16日追加） [5]

## 全二重アーキテクチャと発話交代との違い

従来の音声アシスタントは、ユーザーが話し終えてからモデルが処理して応答する、発話交代型のループで動作していました。2026年12月16日にGemini Live 1と共にGoogleから発表されたGemini Live Duplex 1（gemini-live-duplex-1）は、リスニング、ビジョン認識、思考、スピーキングを単一の連続したタイムライン上で同時に実行します[1][3]。この全二重設計により、ユーザーは厳格な発話の境界なしに、短い相槌を打つ（バックチャネリング）、文の途中で話を遮るまたは話題を切り替える（バージイン）、秒間1フレーム（1 FPS）のライブカメラや画面フィードを介して共同作業を行うことができます[3][4]。その全二重の動作と言語の最適化については、コンパニオンモデルであるGemini Live 1とは個別に確認する必要があります[1][2]。

## 開発者のアクセスとゲートウェイのサポート

Googleは、Live Interactions APIおよびGoogle AI Studioを通じてv1betaでGemini Live Duplex 1を提供しており、階層別の同時セッション制限に従って無料および有料の両方のプランをサポートしています[3][4]。開発者ガイドには、WebRTCのクイックスタート、WebSocketの無音キープアライブ、ローリングキャプションのUIパターン、および相槌や割り込みの動作に関するチューニングパラメータが記載されています[3][4]。また、2026年12月16日にはVercelもGemini Live 1およびGemini Live Duplex 1をAI Gatewayに追加しましたが、料金や機能の条件はプラットフォームプロバイダーによって異なる場合があります[5][6]。

## 文書化された制約とプライバシーに関する警告

Google AI Studioの公式モデルドキュメントでは、v1betaプレビューにおける明確な運用上の制約が強調されています。継続的なリスニングによって周囲の音声や映像がキャプチャされる可能性があるため、開発者はgemini-live-duplex-1を常時接続型のアプリケーションにデプロイしないよう警告されており、エンドユーザーへの明確な通知と法的に必要な同意が求められます[3]。また、ドキュメントでは、このモデルが英語に最適化されていること、同時セッション数制限が課されていること、音声の複製やセッションをまたいだ再開などの機能がサポートされていないことも指摘されています[3][4]。

## 未確認のロードマップの詳細

Gemini Live Duplex 1は2026年12月16日に英語に最適化されたv1betaリサーチプレビューとしてリリースされたため、英語以外の言語における独立した品質評価、一般提供（GA）のリリーススケジュール、既存のGoogleコンシューマー向けサービス全体への移行や統合の範囲については、未確認のままとなっています[1][2][3]。

## よくある質問

### Gemini Live Duplex 1は、厳格な発話の境界を待つのではなく、1つの連続したタイムライン上でリスニング、ビジョン認識、思考、スピーキングを同時に行い、自然な相槌や発話途中の割り込みを可能にします。

Instead of waiting for strict turn boundaries, Gemini Live Duplex 1 listens, sees, thinks, and speaks simultaneously on one continuous timeline, allowing natural backchanneling and mid-sentence interruptions. [1][3][4]

### 開発者は、GoogleのLive Interactions APIおよびGoogle AI Studio（同時セッション数制限付きの無料および有料プラン）のほか、VercelのAI Gateway経由でv1betaのgemini-live-duplex-1にアクセスできます。

Developers can access gemini-live-duplex-1 on v1beta via Google's Live Interactions API and Google AI Studio (Free and Paid tiers with concurrent-session caps), as well as through Vercel's AI Gateway. [3][5][6]

### モデルが常時リスニングを行い、周囲の音声や映像をキャプチャする可能性があるため、Googleは常時接続での使用に注意を促し、開発者がエンドユーザーに通知して法的に必要な同意を得る必要があるとしています。

Because the model listens continuously and can capture bystander audio and video, Google advises against always-on use and states developers must notify end users and obtain legally required consent. [3]

### いいえ。Googleはv1betaのリサーチプレビューについて英語に最適化されていると説明しており、英語以外の言語に関する独立した品質評価はまだ確立されていません。

No. Google describes the v1beta research preview as optimized for English, and independent quality evaluations for non-English languages have not yet been established. [2][3]

## 引用できる文

- Googleは2026年12月16日、全二重の音声・視覚対話モデルとしてGemini Live 1と共にGemini Live Duplex 1（gemini-live-duplex-1）を発表しました。 [1][2]
- Gemini Live Duplex 1は、ライブ音声および1 FPSのカメラや画面フィードを連続したタイムライン上で処理するため、ユーザーは厳格な発話の境界なしに相槌を打ったり割り込んだりすることができます。 [3][4]
- Googleは、同時セッション制限付きの無料および有料プランを通じて、Live Interactions APIでv1betaのgemini-live-duplex-1を提供しており、常時接続での使用に対して警告を発しています。 [3]
- Vercelは2026年12月16日、Gemini Live 1とGemini Live Duplex 1の両方をVercel AI Gatewayに追加しました。 [5][6]

## 年表

- 2026-12-16: GoogleがGemini Live Duplex 1およびGemini Live 1を発表し、DeepMindモデルカードとAI Studio v1betaのドキュメントを公開する。 [1][2][3]
- 2026-12-16: VercelがGemini Live 1およびGemini Live Duplex 1をVercel AI Gatewayに追加する。 [5][6]

## 出典

1. Gemini Live 1 and Gemini Live Duplex 1. Google. 公開 2026-12-16. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ (閲覧 2026-12-17; tier 3: official site)
2. Gemini Live Duplex 1 - Model Card. Google DeepMind. 公開 2026-12-16. https://deepmind.google/models/model-cards/gemini-live-duplex-1/ (閲覧 2026-12-17; tier 3: official site)
3. Gemini Live Duplex 1 Developer Documentation. Google AI Studio. https://aistudio.google.com/docs/models/gemini-live-duplex-1.md (閲覧 2026-12-17; tier 3: official site)
4. Full-duplex audio and video with Duplex 1. Google AI Studio. https://aistudio.google.com/docs/live-api/duplex.md (閲覧 2026-12-17; tier 3: official site)
5. Gemini Live 1 and Gemini Live Duplex 1 now available on AI Gateway. Vercel. 公開 2026-12-16. https://vercel.com/changelog/gemini-live-1-and-gemini-live-duplex-1-now-available-on-ai-gateway (閲覧 2026-12-17; tier 2: academic or news)
6. Gemini Live Duplex 1 API, Pricing & Playground. Vercel AI Gateway. 公開 2026-12-16. https://vercel.com/ai-gateway/models/google/gemini-live-duplex-1 (閲覧 2026-12-17; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Gemini Live Duplex 1." 版 fe6cdae6, 2026-12-17. https://mimirwiki.com/ja/wiki/gemini-live-duplex-1
---

Canonical page: [https://mimirwiki.com/ja/wiki/gemini-live-duplex-1](https://mimirwiki.com/ja/wiki/gemini-live-duplex-1)
