---
title: "Google Antigravity"
subtitle: "デスクトップアプリ、Web、CLI、クラウド型 Remote Agents を備えた Google のエージェント型ソフトウェア開発プラットフォーム"
canonical_url: https://mimirwiki.com/ja/wiki/google-antigravity
language: ja
page_class: entity
revision_sha256: 3b0a6d1f9873ec98426c28e6460c28f8de0bb2791169f17f49c205cfd1dfc9b2
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ja/wiki/google-antigravity.md
  txt: https://mimirwiki.com/ja/wiki/google-antigravity.txt
  json: https://mimirwiki.com/ja/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/ja/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/ja/wiki/google-antigravity](https://mimirwiki.com/ja/wiki/google-antigravity)

# Google Antigravity

> 2025年11月20日に初めて発表された Google Antigravity は、エージェント中心のデスクトップアプリ、エディタ、CLI、内蔵ブラウザを組み合わせたものです。2026年12月には、Google が 12月17日に v2.42.0 を公開し、12月18日に Gemini Helium 統合を発表しました。また、対象となる Gemini Team および Google Workspace の従量課金組織に加え、個人向けの全プラン（Free、Google AI Plus、Pro、Ultra）で Remote Agents が利用可能であることを確認しています。

Google Antigravity は、Google が開発したエージェント型ソフトウェア開発プラットフォームです。開発者は、デスクトップアプリ、Web インターフェース、CLI（agy）、内蔵ブラウザを通じて、コーディングタスクを自律型 AI エージェントに委任できます。2026年12月時点で v2.42.0 が稼働しており、Gemini Helium を統合し、個人向けのすべての Google プランでクラウドホスト型の Remote Agents を利用できるようにしています。

**別名:** Antigravity App, Antigravity Remote Agents, 구글 앤티그래비티

## 主要な事実

- **開発元:** Google [7]
- **初回発表:** 2025-11-20 [7]
- **最新の変更履歴:** v2.42.0（2026-12-17） (時点 2026-12-21) [3]
- **Remote Agents の利用対象:** 個人向け全プラン（Free、Plus、Pro、Ultra） [8]
- **最近のモデル統合:** Gemini Helium（2026-12-18 ブログ） [10]

## ファクトシート

- **プラットフォーム名:** Google Antigravity [1]
- **開発元:** Google [7]
- **初回公開:** 2025年11月20日 [7]
- **変更履歴のバージョン:** v2.42.0（2026年12月17日） [3]
- **Remote Agents（個人向け）:** Free、Google AI Plus、Pro、Ultra [8]
- **ローカルクライアントの最低バージョン:** App 2.40.0以上 / CLI 1.5.28以上（Web は指定なし） [8]
- **スケジュール自動化:** Pro、Ultra、Gemini Team、Workspace PAYG [8]
- **関連ツール:** Google Antigravity CLI（agy） [2]

## Google Antigravity の範囲と Remote Agents・Remote Control の違い

2025年11月20日に発表された **Google Antigravity** は、デスクトップアプリ、Web UI、エディタのワークフロー、内蔵ブラウザ、そして付属の [Google Antigravity CLI](https://mimirwiki.com/ja/wiki/google-antigravity-cli)（`agy`）にまたがる、Google のエージェント型ソフトウェア開発プラットフォームです。[1][2][5][7]

Google は 2 つのリモートワークフローを区別しています。**Remote Control**（2026年8月21日にブログで発表）は、任意のブラウザからローカルのデスクトップまたは CLI セッションを操作するものです。一方、**Remote Agents** は、Google が管理する隔離されたクラウド環境内でエージェントのセッションとツールを実行するため、ノートPCがスリープしたりブラウザを閉じたりしても、タスクは継続します。[8][11]

## Remote Agents の提供状況とプラン区分（2026年12月時点）

公式の Antigravity ドキュメントによると、個人および業務アカウントにおける **Remote Agents** の提供状況は以下のとおりです。[8][9]

| プラン / アカウント種別 | Remote Agents | クラウドのスケジュール自動化 | 主な制限 / モデル |
| --- | --- | --- | --- |
| 個人向け Free および Google AI Plus | 利用可能 | 対象外 | 週次で更新されるクォータ。[Gemini Helium](https://mimirwiki.com/ja/wiki/gemini-helium) と Hydrogen [8][9] |
| 個人向け Google AI Pro および Ultra | 利用可能 | 対象 | 5時間および週次のクォータが上位。フロンティアの Gemini およびパートナーモデル [8][9] |
| 対象となる Gemini Team / Workspace PAYG | 管理者による有効化（`Hosted remote agents`） | 対象 | Gemini 管理コンソールでは既定でオフ。単体のトライアルおよび Enterprise は対象外 [8][12] |

ローカルクライアントから接続するには **Antigravity App 2.40.0 以上** または **Antigravity CLI 1.5.28 以上** が必要です（Web には最低バージョンの指定はありません）。[8]

## v2.42.0 リリース（12月17日）と Gemini Helium 統合

2026年12月17日、Antigravity の変更履歴で **v2.42.0** が公開されました。このリリースでは、設定が Preferences、Agent、System に再編されたほか、内蔵ブラウザのピッカーから **Add to Chat** でコンテキストを追加できるようになりました。さらに、画像へのトラックパッドのピンチズーム、チャット内でインタラクティブに操作できる自動化カード、16件の新しい Marketplace パートナープラグインが追加され、ブラウザの安全性とエンタープライズポリシーも強化されました（改善17件、修正21件）。[3]

2026年12月18日、Google はブログ記事「*Gemini Helium in Google Antigravity*」を公開しました。この記事は、無料および Google AI Plus のユーザー向けプランページに [Gemini Helium](https://mimirwiki.com/ja/wiki/gemini-helium) と Hydrogen が掲載されていることを反映したものです。[9][10] 別途、Ruby on Rails の公式 AI ベンチマーク（`rubyonrails.org/ai`）では、2026年12月14日時点で、Gemini 4 Neon と Antigravity の組み合わせの平均スコアが 69.6% と表示されていました。[6]

## Google Antigravity で未確認の事項

2026年12月21日時点で、韓国語のニュース要約で言及されていたサードパーティのバグ修正ベンチマーク（`bughuntbench.com`）は、検証時に DNS 解決に失敗したため、本記事の出典からは除外しています。無料枠のモデルクォータと有料の Google AI Pro との相対比較、モバイルアプリのリリース時期、サードパーティのエージェントによる相互呼び出しに関する正式な規約は、一次資料では確認できていません。[9][6]

## よくある質問

### Antigravity の Remote Agents は誰が利用できますか？

個人の Google アカウント（Free、Google AI Plus、Pro、Ultra）はすべて Remote Agents を利用できます。対象となる Gemini Team および Google Workspace の従量課金組織は、Gemini 管理コンソールから有効化できます（既定ではオフ）。単体の Team 無料トライアルと Gemini Enterprise は対象外です。 [8]

### Remote Agents と Remote Control の違いは何ですか？

Remote Control はブラウザからローカルのデスクトップまたは CLI セッションを操作するものです。一方、Remote Agents は隔離された Google 管理のクラウド環境内でセッションを実行するため、お使いのコンピュータがスリープしても継続します。 [8][11]

### Antigravity v2.42.0（2026年12月17日）で何が変わりましたか？

v2.42.0 では、セクション分けされた設定（Preferences、Agent、System）、ブラウザピッカーの Add to Chat、画像へのトラックパッドのピンチズーム、インタラクティブな自動化カード、16件の Marketplace パートナープラグイン、ブラウザおよびエンタープライズのセキュリティ強化（改善17件、修正21件）が追加されました。 [3]

### 無料プランおよび Google AI Plus プランではどのモデルが含まれますか？

Google のプランドキュメントでは、無料プランおよび Google AI Plus プランで、週次で更新されるクォータとともに Gemini Helium と Gemini Hydrogen が挙げられています（12月18日の Gemini Helium ブログ記事と合わせて）。 [9][10]

## 引用できる文

- Google は 2025年11月20日に、デスクトップアプリ、エディタ、ターミナル、内蔵ブラウザにまたがる Google Antigravity を発表しました。 [1][5][7]
- Antigravity の Remote Agents は、個人向けの全プラン（Free、Plus、Pro、Ultra）と、管理者による有効化が必要な対象の Team / Workspace PAYG アカウントで利用できます。 [8]
- クラウドのスケジュール自動化には、Pro、Ultra、対象となる Gemini Team、または Workspace PAYG が必要です。ローカルの Remote Agents クライアントには App 2.40.0 以上または CLI 1.5.28 以上が必要です。 [8][12]
- Antigravity v2.42.0（2026年12月17日）では、セクション分けされた設定、ブラウザの Add to Chat、16件のパートナープラグイン、改善17件、修正21件が導入されました。 [3]
- 2026年12月18日、Google は「Gemini Helium in Google Antigravity」を公開し、プランのドキュメントでは無料プランおよび Plus プランの利用者向けに Gemini Helium と Hydrogen が挙げられています。 [9][10]
- モバイルアプリ単体でのスケジュール機能と、サードパーティのエージェントによる相互呼び出しに関する正式な規約は、2026年12月21日時点で未確認です。 [9]

## 年表

- 2025-11-20: Google が Google Developers Blog で Google Antigravity を発表する。 [7]
- 2026-08-21: Google が、ブラウザからローカルセッションを操作する Remote Control を発表する。 [11]
- 2026-12-11: 変更履歴が v2.40.0 に到達する（Remote Agents に必要なデスクトップアプリの最低バージョン）。 [3][8]
- 2026-12-14: Ruby on Rails の AI ベンチマークで、Gemini 4 Neon + Antigravity の平均スコア 69.6% が表示される。 [6]
- 2026-12-17: Antigravity v2.42.0 がリリースされ、セクション分けされた設定、ブラウザの Add to Chat、16件のパートナープラグインが導入される。 [3]
- 2026-12-18: Google が「Gemini Helium in Google Antigravity」を公開する。 [10]

## 出典

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (閲覧 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (閲覧 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0) - Google Antigravity Documentation. Google. 公開 2026-12-17. https://antigravity.google/docs/changelog/ (閲覧 2026-12-21; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (閲覧 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (閲覧 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (閲覧 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. 公開 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (閲覧 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (閲覧 2026-12-21; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (閲覧 2026-12-21; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. 公開 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (閲覧 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. 公開 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (閲覧 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (閲覧 2026-12-21; tier 3: official site)

## このページを引用する

Mimirwiki. "Google Antigravity." 版 3b0a6d1f, 2026-12-21. https://mimirwiki.com/ja/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/ja/wiki/google-antigravity](https://mimirwiki.com/ja/wiki/google-antigravity)
