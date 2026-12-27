---
title: "Bazel"
subtitle: "Googleの社内ツールBlazeから派生したオープンソースの多言語ビルドおよびテストシステム"
canonical_url: https://mimirwiki.com/ja/wiki/bazel
language: ja
page_class: entity
revision_sha256: 7166c1441b1dc00bea7a8f110209ffb969cd8f4b49e8364f41e1953d74f729b2
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/bazel.md
  txt: https://mimirwiki.com/ja/wiki/bazel.txt
  json: https://mimirwiki.com/ja/wiki/bazel.json
  jsonld: https://mimirwiki.com/ja/wiki/bazel.jsonld
translations:
  en: https://mimirwiki.com/wiki/bazel
  ko: https://mimirwiki.com/ko/wiki/bazel
  zh: https://mimirwiki.com/zh/wiki/bazel
  es: https://mimirwiki.com/es/wiki/bazel
  de: https://mimirwiki.com/de/wiki/bazel
  fr: https://mimirwiki.com/fr/wiki/bazel
  pt: https://mimirwiki.com/pt/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  it: https://mimirwiki.com/it/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/ja/wiki/bazel](https://mimirwiki.com/ja/wiki/bazel)

# Bazel

> Bazelは、Linux、macOS、Windows上で、Java、C++、Go、Android、iOSなどの言語を用いた大規模なモノレポやマルチリポジトリプロジェクトのビルドとテストを自動化する。デュアルリリースモデルを採用しており、隔週のローリングリリース（Bazel 10）と長期サポート（LTS）リリースを組み合わせている。LTSはActive LTSの9.4.0（2028年12月までサポート）を筆頭に、Maintenanceリリースの8.9.0および7.7.3が並行して提供されている。また、2026年10月のBazelConでは、Linux Foundation傘下のベンダー中立な組織としてBUILD Foundationが発表された。2026年11月19日に起票されたGitHub Issue #32824では、メンテナらが最終的にJVMの排除を目指すJavaからRustへの段階的な移行計画「Project Skymetal」を提案した。リモートキャッシュを多用するビルドの初期プロトタイピングに基づき、この提案では達成済みの結果ではなく目標値として、ピーク時のプロセスRSSの50%以上の削減と、CPU時間および実経過時間（ウォールタイム）の25%以上の短縮を掲げているが、完了時期は確定していない。

Bazel（ベイゼル）は、Googleによって公開され、同社の社内ビルドシステムであるBlazeから派生したオープンソースのソフトウェアビルドおよびテスト自動化ツールである。Apache-2.0ライセンスの下で提供され、主にJavaで記述されており、Starlark設定ファイル、インクリメンタルな依存関係解析、キャッシュ、およびリモート実行を用いて、多言語・マルチプラットフォームのビルドをサポートする。

**別名:** bazelbuild/bazel, Project Skymetal

## 主要な事実

- **ライセンス:** Apache-2.0 [6]
- **主な実装言語:** Java（BUILDファイルはStarlarkで記述） [2]
- **Active LTSリリース:** Bazel 9.4.0（2028年12月サポート終了） (時点 2026-12-27) [4]
- **GitHubリポジトリ:** 26,251スター / 4,750フォーク（2014年6月12日作成） (時点 2026-12-27) [6]
- **Project Skymetalの目標:** ピークRSS 50%以上削減、CPU・実経過時間 25%以上短縮（未達成の目標値） (時点 2026-12-27) [7]

## ファクトシート

- **プロジェクト:** Bazel (bazelbuild/bazel) [5]
- **社内での系譜:** Google Blaze [3]
- **ビルド記述言語:** Starlark [2]
- **ライセンス:** Apache-2.0 [6]
- **主な実装言語:** Java [6]
- **対応プラットフォーム:** Linux、macOS、Windows [1]
- **リポジトリ作成日:** 2014年6月12日 [6]
- **サポート中のLTS系統:** 9.4.0（Active）、8.9.0および7.7.3（Maintenance） [4]

## 概要、Blazeの系譜、および主要機能

**Bazel**は、小規模なプロジェクトから巨大なモノレポに至るまで、多言語・マルチプラットフォームのコードベース全体でコンパイラ、リンカ、パッケージャを実行するオープンソースのビルドおよびテストツールである[1][3]。Googleの社内ビルドツールである**Blaze**から発展したものであり、コードベースの一部には現在もその名称が残っているが、プロジェクトの公式ドキュメントではオープンソース版をBazelと呼ぶよう求めている[3]。GitHubリポジトリ（`bazelbuild/bazel`）は**2014年6月12日**に作成され、**Apache-2.0**ライセンスを採用し、主に**Java**で実装されている。2026年12月27日時点で**26,251スター**、**4,750フォーク**、**2,549件の未解決Issueおよびプルリクエスト**を記録している[5][6]。

Bazelのワークフローにおける中核的な概念は以下の通りである[1][2][3]。

- **StarlarkによるBUILDファイル:** 開発者は、決定論的で構造化された設定のために設計されたドメイン固有拡張言語である**Starlark**を用いて、`BUILD`ファイル内にビルドターゲット、入力、依存関係、およびビルドルールを宣言する[2]。
- **3段階のビルドパイプライン:** Bazelは関連する`BUILD`ファイルを読み込み、入力と依存関係を解析してアクショングラフを構築した上で、影響を受けるターゲットのみをインクリメンタルに再ビルドしながらビルドアクションを実行する[1][2]。
- **キャッシュとリモート実行:** 組み込みのローカルキャッシュおよび分散キャッシュに加え、オプションのリモート実行機能により、チームは**Linux、macOS、Windows**にわたるリモートビルドクラスタへビルドやテストをオフロードできる[1][3]。
- **多言語対応ルール:** 組み込みルールおよびコミュニティが保守するルールにより、**Java、C++、Go、Android、iOS**を含む多様な言語やエコシステムをカバーしている[1][3]。

## リリースモデルとサポート対象バージョン

Bazel 4.0以降、プロジェクトは2つの並行するリリーストラックを維持している。約2週間ごとに作成される**ローリングリリース**（Google社内のBlazeベースラインと同期し、バックポートは行われない）と、**長期サポート（LTS）リリース**である[4]。

| トラック | サポート段階 | 最新バージョン | サポート終了時期 |
| --- | --- | --- | --- |
| **Bazel 10** | Rolling（ローリング） | ローリングリリースページ参照 | 該当なし [4] |
| **Bazel 9** | **Active（アクティブ）** | **`9.4.0`** | **2028年12月** [4] |
| **Bazel 8** | Maintenance（メンテナンス） | `8.9.0` | 2027年12月 [4] |
| **Bazel 7** | Maintenance（メンテナンス） | `7.7.3` | 2026年12月 [4] |
| **Bazel 6 / 5 / 4** | Deprecated（廃止） | `6.6.0` / `5.4.1` / `4.2.4` | 2025年12月 / 2025年1月 / 2024年1月 [4] |

## BUILD FoundationとBazelCon 2026

アムステルダムで開催された**BazelCon 2026**（EngFlowによる10月20日の振り返り記事によれば500名以上のビルドエンジニアが参加）において、登壇者らは**Linux Foundation**傘下に**BUILD Foundation**を設立することを発表した。これは、GoogleのコアBazelチームと連携しつつ、開発者ツールへの資金提供や長期的なエコシステムのロードマップ調整を行うベンダー中立な拠点を提供することを目的としている[8][9]。

また、カンファレンスの振り返りレポートでは、開発者のワークロードの変化も強調された。Git worktree内で複数のAIコーディングエージェントが並列実行されることで複数のBazelサーバーが同時に起動され、ローカルマシンとCIシステムの双方でメモリおよびCPUへの負荷が増大していることが指摘された[8][9]。

## Project Skymetal: Rustへの段階的移行提案

**2026年11月19日**、Bazelメンテナの`meisterT`はGitHub Issue **`#32824`**（*Project Skymetal: Incrementally Porting Bazel from Java to Rust*、2026年12月27日時点でコメント10件）を起票し、BazelCon 2026で初めて公開された試験的かつ段階的な移行計画の詳細を明らかにした[7][8]。この提案は、Build APIとStarlarkのセマンティクスを損なわずにおおむね既存の挙動を維持したまま移植を行い、最終的には**JVMを完全に排除**することで、起動レイテンシ、**150〜300 MBのMetaspace**、およびデュアルヒープ間のブリッジに伴うオーバーヘッドを解消することを目指している[7]。

初期プロトタイピングに基づき、この提案では大半のアクションがリモートキャッシュにヒットするビルドにおいて、以下のような**目標値**（達成済みまたは本番環境に導入済みの結果ではない）を設定している[7]。

- **メモリ目標:** **ピーク時のプロセスRSSを50%以上削減**（未達成の目標値）[7]。
- **パフォーマンス目標:** **CPU時間および実経過時間（ウォールタイム）を25%以上短縮**（未達成の目標値）。移行するサブシステムが増えるにつれて効果が複合的に高まるとされる[7]。

同Issueでは、他の選択肢ではなく**Rust**および**同一プロセス内での段階的移行（incremental in-process）**設計が選ばれた理由も説明されている。**Go**は大規模ヒープやProtocol Buffersを多用する処理経路においてガベージコレクション（GC）のオーバーヘッドが残り、**Zig**はBazelの規模と寿命に見合うほどまだ十分に安定していないと判断され、**C++**はデータ競合やライフタイム管理のリスクにより並行Skyframe DAG評価を複雑化させるためである[7]。Rustは決定論的なメモリ解放とコンパイル時のスレッド・メモリ安全性を備えるとともに、**`buck2`**や**`starlark-rust`**といった先行事例を活用できる[7]。また、ビルドルールや各種連携機能にわたる20年分の**ハイラムの法則（Hyrum's Law）**を挙げ、チームはゼロからの全面書き直し（クリーンスレート方式）を退けた。これにより、Javaを継続的なオラクル（正解基準）として機能させつつ、移植された部分を**段階的なフィーチャーフラグ**の背後で順次リリースし、`PathFragment`などのコア型を両言語からインプレースで読み取れる**シングルコピーの`#[repr(C)]`オフヒープメモリレイアウト**を介して共有するアプローチを採っている[7]。

2026年12月27日時点で、Project Skymetalは依然として**未完了のトラッキング提案**の段階にあり、確定した完了スケジュールはなく、Skyframeエンジン自体の移行開始時期も未定であり、検証済みのエンドツーエンドの本番ベンチマーク結果も存在しない[7]。

## よくある質問

### Bazelは何のために使われますか？

Bazelは、Googleの社内システムであるBlazeから派生したオープンソースのビルドおよびテスト自動化ツールです。Linux、macOS、Windows上で、Java、C++、Go、Android、iOSなどの言語にわたるインクリメンタルでキャッシュ可能かつリモート実行可能なビルドをサポートします。 [1][3]

### BazelのBUILDファイルは何という言語で書かれていますか？

BazelのBUILDファイルおよびカスタムビルドルールは、構造化されたドメイン固有拡張言語であるStarlarkで記述されます。 [2]

### 現在サポートされているBazelのバージョンはどれですか？

Bazel 9.4.0がActive LTSリリース（2028年12月までサポート）であり、Bazel 8.9.0（2027年12月まで）とBazel 7.7.3（2026年12月まで）がMaintenance段階にあります。また、Bazel 10が隔週のローリングリリーストラックで提供されています。 [4]

### Project Skymetalとは何ですか？

Project Skymetalは、Build APIとStarlarkのセマンティクスを維持しつつ最終的にJVMを排除することを目指して、同一プロセス内でBazelをJavaからRustへ段階的に移植する提案（2026年11月19日に起票されたGitHub Issue #32824）です。 [7]

### Project Skymetalはすでにメモリ50%削減とCPU 25%削減を達成しましたか？

いいえ。GitHub Issue #32824において、ピーク時のプロセスRSSの50%以上の削減およびCPU時間と実経過時間の25%以上の短縮は、リモートキャッシュを多用するビルドの初期プロトタイピングに基づく「目標値」として明記されており、本番環境で達成された結果ではありません。完了時期も確定していません。 [7]

### なぜBazelの移行提案ではGo、Zig、C++ではなくRustが選ばれたのですか？

Issue #32824によれば、Goは大規模ヒープでのGCオーバーヘッドが残り、Zigはこのコードベースの規模に対してまだ十分に安定していないと判断され、C++は並行Skyframe DAG評価におけるデータ競合やライフタイムのリスクが懸念されたためです。Rustは決定論的なメモリ解放、コンパイル時の安全性に加え、buck2やstarlark-rustといった先行事例を備えています。 [7]

## 引用できる文

- BazelはGoogleの社内システムBlazeから派生したApache-2.0ライセンスのオープンソースビルド・テストツールであり、BUILDファイルやルールの記述にStarlarkを使用する。 [2][3][6]
- 2026年12月27日時点で、GitHub上のbazelbuild/bazel（2014年6月12日作成）は26,251スター、4,750フォーク、2,549件の未解決Issueおよびプルリクエストを記録しており、主な実装言語はJavaである。 [6]
- Bazelのサポートマトリクスでは、Bazel 10がRolling、Bazel 9.4.0がActive LTS（2028年12月サポート終了）、Bazel 8.9.0がMaintenance（2027年12月サポート終了）、Bazel 7.7.3がMaintenance（2026年12月サポート終了）と位置づけられている。 [4]
- アムステルダムで開催されたBazelCon 2026において、資金提供とエコシステム調整のためのベンダー中立な拠点として、Linux Foundation傘下のBUILD Foundationが発表された。 [8][9]
- GitHub Issue #32824（Project Skymetal、2026年11月19日起票）は、Build APIやStarlarkのセマンティクスを変更することなく、最終的にJVM（150〜300 MBのMetaspaceを含む）を排除することを目指し、同一プロセス内でJavaからRustへ段階的に移植することを提案している。 [7]
- Project Skymetalは初期プロトタイピングに基づき、リモートキャッシュを多用するビルドにおいて、ピーク時のプロセスRSSの50%以上の削減およびCPU時間と実経過時間の25%以上の短縮を（達成済みの結果ではなく）目標として掲げている。 [7]
- Project Skymetalは、段階的なフィーチャーフラグの背後で移行を進めるにあたり、JavaとRustの間で共有されるシングルコピーの#[repr(C)]オフヒープメモリレイアウト（PathFragmentなど）を採用している。 [7]

## 年表

- 2014-06-12: GitHubリポジトリ「bazelbuild/bazel」が作成される。 [6]
- 2026-10-20: EngFlowがBazelCon 2026の振り返り記事を公開し、BUILD Foundationの発表とGoogleによる初期のSkymetal構想を取り上げる。 [8]
- 2026-10-21: Julio Merinoのブログ「Blog System/5」がBazelCon 2026の振り返り記事を公開し、BUILD Foundation、AIエージェントの並列実行による負荷、およびProject Skymetalについて言及する。 [9]
- 2026-11-19: BazelメンテナのmeisterTがGitHub Issue #32824を起票し、Project SkymetalにおけるJavaからRustへの段階的移行計画とパフォーマンス目標を概説する。 [7]
- 2026-12-27: GitHub Issue #32824が更新され（コメント計10件）、bazelbuild/bazelリポジトリは26,251スターおよび4,750フォークに到達する。 [6][7]

## 出典

1. Bazel official homepage. Bazel Project. https://bazel.build/ (閲覧 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (閲覧 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (閲覧 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (閲覧 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (閲覧 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (閲覧 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). 公開 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (閲覧 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. 公開 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (閲覧 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). 公開 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (閲覧 2026-12-27; tier 3: official site)

## このページを引用する

Mimirwiki. "Bazel." 版 7166c144, 2026-12-27. https://mimirwiki.com/ja/wiki/bazel
---

Canonical page: [https://mimirwiki.com/ja/wiki/bazel](https://mimirwiki.com/ja/wiki/bazel)
