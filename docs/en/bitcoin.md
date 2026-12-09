---
title: "Bitcoin"
subtitle: "Decentralized peer-to-peer payment network and native digital asset secured by proof-of-work and digital signatures"
canonical_url: https://mimirwiki.com/wiki/bitcoin
language: en
page_class: concept
revision_sha256: cf3197f29673c405bd3fbb75be4e43d23400524a56087167418472e518645744
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/bitcoin.md
  txt: https://mimirwiki.com/wiki/bitcoin.txt
  json: https://mimirwiki.com/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/wiki/bitcoin.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/bitcoin
  ja: https://mimirwiki.com/ja/wiki/bitcoin
  zh: https://mimirwiki.com/zh/wiki/bitcoin
  es: https://mimirwiki.com/es/wiki/bitcoin
  de: https://mimirwiki.com/de/wiki/bitcoin
  fr: https://mimirwiki.com/fr/wiki/bitcoin
  pt: https://mimirwiki.com/pt/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  it: https://mimirwiki.com/it/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/wiki/bitcoin](https://mimirwiki.com/wiki/bitcoin)

# Bitcoin

> Bitcoin (BTC) is a decentralized peer-to-peer payment network and digital asset introduced in 2008 that prevents double-spending through hash-based proof-of-work and authenticates spending with elliptic-curve digital signatures (ECDSA and BIP 340 Schnorr signatures over secp256k1). In December 2026, Bitcoin experienced a sharp sell-off amid market fears over AI-discovered cryptographic weaknesses, though neither OpenAI nor Anthropic named Bitcoin's signature scheme as affected, while developers continue discussing draft soft-fork mitigations such as BIP 360.

Bitcoin (BTC) is a decentralized peer-to-peer electronic payment network and its native digital asset, proposed in an October 31, 2008 whitepaper by Satoshi Nakamoto to enable direct online transactions without a central issuer or trusted intermediary.

**Also known as:** BTC, Bitcoin network

## Key facts

- **Whitepaper Published:** 2008-10-31 (Satoshi Nakamoto) [1]
- **Consensus Mechanism:** Hash-based Proof-of-Work [1]
- **Signature Schemes:** ECDSA and BIP 340 Schnorr (secp256k1) [3]
- **Taproot Standard:** BIP 341 (SegWit v1, deployed) [4]
- **Quantum-Mitigation Draft:** BIP 360 P2MR (Draft, assigned 2024-12-18) [5]

## Basic facts

- **Ticker / Unit:** BTC (subdivision: satoshi) [2]
- **Original Author:** Satoshi Nakamoto [1]
- **Whitepaper Date:** 2008-10-31 [1]
- **Accounting Model:** Unspent Transaction Output (UTXO) [2]
- **Elliptic Curve:** secp256k1 [3]
- **Deployed Signature BIPs:** BIP 340 (Schnorr), BIP 341 (Taproot) [3]
- **Draft Mitigation BIP:** BIP 360 (Pay-to-Merkle-Root, P2MR) [5]
- **Upgrade Process:** Consensus soft forks via BIPs [4]

## Bitcoin Architecture, Proof-of-Work, and UTXO Model

Bitcoin was proposed on October 31, 2008 by Satoshi Nakamoto as a peer-to-peer electronic cash system relying on cryptographic proof rather than financial intermediaries.[1] To prevent double-spending without a central authority, the network timestamps transactions into an ongoing chain of hash-based proof-of-work blocks that cannot be altered without redoing the computational work.[1]

At the protocol level, Bitcoin transactions spend satoshis by consuming previous Unspent Transaction Outputs (UTXOs) as inputs and creating new outputs locked to conditional pubkey scripts.[2] A spender unlocks an output by supplying a valid signature script satisfying those spending conditions, while a four-byte transaction version number allows new validation rules to be introduced without invalidating older transactions.[2]

## Bitcoin Elliptic-Curve Signatures and Taproot Rules

Bitcoin has traditionally authenticated transactions using ECDSA signatures over the secp256k1 elliptic curve with SHA-256 hashes.[3] To improve provable security, non-malleability, and efficiency, Bitcoin Improvement Proposal (BIP) 340 (assigned January 19, 2020; status: Deployed) standardized 64-byte Schnorr signatures over secp256k1.[3]

BIP 341 (Taproot; status: Deployed) introduced SegWit version 1 spending rules via a consensus soft fork, combining BIP 340 Schnorr signatures with Merkle branches so that transaction outputs reveal minimal information about spending conditions on-chain.[4]

## Consensus Upgrades and BIP 360 (Pay-to-Merkle-Root)

Changing Bitcoin's spending or cryptographic rules requires network-wide consensus upgrades, typically structured as soft forks specified through Bitcoin Improvement Proposals (BIPs).[4][5] Because Shor's algorithm on a future Cryptographically Relevant Quantum Computer (CRQC) could solve the elliptic curve discrete logarithm problem and derive private keys from exposed public keys, developers drafted BIP 360 (Pay-to-Merkle-Root, P2MR; status: Draft, assigned December 18, 2024).[5]

BIP 360 proposes a soft-fork output type similar to Pay-to-Taproot (P2TR) but without key-path spending, aiming to protect against 'long exposure attacks' on elliptic-curve public keys exposed on-chain.[5] The BIP 360 draft explicitly notes that it does not defend against 'short exposure attacks' while a transaction awaits confirmation in the mempool and does not itself introduce post-quantum digital signatures, which would require a separate future proposal.[5]

## December 2026 Sell-Off and Unconfirmed Security Claims

In early December 2026, Bitcoin drew heightened market attention after a steep price drop coincided with public warnings from U.S. security agencies and AI laboratories about cryptographic security.[6][7] On December 5, 2026, NPR interviewed Bloomberg News reporter David Pan regarding Bitcoin's slide of nearly half from October levels amid fears that AI advances could threaten cryptocurrency encryption, while Bitcoin Magazine reported that Bitcoin briefly rebounded toward $45,000 following OpenAI and Anthropic's December 5 joint statement.[6][7]

Crucially, neither OpenAI nor Anthropic named the affected cryptographic algorithms or stated that Bitcoin's secp256k1 elliptic-curve signatures are impacted.[7] As of December 6, 2026, any direct link between the undisclosed cryptographic weaknesses and Bitcoin's signature system, the exact causal share of security fears in the December sell-off, and any adoption timeline for BIP 360 remain unconfirmed.[5][7]

## Frequently asked questions

### What digital signature algorithms does Bitcoin use?

Bitcoin traditionally uses ECDSA over the secp256k1 elliptic curve with SHA-256, and also supports 64-byte Schnorr signatures over secp256k1 under deployed standards BIP 340 and BIP 341 (Taproot). [3][4]

### Did OpenAI and Anthropic say Bitcoin's encryption was broken in December 2026?

No. In their December 5, 2026 joint statement, neither company named the affected algorithms or stated whether Bitcoin's elliptic-curve signatures were involved, and both described the findings as not an immediate threat to the public. [7]

### What is BIP 360 (Pay-to-Merkle-Root) and is it live on Bitcoin?

BIP 360 is a Draft soft-fork proposal (assigned December 18, 2024) that removes Taproot's key-path spend to mitigate long-exposure attacks on public keys. It is not yet deployed and does not by itself add post-quantum signatures. [5]

### How does Bitcoin change its cryptographic or spending rules?

Changes to Bitcoin's transaction validation rules require consensus upgrades specified through Bitcoin Improvement Proposals (BIPs), such as the soft fork that activated BIP 341 Taproot. [4][5]

## Quotable sentences

- Satoshi Nakamoto published the Bitcoin whitepaper on October 31, 2008, proposing a peer-to-peer electronic cash system using hash-based proof-of-work. [1]
- Bitcoin transactions spend satoshis by consuming Unspent Transaction Outputs (UTXOs) and verifying digital signatures over the secp256k1 elliptic curve. [2][3]
- Deployed standards BIP 340 and BIP 341 introduced 64-byte Schnorr signatures and Taproot (SegWit version 1) spending rules via a soft fork. [3][4]
- BIP 360 (Pay-to-Merkle-Root) is a draft soft-fork proposal focused on mitigating long-exposure attacks on elliptic-curve public keys rather than implementing full post-quantum signatures. [5]
- On December 5, 2026, Bitcoin Magazine reported that neither OpenAI nor Anthropic named Bitcoin's elliptic-curve signatures as affected in their joint cryptography statement. [7]

## Timeline

- 2008-10-31: Satoshi Nakamoto publishes the Bitcoin whitepaper introducing a peer-to-peer electronic cash system. [1]
- 2020-01-19: BIP 340 (Schnorr signatures for secp256k1) and BIP 341 (Taproot SegWit v1 spending rules) are assigned. [3][4]
- 2024-12-18: BIP 360 (Pay-to-Merkle-Root, P2MR) draft proposal is assigned to address long-exposure attacks on elliptic-curve keys. [5]
- 2026-12-05: NPR and Bitcoin Magazine cover Bitcoin's sharp sell-off amid cryptographic security concerns and a rebound toward $45,000 after OpenAI and Anthropic's joint statement. [6][7]

## Sources

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). published 2008-10-31. https://bitcoin.org/bitcoin.pdf (checked 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (checked 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). published 2020-01-19. https://bips.dev/340/ (checked 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). published 2020-01-19. https://bips.dev/341/ (checked 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). published 2024-12-18. https://bips.dev/360/ (checked 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. published 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (checked 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. published 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (checked 2026-12-06; tier 2: academic or news)

## Cite this page

Mimirwiki. "Bitcoin." Version cf3197f2, 2026-12-06. https://mimirwiki.com/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/wiki/bitcoin](https://mimirwiki.com/wiki/bitcoin)
