---
title: "Neutrino-2"
subtitle: "2026年12月にFermion Researchが公開したInkling-2-Miniの圧縮派生モデル"
canonical_url: https://mimirwiki.com/ja/wiki/neutrino-2
language: ja
page_class: entity
revision_sha256: 5231780434fb7d5c7ea88849ca31ad0919e73a511ed87f5c526fbcc99b560233
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/neutrino-2.md
  txt: https://mimirwiki.com/ja/wiki/neutrino-2.txt
  json: https://mimirwiki.com/ja/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/ja/wiki/neutrino-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/neutrino-2
  ko: https://mimirwiki.com/ko/wiki/neutrino-2
  zh: https://mimirwiki.com/zh/wiki/neutrino-2
  es: https://mimirwiki.com/es/wiki/neutrino-2
  de: https://mimirwiki.com/de/wiki/neutrino-2
  fr: https://mimirwiki.com/fr/wiki/neutrino-2
  pt: https://mimirwiki.com/pt/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  it: https://mimirwiki.com/it/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/neutrino-2](https://mimirwiki.com/ja/wiki/neutrino-2)

# Neutrino-2

> Neutrino-2はゼロから学習されたモデルではなく、Thinking Machines Labの264億パラメータのループ型推論モデルInkling-2-Miniを圧縮した派生版であり、2026年12月23日にFermion Researchから公開された。重みサイズは4.80 GB（NVIDIA）または4.84 GB（Apple Silicon）で、別途ライセンス契約を結ばない商用利用は、売上高および累積調達額の双方が100万米ドル未満の登録済み組織に限定されている。

Neutrino-2は、ゼロから学習されたモデルではなく、Thinking Machines LabのInkling-2-Mini（264億パラメータのループ型推論モデル）を圧縮・量子化した派生モデルである。2026年12月23日にFermion Researchによって公開され、重みファイルのサイズはNVIDIA GPU向けが4.80 GB、Apple Silicon向けが4.84 GBとなっており、Fermion-KVの併用により131Kトークンのコンテキストを6.3 GBのRAMで実行しつつ、ノートPCのローカルメモリに収まるよう設計されている。Neutrino-2について公表されている速度、メモリ使用量、ベンチマークの数値はすべて開発者による自己測定値であり、独立した第三者による検証は確認されていない。Apache-2.0ライセンスのベースモデルとは異なり、Neutrino-2にはFermion Community License 1.1が適用され、無償での商用利用は直近の年間売上高と累積調達額の双方が100万米ドル未満の登録済み組織に制限されている。

**別名:** FermionResearch/Neutrino-2

## 主要な事実

- **起源 / ベースモデル:** Inkling-2-Mini（26.4B、Apache-2.0）の圧縮派生モデル [1]
- **公開日:** 2026-12-23（Fermion Research） [4]
- **重みファイルサイズ:** 4.80 GB（NVIDIA） / 4.84 GB（Apple Silicon） [1]
- **131Kコンテキスト実行時RAM:** 6.3 GB（Fermion-KV使用時、開発者報告値） [1]
- **ライセンス:** Fermion Community License 1.1（売上・調達額ともに100万ドル未満かつ登録済みの場合のみ商用無償） [2]

## ファクトシート

- **モデル名:** Neutrino-2 [1]
- **公開元:** Fermion Research [1]
- **ベースモデル:** thinkingmachines/Inkling-2-Mini（2026-11-20、Apache-2.0） [7]
- **アーキテクチャ:** 264億パラメータのループ型推論モデル（圧縮派生版） [4]
- **公開日:** 2026-12-23 [4]
- **重みファイルサイズ:** 4.80 GB（NVIDIA、4,795,427,584 B） / 4.84 GB（Apple、4,841,920,896 B） [1]
- **実行時RAM（131Kコンテキスト）:** 16 GB MacBook Air上で6.3 GB（Fermion-KV使用時、自己測定値） [1]
- **推論速度（131 MBドラフトヘッドあり / なし）:** 102.1 tok/s / 44.4 tok/s（M5 MacBook Air、自己測定値） [1]
- **9ベンチマーク平均:** 86.97%（ベースモデル88.01%、自己測定値） [1]
- **ライセンス:** Fermion Community License 1.1（Apache-2.0ではない） [2]
- **準拠法:** 米国デラウェア州法 [2]

## 起源、ベースモデル、およびファイルサイズ

Neutrino-2はゼロから学習されたモデルではない。2026年11月20日にApache-2.0ライセンスの下で発表されたThinking Machines Labの264億パラメータのループ型推論モデル**Inkling-2-Mini**を量子化・圧縮した派生モデルである [6][7]。Fermion Researchは2026年12月23日、`fermion-research`ランタイムおよびKVキャッシュ圧縮ツール`Fermion-KV`とともにNeutrino-2を公開した [1][4][5]。

重みファイルのサイズは対象ハードウェアによって異なり、実行時のメモリ消費量とは区別される [1]。

- **NVIDIA GPU向け重みファイル**: 4,795,427,584バイト（**4.80 GB**） [1]。
- **Apple Silicon向け重みファイル**: 4,841,920,896バイト（**4.84 GB**） [1]。
- **圧縮率（開発者報告値）**: 52.14 GBの16ビット重みと比較して10.87分の1、Inkling-2-Miniの公式リリース版（19.53 GB）と比較して4.07分の1のサイズ [1]。
- **131Kコンテキストでの実行時RAM**: 16 GBのApple M5 MacBook Air上で`Fermion-KV`を使用した場合に**6.3 GB**（この実行時メモリ使用量は、4.80 GBや4.84 GBの重みファイルサイズと混同してはならない） [1]。
- **オプションの投機的デコーディング用ドラフトヘッド**: **131 MB**のアドオンリポジトリ（`FermionResearch/Neutrino-2-Draft`）として別途配布されている [1]。

## 開発者報告による速度測定値

Neutrino-2について報告されているデコーディング速度はすべてFermion Researchが公表した自己測定値であり、独立した第三者による再現は確認されていない [1][3]。速度はオプションの131 MBの投機的デコーディング（Speculative Decoding）用ドラフトヘッドを併用するかどうかに大きく左右される [1]。

| ハードウェア / 構成 | 開発者報告速度 | 備考 |
| --- | --- | --- |
| ファンレス 16 GB Apple M5 MacBook Air（131 MBドラフトヘッド**あり**） | 持続 102.1 tok/s | 単一ステップのピーク時は最大150 tok/s。Fermion-KV併用・32Kコンテキスト時は98.9 tok/s [1][3] |
| ファンレス 16 GB Apple M5 MacBook Air（ドラフトヘッド**なし**） | 44.4 tok/s | ベースモデル単体の速度 [1][3] |
| 単一 NVIDIA H100（バッチサイズ 288） | 2,073 tok/s | サーバー環境での開発者測定値 [1][3] |

## 開発者報告によるベンチマーク精度

Fermion Researchは、9つのベンチマーク（合計11,689プロンプト、プロンプト厳密評価のIFEval、コード実行サンドボックス環境）において、Neutrino-2（4.80 GB）と公式の19.53 GB版Inkling-2-Miniを比較した [1]。全9ベンチマークの平均スコアは、Inkling-2-Miniの**88.01%**に対してNeutrino-2が**86.97%**（維持率98.8%）と報告されており、最も大きな低下が見られたのは大学院レベルの科学推論ベンチマークである**GPQA-Diamond**（**78.79%** 対 **85.61%**）であったとしている [1][3]。これらのスコアに関する独立した検証は確認されていない。

| ベンチマーク（問題数） | Neutrino-2 (4.80 GB) | Inkling-2-Mini (19.53 GB) | 維持率 (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98.40% | 98.40% | 100.0% [1] |
| GSM8K (1,319) | 96.36% | 96.44% | 99.9% [1] |
| HumanEval+ (164) | 93.29% | 92.68% | 100.7% [1] |
| MGSM (11言語, 2,750) | 89.78% | 89.38% | 100.4% [1] |
| IFEval (プロンプト厳密評価, 541) | 89.65% | 92.98% | 96.4% [1] |
| MMLU-Pro (2,000) | 82.20% | 84.05% | 97.8% [1] |
| **GPQA-Diamond (396)** | **78.79%** | **85.61%** | **92.0%** [1] |
| BFCL (シングルターン, 3,641) | 78.06% | 76.13% | 102.5% [1] |
| MBPP+ (378) | 76.19% | 76.46% | 99.6% [1] |
| **平均** | **86.97%** | **88.01%** | **98.8%** [1] |

## Fermion Community License 1.1の条件

上流のベースモデルであるInkling-2-MiniにはApache-2.0ライセンスが適用されているが [6]、Neutrino-2自体は制限のないオープンライセンスではなく**Fermion Community License 1.1**の下で配布されている [2]。リポジトリの`LICENSE.md`に記載されている主な条件は以下の通りである [2]。

- **無償商用利用の基準**: 直近会計年度の総売上高が**100万米ドル**未満であり、**かつ**累積資金調達額（株式、転換社債、SAFE、および類似の金融商品を含む）が**100万米ドル**未満である組織にのみ許可される [2]。
- **登録要件**: 条件を満たす組織は、商用利用を開始する前に`fermionresearch.com/phonon/register`にて登録を行う必要がある [2]。
- **評価期間**: いかなる組織も最大**30日間**はNeutrino-2を評価目的で利用できる [2]。売上高または資金調達額の基準を超える組織は、別途商用ライセンスを取得する必要がある [2]。
- **準拠法**: 米国デラウェア州法（法の抵触に関する原則を除く） [2]。

## 業界の背景と未確認事項

Neutrino-2は、高性能な推論モデルを一般消費者向けのノートPC上で動作させる研究が活発化する中で登場した。**Epoch AI**は`2026-12-22`のデータ分析レポートにおいて、2024年1月以降、48 GBのMacBookに収まるサイズの最高性能オープンウェイトモデルは、最先端（フロンティア）モデルから約11か月遅れで推移していると報告した [8]。このEpoch AIの分析はあくまで**業界の背景情報**にとどまり、Neutrino-2を評価または検証したものではない [8]。

以下の複数の事項については未確認のままである。Fermion Researchの本社所在地（ライセンス条項にはデラウェア州法を準拠法とする旨のみが記載されている） [2]、独立した第三者によるNeutrino-2のベンチマークおよび速度の再現検証、ならびに韓国語での評価結果（公表されたMGSMの注記およびモデルのメタデータに韓国語は含まれていない） [1]。

## よくある質問

### Neutrino-2はゼロから学習されたモデルですか？

いいえ。Thinking Machines LabのInkling-2-Mini（2026年11月20日にApache-2.0ライセンスで公開された264億パラメータのループ型推論モデル）を圧縮・量子化した派生モデルです。 [1][7]

### 速度として102.1 tok/sと44.4 tok/sの両方が記載されているのはなぜですか？

どちらもファンレスの16 GB Apple M5 MacBook Air上での開発者による自己測定値です。持続102.1 tok/s（ピーク時最大150 tok/s）は別配布の131 MBの投機的デコーディング用ドラフトヘッドを併用した場合の速度であり、44.4 tok/sはドラフトヘッドを使用しない場合の速度です。 [1][3]

### 6.3 GBというのはモデルのダウンロードサイズですか？

いいえ。重みファイルのサイズは4.80 GB（NVIDIA）および4.84 GB（Apple Silicon）です。6.3 GBは、16 GB MacBook Air上でFermion-KVを使用して131Kトークンのコンテキストを実行する際に必要となる実行時RAMの開発者報告値です。 [1]

### ベンチマークにおいてNeutrino-2はInkling-2-Miniと比べてどうですか？

Fermion Researchが自己報告した9つのベンチマーク比較では、Inkling-2-Miniの平均88.01%に対し、Neutrino-2は平均86.97%でした。最も低下が大きかったのはGPQA-Diamond（78.79% 対 85.61%、維持率92.0%）です。独立した第三者による検証は確認されていません。 [1][3]

### 誰がNeutrino-2を無償で商用利用できますか？

Fermion Community License 1.1の下では、直近の年間総売上高が100万米ドル未満であり、かつ累積資金調達額も100万米ドル未満である組織のみが無償で商用利用でき、事前の登録が必要です。なお、すべての組織が最大30日間は評価目的で利用できます。 [2]

## 引用できる文

- 2026年12月23日にFermion Researchが公開したNeutrino-2は、ゼロから学習されたモデルではなく、Thinking Machines Labの264億パラメータモデルInkling-2-Miniの圧縮派生モデルである。 [1][4][7]
- Neutrino-2の重みファイルは4.80 GB（NVIDIA）および4.84 GB（Apple Silicon）であり、Fermion-KVを用いた131Kコンテキストの実行には6.3 GBのRAMを使用すると報告されている。 [1]
- ファンレスの16 GB M5 MacBook Airにおいて、Fermion Researchは131 MBの投機的デコーディング用ドラフトヘッド併用時に持続102.1 tok/s、非併用時に44.4 tok/sの速度を報告している。 [1][3]
- 9つのベンチマークにわたる開発者の自己測定において、Neutrino-2の平均スコアは86.97%（Inkling-2-Miniは88.01%）であり、GPQA-Diamondでは85.61%から78.79%へ低下している。 [1][3]
- Fermion Community License 1.1の下では、無償の商用利用には直近の年間総売上高と累積資金調達額の双方が100万米ドル未満であることと事前登録が必要であり、すべての組織に30日間の評価期間が認められている。 [2]
- ノートPCサイズのオープンモデルがフロンティアモデルから約11か月遅れているとしたEpoch AIの2026年12月22日の分析は業界の背景を示すものであり、Neutrino-2をテストしたものではない。 [8]

## 年表

- 2026-11-20: Thinking Machines Labが、264億パラメータのループ型推論ベースモデルInkling-2-MiniをApache-2.0ライセンスで発表。 [6][7]
- 2026-12-22: Epoch AIが、ノートPCに収まるサイズのオープンウェイトモデルはフロンティアモデルに約11か月遅れていると推定する背景調査を公開。 [8]
- 2026-12-23: Fermion Researchが、Fermion Community License 1.1の下でNeutrino-2（NVIDIA向け4.80 GB / Apple Silicon向け4.84 GB）を公開。 [1][2][4]

## 出典

1. FermionResearch/Neutrino-2 (Model Card). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (閲覧 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (閲覧 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (閲覧 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. 公開 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (閲覧 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (閲覧 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (Base Model Card). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (閲覧 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. 公開 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (閲覧 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. 公開 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (閲覧 2026-12-25; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Neutrino-2." 版 52317804, 2026-12-25. https://mimirwiki.com/ja/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/ja/wiki/neutrino-2](https://mimirwiki.com/ja/wiki/neutrino-2)
