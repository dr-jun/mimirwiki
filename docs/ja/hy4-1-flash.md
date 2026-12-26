---
title: "Tencent Hy4.1 Flash"
subtitle: "Tencent Hunyuanによる63.5BのEngramメモリと1Mコンテキストを備えた220BオープンウェイトMoEマルチモーダルモデル"
canonical_url: https://mimirwiki.com/ja/wiki/hy4-1-flash
language: ja
page_class: entity
revision_sha256: 45cb1dc3db9494ca0e55e6f10feec2ea158cfcdb1443c2e2e5cd30d72692ec9a
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ja/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/ja/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/ja/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/ja/wiki/hy4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hy4-1-flash
  ko: https://mimirwiki.com/ko/wiki/hy4-1-flash
  zh: https://mimirwiki.com/zh/wiki/hy4-1-flash
  es: https://mimirwiki.com/es/wiki/hy4-1-flash
  de: https://mimirwiki.com/de/wiki/hy4-1-flash
  fr: https://mimirwiki.com/fr/wiki/hy4-1-flash
  pt: https://mimirwiki.com/pt/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  it: https://mimirwiki.com/it/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/ja/wiki/hy4-1-flash](https://mimirwiki.com/ja/wiki/hy4-1-flash)

# Tencent Hy4.1 Flash

> Tencent Hy4.1 Flash（Hy4.1-flash）は、2026年12月24日にTencent Hunyuanが公開したオープンウェイトのマルチモーダルMoEモデルであり、オフィス編集、フロントエンド開発、コンピュータ操作（Computer-use）タスクを対象としている。総パラメータ数は約220B（言語バックボーン155.5B、Engramテーブル63.5B、ViT 0.43B、DFly2.1ドラフター0.85B）で、トークンあたりのアクティブ数は約12B、コンテキスト長は1,048,576トークン（OpenRouterでの最大出力は65,536トークン）である。OpenRouterにおける標準API定価は100万トークンあたり入力0.07ドル、出力0.281ドル、キャッシュ読み取り0.003ドルとなっている。テンセントはOSWorld 2.1で74.9%の成功率（Hy4 flash比+6.8ポイント）を自社報告しているが、第三者による独立検証はまだ確認されていない。Apache-2.0ではなく独自のTencent Hy License 1.0を採用しており、年間総収益5,000万米ドル超または月間アクティブユーザー（MAU）1億人超のMaaS事業者は、純粋な社内利用を除き個別の商用ライセンスが必要となる。

Tencent Hy4.1 Flash（tencent/Hy4.1-flash）は、2026年12月24日にTencent Hunyuan（テンセント混元）が公開したオープンウェイトのマルチモーダルMixture-of-Experts（MoE）AIモデルである。テキストおよび画像入力を受け付けてテキストを出力し、総パラメータ数は約2,200億（220B、うちEngram n-gramメモリが63.5B）、トークンあたりのアクティブパラメータ数は約120億（12B）、コンテキストウィンドウは100万（1M）トークンを備える。独自ライセンスであるTencent Hy License, Version 1.0の下で提供されている。

**別名:** Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash, テンセント Hy4.1 Flash

## 主要な事実

- **開発元 / 公開日:** Tencent Hunyuan / 2026年12月24日 [7]
- **アーキテクチャ:** 220B MoE（155.5B バックボーン + 63.5B Engram + 0.43B ViT + 0.85B DFly2.1）、約12B アクティブ [5]
- **コンテキスト長 / 最大出力:** 1Mトークン（1,048,576） / 最大出力65,536トークン（OpenRouter） [3]
- **API定価（OpenRouter）:** 1Mトークンあたり入力 $0.07 / 出力 $0.281 / キャッシュ読み取り $0.003 (時点 2026-12-26) [3]
- **ライセンス:** Tencent Hy License 1.0（収益5,000万米ドル超またはMAU 1億超のMaaSは個別契約が必要） [6]

## ファクトシート

- **モデル名:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **開発元:** Tencent Hunyuan（テンセント混元） [4]
- **公開日:** 2026年12月24日 [3]
- **モダリティ:** テキスト・画像入力 -> テキスト出力 [5]
- **パラメータ内訳:** 155.5B MoE + 63.5B Engram + 0.43B ViT + 0.85B DFly2.1（合計約220B） [5]
- **アクティブパラメータ:** テキスト11.3B + ビジョン0.43B（約12B/トークン、512中16のルーティング + 1共有） [5]
- **コンテキストウィンドウ:** 1,048,576トークン（vLLMレシピでの検証は131,072トークン） [1]
- **API定価:** 1Mトークンあたり入力 $0.07 / 出力 $0.281 / キャッシュ読み取り $0.003 [3]
- **公式量子化・ビルド:** BF16およびINT4 (tencent/Hy4.1-flash-INT4)、AngelSlim GGUFビルド [8]
- **ライセンス:** Tencent Hy License, Version 1.0（独自ライセンス、Apache-2.0ではない） [6]

## リリース、モダリティ、およびデプロイ環境

Tencent Hunyuanは**2026年12月24日**、前モデルであるHy4 flashのアップデート版として、日常のオフィス文書編集、フロントエンド開発、およびコンピュータ操作タスク（Webナビゲーション、フォーム入力、ファイル整理など）向けに**Tencent Hy4.1 Flash**（`tencent/Hy4.1-flash`）を公開した。[3][5][7][10] テキストと画像の入力をネイティブに受け付けてテキストを出力し、ツール呼び出しや構造化出力に加えて、推論（Reasoning）モードのオン・オフ切り替えに対応する。[3][5]

Hugging Face上でのBF16および公式INT4ウェイト（`tencent/Hy4.1-flash-INT4`）の公開と並行して、テンセントおよびコミュニティの開発者によりGGUFビルド（`AngelSlim/Hy4.1-flash-GGUF`）、**vLLM**のサービングレシピ、および**SGLang**のクックブックが公開された。[1][2][8][9]

## アーキテクチャ、Engramメモリ、およびローカル実行要件

公式GitHubの`README.md`および`config.json`によると、Hy4.1 Flashはidentity Hyper-Connections（`iHC`）で接続された**42層の言語バックボーン**（密なフィードフォワード層1層 + MoE層41層、隠れ層サイズ3,072、語彙サイズ120,832）を維持している。[5][10] Hy4と比較した主要な設計要素として、テンセントは**ハイブリッドアテンション**（IndexPool圧縮スパースアテンションとスライディングウィンドウアテンションを1:3で交互配置）、**LatentMoE**（**512個のルーティングエキスパートのうち16個がアクティブ** + 共有エキスパート1個）、およびマルチヘッドハッシュ検索で取得される**Engram n-gram埋め込み**の3点を挙げている。[5]

| コンポーネント | 公表パラメータ数 | 役割・備考 |
| --- | --- | --- |
| **言語バックボーン (MoE)** | 155.5B | 42層（Dense 1層 + MoE 41層）、トークンあたり**11.3Bアクティブ** [5] |
| **Engram n-gramメモリ** | 63.5B | README冒頭では64Bと概数表記。vLLMではデフォルトで**約127 GBのテーブル**をホストRAMに保持 [1][5] |
| **ビジョンエンコーダ (ViT)** | 0.43B | `SigLIP2-So400m-Patch16-Res512`をベースに調整（画像入力時にアクティブ） [5] |
| **DFly2.1ドラフター** | 0.85B | KVキャッシュとスパースインデックスを再利用する内蔵5層投機的デコーディング用ドラフター [5] |

チェックポイント自体は**1,048,576トークン**のコンテキストウィンドウをサポートしているものの（`config.json`およびOpenRouter）、**vLLMレシピ**の記載によれば、サービング例で検証済みの最大コンテキスト長は`131,072`トークンであり、**専用の`vllm/vllm-openai:hy41-flash` Dockerイメージ**が必須（公開済みの標準vLLM wheelは未対応）であるほか、GPUメモリとは別に**127 GBのEngramテーブル**がデフォルトで**ホストRAM**上に配置される。[1][10] ローカル量子化向けには、`AngelSlim/Hy4.1-flash-GGUF`において`Q4_K_M`（`156.79 GiB`、全体6.05 bpw / Engram除外時5.27 bpw）、`SPARK-4Bit`（`151.3 GiB`）、`SPARK-4Bit-Fast`（`148.6 GiB`）、`Q3_K`（`144.70 GiB`）、および`IQ2-AH`（`125.73 GiB`）が提供されている。[9]

## API料金と自社報告ベンチマーク

**OpenRouter**（2026年12月26日確認時点）における`tencent/hy4.1-flash`の標準API定価はHy4 flashと同額で、**入力100万トークンあたり0.07ドル**、**出力100万トークンあたり0.281ドル**、**キャッシュ読み取り100万トークンあたり0.003ドル**である（ただしプロバイダによる期間限定のプロモーション割引が掲載されており、Tencent Cloudでは`$0.035 / $0.1405 / $0.0015`、DeepInfraでは`$0.056 / $0.2248 / $0.0024`となっている）。[3][11] OpenRouter上の仕様では、コンテキストウィンドウは`1,048,576`トークン、最大生成（Completion）トークン数は**`65,536`トークン**と記載されている。[3]

またGitHubの`README.md`において、**テンセントは自社報告**として、`WorkBuddy`ハーネスを強化学習に統合した結果、**`OSWorld 2.1`で`74.9%`のタスク成功率**（Hy4 flash比で**+6.8パーセントポイント**）を達成したと発表している。[5][11] Vals AIやArtificial Analysisなどの独立した第三者機関によるベンチマーク再現・評価はまだ確認されていない。[11]

## Tencent Hy License, Version 1.0（Apache-2.0非互換）

Hy4.1 FlashはApache-2.0やMITライセンスの下では公開されて**いない**。同梱の`LICENSE`ファイルには、**`Tencent Hy License, Version 1.0`**が「Apache License, Version 2.0ではなく、Apache Software Foundationによる承認や提携を受けたものでもない」と明記されている。[6]

**第10条（追加商用条項 / Additional Commercial Terms）**に基づき、**Model-as-a-Service（MaaS）**事業（API経由などで第三者に推論やファインチューニングへのリモートアクセスを提供する事業）の運営者は、以下の基準の**いずれか**に該当する場合、本モデルまたは派生物の利用を開始・継続する前にテンセント（`hy_partners@tencent.com`）から**個別の書面によるライセンス**を取得しなければならない。[6]

- **収益基準（第10.2条(a)）:** 本モデルに由来するか否かを問わず、任意の連続する12か月間における全世界での総収益（グロス売上高）の合計が**5,000万米ドル**（または相当額）を超える場合。[6]
- **ユーザー数基準（第10.2条(b)）:** 運営者が提供するいずれかの製品またはサービスの月間アクティブユーザー数（MAU）が、任意の暦月において**1億人**を超える場合。[6]

なお、**第10.3条（社内利用 / Internal Use）**により、モデル、派生物、およびその出力のいずれも第三者に提供されない純粋な社内利用については、この制限の対象外となる。[6]

## 未確認事項

2026年12月26日時点で、引用元の資料において以下の事項は未確認のままである。

- **独立系ベンチマーク:** `OSWorld 2.1`（`74.9%`）、フロントエンド開発性能の主張、およびDFly2.1による高速化はいずれもテンセント自身の公開資料のみに基づいており、独立したリーダーボードでのスコアはまだ確認されていない。[5][11]
- **1Mコンテキスト完全利用時のサービング用ハードウェア要件:** モデルは1Mコンテキストを謳っているが、公開されているvLLMレシピでのテストは最大`131,072`トークンにとどまっており、1Mコンテキストフル稼働時のメモリ消費量やレイテンシ特性は未確認である。[1]
- **プロモーション料金の適用期間:** OpenRouter上のプロバイダによる一時的な割引（Tencent Cloudの50%オフ、DeepInfraの20%オフ）の終了時期は、参照した概要には明記されていない。[3]

## よくある質問

### Tencent Hy4.1 FlashはApache-2.0やMITライセンスで公開されていますか？

いいえ。独自の「Tencent Hy License, Version 1.0」を採用しており、Apache-2.0ではないことが明記されています。第10条により、直近12か月の全世界総収益が5,000万米ドルを超えるか、月間アクティブユーザー（MAU）が1億人を超えるMaaSプロバイダは、純粋な社内利用（第10.3条）を除き、個別の書面によるライセンス契約が必要です。 [6]

### Tencent Hy4.1 FlashのAPI利用料金はいくらですか？

OpenRouterにおける標準API定価は、入力100万トークンあたり0.07ドル、出力100万トークンあたり0.281ドル、キャッシュ読み取り100万トークンあたり0.003ドルで、Hy4 flashから据え置かれています。2026年12月26日時点では、一部プロバイダがOpenRouter上で期間限定のプロモーション割引を提供しています。 [3][11]

### Hy4.1 Flashのパラメータ数とコンテキスト長はどのくらいですか？

総パラメータ数は約2,200億（220B：MoEバックボーン155.5B、Engramメモリ63.5B、ViT 0.43B、DFly2.1ドラフター0.85B）で、トークンあたりのアクティブパラメータは約120億（12B：テキスト11.3B + ビジョン0.43B）です。最大100万（1,048,576）トークンのコンテキストウィンドウに対応していますが、vLLMの公開サービングレシピで検証されているのは131,072トークンまでです。 [1][5][10]

### Hy4.1 Flashをローカルで実行するにはどの程度のハードウェアメモリが必要ですか？

vLLMのデフォルト構成では、GPUメモリとは別に127 GBのEngramテーブルがホストRAM上に保持されるほか、専用のDockerイメージ（vllm/vllm-openai:hy41-flash）が必要です。コミュニティによるGGUFビルドのファイルサイズは、125.73 GiB（IQ2-AH）から156.79 GiB（Q4_K_M）の範囲となっています。 [1][9]

### OSWorld 2.1での74.9%というスコアは第三者によって検証されていますか？

いいえ。OSWorld 2.1におけるタスク成功率74.9%（Hy4 flash比+6.8ポイント）という数値はテンセントのGitHub READMEに記載された自社報告値であり、独立した第三者機関によるベンチマーク評価はまだ確認されていません。 [5][11]

## 引用できる文

- Tencent Hunyuanは2026年12月24日、1,048,576トークンのコンテキストを備えたオープンウェイトのマルチモーダルMoEモデルとしてHy4.1 Flash（tencent/Hy4.1-flash、総計約220B：バックボーン155.5B、Engram 63.5B、ViT 0.43B、DFly2.1 0.85B、トークンあたり約12Bアクティブ）を公開した。 [5][7][10]
- OpenRouterに掲載されている標準API料金は100万トークンあたり入力0.07ドル、出力0.281ドル、キャッシュ読み取り0.003ドル（最大生成65,536トークン）であり、Hy4 flashの料金と一致している。 [3][11]
- テンセントはOSWorld 2.1のタスク成功率を74.9%（Hy4 flash比+6.8パーセントポイント）と自社報告しているが、独立したベンチマーク再現はまだ確認されていない。 [5][11]
- vLLMレシピによると、Hy4.1 Flashの実行には専用のvllm/vllm-openai:hy41-flash Dockerイメージが必要であり、検証済みコンテキスト長は最大131,072トークンで、デフォルトでは127 GBのEngramテーブルをホストRAMに保持する。 [1]
- Tencent Hy License, Version 1.0（Apache-2.0ではない）は、12か月間の全世界総収益が5,000万米ドル超またはMAU 1億人超のMaaS事業者に対し個別の商用ライセンス取得を義務付けているが、純粋な社内利用は免除される。 [6]

## 年表

- 2026-12-24: Tencent HunyuanがオープンウェイトモデルHy4.1 Flash（BF16およびINT4）をTencent Hy License 1.0の下でHugging FaceおよびGitHubに公開。 [3][6][7][8]
- 2026-12-26: OpenRouterが標準API料金（$0.07/$0.281/$0.003）を掲載し、各種サービングレシピ（vLLM、SGLang、AngelSlim GGUF）が公開。 [1][2][3][9]

## 出典

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (閲覧 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (閲覧 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. 公開 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (閲覧 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub Repository). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (閲覧 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (閲覧 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (閲覧 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (Model Card). Hugging Face (Tencent). 公開 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (閲覧 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (Model Card). Hugging Face (Tencent). 公開 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (閲覧 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (Quantized GGUF Builds). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (閲覧 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (閲覧 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. 公開 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (閲覧 2026-12-26; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Tencent Hy4.1 Flash." 版 45cb1dc3, 2026-12-26. https://mimirwiki.com/ja/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/ja/wiki/hy4-1-flash](https://mimirwiki.com/ja/wiki/hy4-1-flash)
