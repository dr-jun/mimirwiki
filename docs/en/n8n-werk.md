---
title: "n8n Werk"
subtitle: "Open-source Apache-2.0 desktop agent coding workspace (research preview) from n8n Labs"
canonical_url: https://mimirwiki.com/wiki/n8n-werk
language: en
page_class: entity
revision_sha256: 5df9e2fdb7532eab66deaf8185e21c435fcc1372d388b58bf27e548ade30c7df
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/n8n-werk.md
  txt: https://mimirwiki.com/wiki/n8n-werk.txt
  json: https://mimirwiki.com/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/wiki/n8n-werk.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/n8n-werk
  ja: https://mimirwiki.com/ja/wiki/n8n-werk
  zh: https://mimirwiki.com/zh/wiki/n8n-werk
  es: https://mimirwiki.com/es/wiki/n8n-werk
  de: https://mimirwiki.com/de/wiki/n8n-werk
  fr: https://mimirwiki.com/fr/wiki/n8n-werk
  pt: https://mimirwiki.com/pt/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  it: https://mimirwiki.com/it/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/wiki/n8n-werk](https://mimirwiki.com/wiki/n8n-werk)

# n8n Werk

> n8n Werk (n8n-io/werk) is a free, open-source (Apache-2.0) desktop agent workspace in research preview from n8n Labs, distinct from the main n8n workflow automation platform and n8n Assistant. Created December 10, 2026, the TypeScript repository reached 750 stars, 65 forks, and 1,785 commits by December 25, 2026, with latest release v0.1.103 (2026-12-25). Key features include parallel Git worktree threads, human review before merging changes, visual diagrams/clickable prototypes, autonomous background bots, and bring-your-own-model access. PR #246 adding Windows x64 foundation and WSL 2 support merged on December 24, 2026, and v0.1.103 ships macOS, Linux AppImage, and Windows setup.exe installers. Official Werk Terms of Use state they do not restrict Apache-2.0 rights.

n8n Werk (github.com/n8n-io/werk) is an open-source desktop coding-agent workspace developed by n8n Labs (n8n GmbH, Berlin) and released in December 2026 under the Apache License 2.0 as an early research preview. Separate from n8n's core node-based workflow automation platform, Werk runs its own customizable agent harness, parallel Git worktree-based coding threads, visual diagram and prototype outputs, and recurring autonomous bots using the user's own model provider keys or subscriptions.

**Also known as:** Werk, n8n-io/werk, 엔에이트엔 워크

## Key facts

- **Developer / Status:** n8n Labs (n8n GmbH, Berlin); early research preview [5]
- **License / Terms:** Apache License 2.0; Werk Terms do not restrict Apache-2.0 rights [5]
- **Latest Release (2026-12-25):** v0.1.103 (2026-12-25T13:24Z; macOS, Linux AppImage, Windows setup.exe) (as of 2026-12-25) [2]
- **GitHub Metrics (2026-12-25):** 750 stars, 65 forks, 1,785 commits, 30 open issues (TypeScript) (as of 2026-12-25) [1]
- **Windows x64 (PR #246):** Merged 2026-12-24T22:15Z (included from v0.1.102 onward) (as of 2026-12-25) [6]

## Basic facts

- **Product Name:** n8n Werk (repository: n8n-io/werk) [1]
- **Developer:** n8n Labs / n8n GmbH (Novalisstr. 10, Berlin, Germany) [5]
- **Development Stage:** Research preview [5]
- **Repository Created:** December 10, 2026 [1]
- **Primary Language:** TypeScript [1]
- **Source License:** Apache License 2.0 [1]
- **Latest Release:** v0.1.103 (December 25, 2026) (as of 2026-12-25) [2]
- **GitHub Snapshot (2026-12-25):** 750 stars, 65 forks, 1,785 commits (as of 2026-12-25) [1]
- **Release Artifacts (v0.1.103):** macOS (.dmg/.zip), Linux x86_64 (.AppImage), Windows x64 (-setup.exe), CLI (.tgz) [2]

## Distinction from the main n8n automation platform

n8n Werk is a **separate product** from n8n's established node-based workflow automation platform and from `n8n Assistant` (which builds, runs, and fixes n8n workflows from plain-language instructions for self-hosted Enterprise teams).[8] Developed by **n8n Labs** as an early **research preview**, Werk is a standalone desktop workspace centered on software engineering and agent coding rather than drag-and-drop workflow nodes.[5][7][8]

The GitHub repository `n8n-io/werk` describes it as "an open-source agent workspace with its own SoTA harness and autonomous bots."[1] ("SoTA" is the project's own description rather than an independently benchmarked claim.)

## Key capabilities and bring-your-own-model approach

According to the project repository and independent coverage from Create With (`2026-12-21`) and AIAgentsList, Werk combines several capabilities inside one desktop app:[1][7][8]

- **Parallel Git worktree threads:** Users can run multiple coding tasks side by side in isolated Git worktrees and review proposed changes before accepting them into the codebase.[7][8]
- **Customizable agent harness:** Unlike wrappers tied strictly to external CLI agents, Werk runs its own agent harness that builders can modify.[1][7][8]
- **Visual artifacts and autonomous bots:** Threads can output diagrams and clickable prototypes alongside code, and recurring jobs can be handed to background autonomous bots.[1][7][8]
- **Bring your own model:** Users connect their own API keys or model provider subscriptions (such as Claude or ChatGPT access).[7][8]

## Apache-2.0 license and Werk Terms of Use

The `n8n-io/werk` source code is distributed under the **Apache License 2.0**.[1] Alongside it, n8n GmbH maintains the **Werk Terms of Use** (last updated **December 21, 2026**), governing use of Werk as distributed by n8n and any services n8n operates for it.[5] The Terms explicitly state that **"nothing in these Terms restricts the rights that licence grants,"** confirming that Apache-2.0 source-code rights remain unrestricted.[5]

## December 2026 releases, repository metrics, and PR #246

As of **December 25, 2026** (`23:00 UTC`), the `n8n-io/werk` repository (created December 10, 2026) reports **750 stars**, **65 forks**, **30 open issues**, and **1,785 commits**, shipping rapid daily releases:[1][2]

| Milestone / Release | Timestamp (UTC) | Notable details |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | Diagram context-menu fix, Ubuntu 24.04+ Linux AppImage AppArmor profile, `worktree_created` telemetry [4] |
| **v0.1.101** | 2026-12-24 12:49 | Continued desktop/core updates prior to Windows merge [3] |
| **PR #246 merged** | 2026-12-24 22:15 | Merged **Windows x64 foundation**, platform adapters, CI smoke test, Windows restricted sandbox, and WSL 2 core [6] |
| **v0.1.102** | 2026-12-24 22:39 | First release incorporating PR #246 Windows x64 installer assets [2] |
| **v0.1.103 (latest)** | 2026-12-25 13:24 | Mod authoring DX & read-only MCP access, cross-platform perf optimizations, board review trigger; includes `mac.dmg`, `linux-x86_64.AppImage`, and `setup.exe` [2] |

Note that some earlier third-party directory listings (such as AIAgentsList) still describe Werk as limited to Apple Silicon Macs and Linux without Windows support, reflecting the state prior to the December 24, 2026 merge of PR #246 and subsequent Windows installer releases.[2][6][7]

## Unconfirmed items and research-preview limitations

As of December 25, 2026, the following remain unconfirmed in the cited sources:

- **Hosted/enterprise roadmap:** No confirmed release schedule or pricing for a hosted, cloud, or managed enterprise edition of n8n Werk.[7]
- **Independent security audits and benchmarks:** No third-party security audit or independent coding benchmark comparing Werk's harness against competing coding agents has been confirmed.[7]
- **Production stability:** Official Terms and independent listings designate Werk as an early **research preview**, not a stable production-supported release.[5][7][8]

## Frequently asked questions

### How is n8n Werk different from the main n8n automation platform?

n8n Werk is a separate desktop workspace built for parallel coding with AI agents, custom harnesses, visual prototypes, and autonomous bots, rather than n8n's node-based workflow automation tool or n8n Assistant. [1][8]

### What license does n8n Werk use, and do the Terms of Use restrict it?

The source code is licensed under Apache License 2.0. n8n GmbH's Werk Terms of Use (updated December 21, 2026) explicitly state that nothing in the Terms restricts the rights granted by the Apache-2.0 license. [1][5]

### Does n8n Werk support Windows?

Yes. PR #246 adding Windows x64 foundation, platform adapters, a restricted sandbox, and WSL 2 core support merged on December 24, 2026, and release v0.1.103 (December 25, 2026) distributes a Windows setup.exe installer alongside macOS and Linux AppImage builds. [2][6]

### What is the latest release and GitHub activity of n8n Werk as of December 25, 2026?

As of December 25, 2026 (23:00 UTC), the latest release is v0.1.103 (published 13:24 UTC), and the repository records 750 stars, 65 forks, 30 open issues, and 1,785 commits. [1][2]

### Is n8n Werk ready for production enterprise use?

No; both n8n's official terms and independent reviews describe Werk as an early research preview. No commercial hosted-team launch schedule or third-party security audit is confirmed yet. [5][7][8]

## Quotable sentences

- n8n Werk (github.com/n8n-io/werk) is an open-source Apache-2.0 desktop coding-agent workspace (research preview) from n8n Labs, separate from the core n8n workflow automation platform. [1][5][8]
- n8n's Werk Terms of Use (updated December 21, 2026) explicitly state that nothing in the Terms restricts the rights granted by Apache License 2.0. [5]
- As of December 25, 2026, n8n-io/werk has 750 stars, 65 forks, 1,785 commits, and latest release v0.1.103 (published 2026-12-25T13:24Z). [1][2]
- PR #246 (Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core) merged on December 24, 2026, and v0.1.103 ships macOS, Linux x86_64 AppImage, and Windows setup.exe installers. [2][6]
- No independent third-party security audit, coding benchmark, or commercial hosted-version launch schedule for n8n Werk is confirmed as of December 25, 2026. [7]

## Timeline

- 2026-12-10: The n8n-io/werk TypeScript repository was created on GitHub under Apache-2.0. [1]
- 2026-12-21: Create With covered n8n Werk's open-source release, and n8n updated the Werk Terms of Use. [5][8]
- 2026-12-23: Release v0.1.100 shipped with Linux AppImage AppArmor support and UI fixes; PR #246 for Windows x64 was opened. [4][6]
- 2026-12-24: Release v0.1.101 shipped (12:49 UTC), PR #246 (Windows x64 foundation & WSL 2) merged (22:15 UTC), and v0.1.102 released (22:39 UTC). [2][3][6]
- 2026-12-25: Release v0.1.103 shipped (13:24 UTC) with mod authoring improvements, read-only MCP access, and cross-platform installers. [2]

## Sources

1. n8n-io/werk Repository. GitHub (n8n Labs). published 2026-12-10. https://github.com/n8n-io/werk (checked 2026-12-25; tier 3: official site)
2. Releases (latest v0.1.103) · n8n-io/werk. GitHub (n8n Labs). published 2026-12-25. https://github.com/n8n-io/werk/releases (checked 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). published 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (checked 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). published 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (checked 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. published 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (checked 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). published 2026-12-24. https://github.com/n8n-io/werk/pull/246 (checked 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (checked 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. published 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (checked 2026-12-25; tier 2: academic or news)

## Cite this page

Mimirwiki. "n8n Werk." Version 5df9e2fd, 2026-12-25. https://mimirwiki.com/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/wiki/n8n-werk](https://mimirwiki.com/wiki/n8n-werk)
