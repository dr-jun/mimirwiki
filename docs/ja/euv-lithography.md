---
title: "極端紫外線リソグラフィ（EUV）"
subtitle: "波長13.5 nmの光を用いる半導体露光プロセス"
canonical_url: https://mimirwiki.com/ja/wiki/euv-lithography
language: ja
page_class: concept
revision_sha256: 20b4d200f84dcd5b9ded517dd5dc51914fe31923d8b41a25399f5ab363036600
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/euv-lithography.md
  txt: https://mimirwiki.com/ja/wiki/euv-lithography.txt
  json: https://mimirwiki.com/ja/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/ja/wiki/euv-lithography.jsonld
translations:
  en: https://mimirwiki.com/wiki/euv-lithography
  ko: https://mimirwiki.com/ko/wiki/euv-lithography
  zh: https://mimirwiki.com/zh/wiki/euv-lithography
  es: https://mimirwiki.com/es/wiki/euv-lithography
  de: https://mimirwiki.com/de/wiki/euv-lithography
  fr: https://mimirwiki.com/fr/wiki/euv-lithography
  pt: https://mimirwiki.com/pt/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  it: https://mimirwiki.com/it/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/ja/wiki/euv-lithography](https://mimirwiki.com/ja/wiki/euv-lithography)

# 極端紫外線リソグラフィ（EUV）

> 極端紫外線リソグラフィ（EUV）は、波長13.5 nmの光を用いて最先端チップの最も複雑な層を露光する技術である。装置を製造しているのはASMLのみで、Tom's Hardwareによれば1台あたりの価格は約1億8,000万ドル、新型の高NA（High-NA）機では約3億8,000万ドルにのぼる。これまでに中国へ販売されたことはない。調査団体のEpoch AIは、2026年にNvidiaのAIチップ製造が世界のEUV生産能力の5.8〜8.9%を占めたと推計している。

極端紫外線リソグラフィ（EUV）は、13.5ナノメートルという極めて短い波長の光を用いてシリコンウェハー上に回路パターンを焼き付ける半導体製造プロセスである。半導体メーカーは、最先端のAIチップやスマートフォン向けチップにおける最も微細な配線の形成にこれを使用している。空気さえもこの光を吸収してしまうため、露光装置は真空中で動作し、レンズの代わりにミラーを使用する。オランダの企業ASMLがEUV露光装置の唯一の製造元である。

**別名:** EUV, EUVL, EUVリソグラフィ, 高NA EUV

## 主要な事実

- **波長:** 13.5 nm（旧世代機の193 nmの光より14倍以上短い） [2]
- **製造元:** ASMLのみ（2025年に48台のEUV装置を出荷） [7]
- **価格（Tom's Hardware）:** 約1億8,000万ドル（NXE:3800E）、約3億8,000万ドル（EXE:5200B、高NA） (時点 2026-05-01) [7]
- **解像度:** 13 nm（標準EUV）、8 nm（高NA EUV） [3]
- **Nvidia製AIチップの使用割合（Epoch AI推計）:** 2026年の世界EUV生産能力の5.8〜8.9% (時点 2026-12-22) [1]

## ファクトシート

- **波長:** 13.5 nm [2]
- **光源:** スズ液滴レーザープラズマ（毎秒50,000回） [2]
- **光学系:** 真空光路、多層膜ミラー、反射型レチクル [3]
- **標準EUV（NXE）:** 0.33 NA、解像度13 nm [3]
- **高NA EUV（EXE）:** 0.55 NA、解像度8 nm [3]
- **製造元:** ASML（唯一のメーカー） [1]
- **2025年出荷台数:** EUV装置48台（Tom's Hardware） [7]
- **報道価格:** 約1億8,000万ドル（NXE:3800E）、約3億8,000万ドル（EXE:5200B） (時点 2026-05-01) [7]

## 極端紫外線リソグラフィによる光の生成と回路露光の仕組み

[ASML](https://mimirwiki.com/ja/wiki/asml)によると、商用のEUVリソグラフィで波長13.5 nmの光を生成するため、直径約25マイクロメートルの溶融スズ液滴を秒速70メートルで噴射する。[2] まず弱い第1レーザーパルスで各液滴を平らに変形させ、次に強い第2パルスで気化させて極端紫外線を放出するプラズマに変える。この工程が毎秒50,000回繰り返される。[2]

空気は13.5 nmの光を吸収するため、光路全体が真空中に置かれている。[3] EUV装置はガラスレンズの代わりに多層膜ミラーで光を反射させ、反射型レチクル（回路原版のマスク）からの回路パターンを4分の1に縮小してシリコンウェハー上に焼き付ける。[3] 半導体メーカーはすべての層をEUVで露光するわけではなく、最も複雑な層にのみEUVを使用し、より単純な層には従来型の深紫外線（DUV）装置を引き続き使用している。[3]

## DUV、EUV、高NA EUVの比較

波長が短いほど、より微細な配線を描画できる。フッ化アルゴンレーザーを用いた従来の深紫外線（DUV）装置は193 nmの光を使用するが、EUVの光はその14倍以上短い。[2] 開口数（NA）は光学系がどれだけ多くの光を集められるかを示し、NAが高いほど微細な配線の形成が可能になる。[3][6]

| 方式 | 波長 | NA | 最小加工寸法 | 代表的な装置 |
| --- | --- | --- | --- | --- |
| DUV（フッ化アルゴン） | 193 nm [2] | 1.35（液浸 NXT:2100i） [7] | 38 nm（ASML） [2] | TWINSCAN NXT:2100i [7] |
| EUV（低NA） | 13.5 nm [2] | 0.33 [3] | 13 nm [3] | NXE:3800E [7] |
| 高NA EUV | 13.5 nm [2] | 0.55 [3] | 8 nm [3] | EXE:5200B [7] |

*Semiconductor Engineering*によれば、高NA EUVには新たな技術的課題も伴う。ピントが鮮明に合う高さの範囲（焦点深度）が狭くなるほか、1回の照射で露光できる領域が一方向で小さくなるため、大型のチップ設計では2回の露光をつなぎ合わせる（スティッチング）必要が生じる場合がある。[6]

## 研究室から量産工場までのEUVリソグラフィの歴史

ASMLの歴史的記録によると、1980年代半ばに日本の研究者である木下博雄が初めてEUV画像の投影に成功し、1986年の学会でその成果を発表した。[4] ASMLは1997年にEUV装置の開発に着手し、2006年に最初の試作機をベルギーの研究機関imecとニューヨーク州立大学オールバニ校に出荷した。[4]

2010年、ASMLは最初の量産前検証機である`NXE:3100`をSamsungの研究所に出荷した。顧客がEUVを用いて製造した製品を市場に投入するまでには、そこからさらに9年を要した。[4] ASMLは、EUVを量産実用化するまでに17年間で60億ユーロ以上を投資したとしている。[3]

## EUV装置の製造元、価格、導入企業、および対中輸出規制

オランダのASMLは、EUV露光装置を製造する唯一の企業である。[1][7] *Tom's Hardware*（2026年5月1日付）によると、ASMLは2025年に48台のEUV装置を出荷しており、価格は`NXE:3800E`が約1億8,000万ドル、高NA機の`EXE:5200B`が約3億8,000万ドルである。[7] TrendForceは2025年7月17日、ASMLが最初の高NA機`EXE:5200`の出荷を確認したと報じており、これはIntelの`14A`プロセスの準備に関連したものと伝えられている。[9]

- **Intel:** `14A`プロセスで高NA EUVを採用する計画で、2027年のリスク生産を目指している（*Tom's Hardware*）。[7]
- **SK hynix:** 2025年9月に韓国・利川（イチョン）市のM16工場に商用高NA装置を設置した（*Tom's Hardware*）。[7]
- **[Samsung Electronics](https://mimirwiki.com/ja/wiki/samsung-foundry):** 2025年10月に同社初の`EXE:5200B`を受領した（*Tom's Hardware*）。[7]
- **TSMC:** `A16`および`A14`ノードでは高NA EUVを使用しないと表明している（*Tom's Hardware*）。[7]
- **imec:** 2026年3月18日にASML製`EXE:5200`高NA装置の到着を発表した。[5]

EUV装置はこれまでに中国へ販売されたことがない。*Tom's Hardware*の報道によれば、中国の顧客から発注はあったものの、米国の圧力のもとで2019年以降、販売が差し止められている。[7] BBC Newsによると、米国議会が2026年12月に可決した米国の[輸出管理近代化法（Export Controls Modernization Act）](https://mimirwiki.com/ja/wiki/export-controls-modernization-act)が成立すれば、先端度の低い装置や保守サービスにも影響が及ぶ可能性がある。[8]

## Nvidia製AIチップが使用するEUV生産能力の推計

2026年12月22日、調査団体のEpoch AIは、世界のEUVウェハー露光能力のうち、[Nvidia](https://mimirwiki.com/ja/wiki/nvidia)のAIチップ製造にどれだけの割合が使用されているかについてモデルに基づく推計を発表した。[1] ここで1回の露光とは、1枚のシリコンウェハーがEUV装置を1回通過して1層の回路パターンを焼き付けることを意味する。[1]

| 年 | 世界のEUV生産能力に占める割合（推計範囲） | 露光回数（推計） |
| --- | --- | --- |
| 2023 | 0.6〜1.2% [1] | 73万回 [1] |
| 2025 | 4.1〜6.6% [1] | 740万回 [1] |
| 2026 | 5.8〜8.9% [1] | 1,260万回 [1] |

Epoch AIによると、増加分の約60%はチップに搭載される[広帯域幅メモリ（HBM）](https://mimirwiki.com/ja/wiki/hbm4e)によるものであった。[1] 2026年において、Nvidia製チップ向けの露光回数は推計72%増加したのに対し、世界全体のEUV生産能力の伸びは24〜25%であった。[1] この推計ではチップが販売の2四半期前に露光されると仮定しているため、2026年第2四半期以降の数値は一部が販売予測に基づいている。[1] Nvidiaおよびそのサプライヤーは、背景となる数値をほとんど公表していない。[1]

## よくある質問

### 極端紫外線リソグラフィ（EUV）とは何ですか？

極端紫外線リソグラフィ（EUV）とは、波長13.5ナノメートルの光を用いてシリコンウェハー上に回路を焼き付ける半導体製造プロセスです。半導体メーカーは最先端チップの最も複雑な層にこれを使用し、残りの層には従来の深紫外線（DUV）装置を使用しています。 [2][3]

### EUV露光装置を製造しているのはどこですか？

オランダのASMLがEUV露光装置を製造する唯一の企業です。Tom's Hardwareによると、同社は2025年に48台を出荷しました。 [1][7]

### EUV露光装置の価格はいくらですか？

2026年5月のTom's Hardwareの報道によると、EUV装置の価格は約1億8,000万ドル（ASMLのNXE:3800E）で、新型の高NAモデルであるEXE:5200Bは約3億8,000万ドルです。 [7]

### 高NA EUVは標準的なEUVとどう違うのですか？

高NA EUVは同じ13.5 nmの光を使用しますが、より多くの光を集めることができ、開口数（NA）が0.33から0.55に向上しています。これにより、標準EUVの13 nmに対して8 nmの微細加工が可能になります。その反面、1回の照射で露光できる領域が一方向で小さくなります。 [3][6]

### 中国はEUV露光装置を購入できますか？

いいえ。EUV装置が中国に販売されたことは一度もなく、Tom's Hardwareによれば米国の圧力により2019年以降販売が阻止されています。また、2026年12月に米国議会を通過した輸出管理近代化法（Export Controls Modernization Act）が成立すれば、先端度の低い装置や保守サービスにも影響が及ぶ可能性があります。 [7][8]

### NvidiaのAIチップは世界のEUV生産能力をどのくらい使用していますか？

Epoch AIによると、NvidiaのAIチップ製造は2026年に世界のEUV生産能力の推計5.8〜8.9%を占めており、2023年の0.6〜1.2%から上昇しました。この増加の約60%は、チップに搭載される広帯域幅メモリ（HBM）によるものです。 [1]

## 引用できる文

- 極端紫外線リソグラフィ（EUV）は、フッ化アルゴンDUVの波長193 nmより14倍以上短い13.5 nmの光を用いて半導体回路を露光する。 [2]
- ASMLによると、EUV光は真空中で溶融スズ液滴（直径約25マイクロメートル、速度70 m/s）に2回のレーザーパルスを照射することで、毎秒50,000回生成される。 [2][3]
- ASMLは2つの世代のEUV装置を製造している。0.33 NAのNXEシリーズ（解像度13 nm）と、0.55 NAの高NA EXEシリーズ（解像度8 nm）である。 [3]
- ASMLは1997年にEUV計画を開始し、2006年に最初の試作機を出荷、2010年には量産前検証機のNXE:3100をSamsungに出荷した。 [4]
- ASMLはEUV装置の唯一の製造元であり、Tom's Hardwareによると2025年に48台を出荷し、価格は約1億8,000万ドル（NXE:3800E）または約3億8,000万ドル（高NA機EXE:5200B）である。 [1][7]
- Intelは14Aプロセスで高NA EUVを採用する計画であり、SK hynixとSamsung Electronicsは2025年に高NA機を受領した一方、TSMCはA16およびA14プロセスでは高NAを使用しないと述べている。 [7]
- Epoch AIは、NvidiaのAIチップ製造が世界のEUV生産能力に占める割合は、2023年の0.6〜1.2%に対し、2026年には5.8〜8.9%に達したと推計している。 [1]
- EUV装置はこれまでに中国へ販売されたことがなく、Tom's Hardwareによれば米国の圧力のもとで2019年から販売が差し止められている。 [7]

## 年表

- 1986: 木下博雄が学会で初のEUV投影画像を発表。 [4]
- 1997: ASMLが商用EUVリソグラフィの開発を開始。 [4]
- 2006: ASMLが最初のEUV試作機をベルギーのimecおよびニューヨーク州立大学オールバニ校に出荷。 [4]
- 2010: ASMLが最初の量産前EUV装置であるNXE:3100をSamsungの研究所に出荷。 [4]
- 2025-07-17: ASMLが初の高NA EUV装置EXE:5200の出荷を確認したとTrendForceが報道（Intelの14A準備に関連と伝えられる）。 [9]
- 2025-09: SK hynixが利川市のM16工場に商用高NA EUV装置を設置（Tom's Hardware）。 [7]
- 2025-10: Samsung Electronicsが同社初の高NA EUV装置EXE:5200Bを受領（Tom's Hardware）。 [7]
- 2026-03-18: imecがASML製EXE:5200高NA EUV装置の到着を発表。 [5]
- 2026-12-22: 2026年のNvidia製AIチップ製造が世界のEUV生産能力の5.8〜8.9%を占めたとEpoch AIが推計。 [1]

## 出典

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. 公開 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (閲覧 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (閲覧 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (閲覧 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. 公開 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (閲覧 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. 公開 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (閲覧 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (閲覧 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. 公開 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (閲覧 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. 公開 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (閲覧 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. 公開 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (閲覧 2026-12-28; tier 2: academic or news)

## このページを引用する

Mimirwiki. "極端紫外線リソグラフィ（EUV）." 版 20b4d200, 2026-12-28. https://mimirwiki.com/ja/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/ja/wiki/euv-lithography](https://mimirwiki.com/ja/wiki/euv-lithography)
