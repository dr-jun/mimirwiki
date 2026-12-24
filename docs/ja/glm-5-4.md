---
title: "GLM-5.4"
subtitle: "100万トークンのコンテキストを備えたZ.aiのオープンウェイト・マルチモーダルLoop Transformerコーディングモデル"
canonical_url: https://mimirwiki.com/ja/wiki/glm-5-4
language: ja
page_class: entity
revision_sha256: b664615c7d837f841b06d9b30da5c8e1691bab3cde7579988debeda2a3ab9640
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
alternates:
  md: https://mimirwiki.com/ja/wiki/glm-5-4.md
  txt: https://mimirwiki.com/ja/wiki/glm-5-4.txt
  json: https://mimirwiki.com/ja/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/ja/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/ja/wiki/glm-5-4](https://mimirwiki.com/ja/wiki/glm-5-4)

# GLM-5.4

> Vercel AI Gateway（2026年12月1日）、AutoClaw（12月3日）、Amazon Bedrock（12月4日）を通じてすでに提供されていたGLM-5.4は、2026年12月23日に公式のモデルウェイトと独自のGLM-5.4 LicenseがHugging Face（`zai-org/GLM-5.4`）で公開された。同ライセンスは自由な商用利用を認めているが、連続する任意の12か月間におけるライセンシーおよび関連会社の合計収益が10億米ドルを超えるMaaSプロバイダーは、事前にZ.AIのセキュリティ審査を通過する必要がある。SGLangでは検証済みレシピ60件と未検証レシピ21件が掲載されている。

GLM-5.4は、Z.aiがLoop Transformerアーキテクチャ（`glm_loop`）をベースに開発したフラッグシップのマルチモーダル・コーディングおよび多段階推論モデルである。78の固有の物理言語レイヤーを持ち、1回の順伝播（フォワードパス）あたり106回のレイヤーパス（`26 + 28×2 + 24`）を実行し、100万（1M）トークンのコンテキストウィンドウと最大128Kの出力トークンをサポートする。

**別名:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## 主要な事実

- **開発元・ウェイト公開:** Z.ai、2026年12月23日にHugging Faceでオープンウェイト公開 (時点 2026-12-23) [8]
- **ループレイヤー数:** 固有78レイヤー / 106パス（26+28×2+24） [10]
- **モデル規模（SGLang）:** ターゲット約744B（MTP込みで約754B）、アクティブ約42B [13]
- **コンテキスト・出力:** 入力1Mトークン、最大出力128K（mxfp8/bf16） [10]
- **ライセンス条件:** 12か月収益10億ドル超のMaaS事業者はセキュリティ審査が必須 [11]

## ファクトシート

- **開発元:** Z.ai [9]
- **アーキテクチャ:** Loop Transformer（glm_loop、固有78レイヤー / 106パス） [10]
- **バックボーン規模:** ターゲット約744B（MTP込みで約754B）、アクティブ約42B [13]
- **ウェイト公開日時:** 2026-12-23T11:21:22Z（Hugging Face） (時点 2026-12-23) [8]
- **ライセンス:** GLM-5.4 License（2026-12-23T15:32:13Z更新） [8]
- **コンテキスト / 最大出力:** 1Mトークン（1,048,576） / 128Kトークン [12]
- **入力モダリティ:** 動画、画像、テキスト、ファイル（出力：テキスト） [12]
- **Bedrock提供開始:** 2026年12月4日（CRISのみ） [3]
- **Bedrock料金:** 1Mトークンあたり Global $1.40/$4.40、US $1.54/$4.84 [3]

## GLM-5.4のLoop Transformerアーキテクチャとモダリティ

GLM-5.4は、Z.aiが初めてLoop Transformerアーキテクチャ（`model_type: "glm_loop"`、アーキテクチャ名 `GlmLoopForConditionalGeneration`）を採用して構築したモデルである[1][10]。`config.json`において、テキストバックボーン（`glm_loop_text`）は`num_hidden_layers: 78`を持ち、**`loop_prelude_layers: 26`**、**`loop_layers: 28`**、**`loop_coda_layers: 24`**で構成されている（`26 + 28 + 24 = 78`の固有の物理デコーダレイヤーであり、`layer_types`および`mlp_layer_types`の78個のエントリと一致する）[10]。**`loop_cycles: 2`**の設定により、中間の28レイヤーが1回の順伝播につき2回実行されるため、106個の個別ウェイトレイヤーを持つのではなく、処理順序において**`26 + (28 × 2) + 24 = 106`回のレイヤー実行**が行われる[10]。主な設定値には、`dtype: "bfloat16"`、`hidden_size: 6144`、`num_attention_heads: 64`、`n_routed_experts: 256`、`num_experts_per_tok: 8`、`first_k_dense_replace: 3`、`loop_swa_window: 128`、`max_position_embeddings: 1048576`（1Mトークン）、`num_nextn_predict_layers: 1`、`vocab_size: 154880`、および`mxfp8`量子化メタデータ（`fmt: "e4m3"`、`scale_fmt: "ue8m0"`、`weight_block_size: [1, 32]`）が含まれる。また、ビジョンエンコーダ（`glm_loop_vision`）は`hidden_size: 1024`、`out_hidden_size: 6144`、`depth: 24`を使用する[10]。

Z.aiはモデルカードおよびドキュメントにおいて、GLM-5.4が**2兆〜3兆（2T〜3T）パラメータ規模のモデル**に匹敵する知能レベルに到達していると述べているが、これは開発元による主張であり、独立した第三者機関による検証は行われていない[9][12]。Z.aiのAPIドキュメントには、動画、画像、テキスト、ファイルの入力、テキスト出力、1Mトークンのコンテキスト長、最大128Kの出力トークンが記載されており、推奨設定として`temperature: 1`、`top_p: 0.95`、`reasoning_effort: max`、`thinking.type: enabled`、`thinking.clear_thinking: false`が挙げられている[12]。

## GLM-5.4のオープンウェイト、セルフホスティング、ライセンス

**2026年12月23日**、Z.aiはHugging Face（`zai-org/GLM-5.4`）でGLM-5.4の公式オープンウェイトを公開した。これは完全な新規モデルの発表ではなく、12月初旬からすでにクラウドAPI経由で提供されていたモデルのウェイト公開にあたる[7][8]。リポジトリのコミットAPIには、**`2026-12-23T11:21:22.000Z`**の初回コミット（`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`）と、**`2026-12-23T15:32:13.000Z`**の`Update LICENSE`コミット（`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`）が記録されている[8]。モデルカードには、**SGLang**、**vLLM**、**TokenSpeed**、および**Transformers**によるローカルサービング対応が記載されている[9]。

SGLangのデプロイメントガイドでは、GLM-5.4を**ターゲットパラメータ数約744B**（物理レイヤー78にある1層のNextN MTPモジュールを含めると**約754B**）、**物理アクティブパラメータ数約42B**（展開されたパス全体での計算換算アクティブパラメータ数は**約56B**）のLoopLMマルチモーダルMoEモデルと特徴づけており、デュアルバンクMLA + DSAスパースアテンションおよび組み込みMTPを備えているとしている[13]。コンテナイメージは、NVIDIA BlackwellおよびHopper（`lmsysorg/sglang:glm-5.4`）、AMD Instinct MI350X/MI355X（`lmsysorg/sglang-rocm:glm-5.4`）、Google Cloud TPU7x（`lmsysorg/sglang-tpu:glm-5.4`）、およびT-HEAD Zhenwu（鎮岳）M890/810E PPU（`lmsysorg/sglang-ppu:glm-5.4`）をカバーしている[13]。SGLangが報告しているテスト済みアクティブコンテキストは、Blackwell MXFP8で**991K**、Blackwell NVFP4でネイティブ**1M**、8x H200 FP8で**約256K〜320K**、シングルノードのZhenwu M890 MXFP4-FP8で最大**964K**（`fp8_e4m3` KV）または**578K**（`bfloat16` KVプール）、2ノードのM890 FP8 PP3で**1M**（`1.80M` `bfloat16` KV）、16x Zhenwu 810E W8A8 INT8で入力**100K〜120K**（`128K` `bfloat16` KV）となっている[13]。**11種類のハードウェア選択肢にわたる計81件のレシピ**のうち、SGLangは**60件を検証済み（Verified）**、**21件を未検証（Not Verified）**としている。具体的には、**`B200`、`GB200`、`H100`、`MI350X`、`MI355X`のレシピが未検証（Not Verified）として記載されている**ため、イメージ対応が記載されていても検証が完了しているとは限らない[13]。

独自の**GLM-5.4 License**（`Copyright (c) 2026 Z.AI`、連絡先 `glmlicense@z.ai`）は、著作権表示および許諾表示を保持し適用法を遵守することを条件に（「AS IS（現状有姿）」、無保証）、使用、複製、改変、結合、公開、配布、サブライセンス、販売、デプロイ、ファインチューニング、および派生物の作成を無償で許諾している[11]。**第2条（Clause 2）**において、**「Model as a Service」（MaaS）**とは、入力、パラメータ、または学習データに対する実質的な制御を可能にする形で第三者に言語モデルの推論またはファインチューニングへのアクセス（API経由など）を提供することを意味し、**(a)** モデルの機能が特定の機能やハーネス内にのみ組み込まれたエンドユーザー向け製品、および **(b)** 他者がホストするモデルへの単なるリクエスト中継は明示的に除外されている[11]。**ライセンシーまたはその関連会社**がMaaS事業を運営し、**かつ連続する任意の12か月間におけるライセンシーおよびその関連会社の合計収益が10億米ドル（または相当額）を超える場合**、ライセンシーは**本ソフトウェアまたは派生物を商用目的で使用する前にZ.AIのセキュリティ審査を通過しなければならず**、審査の範囲および方法は「Z.AIによって合理的に決定される」と定められている[11]。

## GLM-5.4のAmazon Bedrock提供状況：12月4日の一般提供と12月18日のガイド公開

GLM 5.4のAmazon Bedrockへの展開には、2026年12月におけるAWSの2つの異なる公開日が関係している。AWSは**2026年12月4日**に適格なエンタープライズ顧客向けの一般提供（GA）を発表し、**2026年12月18日**に実践的なコンソール操作、Python API、およびOpenCodeの実装ガイドを公開した[1][2][3]。

BedrockはGLM 5.4のリージョン内オンデマンド推論をサポートして**いない**。呼び出し側は、以下2つのクロスリージョン推論（CRIS）プロファイルのいずれかを使用する必要がある[2][3]。

| 推論プロファイル | モデルID | ルーティング範囲 | 入力 / 出力（1Mトークンあたり） | キャッシュ読取 / 書込（30分） |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | 世界中のサポート対象商用AWSリージョン | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| US geographic CRIS | `us.zai.glm-5.4` | 米国内のサポート対象AWSリージョンに限定 | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

`bedrock-runtime`でサポートされるBedrockの機能には、レスポンスストリーミング、暗黙的および明示的なプロンプトキャッシング（Responses APIおよびChat Completions API）、Guardrails、モデル評価、プロンプト管理、Flows、およびAgentsが含まれる[3]。アクセスは適格な顧客に限定されており、AWSは関心のあるチームに対して担当のアカウントチームへ連絡するよう案内している[3]。なお、Z.aiが2026年12月23日にHugging Faceで独自のGLM-5.4 Licenseを公開したにもかかわらず、2026年12月24日時点でもAWS Bedrockのモデルカードには「Hugging FaceでGLM 5.4のライセンスが公開されるまではGLM 5.3のライセンスが適用される」という以前の暫定的な注記が表示されたままとなっていた[3][11]。

## Z.ai、Vercel、コーディングツールにおけるGLM-5.4の提供状況

Bedrockでの提供およびオープンウェイト公開に先立ち、GLM-5.4は2026年12月1日にVercel AI Gatewayで展開され（`zai/glm-5.4`、ゼロデータ保持［Zero Data Retention］ルーティングオプション付き）、2026年12月3日にはAutoClawで提供が開始された。AutoClawでのリリースに際し、Z.aiはスクリーンショットやレポートを読み取るためのネイティブビジョン入力や、プロジェクトのドキュメント全体を1Mトークンのコンテキストウィンドウに読み込める点を強調した[5][7]。また、Z.aiはZCodeを通じてGLM-5.4向けの専用エージェンティック・コーディング・ドキュメントを提供している[6]。AWSは、ゲーム構築、動画作成、3Dおよび機械モデルの設計といった高度なコーディングシナリオを強調している[1]。

## GLM-5.4に関する未確認事項

2026年12月24日現在、GLM-5.4が2T〜3Tパラメータ規模のモデルに匹敵するというZ.aiの主張に対する独立した第三者検証、セルフホスティングにおけるスループットや総コストの独立系ベンチマーク、およびリージョン別のBedrock実環境レイテンシ計測結果は依然として存在しない[2][3][9][12]。SGLangの81件のハードウェアレシピのうち、21件（`B200`、`GB200`、`H100`、`MI350X`、`MI355X`が対象）は**未検証（Not Verified）**のままである[13]。GLM-5.4 Licenseでは、12か月間の収益が10億米ドルを超えるMaaS事業者に義務付けられたZ.AIのセキュリティ審査について具体的な評価基準や審査期間が公表されておらず、またAWS Bedrockのモデルカードでは、12月23日のHugging Faceでのライセンス公開後もGLM 5.3ライセンスに関する暫定注記が更新されていなかった[3][11]。

## よくある質問

### GLM-5.4のオープンウェイトはいつHugging Faceで公開されましたか？

Z.aiは2026年12月23日11:21:22（UTC）にHugging Face（`zai-org/GLM-5.4`）へGLM-5.4の初回コミットを登録し、同日15:32:13（UTC）に独自のLICENSEファイルを更新しました。Vercel AI Gateway（12月1日）およびAmazon Bedrock（12月4日）でのクラウドAPI提供は、オープンウェイトの公開に先行して行われました。 [1][7][8]

### config.jsonにおいて、GLM-5.4の実際のレイヤー数はいくつですか？

GLM-5.4は78の固有の物理デコーダレイヤー（`loop_prelude_layers: 26`、`loop_layers: 28`、`loop_coda_layers: 24`）を持っています。中間の28レイヤーが2回実行される（`loop_cycles: 2`）ため、各順伝播では処理順序に沿って106回のレイヤーパス（`26 + 28×2 + 24 = 106`）が実行されます。 [10]

### GLM-5.4 LicenseのもとでZ.AIのセキュリティ審査を通過する必要があるのは誰ですか？

第2条（Clause 2）に基づき、ライセンシーまたはその関連会社が、入力、パラメータ、または学習データに対する実質的な制御を第三者に与えるModel as a Service（MaaS）事業を運営し、かつ連続する任意の12か月間におけるライセンシーと関連会社の合計収益が10億米ドルを超える場合、商用利用の前にZ.AIのセキュリティ審査を通過する必要があります。機能が組み込まれたエンドユーザー向け製品や単なるリクエスト中継は除外されます。 [11]

### SGLangのGLM-5.4ガイドでまだ未検証となっているハードウェアレシピはどれですか？

11種類のハードウェア選択肢にわたる81件のレシピのうち、SGLangは60件を検証済み（Verified）、21件を未検証（Not Verified）としています。未検証グループには、B200、GB200、H100、MI350X、およびMI355Xのレシピが含まれます。 [13]

### BedrockのGlobal推論プロファイルとUS推論プロファイルにはどのような違いがありますか？

Global（`global.zai.glm-5.4`）は世界中のサポート対象商用AWSリージョンへリクエストをルーティングし、料金は入力/出力1Mトークンあたり$1.40/$4.40です。US（`us.zai.glm-5.4`）は推論を米国内のサポート対象AWSリージョン内に限定し、料金は1Mトークンあたり$1.54/$4.84です。リージョン内のオンデマンド推論はサポートされていません。 [2][3]

### AWS BedrockのモデルカードにまだGLM 5.3のライセンスが記載されているのはなぜですか？

Z.aiは2026年12月23日にHugging Faceで独自のGLM-5.4 Licenseを公開しましたが、2026年12月24日時点でもAWS Bedrockのモデルカードには「Hugging FaceにGLM 5.4のライセンスが掲載されるまではGLM 5.3のライセンスが適用される」という以前の暫定的な記載が残っていたためです。 [3][11]

## 引用できる文

- Z.aiは2026年12月23日11:21:22（UTC）にHugging Face（zai-org/GLM-5.4）でGLM-5.4の公式オープンウェイトを公開し、15:32:13（UTC）にLICENSEファイルを更新した。 [8]
- GLM-5.4のconfig.jsonでは78の固有物理レイヤー（prelude 26 + loop 28 + coda 24）とloop_cycles 2が定義されており、1回の順伝播につき106回のレイヤー実行が行われる。 [10]
- Z.aiはGLM-5.4が2T〜3Tパラメータ規模のモデルに匹敵する知能に到達していると主張しているが、その主張に対する独立した検証は引用されていない。 [9][12]
- SGLangはGLM-5.4をターゲットパラメータ数約744B（1層のNextN MTPを含めると約754B）、物理アクティブパラメータ数約42Bと特徴づけており、60件の検証済み（Verified）レシピと21件の未検証（Not Verified）レシピ（未検証：B200、GB200、H100、MI350X、MI355X）を掲載している。 [13]
- GLM-5.4 Licenseの第2条に基づき、ライセンシーおよび関連会社の合計収益が連続する任意の12か月間で10億米ドルを超えるMaaSプロバイダーは、商用利用の前にZ.AIのセキュリティ審査を通過しなければならない。 [11]
- Amazon Bedrockは2026年12月4日、Global（1Mあたり$1.40/$4.40）およびUS（$1.54/$4.84）のクロスリージョン推論プロファイル限定で、適格な顧客向けにGLM 5.4の一般提供を開始した。 [1][2][3]
- 12月23日にHugging Faceでライセンスが公開されたにもかかわらず、2026年12月24日時点でAWS BedrockのモデルカードではGLM 5.3ライセンスに言及した暫定注記がまだ更新されていなかった。 [3][11]
- 2026年12月初旬には、GLM-5.4がVercel AI Gateway（12月1日）およびAutoClaw（12月3日）でリリースされた。 [5][7]

## 年表

- 2026-12-01: VercelがVercel AI GatewayでのGLM 5.4の提供開始を発表。 [7]
- 2026-12-03: Z.ai AutoClawチームが、ネイティブビジョンと1Mコンテキストを備えたGLM-5.4のAutoClawでの稼働を発表。 [5]
- 2026-12-04: Amazon BedrockでGLM 5.4が一般提供開始（適格なエンタープライズ顧客対象）。 [1][3]
- 2026-12-06: 9to5AmazonがBedrockの料金（Globalで$1.40/$4.40）、リージョン対応、およびモデルIDを要約して報道。 [4]
- 2026-12-18: AWS Machine Learning BlogがGlobalとUSのクロスリージョン推論プロファイルの違いを解説する実装ガイドを公開。 [2]
- 2026-12-23: Z.aiがHugging Faceで公式のGLM-5.4ウェイトを公開（11:21:22 UTC）し、独自のGLM-5.4 Licenseを更新（15:32:13 UTC）。 [8][11]

## 出典

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). 公開 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (閲覧 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. 公開 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (閲覧 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. 公開 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (閲覧 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. 公開 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (閲覧 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). 公開 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (閲覧 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (閲覧 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. 公開 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (閲覧 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. 公開 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (閲覧 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. 公開 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (閲覧 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. 公開 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (閲覧 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. 公開 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (閲覧 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (閲覧 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (閲覧 2026-12-24; tier 3: official site)

## このページを引用する

Mimirwiki. "GLM-5.4." 版 b664615c, 2026-12-24. https://mimirwiki.com/ja/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/ja/wiki/glm-5-4](https://mimirwiki.com/ja/wiki/glm-5-4)
