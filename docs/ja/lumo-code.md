---
title: "Lumo Code"
subtitle: "スイスに拠点を置くProtonが開発した、プライバシー重視のオープンソースのターミナル向けAIコーディングエージェント"
canonical_url: https://mimirwiki.com/ja/wiki/lumo-code
language: ja
page_class: entity
revision_sha256: 2c7e54809b3dcae733d706f8986d2b25a72612682be24dbe3c7cf38282e415ed
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/lumo-code.md
  txt: https://mimirwiki.com/ja/wiki/lumo-code.txt
  json: https://mimirwiki.com/ja/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/ja/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/ja/wiki/lumo-code](https://mimirwiki.com/ja/wiki/lumo-code)

# Lumo Code

> Lumo Codeは、Protonが2026年12月10日に発表したオープンソースのターミナル向けAIコーディングエージェントである。スイスとEUのインフラ、ゼロアクセス暗号化によるセッション同期、厳格な権限制御を特徴とする。既定のLumo 2.0 Maxに加え、外部APIキー（OpenAI、OpenRouter）やローカルサーバー（Ollama、LM Studio）に対応する。Lumo Ultraには月額50米ドル分のAPIクレジットが含まれる。

Lumo Codeは、スイスに拠点を置くProtonが2026年12月10日にOpenAI互換のLumo APIと同時に発表した、オープンソースのターミナル向けAIコーディングエージェントである。macOS、Windows、Linuxでプロジェクトのコードを読み取り、編集、テストでき、承認モード、署名によるセッション検証、暗号化されたアカウント同期を備える。

**別名:** Proton Lumo Code, ルモ・コード

## 主要な事実

- **開発元:** Proton AG（スイス） [1]
- **発表日:** 2026-12-10 [1]
- **対応プラットフォーム:** macOS、Windows、Linux（ターミナルおよびACP対応エディター） [1]
- **既定のモデル:** Lumo 2.0 Max（独自のAPIキーやローカルサーバーにも対応） [1]
- **権限モード:** ask（既定）、auto-edit、plan、yolo [5]

## ファクトシート

- **製品名:** Lumo Code [2]
- **開発元:** Proton AG（スイス） [1]
- **公開日:** 2026年12月10日 [1]
- **配布形態:** オープンソース（CLIインストーラー） [2]
- **インフラの所在地（Lumoモデル）:** スイスおよびEU [1]
- **組み込みプロバイダー:** lumo、openai、openrouter、ollama、lmstudio、mock [3]
- **付帯APIクレジット:** Lumo Ultraで月額50米ドル分 [1]
- **セッション検証:** Ed25519で署名したハッシュチェーン形式の記録（lumo verify） [7]

## Lumo Codeの概要と2026年12月の公開

スイスのプライバシー関連企業Protonは2026年12月10日、**Lumo Code**と**Lumo API**を発表し、社内向けの開発ツールをmacOS、Windows、Linux対応のオープンソースソフトウェアとして公開した。[1] Lumo Codeはプロジェクトディレクトリ内で動作し、ZedなどAgent Client Protocol（ACP）に対応するエディターからも利用できる。ファイルの読み取り、コードの編集、コマンドやテストの実行、`AGENTS.md`や`CLAUDE.md`からのプロジェクト指示の読み込みに対応し、Model Context Protocol（MCP）サーバーを介してGitHub、Slack、Jira、Sentry、Proton Mailなどの外部ツールに接続できる。[1] 同分野のエージェントには、[OpenAI Codex](https://mimirwiki.com/ja/wiki/openai-codex)、[Cursor](https://mimirwiki.com/ja/wiki/cursor)、[Sakana Code](https://mimirwiki.com/ja/wiki/sakana-code)などがある。

ProtonはLumo CodeとあわせてOpenAI互換のLumo APIを提供している。同社によると、**Lumo Ultra**には、Lumo Codeと独自のアプリケーションで共用できる**月額50米ドル分のAPIクレジット**が含まれる。[1][2]

## Lumo Codeのモデル提供元、プラン、暗号化

Protonによると、Lumoモデル（既定は`Lumo 2.0 Max`）へのリクエストはスイスとEUのインフラで処理され、モデルの学習には一切使用されない。クライアントとLumoの間の通信には、ProtonのU2Lエンドツーエンド暗号化が使われる。[1][3] 対応プラン（Lumo Ultra、Lumoの法人向けプラン、Proton Visionary）では、Protonアカウントで直接サインインできる。すべてのLumoプランで、`openai`や`openrouter`のような外部プロバイダーのAPIキーや、`ollama`や`lmstudio`のようなローカルサーバーを設定でき、オフラインの`mock`モードも利用できる。[3]

外部プロバイダーに送信されるリクエストにはU2L暗号化が**適用されず**、送信先のプライバシー規約が適用される。[3] 任意で有効にできる**プライバシーモード**は、メールアドレス、カード番号、キーなどの機密性の高い文字列を送信前に端末上でプレースホルダーに置き換え、応答を受け取ると元に戻す。[2][3]

## Lumo Codeの権限モードと承認が必要な操作

Lumo Codeはファイルの読み取りと書き込みを起動時のプロジェクトフォルダー内に制限する。4つの権限モードは`Shift+Tab`で順に切り替えられる。[1][5]

| モード | ファイルの読み取り | ファイルの編集 | コマンドの実行 |
| --- | --- | --- | --- |
| `ask`（既定） | 可 | 事前承認が必要 | 事前承認が必要 |
| `auto-edit` | 可 | 可 | 事前承認が必要 |
| `plan` | 可 | 不可 | 不可 |
| `yolo` | 可 | 可 | 可 |

Protonの文書によると、`yolo`モードでも、`a`（セッション中は許可）を押した後でも、`rm -rf`、`sudo`、`doas`、`curl ... | sh`、`git push --force`、`git reset --hard`、`git clean -fdx`、`git checkout .`、`dd`、`mkfs`、`chmod 777`など、リスクの高いコマンドには必ず承認が求められる。[5] セッションで外部コンテンツ（ウェブページ、MCPの実行結果、ウェブ検索結果、ネットワークコマンドの出力）を読み込むと、プロンプトインジェクションのリスクを抑えるため、セッションの残りの間は、シェルコマンドの実行、URLの取得、読み取り専用ではないMCP呼び出し、ファイルの編集の前に承認を求める。取得済みのページに記載されたリンクをそのまま使って取得する場合は、最大20回まで例外となる。[5] Protonは、コンテナ、仮想マシン（VM）、開発コンテナなどの隔離環境でLumo Codeを実行することを推奨している。[5]

## Lumo Codeのセッション、コードレビュー、署名の検証

ローカルのセッションログは`~/.lumo/sessions/<project>/`に**平文**で保存されるため、ユーザーのホームフォルダーに読み取り権限を持つ人なら誰でも閲覧できる。[6] Lumoアカウントにサインインしている場合、`--no-sync`、`LUMO_NO_SYNC=1`、`LUMO_API_KEY`のいずれかを使用していない限り、処理が完了したメッセージは端末上でプロジェクトキーを使って暗号化された後、アカウントに同期され、Lumoアプリから参照できる。8 KBを超えるツール出力は同期先では切り詰められるが、ローカルには全体が保存される。[6] セッションの再開（`lumo -c`、`lumo -r`）、分岐（`/fork`、`/rewind`）、実行中のローカルセッション間でのメッセージ交換（`/peers`）が可能である。[6]

`Ctrl+R`または`/review`を使うと、エージェントによる編集の差分を統合形式または左右分割形式で表示でき、該当行にコメントを付けたり変更を元に戻したりできる。[7] 各セッションでは、ハッシュで連結した記録をローカルのEd25519鍵（`~/.lumo/keys/device.ed25519`）で署名する。`lumo verify`または`/verify`で、関連するサブエージェントの記録や、書き込まれたファイルがエージェントの出力と引き続き一致しているかどうかも検証できる。[7]

## Lumo Codeに関する未確認事項

2026年12月20日時点で、ここで引用した技術仕様、暗号化方式、プランの詳細はすべて、Protonの公式ブログ、サポートページ、開発者向けガイドに基づいている。[1][2][3] Protonの暗号化に関する説明を検証した独立した第三者によるセキュリティ監査やプライバシー監査、競合エージェントと実際のコーディング品質を比較したベンチマーク、今後のプランの利用条件やAPIクレジットの区分が変更される可能性については、確認されていない。[1][3]

## よくある質問

### Lumo Codeとは何か？

Lumo Codeは、スイスに拠点を置くProtonが2026年12月10日にOpenAI互換のLumo APIと同時に公開した、オープンソースのターミナル向けAIコーディングエージェントである。macOS、Windows、Linuxで動作する。 [1]

### Lumo Codeのセッションは、ローカルと同期先でそれぞれどのように保存されるか？

ローカルのセッションログは、~/.lumo/sessions/<project>/ に平文で保存される。アカウントに同期されるデータは、アップロード前に端末上でプロジェクトキーを使って暗号化される。8 KBを超えるツール出力は同期先では切り詰められる。--no-sync、LUMO_NO_SYNC=1、LUMO_API_KEYのいずれかを使用すると、アカウントへの同期は無効になる。 [6]

### Lumo Codeがウェブページや外部MCPの出力を読み取るとどうなるか？

プロンプトインジェクションのリスクを抑えるため、セッションの残りの間は、auto-editやyoloモードでも、コマンドの実行、URLの取得、読み取り専用ではないMCPツールの呼び出し、ファイルの編集の前にユーザーの承認を求める。取得済みのページに記載されたリンクをそのまま使って取得する場合は、最大20回まで例外となる。 [5]

### lumo verifyはどのように検証するか？

各セッションでは、記録の各項目をハッシュで連結し、ローカルのEd25519鍵（~/.lumo/keys/device.ed25519）で署名する。lumo verifyを実行すると、記録の内容や順序が変更されていないか、関連するサブエージェントの記録に問題がないか、編集されたファイルがエージェントによる書き込み内容と引き続き一致しているかを確認できる。 [7]

## 引用できる文

- Protonは2026年12月10日、Lumo CodeとOpenAI互換のLumo APIを、macOS、Windows、Linux向けのオープンソースツールとして発表した。 [1]
- Lumo Ultraには、Lumo Codeと独自のアプリで共用できる月額50米ドル分のAPIクレジットが含まれる。対応プランではProtonアカウントで直接サインインできる。 [1][3]
- Protonによると、LumoモデルへのリクエストはスイスとEUで処理され、モデルの学習には使われず、U2L暗号化が適用される。外部プロバイダーへのリクエストには、各プロバイダーのポリシーが適用される。 [1][3]
- Lumo Codeには4つの権限モード（ask、auto-edit、plan、yolo）があり、rm -rf、sudo、git push --forceなど、破壊的な操作につながりうるコマンドの実行前には必ず承認を求める。 [5]
- ~/.lumo/sessions/<project>/ にあるローカルのセッションログは平文で保存される。アカウントに同期されるデータは端末上で暗号化され、同期先のツール出力は最大8 KBに制限される。 [6]
- 各セッションでは、ローカルのEd25519デバイス鍵で署名したハッシュチェーン形式の記録が保持され、lumo verifyで検証できる。 [7]
- 2026年12月20日時点で、独立したプライバシー監査、競合製品とのコーディング性能の比較ベンチマーク、今後のプラン変更については確認されていない。 [1][3]

## 年表

- 2026-12-10: Protonが、Lumo CodeとLumo APIをオープンソース製品として、Lumo Ultra（月額50米ドル分のAPIクレジット付き）とあわせて発表した。 [1]

## 出典

1. Lumo Code and API: Private AI for coding and building. Proton. 公開 2026-12-10. https://proton.me/blog/lumo-code-api (閲覧 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (閲覧 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (閲覧 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (閲覧 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (閲覧 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (閲覧 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (閲覧 2026-12-20; tier 3: official site)

## このページを引用する

Mimirwiki. "Lumo Code." 版 2c7e5480, 2026-12-20. https://mimirwiki.com/ja/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/ja/wiki/lumo-code](https://mimirwiki.com/ja/wiki/lumo-code)
