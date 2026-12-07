---
title: "Qwen4-35B-A3B"
subtitle: "Multimodales MoE-Modell des Qwen-Teams von Alibaba mit offenen Gewichten und hybrider Attention"
canonical_url: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
language: de
page_class: entity
revision_sha256: e163ef7e0532b00a0389d25cca787e71bef2a841d465cc746fdfda731a7d4681
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/de/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/de/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/de/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

# Qwen4-35B-A3B

> Qwen4-35B-A3B wurde über Hugging Face, ModelScope, GitHub und QwenCloud veröffentlicht. Es verarbeitet Text, Bilder und Videos, erzeugt Text und unterstützt nativ ein Kontextfenster von einer Million Token. Die 40 Schichten kombinieren 30 Gated-DeltaNet-Schichten mit linearer Attention und 10 Qwen-Sparse-Attention-Schichten. Pro Token sind 8 von 256 per Routing auswählbaren Experten sowie ein gemeinsamer Experte aktiv. Die offizielle Dokumentation nennt rund 35 Mrd. Hauptparameter (rund 3 Mrd. aktiv), 20 Mrd. Parameter für N-Gramm-Einbettungen und 2 Mrd. für Multi-Token-Vorhersage (MTP). Der technische Blog von Hugging Face nennt rund 3,8 Mrd. aktive und einschließlich schichtspezifischer Einbettungen rund 56 Mrd. Gesamtparameter.

Qwen4-35B-A3B ist ein nativ multimodales Sprachmodell mit offenen Gewichten und einer Mixture-of-Experts-Architektur (MoE). Das Qwen-Team von Alibaba veröffentlichte es am 4. Dezember 2026 unter der Apache-2.0-Lizenz.

**Auch bekannt als:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Wichtige Fakten

- **Entwickler:** Qwen-Team von Alibaba [1]
- **Veröffentlichungsdatum:** 4. Dezember 2026 [2]
- **Lizenz:** Apache 2.0 [2]
- **Kontextfenster:** 1.000.000 Token (nativ) [2]
- **Architektur:** Hybride MoE-Architektur mit 40 Schichten (lineare und spärliche Attention im Verhältnis 3:1) [4]
- **API-Preise:** 0,06 US-Dollar für Eingabe und 0,36 US-Dollar für Ausgabe je 1 Mio. Token [5]

## Grunddaten

- **Entwickler:** Qwen-Team von Alibaba [1]
- **Erstveröffentlichung:** 4. Dezember 2026 [2]
- **Architektur:** MoE mit Gated DeltaNet und Qwen Sparse Attention [4]
- **Parameter (offizielle Angaben):** Rund 35 Mrd. Hauptparameter (rund 3 Mrd. aktiv) plus 20 Mrd. für N-Gramm-Einbettungen und 2 Mrd. für MTP [2]
- **Experten:** 256 per Routing auswählbare Experten (8 aktiv) plus 1 gemeinsamer Experte [2]
- **Modalitäten:** Eingabe von Text, Bildern und Videos, Ausgabe als Text [2]
- **Lizenz:** Apache 2.0 [3]

## Überblick und Veröffentlichung

Das Qwen-Team von Alibaba stellte Qwen4-35B-A3B am 4. Dezember 2026 vor und veröffentlichte die offenen Modellgewichte im Standard- und im FP8-Format auf Hugging Face. Gleichzeitig stellte es das GitHub-Repository `QwenLM/Qwen4` und verwaltete API-Endpunkte auf QwenCloud bereit.[1][2][3][6] Das unter Apache 2.0 lizenzierte Basismodell ist nativ multimodal. Es verarbeitet Text, Bilder und Videos, erzeugt Text und unterstützt sowohl die gewöhnliche Antwortgenerierung als auch einen erweiterten Denkmodus.[2][5]

## Architektur und Parameterzählung

Qwen4-35B-A3B verwendet eine hybride Attention-Architektur mit 40 Schichten. Dabei sind 30 Gated-DeltaNet-Schichten mit linearer Attention und 10 Schichten mit Qwen Sparse Attention (QSA) im Verhältnis 3:1 verschränkt. Die Architektur ermöglicht ein natives Kontextfenster von einer Million Token.[1][2][4] Jeder MoE-Block wählt pro Token über einen Routing-Mechanismus 8 von 256 Experten aus und aktiviert zusätzlich einen gemeinsamen Experten.[2]

Die offiziellen Quellen beziehen unterschiedliche Parametergruppen in ihre Zählung ein. Die Modellkarte auf Hugging Face und der Eintrag auf QwenCloud nennen rund 35 Milliarden Hauptparameter (davon etwa 3 Milliarden aktiv) sowie 20 Milliarden Parameter für N-Gramm-Einbettungen und 2 Milliarden für die Vorhersage mehrerer Token (Multi-Token Prediction, MTP). Der begleitende technische Blogbeitrag von Hugging Face nennt rund 3,8 Milliarden aktive Parameter, 20,5 Milliarden Parameter für schichtspezifische Einbettungen (Per-Layer Embeddings, PLE) und insgesamt rund 56 Milliarden Parameter.[2][4][5]

## Bereitstellung und API-Preise

Für die Inferenz im Eigenbetrieb stellt Alibaba auf Hugging Face sowohl die Standardgewichte als auch einen offiziellen Checkpoint für `Qwen4-35B-A3B-FP8` bereit. Der Betrieb als Inferenzdienst ist für Frameworks wie vLLM und SGLang dokumentiert.[2][3] Die verwaltete API von QwenCloud unterstützt Eingaben mit bis zu 991.000 Token, Standardausgaben mit bis zu 128.000 Token und Ausgaben im Denkmodus mit bis zu 256.000 Token. Pro Million Token kostet die Eingabe 0,06 US-Dollar, die Ausgabe 0,36 US-Dollar und die zwischengespeicherte Eingabe 0,003 US-Dollar.[5][6]

## Quantisierungen aus der Community und offene Fragen

Am 6. Dezember 2026 veröffentlichte ISTA-DASLab mit seiner GSQ-RCO-Methode erstellte GGUF-Quantisierungen von Qwen4-35B-A3B mit geringer Bitbreite, darunter die Varianten `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` und `IQ3_S`.[7] In der Konfiguration `IQ3_XXS` belegen die auf der GPU abgelegten Gewichte 14,03 GB. Die Token- und N-Gramm-Einbettungen werden in den Arbeitsspeicher des Systems ausgelagert. Dadurch lässt sich das Modell auf handelsüblichen GPUs mit 16 GB Speicher ausführen.[7]

Koreanische KI-Fachmedien nannten in ihrer Berichterstattung für `IQ3_XXS` im Mittel über fünf Aufgaben 99,6 % der Referenzleistung. Die aktuell abrufbare Modellkarte von ISTA-DASLab gibt über die fünf Benchmark-Aufgaben hinweg 100,2 % an.[7] Welche Dateiversion der früheren Angabe zugrunde lag und ob unabhängige Dritte beide Werte reproduzieren können, war am 7. Dezember 2026 noch ungeklärt.

## Häufig gestellte Fragen

### Warum nennen verschiedene Quellen für Qwen4-35B-A3B 35 oder 56 Milliarden Parameter?

Die Quellen zählen zusätzliche Parametertabellen unterschiedlich. Die Modellkarte von Alibaba und der Eintrag auf QwenCloud weisen rund 35 Mrd. Hauptparameter (rund 3 Mrd. aktiv), 20 Mrd. Parameter für N-Gramm-Einbettungen und 2 Mrd. für die Vorhersage mehrerer Token getrennt aus. Der technische Beitrag von Hugging Face zählt die Hauptparameter und 20,5 Mrd. Parameter für schichtspezifische Einbettungen zusammen und kommt auf insgesamt rund 56 Mrd. Parameter (rund 3,8 Mrd. aktiv). [2][4][5]

### Lässt sich Qwen4-35B-A3B auf einer handelsüblichen GPU mit 16 GB Speicher ausführen?

Ja, mit GGUF-Quantisierungen geringer Bitbreite wie der IQ3_XXS-Variante von ISTA-DASLab. Dabei belegen die Gewichte 14,03 GB auf der GPU, während die Token- und N-Gramm-Einbettungen im Arbeitsspeicher des Systems liegen. Leistung und Qualität sind bislang nur begrenzt durch unabhängige Tests für verschiedene Einsatzszenarien überprüft. [7]

### Unter welcher Lizenz steht Qwen4-35B-A3B?

Qwen4-35B-A3B und Qwen4-35B-A3B-FP8 wurden beide unter der Apache-2.0-Lizenz veröffentlicht. [1][2][3]

### Welche Limits und Preise gelten für Qwen4-35B-A3B in der QwenCloud-API?

QwenCloud gibt für die Eingabe bis zu 991.000 Token, für die Standardausgabe bis zu 128.000 Token und für die Ausgabe im Denkmodus bis zu 256.000 Token an. Pro Million Token kostet die Eingabe 0,06 US-Dollar, die Ausgabe 0,36 US-Dollar und die zwischengespeicherte Eingabe 0,003 US-Dollar. [5][6]

## Zitierfähige Sätze

- Qwen4-35B-A3B kombiniert 30 Gated-DeltaNet-Schichten mit linearer Attention und 10 Schichten mit Qwen Sparse Attention im Verhältnis 3:1. Das Modell hat somit 40 Schichten und unterstützt nativ ein Kontextfenster von einer Million Token. [1][2][4]
- Die offizielle Dokumentation nennt rund 35 Mrd. Hauptparameter (rund 3 Mrd. aktiv), 20 Mrd. Parameter für N-Gramm-Einbettungen und 2 Mrd. für MTP. Der Blog von Hugging Face nennt rund 3,8 Mrd. aktive und insgesamt rund 56 Mrd. Parameter. [2][4][5]
- QwenCloud gibt für die API von Qwen4-35B-A3B pro Million Token Preise von 0,06 US-Dollar für die Eingabe, 0,36 US-Dollar für die Ausgabe und 0,003 US-Dollar für die zwischengespeicherte Eingabe an. [5][6]
- Bei der GGUF-Variante IQ3_XXS von ISTA-DASLab belegen die Gewichte 14,03 GB auf der GPU. Die Einbettungen liegen im Arbeitsspeicher des Systems. Die Modellkarte gibt im Mittel über fünf Aufgaben 100,2 % der Referenzleistung an. Eine unabhängige Reproduktion steht noch aus. [7]

## Zeitleiste

- 2026-12-04: Das Qwen-Team von Alibaba veröffentlicht Qwen4-35B-A3B und Qwen4-35B-A3B-FP8 unter Apache 2.0 über Hugging Face, GitHub und QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face veröffentlicht einen technischen Überblick über die 40-schichtige Architektur mit Gated DeltaNet und Qwen Sparse Attention sowie über die schichtspezifischen Einbettungen. [4]
- 2026-12-06: ISTA-DASLab veröffentlicht die mit GSQ-RCO erstellten GGUF-Quantisierungen IQ2_S, Q2_K_XL, IQ3_XXS und IQ3_S. Die Gewichte passen auf Grafikkarten mit 16 GB Speicher, wenn die Einbettungen im Arbeitsspeicher des Systems liegen. [7]

## Quellen

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). veröffentlicht 2026-12-04. https://github.com/QwenLM/Qwen4 (geprüft 2026-12-07; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. veröffentlicht 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (geprüft 2026-12-07; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. veröffentlicht 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (geprüft 2026-12-07; tier 3: official site)
4. Qwen4 Technical Overview. Hugging Face Blog. veröffentlicht 2026-12-04. https://huggingface.co/blog/qwen4 (geprüft 2026-12-07; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. veröffentlicht 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (geprüft 2026-12-07; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. veröffentlicht 2026-12-04. https://docs.qwencloud.com/changelog/models (geprüft 2026-12-07; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). veröffentlicht 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (geprüft 2026-12-07; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Qwen4-35B-A3B." Version e163ef7e, 2026-12-07. https://mimirwiki.com/de/wiki/qwen4-35b-a3b
