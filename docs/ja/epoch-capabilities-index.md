---
title: "エポック能力指数（Epoch Capabilities Index, ECI）"
subtitle: "50種類以上のAIベンチマークを統合し、モデルの能力の推移を経時的に追跡するEpoch AIの複合スケール"
canonical_url: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
language: ja
page_class: concept
revision_sha256: 712ab82b9ef18ce6ea3cd6097ee32e210e8168647fa4f635d9ded2f6deaf3502
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/ja/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/ja/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/ja/wiki/epoch-capabilities-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/epoch-capabilities-index
  ko: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
  zh: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
  es: https://mimirwiki.com/es/wiki/epoch-capabilities-index
  de: https://mimirwiki.com/de/wiki/epoch-capabilities-index
  fr: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
  pt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  it: https://mimirwiki.com/it/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/ja/wiki/epoch-capabilities-index](https://mimirwiki.com/ja/wiki/epoch-capabilities-index)

# エポック能力指数（Epoch Capabilities Index, ECI）

> エポック能力指数（Epoch Capabilities Index, ECI）は、0から1のスケールを持つ50種類以上のベンチマークを基にEpoch AIが開発した指標であり、モデル間の評価の統計的な重複を利用して広範なAI能力を推定する。スケールはClaude 3.5 Sonnet = 130、GPT-5 = 150を基準値（アンカー）としている。Epoch AIは、絶対値そのものに単独の意味はなく、2026年12月21日のアップデートのような再適合（リフィット）の際にスコアが変動し得ると注意を促している。この再適合を用いた2026年12月22日の分析において、Epoch AIはパラメータ数400億（40B）未満の主要なオープンウェイトモデルがフロンティアモデルのトレンドから平均11.2か月遅れており（90%信頼区間：9.8〜12.2か月）、その差は2024年1月の6.3か月から2026年12月には16.2か月へと拡大したと推定した。このクラスではMuse Glimmer 1.5（30B）がECI 156.3で首位に立ち、現在のトレンドが続けばノートPC規模のオープンモデルが2027年半ば頃（90%信頼区間：2027年5月〜11月）にClaude Fable 5水準の性能へ到達すると予測している。

エポック能力指数（Epoch Capabilities Index, ECI）は、非営利研究機関であるEpoch AIが開発した複合的な能力指標である。50種類以上の個別の人工知能（AI）ベンチマークのスコアを単一の線形スケールに統合することで、個々のテストが飽和（頭打ち）した後でもモデル同士を比較できるように設計されている。

**別名:** ECI, Epoch AI ECI

## 主要な事実

- **開発元:** Epoch AI（非営利研究機関） [5]
- **構成ベンチマーク:** 0〜1スケールの個別ベンチマーク50種類以上 [1]
- **スケールの基準値:** Claude 3.5 Sonnet = 130、GPT-5 = 150 [2]
- **40B未満オープンウェイトの平均遅延:** 11.2か月（90%信頼区間：9.8〜12.2） (時点 2026-12-22) [4]
- **40B未満オープンモデルの最高スコア:** Muse Glimmer 1.5（30B）、ECI 156.3 (時点 2026-12-22) [4]

## ファクトシート

- **正式名称:** エポック能力指数（Epoch Capabilities Index, ECI） [1]
- **開発元:** Epoch AI [1]
- **ベンチマーク数:** 50種類以上（0〜1スケール） [1]
- **基準値（アンカー）:** Claude 3.5 Sonnet = 130、GPT-5 = 150 [2]
- **最小データ要件:** 4ベンチマーク（総合）／正規化後5%〜95%の範囲で2ベンチマーク（分野別） [3]
- **分野別指数:** 数学、ソフトウェア工学、サイバー [7]
- **2026年12月時点の総合首位:** GPT-Ada、ECI 177.4（2026年12月21日再適合） (時点 2026-12-22) [4]
- **2026年12月時点の40B未満オープン首位:** Muse Glimmer 1.5（30B）、ECI 156.3 (時点 2026-12-22) [4]

## 概要と起源

**エポック能力指数（Epoch Capabilities Index, ECI）**は、AIの進歩、スケーリング、および社会的影響を研究するデータ重視の非営利研究機関**Epoch AI**によって構築された複合指標である。[1][5] Epoch AIは、一般知能テストと同様の理念の下、多様なタスクにわたる広範な基礎能力を要約するためにECIを開発した。これにより、個々のベンチマークが飽和状態に達した後でも、研究者は長期的な時間軸でAIの進歩を追跡することができる。[1][2]

技術的な基盤は、Google DeepMindが資金を提供し、同社のAGI安全性・アライメント（AGI Safety & Alignment）チームの研究者らと共同執筆された報告書および論文『*A Rosetta Stone for AI Benchmarks*』において確立された。[1] なおEpoch AIは、ECI自体は同組織が完全な権利を保有する独立したプロダクトであると明記している。[1] 基盤となるコードリポジトリとダウンロード可能なCSVデータセット（モデルのスコアおよびベンチマーク結果、2026年12月27日更新）の双方が、Epoch AIの公式ウェブサイト上で一般公開されている。[1][3]

## 算出手法とECIスコアの読み方

ECIは、0から1のスケールで採点される50種類以上の個別のベンチマーク結果を統合する。複数のテストで評価が重複するモデルのデータから各ベンチマークの相対的な難易度を統計的に推論し、より多くのシグナル（識別情報）を持つベンチマークに大きな重みを割り当てる。[1][2][7] 0から1のスケールという要件があるため、WebDev Arenaのようなイロレーティング（Elo）ベースのアリーナ評価は総合モデルの適合（フィット）から除外されている。[7] Epoch AIは、総合ECIへの掲載要件として少なくとも4つのベンチマーク評価があることを求めており、分野別ECIについては当該分野内の少なくとも2つのベンチマークで（正規化後に）5%から95%の間のスコアを獲得していることを条件としている。[3]

Epoch AIは、算出された生の推定値を**Claude 3.5 Sonnet = 130**および**GPT-5 = 150**となるように再スケーリングしており、（イロレーティングと同様に）上限は設けられていない。[2][3] スコアを解釈する上での主な指針は以下の通りである。

- **相対比較のみに有効：** Epoch AIは、ECIの絶対値そのものには単独での意味はなく、モデル間の比較にのみ用いられるべきであると述べている。同様に、傾き（進歩速度）の絶対値にも意味はないが、傾きの相対的な変化は進歩の加速または減速を示す。[2]
- **線形な指数と非線形な実世界単位：** 指数自体は線形になるよう設計されている（100から110への10ポイントの上昇は、140から150への上昇と同じモデルスケール上のステップを表す）が、下流の実世界における諸量がECI単位に対して線形であるとは限らない。ECIの公開時点では、5ポイントの上昇はMETRの時間軸（タイムホライズン）がおよそ2倍になることに相当していた。[2]
- **分野別ECIスコア：** **数学（Math）**、**ソフトウェア工学（Software Engineering）**、およびその他の標準的な分野別指数については、総合適合から得られたベンチマークの難易度と傾きのパラメータを再利用し、モデルの能力パラメータのみを再適合している。[3][7] 一方、**サイバーECI（Cyber ECI）**は総合ECIに含まれないサイバー分野特有のベンチマークを組み込んでおり、更新頻度も低いため、異なる方法で構築されている。[3]

独立系のベンチマークディレクトリである**evals.report**は、他のリーダーボードと並べて比較できるようECIスコアを集約している。同サイトのスナップショットは適合バージョンの違いによる影響を如実に示しており、例えばGPT-5.5 Proのスコアとして、2026年12月21日の再適合値である163.0ではなく、それ以前の数値である159.3が掲載されている。[4][6]

## ノートPC規模のオープンウェイトモデルに関する2026年12月の分析

**2026年12月22日**、Epoch AIの研究者エイブリー・イェン（Avery Yen）は、**パラメータ数400億（40B）未満のオープンウェイトモデル**（メモリ48GBのMacBook Pro上でローカル実行できる規模）が、ECIにおいて総合的なフロンティアモデルの性能にどれほど速く追いつくかを検証するデータインサイト（Data Insight）を発表した。[4] 2024年1月以降の期間全体を通じて、40B未満の主要なオープンウェイトモデルがフロンティアのトレンドと同じECI水準に到達するまでには、**平均して11.2か月の遅れ**（90%信頼区間：9.8〜12.2か月）があった。[4]

| 指標（2026年12月21日再適合） | フロンティアモデル | オープンウェイトモデル（40B未満） | 備考 |
| --- | --- | --- | --- |
| **年間ECI成長率** | **17.2 ポイント/年**（90%信頼区間：16.6-17.8） | **約13.5 ポイント/年**（90%信頼区間：10.9-14.9） | 40B未満は記録更新モデルが少なく不確実性が拡大 [4] |
| **フロンティアトレンドに対する遅れ** | 基準（ベースライン） | **6.3か月**（2024年1月）から**16.2か月**（2026年12月） | 平均11.2か月（90%信頼区間：9.8-12.2） [4] |
| **最高ECI記録保持モデル（2026年12月）** | **GPT-Ada**：177.4（2026年12月21日） | **Muse Glimmer 1.5**（30B）：**156.3**（2026年12月18日） | Claude Opus 4.6およびGemini 3.1 Pro（2026年2月）に近い水準 [4] |

2026年12月21日時点の定点比較では、タスクの種類によって進歩の度合いに顕著な乖離が見られた。[4]

- **エージェント型コーディングとSTEM推論：** 小規模なオープンモデルは、**Terminal-Bench 4.1**、**FrontierCode 2.0**、および**CritPt v2**において約**5〜7か月**の遅れにとどまった。[4] ただしEpoch AIは注意点として、**FrontierCode 2.0**では対象期間の複数のフロンティアモデルのスコアが欠けていたこと（そのためこの差は下限値となる）、また**CritPt v2**（Muse Glimmer 1.5が62.0%を記録し、Qwen4 35B-A3Bを上回った）では2026年12月22日時点で対応期間のフロンティアモデルのスコアが公表されていなかったことを挙げている。[4]
- **オフラインの事実想起：** **SimpleQA Verified**において、小規模なオープンモデルは約**28か月**遅れており、推論手法よりもパラメータ数に強く依存するスケーリング特性が反映された。[4]

2026年における40B未満カテゴリーの歴代首位モデルは、Google DeepMindの**Gemma**（Gemma 4 31B IT、ECI 145.9）、アリババ（Alibaba）の**Qwen**（Qwen 3.8 27B、150.7）、Thinking Machinesの**Inkling Mini**（Inkling 2 Mini、151.0）、そしてMeta AIの**Muse Glimmer**（Muse Glimmer 1.5、156.3）という4つの研究所からのみ輩出された。[4] 同じ48GBノートPCクラスにおいて適合されたトレンドが維持された場合、オープンモデルは**2027年半ば**頃（90%信頼区間：**2027年5月〜11月**）に**Claude Fable 5**（ECI 163.6）に匹敵する可能性があるとEpoch AIは推定している。[4]

## 限界、再適合、および比較可能性

Epoch AIおよび独立した観察者は、ECIを用いてモデルを評価する際の構造的な限界をいくつか指摘している。[2][7]

- **再適合によるドリフトと適合間の比較不可能性：** ECIはベンチマークの難易度とモデルの能力を同時に適合（共同推定）するため、新しいデータの追加や再適合（リフィット）を行うと、新たなテスト結果がないモデルであっても過去のスコアが変動する。[7] **2026年12月21日のECI再適合**によるスコアは、再適合前のスナップショットと1対1で直接比較することはできず、Claude 3.5 Sonnet（130）およびGPT-5（150）という基準値自体も将来的に見直される可能性がある。[2][4]
- **特化型モデルの死角：** 狭い専門領域向けに調整されたモデルは、特定の専門タスクで高い性能を発揮していても、広範な複合指標では低いスコアになる場合がある。[7]
- **選択バイアスとベンチマーク最適化：** 開発者が有利なスコアのみを報告したり、人気のあるテストに合わせてモデルを最適化したりすることがある。Epoch AIはこのバイアスを軽減するために独自の評価を取り入れているが、ある程度の過大評価が残る可能性はある。[7]
- **将来予測におけるハードウェアとデータの前提：** Claude Fable 5水準のノートPC向けオープンモデルが2027年半ばに登場するという予測は、48GBのノートPCが引き続き40B未満のモデルを収容するという前提に基づいている。メモリ効率、量子化技術、あるいはノートPCのRAM容量に変化が生じれば、その時期は前後し得る。[4]

## よくある質問

### エポック能力指数（ECI）とは何ですか？

ECIはEpoch AIが開発した複合的なAI能力スコアであり、50種類以上の個別のベンチマーク結果を単一の線形スケールに統合することで、個々のベンチマークが飽和していく中でも長期にわたってモデルを比較できるようにした指標です。 [1][2]

### ECIのスコアスケールはどのように基準付けられており、上限スコアはありますか？

Epoch AIは生のスコアを再スケーリングし、Claude 3.5 Sonnetが130、GPT-5が150となるように設定しており、（イロレーティングと同様に）上限はありません。絶対的な数値そのものに単独の意味はなく、同一の適合（フィット）内にあるモデル同士を比較することのみを目的としています。 [2][3]

### 2026年12月21日のECI再適合の前後のスコアを直接比較することはできますか？

いいえ、できません。ECIは含まれるすべてのデータにわたってモデルの能力とベンチマークの難易度を同時に適合させるため、モデル自体のベンチマーク結果に変化がなくても、再適合によって既存のスコアが変動します。そのため、再適合前と再適合後の数値を直接比較すべきではありません。 [4][7]

### Epoch AIによると、ノートPC規模のオープンウェイトモデルはフロンティアモデルからどの程度遅れていますか？

2026年12月22日の分析（12月21日再適合版を使用）において、Epoch AIはパラメータ数400億（40B）未満の主要なオープンウェイトモデルがフロンティアのトレンドから平均11.2か月遅れており（90%信頼区間：9.8〜12.2か月）、その差は2024年1月の6.3か月から2026年12月には16.2か月へと拡大したと報告しています。エージェント型コーディングやSTEMテストでの遅れは約5〜7か月でしたが、オフラインの事実想起（SimpleQA Verified）では約28か月の遅れがありました。 [4]

### ノートPC規模のオープンモデルがClaude Fable 5の性能に到達するのはいつ頃と予測されていますか？

現在のトレンドと48GBクラスのノートPCハードウェア環境が同等に推移すると仮定した場合、パラメータ数400億未満のオープンウェイトモデルは2027年半ば頃（90%信頼区間：2027年5月〜11月）にClaude Fable 5（ECI 163.6）に匹敵する性能に達するとEpoch AIは予測しています。 [4]

### ECIのデータセットやコードは一般公開されていますか？

はい。Epoch AIはECIのモデルスコアとベンチマーク結果をダウンロード可能なCSVファイルとして公開しており、総合スコアおよび分野別スコアのインタラクティブな表示機能とともに、公開コードリポジトリを維持・管理しています。 [1][3]

## 引用できる文

- エポック能力指数（ECI）は、0から1のスケールを持つ50種類以上の個別のAIベンチマークのスコアを単一の線形スケールに統合する。 [1][7]
- ECIは論文『A Rosetta Stone for AI Benchmarks』（Google DeepMindが資金提供し、同社のAGI Safety & Alignmentの研究者らと共同執筆）から発展したが、ECI自体はEpoch AIの独立したプロダクトである。 [1]
- Epoch AIはECIスコアの基準値をClaude 3.5 Sonnet = 130、GPT-5 = 150に設定しており、最高スコアの上限はない。公開時点では、5ポイントの上昇はMETRの時間軸がおよそ2倍になることに相当していた。 [2][3]
- 2026年12月21日のECI再適合時点で、Epoch AIはパラメータ数40B未満のオープンウェイトモデルがフロンティアモデルから平均11.2か月遅れており（90%信頼区間：9.8〜12.2）、その差は6.3か月（2024年1月）から16.2か月（2026年12月）に拡大したと推定した。 [4]
- 年間のECI成長率は、フロンティアモデルで年間17.2ポイント（90%信頼区間：16.6〜17.8）と推定されたのに対し、40B未満のオープンウェイトモデルでは年間約13.5ポイント（90%信頼区間：10.9〜14.9）であった。 [4]
- Muse Glimmer 1.5（30B、2026年12月18日公開）はECI 156.3を達成し、2026年12月22日時点でパラメータ数40B未満のオープンウェイトモデルの中で最高スコアを記録した。 [4]
- 小規模なオープンモデルは、Terminal-Bench 4.1、FrontierCode 2.0、およびCritPt v2では約5〜7か月の遅れであった一方、SimpleQA Verifiedでは約28か月の遅れをとっていた。 [4]
- 適合されたトレンドが維持されれば、ノートPC規模のオープンモデルは2027年半ば頃（90%信頼区間：2027年5月〜11月）にClaude Fable 5（ECI 163.6）に匹敵し得るとEpoch AIは予測している。 [4]

## 年表

- 2024-01-25: Epoch AIによる2026年12月の遅延分析の対象期間が開始（フロンティア対40B未満オープンウェイトの推定ギャップ：6.3か月）。 [4]
- 2026-12-06: HoneyHive Engineeringが、ECIのベンチマーク要件と限界を解説する最新の技術概要を公開。 [7]
- 2026-12-18: Meta AIがMuse Glimmer 1.5（30B）を公開し、40B未満オープンウェイトモデルのECI最高記録を156.3に更新。 [4]
- 2026-12-21: Epoch AIが12月22日のオープンウェイト格差分析の基礎となるECI再適合を実行。GPT-Adaが177.4に到達。 [4]
- 2026-12-22: Epoch AIがデータインサイトを発表し、40B未満オープンウェイトモデルにおける平均11.2か月の遅れ（6.3か月から16.2か月へ拡大）を報告。 [4]
- 2026-12-27: Epoch AIの公開ECIモデルスコアおよびベンチマーク結果のCSVファイルに、2026年12月27日の更新日が記録される。 [3]

## 出典

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (閲覧 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (閲覧 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (閲覧 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. 公開 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (閲覧 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (閲覧 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (閲覧 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. 公開 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (閲覧 2026-12-27; tier 3: official site)

## このページを引用する

Mimirwiki. "エポック能力指数（Epoch Capabilities Index, ECI）." 版 712ab82b, 2026-12-27. https://mimirwiki.com/ja/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/ja/wiki/epoch-capabilities-index](https://mimirwiki.com/ja/wiki/epoch-capabilities-index)
