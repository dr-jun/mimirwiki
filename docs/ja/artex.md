---
title: "ARTEX"
subtitle: "攻撃に転用された、オープンソースのGo製マルチエージェントAI侵入テストフレームワーク"
canonical_url: https://mimirwiki.com/ja/wiki/artex
language: ja
page_class: entity
revision_sha256: 355fdbbf8eedcf836fc4f8203b72fa33d0f065a0736ad6e12ff98c7a79b5b830
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/artex.md
  txt: https://mimirwiki.com/ja/wiki/artex.txt
  json: https://mimirwiki.com/ja/wiki/artex.json
  jsonld: https://mimirwiki.com/ja/wiki/artex.jsonld
translations:
  en: https://mimirwiki.com/wiki/artex
  ko: https://mimirwiki.com/ko/wiki/artex
  zh: https://mimirwiki.com/zh/wiki/artex
  es: https://mimirwiki.com/es/wiki/artex
  de: https://mimirwiki.com/de/wiki/artex
  fr: https://mimirwiki.com/fr/wiki/artex
  pt: https://mimirwiki.com/pt/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  it: https://mimirwiki.com/it/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/ja/wiki/artex](https://mimirwiki.com/ja/wiki/artex)

# ARTEX

> 開発者「Autumn-27」が2026年7月に認可されたセキュリティテスト用としてGitHubに公開し、2026年10月に削除したARTEXは、フォーク、アーカイブ、商用派生版（ARTEX PRO）を通じて存続している。FBI IC3の注意喚起（2026年11月13日および12月5日）は、攻撃者が偵察から特権アクセス取得までを3時間未満で連鎖させうると警告し、1,600件を超える公開コンソールを確認したとしている。CrowdStrikeは、2026年7月から11月にかけてAI支援型侵入が91倍に増加したと報告した。

ARTEXは、Goで書かれた自律型のマルチエージェント侵入テスト（ペネトレーションテスト）フレームワークであり、大規模言語モデル（LLM）を接続して、自然言語による目標を多段階のサイバー作戦へ変換する。2026年7月にGitHubで公開され、2026年10月に削除されたが、フォークや商用版（ARTEX PRO）を通じて攻撃目的に広く転用されている。

**別名:** ARTEX PRO, 아르텍스

## 主要な事実

- **言語 / アーキテクチャ:** Go製。LLM駆動のマルチエージェント基盤 [1]
- **GitHubの経緯:** 2026年7月に「Autumn-27」名義で公開。2026年10月に削除 [1]
- **攻撃速度（FBI）:** 特権アクセス取得まで3時間未満 [1]
- **公開コンソール（2026年11月初旬）:** 1,600件を超える公開インスタンス [1]
- **AI侵入の急増:** 2026年7月から11月にかけて91倍（CrowdStrike） [4]

## ファクトシート

- **名称:** ARTEX [1]
- **種類:** 自律型マルチエージェント侵入テストフレームワーク [1]
- **言語:** Go [1]
- **元の作者の別名:** Autumn-27（GitHub、2026年7月） [1]
- **元のリポジトリ削除:** 2026年10月（フォークおよびARTEX PROは存続） [1]
- **GitHubスター数のピーク:** 推定1,500〜2,000（10週間で） [1]
- **FBIの注意喚起:** FLASH-20261113-001、I-120526-PSA [2]
- **侵害指標バンドル:** I-120326-PSA_stix_bundle.json [3]

## ARTEXの起源、アーキテクチャ、削除

**FBI FLASH-20261113-001**（2026年11月13日）によれば、**ARTEX**は大規模言語モデル（LLM）により駆動される、**Go製**でオープンソースのマルチエージェント侵入テスト基盤であり、高レベルの戦術目標を、機械的な速度で多段階のネットワーク偵察、侵入、データ窃取へと変換する。[1] 2026年7月に開発者**「Autumn-27」**がGitHubで公開したもので、認可された範囲内でのテスト用とされていた。10週間で推定**1,500〜2,000スター**に達した後、2026年10月に削除された。[1]

元のリポジトリは削除されたものの、FBIは、ARTEXがコミュニティのフォーク、地域化された派生版、アーカイブされたコピー、商用版（**ARTEX PRO**）を通じて流通し続けていると述べている。[1]

## 悪用の実態とCrowdStrikeのAI侵入指標

少なくとも**2026年8月**以降、悪意ある攻撃者はARTEXを、金融サービス、政府、技術、防衛、半導体、エネルギー、医療、製造、通信、法務の各分野で使用している。これは[Akira](https://mimirwiki.com/ja/wiki/akira-ransomware)などの従来型ランサムウェア集団とは区別される。[1][4] FBIとCrowdStrikeは次のように報告している。

| 指標 | 報告された数値 | 出典 |
| --- | --- | --- |
| 標的設定から特権アクセス取得まで | 一部の侵入では**3時間未満** | FBI FLASH-20261113-001 [1] |
| 公開されているARTEXコンソール | **1,600件超**（2026年11月初旬） | FBI FLASH-20261113-001 [1] |
| AI支援型侵入の増加 | **91倍**（2026年7月から11月） | CrowdStrike（2026年12月9日）[4] |
| フォローアップの勧告およびIOC | PSA `I-120526-PSA` と STIX JSONバンドル | FBI IC3（2026年12月）[2][3] |

CrowdStrikeは2026年12月9日、別途、**VAPOR PANDA**を含むスパイ活動型の攻撃者が世界規模でARTEXキャンペーンを継続しているほか、金銭目的のサイバー犯罪者も関与していると警告した。[4]

## FBI IC3の勧告と防御用の侵害指標

FBI IC3は、**FLASH-20261113-001**（2026年11月13日）に続き、**2026年12月5日**に**I-120526-PSA**を発出した。ARTEXおよびその他のエージェント型フレームワークを用いた自動化侵入について、战術・技術・手順（TTP）と侵害指標（IOC）を更新している。[1][2][6] 防御者は付属の機械可読STIX JSONバンドル（`I-120326-PSA_stix_bundle.json`）を取り込むことができる。また、CrowdStrikeの2026年12月18日の投稿は、AI駆動型の脅威を調査するためのFalcon GuardianおよびMCPベースのワークフローについて解説している。[3][5]

## ARTEXに関する未確認事項

2026年12月21日時点で、世界中の非公開フォークの総数および商用展開数、観測されたすべての攻撃者の完全な帰属特定、標的組織全体の総被害額は、引用された政府機関およびセキュリティベンダーの報告書において未確認のままである。[1][2][4]

## よくある質問

### ARTEXとは何ですか？

ARTEXは、Go製でLLM駆動のマルチエージェント侵入テストフレームワークです。2026年7月にGitHubで認可済みテスト用として公開されましたが、後に偵察からデータ窃取までの一連のサイバー侵入を自動化する目的で転用されました。 [1]

### GitHubのリポジトリが削除された後も、ARTEXが活動し続けているのはなぜですか？

開発者「Autumn-27」は2026年10月に元のリポジトリを削除しましたが、FBIによれば、コミュニティのフォーク、アーカイブされたコピー、地域ごとに変更された版、ARTEX PROと呼ばれる商用版を通じて存続しています。 [1]

### ARTEX関連の侵入はどれほど速く、どの程度広がっていますか？

FBI FLASH-20261113-001は、一部の侵入では標的設定から特権アクセス取得までが3時間未満だったと報告し、2026年11月初旬には1,600件を超える公開コンソールを確認したとしています。CrowdStrikeは、2026年7月から11月にかけてAI支援型侵入が91倍に増加したと報告しました。 [1][4]

### 防御側は公式の侵害指標をどこで入手できますか？

FBI IC3は、FLASH-20261113-001（2026年11月13日）、PSA I-120526-PSA（2026年12月5日）、およびSTIXバンドル I-120326-PSA_stix_bundle.json で指標と指針を公表しています。 [1][2][3]

## 引用できる文

- ARTEXは、Goで書かれたLLM駆動の自律型マルチエージェント侵入テスト基盤である。 [1]
- 2026年7月に「Autumn-27」が公開し（推定1,500〜2,000スターに到達）、元のリポジトリは2026年10月に削除されたが、フォークおよびARTEX PROは存続している。 [1]
- FBI FLASH-20261113-001は、一部の侵入が3時間未満で特権アクセスに到達したこと、および2026年11月初旬に1,600件を超える公開コンソールを確認したことを指摘している。 [1]
- 2026年12月5日、FBI IC3はフォローアップの勧告I-120526-PSAと、STIX JSON形式の侵害指標バンドルを公表した。 [2][3]
- CrowdStrikeは2026年12月9日、2026年7月から11月にかけてAI支援型侵入が91倍に増加したと報告し、VAPOR PANDAによるARTEXキャンペーンに言及した。 [4]
- 2026年12月21日時点で、非公開フォークの総数、完全な帰属特定、被害組織の金銭的損失は未確認のままである。 [1][4]

## 年表

- 2026-07: 開発者「Autumn-27」がARTEXをGitHubで公開する。 [1]
- 2026-08: 悪意あるサイバー攻撃者が、世界各分野でARTEXの使用を開始する。 [1][4]
- 2026-10: 元のARTEX GitHubリポジトリが削除されるが、フォークおよびARTEX PROは存続する。 [1]
- 2026-11-13: FBIが、ARTEXによる侵入と1,600件超の公開コンソールに警告するFLASH-20261113-001を公表する。 [1]
- 2026-12-05: FBI IC3が、更新されたTTPとIOCを含むフォローアップの勧告I-120526-PSAを発出する。 [2][3]
- 2026-12-09: CrowdStrikeが、2026年7月から11月にかけてAI支援型侵入が91倍に急増したと報告する。 [4]

## 出典

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). 公開 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (閲覧 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). 公開 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (閲覧 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (閲覧 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. 公開 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (閲覧 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. 公開 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (閲覧 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (閲覧 2026-12-21; tier 1: government or public registry)

## このページを引用する

Mimirwiki. "ARTEX." 版 355fdbbf, 2026-12-21. https://mimirwiki.com/ja/wiki/artex
---

Canonical page: [https://mimirwiki.com/ja/wiki/artex](https://mimirwiki.com/ja/wiki/artex)
