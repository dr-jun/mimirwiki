---
title: "MiniCPM-o 5.5"
subtitle: "Open AI model that listens, watches and talks at the same time"
canonical_url: https://mimirwiki.com/wiki/minicpm-o-5-5
language: en
page_class: entity
revision_sha256: a05d841eb64fe9a3b44a9cebbeb184d289662f3205d71fd90e4b3a850b33f200
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/wiki/minicpm-o-5-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/wiki/minicpm-o-5-5](https://mimirwiki.com/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5 is an open AI model that listens and speaks at the same time, with free Apache 2.0 model weights released on December 29, 2026. MiniCPM-o 5.5 reacts immediately when a user interrupts or changes a request, and it calls tools such as search while still talking. The model holds 35 billion parameters (learned internal numbers) and activates about 3 billion at once. The developers state that MiniCPM-o 5.5 can run locally on an M4 iPad. Its official language tags list only English and Chinese.

MiniCPM-o 5.5 is an open AI model that processes live camera video and audio continuously while speaking and using external tools. Researchers at Tsinghua University's THUNLP group and the Chinese AI company ModelBest developed MiniCPM-o 5.5 as a new release in the MiniCPM-o series. ModelBest first opened API access on December 23, 2026, and OpenBMB released the downloadable model weights under the Apache License 2.0 on December 29, 2026.

**Also known as:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## Key facts

- **API release:** December 23, 2026 [1]
- **Model weights release:** December 29, 2026 (Hugging Face and ModelScope) [1]
- **License:** Apache License 2.0 (free code and model weights) [2]
- **Model size:** 35 billion total parameters, about 3 billion active per step (35B-A3B MoE) [6]
- **Official language tags:** English and Chinese only (as of 2026-12-30) [2]
- **Weight formats:** BF16, GGUF, GPTQ, AWQ, and INT4 [2]

## Basic facts

- **Developer:** Tsinghua University THUNLP and ModelBest (OpenBMB) [6]
- **API release date:** 2026-12-23 [1]
- **Model weights release date:** 2026-12-29 [1]
- **License:** Apache License 2.0 [2]
- **Architecture:** 35B-A3B Mixture-of-Experts (MoE) [1]
- **Total parameters:** 35 billion [6]
- **Active parameters:** About 3 billion per inference step [6]
- **Context window:** 256K tokens (reported by Sina) [7]
- **Official language tags:** English, Chinese [2]
- **Published formats:** BF16, GGUF, GPTQ, AWQ, INT4 [2]
- **On-device memory target:** 7.58 GiB after optimization (down from 42.4 GiB, developer figure) [1]
- **Companion desktop app:** CPM-o Desktop (Apache 2.0) [5]

## What MiniCPM-o 5.5 is

MiniCPM-o 5.5 is an open multimodal AI model that watches live video, listens to audio, speaks, and calls external tools at the same time.[1][2] Tsinghua University's natural language processing lab (THUNLP) and the Chinese AI company ModelBest built the model under the OpenBMB project.[1][6] The developers describe MiniCPM-o 5.5 as what they call the world's first native full-duplex omni-modal agent model.[1][6]

ModelBest introduced MiniCPM-o 5.5 at its TechDay event on December 23, 2026, opening an online demo and an API for developers.[1][6] Six days later, on December 29, 2026, OpenBMB open-sourced the downloadable model weights, documentation, and deployment guides.[1] Earlier reports by Pandaily and Sina on December 24 covered the API launch before the downloadable files went public.[6][7] The table below summarizes the core specifications published on OpenBMB's GitHub, Hugging Face, and press reports as of December 30, 2026.[1][2][6]

| Item | Details |
| --- | --- |
| API release | December 23, 2026 |
| Model weights release | December 29, 2026 |
| License | Apache 2.0 |
| Size | 35 billion total parameters, about 3 billion active at once |
| Listed languages | English, Chinese |
| File formats | BF16, GGUF, GPTQ, AWQ, INT4 |

Parameters are the learned internal numbers an AI model uses to understand inputs and generate replies.[6] MiniCPM-o 5.5 uses a Mixture-of-Experts (MoE) design that stores 35 billion parameters in total while activating only about 3 billion at each step.[6][7] Sina reported that MiniCPM-o 5.5 supports a 256K-token context window, which sets how much conversation history the model can keep active.[7]

## How MiniCPM-o 5.5 listens, talks, and acts

MiniCPM-o 5.5 uses full-duplex interaction, a two-way communication mode similar to a phone call where both sides can speak and listen at once.[1][2] Earlier voice systems typically wait for a user to stop talking before processing a reply.[2][7] MiniCPM-o 5.5 keeps reading live camera frames and microphone audio even while it speaks or runs external tools.[1][2]

OpenBMB explains that MiniCPM-o 5.5 runs on a framework called OmniAgent-Flow.[1][2] OmniAgent-Flow uses time-division multiplexing (TDM), a scheduling technique that divides each second into rapid slots for video, audio, speech, reasoning, and tool calls.[1][2] Because all streams share one timeline, the model adjusts right away when a user interrupts or changes instructions.[1][2] Pandaily noted that the previous MiniCPM-o 4.5 model could watch, listen, and speak at once, while MiniCPM-o 5.5 adds live reasoning and mid-conversation tool use.[6]

Developers can also customize MiniCPM-o 5.5 through a layer called DuFlex.[1][2] DuFlex lets developers configure what the model monitors in video or screen feeds, when it stays quiet, and whether replies appear as speech or visual cards.[2][6] For longer tasks, OpenBMB released an open-source app called CPM-o Desktop.[5] CPM-o Desktop keeps MiniCPM-o 5.5 handling live conversation in the foreground while sending long tasks to the background.[1][5] Through a message bus called AgentBus, the app coordinates background coding tools such as Codex and Claude Code.[1][5]

## Running MiniCPM-o 5.5 on a device or server

OpenBMB designed MiniCPM-o 5.5 to run both on local devices and on server inference engines.[1][2] Quantization is a compression method that stores a model's numbers in smaller precision so it fits in less memory and runs faster.[2][3] OpenBMB states that its Lookahead Expert Scheduling 2.0 (LES 2.0) software and quantization optimizations cut on-device memory use by 82 percent, from 42.4 GiB to 7.58 GiB.[1][2]

OpenBMB reports that those optimizations lower P95 decision latency, the time needed for the slowest 5 percent of frame decisions, from 2.28 seconds to 0.88 seconds.[1][2] Based on these changes, OpenBMB states that MiniCPM-o 5.5 can run real-time full-duplex interaction locally on an M4 iPad.[1][2] For Apple Silicon Macs, the CPM-o Desktop repository notes a one-click local Q4_K_M setup recommending 32 GB of unified memory and about 23 GiB for download.[5] The Hugging Face GGUF repository lists compressed files such as 21.2 GB for 4-bit Q4_K_M and 36.9 GB for 8-bit Q8_0.[3] The uncompressed 16-bit F16 file is 69.4 GB.[3]

For developers running local or cloud servers, OpenBMB lists support for vLLM, vLLM-Omni, SGLang-Omni, llama.cpp, llama.cpp-omni, and Hugging Face Transformers.[1][2] On the official vLLM Supported Models page, openbmb/MiniCPM-o-5_5 appears under the MiniCPMO architecture with a text output note.[4] OpenBMB also says the model has run on Huawei Ascend, Intel, AMD, MetaX, Houmo AI, and Calculet chips since release day, with more chips supported through FlagOS.[1]

## MiniCPM-o 5.5 test scores reported by the developers

OpenBMB published benchmark scores for MiniCPM-o 5.5 on its GitHub and Hugging Face pages.[1][2] Every score in the table below was measured and reported directly by the developers, and OpenBMB describes the results as state-of-the-art among omni-modal models under 100 billion parameters.[1][2]

| Test | MiniCPM-o 5.5 | Comparison model |
| --- | --- | --- |
| Omni-StreamingEval | 76.6 | Doubao-Seed-Realtime-1.0 61.5 |
| FDB v1.5 | 86.4 | GPT-Live-1 80.1 |
| FDB v3 | 60.0 | Gemini 4 Live 59.0 |

Scores presented earlier at ModelBest's December 23 TechDay event differed slightly on two benchmarks.[6][7] Pandaily and Sina reported TechDay presentation figures of 75.1 on Omni-StreamingEval and 88.3 on FDB v1.5, alongside 60 percent on FDB v3.[6][7] Pandaily also reported developer scores of 37 on OmniLiveAct, ModelBest's own test of tool use during live streams, and 87.7 on the voice agent test tau-Voice.[6]

Sina reported additional ModelBest evaluation figures comparing MiniCPM-o 5.5 with the vision-language model MiniCPM-V 4.7 35B-A3B.[7] In those developer tests, MiniCPM-o 5.5 averaged 70.8 on vision understanding and 79.4 on language tasks.[7] ModelBest presented these results as evidence that adding live voice preserved core text and image capabilities.[7]

## MiniCPM-o 5.5 license, downloads, and language support

OpenBMB distributes MiniCPM-o 5.5 code and model weights under the Apache License 2.0.[1][2] A software license sets the legal terms for using code or model files, and Apache 2.0 allows free personal, research, and commercial use with attribution.[1][2] OpenBMB's companion CPM-o Desktop application is also published under the Apache License 2.0.[5]

Users can download MiniCPM-o 5.5 files from Hugging Face and ModelScope, while documentation and setup code live on GitHub.[1][2] OpenBMB provides five weight formats on Hugging Face and ModelScope: BF16 for full precision, plus GGUF, GPTQ, AWQ, and INT4 quantized versions.[2][3] OpenBMB also publishes an optional draft model called DSpark in BF16 format for faster text and vision decoding, noting that DSpark does not support full-duplex mode.[2]

On the official Hugging Face model card for openbmb/MiniCPM-o-5_5, the listed language metadata includes only English and Chinese.[2] Korean does not appear in the model's official language tags.[2] Separately, the CPM-o Desktop user interface ships with six built-in menu languages: Simplified Chinese, English, French, Russian, Japanese, and Korean.[5]

## Frequently asked questions

### What is MiniCPM-o 5.5?

MiniCPM-o 5.5 is an open AI model from Tsinghua University's THUNLP group and ModelBest that watches, listens, speaks, and calls tools at the same time. It uses a 35-billion-parameter Mixture-of-Experts architecture that activates about 3 billion parameters per step. [1][6]

### Is MiniCPM-o 5.5 free to use?

MiniCPM-o 5.5 model weights and code are free to download and use under the Apache License 2.0, which covers both personal and commercial use. OpenBMB open-sourced the model files on December 29, 2026, following ModelBest's December 23 API launch. [1][2]

### Where can I download MiniCPM-o 5.5?

You can download MiniCPM-o 5.5 model weights from Hugging Face under openbmb/MiniCPM-o-5_5 and openbmb/MiniCPM-o-5_5-gguf, or from ModelScope. Source code, setup guides, and API links are published in the OpenBMB/MiniCPM-o GitHub repository, and the desktop app is hosted at OpenBMB/CPM-o-Desktop. [1][2][3][5]

### Can MiniCPM-o 5.5 run on an iPad or laptop?

OpenBMB states that MiniCPM-o 5.5 runs locally in real time on an M4 iPad using LES 2.0 and quantization that cut memory to 7.58 GiB. For Apple Silicon Macs, the CPM-o Desktop repository recommends 32 GB of unified memory for its local Q4_K_M setup. [1][2][5]

### How does MiniCPM-o 5.5 compare with GPT-Live-1 and Gemini 4 Live?

In developer tests published by OpenBMB, MiniCPM-o 5.5 scored 86.4 on FDB v1.5 versus 80.1 for GPT-Live-1. In the same OpenBMB tests, MiniCPM-o 5.5 scored 60.0 on FDB v3 versus 59.0 for Gemini 4 Live, and 76.6 on Omni-StreamingEval versus 61.5 for Doubao-Seed-Realtime-1.0. [1][2]

### Does MiniCPM-o 5.5 support Korean?

The official Hugging Face model card for MiniCPM-o 5.5 lists only English and Chinese in its language tags, without listing Korean. The separate CPM-o Desktop companion app includes Korean among its six built-in interface languages. [2][5]

## Quotable sentences

- ModelBest released the MiniCPM-o 5.5 API on December 23, 2026, and OpenBMB open-sourced the downloadable model weights on December 29, 2026. [1][6]
- MiniCPM-o 5.5 was developed by Tsinghua University's THUNLP group and ModelBest and is released under the Apache License 2.0. [1][2][6]
- MiniCPM-o 5.5 uses a 35B-A3B Mixture-of-Experts architecture with 35 billion total parameters and about 3 billion active during inference. [1][6]
- OpenBMB states that on-device optimizations with LES 2.0 reduce MiniCPM-o 5.5 memory use from 42.4 GiB to 7.58 GiB and P95 decision latency from 2.28 seconds to 0.88 seconds, enabling local execution on an M4 iPad. [1][2]
- In self-reported developer benchmarks on GitHub and Hugging Face, MiniCPM-o 5.5 scored 76.6 on Omni-StreamingEval, 86.4 on FDB v1.5, and 60.0 on FDB v3. [1][2]
- OpenBMB publishes MiniCPM-o 5.5 weights in BF16, GGUF, GPTQ, AWQ, and INT4 formats on Hugging Face and ModelScope. [2][3]
- The official vLLM Supported Models page lists openbmb/MiniCPM-o-5_5 under the MiniCPMO architecture with text output support. [4]
- The Hugging Face model card for openbmb/MiniCPM-o-5_5 lists only English and Chinese in its official language metadata. [2]

## Timeline

- 2026-12-23: ModelBest unveils MiniCPM-o 5.5 at its TechDay event and opens API and online demo access. [1][6][7]
- 2026-12-24: Pandaily and Sina publish coverage of the MiniCPM-o 5.5 TechDay launch and self-reported benchmark scores. [6][7]
- 2026-12-29: OpenBMB open-sources MiniCPM-o 5.5 model weights under the Apache License 2.0 on Hugging Face and ModelScope. [1][2][5]
- 2026-12-30: CPM-o Desktop adds one-click local Q4_K_M setup for Apple Silicon Macs and LivePilot macOS computer control. [5]

## Sources

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (checked 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (checked 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (checked 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (checked 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (checked 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. published 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (checked 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. published 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (checked 2026-12-30; tier 2: academic or news)

## Cite this page

Mimirwiki. "MiniCPM-o 5.5." Version a05d841e, 2026-12-30. https://mimirwiki.com/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/wiki/minicpm-o-5-5](https://mimirwiki.com/wiki/minicpm-o-5-5)
