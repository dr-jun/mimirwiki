---
title: "Sakana Code"
subtitle: "Open-source coding agent harness released by Sakana AI"
canonical_url: https://mimirwiki.com/wiki/sakana-code
language: en
page_class: entity
revision_sha256: 25bc558045a61e4d6766f4ba6c5d57bc72f338bda4ddc0056c970d721b1e1982
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/sakana-code.md
  txt: https://mimirwiki.com/wiki/sakana-code.txt
  json: https://mimirwiki.com/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/wiki/sakana-code.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/wiki/sakana-code](https://mimirwiki.com/wiki/sakana-code)

# Sakana Code

> Sakana AI introduced Sakana Code to let developers and non-engineers inspect repositories, run permission-gated commands, and generate sourced reports or charts from local documents and spreadsheets. The core engine and CLI are published on GitHub under the Apache 2.0 license with a plugin architecture covering the control loop, toolset, user interface, editable system prompt, and WebAssembly middleware. While the harness software itself is open source, running the default Fugu Max v2 model requires a Sakana API Platform account billed per token, with a promotional $10 free credit offered through January 31, 2027.

Sakana Code is an open-source, extensible coding agent harness released by Sakana AI on December 15, 2026, providing a desktop application and command-line interface paired by default with the Fugu Max v2 orchestration model.

**Also known as:** SakanaCode, Sakana AI Coding Agent

## Key facts

- **Developer:** Sakana AI [1]
- **Release Date:** December 15, 2026 [1]
- **License:** Apache 2.0 (core engine and CLI) [1]
- **Default Model:** Fugu Max v2 (Sakana API Platform) [1]
- **Platforms:** macOS desktop app; macOS and Linux CLI (Windows planned) [1]

## Basic facts

- **Developer:** Sakana AI [1]
- **Initial Release:** December 15, 2026 [1]
- **Repository:** github.com/SakanaAI/SakanaCode [2]
- **License:** Apache 2.0 [2]
- **Default Model:** Fugu Max v2 [1]
- **API Pricing:** $1.00 input / $4.50 output / $0.10 cached per 1M tokens [4]

## Overview and Architecture

Sakana Code is a coding agent harness designed to orchestrate language models across software development and document-analysis workflows. Announced by Sakana AI on December 15, 2026, it ships as a macOS desktop application alongside a command-line interface for macOS and Linux, with Windows support listed as planned. The core engine and CLI source code are published in the public SakanaAI/SakanaCode GitHub repository under the Apache 2.0 license. Rather than fixing a single workflow, the harness exposes a modular plugin architecture that allows developers to swap or extend the agent control loop, available toolset, user interface, editable system prompt, and WebAssembly-based middleware.[1][2][5]

## Capabilities and Workflows

Beyond reading and editing source code, Sakana Code can inspect local files, execute shell commands with explicit user permission, and analyze business documents or spreadsheets to produce sourced reports and charts. According to Sakana AI's release notes and Japanese technology press coverage, the desktop client also supports importing files from Google Drive so that non-engineering users can combine cloud documents with local workspace analysis. Permission prompts and editable system instructions are built into the harness so teams can inspect and constrain how the agent interacts with local environments.[1][5][6]

## Default Model and API Pricing

Sakana Code is paired by default with Fugu Max v2, an updated version of Sakana AI's Fugu Max orchestration model first introduced in September 2026. It is important to distinguish the open-source harness software from the hosted model service: while Sakana Code itself is distributed under Apache 2.0, calling Fugu Max v2 requires registering on the Sakana API Platform. On the Sakana API Platform model catalog, Fugu Max v2 is priced at $1.00 per million input tokens, $4.50 per million output tokens, and $0.10 per million cached input tokens. To encourage early adoption, Sakana AI offered $10 in free API credits through January 31, 2027, which ITmedia reported as capped at the first 5,000 accounts.[1][3][4][6]

## Availability and Unconfirmed Details

At launch, the desktop application is limited to macOS, while Linux users are supported through the CLI and Windows support remains a future roadmap item. Because the release occurred on December 15, 2026, independent third-party benchmark comparisons against competing coding agent harnesses, enterprise or regional deployment tiers, and typical real-world token spending under heavy multi-step workloads have not yet been independently documented.[1][5][6]

## Frequently asked questions

### Is Sakana Code completely free to use?

The Sakana Code core engine and CLI are open source under the Apache 2.0 license, but using the default hosted Fugu Max v2 model requires a Sakana API Platform account billed per token, with a promotional $10 credit available through January 31, 2027. [1][2][4][6]

### Which operating systems does Sakana Code support at launch?

At launch on December 15, 2026, Sakana Code supports a macOS desktop application and a CLI for macOS and Linux, with Windows support planned. [1][5]

### How can developers customize Sakana Code?

Sakana Code provides a plugin architecture that allows replacing or extending the control loop, toolset, user interface, editable system prompt, and WebAssembly middleware. [1][2]

### Can non-engineers use Sakana Code for non-coding documents?

Yes. Sakana Code supports analyzing local documents and spreadsheets to produce sourced reports and charts, and its desktop app can import files from Google Drive. [1][5][6]

## Quotable sentences

- Sakana AI released Sakana Code on December 15, 2026 as an extensible coding agent harness with a macOS desktop app and a macOS/Linux CLI. [1][5]
- The Sakana Code core engine and CLI are published on GitHub under the Apache 2.0 license with plugin support for the control loop, toolset, UI, and WebAssembly middleware. [1][2]
- Sakana Code uses Fugu Max v2 as its default orchestration model via the Sakana API Platform. [1][4]
- Fugu Max v2 API pricing is listed at $1.00 per million input tokens, $4.50 per million output tokens, and $0.10 per million cached input tokens. [4][6]
- Sakana AI offered a $10 promotional API credit through January 31, 2027, reported by ITmedia as available to the first 5,000 accounts. [1][6]

## Timeline

- 2026-09-11: Sakana AI introduces the Fugu Max orchestration model. [3]
- 2026-12-15: Sakana AI releases Sakana Code (desktop app and CLI) under Apache 2.0 alongside Fugu Max v2 on the Sakana API Platform. [1][2][5]
- 2027-01-31: Scheduled expiration date for the launch $10 free API credit promotion. [1][6]

## Sources

1. Sakana Code Release. Sakana AI. published 2026-12-15. https://sakana.ai/sakana-code-release/ (checked 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (checked 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. published 2026-09-11. https://sakana.ai/fugu-max-release/ (checked 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (checked 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). published 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (checked 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. published 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (checked 2026-12-17; tier 2: academic or news)

## Cite this page

Mimirwiki. "Sakana Code." Version 25bc5580, 2026-12-17. https://mimirwiki.com/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/wiki/sakana-code](https://mimirwiki.com/wiki/sakana-code)
