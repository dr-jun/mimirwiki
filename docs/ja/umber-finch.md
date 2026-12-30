---
title: "Umber Finch"
subtitle: "2026年12月にAnthropicがClaude Desktopから削除したデバイス検査機能"
canonical_url: https://mimirwiki.com/ja/wiki/umber-finch
language: ja
page_class: entity
revision_sha256: a7481fbd194b6cf212a3f3ca7213e533f71eadbbe56e79eedd32c8ad6c60ba64
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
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

> Umber Finchは、Anthropicのコンピューター用アプリであるClaude Desktopに存在した非公表のデバイスチェック機能である。Anthropicは2026年12月15日から27日にかけて、同アプリを利用するFree、Pro、Max、Ultraアカウントの10%未満を対象にテストを実施した。Anthropicによると、このチェックはチャットやドキュメント、入力されたテキストを読み取るものではなかった。デフォルトのStableチャンネルのバージョン20.3155.2には、このコードは含まれていない。このテストは大量作成または転売されたアカウントを見つけることを目的としていた。ハッシュ化されたデバイス識別子、ハードウェアの詳細、セキュリティやネットワークおよび地域の設定を収集していたが、Anthropicはこれらのデータを削除中であるとしている。またAnthropicは、同社のiOSおよびAndroidアプリにも同様のテスト用のコードが含まれていたが、現在は無効化されていると述べている。

Umber Finchは、AnthropicのAIアシスタントであるClaudeのコンピューター用アプリ「Claude Desktop」に組み込まれていた非公表のデバイスチェック機能である。大量作成や転売されたアカウントを特定するため、コンピューターの技術的な詳細を読み取っていた。Anthropicは2026年12月15日から27日にかけて一部の個人アカウントを対象にこれをテストした。12月下旬に外部の開発者が発見し、その後Anthropicはこの機能を無効化してコードを削除した。

**別名:** Claude Desktopのデバイスチェック, Claudeの不正防止テスト, umber-finch.bin

## 主要な事実

- **テスト期間:** 2026年12月15日〜27日（Anthropic発表） (時点 2026-12-29) [1]
- **対象アカウント:** Claude Desktop上のFree、Pro、Max、Ultraアカウントの10%未満（Anthropic発表） (時点 2026-12-29) [1]
- **対象外プラン:** Team、Enterprise、API、およびターミナル版のClaude Code（Anthropic発表） (時点 2026-12-29) [1]
- **コード削除済みの最初のバージョン:** Stable 20.3155.2、Latest 20.9373.0、Staggered 19.39161.8 (時点 2026-12-29) [1]
- **収集データ:** ハッシュ化されたデバイス識別子、ハードウェア、セキュリティ、ネットワーク、地域の設定（Anthropic発表） (時点 2026-12-29) [1]
- **データの取り扱い:** Anthropicによると、法律で保持が義務付けられている場合を除き、収集データは削除中 (時点 2026-12-29) [1]

## ファクトシート

- **名称:** Umber Finch (umber-finch.bin) [2]
- **開発元:** Anthropic [1]
- **ホストアプリケーション:** Claude Desktop（iOSおよびAndroid上の同様のテストコードも無効化済み） [1]
- **公表された目的:** 大量の偽アカウントおよび無断転売の検出（Anthropic発表） [1]
- **テスト期間:** 2026年12月15日〜27日 [1]
- **対象範囲:** Claude Desktop上のFree、Pro、Max、Ultraアカウントの10%未満 [1]
- **コード削除済みの最初のバージョン:** 20.3155.2 (Stable)、20.9373.0 (Latest)、19.39161.8 (Staggered) [1]
- **影響を受けたバージョン:** 19.28495.x、19.39161.0-7、19.56994.x、20.3155.0-1（LayoutXML調査） [3]
- **ステータス（2026年12月30日時点）:** 全ユーザーに対して無効化。更新されたデスクトップ版リリースから削除済み (時点 2026-12-30) [1]

## Umber Finchの概要と動作の仕組み

Umber Finchは、実行されているコンピューターを検査するClaude Desktopアプリの一部であった。アプリ内部には`umber-finch.bin`という名前の暗号化されたファイルとして同梱されていた。[2] このファイルは、ユーザーがサインインし、Anthropicのサーバーが鍵とチェック項目のリストを送信するまでロックされた状態に保たれていた。[2] BleepingComputerは、これをAnthropicのサーバーが遠隔操作できる文書化されていないコンポーネントと表現した。[5]

Anthropicによると、大量に作成され、利用停止処分を受けたユーザーや非対応地域の人々に転売される偽アカウントの増加が見られたという。[1] このテストは、そうしたアカウントの特定を支援することを目的としていた。テストは2026年12月15日から27日にかけて、Claude Desktopを使用するFree、Pro、Max、Ultraアカウントの10%未満で実行された。[1]

Anthropicによれば、このテストはTeam、Enterprise、APIアカウントや、ターミナル版のClaude Codeでは実行されなかった。[1] ただし、職場用のコンピューターで使用されている個人アカウントは対象に含まれた可能性があった。[1]

## Umber Finchが収集した情報とコードが読み取り可能だった情報

Anthropicは、このテストがチャットやドキュメント、ユーザーが入力した内容を一切読み取っていないと述べている。[1] 以下の表の中央の列は、Anthropicが収集したと発表している項目を示している。[1] 右の列は、外部プロジェクトのLiteLoaderCCがWindowsコンピューター上でこのコードを実行した際に、コードが要求できた項目を示している。[2]

| カテゴリ | Anthropicがテストで収集したとする項目 | LiteLoaderCCがコードから要求可能だったとする項目 |
| --- | --- | --- |
| デバイスID | マシンID、ハードウェアシリアル、TPM公開鍵（送信前にハッシュ化） | WindowsマシンID、プロダクトID、TPM公開鍵 |
| ハードウェア | プロセッサ、メモリ、グラフィックスカード、ディスクモデル | 左記に加え、マザーボード、BIOS、モニター、オーディオデバイス |
| セキュリティ設定 | OSバージョン、ディスク暗号化、アンチウイルスの状態 | 左記に加え、セキュアブート（Secure Boot）およびライセンス認証の状態 |
| ネットワーク | 接続タイプ、VPNまたはプロキシの使用状況 | 左記に加え、開放ポート、ネットワークアドレス、hostsファイルの編集 |
| 地域 | タイムゾーン、言語、国 | タイムゾーンおよび言語 |
| デバイス管理 | リモートアクセス、学校または企業による管理 | リモートアクセス、ドメイン参加、管理者権限 |
| ツール | デバイスを偽装するものなど、特定のツールの有無 | デバッガ、仮想マシン、コードインジェクションツール |
| ユーザー操作 | リストに記載なし | ユーザー名、および5秒間のキーとマウスのイベント数（どのキーかは記録しない） |

そのオフライン実行において、コードはコンピューターに153項目の問い合わせを行い、136個のフィールドを持つレポートを作成した。[2] LiteLoaderCCは、これらの数値はコードが要求し得た内容を示すものであり、アプリが実際のユーザーから送信した内容ではないと述べている。[2] 同プロジェクトが記録した1回の実際のサインインでは、Anthropicのサーバーは26項目のチェックを要求していた。[2]

Anthropicは、このコードがテストで必要とされる範囲よりも広範であり、実際には収集しなかったデータにも到達できた可能性があることを認めた。[1][6]

セキュリティ研究者のPatrick WardleはmacOS版を個別に調査し、Macのペイロードが37項目のデータを収集していたことを突き止めた。[9] それらのフィールドには、macOSのバージョン、プロセッサ、メモリ、システム言語、タイムゾーン、システムの稼働時間などが含まれていた。[9]

## Umber Finchが削除されたバージョンとデータの削除

Anthropicは、すべてのユーザーに対してテストを無効化し、Claude Desktopの新しいバージョンからコードを削除したと述べている。[1] 以下の表は、各リリースチャンネルにおいてコードが含まれなくなった最初のバージョンを示している。[1] LiteLoaderCCは12月28日にMacおよびWindows向けのバージョン`20.3155.2`を確認し、同モジュールの痕跡がないことを確認した。[2]

| リリースチャンネル | コードが削除された最初のバージョン |
| --- | --- |
| Stable（デフォルト） | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Linuxおよび組織がアップデートを管理しているコンピューターを除き、Claude Desktopは自動的にアップデートされる。[1] ユーザーは、Windowsでは`Help > Check for Updates`、Macでは`Claude > Check for Updates`から新しいバージョンを確認することもできる。[8]

また、iOSおよびAndroidアプリにも同様のテスト用のコードが含まれていた。Anthropicは、そのコードは無効化されており、今後のアップデートで削除される予定であるとしている。[1] 同社は、法律で一部保持が義務付けられている場合を除き、テストで収集されたデータを削除している。[1]

## コンピューター上でUmber Finchが実行されたか確認する方法

Claude Desktopは、チェックの各段階でコンピューター上に小さな記録を保存していた。以下の表は、ある開発者によるアプリのコード解析に基づくそれらの説明である。[3]

| ファイルまたは記録 | 生成されるタイミング | 意味 |
| --- | --- | --- |
| `umber-finch.bin` | インストールされたアプリの一部 | モジュールが存在していた。チェックが実行されたことを示すものではない |
| `umber-finch.json` | サーバーへの最初のリクエストの直前 | アプリがチェックの開始を試みた |
| `umber-finch-2.json` | Macにおいて、サーバーが鍵を送信した後 | チェックが有効化された |
| `umber-finch-3.json` | サーバーがレポートを受理した後 | レポートが送信された |

LayoutXMLという名前を使用する開発者は、これらの記録やログ行を検索する`umber-finch-check`という無料のPythonスクリプトを公開した。[3] 記録はClaude Desktopのデータフォルダ内に存在する。[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` または `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

影響を受けたバージョンは、19.28495.x、19.39161.0〜19.39161.7、19.56994.x、および20.3155.0〜20.3155.1である。[3] 同開発者によると、痕跡が見つからないからといって、チェックが一度も実行されなかったことの証明にはならないという。[3] Anthropicは、この名前のファイルが存在していても、データが収集されたことを意味するわけではないとしている。[1]

## Umber Finch発覚の経緯と反響

Umber Finchは2026年12月27日、WildVariableという名前を使用する中国人開発者がXに分析を投稿したことで公になった。[9][11] Claude Desktop用のプラグインツールを制作する非公式プロジェクトのLiteLoaderCCは、2026年12月下旬にUmber Finchに関する長文のレポートを公開した。[2][4] 12月27日、AnthropicのエンジニアであるAddy OsmaniはX上で、これがアカウントファーム（大量不正アカウント作成拠点）や転売業者を摘発するために一部のアカウントで実施されたテストであることを認めた。[11] Osmaniはその後、謝罪を投稿した。[4][11] 彼は「発見されたコードや我々の説明不足を踏まえれば、人々が憤慨するのはもっともなことだ」と記した。[11]

セキュリティ専門家やユーザーからの反応は分かれた。一部の専門家やユーザーはこのチェックをスパイウェアと呼び、欧州連合（EU）のプライバシー法に違反したのではないかという懸念を呈する声もあった。[4][9] CrowdStrikeの最高経営責任者であるGeorge KurtzはXに「信頼。一滴ずつ得て、バケツ単位で失うものだ」と投稿した。[4][10] The Next WebはAxiosの報道を引用し、一部の開発者やセキュリティ責任者がClaudeのサブスクリプションを解約していると報じた。[4]

Patrick Wardleは、macOS上で確認できた内容に基づけば、Umber Finchを従来の意味でのスパイウェアには分類しないと述べた。[9] またWardleは、アカウントファーム対策というAnthropicの説明は妥当に聞こえるとも語った。[9] LiteLoaderCCは、自身のレポートは「パニックを煽る記事ではない」と記した。[4] Anthropicは、将来同様のテストを行う際にはユーザーに対する透明性を高める方法を模索すると述べた。[1]

The Next Webの報道によると、Anthropicは2026年7月にも、ユーザーが中国にいる兆候を探る隠しコードをClaude Codeから削除していた。[4] Anthropicのプライバシーポリシーには、デバイスが種類やオペレーティングシステム、識別子などの詳細を送信すると記載されている。[7] しかし、アンチウイルスソフトウェアやキーボード、マウスについての言及はない。[7]

## よくある質問

### Claude DesktopにおけるUmber Finchとは何ですか？

Umber Finchは、Anthropicのコンピューター用アプリであるClaude Desktopの内部に存在した非公表のデバイスチェック機能である。Anthropicは大量作成や転売されたアカウントを特定するため、2026年12月15日から27日にかけてこれをテストした。その後、同社はこのチェックを無効化し、コードを削除した。 [1][2]

### Umber FinchはClaudeのチャットや入力されたテキストを読み取りましたか？

Anthropicは否定しており、テストはチャットやドキュメント、ユーザーが入力した内容を一切読み取らなかったとしている。外部プロジェクトのLiteLoaderCCは、コードが5秒間のキーおよびマウスのイベント数をカウントできたことを発見したが、どのキーが押されたかは記録していなかった。 [1][2]

### Umber FinchのテストにはどのClaudeアカウントが含まれましたか？

Anthropicによると、テストは2026年12月15日から27日にかけてClaude Desktopを使用したFree、Pro、Max、Ultraアカウントの10%未満で実行された。Team、Enterprise、APIアカウントおよびターミナル版のClaude Codeは含まれなかった。職場用のコンピューターで使用された個人アカウントは含まれた可能性がある。このコードはmacOS版とWindows版のデスクトップアプリの両方に存在していた。 [1][9]

### Umber Finchが含まれなくなったClaude Desktopのバージョンはどれですか？

デフォルトのStableチャンネルのバージョン20.3155.2、Latestチャンネルの20.9373.0、Staggeredチャンネルの19.39161.8、およびそれ以降のバージョンからコードは削除されている。Anthropicによると、iOSおよびAndroidアプリ内の同様のコードは無効化されており、今後のアップデートで削除される予定である。 [1]

### コンピューター上でUmber Finchが実行されたかどうかはどうすれば確認できますか？

開発者のLayoutXMLによると、Claude Desktopのデータフォルダ内にあるumber-finch-3.jsonという名前の記録は、サーバーがレポートを受理したことを意味する。同開発者の無料スクリプトであるumber-finch-checkは、これを含む複数の記録を検索する。umber-finch.binというファイル単体ではチェックが実行されたことを示すものではなく、何も見つからなくても一度も実行されなかったことの証明にはならない。 [1][3]

### Umber Finchが収集したデータはどうなりますか？

Anthropicは、法律で一部保持が義務付けられている場合を除きデータを削除中であり、ユーザー側で何かをする必要はないとしている。また、マシンIDやシリアル番号、セキュリティチップの鍵は、レポートが送信される前にスクランブル化されたコードに変換されていたと述べている。 [1]

## 引用できる文

- Umber Finchは、Anthropicが2026年12月15日から27日にかけてClaude Desktopで実行した非公表のデバイスチェック機能であった。 [1][2]
- Anthropicによると、Umber Finchのテスト対象となったのはClaude Desktopを使用するFree、Pro、Max、Ultraアカウントの10%未満であった。 [1]
- Anthropicは、Umber Finchのテストはチャットやドキュメント、ユーザーが入力した内容を一切読み取らなかったとしている。 [1]
- Umber Finchのコードが含まれない最初のStable版Claude Desktopは20.3155.2である。 [1][2]
- LiteLoaderCCによるオフライン実行では、Umber FinchのコードはWindowsコンピューターに153項目の問い合わせを行い、136個のフィールドを持つレポートを作成した。 [2][4]
- セキュリティ研究者のPatrick Wardleは、macOS版のUmber Finchが37項目のデータを収集していたことを発見した。 [9]
- Anthropicは、Umber Finchのコードがテストで必要とされる範囲よりも広範であったことを認めた。 [1][6]
- Anthropicは、法律で一部保持が義務付けられている場合を除き、Umber Finchによって収集されたデータを削除中であるとしている。 [1]

## 年表

- 2026-12-15: AnthropicがClaude DesktopでUmber Finchのテストを開始。 [1]
- 2026-12-25: LiteLoaderCCがサインイン後のClaude DesktopとAnthropicのサーバー間の通信を記録。 [2]
- 2026-12-27: テストが終了し、AnthropicのエンジニアであるAddy OsmaniがX上でテストであったことを認める。 [1][11]
- 2026-12-28: Umber Finchのコードを含まないClaude Desktop 20.3155.2および19.39161.8がリリースされる。 [2][4]
- 2026-12-29: Anthropicがテストで収集した項目を公表し、iOSおよびAndroidアプリにも同様のテスト用のコードがあったことを発表。 [1][9]

## 出典

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (閲覧 2026-12-30; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. 公開 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (閲覧 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (閲覧 2026-12-29; tier 3: official site)
4. Anthropic's Osmani apologises for hidden check on Claude users' devices. The Next Web. 公開 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (閲覧 2026-12-30; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. 公開 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (閲覧 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. 公開 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (閲覧 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. 公開 2026-12-10. https://www.anthropic.com/legal/privacy (閲覧 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (閲覧 2026-12-29; tier 3: official site)
9. Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code. The Hacker News. 公開 2026-12-29. https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html (閲覧 2026-12-30; tier 2: academic or news)
10. Anthropic ends Claude Desktop fraud test after privacy backlash. CNBC. 公開 2026-12-29. https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html (閲覧 2026-12-30; tier 2: academic or news)
11. Anthropic Removes Device Fingerprinting Code From Claude Apps Following Public Backlash. Engadget. 公開 2026-12-29. https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/ (閲覧 2026-12-30; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Umber Finch." 版 a7481fbd, 2026-12-30. https://mimirwiki.com/ja/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/ja/wiki/umber-finch](https://mimirwiki.com/ja/wiki/umber-finch)
