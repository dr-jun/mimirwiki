---
title: "Little Snitch 7"
subtitle: "必要に応じて呼び出せる調査アシスタントを導入した、Objective DevelopmentのmacOS向けアプリケーションファイアウォール兼ネットワーク監視ツール"
canonical_url: https://mimirwiki.com/ja/wiki/little-snitch-7
language: ja
page_class: entity
revision_sha256: cb7490f5535c186827a157e60f1743f804b9d18e487faf5ff89401919536d802
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/little-snitch-7.md
  txt: https://mimirwiki.com/ja/wiki/little-snitch-7.txt
  json: https://mimirwiki.com/ja/wiki/little-snitch-7.json
  jsonld: https://mimirwiki.com/ja/wiki/little-snitch-7.jsonld
translations:
  en: https://mimirwiki.com/wiki/little-snitch-7
  ko: https://mimirwiki.com/ko/wiki/little-snitch-7
  zh: https://mimirwiki.com/zh/wiki/little-snitch-7
  es: https://mimirwiki.com/es/wiki/little-snitch-7
  de: https://mimirwiki.com/de/wiki/little-snitch-7
  fr: https://mimirwiki.com/fr/wiki/little-snitch-7
  pt: https://mimirwiki.com/pt/wiki/little-snitch-7
  ru: https://mimirwiki.com/ru/wiki/little-snitch-7
  it: https://mimirwiki.com/it/wiki/little-snitch-7
  hi: https://mimirwiki.com/hi/wiki/little-snitch-7
  ar: https://mimirwiki.com/ar/wiki/little-snitch-7
---

> Canonical page: [https://mimirwiki.com/ja/wiki/little-snitch-7](https://mimirwiki.com/ja/wiki/little-snitch-7)

# Little Snitch 7

> Little Snitch 7（バージョン7.0、ビルド8100）は、Objective Developmentが2026年12月7日に公開した、macOS 15.4からmacOS 27までに対応するアプリケーションファイアウォールである。接続アラートから呼び出せる調査アシスタントを追加し、EU域内のプロキシサーバーを経由して見慣れない接続先を解説する。キャッシュに情報がない場合はAnthropicを利用する。従来のステータスメニューは、操作可能なコントロールセンターに置き換えられた。

Little Snitch 7は、Objective Developmentが2026年12月7日に公開したmacOS向けアプリケーションファイアウォール兼ネットワーク監視ツールの第7メジャーバージョンである。アプリのネットワーク接続を表示し、ユーザーが独自のルールで通信を許可または拒否できる。

**別名:** Little Snitch 7.0, Objective Development Little Snitch

## 主要な事実

- **開発元:** Objective Development（オーストリア） [1]
- **公開日:** 2026年12月7日（バージョン7.0、ビルド8100） (時点 2026-12-08) [2]
- **対応するmacOS:** macOS 15.4から27まで（macOS 30まで対応予定） (時点 2026-12-08) [3]
- **セキュリティ更新:** 2031年12月末まで提供予定 (時点 2026-12-08) [3]
- **アップグレード方針:** 2026年4月1日以降に購入したライセンスは無償でアップグレード可能 (時点 2026-12-08) [3]

## ファクトシート

- **開発元:** Objective Development [1]
- **プラットフォーム:** macOS（15.4から27まで） [3]
- **最新リリース:** 7.0（ビルド8100、2026年12月7日） [2]
- **分類:** アプリケーションファイアウォール兼ネットワーク監視ツール [1]
- **接続アラートの新機能:** 必要に応じて呼び出せる調査アシスタント [2]
- **新しい操作画面:** 操作可能なコントロールセンター [2]
- **試用版・デモ:** 全機能を30日間試用可能。1回3時間のデモは繰り返し利用可能 [3]
- **公式ページ:** obdev.at/products/littlesnitch [1]

## Little Snitch 7の概要と対応環境

Little Snitch 7（バージョン7.0、ビルド8100）は、Little Snitch 6の後継としてObjective Developmentが2026年12月7日に公開した。[2][6] macOSの送受信通信を監視し、アプリが見慣れない接続を試みると接続アラートを表示する。ユーザーは、接続を許可または拒否する恒久ルールや一時ルールを作成できる。[1][2]

Objective Developmentのダウンロードページによると、Little Snitch 7.0はmacOS 27 Golden Gateで動作し、macOS 15.4から27までに対応する。macOS 30までの対応と、2031年12月末までのセキュリティ更新が予定されている。[3] 2026年4月1日以降に購入したライセンスにはLittle Snitch 7が含まれる。それより前に購入したライセンスの保有者には、有償アップグレードと、全機能を30日間利用できる内蔵の試用機能が提供される。試用時にアップグレードやダウングレードを行っても、既存のルールは保持される。[2][3]

## 調査アシスタントとデータ送信方針

開発元が提供するインターネットアクセス方針（Internet Access Policy）がないアプリについて接続アラートが表示されると、Little Snitch 7では任意で調査アシスタント（Research Assistant）のボタンを使える。キーボードショートカットは `H` または `?` で、接続を試みているプロセス、そのサーバーに接続する理由として考えられるもの、接続を拒否した場合に起こり得る影響を説明する。[2][5] 接続を許可するか拒否するかは、ユーザーが別途手動で決める。詳細設定では、調査アシスタントのボタン自体を無効にできる。[5]

Objective Developmentの調査アシスタントに関するプライバシー声明（2026年10月28日更新）によると、アシスタントは自動でもバックグラウンドでも実行されず、送信前に「何が送信されますか？」（What will be transmitted?）のプレビューで実際に送信される項目を確認できる。[4][5] リクエストごとに送信されるのは、1件の接続に関する技術的なメタデータのみである。項目は、プロセス名とコード署名の識別子（なりすましの検出に使うコードIDとチームID）、サーバーのホスト名またはIPアドレス、ポート、トランスポートプロトコル、通信方向、リクエスト元のコンポーネント、2文字の言語コードである。ファイルパス、ユーザー名、ライセンスキー、端末識別子、通信内容は送信されない。[2][4] リクエストは暗号化された通信経路を通じてEU域内のObjective Developmentのサーバーに送られる。キャッシュに情報がない場合に限り、このサーバーが外部のAI事業者（現在はAnthropic）に問い合わせるため、ユーザーのMacがAI事業者に直接接続することはない。[2][4]

## コントロールセンターとネットワークフィルターの変更

Little Snitch 7では、従来のステータスメニューが、新たに実装された操作可能なコントロールセンター（Control Center）に置き換えられた。[2] コントロールセンターでは、直近に拒否した接続を一時的に許可して、たとえば停止したダウンロードを再開できる。また、直近に通信したプロセスの通信を一時的に拒否する、ネットワークフィルターを5分間停止する、ネットワークモニターの該当する接続やルール一覧の対応するルールを直接開く、リアルタイムの通信量グラフを操作するといったこともできる。[2]

## 対象範囲の限界と未確認事項

2026年12月8日時点で、あまり知られていないドメインや新規登録されたドメインに関する調査アシスタントの説明の正確さを検証した独立した第三者の評価は公表されていない。サーバーの説明がどの範囲までキャッシュされているかについても、情報は公表されていない。[2][4]

## よくある質問

### Little Snitch 7の調査アシスタントは接続データを自動で送信するか？

Objective Developmentの文書によれば、調査アシスタントは自動でもバックグラウンドでも実行されない。ユーザーが明示的に要求した場合に限り、1件の接続に関するデータを送信する。送信内容は事前に確認できる。 [2][4][5]

### 調査アシスタントはどのようなデータをどこに送信するか？

送信されるのは、プロセス名とコード署名識別子、ホスト名またはIPアドレス、ポート、プロトコル、通信方向、コンポーネント、言語コードといった技術的なメタデータのみである。送信先はEU域内のObjective Developmentのサーバーで、キャッシュに情報がない場合に限りAnthropicに問い合わせる。ファイルパス、ユーザー名、ライセンスキー、端末識別子、通信内容は送信されない。 [2][4]

### Little Snitch 7はどのバージョンのmacOSに対応するか？

Little Snitch 7.0はmacOS 15.4からmacOS 27 Golden Gateまでに対応する。macOS 30までの対応と、2031年12月末までのセキュリティ更新が予定されている。 [3]

### Little Snitch 7のコントロールセンターは従来のステータスメニューとどう違うか？

コントロールセンターは、従来のステータスメニューに代わるものとして一から開発された。直近に拒否した接続を一時的に許可できるほか、通信しているプロセスの通信を一時的に遮断したり、フィルターを5分間停止したり、リアルタイムの通信量グラフを確認したり、該当するルールを直接開いたりできる。 [2]

## 引用できる文

- Objective Developmentは2026年12月7日、macOS向けのLittle Snitch 7.0（ビルド8100）を公開した。 [2]
- Little Snitch 7.0はmacOS 15.4からmacOS 27 Golden Gateまでに対応し、セキュリティ更新は2031年12月末まで予定されている。 [3]
- Little Snitch 7の調査アシスタントはユーザーが明示的に要求した場合にのみ実行され、接続に関する技術的なメタデータをEU域内のObjective Developmentのサーバーに送信する。キャッシュに情報がない場合はAnthropicを利用する。 [2][4]
- Objective Developmentのプライバシー声明では、調査アシスタントはファイルパス、ユーザー名、ライセンスキー、端末識別子、ネットワーク通信の内容を送信しないと明記されている。 [4]
- Little Snitch 7では、従来のステータスメニューが操作可能なコントロールセンターに置き換えられた。接続の一時的な許可・拒否や、フィルターの5分間の停止が可能である。 [2]

## 年表

- 2026-04-01: この日以降に購入したLittle Snitchのライセンスには、追加料金なしでLittle Snitch 7が含まれる。 [2][3]
- 2026-10-28: Objective Developmentが調査アシスタントのプライバシー声明を更新し、EU域内のプロキシでのデータの取り扱いと、送信対象外となる個人データを明記した。 [4]
- 2026-12-07: Objective Developmentが、調査アシスタントと刷新したコントロールセンターを備えるLittle Snitch 7.0（ビルド8100）を公開した。 [2]

## 出典

1. Little Snitch: Network Monitor and Application Firewall for macOS. Objective Development. https://www.obdev.at/products/littlesnitch/index.html (閲覧 2026-12-08; tier 3: official site)
2. Release Notes - Little Snitch (7.0, build 8100). Objective Development. 公開 2026-12-07. https://www.obdev.at/products/littlesnitch/releasenotes.html (閲覧 2026-12-08; tier 3: official site)
3. Download Little Snitch 7.0. Objective Development. https://www.obdev.at/products/littlesnitch/download.html (閲覧 2026-12-08; tier 3: official site)
4. Objective Development: Research Assistant Privacy Statement. Objective Development. 公開 2026-10-28. https://www.obdev.at/privacy/research-assistant-privacy-statement.html (閲覧 2026-12-08; tier 3: official site)
5. Connection Alert - Research Assistant (Little Snitch 7 Help). Objective Development. https://help.obdev.at/littlesnitch7/alert-research-assistant (閲覧 2026-12-08; tier 3: official site)
6. What's new in Little Snitch 6. Objective Development. https://www.obdev.at/products/littlesnitch/whatsnew.html (閲覧 2026-12-08; tier 3: official site)

## このページを引用する

Mimirwiki. "Little Snitch 7." 版 cb7490f5, 2026-12-08. https://mimirwiki.com/ja/wiki/little-snitch-7
---

Canonical page: [https://mimirwiki.com/ja/wiki/little-snitch-7](https://mimirwiki.com/ja/wiki/little-snitch-7)
