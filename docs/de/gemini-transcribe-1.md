---
title: "Gemini Transcribe 1"
subtitle: "Google-Modellfamilie zur automatischen Spracherkennung für aufgezeichnete und Live-Audiodaten"
canonical_url: https://mimirwiki.com/de/wiki/gemini-transcribe-1
language: de
page_class: entity
revision_sha256: a3a8780a3b03c018a383902c83a40d88926a165d84d27dda9714127a993724e4
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/de/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/de/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/de/wiki/gemini-transcribe-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-transcribe-1
  ko: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
  ja: https://mimirwiki.com/ja/wiki/gemini-transcribe-1
  zh: https://mimirwiki.com/zh/wiki/gemini-transcribe-1
  es: https://mimirwiki.com/es/wiki/gemini-transcribe-1
  fr: https://mimirwiki.com/fr/wiki/gemini-transcribe-1
  pt: https://mimirwiki.com/pt/wiki/gemini-transcribe-1
  ru: https://mimirwiki.com/ru/wiki/gemini-transcribe-1
  it: https://mimirwiki.com/it/wiki/gemini-transcribe-1
  hi: https://mimirwiki.com/hi/wiki/gemini-transcribe-1
  ar: https://mimirwiki.com/ar/wiki/gemini-transcribe-1
---

> Canonical page: [https://mimirwiki.com/de/wiki/gemini-transcribe-1](https://mimirwiki.com/de/wiki/gemini-transcribe-1)

# Gemini Transcribe 1

> Gemini Transcribe 1 ist Googles am 2026-12-10 (17:00 UTC) eingeführte Modellfamilie für automatische Spracherkennung (ASR). Sie kombiniert Gemini Transcribe 1 für aufgezeichnetes Audio (bis zu 8 Stunden pro Eingabe, Zeitstempel auf Wortebene, 93 Sprachen) mit Gemini Transcribe Live 1 für Echtzeit-Audio-Streaming (bis zu 10 Minuten pro Verbindung mit Sitzungsfortsetzung, 88 Sprachen). Die Sprecherdiarisierung unterstützt bis zu 8 Sprecher bei kurzen Clips innerhalb der dokumentierten Grenzen.

Gemini Transcribe 1 ist eine von Google am 2026-12-10 um 17:00 UTC angekündigte Modellfamilie für automatische Spracherkennung (ASR). Gemini Transcribe 1 transkribiert vorab aufgezeichnetes Audio bis zu 8 Stunden pro Eingabe mit Zeitstempeln auf Wortebene, während Gemini Transcribe Live 1 vorläufige und endgültige Transkripte für Live-Audio streamt. Die Modelle unterstützen 93 aufgezeichnete und 88 Live-Sprachen, einschließlich Koreanisch.

**Auch bekannt als:** Gemini Transcribe Live 1, Google Gemini Transcribe 1

## Wichtige Fakten

- **Entwickler:** Google / Google DeepMind [1]
- **Veröffentlichungsdatum:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **Maximale Eingabelänge:** 8 Stunden (aufgezeichnet); 10 Min./Verb. (Live) (Stand 2026-12-11) [2]
- **Sprachabdeckung:** 93 aufgezeichnet / 88 Live (inkl. Koreanisch) (Stand 2026-12-11) [3]

## Grunddaten

- **Modellfamilie:** Gemini Transcribe 1 / Live 1 [1]
- **Entwickler:** Google / Google DeepMind [3]
- **Aufgabe:** Automatische Spracherkennung (ASR) [1]
- **Angekündigt:** 2026-12-10 17:00 UTC [1]
- **Limit für Aufzeichnungen:** Bis zu 8 Stunden pro Eingabe (Stand 2026-12-11) [2]
- **Limit für Live-Verbindungen:** Bis zu 10 Minuten pro Verbindung (Stand 2026-12-11) [2]
- **Unterstützte Sprachen:** 93 (aufgezeichnet), 88 (Live) (Stand 2026-12-11) [3]
- **Vertriebskanäle:** Google Cloud und Gemini API [7]

## Überblick zu Gemini Transcribe 1

Gemini Transcribe 1 ist Googles Modellfamilie für automatische Spracherkennung (ASR), die am 2026-12-10 um 17:00 UTC (2026-12-11 um 02:00 KST) angekündigt wurde.[1][7] Die Familie besteht aus zwei spezialisierten Varianten: Gemini Transcribe 1 für vorab aufgezeichnete Audiodateien und Gemini Transcribe Live 1 für Echtzeit-Sprachstreaming.[1][7]

Google stellt die Modelle über Google Cloud und die Gemini API bereit, wobei separate Dokumentationen die Plattformverfügbarkeit, Modellkennungen sowie die API-Preise für Audioeingabe und Textausgabe regeln.[2][4][7]

## Aufgezeichnetes Audio und Sprecherdiarisierung bei Gemini Transcribe 1

Gemini Transcribe 1 verarbeitet einzelne aufgezeichnete Audioeingaben mit einer Länge von bis zu 8 Stunden und erzeugt Zeitstempel auf Wortebene.[2] Laut Googles Model Card und Dokumentation unterstützt das Aufzeichnungsmodell 93 Sprachen einschließlich Koreanisch, wobei ein Teil der Sprachen als experimentell eingestuft ist.[2][3]

Die Sprecherdiarisierung (Trennung von Äußerungen nach Sprechern) unterstützt bis zu 8 Sprecher ausschließlich bei kurzen Aufnahmen.[1][2][3] Googles Ankündigungsbeitrag und Model Card geben dieses Limit als unter 15 Minuten an, während die Google-Cloud-Dokumentation bis zu 15 Minuten nennt und die Diarisierung für drei oder mehr Sprecher als experimentelle Funktion kennzeichnet.[1][2][3]

## Echtzeit-Transkription mit Gemini Transcribe Live 1

Gemini Transcribe Live 1 transkribiert laufende Sprache in Echtzeit und liefert während des Sprechens sowohl vorläufige als auch endgültige Transkripte zurück.[1][2] Das Live-Modell unterstützt 88 Sprachen einschließlich Koreanisch, wobei einige Sprachen als experimentell ausgewiesen sind.[3]

Die Google-Cloud-Dokumentation legt eine maximale Dauer von 10 Minuten pro Streaming-Verbindung sowie Anforderungen zur Sitzungsfortsetzung für längere Echtzeitsitzungen fest.[2]

## Externe Bewertung und nicht verifizierter Umfang von Gemini Transcribe 1

Der unabhängige Benchmark-Tracker Artificial Analysis führt Gemini Transcribe 1 auf seiner Bestenliste für nicht-streamende Spracherkennung auf und veröffentlicht seine Bewertungsmethodik für Speech-to-Text einschließlich der Testbereiche für die Wortfehlerrate (WER).[5][6]

Mit Stand vom 2026-12-11 lassen sich die reale Transkriptionsgenauigkeit über alle Sprachen, Akzente und Telefoniebedingungen hinweg sowie tatsächliche Kundenabrechnungsbeträge über verschiedene Bereitstellungswege nicht allein aus Benchmark-Datensätzen oder Listenpreisannahmen verallgemeinern.[4][6]

## Häufig gestellte Fragen

### Worin besteht der Unterschied zwischen Gemini Transcribe 1 und Gemini Transcribe Live 1?

Gemini Transcribe 1 transkribiert vorab aufgezeichnetes Audio bis zu 8 Stunden pro Eingabe mit Zeitstempeln auf Wortebene in 93 Sprachen, während Gemini Transcribe Live 1 Live-Streaming-Audio mit vorläufigen und endgültigen Ergebnissen in 88 Sprachen verarbeitet. [1][2][3]

### Welche Einschränkungen gelten für die Sprecherdiarisierung in Gemini Transcribe 1?

Die Sprecherdiarisierung für bis zu 8 Sprecher gilt nur für kurze Aufnahmen (unter 15 Minuten im Blogbeitrag und in der Model Card; bis zu 15 Minuten in der Google-Cloud-Dokumentation), und die Diarisierung für drei oder mehr Sprecher ist in der Cloud-Dokumentation als experimentell markiert. [1][2][3]

### Wie lange kann eine Streaming-Verbindung von Gemini Transcribe Live 1 laufen?

Die Google-Cloud-Dokumentation gibt bis zu 10 Minuten pro Verbindung an, mit Anforderungen zur Sitzungsfortsetzung für eine Weiterführung über dieses Zeitfenster hinaus. [2]

### Unterstützt Gemini Transcribe 1 Koreanisch?

Ja. Koreanisch gehört zu den 93 von Gemini Transcribe 1 unterstützten Sprachen und den 88 von Gemini Transcribe Live 1 unterstützten Sprachen, wobei einige unterstützte Sprachen experimentell sind. [3]

## Zitierfähige Sätze

- Google kündigte die Modelle zur automatischen Spracherkennung Gemini Transcribe 1 und Gemini Transcribe Live 1 am 2026-12-10 um 17:00 UTC an. [1][7]
- Gemini Transcribe 1 unterstützt bis zu 8 Stunden aufgezeichnetes Audio pro einzelner Eingabe mit Zeitstempeln auf Wortebene in 93 Sprachen einschließlich Koreanisch. [2][3]
- Die Sprecherdiarisierung für bis zu 8 Sprecher gilt nur für kurze Clips (unter 15 Minuten in der Model Card, bis zu 15 Minuten in der Cloud-Dokumentation), wobei 3 oder mehr Sprecher in der Cloud-Dokumentation als experimentell gekennzeichnet sind. [1][2][3]
- Gemini Transcribe Live 1 liefert vorläufige und endgültige Streaming-Transkripte in 88 Sprachen, wobei Google Cloud ein Limit von 10 Minuten pro Verbindung sowie Regeln zur Sitzungsfortsetzung dokumentiert. [2][3]
- Artificial Analysis führt Gemini Transcribe 1 gemäß seiner veröffentlichten ASR-Bewertungsmethodik auf seiner Bestenliste für nicht-streamende Spracherkennung auf. [5][6]

## Zeitleiste

- 2026-12-10: Google kündigt Gemini Transcribe 1 und Gemini Transcribe Live 1 um 17:00 UTC an und aktualisiert die Google-Cloud-Dokumentation sowie das Gemini-API-Changelog. [1][2][7]

## Quellen

1. Gemini Transcribe 1 launch announcement. Google. veröffentlicht 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (geprüft 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. veröffentlicht 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (geprüft 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (geprüft 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (geprüft 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (geprüft 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (geprüft 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. veröffentlicht 2026-12-10. https://aistudio.google.com/docs/changelog (geprüft 2026-12-11; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Gemini Transcribe 1." Version a3a8780a, 2026-12-11. https://mimirwiki.com/de/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/de/wiki/gemini-transcribe-1](https://mimirwiki.com/de/wiki/gemini-transcribe-1)
