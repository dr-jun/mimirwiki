---
title: "Agnes Video 3.0 Preview"
subtitle: "Vorschaumodell von Agnes AI zur Text-zu-Video-Generierung mit 1080p-Audio-Video-Ausgabe per API"
canonical_url: https://mimirwiki.com/de/wiki/agnes-video-3
language: de
page_class: entity
revision_sha256: 9af56a66a9bb832bafd0ecb088d16aaac3798299b98c2f8c79d07bd609251e1d
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/de/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/de/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/de/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/de/wiki/agnes-video-3](https://mimirwiki.com/de/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> Im Dezember 2026 gab Agnes AI bekannt, dass Agnes Video 3.0 Preview auf dem Text-zu-Video-Leaderboard AA-Video-T2V v2.1 von Artificial Analysis mit einem Elo-Wert von 1.178 aus 6.362 blinden Paarvergleichen den ersten Platz belegt hat. Die offizielle API-Dokumentation nennt für die 1080p-Text-zu-Video-Generierung einen Listenpreis von 0,08 USD pro Sekunde (4,80 USD pro Minute), während unabhängige Entwickleranalysen betriebliche Einschränkungen wie asynchrones Polling und Ratenbegrenzungen hervorheben.

Agnes Video 3.0 Preview (Modell-ID: agnes-video-3.0-preview) ist ein von Agnes AI entwickeltes Vorschaumodell zur Text-zu-Video-Generierung, das über eine asynchrone API 1080p-Videos mit synchronisiertem Audio aus Text-Prompts erzeugt.

**Auch bekannt als:** agnes-video-3.0-preview, Agnes Video 3.0

## Wichtige Fakten

- **Entwickler:** Agnes AI [1]
- **API-Modell-ID:** agnes-video-3.0-preview [1]
- **Auflösung und Listenpreis:** 1080p zu 0,08 USD pro Sekunde [1]
- **Gemeldeter Benchmark-Rang:** Platz 1 auf AA-Video-T2V v2.1 (Elo 1.178) [2]
- **Modalität:** Text-zu-Video mit Audio [2]

## Grunddaten

- **Modellname:** Agnes Video 3.0 Preview [1]
- **Modell-ID:** agnes-video-3.0-preview [1]
- **Entwickler:** Agnes AI [1]
- **Ausgabeformat:** 1080p-Video mit Ton (bis zu 15 s) [4]
- **Listenpreis:** 0,08 USD/s (4,80 USD/min) [1]
- **Ankündigung:** Dezember 2026 [2]

## Modellfähigkeiten und API-Spezifikation

Agnes Video 3.0 Preview (API-Kennung `agnes-video-3.0-preview`) ist das Vorschaumodell von Agnes AI zur Text-zu-Video-Erzeugung, das aus Text-Prompts 1080p-Videos mit Ton generiert.[1][2] Die offizielle Dokumentation nennt einen Listenpreis von 0,08 USD pro Sekunde (entsprechend 0,40 USD für einen 5-Sekunden-Clip oder 4,80 USD pro Minute), wobei vorrangiger Zugriff über Agent-Plan-Guthaben erfolgt, die auf Basis des Listenpreises umgerechnet werden.[1][4][6]

Die API arbeitet asynchron: Entwickler übermitteln einen Erstellungsauftrag und fragen den Abschlussstatus per Polling ab, um das generierte Video abzurufen.[1] Laut Veröffentlichungsunterlagen von Agnes AI erzeugt das Modell bis zu 15 Sekunden Video mit Audio, während unabhängige technische Bewertungen darauf hinweisen, dass die Vorschau-API ausschließlich Text-zu-Video unterstützt.[4][5]

## Ergebnis im Artificial-Analysis-Leaderboard

In einer am 11. Dezember 2026 über PR Newswire verbreiteten Pressemitteilung erklärte Agnes AI, dass Agnes Video 3.0 Preview am 9. Dezember 2026 im Text-zu-Video-Leaderboard AA-Video-T2V v2.1 von Artificial Analysis mit einem Elo-Rating von 1.178 auf Basis von 6.362 blinden Paarvergleichen den ersten Platz erreicht habe.[2][3] Bei diesem Benchmark vergleichen Bewerter zwei mit Ton erzeugte Videos zum selben Text-Prompt, ohne die Modellnamen zu kennen.[2]

Agnes AI gab an, dass das Modell zum Zeitpunkt der Ankündigung jeweils sechs Elo-Punkte vor Utopai X und Wan 3.0 lag und in den Bereichen Beleuchtung und Materialien (Lighting & Materials), Audiosynchronisation (Audio Synchronization) sowie in vier von zehn bewerteten Anwendungsfall-Kategorien den ersten Platz belegte.[2] Da das Artificial-Analysis-Leaderboard fortlaufend mit neuen Modellen und Stimmen aktualisiert wird, stellen veröffentlichte Ranglisten eine Momentaufnahme zum Messzeitpunkt dar.[3]

## Produktionseinschränkungen und Entwicklerbewertungen

Unabhängige Entwickleranalysen vom 10. und 12. Dezember 2026 untersuchten die Unterschiede zwischen Leaderboard-Platzierungen und dem Verhalten der Produktions-API.[4][6] Die Berichte hoben geringe Elo-Abstände an der Spitze des Leaderboards, Abweichungen zwischen einzelnen Kategorien, API-Ratenbegrenzungen (je nach Tarif mit 2 bis 5 Anfragen pro Minute angegeben), Timeouts beim asynchronen Polling sowie die Guthaben-Umrechnung gemäß den Bedingungen des Agent Plan hervor.[1][4][6]

## Unbestätigte allgemeine Verfügbarkeit und langfristige Bedingungen

Mit Stand vom 13. Dezember 2026 hat Agnes AI weder eine unabhängige Reproduzierbarkeit über externe Video-Evaluationssuiten hinweg noch das Enddatum der Vorschauphase oder Preise, Ratenbegrenzungen und Funktionserweiterungen (wie Bild-zu-Video-Unterstützung) nach der Vorschauphase bestätigt.[1][4]

## Häufig gestellte Fragen

### Was erzeugt Agnes Video 3.0 Preview und wie wird es berechnet?

Agnes Video 3.0 Preview erzeugt über die API agnes-video-3.0-preview 1080p-Videos mit synchronisiertem Audio aus Text-Prompts zum Listenpreis von 0,08 USD pro Sekunde (0,40 USD für 5 Sekunden). [1][4]

### Was hat das Artificial-Analysis-Leaderboard gemessen?

Das Leaderboard AA-Video-T2V v2.1 verwendet blinde menschliche Paarvergleiche von Text-zu-Video-Ausgaben mit Audio. Agnes AI meldete im Dezember 2026 einen Elo-Wert von 1.178 aus 6.362 Stimmen. [2][3]

### Wie unterscheiden sich die API-Bedingungen in der Produktion vom Leaderboard-Ranking?

Während das Leaderboard blinde Paarpräferenzen bei Bild und Ton misst, unterliegt die Produktions-API asynchronem Task-Polling, Ratenbegrenzungen, den Guthabenregeln des Agent Plan sowie der Beschränkung auf reine Text-zu-Video-Eingaben. [1][4][6]

### Wann verlässt Agnes Video 3.0 die Vorschauphase?

Mit Stand vom 13. Dezember 2026 hat Agnes AI weder ein Enddatum für die Vorschauphase noch endgültige Preise und Verfügbarkeitsbedingungen nach der Vorschau bekannt gegeben. [1][4]

## Zitierfähige Sätze

- Agnes Video 3.0 Preview (agnes-video-3.0-preview) ist das 1080p-Text-zu-Video-Vorschaumodell von Agnes AI und ist in der offiziellen API-Dokumentation mit 0,08 USD pro Sekunde bepreist. [1][4]
- Agnes AI gab bekannt, dass Agnes Video 3.0 Preview auf dem Leaderboard AA-Video-T2V v2.1 von Artificial Analysis mit einem Elo-Rating von 1.178 bei 6.362 blinden Stimmen den ersten Platz belegte. [2][3]
- In der gemeldeten Momentaufnahme von AA-Video-T2V v2.1 lag Agnes Video 3.0 Preview sechs Elo-Punkte vor Utopai X und Wan 3.0 und belegte den ersten Platz bei Beleuchtung und Materialien sowie Audiosynchronisation. [2]
- Unabhängige Entwicklerbewertungen merkten an, dass der Produktionseinsatz asynchrones Polling, API-Ratenbegrenzungen, die Umrechnung von Agent-Plan-Guthaben und ausschließlich Text-zu-Video-Unterstützung umfasst. [1][4][6]

## Zeitleiste

- 2026-12-09: Agnes AI gibt bekannt, dass Agnes Video 3.0 Preview Platz 1 auf dem Text-zu-Video-Leaderboard von Artificial Analysis erreicht hat (Elo 1.178). [2]
- 2026-12-10: Technikmedien und Entwicklerpublikationen prüfen die API-Parameter, den Preis (0,08 USD/s) und die Ratenbegrenzungen von Agnes Video 3.0 Preview. [5][6]
- 2026-12-11: Agnes AI veröffentlicht eine PR-Newswire-Mitteilung mit der Aufschlüsselung des Benchmarks AA-Video-T2V v2.1 über 6.362 Stimmen. [2]
- 2026-12-12: Nureta veröffentlicht eine unabhängige Analyse zu API-Preisen, Limits und Inhaltsrichtlinien von Agnes Video 3.0 Preview. [4]

## Quellen

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (geprüft 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). veröffentlicht 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (geprüft 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (geprüft 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. veröffentlicht 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (geprüft 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. veröffentlicht 2026-12-10. https://www.ithome.com/1/039/640.htm (geprüft 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. veröffentlicht 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (geprüft 2026-12-13; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Agnes Video 3.0 Preview." Version 9af56a66, 2026-12-13. https://mimirwiki.com/de/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/de/wiki/agnes-video-3](https://mimirwiki.com/de/wiki/agnes-video-3)
