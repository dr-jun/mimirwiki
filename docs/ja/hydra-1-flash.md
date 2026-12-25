---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "GLM-5.3-Flashから事後学習された3,210億パラメータMoEのオープンウェイト・マルチエージェントリサーチモデル"
canonical_url: https://mimirwiki.com/ja/wiki/hydra-1-flash
language: ja
page_class: entity
revision_sha256: b4312d0d90c851b55c53141f6098f252133b4eb22fe9829c43466a9ff1095ea7
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/ja/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/ja/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/ja/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/ja/wiki/hydra-1-flash](https://mimirwiki.com/ja/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> Hydra 1 Flash（Perplexity Hydra 1 Flash）は、2026年12月16日にPerplexityがMITライセンスで公開した3,210億パラメータ（321B）MoEのオープンウェイト・リサーチモデルであり、非同期マルチエージェント強化学習を用いてzai-org/GLM-5.3-Flashから事後学習されている。2026年12月21日にはプレプリント論文（arXiv:2612.35149、未査読）が投稿された。独立機関Vals AIによる検証（2026年12月25日時点）では、Legal Research Bench v2で55.77%（54モデル中13位、1テストあたり0.09ドル）、Finance Agent v2.1で63.52%（60モデル中26位、1テストあたり0.06ドル）を記録し、仕様はコンテキスト長100万（1M）トークン、最大出力33kトークン、100万入力/出力トークンあたり0.15ドル/0.50ドル、入力はテキストのみとなっている。Hugging Face上のFP8ウェイトは62個のsafetensorsシャードで構成され、合計328.34 GBである。なお、Perplexityが自社公表したGB300による学習数値やWANDR、DSQA-300、BrowseComp-300の各ベンチマーク主張は、独立評価とは区別して帰属されている。

Hydra 1 Flash（perplexity-ai/hydra-1-flash）は、2026年12月16日にPerplexityがMITライセンスの下で公開したオープンウェイトのマルチエージェント型ウェブリサーチAIモデルである。3,210億（321B）パラメータのMixture-of-Experts（MoE）ベースモデルであるzai-org/GLM-5.3-Flashを基盤とし、大規模な非同期強化学習（RL）によって事後学習されており、ピアエージェント同士がリアルタイムのウェブ検索やサンドボックス内でのコード実行を行い、直接メッセージングを通じて連携できるよう設計されている。Perplexityはこの公開に合わせ、オープンソースのハーネス（github.com/perplexityai/hydra）および2026年12月21日付のarXivプレプリント（arXiv:2612.35149、査読前）を発表した。

**別名:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## 主要な事実

- **開発元 / 公開日:** Perplexity（米国）；2026年12月16日公開 [2]
- **ベースモデル / アーキテクチャ:** zai-org/GLM-5.3-Flash（321B MoE、45層、288ルーティングエキスパート、トークンあたり8アクティブ） [7]
- **ライセンス / プレプリント:** MITライセンス（ウェイト）；arXiv:2612.35149 プレプリント（2026-12-21、未査読） [1]
- **独立評価スコア（Vals AI）:** Legal Research Bench v2: 55.77%（13位/54）；Finance Agent v2.1: 63.52%（26位/60） (時点 2026-12-25) [2]
- **コンテキスト / 料金 / ウェイト:** 1Mコンテキスト、最大出力33k、1Mトークンあたり$0.15/$0.50；328.34 GB FP8 safetensors [2]

## ファクトシート

- **モデル名:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **開発元:** Perplexity [2]
- **公開日:** 2026年12月16日 [2]
- **ベースモデル:** zai-org/GLM-5.3-Flash (321B MoE) [5]
- **アーキテクチャ (config.json):** Glm5NextForConditionalGeneration（45層、隠れ層4096、ルーティング288 / 共有1エキスパート、アクティブ8） [7]
- **ウェイト形式 / サイズ:** FP8 safetensors（62シャード、328.34 GB / 305.79 GiB；リポジトリ全体 328.37 GB） [7]
- **ライセンス:** MITライセンス（Hugging Faceウェイト） [6]
- **コンテキスト / 最大出力:** 1Mコンテキスト（1,048,576位置埋め込み） / 33k出力（評価設定32,768） [2]
- **トークン料金 (Vals AI):** 1Mトークンあたり入力$0.15 / 出力$0.50 [2]
- **入力モダリティ (Vals AI):** テキストのみ（画像、動画、ファイルは非対応と記載） [2]
- **研究論文:** arXiv:2612.35149（プレプリント、2026-12-21投稿） [1]

## 公開、ライセンス、およびプレプリントの状況

Perplexityは**2026年12月16日**、**MITライセンス**の下でライセンスされたオープンウェイトのリサーチモデルとして**Hydra 1 Flash**（`perplexity-ai/hydra-1-flash`）を公開した。このライセンスはHugging Faceのモデルカードおよび`LICENSE`ファイルで確認されている。[2][5][6] 付随するエージェントハーネスと対話型CLIは`github.com/perplexityai/hydra`にて公開されている。[4][9] 独立系業界誌のTMC Insightは2026年12月17日にこの公開を報じ、MITライセンスのオープンウェイトモデルによってマルチエージェントリサーチのコスト削減を図るPerplexityの取り組みに注目した。[3]

付随する技術論文『*Hydra: Scaling Multi-Agent Reinforcement Learning for Research*』（`arXiv:2612.35149`、Arnav Gudibandeほか共著者9名）は、**2026年12月21日**に投稿された。[1] 同論文は**査読前のプレプリント**であるため、そこに含まれる内部手法に関する主張や研究結果は、査読を経た学術的合意ではなくPerplexityの著者らに帰属するものとして扱われる。[1]

## ベースモデル、アーキテクチャ、およびHugging Faceのウェイトファイル

Hugging Faceのメタデータタグにより、Hydra 1 Flashが**`zai-org/GLM-5.3-Flash`**から派生していることが確認されている（`base_model:quantized:zai-org/GLM-5.3-Flash`、`glm5_next`、`fp8`、`safetensors`）。[5][8] 同モデルの`config.json`では、FP8量子化（`weight_block_size: [128, 128]`、動的アクティベーション）を用いた`Glm5NextForConditionalGeneration`が指定されており、テキストバックボーンは**45層**、隠れ層サイズ**4,096**、**288個のルーティングエキスパート**（**トークンあたり8個のアクティブエキスパート**および**1個の共有エキスパート**）、`max_position_embeddings: 1,048,576`、語彙サイズ`154,880`で構成されている。[7]

Hugging Faceリポジトリ（全`74`ファイル）では、ディスク上で合計**328,337,455,904バイト（328.34 GB / 305.79 GiB）**となる**62個の`.safetensors`シャードファイル**が配布されており、全ファイルを含めたリポジトリの総サイズは**328,366,460,197バイト（328.37 GB / 305.82 GiB）**である。[7] 実行時に必要なVRAM容量はサービングフレームワーク、KVキャッシュ長、およびバッチサイズに依存するため、Hugging Faceのファイルメタデータには記載されていない。

## 学習規模とPerplexityの自社公表による主張

Perplexityのブログ記事および`arXiv:2612.35149`によると、Hydraはコード実行サンドボックス内で同一の方策ウェイトを共有するエージェントのチームを学習させ、各エージェントがウェブ検索の実行、取得ページの解析を行い、ダイレクトメッセージングと共有ワークスペースを通じてピアと連携する。[1][4] 表形式のタスクに関してPerplexityは、ソルバー（解答者）とグレーダー（採点者）が同じ表を共有し、推測による解答を抑制するためにソルバーが明示的な`unverified`（未検証）判定を提出できると説明している。[4]

以下の学習計算量および社内ベンチマークの数値はすべて、**Perplexity自身のブログおよびプレプリント**に基づくものである。[1][4]

- **計算資源とトークン数：** Perplexityの報告によると、最終的な非同期強化学習（RL）の実行において、**1,000基のNVIDIA GB300 GPUを約5日間**使用して321B MoEモデルを学習させた。この際、最大**12,000個の同時接続ライブウェブ・サンドボックス**、**70,000件以上のタスク**、および**300,000回以上の長期ホライズン・ロールアウト**にわたり**2,000億（200B）トークン**以上が使用され、1か月間にわたる実験全体では約**43兆（43T）トークン**が消費されたという。[1][4]
- **社内ベンチマーク：** プレプリントでは、Hydraが**`WANDR`**、**`DSQA-300`**、および**`BrowseComp-300`**において品質対コストのパレートフロンティアを前進させたと主張している（BrowseComp-300とDSQA-300は学習データの混合に含まれていなかったと述べている）。[1][4]
- **コスト比較に関する主張：** Perplexityのブログ（TMC Insightも引用）では、推論強度（reasoning effort）を「高（high）」に設定した`WANDR`において、Hydra 1 Flashはタスクあたりの総コスト（トークン、検索、情報取得を含む）を5分の1未満に抑えつつ、Claude Opus 5.5に匹敵する性能を達成したと主張している。[3][4]

## 独立機関Vals AIによる評価とAPI仕様

Perplexityの社内評価スイートとは異なり、**Vals AI**はPerplexity Hydra 1 Flashに対する独立した評価結果と標準化された料金仕様を公開している（プロバイダー：Perplexity、`temperature: 1`、`top_p: 1`、`max_output_tokens: 32,768`、`reasoning_effort: high`）。[2]

| 指標 / ベンチマーク (Vals AI) | スコア / 値 | 順位 | 1テストあたりコスト | レイテンシ |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55.77% (±3.45) | **13位 / 54** | $0.09 | 4分41秒 |
| **Finance Agent v2.1** | 63.52% (±2.05) | **26位 / 60** | $0.06 | 94.47秒 |
| **表示上の総合精度** | 59.64% | N/A | N/A | 平均3分8秒 |
| **コンテキスト / 最大出力** | 1M / 33kトークン | N/A | 入力$0.15 / 出力$0.50（1Mあたり） | N/A |
| **入力モダリティ** | テキストのみ | N/A | 画像・動画・ファイルは非対応 | N/A |

PerplexityのプレプリントおよびTMC Insightは、Legal Research Bench v2のスコアが法務特化の学習を行わずに同ベンチマークの**オープンウェイトモデルの中で第1位**になったと指摘している。[1][3] 一方、Finance Agent v2.1における総合順位は低め（60モデル中26位）であり、分野によって性能が大きく異なることが示されている。[2]

## 未確認事項と制限

2026年12月25日時点で、引用元の情報源において以下のいくつかの側面は未確認のままである。

- **査読：** `arXiv:2612.35149`はプレプリントであり、学術誌や国際会議による正式な査読を経ていない。[1]
- **社内評価スイートの独立した再現：** `WANDR`、`DSQA-300`、`BrowseComp-300`の結果およびGB300による学習コストの数値は、第三者評価機関による独立した再現検証が行われていない。[1][4]
- **ローカル環境での正確なVRAM要件：** Hugging Face上のディスク占有量（62個のFP8 safetensorsシャードで合計`328.34 GB`）のみが直接記載されており、特定のKVキャッシュ長やマルチエージェント同時実行環境下で必要となる正確なGPU VRAM容量は未確認である。[7]
- **非テキスト入力：** Vals AIによると、評価対象となったPerplexityのエンドポイントでは画像、動画、およびファイルのアップロードが非対応とされている。[2]

## よくある質問

### Perplexity Hydra 1 Flashはどのベースモデルとライセンスを使用していますか？

Hydra 1 Flashはzai-org/GLM-5.3-Flash（3,210億パラメータのMoEモデル）から事後学習されており、そのモデルウェイトはMITライセンスの下でHugging Faceにて公開されています。また、GitHub上ではオープンソースのリサーチハーネスも併せて公開されています。 [5][6][8][9]

### 独立系ベンチマークにおけるHydra 1 Flashの性能はどの程度ですか？

Vals AIの独立評価において、Hydra 1 FlashはLegal Research Bench v2で55.77% ± 3.45（54モデル中13位、1テストあたり0.09ドル）、Finance Agent v2.1で63.52% ± 2.05（60モデル中26位、1テストあたり0.06ドル）を記録しました。PerplexityとTMC InsightはLegal Research Bench v2においてオープンウェイトモデル中1位となった点を指摘していますが、Finance Agent v2.1における全体順位はそれより低い結果となっています。 [1][2][3]

### Hydra 1 Flashのウェイトはどのくらいのディスク容量を必要としますか？

Hugging Face上のFP8チェックポイントは62個のsafetensorsシャードを含み、ディスク上で合計328.34 GB（305.79 GiB）、リポジトリ内の全74ファイル合計では328.37 GB（305.82 GiB）を占めます。実行時に必要な正確なGPU VRAM容量はサービング構成やコンテキスト長に依存するため、ファイルのメタデータには記載されていません。 [7]

### Hydra 1 Flashのコンテキスト長、料金、対応している入力形式は何ですか？

Vals AIの記載によると、コンテキストウィンドウは100万（1M）トークン、最大出力トークン数は33k（ベンチマーク設定では32,768）、API料金は100万入力トークンあたり0.15ドルおよび100万出力トークンあたり0.50ドルです。入力はテキストのみに対応しており、画像、動画、ファイル入力は非対応とされています。 [2]

### Hydra 1 Flashの研究論文は査読済みですか？

いいえ。arXiv:2612.35149（2026年12月21日投稿）は査読前のプレプリントであり、Perplexityが公表したGB300の学習コストに関する数値やWANDR、DSQA-300、BrowseComp-300の結果は同社による自己報告の主張であって、独立機関によって再現された評価ではありません。 [1][4]

## 引用できる文

- Perplexityは2026年12月16日、321B MoEベースモデルであるzai-org/GLM-5.3-Flashから事後学習されたHydra 1 Flash（perplexity-ai/hydra-1-flash）をMITライセンスの下で公開した。 [2][5][6][8]
- arXiv:2612.35149（2026年12月21日投稿）は査読前のプレプリントである。 [1]
- Hugging Faceのメタデータには、ディスク上で合計328.34 GB（305.79 GiB）となる62個のFP8 safetensorsシャード、45層、288個のルーティングエキスパート（トークンあたり8アクティブ）、および1,048,576のmax_position_embeddingsが記録されている。 [7]
- Perplexityは、1,000基のNVIDIA GB300 GPUで約5日間の学習（2,000億以上のRLトークン、1か月間の実験全体で約43兆トークン）を行い、WANDR、DSQA-300、BrowseComp-300においてパレートフロンティアを前進させたと自社公表している。 [1][4]
- 独立機関Vals AIのベンチマーク（2026年12月25日時点）において、Hydra 1 FlashはLegal Research Bench v2で55.77% ± 3.45（13位/54、$0.09/テスト）、Finance Agent v2.1で63.52% ± 2.05（26位/60、$0.06/テスト）を記録しており、仕様は1Mコンテキスト、最大出力33k、1Mトークンあたり$0.15/$0.50、テキスト入力のみとなっている。 [2]

## 年表

- 2026-12-16: PerplexityがHugging Face上でHydra 1 Flash（MITライセンス）を公開し、併せてGitHub上でオープンソースのHydraハーネスを公開した。 [2][5][9]
- 2026-12-17: TMC InsightがHydra 1 Flashのコスト効率に関する主張とLegal Research Bench v2の結果について独立した業界報道を公開した。 [3]
- 2026-12-21: Perplexityの研究者らがプレプリント論文arXiv:2612.35149（『Hydra: Scaling Multi-Agent Reinforcement Learning for Research』）を投稿した。 [1]

## 出典

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. 公開 2026-12-21. https://arxiv.org/abs/2612.35149 (閲覧 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. 公開 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (閲覧 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). 公開 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (閲覧 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. 公開 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (閲覧 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. 公開 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (閲覧 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (閲覧 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (閲覧 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (閲覧 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (閲覧 2026-12-25; tier 3: official site)

## このページを引用する

Mimirwiki. "Hydra 1 Flash (Perplexity)." 版 b4312d0d, 2026-12-25. https://mimirwiki.com/ja/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/ja/wiki/hydra-1-flash](https://mimirwiki.com/ja/wiki/hydra-1-flash)
