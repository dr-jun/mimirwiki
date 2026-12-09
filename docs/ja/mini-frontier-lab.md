---
title: "Mini-Frontier-Lab"
subtitle: "AIエージェントによる自律的な言語モデルの研究・訓練を評価する研究用ベンチマーク"
canonical_url: https://mimirwiki.com/ja/wiki/mini-frontier-lab
language: ja
page_class: entity
revision_sha256: 86e5cfb2e58fd61b697d44d76395e183523f29c62963747bd571b04d545e7434
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/ja/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/ja/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/ja/wiki/mini-frontier-lab.jsonld
translations:
  en: https://mimirwiki.com/wiki/mini-frontier-lab
  ko: https://mimirwiki.com/ko/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  es: https://mimirwiki.com/es/wiki/mini-frontier-lab
  de: https://mimirwiki.com/de/wiki/mini-frontier-lab
  fr: https://mimirwiki.com/fr/wiki/mini-frontier-lab
  pt: https://mimirwiki.com/pt/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  hi: https://mimirwiki.com/hi/wiki/mini-frontier-lab
  ar: https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/ja/wiki/mini-frontier-lab](https://mimirwiki.com/ja/wiki/mini-frontier-lab)

# Mini-Frontier-Lab

> Mini-Frontier-Lab（MFL）は、Metaと大学の共同研究チームが2026年12月に公開したベンチマークである。GPUを8基搭載した1ノードで、解法を限定しない29のLLM研究タスクと、ランダムな初期重みから対話モデルを訓練する5タスクのフルループなどを通じて、AIエージェントを評価する。評価した8つの最先端モデルのうち、人間の専門家水準を示すFrontier基準への単一試行での到達率（pass@1）は最高で3.4%だった。

Mini-Frontier-Lab（MFL）は、AIエージェントが大規模言語モデル（LLM）の研究と訓練を自動化できるかを評価するオープンソースの研究用ベンチマークである。Meta FAIR、Meta TBD、スタンフォード大学、カリフォルニア大学バークレー校、プリンストン大学、ワシントン大学の研究者が2026年12月に公開した。GPUを8基搭載した1ノードで実行する29の長時間タスクと、複数のタスクを連結した評価で構成される。

**別名:** MFL

## 主要な事実

- **個別タスク:** 解法を限定しないLLM研究タスク29件 [1]
- **フルループチェーン:** 連結した5タスク（エージェント実行時間54時間、H200 GPU 8基） [1]
- **最高pass@1到達率:** 3.4%（Fable 5.2、58試行中2回） (時点 2026-12-07) [1]
- **ソフトウェアライセンス:** MITライセンス [3]

## ファクトシート

- **正式名称:** Mini-Frontier-Lab（MFL） [1]
- **公開時期:** 2026年12月 [1]
- **著者の所属:** Meta FAIR、Meta TBD、スタンフォード大学、カリフォルニア大学バークレー校、プリンストン大学、ワシントン大学 [1]
- **タスク数:** 個別タスク29件と連結型評価セット [1]
- **計算環境:** GPU（H100またはH200）8基を搭載した1ノード、3〜14時間、オフライン [1]
- **パッケージのバージョン:** 0.2.0（Python 3.12以降、Harbor） (時点 2026-12-07) [6]
- **ライセンス:** MITライセンス [3]
- **リポジトリ:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## Mini-Frontier-Labの目的と再帰的自己改善の評価範囲

Mini-Frontier-Lab（MFL）は、Jiacheng Zhuを中心に、Meta FAIR、Meta TBD、スタンフォード大学、カリフォルニア大学バークレー校、プリンストン大学、ワシントン大学の共同研究者がまとめた2026年12月の技術報告書で発表された。[1] 小規模な簡易実験ではなく、最先端の言語モデル研究で用いられる現実的な作業工程を自律型AIエージェントが遂行できるかを検証し、再帰的自己改善（recursive self-improvement、RSI）の能力を測定する。[1]

ベンチマークのコードと評価用フレームワークは、`mini-frontier-lab`のバージョン0.2.0として、MITライセンスの下でGitHubから配布されている。Python 3.12以降を必要とし、試行の実行と採点にはHarborを使用する。[2][3][6]

## Mini-Frontier-Labの29の個別タスクとFrontier基準

Mini-Frontier-Labには、解法を限定せず、遂行に長時間を要する29のタスクがあり、公開リポジトリの`tasks`ディレクトリに収録されている。対象は、事前学習、中間学習、教師ありファインチューニング、強化学習、アラインメントという5つのLLM訓練方式と、モデル、データ、システム、推論という4つの作業分野にわたる。[1][4] 各タスクはH100またはH200のGPUを8基搭載した1ノードで、オフラインで3〜14時間実行される。エージェントはコードを書き、データを生成または処理し、訓練ジョブを起動・監視し、チェックポイントを評価する必要がある。[1]

各個別タスクには、人間の専門家水準を示す性能閾値であるFrontier基準（Frontier bar）が設定されている。再実行可能な模範手順によって、その基準に到達できることが確認されている。[1] エージェントの成績は、単一試行でFrontier基準に到達する割合を示すFrontier到達率（pass@1）と、ベースラインから基準までどの程度近づいたかを示す平均Frontierスコアの両方で評価される。[1]

## Mini-Frontier-Labにおける実行環境を連結した評価

研究開発の全工程を再現するため、Mini-Frontier-Labは、あるタスクでのエージェントの出力を次のタスクの初期入力とする連結型評価（chain-of-environments）を導入し、`chains`ディレクトリで公開している。[1][5] フルループチェーンでは、エージェントは29のうち5つのタスク（事前学習、中間学習、教師ありファインチューニング（SFT）、強化学習（RL）、人間のフィードバックによる強化学習（RLHF））を順番に実行する。H200 GPUを8基搭載した1ノードで、エージェント実行時間54時間をかけ、ランダムな初期重みから言語モデルを訓練する。[1]

フルループのチェックポイントは、訓練から分離された6つの評価項目をまとめたmini-AA指数で評価される。項目は、GSM8K、IFEval（厳格判定）、HumanEvalのpass@1、SmolLM2-360M-Instructに対する対話での勝率、TB-Liteのターミナル課題、評価用に取り分けたテキストの1バイト当たりのビット数である。[1] 別のメタタスクでは、H100 GPU 8基で5時間の構築セッションを1回実行し、その結果を銀行業務、自動化、ターミナル、ソフトウェア工学（SWE）の4分野で並行して行う事後訓練につなげる。[1]

## Mini-Frontier-Labの初回評価の結果と限界

2026年12月の技術報告書で、著者らはMini-Frontier-Labを用いて、Fable 5.2、gpt-6-2-astra、Opus 5.5、GPT-6.1 Sol、gpt-6-astra、Gemini 4 Carbon、Gemini 3.8 Flash、Grok 4.7の8つの最先端モデルを評価した。[1] 人間の専門家水準を示すFrontier基準への到達はまれだった。単一試行でのFrontier到達率（pass@1）はFable 5.2が3.4%（58試行中2回）で最も高く、gpt-6-2-astra、Opus 5.5、GPT-6.1 Solはそれぞれ1.7%、残る4モデルは0.0%だった。[1]

最も成績の良いエージェントでも、タスクのベースラインからFrontier基準までの差を平均で半分も縮められず、最初に選んだアプローチの範囲内で試行錯誤を繰り返す傾向があった。[1] 著者らは、ホストマシンのハードウェア構成区分の違いによって、マシン間でスコアにばらつきが生じうると指摘した。また、現行のAIエージェントと完全な再帰的自己改善の実現との間には、依然として大きな隔たりがあると結論づけた。[1]

## よくある質問

### Mini-Frontier-Labの個別タスクとフルループ評価はどう違うか？

個別タスクでは、GPU 8基で3〜14時間かけて取り組む単独の研究課題について、人間の専門家水準を示すFrontier基準に照らしてエージェントを評価する。フルループ評価では、事前学習、中間学習、SFT、RL、RLHFの5タスクを連結し、各段階のチェックポイントを次の段階に引き継ぎながら、エージェント実行時間54時間でランダムな初期重みから言語モデルを訓練する。 [1]

### 論文で報告された単一試行での最高成功率はどのくらいか？

著者らが評価した8つの最先端モデルのうち、Frontier到達率（pass@1）が最も高かったのはFable 5.2で、58試行中2回、3.4%の割合でFrontier基準に到達した。 [1]

### Mini-Frontier-Labはどのようなハードウェアとソフトウェアを使用するか？

タスクはH100またはH200のGPUを8基搭載した1ノードでオフライン実行する。オープンソースのリポジトリはMITライセンスで公開されており、Python 3.12以降を必要とする。評価の実行と採点にはHarborを使用する。 [1][3][6]

### フルループチェーンの最終モデルはどのように採点されるか？

最終チェックポイントは、訓練から分離された6つの評価指標を組み合わせたmini-AA指数で評価される。指標は、GSM8K、IFEval（厳格判定）、HumanEvalのpass@1、SmolLM2-360M-Instructに対する対話での勝率、TB-Liteのターミナル課題、評価用に取り分けたテキストの1バイト当たりのビット数である。 [1]

## 引用できる文

- Mini-Frontier-Labは、解法を限定しない長時間のLLM研究タスク29件で構成される。各タスクはGPUを8基搭載した1ノード上でオフラインで3〜14時間実行される。 [1][4]
- Mini-Frontier-Labのフルループチェーンは、事前学習、中間学習、SFT、RL、RLHFの5タスクを連結し、H200 GPU 8基を使ってエージェント実行時間54時間でランダムな初期重みからLLMを訓練する。 [1][5]
- 2026年12月の報告書で評価された8つの最先端モデルのうち、人間の専門家水準を示すFrontier基準への単一試行での到達率（pass@1）が最も高かったのはFable 5.2で、3.4%（58試行中2回）だった。 [1]
- Mini-Frontier-Labの公式リポジトリはMITライセンスで公開されており、Python 3.12以降とHarborを使用する（パッケージのバージョンは0.2.0）。 [2][3][6]

## 年表

- 2026-12: Meta FAIR、Meta TBD、各大学の研究者が、Mini-Frontier-Labの技術報告書と、MITライセンスを適用したGitHubリポジトリ（バージョン0.2.0）を公開した。 [1][2][3][6]

## 出典

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. 公開 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (閲覧 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). 公開 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (閲覧 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). 公開 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (閲覧 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). 公開 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (閲覧 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). 公開 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (閲覧 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). 公開 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (閲覧 2026-12-07; tier 3: official site)

## このページを引用する

Mimirwiki. "Mini-Frontier-Lab." 版 86e5cfb2, 2026-12-07. https://mimirwiki.com/ja/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/ja/wiki/mini-frontier-lab](https://mimirwiki.com/ja/wiki/mini-frontier-lab)
