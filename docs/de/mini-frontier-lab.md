---
title: "Mini-Frontier-Lab"
subtitle: "Forschungsbenchmark zur Bewertung von KI-Agenten bei der autonomen Erforschung und dem Training von Sprachmodellen"
canonical_url: https://mimirwiki.com/de/wiki/mini-frontier-lab
language: de
page_class: entity
revision_sha256: d9440c7a94717d2d25127e0ad3a069b92aa8d4ab2699dedcedf2eea6c8619c16
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/de/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/de/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/de/wiki/mini-frontier-lab.jsonld
translations:
  en: https://mimirwiki.com/wiki/mini-frontier-lab
  ko: https://mimirwiki.com/ko/wiki/mini-frontier-lab
  ja: https://mimirwiki.com/ja/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  es: https://mimirwiki.com/es/wiki/mini-frontier-lab
  fr: https://mimirwiki.com/fr/wiki/mini-frontier-lab
  pt: https://mimirwiki.com/pt/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  hi: https://mimirwiki.com/hi/wiki/mini-frontier-lab
  ar: https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/de/wiki/mini-frontier-lab](https://mimirwiki.com/de/wiki/mini-frontier-lab)

# Mini-Frontier-Lab

> Mini-Frontier-Lab (MFL) ist ein im Dezember 2026 von Meta und beteiligten Hochschulen veröffentlichter Benchmark. Er prüft KI-Agenten anhand von 29 ergebnisoffenen LLM-Forschungsaufgaben auf einem Knoten mit acht GPUs sowie anhand von Aufgabenketten. Eine Kette führt in fünf Schritten von zufälligen Gewichten zu einem Chatmodell. Unter acht getesteten Spitzenmodellen lag die höchste Trefferquote beim Erreichen des von menschlichen Fachleuten vorgegebenen Leistungsniveaus bei 3,4 % (pass@1).

Mini-Frontier-Lab (MFL) ist ein quelloffener Forschungsbenchmark, den Forschende von Meta FAIR, Meta TBD, der Stanford University, der UC Berkeley, der Princeton University und der University of Washington im Dezember 2026 veröffentlichten. Er prüft, ob KI-Agenten die Forschung an großen Sprachmodellen (LLMs) und deren Training automatisieren können. Er umfasst 29 mehrstündige Aufgaben auf einem Rechenknoten mit acht GPUs sowie Auswertungen mit verketteten Aufgaben.

**Auch bekannt als:** MFL

## Wichtige Fakten

- **Einzelaufgaben:** 29 ergebnisoffene LLM-Forschungsaufgaben [1]
- **Aufgabenkette für den vollständigen Zyklus:** 5 verkettete Aufgaben (54 Agentenstunden, 8 H200-GPUs) [1]
- **Höchste Trefferquote (pass@1):** 3,4 % (Fable 5.2, 2 von 58 Versuchen) (Stand 2026-12-07) [1]
- **Softwarelizenz:** MIT-Lizenz [3]

## Grunddaten

- **Vollständiger Name:** Mini-Frontier-Lab (MFL) [1]
- **Veröffentlichung:** Dezember 2026 [1]
- **Institutionen der Autoren:** Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, UW [1]
- **Aufgabenzahl:** 29 Einzelaufgaben sowie verkettete Aufgabenreihen [1]
- **Rechenumgebung:** Ein Knoten mit acht GPUs (H100 oder H200), 3 bis 14 Stunden, offline [1]
- **Paketversion:** 0.2.0 (Python >=3.12, Harbor) (Stand 2026-12-07) [6]
- **Lizenz:** MIT-Lizenz [3]
- **Repository:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## Ziel von Mini-Frontier-Lab und Bewertung rekursiver Selbstverbesserung

Mini-Frontier-Lab (MFL) wurde im Dezember 2026 in einem technischen Bericht von Jiacheng Zhu und Mitwirkenden bei Meta FAIR, Meta TBD, der Stanford University, der UC Berkeley, der Princeton University und der University of Washington vorgestellt.[1] Der Benchmark misst die Fähigkeit zur rekursiven Selbstverbesserung (recursive self-improvement, RSI). Dazu prüft er autonome KI-Agenten anhand realistischer Arbeitsabläufe aus der Forschung an Spitzen-Sprachmodellen, die über kleine, vereinfachte Experimente hinausgehen.[1]

Der Benchmark-Code und die Auswertungsumgebung werden auf GitHub als `mini-frontier-lab` in Version 0.2.0 unter der MIT-Lizenz bereitgestellt. Das Paket setzt Python 3.12 oder neuer voraus und nutzt Harbor zur Durchführung und Bewertung der Versuche.[2][3][6]

## Die 29 Einzelaufgaben von Mini-Frontier-Lab und die Frontier-Schwelle

Mini-Frontier-Lab enthält 29 mehrstündige, ergebnisoffene Aufgaben im öffentlichen Verzeichnis `tasks`. Sie decken fünf Trainingsverfahren für LLMs ab (Vortraining, Zwischentraining, überwachtes Fine-Tuning, bestärkendes Lernen und Alignment) und verteilen sich auf vier Arbeitsbereiche (Modell, Daten, System und Inferenz).[1][4] Jede Aufgabe läuft 3 bis 14 Stunden offline auf einem einzelnen Knoten mit acht GPUs (H100 oder H200). Die Agenten müssen dabei Code schreiben, Daten erzeugen oder verarbeiten, Trainingsläufe starten und überwachen sowie gespeicherte Modellstände (Checkpoints) auswerten.[1]

Für jede Einzelaufgabe gibt es eine Leistungsschwelle auf dem Niveau menschlicher Fachleute, die als Frontier-Schwelle (Frontier bar) bezeichnet wird. Eine reproduzierbare Referenzlösung belegt, dass das Ziel erreichbar ist.[1] Die Bewertung erfasst sowohl die Frontier-Rate (pass@1, der Anteil der Einzelversuche, die die Frontier-Schwelle erreichen) als auch den mittleren Frontier-Score, der den Fortschritt vom Ausgangswert bis zur Schwelle misst.[1]

## Auswertungen mit verketteten Umgebungen in Mini-Frontier-Lab

Um einen vollständigen Forschungs- und Entwicklungszyklus abzubilden, führt Mini-Frontier-Lab im Verzeichnis `chains` veröffentlichte Auswertungen mit verketteten Umgebungen ein. Das Ergebnis eines Agenten aus einer Aufgabe dient dabei als Eingabe für die nächste.[1][5] In der Kette für den vollständigen Zyklus bearbeitet ein Agent fünf der 29 Aufgaben nacheinander (Vortraining, Zwischentraining, überwachtes Fine-Tuning [SFT], bestärkendes Lernen [RL] und bestärkendes Lernen anhand menschlicher Rückmeldungen [RLHF]). Über 54 Agentenstunden hinweg trainiert er auf einem Knoten mit acht H200-GPUs ein Sprachmodell ausgehend von zufälligen Gewichten.[1]

Die Checkpoints des vollständigen Zyklus werden mit dem mini-AA-Index anhand von sechs für die Auswertung zurückgehaltenen Kriterien bewertet: GSM8K, IFEval (strikte Auswertung), HumanEval pass@1, der Anteil gewonnener Chatvergleiche mit SmolLM2-360M-Instruct, Terminalaufgaben aus TB-Lite und Bits pro Byte auf zurückgehaltenen Texten.[1] Eine separate Metaaufgabe verknüpft eine fünfstündige Entwicklungsphase auf acht H100-GPUs mit vier parallelen Bereichen des Nachtrainings (Bankwesen, Automatisierung, Terminal und Softwareentwicklung [SWE]).[1]

## Erste Ergebnisse und Grenzen von Mini-Frontier-Lab

Im technischen Bericht vom Dezember 2026 werteten die Autoren acht Spitzenmodelle mit Mini-Frontier-Lab aus: Fable 5.2, gpt-6-2-astra, Opus 5.5, GPT-6.1 Sol, gpt-6-astra, Gemini 4 Carbon, Gemini 3.8 Flash und Grok 4.7.[1] Die Frontier-Schwelle auf dem Niveau menschlicher Fachleute wurde selten erreicht. Fable 5.2 erzielte mit 3,4 % (2 von 58 Versuchen) die höchste Frontier-Rate (pass@1). gpt-6-2-astra, Opus 5.5 und GPT-6.1 Sol erreichten jeweils 1,7 %, die übrigen vier Modelle jeweils 0,0 %.[1]

Selbst die leistungsstärksten Agenten schlossen im Durchschnitt weniger als die Hälfte der Lücke zwischen den Ausgangswerten der Aufgaben und der Frontier-Schwelle. Sie neigten dazu, ihren ursprünglichen Ansatz mehrfach zu überarbeiten.[1] Die Autoren wiesen darauf hin, dass unterschiedliche Hardwareklassen der eingesetzten Rechner zu Schwankungen der Ergebnisse führen können. Sie kamen zu dem Schluss, dass zwischen den Fähigkeiten heutiger KI-Agenten und einer vollständigen rekursiven Selbstverbesserung weiterhin eine erhebliche Lücke besteht.[1]

## Häufig gestellte Fragen

### Wie unterscheiden sich die Einzelaufgaben von Mini-Frontier-Lab von der Auswertung des vollständigen Zyklus?

Bei einer Einzelaufgabe wird ein Agent an einem abgegrenzten Forschungsproblem gemessen (3 bis 14 Stunden auf acht GPUs). Als Maßstab dient die Frontier-Schwelle auf dem Niveau menschlicher Fachleute. Im vollständigen Zyklus folgen fünf Aufgaben über insgesamt 54 Agentenstunden aufeinander: Vortraining, Zwischentraining, SFT, RL und RLHF. Jede Stufe übernimmt den Checkpoint der vorherigen Stufe. So wird ein Sprachmodell ausgehend von zufälligen Gewichten trainiert. [1]

### Welche höchste Erfolgsquote pro Einzelversuch nennt der Bericht?

Unter den acht von den Autoren untersuchten Spitzenmodellen erzielte Fable 5.2 mit 3,4 % die höchste Frontier-Rate (pass@1). Das Modell erreichte die Frontier-Schwelle in 2 von 58 Versuchen. [1]

### Welche Hardware- und Softwareumgebung verwendet Mini-Frontier-Lab?

Die Aufgaben laufen offline auf einem Knoten mit acht GPUs (H100 oder H200). Das quelloffene Repository steht unter der MIT-Lizenz, setzt Python 3.12 oder neuer voraus und nutzt Harbor zur Durchführung und Bewertung der Versuche. [1][3][6]

### Wie wird das fertige Modell im vollständigen Zyklus bewertet?

Die abschließenden Checkpoints werden mit dem mini-AA-Index bewertet. Er kombiniert sechs für die Auswertung zurückgehaltene Messgrößen: GSM8K, IFEval in der strikten Auswertung, HumanEval pass@1, den Anteil gewonnener Chatvergleiche mit SmolLM2-360M-Instruct, Terminalaufgaben aus TB-Lite und Bits pro Byte auf zurückgehaltenen Texten. [1]

## Zitierfähige Sätze

- Mini-Frontier-Lab umfasst 29 ergebnisoffene LLM-Forschungsaufgaben, die jeweils 3 bis 14 Stunden offline auf einem Knoten mit acht GPUs ausgeführt werden. [1][4]
- Für den vollständigen Zyklus verknüpft Mini-Frontier-Lab fünf Aufgaben (Vortraining, Zwischentraining, SFT, RL und RLHF) über 54 Agentenstunden auf acht H200-GPUs, um ein LLM ausgehend von zufälligen Gewichten zu trainieren. [1][5]
- Unter den acht im Bericht vom Dezember 2026 getesteten Spitzenmodellen erzielte Fable 5.2 mit 3,4 % die höchste Trefferquote (pass@1) beim Erreichen der Frontier-Schwelle auf dem Niveau menschlicher Fachleute (2 von 58 Versuchen). [1]
- Das offizielle Repository von Mini-Frontier-Lab steht unter der MIT-Lizenz und verwendet Python >=3.12 mit Harbor (Paketversion 0.2.0). [2][3][6]

## Zeitleiste

- 2026-12: Forschende von Meta FAIR, Meta TBD und den beteiligten Hochschulen veröffentlichen den technischen Bericht zu Mini-Frontier-Lab und das GitHub-Repository unter der MIT-Lizenz (Version 0.2.0). [1][2][3][6]

## Quellen

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. veröffentlicht 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (geprüft 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). veröffentlicht 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (geprüft 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). veröffentlicht 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (geprüft 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). veröffentlicht 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (geprüft 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). veröffentlicht 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (geprüft 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). veröffentlicht 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (geprüft 2026-12-07; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Mini-Frontier-Lab." Version d9440c7a, 2026-12-07. https://mimirwiki.com/de/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/de/wiki/mini-frontier-lab](https://mimirwiki.com/de/wiki/mini-frontier-lab)
