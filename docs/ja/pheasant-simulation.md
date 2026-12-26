---
title: "PHEASANT銀河シミュレーション"
subtitle: "Frontier、Aurora、JUPITER上で最大5.4兆粒子に到達した、AI加速型・アーキテクチャ非依存のエクサスケール個別恒星解像度天の川銀河シミュレーション"
canonical_url: https://mimirwiki.com/ja/wiki/pheasant-simulation
language: ja
page_class: concept
revision_sha256: 0c157bd6268a7e6872e1e64da15e0434ae5aec653bc289cbfd3b16cdbf02b620
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/ja/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/ja/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/ja/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/ja/wiki/pheasant-simulation](https://mimirwiki.com/ja/wiki/pheasant-simulation)

# PHEASANT銀河シミュレーション

> 著者らによる2026年12月2日のプレプリント（arXiv:2612.04351v1、第三者による独立した再現は未確認）によると、PHEASANTは最大5.4兆粒子（0.22太陽質量分解能）に到達し、従来の最先端の天の川銀河モデルと比較して約10,000倍の粒子数を達成した。テストされた3台のGPUエクサスケールシステムにおける最大規模の実行では、OLCFのFrontier（AMD製GPU 37,908基）で5.4兆粒子・毎秒1,010億粒子（101 BP/s）、Aurora（Intel製GPU 60,236基）で4.8兆粒子・144 BP/s（FP32重力カーネルで976 PFLOP/s）、JSCのJUPITER（NVIDIA製GPU 20,736基）で2.3兆粒子・135 BP/sを記録した。同チームによる以前の「富岳」全系ベンチマーク（148,900ノード、15 BP/s）と比較して、スループットは約10倍に向上している。ASURA-FDPS-MLを基盤とし、SYCLおよびCUDAカーネルと超新星フィードバック用のAIサロゲート（代理）モデルを組み合わせている。

PHEASANTは、平島敬也（理化学研究所、日本）らが主導するAI加速型の天体物理シミュレーションフレームワークおよび国際共同研究プロジェクトであり、複数の物理スケール・時空間スケールにわたって天の川銀河質量の銀河を個々の恒星レベルまでモデル化する。2026年12月2日のarXivプレプリント arXiv:2612.04351（SC26 / 2026年ACMゴードン・ベル賞ファイナリスト）で報告されており、Intel、AMD、NVIDIAのGPUスーパーコンピュータ上で移植性高く動作する。

**別名:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, Building a Milky Way, Star by Star

## 主要な事実

- **最大粒子数:** 5.4兆（Frontier）、4.8兆（Aurora）、2.3兆（JUPITER）［著者報告値］ [2]
- **最大スループット:** Aurora（60,236 GPU）上で144 BP/s、FP32重力カーネルで976 PFLOP/s [1]
- **質量分解能:** 0.22太陽質量（天の川銀河スケールの個別恒星分解能） [3]
- **主導機関:** 理化学研究所（日本・和光市）および日・米・欧の共同研究機関 [2]
- **論文・ステータス:** arXiv:2612.04351v1（2026年12月2日プレプリント、SC26 / 2026年ゴードン・ベル賞ファイナリスト） [1]

## ファクトシート

- **プロジェクト名:** PHEASANT [3]
- **筆頭著者:** 平島敬也（Keiya Hirashima、理化学研究所、日本） [2]
- **著者数・レポート番号:** 著者17名、RIKEN-iTHEMS-Report-26 [1]
- **コード系譜:** ASURA-FDPS-ML（N体/SPH法 + AIサロゲートモデル） [4]
- **GPU移植性:** SYCL（Intel、AMD）、CUDA（NVIDIA）、HIPツリーソート、x86およびArm CPU [2]
- **エクサスケールシステム:** Aurora（米国アルゴンヌ）、Frontier（米国OLCF）、JUPITER（ドイツJSC） [1]
- **プロジェクトサイト:** pheasant-galaxy.org [3]

## プロジェクトの概要と国際共同研究

公式プロジェクトサイトで「Building a Milky Way, Star by Star（星を一つずつ積み上げて天の川銀河を作る）」というタグラインを掲げるPHEASANTは、銀河円盤全体（10 kpc × 10 kpc）から星形成領域（500 pc × 500 pc）、さらには若い星団・アソシエーション（100 pc × 100 pc）に至るまでのスケールを網羅し、天の川銀河質量の銀河モデル全体の中で個々の恒星を連続的に分解することを目的としている。[3]

2026年12月2日に公開されたプレプリント `arXiv:2612.04351v1`（`RIKEN-iTHEMS-Report-26`、ジャーナル参照としてSC26および「2026 ACM Gordon Bell Prize Finalist」を記載）には、**平島敬也**（Keiya Hirashima、理化学研究所、埼玉県和光市）を筆頭に、**東京大学**、**神戸大学**、**株式会社Preferred Networks**、**松江工業高等専門学校**（Matsue College）、**筑波大学**、**フラットアイアン研究所**（Flatiron Institute、米国ニューヨーク）、**バルセロナ大学**（Universitat de Barcelona、スペイン）などの共同研究者を含む計17名の著者が名を連ねている。[1][2] 以下に示す数値はすべて、プレプリントで著者が報告した指標である。[1]

## Aurora、Frontier、JUPITER、および富岳におけるスケーリング比較

研究チームは特定のハードウェアベンダーに依存するのではなく、GPUベースのエクサスケール・スーパーコンピュータ3台でフルスケールのベンチマークを実行し、日本の「富岳」システム上で以前に実施したCPUベースのベンチマークと比較した。[2]

| システム（所在地 / GPU・CPU） | ノード数 / GPU数 | 最大実行規模（粒子数） | スループット（BP/s） | CPU対GPUピーク演算比 |
| --- | --- | --- | --- | --- |
| Aurora（米国 / Intel PVC） | 10,040 / 60,236 | 4.8兆 | 144 BP/s | 6.4% |
| Frontier（米国 / AMD MI250X） | 9,477 / 37,908 | 5.4兆 | 101 BP/s | 1.9% |
| JUPITER（ドイツ / NVIDIA GH200） | 5,184 / 20,736 | 2.3兆 | 135 BP/s | 10.0% |
| 富岳（日本 / 富士通 A64FX CPU） | 148,900ノード | 新規実行の約10分の1 | 15 BP/s | CPUのみ |

Auroraでは、重力相互作用カーネルが**FP32で976 PFLOP/s**に到達し、全体の粒子スループットは従来の最先端N体/SPHシミュレーションの約3倍、同チームによる「富岳」でのベンチマーク（毎秒 1.5 × 10^10 粒子）の約10倍に達した。[1][2] 論文によると、ノードあたりの粒子数はホストメモリ容量によって制限されるため、Auroraよりも大容量のホストメモリと少ないMPIプロセス数により余裕があったFrontierが、単一実行として最大の粒子数（**5.4兆粒子**、0.22太陽質量分解能）を達成したとされている。[2][3]

## アーキテクチャ非依存の設計とAIサロゲートモデリング

PHEASANTは、著者らの先行コードベースである **`ASURA-FDPS-ML`**（`arXiv:2410.23346`）を拡張したものである。同コードはMPIプロセスをMainグループとPoolグループに分割し、短いタイムスケールの超新星フィードバックに対してAIサロゲート（代理）モデルを導入することで、2024年の研究において計算コストを約75%削減した。[2][4]

物理エンジンを書き直すことなくハードウェアベンダー間で移植可能な**アーキテクチャ非依存（architecture-agnostic）**を維持するため、重力および相互作用カーネルは**SYCL**（IntelおよびAMD製GPU向け）と**CUDA**（NVIDIA製GPU向け）の両方で実装されており、さらに流体力学的相互作用向けに最適化された**x86およびArm** CPUパスを備えている。[2][3] また、AMDシステム上での分散ツリー構築においては、HIP、hipCUB、およびrocPRIMを用いてモートン（Morton）ソートと粒子の並べ替えを高速化している。[2]

## 天体物理学における位置づけと可視化

本プレプリントは、恒星単位の天の川銀河モデリングを、3次元中心分子層（Central Molecular Zone: CMZ）の概観（`arXiv:2410.17334`）などの多波長銀河観測、Shamrock（`arXiv:2503.09713`）などのGPUネイティブな天体物理フレームワーク、および兆粒子規模の宇宙論的流体力学計算（`arXiv:2510.03557`）と並ぶ文脈に位置づけている。[5][6][7] 公式ウェブサイト `pheasant-galaxy.org` では、プロジェクトの解説やPHEASANTの実行結果から生成された可視化映像が公開されている。[3]

## 未確認の詳細事項

`arXiv:2612.04351v1` には `2026 ACM Gordon Bell Prize Finalist` と記載され、SC26の参照番号（`10.1109/SC51908.2026.00007`）が挙げられているものの、引用元資料には同論文がゴードン・ベル賞を受賞したかどうかの記述はなく、独立した第三者によるベンチマークの再現結果や、5.4兆粒子の全生シミュレーションデータセットの一般公開スケジュールも含まれていない。[1][2][3]

## よくある質問

### PHEASANTは従来の天の川銀河モデルと比べて何倍の粒子をシミュレートしていますか？

著者らによると、最大規模の実行では0.22太陽質量分解能で5.4兆粒子に達しており、これは従来の最先端の天の川銀河シミュレーションと比較して約10,000倍の粒子数に相当します。 [1][2]

### 5.4兆粒子を実行したスーパーコンピュータと、毎秒1,440億粒子を達成したスーパーコンピュータはそれぞれどれですか？

OLCFのFrontier（AMD製GPU 37,908基）が最大粒子数となる5.4兆粒子（毎秒1,010億粒子）を実行しました。一方、Aurora（Intel製GPU 60,236基）は4.8兆粒子で最高スループットとなる毎秒1,440億粒子（144 BP/s）を達成し、JSCのJUPITER（NVIDIA製GPU 20,736基）は2.3兆粒子で毎秒1,350億粒子に到達しました。 [2]

### AIサロゲートモデルはどのようにして超新星フィードバックを高速化していますか？

計算負荷の高い短タイムスケールの超新星爆発シミュレーションを毎ステップ直接積分する代わりに、PHEASANTはASURA-FDPS-MLを基盤として学習済みのサロゲート（代理）モデルで超新星フィードバックを近似しており、2024年の研究では計算コストを約75%削減しています。 [3][4]

### PHEASANTにおける「アーキテクチャ非依存（architecture-agnostic）」とはどういう意味ですか？

特定のベンダーのエコシステムに縛られることなく、SYCL、CUDA、HIPソートライブラリ、および最適化されたx86・Arm CPUカーネルを組み合わせることで、異なるGPU・CPUベンダーの環境間で効率的にシミュレーションフレームワークが動作することを意味します。 [2][3]

### PHEASANTの可視化映像や技術的な詳細はどこで閲覧できますか？

可視化映像やプロジェクトの概要は公式サイト pheasant-galaxy.org で公開されており、詳細な技術手法やベンチマーク表はオープンアクセスのarXivプレプリント arXiv:2612.04351v1 に掲載されています。 [2][3]

## 引用できる文

- arXiv:2612.04351v1 における著者報告の実行結果は、Frontier（37,908 GPU）で5.4兆粒子・101 BP/s、Aurora（60,236 GPU）で4.8兆粒子・144 BP/s、JUPITER（20,736 GPU）で2.3兆粒子・135 BP/sに到達した。 [2]
- Aurora上においてFP32重力カーネルは976 PFLOP/sを達成し、同チームの以前の「富岳」ベンチマーク（15 BP/s）と比較して約10倍のスループット向上を示した。 [1][2]
- PHEASANTは、SYCL、CUDA、HIP/hipCUB/rocPRIMツリーソート、およびx86/Arm CPU流体力学計算を用いることで、Intel、AMD、NVIDIAのGPUスーパーコンピュータ上で動作する。 [2][3]
- 基盤となるASURA-FDPS-MLのサロゲートモデルは、同チームの2024年のプレプリント（arXiv:2410.23346）において超新星フィードバックの計算コストを約75%削減した。 [4]

## 年表

- 2024-10: 平島らが arXiv:2410.23346 を公開し、超新星フィードバック向けのASURA-FDPS-MLサロゲートモデリングを導入（計算コストを約75%削減）。 [4]
- 2025-03: より広範なエクサスケール天体物理学の文脈において、SYCL対応GPU SPHフレームワーク「Shamrock」のプレプリント（arXiv:2503.09713）が公開される。 [6]
- 2025-10: 兆粒子規模の宇宙論的流体力学シミュレーションのプレプリント（arXiv:2510.03557）が比較ベンチマークを提供。 [7]
- 2026-12-02: 理化学研究所が主導するチームが arXiv:2612.04351v1 を公開し、最大5.4兆粒子（Frontier）および144 BP/s（Aurora）に達するPHEASANTの実行結果を発表。 [1][2]

## 出典

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. 公開 2026-12-02. https://arxiv.org/abs/2612.04351 (閲覧 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. 公開 2026-12-02. https://arxiv.org/html/2612.04351v1 (閲覧 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (閲覧 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. 公開 2024-10. https://arxiv.org/abs/2410.23346 (閲覧 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. 公開 2024-10. https://arxiv.org/abs/2410.17334 (閲覧 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. 公開 2025-03. https://arxiv.org/abs/2503.09713 (閲覧 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. 公開 2025-10. https://arxiv.org/abs/2510.03557 (閲覧 2026-12-26; tier 2: academic or news)

## このページを引用する

Mimirwiki. "PHEASANT銀河シミュレーション." 版 0c157bd6, 2026-12-26. https://mimirwiki.com/ja/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/ja/wiki/pheasant-simulation](https://mimirwiki.com/ja/wiki/pheasant-simulation)
