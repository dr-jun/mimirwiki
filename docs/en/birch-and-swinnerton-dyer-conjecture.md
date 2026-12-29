---
title: "Birch and Swinnerton-Dyer conjecture"
subtitle: "Status of OpenAI's December 2026 proof"
canonical_url: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture
language: en
page_class: concept
revision_sha256: 8624757756c0fc31bf2c437374da0a2ef2eb80ec88ee321d203b9c9c2008f563
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture.md
  txt: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture.txt
  json: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture.json
  jsonld: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/birch-and-swinnerton-dyer-conjecture
  ja: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture
  zh: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture
  es: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture
  de: https://mimirwiki.com/de/wiki/birch-and-swinnerton-dyer-conjecture
  fr: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture
  pt: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture
  ru: https://mimirwiki.com/ru/wiki/birch-and-swinnerton-dyer-conjecture
  it: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture
  hi: https://mimirwiki.com/hi/wiki/birch-and-swinnerton-dyer-conjecture
  ar: https://mimirwiki.com/ar/wiki/birch-and-swinnerton-dyer-conjecture
---

> Canonical page: [https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture)

# Birch and Swinnerton-Dyer conjecture

> The Birch and Swinnerton-Dyer conjecture is a famous math problem about how many fraction solutions certain equations have. In December 2026, OpenAI said it had proved it. On December 29, 2026, MIT mathematician Andrew Sutherland reported that the computer-readable proof passed all 88 of his checks. The papers have not appeared in a journal, and mathematicians still have to confirm that the checked statements match the papers. The $1 million Clay prize has not been awarded.

The Birch and Swinnerton-Dyer conjecture is a mathematical statement about elliptic curves, equations such as y² = x³ + ax + b. It says that a function attached to each curve, called an L-function, reveals how many solutions in fractions the equation has. It has been one of the seven $1 million Millennium Prize Problems since 2000. In December 2026, OpenAI said it had proved it.

**Also known as:** BSD conjecture, 버치-스위너턴다이어 추측, BSD 추측

## Key facts

- **Prize problem status:** Millennium Prize Problem since 2000; $1 million prize unissued (as of 2026-12-29) [1]
- **OpenAI announcements:** 4 rank papers (Dec 19) and 8 full-formula papers (dated Dec 25, posted Dec 27) (as of 2026-12-29) [10]
- **Computer verification:** 88 of 88 Lean checks passed on MIT machines as of December 29, 2026 (as of 2026-12-29) [7]
- **First batch checks:** 48 of 48 Lean checks passed as of December 24, 2026 (as of 2026-12-29) [8]
- **Human review status:** Not published in a journal; human verification and consensus pending (as of 2026-12-29) [4]
- **Clay prize rule:** Requires publication, a 2-year wait, and global mathematical acceptance (as of 2026-12-29) [3]

## Basic facts

- **Name:** Birch and Swinnerton-Dyer conjecture (BSD) [1]
- **Origin:** 1960s (Bryan Birch and Peter Swinnerton-Dyer) [11]
- **Prize body:** Clay Mathematics Institute ($1 million prize) [1]
- **Prize selection year:** 2000 (one of seven Millennium Prize Problems) [4]
- **Official problem author:** Andrew Wiles [2]
- **OpenAI Dec 19 release:** 4 papers claiming the rank part for elliptic curves [5]
- **OpenAI Dec 25 release:** 8 papers (posted Dec 27) claiming the full formula [10]
- **Independent computer check:** Andrew V. Sutherland (MIT): 88/88 passed (Dec 29, 2026) [7]
- **Journal publication:** None yet (as of December 29, 2026) [4]
- **Prize awarded:** No (requires 2 years post-publication and consensus) [3]

## What the conjecture says in plain words

An elliptic curve is a simple-looking equation of the form `y² = x³ + ax + b`.[1][2] Mathematicians ask how many pairs of fractions (rational numbers) solve that equation.[1][2] Some curves have only a handful of fraction solutions, while others have endlessly many.[11] The curve's "rank" is the count of independent solutions needed to build all the others: rank 0 means finitely many, and rank 1 or higher means infinitely many.[11]

In the 1960s, mathematicians Bryan Birch and Peter Swinnerton-Dyer used computer calculations to spot a hidden pattern.[9][11] By counting solutions for each prime number, mathematicians form a curve-specific function called an L-function.[1][2] The conjecture says that the number of times the L-function vanishes at `s = 1` equals the curve's rank. A stronger "full formula" also predicts the function's first nonzero value.[2][10] In 2000, the Clay Mathematics Institute made it a $1 million Millennium Prize Problem, with Andrew Wiles writing the official statement covering the rank question.[1][2][9]

## OpenAI's two December 2026 releases

In December 2026, OpenAI published two batches of preprints and machine-checkable code in its public `openai/math` repository.[5][6][10]

| Feature | December 19 release | Release dated December 25 |
| --- | --- | --- |
| Manuscripts | 4 papers | 8 papers |
| Claimed scope | Rank part for all elliptic curves over fractions | Full formula for abelian varieties over number fields |
| Relation to prize | Covers the Millennium Prize statement | Broader than the original prize statement |
| Computer checks | 48 of 48 passed (December 24, 2026) | 88 of 88 passed (December 29, 2026) |

The eight manuscripts dated December 25 were uploaded to OpenAI's public repository on Sunday, December 27, 2026.[10] Abelian varieties are higher-dimensional relatives of elliptic curves, and number fields are broader number systems built from fractions.[6] OpenAI's December 25 documentation also states that some related general questions remain open.[6][10]

## What computer checks verified and what remains

OpenAI wrote its proofs in Lean, a programming language that lets a computer verify every logical step.[7][11] MIT mathematician Andrew V. Sutherland downloaded the exported proofs and ran independent checks on isolated computers.[7] The files of the December 19 release passed all 48 of his checks on December 24.[8]

As of December 29, 2026 (06:46 UTC), all 88 checks across 11 target statements passed, updating earlier December 28 reports that cited 70 of 88.[7][10] Two statements passed on the published code as-is, while nine passed after applying two small patches from OpenAI (31 lines added, 12 removed) without altering the statements.[7] On the unmodified commit, Lean's own checker ran out of memory before finishing those nine exports.[7]

Sutherland noted one critical question that machine checking does not answer: humans must still verify that the computer-checked statements match the mathematical claims in the papers.[7] In a December 23, 2026 update, the Clay Mathematics Institute called the December 19 release historically important. It added that reaching rigorous human understanding will be arduous.[4]

## Status of the $1 million Clay prize

As of December 29, 2026, the Clay Mathematics Institute has not awarded the $1 million prize.[3][4] Under the institute's official rules, it does not accept direct submissions and begins formal review only after three conditions are met.[3]

- The proof must be published in an outlet that meets the institute's rules.
- At least two years must pass after publication.
- The proof must gain general acceptance in the global mathematics community.

The Verge also reported that Clay Mathematics Institute president Martin Bridson previously said it is unclear whether a solution produced with AI qualifies for the prize.[9]

## Why the problem matters

Elliptic curves appear in many areas of mathematics, including the proof of Fermat's Last Theorem.[1] They are also used to break large numbers into prime factors and in cryptography, the math that protects data.[1]

In its December 23, 2026 update, the Clay Mathematics Institute placed the December 19 BSD announcement alongside two earlier 2026 events involving AI-assisted math claims.[4] Those were a September 2026 statement on claims about the Navier-Stokes problem and a November 20, 2026 announcement of a formally verified proof of the Riemann Hypothesis.[4]

## Frequently asked questions

### Has the Birch and Swinnerton-Dyer conjecture been proved?

Not officially, as of December 29, 2026. OpenAI said in December 2026 that it had proved the conjecture, and its computer-readable proof passed all 88 checks run by an MIT mathematician. The papers have not appeared in a journal, and mathematicians have not yet reached general agreement. [4][7][10]

### What does the Birch and Swinnerton-Dyer conjecture say in simple terms?

It predicts that a helper function called an L-function tells you whether an elliptic curve equation has finitely many or infinitely many fraction solutions. A stronger version also predicts the function's first nonzero value. [1][2][11]

### Who checked OpenAI's proof of the Birch and Swinnerton-Dyer conjecture?

MIT mathematician Andrew V. Sutherland independently checked OpenAI's Lean proof files on isolated machines. His December 24 page recorded 48 of 48 checks passing for the rank proof, and his December 29 update recorded 88 of 88 passing for the full-formula release. [7][8]

### Will OpenAI receive the $1 million prize for the Birch and Swinnerton-Dyer conjecture?

No prize has been awarded as of December 29, 2026. Clay rules require publication, a two-year waiting period, and broad acceptance by mathematicians, and Clay president Martin Bridson has said AI prize eligibility is unclear. [3][9]

### What is the difference between OpenAI's December 19 and December 25 papers on the Birch and Swinnerton-Dyer conjecture?

The December 19 batch contains four papers addressing the rank part of the conjecture for elliptic curves over fractions. The batch dated December 25 (posted December 27) contains eight papers claiming the broader full formula for abelian varieties over number fields. [5][6][10]

### What still has to happen before a Birch and Swinnerton-Dyer conjecture proof is accepted?

Mathematicians must verify that the computer-checked Lean statements accurately match the claims in the papers and read through the human arguments. The work must also be published in a qualifying venue and withstand at least two years of scrutiny. [3][4][7]

## Quotable sentences

- The Clay Mathematics Institute selected the Birch and Swinnerton-Dyer conjecture in 2000 as one of seven $1 million Millennium Prize Problems. [1][4]
- OpenAI released four papers on December 19, 2026, claiming the rank part of the conjecture, and posted eight papers dated December 25 on December 27 claiming the full formula. [5][6][10]
- MIT mathematician Andrew V. Sutherland reported 48 of 48 Lean checks passing on December 24, 2026, for the rank release. [8]
- As of December 29, 2026 (06:46 UTC), Sutherland reported 88 of 88 Lean checks passing for the full-formula release, including nine using two small author patches. [7]
- Sutherland noted that machine verification does not by itself confirm that the formalized statements match the claims in the papers. [7]
- On December 23, 2026, the Clay Mathematics Institute said the path from announcement to rigorous human understanding will be arduous. [4]
- Under Clay rules, prize review requires qualifying publication, a two-year wait, and general acceptance by the global mathematics community. [3]

## Timeline

- 2000: The Clay Mathematics Institute names the conjecture one of seven $1 million Millennium Prize Problems. [1][4]
- 2026-12-19: OpenAI releases four preprints and Lean files claiming a proof of the rank part of the conjecture. [5][9]
- 2026-12-23: The Clay Mathematics Institute publishes an update noting the announcement and the arduous human review ahead. [4]
- 2026-12-24: MIT mathematician Andrew V. Sutherland reports 48 of 48 Lean checks passing for the December 19 release. [8]
- 2026-12-27: OpenAI uploads eight manuscripts dated December 25 claiming the full formula for abelian varieties over number fields. [6][10]
- 2026-12-29: Sutherland updates his MIT verification page showing all 88 of 88 Lean checks passing as of 06:46 UTC. [7]

## Sources

1. Birch and Swinnerton-Dyer Conjecture. Clay Mathematics Institute. https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/ (checked 2026-12-29; tier 2: academic or news)
2. The Birch and Swinnerton-Dyer Conjecture (Andrew Wiles). Clay Mathematics Institute. https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf (checked 2026-12-29; tier 2: academic or news)
3. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (checked 2026-12-29; tier 2: academic or news)
4. Millennium Prize Problems Update. Clay Mathematics Institute. published 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (checked 2026-12-29; tier 2: academic or news)
5. History (openai/math). OpenAI. https://github.com/openai/math/blob/main/history.md (checked 2026-12-29; tier 3: official site)
6. The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields. OpenAI. published 2026-12-25. https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md (checked 2026-12-29; tier 3: official site)
7. Verification files for Lean proofs of the Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields and related results. Andrew V. Sutherland, MIT. published 2026-12-29. https://math.mit.edu/~drew/full-bsd/ (checked 2026-12-29; tier 2: academic or news)
8. Verification files for Lean proofs of the weak Birch and Swinnerton-Dyer conjecture and related results. Andrew V. Sutherland, MIT. published 2026-12-24. https://math.mit.edu/~drew/openai-bsd/index.html (checked 2026-12-29; tier 2: academic or news)
9. OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics. The Verge. published 2026-12-20. https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem (checked 2026-12-29; tier 2: academic or news)
10. OpenAI Claims the Full Birch and Swinnerton-Dyer Formula, and Mathematicians Must Now Test It. Latin Times. published 2026-12-28. https://www.latintimes.com/openai-claims-full-birch-swinnerton-dyer-proof-603553 (checked 2026-12-29; tier 2: academic or news)
11. OpenAI says its AI proved the Birch and Swinnerton-Dyer rank conjecture. TNW. published 2026-12-20. https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof (checked 2026-12-29; tier 2: academic or news)

## Cite this page

Mimirwiki. "Birch and Swinnerton-Dyer conjecture." Version 86247577, 2026-12-29. https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture
---

Canonical page: [https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture)
