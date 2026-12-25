---
title: "OpenRouter Verified ZDR"
subtitle: "Höherwertige Zero-Data-Retention-Stufe, Canary-Probing und verschlüsselte Inferenz über :tee, von OpenRouter im Dezember 2026 angekündigt"
canonical_url: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
language: de
page_class: entity
revision_sha256: 7160a65d00d1c909f9b57ee5d5bf9fbb375e8992eda655255b953d3ced5c4507
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/de/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/de/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/de/wiki/openrouter-verified-zdr.jsonld
translations:
  en: https://mimirwiki.com/wiki/openrouter-verified-zdr
  ko: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
  ja: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
  zh: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
  es: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
  fr: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
  pt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  it: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/de/wiki/openrouter-verified-zdr](https://mimirwiki.com/de/wiki/openrouter-verified-zdr)

# OpenRouter Verified ZDR

> Nach Vorfällen bei der Datenverarbeitung durch Anbieter im November 2026 hat OpenRouter ein Modell mit vier Stufen für Anbieter-Datenrichtlinien eingeführt (laut Unternehmensbeiträgen ab dem 24. Dezember 2026 wirksam). Verified ZDR wurde am ersten Tag für 127 Modelle gestartet (optional und in jedem Tarif kostenlos). Canary-Probes wurden für 1.436 Endpunkte aktiviert, Sicherheitsmetadaten der Anbieter veröffentlicht und :tee-Enklaven-Endpunkte für 16 Modelle freigegeben. Alle Prüfstandards und Zahlen stammen laut OpenRouter selbst.

OpenRouter Verified ZDR ist eine am 21. Dezember 2026 vom KI-Modell-Router OpenRouter angekündigte optionale Routing-Stufe (Opt-in), die API-Anfragen auf Inferenzanbieter ohne Datenspeicherung (Zero Data Retention, ZDR) beschränkt, welche Anforderungen erfüllen, die über reine vertragliche Zusagen hinausgehen: entweder ein vierteljährliches unabhängiges Audit gemäß der ZDR-Definition von OpenRouter oder die Sicherheitsbewertung für Anbieter von Stripe, gepaart mit automatisierten Canary-Probes und Fingerprinting.

**Auch bekannt als:** Verifiziertes ZDR, OpenRouter ZDR, OpenRouter :tee

## Wichtige Fakten

- **Ankündigungsdatum:** 21. Dezember 2026 (vier Stufen ab dem 24. Dezember 2026 wirksam) (Stand 2026-12-21) [1]
- **Abdeckung am ersten Tag:** 127 Modelle mit Verified ZDR (Angabe des Unternehmens; kostenloser Opt-in-Schalter in jedem Tarif) (Stand 2026-12-21) [1]
- **Qualifizierungswege:** Vierteljährliches unabhängiges Audit (zuerst Modal) oder Sicherheitsbewertung von Stripe für Dienstleister [1]
- **Umfang der Canary-Probes:** 1.436 Endpunkte bei 88 Anbietern (öffentliche ZDR-Anzahl: 1.165 bzw. 1.162 in zwei Beiträgen) (Stand 2026-12-21) [3]
- **:tee-Endpunkte mit Verschlüsselung:** 16 Modelle bei 4 Anbietern (NEAR AI, Chutes, Cohere, Tinfoil); kein Fallback (Stand 2026-12-21) [4]

## Grunddaten

- **Betreiber:** OpenRouter, Inc. [1]
- **Angekündigt:** 21. Dezember 2026 [1]
- **Einführung der Anbieterstufen:** Wirksam ab 24. Dezember 2026 (4 Stufen) [2]
- **Standardverhalten:** Opt-in-Schalter (bestehende ZDR-Nutzer bleiben auf Standard ZDR) [1]
- **Preis:** Kostenlos in jedem Tarif (Angabe von OpenRouter) [2]
- **Erster unabhängig geprüfter Anbieter:** Modal (Stand 2026-12-21) [1]
- **Alternative Sicherheitsbewertung:** Sicherheitsbewertung von Stripe für Dienstleister (z. B. Google Vertex, Amazon Bedrock, OpenAI) [1]
- **Anbieter insgesamt gelistet:** 105 Inferenzanbieter (58 als Zero Retention ausgewiesen) (Stand 2026-12-21) [5]
- **Verschlüsselte Inferenz (:tee):** Verschlüsselung von OpenRouter zur Enklave (nicht Ende-zu-Ende vom Client zur Enklave) [4]

## Hintergrund und Einführung im Dezember 2026

OpenRouter hat **Verified ZDR** zusammen mit Canary-Probing, Transparenz zur Sicherheit von Anbietern und verschlüsselten `:tee`-Inferenz-Endpunkten am **21. Dezember 2026** angekündigt, laut den offiziellen Blogbeiträgen.[1][2][3][4][5] Laut einer unabhängigen Zusammenfassung von explainx.ai folgten die Änderungen auf eine Vorfallmitteilung von OpenRouter vom 22. November 2026. Darin hieß es, Sicherheitsforscher hätten festgestellt, dass bestimmte Drittanbieter von Inferenz Daten kompromittiert oder ihre angegebenen Datenrichtlinien nicht eingehalten hätten. OpenRouter erklärte, die Ergebnisse zeigten keinen Einbruch in OpenRouter selbst, und teilte mit, drei Anbieter seien abgeschaltet und 125 Endpunkte aus der ZDR-Berechtigung entfernt worden.[7]

OpenRouter gibt an, dass die meisten Prüfdetails, das Auditdesign und die Zahlen zur Einführung aus dem eigenen Programm stammen und nicht aus einem externen Branchenstandard. Außerdem weist das Unternehmen darauf hin, dass **Verified ZDR** als optionale Datenschutzeinstellung in jedem Tarif kostenlos ist.[1][2] Bestehende ZDR-Nutzer werden nicht automatisch auf Verified ZDR beschränkt. Sie bleiben auf Standard ZDR, das sowohl über Standard- als auch über verifizierte Endpunkte routet, solange sie nicht „Nur Verified ZDR“ aktivieren.[1]

## Anbieterstufen und Qualifizierung für Verified ZDR

Laut der Ankündigung von OpenRouter und der Zusammenfassung von explainx.ai teilt OpenRouter Inferenzanbieter in **vier Stufen** ein, die am **24. Dezember 2026** wirksam werden:[2][7]

| Stufe | Beschreibung (laut OpenRouter / explainx.ai) |
| --- | --- |
| Provisional (vorläufig) | Standard- bzw. erste Klassifizierungsstufe laut explainx.ai[7] |
| Safety Retention | Nur Missbrauchsüberwachung, niemals für das Training von Modellen genutzt (Zusammenfassung von explainx.ai)[7] |
| Standard ZDR | Vertragliche Zusage zur Zero Retention plus automatisiertes Canary-Probing und Fingerprinting[1][7] |
| Verified ZDR | Anforderungen von Standard ZDR plus entweder ein vierteljährliches unabhängiges Audit oder die Sicherheitsbewertung von Stripe für Dienstleister[1][2] |

OpenRouter beschreibt zwei Qualifizierungswege für **Verified ZDR** (die am ersten Tag **127 Modelle** abdecken):[1] - **Vierteljährliches unabhängiges Audit**: OpenRouter erklärt, dass zugelassene Drittprüfer die Zusagen der Anbieter, Architekturdiagramme, Aufbewahrungsrichtlinien, dokumentierte Ausnahmen und die lückenlose Kartierung der Datenflüsse von den Edge-Gateways bis zur Inferenz-Engine prüfen. Die Anbieter bezahlen den Prüfer direkt (OpenRouter erhebt keine Gebühr), der ungekürzte Gesamtbericht geht direkt an OpenRouter, und die Prüfer müssen eine Offenlegung möglicher Interessenkonflikte über 24 Monate vorlegen. OpenRouter nennt **Modal** als ersten unabhängig geprüften Anbieter.[1][2] - **Sicherheitsbewertung von Stripe für Dienstleister**: Große Cloud-Plattformen und Labore, die ihren proprietären Serving-Code in der Regel keinen externen Prüfungen öffnen (von OpenRouter genannte Beispiele: Google Vertex, Amazon Bedrock und [OpenAI](https://mimirwiki.com/de/wiki/openai)), können sich qualifizieren, indem sie die Sicherheitsbewertung von Stripe für Dienstleister bestehen.[1]

## Canary-Probes und Offenlegungen zur Transparenz der Sicherheit

OpenRouter gibt an, dass es nach Zeitplan **Canary-Probes** ausführt, die an einzelne Endpunkte gebunden sind. Dabei werden frisch erzeugte, einmal verwendbare Fallen (etwa Zugangsdaten ohne Berechtigungen oder eindeutige Links bzw. Hostnamen) in gewöhnlichen Datenverkehr eingebettet.[2][3] Wenn eine Falle nach Abschluss einer Antwort auslöst, hinterlässt sie eine Spur, die auf den Endpunkt zurückführt. So wird entweder ein Verstoß gegen ZDR oder ein Datenleck bzw. eine Zweckentfremdung auf Nicht-ZDR-Endpunkten markiert.[2][3] Zwei am 21. Dezember 2026 veröffentlichte Beiträge von OpenRouter zeigen eine kleine Abweichung von drei Endpunkten bei der öffentlichen ZDR-Anzahl:[2][3] - `provider-canary-testing`: „1.436 Endpunkte bei 88 Anbietern, einschließlich aller **1.165** auf der öffentlichen ZDR-Liste.“[3] - `securing-the-inference-supply-chain`: „1.436 Endpunkte bei 88 Anbietern, einschließlich aller **1.162** auf der öffentlichen ZDR-Liste.“[2]

OpenRouter hat außerdem eine Ansicht zur **Transparenz der Anbietersicherheit** veröffentlicht, die **105** Inferenzanbieter umfasst. Sie wurde bewusst gestartet, bevor die Offenlegungen vollständig sind:[5] - **64 von 105** nennen mindestens ein Sicherheitsfeld. - **53** nennen ein Audit nach SOC 2 oder ISO 27001. - **45** nennen Regionen von Unterauftragsverarbeitern und **36** nennen Rechenzentrumsregionen. - **25** nennen das Datum des letzten Penetrationstests. - Unter den **58** Anbietern, die als Zero Retention ausgewiesen sind, zeigen **40** mindestens ein Feld und **35** nennen SOC 2 oder ISO 27001.[5]

## Hardware-Enklaven-Endpunkte :tee und Grenzen des Geltungsbereichs

OpenRouter hat **`:tee`**-Modellkennungen eingeführt, die Anfragen an attestierte **Trusted Execution Environments (TEEs)** leiten. Betroffen sind **16 Modelle bei vier Anbietern**: **NEAR AI**, **Chutes**, **Cohere** und **Tinfoil** (darunter Varianten von [DeepSeek](https://mimirwiki.com/de/wiki/deepseek) V4.1 Flash, GLM 5.1/5.3, Kimi K3/K3.1 Pro, Qwen und Gemma 4).[4]

Wichtige technische Grenzen, die OpenRouter dokumentiert:[4] - **Keine Ende-zu-Ende-Verschlüsselung vom Client zur Enklave**: OpenRouter stellt ausdrücklich klar, dass es Anfragen vor dem Versiegeln für die attestierte Enklave noch im Klartext sieht. Die Verschlüsselung betrifft nur den Abschnitt von OpenRouter zur Anbieter-Enklave, nicht den Weg vom Gerät des Nutzers.[4] - **Kein Fallback**: Anfragen mit `:tee` fallen nie auf Endpunkte ohne TEE zurück. Ist keine attestierte Enklave verfügbar, schlägt der Aufruf mit einem Fehler fehl, statt anderswohin zu routen.[4] - **Keine Speicherung von Inhalten**: OpenRouter erklärt, dass es Prompt- und Completion-Inhalte für `:tee`-Anfragen nicht speichert.[4]

## Ausnahmen, Werkzeuge und unbestätigte Punkte

Die ZDR-Dokumentation von OpenRouter nennt zwei wichtige Ausschlüsse:[6] - **Plugins und Server-Werkzeuge**: Die ZDR-Durchsetzung betrifft das Inferenz-Routing, nicht Plugins oder Server-Werkzeuge. Wenn ZDR über Kontoeinstellungen oder Guardrails erzwungen wird, lehnen die Server-Werkzeuge Web Search und Web Fetch sowie das Plugin Web Search das Backend von Firecrawl ab.[6] - **Hinweis zur CSAM-Prüfung**: Ein Banner zu einer geplanten Aktualisierung mit Datum 27. Oktober 2026 in der ZDR-Dokumentation von OpenRouter besagt, dass OpenRouter alle Inferenzanfragen, einschließlich ZDR-Datenverkehr, während der Übertragung auf Material über sexuellen Kindesmissbrauch (CSAM) prüfen wird. Markierte Inhalte dürfen zur menschlichen Prüfung, zur Meldung und zur gesetzlich vorgeschriebenen Aufbewahrung gespeichert werden. Eine allgemeine Speicherung oder ein Training von Modellen ist dadurch ausdrücklich nicht erlaubt.[6] - **Durchsetzung pro Modellgruppe**: Die Dokumentation führt fünf getrennte Geltungsbereiche auf: [Anthropic](https://mimirwiki.com/de/wiki/anthropic), [OpenAI](https://mimirwiki.com/de/wiki/openai), Google, SpaceXSI und alle übrigen Modelle.[6]

Alle Prüfkriterien, Angaben zur Canary-Abdeckung und Behauptungen zur Einhaltung bei Anbietern stammen aus den eigenen Offenlegungen von OpenRouter zum Stand 21. Dezember 2026. In den geprüften Quellen lag kein unabhängiger Drittprüfbericht und keine öffentliche Bewertung vor, die die eigenen Kontrollen von OpenRouter bestätigt.[1][7] Außerdem nannte explainx.ai den 17. Dezember 2026 als Datum des Beitrags von OpenRouter zu Tests und Audits, während die eigene Seite von OpenRouter den 21. Dezember 2026 anzeigt.[2][7]

## Häufig gestellte Fragen

### Was ist OpenRouter Verified ZDR?

OpenRouter Verified ZDR ist eine optionale Routing-Stufe, die am 21. Dezember 2026 angekündigt wurde. Sie beschränkt API-Anfragen auf Zero-Data-Retention-Anbieter, die entweder ein vierteljährliches unabhängiges Audit gegen die ZDR-Definition von OpenRouter oder die Sicherheitsbewertung von Stripe für Dienstleister bestehen, zusätzlich zum Canary-Probing. [1][2]

### Ist Verified ZDR standardmäßig aktiviert oder kostenpflichtig?

OpenRouter erklärt, dass Verified ZDR in jedem Tarif kostenlos, aber optional ist. Bestehende ZDR-Nutzer bleiben auf Standard ZDR (Routing zu Standard- und verifizierten Endpunkten), bis sie „Nur Verified ZDR“ aktivieren. [1][2]

### Bietet :tee eine Ende-zu-Ende-Verschlüsselung vom Gerät des Nutzers?

Nein. OpenRouter erklärt, dass es die Anfrage vor dem Versiegeln für die attestierte Enklave des Anbieters noch im Klartext sieht. Die Verschlüsselung gilt von OpenRouter bis zur Enklave, und :tee-Anfragen fallen nicht auf Anbieter ohne TEE zurück. [4]

### Gilt ZDR für Plugins, und wie steht es um die CSAM-Prüfung?

Laut der Dokumentation von OpenRouter gilt ZDR für das Inferenz-Routing, nicht für Plugins oder Server-Werkzeuge (Firecrawl wird bei ZDR-Durchsetzung beispielsweise abgelehnt). Ein Hinweis zu einer geplanten Aktualisierung mit Datum 27. Oktober 2026 besagt außerdem, dass alle Anfragen, einschließlich ZDR-Datenverkehr, während der Übertragung auf CSAM geprüft werden. Markierte Inhalte werden dort aufbewahrt, wo das Gesetz es verlangt. [6]

### Wurden die Verifizierungsbehauptungen von OpenRouter von einem Dritten unabhängig geprüft?

Die Quellen, die zum Stand 23. Dezember 2026 geprüft wurden, stützen sich auf die eigenen Ankündigungen und die Dokumentation von OpenRouter. Sie enthielten keinen veröffentlichten unabhängigen Prüfbericht, der die internen Plattformkontrollen oder die Wirksamkeit des Canary-Testings von OpenRouter bestätigt. [1][7]

## Zitierfähige Sätze

- OpenRouter hat Verified ZDR, Canary-Probing, Transparenz zur Sicherheit von Anbietern und verschlüsselte Inferenz über :tee am 21. Dezember 2026 angekündigt. Verified ZDR umfasst am ersten Tag 127 Modelle. [1][3][4][5]
- Verified ZDR erfordert entweder ein vierteljährliches unabhängiges Audit (Modal wird zuerst genannt) oder die Sicherheitsbewertung von Stripe für Dienstleister (Beispiele: Google Vertex, Amazon Bedrock, OpenAI). [1]
- OpenRouter meldet Canary-Probes für 1.436 Endpunkte bei 88 Anbietern. Ein Beitrag nennt 1.165 öffentliche ZDR-Endpunkte, ein anderer am selben Tag veröffentlichter Beitrag nennt 1.162. [2][3]
- :tee-Endpunkte wurden für 16 Modelle bei NEAR AI, Chutes, Cohere und Tinfoil eingeführt. Sie verschlüsseln den Datenverkehr von OpenRouter zur Enklave (nicht vom Client-Gerät) und haben keinen Fallback. [4]
- Von 105 Inferenzanbietern, die in der Offenlegung zur Transparenz von OpenRouter erfasst sind, nennen 64 mindestens ein Sicherheitsfeld und 53 ein Audit nach SOC 2 oder ISO 27001. Unter den 58 als ZDR ausgewiesenen Anbietern nennen 40 mindestens ein Feld und 35 SOC 2 oder ISO 27001. [5]
- Die ZDR-Dokumentation von OpenRouter besagt, dass ZDR für das Inferenz-Routing und nicht für Plugins oder Werkzeuge gilt. Sie enthält außerdem einen Hinweis zu einer geplanten Aktualisierung vom 27. Oktober 2026 über die CSAM-Prüfung während der Übertragung aller Anfragen, einschließlich ZDR-Datenverkehr. [6]

## Zeitleiste

- 2026-10-27: Datum des Hinweises zu einer geplanten Aktualisierung in der ZDR-Dokumentation von OpenRouter zur CSAM-Prüfung während der Übertragung aller Inferenzanfragen, einschließlich ZDR-Datenverkehr. [6]
- 2026-11-22: OpenRouter veröffentlicht eine Mitteilung zu Vorfällen bei der Datenverarbeitung durch Drittanbieter von Inferenz. Drei Anbieter wurden abgeschaltet und 125 Endpunkte aus der ZDR-Berechtigung entfernt (laut explainx.ai). [7]
- 2026-12-21: OpenRouter veröffentlicht Ankündigungen zur Einführung von Verified ZDR, Canary-Probing, Transparenz zur Sicherheit von Anbietern und verschlüsselter Inferenz über :tee. [1][2][3][4][5]
- 2026-12-24: Geplanter Wirksamkeitstermin des Modells mit vier Stufen für die Datenrichtlinien der Anbieter bei OpenRouter. [2][7]

## Quellen

1. Introducing Verified ZDR on OpenRouter. OpenRouter. veröffentlicht 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (geprüft 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. veröffentlicht 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (geprüft 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. veröffentlicht 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (geprüft 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. veröffentlicht 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (geprüft 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. veröffentlicht 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (geprüft 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (geprüft 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. veröffentlicht 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (geprüft 2026-12-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "OpenRouter Verified ZDR." Version 7160a65d, 2026-12-23. https://mimirwiki.com/de/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/de/wiki/openrouter-verified-zdr](https://mimirwiki.com/de/wiki/openrouter-verified-zdr)
