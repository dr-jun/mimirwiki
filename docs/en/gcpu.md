---
title: "GCPU"
subtitle: "Open-source runtime executing AI agent scheduling, virtual filesystems, and tools inside NVIDIA GPU VRAM"
canonical_url: https://mimirwiki.com/wiki/gcpu
language: en
page_class: entity
revision_sha256: 460e6f6597a2894fe51d65bbd927dd780480c62472f1679f509d4311cbfca3e7
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/gcpu.md
  txt: https://mimirwiki.com/wiki/gcpu.txt
  json: https://mimirwiki.com/wiki/gcpu.json
  jsonld: https://mimirwiki.com/wiki/gcpu.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/wiki/gcpu](https://mimirwiki.com/wiki/gcpu)

# GCPU

> Widely covered in mid-December 2026 tech media, GCPU keeps agent workspaces and tools in VRAM to avoid host-CPU round trips. Its A100 benchmarks report 80 ms TTFT at 16 users (vs. 193 ms vLLM) and 0.72 s vs. 94.0 s for 1,000 sequential tool turns. Independent analyses note the '130x faster' claim compares a persistent VRAM sandbox against spawning a fresh Linux bwrap sandbox per turn, narrows to ~3.5x on Python tasks, and lacks hardware memory encryption on A100 GPUs. Developer location and general speedups remain unconfirmed.

GCPU is an Apache 2.0 open-source experimental runtime from Generated Computers designed to run an AI model, agent scheduler, virtual filesystem, and developer tools (bash, git, python3, sqlite3) inside a single persistent CUDA graph on an NVIDIA GPU, freezing the CPU boot process after startup.

**Also known as:** Generated Computers GCPU, GCPU GPU agent OS

## Key facts

- **Project / License:** Generated Computers / Apache 2.0 (Python, CUDA, C++) [1]
- **Core Mechanism:** Persistent CUDA graph holding model, scheduler, VRAM VFS, and tools (bash/git/python3/sqlite3) [1]
- **Tested Hardware:** NVIDIA A100-SXM4-80GB (CUDA 12.8; CPU boot process paused via SIGSTOP) [2]
- **Reported A100 Benchmarks:** 80 ms vs. 193 ms TTFT (16 users); 0.72 s vs. 94.0 s (1,000 tool turns) [1]
- **Security Caveat:** Host root can read A100 workspaces; hardware MIG and CC untested [3]

## Basic facts

- **Name:** GCPU [1]
- **Developer:** Generated Computers [1]
- **License:** Apache 2.0 [1]
- **Primary Languages:** Python, CUDA, C++ [6]
- **Target Platform:** NVIDIA GPUs (primarily tested on A100-SXM4-80GB) [1]
- **Memory Overhead:** ~160 MiB per agent (plus model weights) [2]

## GPU-Resident Architecture and Execution Loop

Conventional AI agent stacks invoke the model on the GPU, then return over host memory to the CPU to run shell commands, inspect files, or execute tests before transferring outputs back to the GPU.[1][4] GCPU moves the scheduler, per-agent memory, a VRAM virtual filesystem (sbx_vfs.h), and GPU-resident versions of bash, git, python3, and sqlite3 inside a single persistent CUDA graph on an NVIDIA GPU.[1][2][6] After booting the system and loading model weights (built on a vLLM 0.32 workflow, requiring roughly 160 MiB per agent by default), the host boot process is paused via SIGSTOP while the GPU executes agent scheduling, decoding, and tool turns internally.[1][2]

## Reported Benchmarks vs. Independent Context

On an NVIDIA A100-SXM4-80GB, GCPU's README reports 80 ms time-to-first-token (TTFT) at 16 concurrent users versus 193 ms for vLLM, 37.5 ms multi-turn resume versus 58.0 ms, 0.00 CPU cores used at 2,471 tokens/s during serving, and 0.72 seconds versus 94.0 seconds for 1,000 sequential tool turns (roughly 130x faster).[1] Independent analyses published by Tokenstrom and TechMeasured on December 16 to 17, 2026 clarified that the '130x faster' headline measures sandbox startup overhead: GCPU reuses an already-open VRAM sandbox while the baseline launches a fresh Linux bwrap sandbox per command.[5][6] Tokenstrom noted that on heavier Python workloads the lead narrowed to 3.5x over 8 CPU cores, pure decoding stayed within about 1% of vLLM, and an H100 test of Qwen4-35B-A3B showed GCPU 14.9% slower than vLLM at batch 1 and 27.1% faster at batch 64.[5]

## Isolation Boundaries and Hardware Limitations

GCPU's own security documentation notes that while software checks isolate agent workspaces lexically inside the VRAM filesystem and use a bwrap/seccomp host jail when external execution is enabled, NVIDIA A100 GPUs lack hardware Confidential Computing (CC) mode and were tested with MIG disabled.[3] Consequently, root on the host machine can still read every agent's workspace even in encrypted software mode.[3][5][6] Running non-A100 GPUs requires overriding ARCH settings, consumer GPUs are not officially tested, and GCPU's token-id tool calling is coupled to Qwen3.5 and Qwen4 tokenizer formats for full in-GPU agent mode.[2][5]

## Unconfirmed Organization Details and Generalizability

As of December 18, 2026, the geographic location and corporate structure of Generated Computers, production-scale performance on general coding and enterprise workloads outside controlled scripts, and hardware-enforced isolation using NVIDIA MIG or Confidential Computing remain unconfirmed.[3][5][6]

## Frequently asked questions

### What does GCPU do differently from standard AI agent setups?

GCPU puts the model, scheduler, virtual filesystem, and versions of bash, git, python3, and sqlite3 inside a persistent CUDA graph in NVIDIA GPU VRAM, freezing the CPU boot process after startup to avoid host round trips during tool turns. [1][2]

### What does GCPU's '130x faster' benchmark actually measure?

Independent fact-checks explain it compares 1,000 sequential tool turns reusing an open VRAM sandbox (0.72 s) against spawning a fresh Linux bwrap sandbox on each turn (94.0 s). On real Python tasks the speedup drops to roughly 3.5x over 8 CPU cores. [1][5][6]

### Which GPUs and models are officially tested with GCPU?

The NVIDIA A100-SXM4-80GB is the primary fully tested card (consumer GPUs are not officially tested). Full GPU-resident tool mode relies on Qwen3.5 and Qwen4 tokenizer/tool-call formats, while other models run in chat-API-only mode. [1][2][5]

### Is GCPU hardware-isolated against a compromised host machine?

No. GCPU's security docs state that host root can read every agent's workspace on tested A100 GPUs because they lack hardware Confidential Computing, and MIG/CC hardware modes remain untested. [3][5][6]

## Quotable sentences

- GCPU is an Apache 2.0 open-source project from Generated Computers running model decoding, scheduling, a VRAM virtual filesystem, and bash/git/python3/sqlite3 tools inside a persistent CUDA graph on an NVIDIA GPU. [1][2][6]
- On an A100-SXM4-80GB, GCPU reports 80 ms vs. 193 ms TTFT at 16 users and 0.72 s vs. 94.0 s for 1,000 sequential tool turns. [1][4]
- Independent analyses clarified that the 130x figure reflects persistent-sandbox reuse vs. fresh bwrap startup, narrowing to ~3.5x on Python tasks, with H100 Qwen4-35B-A3B results trailing vLLM by 14.9% at batch 1 and leading by 27.1% at batch 64. [5][6]
- GCPU's security documentation notes that hardware MIG and Confidential Computing remain untested and that host root can read agent workspaces on A100 GPUs. [3][5][6]

## Timeline

- 2026-12-14: Technical write-up highlights GCPU's GPU-resident tool-turn architecture for coding agents. [7]
- 2026-12-16: Tom's Hardware and Tokenstrom publish coverage and benchmark fact-checks examining GCPU's 130x sandbox claim. [4][5]
- 2026-12-18: TechMeasured reviews GCPU's A100 benchmark methodology and host-root security limits. [6]

## Sources

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (checked 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (checked 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (checked 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. published 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (checked 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. published 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (checked 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. published 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (checked 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. published 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (checked 2026-12-18; tier 2: academic or news)

## Cite this page

Mimirwiki. "GCPU." Version 460e6f65, 2026-12-18. https://mimirwiki.com/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/wiki/gcpu](https://mimirwiki.com/wiki/gcpu)
