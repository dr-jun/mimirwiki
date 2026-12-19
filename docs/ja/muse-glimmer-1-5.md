---
title: "Muse Glimmer 1.5"
subtitle: "Metaが公開した、ローカルでのエージェント型およびコーディングのワークフロー向けに構築された、Apache 2.0ライセンスの300億パラメータのオープンウェイト・マルチモーダルモデル"
canonical_url: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
language: ja
page_class: entity
revision_sha256: 7c0320288e9412c20efa6834c25dc6b50f870f00792b88defe0502ebf598b262
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/ja/wiki/muse-glimmer-1-5](https://mimirwiki.com/ja/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Metaは、Muse Glimmer 1.5をHugging Faceとdev.meta.aiで公開しました。提供物は、BF16の完全精度版（59.6 GB）、量子化を考慮して訓練された4ビット版チェックポイント（GGUF、NVFP4、INT4）、ExecuTorch向けエクスポート、DFlash-2の投機的デコード用ドラフター、そしてオープンソースの推論エンジンmuse-inferenceです。テキスト、画像、動画を入力として受け付け、推論の労力レベルをlowからxhighまで調整できます。4ビットKVキャッシュ量子化を用いると、32 GBのRAMで100万トークンのコンテキストウィンドウに収まります。ただし、多様な一般消費者向けマシンでの実際の速度は、より広範な第三者による検証を待つ必要があります。

Muse Glimmer 1.5は、Metaが2026年12月18日に公開した、Apache 2.0ライセンスで提供される300億パラメータの高密度（dense）オープンウェイト・マルチモーダル言語モデルです。一般消費者向けハードウェア上で、ローカルでのコーディングや多段階のエージェント型ワークフローを実行することを想定しています。

**別名:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## 主要な事実

- **公開日:** 2026年12月18日 [1]
- **アーキテクチャと規模:** 300億パラメータの高密度マルチモーダル（テキスト、画像、動画） [1]
- **ライセンス:** Apache 2.0（オープンウェイト） [1]
- **コンテキストとメモリ:** 100万トークン、約21.8〜22.1 GiB（重み＋4ビットKVキャッシュ） [1]
- **ローカル実行環境:** muse-inference、llama.cpp、ExecuTorch、vLLM、SGLang [1]

## ファクトシート

- **開発元:** Meta [1]
- **公開日:** 2026年12月18日 [1]
- **パラメータ数:** 300億（高密度） [1]
- **モダリティ:** テキスト、画像、動画の入力 [8]
- **ライセンス:** Apache 2.0 [1]
- **量子化形式:** BF16、GGUF Q4_K、NVFP4、INT4、ExecuTorch [8]
- **投機的デコード用ドラフター:** DFlash-2（アシスタント用チェックポイント） [8]

## モデル設計とリリース範囲

2026年12月18日に公開されたMuse Glimmer 1.5は、Muse Glimmer 1.0と同じ300億パラメータの高密度アーキテクチャを維持しつつ、コーディング、推論、多段階のエージェント機能を大幅に向上させています。[1][6] ネイティブでテキスト、画像、動画の入力に対応し、推論の労力レベルを`low`から`xhigh`まで調整できます。また、Muse Glimmer 1.0とのスキャフォールドおよびハーネスの互換性も維持しています。[1][8]

Metaは、重みを寛容なApache 2.0ライセンスのもとで、Hugging Faceと`dev.meta.ai`で公開しました。あわせて、PyTorch、ExecuTorch、Helion上に構築されたオープンソースのローカル推論エンジン`muse-inference`も提供しています。[1] Metaによると、本モデルはMeta Superintelligence Scaling Frameworkのもとで評価され、公開前にリリース基準を満たしたとのことです。[1]

## 配布形式とハードウェアのメモリ要件

Metaは、開発者がランタイムとGPUに合った形式を選べるよう、Muse Glimmer 1.5コレクションに8つのリポジトリを公開しています。[8]

| チェックポイント | 形式 | サイズ（モデル＋DFlash-2ドラフター） | 主な用途 |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF（`Q4_K` ＋ `mmproj`） | 17.4 GB ＋ 1.9 GB | Apple Silicon、CPU、AMD/Intel、Blackwell以前のGPUでの`llama.cpp` [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | NVIDIA ModelOpt safetensors | 17.4 GB ＋ 1.9 GB | Blackwell以降のNVIDIA GPUでの`SGLang`/`vLLM` [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | パック済みINT4 safetensors | 16.0 GB ＋ 1.8 GB | エンジン開発者やカスタム変換ツールの作成者向け（標準の直接読み込みには非対応） [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | ExecuTorchエクスポート | ターゲットにより異なる | `muse-inference`によるローカル展開 [8] |
| `Muse-Glimmer-1.5-30B` | BF16 safetensors | 59.6 GB ＋ 5.5 GB | 完全精度での研究およびファインチューニング [2][8] |

Metaの量子化表によると、100万トークンの4ビットKVキャッシュを含めた重みは、INT4では約22.1 GiB（16ベンチマークの平均精度低下2.0%）、NVFP4では約21.8 GiB（精度低下1.3%）を占めます。これには、実行時の計算バッファとアクティベーションバッファ（約2.5〜3.5 GiB）は含まれていません。[1] Metaは、24 GiBのGPUでは512Kのコンテキストに対応し、ビジョンエンコーダーをCPUにオフロードすれば1Mのコンテキストに対応できるとしています。また、32 GBのRAMがあれば1Mのコンテキスト全体を収容できると述べています。[1]

## 公表されたベンチマークスコア

`xhigh`の推論設定において、Metaは、エージェント、コーディング、マルチモーダル、多言語の評価で、Muse Glimmer 1.0（`high`）に比べて大幅な向上を報告しています。[1][6]

| ベンチマーク | Muse Glimmer 1.5（`xhigh`） | Muse Glimmer 1.0（`high`） | Qwen4-35B-A3B（`xhigh`） |
| --- | --- | --- | --- |
| DeepSWE v1.1（コーディング） | 74.1 | 4.4 | 63.0 |
| Terminal-Bench 4.1-AA | 34.9 | 0.5 | 21.2 |
| FrontierCode-AA 2.0 | 26.2 | 1.3 | 16.1 |
| AutomationBench-AA | 65.0 | 6.8 | 57.9 |
| Agents' Last Exam v1.1 | 39.7 | 13.2 | 28.9 |
| AA-Briefcase v1.1（Elo） | 1,547 | 480 | 1,485 |
| OSWorld v2.1（マルチモーダル） | 32.1 | 1.9 | 17.2 |
| VideoMME v2 | 66.0 | 52.3 | 62.8 |

Metaの評価方法に関する注記によると、第三者モデルは各提供元向けに個別調整されていない共通設定で評価されており、提供元が最適化した性能は反映されていない可能性があります。[7] Artificial Analysisの公表しているIntelligence Indexについて、Metaのブログはv5.0.2のスコア（88.65Mの出力トークンで34）を引用しています。一方、TestingCatalogは、Artificial Analysisがv5.1で報告したスコア31を引用しています。[1][6]

## スループットに関する主張と未検証の制約

Metaは、NVIDIA RTX 5090（NVFP4およびINT4）、A100、AMD MI300X、Apple M5 Maxにおけるプリフィルおよびデコードのスループット曲線を公開しました。RTX 5090（NVFP4）は、入力128トークンでデコード258.6 tok/s、入力2Kトークンでプリフィル12.9K tok/sに達しています。[1] ただし、Metaの`GETTING_STARTED.md`は、推論エンジン全体でのアップストリームのサポートはドラフトのプルリクエストを通じてまだ進行中であり、それらの変更がマージされるまでは最適な速度を期待すべきでないと注意しています。[8]

実際の速度、継続的なメモリ使用量、ツール使用時の信頼性については、多様な一般消費者向けノートPC、旧型GPU、CPUのみの環境で、Metaの公表したベンチマーク以外では依然として検証されていません。

## よくある質問

### Muse Glimmer 1.5はどのライセンスを使用していますか？

Metaは、Muse Glimmer 1.5をApache 2.0のオープンウェイト・ライセンスで公開しました。 [1][6]

### 一般ユーザーはどのHugging Faceチェックポイントを選ぶべきですか？

Metaは、Apple Silicon、CPU、AMD/Intel、Blackwell以前のGPUでllama.cppを使う場合はMuse-Glimmer-1.5-30B-GGUF（17.4 GB＋バンドル済みドラフター1.9 GB）を推奨しています。また、Blackwell以降のNVIDIA GPUでSGLangまたはvLLMを使う場合はNVFP4を推奨しています。INT4チェックポイントは、エンジン開発者やカスタム変換ツールの作成者向けです。 [3][4][5][8]

### 100万トークンのコンテキストにはどれくらいのメモリが必要ですか？

4ビットKVキャッシュ量子化を用いると、100万トークンのKVキャッシュを含む重みは、NVFP4で約21.8 GiB、INT4で約22.1 GiBになります。これには、実行時バッファ（約2.5〜3.5 GiB）は含まれません。Metaは、32 GBのRAMで1Mのコンテキストに対応できるとしています。また、24 GiBのGPUでは512Kのコンテキストに対応し、ビジョンエンコーダーをCPUにオフロードすれば1Mのコンテキストに対応できるとしています。 [1]

### 独立したハードウェアベンチマークはすでに利用可能ですか？

公開時点のこれらの情報源には、まだありません。Metaも、推論エンジンへの統合は進行中であり、それらの変更が反映されれば速度が向上する可能性があると注記しています。 [8]

## 引用できる文

- 2026年12月18日、Metaは300億パラメータの高密度マルチモーダルモデル（テキスト、画像、動画）であるMuse Glimmer 1.5を、Apache 2.0ライセンスのもとで公開した。 [1][8]
- Metaは5つの主要バリアントを配布している。BF16（59.6 GB）、GGUF Q4_K（17.4 GB）、NVFP4（17.4 GB）、パック済みINT4（16.0 GB）、ExecuTorchであり、いずれもDFlash-2の投機的デコード用ドラフターと組み合わされている。 [2][3][4][5][8]
- 4ビットKVキャッシュ量子化を用いると、100万トークンのコンテキストを含む重みは、NVFP4で約21.8 GiB（精度低下1.3%）、INT4で約22.1 GiB（精度低下2.0%）となる。これには、約2.5〜3.5 GiBの実行時バッファは含まれない。 [1]
- xhighの推論労力レベルで、Metaは DeepSWE v1.1 で74.1、Terminal-Bench 4.1-AA で34.9、AutomationBench-AA で65.0を報告している。 [1]
- Metaの評価方法に関する注記では、第三者のベースラインは各提供元向けに個別調整されていない共通設定を用いたとされている。 [7]
- Metaは GETTING_STARTED.md で、推論エンジンのアップストリームサポートはまだ進行中であり、最適な速度はまだ期待すべきではないと注意している。 [8]

## 年表

- 2026-12-04: Metaは、リリース比較チャートで使用したArtificial Analysis Intelligence Index v5.0.2のスコアを取得した。 [7]
- 2026-12-18: Metaは、Muse Glimmer 1.5の重み（BF16、GGUF、NVFP4、INT4、ExecuTorch）、DFlash-2ドラフター、muse-inferenceを、Apache 2.0ライセンスのもとで公開した。 [1][2][8]

## 出典

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. 公開 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (閲覧 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). 公開 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (閲覧 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). 公開 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (閲覧 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). 公開 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (閲覧 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). 公開 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (閲覧 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. 公開 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (閲覧 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (閲覧 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). 公開 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (閲覧 2026-12-19; tier 3: official site)

## このページを引用する

Mimirwiki. "Muse Glimmer 1.5." 版 7c032028, 2026-12-19. https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/ja/wiki/muse-glimmer-1-5](https://mimirwiki.com/ja/wiki/muse-glimmer-1-5)
