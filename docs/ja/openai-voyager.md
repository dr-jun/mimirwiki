---
title: "OpenAI Voyager"
subtitle: "GPT-Adaへの限定アクセスを提供する招待制のエンタープライズおよび研究向けプログラム"
canonical_url: https://mimirwiki.com/ja/wiki/openai-voyager
language: ja
page_class: entity
revision_sha256: 3eebdd3d50a29ec783d882f108a9dd0fd2b81c0e6e19f63faadad781846916be
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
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

> OpenAIはVoyagerを通じて、長期的な推論モデルであるGPT-Adaへのアクセスを制限している。同モデルはOpenAIのPreparedness Framework（準備フレームワーク）において、GPT-6.3 Astraと同様にサイバーセキュリティで「Critical（重大）」、生物・化学およびAI自己改善で「High（高）」の評価基準を満たしている。公開事例は、シリコン設計、GPUカーネルの最適化、プレイ可能なゲームプロトタイプ（12月21日）、実験的なRust製エンジン「jillclimb」、および「Animating worlds」における編集可能な3Dアニメーション研究（12月23日）に及ぶが、いずれも一般向けの価格や一般提供時期は発表されていない。

OpenAI Voyagerは、2026年12月21日に開始された招待制のパートナーシップおよび早期アクセスプログラムであり、審査を通過した企業や研究機関に対し、一般公開プランでは提供されていない最先端のAI機能への限定アクセス（ゲーテッドアクセス）を付与するものである。最初の対象モデルはGPT-Adaである。

**別名:** GPT-Ada, Voyager限定アクセス

## 主要な事実

- **開始日:** 2026年12月21日 (時点 2026-12-21) [1]
- **最新の公開事例:** Animating worlds（2026年12月23日、人間による支援あり） (時点 2026-12-23) [9]
- **最初のモデル:** GPT-Ada（限定公開、一般向けAPI価格なし） [8]
- **初期パートナー:** AMD、Shopify、Higgsfield、Epic Games、Diode [1]
- **jillclimbリポジトリ:** 674スター / 47フォーク（Apache 2.0、Rust） (時点 2026-12-22) [6]

## ファクトシート

- **プログラム名:** OpenAI Voyager [1]
- **運営:** OpenAI [1]
- **開始日:** 2026年12月21日 [1]
- **アクセス形態:** 招待制、個別審査 [2]
- **最初のモデル:** GPT-Ada（エイダ・ラブレースにちなんで命名） [8]
- **初期パートナー:** AMD、Shopify、Higgsfield、Epic Games、Diode Computers [1]
- **アニメーションプレビュー:** Animating worlds（2026年12月23日） [9]
- **オープンソースデモ:** openai/jillclimb（Rust製JS/Wasmエンジン） [4]
- **一般提供:** 未発表（一般向け価格なし） [8]

## OpenAI Voyagerの概要と限定アクセス

**2026年12月21日**に発表された**OpenAI Voyager**は、ChatGPTや一般向けAPIではまだ提供されていない最先端モデルへの早期かつ管理されたアクセスを、審査を通過した企業や研究機関に提供するために設計された招待制プログラムである。[1][8] 参加を希望する組織は、取り組みたい研究開発（R&D）課題を明記してエンタープライズ向け関心登録フォームから申請を行う。[2] OpenAIが紹介した第1弾のパートナーには、**AMD**、**Shopify**、**Higgsfield**、**Epic Games**、および**Diode Computers**が含まれる。[1]

OpenAIはVoyagerを安全性のガバナンスを軸に明確に位置づけている。GPT-6.3 Astraと同様に、**GPT-Ada**（数学者エイダ・ラブレース［Ada Lovelace］にちなんで命名）は、Preparedness Framework（準備フレームワーク）において、サイバーセキュリティで**Critical（重大）**の基準値に達し、生物・化学的機能およびAI自己改善で**High（高）**の基準値に達している。[1][8] VentureBeatは、正式なリスク評価がGPT-6.3 Astraと同等であるにもかかわらずGPT-Adaを一般向けプランから除外し続けることは、独立系開発者よりも大企業を優遇する「二極化したAI経済」への懸念を引き起こすと指摘した。[8]

## OpenAI VoyagerにおけるGPT-Adaの性能とベンチマーク

VentureBeatの報道によると、GPT-Adaはテキスト、画像、音声、動画の入力を受け付けてテキストを出力し、設定可能な推論予算（リーズニングバジェット）に加えて、数日間にわたるエンジニアリングの反復作業向けに調整されたシミュレーション時間ベースの「Persistent（持続）モード」で動作する。[8] OpenAIの評価およびSemiAnalysisの検証から報告された主な成果としては、シミュレーション上でLinuxを起動する64ビット・アウトオブオーダー実行**RISC-V（RV64GC）**プロセッサコアの設計（最大負荷での実行の90%が全基準を満たし、基準推定スループットの5.0倍を達成。GPT-6.3 Astraは2.1倍）、Kimi K3.1-Pro上のGPUカーネルの書き換え（SemiAnalysisは同等トラフィックのハードウェアコストが1億ドルから最小2,800万ドルまで低下すると試算）、およびGPT-6.3 Astra上でのCodexのスループットを同等のレイテンシで30%以上向上させたことが挙げられる。[8]

2026年12月21日付のゲーム開発に関する関連投稿では、OpenAIはGPT-Adaを用いて2週間で2つのプレイ可能なプロトタイプを構築したと説明した。1つはアニメーション映画**『CRITTERZ』**のインタラクティブ版（Native ForeignおよびAmersiaとの共同制作で、Mac/Windows向けリサーチプレビューとして公開）であり、もう1つはEpic Gamesの専門家の知見を取り入れた**Unreal Engine**製のオブジェクト破壊プロトタイプ（CellCogによれば名称は**『Bite Size Town』**）である。[3][11] OpenAIの公開ページに掲載されたパートナーのコメントでは、AMDがこれまで不可能だったシリコン設計の成果を強調し、Shopifyのスタッフエンジニアは従来のモデルで数日かかっていた作業を上回る進捗が2時間で得られたと報告している。[1]

## OpenAI VoyagerとRust製エンジン「jillclimb」

公開エンジニアリングデモとして、OpenAIはGitHub上で**`openai/jillclimb`**を公開した（**2026年12月16日**作成、Apache License 2.0、2026年12月22日時点で**674スター**および**47フォーク**）。[4][6] 外部依存関係を一切持たず、`#![forbid(unsafe_code)]`および`#![no_std]`で構築されたこのリポジトリには、実行コスト（fuel）およびメモリ予算、再開可能な`Send` Future、バージョン管理された状態スナップショット機能を備えた、**jillclimb**（JavaScript）と**willclimb**（WebAssembly）の両インタプリタが組み込まれている。[5] OpenAIは、これが実験的なものであり「現状有姿（as is）」で提供され、同社のバグ報奨金プログラムの対象外であると警告している。[5]

OpenAIによると、約**70個の同時稼働するGPT-Adaエージェント**が2日間にわたって協調作業を行い、累計**3,000エージェント時間**、平均約270 CPUおよび1 TiB超のRAM（12,000 vCPU時間超、約50,000 RAM-GiB時間）を消費した。VentureBeatによれば、この作業は1人のエンジニアが88件のメッセージを通じて送信した2,130語によって誘導されたという。[1][8] そのわずか3日前（12月18日）にOpenAIが発表した別の監督研究では、社内のCodexによる研究設計上の意思決定が4月から11月にかけて16倍に増加した一方で、重要な意思決定において研究者が自身のエージェントの行動を正しく特定できた割合はわずか51%（ランダムなベースラインは33%）にとどまったと警告されていた。[7]

## OpenAI Voyagerの「Animating worlds」プレビュー（2026年12月23日）

**2026年12月23日**、OpenAIは12月21日のゲーム開発事例とは別のリサーチプレビューとして**「Animating worlds」**を公開し、X（旧Twitter）に投稿された2分間の動画を添えた。[9][10] 同ページの冒頭には「これからご覧いただくものは、当社のVoyagerモデルの1つを使用して人間が制作したものです（What you are about to see was created by humans using one of our Voyager models）」という注記が明示されており、これらのシーンが単一プロンプトによる自動出力ではなく、人間とモデルの共同制作物として位置づけられている。[9][10] GPT-Adaは単に完成した平面的な動画クリップを返すのではなく、コードを記述してプロ仕様の3Dツールを操作し、アーティストが対話形式または手作業で修正できるよう、キャラクター、環境、ライティング、カメラパスを個別に編集可能な要素として構築する。[9][11]

同ページで紹介された短編アニメーション習作には、市場の露店からシロイワヤギの角へと赤いスカーフを運ぶ連続的な布の物理シミュレーション（Inven Globalによれば名称は「Provenance」、CellCogの報告では7,488個のシミュレーション点を使用）、ガラス表面の反射と屈折を伴う氷の都市の下で**900万個のグリッドセル**にわたって行われた水中海流シミュレーション（「Linea」）、重力・表面張力・風によるしなりを**0.14ミリメートル**の解像度でシミュレートした葉から滴り落ちる雨粒、錆びゆく機械の内部で**4種類のシミュレートされた繊維**を用いてモデル化された鳥の巣、そして落下する宇宙ステーション（「Fall」、GPT-Adaが**1,200万本以上のシミュレートされた光線経路**を計算して稲妻が雲を照らす様子や分離時のセイルの速度と回転を描画）が含まれる。[9][10][11] 別のシーケンスでは、夕暮れの渓谷と暴風雨から羽毛のトサカ、湾曲した角、目のクローズアップ、金属の鎧に至るまで、恐竜のシーンを**11段階の反復ステップ**で変化させているほか、音響習作（**「The Manta Express」**、30秒）では手動での微調整が可能な形で効果音を画面上のタイミングと物理挙動に合わせている。[9][10]

## OpenAI Voyagerに関する未確認事項

2026年12月24日時点で、OpenAIはGPT-Adaの一般提供スケジュール、一般向けAPIの価格、パラメータ数、コンテキストウィンドウの仕様を発表しておらず、Voyagerへの参加に関する公開の適格基準も確定させていない。[1][8][9] 12月21日のゲームプロトタイプ（ダウンロード可能なプレビューはGPT-Adaモデルへのアクセスとは別物）と12月23日の**Animating worlds**のシーンはいずれもOpenAIが選定した人間主導のリサーチプレビューであり、独立した第三者機関による評価ではない。また、公開されたカットを制作するまでに費やされたアーティストの総作業時間やモデルの失敗率も開示されていない。[3][9][11] パートナーの推薦コメントや初期のベンチマーク主張（RISC-V、GPUカーネルのコスト試算、およびVentureBeatが68問中25問正解と報じたFrontierMathのエルデシュ［Erdős］問題の結果を含む）についても、広範な外部再現はまだ行われていない。[1][8]

## よくある質問

### OpenAI Voyagerとは何ですか？

OpenAI Voyagerは、2026年12月21日に開始された招待制のパートナーシップおよび早期アクセスプログラムであり、審査を通過した企業や研究チームにGPT-Adaへの限定アクセスを提供します。 [1][2]

### OpenAIは2026年12月23日の「Animating worlds」で何を公開しましたか？

Animating worldsでは、キャラクター、ライティング、カメラ、音声を手作業や追加プロンプトで個別に編集可能な状態に保ちながら、アーティストがGPT-Adaと協力して3Dシーン、物理シミュレーション、タイミングを合わせた効果音を構築する様子がプレビュー公開されました。 [9][10]

### 「Animating worlds」のシーンは1つのプロンプトから自動生成されたものですか？

いいえ。OpenAIは、プレビュー公開されたシーンがVoyagerモデルの1つを使用して人間が制作したものであると明言しており、アーティストは対話や手動編集によって個々の要素を修正できます。 [9]

### 開発者は一般向けAPI経由でGPT-Adaを購入できますか？

いいえ。2026年12月24日時点で、GPT-AdaはChatGPTおよび一般向けAPIプランでは提供されておらず、価格や一般提供開始日も公表されていません。利用を希望する組織はOpenAIのVoyager関心登録フォームから申請する必要があります。 [2][8][9]

### openai/jillclimbとは何ですか？

Apache 2.0ライセンスの下、100%安全なno_stdのRustで記述されたオープンソースかつ実験的なJavaScript（jillclimb）およびWebAssembly（willclimb）エンジンであり、約70個の同時稼働するGPT-Adaエージェントによって2日間で作成されました。OpenAIのバグ報奨金プログラムの対象外となっています。 [1][5][6]

### GPT-AdaはPreparedness Frameworkのどの基準値に達していますか？

OpenAIによると、GPT-AdaはGPT-6.3 Astraと同様に、サイバーセキュリティで「Critical（重大）」の基準値に、生物・化学的機能およびAI自己改善で「High（高）」の基準値に達しています。 [1]

## 引用できる文

- OpenAIは2026年12月21日、最初のモデルであるGPT-Adaへの限定アクセスを提供する招待制プログラムとしてVoyagerを開始した。 [1][8]
- OpenAIは、GPT-Adaが同社のPreparedness FrameworkにおいてGPT-6.3 Astraと同等の評価となり、サイバーセキュリティで「Critical（重大）」、生物・化学およびAI自己改善で「High（高）」の基準値を満たしていると述べている。 [1]
- 2026年12月23日、OpenAIは「Animating worlds」を公開し、GPT-Adaがコードと3Dツールを介して編集可能な3Dシーン、物理シミュレーション、タイミングを合わせた効果音を構築する様子を示した。 [9][10]
- 「Animating worlds」のページには、各シーンがOpenAIのVoyagerモデルの1つを用いて人間によって制作されたことが明記されており、一般向け価格や一般提供時期は開示されていない。 [9][11]
- 約70個の同時稼働するGPT-Adaエージェントが2日間かけてopenai/jillclimbを構築し、3,000エージェント時間、12,000 vCPU時間超、約50,000 RAM-GiB時間を消費した。 [1]
- 2026年12月22日時点で、Apache 2.0ライセンスのGitHubリポジトリopenai/jillclimb（2026年12月16日作成）は674スターと47フォークを獲得していた。 [6]
- VentureBeatはGPT-Adaがシミュレーション上でLinuxを起動するRV64GC RISC-Vコアを設計したと報じ、SemiAnalysisはカーネルの最適化によって1億ドルのハードウェア費用を2,800万ドルに削減できると試算した。 [8]
- OpenAIが2026年12月18日に発表した監督研究では、エージェントの重要な意思決定に関する多肢選択問題に研究者が正解した割合は51%（ランダムなベースラインは33%）であった。 [7]

## 年表

- 2026-12-16: GitHubリポジトリopenai/jillclimbが作成される。 [6]
- 2026-12-18: OpenAIがエージェントを介した研究に対する人間の監督に関する調査研究を発表。 [7]
- 2026-12-21: OpenAIがVoyager、GPT-Ada、および関連するゲーム開発プロトタイプ（CRITTERZとUnreal Engine）を発表。 [1][3][8]
- 2026-12-23: OpenAIが「Animating worlds」を公開し、GPT-Adaを用いた人間支援による編集可能な3Dアニメーションと音響の習作をプレビュー公開。 [9][10]

## 出典

1. Introducing OpenAI Voyager. OpenAI. 公開 2026-12-21. https://openai.com/index/voyager/ (閲覧 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (閲覧 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. 公開 2026-12-21. https://openai.com/index/next-generation-game-development/ (閲覧 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). 公開 2026-12-16. https://github.com/openai/jillclimb (閲覧 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (閲覧 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (閲覧 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. 公開 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (閲覧 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. 公開 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (閲覧 2026-12-22; tier 2: academic or news)
9. Animating worlds. OpenAI. 公開 2026-12-23. https://openai.com/index/animating-worlds/ (閲覧 2026-12-24; tier 3: official site)
10. "Make the dinosaur mechanical": OpenAI shows how GPT-Ada animates editable worlds. Inven Global. 公開 2026-12-23. https://www.invenglobal.com/articles/30422/make-the-dinosaur-mechanical-openai-shows-how-gpt-ada-animates-editable-worlds (閲覧 2026-12-24; tier 2: academic or news)
11. GPT-Ada Makes Films You Can Still Edit. CellCog. 公開 2026-12-23. https://cellcog.ai/blog/gpt-ada-animation-film/ (閲覧 2026-12-24; tier 2: academic or news)

## このページを引用する

Mimirwiki. "OpenAI Voyager." 版 3eebdd3d, 2026-12-24. https://mimirwiki.com/ja/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/ja/wiki/openai-voyager](https://mimirwiki.com/ja/wiki/openai-voyager)
