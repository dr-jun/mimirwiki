---
title: "Claude"
subtitle: "Anthropic, PBCが開発するAIアシスタントおよび大規模言語モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/claude
language: ja
page_class: entity
revision_sha256: ebecb7823f558bab9b3eff83b6208c97c7e76699ca3344e767a71a649a94ad82
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 21
alternates:
  md: https://mimirwiki.com/ja/wiki/claude.md
  txt: https://mimirwiki.com/ja/wiki/claude.txt
  json: https://mimirwiki.com/ja/wiki/claude.json
  jsonld: https://mimirwiki.com/ja/wiki/claude.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude
  ko: https://mimirwiki.com/ko/wiki/claude
  zh: https://mimirwiki.com/zh/wiki/claude
  es: https://mimirwiki.com/es/wiki/claude
  de: https://mimirwiki.com/de/wiki/claude
  fr: https://mimirwiki.com/fr/wiki/claude
  pt: https://mimirwiki.com/pt/wiki/claude
  ru: https://mimirwiki.com/ru/wiki/claude
  it: https://mimirwiki.com/it/wiki/claude
  hi: https://mimirwiki.com/hi/wiki/claude
  ar: https://mimirwiki.com/ar/wiki/claude
---

> Canonical page: [https://mimirwiki.com/ja/wiki/claude](https://mimirwiki.com/ja/wiki/claude)

# Claude

> Claudeは、2023年3月に公開されConstitutional AIで訓練された、Anthropicの主力大規模言語モデルおよびアシスタントアプリケーション群です。ラインナップにはHaiku、Sonnet、Opus、Fable 5.2、Mythos 5.2が含まれ、claude.ai、Claude Code、Anthropic API、Amazon Bedrock、Google Cloud Vertex AI経由で利用できます。Anthropicは2024年11月にModel Context Protocol（MCP）も開発しました。2026年12月8日、Anthropicは利用規約（Usage Policy）を改定し、広く使用されている暗号を破る新規手法の開発を禁止する暗号解析サイバー安全対策をOpus 5.5、Fable 5.2、Mythos 5.2に展開しました。

Claudeは、Anthropic, PBCが開発し、2023年3月に初公開されたConstitutional AIによって訓練された大規模言語モデルおよびAIアシスタント製品群です。claude.ai、モバイルアプリ、Claude Code、クラウドAPIを通じて提供され、安全対策を備えつつ消費者向け、コーディング、エンタープライズの各ワークフローに対応しています。

**別名:** Claude AI, Claude.ai, Claude Platform

## 主要な事実

- **開発元:** Anthropic, PBC（米国カリフォルニア州サンフランシスコ） [1]
- **一般公開日:** 2023-03-14 [3]
- **最新モデル:** Claude Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 (時点 2026-11-23) [4]
- **コンテキストウィンドウ:** 最新4モデルすべてで100万トークン（最大出力128Kトークン） (時点 2026-11-23) [4]
- **個人向けサブスクリプションプラン:** Free（$0）、Pro（年払いで月額$17または月払いで$20）、Max（月額$100）、Ultra（月額$200） (時点 2026-11-23) [6]

## ファクトシート

- **開発元:** Anthropic, PBC（デラウェア州公益法人） [1]
- **一般公開日:** 2023-03-14（ClaudeおよびClaude Instant） [3]
- **モデルライン:** Haiku、Sonnet、Opus、Fable、Mythos (時点 2026-11-23) [4]
- **最新モデル:** Claude Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 (時点 2026-11-23) [4]
- **コンテキストウィンドウと最大出力:** 入力1,000,000トークン、出力128,000トークン（最新モデル） (時点 2026-11-23) [4]
- **知識・学習データ基準日:** 2026年6月（Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5） (時点 2026-11-23) [4]
- **API基本トークン料金:** 100万入力/出力トークンあたり$0.10/$0.50（Haiku 5.5）から$8/$40（Fable 5.2） (時点 2026-11-23) [5]
- **プラットフォームおよびクライアント:** Web、デスクトップ、iOS、Android、Claude Code、Claude Platform API (時点 2026-11-23) [6]
- **クラウドプラットフォーム:** Amazon Bedrock、Claude Platform on AWS、Google Cloud、Microsoft Foundry (時点 2026-11-23) [4]
- **アライメント手法:** Constitutional AI（教師あり自己修正およびRLAIF） [2]
- **連携プロトコル:** Model Context Protocol（MCP）、2024-11-25オープンソース化 [11]
- **対応地域:** 185の指定国・地域およびその領土（2026-11-12発効のポリシー） (時点 2026-11-23) [14]

## Claudeの概要、公開経緯、および製品ラインナップ

Claudeは、米国カリフォルニア州サンフランシスコ（548 Market Street, PMB 90375, San Francisco, California 94104）に本社を置くデラウェア州公益法人[Anthropic](https://mimirwiki.com/ja/wiki/anthropic), PBCによって開発されている。[1] 2026年11月17日に[SEC EDGAR](https://mimirwiki.com/ja/wiki/sec-edgar)へ提出されたForm S-1修正第3号によると、Anthropicは共同創業者のDario Amodei（最高経営責任者）およびDaniela Amodei（社長）によって率いられている。[1] Anthropicは、Notion、Quora（Poe経由）、DuckDuckGo（DuckAssist向け）のほか、Juni Learning、Robin AI、AssemblyAIなどの初期パートナーとのクローズドアルファを経て、2023年3月14日にClaudeを一般公開した。[3]

2023年3月の公開当時、Claudeはチャットインターフェースおよび開発者向けコンソールAPIを通じて、Claudeとより軽量・低コストなClaude Instantの2バージョンで提供された。[3] Anthropicは初期リリースについて、要約、検索、共同執筆、質疑応答、コーディングなどのタスクを処理できると説明した。[3]

2026-11-23時点で、Anthropicの製品概要にはClaudeモデルを基盤とする幅広い製品群が掲載されており、Web・デスクトップ・iOS・Android向けClaudeチャットアプリケーション、Claude Code、Claude Cowork、Claude Duet（ウェイトリスト付きリサーチプレビュー）、Claude Platform、Claude Tag、さらに専門向けのClaude SecurityおよびClaude Scienceが含まれる。[6][7] Claudeアプリケーション全体で文書化されている機能には、Artifacts、Design、Docs、Slides、Data、Sheets and Whiteboards（ベータ版）、Connectors、Plugins、Skills、Extensions、Voice mode、Web search、Research、タスクスケジューリング、Claude in Chrome、Claude for Google Workspace、Claude for Microsoft 365がある。[6][7] 2026年9月、Anthropicは1つの会話内でチャットでの質問と複数ステップのデスクトップ作業を行き来できるよう、Claude CoworkとClaude.aiを単一アプリケーションへ統合する取り組みを開始した。[1]

## Claudeのモデルラインナップと仕様

Claudeモデルは、Models API（`GET /v1/models`）の`line`フィールドで報告される5つのモデルライン（`haiku`、`sonnet`、`opus`、`fable`、`mythos`）に分類されている。[4] 2026-11-23時点で、Claude Platform Docsには現行ラインナップとしてClaude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5の4モデルが記載されている。[4] 4モデルすべてがテキストおよび画像入力を受け付け、テキスト出力を生成し、多言語処理、ビジョン、ツール利用、アダプティブシンキングに対応している。[4]

| モデル | Claude API ID | コンテキストウィンドウ | 最大出力 | 思考機能と既定の推論強度 | 知識基準日 | 最短廃止予定日 |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | `claude-fable-5-2` | 1Mトークン | 128Kトークン | アダプティブ（常時有効）、高 | 2026年6月 | 2027年11月9日 |
| Claude Opus 5.5 | `claude-opus-5-5` | 1Mトークン | 128Kトークン | アダプティブ（常時有効）、中 | 2026年6月 | 2027年9月22日 |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | 1Mトークン | 128Kトークン | アダプティブ、高 | 2026年6月 | 2027年9月28日 |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 1Mトークン | 128Kトークン | アダプティブ、中 | 2026年6月 | 2027年10月7日 |

Claude Platform Docsでは、Claude Fable 5.2を高度な推論と長期的なエージェント業務向け、Claude Opus 5.5を汎用ワークロードおよび長時間のエージェント型コーディング・知識労働向け、Claude Sonnet 5.5を速度と性能のバランス重視向け、Claude Haiku 5.5を分類・抽出・ルーティングなど高頻度かつ低遅延が求められるタスク向けと位置づけている。[4] 4モデルすべてにおいて、信頼できる知識基準日および学習データ基準日は2026年6月とされている。[4]

2026-11-23時点で、Claude Platform Docsには現行4モデルに加えて、追加および旧世代モデルとしてClaude Mythos 5.2、Claude Fable 5.1および5、Claude Mythos 5.1および5、Claude Opus 5・4.8・4.7・4.6・4.5・4.1・4、Claude Sonnet 5・4.6・4.5・4、Claude Haiku 4.5も記載されている。[4] Claude Opus 4.5、Claude Sonnet 4.5、Claude Sonnet 4、Claude Haiku 4.5などの旧モデルは200,000トークンのコンテキストウィンドウと最大64,000トークンの出力を持ち、Claude Opus 4.1およびClaude Opus 4は200,000トークンのコンテキストウィンドウと最大32,000トークンの出力を持つ。[4]

開発者は`GET /v1/models`エンドポイントを通じてモデル仕様をプログラムから確認できる。このエンドポイントはライフサイクル状態（`active`、`deprecated`、`retired`）でフィルタリングでき、`max_input_tokens`、`max_tokens`、`line`、および`thinking.types.disabled`、`thinking.types.between_tools`、`server_tools`（Web検索およびコード実行）、プログラムによるツール呼び出しなどの設定を含む`capabilities`オブジェクトを返す。[4] また、AnthropicのForm S-1/A-3では、Claudeの機能としてコンピュータ操作（クリック、入力、アプリケーション操作を通じてGUIを観察・操作する機能）およびインターリーブドシンキング（1回の応答内で連続するツール呼び出しの間に独立した推論ステップを挿入する機能）が定義されている。[1]

## Claude Platform APIの料金と開発者向け機能

Claude PlatformにおけるClaude APIの利用料金は、基本入力、基本出力、プロンプトキャッシング、バッチ処理の各区分で100万トークン（MTok）あたりの米ドル建てで計測される。[5] 2026-11-23時点で、Claude Platform Docsは以下の現行4モデル向け料金を公開している。[5]

| モデル | 基本入力 | 基本出力 | キャッシュ書き込み（5分 / 1時間） | キャッシュヒット | バッチ入力 / 出力 |
| --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | $8 / MTok | $40 / MTok | $10 / $16 per MTok | $0.20 / MTok | $4 / $20 per MTok |
| Claude Opus 5.5 | $4 / MTok | $20 / MTok | $5 / $8 per MTok | $0.20 / MTok | $2 / $10 per MTok |
| Claude Sonnet 5.5 | $2 / MTok | $10 / MTok | $2.50 / $4 per MTok | $0.10 / MTok | $1 / $5 per MTok |
| Claude Haiku 5.5（100Kトークン以下のプロンプト） | $0.10 / MTok | $0.50 / MTok | $0.125 / $0.20 per MTok | $0.01 / MTok | $0.05 / $0.25 per MTok |
| Claude Haiku 5.5（100Kトークン超のプロンプト） | $0.50 / MTok | $2.50 / MTok | $0.625 / $1 per MTok | $0.05 / MTok | $0.25 / $1.25 per MTok |

プロンプトキャッシングでは基本入力料金に対して固定倍率が適用され、5分間キャッシュ書き込みは1.25倍、1時間キャッシュ書き込みは2倍となる。キャッシュ読み取り倍率はFable 5.2、Mythos 5.2、Fable 5.1、Mythos 5.1が0.025倍、Opus 5.5およびSonnet 5.5が0.05倍、その他のモデルが0.1倍である。[5] Batch APIは非同期リクエストに対して入力・出力トークンともに50%割引を提供する。[5] Fast modeは対応モデルで標準料金の2倍（Fable 5.2およびMythos 5.2は$16/$80 per MTok、Opus 5.5は$8/$40 per MTok、Opus 5およびOpus 4.8は$10/$50 per MTok）で毎秒最大2.5倍の出力トークン速度を提供するが、Batch APIとは併用できない。[5]

Claude 4.6以降のモデルで`inference_geo: "us"`パラメータにより米国限定推論を選択した場合、ファーストパーティAPI、Claude Platform on AWS、Anthropic管理のGoogle Cloudデプロイメント、およびMicrosoft FoundryのAzure US Data Zone Standardデプロイメントにおける全トークン料金区分に1.1倍の倍率が適用される。[5] Anthropicのドキュメントによると、Claude 4.7以降のモデル（およびClaude Mythos Preview）では新しいトークナイザーが採用されており、Claude Sonnet 4.6以前のモデルと比較して同じテキストで約30%多いトークンが生成される。[5] 2026-11-23時点で掲載されている追加モデルの100万トークンあたり基本入力・出力料金は、Claude Mythos 5.2が$8/$40、Fable 5.1・Fable 5・Mythos 5.1・Mythos 5が$10/$50、Opus 5からOpus 4.5までが$5/$25、Opus 4.1およびOpus 4が$15/$75、Sonnet 5が$2/$10、Sonnet 4.6からSonnet 4までが$3/$15、Haiku 4.5が$1/$5である。[5]

トークン料金に加え、`claude.com/pricing`には2026-11-23時点で3つのClaude Platform機能の個別料金が掲載されている。Managed Agentsはアクティブ実行1セッション時間あたり$0.08（標準トークン料金別）、Web searchは1,000検索あたり$10（トークン利用別）、サンドボックスPythonコード実行は1組織あたり1日50時間まで無料で超過分は1コンテナ1時間あたり$0.05である。[6]

2026-11-23時点で、Claude APIは組織単位の利用上限および1分あたりのリクエスト数（RPM）、入力トークン数（ITPM）、出力トークン数（OTPM）で計測されるレート制限を適用しており、超過時にはHTTP 429レスポンスを返す。[12] 標準利用ティアごとの月間利用上限はStartが$500 USD、Buildが$1,000 USD、Scaleが$200,000 USDであり、新規アカウントはEvaluationティアから開始される場合がある。既定のITPM制限はキャッシュされていない`input_tokens`と`cache_creation_input_tokens`のみを集計し`cache_read_input_tokens`を除外する。またManaged Agentsは作成エンドポイントで300 RPM、読み取りエンドポイントで1,200 RPMの制限を課している。[12] 2026-11-23時点のファイアウォール許可リスト用として、Anthropicは固定インバウンドIP範囲に`160.79.104.0/23`、`153.61.224.0/22`およびIPv6の`2607:6bc0::/48`、MCPツール呼び出し・Web検索・Web取得などのアウトバウンド通信用IPv4範囲に`160.79.104.0/21`および`153.61.208.0/20`を公表している。[13]

## Claudeの個人、チーム、エンタープライズ、教育機関向けプラン

Claudeは`claude.com/pricing`で公開されているサブスクリプションプランを通じて、個人ユーザー、チーム、大企業、大学向けに提供されている。[6] 2026-11-23時点で、料金ページには4つの個人向けティア（Free、Pro、Max、Ultra）、StandardおよびPremiumシートを備えたTeamティア、セルフサービスおよび営業支援オプションがあるEnterpriseティア、大学全体向けのEducationプランが掲載されている。[6]

| プラン | 表示価格（USD） | 請求条件 | 文書化された利用枠と機能 |
| --- | --- | --- | --- |
| Free | $0 | 無料 | 5時間および週次の利用制限あり、SonnetおよびHaikuモデル、Web・デスクトップ・iOS・Androidチャット、Artifacts、Design、Slides、Docs、Web検索、コード実行、Voice mode、最大5プロジェクト |
| Pro | 年払い月額$17（一括$200）または月払い$20 | 月払いまたは年払い | 5時間・週次利用枠の基準値（1倍）、Opusアクセス、利用クレジット経由のFable、Claude Code、Claude Science、Claude Data、Sheets and Whiteboards（ベータ版）、Research、タスクスケジューリング、Claude in Chrome、Microsoft 365およびOutlookを追加 |
| Max | 月額$100 | 月払い | Proの5倍の5時間・週次利用枠、週次上限の最大50%までFable利用可能、月額$100のAPIクレジット、新機能への早期アクセスおよび混雑時の優先アクセス |
| Ultra | 月額$200 | 月払い | 認証済みアカウントで5時間制限なし、Proの10倍の週次利用枠、週次上限の最大50%までFable利用可能、月額$200のAPIクレジット、新機能への早期アクセスおよび混雑時の優先アクセス |
| Team | Standard: 年払い1シート月額$20（月払い$25）、Premium: 年払い1シート月額$100（月払い$125） | 月払いまたは年払い（2～150シート） | シート種別の混在可能、PremiumはStandardの5倍の利用枠と週次上限の最大50%までのFableを提供、Claude Cowork、Claude Tag、Enterprise search、プロジェクト共有、SSO、ドメイン検証、一元請求、利用分析、最大月額$500の共有APIクレジットを追加 |
| Enterprise | 基本1シート月額$20 + API料金での従量課金 | 年払い（最低20シート） | 組織・ユーザー別の利用上限、ロールベースアクセス制御、SCIM、監査ログ、Compliance API、カスタムデータ保持期間、ドメインキャプチャ、ネットワークレベルのアクセス制御、IP許可リスト、HIPAA対応プラン、推論フック、Claude Security（ベータ版）を追加 |

個人プラン（Free、Pro、Max、Ultra）ではモデル学習への利用はオプトアウト方式とされている一方、TeamおよびEnterpriseプランでは顧客コンテンツは既定でモデル学習から除外される。[6] すべてのティアでモデルに応じた最大100万トークンのコンテキストウィンドウが記載されており、利用上限は選択モデル、チャットの長さ、ファイルサイズに依存する。[6]

営業支援付きのEnterpriseプランでは、セルフサービスEnterpriseにはないAWS Marketplace経由の提供、導入相談、コミット額に応じた段階的インセンティブ、トライアル、一定利用額以上でのカスタマーサクセス支援、掛け払い（ネット条件）請求書発行などのオプションが追加される。[6] Anthropicはまた、学生・教職員を対象とした割引料金の大学向けEducationプランを提供しており、学術研究・学習モードや専用APIクレジットが含まれる（価格は非公開）。[6]

2026年11月12日発効のAnthropic対応地域ポリシー（Supported Regions Policy）に基づき、Claudeアプリケーション（Claude.ai、Claude Code、Cowork）、Claude API、およびクラウドプラットフォームや正規再販業者経由で提供されるClaudeモデルは、指定された185の国・地域およびその領土・属領でのみ利用可能である。[14] このポリシーは、非対象地域に物理的に所在する個人、および非対象地域で設立・本社所在・過半数所有または支配されている法人によるアクセスを除外している。[14]

## Claude Code、Claude Cowork、およびクラウドプラットフォーム提供状況

Claude Codeは2025年2月にリサーチプレビューとして初公開されたAnthropicのエージェント型コーディングツールである。[1][8] AnthropicのForm S-1/A-3および公式GitHubリポジトリ（`anthropics/claude-code`）によると、Claude Codeはターミナル、IDE、またはGitHub上の`@claude`メンション経由で動作し、永続的なローカル環境またはサンドボックス化されたクラウド実行環境において、自然言語コマンドでコードベースの調査、コードの設計・記述・テスト・デバッグ、Gitワークフロー管理を行う。[1][8] AnthropicのForm S-1/A-3では、NASAのエンジニアが火星探査車Perseveranceのナビゲーションコマンドの計画・作成にClaude Codeを使用したことが記載されている。[1]

2026-11-23時点で、GitHub上の公開リポジトリ`anthropics/claude-code`は156.8kスター、25.1kフォーク、1,110コミットを記録している。[8] 2026-11-23時点のリポジトリREADMEに記載されたインストール方法には、macOSおよびLinux向けのシェルスクリプト（`curl -fsSL https://claude.ai/install.sh | bash`）およびHomebrew Cask（`brew install --cask claude-code`）、Windows向けのPowerShellスクリプト（`irm https://claude.ai/install.ps1 | iex`）およびWinGet（`winget install Anthropic.ClaudeCode`）があり、npm（`@anthropic-ai/claude-code`）経由のインストールは非推奨とされている。[8] このエージェント型アーキテクチャをデスクトップ上の知識労働へ拡張する形で、Anthropicは2026年1月にファイルの読み取りやアプリ操作、複数ステップのワークフロー実行を行うClaude Coworkをリサーチプレビューとして公開し、2026年9月にはClaude CoworkとClaude.aiの統合を開始した。[1]

AnthropicのファーストパーティAPI以外にも、Claudeモデルは主要クラウドプラットフォームを通じて提供されている。[4][5] Amazon Web Servicesでは、Amazon Bedrock（Claude Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5などの現行リリースを掲載し、最大8時間稼働する自律エージェント向けのAmazon Bedrock AgentCoreと統合）およびClaude Platform on AWSを通じて利用できる。[4][5][9] Google Cloudでは、Gemini Enterprise Agent Platform上のModel GardenでGoogle管理およびAnthropic管理の両デプロイメントとして提供されており、2026-11-23時点でFable 5～5.2、Opus 4.5～5.5、Sonnet 4.5～5.5、Haiku 4.5および5.5をカバーしている。[4][5][10] また、AzureではMicrosoft Foundryを通じてClaudeモデルが提供されている。[4][5]

2026-11-23時点で、クラウド課金モデルはチャネルによって異なる。[5] パートナー運営プラットフォーム（Amazon BedrockおよびGoogle CloudのGoogle管理Claude Models）ではクラウド事業者が顧客へ直接請求し、Claude 4.5以降のモデルではリージョンまたはマルチリージョンエンドポイントにグローバルエンドポイント比10%の割増料金が適用される。[5] Anthropic運営のマーケットプレイスプラットフォーム（AWS Marketplace経由のClaude Platform on AWSおよびAzure Marketplace経由のMicrosoft Foundry内Claude）では、Anthropicが標準料金でトークン利用量を米ドル換算し、1 CCUあたり$0.01 USDでClaude Consumption Units（CCU）に変換して毎時報告し、月次後払いで請求する。[5]

Anthropicはまた、Claude 5世代モデル向けのエージェントハーネス（モデルの周囲でツール、プロンプト、レビュー手順を提供するソフトウェア層）に関するエンジニアリング指針も公開している。[19][20] 2026年7月24日のエンジニアリング記事では、Claude Opus 5やClaude Fable 5などのモデル向けにClaude Codeのシステムプロンプトを80%以上削減しても社内コーディング評価で測定可能な性能低下は見られず、固定ルールからコンテキストに基づく判断およびスキルによる段階的開示へ移行したと報告した。[19][20] 2026年12月8日のプレイブックでは、Claude Opus 5.5を用いた44チケットの模擬サポートデスクベンチマークでハーネスのアンチパターンを検証した。すべてのツール呼び出しを確認するレビューモデルを追加すると精度向上なしでチケットあたり平均コストが約89%上昇し、返金やエスカレーション後の再照会を指示する確認手順を追加すると精度向上なしでコストが約23%上昇し、専門サブエージェントへの委任を義務化するとコストが約55%上昇した。また、6,000トークンの過小なシフト予算ではシフト後半チケットの解決率が41%（90件中37件）にとどまったのに対し、40,000トークン予算では100%（90件中90件）であった。[19] Anthropicはこれらの数値が自社ベンチマーク条件に固有であると注記し、プロンプトやハーネスを検査するための`/doctor prompt-audit`、`/claude-api prompt-audit`、`/claude-api harness-audit`コマンドを導入した。[19]

## Constitutional AI、MCP、およびサイバー安全対策

Claudeモデルは、AnthropicのYuntao Baiら51名の共著者による2022年12月15日のarXiv論文「Constitutional AI: Harmlessness from AI Feedback」で記述された訓練手法Constitutional AIを用いてアライメントされている。[2][9] この手法では、明文化された規則・原則のリストによって人間の監督が与えられ、訓練は2段階で行われる。[2] 教師あり学習段階では、初期モデルが出力を生成し、明文化された原則に照らして自身の出力を批評・修正し、修正後の応答でファインチューニングされる。[2] AIフィードバックからの強化学習（RLAIF）と呼ばれる強化学習段階では、AIモデルがサンプリングされた応答ペアを評価して選好データセットを作成し、そのデータセットで選好モデルを訓練した上で、その選好モデルを報酬信号として強化学習を行う。[2] 両段階では思考連鎖（chain-of-thought）推論を用いることができ、有害な問い合わせに対してアシスタントが拒否理由を説明できるようにする。[2]

2026年11月17日に提出されたAnthropicのForm S-1/A-3では、Constitutional AIは「広く安全であること」「広く倫理的であること」「Anthropicのガイドラインに準拠すること」「真に有用であること」という4つの優先順位に基づいて構成されたClaudeの憲法（constitution）と呼ばれる明文化された原則集に沿ってモデルを訓練する手法と定義されている。[1] このプロセスを通じて、モデルは監査可能な明文化された原則に照らして自身の応答を評価、批評、修正する。[1]

Claudeはまた、AnthropicのDavid Soria ParraおよびJustin Spahr-Summersが開発し、2024年11月25日にオープンソース化したオープン標準[Model Context Protocol](https://mimirwiki.com/ja/wiki/model-context-protocol)（MCP）を通じて外部ツールやデータシステムに接続する。[11] MCPは、データソースがMCPサーバーを通じてアクセスを公開し、AIアプリケーションがMCPクライアントとして双方向接続を維持するクライアント・サーバーアーキテクチャを定義している。[11] 公開時にAnthropicはMCP仕様とSDKをリリースし、すべてのClaude.aiプランのClaude DesktopアプリケーションにローカルMCPサーバーサポートを追加するとともに、Google Drive、Slack、GitHub、Git、Postgres、Puppeteerなどのシステム向けオープンソース既製MCPサーバーを公開した。[11] 発表記事では、MCPを早期導入した企業としてBlockとApollo、プロトコル連携に取り組む開発ツール企業としてZed、Replit、Codeium、Sourcegraphが挙げられた。[11]

2026年12月8日、Anthropicは利用規約（Acceptable Use Policy）を改定し、広く使用されている暗号を破る新規または改良手法の開発や、その安全性の基盤となる数学的問題の解法開発にClaudeを使用することを禁止する拡張サイバー安全対策を展開した。[15][16] この安全対策はCyber Verification Program参加者を含むすべての顧客向けにClaude Opus 5.5、Fable 5.2、Mythos 5.2で有効化され、AnthropicはOpusセッションへの影響を0.006%未満と推定している。[15] この更新は、フロンティアモデルの暗号能力に関するONCD、NSA、CISAによる2026年12月2日の米国政府共同声明、および未公開モデルのテスト中に発見された数学的弱点（NIST耐量子標準には影響しない）を開示した2026年12月5日のAnthropic・OpenAI共同声明を受けたものである。[17][18] Anthropicは、この制御が標準的な暗号実装や暗号コードのバグ修正を遮断する意図はないとしつつ、重複する数論や計算複雑性の研究では誤検知が生じる可能性があると述べている。[15] 2026年12月9日のBBC Newsの独自報道では、進展する暗号能力に合わせて安全対策を維持することについてAnthropicチーフアーキテクトのSam McCandlishのコメントが引用された。[21]

## よくある質問

### 2026-11-23時点の最新のClaudeモデルは何ですか？

2026-11-23時点で、Claude Platform Docsには現行ラインナップとしてClaude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5の4モデルが掲載されています。4モデルすべてが100万トークンのコンテキストウィンドウ、最大128,000出力トークン、アダプティブシンキング、ビジョン、ツール利用、および2026年6月の知識基準日を備えています。 [4]

### Claudeのサブスクリプションプランの料金はいくらですか？

2026-11-23時点で、Claudeは4つの個人向けプランを提供しています。Free（$0）、Pro（年払い$200一括で月額$17、または月払い$20）、Max（月額$100）、Ultra（月額$200）です。2～150シート向けのTeamプランは、Standardシートが年払いで1シート月額$20（月払い$25）、Premiumシートが年払いで1シート月額$100（月払い$125）です。Enterpriseは最低20シートの年払いで1シート月額$20から始まり、API料金に基づく従量課金が加算されます。 [6]

### Claude APIのトークン料金はいくらですか？

2026-11-23時点で、Claude APIの100万入力・出力トークンあたりの基本料金は、Claude Fable 5.2が$8および$40、Claude Opus 5.5が$4および$20、Claude Sonnet 5.5が$2および$10です。Claude Haiku 5.5は、100,000トークン以下のプロンプトで入力$0.10・出力$0.50、100,000トークン超のプロンプトで入力$0.50・出力$2.50です。Batch APIでは入力・出力トークン料金の両方に50%割引が適用されます。 [5]

### Claude Codeとは何ですか？どのプランに含まれていますか？

Claude Codeは2025年2月にリサーチプレビューとして公開されたAnthropicのエージェント型コーディングツールであり、ターミナル、IDE、またはGitHub上の@claudeメンションを通じてコードの設計、記述、テスト、デバッグやGitワークフロー管理を行います。2026-11-23時点で、Claude CodeはPro、Max、Ultra、Team、Enterpriseの各プランに含まれており、Freeプランには含まれていません。 [1][6][8]

### Claudeモデルを提供しているクラウドプラットフォームはどこですか？

2026-11-23時点で、ClaudeモデルはAmazon Web ServicesではAmazon BedrockおよびClaude Platform on AWS、Google CloudではGemini Enterprise Agent Platform上のModel Garden（Google管理およびAnthropic管理デプロイメント）、AzureではMicrosoft Foundryを通じて利用できます。Amazon BedrockおよびGoogle管理のGoogle Cloudデプロイメントでは、Claude 4.5以降のモデルにおいてリージョンまたはマルチリージョンエンドポイントにグローバルエンドポイント比で10%の割増料金が適用されます。 [4][5][9][10]

### Constitutional AIとModel Context ProtocolはClaudeとどのように関係していますか？

2022年12月にAnthropicの研究者らが発表したConstitutional AIは、教師あり学習とAIフィードバックからの強化学習（RLAIF）を通じて、明文化された原則に基づきClaudeモデルが自身の出力を評価・批評・修正するよう訓練する手法です。2024年11月25日にAnthropicがオープンソース化したModel Context Protocol（MCP）は、Claude Desktopを含むClaudeアプリケーションを外部データソースやツールに接続するオープンなクライアント・サーバー標準です。 [1][2][11]

### 2026年12月のClaudeの暗号解析安全対策とは何ですか？

2026年12月8日、Anthropicは利用規約を更新し、広く使用されている暗号を破る新規または改良された手法の開発にClaudeを使用することを禁止するサイバー安全対策をClaude Opus 5.5、Fable 5.2、Mythos 5.2に導入しました。標準的な暗号実装やバグ修正は引き続き許可されています。 [15][16]

## 引用できる文

- Anthropic, PBCは2023年3月14日、チャットインターフェースおよび開発者向けAPIを通じてClaudeおよびClaude Instantを一般公開した。 [3]
- 2026-11-23時点で、最新のClaudeモデルラインナップはClaude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5で構成されており、いずれも100万トークンのコンテキストウィンドウと最大128,000出力トークンを備えている。 [4]
- 2026-11-23時点で、標準Claude APIの100万入力・出力トークンあたりの料金は、Fable 5.2が$8および$40、Opus 5.5が$4および$20、Sonnet 5.5が$2および$10、Haiku 5.5（100,000トークン以下のプロンプト）が$0.10および$0.50である。 [5]
- 2026-11-23時点で、Claudeの個人向けサブスクリプションプランはFreeが$0、Proが年払いで月額$17（月払い$20）、Maxが月額$100、Ultraが月額$200である。 [6]
- Anthropicは2025年2月にClaude Codeを、2026年1月にClaude Coworkをそれぞれリサーチプレビューとして公開した。 [1]
- 2026-11-23時点で、ClaudeモデルはAmazon Bedrock、Claude Platform on AWS、Google Cloud、Microsoft Foundryで利用可能である。 [4][5][9][10]
- Anthropicの研究者らは2022年12月15日、教師あり自己修正およびAIフィードバックからの強化学習（RLAIF）を記述したConstitutional AIの論文をarXivに投稿した。 [2]
- Anthropicは2024年11月25日、Model Context Protocol（MCP）の仕様、SDK、およびローカルClaude Desktopサーバーサポートをオープンソース化した。 [11]
- 2026年12月8日、Anthropicは利用規約を更新し、広く使用されている暗号を破る新規手法を遮断するため、Claude Opus 5.5、Fable 5.2、Mythos 5.2に暗号解析安全対策を展開した。Opusセッションへの影響は0.006%未満と推定されている。 [15][16]
- 2026年12月8日、AnthropicはClaude Opus 5.5を用いた44チケットの模擬サポートデスクベンチマークにおいて、すべてのツール呼び出しをレビューすると精度を向上させることなくチケットあたりの平均コストが約89%増加したと報告した。 [19]

## 年表

- 2022-12-15: AnthropicのYuntao Baiら51名の共著者が論文「Constitutional AI: Harmlessness from AI Feedback」をarXivに投稿。 [2]
- 2023-03-14: 初期パートナーとのクローズドアルファを経て、Anthropicがチャットインターフェースおよび開発者向けAPIを通じてClaudeおよびClaude Instantを一般公開。 [3]
- 2024-11-25: AnthropicがModel Context Protocol（MCP）をオープンソース化し、仕様、SDK、既製サーバー、およびClaude DesktopでのローカルMCPサポートを公開。 [11]
- 2025-02: AnthropicがコーディングエージェントClaude Codeをリサーチプレビューとして公開。 [1]
- 2026-01: Anthropicが複数ステップのデスクトップワークフロー向けClaude Coworkをリサーチプレビューとして公開。 [1]
- 2026-09: AnthropicがClaude CoworkとClaude.aiを単一アプリケーションへ統合する作業を開始。 [1]
- 2026-11-17: Anthropic, PBCが米国証券取引委員会（SEC）へForm S-1登録届出書の修正第3号を提出。 [1]
- 2026-12-05: 12月2日の米国政府勧告を受け、AnthropicとOpenAIが未公開モデルのテスト中に広く使われている暗号の数学的弱点を発見したことを開示する共同声明を発表。 [17][18]
- 2026-12-08: Anthropicが利用規約を更新し、全顧客向けにClaude Opus 5.5、Fable 5.2、Mythos 5.2へ暗号解析サイバー安全対策を展開。 [15][16]
- 2026-12-08: Anthropicが模擬サポートデスクベンチマークですべてのツール呼び出しをレビューすると精度向上なしでチケットあたりコストが約89%上昇することを示すエージェントハーネス評価指針を公開し、harness-auditおよびprompt-auditコマンドをリリース。 [19]

## 出典

1. Anthropic, PBC - S-1/A-3. U.S. Securities and Exchange Commission (EDGAR). 公開 2026-11-17. https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm (閲覧 2026-12-09; tier 1: government or public registry)
2. [2212.08073] Constitutional AI: Harmlessness from AI Feedback. arXiv (Bai et al., Anthropic). 公開 2022-12-15. https://arxiv.org/abs/2212.08073 (閲覧 2026-12-09; tier 2: academic or news)
3. Introducing Claude \ Anthropic. Anthropic. 公開 2023-03-14. https://www.anthropic.com/news/introducing-claude (閲覧 2026-12-09; tier 3: official site)
4. Models overview - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/overview (閲覧 2026-12-09; tier 3: official site)
5. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (閲覧 2026-12-09; tier 3: official site)
6. Plans & pricing | Claude by Anthropic. Anthropic. https://claude.com/pricing (閲覧 2026-12-09; tier 3: official site)
7. Claude | The AI assistant for work. Anthropic. https://claude.com/product/overview (閲覧 2026-12-09; tier 3: official site)
8. GitHub - anthropics/claude-code: Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands. · GitHub. Anthropic (GitHub). https://github.com/anthropics/claude-code (閲覧 2026-12-09; tier 3: official site)
9. Claude by Anthropic - Models in Amazon Bedrock - AWS. Amazon Web Services. https://aws.amazon.com/bedrock/anthropic/ (閲覧 2026-12-09; tier 3: official site)
10. Anthropic's Claude on Google Cloud models | Gemini Enterprise Agent Platform | Google Cloud Documentation. Google Cloud. https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude (閲覧 2026-12-09; tier 3: official site)
11. Introducing the Model Context Protocol \ Anthropic. Anthropic. 公開 2024-11-25. https://www.anthropic.com/news/model-context-protocol (閲覧 2026-12-09; tier 3: official site)
12. Rate limits - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/api/rate-limits (閲覧 2026-12-09; tier 3: official site)
13. IP addresses - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/api/ip-addresses (閲覧 2026-12-09; tier 3: official site)
14. Supported Regions Policy \ Anthropic. Anthropic. 公開 2026-11-12. https://www.anthropic.com/supported-countries (閲覧 2026-12-09; tier 3: official site)
15. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic (Claude Changelog). 公開 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (閲覧 2026-12-09; tier 3: official site)
16. Anthropic Usage Policy. Anthropic. 公開 2026-12-08. https://www.anthropic.com/legal/aup (閲覧 2026-12-09; tier 3: official site)
17. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 公開 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (閲覧 2026-12-09; tier 3: official site)
18. Joint Statement on Recent Advances in Cryptographic Capabilities and Importance of Coordination Across Industries. White House ONCD, NSA, and CISA. 公開 2026-12-02. https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf (閲覧 2026-12-09; tier 1: government or public registry)
19. Unhobbling agent harnesses / claude.dev Blog. Anthropic (claude.dev Blog). 公開 2026-12-08. https://claude.dev/blog/unhobbling-agent-harnesses/ (閲覧 2026-12-10; tier 3: official site)
20. The new rules of context engineering for Claude 5 generation models / claude.dev Blog. Anthropic (claude.dev Blog). 公開 2026-07-24. https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/ (閲覧 2026-12-10; tier 3: official site)
21. Anthropic tries to block Claude AI from being used to crack security systems - BBC News. BBC News. 公開 2026-12-09. https://www.bbc.co.uk/news/articles/cmg46px4gee7o (閲覧 2026-12-10; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Claude." 版 ebecb782, 2026-12-10. https://mimirwiki.com/ja/wiki/claude
---

Canonical page: [https://mimirwiki.com/ja/wiki/claude](https://mimirwiki.com/ja/wiki/claude)
