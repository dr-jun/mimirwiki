---
title: "OCRia-nano"
subtitle: "CPU-optimierte Open-Weight-Modellfamilie von LlamaIndex für Dokumenten-OCR und Layout-Parsing in LiteParse"
canonical_url: https://mimirwiki.com/de/wiki/ocria-nano
language: de
page_class: entity
revision_sha256: 42cfbf66ed5769eb0c7c4accaf06602b2b67dee36c221b05e45d09874b4780a7
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/ocria-nano.md
  txt: https://mimirwiki.com/de/wiki/ocria-nano.txt
  json: https://mimirwiki.com/de/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/de/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/de/wiki/ocria-nano](https://mimirwiki.com/de/wiki/ocria-nano)

# OCRia-nano

> Nach dem am 23. November 2026 veröffentlichten OCRia-nano-1-Paper mit 8,1 Millionen Parametern veröffentlichte LlamaIndex am 10. Dezember 2026 OCRia-nano-1.5. Die 1.5-Pipeline umfasst insgesamt 32 Millionen Parameter mit neu aufgebauten Texterkennungs-, Erkennungs- und Layout-Modellen, erreicht im 16-Kern-CPU-Benchmark von LlamaIndex 26 Seiten pro Sekunde und stellt die offenen Gewichte auf Hugging Face unter einer modifizierten OpenRAIL-Lizenz bereit.

OCRia-nano ist eine CPU-basierte Modellfamilie zur Dokumentenerkennung und zum Parsing, die von LlamaIndex für den lokalen Open-Source-Parser LiteParse entwickelt wurde und Text, Tabellen sowie Lesereihenfolge aus gescannten und nativen Dokumenten ohne Server-GPUs extrahiert.

**Auch bekannt als:** OCRia-nano-1.5, OCRia-nano-1

## Wichtige Fakten

- **Entwickler:** LlamaIndex [1]
- **Neueste Version:** OCRia-nano-1.5 (10. Dezember 2026) [1]
- **Pipeline-Größe (1.5):** 32 Millionen Parameter (gegenüber 8,1 Mio. in v1) [1]
- **Gemeldete CPU-Geschwindigkeit:** 26 Seiten/Sek. auf 16-Kern-CPU (Herstellertest) [1]
- **Lizenz:** Modifizierte OpenRAIL-Lizenz [4]

## Grunddaten

- **Modellfamilie:** OCRia-nano [3]
- **Entwickler:** LlamaIndex [1]
- **Ziel-Laufzeitumgebung:** Lokale CPU (LiteParse) [5]
- **Veröffentlichung v1.5:** 10. Dezember 2026 [1]
- **Parameter v1.5:** 32 Millionen insgesamt [1]
- **Lizenz der Gewichte:** Modifizierte OpenRAIL [4]

## Zweck und Rolle innerhalb von LiteParse

OCRia-nano ist die leichtgewichtige, CPU-orientierte Dokumenten-Parsing-Modellfamilie von LlamaIndex, die für die lokale Ausführung innerhalb von LiteParse konzipiert wurde und sich von Server-GPU-Modellen wie OCRia-1.5 unterscheidet.[1][2][5] Anstatt jede Seite durch ein großes Vision-Language-Modell auf einer GPU laufen zu lassen, extrahiert LiteParse nach Möglichkeit nativen PDF-Text samt Geometrie und ruft OCRia-nano-Modelle für die optische Zeichenerkennung (OCR), Tabellenstruktur und Dokumentlesereihenfolge auf.[5][7]

Entwickler können OCRia-nano direkt über die LiteParse-Anleitungen und die in der LiteParse-CLI-Referenz dokumentierten Befehlszeilenoptionen aufrufen.[2][6]

## Entwicklung von OCRia-nano-1 zu OCRia-nano-1.5

Am 23. November 2026 veröffentlichten die LlamaIndex-Forscher Logan Markewich und Simon Suo das Preprint zu OCRia-nano-1 auf arXiv und beschrieben eine CPU-Parsing-Pipeline mit 8,1 Millionen Parametern, die räumliche LiteParse-Extraktion mit einem gemeinsamen Tabellen- und Layout-Rekonstruktionsmodell (LayoutNet) kombiniert und 27,8 Seiten pro Sekunde auf 16 vCPUs sowie einen Wert von 59,2 auf ParseBench-2 erreichte.[7]

Am 10. Dezember 2026 veröffentlichte LlamaIndex OCRia-nano-1.5 mit neu aufgebauten Modellarchitekturen, verbesserter Texterkennung und -identifikation sowie erweitertem Training über breitere Dokumenttypen hinweg.[1] Die 1.5-Dokumentenerkennungspipeline umfasst insgesamt 32 Millionen Parameter und verarbeitet Text, Tabellen und Layout in gescannten Dokumenten.[1][2]

## Benchmark-Bedingungen des Herstellers und Lizenzierung

In seinem Veröffentlichungsbeitrag vom 10. Dezember 2026 meldete LlamaIndex für OCRia-nano-1.5 einen Durchsatz von 26 Seiten pro Sekunde in seiner 16-Kern-CPU-Benchmark-Umgebung.[1] Dieser Wert spiegelt die Testkonfiguration des Entwicklers auf einem 16-Kern-CPU-System wider und stellt keine garantierte Geschwindigkeit über alle Consumer- oder Server-Prozessoren hinweg dar.[1]

Die Modellgewichte werden auf Hugging Face (`llamaindex/OCRia-nano`, aktualisiert am 10. Dezember 2026) unter einer modifizierten OpenRAIL-Lizenz gehostet, die in der Datei `LICENSE` des Repositorys hinterlegt ist.[3][4]

## Unbestätigte Hardware-übergreifende und mehrsprachige Reproduzierbarkeit

Mit Stand vom 14. Dezember 2026 ist durch unabhängige Drittanbieter-Benchmarks nicht verifiziert, ob OCRia-nano-1.5 den vom Hersteller gemeldeten Durchsatz von 26 Seiten pro Sekunde sowie die Genauigkeit über vielfältige Dokumenttypen, nicht-englische Sprachen, verrauschte Scans und unterschiedliche CPU-Architekturen hinweg reproduziert.[1][3]

## Häufig gestellte Fragen

### Welche Dokumentelemente verarbeitet OCRia-nano-1.5?

OCRia-nano-1.5 ist eine 32-Millionen-Parameter-CPU-Pipeline für LiteParse, die Text, Tabellen sowie Layout und Lesereihenfolge aus gescannten und nativen Dokumenten extrahiert. [1][2][5]

### Unter welchen Bedingungen wurde die Geschwindigkeit von 26 Seiten pro Sekunde gemessen?

LlamaIndex meldete 26 Seiten pro Sekunde für OCRia-nano-1.5 in seinem eigenen, am 10. Dezember 2026 angekündigten 16-Kern-CPU-Benchmark-Test. [1]

### Wie unterscheidet sich OCRia-nano-1.5 von OCRia-nano-1?

OCRia-nano-1 (arXiv-Paper vom 23. November 2026) verwendete eine Pipeline mit 8,1 Millionen Parametern, während OCRia-nano-1.5 (10. Dezember 2026) die Architektur auf 32 Millionen Parameter mit stärkerer Texterkennung und -identifikation umbaute. [1][7]

### Welche Lizenz gilt für die OCRia-nano-Modellgewichte?

Die öffentlichen Modellgewichte auf Hugging Face (llamaindex/OCRia-nano) werden unter einer modifizierten OpenRAIL-Lizenz vertrieben. [3][4]

## Zitierfähige Sätze

- LlamaIndex veröffentlichte OCRia-nano-1.5 am 10. Dezember 2026 als CPU-basierte OCR- und Layout-Parsing-Pipeline mit 32 Millionen Parametern für LiteParse. [1][2][5]
- LlamaIndex berichtete, dass OCRia-nano-1.5 in seinem 16-Kern-CPU-Benchmark-Test 26 Seiten pro Sekunde verarbeitet. [1]
- Das vorangegangene OCRia-nano-1-arXiv-Paper (23. November 2026) stellte eine CPU-Parsing-Pipeline mit 8,1 Millionen Parametern vor, die LiteParse mit LayoutNet kombiniert. [7]
- Die auf Hugging Face (llamaindex/OCRia-nano) gehosteten öffentlichen OCRia-nano-Gewichte unterliegen einer modifizierten OpenRAIL-Lizenz. [3][4]

## Zeitleiste

- 2026-11-23: LlamaIndex-Forscher veröffentlichen das OCRia-nano-1-arXiv-Paper, das eine CPU-Parsing-Pipeline mit 8,1 Mio. Parametern für LiteParse beschreibt. [7]
- 2026-12-10: LlamaIndex veröffentlicht OCRia-nano-1.5 (32 Mio. Parameter, 26 Seiten/Sek. auf 16-Kern-CPU) und aktualisiert das Hugging-Face-Modell-Repository. [1][3]

## Quellen

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. veröffentlicht 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (geprüft 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (geprüft 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). veröffentlicht 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (geprüft 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (geprüft 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (geprüft 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (geprüft 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. veröffentlicht 2026-11-23. https://arxiv.org/abs/2611.38018 (geprüft 2026-12-14; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "OCRia-nano." Version 42cfbf66, 2026-12-14. https://mimirwiki.com/de/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/de/wiki/ocria-nano](https://mimirwiki.com/de/wiki/ocria-nano)
