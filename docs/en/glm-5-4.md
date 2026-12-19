---
title: "GLM-5.4"
subtitle: "Z.ai's 750B-scale Loop Transformer multimodal coding model, now on Amazon Bedrock"
canonical_url: https://mimirwiki.com/wiki/glm-5-4
language: en
page_class: entity
revision_sha256: ebbf42f63c3d3fc0c907b681de9d550390fa9e15c337152a48b183c74c6a5c82
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Following early-December rollouts across ZCode, AutoClaw, and Vercel AI Gateway, AWS made GLM 5.4 generally available to eligible enterprise customers on Amazon Bedrock on December 4, 2026, and published a detailed implementation blog on December 18, 2026. On Bedrock, GLM 5.4 runs solely via cross-Region inference profiles: Global (`global.zai.glm-5.4`, $1.40/$4.40 per 1M input/output tokens) and US geographic (`us.zai.glm-5.4`, $1.54/$4.84). Real-world latency per Region and self-hosting cost comparisons remain unconfirmed.

GLM-5.4 is a flagship multimodal coding and multi-step reasoning model developed by Z.ai on a Loop Transformer architecture that runs 28 layers of the GLM-5 base model across two iterations at a 750B-parameter scale, supporting a 1-million-token context window and up to 128K output tokens.

**Also known as:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## Key facts

- **Developer & architecture:** Z.ai; Loop Transformer (28 GLM-5 layers x 2, 750B scale) [3]
- **Context & output:** 1M-token input, 128K max output; text/image/video input [3]
- **Bedrock GA date:** December 4, 2026 (AWS guide published Dec 18, 2026) [1]
- **Bedrock inference profiles:** Global (global.zai.glm-5.4) & US (us.zai.glm-5.4) only [3]
- **Bedrock standard pricing:** Global $1.40/$4.40; US $1.54/$4.84 per 1M tokens [3]

## Basic facts

- **Developer:** Z.ai [1]
- **Architecture:** Loop Transformer (750B-parameter scale) [1]
- **Context / max output:** 1M tokens / 128K tokens [3]
- **Input modalities:** Text, image, video (output: text) [3]
- **Reasoning effort:** low, high, max (default: max) [3]
- **Bedrock launch:** December 4, 2026 (eligible customers) [3]
- **Bedrock endpoint:** bedrock-runtime (cross-Region inference only) [3]
- **Bedrock guide update:** December 18, 2026 [2]

## Loop Transformer architecture and modalities

GLM-5.4 is Z.ai's first model built on a Loop Transformer architecture, running 28 layers of the GLM-5 base model across two iterations per forward pass at a 750B-parameter scale without adding parameters.[1][3] Z.ai reports intelligence comparable to 2T-to-3T-parameter models, paired with a 1-million-token context window, up to 128K output tokens, and configurable reasoning effort (`low`, `high`, or `max`, defaulting to `max`).[1][3]

On Amazon Bedrock, GLM 5.4 accepts text, image, and video inputs and produces text output, supporting the Responses, Chat Completions, Converse, and Invoke APIs on `bedrock-runtime`.[3] AWS documentation notes that until a dedicated GLM 5.4 license is published on Hugging Face, the GLM 5.3 license applies.[3]

## Amazon Bedrock availability: Dec 4 GA vs. Dec 18 guide

Two distinct December 2026 AWS publication dates mark GLM 5.4's Amazon Bedrock rollout: AWS announced general availability for eligible enterprise customers on **December 4, 2026**, and published its hands-on console, Python API, and OpenCode implementation guide on **December 18, 2026**.[1][2][3]

Crucially, Bedrock does **not** support in-Region on-demand inference for GLM 5.4. Callers must use one of two cross-Region inference (CRIS) profiles:[2][3]

| Inference profile | Model ID | Routing scope | Input / Output (per 1M tokens) | Cache read / write (30 min) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | Supported commercial AWS Regions worldwide | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| US geographic CRIS | `us.zai.glm-5.4` | Restricted to supported US AWS Regions | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

Supported Bedrock features on `bedrock-runtime` include response streaming, implicit and explicit prompt caching (Responses and Chat Completions APIs), Guardrails, model evaluation, prompt management, Flows, and Agents.[3] Access is limited to eligible customers; AWS instructs interested teams to contact their account team.[3]

## Availability across Z.ai, Vercel, and coding tools

Prior to the Bedrock launch, GLM-5.4 rolled out on Vercel AI Gateway on December 1, 2026, and launched in AutoClaw on December 3, 2026, where Z.ai highlighted native vision input for reading screenshots or reports and loading full project documentation into its 1M-token context window.[6][8] Z.ai also provides dedicated agentic coding documentation for GLM-5.4 through ZCode.[7] AWS highlights extended coding scenarios including building games, creating videos, and designing 3D and mechanical models.[1]

## Unconfirmed items

The reviewed AWS announcements and model card do not publish per-Region real-world latency measurements, full eligible-customer qualification criteria, or comparative total cost versus self-hosted deployment.[2][3] Additionally, AWS's model card notes that a standalone Hugging Face license file for GLM 5.4 was not yet posted as of December 2026.[3]

## Frequently asked questions

### When did GLM 5.4 launch on Amazon Bedrock versus the AWS blog guide?

Amazon Bedrock general availability launched on December 4, 2026 (recorded on both AWS What's New and the Bedrock model card), while the AWS Machine Learning Blog implementation guide was published on December 18, 2026. [1][2][3]

### How do the Global and US inference profiles on Bedrock differ?

Global (`global.zai.glm-5.4`) routes requests to supported commercial AWS Regions worldwide at $1.40/$4.40 per 1M input/output tokens. US (`us.zai.glm-5.4`) keeps inference within supported US AWS Regions at $1.54/$4.84 per 1M tokens. In-Region on-demand inference is not supported. [2][3]

### What are GLM 5.4's model scale and context window?

AWS lists GLM 5.4 as a Loop Transformer running 28 GLM-5 layers across two iterations at a 750B-parameter scale, with a 1M-token context window and up to 128K output tokens. [1][3]

### What license applies on Amazon Bedrock right now?

The Bedrock model card notes that until the GLM 5.4 license is published on Hugging Face, the GLM 5.3 license applies. [3]

## Quotable sentences

- GLM-5.4 is Z.ai's first Loop Transformer model, reusing 28 layers of the GLM-5 base model across two iterations at a 750B-parameter scale, with a 1M-token context window and 128K max output. [1][3]
- Amazon Bedrock made GLM 5.4 generally available to eligible customers on December 4, 2026, and AWS published a console/Python/OpenCode implementation guide on December 18, 2026. [1][2][3]
- Bedrock supports GLM 5.4 strictly via cross-Region inference profiles: global.zai.glm-5.4 (worldwide commercial Regions) and us.zai.glm-5.4 (US Regions only). [2][3]
- Standard Bedrock pricing is $1.40 input / $4.40 output per 1M tokens on Global CRIS and $1.54 / $4.84 on US CRIS. [3]
- Bedrock's model card notes that the GLM 5.3 license applies until a GLM 5.4 license is published on Hugging Face. [3]
- Earlier in December 2026, GLM-5.4 launched on Vercel AI Gateway (Dec 1) and in AutoClaw (Dec 3). [6][8]

## Timeline

- 2026-12-01: Vercel announced GLM 5.4 availability on Vercel AI Gateway. [8]
- 2026-12-03: Z.ai AutoClaw Team announced GLM-5.4 live in AutoClaw with native vision and 1M context. [6]
- 2026-12-04: GLM 5.4 became generally available on Amazon Bedrock (eligible enterprise customers). [1][3]
- 2026-12-06: 9to5Amazon summarized Bedrock pricing ($1.40/$4.40 Global), Region support, and model IDs. [5]
- 2026-12-18: AWS Machine Learning Blog published implementation guide distinguishing Global and US cross-Region inference profiles. [2]

## Sources

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). published 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (checked 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. published 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (checked 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. published 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (checked 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (checked 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. published 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (checked 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). published 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (checked 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (checked 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. published 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (checked 2026-12-19; tier 3: official site)

## Cite this page

Mimirwiki. "GLM-5.4." Version ebbf42f6, 2026-12-19. https://mimirwiki.com/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/wiki/glm-5-4](https://mimirwiki.com/wiki/glm-5-4)
