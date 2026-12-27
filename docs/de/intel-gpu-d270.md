---
title: "Intel GPU D270 (Crescent Island)"
subtitle: "Intels Xe3P-Rechenzentrums-GPU als luftgekühlte 350-W-PCIe-Karte für KI-Inferenz"
canonical_url: https://mimirwiki.com/de/wiki/intel-gpu-d270
language: de
page_class: entity
revision_sha256: 9d836bb83f381f6b72f45dd7e27ff0dd74f0cf465746d485455f7f8e9e5a5e21
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/de/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/de/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/de/wiki/intel-gpu-d270.jsonld
translations:
  en: https://mimirwiki.com/wiki/intel-gpu-d270
  ko: https://mimirwiki.com/ko/wiki/intel-gpu-d270
  ja: https://mimirwiki.com/ja/wiki/intel-gpu-d270
  zh: https://mimirwiki.com/zh/wiki/intel-gpu-d270
  es: https://mimirwiki.com/es/wiki/intel-gpu-d270
  fr: https://mimirwiki.com/fr/wiki/intel-gpu-d270
  pt: https://mimirwiki.com/pt/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  it: https://mimirwiki.com/it/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/de/wiki/intel-gpu-d270](https://mimirwiki.com/de/wiki/intel-gpu-d270)

# Intel GPU D270 (Crescent Island)

> Die Intel GPU D270 führt Intels Inferenz-Produktfamilie GPU D-Series an; sie wurde am 14. Oktober 2025 als Crescent Island vorgestellt und am 12. Oktober 2026 auf dem OCP Global Summit offiziell benannt. Sie bietet 32 Xe3P-Kerne (je 256 Vektor- und XMX-Einheiten), bis zu 1,3 PFLOPS FP8-Spitzenleistung und ein luftgekühltes 350-W-PCIe-5.0-x16-Format. Intels Karte nutzt 160 GB LPDDR5X-Speicher, während ODM-Partner bis zu 480 GB verbauen können. Das Sampling begann im Oktober 2026 (Ziel: 2. Halbjahr 2026); die breite Verfügbarkeit wird für 2027 erwartet, Preise sind unbekannt. Bei Intels frühen Vorserienmessungen am 12. Dezember 2026 (Qwen4-35B-A3B, MXFP4, TP1) erreichten vLLM und SGLang fast 1.000 Ausgabe-Tokens/s unter 8 ms mittlerer TPOT sowie über 2.000 Ausgabe-Tokens/s unter 30 ms mittlerer TPOT.

Die Intel GPU D270 (zuvor unter dem Codenamen Crescent Island bekannt) ist ein von Intel entwickelter Grafikprozessor für Rechenzentren, der auf KI-Inferenz statt auf 3D-Grafik ausgelegt ist. Basierend auf der Xe3P-Mikroarchitektur und konzipiert als luftgekühlte PCIe-5.0-x16-Karte mit 350 W, verfügt Intels eigenes Modell über 160 GB LPDDR5X-Speicher, während Partner- und ODM-Konfigurationen bis zu 480 GB bieten.

**Auch bekannt als:** Crescent Island, Intel GPU D-Series, D270

## Wichtige Fakten

- **Architektur:** Intel Xe3P (32 Kerne: 256 Vektor-, 256 XMX-Einheiten) [4]
- **Speicherkonfiguration:** 160 GB LPDDR5X (Intel-Karte); bis zu 480 GB (ODM-Partner) [4]
- **Formfaktor / TDP:** Luftgekühlte PCIe-5.0-x16-Karte mit 350 W [4]
- **Sampling / Verfügbarkeit:** Sampling ab Okt. 2026 (H2 2026); breite Verfügbarkeit für 2027 erwartet [4]
- **Preise / unabhängige Tests:** Preise und unabhängige Benchmarks bis Dez. 2026 unveröffentlicht [4]

## Grunddaten

- **Produktname:** Intel GPU D270 (GPU D-Series) [4]
- **Codename:** Crescent Island [2]
- **Hersteller:** Intel Corporation [2]
- **Mikroarchitektur:** Xe3P (inferenzorientiert, ohne 3D-/RT-/Display-Blöcke) [4]
- **Rechendaten (Intel):** 32 Xe3P-Kerne, 32 MB L2, 1,3 PFLOPS FP8-Spitzenleistung, FP4-FP64 [4]
- **Speicher:** 160 GB LPDDR5X (Intel-Karte); bis zu 480 GB (ODM-/Partnerkarten) [4]
- **Angebene Bandbreite (Intel):** 1,5 TB/s [4]
- **Kühlung / Bus:** 350 W luftgekühlt, PCIe 5.0 x16 [4]
- **Medienblock:** 4 Encoder und 4 Decoder [4]
- **Kunden-Sampling:** Gestartet im Oktober 2026 (Ziel H2 2026) [4]

## Ankündigungsgeschichte und Positionierung als reine Inferenzlösung

Intel stellte die Rechenzentrums-GPU mit dem Codenamen Crescent Island am 14. Oktober 2025 auf dem OCP Global Summit vor und positionierte sie als energie- und kostenoptimierten Inferenzbeschleuniger für herkömmliche, luftgekühlte Unternehmensserver.[2][5] Auf der Computex 2026 im Juni hob die Berichterstattung Intels luftgekühltes 350-W-PCIe-Design sowie Partnerkonfigurationen mit bis zu 480 GB LPDDR5X hervor.[6] Im August 2026 erläuterten Intel-Architekten auf der Konferenz Hot Chips 2026 den Fokus von Crescent Island auf Tokens pro Watt, hohe Speicherkapazität und offene Software für agentische KI-Inferenz.[3]

Am 12. Oktober 2026 gab Intel der Produktfamilie auf dem OCP Global Summit offiziell den Namen Intel GPU D-Series mit der D270 als Spitzenmodell und bestätigte den Beginn der Auslieferung von Mustern an Kunden (Customer Sampling).[4] Intel strebt eine breite Verfügbarkeit im Jahr 2027 an, wobei genaue Erscheinungstermine und Preise bislang nicht genannt wurden.[4][6]

## Architektur und veröffentlichte Hardwarespezifikationen

Laut Angaben von Intel, über die Jon Peddie Research berichtete, ist die D270 der erste Chip auf Basis von Xe3P, einer speziell für Inferenz angepassten Weiterentwicklung von Xe3.[4] Intel verzichtete auf Raytracing-Hardware, 3D-Grafikeinheiten und Display-Pipelines, um die Chipfläche gezielt für Matrix- und Vektorberechnungen zu nutzen.[4]

| Spezifikation | Veröffentlichter Wert | Hinweise |
| --- | --- | --- |
| Kerne | 32 Xe3P-Kerne | 8 Vektor- + 8 XMX-Matrixeinheiten pro Kern (je 256 insgesamt)[4] |
| XMX-Systoliktiefe | 16 Stufen | Erhöht gegenüber 4 Stufen bei Xe3[4] |
| Cache | 32 MB gemeinsamer L2 | 1 MB Registerdatei und 512 KB L1 pro Kern[4] |
| FP8-Spitzenrechenleistung | 1,3 PFLOPS | Unterstützt Datentypen von FP4 bis FP64[4][6] |
| Speicher (Intel-Karte) | 160 GB LPDDR5X | Bis zu 480 GB bei ODM-/Partnermodellen[4] |
| Speicherbandbreite (Intel) | 1,5 TB/s | Herstellerangabe[4] |
| Medienblock | 4 Encoder / 4 Decoder | Videounterstützung für multimodale Pipelines[4] |
| Leistungsaufnahme / Formfaktor | 350 W, luftgekühlt | PCIe-5.0-x16-Karte[4] |

Nach Angaben von Intel kann eine einzelne Karte Modelle mit bis zu 300 Milliarden Parametern bedienen, während ein Server mit acht GPUs je nach Quantisierung und Arbeitslast Modelle mit mehr als 1 Billion Parametern verarbeiten kann.[4]

## Offener Software-Stack und Intels frühe Messungen vom Dezember 2026

Am 23. Dezember 2026 veröffentlichte Intel Ergebnisse zur Softwarebereitschaft, welche die Unterstützung der Open-Source-Serving-Frameworks vLLM und SGLang auf der D270 belegen.[1] Bei den genannten Werten handelt es sich um Intels eigene frühe Vorserienmessungen (Early Engineering Measurements) vom 12. Dezember 2026 auf einer einzelnen Vorserienkarte (TP1, von 4 installierten Karten) in einem Server mit einem Intel-Xeon-6741P-Prozessor (48 Kerne, 768 GB DDR5) und Ubuntu 26.04.1.[1] Die getestete GPU-Karte verfügte über 160 GiB LPDDR5X (163.828 MiB), einen fest auf 2.500 MHz eingestellten GT0-Takt und ein Leistungslimit von 350 W.[1]

Unter Verwendung des Modells Qwen4-35B-A3B mit MXFP4-Quantisierung, einer Arbeitslast von 8.192 Eingabe-Tokens und 1.024 Ausgabe-Tokens (neutraler Textdatensatz von AIPerf) sowie aktivierter Multi-Token Prediction (MTP) meldete Intel sowohl für SGLang als auch für vLLM folgenden Gesamtdurchsatz bei der Ausgabe:[1]

- **Interaktives Szenario:** Nahezu 1.000 Ausgabe-Tokens pro Sekunde bei einer mittleren Zeit pro Ausgabe-Token (Mean Time Per Output Token, TPOT) von unter 8 Millisekunden.[1]
- **Hochdurchsatz-Szenario:** Über 2.000 Ausgabe-Tokens pro Sekunde bei einer mittleren TPOT von unter 30 Millisekunden.[1]
- **MTP-Akzeptanz:** SGLang erreichte eine Akzeptanzlänge (Acceptance Length) von 2,82 (~60,5 % Akzeptanzrate für entworfene Tokens); vLLM erzielte 2,60 (~53,3 %).[1]

Intel wies darauf hin, dass die Leistung beim spekulativen Dekodieren (Speculative Decoding) je nach Arbeitslast und Akzeptanzlänge variiert, und kennzeichnete sämtliche Werte als frühe Vorserienmessungen auf Vorserienhardware.[1]

## Unbestätigte Details und Grenzen der Aussagekraft

Mit Stand vom 27. Dezember 2026 hat Intel weder Listenpreise noch genaue Termine für die allgemeine Verfügbarkeit im Jahr 2027, endgültige Serienspezifikationen für die 480-GB-Partnerkarten oder unabhängige Benchmark-Ergebnisse von Drittanbietern bekannt gegeben.[1][4] Da die Zahlen vom Dezember 2026 ausschließlich aus Intels Vorserientests mit einer einzelnen Karte und einem einzigen quantisierten Modell stammen, ist die tatsächliche Praxis-Leistung über verschiedene Modelle und Multi-Karten-Cluster hinweg noch unbestätigt.[1]

## Häufig gestellte Fragen

### In welchem Verhältnis stehen die Intel GPU D270 und Crescent Island zueinander?

Crescent Island war Intels ursprünglicher Codename, der am 14. Oktober 2025 vorgestellt wurde. Auf dem OCP Global Summit am 12. Oktober 2026 gab Intel der Produktfamilie offiziell den Namen Intel GPU D-Series, angeführt von der D270. [2][4]

### Über wie viel Speicher verfügt die Intel GPU D270?

Intels eigene D270-Karte wird mit 160 GB LPDDR5X-Speicher ausgeliefert. Ökosystem- und ODM-Partner können Konfigurationen mit bis zu 480 GB LPDDR5X fertigen. [4][6]

### Wie lauten die wichtigsten Hardwarespezifikationen und die Leistungsaufnahme der D270?

Laut Angaben von Intel nutzt die D270 32 Xe3P-Kerne (256 Vektor- und 256 XMX-Einheiten), 32 MB L2-Cache, 1,3 PFLOPS FP8-Spitzenrechenleistung, 1,5 TB/s Speicherbandbreite sowie FP4-FP64-Unterstützung in einer luftgekühlten PCIe-5.0-x16-Karte mit 350 W ohne 3D-Grafik-, Raytracing- oder Display-Blöcke. [4][6]

### Wann wird die Intel GPU D270 erhältlich sein und wie viel kostet sie?

Die Bemusterung durch Kunden (Customer Sampling) begann im Oktober 2026 (innerhalb von Intels Zielzeitraum H2 2026), die breite Verfügbarkeit wird für 2027 erwartet. Preise und genaue Auslieferungstermine wurden noch nicht bekannt gegeben. [4][6]

### Was wurde in Intels Benchmark-Beitrag vom Dezember 2026 gemessen?

Am 12. Dezember 2026 führte Intel frühe Vorserienmessungen auf einer einzelnen D270-Vorserienkarte (160 GiB LPDDR5X, 350 W, Xeon-6741P-Host) mit Qwen4-35B-A3B (MXFP4, 8.192 Eingabe / 1.024 Ausgabe, MTP aktiviert, neutraler AIPerf-Text, TP1) durch. Sowohl SGLang als auch vLLM erreichten fast 1.000 Ausgabe-Tokens/s unter 8 ms mittlerer TPOT sowie über 2.000 Ausgabe-Tokens/s unter 30 ms mittlerer TPOT. [1]

## Zitierfähige Sätze

- Intel stellte Crescent Island am 14. Oktober 2025 vor und gab ihr am 12. Oktober 2026 auf dem OCP Global Summit offiziell den Namen Intel GPU D270 (GPU D-Series). [2][4]
- Intels eigene D270-Karte bietet 160 GB LPDDR5X-Speicher, während ODM-Partner Karten mit bis zu 480 GB fertigen können. [4]
- Die D270 nutzt 32 Xe3P-Kerne (256 Vektor- und 256 XMX-Einheiten) auf einer luftgekühlten 350-W-PCIe-5.0-x16-Karte, die von Intel mit 1,3 PFLOPS FP8-Spitzenleistung und 1,5 TB/s Bandbreite angegeben wird. [4]
- Das Kunden-Sampling der Intel GPU D270 begann im Oktober 2026, während Preise und unabhängige Drittanbieter-Benchmarks weiterhin unveröffentlicht sind. [4]
- In Intels frühen Vorserientests vom 12. Dezember 2026 auf einer Vorserienkarte (Qwen4-35B-A3B, MXFP4, 8K ein / 1K aus, MTP ein, TP1) erreichten SGLang und vLLM jeweils fast 1.000 Ausgabe-Tokens/s unter 8 ms mittlerer TPOT und über 2.000 Ausgabe-Tokens/s unter 30 ms mittlerer TPOT. [1]

## Zeitleiste

- 2025-10-14: Intel kündigt auf dem OCP Global Summit 2025 seine künftige inferenzorientierte Rechenzentrums-GPU mit dem Codenamen Crescent Island (Xe3P, 160 GB LPDDR5X) an. [2][5]
- 2026-06: Berichte zur Computex 2026 nennen Details zum luftgekühlten 350-W-PCIe-Design und zu Partnermodellen mit bis zu 480 GB LPDDR5X. [6]
- 2026-08-24: Intel präsentiert auf der Hot Chips 2026 die Architektur von Crescent Island für agentische KI-Inferenz. [3]
- 2026-10-12: Auf dem OCP Global Summit führt Intel die Produktbezeichnung Intel GPU D270 (D-Series) ein, veröffentlicht Kernspezifikationen und startet das Kunden-Sampling. [4]
- 2026-12-12: Intel führt frühe Inferenz-Vorserienmessungen auf einer D270-Vorserienkarte mit Qwen4-35B-A3B unter SGLang und vLLM durch. [1]
- 2026-12-23: Intel veröffentlicht seine Mitteilung zur D270-Softwarebereitschaft mit den Details der frühen Messungen vom 12. Dezember. [1]

## Quellen

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. veröffentlicht 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (geprüft 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. veröffentlicht 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (geprüft 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. veröffentlicht 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (geprüft 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. veröffentlicht 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (geprüft 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. veröffentlicht 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (geprüft 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. veröffentlicht 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (geprüft 2026-12-27; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Intel GPU D270 (Crescent Island)." Version 9d836bb8, 2026-12-27. https://mimirwiki.com/de/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/de/wiki/intel-gpu-d270](https://mimirwiki.com/de/wiki/intel-gpu-d270)
