---
title: "INTELLECT-4"
subtitle: "Prime Intellectが公開した2,840億パラメータ（有効130億）のMITライセンス再帰型言語モデル"
canonical_url: https://mimirwiki.com/ja/wiki/intellect-4
language: ja
page_class: entity
revision_sha256: ff96616b47aae495fabdbadbb693745068d95b876f309d7acb604c248561daa6
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/intellect-4.md
  txt: https://mimirwiki.com/ja/wiki/intellect-4.txt
  json: https://mimirwiki.com/ja/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/ja/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/ja/wiki/intellect-4](https://mimirwiki.com/ja/wiki/intellect-4)

# INTELLECT-4

> INTELLECT-4は、長時間のエージェント作業向けにPrime Intellectが2026年12月18日にMITライセンスで公開したテキスト専用の2,840億パラメータ（有効130億）MoEモデルであり、100万トークンのコンテキストウィンドウ、MXFP8の重み、3段階の推論強度（low、high、max）を備える。モデルごとに異なるハーネスを使用したPrime Intellect自身の14ベンチマーク表では、全体平均54.3%で14項目中7項目（同率1位を含む）で最高値を記録したが、コーディング平均は43.2%となり、Inkling 2 Small（45.8%）およびGLM-5.3 Flash（45.0%）を下回っている。

INTELLECT-4（PrimeIntellect/INTELLECT-4とも表記）は、Prime Intellectが2026年12月18日にMITライセンスで公開した、総パラメータ数2,840億、トークンあたりの有効パラメータ数130億、コンテキストウィンドウ100万トークンのMixture-of-Experts（MoE）再帰型言語モデル（recursive language model、RLM）である。DeepSeek-V4-Flash-BaseをベースにPrime IntellectのModel Factoryスタックで事後学習（ポストトレーニング）されており、テキスト専用モデルとして主にMXFP8精度で配布されている。また、Prime Agentハーネスと共同設計されており、永続的なカーネルでのPythonコードの記述と実行、コードからのツール呼び出し、自身のコンテキストの圧縮、およびサブエージェントへのサブタスク委譲を行う。付随するテクニカルレポート（arXiv:2612.35428）は2026年12月21日に投稿され、2026年12月22日にv2へ改訂された。

**別名:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## 主要な事実

- **公開日 / レポート発表日:** モデル公開 2026-12-18、arXiv:2612.35428 v1 2026-12-21、v2 2026-12-22 [3]
- **アーキテクチャ / 規模:** 総計2,840億（284B）・有効130億（13B）MoE、100万トークンコンテキスト、テキスト専用、MXFP8 [2]
- **ベースモデル / ライセンス:** DeepSeek-V4-Flash-Base、MITライセンス [2]
- **強化学習（RL）実行規模:** B200 GPU 456基で9.5日間にわたり1,130ステップ（500万超のロールアウト） [1]
- **全体平均 / コーディング平均:** 全体 54.3%（14項目中7項目で首位、うち同率1項目）、コーディング 43.2%（自社報告・異なるハーネス混在） (時点 2026-12-18) [1]

## ファクトシート

- **開発元:** Prime Intellect [1]
- **モデル公開日:** 2026-12-18 [1]
- **テクニカルレポート:** arXiv:2612.35428（v1 2026-12-21、v2 2026-12-22、全53ページ） [3]
- **アーキテクチャ:** Mixture-of-Experts（DeepSeek-V4-Flash） [2]
- **パラメータ数:** 総計2,840億（284B） / トークンあたり有効130億（13B） [2]
- **ベースモデル:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **コンテキストウィンドウ / モダリティ:** 100万（1M）トークン / テキスト専用 [2]
- **精度 / 重み:** MXFP8（個別のBF16リポジトリへのリンクも提供） [2]
- **推論強度（Reasoning Efforts）:** low、high、max（デフォルト: max） [2]
- **ライセンス:** MIT [2]
- **サービング（vLLM）:** vLLM 0.37.0で対応予定（それ以前はnightlyビルドが必要） (時点 2026-12-25) [2]

## INTELLECT-4の概要、公開日、および技術仕様

Prime Intellectは2026年12月18日、公式ブログおよびHugging Face（`PrimeIntellect/INTELLECT-4`）にてINTELLECT-4を公開し、続いて全53ページのテクニカルレポート `INTELLECT-4: Technical Report`（`arXiv:2612.35428`）を発表した。バージョン1は2026年12月21日に投稿され、2026年12月22日にバージョン2へ改訂された。[1][2][3] 本モデルは、2026年4月22日にHugging Faceで初公開されたベースチェックポイント `deepseek-ai/DeepSeek-V4-Flash-Base` から事後学習されたものであり、同じベースチェックポイントを共有する比較対象モデルのDeepSeek-V4-Flash-0731をはじめとする他のDeepSeekファミリーのリリースとは異なる。[2][8]

公式モデルカードによると、INTELLECT-4は総パラメータ数2,840億、トークンあたりの有効パラメータ数130億のMixture-of-Expertsアーキテクチャを採用し、100万トークンのコンテキストウィンドウをサポート、テキストのみの入力を受け付け、MITライセンスで提供される。[2] 重みはMXFP8精度で公開されており、モデルカードからは個別のBF16リポジトリ（`PrimeIntellect/INTELLECT-4-BF16`）もリンクされている。また、`low`、`high`、`max`（デフォルトは `max`）の3つの推論強度（reasoning-effort）モードをサポートしている。[2] INTELLECT-4はJinjaチャットテンプレートを備えておらず、プロンプトの構築やツール呼び出し・推論トレースのパースにはPrime Intellect独自の `renderers` ライブラリを必要とする。[2]

## 学習レシピと再帰型言語モデルの設計

INTELLECT-4は、Prime Agentハーネスと共同設計された再帰型言語モデル（RLM）としてネイティブに学習された。[1][2] プレーンテキストの対話ターンループのみに依存するのではなく、永続的なPython REPLカーネル内で動作し、コンテキストを変数として扱い、コードからプログラム的にツールを呼び出し、名目上のコンテキストウィンドウを超えて処理を継続するために自身のコンテキストを圧縮し、サブタスク用のサブエージェントを生成する。[1][2][6]

Prime Intellectの報告によれば、データ生成、教師ありファインチューニング（SFT）、非同期強化学習（RL）、および評価を組み合わせた事後学習パイプライン全体が同社のModel Factoryプラットフォーム上で実行された。[1] Data Factoryによって、ソフトウェアエンジニアリング、ターミナル操作、エンタープライズ知識労働、科学分野にわたる520万件のSFTシーケンスと約21,400件のRLタスクが生成された。[1] 非同期RLは456基のNVIDIA B200 GPUを用いて9.5日間にわたり1,130ステップ実行され、500万件以上のロールアウトを生成した。個々のロールアウトは最大48時間継続し得るため、ピーク時には20,000件以上のロールアウトが同時進行し、60,000個以上の隔離されたPrime SandboxesマイクロVMが稼働した。[1][3] 3つの推論強度レベルはすべて単一のRL実行内で学習された。RL中のDeepSWEにおいて、`max` 強度は38.0%から56.6%（最後5つのチェックポイントの平均）へと上昇した一方、`low` 強度はトークン使用量を33%抑えつつ初期の `max` スコアを上回って完了した。[1]

## ベンチマーク結果と評価上の留意点

以下のベンチマーク数値はすべて、Prime Intellectが2026年12月18日のブログ記事、モデルカード、およびテクニカルレポートで公表した14種のエージェント評価スイートにおける自社発表値である。[1][2][3] この比較ではエージェントハーネスが統一されていない。Prime Intellectは、INTELLECT-4をPrime Agentで、GLM-5.3 FlashをClaude Codeで、DeepSeek-V4-Flash-0731をDeepSeek Harnessで、Inkling 2およびBeam 1.0をPiでそれぞれ評価し、各セルには公表済みスコアとPrime Intellect独自評価のうち高い方の数値を記載している。[1][2]

| ベンチマーク | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (text only) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

全体として、Prime IntellectはINTELLECT-4の単純平均（非加重平均）を54.3%と報告しており、Inkling 2 Small（54.0%）、GLM-5.3 Flash（49.3%）、DeepSeek-V4-Flash-0731（48.0%）、Beam 1.0（45.3%）、およびInkling 2 Mini（40.9%）を上回った。INTELLECT-4は14項目中7項目（単独首位6項目、およびPI-OfficeQA v2におけるスコア76.3でのInkling 2 Smallとの同率首位1項目）でトップとなり、同一ベースモデルを持つDeepSeek-V4-Flash-0731に対しては14スイート中13スイートで優位に立った。[1][2][3] しかし、同じカテゴリ別内訳において、INTELLECT-4のコーディング平均は43.2%にとどまり、Inkling 2 Small（45.8%）とGLM-5.3 Flash（45.0%）の両方に後れを取った一方、知識労働（knowledge work）ではInkling 2 Smallの59.8%に対して62.0%で首位となった。[1] モデルカードでは、PI-AutomationBenchおよびPI-OfficeQA v2はタスク仕様を修正したPrime Intellect独自の監査済み派生版であること、またGDP.pdfではテキスト専用モデルであるためLiteParseによって抽出されたテキストを読み取っていることが注記されている。[2] 2026年12月19日にP.K. Sharmaが行った独立レビューでは、Inkling 2 Smallに対する四捨五入前の全体スコア差は0.35ポイント（いずれか1項目で4.9ポイントの変動があれば順位が逆転することを意味する）と算出され、その時点ではArtificial AnalysisにもVals IndexにもINTELLECT-4が掲載されていなかったことが報告されている。[7]

## オープンソーススタックとvLLMサービング要件

モデルの重みとあわせて、Prime IntellectはINTELLECT-4に関連する5つのオープンソースリポジトリとして `prime-rl`、`verifiers`、`prime-agent`、`nano-rlm`、および `renderers` を挙げている。[2] `prime-rl` リポジトリ（Apache 2.0）は、FSDP2、vLLM、エキスパート並列およびコンテキスト並列、FP8/MXFP8/NVFP4学習、ならびに `intellect-4` レシピをサポートする非同期RLおよびSFTインフラストラクチャを提供する。[4] `verifiers` ライブラリは、Prime IntellectのEnvironments Hubおよび `prime-rl` と連携するRL環境と評価を管理する。[5] `prime-agent`（MITライセンス）は、`rlm.spawn(...)` によるサブエージェント、デーモンベースの継続性、`/refine` による継続的なハーネス状態更新、`/goal` および `/autonomous` モードを備えた永続的Python REPLハーネスを実装している。同ドキュメントでは、モデルが生成したPythonコードやシェルコマンドがユーザーの権限で実行されるため、ワーカーおよびカーネルプロセスはセキュリティサンドボックスではないと警告している。[6]

セルフホスティングに関して、モデルカードはvLLMを用いたサービング方法として `--tokenizer-mode intellect4`、`--reasoning-parser intellect4`、`--tool-call-parser intellect4`、および `--enable-auto-tool-choice` の指定に加え、`--tensor-parallel-size 4` と `--kv-cache-dtype fp8` を使用した構成例を記載している。[2] サポートはvLLMの `main` ブランチに実装されており、vLLM `0.37.0` に含まれる見込みであるため、同バージョンがリリースされるまではvLLMのnightlyビルドをインストールする必要がある。[2] Prime Intellectはサンプリングパラメータとしてtemperature `1.0` およびtop-p `0.95` を推奨している。[2] また、リリース時のブログ記事によれば、INTELLECT-4はPrime InferenceおよびOpenRouter経由でも利用できる。[1]

## 未確認の詳細と適用範囲

2026年12月25日時点で、INTELLECT-4の14ベンチマークスコアに関する独立した第三者による再現結果、韓国語での評価結果、ならびにSFT全体の計算資源予算やドル換算の学習コストは、引用された情報源では確認されていない。[1][2][3][7] 公式モデルカードには英語以外の対応言語の完全な一覧はまだ確定していないと記されており、またPrime IntellectはData Factoryで生成された520万件のSFTシーケンスおよび約21,400件のRLタスクを公開していない。[1][2] 競合モデルをすべてPrime Agent内で動作させた場合に異なるスコアになるかどうかや、全14スイートにわたり単一の標準化されたハーネスの下でINTELLECT-4が競合モデルに対してどのような性能を示すかについては、公開されているリリース表からは確立されていない。[1][2][3]

## よくある質問

### INTELLECT-4とは何ですか？また、いつ公開されましたか？

INTELLECT-4は、Prime Intellectが2026年12月18日に公開したMITライセンスの2,840億パラメータ（有効130億）再帰型言語モデルです。付随するテクニカルレポート（arXiv:2612.35428）は2026年12月21日に投稿され、2026年12月22日にv2へ改訂されました。 [1][2][3]

### INTELLECT-4のパラメータ数、コンテキストウィンドウ、ベースモデルは何ですか？

INTELLECT-4はMixture-of-Expertsアーキテクチャを採用しており、総パラメータ数は2,840億、トークンあたりの有効パラメータ数は130億です。100万トークンのコンテキストウィンドウ、テキスト専用入力、MXFP8の重み（個別のBF16リポジトリへのリンクあり）、および3つの推論強度モード（low、high、max）を備えており、deepseek-ai/DeepSeek-V4-Flash-Baseから事後学習されています。 [2][8]

### INTELLECT-4はInkling 2 SmallやGLM-5.3 Flashより優れていますか？

Prime Intellect独自の14ベンチマーク表（モデルごとに異なるハーネスを使用）では、INTELLECT-4は全体平均54.3%を記録し、Inkling 2 Small（54.0%）やGLM-5.3 Flash（49.3%）を抑えて総合1位となり、14項目中7項目（同率首位1項目を含む）でトップとなっています。ただし、コーディングベンチマークの平均は43.2%でInkling 2 Small（45.8%）とGLM-5.3 Flash（45.0%）の両方を下回っており、独立した第三者によるベンチマークの再現も確認されていません。 [1][2][7]

### vLLMを使ってローカルでINTELLECT-4を実行するにはどうすればよいですか？

INTELLECT-4をセルフホスティングするには、vLLMでintellect4用のトークナイザモード、推論パーサー、およびツール呼び出しパーサーのフラグを指定する必要があります。正式サポートはvLLM 0.37.0で予定されているため、それ以前はvLLMのnightlyビルドが必要です。モデルカードでは4並列のテンソル並列化、FP8 KVキャッシュ、および推奨サンプリング設定としてtemperature 1.0、top-p 0.95が使用されています。 [2]

### Prime IntellectはINTELLECT-4とともにどのようなオープンソースツールを公開しましたか？

Prime Intellectは、MITライセンスのモデルの重みとあわせて、prime-rl（Apache 2.0の非同期RL/SFTフレームワーク）、verifiers（RL環境ライブラリ）、prime-agent（MITライセンスのRLMハーネス）、nano-rlm、およびrenderersを提供しています。学習データセット自体は公開対象として挙げられていません。 [1][2][4][5][6]

### INTELLECT-4はどのように学習されましたか？

INTELLECT-4は、Data Factoryで生成された520万件のシーケンスによる教師ありファインチューニング（SFT）の後、456基のB200 GPUを用いて9.5日間にわたり1,130ステップの非同期強化学習（RL）が行われました。このRL実行では約21,400件のタスクが処理され、最大60,000個超の隔離されたマイクロVM上で500万件以上のロールアウトが生成されました。 [1][3]

## 引用できる文

- Prime Intellectは2026年12月18日にMITライセンスの下でINTELLECT-4を公開し、2026年12月21日にテクニカルレポートarXiv:2612.35428を投稿した（v2は2026年12月22日に改訂）。 [1][2][3]
- INTELLECT-4はDeepSeek-V4-Flash-Baseから事後学習されたテキスト専用のMixture-of-Expertsモデルであり、総計2,840億・有効130億のパラメータ、100万トークンのコンテキストウィンドウ、MXFP8の重み、およびlow、high、maxの推論強度設定を備える。 [2][8]
- INTELLECT-4の非同期強化学習は、456基のNVIDIA B200 GPU上で9.5日間にわたり1,130ステップ実行され、500万件以上のロールアウトを伴った。 [1][3]
- モデルごとに異なるハーネスを使用したPrime Intellect自社公表の14ベンチマーク比較において、INTELLECT-4は全体平均54.3%（PI-OfficeQA v2での76.3による同率1位を含む14項目中7項目で首位）、知識労働で62.0%を記録している。 [1][2][3]
- 同じPrime Intellectのベンチマーク内訳において、INTELLECT-4のコーディングベンチマーク平均は43.2%であり、Inkling 2 Small（45.8%）およびGLM-5.3 Flash（45.0%）を下回っている。 [1]
- vLLMを用いたINTELLECT-4のセルフホスティングには、intellect4のトークナイザモード、推論パーサー、およびツール呼び出しパーサーが必要であり、vLLM 0.37.0でのサポートが見込まれている（リリース前はnightlyビルドが必要）。 [2]

## 年表

- 2026-04-22: deepseek-aiによってDeepSeek-V4-Flash-BaseチェックポイントがHugging Faceで公開される。 [8]
- 2026-12-18: Prime Intellectが発表ブログ記事とともにINTELLECT-4のモデルの重み（MITライセンス）を公開する。 [1][2]
- 2026-12-21: Prime Intellectが『INTELLECT-4: Technical Report』（arXiv:2612.35428 v1）を投稿する。 [3]
- 2026-12-22: 『INTELLECT-4: Technical Report』がバージョン2（arXiv:2612.35428v2）へ改訂される。 [3]

## 出典

1. INTELLECT-4. Prime Intellect. 公開 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (閲覧 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). 公開 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (閲覧 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. 公開 2026-12-21. https://arxiv.org/abs/2612.35428 (閲覧 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (閲覧 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (閲覧 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (閲覧 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. 公開 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (閲覧 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). 公開 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (閲覧 2026-12-25; tier 3: official site)

## このページを引用する

Mimirwiki. "INTELLECT-4." 版 ff96616b, 2026-12-25. https://mimirwiki.com/ja/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/ja/wiki/intellect-4](https://mimirwiki.com/ja/wiki/intellect-4)
