---
title: "Gemini agent"
subtitle: "Google's enterprise AI agent for multi-step cross-app work and specialized coworker agents"
canonical_url: https://mimirwiki.com/wiki/gemini-agent
language: en
page_class: entity
revision_sha256: 25606ed64db13952fec3a9369d5a98aef1723aae5b91e1eee6bf882ad7097000
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/gemini-agent.md
  txt: https://mimirwiki.com/wiki/gemini-agent.txt
  json: https://mimirwiki.com/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/wiki/gemini-agent.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gemini-agent
  ja: https://mimirwiki.com/ja/wiki/gemini-agent
  zh: https://mimirwiki.com/zh/wiki/gemini-agent
  es: https://mimirwiki.com/es/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  fr: https://mimirwiki.com/fr/wiki/gemini-agent
  pt: https://mimirwiki.com/pt/wiki/gemini-agent
  ru: https://mimirwiki.com/ru/wiki/gemini-agent
  it: https://mimirwiki.com/it/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/wiki/gemini-agent](https://mimirwiki.com/wiki/gemini-agent)

# Gemini agent

> The Gemini agent is Google's workplace AI agent that executes multi-step tasks across Google Workspace and connected enterprise tools using persistent cloud execution and shared memory. Announced in October 2026 and expanded globally on December 9, 2026, it is optimized for Gemini 4 Neon, supports specialized personal and team minis, and allows administrator opt-in to Anthropic Claude and preview OpenAI models.

The Gemini agent is an enterprise artificial intelligence agent developed by Google that connects business data and tools to execute multi-step workflows across Google Workspace and third-party applications. Introduced on October 8, 2026, it expanded globally on December 9, 2026, with specialized agents called minis and a unified admin console.

**Also known as:** Gemini agent for business, Gemini Minis

## Key facts

- **Developer:** Google (Google Cloud and Workspace) [1]
- **Initial announcement:** 2026-10-08 (Gemini at Work) [4]
- **Global expansion:** 2026-12-09 (phased rollout) (as of 2026-12-09) [1]
- **Primary model:** Optimized for Gemini 4 Neon (as of 2026-12-09) [3]
- **Admin console:** gemini.admin.google.com (as of 2026-12-09) [2]

## Basic facts

- **Developer:** Google [1]
- **Initial announcement:** 2026-10-08 [4]
- **Global rollout start:** 2026-12-09 (as of 2026-12-09) [1]
- **Specialized agents:** Personal minis and team minis (preview) (as of 2026-12-09) [2]
- **Supported models:** Gemini 4 family; opt-in Claude 5.5; OpenAI preview (as of 2026-12-09) [3]
- **Integration standard:** Native connectors and Model Context Protocol (MCP) [3]
- **Execution runtime:** Agent Compute Engine microVMs (isolated sandboxes) [6]
- **Identity directories:** Google Cloud Identity, Microsoft Entra ID, Okta (as of 2026-12-09) [3]
- **Admin console:** gemini.admin.google.com (as of 2026-12-09) [2]

## Gemini agent overview and rollout history

The Gemini agent is a workplace AI agent introduced by Google Cloud CEO Thomas Kurian at Gemini at Work on October 8, 2026, to execute multi-step knowledge work, data analysis, media generation, and coding from high-level objectives.[4] Unlike single-turn chat tools, the Gemini agent runs persistently in the cloud across web, mobile (iOS and Android), CLI, and integrated applications, maintaining session, semantic, procedural, and episodic memory across devices.[3][4]

On December 9, 2026, Google and Alphabet CEO Sundar Pichai, Google Cloud, and Google Workspace announced a phased global expansion of the Gemini agent alongside specialized agents called minis and a unified admin console.[1][2][3] Independent reporting by The Verge confirmed the phased rollout of Workspace integrations, multi-model options, and team minis in preview.[7] Starting December 9, 2026, rollout began for new self-service Google Workspace Business Standard and Business Plus customers (both inside Workspace apps and as the standalone web and mobile experience) and Business Starter customers (standalone web and mobile only).[2] Existing eligible Business and Enterprise customers phase in over subsequent weeks, with Enterprise Starter, Google Workspace for Education, and personal Google One accounts excluded from the initial rollout; exact per-organization access dates and final regional availability remain undisclosed.[2]

## Gemini agent integration in Google Workspace and minis

The Gemini agent operates directly inside Google Workspace applications including Gmail, Google Chat, Docs, Sheets, Slides, Drive, and Calendar.[2][3] In Gmail's AI Inbox, users can delegate multi-step tasks with one click, such as pulling timelines from Drive to draft replies or consolidating vendor threads into Sheets trackers, while human-in-the-loop confirmation gates pause before external messages or calendar invites are sent.[2]

To separate private user context from shared team workflows, Google introduced a dual-agent model with specialized agents called minis.[2][3] Personal minis act as private extensions of an individual user's Gemini agent under that user's existing permissions and cannot send external communications without explicit approval.[2][3] Team minis act as coworker agents assigned a dedicated Workspace account, email address (`name@agents.yourcompany.com`), Drive storage, Calendar, and cloud computer; they start with zero access to private data and see only folders, threads, or Chat spaces explicitly shared with them.[2][3] In Google Chat and Google Docs, colleagues can `@mention` a team mini to triage issues or propose tracked edits in version history under its own verified identity.[2] Preview rollout started with team minis, with personal minis and multi-user collaboration for team minis across Chat, Docs, and email scheduled in subsequent waves.[2]

## Gemini agent model choice and enterprise data grounding

The Gemini agent is optimized for Gemini 4 Neon and routes dynamically across Gemini 4 Argon and Gemini 4 Hydrogen depending on task complexity and latency needs.[3] Google also supports third-party foundation models inside the same security perimeter through administrator opt-in: as of December 9, 2026, administrators can enable Anthropic's [Claude](https://mimirwiki.com/wiki/claude) Opus 5.5 and Claude Sonnet 5.5 on Google Cloud, with OpenAI models scheduled to roll out in preview the following week.[1][3][7]

For enterprise data access without copying tables, the Gemini agent connects to Google's Agentic Data Cloud, including Knowledge Catalog (enabled by default in preview for semantic business definitions and access enforcement) and Borderless Lakehouse for in-place querying across BigQuery, operational databases, AWS, Azure, Databricks, and Snowflake.[3] Google reported in its own benchmarks that grounding agents in Knowledge Catalog produced nearly 4x higher accuracy, up to 33% lower latency, and up to 75% fewer tokens.[1][3] Through native connectors and the open [Model Context Protocol](https://mimirwiki.com/wiki/model-context-protocol) (MCP), the Gemini agent integrates with more than 20 validated launch partners including Salesforce (including Slack and Tableau), Jira, Microsoft 365, ServiceNow, GitHub, and Workday.[2][3]

## Gemini agent compute infrastructure and enterprise governance

The Gemini agent executes tasks inside ephemeral, hardware-isolated microVM sandboxes powered by Agent Compute Engine, unveiled by Google Cloud on October 22, 2026.[3][6] Running with Google's Titanium offload infrastructure processing unit (IPU), each microVM uses copy-on-write memory sharing, fast checkpoint and restore for idle pauses, dedicated Hyperdisk persistence, and cryptographically verified SPIFFE-based Agent Identity with service credentials injected outside the sandbox.[6]

For organization-wide oversight, Google launched a unified admin console (`gemini.admin.google.com`) on December 9, 2026, allowing IT and security teams to manage agents, designated human owners, connectors, skills, model availability, compliance rules, and real-time spend caps.[2][3][5] Outbound tool traffic routes through Agent Gateway with Model Armor screening for prompt injection and data leakage, while every tool call is logged to immutable audit trails.[3][6] Google states that Workspace and enterprise prompts, data, and context are not used to train foundational Gemini models without explicit permission, and creation of team minis is disabled by default for enterprise organizations until enabled by administrators.[2][3]

## Frequently asked questions

### What is the Gemini agent?

The Gemini agent is Google's enterprise AI agent that connects to Google Workspace, enterprise databases, and third-party tools to complete multi-step work in the cloud. It was announced on October 8, 2026, and began a phased global expansion on December 9, 2026. [1][3][4]

### How do personal minis differ from team minis?

Personal minis run under an individual user's Workspace identity and permissions for private tasks and require user approval for external communications. Team minis receive their own verified Workspace account and email address (`name@agents.yourcompany.com`), start with zero access to private data, and access only files and spaces explicitly shared with them. [2][3]

### Can the Gemini agent use models from Anthropic or OpenAI?

Yes. While optimized for Gemini 4 Neon with dynamic routing across Gemini 4 models, administrators can opt in to Anthropic Claude Opus 5.5 and Claude Sonnet 5.5 as of December 9, 2026, with OpenAI models entering preview the following week. [1][3][7]

### Which Google Workspace plans receive the initial December 2026 rollout?

Starting December 9, 2026, the rollout began for new self-service Business Standard and Business Plus customers (in-app and standalone) and Business Starter customers (standalone web and mobile only). Existing eligible Business and Enterprise plans phase in over following weeks, while Enterprise Starter, Education, and personal Google One accounts are excluded initially. [2]

### How does Google secure and govern the Gemini agent?

Tasks execute in ephemeral hardware-isolated Agent Compute Engine microVMs with cryptographic Agent Identity, Agent Gateway firewall inspection, Model Armor prompt-injection defenses, and centralized controls at gemini.admin.google.com. Google states enterprise Workspace data is not used to train foundation models without permission. [2][3][6]

## Quotable sentences

- Google Cloud first introduced the Gemini agent as a universal workplace AI agent on October 8, 2026, at Gemini at Work. [4]
- On December 9, 2026, Google began a phased global expansion of the Gemini agent inside Google Workspace alongside specialized agents called minis and the gemini.admin.google.com admin console. [1][2][3]
- Team minis receive a dedicated Workspace account and email address (`name@agents.yourcompany.com`) with zero default access to private user data. [2][3]
- As of December 9, 2026, Gemini agent administrators can opt in to Anthropic Claude Opus 5.5 and Claude Sonnet 5.5 on Google Cloud, with OpenAI models scheduled for preview the following week. [1][3][7]
- Initial December 9, 2026 availability covers new self-service Workspace Business Standard, Business Plus, and Business Starter (standalone only) customers, excluding Enterprise Starter, Education, and personal Google One accounts. [2]
- The Gemini agent runs tasks in ephemeral hardware-isolated microVMs backed by Google Cloud's Agent Compute Engine, Agent Gateway, and Model Armor. [3][6]

## Timeline

- 2026-10-08: Google Cloud CEO Thomas Kurian introduces the Gemini agent for work at Gemini at Work 2026. [4]
- 2026-10-15: Google Cloud details startup workflows, MCP connectivity, and real-time Cloud Billing spend caps for the Gemini agent. [5]
- 2026-10-22: Google Cloud unveils Agent Compute Engine microVMs and expanded Agent Gateway governance powering the Gemini agent. [6]
- 2026-12-09: Google announces global phased expansion of the Gemini agent in Google Workspace, preview rollout of team minis, multi-model opt-in, and the unified admin console. [1][2][3][7]

## Sources

1. Gemini agent for business expands globally. Google. published 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (checked 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. published 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (checked 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. published 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (checked 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. published 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (checked 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. published 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (checked 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. published 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (checked 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. published 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (checked 2026-12-10; tier 2: academic or news)

## Cite this page

Mimirwiki. "Gemini agent." Version 25606ed6, 2026-12-10. https://mimirwiki.com/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/wiki/gemini-agent](https://mimirwiki.com/wiki/gemini-agent)
