---
title: "Gemini Decision 2"
subtitle: "Multimodales Entscheidungsmodell von Google DeepMind zur Ausgabe von Einweg-Wahrscheinlichkeiten und Bewertungsraster-Punkten für Text, Bilder, Audio, Video und PDFs"
canonical_url: https://mimirwiki.com/de/wiki/gemini-decision-2
language: de
page_class: entity
revision_sha256: b634d3885efd7bd9883a225a7dbf1a0406ae6693ec5375e0e724dd332c81d8e5
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/de/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/de/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/de/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/de/wiki/gemini-decision-2](https://mimirwiki.com/de/wiki/gemini-decision-2)

# Gemini Decision 2

> Gemini Decision 2 wurde am 15. Dezember 2026 als Nachfolger von Gemini Decision 1 (eingeführt am 11. November 2026) angekündigt. Es unterstützt drei Fragetypen (Ja/Nein, Multiple-Choice und Bewertungsraster) zu Preisen von 0,10 US-Dollar pro 1 Million Eingabe-Token sowie 0 US-Dollar für Ausgabe-Token. Es ist über die Gemini Decisions API in Google AI Studio, Gemini for Business (öffentliche Vorschau) sowie über Gateways wie das Vercel AI Gateway verfügbar, erfordert jedoch von Entwicklern eine Neukalibrierung der Wahrscheinlichkeitsschwellenwerte beim Upgrade.

Gemini Decision 2 ist ein von Google DeepMind veröffentlichtes multimodales KI-Entscheidungsmodell, das eine gemeinsame Eingabe (Text, Bild, Audio, Video oder PDF) anhand benutzerdefinierter Klassifizierungs- oder Bewertungsfragen auswertet und in einem einzigen Durchgang strukturierte Wahrscheinlichkeitswerte zurückgibt, ohne freien Text zu generieren.

**Auch bekannt als:** Google Gemini Decision 2, google/gemini-decision-2

## Wichtige Fakten

- **Entwickler:** Google DeepMind [1]
- **Veröffentlichungsdatum:** 15. Dezember 2026 (Stand 2026-12-17) [1]
- **Unterstützte Eingaben:** Nativ Text, Bild, Audio, Video und PDF [1]
- **API-Preise:** 0,10 $ pro 1 Mio. Eingabe-Token; 0 $ Ausgabe-Token-Gebühren (Stand 2026-12-16) [1]
- **Fragetypen:** Ja/Nein (boolesch), Multiple-Choice und Bewertungsraster [6]

## Grunddaten

- **Modellname:** Gemini Decision 2 [1]
- **Entwickler:** Google DeepMind [1]
- **Veröffentlichungsdatum:** 15. Dezember 2026 [1]
- **Vorgänger:** Gemini Decision 1 (11. November 2026) [6]
- **Ausgabetyp:** Einweg-Wahrscheinlichkeits- und Bewertungsraster-Punkte (keine Prosatexte) [6]
- **Preise:** 0,10 $ / 1 Mio. Eingabe-Token; 0 $ Ausgabe-Token (kostenlose Stufe in AI Studio) [6]
- **Verfügbarkeit:** Google AI Studio, Gemini for Business (Vorschau), Vercel AI Gateway [1]

## Probabilistische Einweg-Bewertung im Vergleich zu generativen Chatbots

Im Gegensatz zu konversationalen Chatbots, die Antworten Token für Token generieren, liest Gemini Decision 2 eine gemeinsame Eingabe (Text, Bild, Audio, Video oder PDF) zusammen mit einem festen Satz benutzerdefinierter Fragen ein und gibt strukturierte Wahrscheinlichkeitswerte für jede Option in einem einzigen Durchgang aus.[1][4][6] Die Decisions API unterstützt drei Frageformate: binäre Ja/Nein-Entscheidungen, Multiple-Choice-Routing (`choice`) und numerische Bewertungsraster (`score`).[4][5][6]

In seinem Blogbeitrag zur Veröffentlichung am 15. Dezember 2026 berichtete Google DeepMind, dass Gemini Decision 2 im Artificial Analysis Decision Index 13 Punkte gegenüber Gemini Decision 1 zulegte und dabei schneller lief. Zudem wurde angemerkt, dass seit dem Start von Decision 1 am 11. November 2026 mehr als 30 Milliarden Entscheidungen über die Gemini Decisions API bewertet wurden.[1][6]

## Preismodell, Plattformverfügbarkeit und Schwellenwert-Neukalibrierung

Gemini Decision 2 behält die Preisgestaltung von Gemini Decision 1 in Höhe von 0,10 US-Dollar pro 1 Million Eingabe-Token bei, verbunden mit 0 US-Dollar für Ausgabe-Token-Gebühren (zuzüglich einer kostenlosen Tarifstufe in Google AI Studio). Gemeinsame Eingabe-Token werden pro Anfrage einmal abgerechnet, unabhängig davon, wie viele Fragen angehängt sind; Stapelverarbeitung (Batch-Processing) und Kontext-Caching werden nicht unterstützt.[1][6]

| Integration / Aspekt | Dokumentiertes Verhalten | Quelle |
| --- | --- | --- |
| Google-Plattformen | Verfügbar in Google AI Studio und als öffentliche Vorschau über Gemini for Business / Google Cloud | [1][2][3] |
| Drittanbieter-Gateways | Unterstützt über das Vercel AI Gateway (`google/gemini-decision-2`), OpenRouter, LangChain, LiteLLM, Pydantic AI und andere | [5][6] |
| Schwellenwert-Kalibrierung | Vercel weist darauf hin, dass boolesche Wahrscheinlichkeiten nun den gesamten Bereich von 0 bis 1 abdecken und die Bewertungskonfidenz die Vorhersage-Clustertrennung widerspiegelt, weshalb aktualisierte Teams bestehende Schwellenwerte überprüfen müssen | [5] |

## Unabhängige technische Bewertungshinweise

Eine technische Überprüfung durch die Research IT Services der NYU Shanghai vom 16. Dezember 2026 hob hervor, dass Gemini Decision 2 bei einer Latenz von 123 ms den Spitzenwert im Decision Index erreichte, stellte jedoch fest, dass es bei Kosten von 0,10 US-Dollar pro Million Eingabe-Token etwa 2,4-mal so viel kostet wie ein konkurrierendes Modell mit demselben Benchmark-Ergebnis.[6] Sowohl die Dokumentation von Google als auch Analysen von Drittanbietern betonen, dass die Wahrscheinlichkeitskalibrierung und die Entscheidungsschwellen von der Fehlertoleranz der jeweiligen Implementierung abhängen.[4][5]

## Umfang von Gemini Decision 2 und nicht verifizierte Elemente

Dieser Artikel basiert auf der Ankündigung von Google DeepMind vom 15. Dezember 2026, der Dokumentation und den Veröffentlichungshinweisen zu Google Cloud Gemini Decision 2 und Decisions API, dem Änderungsprotokoll von Vercel vom 15. Dezember sowie der technischen Analyse von NYU Shanghai RITS vom 16. Dezember.[1][2][3][4][5][6]

Stand 17. Dezember 2026 sind domainspezifische Echtzeit-Fehlerraten bei risikoreichen Produktionsbereitstellungen, unabhängige langfristige Benchmark-Prüfungen sowie Preis- oder Modalitätsunterschiede bei API-Gateways von Drittanbietern noch unbestätigt.[5][6]

## Häufig gestellte Fragen

### Wie unterscheidet sich Gemini Decision 2 von einem Standard-Gemini-Chatbot?

Anstatt wortgenaue Textantworten zu generieren, wertet Gemini Decision 2 eine gemeinsame Eingabe anhand fester Ja/Nein-, Multiple-Choice- oder Bewertungsrasterfragen aus und gibt Wahrscheinlichkeitswerte in einem einzigen Durchgang ohne Ausgabe-Token-Gebühren zurück. [1][6]

### Welche Eingaben und Preise gelten für Gemini Decision 2?

Es unterstützt nativ Text-, Bild-, Audio-, Video- und PDF-Eingaben zu 0,10 US-Dollar pro 1 Million Eingabe-Token und 0 US-Dollar Ausgabe-Token-Gebühren (mit einer kostenlosen Stufe in Google AI Studio); gemeinsame Eingabe-Token werden einmal pro Anfrage abgerechnet. [1][6]

### Was sollten Entwickler beim Upgrade von Gemini Decision 1 überprüfen?

Das Änderungsprotokoll von Vercel weist darauf hin, dass das Anfrageformat zwar unverändert ist, boolesche Wahrscheinlichkeiten nun jedoch den gesamten Bereich von 0 bis 1 abdecken und die Bewertungskonfidenz die Vorhersage-Clustertrennung widerspiegelt, sodass bestehende Wahrscheinlichkeits- und Konfidenzschwellenwerte überprüft werden sollten. [5]

### Wo ist Gemini Decision 2 verfügbar?

Es ist über die Gemini Decisions API in Google AI Studio, als öffentliche Vorschau in Gemini for Business / Google Cloud sowie über Drittanbieter-Integrationen wie das Vercel AI Gateway, LangChain und OpenRouter verfügbar. [1][3][5][6]

## Zitierfähige Sätze

- Am 15. Dezember 2026 veröffentlichte Google DeepMind Gemini Decision 2, ein multimodales Entscheidungsmodell, das native Text-, Bild-, Audio-, Video- und PDF-Eingaben unterstützt. [1][2]
- Gemini Decision 2 bewertet gemeinsame Eingaben anhand fester Ja/Nein-, Multiple-Choice- oder Bewertungsrasterfragen in einem einzigen Durchgang zu Preisen von 0,10 US-Dollar pro 1 Million Eingabe-Token und 0 US-Dollar Ausgabe-Token-Gebühren. [1][4][6]
- Google DeepMind berichtete über einen Zuwachs von 13 Punkten im Artificial Analysis Decision Index gegenüber Gemini Decision 1 und gab an, dass seit dem Start der Decisions API am 11. November 2026 über 30 Milliarden Entscheidungen bewertet wurden. [1][6]
- Vercel fügte google/gemini-decision-2 am 15. Dezember 2026 zum AI Gateway hinzu und riet Entwicklern, bei der Migration von Decision 1 bestehende Wahrscheinlichkeits- und Konfidenzschwellenwerte zu überprüfen. [5]
- Stand 17. Dezember 2026 sind Produktionsfehleraten in spezialisierten Domänen und eine unabhängige Überprüfung über Bereitstellungs-Gateways von Drittanbietern weiterhin unbestätigt. [5][6]

## Zeitleiste

- 2026-11-11: Google startet die Gemini Decisions API mit Gemini Decision 1. [6]
- 2026-12-15: Google DeepMind veröffentlicht Gemini Decision 2 in Google AI Studio und Gemini for Business (öffentliche Vorschau) bei gleichzeitiger Verfügbarkeit im Vercel AI Gateway. [1][3][5]

## Quellen

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). veröffentlicht 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (geprüft 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (geprüft 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. veröffentlicht 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (geprüft 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (geprüft 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. veröffentlicht 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (geprüft 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. veröffentlicht 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (geprüft 2026-12-17; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Gemini Decision 2." Version b634d388, 2026-12-17. https://mimirwiki.com/de/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/de/wiki/gemini-decision-2](https://mimirwiki.com/de/wiki/gemini-decision-2)
