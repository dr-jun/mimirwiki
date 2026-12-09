---
title: "Mini-Frontier-Lab"
subtitle: "Research benchmark evaluating AI agents on autonomous language model research and training"
canonical_url: https://mimirwiki.com/wiki/mini-frontier-lab
language: en
page_class: entity
revision_sha256: fa1529506aed957329f7abe8995ba4063c6f1517d22db03b700f5313014e28f9
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/wiki/mini-frontier-lab.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/mini-frontier-lab
  ja: https://mimirwiki.com/ja/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  es: https://mimirwiki.com/es/wiki/mini-frontier-lab
  de: https://mimirwiki.com/de/wiki/mini-frontier-lab
  fr: https://mimirwiki.com/fr/wiki/mini-frontier-lab
  pt: https://mimirwiki.com/pt/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  hi: https://mimirwiki.com/hi/wiki/mini-frontier-lab
  ar: https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/wiki/mini-frontier-lab](https://mimirwiki.com/wiki/mini-frontier-lab)

# Mini-Frontier-Lab

> Mini-Frontier-Lab (MFL) is a December 2026 benchmark from Meta and university collaborators that tests AI agents on 29 open-ended LLM research tasks using an 8-GPU node, plus chained evaluations such as a 5-task full-loop from random weights to a chat model. Across eight frontier models tested, the highest pass@1 rate reaching the human-expert Frontier bar was 3.4%.

Mini-Frontier-Lab (MFL) is an open-source research benchmark released in December 2026 by researchers from Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and the University of Washington to evaluate whether AI agents can automate large language model (LLM) research and training. It comprises 29 long-horizon tasks on an 8-GPU node and chained multi-task evaluations.

**Also known as:** MFL

## Key facts

- **Individual tasks:** 29 open-ended LLM research tasks [1]
- **Full-loop chain:** 5 chained tasks (54 agent hours, 8x H200) [1]
- **Top pass@1 rate:** 3.4% (Fable 5.2, 2 of 58 trials) (as of 2026-12-07) [1]
- **Software license:** MIT License [3]

## Basic facts

- **Full name:** Mini-Frontier-Lab (MFL) [1]
- **Release date:** December 2026 [1]
- **Authors' affiliations:** Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, UW [1]
- **Task count:** 29 individual tasks + chained suites [1]
- **Compute environment:** One 8-GPU node (H100/H200), 3-14 h, offline [1]
- **Package version:** 0.2.0 (Python >=3.12, Harbor) (as of 2026-12-07) [6]
- **License:** MIT License [3]
- **Repository:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## Mini-Frontier-Lab purpose and recursive self-improvement scope

Mini-Frontier-Lab (MFL) was introduced in a December 2026 technical report led by Jiacheng Zhu and collaborators at Meta FAIR, Meta TBD, Stanford University, UC Berkeley, Princeton University, and the University of Washington.[1] The benchmark measures recursive self-improvement (RSI) capabilities by testing whether autonomous AI agents can execute realistic frontier language model research workflows rather than small-scale toy experiments.[1]

The benchmark code and evaluation harness are distributed on GitHub under the MIT License as `mini-frontier-lab` version 0.2.0, requiring Python 3.12 or later and integrating with Harbor for running and scoring trials.[2][3][6]

## Mini-Frontier-Lab 29 individual tasks and the Frontier bar

Mini-Frontier-Lab includes 29 long-horizon, open-ended tasks organized in its public `tasks` directory, spanning five LLM training regimes (pre-training, mid-training, supervised fine-tuning, reinforcement learning, and alignment) and four work categories (model, data, system, and inference).[1][4] Each task runs offline on a single 8-GPU node (H100 or H200) for 3 to 14 hours, requiring agents to write code, generate or process data, launch training jobs, monitor runs, and evaluate checkpoints.[1]

Every individual task is paired with a human-expert performance threshold called the Frontier bar, backed by a replayable golden recipe that verifies the target is achievable.[1] Agents are scored both by Frontier rate (pass@1, the fraction of single trials reaching the Frontier bar) and by mean Frontier score measuring progress from a baseline toward the bar.[1]

## Mini-Frontier-Lab chain-of-environments evaluations

To mirror an end-to-end R&D cycle, Mini-Frontier-Lab introduces chain-of-environments evaluations published in its `chains` directory, where an agent's output from one task serves as the starting input for the next.[1][5] In the full-loop chain, an agent executes five of the 29 tasks sequentially (pre-training, mid-training, SFT, RL, and RLHF) across 54 agent hours on an 8x H200 node to train a language model from random weights.[1]

Full-loop checkpoints are evaluated using the mini-AA index across six held-out capabilities: GSM8K, IFEval (strict), HumanEval pass@1, chat win rate against SmolLM2-360M-Instruct, TB-Lite terminal tasks, and bits per byte on held-out text.[1] A separate meta-task links one 5-hour build session on 8x H100 GPUs to four parallel post-training domains (banking, automation, terminal, and SWE).[1]

## Mini-Frontier-Lab initial evaluation results and limitations

In the December 2026 technical report, the authors evaluated eight frontier models on Mini-Frontier-Lab: Fable 5.2, gpt-6-2-astra, Opus 5.5, GPT-6.1 Sol, gpt-6-astra, Gemini 4 Carbon, Gemini 3.8 Flash, and Grok 4.7.[1] Reaching the human-expert Frontier bar was rare: Fable 5.2 achieved the highest pass@1 Frontier rate at 3.4% (2 of 58 trials), while gpt-6-2-astra, Opus 5.5, and GPT-6.1 Sol each reached 1.7%, and the remaining four models recorded 0.0%.[1]

Even the strongest agents closed less than half of the gap between task baselines and the Frontier bar on average, and tended to iterate repeatedly within their initial approach.[1] The authors noted that hardware host-class differences can introduce score variance across machines and concluded that a substantial gap remains between current AI agents and full recursive self-improvement.[1]

## Frequently asked questions

### How do Mini-Frontier-Lab's individual tasks differ from its full-loop evaluation?

Individual tasks evaluate an agent on one isolated research problem (3 to 14 hours on 8 GPUs) against a human-expert Frontier bar. The full-loop evaluation chains five tasks sequentially (pre-training, mid-training, SFT, RL, and RLHF) over 54 agent hours so each stage's checkpoint feeds the next, training a language model from random weights. [1]

### What was the highest single-attempt success rate reported in the paper?

Across eight frontier models evaluated by the authors, Fable 5.2 achieved the highest Frontier rate (pass@1) at 3.4%, reaching the Frontier bar in 2 out of 58 trials. [1]

### What hardware and software environment does Mini-Frontier-Lab use?

Tasks run offline on an 8-GPU node (H100 or H200). The open-source repository is licensed under the MIT License, specifies Python 3.12 or later, and runs and scores evaluations with Harbor. [1][3][6]

### How is the final model scored in the full-loop chain?

Final checkpoints are evaluated on the mini-AA index, which combines six held-out metrics: GSM8K, IFEval strict, HumanEval pass@1, chat win rate against SmolLM2-360M-Instruct, TB-Lite terminal tasks, and bits per byte on held-out text. [1]

## Quotable sentences

- Mini-Frontier-Lab consists of 29 long-horizon, open-ended LLM research tasks executed offline on an 8-GPU node for 3 to 14 hours each. [1][4]
- Mini-Frontier-Lab's full-loop chain links 5 tasks (pre-training, mid-training, SFT, RL, and RLHF) across 54 agent hours on 8x H200 GPUs to train an LLM from random weights. [1][5]
- Across eight frontier models tested in the December 2026 report, the highest pass@1 rate reaching the human-expert Frontier bar was 3.4% by Fable 5.2 (2 of 58 trials). [1]
- The official Mini-Frontier-Lab repository is released under the MIT License and uses Python >=3.12 with Harbor (package version 0.2.0). [2][3][6]

## Timeline

- 2026-12: Meta FAIR, Meta TBD, and university researchers release the Mini-Frontier-Lab technical report and MIT-licensed GitHub repository (version 0.2.0). [1][2][3][6]

## Sources

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. published 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (checked 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). published 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (checked 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). published 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (checked 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). published 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (checked 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). published 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (checked 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). published 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (checked 2026-12-07; tier 3: official site)

## Cite this page

Mimirwiki. "Mini-Frontier-Lab." Version fa152950, 2026-12-07. https://mimirwiki.com/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/wiki/mini-frontier-lab](https://mimirwiki.com/wiki/mini-frontier-lab)
