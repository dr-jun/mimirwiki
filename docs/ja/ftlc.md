---
title: "FTLC (Faster Than Light Compiler)"
subtitle: "2026年12月にRysana, Inc.が公開した単一プロセス型のC23およびC++23コンパイラ"
canonical_url: https://mimirwiki.com/ja/wiki/ftlc
language: ja
page_class: entity
revision_sha256: e34553171163214f05e3304fa09f8fcf4ac50c82a0a3d84efe10a0372ee46152
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ja/wiki/ftlc.md
  txt: https://mimirwiki.com/ja/wiki/ftlc.txt
  json: https://mimirwiki.com/ja/wiki/ftlc.json
  jsonld: https://mimirwiki.com/ja/wiki/ftlc.jsonld
translations:
  en: https://mimirwiki.com/wiki/ftlc
  ko: https://mimirwiki.com/ko/wiki/ftlc
  zh: https://mimirwiki.com/zh/wiki/ftlc
  es: https://mimirwiki.com/es/wiki/ftlc
  de: https://mimirwiki.com/de/wiki/ftlc
  fr: https://mimirwiki.com/fr/wiki/ftlc
  pt: https://mimirwiki.com/pt/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  it: https://mimirwiki.com/it/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/ja/wiki/ftlc](https://mimirwiki.com/ja/wiki/ftlc)

# FTLC (Faster Than Light Compiler)

> FTLC (Faster Than Light Compiler) は、Rysana, Inc.が開発したMITライセンスの無償のC23およびC++23コンパイラであり、ヘッダを1回のみ読み込み、個別のアセンブラおよびリンカの段階を省くことで、1つのプロセス内でソースコードから静的実行可能ファイルを生成する。Rysanaは、同社が選定したプロジェクト群において`-O3`指定時のGCC 16と比較して平均（幾何平均）で405倍高速にビルドできたと報告している。一方、独自に検証を行った計算機科学教授のダニエル・ルミール（Daniel Lemire）による計測では、13個のライブラリにおいて単一コアでのビルドがGCCより41倍高速であり、生成コードの実行速度は平均8%低速であった。2026年12月27日時点で安定版となっているのはx86-64 Linuxのみであり、ビルド済みライブラリのリンクやAddressSanitizerには対応していない。

FTLC (Faster Than Light Compiler) は、Rysana, Inc.がランタイム例外付きMITライセンスの下で公開しているオープンソースのC23およびC++23コンパイラである。すべてのソースファイルを単一のコマンドでまとめてコンパイルし、各ヘッダを1回のみ読み込み、独自のCおよびC++標準ライブラリを内包し、個別のアセンブラやリンカを介さずに1つのプロセス内で静的実行可能ファイルを出力する。最初の公開リリースである0.4.22は2026年12月25日に登場し、続いて2026年12月27日に0.4.28が公開された。2026年12月27日時点ではx86-64 Linuxのみが安定版と位置付けられており、他の4つのターゲットは実験的段階にとどまっている。

**別名:** FTLC, Faster Than Light Compiler

## 主要な事実

- **開発元:** Rysana, Inc. [10]
- **初回および最新リリース:** 0.4.22（2026年12月25日）、0.4.28（2026年12月27日） (時点 2026-12-27) [5]
- **ライセンス:** ランタイム例外付きMITライセンス（数学関数の一部はApache-2.0 WITH LLVM-exception） [10]
- **安定版プラットフォーム:** x86-64 Linuxのみ（他4ターゲットは実験的） (時点 2026-12-27) [4]
- **外部ビルド検証（ルミール、13ライブラリ）:** 4.1秒 対 GCC 16.2の169秒（1コア、41倍） [7]

## ファクトシート

- **正式名称:** Faster Than Light Compiler (FTLC) [1]
- **法人:** Rysana, Inc. [10]
- **リポジトリ:** github.com/rysana-os/ftlc [2]
- **初回公開リリース:** 0.4.22（2026年12月25日） [5]
- **最新リリース:** 0.4.28（2026年12月27日） (時点 2026-12-27) [5]
- **対応言語:** C23（デフォルトはgnu23）およびC++23 [3]
- **デフォルト最適化:** -O3（x86-64ではHaswellベースライン） [11]
- **ライセンス:** ランタイム例外付きMITライセンス [10]
- **安定版ターゲット:** x86-64 Linux (時点 2026-12-27) [4]
- **実験的ターゲット:** arm64 Linux、macOS（Appleシリコン）、Windows（x64）、WebAssembly（WASI） (時点 2026-12-27) [4]

## FTLCのアーキテクチャ、開発元、およびライセンス

FTLCはRysana, Inc.によってGitHubリポジトリ`rysana-os/ftlc`を通じて公開されており、最初の公開タグ（`0.4.22`）は2026年12月25日付、バージョン`0.4.28`は2026年12月27日に公開された。[2][5][10] ドキュメントにはAIコーディングエージェント向けのガイドが含まれており、コンパイラはGCCのオプション表記（`CC=ftlc`、`CXX=ftlc`）を受け付けるほか、`--diagnostics-format=json`を指定することでエラーをJSON形式で出力できる。[6]

従来のCおよびC++ツールチェーンは、翻訳単位ごとにヘッダを再解析し、個別のプリプロセッサ、コンパイラ、アセンブラ、リンカの実行ファイル間で中間ファイルを受け渡す。[1] FTLCは1回の呼び出しですべてのソースファイルをまとめてコンパイルし、各ヘッダを1回のみ読み込み、独自のCおよびC++ライブラリを同梱し、機械語を直接Linux上の静的実行可能ファイルとして（macOSおよびWindowsではシステムライブラリのみにリンクした形式で）書き出す。[1][3] Rysanaの製品ページではパイプラインが「オブジェクトファイルを使用しない」と説明されているが、ケベック大学教授のダニエル・ルミール（Daniel Lemire）は、`-c`を渡すと`.o`ファイル内にソースコードが書き込まれ、機械語の生成自体は依然としてリンク時まで待機することを指摘している。[1][7] 最適化のデフォルトは`-O3`であり、x86-64向けにビルドされたプログラムは、別の`-march`値が指定されない限りHaswellプロセッサ（2013年）以降をターゲットとする。[11]

FTLCは、コンパイルされたプログラムにはFTLCのライセンスに基づく表記や条件が一切課されないことを定めたランタイム例外付きMITライセンスの下で配布されている。[10] ランタイム内の一部の数学関数は、`Apache-2.0 WITH LLVM-exception`の下で提供されるLLVM libcおよびArm Optimized Routinesに由来しており、こちらも同様にコンパイル出力に対する帰属表示義務を免除している。[10]

## FTLCのビルド時間と実行時性能の比較

FTLCに関して公表されている速度の数値は、コンパイル対象のコード、FTLCのバージョン、プロセッサ、および比較対象のコンパイラに割り当てられたスレッド数によって大きく異なる。[1][7][8] Rysanaは自社で選定したプロジェクト群における幾何平均を報告しているほか、シングルスレッドのGCC 16およびClang 23と比較してRocksDBを1.98秒でコンパイルした結果を示している。[1] 独立した検証者であるダニエル・ルミール（ケベック大学）とショーン・ペダーセン（Sean Pedersen）は、2026年12月26日にそれぞれバージョン0.4.24と0.4.22を用いて個別の評価を実施した。[7][8]

| 出典 | FTLCのバージョンとフラグ | 比較コンパイラとCPU | スレッド構成 | ビルド時間の結果 | 生成コードの速度 |
| --- | --- | --- | --- | --- | --- |
| Rysana製品ページ[1] | バージョン未記載、`-O3` | GCC 16（`-O3`）、Clang 23（RocksDB）；CPU未記載 | GCCおよびClangは1スレッド（RocksDB）；プロジェクト群の幾何平均 | GCC 16比で405倍高速（幾何平均）；RocksDB：1.98秒 対 GCC 19分7秒、Clang 15分57秒 | GCC 16比で1.21倍高速；バイナリサイズは1.74分の1に縮小（幾何平均） |
| ダニエル・ルミール[7] | `0.4.24`、`-O3 -march=native` | GCC 16.2（`-O3 -march=native`）；Intel Xeon Gold 6548N（Linux） | 1コア（計13ライブラリ）；全コアでも検証 | 1コア：4.1秒 対 169秒（41倍；ライブラリ別で15倍〜72倍）；全コア：2.4秒 対 75秒 | GCC 16.2比で平均8%低速；CRoaringはバグにより約20倍低速 |
| ショーン・ペダーセン[8] | `0.4.22`、`-O3 -march=haswell` | GCC 16.2、Clang 23.1；Intel i7-8550UノートPC上のコンテナ | GCCおよびClangは1スレッド（5プログラム） | SQLite：1.0秒 対 GCC 68秒、Clang 23秒；GCC比で23倍〜128倍、Clang比で13倍〜58倍 | 結果にばらつきはあるが概ね同等（例：Lua文字列処理は144ミリ秒 対 208ミリ秒；LZ4は412 対 406 MB/s） |

ルミールは同じ13ライブラリに対して最適化を無効化（`-O0`）したGCC 16.2も検証しており、GCCが78秒を要したのに対し、完全な最適化を有効にしたFTLCは依然として19倍高速であった。[7] 同氏は「現時点でFTLCでコンパイルしたソフトウェアを出荷することはないだろう」と結論付けた一方で、GCCより40倍高速にビルドでき、コードの速度低下が平均わずか8%にとどまるコンパイラを「印象的（impressive）」と評した。[7] ニュースサイトのMACCUSは2026年12月27日にこれら2件の外部検証とRysanaの数値を比較して報じた。[9]

## FTLCのプラットフォームおよびアーキテクチャ対応

Rysanaのマーケティング上の見出しではLinux、macOS、Windowsにわたるx86-64、arm64、WebAssemblyが挙げられているものの、リポジトリ内の`docs/targets.md`ではプラットフォームごとに異なる安定度階層が割り当てられている。[1][4] 各ターゲットは個別のコンパイラバイナリとして提供され、クロスコンパイル用の`-target`フラグは存在しない。[4] ドキュメントでは「実験的（experimental）」について、FTLC自身のテストスイートには合格しているものの、実環境での使用実績が限られている状態と定義している。[4]

| ターゲットプラットフォーム | ステータス（2026年12月27日時点） | 配布方法 |
| --- | --- | --- |
| x86-64 Linux | 安定版（Stable） | リリース済みバイナリ[4] |
| arm64 Linux | 実験的（Experimental） | リリース済みバイナリ[4] |
| macOS（Appleシリコン） | 実験的（Experimental） | リリース済みバイナリ[4] |
| Windows（x64） | 実験的（Experimental） | リリース済みバイナリ[4] |
| WebAssembly（WASI） | 実験的（Experimental） | `src/`からビルド[4] |

## FTLCの未対応機能、互換性、およびバグ

FTLCは、GCCおよびClangから意図的に省略した機能を`docs/differences.md`に記載している。[3] ビルド済みの`.o`、`.a`、`.so`ライブラリはリンクできず（そのため、依存関係のソースファイルをコマンドラインで渡さない限り`-lz`や`-lssl`といった依存フラグは失敗する）、共有ライブラリにも対応していない（`dlopen`はnullを返す）。[3][6] OpenMP、コードカバレッジ（`--coverage`）、および`-fsanitize=undefined`以外のサニタイザ（すなわちAddressSanitizerは利用不可）は備わっていない。[3] 言語および標準ライブラリの未対応項目としては、`std::wregex`（コンパイルエラー）、`import std;`および`import std.compat;`以外のC++20モジュール、ベッセル関数、`iconv`、POSIX正規表現文法（実行時に例外を送出）、Linuxにおける`getaddrinfo`を介したDNS名前解決（数値アドレス、`localhost`、`/etc/hosts`のみ対応）、ならびにLinuxおよびWindowsにおける実行可能ファイルのPIEランダム化の欠如が挙げられる。[3]

ダニエル・ルミールによる2026年12月26日の検証では、同氏のライブラリのうち`EWAHBoolArray`、`fast_double_parser`、`fastmod`、`streamvbyte`、`xor_singleheader`の5つが一切の変更なしでビルドできた一方、残りのライブラリは小さなラッパースクリプトや数行の編集を必要とした。[7] ルミールが報告したテストスイートの合格数は、`fast_float`が19件中19件、`ada`が462件中386件、`simdutf`が96件中93件、`simdjson`が180件中156件、`CRoaring`が27件中15件であった。[7] 欠落したテストの大半は、対応するテストプログラムのコンパイルをFTLCが拒否したために生じたものである（例えば、ビルドできなかった2つの`ada`プログラムが76件のテストを占めていた）。[7] メモリ割り当て失敗をシミュレートする`simdjson`のテスト1件はコンパイルされたものの誤った結果を返し、不正なコードの拒否を検証する2件のテストは失敗した。[7] これとは別に、`CRoaring`の積集合サイズを求めるベンチマークでは、FTLCによる128ビット命令のエンコード処理のバグが原因で、FTLCでの実行速度が約20倍低速（GCC 16.2の1.6ミリ秒に対し33ミリ秒）となった。[7] ルミールがこの問題に対する試験的なパッチを作成したところ、`CRoaring`全体の性能はGCCより20%低速な状態から4%高速な状態へと改善した。[7]

## よくある質問

### FTLCのビルドがGCCやClangより高速なのはなぜですか？

FTLCはコマンドで指定されたすべてのソースファイルを1つのプロセス内でまとめてコンパイルし、各ヘッダファイルを1回のみ読み込み、個別のアセンブラおよびリンカの段階を省略します。これにより、共有ヘッダの反復的な構文解析や中間オブジェクトファイルの書き出しが回避されます。 [1][3]

### FTLCのビルド速度405倍という数値はどのような条件で算出されたものですか？

Rysanaの製品ページでは、自社で選定したプロジェクト群における`-O3`指定時のGCC 16との比較の幾何平均として405倍という数値が示されており、プロセッサやFTLCのバージョンは記載されていません。RocksDBの例（FTLCが1.98秒、GCC 16が19分7秒、Clang 23が15分57秒）では、GCCとClangを1スレッドで実行しています。ダニエル・ルミールが13ライブラリを対象に行った独自のシングルコア検証では、GCCに対する高速化倍率は41倍でした。 [1][7]

### FTLCは本番ソフトウェアに使用できる状態ですか？

2026年12月26日にバージョン0.4.24を検証したダニエル・ルミールは、「現時点でFTLCでコンパイルしたソフトウェアを出荷することはないだろう」と述べています。FTLCは同氏のテストプログラムの一部のビルドを拒否したほか、`simdjson`のテスト1件で誤った結果を返し、`CRoaring`の操作の1つではバグにより約20倍低速になりました。2026年12月27日時点で安定版とされているのはx86-64 Linuxのみであり、AddressSanitizerおよび共有ライブラリには対応していません。 [3][4][7]

### FTLCはどのオペレーティングシステムおよびCPUに対応していますか？

2026年12月27日時点で唯一の安定版ターゲットはx86-64 Linuxです。arm64 Linux、Appleシリコン上のmacOS、Windows（x64）、およびWebAssembly（WASI、ソースからビルド）は実験的（experimental）と位置付けられており、FTLC自身のテストには合格しているものの実環境での使用実績が限られていることを意味します。各ターゲットは個別のバイナリを使用し、`-target`フラグは存在しません。 [4]

### FTLCは無料で利用できますか？

はい。FTLCはRysana, Inc.によってランタイム例外付きMITライセンスの下で公開されており、コンパイルされたプログラムにはライセンス表記や条件が一切課されません。組み込まれているLLVM libcおよびArm Optimized Routines由来の数学コードには`Apache-2.0 WITH LLVM-exception`が適用されており、同様にコンパイル出力に対する免除規定を備えています。 [10]

### FTLCでビルド済みライブラリをリンクできますか？

いいえ。FTLCは自身がコンパイルしたコードのみをリンクするため、ビルド済みの`.o`、`.a`、`.so`ファイルや、`-lz`や`-lssl`といったフラグはエラーになります。依存ライブラリはプログラム本体と一緒にソースからコンパイルする必要があります。 [3][6]

## 引用できる文

- FTLCの最初の公開リリースである0.4.22は2026年12月25日に公開され、バージョン0.4.28は2026年12月27日に登場した。 [5]
- FTLCは、コンパイルされた実行可能ファイルを表記義務から免除するランタイム例外付きMITライセンスの下でRysana, Inc.から提供されている。 [10]
- 2026年12月27日時点でx86-64 LinuxがFTLCの唯一の安定版ターゲットであり、arm64 Linux、Appleシリコン版macOS、Windows x64、およびWASI WebAssemblyは実験的段階にある。 [4]
- Rysanaは、GCC 16の`-O3`と比較して幾何平均でビルドが405倍高速、実行速度が1.21倍高速であるほか、シングルスレッドのGCC 16（19分7秒）に対してRocksDBを1.98秒でビルドしたと報告している。 [1]
- ダニエル・ルミールは、Intel Xeon Gold 6548Nの1コア上で13ライブラリを対象にFTLC 0.4.24を計測し、GCC 16.2の169秒に対して4.1秒（41倍）、生成コードは平均8%低速という結果を得た。 [7]
- ショーン・ペダーセンはi7-8550U搭載ノートPC上でFTLC 0.4.22によるSQLiteのコンパイルを計測し、シングルスレッドのGCC 16.2の68秒およびシングルスレッドのClang 23.1の23秒に対して1.0秒という結果を得た。 [8]
- FTLCはビルド済みの`.o`、`.a`、`.so`ファイルをリンクできず、OpenMP、AddressSanitizer、`std::wregex`、共有ライブラリ出力、およびLinuxでのDNS名前解決を備えていない。 [3]
- ダニエル・ルミールのライブラリのうち5つはFTLC 0.4.24で変更なしにコンパイルでき、残りはラッパースクリプトや小規模な編集を必要とした。 [7]

## 年表

- 2026-12-25: Rysana, Inc.が最初の公開リリースとなるFTLC 0.4.22をGitHubで公開。 [5]
- 2026-12-26: FTLC 0.4.24が公開され、ダニエル・ルミールとショーン・ペダーセンが独自のコンパイラベンチマークを発表。 [5][7][8]
- 2026-12-27: FTLC 0.4.28がGitHubでリリースされ、MACCUSが外部ベンチマーク結果を報道。 [5][9]

## 出典

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (閲覧 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (閲覧 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (閲覧 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (閲覧 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (閲覧 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (閲覧 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. 公開 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (閲覧 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. 公開 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (閲覧 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. 公開 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (閲覧 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (閲覧 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (閲覧 2026-12-27; tier 3: official site)

## このページを引用する

Mimirwiki. "FTLC (Faster Than Light Compiler)." 版 e3455317, 2026-12-27. https://mimirwiki.com/ja/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/ja/wiki/ftlc](https://mimirwiki.com/ja/wiki/ftlc)
