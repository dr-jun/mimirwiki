---
title: "Shai-Hulud（サプライチェーンワーム）"
subtitle: "npm、GitHub、および開発者の認証情報を標的とする自己増殖型ソフトウェアサプライチェーンワームのファミリー"
canonical_url: https://mimirwiki.com/ja/wiki/shai-hulud
language: ja
page_class: entity
revision_sha256: dc13e727507f1b84ef546a9a057df32dcdb507ecb7de9daa1abd64bed6342c60
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/shai-hulud.md
  txt: https://mimirwiki.com/ja/wiki/shai-hulud.txt
  json: https://mimirwiki.com/ja/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/ja/wiki/shai-hulud.jsonld
translations:
  en: https://mimirwiki.com/wiki/shai-hulud
  ko: https://mimirwiki.com/ko/wiki/shai-hulud
  zh: https://mimirwiki.com/zh/wiki/shai-hulud
  es: https://mimirwiki.com/es/wiki/shai-hulud
  de: https://mimirwiki.com/de/wiki/shai-hulud
  fr: https://mimirwiki.com/fr/wiki/shai-hulud
  pt: https://mimirwiki.com/pt/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  it: https://mimirwiki.com/it/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/ja/wiki/shai-hulud](https://mimirwiki.com/ja/wiki/shai-hulud)

# Shai-Hulud（サプライチェーンワーム）

> Shai-Huludは2025年9月に出現した自己増殖型サプライチェーンワームのファミリーであり、npm、GitHub、およびクラウドの認証情報を窃取して他のパッケージへ自動的に感染を広げる。その後の攻撃波には、Shai-Hulud 2.0、Mini Shai-Hulud（npmおよびPyPI）、2026年8月のChainDropが含まれる。脅威アクターの全体的な特定には至っておらず、防御側はインストールスクリプトの無効化、シークレットのローテーション、および短命なトークンの使用を重視している。

Shai-Huludは、2025年9月に初めて確認された自己増殖型ソフトウェアサプライチェーンワームのファミリーであり、npmパッケージエコシステムおよび開発者のCI/CDパイプラインを標的としている。単発のタイポスクワッティングのみに依存するのではなく、各亜種は感染したマシンやビルドランナーから開発者、リポジトリ、およびクラウドの認証情報を収集し、それらのトークンでアクセス可能な下流パッケージの汚染されたバージョンを自動的に再公開する。2025年後半から2026年8月にかけて、セキュリティ研究者はShai-Hulud 2.0、Mini Shai-Hulud（npmとPyPIの両方に波及）、および2026年8月のChainDropキャンペーンを含む複数の攻撃波を記録した。一連のキャンペーン全体における攻撃者の特定には至っていないが、パロアルトネットワークス（Palo Alto Networks）のUnit 42は、模倣犯の活動が特定を困難にしていると指摘しつつも、2026年5月のMini Shai-Huludの攻撃波をTeamPCPによるものと結論づけた。

**別名:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## 主要な事実

- **最初に確認された攻撃波:** 2025年9月15日（24時間以内に180以上のnpmパッケージ） [2]
- **ChainDrop攻撃波の規模:** 400以上の個別パッケージ（Veracode/Unit 42） / 1,300以上のパッケージバージョン（CSA） (時点 2026-08-06) [1]
- **影響を受けたエコシステム:** npm（すべての攻撃波）、2026年5月のMini Shai-HuludではPyPIも被害 [3]
- **攻撃者の特定状況:** 全体としては未確認。Unit 42は2026年5月の攻撃波をTeamPCPによるものと特定 (時点 2026-07-15) [4]

## ファクトシート

- **分類:** 自己増殖型ソフトウェアサプライチェーンワームのファミリー [1]
- **最初に記録された攻撃波:** 2025年9月15日（npm） [2]
- **命名された攻撃波:** Shai-Hulud、Shai-Hulud 2.0、Shai-Hulud: The Third Coming、Mini Shai-Hulud、ChainDrop [1]
- **標的となったレジストリ:** npm（主標的）、PyPI（2026年5月の攻撃波） [3]
- **実行段階:** パッケージライフサイクルスクリプト（postinstall / preinstall） [2]
- **主な標的:** npmトークン、GitHubトークン、クラウド/CI/CD認証情報、ローカルIDEフック [6]
- **攻撃者の特定:** 全体としては未確認。模倣犯の存在が指摘されている [4]
- **主な報告機関:** シンガポールサイバーセキュリティ庁（CSA Singapore）、AWS Security、Microsoft、Unit 42、Veracode [1]

## Shai-Huludの亜種と記録されたキャンペーンの時系列

セキュリティアドバイザリでは、2025年9月から2026年8月にかけての複数の攻撃波が区別されており、規模の指標（個別パッケージ数と公開バージョン数の違い）や、研究者による後続亜種の分類方法の違いが指摘されている。[1][3][4]

| キャンペーン / 名称 | 報告された期間 | 情報源により報告された規模 | 情報源における分類 |
| --- | --- | --- | --- |
| Shai-Hulud（初期） | 2025年9月15日 | 24時間以内に180以上のnpmパッケージ（AWS） | 最初の自己増殖型ワームの攻撃波（9月8日に発生した18パッケージに影響したChalk/Debugの別個の侵害に続くもの） |
| Shai-Hulud 2.0 | 2025年11月24日〜12月1日 | Zapier、PostHog、Postmanに関連するメンテナーアカウントを含む数百のnpmパッケージ（Microsoft） | `preinstall`での実行とBunベースのペイロードを追加した第2の大規模攻撃波 |
| Shai-Hulud: The Third Coming | 2026年4月22日開始 | Unit 42により言及（概要にパッケージ数の記載なし） | Shai-Huludの名称に言及した2026年4月の別個のキャンペーン |
| Mini Shai-Hulud | 2026年4月29日および5月11日 | 404バージョンにわたる170以上のnpmパッケージと2つのPyPIパッケージ（Microsoft） | npmとPyPIに同時に波及した再発事例としてMicrosoftが追跡 |
| ChainDrop | 2026年8月上旬（8月6日アドバイザリ公開） | 400以上の個別パッケージ（Veracode、Unit 42）、または1,300以上のパッケージバージョン / 月間20億ダウンロード（CSA Singapore）。`keyv`、`cacheable`、`flat-cache`を含む | CSAは「Shai-Huludマルウェアファミリーの亜種」と呼称。Veracodeは「Mini Shai-Huludの亜種」と特定したMicrosoftの見解を引用 |

精査されたアドバイザリにおいて、初期のShai-Hulud攻撃波、Shai-Hulud 2.0、およびChainDropの全体的な攻撃者の特定には至っていない。[1][2][3] パロアルトネットワークスのUnit 42は、2026年5月の2回にわたるMini Shai-Huludの攻撃波を`TeamPCP`によるものと特定したが、模倣犯の活動によりその後の特定がますます困難になっていると警告している。[4]

## Shai-Huludの基本メカニズムと進化

単発のタイポスクワッティングパッケージとは異なり、サプライチェーンワームは標準的なパッケージインストール手順と信頼されたメンテナーの権限を悪用する。[2][5]

- **インストール時の初期トリガー:** 2025年9月初期の感染では`postinstall`フックが悪用されたが、Shai-Hulud 2.0、Mini Shai-Hulud、およびChainDropでは、`preinstall`ライフサイクルスクリプトやオプショナル依存関係へと移行し、テストやレビューが実行される前の通常の依存関係インストール中にコードが自動的に実行されるようになった。[2][3][6]
- **認証情報の収集:** 開発者のワークステーションやCI/CDランナー内で実行されると、各亜種はファイル、クラウドメタデータエンドポイント、または（Unit 42によればChainDropにおいては）稼働中のビルドランナーのメモリをスキャンし、npm公開用トークン、GitHubトークン、クラウド認証情報、Kubernetes/Vaultのシークレット、およびSSH鍵を探索する。[3][5][6]
- **自己増殖と永続化:** 取得された公開用トークンは、正規の下流パッケージをダウンロードし、本来の機能を目立つ形で損なうことなくローダーを注入し、パッチバージョンを更新して再公開するために使用される。[5][6] 後期の亜種はさらに、VS CodeやClaude Codeの設定フックなどのローカル開発ツール内に永続化を確立し、データ持ち出し用のフォールバックGitHubリポジトリを作成し（コミットメタデータで著名な開発者名を騙ったり、Shai-Huludに言及する説明文を含んだりすることがある）、ChainDropではコマンド＆コントロール（C2）インフラストラクチャを動的に特定するためにイーサリアム（Ethereum）のスマートコントラクトへクエリを実行した。[1][3][5][6]

さらにVeracodeは、ChainDropの複数の攻撃波が有効なプロベナンス（来歴証明）またはSLSA署名を備えていたことを指摘し、盗まれたメンテナーの認証情報を通じて公開された侵害リリースを検知する上で、署名の存在のみに依拠できないことを示した。[5]

## Shai-Huludに対する防御策とインシデント対応の推奨事項

シンガポールサイバーセキュリティ庁（CSA Singapore）、AWS Security、Microsoft、パロアルトネットワークスのUnit 42、およびVeracodeのアドバイザリは、特定時点での脆弱性スキャンのみに頼るのではなく、多層的な予防統制と迅速な認証情報の封じ込めに重点を置く点で一致している。[1][2][3][4][5][6]

- **実行制御と依存関係の衛生管理:** 可能な限りインストール時の自動ライフサイクルスクリプトを無効化し（`--ignore-scripts`）、検証済みバージョンまたはコミットSHAに固定された依存関係ロックファイルを強制し、新規公開されたリリースを採用する前にパッケージのクールダウン期間を設け、最新のソフトウェア部品表およびパイプライン部品表（SBOMおよびPBOM）を維持し、リポジトリやCI/CDパイプライン全体で継続的なソフトウェアコンポジション解析（SCA）またはパッケージファイアウォールを実行する。[1][5][6]
- **認証情報の強化:** 長期間有効な公開用トークンやクラウドトークンを廃止して短命なOpenID Connect（OIDC）認証やnpmの信頼済みパブリッシング（Trusted Publishing）へ移行し、CI/CDのIDに最小権限のスコープを適用し、フィッシング耐性のある多要素認証（TOTP単独ではなくWebAuthnなど）とコミット署名の検証を強制する。[2][3][6]
- **被害発生後の封じ込めと復旧:** 影響を受けたパッケージをインストールしたワークステーションやビルドランナーはすべて侵害された可能性があるとみなし、隔離してクリーンなソースから再構築する。アクセス可能なすべてのnpm、GitHub、クラウド、SSH、Kubernetes、およびVaultのシークレットを直ちに失効・ローテーションし、GitHubリポジトリ、Actionsワークフロー、開発ツールのフックに不正な追加やShai-Huludの痕跡を持つリポジトリがないか監査する。[1][2][3][5]
- **外向き通信とランタイムの監視:** CI/CDランナーからの外向きネットワーク通信（エグレス）を制限し、エフェメラル（使い捨て）なビルドエージェントを使用し、エンドポイント、コンテナ、およびランタイムのテレメトリを相関分析して、予期しないスクリプトの起動やシークレットアクセスの異常を検知する。[3][6]

## Shai-Huludに関する報告の限界と未確認の詳細

2026年12月23日時点で、公式アドバイザリ全体を通じて主要な公開事実のいくつかは未確認のままである。[1][4] 第一に、2025年9月の初期Shai-Huludワーム、Shai-Hulud 2.0、または2026年8月のChainDropキャンペーンの背後にいる実行犯を特定する法執行機関の起訴状や複数機関による決定的な帰属判断は存在せず、Unit 42は特に模倣犯の活動が攻撃者の特定を曖昧にしていると指摘している。[1][4] 第二に、影響を受けた世界中の組織における財務的損失の総額は、精査されたアドバイザリでは公に集計されていない。[1][5]

第三に、報告されているパッケージ数は、アドバイザリが個別パッケージ数を数えているか（例えばChainDropについてVeracodeとUnit 42は400以上と報告）、公開された個別バージョン数を数えているか（CSA Singaporeは1,300以上のパッケージバージョンと報告）によって異なっており、精査された情報源ではnpmおよびPyPI全体で悪意のあるパッケージを完全に自動ブロックするための確定的なスケジュールは発表されていない。[1][5][6]

## よくある質問

### ChainDropはShai-Huludファミリーの一部と見なされていますか？

はい、公式アドバイザリの記述においてそのように見なされています。シンガポールサイバーセキュリティ庁（CSA Singapore）はChainDropをShai-Huludマルウェアファミリーの自己増殖型亜種と説明しており、VeracodeはこれをMini Shai-Huludの亜種と特定したMicrosoft Threat Intelligenceの見解を引用しています。 [1][5]

### Shai-HuludやChainDropの背後にいるのは誰ですか？

精査されたアドバイザリにおいて、初期のShai-Hulud攻撃波、Shai-Hulud 2.0、およびChainDropの全体的な攻撃者の特定には至っていません。パロアルトネットワークスのUnit 42は、模倣犯の活動が今後の特定を困難にすると警告しつつ、2026年5月のMini Shai-Huludの攻撃波をTeamPCPによるものと結論づけました。 [1][4]

### プロベナンス（来歴証明）やSLSA署名は、パッケージがChainDropから安全であることを保証しますか？

いいえ。Veracodeの報告によると、悪意のある更新を公開するために正規のメンテナーの認証情報が使用されたため、ChainDropの複数の攻撃波において有効なプロベナンス/SLSA署名が付与されていました。 [5]

### セキュリティ機関が推奨する最優先の防御策は何ですか？

主な推奨事項には、インストール時のライフサイクルスクリプトの無効化（`--ignore-scripts`）、依存関係のバージョン固定とパッケージクールダウン期間の活用、WebAuthnによる二要素認証を伴う短命なOIDCやnpmの信頼済みパブリッシング（Trusted Publishing）への切り替え、侵害されたCI/CDランナーの隔離と再構築、およびアクセス可能なすべてのトークンとクラウドシークレットの即時ローテーションが含まれます。 [1][2][3][6]

## 引用できる文

- AWS Securityによると、初期のShai-Hulud npmワームは2025年9月15日に出現し、24時間以内に180以上のnpmパッケージを侵害した。 [2]
- Microsoftは、Shai-Hulud 2.0（2025年11月24日〜12月1日）および、404の悪意あるバージョンにわたり170以上のnpmパッケージと2つのPyPIパッケージに波及した2026年5月11日のMini Shai-Huludの再発を記録した。 [3]
- シンガポールサイバーセキュリティ庁（CSA Singapore）は、ChainDrop（2026年8月）を月間合計20億ダウンロードに上る1,300以上のnpmパッケージバージョンに影響を与えたShai-Huludファミリーの亜種として分類しており、VeracodeとUnit 42は400以上の個別パッケージが影響を受けたと報告している。 [1][5][6]
- Shai-HuludおよびChainDropの全体的な作成者は未確認であるが、Unit 42は模倣犯の活動を指摘しつつ、2026年5月のMini Shai-Huludの攻撃波をTeamPCPによるものと特定した。 [4]
- Veracodeは、ChainDropの複数の攻撃波が有効なプロベナンス/SLSA署名を備えていたため、署名検証だけでは侵害を防げなかったと報告した。 [5]
- 防御側は、ライフサイクルスクリプトの無効化（`--ignore-scripts`）、漏洩した認証情報のローテーション、WebAuthn二要素認証を伴う短命なOIDCおよび信頼済みパブリッシングの導入、ならびにエフェメラルなCI/CDランナーとSBOM/PBOM追跡の徹底を推奨している。 [1][2][3][6]

## 年表

- 2025-09-08: Chalk/Debugのnpmメンテナーに対する別個の侵害により18パッケージが影響を受ける（Shai-Huludの1週間前）。 [2]
- 2025-09-15: 初期の自己増殖型npmワームであるShai-Huludが、24時間以内に180以上のパッケージを侵害する。 [2]
- 2025-11-24: Shai-Hulud 2.0がpreinstallフックとBunベースのペイロードの使用を開始する（2025年12月1日まで観測）。 [3]
- 2026-04-22: Unit 42が「Shai-Hulud: The Third Coming」という文字列を使用するキャンペーンを観測し、続いて4月29日にMini Shai-Huludが確認される。 [4]
- 2026-05-11: Microsoftが、npmとPyPIの両方に波及したMini Shai-Huludの再発（404の悪意あるバージョン）を記録する。 [3]
- 2026-08-06: シンガポールサイバーセキュリティ庁（CSA Singapore）が、keyvおよび関連するnpmパッケージに影響を与えるChainDrop亜種に関するアドバイザリ「AD-2026-009」を発行する。 [1]

## 出典

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). 公開 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (閲覧 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. 公開 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (閲覧 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. 公開 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (閲覧 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. 公開 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (閲覧 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. 公開 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (閲覧 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. 公開 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (閲覧 2026-12-23; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Shai-Hulud（サプライチェーンワーム）." 版 dc13e727, 2026-12-23. https://mimirwiki.com/ja/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/ja/wiki/shai-hulud](https://mimirwiki.com/ja/wiki/shai-hulud)
