---
title: "EmbeddingGemma for Biomedicine"
subtitle: "ローカル医療検索、分類、RAG向けのGoogleのオープンウェイト・マルチモーダル生医学埋め込みモデル"
canonical_url: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
language: ja
page_class: entity
revision_sha256: 5230e357e0d136c486ed0ad47a1bf0618502d2371e10b80cfc8e7cf12ac4b065
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/ja/wiki/embeddinggemma-biomed](https://mimirwiki.com/ja/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> EmbeddingGemma 2（Gemma 4ベース）を基盤とする7億4000万パラメータの統合チェックポイントにより、開発者はテキスト専用で2億7000万個のアクティブパラメータ（メモリ約550MB）またはテキストとビジョンで4億4000万個のアクティブパラメータ（bfloat16で約880MB）をロードでき、8192トークンのコンテキストウィンドウ、512または256次元へのMatryoshka短縮、LiteRT-LMによるオンデバイス実行をサポートします。Googleは専門特化したベースラインに対して33の主要生医学タスク中32で優位性を示したと報告する一方、重みはHAI-DEF利用規約に準拠し、臨床製品での使用前にタスク固有の検証が必要であるとしています。独立した医療機関での再現性は未確認です。

EmbeddingGemma for Biomedicineは、GoogleがHealth AI Developer Foundations (HAI-DEF) のもとで2026年12月17日に公開した、コンパクトなオープンウェイト・マルチモーダル埋め込みモデルであり、医療画像、臨床テキスト、単一細胞遺伝子発現プロファイルを共有の768次元ベクトル空間にマッピングします。

**別名:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## 主要な事実

- **開発者:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **リリース日:** 2026年12月17日 [1]
- **アーキテクチャ・サイズ:** EmbeddingGemma 2 / Gemma 4ベース; 7億4000万統合 (テキスト2億7000万、テキスト+ビジョン4億4000万) [2]
- **出力・コンテキスト:** 768次元ベクトル (MRLにより512/256次元へ短縮可能); 8192トークンコンテキスト [2]
- **利用規約:** Health AI Developer Foundations (HAI-DEF) 利用規約 [6]

## ファクトシート

- **開発者:** Google Health / Google [1]
- **リリース日:** 2026年12月17日 [1]
- **ベースアーキテクチャ:** EmbeddingGemma 2 (Gemma 4ベース) [2]
- **モダリティ:** 医療画像 (2D/多視点)、臨床テキスト、単一細胞遺伝子発現 [2]
- **ベクトル次元:** 768次元 (MRLによる512または256次元への短縮) [2]
- **オンデバイスサポート:** LiteRT-LMバンドル (2.7億、4.4億、7.4億) [3]

## 概要とマルチモーダルの範囲

2026年12月17日、GoogleはHealth AI Developer Foundations (HAI-DEF) スイートの一部としてEmbeddingGemma for Biomedicineを公開しました[1][2]。モデルは直接文章の回答を生成するのではなく、数値の埋め込みを出力します。これにより、開発者は患者カルテを外部サーバーに送信することなく、多様な医療データにわたるローカルかつプライベートな検索、分類、検索拡張生成 (RAG) ワークフローを構築できます[2]。2Dおよび多視点の医療画像（放射線科、マンモグラフィ、皮膚科、眼科、組織病理学）、臨床テキスト（電子カルテ、メモ、ガイドライン、生医学文献）、直列化された単一細胞遺伝子発現プロファイルを、単一の768次元ベクトル空間に射影します[2]

## モジュール設計、コンテキストウィンドウ、オンデバイス実行

EmbeddingGemma 2（Gemma 4を使用）を基盤とする7億4000万パラメータの統合チェックポイントはモジュール式であり、開発者はテキスト専用ワークロード用に2億7000万個のアクティブパラメータ（bfloat16で約550MBのアクティブメモリ）またはテキストとビジョン用に4億4000万個のアクティブパラメータ（bfloat16で約880MB）をロードでき、すべてのバリアントが同じベクトル空間に射影されます[2]。モデルは、1回のパスで完全な放射線科レポート、複数リソースのFHIR患者サマリー、または4視点スクリーニングマンモグラフィをエンコード可能な8192トークンのコンテキストウィンドウをサポートし、小さなベクトルインデックス向けに768から512または256次元へのMatryoshka Representation Learning (MRL) 短縮をサポートします[2]。Googleは、Google Cloud Model Garden、Hugging Face、Kaggle、Google-Health GitHubリポジトリ、およびGoogle AI Edgeで文書化されたLiteRT-LMオンデバイスバンドルを通じて重みを配布しています[3][4][5]

## 開発者の評価と利用規約

開発者向けドキュメントにおいて、GoogleはEmbeddingGemma for Biomedicineが33の主要生医学タスク中32で専門特化したベースラインを上回ると報告しています。これには、MedSigLIPに対する27の画像および臨床テキストベンチマーク中の26、およびscFoundationに対する6つのヒト単一細胞リニアプローブベンチマークのすべてが含まれます[2]。多視点マンモグラフィ融合により、VinDr-MammoでのゼロショットBI-RADS AUROCが63.91（単一視点）から75.29（4視点）に向上し、モデルとMedGemma 2 26B A4Bの組み合わせにより、10の臨床およびマルチモーダルRAGベンチマークすべてで性能が向上しました[2]。モデルの重みはHealth AI Developer Foundations利用規約に準拠しており、Googleのモデルカードでは、報告されたスコアが特定の評価ベンチマークを反映していること、およびダウンストリームアプリケーションには専用のタスク固有の検証が必要であると指摘されています[3][6]

## 未確認の臨床的性能と制限事項

2026年12月18日現在、検索と分類に関する独立した医療機関環境での再現性、多様な臨床IT環境における実運用のコンピュートコスト、およびEmbeddingGemma for Biomedicineを基盤とする商用エンドユーザー製品の規制承認は未確認です[2][3][6]

## よくある質問

### EmbeddingGemma for Biomedicineは何を出力しますか？

自由形式の臨床テキストを生成するのではなく、類似性検索、分類、RAGリトリーバル用の768次元数値ベクトル（Matryoshka表現学習により512または256次元へ短縮可能）を出力します。 [2]

### どのような生医学データタイプを一緒に埋め込むことができますか？

2Dおよび多視点の医療画像（放射線科、マンモグラフィ、皮膚科、眼科、組織病理学）、臨床テキスト（EHR、メモ、ガイドライン、文献）、直列化された単一細胞遺伝子発現プロファイルを1つの共有ベクトル空間にエンコードします。 [2]

### EmbeddingGemma for Biomedicineはローカルまたはオンデバイスで実行できますか？

はい。bfloat16で約550MB（テキスト専用2.7億）または約880MB（テキストとビジョン4.4億）を使用し、ローカル病院やエッジワークフロー向けのLiteRT-LMオンデバイスバンドルとともに配布されています。 [2][3][4]

### モデルの重みにはどのようなライセンスや規約が適用されますか？

EmbeddingGemma for Biomedicineの重みの使用は、GoogleのHealth AI Developer Foundations (HAI-DEF) 利用規約に準拠しており、ダウンストリームの医療製品には独立したタスク固有の検証が必要です。 [3][6]

## 引用できる文

- Googleは、医療画像、臨床テキスト、単一細胞プロファイルを共有の768次元ベクトル空間にマッピングするため、Health AI Developer Foundations (HAI-DEF) のもとでEmbeddingGemma for Biomedicineを2026年12月17日に公開しました。 [1][2]
- モジュール式の7億4000万パラメータのチェックポイントにより、テキスト用に2億7000万のアクティブパラメータ（約550MB）、またはテキストとビジョン用に4億4000万（bfloat16で約880MB）のロードが可能であり、8192トークンのコンテキストウィンドウと512または256次元へのMRL短縮を備えています。 [2]
- Googleは、33の主要生医学タスクのうち32で専門特化したベースラインを上回る成果（MedSigLIPに対する27中26、scFoundationに対する6中6を含む）、およびMedGemma 2 26B A4Bを使用した10のRAGベンチマーク全体での改善を報告しています。 [2]
- 重みはModel Garden、Hugging Face、Kaggle、GitHub、およびLiteRT-LMを介してHAI-DEF利用規約のもとで配布され、臨床展開の前にタスク固有の検証が求められます。 [3][4][5][6]

## 年表

- 2024-11-15: Googleは、オープンな医療AIモデルの重みを規律するHealth AI Developer Foundations (HAI-DEF) 利用規約を更新します。 [6]
- 2026-12-17: GoogleはEmbeddingGemma for Biomedicineを発表し、開発者向けドキュメント、モデルカード、オープンウェイトを公開します。 [1][2][3]
- 2026-12-18: Google AI Edgeは、EmbeddingGemma for Biomedicine向けのLiteRT-LMオンデバイス展開ドキュメントを更新します。 [4]

## 出典

1. EmbeddingGemma for Biomedicine Official Announcement. Google. 公開 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (閲覧 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. 公開 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (閲覧 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. 公開 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (閲覧 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. 公開 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (閲覧 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (閲覧 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. 公開 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (閲覧 2026-12-18; tier 3: official site)

## このページを引用する

Mimirwiki. "EmbeddingGemma for Biomedicine." 版 5230e357, 2026-12-18. https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/ja/wiki/embeddinggemma-biomed](https://mimirwiki.com/ja/wiki/embeddinggemma-biomed)
