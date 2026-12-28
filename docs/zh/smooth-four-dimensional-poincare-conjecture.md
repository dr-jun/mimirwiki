---
title: "光滑四维庞加莱猜想"
subtitle: "一个悬而未决数十年的四维球面问题，于2026年12月被证伪"
canonical_url: https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture
language: zh
page_class: concept
revision_sha256: 7c224c272e8e7468f491abeac346c0aa002cf0a69e80bcd4a2d756bee54ef2f0
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 13
alternates:
  md: https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture.md
  txt: https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture.txt
  json: https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture.json
  jsonld: https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/smooth-four-dimensional-poincare-conjecture
  ko: https://mimirwiki.com/ko/wiki/smooth-four-dimensional-poincare-conjecture
  ja: https://mimirwiki.com/ja/wiki/smooth-four-dimensional-poincare-conjecture
  es: https://mimirwiki.com/es/wiki/smooth-four-dimensional-poincare-conjecture
  de: https://mimirwiki.com/de/wiki/smooth-four-dimensional-poincare-conjecture
  fr: https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture
  pt: https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture
  ru: https://mimirwiki.com/ru/wiki/smooth-four-dimensional-poincare-conjecture
  it: https://mimirwiki.com/it/wiki/smooth-four-dimensional-poincare-conjecture
  hi: https://mimirwiki.com/hi/wiki/smooth-four-dimensional-poincare-conjecture
  ar: https://mimirwiki.com/ar/wiki/smooth-four-dimensional-poincare-conjecture
---

> Canonical page: [https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture](https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture)

# 光滑四维庞加莱猜想

> 光滑四维庞加莱猜想（SPC4）不成立。该猜想原本认为，任何通过球面基本检验的光滑四维形状，即使在比较过程中不允许产生任何折痕，也都是标准四维球面。OpenAI于2026年12月4日发布了一份关于反例的经计算机检验的证明。第二份证明由莱文特·阿尔珀格（Levent Alpöge）在Anthropic借助内部版Claude生成，并于12月7日公布。麻省理工学院（MIT）的安德鲁·V·萨瑟兰（Andrew V. Sutherland）重新构建了这两份证明，二者均在12月8日前通过检验。这证实了至少存在一个四维怪球面。关于存在无穷多个四维怪球面的论断，截至2026年12月10日尚未得到全面核验。迈克尔·弗里德曼（Michael Freedman）于1982年证明的条件较宽松的拓扑版本则依然成立。

光滑四维庞加莱猜想（SPC4，亦写作S4PC）指出，任何在拓扑学基本意义上可视作球面的光滑四维形状，即便在最严格的不允许出现折痕的比较标准下，也与标准四维球面完全相同。该猜想已被证伪。2026年12月，两份各自独立的经计算机检验的证明表明反例确实存在：一份由OpenAI于12月4日发布，另一份在Anthropic完成并于12月7日公布；麻省理工学院（MIT）的安德鲁·V·萨瑟兰（Andrew V. Sutherland）在12月8日前对两份证明进行了重新构建与核查。此类反例被称为四维怪球面（exotic 4-sphere）。至于认为此类球面存在无穷多个的进一步论断，截至2026年12月10日尚未得到全面检验。

**别名:** SPC4, S4PC, 光滑4D庞加莱猜想, 光滑四维庞加莱猜想 (Smooth four-dimensional Poincare conjecture)

## 关键事实

- **该猜想是否成立？:** 不成立，至少存在一个反例 (截至 2026-12-08) [1]
- **反例名称:** 四维怪球面（Exotic 4-sphere） [2]
- **经计算机检验的证明:** OpenAI（2026年12月4日）以及Anthropic的莱文特·阿尔珀格（2026年12月7日公布） [1]
- **独立检验:** 麻省理工学院（MIT）安德鲁·V·萨瑟兰（2026年12月8日） [1]
- **尚未完全检验的内容:** 存在无穷多个四维怪球面 (截至 2026-12-10) [2]
- **拓扑版本:** 成立，由迈克尔·弗里德曼于1982年证明 [2]

## 事实摘要

- **领域:** 几何拓扑学 [7]
- **缩写:** SPC4、S4PC [8]
- **结论:** 不成立 (截至 2026-12-27) [1]
- **拓扑版本:** 成立（迈克尔·弗里德曼，1982年） [2]
- **首份证明发布:** 2026年12月4日，OpenAI [3]
- **第二份证明发布:** 2026年12月7日，莱文特·阿尔珀格（Anthropic），由奇普里安·马诺莱斯库（Ciprian Manolescu）公布 [6]
- **第三份证明发布:** 2026年12月12日，OpenAI，采用基于霍瓦诺夫同调（Khovanov homology）的路径 [9]
- **独立检验:** 安德鲁·V·萨瑟兰（MIT），前两份证明 [1]
- **证明语言:** Lean 4 [1]
- **相关未决问题:** 光滑四维舍恩弗里斯猜想（Smooth four-dimensional Schoenflies conjecture） [8]

## 光滑四维庞加莱猜想的内容

光滑四维庞加莱猜想指出，任何通过球面基本检验的光滑四维形状，必定是标准四维球面。[7][8] 四维球面是五维实心球的表面，正如普通球体的表面是二维球面一样。[2]

数学家采用两种标准来比较形状。在较宽松的同胚（homeomorphism）标准下，如果一个形状可以通过拉伸和弯曲变成另一个形状（允许出现折痕），那么这两个形状就是相同的。在更严格的微分同胚（diffeomorphism）标准下，这种形变必须是光滑的，不允许有任何折痕或扭结。[2] 判定球面的基本检验只要求考察该形状内部的每一个闭合回路以及每一个高维球面是否都能像在标准球面中那样收缩为一个点。通过这一检验的形状称为同伦球面（homotopy sphere）。[2][8]

按较宽松标准属于四维球面、但按较严格标准与标准四维球面不同的光滑形状，称为**四维怪球面**。[2][12] 在2009年的一篇论文中，迈克尔·弗里德曼（Michael Freedman）、罗伯特·冈普夫（Robert Gompf）、金·莫里森（Kim Morrison）和凯文·沃克（Kevin Walker）将该猜想称为经典几何拓扑学重大问题中“最后的坚守者”（"last man standing"）。[7]

## 各维度下的庞加莱猜想

庞加莱猜想的结论取决于维度以及所采用的标准。按照较宽松的拓扑标准，它在所有维度下都成立。而按照光滑标准，结论则随维度的不同而变化。[8]

| 维度 | 拓扑版本 | 光滑版本 | 解决者及时间 | 来源 |
| --- | --- | --- | --- | --- |
| 1和2 | 成立 | 成立 | 经典结论 | [8] |
| 3 | 成立 | 成立 | 格里戈里·佩雷尔曼（Grigori Perelman），2002年与2003年 | [8][13] |
| 4 | 成立 | 不成立 | 迈克尔·弗里德曼，1982年（拓扑）；2026年12月的反例（光滑） | [1][2] |
| 5及以上 | 成立 | 取决于具体维度 | 斯蒂芬·斯梅尔（Stephen Smale），20世纪60年代（拓扑）；约翰·米尔诺（John Milnor），1956年（首批怪球面，在7维中发现） | [2][8][12] |

在7维中，算上标准球面并将镜像分开计数，共有28种光滑球面。[2][8] 在大于4的奇数维度中，光滑版本仅在5维和61维中成立，这一结论由王国祯（Wang）和徐宙利（Xu）于2017年最终完成。[8]

## 2026年12月的两份经计算机检验的证明

2026年12月，两份证伪光滑四维庞加莱猜想的证明先后发布，相隔仅三天。两份证明均采用Lean语言编写，计算机可以用这种语言对证明的每一步进行检验。[1]

12月4日，OpenAI向其公开的`openai/math`代码库添加了六份手稿，同时附上了一份证明四维怪球面存在的Lean证明。[3] 这些内容由一个未具名的OpenAI内部模型生成。[5] 手稿描述了构造四维怪球面的两种途径：一种采用源自纽结研究的工具霍瓦诺夫同调（Khovanov homology），另一种则采用源自物理学的磁单极子方程（monopole equations）。[2][3][7] 该Lean证明使用了磁单极子计数法，与手稿中的论证有所不同。[4]

12月7日，斯坦福大学数学家奇普里安·马诺莱斯库（Ciprian Manolescu）公布了第二份Lean证明。该证明由莱文特·阿尔珀格在Anthropic借助该公司内部版本的AI模型Claude生成。[6] 它同样使用了磁单极子，但以不同的方式构造出四维怪球面。随代码附带的两篇说明性论文同样借助Claude生成，发布该成果的团队在谈及这两篇论文时写道：“我们目前还不敢声称理解了这些文档。”[6]

|  | OpenAI | Anthropic |
| --- | --- | --- |
| 发布日期 | 2026年12月4日[3] | 2026年12月7日[1] |
| 制作者 | 未具名的内部模型[5] | 莱文特·阿尔珀格，借助内部版Claude[6] |
| 代码库 | `github.com/openai/math`[1] | `github.com/manolesc/ExoticFourSphere`[1] |
| 磁单极子方程中的对称群 | `SU(2)^4`[6] | `SU(2) × SU(2) × U(1) × U(1)`[6] |
| 规模 | 2,545个模块，417,326行[1] | 6,421个模块，722,721行[1] |
| 安德鲁·V·萨瑟兰的检验结果 | 通过[1] | 通过[1] |

据研究霍瓦诺夫同调方法的斯坦福大学数学家任秋宇（Qiuyu Ren）介绍，12月12日，OpenAI又发布了另一份证明四维怪球面存在的Lean证明，这次采用的是基于霍瓦诺夫同调的路径。[9][10]

## 已确认的内容与未决事项

目前已经确认至少存在一个四维怪球面，这使得光滑四维庞加莱猜想不成立。[1][2] 麻省理工学院数学家安德鲁·V·萨瑟兰从源代码出发重新构建了12月4日和12月7日的两份证明，并分别运行了多个独立的检验程序。两份证明均通过了检验，且仅依赖Lean的三条标准公理，即该系统无需证明便直接接受的基本假设。[1] 两份证明没有共用任何代码，且萨瑟兰证明了它们所证的命题是等价的。[1] 公布该检验结果的页面最后更新于12月8日，因此未涵盖12月12日发布的证明。[1][9]

任秋宇于12月5日写道，OpenAI的Lean文件中的命题看起来是正确的，并表示“我确信S4PC的反证已经存在”。[8] 《科学美国人》（Scientific American）于12月10日报道称，该猜想在四维情形下不成立已得到独立证实。加利福尼亚大学伯克利分校的伊恩·阿戈尔（Ian Agol）在接受该杂志采访时表示：“这是一个时代的终结。”[2]

其他一些论断与问题尚未通过这些检验得到解决。

- **无穷多个四维怪球面**：OpenAI的手稿声称存在无穷多个四维怪球面。《科学美国人》于12月10日报道称，这一点尚未得到全面检验。[2][3]
- **手稿的其余部分**：OpenAI将这些手稿描述为原始研究数据而非打磨成熟的论文，并表示没有附带Lean证明的结论可能存在问题。[5]
- **光滑四维舍恩弗里斯猜想**：该猜想指出，任何挖去一个小球的四维怪球面都无法嵌入标准四维球面之中。任秋宇表示该问题仍然悬而未决。[8]

## 针对四维怪球面的早期尝试与后续研究

在2026年12月之前，数学家们寻找四维怪球面长达数十年，却始终一无所获。[2][7] 2009年，弗里德曼、冈普夫、莫里森和沃克着手利用一个源自霍瓦诺夫同调的量，对一族名为卡佩尔-沙内森球面（Cappell-Shaneson spheres）的候选对象进行测试。在他们公布论文六天后，塞尔曼·阿克布卢特（Selman Akbulut）公布了一份证明，指出他们原计划研究的这些候选对象全都是标准球面。[7]

OpenAI的证明依赖于弗里德曼1982年定理的一部分，而一些数学家此前对该部分持保留态度。[2] Lean代码证明了该定理适用于光滑形状的情形，因此这一情形如今也已经过计算机检验。[1][2]

阿纳尔·阿赫梅多夫（Anar Akhmedov）和B·道格·帕克（B. Doug Park）利用OpenAI的Lean证明中的四维怪球面，构造出了另一种标准四维空间（复射影平面）的怪异版本。他们于2026年12月5日首次公布了预印本，并于12月22日进行了修订。[11]

## 常见问题

### 光滑四维庞加莱猜想成立还是不成立？

不成立。分别于2026年12月4日和12月7日发布的两份经计算机检验的证明均表明四维怪球面存在，麻省理工学院的安德鲁·V·萨瑟兰在12月8日前重新构建并检验了这两份证明。 [1][2]

### 是谁证伪了光滑四维庞加莱猜想？

OpenAI于2026年12月4日发布了首份证明，它由一个未具名的OpenAI内部模型生成。莱文特·阿尔珀格在Anthropic借助内部版Claude生成了第二份证明，斯坦福大学的奇普里安·马诺莱斯库于2026年12月7日将其公布。 [1][3][5][6]

### 这份反证得到验证了吗？

一个反例的存在性已获验证，但一些更宽泛的论断尚未得到验证。安德鲁·V·萨瑟兰的检验涵盖了2026年12月4日和12月7日的两份证明。关于存在无穷多个四维怪球面的论断截至2026年12月10日尚未得到全面检验，OpenAI也表示没有附带Lean证明的结论可能存在问题。 [1][2][5]

### 四维怪球面有多少个？

至少有一个。OpenAI的手稿声称有无穷多个，但《科学美国人》于2026年12月10日报道称该结论尚未得到全面检验。相比之下，在7维中，算上标准球面共有28种光滑球面。 [1][2][3][8]

### 这和千禧年大奖难题是同一个问题吗？

不是。克雷数学研究所（Clay Mathematics Institute）设立的千禧年大奖难题是三维下的原始庞加莱猜想，格里戈里·佩雷尔曼在2002年和2003年公布的预印本中解决了该问题。佩雷尔曼于2010年拒绝了100万美元的奖金。 [2][13]

### 迈克尔·弗里德曼1982年的定理依然成立吗？

是的。该定理采用的是允许出现折痕的较宽松标准，在这一标准下四维庞加莱猜想是成立的。2026年12月的证明仅针对光滑标准。此外，OpenAI的Lean代码还证明了弗里德曼定理中适用于光滑形状的情形。 [1][2][8]

## 可引用的句子

- 光滑四维庞加莱猜想不成立：至少存在一个四维怪球面。 [1][2]
- OpenAI于2026年12月4日发布了六份手稿以及一份证明四维怪球面存在的Lean证明，这些内容由一个未具名的内部模型生成。 [3][5]
- 奇普里安·马诺莱斯库于2026年12月7日公布了第二份Lean证明，该证明由莱文特·阿尔珀格在Anthropic借助内部版Claude生成。 [1][6]
- 麻省理工学院的安德鲁·V·萨瑟兰重新构建了这两份证明，并在2026年12月8日前报告称，二者没有共用任何代码，仅依赖Lean的三条标准公理，且证明了等价的命题。 [1]
- 关于存在无穷多个四维怪球面的论断，截至2026年12月10日尚未得到全面检验。 [2]
- 迈克尔·弗里德曼于1982年证明了四维庞加莱猜想的拓扑版本，该结论依然成立。 [2][8]
- 在2026年12月OpenAI发布其证明之后，光滑四维舍恩弗里斯猜想仍然悬而未决。 [8]

## 时间线

- 1956: 约翰·米尔诺在7维中发现怪球面。 [2][12]
- 1982: 迈克尔·弗里德曼证明四维下的拓扑版本。 [2]
- 2003: 格里戈里·佩雷尔曼完成三维下的证明。 [2][13]
- 2009-06-28: 弗里德曼、冈普夫、莫里森和沃克公布关于测试候选四维怪球面的论文。 [7]
- 2026-12-04: OpenAI发布六份手稿以及一份证明四维怪球面存在的Lean证明。 [3]
- 2026-12-07: 奇普里安·马诺莱斯库公布由莱文特·阿尔珀格在Anthropic生成的Lean证明。 [1][6]
- 2026-12-08: 安德鲁·V·萨瑟兰完成对两份证明的检验。 [1]
- 2026-12-10: 《科学美国人》报道称该猜想在四维下不成立已获独立证实。 [2]
- 2026-12-12: OpenAI发布采用基于霍瓦诺夫同调路径的Lean证明。 [9]

## 来源

1. Verification files for two Lean proofs that the smooth Poincaré conjecture fails in dimension four. Andrew V. Sutherland (MIT). 发布于 2026-12-08. https://math.mit.edu/~drew/exotic4sphere/ (访问于 2026-12-27; tier 2: academic or news)
2. Last big question in topology solved by AI through infinite hordes of exotic spheres. Scientific American. 发布于 2026-12-10. https://www.scientificamerican.com/article/last-big-question-in-topology-solved-by-ai-through-infinite-hordes-of-exotic-spheres/ (访问于 2026-12-27; tier 2: academic or news)
3. openai/math history.md. OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/history.md (访问于 2026-12-27; tier 3: official site)
4. Exotic four-spheres and the smooth Poincaré conjecture. OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/lean/docs/381.md (访问于 2026-12-27; tier 3: official site)
5. Readme. OpenAI (GitHub). https://raw.githubusercontent.com/openai/math/main/README.md (访问于 2026-12-27; tier 3: official site)
6. manolesc/ExoticFourSphere. Ciprian Manolescu (GitHub). 发布于 2026-12-07. https://github.com/manolesc/ExoticFourSphere (访问于 2026-12-27; tier 3: official site)
7. Man and machine thinking about the smooth 4-dimensional Poincaré conjecture. arXiv (Quantum Topology 1, 2010). 发布于 2009-06-28. https://arxiv.org/abs/0906.5177 (访问于 2026-12-27; tier 2: academic or news)
8. Diary 1: Initial thoughts | Qiuyu Ren. Qiuyu Ren (Stanford University). 发布于 2026-12-05. https://web.stanford.edu/~qren18/blog/s4pc/2026-12-05-initial-thoughts.html (访问于 2026-12-27; tier 2: academic or news)
9. Diary 5: The thickened torus category | Qiuyu Ren. Qiuyu Ren (Stanford University). 发布于 2026-12-14. https://web.stanford.edu/~qren18/blog/s4pc/2026-12-14-the-thickened-torus-category.html (访问于 2026-12-27; tier 2: academic or news)
10. SmoothPoincareClearing.lean. OpenAI (GitHub). https://raw.githubusercontent.com/openai/math/main/lean/OAI/Geometry/SmoothPoincareClearing.lean (访问于 2026-12-27; tier 3: official site)
11. [2612.08655] Homotopy four-spheres, projective planes and circle surgery. arXiv (preprint). 发布于 2026-12-05. https://arxiv.org/abs/2612.08655 (访问于 2026-12-27; tier 2: academic or news)
12. Exotic Sphere. Wolfram MathWorld. 发布于 2026-12-22. https://mathworld.wolfram.com/ExoticSphere.html (访问于 2026-12-27; tier 2: academic or news)
13. Poincaré Conjecture - Clay Mathematics Institute. Clay Mathematics Institute. https://www.claymath.org/millennium/poincare-conjecture/ (访问于 2026-12-27; tier 2: academic or news)

## 引用本页

Mimirwiki. "光滑四维庞加莱猜想." 版本 7c224c27, 2026-12-27. https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture
---

Canonical page: [https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture](https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture)
