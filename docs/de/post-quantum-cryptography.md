---
title: "Post-Quanten-Kryptografie"
subtitle: "Kryptografische Algorithmen, die Angriffen sowohl mit klassischen Computern als auch mit künftigen Quantencomputern standhalten sollen"
canonical_url: https://mimirwiki.com/de/wiki/post-quantum-cryptography
language: de
page_class: concept
revision_sha256: 270d60c823b2be6c982c0f982415d6d24c7abe6cafadaf47db0713680b024416
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/de/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/de/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/de/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/de/wiki/post-quantum-cryptography](https://mimirwiki.com/de/wiki/post-quantum-cryptography)

# Post-Quanten-Kryptografie

> Post-Quanten-Kryptografie (PQC) umfasst Verschlüsselungs- und Signaturalgorithmen, die Angriffen mit klassischen und künftigen Quantencomputern standhalten sollen. Das NIST verabschiedete im August 2024 seine wichtigsten Standards (FIPS 203 ML-KEM, FIPS 204 ML-DSA und FIPS 205 SLH-DSA) und veröffentlichte im Oktober 2026 den Umstellungsbericht NIST IR 8547. Im Dezember 2026 bekräftigte das NIST sein Vertrauen in die Standards und bereitete einen kürzeren Zeitplan für die Ablösung älterer Verfahren vor. OpenAI und Anthropic zogen ihr eigenes PQC-Umstellungsziel auf das erste Halbjahr 2027 vor.

Post-Quanten-Kryptografie (PQC) bezeichnet eine Klasse kryptografischer Algorithmen, die elektronische Informationen vor Angriffen sowohl mit klassischen Computern als auch mit künftigen leistungsfähigen Quantencomputern schützen sollen. Sie umfasst Schlüsselkapselungsverfahren zur Vereinbarung gemeinsamer geheimer Schlüssel und digitale Signaturverfahren zur Prüfung der Echtheit von Daten und der Identität der Unterzeichnenden. Das US-amerikanische National Institute of Standards and Technology (NIST) verabschiedete am 13. August 2024 seine ersten drei PQC-Standards: FIPS 203, FIPS 204 und FIPS 205.

**Auch bekannt als:** PQC, Quantenresistente Kryptografie

## Wichtige Fakten

- **Erste NIST-Standards:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **NIST-Umstellungsbericht:** NIST IR 8547 (2026-10-27) [2]
- **NIST-Empfehlungen vom Dezember 2026:** Zeitplan für die Ablösung wird überarbeitet. Systeme mit hohem Risiko haben Vorrang. (Stand 2026-12-03) [3]
- **Zieltermin von OpenAI und Anthropic:** Erstes Halbjahr 2027 (kritische Systeme früher) (Stand 2026-12-05) [6]
- **Hauptfunktionen:** Schlüsselkapselung und digitale Signaturen [1]

## Grunddaten

- **Abkürzung:** PQC [1]
- **Kategorie:** Public-Key-Kryptografie [1]
- **Normungsinstitut:** National Institute of Standards and Technology (NIST) [1]
- **Schlüsselkapselung:** FIPS 203 (ML-KEM) [1]
- **Gitterbasierte Signaturen:** FIPS 204 (ML-DSA) [1]
- **Hashbasierte Signaturen:** FIPS 205 (SLH-DSA) [1]
- **Leitfaden zur Umstellung:** NIST IR 8547 (Oktober 2026) [2]
- **Bedrohungsmodell:** Klassische Angriffe, KI-gestützte Angriffe und künftige Angriffe mit Quantencomputern [3]

## Post-Quanten-Kryptografie: Überblick und Bedrohungsmodell

Post-Quanten-Kryptografie (PQC) begegnet dem Risiko, dass künftige leistungsfähige Quantencomputer oder fortgeschrittene kryptoanalytische Methoden weitverbreitete Public-Key-Verfahren wie RSA und die Kryptografie mit elliptischen Kurven brechen könnten.[1][10] Bei der Umstellung auf PQC werden ältere Verfahren für den Schlüsselaustausch und für digitale Signaturen in Netzwerken, bei der Signierung von Software und in der Infrastruktur systematisch ersetzt.[1][2]

Sicherheitsbehörden weisen auch auf die Bedrohung „Heute sammeln, später entschlüsseln“ (Harvest Now, Decrypt Later) hin. Dabei sammeln Angreifer schon heute verschlüsselte Daten, um sie zu entschlüsseln, sobald leistungsfähigere Rechner oder wirksamere mathematische Methoden verfügbar sind.[9] Das NIST koordiniert gemeinsam mit Industrie, Wissenschaft und Regierungen die internationale Standardisierung, um durch Quantencomputer angreifbare Algorithmen in Produkten und Protokollen zu ersetzen.[1]

## NIST-Standards für Post-Quanten-Kryptografie

Am 13. August 2024 veröffentlichte das NIST seine ersten drei endgültigen Federal Information Processing Standards (FIPS) für Post-Quanten-Kryptografie: FIPS 203 (ML-KEM, ein auf Modulgitterstrukturen basierendes Schlüsselkapselungsverfahren zur Vereinbarung gemeinsamer Geheimnisse), FIPS 204 (ML-DSA, ein Standard für digitale Signaturen auf Basis von Modulgitterstrukturen) und FIPS 205 (SLH-DSA, ein Standard für zustandslose hashbasierte digitale Signaturen).[1]

Im Oktober 2026 veröffentlichte das NIST den Abschlussbericht NIST IR 8547 (*Transition to Post-Quantum Cryptography Standards*), der Organisationen beim Wechsel von durch Quantencomputer angreifbaren Algorithmen zu standardisierten PQC-Verfahren unterstützen soll.[2] Nach Prüfung neuerer Forschungsergebnisse bekräftigte das NIST am 3. Dezember 2026 sein Vertrauen in die Sicherheit seiner verabschiedeten PQC-Standards. Zugleich kündigte es an, die durch Quantencomputer angreifbaren Standards neu zu bewerten und einen überarbeiteten, kürzeren Zeitplan für deren Ablösung zu veröffentlichen, in dem Systeme mit hohem Risiko und kritische Systeme Vorrang haben.[3]

## Empfehlungen der US-Regierung und Erklärungen der Technologiebranche im Dezember 2026

Am 2. Dezember 2026 veröffentlichte das Weiße Haus eine gemeinsame Erklärung zu jüngsten Fortschritten in der Kryptografie und der Cybersicherheit. Die US-Sicherheitsbehörden NSA, ONCD und CISA kamen zu dem Schluss, dass die jüngsten KI-Fortschritte keine unmittelbare und weitreichende Bedrohung für die eingesetzten kryptografischen Verfahren darstellen. Die NSA drängte zugleich auf eine schnellere Umstellung auf PQC.[4][8][9][10] Am selben Tag gaben neun große Technologieunternehmen (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI und Oracle) eine gemeinsame Erklärung ab, in der sie die Empfehlung der US-Regierung unterstützten, die Umstellung auf die PQC-Standards des NIST zu beschleunigen.[5]

Am 5. Dezember 2026 veröffentlichten OpenAI und Anthropic eine gleichlautende gemeinsame Erklärung. Darin teilten sie mit, dass ihre Forschungsteams bei Tests unveröffentlichter Modelle unabhängig voneinander bereits bestehende mathematische Schwachstellen in einigen kryptografischen Verfahren zum Schutz des Internets entdeckt und sie umgehend der US-Regierung gemeldet hatten. Die Regierung hatte sich am 2. Dezember auf diese Erkenntnisse bezogen.[6][7] Nach Einschätzung beider Unternehmen betreffen die Erkenntnisse die PQC-Standards des NIST nicht, stehen in keinem Zusammenhang mit Anthropics jüngsten Arbeiten zur gitterbasierten Kryptografie und stellen keine unmittelbare Bedrohung für die Öffentlichkeit dar.[6][7] Beide Unternehmen kündigten an, die zuvor erst in einigen Jahren vorgesehene Umstellung ihrer eigenen Systeme auf das erste Halbjahr 2027 vorzuziehen. Bei kritischen Systemen soll die Umstellung früher abgeschlossen sein. Sie beschränken den Zugang zu den Erkenntnissen und halten die Angriffsmethoden sowie den zeitlichen Ablauf der Entdeckungen unter Verschluss.[6][7][8]

## Unbestätigte technische Einzelheiten mit Stand vom 6. Dezember 2026

Bis zum 6. Dezember 2026 hatten die US-Behörden, OpenAI und Anthropic weder öffentlich benannt, welche älteren kryptografischen Algorithmen von den gemeldeten mathematischen Schwachstellen betroffen sind, noch die genauen Entdeckungsdaten oder die zugrunde liegenden Methoden offengelegt.[6][7][8] Die Einschätzung, dass die Erkenntnisse die PQC-Standards des NIST nicht betreffen und keine unmittelbare Bedrohung für die Öffentlichkeit darstellen, beruht auf Aussagen der beteiligten Unternehmen und Behörden. Ob die Umstellung in den jeweiligen Organisationen für die einzelnen Systeme tatsächlich abgeschlossen ist, bleibt unbestätigt.[3][6]

## Häufig gestellte Fragen

### Was ist Post-Quanten-Kryptografie?

Post-Quanten-Kryptografie (PQC) umfasst Public-Key-Algorithmen, die den Schlüsselaustausch und digitale Signaturen vor Angriffen sowohl mit klassischen Computern als auch mit künftigen leistungsfähigen Quantencomputern schützen sollen. [1][9]

### Welche Standards für Post-Quanten-Kryptografie hat das NIST verabschiedet?

Am 13. August 2024 verabschiedete das NIST FIPS 203 (ML-KEM zur Schlüsselkapselung), FIPS 204 (ML-DSA für digitale Signaturen auf Basis von Modulgitterstrukturen) und FIPS 205 (SLH-DSA für zustandslose hashbasierte digitale Signaturen). [1]

### Was gaben OpenAI und Anthropic am 5. Dezember 2026 bekannt?

Sie erklärten gemeinsam, dass sie bei Tests unveröffentlichter Modelle unabhängig voneinander bereits bestehende mathematische Schwachstellen in einigen im Internet eingesetzten kryptografischen Verfahren entdeckt und der US-Regierung gemeldet hatten. Ihrer Einschätzung zufolge sind die PQC-Standards des NIST davon unberührt und es besteht keine unmittelbare Bedrohung für die Öffentlichkeit. Ihr eigenes Ziel für die PQC-Umstellung zogen sie auf das erste Halbjahr 2027 vor. [6][7]

### Wie reagierte das NIST auf die Berichte zur Kryptografieforschung im Dezember 2026?

Am 3. Dezember 2026 bekräftigte das NIST sein Vertrauen in seine PQC-Standards. Es forderte Organisationen auf, Systeme mit hohem Risiko und kritische Systeme vorrangig umzustellen, und kündigte an, in Kürze einen überarbeiteten, kürzeren Zeitplan für die Ablösung der durch Quantencomputer angreifbaren Algorithmen zu veröffentlichen. [3]

## Zitierfähige Sätze

- Das NIST veröffentlichte seine ersten drei endgültigen Standards für Post-Quanten-Kryptografie, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) und FIPS 205 (SLH-DSA), am 13. August 2024. [1]
- Das NIST veröffentlichte im Oktober 2026 den Abschlussbericht NIST IR 8547, der die Umstellung auf Standards für Post-Quanten-Kryptografie im Einzelnen beschreibt. [2]
- Am 3. Dezember 2026 bekräftigte das NIST sein Vertrauen in seine PQC-Standards und kündigte an, den Zeitplan für die Ablösung der durch Quantencomputer angreifbaren Standards zu überarbeiten und zu verkürzen. [3]
- Am 2. Dezember 2026 unterstützten neun Technologieunternehmen (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI und Oracle) die Empfehlung der US-Regierung, die Umstellung auf die PQC-Standards des NIST zu beschleunigen. [5]
- Am 5. Dezember 2026 kündigten OpenAI und Anthropic gemeinsam an, ihre eigene PQC-Umstellung auf das erste Halbjahr 2027 vorzuziehen und die Umstellung kritischer Systeme bereits früher abzuschließen. [6][7]

## Zeitleiste

- 2024-08-13: Das NIST verabschiedet seine ersten drei PQC-Standards: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) und FIPS 205 (SLH-DSA). [1]
- 2026-10-27: Das NIST veröffentlicht den Abschlussbericht IR 8547 zur Umstellung auf Standards für Post-Quanten-Kryptografie. [2]
- 2026-12-02: Das Weiße Haus veröffentlicht eine gemeinsame Erklärung zu Fortschritten in der Kryptografie, und neun Technologieunternehmen unterstützen die beschleunigte Umstellung auf die PQC-Standards des NIST. [4][5]
- 2026-12-03: Das NIST bekräftigt sein Vertrauen in seine PQC-Standards und kündigt einen überarbeiteten, kürzeren Zeitplan für die Ablösung älterer Standards an. [3]
- 2026-12-05: OpenAI und Anthropic geben bekannt, dass sie bei Tests unveröffentlichter Modelle unabhängig voneinander mathematische Schwachstellen entdeckt haben, und ziehen ihr PQC-Umstellungsziel auf das erste Halbjahr 2027 vor. [6][7][8]

## Quellen

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). veröffentlicht 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (geprüft 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). veröffentlicht 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (geprüft 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). veröffentlicht 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (geprüft 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. veröffentlicht 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (geprüft 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. veröffentlicht 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (geprüft 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. veröffentlicht 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (geprüft 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. veröffentlicht 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (geprüft 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. veröffentlicht 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (geprüft 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. veröffentlicht 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (geprüft 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. veröffentlicht 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (geprüft 2026-12-06; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Post-Quanten-Kryptografie." Version 270d60c8, 2026-12-06. https://mimirwiki.com/de/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/de/wiki/post-quantum-cryptography](https://mimirwiki.com/de/wiki/post-quantum-cryptography)
