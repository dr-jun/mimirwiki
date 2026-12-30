---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS が OpenAI の Codex エージェントループを実行（プレビュー版）"
canonical_url: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
language: ja
page_class: entity
revision_sha256: e1b516bb9ae3ffb4a58a6e46e4959861313277b68af8f9299fd0aca4e5978d36
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) は、2026年12月28日に開始された AWS のプレビューサービスで、プレビュー期間中は BMA 個別の追加料金なしで OpenAI の Codex エージェントループを実行する。利用者は Bedrock 上での OpenAI モデルの推論料金と、エージェントが消費する AWS リソースの料金のみを支払う。会話の状態やモデル呼び出しは Amazon Bedrock 内部に留まり、コマンドやツールは利用者が管理するコンピューティング環境で実行される。開発者は OpenAI API キーの代わりに、AWS IAM 認証情報と SigV4 署名を使用して認証を行う。

Amazon Bedrock Managed Agents for OpenAI (BMA) は、2026年12月28日にプレビュー版として提供が開始された AWS のクラウドサービスであり、Amazon Bedrock 上で OpenAI ベースの AI エージェントを運用する。AI エージェントとは、タスクが完了するまで次のステップを自ら判断し、ツールをループ実行するプログラムである。

**別名:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## 主要な事実

- **提供開始とステータス:** 2026年12月28日に AWS がプレビュー版としてリリース [1]
- **マネージドエンジン:** OpenAI Agents API パス経由で OpenAI の Codex エージェントループを実行 [1]
- **プレビュー料金:** BMA の追加料金なし。OpenAI モデルの利用料と AWS リソース料金のみ支払い [2]
- **認証方式:** AWS IAM ロールおよび SigV4 署名（OpenAI API キーは不要） [2]
- **対応リージョン:** us-east-1、us-east-2、us-west-2、および ap-south-1（ムンバイ） [2]
- **プレビュー版の分離制限:** 同一の AWS アカウントおよびリージョン内におけるユーザー単位の分離は非対応 [4]

## ファクトシート

- **サービス名:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **提供元:** Amazon Web Services (AWS)（OpenAI のサードパーティモデルおよびハーネスを使用） [2]
- **リリース状況:** プレビュー版（2026年12月28日開始） [1]
- **エージェントハーネス:** OpenAI Codex エージェントループ [1]
- **API 形式:** /openai/v1/ 配下の OpenAI Agents API [2]
- **認証:** AWS IAM 認証情報および Signature Version 4 (SigV4) [2]
- **プレビュー対象リージョン:** us-east-1、us-east-2、us-west-2、ap-south-1 [2]
- **プレビュー料金:** BMA の追加料金なし。標準の Bedrock モデル料金および AWS リソース料金が適用 [2]
- **OpenAI とのデータ共有:** なし（OpenAI モデルは Amazon Bedrock 内で実行） [4]
- **セッション消去:** 削除時に即時アクセス不可となり、31日以内に完全消去 [4]
- **セルフホスト要件:** codex 0.154.0 以降（exec サーバー） [3]
- **リファレンスリポジトリ:** github.com/openai-on-aws/bedrock-managed-agents [5]

## Amazon Bedrock Managed Agents for OpenAI の概要

Amazon Bedrock Managed Agents for OpenAI (BMA) は、AWS が2026年12月28日にプレビュー版として導入したクラウドサービスである。[1] OpenAI モデル上に構築された AI エージェントを実行するため、開発チームは独自のエージェントループを作成したり、会話履歴を自前で保存したりする必要がない。[1][2]

BMA は、/openai/v1/ 配下の OpenAI Agents API をモデルにしたエンドポイントの背後で、OpenAI の Codex ハーネス（実行基盤）を動作させる。[1][2] AWS のサンプルワークフローでは、財務エージェントがモニターアーム400台分の発注書（16,000ドル）とサプライヤーからの請求書（18,400ドル）を照合する。[1] エージェントは2,400ドルの過剰請求を検出すると、支払いを保留して担当スタッフに通知する。[1] また AWS は、GitHub リポジトリ openai-on-aws/bedrock-managed-agents にて、実用的なリファレンステンプレートとサンプルを公開している。[2][5]

なお、Bedrock には類似した名称のサービスが他に2つ存在する。2026年12月1日からプレビュー提供されている Claude Managed Agents for Amazon Bedrock は、Anthropic の Claude モデルを実行するサービスである。[6][8] また、Amazon Bedrock AgentCore はエージェントのコマンドを実行し、ツールを接続する機能を提供する。[1][2]

## BMA 内で AWS が管理する機能

AWS はエージェントループ、モデル呼び出し、およびセッション履歴を Amazon Bedrock 上で運用するため、利用者のアプリケーションはツールやビジネスルールに集中できる。[1][2] 以下の表は、AWS が BMA 内で管理する6つの主要機能である。[1]

| 機能 | BMA の処理内容 |
| --- | --- |
| エージェントループ | タスクが終了するまで、モデルの呼び出し、要求されたツールの実行、結果のフィードバックを繰り返す |
| セッション保存 | 会話履歴を保存し、数時間後または数日後に作業を一時停止した箇所から再開できるようにする |
| コンテキスト圧縮 | 増大する会話を要約・圧縮し、モデルのコンテキストウィンドウ内に収める |
| サブエージェントのオーケストレーション | 有効化されている場合、独立した作業を並列のサブエージェントに分割する |
| ツール連携 | ツール呼び出しを利用者のコンピューティング環境、MCP サーバー、または AgentCore Gateway にルーティングする |
| ステアリング（実行制御） | ターンの途中でユーザーからの新しい指示を受け付けたり、実行中の処理をキャンセルしたりする |

チームは再利用可能なエージェント設定を BMA に保存することも、セッション開始時にインラインでエージェントを定義することもできる。[2] また、スキルと呼ばれる再利用可能な指示や、Model Context Protocol (MCP) ツールサーバーを各エージェントにアタッチすることも可能である。[1][2]

## コマンドとツールを実行する3つの選択肢

BMA はモデルとエージェントループを実行する。[2] 一方、コマンドとローカルツールは、利用者自身の AWS アカウント内、または利用者が管理するマシン上で実行される。[2] 利用者は以下の3つの選択肢から1つを選ぶ。[1][2]

| 選択肢 | 利用者が用意するもの | 最適な用途 |
| --- | --- | --- |
| なし（None） | 追加のコンピューティング設定は不要 | 会話のみのタスク、またはリモートツールのみを使用する場合 |
| セルフホスト（Self-hosted） | マシン、ワークスペース、ネットワーク、および Codex exec サーバー | 既存の開発者マシンやコンテナを活用するチーム |
| AgentCore Runtime | exec サーバーを実行する AgentCore Runtime コンテナ | 自身のアカウント内で AWS マネージドのコンピューティング環境を利用したいチーム |

セルフホストのマシンまたはコンテナを使用する場合、codex exec-server コネクタを提供する codex バージョン 0.154.0 以降が必要となる。[3] exec サーバーは BMA へのアウトバウンド接続を開き、サービス側からのインバウンド接続は一切受け付けない。[2]

## セキュリティ、データレジデンシー、およびプレビュー版のアクセス制限

アプリケーションは OpenAI API キーの代わりに、AWS IAM ロールの認証情報と Signature Version 4 (SigV4) 署名を使用して BMA に対する認証を行う。[1][2] AWS が Amazon Bedrock 内で OpenAI モデルをホストしているため、BMA がセッションデータやプロンプトを OpenAI に送信することはない。[4]

BMA は、利用者がセッションを削除するまで、会話の項目やイベントをセッションの AWS リージョン内で保管時に暗号化して保存する。[4] 保存されたレコードはデフォルトで AWS 所有キーによって暗号化されるが、アカウント側でカスタマーマネージドの AWS KMS キーを指定することもできる。[1][4] セッションを削除すると直ちにアクセスがブロックされ、28日目から完全な消去処理が始まり、31日以内に完了する。[4] AWS CloudTrail は BMA の管理 API 呼び出しを自動的に記録するが、セッションのデータイベントをログに記録するには高度なイベントセレクターが必要であり、CloudTrail データイベントの料金が別途発生する。[1][4]

プレビュー版には重要な制限が1つある。BMA は同一のアカウントおよびリージョン内でユーザーを分離しない。[4] 対象環境で BMA のセッションおよびエージェントに対する IAM 権限を持つユーザーは誰でも、他のユーザーが作成したものを含め、すべてのセッションと保存済みエージェントを閲覧、使用、削除できる。[4]

## 料金、対応リージョン、および前提条件

プレビュー期間中、AWS は BMA 自体に対する追加料金を請求しない。[2] 利用者は OpenAI モデルの推論に対して標準の Amazon Bedrock 料金を支払う。[2][7] また、アカウントには AgentCore Runtime、Amazon ECR、Amazon S3、CloudWatch Logs、ネットワークなど、エージェントが使用する AWS リソースの料金も請求される。[2] AWS は、一般提供（GA）開始時に BMA の料金体系が変更される可能性があるとしている。[2]

AWS は以下の4つのリージョンで BMA のプレビュー版を提供している。[2]

- 米国東部（バージニア北部、us-east-1）[2]
- 米国東部（オハイオ、us-east-2）[2]
- 米国西部（オレゴン、us-west-2）[2]
- アジアパシフィック（ムンバイ、ap-south-1）[2]

アジアパシフィック（ソウル）リージョンはプレビュー対象リージョンに含まれていない。[2] 利用を開始するには、対応リージョンの AWS アカウント、Bedrock における OpenAI モデルへのアクセス権、および2つの IAM ロールが必要である。[1][3] 利用者は、us.openai.gpt-5.4（米国のみ）や global.openai.gpt-5.6-luna（すべての商用リージョン）のように、地域プレフィックス付きの推論プロファイル ID を用いてモデルを指定する。[1][3] ムンバイリージョンにおいて、BMA は推論プロファイルのプレフィックスとして global と in のみを受け付ける。[3]

## よくある質問

### Amazon Bedrock Managed Agents for OpenAI とは何ですか？

Amazon Bedrock Managed Agents for OpenAI (BMA) は、2026年12月28日に開始された AWS のプレビューサービスであり、Amazon Bedrock 上で OpenAI の Codex エージェントループを実行します。AWS が会話の保存、ツールのルーティング、モデルの呼び出しを管理する一方、コマンドは利用者が管理するコンピューティング環境で実行されます。 [1][2]

### Amazon Bedrock Managed Agents for OpenAI の料金はいくらですか？

プレビュー期間中、AWS は BMA 個別の料金を請求しません。利用者は Amazon Bedrock の料金体系に基づく OpenAI モデルの利用料に加え、AgentCore Runtime、S3、CloudWatch Logs、ネットワークなどの AWS リソース料金を支払います。なお、AWS は一般提供開始時に BMA の料金が変更される可能性があるとしています。 [2][7]

### Amazon Bedrock Managed Agents を使用するのに OpenAI API キーは必要ですか？

いいえ、BMA の利用に OpenAI API キーは必要ありません。アプリケーションは AWS IAM ロールの認証情報と SigV4 を使用してリクエストに署名し、AWS はセッションデータを OpenAI と共有することなく Amazon Bedrock 内で OpenAI モデルを実行します。 [2][4]

### Amazon Bedrock Managed Agents はどこでコマンドやツールを実行しますか？

コマンドとローカルツールは、Bedrock のマネージドループの外部にある、利用者が管理する実行環境で動作します。チームは、リモートのみのタスク向けにローカル環境なしを選択するか、codex 0.154.0 以降を実行するセルフホストマシン、または Amazon Bedrock AgentCore Runtime コンテナを選択できます。 [1][2][3]

### Amazon Bedrock Managed Agents for OpenAI は一般提供されていますか？

いいえ、2026年12月時点で BMA は一般提供ではなくプレビュー段階にあります。AWS は米国東部（バージニア北部、us-east-1）、米国東部（オハイオ、us-east-2）、米国西部（オレゴン、us-west-2）、アジアパシフィック（ムンバイ、ap-south-1）の4リージョンでプレビューを提供しており、ソウルは対象に含まれていません。 [1][2]

### Bedrock Managed Agents for OpenAI と Bedrock 上の Claude Managed Agents の違いは何ですか？

Amazon Bedrock Managed Agents for OpenAI は、OpenAI の Codex エージェントループを使用して OpenAI モデルを実行します。一方、2026年12月1日からプレビュー提供されている Claude Managed Agents for Amazon Bedrock は、Anthropic の Claude モデルを実行します。 [1][6][8]

## 引用できる文

- AWS は2026年12月28日、Amazon Bedrock 上で OpenAI の Codex エージェントループを実行する Amazon Bedrock Managed Agents for OpenAI (BMA) をプレビュー版として開始した。 [1]
- BMA は /openai/v1/ 配下で OpenAI の Agents API に準拠したエンドポイントを公開し、OpenAI API キーではなく AWS IAM と SigV4 を用いて呼び出しを認証する。 [2]
- AWS はプレビュー期間中、BMA 個別の料金を請求せず、Bedrock 上での OpenAI モデルの推論料金と、AgentCore Runtime、ECR、S3、CloudWatch Logs、ネットワークなどの AWS リソース料金のみを利用者に請求する。 [2][7]
- BMA のプレビュー版は、us-east-1、us-east-2、us-west-2、および ap-south-1（ムンバイ）の4つの AWS リージョンで利用可能である。 [2]
- BMA は会話データを OpenAI に送信せずセッションの AWS リージョン内で暗号化して保持し、削除されたセッションを即座にアクセス不可にした上で、31日以内に消去を完了する。 [4]
- プレビュー版の BMA にはユーザー単位の分離機能がなく、同一アカウントおよびリージョン内で BMA のセッションとエージェントに対する IAM アクセス権を持つユーザーは、それらすべてを閲覧、使用、削除できる。 [4]
- BMA では地域プレフィックス付きの推論プロファイル ID が必須であり（ムンバイでは global. および in. プレフィックスのみ受け付け）、セルフホストの実行環境には codex 0.154.0 以降が必要となる。 [3]

## 年表

- 2026-12-01: AWS が Anthropic の Claude モデル向けの類似サービスである Claude Managed Agents for Amazon Bedrock のプレビューを発表。 [8]
- 2026-12-28: AWS が4つの AWS リージョンで Amazon Bedrock Managed Agents for OpenAI (BMA) のプレビュー提供を開始。 [1][2]

## 出典

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. 公開 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (閲覧 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (閲覧 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (閲覧 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (閲覧 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (閲覧 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. 公開 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (閲覧 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (閲覧 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). 公開 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (閲覧 2026-12-29; tier 3: official site)

## このページを引用する

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." 版 e1b516bb, 2026-12-29. https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai)
