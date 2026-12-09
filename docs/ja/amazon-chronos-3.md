---
title: "Amazon Chronos-3"
subtitle: "AmazonがApache 2.0で公開した確率的時系列予測の基盤モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/amazon-chronos-3
language: ja
page_class: entity
revision_sha256: d44694a3b7a5fe2c0f07c6a5dddc2bfe6bf6444f6e63072f86a044762b458576
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/ja/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/ja/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/ja/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/ja/wiki/amazon-chronos-3](https://mimirwiki.com/ja/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Chronos-3は、chronos-3-tiny（2,500万パラメータ）からchronos-3-large（15億パラメータ）までの5サイズで提供され、単変量・多変量の予測や共変量を考慮した予測をゼロショットで行う。Chronos-2に比べ、最大コンテキスト長は8,192から32,768ステップに、出力する分位点は21から103水準（0.001〜0.999）に増えた。別の大規模言語モデル（LLM）がイベントの記述を構造化テキストに変換し、自然言語で予測を調整できる。合計・最大値・最小値の確率分布も直接予測できる。告知ブログ、GitHubのv3.0.0タグ、PyPIの3.0.0、Hugging Faceのモデルカードの日付は2026年12月4日で、READMEのNews欄の告知は同年12月6日付である。

Amazon Chronos-3は、Amazon Scienceが2026年12月にApache 2.0ライセンスでモデルの重みを公開した、確率的時系列予測の基盤モデル（TSFM）群である。

**別名:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## 主要な事実

- **開発元:** Amazon Science [1]
- **公開日:** 2026年12月4日（READMEのNews欄は12月6日付） [2]
- **ライセンス:** Apache 2.0 [2]
- **モデルサイズ:** 5種類（2,500万、4,600万、1億5,600万、4億7,300万、15億パラメータ） [2]
- **最大コンテキスト長:** 32,768ステップ [5]
- **分位点の水準:** 103水準（0.001〜0.999） [1]

## ファクトシート

- **開発元:** Amazon Science [1]
- **初回公開:** 2026年12月4日（v3.0.0） [3]
- **先行モデル:** Chronos（2024年）、Chronos-2 [7]
- **モデルサイズ:** tiny（2,500万パラメータ）からlarge（15億パラメータ）まで [2]
- **コンテキスト長:** 最大32,768ステップ [5]
- **分位点:** 103水準（0.001〜0.999） [1]
- **ライセンス:** Apache 2.0 [2]

## 概要と公開日

Amazon Scienceは、2024年3月にarXivで発表した時系列予測フレームワークChronos（arXiv:2403.07815）と、その後継のChronos-2を基に、Chronos-3のモデル群を開発し、その重みをApache 2.0ライセンスで公開した。[1][7] Amazon Scienceの告知ブログ、GitHub上の`chronos-forecasting`のリリースタグ`v3.0.0`、PyPIパッケージのバージョン`3.0.0`、Hugging Faceのモデルカードはいずれも2026年12月4日付である。GitHubリポジトリのREADMEにあるNews欄の告知は、同年12月6日付である。[1][2][3][4][5][6]

## モデル構成と仕様の拡張

Chronos-3は、エッジ環境からデータセンターまでの導入を想定し、パラメータ数の異なる5種類のモデルを提供する。`chronos-3-tiny`（2,500万パラメータ、49.5 MB）、`chronos-3-mini`（4,600万パラメータ、92.9 MB）、`chronos-3-small`（1億5,600万パラメータ、311 MB）、`chronos-3-base`（4億7,300万パラメータ、947 MB）、`chronos-3-large`（15億パラメータ、3.02 GB）である。[2][5][6] 各モデルは、単変量・多変量の確率的時系列予測と、共変量を考慮した確率的時系列予測にゼロショットで対応する。Chronos-2と比べて最大コンテキスト長は8,192から32,768時点へと4倍になり、確率予測で出力する分位点は21水準から、0.001〜0.999の範囲にわたる103水準へと増えた。[1][2][5]

## 自然言語による予測の調整と集約統計量の予測

Chronos-3では、主に2つの機能が追加された。第1に、自然言語で予測を調整し、祝日、販促活動、供給の途絶といった定性的な情報を予測に取り込める。Amazonの処理パイプラインでは、別の大規模言語モデルが自由記述のイベント情報を構造化テキストに変換し、Chronos-3がそれを過去の数値データとともに入力として受け取る。[1][2]

第2に、予測期間全体の合計、最大値、最小値といった集約統計量の確率分布を直接予測できる。これにより、各時点のサンプルを事後にモンテカルロ法で集約する必要がなくなる。[1][2][5]

## 現時点での制約と未確認事項

公開時点のAmazonのドキュメントでは、Chronos-3のファインチューニングへの対応は「近日提供予定」とされており、`chronos-forecasting` v3.0.0で主にサポートされるのはゼロショット推論である。[2][3] 自然言語による予測の調整では、対象分野に関する記述を外部のLLMで構造化してからChronos-3に渡す。2026年12月7日時点では、実運用での予測精度、処理全体の遅延とコスト、LLMによる変換誤りが予測に及ぼす影響、およびファインチューニングへの対応時期の詳細は確認されていない。[1][2]

## よくある質問

### Chronos-3は自然言語でどのように予測を調整するか？

別のLLMが祝日や販促活動などのイベントに関する自由記述を構造化テキストに変換する。Chronos-3はそのテキストを数値の時系列データとともに処理し、確率予測を調整する。 [1][2]

### バージョン3.0.0でChronos-3をファインチューニングできるか？

バージョン3.0.0では未対応である。公開時のAmazonのドキュメントではファインチューニングは近日提供予定とされており、このバージョンではゼロショットでの単変量・多変量予測と、共変量を考慮した予測が中心である。 [2][3]

### Chronos-3にはどのようなサイズのモデルがあるか？

Apache 2.0ライセンスで5種類のモデルチェックポイントが提供される。tiny（2,500万パラメータ、49.5 MB）、mini（4,600万パラメータ、92.9 MB）、small（1億5,600万パラメータ、311 MB）、base（4億7,300万パラメータ、947 MB）、large（15億パラメータ、3.02 GB）である。 [2][5][6]

### Chronos-3ではChronos-2から何が改良されたか？

最大コンテキスト長が8,192から32,768ステップに伸び、出力する分位点が21から103水準（0.001〜0.999）に増えた。自然言語による予測の調整と、集約統計量の直接予測も追加された。 [1][2][5]

## 引用できる文

- Amazon Chronos-3は、tiny（2,500万パラメータ）、mini（4,600万パラメータ）、small（1億5,600万パラメータ）、base（4億7,300万パラメータ）、large（15億パラメータ）の5サイズで、Apache 2.0ライセンスの下で公開された。 [2][5][6]
- Chronos-3の最大コンテキスト長は32,768ステップ（Chronos-2では8,192ステップ）で、出力する分位点は0.001〜0.999の103水準（Chronos-2では21水準）である。 [1][2][5]
- Chronos-3には、外部のLLMでイベントの記述を構造化テキストに変換して自然言語で予測を調整する機能と、合計・最大値・最小値を直接予測する機能が追加された。 [1][2]
- 2026年12月7日時点では、外部LLMによる変換に誤りがある場合の実運用での予測精度、推論サービス全体の提供コスト、Chronos-3のファインチューニング機能の公開日は確認されていない。 [1][2]

## 年表

- 2024-03-12: Amazonの研究者が、時系列予測に事前学習済み言語モデルのアーキテクチャを用いる初代Chronosの論文（arXiv:2403.07815）を公開する。 [7]
- 2026-12-04: Amazon ScienceがChronos-3の告知ブログ、GitHubリリースv3.0.0、PyPIパッケージ3.0.0を公開し、Hugging FaceでApache 2.0ライセンスのモデルチェックポイント5種類を公開する。 [1][3][4][5][6]
- 2026-12-06: GitHubのchronos-forecastingリポジトリのREADMEにあるNews欄に、Chronos-3の公開告知が掲載される。 [2]

## 出典

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. 公開 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (閲覧 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). 公開 2026-12-06. https://github.com/amazon-science/chronos-forecasting (閲覧 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). 公開 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (閲覧 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). 公開 2026-12-04. https://pypi.org/project/chronos-forecasting/ (閲覧 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). 公開 2026-12-04. https://huggingface.co/amazon/chronos-3-base (閲覧 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). 公開 2026-12-04. https://huggingface.co/amazon/chronos-3-large (閲覧 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. 公開 2024-03-12. https://arxiv.org/abs/2403.07815 (閲覧 2026-12-07; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Amazon Chronos-3." 版 d44694a3, 2026-12-07. https://mimirwiki.com/ja/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/ja/wiki/amazon-chronos-3](https://mimirwiki.com/ja/wiki/amazon-chronos-3)
