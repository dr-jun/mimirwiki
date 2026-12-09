---
title: "PaddleOCR-VL-1.8"
subtitle: "PaddlePaddleが開発した2段階構成の小型視覚言語文書解析モデル"
canonical_url: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
language: ja
page_class: entity
revision_sha256: 1bbeeb9286f4580484796a1d81b6206e04cfc7598ea85846f1b331982249184c
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8](https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8は、PaddlePaddleチームが2026年12月にApache-2.0ライセンスで公開したオープンソースの文書解析モデルで、PaddleOCR 3.8.0の既定のパイプラインである。PP-DocLayoutV4によるレイアウト解析と9億パラメータの視覚言語モデルによる認識の2段階で処理し、撮影されたページや変形のあるページ、まれな漢字、中国の少数民族の文字体系に対応することを重視している。

PaddleOCR-VL-1.8は、PaddlePaddleチームが2026年12月に公開した小型の視覚言語文書解析システムで、画像やPDFから構造化されたテキスト、表、数式、読み順を抽出する。新しいレイアウト解析モデルPP-DocLayoutV4と、9億パラメータの領域認識用視覚言語モデルを組み合わせており、PaddleOCR 3.8.0の既定の文書解析パイプラインとして採用されている。

**別名:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## 主要な事実

- **開発元:** PaddlePaddleチーム [1]
- **公開日:** 2026年12月3日（v3.8.0） [6]
- **認識モデルの規模:** 9億パラメータ [1]
- **ライセンス:** Apache-2.0 (時点 2026-12-07) [3]

## ファクトシート

- **開発元:** PaddlePaddleチーム（Cheng Cuiら） [2]
- **技術報告書:** arXiv:2612.04209（2026年12月2日） [2]
- **ソフトウェアリリース:** PaddleOCR v3.8.0（2026年12月3日） [6]
- **レイアウトモデル:** PP-DocLayoutV4 [2]
- **認識モデル:** 9億パラメータの視覚言語モデル [1]
- **ライセンス:** Apache-2.0 (時点 2026-12-07) [3]
- **処理速度（A100）:** 毎秒4.34ページ（開発元の報告値） (時点 2026-12-04) [1]
- **Pythonの動作要件:** Python 3.9以降およびPaddleX 3.8.x (時点 2026-12-03) [6]

## PaddleOCR-VL-1.8の2段階アーキテクチャとPP-DocLayoutV4

PaddleOCR-VL-1.8は、レイアウト解析と領域単位の認識を分けるPaddleOCR-VLシリーズの2段階アーキテクチャを踏襲している。[1][2] 情報量の多いページ全体を大規模なエンドツーエンドのマルチモーダルモデルに入力する方式とは異なり、第1段階で各領域の位置と読み順を特定し、9億パラメータの視覚言語認識モデルが切り出された要素を一つずつ読み取る。[1]

第1段階には、新たにPP-DocLayoutV4が導入された。このモデルは、四辺形の境界ボックスを予測し、必要に応じて変形を補正できるようにページの幾何形状を推定する。また、直後に続く要素と先行する要素の関係を同時にモデル化し、1回の順伝播でレイアウト要素の読み順を決定する。[2][6] 複数ページの文書では、ページをまたぐ表の結合、見出し階層の再構成、分断された段落の再結合に対応する。[6]

## PaddleOCR-VL-1.8のロングテール認識と対応文字体系

PaddleOCR-VL-1.8は、実際のスキャン画像や写真で依然として誤認識が生じやすい、まれな漢字、少数民族の文字体系、古書、複雑な表、数式などを対象としている。[1][2] 技術報告書（arXiv:2612.04209）によると、開発チームは、データ汚染を除いたデータ収集、合意に基づくラベル付け、対象を絞った合成データの生成、誤り分析に基づく反復改善によって、認識モデルの学習データを再構築した。[2]

PaddleOCR v3.8.0のリリースノートでは、まれな漢字の認識精度が47.92%から98.91%に向上したと報告されている。[6] 中国の少数民族の8つの文字体系を対象とするCMLOCRBenchでは、PaddleOCR-VL-1.8は0.868（1-CER、平均認識精度86.8%）を記録し、伝統的なモンゴル文字と涼山標準イ文字（Liangshan Standard Yi）に標準で対応する。[2][6]

## PaddleOCR-VL-1.8の開発元によるベンチマーク評価と推論処理速度

PaddlePaddleチームは、4つの公開文書解析ベンチマークでPaddleOCR-VL-1.8を評価した。4つのベンチマークの平均スコアは93.58で、著者らが評価したOCR特化モデルおよび汎用マルチモーダルモデルの中で、総合スコアが最も高かった。[1][2]

| ベンチマーク | 開発元の報告スコア |
| --- | --- |
| OmniDocBench v1.6 | 97.44 |
| Real5-OmniDocBench | 94.67 |
| Wild-OmniDocBench | 91.18 |
| MDPBench（17言語） | 91.02 |

推論サービスの処理速度について、PaddlePaddleチームは、同時処理数が多い条件で、NVIDIA A100 GPU 1基あたり毎秒4.34ページの文書解析を報告している。[1] ベンチマークのスコアと処理速度の測定値はいずれも開発元の報告値である。公開時の資料には、独立した第三者による再現検証の結果や、スキャン品質、言語、ハードウェア構成が異なる条件での性能は記載されていない。[1][2]

## PaddleOCR-VL-1.8の導入方法とPaddleOCR 3.8.0への統合

PaddleOCR-VL-1.8は、2026年12月3日にApache-2.0ライセンスで公開されたPaddleOCR v3.8.0で、既定の文書解析パイプラインに採用された。[3][5][6] パイプラインの実行には、Python 3.9以降とPaddleX 3.8.xが必要である。[6]

リリースノートとドキュメントによると、導入方法には、ローカル推論、Transformersを使った領域認識、標準的なNVIDIA GPUおよびSM120 GPU向けのオンライン・オフライン用Dockerイメージ（vLLM 0.19.0のサーバーイメージを共有）、対応するPaddleX 3.8のイメージとSDKを使った高安定性サービング（HPS）がある。[4][5][6]

## よくある質問

### PaddleOCR-VL-1.8とは何か？

PaddleOCR-VL-1.8は、PaddlePaddleチームが2026年12月に公開した2段階構成の視覚言語文書解析システムである。レイアウト解析モデルPP-DocLayoutV4と9億パラメータの視覚言語認識モデルを組み合わせており、PaddleOCR 3.8.0の既定の文書解析パイプラインとして採用されている。 [1][2][6]

### PaddleOCR-VL-1.8がレイアウト解析と文字認識を分ける理由は何か？

処理を分けることで、PP-DocLayoutV4は、各領域の四辺形の位置特定、読み順の決定、必要に応じたページ形状の補正を1回の処理で担い、9億パラメータの小型視覚言語認識モデルは、切り出された領域を一つずつ認識する処理に専念できる。 [1][2][6]

### 開発元が報告したPaddleOCR-VL-1.8のベンチマークスコアは？

PaddlePaddleチームは、OmniDocBench v1.6で97.44、Real5-OmniDocBenchで94.67、Wild-OmniDocBenchで91.18、17言語を対象とするMDPBenchで91.02（平均93.58）と報告した。A100 GPU 1基での処理速度は毎秒4.34ページだった。 [1][2]

### PaddleOCR-VL-1.8では、どの文字体系への対応が追加され、ロングテール認識はどう改善されたか？

開発元の報告によると、まれな漢字の認識精度は47.92%から98.91%に向上し、中国の少数民族の8つの文字体系を対象とするCMLOCRBenchでは、平均認識精度86.8%（1-CERで0.868）を記録した。また、伝統的なモンゴル文字と涼山標準イ文字に標準で対応した。 [2][6]

## 引用できる文

- PaddleOCR-VL-1.8は、2段階の文書解析パイプラインで、レイアウトモデルPP-DocLayoutV4と9億パラメータの視覚言語認識モデルを組み合わせている。 [1][2]
- PaddleOCR-VL-1.8は、2026年12月3日に公開されたPaddleOCR v3.8.0で、既定の文書解析パイプラインに採用された。 [5][6]
- 開発元の評価では、PaddleOCR-VL-1.8はOmniDocBench v1.6で97.44、Real5-OmniDocBenchで94.67、Wild-OmniDocBenchで91.18、MDPBenchで91.02を記録した。 [1][2]
- PaddlePaddleチームは、NVIDIA A100 GPU 1基でのPaddleOCR-VL-1.8の文書解析速度を毎秒4.34ページと報告している。 [1]
- PaddleOCR-VL-1.8は、中国の少数民族の8つの文字体系を対象とするCMLOCRBenchで0.868（1-CER）を記録し、伝統的なモンゴル文字と涼山標準イ文字に標準で対応する。 [2][6]

## 年表

- 2026-12-02: PaddlePaddleチームが、PaddleOCR-VL-1.8の技術報告書をarXivに投稿（arXiv:2612.04209）。 [2]
- 2026-12-03: PaddleOCR-VL-1.8とPP-DocLayoutV4を組み合わせた文書解析パイプラインを既定とするPaddleOCR v3.8.0がGitHubで公開される。 [6][5]
- 2026-12-04: PaddlePaddleチームが、PaddleOCR-VL-1.8のリリース記事をHugging Faceで公開。 [1]
- 2026-12-06: Hugging Faceで、PaddlePaddle/PaddleOCR-VL-1.8のモデルカードがApache-2.0ライセンスのもとで更新される。 [3]

## 出典

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). 公開 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (閲覧 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). 公開 2026-12-02. https://arxiv.org/abs/2612.04209 (閲覧 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). 公開 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (閲覧 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (閲覧 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (閲覧 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). 公開 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (閲覧 2026-12-07; tier 3: official site)

## このページを引用する

Mimirwiki. "PaddleOCR-VL-1.8." 版 1bbeeb92, 2026-12-07. https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8](https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8)
