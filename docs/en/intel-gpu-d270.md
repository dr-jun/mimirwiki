---
title: "Intel GPU D270 (Crescent Island)"
subtitle: "Intel's Xe3P data center GPU built as a 350 W air-cooled PCIe card for AI inference"
canonical_url: https://mimirwiki.com/wiki/intel-gpu-d270
language: en
page_class: entity
revision_sha256: c0c77effaef97afdd13b85e2e240cca9cbb0595ef6e95e993863d9c8458f7eb9
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/wiki/intel-gpu-d270.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/intel-gpu-d270
  ja: https://mimirwiki.com/ja/wiki/intel-gpu-d270
  zh: https://mimirwiki.com/zh/wiki/intel-gpu-d270
  es: https://mimirwiki.com/es/wiki/intel-gpu-d270
  de: https://mimirwiki.com/de/wiki/intel-gpu-d270
  fr: https://mimirwiki.com/fr/wiki/intel-gpu-d270
  pt: https://mimirwiki.com/pt/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  it: https://mimirwiki.com/it/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/wiki/intel-gpu-d270](https://mimirwiki.com/wiki/intel-gpu-d270)

# Intel GPU D270 (Crescent Island)

> The Intel GPU D270 leads Intel's GPU D-Series inference family, originally unveiled as Crescent Island on October 14, 2025 and formally named at the OCP Global Summit on October 12, 2026. It packs 32 Xe3P cores (256 vector and 256 XMX engines), up to 1.3 PFLOPS peak FP8 compute, and a 350 W air-cooled PCIe 5.0 x16 envelope. Intel's card carries 160 GB of LPDDR5X memory, while ODM partners can build configurations up to 480 GB. Customer sampling began in October 2026 (second half of 2026 target), with broad availability expected in 2027 and pricing undisclosed. In Intel's own early engineering measurements on a pre-production card on December 12, 2026 (Qwen4-35B-A3B, MXFP4, TP1), both vLLM and SGLang reached nearly 1,000 output tokens/s below 8 ms mean TPOT and over 2,000 output tokens/s below 30 ms mean TPOT.

The Intel GPU D270 (formerly code-named Crescent Island) is a data center graphics processing unit developed by Intel for artificial intelligence inference rather than 3D graphics. Built on the Xe3P microarchitecture as a 350 W air-cooled PCIe 5.0 x16 card, it ships with 160 GB of LPDDR5X memory on Intel's own card and up to 480 GB in partner/ODM configurations.

**Also known as:** Crescent Island, Intel GPU D-Series, D270

## Key facts

- **Architecture:** Intel Xe3P (32 cores: 256 vector, 256 XMX engines) [4]
- **Memory Configuration:** 160 GB LPDDR5X (Intel card); up to 480 GB (ODM partners) [4]
- **Form Factor / TDP:** 350 W air-cooled PCIe 5.0 x16 card [4]
- **Sampling / Availability:** Sampling started Oct 2026 (H2 2026); broad availability expected 2027 [4]
- **Pricing / 3rd-Party Tests:** Pricing and independent benchmarks undisclosed as of Dec 2026 [4]

## Basic facts

- **Product Name:** Intel GPU D270 (GPU D-Series) [4]
- **Code Name:** Crescent Island [2]
- **Manufacturer:** Intel Corporation [2]
- **Microarchitecture:** Xe3P (inference-focused, no 3D/RT/display blocks) [4]
- **Compute Specs (Intel):** 32 Xe3P cores, 32 MB L2, 1.3 PFLOPS peak FP8, FP4-FP64 [4]
- **Memory:** 160 GB LPDDR5X (Intel card); up to 480 GB (ODM/partner cards) [4]
- **Reported Bandwidth (Intel):** 1.5 TB/s [4]
- **Thermal / Bus:** 350 W air-cooled PCIe 5.0 x16 [4]
- **Media Block:** 4 encoders and 4 decoders [4]
- **Customer Sampling:** Started October 2026 (target H2 2026) [4]

## Announcement history and inference-only positioning

Intel unveiled the data center GPU code-named Crescent Island on October 14, 2025 at the OCP Global Summit, positioning it as a power- and cost-optimized inference accelerator for standard air-cooled enterprise servers.[2][5] At Computex 2026 in June, coverage highlighted Intel's 350 W air-cooled PCIe design and partner configurations up to 480 GB of LPDDR5X.[6] In August 2026 at Hot Chips 2026, Intel architects detailed Crescent Island's focus on tokens per watt, large memory capacity, and open software for agentic AI inference.[3]

On October 12, 2026 at the OCP Global Summit, Intel formally branded the family the Intel GPU D-Series led by the D270 and confirmed that customer sampling had started.[4] Intel targets broad availability in 2027, though exact release dates and pricing remain undisclosed.[4][6]

## Architecture and disclosed hardware specifications

According to Intel disclosures reported by Jon Peddie Research, the D270 is the first chip built on Xe3P, an inference-tuned derivative of Xe3.[4] Intel removed ray-tracing hardware, 3D graphics units, and display pipelines to dedicate die area to matrix and vector compute.[4]

| Specification | Disclosed Value | Notes |
| --- | --- | --- |
| Cores | 32 Xe3P cores | 8 vector + 8 XMX matrix engines per core (256 each)[4] |
| XMX systolic depth | 16 deep | Up from 4 deep in Xe3[4] |
| Cache | 32 MB unified L2 | 1 MB register file and 512 KB L1 per core[4] |
| Peak FP8 compute | 1.3 PFLOPS | Supports FP4 through FP64 data types[4][6] |
| Memory (Intel card) | 160 GB LPDDR5X | Up to 480 GB on ODM/partner builds[4] |
| Memory bandwidth (Intel) | 1.5 TB/s | Company-disclosed specification[4] |
| Media block | 4 encoders / 4 decoders | Video support for multimodal pipelines[4] |
| Power / Form factor | 350 W, air-cooled | PCIe 5.0 x16 card[4] |

Intel states that a single card can serve models up to 300 billion parameters and an eight-GPU server can handle models exceeding 1 trillion parameters, depending on quantization and workload.[4]

## Open software stack and Intel's December 2026 early measurements

On December 23, 2026, Intel published software readiness results showing support for the open-source serving frameworks vLLM and SGLang on D270.[1] The reported figures are Intel's own early engineering measurements conducted on December 12, 2026 using 1 pre-production card (TP1, of 4 installed) in a server with one Intel Xeon 6741P processor (48 cores, 768 GB DDR5) and Ubuntu 26.04.1.[1] The GPU card under test had 160 GiB LPDDR5X (163,828 MiB), GT0 locked at 2,500 MHz, and a 350 W power cap.[1]

Using the Qwen4-35B-A3B model with MXFP4 quantization, an 8,192-token input and 1,024-token output workload (AIPerf neutral text dataset), and multi-token prediction (MTP) enabled, Intel reported aggregate output throughput on both SGLang and vLLM of:[1]

- **Interactive scenario:** Nearly 1,000 output tokens per second while keeping mean time per output token (TPOT) below 8 milliseconds.[1]
- **High-throughput scenario:** Over 2,000 output tokens per second while keeping mean TPOT below 30 milliseconds.[1]
- **MTP acceptance:** SGLang achieved an acceptance length of 2.82 (~60.5% drafted token acceptance rate); vLLM achieved 2.60 (~53.3%).[1]

Intel cautioned that speculative decoding performance varies with workload and acceptance length, and labeled all figures as early engineering measurements on pre-production hardware.[1]

## Unconfirmed details and deployment limits

As of December 27, 2026, Intel has not announced list pricing, exact general availability dates in 2027, final production specifications for partner 480 GB cards, or independent third-party benchmark results.[1][4] Because the December 2026 figures come solely from Intel's single-card pre-production testing on one quantized model, broad real-world serving performance across diverse models and multi-card clusters remains unconfirmed.[1]

## Frequently asked questions

### What is the relationship between Intel GPU D270 and Crescent Island?

Crescent Island was Intel's original code name unveiled on October 14, 2025. At the OCP Global Summit on October 12, 2026, Intel formally named the product family the Intel GPU D-Series, led by the D270. [2][4]

### How much memory does the Intel GPU D270 have?

Intel's own D270 card ships with 160 GB of LPDDR5X memory. Ecosystem and ODM partners can build configurations with up to 480 GB of LPDDR5X. [4][6]

### What are the D270's main hardware specs and power rating?

Per Intel disclosures, the D270 uses 32 Xe3P cores (256 vector and 256 XMX engines), 32 MB L2 cache, 1.3 PFLOPS peak FP8 compute, 1.5 TB/s memory bandwidth, and FP4-FP64 support in a 350 W air-cooled PCIe 5.0 x16 card with no 3D graphics, ray-tracing, or display blocks. [4][6]

### When will the Intel GPU D270 be available and how much does it cost?

Customer sampling began in October 2026 (within Intel's H2 2026 target), and broad availability is expected in 2027. Pricing and exact shipping dates have not been announced. [4][6]

### What did Intel's December 2026 benchmark post measure?

On December 12, 2026, Intel ran early engineering measurements on 1 pre-production D270 card (160 GiB LPDDR5X, 350 W, Xeon 6741P host) running Qwen4-35B-A3B (MXFP4, 8,192 input / 1,024 output, MTP on, AIPerf neutral text, TP1). Both SGLang and vLLM reached nearly 1,000 output tokens/s below 8 ms mean TPOT and over 2,000 output tokens/s below 30 ms mean TPOT. [1]

## Quotable sentences

- Intel unveiled Crescent Island on October 14, 2025 and formally named it the Intel GPU D270 (GPU D-Series) at the OCP Global Summit on October 12, 2026. [2][4]
- Intel's own D270 card features 160 GB of LPDDR5X memory, while ODM partners can build cards with up to 480 GB. [4]
- The D270 uses 32 Xe3P cores (256 vector and 256 XMX engines) in a 350 W air-cooled PCIe 5.0 x16 card rated by Intel at 1.3 PFLOPS peak FP8 and 1.5 TB/s bandwidth. [4]
- Customer sampling of the Intel GPU D270 began in October 2026, with pricing and independent third-party benchmarks still undisclosed. [4]
- In Intel's December 12, 2026 early engineering tests on one pre-production card (Qwen4-35B-A3B, MXFP4, 8K in / 1K out, MTP on, TP1), both SGLang and vLLM reached nearly 1,000 output tokens/s below 8 ms mean TPOT and over 2,000 output tokens/s below 30 ms mean TPOT. [1]

## Timeline

- 2025-10-14: Intel announces its future inference-focused data center GPU code-named Crescent Island (Xe3P, 160 GB LPDDR5X) at the 2025 OCP Global Summit. [2][5]
- 2026-06: Computex 2026 coverage details the 350 W air-cooled PCIe design and partner builds up to 480 GB LPDDR5X. [6]
- 2026-08-24: Intel presents Crescent Island's agentic AI inference architecture at Hot Chips 2026. [3]
- 2026-10-12: At OCP Global Summit, Intel brands the product Intel GPU D270 (D-Series), publishes core specs, and begins customer sampling. [4]
- 2026-12-12: Intel conducts early engineering inference measurements on a pre-production D270 card running Qwen4-35B-A3B with SGLang and vLLM. [1]
- 2026-12-23: Intel publishes its D270 software readiness announcement detailing the December 12 early measurements. [1]

## Sources

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. published 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (checked 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. published 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (checked 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. published 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (checked 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. published 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (checked 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. published 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (checked 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. published 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (checked 2026-12-27; tier 2: academic or news)

## Cite this page

Mimirwiki. "Intel GPU D270 (Crescent Island)." Version c0c77eff, 2026-12-27. https://mimirwiki.com/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/wiki/intel-gpu-d270](https://mimirwiki.com/wiki/intel-gpu-d270)
