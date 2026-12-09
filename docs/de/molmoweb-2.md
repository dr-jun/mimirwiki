---
title: "MolmoWeb 2"
subtitle: "Visuelle Webagenten von Ai2 mit offen dokumentiertem Trainingsverfahren und verstärkendem Lernen"
canonical_url: https://mimirwiki.com/de/wiki/molmoweb-2
language: de
page_class: entity
revision_sha256: ef3dc0ddd45f16c01f88e2739f0f8caf81bd416a1d5f99dda163c90737c74974
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/de/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/de/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/de/wiki/molmoweb-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmoweb-2
  ko: https://mimirwiki.com/ko/wiki/molmoweb-2
  ja: https://mimirwiki.com/ja/wiki/molmoweb-2
  zh: https://mimirwiki.com/zh/wiki/molmoweb-2
  es: https://mimirwiki.com/es/wiki/molmoweb-2
  fr: https://mimirwiki.com/fr/wiki/molmoweb-2
  pt: https://mimirwiki.com/pt/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  it: https://mimirwiki.com/it/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/de/wiki/molmoweb-2](https://mimirwiki.com/de/wiki/molmoweb-2)

# MolmoWeb 2

> Das Allen Institute for AI (Ai2) veröffentlichte MolmoWeb 2 am 2. Dezember 2026 unter der Apache-2.0-Lizenz. Die visuellen Webagenten mit 4, 9 oder 27 Milliarden Parametern basieren auf den multimodalen Modellen Qwen3.5 und Qwen3.6. Das Training umfasst eine zweistufige überwachte Feinabstimmung und verstärkendes Lernen auf realen Websites. Modellgewichte, Datensätze, Trainingscode und Evaluierungswerkzeuge sind öffentlich verfügbar.

MolmoWeb 2 ist eine Familie visueller Webagenten mit offen dokumentiertem Trainingsverfahren, die das Allen Institute for AI (Ai2) am 2. Dezember 2026 in Varianten mit 4, 9 und 27 Milliarden Parametern veröffentlichte. Ein MolmoWeb-2-Agent erhält eine natürlichsprachige Aufgabe, wertet Browser-Screenshots aus und gibt Aktionen wie Klicken, Tippen, Scrollen und Navigieren als strukturierte Werkzeugaufrufe aus.

**Auch bekannt als:** MolmoWeb2, 몰모웹 2

## Wichtige Fakten

- **Entwickler:** Allen Institute for AI (Ai2) [1]
- **Veröffentlichungsdatum:** 2026-12-02 [1]
- **Modellgrößen:** 4, 9 und 27 Milliarden Parameter [2]
- **Lizenz:** Apache-2.0 (Stand 2026-12-07) [3]

## Grunddaten

- **Entwickler:** Allen Institute for AI (Ai2), mit Koautoren von UW und CMU [2]
- **Veröffentlichungsdatum:** 2026-12-02 [1]
- **Vorgänger:** MolmoWeb (veröffentlicht am 24. März 2026) [6]
- **Modellgrößen:** 4B (Qwen3.5-4B), 9B (Qwen3.5-9B), 27B (Qwen3.6-27B) [5]
- **Eingabe:** Aufgabentext, die letzten 30 Schritte als Text und der aktuelle Screenshot [5]
- **Ausgabeformat:** Ein Gedankenschritt und ein computer_use-Werkzeugaufruf (Koordinaten von 0 bis 1000) [5]
- **Lizenz:** Apache-2.0 (Stand 2026-12-07) [3]
- **Repository:** github.com/allenai/molmoweb [5]

## Überblick und Veröffentlichungsgeschichte von MolmoWeb 2

Das Allen Institute for AI (Ai2) kündigte MolmoWeb 2 am 2. Dezember 2026 als Nachfolger von MolmoWeb an. Der ursprüngliche offene visuelle Webagent war am 24. März 2026 vorgestellt worden, sein vollständiger Quellcode folgte am 10. April 2026.[1][6] Bei der ersten Version stand das Erlernen der Browserautomatisierung anhand von Demonstrationen im Mittelpunkt. MolmoWeb 2 ergänzt verstärkendes Lernen (Reinforcement Learning, RL) auf realen Websites und ein erweitertes Sicherheitstraining. Das vollständige Trainingsverfahren bleibt offen dokumentiert.[1][2]

Ai2 veröffentlichte unter der Apache-2.0-Lizenz die Modellgewichte für drei Größen (4B, 9B und 27B), Zwischenstände aus den Trainingsstufen 1 und 2 auf Hugging Face sowie Trainingsdatensätze, Pipelines zur Datenerzeugung, Trainingsskripte und eine Evaluierungsumgebung im GitHub-Repository `allenai/molmoweb`.[1][3][4][5] Der Code von MolmoWeb 1 bleibt unter dem Tag `v1.0` und im Branch `molmoweb1` auf dem damaligen Stand erhalten.[5]

## Architektur, Trainingsdaten und verstärkendes Lernen bei MolmoWeb 2

Die Modelle von MolmoWeb 2 bauen auf multimodalen Qwen-Basismodellen auf. MolmoWeb2-4B verwendet Qwen3.5-4B, MolmoWeb2-9B verwendet Qwen3.5-9B und MolmoWeb2-27B verwendet Qwen3.6-27B.[5] Bei der Ausführung erhält der Agent in jedem Schritt die natürlichsprachige Aufgabe, die letzten 30 Schritte als Text und den aktuellen Browser-Screenshot. Anschließend gibt er einen Gedankenschritt und genau einen Aufruf des Werkzeugs `computer_use` aus. Die Klickkoordinaten sind auf eine Skala von 0 bis 1000 normiert.[5]

Das Training läuft in drei Phasen ab. Auf zwei Stufen der überwachten Feinabstimmung (Supervised Fine-Tuning, SFT) folgt asynchrones verstärkendes Lernen auf realen Websites.[2][5] Die veröffentlichten SFT-Datensätze umfassen MolmoWebMix2 mit 62.000 Browser-Aktionsfolgen zu weniger verbreiteten Websites, websiteübergreifenden Aufgaben und der Ablehnung schädlicher Anfragen, MolmoWebMix2-Grounding mit 71.000 Beispielen für das Zeigen auf Positionen und das Lokalisieren von Webelementen sowie MolmoWebMix2-VQA mit 71.000 Frage-Antwort-Beispielen zu Screenshots.[5] Dem technischen Bericht zufolge läuft die asynchrone RL-Trainingsschleife etwa dreimal so schnell pro Schritt, wenn ein großes Sprachmodell (LLM) den Belohnungswert mit einem einzigen Aufruf bestimmt. Auf diese Kombination führen die Autoren die größten Verbesserungen in den Benchmarks zurück.[2]

## Benchmarkergebnisse und Testbedingungen für MolmoWeb 2

Ai2 verwendete für die Evaluation die Umgebung Browser Use mit einem sichtbaren Browserbereich von 1280 × 720 Pixeln, höchstens 100 Schritten pro Aufgabe, einer Sampling-Temperatur von 0,7 und einem `top_p`-Wert von 0,8. Jeder Benchmark wurde einmal ausgeführt und dreimal bewertet. Berichtet wird der Mittelwert der drei Bewertungen.[5] Die Ergebnisse von MolmoWeb2-27B (RL) auf Online-Mind2Web und Odysseys wurden für die offiziellen Ranglisten von den jeweiligen Benchmark-Autoren bewertet.[5]

| Modell (RL) | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2 (Ablauf / Ergebnis) | Odysseys (Durchschnitt / vollständig) |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89,1 % | 60,3 % | 62,4 % | 55,3 % / 34,2 % | 55,3 % / 30,5 % |
| MolmoWeb2-9B | 88,5 % | 66,8 % | 65,8 % | 52,7 % / 34,5 % | 63,2 % / 38,5 % |
| MolmoWeb2-27B | 94,2 % | 75,3 % | 68,4 % | 67,2 % / 41,6 % | 73,3 % / 46,0 % |

Beim 27B-Modell stieg die Erfolgsquote durch RL auf Online-Mind2Web von 64,8 % nach der zweiten SFT-Stufe auf 75,3 %. Auf Odysseys stieg der Anteil vollständig gelöster Aufgaben von 37,8 % auf 46,0 %.[2][5] Laut Ai2 schneidet MolmoWeb2-27B in diesen Benchmarks besser ab als frühere Webagenten mit offen dokumentiertem Trainingsverfahren und ist mit GLM-5.3-Flash, Gemini 2.5 Computer Use und GPT-5.4 konkurrenzfähig. Als Vergleichswert nennt Ai2 zudem die für Claude Opus 4.6 berichteten 44,5 % auf Odysseys. Eine unabhängige Reproduktion durch Dritte auf weiteren realen Websites liegt außerhalb des Umfangs der Veröffentlichungsunterlagen.[1][2]

## Sicherheitstraining und Softwareanforderungen von MolmoWeb 2

Bei der überwachten Feinabstimmung lernt MolmoWeb 2 anhand von Beispielen, schädliche Anfragen abzulehnen, etwa zur Unterstützung von Betrug oder zur Verbreitung von Falschinformationen.[1][2] Laut technischem Bericht erhöhte die Aufnahme solcher Beispiele die Ablehnungsquote von MolmoWeb2-27B auf WebTailBench-Refusals von 61,9 % auf 95,5 % und seinen Sicherheitswert auf SafeArena von 38,3 auf 55,8.[2]

Zur lokalen Ausführung des Codes aus `allenai/molmoweb` sind Python 3.10 bis 3.12 (`>=3.10,<3.13`), `uv` und Playwright Chromium zur Browsersteuerung erforderlich.[5] Laut Ai2 wird vLLM verwendet, um das Modell auf einem Rechner mit GPU bereitzustellen. Die Repository-Dokumentation nennt vLLM 0.19.1 und `transformers` 5.18.0 als getestete Versionen.[5]

## Häufig gestellte Fragen

### Was ist MolmoWeb 2?

MolmoWeb 2 ist eine Familie visueller Webagenten mit offen dokumentiertem Trainingsverfahren. Das Allen Institute for AI (Ai2) veröffentlichte sie am 2. Dezember 2026 in Varianten mit 4, 9 und 27 Milliarden Parametern. Die Agenten automatisieren mehrstufige Aufgaben im Browser, indem sie Screenshots auswerten und strukturierte Aufrufe zur Browsersteuerung ausgeben. [1][3]

### Wie interagiert MolmoWeb 2 mit Webseiten?

In jedem Schritt erhält MolmoWeb 2 das natürlichsprachig formulierte Ziel, die letzten 30 Schritte als Text und den aktuellen Browser-Screenshot. Es gibt einen Gedankenschritt und einen computer_use-Werkzeugaufruf für Aktionen wie Klicken, Tippen, Scrollen oder Aufrufen einer URL aus. Die Bildschirmkoordinaten sind auf Werte von 0 bis 1000 normiert. [3][5]

### Welche Rolle spielte verstärkendes Lernen bei MolmoWeb 2?

Laut dem technischen Bericht von Ai2 lief das Training pro Schritt etwa dreimal so schnell, wenn das asynchrone verstärkende Lernen auf realen Websites mit einer Belohnungsbewertung durch einen einzigen LLM-Aufruf kombiniert wurde. Die Erfolgsquote von MolmoWeb2-27B stieg auf Online-Mind2Web von 64,8 % auf 75,3 %. Auf Odysseys stieg der Anteil vollständig gelöster Aufgaben von 37,8 % auf 46,0 %. [2]

### Sind die Modellgewichte und Trainingsdatensätze von MolmoWeb 2 offen verfügbar?

Ja. Ai2 veröffentlichte die Modellgewichte für 4B, 9B und 27B, Zwischenstände der überwachten Feinabstimmung, die Trainingsdatensätze (MolmoWebMix2, Grounding und VQA), den Trainingscode und die Evaluierungsumgebung unter der Apache-2.0-Lizenz auf Hugging Face und GitHub. [1][3][4][5]

## Zitierfähige Sätze

- Ai2 veröffentlichte MolmoWeb 2 am 2. Dezember 2026 unter der Apache-2.0-Lizenz in Varianten mit 4, 9 und 27 Milliarden Parametern. [1][3]
- MolmoWeb2-4B basiert auf Qwen3.5-4B, MolmoWeb2-9B auf Qwen3.5-9B und MolmoWeb2-27B auf Qwen3.6-27B. [5]
- Laut Ai2 erreicht MolmoWeb2-27B (RL) 94,2 % auf WebVoyager, 75,3 % auf Online-Mind2Web und 68,4 % auf DeepShop. Auf Odysseys löst das Modell 46,0 % der Aufgaben vollständig. [2][5]
- Durch asynchrones verstärkendes Lernen auf realen Websites stieg die Erfolgsquote von MolmoWeb2-27B auf Online-Mind2Web von 64,8 % auf 75,3 %. Auf Odysseys stieg der Anteil vollständig gelöster Aufgaben von 37,8 % auf 46,0 %. [2]
- Durch Beispiele zur Ablehnung schädlicher Anfragen bei der überwachten Feinabstimmung stieg die Ablehnungsquote von MolmoWeb2-27B auf WebTailBench-Refusals von 61,9 % auf 95,5 % und der Sicherheitswert auf SafeArena von 38,3 auf 55,8. [2]

## Zeitleiste

- 2026-03-24: Ai2 veröffentlicht mit MolmoWeb die erste Generation seines offenen visuellen Webagenten. [6]
- 2026-04-10: Ai2 veröffentlicht den vollständigen Quellcode von MolmoWeb 1, das Annotationswerkzeug und die Evaluierungsumgebung. [6]
- 2026-12-02: Ai2 kündigt MolmoWeb 2 in den Größen 4B, 9B und 27B zusammen mit dem technischen Bericht, den Datensätzen und dem Code an. [1][2][4]
- 2026-12-05: Ai2 aktualisiert die Modellkarte von MolmoWeb2-4B auf Hugging Face und ergänzt vollständige Angaben zu Training und Evaluation. [3]

## Quellen

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). veröffentlicht 2026-12-02. https://allenai.org/blog/molmoweb2 (geprüft 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. veröffentlicht 2026-12. https://allenai.org/papers/molmoweb2 (geprüft 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). veröffentlicht 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (geprüft 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). veröffentlicht 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (geprüft 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (geprüft 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). veröffentlicht 2026-03-24. https://allenai.org/blog/MolmoWeb (geprüft 2026-12-07; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "MolmoWeb 2." Version ef3dc0dd, 2026-12-07. https://mimirwiki.com/de/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/de/wiki/molmoweb-2](https://mimirwiki.com/de/wiki/molmoweb-2)
