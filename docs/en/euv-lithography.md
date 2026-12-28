---
title: "Extreme ultraviolet lithography (EUV)"
subtitle: "Chip-printing process that uses 13.5 nm light"
canonical_url: https://mimirwiki.com/wiki/euv-lithography
language: en
page_class: concept
revision_sha256: 1e14547b22a36031375806c2d7c2eee35c75edcdf2ec9390fdb9d3eae0c7925a
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/euv-lithography.md
  txt: https://mimirwiki.com/wiki/euv-lithography.txt
  json: https://mimirwiki.com/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/wiki/euv-lithography.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/euv-lithography
  ja: https://mimirwiki.com/ja/wiki/euv-lithography
  zh: https://mimirwiki.com/zh/wiki/euv-lithography
  es: https://mimirwiki.com/es/wiki/euv-lithography
  de: https://mimirwiki.com/de/wiki/euv-lithography
  fr: https://mimirwiki.com/fr/wiki/euv-lithography
  pt: https://mimirwiki.com/pt/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  it: https://mimirwiki.com/it/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/wiki/euv-lithography](https://mimirwiki.com/wiki/euv-lithography)

# Extreme ultraviolet lithography (EUV)

> Extreme ultraviolet lithography (EUV) prints the most complex layers of advanced chips with 13.5 nm light. Only ASML makes the machines, which cost about $180 million each, or about $380 million for the newer High-NA type, according to Tom's Hardware. They have never been sold to China. Research group Epoch AI estimates that making Nvidia's AI chips took 5.8-8.9% of the world's EUV capacity in 2026.

Extreme ultraviolet lithography (EUV) is a chipmaking process that prints circuit patterns on silicon wafers with light of a very short wavelength, 13.5 nanometers. Chipmakers use it for the finest lines in advanced AI and smartphone chips. Because even air absorbs this light, the machines work in a vacuum and use mirrors instead of lenses. The Dutch company ASML is the only maker of EUV machines.

**Also known as:** EUV, EUVL, EUV lithography, High-NA EUV

## Key facts

- **Wavelength:** 13.5 nm, more than 14 times shorter than the 193 nm light of older machines [2]
- **Maker:** ASML only; 48 EUV systems shipped in 2025 [7]
- **Price (Tom's Hardware):** About $180 million (NXE:3800E); about $380 million (EXE:5200B, High-NA) (as of 2026-05-01) [7]
- **Resolution:** 13 nm (standard EUV); 8 nm (High-NA EUV) [3]
- **Share used for Nvidia's AI chips (Epoch AI estimate):** 5.8-8.9% of world EUV capacity in 2026 (as of 2026-12-22) [1]

## Basic facts

- **Wavelength:** 13.5 nm [2]
- **Light source:** Tin-droplet laser plasma (50,000 times per second) [2]
- **Optics:** Vacuum path, multilayer mirrors, reflective reticle [3]
- **Standard EUV (NXE):** 0.33 NA, 13 nm resolution [3]
- **High-NA EUV (EXE):** 0.55 NA, 8 nm resolution [3]
- **Maker:** ASML (the only one) [1]
- **2025 shipments:** 48 EUV machines (Tom's Hardware) [7]
- **Reported prices:** About $180 million (NXE:3800E); about $380 million (EXE:5200B) (as of 2026-05-01) [7]

## How extreme ultraviolet lithography creates light and prints circuits

To generate 13.5 nm light, commercial EUV lithography fires molten tin droplets about 25 micrometers wide at 70 meters per second, according to [ASML](https://mimirwiki.com/wiki/asml).[2] A first, weaker laser pulse flattens each droplet, and a second, stronger pulse vaporizes it into plasma that emits extreme ultraviolet light; this happens 50,000 times per second.[2]

Because air absorbs 13.5 nm light, the entire light path sits inside a vacuum.[3] Instead of glass lenses, EUV systems bounce light off multilayer mirrors to shrink the circuit pattern from a reflective reticle (the master pattern mask) down by four times onto the silicon wafer.[3] Chipmakers do not print every layer with EUV: only the most complex layers use EUV, while simpler layers still use older deep ultraviolet (DUV) tools.[3]

## Comparing DUV, EUV, and High-NA EUV

A shorter wavelength allows finer lines. Older deep ultraviolet (DUV) machines with an argon-fluoride laser use 193 nm light, and EUV light is more than 14 times shorter.[2] Numerical aperture (NA) describes how much light the optics can gather, and a higher NA also allows finer lines.[3][6]

| Method | Wavelength | NA | Smallest feature | Example machine |
| --- | --- | --- | --- | --- |
| DUV (argon fluoride) | 193 nm [2] | 1.35 (immersion NXT:2100i) [7] | 38 nm (ASML) [2] | TWINSCAN NXT:2100i [7] |
| EUV (low-NA) | 13.5 nm [2] | 0.33 [3] | 13 nm [3] | NXE:3800E [7] |
| High-NA EUV | 13.5 nm [2] | 0.55 [3] | 8 nm [3] | EXE:5200B [7] |

High-NA EUV brings new difficulties, according to *Semiconductor Engineering*. The image stays sharp over a smaller range of heights, and the area printed in one shot is smaller in one direction, so large designs may have to be stitched together from two shots.[6]

## History of EUV lithography from lab to factory

According to ASML's historical account, Japanese researcher Hiroo Kinoshita projected the first EUV images in the mid-1980s and presented the result at a conference in 1986.[4] ASML began developing EUV systems in 1997 and shipped its first prototype machines to Belgium's imec research center and the State University of New York at Albany in 2006.[4]

In 2010, ASML shipped its first pre-production tool, the `NXE:3100`, to a Samsung research lab. It took nine more years before customers released products made with EUV.[4] ASML says it invested more than 6 billion euros over 17 years to bring EUV to manufacturing.[3]

## EUV machine maker, pricing, users, and China export rules

ASML of the Netherlands is the only company that makes EUV machines.[1][7] According to *Tom's Hardware* (May 1, 2026), ASML shipped 48 EUV systems in 2025, priced at roughly $180 million for an `NXE:3800E` and roughly $380 million for a High-NA `EXE:5200B`.[7] TrendForce reported on July 17, 2025 that ASML confirmed its first `EXE:5200` High-NA shipment, reportedly tied to Intel's `14A` preparations.[9]

- **Intel:** Plans to use High-NA EUV on its `14A` process, targeting risk production in 2027 (*Tom's Hardware*).[7]
- **SK hynix:** Installed a commercial High-NA system at its M16 fab in Icheon, South Korea in September 2025 (*Tom's Hardware*).[7]
- **[Samsung Electronics](https://mimirwiki.com/wiki/samsung-foundry):** Received its first `EXE:5200B` in October 2025 (*Tom's Hardware*).[7]
- **TSMC:** Stated it will not use High-NA EUV for its `A16` or `A14` nodes (*Tom's Hardware*).[7]
- **imec:** Announced the arrival of an ASML `EXE:5200` High-NA system on March 18, 2026.[5]

EUV machines have never been sold to China. Sales have been blocked since 2019 under U.S. pressure, although Chinese customers had placed orders, *Tom's Hardware* reported.[7] The U.S. [Export Controls Modernization Act](https://mimirwiki.com/wiki/export-controls-modernization-act), which Congress passed in December 2026, could also affect less advanced machines and maintenance if it becomes law, according to BBC News.[8]

## Estimated EUV capacity used by Nvidia AI chips

On December 22, 2026, research group Epoch AI published a model-based estimate of how much global EUV wafer-printing capacity is used to make [Nvidia](https://mimirwiki.com/wiki/nvidia) AI chips.[1] One exposure means one silicon wafer passing through an EUV machine once to print one circuit layer.[1]

| Year | Share of world EUV capacity (estimated range) | Exposures (estimate) |
| --- | --- | --- |
| 2023 | 0.6-1.2% [1] | 0.73 million [1] |
| 2025 | 4.1-6.6% [1] | 7.4 million [1] |
| 2026 | 5.8-8.9% [1] | 12.6 million [1] |

About 60% of the growth came from the [high-bandwidth memory (HBM)](https://mimirwiki.com/wiki/hbm4e) attached to the chips, according to Epoch AI.[1] In 2026, exposures for Nvidia's chips grew an estimated 72%, while the world's EUV capacity grew 24-25%.[1] The estimates assume that chips are printed two quarters before they are sold, so figures from the second quarter of 2026 onward rest partly on sales forecasts.[1] Nvidia and its suppliers publish few of the numbers behind them.[1]

## Frequently asked questions

### What is extreme ultraviolet lithography (EUV)?

Extreme ultraviolet lithography (EUV) is a chipmaking process that prints circuits on silicon wafers with light of 13.5 nanometers. Chipmakers use it for the most complex layers of advanced chips and use older deep ultraviolet (DUV) machines for the rest. [2][3]

### Who makes EUV lithography machines?

ASML of the Netherlands is the only company that makes EUV machines. It shipped 48 of them in 2025, according to Tom's Hardware. [1][7]

### How much does an EUV machine cost?

An EUV machine costs about $180 million (ASML's NXE:3800E), and the newer High-NA model EXE:5200B costs about $380 million, according to Tom's Hardware in May 2026. [7]

### How is High-NA EUV different from standard EUV?

High-NA EUV uses the same 13.5 nm light but gathers more of it: the numerical aperture (NA) rises from 0.33 to 0.55. That lets it print features of 8 nm, compared with 13 nm for standard EUV. In exchange, the area printed in one shot is smaller in one direction. [3][6]

### Can China buy EUV lithography machines?

No. EUV machines have never been sold to China, and sales have been blocked since 2019 under U.S. pressure, according to Tom's Hardware. The U.S. Export Controls Modernization Act, passed by Congress in December 2026, could also affect less advanced machines and maintenance if it becomes law. [7][8]

### How much of the world's EUV capacity do Nvidia AI chips use?

Making Nvidia's AI chips took an estimated 5.8-8.9% of the world's EUV capacity in 2026, up from 0.6-1.2% in 2023, according to Epoch AI. About 60% of the growth came from the high-bandwidth memory attached to the chips. [1]

## Quotable sentences

- Extreme ultraviolet lithography (EUV) prints chip circuits using 13.5 nm light, more than 14 times shorter than the 193 nm wavelength of argon-fluoride DUV. [2]
- According to ASML, EUV light is generated 50,000 times per second by hitting molten tin droplets (about 25 micrometers wide, traveling 70 m/s) with two laser pulses inside a vacuum. [2][3]
- ASML builds two EUV tiers: 0.33 NA NXE systems (13 nm resolution) and 0.55 NA High-NA EXE systems (8 nm resolution). [3]
- ASML started its EUV program in 1997, shipped its first prototypes in 2006, and shipped the pre-production machine NXE:3100 to Samsung in 2010. [4]
- ASML is the only maker of EUV machines; it shipped 48 in 2025, and they cost about $180 million (NXE:3800E) or $380 million (High-NA EXE:5200B), according to Tom's Hardware. [1][7]
- Intel plans to use High-NA EUV for its 14A process, SK hynix and Samsung Electronics received High-NA machines in 2025, and TSMC has said it will not use High-NA for its A16 and A14 processes. [7]
- Epoch AI estimates that making Nvidia's AI chips took 5.8-8.9% of the world's EUV capacity in 2026, compared with 0.6-1.2% in 2023. [1]
- EUV machines have never been sold to China; sales have been blocked since 2019 under U.S. pressure, according to Tom's Hardware. [7]

## Timeline

- 1986: Hiroo Kinoshita presents the first projected EUV images at a conference. [4]
- 1997: ASML begins commercial EUV lithography development. [4]
- 2006: ASML ships its first EUV prototype machines to imec in Belgium and the State University of New York at Albany. [4]
- 2010: ASML ships its first pre-production EUV tool, NXE:3100, to a Samsung research lab. [4]
- 2025-07-17: TrendForce reports ASML confirmed its first High-NA EUV EXE:5200 shipment, reportedly tied to Intel's 14A preparations. [9]
- 2025-09: SK hynix installs a commercial High-NA EUV system at its M16 fab in Icheon (Tom's Hardware). [7]
- 2025-10: Samsung Electronics receives its first EXE:5200B High-NA EUV system (Tom's Hardware). [7]
- 2026-03-18: imec announces the arrival of an ASML EXE:5200 High-NA EUV system. [5]
- 2026-12-22: Epoch AI estimates that making Nvidia's AI chips took 5.8-8.9% of the world's EUV capacity in 2026. [1]

## Sources

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. published 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (checked 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (checked 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (checked 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. published 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (checked 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. published 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (checked 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (checked 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. published 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (checked 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. published 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (checked 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. published 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (checked 2026-12-28; tier 2: academic or news)

## Cite this page

Mimirwiki. "Extreme ultraviolet lithography (EUV)." Version 1e14547b, 2026-12-28. https://mimirwiki.com/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/wiki/euv-lithography](https://mimirwiki.com/wiki/euv-lithography)
