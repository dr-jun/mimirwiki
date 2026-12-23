---
title: "OpenRouter Verified ZDR"
subtitle: "Higher-assurance zero data retention tier, canary probing, and :tee encrypted inference announced by OpenRouter in December 2026"
canonical_url: https://mimirwiki.com/wiki/openrouter-verified-zdr
language: en
page_class: entity
revision_sha256: 59614160bcba7a0fccc3c6f599cef51d2ee20fb148b28b99a50286dad1954214
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/wiki/openrouter-verified-zdr.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
  ja: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
  zh: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
  es: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
  de: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
  fr: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
  pt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  it: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/wiki/openrouter-verified-zdr](https://mimirwiki.com/wiki/openrouter-verified-zdr)

# OpenRouter Verified ZDR

> Following November 2026 provider data-processing incidents, OpenRouter introduced a four-tier provider data policy model (effective December 24, 2026 per company posts), launched Verified ZDR across 127 models on day one (free on all plans, opt-in), enabled canary probes across 1,436 endpoints, published provider security metadata, and released :tee enclave endpoints on 16 models. All verification standards and counts are reported by OpenRouter itself.

OpenRouter Verified ZDR is an opt-in routing tier announced by AI model router OpenRouter on December 21, 2026 that restricts API requests to zero data retention (ZDR) inference providers meeting requirements beyond contractual promises alone: either a quarterly independent audit against OpenRouter's ZDR definition or Stripe's vendor security assessment, paired with automated canary probes and fingerprinting.

**Also known as:** Verified ZDR, OpenRouter ZDR, OpenRouter :tee

## Key facts

- **Announcement date:** December 21, 2026 (four tiers effective December 24, 2026) (as of 2026-12-21) [1]
- **Day-one coverage:** 127 models on Verified ZDR (company figure; free opt-in toggle on every plan) (as of 2026-12-21) [1]
- **Qualification paths:** Quarterly independent audit (Modal first) or Stripe vendor security assessment [1]
- **Canary probe scope:** 1,436 endpoints across 88 providers (public ZDR count: 1,165 vs 1,162 across two posts) (as of 2026-12-21) [3]
- **:tee encrypted endpoints:** 16 models across 4 providers (NEAR AI, Chutes, Cohere, Tinfoil); no fallback (as of 2026-12-21) [4]

## Basic facts

- **Operator:** OpenRouter, Inc. [1]
- **Announced:** December 21, 2026 [1]
- **Provider Tier Rollout:** Effective December 24, 2026 (4 tiers) [2]
- **Default Behavior:** Opt-in toggle (existing ZDR users remain on Standard ZDR) [1]
- **Price:** Free on every plan (OpenRouter statement) [2]
- **First Independently Audited Provider:** Modal (as of 2026-12-21) [1]
- **Security Assessment Alternative:** Stripe vendor security assessment (e.g., Google Vertex, Amazon Bedrock, OpenAI) [1]
- **Total Providers Listed:** 105 inference providers (58 labeled zero retention) (as of 2026-12-21) [5]
- **Encrypted Inference (:tee):** OpenRouter-to-enclave encryption (not client-to-enclave E2E) [4]

## Background and December 2026 rollout

OpenRouter announced **Verified ZDR** alongside canary probing, provider security transparency, and `:tee` encrypted inference endpoints on **December 21, 2026**, according to its official blog posts.[1][2][3][4][5] According to an independent summary by explainx.ai, the changes followed a November 22, 2026 OpenRouter incident notice reporting that security researchers found certain third-party inference providers had compromised data or failed to uphold stated data policies; OpenRouter stated the findings did not show a breach of OpenRouter itself, and said it off-boarded three providers and removed 125 endpoints from ZDR eligibility.[7]

OpenRouter states that most verification details, audit design, and rollout counts reflect its own program rather than an external industry standard, and notes that **Verified ZDR** is free on every plan as an opt-in privacy setting.[1][2] Existing ZDR users are not automatically restricted to Verified ZDR; they remain on Standard ZDR (which routes across both Standard and Verified endpoints) unless they turn on "Verified ZDR only."[1]

## Provider tiers and Verified ZDR qualification

According to OpenRouter's announcement and explainx.ai's summary, OpenRouter classifies inference providers into **four tiers**, taking effect **December 24, 2026**:[2][7]

| Tier | Description (per OpenRouter / explainx.ai) |
| --- | --- |
| Provisional | Default / initial classification tier reported by explainx.ai[7] |
| Safety Retention | Abuse monitoring only, never used for model training (explainx.ai summary)[7] |
| Standard ZDR | Contractual zero-retention commitment plus automated canary probing and fingerprinting[1][7] |
| Verified ZDR | Standard ZDR requirements plus either a quarterly independent audit or Stripe's vendor security assessment[1][2] |

OpenRouter describes two qualification paths for **Verified ZDR** (covering **127 models on day one**):[1] - **Quarterly independent audit**: OpenRouter states that approved third-party auditors review provider commitments, architecture diagrams, retention policies, documented exceptions, and end-to-end data flow mapping from edge gateways to the inference engine. Providers pay the auditor directly (OpenRouter charges no fee), the unedited full report goes directly to OpenRouter, and auditors must provide a 24-month conflict-of-interest disclosure. OpenRouter lists **Modal** as the first independently audited provider.[1][2] - **Stripe vendor security assessment**: Major cloud platforms and first-party labs that generally do not open proprietary serving code to outside audits (examples given by OpenRouter: Google Vertex, Amazon Bedrock, and [OpenAI](https://mimirwiki.com/wiki/openai)) can qualify by passing Stripe's vendor security assessment.[1]

## Canary probing and security transparency disclosures

OpenRouter states it runs scheduled **canary probes** pinned to individual endpoints, embedding freshly minted, single-use traps (such as zero-privilege credentials or unique links/hostnames) into ordinary traffic.[2][3] If a trap fires after a response finishes, it leaves a trace mapping back to the endpoint, flagging either a ZDR violation or a leak/misuse on non-ZDR endpoints.[2][3] Two OpenRouter posts published on December 21, 2026 show a slight three-endpoint discrepancy in the public ZDR count:[2][3] - `provider-canary-testing`: "1,436 endpoints across 88 providers, including all **1,165** on the public ZDR list."[3] - `securing-the-inference-supply-chain`: "1,436 endpoints across 88 providers, including all **1,162** on the public ZDR list."[2]

OpenRouter also published a **Provider Security Transparency** view covering **105** inference providers, deliberately launching before disclosures are complete:[5] - **64 of 105** list at least one security field. - **53** list a SOC 2 or ISO 27001 audit. - **45** list subprocessor regions and **36** list data center regions. - **25** list a last penetration test date. - Among **58** providers labeled zero retention, **40** show at least one field and **35** list SOC 2 or ISO 27001.[5]

## Hardware-enclave :tee endpoints and scope limits

OpenRouter launched **`:tee`** model slugs that route requests to attested **trusted execution environments (TEEs)** on **16 models across four providers**: **NEAR AI**, **Chutes**, **Cohere**, and **Tinfoil** (including variants of [DeepSeek](https://mimirwiki.com/wiki/deepseek) V4.1 Flash, GLM 5.1/5.3, Kimi K3/K3.1 Pro, Qwen, and Gemma 4).[4]

Key technical boundaries documented by OpenRouter:[4] - **Not client-to-enclave end-to-end encryption**: OpenRouter explicitly states it still sees requests in plaintext before sealing them for the attested enclave. Encryption covers the hop from OpenRouter to the provider enclave, not from the user's device.[4] - **No fallback**: Requests using `:tee` never fall back to non-TEE endpoints; if no attested enclave is available, the call fails with an error rather than routing elsewhere.[4] - **No content storage**: OpenRouter states it does not store prompt or completion content for `:tee` requests.[4]

## Exceptions, tools, and unconfirmed items

OpenRouter's ZDR documentation identifies two important scope exclusions:[6] - **Plugins and server tools**: ZDR enforcement governs inference routing, not plugins or server tools. When ZDR is enforced via account settings or guardrails, Web Search and Web Fetch server tools and the Web Search plugin reject the Firecrawl backend.[6] - **CSAM screening notice**: A planned-update banner dated October 27, 2026 in OpenRouter's ZDR documentation states that OpenRouter will screen all inference requests, including ZDR traffic, for child sexual abuse material (CSAM) in flight, and that flagged content may be retained for human review, reporting, and legally required preservation (while stating this does not permit general retention or model training).[6] - **Per-model-group enforcement**: Documentation lists five separate scopes: [Anthropic](https://mimirwiki.com/wiki/anthropic), [OpenAI](https://mimirwiki.com/wiki/openai), Google, SpaceXSI, and all other models.[6]

All audit criteria, canary coverage figures, and provider compliance claims come from OpenRouter's own disclosures as of December 21, 2026; no independent third-party audit report or public evaluation verifying OpenRouter's own controls was available in the reviewed sources.[1][7] In addition, explainx.ai cited December 17, 2026 as the date of OpenRouter's testing-and-audits post, whereas OpenRouter's own page displays December 21, 2026.[2][7]

## Frequently asked questions

### What is OpenRouter Verified ZDR?

OpenRouter Verified ZDR is an opt-in routing tier announced on December 21, 2026 that restricts API requests to zero data retention providers that pass either a quarterly independent audit against OpenRouter's ZDR definition or Stripe's vendor security assessment, in addition to canary probing. [1][2]

### Is Verified ZDR enabled by default or paid?

OpenRouter states that Verified ZDR is free on every plan, but it is opt-in. Existing ZDR users stay on Standard ZDR (routing to both Standard and Verified endpoints) until they enable "Verified ZDR only." [1][2]

### Does :tee provide end-to-end encryption from the user's device?

No. OpenRouter states that it still sees the request in plaintext before sealing it to the provider's attested enclave. Encryption applies from OpenRouter to the enclave, and :tee requests do not fall back to non-TEE providers. [4]

### Does ZDR apply to plugins and CSAM screening?

OpenRouter's documentation states that ZDR applies to inference routing rather than plugins or server tools (for example, Firecrawl is rejected under ZDR enforcement). A planned-update notice dated October 27, 2026 also states all requests, including ZDR traffic, will be screened in flight for CSAM, with flagged items retained where required by law. [6]

### Have OpenRouter's verification claims been independently audited by a third party?

The sources reviewed as of December 23, 2026 rely on OpenRouter's own announcements and documentation. No published independent audit report verifying OpenRouter's internal platform controls or canary testing efficacy was included in those sources. [1][7]

## Quotable sentences

- OpenRouter announced Verified ZDR, canary probing, provider security transparency, and :tee encrypted inference on December 21, 2026, covering 127 Verified ZDR models on day one. [1][3][4][5]
- Verified ZDR requires either a quarterly independent audit (Modal listed first) or Stripe's vendor security assessment (examples: Google Vertex, Amazon Bedrock, OpenAI). [1]
- OpenRouter reports canary probing across 1,436 endpoints and 88 providers, listing 1,165 public ZDR endpoints in one post and 1,162 in another published the same day. [2][3]
- :tee endpoints launched on 16 models across NEAR AI, Chutes, Cohere, and Tinfoil, encrypting traffic from OpenRouter to the enclave (not from the client device) with no fallback. [4]
- Of 105 inference providers tracked in OpenRouter's transparency disclosure, 64 list at least one security field and 53 list SOC 2 or ISO 27001; among 58 ZDR-labeled providers, 40 show at least one field and 35 list SOC 2 or ISO 27001. [5]
- OpenRouter's ZDR docs state that ZDR applies to inference routing rather than plugins/tools and include an October 27, 2026 planned-update notice for in-flight CSAM screening of all requests, including ZDR traffic. [6]

## Timeline

- 2026-10-27: Planned-update notice date shown in OpenRouter's ZDR docs regarding in-flight CSAM screening on all inference requests, including ZDR traffic. [6]
- 2026-11-22: OpenRouter published a notice on data-processing incidents involving third-party inference providers, off-boarding three providers and removing 125 endpoints from ZDR eligibility (per explainx.ai). [7]
- 2026-12-21: OpenRouter published announcements introducing Verified ZDR, canary probing, provider security transparency, and :tee encrypted inference. [1][2][3][4][5]
- 2026-12-24: Scheduled effective date for OpenRouter's four-tier provider data policy model. [2][7]

## Sources

1. Introducing Verified ZDR on OpenRouter. OpenRouter. published 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (checked 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. published 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (checked 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. published 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (checked 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. published 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (checked 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. published 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (checked 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (checked 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. published 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (checked 2026-12-23; tier 2: academic or news)

## Cite this page

Mimirwiki. "OpenRouter Verified ZDR." Version 59614160, 2026-12-23. https://mimirwiki.com/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/wiki/openrouter-verified-zdr](https://mimirwiki.com/wiki/openrouter-verified-zdr)
