---
title: "FLUX 3.1 Video"
subtitle: "Black Forest Labsが開発した、参照素材に基づくマルチモーダルAI動画生成・編集モデル"
canonical_url: https://mimirwiki.com/ja/wiki/flux-3-1-video
language: ja
page_class: entity
revision_sha256: d2a0556c4f61ec269baef1bd878fcdb195191b70a51fc7ba38d90d30d0a3a3b0
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/ja/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/ja/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/ja/wiki/flux-3-1-video.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-video
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-video
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-video
  es: https://mimirwiki.com/es/wiki/flux-3-1-video
  de: https://mimirwiki.com/de/wiki/flux-3-1-video
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-video
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  it: https://mimirwiki.com/it/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/ja/wiki/flux-3-1-video](https://mimirwiki.com/ja/wiki/flux-3-1-video)

# FLUX 3.1 Video

> FLUX 3.1 Videoは、Black Forest Labsが2026年12月9日に公開したAI動画モデルである。2026年8月のFLUX 3 Videoの後継で、FLUX 3.1 Imageとは別の製品である。単一のエンドポイントで、画像・動画・音声を合わせて最大8点の参照素材からの動画生成、テキストや画像からの動画生成、動きの参照元となる動画からのモーション転写、プロンプトによる動画編集に対応する。すべての出力に音声が付き、2026年12月23日までの公開記念割引期間中はAPI料金が1秒あたり0.05米ドルからとなる。

FLUX 3.1 Videoは、Black Forest Labsが2026年12月9日に公開した、参照素材に基づくマルチモーダルAI動画生成・編集モデルである。1回のリクエストで画像、動画クリップ、音声トラックを組み合わせて入力し、映像と同期した音声付きの5〜20秒の動画を720pから4Kまでの解像度で生成できる。

**別名:** Black Forest Labs FLUX 3.1 Video, FLUX 3.1 Video API

## 主要な事実

- **開発元:** Black Forest Labs [1]
- **公開日:** 2026-12-09 [5]
- **動画の長さと解像度:** 5〜20秒、720p、1080p、1440p（2K）、4K [2]
- **参照入力:** 画像、動画クリップ、音声を合わせて最大8点 [2]
- **API料金（割引適用時）:** 1秒あたり0.05〜0.22米ドル（2026年12月23日まで50%割引） (時点 2026-12-11) [2]

## ファクトシート

- **モデル名:** FLUX 3.1 Video [1]
- **開発元:** Black Forest Labs [1]
- **公開日:** 2026-12-09 [5]
- **前身モデル:** FLUX 3 Video（2026年8月4日公開） [4]
- **入力形式:** テキスト、画像、動画、音声（参照素材は最大8点） [2]
- **出力形式:** 音声付きMP4動画（5〜20秒） [2]
- **対応解像度:** 720p、1080p、1440p（2K）、4K [2]
- **アスペクト比:** 21:9、16:9、4:3、1:1、3:4、9:16、2:1、9:21 [3]
- **提供先:** BFL API、fal、OpenRouter、Havincy [2]
- **音声生成:** 常に有効（Havincyでは無効化できない） [6]

## FLUX 3.1 Videoの公開と製品の系譜

Black Forest Labsは2026年12月9日、自社APIと、fal、OpenRouter、Havincyなどの提携プラットフォームでFLUX 3.1 Videoを公開した。[1][2][5][6] 前身のFLUX 3 Videoは2026年8月4日に一般提供が始まり、テキストや画像から音声を同時生成する20秒の動画を作成できるようになった。FLUX 3.1 Videoは[FLUX 3.1 Image](https://mimirwiki.com/ja/wiki/flux-3-1-image)とは別の製品である。[4][6]

FLUX 3.1 Videoは、動画生成と編集を単一のエンドポイントで提供し、入力に応じて処理内容を決定する。[1][2] 複数の参照素材からの動画生成、テキストや画像からの動画生成、ECの商品カタログ向けのバーチャル試着、動きの参照元となる動画からのモーション転写、プロンプトによる動画編集に対応する。[1][2]

## FLUX 3.1 Videoの参照入力と技術仕様

FLUX 3.1 Videoは1回のリクエストで画像、動画クリップ、音声トラックを合わせて最大8点の参照素材を受け付ける。プロンプトでは「画像1」「動画1」「音声1」のように素材を直接指定できる。[2][6] Black Forest Labsによると、このモデルはカットが変わっても登場人物の顔や衣服、商品の外観を保つことができる。また、動きの参照元となる動画から動作とタイミングを抽出し、演者や背景を参照画像にある人物や場面に置き換えることができる。[1][2]

生成する動画の長さは5〜20秒の範囲で1秒刻みで指定できる。アスペクト比は8種類（21:9、16:9、4:3、1:1、3:4、9:16、2:1、9:21）、解像度は720p、1080p、1440p（2K）、4Kに対応する。[2][3] 提携先のHavincyの資料によると、1080pと4Kの出力は720pで生成してからアップスケーラーで指定の解像度に引き上げる。各参照動画クリップは冒頭の20秒のみが使われ、音声は常に生成される。[6]

## FLUX 3.1 Videoの料金と開発元が公表した性能

2026年12月11日時点で、falとOpenRouterのFLUX 3.1 Videoの料金は出力動画の長さに応じて秒単位で計算され、参照画像、動画クリップ、音声には追加料金がかからない。falでは2026年12月23日まで公開記念の50%割引が適用される。[2][3] falの通常料金は、処理内容、モード、解像度に応じて1秒あたり0.10〜0.44米ドルである。[2][6]

| 処理内容とモード | 720p（割引 / 通常） | 1080p（割引 / 通常） | 1440p / 2K（割引 / 通常） | 4K（割引 / 通常） |
| --- | --- | --- | --- | --- |
| テキストまたは画像から動画生成（高速） | $0.05 / $0.10 | $0.10 / $0.20 | $0.13 / $0.26 | $0.195 / $0.39 |
| テキストまたは画像から動画生成（高品質） | $0.06 / $0.12 | $0.11 / $0.22 | $0.14 / $0.28 | $0.205 / $0.41 |
| 参照素材から動画生成（高速） | $0.055 / $0.11 | $0.105 / $0.21 | $0.14 / $0.28 | $0.21 / $0.42 |
| 参照素材から動画生成（高品質） | $0.065 / $0.13 | $0.115 / $0.23 | $0.15 / $0.30 | $0.22 / $0.44 |

Havincyでは、720pの5秒動画を90クレジットから生成できる。[6] Black Forest Labsは公開時の発表で、FLUX 3.1 Videoが2026年12月9日時点でDesign Arena by Intelligenceの参照素材からの動画生成に関する2つのランキングで、いずれも登場時に1位を獲得したと報告した。同社によると、高品質モードでは2枚の参照画像から720pの5秒動画を28.1秒で生成し、その生成速度はモデル平均の2.4倍を超えた。[1]

## FLUX 3.1 VideoのAPI利用規約と未確認事項

欧州生成映画協会（European Generative Film Association、EuGFA）は2026年12月10日付の報告で、参照素材からの動画生成には、制作時のスチル写真、撮影映像、録音した声などのアップロードが必要だと述べた。同協会が指摘したBlack Forest LabsのEU向けAPIサービス利用規約（2026年8月26日改定）第2条(b)は、入力と出力について、全世界で有効な永続的、取消不能、非独占的かつサブライセンス可能なライセンスを同社に付与する。このライセンスには、同社のAIモデルの学習と改善に利用する権利も含まれる。[5] EuGFAはまた、EUのAI法第50条に基づいて出力がAI生成であることをどのように表示するかについて、製品公開ページに記載がなかったと指摘した。OpenRouterでは、同サービス経由で利用するAPIの比較欄に「プロンプトの学習利用なし：はい」と記載されている。[3][5]

Black Forest Labsは、企業がファインチューニング用にFLUXのモデル重みのライセンスを取得できるとしている。2026年12月11日時点の公開資料には、FLUX 3.1 Videoの重みを取得して自社環境で運用できるかどうかや、商用ライセンスの条件について詳しい記載がない。また、同社が引用したDesign Arenaのランキング以外に、独立した再現可能な品質ベンチマークは公表されていない。[1][5]

## よくある質問

### FLUX 3.1 Videoでは、1回のリクエストでどのような入力を組み合わせられるか。

画像、動画クリップ、音声トラックを合わせて最大8点の参照素材を1回のリクエストで入力できる。併せて送信するテキストプロンプトでは、「画像1」「動画1」「音声1」のように各素材を指定できる。 [1][2]

### FLUX 3.1 Videoの料金は1秒あたりいくらか。

2026年12月11日時点で、falとOpenRouterの公開記念料金は、720pの高速モードでテキストまたは画像から動画を生成する場合の1秒あたり0.05米ドルから、4Kの高品質モードで参照素材から動画を生成する場合の0.22米ドルまでである。2026年12月23日までは、1秒あたり0.10〜0.44米ドルの通常料金から50%割り引かれる。 [2][3]

### FLUX 3.1 VideoはFLUX 3 VideoやFLUX 3.1 Imageとどう違うか。

FLUX 3.1 Videoは2026年8月4日公開のFLUX 3 Videoの後継で、単一のエンドポイントに複数の参照素材からの動画生成、動きの参照元となる動画からのモーション転写、動画編集、アップスケーリングによる4K出力が加わった。FLUX 3.1 Imageとは別の動画モデルである。 [1][4][6]

### EuGFAは、FLUX 3.1 Videoに関するBlack Forest LabsのEU向けAPI利用規約について何を指摘したか。

EuGFAは2026年12月10日、Black Forest LabsのEU向けAPIサービス利用規約（2026年8月26日改定）第2条(b)により、同社がアップロードされた入力と出力をAIモデルの学習と改善に利用できると報告した。同規約には、学習への利用を拒否する手続き（オプトアウト）についての記載がないという。 [5]

## 引用できる文

- Black Forest Labsは2026年12月9日、参照素材、テキスト、画像からの動画生成と動画編集に一つのモデルで対応するFLUX 3.1 Videoを公開した。 [1][5]
- FLUX 3.1 Videoは1回のリクエストで画像、動画、音声の参照素材を合わせて最大8点受け付け、720pから4Kまでの解像度で5〜20秒の音声付き動画を出力する。 [2][6]
- 2026年12月11日時点で、falのFLUX 3.1 Videoの通常料金は出力動画1秒あたり0.10〜0.44米ドルで、2026年12月23日までの公開記念50%割引期間中は0.05〜0.22米ドルである。 [2]
- Black Forest Labsは、FLUX 3.1 Videoが2026年12月9日時点でDesign Arenaの参照素材からの動画生成ランキングで1位となり、2点の参照素材から720pの5秒動画を28.1秒で生成したと報告した。 [1]
- EuGFAは、Black Forest Labsが2026年8月26日に改定したEU向けAPIサービス利用規約により、同社にアップロードされた入力と出力をAIモデルの学習に利用するライセンスが付与されると指摘した。 [5]

## 年表

- 2026-08-04: Black Forest LabsがFLUX 3 Videoの一般提供を開始する。テキストや画像から、映像と音声を同時に生成できる。 [4]
- 2026-08-26: Black Forest LabsがEU向けAPIサービス利用規約を改定する。EuGFAは後に、FLUX 3.1 Videoへの参照素材のアップロードに関連してこの規約を引用する。 [5]
- 2026-12-09: Black Forest Labsが自社APIと、falなどの提携プラットフォームでFLUX 3.1 Videoを公開する。 [5][6]
- 2026-12-10: EuGFAがFLUX 3.1 Videoの料金とEU向けAPI利用規約に関する報告を公表し、Havincyが自社の動画制作スタジオで同モデルを利用できると発表する。 [5][6]

## 出典

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (閲覧 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (閲覧 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (閲覧 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. 公開 2026-08-04. https://bfl.ai/blog/flux-3-video (閲覧 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. 公開 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (閲覧 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. 公開 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (閲覧 2026-12-11; tier 3: official site)

## このページを引用する

Mimirwiki. "FLUX 3.1 Video." 版 d2a0556c, 2026-12-11. https://mimirwiki.com/ja/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/ja/wiki/flux-3-1-video](https://mimirwiki.com/ja/wiki/flux-3-1-video)
