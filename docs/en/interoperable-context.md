---
title: "Interoperable Context"
subtitle: "Cross-agent context portability concept and December 2026 industry initiative by OpenAI, Notion, Microsoft, and NVIDIA"
canonical_url: https://mimirwiki.com/wiki/interoperable-context
language: en
page_class: concept
revision_sha256: e19f3f3df46e344b89ad2689a2311d8bd26d896737e27b45e9b26cd0e602248a
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/interoperable-context.md
  txt: https://mimirwiki.com/wiki/interoperable-context.txt
  json: https://mimirwiki.com/wiki/interoperable-context.json
  jsonld: https://mimirwiki.com/wiki/interoperable-context.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/interoperable-context
  ja: https://mimirwiki.com/ja/wiki/interoperable-context
  zh: https://mimirwiki.com/zh/wiki/interoperable-context
  es: https://mimirwiki.com/es/wiki/interoperable-context
  de: https://mimirwiki.com/de/wiki/interoperable-context
  fr: https://mimirwiki.com/fr/wiki/interoperable-context
  pt: https://mimirwiki.com/pt/wiki/interoperable-context
  ru: https://mimirwiki.com/ru/wiki/interoperable-context
  it: https://mimirwiki.com/it/wiki/interoperable-context
  hi: https://mimirwiki.com/hi/wiki/interoperable-context
  ar: https://mimirwiki.com/ar/wiki/interoperable-context
---

> Canonical page: [https://mimirwiki.com/wiki/interoperable-context](https://mimirwiki.com/wiki/interoperable-context)

# Interoperable Context

> Interoperable Context is an approach and December 7, 2026 industry initiative by OpenAI, Notion, Microsoft, and NVIDIA aimed at letting users share knowledge bases, instructions, skills, and documents across different AI agents. It builds on existing standards such as MCP, AGENTS.md, Agent Skills, and Agent Plugins while stating that conversation histories, personal memories, and proprietary system details may remain private.

Interoperable Context refers to enabling different artificial intelligence agents and tools to reuse shared knowledge bases, instructions, skills, plugins, and artifacts through common formats and protocols. On December 7, 2026, OpenAI, Notion, Microsoft, and NVIDIA published a joint open letter committing to expand existing standards and develop new shared context standards.

**Also known as:** Interoperable Context Initiative, AI agent context portability

## Key facts

- **Joint letter date:** 2026-12-07 [1]
- **Initial collaborators:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Cited existing standards:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Excluded private boundary:** Conversation logs, memories, proprietary internals [1]

## Basic facts

- **Concept / Initiative:** Interoperable Context [1]
- **Open letter updated:** 2026-12-07 [1]
- **Participating companies:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Portable context examples:** Knowledge bases, instructions, skills, plugins, documents [1]
- **Existing foundations:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Separate agent protocol:** A2A (agent-to-agent communication) [4]
- **Official letter URL:** interoperable-context.org/letter [1]

## Interoperable Context concept and December 2026 joint letter

Interoperable Context describes making user and organizational context available across multiple artificial intelligence agents through common formats and protocols so customers can switch or combine tools without rebuilding workflows.[1] On December 7, 2026, OpenAI, Notion, Microsoft, and NVIDIA published a joint letter at interoperable-context.org pledging to adopt and extend existing context standards, co-develop new standards where needed, and invite other industry participants to join.[1]

The letter argues that as agents become a primary interface for personal and organizational work, teams and individuals should be able to pair different agents with shared context they control rather than recreating instructions, skills, and documents for each new product.[1]

## Interoperable Context portable artifacts and privacy boundaries

The Interoperable Context joint letter lists concrete examples of portable context: a single knowledge base shared across multiple agents, reusable plugins, skills, and workflow instructions maintained in one source, and documents or artifacts created by one agent and consumed by another.[1]

At the same time, the letter explicitly draws a privacy boundary, stating that not all data needs to be interoperable.[1] Users and host platforms may reasonably expect conversation histories, personal memories, personalization, and internal agent states to remain private within a host environment, while model providers may need to protect proprietary model and system information.[1]

## Interoperable Context and existing agent standards

The Interoperable Context letter identifies four existing foundations already supporting cross-agent reuse: Model Context Protocol (MCP), AGENTS.md, Agent Skills, and Agent Plugins.[1] MCP (specification version 2026-07-28) is an open protocol connecting LLM applications to external tools, prompts, and data resources.[5] AGENTS.md provides an open repository-level instruction format for coding agents maintained on GitHub and reported as used by more than 60,000 open-source projects, while Agent Skills packages reusable task instructions and resources across compatible agents.[2][3][6]

By contrast, the Agent2Agent (A2A) protocol is a separate open standard focused on direct communication and task interoperability between opaque agentic applications rather than static shared context files, complementing tool-and-data links provided by MCP.[4]

## Interoperable Context open technical and governance questions

As of December 8, 2026, the Interoperable Context announcement consists of a joint statement of principles rather than a published technical specification.[1] No formal specification document, governance charter, implementation timeline, or binding list of portable data fields across participating platforms has been released.[1]

## Frequently asked questions

### Which companies signed the December 2026 Interoperable Context open letter?

OpenAI, Notion, Microsoft, and NVIDIA are listed as initial collaborators on the December 7, 2026 letter, which invites other companies across the AI ecosystem to join. [1]

### What types of data are intended to be portable under Interoperable Context?

The letter highlights shared knowledge bases, reusable instructions, skills, plugins, and documents or artifacts created by one agent and used by another, while noting that conversation histories, memories, and proprietary system details may remain private. [1]

### How does Interoperable Context relate to MCP, AGENTS.md, Agent Skills, and A2A?

The initiative cites MCP (tool and data integration), AGENTS.md (project coding instructions), Agent Skills (reusable skill packages), and Agent Plugins as existing foundations to extend. A2A is a separate open protocol focused on agent-to-agent communication. [1][2][3][4][5]

### Has a new Interoperable Context technical specification been published yet?

No. As of December 8, 2026, only the joint letter of commitment has been published; concrete new specifications, release dates, and cross-vendor support scopes have not yet been announced. [1]

## Quotable sentences

- On December 7, 2026, OpenAI, Notion, Microsoft, and NVIDIA published the Interoperable Context joint letter committing to expand and co-develop open standards for cross-agent context reuse. [1]
- The Interoperable Context letter cites shared knowledge bases, reusable plugins, skills, instructions, and cross-agent documents as examples of interoperable context. [1]
- The letter states that conversation histories, memories, personalization, internal states, and proprietary model information may remain private rather than interoperable. [1]
- Interoperable Context names MCP, AGENTS.md, Agent Skills, and Agent Plugins as existing foundations, whereas A2A is a separate protocol for agent-to-agent communication. [1][4][5]
- AGENTS.md is maintained as an open format on GitHub and reports adoption across more than 60,000 open-source projects for guiding coding agents. [2][6]

## Timeline

- 2026-07-28: Model Context Protocol publishes specification version 2026-07-28 for connecting LLM applications to external tools and data. [5]
- 2026-08-09: Agent Skills documentation outlines portable instruction and resource packages for AI agents. [3]
- 2026-12-07: OpenAI, Notion, Microsoft, and NVIDIA publish the Interoperable Context joint letter inviting broader industry participation. [1]

## Sources

1. Interoperable Context: Promoting greater choice across the AI ecosystem. Interoperable Context Collaborators. published 2026-12-07. https://interoperable-context.org/letter (checked 2026-12-08; tier 3: official site)
2. AGENTS.md. AGENTS.md Project. published 2026-12-08. https://agents.md/ (checked 2026-12-08; tier 3: official site)
3. Agent Skills Overview. Agent Skills. published 2026-08-09. https://agentskills.io/home (checked 2026-12-08; tier 3: official site)
4. A2A Protocol Documentation. Agent2Agent (A2A) Protocol. published 2026-12-08. https://a2a-protocol.org/latest/ (checked 2026-12-08; tier 3: official site)
5. Model Context Protocol Specification (Version 2026-07-28). Model Context Protocol. published 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (checked 2026-12-08; tier 3: official site)
6. agentsmd/agents.md: AGENTS.md open format repository. AGENTS.md (GitHub). published 2026-12-08. https://github.com/agentsmd/agents.md (checked 2026-12-08; tier 3: official site)

## Cite this page

Mimirwiki. "Interoperable Context." Version e19f3f3d, 2026-12-08. https://mimirwiki.com/wiki/interoperable-context
---

Canonical page: [https://mimirwiki.com/wiki/interoperable-context](https://mimirwiki.com/wiki/interoperable-context)
