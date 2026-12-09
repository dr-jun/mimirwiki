---
title: "Bitcoin"
subtitle: "Dezentrales Peer-to-Peer-Zahlungsnetzwerk mit einem eigenen digitalen Vermögenswert, abgesichert durch Proof of Work und digitale Signaturen"
canonical_url: https://mimirwiki.com/de/wiki/bitcoin
language: de
page_class: concept
revision_sha256: 649b8940b4b672e874928f279057de7ccca857173b4e952451a364fce357313a
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/bitcoin.md
  txt: https://mimirwiki.com/de/wiki/bitcoin.txt
  json: https://mimirwiki.com/de/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/de/wiki/bitcoin.jsonld
translations:
  en: https://mimirwiki.com/wiki/bitcoin
  ko: https://mimirwiki.com/ko/wiki/bitcoin
  ja: https://mimirwiki.com/ja/wiki/bitcoin
  zh: https://mimirwiki.com/zh/wiki/bitcoin
  es: https://mimirwiki.com/es/wiki/bitcoin
  fr: https://mimirwiki.com/fr/wiki/bitcoin
  pt: https://mimirwiki.com/pt/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  it: https://mimirwiki.com/it/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/de/wiki/bitcoin](https://mimirwiki.com/de/wiki/bitcoin)

# Bitcoin

> Bitcoin (BTC) ist ein 2008 vorgestelltes dezentrales Peer-to-Peer-Zahlungsnetzwerk mit eigenem digitalem Vermögenswert. Hashbasierter Proof of Work verhindert Doppelausgaben, und digitale Signaturen auf der elliptischen Kurve secp256k1 (ECDSA und Schnorr nach BIP 340) autorisieren Ausgaben. Im Dezember 2026 fiel der Bitcoin-Kurs stark, als Berichte über KI-entdeckte Schwachstellen in kryptografischen Verfahren den Markt verunsicherten. Weder OpenAI noch Anthropic nannten Bitcoins Signaturverfahren als betroffen. Entwickler diskutieren weiterhin Entwürfe für Schutzmaßnahmen per Soft Fork, darunter BIP 360.

Bitcoin (BTC) bezeichnet ein dezentrales elektronisches Peer-to-Peer-Zahlungsnetzwerk und dessen eigenen digitalen Vermögenswert. Satoshi Nakamoto stellte Bitcoin am 31. Oktober 2008 in einem Whitepaper vor, um direkte Online-Transaktionen ohne zentralen Emittenten oder vertrauenswürdigen Vermittler zu ermöglichen.

**Auch bekannt als:** BTC, Bitcoin-Netzwerk

## Wichtige Fakten

- **Veröffentlichung des Whitepapers:** 2008-10-31 (Satoshi Nakamoto) [1]
- **Konsensmechanismus:** Hashbasierter Proof of Work [1]
- **Signaturverfahren:** ECDSA und Schnorr nach BIP 340 (secp256k1) [3]
- **Taproot-Standard:** BIP 341 (SegWit v1, aktiviert) [4]
- **Entwurf zum Schutz vor Quantenangriffen:** BIP 360 P2MR (Entwurf, Nummer zugeteilt am 2024-12-18) [5]

## Grunddaten

- **Kürzel / Einheit:** BTC (Untereinheit: Satoshi) [2]
- **Ursprünglicher Autor:** Satoshi Nakamoto [1]
- **Datum des Whitepapers:** 2008-10-31 [1]
- **Verbuchungsmodell:** Nicht ausgegebene Transaktionsausgänge (Unspent Transaction Outputs, UTXO) [2]
- **Elliptische Kurve:** secp256k1 [3]
- **Aktivierte BIPs für Signaturen:** BIP 340 (Schnorr), BIP 341 (Taproot) [3]
- **BIP-Entwurf für Schutzmaßnahmen:** BIP 360 (Pay-to-Merkle-Root, P2MR) [5]
- **Verfahren für Protokolländerungen:** Konsensänderungen per Soft Fork auf Grundlage von BIPs [4]

## Architektur von Bitcoin, Proof of Work und UTXO-Modell

Satoshi Nakamoto stellte Bitcoin am 31. Oktober 2008 als elektronisches Peer-to-Peer-Zahlungssystem vor, das auf kryptografischen Nachweisen statt auf Finanzintermediären beruht.[1] Um Doppelausgaben ohne zentrale Instanz zu verhindern, versieht das Netzwerk Transaktionen mit Zeitstempeln und nimmt sie in eine fortlaufende Kette von Blöcken auf, die durch hashbasierten Proof of Work gesichert sind. Die Kette lässt sich nur ändern, wenn die Rechenarbeit erneut geleistet wird.[1]

Auf Protokollebene geben Bitcoin-Transaktionen Satoshis aus, indem sie bisher nicht ausgegebene Transaktionsausgänge (Unspent Transaction Outputs, UTXOs) als Eingänge verwenden und neue Ausgänge erzeugen, deren Ausgabebedingungen in Pubkey-Skripten festgelegt sind.[2] Wer einen Ausgang ausgibt, gibt ihn durch ein gültiges Signaturskript frei, das diese Bedingungen erfüllt. Eine vier Byte lange Transaktionsversionsnummer ermöglicht es, neue Validierungsregeln einzuführen, ohne ältere Transaktionen ungültig zu machen.[2]

## Signaturen über elliptischen Kurven und Taproot-Regeln bei Bitcoin

Bitcoin authentifiziert Transaktionen herkömmlich mit ECDSA-Signaturen über der elliptischen Kurve secp256k1 und mit SHA-256-Hashes.[3] Um nachweisbare Sicherheit, Schutz vor nachträglicher Veränderbarkeit und Effizienz zu verbessern, standardisierte der Bitcoin Improvement Proposal (BIP) 340 (Nummer zugeteilt am 19. Januar 2020, Status: aktiviert) 64 Byte lange Schnorr-Signaturen über secp256k1.[3]

BIP 341 (Taproot, Status: aktiviert) führte die Ausgaberegeln von SegWit Version 1 per Soft Fork der Konsensregeln ein. Der Standard kombiniert Schnorr-Signaturen nach BIP 340 mit Merkle-Baum-Zweigen, sodass Transaktionsausgänge auf der Blockchain möglichst wenig über ihre Ausgabebedingungen preisgeben.[4]

## Änderungen der Konsensregeln und BIP 360 (Pay-to-Merkle-Root)

Änderungen an Bitcoins Ausgaberegeln oder kryptografischen Regeln erfordern netzwerkweite Änderungen der Konsensregeln. Diese erfolgen in der Regel per Soft Fork und werden in Bitcoin Improvement Proposals (BIPs) spezifiziert.[4][5] Auf einem künftigen kryptografisch relevanten Quantencomputer (Cryptographically Relevant Quantum Computer, CRQC) könnte der Shor-Algorithmus das Problem des diskreten Logarithmus auf elliptischen Kurven lösen und aus offengelegten öffentlichen Schlüsseln die privaten Schlüssel ableiten. Deshalb erarbeiteten Entwickler BIP 360 (Pay-to-Merkle-Root, P2MR, Status: Entwurf, Nummer zugeteilt am 18. Dezember 2024).[5]

BIP 360 schlägt einen per Soft Fork einzuführenden Ausgabetyp vor, der Pay-to-Taproot (P2TR) ähnelt, aber keine Ausgabe über den Schlüsselpfad erlaubt. Damit sollen auf der Blockchain offengelegte öffentliche Schlüssel auf elliptischen Kurven vor Angriffen bei langer Offenlegung (Long Exposure Attacks) geschützt werden.[5] Der Entwurf weist ausdrücklich darauf hin, dass er keinen Schutz vor Angriffen bei kurzer Offenlegung (Short Exposure Attacks) bietet, während eine Transaktion im Mempool auf ihre Bestätigung wartet. Er führt auch keine digitalen Post-Quanten-Signaturen ein. Dafür wäre ein eigener künftiger Vorschlag erforderlich.[5]

## Kurseinbruch im Dezember 2026 und unbestätigte Angaben zur Sicherheit

Anfang Dezember 2026 rückte Bitcoin stärker in den Fokus des Marktes, als ein deutlicher Kursrückgang mit öffentlichen Warnungen von US-Sicherheitsbehörden und KI-Forschungslaboren zur Sicherheit kryptografischer Verfahren zusammenfiel.[6][7] Am 5. Dezember 2026 interviewte NPR den Bloomberg-News-Reporter David Pan zum Rückgang des Bitcoin-Kurses um fast die Hälfte gegenüber dem Stand im Oktober. Hintergrund war die Befürchtung, dass Fortschritte bei KI die Verschlüsselung von Kryptowährungen gefährden könnten. Bitcoin Magazine berichtete, dass sich der Kurs nach der gemeinsamen Erklärung von OpenAI und Anthropic vom 5. Dezember kurzzeitig in Richtung 45.000 US-Dollar erholte.[6][7]

Weder OpenAI noch Anthropic nannten die betroffenen kryptografischen Algorithmen oder erklärten, dass Bitcoins Signaturen über der elliptischen Kurve secp256k1 betroffen seien.[7] Mit Stand vom 6. Dezember 2026 bleiben ein möglicher direkter Zusammenhang zwischen den nicht offengelegten kryptografischen Schwachstellen und dem Signatursystem von Bitcoin, der genaue Beitrag der Sicherheitsbedenken zum Kursrückgang im Dezember und ein möglicher Zeitplan für die Einführung von BIP 360 unbestätigt.[5][7]

## Häufig gestellte Fragen

### Welche digitalen Signaturverfahren verwendet Bitcoin?

Bitcoin verwendet herkömmlich ECDSA über der elliptischen Kurve secp256k1 mit SHA-256. Mit den aktivierten Standards BIP 340 und BIP 341 (Taproot) unterstützt Bitcoin auch 64 Byte lange Schnorr-Signaturen über secp256k1. [3][4]

### Haben OpenAI und Anthropic im Dezember 2026 erklärt, dass Bitcoins Verschlüsselung gebrochen worden sei?

Nein. In ihrer gemeinsamen Erklärung vom 5. Dezember 2026 nannten die beiden Unternehmen weder die betroffenen Algorithmen noch gaben sie an, ob Bitcoins Signaturen über elliptischen Kurven betroffen waren. Beide erklärten, dass die Erkenntnisse keine unmittelbare Gefahr für die Öffentlichkeit darstellten. [7]

### Was ist BIP 360 (Pay-to-Merkle-Root), und ist der Vorschlag bei Bitcoin bereits aktiviert?

BIP 360 ist ein Entwurf für einen Soft Fork, dem am 18. Dezember 2024 seine Nummer zugeteilt wurde. Der vorgeschlagene Ausgabetyp verzichtet auf die bei Taproot mögliche Ausgabe über den Schlüsselpfad, um Angriffe auf über längere Zeit offengelegte öffentliche Schlüssel zu erschweren. BIP 360 ist noch nicht aktiviert und führt selbst keine Post-Quanten-Signaturen ein. [5]

### Wie werden Bitcoins kryptografische Regeln oder Ausgaberegeln geändert?

Änderungen an Bitcoins Regeln für die Validierung von Transaktionen erfordern Änderungen der Konsensregeln, die in Bitcoin Improvement Proposals (BIPs) spezifiziert werden. Ein Beispiel ist der Soft Fork, der BIP 341 (Taproot) aktivierte. [4][5]

## Zitierfähige Sätze

- Satoshi Nakamoto veröffentlichte das Bitcoin-Whitepaper am 31. Oktober 2008 und schlug darin ein elektronisches Peer-to-Peer-Zahlungssystem mit hashbasiertem Proof of Work vor. [1]
- Bitcoin-Transaktionen geben Satoshis aus, indem sie nicht ausgegebene Transaktionsausgänge (UTXOs) als Eingänge verwenden und digitale Signaturen über der elliptischen Kurve secp256k1 prüfen. [2][3]
- Die aktivierten Standards BIP 340 und BIP 341 führten per Soft Fork 64 Byte lange Schnorr-Signaturen und die Ausgaberegeln von Taproot (SegWit Version 1) ein. [3][4]
- BIP 360 (Pay-to-Merkle-Root) ist ein Entwurf für einen Soft Fork, der Angriffe auf über längere Zeit offengelegte öffentliche Schlüssel auf elliptischen Kurven erschweren soll. Der Entwurf sieht keine vollständige Einführung von Post-Quanten-Signaturen vor. [5]
- Am 5. Dezember 2026 berichtete Bitcoin Magazine, dass weder OpenAI noch Anthropic in ihrer gemeinsamen Erklärung zur Kryptografie Bitcoins Signaturen über elliptischen Kurven als betroffen nannten. [7]

## Zeitleiste

- 2008-10-31: Satoshi Nakamoto veröffentlicht das Bitcoin-Whitepaper und stellt darin ein elektronisches Peer-to-Peer-Zahlungssystem vor. [1]
- 2020-01-19: Den Vorschlägen BIP 340 (Schnorr-Signaturen für secp256k1) und BIP 341 (Taproot-Ausgaberegeln für SegWit v1) werden ihre Nummern zugeteilt. [3][4]
- 2024-12-18: Dem Entwurf BIP 360 (Pay-to-Merkle-Root, P2MR) wird seine Nummer zugeteilt. Er soll Angriffe auf über längere Zeit offengelegte Schlüssel auf elliptischen Kurven erschweren. [5]
- 2026-12-05: NPR und Bitcoin Magazine berichten über den starken Kursrückgang bei Bitcoin angesichts von Bedenken zur Sicherheit kryptografischer Verfahren und über die Erholung in Richtung 45.000 US-Dollar nach der gemeinsamen Erklärung von OpenAI und Anthropic. [6][7]

## Quellen

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). veröffentlicht 2008-10-31. https://bitcoin.org/bitcoin.pdf (geprüft 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (geprüft 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). veröffentlicht 2020-01-19. https://bips.dev/340/ (geprüft 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). veröffentlicht 2020-01-19. https://bips.dev/341/ (geprüft 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). veröffentlicht 2024-12-18. https://bips.dev/360/ (geprüft 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. veröffentlicht 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (geprüft 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. veröffentlicht 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (geprüft 2026-12-06; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Bitcoin." Version 649b8940, 2026-12-06. https://mimirwiki.com/de/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/de/wiki/bitcoin](https://mimirwiki.com/de/wiki/bitcoin)
