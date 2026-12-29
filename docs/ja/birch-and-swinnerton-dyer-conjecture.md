---
title: "バーチ・スウィンナートン＝ダイアー予想"
subtitle: "OpenAIによる2026年12月の証明の現状"
canonical_url: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture
language: ja
page_class: concept
revision_sha256: eac0fbeef52e6c1712d8b939662c9df5eb4c767b9a27b8d709a8c6bd8f0bbe70
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture.md
  txt: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture.txt
  json: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture.json
  jsonld: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture
  ko: https://mimirwiki.com/ko/wiki/birch-and-swinnerton-dyer-conjecture
  zh: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture
  es: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture
  de: https://mimirwiki.com/de/wiki/birch-and-swinnerton-dyer-conjecture
  fr: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture
  pt: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture
  ru: https://mimirwiki.com/ru/wiki/birch-and-swinnerton-dyer-conjecture
  it: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture
  hi: https://mimirwiki.com/hi/wiki/birch-and-swinnerton-dyer-conjecture
  ar: https://mimirwiki.com/ar/wiki/birch-and-swinnerton-dyer-conjecture
---

> Canonical page: [https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture)

# バーチ・スウィンナートン＝ダイアー予想

> バーチ・スウィンナートン＝ダイアー予想は、特定の方程式が持つ分数解の個数に関する著名な数学上の未解決問題である。2026年12月、OpenAIはこの予想を証明したと発表した。2026年12月29日、MITの数学者Andrew Sutherlandは、コンピュータで読み取り可能な証明が自身による88項目すべての検証を通過したと報告した。論文はまだ学術誌に掲載されておらず、数学者らは検証された命題が論文の内容と一致しているかを確認する必要がある。100万ドルのクレイ懸賞金はまだ授与されていない。

バーチ・スウィンナートン＝ダイアー予想（Birch and Swinnerton-Dyer conjecture）は、y² = x³ + ax + b のような方程式で表される楕円曲線に関する数学の命題である。各曲線に付随するL関数と呼ばれる関数が、その方程式の分数解（有理数解）の個数を明らかにすると主張している。2000年以降、賞金100万ドルのミレニアム懸賞問題7題の1つとなっている。2026年12月、OpenAIはこの予想を証明したと発表した。

**別名:** BSD予想, バーチ・スウィンナートン・ダイアー予想, BSD conjecture

## 主要な事実

- **懸賞問題の状況:** 2000年よりミレニアム懸賞問題に指定。100万ドルの賞金は未授与 (時点 2026-12-29) [1]
- **OpenAIの発表:** 階数に関する論文4本（12月19日）および完全公式に関する論文8本（12月25日付、12月27日公開） (時点 2026-12-29) [10]
- **コンピュータ検証:** 2026年12月29日時点で、MITのマシン上でLeanによる検証88件中88件すべてに合格 (時点 2026-12-29) [7]
- **第1弾の検証:** 2026年12月24日時点で、Leanによる検証48件中48件すべてに合格 (時点 2026-12-29) [8]
- **人間による査読状況:** 学術誌未掲載。人間による検証と合意形成は未完了 (時点 2026-12-29) [4]
- **クレイ懸賞金の規定:** 学術誌への掲載、2年間の待機期間、世界の数学界による承認が必要 (時点 2026-12-29) [3]

## ファクトシート

- **名称:** バーチ・スウィンナートン＝ダイアー予想（BSD） [1]
- **起源:** 1960年代（ブライアン・バーチとピーター・スウィンナートン＝ダイアー） [11]
- **賞の主催機関:** クレイ数学研究所（賞金100万ドル） [1]
- **懸賞問題選定年:** 2000年（7つのミレニアム懸賞問題の1つ） [4]
- **公式問題文の作成者:** アンドリュー・ワイルズ（Andrew Wiles） [2]
- **OpenAIの12月19日公開分:** 楕円曲線の階数部分の証明を主張する論文4本 [5]
- **OpenAIの12月25日公開分:** 完全公式の証明を主張する論文8本（12月27日投稿） [10]
- **独立したコンピュータ検証:** Andrew V. Sutherland（MIT）：88件中88件合格（2026年12月29日） [7]
- **学術誌への掲載:** 未掲載（2026年12月29日時点） [4]
- **賞金の授与:** なし（掲載後2年間の経過と数学界の合意が必要） [3]

## 予想の内容の平易な解説

楕円曲線とは、`y² = x³ + ax + b` の形をした一見単純な方程式である。[1][2] 数学者は、この方程式を満たす分数（有理数）の組がいくつ存在するかを問うてきた。[1][2] 分数解をわずか数個しか持たない曲線もあれば、無限に持つ曲線もある。[11] 曲線の「階数（ランク、rank）」とは、他のすべての解を作り出すために必要な独立した解の個数を指し、階数が0であれば解は有限個、階数が1以上であれば無限個存在する。[11]

1960年代、数学者のブライアン・バーチ（Bryan Birch）とピーター・スウィンナートン＝ダイアー（Peter Swinnerton-Dyer）は、コンピュータ計算を用いて隠れた法則性を発見した。[9][11] 各素数に対する解の個数を数え上げることで、数学者は曲線固有の関数であるL関数を構成する。[1][2] この予想は、`s = 1` においてL関数がゼロになる回数（零点の位数）が曲線の階数に等しいと主張している。より強い「完全公式（full formula）」では、この関数の最初の非ゼロ値も予測する。[2][10] 2000年、クレイ数学研究所はこれを賞金100万ドルのミレニアム懸賞問題に指定し、アンドリュー・ワイルズが階数の問題を扱う公式問題文を作成した。[1][2][9]

## OpenAIによる2026年12月の2回の発表

2026年12月、OpenAIは公開リポジトリ `openai/math` において、2回にわたりプレプリント論文と機械検証可能なコードを公開した。[5][6][10]

| 項目 | 12月19日公開分 | 12月25日付公開分 |
| --- | --- | --- |
| 原稿数 | 論文4本 | 論文8本 |
| 主張される範囲 | 有理数体上のすべての楕円曲線に対する階数部分 | 代数体上のアーベル多様体に対する完全公式 |
| 懸賞問題との関係 | ミレニアム懸賞問題の公式命題を網羅 | 元の懸賞問題の命題よりも広範 |
| コンピュータ検証 | 48件中48件合格（2026年12月24日） | 88件中88件合格（2026年12月29日） |

12月25日付の8本の原稿は、2026年12月27日（日曜日）にOpenAIの公開リポジトリへアップロードされた。[10] アーベル多様体とは楕円曲線の高次元における類似物であり、代数体とは分数から構築されるより広い数の体系である。[6] OpenAIの12月25日の文書には、関連するいくつかの一般的な問題が依然として未解決であることも記されている。[6][10]

## コンピュータ検証で確認されたことと残された課題

OpenAIは、すべての論理的ステップをコンピュータで検証できるプログラミング言語であるLeanを用いて証明を記述した。[7][11] MITの数学者Andrew V. Sutherlandは、エクスポートされた証明をダウンロードし、隔離されたコンピュータ上で独立した検証を実行した。[7] 12月19日公開分のファイルは、12月24日に同氏による48件の検証すべてに合格した。[8]

2026年12月29日（06:46 UTC）時点で、11の対象命題にわたる88件の検証すべてが合格し、88件中70件としていた12月28日の初期報告が更新された。[7][10] 公開されたそのままのコードで2つの命題が合格し、残りの9つは命題自体を変更しないOpenAIからの2つの小さなパッチ（31行の追加、12行の削除）を適用した後に合格した。[7] 修正前のコミットでは、Lean独自のチェッカーがこれら9件のエクスポートを完了する前にメモリ不足に陥っていた。[7]

Sutherlandは、機械検証だけでは答えが出ない重要な課題を指摘している。それは、コンピュータで検証された命題が論文中の数学的主張と一致しているかを人間が確認しなければならないという点である。[7] 2026年12月23日の更新情報において、クレイ数学研究所は12月19日の公開を歴史的に重要であると評価した。同時に、人間による厳密な理解に到達するまでの道のりは困難を極めるだろうと付け加えた。[4]

## 100万ドルのクレイ懸賞金の状況

2026年12月29日時点で、クレイ数学研究所は100万ドルの賞金を授与していない。[3][4] 同研究所の公式規定では、直接の応募は受け付けておらず、以下の3つの条件が満たされた後にのみ正式な審査が開始される。[3]

- 証明が研究所の規定を満たす媒体に掲載されること。
- 掲載から少なくとも2年間が経過すること。
- 証明が世界の数学界において一般的な承認を得ること。

またThe Vergeの報道によると、クレイ数学研究所の所長であるMartin Bridsonは以前、AIを用いて作成された解答が賞の対象となるかどうかは不明確であると述べていた。[9]

## この問題が重要である理由

楕円曲線は、フェルマーの最終定理の証明をはじめ、数学の多くの分野に登場する。[1] また、巨大な数を素因数分解する手法や、データを保護する数学である暗号技術にも利用されている。[1]

2026年12月23日の更新情報において、クレイ数学研究所は12月19日のBSD予想に関する発表を、2026年に先行して起きたAI支援による数学上の主張2件と並べて位置づけた。[4] それらは、ナビエ・ストークス問題に関する主張についての2026年9月の声明と、リーマン予想の形式検証済み証明に関する2026年11月20日の発表である。[4]

## よくある質問

### バーチ・スウィンナートン＝ダイアー予想は証明されたのですか？

2026年12月29日時点では、公式には認められていません。OpenAIは2026年12月にこの予想を証明したと発表し、コンピュータで読み取り可能な証明はMITの数学者が実施した88件すべての検証に合格しました。しかし、論文はまだ学術誌に掲載されておらず、数学者の間で一般的な合意には至っていません。 [4][7][10]

### バーチ・スウィンナートン＝ダイアー予想とは簡単に言うとどのような内容ですか？

L関数と呼ばれる補助関数によって、楕円曲線の方程式が有限個の分数解を持つか、無限個の分数解を持つかがわかるという予測です。より強い形式の予想では、その関数の最初の非ゼロ値も予測します。 [1][2][11]

### OpenAIによるバーチ・スウィンナートン＝ダイアー予想の証明は誰が検証したのですか？

MITの数学者Andrew V. Sutherlandが、隔離されたマシン上でOpenAIのLean証明ファイルを独自に検証しました。12月24日の同氏のページでは階数の証明について48件中48件の検証合格が記録され、12月29日の更新では完全公式の公開分について88件中88件の合格が記録されました。 [7][8]

### OpenAIはバーチ・スウィンナートン＝ダイアー予想の賞金100万ドルを受け取るのでしょうか？

2026年12月29日時点で賞金は授与されていません。クレイ数学研究所の規定では、学術誌への掲載、2年間の待機期間、数学者らによる幅広い承認が必要とされており、同研究所のMartin Bridson所長はAIによる解答に受賞資格があるかは不明確であると述べています。 [3][9]

### バーチ・スウィンナートン＝ダイアー予想に関するOpenAIの12月19日と12月25日の論文の違いは何ですか？

12月19日の公開分には、有理数体上の楕円曲線に対する予想の階数部分を扱った4本の論文が含まれています。12月25日付（12月27日公開）の公開分には、より広範な代数体上のアーベル多様体に対する完全公式を主張する8本の論文が含まれています。 [5][6][10]

### バーチ・スウィンナートン＝ダイアー予想の証明が認められるまでには、今後何が必要ですか？

数学者が、コンピュータで検証されたLeanの命題が論文内の主張と正確に一致しているかを確認し、人間向けの論理展開を精読する必要があります。また、規定を満たす学術媒体に掲載され、少なくとも2年間の精査に耐えなければなりません。 [3][4][7]

## 引用できる文

- クレイ数学研究所は2000年、賞金100万ドルのミレニアム懸賞問題7題の1つとしてバーチ・スウィンナートン＝ダイアー予想を選定した。 [1][4]
- OpenAIは2026年12月19日に予想の階数部分の証明を主張する4本の論文を公開し、12月27日には完全公式の証明を主張する12月25日付の論文8本を投稿した。 [5][6][10]
- MITの数学者Andrew V. Sutherlandは2026年12月24日、階数に関する公開分についてLeanの検証48件中48件すべてが合格したと報告した。 [8]
- 2026年12月29日（06:46 UTC）時点で、Sutherlandは完全公式の公開分について、著者による2つの小さなパッチを使用した9件を含め、Leanの検証88件中88件すべてが合格したと報告した。 [7]
- Sutherlandは、機械検証だけでは形式化された命題が論文内の主張と一致していることを確認できないと指摘した。 [7]
- 2026年12月23日、クレイ数学研究所は、発表から人間による厳密な理解に至るまでの道のりは困難を極めるだろうと述べた。 [4]
- クレイ数学研究所の規定では、賞の審査には適格な媒体への掲載、2年間の待機期間、および世界の数学界による一般的な承認が必要とされる。 [3]

## 年表

- 2000: クレイ数学研究所がこの予想を賞金100万ドルのミレニアム懸賞問題7題の1つに指定。 [1][4]
- 2026-12-19: OpenAIが予想の階数部分の証明を主張する4本のプレプリントとLeanファイルを公開。 [5][9]
- 2026-12-23: クレイ数学研究所が更新情報を公開し、この発表と今後の人間による困難な査読作業に言及。 [4]
- 2026-12-24: MITの数学者Andrew V. Sutherlandが、12月19日公開分についてLeanの検証48件中48件の合格を報告。 [8]
- 2026-12-27: OpenAIが代数体上のアーベル多様体に対する完全公式を主張する12月25日付の原稿8本をアップロード。 [6][10]
- 2026-12-29: SutherlandがMITの検証ページを更新し、06:46 UTC時点でLeanの検証88件中88件すべてが合格したことを表示。 [7]

## 出典

1. Birch and Swinnerton-Dyer Conjecture. Clay Mathematics Institute. https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/ (閲覧 2026-12-29; tier 2: academic or news)
2. The Birch and Swinnerton-Dyer Conjecture (Andrew Wiles). Clay Mathematics Institute. https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf (閲覧 2026-12-29; tier 2: academic or news)
3. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (閲覧 2026-12-29; tier 2: academic or news)
4. Millennium Prize Problems Update. Clay Mathematics Institute. 公開 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (閲覧 2026-12-29; tier 2: academic or news)
5. History (openai/math). OpenAI. https://github.com/openai/math/blob/main/history.md (閲覧 2026-12-29; tier 3: official site)
6. The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields. OpenAI. 公開 2026-12-25. https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md (閲覧 2026-12-29; tier 3: official site)
7. Verification files for Lean proofs of the Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields and related results. Andrew V. Sutherland, MIT. 公開 2026-12-29. https://math.mit.edu/~drew/full-bsd/ (閲覧 2026-12-29; tier 2: academic or news)
8. Verification files for Lean proofs of the weak Birch and Swinnerton-Dyer conjecture and related results. Andrew V. Sutherland, MIT. 公開 2026-12-24. https://math.mit.edu/~drew/openai-bsd/index.html (閲覧 2026-12-29; tier 2: academic or news)
9. OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics. The Verge. 公開 2026-12-20. https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem (閲覧 2026-12-29; tier 2: academic or news)
10. OpenAI Claims the Full Birch and Swinnerton-Dyer Formula, and Mathematicians Must Now Test It. Latin Times. 公開 2026-12-28. https://www.latintimes.com/openai-claims-full-birch-swinnerton-dyer-proof-603553 (閲覧 2026-12-29; tier 2: academic or news)
11. OpenAI says its AI proved the Birch and Swinnerton-Dyer rank conjecture. TNW. 公開 2026-12-20. https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof (閲覧 2026-12-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "バーチ・スウィンナートン＝ダイアー予想." 版 eac0fbee, 2026-12-29. https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture
---

Canonical page: [https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture)
