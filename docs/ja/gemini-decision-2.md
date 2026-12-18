---
title: "Gemini Decision 2"
subtitle: "テキスト、画像、音声、動画、PDFを対象に、単一のパスで確率およびルーブリックのスコアを出力するGoogle DeepMindのマルチモーダル決定モデル"
canonical_url: https://mimirwiki.com/ja/wiki/gemini-decision-2
language: ja
page_class: entity
revision_sha256: e906e314af0cf71fb51ac1462d28a6a0a6ebe51370a324543e3c6879fc5de220
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/ja/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/ja/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/ja/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gemini-decision-2](https://mimirwiki.com/ja/wiki/gemini-decision-2)

# Gemini Decision 2

> Gemini Decision 1（2026年11月11日リリース）の後継として2026年12月15日に発表されたGemini Decision 2は、3種類の質問形式（Yes/No、多肢選択、ルーブリック採点）をサポートしている。料金は入力トークン100万あたり0.10ドルで、出力トークン料金は無料である。Google AI StudioのGemini Decisions API、ビジネス向けGemini（パブリックプレビュー）、およびVercel AI Gatewayなどのゲートウェイ経由で利用可能であり、開発者はアップグレード時に確率の閾値を再調整する必要がある。

Gemini Decision 2は、Google DeepMindが開発・リリースしたマルチモーダルAI決定モデルである。共有された入力（テキスト、画像、音声、動画、PDF）をユーザー定義の分類やルーブリックの質問に対して評価し、自由記述テキストを生成することなく、構造化された確率スコアを単一のパスで返す。

**別名:** Google Gemini Decision 2, google/gemini-decision-2

## 主要な事実

- **開発元:** Google DeepMind [1]
- **リリース日:** 2026年12月15日 (時点 2026-12-17) [1]
- **サポートする入力:** テキスト、画像、音声、動画、PDFのネイティブ対応 [1]
- **API料金:** 入力トークン100万あたり0.10ドル、出力トークン料金は0ドル (時点 2026-12-16) [1]
- **質問の種類:** Yes/No（ブール値）、多肢選択、ルーブリック採点 [6]

## ファクトシート

- **モデル名:** Gemini Decision 2 [1]
- **開発元:** Google DeepMind [1]
- **リリース日:** 2026年12月15日 [1]
- **前身モデル:** Gemini Decision 1（2026年11月11日） [6]
- **出力タイプ:** 単一パスによる確率およびルーブリックのスコア（文章出力なし） [6]
- **価格:** 入力トークン100万あたり0.10ドル、出力トークン0ドル（AI Studioには無料枠あり） [6]
- **提供状況:** Google AI Studio、ビジネス向けGemini（プレビュー）、Vercel AI Gateway [1]

## 単一パスによる確率的スコアリングと生成チャットボットの違い

トークンごとに返答を生成する対話型のチャットボットとは異なり、Gemini Decision 2は、共有された入力（テキスト、画像、音声、動画、またはPDF）と固定されたユーザー定義の質問のセットを読み込み、すべての選択肢に対する構造化された確率スコアを1回のパスで出力する[1][4][6]。Decisions APIは、バイナリのYes/No判定、多肢選択ルーティング（`choice`）、および数値によるルーブリック採点（`score`）の3つの質問形式をサポートしている[4][5][6]。

2026年12月15日のリリース発表において、Google DeepMindは、Gemini Decision 2がArtificial Analysis Decision IndexにおいてGemini Decision 1から13ポイント向上しつつ処理速度も高速化したことを報告した。また、Decision 1が2026年11月11日にリリースされて以降、Gemini Decisions APIを通じて300億件以上の判定がスコアリングされたことが指摘されている[1][6]。

## 価格モデル、プラットフォームの可用性、および閾値の再調整

Gemini Decision 2は、Gemini Decision 1の価格体系を引き継いでおり、入力トークン100万あたり0.10ドル、出力トークン料金は0ドル（Google AI Studioの無料枠を含む）となっている。質問の数に関係なく、共有入力トークンはリクエストごとに1回課金される。なお、バッチ処理とコンテキストキャッシングはサポートされていない[1][6]。

| 統合 / 側面 | 文書化された動作 | 出典 |
| --- | --- | --- |
| Googleプラットフォーム | Google AI Studioおよびビジネス向けGemini / Google Cloudのパブリックプレビューで利用可能 | [1][2][3] |
| サードパーティ製ゲートウェイ | Vercel AI Gateway（`google/gemini-decision-2`）、OpenRouter、LangChain、LiteLLM、Pydantic AIなどを介してサポート | [5][6] |
| 閾値のキャリブレーション | Vercelの指摘によると、ブール値の確率が0から1の全範囲に広がり、スコアの信頼性が予測のクラスタリングを反映するようになったため、アップグレードするチームは既存の閾値を再確認する必要がある | [5] |

## 独立した技術評価に関する注記

上海ニューヨーク大学（NYU Shanghai）のリサーチITサービス（RITS）による2026年12月16日の技術レビューでは、Gemini Decision 2が123ミリ秒のレイテンシでDecision Indexの最高スコアに並んだことが強調された。一方で、入力トークン100万あたり0.10ドルという価格は、同じベンチマークスコアで並んだ競合モデルの約2.4倍のコストがかかることも指摘されている[6]。Googleのドキュメントとサードパーティによる分析の両方において、確率のキャリブレーションと決定閾値は、各デプロイメントのエラー許容度に依存することが強調されている[4][5]。

## Gemini Decision 2のスコープと未検証の要素

この記事は、Google DeepMindによる2026年12月15日の発表、Google CloudのGemini Decision 2およびDecisions APIのドキュメントとリリースノート、Vercelの12月15日付の変更履歴、および上海ニューヨーク大学RITSによる12月16日の技術分析に基づいている[1][2][3][4][5][6]。

2026年12月17日の時点で、高リスクの本番環境デプロイメントにおけるドメイン固有の実運用エラー率、独立した長期的なベンチマーク監査、およびサードパーティ製APIゲートウェイ間での価格やモダリティの違いについては、未確認のままである[5][6]。

## よくある質問

### Gemini Decision 2は、標準的なGeminiチャットボットとどのように異なりますか？

Gemini Decision 2は、単語ごとのテキスト返答を生成するのではなく、固定されたYes/No、多肢選択、またはルーブリックの質問に対して共有入力を評価し、出力トークン料金なしで単一パスで確率スコアを返します。 [1][6]

### Gemini Decision 2にはどのような入力と価格が適用されますか？

テキスト、画像、音声、動画、PDFの入力にネイティブ対応しており、価格は入力トークン100万あたり0.10ドル、出力トークン料金は0ドルです（Google AI Studioには無料枠があります）。共有入力トークンはリクエストごとに1回課金されます。 [1][6]

### Gemini Decision 1からアップグレードする際、開発者は何を確認すべきですか？

Vercelの変更履歴によると、リクエスト形式は変更されていないものの、ブール値の確率が0から1の全範囲に広がり、スコアの信頼性が予測のクラスタリングを反映するようになるため、既存の確率と信頼性の閾値を再確認する必要があります。 [5]

### Gemini Decision 2はどこで利用できますか？

Google AI StudioのGemini Decisions API、ビジネス向けGemini / Google Cloudのパブリックプレビュー、およびVercel AI Gateway、LangChain、OpenRouterなどのサードパーティ統合を通じて利用可能です。 [1][3][5][6]

## 引用できる文

- 2026年12月15日、Google DeepMindは、テキスト、画像、音声、動画、PDFの入力をネイティブでサポートするマルチモーダル決定モデル「Gemini Decision 2」をリリースした。 [1][2]
- Gemini Decision 2は、固定されたYes/No、多肢選択、またはルーブリック採点の質問に対して共有入力を単一パスで評価し、入力トークン100万あたり0.10ドル、出力トークン料金0ドルでスコアを提供する。 [1][4][6]
- Google DeepMindは、Artificial Analysis Decision IndexにおいてGemini Decision 1から13ポイントの向上を達成したと報告し、2026年11月11日のDecisions APIリリース以降、300億件以上の判定がスコアリングされたと述べた。 [1][6]
- Vercelは2026年12月15日にgoogle/gemini-decision-2をAI Gatewayに追加し、Decision 1からの移行時に既存の確率および信頼性の閾値を再確認するよう開発者に助言した。 [5]
- 2026年12月17日の時点で、専門分野における本番環境のエラー率や、サードパーティのデプロイメントゲートウェイ間での独立した検証結果は未確認のままである。 [5][6]

## 年表

- 2026-11-11: GoogleがGemini Decision 1を伴うGemini Decisions APIをローンチする。 [6]
- 2026-12-15: Google DeepMindが、Google AI Studioおよびビジネス向けGemini（パブリックプレビュー）にてGemini Decision 2をリリースし、同時にVercel AI Gatewayでも利用可能となる。 [1][3][5]

## 出典

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). 公開 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (閲覧 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (閲覧 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. 公開 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (閲覧 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (閲覧 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. 公開 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (閲覧 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. 公開 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (閲覧 2026-12-17; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Gemini Decision 2." 版 e906e314, 2026-12-17. https://mimirwiki.com/ja/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/ja/wiki/gemini-decision-2](https://mimirwiki.com/ja/wiki/gemini-decision-2)
