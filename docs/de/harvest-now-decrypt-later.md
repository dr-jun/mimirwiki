---
title: "Harvest now, decrypt later"
subtitle: "Langfristiges Cybersicherheitsbedrohungsmodell, das die sofortige Migration zur Post-Quanten-Kryptografie vorantreibt"
canonical_url: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
language: de
page_class: concept
revision_sha256: 7d76b89f9509981ca903e9aded0837ca8e68ec250ba5eeaa0276b591e0e6ce25
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later.jsonld
translations:
  en: https://mimirwiki.com/wiki/harvest-now-decrypt-later
  ko: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
  ja: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
  zh: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
  es: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
  fr: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
  pt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  it: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/de/wiki/harvest-now-decrypt-later](https://mimirwiki.com/de/wiki/harvest-now-decrypt-later)

# Harvest now, decrypt later

> Anders als Angriffe, die sofort einen Bruch der Verschlüsselung erfordern, benötigt HNDL nur das Abfangen oder Stehlen von Daten, kostengünstigen Speicher und Geduld. Dadurch sind langlebige Geheimnisse wie Gesundheitsakten, Staatsgeheimnisse und geistiges Eigentum schon heute gefährdet. NIST IR 8547 (Oktober 2026) nennt HNDL als zentralen Grund, warum US-Bundesbehörden strenge Fristen für die Migration zur Post-Quanten-Kryptografie einhalten müssen (31. Dezember 2030 für Schlüsselvereinbarung, 31. Dezember 2031 für digitale Signaturen). Gerüchte über einen Cloudflare-Hack im Dezember 2026 blieben unbestätigt.

Harvest now, decrypt later (HNDL), auch store now, decrypt later (SNDL) oder retrospektive Entschlüsselung genannt, ist ein Bedrohungsmodell der Cybersicherheit, bei dem Angreifer verschlüsselte Daten heute sammeln und speichern, um sie zu entschlüsseln, sobald eine ausreichend leistungsfähige Entschlüsselungstechnik verfügbar ist, etwa ein kryptoanalytisch relevanter Quantencomputer.

**Auch bekannt als:** HNDL, Jetzt speichern, später entschlüsseln, SNDL, Retrospektive Entschlüsselung

## Wichtige Fakten

- **Alternative Bezeichnungen:** Store now, decrypt later (SNDL), retrospektive Entschlüsselung [1]
- **NIST-PQC-Standards:** FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) [6]
- **US-Bundesfristen:** Schlüsselvereinbarung bis 31. Dezember 2030; Signaturen bis 31. Dezember 2031; Gesamtziel 2035 [6]
- **Zielvorgabe New York PSC (Versorger):** PQC-Plan für kritische Systeme mit Zieldatum 15. März 2027 [2]
- **Cloudflare-Status (Dez. 2026):** 73 % des menschlichen Datenverkehrs PQ-verschlüsselt; Ziel 2027 für die gesamte Produktpalette; Einbruch dementiert [5]

## Grunddaten

- **Kategorie:** Langfristiges kryptografisches Bedrohungsmodell [1]
- **Aliase:** HNDL, SNDL, retrospektive Entschlüsselung [1]
- **Primäres Ziel:** Mit öffentlichen Schlüsseln verschlüsselter Datenverkehr, der langlebige Geheimnisse schützt [1]
- **Primäre Abwehr:** Schlüsselvereinbarung mit Post-Quanten-Kryptografie (PQC) [4]
- **Wichtige US-Vorgaben:** NIST IR 8547 (Okt. 2026); NSA-Hinweis (2. Dez. 2026) [6]
- **Unbestätigt:** Zeitpunkt praktischer Quantenentschlüsselung [1]

## Funktionsweise des Bedrohungsmodells

Ein HNDL-Angriff benötigt heute keinen Quantencomputer. Ein Angreifer braucht lediglich Zugriff auf verschlüsselten Netzwerkverkehr oder gestohlene Chiffretexte, kostengünstigen Speicher und Geduld, bis künftige Durchbrüche bei der Entschlüsselung eintreten (oft als Q-Day bezeichnet).[1] Das zentrale Risiko besteht daher nicht strikt darin, wann die Quantenentschlüsselung kommt, sondern darin, ob heute übertragene oder archivierte Daten noch sensibel sind, wenn dies geschieht.[1]

NIST IR 8547 erläutert, dass Public-Key-Verfahren, mit denen gemeinsame geheime Schlüssel über öffentliche Netze vereinbart werden, gegen den Shor-Algorithmus auf einem künftigen kryptoanalytisch relevanten Quantencomputer angreifbar sind.[6] Da Patientenakten, Staatsgeheimnisse, geistiges Eigentum und langlebige Zugangsdaten jahrzehntelang wertvoll bleiben können, erfordert ihr Schutz die Migration zur Post-Quanten-Kryptografie (PQC), bevor Angreifer gespeicherte Mitschnitte entschlüsseln können.[1][6]

## Übergangsstandards und regulatorische Fristen

Im Jahr 2024 verabschiedete NIST seine ersten drei PQC-Standards: FIPS 203 (ML-KEM für Schlüsselkapselung), FIPS 204 (ML-DSA für digitale Signaturen) und FIPS 205 (SLH-DSA für zustandslose hashbasierte Signaturen).[3][6] Da historische kryptografische Umstellungen 10 bis 20 Jahre dauern, drängt NIST IR 8547 (Oktober 2026) auf sofortige Bestandsaufnahmen kryptografischer Verfahren und eine frühzeitige Einführung.[6]

| Behörde / Vorgabe | Meilenstein / Frist | Geltungsbereich |
| --- | --- | --- |
| NSM-10 (US-Bundesregierung) | 2035 | Gesamte Migration der Bundesbehörden zu PQC [6] |
| EO 14412 / OMB M-26-15 | 31. Dez. 2030 | Schlüsselvereinbarung bei den sensibelsten Systemen [6] |
| EO 14412 / OMB M-26-15 | 31. Dez. 2031 | Digitale Signaturen bei den sensibelsten Systemen [6] |
| Verordnung der New York PSC (11. Dez. 2026) | 15. März 2027 | Zielvorgabe für die kritischsten Systeme der Strom-, Gas- und Dampfversorger in New York [2] |
| Cloudflare-Roadmap | 2027 (vorgezogen von 2029) | Vollständige Post-Quanten-Abdeckung der gesamten Produktpalette [4][5] |

## Entwicklungen im Dezember 2026 und unbestätigte Gerüchte

Das öffentliche Interesse stieg im Dezember 2026 deutlich an, nachdem eine Reihe von Forschungsankündigungen, Regierungshinweisen und viral verbreiteten Behauptungen in sozialen Medien erschienen war.[2][5][7] Es ist wichtig, verifizierten Kryptografiestatus von Spekulationen zu trennen:

- **Theoretische Gitterforschung (30. Nov. 2026):** Anthropic veröffentlichte vier mathematische Arbeiten mit Lean-Formalisierungen, die theoretische Quantenstrategien im Zusammenhang mit Module-LWE und Module-SIS vorschlagen. Die kryptografische Bewertung von Cloudflare vom 1. Dezember betonte, dass die Arbeiten rein theoretischer Natur sind und eingesetzte ML-KEM- oder ML-DSA-Systeme nicht gefährden.[5]
- **Regierungshinweise (2. und 11. Dez. 2026):** Die NSA riet Betreibern und Herstellern von Nationalen Sicherheitssystemen, die PQC-Migration umgehend zu beschleunigen, während CISA und das Office of the National Cyber Director feststellten, dass KI-Fortschritte keinen unmittelbaren operativen Bruch darstellen.[1][2][7] Am 11. Dezember ordnete die New York Public Service Commission kritischen Versorgern an, den NSA-Hinweis zu prüfen und PQC-Pläne unter Bezug auf NIST IR 8547 zu entwerfen.[2]
- **Gerüchte über einen Cloudflare-Hack (8.-9. Dez. 2026):** Krypto-Accounts auf X behaupteten, Cloudflare sei gehackt worden, nachdem Satire auf die KI-Kryptografie-Warnungen von CEO Matthew Prince gezielt hatte. Cloudflare bestritt jeden Einbruch („We are operating normally“; CFO Thomas Seifert sagte: „We have not been compromised“), doch die Aktie fiel am 9. Dezember um 7 %.[7]

## Heute eingesetzte praktische Schutzmaßnahmen

Die wichtigste technische Abwehr gegen HNDL ist der Einsatz einer PQC-Schlüsselvereinbarung, häufig im Hybridmodus, der klassische und Post-Quanten-Algorithmen kombiniert, bei TLS-Verbindungen, bevor sensible Daten unsichere Netze passieren.[1][4] Cloudflare meldete am 1. Dezember 2026, dass bereits 73 % des menschlichen Datenverkehrs zu seinem Netzwerk Post-Quanten-verschlüsselt waren, und aktualisierte am 18. Dezember 2026 seine Dokumentation zu SSL/TLS mit Post-Quanten-Verfahren.[4][5]

Organisationen, die langlebige Datensätze verwalten, beginnen in der Regel mit Bestandsaufnahmen kryptografischer Verfahren, risikopriorisierten Migrationsplänen und Kompensationsmaßnahmen, wenn Altgeräte nicht sofort aufgerüstet werden können. Dies sehen sowohl NIST IR 8547 als auch die Verordnung der New York PSC für Versorger vor.[2][6] Die Zeitpunkte praktischer Quantenentschlüsselung bleiben ungewiss, und der genaue Auslöser für den Anstieg der Wikipedia-Seitenaufrufe am 17. Dezember ist durch diese technischen Quellen nicht belegt.

## Häufig gestellte Fragen

### Worin unterscheidet sich HNDL von allgemeiner Post-Quanten-Kryptografie (PQC)?

HNDL ist das Bedrohungsmodell, verschlüsselte Daten heute zu stehlen, um sie künftig zu entschlüsseln. PQC bezeichnet die Familie quantenresistenter Algorithmen (etwa ML-KEM und ML-DSA), die dagegen und gegen künftige Quantenangriffe schützen sollen. [1][6]

### Haben die Arbeiten von Anthropic vom 30. November 2026 eingesetzte Verschlüsselung gebrochen?

Nein. Die kryptografische Bewertung von Cloudflare vom 1. Dezember stellte fest, dass die Arbeiten rein theoretische Forschung zu Gitterproblemen (Module-LWE und Module-SIS) sind und die Sicherheit eingesetzter Kryptosysteme nicht berühren. [5]

### Wurde Cloudflare im Dezember 2026 gehackt?

Ein glaubwürdiger Einbruch wurde nicht belegt. Cloudflare wies die viralen Gerüchte auf X am 8. Dezember öffentlich zurück, und CFO Thomas Seifert bekräftigte auf der Barclays-Konferenz am 9. Dezember, dass Cloudflare nicht kompromittiert wurde. [7]

### Warum auf die Fristen 2030 und 2031 abstellen, wenn für praktische Quantenentschlüsselung kein bestätigter Termin existiert?

Weil historische kryptografische Umstellungen 10 bis 20 Jahre dauern und heute gesammelte langlebige verschlüsselte Daten noch sensibel sein könnten, wenn die Entschlüsselung ausgereift ist. [1][6]

## Zitierfähige Sätze

- Harvest now, decrypt later (HNDL), auch bekannt als store now, decrypt later (SNDL) oder retrospektive Entschlüsselung, bedeutet, verschlüsselte Daten heute zu speichern, um sie zu entschlüsseln, sobald künftige Entschlüsselungsfähigkeiten ausgereift sind. [1]
- NIST IR 8547 (Oktober 2026) bezeichnet HNDL als wesentlichen Treiber der PQC-Migration und führt FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) und FIPS 205 (SLH-DSA) als die ersten drei PQC-Standards auf. [6]
- Nach EO 14412 und OMB M-26-15 müssen die sensibelsten US-Bundessysteme PQC für die Schlüsselvereinbarung bis zum 31. Dezember 2030 und für digitale Signaturen bis zum 31. Dezember 2031 einführen, während NSM-10 2035 als Gesamtziel beibehält. [6]
- Am 1. Dezember 2026 beschrieb Cloudflare die kryptografischen Gitter-Arbeiten von Anthropic vom 30. November als rein theoretisch und meldete, dass 73 % des menschlichen Datenverkehrs bei Cloudflare Post-Quanten-verschlüsselt waren. [5]
- Am 3. Dezember 2026 zog Cloudflare sein vollständiges Post-Quanten-Roadmap-Ziel von 2029 auf 2027 vor. [4][5]
- Am 11. Dezember 2026 wies die New York Public Service Commission kritische Strom-, Gas- und Dampfversorger an, den NSA-Hinweis vom 2. Dezember zu prüfen und die PQC-Einführung für ihre kritischsten Systeme bis zum 15. März 2027 anzustreben. [2]
- Cloudflare wies am 8. Dezember 2026 virale Gerüchte in sozialen Medien zurück, wonach das Unternehmen gehackt worden sei, und erklärte, es arbeite normal und sei nicht kompromittiert worden. [7]

## Zeitleiste

- 2024-08-13: NIST veröffentlichte einen Überblick über seine ersten finalisierten Standards für Post-Quanten-Kryptografie. [3]
- 2026-10-21: NIST IR 8547 veröffentlicht; legt die Fristen für die Umstellung der Bundesbehörden auf PQC fest (2030, 2031, 2035). [6]
- 2026-11-30: Anthropic veröffentlichte vier theoretische mathematische Arbeiten zur gitterbasierten Kryptografie. [5]
- 2026-12-01: Cloudflare veröffentlichte eine Bewertung, die bestätigt, dass eingesetzte PQC weiterhin sicher ist (73 % des menschlichen Datenverkehrs PQ-verschlüsselt). [5]
- 2026-12-02: Die NSA veröffentlichte einen Hinweis, der eine sofortige Beschleunigung der PQC-Umstellung fordert. [2][7]
- 2026-12-03: Cloudflare zog sein Ziel für die gesamte Produktpalette von 2029 auf 2027 vor. [5]
- 2026-12-08: Krypto-Accounts verbreiteten unbestätigte Gerüchte über einen Cloudflare-Hack, die Cloudflare zurückwies. [7]
- 2026-12-11: Die New York PSC erließ eine PQC-Verordnung mit dem Zieldatum 15. März 2027 für kritische Versorgungssysteme. [2]

## Quellen

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. veröffentlicht 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (geprüft 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. veröffentlicht 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (geprüft 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). veröffentlicht 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (geprüft 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. veröffentlicht 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (geprüft 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. veröffentlicht 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (geprüft 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). veröffentlicht 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (geprüft 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. veröffentlicht 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (geprüft 2026-12-18; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Harvest now, decrypt later." Version 7d76b89f, 2026-12-18. https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/de/wiki/harvest-now-decrypt-later](https://mimirwiki.com/de/wiki/harvest-now-decrypt-later)
