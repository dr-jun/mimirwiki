---
title: "Aurora Silicon"
subtitle: "M1〜M6搭載MacおよびMacBook Neo向けLinuxベータ版"
canonical_url: https://mimirwiki.com/ja/wiki/aurora-silicon
language: ja
page_class: entity
revision_sha256: 31e26b505d023aabab1e04cf968b4c279c3a27eb5c35a5e07eb669a9e1ed373b
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ja/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/ja/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/ja/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/ja/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/ja/wiki/aurora-silicon](https://mimirwiki.com/ja/wiki/aurora-silicon)

# Aurora Silicon

> Aurora Siliconは、2026年12月22日に公開されたオープンソースのベータ版ソフトウェアであり、大半のM1〜M6搭載MacおよびMacBook NeoにmacOSと並行してLinuxをインストールできる。macOS 27.2以降を必要とし、macOSを残したまま起動時に使用するシステムを選択できる。対応機能はMacのモデルによって異なるため、ユーザーは事前にプロジェクトのハードウェア検証ボードを確認する必要がある。

Aurora Siliconは、AppleのM1からM6チップを搭載したMacおよびMacBook Neoにおいて、macOSと並行してLinuxをインストールするオープンソースのプログラムである。Linuxとは、WindowsやmacOSと同様にコンピュータを動作させるオペレーティングシステム（OS）である。2026年12月22日にパブリックベータ版として公開され、macOSをそのまま残すため、ユーザーは起動するシステムを選択できる。

**別名:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## 主要な事実

- **リリース状況:** 2026年12月22日にパブリックベータ版を公開 (時点 2026-12-29) [1]
- **対象ハードウェア:** 大半のM1〜M6搭載MacおよびMacBook Neo（モデルにより異なる） (時点 2026-12-29) [1]
- **最小macOSバージョン:** macOS 27.2以降 (時点 2026-12-29) [1]
- **デュアルブート動作:** macOSを保持。電源ボタンの長押しでシステムを選択 (時点 2026-12-29) [9]
- **選択可能なLinux:** 6種のディストリビューション：Omarchy（主力）、Fedora、Arch ARM、Debian、NixOS、Ubuntuベース (時点 2026-12-29) [9]
- **第三者によるテスト:** Phoronix（2026年12月28日）がM6 Mac miniでのLinuxの速度をmacOS 27.3.1に匹敵すると評価 (時点 2026-12-29) [8]

## ファクトシート

- **名称:** Aurora Silicon [1]
- **種別:** Apple Silicon搭載Mac向けオープンソースLinuxインストーラーおよびプラットフォーム [1]
- **ベータ版公開日:** 2026年12月22日 [1]
- **対象チップ:** Apple M1〜M6搭載MacおよびMacBook Neo [1]
- **必須macOS:** macOS 27.2以降 [1]
- **主力ディストリビューション:** Omarchy（ほかFedora、Arch Linux ARM、Debian、NixOS、Ubuntuベース） [9]
- **デュアルブート:** 対応（macOSは削除されない） [9]
- **Windowsドライバープロジェクト:** Glass（開発中、未公開） [5]
- **ハードウェア検証ボード:** github.com/aurora-silicon/hardware-validation [3]
- **公式ウェブサイト:** aurorasilicon.org [1]

## Aurora Siliconの概要

Aurora Siliconは、Apple Silicon搭載MacにmacOSと並行してLinuxを導入するオープンソースプロジェクトである。[1][2] Linuxは、WindowsやmacOSと同様のコンピュータ用オペレーティングシステムである。[1] 2026年12月22日にベータ版が公開されたAurora Siliconは、Apple製チップ搭載Mac向けにLinuxを提供する他の2つのプロジェクトに続くものである。[7][9][11]

| プロジェクト | 対応として記載されているチップ | 状況（2026年12月時点） |
| --- | --- | --- |
| Asahi Linux | M1、M2、M3 | 公式インストーラーを提供中 |
| Gravity Linux | M4、MacBook Neo | 2026年12月13日にM4対応を発表 |
| Aurora Silicon | M1〜M6、MacBook Neo | 2026年12月22日にベータ版を公開 |

各プロジェクトは異なる範囲のApple製ハードウェアを対象としており、それぞれ独自の開発手法をとっている。[7][9][11]

## テスト済みのMac

Aurora Siliconは大半のM1〜M6搭載MacおよびMacBook Neoを対象としており、macOS 27.2以降を必要とする。[1][2] ハードウェアの対応状況はモデルによって大きく異なるため、同プロジェクトはリアルタイムの検証ボード（hardware validation board）を公開しており、2026年12月下旬には複数の技術系メディアがその内容を要約して報じた。[3][9][10]

| Macモデル | 検証状況 |
| --- | --- |
| MacBook Neo | 31機能が動作、3機能が一部動作 |
| M6 Mac mini | インストーラーのテスト済み |
| 13インチ M5 MacBook Air | インストーラーのテスト済み |
| 14インチ M6 MacBook Pro | 未テスト |
| M6 iMac | 未テスト（実験的） |

ユーザーはインストール前に、ハードウェア検証ボードで自身の正確なモデルを確認することが推奨されている。[3][10]

## インストールの仕組み

Aurora Siliconをインストールするには、macOS 27.2以降にアップデートし、Macのバックアップを取った上で、`aurorasilicon.org`からダウンロードしたインストーラーを開く。[1][4][9][10] macOSはインストールされたまま残り、ユーザーはコンピュータの電源を入れる際に電源ボタンを長押しすることで、macOSとLinuxのどちらかを選択する。[9] 既存のAsahi Linuxユーザーは、再インストールすることなく単一のコマンドで切り替えが可能である。[1][10]

インストーラーでは、同一のカーネルを共有する6つのLinuxディストリビューションが提供されている。[1][9]

- Omarchy（主力オプション）
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Ubuntuベースのエディション

## 発表された機能と第三者によるテスト

ベータ版の発表において、同プロジェクトはMacのモデルによって異なるいくつかの対応機能を挙げている。[1][9][10]

- カスタムのVulkan 1.4およびOpenGL 4.6グラフィックスドライバー
- SteamおよびWindows向けゲームのサポート
- 120HzディスプレイおよびHDR
- Touch ID、Thunderbolt、およびハードウェアビデオデコード

挙げられたすべての機能は同プロジェクト自身のベータ版発表に基づくものであり、Macのモデルに依存する。[1][10] `Glass`と呼ばれるAurora Siliconの別個のドライバープロジェクトは、Apple Silicon搭載MacでWindowsを直接起動することを目指しているが、まだ公開されていない。[5][9]

公開直後から、独立系メディアによるテストが開始された。[8] 2026年12月28日、Phoronixは16GBのメモリを搭載した12コアM6 Mac mini上で、Aurora SiliconとmacOS 27.3.1を比較した。[8] 同メディアはLinuxのパフォーマンスを非常に競争力があると評価した。[8] これとは別に、プロジェクトの開発者の1人は、画面を暗くした16インチ M4 Max MacBook Proを用いた単一デバイスのテストにおいて、アイドル時のバッテリー駆動時間が最大2.8倍長くなったと報告している。[6]

## ベータ版の制限とAI開発ポリシー

Aurora Siliconはベータ版リリースであるため、開発陣はバグが発生することや、少数のMacでLinuxが起動しない可能性があることを警告している。[1] またgHacksは、ノートパソコンの画面を閉じる前に開いているファイルを保存するよう助言している点に言及した。[10]

Aurora Siliconの開発陣は、人間が方向付け、レビュー、出力のテストを行いつつ、AIコーディングツールを多用していると述べている。[10] AI支援によるコードに関して両プロジェクトは異なるポリシーを維持しているため、Aurora Siliconのプロジェクト規約では、Asahi Linuxへバグ報告やコード提供を行うことを禁止している。[10]

## よくある質問

### どのMacでAurora Siliconを実行できますか？

Aurora Siliconは、macOS 27.2以降を実行する大半のApple M1〜M6搭載MacおよびMacBook Neoを対象としています。機能の対応状況は機種によって異なるため、ユーザーはプロジェクトのハードウェア検証ボードで自身のモデルを確認する必要があります。 [1][2][3]

### Aurora SiliconとAsahi Linuxの違いは何ですか？

Asahi LinuxがM1、M2、M3搭載Mac向けの公式インストーラーを提供しているのに対し、Aurora SiliconはM1〜M6搭載MacおよびMacBook Neoを対象としたベータ版を提供しています。また、両プロジェクトはAI支援によるコードに関して異なるポリシーを持っています。 [7][9][10]

### Aurora Siliconはどのようにインストールしますか？

macOSをバージョン27.2以降にアップデートし、ファイルをバックアップした上で、aurorasilicon.orgから入手したインストーラーを実行します。既存のAsahi Linuxユーザーは、再インストールせずに単一のコマンドで切り替えることができます。 [1][4][9][10]

### Aurora SiliconはmacOSを削除しますか？

いいえ。Aurora Siliconはデュアルブート構成でmacOSと並行してLinuxをインストールするため、起動時に電源ボタンを長押しして読み込むオペレーティングシステムを選択できます。 [1][9]

### Aurora SiliconでWindows向けゲームやWindows自体は動作しますか？

同プロジェクトによると、Macのモデルによっては、Rosetta向けに構築されたCPU機能を使用してLinux上でSteamやWindows向けゲームを実行できます。同プロジェクトのGlassドライバーを通じてWindows自体を起動する機能はまだ開発中であり、公開されていません。 [1][5][9]

### Aurora Siliconをメインシステムとして安全に使用できますか？

Aurora Siliconはベータ版リリースであり、バグや、まれにMacでLinuxが起動しないケースなどの既知のリスクがあります。同プロジェクトは事前のバックアップを推奨しており、gHacksはノートパソコンの画面を閉じる前に作業内容を保存するよう助言しています。 [1][10]

## 引用できる文

- Aurora Siliconは2026年12月22日にパブリックベータ版として公開され、macOS 27.2以降を搭載した大半のApple M1〜M6 MacおよびMacBook Neoを対象としている。 [1][2]
- Aurora SiliconはmacOSを削除せずにmacOSと並行してLinuxをインストールし、ユーザーは起動時に電源ボタンを長押ししてオペレーティングシステムを選択する。 [1][9]
- インストーラーはOmarchy、Fedora、Arch Linux ARM、Debian、NixOS、Ubuntuベースのエディションの6つのディストリビューションを提供しており、Asahi Linuxユーザーは1つのコマンドで切り替えることができる。 [1][9][10]
- 報道で要約された同プロジェクトの検証ボードによると、MacBook Neoでは31の機能が動作し、3つの機能が一部動作する一方、14インチ M6 MacBook ProとM6 iMacは未テストのままである。 [3][9][10]
- 2026年12月28日、Phoronixは16GBのRAMを搭載した12コアM6 Mac miniでAurora SiliconをmacOS 27.3.1と比較テストし、Linuxのパフォーマンスを非常に競争力があると評価した。 [8]
- プロジェクトの開発者の1人は、画面を暗くした1台の16インチ M4 Max MacBook Proにおいて、アイドル時のバッテリー駆動時間が最大2.8倍長くなったと計測した。 [6]
- Apple Silicon搭載MacでWindowsを直接起動するためのAurora SiliconのGlassドライバーはまだ開発中であり、AIポリシーの違いから、プロジェクト規約によりAsahi Linuxへのバグ報告やコードの送信は禁じられている。 [5][9][10]

## 年表

- 2026-12-13: 別プロジェクトのGravity Linuxが、M4搭載MacおよびMacBook Neoへの対応を発表。 [11]
- 2026-12-22: Aurora Siliconが、M1〜M6搭載MacおよびMacBook Neo向けのパブリックベータ版を公開。 [1][2][7]
- 2026-12-28: Phoronixが、Aurora SiliconとmacOS 27.3.1を比較したM6 Mac miniの第三者レビューを公開。 [8]

## 出典

1. The Aurora Beta is here. Aurora Silicon. 公開 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (閲覧 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. 公開 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (閲覧 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (閲覧 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (閲覧 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (閲覧 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). 公開 2026-12. https://axxzywastaken.github.io/aurora-feed/ (閲覧 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. 公開 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (閲覧 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. 公開 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (閲覧 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. 公開 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (閲覧 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. 公開 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (閲覧 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. 公開 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (閲覧 2026-12-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Aurora Silicon." 版 31e26b50, 2026-12-29. https://mimirwiki.com/ja/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/ja/wiki/aurora-silicon](https://mimirwiki.com/ja/wiki/aurora-silicon)
