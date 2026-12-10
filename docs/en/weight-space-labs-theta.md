---
title: "Theta (Weight Space Labs)"
subtitle: "Transformer variational autoencoder family trained directly on neural network weights"
canonical_url: https://mimirwiki.com/wiki/weight-space-labs-theta
language: en
page_class: entity
revision_sha256: a29be743ab0e0b24274af0e682eb3ab3091166c1000b688c4b6e87a92b8a6475
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/wiki/weight-space-labs-theta.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/wiki/weight-space-labs-theta](https://mimirwiki.com/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta is an open-weight transformer autoencoder family (200M, 1B, and 3B parameters) released by Weight Space Labs on December 8, 2026, under the MIT License. Trained on 50,000 curated Hugging Face neural networks totaling about 170 billion 256-weight tokens, Theta compresses weights 2x into a differentiable latent space for model embedding, reconstruction, and latent-space optimization.

Theta is a family of transformer variational autoencoders developed by Weight Space Labs that encodes trained neural network weights into a compact, differentiable latent space and decodes them back into functional weights. Released on December 8, 2026, under the MIT License in 200M, 1B, and 3B sizes, Theta-3B was trained on 50,000 curated Hugging Face models.

**Also known as:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## Key facts

- **Developer:** Weight Space Labs (with Univ. of St.Gallen) [1]
- **Release date:** 2026-12-08 [1]
- **Model sizes:** Theta-200M, Theta-1B, Theta-3B [3]
- **Training dataset:** 50,000 curated Hugging Face models (~170B tokens) [1]
- **License:** MIT License [2]

## Basic facts

- **Developer:** Weight Space Labs (co-founders Damian Borth, Boris Knyazev) [4]
- **Research collaborator:** University of St.Gallen [1]
- **Release date:** 2026-12-08 [1]
- **Checkpoints:** Theta-200M, Theta-1B, Theta-3B [3]
- **Architecture:** Transformer variational autoencoder (cVAE) with LAPE [1]
- **Tokenization:** 256 weights per token; 128-d latent (2x compression) [1]
- **Training data:** 50,000 curated models (~170B weight tokens) from 3.2M+ pool [1]
- **License:** MIT License (code and checkpoints) [2]
- **Distribution:** GitHub (weightspacelabs/theta) and Hugging Face [2]

## Theta overview and weight space learning background

Theta is a family of foundation models for neural network weights released on December 8, 2026, by Weight Space Labs, a startup founded in 2026 by CEO Damian Borth (University of St.Gallen) and CTO Boris Knyazev (University of Montreal), in collaboration with researchers at the University of St.Gallen.[1][4] Weight Space Labs reported compute support from Lyceum, DCAI, and Nebius, along with funding from SPRIND's Next Frontier AI Challenge, and published the code (`wsl-theta`) and checkpoints (Theta-200M, Theta-1B, and Theta-3B) under the MIT License on GitHub and Hugging Face.[2][3][4]

Theta builds on weight space learning, a research area that treats trained model weights as a data modality.[1][4] Its direct academic predecessors include SANE (Schurholt et al., submitted to arXiv on June 14, 2024, and accepted at ICML 2024), which introduced sequential token-based hyper-representations of network weights, and a follow-up study by Falk et al. (arXiv, October 2, 2025) showing that weight encoders can be trained on heterogeneous models from public model hubs such as Hugging Face rather than laboratory-generated model zoos.[1][5][6] Those earlier papers establish the research lineage rather than independent verification of Theta's own benchmarks.[1]

## Theta architecture, weight tokenization, and LAPE

Theta uses a symmetric pre-norm transformer variational autoencoder (cVAE) architecture operating on windows of 2,048 weight tokens (524,288 weights per window).[1] Each weight matrix is sliced row by row (neuron by neuron) into 256-dimensional weight tokens, with zero-padding when a row does not fill its final token; under this scheme, a 25.6M-parameter ResNet-50 becomes roughly 100,000 tokens.[1] The encoder compresses each 256-weight token into a 128-dimensional Gaussian latent vector (a 2x compression of raw weights), and the decoder reconstructs weights back from the latent space.[1]

To handle 2,345 distinct architecture classes across its training set without hand-crafted permutation-equivariant layers, Theta pairs sinusoidal `[row, column]` indices with a language-augmented positional embedding (LAPE) that embeds each tensor's module name and shape using a text encoder.[1] A 512-dimensional text embedding of the model description also modulates every decoder block via adaptive LayerNorm (AdaLN), dropped for 10% of training samples to support unconditional decoding.[1]

## Theta training dataset and compute scale

Weight Space Labs curated Theta's training set from a November 11, 2026 snapshot of more than 3.2 million Hugging Face repositories.[1] From 934,000 models storing weights in safetensors format with parameter-count metadata, the team scored candidates across four equally weighted criteria (popularity, originality, influence, and documentation) and excluded duplicate re-uploads, quantized checkpoints, and checkpoints over 200 GB.[1]

The resulting dataset contains 50,000 curated models totaling roughly 170 billion weight tokens across four balanced domains: text, vision, vision-language (VLM), and other (including speech, audio, reinforcement learning policies, and time series), covering 55 of 57 official Hugging Face pipeline tasks with a median model size of 282 million parameters (excluding 7B-70B LLM checkpoints).[1] According to the co-founders' December 9, 2026 technical write-up on Nebius Science, each Theta backbone trained for 80,000 steps on 170 billion tokens on a single 8xH100 GPU node, with Theta-3B taking about nine and a half days in FP8.[4]

## Theta reported evaluations and documented limitations

Weight Space Labs evaluated the pretrained Theta checkpoints across three tasks: model embedding, 2x compressed weight reconstruction with refinement, and latent-space optimization.[1][3] Across the 50,000 training models, a model's nearest neighbor in Theta's latent space shared the same domain 94% of the time without labels.[1][4] On six vision classifiers whose original average top-1 accuracy was 77.7%, Theta-3B achieved 55.0% average top-1 accuracy immediately after decoding and 65.3% after 10 latent-space refinement steps (for ImageNet ResNet-50, 60.4% decoded and 67.4% after 10 steps versus 76.3% original; for ImageNet ViT-S, 0.8% decoded and 30.6% after 10 steps versus 79.4% original).[3]

In latent optimization (running Adam on latents instead of raw weights), Theta-3B achieved a 1.46x geometric-mean step speedup over Adam across a CIFAR-10 CNN (2.11x; 2.81x for Theta-200M with a shell constraint), a tiny ViT on CIFAR-10 (1.20x), and a Higgs MLP (1.24x).[3] The authors explicitly note that reconstruction is not yet lossless, training speedups do not yet scale uniformly with model size, and weight-space evaluation benchmarks remain fragmented.[4] Large language model reconstruction quality, production operating costs, and independent third-party reproductions have not been verified.[1][3][4]

## Frequently asked questions

### What is Theta from Weight Space Labs?

Theta is an open-weight transformer variational autoencoder family (Theta-200M, Theta-1B, and Theta-3B) released on December 8, 2026, under the MIT License. It encodes trained neural network weights into a compact 2x-compressed latent space and decodes them back into functional weights. [1][2][3]

### What data was Theta-3B trained on?

Theta-3B was trained on 50,000 open-weight neural networks totaling about 170 billion 256-weight tokens, curated from a November 11, 2026 snapshot of over 3.2 million Hugging Face models across text, vision, vision-language, and other domains. [1]

### Does Theta reconstruct neural networks without accuracy loss?

No. In Weight Space Labs' published evaluation across six vision models (77.7% original average top-1 accuracy), Theta-3B achieved 55.0% top-1 accuracy directly after decoding and 65.3% after 10 latent-space refinement steps, showing measurable compression loss. [3][4]

### How does Theta handle different neural network architectures?

Theta slices weight matrices row by row into 256-weight tokens and combines sinusoidal row-column indices with LAPE (language-augmented positional embedding), which embeds each tensor's name and shape using a text encoder so the model can identify layer types across 2,345 architecture classes. [1]

### How does Theta relate to SANE and HuggingSANE?

Theta builds directly on SANE (2024), which introduced sequential weight-token hyper-representations, and Falk et al. (2025, HuggingSANE), which trained weight encoders on heterogeneous Hugging Face models, scaling the approach to 50,000 multi-domain models, 3B parameters, a variational latent space, and text conditioning. [1][5][6]

## Quotable sentences

- Weight Space Labs released Theta-200M, Theta-1B, and Theta-3B under the MIT License on December 8, 2026, via GitHub and Hugging Face. [1][2][3]
- Theta-3B was trained on 50,000 curated Hugging Face models totaling about 170 billion 256-weight tokens selected from over 3.2 million repositories. [1]
- Theta compresses 256-dimensional weight tokens into 128-dimensional Gaussian latents (2x compression) using a transformer variational autoencoder with language-augmented positional embeddings (LAPE). [1]
- In Weight Space Labs' evaluation of six vision classifiers (77.7% original average top-1 accuracy), Theta-3B reached 55.0% top-1 accuracy upon decoding and 65.3% after 10 latent refinement steps. [3][4]
- Theta-3B trained for 80,000 steps on 170 billion weight tokens in about nine and a half days in FP8 on a single 8xH100 GPU node. [4]
- In Weight Space Labs' latent optimization tests, Theta-3B achieved a 1.46x geometric-mean step speedup over Adam across a CIFAR-10 CNN, a tiny ViT, and a Higgs MLP. [3]

## Timeline

- 2024-06-14: Schurholt, Mahoney, and Borth submit the SANE paper to arXiv, introducing sequential token-based weight-space representations. [5]
- 2025-10-02: Falk et al. submit a follow-up paper to arXiv demonstrating weight-space representation learning on heterogeneous models from public hubs such as Hugging Face. [6]
- 2026-12-08: Weight Space Labs releases Theta-200M, Theta-1B, and Theta-3B checkpoints and code under the MIT License on GitHub and Hugging Face. [1][2][3]
- 2026-12-09: Weight Space Labs co-founders Damian Borth and Boris Knyazev publish a technical overview on Nebius Science detailing Theta's FP8 training and open limitations. [4]

## Sources

1. Introducing Theta. Weight Space Labs. published 2026-12-08. https://weightspacelabs.ai/theta/ (checked 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (checked 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (checked 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). published 2026-12-09. https://nebius.science/stories/theta-foundation-model (checked 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). published 2024-06-14. https://arxiv.org/abs/2406.09997 (checked 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). published 2025-10-02. https://arxiv.org/abs/2510.02096 (checked 2026-12-10; tier 2: academic or news)

## Cite this page

Mimirwiki. "Theta (Weight Space Labs)." Version a29be743, 2026-12-10. https://mimirwiki.com/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/wiki/weight-space-labs-theta](https://mimirwiki.com/wiki/weight-space-labs-theta)
