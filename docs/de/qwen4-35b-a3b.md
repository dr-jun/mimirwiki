---
title: "Qwen4-35B-A3B"
subtitle: "Multimodales Mixture-of-Experts-Modell mit offenen Gewichten und hybrider Attention-Architektur vom Qwen-Team von Alibaba"
canonical_url: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
language: de
page_class: entity
revision_sha256: 4e56813c806891e0a61e4e9fbea4f169d7e560515b55b08668b6f93b938d3923
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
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

> Canonical page: [https://mimirwiki.com/de/wiki/qwen4-35b-a3b](https://mimirwiki.com/de/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Qwen4-35B-A3B wurde auf Hugging Face, GitHub und QwenCloud veröffentlicht. Es verarbeitet Text, Bilder und Videos in einem nativen Kontextfenster von 1 Million Tokens. Die hybride Architektur umfasst 30 Gated-DeltaNet-Schichten und 10 Qwen-Sparse-Attention-Schichten. Von 256 per Routing auswählbaren Experten sind pro Token 8 aktiv. Hinzu kommt 1 gemeinsamer Experte. ISTA-DASLab veröffentlichte GGUF-Versionen für GPUs mit 16 GB Speicher. Atomic Chat demonstrierte nach eigenen Angaben eine lokale Ausführung mit 2-Bit-Quantisierung auf einem iPhone 16 Pro durch Auslagerung auf den Flash-Speicher.

Qwen4-35B-A3B ist ein nativ multimodales Sprachmodell mit offenen Gewichten und einer Mixture-of-Experts-Architektur (MoE), das das Qwen-Team von Alibaba am 4. Dezember 2026 unter der Apache-2.0-Lizenz veröffentlichte.

**Auch bekannt als:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Wichtige Fakten

- **Entwickler:** Qwen-Team von Alibaba [1]
- **Veröffentlichungsdatum:** 2026-12-04 [2]
- **Lizenz:** Apache 2.0 [2]
- **Kontextfenster:** 1.000.000 Tokens (nativ) [2]
- **API-Preise:** 0,06 US-Dollar für Eingabe und 0,36 US-Dollar für Ausgabe je 1 Mio. Tokens (Stand 2026-12-08) [5]

## Grunddaten

- **Entwickler:** Qwen-Team von Alibaba [1]
- **Erstveröffentlichung:** 2026-12-04 [2]
- **Architektur:** MoE mit Gated DeltaNet und Qwen Sparse Attention [4]
- **Parameter (offizielle Angaben):** ca. 35 Mrd. Hauptparameter (ca. 3 Mrd. aktiv) + 20 Mrd. N-Gramm-Parameter + 2 Mrd. MTP-Parameter [2]
- **Experten:** 256 per Routing auswählbare Experten (8 aktiv) + 1 gemeinsamer Experte [2]
- **Modalitäten:** Eingabe: Text, Bilder und Videos. Ausgabe: Text. [2]
- **Demonstrationen auf Endgeräten:** GGUF-Version für GPUs mit 16 GB von ISTA-DASLab und iPhone-Demonstration von Atomic Chat [3]
- **On-device demos:** ISTA-DASLab 16 GB GPU GGUF; Atomic Chat iPhone demo [7]

## Überblick und Veröffentlichung von Qwen4-35B-A3B

Das Qwen-Team von Alibaba stellte Qwen4-35B-A3B am 4. Dezember 2026 vor. Es veröffentlichte offene Gewichte im Standard- und FP8-Format auf Hugging Face sowie das GitHub-Repository `QwenLM/Qwen4` und verwaltete API-Endpunkte auf QwenCloud.[1][2][3][6] Qwen4-35B-A3B steht unter der Apache-2.0-Lizenz und ist ein nativ multimodales Basismodell. Es verarbeitet Text, Bilder und Videos und gibt Text aus. Es unterstützt sowohl die Standardgenerierung als auch einen erweiterten Denkmodus.[2][5]

## Architektur und Parameterzählung von Qwen4-35B-A3B

Qwen4-35B-A3B verwendet eine hybride Attention-Architektur mit 40 Schichten im Verhältnis 3:1. Dabei wechseln sich jeweils drei der insgesamt 30 Schichten mit linearer Attention vom Typ Gated DeltaNet mit einer der insgesamt 10 Schichten mit Qwen Sparse Attention (QSA) ab. Das ermöglicht ein natives Kontextfenster von 1 Million Tokens.[1][2][4] Jeder MoE-Block verteilt die Tokens auf 256 Experten. Pro Token werden 8 Experten per Routing aktiviert und 1 gemeinsamer Experte eingesetzt.[2]

Die offiziellen Quellen beziehen unterschiedliche Parametergruppen in ihre Angaben ein. Die Modellkarte auf Hugging Face und der Eintrag auf QwenCloud nennen rund 35 Milliarden Hauptparameter (davon etwa 3 Milliarden aktiv) sowie 20 Milliarden Parameter für N-Gramm-Einbettungen und 2 Milliarden Parameter für die Vorhersage mehrerer Tokens (Multi-Token Prediction, MTP). Der technische Blogbeitrag auf Hugging Face nennt etwa 3,8 Milliarden aktive Parameter, 20,5 Milliarden Parameter für schichtspezifische Einbettungen (Per-Layer Embeddings, PLE) und rund 56 Milliarden Parameter insgesamt.[2][4][5]

## Bereitstellung und API-Preise von Qwen4-35B-A3B

Für die Inferenz auf eigener Infrastruktur stellt Alibaba auf Hugging Face Standardgewichte und den offiziellen Checkpoint `Qwen4-35B-A3B-FP8` bereit. Der Betrieb mit vLLM und SGLang ist dokumentiert.[2][3] Über die verwaltete API von QwenCloud unterstützt das Modell mit Stand vom 8. Dezember 2026 bis zu 991.000 Eingabetokens, standardmäßig bis zu 128.000 Ausgabetokens und bis zu 256.000 Tokens für die Ausgabe im Denkmodus. Die Preise je Million Tokens betragen 0,06 US-Dollar für Eingabetokens, 0,36 US-Dollar für Ausgabetokens und 0,003 US-Dollar für zwischengespeicherte Eingabetokens.[5][6]

## GGUF-Quantisierungen und Demonstrationen von Qwen4-35B-A3B auf Endgeräten

Am 6. Dezember 2026 veröffentlichte ISTA-DASLab mit dem eigenen GSQ-RCO-Verfahren erstellte GGUF-Quantisierungen von Qwen4-35B-A3B mit geringer Bitbreite, darunter die Varianten `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` und `IQ3_S`.[7] In der Konfiguration `IQ3_XXS` belegen die Gewichte auf der GPU 14,03 GB. Die Token- und N-Gramm-Einbettungen werden in den Arbeitsspeicher ausgelagert, um den Betrieb auf handelsüblichen GPUs mit 16 GB Speicher zu ermöglichen. Laut aktueller Modellkarte erreicht die Variante über fünf Aufgaben hinweg im Mittel 100,2 % der ursprünglichen Leistung. Ob unabhängige Dritte dieses Ergebnis reproduzieren können, ist bislang unbestätigt.[7]

Ebenfalls am 6. Dezember 2026, um 18:41 Uhr UTC, veröffentlichte das Team von Atomic Chat ein Video, das nach eigenen Angaben die lokale Ausführung von Qwen4-35B-A3B auf einem iPhone 16 Pro zeigt.[8][9] Laut dem Beitrag quantisierten die Entwickler das Modell zu einer 24 GB großen 2-Bit-GGUF-Version, die nach ihren Angaben 80 % der ursprünglichen Genauigkeit erreicht. Um mit 8 GB Arbeitsspeicher auszukommen, lagerten sie die Expertengewichte und eine 12 GB große Engram-Tabelle auf den Flash-Speicher aus.[8] Es gibt keine Belege dafür, dass die Demonstrationsdatei von Atomic Chat mit dem von ISTA-DASLab veröffentlichten GGUF-Checkpoint identisch ist. Mit Stand vom 8. Dezember 2026 sind die Methodik hinter der angegebenen Genauigkeit von 80 %, die öffentliche Downloadverfügbarkeit der Demonstrationsdatei, der Tokendurchsatz, das Temperatur- und Akkuverhalten sowie die Kompatibilität mit weiteren Geräten unabhängig unbestätigt.[7][8]

## Häufig gestellte Fragen

### Warum nennen verschiedene Quellen 35 oder 56 Milliarden Parameter für Qwen4-35B-A3B?

Die Modellkarte von Alibaba und QwenCloud führen rund 35 Milliarden Hauptparameter (davon ca. 3 Milliarden aktiv) getrennt von 20 Milliarden Parametern für N-Gramm-Einbettungen und 2 Milliarden Parametern für die Vorhersage mehrerer Tokens auf. Der Blog von Hugging Face zählt die Hauptparameter und 20,5 Milliarden Parameter für schichtspezifische Einbettungen zusammen und kommt auf rund 56 Milliarden Parameter (davon ca. 3,8 Milliarden aktiv). [2][4][5]

### Lässt sich Qwen4-35B-A3B auf einer handelsüblichen GPU mit 16 GB Speicher ausführen?

Ja. GGUF-Quantisierungen mit geringer Bitbreite wie die Variante IQ3_XXS von ISTA-DASLab halten 14,03 GB an Gewichten auf der GPU und lagern die Token- und N-Gramm-Einbettungen in den Arbeitsspeicher aus. Die Qualität bei unterschiedlichen Arbeitslasten wurde bisher nur in begrenztem Umfang unabhängig überprüft. [7]

### Wie hat Atomic Chat Qwen4-35B-A3B nach eigenen Angaben lokal auf einem iPhone 16 Pro ausgeführt?

In einem Beitrag auf X vom 6. Dezember 2026 erklärten die Entwickler von Atomic Chat, sie hätten eine 24 GB große 2-Bit-GGUF-Quantisierung verwendet. Um mit 8 GB Arbeitsspeicher auszukommen, hätten sie die Expertengewichte und eine 12 GB große Engram-Tabelle auf den Flash-Speicher ausgelagert. Die angegebene Genauigkeit von 80 %, die Ausführungsgeschwindigkeit und die Verfügbarkeit der Datei sind unabhängig unbestätigt. [8][9]

### Welche Lizenz und welche QwenCloud-API-Preise gelten für Qwen4-35B-A3B?

Qwen4-35B-A3B und Qwen4-35B-A3B-FP8 stehen unter der Apache-2.0-Lizenz. QwenCloud nennt je Million Tokens API-Preise von 0,06 US-Dollar für Eingabetokens, 0,36 US-Dollar für Ausgabetokens und 0,003 US-Dollar für zwischengespeicherte Eingabetokens. [2][3][5][6]

## Zitierfähige Sätze

- Qwen4-35B-A3B kombiniert 30 Schichten mit linearer Gated-DeltaNet-Attention und 10 Schichten mit Qwen Sparse Attention im Verhältnis 3:1. Die Architektur umfasst 40 Schichten und unterstützt ein natives Kontextfenster von 1 Million Tokens. [1][2][4]
- Die offizielle Dokumentation nennt ca. 35 Milliarden Hauptparameter (davon ca. 3 Milliarden aktiv) sowie 20 Milliarden Parameter für N-Gramm-Einbettungen und 2 Milliarden MTP-Parameter. Der Blog von Hugging Face nennt ca. 3,8 Milliarden aktive Parameter und ca. 56 Milliarden Parameter insgesamt. [2][4][5]
- QwenCloud nennt für die API von Qwen4-35B-A3B je Million Tokens Preise von 0,06 US-Dollar für Eingabetokens, 0,36 US-Dollar für Ausgabetokens und 0,003 US-Dollar für zwischengespeicherte Eingabetokens. [5][6]
- Die GGUF-Variante IQ3_XXS von ISTA-DASLab hält 14,03 GB an Gewichten auf der GPU und lagert die Einbettungen in den Arbeitsspeicher aus. Laut Modellkarte erreicht sie im Mittel über fünf Aufgaben hinweg 100,2 % der ursprünglichen Leistung. [7]
- Am 6. Dezember 2026 erklärte Atomic Chat, eine 24 GB große 2-Bit-GGUF-Version von Qwen4-35B-A3B auf einem iPhone 16 Pro mit 8 GB Arbeitsspeicher ausgeführt zu haben. Dazu seien die Expertengewichte und eine 12 GB große Engram-Tabelle auf den Flash-Speicher ausgelagert worden. Die Angaben zur Genauigkeit und Leistung stammen von den Entwicklern. [8][9]

## Zeitleiste

- 2026-12-04: Das Qwen-Team von Alibaba veröffentlicht Qwen4-35B-A3B und Qwen4-35B-A3B-FP8 unter der Apache-2.0-Lizenz auf Hugging Face, GitHub und QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face veröffentlicht einen technischen Überblick zur Architektur aus 40 Schichten mit Gated DeltaNet und Qwen Sparse Attention. [4]
- 2026-12-06: ISTA-DASLab veröffentlicht GGUF-Quantisierungen auf Basis von GSQ-RCO für Grafikkarten mit 16 GB Speicher. Die Gewichte belegen 14,03 GB GPU-Speicher, die Einbettungen liegen im Arbeitsspeicher. [7]
- 2026-12-06: Atomic Chat veröffentlicht eine Demonstration, die nach eigenen Angaben zeigt, wie eine 24 GB große 2-Bit-GGUF-Version von Qwen4-35B-A3B durch Auslagerung auf den Flash-Speicher lokal auf einem iPhone 16 Pro ausgeführt wird. [8]

## Quellen

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). veröffentlicht 2026-12-04. https://github.com/QwenLM/Qwen4 (geprüft 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. veröffentlicht 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (geprüft 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. veröffentlicht 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (geprüft 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. veröffentlicht 2026-12-04. https://huggingface.co/blog/qwen4 (geprüft 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. veröffentlicht 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (geprüft 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. veröffentlicht 2026-12-04. https://docs.qwencloud.com/changelog/models (geprüft 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). veröffentlicht 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (geprüft 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). veröffentlicht 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (geprüft 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. veröffentlicht 2026-12-08. https://atomic.chat/ (geprüft 2026-12-08; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Qwen4-35B-A3B." Version 4e56813c, 2026-12-08. https://mimirwiki.com/de/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/de/wiki/qwen4-35b-a3b](https://mimirwiki.com/de/wiki/qwen4-35b-a3b)
