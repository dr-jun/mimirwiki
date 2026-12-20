---
title: "GPT-Live-1.2"
subtitle: "ネイティブのフルデュプレックス（全二重）ライブ映像および画面共有に対応した、OpenAIのリアルタイム音声モデル"
canonical_url: https://mimirwiki.com/ja/wiki/gpt-live-1-2
language: ja
page_class: entity
revision_sha256: 687734b2fc4baddfcaa03d776e7f884ae274881b8d55ec01ad9c181472bba103
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/gpt-live-1-2.md
  txt: https://mimirwiki.com/ja/wiki/gpt-live-1-2.txt
  json: https://mimirwiki.com/ja/wiki/gpt-live-1-2.json
  jsonld: https://mimirwiki.com/ja/wiki/gpt-live-1-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-live-1-2
  ko: https://mimirwiki.com/ko/wiki/gpt-live-1-2
  zh: https://mimirwiki.com/zh/wiki/gpt-live-1-2
  es: https://mimirwiki.com/es/wiki/gpt-live-1-2
  de: https://mimirwiki.com/de/wiki/gpt-live-1-2
  fr: https://mimirwiki.com/fr/wiki/gpt-live-1-2
  pt: https://mimirwiki.com/pt/wiki/gpt-live-1-2
  ru: https://mimirwiki.com/ru/wiki/gpt-live-1-2
  it: https://mimirwiki.com/it/wiki/gpt-live-1-2
  hi: https://mimirwiki.com/hi/wiki/gpt-live-1-2
  ar: https://mimirwiki.com/ar/wiki/gpt-live-1-2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gpt-live-1-2](https://mimirwiki.com/ja/wiki/gpt-live-1-2)

# GPT-Live-1.2

> GPT-Live-1.2は、2026年12月18日に導入されたOpenAIのリアルタイム会話モデルです。同時に聞き取り、話し、カメラまたは画面共有による映像入力に対応します。有料プランのChatGPT音声、Codex、Dots、およびv1/live/sessions APIエンドポイントを支えており、料金はアクティブな音声が1分あたり0.05ドル、映像付きが1分あたり0.07ドルです。音声のみのGPT-Live-1.2 Quipは、無料プランとGoプランのユーザーに提供されます。

GPT-Live-1.2は、2026年12月18日にOpenAIが公開したリアルタイム音声モデルで、ネイティブのフルデュプレックス映像に対応しています。そのため、聞く、話す、見るを同時に行えます。有料のChatGPTプラン、Codex、Dots、OpenAI APIの既定の音声モデルです。音声のみのGPT-Live-1.2 Quipは、無料プランとGoプランで提供されます。

**別名:** gpt-live-1.2, GPT-Live-1.2 Quip

## 主要な事実

- **公開日:** 2026年12月18日 [1]
- **APIモデルID:** gpt-live-1.2 [5]
- **APIセッション料金:** 1分あたり0.05ドル（音声）、0.07ドル（映像）、0.02ドル（待機） (時点 2026-12-18) [5]
- **新しい音声:** ChatGPTで15種類（合計41種類）、APIで10種類（合計40種類） [1]
- **Preparedness評価（準備態勢評価）:** 生物学・化学分野の能力で「High」 [2]

## ファクトシート

- **開発者:** OpenAI [1]
- **公開日:** 2026年12月18日 [1]
- **モデルID:** gpt-live-1.2 [5]
- **前世代モデル:** GPT-Live-1.1 [2]
- **関連バリアント:** GPT-Live-1.2 Quip（音声のみ、APIなし） [2]
- **入力モダリティ:** テキスト、音声、映像（WebRTC） [5]
- **出力モダリティ:** テキスト、音声 [5]
- **APIエンドポイント:** v1/live/sessions [5]
- **API料金（1分あたり）:** アクティブ0.05ドル、映像0.07ドル、待機0.02ドル (時点 2026-12-18) [5]
- **ChatGPTの音声:** 11言語にわたる41種類（新規15種類を追加） [1]
- **APIの音声:** 40種類（新規10種類を追加） [1]
- **生物・化学の評価:** High（フロントエンド単体） [2]

## GPT-Live-1.2のアーキテクチャと全二重映像

GPT-Live-1.2は、GPT-Live-1の全二重音声アーキテクチャをライブ映像へ拡張したものです。受信した音声と映像フレームを継続的に処理しながら、音声による応答を生成します。[1] システムカードに記載されているとおり、GPT-Live-1.2は二層構成のフロントエンドモデルとして動作します。フロントエンドは聞き取り、発話、視覚認識を担当し、より深い推論やツール実行を要するタスクは、別のバックエンドモデルに委任します。[2] フロントエンドモデルはツールを直接呼び出せません。できる操作は、要求の委任か通話の終了のみです。[2]

OpenAIによると、GPT-Live-1.2は騒がしい環境での話者分離と指示への追従性を改善し、言語をまたいで一貫したアクセントを扱えるようになりました。また、家具の組み立て、家電のトラブルシューティング、道路標識やメニューの翻訳など、カメラを使った案内に対応します。[1][4] 画面共有を使うと、モバイルユーザーは音声通話中に、表示されているアプリ、フォーム、電話の設定について話しながら操作できます。[1] ライブ映像と画面共有は、2026年12月初めに提供を終了したAdvanced Voiceに代わる機能です。[1]

## GPT-Live-1.2のプラン、プラットフォーム、音声

2026年12月18日時点で、GPT-Live-1.2は、ChatGPT、Codex、Dotsの音声通話において、Plus、Pro、Business、Enterpriseユーザーの既定の音声モデルとして順次提供されています。[1][2][3] ライブ映像と電話の画面共有は、ChatGPTのiOSアプリおよびAndroidアプリでのみ利用できます。OpenAIのリリースノートによると、映像をオンにしても、Plus、Pro、Businessユーザーの利用枠の消費は速くなりません。[2][3]

無料プランとGoプランのユーザーには、音声のみのバリアントであるGPT-Live-1.2 Quipが提供されます。このバリアントはOpenAI APIでは提供されていません。[2][3] TechCrunchは、視覚支援アプリのBe My Eyesを含む組織がGPT-Live-1.2を試験導入していると報じています。[4] OpenAIは、英語（英国、インド、オーストラリア、アイルランド）、エジプトアラビア語、中国語（北京語）、スペイン語（スペイン）、トルコ語の新しいChatGPT音声を15種類追加しました。これにより、ChatGPTの音声は11言語にわたる41種類になりました。また、韓国語を含む新しいAPI音声を10種類追加し、API音声は合計40種類になりました。[1]

## GPT-Live-1.2のAPI連携と料金

開発者は、セッションのモデルに gpt-live-1.2 を指定して、v1/live/sessions エンドポイントからGPT-Live-1.2を利用します。プロジェクトのAPIキーはサーバー側に保管したまま、マイク音声とオプションの映像をWebRTC経由でストリーミングします。[5][6] 移行ガイダンスによると、GPT-Live-1.1から移行する音声のみのアプリケーションは、既存のメディア設定をそのまま使えます。映像に対応したクライアントは、WebRTCのオファーを作成する前に、送信専用の映像トランシーバーを追加する必要があります。[7] 開発者は「発話の積極性（speech eagerness）」を調整して、一時停止中にアシスタントが応答を始めるタイミングを制御できます。[5]

| セッション状態 | 1分あたりの料金（2026-12-18時点） | 備考 |
| --- | --- | --- |
| アクティブ（音声） | 0.05ドル | 全二重音声セッション [5] |
| 映像付きアクティブ | 0.07ドル | ライブのカメラまたは映像入力 [5] |
| 待機 | 0.02ドル | 接続されたままのアイドル状態のセッション [5] |

バックエンドモデルとツールの利用料金は、ライブセッションの時間とは別に課金されます。[5] ストリーミングと関数呼び出し（バックエンドへの委任による）に対応しています。[2][5]

## GPT-Live-1.2の評価、安全性、制約

OpenAIによると、GPT-Live-1.2は評価した5つの映像ベンチマークのうち4つで、他のすべてのモデルを上回るか同点でした。また、5つの音声ベンチマークのうち4つでは、評価したほかのどのモデルよりも高いスコアを記録しています。[1] これらの順位は、OpenAI独自の評価スイートと方法論に基づくものです。[1]

OpenAIのPreparedness Frameworkでは、GPT-Live-1.2は生物学・化学分野の能力について**High**（高）と評価されています。GPT-Liveモデルがいずれかのカテゴリで High の基準に達したのは、これが初めてです。[2] この評価は、委任を無効にした単体のGPT-Live-1.2フロントエンドモデルに厳密に適用されます。その際、Multi-Select Virology Troubleshootingでは指標上のHigh閾値を14.7パーセントポイント上回り、GPQA Diamondでは0.5パーセントポイント下回りました。GPT-Live-1.2 Quipは High 未満と評価されています。両フロントエンドモデルとも、サイバーセキュリティとAIの自己改善については High 未満です。[2] テキスト入力による評価（委任なし）では、生物学的安全システムメッセージを追加したことで、深刻な生物関連の要求に対する安全な応答率が96.9%から99.5%に、深刻な脱獄テストでは58.3%から90.3%に向上しました。[2] OpenAIは、リアルタイム音声では、遅延を増やさずに再生前のスクリーニングを行うことが難しく、非同期のセーフガードでは、すでに話された情報を取り消せないと指摘しています。[2]

OpenAIは映像の制約も認めています。たとえば、素早い動きを捉えられない、小さな文字を読み違える、飛ばした手順を完了したと誤って述べる、といった点です。[1] 地域別・プラン別の提供完了日、および実環境の映像条件における独立した精度ベンチマークは、2026年12月19日時点で確認されていません。[1][3][4]

## よくある質問

### GPT-Live-1.2とGPT-Live-1.2 Quipの違いは何ですか？

GPT-Live-1.2は全二重音声とライブ映像に対応し、有料のChatGPTプラン、Codex、Dotsで提供されるほか、OpenAI APIでも利用できます。GPT-Live-1.2 Quipは音声のみで、ChatGPTの無料プランとGoプランのユーザーに提供されます。APIでは利用できず、生物学・化学分野の能力についてはHigh未満と評価されています。 [1][2]

### GPT-Live-1.2のOpenAI API料金はいくらですか？

2026年12月18日時点で、OpenAIはv1/live/sessionsについて、アクティブな音声を1分あたり0.05ドル、映像付きのアクティブな音声を1分あたり0.07ドル、待機中を1分あたり0.02ドルで課金しています。バックエンドモデルとツールの利用料金は別途請求されます。 [5]

### ChatGPTでライブ映像と画面共有はどこで利用できますか？

ライブカメラ映像と画面共有は、Plus、Pro、Business、Enterpriseプランのユーザーが、iOSおよびAndroid向けのChatGPTアプリで利用できます。OpenAIは、映像をオンにしてもPlus、Pro、Businessユーザーの利用枠の消費は速くならないと述べています。 [1][3]

### OpenAIはなぜGPT-Live-1.2を生物学・化学分野でHighと評価したのですか？

バックエンドへの委任を無効にした単体のGPT-Live-1.2フロントエンドは、Multi-Select Virology Troubleshootingで指標上のHigh閾値を14.7パーセントポイント上回り、GPQA Diamondでは0.5パーセントポイント下回りました。OpenAIはテキスト評価で安全な応答率を高める拒否指示を追加しましたが、低遅延の音声セーフガードには依然として課題があると指摘しています。 [2]

## 引用できる文

- OpenAIは2026年12月18日、ネイティブのフルデュプレックス・ライブ映像に対応したGPT-Live-1.2を公開しました。 [1][2]
- GPT-Live-1.2は、有料プランのiOSおよびAndroid向けChatGPTアプリで、廃止されたAdvanced Voiceに代わるライブ映像と画面共有を提供します。 [1][3]
- GPT-Live-1.2 Quipは、ChatGPTの無料プランとGoプランのユーザー向けの音声のみのバリアントで、OpenAI APIでは利用できません。 [2]
- 2026年12月18日時点のgpt-live-1.2のOpenAI API料金は、アクティブ1分あたり0.05ドル、映像付き1分あたり0.07ドル、待機1分あたり0.02ドルです。 [5]
- OpenAIは、ChatGPTに新しい音声を15種類（11言語にわたる全41種類）、APIに新しい音声を10種類（全40種類）追加しました。 [1]
- OpenAIの準備態勢フレームワークでは、単体のGPT-Live-1.2フロントエンドが、生物学・化学分野の能力でHighと評価された最初のGPT-Liveモデルです。 [2]

## 年表

- 2026-12-18: OpenAIが、GPT-Live-1.2、GPT-Live-1.2 Quip、システムカード、ChatGPTおよびAPIの新しい音声、v1/live/sessions APIへのアクセスを公開。 [1][2][3]

## 出典

1. Introducing GPT-Live-1.2 with full-duplex video. OpenAI. 公開 2026-12-18. https://openai.com/index/introducing-gpt-live-1-2/ (閲覧 2026-12-19; tier 3: official site)
2. GPT-Live-1.2 system card. OpenAI Deployment Safety Hub. 公開 2026-12-18. https://deploymentsafety.openai.com/gpt-live-1-2 (閲覧 2026-12-19; tier 3: official site)
3. ChatGPT release notes. OpenAI Help Center. 公開 2026-12-18. https://help.openai.com/en/articles/6825453-chatgpt-release-notes (閲覧 2026-12-19; tier 3: official site)
4. OpenAI adds live video chat to ChatGPT. TechCrunch. 公開 2026-12-18. https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ (閲覧 2026-12-19; tier 2: academic or news)
5. GPT-Live-1.2 Model | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/models/gpt-live-1.2 (閲覧 2026-12-19; tier 3: official site)
6. Getting started with GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live?site_locale=en (閲覧 2026-12-19; tier 3: official site)
7. Migrate to GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live-migration (閲覧 2026-12-19; tier 3: official site)

## このページを引用する

Mimirwiki. "GPT-Live-1.2." 版 687734b2, 2026-12-19. https://mimirwiki.com/ja/wiki/gpt-live-1-2
---

Canonical page: [https://mimirwiki.com/ja/wiki/gpt-live-1-2](https://mimirwiki.com/ja/wiki/gpt-live-1-2)
