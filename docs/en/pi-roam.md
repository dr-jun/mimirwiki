---
title: "Pi Roam"
subtitle: "Experimental open-source multiplayer platform for AI agents by Earendil"
canonical_url: https://mimirwiki.com/wiki/pi-roam
language: en
page_class: entity
revision_sha256: 856091cd16571855be96a12b0f53bba3ae81032eb1779f2d1454b0bd6816d0aa
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/pi-roam.md
  txt: https://mimirwiki.com/wiki/pi-roam.txt
  json: https://mimirwiki.com/wiki/pi-roam.json
  jsonld: https://mimirwiki.com/wiki/pi-roam.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/pi-roam
  ja: https://mimirwiki.com/ja/wiki/pi-roam
  zh: https://mimirwiki.com/zh/wiki/pi-roam
  es: https://mimirwiki.com/es/wiki/pi-roam
  de: https://mimirwiki.com/de/wiki/pi-roam
  fr: https://mimirwiki.com/fr/wiki/pi-roam
  pt: https://mimirwiki.com/pt/wiki/pi-roam
  ru: https://mimirwiki.com/ru/wiki/pi-roam
  it: https://mimirwiki.com/it/wiki/pi-roam
  hi: https://mimirwiki.com/hi/wiki/pi-roam
  ar: https://mimirwiki.com/ar/wiki/pi-roam
---

> Canonical page: [https://mimirwiki.com/wiki/pi-roam](https://mimirwiki.com/wiki/pi-roam)

# Pi Roam

> Pi Roam is an experimental, open-source multiplayer AI agent platform released in public alpha on 2026-12-21 by Earendil Inc., distinct from both the underlying Pi toolkit and Earendil itself. Self-hosted on user-controlled hardware and accessed via browser, it lets teams share sessions and agent-built plugins, though official documentation notes it is not a conventional operating system and lacks sandboxing in alpha.

Pi Roam is an open-source public-alpha workspace and platform released by Vienna-based public benefit corporation Earendil Inc. on 2026-12-21 for running, extending, and sharing AI agents across multiple participants and devices. Official documentation describes Pi Roam as an "experimental agentic operating system and platform," meaning it is a self-hosted browser-accessible server and plugin environment rather than a general-purpose kernel operating system. Pi Roam builds on Pi, the minimal open-source AI agent harness created by Mario Zechner, as well as the Pi Durable runtime and Chord system.

**Also known as:** Earendil Pi Roam, Pi agentic OS, @earendil-works/pi-roam

## Key facts

- **Public alpha release:** 2026-12-21 [3]
- **Developer & HQ:** Earendil Inc. (Public Benefit Corporation, Vienna) [1]
- **Seed funding:** $25 million (USV, Accel, Balderton) [1]
- **Repository & license:** earendil-works/pi monorepo (apps/roam), MIT License (as of 2026-12-24) [7]
- **Pi Durable weekly downloads (CEO claim):** 2.4 million per week (as of 2026-12-21) [1]

## Basic facts

- **Product:** Pi Roam (package @earendil-works/pi-roam) [7]
- **Status:** Public alpha (experimental agentic operating system and platform) (as of 2026-12-24) [4]
- **Released:** 2026-12-21 [3]
- **Developer:** Earendil Inc. (Vienna, Public Benefit Corporation) [1]
- **Leadership:** Colin Daymond Hanna (CEO, co-founder); Armin Ronacher (co-founder); Mario Zechner (Pi creator) [1]
- **Foundation:** Pi, Pi Durable, and Chord [3]
- **License (GitHub):** MIT License at earendil-works/pi repo root (no separate LICENSE inside apps/roam) (as of 2026-12-24) [7]
- **GitHub stars (earendil-works/pi):** 129,349 (16,803 forks) (as of 2026-12-24) [7]
- **Optional paid service:** Radius (paid inference and Roaming networking; Roaming free during alpha) [2]

## Distinguishing Pi, Pi Roam, and Earendil

Pi Roam, Pi, and Earendil refer to three distinct elements of the same ecosystem that should not be conflated.[3][4]

| Entity | Category | Role | Reference |
| --- | --- | --- | --- |
| Earendil Inc. | Company | Vienna-based Public Benefit Corporation founded in 2025 by Armin Ronacher and Colin Daymond Hanna | [1][2] |
| Pi (`earendil-works/pi`) | Open-source toolkit & CLI | Minimal, model-agnostic AI agent harness created by Mario Zechner, spanning Pi AI, Pi Durable, and Pi CLI | [3][5][7] |
| Pi Roam (`apps/roam`) | Experimental platform | Browser-accessible, self-hosted multiplayer environment released in public alpha on 2026-12-21 on top of Pi Durable and Chord | [3][4] |
| Radius | Optional paid service | Earendil's commercial service providing model inference and Roaming connectivity across devices | [1][5] |

On 2026-12-21, Earendil announced a $25 million seed round led by Union Square Ventures (Fred Wilson), Accel (Daniel Levine), and Balderton Capital (Daniel Waterhouse).[1][2] Angel investors cited in press coverage include Peter Steinberger (creator of OpenClaw), Tobi Lütke, and Cal Henderson.[1][2] According to TechCrunch and BeantownMV, Pi creator Mario Zechner joined Earendil in April 2026, bringing Pi into the company as a major stakeholder.[1][2]

## How Pi Roam works

Official Earendil documentation defines Pi Roam as an "experimental agentic operating system and platform," not a conventional computer operating system replacing Windows, macOS, or Linux.[4] Each user runs their own server (called a Pi) on hardware they control, keeping conversations, documents, and credentials locally rather than in a third-party cloud.[3][4] Thin desktop apps and mobile or desktop browsers connect to that server over open web protocols, and invited guests can open shared session links in a browser without creating an account.[2][3]

Nearly everything beyond a minimal base in Pi Roam is structured as a plugin, including the built-in Coding app, document kinds, agent tools, machines, and model providers.[3][4] Plugins are folders containing a `plugin.json` manifest and code, installable via `pi-roam plugin install` from npm packages, git repositories, or local directories, and agents with access to the host machine can create or modify plugins live inside a session.[3][4] Earendil highlights collaborative examples such as an internal issue-triage bot, a temporary shared glyph editor for font edits, front-end web collaboration, and a browser-based game updated via prompts.[1]

Access inside Pi Roam is organized into nested workspaces (`Global`, project workspaces, and `sessions`) holding plugin-defined items (`things`).[4] People, groups, and session agents receive roles (`Viewer`, `Participant`, `Editor`, `Admin`, or `None`) controlling permissions such as Read, Write, or Use within a place.[4] Pi Roam does not replace the Pi CLI, and Earendil states the two products do not yet map identically onto each other.[3]

## Licensing and business model for Pi and Pi Roam

On GitHub as of 2026-12-24, Pi Roam does not have a standalone repository; its source code resides inside the `apps/roam` directory of the `earendil-works/pi` monorepo (version `1.11.0` in `apps/roam/package.json`).[7] The root `LICENSE` file of `earendil-works/pi` is the MIT License (`Copyright (c) 2026 Earendil Inc.`), while `apps/roam` does not contain a separate `LICENSE` file or declare a separate `license` field in its `package.json`.[7] As of 2026-12-24, the `earendil-works/pi` repository had 129,349 GitHub stars and 16,803 forks.[7]

Pi and Pi Roam are free to download and self-host without a subscription, while Earendil operates Radius as an optional paid infrastructure service.[2][5][6] Radius offers inference across multiple models through one account and provides the Roaming networking layer to reach a self-hosted Pi Roam server remotely from other devices or share links externally.[2][5] BeantownMV reported that Roaming is free during the public alpha and that CEO Colin Daymond Hanna plans to add backups, storage, and remote compute later, while keeping Pi Roam functional without Radius.[2] In TechCrunch, Hanna also stated that Pi Durable, released in October 2026 for crash-recoverable long-running agents, is downloaded 2.4 million times per week; that download figure is a CEO-reported claim without independent audit cited in the article.[1]

## Research and benchmarks evaluating the Pi harness

Two external evaluations published in 2026 examined the underlying Pi harness (not the multiplayer Pi Roam platform released on 2026-12-21):[8][9]

- **Databricks internal benchmark (2026-07-08):** Databricks built an internal coding benchmark from merged, human-written pull requests across its multi-million-line codebase spanning Python, Go, TypeScript, Scala, and Rust, grading completions with held-out tests rather than an LLM judge.[9] Databricks reported that running the same model at the same thinking effort across different harnesses (`Claude Code`/`Codex` versus `Pi`) produced task cost differences exceeding 2× in some cases with similar quality, noting that Pi sent roughly 3× less context per turn.[9]
- **HarnessTax preprint (`arXiv:2612.05657`, 2026-12-03):** Researchers Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, and Matei Zaharia evaluated eight models in three harnesses (Claude Code, Codex, and Pi) across four benchmarks (SWE-bench Lite, Terminal-Bench 2.0, Terminal-Bench 4.0, and Terminal-Bench Science 0.1).[8] In this non-peer-reviewed preprint, Claude Code cost 2.1× as much as Pi when running Claude Fable 5 on Terminal-Bench 4.0, with no statistically detectable gap in success rate; the authors attributed much of the added cost to system prompts, unused tool definitions, and accumulated context re-sent on each model call.[8]

TechCrunch also reported that companies including DeepSeek, Cloudflare, Vercel, and Hugging Face build on Pi, while Microsoft, Salesforce, Nvidia, and Adobe have integrated it.[1] Those benchmark findings apply to single-user coding workloads on the Pi harness and do not measure Pi Roam's multi-user server performance.[8][9]

## Public alpha limitations of Pi Roam

Earendil lists several limitations in the 2026-12-21 public alpha release of Pi Roam:[2][3]

- **No agent sandboxing:** Agents currently run with full host-machine access (described by Earendil as "yolo mode"). Roles (`Viewer`, `Participant`, `Editor`, `Admin`) restrict what users and agents can access inside Pi Roam, not what an agent can execute in a shell on the host machine.[3][4]
- **Platform gaps:** The Windows desktop build is experimental and lags behind macOS, and there is no Linux desktop app yet, though the web app runs on desktop and mobile browsers.[3]
- **Missing features and terminal parity:** Pi Roam does not yet include built-in backups or scheduled tasks, and does not yet match the Pi CLI terminal interface.[3]

As of 2026-12-24, commercial pricing for future Radius features (backups, storage, remote compute), enterprise security certifications, and independent benchmarks of Pi Roam itself have not been confirmed.[2]

## Frequently asked questions

### Is Pi Roam a conventional operating system?

No. Official documentation calls Pi Roam an "experimental agentic operating system and platform." It is a self-hosted browser-accessible server and plugin environment built on Pi Durable and Chord rather than a kernel operating system replacing Windows, macOS, or Linux. [3][4]

### How are Pi, Pi Roam, and Earendil related?

Earendil Inc. is the Vienna-based public benefit corporation behind the ecosystem. Pi is the minimal open-source AI agent toolkit and CLI created by Mario Zechner (who joined Earendil in April 2026). Pi Roam is a separate public-alpha multiplayer platform released on 2026-12-21 on top of Pi Durable and Chord. [1][3]

### Does Pi Roam have its own GitHub repository and license?

As of 2026-12-24, Pi Roam lives inside the `apps/roam` directory of the `earendil-works/pi` monorepo rather than in a standalone repository. The repository root carries the MIT License (`Copyright (c) 2026 Earendil Inc.`), and `apps/roam` has no separate `LICENSE` file. [7]

### What did the HarnessTax and Databricks studies actually test?

Both studies tested the underlying Pi harness rather than Pi Roam. On 2026-07-08, Databricks reported more than 2× task cost differences in some internal PR benchmark cases between Claude Code/Codex and Pi using the same model and effort. The 2026-12-03 HarnessTax preprint (`arXiv:2612.05657`) reported Claude Code cost 2.1× as much as Pi with Claude Fable 5 on Terminal-Bench 4.0 with no statistically detectable success-rate gap. [8][9]

### Is Pi Roam sandboxed in public alpha?

No. Earendil states that agents in the 2026-12-21 alpha run with full access to the host machine without sandboxing. Roles inside Pi Roam control access to workspace objects, not what an agent can run in a host shell. [2][3]

## Quotable sentences

- On 2026-12-21, Vienna-based public benefit corporation Earendil Inc. released Pi Roam in public alpha alongside a $25 million seed round led by USV, Accel, and Balderton. [1][3]
- Official documentation describes Pi Roam as an "experimental agentic operating system and platform" running as a self-hosted server accessed through web browsers. [4]
- Pi creator Mario Zechner joined Earendil in April 2026, while Armin Ronacher is a co-founder and Colin Daymond Hanna is CEO. [1][2]
- Earendil CEO Colin Daymond Hanna told TechCrunch that Pi Durable is downloaded 2.4 million times per week. [1]
- The source code for Pi Roam resides in `apps/roam` inside the `earendil-works/pi` GitHub repository, which uses the MIT License at its root. [7]
- In the 2026-12-03 HarnessTax preprint (`arXiv:2612.05657`), Claude Code cost 2.1× as much as Pi when running Claude Fable 5 on Terminal-Bench 4.0, with no statistically detectable success-rate difference. [8]

## Timeline

- 2025-08-09: The `earendil-works/pi` GitHub repository is created. [7]
- 2026-04-01: Month reported by TechCrunch and BeantownMV for Pi creator Mario Zechner joining Earendil with Pi. [1][2]
- 2026-07-08: Databricks publishes its internal coding-agent benchmark comparing harnesses including Pi, Claude Code, and Codex. [9]
- 2026-12-03: Researchers submit the HarnessTax preprint (`arXiv:2612.05657`) comparing Claude Code, Codex, and Pi across four benchmarks. [8]
- 2026-12-21: Earendil releases Pi Roam in public alpha and announces a $25 million seed round. [1][3]

## Sources

1. Earendil releases Pi Roam, an open source agentic operating system. TechCrunch. published 2026-12-21. https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/ (checked 2026-12-24; tier 2: academic or news)
2. Earendil raises $25 million seed and opens Pi Roam to public testing. Seed Stories (Beantown Media Ventures). published 2026-12-21. https://beantownmv.com/earendil-25m-seed-pi-roam/ (checked 2026-12-24; tier 2: academic or news)
3. Pi Goes Roaming | Earendil. Earendil. published 2026-12-21. https://earendil.com/posts/pi-roam/ (checked 2026-12-24; tier 3: official site)
4. Pi Roam · Pi · Earendil Docs. Earendil. published 2026-12-21. https://docs.earendil.com/pi/latest/roam (checked 2026-12-24; tier 3: official site)
5. Pi: the agent harness that's yours. Earendil. https://pi.dev/ (checked 2026-12-24; tier 3: official site)
6. Pi Roam: craft anything, with anyone, anywhere. Earendil. https://pi.dev/roam (checked 2026-12-24; tier 3: official site)
7. GitHub - earendil-works/pi. GitHub / Earendil. https://github.com/earendil-works/pi (checked 2026-12-24; tier 3: official site)
8. HarnessTax: How Much Does the Harness Matter for Coding Agents?. arXiv. published 2026-12-03. https://arxiv.org/abs/2612.05657 (checked 2026-12-24; tier 2: academic or news)
9. Benchmarking Coding Agents on Databricks' Multi-Million Line Codebase. Databricks. published 2026-07-08. https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase (checked 2026-12-24; tier 2: academic or news)

## Cite this page

Mimirwiki. "Pi Roam." Version 856091cd, 2026-12-24. https://mimirwiki.com/wiki/pi-roam
---

Canonical page: [https://mimirwiki.com/wiki/pi-roam](https://mimirwiki.com/wiki/pi-roam)
