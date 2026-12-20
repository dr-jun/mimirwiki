---
title: "Cloudflare 1.1.1.1"
subtitle: "Free global public DNS resolver operated by Cloudflare, scheduled to exit Belgium on January 9, 2027"
canonical_url: https://mimirwiki.com/wiki/cloudflare-1-1-1-1
language: en
page_class: entity
revision_sha256: 72810ae01fa94348af405055c4e1cd2cb14b399f371fe0bde65b75a273ccadc8
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/cloudflare-1-1-1-1.md
  txt: https://mimirwiki.com/wiki/cloudflare-1-1-1-1.txt
  json: https://mimirwiki.com/wiki/cloudflare-1-1-1-1.json
  jsonld: https://mimirwiki.com/wiki/cloudflare-1-1-1-1.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/cloudflare-1-1-1-1
  ja: https://mimirwiki.com/ja/wiki/cloudflare-1-1-1-1
  zh: https://mimirwiki.com/zh/wiki/cloudflare-1-1-1-1
  es: https://mimirwiki.com/es/wiki/cloudflare-1-1-1-1
  de: https://mimirwiki.com/de/wiki/cloudflare-1-1-1-1
  fr: https://mimirwiki.com/fr/wiki/cloudflare-1-1-1-1
  pt: https://mimirwiki.com/pt/wiki/cloudflare-1-1-1-1
  ru: https://mimirwiki.com/ru/wiki/cloudflare-1-1-1-1
  it: https://mimirwiki.com/it/wiki/cloudflare-1-1-1-1
  hi: https://mimirwiki.com/hi/wiki/cloudflare-1-1-1-1
  ar: https://mimirwiki.com/ar/wiki/cloudflare-1-1-1-1
---

> Canonical page: [https://mimirwiki.com/wiki/cloudflare-1-1-1-1](https://mimirwiki.com/wiki/cloudflare-1-1-1-1)

# Cloudflare 1.1.1.1

> Cloudflare 1.1.1.1 is Cloudflare's free public DNS resolver translating domain names to IP addresses worldwide. After a Brussels court ordered blocking of alleged piracy sites with EUR 100,000 daily fines, Cloudflare announced on December 10, 2026 (updated December 15) that 1.1.1.1 will stop answering queries geolocated to Belgium on January 9, 2027, while Cloudflare Zero Trust and WARP remain unaffected.

Cloudflare 1.1.1.1 is a free global public DNS resolver that converts domain names into IP addresses without selling user data to advertisers. Separate from Zero Trust and WARP, Cloudflare plans to withdraw 1.1.1.1 from Belgium on January 9, 2027 (moved from January 2) following a court-ordered piracy block carrying EUR 100,000 daily fines.

**Also known as:** 1.1.1.1, Cloudflare DNS

## Key facts

- **Operator:** Cloudflare [5]
- **Service type:** Free public DNS resolver [5]
- **Belgium withdrawal date:** 2027-01-09 (updated from 2027-01-02) (as of 2026-12-20) [1]
- **Daily noncompliance fine:** EUR 100,000 per day [1]
- **Unaffected services:** Cloudflare Zero Trust and WARP [1]

## Basic facts

- **Service name:** Cloudflare 1.1.1.1 [5]
- **Operator:** Cloudflare [5]
- **Category:** Public recursive DNS resolver [5]
- **Pricing:** Free [5]
- **Belgium court:** French-speaking Commercial Court of Brussels [1]
- **Petitioning rightsholders:** DAZN and The 12th Player [1]
- **Penalty cited:** EUR 100,000 per day [1]
- **Scheduled exit (Belgium):** January 9, 2027 (updated Dec 15, 2026) (as of 2026-12-20) [1]
- **Diagnostic URL:** one.one.one.one/help [1]

## Cloudflare 1.1.1.1 service overview

[Cloudflare](https://mimirwiki.com/wiki/cloudflare) 1.1.1.1 is a free public DNS resolver that converts domain names (such as `cloudflare.com`) into IP addresses across Cloudflare's global network spanning hundreds of cities.[5] Cloudflare states that 1.1.1.1 does not sell user data to advertisers and serves as a faster, privacy-focused alternative to ISP-assigned DNS resolvers, including a filtering variant called 1.1.1.1 for Families.[5][6]

## Cloudflare 1.1.1.1 Belgian court order and withdrawal date

In March 2025, the French-speaking Commercial Court of Brussels issued an ex parte order (notified to Cloudflare in April 2025) at the request of rightsholders DAZN and The 12th Player directing Cloudflare, Google, and Cisco to block allegedly infringing streaming sites through their public DNS resolvers, carrying noncompliance penalties of **EUR 100,000 per day**.[1][4]

On December 10, 2026, Cloudflare announced it would stop serving 1.1.1.1 in Belgium on January 2, 2027, while appealing the order.[1][2] In an update modified December 15, 2026, Cloudflare stated that following discussions with DAZN it moved the withdrawal date back one week to **January 9, 2027**, to give affected users extra time to switch resolvers.[1][3] Cloudflare contrasted Belgium with prior cases where a German court rejected DNS blocking, a Portuguese court dismissed a request procedurally, and a French court accepted non-1.1.1.1 compliance.[1]

## Cloudflare 1.1.1.1 withdrawal scope versus other Cloudflare services

Beginning January 9, 2027, Cloudflare states that 1.1.1.1 will return DNS errors to clients whose IP addresses are geolocated to Belgium, potentially causing websites, apps, and hardcoded IoT or network devices to fail without explanation, as well as accidental disruptions in neighboring areas such as northern France or the southern Netherlands where IP geolocation overlaps.[1]

| Service / tool | Status in Belgium after Jan 9, 2027 | Note |
| --- | --- | --- |
| 1.1.1.1 public DNS resolver | DNS errors returned to Belgian-geolocated IPs | Users must switch DNS resolver [1] |
| Cloudflare Zero Trust | Continues operating | Distinct from public 1.1.1.1 resolver [1] |
| Cloudflare WARP | Continues operating | Distinct from public 1.1.1.1 resolver [1] |
| `one.one.one.one/help` | Check "Connected to 1.1.1.1" | Tests browser/network DNS path [1] |

## Cloudflare 1.1.1.1 pending appeal and unconfirmed items

Cloudflare has appealed the underlying Brussels commercial court order, stating it expects at least a temporary withdrawal while litigation proceeds.[1] As of December 20, 2026, the outcome of the appeal, any further postponement or settlement negotiations, and the actual operational status on January 9, 2027, remain unconfirmed.[1][3]

## Frequently asked questions

### When will Cloudflare stop serving 1.1.1.1 in Belgium?

Cloudflare initially announced January 2, 2027, on December 10, 2026, but updated its blog post (modified December 15) to move the withdrawal date to January 9, 2027, following discussions with DAZN. [1][3]

### Why is Cloudflare withdrawing 1.1.1.1 from Belgium?

The French-speaking Commercial Court of Brussels ordered Cloudflare, Google, and Cisco to block allegedly infringing sites via their public DNS resolvers at the request of DAZN and The 12th Player, with fines of EUR 100,000 per day for noncompliance. [1][4]

### Will Cloudflare Zero Trust and WARP stop working in Belgium too?

No. Cloudflare states that Zero Trust and WARP are distinct from the public 1.1.1.1 DNS resolver and will continue operating in Belgium. [1]

### How can users check whether their network uses 1.1.1.1?

Cloudflare directs users to visit one.one.one.one/help on each device and check whether "Connected to 1.1.1.1" reads "Yes", while advising network administrators to review routers, DHCP settings, and hardcoded devices. [1]

## Quotable sentences

- Cloudflare 1.1.1.1 is a free public DNS resolver that does not sell user data to advertisers. [5]
- At the request of DAZN and The 12th Player, the French-speaking Commercial Court of Brussels ordered Cloudflare, Google, and Cisco to block alleged piracy sites via public DNS with EUR 100,000 daily penalties. [1]
- Cloudflare originally set its Belgium 1.1.1.1 withdrawal for January 2, 2027, then updated the date to January 9, 2027, following discussions with DAZN. [1][3]
- On January 9, 2027, 1.1.1.1 is scheduled to return DNS errors for client IP addresses geolocated to Belgium. [1]
- Cloudflare states Zero Trust and WARP are separate from 1.1.1.1 and are not affected by the Belgian withdrawal. [1]
- Cloudflare has appealed the Belgian court order, leaving the final legal outcome unconfirmed as of December 20, 2026. [1]

## Timeline

- 2025-03: French-speaking Commercial Court of Brussels issues an ex parte DNS-blocking order sought by DAZN and The 12th Player. [1]
- 2026-12-10: Cloudflare announces forced withdrawal of 1.1.1.1 from Belgium, initially scheduled for January 2, 2027. [1][2][4]
- 2026-12-15: Updated Cloudflare blog post reflects moving the Belgium withdrawal date to January 9, 2027. [1][3]
- 2027-01-09: Scheduled date for 1.1.1.1 to stop answering queries from IP addresses geolocated to Belgium. [1]

## Sources

1. Cloudflare's forced withdrawal of 1.1.1.1 from Belgium. Cloudflare Blog. published 2026-12-10. https://blog.cloudflare.com/1111-withdrawal-from-belgium (checked 2026-12-20; tier 3: official site)
2. Cloudflare set to remove 1.1.1.1 DNS resolver from Belgium following complaints from soccer streaming firms. Tom's Hardware. published 2026-12-10. https://www.tomshardware.com/networking/cloudflare-set-to-remove-1-1-1-1-dns-resolver-from-belgium-following-complaints-from-soccer-streaming-firms-threat-of-daily-100-000-eur-fine-results-in-devices-suddenly-not-working-and-further-internet-balkanization (checked 2026-12-20; tier 2: academic or news)
3. Cloudflare will switch off 1.1.1.1 in Belgium on 9 January. Kyberkit. published 2026-12-13. https://kyberkit.com/en/articles/cloudflare-1111-belgium-withdrawal-dns-blocking (checked 2026-12-20; tier 2: academic or news)
4. Cloudflare to pull 1.1.1.1 DNS service from Belgium on 2 January after piracy ruling. BelgiumNow. published 2026-12-10. https://belgium-now.com/2026/12/10/cloudflare-withdraw-1-1-1-1-dns-belgium-piracy-ruling/ (checked 2026-12-20; tier 2: academic or news)
5. 1.1.1.1 (DNS Resolver) | Cloudflare docs. Cloudflare Documentation. https://developers.cloudflare.com/1.1.1.1/ (checked 2026-12-20; tier 3: official site)
6. FAQ | Cloudflare 1.1.1.1 docs. Cloudflare Documentation. https://developers.cloudflare.com/1.1.1.1/faq/ (checked 2026-12-20; tier 3: official site)

## Cite this page

Mimirwiki. "Cloudflare 1.1.1.1." Version 72810ae0, 2026-12-20. https://mimirwiki.com/wiki/cloudflare-1-1-1-1
---

Canonical page: [https://mimirwiki.com/wiki/cloudflare-1-1-1-1](https://mimirwiki.com/wiki/cloudflare-1-1-1-1)
