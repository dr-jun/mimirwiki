---
title: "RepurAgent"
subtitle: "Human-supervised multi-agent AI system for computational drug repurposing research"
canonical_url: https://mimirwiki.com/wiki/repuragent
language: en
page_class: entity
revision_sha256: 9f072b3dbe12d30fdb0407bdcd4f32d8960c5dc0598128a3c7607e1053731e4e
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/repuragent.md
  txt: https://mimirwiki.com/wiki/repuragent.txt
  json: https://mimirwiki.com/wiki/repuragent.json
  jsonld: https://mimirwiki.com/wiki/repuragent.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/repuragent
  ja: https://mimirwiki.com/ja/wiki/repuragent
  zh: https://mimirwiki.com/zh/wiki/repuragent
  es: https://mimirwiki.com/es/wiki/repuragent
  de: https://mimirwiki.com/de/wiki/repuragent
  fr: https://mimirwiki.com/fr/wiki/repuragent
  pt: https://mimirwiki.com/pt/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  it: https://mimirwiki.com/it/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/wiki/repuragent](https://mimirwiki.com/wiki/repuragent)

# RepurAgent

> RepurAgent is an open-source, human-in-the-loop multi-agent AI framework developed by Uppsala University and REMEDi4ALL collaborators for drug repurposing research. Documented in a bioRxiv preprint (latest version 2, August 13, 2026) with no confirmed Nature publication, its reported leukemia, COVID-19, and rare-disease results represent researcher-reported computational and retrospective evaluations rather than confirmed clinical treatments.

RepurAgent (also styled Repuragent in its source repository) is a hierarchical, human-supervised multi-agent AI system designed to support computational drug repurposing research, from hypothesis generation to experimental analysis. Developed by researchers from Uppsala University's Pharmaceutical Bioinformatics Research Group and collaborating European institutions within the EU-funded REMEDi4ALL consortium, the system combines a planning agent and a supervisor agent with four specialized sub-agents for research, prediction, data analysis, and reporting. As of December 23, 2026, the project is documented in a bioRxiv preprint (version 1 posted April 22, 2026; version 2 posted August 13, 2026), with no peer-reviewed journal publication confirmed. Its local single-user codebase is distributed on GitHub under the MIT License, while its companion web repository carries no license file.

**Also known as:** Repuragent, Drug Repurposing Agentic System, 레퍼에이전트

## Key facts

- **Preprint DOI:** 10.64898/2026.04.20.719538 (bioRxiv v1 & v2) [1]
- **Latest preprint version:** v2 (posted 2026-08-13) [1]
- **Local repository license:** MIT License (pharmbio/repuragent) [5]
- **Web repository license:** No license file present (pharmbio/repuragent-web) (as of 2026-12-23) [6]

## Basic facts

- **Developers:** Pharmaceutical Bioinformatics Research Group (Uppsala University) and REMEDi4ALL collaborators [2]
- **Preprint status:** bioRxiv preprint (v1: 2026-04-22; v2: 2026-08-13); no peer-reviewed publication confirmed [1]
- **Corresponding author:** Ola Spjuth (Uppsala University) [2]
- **Architecture:** Planning, supervisor, and 4 sub-agents (research, prediction, data, report) [1]
- **Local codebase license:** MIT License (Copyright 2026 pharmb.io) [5]
- **Web codebase license:** None detected [6]
- **Consortium context:** REMEDi4ALL (Horizon Europe grant 101057442) [1]
- **Hosted infrastructure:** SciLifeLab Serve (manual account approval required) [4]

## RepurAgent overview and research context

RepurAgent was created by a multi-institution research team led from the Department of Pharmaceutical Biosciences and Science for Life Laboratory (SciLifeLab) at Uppsala University, alongside collaborators from Karolinska Institutet, Chemical Biology Consortium Sweden, Fraunhofer ITMP, the University of Helsinki (FIMM), University Medical Centre Göttingen, and Pixl Bio AB.[1][2] SciLifeLab is a Swedish national life-science research infrastructure founded in 2010 by Karolinska Institutet, KTH Royal Institute of Technology, Stockholm University, and Uppsala University.[8] The project is grounded in tools, data, and standard operating procedures (SOPs) developed within REMEDi4ALL, an EU-funded drug repurposing platform supported by Horizon Europe grant 101057442.[1][7]

In the competing-interest statement of both bioRxiv preprints, two authors (Jordi Carreras Puigvert and Ola Spjuth) declare ownership in Pixl Bio AB.[1][2] The project documentation describes RepurAgent as a proof-of-concept framework designed to orchestrate multi-step computational workflows under human-in-the-loop supervision rather than replacing human scientists or acting as an autonomous drug-discovery model.[1][4]

## RepurAgent multi-agent architecture and Version 2 updates

According to the bioRxiv preprints and the GitHub repository README, RepurAgent uses a hierarchical multi-agent design comprising a planning agent, a supervisor agent, and four specialized sub-agents.[1][4]

| Component | Documented role |
| --- | --- |
| Planning agent | Breaks requests into executable workflows using SOPs, literature, and prior episodes |
| Supervisor agent | Writes step briefs, delegates tasks to sub-agents, checks outputs, and tracks `plan.md` |
| Research agent | Runs literature searches, SOP retrieval, disease-ID resolution, and knowledge-graph mining (OpenTargets, ChEMBL, UniProt, Reactome, KEGG, GWAS) |
| Prediction agent | Executes pre-trained CPSign ADMET models (CYP inhibition, hERG, Ames, P-gp, PAMPA, BBB, solubility, lipophilicity) |
| Data agent | Inspects uploaded tables, scores and ranks candidates, runs statistics, and plots figures |
| Report agent | Compiles run outputs into an evidence-linked final summary |

The README notes that Version 2 introduced file-backed plan tracking (`plan.md`), a persistent UI task monitor, context isolation between the supervisor and sub-agents, and an ensemble SOP retriever combining BM25 and dense ParentDocument search across 11 REMEDi4ALL SOP documents (expanded from 4).[4] Episodic memory stores successful plans only when a user explicitly selects "Remember this plan," and conversation state is checkpointed in SQLite.[4] The hosted multi-user web instance runs on SciLifeLab Serve and requires manual account approval, while the local single-user application runs via Docker or Python 3.12+ with an OpenAI API key and Java Runtime Environment (for CPSign).[4]

## RepurAgent researcher-reported case studies (preprint versions 1 and 2)

Both bioRxiv preprints report evaluations across three disease scenarios, with revised claims and updated metrics between version 1 (posted April 22, 2026) and version 2 (posted August 13, 2026).[1][2] All figures below are researcher-reported computational, retrospective, or expert-evaluation results from the preprints, not confirmed clinical efficacy or approved treatments.[1][2]

- **Acute Myeloid Leukemia (AML):** In version 1 (also mirrored on the Uppsala group's publication page), researchers reported recovering up to 97% of disease-relevant pathways identified by Google Co-Scientist within 60 minutes.[2][3] In version 2, the abstract replaced that summary with a blinded expert evaluation stating that RepurAgent produced more novel and mechanistically credible candidates than a vanilla LLM baseline.[1]
- **COVID-19 antiviral screen (retrospective):** Researchers reported adaptive experimental collaboration prioritizing compounds without predefined thresholds and flagging confounders missed in manual review, with AUC-ROC reported up to 0.98 in version 1 and up to 0.99 in version 2.[1][2]
- **Multiple Sulfatase Deficiency (MSD):** From a set of 5,000 compounds, researchers reported prioritizing 82 high-confidence candidates in version 1 and 81 in version 2, described as corroborated by domain experts.[1][2]

In the version 2 revision footnotes, the authors explicitly narrowed their claims, removing language suggesting end-to-end autonomous discovery and clarifying that several evaluation endpoints serve as proxies rather than proof of clinical translation.[1]

## RepurAgent publication status, licensing, and open items

As of December 23, 2026, RepurAgent's primary scientific record confirmed via direct access is the bioRxiv preprint `10.64898/2026.04.20.719538` (version 1 posted April 22, 2026; version 2 posted August 13, 2026), which bioRxiv lists under a CC-BY 4.0 International license.[1][2] No peer-reviewed Nature journal article or Nature DOI was confirmed during source checks on December 23, 2026; therefore this entry relies solely on the bioRxiv preprints and repository records.[1][2][3]

Direct inspection of GitHub repositories shows differing licensing as of December 23, 2026: the local single-user repository `pharmbio/repuragent` includes a `LICENSE` file placing it under the **MIT License** (`Copyright (c) 2026 pharmb.io`), whereas the companion web repository `pharmbio/repuragent-web` contains no `LICENSE` file.[4][5][6] Independent third-party benchmark replication, prospective wet-lab clinical validation of prioritized candidates, and peer-review status remain unconfirmed in the reviewed sources.[1][2]

## Frequently asked questions

### Has RepurAgent been published in Nature?

No peer-reviewed Nature publication or Nature DOI was confirmed in the sources checked on December 23, 2026. The verified scientific record consists of the bioRxiv preprint 10.64898/2026.04.20.719538 (version 1 posted April 22, 2026; version 2 posted August 13, 2026). [1][2][3]

### Do RepurAgent's AML, COVID-19, or MSD findings prove clinical treatments?

No. The reported results for Acute Myeloid Leukemia, retrospective COVID-19 screening, and Multiple Sulfatase Deficiency are computational, retrospective, or expert-corroborated preprint evaluations reported by the authors, not clinical trials or confirmed medical treatments. [1][2]

### What software license covers RepurAgent on GitHub?

The local single-user repository pharmbio/repuragent is distributed under the MIT License (Copyright 2026 pharmb.io). As of December 23, 2026, the companion web repository pharmbio/repuragent-web does not include a license file. [5][6]

### How do bioRxiv version 1 and version 2 differ?

Version 2 (August 13, 2026) narrowed claims regarding autonomous discovery, clarified that some endpoints are proxies, added non-agentic baselines and a blinded expert evaluation for AML, and updated reported figures from AUC-ROC up to 0.98 to 0.99 for COVID-19 and from 82 to 81 candidates for MSD. [1][2]

## Quotable sentences

- RepurAgent is documented in bioRxiv preprint 10.64898/2026.04.20.719538 (v1 posted April 22, 2026; v2 posted August 13, 2026), with no peer-reviewed Nature publication confirmed as of December 23, 2026. [1][2]
- RepurAgent uses a planning agent, a supervisor agent, and four specialized sub-agents (research, prediction, data, and report) under human-in-the-loop supervision. [1][4]
- The local repository pharmbio/repuragent is licensed under the MIT License, whereas pharmbio/repuragent-web carries no license file as of December 23, 2026. [5][6]
- RepurAgent draws on data, tools, and 11 standard operating procedures from the EU-funded REMEDi4ALL consortium (Horizon Europe grant 101057442). [1][4][7]
- In the bioRxiv v2 preprint, researchers reported COVID-19 retrospective screening AUC-ROC up to 0.99 and 81 prioritized MSD candidates out of 5,000 compounds (compared with 0.98 and 82 in v1). [1][2]
- All reported disease case-study results are author-reported preprint evaluations rather than confirmed clinical treatments. [1][2]

## Timeline

- 2026-04-22: bioRxiv preprint version 1 (10.64898/2026.04.20.719538v1) is posted. [2]
- 2026-08-13: bioRxiv preprint version 2 (10.64898/2026.04.20.719538v2) is posted with narrowed claims and revised validation metrics. [1]

## Sources

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. published 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (checked 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. published 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (checked 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). published 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (checked 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (checked 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (checked 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (checked 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (checked 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (checked 2026-12-23; tier 2: academic or news)

## Cite this page

Mimirwiki. "RepurAgent." Version 9f072b3d, 2026-12-23. https://mimirwiki.com/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/wiki/repuragent](https://mimirwiki.com/wiki/repuragent)
