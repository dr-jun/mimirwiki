---
title: "Nanolize (NVlabs/nanolize)"
subtitle: "Apache-2.0 open-source framework from NVIDIA Research for shrinking codebases for AI coding agents and producing 3D films via Nano Code2Video"
canonical_url: https://mimirwiki.com/wiki/nanolize
language: en
page_class: entity
revision_sha256: b6ed585905a4c559fdef2d8fd2dbd0bdc00363472a573e684dcca2ae9b2fdb4d
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/nanolize.md
  txt: https://mimirwiki.com/wiki/nanolize.txt
  json: https://mimirwiki.com/wiki/nanolize.json
  jsonld: https://mimirwiki.com/wiki/nanolize.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/nanolize
  ja: https://mimirwiki.com/ja/wiki/nanolize
  zh: https://mimirwiki.com/zh/wiki/nanolize
  es: https://mimirwiki.com/es/wiki/nanolize
  de: https://mimirwiki.com/de/wiki/nanolize
  fr: https://mimirwiki.com/fr/wiki/nanolize
  pt: https://mimirwiki.com/pt/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  it: https://mimirwiki.com/it/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/wiki/nanolize](https://mimirwiki.com/wiki/nanolize)

# Nanolize (NVlabs/nanolize)

> Released by NVIDIA Research (NVlabs) in December 2026 under the Apache-2.0 license, Nanolize separates repository rewriting from verification by freezing behavior checks on the original codebase before testing compact rewrites. In the December 7, 2026 arXiv preprint (arXiv:2612.10354, not yet peer-reviewed), the authors report 45.3% average code-token reduction across nine repositories (715 frozen checks) and 58.8% across 14 additional repositories in seven languages (603 checks), plus a 36.0% reduction on the Detectron2 project demo (222 checks). As of December 26, 2026, the GitHub repository held 3,363 stars, 249 forks, and no tagged releases.

Nanolize (NVlabs/nanolize) is an Apache-2.0 open-source framework released by NVIDIA Research in December 2026 that uses AI agents to rewrite software repositories into smaller, behavior-preserving codebases to reduce token cost and cognitive load for coding agents. The same repository also ships Nano Code2Video, a skill and multi-agent Slurm harness that generates 3D Blender films from written briefs.

**Also known as:** nanolize, NVlabs/nanolize, Nano Code2Video

## Key facts

- **Developer & License:** NVIDIA Research (NVlabs), Apache-2.0 [5]
- **Technical Report:** arXiv:2612.10354 (Dec 7, 2026 preprint, not peer-reviewed) [1]
- **Repository Metrics:** 3,363 stars, 249 forks, 0 tagged releases (as of Dec 26, 2026) (as of 2026-12-26) [3]
- **Author-Reported Token Reduction:** 45.3% avg (9 repos), 58.8% avg (14 repos); Detectron2 demo -36.0% (222 checks) [1]
- **Included Companion Tools:** nano-skill and Nano Code2Video (skill + multi-agent Slurm harness) [4]

## Basic facts

- **Name:** Nanolize (NVlabs/nanolize) [3]
- **Organization:** NVIDIA Research (NVlabs) [5]
- **License:** Apache License 2.0 [5]
- **Primary Language:** Python [3]
- **Repository Created:** December 4, 2026 [3]
- **Tagged Releases:** None published (as of December 26, 2026) [7]
- **Preprint:** arXiv:2612.10354v1 (December 7, 2026) [2]
- **Lead Author:** Yukang Chen (with 13 co-authors, including Song Han) [1]

## Nanolize overview and rewrite-verify separation

Nanolize (`NVlabs/nanolize`) was created on GitHub on December 4, 2026 under the **Apache License 2.0** (copyright NVIDIA Corporation & Affiliates) to curb software bloat that increases token costs when AI coding agents read, modify, and execute repositories.[3][5] The companion preprint *Nanolize Code with Agents* (`arXiv:2612.10354`, submitted December 7, 2026 by Yukang Chen, Weian Mao, Yi Ge, and 11 co-authors including Song Han) argues that shrinking line counts alone leaves behind compatibility layers, optional branches, and scattered abstractions.[1][2]

Instead, Nanolize separates **rewriting** from **verification**.[1] An agent rebuilds the target repository from scratch against a behavioral specification derived from the original codebase (retaining either all features or a chosen subset), while tests and baseline outputs from the original repository are strengthened and frozen as behavior checks before any rewritten code is tested.[1] The repository also ships `nano-skill`, described as helping agents write lean code from the start.[4]

## Author-reported code reduction and Detectron2 results

All published quantitative results come from the authors' December 7, 2026 arXiv preprint and the official project page, rather than independent third-party evaluations.[1][6]

- **Nine open-source repositories**: Average code size measured in tokens dropped by **45.3%**, passing all **715 frozen behavior checks**.[1]
- **14 additional repositories (seven languages, including C, C++, Rust, and Go)**: Average code size dropped by **58.8%**, passing all **603 frozen behavior checks**.[1]
- **Detectron2 project demo**: On the official project page, the Detectron2 rewrite reduced **576,472** original tokens by **36.0%** while passing **222** behavior checks.[6]
- **Downstream agent understanding**: On separate Detectron2 understanding tasks, the preprint reports coding agents consumed **36.5% fewer tokens** using the rewritten codebase compared with the original.[1]

## Nano Code2Video skill, harness, and reported production costs

Alongside code simplification, the `NVlabs/nanolize` repository includes **Nano Code2Video**, which turns a written brief into a rendered film using Blender via a single-agent skill (`nano-code2video/skill/`) or a multi-agent Slurm harness (`nano-code2video/harness/`).[4] The project README publishes the following self-reported figures for seven individual showcase productions.[4]

| Film | Length | Agent sessions | Tokens (M) | Model cost (USD) | GPU hours |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232s | 14,271 | 23,381 | $14,660.39 | 500.43 |
| Rally in the Rain | 40s | 515 | 6,281 | $4,518.60 | 731.30 |
| Space Elevator | 28s | 1,103 | 1,833 | $1,211.43 | 39.44 |
| Nano Interstellar | 30s | 761 | 1,039 | $703.72 | 25.40 |
| The Last Bowl | 30s | 364 | 1,088 | $691.30 | 41.18 |
| Relay Station | 15s | 172 | 598 | $376.60 | 22.81 |
| The Watchmaker | 15s | 181 | 548 | $358.44 | 25.08 |

The README explicitly qualifies these numbers as **individual productions**: agent counts track sessions with recorded usage, model cost uses historical API rates and **excludes GPU charges**, and GPU hours count allocated capacity including idle time between renders.[4]

## Licensing, repository status, and releases

The `NVlabs/nanolize` repository is distributed under the **Apache License 2.0**, permitting commercial use, modification, and redistribution under standard Apache-2.0 notice and attribution conditions.[5] As of December 26, 2026, the GitHub repository listed Python as its primary language, **3,363 stars**, **249 forks**, and **13 open issues**.[3] The official GitHub releases page contained **no tagged releases**, meaning users track the rolling `main` branch and individual showcase branches such as `code2video-apollo-11` and `code2video-rally`.[4][7]

## Research caveats and unverified items

The accompanying technical report (`arXiv:2612.10354v1`) is a **preprint**, and peer-reviewed conference or journal acceptance has not been confirmed.[1][2] As of December 26, 2026, independent third-party reproductions of the reported token-reduction percentages (45.3%, 58.8%, 36.0%, and 36.5%) or the Nano Code2Video cost and GPU-hour figures have not been published or verified.[1][4][6] GitHub star, fork, and issue counts fluctuate over time and reflect a snapshot from December 26, 2026.[3]

## Frequently asked questions

### How is Nanolize different from ordinary code compression or refactoring?

Nanolize rewrites a repository from scratch against a behavioral specification rather than shortening existing lines. It freezes behavior checks derived from the original codebase before testing the rewrite, aiming to strip optional layers and scattered abstractions that inflate AI coding-agent token costs. [1]

### How much does Nanolize cut tokens, and are the figures independently verified?

In the December 7, 2026 arXiv preprint and project page, the authors report 45.3% average reduction across nine repositories (715 checks), 58.8% across 14 repositories in seven languages (603 checks), and 36.0% on the Detectron2 demo (222 checks). All figures are author-reported, and independent reproductions have not been confirmed. [1][6]

### Can Nanolize be used in commercial projects for free?

Yes, under the Apache License 2.0 terms in the repository, which permit commercial use, modification, and redistribution with standard attribution and notice requirements. [5]

### What is Nano Code2Video inside the Nanolize repository?

It is a companion single-agent skill and multi-agent Slurm harness that turns written briefs into rendered Blender 3D films. The README reports individual showcase production figures such as Apollo 11 (232 seconds, $14,660.39 model cost excluding GPU charges, 500.43 allocated GPU hours). [4]

### Does Nanolize have a stable tagged release or peer-reviewed paper?

No. As of December 26, 2026, the GitHub releases page listed no tagged releases, and arXiv:2612.10354v1 is a preprint without confirmed peer-reviewed acceptance. [1][7]

## Quotable sentences

- NVlabs/nanolize is distributed under the Apache License 2.0 (copyright 2026 NVIDIA Corporation & Affiliates) and had no tagged GitHub releases as of December 26, 2026. [5][7]
- The December 7, 2026 preprint arXiv:2612.10354 separates rewriting from verification by freezing behavior checks on the original codebase before testing rewritten implementations. [1][2]
- The authors report average code-token reductions of 45.3% across nine repositories (715 frozen checks) and 58.8% across 14 additional repositories in seven languages (603 checks), plus 36.5% fewer downstream tokens on Detectron2 understanding tasks. [1]
- The official project page lists the Detectron2 rewrite demo as reducing 576,472 original tokens by 36.0% while passing 222 behavior checks. [6]
- Nano Code2Video showcase costs in the README (such as Apollo 11 at $14,660.39 model cost and 500.43 GPU hours) are individual production logs using historical rates and excluding GPU charges. [4]

## Timeline

- 2026-12-04: NVIDIA Research creates the NVlabs/nanolize GitHub repository under the Apache-2.0 license. [3][5]
- 2026-12-07: Yukang Chen and 13 co-authors submit the preprint "Nanolize Code with Agents" (arXiv:2612.10354v1). [1][2]
- 2026-12-26: NVlabs/nanolize stands at 3,363 stars, 249 forks, and 0 tagged releases on GitHub. [3][7]

## Sources

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. published 2026-12-07. https://arxiv.org/abs/2612.10354 (checked 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. published 2026-12-07. https://arxiv.org/html/2612.10354v1 (checked 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (checked 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (checked 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (checked 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (checked 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (checked 2026-12-26; tier 3: official site)

## Cite this page

Mimirwiki. "Nanolize (NVlabs/nanolize)." Version b6ed5859, 2026-12-26. https://mimirwiki.com/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/wiki/nanolize](https://mimirwiki.com/wiki/nanolize)
