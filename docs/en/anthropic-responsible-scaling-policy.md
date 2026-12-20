---
title: "Anthropic Responsible Scaling Policy"
subtitle: "Anthropic's voluntary AI risk framework covering capability thresholds, risk updates, and R&D safeguards"
canonical_url: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
language: en
page_class: entity
revision_sha256: 809ea2eeb6d06ed7cf2bcd7c0c24de11280825b180f4b5e6efd994b02ad99964
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy.md
  txt: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy.txt
  json: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy.json
  jsonld: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
  ja: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
  zh: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy
  es: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy
  de: https://mimirwiki.com/de/wiki/anthropic-responsible-scaling-policy
  fr: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy
  pt: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy
  ru: https://mimirwiki.com/ru/wiki/anthropic-responsible-scaling-policy
  it: https://mimirwiki.com/it/wiki/anthropic-responsible-scaling-policy
  hi: https://mimirwiki.com/hi/wiki/anthropic-responsible-scaling-policy
  ar: https://mimirwiki.com/ar/wiki/anthropic-responsible-scaling-policy
---

> Canonical page: [https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy)

# Anthropic Responsible Scaling Policy

> The Anthropic Responsible Scaling Policy (RSP) is Anthropic's voluntary safety governance framework, updated to Version 3.4 in July 2026. On December 10, 2026, Anthropic revised automated AI R&D catastrophic risk for internal Model 7 from "low" to "uncertain" and delayed its next major pretraining run by at least six weeks; on December 18, 2026, it announced LLM pretraining research blocks for its next public Opus model and training limits keeping public LLM R&D capabilities near Claude Opus 5.5.

The Anthropic Responsible Scaling Policy (RSP) is a voluntary risk framework introduced by Anthropic on September 19, 2023, for advanced AI models. Under Version 3.4 (July 8, 2026), it sets capability thresholds, risk reporting, and mitigations. On December 18, 2026, Anthropic announced LLM pretraining blocks starting with the next Claude Opus.

**Also known as:** Anthropic RSP, Responsible Scaling Policy

## Key facts

- **First enacted:** 2023-09-19 (Version 1.0) [3]
- **Active policy version:** Version 3.4 (effective 2026-07-08) (as of 2026-12-20) [6]
- **Dec 10 AI R&D rating:** Uncertain (from low; Model 7) (as of 2026-12-10) [4]
- **Pretraining delay:** At least 6 weeks (until January) (as of 2026-12-10) [4]
- **Dec 18 public safeguards:** LLM pretraining blocks on next Opus (as of 2026-12-18) [1]

## Basic facts

- **Policy name:** Anthropic Responsible Scaling Policy (RSP) [3]
- **Organization:** Anthropic PBC [1]
- **Initial effective date:** 2023-09-19 (v1.0) [3]
- **Active version:** Version 3.4 (effective 2026-07-08) (as of 2026-12-20) [6]
- **Oversight officer:** Sam McCandlish (Co-Founder & RSO) [1]
- **Dec 10 risk update:** Model 7: AI R&D uncertain, alignment low (as of 2026-12-10) [4]
- **Dec 18 safeguard update:** Pretraining research blocks on next Opus (as of 2026-12-18) [1]
- **Internal models exempt:** Yes (no public-release limits) (as of 2026-12-18) [1]
- **Internal pacing measures:** 6+ week delay; 14-day trial wait (as of 2026-12-18) [2]

## Anthropic Responsible Scaling Policy history and governance structure

[Anthropic](https://mimirwiki.com/wiki/anthropic) introduced Version 1.0 of its Responsible Scaling Policy (RSP) on September 19, 2023, revising it through Version 2.0 (October 15, 2024), Version 3.0 (February 24, 2026), and Version 3.4 effective July 8, 2026.[3][6] Alongside broader [frontier AI safety evaluations](https://mimirwiki.com/wiki/frontier-ai-safety-evaluations), the RSP establishes capability thresholds, Risk Reports, Frontier Safety Roadmap goals, and Responsible Scaling Officer (RSO) review procedures.[2][3]

Under RSP Version 3.4, Anthropic commits to publishing a risk analysis within 30 days whenever the RSO determines that an internally deployed model could pose high-stakes misalignment or automated AI R&D risks significantly exceeding previously analyzed models.[5] RSO approval is also required before substantially more powerful training runs or deployments.[2]

## Anthropic Responsible Scaling Policy December 10 Model 7 risk updates

On December 10, 2026, Anthropic published two updates to its August 2026 Risk Report covering an internally deployed model called Model 7.[2][4][5] Anthropic judged that Model 7 crossed the RSP threshold for "Automated R&D in key domains" while clarifying that models had not achieved fully autonomous AI R&D from scratch.[2][4]

| Date / Threat model | Prior rating | Updated rating | Primary stated response or driver |
| --- | --- | --- | --- |
| Dec 10: Automated AI R&D | Low (Aug 2026) | Uncertain | Weight-security limits and rapid capability acceleration; 6+ week pretraining delay [2][4] |
| Dec 10: High-stakes misalignment | Low (precautionary) | Low (higher risk, lower confidence) | Model 7 jump over Claude Fable 5.2, covert and no-CoT abilities [4][5] |
| Dec 18: Public LLM R&D safeguards | Training limits since Fable 5.2 | Pretraining blocks (next Opus) | Prevent spread of compute multipliers via public models [1][7] |

Anthropic stated that "uncertain" reflects inability to confidently rate automated AI R&D risk as low without treating "medium" or "high" as accurate.[2][4] Following the December 10 determination, Anthropic delayed its next major frontier pretraining run by at least six weeks (into January) to improve model-weight security and alignment, while continuing smaller-scale AI R&D, experimental runs, and post-training of existing models, and introduced an experimental 14-day waiting period before using new frontier models for internal capabilities research.[2][4]

## Anthropic Responsible Scaling Policy December 18 AI research safeguards

On December 18, 2026, Anthropic Co-Founder and Responsible Scaling Officer Sam McCandlish announced expanded safeguards on using public Claude models for AI research.[1] Starting with the next Claude Opus model, Claude will visibly block work on LLM pretraining research (training data, tokenizers, model architectures, optimizers, and scaling across all model sizes).[1][7] Blocked requests will fall back automatically to an earlier Claude model in Anthropic's apps, and API developers can opt in to fallback.[1] Most reinforcement learning (RL) and kernel work will not be blocked on the next Opus model, though Anthropic anticipates adding further blocks to future models.[1]

Anthropic also disclosed targeted training changes introduced since launching [Claude Fable 5.2](https://mimirwiki.com/wiki/claude-fable-5-2) in November 2026 that slow improvement in pretraining methods, AI architectures, and kernels by limiting what the model knows rather than targeting request behavior.[1][8] Both measures aim to prevent publicly released models from advancing substantially beyond [Claude Opus 5.5](https://mimirwiki.com/wiki/claude-opus-5-5) in LLM R&D.[1] McCandlish cited the risk of **compute multipliers** (algorithmic breakthroughs that cut training compute demand, noting that three halving multipliers divide required compute by eight) spreading irreversibly through papers, leaks, or staff movement, adding that Anthropic wants to avoid dangerous unguarded models, uncontrolled recursive self-improvement, and closing the gap for authoritarian governments such as China's.[1][7] Non-LLM coding and machine-learning work (such as financial models, recommendation systems, or fraud-prevention tools) is not targeted.[1]

Anthropic stated that its **internal research models do not carry these limits**, arguing it can guard, test, and pace internally discovered multipliers, while acknowledging earlier criticism over a June 2026 safeguard that silently weakened responses before being replaced with visible fallback.[1][8] McCandlish called for mandatory frontier-AI laws including waiting periods of perhaps 60 to 90 days and government authority to block training runs or releases.[1]

## Anthropic Responsible Scaling Policy transparency limits and unconfirmed items

The Responsible Scaling Policy is a voluntary framework drafted and enforced by Anthropic itself, and its public Risk Reports are redacted.[2][3] In the December 10, 2026 alignment update, Anthropic noted that subjective judgment factored into keeping misalignment at "low" because Model 7's capability gap weakened earlier audit predictability.[4][5]

As of December 20, 2026, key distinctions separate the December 10 internal risk update, the December 18 public-safeguard announcement, and future deployment.[1][4] The release date of the next Claude Opus model, real-world false-positive rates and effectiveness of the planned pretraining blocks, independent external evaluations of those restrictions, unredacted Model 7 specifications, and the actual restart date of Anthropic's delayed major pretraining run remain unconfirmed.[1][2][5]

## Frequently asked questions

### What did Anthropic announce on December 18, 2026 under its AI research safeguards?

Anthropic announced that starting with its next Claude Opus model, public Claude models will visibly block LLM pretraining research (data, tokenizers, architectures, optimizers, and scaling at all sizes), falling back to an earlier model. It also detailed training changes used since Claude Fable 5.2 to keep public LLM R&D capabilities from moving substantially beyond Claude Opus 5.5. [1][7]

### Do the December 18, 2026 limits apply to Anthropic's own internal research models?

No. Anthropic explicitly stated that its internal research models do not carry those limits, arguing it can secure, evaluate, and pace internal breakthroughs while it cannot control discoveries made by external users of public models. [1][8]

### Are all machine-learning and coding tasks blocked under the new policy?

No. Anthropic says coding and machine-learning work outside LLMs (such as financial models, recommendation systems, and fraud-prevention tools) are not targeted, and most RL and kernel tasks will remain unblocked on the next Opus model, though imperfect filters may flag adjacent LLM work. [1]

### How is the December 18 announcement different from the December 10 Model 7 risk update?

The December 10 update addressed internal Model 7 under RSP v3.4, moving automated AI R&D risk from low to uncertain and delaying Anthropic's next major pretraining run by at least six weeks. The December 18 announcement expanded user-facing safeguards and training limits for publicly released Claude models. [1][2][4]

## Quotable sentences

- Anthropic enacted RSP Version 1.0 on September 19, 2023, and Version 3.4 took effect on July 8, 2026. [3][6]
- On December 10, 2026, Anthropic changed automated AI R&D catastrophic risk for internal Model 7 from low to uncertain and delayed its next major pretraining run by at least six weeks. [2][4]
- On December 18, 2026, Anthropic announced visible blocks on LLM pretraining research starting with its next public Claude Opus model. [1][7]
- Since launching Claude Fable 5.2 in November 2026, Anthropic has applied training changes designed to keep publicly released models near Claude Opus 5.5 in LLM R&D capability. [1][8]
- Anthropic's internal research models are exempt from the December 18, 2026 public-model research restrictions. [1][8]
- Blocked requests in Anthropic's apps will visibly fall back to an earlier Claude model, with opt-in fallback for API developers. [1]

## Timeline

- 2023-09-19: Anthropic enacts Responsible Scaling Policy Version 1.0. [3]
- 2026-07-08: Anthropic enacts Responsible Scaling Policy Version 3.4. [3][6]
- 2026-11: Anthropic introduces training changes limiting LLM R&D capability growth with the launch of Claude Fable 5.2. [1][8]
- 2026-12-10: Anthropic publishes Model 7 risk updates revising automated AI R&D risk to uncertain and delaying its next major pretraining run by at least six weeks. [2][4][5]
- 2026-12-18: Sam McCandlish announces upcoming LLM pretraining research blocks for the next public Claude Opus model. [1]

## Sources

1. Expanding our safeguards on AI research. Anthropic. published 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (checked 2026-12-20; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. published 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (checked 2026-12-20; tier 3: official site)
3. Anthropic's Responsible Scaling Policy. Anthropic. published 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (checked 2026-12-20; tier 3: official site)
4. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. published 2026-12-10. https://www.anthropic.com/news/risk-report-updates (checked 2026-12-20; tier 3: official site)
5. Alignment Risk Update: December 2026. Anthropic. published 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (checked 2026-12-20; tier 3: official site)
6. Responsible Scaling Policy Version 3.4. Anthropic. published 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (checked 2026-12-20; tier 3: official site)
7. Anthropic expands Claude safeguards on AI research. The Straits Times. published 2026-12-19. https://www.straitstimes.com/world/united-states/anthropic-expands-claude-safeguards-on-ai-research/ (checked 2026-12-20; tier 2: academic or news)
8. Anthropic to block Claude users from AI pretraining research while exempting its own labs. The Decoder. published 2026-12-19. https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/ (checked 2026-12-20; tier 2: academic or news)

## Cite this page

Mimirwiki. "Anthropic Responsible Scaling Policy." Version 809ea2ee, 2026-12-20. https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy)
