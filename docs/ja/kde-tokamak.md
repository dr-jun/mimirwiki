---
title: "Tokamak (KDE Plasmaのデザイン提案)"
subtitle: "Niccolò VenerandiによるKDE PlasmaおよびKDEアプリケーション向けの個人的ビジュアルデザイン提案であり、KDEの公式決定やロードマップではない"
canonical_url: https://mimirwiki.com/ja/wiki/kde-tokamak
language: ja
page_class: entity
revision_sha256: 5c648c3b4cdf6368afb983a50281180b1a55a8eba0d0a89b5f0df7b4d4c70b7c
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/ja/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/ja/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/ja/wiki/kde-tokamak.jsonld
translations:
  en: https://mimirwiki.com/wiki/kde-tokamak
  ko: https://mimirwiki.com/ko/wiki/kde-tokamak
  zh: https://mimirwiki.com/zh/wiki/kde-tokamak
  es: https://mimirwiki.com/es/wiki/kde-tokamak
  de: https://mimirwiki.com/de/wiki/kde-tokamak
  fr: https://mimirwiki.com/fr/wiki/kde-tokamak
  pt: https://mimirwiki.com/pt/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  it: https://mimirwiki.com/it/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/ja/wiki/kde-tokamak](https://mimirwiki.com/ja/wiki/kde-tokamak)

# Tokamak (KDE Plasmaのデザイン提案)

> KDE開発者のNiccolò Venerandiがコミュニティからのフィードバックを得るための個人的な提案として2026年12月24日に公開したTokamakは、4つのマテリアル（Pastel、Frost、Glaze、Veil）、臨界減衰スプリングモーション、およびUnionを介したCSSベースのスタイリングを中心とした統一的なビジュアルシステムを概説している。この公開物には、デザイン仕様書、ライトおよびダークスキームにおける47個のアプリケーションウィンドウと29個のPlasma画面を網羅したモックアップ、および8.5 GBのKDE Linuxテスト用ISOが含まれている。TokamakはKDEに採用されておらず、変更が加えられたブランチもアップストリームのKDEプロジェクトには提出されていない。

Tokamakは、KDE開発者でありビジュアルデザイナーのNiccolò Venerandiによって2026年12月24日に公開された、KDE PlasmaおよびKDEアプリケーション向けの個人的なビジュアルデザイン提案である。これはKDEの公式な決定、承認済みのロードマップ、あるいはアップストリームに提出された変更ではない。

**別名:** KDE Tokamak, Tokamakスタイル, Tokamakデザインシステム

## 主要な事実

- **作成者:** Niccolò Venerandi（KDE開発者・ビジュアルデザイナー） [1]
- **ステータス:** 個人的な提案。KDEの公式な決定や計画ではなく、ブランチはアップストリーム未提出 (時点 2026-12-26) [1]
- **公開日:** 2026年12月24日 [1]
- **モックアップおよびテストイメージ:** 47個のアプリウィンドウ、29個のPlasma画面（ライト/ダーク）、8.5 GBのKDE Linuxテスト用ISO [4]
- **主要マテリアル:** Pastel、Frost、Glaze、Veil [1]
- **主要技術スタック:** Union（CSSによるQtスタイリング）、KWin（focusveil）、Qt Waylandパッチ [1]

## ファクトシート

- **種別:** 個人的なビジュアルデザイン提案（KDEの公式方針ではない） [1]
- **作成者:** Niccolò Venerandi (Niccolò Vé) [2]
- **対象環境:** KDE PlasmaおよびKDEアプリケーション [1]
- **公開日:** 2026年12月24日 [1]
- **デザインマテリアル:** Pastel（Wellsを含む）、Frost、Glaze、Veil [5]
- **モーションモデル:** 臨界減衰スプリング（ジェスチャーしきい値25%） [1]
- **アップストリーム状況:** アップストリームのKDEリポジトリへ未提出 [2]
- **テスト用ISO:** KDE Linuxベースのライブイメージ（8.5 GB） [4]

## Tokamakの概要と個人的提案としての位置づけ

2026年12月24日、KDE開発者でありビジュアルデザイナーのNiccolò Venerandi（Niccolò Vé名義でもクレジットされる）は、KDE PlasmaおよびKDEアプリケーションを対象とした包括的なビジュアルスタイルコンセプトであるTokamakを公開した。[1][2] Venerandiは発表の中で、Tokamakは自身の個人的な提案および見解であり、KDEの決定事項や公式ロードマップではないことを明確に強調した。[1]

文書化された仕様書とあわせて、この提案にはライトとダークの両カラースキームにおける**47個のアプリケーションウィンドウ**と**29個のPlasma画面**のモックアップ、さらに8.5 GBと報じられた起動可能なKDE Linuxテスト用ISOが含まれている。[1][4] 2026年12月24日にPhoronixが報じたところによると、Tokamakの変更を含むコードブランチはまだアップストリームのKDEプロジェクトに提出されておらず、プロジェクトはフィードバック収集と実験の段階にとどまっている。[2]

## 4つのマテリアル：Pastel、Frost、Glaze、Veil

Tokamakは、デスクトップとアプリケーションのサーフェスを4つの定義されたマテリアルで構成しており、それぞれが特定のインターフェース上の役割と結びついている。[1][5]

| マテリアル | 役割 | 視覚的挙動 |
| --- | --- | --- |
| **Pastel** | 永続的で非インタラクティブなサーフェス（ウィンドウコンテンツ、サイドバー） | 最大限の可読性を確保するための単色で完全不透明な質感。壁紙のアクセントカラーがわずかに色付けされる。一段深く窪んだ**Wells**が要素をグループ化する [1][5] |
| **Frost** | 一時的または重なり合うUIクローム（ポップアップ、メニュー、ツールチップ、ダイアログ、パネル、通知、OSD） | 彩度・明度・コントラスト調整を伴うぼかし半透明の背景に加え、明暗いずれの背景上でも判読性を保つための不透明度90%の色付けを備える [1][5] |
| **Glaze** | 直接操作可能なコントロール（ボタン、リスト項目、メニュー項目、タブ、トグル） | `border-image-proximity`距離プロパティを使用してポインター位置からエッジが照らされる。隣接するボタンも近くの光をわずかに受ける [1] |
| **Veil** | アクティブウィンドウ、開いているメニュー、モーダルダイアログ背後のフォーカス分離 | KWinエフェクトの`focusveil`を介して周囲のコンテンツをぼかし彩度を下げる。端の近くで2 pxのぼかしを適用し、200 pxにわたって減衰させる（`backdrop-filter: blur(2px) saturate(88%)`） [1][4] |

## スプリングモーション、ジェスチャー、およびアイコンデザイン

Tokamakは、線形イージングによるトランジションを、オーバーシュートやバウンスなしに滑らかに収束する**臨界減衰スプリング**（critically damped springs）に置き換えている。[1][5] ランチャーが開いている途中で再度クリックされた場合など、アニメーションの途中でターゲットが変化した際には、スプリングは現在の位置と速度を維持したまま連続的に方向を転換する。[1][5]

ビュートランジションでは、退出するビューと進入するビューが**72 px**移動し、退出側のビューはモーションの最初の3分の2の間でフェードアウトする。[5] 2軸方向の移動では、デフォルトで所要時間の**60%**にわたって垂直軸が先行し、逆方向の動作では先行する軸を入れ替えることで、要素が同じ弧をたどって戻るようになっている。[1][5] タッチパッドおよびタッチジェスチャーは移動距離の**25%**を超えた時点で確定し、素早いフリック操作を行った場合はどの地点からでもトランジションが完了する。[1][5] また、Linux und Ichによる独自の報道では、カスタム壁紙は同梱されていないものの、Breezeと比較して再設計されたファイルアイコンやよりフラットなパネルが採用されていることが指摘されている。[3]

## Union、KWin、Waylandパッチ、および既存環境との並行テスト

Venerandiは、Tokamakを単なる場当たり的なテーマエフェクトとして実装するのではなく、3つのコアレイヤーにわたって構築した。[1]

- **Union**: Web形式のスタイルシートを読み込んでQt WidgetsとQt Quickの両インターフェースを描画するCSSベースのQtスタイリングエンジンであり、Glazeで使用される新しい`border-image-proximity`プロパティも含まれている。[1]
- **KWin**: 個々のウィンドウが滑らかな角丸を伴うサーフェス単位のぼかし、彩度、コントラスト、明度を要求できるようにする`org_kde_plasma_surface_effects_v1`プロトコルを導入しているほか、Veilの背景処理向けに`focusveil`エフェクトを備えている。[1]
- **Qt Wayland**: 個別のWaylandポップアップウィンドウとして開いた際に即座に閉じてしまっていたメニュー配置やコンボボックスの不具合を修正するパッチを追加しており、これによりKWinがQt Quickメニューの背後にぼかしを適用できるようになっている。[1]

スタンドアロンのKDE Linux ISOを起動したくないユーザーは、非公式のコミュニティスクリプトである`o-abuawad/tokamak-session`を利用できる。これは`/usr`を変更したりUSBドライブに書き込んだりすることなく、Tokamakを独立したセッションとして`/opt/tokamak`に展開するものである。[3][6] 同リポジトリには、MITライセンスが適用されるのはインストーラースクリプトとドキュメントのみであり、Tokamakのアセット自体は対象外であることが明記されている。[6] Arch Linux上のPlasma 6.8.4で行われたテストにおいて、Linux und Ichは現在のISOでKWinのクラッシュを回避するためにスクリプトへ小規模な修正が必要であったと報告している。[3]

## 採用状況と未確定の計画

Tokamakは引き続きコミュニティでの議論を目的とした提案にとどまっており、KDEのBreezeテーマの承認された後継ではない。[1][2][4] 変更されたコードブランチがアップストリームに提出されていないため、確定したリリースバージョンや採用スケジュールはなく、`focusveil`、`org_kde_plasma_surface_effects_v1`、あるいはCSS駆動のスタイリングルールといった個々のコンポーネントが提示された形のままKDE Plasmaに導入される保証もない。[2]

デザイン上のトレードオフ、ハードウェアによるぼかし処理のパフォーマンス、およびサードパーティ製アプリケーションとの互換性に対してKDEコミュニティがどのように反応するかは、2027年に向けたフィードバックの課題として開かれている。[2]

## よくある質問

### TokamakはKDE Plasmaの公式な再設計やロードマップですか？

いいえ。TokamakはKDE開発者のNiccolò Venerandiがコミュニティでの議論のために公開した個人的なビジュアルデザイン提案であり、KDEの公式な決定、計画、あるいは承認されたBreezeの代替テーマではありません。 [1][2][3]

### Tokamakのコード変更はKDEにマージされましたか？

いいえ。2026年12月24日時点で、変更が加えられたTokamakのブランチはアップストリームのKDEプロジェクトへの提出すら行われておらず、確定した採用スケジュールもありません。 [2]

### Tokamakにおける4つのマテリアルとは何ですか？

Pastel（永続的なコンテンツやサイドバー向けの不透明なサーフェス）、Frost（メニュー、ダイアログ、パネル向けの不透明度90%の色付けを伴うぼかし半透明クローム）、Glaze（ポインター位置によって照らされるインタラクティブ要素）、およびVeil（アクティブウィンドウや開いているメニューの背後にあるコンテンツをぼかし彩度を下げるKWinのfocusveilエフェクト）の4つです。 [1][4][5]

### Tokamakのアニメーションとジェスチャーはどのように動作しますか？

Tokamakはバウンスやオーバーシュートを起こさず、動作の途中でも滑らかに方向転換できる臨界減衰スプリングを使用しています。トランジションではビューが72 px移動し、ジェスチャーは移動量の25%を超えると確定し、素早いフリック操作ではどの距離からでも遷移が完了します。 [1][5]

### オペレーティングシステムを置き換えずにTokamakを試すにはどうすればよいですか？

8.5 GBのKDE Linuxライブテスト用ISOを起動するか、MITライセンスで公開されている非公式のtokamak-sessionスクリプトを使用して既存のPlasma環境と共存する形で/opt/tokamakにインストールすることができます。ただし、Linux und Ichは現在のISOでKWinのクラッシュを防ぐために小規模な修正が必要だったと指摘しています。 [3][4][6]

## 引用できる文

- TokamakはKDE PlasmaおよびKDEアプリに対するNiccolò Venerandiの個人的なビジュアルデザイン提案であり、KDEの公式な決定やロードマップではない。 [1][3][4]
- 2026年12月24日の公開物には、ライトおよびダークモードにおける47個のアプリケーションウィンドウと29個のPlasma画面のモックアップ、および8.5 GBのKDE Linuxテスト用ISOが含まれている。 [1][4]
- Tokamakは4つのインターフェースマテリアルを定義している。Pastel（壁紙のわずかな色付けと窪んだWellsを備える不透明サーフェス）、Frost（不透明度90%の色付けを伴うぼかし半透明サーフェス）、Glaze（ポインターで照らされるインタラクティブコントロール）、およびVeil（focusveilによる背景のぼかしと彩度低下）である。 [1][4][5]
- 実装は、Qt WidgetsとQt Quick向けのUnion CSSスタイリング、KWinプロトコル（org_kde_plasma_surface_effects_v1およびfocusveil）、ならびにQt Waylandのポップアップ修正パッチに及んでいる。 [1]
- 2026年12月24日時点で、TokamakのコードブランチはアップストリームのKDEプロジェクトに提出されていない。 [2]

## 年表

- 2026-12-24: Niccolò VenerandiがTokamakの個人的デザイン提案、仕様書、47個のアプリと29個のPlasmaモックアップ、およびKDE Linuxテスト用ISOを公開。 [1][2][4][5]
- 2026-12-24: PhoronixがTokamakについて報じ、変更されたブランチがアップストリームのKDEプロジェクトに提出されていないことを指摘。 [2]
- 2026-12-25: Linux und IchおよびOpenNETがこの提案を取り上げ、非公式の並行インストーラーであるtokamak-sessionを用いたテストについても言及。 [3][4][6]

## 出典

1. A proposal for a new KDE design system. The Libre News. 公開 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (閲覧 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. 公開 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (閲覧 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. 公開 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (閲覧 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. 公開 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (閲覧 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (閲覧 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (閲覧 2026-12-26; tier 3: official site)

## このページを引用する

Mimirwiki. "Tokamak (KDE Plasmaのデザイン提案)." 版 5c648c3b, 2026-12-26. https://mimirwiki.com/ja/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/ja/wiki/kde-tokamak](https://mimirwiki.com/ja/wiki/kde-tokamak)
