---
title: "比尔猜想 (Beal Conjecture)"
subtitle: "推广费马大定理的数论猜想，断言当 i, j, k >= 3 时方程 x^i + y^j = z^k 的正整数解必有公素因子"
canonical_url: https://mimirwiki.com/zh/wiki/beal-conjecture
language: zh
page_class: entity
revision_sha256: f98ee1cbc581d7cb26371bd2b80ceb6eb06987cfc2a5bea74d91541570f191d2
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/zh/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/zh/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/zh/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
  es: https://mimirwiki.com/es/wiki/beal-conjecture
  de: https://mimirwiki.com/de/wiki/beal-conjecture
  fr: https://mimirwiki.com/fr/wiki/beal-conjecture
  pt: https://mimirwiki.com/pt/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  it: https://mimirwiki.com/it/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
  ar: https://mimirwiki.com/ar/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/zh/wiki/beal-conjecture](https://mimirwiki.com/zh/wiki/beal-conjecture)

# 比尔猜想 (Beal Conjecture)

> 2026 年 12 月 14 日，OpenAI 在其 openai/math 仓库发布了 45 页预印本（'Beal's conjecture and primes of order three'）及配套的 Lean 形式化文件，宣称证明了比尔猜想。截至 2026 年 12 月 15 日，麻省理工学院 (MIT) 数学家安德鲁·萨瑟兰发布了验证检查结果，确认 OpenAI 的 Lean 模块可以构建并通过自动导出检查，同时指出 Lean 证明与论文证明有所不同，独立的同行评审与奖金评定尚在进行中。

比尔猜想 (Beal conjecture) 是一项数论猜想，指出如果正整数 x, y, z 与整数指数 i, j, k >= 3 满足 x^i + y^j = z^k，则 x, y 与 z 必有公共素因子。该猜想由安德鲁·比尔于 1993 年提出（泰德曼与扎吉尔于 1994 年独立提出），推广了费马大定理，并为经同行评审的证明或反例设有 100 万美元奖金。

**别名:** Beal Conjecture, Beal's Conjecture, 泰德曼-扎吉尔猜想, 莫尔丁猜想

## 关键事实

- **命题内容:** 若 x^i + y^j = z^k (i,j,k >= 3)，则 gcd(x,y,z) > 1 [1]
- **提出者:** 安德鲁·比尔（1993 年；1997 年公布）；泰德曼与扎吉尔（1994 年） [1]
- **比尔奖:** 为经同行评审的证明或反例设 100 万美元奖金 [5]
- **2026 年 12 月 14 日预印本:** OpenAI 45 页手稿 + openai/math 中的 Lean 形式化 (截至 2026-12-16) [1]
- **MIT 验证状态:** Lean v4.34.1 沙盒构建与导出检查通过（12 月 15 日） (截至 2026-12-15) [4]

## 事实摘要

- **问题名称:** 比尔猜想 (Beal Conjecture) [1]
- **学科领域:** 数论（丢番图方程） [1]
- **方程:** x^i + y^j = z^k（正整数；i, j, k >= 3） [1]
- **提出年份:** 1993 年（安德鲁·比尔）；1994 年（泰德曼-扎吉尔） [1]
- **奖金:** 100 万美元（比尔奖，须经同行评审证明） [5]
- **近期预印本:** OpenAI（2026 年 12 月 14 日；45 页 + Lean 代码） [1]
- **同行评审状态:** 等待独立数学界同行评审（截至 2026 年 12 月 16 日） [6]

## 比尔猜想的表述及与费马大定理的关系

比尔猜想断言，若正整数 x, y, z 与整数指数 i, j, k >= 3 满足 x^i + y^j = z^k，则存在某个素数同时整除三个底数 x, y 和 z。[1][5] 等价地，当三个指数均不小于 3 时，该方程不存在两两互质的正整数解。[1][5] 例如，3^3 + 6^3 = 3^5 (27 + 216 = 243) 与 2^3 + 2^3 = 2^4 (8 + 8 = 16) 的底数分别共有素因子 3 和 2。[5]

在三个指数相等的特例 (i = j = k >= 3) 下，该猜想等价于费马大定理。[1] 安德鲁·比尔于 1993 年夏季提出此问题，并在 1997 年宣布为经同行评审的证明或反例设立奖金（随后提高至 100 万美元）；1994 年罗伯特·泰德曼和唐·扎吉尔也曾独立提出同一猜想。[1][5][6]

## 2026 年 12 月 OpenAI 预印本及声称的结果

2026 年 12 月 14 日，OpenAI 在其公开 GitHub 仓库 `openai/math` 中发布了题为 *Beal's conjecture and primes of order three* 的 45 页预印本，以及 Lean 形式化和验证材料。[1][2][3] 在摘要中，OpenAI 声称给出了比尔猜想的证明（并由此得出费马大定理的新证明），以及正整数上的纳格尔-永格伦 (Nagell-Ljunggren) 方程和有理数域上有符号卡塔兰 (Catalan) 方程的解。[1] 该手稿的核心分析步骤围绕 3-满 (3-full) 整数的本原和中阶数为 3 的素数界限展开。[1]

## MIT Lean 验证检查与同行评审状态

2026 年 12 月 15 日，MIT 数学家安德鲁·萨瑟兰发布了针对 `openai/math` 提交 `d8a83e95f278`（Lean v4.34.1）的公开验证日志，将机器检查的 Lean 形式化与人类可读的论文手稿区分开来。[4]

| 验证方面 | 记录状态（2026 年 12 月 15 日-16 日） | 来源 |
| --- | --- | --- |
| 沙盒 Lean 构建 | 通过（Lean v4.34.1，194 秒，0 错误，0 崩溃） | [4] |
| 导出检查器 | 串行通过（初次并行运行因内存耗尽失败）；依赖大量有限内核计算 | [4] |
| 论文与 Lean 一致性 | OpenAI 范围说明文件指出，比尔猜想的 Lean 证明与配套论文中的证明不同 | [4] |
| 独立同行评审 | 尚未完成；AFP/Omni 指出所声称的证明仍在等待数学家的独立审查 | [6] |

## 比尔猜想的依据范围与未确认事项

本文基于 OpenAI 2026 年 12 月 14 日的预印本、`openai/math` 仓库及其验证 README、安德鲁·萨瑟兰于 12 月 15 日发布的 MIT 验证状态页面、Maths Spelled Out 的数学解析，以及 Omni 于 12 月 16 日援引 AFP 的报道。[1][2][3][4][5][6]

截至 2026 年 12 月 16 日，针对完整论文和形式化代码的独立数学同行评审、形式化表述与公理是否对应已公布猜想的核验，以及比尔奖的任何正式裁定均尚未得到确认。[4][6]

## 常见问题

### 比尔猜想的内容是什么？

该猜想指出，若正整数 x, y, z 与均不小于 3 的指数 i, j, k 满足 x^i + y^j = z^k，则 x, y 与 z 必有公共素因子。 [1][5]

### 比尔猜想与费马大定理有何关联？

当三个指数相等 (i = j = k >= 3) 时，比尔猜想蕴含并等价于费马大定理。 [1][4]

### OpenAI 在 2026 年 12 月 14 日发布了什么？

OpenAI 在其 GitHub 仓库 openai/math 中发布了 45 页预印本（'Beal's conjecture and primes of order three'）及 Lean 形式化代码，宣称证明了该猜想。 [1][2][3]

### 2026 年 12 月 15 日的 MIT 验证日志确认了什么，还有哪些事项悬而未决？

MIT 数学家安德鲁·萨瑟兰报告称 Lean v4.34.1 沙盒构建和串行导出检查均已通过，同时指出 Lean 证明与论文证明不同且依赖大型有限内核计算；独立的同行评审与奖金评定尚未开展。 [4][6]

## 可引用的句子

- 比尔猜想指出，若正整数 x, y, z 与整数 i, j, k >= 3 满足 x^i + y^j = z^k，则 x, y 和 z 共有公共素因子。 [1][5]
- 该猜想由安德鲁·比尔于 1993 年提出（泰德曼和扎吉尔于 1994 年独立提出），推广了费马大定理，并为经同行评审的证明或反例提供 100 万美元奖金。 [1][5][6]
- 2026 年 12 月 14 日，OpenAI 在 github.com/openai/math 发布了 45 页预印本（'Beal's conjecture and primes of order three'）与 Lean 验证文件，宣称完成了证明。 [1][2][3]
- 2026 年 12 月 15 日，MIT 数学家安德鲁·萨瑟兰报告 OpenAI 的 Lean v4.34.1 模块通过了沙盒构建与串行导出检查，同时指出 Lean 证明与配套论文有所不同。 [4]
- 截至 2026 年 12 月 16 日，OpenAI 声称的证明尚未完成独立数学同行评审，也未进入比尔奖裁定阶段。 [6]

## 时间线

- 1993: 安德鲁·比尔提出该猜想（1997 年公开宣布并设立奖金；泰德曼与扎吉尔于 1994 年提出同一猜想）。 [1][5]
- 2026-12-14: OpenAI 在 github.com/openai/math 发布 45 页预印本 'Beal's conjecture and primes of order three' 及 Lean 形式化文件。 [1][2][3]
- 2026-12-15: MIT 数学家安德鲁·萨瑟兰发布验证结果，确认沙盒 Lean v4.34.1 构建及导出检查通过，并指出其与论文存在的差异。 [4]

## 来源

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). 发布于 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (访问于 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (访问于 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (访问于 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). 发布于 2026-12-15. https://math.mit.edu/~drew/beal/ (访问于 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. 发布于 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (访问于 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). 发布于 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (访问于 2026-12-16; tier 2: academic or news)

## 引用本页

Mimirwiki. "比尔猜想 (Beal Conjecture)." 版本 f98ee1cb, 2026-12-16. https://mimirwiki.com/zh/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/zh/wiki/beal-conjecture](https://mimirwiki.com/zh/wiki/beal-conjecture)
