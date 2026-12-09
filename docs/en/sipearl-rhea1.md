---
title: "SiPearl Rhea1"
subtitle: "European 80-core Arm Neoverse V1 HPC and sovereign datacenter server CPU designed by SiPearl"
canonical_url: https://mimirwiki.com/wiki/sipearl-rhea1
language: en
page_class: entity
revision_sha256: b3b166d6ec596ce1717d99627adcbd2a5e9f13e63b0545d096084aa99a6403ac
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/wiki/sipearl-rhea1.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/wiki/sipearl-rhea1](https://mimirwiki.com/wiki/sipearl-rhea1)

# SiPearl Rhea1

> SiPearl Rhea1 is Europe's first-generation high-performance server CPU, fabricated on TSMC's N6 process with 61 billion transistors, 80 Arm Neoverse V1 cores, 4 in-package HBM stacks, 4 DDR5 channels, and 104 PCIe Gen5 lanes. In September 2026, SiPearl delivered the first Rhea1 CPUs to Bull for integration into Europe's JUPITER supercomputer, and on December 3, 2026 SiPearl and Dutch startup Axelera AI unveiled a sovereign European AI server pairing Rhea1 CPUs with four PCIe Europa AI accelerators.

SiPearl Rhea1 is an 80-core Arm Neoverse V1 server central processing unit (CPU) designed by French fabless semiconductor company SiPearl under the European Processor Initiative (EPI) for exascale supercomputing and sovereign AI datacenters.

**Also known as:** Rhea1, RHEA1, SiPearl Rhea1 CPU

## Key facts

- **Designer:** SiPearl (France, EPI project) [6]
- **Architecture / Cores:** 80x Arm Neoverse V1 (ARMv8.4, 2x 256-bit SVE) [4]
- **Process / Transistors:** TSMC N6 / 61 billion transistors [4]
- **Memory & I/O:** 4x HBM stacks + 4x DDR5 channels, 104 PCIe Gen5 [4]
- **2026 Deployments:** JUPITER (Bull, Sep 2026); Axelera AI server (Dec 2026) (as of 2026-12-03) [2]

## Basic facts

- **Designer:** SiPearl (founded June 2019) [6]
- **Program Origin:** European Processor Initiative (EPI) [4]
- **Process Node:** TSMC N6 (61 billion transistors) [4]
- **CPU Cores / ISA:** 80x Arm Neoverse V1 (ARMv8.4 + SVE) [4]
- **Cache Hierarchy:** 64 KB L1 + 1 MB L2/core, 80 MB SLC (CMN-700) [4]
- **Memory Subsystem:** 4 in-package HBM stacks + 4 DDR5 channels [4]
- **I/O Connectivity:** 104 PCIe Gen5 lanes [4]
- **First HPC Deployment:** JUPITER supercomputer (via Bull, Sep 2026) [2]

## SiPearl Rhea1 Microarchitecture and Tiered Memory Design

Developed by French fabless designer SiPearl under the EU-backed European Processor Initiative (EPI) following an April 2020 Arm licensing agreement, Rhea1 is built on TSMC's N6 process with 61 billion transistors.[4][6] It integrates 80 Arm Neoverse V1 cores implementing the ARMv8.4 instruction set, with two 256-bit Scalable Vector Extension (SVE) units per core supporting FP64/FP32 for scientific simulation and BF16/INT8 for AI workloads.[4]

Each core includes 64 KB L1 caches and a 1 MB private L2 cache linked across an 80 MB System Level Cache via an Arm CoreLink CMN-700 mesh.[4] To serve both memory-bandwidth-bound and capacity-bound workloads, Rhea1 combines four in-package High Bandwidth Memory (HBM) stacks with four DDR5 channels (up to two DIMMs per channel) and provides 104 PCIe Gen5 lanes for accelerators, networking, and storage.[4]

## Delivery to Bull for Europe's JUPITER Supercomputer

Following Rhea1 silicon bring-up announced in May 2026 and detailed by SiPearl engineers in October 2026, Bull (part of Atos Group) announced on September 22, 2026 that SiPearl had delivered the first Rhea1 CPUs for integration into JUPITER, Europe's fastest operating supercomputer.[2][4][5]

In HPC systems like JUPITER, Rhea1 acts as a high-bandwidth host and compute processor tailored for memory-intensive scientific codes such as computational fluid dynamics and weather modeling.[2][4]

## December 2026 Sovereign European AI Server With Axelera AI

On December 3, 2026 at the Tech Creators Summit at the Elysee Palace in Paris, SiPearl and Dutch chip startup Axelera AI unveiled a sovereign European AI server combining SiPearl's Rhea1 CPUs with Axelera AI's Europa PCIe AI accelerators.[1][7]

In this architecture, Rhea1 serves as the general-purpose European host CPU managing system orchestration, memory, and 104 PCIe Gen5 I/O lanes, while four discrete 45-watt Europa PCIe accelerators handle dedicated AI inference workloads.[4][7] The Register noted that the collaboration aims to offer European governments, research centers, and enterprises an alternative to U.S.-designed AI server silicon, though it characterized the Europa accelerators as lower-power inference chips rather than direct rivals to top-end hyperscale training GPUs.[7]

## Commercial Deployment Scope and Unconfirmed Benchmarks

While Rhea1 silicon bring-up, initial JUPITER deliveries to Bull, and the joint Axelera AI server announcement are confirmed, broader commercial rollout details remain early-stage.[1][2][4] As of December 6, 2026, mass-production volumes for the SiPearl-Axelera AI server, target shipment regions, pricing, and independent third-party performance and power benchmarks for Rhea1 systems remain unconfirmed.[1][7]

## Frequently asked questions

### How do SiPearl Rhea1 CPUs and Axelera AI accelerators divide work in the new server?

Rhea1 acts as the 80-core Arm host CPU managing system memory (HBM + DDR5), workloads, and 104 PCIe Gen5 lanes, while four 45-watt Axelera AI Europa PCIe accelerators offload specialized AI inference compute. [4][7]

### How does Rhea1's JUPITER supercomputer deployment relate to the AI server?

Both use the same European Rhea1 server processor: Bull received the first Rhea1 CPUs in September 2026 for HPC integration into JUPITER, while the December 3, 2026 server pairs Rhea1 with Axelera AI accelerators for sovereign enterprise and public-sector AI workloads. [1][2][7]

### Why does Rhea1 include both HBM and DDR5 memory?

Four in-package HBM stacks deliver high bandwidth for memory-bound HPC tasks like weather modeling and fluid dynamics, while four DDR5 channels provide large memory capacity for massive datasets and latency-sensitive workloads. [4]

### Are independent performance benchmarks and mass-production volumes available?

No. As of December 6, 2026, independent performance and power validation results, server mass-production volumes, and commercial shipment schedules have not yet been published. [7]

## Quotable sentences

- SiPearl Rhea1 is an 80-core Arm Neoverse V1 server CPU fabricated on TSMC N6 with 61 billion transistors under the European Processor Initiative. [4][6]
- Rhea1 combines 4 in-package HBM stacks, 4 DDR5 memory channels, 80 MB System Level Cache, two 256-bit SVE units per core, and 104 PCIe Gen5 lanes. [4]
- On September 22, 2026, Bull confirmed delivery of the first SiPearl Rhea1 CPUs for integration into Europe's JUPITER supercomputer. [2]
- On December 3, 2026, SiPearl and Axelera AI announced a European sovereign AI server combining Rhea1 CPUs with four PCIe Europa AI accelerators. [1][7]
- As of December 6, 2026, AI server mass-production volumes, shipment regions, and independent performance/power benchmarks remain unconfirmed. [7]

## Timeline

- 2019-06-01: Philippe Notton founds SiPearl in France to commercialize the European Processor Initiative (EPI). [6]
- 2020-04-01: SiPearl signs a licensing agreement with Arm for the Neoverse V1 platform to design Rhea1. [6]
- 2026-05-01: SiPearl announces Rhea1 processor bring-up. [5]
- 2026-09-22: Bull announces receipt of the first SiPearl Rhea1 CPUs for integration into Europe's JUPITER supercomputer. [2]
- 2026-12-03: SiPearl and Axelera AI unveil a sovereign European AI server combining Rhea1 CPUs and Europa AI accelerators in Paris. [1][7]

## Sources

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. published 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (checked 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). published 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (checked 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. published 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (checked 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. published 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (checked 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. published 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (checked 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. published 2026-08-04. https://sipearl.com/european-processor (checked 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. published 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (checked 2026-12-06; tier 2: academic or news)

## Cite this page

Mimirwiki. "SiPearl Rhea1." Version b3b166d6, 2026-12-06. https://mimirwiki.com/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/wiki/sipearl-rhea1](https://mimirwiki.com/wiki/sipearl-rhea1)
