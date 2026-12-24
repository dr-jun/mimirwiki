---
title: "Superserve"
subtitle: "Firecracker microVM sandbox platform with open-source Apache-2.0 SDKs, CLI, and MCP server for long-running AI agents"
canonical_url: https://mimirwiki.com/wiki/superserve
language: en
page_class: entity
revision_sha256: 6ec15979f68aff75fe65b3485adad09389a5bf4d8058df2fcaff36f06b036ba1
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/superserve.md
  txt: https://mimirwiki.com/wiki/superserve.txt
  json: https://mimirwiki.com/wiki/superserve.json
  jsonld: https://mimirwiki.com/wiki/superserve.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/wiki/superserve](https://mimirwiki.com/wiki/superserve)

# Superserve

> According to Superserve's website and GitHub repository, the platform targets agent harnesses such as Claude Code, Codex, Cursor, OpenCode, Hermes, and OpenClaw with isolated virtual machines billed on a managed service starting at $20/month (plus a limited free trial). The Apache-2.0 repository covers client SDKs, CLI, MCP server, and console code rather than the hosted Firecracker server runtime. Performance benchmarks and compliance claims come from project materials and have not been independently audited in the reviewed sources.

Superserve is a cloud sandbox platform built on Firecracker microVMs for long-running artificial intelligence (AI) agents, providing persistent disks, pause and resume with preserved VM state, snapshot forking, egress rules, and a credential-swapping secrets broker. Its public GitHub repository (superserve-ai/superserve) is licensed under Apache-2.0 and distributes the TypeScript and Python SDKs, command-line interface (CLI), Model Context Protocol (MCP) server, web console, and documentation.

**Also known as:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## Key facts

- **Open-source scope / License:** Apache-2.0 (SDKs, CLI, MCP server, console, docs; not server runtime) [1]
- **Supported SDK languages:** TypeScript (@superserve/sdk 0.15.0) and Python (superserve 0.15.0, Python >=3.9) [2]
- **CLI / MCP packages:** @superserve/cli (2.0.0) and @superserve/mcp (0.8.0) [1]
- **Managed pricing (site):** Limited free trial; paid plans start at $20/month ($20 usage included) (as of 2026-12-23) [3]
- **VPC deployment:** AWS, GCP, or Azure VPC (early-partner onboarding; no public self-host runtime) [3]
- **GitHub repository:** 533 stars, 63 forks (created Oct. 10, 2025; pushed Dec. 22, 2026) (as of 2026-12-23) [1]

## Basic facts

- **Project Name:** Superserve [3]
- **Repository:** github.com/superserve-ai/superserve [1]
- **Repository License:** Apache License 2.0 [1]
- **Monorepo Stack:** Bun workspaces, Turborepo, uv, Next.js 16 console, Mintlify docs [2]
- **SDKs:** TypeScript (@superserve/sdk), Python (superserve) [2]
- **Virtualization (site claim):** Firecracker microVMs on bare-metal hosts with NVMe storage [3]
- **Agent Integrations (site):** Claude Code, Codex, Cursor, LangChain, OpenCode, Kilo Code, Hermes, OpenClaw, Agno [3]
- **Compliance Status (site claim):** States HIPAA compliant; SOC 2 Type II in audit (as of 2026-12-23) [3]
- **Website:** https://www.superserve.ai/ [3]

## Overview and open-source scope

**Superserve** is a cloud sandbox platform designed for long-running artificial intelligence (AI) agents that need persistent environments across turns, days, or weeks.[3] According to the project's website and product directory listing, each sandbox runs as a **Firecracker microVM** (a lightweight virtualization technology) on bare-metal hosts backed by NVMe storage, separating it from other sandboxes and from the developer's local machine.[3][7]

Inspection of the public GitHub repository (`superserve-ai/superserve`, created October 10, 2025; 533 stars and 63 forks as of December 23, 2026) shows an important scope distinction:[1][2] - **What is open source (Apache-2.0)**: `packages/` contains `cli` (`@superserve/cli`), `mcp` (`@superserve/mcp`), `python-sdk` (`superserve`, Python >=3.9), `sdk` (`@superserve/sdk`), `ui`, `tailwind-config`, and `typescript-config`; `apps/` contains `console` (Next.js 16 dashboard), `mcp`, and `ui-docs`; plus `docs/` (Mintlify) and end-to-end tests, managed with Bun workspaces, Turborepo, and uv.[1][2] The project website likewise states that the "TypeScript and Python SDKs, the CLI, and the MCP server are on GitHub under Apache-2.0."[3] - **What is not in the public repository**: The hosted Firecracker microVM hypervisor and control-plane server runtime are not listed in the repository.[1] For private infrastructure, the website describes **"Deploy in your own VPC"** across AWS, GCP, or Azure for a small group of early partners rather than open-source self-hosting documentation.[3]

## Features, MCP server, and security controls (project claims)

According to Superserve's website, blog announcements, and third-party directory summaries, the platform offers the following capabilities:[3][4][6][7] - **Pause, resume, and snapshot forking**: Pausing checkpoints memory, running processes, and filesystem state to disk and stops compute billing while idle; subsequent commands or `connect()` calls resume the sandbox. Snapshots allow branching independent forks from a shared prepared state for parallel runs or evaluations.[3][7] - **Programmable networking**: Supports CIDR and domain egress allow/deny lists, outbound HTTP/HTTPS request logging (allowed, blocked, or failed), and public or token-gated preview URLs.[3][7] - **Secrets broker**: Project blog and marketplace descriptions state that API keys are not placed directly inside the sandbox; instead, environment variables hold proxy tokens, and real credentials are swapped in at the network edge only for approved outbound hosts, with usage audited.[4][7] - **Interfaces and integrations**: Supports TypeScript, Python, REST API, CLI (`superserve mcp serve`), and `@superserve/mcp` (documented in CorpusIQ for stdio MCP setups using `SUPERSERVE_API_KEY` or CLI login via `~/.superserve/config.json`).[3][6] Blog posts published between May and November 2026 describe integrations with Harbor/Terminal-Bench evaluations, Cursor Cloud Agents, Phaser, Claude Managed Agents, Hermes, and OpenClaw.[4] - **Pricing and compliance statements**: Superserve states users can start on a limited free trial (no card required), with paid plans starting at **$20/month** including $20 of usage, plus Pro and Enterprise tiers.[3] Its website states it is **"HIPAA compliant"** with **"SOC 2 Type II in audit"** and links to a trust center.[3]

## Package versions and unverified comparisons

As of December 23, 2026, the GitHub repository's `main` branch lists `@superserve/sdk` **0.15.0**, Python `superserve` **0.15.0**, `@superserve/cli` **2.0.0**, and `@superserve/mcp` **0.8.0**.[1] An earlier community post on daily.dev (May 14, 2026) referenced an older SDK version `0.6.0`.[5]

Superserve's homepage displays a startup-latency chart attributed to **"ComputeSDK, Oct 23, 2026"** showing median time from `create()` to first command across 100 concurrent sandboxes (`0.41 s` for Superserve, compared with listed values for Cloudflare `0.68 s`, Vercel `0.72 s`, Modal `1.07 s`, Daytona `1.09 s`, E2B `1.44 s`, and Google Cloud Run `3.12 s`).[3] Because the underlying ComputeSDK test methodology, hardware configuration, and raw dataset were not independently opened or verified in this review, these figures are recorded solely as **project-displayed claims**, not as an independently established performance ranking.[3]

## Limitations and unconfirmed items

As of December 23, 2026, the following items were not confirmed in the sources reviewed:[1][3] - Independent third-party security audits of sandbox isolation, side-channel resistance, or completed SOC 2 Type II certification (listed by the site as "in audit").[3] - Full pricing tables for Pro and Enterprise tiers, exact free-trial credit caps, and service-level agreement (SLA) terms.[3] - Independent reproduction or raw methodology behind the ComputeSDK latency chart displayed on Superserve's homepage.[3] - Public self-hosted deployment code or instructions for running the Firecracker backend outside Superserve's managed or early-partner VPC service.[1][3]

## Frequently asked questions

### Is the entire Superserve backend open source?

No. The Apache-2.0 GitHub repository (superserve-ai/superserve) contains the TypeScript and Python SDKs, CLI, MCP server, Next.js console, UI packages, docs, and tests. The hosted Firecracker microVM runtime and control plane are not included in that repository; private cloud use is offered via early-partner VPC onboarding. [1][2][3]

### What SDK languages and tools does Superserve provide?

The repository includes TypeScript (@superserve/sdk 0.15.0), Python (superserve 0.15.0, requiring Python 3.9 or newer), a CLI (@superserve/cli 2.0.0), an MCP server (@superserve/mcp 0.8.0), and a REST API. [1][2][3]

### How does Superserve's secrets broker work according to project materials?

According to Superserve's blog and marketplace listing, API keys are not stored directly inside the sandbox. Environment variables hold proxy tokens, and the platform swaps in the real credential at the network edge only for approved outbound hosts while logging usage. [4][7]

### Has Superserve been independently verified as faster than E2B, Modal, or Daytona?

Superserve's homepage cites a ComputeSDK chart dated October 23, 2026 listing 0.41 s median startup time for 100 concurrent sandboxes. Because the underlying test methodology and raw data were not independently verified in the sources reviewed, Superserve is not confirmed as faster than competing platforms. [3]

### What pricing and compliance details does Superserve state?

Its website lists a limited free trial with no card required and paid plans starting at $20/month (including $20 of usage), with Pro and Enterprise tiers for larger sandboxes. It states it is HIPAA compliant with SOC 2 Type II currently in audit. [3]

## Quotable sentences

- The GitHub repository superserve-ai/superserve is licensed under Apache-2.0 and distributes TypeScript (@superserve/sdk 0.15.0) and Python (superserve 0.15.0, >=3.9) SDKs, @superserve/cli (2.0.0), @superserve/mcp (0.8.0), console UI, and docs, not the hosted Firecracker server runtime. [1][2]
- Superserve describes its sandboxes as Firecracker microVMs supporting pause/resume (preserved memory, processes, and disk), snapshot forking, CIDR/domain egress rules, request logging, and edge credential swapping. [3][4][7]
- Superserve's website states paid plans start at $20/month ($20 usage included), private cloud deployment is via early-partner AWS/GCP/Azure VPC onboarding, and it claims HIPAA compliance with SOC 2 Type II in audit. [3]
- Superserve's homepage displays a startup-latency chart attributed to ComputeSDK (Oct. 23, 2026) listing 0.41 s for Superserve, but raw methodology and independent verification were not reviewed. [3]
- CorpusIQ documents configuring @superserve/mcp via SUPERSERVE_API_KEY or CLI login (~/.superserve/config.json) using stdio transport. [6]

## Timeline

- 2025-10-10: The public GitHub repository superserve-ai/superserve was created. [1]
- 2026-05-14: daily.dev featured the repository, citing earlier SDK version 0.6.0. [5]
- 2026-06-19: Superserve published a blog post introducing Superserve Secrets edge credential swapping (following a June 12 Claude Managed Agents integration post). [4]
- 2026-10-01: Superserve published an integration post on running Cursor Cloud Agents on Superserve sandboxes. [4]
- 2026-11-04: Superserve published a guide on running Harbor and Terminal-Bench evaluations in parallel cloud sandboxes. [4]
- 2026-12-22: Most recent commit pushed to superserve-ai/superserve main branch (observed Dec. 23, 2026). [1]

## Sources

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (checked 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (checked 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (checked 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (checked 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. published 2026-05-14. https://daily.dev/posts/yba8xuinv (checked 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (checked 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (checked 2026-12-23; tier 2: academic or news)

## Cite this page

Mimirwiki. "Superserve." Version 6ec15979, 2026-12-23. https://mimirwiki.com/wiki/superserve
---

Canonical page: [https://mimirwiki.com/wiki/superserve](https://mimirwiki.com/wiki/superserve)
