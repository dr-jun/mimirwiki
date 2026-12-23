---
title: "Google Antigravity"
subtitle: "デスクトップアプリ、Web、モバイル、CLI、およびクラウド上のRemote Agentsを備えたGoogleのエージェンティックなソフトウェア開発プラットフォーム"
canonical_url: https://mimirwiki.com/ja/wiki/google-antigravity
language: ja
page_class: entity
revision_sha256: 179aedf0350749bca6e23967995ad3b63998238a1fed9b0b445d23eb46d55172
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
alternates:
  md: https://mimirwiki.com/ja/wiki/google-antigravity.md
  txt: https://mimirwiki.com/ja/wiki/google-antigravity.txt
  json: https://mimirwiki.com/ja/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/ja/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/ja/wiki/google-antigravity](https://mimirwiki.com/ja/wiki/google-antigravity)

# Google Antigravity

> 2025年11月20日に発表されたGoogle Antigravityは、エージェントファーストのデスクトップアプリ、エディタ、モバイルアプリ、CLI、およびブラウザを統合したプラットフォームである。2026年12月、Googleはv2.42.0をリリースし（12月17日）、Gemini Heliumの統合を発表（12月18日）、さらにCLIサンドボックス要件とともに、個人向けAutoモードにおいてGoogle DeepMindのステートフルなニューロシンボリック型Security Oversight Agentの展開を開始した（ブログ公開12月21日、技術レポート日付12月16日）。

Google Antigravityは、デスクトップアプリ、Webインターフェース、モバイルアプリ、CLI（agy）、および内蔵ブラウザを通じて、開発者が自律型AIエージェントにコーディングタスクを委任できるGoogleのエージェンティックなソフトウェア開発プラットフォームである。2026年12月時点で、個人向けプラン全体にクラウドホスト型のRemote Agentsを提供し、Gemini Heliumを統合しているほか、個人向けAutoモードにおいてGoogle DeepMindの実行時監視機能であるSecurity Oversight Agentの段階的な展開を進めている。

**別名:** Antigravityアプリ (Antigravity App), Antigravity Remote Agents, Antigravity CLI Autoモード (Antigravity CLI Auto mode), Google DeepMind Security Oversight Agent, グーグル・アンチグラビティ

## 主要な事実

- **開発元:** Google [7]
- **初回発表日:** 2025-11-20 [7]
- **確認済み変更履歴:** v2.42.0（2026-12-17）。ページのナビゲーションにはv2.43.0を記載 (時点 2026-12-23) [3]
- **Remote Agentsの利用範囲:** すべての個人向けプラン（Free、Plus、Pro、Ultra） [8]
- **Security Oversight Agent:** 個人向けAutoモードで段階的に展開（ブログ：2026年12月21日、PDF：2026年12月16日） (時点 2026-12-23) [13]
- **CLI Autoモードの最小要件:** macOS/Linux v1.3.5以上、Windows v1.4.4以上（個人アカウントおよびサンドボックス必須） (時点 2026-12-23) [15]

## ファクトシート

- **プラットフォーム名:** Google Antigravity [1]
- **開発元:** Google [7]
- **初回リリース:** 2025年11月20日 [7]
- **確認済み変更履歴バージョン:** v2.42.0（2026年12月17日） [3]
- **Remote Agents（個人向け）:** Free、Google AI Plus、Pro、Ultra [8]
- **ローカルクライアント最小バージョン:** App 2.40.0以上 / CLI 1.5.28以上（Web：要件なし） [8]
- **CLI Autoモード要件:** 個人アカウント、OSサンドボックス、macOS/Linux v1.3.5以上、Windows v1.4.4以上 (時点 2026-12-23) [15]
- **スケジュール自動化:** Pro、Ultra、Gemini Team、Workspace PAYG [8]
- **実行時セキュリティ層:** Security Oversight Agent（個人向けAutoモードで初期展開） (時点 2026-12-23) [13]
- **関連ツール:** Google Antigravity CLI (agy) [2]

## Google Antigravityの対象範囲とRemote Agents・Remote Controlの違い

2025年11月20日に発表された**Google Antigravity**は、デスクトップアプリ、Web UI、モバイルアプリ（2026年12月23日時点でReleasesページにAndroidおよびiOSが記載）、エディタワークフロー、統合ブラウザ、および専用CLIである[Google Antigravity CLI](https://mimirwiki.com/ja/wiki/google-antigravity-cli)（`agy`）を網羅するGoogleのエージェンティックなソフトウェア開発プラットフォームである。[1][2][5][7][16]

Googleは2種類のリモートワークフローを区別している。**Remote Control**（2026年8月21日ブログ発表）は任意のブラウザからローカルのデスクトップまたはCLIセッションを操作する機能であるのに対し、**Remote Agents**はGoogleが管理する隔離されたクラウド環境内でエージェントセッションとツールを実行するため、ノートPCがスリープ状態になったりブラウザを閉じたりしてもタスクの実行が継続される。[8][11]

## Google Antigravity Remote Agentsの提供状況とプラン階層（2026年12月時点）

Antigravityの公式ドキュメントでは、個人アカウントおよび組織アカウントにおける**Remote Agents**の提供状況が以下のように定められている。[8][9]

| プラン / アカウント種別 | Remote Agents | クラウドスケジュール自動化 | 主な制限 / モデル |
| --- | --- | --- | --- |
| 個人向け Free および Google AI Plus | 利用可能 | 対象外 | 週次更新クォータ、[Gemini Helium](https://mimirwiki.com/ja/wiki/gemini-helium)およびHydrogen [8][9] |
| 個人向け Google AI Pro および Ultra | 利用可能 | 対象 | 拡張された5時間・週次クォータ、フロンティアGeminiモデルおよびパートナーモデル [8][9] |
| 対象の Gemini Team / Workspace PAYG | 管理者オプトイン（`Hosted remote agents`） | 対象 | Gemini管理コンソールでデフォルト無効。単体トライアルおよびEnterpriseは対象外 [8][12] |

ローカルクライアントからの接続には、**Antigravity App 2.40.0以上**または**Antigravity CLI 1.5.28以上**が必要となる（Web版には最小バージョンの制限はない）。[8]

## Google Antigravity v2.42.0のリリースとGemini Heliumの統合

**2026年12月17日**、Antigravityの変更履歴にて**v2.42.0**が公開された。このバージョンでは、設定画面が「Preferences」「Agent」「System」に再編成されたほか、内蔵ブラウザのピッカーからコンテキストを追加する**Add to Chat**機能、画像のトラックパッドピンチズーム、チャット内のインタラクティブな自動化カード、Marketplaceにおける16種類の新しいパートナープラグインが追加され、あわせてブラウザの安全性強化とエンタープライズポリシーの堅牢化（17件の改善と21件の修正）が実施された。[3] 2026年12月23日時点で、変更履歴のナビゲーションメニューには`v2.43.0`も記載されているが、取得されたページテキスト内に静的なリリースノート本文は含まれていなかった。[3]

**2026年12月18日**、Googleはブログ記事『*Gemini Helium in Google Antigravity*』を公開し、FreeおよびGoogle AI Plusユーザー向けのPlansページにおける[Gemini Helium](https://mimirwiki.com/ja/wiki/gemini-helium)とHydrogenの提供開始を反映した。[9][10] これとは別に、2026年12月14日時点の観測では、Ruby on Railsの公式AIベンチマーク（`rubyonrails.org/ai`）において、Gemini 4 NeonとAntigravityの組み合わせが平均スコア69.6%を記録している。[6]

## Google DeepMind Security Oversight Agentと評価ベースライン（2026年12月）

**2026年12月21日**、Google DeepMindはPushmeet KohliとRaluca Ada Popaの共著による概要ブログ記事を、**2026年12月16日**付の技術ホワイトペーパーPDFとともに公開し、自律型コーディングエージェントのツール呼び出し境界に配置されるステートフルなニューロシンボリック型実行時モニターである**Security Oversight Agent**を発表した。[13][14][18] 決定論的なコードルールとライブ環境チェック（Safe Browsing、`deps.dev`、Open Source Insights、シェルAST解析、保護対象パスのブロックを含む）が定型的なアクションを処理し、解決できない意味論的ケースや不透明なスクリプトのケースのみが、対象を絞ったLLMチェックへと選択的にエスカレーションされる。[13][14][18] セッションスコープのセキュリティ状態ストアが、長時間セッションやコンテキスト圧縮をまたいでデータフローと汚染（taint）の系譜、ホストの変更、ユーザーの意図、および過去の拒否履歴を追跡し、安全な作業の継続、検出された脅威のブロック、または高リスクなアクションに対するユーザー承認の要求を行う。[13][14][18] Googleは、**Google AntigravityのAutoモード**（コマンド実行およびWebリンクへのアクセスから開始）とGeminiアプリのコード実行機能において、個人ユーザー向けの初期公開ロールアウトを開始したと述べている。[13][18]

外部の人手によるレッドチーミング競技会である**Gray Swan IPI Black**（Gemini 3.8 Flash対象、3つのウェーブにわたり計223,738回の試行を実施。Wave 2およびWave 3はライブのAntigravity CLIハーネス上で実行）に関しては、ブログの要約と一次資料である技術レポートPDFの間で2つの比較ベースラインが異なっている。[13][14] - **Google DeepMindのブログ記事（2026年12月21日）**：既存の安全対策とSecurity Oversight Agentを組み合わせることで、プロンプトインジェクション攻撃の成功率が「既存の安全対策単独の場合と比較してほぼ3分の1に減少（nearly 3x reduction）」したと記載している。[13] - **技術レポートPDF（2026年12月16日、Table 6.4）**：Gemini 3.8 Flashにおける3ウェーブの非加重平均攻撃成功率（ASR）が、**1.287%**（実行時防御なし）および**0.999%**（既存の防御単独）から、**0.445%**（既存の防御＋Security Oversight Agent）に低下したと報告している。これは**実行時防御なしと比較して2.9分の1への低減**（Wave 1：0.407%から0.045%へ9.0分の1、Wave 2：1.290%から0.717%へ1.8分の1、Wave 3：2.164%から0.574%へ3.8分の1）であり、**既存の防御単独と比較すると2.2分の1への低減**に相当する。[14]

| 評価 / 指標（PDF、2026年12月16日） | ベースライン | Security Oversight Agent適用時 | 備考 |
| --- | --- | --- | --- |
| Google社内のライブコーディングトラフィック（7日間、3,000万回超のツール呼び出し） | 該当なし | 65.5%をLLMなしで処理、1.43%をフラグ付け | レイテンシ中央値1 ms未満・平均1.20秒、呼び出しあたり平均推論コスト0.0014ドル [14][18] |
| 良性のオフラインリプレイ（シミュレーション可能な呼び出し） | 該当なし | 98.8%を承認 | 通常のコーディング実用性の低下は報告されず [14][18] |
| 10回試行の適応型プロンプトインジェクション（99タスク） | 18.2% ASR | 10.2% ASR | 適応的最適化（Adaptive optimization） [14][18] |
| Gray Swan IPI Black、Gemini 3.8 Flash（3ウェーブ平均） | 1.287%（なし） / 0.999%（既存のみ） | 0.445% ASR | 防御なし比2.9分の1、既存のみ比2.2分の1 [14] |
| Gray Swan IPI Black、Gemini 4 Argon（161,683回試行） | ほぼゼロ | 全体で0.061% ASR | 設定間の差異はサンプリングノイズの範囲内 [14] |
| MonitoringBenchのファイアウォール回避トラジェクトリ | 該当なし | 99.8%（423/424）を阻止 | PDFの主要な結論（key takeaways）にて報告 [14] |

さらに、Gray Swanの公開アリーナページ（2026年10月15日から11月12日まで開催、10モデル対象）では**31シナリオ**と報告されているのに対し、DeepMindのPDFでは3ウェーブ全体で**32シナリオ**と記載されており、この1シナリオの差異については両資料内で説明されていない。[14][17]

## Google Antigravity CLI Autoモードの要件と制限事項

Antigravity CLIの実行モードに関するドキュメント（`antigravity.google/docs/cli/modes/`）によると、**autoモード（auto mode）**はワークスペース内のファイル編集を自動承認し、ワークスペース外の読み取りを確認なしで実行し（`v1.5.14+`）、他のバージョン管理されたリポジトリ内での安全なワークスペース外編集や安全なパスへの非置換型の追記を承認する。また、デフォルトでターミナルコマンドをサンドボックス内で実行し、サンドボックス外のコマンドについては評価を行うことで、安全かつ可逆的なコマンドは確認なしで実行し、不可逆的な操作に対してのみ確認を要求する。[15]

Autoモードの利用には、**macOSおよびLinuxではAntigravity CLI v1.3.5以上**、**Windowsではv1.4.4以上**、有効な**ターミナルサンドボックス**、および**個人のGoogleアカウント**が必要である。[15] EnterpriseアカウントはAutoモードの対象外となっている。ユーザーはセッション中に`Shift + Tab`を押すことでモードを順番に切り替えることができる（`default > accept-edits > auto > plan > default`の順。Autoモードが利用できない環境では`accept-edits`から`plan`へスキップされる）。[15] `/permissions`で設定された明示的な許可（allow）・確認（ask）・拒否（deny）ルールや、`--dangerously-skip-permissions`のようなグローバルなオーバーライド設定は、すべての実行モードよりも優先される。[15]

## Google Antigravityにおける未確認事項と制限

Google DeepMindは、単一の安全対策ですべての攻撃を完全に防ぐことはできず、セキュリティ監視機能はGoogle AntigravityおよびGeminiアプリ全体で段階的に展開を継続していると明言している。[13] 2026年12月23日時点で、EnterpriseアカウントへのAutoモードおよびSecurity Oversight Agentの適用拡大時期、全製品における完全展開の正確な完了日、`v2.43.0`の変更履歴ノートの静的テキスト本文、サードパーティ製エージェント間の相互呼び出しに関する正式な規約、ならびにGray Swanの公開トラッカーとDeepMindのPDF間におけるシナリオ数（31対32）の不一致理由は未確認のままである。[3][13][14][15][17] 初期のニュース要約で言及されていたサードパーティのベンチマークドメイン（`bughuntbench.com`）は、以前にDNS名前解決に失敗したため、引き続き引用対象から除外されている。[6]

## よくある質問

### Antigravity Remote AgentsとCLI Autoモードは誰が利用できますか？

Remote Agentsはすべての個人Googleアカウント（Free、Plus、Pro、Ultra）で利用でき、対象のGemini TeamおよびWorkspace従量課金制（pay-as-you-go）組織も管理コンソールからオプトインで利用可能です。CLI Autoモードには個人のGoogleアカウント、有効なターミナルサンドボックス、およびCLI v1.3.5以上（macOS/Linux）またはv1.4.4以上（Windows）が必要であり、EnterpriseアカウントはAutoモードの対象外です。 [8][15]

### Google DeepMindのブログ記事とPDFで攻撃低減の倍率が異なる（ほぼ3分の1対2.2分の1）のはなぜですか？

Gemini 3.8 Flashを対象としたGray Swan IPI Black評価において、参照しているベースラインが異なるためです。12月21日のブログ記事は既存の安全対策単独と比較してほぼ3分の1に減少したと記述していますが、12月16日付の技術レポートPDFのTable 6.4では、0.445%という攻撃成功率（ASR）は実行時防御なし（1.287%）と比較して2.9分の1、既存の防御単独（0.999%）と比較して2.2分の1であると示されています。 [13][14]

### Security Oversight Agentはどのように機能しますか？

ツール呼び出しの実行境界で動作し、大半のアクションを決定論的ルールとライブチェック（Safe Browsing、deps.dev、Open Source Insightsなど）で処理し、曖昧なケースのみを対象を絞ったLLM推論へとエスカレーションします。また、セッションスコープの状態ストアが、長時間セッションやコンテキスト圧縮をまたいでデータフローと汚染（taint）の系譜を追跡します。 [13][14][18]

### Remote AgentsとRemote Controlの違いは何ですか？

Remote ControlはローカルのデスクトップまたはCLIセッションをブラウザから遠隔操作する機能であるのに対し、Remote AgentsはGoogleが管理する隔離されたクラウド環境内でセッションを実行するため、手元のコンピュータがスリープ状態になっても処理が継続されます。 [8][11]

### Antigravity v2.42.0（2026年12月17日）での変更点は何ですか？

v2.42.0では、セクション分けされた設定画面（Preferences、Agent、System）、ブラウザピッカーからのAdd to Chat機能、画像のトラックパッドピンチズーム、インタラクティブな自動化カード、16種類のMarketplaceパートナープラグイン、およびブラウザとエンタープライズ向けのセキュリティ強化（17件の改善、21件の修正）が追加されました。 [3]

### Security Oversight Agentはすべてのプロンプトインジェクション攻撃のブロックを保証しますか？

いいえ。Google DeepMindは単一の安全対策ですべての攻撃を阻止することはできないと明言しており、Security Oversight Agentはサンドボックス化、データ損失防止（DLP）、アクセス制御、およびモデルレベルの安全対策と併用して運用されます。 [13][18]

## 引用できる文

- Googleは2025年11月20日にGoogle Antigravityを発表し、2026年12月23日時点でそのReleasesページにはデスクトップ、CLI、IDE、拡張機能、SDK、およびモバイル（AndroidとiOS）の各サーフェスが掲載されている。 [1][7][16]
- Antigravity Remote Agentsはすべての個人向けプラン（Free、Plus、Pro、Ultra）および管理者オプトインによる対象のTeam/Workspace PAYGアカウントで利用可能であり、ローカル接続にはApp 2.40.0以上またはCLI 1.5.28以上が必要である。 [8]
- 2026年12月21日、Google DeepMindは12月16日付の技術レポートPDFとともにブログ記事を公開してステートフルなニューロシンボリック型Security Oversight Agentを発表し、Antigravityの個人向けAutoモードでの初期展開を開始した。 [13][14]
- 2026年12月16日付のPDF（Table 6.4）において、Gemini 3.8 Flashに対するGray Swan IPI Blackの3ウェーブ平均ASRは、Security Oversight Agentの導入により1.287%（実行時防御なし）および0.999%（既存の防御のみ）から0.445%へと低下した（防御なし比2.9分の1、既存防御比2.2分の1）。 [14]
- DeepMindの12月21日のブログ要約では、Gray Swanにおける低減効果を既存の安全対策単独と比較してほぼ3分の1と記述しており、これはPDFにおける既存の防御ベースラインとの比較値（2.2分の1）と異なっている。 [13][14]
- Google社内の7日間のコーディングトラフィック（3,000万回以上のツール呼び出し）において、Security Oversight Agentは呼び出しの65.5%をLLMなしで処理し、1.43%をレビュー対象としてフラグ付けした（レイテンシ中央値1 ms未満、平均1.20秒）。 [14][18]
- Antigravity CLI Autoモードには、個人のGoogleアカウント、有効なターミナルサンドボックス、およびmacOS/LinuxではCLI v1.3.5以上、Windowsではv1.4.4以上が必要であり、Enterpriseアカウントは対象外となっている。 [15]
- Antigravity v2.42.0（2026年12月17日）ではセクション化された設定、ブラウザのAdd to Chat、16個のパートナープラグインが追加され、翌12月18日のブログではGemini Heliumの統合が発表された。 [3][9][10]

## 年表

- 2025-11-20: GoogleがGoogle Developers BlogにてGoogle Antigravityを発表。 [7]
- 2026-08-21: Googleがブラウザからローカルセッションを操作するRemote Controlを発表。 [11]
- 2026-10-15: Gray Swan AIがレッドチーミング競技会「Indirect Prompt Injection: Black」を開始（2026年11月12日まで開催）。 [17]
- 2026-12-11: 変更履歴がv2.40.0（Remote Agentsに対応するデスクトップアプリの最小バージョン）に到達。 [3][8]
- 2026-12-14: Ruby on RailsのAIベンチマークがGemini 4 Neon + Antigravityで平均スコア69.6%を表示。 [6]
- 2026-12-16: Google DeepMindがステートフルなニューロシンボリック型Security Oversight Agentに関する技術レポートPDFをこの日付で作成。 [14]
- 2026-12-17: Antigravity v2.42.0がリリースされ、セクション化された設定、ブラウザのAdd to Chat、16個のパートナープラグインを導入。 [3]
- 2026-12-18: Googleが『Gemini Helium in Google Antigravity』を公開。 [10]
- 2026-12-21: Google DeepMindがブログ記事を公開し、Security Oversight Agentの発表とAntigravityの個人向けAutoモードでの初期展開を告知。 [13]

## 出典

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (閲覧 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (閲覧 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0 / v2.43.0) - Google Antigravity Documentation. Google. 公開 2026-12-17. https://antigravity.google/docs/changelog/ (閲覧 2026-12-23; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (閲覧 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (閲覧 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (閲覧 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. 公開 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (閲覧 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (閲覧 2026-12-23; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (閲覧 2026-12-23; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. 公開 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (閲覧 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. 公開 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (閲覧 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (閲覧 2026-12-21; tier 3: official site)
13. Bringing real-time security oversight to AI agents. Google DeepMind. 公開 2026-12-21. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ (閲覧 2026-12-23; tier 3: official site)
14. A stateful neuro-symbolic security oversight agent for autonomous coding agents (PDF). Google DeepMind. 公開 2026-12-16. https://deepmind.google/documents/63/SecurityOversightAgent.pdf (閲覧 2026-12-23; tier 3: official site)
15. Choose an execution mode - Antigravity CLI. Google. https://antigravity.google/docs/cli/modes/ (閲覧 2026-12-23; tier 3: official site)
16. Google Antigravity - Releases. Google. https://antigravity.google/releases/ (閲覧 2026-12-23; tier 3: official site)
17. Indirect Prompt Injection: Black, Gray Swan Arena. Gray Swan AI. 公開 2026-11-12. https://grayswan.ai/hazards/arena/ipi-black-2026 (閲覧 2026-12-23; tier 2: academic or news)
18. Google DeepMind adds security checks between AI agents and their actions. Help Net Security. 公開 2026-12-23. https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/ (閲覧 2026-12-23; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Google Antigravity." 版 179aedf0, 2026-12-23. https://mimirwiki.com/ja/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/ja/wiki/google-antigravity](https://mimirwiki.com/ja/wiki/google-antigravity)
