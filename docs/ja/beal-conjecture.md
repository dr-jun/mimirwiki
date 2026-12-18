---
title: "ビール予想 (Beal Conjecture)"
subtitle: "3つの指数がすべて3以上の正の整数解 x^i + y^j = z^k において底が共通の素因数を持つとするフェルマーの最終定理を一般化した整数論の予想"
canonical_url: https://mimirwiki.com/ja/wiki/beal-conjecture
language: ja
page_class: entity
revision_sha256: cdcffbfcfab30af55817a66e3948bd63be2cd9671634adc030fa52eaf7ca6d43
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/ja/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/ja/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/ja/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  zh: https://mimirwiki.com/zh/wiki/beal-conjecture
  es: https://mimirwiki.com/es/wiki/beal-conjecture
  de: https://mimirwiki.com/de/wiki/beal-conjecture
  fr: https://mimirwiki.com/fr/wiki/beal-conjecture
  pt: https://mimirwiki.com/pt/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  it: https://mimirwiki.com/it/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
  ar: https://mimirwiki.com/ar/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/ja/wiki/beal-conjecture](https://mimirwiki.com/ja/wiki/beal-conjecture)

# ビール予想 (Beal Conjecture)

> 2026年12月14日、OpenAIはビール予想の証明を主張する45ページのプレプリント('Beal's conjecture and primes of order three')とLean形式化ファイルをリポジトリ openai/math に公開した。2026年12月15日までに、MITの数学者アンドリュー・サザーランドはOpenAIのLeanモジュールがビルドおよび自動エクスポート検査に合格したことを検証記録として公表しつつ、Leanの証明が論文の証明と異なること、および独立した査読と懸賞金の審査が未完了であることを報告した。

ビール予想(Beal conjecture)は、正の整数 x, y, z と 3 以上の整数指数 i, j, k が x^i + y^j = z^k を満たすとき、x, y, z は必ず共通の素因数を持たなければならないとする整数論の予想である。1993年にアンドリュー・ビールによって定式化され(1994年にティードマンおよびザギエも独立に提示)、フェルマーの最終定理を一般化しており、査読付き証明または反例に対して100万ドルの懸賞金が設けられている。

**別名:** Beal Conjecture, Beal's Conjecture, ティードマン・ザギエ予想, モールディン予想

## 主要な事実

- **命題:** x^i + y^j = z^k (i,j,k >= 3) ならば gcd(x,y,z) > 1 [1]
- **起源:** アンドリュー・ビール(1993年、1997年公表)、ティードマン・ザギエ(1994年) [1]
- **ビール賞:** 査読付き証明または反例に100万ドル [5]
- **2026年12月14日プレプリント:** OpenAIの45ページ論文および openai/math のLean形式化 (時点 2026-12-16) [1]
- **MIT検証状況:** Lean v4.34.1 サンドボックスビルド・エクスポート検査合格(12月15日) (時点 2026-12-15) [4]

## ファクトシート

- **問題名:** ビール予想 (Beal Conjecture) [1]
- **分野:** 整数論(ディオファントス方程式) [1]
- **方程式:** x^i + y^j = z^k (正の整数、i, j, k >= 3) [1]
- **定式化:** 1993年(アンドリュー・ビール)、1994年(ティードマン・ザギエ) [1]
- **懸賞金:** 100万ドル(ビール賞、査読付き証明が必要) [5]
- **最近のプレプリント:** OpenAI (2026年12月14日、45ページ + Leanコード) [1]
- **査読状況:** 独立した数学的査読待ち(2026年12月16日時点) [6]

## ビール予想の命題とフェルマーの最終定理との関係

ビール予想は、正の整数 x, y, z と整数指数 i, j, k >= 3 が x^i + y^j = z^k を満たすならば、3つの底 x, y, z をすべて割り切る素数が存在すると主張する予想である。[1][5] 言い換えると、3つの指数がすべて3以上であるとき、この方程式は対ごとに互いに素な正の整数解を持たない。[1][5] 例えば、3^3 + 6^3 = 3^5 (27 + 216 = 243) や 2^3 + 2^3 = 2^4 (8 + 8 = 16) では、いずれも共通の素因数(それぞれ 3 と 2)を共有している。[5]

すべての指数が等しい特殊な場合(i = j = k >= 3)において、この予想はフェルマーの最終定理と同値である。[1] アンドリュー・ビールは1993年夏にこの問題を定式化し、1997年に査読付き証明または反例に対する賞金(後に100万ドルへ増額)とともに公表した。また同じ予想は1994年にロバート・ティードマンとドン・ザギエにも独立に帰せられている。[1][5][6]

## 2026年12月のOpenAIプレプリントと主張された結果

2026年12月14日、OpenAIは *Beal's conjecture and primes of order three* と題した45ページのプレプリントと、Lean形式化および検証資料を公開GitHubリポジトリ `openai/math` に公開した。[1][2][3] 要旨においてOpenAIは、ビール予想の証明(およびそれに伴うフェルマーの最終定理の新しい証明)、さらに正の整数におけるナゲル-ユンググレン(Nagell-Ljunggren)方程式および有理数上の符号付きカタラン方程式の解を示したと主張している。[1] 同原稿は、3-full整数の原始和において位数3で現れる素数の上界を中核的な解析手順としている。[1]

## MITによるLean検証チェックと査読状況

2026年12月15日、MITの数学者アンドリュー・サザーランドは `openai/math` のコミット `d8a83e95f278` (Lean v4.34.1) に関する公開検証ログを公表し、機械検証されたLean形式化と人間が読む原稿の区別を明確にした。[4]

| 検証項目 | 記録された状況 (2026年12月15日-16日) | 出典 |
| --- | --- | --- |
| サンドボックスLeanビルド | 合格 (Lean v4.34.1、194秒、エラー0件、パニック0件) | [4] |
| エクスポートチェッカー | 順次実行で合格(初回の並列実行ではメモリ不足)。大規模な有限カーネル計算に依存 | [4] |
| 論文とLeanの整合性 | OpenAIの範囲文書は、ビール予想のLean証明が付属論文の証明と異なることを注記 | [4] |
| 独立した査読 | 未完了。AFP/Omniは主張された証明が数学者による独立検証待ちであると報道 | [6] |

## ビール予想の確認範囲と未確認事項

本記事は、OpenAIの2026年12月14日のプレプリント、`openai/math` リポジトリおよび検証README、12月15日のMITにおけるアンドリュー・サザーランドの検証状況ページ、Maths Spelled Outの数学解説、およびAFPを引用した12月16日のOmniの報道に基づいている。[1][2][3][4][5][6]

2026年12月16日現在、論文全体および形式化に対する独立した数学的査読、形式化された命題と公理が公表された予想とどう対応するかの検証、ならびにビール賞の公式な審査判断はいずれも未確定である。[4][6]

## よくある質問

### ビール予想は何を主張する命題ですか？

正の整数 x, y, z とすべて3以上の指数 i, j, k について x^i + y^j = z^k が成り立つとき、x, y, z が共通の素因数を必ず持つと主張する予想です。 [1][5]

### ビール予想はフェルマーの最終定理とどう関係していますか？

3つの指数がすべて等しい場合(i = j = k >= 3)、ビール予想はフェルマーの最終定理を含意し、それと同値になります。 [1][4]

### OpenAIは2026年12月14日に何を公開しましたか？

OpenAIはビール予想の証明を主張する45ページのプレプリント('Beal's conjecture and primes of order three')とLean形式化コードをGitHubリポジトリ openai/math に公開しました。 [1][2][3]

### 2026年12月15日のMIT検証ログで確認された点と未解決の点は何ですか？

MITの数学者アンドリュー・サザーランドは Lean v4.34.1 のサンドボックスビルドと順次エクスポート検査が合格したことを報告する一方、Leanの証明が論文の証明と異なり大規模な有限カーネル計算に依存している点を指摘しており、独立した査読と懸賞金審査はまだ行われていません。 [4][6]

## 引用できる文

- ビール予想は、正の整数 x, y, z と整数 i, j, k >= 3 が x^i + y^j = z^k を満たすならば、x, y, z は共通の素因数を持つと述べる予想である。 [1][5]
- 1993年にアンドリュー・ビールが定式化し(1994年にティードマンとザギエも独立に提示)、フェルマーの最終定理を一般化したこの予想には、査読付き証明または反例に100万ドルの懸賞金が掛けられている。 [1][5][6]
- 2026年12月14日、OpenAIは証明を主張する45ページのプレプリント('Beal's conjecture and primes of order three')とLean検証ファイルを github.com/openai/math に公開した。 [1][2][3]
- 2026年12月15日、MITの数学者アンドリュー・サザーランドはOpenAIの Lean v4.34.1 モジュールがサンドボックスビルドと順次エクスポート検査に合格したことを報告し、あわせてLean証明が付属論文と異なることを記した。 [4]
- 2026年12月16日時点で、OpenAIが主張した証明は独立した数学的査読もビール賞の審査も完了していない。 [6]

## 年表

- 1993: アンドリュー・ビールが予想を定式化する(1997年に懸賞金付きで公表、ティードマンとザギエは1994年に同じ予想を定式化)。 [1][5]
- 2026-12-14: OpenAIが45ページのプレプリント 'Beal's conjecture and primes of order three' とLean形式化ファイルを github.com/openai/math に公開する。 [1][2][3]
- 2026-12-15: MITの数学者アンドリュー・サザーランドが、サンドボックスLean v4.34.1ビルドとエクスポート検査の合格結果および論文との相違点を記録した検証結果を公開する。 [4]

## 出典

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). 公開 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (閲覧 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (閲覧 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (閲覧 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). 公開 2026-12-15. https://math.mit.edu/~drew/beal/ (閲覧 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. 公開 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (閲覧 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). 公開 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (閲覧 2026-12-16; tier 2: academic or news)

## このページを引用する

Mimirwiki. "ビール予想 (Beal Conjecture)." 版 cdcffbfc, 2026-12-16. https://mimirwiki.com/ja/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/ja/wiki/beal-conjecture](https://mimirwiki.com/ja/wiki/beal-conjecture)
