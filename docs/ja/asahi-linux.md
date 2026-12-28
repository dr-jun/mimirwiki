---
title: "Asahi Linux"
subtitle: "AppleのM1、M2、M3チップ搭載Mac向けLinux"
canonical_url: https://mimirwiki.com/ja/wiki/asahi-linux
language: ja
page_class: entity
revision_sha256: 1612c01b97b15848f152a496ea05a5421eb98c155018516b5f6efc50b3fa33ca
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/ja/wiki/asahi-linux.md
  txt: https://mimirwiki.com/ja/wiki/asahi-linux.txt
  json: https://mimirwiki.com/ja/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/ja/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/ja/wiki/asahi-linux](https://mimirwiki.com/ja/wiki/asahi-linux)

# Asahi Linux

> Asahi LinuxはM1、M2、M3チップ搭載のMacにインストール可能である。M4、M5、M6搭載のMacにはインストールできない。それらのMac向けには、Gravity Linux（M4対応）とAurora Siliconベータ版（M1からM6対応）という別の2つのプロジェクトが存在する。推奨バージョンはFedora Linux 45をベースとしたFedora Asahi Remixである。インストールはmacOSのターミナルで1つのコマンドを実行して開始され、macOSはLinuxと共存する形でMacに残る。AppleはこれらのMacで他のオペレーティングシステムを起動することを許可しているため、脱獄（jailbreak）は必要ない。2026年12月28日時点では、USB-C経由のモニター出力、Thunderbolt機器、Touch IDは動作せず、M3 Macにおける3Dグラフィックス機能は未完成である。

Asahi Linuxは、Apple独自設計のチップを搭載したMacでLinuxオペレーティングシステムを動作させるためのボランティアプロジェクトである。すぐにインストール可能なバージョンはFedora Asahi Remixと呼ばれ、Fedora Projectと共同で制作されている。

**別名:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux on Apple Silicon

## 主要な事実

- **動作対象:** M1、M2、M3チップ搭載Mac（M3 Ultra搭載のMac Studioを除く） (時点 2026-12-28) [5]
- **インストール不可:** A18 Pro（MacBook Neo）、M4、M5、M6チップ搭載Mac (時点 2026-12-28) [6]
- **推奨バージョン:** Fedora Asahi Remix（Fedora Linux 45ベース） (時点 2026-12-28) [2]
- **インストール後のmacOS:** Mac上に残り、起動するシステムを所有者が選択する (時点 2026-12-28) [16]
- **空きディスク容量:** インストーラーがmacOSのアップデート用に38 GBの空き容量を残すため、38 GBを超える空き容量が必要 (時点 2026-12-28) [16]
- **M3サポート:** 2026年9月6日以降対応。3Dグラフィックスは未完成 (時点 2026-12-28) [9]

## ファクトシート

- **種類:** ボランティアプロジェクト、自由かつオープンソースのソフトウェア [1]
- **創設者:** Hector Martin (marcan) [1]
- **対応チップ:** M1、M2、M3（M3 Ultraを除く） (時点 2026-12-28) [5]
- **推奨バージョン:** Fedora Asahi Remix (Fedora Linux 45) (時点 2026-12-28) [2]
- **デスクトップ環境:** KDE Plasma 6.8（標準）、GNOME 51 (時点 2026-12-28) [2]
- **グラフィックス規格:** OpenGL 4.6、OpenGL ES 3.2、OpenCL 3.0、Vulkan 1.4 (時点 2026-12-28) [2]
- **最新の進捗報告:** 2026年12月27日 (Linux 7.4) [10]
- **生成AIで作成されたコード:** 受け入れ不可 [11]
- **ウェブサイト:** https://asahilinux.org/ [1]

## Asahi Linuxとは

Asahi Linuxは、Apple独自設計のチップを搭載したMacにLinuxオペレーティングシステムをもたらすプロジェクトである。**Hector Martin**が創設し、最初の対象機種はM1チップを搭載した2020年発売のMac mini、MacBook Air、MacBook Proであった。目標は日常的に利用できるLinuxを実現することである。Asahiは日本語で昇る太陽（朝日）を意味する。また、Macの名前の由来となったリンゴの品種「McIntosh」の日本語名（旭）でもある。[1]

Appleはこれらのチップの動作仕様に関する資料を公開していない。開発者たちはハードウェアを調査して仕組みを解明し、コンピューターの各部品を動作させるプログラムであるドライバーを作成している。作成されたコードは他のバージョンのLinuxでも利用できるよう、本流のLinuxプロジェクトへ送信される。[1]

Appleは所有者がこれらのMacで他のオペレーティングシステムを起動することを認めているため、脱獄（jailbreak）は不要である。同プロジェクトは、macOSからコードを流用しない限り、自らのソフトウェアの共有および利用は合法であるとしている。[1] 生成AIを用いて作成されたコードの提供は受け入れておらず、その理由として法的リスクと自由ソフトウェアの理念を挙げている。[11]

## Asahi Linuxが動作するMac

2026年12月28日時点で、Asahi LinuxはM1、M2、M3チップを搭載したMacにインストールできる。例外はM3 Ultraチップを搭載したMac Studioである。また、A18 Pro、M4、M5、M6チップを搭載したMacにはインストールできない。[3][4][5][6][7][8]

| チップ世代 | インストーラー | GPUアクセラレーション | スリープ | 出典 |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | 全モデル対応 | 対応 | 対応 | [3] |
| M2 (M2, Pro, Max, Ultra) | Mac Pro（開発中）を除き対応 | 対応 | 対応 | [4] |
| M3 (M3, Pro, Max) | iMac、MacBook Air、MacBook Proに対応 | M3は開発中、ProおよびMaxは未対応 | 対応 | [5] |
| M3 Ultra (Mac Studio) | 非対応 | 未対応 | 対応 | [5] |
| A18 Pro (MacBook Neo) | 非対応 | 未対応 | 未対応 | [6] |
| M4 (M4, Pro, Max) | 非対応 | 未対応 | 未対応 | [6] |
| M5 (M5, Pro, Max, Ultra) | 非対応 | 未対応 | 未対応 | [7] |
| M6 | 非対応 | 未対応 | 未対応 | [8] |

表中の**対応**（Supported）は、その機能がプロジェクト独自のLinuxカーネルまたは標準のカーネルで動作することを意味する。カーネルとはオペレーティングシステムの中核となるプログラムである。[3][4][5] M2 Ultraチップ搭載のMac Proについてはプロジェクト内のページによって記載が異なる。Fedora Asahi Remixのページでは対応機種として挙げられている一方、M2の一覧表ではインストーラーが開発中と記載されている。[2][4]

インストーラーは2026年9月6日からM3搭載Macに対応している。[9] 2026年12月27日のプロジェクト報告書では、同年のその他の変更点として以下が挙げられている。[10]

- チップ内蔵の映像用ハードウェアを通じた動画再生。
- MacBook Proの画面の120 Hz駆動。
- 光センサーの動作。
- 対応する大半のMacにおけるスピーカーとマイクの音質向上およびバッテリー駆動時間の延長。
- トラックパッドにおける手のひらの誤接触防止機能。
- M3搭載Macにおいて、Linux内で第2のオペレーティングシステムを動かす仮想マシンがハードウェアアクセラレーションを利用可能になったこと。

## Asahi Linuxのインストール方法

Asahi Linuxは、Fedora Projectと共同制作しているFedora Linux 45ベースの**Fedora Asahi Remix**を推奨している。標準のデスクトップ環境はKDE Plasma 6.8である。GNOME 51、最小構成版、およびサーバー版も提供されている。[2]

インストールするには、macOSのターミナルアプリを開き、以下のコマンドを実行して画面上の質問に従う。[2]

`curl https://alx.sh | sh`

インストール前に知っておくべき事項は以下の通りである。[16]

- macOSはMac上に残り、所有者が起動するシステムを選択する。プロジェクトはmacOSを消去しないよう助言している。
- インストーラーはmacOSのアップデート用に常に38 GBの空きディスク容量を残すため、Macにはそれを上回る空き容量が必要である。
- これらのMacではUSBドライブからLinuxを起動することはできない。
- 自動アンインストーラーは存在しない。Linuxを削除するには、ディスクのパーティションを手動で削除する。
- iPadおよびiPhoneでは動作しない。

対応するMacでは、画面、キーボード、トラックパッド、スピーカー、マイク、カメラ、Wi-Fi、Bluetooth、およびUSB-C経由のUSB 3.0が動作する。グラフィックスドライバーは、ゲームや3Dプログラムが使用する規格であるOpenGL 4.6、OpenGL ES 3.2、OpenCL 3.0、およびVulkan 1.4の公式テストに合格している。[2]

## Asahi Linuxでまだ動作しない機能

2026年12月28日時点で、対応するMacの一部の部品や機能はAsahi Linux上で動作しない。

- **USB-C経由のモニター**: 非対応。HDMIポートを備えたMacでは、そこからモニターを接続できる。[2]
- **ThunderboltおよびUSB4機器**: リリース版では非対応。開発者たちは実験段階のコードを保有している。[2][10]
- **Touch ID**: 指紋センサーは動作しない。[2]
- **ProMotionおよびHDR**: 画面が自動的にリフレッシュレートを変更する機能は使えず、ハイダイナミックレンジも利用できない。[2]
- **Mac Proのグラフィックスカード**: 非対応。[2]
- **M3搭載Macの3Dグラフィックス**: グラフィックスドライバーが未完成であるため、3Dプログラムやゲームの動作が遅い。[5][9]

## M4、M5、M6搭載MacにおけるLinux

Asahi LinuxはM4、M5、M6チップを搭載したMacにはインストールできない。[6][7][8] 2026年12月、開発者たちはM5搭載Mac向けの最初のコードを提出したが、これは起動画面に到達する段階にとどまっている。[10][12]

より新しいMac向けには、別の2つのプロジェクトがLinuxをリリースしている。Linux系ニュースサイトのPhoronixは2026年12月にその両方を報じた。[13][14]

| プロジェクト | 対応を表明しているチップ | 最新情報 | 出典 |
| --- | --- | --- | --- |
| Asahi Linux | M1、M2、M3 | 2026年12月27日の進捗報告 | [5][10] |
| Gravity Linux | M4、MacBook Neo (A18 Pro) | 2026年12月13日 | [13] |
| Aurora Silicon（ベータ版） | M1からM6、MacBook Neo | 2026年12月22日 | [14][15] |

Gravity Linuxは、すべてのM4搭載MacおよびMacBook Neoが良好に動作するはずだとしている。既知の問題としては、指紋センサー、一部のUSB機器、およびHDRが挙げられている。[13] Aurora Siliconは自らのリリースをテスト版を意味するベータ版と呼んでおり、チップごとに対応水準が異なる。Fedora、Ubuntu、Debian、Arch Linux、NixOS、およびOmarchyをベースとしたバージョンが用意されている。[14]

Phoronixによると、これら2つのプロジェクトはいずれも作業を高速化するためにAIを多用している。一方、Asahi Linuxは生成AIを用いて作成された貢献を受け入れていない。[11][15]

## よくある質問

### Asahi Linuxとは何ですか？

Asahi Linuxは、Apple独自設計のチップを搭載したMacでLinuxを動作させるためのボランティアプロジェクトです。2020年のM1搭載Macを最初の対象としてHector Martinが創設しました。すぐにインストールできるバージョンは、Fedora Projectと共同で制作されているFedora Asahi Remixです。 [1][2]

### どのMacでAsahi Linuxを動かせますか？

Asahi LinuxはM1、M2、M3チップを搭載したMac（MacBook Air、MacBook Pro、iMac、Mac mini、およびM1またはM2チップ搭載のMac Studio）にインストールできます。M3 Ultraチップ搭載のMac Studioは非対応です。M2搭載Mac Proについてはプロジェクト自身のページ間で記載が異なり、一方は対応と記し、もう一方はインストーラーがまだ開発中であるとしています。これは2026年12月28日時点の状況です。 [2][3][4][5]

### M4、M5、またはM6搭載のMacでLinuxを動かせますか？

2026年12月28日時点でM4、M5、M6搭載Macにインストールできないため、Asahi Linuxでは動かせません。別の2つのプロジェクトがそれらを対象としており、Gravity LinuxはM4搭載MacとMacBook Neoに対応し、Aurora Siliconベータ版はM1からM6を対象としています。Phoronixが2026年12月に両プロジェクトについて報じました。 [6][7][8][13][14][15]

### Asahi Linuxはどのようにインストールしますか？

M1、M2、またはM3チップを搭載したMacでmacOSのターミナルアプリを開き、curl https://alx.sh | sh を実行して画面上の質問に従います。macOSはMac上に残り、起動するシステムを選択できます。インストーラーはmacOSのアップデート用に38 GBの空き容量を残すため、Macにはそれ以上の空き容量が必要です。 [2][16]

### AppleはMacでのLinuxの使用を許可していますか？また、Asahi Linuxは合法ですか？

はい。Appleは脱獄（jailbreak）なしで所有者が他のオペレーティングシステムを起動できる機能をこれらのMacに組み込んでいます。Asahi Linuxプロジェクトは、macOSからコードを流用しない限り、自らのソフトウェアの共有と使用は合法であるとしています。 [1]

### Asahi Linuxでまだ動作しないものは何ですか？

2026年12月28日時点で、Asahi LinuxはUSB-C経由のモニター、ThunderboltおよびUSB4機器、Touch ID、ProMotion、HDR、ならびにMac Proのグラフィックスカードに対応していません。M3搭載Macでは、グラフィックスドライバーが未完成であるため3Dグラフィックスの動作が遅くなります。 [2][5][9]

## 引用できる文

- Asahi LinuxはHector Martinによって創設された、Apple独自設計のチップを搭載したMacでLinuxを動作させるボランティアプロジェクトである。 [1]
- 2026年12月28日時点で、Asahi LinuxはM3 Ultra搭載Mac Studioを除くM1、M2、M3チップ搭載Macにインストール可能であり、A18 Pro、M4、M5、M6チップ搭載Macにはインストールできない。 [3][4][5][6][7][8]
- Asahi Linuxは2026年9月6日から公式にM3搭載Macに対応しているが、それらにおける3Dグラフィックス機能は未完成である。 [5][9]
- プロジェクトが推奨するLinuxのバージョンであるFedora Asahi Remixは、Fedora Linux 45をベースとしている。 [2]
- Asahi LinuxのインストーラーはMac上にmacOSを残し、macOSのアップデート用に常に38 GBの空きディスク容量を残す。 [16]
- Asahi Linuxは生成AIを用いて作成された貢献を受け入れていない。 [11]
- Phoronixは2026年12月、Gravity LinuxがM4搭載Macに対応し、Aurora Siliconベータ版がM1からM6搭載Macを対象としていると報じた。 [13][14]

## 年表

- 2020: Appleが独自のM1チップを搭載した最初のMacを発売。Asahi Linuxの最初の開発対象となる。 [1]
- 2026-09-06: Asahi LinuxのインストーラーがM3搭載Macに公式対応する。 [9]
- 2026-12-13: Gravity LinuxがM4搭載MacおよびMacBook Neoへの対応を発表する。 [13]
- 2026-12-22: Aurora SiliconがM1からM6搭載Mac向けのベータ版をリリースする。 [14][15]
- 2026-12-27: Asahi LinuxがM5搭載Mac向けの最初のコードを含むLinux 7.4の進捗報告を公開する。 [10][12]

## 出典

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (閲覧 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (閲覧 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (閲覧 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (閲覧 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (閲覧 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (閲覧 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (閲覧 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (閲覧 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. 公開 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (閲覧 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. 公開 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (閲覧 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (閲覧 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. 公開 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (閲覧 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. 公開 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (閲覧 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. 公開 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (閲覧 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. 公開 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (閲覧 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (閲覧 2026-12-28; tier 3: official site)

## このページを引用する

Mimirwiki. "Asahi Linux." 版 1612c01b, 2026-12-28. https://mimirwiki.com/ja/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/ja/wiki/asahi-linux](https://mimirwiki.com/ja/wiki/asahi-linux)
