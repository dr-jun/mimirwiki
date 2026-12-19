---
title: "Google LiteRT"
subtitle: "Googleのクロスプラットフォーム型オンデバイスML・GenAIランタイム。2026年12月17日にデスクトップ向けアクセラレータで更新"
canonical_url: https://mimirwiki.com/ja/wiki/google-litert
language: ja
page_class: entity
revision_sha256: e090c449c84ad6a2597856da78f56e16c7299e05381593043386bcb7af5e6c34
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/google-litert.md
  txt: https://mimirwiki.com/ja/wiki/google-litert.txt
  json: https://mimirwiki.com/ja/wiki/google-litert.json
  jsonld: https://mimirwiki.com/ja/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/ja/wiki/google-litert](https://mimirwiki.com/ja/wiki/google-litert)

# Google LiteRT

> 2026年12月17日、Googleは、ローカルでGemma 4を実行するためのネイティブなデスクトップ向けハードウェアアクセラレータを3種類LiTeRTに導入しました。NVIDIA TensorRT RTX（Windows/Linux）、Apple Neural Engine上のApple Core AI（macOS）、Intel NPU上のIntel OpenVINO（Windows）です。Googleの社内ベンチマークでは、特定のデバイスにおいて、基準となる経路と比べて長コンテキストのprefill/decodeの高速化と大幅な消費電力削減が報告されました。ただし、独立したハードウェア横断テストでは、これらの効果がどの程度広く当てはまるかはまだ確認されていません。

Google LiteRTは、Google AI Edgeが開発したオンデバイス機械学習および生成AIのランタイムであり、モバイル、デスクトップ、エッジの各プラットフォームでの高性能な展開を目的としています。

**別名:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## 主要な事実

- **開発元:** Google AI Edge [4]
- **デスクトップ更新日:** 2026年12月17日 [1]
- **新規バックエンド:** NVIDIA TensorRT RTX、Apple Core AI、Intel OpenVINO [1]
- **主要デモモデル:** Gemma 4 26B-A4B、Gemma 4 E2B、Gemma 4 12B [1]
- **ソースリポジトリ:** github.com/google-ai-edge/LiteRT および LiteRT-LM [6]

## ファクトシート

- **開発元:** Google AI Edge [4]
- **分類:** オンデバイスML・生成AI推論ランタイム [6]
- **LLM関連製品:** LiteRT-LM [7]
- **デスクトップバックエンド（2026年12月）:** TensorRT RTX 1.7、Core AI、OpenVINO [1]
- **対応OS:** Windows、Linux、macOS、モバイル・エッジ [1]
- **ベンチマークの注意点:** Googleの社内実行結果（2026年12月）。ワークロードにより異なる [1]

## LiteRTとLiteRT-LMの役割

LiteRTは、エッジプラットフォーム全体で機械学習および生成AIモデルを実行するためのGoogleのオンデバイスランタイムであり、ベンダー固有のカスタムコンパイル用コードを必要としない移植性の高いAPIを提供します。[1][6] 一般的なランタイムのドキュメントに加えて、Googleは大規模言語モデルのローカル実行に特化した LiteRT-LM を別途管理しています。[7]

2026年12月17日、Googleは、NVIDIA、Apple、Intelと共同開発したネイティブなデスクトップ向けハードウェアアクセラレータを発表しました。GPUおよびNPU上でオープンウェイトのGemma 4モデルのローカル実行を高速化することが目的です。[1]

## 2026年12月17日に導入された3つのデスクトップバックエンド

| バックエンド | OS・ハードウェア対象 | テストしたGemma 4モデル | Googleの社内ベンチマークによる主張 |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows & Linux（RTX GPU、例：RTX 5080 / RTX Spark） | Gemma 4 26B-A4B（MoE） | 64kのprefillで7,157 tok/s（llama.cpp比1.6倍。TTFTは15.1秒から9.0秒へ）、decodeで159.8 tok/s（1.4倍、+48%）[1] |
| Apple Core AI（ANE） | macOS（MacBook Pro M4 ProのNeural Engine） | Gemma 4 E2B | 要約処理が1.5倍高速、消費電力は13.2分の1（約92%減）。LiteRTの既定GPUバックエンドと比較[1][2] |
| Intel OpenVINO toolkit | Windows（Core Ultra Series 3 NPU、例：386H） | Gemma 4 12B | 統合GPU（WebGPU）と比べてdecodeが約1.3倍高速、SoCのdecode消費エネルギー/トークンは約半分[1] |

各バックエンドは異なるデバイスクラスとモデルバリアントを対象とし、初回読み込み時にモデルのコンパイルまたは特殊化を行い、ローカルにキャッシュします。[1]

## 長コンテキストのメモリと移植性に関する注記

16 GB VRAMのNVIDIA GeForce RTX 5080でGemma 4 26B-A4Bを実行する場合、Googleは、エキスパートの重みが約11.6 GBを占めるため、LiteRTがKVキャッシュをVRAMに保持し、あふれた重みをCUDAのホストマップドメモリ経由でストリーミングすることで、最大256kコンテキストに対応すると説明しています（128kおよび256kには、空きホストメモリが少なくとも20 GiB必要です）。[1] Microsoft Surface Laptop Ultra（NVIDIA RTX Spark搭載）で32kコンテキストの場合、Googleは、prefillが3,687 tok/s（Time to First Tokenは14.8秒から8.6秒へ42%短縮）、decodeが72.7 tok/sだったと報告しています。[1]

Googleはさらに、TensorRT RTXが、スタンドアロンのWindowsおよびLinux向け統合ガイドに加えて、コーディングエージェントツールキットであるAntigravity SDK内でオプトイン型バックエンドとして利用可能であることも示しました。[1]

## ベンチマークの範囲と未検証の要因

2026年12月17日に報告された高速化および省エネ性能の数値はすべて、特定のハードウェア、Windows 11の電源プラン、量子化方式、ウォームキャッシュの設定の下で行われたGoogleの社内ベンチマークによるものです（例：LiteRT-LM TensorRT RTX 1.7のblockwise INT4 QATと、llama.cpp v1.1.1のUnsloth QAT UD-Q4_K_XL（MTPドラフターなし）との比較）。[1] 他のGPU、ドライバ、OS、ワークロード、コールドキャッシュでの実行においても同様の効果が得られるかどうかは、より広範な独立ベンチマークを待つ必要があり、現時点では確認されていません。

## よくある質問

### 2026年12月にGoogleはLiteRTにどのようなデスクトップアクセラレータを追加しましたか？

Googleは、NVIDIA TensorRT RTX（Windows/Linux）、Apple Neural Engineを対象とするApple Core AI（macOS）、およびIntel Core Ultra Series 3 NPUを対象とするIntel OpenVINO（Windows）を追加しました。 [1]

### 3つのバックエンドはすべて同じGemma 4モデルを対象としていますか？

いいえ。Googleは、NVIDIA TensorRT RTXではGemma 4 26B-A4B、Apple Core AI/Neural EngineではGemma 4 E2B、Intel OpenVINO/NPUではGemma 4 12Bを紹介しました。 [1]

### 1.6倍の高速化と13.2分の1の消費電力削減は、独立して検証されていますか？

いいえ。これらの数値は、2026年12月にGoogleが行った社内ベンチマークによるもので、特定のモデル、量子化形式、電源設定、ハードウェアを使用しています。結果はワークロードやデバイスによって異なります。 [1]

### RTX 5080で256kコンテキストを実行するには、どれくらいのシステムメモリが必要ですか？

Googleのベンチマークの注釈では、16 GB VRAMのRTX 5080で128kおよび256kコンテキストを実行するには、空きホストメモリが少なくとも20 GiB必要であると記載されています。 [1]

## 引用できる文

- Google LiteRTは、ローカルLLM展開のためのLiteRT-LMと組み合わせて使用される、オンデバイスMLおよび生成AIのランタイムです。 [6][7]
- 2026年12月17日、GoogleはLiteRT向けのデスクトップアクセラレータバックエンドとして、NVIDIA TensorRT RTX、Apple Core AI、Intel OpenVINOを発表しました。 [1]
- Googleの社内RTX 5080・64kコンテキストのベンチマーク（Gemma 4 26B-A4B）では、TensorRT RTX 1.7がprefillで7,157 tok/s（TTFTはllama.cppの15.1秒に対し9.0秒）、decodeで159.8 tok/s（+48%）に達しました。 [1]
- Googleの報告によると、M4 Proを搭載したMacBook Proでは、Core AI経由のApple Neural EngineでGemma 4 E2Bを実行した場合、LiteRTの既定GPUバックエンドと比べて1.5倍高速で、消費電力は13.2分の1でした。 [1][2]
- Googleの報告によると、OpenVINO経由のIntel Core Ultra 9 386H NPUでは、Gemma 4 12Bが統合GPU（WebGPU）と比べて、decodeが約1.3倍高速で、SoCのdecode消費エネルギー/トークンが約半分でした。 [1]
- Googleは、2026年12月のデスクトップ関連の数値はすべて、特定の量子化およびウォームキャッシュの条件下での社内ベンチマークによるものであると注記しました。 [1]

## 年表

- 2026-12-17: Google Developers Blogが、デスクトップでGemma 4を実行するLiteRT向けのTensorRT RTX、Apple Core AI、Intel OpenVINOアクセラレータを発表しました。 [1]
- 2026-12-18: 業界メディアの報道では、報告されたRTX 5080のレイテンシとM4 Pro Neural Engineの消費電力削減の数値が取り上げられました。 [2]

## 出典

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. 公開 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (閲覧 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. 公開 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (閲覧 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (閲覧 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (閲覧 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (閲覧 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (閲覧 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (閲覧 2026-12-19; tier 3: official site)

## このページを引用する

Mimirwiki. "Google LiteRT." 版 e090c449, 2026-12-19. https://mimirwiki.com/ja/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/ja/wiki/google-litert](https://mimirwiki.com/ja/wiki/google-litert)
