---
title: "RepurAgent"
subtitle: "既存薬の新たな用途を探索するAIエージェント"
canonical_url: https://mimirwiki.com/ja/wiki/repuragent
language: ja
page_class: entity
revision_sha256: 85c4684a05f0e82b14bb0d56d55f81f895b9b34de011e9220e636e3a0a6185fe
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/repuragent.md
  txt: https://mimirwiki.com/ja/wiki/repuragent.txt
  json: https://mimirwiki.com/ja/wiki/repuragent.json
  jsonld: https://mimirwiki.com/ja/wiki/repuragent.jsonld
translations:
  en: https://mimirwiki.com/wiki/repuragent
  ko: https://mimirwiki.com/ko/wiki/repuragent
  zh: https://mimirwiki.com/zh/wiki/repuragent
  es: https://mimirwiki.com/es/wiki/repuragent
  de: https://mimirwiki.com/de/wiki/repuragent
  fr: https://mimirwiki.com/fr/wiki/repuragent
  pt: https://mimirwiki.com/pt/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  it: https://mimirwiki.com/it/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/ja/wiki/repuragent](https://mimirwiki.com/ja/wiki/repuragent)

# RepurAgent

> RepurAgentはウプサラ大学が開発したドラッグ・リパーポジング向けAIシステムであり、2026年12月23日付のnpj Digital Medicine誌の論文において、希少疾患向けに5,159種の化合物を確信度の高い81種の候補に絞り込んだ。6つの専門AIエージェントが研究タスクを分担し、実行開始前に人間の科学者がすべての計画を承認する。急性骨髄性白血病を対象とした盲検テストでは、標準的な言語モデルでは3%にとどまった新規性と妥当性を兼ね備えた候補の割合が、RepurAgentでは18%に達した。公開済みのCOVID-19スクリーニングデータを用いた評価では、専門家の選定結果と極めて近い順位付けを実現した（完全一致を1とするAUC-ROCで0.987）。提案された薬剤については、今後新たな実験室での検証が必要となる。ローカル環境でRepurAgentを実行するためのコードは、MITライセンスの下で無料公開されている。

RepurAgentは、承認済みの既存薬から新たな医療用途を探索するドラッグ・リパーポジング（薬物転用、drug repurposing）を支援するオープンソースのAIシステムである。スウェーデンのウプサラ大学（Uppsala University）の研究者らが、欧州のREMEDi4ALLコンソーシアムと共同で開発した。

**別名:** Repuragent, Drug Repurposing Agentic System

## 主要な事実

- **開発者:** ウプサラ大学および欧州REMEDi4ALLコンソーシアム [1]
- **査読付き論文:** 2026年12月23日にnpj Digital Medicine誌で公開 [1]
- **エージェント構成:** 人間による計画承認を必須とする6つの連携AIエージェント [1]
- **白血病テスト結果:** 新規かつ妥当な候補が18%（GPT-5.2は3%） [1]
- **希少疾患スクリーニング:** MSD向けに5,159種の化合物から高確信度の81種を選出 [1]
- **ライセンスと利用方法:** MITライセンスの無料ローカルコード、および承認制のWebアプリ [6]

## ファクトシート

- **システム名:** RepurAgent (Drug Repurposing Agentic System) [5]
- **開発者:** ウプサラ大学（薬学バイオインフォマティクス部門）およびREMEDi4ALL [1]
- **掲載学術誌:** npj Digital Medicine（2026年12月23日） [1]
- **DOI:** 10.1038/s41746-026-03749-1 [1]
- **アーキテクチャ:** 6エージェント（計画、監督、調査、予測、データ、レポート） [1]
- **人間による監督:** 実行前に科学者による明示的な計画の承認が必須 [1]
- **AMLテスト（新規＋妥当）:** RepurAgent 18%、GPT-5.2 3%、Google Co-Scientist 12.5% [1]
- **COVID-19順位付け（AUC-ROC）:** 事前設定ルールなしで0.987、事前設定ルールありで1.00 [1]
- **MSD優先順位付け:** 5,159種の化合物から確信度の高い81種の候補を選出 [1]
- **ライセンス:** MITライセンス（GitHub上のローカル実行用コード） [6]
- **ホスト型Webアプリ:** repuragent.serve.scilifelab.se（手動のアカウント承認制） [5]

## RepurAgentの概要

RepurAgentは、承認済み医薬品の新たな医療用途を探索するドラッグ・リパーポジングを支援するために構築された、オープンソースのマルチエージェントAIシステムである。[1][5] スウェーデンのウプサラ大学の研究者らが、欧州のREMEDi4ALLコンソーシアムのツール、データセット、および標準作業手順書（SOP）を用いてRepurAgentを開発した。[1][8]

多くの計算ツールは、候補薬の初期リストを生成した段階で処理を終了する。[2] ウプサラ大学は、文献検索、安全性予測、アッセイデータ解析、根拠に基づくレポート作成など、より広範な研究サイクル全体にわたって支援を行うようRepurAgentを設計した。[1][2]

著者らは2026年4月22日にプレプリントの第1版をbioRxivに投稿し、2026年8月13日に更新した。[3][4] その後、2026年12月13日にパリで開催されたNeurIPS 2026のワークショップにてDinh Long HuynhがRepurAgentを発表した。[2] 査読付き学術誌であるnpj Digital Medicineは2026年12月17日に同論文を受理し、2026年12月23日に公開した。[1]

## 6つのAIエージェントと人間によるレビューの仕組み

RepurAgentは、研究リクエストを6つのAIエージェント（次の手順を自ら決定し、ツールを使ってタスクを完了させるプログラム）に分割して処理する。[1][5] エージェントが解析を実行する前に、人間の科学者が明示的な計画を確認、編集、承認する仕組みとなっている。[1]

| エージェント | 主な役割 |
| --- | --- |
| 計画（Planning） | プロトコルや過去の実行履歴を用いて、ユーザーのリクエストを実行可能なステップに分解する |
| 監督（Supervisor） | 各ステップを専門エージェントに割り当て、出力を確認し、進捗を追跡する |
| 調査（Research） | 論文を検索し、遺伝子、タンパク質、パスウェイ（生体内経路）、薬物を結ぶグラフを構築する |
| 予測（Prediction） | 事前学習済みモデルを実行し、体内での薬物動態や潜在的な毒性を推定する |
| データ解析（Data analysis） | 実験データ表を統合し、化合物をスコアリングして候補薬の順位付けを行う |
| レポート（Report） | 収集されたエビデンスに直接紐付けられた最終的な要約を作成する |

ローカル用コードベースのバージョン2では、監督エージェントが実行中のワークフローを計画ファイル内に保存し、各専門エージェントのコンテキストを分離している。[5] また、過去の成功した実行から得られたエピソード記憶（episodic memory）を保存するほか、REMEDi4ALLの標準作業手順書11件を検索する機能も備えている。[5]

## 3つの疾患における公開評価結果

2026年12月23日付のnpj Digital Medicine誌の論文では、仮説生成から実験データ解析にわたる3つの疾患シナリオにおいてRepurAgentの評価が行われた。[1]

| 疾患 | タスク | 報告された結果 |
| --- | --- | --- |
| 急性骨髄性白血病（血液のがん） | 出力元のシステムを伏せた盲検下で専門家が候補を採点 | 新規かつ妥当な候補：RepurAgent 18%、GPT-5.2 3%、Google Co-Scientist 12.5% |
| COVID-19 | 公開済みの抗ウイルス薬スクリーニングデータセットを再解析 | 事前設定ルールなしで専門家の選択と高い一致を示し（AUC-ROC 0.987）、ルールありで完全一致（1.00） |
| マルチプルスルファターゼ欠損症（超希少遺伝性疾患） | 5,159種の化合物をリパーポジングの可能性に基づき順位付け | 確信度の高い81種の候補を抽出。外部の専門家が有望な候補1種を個別に裏付け |

白血病の評価では、標準的な言語モデル（GPT-5.2）の方が妥当性（0.79対0.57）および開発可能性（0.58対0.40）においてRepurAgentよりも高いスコアを記録した。[1] 著者らは、標準モデルの上位提案の37%がすでに急性骨髄性白血病に使用されている既知の薬剤であったのに対し、RepurAgentでは7%であったことがその理由であると説明している。[1]

研究チームはGoogle Co-Scientistを外部から再実行できなかったため、公開されているCo-Scientistの単一の候補セットとRepurAgentを比較した。[1] 論文では、この比較からはシステム全体の優劣を判断することはできないと指摘している。[1] AUC-ROCは順位付けの正確さを0から1の尺度で測る指標である。論文によれば、手作業の解析では数週間を要していた専門家の順位付けを、RepurAgentは数分で再現したと報告されている。[1]

## 研究の限界と利益相反

論文では、提案された薬剤の実験室での検証が最も重要な次のステップであると位置づけている。[1] 白血病の候補薬はまだ実験で検証されておらず、COVID-19の事例はすでに公開されていたデータを再解析したものである。[1]

マルチプルスルファターゼ欠損症については、外部の専門家が81種の候補のうち1種を有望であると特定した。しかし、知的財産権上の制約から論文内ではその名称が伏せられている。[1] RepurAgentの提案はあくまで仮説であり、今後の検証が不可欠である。[1]

論文の倫理申告において、著者らのうち2名（Jordi Carreras PuigvertおよびOla Spjuth）がスウェーデンの企業Pixl Bio ABの株式を保有していることを開示している。[1]

## 研究者によるRepurAgentへのアクセスと実行方法

ウプサラ大学は、シングルユーザー向けのローカル版RepurAgentをMITライセンスの下でGitHub上に公開しており、無料でダウンロードしてローカル環境で実行できるようになっている。[5][6] RepurAgentをローカルで実行するには、Docker Desktopを使用するか、Python 3.12以上およびCPSign予測モデル用のJavaランタイムを導入する必要があり、あわせてOpenAIのAPIキーも必要となる。[5]

ローカル実行では、会話履歴、アップロードされたファイル、データベースがユーザーのコンピュータ上に直接保存され、ワークスペースはローカルマシン上でのみ提供される。[5] ウプサラ大学はまた、ローカルへのインストールが不要なブラウザ版をrepuragent.serve.scilifelab.seでホストしているが、新規アカウントの申請に対してはスタッフが手動で確認と承認を行っている。[1][5] 開発者は、GitHub上の別リポジトリであるpharmbio/repuragent-webにて、ホスト型Web版のソースコードを確認することができる。[1][5][7]

## よくある質問

### RepurAgentとは何ですか？

RepurAgentは、科学者が既存薬の新たな医療用途を発見できるよう支援するためにウプサラ大学とREMEDi4ALLコンソーシアムが開発した、オープンソースのマルチエージェントAIシステムです。人間の監督の下で、6つの専門エージェントが計画立案、文献調査、安全性予測、データ解析、レポート作成を担当します。 [1][5][8]

### RepurAgentは新しい薬を発見しましたか？

いいえ。RepurAgentは候補薬の順位付けを行いましたが、その中に実際の治療薬となったものはまだありません。マルチプルスルファターゼ欠損症向けに5,159種の化合物を81種の候補に絞り込みましたが、論文では今後も実験室での検証が必要であると述べられています。 [1]

### RepurAgentは査読付き学術誌に掲載されていますか？

はい、査読付き学術誌であるnpj Digital Medicineが2026年12月17日にRepurAgentの研究論文を受理し、2026年12月23日に公開しました。著者らはそれ以前の2026年4月と8月に、2つのバージョンのプレプリントをbioRxivに投稿しています。 [1][3][4]

### RepurAgentとGoogle Co-Scientistを比較するとどうなりますか？

急性骨髄性白血病の評価において、盲検下の専門家が新規かつ妥当と評価した候補の割合は、RepurAgentが18%であったのに対し、Google Co-Scientistは12.5%、GPT-5.2は3%でした。著者らは、公開されている単一の候補リストに基づいてCo-Scientistを評価したため、この比較だけではシステム全体の優劣は決定できないと注記しています。 [1]

### RepurAgentは無料で利用できますか？

ウプサラ大学はRepurAgentのローカル用ソースコードをMITライセンスの下で無料提供していますが、ローカル環境で利用する場合はユーザー自身のOpenAI APIキーを用意する必要があります。研究者はSciLifeLabでホストされているWeb版に申請することも可能で、こちらはスタッフが手動でアカウントを承認しています。 [5][6][7]

### RepurAgentには人間の関与が必要ですか？

はい、RepurAgentはすべてのタスクの開始時に人間による監督を必要とします。6つのAIエージェントが検索、予測、データ解析を実行する前に、科学者が明示的な実行計画を確認して承認しなければなりません。 [1][5]

## 引用できる文

- ウプサラ大学の研究者らは、2026年12月17日の受理を経て、2026年12月23日に査読付き学術誌npj Digital MedicineにてRepurAgentの研究論文を公開した。 [1]
- RepurAgentは6つの専門AIエージェントを使用し、タスクを実行する前に人間の科学者が明示的な計画を承認することを必須としている。 [1][5]
- 急性骨髄性白血病を対象とした盲検テストにおいて、新規かつ妥当と評価された候補の割合は、GPT-5.2の3%やGoogle Co-Scientistの12.5%に対し、RepurAgentでは18%であった。 [1]
- 全体の妥当性（0.79対0.57）および開発可能性（0.58対0.40）ではGPT-5.2がRepurAgentを上回ったが、これは主にGPT-5.2が選んだ候補の37%が既知の白血病治療薬であった（RepurAgentは7%）ことによる。 [1]
- COVID-19のレトロスペクティブ（後ろ向き）なスクリーニングデータにおいて、RepurAgentは事前設定ルールなしでAUC-ROC 0.987、事前設定ルールありで1.00の精度で専門家の化合物順位付けと一致した。 [1]
- マルチプルスルファターゼ欠損症について、RepurAgentは5,159種の化合物を確信度の高い81種の候補に絞り込み、外部の専門家が有望な候補1種を裏付けたが、知的財産権上の理由からその名称は非公開とされている。 [1]
- ウプサラ大学はRepurAgentのローカル用コードをMITライセンスの下で配布するとともに、手動承認制のWeb版をホストし、そのソースコードをGitHub上で公開している。 [5][6][7]

## 年表

- 2026-04-22: ウプサラ大学の研究者らがRepurAgentのプレプリント第1版をbioRxivに投稿。 [4]
- 2026-08-13: 著者らがRepurAgentのプレプリント第2版をbioRxivで公開。 [3]
- 2026-12-13: パリで開催されたNeurIPS 2026のML4Moleculesワークショップにて、Dinh Long HuynhがRepurAgentを発表。 [2]
- 2026-12-17: 査読付き学術誌npj Digital MedicineがRepurAgentの論文原稿を受理。 [1]
- 2026-12-23: npj Digital Medicineが査読付きのRepurAgent論文をオンラインで公開（DOI: 10.1038/s41746-026-03749-1）。 [1]

## 出典

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. 公開 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (閲覧 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. Uppsala University. 公開 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (閲覧 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. 公開 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (閲覧 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. 公開 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (閲覧 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (閲覧 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (閲覧 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (閲覧 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (閲覧 2026-12-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "RepurAgent." 版 85c4684a, 2026-12-29. https://mimirwiki.com/ja/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/ja/wiki/repuragent](https://mimirwiki.com/ja/wiki/repuragent)
