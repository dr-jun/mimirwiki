---
title: "贝赫和斯温纳顿-戴尔猜想"
subtitle: "OpenAI 2026年12月证明的进展情况"
canonical_url: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture
language: zh
page_class: concept
revision_sha256: 7a35efa944058193230f4b7005ac7c06bdbc6f8edb8f07228e664706a19e97ed
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture.md
  txt: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture.txt
  json: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture.json
  jsonld: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture
  ko: https://mimirwiki.com/ko/wiki/birch-and-swinnerton-dyer-conjecture
  ja: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture
  es: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture
  de: https://mimirwiki.com/de/wiki/birch-and-swinnerton-dyer-conjecture
  fr: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture
  pt: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture
  ru: https://mimirwiki.com/ru/wiki/birch-and-swinnerton-dyer-conjecture
  it: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture
  hi: https://mimirwiki.com/hi/wiki/birch-and-swinnerton-dyer-conjecture
  ar: https://mimirwiki.com/ar/wiki/birch-and-swinnerton-dyer-conjecture
---

> Canonical page: [https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture)

# 贝赫和斯温纳顿-戴尔猜想

> 贝赫和斯温纳顿-戴尔猜想是一个著名的数学难题，探讨特定方程拥有多少个分数解。2026年12月，OpenAI 表示已证明该猜想。2026年12月29日，MIT 数学家 Andrew Sutherland 报告称，这份计算机可读的证明通过了他全部88项检验。相关论文尚未在学术期刊上发表，数学家仍需确认经检验的形式化命题与论文内容一致。100万美元的克雷奖金尚未颁发。

贝赫和斯温纳顿-戴尔猜想（Birch and Swinnerton-Dyer conjecture）是一项关于椭圆曲线（如方程 y² = x³ + ax + b）的数学命题。该猜想指出，附属于每条曲线的一个名为 L-函数的函数，能够揭示该方程拥有多少个分数解。自2000年以来，它一直是七大奖金为100万美元的千禧年大奖难题之一。2026年12月，OpenAI 表示已证明该猜想。

**别名:** BSD猜想, 버치-스위너턴다이어 추측, BSD 추측

## 关键事实

- **大奖难题状态:** 自2000年起列为千禧年大奖难题；100万美元奖金未颁发 (截至 2026-12-29) [1]
- **OpenAI 发布内容:** 4篇关于秩的论文（12月19日）及8篇完整公式论文（署期12月25日，12月27日上线） (截至 2026-12-29) [10]
- **计算机验证:** 截至2026年12月29日，在 MIT 机器上通过全部88项（88/88）Lean 检验 (截至 2026-12-29) [7]
- **首批检验:** 截至2026年12月24日，通过全部48项（48/48）Lean 检验 (截至 2026-12-29) [8]
- **人工审查状态:** 未在学术期刊发表；有待人工验证与学界共识 (截至 2026-12-29) [4]
- **克雷评奖规则:** 要求正式发表、2年等待期及全球数学界公认 (截至 2026-12-29) [3]

## 事实摘要

- **名称:** 贝赫和斯温纳顿-戴尔猜想（BSD） [1]
- **提出时间:** 1960年代（布莱恩·贝赫与彼得·斯温纳顿-戴尔） [11]
- **设奖机构:** 克雷数学研究所（100万美元奖金） [1]
- **入选年份:** 2000年（七大千禧年大奖难题之一） [4]
- **官方问题描述撰写人:** 安德鲁·怀尔斯（Andrew Wiles） [2]
- **OpenAI 12月19日发布:** 4篇论文，宣称解决椭圆曲线的秩部分 [5]
- **OpenAI 12月25日发布:** 8篇论文（12月27日上线），宣称证明完整公式 [10]
- **独立计算机检验:** Andrew V. Sutherland（MIT）：88/88项通过（2026年12月29日） [7]
- **期刊发表情况:** 暂无（截至2026年12月29日） [4]
- **奖金颁发情况:** 否（需发表满2年并获学界共识） [3]

## 猜想的通俗含义

椭圆曲线是形如 `y² = x³ + ax + b`、外观简洁的方程。[1][2]数学家探讨的是有多少对分数（有理数）能成为该方程的解。[1][2]有些曲线只有寥寥几个分数解，而另一些则有无穷多个解。[11]曲线的“秩”（rank）是指构建其余所有解所需的独立解的个数：秩为0意味着只有有限多个解，秩为1或更高则意味着有无穷多个解。[11]

1960年代，数学家布莱恩·贝赫（Bryan Birch）和彼得·斯温纳顿-戴尔（Peter Swinnerton-Dyer）利用计算机计算发现了一个隐藏的规律。[9][11]通过统计每个素数对应的解的数量，数学家构造出一个特定于该曲线的函数，称为 L-函数。[1][2]该猜想指出，L-函数在 `s = 1` 处取值为零的重数等于曲线的秩。更强的“完整公式”还预测了该函数的首个非零值。[2][10]2000年，克雷数学研究所将其列为奖金100万美元的千禧年大奖难题，并由安德鲁·怀尔斯撰写涵盖秩问题的官方问题陈述。[1][2][9]

## OpenAI 在2026年12月的两次发布

2026年12月，OpenAI 在其公开的 `openai/math` 代码库中分两批发布了预印本及可供机器检验的代码。[5][6][10]

| 特征 | 12月19日发布 | 署期12月25日的发布 |
| --- | --- | --- |
| 手稿数量 | 4篇论文 | 8篇论文 |
| 宣称范围 | 分数域上所有椭圆曲线的秩部分 | 数域上阿贝尔簇的完整公式 |
| 与大奖的关系 | 涵盖千禧年大奖的问题陈述 | 范围比原始大奖陈述更广 |
| 计算机检验 | 48项全部通过（2026年12月24日） | 88项全部通过（2026年12月29日） |

署期12月25日的8篇手稿于2026年12月27日（周日）上传至 OpenAI 的公开代码库。[10]阿贝尔簇（abelian varieties）是椭圆曲线的高维推广，而数域（number fields）是由分数构建的更宽泛的数系。[6]OpenAI 在12月25日的文档中还指出，若干相关的一般性问题仍未解决。[6][10]

## 计算机检验已验证的内容及待完成的工作

OpenAI 使用 Lean 编写了这些证明；Lean 是一种能让计算机验证每一个逻辑步骤的编程语言。[7][11]MIT 数学家 Andrew V. Sutherland 下载了导出的证明文件，并在隔离的计算机上运行了独立检验。[7]12月19日发布的文件于12月24日通过了他全部48项检验。[8]

截至2026年12月29日（06:46 UTC），针对11个目标命题的全部88项检验均已通过，更新了此前12月28日关于88项中通过70项的报告。[7][10]其中两个命题直接在已发布的代码上原样通过，另外九个命题则在应用了 OpenAI 提供的两个小型补丁（新增31行，删除12行，且未改动命题本身）后通过检验。[7]在未修改的提交版本上，Lean 自身的检验器在完成这九项导出文件的验证前便耗尽了内存。[7]

Sutherland 指出了一个机器检验无法回答的关键问题：人类仍须核实经计算机检验的形式化命题与论文中的数学主张是否一致。[7]在2026年12月23日的一份更新说明中，克雷数学研究所称12月19日的发布具有历史性重要意义，并补充表示，要实现严谨的人类理解仍将十分艰巨。[4]

## 100万美元克雷奖金的状态

截至2026年12月29日，克雷数学研究所尚未颁发这笔100万美元的奖金。[3][4]根据该研究所的官方规则，研究所不接受直接投稿，只有在满足以下三个条件后才会启动正式评审：[3]

- 证明必须在符合该研究所规则的出版物上发表。
- 发表后必须经过至少两年时间。
- 证明必须获得全球数学界的普遍认可。

The Verge 还报道称，克雷数学研究所所长 Martin Bridson 此前曾表示，借助 AI 得出的解答是否有资格获奖目前尚不明确。[9]

## 这一难题为何重要

椭圆曲线出现在数学的诸多领域中，包括费马大定理的证明。[1]它们还被用于将大数分解为素因数，并应用于密码学（保护数据的数学方法）。[1]

在2026年12月23日的更新说明中，克雷数学研究所将12月19日的 BSD 声明与2026年早些时候另外两起涉及 AI 辅助数学主张的事件并列提及。[4]这两起事件分别是2026年9月关于纳维-斯托克斯（Navier-Stokes）问题相关主张的声明，以及2026年11月20日关于黎曼猜想形式化验证证明的发布。[4]

## 常见问题

### 贝赫和斯温纳顿-戴尔猜想已经被证明了吗？

截至2026年12月29日，尚未获得官方公认。OpenAI 于2026年12月表示已证明该猜想，其计算机可读的证明通过了一位 MIT 数学家运行的全部88项检验。但相关论文尚未在学术期刊发表，数学界也尚未达成普遍共识。 [4][7][10]

### 用简单的话说，贝赫和斯温纳顿-戴尔猜想讲的是什么？

该猜想预测，一个名为 L-函数的辅助函数可以揭示椭圆曲线方程拥有有限多个还是无穷多个分数解。该猜想的更强版本还能预测该函数的首个非零值。 [1][2][11]

### 谁检验了 OpenAI 对贝赫和斯温纳顿-戴尔猜想的证明？

MIT 数学家 Andrew V. Sutherland 在隔离的机器上独立检验了 OpenAI 的 Lean 证明文件。他于12月24日更新的页面记录了关于秩证明的全部48项（48/48）检验通过，12月29日的更新则记录了完整公式发布版本的全部88项（88/88）检验通过。 [7][8]

### OpenAI 会因贝赫和斯温纳顿-戴尔猜想获得100万美元奖金吗？

截至2026年12月29日，尚未颁发任何奖金。克雷研究所的规则要求正式发表、两年的等待期以及数学家的广泛认可，且克雷研究所所长 Martin Bridson 曾表示 AI 是否具备获奖资格尚不明确。 [3][9]

### OpenAI 在12月19日和12月25日发布的关于贝赫和斯温纳顿-戴尔猜想的论文有何区别？

12月19日批次包含4篇论文，针对分数域上椭圆曲线的猜想秩部分。署期12月25日（于12月27日上线）的批次包含8篇论文，宣称证明了范围更广的数域上阿贝尔簇的完整公式。 [5][6][10]

### 在贝赫和斯温纳顿-戴尔猜想的证明获得公认之前，还需要经历哪些步骤？

数学家必须核实经计算机检验的 Lean 命题与论文中的主张完全一致，并审阅供人类阅读的论证过程。该研究成果还必须在符合资格的出版物上发表，并经受至少两年的检验。 [3][4][7]

## 可引用的句子

- 克雷数学研究所于2000年将贝赫和斯温纳顿-戴尔猜想选为七大奖金为100万美元的千禧年大奖难题之一。 [1][4]
- OpenAI 于2026年12月19日发布了4篇宣称解决该猜想秩部分的论文，并于12月27日上线了8篇署期12月25日、宣称证明完整公式的论文。 [5][6][10]
- MIT 数学家 Andrew V. Sutherland 于2026年12月24日报告称，针对秩部分的发布版本通过了全部48项（48/48）Lean 检验。 [8]
- 截至2026年12月29日（06:46 UTC），Sutherland 报告称完整公式发布版本通过了全部88项（88/88）Lean 检验，其中9项使用了作者提供的两个小型补丁。 [7]
- Sutherland 指出，机器验证本身并不能确认形式化命题与论文中的主张相符。 [7]
- 2026年12月23日，克雷数学研究所表示，从宣布成果到实现严谨的人类理解，这一过程将十分艰巨。 [4]
- 根据克雷研究所的规则，奖金评审需要符合资格的正式发表、两年的等待期，以及全球数学界的普遍认可。 [3]

## 时间线

- 2000: 克雷数学研究所将该猜想列为七大奖金为100万美元的千禧年大奖难题之一。 [1][4]
- 2026-12-19: OpenAI 发布4篇预印本及 Lean 文件，宣称证明了该猜想的秩部分。 [5][9]
- 2026-12-23: 克雷数学研究所发布更新说明，提及该声明以及后续艰巨的人工审查工作。 [4]
- 2026-12-24: MIT 数学家 Andrew V. Sutherland 报告称，12月19日发布版本通过了全部48项（48/48）Lean 检验。 [8]
- 2026-12-27: OpenAI 上传8篇署期12月25日的手稿，宣称证明了数域上阿贝尔簇的完整公式。 [6][10]
- 2026-12-29: Sutherland 更新其 MIT 验证页面，显示截至 06:46 UTC 全部88项（88/88）Lean 检验均已通过。 [7]

## 来源

1. Birch and Swinnerton-Dyer Conjecture. Clay Mathematics Institute. https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/ (访问于 2026-12-29; tier 2: academic or news)
2. The Birch and Swinnerton-Dyer Conjecture (Andrew Wiles). Clay Mathematics Institute. https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf (访问于 2026-12-29; tier 2: academic or news)
3. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (访问于 2026-12-29; tier 2: academic or news)
4. Millennium Prize Problems Update. Clay Mathematics Institute. 发布于 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (访问于 2026-12-29; tier 2: academic or news)
5. History (openai/math). OpenAI. https://github.com/openai/math/blob/main/history.md (访问于 2026-12-29; tier 3: official site)
6. The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields. OpenAI. 发布于 2026-12-25. https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md (访问于 2026-12-29; tier 3: official site)
7. Verification files for Lean proofs of the Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields and related results. Andrew V. Sutherland, MIT. 发布于 2026-12-29. https://math.mit.edu/~drew/full-bsd/ (访问于 2026-12-29; tier 2: academic or news)
8. Verification files for Lean proofs of the weak Birch and Swinnerton-Dyer conjecture and related results. Andrew V. Sutherland, MIT. 发布于 2026-12-24. https://math.mit.edu/~drew/openai-bsd/index.html (访问于 2026-12-29; tier 2: academic or news)
9. OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics. The Verge. 发布于 2026-12-20. https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem (访问于 2026-12-29; tier 2: academic or news)
10. OpenAI Claims the Full Birch and Swinnerton-Dyer Formula, and Mathematicians Must Now Test It. Latin Times. 发布于 2026-12-28. https://www.latintimes.com/openai-claims-full-birch-swinnerton-dyer-proof-603553 (访问于 2026-12-29; tier 2: academic or news)
11. OpenAI says its AI proved the Birch and Swinnerton-Dyer rank conjecture. TNW. 发布于 2026-12-20. https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof (访问于 2026-12-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "贝赫和斯温纳顿-戴尔猜想." 版本 7a35efa9, 2026-12-29. https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture
---

Canonical page: [https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture)
