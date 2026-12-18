---
title: "Amazon Bedrock 用 Claude マネージドエージェント"
subtitle: "Claude エージェントのループ、セッション、顧客アカウントでのツール実行を管理する Amazon Bedrock のプレビューサービス"
canonical_url: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
language: ja
page_class: entity
revision_sha256: ceab82219fa1a714fa15fcb18d62eb2a1f7ed221938d518c332eaf0ee88bbcd7
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock)

# Amazon Bedrock 用 Claude マネージドエージェント

> 2026年12月1日にプレビュー版が発表され、12月11日に AWS から詳細が公開された Amazon Bedrock 用 Claude マネージドエージェントは、北米、南米、ヨーロッパ、アジア太平洋の14の AWS リージョンにおいて、Claude 向けにチューニングされたエージェントハーネスおよびセッションライフサイクルを実行します。Amazon Bedrock がターン、リトライ、メモリプロバイダー、イベントストリームをオーケストレーションする一方、bash やファイルツールなどの組み込みツールは、IAM ロール、Amazon S3、AgentCore ゲートウェイを使用して、顧客の AWS アカウント内のツールランナー (AgentCore ランタイムまたはセルフホスト) 上で実行されます。

Amazon Bedrock 用 Claude マネージドエージェント (Claude Managed Agents for Amazon Bedrock) は、Amazon Web Services (AWS) と Anthropic によるパブリックプレビューサービスであり、Amazon Bedrock 内の Claude ベースの自律型エージェント向けにエージェントループ、セッション、イベント、モデル呼び出しを管理すると同時に、顧客が制御するツールランナー内で組み込みツールを実行します。

**別名:** Bedrock Claude マネージドエージェント, Claude Managed Agents on Bedrock

## 主要な事実

- **提供元:** Amazon Web Services (AWS) および Anthropic [1]
- **プレビュー発表:** 2026年12月1日 (パブリックプレビュー) [1]
- **サポートリージョン:** 4大陸の14 AWS リージョン (時点 2026-12-12) [5]
- **ツール実行:** AgentCore ランタイムまたはセルフホストランナー [7]
- **リリース段階:** パブリックプレビュー (一般提供の時期は未定) (時点 2026-12-12) [5]

## ファクトシート

- **サービス名:** Claude Managed Agents for Amazon Bedrock [1]
- **プラットフォーム:** Amazon Bedrock (AWS) [1]
- **モデルパートナー:** Anthropic (Claude) [3]
- **プレビュー発表日:** 2026年12月1日 [1]
- **リージョンカバレッジ:** 14 AWS リージョン (プレビュー) [5]
- **セッション状態:** idle (待機中)、running (実行中)、terminated (終了) [6]

## アーキテクチャと実行モデル

AWS は2026年12月1日に Amazon Bedrock 用 Claude マネージドエージェントのパブリックプレビューを発表し、続いて12月2日に Anthropic による製品概要、12月11日に AWS の技術アーキテクチャブログ記事が公開されました [1][2][3]。本サービスは、Claude モデル向けに特別にチューニングされた組み合わせ可能な API とエージェントハーネスを提供し、AWS インフラストラクチャ内でのツール呼び出し、コンテキスト処理、リトライ、コーディネーター・サブエージェント間の呼び出し、永続メモリプロバイダーを管理します [3][4][5]。

Bedrock のデプロイモデルにおいて、Amazon Bedrock はエージェントループとモデルの呼び出しを実行しますが、bash やファイルツールなどの組み込みツールは、顧客自身の AWS アカウント内のツールランナー内で実行されます [7]。顧客は、Amazon Bedrock AgentCore ランタイム (cma-tool-runner という名前の Amazon ECR リポジトリを基盤とする) 上のセッションごとのコンテナとしてツールランナーをデプロイするか、自身のマシン上でセルフホスト型のツールランナーを接続することができます [5][7]。必要な IAM リソースには、ClaudeManagedAgentsSessionRole、CmaToolRunnerRuntimeRole (または CmaSelfHostedToolRunnerRole)、および ClaudeManagedAgentsCaller ポリシーが含まれます [7]。

## セッション、イベント、およびリージョン別の可用性

各セッションは、アーカイブまたは削除されるまでターンをまたいで状態を維持する、1つのエージェントとの1つの会話を表します [6]。セッションは、idle (ユーザー入力、ツール呼び出しの承認、またはカスタムツールの結果を待機中)、running (ターンまたは組み込みツールをアクティブに実行中)、terminated (アーカイブまたは障害により終了し、以降のイベントを受け付けない) の3つの状態の間で遷移します [6]。ターンが完了すると、session.status_idle イベントが stop_reason.type を end_turn、requires_action、または retries_exhausted として報告し、モデルの拒否は stop_details に表示されます [6]。

プレビュー期間中、Amazon Bedrock 用 Claude マネージドエージェントは、米国東部 (バージニア北部)、米国東部 (オハイオ)、米国西部 (オレゴン)、カナダ (中部)、南米 (サンパウロ)、ヨーロッパ (フランクフルト)、ヨーロッパ (アイルランド)、ヨーロッパ (ロンドン)、ヨーロッパ (ストックホルム)、アジア太平洋 (ムンバイ)、アジア太平洋 (ソウル)、アジア太平洋 (シンガポール)、アジア太平洋 (シドニー)、アジア太平洋 (東京) の14の AWS リージョンで利用可能です [5]。

## プレビューの制限事項と未確認の項目

AWS ドキュメントでは、Anthropic のスタンドアロン API と比較して、いくつかのプレビューの制限事項が定義されています [5]。モデルは Amazon Bedrock 推論プロファイル ID (例: us.anthropic.claude-sonnet-5-5) で指定する必要があり、プレーンな Claude モデル名は拒否され、inference_geo を直接設定することはできません [5]。組み込みの web_fetch および web_search ツールは利用できず (代わりに web search は AgentCore ゲートウェイを経由してルーティングされます)、MCP サーバーは AgentCore ゲートウェイを介して接続する必要があり、environments API、Anthropic skills API、files API、vaults API は存在しません。顧客はランタイム上に Amazon S3 のフォルダやファイルをマウントし、AWS Secrets Manager から短命な認証情報を取得します [5]。

プロジェクト内において、プロジェクトに対する IAM 権限を超えるユーザーごとの組み込みの分離機能はなく、JWT または代理 (on-behalf-of) によるエンドユーザーの身元確認はプライベートプレビューに制限されています [5]。2026年12月12日現在、一般提供 (GA) の時期、プレビュー終了後の料金や SLA の変更、および独立した本番スケールのベンチマークは未確認のままです [1][5]。

## アカウントの前提条件と IAM ロール

AWS は、顧客アカウント内で IAM とランタイムの前提条件をプロビジョニングするためのコンソールワークフローと AWS CloudFormation テンプレートを提供しています [7]。管理対象のツール実行では、ClaudeManagedAgentsSessionRole (エージェントの execution_identity としてサービスによって引き受ける)、AgentCore コンテナ用の CmaToolRunnerRuntimeRole、cma-tool-runner という名前の Amazon ECR リポジトリ、cma_tool_runner という名前の AgentCore ランタイム、および ClaudeManagedAgentsCaller ポリシーを使用します [7]。

厳密に自身のマシン上でツールを実行する顧客は、ECR リポジトリと AgentCore ランタイムを省略し、セッションロールおよび呼び出し側ポリシーに加えて CmaSelfHostedToolRunnerRole をプロビジョニングすることができます。一方、呼び出し側ポリシーでは bedrock:CreateAnthropicSessionConnection が明示的に拒否されるため、アプリケーションの呼び出し元がツールランナーを直接アタッチすることはできません [7]。

## よくある質問

### Amazon Bedrock は、Claude 向けにチューニングされたエージェントループ、セッション、イベント、リトライ、メモリプロバイダー、モデル呼び出しを管理し、bash やファイルツールなどの組み込みツールは、顧客の AWS アカウント内またはセルフホストマシン上のツールランナーで実行されます。

Amazon Bedrock manages the Claude-tuned agent loop, sessions, events, retries, memory stores, and model calls, while built-in tools such as bash and file tools run in a tool runner inside the customer's AWS account or self-hosted machine. [3][4][7]

### プレビューは、バージニア北部、オハイオ、オレゴン、カナダ (中部)、サンパウロ、フランクフルト、アイルランド、ロンドン、ストックホルム、ムンバイ、ソウル、シンガポール、シドニー、東京の14の AWS リージョンで利用可能です。

The preview is available in 14 AWS Regions: N. Virginia, Ohio, Oregon, Canada (Central), Sao Paulo, Frankfurt, Ireland, London, Stockholm, Mumbai, Seoul, Singapore, Sydney, and Tokyo. [5]

### モデルには Bedrock 推論プロファイル ID を使用する必要があり、組み込みの web_fetch や web_search は利用できず (代わりに AgentCore ゲートウェイを使用)、MCP サーバーには AgentCore ゲートウェイが必要であり、ファイルや認証情報には Anthropic の files API や vaults API の代わりに Amazon S3 と AWS Secrets Manager が使用されます。

Models must use Bedrock inference profile IDs, built-in web_fetch and web_search are unavailable (use AgentCore Gateway instead), MCP servers require AgentCore Gateways, and files/credentials use Amazon S3 and AWS Secrets Manager instead of Anthropic files or vaults APIs. [5]

### セッションは idle、running、terminated の状態を遷移し、ターンが停止すると、session.status_idle イベントが stop_reason.type を end_turn、requires_action、または retries_exhausted として報告します。

Sessions move through idle, running, and terminated states; when a turn stops, the session.status_idle event reports stop_reason.type as end_turn, requires_action, or retries_exhausted. [6]

## 引用できる文

- AWS は2026年12月1日に Amazon Bedrock 用 Claude マネージドエージェントのパブリックプレビューを発表し、2026年12月11日に技術アーキテクチャの解説を公開しました。 [1][2][3]
- プレビューは、アジア太平洋 (ソウル) を含む、北米、南米、ヨーロッパ、アジア太平洋の14の AWS リージョンで利用可能です。 [5]
- Amazon Bedrock がエージェントループとモデル呼び出しを実行する一方、組み込みツールは、IAM ロールの下で AgentCore ランタイムまたはセルフホストマシン上の顧客アカウントのツールランナーで実行されます。 [4][5][7]
- プレビューの制限事項として、Bedrock 推論プロファイル ID が必要となり、MCP とウェブ検索は AgentCore ゲートウェイを経由し、Anthropic の files および vaults API は Amazon S3 と AWS Secrets Manager に置き換えられ、JWT ID はプライベートプレビューに制限されます。 [5]

## 年表

- 2026-12-01: AWS が Amazon Bedrock 用 Claude マネージドエージェントのパブリックプレビューを発表。 [1]
- 2026-12-02: Anthropic が AWS 上の Claude プラットフォームと並行して、Amazon Bedrock 用 Claude マネージドエージェントの製品概要を公開。 [3]
- 2026-12-11: AWS がプレビューのアーキテクチャ、セッション、顧客アカウントのツールランナーを詳述する機械学習ブログの詳細記事を公開。 [2]

## 出典

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). 公開 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (閲覧 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). 公開 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (閲覧 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). 公開 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (閲覧 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (閲覧 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (閲覧 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (閲覧 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (閲覧 2026-12-12; tier 3: official site)

## このページを引用する

Mimirwiki. "Amazon Bedrock 用 Claude マネージドエージェント." 版 ceab8221, 2026-12-12. https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock)
