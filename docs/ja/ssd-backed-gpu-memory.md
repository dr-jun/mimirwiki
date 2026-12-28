---
title: "SSD拡張GPUメモリ"
subtitle: "高速メモリが不足した際にAIサーバーがGPUからSSDのデータを直接読み取る仕組み"
canonical_url: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
language: ja
page_class: concept
revision_sha256: 6931271612abe6c6148163b54e464f130e6e4871f3acb73004f34b6ad4b9143f
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory)

# SSD拡張GPUメモリ

> SSD拡張GPUメモリは、AIサーバーのGPUが高速メモリ（HBM）の不足時にSSDからデータを直接読み取ることを可能にする技術である。HBMを置き換えるものではない。SCADAと呼ばれるNVIDIAのソフトウェアにより、GPUはリクエストごとにCPUを経由することなく、必要なデータのみを512バイト単位で取得できる。2026年11月、キオクシアとNVIDIAは約1.1ペタバイトの容量を持つ144台のSSDでこの構想を実証した。この用途向けに開発されたキオクシアのSSDであるGP1は選定パートナーによるテストが行われており、より高速なGP2の評価サンプルは2027年末までに提供される予定である。商用発売日はまだ発表されていない。

SSD拡張GPUメモリ（SSD-backed GPU memory）とは、AIサーバー内の画像処理半導体（GPU）が、自身の高速メモリが不足した際にソリッドステートドライブ（SSD）からデータを直接読み取る仕組みである。GPUのすぐ隣に配置されるこの高速メモリは広帯域メモリ（HBM）と呼ばれる。この手法はHBMを取り除くものではなく、GPUがアクセスできるデータの領域を広げるものである。キオクシア（Kioxia）とNVIDIAは2026年11月、144台のSSD（約1.1ペタバイト）を搭載したサーバーラックを用いてこの技術を披露した。

**別名:** SSDによるGPUメモリ拡張 (SSD-backed GPU Memory Expansion), SSDベースのGPUメモリ, SSDバックドGPUメモリ

## 主要な事実

- **AIサーバーにおける役割:** SSDを用いて利用可能なGPUメモリを拡張する（HBMを置き換えるものではない） (時点 2026-12-28) [4]
- **NVIDIAソフトウェア:** SCADA（Scaled Accelerated Data Access）、512バイトの細粒度読み取り (時点 2026-12-28) [2]
- **2026年11月のラック実証:** GB200 NVL72上にキオクシア製XD8 7.68 TB SSDを144台搭載（計算値1,105.92 TB、約1.1 PB） (時点 2026-11-25) [2]
- **Storage-Next参加企業:** ストレージ、フラッシュメモリ、コントローラー関連の40社以上 (時点 2026-08-19) [7]
- **専用SSDのロードマップ:** キオクシアのGP1は選定パートナーとテスト中、GP2の評価サンプルは2027年末までに提供予定 (時点 2026-11-27) [4]

## ファクトシート

- **概念:** SSD拡張GPUメモリ（SSD-backed GPU memory） [2]
- **補完対象の主メモリ:** 広帯域メモリ（HBM: High-Bandwidth Memory） [2]
- **中核ソフトウェアフレームワーク:** NVIDIA SCADA (Scaled Accelerated Data Access) [2]
- **業界イニシアチブ:** NVIDIA Storage-Next（2026年8月時点で40社以上が参加） (時点 2026-08-19) [7]
- **読み取りブロックサイズ:** 512バイト（一般的なNVMeの読み取りは4 KB） [6]
- **2026年11月のデモ容量:** 7.68 TB SSD × 144台（物理容量で約1.1 PB、計算値1,105.92 TB） (時点 2026-11-25) [2]
- **専用SSDの例:** キオクシア GP1（最大1,000万IOPS）、GP2（1,800万IOPS超） (時点 2026-11-27) [4]
- **商用化状況:** 概念実証（PoC）およびパートナーテスト段階、発売日未発表 (時点 2026-12-28) [4]

## SSD拡張GPUメモリの概要とAIサーバーにおける必要性

SSD拡張GPUメモリを用いると、AIサーバーは大規模なデータセットをソリッドステートドライブ（SSD）に保持し、GPUは必要な小さなデータ片をそれらのドライブから直接読み取ることができる。[1][2] 現代のAIアクセラレータは、次世代の[HBM4E](https://mimirwiki.com/ja/wiki/hbm4e)のようにGPUのすぐ横に積層された非常に高速なメモリチップである**広帯域メモリ（HBM）**に依存している一方、大型サーバーは[3D NANDフラッシュ](https://mimirwiki.com/ja/wiki/3d-nand-flash)で構築された低速なストレージに数テラバイトのデータを保持している。[2][4]

AIモデルがより長い入力を処理し、巨大な知識ベースを検索するようになるにつれて、データセットのサイズがHBMやシステムDRAM単体に収まる容量を超えることが多くなっている。[2][7] HBM内部だけで処理を完結させようとすると、ソフトウェアはジョブを小さな塊に分割し、高速メモリと低速ストレージの間でデータを繰り返し往復させなければならない。[2] TrendForceが日本経済新聞の報道を引用して伝えたところによると、フラッシュストレージよりもHBMの方がはるかに高速であるため、SSD拡張GPUメモリはHBMを廃止することなく、容量負担の一部をSSDに肩代わりさせる仕組みとなっている。[4]

## NVIDIA SCADAの仕組みとGPUDirect Storageとの比較

従来のサーバーでは、GPUからのストレージ要求は中央演算処理装置（CPU）、オペレーティングシステムのファイルシステム、およびCPUメモリを経由してからSSDに到達する。[7][8] [NVIDIA](https://mimirwiki.com/ja/wiki/nvidia)はこの経路を短縮するために、互いに関連する2つのソフトウェア手法を採用している。**GPUDirect Storage (GDS)** と、2026年8月のFuture of Memory and Storage（FMS 2026）カンファレンスにて `cuFile` のオープンソース化とともに正式発表された **SCADA (Scaled Accelerated Data Access)** である。[7][8]

| 特徴 | GPUDirect Storage (GDS) | NVIDIA SCADA | 出典 |
| --- | --- | --- | --- |
| データ経路 | CPUのバウンスバッファを省略し、ストレージとGPUメモリ間をダイレクトメモリアクセス経路で接続 | リクエストごとにCPUやファイルシステムを経由せず、GPUがストレージの読み取りを直接開始・管理 | [7][8] |
| 読み取り粒度 | 標準的なファイルおよびブロックI/O転送 | GPUが必要な断片のみを取得できるよう細分化された512バイト単位の読み取り | [2][6][8] |
| 主な目的 | ストレージ転送時の帯域幅ボトルネックの解消とCPU負荷の軽減 | SSD上のデータに高いランダム読み取り速度でアクセスし、拡張メモリとしてGPUに利用させる | [2][7][8] |

**512バイト**単位での読み取りが重要になるのは、データセンター向けの標準的なNVMe SSDが通常4キロバイトのブロック単位で読み取りを行うため、AIタスクがごく小さな参照しか必要としない場合にバス帯域幅が無駄になるからである。[6] FMS 2026において、Micronは44台のMicron 9650 PCIe 6.0 SSD（PCIeはサーバー内部の高速データレーン）を3基のBroadcom製スイッチ経由で3基のNVIDIA H100 GPUに接続するSCADAのデモンストレーションを実施し、単一サーバーで512バイトのランダム読み取りにおいて約2億3,000万**IOPS**（1秒あたりの入出力操作数、ドライブが毎秒処理できる小さな読み取りの回数を示す指標）を達成した。[7]

## 2026年11月のキオクシアとNVIDIAによるラックスケール実証

2026年11月25日および26日、キオクシアとNVIDIAは、18台のサーバーノードにわたって36基のGrace CPUと72基のBlackwell GPUを接続する **NVIDIA GB200 NVL72** ラック上で、NVIDIA SCADAソフトウェアとキオクシアのXD8シリーズNVMe SSDを組み合わせたラックスケールの概念実証（PoC）デモンストレーションを発表した。[1][2][3]

| 項目 | 実証仕様 | 出典 |
| --- | --- | --- |
| サーバープラットフォーム | NVIDIA GB200 NVL72ラック（18サーバーノード、72 Blackwell GPU） | [2][3] |
| SSDハードウェア | キオクシア XD8シリーズ 7.68 TB E1.S NVMe SSD × 144台（ノードあたり8台） | [2] |
| SSD物理容量（ラック全体） | 発表値で約1.1 PB（144 × 7.68 TBによる計算値は1,105.92 TB） | [2] |
| SSD物理容量（ノードあたり） | 発表値で約60 TB弱（8 × 7.68 TBによる計算値は61.44 TB） | [2] |
| ソフトウェアおよびアクセス単位 | NVIDIA SCADAソフトウェア、512バイト読み取り | [2] |
| 示された目標規模 | アーキテクチャ全体で2兆個の512バイトベクトルをサポートできる潜在能力 | [1][2] |

両社はこの取り組みを技術的な可能性を示す概念実証デモンストレーションと位置づけており、SCADAおよびStorage-Nextアーキテクチャの技術的実現可能性と性能の評価に引き続き取り組んでいると述べた。[1][2] 2兆ベクトルという数値は、クエリ速度の完了したベンチマーク結果ではなく、同アーキテクチャがサポートし得る容量規模を表すものであり、キオクシアがGPUあたりの利用可能容量、検索レイテンシ、スループット指標、および商用リリース日程を公表していないことをTrendForceは指摘している。[2][4]

## SSD拡張GPUメモリに適したAIワークロード

SSD拡張GPUメモリは、HBM単体では収まりきらない大規模データセットに対して膨大な数の小さなランダム参照を発生させる、データ集約型のAI推論ワークロードを対象としている。[2][6][7]

- **ベクトルデータベース**: AI検索システムはテキストや画像の意味を**ベクトル**（数値のリスト）として保存し、検索拡張生成（RAG）の際に一致する項目を取得する。キオクシアとNVIDIAは、数兆規模のベクトルデータベースを主なターゲットとして挙げている。[1][2][7]
- **グラフニューラルネットワーク (GNN)**: 接続された点と線として表現される関係性を分析するAIモデルであり、GPUメモリを超える可能性のある大規模な連結データセットを走査する必要がある。[1][2]
- **長文コンテキストおよびエージェント型AI向けのKVキャッシュ**: 会話中、AIモデルは以前の単語を再計算しなくて済むよう、**キー・バリュー（KV）キャッシュ**と呼ばれる中間計算値を保持する。コンテキストウィンドウが数百万トークンに拡大し、多数のAIエージェントが同時に動作するようになると、KVキャッシュはHBMやDRAMからあふれ出し、NVIDIAのContext Memory Storage（CMX）やキオクシアのCM9 SSDといった高耐久フラッシュ階層へと格納される。[5][6][7]

## Storage-NextイニシアチブとGPUアクセス専用SSD

従来のサーバーストレージではなくGPU主導の小さな読み取りに最適化されたドライブを構築するため、NVIDIAは **Storage-Next** と呼ばれる協業を主導しており、2026年8月時点でDDN、キオクシア、Micronなど40社以上のストレージ、フラッシュメモリ、コントローラーベンダーが参加している。[5][7] キオクシアによる関連エンタープライズSSDの開発については、[Kioxia Leo SSD](https://mimirwiki.com/ja/wiki/kioxia-leo-ssd)でも扱われている。

- **キオクシア GPシリーズの発表（2026年3月16日）**: キオクシアは、GPU主導の512バイト読み取り向けにストレージクラスメモリ「XL-FLASH」を採用した「Super High IOPS」のGPシリーズを発表し、発表時点で2026年末までに選定顧客へ評価サンプルを届けるとした。[5]
- **GP1（2026年8月）**: 第2世代XL-FLASHとPCIe 6.0を採用してFMS 2026で公開されたGP1は、SSDあたり最大1,000万のランダム読み取りIOPSを実現する。[7] TrendForceは2026年11月、キオクシアが概念実証テスト向けに選定パートナーへのGP1試作品の供給を開始したと報じた。[4]
- **GP2（2026年11月26日）**: 第3世代XL-FLASHを採用したGP2は、GP1の約2倍にあたる1,800万超のランダム読み取りIOPSを実現し、2027年末までに選定顧客向けの評価サンプル提供が計画されている。[4]
- **2028年の目標**: TrendForceの報道によると、キオクシアはPCIe 7.0、第3世代XL-FLASH、および改良型コントローラーを組み合わせた次世代GPシリーズSSDにより、2028年に最大1億のランダム読み取りIOPS達成を目指している。[4]
- **KVキャッシュ向けCM9**: GPシリーズと並行して、キオクシアはKVキャッシュ保存向けにPCIe 5.0対応のCM9 SSD（25.6 TB、1日あたり3回のドライブ書き換え耐性［3 DWPD］）を発表しており、2026年第3四半期にサンプル出荷を開始する予定としている。[5][6]

## よくある質問

### SSD拡張GPUメモリとは何ですか？

AIサーバー内のGPUが、自身の高速メモリ（HBM）がいっぱいになった際に、ソリッドステートドライブ（SSD）から512バイトという小さな単位でデータを直接読み取る仕組みです。超大規模なベクトルデータベースの検索、グラフニューラルネットワーク、およびAIモデルが長い会話の中で使用するKVキャッシュの保存向けに開発が進められています。 [1][2][6]

### SSD拡張GPUメモリはHBMを置き換えるものですか？

いいえ。HBMは引き続きGPUの隣に配置されて最も高速な処理を担い、SSDはHBMに収まりきらない大規模なデータセットを保持します。 [2][4]

### NVIDIA SCADAとは何ですか？

NVIDIA SCADA（Scaled Accelerated Data Access）は2026年8月に発表されたソフトウェアフレームワークで、リクエストごとにCPUやファイルシステムを経由することなく、GPUがNVMe SSDからの細粒度な512バイト読み取りを直接開始・管理できるようにするものです。略称は同じですが、産業用のSCADA制御システムとは無関係です。 [2][7]

### NVIDIA SCADAはGPUDirect Storageとどう違うのですか？

GPUDirect Storageは、ストレージとGPUメモリの間に直接のデータ経路を作ることで、CPUメモリ上での一時的な中継を省略します。SCADAはそれをさらに進め、GPU自体が512バイトの微小なストレージ読み取りを直接開始・管理できるようにすることで、リクエストごとのCPUやファイルシステムによる処理をバイパスします。 [7][8]

### キオクシアとNVIDIAはSSD拡張GPUメモリで何を実証したのですか？

2026年11月、キオクシアとNVIDIAは、NVIDIA GB200 NVL72ラック（18サーバーノード）に144台のキオクシア製XD8 7.68 TB SSD（物理容量で約1.1ペタバイト、計算値1,105.92 TB）とSCADAソフトウェアを組み合わせた概念実証を行いました。この実証では2兆個の512バイトベクトルをサポートできる可能性が示され、両社は引き続き実現可能性と性能の評価を進めています。 [1][2][4]

### SSD拡張GPUメモリ向けに作られたSSDはいつ入手可能になりますか？

キオクシアは2026年11月時点で、すでに選定パートナーへテスト用にGP1試作品（最大1,000万IOPS）の供給を開始しており、2027年末までに選定顧客へGP2の評価サンプル（1,800万IOPS超）を提供する計画です。2028年には1億IOPSを目標とする次世代GPシリーズドライブが目指されていますが、一般小売や広範な商用発売の日程は公表されていません。 [4][5][7]

## 引用できる文

- SSD拡張GPUメモリは、AIサーバーのGPUがNVMe SSDから512バイト単位でデータを直接読み取ることを可能にし、HBMを廃止することなく実効メモリ容量を拡張する。 [2][4]
- NVIDIAは2026年8月のFMS 2026において、GPUがリクエストごとにCPUやファイルシステムを経由せずストレージの読み取りを直接開始・管理できるようにするSCADA（Scaled Accelerated Data Access）を正式発表した。 [7]
- 2026年11月の概念実証において、キオクシアとNVIDIAはNVIDIA GB200 NVL72ラック（18サーバーノード）に144台のキオクシア製XD8 7.68 TB SSDを搭載し、約1.1 PBの物理容量（計算値1,105.92 TB）を実現するとともに、2兆個の512バイトベクトルをサポートできる潜在能力を示した。 [1][2]
- FMS 2026において、Micronは44台のMicron 9650 PCIe 6.0 SSDと3基のNVIDIA H100 GPUでNVIDIA SCADAを稼働させ、単一サーバーから約2億3,000万の512バイト・ランダム読み取りIOPSを達成した。 [7]
- GPU直結型SSDに向けたNVIDIAのStorage-Nextイニシアチブには、2026年8月時点でストレージ、フラッシュ、コントローラー関連の40社以上が参加していた。 [7]
- キオクシアは2026年8月にPCIe 6.0対応のGP1 SSD（ランダム読み取り最大1,000万IOPS）を、2026年11月26日にGP2 SSD（1,800万IOPS超、2027年末までに評価サンプル提供予定）を公開した。 [4][7]
- TrendForceは、キオクシアがPCIe 7.0対応のGPシリーズSSDで2028年に最大1億のランダム読み取りIOPS達成を目指していること、またキオクシアとNVIDIAのラック試験は技術検証段階にありレイテンシ指標や商用化日程は未公表であることを報じた。 [4]

## 年表

- 2026-03-16: キオクシアがNVIDIA Storage-Nextのもと、GPU主導の512バイトAIワークロード向けに「Super High IOPS」を掲げるGPシリーズSSDを発表し、2026年末までの初期評価サンプル提供を目標とした。 [5]
- 2026-08: FMS 2026において、NVIDIAがSCADAを発表してStorage-Nextを40社超に拡大し、キオクシアが1,000万IOPSのGP1 SSDを公開、Micronが単一サーバーで約2億3,000万の512バイトIOPSを実証した。 [7]
- 2026-11-25: キオクシアとNVIDIAが144台のXD8 SSD（約1.1 PB）を用いたGB200 NVL72ラックの概念実証を発表し、2兆ベクトルをサポートできる可能性を示した。 [1][2]
- 2026-11-26: キオクシアが1,800万超のランダム読み取りIOPSを実現するGP2 SSDを公開し、2027年末までに選定顧客向けの評価サンプル提供を計画していると発表した。 [4]

## 出典

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. Kioxia Corporation. 公開 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (閲覧 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. Kioxia America. 公開 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (閲覧 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (閲覧 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. 公開 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (閲覧 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. Kioxia America. 公開 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (閲覧 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. ServeTheHome. 公開 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (閲覧 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. NAND Research. 公開 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (閲覧 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. NVIDIA. 公開 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (閲覧 2026-12-28; tier 3: official site)

## このページを引用する

Mimirwiki. "SSD拡張GPUメモリ." 版 69312716, 2026-12-28. https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory)
