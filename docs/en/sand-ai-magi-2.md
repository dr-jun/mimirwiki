---
title: "MAGI-2"
subtitle: "Sand AI's open-weight model for video with sound"
canonical_url: https://mimirwiki.com/wiki/sand-ai-magi-2
language: en
page_class: entity
revision_sha256: 96e4f729eb45ffa0c3a632386d15b826e79a6722689b5f6656a86feeb2678240
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/wiki/sand-ai-magi-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
  ja: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
  zh: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
  es: https://mimirwiki.com/es/wiki/sand-ai-magi-2
  de: https://mimirwiki.com/de/wiki/sand-ai-magi-2
  fr: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
  pt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  it: https://mimirwiki.com/it/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/wiki/sand-ai-magi-2](https://mimirwiki.com/wiki/sand-ai-magi-2)

# MAGI-2

> MAGI-2 is an open-weight AI model from Sand AI that generates video and stereo audio together from text or reference media, licensed free for non-commercial use only. Commercial use, which includes any use by a for-profit organization, needs a written license from Sand AI regardless of size or revenue. The released weights generate 540p or 720p video with 44.1 kHz stereo sound using 482 billion total parameters and about 27 billion active parameters per token. Running the 965 GB model with the default code takes eight GPUs with about 240 GB of memory each. The separate tool vLLM-Omni can run it on eight 80 GB GPUs.

MAGI-2 is an AI model that generates video and synchronized sound in a single pass from text or media prompts. Sand AI released MAGI-2 as an open-weight model, meaning anyone can download its model weight files.

**Also known as:** Sand AI MAGI-2, sand-ai/MAGI-2

## Key facts

- **Developer:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Parameters (open weights):** 482B total, about 27B active per token [1]
- **Open-weight output:** 540p or 720p video (25 or 12.5 fps) + 44.1 kHz stereo audio [1]
- **File size:** 965 GB for the model plus 56 GB for the Qwen3.5-27B text encoder [1]
- **Default GPU requirement:** 8 GPUs with ~240 GB memory each (~195 GB to ~233 GB peak) [2]
- **License:** MAGI Model Community License v1.0 (non-commercial only without contract) [3]

## Basic facts

- **Model name:** MAGI-2 [1]
- **Developer:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Announcement date:** November 24, 2026 [4]
- **Open-weight release:** December 29, 2026 [1]
- **Parameters (released):** 482B total, ~27B active per token [1]
- **Architecture:** 40-layer mixture-of-experts diffusion transformer [1]
- **Open-weight output:** 540p or 720p (25 or 12.5 fps), stereo 44.1 kHz audio [1]
- **Main model files:** 965 GB (bf16) + Qwen3.5-27B (56 GB) and VAEs [1]
- **Default hardware:** 8 GPUs with ~240 GB memory each [2]
- **Alternative runtime:** vLLM-Omni (0.34.0+) supports eight 80 GB H100 GPUs via FP8 [8]
- **License:** MAGI Model Community License v1.0 (Dec 29, 2026) [3]
- **Predecessor:** MAGI-1 (Apache 2.0), MAGI-2 Preview (114B, Aug 2026) [4]

## What MAGI-2 is

MAGI-2 is an AI model developed by Sand AI that generates video and synchronized stereo audio together in one pass.[1][2] On December 29, 2026, Sand AI published the model files on Hugging Face and the code that runs them on GitHub.[1][2]

Users can give MAGI-2 text alone, text plus a starting image, or text with reference images, video clips, and audio.[1] The model handles video, sound, and text together on one shared timeline.[1]

The version that Sand AI announced on November 24, 2026 differs from the files it released in December.[1][4]

- **Announced version:** It has 480 billion parameters, with about 28 billion active, and makes clips of up to 30 seconds at 1080p and 25 fps.[4][9] It accepts up to 20 reference files: 10 images, 5 videos, and 5 audio clips.[4][9] The 1080p picture comes from an extra step that enlarges the video.[4]
- **Released files:** They have 482 billion parameters, with about 27 billion active. They make 540p or 720p video directly, with no enlarging step.[1][2]

## Open-weight model specifications

The table lists the core technical specifications documented in Sand AI's Hugging Face model card and GitHub inference repository for the released MAGI-2 weights.[1][2]

| Specification | Value |
| --- | --- |
| Parameters | 482 billion total, about 27 billion active per token |
| Supported inputs | Text / text plus first-frame image / text plus reference images, video, and audio |
| Output format | 540p or 720p, 25 or 12.5 fps, 44.1 kHz stereo audio |
| Aspect ratios | 16:9, 9:16, 4:3, 3:4, 1:1, 21:9 |
| Model files | 965 GB for the model; the 56 GB Qwen3.5-27B text encoder and other parts are separate |

MAGI-2 builds each clip in 16 steps.[1] It uses a mixture-of-experts design, in which only a few of many specialist parts work on each piece of the input.[1] That is why about 27 billion of its 482 billion parameters are active at a time.[1] The video decoder (0.4 GB), video encoder (2.8 GB), and audio encoder (0.6 GB) are also separate downloads.[1]

## Hardware required to run MAGI-2

Sand AI's own code needs eight GPUs with about 240 GB of memory each.[1][2] Each GPU holds about 146 GB of the model, and memory use peaks at about 195 GB while the text is being read.[2] A 30-second 720p clip at 25 fps pushes the peak to about 233 GB.[2]

GPUs with 80 GB or 141 GB cannot hold the model this way.[1][2] The separate open-source tool vLLM-Omni (vLLM 0.34.0 or later) runs MAGI-2 on eight 80 GB NVIDIA H100 GPUs.[7][8] It stores the model in a smaller number format (FP8) and loads 32 of the 40 layers from the computer's main memory.[7][8] SGLang, another open-source tool, also supports MAGI-2.[1]

In a December 29, 2026 blog post, the vLLM team timed a 10-second 720p clip on eight NVIDIA B300 GPUs.[7] Across four precision settings, generation took roughly two minutes (111.58 to 116.05 seconds).[7] The vLLM authors noted that they timed each configuration once rather than across repeated runs.[7]

## License terms and commercial restrictions

Sand AI released MAGI-2 under its own MAGI Model Community License Agreement v1.0, dated December 29, 2026.[1][3] People and non-profit organizations may download, run, change, and share the model free of charge for non-commercial purposes.[3]

Any commercial use of MAGI-2, models derived from it, or its output needs a separate written license from Sand AI first.[3] The license counts any use by a for-profit organization as commercial, including internal testing.[1][3] There is no exemption for low revenue, few users, or small scale.[3]

The license also forbids using MAGI-2 or its output to train other AI models.[3] The earlier MAGI-1 came out under the Apache 2.0 license, which allows commercial use.[10]

## Release timeline and related MAGI versions

Sand AI previously published MAGI-1 under the Apache 2.0 license.[10] On August 5, 2026, Sand AI introduced MAGI-2 Preview with roughly 114 billion total parameters and about 6 billion active parameters.[4][5] On November 24, 2026, Sand AI announced the full MAGI-2 and said open weights would follow.[4][9]

Sand AI created the Hugging Face repository for MAGI-2 on December 20, 2026, and published the model weights, inference code, and Community License v1.0 on December 29, 2026.[1][2][3] On the same day, the vLLM team published day-zero serving support for MAGI-2 in vLLM-Omni.[7]

On its homepage, Sand AI also highlights a newer model named MAGI-2.5 that users can try on VidMuse.[6] Sand AI says MAGI-2.5 generates up to 30 seconds of 1080p video with sound in one pass.[6]

## Frequently asked questions

### What is MAGI-2?

MAGI-2 is an open-weight AI model from Sand AI that creates video and synchronized stereo audio together in one pass from text or reference media. Sand AI released the 482-billion-parameter open weights on Hugging Face on December 29, 2026. [1][2]

### Can I use MAGI-2 commercially?

Only with a separate written license from Sand AI. The MAGI Model Community License v1.0 allows free use for non-commercial purposes, and it counts any use by a for-profit organization as commercial, even internal testing. The rule applies regardless of revenue or number of users. [1][3]

### What hardware does MAGI-2 need?

Sand AI's own code needs eight GPUs with about 240 GB of memory each. Memory use peaks at about 195 GB, or 233 GB for a 30-second 720p clip. With vLLM-Omni, MAGI-2 also runs on eight 80 GB H100 GPUs. [2][7][8]

### What resolution does MAGI-2 produce?

The released MAGI-2 files make 540p or 720p video directly, at 25 or 12.5 frames per second. The version that Sand AI announced in November 2026 makes clips of up to 30 seconds at 1080p, using an extra step that enlarges the video. [1][4][9]

### Does MAGI-2 create sound?

Yes. MAGI-2 generates 44.1 kHz stereo audio together with the video in a single pass, and it handles both on one shared timeline. [1][2]

### How is MAGI-2 different from MAGI-1?

MAGI-2 generates synchronized stereo audio alongside video in a 482-billion-parameter mixture-of-experts model, and it uses the non-commercial MAGI Model Community License v1.0. By comparison, Sand AI released MAGI-1 under the Apache 2.0 license, which permitted commercial use. [1][3][10]

## Quotable sentences

- Sand AI released the open-weight MAGI-2 audio-video model on Hugging Face and GitHub on December 29, 2026. [1][2]
- The released MAGI-2 checkpoint has 482 billion total parameters (about 27 billion active per token) and outputs 540p or 720p video with 44.1 kHz stereo audio. [1]
- The MAGI-2 version that Sand AI announced on November 24, 2026 has 480 billion parameters (about 28 billion active), makes clips of up to 30 seconds at an enlarged 1080p, and accepts up to 20 reference files. [4][9]
- Running MAGI-2 with Sand AI's default bf16 code requires eight GPUs with about 240 GB memory each and downloads 965 GB of main weights plus a 56 GB Qwen3.5-27B text encoder. [1][2]
- vLLM-Omni (vLLM 0.34.0+) supports MAGI-2 on eight 80 GB H100 GPUs using FP8 precision and host offloading of 32 of 40 layers, and single-run B300 tests generated 10-second 720p clips in 111.58 to 116.05 seconds. [7][8]
- Under the MAGI Model Community License v1.0, MAGI-2 is free for non-commercial use only, requires a written contract for any commercial use regardless of scale, and forbids training other AI models on its outputs. [3]
- Sand AI previously released MAGI-1 under Apache 2.0, launched the 114B MAGI-2 Preview on August 5, 2026, and advertises MAGI-2.5 on its homepage for hosted access on VidMuse. [4][5][6][10]

## Timeline

- 2026-08-05: Sand AI introduced MAGI-2 Preview with roughly 114 billion total parameters and about 6 billion active parameters. [4][5]
- 2026-11-24: Sand AI announced the full 480-billion-parameter MAGI-2 and said open weights would follow. [4][9]
- 2026-12-20: Sand AI created the sand-ai/MAGI-2 repository on Hugging Face. [1]
- 2026-12-29: Sand AI released the 482B open-weight MAGI-2 checkpoint under Community License v1.0 alongside day-zero vLLM-Omni support. [1][3][7]

## Sources

1. sand-ai/MAGI-2. Hugging Face. published 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (checked 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (checked 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. published 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (checked 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. published 2026-11-24. https://sand.ai/blog/magi-2/ (checked 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (checked 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (checked 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. published 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (checked 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (checked 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. published 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (checked 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (checked 2026-12-29; tier 3: official site)

## Cite this page

Mimirwiki. "MAGI-2." Version 96e4f729, 2026-12-29. https://mimirwiki.com/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/wiki/sand-ai-magi-2](https://mimirwiki.com/wiki/sand-ai-magi-2)
