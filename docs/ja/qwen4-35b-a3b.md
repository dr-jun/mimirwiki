---
title: "Qwen4-35B-A3B"
subtitle: "アリババのQwenチームが開発した、モデルの重みを公開するハイブリッドアテンション型マルチモーダルMoEモデル"
canonical_url: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
language: ja
page_class: entity
revision_sha256: 07022a1920269a014da967ed8b552bf4b80ea639b18158a23fe0082643dd67de
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

# Qwen4-35B-A3B

> Hugging Face、ModelScope、GitHub、QwenCloudで公開されたQwen4-35B-A3Bは、テキスト、画像、動画を入力として受け取り、テキストを生成する。コンテキストウィンドウはネイティブで100万トークン。全40層のうち30層にGated DeltaNetの線形アテンション、10層にQwen Sparse Attentionを用いる。ルーティング対象のエキスパート256基のうち各トークンで8基を選択し、共有エキスパート1基も使用する。公式資料では主要パラメータ約350億（有効約30億）に加え、n-gram埋め込みに200億、複数トークン予測（MTP）に20億と記載される。Hugging Faceの技術ブログでは、層ごとの埋め込みを含めて総数約560億、有効約38億とされる。

Qwen4-35B-A3Bは、アリババのQwenチームが2026年12月4日にApache 2.0ライセンスで重みを公開した、マルチモーダル入力にネイティブ対応する混合エキスパート（Mixture-of-Experts、MoE）言語モデルである。

**別名:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## 主要な事実

- **開発元:** アリババのQwenチーム [1]
- **公開日:** 2026年12月4日 [2]
- **ライセンス:** Apache 2.0 [2]
- **コンテキストウィンドウ:** 100万トークン（ネイティブ） [2]
- **アーキテクチャ:** 全40層のハイブリッドMoE（線形アテンションと疎アテンションの層数比は3対1） [4]
- **API料金:** 100万トークンあたり入力0.06米ドル、出力0.36米ドル [5]

## ファクトシート

- **開発元:** アリババのQwenチーム [1]
- **初回公開日:** 2026年12月4日 [2]
- **アーキテクチャ:** Gated DeltaNetとQwen Sparse Attentionを組み合わせたMoE [4]
- **パラメータ数（公式資料）:** 主要約350億（有効約30億）、n-gram埋め込み200億、MTP 20億 [2]
- **エキスパート:** ルーティング対象256基（各トークンで8基が有効）、共有1基 [2]
- **入出力の種類:** 入力はテキスト、画像、動画。出力はテキスト [2]
- **ライセンス:** Apache 2.0 [3]

## 概要と公開

アリババのQwenチームは2026年12月4日にQwen4-35B-A3Bを発表し、Hugging Faceで標準形式とFP8形式の重みを公開した。併せて、GitHubで`QwenLM/Qwen4`リポジトリを公開し、QwenCloudでマネージドAPIのエンドポイントを提供した。[1][2][3][6] Apache 2.0ライセンスで提供されるこの基盤モデルは、マルチモーダル入力にネイティブ対応し、テキスト、画像、動画を処理してテキストを生成する。通常の応答生成と拡張思考モードの両方に対応する。[2][5]

## アーキテクチャとパラメータ数の内訳

Qwen4-35B-A3Bは、Gated DeltaNetによる線形アテンション層30層の間にQwen Sparse Attention（QSA）の層10層を3対1の比率で配置した、全40層のハイブリッドアテンション構成を採用する。これにより、ネイティブで100万トークンのコンテキストウィンドウに対応する。[1][2][4] 各MoEブロックでは、トークンごとにルーティング対象のエキスパート256基から8基を選択し、共有エキスパート1基も使用する。[2]

公式の公開資料によって、パラメータ数の集計範囲はわずかに異なる。Hugging FaceのモデルカードとQwenCloudの掲載情報では、主要パラメータ約350億（有効約30億）に加え、n-gram埋め込みのパラメータが200億、複数トークン予測（MTP）のパラメータが20億とされる。一方、Hugging Faceの関連技術ブログでは、有効パラメータ約38億、層ごとの埋め込み（Per-Layer Embedding、PLE）のパラメータ205億、総パラメータ数約560億とされる。[2][4][5]

## 導入方法とAPI料金

自前の環境で推論を実行できるよう、アリババはHugging Faceで標準版の重みと公式の`Qwen4-35B-A3B-FP8`チェックポイントを提供している。vLLMやSGLangなどのフレームワークで推論サービスとして提供する方法も文書化されている。[2][3] QwenCloudのマネージドAPIでは、入力は最大99万1,000トークン、通常の出力は最大12万8,000トークン、思考モードの出力は最大25万6,000トークンに対応する。料金は100万トークンあたり入力0.06米ドル、出力0.36米ドル、キャッシュ済み入力0.003米ドルである。[5][6]

## コミュニティによる量子化と未確認事項

2026年12月6日、ISTA-DASLabは、独自のGSQ-RCO手法を用いてQwen4-35B-A3Bを低ビット量子化したGGUF形式のモデルを公開した。公開された形式には`IQ2_S`、`Q2_K_XL`、`IQ3_XXS`、`IQ3_S`が含まれる。[7] `IQ3_XXS`構成では、GPUメモリ上の重みが14.03 GBを占める。トークン埋め込みとn-gram埋め込みをシステムRAMに移すことで、メモリ容量16 GBの一般消費者向けGPUで実行できる。[7]

韓国のAI報道メディアは二次情報として、`IQ3_XXS`の5タスク平均の性能回復率を99.6%と伝えた。一方、現在公開されているISTA-DASLabのモデルカードでは、5つのベンチマークタスクの平均を100.2%と報告している。[7] 先に報じられた数値がどの版のファイルに基づくか、また、独立した第三者が両方の数値を再現できるかは、2026年12月7日時点で確認されていない。

## よくある質問

### Qwen4-35B-A3Bのパラメータ数が資料によって350億または560億とされるのはなぜか？

補助パラメータの集計方法が異なるためである。アリババのモデルカードとQwenCloudでは、主要パラメータ約350億（有効約30億）と、n-gram埋め込みの200億、複数トークン予測の20億を別々に記載している。Hugging Faceの技術記事では、主要パラメータと層ごとの埋め込みパラメータ205億を合算し、総数約560億（有効約38億）としている。 [2][4][5]

### Qwen4-35B-A3Bはメモリ容量16 GBの一般消費者向けGPUで動作するか？

動作する。例えば、ISTA-DASLabのIQ3_XXS版のような低ビット量子化済みのGGUFモデルでは、14.03 GBの重みをGPUメモリに配置し、トークン埋め込みとn-gram埋め込みをシステムRAMに移す。さまざまな処理条件での性能と出力品質について、独立した検証はまだ限られている。 [7]

### Qwen4-35B-A3Bのライセンスは何か？

Qwen4-35B-A3BとQwen4-35B-A3B-FP8は、いずれもApache 2.0ライセンスで公開されている。 [1][2][3]

### QwenCloudでQwen4-35B-A3Bを利用する場合、APIの上限と料金はどうなっているか？

QwenCloudでは、入力は最大99万1,000トークン、通常の出力は最大12万8,000トークン、思考モードの出力は最大25万6,000トークンである。料金は100万トークンあたり入力0.06米ドル、出力0.36米ドル、キャッシュ済み入力0.003米ドルである。 [5][6]

## 引用できる文

- Qwen4-35B-A3Bは、Gated DeltaNetの線形アテンション層30層とQwen Sparse Attentionの層10層を3対1の比率で組み合わせた全40層の構成を採用し、ネイティブで100万トークンのコンテキストウィンドウに対応する。 [1][2][4]
- 公式資料では、主要パラメータ約350億（有効約30億）に加え、n-gram埋め込みが200億、MTPが20億とされる。Hugging Faceのブログでは、有効パラメータ約38億、総パラメータ数約560億とされる。 [2][4][5]
- QwenCloudに掲載されているQwen4-35B-A3BのAPI料金は、100万トークンあたり入力0.06米ドル、出力0.36米ドル、キャッシュ済み入力0.003米ドルである。 [5][6]
- ISTA-DASLabのIQ3_XXS版GGUFモデルは14.03 GBの重みをGPUメモリに配置し、埋め込みをシステムRAMに格納する。モデルカードでは5タスク平均の性能回復率を100.2%としているが、独立した第三者による再現性は確認されていない。 [7]

## 年表

- 2026-12-04: アリババのQwenチームが、Qwen4-35B-A3BとQwen4-35B-A3B-FP8をApache 2.0ライセンスでHugging Face、GitHub、QwenCloudに公開。 [1][2][3][6]
- 2026-12-04: Hugging Faceが、Gated DeltaNetとQwen Sparse Attentionを組み合わせた全40層のアーキテクチャと層ごとの埋め込みを解説する技術記事を公開。 [4]
- 2026-12-06: ISTA-DASLabが、GSQ-RCOによるGGUF形式の量子化モデル（IQ2_S、Q2_K_XL、IQ3_XXS、IQ3_S）を公開。埋め込みをシステムRAMに配置することで、GPU上の重みが16 GBのメモリに収まる。 [7]

## 出典

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). 公開 2026-12-04. https://github.com/QwenLM/Qwen4 (閲覧 2026-12-07; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. 公開 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (閲覧 2026-12-07; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. 公開 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (閲覧 2026-12-07; tier 3: official site)
4. Qwen4 Technical Overview. Hugging Face Blog. 公開 2026-12-04. https://huggingface.co/blog/qwen4 (閲覧 2026-12-07; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. 公開 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (閲覧 2026-12-07; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. 公開 2026-12-04. https://docs.qwencloud.com/changelog/models (閲覧 2026-12-07; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). 公開 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (閲覧 2026-12-07; tier 3: official site)

## このページを引用する

Mimirwiki. "Qwen4-35B-A3B." 版 07022a19, 2026-12-07. https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
