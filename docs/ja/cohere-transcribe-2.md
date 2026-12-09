---
title: "Cohere Transcribe 2"
subtitle: "単語単位のタイムスタンプに対応する、Apache 2.0ライセンスで重みを公開したCohereの自動音声認識モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
language: ja
page_class: entity
revision_sha256: 066318679b0ad9b978c22e5243256baecb48ba6b390e587fe9f99512808a0dac
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/ja/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/ja/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/ja/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/cohere-transcribe-2](https://mimirwiki.com/ja/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere Transcribe 2は、2026年12月7日にApache 2.0ライセンスで公開された音声認識モデル群で、20億パラメータ版（cohere-transcribe-2.0）と4億5,000万パラメータのNano版（cohere-transcribe-2.0-nano）がある。両モデルとも韓国語を含む14言語に対応し、同じエンコーダ処理で10 ms分解能の単語タイムスタンプを出力する。逐語モードとフィラーを除くモードを選択できる。Cohereが報告した英語の単語誤り率（WER）は、20億パラメータ版が4.39%、Nano版が5.22%である。

Cohere Transcribe 2は、Cohereが2026年12月7日にApache 2.0ライセンスで重みを公開した自動音声認識（ASR）モデル群である。20億パラメータの基本モデル（cohere-transcribe-2.0）と4億5,000万パラメータの小型モデル（cohere-transcribe-2.0-nano）からなり、韓国語を含む14言語の文字起こし、言語の自動検出、単語単位のタイムスタンプに対応する。

**別名:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## 主要な事実

- **公開日:** 2026-12-07 [1]
- **モデルサイズ:** 20億パラメータ（基本モデル）、4億5,000万パラメータ（Nano） [3]
- **ライセンス:** Apache 2.0 [3]
- **対応言語:** 14言語（韓国語を含む） [3]
- **報告された英語の単語誤り率（WER）:** 4.39%（20億パラメータ版）／5.22%（Nano） [1]

## ファクトシート

- **開発元:** Cohere / Cohere Labs [5]
- **公開日:** 2026-12-07 [1]
- **モデルID:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **パラメータ数:** 20億（基本モデル）、4億5,000万（Nano。論文の要旨では約5億） [3]
- **ライセンス:** Apache 2.0（重みを公開、APIも提供） [3]
- **対応言語:** 14言語（英語、韓国語、日本語、中国語、アラビア語、および欧州の言語とベトナム語の計9言語） [3]
- **タイムスタンプの分解能:** 単語単位で10 ms（別個のアライナーは不要） [7]
- **APIのファイルサイズ上限:** 25 MB（FLAC、MP3、MPEG、MPGA、OGG、WAV） [3]

## Cohere Transcribe 2のモデル構成とライセンス

Cohereは2026年12月7日にCohere Transcribe 2を公開した。Hugging FaceでApache 2.0ライセンスの下でモデルの重みを公開するとともに、CohereのAudio Transcriptionsエンドポイントを通じたホスト型APIと、Model Vaultでの専用デプロイメントを提供している。[1][3][4][5][6] モデル群は、同じAPIスキーマを共有し、音声を入力してテキストを出力する2つのモデルからなる。`cohere-transcribe-2.0`（20億パラメータ）は、会議やメディアの音声、雑音のある環境やマイクから離れた位置で収録した音声を高精度に文字起こしする用途向けである。`cohere-transcribe-2.0-nano`（4億5,000万パラメータ。技術論文の要旨では約5億に丸めて表記）は、ノートパソコン、スマートフォン、エッジデバイス、および高スループットが求められる処理向けである。[2][3][7]

## Cohere Transcribe 2の機能、対応言語、制約

Cohere Transcribe 2とTranscribe 2 Nanoは、いずれも英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語（普通話）、日本語、韓国語、ベトナム語、アラビア語の14言語に対応する。[3] APIは、25 MBまでのFLAC、MP3、MPEG、MPGA、OGG、WAV形式の音声ファイルを受け付ける。[3]

初代の`cohere-transcribe-03-2026`に対して追加された機能には、別個のアライナーを使わず、同じエンコーダ処理から直接得られる10 ms分解能の単語ごとの開始・終了タイムスタンプ、言語の自動検出（`language=auto`）、文字起こしモードの切り替えがある。`verbatim`モードは言いよどみなどを残し、`clean`モードは「えー」などのフィラーを除去する。[2][7] エンコーダのタイムスタンプ出力ヘッドにより、強制アライメント（既知のテキストと音声の時間位置を対応付ける処理）も単独で実行できる。[7] Cohereの公式ドキュメントによると、Cohere Transcribeの各モデルは音声の文字起こしに特化しており、話者ダイアライゼーション（話者ごとの発話区間の識別）や音声翻訳には対応していない。[3]

## Cohere Transcribe 2の公表ベンチマークとスループット

Cohereが2026年12月7日に公開した発表ブログと技術報告書によると、`cohere-transcribe-2.0`は、Hugging FaceのOpen ASR Leaderboardに掲載された英語の公開データセット7件で、平均単語誤り率（WER）4.39%を記録した。`cohere-transcribe-03-2026`の6.26%に比べて1.87パーセントポイント低く、誤りは30%減少した。[1][2] `cohere-transcribe-2.0-nano`は、20億パラメータ版の約4分の1のパラメータ数で、英語のWERが5.22%と報告された。[1][2]

Cohereによると、Open ASR Leaderboardの欧州6言語における平均WERは20億パラメータ版が2.55%、Nano版が3.77%であり、FLEURSの14言語における20億パラメータ版の平均WERは2.99%だった。[1] Cohereの技術論文では、vLLMで音声フレームを詰め合わせてエンコーダを実行することで、単語単位のタイムスタンプに対応する競合のオープンなASRモデルに比べ、4〜7倍のスループットを達成したと報告している。[7] 評価指標は言語によって異なるため、英語のWERを韓国語の文字起こし精度にそのまま当てはめることはできない。[1][3]

## 2026年12月時点で未確認の事項

2026年12月8日時点で、公表されている認識精度、強制アライメント（FA-Bench）、vLLMでのスループットの測定値は、すべてCohere自身の発表資料と技術報告書に基づく。[1][7] 独立した第三者による結果の再現、多様なマイクや利用分野における韓国語の実運用での認識精度、個別の民生機器上でTranscribe 2 Nanoを実行した際の遅延の実測値は、いずれも未確認である。[1][7]

## よくある質問

### Cohere Transcribe 2とTranscribe 2 Nanoの違いは何か。

Cohere Transcribe 2（cohere-transcribe-2.0）は20億パラメータで、認識精度を重視したモデルである（報告された英語のWERは4.39%）。Transcribe 2 Nano（cohere-transcribe-2.0-nano）は4億5,000万パラメータで、ノートパソコン、スマートフォン、エッジデバイス、大量のデータを処理する用途を想定している（報告された英語のWERは5.22%）。対応する14言語とタイムスタンプ機能は両モデルで共通している。 [1][2][3]

### Cohere Transcribe 2は韓国語と単語単位のタイムスタンプに対応しているか。

対応している。20億パラメータ版とNano版はいずれも韓国語を含む14言語に対応し、言語の自動検出と、同じエンコーダ処理で生成される10 ms分解能の単語ごとの開始・終了タイムスタンプを備える。 [2][3][7]

### Cohere Transcribe 2は話者ダイアライゼーションや音声翻訳に対応しているか。

対応していない。Cohereの公式ドキュメントによると、Transcribeの各モデルは自動音声認識に特化しており、話者ダイアライゼーションや音声翻訳の機能は備えていない。 [3]

### Cohere Transcribe 2はオープンライセンスの下で自前の環境に設置して運用できるか。

運用できる。cohere-transcribe-2.0とcohere-transcribe-2.0-nanoは、いずれもApache 2.0ライセンスの下でHugging Faceに重みが公開されている。vLLMでのサービングに対応し、CohereがホストするAPIも利用できる。 [3][5][6][7]

## 引用できる文

- Cohereは2026年12月7日、cohere-transcribe-2.0（20億パラメータ）とcohere-transcribe-2.0-nano（4億5,000万パラメータ）をApache 2.0ライセンスで公開した。 [1][3][5][6]
- Cohere Transcribe 2の両モデルは、韓国語を含む14言語、言語の自動検出、逐語とフィラー除去の2つの文字起こしモード、10 ms分解能の単語単位タイムスタンプに対応する。 [2][3][7]
- Cohereが報告した英語の7データセットでの平均単語誤り率は、Transcribe 2が4.39%、Transcribe 2 Nanoが5.22%、cohere-transcribe-03-2026が6.26%だった。 [1][2]
- Cohereの技術論文は、単語単位のタイムスタンプに対応する競合のオープンなASRモデルと比べてvLLMで4〜7倍のスループットを達成したことと、強制アライメントを単独で実行できることを報告している。 [7]
- CohereのAudio Transcriptions APIは、25 MBまでのFLAC、MP3、MPEG、MPGA、OGG、WAVファイルを受け付ける。 [3]

## 年表

- 2026-03-01: Cohereが初代の20億パラメータ音声認識モデルcohere-transcribe-03-2026を公開。 [3]
- 2026-07-01: Cohereが初代モデルをアラビア語向けにファインチューニングしたcohere-transcribe-arabic-07-2026を公開。 [3]
- 2026-12-07: Cohereが単語単位のタイムスタンプと言語の自動検出に対応するCohere Transcribe 2（20億パラメータ）とTranscribe 2 Nano（4億5,000万パラメータ）をApache 2.0ライセンスで公開し、技術報告書も公表。 [1][2][7]

## 出典

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. 公開 2026-12-07. https://cohere.com/blog/transcribe-2 (閲覧 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. 公開 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (閲覧 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. 公開 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (閲覧 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. 公開 2026-12-07. https://docs.cohere.com/v2/docs/models (閲覧 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). 公開 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (閲覧 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). 公開 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (閲覧 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. 公開 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (閲覧 2026-12-08; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Cohere Transcribe 2." 版 06631867, 2026-12-08. https://mimirwiki.com/ja/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/ja/wiki/cohere-transcribe-2](https://mimirwiki.com/ja/wiki/cohere-transcribe-2)
