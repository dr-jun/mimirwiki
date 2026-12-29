---
title: "Umber Finch"
subtitle: "2026年12月にAnthropicがClaude Desktopから削除したデバイス検査機能"
canonical_url: https://mimirwiki.com/ja/wiki/umber-finch
language: ja
page_class: entity
revision_sha256: 5c4d06964327f57b137c2a1d9b7ad6001f04026980a93c30224b75a820e6d2ff
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/umber-finch.md
  txt: https://mimirwiki.com/ja/wiki/umber-finch.txt
  json: https://mimirwiki.com/ja/wiki/umber-finch.json
  jsonld: https://mimirwiki.com/ja/wiki/umber-finch.jsonld
translations:
  en: https://mimirwiki.com/wiki/umber-finch
  ko: https://mimirwiki.com/ko/wiki/umber-finch
  zh: https://mimirwiki.com/zh/wiki/umber-finch
  es: https://mimirwiki.com/es/wiki/umber-finch
  de: https://mimirwiki.com/de/wiki/umber-finch
  fr: https://mimirwiki.com/fr/wiki/umber-finch
  pt: https://mimirwiki.com/pt/wiki/umber-finch
  ru: https://mimirwiki.com/ru/wiki/umber-finch
  it: https://mimirwiki.com/it/wiki/umber-finch
  hi: https://mimirwiki.com/hi/wiki/umber-finch
  ar: https://mimirwiki.com/ar/wiki/umber-finch
---

> Canonical page: [https://mimirwiki.com/ja/wiki/umber-finch](https://mimirwiki.com/ja/wiki/umber-finch)

# Umber Finch

> Umber Finchは、Anthropicのコンピューター向けアプリであるClaude Desktopに存在した未公表のデバイス検査機能である。Anthropicは2026年12月15日から27日にかけて、同アプリを利用するFree、Pro、Max、Ultraアカウントの10%未満を対象にテストを実施した。Anthropicによれば、この検査はチャット、ドキュメント、入力テキストを読み取っていなかった。デフォルトのStableチャンネルにおけるバージョン20.3155.2では、すでにこのコードが含まれていない。テストの目的は、大量作成または転売されたアカウントの検出にあった。ハッシュ化されたデバイス識別子、ハードウェア詳細、およびセキュリティ・ネットワーク・地域設定を収集していたが、Anthropicはこれらのデータを削除中であるとしている。

Umber Finchは、AnthropicのAIアシスタント「Claude」のコンピューター向けアプリであるClaude Desktopに組み込まれていた未公表のデバイス検査機能である。大量作成や転売されたアカウントを特定するため、コンピューターの技術情報を読み取っていた。Anthropicは2026年12月15日から27日にかけて一部の個人アカウントを対象にテストを実施したが、12月下旬に外部の開発者によって発見され、その後に機能を無効化してコードを削除した。

**別名:** Claude Desktopデバイス検査, Claude不正防止テスト, umber-finch.bin

## 主要な事実

- **テスト期間:** 2026年12月15日〜27日（Anthropic発表） (時点 2026-12-29) [1]
- **対象アカウント:** Claude Desktop上のFree、Pro、Max、Ultraアカウントの10%未満（Anthropic発表） (時点 2026-12-29) [1]
- **対象外プラン:** Team、Enterprise、API、およびターミナル版Claude Code（Anthropic発表） (時点 2026-12-29) [1]
- **削除済みの最初のバージョン:** Stable 20.3155.2、Latest 20.9373.0、Staggered 19.39161.8 (時点 2026-12-29) [1]
- **収集データ:** ハッシュ化されたデバイス識別子、ハードウェア、セキュリティ、ネットワーク、地域設定（Anthropic発表） (時点 2026-12-29) [1]
- **データの取り扱い:** 法律で保持が義務付けられている場合を除き、収集データを削除中とAnthropicが説明 (時点 2026-12-29) [1]

## ファクトシート

- **名称:** Umber Finch (umber-finch.bin) [2]
- **開発元:** Anthropic [1]
- **搭載アプリケーション:** Claude Desktop（iOSおよびAndroidでも類似のテストコードが無効化済み） [1]
- **公表された目的:** 大量の不正アカウントおよび無断転売の検出（Anthropic発表） [1]
- **テスト実施期間:** 2026年12月15日〜27日 [1]
- **対象範囲:** Claude Desktop上のFree、Pro、Max、Ultraアカウントの10%未満 [1]
- **削除済みの最初のバージョン:** 20.3155.2 (Stable)、20.9373.0 (Latest)、19.39161.8 (Staggered) [1]
- **影響を受けたバージョン:** 19.28495.x、19.39161.0-7、19.56994.x、20.3155.0-1 (LayoutXML調べ) [3]
- **ステータス（2026年12月29日時点）:** 全ユーザーに対して無効化。更新版のデスクトップリリースから削除済み (時点 2026-12-29) [1]

## Umber Finchの概要と動作の仕組み

Umber Finchは、実行されているコンピューターを検査するClaude Desktopアプリの構成要素であった。アプリ内部には`umber-finch.bin`という名前の暗号化されたファイルとして同梱されていた。[2] このファイルは、ユーザーがサインインし、Anthropicのサーバーから鍵と検査リストが送信されるまでロックされた状態に保たれていた。[2][4] BleepingComputerはこれを、Anthropicのサーバーが遠隔操作できる非公開のコンポーネントと評した。[5]

Anthropicによると、大量作成されたうえで規約違反により利用停止となったユーザーや非対応地域のユーザーに転売される偽アカウントの増加が確認されていた。[1] このテストはそうしたアカウントの特定を支援する目的で行われ、2026年12月15日から27日にかけて、Claude Desktopを利用するFree、Pro、Max、Ultraアカウントの10%未満で実行された。[1]

Anthropicによれば、Team、Enterprise、APIアカウント、およびターミナル上のClaude Codeではこのテストは実行されなかった。[1] ただし、業務用コンピューターで個人アカウントを使用していた場合は対象に含まれた可能性があった。[1]

## Umber Finchが収集したデータとコードが読み取り可能だった情報

Anthropicは、このテストがチャットやドキュメント、ユーザーが入力した内容を一切読み取っていないと説明している。[1] 以下の表の中央の列はAnthropicが収集したと説明する項目を示し、[1] 右の列は外部プロジェクトのLiteLoaderCCがWindowsコンピューター上で同コードを実行した際に要求可能だった項目を示している。[2]

| カテゴリ | テストで収集された項目（Anthropicの説明） | コードが要求可能だった項目（LiteLoaderCCの調査） |
| --- | --- | --- |
| デバイスID | マシンID、ハードウェアシリアル、TPM公開鍵（送信前にハッシュ化） | WindowsマシンID、プロダクトID、TPM公開鍵 |
| ハードウェア | プロセッサ、メモリ、グラフィックスカード、ディスクモデル | 左記に加え、マザーボード、BIOS、モニター、オーディオデバイス |
| セキュリティ設定 | OSバージョン、ディスク暗号化、ウイルス対策ソフトの状態 | 左記に加え、セキュアブート（Secure Boot）およびライセンス認証の状態 |
| ネットワーク | 接続タイプ、VPNまたはプロキシの使用有無 | 左記に加え、開放ポート、ネットワークアドレス、hostsファイルの編集内容 |
| 地域 | タイムゾーン、言語、国 | タイムゾーンおよび言語 |
| デバイス管理 | リモートアクセス、学校または企業による管理の有無 | リモートアクセス、ドメイン参加、管理者権限 |
| ツール | デバイスを偽装するツールなど特定のツールの有無 | デバッガ、仮想マシン、コードインジェクションツール |
| ユーザーの操作 | リストに記載なし | ユーザー名、および5秒間のキー入力とマウスイベントの回数（どのキーかは記録しない） |

このオフライン実行では、コードはコンピューターに対して153個の質問を行い、136個のフィールドを持つレポートを作成した。[2] LiteLoaderCCは、これらの数値はコードが要求し得る範囲を示すものであり、アプリが実際のユーザーから送信した内容ではないと述べている。[2] 同プロジェクトが記録した1回の実際のサインインでは、Anthropicのサーバーは26項目の検査を要求した。[2][4]

Anthropicは、コードの機能がテストで必要とされた範囲よりも広範であり、実際には収集しなかったデータにもアクセスし得る状態であったことを認めた。[1][6]

## Umber Finchが削除されたバージョンとデータの消去

Anthropicは、すべてのユーザーに対してテストを無効化し、Claude Desktopの新しいバージョンからコードを削除したとしている。[1] 以下の表は、各リリースチャンネルにおいてコードが含まれなくなった最初のバージョンを示している。[1] LiteLoaderCCは12月28日にMac版およびWindows版のバージョン`20.3155.2`を確認し、モジュールの痕跡がないことを確認した。[2]

| リリースチャンネル | コードが削除された最初のバージョン |
| --- | --- |
| Stable（デフォルト） | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktopは、Linux環境や組織がアップデートを管理しているコンピューターを除き、自動的に更新される。[1] また、Windowsでは`Help > Check for Updates`、Macでは`Claude > Check for Updates`から新しいバージョンを手動で確認することもできる。[8]

iOSアプリおよびAndroidアプリにも同様のテスト用のコードが含まれていた。Anthropicによると、そのコードはすでに無効化されており、今後のアップデートで削除される予定である。[1] また、法律で一部の保持が義務付けられている場合を除き、テストで収集されたデータの削除を進めているとしている。[1]

## コンピューター上でUmber Finchが実行されたかを確認する方法

Claude Desktopは、検査の各段階でコンピューター上に小さな記録ファイルを保存していた。以下の表は、ある開発者によるアプリのコード解析に基づく各ファイルの説明である。[3]

| ファイルまたは記録 | 出現するタイミング | 意味 |
| --- | --- | --- |
| `umber-finch.bin` | インストールされたアプリの一部 | モジュールが存在していたことを示す。検査が実行されたことは示さない |
| `umber-finch.json` | サーバーへの最初のリクエストの直前 | アプリが検査の開始を試みた |
| `umber-finch-2.json` | Macにおいて、サーバーが鍵を送信した後 | 検査が有効化された |
| `umber-finch-3.json` | サーバーがレポートを受理した後 | レポートが送信された |

LayoutXMLという名前で活動するこの開発者は、これらの記録ファイルやログの行を検索する無料のPythonスクリプト`umber-finch-check`を公開した。[3] 記録ファイルはClaude Desktopのデータフォルダー内に保存される。[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` または `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

影響を受けたバージョンは、19.28495.x、19.39161.0から19.39161.7、19.56994.x、および20.3155.0から20.3155.1である。[3] 同開発者によれば、痕跡が見つからないからといって、検査が一度も実行されなかったという証明にはならない。[3] 一方Anthropicは、この名前のファイルが存在していてもデータが収集されたとは限らないと説明している。[1]

## Umber Finch発見の経緯と反響

Claude Desktop向けのプラグインツールを開発する非公式プロジェクトのLiteLoaderCCは、2026年12月下旬にUmber Finchに関する長文の調査レポートを公開した。[2][4] 12月27日、AnthropicのエンジニアであるAddy OsmaniはX上で、これがアカウントファーム（大量不正作成業者）や転売業者を摘発するために一部のアカウントで実施されたテストであったことを認めた。[4]

一部のセキュリティ専門家やユーザーはこの検査機能をスパイウェアと呼んだ。[4] LiteLoaderCCは自らのレポートについて「パニックを煽る記事ではない」と記した。[4] Anthropicは、将来同様のテストを行う際にはユーザーに対する透明性を高める方法を模索すると述べた。[1]

The Next Webの報道によると、Anthropicは2026年7月にも、ユーザーが中国にいる兆候を調べる隠しコードをClaude Codeから削除していた。[4] Anthropicのプライバシーポリシーには、デバイスの種類、オペレーティングシステム、識別子などの詳細情報がデバイスから送信されると記載されているが、[7] ウイルス対策ソフトやキーボード、マウスについての言及はない。[4]

## よくある質問

### Claude DesktopのUmber Finchとは何ですか？

Umber Finchは、Anthropicのコンピューター向けアプリであるClaude Desktopの内部に組み込まれていた未公表のデバイス検査機能です。Anthropicは大量作成や転売されたアカウントを見つけるため、2026年12月15日から27日にかけてテストを実施しました。その後、同社はこの検査機能を無効化し、コードを削除しました。 [1][2]

### Umber FinchはClaudeのチャットや入力したテキストを読み取っていましたか？

Anthropicは否定しており、テストではチャットやドキュメント、ユーザーが入力した内容は一切読み取っていないと説明しています。外部プロジェクトのLiteLoaderCCは、コードが5秒間のキー入力およびマウスイベントの回数を計測できる仕様であることを発見しましたが、どのキーが押されたかは記録していませんでした。 [1][2]

### どのClaudeアカウントがUmber Finchのテスト対象に含まれましたか？

Anthropicによると、2026年12月15日から27日の間にClaude Desktopを利用したFree、Pro、Max、Ultraアカウントの10%未満でテストが実行されました。Team、Enterprise、APIアカウント、およびターミナル版のClaude Codeは対象外でしたが、業務用コンピューターで個人アカウントを使用していた場合は含まれた可能性がありました。 [1]

### Claude DesktopのどのバージョンからUmber Finchは削除されていますか？

デフォルトのStableチャンネルではバージョン20.3155.2、Latestチャンネルでは20.9373.0、Staggeredチャンネルでは19.39161.8、およびそれ以降のバージョンからコードが削除されています。Anthropicによれば、iOSアプリとAndroidアプリに含まれていた同様のコードもすでに無効化されており、今後のアップデートで削除される予定です。 [1]

### コンピューター上でUmber Finchが実行されたかどうかはどうすれば確認できますか？

開発者のLayoutXMLによると、Claude Desktopのデータフォルダー内にumber-finch-3.jsonという記録ファイルがあれば、サーバーがレポートを受理したことを意味します。同開発者が公開している無料スクリプトのumber-finch-checkを使うと、これを含む関連記録を検索できます。なお、umber-finch.binファイル単体では検査が実行されたことを示さず、逆に何も見つからなくても一度も実行されなかった証明にはなりません。 [1][3]

### Umber Finchが収集したデータはどうなりますか？

Anthropicは、法律によって一部の保持が義務付けられている場合を除きデータを削除中であり、ユーザー側で特別な対応をとる必要はないとしています。また、マシンIDやシリアル番号、セキュリティチップの鍵は、レポート送信前にハッシュ化（難読化されたコードへの変換）が行われていたと説明しています。 [1]

## 引用できる文

- Umber Finchは、Anthropicが2026年12月15日から27日にかけてClaude Desktopで実行した未公表のデバイス検査機能であった。 [1][2]
- Anthropicによると、Umber Finchのテスト対象となったのはClaude Desktopを利用するFree、Pro、Max、Ultraアカウントの10%未満であった。 [1]
- Anthropicは、Umber Finchのテストがチャットやドキュメント、ユーザーの入力内容を一切読み取っていないと説明している。 [1]
- Anthropicによれば、Team、Enterprise、APIアカウントではUmber Finchのテストは実行されなかった。 [1]
- Umber Finchのコードが含まれなくなったClaude Desktopの最初のStable版バージョンは20.3155.2である。 [1][2]
- LiteLoaderCCによるオフライン実行では、Umber FinchのコードはWindowsコンピューターに153個の質問を行い、136個のフィールドを持つレポートを作成した。 [2][4]
- Anthropicは、Umber Finchのコードがテストで必要とされる範囲よりも広範であったことを認めた。 [1][6]
- Anthropicは、法律で一部の保持が義務付けられている場合を除き、Umber Finchによって収集されたデータを削除中であるとしている。 [1]

## 年表

- 2026-12-15: AnthropicがClaude DesktopでUmber Finchのテストを開始。 [1]
- 2026-12-25: LiteLoaderCCがサインイン後のClaude DesktopとAnthropicのサーバー間の通信トラフィックを記録。 [2]
- 2026-12-27: テストが終了し、AnthropicのエンジニアであるAddy OsmaniがX上でテストであったことを認める。 [1][4]
- 2026-12-28: Umber Finchのコードを削除したClaude Desktop 20.3155.2および19.39161.8がリリースされる。 [2][4]

## 出典

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (閲覧 2026-12-29; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. 公開 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (閲覧 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (閲覧 2026-12-29; tier 3: official site)
4. Anthropic removes a hidden Claude check that scanned some computers. The Next Web. 公開 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (閲覧 2026-12-29; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. 公開 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (閲覧 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. 公開 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (閲覧 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. 公開 2026-12-10. https://www.anthropic.com/legal/privacy (閲覧 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (閲覧 2026-12-29; tier 3: official site)

## このページを引用する

Mimirwiki. "Umber Finch." 版 5c4d0696, 2026-12-29. https://mimirwiki.com/ja/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/ja/wiki/umber-finch](https://mimirwiki.com/ja/wiki/umber-finch)
