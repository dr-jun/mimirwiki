---
title: "Amazon Shopping MCP"
subtitle: "Instinctの発見機能をAlexa for Shoppingの決済に接続する、エージェント間コマースプロトコル"
canonical_url: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
language: ja
page_class: entity
revision_sha256: 9d2c7a2882800efc226431aefe5465a5416c630195be59a42471d948725fcd5e
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/ja/wiki/amazon-shopping-mcp](https://mimirwiki.com/ja/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> 米国のInstinctユーザー全員がiMessageとRCS経由で利用でき、Amazonアカウントの連携は不要です。Instinctの個人的な文脈と、数億点規模のAmazonの商品カタログを組み合わせます。ただし、Instinctでは購入を完了できません。ユーザーは引き継ぎリンクからAmazonのウェブサイトまたはアプリのAlexa for Shoppingに移動し、詳細を確認して決済します。TechCrunchは、2026年9月にAmazonがMetaのMuseエージェントを遮断したことと対照的だと指摘しています。

Amazonのショッピング向けModel Context Protocol（MCP）は、2026年12月21日に導入されたエージェント間コマース連携です。外部のAIアシスタント（当初はInstinct）が、Alexa for Shoppingから個別化された商品推薦を取得できる一方、アカウントへのサインインと決済はAmazon内で行われます。

**別名:** Amazon Shopping Model Context Protocol, Amazon Instinct提携, Alexa for Shopping MCP

## 主要な事実

- **提供開始日:** 2026年12月21日（米国のみ） [1]
- **最初のパートナー:** Instinct（iMessageおよびRCS） [1]
- **基盤プロトコル:** Shopping MCP（Model Context Protocol） [1]
- **アカウント要否:** 発見機能は不要、決済には必要 [1]
- **決済担当:** Alexa for Shopping（Amazonアプリ／ウェブ） [2]

## ファクトシート

- **連携名:** Amazon Shopping MCP [1]
- **運営者:** Amazon（AI Commerce） [1]
- **最初の外部エージェント:** Instinct（創業者: Noah Shinn） [1]
- **提供開始日:** 2026年12月21日 [1]
- **チャネル:** iMessageおよびRCS（米国ユーザー） [1]
- **カタログ規模:** 数億点の商品 [1]
- **引き継ぎ先:** Alexa for Shopping（アプリ／ウェブ） [2]
- **基盤規格:** Model Context Protocol（MCP） [6]

## Amazon Shopping MCPの概要とInstinctとの提携

2026年12月21日、**Amazon**は個人向けAIアシスタント**Instinct**（創業者**Noah Shinn**）との提携を発表しました。これは、**Amazonのショッピング向けModel Context Protocol（MCP）**を通じて外部AIエージェントをAmazonのストアに接続する、同社として初めて公表された契約です。[1][2][3] **MCP**は、AIモデルを外部のツールやデータソースに接続するために設計されたオープン規格です（`modelcontextprotocol`の下で管理され、`2025-11-25`などの仕様改訂があります）。[6][7][8]

AmazonでAIコマース担当バイスプレジデントを務めるEd Banti氏によると、この連携により**米国のInstinctユーザー**は**iMessage**と**RCS**上で、数億点に及ぶAmazonのカタログから**Alexa for Shopping**による個別化された推薦を受けられます。[1][5]

## Amazon Shopping MCPの利用フローと引き継ぎモデル

この連携では、**商品の発見**と**決済**が分けられています:[1][2]

| 段階 | プラットフォーム | アカウントは必要か |
| --- | --- | --- |
| 発見と絞り込み | Instinct（iMessage / RCS） | 設定もAmazonへのログインも不要 |
| 詳細調査とカート | Alexa for Shopping（Amazonアプリ／ウェブ） | 購入時まで任意 |
| 最終決済 | Amazonアプリ／ウェブ | 必要（Amazonアカウントでのログイン） |

マラソン用ランニングシューズやアップルパイの材料などを例に、郵便番号に応じて一致する商品を示す形で説明しています。Amazonは、Instinctが会話をまたいで利用者の希望を記憶し、選択肢を絞り込み、Amazonの公式ウェブサイトまたはアプリでAlexa for Shoppingに続けるための**引き継ぎリンク**を渡すと説明しています。ユーザーは、そこで関連商品や価格を確認し、安全に決済を完了できます。[1][3]

## Amazon Shopping MCPの戦略的背景

TechCrunchとThe Next Webは、Instinctモデルを、Amazonが決済の管理権や取引手数料を譲ることなく、**自社の条件で**エージェント型コマースに参加するためのリード獲得の仕組みだと位置づけています。[2][3] TechCrunchは、Metaが自社のMuseエージェントによって成立する取引の一定割合を取得できる可能性を示したことを受け、Amazonが2026年9月にMetaのショッピングエージェント**Muse**を同社のEコマースプラットフォームから遮断したと指摘しています。[2][3]

AmazonとInstinctの間の商業条件は**公表されていません**。[2]

## Amazon Shopping MCPの未確認事項

2026年12月22日時点で、確認した情報源には、Instinctとの契約の**財務条件や収益分配**、Amazon独自のShopping MCPエンドポイントの**技術的なAPIおよびスキーマ仕様**、米国以外での**展開時期**、ならびに他の外部AIエージェントを受け入れる**時期の見通し**は記載されていません。[1][2]

## よくある質問

### Amazon Shopping MCPとは何ですか？

Model Context Protocol（MCP）の概念を基盤とするAmazonのエージェント間コマース連携です。Instinctのような外部AIアシスタントが、Alexa for Shoppingに対してAmazonの個別化された商品推薦を要求できるようにします。 [1][3]

### ユーザーはInstinct内で直接購入できますか？

いいえ。Instinctは発見と推薦を担当し、その後にAmazonのアプリまたはウェブサイトでAlexa for Shoppingに進むためのリンクを提供します。決済はそこで完了します。 [1][2]

### InstinctユーザーはAmazonアカウントを連携する必要がありますか？

iMessageまたはRCS上でInstinct内のAmazonの推薦を探すだけなら、アカウントや設定は不要です。ただし、決済を完了するにはAmazonアカウントへのログインが必要です。 [1][2]

### MetaのMuseに対するAmazonの姿勢とはどう違いますか？

TechCrunchは、エージェントが取引の一部を取得することへの懸念から、Amazonが2026年9月にMetaのMuseを遮断したと報じています。一方、Instinctはショッピングをする人をAmazonのアプリまたはサイトに戻し、そこで決済させます。 [2][3]

### AmazonとInstinctの連携はどこで利用できますか？

2026年12月21日の提供開始時点では、iMessageとRCS上で、米国のInstinctユーザー全員が利用できます。 [1][5]

## 引用できる文

- 2026年12月21日、AmazonはエージェントによるEコマースの推薦に向けて、Amazonのショッピング向けModel Context Protocol（MCP）を通じてInstinctと提携しました。 [1][3]
- この機能は、米国のInstinctユーザー全員がiMessageとRCSで利用でき、商品の発見にAmazonアカウントの連携は不要です。 [1][5]
- Instinctでは購入を完了できません。ユーザーは引き継ぎリンクからAmazonのアプリまたはウェブサイトのAlexa for Shoppingに移動して決済します。 [1][2]
- AmazonとInstinctの提携の商業条件は公表されていません。 [2]
- Amazonは2026年9月に、Metaのショッピングエージェント「Muse」を自社のEコマースプラットフォームから遮断しました。 [2][3]

## 年表

- 2026-09: AmazonがMetaのショッピングエージェント「Muse」を自社のEコマースプラットフォームから遮断する。 [2]
- 2026-12-21: AmazonとInstinctが、Shopping MCPとAlexa for Shoppingを基盤とする米国向けのiMessage/RCS商品推薦を開始する。 [1][2]

## 出典

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. 公開 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (閲覧 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. 公開 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (閲覧 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). 公開 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (閲覧 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (閲覧 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). 公開 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (閲覧 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (閲覧 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (閲覧 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (閲覧 2026-12-22; tier 3: official site)

## このページを引用する

Mimirwiki. "Amazon Shopping MCP." 版 9d2c7a28, 2026-12-22. https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/ja/wiki/amazon-shopping-mcp](https://mimirwiki.com/ja/wiki/amazon-shopping-mcp)
