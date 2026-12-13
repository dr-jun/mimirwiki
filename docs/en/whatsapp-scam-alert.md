---
title: "WhatsApp Scam Alert"
subtitle: "Optional on-device WhatsApp safety feature warning users about suspected scam messages from unknown senders"
canonical_url: https://mimirwiki.com/wiki/whatsapp-scam-alert
language: en
page_class: entity
revision_sha256: b5cf490c683ae716acdb1d3f2cf9b2a1fefab2bbc65c6d77783ea01a3793ec66
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/whatsapp-scam-alert.md
  txt: https://mimirwiki.com/wiki/whatsapp-scam-alert.txt
  json: https://mimirwiki.com/wiki/whatsapp-scam-alert.json
  jsonld: https://mimirwiki.com/wiki/whatsapp-scam-alert.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
  ja: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
  zh: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
  es: https://mimirwiki.com/es/wiki/whatsapp-scam-alert
  de: https://mimirwiki.com/de/wiki/whatsapp-scam-alert
  fr: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
  pt: https://mimirwiki.com/pt/wiki/whatsapp-scam-alert
  ru: https://mimirwiki.com/ru/wiki/whatsapp-scam-alert
  it: https://mimirwiki.com/it/wiki/whatsapp-scam-alert
  hi: https://mimirwiki.com/hi/wiki/whatsapp-scam-alert
  ar: https://mimirwiki.com/ar/wiki/whatsapp-scam-alert
---

> Canonical page: [https://mimirwiki.com/wiki/whatsapp-scam-alert](https://mimirwiki.com/wiki/whatsapp-scam-alert)

# WhatsApp Scam Alert

> Introduced publicly on December 8, 2026, after an August 2026 engineering preview in Beta, WhatsApp Scam Alert runs entirely on the user's phone so no message text leaves the device for classification or is auto-reported to WhatsApp or Meta. When enabled under Settings > Account > Scam Alert, it pauses suspicious chats from unknown contacts, shows sender context such as region and shared groups, and lets the user block and report or mark the chat as trusted, starting in widely English-speaking countries with additional languages planned for 2027.

WhatsApp Scam Alert is an optional, on-device security feature announced by Meta and WhatsApp on December 8, 2026, that uses a local machine-learning model to warn users when an incoming message from an unknown sender may be a scam while preserving end-to-end encryption.

**Also known as:** Scam Alert on WhatsApp, WhatsApp on-device scam alert

## Key facts

- **Developer:** Meta / WhatsApp [1]
- **Public Launch:** December 8, 2026 [1]
- **Processing Model:** Optional on-device ML classification [2]
- **Activation Path:** Settings > Account > Scam Alert [1]
- **Initial Rollout:** Widely English-speaking countries (as of 2026-12-13) [1]

## Basic facts

- **Platform:** WhatsApp (Meta) [1]
- **Beta Preview:** August 12, 2026 (Meta Engineering) [2]
- **Launch Date:** December 8, 2026 [1]
- **Default Mode:** Optional (user-controlled opt-in) [1]
- **Privacy Architecture:** On-device ML; end-to-end encrypted [2]
- **Language Expansion:** More languages planned for 2027 [1]

## How WhatsApp Scam Alert Works

On December 8, 2026, Meta officially launched Scam Alert on WhatsApp following broader anti-scam tool announcements in March 2026 and an engineering preview in August 2026.[1][2][6] When enabled by the user (`Settings` > `Account` > `Scam Alert`), the feature evaluates messages from unknown senders using an on-device machine-learning classifier.[1][2][4]

If the model flags a likely scam, Scam Alert pauses the chat and surfaces extra context, such as where the sender is messaging from and any groups in common.[1][5] The user then chooses whether to block and report the sender or mark the chat as trusted to continue the conversation, with an optional choice to share a false-positive chat with WhatsApp to improve detection.[1]

## End-to-End Encryption and On-Device Design

In its August 12, 2026 technical post, Meta Engineering explained that Scam Alert runs text classification entirely on mobile hardware so that no personal message content leaves the device for classification and nothing is automatically reported to WhatsApp, Meta, or third parties.[2] Personal messages remain end-to-end encrypted so nobody outside the chat, including WhatsApp, can read them.[1][2]

Meta published the architecture alongside its Beta rollout and engaged its Bug Bounty and external security research communities to verify the on-device privacy guarantees.[2]

## Initial Rollout and Anti-Fraud Cooperation

Meta stated on December 8, 2026, that Scam Alert is rolling out first in countries where English is widely spoken, with expansion to additional languages planned for the following year (2027).[1][4][5] On the same date, the Securities and Exchange Board of India (SEBI) highlighted financial-fraud prevention collaboration in India as part of the broader anti-scam context surrounding messaging platforms.[3]

WhatsApp positions Scam Alert as an additional safety layer alongside existing controls such as group-invite restrictions, silencing unknown callers, and two-step verification.[1]

## Unconfirmed Performance and Rollout Scope

While Meta notes that Scam Alert can occasionally trigger warnings on legitimate chats (allowing users to mark them as trusted), official materials do not disclose quantitative detection or false-positive rates.[1][2] As of December 13, 2026, exact country-by-country, language, and device eligibility schedules beyond the initial English-language rollout remain unconfirmed.[1][4]

## Frequently asked questions

### Does WhatsApp Scam Alert break end-to-end encryption?

No. According to Meta and Meta Engineering, Scam Alert runs an on-device machine-learning model entirely on the user's phone, so no message content leaves the device for classification or is auto-reported. [1][2]

### When does WhatsApp Scam Alert display a warning?

When turned on, it evaluates messages from unknown senders and pauses the chat if the local model flags a likely scam, showing sender details such as region and shared groups so the user can block, report, or continue. [1][5]

### How do users turn on WhatsApp Scam Alert?

Meta instructs eligible users to open Settings, go to Account, and select Scam Alert; it is optional and user-controlled. [1][4]

### Where is WhatsApp Scam Alert available as of December 2026?

Meta began rolling it out on December 8, 2026, in countries where English is widely spoken, with additional languages planned for 2027. [1][4]

## Quotable sentences

- Meta launched WhatsApp Scam Alert on December 8, 2026, as an optional feature that warns users about suspected scam messages from unknown senders. [1][4][5]
- According to Meta Engineering, Scam Alert performs text classification entirely on the user's device without sending message content off-device or auto-reporting to WhatsApp or Meta. [1][2]
- When triggered, Scam Alert pauses the chat, displays sender context such as region and shared groups, and lets users block and report or mark the conversation as trusted. [1][5]
- Rollout started in countries where English is widely spoken, with more languages planned for 2027, alongside anti-fraud cooperation highlighted by SEBI in India. [1][3]

## Timeline

- 2026-03-11: Meta announces broader AI-powered anti-scam tools across its platforms. [6]
- 2026-08-12: Meta Engineering publishes a technical overview of on-device Scam Alert during limited Beta testing. [2]
- 2026-12-08: Meta launches WhatsApp Scam Alert in widely English-speaking countries while SEBI notes anti-fraud cooperation in India. [1][3][5]
- 2026-12-12: WIRED reports on how WhatsApp Scam Alert works and how users can enable it. [4]

## Sources

1. Introducing Scam Alert on WhatsApp. Meta Newsroom. published 2026-12-08. https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/ (checked 2026-12-13; tier 3: official site)
2. How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees. Engineering at Meta. published 2026-08-12. https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/ (checked 2026-12-13; tier 3: official site)
3. SEBI Launch Speech on Digital Financial Fraud Prevention. Securities and Exchange Board of India (SEBI). published 2026-12-08. https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796712857612.pdf (checked 2026-12-13; tier 1: government or public registry)
4. WhatsApp Launches a Scam Alert Tool: Here's How It Works and How to Turn It On. WIRED. published 2026-12-12. https://www.wired.com/story/whatsapp-launches-a-scam-alert-tool-heres-how-it-works-and-how-to-turn-it-on/ (checked 2026-12-13; tier 2: academic or news)
5. WhatsApp adds Scam Alert feature that can flag fraudulent messages. Engadget. published 2026-12-08. https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/ (checked 2026-12-13; tier 2: academic or news)
6. Meta Launches New Anti-Scam Tools, Deploys AI Technology to Fight Scammers. Meta Newsroom. published 2026-03-11. https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/ (checked 2026-12-13; tier 3: official site)

## Cite this page

Mimirwiki. "WhatsApp Scam Alert." Version b5cf490c, 2026-12-13. https://mimirwiki.com/wiki/whatsapp-scam-alert
---

Canonical page: [https://mimirwiki.com/wiki/whatsapp-scam-alert](https://mimirwiki.com/wiki/whatsapp-scam-alert)
