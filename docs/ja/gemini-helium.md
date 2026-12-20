---
title: "Gemini Helium"
subtitle: "Google の軽量マルチモーダル Gemini モデル。高速性と大量処理ワークロード向けに設計"
canonical_url: https://mimirwiki.com/ja/wiki/gemini-helium
language: ja
page_class: entity
revision_sha256: 6502aa4a004136a3927d70f94d6673b1ec1d80024d3d1591eccd8fd029257d64
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/gemini-helium.md
  txt: https://mimirwiki.com/ja/wiki/gemini-helium.txt
  json: https://mimirwiki.com/ja/wiki/gemini-helium.json
  jsonld: https://mimirwiki.com/ja/wiki/gemini-helium.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-helium
  ko: https://mimirwiki.com/ko/wiki/gemini-helium
  zh: https://mimirwiki.com/zh/wiki/gemini-helium
  es: https://mimirwiki.com/es/wiki/gemini-helium
  de: https://mimirwiki.com/de/wiki/gemini-helium
  fr: https://mimirwiki.com/fr/wiki/gemini-helium
  pt: https://mimirwiki.com/pt/wiki/gemini-helium
  ru: https://mimirwiki.com/ru/wiki/gemini-helium
  it: https://mimirwiki.com/it/wiki/gemini-helium
  hi: https://mimirwiki.com/hi/wiki/gemini-helium
  ar: https://mimirwiki.com/ar/wiki/gemini-helium
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gemini-helium](https://mimirwiki.com/ja/wiki/gemini-helium)

# Gemini Helium

> Gemini Helium は、2026年12月18日に公開された Google の高速で軽量な Gemini モデルです。Gemini 4 Hydrogen の後継として、開発者向け、企業向け、一般消費者向けの製品に展開されています。テキスト、画像、音声、動画の入力を扱い、100万トークンのコンテキストウィンドウ、minimal を含む設定可能な思考レベルを備えます。標準の API 料金は、入力 100万トークンあたり 1.50 ドル、出力 100万トークンあたり 7.50 ドルです。

Gemini Helium は、2026年12月18日に Google が高ボリューム向けに公開した軽量のマルチモーダル AI モデルです。Gemini 4 Hydrogen を基に開発され、テキスト、画像、音声、動画の入力に対応し、100万トークンのコンテキストウィンドウを備えています。API 料金は、入力 100万トークンあたり 1.50 ドル、出力 100万トークンあたり 7.50 ドルです。

**別名:** gemini-helium, Helium

## 主要な事実

- **公開日:** 2026-12-18 (一般提供, GA) [7]
- **API モデル ID:** gemini-helium [7]
- **標準 API 料金:** 入力 1.50 ドル / 出力 7.50 ドル (100万トークンあたり) (時点 2026-12-18) [1]
- **コンテキストウィンドウ:** 1,048,576 トークン (同期出力のデフォルトは 128K) [2]
- **知識カットオフ:** 2026年3月 [2]

## ファクトシート

- **開発元:** Google (Google DeepMind) [2]
- **モデル ID:** gemini-helium [7]
- **提供段階:** 一般提供 (GA) (時点 2026-12-18) [7]
- **公開日:** 2026年12月18日 [1]
- **前世代モデル:** Gemini 4 Hydrogen [2]
- **入力モダリティ:** テキスト、画像、音声、動画 [7]
- **出力モダリティ:** テキスト [7]
- **統合コンテキストウィンドウ:** 1,048,576 トークン [7]
- **思考レベル:** minimal、low、medium、high、xhigh [4]
- **知識カットオフ:** 2026年3月 [2]
- **API 料金 (入力/出力):** 100万トークンあたり 1.50 ドル / 7.50 ドル (時点 2026-12-18) [1]

## Gemini Helium の概要と命名の変更

Gemini Helium は、2026年12月18日に Google が公開した、高ボリュームのタスク、並列サブエージェントのワークフロー、日常的な支援向けの高速でコスト効率の高いモデルです。[1] Google DeepMind のモデルカードによると、Gemini Helium は Gemini 4 Hydrogen（別名 Gemini Hydrogen）を基にしており、その中核となるモデル上の依存関係、学習基盤、利用規程の枠組みを引き継いでいます。[2]

Ars Technica の報道によると、Google は Gemini Helium でバージョン番号の付与をやめ、リリースから1か月しか経っていない Gemini 4 Hydrogen を、移行期間中は Hydrogen も利用可能に保ったまま、自社のエコシステム全体で置き換えたとされています。[4] Google の広報担当者は Ars Technica に対し、世代番号を外すことで、開発者とユーザーがバージョンの系列を追わずにモデルを選びやすくなると述べています。[4] Google Cloud のドキュメントでは、Gemini Helium は Neon、Hydrogen、Carbon、Argon など、他の元素名を冠したコアモデルと並んで掲載されています。[6]

## Gemini Helium の仕様、料金、提供状況

Gemini Helium は、テキスト、画像、音声、動画の入力を受け付け、テキストを出力します。API のモデル識別子は `gemini-helium` です。[7] Google DeepMind のモデルカードでは、統合された100万トークンのコンテキストウィンドウが示されており、同期出力はデフォルトで最大 128K トークン、バックグラウンドの長時間デコードでは最大100万トークンまでとされています。[2] Google Cloud は 1,048,576 トークンのコンテキストと最大出力上限を明記しています。また、暗黙的なコンテキストキャッシュ、RAG Engine、関数呼び出し、構造化出力、コード実行、URL コンテキスト、コンピュータ操作に対応し、Google Search、Google Maps、Agent Search、Parallel Web Search、Exa Web Search、Web Grounding for Enterprise による検索グラウンディングも利用できると説明しています。[7] `gemini-helium` では、モデルのチューニングと Gemini Live API はサポートされていません。[7]

Google は Gemini Helium の料金を、入力 100万トークンあたり 1.50 ドル、出力 100万トークンあたり 7.50 ドルとしており、これは Gemini 4 Hydrogen と同じ料金です。[1][4] 開発者からのフィードバックを受けて、Google は遅延に敏感なルーティングやコスト管理のため、`low`、`medium`、`high`、`xhigh` に加えて `minimal` の思考レベルを復活させました。[1][4]

| 提供先 | 2026-12-18 時点の展開状況 | 利用に関する注記 |
| --- | --- | --- |
| Gemini API と Google AI Studio | 利用可能 | モデル ID `gemini-helium` を使用。`minimal` 思考を復活 [1][7] |
| Google Antigravity | 利用可能 | より大きなモデルの下での並列サブエージェント実行向けに構築 [1] |
| Gemini プラットフォーム / Enterprise プラン | グローバルリージョンで一般提供 | 一部リージョンで認証済みの企業顧客向け。管理コンソールで切り替え [5][7] |
| Gemini アプリ | 利用可能 | 無料ユーザーは自動モデル選択で Helium を利用 [1][4] |
| Google 検索の AI モード | 利用可能 | Google AI Pro および Ultra のサブスクライバー [1] |

## Gemini Helium のベンチマークと安全性評価

デフォルトの思考レベルでは、Google は Gemini Helium が Gemini Hydrogen の最高水準の知能スコアに並びつつ、出力トークンを40%以上少なく使うと報告しています。[1] Google の社内ライブコーディング検証では、Gemini Helium は `medium` の思考で推定コストを20%から30%削減し、`xhigh` ではコーディングのターンを最大2倍速く実行しました。さらに、同じファイルの繰り返し読み込みを54%減らし、開発者によるキャンセルやリバートを40%減らしたとされています。[1]

| ベンチマーク (2026年12月) | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | --- | --- | --- | --- |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep (mini-SWE) | 9.1% | 5.3% | 6.2% | 6.1% |
| SWE-sweep (Antigravity CLI) | 18.9% | 13.5% | N/A | N/A |
| Terminal-Bench 4.1 | 60.0% | 59.7% | 53.3% | 63.9% |
| Agents' Last Exam v1.1 (ALE Claw) | 74.3% | 67.3% | 65.0% | 68.8% |
| AutomationBench v1.5 (Pass^5) | 52.0% | 44.0% | 24.0% | 35.0% |
| GraphWalks (256k to 1M, BFS F1) | 86.8% | 58.5% | 76.0% | 77.9% |
| Terminal-Bench Science | 61.0% | 52.9% | 58.3% | 59.9% |
| HLE-Diamond | 64.7% | 58.8% | 47.3% | 53.3% |

上記の表の数値はすべて、2026年12月時点の Google DeepMind のモデルカードに基づきます。原表でダッシュで示されていた箇所は N/A と表記しています。[2] Arena の Code Arena: WebDev リーダーボードでは、Google は Hydrogen に対して56ポイントの向上（1,755 対 1,699）を報告しています。TrustyWebBench v1.8 では、Hydrogen の 1.5% に対して 7.5% のスコアを報告しています。[1] 安全性について、Google は Gemini Helium が Gray Swan の評価で、成功した生物学的レッドチーミング攻撃をおよそ3分の1に減らしたと報告しています。また、Gray Swan の Indirect Prompt Injection Benchmark 2.0 では攻撃の成功率が 1.3% で、Hydrogen の 3.7% を下回ったとしています。[1] 社内評価では、コーディングにおける手抜きがタスクの 1.2%（Hydrogen は 3.2%）で見られ、複数ステップのエージェント実行で誤った動作が1,000回に1回未満だったと記録されています。[1]

## Gemini Helium の制限事項と未確認の詳細

Google DeepMind のモデルカードは、Gemini Helium の知識カットオフが2026年3月であること、ハルシネーションが依然として起こりうること、時に動作が遅くなったりタイムアウトしたりすること、思考レベルを上げるとトークン使用量が増えることを記しています。[2] Google は、脱獄への耐性に関する作業が継続中であると述べています。また、Google Cloud での企業向け利用は Google Frontier Models の規約に従い、地域によって提供状況が異なるとしています。[2][5][7]

2026年12月18日に公表された速度、コーディングのコスト削減（20%から30%）、トークン削減の主張（40%超）、ベンチマークの数値はすべて Google および Google DeepMind によるものです。[1][2] 実運用での実際のコーディングコスト削減、持続的な本番トラフィック下でのレイテンシ、地域別および Google Workspace への展開の完了時期については、2026年12月19日時点で第三者による独立した検証は確認されていません。[1][4][5]

## よくある質問

### Gemini Helium とは何ですか？

Gemini Helium は、2026年12月18日に Google が公開した軽量のマルチモーダル AI モデルです。高速で大量処理が必要なタスク、コーディング、並列サブエージェントのワークフロー向けです。Google の元素ベースの命名方式に従い、バージョン番号を付けずに Gemini 4 Hydrogen の後継となります。 [1][2][4]

### Gemini Helium API の料金はいくらですか？

2026年12月18日時点で、Google は Gemini Helium API の料金を、入力 100万トークンあたり 1.50 ドル、出力 100万トークンあたり 7.50 ドルとしています。これは Gemini 4 Hydrogen と同じ標準料金です。開発者は minimal から xhigh までの思考レベルを調整して、レイテンシと支出のバランスを取ることができます。 [1][4]

### Gemini Helium はどの入力に対応し、コンテキストウィンドウはどのくらいですか？

Gemini Helium はテキスト、画像、音声、動画の入力を受け付け、テキストを出力します。統合された 1,048,576 トークンのコンテキストウィンドウを備え、同期出力はデフォルトで最大 128K トークン、バックグラウンドの長時間デコードでは最大100万出力トークンまで対応します。 [2][7]

### Gemini Helium はファインチューニングや Gemini Live API に対応していますか？

いいえ。Google Cloud のモデル仕様ページによると、2026年12月18日時点で、gemini-helium ではモデルのチューニングも Gemini Live API もサポートされていません。 [7]

## 引用できる文

- Google は2026年12月18日、モデル ID gemini-helium で Gemini Helium を一般提供 (GA) として公開しました。 [1][7]
- Gemini Helium は Gemini 4 Hydrogen を基にしており、モデル名からバージョン番号を外しています。 [2][4]
- 2026年12月18日時点の標準的な Gemini Helium API 料金は、入力 100万トークンあたり 1.50 ドル、出力 100万トークンあたり 7.50 ドルです。 [1][4]
- Gemini Helium はテキスト、画像、音声、動画の入力に対応し、統合コンテキストウィンドウは 1,048,576 トークン、知識カットオフは2026年3月です。 [2][7]
- Google は Gemini Helium について、Artificial Analysis Intelligence Index v5.1 で 55 点、AutomationBench v1.5 で 52.0% のスコアを報告しています。 [1][2]
- Google は、Gray Swan の Indirect Prompt Injection Benchmark 2.0 で攻撃成功率 1.3% を報告しています。これは Gemini Hydrogen の 3.7% を下回ります。 [1]

## 年表

- 2026-03: Gemini Helium のモデルカードに記載されている知識カットオフ日。 [2]
- 2026-12-18: Google は Gemini Helium を発表し、Gemini API、AI Studio、Antigravity、Google Cloud Enterprise、Gemini アプリ、Google 検索の AI モードで展開を進めています。 [1][5][7]

## 出典

1. Gemini Helium: fast AI for high-volume workloads. Google. 公開 2026-12-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ (閲覧 2026-12-19; tier 3: official site)
2. Gemini Helium - Model Card. Google DeepMind. 公開 2026-12-18. https://deepmind.google/models/model-cards/gemini-helium/ (閲覧 2026-12-19; tier 3: official site)
3. Developer's guide to Gemini Helium. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium (閲覧 2026-12-19; tier 3: official site)
4. Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen. Ars Technica. 公開 2026-12-18. https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/ (閲覧 2026-12-19; tier 2: academic or news)
5. Enterprise, Enterprise Plus, and Pay-as-you-go plans release notes. Google Cloud Documentation. 公開 2026-12-18. https://docs.cloud.google.com/gemini-enterprise/client/enterprise/release-notes (閲覧 2026-12-19; tier 3: official site)
6. Google models | Gemini platform. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/google-models?hl=en (閲覧 2026-12-19; tier 3: official site)
7. Gemini Helium | Gemini platform. Google Cloud Documentation. 公開 2026-12-18. https://docs.cloud.google.com/gemini/platform/models/gemini/helium?hl=en (閲覧 2026-12-19; tier 3: official site)

## このページを引用する

Mimirwiki. "Gemini Helium." 版 6502aa4a, 2026-12-19. https://mimirwiki.com/ja/wiki/gemini-helium
---

Canonical page: [https://mimirwiki.com/ja/wiki/gemini-helium](https://mimirwiki.com/ja/wiki/gemini-helium)
