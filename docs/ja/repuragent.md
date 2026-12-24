---
title: "RepurAgent"
subtitle: "計算機ドラッグリパーパシング研究のための人間監督型マルチエージェントAIシステム"
canonical_url: https://mimirwiki.com/ja/wiki/repuragent
language: ja
page_class: entity
revision_sha256: d5f96361aba93e3c0deecb97ed9dd7d9ed673d927259dc07b102412ae51eacb3
date_modified: 2026-12-23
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

> RepurAgentは、ウプサラ大学およびREMEDi4ALLの共同研究者らがドラッグリパーパシング研究のために開発した、オープンソースのヒューマン・イン・ザ・ループ（人間参加型）マルチエージェントAIフレームワークである。bioRxivプレプリント（最新のバージョン2は2026年8月13日公開）に記載されており、Nature誌への掲載は確認されていない。報告されている白血病、COVID-19、希少疾患に関する結果は、研究者によって報告された計算機的および後ろ向き評価であり、臨床治療として確立されたものではない。

RepurAgent（ソースリポジトリ内ではRepuragentとも表記）は、仮説生成から実験解析に至る計算機ドラッグリパーパシング（既存薬再開発）研究を支援するために設計された、階層型の人間監督型マルチエージェントAIシステムである。ウプサラ大学（Uppsala University）の薬学バイオインフォマティクス研究グループ（Pharmaceutical Bioinformatics Research Group）および欧州連合（EU）資金提供のREMEDi4ALLコンソーシアムに参加する欧州の共同研究機関によって開発されたこのシステムは、プランニングエージェントとスーパーバイザーエージェントに加え、調査（リサーチ）、予測、データ解析、レポート作成を担う4つの専門サブエージェントを組み合わせている。2026年12月23日時点で、本プロジェクトはbioRxivプレプリント（バージョン1は2026年4月22日公開、バージョン2は2026年8月13日公開）に記載されており、査読付き学術誌への掲載は確認されていない。ローカルのシングルユーザー向けコードベースはMITライセンスの下でGit…

**別名:** Repuragent, ドラッグリパーパシング・エージェンティックシステム, 레퍼에이전트

## 主要な事実

- **プレプリントDOI:** 10.64898/2026.04.20.719538 (bioRxiv v1 & v2) [1]
- **最新プレプリント版:** v2（2026-08-13公開） [1]
- **ローカルリポジトリのライセンス:** MITライセンス (pharmbio/repuragent) [5]
- **Webリポジトリのライセンス:** ライセンスファイルなし (pharmbio/repuragent-web) (時点 2026-12-23) [6]

## ファクトシート

- **開発者:** 薬学バイオインフォマティクス研究グループ（ウプサラ大学）およびREMEDi4ALL共同研究者 [2]
- **プレプリント状況:** bioRxivプレプリント（v1: 2026-04-22、v2: 2026-08-13）。査読付き論文の掲載は未確認 [1]
- **責任著者:** Ola Spjuth（ウプサラ大学） [2]
- **アーキテクチャ:** プランニング、スーパーバイザー、および4つのサブエージェント（リサーチ、予測、データ、レポート） [1]
- **ローカルコードベースのライセンス:** MITライセンス (Copyright 2026 pharmb.io) [5]
- **Webコードベースのライセンス:** 検出されず [6]
- **コンソーシアム背景:** REMEDi4ALL（Horizon Europe助成金 101057442） [1]
- **ホスト基盤:** SciLifeLab Serve（手動によるアカウント承認が必要） [4]

## RepurAgentの概要と研究背景

RepurAgentは、ウプサラ大学の薬学生物科学科（Department of Pharmaceutical Biosciences）およびサイエンス・フォー・ライフ研究所（Science for Life Laboratory、略称SciLifeLab）を中心とし、カロリンスカ研究所（Karolinska Institutet）、スウェーデン化学生物学コンソーシアム（Chemical Biology Consortium Sweden）、フラウンホーファーITMP（Fraunhofer ITMP）、ヘルシンキ大学（FIMM）、ゲッティンゲン大学医療センター（University Medical Centre Göttingen）、およびPixl Bio ABの共同研究者が参加する多施設研究チームによって開発された。[1][2] SciLifeLabは、カロリンスカ研究所、スウェーデン王立工科大学（KTH Royal Institute of Technology）、ストックホルム大学、ウプサラ大学によって2010年に設立されたスウェーデンの国立ライフサイエンス研究インフラである。[8] 本プロジェクトは、Horizon Europe助成金101057442の支援を受けるEU資金提供のドラッグリパーパシング・プラットフォーム「REMEDi4ALL」内で開発されたツール、データ、および標準作業手順書（SOP）を基盤としている。[1][7]

両バージョンのbioRxivプレプリントにおける利益相反申告では、著者2名（Jordi Carreras PuigvertおよびOla Spjuth）がPixl Bio ABの株式保有を申告している。[1][2] プロジェクトのドキュメントでは、RepurAgentは人間の科学者を代替したり自律的な創薬モデルとして機能したりするのではなく、ヒューマン・イン・ザ・ループ（人間参加型）の監督下で多段階の計算ワークフローを統括するよう設計された概念実証（PoC）フレームワークであると説明されている。[1][4]

## RepurAgentのマルチエージェント・アーキテクチャとバージョン2の更新

bioRxivプレプリントおよびGitHubリポジトリのREADMEによると、RepurAgentはプランニングエージェント、スーパーバイザーエージェント、および4つの専門サブエージェントから構成される階層型マルチエージェント設計を採用している。[1][4]

| コンポーネント | 文書化された役割 |
| --- | --- |
| プランニングエージェント (Planning agent) | SOP、文献、および過去のエピソードを用いてリクエストを実行可能なワークフローに分解する |
| スーパーバイザーエージェント (Supervisor agent) | ステップごとの指示書を作成し、サブエージェントへタスクを委任し、出力を検証し、`plan.md`を追跡する |
| リサーチエージェント (Research agent) | 文献検索、SOP検索、疾患IDの解決、および知識グラフマイニング（OpenTargets、ChEMBL、UniProt、Reactome、KEGG、GWAS）を実行する |
| 予測エージェント (Prediction agent) | 事前学習済みのCPSign ADMETモデル（CYP阻害、hERG、Ames試験、P-gp、PAMPA、BBB、溶解度、脂溶性）を実行する |
| データエージェント (Data agent) | アップロードされた表の検査、候補のスコアリングと順位付け、統計解析、および図のプロットを行う |
| レポートエージェント (Report agent) | 実行出力をエビデンスと紐付けられた最終サマリーにまとめる |

READMEによると、バージョン2ではファイルベースの計画追跡（`plan.md`）、永続的なUIタスクモニター、スーパーバイザーとサブエージェント間のコンテキスト分離、ならびに11件のREMEDi4ALL SOP文書（従来の4件から拡充）を対象にBM25と密ベクトルParentDocument検索を組み合わせたアンサンブルSOPリトリーバーが導入された。[4] エピソード記憶はユーザーが明示的に「Remember this plan（この計画を記憶する）」を選択した場合にのみ成功した計画を保存し、会話状態はSQLiteにチェックポイント保存される。[4] ホスト型のマルチユーザーWebインスタンスはSciLifeLab Serve上で稼働しており手動でのアカウント承認を必要とする一方、ローカルのシングルユーザー向けアプリケーションは、OpenAI APIキーとJava実行環境（CPSign用）を用いてDockerまたはPython 3.12以上で動作する。[4]

## RepurAgentの研究者報告によるケーススタディ（プレプリント版1および版2）

両バージョンのbioRxivプレプリントでは3つの疾患シナリオにわたる評価が報告されており、バージョン1（2026年4月22日公開）とバージョン2（2026年8月13日公開）の間で主張の修正および指標の更新が行われている。[1][2] 以下の数値はいずれもプレプリントにおいて研究者が報告した計算機的評価、後ろ向き評価、または専門家評価の結果であり、臨床的有効性が確認されたものや承認された治療法ではない。[1][2]

- **急性骨髄性白血病（Acute Myeloid Leukemia, AML）:** バージョン1（ウプサラ大学研究グループの出版物ページにもミラー掲載）では、Google Co-Scientistが特定した疾患関連パスウェイの最大97%を60分以内に再現したと研究者が報告した。[2][3] バージョン2では要旨からこの記述が置き換えられ、盲検化された専門家評価において、標準的なLLMベースラインよりも新規性が高くメカニズム的に信頼性のある候補をRepurAgentが生成したとの記述に変更された。[1]
- **COVID-19抗ウイルス薬スクリーニング（後ろ向き研究）:** 研究者は、事前定義された閾値なしで化合物の優先順位付けを行い、手動レビューで見落とされた交絡因子を検出する適応的な実験連携を報告しており、AUC-ROCはバージョン1で最大0.98、バージョン2で最大0.99と報告されている。[1][2]
- **複数のスルファターゼ欠損症（Multiple Sulfatase Deficiency, MSD）:** 5,000化合物のセットから信頼度の高い候補としてバージョン1では82件、バージョン2では81件を優先順位付けしたと報告されており、領域の専門家によって裏付けられたと記述されている。[1][2]

バージョン2の改訂脚注において、著者らは主張の範囲を明示的に限定し、エンドツーエンドの自律的発見を示唆する表現を削除するとともに、いくつかの評価エンドポイントは臨床応用への橋渡し（トランスレーション）の証明ではなく代替指標（プロキシ）として機能するものであることを明確にした。[1]

## RepurAgentの出版状況、ライセンス、および未確認事項

2026年12月23日時点で、直接アクセスにより確認されたRepurAgentの主要な科学的記録はbioRxivプレプリント `10.64898/2026.04.20.719538`（バージョン1は2026年4月22日公開、バージョン2は2026年8月13日公開）であり、bioRxiv上ではCC-BY 4.0 国際ライセンスの下で公開されている。[1][2] 2026年12月23日の情報源確認においては査読付きのNature誌掲載論文やNatureのDOIは確認されなかったため、本項目はbioRxivプレプリントおよびリポジトリの記録のみに依拠している。[1][2][3]

GitHubリポジトリを直接調査したところ、2026年12月23日時点でライセンス形態に相違が見られる。ローカルのシングルユーザー向けリポジトリ `pharmbio/repuragent` には **MITライセンス**（`Copyright (c) 2026 pharmb.io`）を適用する `LICENSE` ファイルが含まれているのに対し、付属のWebリポジトリ `pharmbio/repuragent-web` には `LICENSE` ファイルが含まれていない。[4][5][6] 独立した第三者によるベンチマークの再現、優先順位付けされた候補化合物の前向きウェットラボ検証や臨床検証、および査読状況については、調査した情報源において未確認のままである。[1][2]

## よくある質問

### RepurAgentはNature誌に掲載されましたか？

2026年12月23日に確認された情報源では、査読付きのNature誌への掲載やNatureのDOIは確認されていません。検証済みの科学的記録は、bioRxivプレプリント 10.64898/2026.04.20.719538（バージョン1は2026年4月22日公開、バージョン2は2026年8月13日公開）のみで構成されています。 [1][2][3]

### RepurAgentのAML、COVID-19、またはMSDに関する知見は臨床治療を証明するものですか？

いいえ。急性骨髄性白血病（AML）、COVID-19の後ろ向きスクリーニング、および複数のスルファターゼ欠損症（MSD）に関して報告された結果は、著者らが報告した計算機的評価、後ろ向き評価、または専門家の裏付けを伴うプレプリント上の評価であり、臨床試験や確立された医療処置ではありません。 [1][2]

### GitHub上のRepurAgentにはどのソフトウェアライセンスが適用されていますか？

ローカルのシングルユーザー向けリポジトリ pharmbio/repuragent はMITライセンス（Copyright 2026 pharmb.io）の下で配布されています。2026年12月23日時点で、付属のWebリポジトリ pharmbio/repuragent-web にはライセンスファイルが含まれていません。 [5][6]

### bioRxivのバージョン1とバージョン2にはどのような違いがありますか？

バージョン2（2026年8月13日公開）では、自律的発見に関する主張が限定され、一部のエンドポイントが代替指標（プロキシ）であることが明確化されたほか、非エージェンティックなベースラインおよびAMLに対する盲検化専門家評価が追加されました。また、報告数値がCOVID-19のAUC-ROCで最大0.98から0.99へ、MSDの優先候補数で82件から81件へと更新されました。 [1][2]

## 引用できる文

- RepurAgentはbioRxivプレプリント 10.64898/2026.04.20.719538（v1は2026年4月22日公開、v2は2026年8月13日公開）に記載されており、2026年12月23日時点で査読付きNature誌への掲載は確認されていない。 [1][2]
- RepurAgentは、ヒューマン・イン・ザ・ループ（人間参加型）の監督下で、プランニングエージェント、スーパーバイザーエージェント、および4つの専門サブエージェント（リサーチ、予測、データ、レポート）を使用する。 [1][4]
- 2026年12月23日時点で、ローカルリポジトリ pharmbio/repuragent はMITライセンスの下で提供されている一方、pharmbio/repuragent-web にはライセンスファイルが存在しない。 [5][6]
- RepurAgentは、EU資金提供のREMEDi4ALLコンソーシアム（Horizon Europe助成金 101057442）のデータ、ツール、および11件の標準作業手順書（SOP）を活用している。 [1][4][7]
- bioRxivのv2プレプリントにおいて、研究者らはCOVID-19の後ろ向きスクリーニングで最大0.99のAUC-ROC、および5,000化合物中81件のMSD優先候補を報告した（v1ではそれぞれ0.98および82件）。 [1][2]
- 報告されたすべての疾患ケーススタディの結果は、著者報告によるプレプリント上の評価であり、確立された臨床治療ではない。 [1][2]

## 年表

- 2026-04-22: bioRxivプレプリントのバージョン1（10.64898/2026.04.20.719538v1）が公開される。 [2]
- 2026-08-13: 主張の限定と検証指標の改訂を含むbioRxivプレプリントのバージョン2（10.64898/2026.04.20.719538v2）が公開される。 [1]

## 出典

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. 公開 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (閲覧 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. 公開 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (閲覧 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). 公開 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (閲覧 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (閲覧 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (閲覧 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (閲覧 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (閲覧 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (閲覧 2026-12-23; tier 2: academic or news)

## このページを引用する

Mimirwiki. "RepurAgent." 版 d5f96361, 2026-12-23. https://mimirwiki.com/ja/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/ja/wiki/repuragent](https://mimirwiki.com/ja/wiki/repuragent)
