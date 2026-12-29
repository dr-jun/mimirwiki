---
title: "黎曼猜想"
subtitle: "2026年11月借助 AI 获证的素数难题"
canonical_url: https://mimirwiki.com/zh/wiki/riemann-hypothesis
language: zh
page_class: concept
revision_sha256: 916297ee410cb27e1b0d4762e8ba08e99dae30f3c00317f8fbbaa635a8cf4b7a
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/zh/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/zh/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/zh/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/zh/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

> Canonical page: [https://mimirwiki.com/zh/wiki/riemann-hypothesis](https://mimirwiki.com/zh/wiki/riemann-hypothesis)

# 黎曼猜想

> 黎曼猜想预测了素数间隔分布的均匀程度。2026年11月20日，Anthropic 的 Levent Alpöge 发布了借助 Claude 完成的证明。11月21日，Lean FRO 与 Mathlib 确认了该证明，MIT 的 Andrew Sutherland 也完成了独立核验。目前尚无期刊论文发表，克雷研究所的奖金也未颁发。11月25日，约76,000行代码的精简版问世；12月，数学家们开始解析该证明的运作机制。

黎曼猜想（Riemann hypothesis）是1859年提出的一项数学猜想，探讨素数（如2、3、5、7等只能被1和自身整除的数）分布的均匀程度。2000年，克雷数学研究所（Clay Mathematics Institute）将其列为七大千禧年大奖难题之一，悬赏100万美元。2026年11月，Levent Alpöge 发布了与 Anthropic 旗下的 AI 模型 Claude 共同完成并经计算机检验的证明。目前，人类数学家仍在努力用通俗清晰的文字完整阐释这一证明。

**别名:** RH, 广义黎曼猜想, GRH, 希尔伯特第八问题

## 关键事实

- **提出者:** 伯恩哈德·黎曼（Bernhard Riemann，1859年） [1]
- **千禧年大奖:** 1,000,000美元（克雷数学研究所，2000年） [3]
- **AI 辅助证明发布:** 2026年11月20日（Levent Alpöge 与 Claude 合作） [4]
- **计算机形式化验证:** 2026年11月21日确认（Lean FRO、Mathlib、MIT） (截至 2026-12-29) [4]
- **精简后证明规模:** 约76,000行 Lean 代码（由1,700万行缩减） (截至 2026-12-29) [5]
- **奖项状态:** 尚未颁发；需在期刊发表并经过2年等待期 (截至 2026-12-29) [2]

## 事实摘要

- **领域:** 数论（数学） [1]
- **首次提出:** 1859年，伯恩哈德·黎曼 [1]
- **所属奖项名录:** 克雷千禧年大奖难题（100万美元，2000年） [3]
- **2026年证明作者:** Levent Alpöge 与 Claude（Anthropic） [4]
- **证明发布日期:** 2026年11月20日 [6]
- **初始 Lean 证明规模:** 17,374,215行（175,187个文件） [6]
- **精简版 Lean 证明:** 约76,000行（Luke Sernau，2026年11月25日） [5]
- **形式化验证:** Lean FRO、Mathlib Initiative、Andrew Sutherland（MIT） [4]
- **独立检查程序:** Lean 内核、nanoda、con-leche、con-ron、lean4lean [6]
- **期刊发表情况:** 尚未发表 (截至 2026-12-29) [2]
- **千禧年大奖颁发情况:** 否 (截至 2026-12-29) [3]

## 用通俗语言解释黎曼猜想的内容

黎曼猜想探讨的是素数（如2、3、5、7等只能被1和自身整除的数）在数轴上的间隔分布规律。[1][4] 随着数值增大，素数变得越来越稀疏，且不遵循简单的重复规律。[1] 较早的一项成果“素数定理”（prime number theorem）给出了任意数值以内素数的平均数量。[1] 而黎曼猜想描述的则是素数的实际数量可能偏离这一平均值的最大幅度。[1] 《科学美国人》（Scientific American）对此作了简明解释：无论数到多大，素数都绝不会突然异常地扎堆聚集。[5]

1859年，德国数学家伯恩哈德·黎曼利用黎曼 zeta 函数（Riemann zeta function，一种将素数与复平面上的点联系起来的公式）阐述了这一问题。[1][8] 用数学术语来说，该猜想断言：使该函数等于零的每一个非平凡零点（non-obvious point），都位于实部为 1/2 的同一条垂直线上。[1] 在完整证明问世之前，数学家们就已经通过计算机检验了前10万亿个零点，发现它们无一例外都落在这条直线上。[1]

## 2026年11月借助 AI 完成的黎曼猜想证明

2026年11月20日，Anthropic 数学家 Levent Alpöge 发布了与 Anthropic 旗下的 AI 模型 Claude 共同构建的黎曼猜想证明。[4][10] 此次发布还涵盖了适用范围更广的“广义黎曼猜想”（generalized Riemann hypothesis），涉及更广泛的一族与素数相关的函数。[6][8] Alpöge 没有发表传统论文，而是发布了一份四页的说明和超过1,700万行的 Lean 代码（Lean 是一种逐步检查数学逻辑的计算机语言）。[5][6][8] Alpöge 写道，由 AI 撰写的英文版超过了25万页，根本无法阅读，因此他直接公开了经机器检验的代码。[8]

下表列出了黎曼猜想历史上的主要事件。[1][3][4][5][6]

| 日期 | 里程碑事件 |
| --- | --- |
| 1859年 | 伯恩哈德·黎曼提出该猜想 |
| 2000年 | 克雷数学研究所将其列为奖金100万美元的千禧年大奖难题 |
| 2026-11-20 | Levent Alpöge 发布约1,700万行 Lean 代码的证明 |
| 2026-11-21 | Lean FRO 与 Mathlib Initiative 确认命题陈述与证明均正确无误 |
| 2026-11-25 | Anthropic 的 Luke Sernau 发布约76,000行的精简版证明 |
| 2026-12-23 | 克雷数学研究所称该声明是具有巨大历史意义的时刻 |

首次发布五天后，另一位 Anthropic 员工 Luke Sernau 将证明从1,700万行缩减至约76,000行。[5][11] Sutherland 对这一精简版证明进行了独立核验，确认通过。[11] 《科学美国人》指出，76,000行对于人类编写的大型 Lean 证明而言属于正常规模，专家阅读起来要容易得多。[5]

## 计算机对黎曼猜想证明检验了哪些内容

计算机验证确认了 Lean 代码中的逻辑步骤与真正的黎曼猜想完全吻合，不存在隐藏的捷径。[4][6] 2026年11月21日，Lean 专注研究组织（Lean Focused Research Organization，简称 Lean FRO）与 Mathlib Initiative（负责 Lean 及其标准数学库的团队）发表了联合声明。[4][9] 他们证实，黎曼猜想的定理陈述与证明过程均正确无误。[4][9]

MIT 数学家 Andrew Sutherland 也在无互联网连接的封闭计算机环境中，独立重新编译并审查了全部175,187个文件。[6] 他向《科学美国人》表示，计算机核验出现任何差错的概率几乎为零。[4] Sutherland 的审查确认了以下三个要点：[6] - 命题陈述完全匹配：比对工具确认代码证明的是 Mathlib 官方定义的黎曼猜想，未篡改任何符号含义。[4][6] - 仅使用标准规则：全部五项核心成果仅依赖 Lean 的三条标准逻辑初始规则（公理）。[6] - 独立检查程序验证：由不同团队编写的独立检查程序（包括 nanoda、con-leche、con-ron 和 lean4lean）均接受了完整证明。[6]

## 人类数学家在黎曼猜想上仍需完成的工作

即便计算机核验已经通过，人类数学家仍需阅读、理解这一黎曼猜想证明，并将其撰写成清晰易读的学术论文。[3][8] 数学家 Daniel Litt 这样评价道：这份 Lean 证明极有可能是正确的，但目前还没有任何人类理解它。[8] 与此同时，数学家们开始通过线上协作迅速拆解这份精简版证明。[5]

在《科学美国人》2026年12月8日的一篇报道中，专家们表示他们已经梳理出了该证明的大致框架。[5] Andrew Sutherland 表示，这份证明并非人类无法理解的天书般的外星数学。[5] 奥胡斯大学（Aarhus University）数学家 Paul Nelson 指出，该证明汇集了过去60年间人类建立的数论成果。[5] Leonidas Askianakis 于2026年12月1日在 arXiv 发表的一项研究检验了证明中的58个步骤，发现每一步都至少使用了一种此前已发表的技术。[7]

另一个悬而未决的问题是，功劳应当如何在 Levent Alpöge 与内部 Claude 模型之间分配。[5] 普林斯顿大学（Princeton）数学家 Will Sawin 告诉《科学美国人》，由于外界无人见过他们的对话记录，因此很难判断谁应居首功。[5]

## 黎曼猜想的千禧年大奖及相关问题

截至2026年12月29日，克雷数学研究所尚未颁发黎曼猜想的100万美元千禧年大奖。[2][3] 根据该研究所的官方规则，研究所不接受针对奖项的直接投稿。[2] 在正式启动评审之前，必须满足三个条件：[2] - 在符合资格的数学学术出版物上发表。[2] - 发表后至少经过两年的等待期。[2] - 获得全球数学界的广泛认可。[2]

在2026年12月23日的最新通报中，克雷数学研究所称 Alpöge 的发布是一个具有巨大历史意义的时刻。[3] 研究所强调，达成严谨的人类理解仍需付出艰苦努力，其从容审慎的评估流程依然至关重要。[3] 12月23日的同一份通报还提到了第二项千禧年大奖难题的进展：2026年12月19日，OpenAI 发布了一份经形式化检验的桦和斯温纳顿-戴尔猜想（Birch and Swinnerton-Dyer conjecture）拟议证明。[3]

## 常见问题

### 黎曼猜想已经被证明了吗？

一份经计算机检验的黎曼猜想证明已于2026年11月20日发布，并通过了 Lean FRO、Mathlib Initiative 以及 MIT 数学家 Andrew Sutherland 的独立核验。但截至2026年12月29日，可供人类阅读的期刊论文尚未发表，两年的等待期以及克雷数学研究所的授奖决定也尚未完成。 [2][3][4][6]

### 是谁证明了黎曼猜想？

Anthropic 数学家 Levent Alpöge 与 Anthropic 旗下的 AI 模型 Claude 共同完成了该证明，并于2026年11月将其发布。普林斯顿大学数学家 Will Sawin 指出，由于双方的对话记录未公开，目前很难在 Alpöge 和 AI 之间划分功劳。 [4][5]

### 用简单的话来说，黎曼猜想讲的是什么？

黎曼猜想预测了素数在所有整数中分布的均匀程度。正如《科学美国人》所总结的那样：无论数到多大，素数都绝不会突然异常地扎堆聚集。 [1][5]

### 谁核验了黎曼猜想的证明？

Lean 专注研究组织（Lean Focused Research Organization）与 Mathlib Initiative 于2026年11月21日认证了命题陈述与证明均正确无误。MIT 数学家 Andrew Sutherland 也在离线环境中独立重新编译了全部175,187个文件，并用多个独立检查程序完成了验证。 [4][6][9]

### 有人赢得黎曼猜想的100万美元奖金了吗？

目前还没有人获奖。根据克雷数学研究所的规则，证明必须在符合资格的学术刊物上发表，经过两年等待期，并获得广泛认可后，评审工作才会启动。 [2][3]

### 人类理解黎曼猜想的这份证明了吗？

目前尚未完全理解，不过专家们已经梳理出了它的主要结构。该证明已从1,700万行缩减至约76,000行。Andrew Sutherland 和 Paul Nelson 表示，它建立在人类60年的数论研究基础之上，是可以被人类理解的。 [5][7][8]

## 可引用的句子

- 伯恩哈德·黎曼于1859年提出黎曼猜想，用以描述素数偏离其平均分布的程度。 [1]
- 2000年，克雷数学研究所将黎曼猜想列为七大千禧年大奖难题之一，奖金为100万美元。 [1][3]
- 2026年11月20日，Anthropic 数学家 Levent Alpöge 发布了与 Claude 合作开发的黎曼猜想 Lean 语言证明，最初规模达17,374,215行。 [4][6][10]
- 2026年11月21日，Lean FRO 与 Mathlib Initiative 证实黎曼猜想的定理陈述和证明均正确无误。 [4][9]
- MIT 数学家 Andrew Sutherland 仅使用三条标准公理以及 nanoda、con-leche、con-ron 和 lean4lean 等独立检查程序，验证了这份 Lean 证明。 [6]
- 2026年11月25日，Anthropic 的 Luke Sernau 发布了约76,000行的精简版 Lean 证明，Andrew Sutherland 对其进行了独立核验。 [5][11]
- 2026年12月1日发表在 arXiv 上的一项分析对证明中的58个步骤进行了检验，发现每个受检步骤都至少使用了一种此前已有文献记载的数学技术。 [7]
- 截至2026年12月29日，克雷数学研究所尚未颁发100万美元奖金，因为获奖需满足正式发表、两年等待期以及学术界广泛认可等条件。 [2][3]

## 时间线

- 1859: 伯恩哈德·黎曼在其关于素数的论文中提出黎曼猜想。 [1]
- 2000: 克雷数学研究所将黎曼猜想列为奖金100万美元的千禧年大奖难题。 [3]
- 2026-11-20: Levent Alpöge 发布与 Claude 合作开发的黎曼猜想证明，包含约1,700万行 Lean 代码。 [4][6][10]
- 2026-11-21: Lean FRO 与 Mathlib Initiative 认证命题陈述和证明均正确无误。 [4][9]
- 2026-11-25: Anthropic 的 Luke Sernau 发布约76,000行的精简版 Lean 证明。 [5][11]
- 2026-12-01: 一项 arXiv 研究检验了证明中的58个步骤，发现每一步均依赖此前已有文献记载的技术。 [7]
- 2026-12-23: 克雷数学研究所称该证明的发布是具有巨大历史意义的时刻，同时指出人类理解该证明仍需时间。 [3]

## 来源

1. Riemann Hypothesis. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (访问于 2026-12-29; tier 2: academic or news)
2. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (访问于 2026-12-29; tier 2: academic or news)
3. Millennium Prize Problems Update. Clay Mathematics Institute. 发布于 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (访问于 2026-12-29; tier 2: academic or news)
4. The AI Riemann hypothesis proof is true, independent mathematicians confirm. Scientific American. 发布于 2026-11-20. https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/ (访问于 2026-12-29; tier 2: academic or news)
5. No, the Riemann hypothesis proof is not 'alien math'. Scientific American. 发布于 2026-12-08. https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/ (访问于 2026-12-29; tier 2: academic or news)
6. Verification files for the Lean proof of the Riemann Hypothesis. Andrew V. Sutherland (MIT). 发布于 2026-11-20. https://math.mit.edu/~drew/grh/ (访问于 2026-12-29; tier 2: academic or news)
7. Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis. arXiv (Leonidas Askianakis). 发布于 2026-12-01. https://arxiv.org/abs/2612.00887 (访问于 2026-12-29; tier 2: academic or news)
8. AI may have solved one of math's greatest mysteries, but no human understands the proof. ScienceDaily (The Conversation). 发布于 2026-12-26. https://www.sciencedaily.com/releases/2026/12/261220235615.htm (访问于 2026-12-29; tier 2: academic or news)
9. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization and Mathlib Initiative. 发布于 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (访问于 2026-11-23; tier 3: official site)
10. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpöge. 发布于 2026-11-20. https://alpo.ge/remark.pdf (访问于 2026-11-23; tier 3: official site)
11. Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions. Andrew V. Sutherland, MIT. 发布于 2026-12-24. https://math.mit.edu/~drew/shortgrh/ (访问于 2026-12-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "黎曼猜想." 版本 916297ee, 2026-12-29. https://mimirwiki.com/zh/wiki/riemann-hypothesis
---

Canonical page: [https://mimirwiki.com/zh/wiki/riemann-hypothesis](https://mimirwiki.com/zh/wiki/riemann-hypothesis)
