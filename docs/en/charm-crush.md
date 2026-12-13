---
title: "Crush (Charm)"
subtitle: "Charmbracelet's cross-platform terminal AI coding agent supporting multiple LLMs, LSPs, and MCP"
canonical_url: https://mimirwiki.com/wiki/charm-crush
language: en
page_class: entity
revision_sha256: c83851281d6542bb7fa5c743e2994d871c4d9788dd87535eb90dcb07e779cc53
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/charm-crush.md
  txt: https://mimirwiki.com/wiki/charm-crush.txt
  json: https://mimirwiki.com/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/wiki/charm-crush.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/wiki/charm-crush](https://mimirwiki.com/wiki/charm-crush)

# Crush (Charm)

> Distributed as a statically linked binary for macOS, Linux, Windows, Android, and BSD systems, Crush runs in a terminal user interface (TUI) by default and supports headless automation, mid-session model switching, and per-project sessions. Released as v1.0.0 on December 10, 2026 UTC, Crush added an interactive terminal panel with human keyboard handoff (ctrl+t), tail-preserving context compaction, and a dedicated documentation site under the FSL-1.1-MIT license.

Crush is a terminal-based AI coding agent developed by Charmbracelet, Inc. that connects a developer's chosen large language models (LLMs), Language Server Protocols (LSPs), and Model Context Protocol (MCP) tools directly to local codebases and shell workflows.

**Also known as:** Crush, Charm Crush, charmbracelet/crush

## Key facts

- **Developer:** Charmbracelet, Inc. [6]
- **v1.0.0 Release:** December 10, 2026 (15:43 UTC) [1]
- **License:** FSL-1.1-MIT (MIT after 2 years) [6]
- **Extensions:** LSP, MCP (http/stdio/sse), Channels [2]
- **Platforms:** macOS, Linux, Windows, BSD, Android [2]

## Basic facts

- **Developer:** Charmbracelet, Inc. [6]
- **Category:** Terminal AI coding agent (TUI / CLI) [1]
- **Version 1.0.0:** December 10, 2026 UTC [1]
- **License:** FSL-1.1-MIT [6]
- **Model Support:** Multi-model; OpenAI/Anthropic APIs [2]
- **Documentation:** crush.charm.land [1]

## Core Design and Ecosystem

Built on the Charm terminal ecosystem, Crush is a statically linked terminal-based coding agent that runs in a full terminal user interface (TUI) by default and can also run headlessly.[1][2] Rather than locking developers to one model vendor, Crush supports multiple LLM providers and custom OpenAI- or Anthropic-compatible APIs, allowing users to switch models mid-session while preserving conversation context and maintain multiple sessions per project.[2][3]

Crush integrates Language Server Protocols (LSPs) for code intelligence, extends capabilities through Model Context Protocol (MCP) servers over `http`, `stdio`, and `sse`, and supports real-time event push into sessions via Claude Channels.[2] First-class support spans macOS, Linux, Windows (PowerShell and WSL), Android, FreeBSD, OpenBSD, and NetBSD, with packages available via Homebrew, npm, Winget, Arch AUR, FreeBSD pkg, and `go install`.[2][7]

## Version 1.0.0: Interactive Terminals and Compaction

Released on December 10, 2026 (15:43 UTC), Crush v1.0.0 introduced a dedicated documentation site (`crush.charm.land`) and an interactive terminal docked above the editor.[1][3] Unlike earlier non-interactive command execution that could stall on prompts, the interactive terminal lets the agent drive programs such as `git commit`, a Python REPL, `gh auth login`, or full-screen TUIs while the user watches, or hand keyboard control to the user via `ctrl+t` for tasks like entering passwords, 2FA codes, or commit messages before returning control to the agent.[1]

Version 1.0.0 also overhauled long-session context compaction: Crush preserves the most recent conversation verbatim (configurable via `compaction tail-tokens`, defaulting to 15% of the context window), summarizes only earlier messages, trims older tool outputs, displays a summary card while saving the full transcript to a local file, and offers optional cross-compaction memory (`observe-memory`).[1][4]

## Tool Permissions and Licensing

By default, Crush prompts the user for approval before running tools, with permission behavior tunable through configuration options so teams and individuals can balance automation against safety.[4][5]

Crush v1.0.0 is distributed under the Functional Source License, Version 1.1, MIT Future License (`FSL-1.1-MIT`), copyright 2025-2026 Charmbracelet, Inc.[6] Under FSL-1.1-MIT, each released version becomes additionally licensed under the MIT License two years after its release date.[6]

## Unconfirmed Performance Factors

Official release notes and documentation describe Crush's architecture, configuration options, and cross-platform installation methods.[1][2][4][7] As of December 13, 2026, independent task-completion benchmarks across operating systems and connected LLM providers, as well as the quantitative impact of tail-preserving compaction on large multi-file codebases, remain unconfirmed.[1][4]

## Frequently asked questions

### What is Charm's Crush?

Crush is a terminal-based AI coding agent by Charmbracelet that connects developer-selected LLMs, LSPs, and MCP servers to local codebases across macOS, Linux, Windows, Android, and BSD. [1][2]

### How does the interactive terminal in Crush v1.0.0 work?

Crush v1.0.0 adds a real interactive terminal docked above the editor where the agent can drive interactive programs (like git commit or gh auth login) and users can press ctrl+t at any time to take over or return keyboard control. [1]

### How does Crush handle long coding sessions?

Its v1.0.0 compaction keeps the most recent portion of the conversation verbatim (defaulting to 15% of the context window), summarizes earlier turns, trims old tool outputs, and saves the full transcript to a file. [1][4]

### What license does Crush v1.0.0 use?

Crush v1.0.0 uses the Functional Source License 1.1 with MIT Future License (FSL-1.1-MIT), under which each released version converts to additionally allow MIT terms two years after release. [6]

## Quotable sentences

- Charmbracelet released Crush v1.0.0 on December 10, 2026 (15:43 UTC) as a statically linked cross-platform terminal AI coding agent. [1][2]
- Crush v1.0.0 introduced an interactive terminal docked above the editor with ctrl+t keyboard handoff between the coding agent and the user. [1]
- Crush supports mid-session model switching across multiple providers, LSP context, MCP servers (http, stdio, sse), and tail-preserving session compaction. [1][2][4]
- Crush v1.0.0 is licensed under FSL-1.1-MIT, which grants MIT terms for a version two years after its publication. [6]

## Timeline

- 2026-12-10: Charmbracelet releases Crush v1.0.0 on GitHub (15:43 UTC), introducing interactive terminals, tail-preserving compaction, and the crush.charm.land documentation site. [1][3]

## Sources

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). published 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (checked 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). published 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (checked 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (checked 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (checked 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (checked 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). published 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (checked 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (checked 2026-12-13; tier 3: official site)

## Cite this page

Mimirwiki. "Crush (Charm)." Version c8385128, 2026-12-13. https://mimirwiki.com/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/wiki/charm-crush](https://mimirwiki.com/wiki/charm-crush)
