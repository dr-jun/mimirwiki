---
title: "Amazon Shopping MCP"
subtitle: "Agent-to-agent commerce protocol linking Instinct discovery to Alexa for Shopping checkout"
canonical_url: https://mimirwiki.com/wiki/amazon-shopping-mcp
language: en
page_class: entity
revision_sha256: 6c0867232ca226bfda5ff63cfee8906861ef41a210a1f0d7c8e4e803f89d8f91
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/wiki/amazon-shopping-mcp.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/wiki/amazon-shopping-mcp](https://mimirwiki.com/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> Available to all U.S. Instinct users over iMessage and RCS with no Amazon account linking required, the integration combines Instinct's personal context with Amazon's catalog of hundreds of millions of products. However, Instinct cannot complete purchases: users follow a handoff link to Alexa for Shopping on Amazon's website or app to research details and check out. TechCrunch noted the move contrasts with Amazon blocking Meta's Muse agent in September 2026.

Amazon's Shopping Model Context Protocol (MCP) is an agent-to-agent commerce integration introduced on December 21, 2026, that lets an external AI assistant (starting with Instinct) pull tailored product recommendations from Alexa for Shopping while keeping account sign-in and checkout inside Amazon.

**Also known as:** Amazon Shopping Model Context Protocol, Amazon Instinct partnership, Alexa for Shopping MCP

## Key facts

- **Launch date:** December 21, 2026 (U.S. only) [1]
- **First partner:** Instinct (iMessage & RCS) [1]
- **Protocol basis:** Shopping MCP (Model Context Protocol) [1]
- **Account required:** No for discovery; yes for checkout [1]
- **Checkout handler:** Alexa for Shopping (Amazon app/web) [2]

## Basic facts

- **Integration name:** Amazon Shopping MCP [1]
- **Operator:** Amazon (AI Commerce) [1]
- **First external agent:** Instinct (founder: Noah Shinn) [1]
- **Launch date:** December 21, 2026 [1]
- **Channels:** iMessage and RCS (U.S. users) [1]
- **Catalog scope:** Hundreds of millions of products [1]
- **Handoff target:** Alexa for Shopping (app / web) [2]
- **Base standard:** Model Context Protocol (MCP) [6]

## Amazon Shopping MCP overview and Instinct launch

On **December 21, 2026**, **Amazon** announced a partnership with personal AI assistant **Instinct** (founded by **Noah Shinn**), marking its first disclosed agreement connecting an external AI agent to Amazon's store via **Amazon's Shopping Model Context Protocol (MCP)**.[1][2][3] **MCP** is an open standard (maintained under `modelcontextprotocol` with specification revisions such as `2025-11-25`) designed to connect AI models with external tools and data sources.[6][7][8]

Ed Banti, Amazon's vice president of AI Commerce, said the integration lets **U.S. Instinct users** on **iMessage and RCS** draw tailored recommendations from **Alexa for Shopping** across Amazon's catalog of hundreds of millions of items.[1][5]

## Amazon Shopping MCP workflow and handoff model

The integration splits **product discovery** from **checkout**:[1][2]

| Stage | Platform | Account needed? |
| --- | --- | --- |
| Discovery & filtering | Instinct (iMessage / RCS) | No setup or Amazon login |
| Deep research & cart | Alexa for Shopping (Amazon app / web) | Optional until purchase |
| Final checkout | Amazon app / web | Yes (Amazon account login) |

Using examples such as marathon running shoes or apple pie ingredients matched by ZIP code, Amazon explained that Instinct remembers stated preferences across conversations, refines options, and passes users a **handoff link** to continue with **Alexa for Shopping** on Amazon's own website or app to review complementary items, pricing, and complete checkout securely.[1][3]

## Amazon Shopping MCP strategic context

TechCrunch and The Next Web characterized the Instinct model as a lead-generation approach allowing Amazon to participate in agentic commerce **on its own terms** without ceding checkout control or transaction fees.[2][3] TechCrunch noted that Amazon **blocked Meta's Muse** shopping agent from its e-commerce platform in **September 2026**, after Meta indicated Muse could take a percentage of transactions enabled by the agent.[2][3]

Commercial terms between Amazon and Instinct were **not disclosed**.[2]

## Amazon Shopping MCP unconfirmed items

As of December 22, 2026, **financial or revenue-sharing terms** of the Instinct deal, **technical API/schema specifications** for Amazon's proprietary Shopping MCP endpoint, **international rollout dates** beyond the U.S., and **timelines for onboarding other external AI agents** remain undisclosed in reviewed sources.[1][2]

## Frequently asked questions

### What is Amazon Shopping MCP?

It is Amazon's agent-to-agent commerce integration built on the Model Context Protocol (MCP) concept, enabling external AI assistants like Instinct to request tailored Amazon product recommendations from Alexa for Shopping. [1][3]

### Can users buy products directly inside Instinct?

No. Instinct handles discovery and recommendations, then provides a link to continue with Alexa for Shopping on the Amazon app or website to finish checkout. [1][2]

### Do Instinct users need to link an Amazon account?

No account or setup is needed to discover Amazon recommendations inside Instinct over iMessage or RCS, though logging into an Amazon account is required to complete checkout. [1][2]

### How does this differ from Amazon's stance on Meta's Muse?

TechCrunch reported Amazon blocked Meta's Muse in September 2026 amid concerns over agents taking a cut of transactions, whereas Instinct hands shoppers back to Amazon's app or site for checkout. [2][3]

### Where is the Amazon and Instinct integration available?

At launch on December 21, 2026, it is available to all U.S. Instinct users on iMessage and RCS. [1][5]

## Quotable sentences

- On December 21, 2026, Amazon partnered with Instinct via Amazon's Shopping Model Context Protocol (MCP) for agent-to-agent shopping recommendations. [1][3]
- The feature is available to all U.S. Instinct users over iMessage and RCS with no Amazon account linking required for product discovery. [1][5]
- Instinct cannot complete purchases; users click a handoff link to Alexa for Shopping on Amazon's app or website to check out. [1][2]
- Commercial terms of the Amazon-Instinct partnership were not disclosed. [2]
- Amazon previously blocked Meta's Muse shopping agent from its e-commerce platform in September 2026. [2][3]

## Timeline

- 2026-09: Amazon blocks Meta's Muse shopping agent from its e-commerce platform. [2]
- 2026-12-21: Amazon and Instinct launch U.S. iMessage/RCS shopping recommendations powered by Shopping MCP and Alexa for Shopping. [1][2]

## Sources

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. published 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (checked 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. published 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (checked 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). published 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (checked 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (checked 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). published 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (checked 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (checked 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (checked 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (checked 2026-12-22; tier 3: official site)

## Cite this page

Mimirwiki. "Amazon Shopping MCP." Version 6c086723, 2026-12-22. https://mimirwiki.com/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/wiki/amazon-shopping-mcp](https://mimirwiki.com/wiki/amazon-shopping-mcp)
