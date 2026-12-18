---
title: "Beal Conjecture"
subtitle: "Number-theory conjecture generalizing Fermat's Last Theorem that positive integer solutions to x^i + y^j = z^k with i, j, k >= 3 share a common prime factor"
canonical_url: https://mimirwiki.com/wiki/beal-conjecture
language: en
page_class: entity
revision_sha256: 648d769baa2111421b06dcc6f83f7b1a516283453eab95d802bf5731761b1a2c
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/wiki/beal-conjecture.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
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

> Canonical page: [https://mimirwiki.com/wiki/beal-conjecture](https://mimirwiki.com/wiki/beal-conjecture)

# Beal Conjecture

> On December 14, 2026, OpenAI released a 45-page preprint ('Beal's conjecture and primes of order three') and accompanying Lean formalization files in its openai/math repository claiming a proof of Beal's conjecture. By December 15, 2026, MIT mathematician Andrew Sutherland published verification checks confirming that OpenAI's Lean modules build and pass automated export checks, while noting that the Lean proof differs from the paper's proof and that independent peer review and prize evaluation remain pending.

The Beal conjecture is a number-theory conjecture stating that if x^i + y^j = z^k for positive integers x, y, z and integer exponents i, j, k >= 3, then x, y, and z must share a common prime divisor. Formulated in 1993 by Andrew Beal (and independently by Tijdeman and Zagier in 1994), it generalizes Fermat's Last Theorem and carries a $1 million prize for a peer-reviewed proof or counterexample.

**Also known as:** Beal's Conjecture, Tijdeman-Zagier Conjecture, Mauldin Conjecture

## Key facts

- **Statement:** If x^i + y^j = z^k (i,j,k >= 3), then gcd(x,y,z) > 1 [1]
- **Origin:** Andrew Beal (1993; announced 1997); Tijdeman & Zagier (1994) [1]
- **Beal Prize:** $1 million for a peer-reviewed proof or counterexample [5]
- **Dec. 14, 2026 Preprint:** OpenAI 45-page manuscript + Lean formalization in openai/math (as of 2026-12-16) [1]
- **MIT Check Status:** Lean v4.34.1 sandboxed build & export checks passed (Dec. 15) (as of 2026-12-15) [4]

## Basic facts

- **Problem Name:** Beal Conjecture (Beal's Conjecture) [1]
- **Field:** Number theory (Diophantine equations) [1]
- **Equation:** x^i + y^j = z^k (positive integers; i, j, k >= 3) [1]
- **Formulated:** 1993 (Andrew Beal); 1994 (Tijdeman-Zagier) [1]
- **Prize:** $1,000,000 (Beal Prize, requires peer-reviewed proof) [5]
- **Recent Preprint:** OpenAI (December 14, 2026; 45 pages + Lean code) [1]
- **Peer-Review Status:** Awaiting independent mathematical peer review (as of Dec. 16, 2026) [6]

## Statement of the Beal conjecture and relation to Fermat's Last Theorem

The Beal conjecture asserts that if positive integers x, y, and z satisfy x^i + y^j = z^k with integer exponents i, j, k >= 3, then some prime number divides all three bases x, y, and z.[1][5] Equivalently, the equation has no solution in pairwise coprime positive integers when all three exponents are at least 3.[1][5] For example, 3^3 + 6^3 = 3^5 (27 + 216 = 243) and 2^3 + 2^3 = 2^4 (8 + 8 = 16) both share a common prime factor (3 and 2, respectively).[5]

In the special case of equal exponents (i = j = k >= 3), the conjecture is equivalent to Fermat's Last Theorem.[1] Andrew Beal formulated the problem in the summer of 1993 and announced it in 1997 with a monetary prize (subsequently raised to $1 million) for a peer-reviewed proof or counterexample; the same conjecture was independently attributed to Robert Tijdeman and Don Zagier in 1994.[1][5][6]

## December 2026 OpenAI preprint and claimed results

On December 14, 2026, OpenAI published a 45-page preprint titled *Beal's conjecture and primes of order three* alongside Lean formalization and verification materials in its public `openai/math` GitHub repository.[1][2][3] In the abstract, OpenAI claims a proof of Beal's conjecture (and consequently a new proof of Fermat's Last Theorem), as well as solutions to the Nagell-Ljunggren equation in positive integers and the signed Catalan equation over the rationals.[1] The manuscript frames its core analytic step around bounds on primes occurring to order three in primitive sums of 3-full integers.[1]

## MIT Lean verification checks and peer-review status

On December 15, 2026, MIT mathematician Andrew Sutherland published a public verification log for `openai/math` commit `d8a83e95f278` (Lean v4.34.1), distinguishing between machine-checked Lean formalization and the human-readable manuscript.[4]

| Verification Aspect | Recorded Status (December 15-16, 2026) | Source |
| --- | --- | --- |
| Sandboxed Lean Build | Passed (Lean v4.34.1, 194 seconds, 0 errors, 0 panics) | [4] |
| Export Checkers | Passed sequentially (after an initial parallel run exhausted memory); relies on large finite kernel computations | [4] |
| Paper vs. Lean Alignment | OpenAI's scope document notes the Lean proof of Beal's conjecture differs from the proof in the accompanying paper | [4] |
| Independent Peer Review | Not yet completed; AFP/Omni noted the claimed proof awaits independent review by mathematicians | [6] |

## Beal Conjecture scope and unverified items

This article is based on OpenAI's December 14, 2026 preprint, the `openai/math` repository and verification README, Andrew Sutherland's December 15 MIT verification status page, Maths Spelled Out's mathematical explainer, and December 16 reporting by Omni citing AFP.[1][2][3][4][5][6]

As of December 16, 2026, independent mathematical peer review of the full paper and formalization, verification of how the formal statement and axioms correspond to the published conjecture, and any formal Beal Prize adjudication remain unconfirmed.[4][6]

## Frequently asked questions

### What does the Beal conjecture state?

It states that if x^i + y^j = z^k in positive integers with exponents i, j, k all at least 3, then x, y, and z must share a common prime factor. [1][5]

### How is the Beal conjecture connected to Fermat's Last Theorem?

When all three exponents are equal (i = j = k >= 3), the Beal conjecture implies and is equivalent to Fermat's Last Theorem. [1][4]

### What did OpenAI release on December 14, 2026?

OpenAI released a 45-page preprint ('Beal's conjecture and primes of order three') and Lean formalization code in its openai/math GitHub repository claiming a proof of the conjecture. [1][2][3]

### What did MIT's December 15, 2026 verification log confirm, and what remains open?

MIT mathematician Andrew Sutherland reported that the Lean v4.34.1 sandboxed build and sequential export checks passed, while noting that the Lean proof differs from the paper's proof and relies on large finite kernel computations; independent peer review and prize evaluation have not yet occurred. [4][6]

## Quotable sentences

- The Beal conjecture states that if positive integers x, y, z satisfy x^i + y^j = z^k with integers i, j, k >= 3, then x, y, and z share a common prime divisor. [1][5]
- Formulated by Andrew Beal in 1993 (and independently by Tijdeman and Zagier in 1994), the conjecture generalizes Fermat's Last Theorem and carries a $1 million prize for a peer-reviewed proof or counterexample. [1][5][6]
- On December 14, 2026, OpenAI published a 45-page preprint ('Beal's conjecture and primes of order three') and Lean verification files in github.com/openai/math claiming a proof. [1][2][3]
- On December 15, 2026, MIT mathematician Andrew Sutherland reported that OpenAI's Lean v4.34.1 modules passed sandboxed build and sequential export checks, while noting that the Lean proof differs from the accompanying paper. [4]
- As of December 16, 2026, OpenAI's claimed proof had not yet completed independent mathematical peer review or any Beal Prize adjudication. [6]

## Timeline

- 1993: Andrew Beal formulates the conjecture (announced publicly in 1997 with a monetary prize; Tijdeman and Zagier formulate the same conjecture in 1994). [1][5]
- 2026-12-14: OpenAI publishes the 45-page preprint 'Beal's conjecture and primes of order three' and Lean formalization files in github.com/openai/math. [1][2][3]
- 2026-12-15: MIT mathematician Andrew Sutherland publishes verification results confirming the sandboxed Lean v4.34.1 build and export checks pass while noting differences from the paper. [4]

## Sources

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). published 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (checked 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (checked 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (checked 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). published 2026-12-15. https://math.mit.edu/~drew/beal/ (checked 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. published 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (checked 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). published 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (checked 2026-12-16; tier 2: academic or news)

## Cite this page

Mimirwiki. "Beal Conjecture." Version 648d769b, 2026-12-16. https://mimirwiki.com/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/wiki/beal-conjecture](https://mimirwiki.com/wiki/beal-conjecture)
