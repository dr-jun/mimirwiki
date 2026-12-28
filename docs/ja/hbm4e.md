---
title: "HBM4E"
subtitle: "AIプロセッサ向け第7世代高帯域幅メモリ"
canonical_url: https://mimirwiki.com/ja/wiki/hbm4e
language: ja
page_class: concept
revision_sha256: 025af748d5631129646fc843396651641ab5f72b03effbe9aafe4177bd858ec2
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/ja/wiki/hbm4e.md
  txt: https://mimirwiki.com/ja/wiki/hbm4e.txt
  json: https://mimirwiki.com/ja/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/ja/wiki/hbm4e.jsonld
translations:
  en: https://mimirwiki.com/wiki/hbm4e
  ko: https://mimirwiki.com/ko/wiki/hbm4e
  zh: https://mimirwiki.com/zh/wiki/hbm4e
  es: https://mimirwiki.com/es/wiki/hbm4e
  de: https://mimirwiki.com/de/wiki/hbm4e
  fr: https://mimirwiki.com/fr/wiki/hbm4e
  pt: https://mimirwiki.com/pt/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  it: https://mimirwiki.com/it/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/ja/wiki/hbm4e](https://mimirwiki.com/ja/wiki/hbm4e)

# HBM4E

> HBM4EはAIプロセッサ向けの第7世代高帯域幅メモリである。メモリ技術企業のRambusによると、その速度はピンあたり16 Gbps、スタックあたり約4.1 TB/sであり、HBM4の標準速度の2倍に相当する。サムスン電子は2026年5月29日に最初のサンプルを出荷した。SK hynixは2026年12月27日、8段積層（32 GB）版の量産を開始したと発表した。

HBM4Eは、第7世代の高帯域幅メモリ（HBM）である。HBMはDRAMチップを垂直に積層してAIプロセッサのすぐ隣に配置するメモリの一種であり、HBM4Eは前世代のHBM4よりも高速にプロセッサへデータを供給する。各スタックの最下部には、メモリとプロセッサ間のデータ通信を制御するベースダイ（base die）と呼ばれるチップが配置されている。SK hynix、サムスン電子（Samsung Electronics）、およびMicronが、2027年以降の登場が見込まれるAIプロセッサ向けにHBM4Eの開発または製造を進めている。

**別名:** High Bandwidth Memory 4E, 第7世代HBM

## 主要な事実

- **速度（Rambusによる比較）:** ピンあたり16 Gbps、スタックあたり4,096 GB/s [7]
- **最初のサンプル出荷:** サムスン電子、12段積層 48 GB、2026年5月29日 (時点 2026-05-29) [5]
- **SK hynixのサンプル出荷:** 12段積層 48 GB、2026年6月18日 (時点 2026-06-18) [2]
- **SK hynixの量産開始:** 8段積層 32 GB、2026年12月27日発表 (時点 2026-12-27) [1]
- **前世代の規格:** HBM4、JEDEC規格 JESD270-4A（2025年12月） [6]

## ファクトシート

- **世代:** 第7世代HBM（HBM4の後継） [11]
- **メモリ種別:** ベースダイ上に積層されたDRAMチップ [1]
- **インターフェース幅:** 2,048ビット（HBM4と同一） [7]
- **速度（Rambusによる比較）:** ピンあたり16 Gbps、スタックあたり4,096 GB/s [7]
- **発表済みの容量:** 8段積層 32 GB、12段積層 48 GB、16段積層 64 GB（計画） [5]
- **前世代の規格:** JEDEC JESD270-4A バージョン1.1（2025年12月） [6]
- **主要メーカー:** SK hynix、サムスン電子、Micron [9]
- **最新の動向:** SK hynixが8段積層 32 GB版の量産を開始（2026-12-27） (時点 2026-12-27) [1]

## HBM4Eの仕組みとAIチップで採用される理由

HBM4Eは、従来の高帯域幅メモリと同様にDRAMチップを垂直に積み重ね、そのスタックをプロセッサのすぐ隣に配置する。[6][7] 両者は2,048本のデータ線からなる非常に広い経路で接続されており、一度に大量のデータを移動させることができる。[7] AI処理においてメモリ帯域幅が大きなボトルネックとなっているため、AIプロセッサにはこの構造が不可欠である。[7]

スタックの最下部にあるベースダイは、積層されたDRAMチップと外部システム間のデータ移動を制御する。[1] チップ間の隙間は回路を保護するために充填される。SK hynixはこの手法をAdvanced MR-MUFと呼んでおり、チップ間に液状の保護材を注入して硬化させる方式をとっている。[1]

## HBM3EおよびHBM4との比較

メモリコントローラ設計を販売するRambusによると、HBM4はHBM3Eのインターフェース幅を2倍に拡大し、HBM4EはHBM4のピンあたりの標準速度をさらに2倍に引き上げている。[7] 業界団体のJEDECが発行したHBM4規格はJESD270-4A（バージョン1.1、2025年12月）である。[6]

| 世代 | ピンあたりの速度 | インターフェース幅 | スタックあたりの帯域幅 |
| --- | --- | --- | --- |
| HBM3E | 9.6 Gbps [7] | 1,024ビット [7] | 1,229 GB/s [7] |
| HBM4 | 8.0 Gbps [7] | 2,048ビット [7] | 2,048 GB/s [7] |
| HBM4E | 16.0 Gbps [7] | 2,048ビット [7] | 4,096 GB/s [7] |

Gbpsはギガビット毎秒（gigabits per second）を意味する。実際の製品はこれらの基準速度とは異なる場合がある。例えばサムスン電子は、テストにおいて自社のHBM4が11.7 Gbpsに達したと報告している。[5]

## SK hynix、サムスン電子、MicronにおけるHBM4Eの開発動向

2026年12月時点で、SK hynix、サムスン電子、およびMicronがHBM4Eの製品または計画を発表している。[1][5][9]

| 企業 | 積層数と容量 | 速度（各社発表） | ベースダイ | 状況 |
| --- | --- | --- | --- | --- |
| [SK hynix](https://mimirwiki.com/ja/wiki/sk-hynix) | 8段積層 32 GBおよび12段積層 48 GB [1] | ピンあたり16 Gbps超（8段積層） [1] | 12 nmプロセス [1] | 2026年6月に12段積層のサンプル出荷。8段積層は量産開始（2026年12月27日発表） [1][2] |
| [サムスン電子](https://mimirwiki.com/ja/wiki/samsung-foundry) | 12段積層 48 GB。8段積層 32 GBおよび16段積層 64 GBを計画 [5] | ピンあたり14 Gbps、最大16 Gbps。スタックあたり最大3.6 TB/s [5] | 4 nmプロセス（Samsung Foundry製造） [5] | 2026年5月に12段積層のサンプル出荷。2027年上半期（SamMobileの報道では3月の可能性あり）に量産計画 [5][8] |
| [Micron Technology](https://mimirwiki.com/ja/wiki/micron-technology) | 未発表 | 未発表 | カスタム版をTSMCが製造予定 [10] | 2027年に量産計画 [9] |

SK hynixとサムスン電子はいずれも、1cとして知られる第6世代10 nmクラスのプロセスでDRAMチップを製造している。[1][5] サムスン電子によると、同社の12段積層HBM4EはHBM4と比較してエネルギー効率が16%向上し、熱抵抗も14%以上改善されている。[5]

## SK hynixによる8段積層HBM4Eの量産発表

SK hynixは2026年12月27日、HBM4Eの開発を完了し、8段積層版の量産を開始したと発表した。各スタックには32ギガビットのDRAMチップが8枚収められており、合計容量は32 GBとなる。[1] 聯合ニュース（Yonhap News Agency）は、8段積層HBM4Eを量産したのは同社が業界初であると報じた。[11] SK hynixによると、同製品はピンあたり16 Gbps超で動作し、HBM4よりも電力効率が20%以上優れているという。この数値は2つのメモリ製品同士を直接比較したものである。[1]

SK hynixは2026年6月に12段積層（48 GB）版のサンプルを出荷していた。[2] 同社が8段積層版を先に量産対象として選んだ理由は、顧客がより多くのAIアクセラレータを製造する中でHBMスタックの数を必要としており、需要が8段積層（32 GB）のスタックへと移行したためであるとしている。[1] *ハンギョレ*（The Hankyoreh）は、初期生産分の大半は顧客によるテスト向けであると報じた。[3] SK hynixによると、大規模な供給は顧客製品の発売スケジュールに合わせて行われる予定である。[1]

## 採用が見込まれるAIアクセラレータとHBM4Eの供給見通し

HBM4Eは、AIモデルの学習や推論を実行するプロセッサであるAIアクセラレータ向けに設計されている。*コリア・タイムス*（The Korea Times）は2026年6月、2027年に登場が見込まれる[Nvidia](https://mimirwiki.com/ja/wiki/nvidia)のVera Rubin Ultraにおいて、Vera RubinでのHBM4スタック8基に対し、GPUあたり12基のHBM4Eスタックが採用される可能性が高いと報じた。[4]

また、HBMの普及は半導体製造装置にも影響を与えている。研究機関のEpoch AIは2026年12月、2023年から2026年にかけてNvidiaのAIチップ向け[極端紫外線（EUV）リソグラフィ](https://mimirwiki.com/ja/wiki/euv-lithography)の使用量が増加した分のうち、約60%をHBMが占めたと推計している。[12]

## よくある質問

### HBM4Eとは何ですか？

HBM4Eは第7世代の高帯域幅メモリである。DRAMチップを垂直に積層してAIプロセッサの隣に配置することで、前世代のHBM4よりも高速にデータをプロセッサへ供給する。 [1][7][11]

### HBM4EとHBM4の違いは何ですか？

HBM4Eは、HBM4と同じ2,048ビットのインターフェースを介してより高速にデータを送信する。Rambusによる比較では、HBM4Eはピンあたり16 Gbps、スタックあたり4,096 GB/sで動作し、HBM4の標準速度（8 Gbpsおよび2,048 GB/s）の2倍となっている。なお実際の製品は仕様が異なり、サムスン電子のHBM4はテストで11.7 Gbpsに達している。 [5][7]

### HBM4Eの速度はどのくらいですか？

Rambusによる比較では、HBM4Eはピンあたり16 Gbps、スタックあたり4,096 GB/sとされている。SK hynixは自社の8段積層製品がピンあたり16 Gbps超で動作するとしており、サムスン電子は12段積層サンプルが14 Gbpsで動作し、最大16 Gbpsに達するとしている。 [1][5][7]

### SK hynixはいつHBM4Eの量産を開始しましたか？

SK hynixは2026年12月27日、8段積層（32 GB）版によるHBM4Eの量産開始を発表した。聯合ニュースは、これが8段積層HBM4Eとして初の量産であると報じた。大規模な供給は顧客製品の発売スケジュールに合わせて行われる予定である。 [1][11]

### なぜSK hynixは12段積層より先に8段積層HBM4Eを量産したのですか？

SK hynixによると、より多くのAIアクセラレータを製造するには多くのHBMスタックが必要となるため、顧客の需要が8段積層（32 GB）版へと移行したためである。同社は2026年6月に12段積層（48 GB）のサンプルを出荷していた。ハンギョレは、8段積層の初期生産分の大半は顧客によるテスト向けであると報じている。 [1][2][3]

### サムスン電子とMicronはいつHBM4Eを量産しますか？

サムスン電子は2027年上半期の量産を計画していたが、SamMobileは2026年12月14日、韓国紙の報道を引用して時期が2027年3月に前倒しされたと報じた。TrendForceによると、Micronは2027年にHBM4Eを量産する計画である。 [8][9]

## 引用できる文

- HBM4Eは、AIプロセッサの隣に配置されたベースダイ上にDRAMチップを積層する、第7世代の高帯域幅メモリである。 [1][11]
- Rambusによる比較では、HBM4Eは2,048ビットのインターフェース上でピンあたり16 Gbps、スタックあたり4,096 GB/sで動作し、これはHBM4の標準速度の2倍である。 [7]
- JEDECは2025年12月に前世代のHBM4規格であるJESD270-4A（バージョン1.1）を発行した。 [6]
- SK hynixは2026年12月27日に8段積層（32 GB）HBM4Eの量産開始を発表し、聯合ニュースはこれを業界初と報じた。 [1][11]
- SK hynixによると、同社の8段積層HBM4Eはピンあたり16 Gbps超で動作し、HBM4よりも電力効率が20%以上優れている。 [1]
- サムスン電子は2026年5月29日に12段積層（48 GB）HBM4Eのサンプル出荷を開始し、その速度をピンあたり14 Gbps（最大16 Gbpsまで対応可能）としている。 [5]
- Micronは2027年にHBM4Eの量産を計画しており、カスタムベースダイはTSMCが製造する予定である。 [9][10]
- コリア・タイムスは2026年6月、2027年に登場が見込まれるNvidiaのVera Rubin Ultraにおいて、GPUあたり12基のHBM4Eスタックが採用される可能性が高いと報じた。 [4]

## 年表

- 2024-12-20: Tom's Hardwareが、TSMCがMicron向けにカスタムHBM4Eベースダイを製造すると報じる。 [10]
- 2025-12-01: JEDECがHBM4規格のJESD270-4A（バージョン1.1、2025年12月付）を発行。 [6]
- 2026-05-29: サムスン電子が顧客向けに12段積層（48 GB）HBM4Eのサンプルを出荷。 [5]
- 2026-06-18: SK hynixが顧客向けに12段積層（48 GB）HBM4Eのサンプルを出荷。 [2]
- 2026-12-14: SamMobileが、サムスン電子がHBM4Eの量産時期を2027年3月に前倒ししたと報じる。 [8]
- 2026-12-27: SK hynixが8段積層（32 GB）HBM4Eの量産開始を発表。 [1][11]

## 出典

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. 公開 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (閲覧 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. 公開 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (閲覧 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. 公開 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (閲覧 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. 公開 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (閲覧 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. 公開 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (閲覧 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. 公開 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (閲覧 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. 公開 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (閲覧 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. 公開 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (閲覧 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. 公開 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (閲覧 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. 公開 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (閲覧 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. 公開 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (閲覧 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. 公開 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (閲覧 2026-12-28; tier 2: academic or news)

## このページを引用する

Mimirwiki. "HBM4E." 版 025af748, 2026-12-28. https://mimirwiki.com/ja/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/ja/wiki/hbm4e](https://mimirwiki.com/ja/wiki/hbm4e)
