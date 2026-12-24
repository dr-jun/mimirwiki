---
title: "Ideogram 4.6 Layerize"
subtitle: "平面デザインを編集可能なレイヤーに分割する画像分解モデルおよびAPI"
canonical_url: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
language: ja
page_class: entity
revision_sha256: 564ca087c05dd4d7cfeefaeb60fc274044577410a5c12d482f94982ede340b9c
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize.jsonld
translations:
  en: https://mimirwiki.com/wiki/ideogram-4-6-layerize
  ko: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
  zh: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
  es: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
  de: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
  fr: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
  pt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  it: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize](https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize)

# Ideogram 4.6 Layerize

> Ideogram 4.6 Layerizeは、Ideogramが2026年12月22日に公開した画像分解モデルおよびAPIであり、1枚の平面画像（JPEG、PNG、WebP形式、最大50 MB）を補完済みの背景と、座標および重なり順を持つ透過オブジェクトレイヤーに分解する。オプションの`editable_text=true`により対応する文字を編集可能なテキストレイヤーとして抽出できるが、デザイン全体のSVG出力は保証されていない。

Ideogram 4.6 Layerizeは、カナダのトロントを拠点とする生成AI企業のIdeogramが2026年12月22日にリリースした画像分解モデルおよびAPIである。統合された1枚のラスター画像（JPEG、PNG、WebP形式、最大50 MB）を、再構築された背景レイヤーと、位置メタデータを伴う個別の透過前景オブジェクトレイヤーに分割する。デフォルトではテキストは画像レイヤー内に埋め込まれたままとなるが、`editable_text=true`を設定することで、再構築可能な文字を編集可能なテキストレイヤーとして抽出できる。Ideogramは自社のWebアプリケーションのほか、Runwareなどのサードパーティ製APIプラットフォームを通じても本モデルを提供している。

**別名:** Ideogram Layerize, Ideogram 4.6

## 主要な事実

- **リリース日:** 2026年12月22日 [6]
- **APIエンドポイント:** POST /v2/design/layerize/ideogram-4-6 [2]
- **最大入力ファイルサイズ:** 50 MB（JPEG、PNG、またはWebP） [2]
- **API料金（api-pricing表）:** /features/api-pricingには未記載（2026年12月24日時点）。モデルページでは基本料金0.04米ドル＋前景レイヤー1枚あたり0.03米ドル（上限0.94米ドル）と記載 (時点 2026-12-24) [1]
- **編集可能テキストのデフォルト設定:** false（有効化しない限りテキストは画像レイヤー内に残る） [2]

## ファクトシート

- **開発元:** Ideogram, Inc.（カナダ・トロント） [1]
- **種別:** 画像分解モデルおよびAPI [2]
- **リリース日:** 2026年12月22日 [6]
- **APIエンドポイント:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **入力形式・上限:** JPEG、PNG、WebP（最大50 MB） [2]
- **HTMLエクスポート用エンドポイント:** GET /v2/design/html/{layerize_id} [2]
- **SVG出力:** 利用可能な場合はテキストレイヤーごとのsvg_urlを提供。デザイン全体のSVG出力は保証されない [2]
- **API料金の記載状況:** api-pricingページには4.6 Layerizeの行なし。モデルページには1画像あたり0.04米ドル＋前景レイヤーごとに0.03米ドル（上限0.94米ドル）と記載 (時点 2026-12-24) [4]
- **サードパーティでの提供:** RunwareのモデルAPIカタログ (時点 2026-12-24) [5]

## Ideogram 4.6 LayerizeおよびIdeogramの概要

Ideogram 4.6 Layerizeは、元のレイヤー構造を持つソースファイルを必要とせずに、完成済みの平面グラフィックを構造化されたレイヤーへと分割するためにIdeogram, Inc.が2026年12月22日にリリースした画像分解モデルである。[1][6] Ideogramは、広告アセットの改変、見出しの翻訳、ポスター要素の再配置、平面アートワークからのオブジェクト分離といったワークフロー向けに本モデルを位置付けている。[1] Ideogram自身のWebアプリケーションおよびAPIに加え、本モデルはRunwareを含むサードパーティのモデルAPIドキュメントにも掲載されている。[1][5]

Ideogramは2023年8月、最高経営責任者（CEO）のモハマド・ノルージ（Mohammad Norouzi）率いる元Google Brainの研究者らによってトロントで設立された。[8] 同年8月、アンドリーセン・ホロウィッツ（Andreessen Horowitz）とインデックス・ベンチャーズ（Index Ventures）が主導し、AIX Ventures、Golden Ventures、Two Small Fish Venturesが参加するシード資金調達が実施された。法律事務所のOsler, Hoskin & HarcourtおよびSemiconductor Reportsはこのシードラウンドの調達額を2,230万米ドルと報じた一方、Private Equity Internationalは1,650万米ドルのシード案件と報じている。[7][8][9] 2024年3月には、アンドリーセン・ホロウィッツが主導し、インデックス・ベンチャーズ、レッドポイント・ベンチャーズ（Redpoint Ventures）、Pear VC、SV Angelが参加したシリーズAラウンドでIdeogramが8,000万米ドルを調達したとSemiconductor Reportsが報じた。[8]

## Ideogram 4.6 LayerizeのAPI仕様と出力

Ideogram v2 APIリファレンスによると、リクエストは`Api-Key`認証ヘッダーを付与した`multipart/form-data`形式で`POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6`に送信する。[2] ソースファイルには最大50 MBまでのJPEG、PNG、またはWebP画像を指定できる。[2] 任意の`prompt`フィールドを使用すると、分離またはグループ化したままにするオブジェクトやエフェクト（ボトルのラベルをボトルに付着させたままにする、自転車の影を残すなど）をモデルに指示でき、`prompt`を省略した場合はモデルが自動的にレイヤーを選択する。[1][2]

API仕様書には、以下の主要なパラメータおよび出力動作が記載されている。[2]

- **編集可能テキスト（`editable_text`）:** デフォルトは`false`であり、すべての文字はラスター画像レイヤー内に残される。`editable_text=true`を設定すると、再構築可能なテキストが単語、フォント詳細、レイアウト、塗りつぶし色、座標を含む編集可能なテキストレイヤーとして返される。再構築できない文字は画像レイヤー内に留まる。[2]
- **同期モードと非同期モード:** デフォルトでは、エンドポイントは処理完了まで待機し、レイヤー化されたデザインを`data[0]`内に返す。`async=true`を設定するか、HTTPSの`webhook_url`（Ed25519で署名）を指定すると、`GET /v2/generations/{generation_id}`をポーリングするための`generation_id`が返される。クエリパラメータ`dry_run=true`を使用すると、生成や課金を行わずにリクエストの検証と料金見積もりを実行できる。[2]
- **構造化レイヤードキュメント（`schema_version: 1`）:** 完了した各レスポンスには、キャンバスのピクセル寸法（`canvas.width`、`canvas.height`）と、背面から前面の順に描画される順序付き`layers`配列（`image`、`text`、`container`の各タイプ）が含まれ、ピクセル単位のバウンディングボックス（`box.x`、`box.y`、`box.width`、`box.height`）および任意の回転角度（度数）で記述される。[2]
- **HTMLおよびSVGエクスポート:** `data[0].layerize_id`を`GET /v2/design/html/{layerize_id}`に渡すことで、画像とフォントを含むスタンドアロンのHTMLファイルをダウンロードできる。個々の`text`レイヤーには、そのテキストレイヤー単体に対する有効期限付きの`svg_url`が含まれる場合がある。また、デザイン全体に対する別の`data[0].svg_url`が出力されることもあるが、IdeogramのAPIドキュメントは、Ideogram 4.6がデザイン全体のSVG出力を保証するものではないと明記している。[2]

なお、IdeogramはStudioのドキュメント内に`Layerize text`の別ページも維持しているが、これはIdeogram 4.6 Layerizeによるオブジェクトと背景の完全な分解ではなく、APIにおいてIdeogram 3.0を基盤とするベータ版のテキスト専用抽出機能を明示的に指している。[3]

## Ideogram 4.6 Layerizeの料金情報

2026年12月24日時点において、Ideogramの総合API料金表（`ideogram.ai/features/api-pricing`）には`/v2/design/layerize/ideogram-4-6`の行が記載されていない。[4] 同料金表には、以前のLayerizeエンドポイントのみが掲載されている。[4]

| エンドポイント / 項目名 | 出典ページ | 記載料金（2026年12月24日時点） | 対象範囲 |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | 表内に記載なし | Ideogram 4.6 Layerize（総合料金表では未確認） [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | 1画像あたり0.04米ドル＋前景レイヤー1枚あたり0.03米ドル（上限0.94米ドル） | 1Kおよび2Kで同一の記載料金。前景レイヤー30枚を超えると追加課金なし [1] |
| `/v2/design/layerize/ideogram-3`（`Layerize Text`） | `ideogram.ai/features/api-pricing` | 0.09米ドル | 以前のIdeogram 3.0テキストレイヤー用エンドポイント [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | 0.09米ドル | レガシーのv1エンドポイント [4] |

Ideogram 4.6 Layerizeのモデルページでは、それぞれ8枚の前景レイヤーを持つ広告1,000件のシナリオを280米ドル（1画像あたり0.28米ドル）と試算し、競合モデルに対する自社推計値であるNano Banana 3（0.4536米ドル以上）やSeedream 5.5（0.323米ドル）と比較している。[1] これらの比較はIdeogramが示すレイヤー単位の計算式および競合モデルの課金単位に関する仮定に基づいているため、あらゆるワークロードにわたるIdeogram 4.6 Layerizeの独立した課金検証は総合料金表には記載されていない。[1][4]

## Ideogram 4.6 Layerizeの報告されたベンチマークと独自テスト

公式製品ページにおいて、Ideogramは2K解像度でのIdeogram 4.6 Layerizeに関する複数の社内指標および引用指標を報告している。[1] これらの数値は統一された条件下で独立して再現されたものではなく、同社による報告値または引用値である。[1]

- **信頼性とレイテンシ（Ideogram社内テスト）:** 75枚の2Kテスト画像において、Layerizeは75件のリクエストすべて（100%）でレイヤーを返したのに対し、Nano Banana 3は72件（96%）、Seedream 5.5は70件（93.3%）であったと報告している。[1] Ideogramは、記載されている約37秒というLayerizeの処理時間は最適化後の別アップデートに基づくものであると注記しており、それ以前に計測された競合モデルの中央値（共通画像67枚におけるNano Banana 3の111.6秒、Seedream 5.5の112.8秒）との直接的な速度比を示すものではないと注意を促している。[1]
- **人間の選好度（Ideogramが引用するRapidataベンチマーク）:** Ideogramは、2026年12月21日に実施された7モデルにわたる約125,000件の回答を集めたRapidataの評価を引用し、総合スコアがSeedream 5.0 Proの1085（±16）に対してLayerizeは1117（±16）であったと報告している。[1]
- **社内ポスターの事例:** 社内画像57枚から選ばれた1枚の鉄道ポスターにおいて、抽出されたレイヤー数は26枚、再構築スコアは5点満点中4.33であったと報告している。[1]

Ideogram社外では、開発者のイヴァン・ムルザク（Ivan Murzak）が2026年12月23日にAI Game Dev上でゲームアートの実機テストを公開し、Ideogram 4.6で生成した4枚の平面画像に対して計6回の2K呼び出しを実行した。[6] 各実行にはアップロード、キュー待機、ダウンロードを含めて42〜99秒を要し、定価ベースの合計費用は1.71米ドルであった。[6] ゲームメニューのモックアップは13枚の前景レイヤーにきれいに分離され、7つのテキスト項目すべてが正確に読み取られたうえ、うち6つはCinzelフォントに一致した。また、横スクロール画面のシーンでは実用的な2平面のパララックス（視差）分割が得られた（再配置後に約10%以上の差異が生じたピクセルは0.44%にとどまった）。[6] しかし、より細かい分割を要求した場合には崖の平面に穴が開いて裂けが生じ、キャラクターのリギング用テストでは輪郭の乱れ、隠れていた部分の平坦な塗りつぶし、盾の背後にある腕の欠損、首の隙間が生じたため実用に耐えないと報告された。[6] さらにこのテストでは、2048 × 1152の入力画像が2730 × 1536の出力キャンバスで返されたことや、一致したフォント（バナーにおけるLilita Oneなど）は元のロゴフォントを復元したものではなく近似にとどまることも指摘されている。[6]

## Ideogram 4.6 Layerizeの既知の制限事項

Ideogram自身のドキュメントでは、オブジェクトを移動した際に現れる隠れた背景領域は元のピクセルを復元したものではなくAIが推定して補完したものであると注記されており、特に重なりが大きい箇所では細部や影を目視で確認するよう推奨している。[1] 同様に、`editable_text=true`によるテキスト抽出はすべての文字の変換を保証するものではなく、装飾性の高い文字や復元不可能な文字はラスター画像レイヤー内に焼き付けられたまま残される。[2]

AI Game Devによる独自のレビューでは、Ideogram 4.6 Layerizeは輪郭が明瞭なオブジェクトについては安定して処理できたものの、柔らかい境界や霧を横切るような恣意的な分割は精度が劣っていたほか、キャラクターテストでは無地の背景上に小さなノイズ状のアーティファクトが見られたと補足されている。[6] また、キャンバスの寸法が入力画像のピクセル寸法と一致すると仮定せず、APIレスポンスからキャンバス寸法を読み取ることの重要性も強調されている。[6] 2026年12月24日時点において、Ideogramが引用するRapidataの概要や単独の執筆者による試行以外に、Ideogram 4.6 Layerizeを特に対象とした広範な複数モデルのサードパーティ製ベンチマーク結果は確認されていない。[1][6]

## よくある質問

### Ideogram 4.6 Layerizeは何をするモデルですか？

Ideogram 4.6 Layerizeは、統合された1枚のJPEG、PNG、またはWebP画像（最大50 MB）を受け取り、AIによって再構築された背景と、ピクセル座標および描画順序を備えた個別の透過前景レイヤーに分割します。`editable_text=true`を指定すると、再構築可能な文字も編集可能なテキストレイヤーとして返されます。 [1][2]

### Ideogram 4.6 Layerizeはデフォルトでテキストを編集可能な状態に保ちますか？

いいえ。v2 APIでは`editable_text`のデフォルト値は`false`となっており、明示的に`editable_text=true`を設定しない限りテキストは画像レイヤー内に残ります。また、このオプションを有効にした場合でも、モデルが再構築できない文字は画像レイヤー内に留まります。 [2]

### Ideogram 4.6 Layerizeはレイヤー化されたデザイン全体をSVGやHTMLとしてエクスポートできますか？

HTMLについては可能です。`GET /v2/design/html/{layerize_id}`を通じてスタンドアロンのHTMLファイルをダウンロードできます。SVGについては、個々のテキストレイヤーで有効期限付きの`svg_url`が提供される場合がありますが、IdeogramのAPIドキュメントでは、Ideogram 4.6はデザイン全体のSVG出力を保証しないと明記されています。 [2]

### Ideogram 4.6 Layerizeの公式API料金はいくらですか？

2026年12月24日時点で、Ideogramの総合API料金表（`ideogram.ai/features/api-pricing`）には`/v2/design/layerize/ideogram-4-6`が記載されておらず、旧バージョンの`ideogram-3`およびv1 Layerizeの項目（0.09米ドル）のみが掲載されています。一方、Ideogramの公式モデルページには、1画像あたり0.04米ドルに加えて前景レイヤー1枚あたり0.03米ドル（前景レイヤー30枚で上限0.94米ドル）と記載されています。 [1][4]

### Ideogram 4.6 Layerizeはキャラクターのリギングのような複雑な編集にどの程度対応できますか？

2026年12月23日にAI Game Devで公開されたゲームアートの独自テストでは、明瞭なUIモックアップや単純な前景オブジェクトは効果的に分離できましたが、キャラクターをリギング可能なパーツに分割する指示や、霧に覆われた崖を複数の平面に分割する指示では実用に耐えない結果となりました。 [6]

## 引用できる文

- Ideogramは、平面画像を再構築された背景と透過前景レイヤーに分割するIdeogram 4.6 Layerizeを2026年12月22日にリリースした。 [1][6]
- Ideogram 4.6 LayerizeのAPIエンドポイント（`POST /v2/design/layerize/ideogram-4-6`）は、最大50 MBのJPEG、PNG、またはWebPファイルを受け付ける。 [2]
- Ideogram 4.6 Layerize APIでは、`editable_text`のデフォルトは`false`であり、明示的に有効化しない限りテキストはラスター画像レイヤー内に残る。 [2]
- IdeogramのAPIドキュメントによれば、Ideogram 4.6 Layerizeは`GET /v2/design/html/{layerize_id}`によるスタンドアロンHTMLのダウンロードおよびテキストレイヤーごとのSVGリンクをサポートしているが、デザイン全体のSVG出力は保証していない。 [2]
- 2026年12月24日時点で`/v2/design/layerize/ideogram-4-6`は`ideogram.ai/features/api-pricing`に掲載されていないが、公式モデルページには1画像あたり0.04米ドル＋前景レイヤー1枚あたり0.03米ドル（上限0.94米ドル）と記載されている。 [1][4]
- Ideogramは、2026年12月21日のRapidataによる評価（7モデルにわたる約125,000件の回答）において、Ideogram 4.6 Layerizeが1117（±16）のスコアを記録したと報告している。 [1]

## 年表

- 2023-08-24: Ideogramがアンドリーセン・ホロウィッツとインデックス・ベンチャーズ主導のシード資金調達を経て、トロントで生成AIプラットフォームを立ち上げる。 [7][9]
- 2024-03-01: アンドリーセン・ホロウィッツが主導する8,000万米ドルのシリーズAラウンドをIdeogramが完了したとSemiconductor Reportsが報じる。 [8]
- 2026-12-21: 7つの画像レイヤー化モデルを比較したRapidataの人間評価の実施日としてIdeogramが引用している日付。 [1]
- 2026-12-22: IdeogramがIdeogram 4.6 Layerizeを発表する。 [6]
- 2026-12-23: AI Game Devが2K解像度におけるIdeogram 4.6 Layerizeのゲームアート実機テストを公開する。 [6]

## 出典

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (閲覧 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (閲覧 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (閲覧 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (閲覧 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. 公開 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (閲覧 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. 公開 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (閲覧 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. 公開 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (閲覧 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. 公開 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (閲覧 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. 公開 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (閲覧 2026-12-24; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Ideogram 4.6 Layerize." 版 564ca087, 2026-12-24. https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize](https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize)
