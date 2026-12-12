---
title: "Kanana-2-o-1.3b"
subtitle: "テキスト・画像・音声を処理し、テキストで応答するカカオの小型オンデバイス向けオムニモーダルAIモデル"
canonical_url: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
language: ja
page_class: entity
revision_sha256: 686002ede72f526efa2026f609557ae7c1285b7ef756f990fa1975fbab9c7ca5
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/kanana-2-o-1-3b
  ko: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
  zh: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
  es: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
  de: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
  fr: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
  pt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  it: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b](https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b)

# Kanana-2-o-1.3b

> Kanana-2-o-1.3bは、カカオが2026年12月11日に、4ビット量子化版のW4A16と投機的デコーディング用のドラフトモデルDFlash2とともに公開した、軽量なオンデバイス向けオムニモーダルモデルである。カカオの12億9000万パラメータの言語モデルに小型の画像・音声エンコーダーを組み合わせ、総パラメータ数は15億3000万。韓国語・英語のストリーミング文字起こしと翻訳、最大7人・20分の音声の話者分離、ツール呼び出しに対応し、Kanana Open Licenseの下で配布される。

Kanana-2-o-1.3bは、カカオが2026年12月11日にKanana Open Licenseの下でHugging Faceに公開した、小型のオンデバイス向けオムニモーダルAIモデルである。言語・画像・音声の各構成要素を合わせて約15億3000万のパラメータを持ち、韓国語と英語に対応する。テキスト・画像・音声を組み合わせて入力でき、テキストを出力する。

**別名:** kanana-2-o-1.3b, Kakao Kanana-2-o-1.3b

## 主要な事実

- **開発元:** カカオ（Kakao Corp.） [1]
- **公開日:** 2026年12月11日（Hugging Face） [1]
- **総パラメータ数:** 15億3000万（12億9000万のLLM＋画像・音声エンコーダー） [3]
- **モダリティ:** 入力はテキスト・画像・音声、出力はテキスト [3]
- **ライセンス:** Kanana Open License（条件付きで商用利用可） [4]

## ファクトシート

- **モデル名:** Kanana-2-o-1.3b [3]
- **開発元:** カカオ（Kakao Corp.） [1]
- **公開日:** 2026年12月11日 [1]
- **対応言語:** 韓国語、英語 [3]
- **総パラメータ数:** 15億3000万（LLMは12億9000万、エンコーダーは2億3850万） [3]
- **公開版:** 基本版（BF16）、W4A16（4ビット）、DFlash2ドラフトモデル [1]
- **複数話者の自動音声認識:** 最大7人、最長20分 [3]
- **ライセンス:** Kanana Open License（2025年7月17日付） [4]
- **リポジトリ:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## Kanana-2-o-1.3bのアーキテクチャと公開版

カカオは2026年10月のif(kakao)26でロードマップを示し、同年10月に画像エンコーダー、12月に音声エンコーダーをそれぞれ単体で公開した後、12月11日にHugging FaceでKanana-2-o-1.3bを公開した。[1][2][3] このモデルは、写真や音声の録音データを外部サーバーへ送信せず、スマートフォンや計算資源に制約のある端末上で動作するよう設計されている。5つのモジュールで構成され、総パラメータ数は15億3000万である。[1][3]

| 構成要素 | モジュール名 | パラメータ数 |
| --- | --- | --- |
| 言語モデル | kanana-2-1.3b-instruct | 12億9000万 |
| 画像エンコーダー | kanana-2-vision-encoder-tiny | 9870万 |
| 画像プロジェクター | 2×2パッチ結合器（MLP） | 680万 |
| 音声エンコーダー | kanana-2-audio-encoder-tiny | 1億2200万 |
| 音声プロジェクター | 1-D C-Abstractor | 1100万 |
| 合計 | Kanana-2-o-1.3b | 15億3000万 |

カカオは基本版のBF16重みとともに、メモリ使用量を約3分の1に抑える4ビット量子化ブランチ（`w4a16`）と、投機的デコーディング用のドラフトモデルで生成を高速化する補助ブランチ（`dflash2`）を公開した。[1][3][5][6]

## Kanana-2-o-1.3bのオムニモーダル処理と音声機能

Kanana-2-o-1.3bは、1回のリクエストでテキスト・画像・音声をまとめて処理し、韓国語または英語でテキストの応答を生成する。[1][3] たとえば、掲示物の写真を提示しながら音声で質問すると、モデルは写真と質問をあわせて解釈できる。音声クリップについてテキストで指示を出すこともできる。[1][3]

Hugging Faceの公式モデルカードによると、Kanana-2-o-1.3bは、音声の入力中から短いまとまりごとにテキストを出力するストリーミング音声文字起こし（STT）と韓国語・英語間の翻訳に対応する。また、最大7人・最長20分の音声を対象に、話者ラベルとタイムスタンプを付ける複数話者の自動音声認識（ASR）にも対応する。テキストまたは音声での指示をもとに、OpenAIのツールインターフェースを通じて関数やツールを呼び出せる。[3] モデルはHugging Face Transformersで読み込み（`trust_remote_code=True`）、またはvLLMでデプロイできる。[3]

## Kanana-2-o-1.3bの評価結果と韓国語音声ベンチマーク

カカオは2026年12月11日の公開発表で、Kanana-2-o-1.3bを6分野・52件のベンチマークで評価したと報告した。同社の比較では、韓国語での画像理解の平均スコアは74.1で、NAVERのHyperCLOVAX-SEED-Omni-8Bを13.1ポイント上回った。韓国語音声理解の平均スコアは65.6で、KRAFTONのRaon-Speech-9Bを0.3ポイント上回った。[1]

公式モデルカードは、韓国語の音声評価に関する2本の論文を引用している。1本目はKVoiceBench、KOpenAudioBench、KMMAUを扱う論文（arXiv:2605.27984）で、韓国語の音声による質問応答（SpokenQA）と音声理解に関する計12,345件のサンプルを対象とする。2本目のKoALa-Bench（arXiv:2604.19782）はEMNLP 2026で発表され、韓国語音声の理解、忠実性、韓国文化や韓国の大学修学能力試験（CSAT）の聞き取り問題に関する計6つのタスクを扱う。[3][7][8]

## Kanana-2-o-1.3bのライセンス条件と未検証事項

Kanana-2-o-1.3bは、2025年7月17日付のKanana Open License Agreementに基づいて配布されている。この契約は、カカオの「Guidelines for Responsible AI」の遵守、既存の告知の保持、変更箇所の明示、関連するインターフェースまたは文書への「Powered by Kanana」の表示を条件に、モデルの使用・改変・再配布について、全世界で有効な非独占的かつロイヤルティ不要の限定ライセンスを付与する。[4] 第4.1条では、APIやクラウドサービスを通じて第三者にアクセスを提供または再販売する場合、第三者向けのシステムインテグレーションやオンプレミスのソリューションに組み込む場合、または第三者向けのオンデバイス製品に組み込んで提供または再販売する場合に、カカオとの別途の商用ライセンス契約を求めている。これらのケース以外では、第4.2条により、別途の商用ライセンスなしでモデルを用いて自社または自身のサービスを開発・運営できる。[4] カカオは生成物に対する権利を主張しない。[4]

2026年12月12日時点で、スマートフォンの機種ごとの推論速度・メモリ使用量・バッテリー消費量の独立した測定結果、長時間の録音や韓国語の地域方言に対する実環境での処理品質、個別のビジネスモデルにおける商用ライセンスの要否は未検証である。[1][3][4]

## よくある質問

### Kanana-2-o-1.3bはどのような入力と出力に対応していますか？

Kanana-2-o-1.3bは韓国語と英語に対応し、テキスト・画像・音声を個別に、または1回のリクエストに組み合わせて入力できる。出力はテキストである。文書や写真の内容理解、ストリーミングでの音声文字起こしと翻訳、複数話者の文字起こし、テキストまたは音声によるツール呼び出しに対応する。 [1][3]

### Kanana-2-o-1.3bは端末上で動かすためにどのような形で提供されていますか？

カカオは、15億3000万パラメータの基本版のBF16重みに加え、メモリ使用量を約3分の1に抑える4ビット量子化版のW4A16ブランチと、投機的デコーディングによる生成の高速化に使うDFlash2ドラフトモデルのブランチを公開した。 [1][5][6]

### Kanana-2-o-1.3bの複数話者の文字起こしには、どのような上限がありますか？

カカオの公式モデルカードによると、最大7人・最長20分の会話に対し、話者ラベルとタイムスタンプを付けた自動音声認識を行える。 [3]

### Kanana Open Licenseの下でKanana-2-o-1.3bを商用利用できますか？

条件付きで利用できる。第4.2条では、帰属表示と責任あるAI利用に関する規則を守れば、別途の商用ライセンスなしで自社または自身のサービスを開発・運営できる。APIやクラウド、システムインテグレーションやオンプレミスのソリューション、またはモデルを組み込んだオンデバイス製品を通じて第三者に提供または再販売する場合は、第4.1条によりカカオとの別途の商用ライセンス契約が必要となる。 [4]

### Kanana-2-o-1.3bの韓国語音声評価では、どのベンチマークが引用されていますか？

カカオは6分野・52件のベンチマークで評価を行い、韓国語での画像理解で74.1、韓国語音声理解で65.6を記録したと報告した。Hugging Faceのモデルカードでは、KVoiceBench、KOpenAudioBench、KMMAU（arXiv:2605.27984）およびKoALa-Bench（arXiv:2604.19782）を引用している。 [1][3][7][8]

## 引用できる文

- カカオは2026年12月11日、テキスト・画像・音声を入力として受け取り、テキストを生成するオンデバイス向けオムニモーダルモデルKanana-2-o-1.3bをHugging Faceで公開した。 [1][3]
- Kanana-2-o-1.3bは、12億9000万パラメータの言語モデルkanana-2-1.3b-instruct、小型の画像エンコーダー（9870万）と音声エンコーダー（1億2200万）、および各プロジェクターで構成され、総パラメータ数は15億3000万である。 [3]
- カカオは基本版のBF16重みとともに、メモリ使用量を約3分の1に抑える4ビット量子化版のW4A16ブランチと、投機的デコーディング用のDFlash2ドラフトモデルのブランチを公開した。 [1][5][6]
- Kanana-2-o-1.3bは韓国語・英語のストリーミング文字起こしと翻訳に加え、最大7人・最長20分の音声の話者分離に対応する。 [3]
- カカオが6分野・52件のベンチマークで行った評価で、Kanana-2-o-1.3bの平均スコアは韓国語での画像理解で74.1、韓国語音声理解で65.6だった。 [1]
- Kanana Open Licenseでは、自社または自身のサービスの運営に別途の商用ライセンスは不要である。API、クラウド、システムインテグレーション（SI）やオンプレミスのソリューション、またはモデルを組み込んだオンデバイス製品を通じて第三者にモデルを提供または再販売する場合は、カカオとの別途の商用ライセンス契約が必要となる。 [4]

## 年表

- 2025-07-17: カカオが、Kananaモデルの公開に適用されるKanana Open License Agreementの日付を定める。 [4]
- 2026-10: カカオがif(kakao)26でオムニモーダルモデルのオープンソース化に向けたロードマップの概要を示し、画像エンコーダーを公開する。 [1]
- 2026-12: カカオが統合型のオムニモーダルモデルに先立ち、音声エンコーダーを単体で公開する。 [1]
- 2026-12-11: カカオがHugging FaceでKanana-2-o-1.3b（BF16、W4A16、DFlash2の各ブランチ）を公開し、あわせて技術ブログ記事を掲載する。 [1][2][3]

## 出典

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. 公開 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (閲覧 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. 公開 2026-12-11. https://tech.kakao.com/posts/853 (閲覧 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). 公開 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (閲覧 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. 公開 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (閲覧 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). 公開 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (閲覧 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). 公開 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (閲覧 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. 公開 2026-05-27. https://arxiv.org/abs/2605.27984 (閲覧 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. 公開 2026-03-30. https://arxiv.org/abs/2604.19782 (閲覧 2026-12-12; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Kanana-2-o-1.3b." 版 686002ed, 2026-12-12. https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b](https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b)
