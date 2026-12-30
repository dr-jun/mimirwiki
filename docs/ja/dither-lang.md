---
title: "Dither（プログラミング言語）"
subtitle: "CPUおよびGPU上で動作する描画・音響用プログラミング言語"
canonical_url: https://mimirwiki.com/ja/wiki/dither-lang
language: ja
page_class: entity
revision_sha256: 35d0c2d21e12792fa86d996b2058854a887db1d55fda7adeeecb77a5d9e26536
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/dither-lang.md
  txt: https://mimirwiki.com/ja/wiki/dither-lang.txt
  json: https://mimirwiki.com/ja/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/ja/wiki/dither-lang.jsonld
translations:
  en: https://mimirwiki.com/wiki/dither-lang
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  zh: https://mimirwiki.com/zh/wiki/dither-lang
  es: https://mimirwiki.com/es/wiki/dither-lang
  de: https://mimirwiki.com/de/wiki/dither-lang
  fr: https://mimirwiki.com/fr/wiki/dither-lang
  pt: https://mimirwiki.com/pt/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  it: https://mimirwiki.com/it/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
  ar: https://mimirwiki.com/ar/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/ja/wiki/dither-lang](https://mimirwiki.com/ja/wiki/dither-lang)

# Dither（プログラミング言語）

> Ditherは、CPUとGPUの双方で動作するグラフィックスおよび音響プログラムを作成するため、MITメディアラボのLingdong Huangによって開発されたプログラミング言語である。プログラマは同じコードをインタプリタモードで直接実行したり、完成後にCやJavaScriptへ変換したりできる。また、グラフィックスカード上で動作する小規模なプログラムであるシェーダーへコードを直接コンパイルでき、Windows、macOS、Linux、およびウェブブラウザに対応している。オンラインのブラウザエディタを使えば誰でもインストールせずに試すことができ、開発者によれば現在も活発な開発途上にあり、未完成の部分が含まれている。

Ditherは、画像の描画や音声の生成を行うプログラムを作成するクリエイティブコーディング向けに設計されたプログラミング言語である。MITメディアラボ（MIT Media Lab）のFuture Sketchesグループに所属するLingdong Huangが、2025年から開発を進めている。プログラマはコンパイルせずにDitherのコードを直接実行できるほか、C、JavaScript、またはグラフィックスカードのシェーダーに変換することもできる。

**別名:** dither-lang, Dither言語, LingDong Dither

## 主要な事実

- **開発者:** Lingdong Huang（MITメディアラボ、Future Sketchesグループ） [7]
- **最初のバイナリリリース:** v0.0.1（2025年8月11日） [3]
- **最新リリース:** v0.0.4（2026年10月5日） (時点 2026-12-30) [3]
- **対応プラットフォーム:** Windows、macOS、Linux、およびウェブブラウザ [2]
- **実行ターゲット:** Dither仮想マシン、C、JavaScript/HTML、およびGPUシェーダー [2]
- **開発状況:** 活発に開発中（一部のコンポーネントは完全には動作しない） (時点 2026-12-30) [2]

## ファクトシート

- **名称:** Dither (dither-lang) [2]
- **開発者:** Lingdong Huang [1]
- **研究グループ:** MITメディアラボ Future Sketchesグループ [7]
- **用途:** 視覚グラフィックスおよび音響のためのクリエイティブコーディング [1]
- **最初のバイナリリリース:** v0.0.1（2025年8月11日） [3]
- **最新リリース:** v0.0.4（2026年10月5日） (時点 2026-12-30) [3]
- **ファイル拡張子:** .dh [2]
- **実行モード:** インタプリタ実行（Dither VM）およびコンパイル実行（C、JavaScript） [2]
- **GPU対応:** Ditherのコードをシェーダーへ直接コンパイル [2]
- **プラットフォーム:** Windows、macOS、Linux、およびウェブブラウザ [2]
- **ブラウザツール:** オンラインテキストエディタおよびブロックベースのエディタ [1]
- **リポジトリのライセンス:** GitHub上に記載なし (時点 2026-12-30) [2]

## 概要

Ditherは、コードを用いて視覚芸術、インタラクティブなグラフィックス、および音響を構築するクリエイティブコーディング向けに開発されたプログラミング言語である。[1][2] Lingdong Huangが、MITメディアラボ（MIT Media Lab）のFuture Sketchesグループに所属する修士課程1年次の学生として開発を進めている。[1][7] Huangは2019年にカーネギーメロン大学（Carnegie Mellon University）でコンピュータサイエンスと芸術の学士号を取得している。[7]

Future Sketchesグループは、芸術やデザインのための素材としてソフトウェアを研究し、クリエイティブコーディングのためのツールを構築している。[8] Ditherの公式サイトによると、プログラマはビルド工程を経ずにDitherのコードを即座に実行できるほか、完成したコードをCやJavaScriptに変換することもできる。[1][2] また、グラフィックスカード（GPU）上で動作する小規模なプログラムであるシェーダーも、同じ言語で記述できる。[1][2]

公式サイトでは、C系言語の経験者にとって親しみやすい構文であると説明されている。[1] 同サイトでは、1行の出力例として `io.println("hello world from dither!")` を挙げてDitherを紹介している。[1]

## Ditherの特徴

Ditherのドキュメントには、開発者による5つの主要な言語設計上の選択が挙げられている。[1][2]

- **インタプリタ実行とコンパイル実行の選択:** 編集中はインタプリタモードでコードを直接実行し、完成後にCやJavaScriptへ変換できる。[2]
- **型推論:** 各変数のデータ型を自動的に判別するため、すべての変数に型ラベルを記述する必要がない。[1][2]
- **ベクトルおよび行列演算の組み込み:** ベクトルや行列（2Dおよび3Dの座標計算に使われる数値の格子）に対する演算が構文に組み込まれている。[1][2]
- **ピクセルおよび音響ライブラリ:** 標準ライブラリは、画面へのピクセル描画とスピーカーへの音声出力に重点を置いている。[1][2]
- **ブラウザエディタ:** 公式サイトでは、オンラインのコードエディタと、ブロックをドラッグしてつなぎ合わせるScratch風のエディタが提供されている。[1]

内部的には、Ditherはまずソースコードをより低水準の中間表現に変換する。[2] その後、その中間コードをCやJavaScriptへ変換するか、Dither仮想マシン（コードを段階的に実行するプログラム）の内部で直接実行する。[2]

## Ditherの実行方法

公式サイト上のオンラインコードエディタまたはブロックエディタを開くことで、ソフトウェアをインストールせずにDitherを試すことができる。[1][2] ローカル環境での利用向けには、macOS、Windows、Linux用のコマンドラインツールに加え、`DitherIDE` と呼ばれるmacOS用のデスクトップアプリが配布されている。[3]

以下の表は、Ditherのリポジトリに記載されている4つの主なコマンドラインオプションである。[2]

| コマンド | 動作内容 |
| --- | --- |
| `dither -x file.dh` | Dither仮想マシン上でインタプリタモードにより直接実行する |
| `dither -xvt c file.dh` | Cに変換して実行する（GCC、Clang、MSVCなどのCコンパイラが必要） |
| `dither -xvt html file.dh` | JavaScriptに変換し、ローカルサーバーを起動してウェブブラウザ上で実行する |
| `dither -i` | コードを1行ずつ入力できる対話型シェルを開く |

リポジトリの開発ガイドによると、ソースコードからDitherをビルドするには、C/C++コンパイラ（GCC、Clang、またはMSVC）およびバージョン18以上のNode.jsが必要である。[4] また、ローカルのグラフィカルアプリをソースから実行するには、macOSのCocoaやLinuxのX11/GLXなど、プラットフォームごとのウィンドウバックエンドをコンパイルする必要がある。[4]

## Ditherにおけるグラフィックスと音響

Ditherは、一貫した単一のインターフェースを保ちながら、グラフィックスやオーディオなどのハードウェア機能を各オペレーティングシステムのネイティブなプログラミングインターフェースに対応付けている。[2] 公式サイトでは、2D描画（`std/drw`）、直接音声出力（`std/snd`）、GPUアクセラレーションによる3Dレンダリング（`std/rdr`）、およびGPUフラグメントシェーダー（`std/frag`）という4つの主要なクリエイティブモジュールが実演されている。[1] また同サイトでは、2D描画モジュールがビジュアルコーディング向けの別ツールであるProcessingに似たコマンドを採用していると記されている。[1]

Ditherのリポジトリ内の `examples` フォルダには、インタラクティブな描画（`mousepaint.dh`）、音響（`piano.dh`）、ライティング（`light2d.dh`）、およびディザリング（`odither.dh`）を扱うサンプル `.dh` ファイルが含まれている。[5] さらに開発者のLingdong Huangは、Ditherで記述された3Dシーン、ゲーム、ジェネレーティブな風景を収めた `dither-sketches` という別のGitHubリポジトリも管理している。[2][6]

## 開発状況とリリース履歴

Lingdong Huangは、DitherのREADMEの冒頭において、同言語は活発に開発中であり、一部のコンポーネントはまだ完全には動作しないと述べている。[2] GitHubのリリースページには、2025年8月から2026年10月までの間に4回のバイナリリリースが記録されている。[3]

- **v0.0.1（2025年8月11日）:** macOS、Windows、Linux向けの最初の実験的なコマンドライン版リリース。[3]
- **v0.0.2（2025年11月13日）:** 対話型シェルの `-i` オプションの追加、標準ライブラリの名称変更、およびマクロの拡張。[3]
- **v0.0.3（2026年4月3日）:** 実験的な8 MBのmacOS用デスクトップIDEとコマンドラインツールのバンドルを導入。[3]
- **v0.0.4（2026年10月5日）:** 2026年12月30日時点での最新バイナリリリース。macOS、Windows、Linux用のCLIツールと、macOS用の `DitherIDE` を提供。[3]

2026年12月30日時点で、DitherのGitHubリポジトリにはソフトウェアライセンスが記載されていない。[2]

## よくある質問

### Ditherとは何ですか？

Ditherはクリエイティブコーディング向けに構築されたプログラミング言語であり、画像を描画したり音声を生成したりするプログラムを記述できます。インタプリタモードでの直接実行、CやJavaScriptへのコンパイル、およびGPUシェーダーへのコンパイルに対応しています。 [1][2]

### Ditherの開発者は誰ですか？

MITメディアラボのFuture Sketchesグループに所属する修士課程1年次のLingdong Huangが開発しました。Huangは2019年にカーネギーメロン大学を卒業し、コンピュータサイエンスと芸術の学位を取得しています。 [1][7][8]

### インストールせずにDitherを試すにはどうすればよいですか？

Ditherの公式サイトにあるオンラインエディタ（Online Editor）またはScratch風のブロックエディタ（Blocks Editor）を使えば、誰でもウェブブラウザ上で試すことができます。ファイルをダウンロードすることなく、ページ上でサンプルプログラムを編集して直接実行できます。 [1][2]

### DitherはGPU上で動作しますか？

はい。Ditherで記述されたコードは、グラフィックスカード（GPU）上で動作する小規模なプログラムであるシェーダーへ直接コンパイルされます。公式サイトでは、フラグメントシェーダーと並んでGPUアクセラレーションによる3Dレンダリングも実演されています。 [1][2]

### Ditherはどのシステムに対応していますか？

Ditherとその標準ライブラリは、Windows、macOS、Linux、およびウェブブラウザ上で動作します。2026年10月5日のv0.0.4リリースでは、Windows、macOS、Linux向けのコマンドラインバイナリのほか、macOS向けのデスクトップアプリであるDitherIDEが提供されています。 [2][3]

### Ditherは完成していますか？

いいえ。開発者はDitherのGitHubページにおいて、現在も活発な開発途上にあり、完全には動作しないコンポーネントが残っていると述べています。2026年12月30日時点での最新リリースは、2026年10月5日に公開されたv0.0.4です。 [2][3]

## 引用できる文

- Ditherは、MITメディアラボのFuture Sketchesグループに所属するLingdong Huangによって開発されたクリエイティブコーディング用プログラミング言語である。 [1][7]
- Ditherはソースコードを中間形式に変換し、Dither仮想マシン上で直接実行するか、CまたはJavaScriptにコンパイルすることができる。 [2]
- Ditherはコードをグラフィックスカードのシェーダーへ直接コンパイルでき、標準ライブラリとともにWindows、macOS、Linux、およびウェブブラウザ上で動作する。 [1][2]
- Ditherには、自動型推論、組み込みのベクトルおよび行列演算、ピクセルおよびオーディオ用ライブラリ、ならびにブラウザベースのテキストエディタとブロックエディタが備わっている。 [1][2]
- Ditherの最初のバイナリリリースであるv0.0.1は2025年8月11日に公開され、最新リリースのv0.0.4は2026年10月5日に公開された。 [3]
- Ditherをソースコードからビルドするには、C/C++コンパイラ（GCC、Clang、またはMSVC）とNode.js v18以降が必要である。 [4]
- Ditherの開発者は、同言語が未完成のコンポーネントを含む活発な開発途上にあると述べており、2026年12月30日時点でGitHubリポジトリにライセンスは記載されていない。 [2]

## 年表

- 2025-08-11: Lingdong Huangが、Ditherの最初の実験的なコマンドラインバイナリリリースとなるv0.0.1を公開。 [3]
- 2025-11-13: Dither v0.0.2で対話型シェルの -i オプションと更新された標準ライブラリを追加。 [3]
- 2026-04-03: Dither v0.0.3で実験的なmacOS用デスクトップIDEとCLIのバンドルを導入。 [3]
- 2026-10-05: Dither v0.0.4でmacOS、Windows、Linux向けのコマンドラインバイナリとmacOS向けのDitherIDEをリリース。 [3]

## 出典

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (閲覧 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. 公開 2026-12-29. https://github.com/LingDong-/dither-lang (閲覧 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. 公開 2026-10-05. https://github.com/LingDong-/dither-lang/releases (閲覧 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (閲覧 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (閲覧 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (閲覧 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (閲覧 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (閲覧 2026-12-30; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Dither（プログラミング言語）." 版 35d0c2d2, 2026-12-30. https://mimirwiki.com/ja/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/ja/wiki/dither-lang](https://mimirwiki.com/ja/wiki/dither-lang)
