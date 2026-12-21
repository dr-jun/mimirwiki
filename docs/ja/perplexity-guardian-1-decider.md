---
title: "Perplexity Guardian 1 Decider"
subtitle: "ログとAIエージェントセッションを方針違反の観点で評価するサイバーセキュリティ判定モデル"
canonical_url: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
language: ja
page_class: entity
revision_sha256: 7e0993f3bc7c86034edda64ce349ccfabd35b15955eee488465a7236632a086b
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> 2026年12月中旬に公開された Guardian 1 Decider（API 変更履歴では12月15日、公開発表の報道では12月16日）は、262,144トークン（256K）のコンテキストウィンドウで、ログ、エージェントセッション、エンドポイントの活動、フィッシングメッセージ、プロンプトインジェクションのリスクを審査します。入力100万トークンあたり0.02ドルで、出力は無料です。POST /v1/decisions または非同期の Batch API で実行できます。自己報告による評価では、5,463件の社内テストセットで0.9229 AUPRC、48の外部ベンチマークの平均で0.8136 AUPRC を示しています。リリース前の外部テスターの名前は公表されていません。

Perplexity Guardian 1 Decider（モデルID: guardian-1-decider）は、Perplexity の Decisions API で提供されるサイバーセキュリティ判定モデルです。テキストを生成する代わりに、ログ、AIエージェントセッション、信頼できないコンテンツを平易な言葉で書かれた方針の質問に照らして評価し、較正された確率を返します。

**別名:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## 主要な事実

- **モデルIDとエイリアス:** guardian-1-decider / guardian-decider-latest [1]
- **API 提供開始日:** 2026年12月15日（変更履歴）、12月16日（報道） (時点 2026-12-16) [2]
- **価格:** 入力100万トークンあたり0.02ドル（出力は無料） [1]
- **コンテキストウィンドウ:** 262,144トークン（256K） [1]
- **SecDetect ベースの評価:** 0.9229 AUPRC（5,463件、自己報告） [8]

## ファクトシート

- **名称:** Guardian 1 Decider [1]
- **開発元:** Perplexity AI [1]
- **モデルID:** guardian-1-decider [1]
- **ローリングエイリアス:** guardian-decider-latest [1]
- **エンドポイント:** POST /v1/decisions（リアルタイムおよび Batch API） [1]
- **コンテキストウィンドウ:** 262,144トークン（状態と質問1件の合計） [1]
- **質問の種類:** noul、choice（255件まで）、score（10件まで）。locate は非対応 [1]
- **価格:** 入力100万トークンあたり0.02ドル、出力は無料 [1]

## Perplexity Guardian 1 Decider の概要と公開

Perplexity Guardian 1 Decider は、Perplexity Guardian サイバーセキュリティ製品群の最初のモデルで、Perplexity の Decisions API（`POST /v1/decisions`）上で動作します。[1][8] Perplexity の API 変更履歴では、`guardian-1-decider` のサポートは2026年12月15日から始まったとされています。一方、VentureBeat と TMC Insight は、Perplexity による公式発表が2026年12月16日だったと報じています。[2][7][8] 生成型のチャットモデルと異なり、判定モデルはテキストではなく型付きの数値スコアを返すため、ソフトウェアのパイプラインが確率を固定のしきい値と比較できます。[1][3]

主な利用目的は、5つのセキュリティスクリーニング作業です。ウェブページやツール出力に対するプロンプトインジェクションの検査、方針文に照らした AIエージェントセッションの監査、クラウドおよび ID の監査ログの確認、エンドポイントのプロセスツリーとシェルコマンドの確認、受信フィッシングメールの確認です。[1] しきい値ベースのゲートを導入するチームには、確率分布がバージョン間で変わりうるため、ローリングエイリアスの `guardian-decider-latest` ではなく `guardian-1-decider` を固定することが Perplexity から推奨されています。[1] VentureBeat は、2026年後半にレビューされた6つのAIセキュリティ製品のうち、Guardian がセルフサービスAPIで提供される唯一の製品だったと指摘しています。[7]

## Perplexity Guardian 1 Decider の API、価格、導入

Guardian 1 Decider は、`state` として文字列、JSONオブジェクト、配列を受け付けます（画像を含む）。状態と質問1件を合わせて **262,144トークン（256K）** のコンテキストウィンドウに収まる必要があり、上限を超えるリクエストは HTTP 400 で失敗します。[1] 対応する質問形式は、`noul`（0から1までの確率による はい/いいえ）、`choice`（255件までの選択肢）、`score`（順序付きの10段階まで）です。[1][3] `locate`（範囲抽出）の質問には対応しておらず、要求されると HTTP 400 と `"Locate is not enabled for this model"` を返します。[1][2] ライブ呼び出しでは `mode: "web_grounding"` を指定できます。標準の Decision API のクイックスタートのパターンも適用されます。[1][4]

ホスト型の価格は、入力100万トークンあたり **0.02ドル** で、出力は無料です。リクエストごとの手数料はありません。これは `pplx-decider-v1.3` と同じ価格です。[1][8] ログの過去分の一括処理や夜間のセッション監査などの非同期ジョブには、Batch API を使えます。Batch API は、1ファイルあたり最大50,000件の `/v1/decisions` リクエストを含む JSONL ファイルを受け付け（1行あたり768,000バイト、インライン画像を除く）、24時間以内の完了を目標とします。バッチモードでは `mode` は非対応で、ドキュメント上のレート制限は毎秒10リクエストです。[1][2][5] 一方、Perplexity のローカルのメニューバーツール **Decider for Mac** は、Guardian 1 Decider ではなく、汎用の4Bモデル `pplx-decider-flash-v1.2` を `http://127.0.0.1:8080/v1/decisions` で実行します。なお、ホスト型 API の `pplx-decider-flash-v1.2` は2026年12月28日に提供終了が予定されています。[2][6]

## Perplexity Guardian 1 Decider のベンチマークとスクリーニング費用

Perplexity による自己報告の評価（違反2,342件を含む5,463件のケース）では、Guardian 1 Decider は **0.9229 AUPRC**（適合率と再現率の曲線下面積）を達成しました。`pplx-decider-v1.3`（0.8736）と Jev 1.14（0.8164）を上回っています。[8] Perplexity のブログ記事は5,463件のセット全体を SecDetect と呼んでいましたが、同社の広報担当者は VentureBeat に対し、社内の SecDetect ケース4,463件と BrowseSafe++ ケース1,000件を組み合わせたものだと説明しています。[7] 誤検知率を1%に抑えた場合、Guardian は違反2,342件のうち806件（34.4%）を検出しました。誤検知率が5%の場合は1,759件（75.1%）を検出しています。[7][8] Perplexity が実施した48の外部セキュリティベンチマーク全体では、差はかなり小さくなりました。Guardian の平均は **0.8136 AUPRC** で、Claude Haiku 5.5 は0.8120、Decider v1.3 は0.8063でした。[7][8]

Perplexity はさらに、2026年11月10日から12月3日までに実行された、約110億入力トークン、約46万件のオフラインリクエストに基づく、社内の30日間のスクリーニング費用の見積もりも公表しています。その内訳は、Decider Flash v1.3 が **136ドル**、Guardian 1 Decider と Decider v1.3 が **272ドル**、Jev 1.14 が **572ドル**、Claude Haiku 5.5 が **1,362ドル**、Claude Sonnet 5.5 が **27,235ドル** です（人によるレビューと後続の調査にかかる費用を除く）。[8] Perplexity によると、25万件を超えるエージェントセッションのスクリーニングには約217ドルかかるとされています。また、社内のトリアージで14,513件の呼び出しにフラグが立ち、225件の検知ルールの更新がマージされ、最もノイズの多いルールのアラート量を90%削減したとのことです。[8]

## Perplexity Guardian 1 Decider の制約と未確認事項

独立したレビュー担当者は、テストと導入ガバナンスに関する透明性の不足を指摘しています。VentureBeat は、Perplexity の広報担当者が、外部のアドバイザー、パートナー、協力者が公開前に Guardian をテストしたと述べたものの、Perplexity は外部のリリース前テスターの名前を一切明らかにしておらず、社内の SecDetect ベンチマークにも公開予定日は発表されていないと報じています。[7] TMC Insight も、低い推論価格ではアナリストのトリアージ費用が考慮されていないと注意を促し、本番ログをホスト型 API に送信する前に、トークン、パスワード、個人データなどの機密ログの扱いを確認するようセキュリティ責任者に助言しています。[8]

2026年12月21日時点で、ここで確認したドキュメントやニュース記事では、基盤となるベースモデルのアーキテクチャ、パラメータ数、学習データの構成、そして Perplexity のベンチマークスコアの独立した第三者による再現は開示されていません。[1][7][8]

## よくある質問

### Perplexity Guardian 1 Decider とは何ですか？

Perplexity の Decisions API（POST /v1/decisions）で提供されるサイバーセキュリティ判定モデルです。ログ、AIエージェントセッション、信頼できないコンテンツを、平易な言葉で書かれたはい/いいえ、選択、採点の質問に照らして評価し、生成されたテキストではなく確率を返します。 [1][3]

### Guardian 1 Decider の費用とコンテキストの上限は？

入力100万トークンあたり0.02ドルで、出力は無料です。リクエストごとの手数料はありません。コンテキストウィンドウは262,144トークン（256K）で、状態の入力と質問1件を合わせた量です。 [1]

### Guardian 1 Decider は locate の質問に対応していますか、また Decider for Mac で動作しますか？

どちらも対応していません。Guardian 1 Decider は locate（範囲抽出）の質問に HTTP 400 を返します。Decider for Mac は Guardian 1 Decider ではなく、別の4Bモデル pplx-decider-flash-v1.2 をローカルで実行します。 [1][6]

### Guardian 1 Decider のベンチマーク結果は？

Perplexity が自ら実施した評価では、5,463件のセットで0.9229 AUPRC、外部48ベンチマークの平均で0.8136 AUPRCでした。5,463件の内訳は、広報担当者が VentureBeat に語ったところでは、SecDetect 4,463件と BrowseSafe++ 1,000件です。後者は Claude Haiku 5.5 の0.8120にほぼ並びます。 [7][8]

### Guardian 1 Decider の評価は第三者によって検証されていますか？

VentureBeat が2026年12月18日時点で報じた限りでは、名前の挙がった外部のリリース前テスターも、第三者による再現もありませんでした。SecDetect には公開予定日が発表されていません。 [7]

## 引用できる文

- Perplexity の API 変更履歴では、2026年12月15日付で guardian-1-decider のサポートが追加されました。一方、VentureBeat と TMC Insight は、同年12月16日の公開発表を報じています。 [2][7][8]
- Guardian 1 Decider の価格は入力100万トークンあたり0.02ドルで、出力は無料です。コンテキストウィンドウは262,144トークンです。 [1]
- Guardian 1 Decider は noul、choice（255件まで）、score（10段階まで）の質問に答えますが、locate の質問は HTTP 400 で拒否します。 [1][2]
- Perplexity の5,463件の評価（違反2,342件）で、Guardian 1 Decider は0.9229 AUPRC を達成しました。違反の検出率は、誤検知率1%で34.4%、5%で75.1%でした。 [7][8]
- Perplexity が実施した48の外部セキュリティベンチマークで、Guardian 1 Decider の平均は0.8136 AUPRC であり、Claude Haiku 5.5 の0.8120に対して上回りました。 [7][8]
- Perplexity は Guardian 1 Decider の外部リリース前テスターの名前を挙げておらず、SecDetect には公開予定日がありません。 [7]

## 年表

- 2026-11-10: Perplexity の社内オフラインスクリーニング作業の期間（12月3日まで）の開始。費用の見積もりに使われた期間です。 [8]
- 2026-12-15: Perplexity の API 変更履歴に、Decisions API における guardian-1-decider の提供が記載されます。 [2]
- 2026-12-16: VentureBeat と TMC Insight が、Perplexity による Guardian 1 Decider の公式発表を報じます。 [7][8]
- 2026-12-18: VentureBeat が、6つのAIセキュリティモデルを比較した監査記事を公開し、Guardian のセルフサービスAPIと名前の挙がらないテスターに言及します。 [7]
- 2026-12-28: ホスト型 pplx-decider-flash-v1.2 の提供終了予定日（Guardian 1 Decider とは無関係）。 [2]

## 出典

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (閲覧 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. 公開 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (閲覧 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (閲覧 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (閲覧 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (閲覧 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (閲覧 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. 公開 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (閲覧 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. 公開 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (閲覧 2026-12-21; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Perplexity Guardian 1 Decider." 版 7e0993f3, 2026-12-21. https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider)
