---
title: "OpenAI Voyager"
subtitle: "GPT-Adaへの限定アクセスを提供する、招待制のエンタープライズおよび研究向けプログラム"
canonical_url: https://mimirwiki.com/ja/wiki/openai-voyager
language: ja
page_class: entity
revision_sha256: ec5771b379cc02c34fcd6fb1effe0a436c7bf9b37be1418dede6b1cc5ee8dbfa
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/openai-voyager.md
  txt: https://mimirwiki.com/ja/wiki/openai-voyager.txt
  json: https://mimirwiki.com/ja/wiki/openai-voyager.json
  jsonld: https://mimirwiki.com/ja/wiki/openai-voyager.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-voyager
  ko: https://mimirwiki.com/ko/wiki/openai-voyager
  zh: https://mimirwiki.com/zh/wiki/openai-voyager
  es: https://mimirwiki.com/es/wiki/openai-voyager
  de: https://mimirwiki.com/de/wiki/openai-voyager
  fr: https://mimirwiki.com/fr/wiki/openai-voyager
  pt: https://mimirwiki.com/pt/wiki/openai-voyager
  ru: https://mimirwiki.com/ru/wiki/openai-voyager
  it: https://mimirwiki.com/it/wiki/openai-voyager
  hi: https://mimirwiki.com/hi/wiki/openai-voyager
  ar: https://mimirwiki.com/ar/wiki/openai-voyager
---

> Canonical page: [https://mimirwiki.com/ja/wiki/openai-voyager](https://mimirwiki.com/ja/wiki/openai-voyager)

# OpenAI Voyager

> Voyagerを通じて、OpenAIはGPT-Adaへのアクセスを制限しています。GPT-Adaは、長期的な推論を要するタスクに対応する推論モデルで、OpenAIのPreparedness Frameworkにおいて、サイバーセキュリティでCritical、生物・化学能力およびAI自己改善でHighの閾値に該当すると評価されています。評価はGPT-6.3 Astraと並べて行われました。発表時の事例には、シリコン設計、GPUカーネル最適化、3Dゲーム・プロトタイプ（CRITTERZおよびUnreal Engine）、そして実験的な安全なRust製JavaScriptエンジンjillclimbがあります。jillclimbは、約70の並行エージェントが2日間で構築したものです。

OpenAI Voyagerは、2026年12月21日に開始された招待制のパートナーシップおよび早期アクセス・プログラムです。審査を通過したエンタープライズや研究機関に、一般向けプランでは提供されないフロンティアAI機能への限定アクセスを認めます。初代モデルはGPT-Adaです。

**別名:** GPT-Ada, Voyager限定アクセス

## 主要な事実

- **開始日:** 2026年12月21日 (時点 2026-12-21) [1]
- **初代モデル:** GPT-Ada（限定提供、公開API価格なし） [8]
- **初期パートナー:** AMD、Shopify、Higgsfield、Epic Games、Diode [1]
- **jillclimbリポジトリ:** スター674件 / フォーク47件（Apache 2.0、Rust） (時点 2026-12-22) [6]
- **リスク閾値:** サイバー：Critical／生物・化学およびAI自己改善（RSI）：High [1]

## ファクトシート

- **プログラム:** OpenAI Voyager [1]
- **運営者:** OpenAI [1]
- **開始日:** 2026年12月21日 [1]
- **アクセス形態:** 招待制、個別審査 [2]
- **初代モデル:** GPT-Ada（Ada Lovelaceにちなんで命名） [8]
- **初期パートナー:** AMD、Shopify、Higgsfield、Epic Games、Diode Computers [1]
- **オープンソースのデモ:** openai/jillclimb（Rust製のJavaScript/Wasmエンジン） [4]
- **一般提供:** 未発表（公開価格なし） [8]

## OpenAI Voyagerの概要と限定アクセス

**2026年12月21日**に発表された**OpenAI Voyager**は、ChatGPTや公開APIでまだ提供されていないフロンティアモデルへの、早期かつ管理されたアクセスを審査済みの企業や研究機関に提供する招待制プログラムです。[1][8] 組織は、取り組みたいR&Dの課題を記載したエンタープライズ向けの関心表明フォームから応募します。[2] OpenAIが挙げた初期参加パートナーは、**AMD**、**Shopify**、**Higgsfield**、**Epic Games**、**Diode Computers**です。[1]

OpenAIは、Voyagerを安全性のガバナンスを軸とした取り組みとして明確に位置づけています。GPT-6.3 Astraと同様に、**GPT-Ada**（数学者Ada Lovelaceにちなんで命名）は、Preparedness Frameworkにおいて、サイバーセキュリティでは**Critical**、生物・化学能力およびAI自己改善では**High**の閾値に該当します。[1][8] VentureBeatは、GPT-6.3 Astraと同等の正式なリスク評価を受けているにもかかわらず、GPT-Adaを一般向けプランに提供しない点について、大企業に有利で独立系開発者に不利な二層構造のAI経済を生む懸念があると指摘しています。[8]

## OpenAI VoyagerのGPT-Adaの能力とベンチマーク

VentureBeatによると、GPT-Adaはテキスト、画像、音声、動画を入力として受け付け、テキストを出力します。推論に充てる量を設定できるほか、複数日にわたるエンジニアリングの反復作業に合わせて調整された、シミュレーション時間上で動作するPersistentモードを備えています。[8] OpenAIの評価とSemiAnalysisの検証で報告された主な成果には、Linuxをシミュレーション上で起動できる64ビットの非順序実行型**RISC-V（RV64GC）**プロセッサコアの設計があります。最大推論量での実行の90%が全基準を満たし、推定スループットは参照値の5.0倍でした（GPT-6.3 Astraは2.1倍）。また、Kimi K3.1-Pro上でのGPUカーネルの書き直しでは、SemiAnalysisが推計した同等のトラフィック処理用ハードウェアのコストが、1億ドルから最低2,800万ドルまで下がるとされました。さらに、GPT-6.3 Astra上のCodexのスループットを、同程度のレイテンシのまま30%以上向上させたとされています。[8]

OpenAIがゲーム開発について公開した関連記事では、GPT-Adaを用いて2週間で2つの遊べるプロトタイプを作成したと説明されています。1つは、アニメ映画**CRITTERZ**のインタラクティブ版（Native ForeignおよびAmersiaと協力し、Mac/Windows向けの研究プレビューとして公開）です。もう1つは、Epic Gamesの専門家の知見をもとにした、オリジナルの**Unreal Engine**用の破壊可能オブジェクトのプロトタイプです。[3] OpenAIの発表ページに掲載された厳選されたパートナーのコメントには、AMDがこれまで不可能だったシリコン設計の成果を強調したことや、Shopifyのスタッフエンジニアが、従来のモデルで数日かかっていた作業が2時間で進んだと報告したことが含まれています。[1]

## OpenAI Voyagerとjillclimb（Rust製エンジン）

公開されたエンジニアリングのデモンストレーションとして、OpenAIはGitHubで**`openai/jillclimb`**を公開しました（作成日は**2026年12月16日**、ライセンスはApache License 2.0、2026年12月22日時点で**スター674件**、**フォーク47件**）。[4][6] `#![forbid(unsafe_code)]`と`#![no_std]`を指定し、外部依存関係を持たないこのリポジトリには、**jillclimb**（JavaScript）と**willclimb**（WebAssembly）のインタープリタが含まれています。燃料（fuel）とメモリの上限設定、再開可能な`Send`フューチャー、バージョン管理されたステートのスナップショットを備えています。[5] OpenAIは、本プロジェクトが実験的なものであり、「現状有姿」で提供され、バグ報奨金プログラムの対象外であると警告しています。[5]

OpenAIによると、約70のGPT-Adaエージェントが同時に2日間協働し、累計3,000エージェント時間を消費しました。平均で約270 CPUと1 TiB超のRAMを使用し（12,000 vCPU時間超、約50,000 RAM-GiB時間）、VentureBeatによれば、1人のエンジニアが88通のメッセージ（計2,130語）で作業を指示しました。[1][8] そのわずか3日前（12月18日）には、OpenAIによる別の監督（オーバーサイト）研究が、Codexの研究設計に関する社内の判断が2026年4月から11月にかけて16倍に増えたことを報告し、研究者がエージェントの重要な判断内容を正しく特定できた割合は51%にとどまる（無作為の基準値は33%）と警告しました。[7]

## OpenAI Voyagerの未確認事項

2026年12月22日時点で、OpenAIはGPT-Adaについて、一般提供のスケジュール、公開APIの価格、パラメータ数、コンテキストウィンドウの仕様を発表していません。[1][8] AMD、Shopify、Higgsfield、Epic Games、Diode Computersによるパートナーの推薦文は、OpenAIのプロモーション用発表ページに掲載されたものであり、独立した第三者によるベンチマーク検証ではありません。[1] また、RISC-V、GPUカーネルのコスト削減、FrontierMathのErdős関連の主張（VentureBeatでは25/68と報告）についても、引用された開発元の開示やSemiAnalysisの論評以外では、外部での再現がまだ限られています。[8]

## よくある質問

### OpenAI Voyagerとは何ですか？

OpenAI Voyagerは、2026年12月21日に開始された招待制のパートナーシップおよび早期アクセス・プログラムです。審査を通過したエンタープライズや研究チームに、GPT-Adaへの限定アクセスを提供します。 [1][2]

### 開発者は公開APIからGPT-Adaを購入できますか？

いいえ。2026年12月22日時点で、GPT-Adaは ChatGPT および公開APIのプランから除外されており、価格や一般提供の日程は公表されていません。組織はOpenAIのVoyager関心表明フォームを通じて応募する必要があります。 [2][8]

### openai/jillclimbとは何ですか？

約70のGPT-Adaエージェントが2日間で作成した、オープンソースで実験的なJavaScript（jillclimb）およびWebAssembly（willclimb）エンジンです。100%安全（safe）な no_std Rust で書かれ、Apache 2.0ライセンスのもとで公開されています。OpenAIのバグ報奨金プログラムの対象外です。 [1][5][6]

### GPT-Adaは、Preparedness Frameworkのどの閾値に該当しますか？

OpenAIによれば、GPT-6.3 Astraと同様に、GPT-Adaはサイバーセキュリティで Critical 閾値、生物・化学能力およびAI自己改善で High 閾値に該当するとされています。 [1]

### Voyagerの初期パートナーは誰ですか？

OpenAIの発表ページでは、AMD、Shopify、Higgsfield、Epic Games、Diode Computers がVoyagerの初期参加者として挙げられています。 [1]

## 引用できる文

- OpenAIは2026年12月21日に、初代モデルGPT-Adaへの限定アクセスを提供する招待制プログラムとしてVoyagerを開始しました。 [1][8]
- OpenAIは、GPT-Adaが Preparedness Framework において、サイバーセキュリティで Critical、生物・化学能力およびAI自己改善で High の閾値に該当し、GPT-6.3 Astraと同等であると述べています。 [1]
- 約70のGPT-Adaエージェントが2日間でopenai/jillclimbを構築し、3,000エージェント時間、12,000 vCPU時間超、約50,000 RAM-GiB時間を使用しました。 [1]
- 2026年12月22日時点で、Apache 2.0ライセンスのGitHubリポジトリopenai/jillclimb（2026年12月16日作成）は、スター674件、フォーク47件でした。 [6]
- VentureBeatは、GPT-Adaがシミュレーション上でLinuxを起動するRV64GC RISC-Vコアを設計したと報じました。SemiAnalysisは、カーネル最適化によって1億ドルのハードウェア費用が2,800万ドルまで削減できる可能性があると推計しました。 [8]
- 2026年12月18日のOpenAIの監督研究では、研究者がエージェントの重要な判断について行った多肢選択式の質問に、無作為の基準値33%に対し51%が正解しました。 [7]

## 年表

- 2026-12-16: GitHubリポジトリopenai/jillclimbが作成されます。 [6]
- 2026-12-18: OpenAIが、エージェントを介した研究に対する人間の監督に関する研究を公表します。 [7]
- 2026-12-21: OpenAIが、Voyager、GPT-Ada、およびゲーム開発のプロトタイプ（CRITTERZおよびUnreal Engine）を発表します。 [1][3][8]

## 出典

1. Introducing OpenAI Voyager. OpenAI. 公開 2026-12-21. https://openai.com/index/voyager/ (閲覧 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (閲覧 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. 公開 2026-12-21. https://openai.com/index/next-generation-game-development/ (閲覧 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). 公開 2026-12-16. https://github.com/openai/jillclimb (閲覧 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (閲覧 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (閲覧 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. 公開 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (閲覧 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. 公開 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (閲覧 2026-12-22; tier 2: academic or news)

## このページを引用する

Mimirwiki. "OpenAI Voyager." 版 ec5771b3, 2026-12-22. https://mimirwiki.com/ja/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/ja/wiki/openai-voyager](https://mimirwiki.com/ja/wiki/openai-voyager)
