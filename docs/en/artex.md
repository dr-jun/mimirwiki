---
title: "ARTEX"
subtitle: "Open-source Go multi-agent AI penetration testing framework weaponized for automated intrusions"
canonical_url: https://mimirwiki.com/wiki/artex
language: en
page_class: entity
revision_sha256: c373d17522603b94e61196420f9fb847547e72ec8f040bbf05df15c4b38236cc
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/artex.md
  txt: https://mimirwiki.com/wiki/artex.txt
  json: https://mimirwiki.com/wiki/artex.json
  jsonld: https://mimirwiki.com/wiki/artex.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/artex
  ja: https://mimirwiki.com/ja/wiki/artex
  zh: https://mimirwiki.com/zh/wiki/artex
  es: https://mimirwiki.com/es/wiki/artex
  de: https://mimirwiki.com/de/wiki/artex
  fr: https://mimirwiki.com/fr/wiki/artex
  pt: https://mimirwiki.com/pt/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  it: https://mimirwiki.com/it/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/wiki/artex](https://mimirwiki.com/wiki/artex)

# ARTEX

> Released on GitHub by developer 'Autumn-27' in July 2026 for authorized security testing and removed in October 2026, ARTEX persists through forks, archives, and commercial derivatives (ARTEX PRO). FBI IC3 alerts (November 13 and December 5, 2026) warned that actors chain reconnaissance through privileged access in under three hours and spotted over 1,600 exposed consoles, while CrowdStrike reported a 91-fold jump in AI-assisted intrusions from July to November 2026.

ARTEX is an autonomous, multi-agent penetration testing framework written in Go that connects large language models (LLMs) to translate natural-language goals into multi-phase cyber operations. Published on GitHub in July 2026 and removed in October 2026, it has been widely weaponized via forks and a commercial variant (ARTEX PRO).

**Also known as:** ARTEX PRO, 아르텍스

## Key facts

- **Language / architecture:** Go; LLM-driven multi-agent platform [1]
- **GitHub history:** Posted July 2026 ('Autumn-27'); removed Oct 2026 [1]
- **Attack speed cited (FBI):** Under 3 hours to privileged access [1]
- **Exposed consoles (early Nov):** Over 1,600 publicly exposed instances [1]
- **AI intrusion surge:** 91-fold increase, July to Nov 2026 (CrowdStrike) [4]

## Basic facts

- **Name:** ARTEX [1]
- **Type:** Autonomous multi-agent pentest framework [1]
- **Language:** Go [1]
- **Original author alias:** Autumn-27 (GitHub, July 2026) [1]
- **Original repo removed:** October 2026 (forks & ARTEX PRO persist) [1]
- **Peak GitHub stars:** Estimated 1,500 to 2,000 (in 10 weeks) [1]
- **FBI alerts:** FLASH-20261113-001; I-120526-PSA [2]
- **Indicator bundle:** I-120326-PSA_stix_bundle.json [3]

## ARTEX origins, architecture, and removal

According to **FBI FLASH-20261113-001** (November 13, 2026), **ARTEX** is an open-source, **Go-based** multi-agent penetration testing platform driven by large language models (LLMs) that converts high-level tactical goals into multi-step network reconnaissance, exploitation, and data exfiltration at machine speed.[1] Published on GitHub in **July 2026** by developer **"Autumn-27"** for authorized testing within defined scopes, it reached an estimated **1,500 to 2,000 stars** within 10 weeks before being removed in **October 2026**.[1]

Despite removal of the original repository, the FBI states ARTEX continues circulating via community forks, localized variants, archived copies, and a commercial edition (**ARTEX PRO**).[1]

## Weaponization and CrowdStrike AI intrusion metrics

Since at least **August 2026**, malicious actors have used ARTEX across financial services, government, technology, defense, semiconductor, energy, healthcare, manufacturing, telecommunications, and legal sectors, distinct from traditional ransomware crews like [Akira](https://mimirwiki.com/wiki/akira-ransomware).[1][4] The FBI and CrowdStrike reported:

| Metric / Indicator | Reported figure | Source |
| --- | --- | --- |
| Initial targeting to privileged access | **Under 3 hours** in some intrusions | FBI FLASH-20261113-001 [1] |
| Publicly exposed ARTEX consoles | **Over 1,600 instances** (early Nov 2026) | FBI FLASH-20261113-001 [1] |
| AI-assisted intrusion growth | **91-fold** (July to Nov 2026) | CrowdStrike (Dec 9, 2026) [4] |
| Follow-up advisory & IOCs | PSA `I-120526-PSA` + STIX JSON bundle | FBI IC3 (Dec 2026) [2][3] |

CrowdStrike separately warned on December 9, 2026, about espionage adversaries including **VAPOR PANDA** conducting ongoing global ARTEX campaigns as well as financially motivated cybercriminals.[4]

## FBI IC3 advisories and defensive indicators

Following **FLASH-20261113-001** (November 13, 2026), FBI IC3 issued **I-120526-PSA** on **December 5, 2026**, updating tactics, techniques, and procedures (TTPs) and indicators of compromise (IOCs) for automated intrusions using ARTEX and other agentic frameworks.[1][2][6] Defenders can ingest the accompanying machine-readable STIX JSON bundle (`I-120326-PSA_stix_bundle.json`), while CrowdStrike's December 18, 2026 post details using Falcon Guardian and MCP-based workflows to investigate AI-driven threats.[3][5]

## ARTEX unconfirmed items

As of December 21, 2026, the total number of private forks and commercial deployments worldwide, complete attribution across every observed actor, and aggregate financial damages across targeted organizations remain unconfirmed in the cited government and security-vendor reports.[1][2][4]

## Frequently asked questions

### What is ARTEX?

ARTEX is a Go-based, LLM-driven multi-agent penetration testing framework originally released on GitHub in July 2026 for authorized testing and later weaponized to automate cyber intrusions from reconnaissance through data exfiltration. [1]

### Why is ARTEX still active after its GitHub repo was deleted?

Although developer 'Autumn-27' removed the original repository in October 2026, the FBI reports it persists through community forks, archived copies, localized variations, and a commercial version called ARTEX PRO. [1]

### How fast and widespread are ARTEX-related intrusions?

FBI FLASH-20261113-001 reports some intrusions went from targeting to privileged access in under three hours and identified over 1,600 publicly exposed consoles in early November 2026. CrowdStrike reported a 91-fold increase in AI-assisted intrusions from July to November 2026. [1][4]

### Where can defenders find official indicators of compromise?

FBI IC3 published indicators and guidance in FLASH-20261113-001 (November 13, 2026), PSA I-120526-PSA (December 5, 2026), and the STIX bundle I-120326-PSA_stix_bundle.json. [1][2][3]

## Quotable sentences

- ARTEX is an LLM-driven autonomous multi-agent penetration testing platform written in Go. [1]
- Published in July 2026 by 'Autumn-27' (reaching ~1,500 to 2,000 stars), its original repo was removed in October 2026, though forks and ARTEX PRO persist. [1]
- FBI FLASH-20261113-001 noted some intrusions reached privileged access in under three hours and spotted over 1,600 exposed consoles in early November 2026. [1]
- On December 5, 2026, FBI IC3 released follow-up advisory I-120526-PSA alongside a STIX JSON indicator bundle. [2][3]
- CrowdStrike reported on December 9, 2026, that AI-assisted intrusions increased 91-fold from July to November 2026 and noted VAPOR PANDA ARTEX campaigns. [4]
- Total private fork counts, complete attribution, and victim financial losses remain unconfirmed as of December 21, 2026. [1][4]

## Timeline

- 2026-07: Developer 'Autumn-27' publishes ARTEX on GitHub. [1]
- 2026-08: Malicious cyber actors begin using ARTEX across global sectors. [1][4]
- 2026-10: Original ARTEX GitHub repository is removed, while forks and ARTEX PRO persist. [1]
- 2026-11-13: FBI releases FLASH-20261113-001 warning of ARTEX intrusions and 1,600+ exposed consoles. [1]
- 2026-12-05: FBI IC3 issues follow-up advisory I-120526-PSA with updated TTPs and IOCs. [2][3]
- 2026-12-09: CrowdStrike reports a 91-fold surge in AI-assisted intrusions from July to November 2026. [4]

## Sources

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). published 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (checked 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). published 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (checked 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (checked 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. published 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (checked 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. published 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (checked 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (checked 2026-12-21; tier 1: government or public registry)

## Cite this page

Mimirwiki. "ARTEX." Version c373d175, 2026-12-21. https://mimirwiki.com/wiki/artex
---

Canonical page: [https://mimirwiki.com/wiki/artex](https://mimirwiki.com/wiki/artex)
