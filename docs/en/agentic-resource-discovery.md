---
title: "Agentic Resource Discovery (ARD)"
subtitle: "Open federated discovery specification enabling AI clients to locate external tools, skills, MCP servers, and agents before invocation"
canonical_url: https://mimirwiki.com/wiki/agentic-resource-discovery
language: en
page_class: concept
revision_sha256: 2252212dfbb6fa9381871304308dae0489698804d3ef11b14f555d7cc3e5a2b7
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/wiki/agentic-resource-discovery.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/wiki/agentic-resource-discovery](https://mimirwiki.com/wiki/agentic-resource-discovery)

# Agentic Resource Discovery (ARD)

> Published as Proposal v0.91 on August 26, 2026 (authored by contributors from Google and Hugging Face alongside R.V. Guha), ARD pairs with AI Catalog (/.well-known/ai-catalog.json) via /.well-known/ard.json manifests and POST /search queries. On December 14, 2026, Google Developers Blog highlighted ecosystem alignment across SAP Agent Gateway, AWS, Microsoft and GitHub, Cisco, Snowflake, Hugging Face, and Google, plus joint cryptographic-trust research with MIT Media Lab and Cisco Outshift.

Agentic Resource Discovery (ARD) is an open discovery specification that allows AI clients to query federated discovery services for external capabilities such as agents, MCP servers, skills, plugins, and APIs before invoking them. ARD sits strictly before execution and builds on machine-readable AI Catalog inventories.

**Also known as:** ARD, Agent Resource Discovery

## Key facts

- **Spec Version:** v0.91 Proposal (August 26, 2026) (as of 2026-12-15) [3]
- **Well-Known Manifests:** /.well-known/ard.json and /.well-known/ai-catalog.json [1]
- **Indexed Resource Types:** Agent Plugins, Skills, MCP servers, A2A agents [1]
- **IETF Draft Status:** Individual Internet-Draft (Oct 30, 2026; not RFC) (as of 2026-12-15) [6]
- **Ecosystem Alignment:** SAP, AWS, Microsoft/GitHub, Cisco, Snowflake, HF, Google (as of 2026-12-15) [1]

## Basic facts

- **Specification Name:** Agentic Resource Discovery (ARD) [2]
- **Abbreviation:** ARD [2]
- **Proposal Version:** v0.91 (dated August 26, 2026) [3]
- **v0.91 Authors:** Junjie Bu (Google), R.V. Guha, Shaun Smith (HF) [3]
- **Companion Layer:** AI Catalog (ai-catalog.io) [4]
- **Description Format:** JSON-LD nodes and namespaces [3]
- **IETF Submission:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **Scope Boundary:** Pre-invocation discovery only (not a runtime) [2]

## Agentic Resource Discovery purpose and relationship with AI Catalog

Agentic Resource Discovery (ARD) defines how AI clients ask discovery services ('finders') what external capabilities exist for a given task before executing anything.[2][3] ARD is explicitly not an execution runtime and does not replace protocols such as MCP, A2A, or Agent Skills; once a client locates a matching entry, it invokes that resource using the resource's own native protocol and access controls.[1][2]

ARD operates on top of the companion AI Catalog specification: publishers expose machine-readable resource inventories at `/.well-known/ai-catalog.json`, while ARD defines search-ready manifests (`/.well-known/ard.json`), runtime `POST /search` queries, and federated referrals across multiple independent finders using JSON-LD descriptions.[1][3][4][5]

## Agentic Resource Discovery indexed resource types

According to Google Developers Blog's December 14, 2026 overview, AI Catalogs and ARD finders currently index four primary resource categories so clients can progressively load only the tools or agents needed for a workflow.[1]

| Resource Type | Packaging / Descriptor | How ARD Resolves It | Source |
| --- | --- | --- | --- |
| Agent Plugins | `plugin.json` manifest with optional `skills/` and `mcp.json` | Indexed for bundle discovery before loading | [1] |
| Agent Skills | `SKILL.md` instructions and multi-file bundles | Ranked via `representativeQueries` for progressive disclosure | [1] |
| MCP Clients and Servers | MCP Server Cards | `POST /search` resolves remote transport endpoints and protocol versions | [1] |
| A2A Agents | Agent Card, `urn:air:<publisher>:...`, signed trust manifest | Binds peer agent capabilities to a verifiable publisher identity | [1] |

## Agentic Resource Discovery ecosystem alignment and IETF draft status

On December 14, 2026, Google Developers Blog reported ecosystem alignment around open agent discovery involving SAP (which integrated AI Catalog and ARD into the generally available SAP Agent Gateway), AWS, Microsoft and GitHub, Cisco, Snowflake, Hugging Face, and Google, alongside reference implementations listed by the ARD working group.[1][7] The post also highlighted joint research from MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY), and Google on connecting enterprise catalogs and independent builders with cryptographic trust.[1]

In parallel, an individual IETF Internet-Draft, `draft-jimenez-dawn-ard-initial-contact-00` (authored by Jaime Jimenez, Junjie Bu, and Jari Arkko, last updated October 30, 2026), documents initial-contact mechanics for ARD.[6] The IETF Datatracker notes that it is an individual submission with no defined RFC stream, no IETF endorsement, and no formal standing in the IETF standards process.[6]

## Agentic Resource Discovery standardization and adoption limits

As of December 15, 2026, ARD v0.91 remains a specification proposal and the companion IETF document is an individual Internet-Draft rather than an adopted working-group standard or finalized RFC.[3][6]

Actual cross-vendor interoperability, production adoption rates across AWS, Microsoft/GitHub, Cisco, Snowflake, and other named platforms, and the exact feature scope supported by each vendor implementation require independent vendor-by-vendor verification.[1][7]

## Frequently asked questions

### Does Agentic Resource Discovery (ARD) replace MCP or A2A?

No. ARD sits strictly before invocation to help AI clients find external resources. Once discovered, MCP servers, A2A agents, skills, or APIs are invoked through their own native protocols and access controls. [1][2]

### How do ARD and AI Catalog work together?

AI Catalog defines how publishers list resources at /.well-known/ai-catalog.json, while ARD builds on top of it with /.well-known/ard.json manifests, POST /search runtime queries, and federated referrals across finders. [1][4][5]

### Is ARD an official IETF RFC standard?

No. As of December 15, 2026, draft-jimenez-dawn-ard-initial-contact-00 (updated October 30, 2026) is an individual Internet-Draft with no RFC stream or formal IETF endorsement, and the ARD spec v0.91 is a proposal. [3][6]

### Which platforms were cited as aligning around ARD in December 2026?

Google Developers Blog on December 14, 2026 cited SAP Agent Gateway (general availability), AWS, Microsoft and GitHub, Cisco, Snowflake, Hugging Face, and Google, plus joint research with MIT Media Lab and Cisco Outshift. [1]

## Quotable sentences

- Agentic Resource Discovery (ARD) is an open pre-invocation discovery specification (Proposal v0.91, August 26, 2026) using JSON-LD to help AI clients locate external tools, skills, MCP servers, and agents. [2][3]
- ARD builds on AI Catalog (/.well-known/ai-catalog.json) by defining /.well-known/ard.json manifests, POST /search queries, and federated referrals across independent finders. [1][4][5]
- On December 14, 2026, Google Developers Blog reported alignment around open agent discovery involving SAP Agent Gateway (GA), AWS, Microsoft and GitHub, Cisco, Snowflake, Hugging Face, and Google. [1]
- Joint research by MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY), and Google explores connecting enterprise catalogs and independent builders with cryptographic trust. [1]
- IETF draft-jimenez-dawn-ard-initial-contact-00 (updated October 30, 2026) is an individual Internet-Draft with no formal IETF endorsement or RFC status. [6]

## Timeline

- 2026-08-26: ARD Specification Proposal v0.91 is published, restating the federated discovery description layer in JSON-LD and namespaces. [3]
- 2026-10-30: Individual IETF Internet-Draft draft-jimenez-dawn-ard-initial-contact-00 on ARD initial contact is updated on the IETF Datatracker. [6]
- 2026-12-14: Google Developers Blog details ARD and AI Catalog integration in SAP Agent Gateway, broader platform alignment, and joint trust research with MIT Media Lab and Cisco Outshift. [1]

## Sources

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. published 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (checked 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (checked 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. published 2026-08-26. https://agenticresourcediscovery.org/spec/ (checked 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (checked 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (checked 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. published 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (checked 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (checked 2026-12-15; tier 3: official site)

## Cite this page

Mimirwiki. "Agentic Resource Discovery (ARD)." Version 2252212d, 2026-12-15. https://mimirwiki.com/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/wiki/agentic-resource-discovery](https://mimirwiki.com/wiki/agentic-resource-discovery)
