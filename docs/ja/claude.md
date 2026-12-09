---
title: "Claude"
subtitle: "Anthropic, PBCが開発するAIアシスタントおよび大規模言語モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/claude
language: ja
page_class: entity
revision_sha256: 0fd71b4424d30e322e783e2b7568051f86a8ad205adde117d1dbed754e80c6dc
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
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

> Claudeは、Anthropicが2023年3月に公開した主力の大規模言語モデル群およびアシスタントアプリ群で、モデルの学習にはConstitutional AIが使われている。Haiku、Sonnet、Opus、Fable 5.2、Mythos 5.2などがあり、claude.ai、Claude Code、Anthropic API、Amazon Bedrock、Google Cloud Vertex AIを通じて利用できる。Anthropicは2024年11月にModel Context Protocol（MCP）も開発した。2026年12月8日には利用ポリシーを更新し、広く使われている暗号を破る新たな手法の開発を禁止するため、Opus 5.5、Fable 5.2、Mythos 5.2に暗号解読に関するサイバー安全対策を導入した。

Claudeは、Anthropic, PBCが開発する大規模言語モデルとAIアシスタント製品の総称である。2023年3月に初めて公開され、モデルの学習にはConstitutional AIが用いられている。claude.ai、モバイルアプリ、Claude Code、クラウドAPIを通じて利用でき、個人利用、コーディング、企業での業務に対応する。利用時には安全対策が適用される。

**別名:** Claude AI, Claude.ai, Claude Platform

## 主要な事実

- **開発元:** Anthropic, PBC（カリフォルニア州サンフランシスコ） [1]
- **初回一般公開日:** 2023年3月14日 [3]
- **最新モデル:** Claude Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 (時点 2026-11-23) [4]
- **コンテキストウィンドウ:** 最新の4モデルはいずれも100万トークン（最大出力は12万8,000トークン） (時点 2026-11-23) [4]
- **個人向けサブスクリプション:** Free（0ドル）、Pro（年払いで月額換算17ドル、月払いで月額20ドル）、Max（月額100ドル）、Ultra（月額200ドル） (時点 2026-11-23) [6]

## ファクトシート

- **開発元:** Anthropic, PBC（デラウェア州法に基づく公益目的会社） [1]
- **初回一般公開日:** 2023年3月14日（ClaudeおよびClaude Instant） [3]
- **モデル系列:** Haiku、Sonnet、Opus、Fable、Mythos (時点 2026-11-23) [4]
- **最新モデル:** Claude Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 (時点 2026-11-23) [4]
- **コンテキストウィンドウと最大出力:** 入力100万トークン、出力12万8,000トークン（最新モデル） (時点 2026-11-23) [4]
- **知識と学習データのカットオフ:** 2026年6月（Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5） (時点 2026-11-23) [4]
- **APIトークン基本料金:** 入力／出力それぞれ100万トークン当たり、0.10ドル／0.50ドル（Haiku 5.5）から8ドル／40ドル（Fable 5.2）まで (時点 2026-11-23) [5]
- **プラットフォームとクライアント:** ウェブ、デスクトップ、iOS、Android、Claude Code、Claude Platform API (時点 2026-11-23) [6]
- **クラウドプラットフォーム:** Amazon Bedrock、Claude Platform on AWS、Google Cloud、Microsoft Foundry (時点 2026-11-23) [4]
- **アラインメント手法:** Constitutional AI（教師あり学習による自己修正とRLAIF） [2]
- **連携プロトコル:** Model Context Protocol（MCP）、2024年11月25日にオープンソースとして公開 [11]
- **対応地域:** 一覧に記載された185の国・地域およびその属領（2026年11月12日発効のポリシー） (時点 2026-11-23) [14]

## Claudeの概要、公開の経緯、製品構成

Claudeの開発元である[Anthropic](https://mimirwiki.com/ja/wiki/anthropic), PBCは、デラウェア州法に基づく公益目的会社で、主たる業務執行拠点をカリフォルニア州サンフランシスコの548 Market Street, PMB 90375（郵便番号94104）に置く。[1] 2026年11月17日に[SEC EDGAR](https://mimirwiki.com/ja/wiki/sec-edgar)に提出されたForm S-1の第3号修正書によると、共同創業者のダリオ・アモデイ（最高経営責任者）とダニエラ・アモデイ（社長）が同社を率いている。[1] Anthropicは、Notion、Quora（Poe経由）、DuckDuckGo（DuckAssist向け）、Juni Learning、Robin AI、AssemblyAIなどの初期パートナーと非公開のアルファテストを行った後、2023年3月14日にClaudeを一般公開した。[3]

2023年3月の公開時には、チャット画面と開発者コンソールのAPIを通じて、Claudeと、より軽量で低料金のClaude Instantの2種類が提供された。[3] Anthropicによれば、初期版は要約、検索、共同執筆、質問応答、コーディングなどに対応していた。[3]

2026年11月23日時点のAnthropicの製品概要には、Claudeモデルを基盤とする製品として、ウェブ、デスクトップ、iOS、Android向けのClaudeチャットアプリ、Claude Code、Claude Cowork、Claude Duet（研究プレビュー段階で、利用待ちリストあり）、Claude Platform、Claude Tagのほか、特定用途向けのClaude SecurityとClaude Scienceが掲載されている。[6][7] Claudeアプリ群の機能として、Artifacts、Design、Docs、Slides、Data、SheetsとWhiteboards（ベータ版）、Connectors、Plugins、Skills、Extensions、音声モード、ウェブ検索、Research、タスクのスケジュール設定、Claude in Chrome、Claude for Google Workspace、Claude for Microsoft 365が文書に記載されている。[6][7] 2026年9月、AnthropicはClaude CoworkとClaude.aiを単一のアプリに統合する作業を開始した。利用者が同じ会話の中で、チャットでの質問と複数の手順を要するデスクトップ作業を行き来できるようにするためである。[1]

## Claudeのモデル構成と仕様

AnthropicはClaudeのモデルを5系列に分類しており、Models API（`GET /v1/models`）の`line`フィールドでは`haiku`、`sonnet`、`opus`、`fable`、`mythos`として示される。[4] 2026年11月23日時点で、Claude Platformの公式ドキュメントは、現行モデルとしてClaude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5の4種類を掲載している。[4] 4モデルはいずれもテキストと画像を入力として受け付け、テキストを出力する。多言語処理、画像認識、ツール利用、適応型思考に対応する。[4]

| モデル | Claude API ID | コンテキストウィンドウ | 最大出力 | 思考方式と既定の思考レベル | 知識のカットオフ | 提供終了の最早日 |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | `claude-fable-5-2` | 100万トークン | 12万8,000トークン | 適応型（常時有効）、高 | 2026年6月 | 2027年11月9日 |
| Claude Opus 5.5 | `claude-opus-5-5` | 100万トークン | 12万8,000トークン | 適応型（常時有効）、中 | 2026年6月 | 2027年9月22日 |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | 100万トークン | 12万8,000トークン | 適応型、高 | 2026年6月 | 2027年9月28日 |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 100万トークン | 12万8,000トークン | 適応型、中 | 2026年6月 | 2027年10月7日 |

Claude Platformの公式ドキュメントでは、Claude Fable 5.2は高度な推論や長期にわたるエージェント作業向け、Claude Opus 5.5は汎用の処理やエージェントによる長時間のコーディングおよび知識業務向け、Claude Sonnet 5.5は速度と処理能力の両方が求められる用途向け、Claude Haiku 5.5は分類、抽出、ルーティングなど処理量が多く低遅延を要するタスク向けとされている。[4] 4モデルすべてについて、信頼できる知識のカットオフと学習データのカットオフは、いずれも2026年6月と記載されている。[4]

2026年11月23日時点で、Claude Platformの公式ドキュメントには、現行の4モデルに加えて、Claude Mythos 5.2、Claude Fable 5.1および5、Claude Mythos 5.1および5、Claude Opus 5、4.8、4.7、4.6、4.5、4.1、4、Claude Sonnet 5、4.6、4.5、4、Claude Haiku 4.5が掲載されている。[4] 旧モデルのうち、Claude Opus 4.5、Claude Sonnet 4.5、Claude Sonnet 4、Claude Haiku 4.5は、コンテキストウィンドウが20万トークンで、最大出力は6万4,000トークンである。Claude Opus 4.1とClaude Opus 4は、コンテキストウィンドウが20万トークンで、最大出力は3万2,000トークンである。[4]

開発者は`GET /v1/models`エンドポイントを通じて、プログラムからモデル仕様を取得できる。ライフサイクルの段階（`active`、`deprecated`、`retired`）で絞り込むことができ、`max_input_tokens`、`max_tokens`、`line`のほか、`thinking.types.disabled`、`thinking.types.between_tools`、`server_tools`（ウェブ検索とコード実行）、プログラムによるツール呼び出しなどの設定を含む`capabilities`オブジェクトが返される。[4] AnthropicのForm S-1/A-3では、Claudeの機能として、コンピューター操作（グラフィカルユーザーインターフェースを観察し、クリック、文字入力、アプリ内の画面移動などを行う機能）と、交互思考（interleaved thinking、1回の応答内で連続するツール呼び出しの間に個別の推論ステップを挟む機能）も定義されている。[1]

## Claude Platform APIの料金と開発者向け機能

Claude Platform上でのClaude APIの利用には、入力、出力、プロンプトキャッシュ、バッチ処理の区分ごとに、100万トークン（MTok）当たりの米ドル建て料金が適用される。[5] 2026年11月23日時点で、Claude Platformの公式ドキュメントは現行の4モデルについて以下の料金を掲載している。[5]

| モデル | 入力基本料金 | 出力基本料金 | キャッシュ書き込み（5分／1時間） | キャッシュヒット | バッチ入力／出力 |
| --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | 8ドル／MTok | 40ドル／MTok | MTok当たり10ドル／16ドル | 0.20ドル／MTok | MTok当たり4ドル／20ドル |
| Claude Opus 5.5 | 4ドル／MTok | 20ドル／MTok | MTok当たり5ドル／8ドル | 0.20ドル／MTok | MTok当たり2ドル／10ドル |
| Claude Sonnet 5.5 | 2ドル／MTok | 10ドル／MTok | MTok当たり2.50ドル／4ドル | 0.10ドル／MTok | MTok当たり1ドル／5ドル |
| Claude Haiku 5.5（10万トークン以下のプロンプト） | 0.10ドル／MTok | 0.50ドル／MTok | MTok当たり0.125ドル／0.20ドル | 0.01ドル／MTok | MTok当たり0.05ドル／0.25ドル |
| Claude Haiku 5.5（10万トークンを超えるプロンプト） | 0.50ドル／MTok | 2.50ドル／MTok | MTok当たり0.625ドル／1ドル | 0.05ドル／MTok | MTok当たり0.25ドル／1.25ドル |

プロンプトキャッシュの料金は、入力基本料金に所定の倍率を掛けて算出する。書き込み料金は有効期間が5分の場合は1.25倍、1時間の場合は2倍である。読み出し料金は、Fable 5.2、Mythos 5.2、Fable 5.1、Mythos 5.1で0.025倍、Opus 5.5とSonnet 5.5で0.05倍、その他のモデルで0.1倍である。[5] Batch APIによる非同期リクエストでは、入力と出力のトークン料金がいずれも50%割引になる。[5] 高速モード（Fast mode）では、対応モデルで1秒当たりの出力トークン数が最大2.5倍になり、標準料金の2倍が適用される。MTok当たりの入力／出力料金は、Fable 5.2とMythos 5.2で16ドル／80ドル、Opus 5.5で8ドル／40ドル、Opus 5とOpus 4.8で10ドル／50ドルである。高速モードはBatch APIと併用できない。[5]

Claude 4.6以降のモデルで`inference_geo: "us"`を指定して推論を米国内に限定すると、Anthropicの公式API、Claude Platform on AWS、Anthropicが管理するGoogle Cloudのデプロイメント、Microsoft FoundryのAzure US Data Zone Standardデプロイメントでは、すべてのトークン料金に1.1倍の倍率が適用される。[5] Anthropicの文書によれば、Claude 4.7以降のモデルとClaude Mythos Previewは新しいトークナイザーを使用しており、同じテキストでもClaude Sonnet 4.6以前のモデルと比べてトークン数が約30%多くなる。[5] 2026年11月23日時点で掲載されているその他のモデルのMTok当たりの入力／出力基本料金は、Claude Mythos 5.2が8ドル／40ドル、Fable 5.1、Fable 5、Mythos 5.1、Mythos 5が10ドル／50ドル、Opus 5からOpus 4.5までが5ドル／25ドル、Opus 4.1とOpus 4が15ドル／75ドル、Sonnet 5が2ドル／10ドル、Sonnet 4.6からSonnet 4までが3ドル／15ドル、Haiku 4.5が1ドル／5ドルである。[5]

2026年11月23日時点で、`claude.com/pricing`には、トークン料金とは別にClaude Platformの3機能の料金が掲載されている。Managed Agentsはセッションの実稼働1時間当たり0.08ドル（標準トークン料金は別途）、ウェブ検索は1,000件当たり10ドル（トークン利用料を除く）、サンドボックス内のPythonコード実行は組織当たり1日50時間まで無料で、以降はコンテナ1個につき1時間当たり0.05ドルである。[6]

2026年11月23日時点で、Claude APIには組織単位の利用額上限に加え、1分当たりのリクエスト数（RPM）、入力トークン数（ITPM）、出力トークン数（OTPM）で計測するレート制限があり、上限を超えるとHTTP 429を返す。[12] 標準利用区分ごとの月間利用額の上限は、Startが500米ドル、Buildが1,000米ドル、Scaleが20万米ドルで、新規アカウントはEvaluation区分から始まる場合がある。既定のITPM制限では、キャッシュされていない`input_tokens`と`cache_creation_input_tokens`のみを計上し、`cache_read_input_tokens`は含めない。Managed Agentsのレート制限は、作成用エンドポイントが300 RPM、読み取り用エンドポイントが1,200 RPMである。[12] ファイアウォールの許可リストを設定するための情報として、Anthropicは2026年11月23日時点で、受信用の固定IP範囲に`160.79.104.0/23`、`153.61.224.0/22`、IPv6の`2607:6bc0::/48`を、MCPツール呼び出し、ウェブ検索、ウェブコンテンツの取得などの送信リクエストに使うIPv4範囲に`160.79.104.0/21`と`153.61.208.0/20`を記載している。[13]

## Claudeの個人、チーム、企業、教育機関向けプラン

Claudeは、個人、チーム、大規模組織、大学向けに提供されており、サブスクリプションプランは`claude.com/pricing`に掲載されている。[6] 2026年11月23日時点の料金ページには、個人向けの4プラン（Free、Pro、Max、Ultra）、StandardとPremiumの席種があるTeam、セルフサービスまたは営業担当者を通じて契約できるEnterprise、大学全体を対象とするEducationが掲載されている。[6]

| プラン | 掲載料金（米ドル） | 請求条件 | 記載されている利用枠と機能 |
| --- | --- | --- | --- |
| Free | 0ドル | 無料 | 5時間ごとおよび週ごとの利用上限、SonnetとHaikuのモデル、ウェブ・デスクトップ・iOS・Androidでのチャット、Artifacts、Design、Slides、Docs、ウェブ検索、コード実行、音声モード、Projectsは最大5件 |
| Pro | 年払いで月額換算17ドル（200ドルを前払い）、月払いで月額20ドル | 月払いまたは年払い | 5時間ごとおよび週ごとの利用枠は基準の1倍。Opusの利用、利用クレジットによるFableの利用、Claude Code、Claude Science、Claude Data、SheetsとWhiteboards（ベータ版）、Research、タスクのスケジュール設定、Claude in Chrome、Microsoft 365とOutlookが追加される |
| Max | 月額100ドル | 月払い | 5時間ごとおよび週ごとの利用枠はProの5倍、Fableは週の利用上限の50%まで、月額100ドル分のAPIクレジット、新機能の先行利用、混雑時の優先利用 |
| Ultra | 月額200ドル | 月払い | 確認済みアカウントには5時間ごとの利用上限なし、週ごとの利用枠はProの10倍、Fableは週の利用上限の50%まで、月額200ドル分のAPIクレジット、新機能の先行利用、混雑時の優先利用 |
| Team | Standardは年払いで1席当たり月額換算20ドル（月払いで25ドル）、Premiumは年払いで1席当たり月額換算100ドル（月払いで125ドル） | 月払いまたは年払い（2～150席） | 席種を組み合わせて契約可能。Premiumの利用枠はStandardの5倍で、Fableは週の利用上限の50%まで利用できる。Claude Cowork、Claude Tag、企業内検索、プロジェクト共有、SSO、ドメイン確認、一括請求、利用状況分析、月額最大500ドル分の共有APIクレジットが追加される |
| Enterprise | 1席当たり月額20ドルの基本料金に加え、利用量に応じたAPI料金 | 年払い（最低20席） | 組織およびユーザーごとの利用額上限、ロールベースのアクセス制御、SCIM、監査ログ、Compliance API、データ保持期間のカスタマイズ、ドメインキャプチャ、ネットワークレベルのアクセス制御、IP許可リスト、HIPAA対応の提供形態、推論フック、Claude Security（ベータ版）が追加される |

Anthropicによると、個人向けプラン（Free、Pro、Max、Ultra）では、ユーザーはコンテンツがモデルの学習に使われることを拒否できる。TeamとEnterpriseでは、顧客のコンテンツは既定でモデルの学習対象から除外される。[6] すべてのプランで、モデルによっては最大100万トークンのコンテキストウィンドウを利用できる。利用上限は、選択したモデル、チャットの長さ、ファイルのサイズによって異なる。[6]

営業担当者を通じて契約するEnterpriseでは、セルフサービスのEnterpriseにない選択肢が提供される。AWS Marketplace経由の契約、コンサルティング、契約時に確約した利用額に応じた段階的な優遇、試用、所定の利用額に達した顧客へのカスタマーサクセス支援、支払期限を定めた請求書払いなどが含まれる。[6] Anthropicは大学向けに、学生、教員、職員を対象とする割引料金のEducationプランも提供している。このプランには学術研究・学習向けモードと専用のAPIクレジットが含まれ、料金は公開されていない。[6]

2026年11月12日発効のAnthropicの対応地域ポリシーに基づき、Claudeアプリ（Claude.ai、Claude Code、Cowork）、Claude API、クラウドプラットフォームおよび認定再販業者が提供するClaudeモデルは、一覧に記載された185の国・地域およびその属領・従属地域でのみ利用できる。[14] 一覧にない地域に実際に所在する個人や、法人設立地、本社所在地、過半数の所有権を持つ者の所在地、または支配権を持つ者の所在地が一覧にない地域にある組織による利用は、同ポリシーの対象外となる。[14]

## Claude Code、Claude Cowork、クラウドプラットフォームでの提供

Claude CodeはAnthropicのエージェント型コーディングツールで、2025年2月に研究プレビューとして初めて提供された。[1][8] AnthropicのForm S-1/A-3および公式GitHubリポジトリ（`anthropics/claude-code`）によると、Claude Codeはターミナルや統合開発環境（IDE）、またはGitHub上の`@claude`メンションを通じて動作する。継続利用できるローカル実行環境またはサンドボックス化されたクラウド実行環境で、自然言語による指示に従ってコードベースの調査、作業計画の作成、コードの作成・テスト・デバッグ、Gitワークフローの管理を行う。[1][8] AnthropicのForm S-1/A-3には、NASAの技術者が火星探査車パーサヴィアランスの走行指令を計画、作成するためにClaude Codeを使ったことが記載されている。[1]

2026年11月23日時点で、GitHubの公開リポジトリ`anthropics/claude-code`は15万6,800件のスター、2万5,100件のフォーク、1,110件のコミットを記録していた。[8] 同日時点のリポジトリのREADMEには、macOSおよびLinux向けにシェルスクリプト（`curl -fsSL https://claude.ai/install.sh | bash`）とHomebrew cask（`brew install --cask claude-code`）、Windows向けにPowerShellスクリプト（`irm https://claude.ai/install.ps1 | iex`）とWinGet（`winget install Anthropic.ClaudeCode`）がインストール方法として掲載されている。npm（`@anthropic-ai/claude-code`）によるインストールは非推奨とされている。[8] Anthropicはこのエージェント型の仕組みをデスクトップ上の知識業務にも広げ、2026年1月にClaude Coworkを研究プレビューとして公開した。利用者のデスクトップ上でファイルの読み取り、アプリの操作、複数の手順を要する作業の実行を行うもので、Anthropicは同年9月にClaude.aiとの統合を開始した。[1]

Claudeモデルは、Anthropicの公式APIに加え、主要なクラウドプラットフォームを通じて提供されている。[4][5] Amazon Web Servicesでは、Amazon BedrockとClaude Platform on AWSを通じて利用できる。Amazon BedrockにはClaude Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5などの現行モデルが掲載されており、最大8時間動作する自律型エージェント向けのAmazon Bedrock AgentCoreと連携できる。[4][5][9] Google Cloudでは、Gemini Enterprise Agent PlatformのModel Gardenを通じて、Googleが管理する構成とAnthropicが管理する構成の両方でClaudeモデルが提供されている。2026年11月23日時点の対象は、Fable 5から5.2、Opus 4.5から5.5、Sonnet 4.5から5.5、Haiku 4.5と5.5である。[4][5][10] Claudeモデルは、Microsoft Foundryを通じてAzureでも利用できる。[4][5]

2026年11月23日時点で、クラウドの請求方式は提供経路によって異なる。[5] パートナーが運営するプラットフォーム（Amazon BedrockおよびGoogle CloudでGoogleが管理するClaudeモデル）では、クラウド事業者が顧客に直接請求する。Claude 4.5以降のモデルでは、リージョンまたはマルチリージョンのエンドポイントの料金が、グローバルエンドポイントより10%高い。[5] Anthropicが運営し、マーケットプレイスを通じて提供するプラットフォーム（AWS Marketplace経由のClaude Platform on AWSと、Azure Marketplace経由のClaude in Microsoft Foundry）では、Anthropicが標準料金に基づいてトークン利用額を米ドルで算定し、1単位当たり0.01米ドルでClaude Consumption Units（CCU）に換算する。CCUは1時間ごとに報告され、料金は月ごとに後払いで請求される。[5]

## Constitutional AI、MCP、サイバー安全対策

ClaudeモデルのアラインメントにはConstitutional AIが用いられている。この学習手法は、AnthropicのYuntao Baiと50人の共著者が2022年12月15日にarXivで公開した論文「Constitutional AI: Harmlessness from AI Feedback」で説明されている。[2][9] この手法では、規則や原則を明文化することで人間による監督を組み込み、学習を2段階で行う。[2] 教師あり学習の段階では、初期モデルが出力を生成し、明文化された原則に照らして自らの出力を批評、修正し、修正後の応答を使って微調整される。[2] AIのフィードバックによる強化学習（Reinforcement Learning from AI Feedback、RLAIF）の段階では、AIモデルがサンプリングされた応答を2つずつ比較評価して選好データセットを作る。そのデータで選好モデルを学習し、強化学習では選好モデルの出力を報酬信号として用いる。[2] どちらの段階でも思考の連鎖（chain-of-thought）を用いることができ、アシスタントが有害な質問に応答する際に、その要求に異議を示す理由を説明できる。[2]

2026年11月17日に提出されたAnthropicのForm S-1/A-3では、Constitutional AIを、Claudeの「憲法」と呼ばれる一連の明文化された原則に照らしてモデルを学習させる手法と定義している。その原則は、幅広い状況で安全であること、幅広い状況で倫理的であること、Anthropicのガイドラインに従うこと、実際に役立つことの4項目を重視している。[1] この過程を通じて、モデルは監査可能な形で明文化された原則に照らし、自らの応答を評価、批評、修正する。[1]

Claudeは、[Model Context Protocol](https://mimirwiki.com/ja/wiki/model-context-protocol)（MCP）を通じて外部ツールやデータシステムにも接続する。MCPはAnthropicのDavid Soria ParraとJustin Spahr-Summersが開発したオープン標準で、2024年11月25日にオープンソースとして公開された。[11] MCPは、データソースがMCPサーバー経由でアクセスを提供し、AIアプリケーションがMCPクライアントとして双方向の接続を維持するクライアント・サーバー構成を定義する。[11] 公開時にAnthropicは、MCPの仕様とSDKを公開し、Claude.aiの全プランのClaude DesktopアプリにローカルMCPサーバーへの対応を追加した。また、Google Drive、Slack、GitHub、Git、Postgres、Puppeteerなどのシステム向けに、すぐに使えるMCPサーバーをオープンソースとして公開した。[11] Anthropicは公開時の発表で、MCPを組み込んだ初期導入企業としてBlockとApolloを、同プロトコルに取り組む開発者向けツール企業としてZed、Replit、Codeium、Sourcegraphを挙げた。[11]

2026年12月8日、Anthropicは利用ポリシー（Acceptable Use Policy）を更新し、サイバー安全対策を拡充した。広く使われている暗号を破る新規または改良された手法の開発や、その安全性の根拠となる数学的問題の解決にClaudeを使うことを禁止するためである。[15][16] この対策はClaude Opus 5.5、Fable 5.2、Mythos 5.2で、Cyber Verification Programの参加者を含むすべての顧客に適用された。Anthropicは、影響を受けるOpusのセッションは0.006%未満と推定している。[15] この更新に先立ち、同年12月2日には米国のONCD、NSA、CISAが最先端モデルの暗号に関する能力について共同声明を出し、12月5日にはAnthropicとOpenAIが共同声明で、未公開モデルのテスト中に発見した数学的な弱点を公表した。これらの弱点はNISTの耐量子計算機暗号標準には影響しない。[17][18] Anthropicによれば、この制御は標準的な暗号化の実装や暗号コードのバグ修正を阻止することを目的としていないが、対象領域と重なる数論や計算量の研究の一部では誤検知が生じる可能性がある。[15]

## よくある質問

### 2026年11月23日時点でのClaudeの最新モデルは何か？

2026年11月23日時点で、Claude Platformの公式ドキュメントには、現行モデルとしてClaude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5の4種類が掲載されている。いずれもコンテキストウィンドウは100万トークン、最大出力は12万8,000トークンで、適応型思考、画像認識、ツール利用に対応する。知識のカットオフは2026年6月である。 [4]

### Claudeのサブスクリプション料金はいくらか？

2026年11月23日時点で、個人向けにはFree（0ドル）、Pro（年払いで200ドルを前払いし、月額換算17ドル。月払いでは20ドル）、Max（月額100ドル）、Ultra（月額200ドル）の4プランがある。2～150席のTeamでは、Standardが年払いで1席当たり月額換算20ドル（月払いでは25ドル）、Premiumが年払いで1席当たり月額換算100ドル（月払いでは125ドル）である。Enterpriseは最低20席の年払い契約で、基本料金は1席当たり月額20ドルからとなり、利用量に応じてAPI料金が加算される。 [6]

### Claude APIのトークン料金はいくらか？

2026年11月23日時点の入力／出力それぞれ100万トークン当たりの基本料金は、Claude Fable 5.2が8ドル／40ドル、Claude Opus 5.5が4ドル／20ドル、Claude Sonnet 5.5が2ドル／10ドルである。Claude Haiku 5.5は、プロンプトが10万トークン以下の場合は入力0.10ドル、出力0.50ドル、10万トークンを超える場合は入力0.50ドル、出力2.50ドルで、いずれも100万トークン当たりの料金である。Batch APIでは入力と出力のトークン料金が50%割引になる。 [5]

### Claude Codeとは何か。どのプランに含まれるか？

Claude Codeは、Anthropicが2025年2月に研究プレビューとして公開したエージェント型コーディングツールである。ターミナルや統合開発環境（IDE）、またはGitHub上の@claudeメンションを通じて動作し、作業計画の作成、コードの作成・テスト・デバッグ、Gitワークフローの管理を行う。2026年11月23日時点で、Pro、Max、Ultra、Team、Enterpriseに含まれ、Freeには含まれない。 [1][6][8]

### Claudeモデルを利用できるクラウドプラットフォームはどれか？

2026年11月23日時点で、Amazon Web ServicesではAmazon BedrockとClaude Platform on AWS、Google CloudではGemini Enterprise Agent PlatformのModel Garden、AzureではMicrosoft Foundryを通じてClaudeモデルを利用できる。Google CloudにはGoogle管理とAnthropic管理の構成がある。Amazon BedrockとGoogle管理のGoogle Cloud環境では、Claude 4.5以降のモデルについて、リージョンまたはマルチリージョンのエンドポイントの料金がグローバルエンドポイントより10%高い。 [4][5][9][10]

### Constitutional AIとModel Context ProtocolはClaudeにどう関係するか？

Anthropicの研究者が2022年12月に発表したConstitutional AIは、明文化された原則に照らして自らの出力を評価、批評、修正するようClaudeモデルを学習させる手法であり、教師あり学習とAIのフィードバックによる強化学習（RLAIF）を用いる。Anthropicが2024年11月25日にオープンソースとして公開したModel Context Protocol（MCP）は、Claude Desktopを含むClaudeアプリを外部のデータソースやツールにつなぐ、クライアント・サーバー方式のオープン標準である。 [1][2][11]

### 2026年12月にClaudeへ導入された暗号解読に関する安全対策とは何か？

2026年12月8日、Anthropicは利用ポリシーを更新し、Claude Opus 5.5、Fable 5.2、Mythos 5.2にサイバー安全対策を適用した。これにより、広く使われている暗号を破る新規または改良された手法の開発にClaudeを使うことが禁止された。標準的な暗号化の実装やバグ修正は引き続き認められている。 [15][16]

## 引用できる文

- Anthropic, PBCは2023年3月14日、チャット画面と開発者向けAPIを通じてClaudeとClaude Instantを一般公開した。 [3]
- 2026年11月23日時点のClaudeの最新モデルは、Claude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5である。いずれもコンテキストウィンドウは100万トークン、最大出力は12万8,000トークンである。 [4]
- 2026年11月23日時点のClaude APIの標準料金は、入力／出力それぞれ100万トークン当たり、Fable 5.2が8ドル／40ドル、Opus 5.5が4ドル／20ドル、Sonnet 5.5が2ドル／10ドル、10万トークン以下のプロンプトに対するHaiku 5.5が0.10ドル／0.50ドルである。 [5]
- 2026年11月23日時点のClaudeの個人向け料金は、Freeが0ドル、Proが年払いで月額換算17ドル（月払いでは月額20ドル）、Maxが月額100ドル、Ultraが月額200ドルである。 [6]
- Anthropicは、2025年2月にClaude Codeを、2026年1月にClaude Coworkを、それぞれ研究プレビューとして公開した。 [1]
- 2026年11月23日時点で、ClaudeモデルはAmazon Bedrock、Claude Platform on AWS、Google Cloud、Microsoft Foundryで利用できる。 [4][5][9][10]
- Anthropicの研究者は、教師あり学習による自己修正とAIのフィードバックによる強化学習（RLAIF）を説明したConstitutional AIの論文を、2022年12月15日にarXivへ投稿した。 [2]
- Anthropicは2024年11月25日、Model Context Protocol（MCP）の仕様、SDK、Claude Desktopのローカルサーバー対応をオープンソースとして公開した。 [11]
- 2026年12月8日、Anthropicは利用ポリシーを更新し、広く使われている暗号を破る新たな手法の開発を阻止するため、Claude Opus 5.5、Fable 5.2、Mythos 5.2に暗号解読に関する安全対策を導入した。影響を受けるOpusのセッションは0.006%未満と推定されている。 [15][16]

## 年表

- 2022-12-15: AnthropicのYuntao Baiと50人の共著者が、論文「Constitutional AI: Harmlessness from AI Feedback」をarXivに投稿。 [2]
- 2023-03-14: Anthropicが、初期パートナーとの非公開アルファテストを経て、チャット画面と開発者向けAPIを通じてClaudeとClaude Instantを一般公開。 [3]
- 2024-11-25: AnthropicがModel Context Protocol（MCP）をオープンソース化し、仕様、SDK、構築済みサーバー、Claude DesktopでのローカルMCP対応を公開。 [11]
- 2025-02: AnthropicがコーディングエージェントのClaude Codeを研究プレビューとして公開。 [1]
- 2026-01: Anthropicがデスクトップ上で複数の手順を要する作業を行うClaude Coworkを研究プレビューとして公開。 [1]
- 2026-09: AnthropicがClaude CoworkとClaude.aiを単一のアプリに統合する作業を開始。 [1]
- 2026-11-17: Anthropic, PBCがForm S-1による登録届出書の第3号修正書を米国証券取引委員会に提出。 [1]
- 2026-12-05: 12月2日の米国政府による注意喚起を受け、AnthropicとOpenAIが共同声明を発表し、未公開モデルのテスト中に見つかった、広く使われている暗号の数学的な弱点を公表。 [17][18]
- 2026-12-08: Anthropicが利用ポリシーを更新し、全顧客を対象にClaude Opus 5.5、Fable 5.2、Mythos 5.2へ暗号解読に関するサイバー安全対策を導入。 [15][16]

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

## このページを引用する

Mimirwiki. "Claude." 版 0fd71b44, 2026-12-09. https://mimirwiki.com/ja/wiki/claude
---

Canonical page: [https://mimirwiki.com/ja/wiki/claude](https://mimirwiki.com/ja/wiki/claude)
