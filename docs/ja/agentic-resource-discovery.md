---
title: "エージェンティック・リソース・ディスカバリー (ARD)"
subtitle: "AIクライアントが実行前に外部ツール、スキル、MCPサーバー、エージェントを探索できるようにする公開型の分散ディスカバリー仕様"
canonical_url: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
language: ja
page_class: concept
revision_sha256: 0adf46cb0484a1f2111dff876dd62503bda5238d125f0bdee6d1c263f3aa2031
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/ja/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/ja/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/ja/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/ja/wiki/agentic-resource-discovery](https://mimirwiki.com/ja/wiki/agentic-resource-discovery)

# エージェンティック・リソース・ディスカバリー (ARD)

> 2026年8月26日に提案書v0.91(GoogleおよびHugging FaceのコントリビューターとR.V. Guhaが執筆)として公開されたARDは、/.well-known/ard.jsonマニフェストとPOST /searchクエリを通じてAI Catalog(/.well-known/ai-catalog.json)と連携します。2026年12月14日、Google Developers BlogはSAP Agent Gateway、AWS、MicrosoftおよびGitHub、Cisco、Snowflake、Hugging Face、Googleにわたるエコシステムの連携と、MIT Media LabおよびCisco Outshiftとの暗号学的信頼に関する共同研究を紹介しました。

エージェンティック・リソース・ディスカバリー (ARD) は、AIクライアントが外部のエージェント、MCPサーバー、スキル、プラグイン、APIなどを呼び出す前に、分散ディスカバリーサービスへ問い合わせて機能を検索できるようにする公開仕様です。ARDは実行前段階のみを扱い、機械可読なAI Catalogの目録上に構築されています。

**別名:** ARD, Agentic Resource Discovery, Agent Resource Discovery

## 主要な事実

- **仕様バージョン:** v0.91 提案書 (2026年8月26日) (時点 2026-12-15) [3]
- **Well-Knownマニフェスト:** /.well-known/ard.json および /.well-known/ai-catalog.json [1]
- **索引付け対象リソース種別:** エージェントプラグイン、スキル、MCPサーバー、A2Aエージェント [1]
- **IETFドラフト状況:** 個人提出Internet-Draft (2026年10月30日、RFCではない) (時点 2026-12-15) [6]
- **エコシステム連携:** SAP、AWS、Microsoft/GitHub、Cisco、Snowflake、HF、Google (時点 2026-12-15) [1]

## ファクトシート

- **仕様名称:** エージェンティック・リソース・ディスカバリー (ARD) [2]
- **略称:** ARD [2]
- **提案バージョン:** v0.91 (2026年8月26日付) [3]
- **v0.91 執筆者:** Junjie Bu (Google)、R.V. Guha、Shaun Smith (HF) [3]
- **補完レイヤー:** AI Catalog (ai-catalog.io) [4]
- **記述形式:** JSON-LDノードおよび名前空間 [3]
- **IETF提出文書:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **適用範囲の境界:** 呼び出し前の探索専用 (実行ランタイムではない) [2]

## エージェンティック・リソース・ディスカバリーの目的とAI Catalogとの関係

エージェンティック・リソース・ディスカバリー (ARD) は、AIクライアントが何かを実行する前に、特定のタスクに対してどのような外部機能が利用可能かをディスカバリーサービス('finder')へ問い合わせる方法を定義します。[2][3] ARDは明確に実行ランタイムではなく、MCP、A2A、Agent Skillsなどのプロトコルを置き換えるものではありません。クライアントが一致するエントリを見つけると、そのリソース自身のネイティブプロトコルとアクセス制御を用いて呼び出します。[1][2]

ARDは補完関係にあるAI Catalog仕様の上で動作します。パブリッシャーが`/.well-known/ai-catalog.json`で機械可読なリソース目録を公開する一方、ARDはJSON-LD記述を用いた検索対応マニフェスト(`/.well-known/ard.json`)、実行時`POST /search`クエリ、および複数の独立したfinder間での分散リファラルを定義します。[1][3][4][5]

## エージェンティック・リソース・ディスカバリーが索引付けするリソース種別

Google Developers Blogの2026年12月14日の概要によると、AI CatalogおよびARDのfinderは現在4つの主要リソースカテゴリを索引付けしており、クライアントがワークフローに必要なツールやエージェントのみを段階的に読み込めるようにしています。[1]

| リソース種別 | パッケージング / 記述子 | ARDによる解決方法 | 出典 |
| --- | --- | --- | --- |
| エージェントプラグイン | `plugin.json`マニフェスト (任意の`skills/`および`mcp.json`を含む) | 読み込み前のバンドル探索向けに索引付け | [1] |
| エージェントスキル | `SKILL.md`の指示および複数ファイルバンドル | 段階的開示のため`representativeQueries`により順位付け | [1] |
| MCPクライアントとサーバー | MCP Server Card | `POST /search`によりリモートトランスポートエンドポイントとプロトコルバージョンを解決 | [1] |
| A2Aエージェント | Agent Card、`urn:air:<publisher>:...`、署名付き信頼マニフェスト | ピアエージェントの機能を検証可能なパブリッシャーIDに紐付け | [1] |

## エージェンティック・リソース・ディスカバリーのエコシステム連携とIETFドラフト状況

2026年12月14日、Google Developers BlogはSAP(一般提供されたSAP Agent GatewayにAI CatalogとARDを統合)、AWS、MicrosoftおよびGitHub、Cisco、Snowflake、Hugging Face、Googleを含むオープンなエージェントディスカバリーをめぐるエコシステム連携と、ARDワーキンググループが公開した参照実装について報告しました。[1][7] 同記事はまた、MIT Media Lab (Project NANDA)、Cisco Outshift (AGNTCY)、Googleによる、エンタープライズカタログと独立開発者を暗号学的信頼で結ぶ共同研究も紹介しています。[1]

並行して、個人のIETF Internet-Draftである`draft-jimenez-dawn-ard-initial-contact-00`(Jaime Jimenez、Junjie Bu、Jari Arkko著、2026年10月30日最終更新)がARDの初期接続メカニズムを文書化しています。[6] IETF Datatrackerは、これがRFCストリームの指定、IETFの承認、IETF標準化プロセス上の正式な位置付けを持たない個人提出文書であると注記しています。[6]

## エージェンティック・リソース・ディスカバリーの標準化と導入上の制約

2026年12月15日時点で、ARD v0.91は仕様提案の段階にとどまり、関連するIETF文書もワーキンググループ採択標準や確定したRFCではなく個人のInternet-Draftです。[3][6]

ベンダー間の実際の相互運用性、AWS、Microsoft/GitHub、Cisco、Snowflakeなど言及された各プラットフォームにおける本番導入率、および各ベンダー実装がサポートする正確な機能範囲については、ベンダーごとの独立した検証が必要です。[1][7]

## よくある質問

### エージェンティック・リソース・ディスカバリー (ARD) はMCPやA2Aを置き換えるものですか?

いいえ。ARDはAIクライアントが外部リソースを見つけるため、呼び出しの直前段階のみを担当します。発見された後、MCPサーバー、A2Aエージェント、スキル、またはAPIは、それぞれ固有のプロトコルとアクセス制御を通じて呼び出されます。 [1][2]

### ARDとAI Catalogはどのように連携して動作しますか?

AI Catalogはパブリッシャーが/.well-known/ai-catalog.jsonでリソースを一覧公開する方法を定義し、ARDはその上に構築されて/.well-known/ard.jsonマニフェスト、POST /searchの実行時クエリ、およびfinder間の分散リファラルを提供します。 [1][4][5]

### ARDは公式のIETF RFC標準ですか?

いいえ。2026年12月15日時点で、draft-jimenez-dawn-ard-initial-contact-00(2026年10月30日更新)はRFCストリームや公式なIETF承認を持たない個人のInternet-Draftであり、ARD仕様v0.91も提案段階です。 [3][6]

### 2026年12月にARDへの連携が挙げられたプラットフォームはどれですか?

2026年12月14日のGoogle Developers Blogでは、SAP Agent Gateway(一般提供)、AWS、MicrosoftおよびGitHub、Cisco、Snowflake、Hugging Face、Google、ならびにMIT Media LabおよびCisco Outshiftとの共同研究が挙げられました。 [1]

## 引用できる文

- エージェンティック・リソース・ディスカバリー (ARD) は、AIクライアントが外部のツール、スキル、MCPサーバー、エージェントを探索できるようJSON-LDを用いる公開型の呼び出し前ディスカバリー仕様(提案書v0.91、2026年8月26日)である。 [2][3]
- ARDは/.well-known/ard.jsonマニフェスト、POST /searchクエリ、および独立したfinder間の分散リファラルを定義することでAI Catalog(/.well-known/ai-catalog.json)の上に構築される。 [1][4][5]
- 2026年12月14日、Google Developers BlogはSAP Agent Gateway(一般提供)、AWS、MicrosoftおよびGitHub、Cisco、Snowflake、Hugging Face、Googleを含むオープンなエージェントディスカバリーをめぐる連携を報告した。 [1]
- MIT Media Lab (Project NANDA)、Cisco Outshift (AGNTCY)、Googleによる共同研究は、エンタープライズカタログと独立開発者を暗号学的信頼で結ぶ手法を探究している。 [1]
- IETFのdraft-jimenez-dawn-ard-initial-contact-00(2026年10月30日更新)は、IETFの公式承認やRFCステータスを持たない個人のInternet-Draftである。 [6]

## 年表

- 2026-08-26: JSON-LDおよび名前空間による分散ディスカバリー記述レイヤーを再定義したARD仕様提案書v0.91が公開される。 [3]
- 2026-10-30: ARDの初期接続に関する個人提出IETF Internet-Draftであるdraft-jimenez-dawn-ard-initial-contact-00がIETF Datatracker上で更新される。 [6]
- 2026-12-14: Google Developers BlogがSAP Agent GatewayへのARDおよびAI Catalog統合、幅広いプラットフォーム連携、MIT Media LabとCisco Outshiftとの信頼に関する共同研究を詳述する。 [1]

## 出典

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. 公開 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (閲覧 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (閲覧 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. 公開 2026-08-26. https://agenticresourcediscovery.org/spec/ (閲覧 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (閲覧 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (閲覧 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. 公開 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (閲覧 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (閲覧 2026-12-15; tier 3: official site)

## このページを引用する

Mimirwiki. "エージェンティック・リソース・ディスカバリー (ARD)." 版 0adf46cb, 2026-12-15. https://mimirwiki.com/ja/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/ja/wiki/agentic-resource-discovery](https://mimirwiki.com/ja/wiki/agentic-resource-discovery)
