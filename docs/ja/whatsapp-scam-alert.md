---
title: "WhatsApp Scam Alert"
subtitle: "見知らぬ送信者からの詐欺の疑いがあるメッセージを端末上で検知し警告する、WhatsAppの任意安全機能"
canonical_url: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
language: ja
page_class: entity
revision_sha256: f0a059a89f94c0e107494a7cea1d04d76f440e672aa13cef82710f8d4f6239d9
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert.md
  txt: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert.txt
  json: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert.json
  jsonld: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert.jsonld
translations:
  en: https://mimirwiki.com/wiki/whatsapp-scam-alert
  ko: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
  zh: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
  es: https://mimirwiki.com/es/wiki/whatsapp-scam-alert
  de: https://mimirwiki.com/de/wiki/whatsapp-scam-alert
  fr: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
  pt: https://mimirwiki.com/pt/wiki/whatsapp-scam-alert
  ru: https://mimirwiki.com/ru/wiki/whatsapp-scam-alert
  it: https://mimirwiki.com/it/wiki/whatsapp-scam-alert
  hi: https://mimirwiki.com/hi/wiki/whatsapp-scam-alert
  ar: https://mimirwiki.com/ar/wiki/whatsapp-scam-alert
---

> Canonical page: [https://mimirwiki.com/ja/wiki/whatsapp-scam-alert](https://mimirwiki.com/ja/wiki/whatsapp-scam-alert)

# WhatsApp Scam Alert

> 2026年8月のベータ版における技術プレビューを経て、2026年12月8日に一般向けに導入されたWhatsApp Scam Alertは、すべてユーザーのスマートフォン上で動作するため、分類のためにメッセージ本文が端末外へ送信されたり、WhatsAppやMetaへ自動報告されたりすることはありません。「設定」＞「アカウント」＞「Scam Alert」から有効にすると、未知の連絡先からの不審なチャットを一時停止し、送信地域や共通のグループなどのコンテキストを表示したうえで、ブロックと報告または信頼できるチャットとしての承認をユーザーが選択できるようにします。まずは英語が広く話されている国々で提供が開始され、2027年には対応言語の追加が予定されています。

WhatsApp Scam Alertは、2026年12月8日にMetaおよびWhatsAppが発表した任意の端末内セキュリティ機能です。エンドツーエンド暗号化を維持したまま、端末上の機械学習モデルを用いて、未知の送信者からの受信メッセージが詐欺の可能性がある場合にユーザーへ警告します。

**別名:** WhatsAppの詐欺警告機能, WhatsApp端末内Scam Alert

## 主要な事実

- **開発元:** Meta / WhatsApp [1]
- **一般公開日:** 2026年12月8日 [1]
- **処理モデル:** 任意の端末内ML分類 [2]
- **有効化経路:** 設定 > アカウント > Scam Alert [1]
- **初期展開地域:** 英語が広く話されている国々 (時点 2026-12-13) [1]

## ファクトシート

- **プラットフォーム:** WhatsApp (Meta) [1]
- **ベータ公開:** 2026年8月12日 (Meta Engineering) [2]
- **提供開始日:** 2026年12月8日 [1]
- **既定モード:** 任意 (ユーザーによるオプトイン) [1]
- **プライバシー設計:** 端末内ML処理、エンドツーエンド暗号化維持 [2]
- **言語拡張:** 2027年に対応言語を追加予定 [1]

## WhatsApp Scam Alertの仕組み

2026年12月8日、Metaは2026年3月の詐欺対策ツール全般の発表および2026年8月の技術プレビューに続き、WhatsAppにおけるScam Alertを正式に提供開始しました。[1][2][6] ユーザーが「設定」＞「アカウント」＞「Scam Alert」から有効にすると、端末内の機械学習分類器を用いて、未知の送信者からのメッセージを評価します。[1][2][4]

モデルが詐欺の可能性が高いと判定した場合、Scam Alertはそのチャットを一時停止し、送信者がどこからメッセージを送っているかや共通のグループがあるかといった追加情報を表示します。[1][5] その後、ユーザーは送信者をブロックして報告するか、会話を続けるために信頼できるチャットとしてマークするかを選択でき、誤検知のチャットを検知精度向上のためにWhatsAppへ任意で共有することもできます。[1]

## エンドツーエンド暗号化と端末内設計

2026年8月12日の技術ブログで、Meta Engineeringは、Scam Alertのテキスト分類がモバイル端末のハードウェア上で完結するため、分類目的で個人メッセージの内容が端末外に送信されたり、WhatsApp、Meta、または第三者に自動報告されたりすることはないと説明しました。[2] 個人メッセージは引き続きエンドツーエンドで暗号化されており、WhatsAppを含めチャットの参加者以外の誰も読むことはできません。[1][2]

Metaはベータ版の展開にあわせてこのアーキテクチャを公開し、バグバウンティプログラムや外部のセキュリティ研究コミュニティと連携して、端末内でのプライバシー保護の保証を検証しました。[2]

## 初期展開と詐欺対策の連携

Metaは2026年12月8日、Scam Alertがまず英語が広く話されている国々で展開され、翌2027年に対応言語を拡大する計画であると述べました。[1][4][5] 同日、インド証券取引委員会（SEBI）は、メッセージングプラットフォームを取り巻く広範な詐欺対策の文脈の中で、インドにおける金融詐欺防止に向けた連携に言及しました。[3]

WhatsAppは、Scam Alertをグループ招待制限、未知の発信者の着信音消音、2段階認証といった既存の管理機能と並ぶ追加の安全層として位置づけています。[1]

## 未確認の性能指標と展開範囲

MetaはScam Alertが正当なチャットに対して警告を表示する場合があること（その際はユーザーが信頼できるチャットとしてマークできること）に言及していますが、公式資料では定量的な検知率や誤検知率は公表されていません。[1][2] 2026年12月13日時点で、初期の英語圏での展開以降における国別、言語別、および対応端末別の詳細な提供スケジュールは確認されていません。[1][4]

## よくある質問

### WhatsApp Scam Alertはエンドツーエンド暗号化を損ないますか？

いいえ。MetaおよびMeta Engineeringによると、Scam Alertは端末上の機械学習モデルを完全にユーザーのスマートフォン内で実行するため、分類のためにメッセージ内容が端末外に出たり自動報告されたりすることはありません。 [1][2]

### WhatsApp Scam Alertはどのようなときに警告を表示しますか？

有効化されている場合、未知の送信者からのメッセージを評価し、ローカルモデルが詐欺の可能性が高いと判定するとチャットを一時停止します。送信者の地域や共通グループなどの詳細が表示され、ユーザーはブロック、報告、または会話の続行を選択できます。 [1][5]

### WhatsApp Scam Alertはどのように有効にしますか？

Metaは対象ユーザーに対し、「設定」を開いて「アカウント」へ進み、「Scam Alert」を選択するよう案内しています。この機能は任意であり、ユーザーが制御できます。 [1][4]

### 2026年12月時点でWhatsApp Scam Alertはどこで利用できますか？

Metaは2026年12月8日に英語が広く話されている国々で提供を開始し、2027年に追加言語へ対応する予定としています。 [1][4]

## 引用できる文

- Metaは2026年12月8日、未知の送信者からの詐欺の疑いがあるメッセージについてユーザーに警告する任意機能としてWhatsApp Scam Alertを提供開始しました。 [1][4][5]
- Meta Engineeringによると、Scam Alertはメッセージ内容を端末外へ送信したりWhatsAppやMetaへ自動報告したりせず、すべてユーザーの端末上でテキスト分類を実行します。 [1][2]
- 警告が作動すると、Scam Alertはチャットを一時停止し、地域や共通グループなどの送信者情報を表示して、ユーザーがブロックと報告または信頼できる会話としてのマークを行えるようにします。 [1][5]
- 展開は英語が広く話されている国々から始まり、2027年にさらなる言語への対応が計画されているほか、インドではSEBIが詐欺防止の連携について言及しています。 [1][3]

## 年表

- 2026-03-11: Metaが自社プラットフォーム全体に向けたAI活用の詐欺対策ツール群を発表。 [6]
- 2026-08-12: Meta Engineeringが限定ベータテスト中の端末内Scam Alertに関する技術概要を公開。 [2]
- 2026-12-08: Metaが英語が広く話されている国々でWhatsApp Scam Alertを提供開始し、同日にSEBIがインドでの詐欺防止連携に言及。 [1][3][5]
- 2026-12-12: WIREDがWhatsApp Scam Alertの仕組みと有効化手順を報道。 [4]

## 出典

1. Introducing Scam Alert on WhatsApp. Meta Newsroom. 公開 2026-12-08. https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/ (閲覧 2026-12-13; tier 3: official site)
2. How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees. Engineering at Meta. 公開 2026-08-12. https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/ (閲覧 2026-12-13; tier 3: official site)
3. SEBI Launch Speech on Digital Financial Fraud Prevention. Securities and Exchange Board of India (SEBI). 公開 2026-12-08. https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796712857612.pdf (閲覧 2026-12-13; tier 1: government or public registry)
4. WhatsApp Launches a Scam Alert Tool: Here's How It Works and How to Turn It On. WIRED. 公開 2026-12-12. https://www.wired.com/story/whatsapp-launches-a-scam-alert-tool-heres-how-it-works-and-how-to-turn-it-on/ (閲覧 2026-12-13; tier 2: academic or news)
5. WhatsApp adds Scam Alert feature that can flag fraudulent messages. Engadget. 公開 2026-12-08. https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/ (閲覧 2026-12-13; tier 2: academic or news)
6. Meta Launches New Anti-Scam Tools, Deploys AI Technology to Fight Scammers. Meta Newsroom. 公開 2026-03-11. https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/ (閲覧 2026-12-13; tier 3: official site)

## このページを引用する

Mimirwiki. "WhatsApp Scam Alert." 版 f0a059a8, 2026-12-13. https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
---

Canonical page: [https://mimirwiki.com/ja/wiki/whatsapp-scam-alert](https://mimirwiki.com/ja/wiki/whatsapp-scam-alert)
