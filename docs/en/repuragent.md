---
title: "RepurAgent"
subtitle: "AI agents that look for new uses of existing drugs"
canonical_url: https://mimirwiki.com/wiki/repuragent
language: en
page_class: entity
revision_sha256: 9bd83f1f869cdae4b555945badd855ea73f8db15fa3dc8d1b3d91eeebabbee95
date_modified: 2026-12-29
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

> RepurAgent is an Uppsala University AI system for drug repurposing that narrowed 5,159 compounds down to 81 high-confidence candidates for a rare disease in a December 23, 2026 npj Digital Medicine paper. Six specialized AI agents divide research tasks while a human scientist approves every plan before execution starts. In a blinded acute myeloid leukemia test, 18% of RepurAgent's candidates were both novel and plausible, compared with 3% for a standard language model. On published COVID-19 screening data, its ranking closely matched the experts' picks (AUC-ROC 0.987, where 1 is a perfect match). The proposed drugs still have to be tested in new laboratory experiments. The code for running RepurAgent on a local computer is free under the MIT License.

RepurAgent is an open-source AI system that helps scientists search for new medical uses for already approved drugs (drug repurposing). Researchers at Uppsala University in Sweden built RepurAgent together with the European REMEDi4ALL consortium.

**Also known as:** Repuragent, Drug Repurposing Agentic System

## Key facts

- **Developers:** Uppsala University with the European REMEDi4ALL consortium [1]
- **Peer-reviewed paper:** Published December 23, 2026 in npj Digital Medicine [1]
- **Agent architecture:** 6 coordinated AI agents with mandatory human plan approval [1]
- **Leukemia test result:** 18% novel and plausible candidates vs 3% for GPT-5.2 [1]
- **Rare disease screen:** 81 high-confidence picks from 5,159 compounds for MSD [1]
- **License and access:** Free MIT-licensed local code; approval-gated web app [6]

## Basic facts

- **System name:** RepurAgent (Drug Repurposing Agentic System) [5]
- **Developers:** Uppsala University (Pharmaceutical Bioinformatics) and REMEDi4ALL [1]
- **Journal publication:** npj Digital Medicine (December 23, 2026) [1]
- **DOI:** 10.1038/s41746-026-03749-1 [1]
- **Architecture:** 6 agents (Planning, Supervisor, Research, Prediction, Data, Report) [1]
- **Human oversight:** Scientist must approve an explicit plan before execution [1]
- **AML test (novel + plausible):** RepurAgent 18%, GPT-5.2 3%, Google Co-Scientist 12.5% [1]
- **COVID-19 ranking (AUC-ROC):** 0.987 without preset rules; 1.00 with preset rules [1]
- **MSD prioritization:** 81 high-confidence candidates from 5,159 compounds [1]
- **License:** MIT License (local code on GitHub) [6]
- **Hosted web app:** repuragent.serve.scilifelab.se (manual account approval) [5]

## What RepurAgent is

RepurAgent is an open-source multi-agent AI system built to support drug repurposing, the search for new medical uses for already approved medicines.[1][5] Researchers at Uppsala University in Sweden developed RepurAgent with tools, datasets, and standard operating procedures from the European REMEDi4ALL consortium.[1][8]

Many computational tools stop after generating an initial list of candidate drugs.[2] Uppsala University designed RepurAgent to assist across the wider research cycle, including literature searches, safety prediction, assay data analysis, and evidence-backed reporting.[1][2]

The authors posted version 1 of the preprint on bioRxiv on April 22, 2026, and updated it on August 13, 2026.[3][4] Dinh Long Huynh later presented RepurAgent at a NeurIPS 2026 workshop in Paris on December 13, 2026.[2] The peer-reviewed journal npj Digital Medicine accepted the paper on December 17, 2026, and published it on December 23, 2026.[1]

## How the six AI agents and human review work

RepurAgent splits a research request across six AI agents, which are programs that decide their next step and use tools to finish a task.[1][5] A human scientist reviews, edits, and approves an explicit plan before the agents run any analysis.[1]

| Agent | Main role |
| --- | --- |
| Planning | Breaks a user request into executable steps using protocols and past runs |
| Supervisor | Assigns each step to a specialist agent, checks outputs, and tracks progress |
| Research | Searches papers and builds graphs linking genes, proteins, pathways, and drugs |
| Prediction | Runs pre-trained models to estimate how drugs move in the body and possible toxicity |
| Data analysis | Merges experimental tables, scores compounds, and ranks drug candidates |
| Report | Compiles the final summary tied directly to collected evidence |

In version 2 of the local codebase, the supervisor saves the active workflow inside a plan file and isolates each specialist's context.[5] The system also stores episodic memory from earlier successful runs and searches 11 REMEDi4ALL standard operating procedure documents.[5]

## Published evaluation results across three diseases

The December 23, 2026 npj Digital Medicine paper evaluated RepurAgent in three disease scenarios spanning hypothesis generation and experimental data analysis.[1]

| Disease | Task | Reported result |
| --- | --- | --- |
| Acute myeloid leukemia (blood cancer) | Blinded experts scored candidates without knowing the source system | Novel and plausible picks: RepurAgent 18%, GPT-5.2 3%, Google Co-Scientist 12.5% |
| COVID-19 | Re-analyzed a published antiviral screening dataset | Closely matched expert choices without preset rules (AUC-ROC 0.987) and exactly with preset rules (1.00) |
| Multiple sulfatase deficiency (ultra-rare genetic disorder) | Ranked 5,159 compounds by repurposing potential | Flagged 81 high-confidence candidates; external experts separately corroborated 1 promising candidate |

In the leukemia evaluation, the standard language model (GPT-5.2) scored higher than RepurAgent on plausibility (0.79 vs 0.57) and developability (0.58 vs 0.40).[1] The authors explain that 37% of the standard model's top suggestions were drugs already used for acute myeloid leukemia, compared with 7% for RepurAgent.[1]

The researchers could not re-run Google Co-Scientist externally and compared RepurAgent against Co-Scientist's single published candidate set.[1] The paper notes that this comparison cannot determine overall system superiority.[1] AUC-ROC measures how accurate a ranking is on a scale from 0 to 1. The paper reports that RepurAgent reproduced expert rankings in minutes compared with several weeks of manual analysis.[1]

## Study limits and competing interests

The paper calls laboratory tests of the proposed drugs the most important next step.[1] The leukemia candidates have not been tested in experiments, and the COVID-19 case re-analyzed data that had already been published.[1]

For multiple sulfatase deficiency, outside experts singled out one of the 81 candidates as promising. The paper does not name it because of intellectual property constraints.[1] RepurAgent's suggestions are hypotheses that still have to be tested.[1]

In the paper's ethics declarations, two authors (Jordi Carreras Puigvert and Ola Spjuth) disclose ownership stakes in the Swedish company Pixl Bio AB.[1]

## How researchers access and run RepurAgent

Uppsala University releases the local single-user version of RepurAgent on GitHub under the MIT License, allowing free download and local execution.[5][6] Running RepurAgent locally requires either Docker Desktop or Python 3.12 or higher with a Java runtime for the CPSign prediction models, along with an OpenAI API key.[5]

Local runs store conversations, uploaded files, and databases directly on the user's computer and serve the workspace only on the local machine.[5] Uppsala University also hosts a browser-based version at repuragent.serve.scilifelab.se that requires no local installation, though staff manually verify and approve new account requests.[1][5] Developers can inspect the hosted web version's source code in the separate pharmbio/repuragent-web repository on GitHub.[1][5][7]

## Frequently asked questions

### What is RepurAgent?

RepurAgent is an open-source multi-agent AI system created by Uppsala University and the REMEDi4ALL consortium to help scientists find new medical uses for existing drugs. Six specialized agents handle planning, literature research, safety prediction, data analysis, and reporting under human supervision. [1][5][8]

### Has RepurAgent found a new drug?

No. RepurAgent has ranked candidate drugs, and none of them has become a treatment. It narrowed 5,159 compounds to 81 candidates for multiple sulfatase deficiency, and the paper says laboratory experiments are still needed. [1]

### Is RepurAgent published in a peer-reviewed journal?

Yes, the peer-reviewed journal npj Digital Medicine accepted the RepurAgent study on December 17, 2026, and published it on December 23, 2026. The authors previously posted two preprint versions on bioRxiv in April and August 2026. [1][3][4]

### How does RepurAgent compare with Google Co-Scientist?

In the acute myeloid leukemia evaluation, blinded experts rated 18% of RepurAgent's candidates as both novel and plausible, compared with 12.5% for Google Co-Scientist and 3% for GPT-5.2. The authors note they evaluated Co-Scientist on a single published candidate list, so the comparison does not determine overall system superiority. [1]

### Is RepurAgent free to use?

Uppsala University provides RepurAgent's local source code free under the MIT License, though local users supply their own OpenAI API key. Researchers can also apply for the hosted web version at SciLifeLab, where staff approve accounts manually. [5][6][7]

### Does RepurAgent need a human?

Yes, RepurAgent requires human oversight at the start of every task. A scientist must review and approve an explicit execution plan before the six AI agents run searches, predictions, or data analyses. [1][5]

## Quotable sentences

- Uppsala University researchers published the peer-reviewed RepurAgent study in npj Digital Medicine on December 23, 2026, after acceptance on December 17, 2026. [1]
- RepurAgent uses six specialized AI agents and requires a human scientist to approve an explicit plan before executing tasks. [1][5]
- In a blinded acute myeloid leukemia test, 18% of RepurAgent candidates were rated both novel and plausible, compared with 3% for GPT-5.2 and 12.5% for Google Co-Scientist. [1]
- GPT-5.2 scored higher than RepurAgent on overall plausibility (0.79 vs 0.57) and developability (0.58 vs 0.40) largely because 37% of GPT-5.2 picks were known leukemia drugs versus 7% for RepurAgent. [1]
- On retrospective COVID-19 screening data, RepurAgent matched expert compound rankings with an AUC-ROC of 0.987 without preset rules and 1.00 with preset rules. [1]
- For multiple sulfatase deficiency, RepurAgent narrowed 5,159 compounds to 81 high-confidence candidates, and external experts corroborated one promising candidate whose name is undisclosed for intellectual property reasons. [1]
- Uppsala University distributes RepurAgent's local code under the MIT License and hosts a manually approved web version whose source code is published on GitHub. [5][6][7]

## Timeline

- 2026-04-22: Uppsala University researchers posted version 1 of the RepurAgent preprint on bioRxiv. [4]
- 2026-08-13: The authors released version 2 of the RepurAgent preprint on bioRxiv. [3]
- 2026-12-13: Dinh Long Huynh presented RepurAgent at the NeurIPS 2026 ML4Molecules workshop in Paris. [2]
- 2026-12-17: The peer-reviewed journal npj Digital Medicine accepted the RepurAgent manuscript. [1]
- 2026-12-23: npj Digital Medicine published the peer-reviewed RepurAgent paper online with DOI 10.1038/s41746-026-03749-1. [1]

## Sources

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. published 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (checked 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. Uppsala University. published 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (checked 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. published 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (checked 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. published 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (checked 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (checked 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (checked 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (checked 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (checked 2026-12-29; tier 2: academic or news)

## Cite this page

Mimirwiki. "RepurAgent." Version 9bd83f1f, 2026-12-29. https://mimirwiki.com/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/wiki/repuragent](https://mimirwiki.com/wiki/repuragent)
