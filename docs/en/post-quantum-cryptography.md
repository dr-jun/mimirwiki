---
title: "Post-Quantum Cryptography"
subtitle: "Cryptographic algorithms designed to resist attacks from both conventional and future quantum computers"
canonical_url: https://mimirwiki.com/wiki/post-quantum-cryptography
language: en
page_class: concept
revision_sha256: d43655b684221c9ca64813c6d03f9e1b56ddadcb16d0eaab1e45a0086ab37c81
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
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

> Post-quantum cryptography (PQC) refers to encryption and digital signature algorithms built to withstand attacks from conventional and future quantum computers. NIST finalized its principal standards (FIPS 203 ML-KEM, FIPS 204 ML-DSA, and FIPS 205 SLH-DSA) in August 2024 and issued transition report NIST IR 8547 in October 2026. In December 2026, NIST affirmed confidence in its PQC standards while preparing a faster deprecation schedule, and OpenAI and Anthropic moved their own PQC migration target forward to the first half of 2027.

Post-quantum cryptography (PQC) is a class of cryptographic algorithms designed to secure electronic information against attacks from both conventional computers and future large-scale quantum computers. It covers key-encapsulation mechanisms for establishing shared secret keys and digital signature schemes for authenticating data and signers. The U.S. National Institute of Standards and Technology (NIST) finalized its first three PQC standards, FIPS 203, FIPS 204, and FIPS 205, on August 13, 2024.

**Also known as:** PQC, Quantum-resistant cryptography

## Key facts

- **First NIST Standards:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **NIST Transition Report:** NIST IR 8547 (2026-10-27) [2]
- **NIST Dec 2026 Guidance:** Revising deprecation schedule; prioritize high-risk (as of 2026-12-03) [3]
- **OpenAI/Anthropic Target:** First half of 2027 (critical systems earlier) (as of 2026-12-05) [6]
- **Primary Functions:** Key encapsulation and digital signatures [1]

## Basic facts

- **Acronym:** PQC [1]
- **Category:** Public-key cryptography [1]
- **Standards Body:** National Institute of Standards and Technology (NIST) [1]
- **Key Encapsulation:** FIPS 203 (ML-KEM) [1]
- **Lattice Signature:** FIPS 204 (ML-DSA) [1]
- **Hash Signature:** FIPS 205 (SLH-DSA) [1]
- **Transition Guidance:** NIST IR 8547 (October 2026) [2]
- **Threat Model:** Classical, AI-assisted, and future quantum attacks [3]

## Post-Quantum Cryptography Overview and Threat Model

Post-quantum cryptography (PQC) addresses the risk that future large-scale quantum computers or advanced cryptanalytic methods could break widely deployed public-key systems such as RSA and elliptic curve cryptography.[1][10] Migrating to PQC involves systematically replacing legacy key-exchange and digital signature mechanisms across networks, software signing, and infrastructure.[1][2]

Security agencies also highlight the 'Harvest Now, Decrypt Later' threat, in which adversaries collect encrypted data today to decrypt it once stronger computing or mathematical methods become available.[9] NIST coordinates an international standardization effort with industry, academia, and governments to replace quantum-vulnerable algorithms across products and protocols.[1]

## NIST Post-Quantum Cryptography Standards

On August 13, 2024, NIST published its first three finalized Federal Information Processing Standards (FIPS) for post-quantum cryptography: FIPS 203 (ML-KEM, a module-lattice key-encapsulation mechanism for establishing shared secrets), FIPS 204 (ML-DSA, a module-lattice digital signature standard), and FIPS 205 (SLH-DSA, a stateless hash-based digital signature standard).[1]

In October 2026, NIST published final report NIST IR 8547 (*Transition to Post-Quantum Cryptography Standards*) to guide organizations from quantum-vulnerable algorithms to standardized PQC.[2] On December 3, 2026, NIST reaffirmed confidence in the security of its finalized PQC standards after assessing recent research, while announcing that it is re-evaluating quantum-vulnerable standards and will release a revised, more aggressive deprecation timeline prioritizing high-risk and critical systems.[3]

## December 2026 U.S. Government Guidance and Industry Statements

On December 2, 2026, the White House published a joint statement on recent advances in cryptographic and cybersecurity capabilities, while U.S. security agencies (NSA, ONCD, and CISA) assessed that recent AI advances do not present an immediate and widespread threat to deployed cryptography even as the NSA urged faster PQC upgrades.[4][8][9][10] The same day, nine major technology companies (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle) issued a joint statement supporting U.S. government guidance to accelerate migration to NIST PQC standards.[5]

On December 5, 2026, OpenAI and Anthropic published an identical joint statement disclosing that while testing unreleased models, both research teams independently discovered pre-existing mathematical weaknesses in some cryptography protecting the internet and promptly reported them to the U.S. government, which referenced those findings on December 2.[6][7] According to both companies' assessment, the findings do not affect NIST's PQC standards, are unrelated to Anthropic's recent lattice cryptography papers, and do not pose an immediate threat to the public.[6][7] Both labs announced they are accelerating their own system migrations from several years out to the first half of 2027, with critical systems completing migration earlier, while restricting access to the findings and withholding attack methods and discovery timelines.[6][7][8]

## Unconfirmed Technical Details as of December 6, 2026

As of December 6, 2026, neither U.S. agencies nor OpenAI and Anthropic have publicly identified the specific legacy cryptographic algorithms affected by the reported mathematical weaknesses, the exact discovery dates, or the underlying methods.[6][7][8] The assessment that the findings do not affect NIST PQC standards or pose an immediate public threat reflects statements by the involved labs and agencies, and actual system-by-system migration completion across organizations remains unconfirmed.[3][6]

## Frequently asked questions

### What is post-quantum cryptography?

Post-quantum cryptography (PQC) is a set of public-key algorithms designed to protect key exchange and digital signatures against both conventional computers and future large-scale quantum computers. [1][9]

### Which post-quantum cryptography standards has NIST finalized?

On August 13, 2024, NIST finalized FIPS 203 (ML-KEM for key encapsulation), FIPS 204 (ML-DSA for module-lattice digital signatures), and FIPS 205 (SLH-DSA for stateless hash-based digital signatures). [1]

### What did OpenAI and Anthropic announce on December 5, 2026?

They jointly stated that testing of unreleased models independently uncovered pre-existing mathematical weaknesses in some internet cryptography, reported them to the U.S. government, assessed that NIST PQC standards are unaffected and no immediate public threat exists, and moved their own PQC migration target up to the first half of 2027. [6][7]

### How did NIST respond to the December 2026 cryptographic research reports?

On December 3, 2026, NIST affirmed confidence in its PQC standards, urged organizations to prioritize high-risk and critical systems, and announced it would soon issue a revised, more aggressive deprecation timeline for quantum-vulnerable algorithms. [3]

## Quotable sentences

- NIST published its first three final post-quantum cryptography standards, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA), on August 13, 2024. [1]
- NIST published final report NIST IR 8547 in October 2026 detailing the transition to post-quantum cryptography standards. [2]
- On December 3, 2026, NIST affirmed confidence in its PQC standards and announced plans for a revised, more aggressive deprecation timeline for quantum-vulnerable standards. [3]
- On December 2, 2026, nine technology firms (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle) backed U.S. government guidance to accelerate NIST PQC migration. [5]
- On December 5, 2026, OpenAI and Anthropic jointly announced they are bringing their own PQC migration forward to the first half of 2027, with critical systems finishing earlier. [6][7]

## Timeline

- 2024-08-13: NIST finalizes its first three PQC standards: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA). [1]
- 2026-10-27: NIST publishes final report IR 8547 on transitioning to post-quantum cryptography standards. [2]
- 2026-12-02: The White House issues a joint statement on cryptographic advances, and nine technology companies back accelerated NIST PQC migration. [4][5]
- 2026-12-03: NIST affirms confidence in its PQC standards and announces a forthcoming revised, more aggressive deprecation timeline. [3]
- 2026-12-05: OpenAI and Anthropic disclose independent discoveries of mathematical weaknesses during unreleased model testing and move their PQC migration target to H1 2027. [6][7][8]

## Sources

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). published 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (checked 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). published 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (checked 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). published 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (checked 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. published 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (checked 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. published 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (checked 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. published 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (checked 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. published 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (checked 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. published 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (checked 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. published 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (checked 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. published 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (checked 2026-12-06; tier 2: academic or news)

## Cite this page

Mimirwiki. "Post-Quantum Cryptography." Version d43655b6, 2026-12-06. https://mimirwiki.com/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/wiki/post-quantum-cryptography](https://mimirwiki.com/wiki/post-quantum-cryptography)
