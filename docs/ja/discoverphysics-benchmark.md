---
title: "DiscoverPhysics"
subtitle: "仮想世界の法則の発見をAIモデルに求めるテスト"
canonical_url: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
language: ja
page_class: entity
revision_sha256: b2745d700e34014d87ca20c72a6256b3a05d12ff6aa00695d061038cbef2850c
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark.md
  txt: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark.txt
  json: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark.json
  jsonld: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark.jsonld
translations:
  en: https://mimirwiki.com/wiki/discoverphysics-benchmark
  ko: https://mimirwiki.com/ko/wiki/discoverphysics-benchmark
  zh: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
  es: https://mimirwiki.com/es/wiki/discoverphysics-benchmark
  de: https://mimirwiki.com/de/wiki/discoverphysics-benchmark
  fr: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
  pt: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
  ru: https://mimirwiki.com/ru/wiki/discoverphysics-benchmark
  it: https://mimirwiki.com/it/wiki/discoverphysics-benchmark
  hi: https://mimirwiki.com/hi/wiki/discoverphysics-benchmark
  ar: https://mimirwiki.com/ar/wiki/discoverphysics-benchmark
---

> Canonical page: [https://mimirwiki.com/ja/wiki/discoverphysics-benchmark](https://mimirwiki.com/ja/wiki/discoverphysics-benchmark)

# DiscoverPhysics

> DiscoverPhysicsは、実験を通じて22種類の仮想世界に隠された法則を見つけ出すようAIモデルに求めるテストである。2026年11月7日時点のリーダーボードでは、Claude Fable 5とClaude Opus 5.5が同率1位となっており、いずれも5回以内の試行で72.7%の世界に合格している。これにClaude Sonnet 5.5が59.1%、Claude Opus 4.7が50.0%、GPT-5.5が36.4%、GLM-5.2が27.3%で続く。最高性能のモデルであっても、目に見えない粒子や余剰次元など、何かが隠されている世界では不合格となる。

DiscoverPhysicsはAIモデル向けのテストである。各モデルは現実とは異なる物理法則を持つコンピュータ上の仮想世界で実験を行い、隠された法則を導き出さなければならない。AIが未知の状況について推論できるのか、それとも学習した内容を繰り返しているだけなのかを確かめるため、研究者らが2026年5月に公開した。

**別名:** DiscoverPhysicsベンチマーク, DiscoverPhysicsリーダーボード, AI物理法則発見ベンチマーク, arXiv:2605.26087

## 主要な事実

- **シミュレーション世界:** 22種類（公開11、非公開11） (時点 2026-12-28) [2]
- **5回以内の試行での最高成績:** 72.7%（Claude Fable 5およびClaude Opus 5.5） (時点 2026-11-07) [3]
- **1回の試行での最高成績:** 57.5%（Claude Fable 5） (時点 2026-11-07) [3]
- **合格基準:** 予測誤差0.1未満、かつ説明スコア0.9以上 (時点 2026-12-28) [2]
- **論文:** arXiv 2605.26087（2026年5月25日初版投稿、2026年12月10日改訂） (時点 2026-12-28) [1]
- **ライセンス:** MIT（コードおよびリーダーボードサイト） (時点 2026-12-28) [3]

## ファクトシート

- **名称:** DiscoverPhysics [1]
- **種別:** AIモデル向けベンチマーク [1]
- **著者:** Matt L. Wiemann、Lindsay M. Smith、Peter Melchior、Siddharth Mishra-Sharma、Andrew Gordon Wilson、Pavel Izmailov、Carolina Cuesta-Lázaro [1]
- **初公開日:** 2026年5月25日（arXiv） [1]
- **論文最新改訂日:** 2026年12月10日（第3版） [1]
- **リーダーボード更新:** 2026年11月7日、16モデル [3]
- **世界の数:** 22種類（公開11、非公開11） [2]
- **実験ラウンド数:** 最大16回 [2]
- **合格基準:** 予測誤差0.1未満、かつ説明スコア0.9以上 [2]
- **ライセンス:** MITライセンス（ベンチマークコードおよびリーダーボードサイト） [3]

## DiscoverPhysicsの概要

DiscoverPhysicsは、チャットボットの基盤となるAIシステムである大規模言語モデル向けのテストである。[1] これらのモデルはすでに物理学の問題で高い成績を収めているが、自ら推論しているのか、学習した内容を思い出しているだけなのかを見分けるのは難しい。[1] DiscoverPhysicsでは現実とは物理法則が異なる22種類のコンピュータ上の仮想世界を使用するため、暗記した教科書の法則では答えを導き出せない。[1][2]

7人の研究者が執筆した論文は、2026年5月25日にarXivで公開された。[1][5] arXivのページでは、AI研究の国際会議であるNeurIPS 2026の評価・データセットトラック（Evaluations and Datasets track）として記載されている。[1] テストの妥当性を保つため、11種類の世界が公開され、残りの11種類は非公開とされている。[2] 公開されている世界の例は以下の通りである。

| 世界 | 現実との違い |
| --- | --- |
| gravity | 平坦な2次元世界における単純な引力[2] |
| yukawa | 距離に応じて極めて急速に減衰する引力[2] |
| dark matter | 同様に引力を及ぼす目に見えない粒子[2] |
| three species | 隠された3種類の粒子（うち1種類は斥力を及ぼす）[2] |
| hubble | 位置に依存する外向きの追加の押し出す力[2][4] |
| ether | 一方向への追加のドリフト（偏流）[2][4] |
| oscillator | 時間経過とともに引力から斥力へ、さらに引力へと変化する力[2][4] |

## テストの仕組み

AIモデルは自ら実験を計画しなければならず、世界の名称や法則は知らされない。[2][3] 1回のテストは次の手順で進行する。 1. モデルが粒子の初期位置と速度を選択する。[2] 2. シミュレータが5%のノイズを加えた粒子の軌道を返す。[2] 3. モデルが結果を分析し、次の実験を計画する。実験は最大16ラウンドまで行える。[2] 4. モデルは発見した法則について、文章による説明とPythonコードを提出する。[2]

合否は2つの基準で判定される。コードは新しい粒子の軌道を0.1未満の誤差で予測しなければならず、[2][3] 文章による説明は1点満点中0.9以上のスコアを獲得しなければならない。[2][3] この説明スコアの採点は、専門家が作成した採点ガイドを用いて別のAIモデルであるClaude Opus 4.6が行う。[2] 両方の条件を満たした場合にのみ、その世界に合格したとみなされる。[2][3]

リーダーボードには、1回の試行で合格した世界の割合（pass@1）と、5回以内の試行で合格した割合（pass@5）が示されている。[3]

## 16種類のAIモデルのスコア

2026年11月7日時点で公式リーダーボードには16モデルが掲載されており、以下の表はその数値をまとめたものである。[3] 計算上、72.7%は22種類の世界のうち16種類に相当する。説明スコアは0から1までの平均値である。[3]

| モデル | 1回の試行での合格率 (%) | 5回以内の試行での合格率 (%) | 説明スコア |
| --- | --- | --- | --- |
| Claude Fable 5 | 57.5 | 72.7 | 0.83 |
| Claude Opus 5.5 | 48.6 | 72.7 | 0.78 |
| Claude Sonnet 5.5 | 35.1 | 59.1 | 0.74 |
| Claude Opus 4.7 | 26.4 | 50.0 | 0.61 |
| GPT-5.5 | 21.7 | 36.4 | 0.59 |
| GLM-5.2 | 16.5 | 27.3 | 0.62 |
| Claude Opus 4.8 | 14.7 | 27.3 | 0.58 |
| Qwen3.5-397B-A17B | 4.5 | 9.1 | 0.33 |
| Kimi-K2.5 | 2.6 | 9.1 | 0.29 |
| Claude Sonnet 4.6 | 1.8 | 9.1 | 0.27 |
| GPT-5.4 | 0.9 | 4.5 | 0.29 |
| Qwen3-235B-A22B | 0.9 | 4.5 | 0.23 |
| Claude Haiku 4.5 | 0.0 | 0.0 | 0.23 |
| gpt-oss-120b | 0.0 | 0.0 | 0.22 |
| gpt-oss-20b | 0.0 | 0.0 | 0.14 |
| Llama 3.3 70B | 0.0 | 0.0 | 0.10 |

2026年12月10日に改訂された論文の主要な表では、13モデルが対象となっている。[2] GLM-5.2、gpt-oss、Llama 3.3などは、誰でもファイルをダウンロードできるオープンモデルに含まれる。[2] 著者らは、オープンモデルが商用モデルに大きく遅れをとっていることを明らかにした。[1] GPT-5.5とClaude Opus 4.7はデフォルト設定で実行されたため、より高い設定を用いればスコアが向上する可能性がある。[2]

## AIモデルが失敗する条件

最高性能のモデルであっても、何かが隠されている世界では失敗する。[1] リーダーボードでは、平均説明スコアが最も高いモデルであるClaude Fable 5が、公開されている各世界をどの程度正確に説明できたかが示されている。[3]

| 世界 | Claude Fable 5の説明スコア |
| --- | --- |
| gravity | 1.00[3] |
| yukawa（急速に減衰する引力） | 1.00[3] |
| hubble（外向きの押し出す力） | 1.00[3] |
| coulomb | 0.98[3] |
| three species | 0.94[3] |
| oscillator | 0.92[3] |
| ether | 0.90[3] |
| circle | 0.70[3] |
| dark matter（目に見えない粒子） | 0.56[3] |
| extra dimensions | 0.50[3] |
| fractional（距離に応じた特異な変化） | 0.48[3] |

優れた予測が必ずしも優れた説明を伴うとは限らない。[1] GPT-5.5は予測誤差が最も小さいモデルの一つであったが、多くの場合、説明スコアは最高値には達しなかった。[2] 著者らはこれを、法則を十分に理解することなくデータへの当てはめを行っている状態だと解釈している。[2]

## テストの限界と利用方法

著者らはDiscoverPhysicsの限界として以下の点を挙げている。[2] - 各世界は小規模で粒子の数も少なく、人間によって設計されたものであること。[2] - 0.1および0.9という合格基準にはいくぶん恣意的な面があること。[2] - スコアを上げるための学習が、科学的発見全般に役立つとは限らないこと。[2]

また、説明の採点もAIモデルが行っている。著者らが保存された全1,481件の説明を他の3種類のAIモデルで再採点したところ、順位はほとんど変わらなかった。[2] Claude Fable 5はどの判定モデルでも1位となった。[2] より小規模な検証では、人間の専門家はAIの判定モデルよりもわずかに低いスコアをつけた。[2]

コードはMITライセンスの下でGitHubにて公開されており、Pythonで動作する。[4] 非公開の世界を含む完全なセットはリクエストに応じて提供される。[2][3] 先行するテストであるNewtonBenchは、物理学の12分野にわたる324のタスクを備え、既知の法則を改変して出題する。[2][6] DiscoverPhysicsの著者らは、NewtonBenchではそれらの法則の一般的な形式がそのまま保たれていると指摘している。[2]

## よくある質問

### DiscoverPhysicsとは何ですか？

DiscoverPhysicsは2026年5月に公開されたAIモデル向けのテストです。モデルはコンピュータ上の仮想世界で実験を行い、隠された運動法則を導き出さなければなりません。現実の物理法則とは異なるため、教科書の答えを単に思い出すだけでは解くことができません。 [1][2]

### DiscoverPhysicsで最も成績が良いAIモデルはどれですか？

2026年11月7日時点のDiscoverPhysicsリーダーボードでは、Claude Fable 5とClaude Opus 5.5が同率1位です。どちらも5回以内の試行で72.7%の世界に合格しています。1回の試行では、Claude Fable 5が57.5%、Claude Opus 5.5が48.6%に合格しています。 [3]

### DiscoverPhysicsにはいくつの世界がありますか？

DiscoverPhysicsには22種類の世界があります。gravity（重力）、dark matter（暗黒物質）、extra dimensions（余剰次元）などの11種類が公開されており、残りの11種類はテストの妥当性を保つために非公開となっています。 [2][3]

### DiscoverPhysicsはどのように採点されますか？

DiscoverPhysicsでは2つの基準を用います。モデルのコードが新しい粒子の軌道を0.1未満の誤差で予測することと、文章による説明が専門家の作成したガイドに従うAI判定モデルから1点満点中0.9以上のスコアを獲得することです。 [2][3]

### DiscoverPhysicsにおいてAIモデルはどのような点で失敗しますか？

AIモデルが最も頻繁に失敗するのは、何かが隠されているDiscoverPhysicsの世界です。例としては目に見えない粒子や余剰次元などが挙げられます。また、運動の予測は優れているものの、法則の説明が不十分なモデルもあります。 [1][2][3]

### DiscoverPhysicsはオープンソースですか？

はい。DiscoverPhysicsのコードと公開されている11種類の世界は、MITライセンスの下でGitHubにて公開されています。非公開の11種類の世界は一般公開されていませんが、研究者は完全なセットへのアクセスをリクエストできます。 [2][3][4]

## 引用できる文

- DiscoverPhysicsは22種類のシミュレーション世界（公開11、非公開11）を備えたAIモデル向けのテストであり、その論文は2026年5月25日にarXivに投稿された。 [1][2]
- 2026年11月7日時点のDiscoverPhysicsリーダーボードでは、Claude Fable 5とClaude Opus 5.5が同率1位であり、いずれも5回以内の試行で72.7%の世界に合格している。 [3]
- モデルがDiscoverPhysicsの世界に合格するには、予測誤差が0.1未満であり、かつ説明スコアが0.9以上である必要がある。 [2][3]
- DiscoverPhysicsにおいて、Claude Fable 5の説明スコアはgravityで1.00、dark matterで0.56、extra dimensionsで0.50、fractionalの世界で0.48であった。 [3]
- DiscoverPhysicsの著者らは、優れた予測が優れた説明を保証するわけではないことを明らかにした。 [1][2]
- 2026年11月7日時点のDiscoverPhysicsリーダーボードにおいて最良のオープンモデルはGLM-5.2であり、5回以内の試行で27.3%の世界に合格している。 [1][3]
- DiscoverPhysicsのコードとリーダーボードサイトはMITライセンスを採用しており、11種類の非公開の世界はリクエストに応じてのみ利用可能である。 [2][3][4]

## 年表

- 2025-10-08: AIが物理法則を発見できるかを検証する先行テストであるNewtonBenchがarXivに投稿される。 [6]
- 2026-05-25: DiscoverPhysicsの論文の初版がarXivに投稿される。 [1]
- 2026-11-07: リーダーボードが更新され、16モデルが対象となる。 [3]
- 2026-12-10: 論文の第3版において、主要な表で13モデルの結果が報告される。 [1][2]

## 出典

1. [2605.26087] DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. arXiv. 公開 2026-05-25. https://arxiv.org/abs/2605.26087 (閲覧 2026-12-28; tier 2: academic or news)
2. DiscoverPhysics: Benchmarking LLMs for out-of-the-box scientific thinking. arXiv. 公開 2026-12-10. https://arxiv.org/html/2605.26087v3 (閲覧 2026-12-28; tier 2: academic or news)
3. DiscoverPhysics - Benchmarking LLMs for scientific discovery. DiscoverPhysics Leaderboard. 公開 2026-11-07. https://sampsonml.github.io/DiscoverPhysicsLeaderboard/ (閲覧 2026-12-28; tier 3: official site)
4. GitHub - SampsonML/DiscoverPhysics. GitHub. https://github.com/SampsonML/DiscoverPhysics (閲覧 2026-12-28; tier 3: official site)
5. Paper page - DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. Hugging Face Papers. 公開 2026-05-25. https://huggingface.co/papers/2605.26087 (閲覧 2026-12-28; tier 3: official site)
6. [2510.07172] NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents. arXiv. 公開 2025-10-08. https://arxiv.org/abs/2510.07172 (閲覧 2026-12-28; tier 2: academic or news)

## このページを引用する

Mimirwiki. "DiscoverPhysics." 版 b2745d70, 2026-12-28. https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
---

Canonical page: [https://mimirwiki.com/ja/wiki/discoverphysics-benchmark](https://mimirwiki.com/ja/wiki/discoverphysics-benchmark)
