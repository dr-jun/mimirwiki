---
title: "Lyria 4"
subtitle: "Generatives Musikmodell von Google DeepMind zum Planen, Erstellen und Bearbeiten von Tracks aus Text- und Audioeingaben"
canonical_url: https://mimirwiki.com/de/wiki/lyria-4
language: de
page_class: entity
revision_sha256: 404615249de352268264a68cb5e877e658b9c63efd967c25e6e27e1b5545d6f1
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/lyria-4.md
  txt: https://mimirwiki.com/de/wiki/lyria-4.txt
  json: https://mimirwiki.com/de/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/de/wiki/lyria-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/lyria-4
  ko: https://mimirwiki.com/ko/wiki/lyria-4
  ja: https://mimirwiki.com/ja/wiki/lyria-4
  zh: https://mimirwiki.com/zh/wiki/lyria-4
  es: https://mimirwiki.com/es/wiki/lyria-4
  fr: https://mimirwiki.com/fr/wiki/lyria-4
  pt: https://mimirwiki.com/pt/wiki/lyria-4
  ru: https://mimirwiki.com/ru/wiki/lyria-4
  it: https://mimirwiki.com/it/wiki/lyria-4
  hi: https://mimirwiki.com/hi/wiki/lyria-4
  ar: https://mimirwiki.com/ar/wiki/lyria-4
---

> Canonical page: [https://mimirwiki.com/de/wiki/lyria-4](https://mimirwiki.com/de/wiki/lyria-4)

# Lyria 4

> Lyria 4 wurde am 15. Dezember 2026 als Nachfolger von Lyria 3.5 vorgestellt, unterstützt das Erstellen und Bearbeiten von Audiotracks zwischen 45 Sekunden und rund 5 Minuten (bei einer Standard-Ausgabelänge von bis zu 3 Minuten) und bettet das SynthID-Wasserzeichen von Google ein. Die Einführung erfolgte über Google Flow Music, die Gemini API, Google AI Studio, die Gemini-App für berechtigte Abonnenten von Google AI Ultra sowie Gemini for Business in der privaten Vorschau.

Lyria 4 ist ein von Google DeepMind entwickeltes generatives Musikmodell, das Musiktracks auf Basis von Text-Prompts und Audioeingaben erstellt und bearbeitet. Im Gegensatz zu einstufigen Clip-Generatoren entwirft es vor der Audiosynthese eine strukturierte Song-Gliederung, sodass Nutzer gezielt einzelne Abschnitte oder Instrumenten-Stems überarbeiten können, ohne den gesamten Track neu zu generieren.

**Auch bekannt als:** Google DeepMind Lyria 4, Google Lyria 4

## Wichtige Fakten

- **Entwickler:** Google DeepMind (trainiert auf TPUs mit JAX und ML Pathways) [2]
- **Veröffentlichungsdatum:** 15. Dezember 2026 (Stand 2026-12-16) [1]
- **Track-Dauer:** 45 Sekunden bis ca. 5 Minuten (Standard bis zu 3 Minuten) (Stand 2026-12-16) [2]
- **Unterstützte Eingaben:** Nur Text und Audio (keine Bild- oder Videoeingabe) [2]
- **Wasserzeichen:** SynthID im generierten Audio eingebettet [2]

## Grunddaten

- **Modellname:** Lyria 4 [1]
- **Entwickler:** Google DeepMind [1]
- **Ankündigungsdatum:** 15. Dezember 2026 [1]
- **Vorgänger:** Lyria 3.5 (Juli 2026) [2]
- **Eingabemodalitäten:** Text und Audio (gesummte Melodien, Gesang, Riffs) [2]
- **Ausgabedauer:** 45 Sekunden bis ca. 5 Minuten (Standard bis zu 3 Minuten) [2]
- **Vertriebskanäle:** Google Flow Music, Gemini API, AI Studio, Gemini-App [2]

## Song-Planung, Audioeingabe und gezielte Bearbeitung in Lyria 4

Google DeepMind stellte Lyria 4 am 15. Dezember 2026 vor und beschrieb das Modell als Übergang von einmaliger Musikgenerierung zu iterativer Co-Produktion im Studio.[1][4] Vor der Audiosynthese erstellt Lyria 4 eine strukturierte Song-Gliederung mit Zeitstempeln für Intro, Build-up, Strophe, Refrain, Bridge und Outro samt Tempo (BPM), Instrumentierung, Stil und Liedtext.[1][5]

Da die Generierung an diese Struktur gebunden ist, können Nutzer eigene gesummte Melodien, Gesangsaufnahmen, Drum-Loops oder Instrumenten-Riffs hochladen und darum herum vollständige Arrangements aufbauen.[1][3][5][6] Zudem unterstützt Lyria 4 gezieltes Section-Inpainting, das Generieren und Austauschen einzelner Stems (wie Schlagzeug, Bass, Tasteninstrumente oder Gesang) sowie sprachübergreifende Textübersetzungen oder Genre-Anpassungen, ohne den gesamten Track neu zu erzeugen.[1][3][6]

## Model-Card-Spezifikationen, Trainingsinfrastruktur und Sicherheitskontrollen

Laut der offiziellen Lyria 4 Model Card von Google DeepMind wurde das Modell auf Google Tensor Processing Units (TPUs) mit JAX und ML Pathways trainiert.[2] In internen menschlichen und automatisierten Bewertungen im Vergleich zu Lyria 3.5 berichtete DeepMind über Verbesserungen bei der Gesamtpräferenz, der Klangtreue und der musikalischen Kohärenz sowie über weniger Gesangshalluzinationen und Aussprachefehler.[2]

| Spezifikation | Angabe der offiziellen Model Card | Quelle |
| --- | --- | --- |
| Track-Länge | 45 Sekunden bis ca. 5 Minuten (Standardausgabe bis zu 3 Minuten) | [2] |
| Eingabemodalitäten | Nur Text und Audio (Bild und Video derzeit nicht unterstützt) | [2] |
| Richtlinie für Gesangs-Uploads | Uploads menschlicher Stimmen können je nach Region und Sicherheitsregeln eingeschränkt sein, einschließlich Schutzvorgaben für Stimmen Minderjähriger | [2] |
| Herkunftsnachweis | SynthID-Wasserzeichen zur Erkennung generierter Audiodateien | [2] |

## Einführung über Google Flow Music, Gemini und Entwickler-APIs

Zum Start am 15. Dezember 2026 begann Google mit der Bereitstellung von Lyria 4 über fünf Kanäle: Google Flow Music (begleitet von einem Produkt-Redesign), die Gemini API, Google AI Studio, die Gemini-App für berechtigte Abonnenten von Google AI Ultra sowie Gemini for Business in der privaten Vorschau über die API.[1][2][3][5] Unabhängige Berichte von 9to5Google und Android Authority hoben die schnelle Release-Folge nach Lyria 3 Pro im März 2026 und Lyria 3.5 im Juli 2026 hervor und nannten audioverankerte Komposition sowie Stem-Bearbeitung als wesentliche Neuerungen.[5][6]

## Abgedeckter Umfang und unbestätigte Angaben zu Lyria 4

Dieser Artikel stützt sich auf die Ankündigung von Google DeepMind vom 15. Dezember 2026, die offizielle Lyria 4 Model Card, die Produktübersicht, die Ankündigung von Google Labs zu Flow Music sowie unabhängige Berichte von 9to5Google und Android Authority.[1][2][3][4][5][6]

Mit Stand vom 16. Dezember 2026 bleiben die genaue regionale Verfügbarkeit je Google-Produkt, unabhängige Blind-Hörtests Dritter sowie reale Erfolgsquoten bei der Abschnitts- und Stem-Bearbeitung unbestätigt.[1][2]

## Häufig gestellte Fragen

### Wie lang dürfen die von Lyria 4 erzeugten Songs sein?

Laut der Model Card von Google DeepMind unterstützt Lyria 4 das Erstellen und Bearbeiten von Tracks zwischen 45 Sekunden und rund 5 Minuten Länge, bei einer Standard-Ausgabelänge von bis zu 3 Minuten. [2][5]

### Was unterscheidet Lyria 4 von früheren Lyria-Versionen?

Lyria 4 plant vor der Audiogenerierung eine Song-Gliederung mit Zeitstempeln, verarbeitet eigene Audioaufnahmen wie gesummte Melodien oder Riffs und unterstützt gezieltes Inpainting sowie den Austausch von Instrumenten-Stems, ohne den gesamten Song neu zu erzeugen. [1][5][6]

### Wo ist Lyria 4 verfügbar?

Zum Start am 15. Dezember 2026 wurde Lyria 4 in Google Flow Music, der Gemini API, Google AI Studio, der Gemini-App für berechtigte Abonnenten von Google AI Ultra sowie in Gemini for Business in der privaten Vorschau bereitgestellt. [1][2][3]

### Welche Eingabe- und Sicherheitsbeschränkungen gelten für Lyria 4?

Lyria 4 akzeptiert ausschließlich Text- und Audioeingaben (keine Bilder oder Videos), bettet SynthID-Wasserzeichen ein und schränkt Uploads menschlicher Stimmen je nach Region und Sicherheitsrichtlinien ein, darunter auch Vorgaben zum Schutz von Stimmen Minderjähriger. [2]

## Zitierfähige Sätze

- Am 15. Dezember 2026 kündigte Google DeepMind Lyria 4 an, ein Modell zur Musikgenerierung und Co-Produktion, das vor der Audiosynthese eine strukturierte Song-Gliederung plant. [1][5]
- Die Model Card von Google DeepMind gibt an, dass Lyria 4 Audiotracks zwischen 45 Sekunden und rund 5 Minuten generiert und bearbeitet, bei einer Standardausgabe von bis zu 3 Minuten. [2]
- Lyria 4 unterstützt Audio-Referenzeingaben wie gesummte Melodien oder Gesangsaufnahmen, gezieltes Section-Inpainting, den Austausch von Stems und sprachübergreifende Textübersetzungen ohne vollständige Neugenerierung des Tracks. [1][3][6]
- Lyria 4 wurde auf Google TPUs mit JAX und ML Pathways trainiert, bettet SynthID-Wasserzeichen ein und akzeptiert ausschließlich Text- und Audioeingaben. [2]
- Zum Start begann die Einführung von Lyria 4 über Google Flow Music, die Gemini API, Google AI Studio, die Gemini-App für berechtigte Abonnenten von Google AI Ultra und Gemini for Business in der privaten Vorschau. [1][2][3]

## Zeitleiste

- 2026-07: Google veröffentlicht Lyria 3.5 in Google Flow Music als Vorgänger von Lyria 4. [5][6]
- 2026-12-15: Google DeepMind und Google Labs veröffentlichen Lyria 4 mit Song-Planung, Audioeingabe und Stem-Bearbeitung über Flow Music, Gemini API, AI Studio und die Gemini-App. [1][2][3][5][6]

## Quellen

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). veröffentlicht 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (geprüft 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. veröffentlicht 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (geprüft 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). veröffentlicht 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (geprüft 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (geprüft 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. veröffentlicht 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (geprüft 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. veröffentlicht 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (geprüft 2026-12-16; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Lyria 4." Version 40461524, 2026-12-16. https://mimirwiki.com/de/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/de/wiki/lyria-4](https://mimirwiki.com/de/wiki/lyria-4)
