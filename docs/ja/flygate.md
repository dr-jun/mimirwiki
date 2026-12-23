---
title: "FlyGate"
subtitle: "市販前の薬物結合予測と市販後の有害事象レビューを連結するオープンソースAIエージェントワークフロー"
canonical_url: https://mimirwiki.com/ja/wiki/flygate
language: ja
page_class: entity
revision_sha256: 4286aba625a96ff92f71685ff6021f7c98dc7c1abcbe10160cc6795517b63a32
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/flygate.md
  txt: https://mimirwiki.com/ja/wiki/flygate.txt
  json: https://mimirwiki.com/ja/wiki/flygate.json
  jsonld: https://mimirwiki.com/ja/wiki/flygate.jsonld
translations:
  en: https://mimirwiki.com/wiki/flygate
  ko: https://mimirwiki.com/ko/wiki/flygate
  zh: https://mimirwiki.com/zh/wiki/flygate
  es: https://mimirwiki.com/es/wiki/flygate
  de: https://mimirwiki.com/de/wiki/flygate
  fr: https://mimirwiki.com/fr/wiki/flygate
  pt: https://mimirwiki.com/pt/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  it: https://mimirwiki.com/it/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/ja/wiki/flygate](https://mimirwiki.com/ja/wiki/flygate)

# FlyGate

> FlyGateは、市販前の結合予測（FlyDiscovery）と市販後の米国FDA FAERS有害事象トリアージ（FlyVigilance）、および3段階の主張検証レイヤー（critic）を連結するApache-2.0ライセンスのオープンソースAIエージェントワークフローである。Team FlyGateは2026年11月のAI Day Seoulに合わせて開催されたハッカソンで優勝し、NVIDIA DGX Sparkシステムを受賞した。プロジェクト資料によると、評価指標は保存データの再生に基づく自己評価であり、リアルタイムの患者モニタリングや臨床的助言ではない。

FlyGate（Project-FlyGate）は、韓国で開発されたオープンソース（Apache-2.0）のエージェンティックAIソフトウェアプロジェクトであり、裏付けとなるエビデンスを超える主張を棄却するよう設計された単一のワークフロー内で、市販前の薬物・標的結合予測（FlyDiscovery）と市販後の有害事象レビュー（FlyVigilance）を連結する。ソースコードおよびドキュメントはGitHubで公開されており、flygate.krのWebダッシュボードおよびNVIDIA APIキーを必要とするローカルのコマンドラインインターフェース（CLI）を備える。

**別名:** Project-FlyGate, FlyDiscovery, FlyVigilance

## 主要な事実

- **ライセンス:** Apache-2.0（オープンソース） [5]
- **モジュール:** FlyDiscovery（市販前） + FlyVigilance（市販後） [5]
- **ハッカソン受賞歴:** AI Day Seoul 2026ハッカソン優勝・NVIDIA DGX Spark受賞（決勝：2026年11月10日） (時点 2026-11-15) [1]
- **FAERSデータ範囲（自己報告）:** 2012年第4四半期〜2026年第2四半期（55四半期、重複除外後17,585,242症例） (時点 2026-09-28) [6]
- **実行環境要件:** macOS、Linux、またはWindows WSL、Python 3.10以上、NVIDIA APIキー（TypeSafeキーは任意） [5]

## ファクトシート

- **プロジェクト名:** FlyGate (Project-FlyGate) [5]
- **構成要素:** FlyDiscovery（市販前）およびFlyVigilance（市販後） [5]
- **ライセンス:** Apache-2.0 [5]
- **チーム構成:** 創薬・医療AI研究者および現役薬剤師からなる5名チーム [2]
- **受賞歴:** ハッカソン優勝、NVIDIA DGX Spark受賞（AI Day Seoul 2026） (時点 2026-11-15) [1]
- **コア技術:** NVIDIA Nemotron, BioNeMo NIM, Agent Skills, NemoClaw/OpenShell/OpenClaw, TypeSafe AI Jev [7]
- **ウェブサイト:** https://flygate.kr/ [4]
- **リポジトリ:** github.com/Team-FlyGate/Project-FlyGate [5]

## FlyGateの概要、チーム構成、および2026年ハッカソン受賞

**FlyGate**（`Project-FlyGate`）は、市販前の新薬候補物質の結合解析と市販後の有害事象レビューを単一のワークフローに統合し、引用されたエビデンスの範囲を超える結論を検証レイヤー（critic layer）によって遮断するオープンソース（Apache-2.0）のAIエージェントプロジェクトである。[4][5] Digital Insight（2026年11月11日付）によると、Team FlyGateは創薬・医療AI研究者と現役薬剤師からなる5名のチームであり、プロジェクトドキュメントではさらにバイオデータ解析、シングルセル・空間オミクス、病理・放射線画像AI研究、病院データサイエンス、および薬学ドメインレビューにわたる専門背景が記載されている。[2][5]

2026年11月、FlyGateは[NVIDIA](https://mimirwiki.com/ja/wiki/nvidia)とFastcampus（Day1Company）が共催し、NVIDIA AI Day Seoul 2026の期間中である2026年11月10日にソウルのCOEXで決勝が行われたハッカソンで優勝した。[1][2] NVIDIA公式ブログ（ページ記載日：2026年11月15日）およびBlockchain.News（2026年11月16日付）によると、決勝に進出した5チームがOpenShellランタイムを用いてエージェントを構築し、優勝チームのFlyGateにNVIDIA DGX Sparkシステムが授与された。[1][3]

情報源によって本ハッカソンイベントの名称表記は異なっている。[1][2][3][4] - **NVIDIA公式ブログ**（2026年11月15日）および**Blockchain.News**（2026年11月16日）：「Hangul Day hackathon」（ハングル・デー・ハッカソン、Fastcampus共催）。[1][3] - **Digital Insight**（2026年11月11日）：NVIDIA AI Day Seoul 2026のAgentic AI 10x Bootcamp Community Dayプログラム内で開催された「Agentic AI 해커톤」（Agentic AI Hackathon）。[2] - **プロジェクト公式サイトおよびリポジトリ**（`flygate.kr`、GitHub README）：「NVIDIA Korea Agentic AI Hackathon 2026」（受賞グラフィックでは「NVIDIA Agentic AI Hackathon 2026」）。[4][5]

## FlyGateの2段階アーキテクチャとNVIDIA技術スタック

プロジェクトのアーキテクチャ仕様書（`ARCHITECTURE.md`、v3.0.0、2026年9月28日付）によると、FlyGateは**NVIDIA Agent Skills**パッケージングを使用し、**NVIDIA NemoClaw**、**OpenClaw**、および**OpenShell**デプロイメント環境内で`flygate` CLIを通じて2つのモジュールを統合している。[5][7] 言語生成を必要としない検査は決定論的ルールとSQLクエリで処理し、非自己回帰型の判定モデル（TypeSafe AI製**Jev**）が定型質問に対する確率を単一パスで返し、**NVIDIA Nemotron**言語モデルが評価メモの作成、韓国内向け報告様式の構造化、および安全性チェックを担当する。[5][7]

- **ステップ1：FlyDiscovery（市販前）**：承認済みPARP1阻害薬である**ニラパリブ（niraparib）**をデモンストレーション症例として使用し、**NVIDIA BioNeMo NIM**モデル群を順次呼び出す。具体的には、**MSA-Search**（多重配列アライメント）、**OpenFold3**（タンパク質・リガンド構造予測）、**DiffDock**（結合ポーズのドッキング）、および**Boltz-2**（結合親和性予測）を実行した後、**NVIDIA Nemotron 3 Super**を用いた3段階の検証レイヤー（critic）で判定チェックを行う。[5][7]
- **ステップ2：FlyVigilance（市販後）**：米国食品医薬品局（FDA）の有害事象報告システム（**FAERS**、プロジェクトのデータウェアハウス対象範囲：**2012年第4四半期〜2026年第2四半期**、55四半期、重複除外後17,585,242症例）の有害事象報告を処理する。[5][6] ICHの最小報告4要素（報告者、患者、被疑薬、有害事象）をルールベースで確認し、openFDA経由でFDA承認医薬品の添付文書を参照（記載済み副作用の集計から禁忌セクションを除外）した上で、7項目の判定呼び出しを実行し、**欧州医薬品庁（EMA）の指定医療事象（Designated Medical Events: DME、MedDRA基本語62項目）**のセーフティネットを組み込んだ意思決定ポリシーを適用する。[7][8] 不均衡分析の統計量（**PRR**、**ROR**、**IC025**、およびEvans基準にROR025 > 1かつIC025 > 0を加えた3基準**SDR**閾値）はモデルが数値を改変できないようSQLで算出される。[7] レビュー優先度は単一のアルファベット等級のみではなく、枠組み警告（boxed warning）、報告バイアス、文献的裏付けなどのフラグを伴う**PVクラス**（添付文書記載状況 × SDR）として提示される。[7][8]
- **韓国語モードおよび検証レイヤー（critic layer）**：韓国内の報告様式（食品医薬品安全処［MFDS］告示第2023-057号）の構造化、韓国版因果関係評価アルゴリズムver 2.0、および韓国の15日報告ルールモード（因果関係を否定できない重篤な薬物有害反応に基づく）を含む。[7][8] **Nemotron 3 Super**（フォールバックとしてUltra 550Bおよび3.5 Lightning 30Bを使用）が作成したエスカレーション対象のSystem-2メモは、3段階の検証レイヤーを通過する。すなわち、（T1）エビデンスIDの存在確認、（T2）数値オラクル検証（元データに対する許容誤差±1.1%）、および（T3）13項目の過剰解釈防止ルールと**Nemotron Safety Guard 8B v3**および**Nemotron 3.5 Content Safety**（カスタムPVポリシー）を組み合わせた主張単位の検査である。[5][6][7]
- **コネクトーム可視化**：ダッシュボードにはショウジョウバエのコネクトームビューである**MaleCNS v1.0**（49,244ニューロン、CC-BY 4.0）が含まれているが、これはエージェントのルーティングトポロジーを可視化する目的のみに使用されており、臨床的エビデンスではない。[4][5][7]

## FlyGateの自己報告による評価結果と測定条件

`flygate.kr`および`EVALUATION.md`（2026年9月28日付）で公開されているすべての性能数値は、リポジトリ内のスクリプトによって算出された**プロジェクトの自己評価**であり、独立した第三者機関によるベンチマーク監査は確認されていない。[4][5][6] プロジェクト資料によると、測定は以下の条件下で実施された。[4][5][6]

| 評価領域（プロジェクト資料） | 評価条件 | 報告された結果 |
| --- | --- | --- |
| 市販後トリアージ（FlyVigilance） | FAERS 2026年第2四半期の実症例440件（重篤250件、非重篤190件）、**転帰コードをマスク処理**、同一判定モデルへの単一質問との比較 | 重篤症例250件中247件がレビューに到達（比較対象は234/250件、McNemar検定 p = 0.0044）、人間の優先確認キューが302件から138件に減少（p = 3.6e-48）、非重篤症例のエスカレーションが68件から3件に減少 [6][8] |
| 反射的判定（Reflex judgment）のレイテンシ | 7項目判定（TypeSafe AI Jev）とNemotron 3.5 Lightning自己回帰生成の比較（27症例）、ダッシュボードではn=440の中央値も報告 | 中央値296 ms 対 2,286 ms（27症例）、ダッシュボード記載の中央値は295.7 ms（n=440） [4][6] |
| 公開リファレンスセット（知識ベースモード） | OMOP（評価可能ペア387組）およびEU-ADR（93組）、薬物名・反応名を可視化 | AUC 0.960（OMOP）および0.983（EU-ADR）、最良の統計指標はそれぞれ0.815および0.919 [6] |
| 前向きSDR検証（Harpaz） | 2013年以前の旧AERS報告（2004年第1四半期〜2012年第3四半期、陽性57組、陰性70組） | 3基準SDRにより添付文書改訂57組中21組を検出、誤警報は70組中1組（陽性的中率［PPV］0.95） [6] |
| 過剰解釈検証レイヤーのインジェクション試験 | 意図的に埋め込んだ虚偽の主張と妥当な対照主張を含む重篤実症例8件 | 虚偽の主張31件中31件を棄却、妥当な対照主張6件中6件が通過（検証を通過したメモ8件中6件由来） [6] |
| PVポリシーガードレイヤー単体評価 | 手書き文50文（ポリシー調整に未使用）、Safety Guard 8B v3とContent Safety + PVポリシーの比較 | 正解率が0.58から0.84に向上、注入された主張ではPRRの因果関係誤認7/7件および捏造された発現率8/8件を検出（妥当な対照主張6件中1件で偽陽性） [6] |
| 文献読解・リランキング | PubMed論文598報（MEDLINE索引との比較）、Nemotronリランカー向けに30ペア計575報 | 研究デザイン一致率92.0%、上位6報における関連論文割合が0.650から0.850に向上 [6] |
| 市販前予測（FlyDiscovery） | PARP1 PDB `4R6E` A鎖 + ニラパリブ（CA原子350個）、ChEMBL化合物39種 | OpenFold3 CA RMSD 1.0 Å、DiffDock再ドッキング 0.71 Å、Boltz-2 スピアマン相関係数 0.767 [4][5] |

プロジェクト資料では精度が低かったパイロット試験の結果も報告されている。**SIDER 4.1**パイロット（31薬剤、64,796ペア、2015年添付文書データ）では、Evans基準の感度は**0.304**にとどまり（記載済みペアの半数以上がSDRを発動せず）、**Open Targets 26.09**パイロット（マッピング済み17,472ペア）では、標的・疾患関連スコアのAUCは**0.559**で、全行の68.4%がスコア0となった。[6]

## FlyGateのセットアップ、薬剤師レビュー記録、および明記された制限事項

FlyGateのソースコードは`github.com/Team-FlyGate/Project-FlyGate`にて**Apache-2.0**ライセンスの下で配布されている。[5] プロジェクト資料では、セットアップ要件としてmacOS、Linux、またはWindows WSL、Python 3.10以上、および**NVIDIA APIキー**（TypeSafeキーは任意）が挙げられている。[5] インストール手順は`./scripts/install_flygate.sh`経由として文書化されており、対話型およびスクリプト実行可能な`flygate` CLI（`discover`、`signals`、`grade`、`triage`、`critic`、`kr-causality`、`watch`）が提供される。[5] OpenShellのサンドボックスポリシー（`agent/policy/flygate.yaml`）内では、外部への通信はデフォルトで拒否（deny-by-default）に設定されており、電子メール、メッセージング、規制当局のポータル、またはGitHubへ外部報告を送信する経路は許可されておらず、エージェントは非rootの`sandbox`ユーザーとして実行される。[5][7]

`PHARMACIST_REVIEW.md`（2026年9月28日付）によると、本プロジェクトには現役薬剤師による15項目のレビュー事項が反映されている。これには、枠組み警告（boxed warning）の重篤度とエビデンスの確実性の分離、記載済み副作用の集計からの禁忌セクションの除外、62項目のEMA DMEセーフティネットの追加、報告バイアスのフラグ付け（例として、FAERSにおける2012年第4四半期〜2026年第2四半期のイソトレチノインと炎症性腸疾患に関する報告の94.9%が弁護士からの報告であった点の指摘）、および転帰コードをマスクした状態でのトリアージ測定が含まれる。[8]

`flygate.kr`およびプロジェクトドキュメントの双方において、運用上の明確な制限事項が明記されている。[4][5][7][8] - **保存データの再生でありリアルタイム監視ではない**：Webダッシュボードは保存済みの評価結果を再生するものであり、リアルタイムの患者モニタリングシステムでは**ない**。[4] - **臨床的・規制上の権限を持たない**：FlyGateは研究および意思決定支援ツールであり、**臨床診断や規制当局の判断を代替しない**。[4] - **人間による最終判断**：外部への自動報告送信経路は存在せず、最終的な報告および因果関係の判断は人間が行う。[4][5][7] - **韓国内の添付文書は未統合**：公開ポータルが自動クローリングを遮断しているため、韓国食品医薬品安全処（MFDS）の医薬品添付文書は自動照会に未対応であり、国内添付文書のステータスは未確認（unverified）と表示される。[8]

## よくある質問

### FlyGateとは何ですか？また、FlyDiscoveryとFlyVigilanceの違いは何ですか？

FlyGateは、NVIDIAのツール群を基盤として構築されたApache-2.0ライセンスのオープンソースAIエージェントワークフローです。FlyDiscoveryはBioNeMo NIMモデルを用いた市販前の標的構造予測、ドッキング、および結合親和性評価（ニラパリブとPARP1で実証）を対象とし、FlyVigilanceは市販後の米国FDA FAERS有害事象トリアージ、添付文書照会、不均衡分析統計、文献読解、および主張の検証を対象としています。 [5][7]

### FlyGateを臨床診断、患者モニタリング、または規制当局への報告提出に使用できますか？

いいえ、使用できません。FlyGate公式サイトでは、ダッシュボードは保存された評価結果を再生するものであってリアルタイムの患者モニタリングを行うものではなく、FlyGateは臨床診断や規制上の決定を代替しない研究・意思決定支援ツールであると明記されています。外部への自動提出経路は存在せず、最終的な報告や因果関係の判断は人間が行います。 [4][5][7]

### FlyGateが報告している精度やトリアージの評価指標は第三者によって検証されていますか？

2026年12月23日時点で、独立した第三者機関による検証は確認されていません。FAERSの重篤症例250件中247件がレビューに到達した結果（全440件、転帰コードマスク処理済み）、人間の優先確認件数が302件から138件に減少した結果、OMOP/EU-ADRのAUC 0.960/0.983、OpenFold3のRMSD 1.0 Å、Boltz-2のスピアマン相関係数0.767、および虚偽の主張31件中31件の棄却といった数値は、すべてFlyGateのリポジトリおよびウェブサイトで報告されたプロジェクト自身の自己評価です。 [4][6]

### FlyGateは2026年11月にどのような賞を受賞しましたか？また、イベント名が異なるのはなぜですか？

Team FlyGateは、AI Day Seoulの期間中である2026年11月10日にソウルのCOEXで決勝が開催されたNVIDIAとFastcampus共催のハッカソンで優勝し、NVIDIA DGX Sparkシステムを受賞しました。イベント名については、NVIDIA公式ブログとBlockchain.Newsが「Hangul Day hackathon」、Digital Insightが「Agentic AI 해커톤」（Agentic AI Hackathon）、FlyGate自身の資料が「NVIDIA Korea Agentic AI Hackathon 2026」とそれぞれ異なる名称を使用しています。 [1][2][3][4][5]

### flygate.krにあるショウジョウバエのコネクトーム画面は何を表していますか？

MaleCNS v1.0ショウジョウバエコネクトームビュー（49,244ニューロン、CC-BY 4.0）は、反射（reflex）、熟慮（deliberation）、検証（critic）の各段階にわたるエージェントのルーティングトポロジーを可視化する目的のみに使用されています。プロジェクトドキュメントでは、これは構造を示す視覚化ツールであり臨床的エビデンスではないと明記されています。 [4][5][7]

## 引用できる文

- FlyGate（Project-FlyGate）は、市販前の結合予測（FlyDiscovery）と市販後の有害事象レビュー（FlyVigilance）を連結するApache-2.0ライセンスのオープンソースAIエージェントワークフローである。 [4][5]
- NVIDIA公式ブログ（ページ記載日：2026年11月15日）およびDigital Insight（2026年11月11日付）によると、Team FlyGateはAI Day Seoul 2026で開催されたFastcampus・NVIDIA共催ハッカソン（決勝：11月10日）で優勝し、NVIDIA DGX Sparkシステムを受賞した。 [1][2]
- イベントの名称は情報源によって異なり、NVIDIA公式ブログとBlockchain.Newsは「Hangul Day hackathon」、Digital Insightは「Agentic AI 해커톤」、FlyGateの資料は「NVIDIA Korea Agentic AI Hackathon 2026」を使用している。 [1][2][3][4][5]
- Digital Insightによると、Team FlyGateは創薬・医療AI研究者と現役薬剤師で構成されている。 [2]
- 転帰コードをマスクしたFAERS 2026年第2四半期の実症例440件に対するプロジェクトの自己評価によると、同一判定モデルへの単一質問と比較して、重篤症例250件中247件がレビューに到達し、人間の優先確認割り当てが302件から138件に減少した。 [4][6]
- プロジェクト資料によると、OpenFold3によるPARP1（4R6E）のCA RMSDは1.0 Å、ChEMBL化合物39種にわたるBoltz-2のスピアマン相関係数は0.767、OMOP/EU-ADRの知識モードAUCは0.960/0.983と測定され、意図的に埋め込まれた虚偽の主張31件中31件が棄却された（妥当な対照主張は6件中6件が通過）。 [4][5][6]
- FlyGateの公式サイトは、ダッシュボードがリアルタイムの患者モニタリングではなく保存された評価結果を再生するものであり、臨床診断や規制上の決定を代替しないことを明記している。 [4]
- プロジェクトドキュメントによると、flygate CLIの実行にはmacOS、Linux、またはWindows WSL、Python 3.10以上、およびNVIDIA APIキーが必要であり、外部への自動報告提出経路は備えていない。 [5][7]

## 年表

- 2026-09-28: Project-FlyGateが評価レポート（EVALUATION.md）、アーキテクチャ仕様書（v3.0.0）、および15項目のレビュー事項を網羅した薬剤師レビュー記録の日付を記録。 [6][7][8]
- 2026-11-10: NVIDIA AI Day Seoul 2026の期間中、ソウルのCOEXにてFastcampusとNVIDIA共催のハッカソン決勝が開催され、Team FlyGateが1位を獲得。 [2]
- 2026-11-11: Digital InsightがFastcampus・NVIDIA共催「Agentic AI 해커톤」でのFlyGateの優勝を報道。 [2]
- 2026-11-15: NVIDIA公式ブログの総括記事が、FlyGateの「Hangul Day hackathon」優勝とNVIDIA DGX Sparkシステムの受賞を報告（続いて11月16日にBlockchain.Newsも報道）。 [1][3]

## 出典

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. 公開 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (閲覧 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). 公開 2026-11-11. https://ditoday.com/?p=157227 (閲覧 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. 公開 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (閲覧 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (閲覧 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (閲覧 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. 公開 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (閲覧 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. 公開 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (閲覧 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. 公開 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (閲覧 2026-12-23; tier 3: official site)

## このページを引用する

Mimirwiki. "FlyGate." 版 4286aba6, 2026-12-23. https://mimirwiki.com/ja/wiki/flygate
---

Canonical page: [https://mimirwiki.com/ja/wiki/flygate](https://mimirwiki.com/ja/wiki/flygate)
