---
title: "MolmoWeb 2"
subtitle: "Ai2が強化学習を用いて訓練し、訓練手順を公開した視覚型ウェブエージェント群"
canonical_url: https://mimirwiki.com/ja/wiki/molmoweb-2
language: ja
page_class: entity
revision_sha256: 429f4467c2fcb82555374873d111e104bc41d0dfc30f54f3ddafe074e09b2d5e
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/ja/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/ja/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/ja/wiki/molmoweb-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmoweb-2
  ko: https://mimirwiki.com/ko/wiki/molmoweb-2
  zh: https://mimirwiki.com/zh/wiki/molmoweb-2
  es: https://mimirwiki.com/es/wiki/molmoweb-2
  de: https://mimirwiki.com/de/wiki/molmoweb-2
  fr: https://mimirwiki.com/fr/wiki/molmoweb-2
  pt: https://mimirwiki.com/pt/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  it: https://mimirwiki.com/it/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/molmoweb-2](https://mimirwiki.com/ja/wiki/molmoweb-2)

# MolmoWeb 2

> MolmoWeb 2は、Ai2が2026年12月2日にApache-2.0ライセンスで公開した、40億、90億、270億パラメータの視覚型ウェブエージェント群である。マルチモーダルモデルQwen3.5とQwen3.6を基盤とし、2段階の教師ありファインチューニングと実際のウェブサイト上での強化学習を経ている。モデルの重み、データセット、訓練コード、評価ツールが公開されている。

MolmoWeb 2は、アレン人工知能研究所（Allen Institute for AI、Ai2）が2026年12月2日に公開した、訓練手順が公開されている視覚型ウェブエージェント群である。パラメータ数は40億、90億、270億の3種類。自然言語でタスクを与えると、ブラウザーのスクリーンショットを読み取り、クリック、文字入力、スクロール、ページ移動などの操作を構造化されたツール呼び出しとして出力する。

**別名:** MolmoWeb2, 몰모웹 2

## 主要な事実

- **開発元:** アレン人工知能研究所（Allen Institute for AI、Ai2） [1]
- **公開日:** 2026-12-02 [1]
- **モデル規模:** 40億、90億、270億パラメータ [2]
- **ライセンス:** Apache-2.0 (時点 2026-12-07) [3]

## ファクトシート

- **開発元:** アレン人工知能研究所（Allen Institute for AI、Ai2）。ワシントン大学（UW）およびカーネギーメロン大学（CMU）の共著者が参加 [2]
- **公開日:** 2026-12-02 [1]
- **前世代:** MolmoWeb（2026年3月24日公開） [6]
- **モデル規模:** 40億（Qwen3.5-4B）、90億（Qwen3.5-9B）、270億（Qwen3.6-27B） [5]
- **入力形式:** タスクの説明文、直前30ステップのテキスト、現在のスクリーンショット [5]
- **出力形式:** 推論テキストと1回の computer_use ツール呼び出し（座標は0〜1000） [5]
- **ライセンス:** Apache-2.0 (時点 2026-12-07) [3]
- **リポジトリ:** github.com/allenai/molmoweb [5]

## MolmoWeb 2の概要と公開の経緯

アレン人工知能研究所（Allen Institute for AI、Ai2）は、2026年12月2日にMolmoWeb 2を発表した。前世代にあたるオープンな視覚型ウェブエージェントMolmoWebは2026年3月24日に発表され、同年4月10日にコード一式が公開された。[1][6] 初代MolmoWebは操作例からブラウザー操作の自動化を学習することに重点を置いていた。MolmoWeb 2では、訓練手順全体を引き続き公開しながら、実際のウェブサイト上での強化学習（RL）を導入し、安全性向上のための訓練を拡充した。[1][2]

Ai2はApache-2.0ライセンスの下、40億、90億、270億パラメータの3モデルの重みと、第1・第2段階の中間チェックポイントをHugging Faceで公開した。GitHubの `allenai/molmoweb` リポジトリでは、訓練用データセット、データ生成パイプライン、訓練スクリプト、評価用フレームワークを公開した。[1][3][4][5] 旧版のMolmoWeb 1のコードは、タグ `v1.0` とブランチ `molmoweb1` に固定されている。[5]

## MolmoWeb 2のモデル構成、データ、強化学習

MolmoWeb 2はQwenのマルチモーダルモデルを基盤とする。MolmoWeb2-4BはQwen3.5-4B、MolmoWeb2-9BはQwen3.5-9B、MolmoWeb2-27BはQwen3.6-27Bを使用する。[5] 実行時には各ステップで、自然言語で記述されたタスク、直前30ステップのテキスト、現在のブラウザーのスクリーンショットを受け取る。続いて、推論テキストと1回の `computer_use` ツール呼び出しを出力する。クリック座標は0〜1000の範囲に正規化される。[5]

訓練は、教師ありファインチューニング（SFT）の第1段階と第2段階、実際のウェブサイト上での非同期強化学習の計3段階で行う。[2][5] 公開されたSFT用データセットは、MolmoWebMix2（利用頻度の低いサイト、複数のサイトにまたがるタスク、有害な依頼の拒否を含むウェブ操作履歴6万2,000件）、MolmoWebMix2-Grounding（位置の指示やウェブ要素と画面上の位置の対応付けの例7万1,000件）、MolmoWebMix2-VQA（スクリーンショットに関する質問応答の例7万1,000件）である。[5] 著者らは技術報告書で、大規模言語モデル（LLM）を1回呼び出して評価し、その結果を報酬とする方式を非同期強化学習のループと組み合わせると、1ステップあたりの処理速度が約3倍になり、ベンチマーク成績の向上に最も大きく寄与したと述べている。[2]

## MolmoWeb 2のベンチマーク結果と評価条件

Ai2が報告した評価では、Browser Use環境を使用し、ビューポートを1280×720、各タスクの上限を100ステップ、サンプリング温度を0.7、`top_p` を0.8に設定した。各ベンチマークは1回実行し、その結果を3回採点して平均値を報告した。[5] MolmoWeb2-27B（RL）のOnline-Mind2WebとOdysseysの結果については、それぞれのベンチマークの作成者が公式リーダーボード用の採点を行った。[5]

| モデル（RL） | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2（過程／結果） | Odysseys（平均／完全達成） |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89.1% | 60.3% | 62.4% | 55.3% / 34.2% | 55.3% / 30.5% |
| MolmoWeb2-9B | 88.5% | 66.8% | 65.8% | 52.7% / 34.5% | 63.2% / 38.5% |
| MolmoWeb2-27B | 94.2% | 75.3% | 68.4% | 67.2% / 41.6% | 73.3% / 46.0% |

270億パラメータのモデルでは、強化学習によりOnline-Mind2Webの成功率がSFT第2段階の64.8%から75.3%に、Odysseysのタスク完全達成率が37.8%から46.0%に上昇した。[2][5] Ai2によると、MolmoWeb2-27Bはこれらのベンチマークで、訓練手順を公開している従来のウェブエージェントを上回り、GLM-5.3-Flash、Gemini 2.5 Computer Use、GPT-5.4、およびOdysseysで報告されたClaude Opus 4.6の44.5%という成績に匹敵する。公開資料には、他の実稼働ウェブサイトで独立した第三者が結果を再現した事例は含まれていない。[1][2]

## MolmoWeb 2の安全性訓練とソフトウェア要件

MolmoWeb 2では、詐欺の手助けや誤情報の拡散などの有害な依頼をエージェントが拒否するよう、SFTに拒否応答の訓練例を組み込んでいる。[1][2] 技術報告書によると、拒否データを追加した結果、MolmoWeb2-27BのWebTailBench-Refusalsでの拒否率は61.9%から95.5%に、SafeArenaでの安全性スコアは38.3から55.8に上昇した。[2]

`allenai/molmoweb` のコードをローカルで実行するには、Python 3.10〜3.12（`>=3.10,<3.13`）、`uv`、ブラウザー操作用のPlaywright Chromiumが必要である。[5] Ai2によると、GPUを搭載したマシンで公開モデルの重みを用いて推論を提供する際にはvLLMを使用する。リポジトリの文書には、vLLM 0.19.1と `transformers` 5.18.0で動作を確認したと記載されている。[5]

## よくある質問

### MolmoWeb 2とは何か？

MolmoWeb 2は、アレン人工知能研究所（Allen Institute for AI、Ai2）が2026年12月2日に公開した、訓練手順が公開されている視覚型ウェブエージェント群である。パラメータ数は40億、90億、270億の3種類。スクリーンショットを読み取り、構造化されたツール呼び出しでブラウザーを操作することで、複数の手順からなるウェブ閲覧を自動化する。 [1][3]

### MolmoWeb 2はどのようにウェブページを操作するか？

各ステップで、自然言語で記述された目標、直前30ステップのテキスト、現在のブラウザーのスクリーンショットを受け取り、推論テキストと1回の computer_use ツール呼び出しを出力する。この呼び出しでクリック、文字入力、スクロール、URLへの移動などを指示し、画面座標は0〜1000の範囲に正規化する。 [3][5]

### 強化学習はMolmoWeb 2でどのような役割を果たしたか？

Ai2の技術報告書によると、実際のウェブサイト上での非同期強化学習に、LLMを1回呼び出して評価結果を報酬とする方式を組み合わせたことで、1ステップあたりの訓練速度が約3倍になった。MolmoWeb2-27BのOnline-Mind2Webでの成功率は64.8%から75.3%に、Odysseysでの完全達成率は37.8%から46.0%に上昇した。 [2]

### MolmoWeb 2の重みと訓練用データセットはオープンソースで公開されているか？

はい。Ai2は40億、90億、270億パラメータのモデルの重み、SFTの中間チェックポイント、訓練用データセット（MolmoWebMix2、Grounding、VQA）、訓練コード、評価用フレームワークをApache-2.0ライセンスの下でHugging FaceとGitHubに公開した。 [1][3][4][5]

## 引用できる文

- Ai2は2026年12月2日、40億、90億、270億パラメータのMolmoWeb 2をApache-2.0ライセンスで公開した。 [1][3]
- MolmoWeb2-4B、MolmoWeb2-9B、MolmoWeb2-27Bは、それぞれQwen3.5-4B、Qwen3.5-9B、Qwen3.6-27Bを基盤とする。 [5]
- Ai2によると、MolmoWeb2-27B（RL）の成績はWebVoyagerで94.2%、Online-Mind2Webで75.3%、DeepShopで68.4%であり、Odysseysのタスク完全達成率は46.0%だった。 [2][5]
- 実際のウェブサイト上での非同期強化学習により、MolmoWeb2-27BのOnline-Mind2Webでの成功率は64.8%から75.3%に、Odysseysでの完全達成率は37.8%から46.0%に上昇した。 [2]
- SFTに拒否データを追加したことで、MolmoWeb2-27BのWebTailBench-Refusalsでの拒否率は61.9%から95.5%に、SafeArenaのスコアは38.3から55.8に上昇した。 [2]

## 年表

- 2026-03-24: Ai2が初代のオープンな視覚型ウェブエージェントMolmoWebを公開。 [6]
- 2026-04-10: Ai2がMolmoWeb 1のコード一式、アノテーションツール、評価用フレームワークを公開。 [6]
- 2026-12-02: Ai2が40億、90億、270億パラメータのMolmoWeb 2を発表し、技術報告書、データセット、コードも公開。 [1][2][4]
- 2026-12-05: Ai2がHugging Face上のMolmoWeb2-4Bのモデルカードを更新し、訓練と評価の詳細を掲載。 [3]

## 出典

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). 公開 2026-12-02. https://allenai.org/blog/molmoweb2 (閲覧 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. 公開 2026-12. https://allenai.org/papers/molmoweb2 (閲覧 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). 公開 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (閲覧 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). 公開 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (閲覧 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (閲覧 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). 公開 2026-03-24. https://allenai.org/blog/MolmoWeb (閲覧 2026-12-07; tier 3: official site)

## このページを引用する

Mimirwiki. "MolmoWeb 2." 版 429f4467, 2026-12-07. https://mimirwiki.com/ja/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/ja/wiki/molmoweb-2](https://mimirwiki.com/ja/wiki/molmoweb-2)
