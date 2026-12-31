---
title: "Post-Quantum Cryptography"
subtitle: "Which encryption is being retired, when, and what replaces it"
canonical_url: https://mimirwiki.com/wiki/post-quantum-cryptography
language: en
page_class: concept
revision_sha256: 9455d97fecf1081f2346390abe05a627607e4ba512876d02254b82d058ca350a
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/wiki/post-quantum-cryptography.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/wiki/post-quantum-cryptography](https://mimirwiki.com/wiki/post-quantum-cryptography)

# Post-Quantum Cryptography

> Post-quantum cryptography (PQC) is encryption designed to resist quantum computers, and under the December 30, 2026 NIST schedule, widely used curves P-256 and Ed25519 are allowed for new use only through December 31, 2027. NIST plans to deprecate RSA after December 31, 2028, and disallow quantum-vulnerable public-key encryption after December 31, 2032. The replacement standards are ML-KEM, ML-DSA, and SLH-DSA. This schedule replaces the October 2026 dates of 2030 and 2035. Organizations can keep using AES.

Post-quantum cryptography (PQC) is a set of encryption and digital signature methods designed to resist attacks from both current computers and future quantum computers. Public-key cryptography lets two computers agree on a shared secret key or verify each other, and PQC replaces the older public-key methods that future quantum computers could break. The U.S. National Institute of Standards and Technology (NIST), the federal standards agency, published its first three final PQC standards in August 2024.

**Also known as:** PQC, Quantum-resistant cryptography, NIST PQC

## Key facts

- **First NIST PQC standards:** ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205), August 13, 2024 [4]
- **P-256 and Ed25519 new-use cutoff:** Disallowed after December 31, 2027 (deprecated in December 2026) (as of 2026-12-30) [1]
- **RSA deprecation date:** Deprecated after December 31, 2028 (2048 bits or larger) (as of 2026-12-30) [2]
- **Full retirement target:** Planned disallowed after December 31, 2032 (as of 2026-12-30) [1]
- **AES and SHA-2 status:** AES and SHA-256, SHA-384, and SHA-512 remain acceptable (as of 2026-12-30) [10]
- **Federal priority deadlines:** Key exchange by Dec 31, 2030; signatures by Dec 31, 2031 (EO 14412) [6]

## Basic facts

- **Abbreviation:** PQC [1]
- **Standards body:** National Institute of Standards and Technology (NIST) [4]
- **Key-exchange standard:** ML-KEM (FIPS 203) [1]
- **Lattice signature standard:** ML-DSA (FIPS 204) [1]
- **Hash signature standard:** SLH-DSA (FIPS 205) [1]
- **First standards released:** August 13, 2024 [4]
- **Revised NIST schedule:** December 30, 2026 [1]
- **Deprecated immediately:** Elliptic curves under 384 bits (including P-256 and Ed25519) (as of 2026-12-30) [1]
- **Disallowed immediately:** DSA signing; finite-field Diffie-Hellman with FIPS 186-type parameters (as of 2026-12-30) [10]
- **P-256 and Ed25519 disallowed:** After December 31, 2027 (legacy verification exception) (as of 2026-12-30) [1]
- **RSA and P-384+ deprecated:** After December 31, 2028 (as of 2026-12-30) [1]
- **Planned general disallowance:** After December 31, 2032 (as of 2026-12-30) [1]
- **Unchanged encryption:** AES (FIPS 197) remains acceptable for all uses (as of 2026-12-30) [2]
- **Browser key-exchange support:** Chrome 131+, Edge 131+, Firefox 132+ (desktop), Safari 26+ (as of 2026-06-24) [11]

## What post-quantum cryptography is

Post-quantum cryptography (PQC) protects digital messages and accounts against attacks from both today's computers and future quantum computers.[5] Everyday online security relies on public-key cryptography.[5] Public-key cryptography lets two computers agree on a shared secret key or confirm each other's identity when they first connect.[5]

Common public-key methods include RSA and elliptic-curve cryptography, which includes widely used curves named P-256 and Ed25519.[1] Websites and apps also use digital signatures, which are values that prove who sent data and show that the content stayed intact.[5]

Researchers warn that a future quantum computer could solve the math problems behind RSA and elliptic-curve encryption far faster than ordinary computers.[1][5] Security agencies also cite harvest now, decrypt later attacks, in which attackers save encrypted data today to unlock later with a quantum computer.[5][6] To prepare in advance, the U.S. National Institute of Standards and Technology (NIST), the federal standards agency, published its first three final PQC standards on August 13, 2024.[4]

## NIST post-quantum cryptography schedule

On December 30, 2026, NIST updated its Cryptographic Algorithm Transitions pages with an accelerated schedule for retiring quantum-vulnerable public-key encryption.[1][2] The table below summarizes the NIST status dates as of December 30, 2026.[1][2][10]

| When | Algorithm | Status |
| --- | --- | --- |
| Now (December 2026) | Elliptic-curve cryptography under 384 bits (including P-256 and Ed25519) | Deprecated |
| Now (December 2026) | DSA digital signatures | Disallowed |
| Now (December 2026) | Finite-field Diffie-Hellman with FIPS 186-type parameters | Disallowed |
| After December 31, 2027 | Elliptic-curve cryptography under 384 bits | Disallowed (legacy verification and reading older protected data excepted) |
| After December 31, 2028 | RSA (2048 bits or larger) and elliptic curves of 384 bits or larger (P-384 and up) | Deprecated |
| After December 31, 2032 | All quantum-vulnerable public-key encryption | Planned to be disallowed |

NIST defines each status carefully in its transition guide.[2] Deprecated means an organization may still use the algorithm, yet the algorithm carries security risk that the user must assess.[2] Disallowed means an organization may no longer use the algorithm for that purpose.[2] Legacy use allows verifying older signatures or recomputing keys only for data that systems protected earlier.[2]

This December 30 schedule replaces the older plan in NIST Internal Report (IR) 8547 from October 27, 2026.[1][9] That October report had set deprecation for RSA and elliptic-curve cryptography after 2030 and disallowance after 2035.[9] NIST stated on December 30, 2026, that the statuses and dates on its transitions page supersede the guidelines in SP 800-131A and NIST IR 8547.[1]

## What replaces legacy encryption in post-quantum cryptography

NIST published three final post-quantum standards on August 13, 2024, to replace quantum-vulnerable key exchange and digital signatures.[4] The table below matches common security tasks with the older algorithms and their NIST replacements.[1][2][4]

| Task | Current algorithm | Replacement standard |
| --- | --- | --- |
| Establishing a shared secret key | Elliptic-curve Diffie-Hellman (ECDH), RSA | ML-KEM (FIPS 203) |
| Digital signatures | ECDSA, Ed25519, RSA | ML-DSA (FIPS 204) |
| Hash-based digital signatures | ECDSA, Ed25519, RSA | SLH-DSA (FIPS 205) |
| Encrypting data with a shared key | AES | Keep using AES |

ML-KEM (FIPS 203) and ML-DSA (FIPS 204) rely on lattice math problems, while SLH-DSA (FIPS 205) relies on hash functions.[4][5] Both math families are designed to stay difficult for both classical and quantum computers.[5]

Organizations do not need to replace symmetric encryption that locks stored data or network traffic with a shared key.[2] NIST keeps AES (FIPS 197) acceptable for all uses as of December 30, 2026.[2] NIST also keeps the hash functions SHA-256, SHA-384, and SHA-512 acceptable for all uses.[10]

## What U.S. agencies advise migrating to post-quantum cryptography first

On December 30, 2026, five U.S. government agencies issued a follow-up joint statement on post-quantum cryptography.[3] The statement lists these five agencies.[3]

- **ODNI:** Office of the Director of National Intelligence, which coordinates U.S. intelligence.[3]
- **ONCD:** Office of the National Cyber Director, the White House cyber policy office.[3]
- **NSA:** National Security Agency, the U.S. defense intelligence agency.[3]
- **CISA:** Cybersecurity and Infrastructure Security Agency, the federal cyber defense agency.[3]
- **NIST:** National Institute of Standards and Technology, the federal standards agency.[3]

The joint statement identified two urgency tiers for sensitive systems.[3]

- **Immediate mitigation (most vulnerable):** DSA, deprecated Diffie-Hellman groups such as IKE groups 22, 23, and 24, and elliptic-curve pairing-based cryptography.[3]
- **Quick transition:** Prime-field elliptic-curve cryptography other than P-384 or P-521, including ECDH P-256, ECDSA P-256, and Ed25519.[3]

The agencies advised organizations to prioritize high-value assets and data that must stay secret for many years.[3] They also highlighted keys used for authentication and trust systems and systems exposed to the internet.[3] The statement is advice to the private sector: it says the agencies are advising and strongly encouraging migration.[3]

U.S. federal agencies already face formal deadlines under Executive Order 14412, signed on June 22, 2026.[6] The order requires federal agencies to move high-value assets and high-impact systems to PQC key exchange by December 31, 2030.[6] Agencies must move those same systems to PQC digital signatures by December 31, 2031.[6] National security systems follow the NSA's Commercial National Security Algorithm (CNSA) 2.0 suite, using CNSA 1.0 until CNSA 2.0 is ready.[3]

## Why post-quantum cryptography timelines moved up and what everyday users do

In 2026, U.S. frontier AI labs disclosed mathematical weaknesses in some traditional public-key encryption, prompting a White House joint statement on December 2, 2026.[1][3][7] On December 5, 2026, OpenAI and Anthropic stated that testing unreleased AI models uncovered pre-existing mathematical weaknesses in some internet cryptography.[8] Both firms reported those findings to the U.S. government.[8] Both companies stated that the findings pose no immediate threat to the public and do not affect NIST's PQC standards, while withholding attack methods and discovery dates.[8]

NIST assessed the research and stated on December 30, 2026, that it remains confident in its finalized PQC standards.[1] At the same time, U.S. agencies urged organizations to move to PQC with greater urgency and clear prioritization.[3] NIST notes that nobody knows when a quantum computer capable of breaking current encryption will appear.[5] Expert estimates range from a few years to a few decades.[5]

For everyday internet users, major browsers and operating systems already include post-quantum key exchange by default when the destination website also supports PQC.[9][11] Cloudflare documentation updated June 24, 2026, lists default post-quantum key-exchange support across major browsers.[11]

- **Chrome:** Version 131 and later.[11]
- **Edge:** Version 131 and later.[11]
- **Firefox:** Version 132 and later on desktop.[11]
- **Safari:** Version 26 and later, including iOS 26 and macOS 26.[11]

Post-quantum digital signatures remain in planning for Chrome and are not yet deployed in Safari, Edge, or Firefox.[11] People who use these browser versions or later get post-quantum key exchange without changing any settings.[11]

## Frequently asked questions

### What is post-quantum cryptography?

Post-quantum cryptography (PQC) is a set of encryption and digital signature algorithms built to resist attacks from both current computers and future quantum computers. NIST published its first three final PQC standards in August 2024 to replace older public-key encryption such as RSA and elliptic-curve cryptography. [1][4][5]

### When will P-256 and Ed25519 stop being allowed under NIST's post-quantum schedule?

Under NIST's December 30, 2026 post-quantum schedule, P-256 and Ed25519 will be disallowed for new signatures and key exchange after December 31, 2027. NIST already marked elliptic curves smaller than 384 bits as deprecated in December 2026, leaving only legacy verification and access to older protected data after 2027. [1][2]

### When will NIST retire RSA for post-quantum cryptography?

NIST plans to mark RSA keys of 2048 bits or larger as deprecated after December 31, 2028, and disallow all quantum-vulnerable public-key encryption after December 31, 2032. This December 30, 2026 schedule replaces NIST's October 2026 plan, which had set deprecation after 2030 and disallowance after 2035. [1][2][9]

### What replaces RSA and elliptic curves in post-quantum cryptography?

NIST replaces RSA and elliptic-curve key exchange with ML-KEM (FIPS 203) and replaces RSA and elliptic-curve digital signatures with ML-DSA (FIPS 204) or SLH-DSA (FIPS 205). NIST finalized all three standards on August 13, 2024. [1][4]

### Does post-quantum cryptography replace AES?

Post-quantum cryptography does not replace AES because AES encrypts data with a shared symmetric key rather than public-key math. NIST lists AES (FIPS 197) as acceptable for all uses as of December 30, 2026, alongside the SHA-256, SHA-384, and SHA-512 hash functions. [2][10]

### Do ordinary internet users need to do anything about post-quantum cryptography?

Ordinary internet users who run a recent browser already get post-quantum cryptography without changing any settings. Chrome 131+, Edge 131+, desktop Firefox 132+, and Safari 26+ turn on post-quantum key exchange by default, and it works when the website's server supports it too. [9][11]

## Quotable sentences

- NIST finalized its first three post-quantum cryptography standards, ML-KEM (FIPS 203), ML-DSA (FIPS 204), and SLH-DSA (FIPS 205), on August 13, 2024. [4]
- On December 30, 2026, NIST deprecated elliptic-curve cryptography smaller than 384 bits, including P-256 and Ed25519, and set disallowance for new use after December 31, 2027. [1][2]
- Under NIST's December 30, 2026 schedule, RSA (2048 bits or larger) and elliptic curves of 384 bits or larger become deprecated after December 31, 2028, and quantum-vulnerable public-key algorithms are planned to be disallowed after December 31, 2032. [1][2]
- NIST stated on December 30, 2026, that its updated Cryptographic Algorithm Transitions schedule supersedes the 2030 and 2035 transition guidelines in NIST IR 8547 and SP 800-131A. [1][9]
- NIST lists AES (FIPS 197) and the SHA-256, SHA-384, and SHA-512 hash functions as acceptable for all uses as of December 30, 2026. [2][10]
- On December 30, 2026, ODNI, ONCD, NSA, CISA, and NIST advised immediate mitigation of DSA, deprecated Diffie-Hellman groups, and pairing-based elliptic-curve cryptography. [3]
- Executive Order 14412, signed on June 22, 2026, directs U.S. federal agencies to move high-value assets and high-impact systems to post-quantum key exchange by December 31, 2030, and digital signatures by December 31, 2031. [6]
- On December 5, 2026, OpenAI and Anthropic jointly stated that mathematical weaknesses found while testing unreleased models do not affect NIST post-quantum standards and pose no immediate threat to the public. [8]

## Timeline

- 2024-08-13: NIST publishes its first three final post-quantum cryptography standards: ML-KEM (FIPS 203), ML-DSA (FIPS 204), and SLH-DSA (FIPS 205). [4]
- 2026-06-22: The White House issues Executive Order 14412, setting 2030 and 2031 post-quantum migration deadlines for U.S. federal priority systems. [6]
- 2026-10-27: NIST publishes final report IR 8547, initially setting deprecation after 2030 and disallowance after 2035 for quantum-vulnerable public-key encryption. [9]
- 2026-12-02: The White House issues a joint statement on recent advances in cryptographic and cybersecurity capabilities. [7]
- 2026-12-05: Anthropic and OpenAI jointly report finding mathematical weaknesses in some internet cryptography during unreleased model testing while stating NIST PQC standards remain unaffected. [8]
- 2026-12-30: NIST releases its accelerated 2027, 2028, and 2032 algorithm transition schedule, and five U.S. agencies publish follow-up migration priorities. [1][2][3]

## Sources

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). published 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (checked 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). published 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (checked 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). published 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (checked 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). published 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (checked 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (checked 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. published 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (checked 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. published 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (checked 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. published 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (checked 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. published 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (checked 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. published 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (checked 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. published 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (checked 2026-12-31; tier 3: official site)

## Cite this page

Mimirwiki. "Post-Quantum Cryptography." Version 9455d97f, 2026-12-31. https://mimirwiki.com/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/wiki/post-quantum-cryptography](https://mimirwiki.com/wiki/post-quantum-cryptography)
