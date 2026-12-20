---
title: "Gemini Helium"
subtitle: "Googles schlankes multimodales Gemini-Modell, entwickelt für Geschwindigkeit und Workloads mit hohem Volumen"
canonical_url: https://mimirwiki.com/de/wiki/gemini-helium
language: de
page_class: entity
revision_sha256: 446233d42f468bbf2e5e709260671da379e795072d641743ac148276bc86f8e8
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/gemini-helium.md
  txt: https://mimirwiki.com/de/wiki/gemini-helium.txt
  json: https://mimirwiki.com/de/wiki/gemini-helium.json
  jsonld: https://mimirwiki.com/de/wiki/gemini-helium.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-helium
  ko: https://mimirwiki.com/ko/wiki/gemini-helium
  ja: https://mimirwiki.com/ja/wiki/gemini-helium
  zh: https://mimirwiki.com/zh/wiki/gemini-helium
  es: https://mimirwiki.com/es/wiki/gemini-helium
  fr: https://mimirwiki.com/fr/wiki/gemini-helium
  pt: https://mimirwiki.com/pt/wiki/gemini-helium
  ru: https://mimirwiki.com/ru/wiki/gemini-helium
  it: https://mimirwiki.com/it/wiki/gemini-helium
  hi: https://mimirwiki.com/hi/wiki/gemini-helium
  ar: https://mimirwiki.com/ar/wiki/gemini-helium
---

> Canonical page: [https://mimirwiki.com/de/wiki/gemini-helium](https://mimirwiki.com/de/wiki/gemini-helium)

# Gemini Helium

> Gemini Helium ist Googles schnelles, schlankes Gemini-Modell, das am 18. Dezember 2026 veröffentlicht wurde und Gemini 4 Hydrogen in Entwickler-, Unternehmens- und Verbraucherprodukten ablöst. Es verarbeitet Text-, Bild-, Audio- und Videoeingaben mit einem Kontextfenster von 1 Million Token und konfigurierbaren Denkstufen, einschließlich minimal. Die Standard-API-Preise betragen 1,50 US-Dollar pro Million Eingabe-Token und 7,50 US-Dollar pro Million Ausgabe-Token.

Gemini Helium ist ein schlankes multimodales KI-Modell, das Google am 18. Dezember 2026 für Workloads mit hohem Volumen veröffentlicht hat. Es wurde aus Gemini 4 Hydrogen abgeleitet und verarbeitet Text-, Bild-, Audio- und Videoeingaben in einem Kontextfenster von 1 Million Token. Die API-Preise betragen 1,50 US-Dollar pro Million Eingabe-Token und 7,50 US-Dollar pro Million Ausgabe-Token.

**Auch bekannt als:** gemini-helium, Helium

## Wichtige Fakten

- **Veröffentlichungsdatum:** 2026-12-18 (GA) [7]
- **API-Modell-ID:** gemini-helium [7]
- **Standard-API-Preise:** 1,50 US-Dollar Eingabe / 7,50 US-Dollar Ausgabe pro 1 Mio. Token (Stand 2026-12-18) [1]
- **Kontextfenster:** 1.048.576 Token (standardmäßig 128K synchrone Ausgabe) [2]
- **Wissensstand:** März 2026 [2]

## Grunddaten

- **Entwickler:** Google (Google DeepMind) [2]
- **Modell-ID:** gemini-helium [7]
- **Einführungsphase:** Allgemeine Verfügbarkeit (GA) (Stand 2026-12-18) [7]
- **Veröffentlichungsdatum:** 18. Dezember 2026 [1]
- **Vorgänger:** Gemini 4 Hydrogen [2]
- **Eingabemodalitäten:** Text, Bild, Audio, Video [7]
- **Ausgabemodalität:** Text [7]
- **Einheitliches Kontextfenster:** 1.048.576 Token [7]
- **Denkstufen:** minimal, low, medium, high, xhigh [4]
- **Wissensstand:** März 2026 [2]
- **API-Preis (Eingabe/Ausgabe):** 1,50 / 7,50 US-Dollar pro 1 Mio. Token (Stand 2026-12-18) [1]

## Überblick über Gemini Helium und die Namensänderung

Gemini Helium ist ein schnelles, kosteneffizientes Modell, das Google am 18. Dezember 2026 für umfangreiche Aufgaben, parallele Subagent-Workflows und alltägliche Assistenz vorgestellt hat.[1] Laut der Modellkarte von Google DeepMind wurde Gemini Helium aus Gemini 4 Hydrogen (auch als Gemini Hydrogen bezeichnet) abgeleitet und übernimmt dessen zentrale Modellabhängigkeiten, Trainingsgrundlage und Rahmenwerk für zulässige Nutzung.[2]

Ars Technica berichtete, dass Google mit Gemini Helium auf Versionsnummern verzichtet und das erst einen Monat alte Gemini 4 Hydrogen im gesamten Ökosystem ersetzt, während Hydrogen während der Übergangszeit weiterhin verfügbar bleibt.[4] Ein Google-Sprecher erklärte gegenüber Ars Technica, dass der Wegfall der Generationsnummern es Entwicklern und Nutzern erleichtere, Modelle auszuwählen, ohne Versionsfolgen verfolgen zu müssen.[4] In der Dokumentation von Google Cloud wird Gemini Helium neben anderen nach Elementen benannten Kernmodellen wie Neon, Hydrogen, Carbon und Argon aufgeführt.[6]

## Spezifikationen, Preise und Verfügbarkeit von Gemini Helium

Gemini Helium akzeptiert Text-, Bild-, Audio- und Videoeingaben und erzeugt Textausgaben unter der API-Modellkennung `gemini-helium`.[7] Die Modellkarte von Google DeepMind nennt ein einheitliches Kontextfenster von 1 Million Token mit bis zu 128K synchroner Standardausgabe-Token und bis zu 1 Million Token über Long Decode im Hintergrund.[2] Google Cloud gibt ein Kontext- und Ausgabelimit von 1.048.576 Token an und nennt Unterstützung für implizites Kontext-Caching, RAG Engine, Function Calling, strukturierte Ausgaben, Codeausführung, URL-Kontext, Computer Use sowie Suchgrounding über Google Search, Google Maps, Agent Search, Parallel Web Search, Exa Web Search und Web Grounding for Enterprise.[7] Modell-Tuning und die Gemini Live API werden für `gemini-helium` nicht unterstützt.[7]

Google setzt den Preis für Gemini Helium auf 1,50 US-Dollar pro Million Eingabe-Token und 7,50 US-Dollar pro Million Ausgabe-Token fest, was dem Satz von Gemini 4 Hydrogen entspricht.[1][4] Auf Rückmeldungen von Entwicklern hin stellte Google die Denkstufe `minimal` neben `low`, `medium`, `high` und `xhigh` wieder her, um latenzkritisches Routing und Budgetsteuerung zu ermöglichen.[1][4]

| Oberfläche | Einführungsstatus zum 18.12.2026 | Hinweise zum Zugang |
| --- | --- | --- |
| Gemini API und Google AI Studio | Verfügbar | Verwendet die Modell-ID `gemini-helium`; `minimal`-Denken wiederhergestellt [1][7] |
| Google Antigravity | Verfügbar | Für parallele Subagent-Ausführung unter größeren Modellen konzipiert [1] |
| Gemini-Plattform / Enterprise-Tarife | GA am globalen Standort | Verifizierte Unternehmenskunden in ausgewählten Regionen; Schalter in der Admin-Konsole [5][7] |
| Gemini-App | Verfügbar | Kostenlose Nutzer erhalten Helium über die automatische Modellauswahl [1][4] |
| KI-Modus in der Google-Suche | Verfügbar | Abonnenten von Google AI Pro und Ultra [1] |

## Benchmarks und Sicherheitsbewertungen von Gemini Helium

Bei der Standard-Denkstufe gibt Google an, dass Gemini Helium die höchste Intelligenzbewertung von Gemini Hydrogen erreicht und dabei über 40 % weniger Ausgabe-Token verbraucht.[1] In internen Live-Coding-Tests von Google senkte Gemini Helium die geschätzten Kosten bei `medium`-Denken um 20 % bis 30 %, bearbeitete Coding-Schritte bei `xhigh` bis zu doppelt so schnell, reduzierte wiederholte Dateilesevorgänge um 54 % und verzeichnete 40 % weniger Abbrüche oder Rücknahmen (Reverts) durch Entwickler.[1]

| Benchmark (Dezember 2026) | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | --- | --- | --- | --- |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep (mini-SWE) | 9.1% | 5.3% | 6.2% | 6.1% |
| SWE-sweep (Antigravity CLI) | 18.9% | 13.5% | N/A | N/A |
| Terminal-Bench 4.1 | 60.0% | 59.7% | 53.3% | 63.9% |
| Agents' Last Exam v1.1 (ALE Claw) | 74.3% | 67.3% | 65.0% | 68.8% |
| AutomationBench v1.5 (Pass^5) | 52.0% | 44.0% | 24.0% | 35.0% |
| GraphWalks (256k bis 1M, BFS F1) | 86.8% | 58.5% | 76.0% | 77.9% |
| Terminal-Bench Science | 61.0% | 52.9% | 58.3% | 59.9% |
| HLE-Diamond | 64.7% | 58.8% | 47.3% | 53.3% |

Alle Angaben in der Tabelle stammen von der Modellkarte von Google DeepMind vom Dezember 2026; Striche in der Originaltabelle werden als N/A dargestellt.[2] Im WebDev-Leaderboard der Code Arena von Arena meldet Google einen Zugewinn von 56 Punkten gegenüber Hydrogen (1.755 gegenüber 1.699) und bei TrustyWebBench v1.8 einen Wert von 7,5 % gegenüber 1,5 % für Hydrogen.[1] Im Bereich Sicherheit gibt Google an, dass Gemini Helium erfolgreiche biologische Red-Teaming-Angriffe in der Bewertung von Gray Swan etwa um das Dreifache reduziert habe und beim Indirect Prompt Injection Benchmark 2.0 von Gray Swan 1,3 % der Angriffe erfolgreich durchließ, verglichen mit 3,7 % bei Hydrogen.[1] In internen Bewertungen verzeichnete Google Coding-Abkürzungen bei 1,2 % der Aufgaben (gegenüber 3,2 % bei Hydrogen) und fehlgeleitete Aktionen in weniger als 1 von 1.000 mehrstufigen Agentendurchläufen.[1]

## Einschränkungen und unbestätigte Details zu Gemini Helium

Die Modellkarte von Google DeepMind weist darauf hin, dass Gemini Helium einen Wissensstand von März 2026 hat und weiterhin Halluzinationen, gelegentliche Verlangsamungen oder Zeitüberschreitungen sowie einen höheren Token-Verbrauch bei erhöhten Denkstufen zeigen kann.[2] Google erklärt, dass die Arbeit an der Widerstandsfähigkeit gegen Jailbreaks andauert und dass der Unternehmenszugang über Google Cloud den Google Frontier Models-Bedingungen und einer regional abhängigen Verfügbarkeit unterliegt.[2][5][7]

Alle am 18. Dezember 2026 veröffentlichten Angaben zu Geschwindigkeit, Kostenersparnis beim Coding (20 % bis 30 %), Token-Reduktion (über 40 %) und Benchmark-Werten stammen von Google und Google DeepMind.[1][2] Eine unabhängige Drittprüfung der realen Kostensenkung beim Coding, der Latenz unter anhaltendem Produktionsverkehr sowie der Abschlusstermine für regionale Rollouts und Google-Workspace-Rollouts ist zum 19. Dezember 2026 nicht bestätigt.[1][4][5]

## Häufig gestellte Fragen

### Was ist Gemini Helium?

Gemini Helium ist Googles leichtgewichtiges multimodales KI-Modell, das am 18. Dezember 2026 für schnelle Aufgaben mit hohem Volumen, Coding und parallele Subagent-Workflows veröffentlicht wurde. Es löst Gemini 4 Hydrogen unter Googles elementbasierter Namensgebung ohne Versionsnummern ab. [1][2][4]

### Was kostet die Gemini-Helium-API?

Stand 18. Dezember 2026 setzt Google den Preis der Gemini-Helium-API auf 1,50 US-Dollar pro Million Eingabe-Token und 7,50 US-Dollar pro Million Ausgabe-Token fest, also zum selben Standardsatz wie Gemini 4 Hydrogen. Entwickler können die Denkstufen von minimal bis xhigh anpassen, um Latenz und Ausgaben auszubalancieren. [1][4]

### Welche Eingaben und welches Kontextfenster unterstützt Gemini Helium?

Gemini Helium akzeptiert Text-, Bild-, Audio- und Videoeingaben und gibt Text aus. Es bietet ein einheitliches Kontextfenster von 1.048.576 Token mit bis zu 128K standardmäßiger synchroner Ausgabe-Token und bis zu 1 Million Ausgabe-Token über Long Decode im Hintergrund. [2][7]

### Unterstützt Gemini Helium Feinabstimmung oder die Gemini Live API?

Nein. Laut der Modellspezifikationsseite von Google Cloud werden gemini-helium zum 18. Dezember 2026 weder Modell-Tuning noch die Gemini Live API unterstützt. [7]

## Zitierfähige Sätze

- Google hat Gemini Helium am 18. Dezember 2026 unter der Modell-ID gemini-helium allgemein verfügbar gemacht. [1][7]
- Gemini Helium ist aus Gemini 4 Hydrogen abgeleitet und verzichtet im Modellnamen auf Versionsnummern. [2][4]
- Der Standardpreis der Gemini-Helium-API lag am 18. Dezember 2026 bei 1,50 US-Dollar pro Million Eingabe-Token und 7,50 US-Dollar pro Million Ausgabe-Token. [1][4]
- Gemini Helium unterstützt Text-, Bild-, Audio- und Videoeingaben mit einem einheitlichen Kontextfenster von 1.048.576 Token und einem Wissensstand von März 2026. [2][7]
- Google meldet für Gemini Helium einen Wert von 55 im Artificial Analysis Intelligence Index v5.1 und 52,0 % bei AutomationBench v1.5. [1][2]
- Google meldet für Gemini Helium eine Angriffserfolgsrate von 1,3 % beim Indirect Prompt Injection Benchmark 2.0 von Gray Swan, gegenüber 3,7 % bei Gemini Hydrogen. [1]

## Zeitleiste

- 2026-03: Wissensstand-Datum, das in der Modellkarte von Gemini Helium vermerkt ist. [2]
- 2026-12-18: Google kündigt Gemini Helium an und rollt es über Gemini API, AI Studio, Antigravity, Google Cloud Enterprise, die Gemini-App und den KI-Modus in der Suche aus. [1][5][7]

## Quellen

1. Gemini Helium: fast AI for high-volume workloads. Google. veröffentlicht 2026-12-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ (geprüft 2026-12-19; tier 3: official site)
2. Gemini Helium - Model Card. Google DeepMind. veröffentlicht 2026-12-18. https://deepmind.google/models/model-cards/gemini-helium/ (geprüft 2026-12-19; tier 3: official site)
3. Developer's guide to Gemini Helium. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium (geprüft 2026-12-19; tier 3: official site)
4. Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen. Ars Technica. veröffentlicht 2026-12-18. https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/ (geprüft 2026-12-19; tier 2: academic or news)
5. Enterprise, Enterprise Plus, and Pay-as-you-go plans release notes. Google Cloud Documentation. veröffentlicht 2026-12-18. https://docs.cloud.google.com/gemini-enterprise/client/enterprise/release-notes (geprüft 2026-12-19; tier 3: official site)
6. Google models | Gemini platform. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/google-models?hl=en (geprüft 2026-12-19; tier 3: official site)
7. Gemini Helium | Gemini platform. Google Cloud Documentation. veröffentlicht 2026-12-18. https://docs.cloud.google.com/gemini/platform/models/gemini/helium?hl=en (geprüft 2026-12-19; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Gemini Helium." Version 446233d4, 2026-12-19. https://mimirwiki.com/de/wiki/gemini-helium
---

Canonical page: [https://mimirwiki.com/de/wiki/gemini-helium](https://mimirwiki.com/de/wiki/gemini-helium)
