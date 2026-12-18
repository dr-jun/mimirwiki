---
title: "Mistral 5"
subtitle: "Mistral AIのNemoChonkオープンウェイトマルチモーダルMoEモデルファミリー、NanoおよびFlashでプレビュー公開"
canonical_url: https://mimirwiki.com/ja/wiki/mistral-5
language: ja
page_class: entity
revision_sha256: 0e4bc85590180ea9c1545913036a48ab9b2931950a7b4cf3298a73adb500d372
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/mistral-5.md
  txt: https://mimirwiki.com/ja/wiki/mistral-5.txt
  json: https://mimirwiki.com/ja/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/ja/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/ja/wiki/mistral-5](https://mimirwiki.com/ja/wiki/mistral-5)

# Mistral 5

> NVIDIAとのNemotron Coalitionを通じて共同事前トレーニングされた両プレビューモデルは、テキストと画像の入力を受け付け、テキストを出力し、100万トークンのコンテキストウィンドウをサポートし、調整可能な推論負荷（低、高、最大）を提供します。Mistral 5 Nanoは全体95.2B、アクティブ6.7Bパラメータを搭載し、単一のH100またはH200 GPUで動作します。一方、Mistral 5 Flashは全体422.1B、アクティブ24.1Bパラメータにスケールアップします。両モデルはMistral 5 Ecosystem Open-Weight Licenseを採用しており、Model-as-a-Serviceプロバイダーや直近12か月の収益が10億ドルを超える組織には別途商用契約が必要です。

Mistral 5（NemoChonkとも呼ばれる）は、フランスのAI企業Mistral AIが2026年12月17日にプレビュー公開したオープンウェイトのマルチモーダルMixture-of-Experts（MoE）AIモデルファミリーであり、Mistral 5 NanoとMistral 5 Flashから開始されます。

**別名:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, 미스트랄 5

## 主要な事実

- **開発者:** Mistral AI（Nemotron Coalitionを介してNVIDIAと共同事前トレーニング） [2]
- **プレビューリリース日:** 2026年12月17日（NanoおよびFlashプレビュー） [1]
- **Mistral 5 Nano サイズ:** 全体95.2B / アクティブ6.7Bパラメータ（1x H100またはH200） [2]
- **Mistral 5 Flash サイズ:** 全体422.1B / アクティブ24.1Bパラメータ（8x H100 / 4x H200 / 2x B200またはB300） [3]
- **コンテキストとモーダリティ:** 100万トークンのコンテキストウィンドウ、テキストおよび画像の入力、テキスト出力 [2]

## ファクトシート

- **開発者:** Mistral AI（NVIDIA共同） [1]
- **プレビュー日:** 2026年12月17日 [1]
- **プレビューモデル:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **アーキテクチャ:** Mixture-of-Experts (MoE)、n4-v6トークナイザー（約262k語彙） [2]
- **コンテキストウィンドウ:** 1,000,000トークン [2]
- **ライセンス:** Mistral 5 Ecosystem Open-Weight License（変更版MIT） [4]

## 概要と2026年12月のプレビュー

2026年12月17日、フランスのAIラボであるMistral AIは、NemoChonkの愛称を持つMistral 5モデルファミリーのプレビューを発表し、Mistral 5 NanoとMistral 5 Flashのオープンウェイトをリリースしました[1][6]。両モデルはNemotron Coalitionを通じてNVIDIAと共同で事前トレーニングされており、競合するオープンウェイトのフロンティアモデルよりも少ないアクティブパラメータで最先端クラスの推論およびコーディング能力を提供するよう設計されています[1][2][3]。TechCrunchの独自報道によると、Mistralのサイエンス担当VPであるPierre Stock氏は、このリリースがMistral Flash 4の4か月後に到着し、DeepSeekをはじめとする中国の主要AIラボに対抗することを目的としていると述べています[6]。

## モデルアーキテクチャと仕様

Mistral 5のプレビュー版はいずれも、スパースMixture-of-Experts（MoE）アーキテクチャを採用し、n4-v6トークナイザー（約262,000語彙）を使用しています。テキストと画像の入力を受け付け、テキストを出力し、100万トークンのコンテキストウィンドウをサポートし、リクエストごとの推論負荷コントロール（低、高、最大、デフォルトは高）を公開しています[2][3]。Mistral 5 Nano Preview（NemoChonk-Nano-95B-A7B-Preview）は、MXFP4精度で合計952億パラメータ、アクティブ67億パラメータを含み、単一のNVIDIA H100またはH200 GPUでサービングできるようにサイジングされています[2]。Mistral 5 Flash Preview（NemoChonk-Flash-422B-A24B-Preview）は、合計4221億パラメータ、アクティブ241億パラメータへとスケールし、8x H100、4x H200、2x B200、または2x B300ハードウェア上でエージェントおよびマルチステップコーディングのワークロードをターゲットにしています[3]。また、Mistralは両プレビューチェックポイントのセルフホストデプロイメントをサポートする専用のGitHubリポジトリも公開しました[5]。

## Mistral 5 Ecosystem Open-Weight License

寛大なApache 2.0リリースとは異なり、Mistral 5プレビューは変更版MITライセンスであるMistral 5 Ecosystem Open-Weight Licenseの下で配布されます[4]。このライセンスは、ほとんどの開発者にとって無料での使用、改変、ファインチューニング、配布を許可していますが、ライセンシーまたはその関連会社がModel-as-a-Service事業（第三者が入力、パラメータ、トレーニングデータを制御するAPIやホストされたエンドポイントを通じてモデルを公開すること）を運営している場合、または直近12か月の総収益が10億ドルを超える場合には、使用前にMistralからの個別の商用ライセンスが必要です[4]。このライセンスでは、モデルの機能が特定の機能にのみ埋め込まれているエンドユーザー製品はModel-as-a-Serviceの定義から除外され、別の規約に基づくMistral自身のホステッドサービスを通じた使用は許可されています[4]。

## 未確認の詳細とオープンな疑問

2026年12月18日現在、Mistral AIはプレビュー後の最終的なMistral 5チェックポイントの一般提供開始日を発表していません[1][2][3]。多様なハードウェア構成にわたる独立したサードパーティのベンチマーク測定や、変更されたオープンウェイトライセンスに基づく組織固有の法的判断については未確認のままです[4][6]。

## よくある質問

### Mistral 5 NanoとMistral 5 Flashの違いは何ですか？

Mistral 5 Nanoは全体95.2B、アクティブ6.7Bパラメータで単一のH100またはH200 GPUに収まります。一方、Mistral 5 Flashは全体422.1B、アクティブ24.1Bパラメータを持ち、マルチGPUセットアップ全体でより重いエージェントおよびコーディングワークロードを対象としています。 [2][3]

### Mistral 5プレビューモデルがサポートする入力とコンテキスト長は何ですか？

Mistral 5 NanoおよびMistral 5 Flashはどちらもテキストと画像の入力を受け付け、テキストを出力し、100万トークンのコンテキストウィンドウをサポートし、リクエストごとに低、高、または最大の推論負荷を許可します。 [2][3]

### Mistral 5の事前トレーニングでMistral AIと協力したのは誰ですか？

Mistral AIは、Nemotron Coalitionを通じてNVIDIAと共同でMistral 5 Nano PreviewおよびMistral 5 Flash Previewの事前トレーニングを行いました。 [1][2][3]

### どの企業でもMistral 5を無料でセルフホストできますか？

ほとんどの開発者はMistral 5 Ecosystem Open-Weight Licenseの下で重みを自由に使用および変更できますが、Model-as-a-Serviceプロバイダーおよび直近12か月の総収益が10億ドルを超える組織は、Mistralから個別の商用ライセンスを取得する必要があります。 [4]

## 引用できる文

- Mistral AIは2026年12月17日、Nemotron Coalitionを通じてNVIDIAと共同で事前トレーニングされたMistral 5 NanoおよびMistral 5 Flashのオープンウェイトとともに、Mistral 5（NemoChonk）プレビューファミリーを発表しました。 [1][2][3]
- Mistral 5 Nano Previewは全体95.2B、アクティブ6.7Bパラメータを持ち1台のH100またはH200 GPUで動作し、Mistral 5 Flash Previewは全体422.1B、アクティブ24.1Bパラメータを持ちます。 [2][3]
- 両プレビューモデルは、100万トークンのコンテキストウィンドウ、テキストと画像の入力およびテキスト出力、n4-v6トークナイザー（約262k語彙）、および調整可能な低・高・最大の推論負荷をサポートしています。 [2][3]
- Mistral 5 Ecosystem Open-Weight Licenseは変更版MITライセンスであり、Model-as-a-Serviceプロバイダーまたは直近12か月の総収益が10億ドルを超えるライセンシーには個別の商用契約が必要です。 [4]

## 年表

- 2026-12-17: Mistral AIは公式ブログ、Hugging Face、GitHubでMistral 5 NanoおよびMistral 5 Flashのプレビュー（NemoChonks）を発表します。 [1][2][3][5][6]

## 出典

1. Mistral 5. Nano and Flash. Mistral AI. 公開 2026-12-17. https://mistral.ai/news/mistral-5/ (閲覧 2026-12-18; tier 3: official site)
2. Mistral 5 Nano - NemoChonk 95B (Preview) モデルカード. Mistral AI (Hugging Face). 公開 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (閲覧 2026-12-18; tier 3: official site)
3. Mistral 5 Flash Preview (NemoChonk 422B) モデルカード. Mistral AI (Hugging Face). 公開 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (閲覧 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (閲覧 2026-12-18; tier 3: official site)
5. Mistral5-NemoChonk-Preview 公式リポジトリ. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (閲覧 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. 公開 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (閲覧 2026-12-18; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Mistral 5." 版 0e4bc855, 2026-12-18. https://mimirwiki.com/ja/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/ja/wiki/mistral-5](https://mimirwiki.com/ja/wiki/mistral-5)
