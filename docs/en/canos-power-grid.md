---
title: "CANOS power grid models"
subtitle: "Google DeepMind graph neural network family for fast AC power flow and grid congestion optimization"
canonical_url: https://mimirwiki.com/wiki/canos-power-grid
language: en
page_class: concept
revision_sha256: 58fbbc3a415d315ea24e6a32a8610a51ed29edeac276a61124b4ac69f2563ee5
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/wiki/canos-power-grid.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/wiki/canos-power-grid](https://mimirwiki.com/wiki/canos-power-grid)

# CANOS power grid models

> CANOS is Google DeepMind's physics-constrained graph neural network family for power grid optimization. Originally published in March 2024 for AC Optimal Power Flow (AC-OPF), it expanded in December 2026 with CANOS-PST (controlling phase-shifting transformers, cutting overloads 31% in synthetic tests) and CANOS-Switch (reconfiguring substation switches, cutting overloads 21% in synthetic tests) at millisecond-scale speedups.

CANOS is a Google DeepMind family of graph neural network research models that solve AC power grid optimization while respecting grid physics. Extending the 2024 AC-OPF solver, DeepMind introduced CANOS-PST and CANOS-Switch on December 11, 2026, to cut line congestion using phase-shifting transformers and substation switches.

**Also known as:** CANOS, CANOS-PST, CANOS-Switch

## Key facts

- **Original CANOS paper:** 2024-03-26 (arXiv:2403.17660) [4]
- **CANOS-PST / Switch blog:** 2026-12-11 (Google DeepMind) [1]
- **CANOS-PST control device:** Phase-shifting transformers (PSTs) [1]
- **CANOS-Switch control device:** Substation switches (topology) [1]
- **Synthetic overload reduction:** 31% (PST) / 21% (Switch) (as of 2026-12-11) [1]

## Basic facts

- **Developer:** Google DeepMind [1]
- **Model type:** Graph neural network + differentiable power flow [1]
- **Base model (2024):** CANOS (AC-OPF, up to 10,000 buses) [4]
- **CANOS-PST paper:** arXiv:2612.08029 (submitted 2026-10-15) [2]
- **CANOS-Switch paper:** arXiv:2612.11860 (submitted 2026-12-07) [3]
- **DeepMind announcement:** December 11, 2026 [1]
- **US congestion cost cited:** >$17 billion in 2025 (Switch paper) [3]
- **Evaluation datasets:** Synthetic US-modeled grids & ARPA-E GO data [1]

## CANOS power grid models background and 2024 AC-OPF base

Transmission grid congestion occurs when specific power lines hit capacity while neighboring lines still have headroom, forcing operators to rely on costly generator redispatch or curtailment.[1][3] The CANOS-Switch preprint notes that transmission congestion costs exceeded $17 billion in 2025 in the United States alone.[3]

In March 2024, researchers published the original **CANOS** model (`arXiv:2403.17660`), a graph neural network trained for AC Optimal Power Flow (AC-OPF) that predicted solutions within 1% of true AC-OPF cost in 33 to 65 milliseconds on grids with up to 10,000 buses, including under N-1 topological perturbations.[4] That line of work sits alongside broader physics-informed power-flow research and topology-aware neural surrogates.[5][6][7]

## CANOS-PST compared with CANOS-Switch

On December 11, 2026, Google DeepMind jointly presented two congestion-management models extending CANOS with an embedded differentiable power-flow solver so predicted settings respect AC power balance physics.[1][2]

| Model | Controlled hardware | Problem class | Synthetic test result (Dec 2026) |
| --- | --- | --- | --- |
| CANOS (2024 base) | Generator dispatch | AC-OPF | Within 1% cost, 33 to 65 ms, up to 10,000 buses [4] |
| CANOS-PST (`2612.08029`) | Phase-shifting transformers (PSTs) | Power flow control (MINLP tap settings) | 31% overload cut (29 PSTs), 2 to 3 orders of magnitude faster [1][2] |
| CANOS-Switch (`2612.11860`) | Substation switches | Topology optimization (MINLP) | 21% overload cut (15 switches) vs. 10% fast approx, 20% slow optimizer [1][3] |

DeepMind evaluated both new models on synthetic networks modeled after US transmission systems (including 37-, 617-, and 2,000-bus networks in the CANOS-Switch paper, and grids with over 1,000 substations in the blog summary) and data from the ARPA-E Grid Optimization Competition.[1][3]

## CANOS power grid models potential planning and operational roles

Because traditional mixed-integer nonlinear programming (MINLP) optimizers are slow at real-world grid scale, DeepMind notes that millisecond-scale inference could let operators evaluate thousands of candidate scenarios during both day-to-day congestion management and longer-term planning.[1][2] For example, planners screening proposed solar or wind farms could check whether PST tap changes or switch reconfigurations unlock existing transmission headroom instead of rejecting projects outright.[1]

## CANOS power grid models limitations and unconfirmed items

Google DeepMind explicitly characterizes CANOS-PST and CANOS-Switch as research models evaluated on synthetic datasets rather than live power grids.[1] Currently, the two models optimize PSTs and substation switches separately, whereas real control rooms coordinate multiple equipment types jointly.[1] Before any operational deployment, DeepMind states that domain experts must conduct rigorous offline testing and comparisons against live operations; real-world safety validation, economic savings, and utility adoption timelines remain unconfirmed as of December 20, 2026.[1]

## Frequently asked questions

### What is the difference between CANOS-PST and CANOS-Switch?

CANOS-PST optimizes discrete tap settings on phase-shifting transformers (PSTs) to steer power flow across lines, while CANOS-Switch optimizes open/closed substation switch configurations to reconfigure grid topology. [1][2][3]

### How did CANOS-PST and CANOS-Switch perform in DeepMind's tests?

On synthetic US-modeled networks with over 1,000 substations, CANOS-PST cut total line overloads by 31% (matching a traditional optimizer 2 to 3 orders of magnitude faster) and CANOS-Switch cut overloads by 21% versus 10% for a fast approximate solver and 20% for a slower optimizer. [1]

### When was the original CANOS model published?

The original CANOS AC-OPF paper (arXiv:2403.17660) was submitted on March 26, 2024. The CANOS-PST preprint (arXiv:2612.08029) lists submission on October 15, 2026, and CANOS-Switch (arXiv:2612.11860) on December 7, 2026. [2][3][4]

### Are CANOS-PST and CANOS-Switch deployed on live commercial power grids?

No confirmed live deployments are reported. Google DeepMind states both were tested on synthetic datasets and require rigorous offline testing and domain-expert evaluation before control-room deployment. [1]

## Quotable sentences

- Google DeepMind introduced CANOS-PST and CANOS-Switch on December 11, 2026, extending the March 2024 CANOS AC-OPF solver. [1][4]
- CANOS-PST predicts discrete phase-shifting transformer tap settings, while CANOS-Switch predicts substation switch configurations. [1][2][3]
- Both models pair graph neural networks with an embedded differentiable power-flow solver enforcing AC power-balance physics. [1][2]
- In synthetic grids with over 1,000 substations, DeepMind reported 31% overload reduction for CANOS-PST (29 PSTs) and 21% for CANOS-Switch (15 switches). [1]
- The CANOS-Switch preprint cites US transmission congestion costs exceeding $17 billion in 2025. [3]
- As of December 20, 2026, CANOS-PST and CANOS-Switch remain research models evaluated on synthetic data with no confirmed live-grid deployment timeline. [1]

## Timeline

- 2024-03-26: Original CANOS neural AC-OPF solver paper (arXiv:2403.17660) is submitted. [4]
- 2026-10-15: CANOS-PST paper (arXiv:2612.08029) is submitted on arXiv. [2]
- 2026-12-07: CANOS-Switch paper (arXiv:2612.11860) is submitted on arXiv. [3]
- 2026-12-11: Google DeepMind publishes its blog post presenting CANOS-PST and CANOS-Switch together. [1]

## Sources

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. published 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (checked 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. published 2026-10-15. https://arxiv.org/abs/2612.08029 (checked 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. published 2026-12-07. https://arxiv.org/abs/2612.11860 (checked 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. published 2024-03-26. https://arxiv.org/abs/2403.17660 (checked 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (checked 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. published 2026-10-09. https://arxiv.org/abs/2610.13495 (checked 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. published 2021-10-06. https://arxiv.org/abs/2110.02672 (checked 2026-12-20; tier 2: academic or news)

## Cite this page

Mimirwiki. "CANOS power grid models." Version 58fbbc3a, 2026-12-20. https://mimirwiki.com/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/wiki/canos-power-grid](https://mimirwiki.com/wiki/canos-power-grid)
