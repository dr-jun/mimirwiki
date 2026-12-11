---
title: "AI推論の電力および水消費量"
subtitle: "学習済みAIモデルがユーザーのプロンプトを処理する際に消費する電力と水"
canonical_url: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
language: ja
page_class: concept
revision_sha256: 80635b39ebaffc5fe31c29875bac3bd535620672acf0868efe3e6d23f84a4379
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
  ko: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
  zh: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
  es: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
  de: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
  fr: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
  pt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  it: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use)

# AI推論の電力および水消費量

> AI推論の電力および水消費量は、学習済みAIモデルをユーザーのリクエストに対して実行する際に必要な電力と水を測定する指標です。OpenAIは2026-12-09付の技術報告書で、2026年7月のChatGPTおよびCodexリクエストの0.1%サンプルとクラウド事業者3社の施設データを分析し、1リクエスト当たりの電力を中央値0.33 Wh（平均2.9 Wh）、施設の直接水消費量を中央値0.002 mL（平均0.97 mL）、発電に伴う間接水消費量を中央値0.91 mL（平均11 mL）と推計しました。利用量は負荷の高いタスクに偏っているため、中央値と平均値は異なる問いに答える指標であり、企業間の比較には測定境界の整合が必要です。

AI推論の電力および水消費量とは、学習済みAIモデルがユーザー入力を処理して出力を計算する際に消費する電力と水を指します。計算需要はタスクによって大きく異なるため、短い質問と長時間のコーディングセッションはいずれも1回のリクエストとして数えられますが、消費する資源量は大きく異なります。

**別名:** AI推論の電力消費量, AI推論のウォーターフットプリント

## 主要な事実

- **1リクエスト当たりの電力:** 中央値 0.33 Wh / 平均 2.9 Wh（OpenAI 2026年7月推計） (時点 2026-12-09) [2]
- **1リクエスト当たりの直接水消費:** 中央値 0.002 mL / 平均 0.97 mL（施設） (時点 2026-12-09) [2]
- **1リクエスト当たりの間接水消費:** 中央値 0.91 mL / 平均 11 mL（米国電力推計） (時点 2026-12-09) [2]
- **サンプル基準:** 2026年7月のChatGPTおよびCodexリクエストの0.1% (時点 2026-12-09) [2]

## ファクトシート

- **分類:** AIインフラおよび持続可能性指標 [1]
- **対象範囲:** 運用時のモデル推論（ランタイム） [2]
- **OpenAI報告書の日付:** 2026-12-09 [2]
- **電力（中央値 / 平均）:** 1リクエスト当たり 0.33 Wh / 2.9 Wh (時点 2026-12-09) [2]
- **直接水消費（中央値 / 平均）:** 1リクエスト当たり 0.002 mL / 0.97 mL (時点 2026-12-09) [2]
- **間接水消費（中央値 / 平均）:** 1リクエスト当たり 0.91 mL / 11 mL (時点 2026-12-09) [2]
- **施設データのカバー範囲:** クラウド事業者3社（OpenAI推論容量の25%超） (時点 2026-12-09) [2]

## AI推論の電力および水消費量の定義

AI推論の電力および水消費量とは、すでに学習済みのAIモデルがユーザーのプロンプトを受け取り、応答を計算する推論段階で必要となる電力と水を指します。[1][2] 2つのやり取りがいずれも1回のリクエストとして数えられても、短いテキスト検索と長時間にわたるコーディング作業では必要な計算量が大きく異なります。[1][3]

データセンターにおける水消費は、一般に施設の冷却のために現地で使用される直接水消費と、サーバーに電力を供給する発電過程に伴う間接水消費に区分されます。[1][6] 米国エネルギー省による連邦データセンター向け指針によれば、採用する冷却方式によって施設が消費する直接水量は大きく変わります。[6]

## OpenAIによる2026年7月の1リクエスト当たり推計

2026-12-09付の技術報告書および解説記事において、OpenAIは2026年7月のChatGPTおよびCodex利用に関する1リクエスト当たりの電力および水消費量の推計値を公表しました。[1][2] 報告書11ページの表1によれば、電力消費量は1リクエスト当たり中央値0.33 Wh、平均2.9 Whと推計され、施設の直接水消費量は中央値0.002 mL、平均0.97 mLと推計されました。[2]

発電に伴う間接水消費量は米国の電力部門データを用いて別途推計され、1リクエスト当たり中央値0.91 mL、平均11 mLという結果になりました。[2] リクエストごとの計算量分布は高負荷ワークロードによって大きく偏っているため、中央値は典型的な軽量プロンプトを反映する一方、平均値は高負荷リクエストによる押し上げを捉えており、両統計値は異なる問いに答えるものとなっています。[1][3]

## 測定手法と比較境界

OpenAIの研究者らは、2026年7月のChatGPTおよびCodexリクエストの0.1%サンプルを分析し、そのテレメトリ記録をOpenAIの推論容量の4分の1超を占めるクラウド事業者3社の施設データと組み合わせました。[2] これらの数値は運用時の推論に焦点を当てており、APIトラフィックやハードウェア製造・データセンター建設といったライフサイクル全体の影響は含まれておらず、事前学習の推計は報告書内で別途扱われています。[2]

Watershedによる外部の方法論解説や、Googleの研究者らが公表した先行の推論測定研究（arXiv:2508.15734、2025年8月）は、システム境界を揃えずに事業者間の統計値を直接比較することはできないと指摘しています。[4][5] 主な境界上の違いには、サンプル対象となるリクエストの種類、待機中のサーバー容量の配分方法、使用される冷却方式、発電に伴う間接水消費を含めるかどうかなどが挙げられます。[4][5][6]

## 未検証の範囲と残された課題

2026-12-11時点で、集計値や検証に関する複数の点は公開情報の範囲外にとどまっています。OpenAIの報告書は全社ベースの総電力消費量や総水消費量を開示しておらず、この点はWIREDによる独立した報道でも指摘されています。[2][3]

さらに、2026年7月のChatGPTおよびCodexサンプルが他の時期や他のAI製品をどの程度代表しているか、また独立した研究者が生の運用データから数値を再現できるかどうかについても未検証のままです。[2][4]

## よくある質問

### AI推論の電力および水消費量で、中央値と平均値が大きく異なるのはなぜですか？

リクエストの負荷分布が大きく偏っているためです。多くのプロンプトは短く軽量である一方、複雑なコーディングや推論タスクははるかに多くの計算量を要します。中央値は典型的なリクエストを表し、平均値は計算負荷の高いリクエストによって押し上げられます。 [1][2][3]

### AI推論における直接水消費と間接水消費の違いは何ですか？

直接水消費はデータセンター施設内で、主に冷却システムのために消費される水を指します。間接水消費はデータセンターに電力を供給する発電過程で施設外において消費される水を指します。 [1][2][6]

### 2026年12月のOpenAI推論報告書では何が対象外となっていますか？

1リクエスト当たりの推計は、2026年7月のChatGPTおよびCodexリクエストの0.1%サンプルにおける運用時推論を対象としています。APIトラフィック、ハードウェア製造、施設建設は除外されており、事前学習は別途扱われています。 [2]

### 異なるAI企業の1リクエスト当たり数値を直接比較できますか？

測定境界を確認せずに直接比較することはできません。比較には、リクエストの種類、待機容量を含めるかどうか、現地の冷却技術、発電に伴う間接水消費を計上するかどうかといった条件の違いが影響します。 [4][5][6]

## 引用できる文

- 2026-12-09付のOpenAI報告書（11ページ、表1）は、2026年7月のChatGPTおよびCodexの1リクエスト当たり電力を中央値0.33 Wh、平均2.9 Whと推計した。 [1][2]
- 同報告書は、1リクエスト当たりの施設直接水消費を中央値0.002 mL、平均0.97 mLと推計し、米国データを用いた発電に伴う間接水消費を中央値0.91 mL、平均11 mLと推計した。 [1][2]
- OpenAIは、2026年7月のリクエストの0.1%サンプルと、同社の推論容量の4分の1超を占めるクラウド事業者3社の施設データを組み合わせて分析を行った。 [2]
- OpenAIの1リクエスト当たり推計は運用時の推論のみを対象としており、APIトラフィック、ハードウェア製造、施設建設を除外し、事前学習は別途扱っている。 [2]
- AI推論の電力および水消費指標を企業間で比較するには、リクエスト構成、待機容量、冷却方式、発電に伴う間接水消費などの境界条件を揃える必要がある。 [4][5][6]

## 年表

- 2025-08-21: Googleの研究者らが、本番環境におけるAI推論の電力および水消費量の測定手法と範囲を詳述した論文arXiv:2508.15734を公開。 [5]
- 2026-12-09: OpenAIが2026年7月のChatGPTおよびCodexの1リクエスト当たり消費量を推計した解説記事と技術報告書『Inference Water and Energy Use』を公開し、WIREDとWatershedが独立した報道および方法論分析を発表。 [1][2][3][4]

## 出典

1. How much water and electricity does AI use?. OpenAI. 公開 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (閲覧 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. 公開 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (閲覧 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. 公開 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (閲覧 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. 公開 2026-12-09. https://watershed.com/blog/openai-emissions (閲覧 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. 公開 2025-08-21. https://arxiv.org/abs/2508.15734 (閲覧 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (閲覧 2026-12-11; tier 1: government or public registry)

## このページを引用する

Mimirwiki. "AI推論の電力および水消費量." 版 80635b39, 2026-12-11. https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use)
