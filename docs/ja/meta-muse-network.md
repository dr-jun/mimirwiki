---
title: "Meta Muse Network（メタ・ミューズ・ネットワーク）"
subtitle: "Metaの暗号化されたエージェント間連携レイヤーと、Muse AI向けのShared Spaces"
canonical_url: https://mimirwiki.com/ja/wiki/meta-muse-network
language: ja
page_class: entity
revision_sha256: 9dc2746671a17944ea4389eb09174a94246858793d7a5c1220fab123546333c5
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/ja/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/ja/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/ja/wiki/meta-muse-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse-network
  ko: https://mimirwiki.com/ko/wiki/meta-muse-network
  zh: https://mimirwiki.com/zh/wiki/meta-muse-network
  es: https://mimirwiki.com/es/wiki/meta-muse-network
  de: https://mimirwiki.com/de/wiki/meta-muse-network
  fr: https://mimirwiki.com/fr/wiki/meta-muse-network
  pt: https://mimirwiki.com/pt/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  it: https://mimirwiki.com/it/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/ja/wiki/meta-muse-network](https://mimirwiki.com/ja/wiki/meta-muse-network)

# Meta Muse Network（メタ・ミューズ・ネットワーク）

> Muse Networkは、Museが提供されている地域で世界的に公開され、WhatsAppへの対応も予定されています。接続には、Facebookの友達または相互フォローのInstagramアカウントであることに加え、双方の承認が必要です。各Museは専用のMuse Secure VM内にとどまり、「木曜日なら大丈夫」のような最小限の回答だけを、Metaのバックエンドからはアクセスできない一時的な暗号鍵でやり取りします。別のレビュー担当が送信内容をユーザーの共有ルールと照合し、ユーザーは会話の記録をリアルタイムで確認できます。

Meta Muse Networkは、Metaが2026年12月21日に発表した個人向けAIエージェント「Muse」のエージェント間連携機能です。接続したユーザーのMuse同士がVM間の暗号化チャネルを通じて直接やり取りし、完全な個人カレンダーや機微なデータを明かすことなく、予定、プロジェクト、Shared Spacesを調整できます。

**別名:** Muse Network（ミューズ・ネットワーク）, Meta Muse Shared Spaces（メタ・ミューズ・シェアード・スペース）

## 主要な事実

- **公開日:** 2026年12月21日 (時点 2026-12-21) [1]
- **接続条件:** Facebookの友達、またはInstagramの相互フォロー ＋ オプトイン [2]
- **暗号化モデル:** VM間の直接通信、一時的な鍵 [2]
- **提供地域:** Museが提供されている全地域。WhatsAppは今後対応予定 [1]
- **関連機能:** Shared Spaces（旅行やプロジェクトの共同作業） [1]

## ファクトシート

- **機能:** Meta Muse Network [1]
- **開発元:** Meta [1]
- **公開日:** 2026年12月21日 [1]
- **利用場所:** Museアプリのネットワークタブ（WhatsAppは今後対応予定） [1]
- **招待の条件:** Facebookの友達、または相互のInstagramフォロー [2]
- **分離実行環境:** ユーザーごとのMuse Secure VM ＋ サンドボックス [2]
- **チャネルのプライバシー:** 中央のメッセージ中継なし。鍵はVM上に保持 [2]
- **監視・管理:** リアルタイムのユーザー向け会話記録と、送信内容のレビュー [2]

## Meta Muse Networkの概要とShared Spaces

2026年12月21日、Metaは**Meta Muse Network**を発表しました。これは、個人向けAIエージェント**Muse**を、単一ユーザーの支援から、信頼できるパートナー、家族、友人、同僚の間での**エージェント間（A2A）連携**へと広げるものです。[1][8] Museアプリのサイドメニューにある**ネットワーク**タブから利用でき（Museに相手の招待を頼むことも可能）、参加者はそれぞれ自分のMuse、設定、文脈を保ったまま、やり取り、予定調整、リマインダー、フォローアップをエージェントに任せられます。たとえば、どちらかが別の日に予定が埋まっている理由を明かさずに、空いている夕食の日を見つけるといった使い方です。[1][8]

Muse Networkと同時に、Metaは2026年11月6日にMuse内でカスタマイズ可能な対話型ツールとして導入された**Spaces**を、**Shared Spaces**として共有できるようにしました。[1][3] ユーザーは、旅行の計画、コンサートのスケジュール、結婚式の準備、買い物リストなどを共同で作成でき、Muse Networkに接続していない人とも共同作業できます。[1][8] Metaは、両機能がMuseの提供されているすべての地域で利用できること、そしてMuse NetworkのWhatsApp連携が後日提供予定であることを明らかにしています。[1][9]

## Meta Muse Networkのセキュリティとプライバシー設計

12月21日に公開されたMetaのエンジニアリングブログで、Tarek Sheasha（タレク・シーシャ）氏は、2つのパーソナルエージェントが会話することで、プロンプトインジェクションの「致命的な三重奏（lethal trifecta）」の3要素がすべて揃うと説明しました。その3要素とは、プライベートデータへのアクセス、信頼できない外部コンテンツへの接触、外部への送信です。[2] この脅威モデルに対応するため、Muse Networkは2つの中核的な設計を採用しています。1つ目は、中央のメッセージ中継を介さない**VM間の直接暗号化チャネル**です。セッションごとに新しい**一時的な鍵素材**を使うことで、「今は暗号化して保存し、後で復号する」攻撃（harvest now, decrypt later）を防ぎ、復号鍵がMetaのロードバランサーやバックエンドに触れないようにしています。2つ目は、**サンドボックス化された会話処理**です。[2]

各ユーザーの**Muse Secure VM**の中で、別の人のMuseから届いたメッセージを読むエージェントは、相手に直接返信できません。できるのは返信文案を提案することだけで、その文案は送信前に**別のレビュー担当**がユーザーの共有ルールと依頼された作業内容に照らして確認します。[2] 招待は**Facebookの友達または相互のInstagramフォロー**から届く必要があり、双方が承認しなければなりません（どちらの側もいつでもアクセスを取り消せます）。また、ユーザーはエージェント間の会話記録全体をリアルタイムで確認できます。[2][9] レビュー担当が言い換えたメッセージにリンク、ファイル、動画、対話型要素を含めることはできません。また、有効なルールが適用されない場合、継続的なアクセスを許可する返信には明示的な承認が必要です。[2]

## Muse全体の中でのMeta Muse Network

Muse Networkは、2026年後半に行われた急速なエコシステムの展開を土台としています。2026年11月6日、Metaはパーソナライズされた対話型アプレットとしての**Spaces**をMuse内に導入しました。[3] 2026年12月10日には、Instagram連携、地域の商取引パートナーシップ、そしてメール送信などの機微な操作に承認を求めるMuse Secure VMのアーキテクチャを備えたMuseを、韓国で開始しました。[4] 2026年12月17日には、Meta AI Researchが音声対音声モデル**Muse Realtime Voice**を公開しました。このモデルは、Meta Model API経由で、Museのテキストモデルや開発者のエージェントに非同期でバックグラウンド処理を委任することに対応しています。[5][6][7]

## Meta Muse Networkの未確認事項

2026年12月22日時点で、Metaは国・地域ごとの展開完了日（韓国でのMuse Networkのアカウント有効化の具体的な時期を含む）や、**WhatsApp**連携の提供開始日を公表していません。[1][9] また、MCPやA2Aのようなオープンプロトコルを含む、Muse以外のサードパーティ製AIエージェントとの相互運用性、そしてVM間プロトコルやレビュー担当のサンドボックスに対する独立した第三者セキュリティ監査は、引用元の情報源では確認できていません。[1][2]

## よくある質問

### Meta Muse Networkは何をするものですか？

ユーザーの個人向けMuseエージェントが、信頼できる相手のMuseエージェントと直接やり取りし、完全なカレンダーや非公開の詳細を共有することなく、予定の調整、空き時間の比較、フォローアップ対応を行える機能です。 [1][2]

### 誰がMuse Networkでの接続に招待できますか？

招待は、Facebookの友達または相互のInstagramフォローからのみ届きます。接続には双方の承認が必要で、どちらの側もいつでも接続を解除できます。 [2][9]

### Metaは2つのMuse間で交わされるメッセージを読めますか？

Metaによると、途中にメッセージ中継はありません。Museはセッションごとに新しい一時的な鍵を使い、VM間の直接暗号化チャネルで通信します。そのため復号鍵はバックエンドではなく、2つのVM上に残ります。 [2]

### Muse Networkはプロンプトインジェクションによる情報漏えいをどのように減らしますか？

会話は隔離されたサンドボックス内で行われ、メッセージを読むエージェントは直接送信できません。返信案を提案するだけで、別のレビュー担当がユーザーの共有ルールに照らして確認します。ユーザーは会話の記録をリアルタイムで確認できます。 [2]

### WhatsAppへの対応は開始時点で利用できますか？

2026年12月21日の公開時点では、まだ利用できません。Metaは、Muse NetworkをMuseアプリのネットワークタブから開始し、WhatsAppへの対応は後日提供すると発表しています。 [1][8][9]

## 引用できる文

- Metaは2026年12月21日にMuse NetworkとShared Spacesを発表しました。これによりMuseアプリ内でエージェント間連携が可能になり、WhatsAppへの対応も予定されています。 [1][8][9]
- Muse Networkの接続には相互の承認が必要で、Facebookの友達または相互のInstagramフォローに限定されています。 [2][9]
- Metaのエンジニアリングブログによると、Museは一時的なセッション鍵を使い、直接の暗号化チャネルでVM間通信を行うため、復号鍵はMetaの中央バックエンドに置かれません。 [2]
- プロンプトインジェクションを抑えるため、外部からのMuseメッセージを読むエージェントは返信案を提案できるだけで、送信前に別のレビュー担当が共有ルールに照らして確認します。 [2]
- Metaは以前に、2026年11月6日にSpacesを公開し、2026年12月10日にMuseを韓国で開始し、2026年12月17日にMuse Realtime Voiceを公開しました。 [3][4][5]

## 年表

- 2026-11-06: Metaが、Museアプリでカスタマイズ可能なSpacesを導入します。 [3]
- 2026-12-10: Metaが、個人向けAIエージェントMuseを韓国で開始します。 [4]
- 2026-12-17: Meta AI Researchが、Meta Model API上でMuse Realtime Voiceを公開します。 [5]
- 2026-12-21: Metaが、Museの提供されているすべての地域でMuse NetworkとShared Spacesを開始します。 [1][2]

## 出典

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. 公開 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (閲覧 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). 公開 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (閲覧 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. 公開 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (閲覧 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. 公開 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (閲覧 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. 公開 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (閲覧 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (閲覧 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (閲覧 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. 公開 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (閲覧 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. 公開 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (閲覧 2026-12-22; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Meta Muse Network（メタ・ミューズ・ネットワーク）." 版 9dc27466, 2026-12-22. https://mimirwiki.com/ja/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/ja/wiki/meta-muse-network](https://mimirwiki.com/ja/wiki/meta-muse-network)
