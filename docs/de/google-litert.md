---
title: "Google LiteRT"
subtitle: "Die plattformübergreifende Laufzeitumgebung von Google für On-Device-ML und GenAI, aktualisiert am 17. Dezember 2026 um Desktop-Beschleuniger"
canonical_url: https://mimirwiki.com/de/wiki/google-litert
language: de
page_class: entity
revision_sha256: 331494e14130ce13f5b4278a967c521c376186c40d2c36e573c7b451b0f26c99
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/google-litert.md
  txt: https://mimirwiki.com/de/wiki/google-litert.txt
  json: https://mimirwiki.com/de/wiki/google-litert.json
  jsonld: https://mimirwiki.com/de/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/de/wiki/google-litert](https://mimirwiki.com/de/wiki/google-litert)

# Google LiteRT

> Am 17. Dezember 2026 stellte Google in LiteRT drei native Hardware-Beschleuniger für Desktops vor, mit denen sich Gemma 4 lokal ausführen lässt: NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI auf der Apple Neural Engine (macOS) und Intel OpenVINO auf Intel-NPUs (Windows). Googles interne Benchmarks melden auf ausgewählten Geräten schnellere Prefill- und Decode-Vorgänge bei langen Kontexten sowie einen deutlich geringeren Energieverbrauch gegenüber den Basispfaden. Unabhängige Tests auf verschiedener Hardware haben jedoch noch nicht bestätigt, wie weit sich diese Gewinne verallgemeinern lassen.

Google LiteRT ist eine Laufzeitumgebung für maschinelles Lernen und generative KI auf dem Gerät, die von Google AI Edge für eine leistungsstarke Bereitstellung auf Mobil-, Desktop- und Edge-Plattformen entwickelt wurde.

**Auch bekannt als:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## Wichtige Fakten

- **Entwickler:** Google AI Edge [4]
- **Datum des Desktop-Updates:** 17. Dezember 2026 [1]
- **Neue Backends:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **Modelle der Vorzeigedemos:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **Quell-Repositories:** github.com/google-ai-edge/LiteRT & LiteRT-LM [6]

## Grunddaten

- **Entwickler:** Google AI Edge [4]
- **Kategorie:** Laufzeitumgebung für On-Device-ML und Inferenz generativer KI [6]
- **LLM-Begleitprodukt:** LiteRT-LM [7]
- **Desktop-Backends (Dez. 2026):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **Zielplattformen:** Windows, Linux, macOS, Mobil- und Edge-Geräte [1]
- **Hinweis zu Benchmarks:** Interne Läufe von Google (Dez. 2026); variiert je nach Arbeitslast [1]

## Was LiteRT und LiteRT-LM leisten

LiteRT ist Googles Laufzeitumgebung für die Ausführung von Modellen für maschinelles Lernen und generative KI auf dem Gerät über verschiedene Edge-Plattformen hinweg. Sie bietet eine portable API, die herstellerspezifischen Compilercode überflüssig macht.[1][6] Neben der allgemeinen Laufzeitdokumentation pflegt Google LiteRT-LM speziell für die lokale Ausführung großer Sprachmodelle.[7]

Am 17. Dezember 2026 kündigte Google native Hardware-Beschleuniger für Desktops an, die gemeinsam mit NVIDIA, Apple und Intel entwickelt wurden, um die lokale Ausführung der Open-Weight-Modelle Gemma 4 auf GPUs und NPUs zu beschleunigen.[1]

## Drei am 17. Dezember 2026 eingeführte Desktop-Backends

| Backend | Betriebssystem / Hardware-Ziel | Getestetes Gemma-4-Modell | Interne Benchmark-Angabe von Google |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows & Linux (RTX-GPUs, z. B. RTX 5080 / RTX Spark) | Gemma 4 26B-A4B (MoE) | 64k-Prefill 7.157 Tok/s (1,6-fach gegenüber llama.cpp; TTFT 15,1 s → 9,0 s), Decode 159,8 Tok/s (1,4-fach / +48 %) [1] |
| Apple Core AI (ANE) | macOS (Neural Engine des MacBook Pro M4 Pro) | Gemma 4 E2B | 1,5-fach schnellere Zusammenfassung bei 13,2-fach geringerem Energieverbrauch (ca. 92 %) gegenüber dem standardmäßigen LiteRT-GPU-Backend [1][2] |
| Intel OpenVINO toolkit | Windows (NPU der Core Ultra Series 3, z. B. 386H) | Gemma 4 12B | ca. 1,3-fach schnelleres Decode bei etwa halber SoC-Decode-Energie pro Token gegenüber der integrierten GPU (WebGPU) [1] |

Jedes Backend zielt auf eine eigene Geräteklasse und Modellvariante ab. Die Modelle werden beim ersten Laden kompiliert bzw. spezialisiert und lokal zwischengespeichert.[1]

## Hinweise zu Langkontext-Speicher und Portabilität

Für Gemma 4 26B-A4B auf einer NVIDIA GeForce RTX 5080 mit 16 GB VRAM merkte Google an, dass die Expertengewichte etwa 11,6 GB beanspruchen. LiteRT hält daher KV-Caches im VRAM und streamt überschüssige Gewichte über CUDA-Host-Mapped-Memory, um Kontexte von bis zu 256k zu unterstützen (für 128k und 256k sind mindestens 20 GiB freier Host-Speicher erforderlich).[1] Auf einem Microsoft Surface Laptop Ultra mit NVIDIA RTX Spark berichtete Google bei 32k Kontext von 3.687 Tok/s Prefill (Time to First Token um 42 % von 14,8 s auf 8,6 s gesenkt) und 72,7 Tok/s Decode.[1]

Google wies außerdem darauf hin, dass TensorRT RTX als optionales Backend im Antigravity SDK, einem Toolkit für Coding-Agenten, verfügbar ist, neben eigenständigen Integrationsanleitungen für Windows und Linux.[1]

## Umfang der Benchmarks und nicht verifizierte Faktoren

Alle Angaben zu Beschleunigung und Energieeffizienz vom 17. Dezember 2026 stammen aus internen Benchmarks von Google unter bestimmten Bedingungen: Hardware, Energieplan von Windows 11, Quantisierung und Warm-Cache. Ein Beispiel ist LiteRT-LM TensorRT RTX 1.7 mit blockweisem INT4-QAT im Vergleich zu llama.cpp v1.1.1 mit Unsloth QAT UD-Q4_K_XL ohne den MTP-Drafter.[1] Ob ähnliche Gewinne auch mit anderen GPUs, Treibern, Betriebssystemen, Arbeitslasten und Kalt-Cache-Läufen erzielt werden, ist noch nicht bestätigt und bleibt bis zu umfassenderen unabhängigen Benchmarks offen.

## Häufig gestellte Fragen

### Welche Desktop-Beschleuniger hat Google im Dezember 2026 zu LiteRT hinzugefügt?

Google hat NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI mit Ausrichtung auf die Apple Neural Engine (macOS) und Intel OpenVINO mit Ausrichtung auf Intel-Core-Ultra-Series-3-NPUs (Windows) hinzugefügt. [1]

### Zielen alle drei Backends auf dasselbe Gemma-4-Modell ab?

Nein. Google hat Gemma 4 26B-A4B auf NVIDIA TensorRT RTX, Gemma 4 E2B auf Apple Core AI/Neural Engine und Gemma 4 12B auf Intel OpenVINO/NPU vorgestellt. [1]

### Sind die 1,6-fache Beschleunigung und die 13,2-fache Energieeinsparung unabhängig verifiziert?

Nein. Diese Werte stammen aus Googles internen Benchmarks vom Dezember 2026 mit bestimmten Modellen, Quantisierungsformaten, Energieeinstellungen und Hardware. Die Ergebnisse variieren je nach Arbeitslast und Gerät. [1]

### Wie viel Systemspeicher wird für 256k Kontext auf der RTX 5080 benötigt?

Eine Fußnote im Benchmark von Google besagt, dass für 128k und 256k Kontext auf der RTX 5080 mit 16 GB VRAM mindestens 20 GiB freier Host-Speicher erforderlich sind. [1]

## Zitierfähige Sätze

- Google LiteRT ist eine Laufzeitumgebung für On-Device-ML und generative KI, die mit LiteRT-LM für die lokale Bereitstellung von LLMs kombiniert wird. [6][7]
- Am 17. Dezember 2026 kündigte Google die Desktop-Beschleuniger-Backends NVIDIA TensorRT RTX, Apple Core AI und Intel OpenVINO für LiteRT an. [1]
- Im internen Benchmark von Google mit der RTX 5080 und 64k Kontext für Gemma 4 26B-A4B erreichte TensorRT RTX 1.7 7.157 Tok/s Prefill (TTFT 9,0 s gegenüber 15,1 s bei llama.cpp) und 159,8 Tok/s Decode (+48 %). [1]
- Auf einem MacBook Pro mit M4 Pro meldete Google, dass Gemma 4 E2B auf der Apple Neural Engine über Core AI 1,5-mal schneller lief und dabei 13,2-mal weniger Energie benötigte als das standardmäßige GPU-Backend von LiteRT. [1][2]
- Auf der NPU des Intel Core Ultra 9 386H über OpenVINO erreichte Gemma 4 12B laut Google ein etwa 1,3-fach schnelleres Decode bei etwa halber SoC-Decode-Energie pro Token gegenüber der integrierten GPU (WebGPU). [1]
- Google wies darauf hin, dass alle Desktop-Angaben vom Dezember 2026 interne Benchmarks unter bestimmten Quantisierungs- und Warm-Cache-Bedingungen widerspiegeln. [1]

## Zeitleiste

- 2026-12-17: Der Google Developers Blog kündigte die Beschleuniger TensorRT RTX, Apple Core AI und Intel OpenVINO für LiteRT an, mit denen Gemma 4 auf dem Desktop läuft. [1]
- 2026-12-18: Die Berichterstattung der Fachpresse hob die gemeldete Latenz auf der RTX 5080 und die angegebene Energieeinsparung auf der Neural Engine des M4 Pro hervor. [2]

## Quellen

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. veröffentlicht 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (geprüft 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. veröffentlicht 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (geprüft 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (geprüft 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (geprüft 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (geprüft 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (geprüft 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (geprüft 2026-12-19; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Google LiteRT." Version 331494e1, 2026-12-19. https://mimirwiki.com/de/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/de/wiki/google-litert](https://mimirwiki.com/de/wiki/google-litert)
