---
title: "Anthropic Responsible Scaling Policy"
subtitle: "Anthropic's voluntary AI risk management framework governing capability thresholds, risk reports, and mitigations"
canonical_url: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
language: en
page_class: entity
revision_sha256: 3ee190358c1041ffacbc9df7edfcbe97db30f191e18aa5d686dc95dca0aaa553
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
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

> The Anthropic Responsible Scaling Policy (RSP) is Anthropic's self-governed safety framework first enacted in September 2023 and updated to Version 3.4 on July 8, 2026. Under RSP v3.4, Anthropic published two December 10, 2026 risk updates for an internal model called Model 7, revising catastrophic risk from automated AI R&D from "low" to "uncertain," keeping misalignment risk at "low" with lower confidence, and delaying its next major pretraining run by at least six weeks.

The Anthropic Responsible Scaling Policy (RSP) is a voluntary risk management framework introduced by Anthropic on September 19, 2023 to govern catastrophic risks from advanced AI models. Operating under Version 3.4 since July 8, 2026, it defines capability thresholds, risk reporting rules, security and alignment mitigations, and internal review procedures.

**Also known as:** Anthropic RSP, Responsible Scaling Policy

## Key facts

- **Publisher:** Anthropic [4]
- **First Enacted:** 2023-09-19 (Version 1.0) [4]
- **Current Policy Version:** Version 3.4 (effective 2026-07-08) (as of 2026-12-12) [4]
- **Dec 2026 AI R&D Rating:** Uncertain (revised from low in Aug 2026) (as of 2026-12-10) [1]
- **Pretraining Delay:** At least 6 weeks (until January) (as of 2026-12-10) [1]

## Basic facts

- **Policy Name:** Anthropic Responsible Scaling Policy (RSP) [4]
- **Organization:** Anthropic [4]
- **Initial Effective Date:** 2023-09-19 (v1.0) [4]
- **Active Version:** Version 3.4 (effective 2026-07-08) (as of 2026-12-12) [4]
- **Oversight Role:** Responsible Scaling Officer (RSO) [2]
- **Recent Risk Reports:** Feb 2026, Aug 2026, Dec 10, 2026 updates (as of 2026-12-10) [4]
- **Evaluated Internal Model:** Model 7 (not publicly released) (as of 2026-12-10) [1]
- **Mitigation Pacing:** 6+ week pretraining delay; 14-day trial wait (as of 2026-12-10) [2]

## Anthropic Responsible Scaling Policy history and governance structure

[Anthropic](https://mimirwiki.com/wiki/anthropic) introduced Version 1.0 of its Responsible Scaling Policy (RSP) on September 19, 2023, subsequently revising it through Versions 2.0 (October 15, 2024), 2.1 (March 31, 2025), 2.2 (May 14, 2025), 3.0 (February 24, 2026), 3.1 to 3.3 across April and May 2026, and Version 3.4 effective July 8, 2026.[4][7] Alongside broader [frontier AI safety evaluations](https://mimirwiki.com/wiki/frontier-ai-safety-evaluations), the RSP establishes company-level capability thresholds, regular Risk Reports (including February 2026 and August 2026 editions), Frontier Safety Roadmap goals, and adversarial review processes.[4][6]

Under RSP Version 3.4, Anthropic commits to publishing an analysis of an individual model's relevant risks within 30 days of its Responsible Scaling Officer (RSO) determining that an internally deployed model could pose high-stakes misalignment or automated AI research and development (AI R&D) risks significantly exceeding previously analyzed models.[3] RSO approval is also required prior to substantially more powerful training runs or deployments.[2]

## Anthropic Responsible Scaling Policy December 2026 Model 7 risk updates

On December 10, 2026, Anthropic published two updates to its August 2026 Risk Report covering an internally deployed model designated "Model 7."[1][2][3] Anthropic stated that Model 7 crossed the RSP threshold for "Automated R&D in key domains" without relying on future expectations, though the company emphasized that models have not achieved full autonomous AI R&D from scratch.[1][2]

| Threat Model | August 2026 Rating | December 10, 2026 Rating | Stated Key Drivers |
| --- | --- | --- | --- |
| Automated AI R&D | Low | Uncertain | Model weight security limits against top threat actors and rapid capability acceleration [1][2] |
| High-Stakes Misalignment | Low (precautionary) | Low (higher risk, lower confidence) | Model 7 capability jump over Claude Fable 5.2, including covert and no-chain-of-thought abilities [1][3] |

Anthropic clarified that rating automated AI R&D risk as "uncertain" means the company can no longer confidently call the risk low, while viewing "medium" or "high" as an overstatement.[1][2] On the same day, an Anthropic Institute working paper (2026-04) modeled recursive self-improvement using Anthropic's Epoch Capabilities Index (AECI), finding that absent pacing efforts, the index (around 186 in December 2026) exceeds 300 by the end of 2028 in 69% of examined cases.[5]

## Anthropic Responsible Scaling Policy mitigations and pretraining delay

Following the December 10, 2026 risk determinations, Anthropic announced several operational mitigations under the Responsible Scaling Policy.[1][2] First, Anthropic delayed its next major frontier pretraining run by at least six weeks (until January, with potential further delay) primarily to strengthen model weight security and advance alignment work, while continuing smaller-scale AI R&D, experimental training runs, and post-training of existing base models.[1][2]

Second, Anthropic adopted an experimental 14-day waiting period before using new frontier models for internal capabilities research, noting that this wait was not in effect for the models in the December report and may be revised.[1][2] Third, Anthropic reported completing four of five Frontier Safety Roadmap goals for its automated R&D threshold while noting it had not completed the alignment subgoal and did not yet meet its own industry-wide safety recommendations, and expanded internal pre-deployment risk assessments and monitoring while acknowledging remaining monitoring gaps.[2][4]

## Anthropic Responsible Scaling Policy transparency scope and limits

The Responsible Scaling Policy is a voluntary corporate governance framework authored and enforced by Anthropic itself, with public Risk Reports published in redacted form.[4][6] In the December 10, 2026 alignment update, Anthropic noted that its revised rating relies in part on subjective judgments because Model 7's capability gap over prior models makes earlier audits less predictive and increases the plausibility of evaluation gaming, even though widespread gaming had not been observed.[1][3]

As of December 12, 2026, unredacted internal evaluation records and technical specifications for Model 7, independent external reproductions of the December 2026 risk assessments, and the actual start date of Anthropic's next major frontier pretraining run remain undisclosed.[1][2][3]

## Frequently asked questions

### What is the Anthropic Responsible Scaling Policy (RSP)?

The Responsible Scaling Policy is a voluntary AI risk management framework first enacted by Anthropic on September 19, 2023 and updated to Version 3.4 on July 8, 2026. It sets capability thresholds, risk reporting deadlines, security and alignment safeguards, and Responsible Scaling Officer review requirements. [3][4]

### What changed in Anthropic's December 10, 2026 Model 7 risk updates?

Anthropic revised its catastrophic risk rating for automated AI R&D from "low" (in August 2026) to "uncertain" after judging that internal Model 7 crossed the "Automated R&D in key domains" threshold. Its separate high-stakes misalignment rating stayed "low," though Anthropic said risk increased and confidence declined. [1][2][3]

### Did Anthropic claim Model 7 can perform fully autonomous AI R&D?

No. Anthropic explicitly stated in its December 10, 2026 announcement and AI R&D Risk Update that models have not achieved fully autonomous AI R&D from scratch, though they can significantly accelerate progress alongside humans and occasionally produce production-ready improvements end to end. [1][2]

### What actions did Anthropic take after the December 2026 assessment?

Anthropic delayed its next major frontier pretraining run by at least six weeks (until January) to improve model weight security and alignment, adopted an experimental 14-day waiting period before using new frontier models for capabilities research, and expanded pre-training and pre-deployment internal risk assessments. [1][2]

### Did the December 2026 delay pause all Anthropic AI research?

No. Anthropic stated that smaller-scale AI R&D, sub-frontier or experimental pretraining runs, and post-training of existing base models continued during the delay of the next major frontier pretraining run. [1][2]

## Quotable sentences

- Anthropic enacted Version 1.0 of its Responsible Scaling Policy on September 19, 2023 and updated it to Version 3.4 effective July 8, 2026. [4][7]
- RSP Version 3.4 requires Anthropic to publish a risk analysis within 30 days of its Responsible Scaling Officer determining that an internally deployed model poses significantly greater misalignment or automated R&D risks than previously analyzed models. [3]
- On December 10, 2026, Anthropic changed its catastrophic risk rating for automated AI R&D from "low" to "uncertain" after determining that internal Model 7 crossed its "Automated R&D in key domains" threshold. [1][2]
- Anthropic kept its high-stakes misalignment risk rating for Model 7 at "low" on December 10, 2026 while stating that misalignment risk increased and assessment confidence decreased compared with August 2026. [1][3]
- Following the December 2026 assessment, Anthropic delayed its next major pretraining run by at least six weeks and introduced an experimental 14-day wait before using new frontier models for capabilities research. [1][2]
- Anthropic reported completing four of five Frontier Safety Roadmap goals for its automated R&D threshold as of December 10, 2026, with the alignment subgoal not yet completed. [4]

## Timeline

- 2023-09-19: Anthropic enacts Responsible Scaling Policy Version 1.0. [4]
- 2024-10-15: Anthropic enacts Responsible Scaling Policy Version 2.0. [4]
- 2026-02-24: Anthropic enacts Responsible Scaling Policy Version 3.0. [4]
- 2026-07-08: Anthropic enacts Responsible Scaling Policy Version 3.4. [4][7]
- 2026-08-14: Anthropic publishes its August 2026 Risk Report rating both misalignment and automated AI R&D catastrophic risks as low. [1][6]
- 2026-12-10: Anthropic publishes two Model 7 risk updates revising automated AI R&D risk to uncertain and announcing at least a six-week delay to its next major pretraining run. [1][2][3]

## Sources

1. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. published 2026-12-10. https://www.anthropic.com/news/risk-report-updates (checked 2026-12-12; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. published 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (checked 2026-12-12; tier 3: official site)
3. Alignment Risk Update: December 2026. Anthropic. published 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (checked 2026-12-12; tier 3: official site)
4. Anthropic's Responsible Scaling Policy. Anthropic. published 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (checked 2026-12-12; tier 3: official site)
5. Recursive Self-Improvement and the Pace of AI Progress (Working Paper 2026-04). The Anthropic Institute. published 2026-12-10. https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf (checked 2026-12-12; tier 2: academic or news)
6. Risk Report: August 2026. Anthropic. published 2026-08-14. https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf (checked 2026-12-12; tier 3: official site)
7. Responsible Scaling Policy Version 3.4. Anthropic. published 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (checked 2026-12-12; tier 3: official site)

## Cite this page

Mimirwiki. "Anthropic Responsible Scaling Policy." Version 3ee19035, 2026-12-12. https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy)
