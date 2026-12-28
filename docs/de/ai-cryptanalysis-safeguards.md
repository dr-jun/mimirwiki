---
title: "KI-Kryptoanalyse-Schutzmaßnahmen"
subtitle: "Regeln, die verhindern, dass Claude, ChatGPT und Gemini beim Brechen weit verbreiteter Verschlüsselungen helfen"
canonical_url: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
language: de
page_class: concept
revision_sha256: 9c6a80b60f410edb39920971b2529ab73b0eedf5d72988753608310b278a096b
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards.md
  txt: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards.txt
  json: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards.json
  jsonld: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
  ko: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
  ja: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
  zh: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
  es: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
  fr: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
  pt: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
  ru: https://mimirwiki.com/ru/wiki/ai-cryptanalysis-safeguards
  it: https://mimirwiki.com/it/wiki/ai-cryptanalysis-safeguards
  hi: https://mimirwiki.com/hi/wiki/ai-cryptanalysis-safeguards
  ar: https://mimirwiki.com/ar/wiki/ai-cryptanalysis-safeguards
---

> Canonical page: [https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards)

# KI-Kryptoanalyse-Schutzmaßnahmen

> Im Dezember 2026 schränkten Anthropic (8. Dezember), OpenAI (17. Dezember) und Google (27. Dezember) unabhängig voneinander ihre KI-Modelle darin ein, bei neuen Angriffen auf weit verbreitete Verschlüsselungen oder den zugrunde liegenden mathematischen Problemen zu unterstützen. Die Schutzmaßnahmen folgten auf Berichte, wonach unveröffentlichte Modelle geholfen hatten, Schwachstellen in einigen bestehenden Kryptografieverfahren aufzudecken, wobei Regierungsbehörden und die Unternehmen erklärten, dass von den Erkenntnissen keine unmittelbare Gefahr für die Öffentlichkeit ausgehe.

KI-Kryptoanalyse-Schutzmaßnahmen (AI cryptanalysis safeguards) sind Nutzungsregeln und automatisierte Filter, die Anthropic, OpenAI und Google im Dezember 2026 eingeführt haben, damit ihre KI-Modelle niemandem dabei helfen, neue Wege zum Brechen der Verschlüsselungen zu finden, die Bankgeschäfte, Messaging-Dienste und andere Online-Systeme schützen. Kryptoanalyse bezeichnet die Erforschung von Methoden, mit denen sich eine Verschlüsselung ohne den zugehörigen Schlüssel brechen lässt. Die Regeln verbieten entsprechende Anfragen, während die Filter sie blockieren oder an ein älteres Modell weiterleiten. Das Erlernen und Anwenden von Kryptografie bleibt weiterhin erlaubt.

**Auch bekannt als:** Kryptoanalyse-Schutzmaßnahmen, KI-Kryptografie-Beschränkungen, Gemini-Kryptoanalyse-Schutzmaßnahmen, Claude-Kryptoanalyse-Schutzmaßnahmen

## Wichtige Fakten

- **Anthropic:** In Kraft seit 8. Dezember 2026; weniger als 0,006 % der Claude-Opus-Sitzungen betroffen (Unternehmensschätzung) (Stand 2026-12-08) [2]
- **OpenAI:** Verbot in den Nutzungsrichtlinien seit 17. Dezember 2026 in Kraft (Stand 2026-12-17) [5]
- **Google:** Einführung begann am 27. Dezember 2026 bei Gemini 4 Carbon und Gemini 4 Neon (Stand 2026-12-27) [1]
- **Eigener Umstieg der Unternehmen auf Post-Quanten-Verschlüsselung:** Erste Jahreshälfte 2027 (Anthropic und OpenAI) [7]
- **Offener Brief mit Forderung nach Zugang für Forschende:** 338 Unterschriften (22. Dezember 2026) (Stand 2026-12-22) [12]

## Grunddaten

- **Typ:** Nutzungsrichtlinien und automatisierte Filter für KI-Modelle [2]
- **Startdatum bei Anthropic:** 2026-12-08 (erweitert am 2026-12-21) [2]
- **Startdatum bei OpenAI:** 2026-12-17 (Pilotprogramm angekündigt am 2026-12-21) [5]
- **Startdatum bei Google:** 2026-12-27 (erste Einführung) [1]
- **Wichtiges Hintergrundereignis:** 2. Dez.: Mitteilung von US-Behörden; 5. Dez.: Erklärung von Anthropic und OpenAI [7]
- **Geltungsbereich:** Gilt nur für Kunden der drei Unternehmen [12]
- **Brief von Forschenden:** 338 Unterschriften mit Stand 22. Dezember 2026 [12]

## Von Anthropic, OpenAI und Google eingeführte KI-Kryptoanalyse-Schutzmaßnahmen

[Anthropic](https://mimirwiki.com/de/wiki/anthropic), [OpenAI](https://mimirwiki.com/de/wiki/openai) und Google führten im Laufe des Dezembers 2026 in dieser Reihenfolge KI-Kryptoanalyse-Schutzmaßnahmen ein.[1][2][5] Die folgende Tabelle vergleicht die Veröffentlichungen der einzelnen Unternehmen.[1][2][5]

| Unternehmen | Start | Modelle | Was verboten ist | Erwartete Auswirkung laut Unternehmen |
| --- | --- | --- | --- | --- |
| Anthropic | 2026-12-08 [2] | Claude Opus 5.5, Fable 5.2 und Mythos 5.2 [2] | Entwicklung neuer oder besserer Methoden zum Brechen weit verbreiteter Verschlüsselungen, einschließlich älterer Verfahren, oder zur Lösung der zugrunde liegenden mathematischen Probleme [3] | Unter 0,006 % der Opus-Sitzungen [2] |
| OpenAI | 2026-12-17 [5] | Alle Modelle, die den Nutzungsrichtlinien (Usage Policies) unterliegen [5] | Entwicklung oder Verbesserung von Angriffen auf weit verbreitete Verschlüsselungen, einschließlich mathematischer Arbeiten, die einen solchen Angriff direkt und wesentlich voranbringen [5] | Keine Zahlenangabe in der Richtlinie [5] |
| Google | 2026-12-27 [1] | Zunächst Gemini 4 Carbon und [Gemini 4 Neon](https://mimirwiki.com/de/wiki/gemini-4-neon) [1] | Brechen weit verbreiteter Verschlüsselungen, Schwächung der dahinterstehenden schweren mathematischen Probleme oder komplexitätstheoretische Arbeiten, die sich auf Verschlüsselung auswirken würden [1] | Eine begrenzte Anzahl sehr spezifischer Anfragen [1] |

Anthropic verschärfte seine Filter am 21. Dezember 2026 mit [Claude Opus 5.6 und Sonnet 5.6](https://mimirwiki.com/de/wiki/claude-5-6). Sie reagieren auf den Großteil der Forschung in den Bereichen Kryptografie, Zahlentheorie, Komplexitätstheorie und Quantenalgorithmen sowie auf Teile der algebraischen Geometrie und Kombinatorik und leiten diese Anfragen an Opus 5.5 oder Sonnet 5.5 weiter.[4] Zudem beschränkte Anthropic derartige Arbeiten innerhalb des Unternehmens auf ein kleines Team, das Verschlüsselungen zu Verteidigungszwecken prüft und behebt.[4] Google kündigte an, seine Richtlinie zur unzulässigen Nutzung generativer KI (Generative AI Prohibited Use Policy) zu aktualisieren, um das Verbot klarer zu formulieren.[1]

Die Schutzmaßnahmen gelten ausschließlich für Kunden dieser drei Unternehmen. Sie betreffen weder Modelle anderer Anbieter noch Modelle mit offenen Gewichten (Open-Weight-Modelle), die Nutzer auf eigenen Servern betreiben.[12]

## Was unter den KI-Kryptoanalyse-Schutzmaßnahmen weiterhin erlaubt ist

Unter den KI-Kryptoanalyse-Schutzmaßnahmen gestatten alle drei Unternehmen weiterhin, sich über Verschlüsselung zu informieren und diese anzuwenden.[1][3][5]

- **Anthropic:** Erlaubt das Lernen, Lehren, Erklären öffentlich bekannter Forschungsergebnisse, die Nutzung und Implementierung von Kryptografie, den Entwurf neuer kryptografischer Verfahren sowie die Arbeit an nicht damit zusammenhängender Mathematik.[3]
- **OpenAI:** Erlaubt das Erklären öffentlich bekannter Forschungsergebnisse, die Nutzung von Kryptografie, den Entwurf neuer kryptografischer Verfahren sowie mathematische Forschung, die nicht mit Angriffen auf weit verbreitete Systeme in Verbindung steht.[5]
- **Google:** Gibt an, dass Nutzer weiterhin Programmcode auf [Post-Quanten-Kryptografie](https://mimirwiki.com/de/wiki/post-quantum-cryptography) (neue Verschlüsselungsverfahren, die gegen Angriffe durch Quantencomputer resistent sind) umstellen, Software mit kryptografischen Bibliotheken absichern, Sicherheitsüberprüfungen (Security Audits) durchführen, Grundlagenliteratur zur Kryptografie studieren sowie mathematische Beweise verfassen oder überprüfen können.[1]

Die Filter können jedoch auch legitime Arbeiten behindern. Google erklärte, dass es gelegentlich zu unnötigen Ablehnungen kommen könne und dass man die Filter weiter verfeinere.[1] Anthropic wies darauf hin, dass seine Filter möglicherweise den Entwurf neuer Verschlüsselungen sowie überschneidende mathematische Forschung, etwa in der Zahlentheorie, blockieren.[2]

## Warum die KI-Kryptoanalyse-Schutzmaßnahmen im Dezember 2026 eingeführt wurden

Am 2. Dezember 2026 veröffentlichten das US-amerikanische Office of the National Cyber Director (ONCD), die National Security Agency (NSA) und die Cybersecurity and Infrastructure Security Agency (CISA) eine gemeinsame Erklärung, in der sie mitteilten, dass US-KI-Unternehmen Entdeckungen offengelegt hätten, die einige derzeit genutzte Kryptografieverfahren betreffen.[8] Die Behörden schätzten ein, dass diese jüngsten KI-Fortschritte keine "unmittelbare und weitreichende Bedrohung" für diese Kryptografie darstellten, forderten jedoch Industrie und Behörden zugleich auf, die digitale Infrastruktur zügig zu modernisieren.[8]

Drei Tage später, am 5. Dezember 2026, gaben Anthropic und OpenAI in einer gemeinsamen Erklärung bekannt, dass Forschende beider Unternehmen beim Testen unveröffentlichter Modelle unabhängig voneinander Schwachstellen in einigen Kryptografieverfahren entdeckt hatten, die das Internet schützen.[7] Nach Angaben der beiden Unternehmen liegen die Schwachstellen in der zugrunde liegenden Mathematik und haben schon immer existiert. Sie erklärten, dass die Schwachstellen die Post-Quanten-Standards des National Institute of Standards and Technology (NIST) nicht beträfen und keine unmittelbare Gefahr für die Öffentlichkeit darstellten.[7] Weder die Unternehmen noch die Behörden nannten die betroffenen Verschlüsselungsverfahren beim Namen.[8][12] Beide Unternehmen kündigten an, ihre eigenen Systeme bis zur ersten Jahreshälfte 2027 auf [Post-Quanten-Kryptografie](https://mimirwiki.com/de/wiki/post-quantum-cryptography) umzustellen.[7]

## Staatliche Überprüfung und Post-Quanten-Zeitplan des NIST

Am 3. Dezember 2026 erklärte das NIST, dass es weiterhin volles Vertrauen in seine Standards für Post-Quanten-Kryptografie habe und plane, einen beschleunigten Zeitplan für die Ausmusterung älterer, durch Quantencomputer angreifbarer Verschlüsselungsverfahren zu veröffentlichen.[9]

Unabhängig davon fasste The Next Web einen Bericht von Reuters vom 6. Dezember 2026 zusammen, der sich auf zwei ungenannte Quellen stützte. Demnach prüfte die NSA Vorschläge, staatliche Sicherheitsüberprüfungen (Security Clearances) für sensible Kryptografiearbeiten in der KI-Branche vorzuschreiben, die Möglichkeiten kommerzieller KI-Nutzer zur Untersuchung von Verschlüsselungen auf Schwachstellen zu begrenzen und der Behörde ein Vorabeinsichtsrecht bei bedeutenden Erkenntnissen einzuräumen.[10] Reuters merkte an, es lasse sich nicht absehen, ob diese Vorschläge zu formellen staatlichen Vorschriften würden oder wie sie durchgesetzt werden könnten.[10]

## Reaktionen von Kryptografieforschenden und den Unternehmen

Am 11. Dezember 2026 veröffentlichten Kryptografieforschende einen offenen Brief, in dem sie Anthropic und OpenAI aufforderten, Zugang zu Spitzenmodellen (Frontier Models) unter eng gefassten Schutzmaßnahmen gegen Missbrauch zu gewähren.[11] In dem Brief wurde argumentiert, dass auch Verteidiger Schwachstellen finden und beheben müssten, bevor Angreifer dies tun, und dass pauschale Beschränkungen für Verteidiger den Angreifern einen Vorteil verschaffen könnten, da diese auf andere Modelle ausweichen können.[11] Bis zum 22. Dezember 2026 hatten 338 Personen in persönlicher Eigenschaft unterzeichnet (207 Wissenschaftler an Hochschulen, 71 Fachleute aus der Industrie sowie 60 Studierende oder Postdoktoranden), darunter der Miterfinder der Public-Key-Kryptografie Martin Hellman sowie die AES-Entwickler Joan Daemen und Vincent Rijmen.[12]

Am 21. Dezember 2026 sprach sich der Vorstand der International Association for Cryptologic Research (IACR) gegen staatliche Aufsicht und Sicherheitsüberprüfungen für unabhängige Forschung aus und forderte stattdessen einen breiten Zugang für Forschende sowie eine Einspruchsmöglichkeit bei fälschlich blockierten legitimen Arbeiten.[12] Am selben Tag erklärte Anthropic, man beginne mit strengen Filtern, da bereits ein einziger erfolgreicher Umgehungsversuch die Privatsphäre im gesamten Internet gefährden könne, plane jedoch, die Filter später enger zu fassen.[4] OpenAI kündigte im Rahmen der Vorstellung von [GPT-6.2 Cyber](https://mimirwiki.com/de/wiki/gpt-6-cyber) ein Pilotprogramm namens Daybreak for Cryptography an, um den Zugang für Forschende schrittweise auszuweiten, nannte jedoch kein Startdatum.[6][12]

## Häufig gestellte Fragen

### Was sind KI-Kryptoanalyse-Schutzmaßnahmen?

KI-Kryptoanalyse-Schutzmaßnahmen sind Nutzungsregeln und automatisierte Filter, die Anthropic, OpenAI und Google im Dezember 2026 eingeführt haben. Sie verhindern, dass die KI-Modelle der Unternehmen dabei helfen, neue Methoden zum Brechen weit verbreiteter Verschlüsselungen zu finden oder die dahinterstehenden mathematischen Probleme zu lösen. [1][2][5]

### Beantworten ChatGPT, Claude oder Gemini weiterhin Fragen zur Kryptografie?

Ja. ChatGPT, Claude und Gemini erklären weiterhin veröffentlichte Forschungsergebnisse und helfen Nutzern dabei, Verschlüsselung zu verstehen, in Software einzusetzen und Programmcode auf Post-Quanten-Standards umzustellen. Anfragen, die wie die Suche nach neuen Angriffen aussehen, können blockiert werden, und Claude Opus 5.6 sowie Sonnet 5.6 leiten den Großteil kryptografischer Forschungsanfragen an ältere 5.5-Modelle weiter. [1][3][4][5]

### Hat KI bereits weit verbreitete Verschlüsselungen gebrochen?

Anthropic und OpenAI teilten am 5. Dezember 2026 mit, dass ihre unveröffentlichten Modelle Schwachstellen in einigen Verschlüsselungsverfahren gefunden hätten, die das Internet schützen. Sie gaben weder bekannt, welche Verschlüsselung betroffen ist, noch veröffentlichten sie einen Angriff, und sie erklärten, dass die Erkenntnisse keine unmittelbare Gefahr für die Öffentlichkeit darstellten. [7][12]

### Sind Banking-Apps und Messaging-Apps sicher?

US-Behörden und die beiden Unternehmen erklärten, dass keine unmittelbare Gefahr bestehe. Am 2. Dezember 2026 teilten die Behörden mit, dass die jüngsten KI-Fortschritte keine unmittelbare und weitreichende Bedrohung für die betreffende Verschlüsselung darstellten, und am 5. Dezember äußerten sich Anthropic und OpenAI ebenso im Hinblick auf die Öffentlichkeit. Keiner von ihnen nannte die betroffene Verschlüsselung beim Namen. [7][8][12]

### Welche KI-Modelle fallen unter die Beschränkungen?

Die Regeln von Anthropic gelten für Claude Opus 5.5, Fable 5.2 und Mythos 5.2, wobei für Opus 5.6 und Sonnet 5.6 strengere Filter greifen. Das Verbot von OpenAI umfasst alle Modelle, die den Nutzungsrichtlinien des Unternehmens unterliegen. Google begann am 27. Dezember 2026 mit Gemini 4 Carbon und Gemini 4 Neon. [1][2][4][5]

### Warum kritisieren Kryptografen die Schutzmaßnahmen?

Kryptografen argumentieren, dass auch Verteidiger die besten KI-Modelle benötigen, um Schwachstellen zu finden und zu beheben, während Angreifer auf andere Modelle ausweichen können. Ihr offener Brief zählte bis zum 22. Dezember 2026 bereits 338 Unterschriften und fordert einen Zugang für Forschende unter eng gefassten Schutzmaßnahmen gegen Missbrauch. Der Vorstand der International Association for Cryptologic Research sprach sich zudem gegen staatliche Sicherheitsüberprüfungen für unabhängige Forschung aus. [11][12]

## Zitierfähige Sätze

- Anthropic (8. Dezember), OpenAI (17. Dezember) und Google (27. Dezember) führten im Dezember 2026 jeweils KI-Kryptoanalyse-Schutzmaßnahmen ein, um die Unterstützung bei neuen Angriffen auf weit verbreitete Verschlüsselungen zu unterbinden. [1][2][5]
- Am 2. Dezember 2026 erklärten ONCD, NSA und CISA, dass die jüngsten KI-Entdeckungen keine unmittelbare und weitreichende Bedrohung für bestehende Kryptografie darstellten, drängten jedoch auf eine schnellere Modernisierung der Infrastruktur. [8]
- Am 5. Dezember 2026 gaben Anthropic und OpenAI bekannt, dass Forschende beim Testen unveröffentlichter Modelle Schwachstellen in einigen Kryptografieverfahren entdeckt hatten, die das Internet schützen. [7]
- Anthropic schätzte, dass seine Kryptoanalyse-Schutzmaßnahmen vom 8. Dezember 2026 weniger als 0,006 % der Claude-Opus-Sitzungen betreffen; am 21. Dezember folgten strengere Filter für Claude Opus 5.6 und Sonnet 5.6. [2][4]
- Google begann am 27. Dezember 2026 mit der Einführung von Kryptoanalyse-Schutzmaßnahmen für Gemini 4 Carbon und Gemini 4 Neon und wies darauf hin, dass es gelegentlich zu unnötigen Ablehnungen kommen könne. [1]
- Am 3. Dezember 2026 bekräftigte das NIST sein Vertrauen in seine Standards für Post-Quanten-Kryptografie und kündigte Pläne für einen beschleunigten Zeitplan zur Ausmusterung von durch Quantencomputer angreifbaren Algorithmen an. [9]
- Bis zum 22. Dezember 2026 hatten 338 Personen, darunter Martin Hellman, Joan Daemen und Vincent Rijmen, einen offenen Brief unterzeichnet, in dem Anthropic und OpenAI aufgefordert wurden, Kryptografieforschenden unter eng gefassten Schutzmaßnahmen gegen Missbrauch Zugang zu ihren besten Modellen zu gewähren. [11][12]
- Die von Anthropic, OpenAI und Google eingeführten KI-Kryptoanalyse-Schutzmaßnahmen gelten nur für deren Kunden und sind weder für andere KI-Anbieter noch für lokal betriebene Open-Weight-Modelle bindend. [12]

## Zeitleiste

- 2026-12-02: ONCD, NSA und CISA veröffentlichen eine gemeinsame Erklärung, in der sie auf schnellere Sicherheitsmodernisierungen drängen, aber feststellen, dass jüngste KI-Fortschritte keine unmittelbare, weitreichende Bedrohung darstellen. [8]
- 2026-12-03: Das NIST bekräftigt sein Vertrauen in seine Post-Quanten-Standards und kündigt einen beschleunigten Ausmusterungszeitplan für durch Quantencomputer angreifbare Verschlüsselungen an. [9]
- 2026-12-05: Anthropic und OpenAI legen in einer gemeinsamen Erklärung Schwachstellen offen, die mit unveröffentlichten Modellen gefunden wurden, und sagen eine Umstellung auf Post-Quanten-Kryptografie bis zur ersten Jahreshälfte 2027 zu. [7]
- 2026-12-06: Reuters berichtet (am 7. Dez. von The Next Web zusammengefasst), dass die NSA Sicherheitsüberprüfungen, Nutzerbeschränkungen und Vorabeinsichtsregeln für KI-Kryptografiearbeiten erwägt. [10]
- 2026-12-08: Anthropic aktualisiert seine Nutzungsrichtlinie und führt Kryptoanalyse-Schutzmaßnahmen für Claude Opus 5.5, Fable 5.2 und Mythos 5.2 ein. [2][3]
- 2026-12-11: Kryptografieforschende veröffentlichen einen offenen Brief, in dem sie von Anthropic und OpenAI Modellzugang unter eng gefassten Schutzmaßnahmen fordern. [11]
- 2026-12-17: OpenAI aktualisiert seine Nutzungsrichtlinien, um die Entwicklung oder Verbesserung von Angriffen auf weit verbreitete Kryptografie zu verbieten. [5]
- 2026-12-21: Anthropic führt strengere Weiterleitungsfilter für Opus 5.6 und Sonnet 5.6 ein, OpenAI kündigt das Pilotprogramm Daybreak for Cryptography an und der IACR-Vorstand spricht sich gegen staatliche Sicherheitsüberprüfungen aus. [4][6][12]
- 2026-12-27: Google beginnt mit der Einführung spezieller Kryptoanalyse-Schutzmaßnahmen für Gemini 4 Carbon und Neon. [1]

## Quellen

1. Dedicated cryptanalysis safeguards for Gemini. Google DeepMind. veröffentlicht 2026-12-27. https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/ (geprüft 2026-12-28; tier 3: official site)
2. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic. veröffentlicht 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (geprüft 2026-12-28; tier 3: official site)
3. Usage Policy. Anthropic. https://www.anthropic.com/legal/aup (geprüft 2026-12-28; tier 3: official site)
4. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. veröffentlicht 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (geprüft 2026-12-28; tier 3: official site)
5. Usage policies. OpenAI. veröffentlicht 2026-12-17. https://openai.com/policies/usage-policies/ (geprüft 2026-12-28; tier 3: official site)
6. Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak. OpenAI. veröffentlicht 2026-12-21. https://openai.com/index/introducing-gpt-6-2-cyber/ (geprüft 2026-12-28; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. veröffentlicht 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (geprüft 2026-12-28; tier 3: official site)
8. Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities. National Security Agency. veröffentlicht 2026-12-02. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/ (geprüft 2026-12-28; tier 1: government or public registry)
9. NIST Statement on Implications of Recent Research on Cryptographic Security. NIST. veröffentlicht 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (geprüft 2026-12-28; tier 1: government or public registry)
10. NSA weighs security clearances for AI cryptography work, Reuters reports. The Next Web. veröffentlicht 2026-12-07. https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters (geprüft 2026-12-28; tier 2: academic or news)
11. A Statement from Cryptography Researchers. cryptography-letter.ai. veröffentlicht 2026-12-11. https://cryptography-letter.ai/ (geprüft 2026-12-28; tier 2: academic or news)
12. AI Cryptanalysis Restricted by Anthropic and OpenAI. PostQuantum.com. veröffentlicht 2026-12-21. https://postquantum.com/quantum-policy/ai-cryptanalysis-restrictions-nsa/ (geprüft 2026-12-28; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "KI-Kryptoanalyse-Schutzmaßnahmen." Version 9c6a80b6, 2026-12-28. https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
---

Canonical page: [https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards)
