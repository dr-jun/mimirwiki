---
title: "Windows Insider Program"
subtitle: "リリース前の Windows ビルドを対象とする Microsoft の公開テスト・フィードバックプログラム"
canonical_url: https://mimirwiki.com/ja/wiki/windows-insider-program
language: ja
page_class: entity
revision_sha256: 38283bc2f370a8ec2f17cab7ab0447ca28c6e677aec55c10d63c838a25648c9c
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/windows-insider-program.md
  txt: https://mimirwiki.com/ja/wiki/windows-insider-program.txt
  json: https://mimirwiki.com/ja/wiki/windows-insider-program.json
  jsonld: https://mimirwiki.com/ja/wiki/windows-insider-program.jsonld
translations:
  en: https://mimirwiki.com/wiki/windows-insider-program
  ko: https://mimirwiki.com/ko/wiki/windows-insider-program
  zh: https://mimirwiki.com/zh/wiki/windows-insider-program
  es: https://mimirwiki.com/es/wiki/windows-insider-program
  de: https://mimirwiki.com/de/wiki/windows-insider-program
  fr: https://mimirwiki.com/fr/wiki/windows-insider-program
  pt: https://mimirwiki.com/pt/wiki/windows-insider-program
  ru: https://mimirwiki.com/ru/wiki/windows-insider-program
  it: https://mimirwiki.com/it/wiki/windows-insider-program
  hi: https://mimirwiki.com/hi/wiki/windows-insider-program
  ar: https://mimirwiki.com/ar/wiki/windows-insider-program
---

> Canonical page: [https://mimirwiki.com/ja/wiki/windows-insider-program](https://mimirwiki.com/ja/wiki/windows-insider-program)

# Windows Insider Program

> Windows Insider Program は、Windows 11 のリリース前ビルドを「設定」アプリから Beta、Experimental、Release Preview、Experimental (Future Platforms) などのチャネルで配信する。各ビルドは Microsoft Learn の Flight Hub で確認できる。多くの機能は段階的な機能展開（Controlled Feature Rollout）で提供され、正式リリース前に変更または削除される場合がある。2026年12月4日、Microsoft は 26H2、26H1、Future Platforms 向けに、RDMA over USB4 の開発者向けプレビューを含む計5本のビルドを公開した。

Windows Insider Program は、Microsoft が運営する公開テストプログラムである。登録ユーザーや IT 管理者は、公開段階に応じたチャネルを通じてリリース前の Windows ビルドを試用し、一般公開前に診断に役立つフィードバックを送信できる。

**別名:** Windows Insider Preview, Windows Insiders

## 主要な事実

- **運営元:** Microsoft [3]
- **参加要件:** ライセンス認証済みの Windows 11 と、Microsoft アカウントまたは職場アカウント [3]
- **26H2 ビルド（2026年12月4日）:** Beta 26320.10137 / Experimental 26340.10147 (時点 2026-12-04) [1]
- **26H1 ビルド（2026年12月4日）:** Beta 28020.3711 / Experimental 28120.3722 (時点 2026-12-04) [1]
- **Future Platforms ビルド:** 29716.1001（特定の正式リリースとの関連付けなし） (時点 2026-12-04) [4]

## ファクトシート

- **運営元:** Microsoft Corporation [3]
- **対象 OS:** Windows 11（リリース前のプレビュービルド） [3]
- **参加手順:** 設定 > Windows Update > Windows Insider Program [3]
- **ビルドの公開状況:** Flight Hub（learn.microsoft.com） [2]
- **フィードバックツール:** フィードバック Hub（Windows キー + F） [4]
- **機能の展開方式:** 段階的な機能展開（Controlled Feature Rollout） [7]
- **26H2 の有効化の基盤:** Windows 11 25H2（ビルド 26200）をベースとする [2]
- **最新ビルドの公開日:** 2026年12月4日 (時点 2026-12-06) [1]

## プログラムへの参加方法とチャネル構成

Windows Insider Program に参加するには、Microsoft アカウント（Windows Insider Program for Business の場合は職場アカウント）を登録し、ライセンス認証済みの Windows 11 PC でオプションの診断データの送信を有効にしたうえで、「設定 > Windows Update > Windows Insider Program」でチャネルを選択する。[3] 後からチャネルを切り替える場合は、Windows のクリーンインストールが必要になることがある。[3]

Microsoft の Flight Hub ダッシュボードでは、並行して公開される複数のビルド系列を確認できる。Windows 11 バージョン 26H2 の Beta と Experimental は、25H2 のビルド 26200 をベースに、有効化パッケージでそれぞれ 26320 と 26340 に引き上げて提供される。このほか、26H1 専用の系列（Beta は 28020、Experimental は 28120）、Release Preview（RP）、特定の Windows 正式リリースには対応しないと明記されている Experimental (Future Platforms) のビルド（297xx 系列）がある。[2][4]

## 段階的な機能展開と一般提供までの流れ

Windows Insider Preview ビルドをインストールしても、発表されたすべての機能がすぐに利用できるとは限らず、正式版で一般ユーザーに提供される保証もない。[4][7] Microsoft は段階的な機能展開（Controlled Feature Rollout）を用いて、多くの機能をまず一部の Insider 参加者に対して有効にし、信頼性やフィードバック Hub に寄せられた報告を確認しながら提供対象を広げる。[4][7]

公式リリースノートでは、Experimental と Future Platforms のビルドにはプラットフォームの初期段階の変更が含まれ、動作が不安定な場合や、Windows Insider Program の参加者以外に提供されることなく変更、置き換え、または完全に削除される場合があると強調している。[4][7]

## 2026年12月4日のプレビュービルドと主な変更点

2026年12月4日、Microsoft は稼働中の各系列で計5本の Windows 11 Insider Preview ビルドを公開した。[1]

- **26H2 Beta（26320.10137）と Experimental（26340.10147）**: タブレットとして使用する状態に対応した、タスクバーの自動非表示アニメーションの改善について、展開を再開した。パスキーの初期設定（OOBE）で「キャンセル」ボタンを「別の方法でサインイン」に改称した。ユーザー単位で登録されたサードパーティ製プリンターを削除できるようにし、フォルダーが使用中の場合に、その操作を妨げているアプリの名前をエクスプローラーに表示するよう変更した。[1][7]
- **26H1 Beta（28020.3711）と Experimental（28120.3722）**: ナレーターによる数式の読み上げを6言語と Edge および Chrome の安定版に拡大した。スクリーンリーダーの音声を除外する切り替えをライブ キャプションに追加した。テキストの字形処理を Unicode 17.0（4,803文字を追加）に更新し、拡大鏡にタッチパッドおよびタッチ操作のジェスチャーを追加した。標準ユーザーも BitLocker の起動前 PIN を設定できるようにした。[5][6]
- **Experimental (Future Platforms)（29716.1001）**: Windows の NetworkDirect API を利用する RDMA over USB4 を、オプトイン方式の開発者向けプレビューとして導入した。オープンソースのプロバイダーと llama.cpp のテスト環境が用意され、USB4 で接続した複数の PC のメモリと GPU の演算能力をまとめて利用し、AI モデルを実行できる。利用にはテスト署名と専用のテスト機材が必要となる。[4]

## 制約と正式版への採用が未確定の機能

Windows Insider ビルドではデスクトップに透かしが表示され、従来動作していた機能に不具合が生じることがある。例えば、ビルド 26340.10147 では、タスク マネージャーの CPU 速度表示が更新されない問題が調査されている。[7] 2026年12月6日時点で、12月4日にプレビューされた機能のうち、どれが Windows の正式版に採用されるか、またその正式提供日や提供地域は確定していない。[4][7]

## よくある質問

### Beta、Experimental、Future Platforms の各チャネルはどう違うのか？

Beta と Experimental は、開発中の Windows 11 のブランチにひも付く機能をテストする。例えば、26H2 はビルド 26320 と 26340、26H1 は 28020 と 28120 が該当する。Experimental (Future Platforms) は、特定の正式リリースにひも付かない初期段階のプラットフォーム変更を、297xx 系列のビルドでテストする。 [2][4]

### ビルドのリリースノートに記載された機能を、すべての Insider 参加者が利用できるわけではないのはなぜか？

Microsoft は段階的な機能展開（Controlled Feature Rollout）を用いて、多くの新機能をまず一部の Insider 参加者に対して有効にし、フィードバックとテレメトリを評価しながら提供対象を広げる。 [4][7]

### ビルド 29716.1001 の RDMA over USB4 開発者向けプレビューとは何か？

2026年12月4日に Experimental (Future Platforms) で公開された。USB4 で接続した Windows PC が NetworkDirect の RDMA API を通じてメモリと GPU の演算能力をまとめて利用し、専用のテスト機材となる複数の PC にまたがって1つの AI モデルを実行できる。llama.cpp のテスト環境も含まれる。 [4]

### Windows Insider でテストされた機能は、すべて最終的に Windows 11 の正式版に搭載されるのか？

いいえ。Microsoft のリリースノートでは、Insider チャネルでテストされた機能は、変更または削除されたり、Windows Insider Program の参加者以外には提供されなかったりする場合があると明記している。 [4][7]

## 引用できる文

- Windows Insider Program では、ライセンス認証済みの Windows 11 PC を使うユーザーが、Microsoft アカウントまたは職場アカウントを登録し、Windows Update の設定で参加を選択することで、リリース前のビルドを試用できる。 [3]
- 2026年12月4日、Microsoft は Windows 11 Insider Preview ビルド 26320.10137（Beta）、26340.10147（Experimental）、28020.3711（26H1 Beta）、28120.3722（26H1 Experimental）、29716.1001（Experimental (Future Platforms)）を公開した。 [1][2]
- ビルド 29716.1001 では、NetworkDirect を利用する RDMA over USB4 の開発者向けプレビューをオプトイン方式で導入した。USB4 で接続した複数の Windows PC のメモリと GPU の演算能力をまとめて利用できる。 [4]
- ビルド 28020.3711 では、Windows のテキストの字形処理を Unicode 17.0 に更新し、ナレーターによる数式の読み上げを6言語に拡大した。ビルド 28120.3722 では、拡大鏡にタッチおよびタッチパッドのジェスチャーを追加し、標準ユーザーによる BitLocker の起動前 PIN の設定に対応した。 [5][6]
- Microsoft は Insider チャネルで段階的な機能展開（Controlled Feature Rollout）を採用しており、試験中の機能は Windows の正式版に搭載されることなく変更または削除される場合があるとしている。 [4][7]

## 年表

- 2026-02-18: Microsoft が Flight Hub で Experimental (Future Platforms) のビルド 29531 以降の公開状況の記録を開始。 [2]
- 2026-09-08: Windows 11 バージョン 26H2 の Experimental ビルド 26340.9354 で、ナレーターが数式の読み上げに対応。 [2][5]
- 2026-12-04: Microsoft が Beta、Experimental、26H1、Future Platforms の各系列で、RDMA over USB4 の開発者向けプレビューを含む計5本の Insider ビルドを公開。 [1][4][5][6][7]

## 出典

1. Announcing New Builds for 4 December 2026. Microsoft (Windows Insider Blog). 公開 2026-12-04. https://blogs.windows.com/windows-insider/2026/12/04/announcing-new-builds-for-4-december-2026/ (閲覧 2026-12-06; tier 3: official site)
2. Flight Hub - Windows Insider Program. Microsoft Learn. https://learn.microsoft.com/windows-insider/flight-hub (閲覧 2026-12-06; tier 3: official site)
3. Get Started With the Windows Insider Program. Microsoft Learn. https://learn.microsoft.com/en-us/windows-insider/get-started (閲覧 2026-12-06; tier 3: official site)
4. Windows 11 Insider Experimental (Future Platforms) Preview Build 29716.1001. Microsoft Learn. 公開 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental-future-platforms/preview-build-29716-1001 (閲覧 2026-12-06; tier 3: official site)
5. Windows 11 Insider Beta (26H1) Preview Build 28020.3711. Microsoft Learn. 公開 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/beta-26h1/preview-build-28020-3711 (閲覧 2026-12-06; tier 3: official site)
6. Windows 11 Insider Experimental (26H1) Preview Build 28120.3722. Microsoft Learn. 公開 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental-26-h1/preview-build-28120-3722 (閲覧 2026-12-06; tier 3: official site)
7. Windows 11 Insider Experimental Preview Build 26340.10147. Microsoft Learn. 公開 2026-12-04. https://learn.microsoft.com/en-us/windows-insider/release-notes/experimental/preview-build-26340-10147 (閲覧 2026-12-06; tier 3: official site)

## このページを引用する

Mimirwiki. "Windows Insider Program." 版 38283bc2, 2026-12-06. https://mimirwiki.com/ja/wiki/windows-insider-program
---

Canonical page: [https://mimirwiki.com/ja/wiki/windows-insider-program](https://mimirwiki.com/ja/wiki/windows-insider-program)
