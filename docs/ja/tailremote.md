---
title: "TailRemote"
subtitle: "ウェブブラウザで開ける無料のリモートデスクトップ"
canonical_url: https://mimirwiki.com/ja/wiki/tailremote
language: ja
page_class: entity
revision_sha256: 564f73d3bb3df3c0d068fbb8de5202548bace81178379341213d852878fe5a87
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/tailremote.md
  txt: https://mimirwiki.com/ja/wiki/tailremote.txt
  json: https://mimirwiki.com/ja/wiki/tailremote.json
  jsonld: https://mimirwiki.com/ja/wiki/tailremote.jsonld
translations:
  en: https://mimirwiki.com/wiki/tailremote
  ko: https://mimirwiki.com/ko/wiki/tailremote
  zh: https://mimirwiki.com/zh/wiki/tailremote
  es: https://mimirwiki.com/es/wiki/tailremote
  de: https://mimirwiki.com/de/wiki/tailremote
  fr: https://mimirwiki.com/fr/wiki/tailremote
  pt: https://mimirwiki.com/pt/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  it: https://mimirwiki.com/it/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/ja/wiki/tailremote](https://mimirwiki.com/ja/wiki/tailremote)

# TailRemote

> TailRemoteは、macOS、Windows、LinuxのPCをウェブブラウザから閲覧・操作できるプログラムである。対象のコンピュータに約0.5 MBのホストアプリをインストールし、リンクを開くかQRコードを読み取ることで接続する。無料（AGPL-3.0）でアカウントは不要である。両端末はTailscaleまたは同じローカルネットワークを共有している必要がある。2026年12月2日に公開され、同年12月26日にバージョン2.5.1がリリースされた。

TailRemoteは、ウェブブラウザ上で別のコンピュータを閲覧・操作できる無料のオープンソースリモートデスクトッププログラムである。操作対象のコンピュータに約0.5 MBの小型ホストプログラムをインストールするだけで、閲覧用のアプリを導入することなく別の端末から接続できる。両方の端末がTailscaleや家庭・職場などの同一プライベートネットワークを共有している必要がある。

**別名:** LewisOrton/tailremote, TailRTC

## 主要な事実

- **価格とライセンス:** 無料、オープンソース（AGPL-3.0）、アカウント不要 [1]
- **ホストインストーラのサイズ:** 0.51 MB（macOS）、0.53 MB（Windows）、約0.33 MB（Linux） (時点 2026-12-29) [2]
- **閲覧側の要件:** 任意のウェブブラウザ（専用ビューアアプリ不要） [1]
- **初回リリース:** 2026年12月2日 [2]
- **最新バージョン:** v2.5.1（2026年12月26日） (時点 2026-12-29) [3]
- **GitHubスター数:** 19,875（2026年12月29日時点） (時点 2026-12-29) [2]

## ファクトシート

- **開発者:** Lewis Orton [1]
- **種別:** リモートデスクトップ・ホストソフトウェア [1]
- **初回リリース:** 2026年12月2日 [2]
- **最新バージョン:** 2.5.1（2026年12月26日） (時点 2026-12-29) [3]
- **ライセンス:** GNU AGPL-3.0 [2]
- **主要言語:** C（ネイティブOS APIを使用） [2]
- **ホスト対応環境:** macOS 14.0以降（Apple silicon）、Windows 10/11 x64、Linux Wayland [2]
- **閲覧側対応環境:** ウェブブラウザ、およびSteam経由の早期アクセス版ネイティブアプリ [1]
- **ネットワークモード:** Tailscale（標準）またはLAN / VPNダイレクトモード（Direct Mode） [4]
- **ストリーミングプロトコル:** WebRTCピアツーピア（独自のTailRTCエンジン） [2]
- **GitHubスター数:** 19,875（2026年12月29日時点） (時点 2026-12-29) [2]
- **提携関係:** Tailscale Inc.とは無関係 [1]

## TailRemoteの概要と画面配信の仕組み

TailRemoteは、Lewis Ortonが開発し2026年12月2日に初回リリースされたオープンソースのリモートデスクトッププログラムである。[1][2] 両方のコンピュータに大容量のクライアントをインストールする代わりに、操作したいマシンに約0.5 MBのホストプログラムを導入する仕組みをとる。[1][2] そのコンピュータを閲覧・操作するには、ノートPCやタブレット、スマートフォンのウェブブラウザでプライベートアドレスを開くか、QRコードを読み取る。[1][2]

TailRemoteは、追加アプリなしでリアルタイムのピアツーピア配信を行うブラウザ標準規格のWebRTCを用いて、端末間で映像、音声、入力信号を伝送する。[2][6] 同プロジェクトはTailRTCと呼ばれる独自のC言語製エンジンとネイティブのシステムインターフェースを採用することで、インストーラのサイズを0.5 MB前後に抑えている。[1][2] TailRemoteはAGPL-3.0ライセンスのもとで無料提供されており、アカウント登録も不要で、Tailscaleとの提携関係はない。[1][2] 2026年12月26日にはバージョン2.5.1が公開された。[3] 2026年12月29日時点で、GitHubページは19,875個のスターを獲得している。[2]

## TailRemoteのインストールとセットアップ方法

TailRemoteは、macOS、Windows、およびWaylandディスプレイシステムを使用するLinux環境でホストとして動作する。[2] 下の表は、TailRemoteのGitHubリポジトリに記載されているホストのシステム要件とインストーラのサイズである。[2]

| ホスト環境 | 要件 | ファイルサイズ |
| --- | --- | --- |
| Linux | Waylandディスプレイシステム、Arch、Ubuntu、またはDebianパッケージ | 約0.33 MB |
| macOS | Apple silicon搭載機上のmacOS 14.0以降 | 0.51 MB |
| Windows | Windows 10または11、64ビット（x64） | 0.53 MB |

ホストコンピュータでのTailRemoteのセットアップは次の3つの手順で行う。[2] 1. 操作対象のコンピュータにホストプログラムをインストールし、macOSの場合は「画面収録」と「アクセシビリティ」の権限を付与する。[2] 2. Tailscaleの管理コンソールでHTTPS証明書（HTTPS Certificates）を有効にするか、TailRemoteをLAN / VPNモードに切り替える。[2] 3. 閲覧側の端末から、生成されたウェブアドレスをブラウザで開くかQRコードを読み取る。[2]

Tailscaleは、ユーザーの端末同士を暗号化されたプライベートネットワーク（tailnetと呼ばれる）内で接続するネットワークサービスである。[5] TailRemoteは利用者をTailscaleに縛り付けるものではなく、LAN / VPNモードを使えばローカルネットワーク上や、Headscale、NetBird、ZeroTier、カスタムWireGuard環境でも動作する。[1][2] プロジェクトのサイトでは、AIコーディングツール向けの設定手順や、Steamを通じて提供されるスマートフォン、タブレット、デスクトップ、Steam Deck向けの早期アクセス版ネイティブアプリも案内されている。[1][2]

## TailRemoteのネットワークモードとセキュリティポリシー

プロジェクトのセキュリティポリシーによると、TailRemoteの安全性はTailscaleモードとLAN / VPNモードのどちらを使用するかによって異なる。[4] 標準のTailscaleモードでは、シグナリングと画面メディアはTailRemoteのサーバーを経由せず、ユーザーのTailscaleネットワーク内でHTTPS（ポート7443）およびWebRTCを介して暗号化されて通信される。[1][4] ただし、Tailscaleモードは無人アクセスを前提に設計されており、追加のログイン画面やセッションごとの承認プロンプトは表示されない。[4] ユーザーのTailscaleアクセス規則によって許可された端末であれば、即座にホストを操作できる。[4]

LAN / VPNモード（ダイレクトモード：Direct Modeと呼ばれる）では、メディア通信にはWebRTCの暗号化が使われる一方、ウェブUI、ログイン、WebRTCシグナリングは暗号化されない平文のHTTPで通信される。[4] 信頼できないネットワーク上では、攻撃者がアクセストークンやセッションクッキーを傍受したり、接続のハンドシェイクを改ざんしたりする恐れがあるとプロジェクト側は警告している。[4] 同ポリシーは、信頼できるプライベートネットワーク内または暗号化されたVPNの内部でのみLAN / VPNモードを実行するよう指示している。[4] ダイレクトモードのポートを公共のインターネットに直接公開してはならない。[4] ダイレクトモードでは回数制限付きの6文字のアクセスコードが使用される。[4]

ロックされたコンピュータの解除や管理者権限プロンプトへの応答を行うため、TailRemoteは任意の特権バックグラウンドヘルパーを提供している。[4] Windowsではこのヘルパーは管理者専用フォルダ内のLocalSystemサービスとして動作し、macOSではローカル専用のlaunch daemonを使用する。[4] ポリシーによれば、TailRemoteは分析データやテレメトリを一切収集しないが、更新確認のためにupdates.tailremote.comへ通信し、英語以外のウェブUIファイルをdl.tailremote.comからダウンロードする。[4]

2026年12月19日、同プロジェクトはLinux版に関するセキュリティ勧告を1件公開した。[4] 同じコンピュータ上の別のユーザーがLAN / VPNモードを有効にし、そのアクセストークンを取得できてしまうという問題であった。[4] プロジェクトはこの深刻度を「低（low）」と評価した。[4] 2026年12月29日時点で、プロジェクトのウェブサイトやGitHubリポジトリに第三者機関によるセキュリティ監査報告書は掲載されていない。[1][4]

## 他のリモートデスクトップツールとの比較

TailRemoteはGitHubページ上で、著名な4つのリモートデスクトップツールとの比較表を公開している。[2] 下の表はTailRemote自身の比較表に基づき、主な違いを抜粋したものである。[2]

| プログラム | ビューアアプリ不要 | アカウント・料金なしで利用可能 | プライベートネットワークなしで動作 |
| --- | --- | --- | --- |
| MoonlightおよびSunshine | 不可 | 可 | 不可 |
| Parsec | Windowsホスト上のChromiumブラウザのみ | アカウントが必要 | アカウントが必要 |
| RustDesk | 有料のProプランまたはプレビュー版ウェブクライアント | 可（自社ホストサーバー使用時） | 可 |
| TailRemote | 可 | 可 | 不可 |
| TeamViewer | 有料プランまたはアカウントが必要 | 不可 | 可 |

また開発者は速度テストの結果として、最大120フレーム/秒（fps）、および遅延240 msの9,500キロメートル回線上で53.2フレーム/秒を達成したと報告している。[1][2] いずれの数値も開発者自身による計測値である。[1][2]

## TailRemoteの制限事項と設計上の境界

TailRemoteはプライベートネットワーク内で自身のコンピュータを操作するために設計されているため、VPNなしで外部ネットワークにいる他者へ一時的なリモートサポートを行う用途には対応していない。[2] macOSホストにはApple siliconおよびmacOS 14.0以降が必要であり、LinuxホストにはWaylandデスクトップ環境が求められる。[2]

開発者の比較表に記載されている機能のうち、ゲームパッドのパススルーや4:4:4クロマカラーのストリーミングなどは、2026年12月29日時点では実装済みではなく計画中と記されている。[2] TailRemoteはオープンソースであるが外部からのコードのプルリクエストは受け付けておらず、送信しても自動的にクローズされる。[2] 外部ユーザーであってもGitHub上でバグ報告や機能要望のIssueを登録することは可能である。[2] 本プログラムはAGPL-3.0でライセンスされているため、改変してネットワーク越しに展開する組織は、同ライセンスのソースコード共有規定を確認する必要がある。[2]

## よくある質問

### TailRemoteは無料ですか？

はい。TailRemoteはAGPL-3.0ライセンスに基づく無料のオープンソースソフトウェアであり、有料プランや利用端末数の制限はなく、ベンダーのアカウントも不要です。 [1][2]

### TailRemoteにはTailscaleが必要ですか？

いいえ。HTTPS証明書とプライベートネットワークを自動処理できるためTailscaleが標準モードとなっていますが、TailRemoteにはLAN / VPNモードも備わっています。このモードは家庭や職場のネットワークのほか、Headscale、NetBird、ZeroTier、またはカスタムWireGuard上でも動作します。 [1][2]

### TailRemoteはどのコンピュータを操作できますか？

Apple silicon搭載のmacOS 14.0以降、64ビット版のWindows 10または11、およびWayland環境のLinux（Arch、Ubuntu、Debian）を操作できます。3つのホスト用インストーラはいずれも約0.5 MB以下です。 [2]

### TailRemoteの画面を見るのに専用アプリは必要ですか？

いいえ。ノートPC、タブレット、スマートフォンの通常のブラウザでホストのウェブリンクを開くか、QRコードを読み取るだけで利用できます。なお、モバイル端末、デスクトップ、Steam Deck向けの早期アクセス版ネイティブアプリもSteam経由で任意に提供されています。 [1][2]

### TailRemoteは安全ですか？

TailRemoteの安全性は選択するネットワークモードに依存します。Tailscaleモードでは、通信はプライベートのTailscaleネットワーク内で暗号化されますが、Tailscaleのアクセス規則以外の追加ログイン画面は表示されません。LAN / VPNモードでは、ログインとシグナリングに暗号化されていないHTTPが使用されます。プロジェクト側は、このモードを信頼できるネットワークや暗号化されたVPNでのみ使用し、公共のインターネットには決して公開しないよう警告しています。 [4]

### TailRemoteはRustDeskやTeamViewerとどう違いますか？

TailRemoteの比較表によると、TailRemoteは0.5 MBのホストを使用し、ビューアアプリなしで任意のブラウザから開け、アカウントも不要である一方、プライベートネットワークを必須としています。TeamViewerとRustDeskはVPNなしの一時的な接続に対応しており、TeamViewerでブラウザから閲覧するにはアカウントまたは有料プランが必要です。 [2]

## 引用できる文

- TailRemoteはLewis Ortonが開発したAGPL-3.0ライセンスの無料オープンソースリモートデスクトップホストであり、ビューアアプリなしでWebRTCを介してウェブブラウザに画面を配信する。 [1][2][6]
- TailRemoteのホストインストーラのサイズは、macOS（Apple silicon、14.0以降）で0.51 MB、64ビット版Windows 10/11で0.53 MB、Linux Waylandで約0.33 MBである。 [2]
- TailRemoteは2026年12月2日に初回リリースされ、2026年12月26日にバージョン2.5.1に到達し、2026年12月29日時点でGitHubスター数は19,875であった。 [2][3]
- 標準のTailscaleモードにおいて、TailRemoteはTailscaleのアクセス規則に依拠し、追加の確認ダイアログや二次ログインプロンプトを表示しない。 [4]
- LAN / VPNモードでは、TailRemoteはログインとWebRTCシグナリングを暗号化されていないHTTPで送信するため、ポートを公共のインターネットや信頼できないネットワークに決して公開しないようユーザーに警告している。 [4]
- TailRemoteはプライベートネットワークやVPNなしでの一時的なリモートアシスタンスには対応しておらず、外部からのコードのプルリクエストも受け付けていない。 [2]
- TailRemoteが公表している120fpsおよび53.2fps（遅延240 ms時）という性能数値は、開発者自身のベンチマークによるものである。 [1][2]

## 年表

- 2026-12-02: Lewis OrtonがAGPL-3.0ライセンスのもとでGitHubにTailRemoteのリポジトリを公開。 [2]
- 2026-12-19: TailRemote 2.3.0がリリースされ、Linuxのローカル制御インターフェースに関する深刻度「低」のセキュリティ勧告（GHSA-jf8j-f946-vph2）が公開される。 [3][4]
- 2026-12-21: TailRemote 2.4.0でWayland対応の拡大とともにUbuntuおよびDebian向けのLinuxパッケージが追加される。 [3]
- 2026-12-26: TailRemote 2.5.1が自動HDR10ネゴシエーション機能とプラットフォーム別の修正を含めて公開される。 [3]

## 出典

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. TailRemote (Lewis Orton). https://tailremote.com/ (閲覧 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote (閲覧 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). 公開 2026-12-26. https://github.com/LewisOrton/tailremote/releases (閲覧 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote/security (閲覧 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. Tailscale. https://tailscale.com/docs/how-to/quickstart (閲覧 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (閲覧 2026-12-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "TailRemote." 版 564f73d3, 2026-12-29. https://mimirwiki.com/ja/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/ja/wiki/tailremote](https://mimirwiki.com/ja/wiki/tailremote)
