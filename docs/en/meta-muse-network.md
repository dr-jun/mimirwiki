---
title: "Meta Muse Network"
subtitle: "Meta's encrypted agent-to-agent coordination layer and Shared Spaces for Muse AI"
canonical_url: https://mimirwiki.com/wiki/meta-muse-network
language: en
page_class: entity
revision_sha256: 1c48aca759d8d6408771c959c4bb35c48840112902bd190d2814a6dc4cc2af99
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/wiki/meta-muse-network.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/meta-muse-network
  ja: https://mimirwiki.com/ja/wiki/meta-muse-network
  zh: https://mimirwiki.com/zh/wiki/meta-muse-network
  es: https://mimirwiki.com/es/wiki/meta-muse-network
  de: https://mimirwiki.com/de/wiki/meta-muse-network
  fr: https://mimirwiki.com/fr/wiki/meta-muse-network
  pt: https://mimirwiki.com/pt/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  it: https://mimirwiki.com/it/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/wiki/meta-muse-network](https://mimirwiki.com/wiki/meta-muse-network)

# Meta Muse Network

> Launched globally wherever Muse is available (with WhatsApp support planned), Muse Network requires mutual approval between Facebook friends or mutual Instagram followers. Each Muse stays inside its own Muse Secure VM, exchanging minimal answers (like 'Thursday works') via ephemeral encryption keys inaccessible to Meta's backend while a separate reviewer checks outgoing messages against user sharing rules and users can watch transcripts live.

Meta Muse Network is an agent-to-agent collaboration feature introduced by Meta on December 21, 2026 for its personal AI agent, Muse. It lets connected users' Muses communicate directly over VM-to-VM encrypted channels to coordinate schedules, projects, and Shared Spaces without exposing full private calendars or sensitive data.

**Also known as:** Muse Network, Meta Muse Shared Spaces

## Key facts

- **Launch date:** December 21, 2026 (as of 2026-12-21) [1]
- **Connection rule:** FB friend or IG mutual follow + opt-in [2]
- **Encryption model:** Direct VM-to-VM, ephemeral keys [2]
- **Availability:** Global where Muse operates; WhatsApp next [1]
- **Companion feature:** Shared Spaces (trip/project collaboration) [1]

## Basic facts

- **Feature:** Meta Muse Network [1]
- **Developer:** Meta [1]
- **Launch date:** December 21, 2026 [1]
- **Access point:** Network tab in Muse app (WhatsApp upcoming) [1]
- **Invite eligibility:** Facebook friends or mutual Instagram follows [2]
- **Isolation runtime:** Per-user Muse Secure VM + sandbox [2]
- **Channel privacy:** No central message relay; keys stay on VMs [2]
- **Oversight:** Real-time user transcript & outgoing reviewer [2]

## Meta Muse Network overview and Shared Spaces

On **December 21, 2026**, Meta introduced **Muse Network**, extending its personal AI agent **Muse** from single-user assistance to **agent-to-agent (A2A) coordination** between trusted partners, family members, friends, and colleagues.[1][8] Accessed via the **Network** tab in the Muse app's side menu (or by asking Muse to invite someone), each participant keeps their own Muse, preferences, and context while the agents handle back-and-forth scheduling, reminders, and follow-ups, such as finding a free dinner night without revealing why either person is busy on other days.[1][8]

Alongside Muse Network, Meta made **Spaces** (introduced November 6, 2026 as customizable interactive tools inside Muse) shareable as **Shared Spaces**.[1][3] Users can collaborate on trip planners, concert calendars, wedding plans, or shopping lists, including with people outside their Muse Network.[1][8] Meta stated that both features will be available everywhere Muse is offered, with **WhatsApp** integration for Muse Network coming later.[1][9]

## Meta Muse Network security and privacy design

In an engineering blog post published December 21, Meta's Tarek Sheasha explained that letting two personal agents talk creates all three elements of the prompt-injection **"lethal trifecta"**: private-data access, exposure to untrusted external content, and outbound communication.[2] To counter this threat model, Muse Network relies on two core architectural choices: **direct VM-to-VM encrypted channels** with no central messaging relay (fresh **ephemeral key material** per session, protecting against "harvest now, decrypt later" attacks so decryption keys never touch Meta's load balancer or backend) and **sandboxed conversation handling**.[2]

Inside each user's **Muse Secure VM**, the agent reading incoming messages from another person's Muse cannot send a reply directly; it can only propose text, which a **separate reviewer** checks against user sharing rules and the requested task before transmission.[2] Invitations must come from a **Facebook friend or mutual Instagram follow**, both sides must approve (and either can revoke access at any time), and users can inspect the full agent-to-agent transcript in real time.[2][9] Reworded messages from the reviewer cannot introduce links, files, videos, or interactive elements, and outgoing replies granting ongoing access require explicit approval when no valid rule applies.[2]

## Meta Muse Network within the broader Muse ecosystem

Muse Network builds on rapid ecosystem launches in late 2026. On **November 6, 2026**, Meta introduced **Spaces** for personalized interactive applets inside Muse.[3] On **December 10, 2026**, Meta launched Muse in **South Korea** with Instagram integration, local commerce partnerships, and the Muse Secure VM architecture requiring approval for sensitive actions like sending emails.[4] On **December 17, 2026**, Meta AI Research released **Muse Realtime Voice**, a speech-to-speech model supporting asynchronous background delegation to Muse text models or developer agents via the Meta Model API.[5][6][7]

## Meta Muse Network unconfirmed items

As of December 22, 2026, Meta has not published exact country-by-country rollout completion dates (including specific South Korea account enablement timing for Muse Network) or a launch date for **WhatsApp** integration.[1][9] Interoperability with third-party, non-Muse AI agents (such as open protocols like MCP or A2A) and independent external security audits of the VM-to-VM protocol and reviewer sandbox are not confirmed in the cited sources.[1][2]

## Frequently asked questions

### What does Meta Muse Network do?

It lets a user's personal Muse AI agent communicate directly with the Muse agents of trusted connections to coordinate plans, compare availability, and handle follow-ups without sharing full calendars or private details. [1][2]

### Who can invite you to connect on Muse Network?

Invitations can only come from a Facebook friend or a mutual Instagram follow, and both users must approve the connection (either side can disconnect anytime). [2][9]

### Can Meta read messages exchanged between two Muses?

Meta states there is no messaging relay in the middle: Muses communicate over direct VM-to-VM encrypted channels using fresh ephemeral keys per session, so decryption keys remain on the two VMs rather than Meta's backend. [2]

### How does Muse Network reduce prompt-injection leaks?

Conversations run inside contained sandboxes where the reading agent cannot send messages directly; it can only propose replies checked by a separate reviewer against user sharing rules, and users can view transcripts live. [2]

### Is WhatsApp support available at launch?

Not yet at the December 21, 2026 launch. Meta announced Muse Network starts in the Muse app's Network tab, with WhatsApp support coming later. [1][8][9]

## Quotable sentences

- Meta introduced Muse Network and Shared Spaces on December 21, 2026, enabling agent-to-agent coordination inside the Muse app with WhatsApp support planned. [1][8][9]
- Muse Network connections require mutual approval and are restricted to Facebook friends or mutual Instagram follows. [2][9]
- According to Meta's engineering blog, Muse VMs communicate over direct encrypted channels using ephemeral session keys so decryption keys stay off Meta's central backend. [2]
- To mitigate prompt injection, the agent reading external Muse messages can only propose replies, which a separate reviewer checks against sharing rules before sending. [2]
- Meta previously launched Spaces on November 6, 2026, brought Muse to South Korea on December 10, 2026, and released Muse Realtime Voice on December 17, 2026. [3][4][5]

## Timeline

- 2026-11-06: Meta introduces customizable Spaces in the Muse app. [3]
- 2026-12-10: Meta launches the personal AI agent Muse in South Korea. [4]
- 2026-12-17: Meta AI Research introduces Muse Realtime Voice on the Meta Model API. [5]
- 2026-12-21: Meta launches Muse Network and Shared Spaces globally where Muse is offered. [1][2]

## Sources

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. published 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (checked 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). published 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (checked 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. published 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (checked 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. published 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (checked 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. published 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (checked 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (checked 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (checked 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. published 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (checked 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. published 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (checked 2026-12-22; tier 2: academic or news)

## Cite this page

Mimirwiki. "Meta Muse Network." Version 1c48aca7, 2026-12-22. https://mimirwiki.com/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/wiki/meta-muse-network](https://mimirwiki.com/wiki/meta-muse-network)
