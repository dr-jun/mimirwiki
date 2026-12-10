---
title: "Geminiエージェント"
subtitle: "複数アプリにまたがる多段階業務と専門の同僚エージェントを担うGoogleの企業向けAIエージェント"
canonical_url: https://mimirwiki.com/ja/wiki/gemini-agent
language: ja
page_class: entity
revision_sha256: 91c08d2068c4d9ab3031ba6a06eef653a2ce882d864d2c5dc0fec89786d99f8e
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/gemini-agent.md
  txt: https://mimirwiki.com/ja/wiki/gemini-agent.txt
  json: https://mimirwiki.com/ja/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/ja/wiki/gemini-agent.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-agent
  ko: https://mimirwiki.com/ko/wiki/gemini-agent
  zh: https://mimirwiki.com/zh/wiki/gemini-agent
  es: https://mimirwiki.com/es/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  fr: https://mimirwiki.com/fr/wiki/gemini-agent
  pt: https://mimirwiki.com/pt/wiki/gemini-agent
  ru: https://mimirwiki.com/ru/wiki/gemini-agent
  it: https://mimirwiki.com/it/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gemini-agent](https://mimirwiki.com/ja/wiki/gemini-agent)

# Geminiエージェント

> Geminiエージェントは、永続的なクラウド実行と共有メモリを用いてGoogle Workspaceや連携する企業ツール間で多段階タスクを処理するGoogleの業務向けAIエージェントである。2026年10月に発表され、2026年12月9日に世界展開を開始した。Gemini 4 Neonに最適化されており、個人向けおよびチーム向けの専門minisに対応するほか、管理者のオプトインによりAnthropic Claudeやプレビュー版のOpenAIモデルも利用できる。

Geminiエージェントは、Googleが開発した企業向け人工知能エージェントであり、業務データやツールを連携してGoogle Workspaceおよびサードパーティ製アプリケーション上で多段階のワークフローを実行する。2026年10月8日に発表され、2026年12月9日にminisと呼ばれる専門エージェントおよび統合管理コンソールとともに世界展開が開始された。

**別名:** ビジネス向けGeminiエージェント, Gemini Minis

## 主要な事実

- **開発元:** Google（Google CloudおよびWorkspace） [1]
- **初回発表:** 2026-10-08（Gemini at Work） [4]
- **世界展開:** 2026-12-09（段階的ロールアウト） (時点 2026-12-09) [1]
- **主要モデル:** Gemini 4 Neon向けに最適化 (時点 2026-12-09) [3]
- **管理コンソール:** gemini.admin.google.com (時点 2026-12-09) [2]

## ファクトシート

- **開発元:** Google [1]
- **初回発表:** 2026-10-08 [4]
- **世界展開開始:** 2026-12-09 (時点 2026-12-09) [1]
- **専門エージェント:** 個人用minisおよびチーム用minis（プレビュー） (時点 2026-12-09) [2]
- **対応モデル:** Gemini 4ファミリー、オプトインでClaude 5.5、OpenAIプレビュー (時点 2026-12-09) [3]
- **連携標準:** ネイティブコネクタおよびModel Context Protocol (MCP) [3]
- **実行ランタイム:** Agent Compute Engine microVM（隔離サンドボックス） [6]
- **IDディレクトリ:** Google Cloud Identity、Microsoft Entra ID、Okta (時点 2026-12-09) [3]
- **管理コンソール:** gemini.admin.google.com (時点 2026-12-09) [2]

## Geminiエージェントの概要と展開経緯

Geminiエージェントは、Google Cloud CEOのThomas Kurianが2026年10月8日のGemini at Workで発表した業務向けAIエージェントであり、上位の目的から多段階の知識労働、データ分析、メディア生成、コーディングを実行する。[4] 単一ターンのチャットツールとは異なり、Geminiエージェントはウェブ、モバイル（iOSおよびAndroid）、CLI、統合アプリケーション全体でクラウド上に常時稼働し、デバイス間でセッション記憶、意味記憶、手続き記憶、エピソード記憶を維持する。[3][4]

2026年12月9日、GoogleおよびAlphabet CEOのSundar Pichai、Google Cloud、Google Workspaceは、minisと呼ばれる専門エージェントおよび統合管理コンソールとともにGeminiエージェントの段階的な世界展開を発表した。[1][2][3] The Vergeの独自報道でも、Workspace統合、マルチモデル選択肢、プレビュー版チーム用minisの段階的提供が確認された。[7] 2026年12月9日から、新規のセルフサービスGoogle Workspace Business StandardおよびBusiness Plus顧客（Workspaceアプリ内およびスタンドアロン型のウェブ・モバイル版）と、Business Starter顧客（スタンドアロン型のウェブ・モバイル版のみ）への展開が始まった。[2] 既存の適格なBusinessおよびEnterprise顧客には数週間かけて段階的に提供されるが、Enterprise Starter、Google Workspace for Education、個人用Google Oneアカウントは初期展開の対象外であり、組織ごとの正確な提供開始日や最終的な地域別提供範囲は公表されていない。[2]

## Google Workspace統合とminis

GeminiエージェントはGmail、Google Chat、Docs、Sheets、Slides、Drive、Calendarを含むGoogle Workspaceアプリケーション内で直接動作する。[2][3] GmailのAI Inboxでは、Driveからスケジュールを取得して返信案を作成したり、取引先とのスレッドをSheetsの進行表にまとめたりといった多段階タスクをワンクリックで委任でき、外部へのメッセージ送信やカレンダー招待の前には人間による確認ゲートで一時停止する。[2]

個人の業務コンテキストと共有チームのワークフローを分離するため、Googleはminisと呼ばれる専門エージェントによる二重エージェントモデルを導入した。[2][3] 個人用minisは各ユーザーの既存権限のもとで動作するGeminiエージェントの個人向け拡張であり、明示的な承認なしに外部連絡を送信できない。[2][3] チーム用minisは専用のWorkspaceアカウント、メールアドレス（`name@agents.yourcompany.com`）、Driveストレージ、Calendar、クラウドコンピュータを割り当てられた同僚エージェントとして機能し、初期状態では個人データへのアクセス権を持たず、明示的に共有されたフォルダ、スレッド、Chatスペースのみを閲覧できる。[2][3] Google ChatやGoogle Docsでは、同僚がチーム用miniを`@mention`して課題のトリアージを依頼したり、検証済みIDのもとで変更履歴付きの編集案を提示させたりできる。[2] プレビュー展開はチーム用minisから始まり、個人用minisやChat・Docs・メールを横断したチーム用minisの複数人協業は後続のフェーズで提供される予定である。[2]

## モデル選択と企業データのグラウンディング

GeminiエージェントはGemini 4 Neonに最適化されており、タスクの複雑さと遅延要件に応じてGemini 4 ArgonおよびGemini 4 Hydrogenへ動的にルーティングする。[3] またGoogleは、管理者のオプトインを通じて同一セキュリティ境界内でサードパーティ製基盤モデルにも対応している。2026年12月9日時点で管理者はGoogle Cloud上でAnthropicの[Claude](https://mimirwiki.com/ja/wiki/claude) Opus 5.5およびClaude Sonnet 5.5を有効化でき、OpenAIモデルは翌週にプレビュー提供が開始される予定である。[1][3][7]

テーブルを複製せずに企業データへアクセスするため、GeminiエージェントはGoogleのAgentic Data Cloudに接続する。これには、業務上の意味定義とアクセス制御のためにプレビューで既定有効となっているKnowledge Catalogや、BigQuery、業務データベース、AWS、Azure、Databricks、Snowflakeを横断してインプレース検索を行うBorderless Lakehouseが含まれる。[3] Googleの自社ベンチマーク報告によれば、Knowledge Catalogでエージェントをグラウンディングすることで精度が約4倍に向上し、遅延が最大33%低下、トークン消費が最大75%削減された。[1][3] ネイティブコネクタおよびオープンな[Model Context Protocol](https://mimirwiki.com/ja/wiki/model-context-protocol)（MCP）を通じて、GeminiエージェントはSalesforce（SlackおよびTableauを含む）、Jira、Microsoft 365、ServiceNow、GitHub、Workdayなど20社以上の検証済みローンチパートナーと連携する。[2][3]

## 計算基盤と企業ガバナンス

Geminiエージェントは、2026年10月22日にGoogle Cloudが公開したAgent Compute Engineによって駆動される、一時的でハードウェア隔離されたmicroVMサンドボックス内でタスクを実行する。[3][6] GoogleのTitaniumオフロードIPU（infrastructure processing unit）上で動作する各microVMは、コピーオンライトのメモリ共有、待機時の高速チェックポイントおよび復元、専用のHyperdisk永続化、さらにサンドボックス外からサービス認証情報を注入する暗号検証済みSPIFFEベースのAgent Identityを備えている。[6]

組織全体の統制に向けて、Googleは2026年12月9日に統合管理コンソール（`gemini.admin.google.com`）を公開した。ITおよびセキュリティ部門はここからエージェント、担当の人間オーナー、コネクタ、スキル、利用可能モデル、コンプライアンス規則、リアルタイム支出上限を管理できる。[2][3][5] 外部ツールへの通信はModel Armorによるプロンプトインジェクションおよび情報漏えい検査を備えたAgent Gatewayを経由し、すべてのツール呼び出しは改ざん不可能な監査ログに記録される。[3][6] Googleは、明示的な許可がない限りWorkspaceおよび企業向けのプロンプト、データ、コンテキストを基盤Geminiモデルの学習には使用しないとしており、企業組織におけるチーム用minisの作成は管理者が有効化するまで既定で無効となっている。[2][3]

## よくある質問

### Geminiエージェントとは何ですか？

Geminiエージェントは、Google Workspace、企業データベース、サードパーティ製ツールと連携してクラウド上で多段階の業務を遂行するGoogleの企業向けAIエージェントです。2026年10月8日に発表され、2026年12月9日に段階的な世界展開が始まりました。 [1][3][4]

### 個人用minisとチーム用minisの違いは何ですか？

個人用minisは各ユーザーのWorkspace IDと権限のもとで個人業務を実行し、外部への連絡にはユーザーの承認が必要です。チーム用minisは専用の検証済みWorkspaceアカウントとメールアドレス（`name@agents.yourcompany.com`）を持ち、初期状態では個人データにアクセスできず、明示的に共有されたファイルやスペースのみを閲覧します。 [2][3]

### GeminiエージェントはAnthropicやOpenAIのモデルを利用できますか？

はい。Gemini 4 Neonに最適化されGemini 4各モデル間で動的ルーティングを行う一方、2026年12月9日時点で管理者はAnthropic Claude Opus 5.5およびClaude Sonnet 5.5をオプトインで有効化でき、OpenAIモデルも翌週にプレビュー提供が始まります。 [1][3][7]

### 2026年12月の初期展開の対象となるGoogle Workspaceプランはどれですか？

2026年12月9日から、新規のセルフサービスBusiness StandardおよびBusiness Plus顧客（アプリ内およびスタンドアロン版）と、Business Starter顧客（スタンドアロン型のウェブ・モバイル版のみ）への展開が始まりました。既存の適格なBusinessおよびEnterpriseプランは数週間かけて段階導入され、Enterprise Starter、Education、個人用Google Oneアカウントは初期対象外です。 [2]

### GoogleはGeminiエージェントのセキュリティとガバナンスをどのように確保していますか？

タスクは暗号的なAgent Identityを備えた一時的かつハードウェア隔離のAgent Compute Engine microVMで実行され、Agent Gatewayのファイアウォール検査、Model Armorのプロンプトインジェクション防御、およびgemini.admin.google.comによる一元管理が適用されます。Googleは許可なく企業のWorkspaceデータを基盤モデルの学習に使用しないとしています。 [2][3][6]

## 引用できる文

- Google Cloudは2026年10月8日のGemini at Workで、汎用的な業務向けAIエージェントとしてGeminiエージェントを初発表した。 [4]
- 2026年12月9日、Googleはminisと呼ばれる専門エージェントおよびgemini.admin.google.com管理コンソールとともに、Google Workspace内でのGeminiエージェントの段階的な世界展開を開始した。 [1][2][3]
- チーム用minisには専用のWorkspaceアカウントとメールアドレス（`name@agents.yourcompany.com`）が割り当てられ、既定では個人のユーザーデータへのアクセス権を持たない。 [2][3]
- 2026年12月9日時点で、Geminiエージェントの管理者はGoogle Cloud上でAnthropic Claude Opus 5.5およびClaude Sonnet 5.5をオプトインでき、OpenAIモデルは翌週にプレビュー提供が予定されている。 [1][3][7]
- 2026年12月9日の初期提供は新規のセルフサービスWorkspace Business Standard、Business Plus、Business Starter（スタンドアロン版のみ）顧客が対象であり、Enterprise Starter、Education、個人用Google Oneアカウントは除外されている。 [2]
- Geminiエージェントは、Google CloudのAgent Compute Engine、Agent Gateway、Model Armorに支えられた一時的かつハードウェア隔離のmicroVM内でタスクを実行する。 [3][6]

## 年表

- 2026-10-08: Google Cloud CEOのThomas KurianがGemini at Work 2026で業務向けGeminiエージェントを発表する。 [4]
- 2026-10-15: Google CloudがGeminiエージェント向けのスタートアップ向けワークフロー、MCP接続、リアルタイムのCloud Billing支出上限の詳細を公表する。 [5]
- 2026-10-22: Google CloudがGeminiエージェントを支えるAgent Compute Engine microVMおよび拡張されたAgent Gatewayガバナンスを公開する。 [6]
- 2026-12-09: GoogleがGoogle WorkspaceにおけるGeminiエージェントの段階的な世界展開、チーム用minisのプレビュー提供、マルチモデルのオプトイン、統合管理コンソールを発表する。 [1][2][3][7]

## 出典

1. Gemini agent for business expands globally. Google. 公開 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (閲覧 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. 公開 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (閲覧 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. 公開 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (閲覧 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. 公開 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (閲覧 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. 公開 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (閲覧 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. 公開 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (閲覧 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. 公開 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (閲覧 2026-12-10; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Geminiエージェント." 版 91c08d20, 2026-12-10. https://mimirwiki.com/ja/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/ja/wiki/gemini-agent](https://mimirwiki.com/ja/wiki/gemini-agent)
