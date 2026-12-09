---
title: "MiniMax M4"
subtitle: "Nativ multimodales Basismodell mit Mixture-of-Experts-Architektur, das MiniMax im Dezember 2026 veröffentlichte"
canonical_url: https://mimirwiki.com/de/wiki/minimax-m4
language: de
page_class: entity
revision_sha256: 0dc0235370c5ec83024f543708ad06d4da0f5c662521d89899257e45af1fa88b
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/minimax-m4.md
  txt: https://mimirwiki.com/de/wiki/minimax-m4.txt
  json: https://mimirwiki.com/de/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/de/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/de/wiki/minimax-m4](https://mimirwiki.com/de/wiki/minimax-m4)

# MiniMax M4

> MiniMax stellte am 3. Dezember 2026 sein nativ multimodales Flaggschiffmodell MiniMax M4 mit Mixture-of-Experts-Architektur (MoE) vor. Es hat 2,74 Billionen Parameter, davon 66 Milliarden aktive pro Token, und ein Kontextfenster von einer Million Tokens. Das Modell ist für den Betrieb auf unterschiedlichen Chipplattformen bei begrenzter Rechenleistung ausgelegt. Stand 6. Dezember 2026 ist es über die MiniMax-API (0,80 US-Dollar für Eingabe und 3,10 US-Dollar für Ausgabe je Million Tokens), M Plan und MiniMax Code verfügbar. Offene Modellgewichte sind angekündigt.

MiniMax M4 (Modell-ID: MiniMax-M4) ist ein nativ multimodales KI-Modell mit Mixture-of-Experts-Architektur (MoE), das MiniMax mit Sitz in Shanghai entwickelt hat. Es verfügt über insgesamt 2,74 Billionen Parameter, von denen pro Token 66 Milliarden aktiv sind, und über ein Kontextfenster von einer Million Tokens.

**Auch bekannt als:** MiniMax-M4

## Wichtige Fakten

- **Entwickler:** MiniMax (Shanghai, China) [7]
- **Veröffentlichungsdatum:** 2026-12-03 (API und Plattform) [3]
- **Parameterzahl:** 2,74 Billionen insgesamt / 66 Milliarden aktiv pro Token (MoE) [1]
- **Kontextfenster:** 1.000.000 Tokens [5]
- **API-Preise:** 0,80 US-Dollar für Eingabe / 3,10 US-Dollar für Ausgabe je Million Tokens (Stand 2026-12-03) [4]

## Grunddaten

- **Entwickler:** MiniMax [1]
- **Modell-ID:** MiniMax-M4 [5]
- **Architektur:** Nativ multimodale Mixture-of-Experts-Architektur (MoE) [1]
- **Parameter insgesamt:** 2,74 Billionen [1]
- **Aktive Parameter:** 66 Milliarden pro Token [1]
- **Kontextfenster:** 1.000.000 Tokens [5]
- **API-Kompatibilität:** Kompatibel mit Anthropic und OpenAI [5]
- **Status der Modellgewichte:** Offene Modellgewichte zur späteren Veröffentlichung angekündigt (Stand 2026-12-06) [5]

## Architektur von MiniMax M4 und Auslegung für begrenzte Rechenressourcen

MiniMax M4 ist ein nativ multimodales Mixture-of-Experts-Modell (MoE) mit insgesamt 2,74 Billionen Parametern, von denen pro Token 66 Milliarden aktiviert werden. So erreicht das Modell eine hohe Kapazität, ohne bei jedem Token den Rechenaufwand einer dichten Inferenz zu verursachen.[1][5][7] Es unterstützt ein Kontextfenster von 1.000.000 Tokens. Über den Parameter `effort` lässt sich die Tiefe der Schlussfolgerungen einstellen.[5]

In einem Forschungsbeitrag vom 4. Dezember 2026 erklärte MiniMax, M4 sei durch die gemeinsame Auslegung von Hard- und Software für unterschiedliche Chipfamilien entwickelt worden. Architekturkomponenten wie MSA2 und MFlashKV sollten die Abhängigkeit von der Kapazität des Hochbandbreitenspeichers (High Bandwidth Memory, HBM) verringern und zugleich die Effizienz von Training und Inferenz ausbalancieren. Bestärkendes Lernen und Evaluation machten laut MiniMax 30 bis 40 % des gesamten Rechenaufwands für Forschung und Entwicklung aus.[1]

## API-Zugang, Preise und Status der Modellgewichte von MiniMax M4

MiniMax stellte MiniMax M4 am 3. Dezember 2026 über die MiniMax-API, M-Plan-Abonnements und MiniMax Code bereit. Die API unterstützt sowohl einen Anthropic-kompatiblen (`https://api.minimax.io/anthropic`) als auch einen OpenAI-kompatiblen Endpunkt (`https://api.minimax.io/v1`).[3][5]

Laut der Preisdokumentation von MiniMax vom 3. Dezember 2026 kostet MiniMax-M4 0,80 US-Dollar pro Million Eingabetokens, 3,10 US-Dollar pro Million Ausgabetokens und 0,05 US-Dollar pro Million Tokens, die aus dem Prompt-Cache gelesen werden. Bei MiniMax-M3.1-Flash liegen die Preise für Eingabe und Ausgabe bei 0,15 beziehungsweise 0,60 US-Dollar pro Million Tokens.[4] MiniMax bezeichnet M4 als Flaggschiffmodell mit offenen Gewichten und stellt den technischen Bericht in einem öffentlichen GitHub-Repository bereit. Laut offizieller Dokumentation sollen die herunterladbaren Modellgewichte zu einem späteren Zeitpunkt folgen.[2][5][6]

## Evaluationen des Entwicklers und vorgesehene Einsatzbereiche

Laut MiniMax ist M4 für mehrstufige Arbeitsabläufe mit Werkzeugnutzung ausgelegt. Zu den Einsatzbereichen zählen Programmierung, rekursive Selbstverbesserung (Recursive Self-Improvement, RSI), Chipentwurf und Entwurf analoger Schaltungen, Finanzen und Wirtschaft, Computerbedienung sowie 3D-Modellierung, Gaming und Videoproduktion.[1][5][7] VentureBeat berichtete, dass MiniMax in seinem 78-seitigen technischen Bericht 30 Evaluationen vorstellte und für 27 Benchmarks Bestwerte unter Modellen mit offenen Gewichten angab. Dazu zählten 33,0 bei FrontierCode-AA 2.0, 44,0 bei SWE-Marathon v1.2 und 80,0 bei OSWorld v2.1.[7] Die Zahlen stammen aus Evaluationen des Entwicklers. Unabhängige Wiederholungen durch Dritte liegen diesen Angaben nicht zugrunde.[1][7]

## Unbestätigte Angaben zur Veröffentlichung, Stand 6. Dezember 2026

Stand 6. Dezember 2026 waren der genaue Veröffentlichungstermin für die herunterladbaren Modellgewichte von MiniMax M4, die endgültigen Lizenzbedingungen für die offenen Gewichte und unabhängige Wiederholungen der Benchmarktests durch Dritte unbestätigt.[2][5][7]

## Häufig gestellte Fragen

### Warum unterscheiden sich bei MiniMax M4 die Gesamtzahl der Parameter und die Zahl der aktiven Parameter?

MiniMax M4 nutzt eine Mixture-of-Experts-Architektur (MoE) mit insgesamt 2,74 Billionen Parametern. Pro Token werden nur 66 Milliarden Parameter aktiviert, um Modellkapazität und Inferenzeffizienz auszubalancieren. [1][7]

### Wie können Entwickler auf MiniMax M4 zugreifen?

Stand 6. Dezember 2026 ist MiniMax M4 über die kostenpflichtige MiniMax-API mit Anthropic- und OpenAI-kompatiblen Endpunkten sowie über M Plan und MiniMax Code verfügbar. Offene Modellgewichte zum Herunterladen sind für einen späteren Zeitpunkt angekündigt. [5][7]

### Wie viel kostet die API-Nutzung von MiniMax-M4?

Stand 3. Dezember 2026 nennt MiniMax für MiniMax-M4 API-Preise von 0,80 US-Dollar pro Million Eingabetokens, 3,10 US-Dollar pro Million Ausgabetokens und 0,05 US-Dollar pro Million Tokens, die aus dem Prompt-Cache gelesen werden. [4]

### Sind die Benchmark-Ergebnisse von MiniMax M4 unabhängig bestätigt?

Die veröffentlichten Ergebnisse aus 30 Evaluationen stammen aus dem technischen Bericht und dem Blogbeitrag von MiniMax. Stand 6. Dezember 2026 waren unabhängige Wiederholungen durch Dritte unbestätigt. [1][7]

## Zitierfähige Sätze

- MiniMax M4 ist ein nativ multimodales Mixture-of-Experts-Modell mit insgesamt 2,74 Billionen Parametern, 66 Milliarden aktiven Parametern pro Token und einem Kontextfenster von einer Million Tokens. [1][5]
- MiniMax stellte MiniMax M4 am 3. Dezember 2026 über die MiniMax-API, M Plan und MiniMax Code bereit und kündigte herunterladbare Modellgewichte für einen späteren Zeitpunkt an. [3][5]
- Stand 3. Dezember 2026 kostet MiniMax-M4 über die API 0,80 US-Dollar pro Million Eingabetokens, 3,10 US-Dollar pro Million Ausgabetokens und 0,05 US-Dollar pro Million Tokens, die aus dem Cache gelesen werden. [4]
- Laut MiniMax entfielen bei der Entwicklung von M4 30 bis 40 % des gesamten Rechenaufwands für Forschung und Entwicklung auf bestärkendes Lernen und Evaluation. [1]
- Der technische Bericht von MiniMax bewertet M4 anhand von 30 Benchmarks. Zu den vom Entwickler angegebenen Ergebnissen zählen 80,0 bei OSWorld v2.1 und 44,0 bei SWE-Marathon v1.2. [7]

## Zeitleiste

- 2026-06-01: MiniMax veröffentlicht MiniMax M3 für Schlussfolgerungen in agentischen Anwendungen, Programmierung und Arbeitsabläufe mit langen Kontexten. [3]
- 2026-10-19: MiniMax veröffentlicht MiniMax M3.1 Flash als multimodales Programmiermodell mit offenen Gewichten. [3]
- 2026-12-03: MiniMax stellt MiniMax M4 auf seiner API-Plattform sowie über M Plan und MiniMax Code bereit. Die Preise betragen 0,80 US-Dollar für Eingabe und 3,10 US-Dollar für Ausgabe je Million Tokens. [3][4][5]
- 2026-12-04: MiniMax Research veröffentlicht den technischen Blogbeitrag zu MiniMax M4, der die gemeinsame Auslegung von Hard- und Software für unterschiedliche Chipfamilien erläutert. [1]

## Quellen

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. veröffentlicht 2026-12-04. https://www.minimax.io/blog/m4 (geprüft 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (geprüft 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. veröffentlicht 2026-12-03. https://platform.minimax.io/docs/release-notes/models (geprüft 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. veröffentlicht 2026-12-03. https://platform.minimax.io/docs/pricing/overview (geprüft 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. veröffentlicht 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (geprüft 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (geprüft 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. veröffentlicht 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (geprüft 2026-12-06; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "MiniMax M4." Version 0dc02353, 2026-12-06. https://mimirwiki.com/de/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/de/wiki/minimax-m4](https://mimirwiki.com/de/wiki/minimax-m4)
