---
title: "Tinker Serving"
subtitle: "Tinkerでファインチューニングしたカスタムモデル向けの、Thinking Machines Labのマネージド型サーバーレス推論サービス"
canonical_url: https://mimirwiki.com/ja/wiki/tinker-serving
language: ja
page_class: entity
revision_sha256: 81f87da6815e34a03ae7f55c510d0b82fa5813ee30cbf0ac3256e313c9e7bec4
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/tinker-serving.md
  txt: https://mimirwiki.com/ja/wiki/tinker-serving.txt
  json: https://mimirwiki.com/ja/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/ja/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/ja/wiki/tinker-serving](https://mimirwiki.com/ja/wiki/tinker-serving)

# Tinker Serving

> Tinker Servingは、Tinkerでカスタマイズしたモデル向けのマネージド型本番推論サービスで、Thinking Machines Labが2026年12月9日にパブリックベータとして公開した。米国内の専用エンドポイントに計算リソースを事前に確保し、学習負荷の急増から推論処理を切り離している。OpenAI互換API、Anthropic互換API、低レベルのストリーミング対応Inference SDKを提供し、公開時点で256Kコンテキストの7モデルに対応する。ベータ期間中の稼働率目標は99.9%以上である。

Tinker Servingは、Tinkerプラットフォームでファインチューニングしたカスタムモデルを提供するために、Thinking Machines Labが2026年12月9日にパブリックベータとして公開したマネージド型サーバーレス推論サービスである。開発者はモデルの重みをエクスポートしたり、デプロイ用のインフラを管理したりせずに、専用エンドポイントを通じて本番リクエストを保存済みのLoRAチェックポイントに振り分けられる。

**別名:** Tinker Serving パブリックベータ

## 主要な事実

- **開発元:** Thinking Machines Lab [1]
- **パブリックベータ公開日:** 2026年12月9日（ウェイティングリストなし） [1]
- **ベータ版の対応モデル:** 7モデル（推論時のコンテキスト長はいずれも256K） (時点 2026-12-11) [1]
- **ベータ期間中の稼働率目標:** 99.9%以上（目標値であり、SLAによる保証はない） (時点 2026-12-11) [1]
- **デプロイ先リージョン:** 米国（US） (時点 2026-12-11) [2]

## ファクトシート

- **サービス名:** Tinker Serving [1]
- **提供元:** Thinking Machines Lab [1]
- **公開状況:** パブリックベータ（2026年12月9日公開） (時点 2026-12-11) [1]
- **基盤プラットフォーム:** Tinker（2025年10月1日発表） [6]
- **推論エンドポイント:** https://serving.thinkingmachines.dev [3]
- **対応インターフェース:** OpenAI互換API、Anthropic Messages互換API、Inference SDK [1]
- **料金体系:** プリフィルとサンプリングそれぞれに100万トークン当たりの単価を設定 (時点 2026-12-11) [4]
- **推論サービスの提供リージョン:** 米国 (時点 2026-12-11) [2]
- **SDKリポジトリ:** github.com/thinking-machines-lab/tinker（Apache-2.0） [5]

## Tinker Servingの背景とパブリックベータの公開

Thinking Machines Labは2025年10月1日、共有の計算クラスタ上でLoRA（低ランク適応）を用いてオープンウェイトの言語モデルをファインチューニングするためのマネージドAPIとしてTinkerを発表した。併せて、Apache-2.0ライセンスの下でオープンソースのPython SDKを公開した。[5][6] 2026年12月9日には、既存のTinker APIキーを持つ利用者を対象に、ウェイティングリストなしでTinker Servingのパブリックベータを公開した。[1]

Tinker Servingは、事後学習のワークフローをアプリケーションの推論処理に直接つなぐよう設計されている。これにより、開発チームは重みをエクスポートしたり、別途推論クラスタを運用したりせずに、カスタムチェックポイントを使って推論を提供できる。[1] BottleCap AIなどの外部開発者も、事後学習を施したオープンウェイトモデルを公開している。その一例であるQwen4-35B-A3Bは、Tinker Servingのベータ版に含まれる7つのベースモデルの一つである。[1][7]

## Tinker Servingのアーキテクチャ、API、チェックポイントの利用手順

Tinker Servingは、優先的に割り当てられる計算リソースを事前に確保し、稼働状態をリアルタイムで監視する専用の推論エンドポイントで動作する。これにより、本番の推論処理を学習ジョブから分離している。[1] Thinking Machines Labによると、本番推論では最初のトークンが出力されるまでの時間（TTFT）を短縮するための最適化が施され、学習負荷の急増からも切り離されている。ベータ期間中の稼働率目標は99.9%以上である。[1]

開発者は、推論に対応するベースモデルでLoRAを学習し、`save_weights_for_sampler`で重みを保存する。学習セッションの終了後に`https://serving.thinkingmachines.dev`を呼び出す。[3] リクエストでは、推論用モデルIDと`tinker://`で始まるチェックポイントのパスをセミコロンで連結した文字列をモデル指定として渡す。[3] Tinker Servingは、OpenAI互換エンドポイント（`/prod/oai/api/v1`配下の`/chat/completions`と`/completions`）、Anthropic互換エンドポイント（`/prod/anthropic/api`配下の`/v1/messages`と`/v1/messages/count_tokens`）、および未加工のトークンと完全な対数確率情報（logprobs）を取得できる低レベルのストリーミング対応Inference SDKを提供する。[1][3]

## Tinker Servingの対応モデルとベータ期間中の料金

パブリックベータ期間中、Tinker Servingの推論には、通常のTinkerのサンプリングと同じ100万トークン当たりの単価が適用される。プリフィルでキャッシュ済みの入力トークンには割引単価が適用される。[1][4] 2026年12月11日時点で、Tinker Servingでは7モデルを利用でき、いずれも推論時に256Kのコンテキストウィンドウに対応する。同じベースモデルであれば、コンテキスト長が異なってもLoRAの互換性は維持される。[4]

| モデル | コンテキスト長 | プリフィル（米ドル/100万トークン） | キャッシュ済みプリフィル（米ドル/100万トークン） | サンプリング（米ドル/100万トークン） |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256K | $0.30 | $0.03 | $1.00 |
| Inkling 2 Mini | 256K | $0.15 | $0.015 | $0.50 |
| GLM-5.3 | 256K | $3.78 | $0.756 | $12.15 |
| GLM-5.3-Flash | 256K | $0.60 | $0.12 | $1.40 |
| DeepSeek-V4.1-Flash-1017 | 256K | $0.35 | $0.035 | $1.40 |
| Qwen4-35B-A3B | 256K | $0.12 | $0.012 | $0.96 |
| Qwen3.8-27B | 256K | $0.50 | $0.10 | $3.50 |

利用者は推論リクエストを送信する前に、Tinker Servingの追加規約（Tinker Serving Addendum）に同意し、請求設定を済ませる必要がある。チェックポイントはいつでもダウンロードできる。[3][4]

## Tinker Servingのデータの取り扱いとパブリックベータの制限

Tinker Servingのドキュメントによると、Thinking Machines Labは顧客のプロンプト、出力、チェックポイントを自社モデルの学習やファインチューニングに使用しない。また、OpenAI互換API、Anthropic互換API、Inference SDKのいずれでも、リクエストの処理完了後にプロンプトや出力を保持しない。[2] 例外は、安全性確保（Trust and Safety）のための審査である。自動分類器が抽出した一部のリクエストについて利用規定への違反の有無を確認し、検知した項目を30日間保持する。法令で求められる場合は、それより長く保持する。企業によるオプトアウトの問い合わせはメールで受け付ける。[2]

2026年12月11日時点で、Tinker Servingは米国リージョンで稼働しており、ベータ版で利用できる機能は限られている。サービスの信頼性を維持するため、同時実行数には既定の上限が設けられている。[1][2] 独立した稼働率の測定結果、契約に基づく正式なサービスレベル保証、ベータ期間の終了日、対応モデルや提供リージョンの追加については公表されていない。[1][2]

## よくある質問

### Tinker ServingとTinkerの学習機能にはどのような違いがあるか？

Tinkerの学習機能は、LoRAの更新などのファインチューニングジョブを実行する。Tinker Servingは、計算リソースを事前に確保した別の専用エンドポイントで推論を実行する。最初のトークンが出力されるまでの時間を短縮するよう最適化されており、学習トラフィックの急増から切り離されている。 [1][6]

### アプリケーションからTinker Servingを呼び出すには、どのAPIを利用できるか？

OpenAI互換ルート（/chat/completions、/completions）、Anthropic Messages互換ルート（/v1/messages、/v1/messages/count_tokens）、または未加工のトークンと完全な対数確率情報（logprobs）を取得できる低レベルのストリーミング対応Inference SDKを利用できる。 [1][3]

### Tinker Servingのパブリックベータではどのモデルに対応しているか？

2026年12月9日の公開時点では、256Kのコンテキスト長に対応する7モデルを利用できた。対応モデルはInkling 2 Small、Inkling 2 Mini、GLM-5.3、GLM-5.3-Flash、DeepSeek-V4.1-Flash-1017、Qwen3.8-27B、Qwen4-35B-A3Bである。 [1][4]

### 稼働率99.9%は実測値か、それともベータ期間中の目標か？

Thinking Machines Labは、パブリックベータ期間中の目標として99.9%以上の稼働率を掲げている。この数値は過去の実測値でも、正式な契約上の保証でもない。 [1][2]

### Thinking Machines LabはTinker Servingのプロンプトや出力を学習に使用するか？

使用しない。Tinker Servingのドキュメントでは、プロンプト、出力、チェックポイントをモデルの学習やファインチューニングに使用せず、リクエストの処理完了後も保持しないとしている。ただし、抽出されたリクエストが自動安全分類器によって検知された場合は、例外として30日間保持する。 [2]

## 引用できる文

- Thinking Machines Labは2026年12月9日、既存のTinker APIキー保有者を対象に、ウェイティングリストなしでTinker Servingのパブリックベータを公開した。 [1]
- Tinker Servingは、計算リソースを事前に確保した専用の推論エンドポイントで動作し、学習負荷の急増から切り離されている。ベータ期間中の稼働率目標は99.9%以上である。 [1]
- Tinker Servingは、OpenAI互換API、Anthropic Messages互換API、および未加工のトークンと完全な対数確率情報（logprobs）を取得できる低レベルのストリーミング対応Inference SDKを提供する。 [1][3]
- パブリックベータ公開時、Tinker Servingは256Kコンテキストの7モデルに対応し、通常のTinkerのサンプリングと同じ100万トークン当たりの単価を適用した。 [1][4]
- Tinker Servingは米国リージョンで稼働しており、顧客のプロンプト、出力、チェックポイントをThinking Machines Labのモデルの学習に使用しない。 [2]
- ファインチューニングしたモデルをTinker Servingで提供するには、開発者はsave_weights_for_samplerでLoRAの重みを保存し、学習セッション終了後に推論用モデルIDとチェックポイントのパスをセミコロンで連結して渡す。 [3]

## 年表

- 2025-10-01: Thinking Machines Labが、オープンウェイトモデルをLoRAでファインチューニングするためのマネージドAPIとして、Tinkerのプライベートベータを発表。 [6]
- 2026-12-08: Thinking Machines LabがTinkerの対応モデルにQwen4-35B-A3Bを追加。 [1]
- 2026-12-09: Thinking Machines LabがTinker Servingのパブリックベータを公開。7モデルに対応し、OpenAI互換API、Anthropic互換API、ストリーミング対応のInference SDKを提供。 [1]

## 出典

1. Tinker Serving: Public Beta. Thinking Machines Lab. 公開 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (閲覧 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (閲覧 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (閲覧 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (閲覧 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (閲覧 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. 公開 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (閲覧 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. 公開 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (閲覧 2026-12-11; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Tinker Serving." 版 81f87da6, 2026-12-11. https://mimirwiki.com/ja/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/ja/wiki/tinker-serving](https://mimirwiki.com/ja/wiki/tinker-serving)
