---
title: "OCRia-nano"
subtitle: "LlamaIndexがオープンソースのローカルパーサーLiteParse向けに公開したCPU最適化オープンウェイト文書OCR・レイアウト解析モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/ocria-nano
language: ja
page_class: entity
revision_sha256: 3d35ae592186539503bf47b9ffee64bcf9a144c61dda61d50919e754ab9660fb
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/ocria-nano.md
  txt: https://mimirwiki.com/ja/wiki/ocria-nano.txt
  json: https://mimirwiki.com/ja/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/ja/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/ja/wiki/ocria-nano](https://mimirwiki.com/ja/wiki/ocria-nano)

# OCRia-nano

> 2026年11月23日に公開された810万パラメータのOCRia-nano-1論文に続き、LlamaIndexは2026年12月10日にOCRia-nano-1.5をリリースしました。1.5パイプラインは合計3,200万パラメータでテキスト検出、認識、レイアウトモデルを再構築しており、LlamaIndexの16コアCPUベンチマークで毎秒26ページを達成し、オープンウェイトはHugging Face上で修正OpenRAILライセンスのもと配布されています。

OCRia-nanoは、LlamaIndexがオープンソースのローカル文書パーサーLiteParse向けに開発したCPUベースの文書認識・解析モデル群であり、サーバー用GPUを必要とせずにスキャン文書やネイティブ文書からテキスト、表、読み順を抽出します。

**別名:** OCRia-nano-1.5, OCRia-nano-1

## 主要な事実

- **開発元:** LlamaIndex [1]
- **最新バージョン:** OCRia-nano-1.5 (2026年12月10日) [1]
- **パイプライン規模 (1.5):** 3,200万パラメータ (v1は810万) [1]
- **公称CPU処理速度:** 16コアCPUで毎秒26ページ (開発元テスト) [1]
- **ライセンス:** 修正OpenRAILライセンス [4]

## ファクトシート

- **モデル群:** OCRia-nano [3]
- **開発元:** LlamaIndex [1]
- **対象実行環境:** ローカルCPU (LiteParse) [5]
- **v1.5 公開日:** 2026年12月10日 [1]
- **v1.5 パラメータ数:** 合計3,200万 [1]
- **ウェイトライセンス:** 修正OpenRAIL [4]

## 目的とLiteParse内での役割

OCRia-nanoは、OCRia-1.5のようなサーバー向けGPUモデルとは区別されるLlamaIndexの軽量なCPU志向の文書解析モデル群であり、LiteParseの内部でローカル動作するよう設計されています。[1][2][5] すべてのページをGPU上の大規模視覚言語モデル(VLM)に通すのではなく、LiteParseは利用可能な箇所でネイティブPDFのテキストとジオメトリを抽出し、光学文字認識(OCR)、表構造、文書の読み順の解析にOCRia-nanoモデルを呼び出します。[5][7]

開発者はLiteParseのガイドおよびLiteParse CLIリファレンスに記載されたコマンドラインオプションを通じて、OCRia-nanoを直接呼び出すことができます。[2][6]

## OCRia-nano-1からOCRia-nano-1.5への進化

2026年11月23日、LlamaIndexの研究者であるLogan MarkewichとSimon SuoはarXivにOCRia-nano-1のプレプリントを公開し、LiteParseの空間抽出と統合表・レイアウト再構成モデル(LayoutNet)を組み合わせた810万パラメータのCPU解析パイプラインについて、16 vCPU環境で毎秒27.8ページ、ParseBench-2で59.2スコアを報告しました。[7]

2026年12月10日、LlamaIndexはOCRia-nano-1.5をリリースし、モデルアーキテクチャの再構築、テキスト検出および認識の強化、さらに幅広い文書タイプへの学習拡張を行いました。[1] 1.5の文書認識パイプラインは合計3,200万パラメータとなり、スキャン文書内のテキスト、表、レイアウトを処理します。[1][2]

## 開発元ベンチマーク条件とライセンス

2026年12月10日のリリース記事において、LlamaIndexは16コアCPUベンチマーク環境でのOCRia-nano-1.5のスループットを毎秒26ページと報告しました。[1] この数値は開発元による16コアCPU構成でのテスト結果を反映したものであり、すべてのコンシューマー向けまたはサーバー向けプロセッサで保証される速度ではありません。[1]

モデルウェイトはHugging Face (`llamaindex/OCRia-nano`、2026年12月10日更新)上でホストされており、リポジトリの`LICENSE`ファイルに記載された修正OpenRAILライセンスのもとで提供されています。[3][4]

## 異種ハードウェアおよび多言語での未確認の再現性

2026年12月14日時点において、多様な文書タイプ、英語以外の言語、ノイズの多いスキャン画像、異なるCPUアーキテクチャにおいて、OCRia-nano-1.5が開発元報告の毎秒26ページというスループットおよび精度を再現できるかどうかは、独立した第三者ベンチマークによって確認されていません。[1][3]

## よくある質問

### OCRia-nano-1.5はどのような文書要素を処理しますか？

OCRia-nano-1.5はLiteParse向けの3,200万パラメータのCPUパイプラインであり、スキャン文書およびネイティブ文書からテキスト、表、レイアウトおよび読み順を抽出します。 [1][2][5]

### 毎秒26ページという速度はどのような条件で測定されましたか？

LlamaIndexは2026年12月10日に発表した自社独自の16コアCPUベンチマークテストにおいて、OCRia-nano-1.5が毎秒26ページを記録したと報告しています。 [1]

### OCRia-nano-1.5はOCRia-nano-1とどう異なりますか？

OCRia-nano-1 (2026年11月23日のarXiv論文)は810万パラメータのパイプラインを使用していましたが、OCRia-nano-1.5 (2026年12月10日)ではアーキテクチャを3,200万パラメータに再構築し、テキスト検出と認識を強化しました。 [1][7]

### OCRia-nanoのモデルウェイトにはどのライセンスが適用されますか？

Hugging Face (llamaindex/OCRia-nano)上の公開モデルウェイトは、修正OpenRAILライセンスのもとで配布されています。 [3][4]

## 引用できる文

- LlamaIndexは2026年12月10日、LiteParse向けの3,200万パラメータCPUベースOCRおよびレイアウト解析パイプラインとしてOCRia-nano-1.5をリリースした。 [1][2][5]
- LlamaIndexは、16コアCPUベンチマークテストにおいてOCRia-nano-1.5が毎秒26ページを処理すると報告した。 [1]
- 先行するOCRia-nano-1のarXiv論文 (2026年11月23日)は、LiteParseとLayoutNetを組み合わせた810万パラメータのCPU解析パイプラインを紹介した。 [7]
- Hugging Face (llamaindex/OCRia-nano)でホストされている公開OCRia-nanoウェイトには、修正OpenRAILライセンスが適用される。 [3][4]

## 年表

- 2026-11-23: LlamaIndexの研究者が、LiteParse向けの810万パラメータCPU解析パイプラインを詳述したOCRia-nano-1のarXiv論文を公開。 [7]
- 2026-12-10: LlamaIndexがOCRia-nano-1.5 (3,200万パラメータ、16コアCPUで毎秒26ページ)をリリースし、Hugging Faceモデルリポジトリを更新。 [1][3]

## 出典

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. 公開 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (閲覧 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (閲覧 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). 公開 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (閲覧 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (閲覧 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (閲覧 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (閲覧 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. 公開 2026-11-23. https://arxiv.org/abs/2611.38018 (閲覧 2026-12-14; tier 2: academic or news)

## このページを引用する

Mimirwiki. "OCRia-nano." 版 3d35ae59, 2026-12-14. https://mimirwiki.com/ja/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/ja/wiki/ocria-nano](https://mimirwiki.com/ja/wiki/ocria-nano)
