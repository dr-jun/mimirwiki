---
title: "PHEASANT Galaxy Simulation"
subtitle: "AI-accelerated, architecture-agnostic exascale star-by-star Milky Way simulation reaching 5.4 trillion particles across Frontier, Aurora, and JUPITER"
canonical_url: https://mimirwiki.com/wiki/pheasant-simulation
language: en
page_class: concept
revision_sha256: 85c874c5e38701a26f79644bcc4cb8cacfdc22b8ea7ec9d5431996962023a09d
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/wiki/pheasant-simulation.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/wiki/pheasant-simulation](https://mimirwiki.com/wiki/pheasant-simulation)

# PHEASANT Galaxy Simulation

> According to the authors' December 2, 2026 preprint (arXiv:2612.04351v1, not yet independently reproduced), PHEASANT reached up to 5.4 trillion particles (0.22 solar-mass resolution), roughly 10,000 times more particles than prior state-of-the-art Milky Way models. Across the three GPU exascale systems tested, the largest runs simulated 5.4 trillion particles at 101 billion particles per second (BP/s) on OLCF Frontier (37,908 AMD GPUs), 4.8 trillion particles at 144 BP/s with a 976 PFLOP/s FP32 gravity kernel on Aurora (60,236 Intel GPUs), and 2.3 trillion particles at 135 BP/s on JSC JUPITER (20,736 NVIDIA GPUs). Compared with the team's earlier full-system Fugaku benchmark (148,900 nodes, 15 BP/s), throughput increased nearly tenfold. Built on ASURA-FDPS-ML, it pairs SYCL/CUDA kernels with an AI surrogate model for supernova feedback.

PHEASANT is an AI-accelerated astrophysical simulation framework and international collaboration led by Keiya Hirashima (RIKEN, Japan) that models a Milky Way-mass galaxy down to individual stars across multiple physical and spatiotemporal scales. Described in the December 2, 2026 arXiv preprint arXiv:2612.04351 (SC26 / 2026 ACM Gordon Bell Prize Finalist), it runs portably across Intel, AMD, and NVIDIA GPU supercomputers.

**Also known as:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, Building a Milky Way, Star by Star

## Key facts

- **Peak Particle Count:** 5.4 trillion (Frontier); 4.8T (Aurora); 2.3T (JUPITER) [author-reported] [2]
- **Peak Throughput:** 144 BP/s on Aurora (60,236 GPUs), 976 PFLOP/s FP32 gravity kernel [1]
- **Mass Resolution:** 0.22 solar masses (star-by-star Milky Way scale) [3]
- **Lead Institution:** RIKEN (Wako, Japan) with Japanese, U.S., and European collaborators [2]
- **Paper & Status:** arXiv:2612.04351v1 (Dec 2, 2026 preprint; SC26 / 2026 Gordon Bell Finalist) [1]

## Basic facts

- **Project Name:** PHEASANT [3]
- **First Author:** Keiya Hirashima (RIKEN, Japan) [2]
- **Authors / Report:** 17 authors; RIKEN-iTHEMS-Report-26 [1]
- **Code Lineage:** ASURA-FDPS-ML (N-body/SPH + AI surrogate) [4]
- **GPU Portability:** SYCL (Intel, AMD), CUDA (NVIDIA), HIP tree sort, x86 and Arm CPUs [2]
- **Exascale Systems:** Aurora (Argonne, US), Frontier (OLCF, US), JUPITER (JSC, DE) [1]
- **Project Site:** pheasant-galaxy.org [3]

## Project overview and international collaboration

PHEASANT, whose official project site uses the tagline "Building a Milky Way, Star by Star," aims to resolve individual stars continuously inside a full Milky Way-mass galaxy model, spanning scales from the entire disk (10 kpc × 10 kpc) down to star-forming regions (500 pc × 500 pc) and young stellar associations (100 pc × 100 pc).[3]

The December 2, 2026 preprint `arXiv:2612.04351v1` (`RIKEN-iTHEMS-Report-26`, listing SC26 as journal reference and "2026 ACM Gordon Bell Prize Finalist") lists 17 authors led by **Keiya Hirashima** (RIKEN, Wako, Japan) alongside collaborators at **The University of Tokyo**, **Kobe University**, **Preferred Networks, Inc.**, **Matsue College**, **University of Tsukuba**, the **Flatiron Institute** (New York, USA), and **Universitat de Barcelona** (Spain), among other co-authors.[1][2] All figures below are author-reported preprint metrics.[1]

## Supercomputer scaling comparison across Aurora, Frontier, JUPITER, and Fugaku

Rather than tying itself to one hardware vendor, the team ran full-scale benchmarks on three GPU-based exascale supercomputers and compared them against its prior CPU-based benchmark on Japan's Fugaku system.[2]

| System (Location / GPU) | Nodes / GPUs | Largest Run (Particles) | Throughput (BP/s) | CPU-to-GPU Peak Ratio |
| --- | --- | --- | --- | --- |
| Aurora (US / Intel PVC) | 10,040 / 60,236 | 4.8 trillion | 144 BP/s | 6.4% |
| Frontier (US / AMD MI250X) | 9,477 / 37,908 | 5.4 trillion | 101 BP/s | 1.9% |
| JUPITER (DE / NVIDIA GH200) | 5,184 / 20,736 | 2.3 trillion | 135 BP/s | 10.0% |
| Fugaku (JP / Fujitsu A64FX CPU) | 148,900 nodes | ~10x smaller than new runs | 15 BP/s | CPU-only |

On Aurora, the gravity interaction kernel reached **976 PFLOP/s in FP32**; overall particle throughput was roughly three times a prior state-of-the-art N-body/SPH simulation and nearly ten times the team's 1.5 × 10^10 particles/second benchmark on Fugaku.[1][2] The paper notes that Frontier achieved the largest single particle count (**5.4 trillion**, achieving 0.22 solar-mass resolution) because host memory capacity limits particles per node, and Frontier's larger host memory and lower MPI-process count left more headroom than Aurora.[2][3]

## Architecture-agnostic design and AI surrogate modeling

PHEASANT extends the authors' earlier **`ASURA-FDPS-ML`** codebase (`arXiv:2410.23346`), which divides MPI processes into Main and Pool groups and introduced an AI surrogate model for short-timescale supernova feedback, reducing computation cost by approximately 75% in that 2024 study.[2][4]

To remain **architecture-agnostic** (portable across hardware vendors without rewriting the physics engine), the code implements gravity and interaction kernels in both **SYCL** (targeting Intel and AMD GPUs) and **CUDA** (targeting NVIDIA GPUs), plus optimized **x86 and Arm** CPU paths for hydrodynamic interactions.[2][3] For distributed tree construction on AMD systems, the team accelerated Morton sorting and particle reordering using HIP, hipCUB, and rocPRIM.[2]

## Astrophysical context and visualizations

The preprint situates star-by-star Milky Way modeling alongside multi-wavelength Galactic observations such as the 3-D Central Molecular Zone (CMZ) overview (`arXiv:2410.17334`), GPU-native astrophysics frameworks such as Shamrock (`arXiv:2503.09713`), and trillion-particle cosmological hydrodynamics runs (`arXiv:2510.03557`).[5][6][7] The official website `pheasant-galaxy.org` hosts project descriptions and visualization movies derived from PHEASANT runs.[3]

## Unconfirmed details

While `arXiv:2612.04351v1` notes `2026 ACM Gordon Bell Prize Finalist` and lists an SC26 reference (`10.1109/SC51908.2026.00007`), the cited sources do not state whether the paper won the Gordon Bell Prize, nor do they contain independent third-party benchmark reproductions or public release schedules for full 5.4-trillion-particle raw simulation datasets.[1][2][3]

## Frequently asked questions

### How many more particles does PHEASANT simulate than earlier Milky Way models?

Its largest run reached 5.4 trillion particles at 0.22 solar-mass resolution, approximately 10,000 times more particles than prior state-of-the-art Milky Way simulations according to the authors. [1][2]

### Which supercomputer ran 5.4 trillion particles versus 144 billion particles per second?

OLCF Frontier (37,908 AMD GPUs) ran the largest particle count at 5.4 trillion particles (101 billion particles/s). Aurora (60,236 Intel GPUs) achieved the highest throughput at 144 billion particles/s with 4.8 trillion particles, while JSC JUPITER (20,736 NVIDIA GPUs) reached 135 billion particles/s with 2.3 trillion particles. [2]

### How does the AI surrogate model speed up supernova feedback?

Instead of directly integrating expensive short-timescale supernova explosion simulations at every step, PHEASANT builds on ASURA-FDPS-ML, which uses a trained surrogate model to approximate supernova feedback, cutting computational cost by roughly 75% in the 2024 study. [3][4]

### What does architecture-agnostic mean in PHEASANT?

It means the simulation framework runs efficiently across different GPU and CPU vendors without being locked to a single vendor ecosystem, combining SYCL, CUDA, HIP sorting libraries, and optimized x86 and Arm CPU kernels. [2][3]

### Where can readers view PHEASANT visualizations and technical details?

Visualizations and project summaries are hosted on the official project site pheasant-galaxy.org, while full technical methodology and benchmark tables appear in the open-access arXiv preprint arXiv:2612.04351v1. [2][3]

## Quotable sentences

- Author-reported runs in arXiv:2612.04351v1 reached 5.4 trillion particles at 101 BP/s on Frontier (37,908 GPUs), 4.8 trillion particles at 144 BP/s on Aurora (60,236 GPUs), and 2.3 trillion particles at 135 BP/s on JUPITER (20,736 GPUs). [2]
- On Aurora, the FP32 gravity kernel achieved 976 PFLOP/s, representing nearly a 10x throughput gain over the team's prior 15 BP/s Fugaku benchmark. [1][2]
- PHEASANT uses SYCL, CUDA, HIP/hipCUB/rocPRIM tree sorting, and x86/Arm CPU hydrodynamics to run across Intel, AMD, and NVIDIA GPU supercomputers. [2][3]
- The underlying ASURA-FDPS-ML surrogate model reduced supernova-feedback computation cost by approximately 75% in the team's 2024 preprint (arXiv:2410.23346). [4]

## Timeline

- 2024-10: Hirashima et al. release arXiv:2410.23346 introducing ASURA-FDPS-ML surrogate modeling for supernova feedback (~75% cost reduction). [4]
- 2025-03: Shamrock SYCL GPU SPH framework preprint (arXiv:2503.09713) is published in the broader exascale astrophysics context. [6]
- 2025-10: Trillion-particle cosmological hydrodynamics preprint (arXiv:2510.03557) provides a comparison benchmark. [7]
- 2026-12-02: RIKEN-led team posts arXiv:2612.04351v1 presenting PHEASANT runs up to 5.4 trillion particles (Frontier) and 144 BP/s (Aurora). [1][2]

## Sources

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. published 2026-12-02. https://arxiv.org/abs/2612.04351 (checked 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. published 2026-12-02. https://arxiv.org/html/2612.04351v1 (checked 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (checked 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. published 2024-10. https://arxiv.org/abs/2410.23346 (checked 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. published 2024-10. https://arxiv.org/abs/2410.17334 (checked 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. published 2025-03. https://arxiv.org/abs/2503.09713 (checked 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. published 2025-10. https://arxiv.org/abs/2510.03557 (checked 2026-12-26; tier 2: academic or news)

## Cite this page

Mimirwiki. "PHEASANT Galaxy Simulation." Version 85c874c5, 2026-12-26. https://mimirwiki.com/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/wiki/pheasant-simulation](https://mimirwiki.com/wiki/pheasant-simulation)
