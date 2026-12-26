---
title: "Freenet (Freenet 1.0)"
subtitle: "2026年12月25日にv1.0.0としてリリースされたRustベースの分散型ピアツーピアWebプラットフォーム（従来のJavaベースのHyphanetとは別系統）"
canonical_url: https://mimirwiki.com/ja/wiki/freenet
language: ja
page_class: entity
revision_sha256: 1394d9288541eb809c707ed31f36e4ba23af7acc4e19328624e1f12297685ac0
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/ja/wiki/freenet.md
  txt: https://mimirwiki.com/ja/wiki/freenet.txt
  json: https://mimirwiki.com/ja/wiki/freenet.json
  jsonld: https://mimirwiki.com/ja/wiki/freenet.jsonld
translations:
  en: https://mimirwiki.com/wiki/freenet
  ko: https://mimirwiki.com/ko/wiki/freenet
  zh: https://mimirwiki.com/zh/wiki/freenet
  es: https://mimirwiki.com/es/wiki/freenet
  de: https://mimirwiki.com/de/wiki/freenet
  fr: https://mimirwiki.com/fr/wiki/freenet
  pt: https://mimirwiki.com/pt/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  it: https://mimirwiki.com/it/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/ja/wiki/freenet](https://mimirwiki.com/ja/wiki/freenet)

# Freenet (Freenet 1.0)

> 2026年12月25日にリリースされたFreenet 1.0（freenet-core v1.0.0）は、ユーザーが運用するノード同士で帯域幅、ストレージ、計算資源を共有し、中央集権的なサーバーを介さずにブラウザからアクセス可能なリアルタイムアプリケーションをホストする基盤である。ローンチ時点で掲載されているエコシステムアプリには、River（グループチャット）、Atlas（180以上のアプリや出版物を収録する探索ディレクトリ）、Delta、freenet-git、Fora、Freebird、FreeHoleなどがある。オリジナルのFreenetであるHyphanetとは異なり、再設計されたRustアーキテクチャはネットワークレベルでの強力な匿名性を保証していない。river.freenet.orgやatlas.freenet.orgなどのWebゲートウェイでは、ホストされた鍵がゲートウェイサーバー上に暗号化されて保存される旨の警告が表示され、完全なプライバシーを得るにはローカルへのFreenetノードのインストールが必要とされる。独立した第三者によるセキュリティ監査および大規模なベンチマークは未確認のままである。

Freenet（v1.0.0、コアリポジトリはfreenet/freenet-core）は、イアン・クラーク（Ian Clarke）によって2026年12月25日に公開された、Rustベース・AGPLライセンスの分散型ピアツーピア（P2P）プラットフォームであり、リアルタイムアプリケーション向けにサーバー不要で動作するWorld Wide Webの代替基盤である。旧コードネーム「Locutus」の後継にあたり、1999年に始まったJavaベースの匿名データストア（現在はHyphanetという名称で独立して継続）とは別のシステムである。

**別名:** Freenet 1.0, freenet-core, Locutus

## 主要な事実

- **最新リリース:** v1.0.0（2026年12月25日、アルファ版終了） [6]
- **言語およびライセンス:** Rust / AGPLv3（Freenet上のアプリにAGPLは義務付けられない） [1]
- **GitHubでの注目度:** 3,229スター、205フォーク、44ウォッチャー（2026年12月26日時点） (時点 2026-12-26) [5]
- **主要アプリ:** River、Atlas（180件以上掲載）、Delta、freenet-git [3]
- **旧プロジェクトとの分離:** 1999年開始のJava版Freenetは2023年にHyphanetへ改称 [10]
- **対応プラットフォーム:** Windows、macOS、Linux、Docker、Nix（モバイルアプリは未提供） [6]

## ファクトシート

- **創設者:** イアン・クラーク（Ian Clarke / Freenet Project Inc.、米国501(c)(3)非営利団体） [3]
- **コアリポジトリ:** github.com/freenet/freenet-core [5]
- **旧コードネーム:** Locutus（2023年まで） [1]
- **コアライセンス:** GNU Affero General Public License (AGPLv3) [1]
- **v1.0.0リリース日:** 2026年12月25日（15:58 UTC） [6]
- **旧来の対応プロジェクト:** Hyphanet（オリジナルのJavaベースFreenet） [10]
- **対応クライアント:** Webブラウザ、またはFreenet API経由のネイティブアプリ [3]
- **モバイル対応:** 未対応（v1.0.0時点） [6]

## Freenet 1.0の公開とサーバー不要のピアツーピア設計

**2026年12月25日**、創設者のイアン・クラーク（Ian Clarke）は**Freenet 1.0**（`freenet/freenet-core` `v1.0.0`）のリリースを発表し、1年間にわたるライブネットワークでのテストを経てアルファ段階を終了した。[3][6] **AGPLv3**ライセンスの下で**Rust**によって再構築されたFreenet（2026年12月26日時点で`freenet-core`は**3,229スター**、**205フォーク**、**44ウォッチャー**を記録し、`freenet/web`は369スターを獲得）は、静的なファイルストアではなく、分散型の計算およびアプリケーション層として機能する。[1][2][5][7]

ノードを実行する各ユーザーが帯域幅、ストレージ、処理能力を少しずつ提供することで、特定のサーバーや運営者に所有されることなく、アプリケーションがピア間で分散維持される。[3] ユーザーは標準的なWebブラウザ、またはFreenetのAPIを呼び出すネイティブクライアントを通じてアプリにアクセスでき、`1.0`ではデプロイ済みのコントラクト（contract）およびデリゲート（delegate）インターフェースに対する**後方互換性**が約束されている。[3] `v1.0.0`リリースでは、**Windows（`freenet.exe`）、macOS（`Freenet.dmg`）、Linux**向けのデスクトップインストーラーに加え、DockerおよびNix向けのガイドが提供されているが、**モバイルアプリはまだ存在しない**と明記されている。[6]

## アプリケーション（River、Atlas、Delta、freenet-git）とゲートウェイの信頼境界

Freenetの公式サイトおよびローンチ発表では、すでにネットワーク上で稼働しているライブのピアツーピアアプリケーションが紹介されている。[3][4]

- **River**: 中央の運営者を介さずにSignalやWhatsAppのような操作感を目指して設計された分散型グループチャット。[3][4]
- **Atlas**: **180以上**のアプリ、ブログ、出版物を掲載するネットワーク上の探索ディレクトリ。[3]
- **Delta & freenet-git**: フォーラム・画像掲示板（`Fora`）、ゲーム（`FreeChess`、`VoxRedux`）、共同キャンバス（`FreePlace`）、暗号化ファイル転送（`FreeHole`）、マイクロブログ（`Freebird`）、検索（`clover-search`）といったコミュニティ製アプリと並んで紹介されている。[3][4]

ホスト型Webゲートウェイを利用すれば、ノードをインストールする前にアプリをプレビューできるが、**`atlas.freenet.org`**と**`river.freenet.org`**の双方において、データおよびアカウントのアクセス鍵が**「このサーバー上に暗号化されて保存されています。完全なプライバシーを得るにはFreenetをインストールしてください（Stored encrypted on this server. Install Freenet for full privacy.）」**という明確な警告が表示される（Atlasでは、ゲートウェイの管理者がサーバー保存されたアクセス鍵を読み取れる可能性があることも注記されている）。[6][8][9]

## 従来のFreenet（Hyphanet）との違い

独立系技術メディア（OpenNET）の報道および旧開発チームの公式Webサイトでは、**Freenet 1.0**と**Hyphanet**が歴史的系譜を共有しつつも、明確に異なる別個のシステムであることが強調されている。[1][10]

| 項目 | Hyphanet（オリジナルのFreenet、1999年） | Freenet 1.0（旧コードネーム Locutus） |
| --- | --- | --- |
| 実装言語 | Java [1] | Rust（`freenet-core`、AGPLv3） [1][2] |
| 中核の目的 | 検閲耐性のある匿名データストアおよび静的サイト（Opennet / 友人間の接続） [1][10] | ライブ・リアルタイムの分散型Webアプリおよび計算基盤 [1][3] |
| 名称の変遷 | 2023年にHyphanetへ改称 [10] | 2023年にLocutusからFreenetの名称を継承 [1][10] |
| 匿名性モデル | 強力なプライバシー・匿名性保護 [10] | ネットワークレベルの強力な匿名性は**保証しない** [1] |

## 実験的ステータス、セキュリティ監査、および未確認のベンチマーク

12月25日のブログ記事と`v1.0.0`のリリースノートの双方において、`1.0`は完成したソフトウェアではなくアルファ段階の終了を示すものであると明確に注意喚起されている。すなわち、Freenetには**「まだバグがあり（still has bugs）」**、多くの点で依然として**「実験的（experimental）」**であり、ルーティングや同期の問題を洗い出すためにはより広範な実環境での利用が必要とされている。[3][6] 2026年12月26日時点で、**独立した第三者機関によるセキュリティ監査**の完了や、**大規模なネットワーク性能・レイテンシのベンチマーク**については未確認のままである。[3][6]

## よくある質問

### Freenet 1.0は従来のFreenet（現在のHyphanet）とどのように違いますか？

両者はコードベースもアーキテクチャも別個のものである。1999年に始まったJavaベースの匿名データストアは2023年にHyphanetへと改称された一方、Freenet 1.0（旧コードネームLocutus）はリアルタイムの分散型Webアプリ向けにRustで新規に書き直されたシステムであり、ネットワークレベルの強力な匿名性は保証していない。 [1][10]

### Riverのようなアプリはどのようにして中央サーバーなしで動作するのですか？

Freenetノードを実行する各ユーザーが帯域幅、ストレージ、処理能力を提供することで、企業のクラウドサーバー上ではなく参加ピア全体にまたがってアプリケーションが稼働する仕組みになっている。バージョン1.0では、デプロイ済みのコントラクトおよびデリゲートインターフェースに対する後方互換性が約束されている。 [3]

### Webゲートウェイの利用とローカルへのFreenetノードのインストールでは、プライバシー面でどのような違いがありますか？

river.freenet.orgやatlas.freenet.orgなどのホスト型ゲートウェイでは、ユーザーのアクセス鍵が暗号化された状態でゲートウェイサーバー上に保存されるため、ゲートウェイ運営者がその信頼境界を管理することになる。完全なピアツーピアのプライバシーを確保するには、Freenetをローカル環境にインストールする必要がある。 [6][8][9]

### River、Atlas、Delta、freenet-gitとは何ですか？

いずれもFreenetエコシステムの主要なアプリおよびコンポーネントである。Riverは分散型グループチャット、Atlasは180以上のアプリや出版物を掲載するネットワーク上のディレクトリであり、Deltaとfreenet-gitはFora、Freebird、FreeHoleなどのコミュニティ製アプリとともに掲載されている。 [3][4]

### Freenet 1.0は商用本番レベルで堅牢化されており、モバイルでも利用できますか？

いいえ。v1.0.0リリースによりWindows、macOS、Linux、Docker、Nix向けのアルファ版は終了したものの、モバイルアプリはまだ提供されていない。イアン・クラークもプラットフォームにはまだバグがあり実験的であると述べており、独立したセキュリティ監査や大規模なベンチマークも未確認のままである。 [3][6]

## 引用できる文

- Freenet 1.0（freenet/freenet-core v1.0.0）は、サーバー不要のリアルタイムアプリ向けRustベース・AGPLv3ライセンスの分散型ピアツーピアプラットフォームとして、2026年12月25日に公開された。 [1][2][3][6]
- Freenet 1.0（旧コードネームLocutus）は、Hyphanetとして継続している1999年開始のJavaベースFreenetとは別システムであり、ネットワークレベルの匿名性を保証しない。 [1][10]
- ローンチ時点で掲載されているエコシステムアプリケーションには、River（グループチャット）、Atlas（180以上のアプリや出版物を収録するディレクトリ）、Delta、freenet-gitがあり、ブラウザまたはネイティブAPIクライアントからアクセスできる。 [3][4]
- ホスト型ゲートウェイのriver.freenet.orgとatlas.freenet.orgは、アカウント鍵がゲートウェイサーバー上に暗号化されて保存されると警告し、完全なプライバシーのためにFreenetをローカルにインストールするよう案内している。 [6][8][9]
- 2026年12月26日時点で、Freenet 1.0にはモバイルアプリがなく、創設者からも依然としてバグを含む実験的段階と説明されており、確認済みの独立したセキュリティ監査や大規模な性能ベンチマークも存在しない。 [3][6]

## 年表

- 1999: オリジナルのFreenetプロジェクトが分散型の匿名データストアとして開始される。 [1][10]
- 2023: オリジナルのJava版FreenetチームがネットワークをHyphanetに改称し、一方でRustによる新規書き直し版（コードネームLocutus）がFreenetの名称を採用する。 [1][10]
- 2026-12-25: イアン・クラークがFreenet 1.0（freenet/freenet-core v1.0.0）をリリースし、アルファ段階を終了するとともにコントラクトの後方互換性を約束する。 [3][6]
- 2026-12-26: OpenNETとXERJがFreenet 1.0を報じ、freenet-coreのGitHubスター数が3,229に達する。 [1][2][5]

## 出典

1. Freenet 1.0 release news. OpenNET. 公開 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (閲覧 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. 公開 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (閲覧 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. 公開 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (閲覧 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (閲覧 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (閲覧 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. 公開 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (閲覧 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (閲覧 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (閲覧 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (閲覧 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (閲覧 2026-12-26; tier 3: official site)

## このページを引用する

Mimirwiki. "Freenet (Freenet 1.0)." 版 1394d928, 2026-12-26. https://mimirwiki.com/ja/wiki/freenet
---

Canonical page: [https://mimirwiki.com/ja/wiki/freenet](https://mimirwiki.com/ja/wiki/freenet)
