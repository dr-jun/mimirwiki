---
title: "GLM-5.4"
subtitle: "Z.ai's open-weight multimodal Loop Transformer coding model with 1M context"
canonical_url: https://mimirwiki.com/wiki/glm-5-4
language: en
page_class: entity
revision_sha256: aacb462246eec8b8def6edf418d712a8aa23cf5c2187c09abbcefdf4139f3a68
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
alternates:
  md: https://mimirwiki.com/wiki/glm-5-4.md
  txt: https://mimirwiki.com/wiki/glm-5-4.txt
  json: https://mimirwiki.com/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/wiki/glm-5-4.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/wiki/glm-5-4](https://mimirwiki.com/wiki/glm-5-4)

# GLM-5.4

> Already available via Vercel AI Gateway (December 1, 2026), AutoClaw (December 3), and Amazon Bedrock (December 4), GLM-5.4 had its official model weights and standalone GLM-5.4 License published on Hugging Face (`zai-org/GLM-5.4`) on December 23, 2026. The license allows free commercial use except that MaaS providers with licensee-and-affiliate revenue over $1 billion across any consecutive 12 months must pass Z.AI's security review first. SGLang lists 60 verified and 21 unverified recipes.

GLM-5.4 is a flagship multimodal coding and multi-step reasoning model developed by Z.ai on a Loop Transformer architecture (`glm_loop`), with 78 unique physical language layers executed across 106 layer passes per forward pass (`26 + 28×2 + 24`), supporting a 1-million-token context window and up to 128K output tokens.

**Also known as:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## Key facts

- **Developer & weights:** Z.ai; Hugging Face open weights Dec 23, 2026 (as of 2026-12-23) [8]
- **Loop layer count:** 78 unique layers / 106 passes (26+28×2+24) [10]
- **Scale (SGLang):** ~744B target (~754B w/ MTP), ~42B active [13]
- **Context & output:** 1M-token input, 128K max output (mxfp8/bf16) [10]
- **License condition:** Security review for >$1B/12m MaaS providers [11]

## Basic facts

- **Developer:** Z.ai [9]
- **Architecture:** Loop Transformer (glm_loop, 78 unique / 106 passes) [10]
- **Backbone scale:** ~744B target (~754B incl. MTP), ~42B active [13]
- **Weights published:** 2026-12-23T11:21:22Z (Hugging Face) (as of 2026-12-23) [8]
- **License:** GLM-5.4 License (updated 2026-12-23T15:32:13Z) [8]
- **Context / max output:** 1M tokens (1,048,576) / 128K tokens [12]
- **Input modalities:** Video, image, text, file (output: text) [12]
- **Bedrock launch:** December 4, 2026 (CRIS only) [3]
- **Bedrock pricing:** Global $1.40/$4.40; US $1.54/$4.84 per 1M [3]

## GLM-5.4 Loop Transformer architecture and modalities

GLM-5.4 is Z.ai's first model built on a Loop Transformer architecture (`model_type: "glm_loop"`, architecture `GlmLoopForConditionalGeneration`).[1][10] In `config.json`, the text backbone (`glm_loop_text`) has `num_hidden_layers: 78` comprising **`loop_prelude_layers: 26`**, **`loop_layers: 28`**, and **`loop_coda_layers: 24`** (`26 + 28 + 24 = 78` unique physical decoder layers, matching 78 entries in `layer_types` and `mlp_layer_types`).[10] With **`loop_cycles: 2`**, the middle 28 layers run twice per forward pass, yielding **`26 + (28 × 2) + 24 = 106` layer executions** in processing order rather than 106 distinct weight layers.[10] Key configuration values include `dtype: "bfloat16"`, `hidden_size: 6144`, `num_attention_heads: 64`, `n_routed_experts: 256`, `num_experts_per_tok: 8`, `first_k_dense_replace: 3`, `loop_swa_window: 128`, `max_position_embeddings: 1048576` (1M tokens), `num_nextn_predict_layers: 1`, `vocab_size: 154880`, and `mxfp8` quantization metadata (`fmt: "e4m3"`, `scale_fmt: "ue8m0"`, `weight_block_size: [1, 32]`); the vision encoder (`glm_loop_vision`) uses `hidden_size: 1024`, `out_hidden_size: 6144`, and `depth: 24`.[10]

Z.ai states in its model card and documentation that GLM-5.4 reaches intelligence levels comparable to **2T-to-3T-parameter models**; this is a developer claim without independent third-party verification.[9][12] Z.ai's API documentation lists video, image, text, and file inputs, text output, a 1M-token context length, 128K maximum output tokens, and recommended settings of `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled`, and `thinking.clear_thinking: false`.[12]

## GLM-5.4 open weights, self-hosting, and license

On **December 23, 2026**, Z.ai published GLM-5.4's official open weights on Hugging Face (`zai-org/GLM-5.4`), marking weights release for a model already offered via cloud APIs earlier in December rather than a brand-new model launch.[7][8] The repository commits API records the initial commit (`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`) at **`2026-12-23T11:21:22.000Z`** and an `Update LICENSE` commit (`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`) at **`2026-12-23T15:32:13.000Z`**.[8] The model card lists local serving support via **SGLang**, **vLLM**, **TokenSpeed**, and **Transformers**.[9]

SGLang's deployment guide characterizes GLM-5.4 as a **~744B target-parameter** LoopLM multimodal MoE model (**~754B** including the 1-layer NextN MTP module at physical layer 78), with **~42B physical active parameters** (**~56B** compute-equivalent active parameters across the expanded pass), dual-bank MLA + DSA sparse attention, and built-in MTP.[13] Container images cover NVIDIA Blackwell and Hopper (`lmsysorg/sglang:glm-5.4`), AMD Instinct MI350X/MI355X (`lmsysorg/sglang-rocm:glm-5.4`), Google Cloud TPU7x (`lmsysorg/sglang-tpu:glm-5.4`), and T-HEAD Zhenwu M890/810E PPUs (`lmsysorg/sglang-ppu:glm-5.4`).[13] Tested active contexts reported by SGLang include **991K** on Blackwell MXFP8, native **1M** on Blackwell NVFP4, **~256K to 320K** on 8x H200 FP8, up to **964K** (`fp8_e4m3` KV) or **578K** (`bfloat16` KV pool) on single-node Zhenwu M890 MXFP4-FP8, **1M** (`1.80M` `bfloat16` KV) on two-node M890 FP8 PP3, and **100K to 120K** input (`128K` `bfloat16` KV) on 16x Zhenwu 810E W8A8 INT8.[13] Across **81 recipes on 11 hardware choices**, SGLang marks **60 as Verified** and **21 as Not Verified**; specifically, **`B200`, `GB200`, `H100`, `MI350X`, and `MI355X` recipes are listed as Not Verified**, so listed image support does not mean verification is complete.[13]

The standalone **GLM-5.4 License** (`Copyright (c) 2026 Z.AI`, contact `glmlicense@z.ai`) grants free rights to use, copy, modify, merge, publish, distribute, sublicense, sell, deploy, fine-tune, and create derivative works, provided copyright and permission notices are retained and applicable laws are obeyed ("AS IS", no warranty).[11] Under **Clause 2**, **"Model as a Service" (MaaS)** means giving a third party access to language model inference or fine-tuning (such as via API) allowing meaningful control over inputs, parameters, or training data, explicitly excluding **(a)** end-user products with model capabilities solely embedded within specific features or harnesses, and **(b)** mere relaying of requests to models hosted by others.[11] If the **licensee or any of its affiliates** operates a MaaS business **and the aggregate revenue of the licensee and its affiliates exceeds 1 billion US dollars** (or equivalent) over **any consecutive 12 months**, the licensee **must pass Z.AI's security review before using the Software or derivative works for any commercial purpose**, with review scope and method "reasonably determined by Z.AI."[11]

## GLM-5.4 Amazon Bedrock availability: Dec 4 GA vs. Dec 18 guide

Two distinct December 2026 AWS publication dates mark GLM 5.4's Amazon Bedrock rollout: AWS announced general availability for eligible enterprise customers on **December 4, 2026**, and published its hands-on console, Python API, and OpenCode implementation guide on **December 18, 2026**.[1][2][3]

Bedrock does **not** support in-Region on-demand inference for GLM 5.4. Callers must use one of two cross-Region inference (CRIS) profiles:[2][3]

| Inference profile | Model ID | Routing scope | Input / Output (per 1M tokens) | Cache read / write (30 min) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | Supported commercial AWS Regions worldwide | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| US geographic CRIS | `us.zai.glm-5.4` | Restricted to supported US AWS Regions | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

Supported Bedrock features on `bedrock-runtime` include response streaming, implicit and explicit prompt caching (Responses and Chat Completions APIs), Guardrails, model evaluation, prompt management, Flows, and Agents.[3] Access is limited to eligible customers; AWS instructs interested teams to contact their account team.[3] Note that as of December 24, 2026, the AWS Bedrock model card still displayed its earlier interim note stating that the GLM 5.3 license applies until a GLM 5.4 license is published on Hugging Face, even though Z.ai posted the standalone GLM-5.4 License on Hugging Face on December 23, 2026.[3][11]

## GLM-5.4 availability across Z.ai, Vercel, and coding tools

Prior to the Bedrock and open-weights releases, GLM-5.4 rolled out on Vercel AI Gateway on December 1, 2026 (`zai/glm-5.4`, with Zero Data Retention routing option), and launched in AutoClaw on December 3, 2026, where Z.ai highlighted native vision input for reading screenshots or reports and loading full project documentation into its 1M-token context window.[5][7] Z.ai also provides dedicated agentic coding documentation for GLM-5.4 through ZCode.[6] AWS highlights extended coding scenarios including building games, creating videos, and designing 3D and mechanical models.[1]

## GLM-5.4 unconfirmed items

As of December 24, 2026, independent third-party verification of Z.ai's claim that GLM-5.4 matches 2T-to-3T-parameter models, independent self-hosting throughput and total-cost benchmarks, and per-Region real-world Bedrock latency measurements remain unavailable.[2][3][9][12] Within SGLang's 81 hardware recipes, 21 remain **Not Verified** (covering `B200`, `GB200`, `H100`, `MI350X`, and `MI355X`).[13] The GLM-5.4 License does not publish concrete evaluation criteria or timelines for Z.AI's required security review for MaaS operators exceeding $1 billion in 12-month revenue, and AWS Bedrock's model card had not yet updated its interim GLM 5.3 license note following the December 23 Hugging Face release.[3][11]

## Frequently asked questions

### When were GLM-5.4's open weights published on Hugging Face?

Z.ai registered GLM-5.4's initial commit on Hugging Face (`zai-org/GLM-5.4`) on December 23, 2026 at 11:21:22 UTC and updated the standalone LICENSE at 15:32:13 UTC. Cloud API access on Vercel AI Gateway (December 1) and Amazon Bedrock (December 4) preceded the open-weights release. [1][7][8]

### How many layers does GLM-5.4 actually have in config.json?

GLM-5.4 has 78 unique physical decoder layers (`loop_prelude_layers: 26`, `loop_layers: 28`, `loop_coda_layers: 24`). Because the middle 28 layers run twice (`loop_cycles: 2`), each forward pass executes 106 layer passes in processing order (`26 + 28×2 + 24 = 106`). [10]

### Who must pass Z.AI's security review under the GLM-5.4 License?

Under Clause 2, if a licensee or any affiliate operates a Model as a Service (MaaS) business giving third parties meaningful control over inputs, parameters, or training data, and aggregate revenue of the licensee and affiliates exceeds $1 billion over any consecutive 12 months, it must pass Z.AI's security review before commercial use. Embedded end-user products and simple relaying are excluded. [11]

### Which hardware recipes are still unverified in SGLang's GLM-5.4 guide?

Of 81 recipes across 11 hardware choices, SGLang lists 60 Verified and 21 Not Verified. The Not Verified group covers B200, GB200, H100, MI350X, and MI355X recipes. [13]

### How do the Global and US inference profiles on Bedrock differ?

Global (`global.zai.glm-5.4`) routes requests to supported commercial AWS Regions worldwide at $1.40/$4.40 per 1M input/output tokens. US (`us.zai.glm-5.4`) keeps inference within supported US AWS Regions at $1.54/$4.84 per 1M tokens. In-Region on-demand inference is not supported. [2][3]

### Why does AWS Bedrock's model card still mention the GLM 5.3 license?

As of December 24, 2026, the AWS Bedrock model card still displayed an earlier interim line saying GLM 5.3's license applies until GLM 5.4's license appears on Hugging Face, even though Z.ai published the standalone GLM-5.4 License on Hugging Face on December 23, 2026. [3][11]

## Quotable sentences

- Z.ai published official GLM-5.4 open weights on Hugging Face (zai-org/GLM-5.4) on December 23, 2026 at 11:21:22 UTC and updated its LICENSE file at 15:32:13 UTC. [8]
- GLM-5.4's config.json defines 78 unique physical layers (26 prelude + 28 loop + 24 coda) and loop_cycles 2, resulting in 106 layer executions per forward pass. [10]
- Z.ai claims GLM-5.4 reaches intelligence comparable to 2T-to-3T-parameter models, though no independent verification of that claim is cited. [9][12]
- SGLang characterizes GLM-5.4 as ~744B target parameters (~754B including 1-layer NextN MTP) with ~42B physical active parameters, listing 60 Verified and 21 Not Verified recipes (unverified: B200, GB200, H100, MI350X, MI355X). [13]
- Under Clause 2 of the GLM-5.4 License, MaaS providers whose licensee-and-affiliate aggregate revenue exceeds $1 billion in any consecutive 12 months must pass Z.AI's security review before commercial use. [11]
- Amazon Bedrock made GLM 5.4 generally available to eligible customers on December 4, 2026 strictly via Global ($1.40/$4.40 per 1M) and US ($1.54/$4.84) cross-Region inference profiles. [1][2][3]
- As of December 24, 2026, AWS Bedrock's model card had not yet updated its interim note referencing the GLM 5.3 license despite the December 23 Hugging Face license publication. [3][11]
- Earlier in December 2026, GLM-5.4 launched on Vercel AI Gateway (Dec 1) and in AutoClaw (Dec 3). [5][7]

## Timeline

- 2026-12-01: Vercel announced GLM 5.4 availability on Vercel AI Gateway. [7]
- 2026-12-03: Z.ai AutoClaw Team announced GLM-5.4 live in AutoClaw with native vision and 1M context. [5]
- 2026-12-04: GLM 5.4 became generally available on Amazon Bedrock (eligible enterprise customers). [1][3]
- 2026-12-06: 9to5Amazon summarized Bedrock pricing ($1.40/$4.40 Global), Region support, and model IDs. [4]
- 2026-12-18: AWS Machine Learning Blog published implementation guide distinguishing Global and US cross-Region inference profiles. [2]
- 2026-12-23: Z.ai published official GLM-5.4 weights (11:21:22 UTC) and updated standalone GLM-5.4 License (15:32:13 UTC) on Hugging Face. [8][11]

## Sources

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). published 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (checked 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. published 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (checked 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. published 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (checked 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. published 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (checked 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). published 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (checked 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (checked 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. published 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (checked 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. published 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (checked 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. published 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (checked 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. published 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (checked 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. published 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (checked 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (checked 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (checked 2026-12-24; tier 3: official site)

## Cite this page

Mimirwiki. "GLM-5.4." Version aacb4622, 2026-12-24. https://mimirwiki.com/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/wiki/glm-5-4](https://mimirwiki.com/wiki/glm-5-4)
