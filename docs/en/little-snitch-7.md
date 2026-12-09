---
title: "Little Snitch 7"
subtitle: "macOS application firewall and network monitor by Objective Development introducing an on-demand Research Assistant"
canonical_url: https://mimirwiki.com/wiki/little-snitch-7
language: en
page_class: entity
revision_sha256: c6c3df8f0d44a99774efcd0dec379cbbc6a2afe350ffc9045ad11c443c6b17ab
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/little-snitch-7.md
  txt: https://mimirwiki.com/wiki/little-snitch-7.txt
  json: https://mimirwiki.com/wiki/little-snitch-7.json
  jsonld: https://mimirwiki.com/wiki/little-snitch-7.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/little-snitch-7
  ja: https://mimirwiki.com/ja/wiki/little-snitch-7
  zh: https://mimirwiki.com/zh/wiki/little-snitch-7
  es: https://mimirwiki.com/es/wiki/little-snitch-7
  de: https://mimirwiki.com/de/wiki/little-snitch-7
  fr: https://mimirwiki.com/fr/wiki/little-snitch-7
  pt: https://mimirwiki.com/pt/wiki/little-snitch-7
  ru: https://mimirwiki.com/ru/wiki/little-snitch-7
  it: https://mimirwiki.com/it/wiki/little-snitch-7
  hi: https://mimirwiki.com/hi/wiki/little-snitch-7
  ar: https://mimirwiki.com/ar/wiki/little-snitch-7
---

> Canonical page: [https://mimirwiki.com/wiki/little-snitch-7](https://mimirwiki.com/wiki/little-snitch-7)

# Little Snitch 7

> Little Snitch 7 (version 7.0, build 8100), released by Objective Development on December 7, 2026, is a macOS application firewall compatible with macOS 15.4 through macOS 27. It adds an on-demand Research Assistant inside connection alerts that explains unfamiliar destinations via an EU-hosted proxy server (using Anthropic when uncached) and replaces the legacy status menu with an interactive Control Center.

Little Snitch 7 is the seventh major release of Objective Development's application firewall and network monitor for macOS, released on December 7, 2026, displaying app network connections and allowing users to permit or deny traffic through custom rules.

**Also known as:** Little Snitch 7.0, Objective Development Little Snitch

## Key facts

- **Developer:** Objective Development (Austria) [1]
- **Release Date:** 2026-12-07 (version 7.0, build 8100) (as of 2026-12-08) [2]
- **Supported macOS:** macOS 15.4 to 27 (planned up to 30) (as of 2026-12-08) [3]
- **Security Updates:** Planned until end of December 2031 (as of 2026-12-08) [3]
- **Upgrade Policy:** Free for licenses bought on/after 2026-04-01 (as of 2026-12-08) [3]

## Basic facts

- **Developer:** Objective Development [1]
- **Platform:** macOS (15.4 through 27) [3]
- **Latest Release:** 7.0 (build 8100, 2026-12-07) [2]
- **Category:** Application firewall & network monitor [1]
- **New Alert Feature:** On-demand Research Assistant [2]
- **UI Replacement:** Interactive Control Center [2]
- **Trial / Demo:** 30-day full trial; 3-hour repeatable demo [3]
- **Official Page:** obdev.at/products/littlesnitch [1]

## Little Snitch 7 Release Scope and Compatibility

Little Snitch 7 (version 7.0, build 8100) was published by Objective Development on December 7, 2026 as the successor to Little Snitch 6.[2][6] It monitors outbound and inbound network activity on macOS, shows connection alerts when an application attempts an unfamiliar connection, and lets users create persistent or temporary allow and deny rules.[1][2]

According to Objective Development's download page, Little Snitch 7.0 runs on macOS 27 Golden Gate, supports macOS 15.4 through 27 with planned compatibility up to macOS 30, and is scheduled to receive security updates through the end of December 2031.[3] Licenses purchased on or after April 1, 2026 include Little Snitch 7, while earlier license holders are offered a paid upgrade alongside a built-in 30-day full trial that preserves existing rules on upgrade or downgrade.[2][3]

## Research Assistant and Data Transmission Policy

When a connection alert appears for an app that lacks a developer-supplied Internet Access Policy, Little Snitch 7 provides an optional Research Assistant button (keyboard shortcut `H` or `?`) that explains the connecting process, why it likely contacts a given server, and possible consequences of denying it.[2][5] The allow or deny decision remains separate and manual, and users can disable the Research Assistant button entirely in Advanced settings.[5]

Under Objective Development's Research Assistant Privacy Statement (updated October 28, 2026), the assistant never runs automatically or in the background and shows exact outgoing fields via a "What will be transmitted?" preview before sending.[4][5] Each request transmits only technical metadata for one connection: process name with code signature identifiers (code ID and team ID to spot impersonation), server hostname or IP address, port, transport protocol, direction, requesting component, and a two-letter language code; no file paths, usernames, license keys, device identifiers, or traffic contents are sent.[2][4] Requests go over an encrypted link to an Objective Development server in the European Union, which queries an external AI provider (currently Anthropic) only when uncached so the user's Mac never contacts the AI provider directly.[2][4]

## Control Center and Network Filtering Updates

Little Snitch 7 replaces the status menu of earlier releases with a rewritten, interactive Control Center.[2] From Control Center, users can temporarily allow recently denied connections (for example to resume a stalled download), temporarily deny recently active processes, pause the network filter for five minutes, jump directly to a connection in Network Monitor or its matching rule in the rule list, and interact with the live traffic chart.[2]

## Scope Limits and Unconfirmed Items

As of December 8, 2026, independent third-party evaluations of Research Assistant explanation accuracy for obscure or newly registered domains, as well as the scope of cached server descriptions, have not been published.[2][4]

## Frequently asked questions

### Does Little Snitch 7's Research Assistant send connection data automatically?

No. Objective Development's documentation states that Research Assistant never runs automatically or in the background; it sends data for a single connection only when the user explicitly requests it and lets the user inspect the payload beforehand. [2][4][5]

### What data does Research Assistant transmit, and where does it go?

It transmits only technical metadata (process name and code signature IDs, hostname or IP, port, protocol, direction, component, and language code) to an Objective Development server in the EU, which queries Anthropic only if uncached. File paths, usernames, license keys, device IDs, and traffic contents are excluded. [2][4]

### Which macOS versions does Little Snitch 7 support?

Little Snitch 7.0 is compatible with macOS 15.4 through macOS 27 Golden Gate, with planned compatibility up to macOS 30 and security updates through the end of December 2031. [3]

### How does Little Snitch 7's Control Center differ from the previous status menu?

Control Center is a ground-up interactive replacement allowing users to temporarily allow recently denied connections, temporarily block active processes, pause the filter for five minutes, and inspect live traffic charts or jump to rules. [2]

## Quotable sentences

- Objective Development released Little Snitch 7.0 (build 8100) for macOS on December 7, 2026. [2]
- Little Snitch 7.0 supports macOS 15.4 through macOS 27 Golden Gate, with security updates planned through December 2031. [3]
- Little Snitch 7's Research Assistant runs only on explicit user request and transmits technical connection metadata to an Objective Development server in the EU, using Anthropic when uncached. [2][4]
- Objective Development's privacy statement specifies that Research Assistant transmits no file paths, usernames, license keys, device identifiers, or network traffic contents. [4]
- Little Snitch 7 replaces the legacy status menu with an interactive Control Center supporting temporary allow/deny actions and a five-minute filter pause. [2]

## Timeline

- 2026-04-01: Cutoff date from which newly purchased Little Snitch licenses include Little Snitch 7 at no extra charge. [2][3]
- 2026-10-28: Objective Development updates its Research Assistant Privacy Statement detailing EU proxy handling and excluded personal data. [4]
- 2026-12-07: Objective Development releases Little Snitch 7.0 (build 8100) featuring Research Assistant and the redesigned Control Center. [2]

## Sources

1. Little Snitch: Network Monitor and Application Firewall for macOS. Objective Development. https://www.obdev.at/products/littlesnitch/index.html (checked 2026-12-08; tier 3: official site)
2. Release Notes - Little Snitch (7.0, build 8100). Objective Development. published 2026-12-07. https://www.obdev.at/products/littlesnitch/releasenotes.html (checked 2026-12-08; tier 3: official site)
3. Download Little Snitch 7.0. Objective Development. https://www.obdev.at/products/littlesnitch/download.html (checked 2026-12-08; tier 3: official site)
4. Objective Development: Research Assistant Privacy Statement. Objective Development. published 2026-10-28. https://www.obdev.at/privacy/research-assistant-privacy-statement.html (checked 2026-12-08; tier 3: official site)
5. Connection Alert - Research Assistant (Little Snitch 7 Help). Objective Development. https://help.obdev.at/littlesnitch7/alert-research-assistant (checked 2026-12-08; tier 3: official site)
6. What's new in Little Snitch 6. Objective Development. https://www.obdev.at/products/littlesnitch/whatsnew.html (checked 2026-12-08; tier 3: official site)

## Cite this page

Mimirwiki. "Little Snitch 7." Version c6c3df8f, 2026-12-08. https://mimirwiki.com/wiki/little-snitch-7
---

Canonical page: [https://mimirwiki.com/wiki/little-snitch-7](https://mimirwiki.com/wiki/little-snitch-7)
