---
title: "Energie- und Wasserverbrauch bei der KI-Inferenz"
subtitle: "Strom und Wasser, die beim Ausführen eines trainierten KI-Modells für Nutzereingaben verbraucht werden"
canonical_url: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
language: de
page_class: concept
revision_sha256: 2b38fc38b9baea6de478ed898f7f370b55f9f4988ee55868de873d7868f0cb8a
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
  ko: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
  ja: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
  zh: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
  es: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
  fr: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
  pt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  it: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use)

# Energie- und Wasserverbrauch bei der KI-Inferenz

> Der Energie- und Wasserverbrauch bei der KI-Inferenz misst den Strom und das Wasser, die erforderlich sind, um ein trainiertes KI-Modell für Nutzeranfragen auszuführen. In einem technischen Bericht vom 2026-12-09, der eine 0,1-%-Stichprobe der ChatGPT- und Codex-Anfragen vom Juli 2026 mit Standortdaten von drei Cloud-Anbietern auswertete, schätzte OpenAI den Stromverbrauch pro Anfrage auf einen Median von 0,33 Wh (Mittelwert 2,9 Wh), den direkten Wasserverbrauch der Rechenzentren auf einen Median von 0,002 mL (Mittelwert 0,97 mL) und den indirekten Wasserverbrauch der Stromerzeugung auf einen Median von 0,91 mL (Mittelwert 11 mL). Da die Nutzung stark durch rechenintensive Aufgaben verzerrt ist, beantworten Median und Mittelwert unterschiedliche Fragen, und Unternehmensvergleiche erfordern übereinstimmende Messgrenzen.

Der Energie- und Wasserverbrauch bei der KI-Inferenz bezeichnet den Strom und das Wasser, die verbraucht werden, wenn ein trainiertes KI-Modell eine Nutzereingabe verarbeitet und eine Ausgabe berechnet. Der Rechenbedarf hängt stark von der Aufgabe ab, sodass eine kurze Anfrage und eine lange Programmiersitzung unterschiedlich viele Ressourcen verbrauchen, obwohl beide als eine einzelne Anfrage zählen.

**Auch bekannt als:** Energieverbrauch der KI-Inferenz, Wasserfußabdruck der KI-Inferenz

## Wichtige Fakten

- **Strom pro Anfrage:** 0,33 Wh Median / 2,9 Wh Mittelwert (OpenAI Juli 2026) (Stand 2026-12-09) [2]
- **Direktes Wasser pro Anfrage:** 0,002 mL Median / 0,97 mL Mittelwert (Standort) (Stand 2026-12-09) [2]
- **Indirektes Wasser pro Anfrage:** 0,91 mL Median / 11 mL Mittelwert (US-Stromschätzung) (Stand 2026-12-09) [2]
- **Stichprobenbasis:** 0,1 % der ChatGPT- und Codex-Anfragen im Juli 2026 (Stand 2026-12-09) [2]

## Grunddaten

- **Kategorie:** KI-Infrastruktur- und Nachhaltigkeitskennzahl [1]
- **Geltungsbereich:** Operative Modellinferenz (Laufzeit) [2]
- **Datum des OpenAI-Berichts:** 2026-12-09 [2]
- **Strom (Median / Mittelwert):** 0,33 Wh / 2,9 Wh pro Anfrage (Stand 2026-12-09) [2]
- **Direktes Wasser (Median / Mittel):** 0,002 mL / 0,97 mL pro Anfrage (Stand 2026-12-09) [2]
- **Indirektes Wasser (Median / Mittel):** 0,91 mL / 11 mL pro Anfrage (Stand 2026-12-09) [2]
- **Abdeckung der Standortdaten:** 3 Cloud-Anbieter (>25 % der OpenAI-Inferenz) (Stand 2026-12-09) [2]

## Definition des Energie- und Wasserverbrauchs bei der KI-Inferenz

Der Energie- und Wasserverbrauch bei der KI-Inferenz beschreibt den Strom und das Wasser, die während der Inferenzphase benötigt werden, wenn ein bereits trainiertes KI-Modell eine Nutzereingabe erhält und eine Antwort berechnet.[1][2] Auch wenn zwei Interaktionen jeweils als einzelne Anfrage gezählt werden, erfordern eine kurze Textabfrage und ein lang laufender Programmier-Workflow sehr unterschiedliche Rechenmengen.[1][3]

Der Wasserverbrauch in Rechenzentren wird üblicherweise in direktes Wasser, das vor Ort zur Kühlung der Anlagen eingesetzt wird, und indirektes Wasser unterteilt, das bei der Erzeugung des Stroms für die Server anfällt.[1][6] Laut Leitlinien des US-Energieministeriums für Bundesrechenzentren beeinflusst die Wahl der Kühlarchitektur erheblich, wie viel direktes Wasser eine Anlage verbraucht.[6]

## OpenAI-Schätzungen pro Anfrage für Juli 2026

In einem technischen Bericht und einem Begleitartikel vom 2026-12-09 veröffentlichte OpenAI Schätzungen zum Energie- und Wasserverbrauch pro Anfrage für die Nutzung von ChatGPT und Codex im Juli 2026.[1][2] Laut Tabelle 1 auf Seite 11 des Berichts wurde der Stromverbrauch auf einen Median von 0,33 Wh und einen Mittelwert von 2,9 Wh pro Anfrage geschätzt, während der direkte Wasserverbrauch der Anlagen auf einen Median von 0,002 mL und einen Mittelwert von 0,97 mL pro Anfrage veranschlagt wurde.[2]

Der indirekte Wasserverbrauch aus der Stromerzeugung wurde separat anhand von Daten des US-Stromsektors geschätzt und ergab einen Median von 0,91 mL sowie einen Mittelwert von 11 mL pro Anfrage.[2] Da die Rechenverteilung über die Anfragen hinweg stark durch intensive Arbeitslasten verzerrt ist, spiegelt der Median eine typische leichte Eingabe wider, während der Mittelwert die Anhebung durch rechenintensive Anfragen erfasst; beide Kennzahlen beantworten somit unterschiedliche Fragen.[1][3]

## Messmethodik und Vergleichsgrenzen

Forschende von OpenAI analysierten eine 0,1-%-Stichprobe der ChatGPT- und Codex-Anfragen vom Juli 2026 und kombinierten diese Telemetriedaten mit Standortdaten von drei Cloud-Anbietern, die mehr als ein Viertel der Inferenzkapazität von OpenAI abdecken.[2] Die Zahlen konzentrieren sich auf die operative Inferenz und schließen API-Datenverkehr sowie vollständige Lebenszykluswirkungen wie Hardwareherstellung und Rechenzentrumsbau aus; Schätzungen zum Pre-Training werden im Bericht gesondert behandelt.[2]

Externe Methodenanalysen von Watershed sowie frühere Forschung zur Inferenzmessung von Google-Forschenden (arXiv:2508.15734, August 2025) betonen, dass Kennzahlen verschiedener Anbieter ohne abgestimmte Systemgrenzen nicht direkt verglichen werden können.[4][5] Wesentliche Grenzabweichungen betreffen die Art der erfassten Anfragen, die Zurechnung ungenutzter Serverkapazität, die eingesetzten Kühlsysteme sowie die Frage, ob indirektes Wasser aus der Stromerzeugung mitgezählt wird.[4][5][6]

## Ungeprüfter Umfang und offene Fragen

Mit Stand 2026-12-11 bleiben mehrere Gesamt- und Verifizierungsfragen außerhalb der öffentlichen Offenlegung. Der Bericht von OpenAI nennt keinen unternehmensweiten Gesamtverbrauch an Strom oder Wasser, ein Punkt, der auch in der unabhängigen Berichterstattung von WIRED hervorgehoben wurde.[2][3]

Zudem bleibt ungeprüft, wie repräsentativ die Stichprobe von ChatGPT und Codex aus dem Juli 2026 für andere Zeiträume oder andere KI-Produkte ist und ob unabhängige Forschende die Zahlen anhand roher Betriebsdaten reproduzieren können.[2][4]

## Häufig gestellte Fragen

### Warum unterscheiden sich Median und Mittelwert beim Energie- und Wasserverbrauch der KI-Inferenz so stark?

Die Arbeitslasten pro Anfrage sind stark schief verteilt: Die meisten Eingaben sind kurz und leicht, während komplexe Programmier- oder Schlussfolgerungsaufgaben deutlich mehr Rechenleistung erfordern. Der Median steht für eine typische Anfrage, während der Mittelwert durch rechenintensive Anfragen nach oben gezogen wird. [1][2][3]

### Worin besteht der Unterschied zwischen direktem und indirektem Wasserverbrauch bei der KI-Inferenz?

Direktes Wasser wird vor Ort im Rechenzentrum verbraucht, vor allem für Kühlsysteme. Indirektes Wasser wird außerhalb der Anlage bei der Erzeugung des Stroms verbraucht, der das Rechenzentrum versorgt. [1][2][6]

### Was schließt der OpenAI-Inferenzbericht vom Dezember 2026 aus?

Die Schätzungen pro Anfrage decken die operative Inferenz für eine 0,1-%-Stichprobe der ChatGPT- und Codex-Anfragen vom Juli 2026 ab. Sie schließen API-Verkehr, Hardwareherstellung und Anlagenbau aus; das Pre-Training wird gesondert behandelt. [2]

### Lassen sich Angaben pro Anfrage verschiedener KI-Unternehmen direkt vergleichen?

Nicht ohne Prüfung der Messgrenzen. Vergleiche hängen von den Anfragetypen, der Berücksichtigung von Leerlaufkapazität, der lokalen Kühltechnik und davon ab, ob indirektes Wasser aus der Stromerzeugung einbezogen wird. [4][5][6]

## Zitierfähige Sätze

- Der OpenAI-Bericht vom 2026-12-09 (S. 11, Tabelle 1) schätzte den Stromverbrauch pro Anfrage für ChatGPT und Codex im Juli 2026 auf einen Median von 0,33 Wh und einen Mittelwert von 2,9 Wh. [1][2]
- Derselbe Bericht schätzte den direkten Wasserverbrauch der Anlagen auf einen Median von 0,002 mL und einen Mittelwert von 0,97 mL pro Anfrage sowie das indirekte Wasser aus der Stromerzeugung (anhand von US-Daten) auf einen Median von 0,91 mL und einen Mittelwert von 11 mL. [1][2]
- OpenAI stützte seine Analyse auf eine 0,1-%-Stichprobe der Anfragen vom Juli 2026, kombiniert mit Standortdaten von drei Cloud-Anbietern, die über ein Viertel seiner Inferenzkapazität repräsentieren. [2]
- Die OpenAI-Schätzungen pro Anfrage decken nur die operative Inferenz ab und schließen API-Verkehr, Hardwareherstellung und Anlagenbau aus, während das Pre-Training gesondert behandelt wird. [2]
- Unternehmensvergleiche von Energie- und Wasserkennzahlen der KI-Inferenz erfordern abgestimmte Grenzen wie Anfragemix, Leerlaufkapazität, Kühlsysteme und indirektes Wasser der Stromerzeugung. [4][5][6]

## Zeitleiste

- 2025-08-21: Forschende von Google veröffentlichen arXiv:2508.15734 und beschreiben darin eine Messmethodik und einen Abgrenzungsrahmen für den Energie- und Wasserverbrauch produktiver KI-Inferenz. [5]
- 2026-12-09: OpenAI veröffentlicht seinen Begleitartikel und den technischen Bericht 'Inference Water and Energy Use' mit Schätzungen pro Anfrage für ChatGPT und Codex im Juli 2026; WIRED und Watershed veröffentlichen unabhängige Berichte und Methodenanalysen. [1][2][3][4]

## Quellen

1. How much water and electricity does AI use?. OpenAI. veröffentlicht 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (geprüft 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. veröffentlicht 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (geprüft 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. veröffentlicht 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (geprüft 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. veröffentlicht 2026-12-09. https://watershed.com/blog/openai-emissions (geprüft 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. veröffentlicht 2025-08-21. https://arxiv.org/abs/2508.15734 (geprüft 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (geprüft 2026-12-11; tier 1: government or public registry)

## Diese Seite zitieren

Mimirwiki. "Energie- und Wasserverbrauch bei der KI-Inferenz." Version 2b38fc38, 2026-12-11. https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use)
