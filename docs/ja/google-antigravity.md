---
title: "Google Antigravity"
subtitle: "スタンドアロンのデスクトップアプリ、エディタ連携、ブラウザ対応コーディングエージェントを統合したGoogleのエージェンティック開発プラットフォーム"
canonical_url: https://mimirwiki.com/ja/wiki/google-antigravity
language: ja
page_class: entity
revision_sha256: bb4cc960f460b0592fbff13ee2d3476dd9e92dcd9a7cdd8d23392d85f2457b13
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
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

> 2025年11月20日にGoogle Developers Blogで初めて発表されたGoogle Antigravityは、共通のエージェントエンジンで駆動するエージェント主体のインターフェースとAIコーディング環境を組み合わせたプラットフォームであり、コマンドライン向け補助ツール（`agy`、Google Antigravity CLIで解説）とは区別されます。Googleの公式変更履歴（Changelog）は2026年12月11日にv2.40.0へ到達し、2026年12月14日時点の閲覧では、Ruby on Railsの公式AIベンチマークにおいてGemini 4 NeonとAntigravityの組み合わせが平均タスクスコア69.6%を記録しました。

Google Antigravityは、開発者が自律型AIエージェントにコーディング作業を委任し、スタンドアロンのデスクトップアプリ、エディタワークフロー、ターミナル、内蔵ブラウザを通じて実行状況を監視できるGoogle製のエージェンティックソフトウェア開発プラットフォームです。

**別名:** Antigravity App, Google Antigravity プラットフォーム

## 主要な事実

- **開発元:** Google [7]
- **初回発表:** 2025年11月20日 [7]
- **最新記載リリース:** v2.40.0（2026年12月11日） [3]
- **主要インターフェース:** デスクトップアプリ、エディタ、ターミナル、ブラウザ [1]
- **Rails AI評価（12月14日）:** 平均69.6%（Gemini 4 Neon + Antigravity） [6]

## ファクトシート

- **プラットフォーム名:** Google Antigravity [1]
- **開発元:** Google [7]
- **カテゴリ:** エージェンティック開発プラットフォーム [7]
- **発表日:** 2025年11月20日 [7]
- **変更履歴バージョン:** v2.40.0（2026年12月11日） [3]
- **関連ツール:** Google Antigravity CLI (agy) [2]

## プラットフォームの範囲とAntigravity CLIとの関係

2025年11月20日にGoogleが発表したGoogle Antigravityは、単なるインラインコード補完にとどまらず、複数段階のソフトウェアエンジニアリング作業をオーケストレーションするために設計されたエージェンティック開発プラットフォームです。[7] スタンドアロンのデスクトップアプリケーション、エディタ連携、共通のエージェントエンジンを通じ、開発者はエディタ、ターミナル、統合ブラウザ全体で自律的に作業を計画・実行・検証するエージェントへタスクを割り当てることができます。[1][2][5][7]

別個に提供されているGoogle Antigravity CLI（`agy`）がターミナルベースのコマンドラインワークフローに特化しているのに対し、Google Antigravityプラットフォームはデスクトップアプリ全体、オンボーディング手順、Codelabsチュートリアル、ブラウザ支援型の検証機能までを包括的にカバーしています。[1][2][4][5]

## ブラウザ連携と2026年12月の変更履歴

Antigravityの公式ドキュメントでは、コーディングエージェントがタスク実行の一環としてWebアプリケーションと対話し、ページ状態を確認してフロントエンドの変更を検証できるようにする内蔵ブラウザツールについて詳しく解説されています。[5] またGoogleは、Antigravityアプリ内でのワークスペース設定方法やエージェントが生成した成果物の確認手順を説明する専用のCodelabsチュートリアルも提供しています。[4]

プラットフォームの公開変更履歴には、2026年12月11日のバージョンv2.40.0に至るまでの継続的なリリースが記録されています。[3]

## Ruby on Rails公式AI評価

Ruby on Railsの公式AI評価ページ（`rubyonrails.org/ai`）では、Railsの規約とフルスタック構造を活用したエンジニアリングタスクにおいて、コーディングエージェントとモデルの組み合わせがテストされています。[6] 2026年12月14日（KST）時点の閲覧では、動的リーダーボードにGemini 4 NeonとAntigravityの組み合わせによる平均タスクスコア69.6%が表示されていました。[6]

この評価はRuby on Railsのタスク上で特定のモデルとエージェントのペアをテストしたものであるため、そのスコアは他の無関係なフレームワークやモデルにおける単独の性能ではなく、Railsベンチマーク上の結合構成としての結果を反映しています。[6]

## 未確認の汎用性とサードパーティツールの利用規約

2026年12月14日時点で、Railsベンチマークのスコアが他のプログラミングエコシステムやエンタープライズコードベースへどの程度一般化できるかは未確認です。さらに、Antigravityと外部のサードパーティツールを併用して接続する際の公式ポリシー規則、許可条件、またはアカウント制限に関するコミュニティでの議論についても、確認済みの一次ドキュメントでは正式に明確化されていません。[2][6]

## よくある質問

### Google AntigravityとGoogle Antigravity CLIの違いは何ですか？

Google Antigravityはスタンドアロンのデスクトップアプリ、エディタ連携、ブラウザツールを含む包括的なエージェンティック開発プラットフォームであるのに対し、Google Antigravity CLIはコマンドラインツール（agy）を扱うものです。 [1][2][7]

### Ruby on Rails AIベンチマークではAntigravityについて何が測定されましたか？

Ruby on Rails公式AI評価ではRailsプロジェクトにおけるコーディングタスクの完了度を測定しています。2026年12月14日時点の閲覧では、Gemini 4 NeonとAntigravityの組み合わせが平均タスクスコア69.6%を示しました。 [6]

### Google Antigravityはいつ最初に発表され、最近のバージョンは何ですか？

Googleは2025年11月20日にGoogle Developers BlogでAntigravityを発表し、公式変更履歴には2026年12月11日にバージョンv2.40.0が記載されています。 [3][7]

### Google Antigravity内のエージェントはどの環境で動作できますか？

Googleの公式紹介およびドキュメントによると、Antigravityのエージェントはコードエディタ、ターミナル、統合ブラウザを横断してタスクを計画、実行、検証できます。 [1][5][7]

## 引用できる文

- Googleは2025年11月20日、エージェントがエディタ、ターミナル、ブラウザを横断してタスクを計画、実行、検証できるエージェンティック開発プラットフォームとしてGoogle Antigravityを発表しました。 [1][5][7]
- Google Antigravityの公式変更履歴には、2026年12月11日にバージョンv2.40.0が記録されています。 [3]
- 2026年12月14日時点の閲覧で、Ruby on Railsの公式AIベンチマークはGemini 4 NeonとAntigravityの組み合わせに対して平均タスクスコア69.6%を記録しました。 [6]
- GoogleはAntigravityプラットフォーム向けに、公式の入門ドキュメント、ブラウザドキュメント、およびGoogle Codelabsのチュートリアルを提供しています。 [2][4][5]

## 年表

- 2025-11-20: GoogleがGoogle Developers Blogで新しいエージェンティック開発プラットフォームとしてGoogle Antigravityを発表。 [7]
- 2026-12-11: Google Antigravityの変更履歴にリリース項目v2.40.0を公開。 [3]
- 2026-12-14: Ruby on Rails公式AIベンチマークにGemini 4 NeonとAntigravityの組み合わせの平均タスクスコア69.6%が掲載。 [6]

## 出典

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (閲覧 2026-12-14; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (閲覧 2026-12-14; tier 3: official site)
3. Changelog (v2.40.0) - Google Antigravity Documentation. Google. 公開 2026-12-11. https://antigravity.google/docs/changelog/ (閲覧 2026-12-14; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (閲覧 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (閲覧 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (閲覧 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. 公開 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (閲覧 2026-12-14; tier 3: official site)

## このページを引用する

Mimirwiki. "Google Antigravity." 版 bb4cc960, 2026-12-14. https://mimirwiki.com/ja/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/ja/wiki/google-antigravity](https://mimirwiki.com/ja/wiki/google-antigravity)
