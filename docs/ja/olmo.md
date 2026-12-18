---
title: "Olmo (Open Language Model、OLMo)"
subtitle: "モデルの重み、学習データ、コードを公開するAllen Institute for AIのオープン言語モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/olmo
language: ja
page_class: entity
revision_sha256: f8231a91904e5dacf1cefb4ec82ba83b473c01596100089932135faf6d660187
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/olmo.md
  txt: https://mimirwiki.com/ja/wiki/olmo.txt
  json: https://mimirwiki.com/ja/wiki/olmo.json
  jsonld: https://mimirwiki.com/ja/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/ja/wiki/olmo](https://mimirwiki.com/ja/wiki/olmo)

# Olmo (Open Language Model、OLMo)

> 2024年2月の論文で初公開されたOlmoシリーズは、Ai2がオープンウェイト、Dolma学習データ、学習コードをセットで提供するモデル群である。2026年12月10日のNeurIPSにおいて、Ai2とGoogle Cloudは次世代Olmoの初期成果を公開した。総パラメータ数726億、トークンあたりのアクティブパラメータ数41億の混合専門家（MoE）モデルであり、3,072基のGoogle Cloud TPU v4チップを用いて14兆トークンを17.8日間で事前学習し、現在は事後学習が進行中で、2027年初頭の公開を目指している。

Olmo（Open Language Model、当初の表記はOLMo）は、言語モデルの再現性ある研究を支えるため、モデルの重みに加えて学習データ、学習コード、評価手順をともに公開しているAllen Institute for AI（Ai2）開発のオープン言語モデル群である。

**別名:** Olmo, OLMo, Open Language Model

## 主要な事実

- **開発元:** Allen Institute for AI (Ai2) [1]
- **初出論文:** 2024年2月1日 (arXiv:2402.00838) [4]
- **次世代アーキテクチャ:** 総パラメータ726億 / アクティブ41億 MoE (時点 2026-12-10) [1]
- **TPU事前学習:** 14兆トークン・17.8日間 (TPU v4 3,072基) [1]
- **公開目標時期:** 2027年初頭（事後学習を進行中） (時点 2026-12-13) [1]

## ファクトシート

- **開発元:** Allen Institute for AI (Ai2) [1]
- **初期公開:** 2024年2月（OLMo論文） [4]
- **公開成果物:** 重み、Dolmaデータ、学習コード [1]
- **次世代パラメータ数:** 総数726億 / トークンあたりアクティブ41億 [1]
- **学習ハードウェア:** Google Cloud TPU v4チップ 3,072基 [1]
- **現在の段階:** 事後学習中（2027年初頭目標） (時点 2026-12-13) [1]

## オープンサイエンスの理念とモデルの系譜

Allen Institute for AI（Ai2）は、商用言語モデルの閉鎖化が進む状況に対抗するため、2024年2月1日の論文（`arXiv:2402.00838`）でOLMo（Open Language Model）を発表し、モデルの重みとあわせて学習データ（Dolma）、学習コード、評価スイートを公開した。[1][3][4] 2024年2月以降のすべてのOlmoリリースにはこれらの成果物が含まれており、外部の研究者がデータの監査や学習の再現、モデル挙動の直接的な検証を行えるようになっている。[1][3]

TPU上で新世代モデルの学習を実施する前段階として、Google Cloudは2026年9月、MaxTextを用いてCloud TPU上でOlmo 3 7Bの事前学習と中間学習を再現できることを実証し、Ai2による元のPyTorch結果と一致することを確認してOlmoレシピの移植性を裏付けた。[1][7]

## 2026年12月発表の次世代MoEアーキテクチャ

2026年12月10日にアトランタで開催されたNeurIPSにおいて、Ai2とGoogle Cloudは次期Olmoの暫定詳細を共有した。[1][2][6] このモデルは総パラメータ数726億、トークンあたりのアクティブパラメータ数41億の混合専門家（MoE）アーキテクチャを採用しており、各MoE層でトークンごとに256のルーティング専門家のうち8つに加え、全トークンを処理する1つの共有専門家へ振り分ける。[1]

Olmo Hybridを基盤とするこのアーキテクチャは、2種類のアテンション機構を7:1のハイブリッド比率で組み合わせており、8層ごとに先行トークン全体に対するフルアテンションを適用する。[1] Ai2の予備評価では、この事前学習済みモデルはOlmo 3 32Bと同等以上の性能を示しつつ、学習計算量を約70%削減した。[1]

## Google Cloud TPU v4による事前学習

Ai2がモデルアーキテクチャ、Dolma学習データ、学習レシピ、評価を担当した一方、Google CloudはTPU v4ハードウェアを提供し、JAX、MaxText、Cloud Pathways（768ホストにわたるシングルコントローラ構成）、Pallasカスタムカーネル、Google Kubernetes Engine（GKE）にまたがるハードウェア協調設計で協力した。[1][5]

チームは3,072基のGoogle Cloud TPU v4チップによる単一スライスを用い、14兆トークンの事前学習を17.8日間（実経過時間422時間）で完了した。[1] この422時間のうち、406.5時間（96.3%）が学習ステップ、7.0時間（1.7%）がチェックポイント保存と評価、8.4時間（2.0%）が予期せぬ再起動からの復旧に充てられ、モデルFLOPs利用率（MFU）はピーク時で約30%に達した。[1]

## 公開スケジュールと未確定事項

Ai2は2026年11月に事前学習を完了し、2026年12月10日時点で事後学習がなお進行中であり、公開目標時期は2027年初頭であると報告した。[1][6]

2026年12月13日現在、この次世代モデルの最終名称、正確な公開日、事後学習完了後のベンチマーク成績は確定しておらず、学習計算量約70%削減という数値はOlmo 3 32BとのAi2社内予備比較に基づくものである。[1][6]

## よくある質問

### Olmoと重みのみを公開するオープンウェイトモデルとの違いは何ですか？

2024年2月の初回公開以来、Ai2のOlmoシリーズはモデルの重みだけでなく、学習データ（Dolma）、学習コード、評価手順も公開しており、研究者がパイプライン全体を再現して監査できるようになっています。 [1][3][4]

### 2026年12月に発表された次世代Olmoのパラメータ数はどれくらいですか？

総パラメータ数726億、トークンあたりのアクティブパラメータ数41億の混合専門家（MoE）モデルであり、各トークンを256のルーティング専門家のうち8つと1つの共有専門家にルーティングします。 [1]

### 次世代Olmoはどのように事前学習されましたか？

Ai2とGoogle CloudがJAX、MaxText、Cloud Pathways、Pallas、GKEを実行する3,072基のGoogle Cloud TPU v4チップ単一スライスを用い、14兆トークンを17.8日間（422時間）で事前学習しました。 [1][5]

### 次世代Olmoモデルはすでに公開されていますか？

いいえ。2026年12月13日時点で事後学習が進行中であり、Ai2は2027年初頭の公開を目標としています。最終的なモデル名や完了後の評価スコアはまだ確定していません。 [1][6]

## 引用できる文

- Ai2は2024年2月1日の論文（arXiv:2402.00838）でOLMoを初めて発表し、Olmoシリーズ全体を通じて重み、Dolma学習データ、学習コードを公開してきた。 [1][3][4]
- 2026年12月10日、Ai2は総パラメータ726億、トークンあたりアクティブパラメータ41億の次世代Olmo混合専門家モデルの初期事前学習結果を公開した。 [1][2][6]
- 次世代OlmoはJAX、MaxText、Cloud Pathwaysを用いた3,072基のGoogle Cloud TPU v4チップ上で、14兆トークンを17.8日間で事前学習された。 [1][5]
- 予備評価において、Ai2はOlmo 3 32Bと同等以上の性能を約70%少ない学習計算量で達成したと報告しており、2027年初頭の公開目標に向けて事後学習を継続している。 [1][6]

## 年表

- 2024-02-01: Ai2が最初のOLMo論文（arXiv:2402.00838）を発表し、重み、データ、コードを備えたオープン言語モデル群を開始する。 [4]
- 2026-09-24: Google CloudがMaxTextを用いてTPU上でOlmo 3 7Bの事前学習および中間学習を再現した事例研究を公開する。 [7]
- 2026-12-10: Ai2とGoogle CloudがNeurIPSで、3,072基のTPU v4チップで14兆トークンを事前学習した次世代72.6B/4.1B MoE Olmoの初期成果を共有する。 [1][2][6]

## 出典

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). 公開 2026-12-10. https://allenai.org/blog/google-cloud-neurips (閲覧 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (閲覧 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (閲覧 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). 公開 2024-02-01. https://arxiv.org/abs/2402.00838 (閲覧 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. 公開 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (閲覧 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. 公開 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (閲覧 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. 公開 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (閲覧 2026-12-13; tier 3: official site)

## このページを引用する

Mimirwiki. "Olmo (Open Language Model、OLMo)." 版 f8231a91, 2026-12-13. https://mimirwiki.com/ja/wiki/olmo
---

Canonical page: [https://mimirwiki.com/ja/wiki/olmo](https://mimirwiki.com/ja/wiki/olmo)
