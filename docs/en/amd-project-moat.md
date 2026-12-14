---
title: "AMD Project MOAT"
subtitle: "AMD open-source initiative using coding agents to port CUDA GPU repositories to HIP and ROCm"
canonical_url: https://mimirwiki.com/wiki/amd-project-moat
language: en
page_class: entity
revision_sha256: 0749d359e99de6370dca30ecb242ba9020838c7ba6b49e4ef6bd833f0cd9167b
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/wiki/amd-project-moat.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/wiki/amd-project-moat](https://mimirwiki.com/wiki/amd-project-moat)

# AMD Project MOAT

> In a December 11, 2026 technical blog post reporting results as of November 30, 2026, AMD stated that Project MOAT screened 587 candidate repositories, adopted 179 into the AMD-Ecosystem GitHub organization, built and passed test suites on AMD GPUs for 127 ports, opened 119 upstream pull requests, and had 38 pull requests merged or landed upstream (including Meta's FAISS and NVIDIA's barney and cuBQL).

AMD Project MOAT is an open-source software porting initiative and tooling framework (`AMD-Ecosystem/moat`) created by AMD that orchestrates coding agents to port open-source CUDA GPU software repositories to AMD's HIP and ROCm stack.

**Also known as:** Project MOAT, AMD-Ecosystem/moat

## Key facts

- **Developer:** AMD (ROCm / AMD-Ecosystem) [1]
- **Announcement Date:** December 11, 2026 (data as of Nov 30) [1]
- **Adopted & Ported Repos:** 179 adopted; 127 passing GPU tests [1]
- **Upstream PRs:** 119 opened; 38 merged or landed [1]
- **Target Software Stack:** HIP and AMD ROCm [2]

## Basic facts

- **Project Name:** AMD Project MOAT [1]
- **Organization:** AMD (AMD-Ecosystem) [1]
- **Target Stack:** HIP / ROCm [2]
- **Agents Used:** Off-the-shelf coding agents (Claude Code, Codex) [1]
- **GPU-Tested Ports:** 127 of 179 adopted repos (as of Nov 30, 2026) [1]
- **Upstream Merged PRs:** 38 of 119 opened (as of Nov 30, 2026) [1]

## How Project MOAT Uses HIP, HIPIFY, and Coding Agents

AMD Project MOAT (`AMD-Ecosystem/moat`) is open-source orchestration tooling designed to drive off-the-shelf coding agents such as Claude Code or Codex while tracking per-repository porting state so work can resume across machines.[1] It builds on AMD's Heterogeneous-Compute Interface for Portability (HIP), HIPIFY translation utilities, and the ROCm programming stack, which allow C++ GPU code written for CUDA to target AMD GPUs alongside NVIDIA hardware.[2][3][4][5][6]

Beyond code translation, AMD reported recording 93 runtime fault patterns (among more than 330 entries) into an open AMD AI skill to guide future human and agent porters.[1]

## Distinguishing Port Completion, Hardware Testing, and Upstream Merges

AMD's December 11, 2026 report (reflecting counts as of November 30, 2026) separates distinct milestones in GPU software porting rather than treating them as equivalent.[1] Out of 587 candidate repositories screened, AMD adopted and forked 179 into the AMD-Ecosystem GitHub organization.[1]

From those 179 projects, 127 ports built and passed their own test suites on AMD GPUs (including 105 passing across both AMD wavefront widths and Windows).[1] Next, AMD opened 119 pull requests to upstream maintainers, of which 38 had been merged or landed as of the report date, including Meta's FAISS and NVIDIA's barney and cuBQL.[1]

## Token Cost and Upstream Bug Discovery

AMD disclosed that the porting campaign consumed approximately 111 million agent tokens and encountered 1,992 failed builds during automated iteration.[1] The testing process uncovered at least 70 latent bugs in ported open-source projects, 45 issues filed against ROCm and AMD GPU libraries, and 8 compiler bugs in LLVM.[1]

## Unconfirmed Long-Term Maintenance and Workload Performance

As of December 14, 2026, long-term upstream maintenance of merged ports by external repository owners, acceptance outcomes for remaining open pull requests, and independent workload-specific performance and compatibility benchmarks across all ported repositories remain unverified.[1]

## Frequently asked questions

### What is the difference between a completed port, passing GPU tests, and an upstream merge in Project MOAT?

Adoption means forking a repo into AMD-Ecosystem (179); hardware testing means building and passing its test suite on AMD GPUs (127); upstream merging means the original project's maintainers accepted the pull request (38 of 119 opened). [1]

### What software stack does Project MOAT port CUDA code into?

Project MOAT ports CUDA repositories to AMD's HIP (Heterogeneous-Compute Interface for Portability) and ROCm software stack, complementing tools like HIPIFY. [2][3][4][5]

### Which coding agents did AMD use in Project MOAT?

AMD stated that MOAT is open-source tooling in AMD-Ecosystem/moat that drives off-the-shelf coding agents such as Claude Code or Codex while recording project state. [1]

### What bugs were uncovered during AMD's Project MOAT porting effort?

AMD reported finding at least 70 latent bugs in ported projects, filing 45 issues against ROCm and AMD GPU libraries, and identifying 8 LLVM compiler bugs. [1]

## Quotable sentences

- On December 11, 2026, AMD reported that Project MOAT screened 587 CUDA repositories, adopted 179 into AMD-Ecosystem, and achieved 127 ports passing their own test suites on AMD GPUs as of November 30, 2026. [1]
- AMD opened 119 upstream pull requests through Project MOAT, with 38 merged or landed as of November 30, 2026, including Meta's FAISS and NVIDIA's barney and cuBQL. [1]
- Project MOAT uses open-source orchestration tooling (AMD-Ecosystem/moat) to drive coding agents such as Claude Code or Codex when porting CUDA code to AMD HIP and ROCm. [1][2][5]
- AMD reported that Project MOAT used about 111 million agent tokens, encountered 1,992 failed builds, and uncovered at least 70 latent project bugs, 45 ROCm/library issues, and 8 LLVM compiler bugs. [1]

## Timeline

- 2026-11-21: AMD publishes updated ROCm Programming Guide documentation for HIP/ROCm GPU development. [6]
- 2026-11-30: Cut-off date for Project MOAT metrics: 179 repos adopted, 127 passing AMD GPU tests, 119 upstream PRs opened, 38 merged. [1]
- 2026-12-11: AMD publicly announces Project MOAT results on the official ROCm blog. [1]

## Sources

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. published 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (checked 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (checked 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (checked 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (checked 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (checked 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. published 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (checked 2026-12-14; tier 3: official site)

## Cite this page

Mimirwiki. "AMD Project MOAT." Version 0749d359, 2026-12-14. https://mimirwiki.com/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/wiki/amd-project-moat](https://mimirwiki.com/wiki/amd-project-moat)
