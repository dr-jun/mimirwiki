---
title: "Agnes Video 3.0 Preview"
subtitle: "API経由で音声付き1080p動画を出力できるAgnes AIのテキスト動画生成プレビューモデル"
canonical_url: https://mimirwiki.com/ja/wiki/agnes-video-3
language: ja
page_class: entity
revision_sha256: 5b86c29e12774b0782e9e9c65d27d49dfb7e35d4c7ab1cc8852e38ef0df52f62
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/ja/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/ja/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/ja/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/ja/wiki/agnes-video-3](https://mimirwiki.com/ja/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> 2026年12月、Agnes AIはAgnes Video 3.0 PreviewがArtificial AnalysisのAA-Video-T2V v2.1テキスト動画リーダーボードで、6,362件のブラインド比較投票においてEloレーティング1,178を獲得し1位になったと発表しました。公式APIドキュメントでは1080pテキスト動画生成の定価を1秒あたり0.08米ドル（1分あたり4.80米ドル）としていますが、独立系開発者による分析では非同期ポーリングやレート制限といった運用上の制約が指摘されています。

Agnes Video 3.0 Preview（モデルID: agnes-video-3.0-preview）は、Agnes AIが開発したテキスト動画生成プレビューモデルであり、非同期APIを通じてテキストプロンプトから同期音声付きの1080p動画を生成します。

**別名:** agnes-video-3.0-preview, Agnes Video 3.0

## 主要な事実

- **開発元:** Agnes AI [1]
- **APIモデルID:** agnes-video-3.0-preview [1]
- **解像度・定価:** 1080p、1秒あたり0.08米ドル [1]
- **発表ベンチマーク順位:** AA-Video-T2V v2.1 1位（Elo 1,178） [2]
- **モダリティ:** 音声付きテキスト動画生成 [2]

## ファクトシート

- **モデル名:** Agnes Video 3.0 Preview [1]
- **モデルID:** agnes-video-3.0-preview [1]
- **開発元:** Agnes AI [1]
- **出力形式:** 音声付き1080p動画（最大15秒） [4]
- **定価:** 0.08米ドル/秒（4.80米ドル/分） [1]
- **発表時期:** 2026年12月 [2]

## モデル機能とAPI仕様

Agnes Video 3.0 Preview（API識別子 `agnes-video-3.0-preview`）は、テキストプロンプトから音声付きの1080p動画を生成するAgnes AIのプレビュー段階テキスト動画モデルです。[1][2] 公式ドキュメントでは定価を1秒あたり0.08米ドル（5秒クリップで0.40米ドル、1分あたり4.80米ドル）と記載しており、定価から換算されるAgent Planクレジットを通じて優先アクセスが提供されています。[1][4][6]

APIは非同期で動作し、開発者はテキスト動画生成タスクを送信したうえで完了をポーリングし、生成された動画出力を取得します。[1] Agnes AIの公開資料では音声付きで最大15秒の動画を生成できるとされている一方、独立した技術レビューではプレビュー版APIがテキストからの動画生成のみに対応している点が指摘されています。[4][5]

## Artificial Analysisリーダーボードの結果

2026年12月11日にPR Newswire経由で配信されたプレスリリースにおいて、Agnes AIは2026年12月9日時点でAgnes Video 3.0 PreviewがArtificial AnalysisのAA-Video-T2V v2.1テキスト動画リーダーボードで6,362件のブラインド比較投票に基づきEloレーティング1,178を記録し、1位になったと発表しました。[2][3] このベンチマークでは、評価者がモデル名を伏せた状態で同一のテキストプロンプトから生成された音声付き動画2本を比較します。[2]

Agnes AIは、発表時点で同モデルがUtopai XおよびWan 3.0をEloで6ポイント上回り、照明・質感（Lighting & Materials）、音声同期（Audio Synchronization）、および評価対象10カテゴリー中4つのユースケースカテゴリーで1位を獲得したと報告しています。[2] Artificial Analysisのリーダーボードは新しいモデルや投票の追加に伴って継続的に更新されるため、公表された順位は測定時点におけるスナップショットです。[3]

## 本番運用上の制約と開発者レビュー

2026年12月10日および12月12日に公開された独立系開発者による分析では、リーダーボード上の順位と本番APIの挙動との違いが検証されました。[4][6] レビューでは、リーダーボード上位陣のElo点差が僅差であること、カテゴリーごとの順位のばらつき、APIのレート制限（プランに応じて毎分2〜5リクエストと報告）、非同期ポーリングのタイムアウト、およびAgent Plan条件に基づくクレジット換算課金が課題として挙げられています。[1][4][6]

## 未確定の一般提供および長期条件

2026年12月13日時点において、外部の動画評価スイート全体での独立した再現性、プレビュー期間の終了日、ならびにプレビュー終了後の価格設定、レート制限、および機能拡張（画像からの動画生成対応など）については、Agnes AIから正式に確認されていません。[1][4]

## よくある質問

### Agnes Video 3.0 Previewは何を生成でき、価格はいくらですか？

agnes-video-3.0-preview APIを通じてテキストプロンプトから同期音声付きの1080p動画を生成し、定価は1秒あたり0.08米ドル（5秒で0.40米ドル）です。 [1][4]

### Artificial Analysisのリーダーボードは何を測定したものですか？

AA-Video-T2V v2.1リーダーボードは、音声付きテキスト動画出力に対する人間によるブラインド一対比較を用います。Agnes AIは2026年12月に6,362票からEloスコア1,178を記録したと発表しました。 [2][3]

### 本番APIの利用条件はリーダーボードの評価とどう異なりますか？

リーダーボードがブラインド一対比較による映像・音声の選好度を測定するのに対し、本番APIの利用では非同期タスクのポーリング、レート制限、Agent Planのクレジット規定、テキスト入力専用という制約が伴います。 [1][4][6]

### Agnes Video 3.0のプレビュー期間はいつ終了しますか？

2026年12月13日時点で、Agnes AIはプレビュー終了日やプレビュー後の確定価格・提供形態を発表していません。 [1][4]

## 引用できる文

- Agnes Video 3.0 Preview（agnes-video-3.0-preview）はAgnes AIの1080pテキスト動画プレビューモデルであり、公式APIドキュメントでは1秒あたり0.08米ドルの価格が記載されている。 [1][4]
- Agnes AIは、Agnes Video 3.0 PreviewがArtificial Analysis AA-Video-T2V v2.1リーダーボードで6,362件のブラインド投票においてEloレーティング1,178を獲得し1位になったと発表した。 [2][3]
- 報告されたAA-Video-T2V v2.1のスナップショットにおいて、Agnes Video 3.0 PreviewはUtopai XおよびWan 3.0をEloで6ポイント上回り、Lighting & MaterialsおよびAudio Synchronizationで1位を獲得した。 [2]
- 独立系開発者のレビューでは、本番利用において非同期ポーリング、APIレート制限、Agent Planクレジット換算、およびテキスト動画生成のみの対応が伴う点が指摘された。 [1][4][6]

## 年表

- 2026-12-09: Agnes AIがAgnes Video 3.0 PreviewのArtificial Analysisテキスト動画リーダーボード1位達成（Elo 1,178）を発表。 [2]
- 2026-12-10: テック系メディアおよび開発者向け媒体がAgnes Video 3.0 PreviewのAPIパラメータ、価格（0.08米ドル/秒）、レート制限を検証。 [5][6]
- 2026-12-11: Agnes AIが6,362票のAA-Video-T2V v2.1ベンチマーク内訳を詳述したプレスリリースをPR Newswireで配信。 [2]
- 2026-12-12: NuretaがAgnes Video 3.0 Preview APIの価格、制限、コンテンツポリシー条項に関する独立分析を公開。 [4]

## 出典

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (閲覧 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). 公開 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (閲覧 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (閲覧 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. 公開 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (閲覧 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. 公開 2026-12-10. https://www.ithome.com/1/039/640.htm (閲覧 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. 公開 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (閲覧 2026-12-13; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Agnes Video 3.0 Preview." 版 5b86c29e, 2026-12-13. https://mimirwiki.com/ja/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/ja/wiki/agnes-video-3](https://mimirwiki.com/ja/wiki/agnes-video-3)
