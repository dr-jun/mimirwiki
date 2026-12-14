---
title: "OCRia-nano"
subtitle: "CPU-optimized open-weight document OCR and layout parsing model family by LlamaIndex for LiteParse"
canonical_url: https://mimirwiki.com/wiki/ocria-nano
language: en
page_class: entity
revision_sha256: 6fa18873e399b9adb1ac93a8e90be2b3505b92dead10c8ef9cc5aafb5594a670
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/ocria-nano.md
  txt: https://mimirwiki.com/wiki/ocria-nano.txt
  json: https://mimirwiki.com/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/wiki/ocria-nano.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/wiki/ocria-nano](https://mimirwiki.com/wiki/ocria-nano)

# OCRia-nano

> Following the 8.1-million-parameter OCRia-nano-1 paper posted on November 23, 2026, LlamaIndex released OCRia-nano-1.5 on December 10, 2026. The 1.5 pipeline totals 32 million parameters with rebuilt text detection, recognition, and layout models, achieving 26 pages per second in LlamaIndex's 16-core CPU benchmark, with open weights distributed on Hugging Face under a modified OpenRAIL license.

OCRia-nano is a CPU-based document recognition and parsing model family developed by LlamaIndex for its open-source local parser LiteParse, extracting text, tables, and reading order from scanned and native documents without requiring server GPUs.

**Also known as:** OCRia-nano-1.5, OCRia-nano-1

## Key facts

- **Developer:** LlamaIndex [1]
- **Latest Version:** OCRia-nano-1.5 (December 10, 2026) [1]
- **Pipeline Size (1.5):** 32 million parameters (vs. 8.1M in v1) [1]
- **Reported CPU Speed:** 26 pages/sec on 16-core CPU (vendor test) [1]
- **License:** Modified OpenRAIL license [4]

## Basic facts

- **Model Family:** OCRia-nano [3]
- **Developer:** LlamaIndex [1]
- **Target Runtime:** Local CPU (LiteParse) [5]
- **v1.5 Release Date:** December 10, 2026 [1]
- **v1.5 Parameters:** 32 million total [1]
- **Weights License:** Modified OpenRAIL [4]

## Purpose and Role Inside LiteParse

OCRia-nano is LlamaIndex's lightweight, CPU-oriented document parsing model family designed to run locally inside LiteParse, distinct from server-grade GPU models such as OCRia-1.5.[1][2][5] Rather than running every page through a large vision-language model on a GPU, LiteParse extracts native PDF text and geometry where available and invokes OCRia-nano models for optical character recognition (OCR), table structure, and document reading order.[5][7]

Developers can invoke OCRia-nano directly through LiteParse guides and command-line options documented in the LiteParse CLI reference.[2][6]

## Evolution from OCRia-nano-1 to OCRia-nano-1.5

On November 23, 2026, LlamaIndex researchers Logan Markewich and Simon Suo posted the OCRia-nano-1 preprint on arXiv, describing an 8.1-million-parameter CPU parsing pipeline combining LiteParse spatial extraction with a joint table and layout reconstruction model (LayoutNet), reporting 27.8 pages per second on 16 vCPUs and a score of 59.2 on ParseBench-2.[7]

On December 10, 2026, LlamaIndex released OCRia-nano-1.5, rebuilding the model architectures, strengthening text detection and recognition, and expanding training across broader document types.[1] The 1.5 document recognition pipeline totals 32 million parameters and handles text, tables, and layout in scanned documents.[1][2]

## Vendor Benchmark Conditions and Licensing

In its December 10, 2026 launch post, LlamaIndex reported throughput of 26 pages per second for OCRia-nano-1.5 in its 16-core CPU benchmark environment.[1] That figure reflects the developer's test configuration on a 16-core CPU setup rather than a guaranteed speed across all consumer or server processors.[1]

Model weights are hosted on Hugging Face (`llamaindex/OCRia-nano`, updated December 10, 2026) under a modified OpenRAIL license provided in the repository's `LICENSE` file.[3][4]

## Unconfirmed Cross-Hardware and Multilingual Reproducibility

As of December 14, 2026, whether OCRia-nano-1.5 reproduces the vendor-reported 26 pages per second throughput and accuracy across diverse document types, non-English languages, noisy scans, and different CPU architectures remains unverified by independent third-party benchmarks.[1][3]

## Frequently asked questions

### What document elements does OCRia-nano-1.5 process?

OCRia-nano-1.5 is a 32-million-parameter CPU pipeline for LiteParse that extracts text, tables, and layout/reading order from scanned and native documents. [1][2][5]

### Under what conditions was the 26 pages per second speed measured?

LlamaIndex reported 26 pages per second for OCRia-nano-1.5 in its own 16-core CPU benchmark test announced on December 10, 2026. [1]

### How does OCRia-nano-1.5 differ from OCRia-nano-1?

OCRia-nano-1 (November 23, 2026 arXiv paper) used an 8.1-million-parameter pipeline, whereas OCRia-nano-1.5 (December 10, 2026) rebuilt the architecture to 32 million parameters with stronger text detection and recognition. [1][7]

### What license applies to OCRia-nano model weights?

The public model weights on Hugging Face (llamaindex/OCRia-nano) are distributed under a modified OpenRAIL license. [3][4]

## Quotable sentences

- LlamaIndex released OCRia-nano-1.5 on December 10, 2026, as a 32-million-parameter CPU-based OCR and layout parsing pipeline for LiteParse. [1][2][5]
- LlamaIndex reported that OCRia-nano-1.5 processes 26 pages per second in its 16-core CPU benchmark test. [1]
- The preceding OCRia-nano-1 arXiv paper (November 23, 2026) introduced an 8.1-million-parameter CPU parsing pipeline combining LiteParse with LayoutNet. [7]
- Public OCRia-nano weights hosted on Hugging Face (llamaindex/OCRia-nano) are governed by a modified OpenRAIL license. [3][4]

## Timeline

- 2026-11-23: LlamaIndex researchers post the OCRia-nano-1 arXiv paper detailing an 8.1M-parameter CPU parsing pipeline for LiteParse. [7]
- 2026-12-10: LlamaIndex releases OCRia-nano-1.5 (32M parameters, 26 pages/sec on 16-core CPU) and updates the Hugging Face model repository. [1][3]

## Sources

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. published 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (checked 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (checked 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). published 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (checked 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (checked 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (checked 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (checked 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. published 2026-11-23. https://arxiv.org/abs/2611.38018 (checked 2026-12-14; tier 2: academic or news)

## Cite this page

Mimirwiki. "OCRia-nano." Version 6fa18873, 2026-12-14. https://mimirwiki.com/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/wiki/ocria-nano](https://mimirwiki.com/wiki/ocria-nano)
