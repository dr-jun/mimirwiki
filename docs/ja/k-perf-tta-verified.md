---
title: "K-Perf TTA Verified"
subtitle: "実際のサービス負荷を想定して国産AI半導体の性能を評価する、韓国TTA認定の試験・認証サービス"
canonical_url: https://mimirwiki.com/ja/wiki/k-perf-tta-verified
language: ja
page_class: entity
revision_sha256: d3c8c127e1bdd3cafbf0cdb2a5116d3d49a3762aa86a3da8b98fb2c68a8ca05a
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/k-perf-tta-verified.md
  txt: https://mimirwiki.com/ja/wiki/k-perf-tta-verified.txt
  json: https://mimirwiki.com/ja/wiki/k-perf-tta-verified.json
  jsonld: https://mimirwiki.com/ja/wiki/k-perf-tta-verified.jsonld
translations:
  en: https://mimirwiki.com/wiki/k-perf-tta-verified
  ko: https://mimirwiki.com/ko/wiki/k-perf-tta-verified
  zh: https://mimirwiki.com/zh/wiki/k-perf-tta-verified
  es: https://mimirwiki.com/es/wiki/k-perf-tta-verified
  de: https://mimirwiki.com/de/wiki/k-perf-tta-verified
  fr: https://mimirwiki.com/fr/wiki/k-perf-tta-verified
  pt: https://mimirwiki.com/pt/wiki/k-perf-tta-verified
  ru: https://mimirwiki.com/ru/wiki/k-perf-tta-verified
  it: https://mimirwiki.com/it/wiki/k-perf-tta-verified
  hi: https://mimirwiki.com/hi/wiki/k-perf-tta-verified
  ar: https://mimirwiki.com/ar/wiki/k-perf-tta-verified
---

> Canonical page: [https://mimirwiki.com/ja/wiki/k-perf-tta-verified](https://mimirwiki.com/ja/wiki/k-perf-tta-verified)

# K-Perf TTA Verified

> 2026年12月16日にソウルで開催された「2026 AI半導体未来技術カンファレンス」で発表された K-Perf TTA Verified は、スループット、電力効率、精度にわたる38項目を、12のAIモデルと9種類のワークロードで試験します。ベースラインモデルに対する精度維持率99%以上を最低基準としています。初期の認証済みサーバー結果は、Rebellions の Rebel Server と FuriosaAI の RNGD ベースのサーバーを対象とし、公共調達と企業導入を支えるものとされています。TTA の単独告知文、製品ごとの詳細な試験表、詳細な開示規則は、いまだ確認できていません。

K-Perf TTA Verified は、韓国の電気通信技術協会（TTA）が2026年12月に開始した認定性能試験・認証サービスです。K-Perf ベンチマーク枠組みを用いて、国産AI半導体（NPU）を実際のサービス用ワークロードの下で評価します。

**別名:** K-Perf, K-Perf TTA Verified, 국산 AI 반도체 성능 인증

## 主要な事実

- **運営機関:** 電気通信技術協会（TTA）、韓国 [2]
- **正式発表:** 2026年12月16〜17日（2026 AI半導体未来技術カンファレンス、ソウル） [2]
- **評価範囲:** 38項目（性能、電力、精度）、12のAIモデル、9種類のワークロード、精度99%以上の基準 [2]
- **初期の検証済み製品:** Rebellions Rebel Server および FuriosaAI の RNGD ベースのサーバー（必須12シナリオに合格） [2]
- **政策の文脈（別個のもの）:** 政府の2027年AI半導体研究開発予算4,256億ウォン（KRW 425.6 billion）とは別個のもの [1]

## ファクトシート

- **プログラム名:** K-Perf TTA Verified [2]
- **認証機関:** 電気通信技術協会（TTA） [2]
- **国:** 韓国 [2]
- **基盤フレームワーク:** K-Perf（2025年12月に政府とAI半導体業界が共同で作成） [2]
- **試験指標:** 性能、電力効率、精度99%以上にわたる38項目 [2]
- **エッジNPUの標準化目標:** 2027年第1四半期（DeepX および Mobilint とのパイロット実施） [2]

## 立ち上げの背景と実環境NPU評価の設計

2026年12月16日にソウルで発表され、12月16〜17日にかけて韓国のテクノロジー系メディアで報じられた K-Perf TTA Verified は、2025年12月に韓国政府とAI半導体の需給企業が共同で作成した性能評価枠組み K-Perf の上に、電気通信技術協会（TTA）が運営する認定試験・認証サービスです。[2][3][4] TTA は、GPU（graphics processing unit）を中心とした従来のベンチマークでは、NPU（neural processing unit）の公正な評価が困難だと指摘しました。[2] 実際のサービス環境を反映するため、TTA は12を超える通信、クラウド、AIモデル事業者への聞き取りと、70を超える稼働中サービスの分析を行い、9つのワークロードプロファイルを定義しました。2026年6月のパイロットは4モデルでしたが、VLM（vision-language model）やエージェント型AIを含む12のAIモデルへと対象を拡大しました。[2][5] TTA は統一された試験ツールと条件の下で、性能、電力効率、精度にわたる38項目を検証します。速度の向上によって品質が犠牲にならないよう、ベースライン出力と比べて少なくとも99%の精度維持を求めています。[2]

## 初期のサーバー検証結果とエッジNPUへの拡大

立ち上げ時に TTA は、Rebellions の Rebel Server と FuriosaAI の RNGD アクセラレーターを搭載したサーバーの検証結果を公表しました。[2][3][5] カンファレンスでの報道によると、両システムは同時実行の各段階で、必須12シナリオをすべてエラーなく完了し、同時負荷が増すにつれて電力あたり性能が向上しました。サーバーごとに同時128リクエストを送るAIカスタマーサポート・チャットボットのシミュレーション試験では、応答が1.1秒以内に始まり、処理能力は約32,000リクエスト/時でした。[2] また TTA は、CCTV、ロボティクス、自動車向けワークロードを対象としたエッジAI半導体仕様を、2027年第1四半期に確定する計画です。DeepX および Mobilint とのパイロットでは、国産NPUの平均消費電力が5.05Wで、NVIDIA の Jetson Orin Nano の21.1Wと比較されています。[2]

## 公共調達における役割と、国家的なAI半導体予算との違い

TTA は、K-Perf TTA Verified の認証書が、公共調達における革新製品の指定、IITP・NIPA 実証事業の下での政府R&D成果の検証、企業導入の評価に用いられると述べています。また、KEPCO、Korea Financial Telecommunications and Clearings Institute (KFTC)、Upstage、SK Telecom が K-Perf を早期に採用していることにも言及しています。[2][4][6] K-Perf TTA Verified による個別製品の認証結果は、2026年12月16日に別途発表された、政府の2027年AI半導体投資予算4,256億ウォン（KRW 425.6 billion）とは区別されます。[1]

## 未確認の告知文と詳細な試験の開示

2026年12月18日時点で、K-Perf TTA Verified に関する TTA の単独公式告知ページは公開情報として取得できておらず、本概要は複数の韓国メディアによるカンファレンス報道の裏付けに依拠しています。[2][3][4] 細かな試験パラメーター、全38項目にわたるモデル別の完全なスコアカード、今後認証される製品の公開開示方針は、いまだ確認されていません。[2][5]

## よくある質問

### K-Perf TTA Verified は何を認証しますか？

TTA による認定試験・認証サービスで、12のAIモデルと9種類の実サービス向けワークロードを用い、性能、電力、精度の38項目でAI半導体（NPU）を評価します。精度維持率99%以上が求められます。 [2][3]

### 立ち上げ時点で、どの国産AI半導体製品が検証されましたか？

TTA は Rebellions の Rebel Server と FuriosaAI の RNGD ベースのサーバーの検証結果を公表しました。両製品とも、同時実行の各段階で必須12シナリオをエラーなく完了しています。 [2][5]

### 企業は K-Perf TTA Verified の認証書をどこで使えますか？

公共調達における革新製品の指定、政府R&Dおよび実証事業（IITP・NIPA）の検証、企業導入の審査に用いられることが想定されています。 [2][4]

### K-Perf TTA Verified と、韓国の2027年AI半導体予算（KRW 425.6 billion）との関係は？

K-Perf TTA Verified は TTA が運営する個別の性能試験・認証サービスです。2026年12月16日に発表された、より広範な2027年の国家AI半導体投資計画（4,256億ウォン）とは別のものです。 [1][2]

## 引用できる文

- TTA は2026年12月、ソウルの「2026 AI半導体未来技術カンファレンス」で K-Perf TTA Verified を正式に開始しました。2025年12月の K-Perf ベンチマーク枠組みを基盤としています。 [2][3][4]
- 本サービスは、性能、電力効率、精度にわたる38項目を、12のAIモデル（VLMとエージェント型AIを含む）と9種類のサービス系ワークロードで評価し、精度維持率99%以上を求めます。 [2][5]
- 公表された初期結果では、Rebellions の Rebel Server と FuriosaAI の RNGD ベースのサーバーが必須12シナリオに合格しました。TTA は2027年第1四半期にエッジAI半導体仕様を確定する計画です。 [2][5][6]
- K-Perf TTA Verified の認証書は、公共調達、IITP・NIPA の R&D検証、企業評価に用いられ、2027年の政府AI半導体予算（KRW 425.6 billion）とは区別されます。 [1][2][4]

## 年表

- 2025-12: 韓国政府とAI半導体の需給企業が、共同で K-Perf ベンチマーク基準を策定する。 [2]
- 2026-06: TTA が4つのAIモデルで、K-Perf の初期パイロット検証を実施する。 [2]
- 2026-12-16: TTA がソウルで K-Perf TTA Verified と Rebellions・FuriosaAI の初期検証結果を発表する。政府は4,256億ウォン規模の2027年AI半導体投資を発表する。 [1][2][5]

## 出典

1. Government to invest KRW 425.6 billion in AI semiconductors next year. Yonhap News Agency. 公開 2026-12-16. https://www.yna.co.kr/view/AKR20261216042400017 (閲覧 2026-12-18; tier 2: academic or news)
2. Verifying Rebellions and FuriosaAI performance: Domestic AI chip certification 'K-Perf' launches. Yonhap Infomax. 公開 2026-12-16. https://news.einfomax.co.kr/news/articleView.html?idxno=4449881 (閲覧 2026-12-18; tier 2: academic or news)
3. TTA launches domestic AI semiconductor performance evaluation certification service. DataNet. 公開 2026-12-17. https://www.datanet.co.kr/news/articleView.html?idxno=301405 (閲覧 2026-12-18; tier 2: academic or news)
4. TTA begins domestic AI semiconductor performance certification to support public market entry. ETNews. 公開 2026-12-17. https://m.etnews.com/20261217000223 (閲覧 2026-12-18; tier 2: academic or news)
5. TTA officially initiates domestic AI semiconductor certification 'K-Perf'. DigitalToday. 公開 2026-12-17. https://www.digitaltoday.co.kr/news/articleView.html?idxno=723285 (閲覧 2026-12-18; tier 2: academic or news)
6. TTA launches domestic AI semiconductor performance certification service. IT Chosun. 公開 2026-12-17. https://it.chosun.com/news/articleView.html?idxno=3000000003591 (閲覧 2026-12-18; tier 2: academic or news)

## このページを引用する

Mimirwiki. "K-Perf TTA Verified." 版 d3c8c127, 2026-12-18. https://mimirwiki.com/ja/wiki/k-perf-tta-verified
---

Canonical page: [https://mimirwiki.com/ja/wiki/k-perf-tta-verified](https://mimirwiki.com/ja/wiki/k-perf-tta-verified)
