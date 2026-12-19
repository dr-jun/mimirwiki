---
title: "Muse Glimmer 1.5"
subtitle: "Metas Open-Weights-Multimodalmodell mit 30 Mrd. Parametern unter Apache 2.0, entwickelt für lokale agentische und Coding-Workflows"
canonical_url: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
language: de
page_class: entity
revision_sha256: 31bfcdd226feaad094bc218dc080f6a8692776e3f321f85be4068bad4d3ee953
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/de/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/de/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/de/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/de/wiki/muse-glimmer-1-5](https://mimirwiki.com/de/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta hat Muse Glimmer 1.5 auf Hugging Face und dev.meta.ai veröffentlicht, und zwar in voller BF16-Präzision (59,6 GB) zusammen mit quantisierungsbewusst trainierten 4-Bit-Checkpoints (GGUF, NVFP4, INT4), ExecuTorch-Exporten, DFlash-2-Drafter für spekulatives Decodieren und der Open-Source-Inference-Engine muse-inference. Das Modell akzeptiert Text-, Bild- und Videoeingaben und bietet einstellbaren Reasoning-Aufwand von low bis xhigh. Mit 4-Bit-KV-Cache-Quantisierung passt ein Kontextfenster von 1 Million Token in 32 GB RAM. Die tatsächlichen Geschwindigkeiten auf verschiedenen Consumer-Geräten müssen jedoch noch durch breitere unabhängige Tests bestätigt werden.

Muse Glimmer 1.5 ist ein multimodales Open-Weights-Sprachmodell von Meta mit dichten 30 Milliarden Parametern. Es wurde am 18. Dezember 2026 unter der Apache-2.0-Lizenz veröffentlicht und ist für lokales Coding und mehrstufige agentische Workflows auf Consumer-Hardware gedacht.

**Auch bekannt als:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## Wichtige Fakten

- **Veröffentlichungsdatum:** 18. Dezember 2026 [1]
- **Architektur und Größe:** 30 Mrd. Parameter, dicht, multimodal (Text, Bild, Video) [1]
- **Lizenz:** Apache 2.0 (Open Weights) [1]
- **Kontext und Speicher:** 1 Mio. Token in ca. 21,8 bis 22,1 GiB (Gewichte plus 4-Bit-KV-Cache) [1]
- **Lokale Laufzeitumgebungen:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## Grunddaten

- **Entwickler:** Meta [1]
- **Veröffentlichungsdatum:** 18. Dezember 2026 [1]
- **Parameter:** 30 Milliarden (dicht) [1]
- **Modalitäten:** Eingabe von Text, Bild, Video [8]
- **Lizenz:** Apache 2.0 [1]
- **Quantisierungsformate:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **Spekulativer Drafter:** DFlash-2 (Assistant-Checkpoints) [8]

## Modelldesign und Umfang der Veröffentlichung

Muse Glimmer 1.5, eingeführt am 18. Dezember 2026, behält die dichte Architektur mit 30 Milliarden Parametern von Muse Glimmer 1.0 bei, verbessert Coding-, Reasoning- und mehrstufige agentische Fähigkeiten aber deutlich.[1][6] Das Modell akzeptiert native Text-, Bild- und Videoeingaben, unterstützt einstellbaren Reasoning-Aufwand von `low` bis `xhigh` und bleibt hinsichtlich Scaffolds und Harnesses mit Muse Glimmer 1.0 kompatibel.[1][8]

Meta hat die Gewichte unter der freizügigen Apache-2.0-Lizenz auf Hugging Face und `dev.meta.ai` veröffentlicht, zusammen mit `muse-inference`, einer Open-Source-Inference-Engine für lokale Ausführung auf Basis von PyTorch, ExecuTorch und Helion.[1] Meta gibt an, das Modell sei im Rahmen des Meta Superintelligence Scaling Framework evaluiert worden und habe vor der Veröffentlichung die Freigabeschwellen erreicht.[1]

## Distributionsformate und Hardware-Speicherbedarf

Meta hat acht Repositories in der Muse-Glimmer-1.5-Sammlung veröffentlicht, damit Entwickler ein Format wählen können, das zu ihrer Laufzeitumgebung und GPU passt.[8]

| Checkpoint | Format | Größe (Modell + DFlash-2-Drafter) | Hauptanwendungsfall |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17,4 GB + 1,9 GB | `llama.cpp` auf Apple Silicon, CPUs, AMD/Intel und GPUs vor Blackwell [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | NVIDIA-ModelOpt-Safetensors | 17,4 GB + 1,9 GB | `SGLang` / `vLLM` auf NVIDIA-GPUs ab Blackwell [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | Gepackte INT4-Safetensors | 16,0 GB + 1,8 GB | Entwickler von Engines und eigene Konverter (kein standardmäßiges direktes Laden) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | ExecuTorch-Export | je nach Zielplattform | Lokale Bereitstellung mit `muse-inference` [8] |
| `Muse-Glimmer-1.5-30B` | BF16-Safetensors | 59,6 GB + 5,5 GB | Forschung mit voller Präzision und Fine-Tuning [2][8] |

Laut Metas Quantisierungstabelle belegen die Gewichte zusammen mit einem 4-Bit-KV-Cache für 1 Million Token etwa 22,1 GiB bei INT4 (durchschnittlicher Genauigkeitsverlust von 2,0 % über 16 Benchmarks) und 21,8 GiB bei NVFP4 (Verlust von 1,3 %). Nicht enthalten sind etwa 2,5 bis 3,5 GiB für Laufzeit-Berechnungen und Aktivierungspuffer.[1] Meta weist darauf hin, dass GPUs mit 24 GiB einen Kontext von 512K verarbeiten, bei Auslagerung des Vision-Encoders auf die CPU auch 1M. 32 GB RAM fassen den vollen Kontext von 1M.[1]

## Gemeldete Benchmark-Ergebnisse

Mit der Einstellung `xhigh` meldete Meta deutliche Fortschritte gegenüber Muse Glimmer 1.0 (`high`) in agentischen, Coding-, multimodalen und mehrsprachigen Evaluierungen.[1][6]

| Benchmark | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (Coding) | 74,1 | 4,4 | 63,0 |
| Terminal-Bench 4.1-AA | 34,9 | 0,5 | 21,2 |
| FrontierCode-AA 2.0 | 26,2 | 1,3 | 16,1 |
| AutomationBench-AA | 65,0 | 6,8 | 57,9 |
| Agents' Last Exam v1.1 | 39,7 | 13,2 | 28,9 |
| AA-Briefcase v1.1 (Elo) | 1.547 | 480 | 1.485 |
| OSWorld v2.1 (multimodal) | 32,1 | 1,9 | 17,2 |
| VideoMME v2 | 66,0 | 52,3 | 62,8 |

Metas Hinweise zur Evaluierungsmethodik besagen, dass Modelle von Drittanbietern mit gemeinsamen Einstellungen evaluiert wurden, die nicht eigens für den jeweiligen Anbieter abgestimmt sind. Die Ergebnisse spiegeln daher möglicherweise nicht die anbieteroptimierte Leistung wider.[7] Im veröffentlichten Intelligence Index von Artificial Analysis nannte Metas Blog Werte aus v5.0.2 (34 bei 88,65 Mio. Ausgabe-Token). TestingCatalog gab unter Berufung auf Artificial Analysis für v5.1 einen Wert von 31 an.[1][6]

## Durchsatzangaben und ungeprüfte Grenzen

Meta hat Kurven für Prefill- und Decode-Durchsatz veröffentlicht, und zwar für NVIDIA RTX 5090 (NVFP4 und INT4), A100, AMD MI300X und Apple M5 Max. Für die RTX 5090 (NVFP4) werden 258,6 Decode-Token/s bei 128 Eingabe-Token und 12,9K Prefill-Token/s bei 2K Eingabe-Token angegeben.[1] Meta warnt in `GETTING_STARTED.md` jedoch, dass die Unterstützung in den Inference-Engines noch über Draft-Pull-Requests eingeführt wird. Nutzer sollten daher keine optimalen Geschwindigkeiten erwarten, bevor diese Änderungen zusammengeführt sind.[8]

Die reale Geschwindigkeit, der dauerhafte Speicherverbrauch und die Zuverlässigkeit bei Tool-Nutzung auf verschiedenen Consumer-Laptops, älteren GPUs und reinen CPU-Systemen sind außerhalb der von Meta veröffentlichten Benchmarks noch nicht verifiziert.

## Häufig gestellte Fragen

### Welche Lizenz verwendet Muse Glimmer 1.5?

Meta hat Muse Glimmer 1.5 unter der Open-Weights-Lizenz Apache 2.0 veröffentlicht. [1][6]

### Welchen Hugging-Face-Checkpoint sollten Verbraucher wählen?

Meta empfiehlt Muse-Glimmer-1.5-30B-GGUF (17,4 GB + 1,9 GB gebündelter Drafter) für llama.cpp auf Apple Silicon, CPUs, AMD/Intel und GPUs vor Blackwell sowie NVFP4 für SGLang oder vLLM auf NVIDIA-GPUs ab Blackwell. Der INT4-Checkpoint ist für Entwickler von Engines und eigene Konverter gedacht. [3][4][5][8]

### Wie viel Speicher wird für einen Kontext von 1 Million Token benötigt?

Mit 4-Bit-KV-Cache-Quantisierung benötigen die Gewichte zusammen mit einem KV-Cache für 1 Mio. Token etwa 21,8 GiB (NVFP4) bis 22,1 GiB (INT4), ohne etwa 2,5 bis 3,5 GiB Laufzeitpuffer. Meta gibt an, dass 32 GB RAM einen Kontext von 1 Mio. Token fassen. GPUs mit 24 GiB fassen einen Kontext von 512K, bei CPU-Auslagerung des Vision-Encoders auch 1 Mio. Token. [1]

### Gibt es bereits unabhängige Hardware-Benchmarks?

Noch nicht in diesen Quellen zum Veröffentlichungstag. Meta weist außerdem darauf hin, dass die Integration in die Upstream-Engines noch läuft und sich die Geschwindigkeiten verbessern können, sobald diese Änderungen eingeflossen sind. [8]

## Zitierfähige Sätze

- Am 18. Dezember 2026 hat Meta Muse Glimmer 1.5 veröffentlicht, ein multimodales Modell (Text, Bild, Video) mit dichten 30 Milliarden Parametern unter der Apache-2.0-Lizenz. [1][8]
- Meta verteilt fünf Hauptvarianten: BF16 (59,6 GB), GGUF Q4_K (17,4 GB), NVFP4 (17,4 GB), gepacktes INT4 (16,0 GB) und ExecuTorch. Sie werden jeweils mit DFlash-2-Drafter für spekulatives Decodieren angeboten. [2][3][4][5][8]
- Mit 4-Bit-KV-Cache-Quantisierung benötigen die Gewichte zusammen mit 1 Mio. Kontext etwa 21,8 GiB (NVFP4, 1,3 % Verlust) oder 22,1 GiB (INT4, 2,0 % Verlust), ohne etwa 2,5 bis 3,5 GiB Laufzeitpuffer. [1]
- Bei der Reasoning-Einstellung xhigh meldet Meta für DeepSWE v1.1 einen Wert von 74,1, für Terminal-Bench 4.1-AA 34,9 und für AutomationBench-AA 65,0. [1]
- Die Evaluierungsmethodik von Meta besagt, dass die Baselines von Drittanbietern gemeinsame Einstellungen verwendeten, die nicht eigens für den jeweiligen Anbieter abgestimmt waren. [7]
- Meta warnt in GETTING_STARTED.md, dass die Unterstützung in den Upstream-Engines noch eingeführt wird und daher noch keine optimalen Geschwindigkeiten zu erwarten sind. [8]

## Zeitleiste

- 2026-12-04: Meta hat für das Vergleichsdiagramm der Veröffentlichung Werte aus dem Artificial Analysis Intelligence Index v5.0.2 verwendet. [7]
- 2026-12-18: Meta hat die Gewichte von Muse Glimmer 1.5 (BF16, GGUF, NVFP4, INT4, ExecuTorch), die DFlash-2-Drafter und muse-inference unter Apache 2.0 veröffentlicht. [1][2][8]

## Quellen

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. veröffentlicht 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (geprüft 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). veröffentlicht 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (geprüft 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). veröffentlicht 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (geprüft 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). veröffentlicht 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (geprüft 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). veröffentlicht 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (geprüft 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. veröffentlicht 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (geprüft 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (geprüft 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). veröffentlicht 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (geprüft 2026-12-19; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Muse Glimmer 1.5." Version 31bfcdd2, 2026-12-19. https://mimirwiki.com/de/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/de/wiki/muse-glimmer-1-5](https://mimirwiki.com/de/wiki/muse-glimmer-1-5)
