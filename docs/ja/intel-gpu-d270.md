---
title: "Intel GPU D270 (Crescent Island)"
subtitle: "AI推論向けに設計された350 W空冷PCIeカード型のIntel製Xe3PデータセンターGPU"
canonical_url: https://mimirwiki.com/ja/wiki/intel-gpu-d270
language: ja
page_class: entity
revision_sha256: 98717525bc5aa1e10a350571c1c6797a45c16aac047c9b4268a96470941895ff
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/ja/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/ja/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/ja/wiki/intel-gpu-d270.jsonld
translations:
  en: https://mimirwiki.com/wiki/intel-gpu-d270
  ko: https://mimirwiki.com/ko/wiki/intel-gpu-d270
  zh: https://mimirwiki.com/zh/wiki/intel-gpu-d270
  es: https://mimirwiki.com/es/wiki/intel-gpu-d270
  de: https://mimirwiki.com/de/wiki/intel-gpu-d270
  fr: https://mimirwiki.com/fr/wiki/intel-gpu-d270
  pt: https://mimirwiki.com/pt/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  it: https://mimirwiki.com/it/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/ja/wiki/intel-gpu-d270](https://mimirwiki.com/ja/wiki/intel-gpu-d270)

# Intel GPU D270 (Crescent Island)

> Intel GPU D270は、インテルの推論向け製品群「GPU D-Series」を牽引するモデルであり、2025年10月14日に「Crescent Island」のコードネームで初公開され、2026年10月12日のOCP Global Summitで正式名称が発表された。32基のXe3Pコア（256基のベクターエンジンおよび256基のXMXエンジン）を搭載し、ピークFP8演算性能は最大1.3 PFLOPS、フォームファクタは350 W空冷のPCIe 5.0 x16となっている。メモリ容量はインテル純正カードが160 GBのLPDDR5Xである一方、ODMパートナー製カードでは最大480 GBの構成が可能である。顧客向けサンプル出荷は当初目標（2026年後半）通り2026年10月に開始され、一般提供は2027年を予定しているが、価格は非公表となっている。2026年12月12日にインテルが量産前カードを用いて実施した初期の社内エンジニアリング測定（Qwen4-35B-A3B、MXFP4、TP1）では、vLLMとSGLangの双方において、平均TPOT（出力トークンあたりの生成時間）8ミリ秒未満で約1,000出力トークン/秒、平均TPOT 30ミリ秒未満で2,000出力トークン/秒超を達成した。

Intel GPU D270（旧コードネーム：Crescent Island）は、3Dグラフィックスではなく人工知能（AI）の推論向けにインテル（Intel）が開発したデータセンター向けGPU（グラフィックス・プロセッシング・ユニット）である。Xe3Pマイクロアーキテクチャを採用した350 W空冷PCIe 5.0 x16カードとして設計されており、インテル純正カードでは160 GBのLPDDR5Xメモリを搭載し、パートナーおよびODM構成では最大480 GBまで拡張可能となっている。

**別名:** Crescent Island, Intel GPU D-Series, D270

## 主要な事実

- **アーキテクチャ:** Intel Xe3P（32コア：256ベクターエンジン、256 XMXエンジン） [4]
- **メモリ構成:** 160 GB LPDDR5X（Intel純正カード）、最大480 GB（ODMパートナー構成） [4]
- **フォームファクタ / TDP:** 350 W 空冷 PCIe 5.0 x16カード [4]
- **サンプル出荷 / 提供時期:** 2026年10月にサンプル出荷開始（2026年後半目標）、2027年に一般提供予定 [4]
- **価格 / 第三者検証:** 2026年12月時点で価格および独立系ベンチマークは非公表 [4]

## ファクトシート

- **製品名:** Intel GPU D270 (GPU D-Series) [4]
- **コードネーム:** Crescent Island [2]
- **製造元:** インテル（Intel Corporation） [2]
- **マイクロアーキテクチャ:** Xe3P（推論特化型、3D / レイトレーシング / ディスプレイブロック非搭載） [4]
- **演算仕様（Intel公表値）:** 32 Xe3Pコア、32 MB L2、ピークFP8 1.3 PFLOPS、FP4-FP64対応 [4]
- **メモリ:** 160 GB LPDDR5X（Intel純正カード）、最大480 GB（ODM / パートナー製カード） [4]
- **公表帯域幅（Intel）:** 1.5 TB/s [4]
- **冷却・消費電力 / バス:** 350 W 空冷 PCIe 5.0 x16 [4]
- **メディアブロック:** エンコーダ4基およびデコーダ4基 [4]
- **顧客向けサンプル出荷:** 2026年10月開始（目標：2026年後半） [4]

## 発表の経緯と推論特化の位置付け

インテルは2025年10月14日に開催されたOCP Global Summitにおいて、コードネーム「Crescent Island」と呼ばれるデータセンター向けGPUを初公開し、標準的な空冷エンタープライズサーバー向けに電力効率とコストを最適化した推論アクセラレータとして位置付けた。[2][5] 2026年6月のComputex 2026に関する報道では、350 Wの空冷PCIe設計や、最大480 GBのLPDDR5Xを搭載するパートナー構成が注目された。[6] 2026年8月のHot Chips 2026では、インテルのアーキテクト陣がCrescent Islandについて、ワットあたりのトークン処理性能、大容量メモリ、およびエージェンティックAI（Agentic AI）推論に向けたオープンソフトウェアへの注力を詳細に説明した。[3]

2026年10月12日のOCP Global Summitにて、インテルはD270を筆頭とする製品群を「Intel GPU D-Series」として正式にブランド化し、顧客向けサンプル出荷を開始したことを確認した。[4] インテルは2027年の一般提供を目標としているが、正確な発売日や価格は依然として公表されていない。[4][6]

## アーキテクチャと公表されたハードウェア仕様

Jon Peddie Researchが報じたインテルの開示情報によると、D270はXe3を推論向けに最適化した派生アーキテクチャ「Xe3P」を採用する初のチップである。[4] インテルはダイ面積を行列演算およびベクトル演算に集中させるため、レイトレーシング用ハードウェア、3Dグラフィックスユニット、およびディスプレイパイプラインを削減した。[4]

| 仕様項目 | 公表値 | 備考 |
| --- | --- | --- |
| コア数 | 32 Xe3Pコア | コアあたりベクターエンジン8基 + XMX行列エンジン8基（計各256基）[4] |
| XMXシストリック深度 | 16段 | Xe3の4段から拡張[4] |
| キャッシュ | 32 MB 統合L2 | コアあたり1 MBレジスタファイルおよび512 KB L1[4] |
| ピークFP8演算性能 | 1.3 PFLOPS | FP4からFP64までのデータ型をサポート[4][6] |
| メモリ（Intel純正カード） | 160 GB LPDDR5X | ODM / パートナー構成では最大480 GB[4] |
| メモリ帯域幅（Intel公表値） | 1.5 TB/s | 同社開示仕様[4] |
| メディアブロック | エンコーダ4基 / デコーダ4基 | マルチモーダルパイプライン向けの動画処理サポート[4] |
| 消費電力 / フォームファクタ | 350 W、空冷 | PCIe 5.0 x16カード[4] |

インテルは、量子化手法やワークロードに応じて、単一カードで最大3,000億（300B）パラメータのモデルを推論配信でき、8基のGPUを搭載したサーバーでは1兆（1T）パラメータを超えるモデルを処理可能であるとしている。[4]

## オープンソフトウェアスタックと2026年12月のインテル初期測定結果

2026年12月23日、インテルはD270におけるオープンソース推論配信フレームワーク「vLLM」および「SGLang」のサポート状況を示すソフトウェア準備状況の結果を公開した。[1] 報告された数値は、インテル Xeon 6741Pプロセッサ1基（48コア、768 GB DDR5）およびUbuntu 26.04.1を搭載したサーバーにおいて、装着された4枚の量産前カードのうち1枚（TP1）を使用して2026年12月12日に実施されたインテル独自の初期エンジニアリング測定に基づくものである。[1] テスト対象のGPUカードは160 GiBのLPDDR5X（163,828 MiB）を搭載し、GT0クロックを2,500 MHzに固定、電力上限を350 Wに設定した状態で計測された。[1]

MXFP4量子化を適用したQwen4-35B-A3Bモデルを用い、入力8,192トークン・出力1,024トークンのワークロード（AIPerf中立テキストデータセット）においてマルチトークン予測（MTP：Multi-Token Prediction）を有効化した条件下で、インテルはSGLangとvLLMの双方について以下の合計出力スループットを報告した。[1]

- **インタラクティブシナリオ:** 平均出力トークン生成時間（TPOT：Time Per Output Token）を8ミリ秒未満に維持しつつ、毎秒約1,000出力トークンを達成。[1]
- **高スループットシナリオ:** 平均TPOTを30ミリ秒未満に維持しつつ、毎秒2,000出力トークン超を達成。[1]
- **MTP受理率:** SGLangは平均受理長（acceptance length）2.82（ドラフトトークン受理率 約60.5%）を達成し、vLLMは2.60（同 約53.3%）を達成した。[1]

インテルは、投機的デコーディング（speculative decoding）の性能はワークロードや受理長によって変動すると注意を促しており、すべての数値を量産前ハードウェアにおける初期エンジニアリング測定値として位置付けている。[1]

## 未確認の詳細と導入上の制約

2026年12月27日時点で、インテルは希望小売価格、2027年における正確な一般提供開始日、パートナー製480 GBカードの最終的な量産仕様、および独立した第三者機関によるベンチマーク結果を発表していない。[1][4] 2026年12月の数値は単一の量子化モデルに対するインテル自身の単一カード量産前テストのみに基づいているため、多様なモデルやマルチカードクラスタにわたる実環境での広範な推論配信性能は未確認のままである。[1]

## よくある質問

### Intel GPU D270とCrescent Islandの関係は何ですか？

Crescent Islandは、2025年10月14日に初公開されたインテルの当初の開発コードネームです。2026年10月12日のOCP Global Summitにおいて、インテルはD270を筆頭とする製品ファミリーを「Intel GPU D-Series」と正式に命名しました。 [2][4]

### Intel GPU D270のメモリ容量はどのくらいですか？

インテル純正のD270カードは160 GBのLPDDR5Xメモリを搭載して出荷されます。エコシステムおよびODMパートナーは、最大480 GBのLPDDR5Xを備えた構成を製造可能です。 [4][6]

### D270の主なハードウェア仕様と消費電力はどのようになっていますか？

インテルの開示情報によると、D270は32基のXe3Pコア（256ベクターエンジンおよび256 XMXエンジン）、32 MBのL2キャッシュ、ピークFP8演算性能1.3 PFLOPS、メモリ帯域幅1.5 TB/s、FP4-FP64サポートを備えています。350 Wの空冷PCIe 5.0 x16カードとして設計されており、3Dグラフィックス、レイトレーシング、ディスプレイ用の各ブロックは搭載していません。 [4][6]

### Intel GPU D270の発売時期と価格はどうなっていますか？

顧客向けサンプル出荷はインテルの2026年後半という目標期間内である2026年10月に開始されており、一般提供は2027年に予定されています。価格および正確な出荷開始日は発表されていません。 [4][6]

### インテルが2026年12月に公開したベンチマーク記事では何が測定されましたか？

2026年12月12日、インテルは量産前のD270カード1枚（160 GiB LPDDR5X、350 W、ホストCPUはXeon 6741P）を使用し、Qwen4-35B-A3B（MXFP4、入力8,192 / 出力1,024、MTP有効、AIPerf中立テキスト、TP1）を実行する初期エンジニアリング測定を実施しました。その結果、SGLangとvLLMの双方で、平均TPOT 8ミリ秒未満で約1,000出力トークン/秒、平均TPOT 30ミリ秒未満で2,000出力トークン/秒超を達成しました。 [1]

## 引用できる文

- インテルは2025年10月14日にCrescent Islandを初公開し、2026年10月12日のOCP Global Summitで「Intel GPU D270（GPU D-Series）」と正式に命名した。 [2][4]
- インテル純正のD270カードは160 GBのLPDDR5Xメモリを搭載する一方、ODMパートナーは最大480 GBを搭載するカードを製造できる。 [4]
- D270は350 W空冷のPCIe 5.0 x16カードに32基のXe3Pコア（256ベクターエンジンおよび256 XMXエンジン）を搭載し、インテル公表値でピークFP8性能1.3 PFLOPSおよび帯域幅1.5 TB/sを実現している。 [4]
- Intel GPU D270の顧客向けサンプル出荷は2026年10月に開始されたが、価格および独立した第三者機関によるベンチマークは依然として非公表である。 [4]
- 2026年12月12日にインテルが量産前カード1枚で実施した初期エンジニアリングテスト（Qwen4-35B-A3B、MXFP4、入力8K / 出力1K、MTP有効、TP1）では、SGLangとvLLMの双方が平均TPOT 8ミリ秒未満で約1,000出力トークン/秒、平均TPOT 30ミリ秒未満で2,000出力トークン/秒超を記録した。 [1]

## 年表

- 2025-10-14: インテルが2025 OCP Global Summitにおいて、推論特化型の次期データセンターGPU（コードネーム：Crescent Island、Xe3P、160 GB LPDDR5X）を発表。 [2][5]
- 2026-06: Computex 2026の報道により、350 W空冷PCIe設計および最大480 GBのLPDDR5Xを搭載するパートナー構成の詳細が明らかになる。 [6]
- 2026-08-24: インテルがHot Chips 2026にて、Crescent IslandのエージェンティックAI推論アーキテクチャを発表。 [3]
- 2026-10-12: OCP Global Summitにて、インテルが製品名を「Intel GPU D270（D-Series）」としてブランド化し、主要スペックを公開するとともに顧客向けサンプル出荷を開始。 [4]
- 2026-12-12: インテルが量産前のD270カード上でSGLangとvLLMを用いてQwen4-35B-A3Bを実行し、初期エンジニアリング推論測定を実施。 [1]
- 2026-12-23: インテルが12月12日の初期測定結果の詳細を記したD270ソフトウェア準備状況の発表を公開。 [1]

## 出典

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. 公開 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (閲覧 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. 公開 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (閲覧 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. 公開 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (閲覧 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. 公開 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (閲覧 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. 公開 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (閲覧 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. 公開 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (閲覧 2026-12-27; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Intel GPU D270 (Crescent Island)." 版 98717525, 2026-12-27. https://mimirwiki.com/ja/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/ja/wiki/intel-gpu-d270](https://mimirwiki.com/ja/wiki/intel-gpu-d270)
