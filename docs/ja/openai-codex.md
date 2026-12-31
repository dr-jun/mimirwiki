---
title: "OpenAI Codex"
subtitle: "MacなしでiPhoneアプリをプレビューできるAIコーディングエージェント"
canonical_url: https://mimirwiki.com/ja/wiki/openai-codex
language: ja
page_class: entity
revision_sha256: f779faeb01aeb6327b7e7148e4881a315871db4a6859cd06be730a2bdd87c207
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/openai-codex.md
  txt: https://mimirwiki.com/ja/wiki/openai-codex.txt
  json: https://mimirwiki.com/ja/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/ja/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

> Canonical page: [https://mimirwiki.com/ja/wiki/openai-codex](https://mimirwiki.com/ja/wiki/openai-codex)

# OpenAI Codex

> OpenAI Codexはコードの記述や修正を行うAIエージェントであり、2026年12月28日以降、ユーザーはMacを使わずにブラウザ上でiPhoneおよびiPadアプリのプレビューを作成・テストできるようになった。アプリのプレビューは、Codex Cloudへのアクセス権を持つChatGPTのPlus、Pro、Businessの各プランで動作する。プレビューのリンクを開いてもスマートフォンにアプリはインストールされない。完成したアプリをビルド、署名、インストールするには、Appleのアプリ開発用ソフトウェアであるXcodeを実行するMacが依然として必要である。Codex CloudはAndroidアプリやApple Watchアプリのプレビューには対応していない。

OpenAI Codexは、平易な言葉で要求されたソフトウェアタスクを遂行するAIコーディングツールである。ユーザーはChatGPT、コードエディタ、およびコマンドを入力するためのテキストウィンドウであるターミナルからOpenAI Codexにアクセスできる。

**別名:** Codex, ChatGPT Codex, Codex Cloud, Codex CLI, 코덱스 클라우드

## 主要な事実

- **開発元:** OpenAI（2025年5月16日発表、2026年12月28日にiOSアプリのプレビュー機能を追加） (時点 2026-12-30) [6]
- **実行環境:** ChatGPTアプリおよびWeb、コードエディタ拡張機能、ターミナル（Codex CLI）、Codex Cloud [2]
- **iPhoneアプリプレビュー:** Codex Cloud上でXcodeを使わずにiPhoneおよびiPadアプリを対話形式でブラウザプレビュー可能 (時点 2026-12-30) [1]
- **ネイティブインストールの制限:** プレビュー用リンクではアプリはインストールされず、ビルド・署名・インストールにはXcodeを搭載したMacが必要 [1]
- **ChatGPTプラン料金:** Plus（月額20ドル）、Pro（月額100ドル）、Business（年払いで1ユーザーあたり月額20ドル、2シート以上）に含まれる (時点 2026-12-30) [2]
- **非対応のプレビュー:** AndroidアプリおよびApple Watchアプリのプレビューには非対応 [1]

## ファクトシート

- **製品名:** OpenAI Codex [2]
- **開発元:** OpenAI [2]
- **初回リリース:** 2025年5月16日 [6]
- **iOSプレビューのリリース:** 2026年12月28日 [3]
- **利用インターフェース:** ChatGPT Web/アプリ、コードエディタ、ターミナル（Codex CLI）、Codex Cloud [2]
- **対象プラン:** ChatGPT Plus（月額20ドル）、Pro（月額100ドル）、Business（年払いで1ユーザーあたり月額20ドル） (時点 2026-12-30) [2]
- **iOSプレビューUI:** Apple SwiftUIのブラウザベースの一部機能（サブセット） [3]
- **クラウドVMの復元期間:** デフォルトで最後のターン開始またはタスク再開から7日間 [1]
- **Macの必要性:** ネイティブiOSアプリのビルド、署名、インストールにはXcodeを搭載したMacが依然として必要 [1]

## OpenAI Codexの概要と実行環境

OpenAIは2025年5月16日、ユーザーのChatGPTアカウントと連携するソフトウェアエンジニアリングエージェントとしてCodexを発表した。[2][6] ユーザーが平易な言葉でコーディングタスクを説明すると、Codexがコードの記述、バグの調査、テストの実行、コード変更のレビューを行う。[1][2]

ユーザーは1つのChatGPTアカウントで4つの環境からCodexを実行できる。[2] コードエディタはソフトウェアのファイルを作成するためのプログラムであり、ターミナルはコマンドを入力するためのテキストウィンドウである。[2] クラウドとは、ユーザー自身の端末から離れた場所でOpenAIが管理するリモートコンピュータを指す。[1]

以下の表は、OpenAI Codexが動作する環境と各利用インターフェースの役割をまとめたものである。[1][2]

| 利用インターフェース | 役割 |
| --- | --- |
| ChatGPTアプリおよびWeb | コーディングタスクの割り当てと結果の確認 |
| コードエディタ | エディタ内でのコードの記述および編集 |
| ターミナル（Codex CLI） | コマンドウィンドウからのコードの記述および実行 |
| Codex Cloud | OpenAIが管理するコンピュータ上でのタスク実行 |

OpenAIによれば、Codexは複数のエージェントを並列に実行し、コンピュータツールやブラウザツールを用いて作業内容をユーザーの指示と照らし合わせて検証できる。[2]

## Macを使わないiPhoneおよびiPadアプリのプレビュー

2026年12月28日、OpenAIはCodex Cloudに対話型のiPhoneおよびiPadアプリのプレビュー機能を追加した。[3][4] ユーザーはデスクトップ、Web、またはiPhone上のChatGPTでアプリの内容を説明し、チャットの横に表示されるライブブラウザプレビューでボタンの動作などをテストできる。[1][3] このプレビュー機能により、初期のプロトタイプ作成段階において、AppleのMac向けiPhoneアプリ開発用ソフトウェアであるXcodeが不要になる。[4][5]

以下の表は、OpenAIのヘルプドキュメント、9to5Mac、およびTechRepublicの情報に基づき、Codex CloudのiPhoneアプリプレビューでできることとできないことを一覧にしたものである。[1][3][4]

| タスク | 対応状況 |
| --- | --- |
| 平易な言葉のプロンプトからの画面作成 | 対応 |
| ブラウザ上でのクリック操作とアプリの修正 | 対応 |
| iPhoneへのアプリのインストール | 非対応（Xcodeを搭載したMacが必要） |
| App Storeへのアプリの提出 | OpenAIのヘルプページに記載なし |
| AndroidまたはApple Watchアプリのプレビュー | 非対応 |

OpenAIのサポートドキュメントと9to5Macによると、ブラウザプレビューはAppleのインターフェースフレームワークであるSwiftUIの一部機能（サブセット）のみをサポートしている。[3][5] iPhoneで非公開プレビューリンクを開くには、クラウド環境を所有するアカウントへのサインインが必要であり、リンクを開いてもアプリはインストールされない。[1][4] TechRepublicは、センサー、権限、通知のテストには依然として実機が必要であり、さらにネイティブの署名とインストールにはXcodeを搭載したMacが必要であると指摘している。[4]

## Codex Cloudによるバックグラウンドタスクの実行方法

Codex Cloudは、OpenAIが管理するリモートコンピュータ上でコーディングタスクを実行する。[1][5] 各プロジェクトでは、コードリポジトリ、ツール、依存関係、アクセス設定を保持する準備済みのクラウド環境を使用する。[1]

ユーザーはまず、デスクトップコンピュータまたはWeb上でクラウド環境を作成して公開する。[1][5] 環境が公開されると、ユーザーはスマートフォンからその環境を選択し、異なる端末間で同じタスクの確認や継続ができるようになる。[1]

各タスクは独立した専用のワークスペースで実行されるため、個別の変更が互いに上書きされることはない。[1] クラウド上のタスクは、ユーザーのコンピュータがスリープ状態になったり画面を閉じたりしても実行され続ける。[1][2] デフォルトでは、OpenAIは保存された仮想マシン（VM）の状態を、最後のターン開始またはタスク再開から最大7日間復元可能な状態で保持する。[1] OpenAIは、新しいタスクを開始する前に変更内容を確認し、重要なコードをソース管理システムにコミットするようユーザーに推奨している。[1]

## ChatGPTのプランと提供状況

CodexはChatGPTの各プランに含まれている。[2] 以下の表は、OpenAIのCodexページで公開されているChatGPTのプランと料金を示したものである。[2]

| ChatGPTプラン | 公開料金 |
| --- | --- |
| Plus | 月額20ドル |
| Pro | 月額100ドル |
| Business | 1ユーザーあたり月額20ドル（2シート以上、年払い） |

OpenAIによれば、iPhoneおよびiPadアプリのプレビューは、Codex Cloudへのアクセス権を持つChatGPTのPlus、Pro、Businessの契約者が利用できる。[1][3][4] 管理対象のビジネスワークスペースでは、ワークスペースの管理者がCodex Cloudにアクセスできるユーザーを制御する。[1][4] TechRepublicは、OpenAIがEnterpriseプランにおけるiOSプレビュー機能の利用資格を明示的に確認しておらず、OpenAIのCodexページにもEnterpriseの料金が掲載されていないと指摘している。[2][4]

## OpenAI独自の監督調査で判明した知見

2026年12月18日、OpenAIは94名のOpenAI研究者が540問の理解度確認問題を通じてCodexの動作をどの程度把握できていたかを測定した内部調査の結果を公表した。[7] 一括処理ワークフローを除くと、Codexが行った研究設計上の意思決定は4月から11月にかけて16倍に増加したのに対し、全体のトラフィックの増加は8倍であった。[7] 研究者が正確に処理することが最も重要だと評価した意思決定について、研究者がCodexの行った処理を正しく特定できた割合は51%であり、ランダムに推測した場合の33%を上回った。[7] 研究者は事後にCodexの意思決定の約6%に対して異議を唱え、またCodexが最終回答の中で自らの意思決定を開示したのは全体の半数弱であった。[7]

## よくある質問

### OpenAI Codexとは何ですか？

OpenAI Codexは、平易な言葉での要求からコードの記述、バグの修正、テストの実行、コード変更のレビューを行うOpenAIのAIコーディングエージェントである。ユーザーはChatGPT、コードエディタの拡張機能、ターミナルのコマンドツール（Codex CLI）、およびCodex Cloudを通じてOpenAI Codexを実行できる。 [1][2][6]

### MacなしでOpenAI Codexを使ってiPhoneアプリを作成できますか？

OpenAI Codexを使えば、Macなしで対話型のiPhoneまたはiPadアプリのプロトタイプをブラウザ上で作成・テストできる。ただし、プレビューのリンクを開いてもアプリはインストールされず、ネイティブアプリをビルド、署名、インストールするには依然としてXcodeを実行するMacが必要である。 [1][3][4]

### OpenAI Codexのアプリプレビューを利用できるChatGPTプランはどれですか？

Codex Cloudへのアクセス権を持つChatGPT Plus（月額20ドル）、Pro（月額100ドル）、およびBusiness（2シート以上、年払いで1ユーザーあたり月額20ドル）の各プランでOpenAI Codexのアプリプレビューを利用できる。管理対象のワークスペースでは、管理者がCodex Cloudへのアクセスも制御する。 [1][2][4]

### OpenAI Codexはスマートフォンでも動作しますか？

クラウド環境が設定されていれば、OpenAI CodexはChatGPTアプリを通じてスマートフォン上でも動作する。ユーザーはまずデスクトップまたはWebでクラウド環境を作成・公開し、その後モバイル端末でその環境を選択してタスクを実行したり、非公開プレビューリンクを開いたりできる。 [1][3][5]

### OpenAI Codex Cloudとは何ですか？

OpenAI Codex Cloudは、OpenAIが管理するリモートコンピュータ上でCodexのコーディングタスクを実行するクラウドサービスである。コンピュータがスリープ中もタスクは実行され続け、OpenAIはデフォルトで最大7日間、仮想マシンの状態を復元可能な状態で保持する。 [1][2]

### OpenAI CodexでAndroidアプリをプレビューできますか？

OpenAI Codex CloudはAndroidアプリやApple Watchアプリのプレビューには対応していない。OpenAIのヘルプドキュメントには、ブラウザでのアプリプレビューはAppleのSwiftUIフレームワークの一部機能（サブセット）を用いたiPhoneおよびiPadアプリの開発をサポートすると記載されている。 [1][3][4]

## 引用できる文

- OpenAIは2025年5月16日にCodexを発表し、ChatGPT、コードエディタ、ターミナルツールのCodex CLI、およびCodex Cloudにわたって提供している。 [2][6]
- 2026年12月28日、OpenAIはXcodeのセットアップを必要としないiPhoneおよびiPadアプリ向けの対話型ブラウザプレビューをCodex Cloudに追加した。 [1][3][4]
- Codex CloudのアプリプレビューはApple SwiftUIの一部機能（サブセット）をサポートしており、AndroidアプリおよびApple Watchアプリは対象外である。 [1][3][5]
- Codex Cloudのプレビューリンクを開いてもiPhoneにアプリはインストールされず、ネイティブアプリのビルド、署名、インストールにはXcodeを搭載したMacが依然として必要である。 [1][4]
- Codex Cloudの環境はモバイルで利用する前にデスクトップまたはWebで作成され、コンピュータのスリープ中も実行を継続し、デフォルトで7日間VMの状態を復元可能に保つ。 [1]
- OpenAIはChatGPT Plus（月額20ドル）、Pro（月額100ドル）、Business（2シート以上、年払いで1ユーザーあたり月額20ドル）にCodexを含めており、これらのプランではCodex Cloudへのアクセス権があればiOSプレビューを利用できる。 [1][2]
- 94名の研究者を対象としたOpenAIの2026年12月18日の調査では、4月から11月にかけてトラフィックが8倍に増加したのに対し、Codexの研究設計上の意思決定は16倍に増加し、重要な意思決定に対する研究者の把握精度は51%（ランダムな推測の基準値は33%）であったと報告された。 [7]

## 年表

- 2025-05-16: OpenAIがChatGPT内のAIソフトウェアエンジニアリングエージェントとしてCodexを発表。 [6]
- 2026-12-18: OpenAIがCodexの研究上の意思決定に対する人間の監督状況を測定した内部調査を公表。 [7]
- 2026-12-28: OpenAIがCodex CloudにiPhoneおよびiPadアプリ向けの対話型ブラウザプレビューを追加。 [3][4][5]

## 出典

1. Using Codex Cloud. OpenAI. https://help.openai.com/en/articles/20001545-using-codex-cloud (閲覧 2026-12-30; tier 3: official site)
2. Codex | AI Coding Partner from OpenAI. OpenAI. https://openai.com/codex/ (閲覧 2026-12-30; tier 3: official site)
3. Codex Cloud lets you preview iPhone apps without a Mac. 9to5Mac. 公開 2026-12-28. https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/ (閲覧 2026-12-30; tier 2: academic or news)
4. Codex Cloud iOS App Previews: Four Checks for IT Teams. TechRepublic. 公開 2026-12-29. https://www.techrepublic.com/article/news-codex-cloud-iphone-ipad-app-previews/ (閲覧 2026-12-30; tier 2: academic or news)
5. ChatGPT now lets you build and test iPhone app prototypes on your iPhone. Mediasat. 公開 2026-12-29. https://mediasat.info/en/2026/12/29/chatgpt-now-lets-you-build-and-test-iphone-app-prototypes-on-your-iphone/ (閲覧 2026-12-30; tier 2: academic or news)
6. Introducing Codex. OpenAI. 公開 2025-05-16. https://openai.com/index/introducing-codex/ (閲覧 2026-12-30; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. 公開 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (閲覧 2026-12-30; tier 3: official site)

## このページを引用する

Mimirwiki. "OpenAI Codex." 版 f779faeb, 2026-12-30. https://mimirwiki.com/ja/wiki/openai-codex
---

Canonical page: [https://mimirwiki.com/ja/wiki/openai-codex](https://mimirwiki.com/ja/wiki/openai-codex)
