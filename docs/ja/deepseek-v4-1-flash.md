---
title: "DeepSeek-V4.1-Flash"
subtitle: "DeepSeekによるオープンウェイトのマルチモーダルMixture-of-Experts（MoE）モデルファミリー。DeepSeek-V4.1-Flash-1214へと更新され、2026年12月にOpenRouterのオープンウェイト利用量およびFireworksのDeepSWE v1.1で首位を記録"
canonical_url: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
language: ja
page_class: entity
revision_sha256: 5bf6d87e606f1bd77daf4b21df81b2b15de9edf2fb8dbed04ddc026a8a8fc0b3
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
alternates:
  md: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> DeepSeek-V4.1-Flashは2026年9月10日に公開され（ベースパラメータ5520億、Engramパラメータ1960億、100万トークンのコンテキスト長）、10月の1017版への更新を経て、2026年12月14日にdeepseek-flashのAPI料金を据え置いたままDeepSeek-V4.1-Flash-1214へとアップグレードされた。OpenRouterの「State of AI 2026」レポート（3130兆トークン対象）によると、2026年10月1日から11月30日の間に、V4.1 Flash 1017はソフトウェア実装トークンの33%を処理した一方、Claude Opus 5.5はトークン量の3.5%、支出額の27%を占めた。Fireworksが12月16日に更新したDeepSWE v1.1リーダーボードでは、1214版がスコア80.0%（1タスクあたり0.16ドル）で1位を獲得した。

DeepSeek-V4.1-Flashは、テキストおよび画像入力に対応したMITライセンスのオープンウェイト・マルチモーダルMixture-of-Experts（MoE）モデルファミリーであり、DeepSeekによって公開され、API名「deepseek-flash」として提供されている。

**別名:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## 主要な事実

- **開発元:** DeepSeek [1]
- **最新チェックポイント:** DeepSeek-V4.1-Flash-1214（2026年12月14日） (時点 2026-12-26) [1]
- **API名および料金:** deepseek-flash（12月14日の更新時も料金据え置き） (時点 2026-12-26) [2]
- **アーキテクチャ:** ベース552B + Engram 196B（合計748B）、CEDにより入力8B / 出力16Bがアクティブ（OpenRouter記載） [7]
- **OpenRouterシェア（2026年10月1日〜11月30日）:** V4.1 Flash 1017が37タスク中29タスクで首位、ソフトウェア実装トークンの33%を処理 (時点 2026-12-26) [9]
- **Fireworks DeepSWE v1.1（2026年12月16日）:** 1位 DeepSeek V4.1 Flash (1214): 80.0% avg@3（0.16ドル/タスク） (時点 2026-12-26) [10]

## ファクトシート

- **モデルファミリー:** DeepSeek-V4.1-Flash [1]
- **カテゴリ:** マルチモーダルMoE言語モデル（CED） [12]
- **ライセンス:** MIT（Hugging Faceにてオープンウェイト公開） [5]
- **APIモデル名:** deepseek-flash（1214にマッピング） [4]
- **現行バージョン:** DeepSeek-V4.1-Flash-1214（2026年12月14日） [2]
- **旧バージョン:** DeepSeek-V4.1-Flash-1017（2026年10月17日） [2]
- **テクニカルレポート:** arXiv:2609.19969（2026年9月17日） [7]
- **学習ハードウェア:** NVIDIA製GPUおよびAscend 950DT GPUを用いた共同学習 [2]

## DeepSeek-V4.1-Flashのアーキテクチャとパラメータ構成

DeepSeekは2026年9月10日、ネイティブのビジョン（画像認識）機能を備えたマルチモーダルMixture-of-Experts（MoE）モデルとしてDeepSeek-V4.1-Flashを発表し、続いて2026年9月17日にテクニカルレポート（arXiv:2609.19969）、2026年10月17日に1017チェックポイントを公開した。[1][7] テクニカルレポートによると、**ベースパラメータ5520億（552B）**と**Engramパラメータ1960億（196B）**（合計7480億）で構成され、100万（1M）トークンのコンテキストウィンドウを備え、ホスト型APIでは最大384Kトークンの出力に対応する。[4][7] さらにOpenRouterのモデル掲載情報では、同ファミリーはDeepSeek初となるCausal Encoder-Decoder（CED）アーキテクチャ上に構築されており、552Bのバックボーンから**入力時に8B、出力時に16Bのパラメータ**をアクティブ化し、圧縮KVキャッシュと組み合わせていると説明されている。[12][13]

また2026年12月上旬には、Axel LabsがAMD EPYC 9534 CPUおよび468.1 GiBのホストRAMと組み合わせた単一の24GB RTX 4090 GPU上で、1017のウェイト（オリジナルのFP8 + MXFP4精度による合計748Bパラメータ）を動作させるデモンストレーションを行った。[8]

## DeepSeek-V4.1-Flash-1214のアップデート、ベンチマーク、コンピュータ操作

2026年12月14日、DeepSeekはWeb、アプリ、APIのすべてにおいて1017バージョンを`DeepSeek-V4.1-Flash-1214`に置き換え、同モデルがNVIDIA製GPUとAscend 950DT GPUで共同学習されたこと、およびHugging Face上でMITライセンスのもと公開されたことを発表した。[1][2][5] API利用者は引き続き`deepseek-flash`の名称を据え置きの料金で使用でき、思考（thinking）モード（デフォルト）と非思考（non-thinking）モードの両方、ビジョン入力、ツール呼び出しがサポートされている。[2][4][6]

| ベンチマーク（企業報告値） | DeepSeek-V4.1-Flash-1214 | 報告されたテスト条件 | 出典 |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Claude Codeハーネスを用いて取得したコーディングエージェントスコア | [2] |
| Terminal Bench Science 0.1 | 46.5 | DeepSeek 12月14日付変更ログ | [2] |
| SWE-sweep | 13.1 | Claude Codeハーネスを用いて取得したコーディングエージェントスコア | [2] |
| OSWorld V2.1 | 83.3 | 公式オフラインサブセット（82タスク、インターネット接続なし） | [2] |
| THU-ResearchMath | 65.7 | 清華大学による非公開の65問セット | [2] |

DeepSeekは、`1214`が同程度の出力長において並列ツール呼び出しによってエンドツーエンドの実経過時間（ウォールクロック時間）を短縮し、長期的なホライズンにわたるコンピュータ操作（computer use）を強化したと述べている。[1][2] DeepSeekのコンピュータ操作ガイドでは、モデルによる画面の推論および行動計画と、権限を保持して実際のデスクトップ操作を実行する外部エージェントフレームワークおよびローカル実行プログラムとが明確に分離されている。[1][3]

## 2026年のOpenRouterにおける利用規模とエージェント利用シェア

OpenRouterの『*State of AI 2026*』レポート（2025年12月から2026年11月までの**3130兆（3.13 quadrillion）トークン**および**2090億リクエスト**を対象）は、自律型エージェントおよび低コストなオープンウェイトモデルへの急激な移行を記録している。[9] プラットフォームの週間処理量は**5.4兆トークン**（2025年12月1日の週）から**250兆トークン**（2026年11月の最終完全週）へと増加し、有料トークン量は**52倍**、有料支出額は**8.4倍**に拡大した一方、有料トークン100万あたりの平均価格は**0.88ドルから0.14ドルへと84%下落**した。[9] エージェント用APIキーのトークン量は**2026年2月2日**の週に人間の利用を上回り（単日として初めてエージェントが人間を超えたのは**2月6日**）、11月には**トークン量の79%**、**支出額の54%**、**リクエスト数の21%**に達した（2025年12月時点ではトークン量の19%）。[9] エージェントの入力トークンにおけるキャッシュ読み取り率は、2025年12月1日の週の**55%**から、2026年11月9日の週には**91%**にまで上昇した（人間用キーでは20%から27%への推移）。[9]

オープンウェイトモデルは、OpenRouterの全トークン量の**31%**（2025年12月1日の週）から**73%**（11月9日の週）、さらに**78%**（11月23日の週）へと拡大した。[9] DeepSeekは11月までに全オープンウェイトトークンの**65%**に達し、11月9日の週には**V4.1 Flash 1017**単体でオープンウェイトトークンのほぼ半分を処理した。[9] **2026年10月1日から11月30日**の期間において、`V4.1 Flash 1017`は集計期間の途中で公開されたにもかかわらず**37タスク中29タスク**でトークン量首位となり、一方で`Claude Opus 5.5`は18タスクで支出額首位となった。[9] 支出額ベースで最大のタスクであるソフトウェア実装においては、`V4.1 Flash 1017`が**トークン量の33%**を処理したのに対し、`Claude Opus 5.5`は**トークン量の3.5%、支出額の27%**を占めた。[9]

同調査を報じた2026年12月26日付の東亜日報（Dong-A Ilbo）は、エージェントのループ処理が人間のチャットとは異なる形でトークンを消費する点に注目した。2026年10月時点で、エージェントは**1セッションあたり平均112メッセージ**をやり取りし（人間は6メッセージ）、リクエスト間の待機時間の中央値は**8.5秒**（人間は47秒）であり、回答の生成ではなく入力コンテキストの読み取りにトークンの**99%**を使用していた。[11]

## Fireworks DeepSWE v1.1の結果とベンチマーク検証器の留意点

Fireworks AIの『*DeepSWE v1.1*』リーダーボード（最終更新2026年12月16日、**26モデル**対象、`avg@3`で採点される多層デバッグタスク）において、`DeepSeek V4.1 Flash (1214)`は高コストなプロプライエタリモデルを上回り1位を獲得した。[10]

| 順位 | モデル | スコア (avg@3) | コスト (米ドル / タスク) | 所要時間 (秒 / タスク) |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80.0%** | **$0.16** | **695** |
| 2 | GPT-6.3 Astra | 77.8% | $6.98 | 1,242 |
| 3 | Gemini 4 Carbon | 76.4% | $7.90 | 3,970 |
| 4 | MiniMax M3.1 Flash | 73.2% | $0.35 | 1,260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69.6% | $0.17 | 505 |
| 14 | Claude Opus 5.5 | 68.4% | $13.16 | 3,110 |

独立したベンチマーク採点研究からは、リーダーボードのスコア差を読み解く際の注意が呼びかけられている。2026年12月6日にFidianが実施した監査（**20のベンチマーク**にわたる**17のフロンティアモデル**の約**50,000件のエージェント実行履歴（ロールアウト）**を対象）では、公式検証器（verifier）の平均精度は**適合率（precision）79.2%**、**再現率（recall）68.5%**にとどまり（両指標とも80%を超えたのは**20件中7件**のみ）、`Terminal-Bench 4.1`（**再現率73%**）や`Harvey LAB`（**再現率29%**）のスコアを押し下げていることが判明した。[14] またFidianは、不完全な検証器によって`DeepSWE 1.1`では下位モデルの順位が最大**8ランク**押し上げられる可能性があるほか、真の性能が横ばいのままでもBest-of-n最適化によって見かけ上の合格率が**+30パーセントポイント**以上かさ上げされ得ると指摘している。[14]

## DeepSeek-V4.1-FlashのオープンウェイトとAPIアクセス

開発者は、Hugging FaceからMITライセンスの`deepseek-ai/DeepSeek-V4.1-Flash-1214`ウェイトを取得してセルフホストするか、OpenAI互換フォーマット（`https://api.deepseek.com`）またはAnthropic互換フォーマット（`https://api.deepseek.com/anthropic`）を介してホスト型の`deepseek-flash`エンドポイントを呼び出すことができる。[4][5][6] また、OpenRouter上では`deepseek/deepseek-v4.1-flash`および固定スナップショットである`deepseek/deepseek-v4.1-flash-1017`の両方についてサードパーティのルーティングも提供されている。[12][13] DeepSeekの料金ページでは、`deepseek-flash`は100万（1M）コンテキスト、最大384K出力、JSON出力、ツール呼び出し、Responses API、ビジョン対応を備え、従来通りの料金（キャッシュヒット入力トークン100万あたりオフピーク時0.003ドル / ピーク時0.006ドルから）で掲載されている。[4]

## DeepSeek-V4.1-Flashの評価上の留意点と未検証項目

DeepSeekが2026年12月14日に公開したベンチマーク表は、82タスクのオフライン版OSWorld V2.1サブセット（インターネット接続なし）や清華大学の非公開数学セットなど、特定のハーネスやサブセットに紐づいた企業報告値を反映している。[2] DeepSeek自身も、1214はより大規模なオープンソースモデルに匹敵するものの、主要なプロプライエタリモデルとの間には依然として差が残っていると述べている。[1] Fireworksの12月16日付`DeepSWE v1.1`ボードはサードパーティによるデバッグ性能ランキングを提供しているが、Fidianによる12月6日の検証器監査は、自動採点の誤差がフロンティアエージェントのベンチマーク全体で順位を変動させ得ることを示している。[10][14]

OpenRouterの利用統計はOpenRouter経由でルーティングされたトラフィックを表すものであり、AI市場全体を示すものではない。[9] 2026年12月26日時点で、DeepSeekが12月14日に発表したその他のベンチマークに関する独立したサードパーティによる再現検証、実環境でのデスクトップ自動化の成功率、および`1214`と`Claude Opus 5.6`を直接比較する未検証のサードパーティの主張については、いずれも未確認のままである。[2][3]

## よくある質問

### 2026年12月14日のDeepSeek-V4.1-Flash-1214アップデートでは何が変わりましたか？

DeepSeekはWeb、アプリ、APIのすべてにおいて10月の1017チェックポイントをDeepSeek-V4.1-Flash-1214に置き換え、deepseek-flashのAPI名と料金を据え置いたまま、長期的なコンピュータ操作と並列ツール呼び出しを改善しました。 [1][2][4]

### 2026年後半、DeepSeek V4.1 Flash 1017はOpenRouterでどの程度広く使われていましたか？

トークン量ベースで非常に広く使われていました。OpenRouterの「State of AI 2026」レポートによると、2026年10月1日から11月30日の間に、V4.1 Flash 1017は37タスク中29タスクでトークン量首位となり、ソフトウェア実装トークンの33%を処理しました（一方、Claude Opus 5.5はトークン量の3.5%、支出額の27%を処理）。 [9][11]

### FireworksのDeepSWE v1.1リーダーボードでDeepSeek-V4.1-Flash-1214は何位でしたか？

26モデル中1位でした。2026年12月16日の更新において、1214は1タスクあたり0.16ドル・695秒で80.0%（avg@3）を記録し、GPT-6.3 Astra（77.8%、6.98ドル）やGemini 4 Carbon（76.4%、7.90ドル）を上回りました。 [10]

### DeepSWE v1.1のようなエージェントベンチマークのスコアに誤差は全くありませんか？

いいえ。20のエージェントベンチマークにわたる約50,000件の実行履歴を対象としたFidianの2026年12月6日の監査では、検証器の平均精度は適合率79.2%・再現率68.5%にとどまり、不完全な検証器によってDeepSWE 1.1では下位モデルの順位が最大8ランク変動し得ることが判明しています。 [14]

### DeepSeek-V4.1-Flash-1214のウェイトはどのライセンスで公開されていますか？

deepseek-ai/DeepSeek-V4.1-Flash-1214のHugging Face公式モデルカードには、MITライセンスと記載されています。 [5]

### DeepSeek-V4.1-Flash-1214は単体でデスクトップコンピュータを操作できますか？

いいえ。DeepSeekのコンピュータ操作ガイドでは、モデルによる画面分析や行動決定と、権限を保持してデスクトップ操作を実行する外部エージェントフレームワークおよびローカル実行プログラムとが区別されています。 [1][3]

## 引用できる文

- 2026年12月14日、DeepSeekはdeepseek-flashのAPI名と料金を据え置いたまま、Web、アプリ、APIのすべてでDeepSeek-V4.1-Flash-1017をDeepSeek-V4.1-Flash-1214に置き換えた。 [1][2][4][6]
- テクニカルレポートarXiv:2609.19969にはベース552BとEngram 196Bのパラメータ（合計748B）が記載されており、OpenRouterは入力8B・出力16BパラメータというCEDの非対称アクティブ化について記述している。 [7][12][13]
- OpenRouterの「State of AI 2026」レポート（3130兆トークン、2025年12月〜2026年11月）によると、2026年10月1日から11月30日の間にDeepSeek V4.1 Flash 1017は37タスク中29タスクでトークン量首位となり、ソフトウェア実装トークンの33%を占めた（Claude Opus 5.5はトークン量の3.5%、支出額の27%）。 [9][11]
- Fireworks AIのDeepSWE v1.1リーダーボード（2026年12月16日更新、26モデル、avg@3）において、DeepSeek V4.1 Flash (1214)は80.0%（1タスクあたり0.16ドル、695秒）で1位となり、77.8%（6.98ドル）のGPT-6.3 Astraを上回った。 [10]
- Fidianによる2026年12月6日の検証器監査（約50,000実行履歴、17モデル、20ベンチマーク）では、適合率と再現率の両方で80%を超えたのは20ベンチマーク中7件のみであると報告され、DeepSWE 1.1で最大8ランクの順位押し上げが起こり得ることが指摘された。 [14]
- DeepSeekのコンピュータ操作ドキュメントでは、モデルの推論と、デスクトップアプリケーションを操作する外部エージェントフレームワークおよびローカル実行プログラムとが区別されている。 [1][3]

## 年表

- 2026-02-06: OpenRouterにおいて、自律型エージェント用APIキーの単日トークン量が初めて人間のユーザーを上回る（週次でも2月2日の週に逆転）。 [9][11]
- 2026-09-10: DeepSeekがMITライセンスのマルチモーダルMoEモデルとしてDeepSeek-V4.1-Flashを公開。 [1]
- 2026-09-17: DeepSeekがベース552BおよびEngram 196Bパラメータと100万コンテキストを詳述したテクニカルレポートarXiv:2609.19969を投稿。 [7]
- 2026-10-17: DeepSeekがHugging FaceおよびAPIにてDeepSeek-V4.1-Flash-1017チェックポイントを公開。 [1][2][13]
- 2026-12-03: Axel Labsが1基の24GB RTX 4090と468.1 GiBのサーバーRAMを用いてDeepSeek-V4.1-Flash-1017を動作させるデモンストレーションを実施。 [8]
- 2026-12-06: Fidianが20のエージェントベンチマークにわたる約50,000件の実行履歴の監査を公開し、DeepSWE 1.1の順位変動を含む採点の再現率および適合率の誤差を指摘。 [14]
- 2026-12-14: DeepSeekがWeb、アプリ、およびdeepseek-flash APIをMITライセンスのDeepSeek-V4.1-Flash-1214へアップグレード（料金は据え置き、コンピュータ操作を改善）。 [1][2][5]
- 2026-12-16: Fireworks AIがDeepSWE v1.1リーダーボードを更新し、DeepSeek V4.1 Flash (1214)が80.0% avg@3（1タスクあたり0.16ドル）で1位を獲得。 [10]
- 2026-12-26: 東亜日報がOpenRouterの「State of AI 2026」の調査結果を報じ、エージェントのトークン急増とDeepSeek V4.1 Flash 1017によるソフトウェア実装トークンシェア33%に注目。 [9][11]

## 出典

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. 公開 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (閲覧 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. 公開 2026-12-14. https://api-docs.deepseek.com/updates/ (閲覧 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (閲覧 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (閲覧 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. 公開 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (閲覧 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (閲覧 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 公開 2026-09-17. https://arxiv.org/html/2609.19969 (閲覧 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. 公開 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (閲覧 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (閲覧 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. 公開 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (閲覧 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. Dong-A Ilbo. 公開 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (閲覧 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (閲覧 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (閲覧 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. 公開 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (閲覧 2026-12-26; tier 2: academic or news)

## このページを引用する

Mimirwiki. "DeepSeek-V4.1-Flash." 版 5bf6d87e, 2026-12-26. https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash)
