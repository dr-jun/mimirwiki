---
title: "Upstage Solar Mini 4.5"
subtitle: "Upstageの総パラメータ数340億、アクティブパラメータ数30億のMoE言語モデル（2026年12月3日正式提供開始）"
canonical_url: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
language: ja
page_class: entity
revision_sha256: 83bd3fbcfb6c58659f0d3721016e4874c79cb5b476c9f22c0fa760434b495a6e
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

> Canonical page: [https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5)

# Upstage Solar Mini 4.5

> Upstageは2026年11月23日のプレビュー公開（当時の公表値は総340億ではなく350億、アクティブ30億）を経て、12月3日にSolar Mini 4.5の正式提供を開始した。正式版の仕様は、総パラメータ数340億、アクティブパラメータ数30億、コンテキストウィンドウ512Kトークン（OpenRouterでは524K）、最大出力128Kトークン、知識のカットオフは2026年8月で、英語・韓国語・日本語に対応する。solar-mini-4-5-previewとsolar-mini-4へのリクエストはsolar-mini-4-5-261203に自動転送され、バージョン固定のsolar-mini-4-260922は2026年12月30日（韓国標準時）まで呼び出せる。提供開始記念の90%割引は2026年12月15日（UTC）までで、100万トークンあたり入力0.01米ドル、出力0.04米ドルとなる。

Upstage Solar Mini 4.5（solar-mini-4-5-261203）は、Upstageが2026年12月3日に正式提供（GA）を開始した、総パラメータ数340億、アクティブパラメータ数30億の混合専門家（Mixture of Experts、MoE）型言語モデルである。

**別名:** Solar Mini 4.5, solar-mini-4-5, solar-mini-4-5-261203, solar-mini-4-5-preview

## 主要な事実

- **開発元:** Upstage [1]
- **正式提供開始日:** 2026年12月3日（プレビュー公開は11月23日） [3]
- **パラメータ数（正式版）:** 総数340億／アクティブ30億（MoE） [2]
- **コンテキスト／出力:** 512Kトークン（OpenRouterでは524K）／最大出力128Kトークン [2]
- **割引料金:** 入力0.01米ドル／出力0.04米ドル（12月15日まで、UTC） [1]
- **通常料金:** 入力0.10米ドル／出力0.40米ドル／キャッシュ済み入力0.01米ドル [2]

## ファクトシート

- **開発元:** Upstage [1]
- **プレビュー公開日:** 2026年11月23日 [3]
- **正式提供開始日:** 2026年12月3日（solar-mini-4-5-261203） [3]
- **パラメータ数:** 総数340億／アクティブ30億（プレビューでは総数350億と記載） [2]
- **コンテキストウィンドウ:** 512Kトークン（OpenRouterでは524K） [5]
- **対応言語:** 英語、韓国語、日本語 [2]
- **知識のカットオフ:** 2026年8月 [2]

## プレビューから正式提供への移行

Upstageは2026年11月23日、Solar Mini 4.5を`solar-mini-4-5-preview`として初公開した。当時のプレビュー資料では、総パラメータ数350億、アクティブパラメータ数30億のMoEモデルとされていた。[1][3] 2026年12月3日、Upstageはバージョン付き識別子`solar-mini-4-5-261203`とエイリアス`solar-mini-4-5`で正式提供を開始した。[2][3]

正式版の公式ドキュメントによると、総パラメータ数は340億、トークンあたりのアクティブパラメータ数は30億で、コンテキストウィンドウは512Kトークン（OpenRouterでは524Kと記載）、最大出力長は128Kトークンである。知識のカットオフは2026年8月で、英語、韓国語、日本語に対応する。[2][5] Upstageによると、FP8精度ではNVIDIA A100 80GB GPU 1基のメモリに収まる。[1]

## APIのルーティング、推論の制御、提供終了

正式提供の開始に伴い、Upstageは`solar-mini-4-5-preview`を非推奨とし、`solar-mini-4-5-preview`と従来のエイリアス`solar-mini-4`の両方を`solar-mini-4-5-261203`に自動転送するよう設定した。[3] 旧スナップショットが必要な利用者は、提供が完全に終了する2026年12月30日（韓国標準時）まで、バージョン固定の識別子`solar-mini-4-260922`を直接呼び出せる。[3] チャットAPIと推論APIでは、拡張推論を無効にする設定として`'none'`に加え、`reasoning_effort='minimal'`のサポートが復活した。Upstageは、構造化されたツール呼び出しへの対応もドキュメントに記載した。[4][6][7]

## 料金と提供開始記念の割引

Solar Mini 4.5の通常料金は、100万トークンあたり入力0.10米ドル、出力0.40米ドル、キャッシュ済み入力0.01米ドルである。[2] 正式提供の開始を記念し、UpstageとOpenRouterは2026年12月15日（UTC）まで90%の割引を実施している。割引後の料金は、100万トークンあたり入力0.01米ドル、出力0.04米ドル、キャッシュ済み入力0.001米ドルである。[1][2][5]

## 公表済みのベンチマークと今後の公開予定

Upstageは2026年12月3日の正式提供開始を告知するブログ記事で、Terminal-Bench 2.1のスコアが82.4だったと報告した。また、先行プレビュー版がArtificial Analysis Intelligence Index v5.0.1で、パラメータ数1,000億以下のモデルの中で首位だったと述べた。[1] Upstageによると、正式版の最終ベンチマークスコアとモデル構造の詳細は2026年12月8日に公開予定である。[1] 2026年12月7日時点では、正式版の最終ベンチマーク結果の一覧とモデル構造の全容は未公表で、確認されていない。

## よくある質問

### プレビューでは350億とされていたパラメータ数が、正式版のドキュメントではなぜ340億なのか？

Upstageの11月23日付のプレビュー資料では総数350億、アクティブ30億とされていた。12月3日付の正式版ドキュメントでは、solar-mini-4-5-261203の仕様として総数340億、アクティブ30億と記載されている。 [1][2]

### solar-mini-4またはsolar-mini-4-5-previewを使う既存のAPI呼び出しはどうなるか？

両方のエイリアスがsolar-mini-4-5-261203に自動転送される。旧モデルが引き続き必要なアプリケーションでは、2026年12月30日（韓国標準時）まで利用できるsolar-mini-4-260922を明示的に指定して呼び出す必要がある。 [3]

### Solar Mini 4.5の提供開始記念の90%割引はいつまで適用されるか？

Upstage ConsoleとOpenRouterでは、2026年12月15日（UTC）まで90%割引が適用される。割引期間中は100万トークンあたり入力0.01米ドル、出力0.04米ドル、キャッシュ済み入力0.001米ドルで、期間終了後は通常料金が適用される。 [1][2][5]

### Solar Mini 4.5正式版の最終ベンチマーク結果は公開されているか？

Upstageは正式提供開始時に、Terminal-Bench 2.1のスコア82.4を公表した。正式版のベンチマークスコアの全容とモデル構造の詳細は、2026年12月8日に公開予定である。 [1]

## 引用できる文

- Upstageは2026年12月3日、Solar Mini 4.5の正式提供をsolar-mini-4-5-261203として開始した。総パラメータ数はプレビュー時の公表値350億から340億に更新され、アクティブパラメータ数は30億である。 [1][2][3]
- solar-mini-4-5-previewとエイリアスのsolar-mini-4はいずれもsolar-mini-4-5-261203に自動転送される。バージョン固定のsolar-mini-4-260922は2026年12月30日（韓国標準時）まで呼び出せる。 [3]
- Upstage ConsoleとOpenRouterは2026年12月15日（UTC）まで90%の割引を実施し、100万トークンあたりの料金は入力0.01米ドル、出力0.04米ドル、キャッシュ済み入力0.001米ドルとなる。 [1][2][5]
- Upstageが2026年12月8日に公開を予定している正式版の最終ベンチマークスコアとモデル構造の全容は、2026年12月7日時点で確認されていない。 [1]

## 年表

- 2026-11-23: Upstageがsolar-mini-4-5-previewを公開。当時の資料では、総パラメータ数350億、アクティブパラメータ数30億のMoEモデルと記載された。 [1][3]
- 2026-12-03: UpstageがSolar Mini 4.5（solar-mini-4-5-261203）の正式提供を開始。総パラメータ数は340億、アクティブパラメータ数は30億で、コンテキストウィンドウは512Kトークン。プレビュー版とsolar-mini-4のエイリアスは正式版に自動転送され、90%割引は12月15日（UTC）まで適用される。 [1][2][3][5]
- 2026-12-30: バージョン固定の旧スナップショットsolar-mini-4-260922の提供が完全に終了する予定日（韓国標準時）。 [3]

## 出典

1. Solar Mini 4.5 Official Release Blog. Upstage. 公開 2026-12-03. https://www.upstage.ai/blog/en/solar-mini-4-5 (閲覧 2026-12-07; tier 3: official site)
2. Solar Mini 4.5 Model Documentation. Upstage Console Docs. 公開 2026-12-03. https://console.upstage.ai/docs/models/solar-mini-4-5 (閲覧 2026-12-07; tier 3: official site)
3. Upstage Console Changelog. Upstage Console Docs. 公開 2026-12-03. https://console.upstage.ai/docs/resources/changelog (閲覧 2026-12-07; tier 3: official site)
4. Upstage Chat Generation API Documentation. Upstage Console Docs. 公開 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/chat (閲覧 2026-12-07; tier 3: official site)
5. Upstage: Solar Mini 4.5 on OpenRouter. OpenRouter. 公開 2026-12-03. https://openrouter.ai/upstage/solar-mini-4-5 (閲覧 2026-12-07; tier 2: academic or news)
6. Upstage Reasoning Capabilities Documentation. Upstage Console Docs. 公開 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/reasoning (閲覧 2026-12-07; tier 3: official site)
7. Upstage Tool Calling Documentation. Upstage Console Docs. 公開 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/tool-calling (閲覧 2026-12-07; tier 3: official site)

## このページを引用する

Mimirwiki. "Upstage Solar Mini 4.5." 版 83bd3fbc, 2026-12-07. https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
---

Canonical page: [https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5)
