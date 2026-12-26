---
title: "Ling-3.3-flash"
subtitle: "アントグループ（Ant Group）のinclusionAIによる、100万トークンのコンテキストウィンドウを備えたMITライセンスの5,600億パラメータ（アクティブ250億）ネイティブマルチモーダルMoE言語モデル"
canonical_url: https://mimirwiki.com/ja/wiki/ling-3-3-flash
language: ja
page_class: entity
revision_sha256: 78dbbd5f8b534f61204a65ec81d40d204e507ed6886e9088dae72ff188e52ef0
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/ja/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/ja/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/ja/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/ja/wiki/ling-3-3-flash](https://mimirwiki.com/ja/wiki/ling-3-3-flash)

# Ling-3.3-flash

> 2026年12月24日にMITライセンスで公開されたLing-3.3-flashは、Ling-3.2-flash（2026年12月7日公開）と同規模のパラメータ数を維持しつつ、圧縮スパースアテンション、72層のMoEバックボーン（ルーティング対象エキスパート512個、アクティブ8個）、およびオプションのDSpark投機的デコーディングを導入した後継モデルである。開発者のモデルカードにおける自己報告スコアでは、Artificial Analysis Intelligence Index v5.1.1（30から41）、Terminal-Bench-Science 0.1（19.1%から39.0%）、HLE Diamond（18.5から37.1）、AutomationBench-AA（64.4から78.7）においてLing-3.2-flashから大幅な向上が示されている。公式のvLLMおよびSGLangサービングレシピは、H200、B200、B300、GB300 GPUに対応している。

Ling-3.3-flashは、2026年12月24日にinclusionAI（アントグループ）がMITライセンスの下で公開したオープンウェイトのネイティブマルチモーダルMixture-of-Experts（MoE）言語モデルであり、総パラメータ数5,600億（SGLangのドキュメントでは約5,640億と記載）、トークンあたりのアクティブパラメータ数250億を備える。ブロックFP8形式の重みを採用し、1,048,576トークンのコンテキストウィンドウにわたってテキスト、画像、および動画の入力を受け付ける。

**別名:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## 主要な事実

- **開発元・ライセンス:** inclusionAI（アントグループ）、MITライセンス [3]
- **リリース日:** 2026年12月24日（Ling-3.2-flashの17日後） [3]
- **パラメータ数:** 総計5,600億（SGLang記載では約5,640億）、トークンあたりアクティブ250億 [5]
- **コンテキスト長・モダリティ:** 1,048,576トークン。テキスト、画像、動画入力 [4]
- **モデルカード主要ベンチマーク:** AAII v5.1.1: 41（3.2-flash比+11）、AutomationBench-AA: 78.7（自己報告値） [5]
- **SGLang 4× GB300におけるDSpark効果:** 幾何平均で1.36倍のストリーミング高速化（1K c=1: 124.9から201.7 tok/s） (時点 2026-12-25) [2]

## ファクトシート

- **モデルID:** inclusionAI/Ling-3.3-flash [3]
- **アーキテクチャ:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **バックボーン仕様:** 72層、512エキスパート（アクティブ8）、共有エキスパート1、隠れ層次元4,096 [4]
- **ビジョンエンコーダ:** qwen3_moe_vit（27層、隠れ層次元1,152、出力次元4,608） [4]
- **重みフォーマット:** FP8（e4m3、128×128ブロックサイズ）、ディスク容量約567 GB [2]
- **ライセンス:** MIT [3]
- **前身モデル:** inclusionAI/Ling-3.2-flash（2026年12月7日） [6]
- **Hugging Faceでの動向:** 1,283ダウンロード、293いいね（2026年12月26日時点） [3]

## Ling-3.3-flashのアーキテクチャとパラメータ構成

2026年12月24日にHugging Face上で**MITライセンス**（`en`、`zh`、`image-text-to-text`）の下で公開された`inclusionAI/Ling-3.3-flash`は、`Ling-3.2-flash`（2026年12月7日）の17日後に同一の公称パラメータ規模で登場したモデルである[3][6]。モデルカードには**総パラメータ数5,600億**および**トークンあたりのアクティブパラメータ数250億**と記載されている一方、SGLangの12月25日付デプロイメントドキュメントでは**総パラメータ数約5,640億**、重みのディスク容量を約**567 GB**としている[2][5]。

公式の`config.json`では`BailingMoeV3VLForConditionalGeneration`（`bailing_moe_v3_vl`）が定義されており、`bailing_hybrid`テキストバックボーン（**72層**、初期4層は密結合層、**隠れ層サイズ4,096**、**ルーティング対象エキスパート512個**のうち**トークンあたりアクティブ8個**＋共有エキスパート1個、語彙数**157,184**、コンテキスト長**1,048,576トークン**）と、`qwen3_moe_vit`ビジョンエンコーダ（**27層**、隠れ層サイズ1,152、出力隠れ層サイズ4,608）を組み合わせている[4]。重みには動的**ブロックFP8**（`e4m3`、`[128, 128]`ブロック）が使用されており、視覚層、埋め込み層、`lm_head`、および一部のインデクサやルータの射影層は非量子化のまま保持されている[4]。マルチモーダルプロセッサ（`BailingMM2Processor`）はカスタムコードとして提供されているため、vLLMとSGLangの双方のレシピで`--trust-remote-code`が指定されている[1][2]。

## Ling-3.2-flashに対する自己報告ベンチマークの向上

2026年12月26日時点で公開されているすべての精度および推論性能の比較は、検証済みの第三者リーダーボードページではなく、inclusionAIの公式`Ling-3.3-flash`モデルカード（`README.md`）に基づいている[5]。

| ベンチマーク（モデルカード自己報告） | Ling-3.2-flash | Ling-3.3-flash | 変化 |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 pts |
| Terminal-Bench-Science 0.1 | 19.1% | **39.0%** | +19.9 pp |
| HLE Diamond | 18.5 | **37.1** | +18.6 pts |
| AutomationBench-AA | 64.4 | **78.7** | +14.3 pts |
| GDP.pdf（全要件達成） | 24.8% | **38.0%** | +13.2 pp |
| AA-Omniscience ハルシネーション率（低いほど優秀） | 34.7% | **20.8%** | 相対 -40% |
| AA-Omniscience 精度 | 31.8% | **34.0%** | +2.2 pp |

READMEでは、モデルカードに掲載された一部の副次的評価においてカスタムハーネスの調整が行われたことが注記されている（例えば、`SkillsBench`や`Toolathlon`のサブセットにおける評価基準や環境の改善、およびClaude Codeを用いた`ProgramBench`、`SWE-Marathon v1.2`、`FrontierSWE v2`の実行など）[5]。

## vLLMとSGLangのサービングレシピおよびDSparkデコーディング

主要な2つのオープンソース推論エンジンは、リリース直後に専用のデプロイメントレシピを公開した[1][2]。

- **vLLM Recipes**: `vllm` nightly上でテンソル並列とエキスパート並列を併用した**8× H200** GPU構成を対象としており、圧縮スパースアテンション、ブロックFP8重み、画像・動画入力、プレフィックスキャッシング、チャンク単位のプレフィル（chunked prefill）、およびオプションのDSpark投機的デコーディングをサポートする[1]。
- **SGLang Cookbook（2026年12月25日更新）**: NVIDIA **GB300、B300、B200、およびH200** GPUに対応するDockerイメージ`lmsysorg/sglang:ling-3.3-flash`を提供し、自動`ling3`推論・ツール呼び出しパーサー、HiCache、プレフィルとデコードの分離（disaggregation）、および別個のドラフトチェックポイント`inclusionAI/Ling-3.3-flash-dspark`を用いたオプションの**DSpark**投機的デコーディングをサポートする[2]。

## SGLang 4× GB300（TP4）のスループットおよびGSM8K計測結果

SGLangの12月25日付ドキュメントでは、**4× NVIDIA GB300** GPU（テンソル並列度4、TP4）の単一ノード環境において、標準デコーディングと**DSpark**を比較した計測結果（生成トークン数512、キャッシュ済み入力トークンゼロ）が報告されている[2]。

| 入力トークン数 | 同時クライアント数 | 標準（出力 tok/s） | DSpark（出力 tok/s） | 高速化倍率 |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124.9 | **201.7** | 1.61× |
| 1K | 8 | 729.1 | **925.5** | 1.27× |
| 1K | 16 | 1,163.4 | **1,438.0** | 1.24× |
| 1K | 32 | 1,776.0 | **2,105.6** | 1.19× |
| 8K | 1 | 122.1 | **204.4** | 1.67× |
| 8K | 4 | 365.4 | **495.7** | 1.36× |
| 32K | 1 | 103.0 | **151.6** | 1.47× |
| 32K | 4 | 236.6 | **279.5** | 1.18× |

これら8つのワークロード全体で、DSparkは**幾何平均1.36倍の高速化**を記録した[2]。GSM8K（貪欲デコーディング、思考モードオフ、同時リクエスト数32、上限768トークン）では、標準デコーディングが**1,275/1,319（96.66%）**、DSparkが**1,273/1,319（96.51%）**のスコアとなった[2]。

## 検証状況および未確認事項

2026年12月26日時点で、`Ling-3.3-flash`について報告されているv5.1.1、`AutomationBench-AA`、`GDP.pdf`、`AA-Omniscience`、および`HLE Diamond`のスコアに対する**独立した第三者リーダーボードによる検証**（Artificial Analysis自体での掲載など）は確認されておらず、モデルカードのベンチマークはすべて開発者の自己報告にとどまっている[5]。また、リリースに際して査読付き論文や独立したテクニカルレポートのURLは公開されていない[3][5]。

DSpark投機的デコーディングを有効にするユーザーは、別個のドラフトリポジトリである`inclusionAI/Ling-3.3-flash-dspark`へのアクセス権を確認する必要があるほか、SGLangは検証済みの2つの単一ノードGB300レシピ以外の非デフォルトのPlayground設定変更については未検証であると明記している[2]。また、`Ling-3.3-flash`のREADMEでは総パラメータ数を5,600億としているのに対し、SGLangのクックブックではパラメータ数を約5,640億に丸めて記載している点にも留意が必要である[2][5]。

## よくある質問

### Ling-3.3-flashのパラメータ数とライセンスは何ですか？

モデルカードでは総パラメータ数5,600億（SGLangのドキュメントでは約5,640億）、トークンあたりのアクティブパラメータ数250億と記載されており、2026年12月24日に寛容なMITライセンスの下、ブロックFP8重み形式（ディスク上で約567 GB）で公開されました。 [2][3][5]

### Ling-3.3-flashはLing-3.2-flashからどの程度向上しましたか？

開発者の自己報告によるモデルカードによれば、Ling-3.3-flashはArtificial Analysis Intelligence Index v5.1.1で30から41、Terminal-Bench-Science 0.1で19.1%から39.0%、HLE Diamondで18.5から37.1、AutomationBench-AAで64.4から78.7、GDP.pdfで24.8%から38.0%へと向上し、AA-Omniscienceのハルシネーション率は34.7%から20.8%へと削減されました。なお、独立した第三者による検証はまだ確認されていません。 [5]

### 公式のvLLMおよびSGLangレシピではどのGPUがサポートされていますか？

vLLMのnightlyレシピはテンソル並列とエキスパート並列を用いた8× H200をデフォルトとしており、SGLangの12月25日付クックブックはNVIDIA GB300、B300、B200、およびH200 GPUに対応しています（TP4設定の4× GB300における単一ノード検証済みベンチマークを含む）。 [1][2]

### Ling-3.3-flashにおけるDSparkとは何ですか？

DSparkは、別個のドラフトチェックポイントであるinclusionAI/Ling-3.3-flash-dsparkを使用するオプションの投機的デコーディング構成です。4× GB300 GPU環境において、SGLangは8つのワークロードにわたり幾何平均で1.36倍のストリーミング高速化を計測しつつ、GSM8Kでもほぼ同等の精度（96.51%対96.66%）を維持しています。 [2]

### Ling-3.3-flashは画像や長尺の動画入力を処理できますか？

はい。27層のビジョンエンコーダと1,048,576トークンのコンテキストウィンドウを組み合わせたネイティブマルチモーダルモデルであり、テキスト、画像、および動画の入力をサポートしています（BailingMM2Processorのために--trust-remote-codeの指定が必要です）。 [2][4][5]

## 引用できる文

- inclusionAI（アントグループ）は2026年12月24日、1,048,576トークンのコンテキストウィンドウを備えテキスト、画像、動画入力に対応するLing-3.3-flashをMITライセンスの下で公開した。 [3][4][5]
- config.jsonでは、ブロックFP8（e4m3、128×128）量子化を用いた72層のbailing_hybrid MoEバックボーン（512エキスパート、トークンあたりアクティブ8、隠れ層サイズ4,096）と、27層のqwen3_moe_vitビジョンエンコーダが定義されている。 [4]
- モデルカードでは、Artificial Analysis Intelligence Index v5.1.1（30から41）、Terminal-Bench-Science 0.1（19.1%から39.0%）、HLE Diamond（18.5から37.1）、AutomationBench-AA（64.4から78.7）、およびAA-Omniscienceハルシネーション率（34.7%から20.8%）におけるLing-3.2-flashからの向上が自己報告されている。 [5]
- TP4構成の4× NVIDIA GB300 GPU上において、SGLangはDSpark投機的デコーディングが8つのワークロードで幾何平均1.36倍のストリーミング高速化を達成したと報告している（1K入力・同時接続数1で出力が124.9から201.7トークン/秒に上昇）。 [2]
- vLLM Recipesは、テンソル並列＋エキスパート並列、FP8、圧縮スパースアテンション、およびオプションのDSparkデコーディングを使用した8× H200 GPU向けのnightlyサービング構成を提供している。 [1]

## 年表

- 2026-12-07: inclusionAIがHugging Face上でLing-3.2-flashを公開。 [6]
- 2026-12-24: inclusionAIが5,600億/250億パラメータのMoE仕様と100万トークンのコンテキストを備えたLing-3.3-flashをMITライセンスの下でHugging Face上に公開。 [3][4][5]
- 2026-12-25: SGLangがLing-3.3-flashクックブックを更新し、DSparkサポートとともに4× GB300 TP4のスループットおよびGSM8Kベンチマークを追加。 [2]

## 出典

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (閲覧 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. 公開 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (閲覧 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). 公開 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (閲覧 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). 公開 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (閲覧 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). 公開 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (閲覧 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). 公開 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (閲覧 2026-12-26; tier 3: official site)

## このページを引用する

Mimirwiki. "Ling-3.3-flash." 版 78dbbd5f, 2026-12-26. https://mimirwiki.com/ja/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/ja/wiki/ling-3-3-flash](https://mimirwiki.com/ja/wiki/ling-3-3-flash)
