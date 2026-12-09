---
title: "SiPearl Rhea1"
subtitle: "SiPearlが設計した、HPCおよびデジタル主権を重視するデータセンター向けの欧州製80コアArm Neoverse V1サーバーCPU"
canonical_url: https://mimirwiki.com/ja/wiki/sipearl-rhea1
language: ja
page_class: entity
revision_sha256: 476e95984a18445cce219309d73b5482498f4345a19b55d5fa9dd49fa2bb0935
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/ja/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/ja/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/ja/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/ja/wiki/sipearl-rhea1](https://mimirwiki.com/ja/wiki/sipearl-rhea1)

# SiPearl Rhea1

> SiPearl Rhea1は欧州の第1世代高性能サーバーCPUで、TSMCのN6プロセスで製造される。610億個のトランジスタ、80基のArm Neoverse V1コア、4基のパッケージ内HBMスタック、4チャネルのDDR5、104レーンのPCIe Gen5を備える。2026年9月にSiPearlは欧州のスーパーコンピューターJUPITERへの組み込み用として初回分をBullに納入した。同年12月3日には、オランダの新興企業Axelera AIと共同で、Rhea1と4基のEuropa PCIe AIアクセラレーターを組み合わせた、欧州のデジタル主権を重視するAIサーバーを公開した。

SiPearl Rhea1は、フランスのファブレス半導体企業SiPearlが欧州プロセッサー・イニシアチブ（European Processor Initiative、EPI）の枠組みで、エクサスケールのスーパーコンピューティングとデジタル主権を重視するAIデータセンター向けに設計した、Arm Neoverse V1コアを80基搭載するサーバー用中央演算処理装置（CPU）である。

**別名:** Rhea1, RHEA1, SiPearl Rhea1 CPU

## 主要な事実

- **設計元:** SiPearl（フランス、EPIプロジェクト） [6]
- **アーキテクチャ／コア:** Arm Neoverse V1 × 80（ARMv8.4、256ビットSVEユニット × 2） [4]
- **製造プロセス／トランジスタ数:** TSMC N6／610億個 [4]
- **メモリとI/O:** HBMスタック4基、DDR5 4チャネル、PCIe Gen5 104レーン [4]
- **2026年の導入事例:** JUPITER（Bull、2026年9月）、Axelera AIとの共同サーバー（2026年12月） (時点 2026-12-03) [2]

## ファクトシート

- **設計元:** SiPearl（2019年6月設立） [6]
- **開発の枠組み:** 欧州プロセッサー・イニシアチブ（European Processor Initiative、EPI） [4]
- **プロセスノード:** TSMC N6（トランジスタ610億個） [4]
- **CPUコア／命令セットアーキテクチャ:** Arm Neoverse V1 × 80（ARMv8.4＋SVE） [4]
- **キャッシュ階層:** コア当たりL1 64 KB、L2 1 MB、システムレベルキャッシュ（SLC）80 MB（CMN-700） [4]
- **メモリサブシステム:** パッケージ内HBMスタック4基、DDR5 4チャネル [4]
- **I/O接続:** PCIe Gen5 104レーン [4]
- **最初のHPC導入先:** スーパーコンピューターJUPITER（Bull経由、2026年9月） [2]

## SiPearl Rhea1のマイクロアーキテクチャと階層型メモリ設計

Rhea1は、フランスのファブレス半導体企業SiPearlが、2020年4月にArmとライセンス契約を結んだ後、欧州連合（EU）が支援する欧州プロセッサー・イニシアチブ（EPI）の枠組みで開発した。TSMCのN6プロセスで製造され、610億個のトランジスタを集積する。[4][6] ARMv8.4命令セットを実装するArm Neoverse V1コアを80基搭載する。各コアには256ビットのスケーラブルベクトル拡張（Scalable Vector Extension、SVE）ユニットが2基あり、科学シミュレーション向けのFP64／FP32と、AIワークロード向けのBF16／INT8に対応する。[4]

各コアは64 KBのL1キャッシュと1 MBの専用L2キャッシュを備え、Arm CoreLink CMN-700メッシュを介して80 MBのシステムレベルキャッシュに接続される。[4] メモリ帯域幅とメモリ容量のいずれが制約となるワークロードにも対応するため、Rhea1はパッケージ内に4基の広帯域メモリ（High Bandwidth Memory、HBM）スタックを搭載し、4チャネルのDDR5（各チャネル最大2枚のDIMM）を備える。また、アクセラレーター、ネットワーク機器、ストレージの接続用にPCIe Gen5を104レーン備える。[4]

## 欧州のスーパーコンピューターJUPITER向けにBullへ納入

SiPearlは2026年5月にRhea1の実チップの初期動作確認（シリコン・ブリングアップ）を発表し、同社の技術者が10月にその詳細を公表した。Atosグループ傘下のBullは2026年9月22日、欧州で稼働中のスーパーコンピューターとして最高速のJUPITERに組み込むため、SiPearlから初回分のRhea1 CPUの納入を受けたと発表した。[2][4][5]

JUPITERのような高性能計算（HPC）システムでは、Rhea1は広いメモリ帯域幅を持つホスト兼演算プロセッサーとして機能し、数値流体力学や気象モデリングなど、メモリアクセスの多い科学計算プログラムに適している。[2][4]

## Axelera AIと共同公開した欧州のデジタル主権を重視するAIサーバー（2026年12月）

2026年12月3日、SiPearlとオランダの半導体スタートアップAxelera AIは、パリのエリゼ宮で開催されたTech Creators Summitで、SiPearlのRhea1 CPUとAxelera AIのEuropa PCIe AIアクセラレーターを組み合わせた、欧州のデジタル主権を重視するAIサーバーを公開した。[1][7]

この構成では、欧州で設計された汎用ホストCPUであるRhea1がシステム全体の制御、メモリ、PCIe Gen5の104本のI/Oレーンを管理し、個別に搭載された45 WのEuropa PCIeアクセラレーター4基がAI推論に特化した処理を担う。[4][7] The Registerは、この協業が欧州の政府機関、研究機関、企業に対し、米国で設計されたAIサーバー向け半導体の代替となる選択肢の提供を目指すものだと報じた。同誌はまた、Europaを低消費電力の推論用チップと位置づけ、ハイパースケール環境での学習に使われる最上位GPUとは直接競合しないと評した。[7]

## 商用展開の範囲と未確認のベンチマーク

Rhea1の実チップの初期動作確認、JUPITER向けのBullへの初回納入、Axelera AIとの共同サーバーの発表は確認されている。より広範な商用展開は初期段階にある。[1][2][4] 2026年12月6日時点で、SiPearlとAxelera AIの共同サーバーの量産規模、出荷対象地域、価格、および独立した第三者によるRhea1搭載システムの性能・消費電力ベンチマークは確認されていない。[1][7]

## よくある質問

### 新しいサーバーでは、SiPearl Rhea1 CPUとAxelera AIのアクセラレーターがどのように処理を分担するのか？

80コアのArmホストCPUであるRhea1がシステムメモリ（HBMとDDR5）、ワークロード、PCIe Gen5の104レーンを管理し、45 WのAxelera AI Europa PCIeアクセラレーター4基がAI推論に特化した演算を引き受ける。 [4][7]

### Rhea1のスーパーコンピューターJUPITERへの導入と、AIサーバーにはどのような関係があるのか？

両者とも欧州で設計された同じサーバー用プロセッサーRhea1を使用する。Bullは2026年9月に、JUPITERのHPCシステムに組み込むためにRhea1 CPUの初回納入分を受領した。同年12月3日に公開されたサーバーは、Rhea1とAxelera AIのアクセラレーターを組み合わせ、デジタル主権を重視する企業や公共部門のAI処理に対応する。 [1][2][7]

### Rhea1はなぜHBMとDDR5の両方を搭載するのか？

パッケージ内の4基のHBMスタックは、気象モデリングや流体力学など、メモリ性能が制約となるHPC処理に広い帯域幅を提供する。4チャネルのDDR5は、大規模なデータセットや遅延に敏感なワークロードに対応するための大容量メモリを提供する。 [4]

### 独立した性能ベンチマークや量産規模は公表されているか？

2026年12月6日時点で、独立した性能・消費電力の検証結果、サーバーの量産規模、商用出荷のスケジュールはいずれも公表されていない。 [7]

## 引用できる文

- SiPearl Rhea1は、欧州プロセッサー・イニシアチブの枠組みで開発された、80基のArm Neoverse V1コアを搭載するサーバーCPUである。TSMCのN6プロセスで製造され、610億個のトランジスタを集積する。 [4][6]
- Rhea1はパッケージ内に4基のHBMスタックを搭載し、4チャネルのDDR5メモリ、80 MBのシステムレベルキャッシュ、コア当たり2基の256ビットSVEユニット、PCIe Gen5の104レーンを備える。 [4]
- 2026年9月22日、Bullは欧州のスーパーコンピューターJUPITERへの組み込み用として、SiPearl Rhea1 CPUの初回納入分を受領したことを確認した。 [2]
- 2026年12月3日、SiPearlとAxelera AIは、Rhea1 CPUと4基のEuropa PCIe AIアクセラレーターを組み合わせた、欧州のデジタル主権を重視するAIサーバーを発表した。 [1][7]
- 2026年12月6日時点で、AIサーバーの量産規模、出荷対象地域、独立した性能・消費電力ベンチマークは確認されていない。 [7]

## 年表

- 2019-06-01: Philippe Nottonが、欧州プロセッサー・イニシアチブ（EPI）の成果を商用化するため、フランスでSiPearlを設立。 [6]
- 2020-04-01: SiPearlがRhea1の設計に向け、Neoverse V1プラットフォームのライセンス契約をArmと締結。 [6]
- 2026-05-01: SiPearlがRhea1プロセッサーの実チップの初期動作確認を発表。 [5]
- 2026-09-22: Bullが、欧州のスーパーコンピューターJUPITERへの組み込み用としてSiPearl Rhea1 CPUの初回納入分を受領したと発表。 [2]
- 2026-12-03: SiPearlとAxelera AIがパリで、Rhea1 CPUとEuropa AIアクセラレーターを組み合わせた、欧州のデジタル主権を重視するAIサーバーを公開。 [1][7]

## 出典

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. 公開 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (閲覧 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). 公開 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (閲覧 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. 公開 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (閲覧 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. 公開 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (閲覧 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. 公開 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (閲覧 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. 公開 2026-08-04. https://sipearl.com/european-processor (閲覧 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. 公開 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (閲覧 2026-12-06; tier 2: academic or news)

## このページを引用する

Mimirwiki. "SiPearl Rhea1." 版 476e9598, 2026-12-06. https://mimirwiki.com/ja/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/ja/wiki/sipearl-rhea1](https://mimirwiki.com/ja/wiki/sipearl-rhea1)
