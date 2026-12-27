---
title: "ワールドアクションモデル（WAM）"
subtitle: "場面がどのように変化するかとロボットが何をすべきかを予測する、ロボット向けAIモデルの一種"
canonical_url: https://mimirwiki.com/ja/wiki/world-action-model
language: ja
page_class: concept
revision_sha256: 6430baf4b480203ef34af2b5275bdd0422791c5af8de67a11ce2675f43fa1fe1
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/ja/wiki/world-action-model.md
  txt: https://mimirwiki.com/ja/wiki/world-action-model.txt
  json: https://mimirwiki.com/ja/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/ja/wiki/world-action-model.jsonld
translations:
  en: https://mimirwiki.com/wiki/world-action-model
  ko: https://mimirwiki.com/ko/wiki/world-action-model
  zh: https://mimirwiki.com/zh/wiki/world-action-model
  es: https://mimirwiki.com/es/wiki/world-action-model
  de: https://mimirwiki.com/de/wiki/world-action-model
  fr: https://mimirwiki.com/fr/wiki/world-action-model
  pt: https://mimirwiki.com/pt/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  it: https://mimirwiki.com/it/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/ja/wiki/world-action-model](https://mimirwiki.com/ja/wiki/world-action-model)

# ワールドアクションモデル（WAM）

> ワールドアクションモデル（WAM）は、場面がどのように変化するかを、ロボットがとるべき行動とともに予測するロボット向けAIモデルである。大半のWAMは動画生成モデルを出発点とするのに対し、視覚・言語・行動（VLA）モデルは画像とテキストで訓練されたモデルを出発点とする。2026年12月のプレプリントでは、条件を揃えて構築・訓練されたVLAモデルに対し、WAMが114のシミュレーション課題のうち62課題で上回った。同じ研究において、別のVLAモデルであるπ0.5は実機のロボットで両者を上回り、WAMの78回およびVLAの72回に対し、100回の試行のうち93回を完遂した。また、未来の動画を生成するため、多くのWAMは動作が遅くなる。

ワールドアクションモデル（World action model、WAM）は、ロボットの目の前の場面がどのように変化するか、およびロボットがどの行動をとるべきかを予測する、ロボット向けのAIモデルである。大半は動画を生成するよう訓練されたモデルを基盤としており、大量の映像から物体の動き方を学習する。通常は視覚・言語・行動（Vision-language-action、VLA）モデルと比較される。VLAモデルは画像とテキストで訓練されたモデルを基盤とし、現在の視覚情報と指示から直接行動を導き出す。公表されている比較研究の多くは2026年のものであり、すべてが同じ手法を支持しているわけではない。

**別名:** WAM, World Action Model, world-action model

## 主要な事実

- **予測対象:** 未来の場面とロボットの行動 [1]
- **主な種類:** カスケード型（先に未来、次に行動）と統合型（両方を同時） [2]
- **NVIDIAのモデル:** DreamZeroおよびGR00T 2 (時点 2026-12-27) [1]
- **未来の動画生成のコスト（あるテスト）:** 1予測あたり83.25ミリ秒ではなく399.91ミリ秒 [8]
- **完遂した実機ロボットの試行回数（ある研究）:** 各100回中、WAMが78回、条件を揃えたVLAが72回、π0.5（VLA）が93回 [8]

## ファクトシート

- **略称:** WAM [1]
- **分野:** ロボティクス、身体性AI（Embodied AI） [2]
- **予測対象:** 世界の未来の状態とロボットの行動 [2]
- **種類:** カスケード型、統合型 [2]
- **一般的な出発点:** 事前学習済み動画モデル [9]
- **構想の初期の例:** UniPi（2023年） [4]
- **NVIDIAのモデル:** DreamZero、GR00T 2 [1]
- **公表されたテストにおける他のモデル:** LingBot-VA、Cosmos-Policy、Fast-WAM [9]
- **主な比較対象:** 視覚・言語・行動（VLA）モデル [9]

## ワールドアクションモデルとは何か、およびVLAモデルとの違い

NVIDIAの用語集では、ワールドアクションモデルを、世界の未来の状態をロボットの行動とともに予測するロボティクスAIモデルと説明している。[1] 2026年5月に公開されたサーベイ論文も同様の定義を示し、2つの種類に分けている。**カスケード型（Cascaded）**モデルは、まず未来を予測し、そこから行動を算出する。**統合型（Joint）**モデルは、未来と行動を同時に予測する。[2]

単なる**ワールドモデル（世界モデル）**は、場面がどのように変化するかを予測するが、ロボットを制御することはない。ワールドアクションモデルは、その予測をロボットが実行できる行動へと結びつける。[12]

|  | 視覚・言語・行動（VLA）モデル | ワールドアクションモデル（WAM） |
| --- | --- | --- |
| 出発点 | 画像とテキストで訓練されたモデル[1][9] | 動画で訓練されたモデル[1][9] |
| 学習内容 | 現在の視覚情報と指示から行動を導き出すこと[1][2] | 場面がどのように変化するかと、それに伴う行動[1][2] |
| ロボット稼働時 | 行動を直接予測する[1] | 未来の画像も予測するか、Fast-WAMのように時間を節約するためその工程を省略する[7] |
| 報告されている弱点 | 未知の場所における新しい物理的動作[3] | 未来を生成する際に低速になること。カメラやロボットの開始位置が変わると性能が低下すること[9] |

両者の境界は明確ではない。2026年10月のプレプリントであるJAMの著者らは、この議論が3つの別個の選択（どの事前学習済みモデルを出発点とするか、未来の予測について訓練を行うか、ロボットの稼働時にその予測を維持するか）を混同していると論じている。[11]

## ワールドアクションモデルの歴史と著名な例

生成された動画を通じてロボットを制御するという構想は、この名称よりも先に存在した。2023年1月31日にarXivで公開され、NeurIPS 2023会議で発表された**UniPi**は、テキストの指示で記述された目標の動画を生成し、その動画からロボットの行動を導き出した。[4]

- **DreamZero**（NVIDIAの研究者ら、2026年2月17日）は、140億パラメータを持つ動画モデルを基盤としており、毎秒7回の頻度でロボットを制御する。著者ら自身によるロボットテストでは、新しい課題や場所への汎化性能において既存のVLAモデルの2倍以上の成績を示した。[3]
- **Fast-WAM**（2026年3月17日）は、訓練中には未来の動画から学習するが、ロボットの稼働時には動画を生成しない。著者らは1予測あたり190ミリ秒と報告しており、先に未来を想定するWAMよりも4倍以上高速である。[7]
- **GR00T 2**（NVIDIA、2026年11月）は、未来の動画とロボットの行動を同時に予測する。NVIDIAは2026年3月16日にGR00T N2という名称でこれをプレビュー公開していた。[5][6] 人間が自身の視点から撮影した402,730時間の動画、手持ちグリッパーを用いた10,184時間の実演データ、および遠隔操作による23,500時間のロボット作業データで訓練された。[5] ロボットが一度も練習したことのない50の課題において、実演なしで40%、1課題あたり5回の実演後には95%の成功率をNVIDIAは報告している。[5] 2026年12月27日時点で、同プロジェクトのページにはコードが12月に公開と記載されている。[5]

## ワールドアクションモデルとVLAモデルを比較するテスト

2本のプレプリントが両手法を直接比較している。以下の数値は著者ら自身によるものであり、いずれのarXivページにも学術誌や会議での採択についての記載はない。[8][9] LIBERO、RoboTwin、およびRoboCasaは、ロボットが物体をどのように扱うかをテストするためのシミュレーション課題集である。LIBERO-PlusとRoboTwin 2.0-Plusは、照明、背景、言い回しの違いなどの変化を加えたものである。[8][9]

| テスト | WAM | VLA |
| --- | --- | --- |
| 114のシミュレーション課題、条件を揃えたモデル（2026年12月）[8] | W-WAMが62課題で勝利、20課題が引き分け | Q-VLAが残りで勝利 |
| 実機のロボットアーム、4課題、モデルあたり100試行[8] | W-WAM: 78回完遂 | Q-VLA: 72回、**π0.5: 93回** |
| 妨害物体を伴う同一ロボット、モデルあたり120試行[8] | W-WAM: 40.0% | Q-VLA: 26.7%、**π0.5: 68.3%** |
| RoboTwin 2.0-Plus（2026年7月版）[9] | **LingBot-VA: 74.2%**、Fast-WAM: 72.7% | π0.5: 58.6% |
| LIBERO-Plus（2026年7月版）[9] | Cosmos-Policy: 82.2% | **π0.5: 85.7%** |

12月の研究では、W-WAMとQ-VLAが同じ種類の行動モジュールを用いて同じロボットデータで訓練されているため、直接比較が可能である。もう一方のVLAモデルであるπ0.5は独自の事前ロボット訓練を受けており、著者らはこれを外部の参照基準として使用している。[8] W-WAMの訓練から動画の部分を取り除いたところ、テストされた6つの設定すべてにおいてQ-VLAを下回った。[8]

WAMを簡略化する他の研究もある。JAMは未来の予測を訓練中のみ維持し、LIBERO-PlusにおいてFast-WAMの55.3%に対し64.5%を記録した。[11] FARは固定された画像特徴量から直接行動を予測し、LIBEROで98.50%を報告した。[10]

## ワールドアクションモデルの速度およびその他の限界

未来を生成するには時間がかかる。2026年12月の研究では、W-WAMに未来の動画を生成させることでLIBERO-Plusでの成功率が87.17%から90.31%に上昇したが、1回の予測に83.25ミリ秒ではなく399.91ミリ秒と、4.8倍の時間を要した。[8] 2026年7月の研究では、稼働中に未来の状態を予測するWAMは、63ミリ秒を要するπ0.5よりも少なくとも4.8倍遅いことが判明した。その工程を省略するFast-WAMは、著者ら自身の計測値に基づくと3.0倍遅かった。[9]

WAMは照明、画像ノイズ、または物体の配置が変化した場合には性能をよく維持したが、カメラの角度やロボットの開始位置が変化した場合には依然として弱かった。[9] NVIDIAはさらに2つの問題を挙げている。平面の動画で訓練されたモデルは奥行きを誤認する可能性があり、また形状の異なるロボットへモデルを移行するには依然として追加の訓練が必要になるという点である。[1]

## よくある質問

### ワールドアクションモデルとは何ですか？

ワールドアクションモデル（WAM）は、場面がどのように変化するか、およびロボットがどの行動をとるべきかを予測する、ロボット向けのAIモデルです。大半は動画を生成するよう訓練されたモデルを基盤としています。 [1][2][9]

### ワールドモデルとワールドアクションモデルの違いは何ですか？

ワールドモデルは場面がどのように変化するかを予測します。ワールドアクションモデルは、ロボットが実行すべき行動もあわせて提示するため、ロボットの制御に使用することができます。 [12]

### WAMとVLAモデルの違いは何ですか？

VLAモデルは画像とテキストで訓練されたモデルを出発点とし、現在の視覚情報から直接行動を導き出します。WAMは通常、動画モデルを出発点とし、場面がどのように変化するかをその行動とともに学習します。 [1][9]

### ワールドアクションモデルはVLAモデルより優れていますか？

テストによります。2026年12月のプレプリントでは、条件を揃えて訓練されたVLAモデルに対し、WAMが114のシミュレーション課題のうち62課題で上回りました。一方、実機のロボットではVLAモデルのπ0.5が両者を上回り、WAMの78回に対して100回の試行のうち93回を完遂しました。 [8]

### なぜワールドアクションモデルは遅いのですか？

モデルの多くがロボットの動く前に未来の画像を生成するため、大量の計算処理を要するからです。あるテストでは、1回の予測に未来の動画ありで399.91ミリ秒、動画なしで83.25ミリ秒かかりました。Fast-WAMや類似の設計では、ロボットの稼働時にその工程を省略しています。 [7][8]

### NVIDIAのGR00T 2はワールドアクションモデルですか？

はい。NVIDIAは2026年11月に発表したGR00T 2を、未来の動画とロボットの行動を同時に予測するワールドアクションモデルと説明しています。NVIDIAは2026年3月にこれをGR00T N2としてプレビュー公開していました。 [5][6]

## 引用できる文

- ワールドアクションモデルは、世界の未来の状態をロボットの行動とともに予測するロボット向けAIモデルである。 [1][2]
- 2026年5月のサーベイ論文は、ワールドアクションモデルを、先に未来を予測するカスケード型モデルと、未来と行動を同時に予測する統合型モデルに分類している。 [2]
- 2023年1月に公開されたUniPiは、目標の動画を生成し、その動画からロボットの行動を導き出した。 [4]
- NVIDIAは2026年11月、人間の一人称視点による402,730時間の動画で訓練されたワールドアクションモデルであるGR00T 2を発表した。 [5]
- 2026年12月のプレプリントにおいて、ワールドアクションモデルのW-WAMは、条件を揃えたVLAモデルであるQ-VLAに対し、114のシミュレーション課題のうち62課題で勝利し、20課題で引き分けた。 [8]
- 同じプレプリントにおける実機のロボットアームを用いたテストでは、100回の試行のうち、VLAモデルのπ0.5が93回、W-WAMが78回、Q-VLAが72回を完遂した。 [8]
- 2026年12月のプレプリントでは、未来の動画を生成することで、W-WAMの1予測あたりの所要時間が83.25ミリ秒から399.91ミリ秒に増加した。 [8]

## 年表

- 2023-01-31: 生成された動画を通じてロボットを制御するUniPiがarXivで公開される。 [4]
- 2026-02-17: NVIDIAの研究者らが、140億パラメータを持つワールドアクションモデルDreamZeroを公開する。 [3]
- 2026-03-16: NVIDIAが、後にGR00T 2と命名されるGR00T N2をプレビュー公開する。 [6]
- 2026-03-17: Fast-WAMがarXivで公開される。 [7]
- 2026-05-12: サーベイ論文がワールドアクションモデルを定義し、カスケード型と統合型に分類する。 [2]
- 2026-11: NVIDIAがGR00T 2を発表する。 [5]
- 2026-12-24: 条件を揃えて構築・訓練されたWAMとVLAモデルを比較するプレプリントが公開される。 [8]

## 出典

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (閲覧 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). 公開 2026-05-12. https://arxiv.org/abs/2605.12090 (閲覧 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). 公開 2026-02-17. https://arxiv.org/abs/2602.15922 (閲覧 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). 公開 2023-01-31. https://arxiv.org/abs/2302.00111 (閲覧 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. 公開 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (閲覧 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. 公開 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (閲覧 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). 公開 2026-03-17. https://arxiv.org/abs/2603.16666 (閲覧 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). 公開 2026-12-24. https://arxiv.org/abs/2612.41454 (閲覧 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). 公開 2026-07-30. https://arxiv.org/abs/2603.22078 (閲覧 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). 公開 2026-12-04. https://arxiv.org/abs/2612.07966 (閲覧 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). 公開 2026-10-27. https://arxiv.org/abs/2610.37219 (閲覧 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). 公開 2026-07-01. https://arxiv.org/abs/2607.00836 (閲覧 2026-12-27; tier 2: academic or news)

## このページを引用する

Mimirwiki. "ワールドアクションモデル（WAM）." 版 6430baf4, 2026-12-27. https://mimirwiki.com/ja/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/ja/wiki/world-action-model](https://mimirwiki.com/ja/wiki/world-action-model)
