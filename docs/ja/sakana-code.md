---
title: "Sakana Code"
subtitle: "Sakana AIが発表したオープンソースのコーディングエージェントハーネス"
canonical_url: https://mimirwiki.com/ja/wiki/sakana-code
language: ja
page_class: entity
revision_sha256: 795ee9190ba65b9446d2bd5c9ced00c4bb261865d9ebb51e6b71ee39f14a641d
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/sakana-code.md
  txt: https://mimirwiki.com/ja/wiki/sakana-code.txt
  json: https://mimirwiki.com/ja/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/ja/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/ja/wiki/sakana-code](https://mimirwiki.com/ja/wiki/sakana-code)

# Sakana Code

> Sakana AIは、開発者や非エンジニアがリポジトリを調査し、権限で保護されたコマンドを実行し、ローカルのドキュメントやスプレッドシートから出典付きのレポートやチャートを生成できるようにするため、Sakana Codeを導入しました。コアエンジンとCLIはApache 2.0ライセンスの下でGitHubに公開されており、コントロールループ、ツールセット、ユーザーインターフェイス、編集可能なシステムプロンプト、WebAssemblyミドルウェアを網羅するプラグインアーキテクチャを備えています。ハーネスソフトウェア自体はオープンソースですが、デフォルトのFugu Max v2モデルを実行するには、トークン従量制課金のSakana API Platformアカウントが必要であり、2027年1月31日まで10ドルの無料プロモーションクレジットが提供されています。

Sakana Codeは、2026年12月15日にSakana AIによって発表されたオープンソースの拡張可能なコーディングエージェントハーネスであり、デフォルトでFugu Max v2オーケストレーションモデルと連携するデスクトップアプリケーションおよびコマンドラインインターフェイスを提供します。

**別名:** SakanaCode, Sakana AI Coding Agent

## 主要な事実

- **開発元:** Sakana AI [1]
- **リリース日:** 2026年12月15日 [1]
- **ライセンス:** Apache 2.0 (コアエンジンおよびCLI) [1]
- **デフォルトモデル:** Fugu Max v2 (Sakana API Platform) [1]
- **プラットフォーム:** macOSデスクトップアプリ; macOSおよびLinux CLI (Windows版は予定) [1]

## ファクトシート

- **開発元:** Sakana AI [1]
- **初回リリース:** 2026年12月15日 [1]
- **リポジトリ:** github.com/SakanaAI/SakanaCode [2]
- **ライセンス:** Apache 2.0 [2]
- **デフォルトモデル:** Fugu Max v2 [1]
- **API料金:** 入力 100万トークンあたり1.00ドル / 出力 100万トークンあたり4.50ドル / キャッシュ済み入力 100万トークンあたり0.10ドル [4]

## 概要とアーキテクチャ

Sakana Codeは、ソフトウェア開発やドキュメント分析のワークフロー全体で言語モデルをオーケストレーションするように設計されたコーディングエージェントハーネスです。2026年12月15日にSakana AIによって発表され、macOS用のデスクトップアプリケーションとして提供されるほか、macOSおよびLinux用のコマンドラインインターフェイスも用意されており、Windowsのサポートは将来のロードマップに挙げられています。コアエンジンとCLIのソースコードは、Apache 2.0ライセンスの下で公開GitHubリポジトリ「SakanaAI/SakanaCode」で公開されています。単一のワークフローに固定されるのではなく、このハーネスはモジュール式のプラグインアーキテクチャを採用しており、開発者がエージェントのコントロールループ、利用可能なツールセット、ユーザーインターフェイス、編集可能なシステムプロンプト、WebAssemblyベースのミドルウェアを交換または拡張できるようになっています[1][2][5]。

## 機能とワークフロー

ソースコードの読み取りや編集にとどまらず、Sakana Codeはローカルファイルの検査、ユーザーの明示的な許可を得たシェルコマンドの実行、ビジネス文書やスプレッドシートの分析を行って出典付きのレポートやチャートを作成することができます。Sakana AIのリリースノートや日本の技術メディアの報道によると、デスクトップクライアントはGoogleドライブからのファイルインポートもサポートしており、非エンジニアのユーザーがクラウド文書とローカルのワークスペース分析を組み合わせられるようになっています。権限プロンプトと編集可能なシステム命令がハーネスに組み込まれているため、チームはエージェントがローカル環境とどのように対話するかを検査し、制限することができます[1][5][6]。

## デフォルトモデルとAPI料金

Sakana Codeはデフォルトで、2026年9月に最初に導入されたSakana AIのFugu Maxオーケストレーションモデルのアップデート版であるFugu Max v2とペアになっています。オープンソースのハーネスソフトウェアと、ホスト型のモデルサービスを区別することが重要です。Sakana Code自体はApache 2.0の下で配布されていますが、Fugu Max v2を呼び出すにはSakana API Platformへの登録が必要です。Sakana API Platformのモデルカタログにおいて、Fugu Max v2の価格は、入力100万トークンあたり1.00ドル、出力100万トークンあたり4.50ドル、キャッシュ済み入力100万トークンあたり0.10ドルに設定されています。早期の採用を促進するため、Sakana AIは2027年1月31日まで10ドル分の無料APIクレジットを提供しており、ITmediaの報道によると、これは最初の5,000アカウントに制限されていました[1][3][4][6]。

## 可用性と未確認の詳細

ローンチ時点では、デスクトップアプリケーションはmacOSに限定されており、LinuxユーザーはCLIを通じてサポートされ、Windowsのサポートは今後のロードマップ項目として残されています。2026年12月15日にリリースされたばかりであるため、競合するコーディングエージェントハーネスとの独立したサードパーティによるベンチマーク比較、エンタープライズまたは地域の導入プラン、および複数のステップを含む高負荷なワークフロー下での一般的な現実のトークン消費量については、まだ独立して文書化されていません[1][5][6]。

## よくある質問

### Sakana Codeは完全に無料で利用できますか？

Sakana CodeのコアエンジンとCLIはApache 2.0ライセンスのオープンソースですが、デフォルトのホスト型Fugu Max v2モデルを使用するにはトークン従量制のSakana API Platformアカウントが必要であり、2027年1月31日まで利用可能な10ドルのプロモーションクレジットが用意されています。 [1][2][4][6]

### Sakana Codeはローンチ時にどのオペレーティングシステムをサポートしていますか？

2026年12月15日のローンチ時点で、Sakana CodeはmacOS用デスクトップアプリケーションおよびmacOS/Linux用CLIをサポートしており、Windowsサポートも予定されています。 [1][5]

### 開発者はどのようにSakana Codeをカスタマイズできますか？

Sakana Codeはプラグインアーキテクチャを提供しており、コントロールループ、ツールセット、ユーザーインターフェイス、編集可能なシステムプロンプト、WebAssemblyミドルウェアの置き換えや拡張が可能です。 [1][2]

### 非エンジニアがコーディング以外のドキュメントにSakana Codeを使用することはできますか？

はい。Sakana Codeはローカルのドキュメントやスプレッドシートの分析をサポートして出典付きのレポートやチャートを作成することができ、デスクトップアプリではGoogleドライブからのファイルインポートも可能です。 [1][5][6]

## 引用できる文

- Sakana AI released Sakana Code on December 15, 2026 as an extensible coding agent harness with a macOS desktop app and a macOS/Linux CLI. [1][5]
- The Sakana Code core engine and CLI are published on GitHub under the Apache 2.0 license with plugin support for the control loop, toolset, UI, and WebAssembly middleware. [1][2]
- Sakana Code uses Fugu Max v2 as its default orchestration model via the Sakana API Platform. [1][4]
- Fugu Max v2 API pricing is listed at $1.00 per million input tokens, $4.50 per million output tokens, and $0.10 per million cached input tokens. [4][6]
- Sakana AI offered a $10 promotional API credit through January 31, 2027, reported by ITmedia as available to the first 5,000 accounts. [1][6]

## 年表

- 2026-09-11: Sakana AI introduces the Fugu Max orchestration model. [3]
- 2026-12-15: Sakana AI releases Sakana Code (desktop app and CLI) under Apache 2.0 alongside Fugu Max v2 on the Sakana API Platform. [1][2][5]
- 2027-01-31: Scheduled expiration date for the launch $10 free API credit promotion. [1][6]

## 出典

1. Sakana Code Release. Sakana AI. 公開 2026-12-15. https://sakana.ai/sakana-code-release/ (閲覧 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (閲覧 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. 公開 2026-09-11. https://sakana.ai/fugu-max-release/ (閲覧 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (閲覧 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). 公開 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (閲覧 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. 公開 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (閲覧 2026-12-17; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Sakana Code." 版 795ee919, 2026-12-17. https://mimirwiki.com/ja/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/ja/wiki/sakana-code](https://mimirwiki.com/ja/wiki/sakana-code)
