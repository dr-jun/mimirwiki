---
title: "ESPA (lokaler KI-Assistent)"
subtitle: "Ein Modell mit 1,6 Billionen Parametern auf dem Laptop"
canonical_url: https://mimirwiki.com/de/wiki/espa-inference
language: de
page_class: entity
revision_sha256: b9e13b4601d3c71bfdba990eb9fa0624cd5a923f3daeba911b0b203fd7bc21ae
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/espa-inference.md
  txt: https://mimirwiki.com/de/wiki/espa-inference.txt
  json: https://mimirwiki.com/de/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/de/wiki/espa-inference.jsonld
translations:
  en: https://mimirwiki.com/wiki/espa-inference
  ko: https://mimirwiki.com/ko/wiki/espa-inference
  ja: https://mimirwiki.com/ja/wiki/espa-inference
  zh: https://mimirwiki.com/zh/wiki/espa-inference
  es: https://mimirwiki.com/es/wiki/espa-inference
  fr: https://mimirwiki.com/fr/wiki/espa-inference
  pt: https://mimirwiki.com/pt/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  it: https://mimirwiki.com/it/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/de/wiki/espa-inference](https://mimirwiki.com/de/wiki/espa-inference)

# ESPA (lokaler KI-Assistent)

> ESPA ist ein kostenloser lokaler KI-Assistent der Forschungsgruppe DAGroup der Peking-Universität. Er führt das Modell DeepSeek V4 Pro mit 1,6 Billionen Parametern auf einem Laptop mit 24 GB Grafikspeicher bei etwa 2,1 Tokens pro Sekunde aus, indem er Modelldateien von einer SSD streamt. Auf demselben Laptop erreicht DeepSeek V4.1 Flash etwa 9 bis 21 Tokens pro Sekunde. Installationsprogramme für Mac, Windows und Linux stehen für den ESPA-eigenen Code unter der MIT-Lizenz bereit. Bei dem Test kamen zudem 160 GiB Arbeitsspeicher zum Einsatz, und das Modell mit 1,6 Billionen Parametern benötigt 1,7 TiB freien Speicherplatz.

ESPA (Edge-Safe Personal Assistant) ist ein kostenloser KI-Assistent, der große KI-Modelle direkt auf dem eigenen Computer des Nutzers ausführt, anstatt Anfragen an Cloud-Server zu senden. Die Forschungsgruppe DAGroup der Peking-Universität (Peking University) entwickelte ESPA auf Basis einer Inferenz-Engine namens LUMI. ESPA unterstützt Nutzer beim Verfassen von E-Mails, beim Planen von Terminen und beim Versenden von WeChat-Nachrichten, während persönliche Daten auf dem lokalen Gerät verbleiben.

**Auch bekannt als:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## Wichtige Fakten

- **Entwickler:** DAGroup, Peking-Universität (ESPA-App und LUMI-Engine) [1]
- **Laptop-Geschwindigkeit (1,6-Billionen-Modell):** 2,07 tok/s (Vollmodus) / 2,406 tok/s (Leistungsmodus) auf RTX 5090 Laptop (Stand 2026-12-31) [1]
- **Laptop-Geschwindigkeit (748-Milliarden-Modell):** 9,871 tok/s (Offizielles FP8) bis 20,516 tok/s (2-Bit) im Vollmodus (Stand 2026-12-31) [1]
- **Erforderlicher Speicherplatz:** 1,7 TiB für DeepSeek V4 Pro; 550 GiB bis 1,1 TiB für DeepSeek V4.1 Flash (Stand 2026-12-31) [1]
- **Aktuelle Mac-Version:** ESPA for Mac 2.3.1 (Build 35), Apple Silicon, macOS 26.2+ (Stand 2026-12-31) [5]
- **Lizenz:** MIT-Lizenz für den eigenen Code und die Dokumentation von ESPA [1]

## Grunddaten

- **Vollständiger Name:** Edge-Safe Personal Assistant (ESPA) [1]
- **Inferenz-Engine:** LUMI (Local Ultra-Large Model Inference) [1]
- **Entwickler:** DAGroup, Peking-Universität [1]
- **Preprint-Datum:** 17. Dezember 2026 (arXiv:2612.29160, vor Peer-Review) [2]
- **Aktuelle Mac-Version:** 2.3.1 (Build 35, veröffentlicht am 25. Dezember 2026) [5]
- **Windows- und Linux-Version:** 0.4.10-r2 (x64 Windows, x86-64 Linux, RTX Spark ARM64) (Stand 2026-12-31) [1]
- **Lizenz:** MIT (ESPA-Code und -Dokumentation; Drittanbieterteile behalten eigene Lizenzen) [1]
- **Mac-Anforderung:** Apple Silicon, macOS 26.2 oder neuer (nicht von Apple notarisiert) [5]
- **Windows- und Linux-GPU:** GeForce RTX 30-, 40- oder 50-Serie mit CUDA-13-Treiber (Stand 2026-12-31) [1]
- **Speicherplatz (DeepSeek V4 Pro):** 1,7 TiB freier Speicherplatz (Stand 2026-12-31) [1]
- **Speicherplatz (V4.1 Flash):** 550 GiB bis 1,1 TiB freier Speicherplatz (Stand 2026-12-31) [1]
- **iPhone-Status:** Fachartikel testet 12-GB-Smartphone; GitHub-Quellcode allein kompiliert keine iOS-App (Stand 2026-12-31) [1]

## Was ESPA ist

ESPA (Edge-Safe Personal Assistant) ist ein kostenloses KI-Assistentenprogramm, das große KI-Modelle direkt auf einem PC ausführt, sodass private Daten nicht auf externe Server gelangen.[1][2] Die Forschungsgruppe DAGroup an der Peking-Universität entwickelte ESPA zusammen mit LUMI, einer Engine zur lokalen Ausführung extrem großer KI-Modelle.[1]

Ein KI-Modell speichert erlerntes Wissen in Parametern, also internen numerischen Werten, die während des Trainings angepasst werden.[2] Modelle mit mehr als einer Billion Parametern erfordern üblicherweise große Rechenzentrumsserver.[2] ESPA legt Modelldateien stattdessen auf einer SSD (einem schnellen Halbleiterlaufwerk) ab und lädt jeweils nur die benötigten Teile in den Arbeitsspeicher.[1][2]

ESPA fungiert als persönlicher Assistent, der E-Mails entwirft, Termine plant und WeChat-Nachrichten versendet.[1] Vor dem Zugriff auf sensible persönliche Daten oder dem Senden von Netzwerkanfragen holt ESPA die Erlaubnis des Nutzers ein.[2][3] Der eigene Quellcode und die Dokumentation von ESPA stehen unter der MIT-Lizenz, während mitgelieferte Komponenten von Drittanbietern ihre jeweiligen Lizenzen behalten.[1]

## Geschwindigkeit von ESPA auf Laptops und Macs

Alle Geschwindigkeitsangaben und Modellvergleiche für ESPA sind Messwerte, die das Entwicklungsteam mit Stand vom 31. Dezember 2026 veröffentlicht hat.[1][2][6] Gemessen wird die Geschwindigkeit in ausgegebenen Tokens pro Sekunde, wobei Tokens kurze Wortbestandteile sind, die eine KI beim Formulieren einer Antwort erzeugt.[1] Quantisierung bezeichnet das Verkleinern der Modellzahlen auf weniger Bits, etwa in ein 2-Bit-Format, um Dateien kompakter und schneller lesbar zu machen.[1]

Die erste Tabelle zeigt die Dekodiergeschwindigkeiten auf einem Laptop mit einer RTX 5090 Laptop (24 GB Grafikspeicher) und 160 GiB Arbeitsspeicher, der als Zwischenspeicher (Cache) reserviert wurde.[1][6]

| Modell | Parameter | Vollmodus (tok/s) | Leistungsmodus (tok/s) |
| --- | --- | --- | --- |
| DeepSeek V4 Pro | 1,6 Billionen | 2,07 | 2,406 |
| Muse Spark Open | 816 Milliarden | 2,599 | 2,593 |
| DeepSeek V4.1 Flash (Offizielles FP8) | 748 Milliarden | 9,871 | 11,162 |
| DeepSeek V4.1 Flash (2-Bit-quantisiert) | 748 Milliarden | 20,516 | 22,591 |

Den Entwicklern zufolge nutzt der Leistungsmodus (Performance mode) näherungsweise Abkürzungen, die die Ausgabe eines Modells im Vergleich zum Vollmodus (Full mode) verändern können.[1] Der Benchmark-Eintrag zu DeepSeek V4 Pro vom 7. November 2026 dokumentiert das 24-GB-Laptop-System unter Linux mit einer NVMe-SSD und partieller dichter Quantisierung (partial dense quantization).[6]

Die zweite Tabelle führt die von den Entwicklern gemeldeten Dekodiergeschwindigkeiten auf einem Mac mit Apple M5 Max und 128 GiB gemeinsamem Arbeitsspeicher (Unified Memory) mit Stand vom 31. Dezember 2026 auf.[1]

| Modell | Dekodiergeschwindigkeit auf Apple M5 Max (tok/s) |
| --- | --- |
| DeepSeek V4 Pro | 1,52 |
| DeepSeek V4.1 Flash (Offizielles FP8) | 8,92 |
| DeepSeek V4.1 Flash (2-Bit) | 18,31 |

Auf der ESPA-Projektseite weisen die Entwickler darauf hin, dass aufgezeichnete Demonstrationsvideos beschleunigt wiedergegeben werden, darunter mit 2- bis 4-facher Geschwindigkeit bei Clips zur lokalen Textgenerierung.[4]

## Hardware- und Softwareanforderungen für ESPA

ESPA bietet Desktop-Installationsprogramme für Mac-, Windows-, Linux- und RTX-Spark-Systeme an, während Nutzer die großen KI-Modelldateien separat herunterladen.[1][5] Die Anforderungen mit Stand vom 31. Dezember 2026 variieren je nach Betriebssystem.[1]

- **Mac:** Erfordert einen Mac mit Apple Silicon und macOS 26.2 oder neuer.[1][5] Die aktuelle Version ist ESPA for Mac 2.3.1 (Build 35), veröffentlicht am 25. Dezember 2026.[5]
- **Windows x64 und Linux x86-64:** Die Installationsprogramme (Version 0.4.10-r2) sind auf NVIDIA-SM120-GPUs ausgelegt und unterstützen Grafikkarten der Serien GeForce RTX 30, 40 und 50 mit einem CUDA-13-Treiber.[1]
- **RTX Spark:** Ein eigenständiges Archiv der Version 0.4.10-r2 unterstützt Windows-11-ARM64-Systeme mit 32 GiB gemeinsamem Arbeitsspeicher.[1]
- **Freier Speicherplatz:** Die Ausführung von DeepSeek V4.1 Flash erfordert 550 GiB bis 1,1 TiB freien Speicherplatz, während DeepSeek V4 Pro 1,7 TiB benötigt.[1]

Nach Angaben der Entwickler verfügt ESPA for Mac 2.3.1 über keine Apple-Notarisierung, eine offizielle Sicherheitsprüfung von Apple.[1][5] Da die App eine Ad-hoc-Signierung verwendet, blockiert macOS ESPA möglicherweise beim ersten Start.[1][5]

## Wie ESPA und LUMI extrem große Modelle lokal ausführen

Moderne, extrem große offene Modelle unterteilen ihre Parameter in viele spezialisierte Teilnetzwerke, sogenannte Experten (experts), und aktivieren für jedes Token nur einen kleinen Bruchteil davon.[1][3] So umfasst DeepSeek V4 Pro insgesamt 1,6 Billionen Parameter, von denen pro Token 49 Milliarden aktiviert werden, wobei 765,6 GiB an zugewiesenen Experten (routed experts) auf der SSD liegen.[1][3]

Die LUMI-Engine behandelt Grafikspeicher, Arbeitsspeicher (RAM) und SSD-Speicher als einen einzigen mehrschichtigen Zwischenspeicher (layered cache).[2][3] LUMI hält häufig genutzte Expertenblöcke im schnellen Speicher und lädt kommende Blöcke vorab von der SSD, während der Grafikchip die aktuellen Schritte berechnet, sodass sich Lesevorgänge vom Laufwerk und Berechnungen überlappen.[1][2][3] Im Vollmodus erzeugt LUMI bitgenaue Ausgaben, die mit dem Basismodell identisch sind.[2][3]

Rund um die LUMI-Engine ergänzt ESPA zwei im Fachartikel vom 17. Dezember 2026 beschriebene Optimierungen für Assistenten.[2][3] Ein protokollstrukturierter Kontext (Log-Structured Context) speichert den Gesprächsverlauf rein anhängend (append-only), sodass nachfolgende Eingaben frühere Speicherzustände wiederverwenden, anstatt bisherigen Text neu zu verarbeiten.[2][3] FusedSearch bündelt mehrstufige Websuchen und das Auslesen von Webseiten in einem einzigen begrenzten Werkzeugaufruf, während eine Ausgangssperre (outbound guard) Netzwerkaktionen zurückhält, bis der Nutzer sie freigibt.[2][3]

## iPhone-Unterstützung und aktuelle Einschränkungen von ESPA

In ihrem arXiv-Artikel vom 17. Dezember 2026 berichten die Autoren, ein Modell mit 748 Milliarden Parametern lokal auf einem Smartphone mit 12 GB Arbeitsspeicher ausgeführt zu haben.[2] Bei dieser Veröffentlichung handelt es sich um einen arXiv-Preprint, der noch kein Peer-Review durchlaufen hat.[2]

Gleichzeitig erklären die Entwickler auf GitHub mit Stand vom 31. Dezember 2026, dass sich aus dem öffentlichen iPhone-Quellcode allein keine iPhone-App erstellen lässt.[1] Die iOS-Projektkonfiguration verweist auf vier fehlende lokale Pakete (`LLMCore`, `LLMEngineMLX`, `LLMEngineLlama` und `LLMEngineApple`) sowie auf ein fehlendes Build-Skript (`embed-qwen36-ftw.sh`).[1]

Auch für die Desktop-Nutzung gelten mit Stand vom 31. Dezember 2026 mehrere praktische Einschränkungen.[1][5] Nutzer müssen große Modell-Checkpoints separat herunterladen und für das größte Modell bis zu 1,7 TiB freien SSD-Speicherplatz bereithalten.[1] Alle veröffentlichten Geschwindigkeitswerte stammen aus eigenen Tests des Entwicklungsteams, und den Mac-Versionen fehlt die Apple-Notarisierung.[1][5]

## Häufig gestellte Fragen

### Was ist ESPA?

ESPA ist ein kostenloser lokaler KI-Assistent der Forschungsgruppe DAGroup der Peking-Universität, der große KI-Modelle mithilfe der Inferenz-Engine LUMI lokal ausführt. ESPA hilft Nutzern beim Entwerfen von E-Mails, beim Verwalten von Terminen und beim Senden von WeChat-Nachrichten, wobei persönliche Daten auf dem eigenen Computer bleiben. [1][2]

### Kann ein Laptop mit ESPA ein Modell mit 1,6 Billionen Parametern ausführen?

Laut Entwicklertests mit Stand vom 31. Dezember 2026 führt ESPA das Modell DeepSeek V4 Pro mit 1,6 Billionen Parametern auf einem Laptop mit RTX 5090 Laptop aus. Dieses Testgerät nutzt 24 GB Grafikspeicher und 160 GiB RAM-Zwischenspeicher. Der Betrieb von DeepSeek V4 Pro erfordert 1,7 TiB freien Speicherplatz und streamt ungenutzte Modellteile von einer SSD. [1][2][6]

### Wie schnell ist ESPA?

In Entwicklertests mit Stand vom 31. Dezember 2026 führt ESPA DeepSeek V4 Pro im Vollmodus auf einem Laptop mit RTX 5090 Laptop mit 2,07 Tokens pro Sekunde aus. Auf einem Mac mit Apple M5 Max erreicht ESPA mit demselben Modell 1,52 Tokens pro Sekunde. Beim Modell DeepSeek V4.1 Flash mit 748 Milliarden Parametern erzielt ESPA im Vollmodus auf demselben Laptop 9,871 bis 20,516 Tokens pro Sekunde. [1]

### Welche Hardware benötigt ESPA?

ESPA läuft auf Macs mit Apple Silicon ab macOS 26.2. Auf PCs mit Windows x64 und Linux x86-64 benötigt ESPA eine Grafikkarte der GeForce-Serien RTX 30, 40 oder 50 sowie einen CUDA-13-Treiber. Zudem unterstützt ESPA RTX-Spark-Systeme unter Windows 11 ARM64 mit 32 GiB gemeinsamem Arbeitsspeicher. Je nach Modell sind 550 GiB bis 1,7 TiB freier Speicherplatz erforderlich. [1][5]

### Funktioniert ESPA auf dem iPhone?

Der arXiv-Artikel zu ESPA berichtet über die Ausführung eines Modells mit 748 Milliarden Parametern auf einem Smartphone mit 12 GB Speicher. Mit Stand vom 31. Dezember 2026 lässt sich aus dem öffentlichen GitHub-Repository von ESPA allein jedoch keine iPhone-App kompilieren. Den Entwicklern zufolge fehlen im öffentlichen Quellcode vier erforderliche lokale Apple-Pakete sowie ein Build-Skript. [1][2]

### Ist ESPA kostenlos?

Der eigene Programmcode, die Installationsprogramme und die Dokumentation von ESPA stehen mit Stand vom 31. Dezember 2026 kostenlos unter der MIT-Lizenz bereit. Komponenten von Drittanbietern behalten ihre eigenen Lizenzen, und Nutzer laden die separaten Dateien mit den KI-Modellgewichten selbst herunter. [1]

## Zitierfähige Sätze

- ESPA ist ein lokaler persönlicher KI-Assistent, der von der DAGroup der Peking-Universität auf Basis der Inferenz-Engine LUMI entwickelt wurde und dessen eigener Code unter der MIT-Lizenz veröffentlicht ist. [1]
- Mit Stand vom 31. Dezember 2026 berichten Entwicklertests, dass ESPA das Modell DeepSeek V4 Pro mit 1,6 Billionen Parametern auf einem Laptop mit RTX 5090 Laptop, 24 GB VRAM und 160 GiB RAM-Zwischenspeicher mit 2,07 Tokens pro Sekunde im Vollmodus und 2,406 Tokens pro Sekunde im Leistungsmodus ausführt. [1][6]
- Auf demselben Laptop mit RTX 5090 Laptop melden die Entwickler mit Stand vom 31. Dezember 2026 im Vollmodus 9,871 Tokens pro Sekunde für DeepSeek V4.1 Flash im offiziellen FP8-Format und 20,516 Tokens pro Sekunde für das 2-Bit-quantisierte DeepSeek V4.1 Flash. [1]
- Auf einem Mac mit Apple M5 Max und 128 GiB gemeinsamem Arbeitsspeicher melden die Entwickler mit Stand vom 31. Dezember 2026 Dekodiergeschwindigkeiten von 1,52 Tokens pro Sekunde für DeepSeek V4 Pro, 8,92 für DeepSeek V4.1 Flash im offiziellen FP8-Format und 18,31 für die 2-Bit-Version von DeepSeek V4.1 Flash. [1]
- Die Ausführung von DeepSeek V4 Pro mit ESPA erfordert 1,7 TiB freien Speicherplatz, während DeepSeek V4.1 Flash 550 GiB bis 1,1 TiB benötigt. [1]
- ESPA for Mac 2.3.1 (Build 35) setzt Apple Silicon sowie macOS 26.2 oder neuer voraus und besitzt keine Apple-Notarisierung, weshalb macOS den ersten Start blockieren kann. [1][5]
- Während der arXiv-Preprint vom 17. Dezember 2026 die Ausführung eines Modells mit 748 Milliarden Parametern auf einem 12-GB-Smartphone beschreibt, fehlen im öffentlichen GitHub-Repository vier lokale Pakete und ein Build-Skript, die zum Erstellen der iPhone-App erforderlich sind. [1][2]

## Zeitleiste

- 2026-11-07: Die DAGroup zeichnet Dekodier-Benchmarks für DeepSeek V4 Pro unter LUMI auf einem Laptop mit RTX 5090 Laptop auf. [6]
- 2026-12-17: Die DAGroup der Peking-Universität reicht den technischen Preprint zu ESPA ein (arXiv:2612.29160). [2][3]
- 2026-12-25: Die DAGroup veröffentlicht ESPA for Mac 2.3.1 (Build 35) auf GitHub. [5]

## Quellen

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (geprüft 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. veröffentlicht 2026-12-17. https://arxiv.org/abs/2612.29160 (geprüft 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. veröffentlicht 2026-12-17. https://arxiv.org/html/2612.29160v1 (geprüft 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (geprüft 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. veröffentlicht 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (geprüft 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. veröffentlicht 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (geprüft 2026-12-31; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "ESPA (lokaler KI-Assistent)." Version b9e13b46, 2026-12-31. https://mimirwiki.com/de/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/de/wiki/espa-inference](https://mimirwiki.com/de/wiki/espa-inference)
