---
title: "Amazon Chronos-3"
subtitle: "Amazons Familie probabilistischer Basismodelle für Zeitreihen unter der Apache-2.0-Lizenz"
canonical_url: https://mimirwiki.com/de/wiki/amazon-chronos-3
language: de
page_class: entity
revision_sha256: 7d35520e7d476a7a95048e14382a155fa60f1e954843c642552416125eab43f1
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/de/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/de/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/de/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/de/wiki/amazon-chronos-3](https://mimirwiki.com/de/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Chronos-3 ist in fünf Größen von chronos-3-tiny mit 25 Mio. bis chronos-3-large mit 1,5 Mrd. Parametern verfügbar und erstellt univariate, multivariate und kovariatengestützte Zero-Shot-Prognosen. Gegenüber Chronos-2 steigt die maximale Kontextlänge von 8.192 auf 32.768 Zeitschritte und die Zahl der ausgegebenen Quantilstufen von 21 auf 103 (0,001 bis 0,999). Hinzu kommen die Steuerung durch natürliche Sprache, bei der ein separates großes Sprachmodell (LLM) Ereignisbeschreibungen in strukturierten Text umwandelt, sowie direkte Verteilungsprognosen für Summe, Maximum und Minimum. Der Blogbeitrag, das GitHub-Tag v3.0.0, das PyPI-Paket 3.0.0 und die Hugging-Face-Modellkarten sind auf den 4. Dezember 2026 datiert, der Eintrag im Abschnitt „News“ der README auf den 6. Dezember 2026.

Amazon Chronos-3 ist eine Familie probabilistischer Basismodelle für Zeitreihen (Time Series Foundation Models, TSFM) mit frei verfügbaren Modellgewichten, die Amazon Science im Dezember 2026 unter der Apache-2.0-Lizenz veröffentlichte.

**Auch bekannt als:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## Wichtige Fakten

- **Entwickler:** Amazon Science [1]
- **Veröffentlichungsdatum:** 4. Dezember 2026 (README-Abschnitt „News“: 6. Dezember) [2]
- **Lizenz:** Apache 2.0 [2]
- **Modellgrößen:** 5 Größen (25 Mio., 46 Mio., 156 Mio., 473 Mio. und 1,5 Mrd. Parameter) [2]
- **Maximale Kontextlänge:** 32.768 Zeitschritte [5]
- **Quantilstufen:** 103 Stufen (0,001 bis 0,999) [1]

## Grunddaten

- **Entwickler:** Amazon Science [1]
- **Erstveröffentlichung:** 4. Dezember 2026 (v3.0.0) [3]
- **Vorgänger:** Chronos (2024), Chronos-2 [7]
- **Modellgrößen:** tiny (25 Mio. Parameter) bis large (1,5 Mrd. Parameter) [2]
- **Kontextlänge:** Bis zu 32.768 Zeitschritte [5]
- **Quantile:** 103 Stufen (0,001 bis 0,999) [1]
- **Lizenz:** Apache 2.0 [2]

## Überblick und Veröffentlichungsdaten

Chronos-3 baut auf dem ursprünglichen Zeitreihen-Framework Chronos, das im März 2024 auf arXiv vorgestellt wurde (arXiv:2403.07815), und dessen Nachfolger Chronos-2 auf. Amazon Science veröffentlichte Chronos-3 als Modellfamilie mit frei verfügbaren Gewichten unter der Apache-2.0-Lizenz.[1][7] Der Ankündigungsbeitrag von Amazon Science, das GitHub-Release-Tag `v3.0.0` von `chronos-forecasting`, das PyPI-Paket `3.0.0` und die Modellkarten auf Hugging Face sind auf den 4. Dezember 2026 datiert. Der Eintrag im Abschnitt „News“ der README des GitHub-Repositorys trägt das Datum 6. Dezember 2026.[1][2][3][4][5][6]

## Modellvarianten und erweiterte Spezifikationen

Chronos-3 ist in fünf Größen für den Einsatz von Edge-Geräten bis hin zu Rechenzentren verfügbar: `chronos-3-tiny` (25 Mio. Parameter, 49,5 MB), `chronos-3-mini` (46 Mio., 92,9 MB), `chronos-3-small` (156 Mio., 311 MB), `chronos-3-base` (473 Mio., 947 MB) und `chronos-3-large` (1,5 Mrd., 3,02 GB).[2][5][6] Die Modelle unterstützen probabilistische Zero-Shot-Prognosen für univariate und multivariate Zeitreihen sowie Prognosen unter Einbeziehung von Kovariaten. Gegenüber Chronos-2 vervierfacht Chronos-3 das maximale Kontextfenster von 8.192 auf 32.768 Zeitschritte und erhöht die Auflösung der probabilistischen Ausgabe von 21 auf 103 Quantilstufen im Bereich von 0,001 bis 0,999.[1][2][5]

## Steuerung durch natürliche Sprache und Aggregatprognosen

Chronos-3 führt zwei wesentliche Funktionen ein. Erstens lässt sich durch die Steuerung mit natürlicher Sprache qualitativer Kontext wie Feiertage, Werbeaktionen oder Lieferunterbrechungen einbeziehen. In Amazons Verarbeitungspipeline wandelt ein separates großes Sprachmodell frei formulierte Ereignisbeschreibungen in strukturierte Textdarstellungen um, die Chronos-3 zusammen mit den bisherigen numerischen Zeitreihendaten verarbeitet.[1][2]

Zweitens kann das Modell mit direkten Aggregatprognosen die Wahrscheinlichkeitsverteilungen von Kennzahlen wie der Summe, dem Maximum oder dem Minimum über den Prognosehorizont unmittelbar vorhersagen. Dadurch entfällt die nachträgliche Monte-Carlo-Aggregation von Stichproben für einzelne Zeitschritte.[1][2][5]

## Aktuelle Einschränkungen und offene Fragen

In der Dokumentation zur Markteinführung kündigt Amazon die Unterstützung für das Fine-Tuning von Chronos-3 als „in Kürze verfügbar“ an. In `chronos-forecasting` v3.0.0 ist daher die Zero-Shot-Inferenz der hauptsächlich unterstützte Ablauf.[2][3] Bei der Steuerung durch natürliche Sprache strukturiert ein externes LLM fachliche Hinweise, bevor Chronos-3 sie verarbeitet. Mit Stand vom 7. Dezember 2026 bleiben die Prognosegenauigkeit im Produktivbetrieb, die Latenz und die Kosten des gesamten Ablaufs, die Empfindlichkeit gegenüber Fehlern bei dieser Umwandlung und der genaue Zeitplan für die Unterstützung von Fine-Tuning unbestätigt.[1][2]

## Häufig gestellte Fragen

### Wie funktioniert die Steuerung durch natürliche Sprache in Chronos-3?

Ein separates LLM wandelt frei formulierte Beschreibungen von Ereignissen wie Feiertagen oder Werbeaktionen in strukturierten Text um. Chronos-3 verarbeitet diesen Text gemeinsam mit der numerischen Zeitreihe, um seine probabilistische Prognose anzupassen. [1][2]

### Unterstützt Chronos-3 in Version 3.0.0 Fine-Tuning?

Amazon kündigt die Unterstützung für Fine-Tuning in der Dokumentation zur Markteinführung als „in Kürze verfügbar“ an. Version 3.0.0 konzentriert sich auf univariate, multivariate und kovariatengestützte Zero-Shot-Prognosen. [2][3]

### Welche Modellgrößen umfasst die Chronos-3-Familie?

Chronos-3 ist in fünf Modell-Checkpoints unter der Apache-2.0-Lizenz verfügbar: tiny (25 Mio. Parameter, 49,5 MB), mini (46 Mio., 92,9 MB), small (156 Mio., 311 MB), base (473 Mio., 947 MB) und large (1,5 Mrd., 3,02 GB). [2][5][6]

### Welche Verbesserungen bringt Chronos-3 gegenüber Chronos-2?

Chronos-3 erhöht die maximale Kontextlänge von 8.192 auf 32.768 Zeitschritte und die Quantilauflösung von 21 auf 103 Stufen (0,001 bis 0,999). Hinzu kommen die Steuerung durch natürliche Sprache und direkte Aggregatprognosen. [1][2][5]

## Zitierfähige Sätze

- Amazon Chronos-3 wurde unter der Apache-2.0-Lizenz in fünf Größen veröffentlicht: tiny (25 Mio. Parameter), mini (46 Mio.), small (156 Mio.), base (473 Mio.) und large (1,5 Mrd.). [2][5][6]
- Chronos-3 erhöht die maximale Kontextlänge von 8.192 Zeitschritten bei Chronos-2 auf 32.768 und gibt 103 Quantilstufen von 0,001 bis 0,999 aus, gegenüber 21 bei Chronos-2. [1][2][5]
- Chronos-3 ergänzt die Steuerung durch natürliche Sprache, bei der ein externes LLM Ereignisbeschreibungen in strukturierten Text umwandelt, sowie direkte Aggregatprognosen für Summe, Maximum und Minimum. [1][2]
- Mit Stand vom 7. Dezember 2026 bleiben die Prognosegenauigkeit im Produktivbetrieb bei Umwandlungsfehlern des externen LLM, die Gesamtkosten der Bereitstellung von Prognosen und der Veröffentlichungstermin für die Fine-Tuning-Unterstützung von Chronos-3 unbestätigt. [1][2]

## Zeitleiste

- 2024-03-12: Forschende von Amazon veröffentlichen die ursprüngliche Chronos-Arbeit (arXiv:2403.07815) über vortrainierte Sprachmodellarchitekturen für Zeitreihenprognosen. [7]
- 2026-12-04: Amazon Science veröffentlicht den Blogbeitrag zu Chronos-3, das GitHub-Release v3.0.0, das PyPI-Paket 3.0.0 und fünf Modell-Checkpoints unter der Apache-2.0-Lizenz auf Hugging Face. [1][3][4][5][6]
- 2026-12-06: Im Abschnitt „News“ der GitHub-README von chronos-forecasting erscheint die Ankündigung der Veröffentlichung von Chronos-3. [2]

## Quellen

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. veröffentlicht 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (geprüft 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). veröffentlicht 2026-12-06. https://github.com/amazon-science/chronos-forecasting (geprüft 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). veröffentlicht 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (geprüft 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). veröffentlicht 2026-12-04. https://pypi.org/project/chronos-forecasting/ (geprüft 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). veröffentlicht 2026-12-04. https://huggingface.co/amazon/chronos-3-base (geprüft 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). veröffentlicht 2026-12-04. https://huggingface.co/amazon/chronos-3-large (geprüft 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. veröffentlicht 2024-03-12. https://arxiv.org/abs/2403.07815 (geprüft 2026-12-07; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Amazon Chronos-3." Version 7d35520e, 2026-12-07. https://mimirwiki.com/de/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/de/wiki/amazon-chronos-3](https://mimirwiki.com/de/wiki/amazon-chronos-3)
