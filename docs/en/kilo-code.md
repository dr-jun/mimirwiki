---
title: "Kilo Code"
subtitle: "Open-source and source-available AI agentic engineering platform acquired by Anaconda"
canonical_url: https://mimirwiki.com/wiki/kilo-code
language: en
page_class: entity
revision_sha256: 51e24df0304c5852dc18443b68733e4cc83aecec0159a294e30eee0ee02ceeb1
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/wiki/kilo-code.md
  txt: https://mimirwiki.com/wiki/kilo-code.txt
  json: https://mimirwiki.com/wiki/kilo-code.json
  jsonld: https://mimirwiki.com/wiki/kilo-code.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/kilo-code
  ja: https://mimirwiki.com/ja/wiki/kilo-code
  zh: https://mimirwiki.com/zh/wiki/kilo-code
  es: https://mimirwiki.com/es/wiki/kilo-code
  de: https://mimirwiki.com/de/wiki/kilo-code
  fr: https://mimirwiki.com/fr/wiki/kilo-code
  pt: https://mimirwiki.com/pt/wiki/kilo-code
  ru: https://mimirwiki.com/ru/wiki/kilo-code
  it: https://mimirwiki.com/it/wiki/kilo-code
  hi: https://mimirwiki.com/hi/wiki/kilo-code
  ar: https://mimirwiki.com/ar/wiki/kilo-code
---

> Canonical page: [https://mimirwiki.com/wiki/kilo-code](https://mimirwiki.com/wiki/kilo-code)

# Kilo Code

> Kilo Code (now Kilo by Anaconda) is a model-agnostic AI coding agent platform launched in March 2025 and acquired by Anaconda on 2026-07-15. It runs across VS Code, JetBrains, CLI, cloud, Slack, and the generally available Kilo Desktop app. As of 2026-12-24, `Kilo-Org/kilocode` is MIT-licensed while `Kilo-Org/kilo-desktop` is source-available under OCVSAL 1.0.

Kilo Code (branded as Kilo by Anaconda) is an AI coding agent and agentic engineering platform launched in March 2025 that operates across VS Code, JetBrains IDEs, terminal CLI, cloud agents, Slack, GitHub, mobile apps, and the native Kilo Desktop application. It provides model-agnostic access to more than 500 hosted models (a company-reported count as of 2026-12-24), user-supplied API keys, and local model execution. Its core `Kilo-Org/kilocode` repository carries the MIT License, while `Kilo-Org/kilo-desktop` uses the source-available OCVSAL 1.0 license. On 2026-07-15, Anaconda announced its acquisition of Kilo Code for undisclosed financial terms.

**Also known as:** Kilo, Kilo by Anaconda, Kilo Desktop, Kilo-Org/kilocode

## Key facts

- **Launched:** March 2025 (GitHub repo created 2025-03-10) [6]
- **Acquisition by Anaconda:** Announced 2026-07-15 (terms undisclosed) [7]
- **Kilo Desktop status:** Generally available (announced 2026-11-18) (as of 2026-12-24) [4]
- **Developers / users (company figure):** 5 million+ (as of 2026-12-24) (as of 2026-12-24) [1]
- **Monthly tokens (company figure):** 10 trillion+ tokens/month (as of 2026-12-24) (as of 2026-12-24) [1]

## Basic facts

- **Product name:** Kilo Code (Kilo by Anaconda) [1]
- **Owner / acquirer:** Anaconda Inc. (announced 2026-07-15; terms undisclosed) (as of 2026-12-24) [5]
- **Launched:** March 2025 [6]
- **Founders / leadership:** Sid Sijbrandij (co-founder); Jan Paul Posma (founding CEO); Scott Breitenother (co-founder & CEO) [6]
- **Seed funding:** $8 million (reported 2025-12-12, led by Cota Capital) [8]
- **Supported models (company figure):** 500+ models from 60+ providers, BYOK, local models (as of 2026-12-24) [2]
- **Core CLI/IDE repo license:** MIT License (Kilo-Org/kilocode) (as of 2026-12-24) [9]
- **Desktop repo license:** OCVSAL 1.0 source-available (Kilo-Org/kilo-desktop) (as of 2026-12-24) [10]
- **Docs repo license:** Apache License 2.0 (Kilo-Org/docs) (as of 2026-12-24) [11]
- **Upstream fork noted in README:** OpenCode (anomalyco/opencode) for Kilo CLI [9]

## Overview, founding, and lineage of Kilo Code

Kilo Code is an AI coding agent and platform launched in March 2025 by San Francisco-based Kilo Code, Inc. (the `Kilo-Org/kilocode` repository was created on 2025-03-10).[6][8][9] According to The New Stack, Kilo Code was founded by GitLab co-founder and former CEO Sid Sijbrandij with Jan Paul Posma as founding CEO; Posma stepped back for personal reasons in September 2025 and handed the CEO role to Scott Breitenother.[6] Pulse 2.0 and Anaconda's announcement also identify Breitenother as co-founder and CEO alongside Sijbrandij.[5][8] On 2025-12-12, Pulse 2.0 reported that Kilo Code closed an $8 million seed round led by Cota Capital, with participation from Breakers, General Catalyst, Quiet Capital, and Tokyo Black.[8]

In the `Kilo-Org/kilocode` repository README and root `LICENSE` as of 2026-12-24, Kilo CLI is explicitly described as a fork of OpenCode (`anomalyco/opencode`), carrying copyright notices for both `2026 Kilo Code` and `2025 opencode`.[9] Kilo's official website also includes comparison and migration pages mentioning Roo Code and Cline; any direct fork relationship with Roo Code or Cline is not confirmed there.[1][6]

## Kilo Code surfaces and Kilo Desktop

Kilo Code runs across VS Code (and forks such as Cursor and Windsurf via Open VSX), JetBrains IDEs, a standalone terminal CLI (`@kilocode/cli`), browser-based Cloud Agents, Slack, GitHub, and iOS/Android mobile apps.[1][3] Specialized built-in modes include Code, Plan, Debug, Ask, and custom agents, alongside Auto Model routing options (`Efficient`, `Frontier`, and `Free`) across models accessed through Kilo Gateway, user-supplied API keys (BYOK), supported subscriptions, or local inference.[1][2]

Kilo Desktop is generally available as a native desktop application for macOS (Apple Silicon), Windows (x64 and ARM64), and Linux (`.deb` and `.rpm` for x64 and ARM64), announced as generally available by Anaconda on 2026-11-18.[1][2][4] Kilo Desktop runs a local copy of the Kilo CLI engine beside interactive Jupyter/Python notebooks, conda environment management, CSV/TSV/Parquet viewers, Git worktree and diff tools, a built-in terminal and browser, and a Workspace Board.[2][4] Signed-in users default to installing from Anaconda's catalog of more than 19,000 vetted Python packages, and a built-in Local Model Server runs GGUF or Anaconda Local Model Catalog models locally.[4]

## Acquisition of Kilo Code by Anaconda

On 2026-07-15, Anaconda Inc. announced its acquisition of Kilo Code, and Kilo's official site now carries the branding `Kilo by Anaconda` alongside a footer statement that Kilo has been acquired by Anaconda.[1][5][6] Unite.AI reported that the announcement did not disclose financial terms.[7] According to The New Stack and Unite.AI, the acquisition followed Anaconda's April 2026 purchase of Outerbounds (the company behind Metaflow) and aimed to connect developer-facing coding agents with Anaconda's package security, governed environments, and production AI orchestration.[6][7]

Unite.AI reported that Kilo would continue operating without immediate changes to existing products, pricing plans, or customer support while deeper integration proceeded.[7] Both companies described the combined strategy as countering single-vendor lock-in and unmanaged token spending across enterprises.[5][6]

## GitHub repositories and licenses for Kilo Code

Licensing varies across Kilo Code's GitHub repositories as verified on 2026-12-24, distinguishing OSI open-source code from source-available code:[9][10][11]

| Repository | Created | Stars / Forks (2026-12-24) | License (`LICENSE` file) | Reference |
| --- | --- | --- | --- | --- |
| `Kilo-Org/kilocode` | 2025-03-10 | 28,398 / 3,498 | MIT License (`Copyright (c) 2026 Kilo Code`, `Copyright (c) 2025 opencode`) | [9] |
| `Kilo-Org/kilo-desktop` | 2026-10-21 | 37 / 18 | Open Core Ventures Source Available License (OCVSAL) v1.0 (`Copyright 2026-present Anaconda, Inc.`) | [10] |
| `Kilo-Org/docs` | 2025-04-04 | 29 / 55 | Apache License 2.0 | [11] |

Under OCVSAL v1.0, `Kilo-Org/kilo-desktop` allows viewing, testing, and modifying code, but production use requires a valid commercial agreement with the copyright holder, making it source-available rather than open source.[10] Earlier, on 2026-02-02, Kilo announced that its Gateway and Cloud backend would become source-available starting 2026-02-06 (keeping abuse-protection code private) and noted in that post that its VS Code extension, JetBrains plugin, and CLI were then shipping under Apache 2.0.[12]

## Company-reported usage figures and pricing of Kilo Code

Kilo Code publishes usage counts and token volumes directly without independent third-party audits cited on those pages:[1][5][8]

| Date reported | Developers / downloads (company figure) | Monthly tokens (company figure) | Supported models (company figure) | Reference |
| --- | --- | --- | --- | --- |
| 2025-12-12 | 750,000+ downloads | 6.1 trillion+ tokens/month | 500+ models | [8] |
| 2026-07-15 | 3 million+ developers | Almost 10 trillion tokens/month | 500+ models | [5] |
| 2026-11-18 / 2026-12-24 | 5 million+ developers / Kilo Coders | 10 trillion+ tokens/month | 500+ models from 60+ providers | [1][2][4] |

As of 2026-12-24, Kilo states that pay-as-you-go usage via Kilo Gateway bills at providers' published token rates with zero inference markup, and users can also bring their own API keys or run local models.[1][2] Optional Kilo Pass plans start at $19 per month with bonus credits, and Kilo Desktop installers are free to download for macOS, Windows, and Linux.[2] As of 2026-12-24, standardized independent coding benchmarks comparing Kilo Code against rival agent platforms under identical conditions have not been confirmed.[1][7]

## Frequently asked questions

### Who acquired Kilo Code and when?

Anaconda Inc. announced its acquisition of Kilo Code on 2026-07-15, and Kilo now carries the branding `Kilo by Anaconda`. Unite.AI reported that financial terms were not disclosed. [1][5][7]

### Is every Kilo Code repository under an open-source license?

No. As of 2026-12-24, `Kilo-Org/kilocode` uses the MIT License and `Kilo-Org/docs` uses Apache License 2.0, while `Kilo-Org/kilo-desktop` uses the source-available OCVSAL v1.0 license (`Copyright 2026-present Anaconda, Inc.`), which requires a commercial agreement for production use. [9][10][11]

### Is Kilo Desktop generally available?

Yes. Anaconda announced general availability of Kilo Desktop on 2026-11-18, and as of 2026-12-24 `kilo.ai` lists it as generally available with free installers for macOS (Apple Silicon), Windows, and Linux. [1][2][4]

### Who founded Kilo Code and what upstream project does Kilo CLI fork?

Launched in March 2025, Kilo Code was founded by GitLab co-founder Sid Sijbrandij with Jan Paul Posma as founding CEO; Scott Breitenother succeeded Posma in September 2025. As of 2026-12-24, the `Kilo-Org/kilocode` README states that Kilo CLI is a fork of OpenCode (`anomalyco/opencode`). [6][9]

### Are Kilo Code's 5 million users and 10 trillion monthly tokens independently verified?

No independent verification is cited. The figures of 5 million+ developers, 10 trillion+ monthly tokens, and 500+ supported models are company-reported figures listed on `kilo.ai` and Anaconda's 2026-11-18 announcement. [1][2][4]

## Quotable sentences

- Kilo Code launched in March 2025 and raised an $8 million seed round led by Cota Capital reported on 2025-12-12. [6][8]
- On 2026-07-15, Anaconda Inc. announced its acquisition of Kilo Code for undisclosed financial terms. [5][7]
- As of 2026-12-24, `Kilo-Org/kilocode` uses the MIT License and describes Kilo CLI as a fork of OpenCode (`anomalyco/opencode`). [9]
- As of 2026-12-24, `Kilo-Org/kilo-desktop` uses the source-available OCVSAL v1.0 license rather than an OSI-approved open-source license. [10]
- Anaconda announced general availability of Kilo Desktop, featuring integrated Python notebooks and conda environment management, on 2026-11-18. [4]
- As of 2026-12-24, Kilo Code reports 5 million+ developers, 10 trillion+ monthly tokens, and 500+ models from 60+ providers. [1][2]

## Timeline

- 2025-03-10: The `Kilo-Org/kilocode` GitHub repository is created. [9]
- 2025-12-12: Pulse 2.0 reports Kilo Code's $8 million seed round led by Cota Capital. [8]
- 2026-02-02: Kilo announces plans to release Kilo Gateway and Cloud backend source code under a source-available license starting 2026-02-06. [12]
- 2026-07-15: Anaconda announces its acquisition of Kilo Code. [5][6][7]
- 2026-11-18: Anaconda announces general availability of Kilo Desktop for data science and research. [4]

## Sources

1. Kilo - Open Source AI Coding Agent in IDE, CLI and Cloud. Kilo by Anaconda. https://kilo.ai/ (checked 2026-12-24; tier 3: official site)
2. Kilo Desktop: Code, explore data, and run models locally. Kilo by Anaconda. https://kilo.ai/desktop (checked 2026-12-24; tier 3: official site)
3. Introduction to Kilo Code. Kilo by Anaconda. https://kilo.ai/docs/getting-started (checked 2026-12-24; tier 3: official site)
4. Kilo Desktop for Data Science: Now Generally Available. Anaconda. published 2026-11-18. https://www.anaconda.com/blog/kilo-desktop-data-science (checked 2026-12-24; tier 3: official site)
5. AI on Your Own Terms: Anaconda Acquires Kilo Code. Anaconda. published 2026-07-15. https://www.anaconda.com/blog/anaconda-acquires-kilo-code (checked 2026-12-24; tier 3: official site)
6. Anaconda buys Kilo, the open source coding agent that answers to no single model maker. The New Stack. published 2026-07-15. https://thenewstack.io/anaconda-kilo-open-source-acquisition/ (checked 2026-12-24; tier 2: academic or news)
7. Anaconda Acquires Kilo Code to Expand Into Agentic Software Development. Unite.AI. published 2026-07-15. https://www.unite.ai/anaconda-acquires-kilo-code-to-expand-into-agentic-software-development/ (checked 2026-12-24; tier 2: academic or news)
8. Kilo: $8 Million Seed Funding Closed To Accelerate Agentic Engineering Platform. Pulse 2.0. published 2025-12-12. https://pulse2.com/kilo-code-8-million-seed-funding/ (checked 2026-12-24; tier 2: academic or news)
9. GitHub - Kilo-Org/kilocode. GitHub / Kilo-Org. https://github.com/Kilo-Org/kilocode (checked 2026-12-24; tier 3: official site)
10. GitHub - Kilo-Org/kilo-desktop. GitHub / Kilo-Org. https://github.com/Kilo-Org/kilo-desktop (checked 2026-12-24; tier 3: official site)
11. GitHub - Kilo-Org/docs. GitHub / Kilo-Org. https://github.com/Kilo-Org/docs (checked 2026-12-24; tier 3: official site)
12. Why We're Making Kilo's Gateway and Cloud Backend Source-Available. Kilo Blog. published 2026-02-02. https://blog.kilo.ai/p/kilo-cloud-source-available (checked 2026-12-24; tier 3: official site)

## Cite this page

Mimirwiki. "Kilo Code." Version 51e24df0, 2026-12-24. https://mimirwiki.com/wiki/kilo-code
---

Canonical page: [https://mimirwiki.com/wiki/kilo-code](https://mimirwiki.com/wiki/kilo-code)
