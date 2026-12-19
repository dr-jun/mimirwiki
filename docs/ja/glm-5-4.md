---
title: "GLM-5.4"
subtitle: "Z.ai による 750B 規模の Loop Transformer マルチモーダルコーディングモデル、Amazon Bedrock で提供開始"
canonical_url: https://mimirwiki.com/ja/wiki/glm-5-4
language: ja
page_class: entity
revision_sha256: 211a0ec60bc3a94f24f070de3404705bbf2ad3e4ca053652c93bf70c0bd229a9
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/glm-5-4.md
  txt: https://mimirwiki.com/ja/wiki/glm-5-4.txt
  json: https://mimirwiki.com/ja/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/ja/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/ja/wiki/glm-5-4](https://mimirwiki.com/ja/wiki/glm-5-4)

# GLM-5.4

> 12 月初旬に ZCode、AutoClaw、Vercel AI Gateway で順次提供が始まった後、AWS は 2026 年 12 月 4 日に、対象のエンタープライズ顧客向けに Amazon Bedrock で GLM 5.4 を一般提供しました。2026 年 12 月 18 日には詳細な実装ブログを公開しています。Bedrock では、GLM 5.4 はクロスリージョン推論プロファイルのみで動作します。Global（`global.zai.glm-5.4`、入力 / 出力 100 万トークンあたり 1.40 ドル / 4.40 ドル）と米国地域向け（`us.zai.glm-5.4`、1.54 ドル / 4.84 ドル）の 2 種類があります。リージョン別の実測レイテンシと、セルフホスティングとのコスト比較は未確認です。

GLM-5.4 は、Z.ai が開発したフラッグシップのマルチモーダルコーディング・多段階推論モデルです。GLM-5 ベースモデルの 28 層を 2 回反復する Loop Transformer アーキテクチャを採用し、750B パラメータ規模で動作します。1,000,000 トークンのコンテキストウィンドウと最大 128K 出力トークンに対応します。

**別名:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## 主要な事実

- **開発元とアーキテクチャ:** Z.ai、Loop Transformer（GLM-5 の 28 層 × 2 回、750B 規模） [3]
- **コンテキストと出力:** 入力 1M トークン、最大出力 128K トークン。テキスト・画像・動画を入力可能 [3]
- **Bedrock の一般提供日:** 2026 年 12 月 4 日（AWS ガイドは 2026 年 12 月 18 日公開） [1]
- **Bedrock の推論プロファイル:** Global（global.zai.glm-5.4）と US（us.zai.glm-5.4）のみ [3]
- **Bedrock の標準料金:** Global 1.40 ドル / 4.40 ドル、US 1.54 ドル / 4.84 ドル（100 万トークンあたり） [3]

## ファクトシート

- **開発元:** Z.ai [1]
- **アーキテクチャ:** Loop Transformer（750B パラメータ規模） [1]
- **コンテキスト / 最大出力:** 1M トークン / 128K トークン [3]
- **入力モダリティ:** テキスト、画像、動画（出力：テキスト） [3]
- **推論の強度:** low、high、max（デフォルト：max） [3]
- **Bedrock での提供開始:** 2026 年 12 月 4 日（対象顧客） [3]
- **Bedrock のエンドポイント:** bedrock-runtime（クロスリージョン推論のみ） [3]
- **Bedrock ガイドの更新日:** 2026 年 12 月 18 日 [2]

## Loop Transformer のアーキテクチャと対応モダリティ

GLM-5.4 は Z.ai が初めて Loop Transformer アーキテクチャで構築したモデルです。GLM-5 ベースモデルの 28 層を、1 回の順伝播あたり 2 回反復して実行します。パラメータ数は増やさず、750B パラメータ規模で動作します。[1][3] Z.ai は、2T から 3T パラメータ規模のモデルに匹敵する知能を報告しています。あわせて、1,000,000 トークンのコンテキストウィンドウ、最大 128K トークンの出力、設定可能な推論の強度（`low`、`high`、`max`。デフォルトは `max`）を備えています。[1][3]

Amazon Bedrock では、GLM 5.4 はテキスト、画像、動画を入力として受け付け、テキストを出力します。`bedrock-runtime` 上で Responses、Chat Completions、Converse、Invoke の各 API に対応しています。[3] AWS のドキュメントによると、Hugging Face で GLM 5.4 専用のライセンスが公開されるまでは、GLM 5.3 のライセンスが適用されます。[3]

## Amazon Bedrock での提供状況：12 月 4 日の一般提供と 12 月 18 日のガイド公開

2026 年 12 月の AWS の公開日は 2 つあり、GLM 5.4 の Amazon Bedrock での展開を示しています。AWS は **2026 年 12 月 4 日**に、対象のエンタープライズ顧客向けの一般提供を発表しました。**2026 年 12 月 18 日**には、コンソール、Python API、OpenCode による実装ガイドを公開しています。[1][2][3]

重要な点として、Bedrock は GLM 5.4 のリージョン内オンデマンド推論に**対応していません**。呼び出し側は、次の 2 種類のクロスリージョン推論（CRIS）プロファイルのいずれかを使う必要があります。[2][3]

| 推論プロファイル | モデル ID | ルーティング範囲 | 入力 / 出力（100 万トークンあたり） | キャッシュ読み取り / 書き込み（30 分） |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | 世界中のサポート対象の商用 AWS リージョン | 1.40 ドル / 4.40 ドル | 0.26 ドル / 1.75 ドル [2][3] |
| 米国地域 CRIS | `us.zai.glm-5.4` | サポート対象の米国 AWS リージョンに限定 | 1.54 ドル / 4.84 ドル | 0.286 ドル / 1.925 ドル [2][3] |

`bedrock-runtime` でサポートされる機能には、レスポンスのストリーミング、暗黙的および明示的なプロンプトキャッシュ（Responses API と Chat Completions API）、Guardrails、モデル評価、プロンプト管理、Flows、Agents があります。[3] 利用は対象の顧客に限られ、AWS は関心のあるチームにアカウントチームへの問い合わせを案内しています。[3]

## Z.ai、Vercel、コーディングツールでの提供状況

Bedrock での提供開始に先立ち、GLM-5.4 は 2026 年 12 月 1 日に Vercel AI Gateway で展開されました。12 月 3 日には AutoClaw でも提供が始まりました。Z.ai は、AutoClaw について、スクリーンショットやレポートを読み取るためのネイティブな画像入力と、1M トークンのコンテキストウィンドウへのプロジェクト文書の一括読み込みを強調しています。[6][8] Z.ai はまた、ZCode を通じて GLM-5.4 向けの専用のエージェント型コーディングドキュメントを提供しています。[7] AWS は、ゲーム制作、動画作成、3D やメカニカルモデルの設計など、拡張されたコーディングのユースケースを紹介しています。[1]

## 未確認事項

確認した AWS の発表とモデルカードでは、リージョン別の実測レイテンシ、対象顧客の詳細な審査基準、セルフホスティングとの総コスト比較は公表されていません。[2][3] また、AWS のモデルカードは、2026 年 12 月時点では GLM 5.4 の単独のライセンスファイルが Hugging Face に掲載されていないと記しています。[3]

## よくある質問

### GLM 5.4 は、AWS のブログガイドと比べて Amazon Bedrock にいつ提供されましたか？

Amazon Bedrock の一般提供は 2026 年 12 月 4 日に開始されました。これは AWS の What's New と Bedrock のモデルカードの両方に記載されています。一方、AWS Machine Learning Blog の実装ガイドは 2026 年 12 月 18 日に公開されました。 [1][2][3]

### Bedrock の Global 推論プロファイルと US 推論プロファイルはどう違いますか？

Global（`global.zai.glm-5.4`）は、世界中のサポート対象の商用 AWS リージョンにリクエストをルーティングし、料金は入力 / 出力 100 万トークンあたり 1.40 ドル / 4.40 ドルです。US（`us.zai.glm-5.4`）は、推論をサポート対象の米国 AWS リージョン内にとどめ、料金は 100 万トークンあたり 1.54 ドル / 4.84 ドルです。リージョン内のオンデマンド推論はサポートされていません。 [2][3]

### GLM 5.4 のモデル規模とコンテキストウィンドウはどのくらいですか？

AWS は、GLM 5.4 を、GLM-5 の 28 層を 2 回反復する 750B パラメータ規模の Loop Transformer と位置づけています。コンテキストウィンドウは 1M トークン、最大出力は 128K トークンです。 [1][3]

### 現在、Amazon Bedrock ではどのライセンスが適用されますか？

Bedrock のモデルカードによると、GLM 5.4 のライセンスが Hugging Face で公開されるまでは、GLM 5.3 のライセンスが適用されます。 [3]

## 引用できる文

- GLM-5.4 は Z.ai 初の Loop Transformer モデルであり、GLM-5 ベースモデルの 28 層を 2 回反復し、750B パラメータ規模で、1M トークンのコンテキストウィンドウと 128K の最大出力を備えます。 [1][3]
- Amazon Bedrock は 2026 年 12 月 4 日に、対象の顧客向けに GLM 5.4 を一般提供しました。AWS は同日、コンソール、Python、OpenCode による実装ガイドを 2026 年 12 月 18 日に公開しました。 [1][2][3]
- Bedrock は GLM 5.4 をクロスリージョン推論プロファイルのみでサポートします。global.zai.glm-5.4（世界中の商用リージョン）と us.zai.glm-5.4（米国リージョンのみ）です。 [2][3]
- 標準の Bedrock 料金は、Global CRIS で入力 100 万トークンあたり 1.40 ドル、出力 100 万トークンあたり 4.40 ドル。US CRIS で 1.54 ドル / 4.84 ドルです。 [3]
- Bedrock のモデルカードによると、GLM 5.4 のライセンスが Hugging Face で公開されるまでは、GLM 5.3 のライセンスが適用されます。 [3]
- 2026 年 12 月前半、GLM-5.4 は Vercel AI Gateway（12 月 1 日）と AutoClaw（12 月 3 日）で提供が始まりました。 [6][8]

## 年表

- 2026-12-01: Vercel が、Vercel AI Gateway での GLM 5.4 の提供開始を発表。 [8]
- 2026-12-03: Z.ai の AutoClaw チームが、ネイティブな画像入力と 1M コンテキストを備えた GLM-5.4 の AutoClaw での提供開始を発表。 [6]
- 2026-12-04: GLM 5.4 が、対象のエンタープライズ顧客向けに Amazon Bedrock で一般提供開始。 [1][3]
- 2026-12-06: 9to5Amazon が、Bedrock の料金（Global 1.40 ドル / 4.40 ドル）、リージョンの対応状況、モデル ID をまとめて報じる。 [5]
- 2026-12-18: AWS Machine Learning Blog が、Global と US のクロスリージョン推論プロファイルの違いを解説する実装ガイドを公開。 [2]

## 出典

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). 公開 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (閲覧 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. 公開 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (閲覧 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. 公開 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (閲覧 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (閲覧 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. 公開 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (閲覧 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). 公開 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (閲覧 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (閲覧 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. 公開 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (閲覧 2026-12-19; tier 3: official site)

## このページを引用する

Mimirwiki. "GLM-5.4." 版 211a0ec6, 2026-12-19. https://mimirwiki.com/ja/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/ja/wiki/glm-5-4](https://mimirwiki.com/ja/wiki/glm-5-4)
