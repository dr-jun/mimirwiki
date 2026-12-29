---
title: "gpucc"
subtitle: "NVIDIA GPU上で動作する実験的なCコンパイラ"
canonical_url: https://mimirwiki.com/ja/wiki/gpucc
language: ja
page_class: entity
revision_sha256: 8070e5ae338a19da5649feccafebd09e7d8424bd109db91081084e85fd19c86c
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/gpucc.md
  txt: https://mimirwiki.com/ja/wiki/gpucc.txt
  json: https://mimirwiki.com/ja/wiki/gpucc.json
  jsonld: https://mimirwiki.com/ja/wiki/gpucc.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpucc
  ko: https://mimirwiki.com/ko/wiki/gpucc
  zh: https://mimirwiki.com/zh/wiki/gpucc
  es: https://mimirwiki.com/es/wiki/gpucc
  de: https://mimirwiki.com/de/wiki/gpucc
  fr: https://mimirwiki.com/fr/wiki/gpucc
  pt: https://mimirwiki.com/pt/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  it: https://mimirwiki.com/it/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gpucc](https://mimirwiki.com/ja/wiki/gpucc)

# gpucc

> gpuccはNVIDIA GPU上で動作する実験的なオープンソースのCコンパイラであり、開発者のテストにおいて146万行のLinux 6.12.6カーネルをウォーム状態のRTX 3090で0.57秒（コールドスタート時は1.10秒）でコンパイルした。これに対し、gcc -O2を使用した場合は27.60秒を要した。gpuccは最小限の最適化（-O0から-O1相当）しか行わないため、コンパイルされたプログラムの実行速度は計算負荷の高いループ処理においてgcc -O2より2倍から7倍遅くなる。開発者はgpuccを本番環境のビルドに使用しないよう警告している。

gpuccは、NVIDIA製グラフィックス処理装置（GPU）上でC言語のソースコードを実行可能な機械語に変換するオープンソースのCコンパイラである。GitHubユーザーのkklemonによって2026年12月25日にMITライセンスの下で公開された。

**別名:** gpuccコンパイラ, kklemon/gpucc

## 主要な事実

- **開発者と公開日:** GitHubユーザー kklemon（2026年12月25日作成、MITライセンス） (時点 2026-12-27) [3]
- **Linux 6.12.6 SMPのコンパイル:** ウォームデーモン時 567 ms / コールドスタート時 1.10 s（RTX 3090） [2]
- **比較対象（ベースライン）:** gcc 13.3.0 -O2 -j32で27.60 s（31 vCPUのEPYC 7H12） [2]
- **生成バイナリの実行速度:** 計算負荷の高いループにおいてgcc -O2より2倍から7倍低速 [1]
- **動作要件:** Linux（x86_64）、NVIDIA GPU、CUDA Toolkit（nvcc）、cc/gcc [1]
- **成熟度:** 初期の実験的な概念実証（PoC）。本番環境には非対応 [1]

## ファクトシート

- **プロジェクト名:** gpucc (kklemon/gpucc) [1]
- **種類:** 実験的なGPUホスト型Cコンパイラ [1]
- **初回公開日:** 2026-12-25（最終更新 2026-12-27） [3]
- **ライセンス:** MITライセンス [3]
- **実装言語・対象:** CUDA（x86-64 ELF64オブジェクトファイルを出力） [1]
- **必須OS:** Linux (x86_64) [1]
- **必須ハードウェア:** NVIDIA GPUおよびCUDA Toolkit (nvcc) [1]
- **Linux 6.12.6 SMP（146万行）:** ウォーム時 567 ms / コールド時 1.10 s（開発者テスト） [2]
- **本番環境への適合性:** 実験段階（開発者は本番環境での使用を非推奨と警告） [1]

## gpuccの概要

コンパイラとは、人間が記述したソースコードをコンピュータが実行できる機械語命令に変換するソフトウェアである。gpuccはCUDAで記述されたオープンソースのCコンパイラであり、コンパイルパイプラインのほぼ全体をNVIDIA GPU上で実行する。[1][4]

GitHubユーザーのkklemonが2026年12月25日にMITライセンスの下でリポジトリを公開し、2026年12月27日までコミットが行われている。[1][3][5] 開発者が公開したテストでは、zlib、Lua 5.4、zstd、mbedTLS、およびSQLiteの出力結果がgcc -O2と一致し、コンパイルされたLinux 6.12.6カーネルがQEMU仮想マシン上で起動した。[1][2]

なお、Googleが2016年に発表したGPU上で動作するプログラムをビルドするためのオープンソースコンパイラであるGPUCCとは別のプロジェクトである。[7]

## 開発者によるコンパイル時間ベンチマーク

以下のすべてのベンチマークは開発者のリポジトリに基づくもので、単一のNVIDIA RTX 3090と、AMD EPYC 7H12の31仮想CPU上で動作するgcc 13.3.0（-j32）を比較している。[1][2][4]

| コードベース | コード行数 | gpucc コールドスタート | gpucc ウォームデーモン | gcc (-j32) |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 294,000 | 212 ms | 62.8 ms | 3,839 ms (-O0) |
| FFmpeg 7.1（純粋なCコード） | 905,000 | 426 ms | 215 ms | 7.49 s (-O0) |
| Linux 6.12.6（シングルプロセッサ） | 614,000 | 544 ms | 246 ms | 11.55 s (-O2) |
| Linux 6.12.6（マルチプロセッサ） | 1,460,000 | 1.10 s | 567 ms | 27.60 s (-O2) |

Linux 6.12.6はgcc -O0ではコンパイルできないため、カーネルの項目ではgpuccとgcc -O2を比較している。[2] 両コンパイラは異なる最適化レベルで実行されているため、単純な高速化倍率を直接比較することはできない。[2]

## コンパイルされたプログラムの実行速度

gpuccは現在、最小限のコード最適化（おおむね-O0から-O1相当）しか行わないため、コンパイルされたプログラムの実行速度はgcc -O2で最適化されたプログラムよりも遅くなる。[1][2] 計算負荷の高いループ処理では、開発者のベンチマークにおいてgpuccで生成されたバイナリはgcc -O2より約2倍から7倍遅い結果となっている。[1]

| ワークロード | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| zlib 4 MB圧縮 | 0.093 s | 0.112 s | 0.036 s |
| Lua 5.4 fib(32) | 0.908 s | 0.497 s | 0.198 s |
| zstd 4 MB圧縮 | 0.059 s | 0.033 s | 0.019 s |
| mbedTLS 16 MB SHA-256 | 0.674 s | 0.176 s | 0.093 s |
| SQLite 10,000 SQL行処理 | 0.095 s | 0.061 s | 0.038 s |

この表のすべてのバイナリは、開発者の検証テストにおいてgcc -O2と同一の出力を生成した。[2]

## システム要件と現在の制限事項

gpuccのビルドおよび実行には、x86_64ハードウェア上のLinux、NVIDIA GPU、およびCUDA Toolkit（nvcc）が必要である。[1] また、最終的なリンク処理にはccやgccなどのホストコンパイラも必要となる。[1]

開発者は、gpuccは初期の概念実証（PoC）であり、本番環境のビルドには使用すべきではないと警告している。[1]

- **言語サポート範囲**: C99およびGNU Cのサポートは不完全である。[1]
- **エラーメッセージ**: 構文エラーの診断機能は最小限にとどまる。[1]
- **インラインアセンブリ**: 複雑なインラインアセンブリを含むLinuxカーネル関数の約8%は、ホストCPUでの処理にフォールバックする。[1]
- **未実装機能**: デバッグシンボル（-g）およびGPUネイティブのリンク処理は、今後のロードマップ上の課題として残されている。[1]

## GPU上でCコードをコンパイルする仕組み

まず、ホストCPUが重複排除されたソースファイルを一度だけGPUメモリにコピーする。[1][6] 次に、GPU上のCUDAカーネルがプリプロセス（前処理）、テキストのトークン分割、波括弧の対応付け、構文解析、およびx86-64機械語の生成を実行する。[1][6]

共通のヘッダファイルは一度だけ処理され、GPUメモリ内で複数のソースファイル間において共有される。[1] 最後に、GPUがELF64オブジェクトファイル（.o）を出力し、ホストCPUがそれをディスクに保存してccまたはgccを用いてリンクする。[1] デーモンモードでは、gpuccがバックグラウンドで常駐し続けるため、CUDAの起動に要する約150 msの時間を節約できる。[1]

## よくある質問

### gpuccとは何ですか？

gpuccは、CUDAを使用してNVIDIA GPU上でコンパイルパイプラインを実行する実験的なオープンソースのCコンパイラです。GitHubユーザーのkklemonによって2026年12月25日にMITライセンスの下で公開されました。 [1][3]

### gpuccはLinuxカーネルをどのくらいの速さでコンパイルできますか？

RTX 3090を用いた開発者のテストでは、146万行のLinux 6.12.6 SMPカーネルをウォームデーモン時で567 ms、コールドスタート時で1.10秒でコンパイルしました。31仮想CPU上のgcc 13.3.0 -O2 -j32では27.60秒かかりましたが、Linuxをgccでビルドするには-O2が必要なため、最適化レベルは異なります。 [2][4]

### gpuccでビルドされたプログラムはGCCと同じくらい高速ですか？

いいえ。gpuccは現在最小限の最適化しか行わないため、コンパイルされたバイナリは計算負荷の高いループ処理においてgcc -O2より約2倍から7倍遅くなります。例えば、mbedTLSの16 MB SHA-256処理では、gcc -O2の0.093秒に対し、gpuccでは0.674秒かかりました。 [1][2]

### gpuccにはどのようなハードウェアが必要ですか？

gpuccには、Linux x86_64システム、NVIDIA GPU、CUDA Toolkit（nvcc）、およびリンク用のホストCコンパイラ（ccやgccなど）が必要です。 [1]

### gpuccを本番環境で使用できますか？

いいえ、本番環境のビルド向けではありません。開発者はgpuccを初期の概念実証（PoC）と位置づけており、C99およびGNU Cのサポートが不完全で、エラーメッセージも最小限であると述べています。 [1]

### gpuccはGoogleのGPUCCと同じものですか？

いいえ、別のプロジェクトです。kklemonのgpuccはNVIDIA GPU上で動作し、x86-64 CPU向けのCプログラムをビルドします。一方、Googleが2016年に発表したGPUCCは、GPU上で動作するCUDAプログラムをビルドするコンパイラです。 [1][7]

## 引用できる文

- GitHubユーザーのkklemonは2026年12月25日、NVIDIA GPU上で動作するCUDAベースの実験的なCコンパイラとして、MITライセンスの下でgpuccを公開した。 [1][3]
- NVIDIA RTX 3090を用いた開発者のテストにおいて、gpuccは146万行のLinux 6.12.6 SMPカーネルを567 ms（ウォームデーモン）または1.10 s（コールドスタート）でコンパイルした。一方、gcc 13.3.0 -O2 -j32では27.60 sを要した。 [2][4]
- Linux 6.12.6はgcc -O0ではコンパイルできないため、カーネルのコンパイル時間はgpuccの最小限の最適化とgcc -O2を比較したものとなっている。 [2]
- gpuccでコンパイルされたプログラムは、mbedTLSの16 MB SHA-256における0.674 s対0.093 sの結果を含め、計算負荷の高いループ処理においてgcc -O2より約2倍から7倍遅く動作する。 [1][2]
- 開発者のテストにより、zlib、Lua 5.4、zstd、mbedTLS、およびSQLiteにおいてgcc -O2と同一の出力が確認されたほか、コンパイルされたLinux 6.12.6カーネルがQEMU上で起動することが検証された。 [1][2]
- gpuccはLinux（x86_64）、NVIDIA GPU、CUDA Toolkit（nvcc）、およびリンク用のcc/gccを必要とし、複雑なインラインアセンブリを含むカーネル関数の約8%はホストCPUへフォールバックする。 [1]
- 開発者はgpuccを本番環境のビルドに使用しないよう警告している。また、GPU向けのプログラムをビルドするGoogleの2016年のコンパイラであるGPUCCとは別のプロジェクトである。 [1][7]

## 年表

- 2026-12-25: GitHubユーザーのkklemonがMITライセンスの下でgpuccリポジトリを公開。 [3]
- 2026-12-27: kklemon/gpuccに最新のベンチマークとドキュメントの更新がプッシュされる。 [1][3]
- 2026-12-29: 中国のテクノロジー系ニュースサイトMyDriversが、RTX 3090上でLinux 6.12.6を0.57秒でコンパイルしたテスト結果を報じる。 [4]

## 出典

1. GitHub - kklemon/gpucc. GitHub (kklemon). 公開 2026-12-27. https://github.com/kklemon/gpucc (閲覧 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (閲覧 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (閲覧 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). 公開 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (閲覧 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (閲覧 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (閲覧 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. 公開 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (閲覧 2026-12-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "gpucc." 版 8070e5ae, 2026-12-29. https://mimirwiki.com/ja/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/ja/wiki/gpucc](https://mimirwiki.com/ja/wiki/gpucc)
