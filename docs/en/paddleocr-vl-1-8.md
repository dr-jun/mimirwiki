---
title: "PaddleOCR-VL-1.8"
subtitle: "Two-stage compact vision-language document parsing model by PaddlePaddle"
canonical_url: https://mimirwiki.com/wiki/paddleocr-vl-1-8
language: en
page_class: entity
revision_sha256: 103640a86e45e158efc4b8532d599bd19dee3c6f64387050b32a279cb28617f0
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/wiki/paddleocr-vl-1-8.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/wiki/paddleocr-vl-1-8](https://mimirwiki.com/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8 is an Apache-2.0 open-source document parsing model released by the PaddlePaddle team in December 2026 as the default pipeline in PaddleOCR 3.8.0. Using a two-stage design combining PP-DocLayoutV4 layout analysis and a 0.9B vision-language recognizer, it targets photographed or deformed pages, rare characters, and Chinese ethnic-minority scripts.

PaddleOCR-VL-1.8 is a compact vision-language document parsing system released by the PaddlePaddle team in December 2026 that extracts structured text, tables, formulas, and reading order from images and PDFs. It pairs a new layout analysis model, PP-DocLayoutV4, with a 0.9B-parameter vision-language region recognition model and serves as the default document parsing pipeline in PaddleOCR 3.8.0.

**Also known as:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## Key facts

- **Developer:** PaddlePaddle team [1]
- **Release date:** 2026-12-03 (v3.8.0) [6]
- **Recognizer size:** 0.9B parameters [1]
- **License:** Apache-2.0 (as of 2026-12-07) [3]

## Basic facts

- **Developer:** PaddlePaddle team (Cheng Cui et al.) [2]
- **Technical report:** arXiv:2612.04209 (2026-12-02) [2]
- **Software release:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **Layout model:** PP-DocLayoutV4 [2]
- **Recognition model:** 0.9B vision-language model [1]
- **License:** Apache-2.0 (as of 2026-12-07) [3]
- **Throughput (A100):** 4.34 pages/s (developer report) (as of 2026-12-04) [1]
- **Python requirement:** Python 3.9+ and PaddleX 3.8.x (as of 2026-12-03) [6]

## PaddleOCR-VL-1.8 two-stage architecture and PP-DocLayoutV4

PaddleOCR-VL-1.8 retains the PaddleOCR-VL series' two-stage architecture separating layout analysis from region-level recognition.[1][2] Rather than feeding an entire dense page into a large end-to-end multimodal model, the first stage localizes regions and determines reading order so the 0.9B vision-language recognizer reads one cropped element at a time.[1]

In the first stage, PaddleOCR-VL-1.8 introduces PP-DocLayoutV4, which predicts quadrilateral bounding boxes, estimates page geometry for optional deformation rectification, and orders layout elements by jointly modeling successor and precedence relations in one forward pass.[2][6] Across multi-page documents, the pipeline supports cross-page table merging, heading hierarchy reconstruction, and paragraph reconnection.[6]

## PaddleOCR-VL-1.8 long-tail recognition and script coverage

PaddleOCR-VL-1.8 targets failure modes that persist on real-world scans and photographs, including rare Chinese characters, ethnic-minority scripts, ancient books, complex tables, and mathematical formulas.[1][2] According to the technical report (arXiv:2612.04209), the development team rebuilt the recognition training data using decontaminated mining, consensus labeling, targeted synthesis, and error-driven iteration.[2]

In the PaddleOCR v3.8.0 release notes, the team reports that rare Chinese character accuracy improved from 47.92% to 98.91%.[6] On CMLOCRBench, which covers eight Chinese ethnic-minority scripts, PaddleOCR-VL-1.8 reaches 0.868 (1-CER, or 86.8% average accuracy) and adds native support for traditional Mongolian and Liangshan Standard Yi.[2][6]

## PaddleOCR-VL-1.8 developer benchmarks and inference throughput

PaddleOCR-VL-1.8 was evaluated by the PaddlePaddle team across four public document parsing benchmarks, where it achieved a four-benchmark mean score of 93.58, the highest overall score among the specialized OCR models and general-purpose multimodal models tested by the authors.[1][2]

| Benchmark | Developer-reported score |
| --- | --- |
| OmniDocBench v1.6 | 97.44 |
| Real5-OmniDocBench | 94.67 |
| Wild-OmniDocBench | 91.18 |
| MDPBench (17 languages) | 91.02 |

For serving speed, the PaddlePaddle team reports parsing throughput of 4.34 pages per second on a single NVIDIA A100 GPU at high concurrency.[1] All benchmark scores and speed measurements are developer-reported figures; independent third-party reproduction and performance across varying scan qualities, languages, and hardware configurations remain outside the release documentation.[1][2]

## PaddleOCR-VL-1.8 deployment and PaddleOCR 3.8.0 integration

PaddleOCR-VL-1.8 became the default document parsing pipeline in PaddleOCR v3.8.0, released on December 3, 2026 under the Apache-2.0 license.[3][5][6] Running the pipeline requires Python 3.9 or later and PaddleX 3.8.x.[6]

According to the release notes and documentation, deployment options include local inference, region recognition with Transformers, online and offline Docker images for standard NVIDIA and SM120 GPUs sharing vLLM 0.19.0 server images, and high-stability serving (HPS) using matching PaddleX 3.8 images and SDK.[4][5][6]

## Frequently asked questions

### What is PaddleOCR-VL-1.8?

PaddleOCR-VL-1.8 is a two-stage vision-language document parsing system released by the PaddlePaddle team in December 2026. It combines the PP-DocLayoutV4 layout analyzer with a 0.9B vision-language recognition model and is the default document parsing pipeline in PaddleOCR 3.8.0. [1][2][6]

### Why does PaddleOCR-VL-1.8 separate layout analysis from text recognition?

Separating layout analysis from recognition lets PP-DocLayoutV4 handle quadrilateral localization, reading order, and optional page-geometry rectification in one pass, while the compact 0.9B vision-language recognizer focuses on one cropped region at a time. [1][2][6]

### What benchmark scores did the developers report for PaddleOCR-VL-1.8?

The PaddlePaddle team reported scores of 97.44 on OmniDocBench v1.6, 94.67 on Real5-OmniDocBench, 91.18 on Wild-OmniDocBench, and 91.02 on the 17-language MDPBench (mean 93.58), along with 4.34 pages/s throughput on a single A100 GPU. [1][2]

### What new scripts and long-tail improvements were added in PaddleOCR-VL-1.8?

The developers report rare Chinese character accuracy rising from 47.92% to 98.91%, an average accuracy of 86.8% (0.868 1-CER) across eight Chinese ethnic-minority scripts on CMLOCRBench, and native support for traditional Mongolian and Liangshan Standard Yi. [2][6]

## Quotable sentences

- PaddleOCR-VL-1.8 combines the PP-DocLayoutV4 layout model with a 0.9B vision-language recognition model in a two-stage document parsing pipeline. [1][2]
- PaddleOCR-VL-1.8 became the default document parsing pipeline in PaddleOCR v3.8.0, released on December 3, 2026. [5][6]
- In developer evaluations, PaddleOCR-VL-1.8 scored 97.44 on OmniDocBench v1.6, 94.67 on Real5-OmniDocBench, 91.18 on Wild-OmniDocBench, and 91.02 on MDPBench. [1][2]
- The PaddlePaddle team reports parsing throughput of 4.34 pages per second for PaddleOCR-VL-1.8 on a single NVIDIA A100 GPU. [1]
- PaddleOCR-VL-1.8 reaches 0.868 (1-CER) on CMLOCRBench across eight Chinese ethnic-minority scripts and natively supports traditional Mongolian and Liangshan Standard Yi. [2][6]

## Timeline

- 2026-12-02: The PaddlePaddle team posts the PaddleOCR-VL-1.8 technical report on arXiv (arXiv:2612.04209). [2]
- 2026-12-03: PaddleOCR v3.8.0 is released on GitHub with PaddleOCR-VL-1.8 and PP-DocLayoutV4 as the default document parsing pipeline. [6][5]
- 2026-12-04: The PaddlePaddle team publishes the PaddleOCR-VL-1.8 release article on Hugging Face. [1]
- 2026-12-06: The PaddlePaddle/PaddleOCR-VL-1.8 model card is updated on Hugging Face under the Apache-2.0 license. [3]

## Sources

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). published 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (checked 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). published 2026-12-02. https://arxiv.org/abs/2612.04209 (checked 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). published 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (checked 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (checked 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (checked 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). published 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (checked 2026-12-07; tier 3: official site)

## Cite this page

Mimirwiki. "PaddleOCR-VL-1.8." Version 103640a8, 2026-12-07. https://mimirwiki.com/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/wiki/paddleocr-vl-1-8](https://mimirwiki.com/wiki/paddleocr-vl-1-8)
