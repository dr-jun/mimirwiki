---
title: "キオクシアの自己再生SSD（宇宙向け研究開発）"
subtitle: "商用SSDを地球低軌道で動作させるためのファームウェアと熱利用に関するJAXA助成研究"
canonical_url: https://mimirwiki.com/ja/wiki/kioxia-leo-ssd
language: ja
page_class: entity
revision_sha256: 61453e0d73a2fcc7f5a8a64720ecfb55a4519b562813c9497e472d24e6bd7990
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
alternates:
  md: https://mimirwiki.com/ja/wiki/kioxia-leo-ssd.md
  txt: https://mimirwiki.com/ja/wiki/kioxia-leo-ssd.txt
  json: https://mimirwiki.com/ja/wiki/kioxia-leo-ssd.json
  jsonld: https://mimirwiki.com/ja/wiki/kioxia-leo-ssd.jsonld
translations:
  en: https://mimirwiki.com/wiki/kioxia-leo-ssd
  ko: https://mimirwiki.com/ko/wiki/kioxia-leo-ssd
  zh: https://mimirwiki.com/zh/wiki/kioxia-leo-ssd
  es: https://mimirwiki.com/es/wiki/kioxia-leo-ssd
  de: https://mimirwiki.com/de/wiki/kioxia-leo-ssd
  fr: https://mimirwiki.com/fr/wiki/kioxia-leo-ssd
  pt: https://mimirwiki.com/pt/wiki/kioxia-leo-ssd
  ru: https://mimirwiki.com/ru/wiki/kioxia-leo-ssd
  it: https://mimirwiki.com/it/wiki/kioxia-leo-ssd
  hi: https://mimirwiki.com/hi/wiki/kioxia-leo-ssd
  ar: https://mimirwiki.com/ar/wiki/kioxia-leo-ssd
---

> Canonical page: [https://mimirwiki.com/ja/wiki/kioxia-leo-ssd](https://mimirwiki.com/ja/wiki/kioxia-leo-ssd)

# キオクシアの自己再生SSD（宇宙向け研究開発）

> キオクシアの自己再生SSDは、JAXAの宇宙戦略基金の支援を受け、一般的な商用SSDを地球低軌道で利用可能にするための研究プロジェクトである。キオクシアは、宇宙線によるデータエラー、高温と低温の繰り返しの変動、および繰り返しの書き込みによる劣化という3つの課題に対応するファームウェアを開発している。最後の劣化課題については、同社の図解で85〜150°Cと示されている高温期を利用して、劣化したフラッシュメモリを回復させる計画である。地上の実験室での試験ではその効果が確認されている。2026年12月27日時点で軌道上での試験は報告されておらず、市販製品もない。

キオクシアの自己再生SSDは、日本のメモリメーカーであるキオクシア（Kioxia）が、一般的な商用ソリッドステートドライブ（SSD）を地球低軌道で動作させ、高温期を利用して劣化したフラッシュメモリを回復させるファームウェアを開発する研究プロジェクトである。正式名称は「宇宙線および温度変化対策・熱を利用した自己再生SSDの研究開発」（英語名：Research and Development of a Self-Recovering SSD Using Thermal Effects to Address Cosmic Rays and Temperature Fluctuations）である。宇宙航空研究開発機構（JAXA）が2026年3月に宇宙戦略基金の対象として採択し、キオクシアは2026年12月21日に助成金の交付決定と研究開発の開始を発表した。2026年12月27日時点で市販されている製品はなく、キオクシアは助成金額、終了日、および軌道上実証の日程を公表していない。

**別名:** キオクシアの自己再生SSD, キオクシアの自己修復SSD, 自己再生SSD

## 主要な事実

- **ステータス:** 研究プロジェクト、市販製品なし (時点 2026-12-27) [1]
- **JAXAによる採択:** 2026-03-13（宇宙戦略基金、SX-ARK公募） [3]
- **交付決定および研究開発開始の発表:** 2026-12-21 [1]
- **キオクシアの図解における再生温度:** 85〜150°C [1]
- **連携企業:** アクセルスペースおよびSpace BD [1]

## ファクトシート

- **英語正式名称:** Research and Development of a Self-Recovering SSD Using Thermal Effects to Address Cosmic Rays and Temperature Fluctuations [1]
- **日本語正式名称:** 宇宙線および温度変化対策・熱を利用した自己再生SSDの研究開発 [2]
- **代表機関:** キオクシア株式会社（Kioxia Corporation） [1]
- **プロジェクトリーダー:** 人見 達郎（Tatsuro Hitomi） [2]
- **助成プログラム:** JAXA宇宙戦略基金 第2期 SX-ARK（「熱・デバイス」領域） [2]
- **採択結果の公表:** 2026-03-13 [3]
- **当該公募での採択件数:** 31件（うち「熱・デバイス」領域は13件） [2]
- **交付決定の発表:** 2026-12-21 [1]
- **1件あたりの助成上限額（公募要領）:** 2億円（特認の場合は5億円） [4]
- **連携企業:** 株式会社アクセルスペース（Axelspace Corporation）、Space BD株式会社（Space BD Inc.） [1]
- **市販製品:** なし (時点 2026-12-27) [1]

## キオクシアのプロジェクトにおける熱による劣化フラッシュメモリの回復原理

フラッシュメモリは、書き込みや消去のたびに高電圧でメモリセルに電荷を出し入れするため劣化する[13]。このサイクルを繰り返すと、セル周囲の薄い絶縁膜に欠陥が生じ、データを確実に保持する能力が低下する[7]。メモリを加熱する**回復アニール**（recovery annealing）と呼ばれる処理を行うことで、その損傷の大部分を元に戻すことができる。キオクシアの研究者らによる2024年の論文では、欠陥が電荷を持たなくなる中立付近の電圧レベルにセルを保った状態で加熱すると、最も高い効果が得られることが判明した[7]。

2026年12月21日のキオクシアの発表本文には具体的な温度の記載はないが、添付された図解には、軌道上の温度が約-150°Cまで低下する様子と、一定間隔で繰り返される**85〜150°C**の回復アニール温度帯が示されている[1]。キオクシアは当初、地上で劣化したSSDを再利用し、新規製造に伴う二酸化炭素排出量を削減する手段としてこの処理を研究していた[8]。宇宙空間においては、部品の交換が困難であることがその採用理由となっている[2]。

Tom's Hardwareは2026年12月23日に2つの未解決の疑問を提起した。実験室での回復処理には数時間を要したのに対し、地球低軌道の人工衛星は約90分で地球を1周するため、高温となる時間が処理に必要な時間より短くなる可能性がある。また、高温下では保存されているデータのリーク（消失）も速まるため、ファームウェアでデータを保護する必要が生じるとみられる[9]。

## JAXAの助成とキオクシアのプロジェクトにおける3つのファームウェア開発目標

キオクシアは2026年12月21日、JAXAが運営する宇宙戦略基金の助成金交付が決定し、研究開発を開始したと発表した[1]。JAXAは同基金の第2期における「SX-ARK」と題した公募のもと、2026年3月13日に採択結果を公表していた[3]。この公募では31件が採択され、キオクシアの案件を含む「熱・デバイス」領域で13件、「動作・制御」領域で18件が選ばれた。キオクシアの人見達郎がプロジェクトリーダーを務める[2]。

公募要領では、1件あたりの助成上限額を2億円（特認の場合は5億円）と定めており、大企業であっても費用の全額を支援対象とすることが認められている[4]。JAXAは支援開始から約2年後に各プロジェクトのステージゲート評価を実施する。その後、原則として1年間、軌道上実証を計画している場合は最大2年間、プロジェクトを延長することができる[4]。キオクシアは自社の助成金額、終了日、および軌道上実証の日程を公表していない[1]。

本プロジェクトは、宇宙用の新たなハードウェアを開発することなく、地球観測衛星、軌道上データセンター、および国際宇宙ステーション（ISS）の後継プラットフォームで商用SSDを利用することを目指している[1][12]。JAXAの概要資料によれば、商用SSDは宇宙線や温度変化に対する耐性が十分に評価されていないため、宇宙での利用はまだ一般的ではないという[2]。ファームウェアの開発は以下の3つの課題を対象としている。

| 課題 | 地球低軌道で重要となる理由 | キオクシアの先行研究 |
| --- | --- | --- |
| 宇宙線によるエラー | 宇宙線によってデータが破損したり、ドライブが故障したりする可能性がある[2][9] | そのような故障後にドライブを復旧させる基本技術（本プロジェクトで概念実証へと発展させる）[2] |
| 繰り返しの温度変動 | 軌道上では高温期と低温期が交互に訪れる[1] | ヒーターや冷却装置を不要にすることを目指した、-200°Cから+200°CまでのNANDフラッシュメモリの試験[2] |
| 繰り返しの書き込みによる劣化 | 宇宙では部品の交換が困難である[2] | 85°C以上で確認された経年劣化からの回復現象[2] |

日本の宇宙企業2社が用途、仕様、および地上試験について助言を行う。2008年設立の小型衛星企業であるアクセルスペースと、2017年設立のSpace BDである[1][5][6]。

## キオクシアによる熱回復の先行試験

キオクシアの研究者らは、宇宙プロジェクトに先立ち、最初はメモリチップ単体で、後にSSD全体で地上の熱回復試験を実施していた[7][8][13]。

| 時期 | 温度および時間 | 報告された結果 |
| --- | --- | --- |
| 2023年6月（VLSIシンポジウム） | 200°C、3時間 | 極低温で動作させた1セルあたり7ビットを記憶するフラッシュメモリが完全に回復し、処理の繰り返しも可能であった[13] |
| 2024年5月（IEEE International Memory Workshop） | 200°Cで3時間、または150°Cで7時間 | 10,000回の書き込み・消去サイクルによる劣化が回復し、10,000回のサイクルと加熱を少なくとも5回繰り返した後も処理が有効であった[7] |
| 2024年7月（キオクシアの記事） | 約150°C | コントローラーを含むSSD全体での回復が確認された[8] |
| 2025年8月（Tom's Hardwareによる報道） | 150°C、8時間 | 100台の完成品SSDが、故障や顕著な速度低下なしに16回の回復サイクルを完了した[9] |

これら4件はすべて地上の実験室で得られた結果である[7][8][9][13]。

## すでに宇宙で使用されているキオクシア製SSDと宇宙専用設計のSSD

キオクシアの商用SSDにはすでに宇宙飛行の実績がある。2024年1月31日、同社は更新された「HPE Spaceborne Computer-2」に搭載され、国際宇宙ステーションへ向かっているドライブの内訳を発表した。1,024 GBのNVMe SSDが8台、960 GBのSAS SSDが4台、30.72 TBのSAS SSDが4台で、合計容量は130 TBを超える[10]。Tom's Hardwareは、これら16台のドライブはいずれも宇宙用に改造されていなかったと指摘している[9]。

他方で、宇宙専用のドライブを製造している企業もある。台湾のファイソン（Phison）は2026年11月に**Pascari Space**と呼ばれる製品ラインを発表し、2027年前半に打ち上げ予定の軌道上データセンターノードに同製品が488 TB搭載されると述べた[11]。両社の取り組みは異なる段階にある。キオクシアが商用SSD向けのファームウェア研究を開始した段階であるのに対し、ファイソンは宇宙向けに製造された製品を発表している[1][11]。

## よくある質問

### キオクシアの自己再生SSDとは何ですか？

一般的な商用SSDを地球低軌道で利用可能にするための研究プロジェクトです。キオクシアは、宇宙線によるエラーや温度変動に対処し、高温期を利用して劣化したフラッシュメモリを回復させるファームウェアを開発しています。JAXAの宇宙戦略基金がこのプロジェクトを支援しています。 [1][2]

### なぜ熱によってSSDが回復するのですか？

データの書き込みと消去を何度も繰り返すことでフラッシュメモリ内部に蓄積する損傷の大部分を、熱が元に戻すためです。2024年の論文でキオクシアの研究者らは、200°Cで3時間、または150°Cで7時間の加熱により、10,000回の書き込み・消去サイクルによる劣化が回復したと報告しています。 [7]

### キオクシアの自己再生SSDは購入できますか？

いいえ。2026年12月27日時点では研究プロジェクトであり、キオクシアは製品、価格、発売日をいずれも発表していません。 [1]

### 誰がプロジェクトに資金を提供し、いつ採択されたのですか？

JAXAが宇宙戦略基金を通じて資金を提供しています。採択結果は2026年3月13日に公表され、キオクシアは2026年12月21日に助成金の交付決定と研究開発の開始を発表しました。助成金額は公表されていません。 [1][3]

### 自己再生機能は宇宙空間で動作することが実証されていますか？

2026年12月27日時点で、宇宙での実証結果は公表されていません。公表されている結果は地上の実験室での試験によるものであり、Tom's Hardwareは軌道上での高温期が地上試験で用いられた数時間という時間より短くなる可能性があると指摘しています。 [7][8][9]

### 宇宙向けに製造されたストレージとはどう違うのですか？

キオクシアはすでに市販されているSSDを用い、ファームウェアによって宇宙環境に適応させることを目指しています。一方、2026年11月に発表されたファイソンのPascari Spaceは、最初から宇宙向けに設計された製品ラインです。 [1][11]

## 引用できる文

- キオクシアの自己再生SSDは商用SSDを地球低軌道で利用可能にするための研究プロジェクトであり、2026年12月27日時点で市販されている製品はない。 [1]
- JAXAは2026年3月13日、宇宙戦略基金のSX-ARK公募のもとでキオクシアの自己再生SSDプロジェクトの採択を公表した。 [2][3]
- キオクシアは2026年12月21日、自己再生SSDプロジェクトの助成金交付が決定し、研究開発を開始したと発表した。 [1]
- JAXAのSX-ARK公募では、1件あたりの助成上限額が2億円（特認の場合は5億円）と定められている。 [4]
- 2026年12月21日のキオクシアの発表資料にある図解には、85〜150°Cでの回復アニールが示されている。 [1]
- キオクシアの研究者らは2024年5月、200°Cで3時間または150°Cで7時間の加熱により、3次元フラッシュメモリにおける10,000回の書き込み・消去サイクルによる劣化が回復したと報告した。 [7]
- キオクシアは2024年7月、コントローラーを含むSSD全体で約150°Cでの回復を確認したと発表した。 [8]
- 日本の宇宙企業であるアクセルスペースとSpace BDの2社が、キオクシアの自己再生SSDプロジェクトに助言を行っている。 [1]

## 年表

- 2023-06: キオクシアがVLSIシンポジウムにて、200°C・3時間の加熱による3次元フラッシュメモリの回復を発表。 [13]
- 2024-01-31: 合計130 TBを超えるキオクシアの商用SSD 16台が、HPE Spaceborne Computer-2に搭載されて国際宇宙ステーションへ打ち上げられる。 [10][9]
- 2024-05: キオクシアの研究者らがIEEE International Memory Workshopにて、10,000回の書き込み・消去サイクル後の回復を報告。 [7]
- 2024-07: キオクシアがSSD全体で約150°Cでの回復を確認したと発表。 [8]
- 2025-09-12: JAXAが宇宙戦略基金のSX-ARK公募を開始。 [3]
- 2026-03-13: JAXAがキオクシアの案件を含むSX-ARK公募の採択プロジェクト31件を公表。 [3][2]
- 2026-12-21: キオクシアがアクセルスペースおよびSpace BDを連携企業として、助成金の交付決定と研究開発の開始を発表。 [1][6]

## 出典

1. Kioxia Awarded Funding under Space Strategy Fund Program and Begins Work on "Research and Development of a Self-Recovering SSD Using Thermal Effects to Address Cosmic Rays and Temperature Fluctuations" | KIOXIA - Japan (English). Kioxia Corporation. 公開 2026-12-21. https://www.kioxia.com/en-jp/about/news/2026/20261221-1.html (閲覧 2026-12-27; tier 3: official site)
2. 採択結果（ＳＸ中核領域発展研究「ＳＸ－ＡＲＫ」）. JAXA Space Strategy Fund. 公開 2026-03-13. https://fund.jaxa.jp/content/uploads/kekka2_18.pdf (閲覧 2026-12-27; tier 2: academic or news)
3. ＳＸ中核領域発展研究「ＳＸ－ＡＲＫ」 | 宇宙戦略基金. JAXA Space Strategy Fund. 公開 2026-03-13. https://fund.jaxa.jp/techlist/theme2_18/ (閲覧 2026-12-27; tier 2: academic or news)
4. 宇宙戦略基金事業 公募要領 技術開発テーマ ～ＳＸ中核領域発展研究「ＳＸ－ＡＲＫ」～. JAXA Space Strategy Fund. 公開 2025-09-12. https://fund.jaxa.jp/content/uploads/koboyoryo_2_18.pdf (閲覧 2026-12-27; tier 2: academic or news)
5. キオクシアを代表機関とする宇宙戦略基金事業の採択テーマ「宇宙線および温度変化対策・熱を利用した自己再生SSDの研究開発」へ協力機関として参画 | Axelspace. Axelspace Corporation. 公開 2026-12-24. https://www.axelspace.com/ja/news/spacestrategyfund_kioxia/ (閲覧 2026-12-27; tier 3: official site)
6. 宇宙戦略基金事業においてキオクシアを代表機関とする宇宙線および温度変化対策・熱を利用した自己再生SSDの研究開発に協力機関として参画 | NEWS | Space BD株式会社. Space BD Inc.. 公開 2026-12-21. https://www.space-bd.com/ja/news/news20261221-001.html (閲覧 2026-12-27; tier 3: official site)
7. Overcome the End of Life of 3D Flash Memory by Recovery Annealing, Aiming for Carbon Neutrality in Semiconductor Manufacturing. IEEE Xplore (2024 IEEE IMW). 公開 2024-05-24. https://ieeexplore.ieee.org/document/10536962/ (閲覧 2026-12-27; tier 2: academic or news)
8. Contributing to the Solution of Environmental Issues in the Data Society through the Sustainable Reuse of SSDs | KIOXIA - Japan (English). Kioxia Corporation. 公開 2024-07. https://www.kioxia.com/en-jp/insights/sustainable-ssd-202407.html (閲覧 2026-12-27; tier 3: official site)
9. Kioxia is teaching off-the-shelf SSDs to self-heal at up to 150°C in orbit - Japan-backed project targets orbiting data centers and cosmic ray resilience | Tom's Hardware. Tom's Hardware. 公開 2026-12-23. https://www.tomshardware.com/pc-components/ssds/kioxia-is-teaching-off-the-shelf-ssds-to-self-heal-at-up-to-150-c-in-orbit-japan-backed-project-targets-orbiting-data-centers-and-cosmic-ray-resilience (閲覧 2026-12-27; tier 2: academic or news)
10. Kioxia Joins Hewlett Packard Enterprise Servers on Space Launch Destined for the International Space Station | KIOXIA - Japan (English). Kioxia Corporation. 公開 2024-01-31. https://www.kioxia.com/en-jp/business/news/2024/20240131-1.html (閲覧 2026-12-27; tier 3: official site)
11. Phison Launches Purpose-Built Storage Solutions for New Space Economy :: I-Connect007. I-Connect007 (Business Wire). 公開 2026-11-18. https://iconnect007.com/article/152444/phison-launches-purposebuilt-storage-solutions-for-new-space-economy/152441/milaero (閲覧 2026-12-27; tier 2: academic or news)
12. Kioxia Explores Self-Recovering SSD Technology for Space .... eeNews Europe. 公開 2026-12-23. https://www.eenewseurope.com/en/kioxia-self-recovering-ssd-space/ (閲覧 2026-12-27; tier 2: academic or news)
13. Demonstration of Recovery Annealing on 7-bits per Cell 3D Flash Memory at Cryogenic Operation for Bit Cost Scalability and Sustainability | KIOXIA - Japan (English). Kioxia Corporation. 公開 2023-07-19. https://www.kioxia.com/en-jp/rd/technology/topics/topics-49.html (閲覧 2026-12-27; tier 3: official site)

## このページを引用する

Mimirwiki. "キオクシアの自己再生SSD（宇宙向け研究開発）." 版 61453e0d, 2026-12-27. https://mimirwiki.com/ja/wiki/kioxia-leo-ssd
---

Canonical page: [https://mimirwiki.com/ja/wiki/kioxia-leo-ssd](https://mimirwiki.com/ja/wiki/kioxia-leo-ssd)
