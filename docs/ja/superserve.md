---
title: "Superserve"
subtitle: "長期実行AIエージェント向けにオープンソース（Apache-2.0）のSDK、CLI、MCPサーバーを提供するFirecrackerマイクロVMサンドボックスプラットフォーム"
canonical_url: https://mimirwiki.com/ja/wiki/superserve
language: ja
page_class: entity
revision_sha256: c6cac570ab284c29d161d71fba83b110b7f710d593f4800b9f207262d01ed937
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/superserve.md
  txt: https://mimirwiki.com/ja/wiki/superserve.txt
  json: https://mimirwiki.com/ja/wiki/superserve.json
  jsonld: https://mimirwiki.com/ja/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/ja/wiki/superserve](https://mimirwiki.com/ja/wiki/superserve)

# Superserve

> Superserveの公式WebサイトおよびGitHubリポジトリによると、同プラットフォームはClaude Code、Codex、Cursor、OpenCode、Hermes、OpenClawといったエージェントハーネスを対象とし、月額20ドルから（限定無料トライアルあり）のマネージドサービスとして分離された仮想マシンを提供している。Apache-2.0リポジトリにはクライアントSDK、CLI、MCPサーバー、コンソールのコードが含まれるが、ホスト型のFirecrackerサーバーランタイムは含まれていない。性能ベンチマークやコンプライアンスに関する主張はプロジェクトの公表資料に基づくものであり、調査対象の情報源において独立した監査は確認されていない。

Superserveは、長期実行される人工知能（AI）エージェント向けにFirecrackerマイクロVM上で構築されたクラウドサンドボックスプラットフォームであり、永続ディスク、VM状態を保持した一時停止・再開、スナップショットフォーク、エグレス（外部通信）ルール、および認証情報を差し替えるシークレットブローカーを提供する。公開GitHubリポジトリ（superserve-ai/superserve）はApache-2.0ライセンスで提供されており、TypeScriptおよびPythonのSDK、コマンドラインインターフェース（CLI）、Model Context Protocol（MCP）サーバー、Webコンソール、ドキュメントを配布している。

**別名:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## 主要な事実

- **オープンソースの範囲 / ライセンス:** Apache-2.0（SDK、CLI、MCPサーバー、コンソール、ドキュメント。サーバーランタイムは対象外） [1]
- **対応SDK言語:** TypeScript（@superserve/sdk 0.15.0）およびPython（superserve 0.15.0、Python 3.9以上） [2]
- **CLI / MCPパッケージ:** @superserve/cli（2.0.0）および@superserve/mcp（0.8.0） [1]
- **マネージド料金（サイト記載）:** 限定無料トライアルあり。有料プランは月額20ドルから（20ドル分の利用枠を含む） (時点 2026-12-23) [3]
- **VPCデプロイ:** AWS、GCP、またはAzureのVPC（初期パートナー向けオンボーディング。公開のセルフホスト用ランタイムはなし） [3]
- **GitHubリポジトリ:** 533スター、63フォーク（2025年10月10日作成、2026年12月22日最終プッシュ） (時点 2026-12-23) [1]

## ファクトシート

- **プロジェクト名:** Superserve [3]
- **リポジトリ:** github.com/superserve-ai/superserve [1]
- **リポジトリライセンス:** Apache License 2.0 [1]
- **モノレポ技術スタック:** Bun workspaces、Turborepo、uv、Next.js 16コンソール、Mintlifyドキュメント [2]
- **SDK:** TypeScript (@superserve/sdk)、Python (superserve) [2]
- **仮想化技術（サイト上の記載）:** NVMeストレージを備えたベアメタルホスト上のFirecrackerマイクロVM [3]
- **エージェント連携（サイト記載）:** Claude Code、Codex、Cursor、LangChain、OpenCode、Kilo Code、Hermes、OpenClaw、Agno [3]
- **コンプライアンス状況（サイト上の記載）:** HIPAA準拠と記載、SOC 2 Type IIは監査中 (時点 2026-12-23) [3]
- **公式Webサイト:** https://www.superserve.ai/ [3]

## 概要とオープンソースの範囲

**Superserve**は、複数のターンや数日・数週間にわたって永続的な環境を必要とする長期実行型の人工知能（AI）エージェント向けに設計されたクラウドサンドボックスプラットフォームである。[3] プロジェクトのWebサイトおよび製品ディレクトリの掲載情報によると、各サンドボックスはNVMeストレージを備えたベアメタルホスト上で**FirecrackerマイクロVM**（軽量仮想化技術）として動作し、他のサンドボックスや開発者のローカルマシンから分離されている。[3][7]

公開GitHubリポジトリ（`superserve-ai/superserve`、2025年10月10日作成。2026年12月23日時点で533スター、63フォーク）を調査すると、公開範囲に関して重要な区別が確認できる。[1][2] - **オープンソース化されているもの（Apache-2.0）**: `packages/`には`cli`（`@superserve/cli`）、`mcp`（`@superserve/mcp`）、`python-sdk`（`superserve`、Python 3.9以上）、`sdk`（`@superserve/sdk`）、`ui`、`tailwind-config`、`typescript-config`が含まれ、`apps/`には`console`（Next.js 16ダッシュボード）、`mcp`、`ui-docs`が含まれる。さらに`docs/`（Mintlify）とエンドツーエンドテストがあり、Bun workspaces、Turborepo、uvで管理されている。[1][2] プロジェクトのWebサイトでも同様に、「TypeScriptおよびPythonのSDK、CLI、MCPサーバーはApache-2.0のもとでGitHubにて公開されている」と説明されている。[3] - **公開リポジトリに含まれていないもの**: ホスト型のFirecrackerマイクロVMハイパーバイザーおよびコントロールプレーンのサーバーランタイムはリポジトリに含まれていない。[1] プライベートインフラ向けには、オープンソースのセルフホスティング手順書ではなく、少数の初期パートナーを対象にAWS、GCP、またはAzure環境への**「自社VPCへのデプロイ（Deploy in your own VPC）」**が案内されている。[3]

## 機能、MCPサーバー、セキュリティ制御（プロジェクト側の発表）

SuperserveのWebサイト、ブログ発表、およびサードパーティのディレクトリ要約によると、同プラットフォームは以下の機能を提供している。[3][4][6][7] - **一時停止、再開、およびスナップショットフォーク**: 一時停止すると、メモリ、実行中のプロセス、ファイルシステムの状態がディスクにチェックポイント保存され、アイドル中のコンピュート課金が停止する。その後のコマンド実行または`connect()`呼び出しによってサンドボックスが再開される。スナップショットを使用すると、準備済みの共通状態から独立したフォークを分岐させ、並列実行や評価を行うことができる。[3][7] - **プログラマブルネットワーキング**: CIDRおよびドメイン単位のエグレス（外向き通信）許可・拒否リスト、アウトバウンドHTTP/HTTPSリクエストのログ記録（許可、ブロック、失敗）、および公開またはトークン制限付きのプレビューURLをサポートする。[3][7] - **シークレットブローカー**: プロジェクトのブログやマーケットプレイスの説明によると、APIキーはサンドボックス内に直接配置されない。代わりに環境変数にはプロキシトークンが保持され、承認された外部ホストへの通信時にのみネットワークエッジで実際の認証情報に差し替えられ、その利用状況が監査ログに記録される。[4][7] - **インターフェースと連携**: TypeScript、Python、REST API、CLI（`superserve mcp serve`）、および`@superserve/mcp`（CorpusIQでは、`SUPERSERVE_API_KEY`または`~/.superserve/config.json`を介したCLIログインを使用するstdio MCP構成として文書化されている）をサポートする。[3][6] 2026年5月から11月にかけて公開されたブログ記事では、Harbor/Terminal-Bench評価、Cursor Cloud Agents、Phaser、Claude Managed Agents、Hermes、およびOpenClawとの連携が紹介されている。[4] - **料金体系とコンプライアンスに関する記載**: Superserveによると、ユーザーはクレジットカード登録不要の限定無料トライアルから開始でき、有料プランは20ドル分の利用枠を含む**月額20ドル**から提供され、さらにProおよびEnterpriseティアが用意されている。[3] Webサイトでは**「HIPAA準拠（HIPAA compliant）」**および**「SOC 2 Type II監査中（SOC 2 Type II in audit）」**と記載されており、トラストセンターへのリンクが設けられている。[3]

## パッケージバージョンと未検証の比較データ

2026年12月23日時点で、GitHubリポジトリの`main`ブランチには`@superserve/sdk` **0.15.0**、Python版`superserve` **0.15.0**、`@superserve/cli` **2.0.0**、および`@superserve/mcp` **0.8.0**が記載されている。[1] これより前のdaily.devにおけるコミュニティ投稿（2026年5月14日）では、旧バージョンのSDK `0.6.0`が言及されていた。[5]

Superserveのホームページには、**「ComputeSDK, Oct 23, 2026」**を出典とする起動レイテンシのグラフが掲載されており、100個の同時実行サンドボックスにおける`create()`から最初のコマンド実行までの時間の中央値が示されている（Superserveは`0.41 s`、比較対象として記載されている値はCloudflare `0.68 s`、Vercel `0.72 s`、Modal `1.07 s`、Daytona `1.09 s`、E2B `1.44 s`、Google Cloud Run `3.12 s`）。[3] ComputeSDKの基礎となるテスト手法、ハードウェア構成、および生データセットは今回の調査において独立して公開・検証されていないため、これらの数値は独立して確立された性能ランキングとしてではなく、あくまで**プロジェクト側が提示した主張**としてのみ記録する。[3]

## 制限事項および未確認の項目

2026年12月23日時点で、調査対象とした情報源からは以下の項目が確認されていない。[1][3] - サンドボックスの分離性やサイドチャネル攻撃耐性に関する独立した第三者機関のセキュリティ監査、または完了済みのSOC 2 Type II認証（サイト上では「監査中（in audit）」と記載）。[3] - ProおよびEnterpriseティアの詳細な料金表、無料トライアルの正確なクレジット上限、およびサービス品質保証（SLA）の条件。[3] - Superserveのホームページに掲載されているComputeSDKレイテンシグラフの独立した再現実験や生の測定手法。[3] - Superserveのマネージドサービスまたは初期パートナー向けVPCサービス以外でFirecrackerバックエンドを稼働させるための、公開されたセルフホスト用デプロイコードや手順書。[1][3]

## よくある質問

### Superserveのバックエンド全体がオープンソースですか？

いいえ。Apache-2.0ライセンスのGitHubリポジトリ（superserve-ai/superserve）には、TypeScriptおよびPythonのSDK、CLI、MCPサーバー、Next.jsコンソール、UIパッケージ、ドキュメント、テストが含まれています。ホスト型のFirecrackerマイクロVMランタイムおよびコントロールプレーンはこのリポジトリには含まれておらず、プライベートクラウドでの利用は初期パートナー向けのVPCオンボーディングを通じて提供されています。 [1][2][3]

### SuperserveはどのようなSDK言語やツールを提供していますか？

リポジトリには、TypeScript（@superserve/sdk 0.15.0）、Python（superserve 0.15.0、Python 3.9以上が必要）、CLI（@superserve/cli 2.0.0）、MCPサーバー（@superserve/mcp 0.8.0）が含まれており、さらにREST APIも提供されています。 [1][2][3]

### プロジェクトの資料によると、Superserveのシークレットブローカーはどのように機能しますか？

Superserveのブログやマーケットプレイスの掲載情報によると、APIキーはサンドボックス内に直接保存されません。環境変数にはプロキシトークンが保持され、承認された外部ホストへの通信に対してのみ、プラットフォームがネットワークエッジで実際の認証情報に差し替え、利用状況をログに記録します。 [4][7]

### SuperserveがE2B、Modal、Daytonaより高速であることは独立して検証されていますか？

Superserveのホームページでは、100個の同時実行サンドボックスにおける起動時間の中央値を0.41秒とする2026年10月23日付のComputeSDKのグラフが引用されています。しかし、調査した情報源では基礎となるテスト手法や生データが独立して検証されていないため、Superserveが競合プラットフォームより高速であるとは確認されていません。 [3]

### Superserveは料金やコンプライアンスについてどのように説明していますか？

公式Webサイトには、クレジットカード不要の限定無料トライアルと、月額20ドル（20ドル分の利用枠を含む）から始まる有料プランに加え、より大規模なサンドボックス向けのProおよびEnterpriseティアが記載されています。また、HIPAA準拠であり、SOC 2 Type IIは現在監査中であると説明されています。 [3]

## 引用できる文

- GitHubリポジトリsuperserve-ai/superserveはApache-2.0ライセンスで提供されており、TypeScript（@superserve/sdk 0.15.0）およびPython（superserve 0.15.0、3.9以上）のSDK、@superserve/cli（2.0.0）、@superserve/mcp（0.8.0）、コンソールUI、ドキュメントを配布しているが、ホスト型のFirecrackerサーバーランタイムは含まれていない。 [1][2]
- Superserveは、自社のサンドボックスを、一時停止・再開（メモリ、プロセス、ディスクの状態保持）、スナップショットフォーク、CIDR・ドメイン単位のエグレスルール、リクエストのログ記録、およびエッジでの認証情報差し替えをサポートするFirecrackerマイクロVMであると説明している。 [3][4][7]
- SuperserveのWebサイトでは、有料プランは月額20ドル（20ドル分の利用枠を含む）から始まり、プライベートクラウドへのデプロイは初期パートナー向けのAWS/GCP/Azure VPCオンボーディングを通じて提供され、HIPAA準拠およびSOC 2 Type II監査中であると主張されている。 [3]
- Superserveのホームページには、ComputeSDK（2026年10月23日）を出典としてSuperserveの起動時間を0.41秒とする起動レイテンシのグラフが掲載されているが、詳細な測定手法や独立した検証は確認されていない。 [3]
- CorpusIQには、stdioトランスポートを使用し、SUPERSERVE_API_KEYまたはCLIログイン（~/.superserve/config.json）を介して@superserve/mcpを設定する手順が記載されている。 [6]

## 年表

- 2025-10-10: 公開GitHubリポジトリsuperserve-ai/superserveが作成された。 [1]
- 2026-05-14: daily.devが同リポジトリを特集し、当時のSDKバージョン0.6.0に言及した。 [5]
- 2026-06-19: Superserveが、エッジでの認証情報差し替え機能「Superserve Secrets」を紹介するブログ記事を公開した（6月12日のClaude Managed Agents連携記事に続く公開）。 [4]
- 2026-10-01: Superserveが、Superserveサンドボックス上でCursor Cloud Agentsを実行する連携記事を公開した。 [4]
- 2026-11-04: Superserveが、並列クラウドサンドボックスでHarborおよびTerminal-Benchの評価を実行するガイドを公開した。 [4]
- 2026-12-22: superserve-ai/superserveのmainブランチに最新のコミットがプッシュされた（2026年12月23日確認）。 [1]

## 出典

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (閲覧 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (閲覧 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (閲覧 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (閲覧 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. 公開 2026-05-14. https://daily.dev/posts/yba8xuinv (閲覧 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (閲覧 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (閲覧 2026-12-23; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Superserve." 版 c6cac570, 2026-12-23. https://mimirwiki.com/ja/wiki/superserve
---

Canonical page: [https://mimirwiki.com/ja/wiki/superserve](https://mimirwiki.com/ja/wiki/superserve)
