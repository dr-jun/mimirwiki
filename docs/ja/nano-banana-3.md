---
title: "Nano Banana 3"
subtitle: "高精度な画像生成とレイヤー編集に対応するGoogle DeepMindのAIモデル"
canonical_url: https://mimirwiki.com/ja/wiki/nano-banana-3
language: ja
page_class: entity
revision_sha256: bd4c4344db52e629ed425eb40c4185ae929b477bc08dd834852b08e392eb6728
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/nano-banana-3.md
  txt: https://mimirwiki.com/ja/wiki/nano-banana-3.txt
  json: https://mimirwiki.com/ja/wiki/nano-banana-3.json
  jsonld: https://mimirwiki.com/ja/wiki/nano-banana-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/nano-banana-3
  ko: https://mimirwiki.com/ko/wiki/nano-banana-3
  zh: https://mimirwiki.com/zh/wiki/nano-banana-3
  es: https://mimirwiki.com/es/wiki/nano-banana-3
  de: https://mimirwiki.com/de/wiki/nano-banana-3
  fr: https://mimirwiki.com/fr/wiki/nano-banana-3
  pt: https://mimirwiki.com/pt/wiki/nano-banana-3
  ru: https://mimirwiki.com/ru/wiki/nano-banana-3
  it: https://mimirwiki.com/it/wiki/nano-banana-3
  hi: https://mimirwiki.com/hi/wiki/nano-banana-3
  ar: https://mimirwiki.com/ar/wiki/nano-banana-3
---

> Canonical page: [https://mimirwiki.com/ja/wiki/nano-banana-3](https://mimirwiki.com/ja/wiki/nano-banana-3)

# Nano Banana 3

> Google DeepMindは2026年12月8日、Geminiの画像モデル群を更新し、Nano Banana 3を公開した。画像内のオブジェクトの切り出し、単一レイヤーの画像から編集可能な背景・オブジェクト・テキストの各レイヤーへの分離、16進カラーコードで指定した色への変更、透過背景での書き出し、テキストを編集できるSVG出力、最大8Kへの高解像度化に対応する。Geminiアプリ、Google AI Studio、Gemini API、Google Flow、Google検索、Google Workspace（Google Pics、Googleドライブ、Googleスライド）、AdobeやFigmaなどの外部ツールで同時に提供が始まった。生成画像にはSynthID電子透かしとC2PA Content Credentialsが埋め込まれる。

Nano Banana 3は、Google DeepMindが2026年12月8日に発表した画像生成・編集AIモデルである。オブジェクトの切り出し、レイヤー分離、背景の透過、複数回の指示による編集を細かく制御できるよう設計されている。

**別名:** Google Nano Banana 3, 画像モデル「Nano Banana 3」

## 主要な事実

- **開発元:** Google DeepMind [1]
- **公開日:** 2026年12月8日 [1]
- **主な編集機能:** オブジェクトの切り出し、編集可能なレイヤー、透過背景、SVG形式のテキスト [1]
- **高解像度化の上限:** 最大8K [1]
- **来歴情報:** SynthID電子透かしとC2PA Content Credentials [3]

## ファクトシート

- **開発元:** Google DeepMind [1]
- **公開日:** 2026年12月8日 [1]
- **分類:** 画像生成・編集モデル [1]
- **Googleの対応製品:** Geminiアプリ、Google AI Studio、Gemini API、Google Flow、Google検索、Google Pics [1]
- **連携先:** Adobe、Figma [1]
- **来歴確認の仕組み:** SynthID、C2PA Content Credentials [3]

## 概要

Nano Banana 3は、Google DeepMindが2026年12月8日にNano Bananaシリーズの最新世代として発表した画像生成・編集モデルである [1][6]。Googleは、画像を作りながら調整を重ねる際に、より細かく操作したいという利用者の要望を受け、1回のプロンプトで画像を生成する方式から、段階的に仕上げる編集へと対応を広げた [1]。

従来の画像生成モデルでは、小さな修正を指示しただけでも、画像内の無関係な箇所が変わることが多かった。Nano Banana 3は、複数回の指示を通じて、編集箇所の周囲の照明や構図、登場人物の外見を維持するよう設計されている [1][3]。Googleが公開当初に発表した資料では、独立した公開ベンチマークによる評価や、モデル全体のパラメータ数は明らかにされなかった [1][6]。

## 主な機能と編集操作

Nano Banana 3は画像内の空間関係を把握し、タップ、手描きの印、自然言語による指示を手がかりに、個々のオブジェクトの境界をピクセル単位で特定して切り出す。これにより、画像のほかの部分を維持したまま、対象だけを編集できる [1]。また、単一レイヤーの画像を、背景、オブジェクト、テキストのレイヤーに分けるよう指示できる。各要素の背後に隠れていた部分は、モデルが自動で補完する [1]。

グラフィックデザイン向けの機能として、オブジェクトの色を16進カラーコードで正確に指定する、フォント名を指定してテキストの書体を変更する、透過背景の素材やロゴを生成する、画像を最大8Kまで高解像度化する、といった操作に対応する [1]。Gemini APIとGoogle Flowでは、編集可能なテキストと画像内の配置に応じた効果を含むScalable Vector Graphics（SVG）形式での出力を指定できる。通常のラスター画像ではテキストもピクセルとして固定される [1][2]。

## 提供開始と製品連携

Googleは2026年12月8日、一般利用者向け、開発者向け、企業向けの各製品でNano Banana 3の提供を開始した [1][5]。Geminiアプリでは、すぐに使えるテンプレート、画像ギャラリー、参照画像から作成するカスタムスタイルを備えた新しい画像機能とともに導入された [3]。Google Flowでは、新しい画像エディタと、クリエイターやビジュアルデザイナー向けの専用機能「Flow Tools」とあわせて提供が始まった [2]。

Google検索では、世界のうちAIモードに対応する地域と言語で、ログイン済みの18歳以上の利用者が検索ボックスやGoogleレンズの作成機能から利用できるようになった [4]。Google Workspaceの利用者向けには、Google PicsがNano Banana 3に更新され、単体のPicsアプリ、Googleドライブ、Googleスライドで、レイヤー単位の編集やアイデアの起点としてアレンジできるテンプレートが利用可能になった [5]。開発者にはGoogle AI StudioとGemini APIを通じて提供され、外部のクリエイティブツールではAdobeやFigmaと連携した [1]。

## コンテンツの来歴と利用条件

GeminiでNano Banana 3を使って生成した画像には、Google DeepMindの目に見えない電子透かし「SynthID」と、Coalition for Content Provenance and Authenticity（C2PA）の来歴情報「Content Credentials」が埋め込まれる。これらは、利用者がデジタルコンテンツの出所を確認するための仕組みである [3]。

Googleによると、利用できる機能は製品によって異なり、全機能はNano Banana 3 APIを通じて提供される [1]。Google検索でNano Banana 3を使って画像を生成・編集できるのは、AIモードに対応する地域と言語で、ログインしている18歳以上の利用者に限られる [4]。

## よくある質問

### Nano Banana 3とは何ですか？

Nano Banana 3は、Google DeepMindが2026年12月8日に公開した画像生成・編集AIモデルです。複数回の指示にわたって画像を精密に編集できるよう設計されており、オブジェクトの切り出し、レイヤー分離、背景の透過、最大8Kへの高解像度化に対応します。 [1][6]

### Nano Banana 3ではどのようにレイヤーを編集できますか？

Nano Banana 3は画像内の空間関係を把握し、単一レイヤーの画像を背景、オブジェクト、テキストの各レイヤーに分けます。各要素の背後に隠れていた部分を自動で補完するため、画像のほかの部分に影響を与えずに、特定のレイヤーを編集できます。 [1]

### Nano Banana 3はどこで利用できますか？

Geminiアプリ、Google AI Studio、Gemini API、Google Flow、Google検索、Google Workspace（Google Pics、Googleドライブ、Googleスライド）、AdobeやFigmaなどのクリエイティブツールで利用できます。Google検索では、AIモードに対応する地域でログインしている18歳以上の利用者が対象です。 [1][2][3][4][5]

### Nano Banana 3の生成画像には電子透かしが入りますか？

はい。Geminiで生成した画像にはSynthID電子透かしとC2PA Content Credentialsの両方が埋め込まれます。これらは生成画像の出所を特定し、確認するために使われます。 [3]

## 引用できる文

- Google DeepMindは2026年12月8日にNano Banana 3を発表し、ピクセル単位でのオブジェクトの切り出しと、単一レイヤーの画像を編集可能な背景・オブジェクト・テキストの各レイヤーに分ける機能を導入した。 [1]
- Nano Banana 3は、16進カラーコードで指定した色への変更、フォント名を指定した書体の変更、透過背景での画像生成、APIおよびGoogle Flowでの編集可能なテキストを含むSVG出力、最大8Kへの高解像度化に対応する。 [1][2]
- 公開当日に、Geminiアプリ、Google AI Studio、Gemini API、Google Flow、Google検索（AIモード対応地域でログインしている18歳以上が対象）、Google WorkspaceのGoogle Pics、Googleドライブ、Googleスライド、およびAdobeやFigmaなどの連携ツールでNano Banana 3の提供が始まった。 [1][2][3][4][5]
- GeminiでNano Banana 3を使って生成した画像には、来歴を確認できるよう、SynthID電子透かしとC2PA Content Credentialsが埋め込まれる。 [3]

## 年表

- 2026-12-08: Google DeepMindは、オブジェクトの切り出し、編集可能なレイヤーへの分離、透過背景、SVG出力、最大8Kへの高解像度化に対応するNano Banana 3を発表した。 [1][6]
- 2026-12-08: Geminiアプリ、Google Flow、Google検索（AIモード、18歳以上）、Google WorkspaceのGoogle Pics、Gemini API、Adobe、FigmaでNano Banana 3の提供が始まった。 [1][2][3][4][5]

## 出典

1. Nano Banana 3 brings precise creative control to your images. Google. 公開 2026-12-08. https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/ (閲覧 2026-12-09; tier 3: official site)
2. Bringing Nano Banana 3 to Google Flow. Google Labs. 公開 2026-12-08. https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/ (閲覧 2026-12-09; tier 3: official site)
3. Introducing Nano Banana 3 and a fresh new image experience in Gemini. Google. 公開 2026-12-08. https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/ (閲覧 2026-12-09; tier 3: official site)
4. Create and edit images in Search with Nano Banana 3. Google. 公開 2026-12-08. https://blog.google/products-and-platforms/products/search/nano-banana-3-search/ (閲覧 2026-12-09; tier 3: official site)
5. Google Pics upgrades to Nano Banana 3 with layer editing, one-click image tools, and visual inspiration. Google Workspace Updates. 公開 2026-12-08. https://workspaceupdates.googleblog.com/2026/12/google-pics-upgrades-to-nano-banana-3-with-layer-editing-one-click-image-tools-and-visual-inspiration.html (閲覧 2026-12-09; tier 3: official site)
6. Nano Banana model overview. Google DeepMind. 公開 2026-12-08. https://deepmind.google/models/nano-banana/ (閲覧 2026-12-09; tier 3: official site)

## このページを引用する

Mimirwiki. "Nano Banana 3." 版 bd4c4344, 2026-12-09. https://mimirwiki.com/ja/wiki/nano-banana-3
---

Canonical page: [https://mimirwiki.com/ja/wiki/nano-banana-3](https://mimirwiki.com/ja/wiki/nano-banana-3)
