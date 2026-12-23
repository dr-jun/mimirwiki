---
title: "FlyGate"
subtitle: "Open-source AI agent workflow connecting pre-market drug binding prediction and post-market adverse event review"
canonical_url: https://mimirwiki.com/wiki/flygate
language: en
page_class: entity
revision_sha256: 0d446fbe3995798cede6f144c952693ff475ff9909f5a37ccad7885df2dfcc7e
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/flygate.md
  txt: https://mimirwiki.com/wiki/flygate.txt
  json: https://mimirwiki.com/wiki/flygate.json
  jsonld: https://mimirwiki.com/wiki/flygate.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/flygate
  ja: https://mimirwiki.com/ja/wiki/flygate
  zh: https://mimirwiki.com/zh/wiki/flygate
  es: https://mimirwiki.com/es/wiki/flygate
  de: https://mimirwiki.com/de/wiki/flygate
  fr: https://mimirwiki.com/fr/wiki/flygate
  pt: https://mimirwiki.com/pt/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  it: https://mimirwiki.com/it/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/wiki/flygate](https://mimirwiki.com/wiki/flygate)

# FlyGate

> FlyGate is an Apache-2.0 open-source AI agent workflow linking pre-market binding prediction (FlyDiscovery) with post-market FDA FAERS adverse event triage (FlyVigilance) and a three-stage claim critic. Team FlyGate won the hackathon held alongside AI Day Seoul in November 2026, receiving an NVIDIA DGX Spark system. According to project materials, evaluation metrics are self-reported replays, not live monitoring or clinical advice.

FlyGate (Project-FlyGate) is an open-source (Apache-2.0) agentic AI software project developed in South Korea that connects pre-market drug-target binding prediction (FlyDiscovery) and post-market adverse event review (FlyVigilance) in a single workflow designed to reject claims that go beyond supporting evidence. Its source code and documentation are published on GitHub with a web dashboard at flygate.kr and a local command-line interface (CLI) requiring an NVIDIA API key.

**Also known as:** Project-FlyGate, FlyDiscovery, FlyVigilance

## Key facts

- **License:** Apache-2.0 (open source) [5]
- **Modules:** FlyDiscovery (pre-market) + FlyVigilance (post-market) [5]
- **Hackathon award:** Winner (NVIDIA DGX Spark) at AI Day Seoul 2026 hackathon (finals Nov. 10, 2026) (as of 2026-11-15) [1]
- **FAERS data scope (self-reported):** 2012Q4 to 2026Q2 (55 quarters; 17,585,242 unique cases) (as of 2026-09-28) [6]
- **Runtime requirement:** macOS, Linux, or Windows WSL; Python 3.10+; NVIDIA API key (TypeSafe key optional) [5]

## Basic facts

- **Project Name:** FlyGate (Project-FlyGate) [5]
- **Components:** FlyDiscovery (pre-market) and FlyVigilance (post-market) [5]
- **License:** Apache-2.0 [5]
- **Team Composition:** 5-person team of drug-discovery/medical AI researchers and a practicing pharmacist [2]
- **Award:** Hackathon winner, NVIDIA DGX Spark recipient (AI Day Seoul 2026) (as of 2026-11-15) [1]
- **Core Technologies:** NVIDIA Nemotron, BioNeMo NIM, Agent Skills, NemoClaw/OpenShell/OpenClaw, TypeSafe AI Jev [7]
- **Website:** https://flygate.kr/ [4]
- **Repository:** github.com/Team-FlyGate/Project-FlyGate [5]

## FlyGate overview, team composition, and 2026 hackathon award

**FlyGate** (`Project-FlyGate`) is an open-source (Apache-2.0) AI agent project that links pre-market drug candidate binding analysis and post-market adverse event review into one workflow, using a critic layer to block conclusions that exceed the cited evidence.[4][5] According to Digital Insight (November 11, 2026), Team FlyGate is a five-person team composed of drug-discovery and medical AI researchers and a practicing pharmacist; project documentation further describes backgrounds spanning bio-data analysis, single-cell and spatial omics, pathology and radiology AI research, hospital data science, and pharmacy domain review.[2][5]

In November 2026, FlyGate won a hackathon co-hosted by [NVIDIA](https://mimirwiki.com/wiki/nvidia) and Fastcampus (Day1Company), with finals held on November 10, 2026 at COEX in Seoul during NVIDIA AI Day Seoul 2026.[1][2] According to the NVIDIA official blog (dated November 15, 2026 on the page) and Blockchain.News (November 16, 2026), five finalists built agents using the OpenShell runtime, and the winning team, FlyGate, received an NVIDIA DGX Spark system.[1][3]

Sources use different names for the hackathon event:[1][2][3][4] - **NVIDIA official blog** (November 15, 2026) and **Blockchain.News** (November 16, 2026): "Hangul Day hackathon" (co-hosted with Fastcampus).[1][3] - **Digital Insight** (November 11, 2026): "Agentic AI 해커톤" (Agentic AI Hackathon), held in the Agentic AI 10x Bootcamp Community Day program of NVIDIA AI Day Seoul 2026.[2] - **Project site and repository** (`flygate.kr`, GitHub README): "NVIDIA Korea Agentic AI Hackathon 2026" (and "NVIDIA Agentic AI Hackathon 2026" in award graphics).[4][5]

## FlyGate two-stage architecture and NVIDIA technology stack

According to project architecture documentation (`ARCHITECTURE.md`, v3.0.0, dated September 28, 2026), FlyGate combines two modules through the `flygate` CLI inside an **NVIDIA NemoClaw**, **OpenClaw**, and **OpenShell** deployment, using **NVIDIA Agent Skills** packaging.[5][7] Deterministic rules and SQL queries handle checks that do not require language generation, a non-autoregressive judgment model (**Jev** by TypeSafe AI) returns probabilities for fixed questions in a single pass, and **NVIDIA Nemotron** language models handle written assessment memos, domestic Korean form structuring, and safety checks.[5][7]

- **Step 1: FlyDiscovery (pre-market)**: Uses the approved PARP1 inhibitor **niraparib** as its demonstration case and invokes **NVIDIA BioNeMo NIM** models in sequence: **MSA-Search** (multiple sequence alignment), **OpenFold3** (protein-ligand structure prediction), **DiffDock** (binding-pose docking), and **Boltz-2** (binding-affinity prediction), followed by a three-stage critic powered by **NVIDIA Nemotron 3 Super** for verdict checks.[5][7]
- **Step 2: FlyVigilance (post-market)**: Processes adverse event reports from the U.S. FDA Adverse Event Reporting System (**FAERS**; project warehouse scope **2012Q4 to 2026Q2**, 55 quarters, 17,585,242 unique cases).[5][6] It checks the four ICH minimum report elements (reporter, patient, suspect drug, adverse event) by rule, looks up FDA-approved drug labels via openFDA (excluding contraindication sections from labeled adverse-reaction counts), runs a seven-question judgment call, and applies a decision policy with an **EMA Designated Medical Events (DME, 62 MedDRA preferred terms)** safety net.[7][8] Disproportionality statistics (**PRR**, **ROR**, **IC025**, and a triple-criterion **SDR** threshold: Evans criteria plus ROR025 > 1 and IC025 > 0) are computed in SQL so models cannot alter numbers.[7] Review priority is presented as a **PV class** (label status × SDR) with flags such as boxed warning, reporting bias, and literature support rather than a single letter grade alone.[7][8]
- **Korean mode and critic layer**: Includes structuring of Korean domestic report forms (MFDS notice 2023-057), Korean causality assessment algorithm ver 2.0, and a Korean 15-day reporting rule mode (based on serious adverse drug reactions where causality cannot be ruled out).[7][8] Escalated System-2 memos written by **Nemotron 3 Super** (with Ultra 550B and 3.5 Lightning 30B fallback) pass through a three-stage critic: (T1) evidence-ID existence check, (T2) numeric oracle check (±1.1% tolerance against source data), and (T3) 13 overinterpretation rules paired with **Nemotron Safety Guard 8B v3** and **Nemotron 3.5 Content Safety** (custom PV policy) checked per claim.[5][6][7]
- **Connectome visualization**: The dashboard includes a **MaleCNS v1.0** Drosophila connectome view (49,244 neurons, CC-BY 4.0) used solely to visualize agent routing topology, not as clinical evidence.[4][5][7]

## FlyGate self-reported evaluation results and conditions

All performance figures published on `flygate.kr` and in `EVALUATION.md` (dated September 28, 2026) are **project self-evaluations** produced by scripts in the repository; no independent third-party benchmark audit has been verified.[4][5][6] According to project materials, measurements were conducted under the following conditions:[4][5][6]

| Evaluation area (project materials) | Evaluation condition | Reported result |
| --- | --- | --- |
| Post-market triage (FlyVigilance) | 440 real FAERS 2026Q2 cases (250 serious, 190 non-serious), **outcome codes masked**; vs. single question to same judgment model | 247/250 serious cases reached review (vs. 234/250; McNemar p = 0.0044); human-priority queue dropped from 302 to 138 cases (p = 3.6e-48); non-serious escalated 68 to 3 [6][8] |
| Reflex judgment latency | 7-question judgment (TypeSafe AI Jev) vs. Nemotron 3.5 Lightning autoregressive generation (27 cases); dashboard also reports n=440 median | 296 ms median vs. 2,286 ms (27 cases); dashboard cites 295.7 ms median (n=440) [4][6] |
| Public reference sets (knowledge-based mode) | OMOP (387 evaluable pairs) and EU-ADR (93 pairs), drug and reaction names visible | AUC 0.960 (OMOP) and 0.983 (EU-ADR), vs. best statistical metrics 0.815 and 0.919 [6] |
| Prospective SDR check (Harpaz) | Pre-2013 legacy AERS reports (2004Q1 to 2012Q3; 57 positives, 70 negatives) | Triple-criterion SDR flagged 21/57 label changes with 1/70 false alarm (PPV 0.95) [6] |
| Overinterpretation critic injection test | 8 serious real cases with deliberately planted false claims and valid control claims | 31/31 false claims rejected; 6/6 valid controls passed (from 6/8 memos clearing the critic) [6] |
| PV policy guard layer alone | 50 hand-written sentences (not used to tune the policy); Safety Guard 8B v3 vs. Content Safety + PV policy | Accuracy 0.58 to 0.84; on injected claims, 7/7 PRR causation and 8/8 fabricated incidence caught (1/6 valid control false positive) [6] |
| Literature reading & reranking | 598 PubMed papers (vs. MEDLINE indexing); 575 papers across 30 pairs for Nemotron reranker | Study-design agreement 92.0%; top-6 relevant-paper share 0.650 to 0.850 [6] |
| Pre-market predictions (FlyDiscovery) | PARP1 PDB `4R6E` chain A + niraparib (350 CA atoms); 39 ChEMBL compounds | OpenFold3 CA RMSD 1.0 Å; DiffDock redocking 0.71 Å; Boltz-2 Spearman 0.767 [4][5] |

Project materials also report weaker pilot results: on a **SIDER 4.1** pilot (31 drugs, 64,796 pairs, 2015 label data), Evans criteria reached sensitivity **0.304** (and more than half of labeled pairs did not trigger an SDR), and on an **Open Targets 26.09** pilot (17,472 mapped pairs), the target-disease association score achieved AUC **0.559** with 68.4% of rows scoring zero.[6]

## FlyGate setup, pharmacist review log, and stated limitations

FlyGate's source code is distributed under the **Apache-2.0** license at `github.com/Team-FlyGate/Project-FlyGate`.[5] Project materials list macOS, Linux, or Windows WSL, Python 3.10+, and an **NVIDIA API key** (with a TypeSafe key listed as optional) as setup requirements.[5] Installation is documented via `./scripts/install_flygate.sh`, exposing the interactive and scripted `flygate` CLI (`discover`, `signals`, `grade`, `triage`, `critic`, `kr-causality`, and `watch`).[5] Inside its OpenShell sandbox policy (`agent/policy/flygate.yaml`), outbound connections are deny-by-default with no permitted path to email, messaging, regulatory portals, or GitHub for submitting reports externally, and the agent runs as a non-root `sandbox` user.[5][7]

According to `PHARMACIST_REVIEW.md` (dated September 28, 2026), the project incorporated 15 review items from a practicing pharmacist, including separating boxed warning severity from evidence certainty, excluding contraindication sections from labeled adverse-reaction counts, adding the 62-term EMA DME safety net, flagging reporting bias (noting, for example, that 94.9% of 2012Q4 to 2026Q2 isotretinoin-inflammatory bowel disease reports in FAERS came from lawyers), and measuring triage with outcome codes masked.[8]

Both `flygate.kr` and project documentation state clear operational limits:[4][5][7][8] - **Stored replay, not live surveillance**: The web dashboard replays saved evaluation results and is **not** a live patient monitoring system.[4] - **Not a clinical or regulatory authority**: FlyGate is a research and decision-support tool and **does not replace clinical diagnosis or regulatory decisions**.[4] - **Human final determination**: There is no automated external report submission path; final reporting and causality determinations remain with humans.[4][5][7] - **Unintegrated domestic labels**: Project documentation notes that MFDS (Korean) drug labels are not yet automatically queried because the public portal blocks automated crawling, so domestic label status is marked as unverified.[8]

## Frequently asked questions

### What is FlyGate and how are FlyDiscovery and FlyVigilance different?

FlyGate is an Apache-2.0 open-source AI agent workflow built on NVIDIA tools. FlyDiscovery covers pre-market target-structure prediction, docking, and binding-affinity evaluation using BioNeMo NIM models (demonstrated on niraparib and PARP1), while FlyVigilance covers post-market FDA FAERS adverse event triage, label lookup, disproportionality statistics, literature reading, and claim verification. [5][7]

### Can FlyGate be used for clinical diagnosis, patient monitoring, or regulatory submissions?

No. The official FlyGate site states that its dashboard replays stored evaluation results rather than performing live patient monitoring, and that FlyGate is a research and decision-support tool that does not replace clinical diagnosis or regulatory decisions. No automated external submission path exists; humans make final reporting and causality calls. [4][5][7]

### Are FlyGate's reported accuracy and triage metrics independently verified?

No independent third-party validation has been confirmed as of December 23, 2026. Figures such as 247/250 serious FAERS cases reaching review (440 cases, outcome codes masked), human-priority workload falling from 302 to 138, OMOP/EU-ADR AUC 0.960/0.983, OpenFold3 RMSD 1.0 Å, Boltz-2 Spearman 0.767, and 31/31 rejected false claims are all project self-evaluations reported in FlyGate's repository and website. [4][6]

### What award did FlyGate win in November 2026, and why do event names differ?

Team FlyGate won the hackathon co-hosted by NVIDIA and Fastcampus, with finals held on November 10, 2026 at COEX in Seoul during AI Day Seoul, and received an NVIDIA DGX Spark system. NVIDIA's official blog and Blockchain.News call it the 'Hangul Day hackathon,' Digital Insight calls it the 'Agentic AI 해커톤' (Agentic AI Hackathon), and FlyGate's own materials call it 'NVIDIA Korea Agentic AI Hackathon 2026.' [1][2][3][4][5]

### What does the fruit fly connectome screen on flygate.kr represent?

The MaleCNS v1.0 Drosophila connectome view (49,244 neurons, CC-BY 4.0) is used strictly to visualize the agent's routing topology across reflex, deliberation, and critic stages. Project documentation states it is a structural illustration tool, not clinical evidence. [4][5][7]

## Quotable sentences

- FlyGate (Project-FlyGate) is an Apache-2.0 open-source AI agent workflow connecting pre-market binding prediction (FlyDiscovery) and post-market adverse event review (FlyVigilance). [4][5]
- According to NVIDIA's official blog (dated November 15, 2026 on page) and Digital Insight (November 11, 2026), Team FlyGate won the Fastcampus-NVIDIA co-hosted hackathon at AI Day Seoul 2026 (finals November 10) and received an NVIDIA DGX Spark system. [1][2]
- Event naming varies by source: NVIDIA's blog and Blockchain.News use 'Hangul Day hackathon,' Digital Insight uses 'Agentic AI 해커톤,' and FlyGate's materials use 'NVIDIA Korea Agentic AI Hackathon 2026.' [1][2][3][4][5]
- According to Digital Insight, Team FlyGate comprises drug-discovery and medical AI researchers and a practicing pharmacist. [2]
- According to project self-evaluations on 440 real FAERS 2026Q2 cases with outcome codes masked, 247 of 250 serious cases reached review and human-priority assignments fell from 302 to 138 compared with a single question to the same judgment model. [4][6]
- According to project materials, OpenFold3 PARP1 (4R6E) CA RMSD measured 1.0 Å, Boltz-2 Spearman correlation across 39 ChEMBL compounds measured 0.767, OMOP/EU-ADR knowledge-mode AUC measured 0.960/0.983, and 31/31 planted false claims were rejected (6/6 valid controls passed). [4][5][6]
- FlyGate's official site states the dashboard replays stored evaluation results rather than live patient monitoring, and does not replace clinical diagnosis or regulatory decisions. [4]
- According to project documentation, running the flygate CLI requires macOS, Linux, or Windows WSL, Python 3.10+, and an NVIDIA API key, with no automated external report-submission path. [5][7]

## Timeline

- 2026-09-28: Project-FlyGate dates its evaluation report (EVALUATION.md), architecture spec (v3.0.0), and pharmacist review log covering 15 review items. [6][7][8]
- 2026-11-10: Hackathon finals co-hosted by Fastcampus and NVIDIA are held at COEX in Seoul during NVIDIA AI Day Seoul 2026, with Team FlyGate placing first. [2]
- 2026-11-11: Digital Insight reports FlyGate's win in the Fastcampus-NVIDIA 'Agentic AI 해커톤.' [2]
- 2026-11-15: NVIDIA's official blog wrap-up reports FlyGate won the 'Hangul Day hackathon' and received an NVIDIA DGX Spark system (followed by Blockchain.News on November 16). [1][3]

## Sources

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. published 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (checked 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). published 2026-11-11. https://ditoday.com/?p=157227 (checked 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. published 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (checked 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (checked 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (checked 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. published 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (checked 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. published 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (checked 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. published 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (checked 2026-12-23; tier 3: official site)

## Cite this page

Mimirwiki. "FlyGate." Version 0d446fbe, 2026-12-23. https://mimirwiki.com/wiki/flygate
---

Canonical page: [https://mimirwiki.com/wiki/flygate](https://mimirwiki.com/wiki/flygate)
