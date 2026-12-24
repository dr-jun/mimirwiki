---
title: "Pi Roam"
subtitle: "EarendilによるAIエージェント向けの実験的なオープンソース・マルチプレイヤープラットフォーム"
canonical_url: https://mimirwiki.com/ja/wiki/pi-roam
language: ja
page_class: entity
revision_sha256: bbe3af0f72ff44e5aa2ef64dbfe571c6d062ca25c3c949968a3ba444b08f7e88
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/pi-roam.md
  txt: https://mimirwiki.com/ja/wiki/pi-roam.txt
  json: https://mimirwiki.com/ja/wiki/pi-roam.json
  jsonld: https://mimirwiki.com/ja/wiki/pi-roam.jsonld
translations:
  en: https://mimirwiki.com/wiki/pi-roam
  ko: https://mimirwiki.com/ko/wiki/pi-roam
  zh: https://mimirwiki.com/zh/wiki/pi-roam
  es: https://mimirwiki.com/es/wiki/pi-roam
  de: https://mimirwiki.com/de/wiki/pi-roam
  fr: https://mimirwiki.com/fr/wiki/pi-roam
  pt: https://mimirwiki.com/pt/wiki/pi-roam
  ru: https://mimirwiki.com/ru/wiki/pi-roam
  it: https://mimirwiki.com/it/wiki/pi-roam
  hi: https://mimirwiki.com/hi/wiki/pi-roam
  ar: https://mimirwiki.com/ar/wiki/pi-roam
---

> Canonical page: [https://mimirwiki.com/ja/wiki/pi-roam](https://mimirwiki.com/ja/wiki/pi-roam)

# Pi Roam

> Pi Roamは、Earendil Inc.が2026年12月21日にパブリックアルファ版として公開した実験的なオープンソースのマルチプレイヤーAIエージェントプラットフォームであり、基盤となるPiツールキットやEarendil社自体とは区別される。ユーザーが管理するハードウェア上でセルフホストしてブラウザ経由でアクセスし、チームでセッションやエージェント作成のプラグインを共有できるが、公式ドキュメントによれば従来のオペレーティングシステムではなく、アルファ版ではサンドボックス機能を備えていない。

Pi Roamは、ウィーンを拠点とするパブリック・ベネフィット・コーポレーション（公益法人）であるEarendil Inc.が2026年12月21日に公開したオープンソースのパブリックアルファ版ワークスペースおよびプラットフォームであり、複数の参加者やデバイス間でAIエージェントを実行、拡張、共有するためのものである。公式ドキュメントではPi Roamを「実験的なエージェント型オペレーティングシステムおよびプラットフォーム（experimental agentic operating system and platform）」と表現しているが、これは汎用的なカーネル型オペレーティングシステムではなく、ブラウザからアクセス可能なセルフホスト型サーバーおよびプラグイン環境であることを意味する。Pi Roamは、Mario Zechnerが開発した最小構成のオープンソースAIエージェントハーネスであるPiのほか、Pi DurableランタイムおよびChordシステムを基盤として構築されている。

**別名:** Earendil Pi Roam, Pi agentic OS, @earendil-works/pi-roam

## 主要な事実

- **パブリックアルファ版公開日:** 2026年12月21日 [3]
- **開発元・本社:** Earendil Inc.（パブリック・ベネフィット・コーポレーション、ウィーン） [1]
- **シード資金調達:** 2,500万ドル（USV、Accel、Balderton） [1]
- **リポジトリ・ライセンス:** earendil-works/pi モノレポ（apps/roam）、MIT License (時点 2026-12-24) [7]
- **Pi Durableの週間ダウンロード数（CEO公表値）:** 週240万回 (時点 2026-12-21) [1]

## ファクトシート

- **製品名:** Pi Roam（パッケージ名 @earendil-works/pi-roam） [7]
- **ステータス:** パブリックアルファ（実験的なエージェント型オペレーティングシステムおよびプラットフォーム） (時点 2026-12-24) [4]
- **公開日:** 2026年12月21日 [3]
- **開発元:** Earendil Inc.（ウィーン、パブリック・ベネフィット・コーポレーション） [1]
- **主要人物:** Colin Daymond Hanna（CEO、共同創業者）、Armin Ronacher（共同創業者）、Mario Zechner（Pi開発者） [1]
- **基盤技術:** Pi、Pi Durable、Chord [3]
- **ライセンス（GitHub）:** earendil-works/pi リポジトリルートにおけるMIT License（apps/roam内に個別のLICENSEはなし） (時点 2026-12-24) [7]
- **GitHubスター数（earendil-works/pi）:** 129,349（16,803フォーク） (時点 2026-12-24) [7]
- **オプションの有料サービス:** Radius（有料の推論およびRoamingネットワーク機能。Roamingはアルファ期間中無料） [2]

## Pi、Pi Roam、Earendilの区別

Pi Roam、Pi、およびEarendilは同一のエコシステムにおける3つの異なる要素を指しており、混同すべきではない。[3][4]

| 名称 | 分類 | 役割 | 出典 |
| --- | --- | --- | --- |
| Earendil Inc. | 企業 | Armin RonacherとColin Daymond Hannaにより2025年に設立された、ウィーン拠点のパブリック・ベネフィット・コーポレーション | [1][2] |
| Pi (`earendil-works/pi`) | オープンソースツールキットおよびCLI | Mario Zechnerが開発したモデル非依存・最小構成のAIエージェントハーネス（Pi AI、Pi Durable、Pi CLIを含む） | [3][5][7] |
| Pi Roam (`apps/roam`) | 実験的プラットフォーム | Pi DurableおよびChord上に構築され、2026年12月21日にパブリックアルファ版として公開された、ブラウザからアクセス可能なセルフホスト型マルチプレイヤー環境 | [3][4] |
| Radius | オプションの有料サービス | モデル推論およびデバイス間のRoaming接続を提供するEarendilの商用サービス | [1][5] |

2026年12月21日、EarendilはUnion Square Ventures（Fred Wilson）、Accel（Daniel Levine）、およびBalderton Capital（Daniel Waterhouse）が主導する2,500万ドルのシードラウンドを発表した。[1][2] 報道で挙げられたエンジェル投資家には、Peter Steinberger（OpenClaw開発者）、Tobi Lütke、Cal Hendersonなどが含まれる。[1][2] TechCrunchおよびBeantownMVによれば、Piの開発者であるMario Zechnerは2026年4月にEarendilへ参画し、主要株主としてPiを同社に持ち込んだ。[1][2]

## Pi Roamの仕組み

Earendilの公式ドキュメントでは、Pi RoamをWindows、macOS、Linuxを置き換える従来のコンピュータ用オペレーティングシステムではなく、「実験的なエージェント型オペレーティングシステムおよびプラットフォーム」と定義している。[4] 各ユーザーは自身が管理するハードウェア上で独自のサーバー（「Pi」と呼ばれる）を実行し、サードパーティのクラウドではなくローカルに会話、ドキュメント、認証情報を保持する。[3][4] 軽量なデスクトップアプリやモバイル・デスクトップのブラウザはオープンなWebプロトコルを介してそのサーバーに接続し、招待されたゲストはアカウントを作成することなくブラウザで共有セッションのリンクを開くことができる。[2][3]

Pi Roamでは最小限の基盤を除くほぼすべての要素がプラグインとして構成されており、組み込みのCodingアプリ、ドキュメント種別、エージェントツール、マシン、モデルプロバイダーもプラグインに含まれる。[3][4] プラグインは`plugin.json`マニフェストとコードを含むフォルダであり、`pi-roam plugin install`コマンドを使ってnpmパッケージ、Gitリポジトリ、またはローカルディレクトリからインストールできるほか、ホストマシンへのアクセス権を持つエージェントがセッション内でリアルタイムにプラグインを作成・変更することも可能である。[3][4] Earendilは共同作業の例として、社内の課題トリアージボット、フォント編集用の一時的な共有グリフエディタ、フロントエンドWeb開発での共同作業、プロンプト経由で更新されるブラウザベースのゲームなどを挙げている。[1]

Pi Roam内部のアクセス管理は、プラグインで定義されたアイテム（`things`）を保持する入れ子構造のワークスペース（`Global`、プロジェクトワークスペース、および`sessions`）によって整理されている。[4] ユーザー、グループ、およびセッションエージェントにはロール（`Viewer`、`Participant`、`Editor`、`Admin`、または`None`）が付与され、特定の場所における読み取り（Read）、書き込み（Write）、使用（Use）などの権限が制御される。[4] Pi RoamはPi CLIを置き換えるものではなく、Earendilは両製品の機能が現時点ではまだ1対1で対応していないと説明している。[3]

## PiおよびPi Roamのライセンスとビジネスモデル

2026年12月24日時点のGitHubにおいて、Pi Roamは独立したリポジトリを持たず、そのソースコードは`earendil-works/pi`モノレポ内の`apps/roam`ディレクトリに配置されている（`apps/roam/package.json`でのバージョンは`1.11.0`）。[7] `earendil-works/pi`のルートにある`LICENSE`ファイルはMIT License（`Copyright (c) 2026 Earendil Inc.`）である一方、`apps/roam`には個別の`LICENSE`ファイルがなく、`package.json`にも個別の`license`フィールドは宣言されていない。[7] 2026年12月24日時点で、`earendil-works/pi`リポジトリは129,349個のGitHubスターと16,803個のフォークを獲得している。[7]

PiおよびPi Roamはサブスクリプションなしで無料ダウンロードおよびセルフホストが可能である一方、Earendilはオプションの有料インフラサービスとしてRadiusを運営している。[2][5] Radiusは単一アカウントを通じた複数モデルの推論機能を提供するほか、他のデバイスからセルフホストされたPi Roamサーバーへリモートアクセスしたり外部へリンクを共有したりするためのRoamingネットワーク層を提供する。[2][5] BeantownMVの報道によると、Roamingはパブリックアルファ期間中は無料であり、CEOのColin Daymond Hannaは将来的にバックアップ、ストレージ、リモートコンピュート機能を追加する予定であるものの、RadiusなしでもPi Roamが機能する状態は維持するとしている。[2] またTechCrunchの記事においてHannaは、クラッシュから復旧可能な長時間実行エージェント向けに2026年10月にリリースされたPi Durableが週に240万回ダウンロードされていると述べたが、このダウンロード数はCEOによる公表値であり、記事内で独立した監査は引用されていない。[1]

## Piハーネスを評価した研究とベンチマーク

2026年に公表された2つの外部評価では、（2026年12月21日に公開されたマルチプレイヤーのPi Roamプラットフォームではなく）基盤となるPiハーネスが検証された。[8][9]

- **Databricks社内ベンチマーク（2026年7月8日）:** Databricksは、Python、Go、TypeScript、Scala、Rustにわたる数百万行規模の自社コードベースから、人間が作成しマージされたプルリクエストを用いて社内コーディングベンチマークを構築し、LLMによる判定ではなくホールドアウトされたテストを用いて完了度を採点した。[9] Databricksの報告によれば、同じモデルを同じ思考負荷（thinking effort）で異なるハーネス（`Claude Code`/`Codex`対`Pi`）上で実行したところ、同等の品質でありながらタスクコストに2×を超える差が生じるケースがあり、Piが1ターンあたりに送信するコンテキスト量が約3×少ないことが指摘された。[9]
- **HarnessTaxプレプリント（`arXiv:2612.05657`、2026年12月3日）:** 研究者のMelissa Z. Pan、Shuo Yang、Negar Arabzadeh、Wei-Lin Chiang、Ion Stoica、およびMatei Zahariaは、4つのベンチマーク（SWE-bench Lite、Terminal-Bench 2.0、Terminal-Bench 4.0、Terminal-Bench Science 0.1）にわたり、3つのハーネス（Claude Code、Codex、Pi）で8つのモデルを評価した。[8] この査読前プレプリントでは、Terminal-Bench 4.0上でClaude Fable 5を実行した際、Claude CodeはPiの2.1×のコストがかかった一方で、成功率に統計的に検出可能な差は見られなかった。著者らは追加コストの大部分が、システムプロンプト、未使用のツール定義、およびモデル呼び出しのたびに再送信される蓄積コンテキストに起因すると分析している。[8]

またTechCrunchは、DeepSeek、Cloudflare、Vercel、Hugging Faceなどの企業がPiを基盤として構築を行っているほか、Microsoft、Salesforce、Nvidia、AdobeがPiを統合していると報じた。[1] 上記のベンチマーク結果はPiハーネス上でのシングルユーザー向けコーディング処理に適用されるものであり、Pi Roamのマルチユーザーサーバー性能を測定したものではない。[8][9]

## Pi Roamのパブリックアルファ版における制限事項

Earendilは、2026年12月21日に公開されたPi Roamのパブリックアルファ版におけるいくつかの制限事項を挙げている。[2][3]

- **エージェントのサンドボックス非対応:** 現在、エージェントはホストマシンへの完全なアクセス権を持って実行される（Earendilはこれを「yolo mode」と表現している）。ロール（`Viewer`、`Participant`、`Editor`、`Admin`）はユーザーやエージェントがPi Roam内部でアクセスできる対象を制限するものであり、エージェントがホストマシンのシェルで実行できる操作を制限するものではない。[3][4]
- **プラットフォーム間の格差:** Windows向けデスクトップビルドは実験的段階でありmacOS版より開発が遅れているほか、Webアプリはデスクトップおよびモバイルのブラウザで動作するものの、Linux向けデスクトップアプリはまだ存在しない。[3]
- **未実装機能とターミナルとの機能差:** Pi Roamには組み込みのバックアップ機能やスケジュール実行タスクがまだ含まれておらず、Pi CLIのターミナルインターフェースともまだ機能面で一致していない。[3]

2026年12月24日時点で、将来的なRadiusの機能（バックアップ、ストレージ、リモートコンピュート）の商用価格、エンタープライズ向けセキュリティ認証、およびPi Roam自体の独立したベンチマークは確認されていない。[2]

## よくある質問

### Pi Roamは従来のオペレーティングシステムですか？

いいえ。公式ドキュメントではPi Roamを「実験的なエージェント型オペレーティングシステムおよびプラットフォーム」と呼んでいます。これはWindows、macOS、Linuxを置き換えるカーネル型のオペレーティングシステムではなく、Pi DurableとChordの上に構築された、ブラウザからアクセス可能なセルフホスト型サーバーおよびプラグイン環境です。 [3][4]

### Pi、Pi Roam、Earendilはどのような関係にありますか？

Earendil Inc.はこのエコシステムを手がけるウィーン拠点のパブリック・ベネフィット・コーポレーションです。PiはMario Zechner（2026年4月にEarendilへ参画）が開発した最小構成のオープンソースAIエージェントツールキットおよびCLIです。Pi Roamは、Pi DurableとChordの上に構築され、2026年12月21日にパブリックアルファ版として公開された別のマルチプレイヤープラットフォームです。 [1][3]

### Pi Roamには独自のGitHubリポジトリやライセンスがありますか？

2026年12月24日時点で、Pi Roamは独立したリポジトリではなく、`earendil-works/pi`モノレポ内の`apps/roam`ディレクトリに配置されています。リポジトリのルートにはMIT License（`Copyright (c) 2026 Earendil Inc.`）が適用されており、`apps/roam`内に個別の`LICENSE`ファイルはありません。 [7]

### HarnessTaxやDatabricksの調査では実際に何がテストされましたか？

いずれの調査も、Pi Roamではなく基盤となるPiハーネスをテストしたものです。2026年7月8日、Databricksは社内のPRベンチマークにおいて、同一モデル・同一負荷でClaude Code/CodexとPiを比較した際、一部のケースで2×を超えるタスクコストの差が生じたと報告しました。2026年12月3日のHarnessTaxプレプリント（`arXiv:2612.05657`）では、Terminal-Bench 4.0でClaude Fable 5を実行した際、Claude CodeはPiの2.1×のコストがかかった一方、成功率に統計的に検出可能な差はなかったと報告されています。 [8][9]

### パブリックアルファ版のPi Roamはサンドボックス化されていますか？

いいえ。Earendilは、2026年12月21日公開のアルファ版におけるエージェントはサンドボックス化されておらず、ホストマシンへの完全なアクセス権を持って動作すると説明しています。Pi Roam内のロールはワークスペース内のオブジェクトへのアクセスを制御するものであり、エージェントがホストのシェルで実行できる内容を制御するものではありません。 [2][3]

## 引用できる文

- 2026年12月21日、ウィーンを拠点とするパブリック・ベネフィット・コーポレーションのEarendil Inc.は、USV、Accel、Baldertonが主導する2,500万ドルのシードラウンドの発表とともに、Pi Roamをパブリックアルファ版として公開した。 [1][3]
- 公式ドキュメントでは、Pi RoamをWebブラウザ経由でアクセスするセルフホスト型サーバーとして動作する「実験的なエージェント型オペレーティングシステムおよびプラットフォーム」と説明している。 [4]
- Piの開発者であるMario Zechnerは2026年4月にEarendilへ参画しており、Armin Ronacherが共同創業者、Colin Daymond HannaがCEOを務めている。 [1][2]
- EarendilのCEOであるColin Daymond HannaはTechCrunchに対し、Pi Durableが週に240万回ダウンロードされていると語った。 [1]
- Pi Roamのソースコードは、ルートでMIT Licenseを採用している`earendil-works/pi` GitHubリポジトリ内の`apps/roam`に配置されている。 [7]
- 2026年12月3日のHarnessTaxプレプリント（`arXiv:2612.05657`）では、Terminal-Bench 4.0上でClaude Fable 5を実行した際、Claude CodeはPiの2.1×のコストがかかったが、成功率に統計的に検出可能な差はなかった。 [8]

## 年表

- 2025-08-09: `earendil-works/pi`のGitHubリポジトリが作成される。 [7]
- 2026-04-01: TechCrunchおよびBeantownMVが報じた、Pi開発者のMario ZechnerがPiとともにEarendilへ参画した月。 [1][2]
- 2026-07-08: Databricksが、Pi、Claude Code、Codexなどのハーネスを比較する社内のコーディングエージェント・ベンチマークを公開。 [9]
- 2026-12-03: 研究者らが、4つのベンチマークでClaude Code、Codex、Piを比較したHarnessTaxプレプリント（`arXiv:2612.05657`）を投稿。 [8]
- 2026-12-21: EarendilがPi Roamをパブリックアルファ版として公開し、2,500万ドルのシードラウンドを発表。 [1][3]

## 出典

1. Earendil releases Pi Roam, an open source agentic operating system. TechCrunch. 公開 2026-12-21. https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/ (閲覧 2026-12-24; tier 2: academic or news)
2. Earendil raises $25 million seed and opens Pi Roam to public testing. Seed Stories (Beantown Media Ventures). 公開 2026-12-21. https://beantownmv.com/earendil-25m-seed-pi-roam/ (閲覧 2026-12-24; tier 2: academic or news)
3. Pi Goes Roaming | Earendil. Earendil. 公開 2026-12-21. https://earendil.com/posts/pi-roam/ (閲覧 2026-12-24; tier 3: official site)
4. Pi Roam · Pi · Earendil Docs. Earendil. 公開 2026-12-21. https://docs.earendil.com/pi/latest/roam (閲覧 2026-12-24; tier 3: official site)
5. Pi: the agent harness that's yours. Earendil. https://pi.dev/ (閲覧 2026-12-24; tier 3: official site)
6. Pi Roam: craft anything, with anyone, anywhere. Earendil. https://pi.dev/roam (閲覧 2026-12-24; tier 3: official site)
7. GitHub - earendil-works/pi. GitHub / Earendil. https://github.com/earendil-works/pi (閲覧 2026-12-24; tier 3: official site)
8. HarnessTax: How Much Does the Harness Matter for Coding Agents?. arXiv. 公開 2026-12-03. https://arxiv.org/abs/2612.05657 (閲覧 2026-12-24; tier 2: academic or news)
9. Benchmarking Coding Agents on Databricks' Multi-Million Line Codebase. Databricks. 公開 2026-07-08. https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase (閲覧 2026-12-24; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Pi Roam." 版 bbe3af0f, 2026-12-24. https://mimirwiki.com/ja/wiki/pi-roam
---

Canonical page: [https://mimirwiki.com/ja/wiki/pi-roam](https://mimirwiki.com/ja/wiki/pi-roam)
