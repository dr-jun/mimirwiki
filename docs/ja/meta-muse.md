---
title: "Meta Muse"
subtitle: "Metaの個人向けAIエージェント・エコシステム。Museアプリ、Realtime Voice API、Glimmer 1.5モデルにまたがる"
canonical_url: https://mimirwiki.com/ja/wiki/meta-muse
language: ja
page_class: entity
revision_sha256: b7dfc985d70e552389727c917b48bcb58a8910c8878c5a9e7d9591dbd1fb621e
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/ja/wiki/meta-muse.md
  txt: https://mimirwiki.com/ja/wiki/meta-muse.txt
  json: https://mimirwiki.com/ja/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/ja/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/ja/wiki/meta-muse](https://mimirwiki.com/ja/wiki/meta-muse)

# Meta Muse

> Meta Museは2026年9月、Muse Sparkを基盤とする個人向けAIエージェントとして始まり、11月23日に英国、12月7日に18歳以上を対象としてEUへ拡大した。2026年12月17日、MetaはMuse Realtime Voiceの音声間（speech-to-speech）APIを公開した。韓国語を含む11言語と200以上のプリセット音声に対応し、セッション料金は1分あたり0.02ドルである。同月、MetaはApache 2.0ライセンスのMuse Glimmer 1.5 30Bの重みを公開し、その後MagnitudeがGGUF形式の2ビットおよび3ビット量子化版を公開した。

Meta Muse（メタ・ミューズ）は、Metaが2026年9月8日に発表した個人向けAIエージェントのエコシステムおよびモデルファミリーである。ユーザーが承認したタスクを、隔離されたクラウド上の仮想コンピューター内で実行する。2026年12月、MetaはMuseをEUに拡大し、Muse Realtime Voice APIを公開し、オープンウェイトのMuse Glimmer 1.5 30Bモデルをリリースした。

**別名:** Muse, Muse Realtime Voice, メタ・ミューズ

## 主要な事実

- **初回公開:** 2026-09-08（米国）; 英国 2026-11-23; EU 2026-12-07 [6]
- **Realtime Voice API:** 2026-12-17公開（セッション時間1分あたり0.02ドル） (時点 2026-12-21) [12]
- **音声の対応言語／プリセット:** 韓国語を含む11言語; 200以上の音声 [13]
- **オープンウェイトモデル:** Muse Glimmer 1.5 30B（Apache 2.0、2026年12月） [17]
- **ローカルGGUF（Magnitude）:** IQ3_XXS 11.29 GB / IQ2_XXS 8.63 GB [19]

## ファクトシート

- **開発元:** Meta（Meta Superintelligence Labs） [6]
- **初回公開:** 2026年9月8日（米国） [1]
- **展開:** 英国（2026年11月23日）、EU（2026年12月7日、18歳以上） [6]
- **Realtime Voice API:** 2026年12月17日（WebSocketによる音声間処理） [12]
- **音声料金:** 1分あたり0.02ドル（実時間、秒単位で課金） [14]
- **音声の対応言語:** 11言語（EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS） [13]
- **オープンウェイト公開:** Muse Glimmer 1.5 30B（29.6B dense、コンテキスト1M以上） [17]
- **小売統合:** Walmart Agent Gateway（2026年11月24日）、Gopuff [5]

## Meta Museの個人エージェント公開と世界展開

Metaは2026年9月8日、個人向けAIエージェントとして**Muse**を発表した。ユーザーごとに隔離されたクラウド仮想コンピューター上で動作し、接続されたアプリやWebサイト上で承認されたタスクを、生のパスワードやカード情報を露出させずに実行する。[1][7][9] 11月23日に英国へ拡大し、11月24日にはWalmartのAgent GatewayとGopuffを通じてブラックフライデーのショッピングに統合された。2026年12月7日には、18歳以上の成人を対象に、iOS、Android、`muse.ai`、WhatsAppで**欧州連合（EU）全域で開始**された。（Museの会話と仮想マシンのデータはMetaの広告システムと共有されないと明記されている。）[2][3][5][6][10][11]

## Muse Realtime Voice API（2026年12月17日）

2026年12月17日、Metaは**Muse Realtime Voice**を発表した。これはMeta Model APIにおけるWebSocket方式の音声間（speech-to-speech）モデルで、会話を続けながら、クライアント側またはサーバー側から非同期にバックエンドのエージェントへタスクを委任できる。[12][13]

このAPIは**11の検証済み言語**（英語、フランス語、ドイツ語、スペイン語、ポルトガル語、イタリア語、中国語（標準中国語）、日本語、**韓国語**、ヒンディー語、マレー語）に対応し、**200を超えるプリセット音声**、設定可能なペルソナと間の取り方、そして公式のLiveKitおよびPipecatクックブックを提供する。[12][13][15]

Meta Model APIのStandardモード（ユーザーのコンテンツで学習しない）では、セッション時間は**1分あたり0.02ドル**（秒単位で計測、無音時間も含む）となる。サーバー側で委任されたテキストモデルのトークンとWeb検索は別途課金される。[13][14] 比較として、料金ドキュメントではMuse Image 2が1画像あたり0.01ドルと記載されている。また、**Contributorモード**（Metaがプロンプト、コード、コンテキストで学習することを許可するモード）はMuse Codeのサブスクリプションでのみ利用可能と明記されている。[14]

## Muse Glimmer 1.5 30Bと Magnitude GGUF量子化版

Meta Superintelligence Labsは2026年12月、**[Muse Glimmer 1.5 30B](https://mimirwiki.com/ja/wiki/muse-glimmer-1-5)**をApache 2.0ライセンスで公開した。29.6Bのdense因果的Transformerで、52層、3:1のローカル／グローバルのゲート付きアテンションの繰り返し、16:1のGQA（Qヘッド32、KVヘッド2）、1Mトークン以上のコンテキスト、ネイティブな画像・動画対応を備える。[17] 同系統のマルチモーダル公開モデルとして、[Muse Video 2](https://mimirwiki.com/ja/wiki/muse-video-2)などがある。

独立開発者のMagnitudeは、MetaのBF16重み（59.2 GB）をBlock-GPTQおよびBF16教師によるスケールのみのQAD方式でGGUF量子化した版を、MetaのDFlash-2ドラフター（`1.88 GB`）およびViT-G/14ビジョン・プロジェクター（`1.66 GB`）とともに公開した。ポート`10100`でOpenAI互換およびAnthropic互換のローカルエンドポイントを提供する。[19]

| バリアント | サイズ | BF16原本との前方KL | Top-1一致率 | EAR |
| --- | --- | --- | --- | --- |
| BF16原本 | 59.2 GB | 0 | 100% | 100% |
| Meta `Q4_K`（QAT参照） | 15.69 GB | 0.09468 | 90.26% | 90.78% |
| Magnitude `IQ3_XXS`（3ビット） | 11.29 GB | 0.06468 | 92.48% | 92.71% |
| Magnitude `IQ2_XXS`（2ビット） | 8.63 GB | 0.13810 | 88.45% | 88.51% |

## Meta Museの未確認事項（2026年12月21日時点）

2026年12月21日時点では、Muse Realtime Voiceの韓国語での会話品質と遅延に関する第三者による独立評価、およびMagnitudeが自己申告したGGUFの一致率指標を検証する独立ベンチマークは、いずれも入手できていない。[12][19] また、Walmart統合の商取引規模、EUの有料サブスクリプションの正確な枠、消費者向けMuseエージェントの韓国での展開時期も未確認のままである。[3][6][10]

## よくある質問

### Muse Realtime Voiceとは何か、料金はいくらか？

2026年12月17日に公開されたMuse Realtime Voiceは、MetaのWebSocket方式の音声間APIで、11言語（韓国語を含む）、200以上のプリセット音声、非同期のタスク委任に対応する。Standardモードは接続セッション時間1分あたり0.02ドル（無音時間を含む）で、秒単位で課金される。委任されたモデル呼び出しは別途課金される。 [12][13][14]

### Muse Realtime Voiceは韓国語に対応しているか？

はい。Metaの公式発表記事およびModel APIのドキュメントでは、英語、フランス語、ドイツ語、スペイン語、ポルトガル語、イタリア語、中国語、日本語、ヒンディー語、マレー語とともに、韓国語が検証済みの11言語の一つとして挙げられている。 [12][13]

### Metaのプラットフォームで Contributorモードはどこで利用できるか？

Metaの料金ドキュメントによると、Contributorモード（ユーザーのコンテンツで将来のMetaモデルを学習することを許可する）はMuse Codeのサブスクリプションでのみ利用可能である。 [14]

### MagnitudeのMuse Glimmer 1.5 GGUFビルドは、MetaのQ4_Kと比べてどうか？

Magnitudeのモデルカードによると、IQ3_XXS（11.29 GB）はMetaのQ4_K（15.69 GB）より28%小さく、BF16比の前方KLは0.06468、Top-1一致率は92.48%である（Meta Q4_Kは0.09468、90.26%）。IQ2_XXSは8.63 GBで、Top-1一致率は88.45%である。いずれも自己申告の指標である。 [19]

## 引用できる文

- Metaは、Museを米国で2026年9月8日、英国で11月23日、EU（18歳以上）で2026年12月7日に公開した。 [1][2][6][10]
- 2026年12月17日、Metaは韓国語を含む11言語と200以上のプリセット音声に対応したMuse Realtime Voice音声間APIを公開した。 [12][13]
- Muse Realtime Voiceは接続セッション時間1分あたり0.02ドル（無音時間を含む）で、サーバー側の委任呼び出しは別途課金される。 [13][14]
- Metaの料金ドキュメントによると、Contributorモードは Muse Codeのサブスクリプションでのみ利用可能である。 [14]
- Muse Glimmer 1.5 30Bは、Apache 2.0ライセンスの29.6B dense因果的Transformerで、52層、16:1のGQA、1M以上のコンテキスト、ネイティブな視覚・動画対応を備える。 [17]
- MagnitudeのREADMEは、IQ3_XXS（11.29 GB、Top-1 92.48%）とIQ2_XXS（8.63 GB、Top-1 88.45%）を報告しており、あわせて1.88 GBのDFlash-2と1.66 GBのViT-G/14ファイルがある。 [19]
- 2026年12月21日時点で、Muse Realtime Voiceの韓国語音声品質に関する独立評価、およびMagnitudeのGGUF指標の独立検証は、いずれも入手できていない。 [12][19]

## 年表

- 2026-09-08: Metaが米国でMuseを個人向けAIエージェントとして発表する。 [1][7]
- 2026-11-23: Metaが英国でMuseを展開する。 [2]
- 2026-11-24: WalmartがWalmart Agent Gatewayを通じたブラックフライデーのショッピング統合を発表する。 [3][4]
- 2026-12-07: Metaが18歳以上の成人を対象に、Museを欧州連合全域で開始する。 [6][10]
- 2026-12-17: Metaが音声間APIのMuse Realtime Voiceを発表する（1分あたり0.02ドル、韓国語を含む11言語）。 [12][13][14]

## 出典

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. 公開 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (閲覧 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. 公開 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (閲覧 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. 公開 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (閲覧 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. 公開 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (閲覧 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. 公開 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (閲覧 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. 公開 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (閲覧 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). 公開 2026-09-08. https://muse.ai/blog/how-we-designed-muse (閲覧 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. 公開 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (閲覧 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). 公開 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (閲覧 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). 公開 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (閲覧 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. 公開 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (閲覧 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. 公開 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (閲覧 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (閲覧 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (閲覧 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (閲覧 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (閲覧 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (閲覧 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (閲覧 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (閲覧 2026-12-21; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Meta Muse." 版 b7dfc985, 2026-12-21. https://mimirwiki.com/ja/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/ja/wiki/meta-muse](https://mimirwiki.com/ja/wiki/meta-muse)
