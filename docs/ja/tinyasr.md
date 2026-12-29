---
title: "TinyASR"
subtitle: "デバイス上で動作するTelegramの無料音声テキスト変換モデル"
canonical_url: https://mimirwiki.com/ja/wiki/tinyasr
language: ja
page_class: entity
revision_sha256: 37f8b8ea7b3544a7e05d6e465c75373de305be902b11c276ce9351602cb0b131
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/tinyasr.md
  txt: https://mimirwiki.com/ja/wiki/tinyasr.txt
  json: https://mimirwiki.com/ja/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/ja/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/ja/wiki/tinyasr](https://mimirwiki.com/ja/wiki/tinyasr)

# TinyASR

> TinyASRは、音声データを外部サーバーに送らずに処理する、Telegramの無料オンデバイス音声テキスト変換プログラムである。75言語に対応し、各パックは約30〜38 MiB（韓国語は36.0 MiB）で、実行時には約120 MiBのRAMを使用する。スマートフォン、コンピューター、ウェブブラウザ上で動作する。Apache License 2.0（2026年12月29日にGPL-3.0から変更）で提供されており、商用アプリでも利用できる。公開されている精度や速度の数値はすべて開発者自身のテストに基づくものである。

TinyASRは、Telegramが公開した無料の音声認識プログラムで、スマートフォンやコンピューター上で直接、話し言葉をテキストに変換する。デバイス上のローカル環境で動作するため、音声データを外部サーバーへ送信しない。圧縮された各言語パックは約30〜38 MiBで、75の言語および表記変種に対応している。

**別名:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## 主要な事実

- **公開元:** Telegram（Hugging Face: TelegramMessenger/TinyASR） [1]
- **言語パックのサイズ:** 約30〜38 MiB（韓国語: 36.0 MiB） (時点 2026-12-29) [2]
- **対応言語:** 75の言語および表記変種 (時点 2026-12-29) [2]
- **メモリ使用量:** 約120 MiB RAM (時点 2026-12-29) [2]
- **ライセンス:** Apache License 2.0（2026年12月29日にGPL-3.0から変更） (時点 2026-12-29) [2]
- **対応プラットフォーム:** モバイル、デスクトップ、ウェブブラウザ（WebAssembly） [2]

## ファクトシート

- **開発・公開元:** Telegram（GitHub: dkaraush/tinyasr） [1]
- **種別:** オンデバイス自動音声認識ライブラリおよびモデル [2]
- **モデル構造:** Zipformer派生（INT4量子化） [1]
- **学習データセット:** YODAS v3（ESPnet、CC BY 3.0） [1]
- **対応言語:** 75の言語および表記変種 (時点 2026-12-29) [2]
- **パックあたりのダウンロード容量:** 圧縮時で約30〜38 MiB（計38パック） (時点 2026-12-29) [1]
- **韓国語パックのサイズ:** 36.0 MiB (時点 2026-12-29) [2]
- **メモリ使用量:** 約120 MiB RAM (時点 2026-12-29) [2]
- **言語検出機能:** tinylid（78言語、約4 MiB、Whisper-tinyエンコーダー） [2]
- **実行言語:** Rust（C APIおよびWebAssembly対応） [2]
- **ライセンス:** Apache License 2.0（2026年12月29日にGPL-3.0から移行） (時点 2026-12-29) [2]
- **ウェブデモ:** dkaraush.github.io/tinyasr/web/ [4]

## TinyASRの概要と搭載機能

TinyASRは、TelegramがHugging Face上で公開し、GitHubのdkaraush/tinyasrで管理されているオープンソースの音声認識ライブラリおよびモデル群である。[1][2] クラウドサーバーに音声をアップロードすることなく、スマートフォン、デスクトップコンピューター、ウェブブラウザ上で直接、音声データをテキストに変換する。[2] ライブラリはRustで記述され、C言語プログラミングインターフェースを備えており、WebAssembly（ウェブページ内で高速にコードを実行する形式）を通じてブラウザ上でも動作する。[2]

音声モデルには、高速かつ省メモリな音声認識向けに設計されたニューラルネットワーク構造であるZipformerの軽量版が採用されている。[1][5] モデルは4ビット量子化形式（通常のモデルに近い精度を保ちつつファイルサイズを縮小する数値圧縮技術）で保存されている。[2] TinyASRには、以下の音声処理機能が標準で組み込まれている。[2] - 発話に合わせてテキストを随時更新するリアルタイム音声入力と、精度を高めるための録音全体に対する2パス目の再処理。[2] - 句読点の自動挿入、大文字化、単語ごとのタイムスタンプ付与、および300文字を超えるテキストに対する段落分け。[2] - 発話の開始と終了を検知する音声区間検出（Silero VAD）および発話終了検出（end-of-turn detection）。[2] - 量子化されたWhisper-tinyエンコーダーを基盤とし、78言語に対応する4 MiBの音声言語識別モジュール（tinylid）。[2][6]

## TinyASRの対応言語、サイズ、処理速度

TinyASRは38個の圧縮言語パックを提供しており、合計で75の言語および表記変種を網羅している。[1][2] ダウンロードする各パックは約30〜38 MiBで、一部のパックには関連する複数の言語がまとめられている。[2] 韓国語パックは36.0 MiB、英語パック（ロシア語およびウクライナ語と共用）は31.9 MiB、日本語パックは37.0 MiBである。[2] GitHubのドキュメントによると、TinyASRの実行には約120 MiBのメモリ（RAM）を要する。[2]

また、同プロジェクトでは全体の文脈を処理する2パス目モードにおける開発者自身のテストに基づく処理速度も公開されている。[2] - Samsung Galaxy Z Fold7: 実時間の音声の約48倍の速度。[2] - Apple M5 Pro（4スレッド）: 実時間の音声の約155倍の速度。[2] - WebAssembly経由のウェブブラウザ（M5 Pro上のシングルスレッド）: 実時間の音声の約65倍、Chromeでの4スレッド実行時は90倍以上の速度。[2]

## Apple、Google、Whisperとの精度比較テスト

公開されているTinyASRの精度に関する数値はすべて、外部機関ではなくプロジェクトの開発者自身が実施したテストによるものである。[2][3] 以下の表は、開発者のREADMEに掲載されている音声テストセットFLEURSでの誤り率を示しており、数値（パーセンテージ）が低いほど誤認識が少ないことを意味する。[2]

| 言語（評価指標） | パック容量 | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| 英語（単語誤り率） | 31.9 MiB | 7.8% | 11.6% | 7.4% |
| ドイツ語（単語誤り率） | 30.8 MiB（フランス語と共用） | 7.7% | 13.6% | 6.8% |
| 日本語（文字誤り率） | 37.0 MiB | 7.7% | 11.9% | 6.2% |
| 韓国語（文字誤り率） | 36.0 MiB | 5.5% | 8.2% | 5.3% |
| スペイン語（単語誤り率） | 30.7 MiB | 5.7% | 7.4% | 4.9% |

上記5言語におけるFLEURSテストでは、Apple SpeechがTinyASRよりも低い誤り率を示した一方、TinyASRはGoogle ML Kitよりも低い誤り率を示した。[2] なお、結果はテスト用データセットによって異なる。[2] 韓国語のCommon Voice 17テストセットにおける開発者の表では、TinyASRが5.1%、Apple Speechが6.4%、Google ML Kitが11.9%と記載されている。[2]

開発者によるさらに広範なベンチマークページでは、73言語・209テストにわたってTinyASRとOpenAIのWhisperモデルが比較されている。[3][6] 韓国語のFLEURSでは、TinyASR（誤り率5.51%）はWhisper Small（7.60%）よりも誤り率が低かった。[3] より大規模なモデルであるWhisper Large v3（4.91%）およびWhisper Large v3 Turbo（5.14%）はさらに低い誤り率であった。[3] 韓国語のCommon Voice 17では、TinyASR（5.06%）はWhisper Small（14.57%）とWhisper Large v3（6.17%）の双方よりも低い誤り率を記録した。[3]

## TinyASRの試用および組み込み方法

プロジェクトページからリンクされているdkaraush.github.io/tinyasr/web/のライブデモを使えば、誰でもウェブブラウザ上で直接TinyASRを試すことができる。[2][4] このブラウザデモはWebAssembly経由で動作するため、言語パックがダウンロードされた後はユーザー自身のデバイス上で音声処理が行われる。[2][4] ログインやネイティブソフトウェアのインストールをすることなく、マイクを使った音声入力をテストできる。[4]

開発者は、GitHubからC言語ヘッダーファイル付きのネイティブRustライブラリをビルドし、モバイルアプリやデスクトップアプリに組み込むことができる。[1][2] また、個別の量子化済み言語パックや、完全なfloat32形式の学習チェックポイントも、Hugging FaceのTelegramMessenger/TinyASRで公開されている。[1] Hugging Faceのモデルカードには、リアルタイム音声入力、字幕生成、言語検出のためにTinyASRを組み込んだ実例としてTelegram-Androidが挙げられている。[1]

## TinyASRのライセンス変更、学習データ、制約事項

2026年12月29日時点で、GitHubリポジトリとHugging Faceのモデルページの双方において、TinyASRおよびそのモデルのライセンスはApache License 2.0と記載されている。[1][2] 公開直後はGPL-3.0ライセンスが適用されていたが、2026年12月29日12時33分（UTC）にApache License 2.0へ変更された。[2] Apache License 2.0のもとでは、著作権表示とライセンス文を保持する限り、無料アプリや商用アプリを問わずTinyASRを利用できる。[2]

モデルの学習には主にESPnetが提供するクリエイティブ・コモンズ（CC BY 3.0）のYouTube音声データセットであるYODAS v3が使用されており、Silero VADにはMITライセンスが適用されている。[1][2] 利用にあたっては2つの制約に留意する必要がある。[2][3] 公開されている速度と精度の数値はすべて開発者自身のテストによるものであること、そして誤り率は言語やデータセットによって大きく変動することである。[2][3]

## よくある質問

### TinyASRはインターネット接続なしでも動作しますか？

はい。一度言語パックをダウンロードすれば、外部サーバーへ音声を送信することなく、スマートフォン、コンピューター、またはブラウザ上で完全に動作します。 [2][4]

### TinyASRは韓国語に対応していますか？

はい。対応する75の言語および表記変種の中に、36.0 MiBの韓国語パックが含まれています。開発者による韓国語のテストでは、FLEURSで5.5%、Common Voice 17で5.1%の文字誤り率を記録しています。 [2]

### TinyASRはAppleやGoogleの音声認識よりも高精度ですか？

結果は言語やテストセットによって異なり、公開されている比較データはすべてTinyASRの開発者によるものです。英語、韓国語、日本語、スペイン語、ドイツ語のFLEURSテストでは、Apple Speechの誤り率がTinyASRより低く、TinyASRの誤り率はGoogle ML Kitより低い結果となりました。韓国語のCommon Voice 17では、TinyASRが両者よりも低い誤り率を示しました。 [2][3]

### TinyASRの容量はどのくらいですか？

圧縮された各言語パックのダウンロード容量は約30〜38 MiBで、韓国語パックは36.0 MiBです。GitHubのドキュメントによると、実行時には約120 MiBのRAMを使用します。 [2]

### TinyASRはアプリ内で無料で使用できますか？

はい。TinyASRは無料で、2026年12月29日にGPL-3.0から移行して以降、Apache License 2.0で提供されています。著作権表示とライセンス文を保持すれば、商用アプリにも組み込むことができます。 [1][2]

### TinyASRを開発したのは誰ですか？

TelegramがHugging Face上のTelegramMessengerアカウントから公開しており、Rust製ランタイムライブラリとウェブデモはGitHubのdkaraush/tinyasrで管理されています。Hugging Faceのモデルカードでは、組み込み例としてTelegram-Androidも紹介されています。 [1][2]

## 引用できる文

- TinyASRはTelegramが公開したオンデバイス音声認識ライブラリおよび4ビットモデル群であり、サーバーへ音声を送信せずにモバイル端末、コンピューター、ウェブブラウザ上で動作する。 [1][2]
- TinyASRは1つあたり約30〜38 MiBの圧縮言語パック38個（36.0 MiBの韓国語パックを含む）を通じて、75の言語および表記変種に対応している。 [1][2]
- TinyASRのGitHubドキュメントによると、ライブラリの実行には約120 MiBのRAMを使用する。 [2]
- 2026年12月29日、TinyASRはGitHubとHugging Faceの双方でライセンスをGPL-3.0からApache License 2.0に変更した。 [1][2]
- 開発者が実施した英語、韓国語、日本語、スペイン語、ドイツ語のFLEURSテストにおいて、Apple SpeechはTinyASRより低い誤り率を示し、TinyASRはGoogle ML Kitより低い誤り率を示した。 [2]
- 開発者が実施した韓国語のCommon Voice 17テストにおいて、文字誤り率はTinyASRが5.1%、Apple Speechが6.4%、Google ML Kitが11.9%であった。 [2]
- TinyASRの開発者は、2パス目の処理速度について、Galaxy Z Fold7で実時間の約48倍、Apple M5 Proで155倍、シングルスレッドのWebAssemblyで65倍と報告している。 [2]
- TinyASRのモデルは主にESPnetのYODAS v3データセットで学習されており、78言語に対応する4 MiBの音声言語検出モジュールtinylidを含んでいる。 [1][2]

## 年表

- 2022-12-06: OpenAIが音声認識モデルWhisperの論文を発表。そのtinyエンコーダーが後にTinyASRのtinylidモジュールの基盤となる。 [2][6]
- 2023-10-17: 研究者らが音声エンコーダーZipformerの論文を発表。これがTinyASRのモデル設計の基礎となる。 [1][5]
- 2026-12: TelegramがRust製ライブラリ、ベンチマークページ、ブラウザデモとともに、Hugging Face上でTinyASRモデルを公開。 [1][2][3][4]
- 2026-12-29: TinyASRがGitHubおよびHugging Face上でライセンスをGPL-3.0からApache License 2.0へ変更。 [1][2]

## 出典

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (閲覧 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (閲覧 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (閲覧 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (閲覧 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). 公開 2023-10-17. https://arxiv.org/abs/2310.11230 (閲覧 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). 公開 2022-12-06. https://arxiv.org/abs/2212.04356 (閲覧 2026-12-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "TinyASR." 版 37f8b8ea, 2026-12-29. https://mimirwiki.com/ja/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/ja/wiki/tinyasr](https://mimirwiki.com/ja/wiki/tinyasr)
