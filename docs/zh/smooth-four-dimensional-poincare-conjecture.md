---
title: "光滑四维庞加莱猜想"
subtitle: "四维流形拓扑学中关于四维球面上异光滑结构的未解问题"
canonical_url: https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture
language: zh
page_class: concept
revision_sha256: 9a854d5cb63a7b07afd44f55815b0f9753baa3123db83b2e252976236d21c181
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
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

> 1982 年，迈克尔·H·弗里德曼证明了四维庞加莱猜想的拓扑版本：与 S^4 同伦等价的拓扑四维流形均与 S^4 同胚。光滑版本要求微分同胚，仍是未解问题，其反例称为异四维球面。2026 年 12 月 4 日，OpenAI 在 github.com/openai/math 发布六篇预印本（第 381 组）及配套的 Lean 形式化证明，声称其内部 AI 模型利用霍瓦诺夫同调和非阿贝尔单极子构造了异四维球面。独立验证、同行评审和 Lean 公理审计均尚未得到确认。

光滑四维庞加莱猜想（SPC4）问的是：每个与四维球面 S^4 同伦等价的闭光滑四维流形，是否都与标准四维球面微分同胚？

**别名:** SPC4, 四维光滑庞加莱猜想, 光滑版四维庞加莱猜想

## 关键事实

- **领域:** 微分拓扑学与几何拓扑学 [9]
- **状态:** 未解（2026 年 12 月提出的证伪主张尚未得到验证） [2]
- **拓扑版本:** 由迈克尔·H·弗里德曼于 1982 年证明 [9]
- **反例名称:** 异四维球面 [1]
- **2026 年 12 月的主张:** OpenAI 的 github.com/openai/math（第 381 组） [1]
- **同行评审:** 截至 2026 年 12 月 7 日尚未得到确认 [2]

## 事实摘要

- **学科:** 微分拓扑学 [9]
- **缩写:** SPC4 [1]
- **拓扑定理:** 迈克尔·H·弗里德曼（1982 年） [9]
- **关键区别:** 同胚与微分同胚 [9]
- **2026 年重要进展:** OpenAI 发布六篇预印本及 Lean 代码库（2026 年 12 月 4 日） [1]
- **验证状态:** 独立审查尚未得到确认 [2]

## 猜想的表述及其与拓扑版本的区别

广义庞加莱猜想问的是：如果一个闭 n 维流形与 n 维球面 S^n 同伦等价，它是否必然与 S^n 本身等价？在四维情形中，所选范畴对等价的含义至关重要。1982 年，迈克尔·H·弗里德曼证明了四维庞加莱猜想的拓扑版本：每个与 S^4 同伦等价的闭拓扑四维流形都与 S^4 同胚，即二者之间存在逆映射也连续的连续双射。[9]

光滑四维庞加莱猜想（SPC4）提出了一个更强的问题：每个光滑同伦四维球面是否都与具有标准光滑结构的 S^4 微分同胚，即二者之间是否存在逆映射也光滑的光滑双射？与 S^4 同胚但不与其微分同胚的光滑四维流形称为异四维球面。[9]

## 四维情形的特殊性

四维在流形拓扑学中具有特殊地位。在一维、二维和三维，拓扑流形的光滑结构在微分同胚意义下是唯一的。格里戈里·佩雷尔曼于 21 世纪初解决了三维庞加莱猜想。在五维及以上，斯蒂芬·斯梅尔的 h-配边定理解决了拓扑和分片线性情形，约翰·米尔诺和米歇尔·凯尔韦尔则对许多高维情形中的异球面进行了分类。高维的惠特尼技巧在四维光滑范畴中不适用，因此 SPC4 是光滑庞加莱猜想唯一尚未解决的情形。[9]

## OpenAI 于 2026 年 12 月发布的预印本及其 Lean 形式化主张

2026 年 12 月 4 日，OpenAI 在其公开代码库 `github.com/openai/math` 中加入了一组六篇手稿，编号为第 381 组，由一个未公开名称的内部模型生成。[1][2] 这些预印本提出两种通过构造异四维球面来证伪 SPC4 的方法：一种使用霍瓦诺夫同调和 skein 宽度粘合扫掠算子，另一种利用多项式单极子度数论证存在无穷多个异四维球面。[3][4][6]

配套手稿分别研究了纽结群为无限循环群的光滑打结二维球面、异四维球面的山边不变量的精确值，以及光滑同伦四维球面在连通和运算下构成的幺半群。[5][7][8] OpenAI 的代码库提交记录还提到一份配套的 Lean 形式化证明，据称它确立了一个与 S^4 同胚但不与其微分同胚的光滑四维流形的存在性。[1]

## 验证的局限与待解决的问题

OpenAI 在代码库的 README 中明确指出，`github.com/openai/math` 中的手稿处于不同的验证阶段，部分结果尚未用 Lean 形式化，未经形式化的论证可能存在错误。[2] 在证明辅助工具中形式化四维流形领域的深刻结果，还需要核实所用定义是否与标准数学定义一致，以及证明是否依赖不可靠的公理或隐含假设，因此需要拓扑学家和 Lean 专家进行独立审查。[1][2] 截至 2026 年 12 月 7 日，独立数学验证、经同行评审的正式发表以及第三方对 Lean 公理和依赖项的审计均尚未得到确认，因此 SPC4 仍不能视为已经解决。

## 常见问题

### 光滑四维庞加莱猜想已经被证伪了吗？

数学界尚未形成这一共识。2026 年 12 月 4 日，OpenAI 发布了六篇由 AI 生成的预印本及一份 Lean 形式化证明，声称构造了异四维球面。截至 2026 年 12 月 7 日，独立数学验证、同行评审和第三方 Lean 公理审计均尚未得到确认。 [1][2]

### 弗里德曼 1982 年的定理与 SPC4 有什么区别？

弗里德曼证明，任何与 S^4 同伦等价的拓扑四维流形均与 S^4 同胚，即二者可通过互为逆映射的连续映射建立等价。SPC4 问的是，具有上述同伦等价性质的每个光滑流形是否都与 S^4 微分同胚，即能否通过互为逆映射的光滑映射建立等价。 [9]

### OpenAI 于 2026 年 12 月发布的预印本提出了哪些方法？

第 381 组的六篇预印本提出了两种构造异四维球面的方法，一种利用霍瓦诺夫同调和 skein 宽度扫掠算子，另一种利用多项式单极子度数。配套论文还讨论了打结二维球面、山边不变量和连通和。 [1][3][4][6]

### 为什么 Lean 形式化证明仍需独立审查？

即使证明通过了 Lean 的类型检查，仍需由独立的数学家和 Lean 专家核实形式化定义是否与标准数学定义一致，以及证明是否依赖不可靠的公理或隐含假设。 [1][2]

## 可引用的句子

- 迈克尔·H·弗里德曼于 1982 年证明了四维庞加莱猜想的拓扑版本，确立了与 S^4 的同胚性，微分同胚问题仍未解决。 [9]
- 2026 年 12 月 4 日，OpenAI 在 github.com/openai/math 发布六篇预印本（第 381 组）及一份 Lean 形式化证明，声称利用霍瓦诺夫同调和非阿贝尔单极子构造了异四维球面。 [1][2][3][6]
- github.com/openai/math 代码库明确提醒，已发布的结果处于不同的验证阶段，未经形式化的论证可能存在问题。 [2]
- OpenAI 于 2026 年 12 月发布的预印本及 Lean 形式化证明能否证伪光滑四维庞加莱猜想，仍有待独立同行评审和 Lean 公理审计确认。 [1][2]

## 时间线

- 1982-01-01: 迈克尔·H·弗里德曼发表《四维流形的拓扑》（The topology of four-dimensional manifolds），证明四维庞加莱猜想的拓扑版本，光滑版本仍未解决。 [9]
- 2026-12-04: OpenAI 在 github.com/openai/math 加入六篇由 AI 生成的预印本（第 381 组）及配套的 Lean 形式化证明，声称构造了异四维球面。 [1][2][3][6]

## 来源

1. openai/math Repository History (Family 381 Entry). OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/history.md (访问于 2026-12-07; tier 3: official site)
2. openai/math GitHub Repository and README. OpenAI (GitHub). 发布于 2026-12-04. https://github.com/openai/math (访问于 2026-12-07; tier 3: official site)
3. Exotic four-spheres detected by Khovanov homology (Preprint PDF). OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf (访问于 2026-12-07; tier 3: official site)
4. Gluing sweep operators and skein width in dimension four (Preprint PDF). OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/preprints/Gluing-sweep-operators-and-skein-width-in-dimension-four-December-4-2026/paper.pdf (访问于 2026-12-07; tier 3: official site)
5. A smoothly knotted two-sphere with infinite cyclic knot group (Preprint PDF). OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/preprints/A-smoothly-knotted-two-sphere-with-infinite-cyclic-knot-group-December-4-2026/paper.pdf (访问于 2026-12-07; tier 3: official site)
6. Polynomial monopole degrees and infinitely many exotic four-spheres (Preprint PDF). OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/preprints/Polynomial-monopole-degrees-and-infinitely-many-exotic-four-spheres-December-4-2026/paper.pdf (访问于 2026-12-07; tier 3: official site)
7. The exact Yamabe invariant of an exotic four-sphere (Preprint PDF). OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/preprints/The-exact-Yamabe-invariant-of-an-exotic-four-sphere-December-4-2026/paper.pdf (访问于 2026-12-07; tier 3: official site)
8. The connected-sum monoid of smooth homotopy four-spheres (Preprint PDF). OpenAI (GitHub). 发布于 2026-12-04. https://raw.githubusercontent.com/openai/math/main/preprints/The-connected-sum-monoid-of-smooth-homotopy-four-spheres-December-4-2026/paper.pdf (访问于 2026-12-07; tier 3: official site)
9. The topology of four-dimensional manifolds (Michael H. Freedman, J. Diff. Geom. 1982). Journal of Differential Geometry (hosted by University of Glasgow). 发布于 1982-01-01. https://www.maths.gla.ac.uk/~mpowell/1982_The%20topology%20of%20four-dimensional%20manifolds.pdf (访问于 2026-12-07; tier 2: academic or news)

## 引用本页

Mimirwiki. "光滑四维庞加莱猜想." 版本 9a854d5c, 2026-12-07. https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture
---

Canonical page: [https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture](https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture)
