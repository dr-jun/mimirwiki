---
title: "Lyria 4"
subtitle: "テキストと音声入力から楽曲の構成設計、生成、部分編集を行う Google DeepMind の音楽生成 AI モデル"
canonical_url: https://mimirwiki.com/ja/wiki/lyria-4
language: ja
page_class: entity
revision_sha256: b5ba9cbb9a8ba082885354e40a5ffa4eaa8c2df736498590547e6bfbc35ea3ae
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/lyria-4.md
  txt: https://mimirwiki.com/ja/wiki/lyria-4.txt
  json: https://mimirwiki.com/ja/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/ja/wiki/lyria-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/lyria-4
  ko: https://mimirwiki.com/ko/wiki/lyria-4
  zh: https://mimirwiki.com/zh/wiki/lyria-4
  es: https://mimirwiki.com/es/wiki/lyria-4
  de: https://mimirwiki.com/de/wiki/lyria-4
  fr: https://mimirwiki.com/fr/wiki/lyria-4
  pt: https://mimirwiki.com/pt/wiki/lyria-4
  ru: https://mimirwiki.com/ru/wiki/lyria-4
  it: https://mimirwiki.com/it/wiki/lyria-4
  hi: https://mimirwiki.com/hi/wiki/lyria-4
  ar: https://mimirwiki.com/ar/wiki/lyria-4
---

> Canonical page: [https://mimirwiki.com/ja/wiki/lyria-4](https://mimirwiki.com/ja/wiki/lyria-4)

# Lyria 4

> Lyria 3.5 の後継として 2026年12月15日に発表された Lyria 4 は、45秒から約5分間（デフォルト出力は最大3分間）の楽曲生成・編集に対応し、Google の SynthID 電子透かしを埋め込む。Google Flow Music、Gemini API、Google AI Studio、対象となる Google AI Ultra 契約者向け Gemini アプリ、およびプライベートプレビュー版の法人向け Gemini で提供が開始された。

Lyria 4 は、Google DeepMind が開発した生成音楽モデルであり、テキストプロンプトと音声入力から楽曲を生成・編集する。単発でクリップを生成するモデルとは異なり、音声合成の前に構造化された楽曲アウトラインを作成するため、曲全体を再生成することなく特定のセクションや楽器ステムを修正できる。

**別名:** Google DeepMind Lyria 4, Google Lyria 4, リリア 4

## 主要な事実

- **開発元:** Google DeepMind（JAX と ML Pathways を用い TPU 上で学習） [2]
- **発表日:** 2026年12月15日 (時点 2026-12-16) [1]
- **トラック長:** 45秒〜約5分（デフォルトは最大3分） (時点 2026-12-16) [2]
- **対応入力:** テキストと音声のみ（画像・動画入力には非対応） [2]
- **電子透かし:** 生成音声に SynthID を埋め込み [2]

## ファクトシート

- **モデル名:** Lyria 4 [1]
- **開発元:** Google DeepMind [1]
- **発表日:** 2026年12月15日 [1]
- **前身モデル:** Lyria 3.5（2026年7月） [2]
- **入力モダリティ:** テキストおよび音声（鼻歌のメロディ、ボーカル、リフ） [2]
- **出力長:** 45秒〜約5分（デフォルトは最大3分） [2]
- **提供チャネル:** Google Flow Music、Gemini API、AI Studio、Gemini アプリ [2]

## Lyria 4 の楽曲設計、音声入力、および部分編集機能

Google DeepMind は 2026年12月15日に Lyria 4 を発表し、単発の音楽生成から反復的なスタジオ共同制作への移行として位置づけた。[1][4] 音声を合成する前に、Lyria 4 はイントロ、ビルドアップ、バース、コーラス、ブリッジ、アウトロに加え、テンポ（BPM）、楽器編成、スタイル、歌詞を含むタイムスタンプ付きの構造化された楽曲アウトラインを構築する。[1][5]

生成がこの構造に固定されるため、ユーザーは自身の鼻歌のメロディ、ボーカル録音、ドラムループ、楽器リフをアップロードし、それを軸にフルアレンジを構築できる。[1][3][5][6] また、Lyria 4 は曲全体を再生成することなく、特定区間のインペインティング、ステム（ドラム、ベース、キーボード、ボーカルなど）の生成・差し替え、多言語への歌詞翻訳やジャンル適応にも対応している。[1][3][6]

## モデルカード仕様、学習基盤、および安全管理

Google DeepMind の公式 Lyria 4 モデルカードによると、本モデルは JAX と ML Pathways を用いて Google Tensor Processing Units（TPU）上で学習された。[2] Lyria 3.5 と比較した内部の人的評価および自動評価において、DeepMind は総合的な選好度、音響忠実度、楽曲の一貫性が向上し、ボーカルのハルシネーションや発音エラーが減少したと報告している。[2]

| 項目 | 公式モデルカード詳細 | 出典 |
| --- | --- | --- |
| トラック長 | 45秒〜約5分（デフォルト出力は最大3分） | [2] |
| 入力モダリティ | テキストおよび音声のみ（画像・動画は現時点で非対応） | [2] |
| ボーカルアップロード方針 | 地域および安全規則（未成年者の音声に関する制限を含む）により、人間のボーカル音声のアップロードが制限される場合がある | [2] |
| 来歴証明 | 生成音声の識別のための SynthID 電子透かし | [2] |

## Google Flow Music、Gemini、および開発者 API での展開

2026年12月15日の発表と同時に、Google は Google Flow Music（製品の刷新を伴う）、Gemini API、Google AI Studio、対象となる Google AI Ultra 契約者向け Gemini アプリ、および API 経由のプライベートプレビュー版法人向け Gemini の5チャネルで Lyria 4 の展開を開始した。[1][2][3][5] 9to5Google および Android Authority の独立報道は、2026年3月の Lyria 3 Pro および 2026年7月の Lyria 3.5 に続く迅速な更新ペースを指摘し、音声を起点とした制作とステム編集を主な変更点として挙げた。[5][6]

## Lyria 4 の確認範囲と未確認事項

本記事は、Google DeepMind の 2026年12月15日の発表、公式 Lyria 4 モデルカード、製品概要、Google Labs による Flow Music の発表、および 9to5Google と Android Authority の独立報道に基づいている。[1][2][3][4][5][6]

2026年12月16日時点で、Google の各製品における正確な地域別の提供範囲、外部の第三者による独立したブラインド試聴ベンチマーク、および実際のセクション編集・ステム編集の成功率は未確認である。[1][2]

## よくある質問

### Lyria 4 はどのくらいの長さの楽曲を生成できますか？

Google DeepMind のモデルカードによると、Lyria 4 は 45秒から約5分までのトラック生成と編集に対応しており、デフォルトの出力長は最大3分です。 [2][5]

### Lyria 4 は従来の Lyria バージョンと何が違いますか？

Lyria 4 は音声生成の前にタイムスタンプ付きの楽曲アウトラインを設計し、鼻歌のメロディやリフといったユーザーの音声録音を受け付け、曲全体を再生成せずに特定区間のインペインティングや楽器ステムの差し替えを行えます。 [1][5][6]

### Lyria 4 はどこで利用できますか？

2026年12月15日の公開時点で、Google Flow Music、Gemini API、Google AI Studio、対象となる Google AI Ultra 契約者向け Gemini アプリ、およびプライベートプレビュー版の法人向け Gemini で展開が開始されました。 [1][2][3]

### Lyria 4 にはどのような入力制限と安全対策が適用されますか？

Lyria 4 はテキストと音声入力のみに対応し（画像・動画は非対応）、SynthID 電子透かしを埋め込みます。また、未成年者の音声保護を含む地域および安全ポリシーに応じて人間のボーカル音声のアップロードを制限します。 [2]

## 引用できる文

- 2026年12月15日、Google DeepMind は音声合成前に構造化された楽曲アウトラインを設計する音楽生成・共同制作モデル Lyria 4 を発表した。 [1][5]
- Google DeepMind のモデルカードによると、Lyria 4 は 45秒から約5分までの音声トラックを生成・編集でき、デフォルトの出力長は最大3分である。 [2]
- Lyria 4 は鼻歌のメロディやボーカル録音などの音声参照入力、特定区間のインペインティング、ステム差し替え、多言語への歌詞翻訳を、トラック全体を再生成することなく実行できる。 [1][3][6]
- Lyria 4 は JAX と ML Pathways を用いて Google TPU 上で学習されており、SynthID 電子透かしを埋め込み、テキストと音声入力のみを受け付ける。 [2]
- 公開時点で、Lyria 4 は Google Flow Music、Gemini API、Google AI Studio、対象となる Google AI Ultra 契約者向け Gemini アプリ、およびプライベートプレビュー版の法人向け Gemini での展開を開始した。 [1][2][3]

## 年表

- 2026-07: Google が Lyria 4 の前身として Google Flow Music で Lyria 3.5 を公開する。 [5][6]
- 2026-12-15: Google DeepMind と Google Labs が、楽曲設計、音声入力、ステム編集を備えた Lyria 4 を Flow Music、Gemini API、AI Studio、Gemini アプリ向けに公開する。 [1][2][3][5][6]

## 出典

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). 公開 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (閲覧 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. 公開 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (閲覧 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). 公開 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (閲覧 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (閲覧 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. 公開 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (閲覧 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. 公開 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (閲覧 2026-12-16; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Lyria 4." 版 b5ba9cbb, 2026-12-16. https://mimirwiki.com/ja/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/ja/wiki/lyria-4](https://mimirwiki.com/ja/wiki/lyria-4)
