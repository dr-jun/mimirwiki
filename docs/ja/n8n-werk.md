---
title: "n8n Werk"
subtitle: "n8n LabsによるApache-2.0オープンソースのデスクトップ型エージェントコーディングワークスペース（リサーチプレビュー）"
canonical_url: https://mimirwiki.com/ja/wiki/n8n-werk
language: ja
page_class: entity
revision_sha256: 8243b718108a89f0d8ce28595dced4b39e6debca0c59b355cccbefd5709316d4
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/n8n-werk.md
  txt: https://mimirwiki.com/ja/wiki/n8n-werk.txt
  json: https://mimirwiki.com/ja/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/ja/wiki/n8n-werk.jsonld
translations:
  en: https://mimirwiki.com/wiki/n8n-werk
  ko: https://mimirwiki.com/ko/wiki/n8n-werk
  zh: https://mimirwiki.com/zh/wiki/n8n-werk
  es: https://mimirwiki.com/es/wiki/n8n-werk
  de: https://mimirwiki.com/de/wiki/n8n-werk
  fr: https://mimirwiki.com/fr/wiki/n8n-werk
  pt: https://mimirwiki.com/pt/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  it: https://mimirwiki.com/it/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/ja/wiki/n8n-werk](https://mimirwiki.com/ja/wiki/n8n-werk)

# n8n Werk

> n8n Werk（n8n-io/werk）は、n8n Labsがリサーチプレビューとして公開している無料・オープンソース（Apache-2.0）のデスクトップ型エージェントワークスペースであり、主力のワークフロー自動化プラットフォーム「n8n」および「n8n Assistant」とは別個の製品である。2026年12月10日に作成されたTypeScript製リポジトリは、2026年12月25日時点で750スター、65フォーク、1,785コミットに達し、最新リリースはv0.1.103（2026-12-25）となっている。主な機能には、並列Gitワークツリースレッド、変更マージ前の人間によるレビュー、視覚的なダイアグラムおよびクリック可能なプロトタイプの生成、バックグラウンドで動作する自律型ボット、ユーザー自身のモデル持ち込み（BYOM）方式によるアクセスが含まれる。2026年12月24日にはWindows x64基盤およびWSL 2対応を追加するPR #246がマージされ、v0.1.103ではmacOS、Linux AppImage、Windows用setup.exeインストーラーが配布されている。公式のWerk利用規約（Werk Terms of Use）では、同規約がApache-2.0に基づく権利を制限しないことが明記されている。

n8n Werk（github.com/n8n-io/werk）は、n8n Labs（ドイツ・ベルリンのn8n GmbH）が開発し、2026年12月にApache License 2.0の下で初期リサーチプレビューとして公開されたオープンソースのデスクトップ型コーディングエージェント・ワークスペースである。n8nの中核製品であるノードベースのワークフロー自動化プラットフォームとは独立しており、カスタマイズ可能な独自のエージェントハーネス、Gitワークツリーに基づく並列コーディングスレッド、視覚的なダイアグラムおよびプロトタイプの出力、定期実行される自律型ボットを備え、ユーザー自身のモデルプロバイダーのAPIキーやサブスクリプションを利用して動作する。

**別名:** Werk, n8n-io/werk, 엔에이트엔 워크

## 主要な事実

- **開発元 / ステータス:** n8n Labs（n8n GmbH、ベルリン） / 初期リサーチプレビュー [5]
- **ライセンス / 利用規約:** Apache License 2.0 / Werk利用規約はApache-2.0の権利を制限しない [5]
- **最新リリース（2026-12-25）:** v0.1.103（2026-12-25T13:24Z。macOS、Linux AppImage、Windows setup.exe） (時点 2026-12-25) [2]
- **GitHub指標（2026-12-25）:** 750スター、65フォーク、1,785コミット、未解決Issue 30件（TypeScript） (時点 2026-12-25) [1]
- **Windows x64対応（PR #246）:** 2026-12-24T22:15Zマージ（v0.1.102以降に収録） (時点 2026-12-25) [6]

## ファクトシート

- **製品名:** n8n Werk（リポジトリ: n8n-io/werk） [1]
- **開発元:** n8n Labs / n8n GmbH（Novalisstr. 10, Berlin, Germany） [5]
- **開発段階:** リサーチプレビュー [5]
- **リポジトリ作成日:** 2026年12月10日 [1]
- **主要言語:** TypeScript [1]
- **ソースライセンス:** Apache License 2.0 [1]
- **最新リリース:** v0.1.103（2026年12月25日） (時点 2026-12-25) [2]
- **GitHubスナップショット（2026-12-25）:** 750スター、65フォーク、1,785コミット (時点 2026-12-25) [1]
- **リリース成果物（v0.1.103）:** macOS（.dmg/.zip）、Linux x86_64（.AppImage）、Windows x64（-setup.exe）、CLI（.tgz） [2]

## 主力自動化プラットフォーム「n8n」との違い

n8n Werkは、n8nの主力であるノードベースのワークフロー自動化プラットフォームや、セルフホスト版Enterpriseチーム向けに自然言語の指示からn8nワークフローの構築・実行・修正を行う`n8n Assistant`とは**別個の製品**である。[8] **n8n Labs**によって初期**リサーチプレビュー**として開発されたWerkは、ドラッグ＆ドロップによるワークフローノードではなく、ソフトウェアエンジニアリングとエージェントコーディングを中心とするスタンドアロンのデスクトップワークスペースである。[5][7][8]

GitHubリポジトリ`n8n-io/werk`では、「独自のSoTA（最先端）ハーネスと自律型ボットを備えたオープンソースのエージェントワークスペース（an open-source agent workspace with its own SoTA harness and autonomous bots）」と説明されている。[1] （なお、「SoTA」は第三者によるベンチマーク検証に基づいた主張ではなく、プロジェクト自身の説明による表現である。）

## 主要機能とモデル持ち込み（BYOM）アプローチ

プロジェクトのリポジトリ、ならびにCreate With（`2026-12-21`）およびAIAgentsListによる第三者報道によると、Werkは単一のデスクトップアプリケーション内に複数の機能を統合している。[1][7][8]

- **並列Gitワークツリースレッド:** 分離された複数のGitワークツリー内で複数のコーディングタスクを並行実行し、提案された変更をコードベースに反映する前にレビューできる。[7][8]
- **カスタマイズ可能なエージェントハーネス:** 外部のCLIエージェントに厳密に依存するラッパーとは異なり、Werkは開発者が改変可能な独自のエージェントハーネスを実行する。[1][7][8]
- **視覚的アーティファクトと自律型ボット:** スレッドはコードに加えてダイアグラムやクリック可能なプロトタイプを出力でき、定期的なジョブはバックグラウンドの自律型ボットに委ねることができる。[1][7][8]
- **自身のモデル持ち込み（Bring your own model）:** ユーザーは自身のAPIキーやモデルプロバイダーのサブスクリプション（ClaudeやChatGPTのアクセス権など）を接続して利用する。[7][8]

## Apache-2.0ライセンスとWerk利用規約

`n8n-io/werk`のソースコードは**Apache License 2.0**の下で配布されている。[1] これと並行して、n8n GmbHはn8nが配布するWerkおよびそれに関連してn8nが運営するサービスの利用を規定する**Werk利用規約（Werk Terms of Use）**（最終更新日: **2026年12月21日**）を定めている。[5] 同規約では**「本規約のいかなる条項も、当該ライセンスが付与する権利を制限しない（nothing in these Terms restricts the rights that licence grants）」**と明記されており、Apache-2.0に基づくソースコードの権利が制限されないことが確認されている。[5]

## 2026年12月のリリース状況、リポジトリ指標、およびPR #246

**2026年12月25日**（`23:00 UTC`）時点で、`n8n-io/werk`リポジトリ（2026年12月10日作成）は**750スター**、**65フォーク**、**未解決Issue 30件**、**1,785コミット**を記録しており、連日の迅速なリリースが行われている。[1][2]

| マイルストーン / リリース | タイムスタンプ（UTC） | 主な内容 |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | ダイアグラムのコンテキストメニュー修正、Ubuntu 24.04以降のLinux AppImage向けAppArmorプロファイル、`worktree_created`テレメトリ [4] |
| **v0.1.101** | 2026-12-24 12:49 | Windows対応マージ前のデスクトップおよびコアの継続的アップデート [3] |
| **PR #246 マージ** | 2026-12-24 22:15 | **Windows x64基盤**、プラットフォームアダプター、CIスモークテスト、Windows制限付きサンドボックス、WSL 2コアをマージ [6] |
| **v0.1.102** | 2026-12-24 22:39 | PR #246によるWindows x64インストーラーアセットを含めた初のリリース [2] |
| **v0.1.103（最新）** | 2026-12-25 13:24 | Mod作成の開発者体験（DX）向上および読み取り専用MCPアクセス、クロスプラットフォームのパフォーマンス最適化、ボードレビュートリガー。`mac.dmg`、`linux-x86_64.AppImage`、`setup.exe`を収録 [2] |

なお、一部の初期サードパーティ製ディレクトリサイト（AIAgentsListなど）では、Werkの対応環境をWindows非対応のApple Silicon MacおよびLinux限定と記載しているが、これは2026年12月24日のPR #246マージおよびその後のWindowsインストーラー公開以前の状態を反映したものである。[2][6][7]

## 未確認事項およびリサーチプレビューとしての制限

2026年12月25日時点で、引用元の情報源において以下の事項は未確認となっている。

- **ホスティング版・エンタープライズ版のロードマップ:** n8n Werkのホスティング版、クラウド版、またはマネージド・エンタープライズ版のリリース予定や価格設定は確認されていない。[7]
- **第三者によるセキュリティ監査およびベンチマーク:** 第三者機関によるセキュリティ監査や、競合するコーディングエージェントとWerkのハーネスを比較した独立したコーディングベンチマークは確認されていない。[7]
- **本番環境での安定性:** 公式規約および独立系ディレクトリサイトの双方において、Werkは本番運用向けのサポートを備えた安定版ではなく、初期の**リサーチプレビュー**と位置付けられている。[5][7][8]

## よくある質問

### n8n Werkは主力の自動化プラットフォーム「n8n」とどう違うのですか？

n8n Werkは、ノードベースのワークフロー自動化ツールであるn8nやn8n Assistantとは異なり、AIエージェントによる並列コーディング、カスタムハーネス、視覚的プロトタイプ作成、および自律型ボット向けに構築された独立したデスクトップワークスペースです。 [1][8]

### n8n Werkのライセンスは何ですか？また、利用規約によって制限されますか？

ソースコードはApache License 2.0の下でライセンスされています。n8n GmbHのWerk利用規約（2026年12月21日更新）には、本規約のいかなる条項もApache-2.0ライセンスによって付与される権利を制限しないと明記されています。 [1][5]

### n8n WerkはWindowsに対応していますか？

はい。Windows x64基盤、プラットフォームアダプター、制限付きサンドボックス、およびWSL 2コア対応を追加するPR #246が2026年12月24日にマージされており、リリースv0.1.103（2026年12月25日）ではmacOS版やLinux AppImageビルドとともにWindows用のsetup.exeインストーラーが配布されています。 [2][6]

### 2026年12月25日時点でのn8n Werkの最新リリースとGitHubの活動状況はどうなっていますか？

2026年12月25日（23:00 UTC）時点で、最新リリースはv0.1.103（13:24 UTC公開）であり、リポジトリは750スター、65フォーク、未解決Issue 30件、1,785コミットを記録しています。 [1][2]

### n8n Werkは企業の商用・本番環境で利用できる状態ですか？

いいえ。n8nの公式利用規約および第三者のレビューの双方が、Werkを初期のリサーチプレビューと位置付けています。商用のホスティング型チーム版の提供スケジュールや第三者によるセキュリティ監査はまだ確認されていません。 [5][7][8]

## 引用できる文

- n8n Werk（github.com/n8n-io/werk）は、n8n Labsが公開したApache-2.0オープンソースのデスクトップ型コーディングエージェント・ワークスペース（リサーチプレビュー）であり、中核のn8nワークフロー自動化プラットフォームとは別個の製品である。 [1][5][8]
- n8nのWerk利用規約（2026年12月21日更新）は、規約のいかなる条項もApache License 2.0によって付与される権利を制限しないと明記している。 [5]
- 2026年12月25日時点で、n8n-io/werkは750スター、65フォーク、1,785コミットに達しており、最新リリースはv0.1.103（2026-12-25T13:24Z公開）である。 [1][2]
- PR #246（Windows x64基盤、プラットフォームアダプター、CIスモークテスト、WSL 2コア）が2026年12月24日にマージされ、v0.1.103ではmacOS、Linux x86_64 AppImage、およびWindows用setup.exeインストーラーが配布されている。 [2][6]
- 2026年12月25日時点で、n8n Werkに関する独立した第三者によるセキュリティ監査、コーディングベンチマーク、および商用ホスティング版のリリース予定はいずれも確認されていない。 [7]

## 年表

- 2026-12-10: TypeScript製リポジトリ「n8n-io/werk」がApache-2.0の下でGitHub上に作成された。 [1]
- 2026-12-21: Create Withがn8n Werkのオープンソース公開を報じ、n8nがWerk利用規約を更新した。 [5][8]
- 2026-12-23: Linux AppImageのAppArmor対応およびUI修正を含むリリースv0.1.100が公開され、Windows x64対応のPR #246が作成された。 [4][6]
- 2026-12-24: リリースv0.1.101が公開され（12:49 UTC）、PR #246（Windows x64基盤およびWSL 2）がマージされ（22:15 UTC）、v0.1.102がリリースされた（22:39 UTC）。 [2][3][6]
- 2026-12-25: Mod作成機能の改善、読み取り専用MCPアクセス、およびクロスプラットフォーム用インストーラーを含むリリースv0.1.103が公開された（13:24 UTC）。 [2]

## 出典

1. n8n-io/werk Repository. GitHub (n8n Labs). 公開 2026-12-10. https://github.com/n8n-io/werk (閲覧 2026-12-25; tier 3: official site)
2. Releases (latest v0.1.103) · n8n-io/werk. GitHub (n8n Labs). 公開 2026-12-25. https://github.com/n8n-io/werk/releases (閲覧 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). 公開 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (閲覧 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). 公開 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (閲覧 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. 公開 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (閲覧 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). 公開 2026-12-24. https://github.com/n8n-io/werk/pull/246 (閲覧 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (閲覧 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. 公開 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (閲覧 2026-12-25; tier 2: academic or news)

## このページを引用する

Mimirwiki. "n8n Werk." 版 8243b718, 2026-12-25. https://mimirwiki.com/ja/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/ja/wiki/n8n-werk](https://mimirwiki.com/ja/wiki/n8n-werk)
