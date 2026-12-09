---
title: "FLUNG 8B"
subtitle: "Language flow model by Black Forest Labs generating text via iterative parallel denoising of 128-token blocks"
canonical_url: https://mimirwiki.com/wiki/flung-8b
language: en
page_class: entity
revision_sha256: 1d0a0eb69819dfcabe964198d70510d7c5984c7a100a921df0801a29b61e6a86
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/flung-8b.md
  txt: https://mimirwiki.com/wiki/flung-8b.txt
  json: https://mimirwiki.com/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/wiki/flung-8b.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/wiki/flung-8b](https://mimirwiki.com/wiki/flung-8b)

# FLUNG 8B

> FLUNG 8B is an open-weight language flow model trained from scratch by Black Forest Labs on roughly 1 trillion open-source text tokens and released under CC-BY-NC-4.0 on December 3, 2026. Unlike autoregressive models that emit one token per forward pass, FLUNG 8B denoises 128-token blocks in parallel, reaching 2 to 4 tokens per forward pass (and up to 6.5 with early stopping) in developer benchmarks.

FLUNG 8B (short for FLUx + laNGuage) is a language flow model developed by Germany's Black Forest Labs and released on December 3, 2026 that generates text by iteratively refining blocks of 128 tokens in parallel using variational flow matching.

**Also known as:** FLUNG, Black Forest Labs FLUNG 8B

## Key facts

- **Developer:** Black Forest Labs (Germany) [1]
- **Release Date:** 2026-12-03 (arXiv:2612.06003) (as of 2026-12-08) [4]
- **Training Method:** Variational flow matching (~1T open tokens) [4]
- **Block Size & Speed:** 128-token blocks; up to 6.5 tok/fwd (with ES) (as of 2026-12-03) [1]
- **License:** CC-BY-NC-4.0 (non-commercial) (as of 2026-12-08) [6]

## Basic facts

- **Developer:** Black Forest Labs [1]
- **Release Date:** 2026-12-03 [1]
- **Model Type:** Language flow model (variational flow matching) [4]
- **Training Data:** ~1 trillion tokens (open-source data only) [4]
- **Block Size:** 128 tokens [1]
- **Parallel Throughput:** 2-4 tok/fwd (4.8-6.5 with early stopping) [1]
- **License:** CC-BY-NC-4.0 [6]
- **Preprint / Weights:** arXiv:2612.06003 / Hugging Face [2]

## How FLUNG 8B Differs from Autoregressive Language Models

Standard autoregressive large language models generate text sequentially, emitting a single token per forward pass of the neural network.[1] FLUNG 8B (FLUx + laNGuage), introduced by Black Forest Labs on December 3, 2026 alongside preprint `arXiv:2612.06003`, instead trains a language flow model from scratch using variational flow matching on roughly 1 trillion tokens of open-source text.[1][4]

During generation, FLUNG 8B iteratively denoises blocks of 128 tokens in parallel rather than predicting one token at a time.[1] Black Forest Labs reports that in a controlled 1B-parameter comparison using identical data, tokenizer, and compute budget, the flow model retained quality under parallel decoding better than discrete diffusion baselines.[1][4]

## Developer Benchmarks and Tokens per Forward Pass

In Black Forest Labs' evaluation, tokens per forward pass (tok/fwd) measures how many output tokens are produced on average per neural network pass across a 128-token block (where autoregressive models produce 1 tok/fwd).[1] At 64 denoising steps per 128-token block, FLUNG 8B generates about 2 tok/fwd, rising to about 4 tok/fwd at 32 steps; enabling early stopping once a block's readout stabilizes increases this to 4.8 tok/fwd (at 64 max steps) and up to 6.5 tok/fwd (at 32 max steps), while distillation reduced forward passes by up to 13x relative to the full teacher model.[1][4]

Across math, coding, and instruction-following benchmarks, Black Forest Labs reports that FLUNG 8B matches or exceeds prior open-source discrete diffusion models (matching or leading iLLaDA 8B on GSM8K and coding while trailing on MATH, and matching LLaDA and Dream on MT-Bench while lagging LLaDA 1.5 and iLLaDA 8B).[1]

## Published Weights, Configuration, and License Terms

Black Forest Labs released FLUNG 8B weights, model configuration (`config.json`), and usage documentation on Hugging Face (`black-forest-labs/flung-8b`) on December 3-4, 2026.[2][3][5] The weights are distributed under the Creative Commons Attribution-NonCommercial 4.0 International (`cc-by-nc-4.0`) license, permitting research and non-commercial use rather than unrestricted commercial deployment.[2][6]

## Unconfirmed Independent Benchmarks

As of December 8, 2026, independent third-party evaluations of FLUNG 8B output quality, real-world wall-clock latency and serving cost on standard hardware, and practical trade-offs versus optimized autoregressive models remain unconfirmed beyond Black Forest Labs' paper and blog post.[1][4]

## Frequently asked questions

### How does FLUNG 8B differ from autoregressive language models?

Autoregressive models emit one token per forward pass sequentially, whereas FLUNG 8B is a language flow model trained with variational flow matching that denoises 128-token blocks in parallel over multiple steps. [1][4]

### What does tokens per forward pass (tok/fwd) measure in FLUNG 8B?

Tokens per forward pass measures the average number of tokens generated per neural network pass. In developer tests, FLUNG 8B generates 2 tok/fwd at 64 steps per 128-token block, 4 at 32 steps, and up to 6.5 tok/fwd with early stopping. [1]

### Can FLUNG 8B weights be used commercially?

No. The published Hugging Face repository licenses FLUNG 8B weights under CC-BY-NC-4.0, which restricts use to non-commercial purposes. [2][6]

### Was FLUNG 8B warm-started from an autoregressive model?

No. Black Forest Labs states that FLUNG 8B was trained from scratch using variational flow matching on roughly 1 trillion tokens of open-source data only. [1][4]

## Quotable sentences

- Black Forest Labs released FLUNG 8B and technical preprint arXiv:2612.06003 on December 3, 2026. [1][4]
- FLUNG 8B is trained from scratch with variational flow matching on roughly 1 trillion tokens of open-source text data. [4]
- FLUNG 8B denoises 128-token blocks in parallel, reaching 2 tok/fwd at 64 steps, 4 tok/fwd at 32 steps, and up to 6.5 tok/fwd with early stopping in developer experiments. [1]
- Black Forest Labs reports that distilling FLUNG reduces forward passes by up to 13x compared with the full model. [1][4]
- FLUNG 8B weights on Hugging Face are distributed under the non-commercial CC-BY-NC-4.0 license. [2][6]

## Timeline

- 2026-12-03: Black Forest Labs announces FLUNG 8B and posts technical preprint arXiv:2612.06003. [1][4]
- 2026-12-04: Model weights, config.json, and CC-BY-NC-4.0 license files are published on Hugging Face (black-forest-labs/flung-8b). [3][5][6]

## Sources

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. published 2026-12-03. https://bfl.ai/research/flung (checked 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). published 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (checked 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). published 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (checked 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). published 2026-12-03. https://arxiv.org/abs/2612.06003 (checked 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). published 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (checked 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). published 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (checked 2026-12-08; tier 3: official site)

## Cite this page

Mimirwiki. "FLUNG 8B." Version 1d0a0eb6, 2026-12-08. https://mimirwiki.com/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/wiki/flung-8b](https://mimirwiki.com/wiki/flung-8b)
