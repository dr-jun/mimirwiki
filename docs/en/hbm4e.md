---
title: "HBM4E"
subtitle: "Seventh-generation high-bandwidth memory for AI processors"
canonical_url: https://mimirwiki.com/wiki/hbm4e
language: en
page_class: concept
revision_sha256: 0c5126b63bb4532d85df159f746b435f4be76daa60fcb6c539f52c1f7c8a42bf
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/wiki/hbm4e.md
  txt: https://mimirwiki.com/wiki/hbm4e.txt
  json: https://mimirwiki.com/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/wiki/hbm4e.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/hbm4e
  ja: https://mimirwiki.com/ja/wiki/hbm4e
  zh: https://mimirwiki.com/zh/wiki/hbm4e
  es: https://mimirwiki.com/es/wiki/hbm4e
  de: https://mimirwiki.com/de/wiki/hbm4e
  fr: https://mimirwiki.com/fr/wiki/hbm4e
  pt: https://mimirwiki.com/pt/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  it: https://mimirwiki.com/it/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/wiki/hbm4e](https://mimirwiki.com/wiki/hbm4e)

# HBM4E

> HBM4E is seventh-generation high-bandwidth memory for AI processors. Memory technology company Rambus lists it at 16 Gbps per pin and about 4.1 TB/s per stack, twice the HBM4 standard rate. Samsung Electronics shipped the first samples on May 29, 2026. SK hynix announced on December 27, 2026 that it had started mass production of an 8-high, 32 GB version.

HBM4E is the seventh generation of high-bandwidth memory (HBM), a type of memory that stacks DRAM chips on top of each other and sits right next to an AI processor. It feeds data to the processor faster than the previous generation, HBM4. At the bottom of each stack is a base die, a chip that controls the traffic between the memory and the processor. SK hynix, Samsung Electronics, and Micron are developing or making HBM4E for AI processors expected from 2027.

**Also known as:** High Bandwidth Memory 4E, 7th-generation HBM

## Key facts

- **Speed (Rambus comparison):** 16 Gbps per pin; 4,096 GB/s per stack [7]
- **First samples:** Samsung Electronics, 12-high 48 GB, May 29, 2026 (as of 2026-05-29) [5]
- **SK hynix samples:** 12-high 48 GB, June 18, 2026 (as of 2026-06-18) [2]
- **SK hynix mass production:** 8-high 32 GB, announced December 27, 2026 (as of 2026-12-27) [1]
- **Prior generation standard:** HBM4, JEDEC standard JESD270-4A (December 2025) [6]

## Basic facts

- **Generation:** 7th-generation HBM (follows HBM4) [11]
- **Memory type:** DRAM chips stacked on a base die [1]
- **Interface width:** 2,048 bits, the same as HBM4 [7]
- **Speed (Rambus comparison):** 16 Gbps per pin; 4,096 GB/s per stack [7]
- **Capacities announced:** 8-high 32 GB, 12-high 48 GB, 16-high 64 GB (planned) [5]
- **Standard of the previous generation:** JEDEC JESD270-4A, version 1.1 (December 2025) [6]
- **Major makers:** SK hynix, Samsung Electronics, Micron [9]
- **Latest milestone:** SK hynix starts mass production of the 8-high 32 GB version (2026-12-27) (as of 2026-12-27) [1]

## How HBM4E works and why AI chips use it

HBM4E, like earlier high-bandwidth memory, stacks DRAM chips on top of each other and places the stack right next to the processor.[6][7] The two are linked by a very wide path of 2,048 data lines, so a large amount of data can move at once.[7] AI processors need this because memory bandwidth has become a major bottleneck for AI work.[7]

The base die at the bottom of the stack controls the movement of data between the stacked DRAM chips and the outside system.[1] The gaps between the chips are filled to protect the circuits. SK hynix calls its method Advanced MR-MUF: a liquid protective material is injected between the chips and hardened.[1]

## How HBM4E compares with HBM3E and HBM4

HBM4 doubled the interface width of HBM3E, and HBM4E doubles the HBM4 standard speed per pin, according to Rambus, a company that sells memory controller designs.[7] The HBM4 standard published by the industry body JEDEC is JESD270-4A (version 1.1, December 2025).[6]

| Generation | Speed per pin | Interface width | Bandwidth per stack |
| --- | --- | --- | --- |
| HBM3E | 9.6 Gbps [7] | 1,024 bits [7] | 1,229 GB/s [7] |
| HBM4 | 8.0 Gbps [7] | 2,048 bits [7] | 2,048 GB/s [7] |
| HBM4E | 16.0 Gbps [7] | 2,048 bits [7] | 4,096 GB/s [7] |

Gbps means gigabits per second. Actual products differ from these reference speeds. Samsung Electronics, for example, reported 11.7 Gbps for its HBM4 in tests.[5]

## HBM4E development across SK hynix, Samsung Electronics, and Micron

SK hynix, Samsung Electronics, and Micron have announced HBM4E products or plans as of December 2026.[1][5][9]

| Company | Layers and capacity | Speed, according to the company | Base die | Status |
| --- | --- | --- | --- | --- |
| [SK hynix](https://mimirwiki.com/wiki/sk-hynix) | 8-high 32 GB and 12-high 48 GB [1] | More than 16 Gbps per pin (8-high) [1] | 12 nm process [1] | 12-high samples in June 2026; 8-high in mass production, announced December 27, 2026 [1][2] |
| [Samsung Electronics](https://mimirwiki.com/wiki/samsung-foundry) | 12-high 48 GB; 8-high 32 GB and 16-high 64 GB planned [5] | 14 Gbps per pin, up to 16 Gbps; up to 3.6 TB/s per stack [5] | 4 nm process, made by Samsung Foundry [5] | 12-high samples in May 2026; mass production planned for the first half of 2027, possibly March, SamMobile reported [5][8] |
| [Micron Technology](https://mimirwiki.com/wiki/micron-technology) | Not announced | Not announced | Custom versions to be made by TSMC [10] | Mass production planned for 2027 [9] |

Both SK hynix and Samsung make the DRAM chips with the sixth-generation 10 nm-class process, known as 1c.[1][5] Samsung says its 12-high HBM4E is 16% more energy-efficient than HBM4 and has more than 14% better thermal resistance.[5]

## SK hynix 8-high HBM4E mass production announcement

SK hynix announced on December 27, 2026 that it had finished developing HBM4E and started mass production of the 8-high version. Each stack holds eight 32-gigabit DRAM chips, for a total of 32 GB.[1] Yonhap News Agency reported that no other company had mass-produced 8-high HBM4E before.[11] According to SK hynix, the product runs at more than 16 Gbps per pin and is over 20% more power-efficient than HBM4. The figure compares the two memory products with each other.[1]

SK hynix had shipped samples of a 12-high, 48 GB version in June 2026.[2] It chose the 8-high version for mass production first because customers want more HBM stacks as they build more AI accelerators, and their demand has shifted to 8-high, 32 GB stacks, the company said.[1] *The Hankyoreh* reported that the first output is mostly for customers to test.[3] Large-scale supply will follow the launch schedules of customers' products, according to SK hynix.[1]

## Planned AI accelerators and supply outlook for HBM4E

HBM4E is meant for AI accelerators, the processors that train and run AI models. *The Korea Times* reported in June 2026 that [Nvidia](https://mimirwiki.com/wiki/nvidia)'s Vera Rubin Ultra, expected in 2027, is likely to use 12 HBM4E stacks per GPU, compared with eight HBM4 stacks in Vera Rubin.[4]

The spread of HBM also affects chipmaking equipment. Research group Epoch AI estimated in December 2026 that HBM accounted for about 60% of the growth from 2023 to 2026 in the use of [extreme ultraviolet (EUV) lithography](https://mimirwiki.com/wiki/euv-lithography) for Nvidia's AI chips.[12]

## Frequently asked questions

### What is HBM4E?

HBM4E is the seventh generation of high-bandwidth memory. It stacks DRAM chips on top of each other and sits next to an AI processor, so that data reaches the processor faster than with the previous generation, HBM4. [1][7][11]

### How is HBM4E different from HBM4?

HBM4E sends data faster over the same 2,048-bit interface as HBM4. In a comparison by Rambus, HBM4E runs at 16 Gbps per pin and 4,096 GB/s per stack, twice the HBM4 standard speed of 8 Gbps and 2,048 GB/s. Actual products vary: Samsung's HBM4 reached 11.7 Gbps in tests. [5][7]

### How fast is HBM4E?

HBM4E is rated at 16 Gbps per pin, or 4,096 GB/s per stack, in a comparison by Rambus. SK hynix says its 8-high product runs at more than 16 Gbps per pin. Samsung Electronics says its 12-high samples run at 14 Gbps and can reach 16 Gbps. [1][5][7]

### When did SK hynix begin HBM4E mass production?

SK hynix announced the start of HBM4E mass production on December 27, 2026, with the 8-high, 32 GB version. Yonhap News Agency reported that it was the first 8-high HBM4E in mass production. Large-scale supply will follow the launch schedules of customers' products. [1][11]

### Why did SK hynix mass-produce 8-high HBM4E before 12-high?

SK hynix said customer demand has shifted to the 8-high, 32 GB version because building more AI accelerators takes more HBM stacks. It had shipped 12-high, 48 GB samples in June 2026. The Hankyoreh reported that the first 8-high output is mostly for customers to test. [1][2][3]

### When will Samsung Electronics and Micron mass-produce HBM4E?

Samsung Electronics planned mass production for the first half of 2027, and SamMobile reported on December 14, 2026, citing a South Korean newspaper, that the date had moved up to March 2027. Micron plans to mass-produce HBM4E in 2027, according to TrendForce. [8][9]

## Quotable sentences

- HBM4E is the seventh generation of high-bandwidth memory, which stacks DRAM chips on a base die next to an AI processor. [1][11]
- In a comparison by Rambus, HBM4E runs at 16 Gbps per pin over a 2,048-bit interface, for 4,096 GB/s per stack, twice the HBM4 standard rate. [7]
- JEDEC published the prior-generation HBM4 standard JESD270-4A (version 1.1) in December 2025. [6]
- SK hynix announced on December 27, 2026 that it had started mass production of 8-high, 32 GB HBM4E, which Yonhap News Agency reported as an industry first. [1][11]
- According to SK hynix, its 8-high HBM4E runs at more than 16 Gbps per pin and is over 20% more power-efficient than HBM4. [1]
- Samsung Electronics began shipping 12-high, 48 GB HBM4E samples on May 29, 2026 and gives their speed as 14 Gbps per pin, with up to 16 Gbps possible. [5]
- Micron plans to mass-produce HBM4E in 2027, and TSMC is to make its custom base dies. [9][10]
- The Korea Times reported in June 2026 that Nvidia's Vera Rubin Ultra, expected in 2027, is likely to use 12 HBM4E stacks per GPU. [4]

## Timeline

- 2024-12-20: Tom's Hardware reports that TSMC will make custom HBM4E base dies for Micron. [10]
- 2025-12-01: JEDEC publishes the HBM4 standard JESD270-4A (version 1.1, dated Dec 2025). [6]
- 2026-05-29: Samsung Electronics ships 12-high, 48 GB HBM4E samples to customers. [5]
- 2026-06-18: SK hynix ships 12-high, 48 GB HBM4E samples to customers. [2]
- 2026-12-14: SamMobile reports that Samsung Electronics has moved its HBM4E mass production up to March 2027. [8]
- 2026-12-27: SK hynix announces the start of mass production of 8-high, 32 GB HBM4E. [1][11]

## Sources

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. published 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (checked 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. published 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (checked 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. published 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (checked 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. published 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (checked 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. published 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (checked 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. published 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (checked 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. published 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (checked 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. published 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (checked 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. published 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (checked 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. published 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (checked 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. published 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (checked 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. published 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (checked 2026-12-28; tier 2: academic or news)

## Cite this page

Mimirwiki. "HBM4E." Version 0c5126b6, 2026-12-28. https://mimirwiki.com/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/wiki/hbm4e](https://mimirwiki.com/wiki/hbm4e)
