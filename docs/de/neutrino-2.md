---
title: "Neutrino-2"
subtitle: "Komprimiertes Derivat von Inkling-2-Mini, veröffentlicht von Fermion Research im Dezember 2026"
canonical_url: https://mimirwiki.com/de/wiki/neutrino-2
language: de
page_class: entity
revision_sha256: 37ad53f66f108d37f494e36d56da53194f6162640450115ffa3fa1ae81d3a580
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/neutrino-2.md
  txt: https://mimirwiki.com/de/wiki/neutrino-2.txt
  json: https://mimirwiki.com/de/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/de/wiki/neutrino-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/neutrino-2
  ko: https://mimirwiki.com/ko/wiki/neutrino-2
  ja: https://mimirwiki.com/ja/wiki/neutrino-2
  zh: https://mimirwiki.com/zh/wiki/neutrino-2
  es: https://mimirwiki.com/es/wiki/neutrino-2
  fr: https://mimirwiki.com/fr/wiki/neutrino-2
  pt: https://mimirwiki.com/pt/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  it: https://mimirwiki.com/it/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/de/wiki/neutrino-2](https://mimirwiki.com/de/wiki/neutrino-2)

# Neutrino-2

> Neutrino-2 wurde nicht von Grund auf neu trainiert, sondern ist eine komprimierte Version des Looped-Reasoning-Modells Inkling-2-Mini (26,4 Mrd. Parameter) von Thinking Machines Lab und wurde am 23.12.2026 von Fermion Research veröffentlicht. Die Modellgewichte belegen 4,80 GB (NVIDIA) bzw. 4,84 GB (Apple Silicon); die kostenlose kommerzielle Nutzung ohne separate Lizenz ist auf registrierte Organisationen mit weniger als 1 Million US-Dollar Umsatz und Gesamtfinanzierung beschränkt.

Neutrino-2 ist ein komprimiertes, quantisiertes Derivat von Inkling-2-Mini von Thinking Machines Lab (einem Looped-Reasoning-Modell mit 26,4 Milliarden Parametern) und kein von Grund auf neu trainiertes Modell. Es wurde am 23.12.2026 von Fermion Research veröffentlicht; seine Gewichtsdateien umfassen 4,80 GB für NVIDIA-GPUs und 4,84 GB für Apple Silicon und sind darauf ausgelegt, in den lokalen Arbeitsspeicher von Laptops zu passen, während mit Fermion-KV ein Kontext von 131K Token in 6,3 GB RAM ausgeführt wird. Alle für Neutrino-2 veröffentlichten Geschwindigkeits-, Speicher- und Benchmark-Werte beruhen auf Eigenmessungen des Entwicklers; eine unabhängige Überprüfung wurde bisher nicht bestätigt. Im Gegensatz zu seinem unter Apache-2.0 lizenzierten Basismodell unterliegt Neutrino-2 der Fermion Community License 1.1, welche die kostenlose kommerzielle Nutzung auf registrierte Organisationen beschränkt, die sowohl beim letzten Jahresumsatz als auch bei der kumulierten Finanzierung unter 1 Million US-Dollar liegen.

**Auch bekannt als:** FermionResearch/Neutrino-2

## Wichtige Fakten

- **Ursprung / Basismodell:** Komprimiertes Derivat von Inkling-2-Mini (26,4 Mrd., Apache-2.0) [1]
- **Veröffentlichungsdatum:** 23.12.2026 (Fermion Research) [4]
- **Größe der Gewichtsdateien:** 4,80 GB (NVIDIA) / 4,84 GB (Apple Silicon) [1]
- **Laufzeit-RAM bei 131K Kontext:** 6,3 GB (mit Fermion-KV, Entwicklerangabe) [1]
- **Lizenz:** Fermion Community License 1.1 (kostenlos kommerziell < 1 Mio. $ Umsatz & < 1 Mio. $ Finanzierung, registriert) [2]

## Grunddaten

- **Modellname:** Neutrino-2 [1]
- **Herausgeber:** Fermion Research [1]
- **Basismodell:** thinkingmachines/Inkling-2-Mini (20.11.2026, Apache-2.0) [7]
- **Architektur:** Looped-Reasoning-Modell mit 26,4 Mrd. Parametern (komprimiertes Derivat) [4]
- **Veröffentlichungsdatum:** 23.12.2026 [4]
- **Größen der Gewichtsdateien:** 4,80 GB (NVIDIA, 4.795.427.584 B) / 4,84 GB (Apple, 4.841.920.896 B) [1]
- **Laufzeit-RAM (131K Kontext):** 6,3 GB auf 16-GB-MacBook-Air (mit Fermion-KV; Eigenmessung) [1]
- **Geschwindigkeit (mit / ohne 131-MB-Draft-Head):** 102,1 tok/s / 44,4 tok/s (M5 MacBook Air; Eigenmessung) [1]
- **Durchschnitt über 9 Benchmarks:** 86,97 % vs. 88,01 % Basismodell (Eigenmessung) [1]
- **Lizenz:** Fermion Community License 1.1 (nicht Apache-2.0) [2]
- **Anwendbares Recht:** Bundesstaat Delaware, USA [2]

## Ursprung, Basismodell und Dateigröße

Neutrino-2 wurde nicht von Grund auf neu trainiert. Es handelt sich um ein quantisiertes, komprimiertes Derivat von **Inkling-2-Mini** von Thinking Machines Lab, einem Looped-Reasoning-Modell mit 26,4 Milliarden Parametern, das am 20.11.2026 unter der Apache-2.0-Lizenz angekündigt wurde [6][7]. Fermion Research veröffentlichte Neutrino-2 am 23.12.2026 zusammen mit seiner Laufzeitumgebung `fermion-research` und dem Werkzeug `Fermion-KV` zur KV-Cache-Komprimierung [1][4][5].

Die Größen der Gewichtsdateien unterscheiden sich je nach Zielhardware und sind vom Speicherverbrauch zur Laufzeit abzugrenzen [1]:

- **Gewichtsdatei für NVIDIA-GPUs**: 4.795.427.584 Bytes (**4,80 GB**) [1].
- **Gewichtsdatei für Apple Silicon**: 4.841.920.896 Bytes (**4,84 GB**) [1].
- **Kompressionsraten (Entwicklerangabe)**: 10,87-mal kleiner als die 52,14 GB großen 16-Bit-Gewichte und 4,07-mal kleiner als die offizielle 19,53 GB große Veröffentlichung von Inkling-2-Mini [1].
- **Laufzeit-RAM bei 131K Kontext**: **6,3 GB** auf einem Apple M5 MacBook Air mit 16 GB bei Verwendung von `Fermion-KV` (dieser Speicherbedarf zur Laufzeit ist nicht mit den 4,80 GB bzw. 4,84 GB großen Gewichtsdateien gleichzusetzen) [1].
- **Optionaler Draft-Head für spekulatives Dekodieren (Speculative Decoding)**: Separat verteilt als **131 MB** großes Zusatz-Repository (`FermionResearch/Neutrino-2-Draft`) [1].

## Vom Entwickler gemeldete Geschwindigkeitsmessungen

Alle für Neutrino-2 gemeldeten Dekodiergeschwindigkeiten sind von Fermion Research veröffentlichte Eigenmessungen; eine unabhängige Reproduktion durch Dritte wurde bisher nicht bestätigt [1][3]. Die Geschwindigkeiten hängen stark davon ab, ob der optionale 131 MB große Draft-Head für spekulatives Dekodieren eingebunden ist [1]:

| Hardware / Konfiguration | Entwicklerangabe zur Geschwindigkeit | Hinweise |
| --- | --- | --- |
| Lüfterloses 16 GB Apple M5 MacBook Air **mit** 131-MB-Draft-Head | 102,1 tok/s dauerhaft | Spitzenwerte in Einzelschritten bis zu 150 tok/s; 98,9 tok/s bei 32K mit Fermion-KV [1][3] |
| Lüfterloses 16 GB Apple M5 MacBook Air **ohne** Draft-Head | 44,4 tok/s | Alleinige Geschwindigkeit des Modells [1][3] |
| Einzelne NVIDIA H100 (Batch-Größe 288) | 2.073 tok/s | Serverseitige Entwicklermessung [1][3] |

## Vom Entwickler gemeldete Benchmark-Genauigkeit

Fermion Research verglich Neutrino-2 (4,80 GB) mit der offiziellen 19,53 GB großen Version von Inkling-2-Mini über neun Benchmarks hinweg (insgesamt 11.689 Prompts, Prompt-striktes IFEval, Sandbox zur Codeausführung) [1]. Über alle neun Benchmarks hinweg gibt Fermion Research einen Durchschnitt von **86,97 %** gegenüber **88,01 %** für Inkling-2-Mini an (98,8 % erhalten) und vermerkt dabei, dass der deutlichste Rückgang beim naturwissenschaftlichen Reasoning-Benchmark auf Graduiertenniveau **GPQA-Diamond** auftrat (**78,79 %** vs. **85,61 %**) [1][3]. Eine unabhängige Überprüfung dieser Werte wurde bisher nicht bestätigt.

| Benchmark (Aufgaben) | Neutrino-2 (4,80 GB) | Inkling-2-Mini (19,53 GB) | Erhalten (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98,40 % | 98,40 % | 100,0 % [1] |
| GSM8K (1.319) | 96,36 % | 96,44 % | 99,9 % [1] |
| HumanEval+ (164) | 93,29 % | 92,68 % | 100,7 % [1] |
| MGSM (11 Sprachen, 2.750) | 89,78 % | 89,38 % | 100,4 % [1] |
| IFEval (prompt-strict, 541) | 89,65 % | 92,98 % | 96,4 % [1] |
| MMLU-Pro (2.000) | 82,20 % | 84,05 % | 97,8 % [1] |
| **GPQA-Diamond (396)** | **78,79 %** | **85,61 %** | **92,0 %** [1] |
| BFCL (single-turn, 3.641) | 78,06 % | 76,13 % | 102,5 % [1] |
| MBPP+ (378) | 76,19 % | 76,46 % | 99,6 % [1] |
| **Durchschnitt** | **86,97 %** | **88,01 %** | **98,8 %** [1] |

## Bedingungen der Fermion Community License 1.1

Obwohl das zugrunde liegende Basismodell Inkling-2-Mini unter der Apache-2.0-Lizenz steht [6], wird Neutrino-2 selbst unter der **Fermion Community License 1.1** statt unter einer uneingeschränkten Lizenz vertrieben [2]. Zu den wesentlichen Bedingungen in der `LICENSE.md` des Repositorys gehören [2]:

- **Schwellenwert für kostenlose kommerzielle Nutzung**: Nur zulässig für Organisationen, die **sowohl** weniger als **1.000.000 US$** gesamten Bruttoumsatz im letzten Geschäftsjahr **als auch** weniger als **1.000.000 US$** an kumuliert aufgenommenem Kapital aufweisen (einschließlich Eigenkapital, Wandeldarlehen, SAFEs und ähnlicher Finanzinstrumente) [2].
- **Registrierungspflicht**: Berechtigte Organisationen müssen sich vor einer kommerziellen Nutzung unter `fermionresearch.com/phonon/register` registrieren [2].
- **Evaluierungszeitraum**: Jede Organisation darf Neutrino-2 bis zu **30 Tage** lang testen [2]. Organisationen, welche die Umsatz- oder Finanzierungsschwelle überschreiten, benötigen eine separate kommerzielle Lizenz [2].
- **Anwendbares Recht**: Bundesstaat Delaware, USA (unter Ausschluss des Kollisionsrechts) [2].

## Branchenhintergrund und unbestätigte Angaben

Neutrino-2 erschien im Rahmen breiterer Forschungsbemühungen, leistungsfähige Reasoning-Modelle auf Endverbraucher-Laptops auszuführen. In einer Datenanalyse vom `2026-12-22` berichtete **Epoch AI**, dass seit Januar 2024 die stärksten Modelle mit offenen Gewichten (Open-Weight-Modelle), die kompakt genug für ein MacBook mit 48 GB sind, rund 11 Monate hinter Frontier-Modellen zurückliegen [8]. Diese Analyse von Epoch AI dient ausschließlich als **Branchenhintergrund** und bewertet oder überprüft Neutrino-2 nicht [8].

Mehrere Punkte sind weiterhin unbestätigt: die physische Hauptsitzadresse von Fermion Research (in der Lizenz wird lediglich die Klausel zum anwendbaren Recht von Delaware genannt) [2]; unabhängige Benchmark- und Geschwindigkeitsreproduktionen durch Dritte für Neutrino-2; sowie Evaluierungsergebnisse für die koreanische Sprache (Koreanisch fehlt in der veröffentlichten MGSM-Anmerkung und in den Modellmetadaten) [1].

## Häufig gestellte Fragen

### Wurde Neutrino-2 von Grund auf neu trainiert?

Nein. Es ist ein komprimiertes, quantisiertes Derivat von Inkling-2-Mini von Thinking Machines Lab (einem Looped-Reasoning-Modell mit 26,4 Mrd. Parametern, das ursprünglich am 20.11.2026 unter Apache-2.0 veröffentlicht wurde). [1][7]

### Warum werden sowohl 102,1 tok/s als auch 44,4 tok/s als Geschwindigkeit angegeben?

Beide Werte stammen aus Eigenmessungen des Entwicklers auf einem lüfterlosen 16 GB Apple M5 MacBook Air. Die dauerhaften 102,1 tok/s (bis zu 150 in der Spitze) beinhalten den separaten 131 MB großen Draft-Head für spekulatives Dekodieren; 44,4 tok/s ist die Geschwindigkeit ohne diesen Draft-Head. [1][3]

### Sind 6,3 GB die Downloadgröße des Modells?

Nein. Die Gewichtsdateien sind 4,80 GB (NVIDIA) und 4,84 GB (Apple Silicon) groß. 6,3 GB ist der vom Entwickler angegebene Arbeitsspeicherbedarf (RAM) zur Laufzeit, um auf einem 16-GB-MacBook-Air mithilfe von Fermion-KV einen Kontext von 131K Token auszuführen. [1]

### Wie schneidet Neutrino-2 in Benchmarks im Vergleich zu Inkling-2-Mini ab?

In dem von Fermion Research selbst gemeldeten Vergleich über 9 Benchmarks erreichte Neutrino-2 im Durchschnitt 86,97 % gegenüber 88,01 % für Inkling-2-Mini. Den größten Rückgang verzeichnete es bei GPQA-Diamond (78,79 % vs. 85,61 %, 92,0 % erhalten). Eine unabhängige Überprüfung wurde bisher nicht bestätigt. [1][3]

### Wer darf Neutrino-2 kostenlos kommerziell nutzen?

Gemäß der Fermion Community License 1.1 dürfen nur Organisationen, die sowohl beim letzten jährlichen Bruttoumsatz unter 1.000.000 US-Dollar als auch bei der kumuliert aufgenommenen Finanzierung unter 1.000.000 US-Dollar liegen, das Modell kostenlos kommerziell nutzen, wobei sie sich zuvor registrieren müssen. Alle Organisationen dürfen es bis zu 30 Tage lang evaluieren. [2]

## Zitierfähige Sätze

- Das am 23.12.2026 von Fermion Research veröffentlichte Neutrino-2 ist ein komprimiertes Derivat von Inkling-2-Mini (26,4 Mrd. Parameter) von Thinking Machines Lab und kein von Grund auf neu trainiertes Modell. [1][4][7]
- Die Gewichtsdateien von Neutrino-2 umfassen 4,80 GB (NVIDIA) und 4,84 GB (Apple Silicon), während die Ausführung mit einem 131K-Kontext unter Verwendung von Fermion-KV Berichten zufolge 6,3 GB RAM benötigt. [1]
- Auf einem lüfterlosen 16 GB M5 MacBook Air gibt Fermion Research dauerhaft 102,1 tok/s mit dem 131 MB großen Draft-Head für spekulatives Dekodieren und 44,4 tok/s ohne diesen an. [1][3]
- In Eigenmessungen des Entwicklers über neun Benchmarks erreicht Neutrino-2 durchschnittlich 86,97 % gegenüber 88,01 % bei Inkling-2-Mini, wobei GPQA-Diamond von 85,61 % auf 78,79 % fällt. [1][3]
- Unter der Fermion Community License 1.1 erfordert die kostenlose kommerzielle Nutzung sowohl weniger als 1.000.000 US$ jüngsten Jahresbruttoumsatz als auch weniger als 1.000.000 US$ kumuliert aufgenommenes Kapital sowie eine Registrierung; alle Organisationen erhalten ein 30-tägiges Evaluierungsfenster. [2]
- Die Analyse von Epoch AI vom 22.12.2026, der zufolge offene Modelle in Laptop-Größe etwa 11 Monate hinter Frontier-Modellen zurückliegen, liefert Branchenhintergrund und testet Neutrino-2 nicht. [8]

## Zeitleiste

- 2026-11-20: Thinking Machines Lab stellt Inkling-2-Mini vor, das Looped-Reasoning-Basismodell mit 26,4 Mrd. Parametern unter Apache-2.0. [6][7]
- 2026-12-22: Epoch AI veröffentlicht Hintergrundforschung, nach der Open-Weight-Modelle in Laptop-Größe rund 11 Monate hinter Frontier-Modellen zurückliegen. [8]
- 2026-12-23: Fermion Research veröffentlicht Neutrino-2 (4,80 GB NVIDIA / 4,84 GB Apple Silicon) unter der Fermion Community License 1.1. [1][2][4]

## Quellen

1. FermionResearch/Neutrino-2 (Model Card). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (geprüft 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (geprüft 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (geprüft 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. veröffentlicht 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (geprüft 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (geprüft 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (Base Model Card). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (geprüft 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. veröffentlicht 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (geprüft 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. veröffentlicht 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (geprüft 2026-12-25; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Neutrino-2." Version 37ad53f6, 2026-12-25. https://mimirwiki.com/de/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/de/wiki/neutrino-2](https://mimirwiki.com/de/wiki/neutrino-2)
