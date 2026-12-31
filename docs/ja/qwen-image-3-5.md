---
title: "Qwen-Image-3.5"
subtitle: "Alibabaの画像生成・編集AIモデル：料金と制限"
canonical_url: https://mimirwiki.com/ja/wiki/qwen-image-3-5
language: ja
page_class: entity
revision_sha256: b92b7e5c81565df91abe6a87a048fd75284cf3c4837b43162282b1969a358598
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/qwen-image-3-5.md
  txt: https://mimirwiki.com/ja/wiki/qwen-image-3-5.txt
  json: https://mimirwiki.com/ja/wiki/qwen-image-3-5.json
  jsonld: https://mimirwiki.com/ja/wiki/qwen-image-3-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen-image-3-5
  ko: https://mimirwiki.com/ko/wiki/qwen-image-3-5
  zh: https://mimirwiki.com/zh/wiki/qwen-image-3-5
  es: https://mimirwiki.com/es/wiki/qwen-image-3-5
  de: https://mimirwiki.com/de/wiki/qwen-image-3-5
  fr: https://mimirwiki.com/fr/wiki/qwen-image-3-5
  pt: https://mimirwiki.com/pt/wiki/qwen-image-3-5
  ru: https://mimirwiki.com/ru/wiki/qwen-image-3-5
  it: https://mimirwiki.com/it/wiki/qwen-image-3-5
  hi: https://mimirwiki.com/hi/wiki/qwen-image-3-5
  ar: https://mimirwiki.com/ar/wiki/qwen-image-3-5
---

> Canonical page: [https://mimirwiki.com/ja/wiki/qwen-image-3-5](https://mimirwiki.com/ja/wiki/qwen-image-3-5)

# Qwen-Image-3.5

> Qwen-Image-3.5は、Alibabaが2026年12月30日に公開した画像生成・編集AIモデルであり、Alibaba Cloudのシンガポール国際ティアでは1K出力画像1枚あたり0.012ドル、入力写真1枚あたり0.008ドルで提供されている。1回のリクエストで最大10枚の写真を組み合わせることができ、透過背景の出力にも対応している。Alibabaは100回を超える編集を重ねても未編集領域が変化しないと主張しているが、独立した検証はまだ行われていない。モデルの重み（weights）は公開されておらず、ローカル環境へのインストールはできない。

Qwen-Image-3.5は、画像の作成と編集を目的として、Alibabaが2026年12月30日に公開したAIモデルである。ユーザーはテキストで情景を記述して新しい画像を生成したり、既存の写真にテキストの指示を添えて加工したりできる。Alibaba Cloudは、Qwen-Image-3.5をダウンロード可能なファイルではなく、ホスティング型のAPIとして提供している。

**別名:** Qwen Image 3.5, qwen-image-3.5

## 主要な事実

- **公開日:** 2026年12月30日 [1]
- **開発元:** Alibaba (Alibaba Cloud Model Studio) [1]
- **シンガポール国際料金:** 入力0.008ドル、1K出力1枚あたり0.012ドル、2K出力1枚あたり0.024ドル (時点 2026-12-30) [1]
- **最大参照入力数:** 1リクエストあたり最大10枚の入力画像 (時点 2026-12-30) [1]
- **オープンウェイト:** 非公開APIのみ（重みは一般非公開） (時点 2026-12-31) [5]
- **公開当日の編集ランキング:** Artificial Analysisで5位 (Elo 1,197)、Arenaで3位タイ (1,481) (時点 2026-12-30) [6]

## ファクトシート

- **開発元:** Alibaba (Qwenチーム) [5]
- **サービス基盤:** Alibaba Cloud Model Studio [1]
- **公開日:** 2026年12月30日 [1]
- **モデルID:** qwen-image-3.5 [1]
- **提供形態:** ホスティング型APIのみ（重みは非公開） (時点 2026-12-31) [5]
- **入力料金（シンガポール国際）:** 入力画像1枚あたり0.008ドル (時点 2026-12-30) [1]
- **出力料金（シンガポール国際）:** 1枚あたり0.012ドル (1K) / 0.024ドル (2K) (時点 2026-12-30) [1]
- **出力料金（グローバルおよび北京）:** 1枚あたり0.011307ドル (1K) / 0.022613ドル (2K) (時点 2026-12-30) [1]
- **最大出力ティア:** 2K（約2,048ピクセル） (時点 2026-12-30) [2]
- **1呼び出しあたりの参照画像数:** 1〜10枚 (時点 2026-12-30) [2]
- **透過背景:** force_rgbaで対応（consistent_editとは排他利用） (時点 2026-12-30) [2]
- **ネガティブプロンプト:** 非対応 (時点 2026-12-30) [1]
- **レート制限:** 毎分60リクエスト、同時非同期タスク10件 (時点 2026-12-30) [1]
- **出力URLの保持期間:** 24時間 (時点 2026-12-30) [2]

## Qwen-Image-3.5の概要

Qwen-Image-3.5は、Alibabaが2026年12月30日に公開した統合型の画像生成・編集AIモデルである。[1] ユーザーは文章で説明を与えて新しい画像を生成したり、既存の写真にテキストの指示を添えて編集したりすることができる。[1][2]

Alibabaは2026年12月30日、Alibaba Cloud Model Studioの新規公開モデル一覧にQwen-Image-3.5を追加した。[3] 開発者は、他のソフトウェアからホスティングされたモデルへリクエストを送信する仕組みであるAPIを通じてモデルを呼び出す。[2] 出力解像度は1K（1辺あたり約1,024ピクセル）と2K（1辺あたり約2,048ピクセル）の2段階が用意されている。[1][2]

## Qwen-Image-3.5のAPI料金とコスト例

2026年12月30日時点で、Alibaba Cloud Model Studioでは入力写真1枚ごと、および生成された出力画像1枚ごとに個別に課金される。[1] 下表はデプロイ範囲ごとの公式な画像単価である。[1]

| 範囲 | 入力写真（1枚あたり） | 1K出力（1枚あたり） | 2K出力（1枚あたり） |
| --- | --- | --- | --- |
| シンガポール（国際） | $0.008 | $0.012 | $0.024 |
| グローバル（シンガポール、バージニア、香港、フランクフルト、東京） | $0.007067 | $0.011307 | $0.022613 |
| 中国（北京） | $0.007067 | $0.011307 | $0.022613 |

編集を1回行うごとに入力画像をモデルへ再送信するため、編集を繰り返すと毎回入力料金が発生する。[2][6] 下表は、2026年12月30日時点のシンガポール国際料金に基づきOrcaRouterが算出した合計コストの試算例である。[6]

| タスク | 推定コスト |
| --- | --- |
| テキストから1K画像を1枚生成 | $0.012 |
| 写真1枚を編集して1K画像を出力 | $0.020 |
| 写真10枚を組み合わせて2K画像を1枚出力 | $0.104 |
| 写真1枚を連続100回編集（1K） | 約$2.00 |

サードパーティのプラットフォームも独自の料金体系でQwen-Image-3.5を提供している。[5] Venice.aiでは1K出力画像が0.02ドルから、2K画像が0.03ドルからとなっており、編集時には入力写真1枚につき0.01ドルが加算される。[5]

## Qwen-Image-3.5の機能

Alibaba Cloudのドキュメントには、Qwen-Image-3.5の画像作成・編集における主要機能として以下の5つが挙げられている。[1][2]

- **複数画像の合成：** 1回のリクエストで1〜10枚の参照写真を送信し、人物、製品、背景、スタイルを組み合わせることができる。[1][2]
- **対象を絞った編集コントロール：** 領域選択、マスク、ブラシによる注釈を使って編集箇所を指定できる。[1]
- **透過背景：** `force_rgba`を有効にすると透過背景（何もない背景）が生成され、製品やロゴ、アイコンを他のグラフィックの上にきれいに重ねることができる。[1][2]
- **反復編集：** `consistent_edit`を有効にすると反復編集モードに切り替わり、同じ画像を連続して複数回変更できる。[2]
- **多言語の画像内テキスト：** 数十の言語で画像内にテキストを描画できる。[1]

OrcaRouterが報じた公開時の情報では、画像内テキストの対応言語として中国語、英語、日本語、韓国語、スペイン語、ポルトガル語、ドイツ語、フランス語、アラビア語、ヒンディー語の10言語が挙げられている。[6] Alibabaは、Qwen-Image-3.5が100回を超える連続編集でもピクセル単位の一貫性を維持すると主張しているが、独立した検証結果はまだ公表されていない。[1][6]

`force_rgba`と`consistent_edit`はいずれもデフォルトでオフになっており、同一リクエスト内で両方を同時に有効にすることはできない。[2] 生成された画像のURLは24時間有効であるため、ユーザーは速やかにファイルをダウンロードする必要がある。[2] 目に見える透かし（ウォーターマーク）はデフォルトでオフになっている。[2]

## Qwen-Image-3.5の制限と利用方法

2026年12月31日時点でAlibaba Cloudおよびサードパーティの評価者によって文書化されているとおり、Qwen-Image-3.5には技術面および利用面でいくつかの制限がある。[1][5][6] 最大出力ティアは2Kであり、4K出力には対応していない。[1][5][6] また、AIに除外すべき要素を別途指示するネガティブプロンプト（negative prompts）にも非対応である。[1][2]

Alibaba Cloudは対象となる全リージョンにおいて、毎分60リクエストおよび同時実行される非同期タスク10件というレート制限を設けている。[1] OrcaRouterは公開当日、AlibabaがQwen-Image-3.5のパラメータ数やテクニカルレポートを公開していないことを指摘した。[6]

モデルをローカル環境で実行するために必要なファイルであるモデルの重み（model weights）が公開されていないため、ユーザーは自身のコンピュータにQwen-Image-3.5をダウンロードして利用することはできない。[5][6] 対照的に、AlibabaのQwenチームは以前、Qwen-Image-2.1の重みをQwen Research Licenseの下でHugging Face上に公開していた。[4] 現在、ユーザーはAlibaba Cloud Model Studio、またはVenice.aiなどのサードパーティAPIホストを通じてQwen-Image-3.5を利用できる。[1][3][5]

## Qwen-Image-3.5の公開当日ランキング

投票者がモデル名を伏せた画像を並べて比較する独立系のブラインド投票リーダーボードは、2026年12月30日にQwen-Image-3.5の初期ランキングを公開した。[6] Qwen-Image-3.5を販売していないと明言しているAIモデルルーティングサービスのOrcaRouterは、2026年12月30日時点の公開当日の数値を以下のように報じた。[6]

| リーダーボード | カテゴリ | 順位 | スコア |
| --- | --- | --- | --- |
| Artificial Analysis | 画像編集 (Image Editing) | 5位 | 1,197 |
| Artificial Analysis | オブジェクト単位の編集（追加・削除・置換） | 1位 | 1,231 |
| Artificial Analysis | テキストからの画像生成 (Text-to-Image) | 8位 | 1,190 |
| Arena | 単一画像編集 (Single-Image Edit) | 3位タイ | 1,481 |
| Arena | 複数画像編集 (Multi-Image Edit) | 4位 | 1,476 |
| Arena | テキストからの画像生成 (Text-to-Image) | 8位 | - |

Artificial AnalysisとArenaのスコアは投票者層や尺度が異なるため、数値スコアを直接比較することはできない。[6] Artificial Analysisにおける公開当日の画像編集順位は約6,000票に基づいており、これは既存の首位モデル群の得票数の約3分の1にとどまるため、今後の投票数の増加に伴って順位が変動する可能性がある。[6]

## よくある質問

### Qwen-Image-3.5とは何ですか？

Qwen-Image-3.5は、テキストからの画像生成や既存写真の編集を目的として、Alibabaが2026年12月30日に公開したホスティング型AIモデルです。Alibaba Cloud Model Studioを通じて、1回のリクエストで最大10枚の参照写真を送信したり、透過背景の画像を生成したりすることができます。 [1][2]

### Qwen-Image-3.5の画像1枚あたりの料金はいくらですか？

2026年12月30日時点のAlibaba Cloudのシンガポール国際範囲では、1K出力画像1枚あたり0.012ドル、2K出力画像1枚あたり0.024ドル、入力写真1枚あたり0.008ドルです。写真1枚を1Kに編集する場合は0.020ドルとなり、グローバルまたは北京の範囲では入力1枚あたり0.007067ドル、1K出力1枚あたり0.011307ドルが課金されます。 [1][6]

### Qwen-Image-3.5で透過背景を作成できますか？

4チャンネルのRGBA出力を行うforce_rgbaオプションを有効にすることで、透過背景を生成できます。同一のAPIリクエスト内でforce_rgbaとconsistent_editオプションを同時にオンにすることはできず、いずれもデフォルトではオフに設定されています。 [1][2]

### Qwen-Image-3.5をダウンロードして自分のコンピュータで実行できますか？

2026年12月31日時点でAlibabaがモデルの重みを一般公開していないため、ダウンロードしてローカル環境で実行することはできません。以前のQwen-Image-2.1モデルとは異なり、Alibaba Cloud Model StudioやVenice.aiなどのホスティング型APIを通じてのみ提供されています。 [4][5][6]

### Qwen-Image-3.5は何度も編集を繰り返した後も、写真の他の部分を変化させずに維持できますか？

Alibabaは、consistent_editを使用した場合、100回を超える連続編集を行っても編集対象外の領域が一貫して維持されると主張しています。この数値は公開デモに基づくAlibaba自身の主張であり、2026年12月30日時点でこれを検証した独立系の複数回編集ベンチマークは存在しません。 [1][2][6]

### 他の画像編集モデルと比較して、Qwen-Image-3.5のランキングはどうなっていますか？

2026年12月30日時点で、Qwen-Image-3.5はArtificial Analysisの画像編集部門で5位（1,197）、オブジェクト単位の編集部門で1位（1,231）を記録しました。Arenaでは単一画像編集部門で3位タイ（1,481）となっています。公開当日のこれらの順位はArtificial Analysisで約6,000票に基づくものであり、今後の得票数によって変動する可能性があります。 [6]

## 引用できる文

- Alibabaは2026年12月30日、統合型の画像生成・編集APIとしてAlibaba Cloud Model Studio上でQwen-Image-3.5を公開した。 [1][3]
- 2026年12月30日時点のAlibaba Cloudのシンガポール国際範囲において、Qwen-Image-3.5の料金は入力画像1枚あたり0.008ドル、1K出力画像1枚あたり0.012ドル、2K出力画像1枚あたり0.024ドルである。 [1]
- Qwen-Image-3.5は1リクエストあたり1〜10枚の参照画像を受け付け、出力解像度の上限は2Kであり、ネガティブプロンプトには対応しておらず、アカウントごとに毎分60リクエストの制限がある。 [1][2]
- Qwen-Image-3.5はforce_rgbaによる透過RGBA出力とconsistent_editによる連続編集に対応しているが、これら2つのパラメータは排他利用となっており、生成されたURLは24時間後に失効する。 [2]
- AlibabaはQwen-Image-3.5が100回を超える連続編集においてピクセル単位の一貫性を維持すると主張しているが、これは2026年12月30日時点で独立した検証が行われていないベンダー側の主張である。 [1][6]
- 以前のQwen-Image-2.1の重みがQwen Research Licenseの下でHugging Face上に公開されたのに対し、2026年12月31日時点でAlibabaはQwen-Image-3.5の重みを公開していない。 [4][5][6]
- 2026年12月30日時点でOrcaRouterが報じたところによると、Qwen-Image-3.5はArtificial Analysisの画像編集で5位（1,197）、オブジェクト単位の編集で1位（1,231）、Arenaの単一画像編集で3位タイ（1,481）、両リーダーボードのテキストからの画像生成で8位であった。 [6]

## 年表

- 2026-12-30: AlibabaがAlibaba Cloud Model StudioおよびサードパーティAPI上でQwen-Image-3.5を公開。 [1][3][5]

## 出典

1. qwen-image-3.5. Alibaba Cloud. 公開 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5 (閲覧 2026-12-31; tier 3: official site)
2. Qwen-Image image generation and editing text-to-image image-to-image API calling methods. Alibaba Cloud. 公開 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference (閲覧 2026-12-31; tier 3: official site)
3. Explore Qwen3, Wan2.6 & Latest Models on Model Studio. Alibaba Cloud. 公開 2026-12-31. https://www.alibabacloud.com/help/en/model-studio/newly-released-models (閲覧 2026-12-31; tier 3: official site)
4. Qwen/Qwen-Image-2.1 · Hugging Face. Qwen. https://huggingface.co/Qwen/Qwen-Image-2.1 (閲覧 2026-12-31; tier 3: official site)
5. Qwen Image 3.5: Pricing, Specs & Access | Venice. Venice.ai. https://venice.ai/models/qwen-image-3-5 (閲覧 2026-12-31; tier 2: academic or news)
6. Qwen-Image-3.5 Lands at #5 in Image Editing on Artificial Analysis. OrcaRouter. 公開 2026-12-30. https://www.orcarouter.ai/blog/qwen-image-3-5-launch-image-editing-rank (閲覧 2026-12-31; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Qwen-Image-3.5." 版 b92b7e5c, 2026-12-31. https://mimirwiki.com/ja/wiki/qwen-image-3-5
---

Canonical page: [https://mimirwiki.com/ja/wiki/qwen-image-3-5](https://mimirwiki.com/ja/wiki/qwen-image-3-5)
