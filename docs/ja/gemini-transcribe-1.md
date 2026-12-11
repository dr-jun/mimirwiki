---
title: "Gemini Transcribe 1"
subtitle: "録音音声およびライブ音声向けのGoogle自動音声認識モデルファミリー"
canonical_url: https://mimirwiki.com/ja/wiki/gemini-transcribe-1
language: ja
page_class: entity
revision_sha256: b5966561f77f864126ad7291d5203ea0ba162a5b32060636fa4bd2aec5a63abd
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/ja/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/ja/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/ja/wiki/gemini-transcribe-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-transcribe-1
  ko: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
  zh: https://mimirwiki.com/zh/wiki/gemini-transcribe-1
  es: https://mimirwiki.com/es/wiki/gemini-transcribe-1
  de: https://mimirwiki.com/de/wiki/gemini-transcribe-1
  fr: https://mimirwiki.com/fr/wiki/gemini-transcribe-1
  pt: https://mimirwiki.com/pt/wiki/gemini-transcribe-1
  ru: https://mimirwiki.com/ru/wiki/gemini-transcribe-1
  it: https://mimirwiki.com/it/wiki/gemini-transcribe-1
  hi: https://mimirwiki.com/hi/wiki/gemini-transcribe-1
  ar: https://mimirwiki.com/ar/wiki/gemini-transcribe-1
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gemini-transcribe-1](https://mimirwiki.com/ja/wiki/gemini-transcribe-1)

# Gemini Transcribe 1

> Gemini Transcribe 1は、2026-12-10（17:00 UTC）にGoogleが公開した自動音声認識（ASR）モデルファミリーであり、録音音声向けのGemini Transcribe 1（1入力最大8時間、単語レベルタイムスタンプ、93言語対応）とリアルタイムストリーミング音声向けのGemini Transcribe Live 1（1接続最大10分・セッション再開対応、88言語対応）で構成される。話者分離は、文書化された制限のもとで短い音声クリップに限り最大8名の話者に対応する。

Gemini Transcribe 1は、Googleが2026-12-10 17:00 UTCに発表した自動音声認識（ASR）モデルファミリーである。Gemini Transcribe 1は1入力あたり最大8時間の録音音声を単語レベルのタイムスタンプ付きで文字起こしし、Gemini Transcribe Live 1はライブ音声の中間結果および確定結果をストリーミング出力する。対応言語は録音向けが93言語、ライブ向けが88言語で、韓国語を含む。

**別名:** Gemini Transcribe Live 1, Google Gemini Transcribe 1

## 主要な事実

- **開発元:** Google / Google DeepMind [1]
- **発表日時:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **最大入力長:** 8時間（録音）、10分/接続（ライブ） (時点 2026-12-11) [2]
- **対応言語:** 録音93言語 / ライブ88言語（韓国語を含む） (時点 2026-12-11) [3]

## ファクトシート

- **モデルファミリー:** Gemini Transcribe 1 / Live 1 [1]
- **開発元:** Google / Google DeepMind [3]
- **タスク:** 自動音声認識（ASR） [1]
- **発表日時:** 2026-12-10 17:00 UTC [1]
- **録音入力上限:** 1入力あたり最大8時間 (時点 2026-12-11) [2]
- **ライブ接続上限:** 1接続あたり最大10分 (時点 2026-12-11) [2]
- **対応言語数:** 93言語（録音）、88言語（ライブ） (時点 2026-12-11) [3]
- **提供チャネル:** Google Cloud および Gemini API [7]

## Gemini Transcribe 1 の概要

Gemini Transcribe 1は、Googleが2026-12-10 17:00 UTC（2026-12-11 02:00 KST）に発表した自動音声認識（ASR）モデルファミリーである。[1][7] 録音済み音声ファイル向けのGemini Transcribe 1と、リアルタイムストリーミング音声向けのGemini Transcribe Live 1の2つの専用バリアントで構成される。[1][7]

GoogleはこれらのモデルをGoogle CloudおよびGemini APIを通じて提供しており、プラットフォームごとの利用可否、モデル識別子、APIの音声入力およびテキスト出力の料金体系については個別のドキュメントで規定されている。[2][4][7]

## Gemini Transcribe 1 の録音音声処理と話者分離

Gemini Transcribe 1は、1回あたり最大8時間の録音音声入力を処理し、単語レベルのタイムスタンプを生成する。[2] Googleのモデルカードおよびドキュメントによると、録音モデルは韓国語を含む93言語に対応しているが、一部の言語は実験的（experimental）な扱いとなっている。[2][3]

話者分離（発話を話者ごとに区別する機能）は、短い録音音声に限り最大8名の話者に対応する。[1][2][3] Googleの発表ブログおよびモデルカードではこの上限を15分未満としている一方、Google Cloudのドキュメントでは最大15分と記載し、3名以上の話者に対する話者分離を実験的機能として位置づけている。[1][2][3]

## Gemini Transcribe Live 1 のリアルタイム文字起こし

Gemini Transcribe Live 1は、進行中の発話をリアルタイムで文字起こしし、話者の発話に合わせて中間結果と確定結果の両方を返す。[1][2] ライブモデルは韓国語を含む88言語に対応しており、一部は実験的言語として指定されている。[3]

Google Cloudのドキュメントでは、ストリーミング接続1回あたりの最大継続時間を10分と定めており、それ以上の長時間のリアルタイムセッションを継続するためのセッション再開要件も示されている。[2]

## Gemini Transcribe 1 の外部評価と未検証の範囲

独立系ベンチマーク追跡機関のArtificial Analysisは、非ストリーミング音声認識リーダーボードにGemini Transcribe 1を掲載するとともに、単語誤り率（WER）のテスト範囲を含む音声認識評価手法を公開している。[5][6]

2026-12-11時点では、すべての言語、アクセント、電話音声条件における実環境での文字起こし精度や、各種導入経路における実際の顧客請求額の合計を、ベンチマークデータセットや定価の前提のみから一般化することはできない。[4][6]

## よくある質問

### Gemini Transcribe 1とGemini Transcribe Live 1の違いは何ですか。

Gemini Transcribe 1は、93言語を対象に1入力あたり最大8時間の録音音声を単語レベルのタイムスタンプ付きで文字起こしします。一方、Gemini Transcribe Live 1は、88言語を対象にライブストリーミング音声を処理し、中間結果と確定結果を返します。 [1][2][3]

### Gemini Transcribe 1の話者分離にはどのような制限がありますか。

最大8名までの話者分離は短い録音音声のみに適用されます（ブログ記事およびモデルカードでは15分未満、Google Cloudドキュメントでは最大15分）。また、Google Cloudドキュメントでは3名以上の話者分離が実験的機能として表記されています。 [1][2][3]

### Gemini Transcribe Live 1のストリーミング接続はどのくらい継続できますか。

Google Cloudドキュメントでは1接続あたり最大10分と定められており、それを超えて継続するためのセッション再開要件が規定されています。 [2]

### Gemini Transcribe 1は韓国語に対応していますか。

はい。韓国語はGemini Transcribe 1が対応する93言語、およびGemini Transcribe Live 1が対応する88言語のいずれにも含まれています。ただし、対応言語の一部は実験的扱いです。 [3]

## 引用できる文

- Googleは2026-12-10 17:00 UTCに自動音声認識モデルGemini Transcribe 1およびGemini Transcribe Live 1を発表した。 [1][7]
- Gemini Transcribe 1は、韓国語を含む93言語において、1入力あたり最大8時間の録音音声と単語レベルのタイムスタンプに対応する。 [2][3]
- 最大8名の話者分離は短い音声クリップのみに適用され（モデルカードでは15分未満、Cloudドキュメントでは最大15分）、Cloudドキュメントでは3名以上の話者分離が実験的機能とされている。 [1][2][3]
- Gemini Transcribe Live 1は88言語で中間および確定のストリーミング文字起こし結果を返し、Google Cloudは1接続10分の上限とセッション再開ルールを文書化している。 [2][3]
- Artificial Analysisは、公開しているASR評価手法のもとで、非ストリーミング音声認識リーダーボードにGemini Transcribe 1を掲載している。 [5][6]

## 年表

- 2026-12-10: Googleが17:00 UTCにGemini Transcribe 1およびGemini Transcribe Live 1を発表し、Google CloudドキュメントとGemini API変更履歴を更新。 [1][2][7]

## 出典

1. Gemini Transcribe 1 launch announcement. Google. 公開 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (閲覧 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. 公開 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (閲覧 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (閲覧 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (閲覧 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (閲覧 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (閲覧 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. 公開 2026-12-10. https://aistudio.google.com/docs/changelog (閲覧 2026-12-11; tier 3: official site)

## このページを引用する

Mimirwiki. "Gemini Transcribe 1." 版 b5966561, 2026-12-11. https://mimirwiki.com/ja/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/ja/wiki/gemini-transcribe-1](https://mimirwiki.com/ja/wiki/gemini-transcribe-1)
