---
title: "Qwen4-35B-A3B"
subtitle: "アリババのQwenチームが開発した、ハイブリッド注意機構を採用する重み公開型マルチモーダルMoEモデル"
canonical_url: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
language: ja
page_class: entity
revision_sha256: 87939c89c75429b1afd19a5807d883b4edddea1f54258c786ae528baa76572b5
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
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

> Canonical page: [https://mimirwiki.com/ja/wiki/qwen4-35b-a3b](https://mimirwiki.com/ja/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Hugging Face、GitHub、QwenCloudで公開されたQwen4-35B-A3Bは、テキスト、画像、動画を入力でき、標準で100万トークンのコンテキストウィンドウを備える。40層のハイブリッド構成はGated DeltaNet 30層とQwen Sparse Attention 10層からなり、ルーティング対象のエキスパート256個のうち8個と、共有エキスパート1個を使用する。ISTA-DASLabは16 GB GPU向けのGGUF版を公開し、Atomic Chatはフラッシュストレージへのオフロードにより、2ビット版をiPhone 16 Pro上でローカル実行したとするデモを公開した。

Qwen4-35B-A3Bは、アリババのQwenチームが2026年12月4日にApache 2.0ライセンスで公開した、マルチモーダル入力に標準対応する重み公開型の混合エキスパート（Mixture of Experts、MoE）言語モデルである。

**別名:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## 主要な事実

- **開発元:** アリババのQwenチーム [1]
- **公開日:** 2026-12-04 [2]
- **ライセンス:** Apache 2.0 [2]
- **コンテキストウィンドウ:** 100万トークン（標準対応） [2]
- **API料金:** 100万トークン当たり入力0.06米ドル、出力0.36米ドル (時点 2026-12-08) [5]

## ファクトシート

- **開発元:** アリババのQwenチーム [1]
- **初回公開日:** 2026-12-04 [2]
- **アーキテクチャ:** Gated DeltaNetとQwen Sparse Attentionを組み合わせたMoE [4]
- **パラメータ数（公式）:** 主要部約350億（うち約30億が使用される）＋n-gram埋め込み200億＋MTP 20億 [2]
- **エキスパート:** ルーティング対象256個（うち8個を使用）＋共有1個 [2]
- **入出力の種類:** 入力はテキスト、画像、動画。出力はテキスト [2]
- **ライセンス:** Apache 2.0 [3]
- **デバイス上での実行デモ:** ISTA-DASLabの16 GB GPU向けGGUF版、Atomic ChatのiPhoneデモ [7]

## Qwen4-35B-A3Bの概要と公開

アリババのQwenチームは2026年12月4日にQwen4-35B-A3Bを発表し、Hugging Faceで標準形式とFP8形式の重みを公開した。あわせて、GitHubで`QwenLM/Qwen4`リポジトリを公開し、QwenCloudでマネージドAPIのエンドポイントを提供した。[1][2][3][6] Apache 2.0ライセンスで公開されたQwen4-35B-A3Bは、マルチモーダル入力に標準対応する基盤モデルで、テキスト、画像、動画を処理してテキストを出力する。標準の生成モードと拡張思考モードの両方に対応する。[2][5]

## Qwen4-35B-A3Bのアーキテクチャとパラメータ数の算定

Qwen4-35B-A3Bは、Gated DeltaNetによる線形注意機構の30層にQwen Sparse Attention（QSA）の10層を3対1の比率で交互に組み込んだ、全40層のハイブリッド注意機構を採用する。この構成により、標準で100万トークンのコンテキストウィンドウを実現する。[1][2][4] 各MoEブロックでは、トークンごとに256個のルーティング対象から選ばれた8個のエキスパートと、共有エキスパート1個が処理を行う。[2]

公式資料によって、パラメータ数の集計範囲が異なる。Hugging FaceのモデルカードとQwenCloudの掲載情報では、主要部のパラメータ約350億（うち約30億が使用される）に加え、n-gram埋め込みのパラメータ200億と複数トークン予測（multi-token prediction、MTP）のパラメータ20億を挙げている。一方、Hugging Faceの技術ブログでは、使用されるパラメータが約38億、層ごとの埋め込み（per-layer embedding、PLE）のパラメータが205億、総パラメータ数が約560億とされている。[2][4][5]

## Qwen4-35B-A3BのデプロイとAPI料金

Qwen4-35B-A3Bを自前の環境で推論に利用できるよう、アリババはHugging Faceで標準の重みと公式チェックポイント`Qwen4-35B-A3B-FP8`を提供している。vLLMとSGLangでの推論サーバーの運用方法も文書化されている。[2][3] 2026年12月8日時点で、QwenCloudのマネージドAPIでは、最大入力長は99万1,000トークン、標準出力の上限は12万8,000トークン、思考出力の上限は25万6,000トークンである。料金は100万トークン当たり、入力が0.06米ドル、出力が0.36米ドル、キャッシュ済み入力が0.003米ドルである。[5][6]

## Qwen4-35B-A3Bのコミュニティによる量子化とデバイス上での実行デモ

2026年12月6日、ISTA-DASLabは独自のGSQ-RCO手法を使ったQwen4-35B-A3Bの低ビットGGUF量子化版を公開した。公開された形式には`IQ2_S`、`Q2_K_XL`、`IQ3_XXS`、`IQ3_S`が含まれる。[7] `IQ3_XXS`構成では、GPUメモリに常駐する重みは14.03 GBで、トークン埋め込みとn-gram埋め込みをシステムRAMにオフロードすることで、16 GBの一般向けGPUに対応する。公開中のモデルカードには、5タスク平均で元の性能の100.2%を回復したと記載されているが、独立した第三者による再現性の確認は済んでいない。[7]

同じ2026年12月6日の18時41分（UTC）に、Atomic ChatチームはQwen4-35B-A3BをiPhone 16 Pro上でローカル実行したとするデモ動画を投稿した。[8][9] 投稿によると、開発者はモデルを24 GBの2ビットGGUF版に量子化し、元の精度の80%を維持したとしている。また、エキスパートの重みと12 GBのEngramテーブルをフラッシュストレージにオフロードし、8 GBのRAM容量内で実行したという。[8] Atomic Chatのデモ用ファイルがISTA-DASLabの公開したGGUF版と同じチェックポイントであることを示す証拠はない。2026年12月8日時点で、精度80%という主張の評価方法、デモ用ファイルを一般にダウンロードできるかどうか、トークン処理速度、発熱とバッテリー消費の挙動、ほかのデバイスとの互換性は、独立した第三者による検証を受けていない。[7][8]

## よくある質問

### Qwen4-35B-A3Bのパラメータ数が資料によって350億または560億とされるのはなぜか？

アリババのモデルカードとQwenCloudは、主要部のパラメータ約350億（うち約30億が使用される）を、n-gram埋め込みの200億および複数トークン予測の20億と分けて記載している。Hugging Faceのブログは、主要部に層ごとの埋め込みの205億を加えて総数を約560億とし、使用されるパラメータは約38億としている。 [2][4][5]

### Qwen4-35B-A3Bは16 GBの一般向けGPUで動作するか？

ISTA-DASLabのIQ3_XXS版など、低ビットのGGUF量子化版を使えば動作する。IQ3_XXS版では14.03 GBの重みをGPUメモリに置き、トークン埋め込みとn-gram埋め込みをシステムRAMにオフロードする。さまざまな処理での出力品質について、独立した第三者による検証は限られている。 [7]

### Atomic Chatは、どのようにQwen4-35B-A3BをiPhone 16 Pro上でローカル実行したとしているか？

2026年12月6日のXへの投稿によると、Atomic Chatの開発者は、24 GBの2ビットGGUF量子化版を使い、エキスパートの重みと12 GBのEngramテーブルをフラッシュストレージにオフロードして、8 GBのRAM容量内で実行したとしている。精度80%という主張、処理速度、ファイルの入手可否については、独立した第三者による検証が行われていない。 [8][9]

### Qwen4-35B-A3BのライセンスとQwenCloudでのAPI料金は？

Qwen4-35B-A3BとQwen4-35B-A3B-FP8はいずれもApache 2.0ライセンスで公開されている。QwenCloudの掲載料金は100万トークン当たり、入力が0.06米ドル、出力が0.36米ドル、キャッシュ済み入力が0.003米ドルである。 [2][3][5][6]

## 引用できる文

- Qwen4-35B-A3Bは、Gated DeltaNetによる線形注意機構の30層とQwen Sparse Attentionの10層を3対1の比率で組み合わせた40層構成で、標準で100万トークンのコンテキストウィンドウを備える。 [1][2][4]
- 公式資料では、主要部のパラメータ約350億（うち約30億が使用される）に加え、n-gram埋め込みの200億とMTPの20億を記載している。Hugging Faceのブログでは、使用されるパラメータは約38億、総数は約560億とされている。 [2][4][5]
- QwenCloudに掲載されているQwen4-35B-A3BのAPI料金は100万トークン当たり、入力が0.06米ドル、出力が0.36米ドル、キャッシュ済み入力が0.003米ドルである。 [5][6]
- ISTA-DASLabのIQ3_XXS GGUF版は、14.03 GBの重みをGPUメモリに置き、埋め込みをシステムRAMに配置する。モデルカードには、5タスク平均で元の性能の100.2%を回復したと記載されている。 [7]
- 2026年12月6日、Atomic Chatは、エキスパートの重みと12 GBのEngramテーブルをフラッシュメモリにオフロードし、Qwen4-35B-A3Bの24 GBの2ビットGGUF版をiPhone 16 Proの8 GBのRAM容量内で実行したと発表した。精度と実行性能は開発者の主張に基づく。 [8][9]

## 年表

- 2026-12-04: アリババのQwenチームが、Qwen4-35B-A3BとQwen4-35B-A3B-FP8をApache 2.0ライセンスでHugging Face、GitHub、QwenCloudに公開。 [1][2][3][6]
- 2026-12-04: Hugging Faceが、Gated DeltaNetとQwen Sparse Attentionを組み合わせた40層のアーキテクチャを詳述する技術解説を公開。 [4]
- 2026-12-06: ISTA-DASLabが、14.03 GBの重みを16 GBのGPUに収め、埋め込みをシステムRAMに置くGSQ-RCOによるGGUF量子化版を公開。 [7]
- 2026-12-06: Atomic Chatが、フラッシュストレージへのオフロードにより、Qwen4-35B-A3Bの24 GBの2ビットGGUF版をiPhone 16 Pro上でローカル実行したとするデモを公開。 [8]

## 出典

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). 公開 2026-12-04. https://github.com/QwenLM/Qwen4 (閲覧 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. 公開 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (閲覧 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. 公開 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (閲覧 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. 公開 2026-12-04. https://huggingface.co/blog/qwen4 (閲覧 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. 公開 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (閲覧 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. 公開 2026-12-04. https://docs.qwencloud.com/changelog/models (閲覧 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). 公開 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (閲覧 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). 公開 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (閲覧 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. 公開 2026-12-08. https://atomic.chat/ (閲覧 2026-12-08; tier 3: official site)

## このページを引用する

Mimirwiki. "Qwen4-35B-A3B." 版 87939c89, 2026-12-08. https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/ja/wiki/qwen4-35b-a3b](https://mimirwiki.com/ja/wiki/qwen4-35b-a3b)
