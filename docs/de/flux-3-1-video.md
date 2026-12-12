---
title: "FLUX 3.1 Video"
subtitle: "Referenzbasiertes multimodales KI-Modell von Black Forest Labs zur Videogenerierung und -bearbeitung"
canonical_url: https://mimirwiki.com/de/wiki/flux-3-1-video
language: de
page_class: entity
revision_sha256: ebff5100bcc5044289f1d7836a431587353fd3c36852a3f458419bd7723abed4
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/de/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/de/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/de/wiki/flux-3-1-video.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-video
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-video
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-video
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-video
  es: https://mimirwiki.com/es/wiki/flux-3-1-video
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-video
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  it: https://mimirwiki.com/it/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/de/wiki/flux-3-1-video](https://mimirwiki.com/de/wiki/flux-3-1-video)

# FLUX 3.1 Video

> Black Forest Labs veröffentlichte FLUX 3.1 Video am 9. Dezember 2026 als Nachfolger von FLUX 3 Video (August 2026) und als eigenständiges Modell neben FLUX 3.1 Image. Ein API-Endpunkt unterstützt die Videogenerierung aus Text, Bildern oder bis zu acht kombinierten Bild-, Video- und Audioreferenzen, die Bewegungsübertragung aus einem Vorlagevideo sowie die Videobearbeitung per Prompt. Alle Ausgaben enthalten Ton. Der API-Einstiegspreis beträgt bis einschließlich 23. Dezember 2026 im Rahmen des Einführungsrabatts 0,05 US-Dollar pro Sekunde.

FLUX 3.1 Video ist ein referenzbasiertes multimodales KI-Modell zur Videogenerierung und -bearbeitung, das Black Forest Labs am 9. Dezember 2026 veröffentlichte. Es kann Bilder, Videoclips und Tonspuren in einer Anfrage kombinieren und daraus 5 bis 20 Sekunden lange Videos mit synchronisiertem Ton in Auflösungen von 720p bis 4K erzeugen.

**Auch bekannt als:** Black Forest Labs FLUX 3.1 Video, FLUX 3.1 Video API

## Wichtige Fakten

- **Entwickler:** Black Forest Labs [1]
- **Veröffentlichungsdatum:** 2026-12-09 [5]
- **Cliplänge und Auflösung:** 5 bis 20 Sekunden bei 720p, 1080p, 1440p/2K oder 4K [2]
- **Referenzeingaben:** Insgesamt bis zu 8 Bilder, Videoclips und Tonspuren [2]
- **API-Preise (Einführungsangebot):** 0,05 bis 0,22 US-Dollar pro Sekunde (50 % Rabatt bis einschließlich 23. Dezember 2026) (Stand 2026-12-11) [2]

## Grunddaten

- **Modellname:** FLUX 3.1 Video [1]
- **Entwickler:** Black Forest Labs [1]
- **Veröffentlichungsdatum:** 2026-12-09 [5]
- **Vorgänger:** FLUX 3 Video (veröffentlicht am 4. August 2026) [4]
- **Eingabemodalitäten:** Text, Bild, Video und Audio (bis zu 8 Referenzen) [2]
- **Ausgabeformat:** MP4-Video mit Ton (5 bis 20 Sekunden) [2]
- **Unterstützte Auflösungen:** 720p, 1080p, 1440p/2K, 4K [2]
- **Seitenverhältnisse:** 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1, 9:21 [3]
- **Bezugswege:** BFL API, fal, OpenRouter, Havincy [2]
- **Tonerzeugung:** Immer enthalten (bei Havincy nicht abschaltbar) [6]

## Veröffentlichung und Vorgängermodell von FLUX 3.1 Video

Black Forest Labs veröffentlichte FLUX 3.1 Video am 9. Dezember 2026 über die eigene API und über Partnerplattformen wie fal, OpenRouter und Havincy.[1][2][5][6] Das Vorgängermodell FLUX 3 Video wurde am 4. August 2026 allgemein verfügbar und führte die Erzeugung 20 Sekunden langer Videos aus Text oder Bildern mit direkt erzeugtem Ton ein. FLUX 3.1 Video ist ein eigenständiges Produkt neben [FLUX 3.1 Image](https://mimirwiki.com/de/wiki/flux-3-1-image).[4][6]

FLUX 3.1 Video bündelt Generierung und Bearbeitung in einem einzigen Endpunkt. Die übergebenen Eingaben bestimmen, welche Aufgabe ausgeführt wird.[1][2] Unterstützt werden die Videogenerierung aus mehreren Referenzen, aus Text oder aus Bildern, die virtuelle Anprobe für Onlinehandelskataloge, die Bewegungsübertragung aus einem Vorlagevideo und die Videobearbeitung per Prompt.[1][2]

## Referenzeingaben und technische Daten von FLUX 3.1 Video

FLUX 3.1 Video akzeptiert insgesamt bis zu acht Referenzeingaben (Bilder, Videoclips und Tonspuren) in einer Anfrage. Prompts können sich direkt auf diese Eingaben beziehen, etwa als „Bild 1“, „Video 1“ oder „Audio 1“.[2][6] Laut Black Forest Labs bleiben die Gesichter und die Kleidung der Figuren sowie das Erscheinungsbild von Produkten über mehrere Einstellungen hinweg erhalten. Das Modell kann zudem Bewegungen und deren zeitlichen Ablauf aus einem Vorlageclip übernehmen und dabei die dargestellte Person oder die Umgebung durch Motive aus Referenzbildern ersetzen.[1][2]

Die erzeugten Clips sind 5 bis 20 Sekunden lang. Die Dauer lässt sich in Schritten von einer Sekunde einstellen. Verfügbar sind acht Seitenverhältnisse (21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1 und 9:21) sowie die Auflösungen 720p, 1080p, 1440p (2K) und 4K.[2][3] Laut der Dokumentation des Partners Havincy werden Videos für die Ausgabe in 1080p und 4K zunächst in 720p erzeugt und anschließend hochskaliert. Von jedem Referenzclip werden nur die ersten 20 Sekunden verwendet, und der Ton wird immer mit erzeugt.[6]

## Preise und Leistungsangaben des Herstellers zu FLUX 3.1 Video

Stand 11. Dezember 2026 rechnen fal und OpenRouter FLUX 3.1 Video pro Sekunde des ausgegebenen Videos ab. Für Referenzbilder, Referenzclips oder Tonspuren fallen keine gesonderten Gebühren an. Bei fal gilt bis einschließlich 23. Dezember 2026 ein Einführungsrabatt von 50 %.[2][3] Die regulären Listenpreise bei fal liegen je nach Aufgabe, Modus und Auflösung zwischen 0,10 und 0,44 US-Dollar pro Sekunde.[2][6]

| Aufgabe und Modus | 720p (Angebot / Liste) | 1080p (Angebot / Liste) | 1440p / 2K (Angebot / Liste) | 4K (Angebot / Liste) |
| --- | --- | --- | --- | --- |
| Video aus Text oder Bild (Fast) | 0,05 / 0,10 USD | 0,10 / 0,20 USD | 0,13 / 0,26 USD | 0,195 / 0,39 USD |
| Video aus Text oder Bild (Quality) | 0,06 / 0,12 USD | 0,11 / 0,22 USD | 0,14 / 0,28 USD | 0,205 / 0,41 USD |
| Video aus Referenzen (Fast) | 0,055 / 0,11 USD | 0,105 / 0,21 USD | 0,14 / 0,28 USD | 0,21 / 0,42 USD |
| Video aus Referenzen (Quality) | 0,065 / 0,13 USD | 0,115 / 0,23 USD | 0,15 / 0,30 USD | 0,22 / 0,44 USD |

Bei Havincy kosten Clips ab 90 Credits für fünf Sekunden in 720p.[6] Black Forest Labs berichtete im Beitrag zur Markteinführung, dass FLUX 3.1 Video am 9. Dezember 2026 in beiden Ranglisten für referenzbasierte Videogenerierung von Design Arena by Intelligence auf Platz eins einstieg. Im Qualitätsmodus habe das Modell aus zwei Referenzbildern in 28,1 Sekunden ein fünf Sekunden langes 720p-Video erzeugt. Laut dem Unternehmen war es damit mehr als 2,4-mal so schnell wie das durchschnittliche Modell.[1]

## API-Nutzungsbedingungen und unbestätigte Angaben zu FLUX 3.1 Video

In einem Briefing vom 10. Dezember 2026 wies die European Generative Film Association (EuGFA) darauf hin, dass für die referenzbasierte Videogenerierung Produktionsstandbilder, Filmmaterial oder Sprachaufnahmen hochgeladen werden müssen. Sie verwies auf Abschnitt 2(b) der EU-API-Nutzungsbedingungen von Black Forest Labs in der Fassung vom 26. August 2026. Dieser räumt dem Unternehmen eine unbefristete, unwiderrufliche, weltweite, nicht ausschließliche und unterlizenzierbare Lizenz für Eingaben und Ausgaben ein, einschließlich des Rechts, seine KI-Modelle damit zu trainieren und zu verbessern.[5] Die EuGFA stellte außerdem fest, dass die Seite zur Markteinführung offenließ, wie Ausgaben gemäß Artikel 50 der EU-KI-Verordnung als KI-generiert gekennzeichnet werden. OpenRouter führt für den über seine Plattform vermittelten API-Zugang im Vergleich die Angabe „No prompt training: Yes“ auf.[3][5]

Black Forest Labs gibt an, dass Unternehmen FLUX-Modellgewichte zur Feinabstimmung (Fine-Tuning) lizenzieren können. Stand 11. Dezember 2026 enthält die öffentliche Dokumentation jedoch keine näheren Angaben zur Verfügbarkeit der Modellgewichte für den eigenen Betrieb oder zu den kommerziellen Lizenzbedingungen für FLUX 3.1 Video. Über die vom Hersteller angeführte Platzierung bei Design Arena hinaus wurden keine unabhängigen, reproduzierbaren Qualitätsbenchmarks veröffentlicht.[1][5]

## Häufig gestellte Fragen

### Welche Eingaben kann FLUX 3.1 Video in einer Anfrage kombinieren?

FLUX 3.1 Video kann in einer Anfrage insgesamt bis zu acht Bilder, Videoclips und Tonspuren als Referenzen kombinieren. Textprompts können die einzelnen Eingaben beispielsweise als „Bild 1“, „Video 1“ oder „Audio 1“ ansprechen. [1][2]

### Wie viel kostet FLUX 3.1 Video pro Sekunde?

Stand 11. Dezember 2026 reichen die Einführungspreise bei fal und OpenRouter von 0,05 US-Dollar pro Sekunde (720p-Video aus Text oder Bild im Modus Fast) bis 0,22 US-Dollar pro Sekunde (4K-Video aus Referenzen im Modus Quality). Bis einschließlich 23. Dezember 2026 liegen sie damit 50 % unter den regulären Listenpreisen von 0,10 bis 0,44 US-Dollar pro Sekunde. [2][3]

### Wie unterscheidet sich FLUX 3.1 Video von FLUX 3 Video und FLUX 3.1 Image?

FLUX 3.1 Video ist der Nachfolger von FLUX 3 Video, das am 4. August 2026 veröffentlicht wurde. Über einen einzigen Endpunkt bietet es zusätzlich die Videogenerierung aus mehreren Referenzen, die Bewegungsübertragung aus einem Vorlagevideo, die Videobearbeitung und die Ausgabe in hochskaliertem 4K. Es ist ein eigenständiges Videomodell neben FLUX 3.1 Image. [1][4][6]

### Worauf wies die EuGFA bei den EU-API-Nutzungsbedingungen von Black Forest Labs für FLUX 3.1 Video hin?

Die EuGFA berichtete am 10. Dezember 2026, dass Abschnitt 2(b) der EU-API-Nutzungsbedingungen von Black Forest Labs in der Fassung vom 26. August 2026 dem Unternehmen erlaubt, hochgeladene Eingaben und Ausgaben zum Training und zur Verbesserung seiner KI-Modelle zu verwenden. Die EU-Bedingungen nennen keine Widerspruchsmöglichkeit. [5]

## Zitierfähige Sätze

- Black Forest Labs veröffentlichte FLUX 3.1 Video am 9. Dezember 2026 als Modell, das die Videogenerierung aus Referenzen, Text oder Bildern und die Videobearbeitung vereint. [1][5]
- FLUX 3.1 Video akzeptiert je Anfrage insgesamt bis zu acht Bild-, Video- und Audioreferenzen und erzeugt 5 bis 20 Sekunden lange Videos mit Ton in Auflösungen von 720p bis 4K. [2][6]
- Stand 11. Dezember 2026 kostet FLUX 3.1 Video bei fal im Rahmen eines bis einschließlich 23. Dezember 2026 gültigen Einführungsrabatts von 50 % zwischen 0,05 und 0,22 US-Dollar pro ausgegebener Videosekunde. Die Listenpreise liegen bei 0,10 bis 0,44 US-Dollar pro Sekunde. [2]
- Black Forest Labs berichtete, dass FLUX 3.1 Video am 9. Dezember 2026 in den Ranglisten von Design Arena für referenzbasierte Videogenerierung auf Platz eins lag und in 28,1 Sekunden aus zwei Referenzen einen fünf Sekunden langen 720p-Clip erzeugte. [1]
- Die EuGFA hob hervor, dass die EU-API-Nutzungsbedingungen von Black Forest Labs vom 26. August 2026 eine Lizenz zur Nutzung hochgeladener Eingaben und Ausgaben für das Training von KI-Modellen einräumen. [5]

## Zeitleiste

- 2026-08-04: Black Forest Labs macht FLUX 3 Video allgemein verfügbar. Das Modell erzeugt aus Text oder Bildern Videos mit direkt erzeugtem Ton. [4]
- 2026-08-26: Black Forest Labs überarbeitet seine EU-API-Nutzungsbedingungen. Die EuGFA verweist später im Zusammenhang mit dem Hochladen von Referenzen für FLUX 3.1 Video auf diese Fassung. [5]
- 2026-12-09: Black Forest Labs veröffentlicht FLUX 3.1 Video über seine API und Partnerplattformen wie fal. [5][6]
- 2026-12-10: Die EuGFA veröffentlicht ein Briefing zu den Preisen und EU-API-Nutzungsbedingungen für FLUX 3.1 Video. Havincy gibt bekannt, dass FLUX 3.1 Video in seinem Videostudio verfügbar ist. [5][6]

## Quellen

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (geprüft 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (geprüft 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (geprüft 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. veröffentlicht 2026-08-04. https://bfl.ai/blog/flux-3-video (geprüft 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. veröffentlicht 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (geprüft 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. veröffentlicht 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (geprüft 2026-12-11; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "FLUX 3.1 Video." Version ebff5100, 2026-12-11. https://mimirwiki.com/de/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/de/wiki/flux-3-1-video](https://mimirwiki.com/de/wiki/flux-3-1-video)
