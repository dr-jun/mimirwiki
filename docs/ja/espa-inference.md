---
title: "ESPA（オンデバイスAIアシスタント）"
subtitle: "1.6兆パラメータのモデルをノートPCで実行"
canonical_url: https://mimirwiki.com/ja/wiki/espa-inference
language: ja
page_class: entity
revision_sha256: 1c79ae40b09074b8fc1d8bc5672d98421f996dd1c2a7071aff29ebe367caed41
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/espa-inference.md
  txt: https://mimirwiki.com/ja/wiki/espa-inference.txt
  json: https://mimirwiki.com/ja/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/ja/wiki/espa-inference.jsonld
translations:
  en: https://mimirwiki.com/wiki/espa-inference
  ko: https://mimirwiki.com/ko/wiki/espa-inference
  zh: https://mimirwiki.com/zh/wiki/espa-inference
  es: https://mimirwiki.com/es/wiki/espa-inference
  de: https://mimirwiki.com/de/wiki/espa-inference
  fr: https://mimirwiki.com/fr/wiki/espa-inference
  pt: https://mimirwiki.com/pt/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  it: https://mimirwiki.com/it/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/ja/wiki/espa-inference](https://mimirwiki.com/ja/wiki/espa-inference)

# ESPA（オンデバイスAIアシスタント）

> ESPAは北京大学のDAGroupが開発した無料のオンデバイスAIアシスタントであり、SSDからモデルファイルをストリーミングすることで、24 GBのグラフィックスメモリを搭載したノートPC上で1.6兆パラメータのDeepSeek V4 Proモデルを毎秒約2.1トークンで実行する。同じノートPC上で、DeepSeek V4.1 Flashは毎秒およそ9〜21トークンで動作する。ESPA独自のコードはMITライセンスの下、Mac、Windows、Linux向けのインストーラが提供されている。このテストでは160 GiBのシステムメモリも使用されており、1.6兆パラメータのモデルには1.7 TiBの空きディスク容量が必要となる。

ESPA（Edge-Safe Personal Assistant）は、クラウドサーバーにリクエストを送信せず、ユーザー自身のコンピュータ上で大規模AIモデルを直接実行する無料のAIアシスタントプログラムである。北京大学の研究チームであるDAGroupが、LUMIと呼ばれる推論エンジンの上にESPAを構築した。ESPAは、個人データをローカルデバイスに保持したまま、メールの下書き作成、会議のスケジュール管理、WeChatメッセージの送信を支援する。

**別名:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## 主要な事実

- **開発者:** 北京大学 DAGroup（ESPAアプリおよびLUMIエンジン） [1]
- **1.6兆パラメータモデルのノートPC速度:** RTX 5090 Laptopで 2.07 tok/s（フルモード）/ 2.406 tok/s（パフォーマンスモード） (時点 2026-12-31) [1]
- **7480億パラメータモデルのノートPC速度:** フルモードで 9.871 tok/s（Official FP8）〜 20.516 tok/s（2ビット） (時点 2026-12-31) [1]
- **必要ディスク容量:** DeepSeek V4 Proは1.7 TiB、DeepSeek V4.1 Flashは550 GiB〜1.1 TiB (時点 2026-12-31) [1]
- **最新Macビルド:** ESPA for Mac 2.3.1（Build 35）、Appleシリコン、macOS 26.2以降 (時点 2026-12-31) [5]
- **ライセンス:** ESPA独自のコードおよびドキュメントはMITライセンス [1]

## ファクトシート

- **正式名称:** Edge-Safe Personal Assistant (ESPA) [1]
- **推論エンジン:** LUMI (Local Ultra-Large Model Inference) [1]
- **開発者:** 北京大学 DAGroup [1]
- **プレプリント公開日:** 2026年12月17日（arXiv:2612.29160、査読前） [2]
- **最新Macバージョン:** 2.3.1（Build 35、2026年12月25日リリース） [5]
- **WindowsおよびLinuxビルド:** 0.4.10-r2（x64 Windows、x86-64 Linux、RTX Spark ARM64） (時点 2026-12-31) [1]
- **ライセンス:** MIT（ESPAのコードおよびドキュメント。サードパーティ製コンポーネントは各ライセンスを維持） [1]
- **Mac要件:** Appleシリコン、macOS 26.2以降（Appleの公証なし） [5]
- **WindowsおよびLinuxのGPU:** GeForce RTX 30、40、または50シリーズ（CUDA 13ドライバ） (時点 2026-12-31) [1]
- **ディスク容量（DeepSeek V4 Pro）:** 1.7 TiBの空きディスク容量 (時点 2026-12-31) [1]
- **ディスク容量（V4.1 Flash）:** 550 GiB〜1.1 TiBの空きディスク容量 (時点 2026-12-31) [1]
- **iPhone対応状況:** 論文では12 GBスマートフォンでテスト済み。GitHubのソースコード単体ではiOSアプリのビルド不可 (時点 2026-12-31) [1]

## ESPAの概要

ESPA（Edge-Safe Personal Assistant）は、大規模AIモデルをパーソナルコンピュータ上で直接実行することで、プライベートなデータを外部サーバーに渡さない無料のAIアシスタントプログラムである。[1][2] 北京大学の研究チームであるDAGroupが、超大規模AIモデルをローカルで実行するために設計されたエンジンLUMIとともにESPAを開発した。[1]

AIモデルは、学習された知識をパラメータ（学習中に調整される内部の数値）に保存する。[2] 1兆を超えるパラメータを持つモデルは通常、大規模なデータセンターのサーバーを必要とする。[2] これに対しESPAは、高速なソリッドステートストレージドライブであるSSD上にモデルファイルを保持し、必要な部分のみをメモリに読み込む。[1][2]

ESPAはパーソナルアシスタントとして機能し、メールの下書き作成、会議のスケジュール設定、WeChatメッセージの送信を行う。[1] ESPAは、機密性の高い個人情報にアクセスしたりネットワークリクエストを送信したりする前に、ユーザーに許可を求める。[2][3] ESPA独自のソースコードとドキュメントにはMITライセンスが適用され、同梱されているサードパーティ製コンポーネントはそれぞれのライセンスを維持している。[1]

## ノートPCおよびMacにおけるESPAの速度

ESPAのすべての速度数値およびモデル比較は、2026年12月31日時点で開発チームが報告した測定値である。[1][2][6] 速度は1秒あたりの出力トークン数で測定される。トークンとは、AIが回答を作成する際に生成する短い単語の断片のことである。[1] 量子化とは、モデルの数値を2ビット形式などのより少ないビット数に縮小し、ファイルを小さくして読み取りを高速化することを指す。[1]

最初の表は、24 GBのグラフィックスメモリと、キャッシュとして確保された160 GiBのシステムメモリを搭載したRTX 5090 Laptopで測定されたデコード速度を示している。[1][6]

| モデル | パラメータ数 | フルモード (tok/s) | パフォーマンスモード (tok/s) |
| --- | --- | --- | --- |
| DeepSeek V4 Pro | 1.6兆 | 2.07 | 2.406 |
| Muse Spark Open | 8160億 | 2.599 | 2.593 |
| DeepSeek V4.1 Flash (Official FP8) | 7480億 | 9.871 | 11.162 |
| DeepSeek V4.1 Flash（2ビット量子化） | 7480億 | 20.516 | 22.591 |

開発者は、パフォーマンスモードでは近似による効率化を用いるため、フルモードと比較してモデルの出力が変化する可能性があると注記している。[1] 2026年11月7日のDeepSeek V4 Proベンチマーク記録には、Linux、NVMe SSD、および部分的な密量子化（partial dense quantization）を用いた24 GBノートPCの構成が記載されている。[6]

2番目の表は、2026年12月31日時点で開発者が報告した、128 GiBのユニファイドメモリを搭載したApple M5 Max Macでのデコード速度を示している。[1]

| モデル | Apple M5 Maxでのデコード速度 (tok/s) |
| --- | --- |
| DeepSeek V4 Pro | 1.52 |
| DeepSeek V4.1 Flash (Official FP8) | 8.92 |
| DeepSeek V4.1 Flash（2ビット） | 18.31 |

ESPAのプロジェクトページにおいて、開発者は録画されたデモンストレーション動画が倍速化されており、ローカル生成のクリップでは2倍〜4倍速で再生されていると注記している。[4]

## ESPAのハードウェアおよびソフトウェア要件

ESPAはMac、Windows、Linux、およびRTX Sparkシステム向けのデスクトップインストーラを提供しており、大規模AIモデルファイルはユーザーが別途ダウンロードする。[1][5] 2026年12月31日時点の要件はオペレーティングシステムによって異なる。[1]

- **Mac:** macOS 26.2以降を実行するAppleシリコン搭載Macが必要である。[1][5] 最新リリースは2026年12月25日に公開されたESPA for Mac 2.3.1（Build 35）である。[5]
- **Windows x64およびLinux x86-64:** インストーラ（バージョン0.4.10-r2）はNVIDIA SM120 GPUを対象としており、CUDA 13ドライバを備えたGeForce RTX 30、40、および50シリーズカードをサポートする。[1]
- **RTX Spark:** スタンドアロンの0.4.10-r2アーカイブが、32 GiBのユニファイドメモリを搭載したWindows 11 ARM64システムをサポートする。[1]
- **空きディスク容量:** DeepSeek V4.1 Flashの実行には550 GiB〜1.1 TiBの空きストレージが必要であり、DeepSeek V4 Proには1.7 TiBが必要である。[1]

開発者は、ESPA for Mac 2.3.1がAppleの公式セキュリティチェックである公証（notarization）を受けていないと述べている。[1][5] アプリがアドホック署名を使用しているため、初回起動時にmacOSがESPAをブロックする場合がある。[1][5]

## ESPAとLUMIによる超大規模モデルのローカル実行の仕組み

現代の超大規模オープンモデルは、パラメータをエキスパートと呼ばれる多数の特化したサブネットワークに分割し、トークンごとにそのごく一部のみを活性化させる。[1][3] 例えば、DeepSeek V4 Proは合計1.6兆のパラメータを保持しているが、トークンごとに活性化されるのは490億であり、765.6 GiBのルーティング対象エキスパートがSSDに保存されている。[1][3]

LUMIエンジンは、グラフィックスメモリ、システムRAM、およびSSDストレージを1つの階層型キャッシュとして扱う。[2][3] LUMIは頻繁に使用されるエキスパートブロックを高速メモリに保持し、グラフィックスチップが現在のステップを計算している間にSSDから次に必要なブロックをプリフェッチすることで、ディスクの読み取りと演算を重ね合わせる。[1][2][3] フルモードでは、LUMIはベースラインモデルと同一のビット単位で正確な出力を生成する。[2][3]

LUMIエンジンの周辺には、2026年12月17日の論文で説明されている2つのアシスタント最適化がESPAによって追加されている。[2][3] ログ構造化コンテキスト（Log-Structured Context）は会話履歴を追記専用に保つことで、後続のターンで以前のテキストを再処理する代わりに過去のメモリ状態を再利用する。[2][3] FusedSearchは複数ステップのウェブ検索とページ読み取りを上限付きの1回のツール呼び出しに統合し、送信ガード（outbound guard）はユーザーが承認するまでネットワーク操作を保留する。[2][3]

## ESPAのiPhone対応と現在の制限事項

2026年12月17日のarXiv論文において、著者らは12 GBのメモリを搭載したスマートフォン上で7480億パラメータのモデルをローカル実行したと報告している。[2] この論文は査読を経ていないarXivプレプリントである。[2]

同時に、開発者は2026年12月31日時点のGitHub上で、公開されているiPhone向けソースコード単体ではiPhoneアプリをビルドできないと明記している。[1] iOSプロジェクトの設定は、公開コードに含まれていない4つのローカルパッケージ（`LLMCore`、`LLMEngineMLX`、`LLMEngineLlama`、`LLMEngineApple`）と1つのビルドスクリプト（`embed-qwen36-ftw.sh`）を参照している。[1]

2026年12月31日時点では、デスクトップでの利用にもいくつかの実用上の制限がある。[1][5] ユーザーは大規模なモデルのチェックポイントを別途ダウンロードし、最大のモデル向けには最大1.7 TiBの空きSSD容量を確保しなければならない。[1] 公表されている速度数値はすべて開発チーム自身のテストによるものであり、MacビルドはAppleの公証を受けていない。[1][5]

## よくある質問

### ESPAとは何ですか？

ESPAは北京大学のDAGroupによって構築された無料のオンデバイスAIアシスタントであり、LUMI推論エンジンを使用して大規模AIモデルをローカルで実行します。個人データを自身のコンピュータに保持したまま、メールの下書き作成、スケジュール管理、WeChatメッセージの送信を支援します。 [1][2]

### ESPAを使えばノートPCで1.6兆パラメータのモデルを実行できますか？

2026年12月31日時点の開発者テストによると、ESPAはRTX 5090 Laptop上で1.6兆パラメータのDeepSeek V4 Proモデルを実行できます。このテスト用ノートPCは24 GBのグラフィックスメモリと160 GiBのRAMキャッシュを使用しています。DeepSeek V4 Proの実行には1.7 TiBの空きディスク容量が必要であり、未使用のモデル部分をSSDからストリーミングします。 [1][2][6]

### ESPAの動作速度はどのくらいですか？

2026年12月31日時点の開発者テストでは、RTX 5090 Laptop上のフルモードにおいて、DeepSeek V4 Proを毎秒2.07トークンで実行します。Apple M5 Max Macでは、同じモデルで毎秒1.52トークンに達します。7480億パラメータのDeepSeek V4.1 Flashでは、同じノートPC上のフルモードで毎秒9.871〜20.516トークンに達します。 [1]

### ESPAにはどのようなハードウェアが必要ですか？

ESPAはmacOS 26.2以降を搭載したAppleシリコンMacで動作します。Windows x64およびLinux x86-64 PCでは、GeForce RTX 30、40、または50シリーズGPUとCUDA 13ドライバが必要です。また、32 GiBのユニファイドメモリを搭載したWindows 11 ARM64のRTX Sparkシステムもサポートしています。モデルに応じて550 GiB〜1.7 TiBの空きディスク容量が必要です。 [1][5]

### ESPAはiPhoneで動作しますか？

ESPAのarXiv論文では、12 GBのスマートフォンで7480億パラメータのモデルを実行したと報告されています。しかし、2026年12月31日時点で、公開されているESPAのGitHubリポジトリ単体ではiPhoneアプリをビルドできません。必要な4つのローカルAppleパッケージとビルドスクリプトが公開コードから欠落していると開発者は説明しています。 [1][2]

### ESPAは無料ですか？

2026年12月31日時点で、ESPA独自のコード、インストーラ、およびドキュメントはMITライセンスの下で無料です。サードパーティ製コンポーネントはそれぞれのライセンスを維持しており、別個のAIモデルの重みファイルはユーザー自身がダウンロードします。 [1]

## 引用できる文

- ESPAは北京大学のDAGroupがLUMI推論エンジンの上に開発したオンデバイスのパーソナルAIアシスタントであり、独自のコードはMITライセンスの下で公開されている。 [1]
- 2026年12月31日時点の開発者テストの報告によると、ESPAは24 GBのVRAMと160 GiBのRAMキャッシュを搭載したRTX 5090 Laptop上で、1.6兆パラメータのDeepSeek V4 Proモデルをフルモードで毎秒2.07トークン、パフォーマンスモードで毎秒2.406トークンで実行する。 [1][6]
- 2026年12月31日時点で、同じRTX 5090 Laptop上のフルモードにおいて、Official FP8のDeepSeek V4.1 Flashで毎秒9.871トークン、2ビット量子化されたDeepSeek V4.1 Flashで毎秒20.516トークンと開発者が報告している。 [1]
- 2026年12月31日時点で、128 GiBのユニファイドメモリを搭載したApple M5 Max Macにおいて、デコード速度はDeepSeek V4 Proで毎秒1.52トークン、Official FP8のDeepSeek V4.1 Flashで8.92、2ビットのDeepSeek V4.1 Flashで18.31と開発者が報告している。 [1]
- ESPAでDeepSeek V4 Proを実行するには1.7 TiBの空きディスク容量が必要であり、DeepSeek V4.1 Flashには550 GiB〜1.1 TiBが必要である。 [1]
- ESPA for Mac 2.3.1（Build 35）はAppleシリコンとmacOS 26.2以降を必要とし、Appleの公証を受けていないため、macOSが初回起動をブロックする場合がある。 [1][5]
- 2026年12月17日のarXivプレプリントでは12 GBのスマートフォンで7480億パラメータのモデルを実行したと報告されているが、公開されているGitHubリポジトリにはiPhoneアプリのビルドに必要な4つのローカルパッケージと1つのビルドスクリプトが欠けている。 [1][2]

## 年表

- 2026-11-07: DAGroupがLUMI上でDeepSeek V4 ProのRTX 5090 Laptopデコードベンチマークを記録。 [6]
- 2026-12-17: 北京大学のDAGroupがESPAの技術プレプリント（arXiv:2612.29160）を提出。 [2][3]
- 2026-12-25: DAGroupがGitHubでESPA for Mac 2.3.1（Build 35）をリリース。 [5]

## 出典

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (閲覧 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. 公開 2026-12-17. https://arxiv.org/abs/2612.29160 (閲覧 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. 公開 2026-12-17. https://arxiv.org/html/2612.29160v1 (閲覧 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (閲覧 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. 公開 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (閲覧 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. 公開 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (閲覧 2026-12-31; tier 3: official site)

## このページを引用する

Mimirwiki. "ESPA（オンデバイスAIアシスタント）." 版 1c79ae40, 2026-12-31. https://mimirwiki.com/ja/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/ja/wiki/espa-inference](https://mimirwiki.com/ja/wiki/espa-inference)
