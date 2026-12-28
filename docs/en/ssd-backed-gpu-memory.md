---
title: "SSD-backed GPU memory"
subtitle: "How AI servers let GPUs read data straight from SSDs when fast memory runs out"
canonical_url: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
language: en
page_class: concept
revision_sha256: 73f826afc610a3386d38c3b566d01c64dfab3aca02309f05bdfad57acb49a108
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/wiki/ssd-backed-gpu-memory.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/wiki/ssd-backed-gpu-memory)

# SSD-backed GPU memory

> SSD-backed GPU memory lets the GPUs in AI servers read data straight from SSDs when their fast memory (HBM) runs short. It does not replace HBM. NVIDIA software called SCADA lets a GPU fetch only the data it needs, 512 bytes at a time, without sending every request through the CPU. In November 2026, Kioxia and NVIDIA showed the idea with 144 SSDs holding about 1.1 petabytes. Kioxia's GP1, an SSD made for this use, is being tested by selected partners, and evaluation samples of the faster GP2 are planned by the end of 2027. No commercial launch date has been announced.

SSD-backed GPU memory is a way for the graphics chips (GPUs) in AI servers to read data straight from solid-state drives (SSDs) when their own fast memory runs short. That fast memory, called high-bandwidth memory (HBM), sits right next to the GPU. The method does not remove HBM. It widens the pool of data a GPU can reach. Kioxia and NVIDIA showed it in November 2026 with a server rack holding 144 SSDs, about 1.1 petabytes.

**Also known as:** SSD-backed GPU Memory Expansion, SSD로 넓히는 GPU 메모리, SSD 기반 GPU 메모리 확장

## Key facts

- **Role in AI servers:** Extends usable GPU memory with SSDs; does not replace HBM (as of 2026-12-28) [4]
- **NVIDIA software:** SCADA (Scaled Accelerated Data Access), 512-byte fine-grained reads (as of 2026-12-28) [2]
- **Nov 2026 rack demonstration:** 144 Kioxia XD8 7.68 TB SSDs (1,105.92 TB calculated, about 1.1 PB) on GB200 NVL72 (as of 2026-11-25) [2]
- **Storage-Next participants:** More than 40 storage, flash, and controller companies (as of 2026-08-19) [7]
- **Dedicated SSD roadmap:** Kioxia GP1 is in testing with selected partners; GP2 evaluation samples by the end of 2027 (as of 2026-11-27) [4]

## Basic facts

- **Concept:** SSD-backed GPU memory [2]
- **Primary memory complemented:** High-Bandwidth Memory (HBM) [2]
- **Core software framework:** NVIDIA SCADA (Scaled Accelerated Data Access) [2]
- **Industry initiative:** NVIDIA Storage-Next (40+ participants as of August 2026) (as of 2026-08-19) [7]
- **Read block size:** 512 bytes (compared with typical 4 KB NVMe reads) [6]
- **Nov 2026 demo capacity:** 144 x 7.68 TB SSDs (about 1.1 PB raw; 1,105.92 TB calculated) (as of 2026-11-25) [2]
- **Dedicated SSD examples:** Kioxia GP1 (up to 10M IOPS), GP2 (>18M IOPS) (as of 2026-11-27) [4]
- **Commercial status:** Proof of concept and partner testing; no launch date announced (as of 2026-12-28) [4]

## What SSD-backed GPU memory is and why AI servers need it

With SSD-backed GPU memory, an AI server keeps large datasets on solid-state drives (SSDs), and its GPUs read the small pieces they need directly from those drives.[1][2] Modern AI accelerators rely on **high-bandwidth memory (HBM)**, very fast memory chips stacked right beside the GPU such as next-generation [HBM4E](https://mimirwiki.com/wiki/hbm4e), while larger servers hold terabytes of data in slower storage built with [3D NAND flash](https://mimirwiki.com/wiki/3d-nand-flash).[2][4]

As AI models handle longer inputs and search massive knowledge bases, datasets often exceed what fits inside HBM or system DRAM alone.[2][7] Working only inside HBM forces software to split jobs into smaller chunks and move data back and forth repeatedly between fast memory and slower storage.[2] According to TrendForce citing Nikkei, SSD-backed GPU memory lets SSDs take over part of the capacity burden without eliminating HBM, because HBM remains far faster than flash storage.[4]

## How NVIDIA SCADA works compared with GPUDirect Storage

Traditional servers route storage requests from the GPU through the central processor (CPU), operating-system filesystem, and CPU memory before reaching an SSD.[7][8] [NVIDIA](https://mimirwiki.com/wiki/nvidia) uses two related software approaches to shorten that path: **GPUDirect Storage (GDS)** and **SCADA (Scaled Accelerated Data Access)**, formally introduced at the Future of Memory and Storage (FMS 2026) conference in August 2026 alongside open-sourcing `cuFile`.[7][8]

| Feature | GPUDirect Storage (GDS) | NVIDIA SCADA | Source |
| --- | --- | --- | --- |
| Data path | Direct memory-access path between storage and GPU memory, skipping a CPU bounce buffer | Lets the GPU directly initiate and manage storage reads without sending each request through the CPU and filesystem | [7][8] |
| Read granularity | Standard file and block I/O transfers | Fine-grained 512-byte reads so GPUs fetch only needed slices | [2][6][8] |
| Main goal | Relieve bandwidth bottlenecks and reduce CPU load during storage transfers | Let GPUs access SSD-resident data at high random-read rates as extended memory | [2][7][8] |

Reading in **512-byte** units matters because standard data-center NVMe SSDs usually read in 4-kilobyte blocks, which wastes bus bandwidth when an AI task only needs a tiny lookup.[6] At FMS 2026, Micron demonstrated SCADA connecting 44 Micron 9650 PCIe 6.0 SSDs (PCIe is the high-speed data lane inside a server) to three NVIDIA H100 GPUs through three Broadcom switches, reaching roughly 230 million 512-byte random-read **IOPS** (input/output operations per second, a measure of how many small reads a drive handles each second) in a single server.[7]

## November 2026 Kioxia and NVIDIA rack-scale demonstration

On November 25 and 26, 2026, Kioxia and NVIDIA announced a rack-scale proof-of-concept demonstration combining NVIDIA SCADA software with Kioxia XD8 Series NVMe SSDs on an **NVIDIA GB200 NVL72** rack (which connects 36 Grace CPUs and 72 Blackwell GPUs across 18 server nodes).[1][2][3]

| Item | Demonstration specification | Source |
| --- | --- | --- |
| Server platform | NVIDIA GB200 NVL72 rack (18 server nodes, 72 Blackwell GPUs) | [2][3] |
| SSD hardware | 144 Kioxia XD8 Series 7.68 TB E1.S NVMe SSDs (8 per node) | [2] |
| Raw SSD capacity (rack) | About 1.1 PB announced (1,105.92 TB calculated from 144 x 7.68 TB) | [2] |
| Raw SSD capacity (per node) | Announced as nearly 60 TB (61.44 TB calculated from 8 x 7.68 TB) | [2] |
| Software and access unit | NVIDIA SCADA software, 512-byte reads | [2] |
| Target scale shown | Potential to support 2 trillion 512-byte vectors across the architecture | [1][2] |

Both companies described the work as a proof-of-concept demonstration showing technical potential, and stated that they remain engaged in evaluating the technical feasibility and performance of SCADA and the Storage-Next architecture.[1][2] The 2 trillion vector figure represents a capacity scale the architecture could support rather than a completed benchmark of query speed, and TrendForce noted that Kioxia had not published per-GPU usable capacity, search latency, throughput metrics, or a commercial release schedule.[2][4]

## AI workloads suited to SSD-backed GPU memory

SSD-backed GPU memory targets data-heavy AI inference workloads that generate huge numbers of small, random lookups across datasets too large for HBM alone.[2][6][7]

- **Vector databases**: AI search systems store text or image meanings as **vectors** (lists of numbers) and retrieve matching items during retrieval-augmented generation; Kioxia and NVIDIA cited multi-trillion-vector databases as a primary target.[1][2][7]
- **Graph neural networks (GNNs)**: AI models that analyze relationships represented as connected dots and lines require traversing large linked datasets that can exceed GPU memory.[1][2]
- **KV cache for long-context and agentic AI**: During a conversation, an AI model keeps intermediate calculation values called a **key-value (KV) cache** so it does not recompute earlier words; as context windows grow to millions of tokens and many AI agents run together, KV cache overflows HBM and DRAM into high-endurance flash tiers such as NVIDIA's Context Memory Storage (CMX) and Kioxia's CM9 SSDs.[5][6][7]

## Storage-Next initiative and dedicated GPU-access SSDs

To build drives tuned for GPU-initiated small reads rather than conventional server storage, NVIDIA leads the **Storage-Next** collaboration, which included more than 40 storage, flash-memory, and controller vendors such as DDN, Kioxia, and Micron as of August 2026.[5][7] Related enterprise SSD development from Kioxia is also tracked in [Kioxia Leo SSD](https://mimirwiki.com/wiki/kioxia-leo-ssd).

- **Kioxia GP Series announcement (March 16, 2026)**: Kioxia announced its Super High IOPS GP Series built on XL-FLASH storage-class memory for 512-byte GPU-initiated reads, stating at launch that evaluation samples would reach select customers by the end of 2026.[5]
- **GP1 (August 2026)**: Unveiled at FMS 2026 using second-generation XL-FLASH and PCIe 6.0, GP1 delivers up to 10 million random-read IOPS per SSD.[7] TrendForce reported in November 2026 that Kioxia had begun supplying GP1 prototypes to select partners for proof-of-concept testing.[4]
- **GP2 (November 26, 2026)**: Using third-generation XL-FLASH, GP2 delivers more than 18 million random-read IOPS, nearly double GP1, with evaluation samples planned for select customers by the end of 2027.[4]
- **2028 target**: TrendForce reported that Kioxia aims to reach up to 100 million random-read IOPS in 2028 with a next-generation GP Series SSD combining PCIe 7.0, third-generation XL-FLASH, and an improved controller.[4]
- **CM9 for KV cache**: Alongside the GP Series, Kioxia introduced the PCIe 5.0 CM9 SSD (25.6 TB, rated for 3 drive writes per day) for KV-cache storage, with samples scheduled to begin shipping in the third quarter of 2026.[5][6]

## Frequently asked questions

### What is SSD-backed GPU memory?

It is a way for the GPUs in AI servers to read data directly from solid-state drives, in pieces as small as 512 bytes, when their own fast memory (HBM) is full. It is being developed for searching very large vector databases, for graph neural networks, and for storing the KV cache that AI models use during long conversations. [1][2][6]

### Does SSD-backed GPU memory replace HBM?

No. HBM stays next to the GPU and keeps handling the fastest work, while SSDs hold the large datasets that do not fit in HBM. [2][4]

### What is NVIDIA SCADA?

NVIDIA SCADA (Scaled Accelerated Data Access) is a software framework introduced in August 2026 that lets GPUs directly initiate and manage fine-grained 512-byte reads from NVMe SSDs without routing every request through a CPU and filesystem. Despite sharing an acronym, it is unrelated to industrial SCADA control systems. [2][7]

### How is NVIDIA SCADA different from GPUDirect Storage?

GPUDirect Storage creates a direct data path between storage and GPU memory so transfers skip temporary staging in CPU memory. SCADA goes further by letting the GPU itself initiate and manage tiny 512-byte storage reads directly, bypassing per-request CPU and filesystem handling. [7][8]

### What did Kioxia and NVIDIA demonstrate with SSD-backed GPU memory?

In November 2026, Kioxia and NVIDIA demonstrated a proof of concept pairing an NVIDIA GB200 NVL72 rack (18 server nodes) with 144 Kioxia XD8 7.68 TB SSDs (about 1.1 petabytes raw, or 1,105.92 TB calculated) and SCADA software. The demonstration showed the potential to support 2 trillion 512-byte vectors, while both companies continue evaluating feasibility and performance. [1][2][4]

### When will SSDs made for SSD-backed GPU memory be available?

Kioxia had already started supplying GP1 prototypes (up to 10 million IOPS) to select partners for testing as of November 2026, and plans to provide GP2 evaluation samples (over 18 million IOPS) to select customers by the end of 2027. A next-generation GP Series drive targeting 100 million IOPS is aimed for 2028, and no broad retail or commercial release date has been published. [4][5][7]

## Quotable sentences

- SSD-backed GPU memory lets AI server GPUs read data directly from NVMe SSDs in 512-byte increments to extend effective memory capacity without eliminating HBM. [2][4]
- NVIDIA formally introduced SCADA (Scaled Accelerated Data Access) at FMS 2026 in August 2026 so GPUs can directly initiate and manage storage reads without routing each request through a CPU and filesystem. [7]
- In a November 2026 proof of concept, Kioxia and NVIDIA equipped an NVIDIA GB200 NVL72 rack (18 server nodes) with 144 Kioxia XD8 7.68 TB SSDs, providing about 1.1 PB of raw capacity (1,105.92 TB calculated) and showing potential to support 2 trillion 512-byte vectors. [1][2]
- At FMS 2026, Micron ran NVIDIA SCADA across 44 Micron 9650 PCIe 6.0 SSDs and three NVIDIA H100 GPUs to achieve roughly 230 million 512-byte random-read IOPS from a single server. [7]
- NVIDIA's Storage-Next initiative for GPU-direct SSDs included more than 40 storage, flash, and controller companies as of August 2026. [7]
- Kioxia unveiled the PCIe 6.0 GP1 SSD (up to 10 million random-read IOPS) in August 2026 and the GP2 SSD (over 18 million IOPS, evaluation samples planned by the end of 2027) on November 26, 2026. [4][7]
- TrendForce reported that Kioxia aims to reach up to 100 million random-read IOPS in 2028 with a PCIe 7.0 GP Series SSD and that the Kioxia-NVIDIA rack test remains at the technical validation stage without published latency metrics or a commercialization date. [4]

## Timeline

- 2026-03-16: Kioxia announces the GP Series Super High IOPS SSD for 512-byte GPU-initiated AI workloads under NVIDIA Storage-Next, targeting initial evaluation samples by the end of 2026. [5]
- 2026-08: At FMS 2026, NVIDIA introduces SCADA and expands Storage-Next past 40 participants, Kioxia unveils the 10-million-IOPS GP1 SSD, and Micron demonstrates about 230 million 512-byte IOPS on one server. [7]
- 2026-11-25: Kioxia and NVIDIA announce a GB200 NVL72 rack proof of concept with 144 XD8 SSDs (about 1.1 PB) showing the potential to support 2 trillion vectors. [1][2]
- 2026-11-26: Kioxia unveils the GP2 SSD delivering over 18 million random-read IOPS, with select customer evaluation samples planned by the end of 2027. [4]

## Sources

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. Kioxia Corporation. published 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (checked 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. Kioxia America. published 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (checked 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (checked 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. published 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (checked 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. Kioxia America. published 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (checked 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. ServeTheHome. published 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (checked 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. NAND Research. published 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (checked 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. NVIDIA. published 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (checked 2026-12-28; tier 3: official site)

## Cite this page

Mimirwiki. "SSD-backed GPU memory." Version 73f826af, 2026-12-28. https://mimirwiki.com/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/wiki/ssd-backed-gpu-memory)
