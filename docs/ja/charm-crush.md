---
title: "Crush (Charm)"
subtitle: "複数のLLM・LSP・MCPに対応するCharmbraceletのクロスプラットフォーム端末AIコーディングエージェント"
canonical_url: https://mimirwiki.com/ja/wiki/charm-crush
language: ja
page_class: entity
revision_sha256: bea86f86c8577012474d666b172b6d567554d51e53dad2e2ca6351a088f9f79b
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/charm-crush.md
  txt: https://mimirwiki.com/ja/wiki/charm-crush.txt
  json: https://mimirwiki.com/ja/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/ja/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/ja/wiki/charm-crush](https://mimirwiki.com/ja/wiki/charm-crush)

# Crush (Charm)

> macOS、Linux、Windows、Android、BSD向けの静的リンクバイナリとして配布されるCrushは、標準でターミナルユーザーインターフェース（TUI）上で動作し、ヘッドレス自動化、セッション中のモデル切り替え、プロジェクトごとの複数セッション管理に対応する。2026年12月10日（UTC）に公開されたv1.0.0では、キーボード操作の引き継ぎ（ctrl+t）に対応した対話型ターミナルパネル、直近の文脈を保持するコンテキスト圧縮、専用ドキュメントサイトが導入され、FSL-1.1-MITライセンスのもとで提供されている。

Crushは、Charmbracelet, Inc.が開発したターミナルベースのAIコーディングエージェントであり、開発者が選択した大規模言語モデル（LLM）、Language Server Protocol（LSP）、Model Context Protocol（MCP）ツールをローカルのコードベースおよびシェルワークフローに直接接続する。

**別名:** Crush, Charm Crush, charmbracelet/crush

## 主要な事実

- **開発元:** Charmbracelet, Inc. [6]
- **v1.0.0公開日:** 2026年12月10日 (15:43 UTC) [1]
- **ライセンス:** FSL-1.1-MIT（2年後にMITを適用） [6]
- **拡張機能:** LSP, MCP (http/stdio/sse), Channels [2]
- **対応環境:** macOS, Linux, Windows, BSD, Android [2]

## ファクトシート

- **開発元:** Charmbracelet, Inc. [6]
- **分類:** ターミナルAIコーディングエージェント (TUI / CLI) [1]
- **バージョン1.0.0:** 2026年12月10日 UTC [1]
- **ライセンス:** FSL-1.1-MIT [6]
- **対応モデル:** マルチモデル、OpenAI/Anthropic互換API [2]
- **公式ドキュメント:** crush.charm.land [1]

## 基本設計とエコシステム

Charmターミナルエコシステムを基盤に構築されたCrushは、標準でフル機能のターミナルユーザーインターフェース（TUI）で動作し、ヘッドレス実行にも対応する静的リンク型のターミナルベースコーディングエージェントである。[1][2] 単一のモデルベンダーに縛られることなく、複数のLLMプロバイダーおよびOpenAI互換・Anthropic互換のカスタムAPIに対応しており、会話コンテキストを保持したままセッション途中でモデルを切り替えたり、プロジェクトごとに複数のセッションを維持したりできる。[2][3]

Crushはコード解析のためにLanguage Server Protocol（LSP）を統合し、`http`、`stdio`、`sse`経由のModel Context Protocol（MCP）サーバーで機能を拡張できるほか、Claude Channelsを通じたセッションへのリアルタイムイベント送信にも対応する。[2] macOS、Linux、Windows（PowerShellおよびWSL）、Android、FreeBSD、OpenBSD、NetBSDを正式サポートし、Homebrew、npm、Winget、Arch AUR、FreeBSD pkg、`go install`からインストールできる。[2][7]

## バージョン1.0.0：対話型ターミナルとコンテキスト圧縮

2026年12月10日（15:43 UTC）にリリースされたCrush v1.0.0では、専用ドキュメントサイト（`crush.charm.land`）とエディター上部にドッキングする対話型ターミナルが導入された。[1][3] プロンプト待ちで停止しやすい従来の非対話型コマンド実行とは異なり、対話型ターミナルではユーザーの監視下でエージェントが`git commit`、Python REPL、`gh auth login`、フルスクリーンTUIなどのプログラムを操作でき、パスワード、2要素認証コード、コミットメッセージの入力時には`ctrl+t`でキーボード制御をユーザーへ渡し、完了後にエージェントへ戻すことができる。[1]

また、v1.0.0では長時間セッション向けのコンテキスト圧縮（compaction）も刷新された。Crushは直近の会話を原文のまま保持し（`compaction tail-tokens`で設定可能、既定値はコンテキストウィンドウの15%）、それ以前のやり取りのみを要約して古いツール出力を削減する。要約カードを表示しつつ全記録をローカルファイルに保存し、圧縮をまたいで記憶を引き継ぐオプションの`observe-memory`機能も備える。[1][4]

## ツール権限とライセンス

標準設定では、Crushはツールを実行する前にユーザーへ承認を求める仕組みとなっており、設定オプションによって権限の挙動を調整することで、チームや個人ごとに自動化と安全性のバランスを取ることができる。[4][5]

Crush v1.0.0は、Charmbracelet, Inc.（著作権表示 2025-2026）のもとでFunctional Source License Version 1.1, MIT Future License（`FSL-1.1-MIT`）により配布されている。[6] FSL-1.1-MITに基づき、公開された各バージョンは公開日から2年経過後にMITライセンスの条項も追加適用される。[6]

## 未確認の性能評価要素

公式リリースノートおよびドキュメントには、Crushのアーキテクチャ、設定オプション、クロスプラットフォームのインストール手順が記載されている。[1][2][4][7] 2026年12月13日時点では、各OSや接続するLLMプロバイダー間での独立したタスク完了ベンチマークや、大規模なマルチファイルコードベースにおける末尾保持型コンテキスト圧縮の定量的効果については確認されていない。[1][4]

## よくある質問

### CharmのCrushとは何ですか？

CrushはCharmbraceletが開発したターミナルベースのAIコーディングエージェントで、macOS、Linux、Windows、Android、BSD上のローカルコードベースに開発者が選んだLLM、LSP、MCPサーバーを接続します。 [1][2]

### Crush v1.0.0の対話型ターミナルはどのように動作しますか？

Crush v1.0.0ではエディター上部にドッキングする対話型ターミナルが追加され、エージェントがgit commitやgh auth loginなどの対話型プログラムを操作できるほか、ユーザーはいつでもctrl+tを押してキーボード操作を引き継いだり戻したりできます。 [1]

### Crushは長時間のコーディングセッションをどのように処理しますか？

v1.0.0のコンテキスト圧縮機能は、会話の直近部分（既定ではコンテキストウィンドウの15%）を原文のまま保持し、それ以前のやり取りを要約して古いツール出力を整理するとともに、完全な記録をファイルに保存します。 [1][4]

### Crush v1.0.0のライセンスは何ですか？

Crush v1.0.0はFunctional Source License 1.1 with MIT Future License（FSL-1.1-MIT）を採用しており、公開された各バージョンはリリースから2年後にMITライセンスの条件も追加で適用されます。 [6]

## 引用できる文

- Charmbraceletは2026年12月10日（15:43 UTC）に、静的リンク型のクロスプラットフォーム端末AIコーディングエージェントとしてCrush v1.0.0を公開した。 [1][2]
- Crush v1.0.0では、エディター上部にドッキングし、ctrl+tでエージェントとユーザー間のキーボード制御を引き継げる対話型ターミナルが導入された。 [1]
- Crushは複数プロバイダー間でのセッション中モデル切り替え、LSPコンテキスト、MCPサーバー（http、stdio、sse）、および末尾保持型セッション圧縮に対応している。 [1][2][4]
- Crush v1.0.0はFSL-1.1-MITライセンスで提供されており、公開から2年後に該当バージョンへMITライセンス条項が付与される。 [6]

## 年表

- 2026-12-10: CharmbraceletがGitHub上でCrush v1.0.0を公開（15:43 UTC）。対話型ターミナル、末尾保持型コンテキスト圧縮、および公式ドキュメントサイトcrush.charm.landを導入。 [1][3]

## 出典

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). 公開 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (閲覧 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). 公開 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (閲覧 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (閲覧 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (閲覧 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (閲覧 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). 公開 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (閲覧 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (閲覧 2026-12-13; tier 3: official site)

## このページを引用する

Mimirwiki. "Crush (Charm)." 版 bea86f86, 2026-12-13. https://mimirwiki.com/ja/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/ja/wiki/charm-crush](https://mimirwiki.com/ja/wiki/charm-crush)
