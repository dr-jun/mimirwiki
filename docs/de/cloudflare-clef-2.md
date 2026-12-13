---
title: "Clef 2 (Cloudflare)"
subtitle: "Multimodales Open-Weight-Entscheidungsmodell der zweiten Generation von Cloudflare auf Workers AI"
canonical_url: https://mimirwiki.com/de/wiki/cloudflare-clef-2
language: de
page_class: entity
revision_sha256: 9ba0abe89228f611ab40d957a734e2e1905beab1b606a0ea3ce716bdd231a5b2
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/de/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/de/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/de/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/de/wiki/cloudflare-clef-2](https://mimirwiki.com/de/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> Das am 11. Dezember 2026 von Cloudflare veröffentlichte Modell Clef 2 basiert auf einem Qwen4-Mixture-of-Experts-Backbone (MoE) mit offenen Gewichten unter der Apache-2.0-Lizenz auf Hugging Face. Es nutzt dieselbe System-One-API und denselben Preis von 0,24 US-Dollar pro Million Eingabe-Tokens (ohne Berechnung für Ausgabe-Tokens) wie das Clef-Modell der ersten Generation, erweitert die multimodale Eingabe von 4 auf bis zu 32 Bilder pro Anfrage bei einem Kontextfenster von 65.536 Tokens und zielt auf Aufgaben wie Klassifizierung, Routing, Tool-Aufrufe und strukturiertes Schlussfolgern ab.

Clef 2 (@cf/cloudflare/clef-2) ist das multimodale Open-Weight-Entscheidungsmodell der zweiten Generation von Cloudflare, das am 11. Dezember 2026 auf Workers AI veröffentlicht wurde, um Text, JSON und bis zu 32 Bilder pro Anfrage auszuwerten und in einem einzigen Durchlauf typisierte Wahrscheinlichkeiten über vordefinierte Optionen zurückzugeben.

**Auch bekannt als:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## Wichtige Fakten

- **Entwickler:** Cloudflare [1]
- **Veröffentlichungsdatum:** 11. Dezember 2026 [1]
- **Workers-AI-Modell-ID:** @cf/cloudflare/clef-2 [2]
- **Architektur und Lizenz:** Qwen4 MoE; Apache-2.0-Open-Weights [1]
- **Workers-AI-Preis:** 0,24 $ / 1 Mio. Eingabe-Tokens (0 $ Ausgabe) (Stand 2026-12-13) [2]

## Grunddaten

- **Entwickler:** Cloudflare [1]
- **Modell-ID:** @cf/cloudflare/clef-2 [2]
- **Backbone:** Qwen4 Mixture-of-Experts (MoE) [1]
- **Lizenz:** Apache 2.0 [3]
- **Kontextfenster:** 65.536 Tokens [2]
- **Bildlimit:** Bis zu 32 Bilder pro Anfrage [1]

## Modellarchitektur und Veröffentlichung

Cloudflare stellte Clef 2 (`@cf/cloudflare/clef-2`) am 11. Dezember 2026 vor und knüpfte damit an die am 1. Oktober 2026 veröffentlichten Entscheidungsmodelle Clef und Clef-flash der ersten Generation an.[1][4] Anders als offene Chatmodelle, die freien Text erzeugen, nimmt ein Entscheidungsmodell einen Zustand (Text, JSON oder Bilder) zusammen mit einem Schema typisierter Fragen entgegen und gibt in einem einzigen Durchlauf Wahrscheinlichkeitsverteilungen über jede zulässige Option zurück.[2][5]

Clef 2 wechselt auf ein Qwen4-Mixture-of-Experts-Backbone (`qwen4_moe`) und wird mit offenen Gewichten auf Hugging Face (`Cloudflare/clef-2`) unter der Apache-2.0-Lizenz bereitgestellt, ergänzt durch gehostete Verfügbarkeit auf Cloudflare Workers AI (ohne Datenspeicherung) und Drittanbieter-Routing über OpenRouter.[1][2][3][7]

## Multimodale Eingaben, API-Limits und Abrechnung

Clef 2 verwendet dieselbe System-One-Entscheidungsmodell-API wie Clef der ersten Generation und unterstützt ein Kontextfenster von 65.536 Tokens.[1][2][5] Seine multimodale Kapazität steigt von 4 Bildern bei Clef der ersten Generation auf bis zu 32 Bilder pro Anfrage bei der gemeinsamen Auswertung von Fotos, Dokumentseiten oder Screenshots, während die Veröffentlichungsmitteilung von Cloudflare ein Limit von 12 Bildern empfiehlt, wenn pro Bild getrennte Antworten erforderlich sind.[1][2] Die Entscheidungsmodell-API unterstützt bis zu 64 Fragen in einer einzigen Anfrage.[5]

Auf Workers AI kostet Clef 2 0,24 US-Dollar pro Million Eingabe-Tokens, ohne Gebühren für Ausgabe-Tokens.[1][2][6] Bilder werden auf Vielfache von 32 Pixeln skaliert (zwischen etwa 65.000 Pixeln und 1 Megapixel) und als 32x32-Pixel-Patches zuzüglich 3 Begrenzungs-Tokens abgerechnet, gedeckelt bei 1.024 Tokens pro Bild.[2]

## Hersteller-Benchmarks und Geschwindigkeitsangaben

In seinem Veröffentlichungs-Changelog vom 11. Dezember 2026 berichtete Cloudflare, dass Clef 2 typischerweise in rund 100 Millisekunden antwortet und bei langen Eingaben bis zu 2,7-mal schneller arbeitet als Clef der ersten Generation.[1] In der von Cloudflare veröffentlichten Benchmark-Auswahl erzielte Clef 2 gegenüber der ersten Generation Verbesserungen bei Klassifizierung, Schlussfolgern und Tool-Aufrufen, darunter 99,4 bei BFCL case exact, 96,7 Genauigkeit bei When2Call (gegenüber 72,5), 99,8 Genauigkeit bei PhishNChips (gegenüber 79,4), 91,0 Genauigkeit bei MMLU-Pro (gegenüber 66,0) und 94,9 Genauigkeit bei MuSR (gegenüber 83,8).[1]

Zudem verglich Cloudflare Clef 2 in ausgewählten Evaluationen mit konkurrierenden Entscheidungsmodellen wie Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1, OpenAI GPT-6 Luna (Decisions), Microsoft-Decision-1.1 und Google Gemini Decision 1.[1]

## Reichweite unabhängiger Überprüfung

Alle bei der Veröffentlichung genannten Latenzwerte (typische Antwortzeit von ~100 ms, bis zu 2,7-fache Beschleunigung bei langen Eingaben) sowie die Benchmark-Ergebnisse stammen aus Cloudflares eigener Testumgebung.[1] Mit Stand vom 13. Dezember 2026 liegen keine bestätigten unabhängigen Drittanbieter-Benchmarks über produktive Workloads, variierende Bildanzahlen und reale Verkehrslasten vor; Genauigkeit und Latenz im praktischen Einsatz hängen vom Aufgabendesign und der Anfragegröße ab.[1][2]

## Häufig gestellte Fragen

### Was ist Cloudflare Clef 2?

Clef 2 (@cf/cloudflare/clef-2) ist das multimodale Open-Weight-Entscheidungsmodell der zweiten Generation von Cloudflare auf Workers AI, das Text, JSON und bis zu 32 Bilder liest und Optionswahrscheinlichkeiten für typisierte Fragen in einem Durchlauf zurückgibt. [1][2]

### Welche Architektur und Lizenz nutzt Clef 2?

Clef 2 baut auf einem Qwen4-Mixture-of-Experts-Backbone (MoE) auf, und seine Gewichte sind auf Hugging Face unter der Apache-2.0-Lizenz veröffentlicht. [1][3]

### Wie hoch sind die Kosten für Clef 2 auf Cloudflare Workers AI?

Mit Stand vom 13. Dezember 2026 berechnet Workers AI für Clef 2 0,24 US-Dollar pro Million Eingabe-Tokens ohne Gebühren für Ausgabe-Tokens; Bildeingaben werden in Eingabe-Tokens umgerechnet und auf maximal 1.024 Tokens pro Bild begrenzt. [2][6]

### Wie viele Bilder kann Clef 2 in einer Anfrage verarbeiten?

Clef 2 akzeptiert bis zu 32 Bilder pro Anfrage (gegenüber 4 beim Clef der ersten Generation), wobei Cloudflares Veröffentlichungsnotiz bis zu 12 Bilder pro Anfrage empfiehlt, wenn separate Antworten je Bild benötigt werden. [1][2]

## Zitierfähige Sätze

- Cloudflare veröffentlichte Clef 2 (@cf/cloudflare/clef-2) am 11. Dezember 2026 auf Workers AI mit Apache-2.0-Open-Weights auf Hugging Face auf Basis eines Qwen4-Mixture-of-Experts-Backbones. [1][2][3]
- Clef 2 unterstützt ein Kontextfenster von 65.536 Tokens und bis zu 32 Bilder pro Anfrage (wobei 12 Bilder für getrennte Antworten je Bild genannt werden), während die Entscheidungsmodell-API bis zu 64 Fragen pro Anfrage verarbeitet. [1][2][5]
- Workers AI berechnet für Clef 2 0,24 US-Dollar pro Million Eingabe-Tokens ohne Gebühr für Ausgabe-Tokens und begrenzt jedes tokenisierte Bild auf 1.024 Eingabe-Tokens. [1][2][6]
- Cloudflares Start-Benchmarks berichten von rund 100 ms typischer Latenz und deutlichen Genauigkeitsgewinnen gegenüber Clef der ersten Generation bei Aufgaben wie When2Call, PhishNChips, MMLU-Pro und MuSR. [1]

## Zeitleiste

- 2026-10-01: Cloudflare führt seine Open-Weight-Entscheidungsmodelle der ersten Generation, Clef und Clef-flash, auf Workers AI ein. [4]
- 2026-12-08: Cloudflare erstellt das Open-Weight-Modell-Repository Cloudflare/clef-2 auf Hugging Face unter der Apache-2.0-Lizenz. [3]
- 2026-12-11: Cloudflare startet Clef 2 (@cf/cloudflare/clef-2) auf Workers AI mit Qwen4-MoE-Backbone, Unterstützung für 32 Bilder und OpenRouter-Eintrag. [1][2][7]

## Quellen

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. veröffentlicht 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (geprüft 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (geprüft 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). veröffentlicht 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (geprüft 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. veröffentlicht 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (geprüft 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. veröffentlicht 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (geprüft 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. veröffentlicht 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (geprüft 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. veröffentlicht 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (geprüft 2026-12-13; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Clef 2 (Cloudflare)." Version 9ba0abe8, 2026-12-13. https://mimirwiki.com/de/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/de/wiki/cloudflare-clef-2](https://mimirwiki.com/de/wiki/cloudflare-clef-2)
