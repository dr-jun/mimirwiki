---
title: "Langlands program"
subtitle: "The conjectures and the 18-million-line proof claimed in 2026"
canonical_url: https://mimirwiki.com/wiki/langlands-program
language: en
page_class: concept
revision_sha256: 046ac207e30240f9e6d2e4eb4fe794354bc81c82706f8064949f4ed786a75ff7
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/wiki/langlands-program.md
  txt: https://mimirwiki.com/wiki/langlands-program.txt
  json: https://mimirwiki.com/wiki/langlands-program.json
  jsonld: https://mimirwiki.com/wiki/langlands-program.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/langlands-program
  ja: https://mimirwiki.com/ja/wiki/langlands-program
  zh: https://mimirwiki.com/zh/wiki/langlands-program
  es: https://mimirwiki.com/es/wiki/langlands-program
  de: https://mimirwiki.com/de/wiki/langlands-program
  fr: https://mimirwiki.com/fr/wiki/langlands-program
  pt: https://mimirwiki.com/pt/wiki/langlands-program
  ru: https://mimirwiki.com/ru/wiki/langlands-program
  it: https://mimirwiki.com/it/wiki/langlands-program
  hi: https://mimirwiki.com/hi/wiki/langlands-program
  ar: https://mimirwiki.com/ar/wiki/langlands-program
---

> Canonical page: [https://mimirwiki.com/wiki/langlands-program](https://mimirwiki.com/wiki/langlands-program)

# Langlands program

> The Langlands program is a set of conjectures, started by Robert Langlands in 1967, that links number theory with the mathematics of waves, and in December 2026 an anonymous author posted 18 million lines of code claiming to prove part of it. MIT mathematician Andrew V. Sutherland is running independent computer checks on the exported proof. As of December 29, 2026, five of eight checks passed, one was still running, and two gave no verdict because the file was too large. Even if computer checks pass, mathematicians must separately verify whether the code's definitions match the classical conjectures.

The Langlands program is a large set of mathematical conjectures, which are statements believed true but not yet proved, linking whole numbers with waves. Canadian mathematician Robert Langlands launched the program in 1967 in a letter to André Weil. Mathematicians often call the Langlands program a grand unified theory of mathematics.

**Also known as:** Langlands correspondence, Langlands reciprocity, Langlands conjectures

## Key facts

- **Started by:** Robert P. Langlands [6]
- **Started:** 1967 (letter to André Weil) [6]
- **Fields linked:** Number theory and harmonic analysis [5]
- **Major honor:** 2018 Abel Prize [8]
- **Claimed proof size:** 18,164,373 lines of Lean code (posted December 2026) [1]
- **MIT computer checks:** 5 of 8 passed, 1 running, 2 no verdict (as of December 29, 2026) (as of 2026-12-29) [1]

## Basic facts

- **Originator:** Robert P. Langlands (Institute for Advanced Study) [6]
- **Year started:** 1967 [6]
- **Mathematical fields:** Number theory, harmonic analysis, representation theory, geometry [5]
- **Key objects paired:** Galois representations and automorphic forms [5]
- **Related theorem:** Fermat's Last Theorem (proved 1994 using a special case) [5]
- **2018 award:** Abel Prize to Robert P. Langlands [8]
- **2024 milestone:** Proof of geometric Langlands conjecture by nine mathematicians [9]
- **December 2026 repository:** constantterm/gln on GitHub (anonymous author) [2]
- **Code language:** Lean (v4.34.1 with Mathlib) [1]
- **Repository size:** 129,496 Lean files, 18,164,373 lines, 99.7 GB export [1]
- **MIT check status:** 5 passed, 1 running, 2 no verdict, 0 rejected (as of 2026-12-29) [1]

## What the Langlands program says

The Langlands program connects two branches of mathematics that look unrelated at first glance.[5][7] Number theory studies whole numbers and polynomial equations.[5][7] Harmonic analysis studies how waves such as sound and light break down into simple repeating waves.[5][7] The Langlands program predicts that objects in number theory pair up directly with objects in harmonic analysis.[5][7]

On the number theory side sit Galois representations, which write the symmetries that swap an equation's solutions as grids of numbers called matrices.[5] On the wave side sit automorphic forms, which are generalized repeating wave functions whose outputs stay the same after regular shifts.[5][7]

Quanta Magazine illustrates the link with the equation x³ - 2 = 0.[5] That equation has three solutions and six symmetries that rearrange them.[5] Numbers summarizing those six symmetries appear directly as the coefficients of a wave-like function called a modular form.[5]

## History and milestones of the Langlands program

Robert Langlands, now an emeritus professor at the Institute for Advanced Study (IAS) in Princeton, New Jersey, launched the Langlands program in 1967.[6][8] In his 17-page letter to French mathematician André Weil, Langlands asked Weil to read his ideas as "pure speculation".[6]

| Year | Event |
| --- | --- |
| 1967 | Robert Langlands, then 30 years old, sends a 17-page letter outlining the program to André Weil.[6][9] |
| 1994 | Andrew Wiles uses a special case of the correspondence to prove Fermat's Last Theorem.[5] |
| 2018 | Robert Langlands wins the Abel Prize for connecting representation theory to number theory.[8] |
| 2024 | Nine mathematicians prove the geometric Langlands conjecture in five papers totaling over 800 pages.[9] |
| 2026 | In late December, an anonymous GitHub author posts Lean code claiming to prove Langlands reciprocity for GL_n.[1][2] |

## The Langlands program proof claimed in December 2026

In late December 2026, a GitHub account named `constantterm` published a repository called `gln` whose README file names the author only as "anonymous".[2] The Decoder described it as a proposed AI-assisted proof of part of the Langlands program.[3] The author wrote the code in Lean, an open-source programming language that lets a computer verify whether every proof step obeys logical rules.[4]

The repository claims to prove 29 main results, including Langlands reciprocity for GL_n over number fields, the Ramanujan and Selberg conjectures, and the Grand Riemann Hypothesis.[2][4] The last one extends the Riemann hypothesis to a wider family of functions.[4] A number field is a number system made by adding solutions of equations to the fractions.[5] GL_n is the group of n×n number grids that another grid can undo. Five of the 29 main declarations restate or combine earlier results in the file, and the author published no standard written math paper.[4]

| Item | Size |
| --- | --- |
| Lean files | 129,496[1] |
| Lines of code | 18,164,373[1] |
| Statements to prove | 3,858 (29 main, 3,829 supporting)[1] |
| Lines of definitions | 37,779[1] |
| Exported proof file | 99.7 GB (uncompressed)[1] |

## What MIT computer checks show for the Langlands program code

MIT mathematician Andrew V. Sutherland exported the `constantterm/gln` proof and ran independent verification checks on a separate network-isolated machine.[1] As of December 29, 2026, at 15:31 UTC, five of eight checks passed and one was still running.[1] Two checks gave no verdict because the exported file was too large.[1]

| Check | Result |
| --- | --- |
| Challenge export | Passed[1] |
| comparator | Still running[1] |
| con-leche comparison | Passed[1] |
| con-ron comparison | No verdict (file too large)[1] |
| Lean paranoid kernel | Passed[1] |
| nanoda | Passed[1] |
| con-leche | Passed[1] |
| con-ron | No verdict (file too large)[1] |

None of the checks rejected the proof.[1] In prefix tests on the 99.7 GB export, the `con-ron` checker accepted the first 69% of declarations before hitting its capacity limit.[1]

Sutherland emphasized that computer checks show only whether the code proves the exact statements written in the author's challenge file.[1] Whether those 37,779 lines of definitions accurately match the standard conjectures named by mathematicians is a separate question that the checks do not answer.[1]

## Why the Langlands program matters

Mathematicians often describe the Langlands program as a "grand unified theory of mathematics".[5][6] Linking distant areas of mathematics lets researchers solve difficult problems on one side using methods from the other, as Andrew Wiles did for Fermat's Last Theorem.[5] Mathematicians have also applied Langlands connections to long-standing questions about the distribution and properties of prime numbers.[6]

In the 2000s, theoretical physicists Anton Kapustin and Edward Witten showed that the geometric Langlands correspondence connects to electric-magnetic duality.[5] Electric-magnetic duality is a symmetry in certain quantum theories that swaps electric and magnetic fields.[5] The Clay Mathematics Institute describes the Langlands program as a "cornerstone of modern number theory".[10]

## Frequently asked questions

### What is the Langlands program in simple terms?

The Langlands program is a set of mathematical predictions that link whole numbers and equations with repeating waves. It proposes that symmetries of polynomial equations match wave-like functions called automorphic forms. [5][7]

### Who started the Langlands program?

Canadian mathematician Robert P. Langlands started the Langlands program in 1967 by sending a 17-page handwritten letter to André Weil. Langlands is an emeritus professor at the Institute for Advanced Study in Princeton and won the 2018 Abel Prize for this work. [6][8]

### Has the Langlands program been proved?

No, the full Langlands program has not been proved. Mathematicians have proved major parts, including a special case used for Fermat's Last Theorem in 1994 and the geometric Langlands conjecture in 2024. MIT computer checks on the December 2026 claim remain underway. [1][5][9]

### What does the constantterm code claim about the Langlands program?

The anonymous GitHub repository constantterm/gln claims to prove 29 main results in Lean code. Those claims include Langlands reciprocity for GL_n over number fields, the Ramanujan and Selberg conjectures, and the Grand Riemann Hypothesis. Five of those 29 statements restate or combine earlier results, and no written paper accompanies the code. [2][4]

### What has MIT found so far about the Langlands program code?

As of December 29, 2026, at 15:31 UTC, MIT mathematician Andrew V. Sutherland reported that five of eight computer checks passed, one was still running, two gave no verdict due to file size, and none rejected the proof. Sutherland noted that these checks do not verify whether the code's 37,779 lines of definitions match standard mathematical conjectures. [1]

### How is the Langlands program connected to Fermat's Last Theorem?

In 1994, Andrew Wiles proved Fermat's Last Theorem by proving a special case of a Langlands-type correspondence between elliptic curves and modular forms. That correspondence ruled out any counterexample to Fermat's equation. [5]

## Quotable sentences

- Canadian mathematician Robert P. Langlands launched the Langlands program in 1967 in a 17-page letter to André Weil. [6][9]
- The Langlands program predicts systematic correspondences linking Galois representations in number theory with automorphic forms in harmonic analysis. [5][7]
- Andrew Wiles proved Fermat's Last Theorem in 1994 using a special case of a Langlands-type correspondence between elliptic curves and modular forms. [5]
- Robert P. Langlands received the 2018 Abel Prize for his program connecting representation theory to number theory. [8]
- A team of nine mathematicians proved the geometric Langlands conjecture in five papers totaling over 800 pages, reported in July 2024. [9]
- In late December 2026, an anonymous GitHub account named constantterm published 129,496 Lean files totaling 18,164,373 lines claiming to prove Langlands reciprocity for GL_n and related conjectures. [1][2]
- As of December 29, 2026, at 15:31 UTC, MIT mathematician Andrew V. Sutherland reported five of eight computer checks passed, one still running, two with no verdict due to file size, and zero rejections. [1]

## Timeline

- 1967: Robert Langlands sends a 17-page letter to André Weil proposing the connections that begin the Langlands program. [6][9]
- 2018-03-20: The Norwegian Academy of Science and Letters announces Robert P. Langlands as the winner of the 2018 Abel Prize. [6][8]
- 2024-07-19: Quanta Magazine reports that nine mathematicians have proved the geometric Langlands conjecture in over 800 pages. [9]
- 2026-12-29: MIT mathematician Andrew V. Sutherland reports five of eight computer checks passed on the anonymous constantterm/gln Lean code. [1]

## Sources

1. Verification files for Lean proofs of Langlands reciprocity for GLn and related results. Andrew V. Sutherland, MIT. published 2026-12-29. https://math.mit.edu/~drew/gln/ (checked 2026-12-30; tier 2: academic or news)
2. GitHub - constantterm/gln. constantterm. https://github.com/constantterm/gln (checked 2026-12-30; tier 3: official site)
3. Someone may have proved part of the "grand unified theory of mathematics" with AI. The Decoder. published 2026-12-29. https://the-decoder.com/someone-may-have-proved-part-of-the-grand-unified-theory-of-mathematics-with-ai/ (checked 2026-12-30; tier 2: academic or news)
4. Anonymous researcher posts 18M lines of math code, MIT checks claims. Interesting Engineering. published 2026-12-30. https://interestingengineering.com/science/anonymous-researcher-18m-lines-math-code-mit-checks (checked 2026-12-30; tier 2: academic or news)
5. What Is Math's Mysterious Langlands Program Really About?. Quanta Magazine. published 2026-09-09. https://www.quantamagazine.org/what-is-maths-mysterious-langlands-program-really-about-20260909/ (checked 2026-12-30; tier 2: academic or news)
6. Robert Langlands, Mathematical Visionary, Wins the Abel Prize. Quanta Magazine. published 2018-03-20. https://www.quantamagazine.org/robert-langlands-mathematical-visionary-wins-the-abel-prize-20180320/ (checked 2026-12-30; tier 2: academic or news)
7. A glimpse of the Laureate's work. The Abel Prize. https://abelprize.no/sites/default/files/2021-04/a_glimpse_of_the_Laureates_work_Abel_2018_.pdf (checked 2026-12-30; tier 2: academic or news)
8. 2018: Robert P. Langlands. The Abel Prize. https://abelprize.no/abel-prize-laureates/2018 (checked 2026-12-30; tier 2: academic or news)
9. Monumental Proof Settles Geometric Langlands Conjecture. Quanta Magazine. published 2024-07-19. https://www.quantamagazine.org/monumental-proof-settles-geometric-langlands-conjecture-20240719/ (checked 2026-12-30; tier 2: academic or news)
10. The Langlands Programme: Recent Trends, New Developments, and Applications. Clay Mathematics Institute. https://www.claymath.org/events/the-langlands-programme-recent-trends-new-developments-and-applications/ (checked 2026-12-30; tier 2: academic or news)

## Cite this page

Mimirwiki. "Langlands program." Version 046ac207, 2026-12-30. https://mimirwiki.com/wiki/langlands-program
---

Canonical page: [https://mimirwiki.com/wiki/langlands-program](https://mimirwiki.com/wiki/langlands-program)
