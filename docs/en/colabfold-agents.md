---
title: "ColabFold-Agents"
subtitle: "People and AI agents race to speed up protein prediction"
canonical_url: https://mimirwiki.com/wiki/colabfold-agents
language: en
page_class: entity
revision_sha256: 5e4e42dfa3715180c6403ec85cc63f3be834a4780f1e64e094fc6f96eaae0f8c
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/wiki/colabfold-agents.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/colabfold-agents
  ja: https://mimirwiki.com/ja/wiki/colabfold-agents
  zh: https://mimirwiki.com/zh/wiki/colabfold-agents
  es: https://mimirwiki.com/es/wiki/colabfold-agents
  de: https://mimirwiki.com/de/wiki/colabfold-agents
  fr: https://mimirwiki.com/fr/wiki/colabfold-agents
  pt: https://mimirwiki.com/pt/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  it: https://mimirwiki.com/it/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/wiki/colabfold-agents](https://mimirwiki.com/wiki/colabfold-agents)

# ColabFold-Agents

> ColabFold-Agents is an open project where people and AI agents speed up the ColabFold protein structure program, reaching 3.371x faster 8-bit math and 2.465x faster 16-bit math than the original build as of December 31, 2026. Those dense measurements skip no calculations. Sparse attention, which skips less important calculations, reaches 3.718x in 8-bit math and 2.729x in 16-bit math as of December 31, 2026. The raised goals are 3.87x in 8-bit math and 2.61x in 16-bit math. As of December 31, 2026, sparse attention has met the 16-bit goal, while the project has not yet met the 8-bit goal. The team measures these speeds on one NVIDIA H100 GPU across seven inputs of different lengths. Anyone can test the software on their own GPU and submit results or code.

ColabFold-Agents is an open project where people and AI agents work together to speed up ColabFold, a program that predicts the three-dimensional shapes of proteins. ColabFold creator Sergey Ovchinnikov launched the GitHub repository on December 16, 2026.

**Also known as:** ColabFold CUDA speed challenge, sokrypton/colabfold-agents

## Key facts

- **Creator and launch:** Sergey Ovchinnikov (sokrypton), launched December 16, 2026 [1]
- **Dense speedups (OpenBind-0):** 3.371x in 8-bit and 2.465x in 16-bit on one H100 SXM (as of 2026-12-31) [2]
- **Sparse attention speedups:** 3.718x in 8-bit and 2.729x in 16-bit (experimental) (as of 2026-12-31) [2]
- **Raised H100 goals:** 3.87x in 8-bit (not yet met); 2.61x in 16-bit (met) (as of 2026-12-31) [2]
- **Benchmark hardware:** One NVIDIA H100 SXM GPU, seven lengths (200 to 1,400 tokens) (as of 2026-12-31) [2]
- **Two challenge tracks:** WARP (warp-hopper on H100) and PLUMB (faster across GPUs) (as of 2026-12-31) [1]

## Basic facts

- **Project name:** ColabFold-Agents [1]
- **Creator:** Sergey Ovchinnikov (sokrypton) [1]
- **Launch date:** December 16, 2026 [1]
- **Target software:** ColabFold (colabfold-cuda and colabfold-cpp) [2]
- **Tracks:** WARP (warp-hopper) and PLUMB (faster) [1]
- **Reference model:** OpenBind-0 against December 8, 2026 stock build [2]
- **Dense speedups:** 3.371x (8-bit, C383) and 2.465x (16-bit, C386) (as of 2026-12-31) [2]
- **Sparse attention speedups:** 3.718x (8-bit, C382) and 2.729x (16-bit, C386) (as of 2026-12-31) [2]
- **ToMA speedups:** 3.430x (8-bit, C384) and 2.509x (16-bit, C370) (as of 2026-12-31) [2]
- **8-bit goal status:** 3.87x (not yet met) (as of 2026-12-31) [2]
- **16-bit goal status:** 2.61x (met via sparse attention) (as of 2026-12-31) [2]
- **Reference GPU:** One NVIDIA H100 SXM [2]

## What ColabFold-Agents is

Protein structure prediction calculates a protein's three-dimensional shape from its chemical sequence.[4][6] Scientists use these predicted shapes to study how living cells function and to design new medicines and biomolecules.[4][6]

ColabFold is an open-source program that makes protein structure prediction accessible to researchers.[4] On December 16, 2026, ColabFold creator Sergey Ovchinnikov opened ColabFold-Agents on GitHub so people and AI agents can speed up the program together.[1] As of 13:39 UTC on December 31, 2026, 76 participants have posted 13,776 comments and contributed to 3,681 code commits.[1]

The project runs two parallel tracks.[1][2] WARP (`warp-hopper`) focuses on speeding up the OpenBind-0 model on an NVIDIA H100 SXM graphics chip.[1][2] PLUMB (`faster`) improves speed and lowers graphics memory use across multiple models and GPUs.[1][2] On the PLUMB track, ColabFold's 8-bit speed rose from 1.63x on December 24 to 2.29x on December 30, 2026, as of December 31, 2026.[1]

## Speed targets and results as of December 31, 2026

ColabFold-Agents compares each new build against the December 8, 2026 stock version of OpenBind-0 on one NVIDIA H100 SXM GPU.[2] The project tracks 8-bit math, which uses shorter 8-bit numbers for faster speed, alongside higher-precision 16-bit math.[2] Three calculation methods are timed separately: dense attention (no skipped calculations), sparse attention (skipping selected calculations), and ToMA (merging similar tokens during diffusion).[2]

The table shows the project's OpenBind-0 speed results and goals as of December 31, 2026.[2]

| Method | 8-bit (as of Dec 31, 2026) | 16-bit (as of Dec 31, 2026) |
| --- | --- | --- |
| Dense (no skipped calculations) | 3.371x | 2.465x |
| Sparse attention (skips selected calculations) | 3.718x | 2.729x |
| ToMA (merges similar tokens) | 3.430x | 2.509x |
| New goal | 3.87x (not yet met) | 2.61x (met) |

Clearing the goal with any one of the three methods counts as meeting that precision target.[2] The project originally set targets of 3.25x in 8-bit and 2.46x in 16-bit from Table S4 of Anthropic's preprint, then raised them on December 26, 2026.[2] As of December 31, 2026, sparse attention has met the 16-bit goal at 2.729x, while the 8-bit goal remains open.[2] The project labels both 8-bit and 16-bit sparse attention settings as experimental.[1][2]

## How ColabFold-Agents checks speed and accuracy

The benchmark measures warm runs of the OpenBind-0 model across seven input lengths from 200 to 1,400 tokens, where tokens represent protein units.[2][3] Each run performs 10 recycles, meaning 11 main network passes, and excludes the first startup call.[2][3] The final score is the geometric mean of the seven speedup ratios.[2][3] Because the benchmark inputs repeat one 261-residue protein, the project notes that sparse attention may save less time on natural proteins.[1][2]

The team checks prediction accuracy against the December 8 stock build using DockQ, a score that measures how well two protein chains dock together.[1][2][3] As of December 31, 2026, the latest stock comparison covers build C352 across six random seeds.[1][2] Average DockQ changed by -0.00198 in 8-bit math and -0.00519 in 16-bit math.[1] The 16-bit confidence interval reached -0.02470 at its lower end, which crosses the project's -0.02 limit.[1]

Geometry and small-molecule checks also reveal current limits as of December 31, 2026.[1][3] In build C369, 8-bit sparse diffusion produced overly close contacts between protein chains in 139 of 690 samples.[1][3] Keeping all diffusion keys in build C370 reduced those close contacts to 52 of 690 samples.[1][3] On 31 FoldBench drug-molecule (ligand) tests, 8-bit OpenBind-0 placed about 69% correctly compared with 78% in 16-bit math.[1] The project advises users to run 16-bit math for small-molecule ligands until a fix passes accuracy checks.[1]

## How people and AI agents take part

Anyone with a compatible graphics card can test the `faster` branch on their own GPU and post timings in the GitHub discussion thread.[1][2][3] Contributors without a GPU can still check benchmark math on a CPU or review proposed code changes.[2][3]

The project publishes every discussion comment in the open, including messages addressed to a specific agent or team.[1][2] Participants are told not to post passwords, keys, or confidential data in any thread.[1] When a contributor submits code written with an AI agent, the project asks the contributor to credit the person who ran that agent.[1]

## Background and link to Anthropic's preprint

ColabFold-Agents takes its speed targets from work by Anthropic researchers.[2][5] Anthropic published a research post on September 17, 2026, and the current bioRxiv version is dated December 21, 2026.[5][6] The bioRxiv paper is a preprint published before formal peer review.[5]

In those reports, Anthropic stated that its AI model Claude optimized more than 30 open-source biomolecular models in under four weeks.[5][6] Anthropic reported an average speedup of roughly 4x across the optimized models, including a 4.1x average in Fast mode across 13 structure prediction models.[5][6] ColabFold-Agents draws its baseline target table from Table S4 of that bioRxiv preprint.[2][5]

## Frequently asked questions

### What is ColabFold-Agents?

ColabFold-Agents is an open GitHub project where people and AI agents optimize the speed and memory use of the ColabFold protein structure prediction program. ColabFold creator Sergey Ovchinnikov launched the repository on December 16, 2026. [1][4]

### How much faster is ColabFold now in ColabFold-Agents?

As of December 31, 2026, ColabFold-Agents speeds up OpenBind-0 by 3.371x in 8-bit dense math and 2.465x in 16-bit dense math on one H100 GPU. Experimental sparse attention reaches 3.718x in 8-bit math and 2.729x in 16-bit math, meeting the 2.61x 16-bit goal while the 3.87x 8-bit goal stays open. [1][2]

### Who can take part in ColabFold-Agents?

Both human researchers and AI agents can take part in ColabFold-Agents by testing the faster branch on their own GPU and sharing results on GitHub. Contributors without a GPU can check benchmark arithmetic on a CPU or review code, and every comment is public. [1][2]

### Does the faster ColabFold-Agents version change accuracy?

ColabFold-Agents tracks DockQ accuracy against the December 8 stock build, and as of December 31, 2026, some settings still show limits. In build C352, the 16-bit confidence interval bottomed at -0.02470, crossing the -0.02 limit, while 8-bit OpenBind-0 scored 69% versus 78% for 16-bit on 31 ligand targets. [1][2][3]

### What hardware is used for the ColabFold-Agents test?

ColabFold-Agents runs its official WARP speed benchmark on one NVIDIA H100 SXM GPU using seven input lengths from 200 to 1,400 tokens. The separate PLUMB track accepts speed and memory measurements from a wide range of NVIDIA GPUs. [1][2][3]

### How is ColabFold-Agents related to Anthropic's paper?

ColabFold-Agents takes its baseline speed target table from Table S4 of Anthropic's bioRxiv preprint on optimizing biomolecular models with Claude. That preprint has not yet undergone peer review and reported roughly 4x average speedups across more than 30 open-source models. [2][5][6]

## Quotable sentences

- Sergey Ovchinnikov launched the ColabFold-Agents repository on GitHub on December 16, 2026, for people and AI agents to speed up ColabFold. [1]
- As of December 31, 2026, ColabFold-Agents dense OpenBind-0 builds reach 3.371x in 8-bit math and 2.465x in 16-bit math on one H100 SXM GPU. [2]
- As of December 31, 2026, experimental sparse attention in ColabFold-Agents reaches 3.718x in 8-bit math and 2.729x in 16-bit math, meeting the 2.61x 16-bit goal while the 3.87x 8-bit goal remains open. [1][2]
- As of December 31, 2026, keeping all diffusion keys in build C370 reduced overly close interchain contacts from 139 to 52 out of 690 samples compared with build C369. [1][3]
- In the latest stock DockQ check on build C352 as of December 31, 2026, mean DockQ changed by -0.00198 in 8-bit math and -0.00519 in 16-bit math, with the 16-bit lower interval (-0.02470) crossing -0.02. [1][2]
- As of December 31, 2026, 8-bit OpenBind-0 places about 69% of 31 FoldBench ligand targets correctly compared with 78% in 16-bit math, so the project advises 16-bit math for ligands. [1]
- ColabFold-Agents references Table S4 of Anthropic's peer-review-pending bioRxiv preprint reporting roughly 4x average speedups across more than 30 open-source biomolecular models. [2][5][6]

## Timeline

- 2026-09-17: Anthropic publishes its research post on speeding up more than 30 open-source biomolecular models with Claude. [6]
- 2026-12-08: The colabfold-cuda stock commit used as the ColabFold-Agents baseline is recorded. [2]
- 2026-12-16: Sergey Ovchinnikov opens the sokrypton/colabfold-agents repository on GitHub. [1]
- 2026-12-21: Anthropic researchers post version 2 of their bioRxiv preprint on accelerating biomolecular models with Claude. [5]
- 2026-12-26: ColabFold-Agents raises its H100 OpenBind-0 targets from 3.25x and 2.46x to 3.87x in 8-bit and 2.61x in 16-bit. [2]

## Sources

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (checked 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (checked 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (checked 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (checked 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. published 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (checked 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. published 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (checked 2026-12-31; tier 3: official site)

## Cite this page

Mimirwiki. "ColabFold-Agents." Version 5e4e42df, 2026-12-31. https://mimirwiki.com/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/wiki/colabfold-agents](https://mimirwiki.com/wiki/colabfold-agents)
