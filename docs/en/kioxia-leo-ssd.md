---
title: "Kioxia self-recovering SSD (space project)"
subtitle: "JAXA-funded research into firmware and heat that would let commercial SSDs work in low-Earth orbit"
canonical_url: https://mimirwiki.com/wiki/kioxia-leo-ssd
language: en
page_class: entity
revision_sha256: 95f5f3e2b9924e405020bbdfcb7e119d8139bee108720544ed8f795d5f6bc4af
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
alternates:
  md: https://mimirwiki.com/wiki/kioxia-leo-ssd.md
  txt: https://mimirwiki.com/wiki/kioxia-leo-ssd.txt
  json: https://mimirwiki.com/wiki/kioxia-leo-ssd.json
  jsonld: https://mimirwiki.com/wiki/kioxia-leo-ssd.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/kioxia-leo-ssd
  ja: https://mimirwiki.com/ja/wiki/kioxia-leo-ssd
  zh: https://mimirwiki.com/zh/wiki/kioxia-leo-ssd
  es: https://mimirwiki.com/es/wiki/kioxia-leo-ssd
  de: https://mimirwiki.com/de/wiki/kioxia-leo-ssd
  fr: https://mimirwiki.com/fr/wiki/kioxia-leo-ssd
  pt: https://mimirwiki.com/pt/wiki/kioxia-leo-ssd
  ru: https://mimirwiki.com/ru/wiki/kioxia-leo-ssd
  it: https://mimirwiki.com/it/wiki/kioxia-leo-ssd
  hi: https://mimirwiki.com/hi/wiki/kioxia-leo-ssd
  ar: https://mimirwiki.com/ar/wiki/kioxia-leo-ssd
---

> Canonical page: [https://mimirwiki.com/wiki/kioxia-leo-ssd](https://mimirwiki.com/wiki/kioxia-leo-ssd)

# Kioxia self-recovering SSD (space project)

> The Kioxia self-recovering SSD is a research project, backed by JAXA's Space Strategy Fund, to make ordinary commercial SSDs usable in low-Earth orbit. Kioxia is developing firmware for three problems: data errors caused by cosmic rays, repeated swings between hot and cold, and wear from repeated writing. For the last one it plans to use hot periods, shown as 85 to 150°C in its diagram, to restore worn flash memory. Laboratory tests on the ground have shown the effect. As of 2026-12-27 no test in orbit had been reported and no product was on sale.

The Kioxia self-recovering SSD is a research project in which the Japanese memory maker Kioxia is developing firmware that would let ordinary commercial solid-state drives (SSDs) work in low-Earth orbit and use periods of heat to restore worn flash memory. Its official title is 'Research and Development of a Self-Recovering SSD Using Thermal Effects to Address Cosmic Rays and Temperature Fluctuations'. The Japan Aerospace Exploration Agency (JAXA) selected it for the Space Strategy Fund in March 2026, and Kioxia announced on 2026-12-21 that funding had been awarded and work had begun. No product was on sale as of 2026-12-27, and Kioxia had not published the grant amount, an end date or a date for a test in orbit.

**Also known as:** Kioxia self-recovering SSD, Kioxia self-healing SSD, 自己再生SSD

## Key facts

- **Status:** Research project, no product on sale (as of 2026-12-27) [1]
- **Selected by JAXA:** 2026-03-13 (Space Strategy Fund, SX-ARK call) [3]
- **Funding award and start of work announced:** 2026-12-21 [1]
- **Recovery temperature in Kioxia's diagram:** 85 to 150°C [1]
- **Partner companies:** Axelspace and Space BD [1]

## Basic facts

- **Official title:** Research and Development of a Self-Recovering SSD Using Thermal Effects to Address Cosmic Rays and Temperature Fluctuations [1]
- **Japanese title:** 宇宙線および温度変化対策・熱を利用した自己再生SSDの研究開発 [2]
- **Lead organization:** Kioxia Corporation [1]
- **Project leader:** Tatsuro Hitomi (人見 達郎) [2]
- **Funding program:** JAXA Space Strategy Fund, phase 2, SX-ARK ('Thermal and Devices') [2]
- **Selection published:** 2026-03-13 [3]
- **Projects selected in the call:** 31, of which 13 in Thermal and Devices [2]
- **Funding award announced:** 2026-12-21 [1]
- **Funding limit per project (call rules):** 200 million yen, or 500 million yen in exceptional cases [4]
- **Partner companies:** Axelspace Corporation, Space BD Inc. [1]
- **Products on sale:** None (as of 2026-12-27) [1]

## How heat restores worn flash memory in the Kioxia project

Flash memory wears out because every write and erase moves electric charge in and out of a memory cell at high voltage.[13] Repeated cycles create defects in the thin insulating layer around the cell, so it holds data less reliably.[7] Heating the memory, a treatment called **recovery annealing**, reverses much of that damage. A 2024 paper by Kioxia researchers found that it works best when the cells are held near a neutral voltage level, at which the defects carry no charge.[7]

The text of Kioxia's announcement of 2026-12-21 gives no temperatures, but its diagram shows the temperature in orbit falling to about -150°C and a recovery-annealing band of **85 to 150°C** that repeats at regular intervals.[1] Kioxia first studied the treatment as a way to reuse worn-out SSDs on the ground and to cut the carbon dioxide emitted in making new ones.[8] In space, the reason is that parts are hard to replace.[2]

Tom's Hardware raised two open questions on 2026-12-23. Recovery in the laboratory took hours, while a satellite in low-Earth orbit circles the planet about every 90 minutes, so a warm spell could be shorter than the treatment needs. Stored data also leaks faster at high temperatures, so the firmware would probably have to protect it.[9]

## JAXA funding and the three firmware goals of the Kioxia project

Kioxia announced on 2026-12-21 that it had been awarded funding under the Space Strategy Fund, which JAXA runs, and had started work.[1] JAXA had published the selection on 2026-03-13, in the second phase of the fund, under a call named SX-ARK.[3] The call selected 31 projects: 13 in the 'Thermal and Devices' domain, which includes Kioxia's, and 18 in 'Motion and Control'. Tatsuro Hitomi of Kioxia leads the project.[2]

The call rules limit funding to 200 million yen per project, or 500 million yen in exceptional cases, and let it cover the full cost even for large companies.[4] JAXA reviews each project about two years after support begins. It can then extend the project by one year in principle, or by up to two years if a test in orbit is planned.[4] Kioxia has not published its own grant amount, an end date or a date for a test in orbit.[1]

The project aims to use commercial SSDs in Earth observation satellites, orbiting data centers and the platforms that follow the International Space Station, without developing new hardware for space.[1][12] JAXA's summary says commercial SSDs are not yet common in space because their resistance to cosmic rays and temperature changes has not been evaluated enough.[2] The firmware work covers three problems.

| Problem | Why it matters in low-Earth orbit | Kioxia's earlier work |
| --- | --- | --- |
| Errors from cosmic rays | Cosmic rays can corrupt data or make a drive fail[2][9] | A basic technique to revive a drive after such a failure, which the project will turn into a proof of concept[2] |
| Repeated temperature swings | Hot and cold periods alternate in orbit[1] | Tests of NAND flash memory from -200°C to +200°C, with the aim of doing without heaters and cooling equipment[2] |
| Wear from repeated writing | Parts are hard to replace in space[2] | Recovery from aging observed at 85°C and above[2] |

Two Japanese space companies advise on uses, specifications and ground testing: Axelspace, a small-satellite company founded in 2008, and Space BD, founded in 2017.[1][5][6]

## Earlier tests of heat recovery by Kioxia

Kioxia researchers tested heat recovery on the ground before the space project, first on memory chips and later on complete SSDs.[7][8][13]

| Date | Temperature and time | Reported result |
| --- | --- | --- |
| June 2023 (VLSI Symposium) | 200°C, 3 hours | Flash memory storing 7 bits per cell, operated at very low temperature, recovered fully, and the treatment could be repeated[13] |
| May 2024 (IEEE International Memory Workshop) | 200°C for 3 hours, or 150°C for 7 hours | Wear from 10,000 write and erase cycles was reversed, and the treatment still worked after at least 5 rounds of 10,000 cycles and heating[7] |
| July 2024 (Kioxia article) | About 150°C | Recovery was confirmed for a complete SSD, including its controller[8] |
| August 2025 (as reported by Tom's Hardware) | 150°C, 8 hours | 100 complete SSDs went through 16 rounds without failures or a significant slowdown[9] |

All four are laboratory results on the ground.[7][8][9][13]

## Kioxia SSDs already used in space, and SSDs built for space

Kioxia's commercial SSDs have already flown. On 2024-01-31 the company said its drives were on their way to the International Space Station in an updated HPE Spaceborne Computer-2: eight 1,024 GB NVMe SSDs, four 960 GB SAS SSDs and four 30.72 TB SAS SSDs, more than 130 TB in total.[10] Tom's Hardware notes that none of the 16 drives had been modified for space.[9]

Other companies are building drives for space. Taiwan's Phison announced a product line called **Pascari Space** in November 2026 and said 488 TB of it would fly on an orbital data center node expected to launch in the first half of 2027.[11] The two efforts are at different stages: Kioxia has begun research on firmware for commercial SSDs, while Phison has announced products made for space.[1][11]

## Frequently asked questions

### What is the Kioxia self-recovering SSD?

It is a research project to make ordinary commercial SSDs usable in low-Earth orbit. Kioxia is developing firmware that deals with cosmic-ray errors and temperature swings and uses periods of heat to restore worn flash memory. JAXA's Space Strategy Fund supports the project. [1][2]

### Why does heat help an SSD recover?

Heat reverses much of the damage that builds up in flash memory when data is written and erased many times. In a 2024 paper, Kioxia researchers reported that 3 hours at 200°C or 7 hours at 150°C reversed the wear from 10,000 write and erase cycles. [7]

### Can I buy a Kioxia self-recovering SSD?

No. As of 2026-12-27 it is a research project, and Kioxia has not announced a product, a price or a release date. [1]

### Who funds the project, and when was it selected?

JAXA funds it through the Space Strategy Fund. The selection was published on 2026-03-13, and Kioxia announced on 2026-12-21 that funding had been awarded and work had begun. The amount has not been published. [1][3]

### Has self-recovery been shown to work in space?

No result from space had been published as of 2026-12-27. The published results come from laboratory tests on the ground, and Tom's Hardware notes that warm periods in orbit may be shorter than the hours used in those tests. [7][8][9]

### How is it different from storage made for space?

Kioxia wants to take SSDs that are already sold commercially and adapt them with firmware. Phison's Pascari Space, announced in November 2026, is a product line designed for space from the start. [1][11]

## Quotable sentences

- The Kioxia self-recovering SSD is a research project to make commercial SSDs usable in low-Earth orbit, and no product was on sale as of 2026-12-27. [1]
- JAXA published the selection of Kioxia's self-recovering SSD project on 2026-03-13 under the SX-ARK call of the Space Strategy Fund. [2][3]
- Kioxia announced on 2026-12-21 that it had been awarded funding and had begun work on the self-recovering SSD project. [1]
- JAXA's SX-ARK call limits funding to 200 million yen per project, or 500 million yen in exceptional cases. [4]
- A diagram in Kioxia's announcement of 2026-12-21 shows recovery annealing at 85 to 150°C. [1]
- Kioxia researchers reported in May 2024 that 3 hours at 200°C or 7 hours at 150°C reversed wear from 10,000 write and erase cycles in 3D flash memory. [7]
- Kioxia said in July 2024 that it had confirmed recovery at about 150°C for a complete SSD, including the controller. [8]
- Two Japanese space companies, Axelspace and Space BD, advise Kioxia's self-recovering SSD project. [1]

## Timeline

- 2023-06: Kioxia presents recovery of 3D flash memory after 3 hours at 200°C at the VLSI Symposium. [13]
- 2024-01-31: Sixteen commercial Kioxia SSDs, more than 130 TB in total, launch to the International Space Station in HPE Spaceborne Computer-2. [10][9]
- 2024-05: Kioxia researchers report recovery after 10,000 write and erase cycles at the IEEE International Memory Workshop. [7]
- 2024-07: Kioxia says it has confirmed recovery at about 150°C for a complete SSD. [8]
- 2025-09-12: JAXA opens the SX-ARK call of the Space Strategy Fund. [3]
- 2026-03-13: JAXA publishes the 31 projects selected in the SX-ARK call, including Kioxia's. [3][2]
- 2026-12-21: Kioxia announces the funding award and the start of work, with Axelspace and Space BD as partners. [1][6]

## Sources

1. Kioxia Awarded Funding under Space Strategy Fund Program and Begins Work on "Research and Development of a Self-Recovering SSD Using Thermal Effects to Address Cosmic Rays and Temperature Fluctuations" | KIOXIA - Japan (English). Kioxia Corporation. published 2026-12-21. https://www.kioxia.com/en-jp/about/news/2026/20261221-1.html (checked 2026-12-27; tier 3: official site)
2. 採択結果（ＳＸ中核領域発展研究「ＳＸ－ＡＲＫ」）. JAXA Space Strategy Fund. published 2026-03-13. https://fund.jaxa.jp/content/uploads/kekka2_18.pdf (checked 2026-12-27; tier 2: academic or news)
3. ＳＸ中核領域発展研究「ＳＸ－ＡＲＫ」 | 宇宙戦略基金. JAXA Space Strategy Fund. published 2026-03-13. https://fund.jaxa.jp/techlist/theme2_18/ (checked 2026-12-27; tier 2: academic or news)
4. 宇宙戦略基金事業 公募要領 技術開発テーマ ～ＳＸ中核領域発展研究「ＳＸ－ＡＲＫ」～. JAXA Space Strategy Fund. published 2025-09-12. https://fund.jaxa.jp/content/uploads/koboyoryo_2_18.pdf (checked 2026-12-27; tier 2: academic or news)
5. キオクシアを代表機関とする宇宙戦略基金事業の採択テーマ「宇宙線および温度変化対策・熱を利用した自己再生SSDの研究開発」へ協力機関として参画 | Axelspace. Axelspace Corporation. published 2026-12-24. https://www.axelspace.com/ja/news/spacestrategyfund_kioxia/ (checked 2026-12-27; tier 3: official site)
6. 宇宙戦略基金事業においてキオクシアを代表機関とする宇宙線および温度変化対策・熱を利用した自己再生SSDの研究開発に協力機関として参画 | NEWS | Space BD株式会社. Space BD Inc.. published 2026-12-21. https://www.space-bd.com/ja/news/news20261221-001.html (checked 2026-12-27; tier 3: official site)
7. Overcome the End of Life of 3D Flash Memory by Recovery Annealing, Aiming for Carbon Neutrality in Semiconductor Manufacturing. IEEE Xplore (2024 IEEE IMW). published 2024-05-24. https://ieeexplore.ieee.org/document/10536962/ (checked 2026-12-27; tier 2: academic or news)
8. Contributing to the Solution of Environmental Issues in the Data Society through the Sustainable Reuse of SSDs | KIOXIA - Japan (English). Kioxia Corporation. published 2024-07. https://www.kioxia.com/en-jp/insights/sustainable-ssd-202407.html (checked 2026-12-27; tier 3: official site)
9. Kioxia is teaching off-the-shelf SSDs to self-heal at up to 150°C in orbit - Japan-backed project targets orbiting data centers and cosmic ray resilience | Tom's Hardware. Tom's Hardware. published 2026-12-23. https://www.tomshardware.com/pc-components/ssds/kioxia-is-teaching-off-the-shelf-ssds-to-self-heal-at-up-to-150-c-in-orbit-japan-backed-project-targets-orbiting-data-centers-and-cosmic-ray-resilience (checked 2026-12-27; tier 2: academic or news)
10. Kioxia Joins Hewlett Packard Enterprise Servers on Space Launch Destined for the International Space Station | KIOXIA - Japan (English). Kioxia Corporation. published 2024-01-31. https://www.kioxia.com/en-jp/business/news/2024/20240131-1.html (checked 2026-12-27; tier 3: official site)
11. Phison Launches Purpose-Built Storage Solutions for New Space Economy :: I-Connect007. I-Connect007 (Business Wire). published 2026-11-18. https://iconnect007.com/article/152444/phison-launches-purposebuilt-storage-solutions-for-new-space-economy/152441/milaero (checked 2026-12-27; tier 2: academic or news)
12. Kioxia Explores Self-Recovering SSD Technology for Space .... eeNews Europe. published 2026-12-23. https://www.eenewseurope.com/en/kioxia-self-recovering-ssd-space/ (checked 2026-12-27; tier 2: academic or news)
13. Demonstration of Recovery Annealing on 7-bits per Cell 3D Flash Memory at Cryogenic Operation for Bit Cost Scalability and Sustainability | KIOXIA - Japan (English). Kioxia Corporation. published 2023-07-19. https://www.kioxia.com/en-jp/rd/technology/topics/topics-49.html (checked 2026-12-27; tier 3: official site)

## Cite this page

Mimirwiki. "Kioxia self-recovering SSD (space project)." Version 95f5f3e2, 2026-12-27. https://mimirwiki.com/wiki/kioxia-leo-ssd
---

Canonical page: [https://mimirwiki.com/wiki/kioxia-leo-ssd](https://mimirwiki.com/wiki/kioxia-leo-ssd)
