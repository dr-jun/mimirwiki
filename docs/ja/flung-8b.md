---
title: "FLUNG 8B"
subtitle: "128トークンのブロックを並列に反復ノイズ除去してテキストを生成する、Black Forest Labsの言語フローモデル"
canonical_url: https://mimirwiki.com/ja/wiki/flung-8b
language: ja
page_class: entity
revision_sha256: 62e9282173b47281a63019eb57afa3501244645c44da202990befa4e4b9dd40c
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/flung-8b.md
  txt: https://mimirwiki.com/ja/wiki/flung-8b.txt
  json: https://mimirwiki.com/ja/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/ja/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/ja/wiki/flung-8b](https://mimirwiki.com/ja/wiki/flung-8b)

# FLUNG 8B

> FLUNG 8Bは、Black Forest Labsが約1兆トークンのオープンソースのテキストでゼロから学習させ、2026年12月3日にCC BY-NC 4.0で公開した、重みが公開されている言語フローモデルである。自己回帰モデルは順伝播1回につき1トークンを出力するが、FLUNG 8Bは128トークンのブロック内で並列にノイズを除去し、開発元のベンチマークでは順伝播1回あたり2〜4トークン、早期停止を用いると最大6.5トークンを生成した。

FLUNG 8B（FLUxとlaNGuageを組み合わせた名称）は、ドイツのBlack Forest Labsが開発し、2026年12月3日に公開した言語フローモデルである。変分フローマッチングを用い、128トークンのブロック内の各トークンを並列に反復更新してテキストを生成する。

**別名:** FLUNG, Black Forest Labs FLUNG 8B

## 主要な事実

- **開発元:** Black Forest Labs（ドイツ） [1]
- **公開日:** 2026年12月3日（arXiv:2612.06003） (時点 2026-12-08) [4]
- **学習手法:** 変分フローマッチング（公開データ約1兆トークン） [4]
- **ブロックサイズと生成速度:** 128トークン単位。早期停止時は最大6.5 tok/fwd (時点 2026-12-03) [1]
- **ライセンス:** CC BY-NC 4.0（非営利目的に限定） (時点 2026-12-08) [6]

## ファクトシート

- **開発元:** Black Forest Labs [1]
- **公開日:** 2026年12月3日 [1]
- **モデルの種類:** 言語フローモデル（変分フローマッチング） [4]
- **学習データ:** 約1兆トークン（オープンソースデータのみ） [4]
- **ブロックサイズ:** 128トークン [1]
- **並列生成時の処理量:** 2〜4 tok/fwd（早期停止時は4.8〜6.5 tok/fwd） [1]
- **ライセンス:** CC BY-NC 4.0 [6]
- **プレプリント／モデルの重み:** arXiv:2612.06003／Hugging Face [2]

## FLUNG 8Bと自己回帰型言語モデルの違い

一般的な自己回帰型大規模言語モデルは、ニューラルネットワークの順伝播1回につき1トークンを出力し、テキストを逐次生成する。[1] Black Forest Labsは2026年12月3日、プレプリント `arXiv:2612.06003` とともにFLUNG 8B（FLUx + laNGuage）を公開した。この言語フローモデルは、約1兆トークンのオープンソースのテキストを用い、変分フローマッチングでゼロから学習された。[1][4]

生成時、FLUNG 8Bはトークンを1つずつ予測する代わりに、128トークンのブロック内で各トークンのノイズを並列に繰り返し除去する。[1] Black Forest Labsによると、同じ学習データ、トークナイザー、計算予算を用いた10億パラメータ規模の比較では、並列デコード時に、フローモデルのほうが比較対象の離散拡散モデルよりも生成品質を維持できた。[1][4]

## 開発元のベンチマークと順伝播1回あたりの生成トークン数

Black Forest Labsの評価では、順伝播1回あたりの生成トークン数（tok/fwd）は、128トークンのブロックを生成する際に、ニューラルネットワークの順伝播1回につき平均何トークンが出力されるかを示す。自己回帰モデルでは1 tok/fwdとなる。[1] FLUNG 8Bは、128トークンのブロックあたりのノイズ除去を64ステップで行う場合に約2 tok/fwd、32ステップで行う場合に約4 tok/fwdを記録した。ブロックの出力が安定した時点で早期停止すると、上限64ステップで4.8 tok/fwd、上限32ステップで最大6.5 tok/fwdに達した。また、蒸留により、教師モデルの完全版と比べて必要な順伝播回数は最大で13分の1になった。[1][4]

Black Forest Labsは、数学、コーディング、指示追従のベンチマークで、FLUNG 8Bが従来のオープンソースの離散拡散モデルと同等以上の成績を示したと報告している。GSM8KとコーディングではiLLaDA 8Bと同等以上だったが、MATHでは下回った。MT-BenchではLLaDAおよびDreamと同等で、LLaDA 1.5およびiLLaDA 8Bを下回った。[1]

## 公開されたモデルの重み、設定、ライセンス条件

Black Forest Labsは2026年12月3日から4日にかけて、FLUNG 8Bの重み、モデル設定（`config.json`）、利用方法のドキュメントをHugging Face（`black-forest-labs/flung-8b`）で公開した。[2][3][5] 重みはクリエイティブ・コモンズ 表示-非営利 4.0 国際（`cc-by-nc-4.0`）ライセンスの下で配布されている。研究や非営利目的での利用が認められており、商用環境への導入には制限がある。[2][6]

## 独立したベンチマークの確認状況

2026年12月8日時点で、FLUNG 8Bの出力品質、標準的なハードウェアで運用した際の実測レイテンシと推論サービスの提供コスト、最適化された自己回帰モデルと比べた実用上のトレードオフについては、Black Forest Labsの論文とブログ記事以外に、独立した第三者による評価は確認されていない。[1][4]

## よくある質問

### FLUNG 8Bは自己回帰型言語モデルとどう違うのか？

自己回帰型モデルは順伝播1回につき1トークンを逐次出力する。FLUNG 8Bは変分フローマッチングで学習された言語フローモデルで、128トークンのブロック内で複数のステップにわたり並列にノイズを除去する。 [1][4]

### FLUNG 8Bのtok/fwdは何を表すのか？

ニューラルネットワークの順伝播1回につき生成される平均トークン数を表す。開発元の試験では、128トークンのブロックあたり64ステップで2 tok/fwd、32ステップで4 tok/fwd、早期停止を用いた場合は最大6.5 tok/fwdだった。 [1]

### FLUNG 8Bの重みは商用利用できるか？

商用利用は認められていない。Hugging Faceの公開リポジトリでは、FLUNG 8Bの重みにCC BY-NC 4.0が適用され、利用は非営利目的に限られる。 [2][6]

### FLUNG 8Bの学習には、自己回帰型モデルの重みが初期値として使われたか？

使われていない。Black Forest Labsによると、FLUNG 8Bは約1兆トークンのオープンソースデータのみを用い、変分フローマッチングでゼロから学習された。 [1][4]

## 引用できる文

- Black Forest Labsは2026年12月3日にFLUNG 8Bと技術プレプリント arXiv:2612.06003 を公開した。 [1][4]
- FLUNG 8Bは、約1兆トークンのオープンソースのテキストデータを用い、変分フローマッチングでゼロから学習された。 [4]
- FLUNG 8Bは128トークンのブロック内で並列にノイズを除去する。開発元の実験では、64ステップで2 tok/fwd、32ステップで4 tok/fwd、早期停止を用いた場合は最大6.5 tok/fwdに達した。 [1]
- Black Forest Labsによると、FLUNGを蒸留すると、完全版のモデルに比べて必要な順伝播回数が最大で13分の1になる。 [1][4]
- Hugging Face上のFLUNG 8Bの重みは、利用を非営利目的に限るCC BY-NC 4.0ライセンスで配布されている。 [2][6]

## 年表

- 2026-12-03: Black Forest LabsがFLUNG 8Bを発表し、技術プレプリント arXiv:2612.06003 を公開。 [1][4]
- 2026-12-04: モデルの重み、config.json、CC BY-NC 4.0のライセンスファイルがHugging Face（black-forest-labs/flung-8b）で公開される。 [3][5][6]

## 出典

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. 公開 2026-12-03. https://bfl.ai/research/flung (閲覧 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). 公開 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (閲覧 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). 公開 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (閲覧 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). 公開 2026-12-03. https://arxiv.org/abs/2612.06003 (閲覧 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). 公開 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (閲覧 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). 公開 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (閲覧 2026-12-08; tier 3: official site)

## このページを引用する

Mimirwiki. "FLUNG 8B." 版 62e92821, 2026-12-08. https://mimirwiki.com/ja/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/ja/wiki/flung-8b](https://mimirwiki.com/ja/wiki/flung-8b)
