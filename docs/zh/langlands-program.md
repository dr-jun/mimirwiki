---
title: "朗兰兹纲领"
subtitle: "相关猜想与2026年宣称的1800万行代码证明"
canonical_url: https://mimirwiki.com/zh/wiki/langlands-program
language: zh
page_class: concept
revision_sha256: 8a91f14b3498237aa95e3918d7075fc2424e1e4f56d83a97ad8641c107d18fa4
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/zh/wiki/langlands-program.md
  txt: https://mimirwiki.com/zh/wiki/langlands-program.txt
  json: https://mimirwiki.com/zh/wiki/langlands-program.json
  jsonld: https://mimirwiki.com/zh/wiki/langlands-program.jsonld
translations:
  en: https://mimirwiki.com/wiki/langlands-program
  ko: https://mimirwiki.com/ko/wiki/langlands-program
  ja: https://mimirwiki.com/ja/wiki/langlands-program
  es: https://mimirwiki.com/es/wiki/langlands-program
  de: https://mimirwiki.com/de/wiki/langlands-program
  fr: https://mimirwiki.com/fr/wiki/langlands-program
  pt: https://mimirwiki.com/pt/wiki/langlands-program
  ru: https://mimirwiki.com/ru/wiki/langlands-program
  it: https://mimirwiki.com/it/wiki/langlands-program
  hi: https://mimirwiki.com/hi/wiki/langlands-program
  ar: https://mimirwiki.com/ar/wiki/langlands-program
---

> Canonical page: [https://mimirwiki.com/zh/wiki/langlands-program](https://mimirwiki.com/zh/wiki/langlands-program)

# 朗兰兹纲领

> 朗兰兹纲领是由罗伯特·朗兰兹于1967年发起的一组猜想，它将数论与波的数学联系起来；2026年12月，一位匿名作者发布了1800万行代码，宣称证明了其中一部分。MIT数学家 Andrew V. Sutherland 正在对导出的证明进行独立的计算机检验。截至2026年12月29日，八项检验中有五项通过，一项仍在运行，两项因文件过大而未给出结论。即便计算机检验全部通过，数学家仍须另行核实代码中的定义是否与经典猜想相符。

朗兰兹纲领（Langlands program）是一组庞大的数学猜想（即被认为正确但尚未获证的命题），旨在将整数与波联系起来。加拿大数学家罗伯特·朗兰兹（Robert Langlands）于1967年在致安德烈·韦伊（André Weil）的一封信中发起了这一纲领。数学家常将朗兰兹纲领称为数学的大统一理论。

**别名:** 朗兰兹对应, 朗兰兹互反律, 朗兰兹猜想

## 关键事实

- **发起人:** 罗伯特·P·朗兰兹（Robert P. Langlands） [6]
- **发起时间:** 1967年（致安德烈·韦伊的信） [6]
- **关联领域:** 数论与调和分析 [5]
- **重要荣誉:** 2018年阿贝尔奖 [8]
- **宣称证明规模:** 18,164,373行 Lean 代码（发布于2026年12月） [1]
- **MIT计算机检验:** 8项中5项通过、1项运行中、2项无结论（截至2026年12月29日） (截至 2026-12-29) [1]

## 事实摘要

- **创立者:** 罗伯特·P·朗兰兹（普林斯顿高等研究院） [6]
- **发起年份:** 1967年 [6]
- **数学领域:** 数论、调和分析、表示论、几何学 [5]
- **配对核心对象:** 伽罗瓦表示与自守形式 [5]
- **相关定理:** 费马大定理（1994年利用其特例获证） [5]
- **2018年奖项:** 罗伯特·P·朗兰兹获阿贝尔奖 [8]
- **2024年里程碑:** 九位数学家证明几何朗兰兹猜想 [9]
- **2026年12月代码库:** GitHub 上的 constantterm/gln（匿名作者） [2]
- **代码语言:** Lean（v4.34.1，含 Mathlib） [1]
- **代码库规模:** 129,496个 Lean 文件，18,164,373行，导出文件99.7 GB [1]
- **MIT检验状态:** 5项通过，1项运行中，2项无结论，0项驳回 (截至 2026-12-29) [1]

## 朗兰兹纲领的内容

朗兰兹纲领将初看之下毫无关联的两个数学分支联系在一起。[5][7]数论研究整数与多项式方程。[5][7]调和分析研究声波、光波等波如何分解为简单的周期波。[5][7]朗兰兹纲领预言，数论中的对象与调和分析中的对象存在直接的一一配对关系。[5][7]

在数论一侧是伽罗瓦表示（Galois representations），它将置换方程解的对称性写成名为矩阵的数字网格。[5]在波的一侧是自守形式（automorphic forms），这是一类广义的周期波函数，其输出在经过规则平移后保持不变。[5][7]

《量子杂志》（Quanta Magazine）以方程 x³ - 2 = 0 为例说明了这种联系。[5]该方程有三个解，以及重新排列这些解的六种对称性。[5]概括这六种对称性的数字，直接作为系数出现在一种名为模形式（modular form）的类波函数中。[5]

## 朗兰兹纲领的历史与里程碑

现任新泽西州普林斯顿高等研究院（IAS）荣休教授的罗伯特·朗兰兹于1967年发起了朗兰兹纲领。[6][8]在致法国数学家安德烈·韦伊那封长达17页的信中，朗兰兹请韦伊将他的想法当作“纯粹的推测”来阅读。[6]

| 年份 | 事件 |
| --- | --- |
| 1967年 | 时年30岁的罗伯特·朗兰兹向安德烈·韦伊寄出一封17页的信，勾勒出该纲领的轮廓。[6][9] |
| 1994年 | 安德鲁·怀尔斯（Andrew Wiles）利用该对应的一个特例证明了费马大定理。[5] |
| 2018年 | 罗伯特·朗兰兹因将表示论与数论联系起来而荣获阿贝尔奖。[8] |
| 2024年 | 九位数学家通过五篇总计逾800页的论文证明了几何朗兰兹猜想。[9] |
| 2026年 | 12月下旬，一位匿名 GitHub 作者发布 Lean 代码，宣称证明了 GL_n 的朗兰兹互反律。[1][2] |

## 2026年12月宣称的朗兰兹纲领证明

2026年12月下旬，一个名为 `constantterm` 的 GitHub 账号发布了名为 `gln` 的代码库，其 README 文件仅将作者署名为“匿名”（anonymous）。[2]科技媒体 The Decoder 将其描述为针对朗兰兹纲领部分内容的一项由 AI 辅助的拟议证明。[3]作者使用开源编程语言 Lean 编写了这些代码，该语言可让计算机验证每一个证明步骤是否符合逻辑规则。[4]

该代码库宣称证明了29项主要结果，包括数域上 GL_n 的朗兰兹互反律、拉马努金猜想（Ramanujan conjecture）与塞尔伯格猜想（Selberg conjecture），以及广义黎曼猜想（Grand Riemann Hypothesis）。[2][4]最后一项将黎曼猜想推广到了更广泛的函数族。[4]数域是通过将方程的解添加到分数中而构成的数系。[5]GL_n 是可被另一个网格逆转的 n×n 数字网格所构成的群。在29项主要声明中，有5项是对文件中早期结果的重述或组合，且作者并未发表标准的书面数学论文。[4]

| 项目 | 规模 |
| --- | --- |
| Lean 文件数 | 129,496[1] |
| 代码行数 | 18,164,373[1] |
| 待证命题数 | 3,858（29项主要命题，3,829项辅助命题）[1] |
| 定义行数 | 37,779[1] |
| 导出证明文件 | 99.7 GB（未压缩）[1] |

## MIT计算机检验对朗兰兹纲领代码的检测结果

MIT数学家 Andrew V. Sutherland 导出了 `constantterm/gln` 的证明，并在一台独立的网络隔离计算机上运行了独立验证检验。[1]截至世界标准时间2026年12月29日15时31分，八项检验中有五项通过，一项仍在运行。[1]两项检验因导出文件过大而未给出结论。[1]

| 检验项目 | 结果 |
| --- | --- |
| 待验导出（Challenge export） | 通过[1] |
| comparator | 仍在运行[1] |
| con-leche 比对 | 通过[1] |
| con-ron 比对 | 无结论（文件过大）[1] |
| Lean 严格内核（Lean paranoid kernel） | 通过[1] |
| nanoda | 通过[1] |
| con-leche | 通过[1] |
| con-ron | 无结论（文件过大）[1] |

没有任何一项检验驳回该证明。[1]在对99.7 GB导出文件进行的前缀测试中，`con-ron` 检验器在达到其容量上限前接受了前69%的声明。[1]

Sutherland 强调，计算机检验只能表明代码是否证明了作者在待验文件中所写的确切命题。[1]至于那37,779行定义是否准确对应数学家所称的标准猜想，则是另一个问题，这些检验无法回答。[1]

## 朗兰兹纲领的重要意义

数学家常将朗兰兹纲领描述为“数学的大统一理论”。[5][6]将相距甚远的数学领域联系起来，使研究者能够用一侧的方法解决另一侧的难题，正如安德鲁·怀尔斯证明费马大定理时所做的那样。[5]数学家还将朗兰兹纲领所揭示的联系应用于有关素数分布与性质的长期悬而未决的问题。[6]

21世纪初，理论物理学家安东·卡普斯京（Anton Kapustin）与爱德华·威滕（Edward Witten）证明了几何朗兰兹对应与电磁对偶性（electric-magnetic duality）相关联。[5]电磁对偶性是某些量子理论中将电场与磁场互换的一种对称性。[5]克雷数学研究所（Clay Mathematics Institute）将朗兰兹纲领描述为“现代数论的基石”。[10]

## 常见问题

### 用通俗的话来说，什么是朗兰兹纲领？

朗兰兹纲领是一组将整数、方程与周期波联系起来的数学预言。它提出，多项式方程的对称性与名为自守形式的类波函数相匹配。 [5][7]

### 谁发起了朗兰兹纲领？

加拿大数学家罗伯特·P·朗兰兹于1967年向安德烈·韦伊寄出一封17页的手写信件，从而发起了朗兰兹纲领。朗兰兹是普林斯顿高等研究院的荣休教授，并因这项工作荣获2018年阿贝尔奖。 [6][8]

### 朗兰兹纲领已经被证明了吗？

没有，完整的朗兰兹纲领尚未获证。数学家已经证明了其中的重要部分，包括1994年用于证明费马大定理的一个特例，以及2024年获证的几何朗兰兹猜想。针对2026年12月所宣称证明的MIT计算机检验仍在进行中。 [1][5][9]

### constantterm 代码针对朗兰兹纲领宣称了什么？

匿名 GitHub 代码库 constantterm/gln 宣称用 Lean 代码证明了29项主要结果。这些主张包括数域上 GL_n 的朗兰兹互反律、拉马努金猜想与塞尔伯格猜想，以及广义黎曼猜想。这29项命题中有5项是对早期结果的重述或组合，且代码未附带任何书面论文。 [2][4]

### MIT目前对朗兰兹纲领代码有哪些发现？

截至世界标准时间2026年12月29日15时31分，MIT数学家 Andrew V. Sutherland 报告称，八项计算机检验中有五项通过，一项仍在运行，两项因文件过大未给出结论，且没有任何检验驳回该证明。Sutherland 指出，这些检验并不核实代码中的37,779行定义是否与标准数学猜想相符。 [1]

### 朗兰兹纲领与费马大定理有何关联？

1994年，安德鲁·怀尔斯通过证明椭圆曲线与模形式之间一种朗兰兹式对应的特例，证明了费马大定理。这一对应排除了费马方程存在任何反例的可能。 [5]

## 可引用的句子

- 加拿大数学家罗伯特·P·朗兰兹于1967年在致安德烈·韦伊的一封17页信件中发起了朗兰兹纲领。 [6][9]
- 朗兰兹纲领预言了将数论中的伽罗瓦表示与调和分析中的自守形式联系起来的系统性对应关系。 [5][7]
- 安德鲁·怀尔斯于1994年利用椭圆曲线与模形式之间朗兰兹式对应的一个特例证明了费马大定理。 [5]
- 罗伯特·P·朗兰兹因其将表示论与数论联系起来的纲领而荣获2018年阿贝尔奖。 [8]
- 据2024年7月报道，一个由九位数学家组成的团队通过五篇总计逾800页的论文证明了几何朗兰兹猜想。 [9]
- 2026年12月下旬，一个名为 constantterm 的匿名 GitHub 账号发布了129,496个 Lean 文件，总计18,164,373行代码，宣称证明了 GL_n 的朗兰兹互反律及相关猜想。 [1][2]
- 截至世界标准时间2026年12月29日15时31分，MIT数学家 Andrew V. Sutherland 报告称，八项计算机检验中有五项通过、一项仍在运行、两项因文件大小未给出结论，且驳回数为零。 [1]

## 时间线

- 1967: 罗伯特·朗兰兹向安德烈·韦伊寄出一封17页的信，提出开启朗兰兹纲领的数学联系。 [6][9]
- 2018-03-20: 挪威科学与文学院宣布罗伯特·P·朗兰兹为2018年阿贝尔奖得主。 [6][8]
- 2024-07-19: 《量子杂志》报道称，九位数学家以逾800页的篇幅证明了几何朗兰兹猜想。 [9]
- 2026-12-29: MIT数学家 Andrew V. Sutherland 报告称，针对匿名 constantterm/gln Lean 代码的八项计算机检验已有五项通过。 [1]

## 来源

1. Verification files for Lean proofs of Langlands reciprocity for GLn and related results. Andrew V. Sutherland, MIT. 发布于 2026-12-29. https://math.mit.edu/~drew/gln/ (访问于 2026-12-30; tier 2: academic or news)
2. GitHub - constantterm/gln. constantterm. https://github.com/constantterm/gln (访问于 2026-12-30; tier 3: official site)
3. Someone may have proved part of the "grand unified theory of mathematics" with AI. The Decoder. 发布于 2026-12-29. https://the-decoder.com/someone-may-have-proved-part-of-the-grand-unified-theory-of-mathematics-with-ai/ (访问于 2026-12-30; tier 2: academic or news)
4. Anonymous researcher posts 18M lines of math code, MIT checks claims. Interesting Engineering. 发布于 2026-12-30. https://interestingengineering.com/science/anonymous-researcher-18m-lines-math-code-mit-checks (访问于 2026-12-30; tier 2: academic or news)
5. What Is Math's Mysterious Langlands Program Really About?. Quanta Magazine. 发布于 2026-09-09. https://www.quantamagazine.org/what-is-maths-mysterious-langlands-program-really-about-20260909/ (访问于 2026-12-30; tier 2: academic or news)
6. Robert Langlands, Mathematical Visionary, Wins the Abel Prize. Quanta Magazine. 发布于 2018-03-20. https://www.quantamagazine.org/robert-langlands-mathematical-visionary-wins-the-abel-prize-20180320/ (访问于 2026-12-30; tier 2: academic or news)
7. A glimpse of the Laureate's work. The Abel Prize. https://abelprize.no/sites/default/files/2021-04/a_glimpse_of_the_Laureates_work_Abel_2018_.pdf (访问于 2026-12-30; tier 2: academic or news)
8. 2018: Robert P. Langlands. The Abel Prize. https://abelprize.no/abel-prize-laureates/2018 (访问于 2026-12-30; tier 2: academic or news)
9. Monumental Proof Settles Geometric Langlands Conjecture. Quanta Magazine. 发布于 2024-07-19. https://www.quantamagazine.org/monumental-proof-settles-geometric-langlands-conjecture-20240719/ (访问于 2026-12-30; tier 2: academic or news)
10. The Langlands Programme: Recent Trends, New Developments, and Applications. Clay Mathematics Institute. https://www.claymath.org/events/the-langlands-programme-recent-trends-new-developments-and-applications/ (访问于 2026-12-30; tier 2: academic or news)

## 引用本页

Mimirwiki. "朗兰兹纲领." 版本 8a91f14b, 2026-12-30. https://mimirwiki.com/zh/wiki/langlands-program
---

Canonical page: [https://mimirwiki.com/zh/wiki/langlands-program](https://mimirwiki.com/zh/wiki/langlands-program)
