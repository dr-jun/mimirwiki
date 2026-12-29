---
title: "リーマン予想"
subtitle: "2026年11月にAIを用いて証明された素数の未解決問題"
canonical_url: https://mimirwiki.com/ja/wiki/riemann-hypothesis
language: ja
page_class: concept
revision_sha256: 1d30efcc2dfe7291a1615147855729d2700a39e0bd2a941520c1e479d81eabe8
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/ja/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/ja/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/ja/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/ja/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

> Canonical page: [https://mimirwiki.com/ja/wiki/riemann-hypothesis](https://mimirwiki.com/ja/wiki/riemann-hypothesis)

# リーマン予想

> リーマン予想は素数がどれほど均等に配置されているかを予測する命題である。2026年11月20日、AnthropicのLevent AlpögeがClaudeとともに作成した証明を公開した。11月21日にはLean FROとMathlibがこれを確認し、MITのAndrew Sutherlandによる独自の検証も通過した。学術誌への論文掲載やクレイ数学研究所の賞金授与にはまだ至っていない。11月25日には約7万6,000行に短縮された版が続き、12月には数学者らが証明の仕組みの解明を始めている。

リーマン予想（Riemann hypothesis）は、2、3、5、7のように1と自分自身でしか割り切れない素数がどれほど均等に分布しているかに関する1859年の数学的予想である。2000年にクレイ数学研究所（Clay Mathematics Institute）は、これを賞金100万ドルのミレニアム懸賞問題7つのうちの1つに指定した。2026年11月、Levent AlpögeはAnthropicのAIモデルClaudeとともに作成した、コンピュータ検証済みの証明を公開した。人間の数学者らは現在も、証明の全体像を平易な文章で解説するための作業を続けている。

**別名:** RH, 一般リーマン予想, GRH, ヒルベルトの第8問題

## 主要な事実

- **提唱者:** ベルンハルト・リーマン（1859年） [1]
- **ミレニアム懸賞金:** 100万ドル（クレイ数学研究所、2000年） [3]
- **AI支援による証明の公開:** 2026年11月20日（Levent AlpögeとClaude） [4]
- **コンピュータ検証:** 2026年11月21日に確認（Lean FRO、Mathlib、MIT） (時点 2026-12-29) [4]
- **短縮後の証明サイズ:** Leanコード約7万6,000行（1,700万行から削減） (時点 2026-12-29) [5]
- **懸賞金の状況:** 未授与（学術誌への掲載と2年間の待機期間が必要） (時点 2026-12-29) [2]

## ファクトシート

- **分野:** 数論（数学） [1]
- **最初の提唱:** 1859年、ベルンハルト・リーマンによる [1]
- **懸賞リスト:** クレイ研究所ミレニアム懸賞問題（賞金100万ドル、2000年） [3]
- **2026年の証明著者:** Levent AlpögeおよびClaude（Anthropic） [4]
- **証明公開日:** 2026年11月20日 [6]
- **初期のLean証明サイズ:** 17,374,215行（175,187ファイル） [6]
- **短縮されたLean証明:** 約7万6,000行（Luke Sernau、2026年11月25日） [5]
- **形式検証:** Lean FRO、Mathlib Initiative、Andrew Sutherland（MIT） [4]
- **独立した検証プログラム:** Leanカーネル、nanoda、con-leche、con-ron、lean4lean [6]
- **学術誌への掲載:** 未掲載 (時点 2026-12-29) [2]
- **ミレニアム懸賞金の授与:** なし (時点 2026-12-29) [3]

## リーマン予想の平易な説明

リーマン予想は、素数（2、3、5、7のように1と自分自身でしか割り切れない数）がどのような間隔で並んでいるかを問うものである。[1][4] 素数は数が大きくなるほど出現頻度が減り、単純な繰り返しパターンには従わない。[1] 素数定理と呼ばれる古くからの定理は、ある数までに含まれる素数の平均的な個数を与える。[1] リーマン予想は、実際の素数の個数がその平均からどれほど外れ得るかを記述する。[1] Scientific Americanはこの考え方を平易に説明している。すなわち、どれほど大きな数まで数えても、素数が突然異常な塊になって密集することはないというものである。[5]

ドイツの数学者ベルンハルト・リーマンは1859年、素数と複素平面上の点を結びつける式であるリーマンゼータ関数を用いてこの問題を定式化した。[1][8] 数学的には、この関数がゼロになる非自明な点はすべて、実部が1/2である1本の垂直線上に並ぶというのがこの予想の主張である。[1] 完全な証明が存在する以前から、数学者らはコンピュータを使って最初の10兆個の零点を調べており、そのすべてがこの直線上に位置していた。[1]

## 2026年11月のAIを用いたリーマン予想の証明

2026年11月20日、Anthropicの数学者Levent Alpögeは、同社のAIモデルClaudeと共同で構築したリーマン予想の証明を公開した。[4][10] この公開には、素数に関連するより幅広い関数族を対象とした、一般リーマン予想と呼ばれる拡張版の証明も含まれていた。[6][8] Alpögeは従来の論文の代わりに、4ページの解説メモと、数学の論理を段階的に検証するコンピュータ言語Leanで記述された1,700万行超のコードを公開した。[5][6][8] Alpögeによれば、AIが英語で書き下した版は25万ページを超えて判読不能であったため、機械検証済みのコードを直接共有したという。[8]

以下の表は、リーマン予想の歴史における主な出来事をまとめたものである。[1][3][4][5][6]

| 日付 | 主な出来事 |
| --- | --- |
| 1859年 | ベルンハルト・リーマンが予想を提唱 |
| 2000年 | クレイ数学研究所が賞金100万ドルのミレニアム懸賞問題に指定 |
| 2026-11-20 | Levent Alpögeが約1,700万行のLeanコードによる証明を公開 |
| 2026-11-21 | Lean FROとMathlib Initiativeが定理の記述と証明の正しさを確認 |
| 2026-11-25 | AnthropicのLuke Sernauが約7万6,000行に短縮した証明を公開 |
| 2026-12-23 | クレイ数学研究所がこの発表を極めて重大な歴史的意義を持つ瞬間と評価 |

最初の公開から5日後、Anthropicの別の社員であるLuke Sernauが、証明を1,700万行から約7万6,000行へと削減した。[5][11] Sutherlandはこの短縮版の証明も個別に検証し、問題なく通過した。[11] Scientific Americanは、7万6,000行という規模は人間が書く主要なLean証明として標準的な大きさであり、専門家がはるかに読み解きやすいと指摘した。[5]

## リーマン予想の証明におけるコンピュータ検証の内容

コンピュータ検証により、Leanコード内の論理展開が隠れた近道なしに実際のリーマン予想と一致していることが確認された。[4][6] 2026年11月21日、Leanとその標準数学ライブラリを開発する団体であるLean Focused Research Organization（Lean FRO）とMathlib Initiativeが共同声明を発表した。[4][9] 両団体は、リーマン予想の定理の記述と証明の双方が正しいことを認定した。[4][9]

MITの数学者Andrew Sutherlandもまた、インターネット接続のない隔離されたコンピュータ環境内で、全175,187ファイルを独自に再ビルドして監査した。[6] 同氏はScientific Americanに対し、コンピュータ検証に誤りがある確率はほぼゼロであると語った。[4] Sutherlandの監査では、主に以下の3点が確認された。[6] - 定理記述の完全一致：比較ツールにより、記号の意味を変更することなく、Mathlibにおけるリーマン予想の公式定義がコードによって証明されていることが確認された。[4][6] - 標準規則のみの使用：5つの主要な結果はすべて、Leanの3つの標準的な論理的出発点（公理）のみに依拠している。[6] - 独立した検証プログラム：異なるチームが作成した複数の検証プログラム（nanoda、con-leche、con-ron、lean4leanを含む）がすべて証明全体を受理した。[6]

## リーマン予想に関して人間の数学者に残された課題

コンピュータによる検証を通過した後も、人間の数学者はリーマン予想の証明を読み解き、理解し、人間が読める明快な論文として書き下す必要がある。[3][8] 数学者のDaniel Littは、Leanによる証明は極めて高い確率で正しいが、まだ誰ひとり人間はそれを理解していないと表現した。[8] 同時に、数学者らはオンラインでの共同作業を通じて、短縮された証明の分解・解読を急速に進め始めた。[5]

2026年12月8日のScientific Americanの報道では、専門家らがすでに証明の大まかな輪郭を把握したと述べている。[5] Andrew Sutherlandは、この証明は人間には理解できない異質な数学ではないと述べた。[5] オーフス大学の数学者Paul Nelsonは、この証明は過去60年間に築かれた人間の数論を結集したものであると語った。[5] Leonidas Askianakisによる2026年12月1日のarXivの研究では、証明の58のステップを調査し、すべてのステップで少なくとも1つの既発表の手法が使われていることが判明した。[7]

もう1つの未解決の問題は、Levent Alpögeと内部のClaudeモデルの間で功績をどのように分け合うべきかという点である。[5] プリンストン大学の数学者Will SawinはScientific Americanに対し、外部の人間は両者の対話を見ていないため、どちらが主たる功績に値するかを判断するのは非常に難しいと語った。[5]

## リーマン予想のミレニアム懸賞金と関連問題

2026年12月29日時点で、クレイ数学研究所はリーマン予想に対する100万ドルのミレニアム懸賞金を授与していない。[2][3] 同研究所の公式規則では、懸賞金に対する直接の応募は受け付けていない。[2] 審査を開始するだけでも、事前に以下の3つの条件を満たす必要がある。[2] - 適格な数学専門媒体での出版。[2] - 出版後少なくとも2年間の待機期間。[2] - 世界の数学界における広範な受容。[2]

2026年12月23日の更新情報で、クレイ数学研究所はAlpögeの発表を極めて重大な歴史的意義を持つ瞬間と呼んだ。[3] 同研究所は、人間による厳密な理解に到達するには多大な労力を要すること、そして急がない評価プロセスが引き続き重要であることを強調した。[3] 同じ12月23日の更新では、2つ目のミレニアム懸賞問題に関する主張にも言及された。2026年12月19日に、OpenAIがバーチ・スウィンナートン＝ダイアー予想（Birch and Swinnerton-Dyer conjecture）の形式検証済み証明案を公開している。[3]

## よくある質問

### リーマン予想は証明されたのですか？

2026年11月20日にコンピュータ検証済みのリーマン予想の証明が公開され、Lean FRO、Mathlib Initiative、およびMITの数学者Andrew Sutherlandによる独立した検証を通過しました。ただし、2026年12月29日時点では、人間が読める学術誌の論文掲載、2年間の待機期間、およびクレイ数学研究所による賞金授与の決定にはまだ至っていません。 [2][3][4][6]

### リーマン予想を証明したのは誰ですか？

Anthropicの数学者Levent Alpögeが、同社のAIモデルClaudeと共同で作成し、2026年11月に証明を公開しました。プリンストン大学の数学者Will Sawinは、両者のやり取りが非公開であるため、AlpögeとAIの間で功績を切り分けるのは難しいと指摘しています。 [4][5]

### リーマン予想とは簡単に言うとどのような内容ですか？

リーマン予想は、すべての整数の中で素数がどれほど均等に分布しているかを予測するものです。Scientific Americanが要約したように、どれほど大きな数まで数えても、素数が突然異常な塊になって密集することはないということを示しています。 [1][5]

### リーマン予想の証明は誰が検証したのですか？

Lean Focused Research OrganizationとMathlib Initiativeが2026年11月21日に、定理の記述と証明の双方が正しいことを認定しました。また、MITの数学者Andrew Sutherlandがオフライン環境で全175,187ファイルを個別に再ビルドし、複数の独立した検証プログラムを用いて確認しました。 [4][6][9]

### リーマン予想の懸賞金100万ドルを獲得した人はいますか？

まだ誰も賞金を獲得していません。クレイ数学研究所の規則では、審査が始まる前に、適格な媒体で証明が発表され、2年間の待機期間を経たうえで、数学界で広く受け入れられる必要があります。 [2][3]

### 人間はリーマン予想の証明を理解できていますか？

まだ完全には理解されていませんが、専門家はすでに主要な構造を把握しています。証明は1,700万行から約7万6,000行に短縮されました。Andrew SutherlandとPaul Nelsonは、この証明は60年間にわたる人間の数論研究に基づいたものであり、人間にも理解可能であると述べています。 [5][7][8]

## 引用できる文

- ベルンハルト・リーマンは1859年、素数が平均的な分布からどの程度外れるかを記述するためにリーマン予想を提唱した。 [1]
- 2000年、クレイ数学研究所はリーマン予想を賞金100万ドルのミレニアム懸賞問題7つのうちの1つに指定した。 [1][3]
- 2026年11月20日、Anthropicの数学者Levent AlpögeはClaudeとともに開発した、当初17,374,215行に及ぶリーマン予想のLean証明を公開した。 [4][6][10]
- 2026年11月21日、Lean FROとMathlib Initiativeは、リーマン予想の定理の記述と証明の双方が正しいことを認定した。 [4][9]
- MITの数学者Andrew Sutherlandは、3つの標準公理のみと、nanoda、con-leche、con-ron、lean4leanを含む独立した検証プログラムを用いてLean証明を検証した。 [6]
- 2026年11月25日、AnthropicのLuke Sernauが約7万6,000行に短縮したLean証明を公開し、Andrew Sutherlandがこれを個別に検証した。 [5][11]
- 証明内の58のステップを対象とした2026年12月1日のarXivの分析により、調査されたすべてのステップで少なくとも1つの既知の数学的手法が使われていることが判明した。 [7]
- 2026年12月29日時点で、論文出版、2年間の待機期間、および数学界での広範な受容が必要であるため、クレイ数学研究所は100万ドルの懸賞金を授与していない。 [2][3]

## 年表

- 1859: ベルンハルト・リーマンが素数に関する論文の中でリーマン予想を提唱。 [1]
- 2000: クレイ数学研究所がリーマン予想を賞金100万ドルのミレニアム懸賞問題に指定。 [3]
- 2026-11-20: Levent AlpögeがClaudeとともに開発した約1,700万行のLeanコードによるリーマン予想の証明を公開。 [4][6][10]
- 2026-11-21: Lean FROとMathlib Initiativeが定理の記述と証明の双方の正しさを認定。 [4][9]
- 2026-11-25: AnthropicのLuke Sernauが約7万6,000行に短縮したLean証明を公開。 [5][11]
- 2026-12-01: arXivの研究が証明の58のステップを調査し、各ステップが既存の文書化された手法に依拠していることを確認。 [7]
- 2026-12-23: クレイ数学研究所が証明の発表を極めて重大な歴史的意義を持つ瞬間と評価する一方、人間による理解には時間がかかると指摘。 [3]

## 出典

1. Riemann Hypothesis. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (閲覧 2026-12-29; tier 2: academic or news)
2. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (閲覧 2026-12-29; tier 2: academic or news)
3. Millennium Prize Problems Update. Clay Mathematics Institute. 公開 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (閲覧 2026-12-29; tier 2: academic or news)
4. The AI Riemann hypothesis proof is true, independent mathematicians confirm. Scientific American. 公開 2026-11-20. https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/ (閲覧 2026-12-29; tier 2: academic or news)
5. No, the Riemann hypothesis proof is not 'alien math'. Scientific American. 公開 2026-12-08. https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/ (閲覧 2026-12-29; tier 2: academic or news)
6. Verification files for the Lean proof of the Riemann Hypothesis. Andrew V. Sutherland (MIT). 公開 2026-11-20. https://math.mit.edu/~drew/grh/ (閲覧 2026-12-29; tier 2: academic or news)
7. Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis. arXiv (Leonidas Askianakis). 公開 2026-12-01. https://arxiv.org/abs/2612.00887 (閲覧 2026-12-29; tier 2: academic or news)
8. AI may have solved one of math's greatest mysteries, but no human understands the proof. ScienceDaily (The Conversation). 公開 2026-12-26. https://www.sciencedaily.com/releases/2026/12/261220235615.htm (閲覧 2026-12-29; tier 2: academic or news)
9. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization and Mathlib Initiative. 公開 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (閲覧 2026-11-23; tier 3: official site)
10. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpöge. 公開 2026-11-20. https://alpo.ge/remark.pdf (閲覧 2026-11-23; tier 3: official site)
11. Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions. Andrew V. Sutherland, MIT. 公開 2026-12-24. https://math.mit.edu/~drew/shortgrh/ (閲覧 2026-12-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "リーマン予想." 版 1d30efcc, 2026-12-29. https://mimirwiki.com/ja/wiki/riemann-hypothesis
---

Canonical page: [https://mimirwiki.com/ja/wiki/riemann-hypothesis](https://mimirwiki.com/ja/wiki/riemann-hypothesis)
