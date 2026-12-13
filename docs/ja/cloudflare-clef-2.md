---
title: "Clef 2（Cloudflare）"
subtitle: "Workers AI上で提供されるCloudflareの第2世代オープンウェイト・マルチモーダル判断モデル"
canonical_url: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
language: ja
page_class: entity
revision_sha256: 60aadab386781d16b66d72c88b4a11ff0fa11f1ff1bf53d31f2316bfc5c093fa
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/ja/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/ja/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/ja/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/cloudflare-clef-2](https://mimirwiki.com/ja/wiki/cloudflare-clef-2)

# Clef 2（Cloudflare）

> 2026年12月11日にCloudflareが公開したClef 2は、Qwen4のMixture-of-Experts（MoE）バックボーンを採用し、Apache 2.0ライセンスの下でHugging Faceにオープンウェイトとして公開されています。初代Clefと同じSystem One APIおよび入力100万トークンあたり0.24ドル（出力トークン課金なし）の料金体系を維持しつつ、65,536トークンのコンテキストウィンドウで1リクエストあたりの画像入力上限を4枚から最大32枚へ拡張しており、分類、ルーティング、ツール呼び出し、構造化推論などのワークロードを対象としています。

Clef 2（@cf/cloudflare/clef-2）は、2026年12月11日にCloudflareがWorkers AIで公開した第2世代のオープンウェイト・マルチモーダル判断モデルであり、1回のリクエストでテキスト、JSON、最大32枚の画像を評価し、事前定義された選択肢に対する型付きの確率を単一パスで返します。

**別名:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## 主要な事実

- **開発元:** Cloudflare [1]
- **公開日:** 2026年12月11日 [1]
- **Workers AIモデルID:** @cf/cloudflare/clef-2 [2]
- **アーキテクチャとライセンス:** Qwen4 MoE、Apache 2.0オープンウェイト [1]
- **Workers AI料金:** 入力100万トークンあたり0.24ドル（出力0ドル） (時点 2026-12-13) [2]

## ファクトシート

- **開発元:** Cloudflare [1]
- **モデルID:** @cf/cloudflare/clef-2 [2]
- **バックボーン:** Qwen4 Mixture-of-Experts（MoE） [1]
- **ライセンス:** Apache 2.0 [3]
- **コンテキストウィンドウ:** 65,536トークン [2]
- **画像入力上限:** 1リクエストあたり最大32枚 [1]

## モデルアーキテクチャと公開概要

Cloudflareは、2026年10月1日に公開した初代判断モデルClefおよびClef-flashに続き、2026年12月11日にClef 2（`@cf/cloudflare/clef-2`）を発表しました。[1][4] 自由形式の文章を生成する汎用チャットモデルとは異なり、判断モデルは状態（テキスト、JSON、または画像）と型付きの質問スキーマを受け取り、許容されるすべての選択肢に対する確率分布を単一パスで出力します。[2][5]

Clef 2はQwen4のMixture-of-Experts（`qwen4_moe`）バックボーンへ移行しており、Apache 2.0ライセンスのオープンウェイトとしてHugging Face（`Cloudflare/clef-2`）に公開されています。あわせて、データ保持を行わないCloudflare Workers AI上でのホスト提供およびOpenRouter経由のサードパーティルーティングにも対応しています。[1][2][3][7]

## マルチモーダル入力、API制限、課金体系

Clef 2は初代Clefと同じSystem One判断モデルAPIを採用し、65,536トークンのコンテキストウィンドウに対応しています。[1][2][5] 複数の写真、文書ページ、またはスクリーンショットをまとめて評価する際のマルチモーダル入力上限は初代Clefの4枚から1リクエストあたり最大32枚へ引き上げられましたが、画像ごとに個別の回答が必要な場合には12枚までとするようリリースノートで案内されています。[1][2] また、判断モデルAPIは1回のリクエストで最大64個の質問を処理できます。[5]

Workers AIでのClef 2の料金は入力100万トークンあたり0.24ドルで、出力トークンには課金されません。[1][2][6] 画像は32ピクセルの倍数にリサイズ（およそ65,000ピクセルから1メガピクセルの範囲でスケーリング）されたうえで、32x32ピクセルのパッチと3つの境界トークンとして計算され、画像1枚あたり最大1,024トークンに制限されます。[2]

## 公式ベンチマークと速度に関する発表

2026年12月11日のリリース変更履歴において、CloudflareはClef 2の標準的な応答時間が約100ミリ秒であり、長い入力では初代Clefと比べて最大2.7倍高速に動作すると報告しました。[1] Cloudflareが公表したベンチマーク指標では、分類、推論、ツール呼び出しの各分野で初代Clefを上回る結果が示されており、BFCL case exactで99.4、When2Call正解率で96.7（72.5から上昇）、PhishNChips正解率で99.8（79.4から上昇）、MMLU-Pro正解率で91.0（66.0から上昇）、MuSR正解率で94.9（83.8から上昇）を記録しています。[1]

Cloudflareはさらに、選定された評価タスクにおいて、Jev 1.14、Perplexity Decider v1.3、Liquid d1.3-ultra、Baseten Bison 1、OpenAI GPT-6 Luna (Decisions)、Microsoft-Decision-1.1、Google Gemini Decision 1といった競合の判断モデルとの比較結果も提示しています。[1]

## 第三者検証の範囲

公開時に示されたレイテンシ数値（標準約100ミリ秒、長文入力で最大2.7倍の高速化）およびベンチマークスコアは、いずれもCloudflare独自の評価スイートに基づくものです。[1] 2026年12月13日時点では、本番ワークロード、多様な画像枚数、実トラフィック負荷における独立した第三者ベンチマークは確認されておらず、実際の精度とレイテンシはタスク設計およびリクエスト規模に左右されます。[1][2]

## よくある質問

### Cloudflare Clef 2とは何ですか。

Clef 2（@cf/cloudflare/clef-2）は、Workers AI上で動作するCloudflareの第2世代オープンウェイト・マルチモーダル判断モデルです。テキスト、JSON、最大32枚の画像を読み込み、型付きの質問に対する選択肢の確率を1パスで返します。 [1][2]

### Clef 2はどのようなアーキテクチャとライセンスを採用していますか。

Clef 2はQwen4のMixture-of-Experts（MoE）バックボーン上に構築されており、モデルの重みはApache 2.0ライセンスの下でHugging Faceに公開されています。 [1][3]

### Cloudflare Workers AIでのClef 2の料金はいくらですか。

2026年12月13日時点で、Workers AIにおけるClef 2の料金は入力100万トークンあたり0.24ドルで、出力トークンは無料です。画像入力は1枚あたり最大1,024トークンの入力トークンに換算されます。 [2][6]

### Clef 2は1回のリクエストで何枚の画像を処理できますか。

Clef 2は1リクエストあたり最大32枚の画像を受け付けます（初代Clefでは4枚）。画像ごとに個別の回答が必要な場合は、1リクエストあたり12枚以下での利用がリリースノートで案内されています。 [1][2]

## 引用できる文

- Cloudflareは2026年12月11日、Qwen4のMixture-of-Expertsバックボーンに基づくClef 2（@cf/cloudflare/clef-2）をWorkers AIで公開し、Apache 2.0ライセンスのオープンウェイトをHugging Faceに提供しました。 [1][2][3]
- Clef 2は65,536トークンのコンテキストウィンドウと1リクエストあたり最大32枚の画像入力（画像ごとの個別回答では12枚を推奨）に対応し、判断モデルAPIは1リクエストあたり最大64個の質問を処理します。 [1][2][5]
- Workers AIはClef 2に対し入力100万トークンあたり0.24ドルを課金し、出力トークンは無料で、トークン化される画像1枚あたりの上限を1,024入力トークンとしています。 [1][2][6]
- Cloudflareの公開時ベンチマークでは、標準レイテンシが約100ミリ秒であり、When2Call、PhishNChips、MMLU-Pro、MuSRなどのタスクで初代Clefから大幅な精度向上が報告されています。 [1]

## 年表

- 2026-10-01: CloudflareがWorkers AIで初代オープンウェイト判断モデルClefおよびClef-flashを発表しました。 [4]
- 2026-12-08: CloudflareがApache 2.0ライセンスの下でHugging Face上にCloudflare/clef-2オープンウェイトモデルリポジトリを作成しました。 [3]
- 2026-12-11: CloudflareがQwen4 MoEバックボーンと32枚画像対応を備えたClef 2（@cf/cloudflare/clef-2）をWorkers AIで公開し、OpenRouterにも掲載しました。 [1][2][7]

## 出典

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. 公開 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (閲覧 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (閲覧 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). 公開 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (閲覧 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. 公開 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (閲覧 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. 公開 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (閲覧 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. 公開 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (閲覧 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. 公開 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (閲覧 2026-12-13; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Clef 2（Cloudflare）." 版 60aadab3, 2026-12-13. https://mimirwiki.com/ja/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/ja/wiki/cloudflare-clef-2](https://mimirwiki.com/ja/wiki/cloudflare-clef-2)
