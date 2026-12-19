---
title: "Harvest now, decrypt later"
subtitle: "Long-term cybersecurity threat model driving immediate post-quantum cryptography migration"
canonical_url: https://mimirwiki.com/wiki/harvest-now-decrypt-later
language: en
page_class: concept
revision_sha256: cedc7b7abed5a1f52c5c117424a86d771be60851890c7a3f5c4bc6d488b6780f
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/wiki/harvest-now-decrypt-later.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
  ja: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
  zh: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
  es: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
  de: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
  fr: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
  pt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  it: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/wiki/harvest-now-decrypt-later](https://mimirwiki.com/wiki/harvest-now-decrypt-later)

# Harvest now, decrypt later

> Unlike attacks that require breaking encryption immediately, HNDL requires only data interception or theft, inexpensive storage, and patience, making long-lived secrets such as health records, state secrets, and intellectual property vulnerable today. NIST IR 8547 (October 2026) cites HNDL as a core reason federal agencies face strict post-quantum migration deadlines (December 31, 2030 for key establishment; December 31, 2031 for digital signatures), while December 2026 Cloudflare breach rumors remained unsubstantiated.

Harvest now, decrypt later (HNDL), also called store now, decrypt later (SNDL) or retrospective decryption, is a cybersecurity threat model in which adversaries collect encrypted data today and retain it to decrypt once sufficiently capable decryption technology, such as a cryptanalytically relevant quantum computer, becomes available.

**Also known as:** HNDL, Store now, decrypt later, SNDL, Retrospective decryption

## Key facts

- **Alternate names:** Store now, decrypt later (SNDL), retrospective decryption [1]
- **NIST PQC standards:** FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) [6]
- **US federal deadlines:** Key est. Dec 31, 2030; signatures Dec 31, 2031; overall 2035 [6]
- **NY PSC utility target:** Critical systems PQC plan targeting March 15, 2027 [2]
- **Cloudflare status (Dec 2026):** 73% human traffic PQ-encrypted; 2027 full-suite goal; denied breach [5]

## Basic facts

- **Category:** Long-term cryptographic threat model [1]
- **Aliases:** HNDL, SNDL, retrospective decryption [1]
- **Primary target:** Public-key encrypted traffic protecting long-lived secrets [1]
- **Primary defense:** Post-quantum cryptography (PQC) key agreement [4]
- **Key US guidance:** NIST IR 8547 (Oct 2026); NSA Advisory (Dec 2, 2026) [6]
- **Unconfirmed:** Timing of practical quantum decryption [1]

## How the threat model works

An HNDL attack needs no quantum computer today. An adversary only needs access to encrypted network traffic or stolen ciphertexts, low-cost storage, and patience to wait for future decryption breakthroughs (often termed Q-Day).[1] The central risk question is therefore not strictly when quantum decryption arrives, but whether data transmitted or archived today will still be sensitive when it does.[1]

NIST IR 8547 explains that public-key algorithms used to establish shared secret keys over public networks are vulnerable to Shor's algorithm on a future cryptanalytically relevant quantum computer.[6] Because medical records, state secrets, intellectual property, and long-lived credentials can remain valuable for decades, defending them requires migrating to post-quantum cryptography (PQC) before adversaries can decrypt stored captures.[1][6]

## Transition standards and regulatory deadlines

In 2024, NIST finalized its first three PQC standards: FIPS 203 (ML-KEM for key encapsulation), FIPS 204 (ML-DSA for digital signatures), and FIPS 205 (SLH-DSA for stateless hash-based signatures).[3][6] Because historical cryptographic transitions take 10 to 20 years to complete, NIST IR 8547 (October 2026) urges immediate cryptographic inventories and early deployment.[6]

| Authority / directive | Milestone / deadline | Scope |
| --- | --- | --- |
| NSM-10 (US federal) | 2035 | Overall federal migration to PQC [6] |
| EO 14412 / OMB M-26-15 | Dec 31, 2030 | Key establishment on most sensitive systems [6] |
| EO 14412 / OMB M-26-15 | Dec 31, 2031 | Digital signatures on most sensitive systems [6] |
| NY PSC Order (Dec 11, 2026) | Mar 15, 2027 | Target for NY electric, gas, and steam utilities' most critical systems [2] |
| Cloudflare roadmap | 2027 (moved up from 2029) | Full post-quantum coverage across product suite [4][5] |

## December 2026 developments vs. unverified rumors

Public interest spiked sharply in December 2026 following a cluster of research announcements, government advisories, and viral social media claims.[2][5][7] Distinguishing verified cryptography status from speculation is essential:

- **Theoretical lattice research (Nov 30, 2026):** Anthropic published four math papers with Lean formalizations proposing theoretical quantum strategies related to Module-LWE and Module-SIS. Cloudflare's December 1 cryptography review emphasized that the work is purely theoretical and does not compromise deployed ML-KEM or ML-DSA systems.[5]
- **Government advisories (Dec 2 and Dec 11, 2026):** The NSA advised national security system operators and vendors to immediately accelerate PQC migration, while CISA and the Office of the National Cyber Director noted AI advances did not represent an immediate operational break.[1][2][7] On December 11, the New York Public Service Commission ordered critical utilities to review the NSA advisory and draft PQC plans referencing NIST IR 8547.[2]
- **Cloudflare hack rumors (Dec 8-9, 2026):** Crypto accounts on X claimed Cloudflare had been hacked after satire targeting CEO Matthew Prince's AI-cryptography warnings. Cloudflare denied any breach ("We are operating normally"; CFO Thomas Seifert said "We have not been compromised"), though its shares fell 7% on December 9.[7]

## Practical defenses deployed today

The primary technical defense against HNDL is deploying PQC key agreement, often in hybrid mode combining classical and post-quantum algorithms, across TLS connections before sensitive data crosses untrusted networks.[1][4] Cloudflare reported on December 1, 2026, that 73% of human traffic to its network was already post-quantum encrypted, and updated its SSL/TLS post-quantum documentation on December 18, 2026.[4][5]

Organizations managing long-lived records generally start with cryptographic inventories, risk-prioritized migration plans, and compensating controls where legacy equipment cannot immediately upgrade, as directed in both NIST IR 8547 and the New York PSC utility order.[2][6] Practical quantum decryption timelines remain uncertain, and the exact trigger for the December 17 Wikipedia view surge is not established by these technical sources.

## Frequently asked questions

### How is HNDL different from general post-quantum cryptography (PQC)?

HNDL is the threat model of stealing encrypted data now to decrypt it in the future; PQC is the family of quantum-resistant algorithms (such as ML-KEM and ML-DSA) designed to defend against that and future quantum attacks. [1][6]

### Did Anthropic's November 30, 2026 papers break deployed encryption?

No. Cloudflare's December 1 cryptography review stated the papers are purely theoretical research into lattice problems (Module-LWE and Module-SIS) and do not affect the security of deployed cryptosystems. [5]

### Was Cloudflare hacked in December 2026?

No credible breach has been substantiated. Cloudflare publicly denied the viral X rumors on December 8 and CFO Thomas Seifert reiterated at Barclays' conference on December 9 that Cloudflare had not been compromised. [7]

### Why focus on 2030 and 2031 deadlines if practical quantum decryption has no confirmed date?

Because historical cryptographic transitions take 10 to 20 years, and long-lived encrypted data harvested today could still be sensitive when decryption matures. [1][6]

## Quotable sentences

- Harvest now, decrypt later (HNDL), also known as store now, decrypt later (SNDL) or retrospective decryption, involves storing encrypted data now to decrypt it once future decryption capabilities mature. [1]
- NIST IR 8547 (October 2026) identifies HNDL as a major driver for PQC migration and lists FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA) as the first three PQC standards. [6]
- Under EO 14412 and OMB M-26-15, the most sensitive US federal systems must adopt PQC for key establishment by December 31, 2030, and digital signatures by December 31, 2031, while NSM-10 keeps 2035 as the overall target. [6]
- On December 1, 2026, Cloudflare described Anthropic's November 30 lattice-cryptography papers as purely theoretical and reported that 73% of human traffic on Cloudflare was post-quantum encrypted. [5]
- On December 3, 2026, Cloudflare accelerated its full post-quantum roadmap target from 2029 to 2027. [4][5]
- On December 11, 2026, the New York Public Service Commission directed critical electric, gas, and steam utilities to review the December 2 NSA advisory and target PQC adoption on their most critical systems by March 15, 2027. [2]
- Cloudflare denied viral December 8, 2026 social media rumors alleging it had been hacked, stating it was operating normally and had not been compromised. [7]

## Timeline

- 2024-08-13: NIST published overview of its first finalized post-quantum cryptography standards. [3]
- 2026-10-21: NIST IR 8547 published, outlining federal PQC transition deadlines (2030, 2031, 2035). [6]
- 2026-11-30: Anthropic published four theoretical math papers on lattice-based cryptography. [5]
- 2026-12-01: Cloudflare published assessment affirming deployed PQC remains safe (73% human traffic PQ-encrypted). [5]
- 2026-12-02: NSA issued advisory urging immediate acceleration of PQC transition. [2][7]
- 2026-12-03: Cloudflare moved its full-suite post-quantum target up from 2029 to 2027. [5]
- 2026-12-08: Crypto accounts spread unverified Cloudflare hack rumors, which Cloudflare denied. [7]
- 2026-12-11: New York PSC issued PQC order targeting March 15, 2027, for critical utility systems. [2]

## Sources

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. published 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (checked 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. published 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (checked 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). published 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (checked 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. published 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (checked 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. published 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (checked 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). published 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (checked 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. published 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (checked 2026-12-18; tier 2: academic or news)

## Cite this page

Mimirwiki. "Harvest now, decrypt later." Version cedc7b7a, 2026-12-18. https://mimirwiki.com/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/wiki/harvest-now-decrypt-later](https://mimirwiki.com/wiki/harvest-now-decrypt-later)
