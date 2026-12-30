---
title: "MAGI-2"
subtitle: "Sand AIによる音声付き動画生成オープンウェイトモデル"
canonical_url: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
language: ja
page_class: entity
revision_sha256: f1094bf41d5d9763b4d4d10a237aef1a0b565f25065fe605512ad9ded431404c
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/ja/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/ja/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/ja/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/ja/wiki/sand-ai-magi-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/sand-ai-magi-2
  ko: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
  zh: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
  es: https://mimirwiki.com/es/wiki/sand-ai-magi-2
  de: https://mimirwiki.com/de/wiki/sand-ai-magi-2
  fr: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
  pt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  it: https://mimirwiki.com/it/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/sand-ai-magi-2](https://mimirwiki.com/ja/wiki/sand-ai-magi-2)

# MAGI-2

> MAGI-2は、テキストまたは参照メディアから動画とステレオ音声を同時に生成するSand AIのオープンウェイトAIモデルであり、非商用利用に限り無償でライセンスされている。営利組織によるあらゆる利用を含む商用利用には、規模や収益にかかわらずSand AIからの書面によるライセンスが必要となる。公開された重みは総パラメータ数4,820億、トークンあたり約270億のアクティブパラメータを備え、44.1 kHzのステレオ音声を伴う540pまたは720pの動画を生成する。965 GBのモデルを標準のコードで実行するには、各約240 GBのメモリを搭載したGPUが8基必要である。別ツールのvLLM-Omniを使用すれば、8基の80 GB GPUで実行できる。

MAGI-2は、テキストやメディアのプロンプトから、動画と同期した音声を単一の処理パスで生成するAIモデルである。Sand AIはMAGI-2をオープンウェイトモデルとして公開しており、誰でもモデルの重みファイルをダウンロードできる。

**別名:** Sand AI MAGI-2, sand-ai/MAGI-2

## 主要な事実

- **開発元:** Sand AI (SANDAI PTE. LIMITED) [3]
- **パラメータ数（オープンウェイト）:** 総計4,820億、トークンあたり約270億がアクティブ [1]
- **オープンウェイトの出力:** 540pまたは720p動画（25または12.5 fps）+ 44.1 kHzステレオ音声 [1]
- **ファイルサイズ:** モデル本体965 GB + Qwen3.5-27Bテキストエンコーダ56 GB [1]
- **標準のGPU要件:** 各約240 GBのメモリを搭載したGPU 8基（ピーク時約195 GB〜約233 GB） [2]
- **ライセンス:** MAGI Model Community License v1.0（契約なしでは非商用のみ） [3]

## ファクトシート

- **モデル名:** MAGI-2 [1]
- **開発元:** Sand AI (SANDAI PTE. LIMITED) [3]
- **発表日:** 2026年11月24日 [4]
- **オープンウェイト公開日:** 2026年12月29日 [1]
- **パラメータ数（公開版）:** 総計4,820億、トークンあたり約270億がアクティブ [1]
- **アーキテクチャ:** 40層Mixture-of-Experts（混合エキスパート）拡散トランスフォーマー [1]
- **オープンウェイトの出力:** 540pまたは720p（25または12.5 fps）、ステレオ44.1 kHz音声 [1]
- **主なモデルファイル:** 965 GB (bf16) + Qwen3.5-27B (56 GB) およびVAE群 [1]
- **標準ハードウェア:** 各約240 GBのメモリを搭載したGPU 8基 [2]
- **代替ランタイム:** vLLM-Omni (0.34.0以降) がFP8により80 GB H100 GPU 8基をサポート [8]
- **ライセンス:** MAGI Model Community License v1.0（2026年12月29日） [3]
- **前身モデル:** MAGI-1 (Apache 2.0)、MAGI-2 Preview（1,140億、2026年8月） [4]

## MAGI-2の概要

MAGI-2は、Sand AIが開発したAIモデルであり、動画とそれに同期したステレオ音声を1回の処理パスで同時に生成する。[1][2] 2026年12月29日、Sand AIはHugging Faceでモデルファイルを、GitHubで実行用コードを公開した。[1][2]

ユーザーはMAGI-2に対して、テキストのみ、テキストと開始画像、またはテキストと参照用の画像・動画クリップ・音声を入力できる。[1] モデルは動画、音声、テキストを1つの共有タイムライン上でまとめて処理する。[1]

Sand AIが2026年11月24日に発表したバージョンは、12月に公開されたファイルとは仕様が異なる。[1][4]

- **発表時のバージョン:** 総パラメータ数は4,800億（うちアクティブは約2,80億ではなく約280億）で、1080p・25 fpsで最大30秒のクリップを生成する。[4][9] 最大20個の参照ファイル（画像10個、動画5個、音声クリップ5個）を受け付ける。[4][9] 1080pの映像は、動画を拡大する追加ステップによって得られる。[4]
- **公開されたファイル:** 総パラメータ数は4,820億で、約270億がアクティブである。拡大ステップなしで、540pまたは720pの動画を直接生成する。[1][2]

## オープンウェイトモデルの仕様

以下の表は、公開されたMAGI-2の重みについて、Sand AIのHugging FaceモデルカードおよびGitHubの推論リポジトリに記載されている主要な技術仕様をまとめたものである。[1][2]

| 仕様項目 | 値 |
| --- | --- |
| パラメータ数 | 総計4,820億、トークンあたり約270億がアクティブ |
| 対応入力 | テキスト / テキスト＋先頭フレーム画像 / テキスト＋参照用の画像・動画・音声 |
| 出力形式 | 540pまたは720p、25または12.5 fps、44.1 kHzステレオ音声 |
| アスペクト比 | 16:9, 9:16, 4:3, 3:4, 1:1, 21:9 |
| モデルファイル | モデル本体が965 GB。56 GBのQwen3.5-27Bテキストエンコーダやその他の構成要素は別ファイル |

MAGI-2は各クリップを16ステップで構築する。[1] 多数の専門パーツのうち一部のみが各入力断片を処理する混合エキスパート（Mixture-of-Experts）設計を採用している。[1] 4,820億のパラメータのうち一度にアクティブになるのが約270億にとどまるのはこのためである。[1] 動画デコーダ（0.4 GB）、動画エンコーダ（2.8 GB）、音声エンコーダ（0.6 GB）も個別にダウンロードする形式となっている。[1]

## MAGI-2の実行に必要なハードウェア

Sand AIの公式コードでは、各約240 GBのメモリを搭載したGPUが8基必要となる。[1][2] 各GPUは約146 GBのモデルデータを保持し、テキストの読み込み中にメモリ使用量がピークの約195 GBに達する。[2] 720p・25 fpsで30秒のクリップを生成する場合、ピーク時のメモリ使用量は約233 GBまで上昇する。[2]

80 GBや141 GBのGPUでは、この方法でモデルを保持することはできない。[1][2] 別のオープンソースツールであるvLLM-Omni（vLLM 0.34.0以降）を使用すると、80 GBのNVIDIA H100 GPU 8基でMAGI-2を実行できる。[7][8] このツールはモデルをより小さな数値形式（FP8）で格納し、40層のうち32層をコンピュータのメインメモリから読み込む。[7][8] 別のオープンソースツールであるSGLangもMAGI-2をサポートしている。[1]

2026年12月29日のブログ記事において、vLLMチームは8基のNVIDIA B300 GPU上で10秒間の720pクリップの生成時間を計測した。[7] 4種類の精度設定すべてにおいて、生成には約2分（111.58〜116.05秒）を要した。[7] vLLMの執筆者らは、各構成について複数回の反復実行ではなく1回のみ計測したと注記している。[7]

## ライセンス条件と商用利用の制限

Sand AIは、2026年12月29日付の独自の「MAGI Model Community License Agreement v1.0」の下でMAGI-2を公開した。[1][3] 個人および非営利組織は、非商用目的に限り、無償でモデルのダウンロード、実行、改変、共有を行うことができる。[3]

MAGI-2、その派生モデル、またはその出力を商用利用する場合は、事前にSand AIから別途書面によるライセンスを取得する必要がある。[3] このライセンスでは、社内テストを含め、営利組織によるあらゆる利用が商用利用とみなされる。[1][3] 収益の少なさ、ユーザー数の少なさ、または小規模であることを理由とする免除規定は存在しない。[3]

また、このライセンスは、他のAIモデルを訓練するためにMAGI-2やその出力を使用することを禁じている。[3] 前身のMAGI-1は、商用利用を認めるApache 2.0ライセンスの下で公開されていた。[10]

## 公開の経緯と関連するMAGIのバージョン

Sand AIは以前、Apache 2.0ライセンスの下でMAGI-1を公開した。[10] 2026年8月5日には、総パラメータ数約1,140億、アクティブパラメータ数約60億のMAGI-2 Previewを発表した。[4][5] 続いて2026年11月24日、Sand AIはフルバージョンのMAGI-2を発表し、オープンウェイトを後日公開すると予告した。[4][9]

Sand AIは2026年12月20日にMAGI-2用のHugging Faceリポジトリを作成し、同年12月29日にモデルの重み、推論コード、およびCommunity License v1.0を公開した。[1][2][3] 同日、vLLMチームはvLLM-OmniにおけるMAGI-2の公開初日（デイゼロ）サービング対応を発表した。[7]

また、Sand AIは自社のホームページ上で、VidMuse上で試すことができるより新しいモデル「MAGI-2.5」も紹介している。[6] Sand AIによると、MAGI-2.5は音声付きの1080p動画を最大30秒まで1回の処理パスで生成するという。[6]

## よくある質問

### MAGI-2とは何ですか？

MAGI-2は、テキストや参照メディアから動画と同期したステレオ音声を1回の処理パスで同時に生成する、Sand AIのオープンウェイトAIモデルです。Sand AIは2026年12月29日、4,820億パラメータのオープンウェイトをHugging Faceで公開しました。 [1][2]

### MAGI-2を商用利用できますか？

Sand AIから別途書面によるライセンスを取得した場合にのみ可能です。MAGI Model Community License v1.0は非商用目的での無償利用を認めていますが、営利組織による利用は社内テストであってもすべて商用利用とみなされます。この規則は収益やユーザー数にかかわらず適用されます。 [1][3]

### MAGI-2にはどのようなハードウェアが必要ですか？

Sand AIの公式コードでは、各約240 GBのメモリを搭載したGPUが8基必要です。メモリ使用量のピークは約195 GBで、30秒の720pクリップでは233 GBに達します。vLLM-Omniを使用すれば、8基の80 GB H100 GPUでも動作します。 [2][7][8]

### MAGI-2はどの解像度を生成しますか？

公開されたMAGI-2のファイルは、毎秒25フレームまたは12.5フレームで、540pまたは720pの動画を直接生成します。Sand AIが2026年11月に発表したバージョンは、動画を拡大する追加ステップを用いることで、1080pで最大30秒のクリップを生成します。 [1][4][9]

### MAGI-2は音声を生成しますか？

はい。MAGI-2は単一の処理パスで動画と同時に44.1 kHzのステレオ音声を生成し、両者を1つの共有タイムライン上で処理します。 [1][2]

### MAGI-2はMAGI-1とどのように違いますか？

MAGI-2は4,820億パラメータの混合エキスパート（Mixture-of-Experts）モデルで動画とともに同期したステレオ音声を生成し、非商用限定のMAGI Model Community License v1.0を採用しています。これに対し、Sand AIはMAGI-1を商用利用が可能なApache 2.0ライセンスの下で公開していました。 [1][3][10]

## 引用できる文

- Sand AIは2026年12月29日、オープンウェイトの音声・動画モデルであるMAGI-2をHugging FaceおよびGitHubで公開した。 [1][2]
- 公開されたMAGI-2のチェックポイントは総パラメータ数4,820億（トークンあたり約270億がアクティブ）であり、44.1 kHzのステレオ音声を伴う540pまたは720pの動画を出力する。 [1]
- Sand AIが2026年11月24日に発表したMAGI-2のバージョンは、4,800億のパラメータ（約280億がアクティブ）を持ち、拡大処理された1080pで最大30秒のクリップを生成し、最大20個の参照ファイルを受け付ける。 [4][9]
- Sand AIの標準bf16コードでMAGI-2を実行するには、各約240 GBのメモリを搭載したGPUが8基必要であり、965 GBの主要な重みファイルに加えて56 GBのQwen3.5-27Bテキストエンコーダをダウンロードする必要がある。 [1][2]
- vLLM-Omni（vLLM 0.34.0以降）は、FP8精度と40層中32層のホストオフロードを使用することで8基の80 GB H100 GPU上でのMAGI-2をサポートしており、B300での単回実行テストでは10秒の720pクリップを111.58〜116.05秒で生成した。 [7][8]
- MAGI Model Community License v1.0の下では、MAGI-2は非商用利用に限り無償であり、規模を問わずあらゆる商用利用には書面による契約が必要とされ、その出力を用いて他のAIモデルを訓練することは禁止されている。 [3]
- Sand AIは以前Apache 2.0の下でMAGI-1を公開し、2026年8月5日に1,140億パラメータのMAGI-2 Previewを立ち上げ、ホームページ上ではVidMuseでのホスト型アクセス向けにMAGI-2.5を案内している。 [4][5][6][10]

## 年表

- 2026-08-05: Sand AIが総パラメータ数約1,140億、アクティブパラメータ数約60億のMAGI-2 Previewを発表した。 [4][5]
- 2026-11-24: Sand AIが4,800億パラメータのフルバージョンMAGI-2を発表し、オープンウェイトを後日公開すると表明した。 [4][9]
- 2026-12-20: Sand AIがHugging Face上にsand-ai/MAGI-2リポジトリを作成した。 [1]
- 2026-12-29: Sand AIがCommunity License v1.0の下で4,820億パラメータのオープンウェイトMAGI-2チェックポイントを公開し、同時にvLLM-Omniによる初日対応が行われた。 [1][3][7]

## 出典

1. sand-ai/MAGI-2. Hugging Face. 公開 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (閲覧 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (閲覧 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. 公開 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (閲覧 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. 公開 2026-11-24. https://sand.ai/blog/magi-2/ (閲覧 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (閲覧 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (閲覧 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. 公開 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (閲覧 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (閲覧 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. 公開 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (閲覧 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (閲覧 2026-12-29; tier 3: official site)

## このページを引用する

Mimirwiki. "MAGI-2." 版 f1094bf4, 2026-12-29. https://mimirwiki.com/ja/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/ja/wiki/sand-ai-magi-2](https://mimirwiki.com/ja/wiki/sand-ai-magi-2)
