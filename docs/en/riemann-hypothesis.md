---
title: "Riemann hypothesis"
subtitle: "The prime number problem proved with AI in November 2026"
canonical_url: https://mimirwiki.com/wiki/riemann-hypothesis
language: en
page_class: concept
revision_sha256: 8e20b71250256583cac249c6cdf3b2c7e90fc1363ac9150d2bf4b7390e3de763
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/wiki/riemann-hypothesis.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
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

> Canonical page: [https://mimirwiki.com/wiki/riemann-hypothesis](https://mimirwiki.com/wiki/riemann-hypothesis)

# Riemann hypothesis

> The Riemann hypothesis predicts how evenly prime numbers are spaced. On November 20, 2026, Anthropic's Levent Alpöge released a proof created with Claude. On November 21, the Lean FRO and Mathlib confirmed it, and MIT's Andrew Sutherland passed separate checks. No journal paper or Clay prize exists yet. A version of about 76,000 lines followed on November 25, and in December mathematicians began explaining how the proof works.

The Riemann hypothesis is an 1859 conjecture about how evenly prime numbers (like 2, 3, 5, and 7, divisible only by 1 and themselves) are spread out. In 2000, the Clay Mathematics Institute named it one of seven Millennium Prize Problems with a $1 million award. In November 2026, Levent Alpöge released a computer-checked proof created with Anthropic's AI model Claude. Human mathematicians are still working to explain the full proof in plain writing.

**Also known as:** RH, Generalized Riemann Hypothesis, GRH, Hilbert's Eighth Problem

## Key facts

- **Proposed by:** Bernhard Riemann (1859) [1]
- **Millennium Prize:** $1,000,000 (Clay Mathematics Institute, 2000) [3]
- **AI-assisted proof released:** November 20, 2026 (Levent Alpöge with Claude) [4]
- **Computer verification:** Confirmed November 21, 2026 (Lean FRO, Mathlib, MIT) (as of 2026-12-29) [4]
- **Shortened proof size:** About 76,000 lines of Lean code (down from 17 million) (as of 2026-12-29) [5]
- **Prize status:** Not awarded; journal publication and 2-year wait required (as of 2026-12-29) [2]

## Basic facts

- **Field:** Number theory (mathematics) [1]
- **First proposed:** 1859 by Bernhard Riemann [1]
- **Prize list:** Clay Millennium Prize Problems ($1 million, 2000) [3]
- **2026 proof author:** Levent Alpöge with Claude (Anthropic) [4]
- **Proof release date:** November 20, 2026 [6]
- **Initial Lean proof size:** 17,374,215 lines (175,187 files) [6]
- **Shortened Lean proof:** About 76,000 lines (Luke Sernau, November 25, 2026) [5]
- **Formal verification:** Lean FRO, Mathlib Initiative, Andrew Sutherland (MIT) [4]
- **Independent checkers:** Lean kernel, nanoda, con-leche, con-ron, lean4lean [6]
- **Journal publication:** Not yet published (as of 2026-12-29) [2]
- **Millennium Prize awarded:** No (as of 2026-12-29) [3]

## What the Riemann hypothesis says in plain terms

The Riemann hypothesis asks how prime numbers (numbers like 2, 3, 5, and 7 that divide only by 1 and themselves) are spaced out.[1][4] Prime numbers grow rarer as you count higher, and they do not follow a simple repeating pattern.[1] An older result called the prime number theorem gives the average count of primes up to any number.[1] The Riemann hypothesis describes how far the real count of primes can stray from that average.[1] Scientific American explained the idea simply: no matter how high you count, primes never bunch up into a sudden, abnormal clump.[5]

German mathematician Bernhard Riemann stated the problem in 1859 using the Riemann zeta function, a formula linking prime numbers to points on a number plane.[1][8] In mathematical terms, the conjecture states that every non-obvious point where that function equals zero lies on one vertical line with a real part of 1/2.[1] Before any complete proof existed, mathematicians had already checked the first 10 trillion of those zero points by computer, and every one landed on that line.[1]

## The November 2026 Riemann hypothesis proof with AI

On November 20, 2026, Anthropic mathematician Levent Alpöge published a proof of the Riemann hypothesis built together with Anthropic's AI model Claude.[4][10] The release also covered a broader version called the generalized Riemann hypothesis for a wider family of prime-related functions.[6][8] Instead of a traditional paper, Alpöge released a four-page note and over 17 million lines in Lean, a computer language that checks math logic step by step.[5][6][8] Alpöge wrote that an AI-written English version passed 250,000 pages and was unreadable, so he shared the machine-checked code directly.[8]

The table below lists the main events in the history of the Riemann hypothesis.[1][3][4][5][6]

| Date | Milestone |
| --- | --- |
| 1859 | Bernhard Riemann proposes the conjecture |
| 2000 | Clay Mathematics Institute names it a $1 million Millennium Prize Problem |
| 2026-11-20 | Levent Alpöge releases a proof in about 17 million lines of Lean code |
| 2026-11-21 | Lean FRO and Mathlib Initiative confirm the statement and proof are correct |
| 2026-11-25 | Luke Sernau of Anthropic releases a shorter proof of about 76,000 lines |
| 2026-12-23 | Clay Mathematics Institute calls the announcement a moment of enormous historic significance |

Five days after the first release, another Anthropic employee, Luke Sernau, reduced the proof from 17 million lines to about 76,000 lines.[5][11] Sutherland checked this shorter proof separately, and it passed.[11] Scientific American noted that 76,000 lines is a normal size for a major human-written Lean proof and is much easier for experts to read.[5]

## What computers checked in the Riemann hypothesis proof

Computer verification confirmed that the logical steps in the Lean code match the actual Riemann hypothesis without hidden shortcuts.[4][6] On November 21, 2026, the Lean Focused Research Organization (Lean FRO) and the Mathlib Initiative (the groups behind Lean and its standard math library) issued a joint statement.[4][9] They certified that both the theorem statement and the proof of the Riemann hypothesis are correct.[4][9]

MIT mathematician Andrew Sutherland also rebuilt and audited all 175,187 files independently inside a sealed computer environment with no internet access.[6] He told Scientific American that the chance anything is wrong in the computer check is approximately zero.[4] Sutherland's audit confirmed three main points:[6] - Exact statement match: Comparison tools confirmed the code proves Mathlib's official definition of the Riemann hypothesis, without changing symbol meanings.[4][6] - Standard rules only: All five headline results rely only on Lean's three standard logical starting rules (axioms).[6] - Independent checkers: Separate checking programs written by different teams (including nanoda, con-leche, con-ron, and lean4lean) all accepted the full proof.[6]

## What human mathematicians still need to do on the Riemann hypothesis

Even after computer checks passed, human mathematicians still need to read, understand, and write out the Riemann hypothesis proof in a clear human-readable paper.[3][8] Mathematician Daniel Litt put it this way: the Lean proof is very likely correct, but no human understands it yet.[8] At the same time, mathematicians began breaking the shortened proof apart quickly through online collaboration.[5]

In a December 8, 2026 Scientific American report, experts said they had already mapped the broad outline of the proof.[5] Andrew Sutherland said the proof is not unreadable alien math that humans cannot grasp.[5] Aarhus University mathematician Paul Nelson said the proof pulls together human number theory built over the past 60 years.[5] A December 1, 2026 arXiv study by Leonidas Askianakis examined 58 steps of the proof and found every step uses at least one technique published earlier.[7]

Another open question is how credit should be divided between Levent Alpöge and the internal Claude model.[5] Princeton mathematician Will Sawin told Scientific American that it is very hard to tell who deserves primary credit because nobody outside saw their conversations.[5]

## The Millennium Prize and related problems for the Riemann hypothesis

The Clay Mathematics Institute has not awarded the $1 million Millennium Prize for the Riemann hypothesis as of December 29, 2026.[2][3] Under the institute's official rules, the institute does not accept direct submissions for a prize.[2] Before a review can even begin, three conditions must be met:[2] - Publication in a qualifying mathematical venue.[2] - A waiting period of at least two years after publication.[2] - Broad acceptance across the global mathematics community.[2]

In a December 23, 2026 update, the Clay Mathematics Institute called Alpöge's announcement a moment of enormous historic significance.[3] The institute stressed that reaching rigorous human understanding will take hard work and that its unhurried evaluation process remains important.[3] The same December 23 update noted a second Millennium Prize claim. On December 19, 2026, OpenAI released a formally checked proposed proof of the Birch and Swinnerton-Dyer conjecture.[3]

## Frequently asked questions

### Has the Riemann hypothesis been proved?

A computer-checked proof of the Riemann hypothesis was released on November 20, 2026, and passed independent checks by the Lean FRO, Mathlib Initiative, and MIT mathematician Andrew Sutherland. However, a human-readable journal paper, two-year waiting period, and Clay Mathematics Institute prize decision have not happened yet as of December 29, 2026. [2][3][4][6]

### Who proved the Riemann hypothesis?

Anthropic mathematician Levent Alpöge released the November 2026 proof after creating it together with Anthropic's AI model Claude. Princeton mathematician Will Sawin noted it is hard to divide credit between Alpöge and the AI because their chats are not public. [4][5]

### What does the Riemann hypothesis say in simple terms?

The Riemann hypothesis predicts how evenly prime numbers are spread out among all whole numbers. As Scientific American summarized it, no matter how high you count, prime numbers never bunch together in a sudden abnormal clump. [1][5]

### Who checked the proof of the Riemann hypothesis?

The Lean Focused Research Organization and the Mathlib Initiative certified on November 21, 2026, that both the statement and proof are correct. MIT mathematician Andrew Sutherland separately rebuilt all 175,187 files in an offline environment and verified them with multiple independent checking programs. [4][6][9]

### Has anyone won the $1 million prize for the Riemann hypothesis?

No one has won the prize yet. Under Clay Mathematics Institute rules, a proof must appear in a qualifying outlet, wait two years, and win broad acceptance before review begins. [2][3]

### Do humans understand the proof of the Riemann hypothesis?

Not completely yet, though experts have already mapped its main structure. The proof was shortened from 17 million lines to about 76,000 lines. Andrew Sutherland and Paul Nelson said it builds on 60 years of human number theory and can be understood by people. [5][7][8]

## Quotable sentences

- Bernhard Riemann proposed the Riemann hypothesis in 1859 to describe how prime numbers deviate from their average distribution. [1]
- In 2000, the Clay Mathematics Institute named the Riemann hypothesis one of seven Millennium Prize Problems carrying a $1 million award. [1][3]
- On November 20, 2026, Anthropic mathematician Levent Alpöge released a Lean proof of the Riemann hypothesis developed with Claude, originally spanning 17,374,215 lines. [4][6][10]
- On November 21, 2026, the Lean FRO and Mathlib Initiative certified that both the theorem statement and the proof of the Riemann hypothesis are correct. [4][9]
- MIT mathematician Andrew Sutherland verified the Lean proof using only three standard axioms and independent checking programs including nanoda, con-leche, con-ron, and lean4lean. [6]
- On November 25, 2026, Luke Sernau of Anthropic released a shorter Lean proof of about 76,000 lines, and Andrew Sutherland checked it separately. [5][11]
- A December 1, 2026 arXiv analysis of 58 steps in the proof found that every examined step uses at least one previously documented mathematical technique. [7]
- As of December 29, 2026, the Clay Mathematics Institute has not awarded the $1 million prize because publication, a two-year wait, and broad community acceptance are required. [2][3]

## Timeline

- 1859: Bernhard Riemann proposes the Riemann hypothesis in his paper on prime numbers. [1]
- 2000: The Clay Mathematics Institute names the Riemann hypothesis a $1 million Millennium Prize Problem. [3]
- 2026-11-20: Levent Alpöge releases a proof of the Riemann hypothesis developed with Claude in about 17 million lines of Lean code. [4][6][10]
- 2026-11-21: The Lean FRO and Mathlib Initiative certify that both the statement and proof are correct. [4][9]
- 2026-11-25: Luke Sernau of Anthropic releases a shorter Lean proof of about 76,000 lines. [5][11]
- 2026-12-01: An arXiv study examines 58 steps of the proof and finds each relies on earlier documented techniques. [7]
- 2026-12-23: The Clay Mathematics Institute calls the proof announcement a moment of enormous historic significance while noting human understanding takes time. [3]

## Sources

1. Riemann Hypothesis. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (checked 2026-12-29; tier 2: academic or news)
2. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (checked 2026-12-29; tier 2: academic or news)
3. Millennium Prize Problems Update. Clay Mathematics Institute. published 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (checked 2026-12-29; tier 2: academic or news)
4. The AI Riemann hypothesis proof is true, independent mathematicians confirm. Scientific American. published 2026-11-20. https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/ (checked 2026-12-29; tier 2: academic or news)
5. No, the Riemann hypothesis proof is not 'alien math'. Scientific American. published 2026-12-08. https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/ (checked 2026-12-29; tier 2: academic or news)
6. Verification files for the Lean proof of the Riemann Hypothesis. Andrew V. Sutherland (MIT). published 2026-11-20. https://math.mit.edu/~drew/grh/ (checked 2026-12-29; tier 2: academic or news)
7. Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis. arXiv (Leonidas Askianakis). published 2026-12-01. https://arxiv.org/abs/2612.00887 (checked 2026-12-29; tier 2: academic or news)
8. AI may have solved one of math's greatest mysteries, but no human understands the proof. ScienceDaily (The Conversation). published 2026-12-26. https://www.sciencedaily.com/releases/2026/12/261220235615.htm (checked 2026-12-29; tier 2: academic or news)
9. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization and Mathlib Initiative. published 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (checked 2026-11-23; tier 3: official site)
10. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpöge. published 2026-11-20. https://alpo.ge/remark.pdf (checked 2026-11-23; tier 3: official site)
11. Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions. Andrew V. Sutherland, MIT. published 2026-12-24. https://math.mit.edu/~drew/shortgrh/ (checked 2026-12-29; tier 2: academic or news)

## Cite this page

Mimirwiki. "Riemann hypothesis." Version 8e20b712, 2026-12-29. https://mimirwiki.com/wiki/riemann-hypothesis
---

Canonical page: [https://mimirwiki.com/wiki/riemann-hypothesis](https://mimirwiki.com/wiki/riemann-hypothesis)
