---
title: "Ideogram 4.6 Layerize"
subtitle: "Bildzerlegungsmodell und API zur Aufteilung flacher Designs in bearbeitbare Ebenen"
canonical_url: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
language: de
page_class: entity
revision_sha256: 1acd18cf89c96f150b372bbd330e02516c60675ef62393be8ce49053bb40c1a4
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize.jsonld
translations:
  en: https://mimirwiki.com/wiki/ideogram-4-6-layerize
  ko: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
  ja: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
  zh: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
  es: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
  fr: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
  pt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  it: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/de/wiki/ideogram-4-6-layerize](https://mimirwiki.com/de/wiki/ideogram-4-6-layerize)

# Ideogram 4.6 Layerize

> Ideogram 4.6 Layerize ist ein am 2026-12-22 veröffentlichtes Bildzerlegungsmodell mit zugehöriger API von Ideogram, das ein flaches JPEG-, PNG- oder WebP-Bild (bis zu 50 MB) in einen rekonstruierten Hintergrund und transparente Objektebenen mit Koordinaten und Stapelreihenfolge aufteilt. Die Option `editable_text=true` extrahiert unterstützte Beschriftungen als bearbeitbare Textebenen, wobei eine SVG-Ausgabe des gesamten Designs nicht garantiert wird.

Ideogram 4.6 Layerize ist ein Bildzerlegungsmodell und eine API, die das in Toronto ansässige Unternehmen für generative KI Ideogram am 22.12.2026 veröffentlicht hat. Es zerlegt ein einzelnes reduziertes Rasterbild (JPEG, PNG oder WebP, bis zu 50 MB) in einen rekonstruierten Hintergrund und separate transparente Vordergrund-Objektebenen mit Positionsmetadaten. Standardmäßig bleibt Text in die Bildebenen eingebettet, während die Einstellung `editable_text=true` rekonstruierbare Schriftzüge als bearbeitbare Textebenen extrahiert. Ideogram vertreibt das Modell zudem über seine Webanwendung sowie über Drittanbieter-API-Plattformen wie Runware.

**Auch bekannt als:** Ideogram Layerize, Ideogram 4.6

## Wichtige Fakten

- **Veröffentlichungsdatum:** 2026-12-22 [6]
- **API-Endpunkt:** POST /v2/design/layerize/ideogram-4-6 [2]
- **Maximale Eingabedatei:** 50 MB (JPEG, PNG oder WebP) [2]
- **API-Preise (Tabelle api-pricing):** Nicht unter /features/api-pricing aufgeführt (Stand: 2026-12-24); die Modellseite nennt 0,04 US$ + 0,03 US$ pro Vordergrundebene, gedeckelt bei 0,94 US$ (Stand 2026-12-24) [1]
- **Standardwert für bearbeitbaren Text:** false (Text verbleibt in Bildebenen, sofern nicht aktiviert) [2]

## Grunddaten

- **Entwickler:** Ideogram, Inc. (Toronto, Kanada) [1]
- **Typ:** Bildzerlegungsmodell und API [2]
- **Veröffentlicht:** 2026-12-22 [6]
- **API-Endpunkt:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **Eingabeformate & Limit:** JPEG, PNG, WebP (maximal 50 MB) [2]
- **HTML-Export-Endpunkt:** GET /v2/design/html/{layerize_id} [2]
- **SVG-Ausgabe:** svg_url pro Textebene, sofern verfügbar; SVG des Gesamtdesigns nicht garantiert [2]
- **Status der API-Preise:** Kein Eintrag für 4.6 Layerize auf der api-pricing-Seite; Modellseite nennt 0,04 US$/Bild + 0,03 US$/Vordergrundebene (Deckelung bei 0,94 US$) (Stand 2026-12-24) [4]
- **Drittanbieter-Verfügbarkeit:** Modell-API-Katalog von Runware (Stand 2026-12-24) [5]

## Überblick zu Ideogram 4.6 Layerize und Ideogram

Ideogram 4.6 Layerize ist ein Bildzerlegungsmodell, das am 2026-12-22 von Ideogram, Inc. veröffentlicht wurde, um fertige flache Grafiken in strukturierte Ebenen aufzuteilen, ohne dass die ursprüngliche, mit Ebenen versehene Quelldatei vorliegen muss.[1][6] Ideogram positioniert das Modell für Arbeitsabläufe wie die Anpassung von Werbemitteln, die Übersetzung von Überschriften, die Neuanordnung von Plakatelementen und das Freistellen von Objekten aus flachen Grafiken.[1] Neben der eigenen Webanwendung und API von Ideogram ist das Modell auch in den Modell-API-Dokumentationen von Drittanbietern wie Runware vertreten.[1][5]

Ideogram wurde im August 2023 in Toronto von ehemaligen Forschern von Google Brain unter der Leitung des CEO Mohammad Norouzi gegründet.[8] Im August 2023 führten Andreessen Horowitz und Index Ventures die Seed-Finanzierung von Ideogram an, an der sich auch AIX Ventures, Golden Ventures und Two Small Fish Ventures beteiligten; die Anwaltskanzlei Osler, Hoskin & Harcourt sowie Semiconductor Reports bezifferten die Seed-Runde auf 22,3 Millionen US-Dollar, während Private Equity International über einen Seed-Abschluss in Höhe von 16,5 Millionen US-Dollar berichtete.[7][8][9] Im März 2024 berichtete Semiconductor Reports, dass Ideogram eine Series-A-Finanzierungsrunde über 80 Millionen US-Dollar unter der Führung von Andreessen Horowitz gemeinsam mit Index Ventures, Redpoint Ventures, Pear VC und SV Angel abgeschlossen hat.[8]

## API-Spezifikation und Ausgaben von Ideogram 4.6 Layerize

Laut der Ideogram-v2-API-Referenz werden Anfragen als `multipart/form-data` an `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6` mit einem `Api-Key`-Authentifizierungsheader gesendet.[2] Quelldateien können als JPEG-, PNG- oder WebP-Bilder mit einer Größe von bis zu 50 MB übergeben werden.[2] Ein optionales Feld `prompt` weist das Modell an, welche Objekte oder Effekte getrennt oder gruppiert bleiben sollen (etwa ein Flaschenetikett mit der Flasche verbunden zu lassen oder den Schatten eines Fahrrads beizubehalten); wird `prompt` weggelassen, wählt das Modell die Ebenen automatisch aus.[1][2]

Die API-Spezifikation dokumentiert die folgenden Kernparameter und Ausgabeverhalten:[2]

- **Bearbeitbarer Text (`editable_text`):** Standardmäßig auf `false` gesetzt, wodurch sämtliche Beschriftungen innerhalb der Rasterbildebenen verbleiben. Die Einstellung `editable_text=true` gibt rekonstruierbaren Text als bearbeitbare Textebenen zurück, die Wörter, Schriftartdetails, Layout, Füllfarbe und Koordinaten enthalten; Schriftzüge, die nicht rekonstruiert werden können, verbleiben in einer Bildebene.[2]
- **Synchroner und asynchroner Modus:** Standardmäßig wartet der Endpunkt auf die Fertigstellung und gibt das in Ebenen zerlegte Design in `data[0]` zurück. Durch Setzen von `async=true` oder die Angabe einer HTTPS-`webhook_url` (signiert mit Ed25519) wird eine `generation_id` für Abfragen über `GET /v2/generations/{generation_id}` zurückgegeben. Ein Abfrageparameter `dry_run=true` validiert eine Anfrage und berechnet deren Preis, ohne eine Generierung oder Abrechnung auszulösen.[2]
- **Strukturiertes Ebenendokument (`schema_version: 1`):** Jede abgeschlossene Antwort beschreibt die Pixelabmessungen der Arbeitsfläche (`canvas.width`, `canvas.height`) sowie ein geordnetes Array `layers`, das von hinten nach vorne gezeichnet wird (Typen `image`, `text` und `container`), unter Verwendung von Pixel-Begrenzungsrahmen (`box.x`, `box.y`, `box.width`, `box.height`) und optionalen Rotationswinkeln in Grad.[2]
- **HTML- und SVG-Exporte:** Die Übergabe von `data[0].layerize_id` an `GET /v2/design/html/{layerize_id}` lädt eine eigenständige HTML-Datei herunter, die Bilder und Schriftarten enthält. Einzelne `text`-Ebenen können eine zeitlich begrenzt gültige `svg_url` ausschließlich für diese Textebene enthalten; obwohl eine separate `data[0].svg_url` für das gesamte Design erscheinen kann, weist die API-Dokumentation von Ideogram ausdrücklich darauf hin, dass Ideogram 4.6 kein SVG des Gesamtdesigns garantiert.[2]

Ideogram unterhält darüber hinaus eine separate Studio-Dokumentationsseite für `Layerize text`, die sich ausdrücklich auf eine reine Textextraktion im Beta-Stadium auf Basis von Ideogram 3.0 in der API bezieht und nicht auf die vollständige Objekt- und Hintergrundzerlegung von Ideogram 4.6 Layerize.[3]

## Preisinformationen zu Ideogram 4.6 Layerize

Mit Stand vom 2026-12-24 enthält die zentrale API-Preistabelle von Ideogram (`ideogram.ai/features/api-pricing`) keine Zeile für `/v2/design/layerize/ideogram-4-6`.[4] Diese Preistabelle führt lediglich frühere Layerize-Endpunkte auf.[4]

| Endpunkt / Eintrag | Quellseite | Angegebener Tarif (Stand: 2026-12-24) | Umfang |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | Nicht in Tabelle aufgeführt | Ideogram 4.6 Layerize (in zentraler Preistabelle unbestätigt) [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | 0,04 US$ pro Bild + 0,03 US$ pro Vordergrundebene, gedeckelt bei 0,94 US$ | Gleicher angegebener Tarif für 1K und 2K; keine weitere Berechnung ab 30 Vordergrundebenen [1] |
| `/v2/design/layerize/ideogram-3` (`Layerize Text`) | `ideogram.ai/features/api-pricing` | 0,09 US$ | Früherer Textebenen-Endpunkt von Ideogram 3.0 [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | 0,09 US$ | Veralteter v1-Endpunkt [4] |

Auf der Modellseite von Ideogram 4.6 Layerize veranschaulicht Ideogram zudem ein Szenario mit 1.000 Werbeanzeigen mit jeweils acht Vordergrundebenen für 280 US-Dollar (0,28 US-Dollar pro Bild) im Vergleich zu eigenen Schätzungen für Nano Banana 3 (ab 0,4536 US-Dollar) und Seedream 5.5 (0,323 US-Dollar).[1] Da diese Vergleiche auf der von Ideogram angegebenen Formel pro Ebene sowie auf Annahmen über die Abrechnungseinheiten konkurrierender Modelle beruhen, ist in der zentralen Preistabelle keine unabhängige Preisbestätigung für Ideogram 4.6 Layerize über alle Anwendungsfälle hinweg verzeichnet.[1][4]

## Gemeldete Benchmarks und unabhängige Tests von Ideogram 4.6 Layerize

Auf seiner offiziellen Produktseite veröffentlicht Ideogram mehrere interne und zitierte Kennzahlen für Ideogram 4.6 Layerize bei 2K-Auflösung.[1] Bei diesen Werten handelt es sich um vom Unternehmen gemeldete oder zitierte Angaben und nicht um unabhängig unter einheitlichen Bedingungen replizierte Ergebnisse:[1]

- **Zuverlässigkeit und Latenz (interner Test von Ideogram):** Über 75 Testbilder in 2K-Auflösung hinweg gab Layerize laut Ideogram bei 75 Anfragen (100 %) Ebenen zurück, verglichen mit 72 bei Nano Banana 3 (96 %) und 70 bei Seedream 5.5 (93,3 %).[1] Ideogram merkt an, dass die angegebene Verarbeitungszeit von rund 37 Sekunden für Layerize aus einem separaten Update nach einer Optimierung stammt, und weist darauf hin, dass diese Zeitangaben kein direktes Geschwindigkeitsverhältnis zu den früheren Medianwerten der Mitbewerber darstellen (111,6 Sekunden für Nano Banana 3 und 112,8 Sekunden für Seedream 5.5 über 67 gemeinsame Bilder hinweg).[1]
- **Menschliche Präferenz (von Ideogram zitierter Rapidata-Benchmark):** Ideogram verweist auf eine Auswertung von Rapidata vom 2026-12-21 mit rund 125.000 Antworten über sieben Modelle hinweg und nennt eine Gesamtpunktzahl von 1117 (±16) für Layerize gegenüber 1085 (±16) für Seedream 5.0 Pro.[1]
- **Internes Plakatbeispiel:** Für ein einzelnes Eisenbahnplakat, das aus 57 internen Bildern ausgewählt wurde, gibt Ideogram 26 extrahierte Ebenen und einen Rekonstruktionswert von 4,33 von 5 an.[1]

Außerhalb von Ideogram veröffentlichte der Entwickler Ivan Murzak am 2026-12-23 auf AI Game Dev praxisnahe Tests mit Spielegrafiken, bei denen er sechs 2K-Aufrufe über vier mit Ideogram 4.6 generierte flache Bilder ausführte.[6] Jeder Durchlauf dauerte einschließlich Upload, Warteschlange und Download zwischen 42 und 99 Sekunden und kostete zum Listenpreis insgesamt 1,71 US-Dollar.[6] Ein Entwurf für ein Spielemenü ließ sich sauber in 13 Vordergrundebenen zerlegen, wobei alle sieben Textelemente korrekt ausgelesen und sechs der Schriftart Cinzel zugeordnet wurden, während eine Side-Scroller-Szene eine nutzbare Zwei-Ebenen-Parallax-Aufteilung ergab (0,44 % der Pixel wichen nach dem erneuten Übereinanderlegen um mehr als rund 10 % ab).[6] Bei feineren angeforderten Schnitten rissen die Klippenebenen jedoch mit Löchern auf, und ein Test für ein Charakter-Rigging wurde aufgrund ausgefranster Kanten, flacher verdeckter Bereiche, eines fehlenden Arms hinter einem Schild und einer Lücke am Hals als unbrauchbar eingestuft.[6] Der Test hielt außerdem fest, dass eine Eingabe mit 2048 × 1152 Pixeln auf einer Ausgabefläche von 2730 × 1536 Pixeln zurückgegeben wurde und dass zugeordnete Schriftarten (wie Lilita One auf einem Banner) sich der ursprünglichen Logoschriftart lediglich annähern, statt sie exakt wiederherzustellen.[6]

## Bekannte Einschränkungen von Ideogram 4.6 Layerize

Die eigene Dokumentation von Ideogram weist darauf hin, dass verdeckte Hintergrundbereiche, die beim Verschieben eines Objekts sichtbar werden, KI-geschätzte Füllungen und keine wiederhergestellten Originalpixel sind, und empfiehlt eine manuelle Überprüfung feiner Details und Schatten, insbesondere bei starker Verdeckung.[1] Ebenso belässt die Textextraktion mit `editable_text=true` stilisierte oder nicht rekonstruierbare Beschriftungen fest in den Rasterbildebenen, anstatt eine Umwandlung jedes einzelnen Zeichens zu garantieren.[2]

Der unabhängige Testbericht von AI Game Dev ergänzt, dass Ideogram 4.6 Layerize Objekte mit klaren Umrissen zuverlässiger verarbeitete als künstlich vorgegebene Schnitte durch weiche Kanten oder Nebel, und stellte beim Charaktertest kleine vereinzelte Artefakte auf einfarbigem Hintergrund fest.[6] Zudem wurde betont, die Abmessungen der Arbeitsfläche aus der API-Antwort auszulesen, statt davon auszugehen, dass sie den Pixelabmessungen der Eingabe entsprechen.[6] Mit Stand vom 2026-12-24 sind keine breit angelegten, modellübergreifenden Drittanbieter-Benchmarks bestätigt, die Ideogram 4.6 Layerize über die von Ideogram zitierte Rapidata-Zusammenfassung und Tests einzelner Autoren hinaus gezielt untersuchen.[1][6]

## Häufig gestellte Fragen

### Was macht Ideogram 4.6 Layerize?

Ideogram 4.6 Layerize nimmt ein einzelnes flaches JPEG-, PNG- oder WebP-Bild (bis zu 50 MB) entgegen und zerlegt es in einen KI-rekonstruierten Hintergrund sowie separate transparente Vordergrundebenen samt Pixelkoordinaten und Zeichenreihenfolge. Mit `editable_text=true` werden rekonstruierbare Beschriftungen zusätzlich als bearbeitbare Textebenen ausgegeben. [1][2]

### Hält Ideogram 4.6 Layerize Text standardmäßig bearbeitbar?

Nein. In der v2-API ist `editable_text` standardmäßig auf `false` gesetzt, was bedeutet, dass Text innerhalb der Bildebenen verbleibt, sofern nicht ausdrücklich `editable_text=true` festgelegt wird. Beschriftungen, die das Modell nicht rekonstruieren kann, bleiben selbst bei aktivierter Option in den Bildebenen. [2]

### Kann Ideogram 4.6 Layerize ein vollständiges Design mit Ebenen als SVG oder HTML exportieren?

Für HTML ja: Über `GET /v2/design/html/{layerize_id}` lässt sich eine eigenständige HTML-Datei herunterladen. Für SVG können einzelne Textebenen eine zeitlich begrenzt gültige `svg_url` bereitstellen, doch die API-Dokumentation von Ideogram hält ausdrücklich fest, dass Ideogram 4.6 kein SVG für das gesamte Design garantiert. [2]

### Wie hoch ist der offizielle API-Preis für Ideogram 4.6 Layerize?

Mit Stand vom 2026-12-24 ist `/v2/design/layerize/ideogram-4-6` nicht in der zentralen API-Preistabelle von Ideogram (`ideogram.ai/features/api-pricing`) aufgeführt; dort finden sich lediglich ältere Layerize-Einträge für `ideogram-3` und v1 zu je 0,09 US-Dollar. Unabhängig davon nennt die offizielle Modellseite von Ideogram einen Preis von 0,04 US-Dollar pro Bild zuzüglich 0,03 US-Dollar pro Vordergrundebene, gedeckelt bei 0,94 US-Dollar ab 30 Vordergrundebenen. [1][4]

### Wie gut bewältigt Ideogram 4.6 Layerize komplexe Bearbeitungen wie Charakter-Rigging?

In unabhängigen Spielegrafik-Tests, die am 2026-12-23 auf AI Game Dev veröffentlicht wurden, trennte das Modell klar abgegrenzte Benutzeroberflächen-Entwürfe und einfache Vordergrundobjekte zuverlässig, lieferte jedoch unbrauchbare Ergebnisse, als es eine Figur in animierbare Einzelteile für das Rigging zerlegen oder nebelverhangene Klippen in mehrere Ebenen aufteilen sollte. [6]

## Zitierfähige Sätze

- Ideogram veröffentlichte Ideogram 4.6 Layerize am 2026-12-22, um flache Bilder in einen rekonstruierten Hintergrund und transparente Vordergrundebenen aufzuteilen. [1][6]
- Der API-Endpunkt von Ideogram 4.6 Layerize (`POST /v2/design/layerize/ideogram-4-6`) akzeptiert JPEG-, PNG- oder WebP-Dateien mit einer Größe von bis zu 50 MB. [2]
- In der API von Ideogram 4.6 Layerize ist `editable_text` standardmäßig auf `false` gesetzt, sodass Text in Rasterbildebenen verbleibt, sofern die Option nicht ausdrücklich aktiviert wird. [2]
- Die API-Dokumentation von Ideogram gibt an, dass Ideogram 4.6 Layerize den Download eigenständiger HTML-Dateien über `GET /v2/design/html/{layerize_id}` sowie SVG-Links für einzelne Textebenen unterstützt, jedoch kein SVG für das gesamte Design garantiert. [2]
- Mit Stand vom 2026-12-24 erscheint `/v2/design/layerize/ideogram-4-6` nicht unter `ideogram.ai/features/api-pricing`, während die offizielle Modellseite 0,04 US-Dollar pro Bild zuzüglich 0,03 US-Dollar pro Vordergrundebene bis maximal 0,94 US-Dollar angibt. [1][4]
- Laut Ideogram erreichte Ideogram 4.6 Layerize in einer Rapidata-Auswertung vom 2026-12-21 (rund 125.000 Antworten über sieben Modelle hinweg) einen Wert von 1117 (±16). [1]

## Zeitleiste

- 2023-08-24: Ideogram startet seine Plattform für generative KI in Toronto mit einer Seed-Finanzierung unter der Führung von Andreessen Horowitz und Index Ventures. [7][9]
- 2024-03-01: Semiconductor Reports berichtet über den Abschluss einer Series-A-Finanzierungsrunde von Ideogram in Höhe von 80 Millionen US-Dollar unter der Führung von Andreessen Horowitz. [8]
- 2026-12-21: Von Ideogram genanntes Datum der menschlichen Auswertung durch Rapidata zum Vergleich von sieben Modellen zur Bildzerlegung in Ebenen. [1]
- 2026-12-22: Ideogram stellt Ideogram 4.6 Layerize vor. [6]
- 2026-12-23: AI Game Dev veröffentlicht praxisnahe Spielegrafik-Tests zu Ideogram 4.6 Layerize in 2K-Auflösung. [6]

## Quellen

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (geprüft 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (geprüft 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (geprüft 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (geprüft 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. veröffentlicht 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (geprüft 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. veröffentlicht 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (geprüft 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. veröffentlicht 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (geprüft 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. veröffentlicht 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (geprüft 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. veröffentlicht 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (geprüft 2026-12-24; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Ideogram 4.6 Layerize." Version 1acd18cf, 2026-12-24. https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/de/wiki/ideogram-4-6-layerize](https://mimirwiki.com/de/wiki/ideogram-4-6-layerize)
