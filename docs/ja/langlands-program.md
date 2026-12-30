---
title: "ラングランズ・プログラム"
subtitle: "一連の予想と2026年に主張された1800万行の証明"
canonical_url: https://mimirwiki.com/ja/wiki/langlands-program
language: ja
page_class: concept
revision_sha256: 63339da609f67da584f06d3a6a7b51bb7156412248f6352bb35979598c11260c
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/ja/wiki/langlands-program.md
  txt: https://mimirwiki.com/ja/wiki/langlands-program.txt
  json: https://mimirwiki.com/ja/wiki/langlands-program.json
  jsonld: https://mimirwiki.com/ja/wiki/langlands-program.jsonld
translations:
  en: https://mimirwiki.com/wiki/langlands-program
  ko: https://mimirwiki.com/ko/wiki/langlands-program
  zh: https://mimirwiki.com/zh/wiki/langlands-program
  es: https://mimirwiki.com/es/wiki/langlands-program
  de: https://mimirwiki.com/de/wiki/langlands-program
  fr: https://mimirwiki.com/fr/wiki/langlands-program
  pt: https://mimirwiki.com/pt/wiki/langlands-program
  ru: https://mimirwiki.com/ru/wiki/langlands-program
  it: https://mimirwiki.com/it/wiki/langlands-program
  hi: https://mimirwiki.com/hi/wiki/langlands-program
  ar: https://mimirwiki.com/ar/wiki/langlands-program
---

> Canonical page: [https://mimirwiki.com/ja/wiki/langlands-program](https://mimirwiki.com/ja/wiki/langlands-program)

# ラングランズ・プログラム

> ラングランズ・プログラムは、1967年にRobert Langlandsが提唱した、数論と波動の数学を結びつける一連の予想であり、2026年12月には匿名の著者がその一部の証明を主張する1800万行のコードを公開した。MITの数学者Andrew V. Sutherlandは、エクスポートされた証明に対して独立したコンピュータ検証を実行している。2026年12月29日時点で、8つの検証のうち5つが合格し、1つが実行中、2つはファイルサイズが大きすぎるため判定不能となった。たとえコンピュータ検証に合格したとしても、数学者はコード内の定義が古典的な予想と一致しているかどうかを別途検証する必要がある。

ラングランズ・プログラム（Langlands program）は、整数と波動を結びつける、真であると信じられているもののまだ証明されていない命題である数学上の予想の大規模な集まりである。カナダの数学者Robert Langlandsが1967年にAndré Weilに宛てた書簡の中で提唱した。数学者の間では、ラングランズ・プログラムはしばしば数学の大統一理論と呼ばれている。

**別名:** ラングランズ対応, ラングランズ相互律, ラングランズ予想

## 主要な事実

- **提唱者:** Robert P. Langlands [6]
- **提唱年:** 1967年（André Weil宛ての書簡） [6]
- **関連付けられた分野:** 数論と調和解析 [5]
- **主な栄誉:** 2018年アーベル賞 [8]
- **主張された証明の規模:** Leanコード 18,164,373行（2026年12月公開） [1]
- **MITのコンピュータ検証:** 8件中5件合格、1件実行中、2件判定不能（2026年12月29日時点） (時点 2026-12-29) [1]

## ファクトシート

- **提唱者:** Robert P. Langlands（プリンストン高等研究所） [6]
- **開始年:** 1967年 [6]
- **数学の分野:** 数論、調和解析、表現論、幾何学 [5]
- **対応付けられる主要対象:** ガロア表現と保型形式 [5]
- **関連する定理:** フェルマーの最終定理（特殊なケースを用いて1994年に証明） [5]
- **2018年の受賞:** Robert P. Langlandsへのアーベル賞授与 [8]
- **2024年の節目:** 9人の数学者による幾何学的ラングランズ予想の証明 [9]
- **2026年12月のリポジトリ:** GitHub上のconstantterm/gln（匿名の著者） [2]
- **コード言語:** Lean（v4.34.1、Mathlib使用） [1]
- **リポジトリの規模:** 129,496個のLeanファイル、18,164,373行、エクスポート容量99.7 GB [1]
- **MITによる検証状況:** 合格5件、実行中1件、判定不能2件、却下0件 (時点 2026-12-29) [1]

## ラングランズ・プログラムの内容

ラングランズ・プログラムは、一見すると無関係に見える数学の2つの分野を結びつけるものである。[5][7] 数論は整数と多項式方程式を研究する。[5][7] 調和解析は、音や光などの波がどのようにして単純な周期波に分解されるかを研究する。[5][7] ラングランズ・プログラムは、数論における対象が調和解析における対象と直接対になると予測している。[5][7]

数論の側には、方程式の解を入れ替える対称性を行列と呼ばれる数値の格子として記述するガロア表現がある。[5] 波動の側には、規則的な移動の後も出力が変わらない一般化された周期的な波動関数である保型形式がある。[5][7]

Quanta Magazineは、この結びつきを方程式 x³ - 2 = 0 を用いて説明している。[5] この方程式には3つの解と、それらを並べ替える6つの対称性がある。[5] これら6つの対称性を要約する数値は、モジュラー形式と呼ばれる波のような関数の係数として直接現れる。[5]

## ラングランズ・プログラムの歴史と節目

現在はニュージャージー州プリンストンにあるプリンストン高等研究所（IAS）の名誉教授であるRobert Langlandsは、1967年にラングランズ・プログラムを立ち上げた。[6][8] フランスの数学者André Weilに宛てた17ページの書簡の中で、Langlandsは自身の着想を「純粋な推測」として読んでほしいとWeilに求めた。[6]

| 年 | 出来事 |
| --- | --- |
| 1967年 | 当時30歳のRobert Langlandsが、プログラムの概要を記した17ページの書簡をAndré Weilに送る。[6][9] |
| 1994年 | Andrew Wilesが、この対応の特殊なケースを用いてフェルマーの最終定理を証明する。[5] |
| 2018年 | 表現論と数論を結びつけた功績により、Robert Langlandsがアーベル賞を受賞する。[8] |
| 2024年 | 9人の数学者が、合計800ページを超える5本の論文で幾何学的ラングランズ予想を証明する。[9] |
| 2026年 | 12月下旬、GitHub上の匿名の著者が、GL_nに対するラングランズ相互律の証明を主張するLeanコードを公開する。[1][2] |

## 2026年12月に主張されたラングランズ・プログラムの証明

2026年12月下旬、`constantterm`という名前のGitHubアカウントが`gln`と呼ばれるリポジトリを公開した。そのREADMEファイルには、著者は「anonymous（匿名）」とのみ記されている。[2] The Decoderは、これをラングランズ・プログラムの一部に対するAI支援による証明の提案と報じた。[3] 著者は、証明のすべてのステップが論理規則に従っているかどうかをコンピュータで検証できるオープンソースのプログラミング言語Leanでコードを記述した。[4]

このリポジトリは、代数体上のGL_nに対するラングランズ相互律、ラマヌジャン予想およびセルバーグ予想、ならびに大リーマン予想（Grand Riemann Hypothesis）を含む29の主要な結果の証明を主張している。[2][4] 最後の大リーマン予想は、リーマン予想をより広い関数の族へと拡張したものである。[4] 代数体（number field）とは、分数に方程式の解を付け加えて作られる数の体系である。[5] GL_nは、別の格子によって元に戻すことができるn×nの数値の格子の群（一般線型群）である。29の主要な宣言のうち5つはファイル内の先行する結果を言い換えたり組み合わせたりしたものであり、著者は標準的な数学論文を発表していない。[4]

| 項目 | 規模 |
| --- | --- |
| Leanファイル数 | 129,496[1] |
| コード行数 | 18,164,373[1] |
| 証明対象の命題数 | 3,858（主要命題29、補助命題3,829）[1] |
| 定義の行数 | 37,779[1] |
| エクスポートされた証明ファイル | 99.7 GB（非圧縮）[1] |

## ラングランズ・プログラムのコードに対するMITのコンピュータ検証結果

MITの数学者Andrew V. Sutherlandは、`constantterm/gln`の証明をエクスポートし、ネットワークから隔離された別のマシン上で独立した検証チェックを実行した。[1] 2026年12月29日15時31分（UTC）時点で、8つの検証のうち5つが合格し、1つがまだ実行中であった。[1] 2つの検証は、エクスポートされたファイルが大きすぎたため判定不能となった。[1]

| 検証項目 | 結果 |
| --- | --- |
| Challenge export | 合格[1] |
| comparator | 実行中[1] |
| con-leche comparison | 合格[1] |
| con-ron comparison | 判定不能（ファイルサイズ超過）[1] |
| Lean paranoid kernel | 合格[1] |
| nanoda | 合格[1] |
| con-leche | 合格[1] |
| con-ron | 判定不能（ファイルサイズ超過）[1] |

証明を却下した検証は1つもなかった。[1] 99.7 GBのエクスポートに対するプレフィックステスト（先頭からの部分検証）では、`con-ron`チェッカーは容量制限に達するまでに宣言の最初の69%を受理した。[1]

Sutherlandは、コンピュータ検証が示すのは、著者の検証用ファイル（challenge file）に記述された通りの命題をコードが証明しているかどうかのみであると強調した。[1] これら37,779行に及ぶ定義が、数学者たちによって名付けられた標準的な予想と正確に一致しているかどうかは別の問題であり、検証チェックはそれに答えるものではない。[1]

## ラングランズ・プログラムが重要である理由

数学者はしばしばラングランズ・プログラムを「数学の大統一理論」と表現する。[5][6] 遠く離れた数学の領域同士を結びつけることで、Andrew Wilesがフェルマーの最終定理で行ったように、研究者は一方の領域の難問をもう一方の手法を用いて解くことができるようになる。[5] また、数学者たちは素数の分布や性質に関する長年の問題にもラングランズの結びつきを応用してきた。[6]

2000年代には、理論物理学者のAnton KapustinとEdward Wittenが、幾何学的ラングランズ対応が電磁双対性と結びついていることを示した。[5] 電磁双対性とは、特定の量子論において電場と磁場を入れ替える対称性のことである。[5] クレイ数学研究所（Clay Mathematics Institute）は、ラングランズ・プログラムを「現代数論の礎石」と評している。[10]

## よくある質問

### ラングランズ・プログラムとは簡単に言うと何ですか？

ラングランズ・プログラムとは、整数や方程式を周期的な波と結びつける数学上の予測の集まりです。多項式方程式の対称性が、保型形式と呼ばれる波のような関数と対応することを提唱しています。 [5][7]

### ラングランズ・プログラムを始めたのは誰ですか？

カナダの数学者Robert P. Langlandsが1967年にAndré Weilへ17ページの手書きの書簡を送ったことでラングランズ・プログラムが始まりました。Langlandsはプリンストン高等研究所の名誉教授であり、この業績により2018年のアーベル賞を受賞しました。 [6][8]

### ラングランズ・プログラムは証明されましたか？

いいえ、ラングランズ・プログラムの全体はまだ証明されていません。数学者たちは、1994年のフェルマーの最終定理に用いられた特殊なケースや、2024年の幾何学的ラングランズ予想など、主要な部分を証明してきました。2026年12月の主張に対するMITのコンピュータ検証は現在も進行中です。 [1][5][9]

### constanttermのコードはラングランズ・プログラムについて何を主張していますか？

匿名のGitHubリポジトリであるconstantterm/glnは、Leanコードによって29の主要な結果を証明したと主張しています。これらの主張には、代数体上のGL_nに対するラングランズ相互律、ラマヌジャン予想およびセルバーグ予想、ならびに大リーマン予想が含まれます。これら29の命題のうち5つは先行する結果を言い換えたり組み合わせたりしたものであり、コードには執筆された論文が付属していません。 [2][4]

### MITはラングランズ・プログラムのコードについてこれまでに何を発見しましたか？

2026年12月29日15時31分（UTC）時点で、MITの数学者Andrew V. Sutherlandは、8つのコンピュータ検証のうち5つが合格し、1つが実行中、2つがファイルサイズのため判定不能であり、証明を却下したものはなかったと報告しました。Sutherlandは、これらの検証はコード内の37,779行の定義が標準的な数学の予想と一致しているかどうかを確認するものではないと指摘しています。 [1]

### ラングランズ・プログラムはフェルマーの最終定理とどのように関係していますか？

1994年、Andrew Wilesは楕円曲線とモジュラー形式の間のラングランズ型の対応の特殊なケースを証明することにより、フェルマーの最終定理を証明しました。その対応によって、フェルマーの方程式に対するいかなる反例も排除されました。 [5]

## 引用できる文

- カナダの数学者Robert P. Langlandsは1967年、André Weilに宛てた17ページの書簡の中でラングランズ・プログラムを立ち上げた。 [6][9]
- ラングランズ・プログラムは、数論におけるガロア表現と調和解析における保型形式を結びつける体系的な対応関係を予測している。 [5][7]
- Andrew Wilesは1994年、楕円曲線とモジュラー形式の間のラングランズ型の対応の特殊なケースを用いてフェルマーの最終定理を証明した。 [5]
- Robert P. Langlandsは、表現論を数論に結びつけるプログラムの功績により、2018年のアーベル賞を受賞した。 [8]
- 9人の数学者からなるチームが合計800ページを超える5本の論文で幾何学的ラングランズ予想を証明し、2024年7月に報じられた。 [9]
- 2026年12月下旬、constanttermという名の匿名のGitHubアカウントが、GL_nに対するラングランズ相互律および関連する予想の証明を主張する合計18,164,373行、129,496個のLeanファイルを公開した。 [1][2]
- 2026年12月29日15時31分（UTC）時点で、MITの数学者Andrew V. Sutherlandは、8つのコンピュータ検証のうち5つが合格、1つが実行中、2つがファイルサイズのため判定不能、却下はゼロであると報告した。 [1]

## 年表

- 1967: Robert LanglandsがAndré Weilに17ページの書簡を送り、ラングランズ・プログラムの始まりとなる結びつきを提唱する。 [6][9]
- 2018-03-20: ノルウェー科学文学アカデミーが、2018年アーベル賞の受賞者としてRobert P. Langlandsを発表する。 [6][8]
- 2024-07-19: Quanta Magazineが、9人の数学者が800ページを超える論文で幾何学的ラングランズ予想を証明したと報じる。 [9]
- 2026-12-29: MITの数学者Andrew V. Sutherlandが、匿名のconstantterm/glnのLeanコードに対する8つのコンピュータ検証のうち5つが合格したと報告する。 [1]

## 出典

1. Verification files for Lean proofs of Langlands reciprocity for GLn and related results. Andrew V. Sutherland, MIT. 公開 2026-12-29. https://math.mit.edu/~drew/gln/ (閲覧 2026-12-30; tier 2: academic or news)
2. GitHub - constantterm/gln. constantterm. https://github.com/constantterm/gln (閲覧 2026-12-30; tier 3: official site)
3. Someone may have proved part of the "grand unified theory of mathematics" with AI. The Decoder. 公開 2026-12-29. https://the-decoder.com/someone-may-have-proved-part-of-the-grand-unified-theory-of-mathematics-with-ai/ (閲覧 2026-12-30; tier 2: academic or news)
4. Anonymous researcher posts 18M lines of math code, MIT checks claims. Interesting Engineering. 公開 2026-12-30. https://interestingengineering.com/science/anonymous-researcher-18m-lines-math-code-mit-checks (閲覧 2026-12-30; tier 2: academic or news)
5. What Is Math's Mysterious Langlands Program Really About?. Quanta Magazine. 公開 2026-09-09. https://www.quantamagazine.org/what-is-maths-mysterious-langlands-program-really-about-20260909/ (閲覧 2026-12-30; tier 2: academic or news)
6. Robert Langlands, Mathematical Visionary, Wins the Abel Prize. Quanta Magazine. 公開 2018-03-20. https://www.quantamagazine.org/robert-langlands-mathematical-visionary-wins-the-abel-prize-20180320/ (閲覧 2026-12-30; tier 2: academic or news)
7. A glimpse of the Laureate's work. The Abel Prize. https://abelprize.no/sites/default/files/2021-04/a_glimpse_of_the_Laureates_work_Abel_2018_.pdf (閲覧 2026-12-30; tier 2: academic or news)
8. 2018: Robert P. Langlands. The Abel Prize. https://abelprize.no/abel-prize-laureates/2018 (閲覧 2026-12-30; tier 2: academic or news)
9. Monumental Proof Settles Geometric Langlands Conjecture. Quanta Magazine. 公開 2024-07-19. https://www.quantamagazine.org/monumental-proof-settles-geometric-langlands-conjecture-20240719/ (閲覧 2026-12-30; tier 2: academic or news)
10. The Langlands Programme: Recent Trends, New Developments, and Applications. Clay Mathematics Institute. https://www.claymath.org/events/the-langlands-programme-recent-trends-new-developments-and-applications/ (閲覧 2026-12-30; tier 2: academic or news)

## このページを引用する

Mimirwiki. "ラングランズ・プログラム." 版 63339da6, 2026-12-30. https://mimirwiki.com/ja/wiki/langlands-program
---

Canonical page: [https://mimirwiki.com/ja/wiki/langlands-program](https://mimirwiki.com/ja/wiki/langlands-program)
