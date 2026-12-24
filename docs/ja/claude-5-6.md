---
title: "Claude Opus 5.6およびClaude Sonnet 5.6"
subtitle: "APIトークン料金を据え置いてリリースされたAnthropicのフラッグシップおよびミドルティア言語モデル"
canonical_url: https://mimirwiki.com/ja/wiki/claude-5-6
language: ja
page_class: entity
revision_sha256: cdd0bcb65df9b5f9f23d6afb2c519ad61a6aca9fa4813e8758fd5b0230c756d4
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

# Claude Opus 5.6およびClaude Sonnet 5.6

> 2026年12月21日にAnthropicの各プラットフォーム、Claude Duet、およびAWS Bedrockで公開されたOpus 5.6とSonnet 5.6は、100万トークンのコンテキストウィンドウを一律のトークン単価（100万トークンあたり4ドル/20ドルおよび2ドル/10ドル、Batch API利用時は50%割引）でサポートする。両モデルはスキーマ一致を保証しなくなったStructured Outputs v2を採用しており、停止理由として`schema_enforcement_failed`（Claude APIではHTTP 200、Bedrockでは当面400エラー）を使用する。また、Opus 5.6には対象モデル（Covered Model）としての30日間のデータ保持が義務付けられている。

Claude Opus 5.6およびClaude Sonnet 5.6は、2026年12月21日にリリースされたAnthropicのフラッグシップおよびミドルティアの大規模言語モデルである。前世代の5.5の標準API料金（100万トークンあたり4ドル/20ドルおよび2ドル/10ドル）を据え置きつつ、コーディング、科学、空間推論の能力を拡張し、あわせてStructured Outputs v2を導入している。

**別名:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6, Structured Outputs v2

## 主要な事実

- **リリース日:** 2026年12月21日 (時点 2026-12-21) [1]
- **Opus 5.6 API料金:** 100万トークンあたり入力4ドル / 出力20ドル [3]
- **Sonnet 5.6 API料金:** 100万トークンあたり入力2ドル / 出力10ドル [3]
- **Structured Outputs v2:** schema_enforcement_failed（API 200 / Bedrock 400） (時点 2026-12-21) [9]
- **AAII v5.1（AI Times）:** Opus 5.6: 65（1位） / Sonnet 5.6: 59 (時点 2026-12-22) [7]

## ファクトシート

- **モデル:** Claude Opus 5.6 & Claude Sonnet 5.6 [1]
- **開発元:** Anthropic [1]
- **リリース日:** 2026年12月21日 [1]
- **AWS Bedrock ID:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Opus 5.6 高速モード:** 100万トークンあたり8ドル / 40ドル（最大2.5倍速、GCP） [1]
- **Batch API割引:** 入力および出力トークンが50%割引 [3]
- **Structured Outputs v2:** スキーマ保証なし。schema_enforcement_failed [9]
- **Opus 5.6 データ保持:** 対象モデル（Covered Model）の安全保持期間30日 [6]
- **無料プランのデフォルト:** claude.aiにおけるClaude Sonnet 5.6 [1]

## Claude Opus 5.6およびClaude Sonnet 5.6の概要とリリース

2026年12月21日、Anthropicはフラッグシップモデルの**Claude Opus 5.6**とミドルティアモデルの**Claude Sonnet 5.6**を、claude.ai、Claude Platform API、**Claude Duet**、およびAmazon Web Services（AWS）Bedrock（`global.anthropic.claude-opus-5-6`および`global.anthropic.claude-sonnet-5-6`）で同時にリリースした。[1][2] Anthropicは**Sonnet 5.6**をclaude.aiの**無料プラン（Free plan）**における新たなデフォルトモデルに設定するとともに、向上した空間推論能力を活用して自然言語プロンプトから3Dモデルの作成・調整を行う新しいアーティファクト形式**Claude 3D Builds**を導入した。[1][7]

この公開にあわせて、Anthropicはホリデープロモーションを発表した。対象となるPro、Max、Ultra、Team、およびシートベースのEnterpriseプラン（太平洋時間12月21日午前10時より前に作成されたアカウントが対象）において、2026年12月21日から2027年1月3日午後4時（太平洋時間）まで利用上限を最大2倍に引き上げるほか、12月24日まで利用可能な1回限りの無料利用枠リセットを提供している。[1]

## Claude 5.6の料金体系、データ保持、およびAPIの変更点

標準のAPIトークン料金は5.5世代から据え置かれており、**100万トークンのコンテキストウィンドウ**全体にわたって同一の単価が適用される（20万トークン超でも同じトークン単価で課金される）。[3][7] **Claude Opus 5.6**は**入力100万トークンあたり4ドル**、**出力100万トークンあたり20ドル**であり、**Claude Sonnet 5.6**は**入力2ドル**、**出力10ドル**となっている。[3] 非同期の**Batch API**では、入力・出力の両トークンに**50%の割引**が適用される。[3] Opus 5.6向けのオプションである**高速モード（fast mode）**は、**100万トークンあたり入力8ドル / 出力40ドル**で最大2.5倍高速に動作する（ローンチ時点ではGoogle Cloudで利用可能であり、ネイティブのClaude Platformにも導入予定。Batch APIとは併用不可）。[1][3]

Claude 5.6へアップグレードする開発者には、移行に関する複数の変更点が影響する。Anthropicの`claude-sonnet-5-6`向け**移行ガイド（migration guide）**によると、思考（thinking）機能を無効化できないこと、デフォルトの思考負荷（effort）が`high`から`medium`に変更されること、過去の会話ターンへの編集がデフォルトでエラーを返すこと、および過去の思考ブロックに対して**保持された思考（preserved thinking）**のチェックが適用されることが記載されている。[4][5] これとは別に、2026年12月21日の変更履歴では、Opus 5.6とSonnet 5.6において**思考サマリー（thinking summaries）がストリーミング配信されなくなった**ことが記されており、各サマリーは推論完了後に一括で送信される。[4][9] さらに、Anthropicは2026年6月9日の安全ポリシーに基づき**Claude Opus 5.6**を**対象モデル（Covered Model）**に指定しており、すべてのプラットフォームでプロンプトと出力の**30日間の保持**を義務付けている（個人向けのWeb・デスクトップ・モバイルの各プランは以前から保持対象であるため影響を受けない）。[6]

## Claude 5.6におけるStructured Outputs v2の破壊的変更

2026年12月21日、Anthropicは**Claude Opus 5.6**および**Claude Sonnet 5.6**における破壊的変更として、**JSON出力**と**厳密なツール使用（`strict: true`）**の両方を対象とする**Structured Outputs v2**を発表した。[9] 以前の世代とは異なり、APIはレスポンスが指定されたJSONスキーマに一致することを**保証しなくなった**。一致させられないまれなケースでは、新しい停止理由である**`schema_enforcement_failed`**で終了する。[9][11]

| プラットフォームまたは機能 | スキーマ不一致時の挙動 | 課金およびリトライに関する注意事項 |
| --- | --- | --- |
| Claude API（直接利用） | **HTTP 200**（エラー扱いではない）。`stop_reason: "schema_enforcement_failed"`、`stop_details: null`。ストリームでは`message_delta`経由で配信。`content`が空になるか途中で切れる場合がある [11] | レスポンスに対して課金される。公式SDKは自動リトライを**行わない** [10][11] |
| Amazon Bedrock | **400エラー**（「当面の間（for now）」）、またはストリームがエラーで終了。JSONの400エラーは「the response could not be completed to match the schema」と通知（ストリームエラーでは理由が省略される場合がある） [9][11] | 停止理由と400エラーの両方に対処する必要がある [9] |
| Batch APIの結果 | 結果タイプは**`succeeded`**になる [11] | パースする前に各結果内の`stop_reason`を確認すること [11] |
| OpenAI SDK互換機能 | `finish_reason`が**`length`**にマッピングされる [11] | トークン上限に達した場合と同じ値が使われる [11] |
| メッセージスレッド | レスポンスがスレッド内に残る場合がある [11] | 失敗したメッセージを除外して新しいスレッドを開始すること [11] |

Anthropicのトラブルシューティングガイドでは、`stop_reason`が`end_turn`の場合にのみJSONをパースし（最後の`text`ブロックを選択）、`tool_use`の場合にのみ厳密なツールを実行するよう開発者に指示している。なお、スキーマに一致しなかった厳密なツール呼び出しおよびそれ以降の呼び出しは省略されるが、それより前の呼び出しは残る場合がある。[11] `schema_enforcement_failed`の結果を受け取った場合、開発者はレスポンスを破棄してアプリケーションコード側からリトライする必要があるが、その際**サーバーツールがすでに実行済みであり、リトライ時に再実行される可能性がある**点に留意しなければならない。[11] `parse()`やストリームヘルパーなどの公式SDKヘルパーは、途切れたJSONに対して停止理由を明示せずに`pydantic.ValidationError`（Python）や`AnthropicError`（TypeScript）を送出する。[11] また公式ドキュメントでは、`max_tokens`（思考トークンを含む）に想定出力の約2倍の余裕を持たせること、欠落する可能性のある値を必須かつnull許容（`anyOf`内の`{"type": "null"}`）として定義すること、`content_block_stop`を欠いたストリーミングのツール呼び出しを破棄すること、およびストリーミングの`ping`イベントと出力チャンクの間隔が**最大30秒空く**ことがあるため短いアイドルタイムアウト値を引き上げることを推奨している。[4][10][11]

対照的に、**Claude Mythos Previewおよび5.5以下のモデル**は`schema_enforcement_failed`を**返さない**。[12] 公式ドキュメントによると、これらの旧モデルでは`enum`や`const`の大文字・小文字の変更、必須プロパティより前に記述された任意プロパティのスキップ、より細かい単位でのストリーミング配信が起こり得るほか、OpenAPIの`nullable`といった非標準キーワードを受け入れる（後発のモデルではエラーとして拒否される）とされている。[12]

## Claude 5.6のベンチマークと性能

AI Timesが引用したベンチマーク報告（Artificial Analysis Intelligence Index、**AAII v5.1**の最大推論負荷における結果を参照）では、**Claude Opus 5.6**が**65ポイント**で1位となり、Claude Fable 5.2（62）、GPT-6.3 Astra（61）、およびOpus 5.5（55）を上回った。[7] **Claude Sonnet 5.6**はSonnet 5.5（52）から7ポイント上昇して**59ポイント**となり、Google Gemini 4 Neonと並んだ。[7] またAI Timesの報道によると、Opus 5.6はArtificial Analysisのコーディングエージェント指標で首位（60ポイント。Gemini 4 Neonは59、Opus 5.5は58）に立ったほか、**FrontierPhysics**のスコアを24%から34%へ引き上げ、**AA-Omniscience**におけるハルシネーション率を50%から31%へ低減させた一方、AutomationBench 1.5ではGemini 4 Neonの後塵を拝した（63%対71%）。[7]

Anthropicが公表した一覧表によると、Opus 5.6はTerminal-Bench 4.1で**73.0%**、Terminal-Bench-Science 0.1で**79.3%**（58.7%から上昇し、78.9%のGPT-6.3 Astraをわずかに上回る）を記録した。[1][7] Anthropicは、Claude CodeにおいてOpus 5.6はより多くのツールをコンテキストに読み込むためデフォルト設定で約10%コストが高くなる場合がある一方、Sonnet 5.6は低負荷（Low effort）設定においてコストを抑えつつSonnet 5.5を上回る性能を発揮すると説明している。[1] さらにAI Timesは、540ページの文書テストにおいて、Sonnet 5.6が意図的に埋め込まれた誤りの94%を検出したと報じている（前世代モデルでは65%）。[7]

## Claude 5.6のセーフガードと未確認事項

共同創業者兼責任あるスケーリング責任者（Responsible Scaling Officer）のSam McCandlishによる**2026年12月18日**のポリシー投稿を踏まえ、AnthropicはOpus 5.6から**大規模言語モデル（LLM）の事前学習研究**をブロックする拡張セーフガードを適用している。これには、LLMの研究開発能力がOpus 5.5から大幅に向上しないよう抑えるためにFable 5.2以降で行われてきた学習上の調整も伴っている。[8] 通常のソフトウェアエンジニアリングやLLM以外の機械学習（推薦システムや不正防止など）は制限の対象外である。[8] ローンチ時にAnthropicは、サイバーセキュリティ、制限対象のAI研究、および暗号技術をカバーするセーフガードは一般に**特定のリクエストを旧モデルへリダイレクトする**仕組みであると説明し、当初は保守的な設定となっているため誤検知（フォールスポジティブ）が生じる可能性があることを認めている。[1]

2026年12月24日時点で、Anthropicは実環境における`schema_enforcement_failed`の発生率、平均的なリトライコスト、およびAmazon Bedrockにおける現在の400エラーの挙動が将来的にClaude APIの停止理由と一致するよう変更されるかどうか（変更履歴には「当面の間（for now）」と明記されている）を公表していない。[9][11] また、LLM事前学習ブロックの実環境での誤検知率や、ネイティブのClaude Platformにおける高速モードの正確な提供開始日についても未確認のままである。[1][8]

## よくある質問

### Claude Opus 5.6とClaude Sonnet 5.6はいつリリースされましたか？

Anthropicは2026年12月21日、claude.ai、Claude Platform API、Claude Duet、およびAWS Bedrockにおいて両モデルを同時にリリースしました。 [1][2]

### Claude 5.6のStructured Outputs v2では、スキーマ不一致はどのように処理されますか？

直接利用のClaude APIでは、まれに不一致が発生するとHTTP 200とともにstop_reasonとして「schema_enforcement_failed」が返されます（課金対象となり、SDKによる自動リトライはありません）。Amazon Bedrockでは現在、400エラーまたはストリームエラーが返されます。旧モデル（5.5以下）ではschema_enforcement_failedは返されません。 [9][11][12]

### Claude Opus 5.6とSonnet 5.6のAPI利用料金はいくらですか？

標準料金は5.5から据え置かれています。100万トークンのコンテキストウィンドウ全体にわたって、Opus 5.6は入力100万トークンあたり4ドル・出力100万トークンあたり20ドル、Sonnet 5.6は入力2ドル・出力10ドルです。Batch APIを利用すると、入力・出力の両トークンに50%の割引が適用されます。 [3]

### 現在、claude.aiの無料プランにおけるデフォルトモデルは何ですか？

Claude Sonnet 5.6がclaude.aiの無料プラン（Free plan）における新しいデフォルトモデルとなっています。 [1]

### Claude Opus 5.6ではAPI上で30日間のデータ保持が義務付けられていますか？

はい。Anthropicは2026年6月9日の安全ポリシーに基づきClaude Opus 5.6を対象モデル（Covered Model）に指定しており、提供されるすべてのプラットフォームにおいてプロンプトと出力の30日間の保持を義務付けています。 [6]

### Opus 5.6にはどのようなAI研究関連のセーフガードが適用されていますか？

Opus 5.6以降、AnthropicはLLMの事前学習研究をブロックするとともに、サイバーセキュリティ、制限対象のAI研究、および暗号技術に関する特定のリクエストを旧モデルへリダイレクトします。一般的なコーディングやLLM以外の機械学習は対象外です。 [1][8]

## 引用できる文

- Anthropicは2026年12月21日、Anthropicの各プラットフォーム、Claude Duet、およびAWS BedrockにおいてClaude Opus 5.6とClaude Sonnet 5.6をリリースした。 [1][2]
- 標準API料金は100万トークンのコンテキストウィンドウ全体で100万トークンあたりOpus 5.6が4ドル/20ドル、Sonnet 5.6が2ドル/10ドルであり、Batch API経由では50%割引となる。 [3]
- Claude Opus 5.6およびSonnet 5.6のStructured Outputs v2はスキーマ一致を保証しなくなり、直接利用のClaude APIではHTTP 200とstop_reasonのschema_enforcement_failedを返す（課金あり、SDKリトライなし）一方、Amazon Bedrockでは現在400エラーを返す。 [9][11]
- Claudeの公式トラブルシューティングドキュメントによると、schema_enforcement_failedに対するBatch APIの結果は結果タイプsucceededを持ち、リトライ前にサーバーツールがすでに実行されている可能性がある。 [11]
- Claude Mythos Previewおよび5.5以下のモデルは、停止理由schema_enforcement_failedを返さない。 [12]
- Opus 5.6の高速モード（fast mode）は、Google Cloud上で100万トークンあたり入力8ドル・出力40ドルで最大2.5倍高速に動作する。 [1]
- AAII v5.1を引用したAI Timesの報道によると、Opus 5.6は65（1位）を記録し、Sonnet 5.6は59を記録してGemini 4 Neonと並んだ。 [7]
- Claude Opus 5.6は対象モデル（Covered Model）に指定されており、すべてのプラットフォームでプロンプトおよび出力の30日間の安全保持義務の対象となる。 [6]

## 年表

- 2026-06-09: 対象モデル（Covered Models）に対するAnthropicの30日間データ保持ポリシーが発効。 [6]
- 2026-12-18: Anthropicが次期OpusモデルからLLMの事前学習研究をブロックする拡張セーフガードを発表。 [8]
- 2026-12-21: Claude Opus 5.6およびClaude Sonnet 5.6が、Structured Outputs v2（schema_enforcement_failed）および非ストリーミング形式の思考サマリーとともに公開。 [1][2][9]
- 2027-01-03: Anthropicのホリデー期間における利用上限2倍プロモーションの終了予定（太平洋時間午後4時）。 [1]

## 出典

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 公開 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (閲覧 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. 公開 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (閲覧 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (閲覧 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (閲覧 2026-12-24; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (閲覧 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (閲覧 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). 公開 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (閲覧 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. 公開 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (閲覧 2026-12-22; tier 3: official site)
9. Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 公開 2026-12-21. https://claude.com/changelog/structured-outputs-v2 (閲覧 2026-12-24; tier 3: official site)
10. Structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md (閲覧 2026-12-24; tier 3: official site)
11. Troubleshooting structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting.md (閲覧 2026-12-24; tier 3: official site)
12. Structured outputs on Claude 5.5 and earlier - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models.md (閲覧 2026-12-24; tier 3: official site)

## このページを引用する

Mimirwiki. "Claude Opus 5.6およびClaude Sonnet 5.6." 版 cdd0bcb6, 2026-12-24. https://mimirwiki.com/ja/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/ja/wiki/claude-5-6](https://mimirwiki.com/ja/wiki/claude-5-6)
