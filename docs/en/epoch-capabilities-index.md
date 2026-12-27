---
title: "Epoch Capabilities Index (ECI)"
subtitle: "Epoch AI's composite scale combining more than 50 AI benchmarks to track model capabilities over time"
canonical_url: https://mimirwiki.com/wiki/epoch-capabilities-index
language: en
page_class: concept
revision_sha256: f11d0ecadbd6dafc76dbecc1936b48b345942993fbc4ab9d345adf59d9964ab0
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/wiki/epoch-capabilities-index.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
  ja: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
  zh: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
  es: https://mimirwiki.com/es/wiki/epoch-capabilities-index
  de: https://mimirwiki.com/de/wiki/epoch-capabilities-index
  fr: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
  pt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  it: https://mimirwiki.com/it/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/wiki/epoch-capabilities-index](https://mimirwiki.com/wiki/epoch-capabilities-index)

# Epoch Capabilities Index (ECI)

> Developed by Epoch AI from more than 50 benchmarks on a 0-to-1 scale, the Epoch Capabilities Index (ECI) estimates broad AI capability using statistical overlap across models, anchored at Claude 3.5 Sonnet = 130 and GPT-5 = 150. Epoch AI warns that absolute values carry no standalone meaning and that scores can shift during refits, such as its December 21, 2026 update. In a December 22, 2026 analysis using that refit, Epoch AI estimated that top open-weight models under 40 billion parameters lagged the frontier trend by 11.2 months on average (90% CI: 9.8 to 12.2), widening from 6.3 months in January 2024 to 16.2 months in December 2026. Muse Glimmer 1.5 (30B) led that class at ECI 156.3, and Epoch projected Claude Fable 5-level performance in laptop-sized open models around mid-2027 (90% CI: May to November 2027) if trends hold.

The Epoch Capabilities Index (ECI) is a composite capability metric created by the nonprofit research organization Epoch AI. It combines scores from more than 50 distinct artificial intelligence benchmarks onto a single linear scale so models can be compared even after individual tests saturate.

**Also known as:** ECI, Epoch AI ECI

## Key facts

- **Creator:** Epoch AI (nonprofit research organization) [5]
- **Component benchmarks:** More than 50 distinct 0-to-1 benchmarks [1]
- **Scale anchors:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Average <40B open-weight lag:** 11.2 months (90% CI: 9.8 to 12.2) (as of 2026-12-22) [4]
- **Highest <40B open model:** Muse Glimmer 1.5 (30B), ECI 156.3 (as of 2026-12-22) [4]

## Basic facts

- **Full name:** Epoch Capabilities Index (ECI) [1]
- **Creator:** Epoch AI [1]
- **Benchmark count:** Over 50 benchmarks (0-to-1 scale) [1]
- **Anchors:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Minimum data requirement:** 4 benchmarks (general) / 2 at 5%-95% normalized (domain) [3]
- **Domain indices:** Math, Software Engineering, Cyber [7]
- **Dec. 2026 top overall:** GPT-Ada, ECI 177.4 (Dec. 21, 2026 refit) (as of 2026-12-22) [4]
- **Dec. 2026 top <40B open:** Muse Glimmer 1.5 (30B), ECI 156.3 (as of 2026-12-22) [4]

## Overview and origin

The **Epoch Capabilities Index (ECI)** is a composite metric built by **Epoch AI**, a data-first nonprofit research organization studying AI progress, scaling, and impacts.[1][5] Epoch AI created ECI to summarize broad underlying capability across many tasks, similar in spirit to a general intelligence test, so researchers can track AI progress over long timespans even after individual benchmarks reach saturation.[1][2]

Technical foundations were laid in the report and paper *A Rosetta Stone for AI Benchmarks*, which was funded by Google DeepMind and co-written with researchers from its AGI Safety & Alignment team.[1] Epoch AI notes that ECI itself is an independent Epoch AI product over which the organization holds full rights.[1] Both the underlying code repository and downloadable CSV datasets (model scores and benchmark results, updated December 27, 2026) are published publicly on Epoch AI's website.[1][3]

## Methodology and how to read ECI scores

ECI stitches together results from more than 50 distinct benchmarks scored on a 0-to-1 scale, inferring each benchmark's relative difficulty statistically wherever models overlap on multiple tests and assigning greater weight to benchmarks that carry more signal.[1][2][7] Because of the 0-to-1 requirement, Elo-based arenas such as WebDev Arena are excluded from the general fit.[7] Epoch AI requires a model to have at least four benchmark evaluations for inclusion in the general ECI, and to score between 5% and 95% (after normalization) on at least two benchmarks within a domain for a domain-specific ECI.[3]

Epoch AI rescales raw estimates so that **Claude 3.5 Sonnet = 130** and **GPT-5 = 150**, with no upper limit (similar to Elo ratings).[2][3] Key guidance for interpreting values includes:

- **Relative comparisons only:** Epoch AI states that absolute ECI scores are meaningless in isolation and should only be compared across models; likewise, absolute slope values are meaningless, while relative changes in slope indicate faster or slower progress.[2]
- **Linear index, non-linear real-world units:** While the index itself is designed to be linear (a 10-point jump from 100 to 110 represents the same model-scale step as 140 to 150), downstream quantities are not necessarily linear in ECI units. At ECI's launch, a 5-point gain roughly corresponded to a doubling of the METR time horizon.[2]
- **Domain-specific ECI scores:** For **Math**, **Software Engineering**, and other standard domain indices, Epoch AI reuses benchmark difficulty and slope parameters from the general fit and refits only model capability parameters.[3][7] **Cyber ECI** is constructed differently because it incorporates cyber-specific benchmarks outside the general ECI and updates less frequently.[3]

Independent benchmark directory **evals.report** aggregates ECI scores for comparison alongside other leaderboards; its snapshot illustrates the effect of versioned fits, listing earlier figures such as GPT-5.5 Pro at 159.3 rather than the December 21, 2026 refit figure of 163.0.[4][6]

## December 2026 analysis of laptop-sized open-weight models

On **December 22, 2026**, Epoch AI researcher Avery Yen published a Data Insight examining how quickly **open-weight models under 40 billion parameters** (sized to run locally on a 48GB MacBook Pro) match overall frontier performance on the ECI.[4] Across the period starting January 2024, top under-40B open-weight models reached the frontier trend's ECI level **11.2 months later on average** (90% confidence interval: 9.8 to 12.2 months).[4]

| Metric (December 21, 2026 refit) | Frontier models | Open-weight models (<40B) | Note |
| --- | --- | --- | --- |
| **Annual ECI growth rate** | **17.2 pts/yr** (90% CI: 16.6-17.8) | **~13.5 pts/yr** (90% CI: 10.9-14.9) | Fewer <40B record-setters widen uncertainty [4] |
| **Lag vs. frontier trend** | Baseline | **6.3 months** (Jan. 2024) to **16.2 months** (Dec. 2026) | Avg. 11.2 months (90% CI: 9.8-12.2) [4] |
| **Top ECI record holder (Dec. 2026)** | **GPT-Ada**: 177.4 (Dec. 21, 2026) | **Muse Glimmer 1.5** (30B): **156.3** (Dec. 18, 2026) | Near Claude Opus 4.6 and Gemini 3.1 Pro (Feb. 2026) [4] |

Progress diverged sharply by task type in point-in-time comparisons as of December 21, 2026:[4]

- **Agentic coding and STEM reasoning:** Small open models trailed by roughly **5 to 7 months** on **Terminal-Bench 4.1**, **FrontierCode 2.0**, and **CritPt v2**.[4] Epoch AI notes caveats: **FrontierCode 2.0** lacked scores for several period frontier models (making the gap a lower bound), and **CritPt v2** (where Muse Glimmer 1.5 scored 62.0%, ahead of Qwen4 35B-A3B) had no matching-period frontier score published as of December 22, 2026.[4]
- **Offline factual recall:** On **SimpleQA Verified**, small open models lagged by roughly **28 months**, reflecting tight scaling with parameter count rather than reasoning techniques.[4]

Earlier 2026 leaders in the under-40B category came exclusively from four labs: Google DeepMind's **Gemma** (Gemma 4 31B IT, ECI 145.9), Alibaba's **Qwen** (Qwen 3.8 27B, 150.7), Thinking Machines' **Inkling Mini** (Inkling 2 Mini, 151.0), and Meta AI's **Muse Glimmer** (Muse Glimmer 1.5, 156.3).[4] If the fitted trend holds on the same 48GB laptop class, Epoch AI estimates open models could match **Claude Fable 5** (ECI 163.6) around **mid-2027** (90% CI: **May to November 2027**).[4]

## Limitations, refits, and comparability

Epoch AI and independent observers note several structural limitations when using ECI to evaluate models:[2][7]

- **Refit drift and non-comparability across fits:** Because ECI fits benchmark difficulties and model capabilities jointly, adding new data or running a refit shifts historical scores even for models with no new test results.[7] Scores from the **December 21, 2026 ECI refit** cannot be directly compared one-for-one with pre-refit snapshots, and the Claude 3.5 Sonnet (130) and GPT-5 (150) anchors may themselves be revisited later.[2][4]
- **Specialist blind spots:** Models tuned for narrow domains may score lower on a broad composite metric despite strong performance on specialized tasks.[7]
- **Selection bias and benchmark tuning:** Developers may report only favorable scores or optimize models for popular tests; Epoch AI incorporates its own evaluations to reduce this bias, though some overestimation can remain.[7]
- **Hardware and data assumptions in projections:** The mid-2027 projection for Claude Fable 5-level laptop open models assumes 48GB laptops will still accommodate under-40B models; changes in memory efficiency, quantization, or laptop RAM could alter that timeline.[4]

## Frequently asked questions

### What is the Epoch Capabilities Index (ECI)?

ECI is a composite AI capability score developed by Epoch AI that combines results from more than 50 distinct benchmarks onto a single linear scale to compare models over long periods even as individual benchmarks saturate. [1][2]

### How is the ECI score scale anchored, and is there a maximum score?

Epoch AI rescales raw scores so that Claude 3.5 Sonnet equals 130 and GPT-5 equals 150, with no upper bound (similar to Elo). Absolute numbers have no standalone meaning and are intended only for comparing models within the same fit. [2][3]

### Can scores from before and after the December 21, 2026 ECI refit be compared directly?

No. Because ECI fits model abilities and benchmark difficulties jointly across all included data, refits shift existing scores even when a model's own benchmark results do not change, so pre-refit and post-refit values should not be directly compared. [4][7]

### How far behind frontier models are laptop-sized open-weight models according to Epoch AI?

In its December 22, 2026 analysis (December 21 refit), Epoch AI found that top open-weight models under 40 billion parameters lagged the frontier trend by 11.2 months on average (90% CI: 9.8 to 12.2), widening from 6.3 months in January 2024 to 16.2 months in December 2026. The gap was roughly 5 to 7 months on agentic coding and STEM tests but roughly 28 months on offline factual recall (SimpleQA Verified). [4]

### When does Epoch AI project laptop-sized open models might reach Claude Fable 5 performance?

Assuming current trends and 48GB laptop hardware remain comparable, Epoch AI projected that open-weight models under 40 billion parameters could match Claude Fable 5 (ECI 163.6) around mid-2027, with a 90% confidence interval of May to November 2027. [4]

### Are ECI datasets and code publicly available?

Yes. Epoch AI publishes ECI model scores and benchmark results as downloadable CSV files and maintains a public code repository, alongside interactive views for general and domain-specific scores. [1][3]

## Quotable sentences

- The Epoch Capabilities Index (ECI) combines scores from more than 50 distinct 0-to-1 AI benchmarks onto a single linear scale. [1][7]
- ECI grew out of the paper A Rosetta Stone for AI Benchmarks (funded by Google DeepMind and written with its AGI Safety & Alignment researchers), while ECI itself is an independent Epoch AI product. [1]
- Epoch AI anchors ECI scores at Claude 3.5 Sonnet = 130 and GPT-5 = 150, with no maximum score; at launch, a 5-point gain roughly corresponded to a doubling of the METR time horizon. [2][3]
- As of the December 21, 2026 ECI refit, Epoch AI estimated open-weight models under 40B parameters lagged frontier models by 11.2 months on average (90% CI: 9.8 to 12.2), widening from 6.3 months (January 2024) to 16.2 months (December 2026). [4]
- Annual ECI growth was estimated at 17.2 points per year for frontier models (90% CI: 16.6 to 17.8) versus about 13.5 points per year for under-40B open-weight models (90% CI: 10.9 to 14.9). [4]
- Muse Glimmer 1.5 (30B, released December 18, 2026) achieved ECI 156.3, the highest score among open-weight models under 40B parameters as of December 22, 2026. [4]
- Small open models trailed by roughly 5 to 7 months on Terminal-Bench 4.1, FrontierCode 2.0, and CritPt v2, and by roughly 28 months on SimpleQA Verified. [4]
- If fitted trends hold, Epoch AI projects laptop-sized open models could match Claude Fable 5 (ECI 163.6) around mid-2027 (90% CI: May to November 2027). [4]

## Timeline

- 2024-01-25: Start of Epoch AI's December 2026 lag analysis window (estimated frontier vs. <40B open-weight gap: 6.3 months). [4]
- 2026-12-06: HoneyHive Engineering publishes an updated technical overview covering ECI's benchmark requirements and limitations. [7]
- 2026-12-18: Meta AI releases Muse Glimmer 1.5 (30B), setting the under-40B open-weight ECI record at 156.3. [4]
- 2026-12-21: Epoch AI runs an ECI refit used as the basis for its December 22 open-weight gap analysis; GPT-Ada reaches 177.4. [4]
- 2026-12-22: Epoch AI publishes its Data Insight finding an 11.2-month average lag (6.3 to 16.2 months) for under-40B open-weight models. [4]
- 2026-12-27: Epoch AI's public ECI model scores and benchmark results CSV files carry a December 27, 2026 update date. [3]

## Sources

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (checked 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (checked 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (checked 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. published 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (checked 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (checked 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (checked 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. published 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (checked 2026-12-27; tier 3: official site)

## Cite this page

Mimirwiki. "Epoch Capabilities Index (ECI)." Version f11d0eca, 2026-12-27. https://mimirwiki.com/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/wiki/epoch-capabilities-index](https://mimirwiki.com/wiki/epoch-capabilities-index)
