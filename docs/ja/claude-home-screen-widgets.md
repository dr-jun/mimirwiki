---
title: "Claude ホーム画面ウィジェット (Claude Home Screen Widgets)"
subtitle: "Anthropic の Claude モバイルアプリにおいてチャットプロンプトから iOS・iPadOS・Android 用カスタムウィジェットを生成するベータ機能"
canonical_url: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
language: ja
page_class: entity
revision_sha256: ce15388af4cbf1c72f62a935e0a8f9992f496dfd4ace57c4f4292ef1c43eeefc
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-home-screen-widgets
  ko: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
  zh: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
  es: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  fr: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
  pt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
  ru: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
  it: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/ja/wiki/claude-home-screen-widgets](https://mimirwiki.com/ja/wiki/claude-home-screen-widgets)

# Claude ホーム画面ウィジェット (Claude Home Screen Widgets)

> 2026年12月14日に発表された Claude Home Screen Widgets は、個人の Pro・Max・Ultra プラン契約者向けに iOS 26.4 以降、iPadOS 26.4 以降、および Android 12 以降（Android System WebView 140 以降）でベータ提供されている。生成されたウィジェットは Artifacts に保存され、明示的な許可のもとで連携済みアプリ 1 件または承認済みウェブサイトに接続でき、バックグラウンドで自動更新（通常 15〜60 分ごと）される。

Claude ホーム画面ウィジェット（Claude Home Screen Widgets）は、Anthropic の Claude モバイルアプリにおけるベータ機能であり、利用者が自然言語のチャットでカスタム情報パネルの構成を指示し、iPhone、iPad、または Android 端末のホーム画面に配置できるようにするものである。新しいチャットを開く標準の Claude ショートカットウィジェットとは異なる機能である。

**別名:** Claude ウィジェット, Claude Widgets, Claude Home Screen Widgets

## 主要な事実

- **開発元:** Anthropic（Claude モバイルアプリ） [1]
- **ベータ発表日:** 2026年12月14日 (時点 2026-12-16) [1]
- **対象プラン:** 個人の Pro・Max・Ultra プラン（ベータ） (時点 2026-12-16) [2]
- **Apple 要件:** iOS 26.4 以降または iPadOS 26.4 以降（特大サイズは iOS 27） (時点 2026-12-16) [3]
- **Android 要件:** Android 12 以降および Android System WebView 140 以降 (時点 2026-12-16) [4]

## ファクトシート

- **機能名:** Claude Home Screen Widgets [2]
- **開発元:** Anthropic [1]
- **親製品:** Claude（iOS・iPadOS・Android アプリ） [2]
- **提供段階:** ベータ（2026年12月14日発表） [1]
- **対象アカウント:** 個人の Pro・Max・Ultra プラン [2]
- **保存と編集:** Artifacts に保存、チャット経由で編集 [3]
- **バックグラウンド更新:** 通常 15〜60 分ごと（7日間未利用で一時停止） [1]

## Claude Home Screen Widgets の作成方法と Artifacts ワークフロー

Anthropic が2026年12月14日に公開した Claude Home Screen Widgets は、Claude のチャットで表示内容や見た目を説明するか、Settings > Widgets 内のテンプレートから始めることで、モバイル利用者が個人用ミニパネルを作成できる機能である。[1][2][3][4] Anthropic は、シークレットチャット（incognito chats）ではウィジェットを作成できないこと、また最新の Opus または Sonnet モデルで最良の結果が得られることを記している。[3][4]

生成されたウィジェットは Artifacts に保存されるため、利用者はアプリストア経由でソフトウェアを配布することなく、チャット上で見直しや修正、トラブルシューティング（読み込めない場合の 'Fix with Claude' オプションを含む）を行える。[3][5] Apple 端末では小型ウィジェットを StandBy や CarPlay、iPad のロック画面にも表示できる一方、Claude アプリで Face ID または Touch ID によるアプリロックを有効にしている場合、iOS はウィジェットを非表示にする。[3][6]

## プラットフォーム要件、権限管理および更新動作

Anthropic のヘルプセンターは、Apple 端末と Android 端末それぞれで異なる OS 要件およびウィジェット単位のアクセス制御を定めている。[1][3][4]

| プラットフォーム | 最小 OS / ランタイム | 主な注記 | 出典 |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 または iPadOS 26.4 以降 | 特大サイズは iOS 27 搭載の iPhone が必要、小型ウィジェットは StandBy と CarPlay で動作 | [3][6] |
| Android | Android 12 以降、Android System WebView 140 以降 | 新規チャットを開く既定の Claude ランチャーウィジェットとは別機能 | [4] |

各ウィジェットは Claude に連携されたアプリ 1 件または利用者が承認したウェブサイトに接続でき、アクセス許可を付与する前に Claude が確認を求める。[1][3][4] ウィジェットは Claude アプリが閉じている間も通常 15〜60 分ごとに更新を続けるが、利用者が Claude アプリを7日間開かないとバックグラウンド更新は一時停止される。[1] また Anthropic は、Claude に処理実行を求めるウィジェットがプランの利用上限を消費する場合があるとしている。[1][3]

## 公表された活用例と独立系メディアの報道

Anthropic はプロンプト例として、参加ボタン付きの会議準備パネル、ローンチカウントダウン・チェックリスト、スプレッドシートと連携した Android の店舗注文ビューア、スコアボードなどを挙げている。[1][6] TechCrunch と MacRumors による独立報道は、この機能を自然言語から生成される端末上のミニアプリと位置づけ、標準的なモバイルアプリの隣に Claude 駆動の動的な表示を直接配置できる点を取り上げた。[5][6]

## Claude Home Screen Widgets の記述範囲と未確認事項

本記事は、Anthropic による2026年12月14日の機能発表、公式チェンジログ、iOS・Android 向けヘルプセンター文書、および TechCrunch と MacRumors の独立報道に基づいている。[1][2][3][4][5][6]

2026年12月16日時点で、ベータ以降の一般提供（GA）時期、アカウント単位の展開状況、特定のサードパーティ連携アプリごとの実際の更新間隔については確認されていない。[1][3][4]

## よくある質問

### Claude Home Screen Widgets は誰が利用できますか？

2026年12月14日時点で、対応する iOS・iPadOS・Android 端末上で最新の Claude モバイルアプリを利用する個人の Claude Pro・Max・Ultra 契約者向けにベータ提供されています。 [1][2][3][4]

### 必要な OS バージョンは何ですか？

Apple 端末では iOS 26.4 または iPadOS 26.4 以降（iPhone の特大サイズには iOS 27 が必要）、Android 端末では Android 12 以降および Android System WebView 140 以降が必要です。 [3][4]

### Claude ウィジェットはどのようにデータへアクセスし更新されますか？

各ウィジェットは利用者の許可を得て連携済みアプリ 1 件または承認済みウェブサイトを利用でき、Claude アプリが閉じていても通常 15〜60 分ごとに更新されますが、アプリを7日間開かない場合は更新が一時停止されます。 [1][3]

### Claude Home Screen Widgets は利用上限に算入されますか？

Anthropic によると、ウィジェットは情報の要約や処理のために Claude を呼び出すことができ、Claude に委任されたタスクは契約者の利用上限に算入される場合があります。 [1][3]

## 引用できる文

- 2026年12月14日、Anthropic は iOS、iPadOS、Android 向けの個人 Pro・Max・Ultra プラン対象に Claude Home Screen Widgets のベータ版を提供開始した。 [1][2]
- Claude 公式ヘルプセンター文書は、最小要件として Apple 端末で iOS 26.4 または iPadOS 26.4（iPhone の特大ウィジェットは iOS 27）、Android で Android 12 および Android System WebView 140 以降を規定している。 [3][4]
- カスタムウィジェットは Claude のチャットまたは Settings > Widgets のテンプレートから作成して Artifacts に保存され、シークレットチャットでは作成できない。 [3][4]
- 各ウィジェットは明示的な許可を得てユーザー連携アプリ 1 件または承認済みウェブサイトに接続でき、通常 15〜60 分ごとに更新されるが、Claude アプリを7日間開かないと一時停止する。 [1][3]
- TechCrunch と MacRumors の独立報道は、Claude Home Screen Widgets をアプリストアへの申請なしにモバイルのホーム画面へ直接配置する自然言語ミニアプリとして報じた。 [5][6]

## 年表

- 2026-12-14: Anthropic が Pro・Max・Ultra 契約者向けに Claude Home Screen Widgets のベータ版を発表し、iOS および Android 向けヘルプセンターガイドを公開する。 [1][2][3][4][6]
- 2026-12-15: TechCrunch が Anthropic による iOS および Android 向けカスタム Claude ウィジェットの展開を報じる。 [5]

## 出典

1. Make your own phone widgets with Claude. Anthropic (Claude). 公開 2026-12-14. https://claude.com/resources/articles/make-widgets (閲覧 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). 公開 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (閲覧 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. 公開 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (閲覧 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. 公開 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (閲覧 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. 公開 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (閲覧 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. 公開 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (閲覧 2026-12-16; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Claude ホーム画面ウィジェット (Claude Home Screen Widgets)." 版 ce15388a, 2026-12-16. https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/ja/wiki/claude-home-screen-widgets](https://mimirwiki.com/ja/wiki/claude-home-screen-widgets)
