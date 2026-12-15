---
title: "Vertical 3D DRAM"
subtitle: "Next-generation DRAM architecture stacking memory cells vertically in multiple layers inside a single silicon chip"
canonical_url: https://mimirwiki.com/wiki/vertical-3d-dram
language: en
page_class: concept
revision_sha256: ee1641d7184def9ecc175a0a6395099cbda724b6e419a648d4b955f22246343d
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/wiki/vertical-3d-dram.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/vertical-3d-dram
  ja: https://mimirwiki.com/ja/wiki/vertical-3d-dram
  zh: https://mimirwiki.com/zh/wiki/vertical-3d-dram
  es: https://mimirwiki.com/es/wiki/vertical-3d-dram
  de: https://mimirwiki.com/de/wiki/vertical-3d-dram
  fr: https://mimirwiki.com/fr/wiki/vertical-3d-dram
  pt: https://mimirwiki.com/pt/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  it: https://mimirwiki.com/it/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/wiki/vertical-3d-dram](https://mimirwiki.com/wiki/vertical-3d-dram)

# Vertical 3D DRAM

> At the 72nd IEEE International Electron Devices Meeting (IEDM 2026) in San Francisco, Samsung Electronics scheduled a December 15, 2026 Session 11 presentation unveiling a 16-layer vertically stacked 3D DRAM prototype. In the same next-generation DRAM session, SK hynix presented a separate capacitor-less 4F2 DRAM prototype, highlighting competing architectural paths to overcome planar DRAM scaling limits for AI memory.

Vertical 3D DRAM is a dynamic random-access memory (DRAM) architecture that stacks memory cells vertically across multiple layers directly on a silicon wafer during front-end fabrication to increase capacity per unit area as sub-10nm planar scaling nears physical limits. It differs from High Bandwidth Memory (HBM), which stacks finished separate DRAM dies during packaging.

**Also known as:** 3D DRAM, Vertically stacked 3D DRAM, 수직 적층 3차원 D램

## Key facts

- **Core Concept:** Stacking DRAM memory cells vertically on wafer [3]
- **Difference vs. HBM:** Wafer-level cell stacking vs. packaging die stacking [3]
- **IEDM 2026 Milestone:** Samsung 16-layer 3D DRAM paper (Dec 15, 2026) (as of 2026-12-15) [1]
- **Competing Approach:** SK hynix capacitor-less 4F2 DRAM (same session) (as of 2026-12-15) [3]
- **Maturity Status:** Research prototype (not mass production) (as of 2026-12-15) [3]

## Basic facts

- **Concept:** Vertical 3D DRAM [3]
- **Domain:** Semiconductor memory architecture [1]
- **Fabrication Stage:** Front-end wafer cell stacking (inside one die) [3]
- **Key Conference:** 72nd IEEE IEDM 2026 (San Francisco, Dec 12-16) [1]
- **Samsung Disclosure:** 16-layer vertically stacked 3D DRAM (Session 11) [1]
- **Contrast with HBM:** HBM stacks separate finished dies at packaging [3]
- **Commercial Status:** R&D / prototype stage (mass-production TBD) [3]

## Vertical 3D DRAM cell stacking versus HBM die stacking

Conventional planar DRAM shrinks transistors and capacitors on a single flat layer, an approach facing physical limits below 10 nanometers as AI workloads intensify memory bottlenecks (with NVIDIA researchers noting in an IEDM 2026 abstract that roughly 91% of power during LLM decode goes to data movement rather than compute).[3][4]

Vertical 3D DRAM addresses density limits by stacking memory cells vertically across multiple tiers inside a single chip during wafer fabrication, rather than shrinking planar features alone.[2][3] This is structurally distinct from High Bandwidth Memory (HBM), which stacks multiple completed DRAM chips on top of one another at the back-end packaging stage; vertical 3D DRAM dies could potentially be combined with HBM stacking later to expand per-package capacity.[3]

## IEDM 2026 Samsung 16-layer 3D DRAM and competing next-gen DRAM paths

In Session 11 of the 72nd IEEE International Electron Devices Meeting (IEDM 2026, December 12 to 16 in San Francisco), Samsung Electronics presented a 16-layer vertically stacked 3D DRAM prototype on December 15, 2026.[1][2][3] On the same program, SK hynix presented a separate next-generation design and delivered an IEDM 2026 plenary keynote emphasizing integrated AI memory platforms.[3][6]

| Architecture (IEDM 2026 Context) | Structural Approach | Reported Status / Distinction | Source |
| --- | --- | --- | --- |
| Samsung Vertical 3D DRAM | Stacks memory cells vertically in 16 layers inside a single die at wafer fabrication | Session 11 research disclosure on Dec 15, 2026 | [1][2][3] |
| SK hynix Capacitor-less 4F2 DRAM | Removes capacitor from 1T1C cell, storing charge in transistor body (~1/3 smaller cell vs. 6F2, 170s retention at 85 C) | Separate Session 11 research prototype | [3] |
| Peripheral-Circuit & Platform Work | Samsung and SK hynix also research peripheral-circuit innovations and integrated AI memory platforms | Complementary R&D alongside cell scaling | [5][6] |

## Distinguishing IEDM research prototypes from commercial DRAM

Semiconductor device papers presented at IEEE IEDM demonstrate experimental cell structures and fabrication feasibility rather than shipping commercial memory products.[1][3][4] Industry coverage noted that while vertical 3D DRAM and capacitor-less 4F2 DRAM signal a structural shift away from pure planar shrinking, commercial adoption depends on manufacturing cost, process complexity, and wafer yields.[3][5]

## Vertical 3D DRAM reporting scope and unverified items

This article reflects the IEEE IEDM 2026 technical program, SK hynix's IEDM plenary keynote release, and December 14 to 15, 2026 Korean semiconductor press reports.[1][2][3][4][5][6]

As of December 15, 2026, manufacturing yields, long-term cell endurance and retention under commercial operating conditions, mass-production timelines, and finished-product bandwidth or power benchmarks for vertical 3D DRAM have not been established.[2][3]

## Frequently asked questions

### How is Vertical 3D DRAM different from High Bandwidth Memory (HBM)?

HBM stacks multiple finished DRAM chips during packaging, whereas Vertical 3D DRAM stacks memory cells vertically in multiple layers inside a single chip during wafer fabrication. [3]

### What did Samsung Electronics present at IEDM 2026 on December 15, 2026?

According to the IEEE IEDM 2026 technical program and Korean press coverage, Samsung Electronics unveiled a 16-layer vertically stacked 3D DRAM research prototype in Session 11. [1][2][3]

### How does SK hynix's IEDM 2026 DRAM paper differ from Samsung's 3D DRAM?

Rather than vertical 16-layer cell stacking, SK hynix presented a separate capacitor-less 4F2 DRAM prototype that removes the traditional capacitor and stores data in the transistor body to reduce cell area by roughly one-third versus 6F2. [3]

### Is 16-layer Vertical 3D DRAM ready for commercial mass production?

No. The IEDM 2026 disclosure is a research prototype; manufacturing yield, long-term durability, mass-production timing, and commercial product performance remain unconfirmed. [2][3]

## Quotable sentences

- Vertical 3D DRAM stacks memory cells vertically across multiple layers inside a single chip during wafer fabrication, distinct from HBM's packaging-level stacking of separate dies. [2][3]
- On December 15, 2026 at IEEE IEDM 2026 (Session 11), Samsung Electronics presented a 16-layer vertically stacked 3D DRAM research prototype. [1][2][3]
- In the same IEDM 2026 session, SK hynix presented a separate capacitor-less 4F2 DRAM prototype achieving 170-second data retention at 85 C with roughly one-third smaller cell area than 6F2. [3]
- Both Samsung's 16-layer 3D DRAM and SK hynix's capacitor-less 4F2 DRAM are research prototypes whose mass-production yields and schedules are not yet confirmed. [2][3]

## Timeline

- 2026-12-12: The 72nd IEEE International Electron Devices Meeting (IEDM 2026) opens in San Francisco, running through December 16 with roughly 280 papers. [1][3][4]
- 2026-12-15: Samsung Electronics presents its 16-layer vertically stacked 3D DRAM prototype in IEDM 2026 Session 11 alongside SK hynix's capacitor-less 4F2 DRAM paper. [1][2][3]

## Sources

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. published 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (checked 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. published 2026-12-15. https://www.mk.co.kr/news/business/12234871 (checked 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. published 2026-12-14. https://www.etnews.com/20261214000360 (checked 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. published 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (checked 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. published 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (checked 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (checked 2026-12-15; tier 3: official site)

## Cite this page

Mimirwiki. "Vertical 3D DRAM." Version ee1641d7, 2026-12-15. https://mimirwiki.com/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/wiki/vertical-3d-dram](https://mimirwiki.com/wiki/vertical-3d-dram)
