---
title: "MedGemma 2"
subtitle: "Googleが2026年12月に公開した、重みを公開した医療向けマルチモーダルAI基盤モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/medgemma-2
language: ja
page_class: entity
revision_sha256: 084ca9294ad47638410182396e820dafd00601ac9924223a4aae13c4ac4b46f0
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/medgemma-2.md
  txt: https://mimirwiki.com/ja/wiki/medgemma-2.txt
  json: https://mimirwiki.com/ja/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/ja/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/medgemma-2](https://mimirwiki.com/ja/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2は、Googleが2026年12月3日に公開した、重みを公開した医療AI開発者向けマルチモーダル基盤モデル群である。Gemma 4を基盤とし、医療用ツールの呼び出しとグラウンディングを標準で備える。サーバー向けの26B MoE（トークン当たり40億パラメータが有効）と、LiteRT-LMで端末上のオフライン実行に対応する軽量なE4B（RAM約4～5 GB）がある。Googleは、開発の出発点となるモデルであり、用途別のファインチューニングと検証が必要で、単独で臨床に使用できるツールではないとしている。

MedGemma 2は、Gemma 4アーキテクチャを基盤とし、ツール呼び出しに対応する、重みを公開したマルチモーダル基盤モデル群である。Googleが医療AIアプリケーションの開発を支援するため、Health AI Developer Foundations（HAI-DEF）プログラムの一環として2026年12月3日に公開した。

**別名:** MedGemma 2 E4B, MedGemma 2 26B MoE

## 主要な事実

- **開発元:** Google（HAI-DEFプログラム） [5]
- **公開日:** 2026-12-03 [6]
- **基盤アーキテクチャ:** Gemma 4 [5]
- **モデルの種類:** E4B（40億パラメータ）と26B MoE（トークン当たり40億パラメータが有効） [3]
- **端末上の実行環境:** LiteRT-LM（4ビット版E4BでRAM約4～5 GB） [4]

## ファクトシート

- **開発元:** Google / Google Research [2]
- **プログラム:** Health AI Developer Foundations（HAI-DEF） [5]
- **公開日:** 2026-12-03 [6]
- **アーキテクチャ:** Gemma 4（マルチモーダル対応、ツール呼び出し対応） [6]
- **サーバー向けモデル:** 26B MoE（40億パラメータが有効、bfloat16で約58 GB） [4]
- **エッジ向けモデル:** E4B（bf16で約18 GB、LiteRTの4/8ビット版で約4～5 GB） [4]
- **クラウドでのデプロイ:** Vertex AI Model Garden（HTTPSエンドポイント／バッチ予測） [4]
- **適用規約:** HAI-DEF利用規約 [3]

## MedGemma 2のモデル構成とアーキテクチャ

Googleは2026年12月3日、Health AI Developer Foundations（HAI-DEF）プログラムの一環としてMedGemma 2を公開した。Gemma 4アーキテクチャを基盤とし、医療用ツールの呼び出しとグラウンディングを標準で備える。[1][5][6] 異なる計算環境を想定した、指示チューニング済みの2種類のモデルが公開されている。[3][4]

- **MedGemma 2 26B MoE（A4B）**: サーバー向けの混合エキスパート（Mixture-of-Experts、MoE）モデル。総パラメータ数は260億で、トークンごとに40億が有効になる。16ビットのbfloat16形式での推論には約58 GBのメモリを要する。[3][4]
- **MedGemma 2 E4B**: 計算資源が限られる環境やローカルでの運用を想定した、40億パラメータの軽量マルチモーダルモデル。16ビットのbfloat16形式では約18 GBを要する。[3][4]

## クラウドでのデプロイと端末上でのオフライン実行

Googleは、インフラやプライバシーの要件に応じてMedGemma 2を導入できるよう、複数の方法を提供している。[4][5] クラウドでの利用を想定する場合、開発者は公式ノートブックを使ってローカルで試したり、Vertex AI Model Gardenを通じて拡張可能なHTTPSエンドポイントを展開したり、バッチ予測ジョブを実行したりできる。[4]

エッジ環境やオフラインの医療現場向けに、MedGemma 2 E4BはGoogle AI Edge LiteRT-LMを通じて、4ビットと8ビットを組み合わせた混合精度の `.litertlm` ビルドとして配布されている。モバイル、デスクトップ、ウェブの各環境で、実行時に約4～5 GBのRAMを使用する。[4][5] 公式ドキュメントでは、E4Bのローカル実行に専用GPUメモリ8 GB以上、または共有メモリ12 GB以上のシステムを推奨している。26B MoEのワークステーション上でのLiteRT-LM対応は評価中である。[5]

## 医療分野でのマルチモーダル機能とベースライン評価

MedGemma 2は、医療テキストに加え、放射線診断、組織病理学、皮膚科学の医用画像を処理できる。2次元画像の分類、疾患の経時的な進行の追跡、解剖学的な関心領域の検出に対応する。[3][5] 2026年12月3日付のGoogleのモデルカードによると、MedGemma 2 26B MoEの評価結果は、MIMIC-CXRでマクロ平均F1が89.8、CheXpert CXRでマクロ平均F1が51.2、PathMCQAで正解率68.0%、US-DermMCQAで77.2%、経時変化を扱うMS-CXR-Tで65.7%、Chest ImaGenomeの解剖学的領域のバウンディングボックス検出でIoUが54.2だった。MedGemma 2 E4Bの結果は同じ順に86.3、48.8、63.3%、68.5%、65.1%、53.7だった。[3]

## 検証要件と臨床利用の限界

Googleは、MedGemma 2のモデルカードと開発者向けドキュメントで、ベンチマークの数値は研究上のベースライン評価であり、臨床での性能を検証した結果ではないと強調している。[3][4] 開発者には、実際の運用に先立ち、HAI-DEF利用規約に従って、対象とする臨床業務の手順とデータセットに合わせてモデルをファインチューニングし、検証することが求められる。[3][4]

MedGemma 2は重みが公開された開発者向け基盤モデルであり、医療上の助言を提供するものではなく、規制対象の医療機器にも該当しない。2026年12月6日時点で、個々の医療機関での独立した臨床検証、製品ごとの規制当局による承認、多様な患者集団における性能はいずれも確認されていない。[3]

## よくある質問

### MedGemma 2 E4BとMedGemma 2 26B MoEの違いは何か？

MedGemma 2 26B MoEは、総パラメータ数が260億のサーバー向け混合エキスパートモデルで、トークンごとに40億パラメータが有効になる。bf16形式では約58 GBを要する。E4Bは40億パラメータの軽量モデルで、エッジ端末上のオフライン実行に対応する、RAM使用量が約4～5 GBのLiteRT-LM版も配布されている。 [4][5]

### MedGemma 2のベンチマークスコアは臨床での性能を示すのか？

Googleのモデルカードによると、公表スコアは研究用データセットを使ったベースライン評価の結果である。開発者は、具体的な臨床用途に合わせてモデルをファインチューニングし、検証する必要がある。 [3][4]

### MedGemma 2はクラウドに接続せず、オフラインで動作するか？

MedGemma 2 E4BはLiteRT-LMを使い、モバイル、デスクトップ、ウェブの各環境で端末上のオフライン実行に対応する。実行時のRAM使用量は約4～5 GBである。26B MoEのワークステーション上でのLiteRT-LM対応は評価中である。 [5]

### MedGemma 2は規制当局の承認を受けた医療機器か、医療上の助言を提供するものか？

MedGemma 2は、GoogleのHealth AI Developer Foundations利用規約が適用される開発者向け基盤モデルであり、承認済みの医療機器でも医療上の助言を提供するものでもない。これを基に開発された臨床用製品には、独立した検証と、適用される規制に基づく承認が必要となる。 [3]

## 引用できる文

- Googleは2026年12月3日、Health AI Developer Foundations（HAI-DEF）プログラムの一環として、Gemma 4アーキテクチャを基盤とするMedGemma 2を公開した。 [5][6]
- MedGemma 2には、トークンごとに40億パラメータが有効になる260億パラメータの混合エキスパートモデルと、軽量なE4Bの2種類がある。 [3][4]
- MedGemma 2 E4Bの4/8ビット版は、Google AI Edge LiteRT-LMを使い、モバイル、デスクトップ、ウェブの各環境で約4～5 GBのRAMを使用してオフラインで動作する。 [4][5]
- Googleのモデルカードによると、MedGemma 2 26B MoEは、MIMIC-CXRでマクロ平均F1が89.8、Chest ImaGenomeの解剖学的領域のバウンディングボックス検出でIoUが54.2だった。 [3]
- GoogleのMedGemma 2ドキュメントでは、開発者がHAI-DEF利用規約に従い、具体的な医療用途に合わせてモデルをファインチューニングし、検証することが求められている。 [3][4]

## 年表

- 2026-01-13: GoogleがMedGemma 1.5 4Bを公開し、CT、MRI、組織病理画像、経時的に撮影した胸部X線画像への対応を拡充。 [6]
- 2026-03-26: Googleが、850を超えるチームが参加したKaggleのMedGemma Impact Challengeの受賞者を発表。 [6]
- 2026-12-03: Googleが、Gemma 4を基盤とするMedGemma 2（E4Bと26B MoE）を公開。医療用ツールの呼び出しを標準で備え、LiteRT-LMによるエッジ実行に対応。 [1][4][6]

## 出典

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. 公開 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (閲覧 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. 公開 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (閲覧 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. 公開 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (閲覧 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. 公開 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (閲覧 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. 公開 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (閲覧 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. 公開 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (閲覧 2026-12-06; tier 3: official site)

*一般的な情報であり、医学的助言ではない。医療従事者の診察に代わるものではない。*

## このページを引用する

Mimirwiki. "MedGemma 2." 版 084ca929, 2026-12-06. https://mimirwiki.com/ja/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/ja/wiki/medgemma-2](https://mimirwiki.com/ja/wiki/medgemma-2)
