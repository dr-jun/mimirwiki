---
title: "dav1d（AV1デコーダー）"
subtitle: "VideoLANが保守する、AV1動画フォーマット向けのオープンソースかつクロスプラットフォームなCPUデコーダー"
canonical_url: https://mimirwiki.com/ja/wiki/dav1d
language: ja
page_class: entity
revision_sha256: 877e63bce9a4d9a3acf404f6b72b9f5a533fa11353d31bae9bb3d080c8c19d6e
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/ja/wiki/dav1d.md
  txt: https://mimirwiki.com/ja/wiki/dav1d.txt
  json: https://mimirwiki.com/ja/wiki/dav1d.json
  jsonld: https://mimirwiki.com/ja/wiki/dav1d.jsonld
translations:
  en: https://mimirwiki.com/wiki/dav1d
  ko: https://mimirwiki.com/ko/wiki/dav1d
  zh: https://mimirwiki.com/zh/wiki/dav1d
  es: https://mimirwiki.com/es/wiki/dav1d
  de: https://mimirwiki.com/de/wiki/dav1d
  fr: https://mimirwiki.com/fr/wiki/dav1d
  pt: https://mimirwiki.com/pt/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  it: https://mimirwiki.com/it/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/ja/wiki/dav1d](https://mimirwiki.com/ja/wiki/dav1d)

# dav1d（AV1デコーダー）

> dav1dは、AOMediaの支援を受け、VideoLAN、VLC、およびFFmpegの貢献者によって構築された自由かつオープンソースのAV1ソフトウェアデコーダーである。FirefoxやChromeなどのブラウザ、VLCやFFmpegなどのメディアツール、Android 12以降の端末、さらにMetaやNetflixのアプリにおいて、高速なCPUベースのAV1再生を可能にする。リリース1.6.0（「Concorde」、2026年12月26日）ではほぼロックフリーなスケジューラが導入され、開発者のテストでは64スレッドでの1080pデコードが約40%高速化した。

dav1dは、Alliance for Open Media（AOMedia）の後援のもと、VideoLAN、VLC、およびFFmpegのコミュニティによって開発された、AV1動画フォーマット向けのオープンソースかつクロスプラットフォームなソフトウェアデコーダーである。名称は「dav1d is an AV1 decoder」の再帰的頭字語に由来する。C99と手動最適化されたアセンブリ言語で記述されており、専用のハードウェアデコードが利用できないデスクトップ、モバイル、および組み込み機器において、汎用CPU上でAV1動画をデコードする。2026年12月26日にリリースされたバージョン1.6.0（「Concorde」）では、コア数の多いプロセッサにおけるスレッド競合を軽減するため、タスクスケジューラが刷新された。

**別名:** libdav1d, dav1dデコーダー

## 主要な事実

- **最新リリース:** 1.6.0（「Concorde」）、2026年12月26日 (時点 2026-12-27) [1]
- **ライセンス:** 2条項BSDライセンス（BSD 2-Clause） [4]
- **使用言語とビルド:** C99およびアセンブリ言語、MesonおよびNinja [4]
- **1.6.0における64スレッド1080pデコード:** 新スケジューラにより約40%高速化（開発者測定値） (時点 2026-12-26) [1]
- **後継プロジェクト:** dav2d（AV2デコーダー、2026年5月31日発表） [12]

## ファクトシート

- **正式名称:** dav1d is an AV1 decoder [3]
- **開発元:** VideoLAN、VLC、FFmpegコミュニティ（AOMedia後援） [3]
- **初期発表:** 2018年10月1日 [3]
- **初の正式リリース:** 0.1.0（「Gazelle」）、2018年12月11日 [16]
- **最新リリース:** 1.6.0（「Concorde」）、2026年12月26日 (時点 2026-12-27) [1]
- **直前のリリース:** 1.5.5（「Sonic」）、2026年11月27日 [2]
- **ライセンス:** 2条項BSDライセンス（BSD 2-Clause） [4]
- **プログラミング言語:** C99およびSIMDアセンブリ言語 [4]
- **ビルドシステム:** MesonおよびNinja [4]
- **対応フォーマット:** すべてのAV1機能、8/10/12ビット、4:2:0、4:2:2、4:4:4、モノクロ [16]
- **修正された脆弱性:** CVE-2024-1580（1.4.0で修正） [2]

## AV1動画再生におけるdav1dの役割

dav1dは、Alliance for Open Mediaが公開したロイヤリティフリーの動画コーデックであるAV1を、デバイスのCPU上で直接デコードする。[3][5] VideoLANの代表であるジャン＝バティスト・ケンプ（Jean-Baptiste Kempf）は2018年10月1日に同プロジェクトを紹介した際、AV1のリファレンスデコーダーは研究用のコードベースであり、改善の余地が大きいと記した。[3] VideoLAN、VLC、およびFFmpegを支えるコミュニティは、小型かつ高速で、適切にマルチスレッド化され、オペレーティングシステムやプロセッサアーキテクチャを問わず移植可能であることを目指してdav1dを構築した。[3][4]

AV1フォーマットが登場した当初、多くのデバイスはハードウェアデコーダーを搭載しておらず、特に低価格帯のスマートフォンでは現在でも非搭載であることが多いため、ブラウザや動画アプリはCPU上のソフトウェアでAV1をデコードしている。[5][8] dav1dは8ビット、10ビット、12ビットの色深度のほか、4:2:0、4:2:2、4:4:4、およびモノクロの各プロファイルを含むAV1仕様全体をサポートしている。[16] アーキテクチャ固有のアセンブリ最適化を伴うC99で記述され、MesonとNinjaでビルドされており、オープンソースとプロプライエタリの双方のソフトウェアに組み込めるよう、寛容な2条項BSDライセンス（BSD 2-Clause）のもとで配布されている。[3][4]

## dav1dの採用実績と利用箇所

dav1dは主要なウェブブラウザ、モバイルOS、メディアフレームワーク、およびストリーミングアプリにおいて、標準または統合されたソフトウェアAV1デコーダーとして機能している。[5][8][9] バージョン1.5.4に関する2026年7月17日のリリース記事において、開発者のジャン＝バティスト・ケンプは、dav1dが「おそらく数十億台のデバイスで動作している」と推計した。[15] AOMediaも同様に、このライブラリを使用するプラットフォームやツールとして、Google Chrome、Safari、Mozilla Firefox、Microsoft Edge、Android、iOS、Windows、macOS、Linux、FFmpeg、およびVLCを挙げている。[5]

| ソフトウェアまたはプラットフォーム | dav1dの役割 | 開始日または報告日 |
| --- | --- | --- |
| Mozilla Firefox | Firefox 67以降のデスクトップ版（Windows、macOS、Linux）における標準AV1デコーダー | 2019年5月[9] |
| Netflix Androidアプリ | 10ビットストリームに対応するソフトウェアAV1再生 | 2020年2月5日[11] |
| Meta（FacebookおよびInstagramリール） | ベンチマーク評価を経て採用された、iOSおよびAndroid動画プレーヤー内のAV1デコーダー | 2023年2月21日[10] |
| Android 12以降 | 2024年3月のGoogle Playシステムアップデートを通じて配信（当初はアプリ側のオプトインが必要だった） | 2024年4月19日報道[8] |
| Chrome、Safari、Firefox、Edge | ウェブブラウザでのAV1再生（AOMedia概要） | 2026年4月29日概要[5] |
| VLC | AV1再生（AOMedia概要） | 2026年4月29日概要[5] |
| FFmpeg | ビルド時に`--enable-libdav1d`で有効化される`libdav1d`デコーダー | FFmpegドキュメント、2026年12月27日確認[17] |

## dav1d 1.6.0 Concordeの変更点とパフォーマンス

コードネーム「Concorde」と呼ばれるdav1d 1.6.0は、Concordeシリーズの最初のリリースとして2026年12月26日に公開された。[1][2] このリリースは8名の貢献者による137件のコミットで構成されており、そのうち100件以上はヘンリク・グラムナー（Henrik Gramner）によって作成された。[1] 技術面での中心的な変更は、従来のタスクスケジューラをほぼロックフリーな設計へと置き換えた点にある。この新設計では、進捗追跡のための明示的なメモリオーダリングやロックフリーな保留タスクスタックを採用し、フレームごとのミューテックスを廃止したほか、処理の準備が整ったときにのみスレッドのウェイクアップを送信する仕組みとなっている。[1][2] リリース発表によると、これらの変更により、64スレッド実行時のスレッドコンテキストスイッチが従来の20分の1に削減された。[1]

また、このアップデートでは、エントロピーデコードのパスではなく再構成パスでループフィルタマスクを構築するようになったため、次のフレームの処理をより早く開始できるようになった。[1][2] 2つのパス間で保持されるブロック情報は、1ブロックあたり8、16、または24バイトにパックされるようになり、このバッファのサイズは4分の1に縮小した。[1] パレット、ループフィルタレベル、および確率テーブルの小型化と相まって、フレームスレッディング（複数フレームの同時デコード）有効時の1080p再生におけるピークメモリ使用量が6%から17%削減され、開発者のテストではAMD Ryzen 7950X上でのデコード速度が2%から3%向上した。[1] その他の最適化として、x86 AVX2のフィルムグレイン処理、AArch64のフィルムグレインおよび高ビット深度の予測・動き補償コード、空マスク時のループフィルタスキップ、CDEFスキップ、ならびにCLI引数処理の改善が含まれている。[2]

以下の速度向上のデータは、新スケジューラの導入前後で1080pクリップをデコードしたdav1d開発者によるものであり、PhoronixおよびLinuxiacも同じ数値を報じている。[1][6][7] 旧スケジューラでは、12スレッドを超えるとデコード速度の向上がほぼ頭打ちとなり、32スレッドを超えると低下していた。[1] リリース記事では、別のマシンでは異なる数値になると注記されている。[1]

| スレッド数 | 新スケジューラによる速度向上（1080pクリップ） | 測定者 |
| --- | --- | --- |
| 4または8スレッド | 約2%〜3%高速化 | dav1d開発者[1] |
| 32スレッド | 約12%高速化 | dav1d開発者[1] |
| 64スレッド | 約40%高速化、コンテキストスイッチは20分の1に減少 | dav1d開発者[1] |

## dav1dのリリース履歴

2018年10月1日の発表に続き、dav1dは2018年12月11日に最大12ビットまでの完全なAV1仕様サポートを備えた初の正式リリースである0.1.0（「Gazelle」）に到達した。[3][16] 「Sonic」と呼ばれる1.5.xブランチの期間中、開発作業は主に移植性の向上やRISC-Vなどの新しい命令セットへの対応に加え、ARMおよびx86の継続的な保守に重点が置かれた。[15] 2026年12月26日の1.6.0の直前には、2026年7月17日にバージョン1.5.4が、2026年11月27日に1.5.5がリリースされている。[1][2][15]

2026年12月27日時点では、VideoLANのプロジェクトページには依然として最新リリースとして1.5.4が記載されていたが、ソースリポジトリ内の変更履歴ファイル`NEWS`にはすでに1.5.5および1.6.0の内容が収録されていた。[2][4] 1.6.0におけるバグ修正では、空間レイヤー出力、デコードエラー報告、負のストライドを伴う境界外アクセス、x86-32における非アライメントスタックによるクラッシュ、さらに過大なフレーム寸法や無効なタイルグループの拒否処理にも対処している。[2]

## セキュリティ更新、rav1d、および後継のdav2d

複雑な動画デコーダーは信頼できないメディアストリームを処理するため、メモリ安全性のバグについて厳密に監視されている。[14] CVE-2024-1580では、非常に大きなフレームサイズを持つ動画によって引き起こされ、メモリ破損につながる恐れがあるdav1dの整数オーバーフローが報告された。[13] dav1dの変更履歴にはバージョン1.4.0での修正が記載されており、米国脆弱性データベース（NVD）のエントリでは1.4.0より後のバージョンへのアップグレードが推奨されている。[2][13] NVDにおけるCVSS 3.1の基本値は評価機関によって異なり、NISTはこの脆弱性を8.8（重要：High）、報告元であるGoogleは5.9（警告：Medium）と評価している。[13]

また、dav1dからは2つの関連プロジェクトが派生した。[12][14] 1つ目は、ISRGのProssimoイニシアチブとImmunantが作成した**rav1d**であり、これは既存の最適化済みアセンブリルーチンを再利用しつつ、dav1dのC言語コードを移植したメモリ安全なRust実装である。[14] 2つ目は、VideoLANが2026年5月31日に発表した**dav2d**であり、後継の動画コーデックであるAV2向けに同じBSD系ライセンスのもとで提供される別個のオープンソースデコーダーである。[12] ケンプは1.6.0のリリース記事の中で、現在は作業の大半がdav2dに向けられているものの、AV1は「非常に長い間存在し続ける」ため、dav1dも維持されると記している。[1]

## よくある質問

### dav1dとは何ですか？

dav1dは、Alliance for Open Mediaの後援のもと、VideoLAN、VLC、およびFFmpegのコミュニティによってC99とアセンブリ言語で記述された、AV1動画フォーマット向けの自由かつオープンソースのソフトウェアデコーダーです。2条項BSDライセンス（BSD 2-Clause）のもとでCPU上で動作し、デスクトップ、スマートフォン、および各種アプリにおいて高速なAV1再生を実現します。 [3][4]

### どのプログラムやオペレーティングシステムがdav1dを使用していますか？

dav1dは、VLC、FFmpeg（`libdav1d`デコーダー経由）、デスクトップ版Firefox（2019年5月のFirefox 67以降で標準）、Android 12以降の端末（2024年3月のGoogle Playシステムアップデート以降）、MetaのFacebookおよびInstagramリールアプリ、ならびにNetflixのAndroidアプリで使用されています。また、AOMediaはChrome、Safari、Edge、iOS、Windows、macOS、およびLinuxも採用例として挙げています。 [5][8][9][10][11][17]

### dav1d 1.6.0はどのくらい高速になりましたか？

1080pクリップを用いた開発者自身のテストでは、dav1d 1.6.0の新しいスケジューラにより、デコード速度が64スレッドで約40%、32スレッドで約12%、4または8スレッドで2%〜3%高速化しました。また、1080pでフレームスレッディングを使用した際のピークメモリ使用量は6%〜17%減少しました。なお、開発者は別のマシンでは異なる数値になると注記しています。 [1]

### AV1ハードウェアデコーダーを搭載していないスマートフォンでもAV1動画を再生できますか？

はい、可能です。AV1ハードウェアデコーダー非搭載のスマートフォンでも、dav1dのようなソフトウェアデコーダーを使用することでCPU上でAV1をデコードできます。Android 12以降の端末には2024年3月のGoogle Playシステムアップデートを通じてdav1dが配信されており、当初はアプリ側のオプトインが必要だったものの、9to5Googleはほとんどの端末がこの方法で少なくとも毎秒30フレームの720p動画を再生できると報じています。 [5][8]

### dav1dとdav2dの違いは何ですか？

dav1dが2018年に策定されたAV1動画フォーマットをデコードするのに対し、dav2dはAlliance for Open Mediaによる後継コーデックであるAV2をデコードするために2026年5月31日に発表された新しいVideoLANプロジェクトです。どちらもBSD系のオープンソースライセンスを採用しており、dav2dの開発と並行してdav1dの保守も継続されています。 [1][12]

## 引用できる文

- dav1dは、2条項BSDライセンス（BSD 2-Clause）のもと、C99およびアセンブリ言語で記述されたオープンソースのAV1ソフトウェアデコーダーである。 [4]
- dav1d 1.6.0（「Concorde」）は2026年12月26日に発表され、8名の貢献者による137件のコミット（うち100件以上はヘンリク・グラムナーによるもの）が含まれている。 [1]
- 1080pクリップを用いた開発者のテストにおいて、dav1d 1.6.0で導入されたスケジューラは64スレッドで約40%高速に動作し、コンテキストスイッチを20分の1に削減した。 [1]
- dav1d 1.6.0は、1080pでのフレームスレッディング使用時のピークメモリ使用量を6%〜17%削減し、ブロック情報バッファのサイズを4分の1に縮小した。 [1]
- Firefox 67は2019年5月、Windows、macOS、およびLinuxのデスクトップ環境においてdav1dを標準で有効化した。 [9]
- Android 12以降の端末には2024年3月のGoogle Playシステムアップデート経由でdav1dが配信され、ほとんどの端末で720p30のソフトウェアデコードが可能になった。 [8]
- 非常に大きなAV1フレームサイズにおける整数オーバーフローの脆弱性であり、dav1dのバージョン1.4.0で修正されたCVE-2024-1580は、CVSS 3.1スコアにおいてNISTから8.8、Googleから5.9と評価されている。 [2][13]
- VideoLANは2026年5月31日、dav1dで始まった取り組みを引き継ぐオープンソースのAV2デコーダーとしてdav2dを発表した。 [12]

## 年表

- 2018-10-01: ジャン＝バティスト・ケンプがVideoLAN、VLC、およびFFmpegコミュニティを代表してdav1dを公に発表。 [3]
- 2018-12-11: 初の正式リリースとなるdav1d 0.1.0（「Gazelle」）が公開され、12ビットを含む完全なAV1仕様サポートを提供。 [16]
- 2019-05: Firefox 67がデスクトッププラットフォームにおける標準のAV1デコーダーとしてdav1dを有効化。 [9]
- 2020-02-05: Netflixがdav1dを使用してAndroidでの10ビットAV1ストリーミングを開始。 [11]
- 2023-02-21: MetaがFacebookおよびInstagramリール向けのアプリレベルAV1デコーダーとしてdav1dを導入した詳細を公開。 [10]
- 2024-02-19: dav1d 1.4.0で修正された整数オーバーフローの脆弱性であるCVE-2024-1580がNVDで公開。 [2][13]
- 2024-04-19: 2024年3月のGoogle Playシステムアップデートを通じてAndroid 12以降の端末にdav1dが展開されたことを9to5Googleが報道。 [8]
- 2024-09-09: ISRG Prossimoが、dav1dのC言語コードをRustへ移植したrav1dに関する初の技術解説記事を公開。 [14]
- 2026-05-31: VideoLANがAV2向けのオープンソースデコーダーであるdav2dを発表。 [12]
- 2026-07-17: RISC-VおよびARM向けの最適化を含むdav1d 1.5.4がリリース。 [15]
- 2026-11-27: CDEFおよび動きベクトルの最適化を含むdav1d 1.5.5（「Sonic」）がリリース。 [2]
- 2026-12-26: ほぼロックフリーなタスクスケジューラを搭載したdav1d 1.6.0（「Concorde」）が公開。 [1]

## 出典

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. 公開 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (閲覧 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (閲覧 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. 公開 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (閲覧 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (閲覧 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. 公開 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (閲覧 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. 公開 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (閲覧 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. 公開 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (閲覧 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. 公開 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (閲覧 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. 公開 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (閲覧 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. 公開 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (閲覧 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. 公開 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (閲覧 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. 公開 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (閲覧 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. 公開 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (閲覧 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. 公開 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (閲覧 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. 公開 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (閲覧 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. 公開 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (閲覧 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (閲覧 2026-12-27; tier 3: official site)

## このページを引用する

Mimirwiki. "dav1d（AV1デコーダー）." 版 877e63bc, 2026-12-27. https://mimirwiki.com/ja/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/ja/wiki/dav1d](https://mimirwiki.com/ja/wiki/dav1d)
