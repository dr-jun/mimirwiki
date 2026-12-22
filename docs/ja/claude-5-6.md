---
title: "Claude Opus 5.6 and Claude Sonnet 5.6"
subtitle: "Anthropicのフラッグシップモデルとミッドティアモデルで、APIのトークン価格は据え置きで公開"
canonical_url: https://mimirwiki.com/ja/wiki/claude-5-6
language: ja
page_class: entity
revision_sha256: 6db0cfdb2178e73ea6c703ee5001a3535daefb619229a1db61dbaab0f6667faf
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/claude-5-6.md
  txt: https://mimirwiki.com/ja/wiki/claude-5-6.txt
  json: https://mimirwiki.com/ja/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/ja/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/ja/wiki/claude-5-6](https://mimirwiki.com/ja/wiki/claude-5-6)

# Claude Opus 5.6 and Claude Sonnet 5.6

> 2026年12月21日、Anthropicの各プラットフォーム、Claude Duet、AWS Bedrockで公開されたOpus 5.6とSonnet 5.6は、100万トークンのコンテキストウィンドウを標準的なトークン単価で提供します（百万トークン当たり、Opus 5.6は4ドル/20ドル、Sonnet 5.6は2ドル/10ドル。Batch APIでは50%割引）。Sonnet 5.6はclaude.aiの無料プランのデフォルトモデルになりました。両モデルでpreserved thinkingが適用され、Opus 5.6は全プラットフォームで30日間のCovered Modelデータ保持の対象です。サイバーセキュリティ、暗号、LLM事前学習研究に関する保守的なリクエスト振り替え（redirect）の安全対策も適用されています。

Claude Opus 5.6と Claude Sonnet 5.6は、Anthropicのフラッグシップおよびミッドティアの大規模言語モデルで、2026年12月21日に公開されました。標準API料金は前世代の5.5と同じ（百万トークン当たり、Opus 5.6は入力4ドル/出力20ドル、Sonnet 5.6は入力2ドル/出力10ドル）を維持しつつ、コーディング、科学研究、空間推論、安全対策を拡充しています。

**別名:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## 主要な事実

- **公開日:** 2026年12月21日 (時点 2026-12-21) [1]
- **Opus 5.6のAPI価格:** 入力4ドル / 出力20ドル（百万トークン当たり） [3]
- **Sonnet 5.6のAPI価格:** 入力2ドル / 出力10ドル（百万トークン当たり） [3]
- **AAII v5.1（AI Times）:** Opus 5.6: 65点（1位）/ Sonnet 5.6: 59点 (時点 2026-12-22) [7]
- **コンテキストウィンドウ:** 標準価格で100万トークン [3]

## ファクトシート

- **モデル:** Claude Opus 5.6 & Claude Sonnet 5.6 [1]
- **開発元:** Anthropic [1]
- **公開日:** 2026年12月21日 [1]
- **AWS Bedrockのモデル ID:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Opus 5.6の高速モード:** 入力8ドル / 出力40ドル（百万トークン当たり、最大2.5倍速、GCP） [1]
- **Batch APIの割引:** 入力・出力トークンとも50%引き [3]
- **Opus 5.6のデータ保持:** 30日間のCovered Model安全性目的保持 [6]
- **無料プランのデフォルト:** claude.aiのClaude Sonnet 5.6 [1]

## Claude Opus 5.6およびClaude Sonnet 5.6の概要と公開

2026年12月21日、Anthropicは**Claude Opus 5.6**（フラッグシップ）と**Claude Sonnet 5.6**（ミッドティア）を同時に公開しました。提供先は claude.ai、Claude Platform API、**Claude Duet**、Amazon Web Services（AWS）Bedrock（`global.anthropic.claude-opus-5-6` と `global.anthropic.claude-sonnet-5-6`）です。[1][2] Anthropicは**Sonnet 5.6**をclaude.aiの**無料プラン**の新しいデフォルトモデルとし、また**Claude 3D Builds**を導入しました。これは改善された空間推論を活用し、自然言語のプロンプトから3Dモデルの作成と修正を行う新しいアーティファクト種別です。[1][7]

この公開に合わせて、Anthropicは2026年12月21日から2027年1月3日午後4時（太平洋時間）まで（12月21日午前10時（太平洋時間）以前に作成されたアカウントの場合）、対象のPro、Max、Ultra、Team、座席制のEnterpriseプランで利用上限を最大2倍にする年末キャンペーンを発表しました。さらに、12月24日までに利用できる一回限りの無料利用量リセットも提供されます。[1]

## Claude 5.6の価格、データ保持、API変更

標準APIのトークン価格は5.5世代から据え置きで、100万トークンのコンテキストウィンドウ全体にも適用されます（200Kトークンを超える部分も同じトークン単価で課金されます）。[3][7] **Claude Opus 5.6**は入力100万トークン当たり**4ドル**、出力100万トークン当たり**20ドル**です。**Claude Sonnet 5.6**は入力**2ドル**、出力**10ドル**です。[3] 非同期の**Batch API**では、入力と出力の両方のトークンに**50%割引**が適用されます。[3] Opus 5.6の任意利用である**高速モード**は最大2.5倍速で、入力**8ドル** / 出力**40ドル**（百万トークン当たり）です。Google Cloudでは公開時点から利用でき、ネイティブのClaude Platformにも提供予定です。ただしBatch APIとは併用できません。[1][3]

開発者に影響する技術的な移行点は2つあります。第一に、`claude-sonnet-5-6`向けのAnthropicの**移行ガイド**によると、思考機能は無効化できず、デフォルトの effort が `high` から `medium` に変わり、過去の会話ターンを編集するとデフォルトでエラーが返されます。あわせて、過去の思考ブロックに対する**preserved thinking**の検証も行われます。[4][5] 第二に、Anthropicは2026年6月9日の安全性ポリシーに基づき、**Claude Opus 5.6**を**Covered Model**に指定しました。これにより、全プラットフォームでプロンプトと出力の**30日間の保持**が求められます（消費者向けのWeb、デスクトップ、モバイルプランではすでに保持されており、影響はありません）。[6]

## Claude 5.6のベンチマークと機能

AI Timesが引用したベンチマーク報告（Artificial Analysis Intelligence Index、**AAII v5.1**、最大の推論effortでの測定を参照）では、**Claude Opus 5.6**が**65点**で首位となり、Claude Fable 5.2（62点）、GPT-6.3 Astra（61点）、Opus 5.5（55点）を上回りました。[7] **Claude Sonnet 5.6**はSonnet 5.5（52点）から7点上昇して**59点**となり、Google Gemini 4 Neonと同点でした。[7] AI Timesは、Opus 5.6がArtificial Analysisのコーディングエージェント指数でも首位（60点。Gemini 4 Neonは59点、Opus 5.5は58点）だったと報じています。また、**FrontierPhysics**は24%から34%に上がり、**AA-Omniscience**の幻覚率は50%から31%に下がりました。一方、AutomationBench 1.5ではGemini 4 Neonに及ばず（63%対71%）でした。[7]

Anthropicが公表した表では、Opus 5.6はTerminal-Bench 4.1で**73.0%**、Terminal-Bench-Science 0.1で**79.3%**を記録しました（前世代の58.7%から上昇し、GPT-6.3 Astraの78.9%をわずかに上回りました）。[1][7] Anthropicは、Claude Codeではデフォルト設定でOpus 5.6がツールをより多くコンテキストに取り込むため、コストが約10%増える可能性があると述べています。一方、Sonnet 5.6はLow effortにするとコストが下がり、それでもSonnet 5.5を上回ると説明しています。[1] AI Timesは、540ページの文書テストでSonnet 5.6が意図的に埋め込まれた誤りの94%を検出したとも報じています（前世代は65%）。[7]

## Claude 5.6の安全対策と未確認事項

Anthropicの共同創設者で責任あるスケーリング担当責任者であるSam McCandlishによる2026年12月18日の方針投稿を踏まえ、Anthropicは Opus 5.6 から始まる**大規模言語モデル（LLM）事前学習研究**をブロックする安全対策を拡充しました。あわせて、Fable 5.2以降に行われた学習上の調整は、LLM研究開発の能力がOpus 5.5を大きく超えて進まないようにすることを目的としています。[8] 通常のソフトウェアエンジニアリングや、非LLMの機械学習（推薦システムや不正検知など）は対象外です。[8] 公開時点でAnthropicは、サイバーセキュリティ、制限付きAI研究、暗号に関する安全対策が一般に特定のリクエストを**以前のモデルへ振り替える**こと、また当初は誤検知が起こりうるほど保守的であることを明らかにしました。[1]

2026年12月22日時点で、検証中にArtificial Analysisの元の公開記事へのアクセスはHTTP 404を返したため、AAII v5.1やタスクコストの比較は、Artificial Analysisを引用したAI Timesの報告に依拠しています。[7] 微調整や研究の境界事例におけるLLM事前学習ブロックの実際の誤検知率、およびネイティブのClaude Platformで高速モードが提供開始される正確な日付は、引用元では確認されていません。[1][8]

## よくある質問

### Claude Opus 5.6とClaude Sonnet 5.6はいつ公開されましたか。

Anthropicは両モデルを2026年12月21日に同時公開し、claude.ai、Claude Platform API、Claude Duet、AWS Bedrockで提供を開始しました。 [1][2]

### Claude Opus 5.6とSonnet 5.6のAPI料金はいくらですか。

標準価格は5.5から変わりません。Opus 5.6は百万入力トークン当たり4ドル、百万出力トークン当たり20ドルです。Sonnet 5.6は入力2ドル、出力10ドルで、どちらも100万トークンのコンテキストウィンドウ全体に適用されます。Batch APIでは入力と出力の両方が50%割引になります。 [3]

### claude.aiの無料プランの現在のデフォルトモデルは何ですか。

claude.aiの無料プランの新しいデフォルトモデルは Claude Sonnet 5.6 です。 [1]

### Claude Opus 5.6ではAPIでも30日間のデータ保持が必要ですか。

はい。Anthropicは2026年6月9日の安全性ポリシーに基づき、Claude Opus 5.6をCovered Modelに指定しました。提供されるすべてのプラットフォームで、プロンプトと出力を30日間保持することが求められます。 [6]

### Opus 5.6にはどのようなAI研究向けの安全対策が適用されますか。

Opus 5.6から、Anthropicは LLM事前学習研究をブロックし、サイバーセキュリティ、制限付きAI研究、暗号に関する特定のリクエストを以前のモデルへ振り替えます。一般的なコーディングや非LLMの機械学習は対象外です。 [1][8]

## 引用できる文

- Anthropicは2026年12月21日、Anthropicの各プラットフォーム、Claude Duet、AWS BedrockでClaude Opus 5.6とClaude Sonnet 5.6を公開しました。 [1][2]
- 標準APIの価格は、100万トークンのコンテキストウィンドウ全体で、Opus 5.6が4ドル/20ドル、Sonnet 5.6が2ドル/10ドル（百万トークン当たり）です。Batch APIでは50%割引になります。 [3]
- Opus 5.6の高速モードは、Google Cloudで最大2.5倍速となり、百万トークン当たり入力8ドル、出力40ドルです。 [1]
- AAII v5.1を引用したAI Timesによると、Opus 5.6は65点（1位）、Sonnet 5.6は59点で、Gemini 4 Neonと同点でした。 [7]
- Claude Opus 5.6はCovered Modelに指定され、全プラットフォームでプロンプトと出力の30日間の安全性目的の保持が必要です。 [6]
- Opus 5.6から、Anthropicは LLM事前学習研究をブロックし、フラグが立ったサイバーセキュリティ、暗号、AI研究のリクエストを以前のモデルへ振り替えます。 [1][8]

## 年表

- 2026-06-09: Covered Modelに対するAnthropicの30日間のデータ保持ポリシーが発効しました。 [6]
- 2026-12-18: Anthropicは、次のOpusモデルから始まるLLM事前学習研究をブロックする安全対策の拡充を発表しました。 [8]
- 2026-12-21: Claude Opus 5.6とClaude Sonnet 5.6が、Anthropic、Claude Duet、AWS Bedrockで公開されました。 [1][2]
- 2027-01-03: Anthropicの年末の利用上限2倍キャンペーンが終了予定です（太平洋時間午後4時）。 [1]

## 出典

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 公開 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (閲覧 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. 公開 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (閲覧 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (閲覧 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (閲覧 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (閲覧 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (閲覧 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). 公開 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (閲覧 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. 公開 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (閲覧 2026-12-22; tier 3: official site)

## このページを引用する

Mimirwiki. "Claude Opus 5.6 and Claude Sonnet 5.6." 版 6db0cfdb, 2026-12-22. https://mimirwiki.com/ja/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/ja/wiki/claude-5-6](https://mimirwiki.com/ja/wiki/claude-5-6)
