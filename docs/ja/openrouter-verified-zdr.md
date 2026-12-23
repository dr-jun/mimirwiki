---
title: "OpenRouter Verified ZDR"
subtitle: "OpenRouterが2026年12月に発表した、より高い保証水準のゼロデータ保持（ZDR）ティア、カナリアプローブ、:tee暗号化推論"
canonical_url: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
language: ja
page_class: entity
revision_sha256: 55d41e36665a0ea68e2cc9a2f6ad8d3003b0b863aae85b38d893ed4aaa197895
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr.jsonld
translations:
  en: https://mimirwiki.com/wiki/openrouter-verified-zdr
  ko: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
  zh: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
  es: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
  de: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
  fr: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
  pt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  it: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/ja/wiki/openrouter-verified-zdr](https://mimirwiki.com/ja/wiki/openrouter-verified-zdr)

# OpenRouter Verified ZDR

> 2026年11月のプロバイダーによるデータ処理インシデントを受けて、OpenRouterは4段階のプロバイダーデータポリシーモデルを導入しました（同社の投稿によると2026年12月24日発効）。また、初日から127モデルでVerified ZDRを開始し（全プランで無料、オプトイン）、1,436エンドポイントでカナリアプローブを有効化し、プロバイダーのセキュリティメタデータを公開し、16モデルで:teeエンクレーブエンドポイントを公開しました。すべての検証基準と件数は、OpenRouter自身の報告によるものです。

OpenRouter Verified ZDRは、AIモデルルーターのOpenRouterが2026年12月21日に発表した、オプトイン型のルーティング階層です。契約上の約束だけでは満たせない要件を満たすゼロデータ保持（ZDR）推論プロバイダーに限定してAPIリクエストをルーティングします。その要件は、OpenRouterのZDR定義に基づく四半期ごとの独立監査、またはStripeのベンダーセキュリティ評価のいずれかで、加えて自動化されたカナリアプローブとフィンガープリンティングを併用します。

**別名:** Verified ZDR, OpenRouter ZDR, OpenRouter :tee

## 主要な事実

- **発表日:** 2026年12月21日（4段階のティアは2026年12月24日発効） (時点 2026-12-21) [1]
- **初日の対象範囲:** Verified ZDRの対象127モデル（OpenRouterの公表値。全プランで無料のオプトイン切り替え） (時点 2026-12-21) [1]
- **認定の経路:** 四半期ごとの独立監査（Modalが第一号）またはStripeのベンダーセキュリティ評価 [1]
- **カナリアプローブの対象範囲:** 88プロバイダーの1,436エンドポイント（公開ZDRの件数は2本の投稿で1,165件と1,162件） (時点 2026-12-21) [3]
- **:tee暗号化エンドポイント:** 4プロバイダー（NEAR AI、Chutes、Cohere、Tinfoil）の16モデル。フォールバックなし (時点 2026-12-21) [4]

## ファクトシート

- **運営者:** OpenRouter, Inc. [1]
- **発表日:** 2026年12月21日 [1]
- **プロバイダーティアの展開:** 2026年12月24日発効（4段階） [2]
- **初期動作:** オプトイン切り替え（既存のZDR利用者はStandard ZDRのまま） [1]
- **価格:** 全プランで無料（OpenRouterの発表） [2]
- **独立監査を受けた最初のプロバイダー:** Modal (時点 2026-12-21) [1]
- **セキュリティ評価による代替手段:** Stripeのベンダーセキュリティ評価（例：Google Vertex、Amazon Bedrock、OpenAI） [1]
- **掲載プロバイダー総数:** 推論プロバイダー105社（うち58社がゼロ保持と表示） (時点 2026-12-21) [5]
- **暗号化推論（:tee）:** OpenRouterからエンクレーブまでの暗号化（クライアントからエンクレーブまでのE2E暗号化ではない） [4]

## 2026年12月の背景とロールアウト

OpenRouterは2026年12月21日、**Verified ZDR**を、カナリアプローブ、プロバイダーのセキュリティ透明性、そして`:tee`暗号化推論エンドポイントとともに発表しました。これは同社の公式ブログ投稿によるものです。[1][2][3][4][5] 独立系の要約サイトexplainx.aiによると、これらの変更は2026年11月22日付のOpenRouterのインシデント通知に続くものでした。通知では、セキュリティ研究者が一部のサードパーティ推論プロバイダーでデータが侵害された、または公表されたデータポリシーを遵守していなかったことを確認したと報告されています。OpenRouterは、調査結果がOpenRouter自体への侵害を示すものではないとし、3社を提供から外し、125エンドポイントをZDR対象から除外したと述べています。[7]

OpenRouterは、検証の詳細、監査の設計、ロールアウトの件数の多くが外部の業界標準ではなく、自社のプログラムに基づくものだと述べています。また、**Verified ZDR**はオプトイン型のプライバシー設定として全プランで無料であるとしています。[1][2] 既存のZDR利用者は、自動的にVerified ZDRに制限されるわけではありません。「Verified ZDR only」をオンにしない限り、Standard ZDRのまま利用します（Standard ZDRはStandardエンドポイントとVerifiedエンドポイントの両方にルーティングします）。[1]

## プロバイダーのティアとVerified ZDRの認定

OpenRouterの発表とexplainx.aiの要約によると、OpenRouterは推論プロバイダーを、2026年12月24日に発効する**4段階のティア**に分類します。[2][7]

| ティア | 説明（OpenRouter / explainx.aiによる） |
| --- | --- |
| Provisional | explainx.aiが報告する既定・初期の分類ティア[7] |
| Safety Retention | 不正利用の監視にのみ使用し、モデルの学習には決して使用しない（explainx.aiの要約）[7] |
| Standard ZDR | 契約上のゼロ保持の約束に加え、自動化されたカナリアプローブとフィンガープリンティング[1][7] |
| Verified ZDR | Standard ZDRの要件に加え、四半期ごとの独立監査またはStripeのベンダーセキュリティ評価のいずれか[1][2] |

OpenRouterは**Verified ZDR**の認定について2つの経路を説明しており、初日に**127モデル**が対象となります。[1] - **四半期ごとの独立監査**：OpenRouterによると、承認された第三者の監査人が、プロバイダーの約束、アーキテクチャ図、保持ポリシー、文書化された例外、エッジゲートウェイから推論エンジンまでのエンドツーエンドのデータフローマッピングを審査します。プロバイダーは監査人に直接報酬を支払い（OpenRouterは手数料を請求しません）、監査報告書の編集されていない全文はOpenRouterに直接提出されます。監査人は24か月分の利益相反の開示を行う必要があります。OpenRouterは、最初に独立監査を受けたプロバイダーとして**Modal**を挙げています。[1][2] - **Stripeのベンダーセキュリティ評価**：独自の推論サービングコードを外部監査に通常公開しない主要クラウドプラットフォームや自社開発ラボ（OpenRouterの挙げた例：Google Vertex、Amazon Bedrock、[OpenAI](https://mimirwiki.com/ja/wiki/openai)）は、Stripeのベンダーセキュリティ評価に合格することで認定を受けられます。[1]

## カナリアプローブとセキュリティ透明性の開示

OpenRouterは、個々のエンドポイントに紐づけた定期的な**カナリアプローブ**を実行すると述べています。これは、新たに発行された使い捨ての罠（権限のない認証情報や一意のリンク・ホスト名など）を通常のトラフィックに埋め込むものです。[2][3] 罠が応答の完了後に作動した場合、エンドポイントに遡る痕跡が残り、ZDR違反、またはZDR対象外エンドポイントでの漏えい・不正利用のいずれかを示すフラグが立ちます。[2][3] 2026年12月21日に公開された2本のOpenRouterの投稿には、公開ZDR件数にわずかな3エンドポイントの差異が見られます。[2][3] - `provider-canary-testing`：「88プロバイダーの1,436エンドポイント。公開ZDRリストの**1,165**件をすべて含む。」[3] - `securing-the-inference-supply-chain`：「88プロバイダーの1,436エンドポイント。公開ZDRリストの**1,162**件をすべて含む。」[2]

OpenRouterはまた、**Provider Security Transparency**（プロバイダーセキュリティの透明性）ビューを公開しました。対象は**105**社の推論プロバイダーで、開示が完了する前に意図的に公開されたものです。[5] - **105社中64社**が少なくとも1つのセキュリティ項目を掲載しています。 - **53社**がSOC 2またはISO 27001の監査を掲載しています。 - **45社**がサブプロセッサーの地域を、**36社**がデータセンターの地域を掲載しています。 - **25社**が最新のペネトレーションテストの実施日を掲載しています。 - ゼロ保持と表示されている**58社**のプロバイダーのうち、**40社**が少なくとも1項目を表示し、**35社**がSOC 2またはISO 27001を掲載しています。[5]

## ハードウェアエンクレーブ型の:teeエンドポイントと適用範囲の制限

OpenRouterは**`:tee`**モデルのスラッグを公開しました。これは、4社のプロバイダー（**NEAR AI**、**Chutes**、**Cohere**、**Tinfoil**）の16モデル（[DeepSeek](https://mimirwiki.com/ja/wiki/deepseek) V4.1 Flash、GLM 5.1/5.3、Kimi K3/K3.1 Pro、Qwen、Gemma 4の派生版を含む）で、認証済みの**信頼された実行環境（TEE）**にリクエストをルーティングするものです。[4]

OpenRouterが文書化している主な技術的境界は以下のとおりです。[4] - **クライアントからエンクレーブまでのエンドツーエンド暗号化ではない**：OpenRouterは、認証済みエンクレーブ向けに封印する前に、リクエストを平文で確認できることを明示しています。暗号化の対象はOpenRouterからプロバイダーのエンクレーブまでの区間であり、ユーザーのデバイスからの区間は含みません。[4] - **フォールバックなし**：`:tee`を使用したリクエストは、TEE非対応のエンドポイントにフォールバックすることはありません。認証済みエンクレーブが利用できない場合は、他所にルーティングせず、エラーで失敗します。[4] - **コンテンツを保存しない**：OpenRouterは、`:tee`リクエストのプロンプトや生成結果のコンテンツを保存しないと述べています。[4]

## 例外、ツール、および未確認の事項

OpenRouterのZDRドキュメントには、適用範囲からの除外に関する重要な項目が2つあります。[6] - **プラグインとサーバーツール**：ZDRの強制は推論ルーティングを対象とするもので、プラグインやサーバーツールは対象外です。ZDRがアカウント設定やガードレールによって強制されている場合、Web SearchおよびWeb Fetchのサーバーツールと、Web Searchプラグインは、Firecrawlバックエンドを拒否します。[6] - **CSAMスクリーニングの通知**：OpenRouterのZDRドキュメントにある2026年10月27日付の計画された更新のバナーは、ZDRトラフィックを含むすべての推論リクエストを、通過中に児童性的虐待素材（CSAM）についてスクリーニングすると述べています。フラグが立ったコンテンツは、人手によるレビュー、報告、法的に義務付けられた保全のために保持される場合があります。ただし、これは一般的な保持やモデルの学習を許可するものではないと明記されています。[6] - **モデルグループごとの強制**：ドキュメントには5つの別個の適用範囲が挙げられています。[Anthropic](https://mimirwiki.com/ja/wiki/anthropic)、[OpenAI](https://mimirwiki.com/ja/wiki/openai)、Google、SpaceXSI、およびその他すべてのモデルです。[6]

2026年12月21日時点で審査した情報源において、すべての監査基準、カナリアの適用範囲の数値、プロバイダーの遵守に関する主張は、OpenRouter自身の開示によるものです。OpenRouterの自社管理を検証する第三者の独立監査報告書や公的評価は、審査した情報源には含まれていませんでした。[1][7] さらに、explainx.aiはOpenRouterのテストと監査に関する投稿の日付を2026年12月17日としていましたが、OpenRouter自身のページには2026年12月21日と表示されています。[2][7]

## よくある質問

### OpenRouter Verified ZDRとは何ですか？

OpenRouter Verified ZDRは、2026年12月21日に発表されたオプトイン型のルーティング階層です。OpenRouterのZDR定義に基づく四半期ごとの独立監査、またはStripeのベンダーセキュリティ評価のいずれかに合格したゼロデータ保持プロバイダーに、APIリクエストを限定します。これに加えてカナリアプローブも実施されます。 [1][2]

### Verified ZDRは既定で有効になっていますか、それとも有料ですか？

OpenRouterによると、Verified ZDRは全プランで無料ですが、オプトイン制です。既存のZDR利用者は、「Verified ZDR only」を有効にするまでStandard ZDRのまま（StandardエンドポイントとVerifiedエンドポイントの両方にルーティング）になります。 [1][2]

### `:tee`はユーザーのデバイスからのエンドツーエンド暗号化を提供しますか？

いいえ。OpenRouterは、プロバイダーの認証済みエンクレーブに封印する前に、リクエストを平文で確認できることを明示しています。暗号化はOpenRouterからエンクレーブまでの区間に適用され、`:tee`リクエストは非TEEプロバイダーにフォールバックしません。 [4]

### ZDRはプラグインやCSAMスクリーニングにも適用されますか？

OpenRouterのドキュメントによると、ZDRは推論ルーティングに適用され、プラグインやサーバーツールには適用されません（例えば、ZDRの強制下ではFirecrawlが拒否されます）。2026年10月27日付の計画された更新の通知では、ZDRトラフィックを含むすべてのリクエストが通過中にCSAMについてスクリーニングされ、法律で義務付けられている場合にはフラグの立ったものが保持されることも述べられています。 [6]

### OpenRouterの検証に関する主張は、第三者によって独立監査されていますか？

2026年12月23日時点で審査した情報源は、OpenRouter自身の発表とドキュメントに依拠しています。OpenRouterの社内プラットフォームの管理やカナリアテストの有効性を検証する、公開された独立監査報告書は、それらの情報源には含まれていませんでした。 [1][7]

## 引用できる文

- OpenRouterは2026年12月21日に、Verified ZDR、カナリアプローブ、プロバイダーセキュリティの透明性、:tee暗号化推論を発表し、初日に127のVerified ZDRモデルを対象としました。 [1][3][4][5]
- Verified ZDRには、四半期ごとの独立監査（最初の例はModal）またはStripeのベンダーセキュリティ評価（例：Google Vertex、Amazon Bedrock、OpenAI）のいずれかが必要です。 [1]
- OpenRouterは、88プロバイダーの1,436エンドポイントにわたるカナリアプローブを報告しており、同日公開された2本の投稿では、公開ZDRエンドポイントを1,165件と1,162件として挙げています。 [2][3]
- :teeエンドポイントは、NEAR AI、Chutes、Cohere、Tinfoilの16モデルで公開されました。クライアントデバイスからではなく、OpenRouterからエンクレーブまでのトラフィックを暗号化し、フォールバックはありません。 [4]
- OpenRouterの透明性開示で追跡されている105の推論プロバイダーのうち、64社が少なくとも1つのセキュリティ項目を掲載し、53社がSOC 2またはISO 27001を掲載しています。ZDRとして表示されている58社のうち、40社が少なくとも1項目を表示し、35社がSOC 2またはISO 27001を掲載しています。 [5]
- OpenRouterのZDRドキュメントは、ZDRが推論ルーティングに適用され、プラグインやツールには適用されないと述べています。また、ZDRトラフィックを含むすべてのリクエストの通過中CSAMスクリーニングに関する、2026年10月27日付の計画された更新の通知も含まれています。 [6]

## 年表

- 2026-10-27: OpenRouterのZDRドキュメントに示された、ZDRトラフィックを含むすべての推論リクエストに対する通過中CSAMスクリーニングの計画された更新に関する通知日。 [6]
- 2026-11-22: OpenRouterは、サードパーティの推論プロバイダーが関わるデータ処理インシデントに関する通知を公開し、3社を提供から外し、125エンドポイントをZDR対象から除外しました（explainx.aiによる）。 [7]
- 2026-12-21: OpenRouterは、Verified ZDR、カナリアプローブ、プロバイダーセキュリティの透明性、:tee暗号化推論を紹介する発表を公開しました。 [1][2][3][4][5]
- 2026-12-24: OpenRouterの4段階のプロバイダーデータポリシーモデルの予定発効日。 [2][7]

## 出典

1. Introducing Verified ZDR on OpenRouter. OpenRouter. 公開 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (閲覧 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. 公開 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (閲覧 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. 公開 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (閲覧 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. 公開 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (閲覧 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. 公開 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (閲覧 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (閲覧 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. 公開 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (閲覧 2026-12-23; tier 2: academic or news)

## このページを引用する

Mimirwiki. "OpenRouter Verified ZDR." 版 55d41e36, 2026-12-23. https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/ja/wiki/openrouter-verified-zdr](https://mimirwiki.com/ja/wiki/openrouter-verified-zdr)
