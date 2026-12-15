---
title: "DeepSeek-V4.1-Flash"
subtitle: "Multimodale Open-Weights-MoE-Modellfamilie von DeepSeek, am 14. Dezember 2026 auf DeepSeek-V4.1-Flash-1214 aktualisiert"
canonical_url: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
language: de
page_class: entity
revision_sha256: 65037d387cdbe1d574ef728ecaf9f85054a3720589f87bd5d452250d470bcd14
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/de/wiki/deepseek-v4-1-flash](https://mimirwiki.com/de/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Erstmals am 10. September 2026 veröffentlicht (mit 552 Mrd. Basis- plus 196 Mrd. Engram-Parametern und 1M-Token-Kontextfenster) und im Oktober auf Checkpoint 1017 aktualisiert, wurde DeepSeek-V4.1-Flash am 14. Dezember 2026 in Web, App und API auf DeepSeek-V4.1-Flash-1214 umgestellt, wobei API-Name deepseek-flash und Preise unverändert blieben. Das MIT-lizenzierte Release 1214 verbessert langlaufende Computernutzung sowie parallele Tool-Aufrufe und meldet 83.3 auf dem 82-Aufgaben-Offline-Subset von OSWorld V2.1.

DeepSeek-V4.1-Flash ist eine von DeepSeek unter der MIT-Lizenz veröffentlichte multimodale Mixture-of-Experts-(MoE-)Modellfamilie mit offenen Gewichten für Text- und Bildeingaben, die über den API-Namen deepseek-flash bereitgestellt wird.

**Auch bekannt als:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## Wichtige Fakten

- **Entwickler:** DeepSeek [1]
- **Aktueller Checkpoint:** DeepSeek-V4.1-Flash-1214 (14. Dez. 2026) (Stand 2026-12-15) [1]
- **API-Name und Preise:** deepseek-flash (beim Update am 14. Dez. unverändert) (Stand 2026-12-15) [2]
- **Architektur:** 552 Mrd. Basis + 196 Mrd. Engram (748 Mrd. gesamt), MoE [7]
- **Lizenz und Kontext:** MIT-Lizenz / 1M Kontext, max. 384K Ausgabe (Stand 2026-12-15) [4]

## Grunddaten

- **Modellfamilie:** DeepSeek-V4.1-Flash [1]
- **Kategorie:** Multimodales MoE-Sprachmodell [4]
- **Lizenz:** MIT (offene Gewichte auf Hugging Face) [5]
- **API-Modellname:** deepseek-flash (verweist auf 1214) [4]
- **Aktuelle Version:** DeepSeek-V4.1-Flash-1214 (14. Dez. 2026) [2]
- **Vorherige Version:** DeepSeek-V4.1-Flash-1017 (17. Okt. 2026) [2]
- **Technischer Bericht:** arXiv:2609.19969 (17. September 2026) [7]
- **Trainingshardware:** Gemeinsam auf NVIDIA- und Ascend-950DT-GPUs trainiert [2]

## Architektur und Parameteraufteilung von DeepSeek-V4.1-Flash

DeepSeek stellte DeepSeek-V4.1-Flash am 10. September 2026 als multimodales Mixture-of-Experts-(MoE-)Modell mit nativer Bildverarbeitung vor, gefolgt vom technischen Bericht am 17. September 2026 (arXiv:2609.19969) und dem Checkpoint 1017 am 17. Oktober 2026.[1][7] Der technische Bericht nennt **552 Milliarden Basisparameter** und **196 Milliarden Engram-Parameter** (insgesamt 748 Milliarden), mit einem Kontextfenster von 1 Million Tokens und bis zu 384K Ausgabetokens über die gehostete API.[4][7]

Anfang Dezember 2026 demonstrierte Axel Labs zudem den Betrieb der 1017-Gewichte (748 Mrd. Gesamtparameter in ursprünglicher FP8- + MXFP4-Präzision) auf einer einzelnen 24-GB-RTX-4090-GPU in Kombination mit einer AMD-EPYC-9534-CPU und 468.1 GiB residentem Host-RAM.[8]

## DeepSeek-V4.1-Flash-1214-Update, Benchmarks und Computernutzung

Am 14. Dezember 2026 ersetzte DeepSeek die Version 1017 in Web, App und API durch `DeepSeek-V4.1-Flash-1214` und gab an, dass das Modell gemeinsam auf NVIDIA- und Ascend-950DT-GPUs trainiert und unter der MIT-Lizenz auf Hugging Face veröffentlicht wurde.[1][2][5] API-Nutzer verwenden weiterhin `deepseek-flash` zu unveränderten Preisen sowie mit Unterstützung für Thinking-Modus (Standard) und Non-Thinking-Modus, Vision und Tool-Aufrufe.[2][4][6]

| Benchmark (Herstellerangabe) | DeepSeek-V4.1-Flash-1214 | Gemeldete Testbedingung | Quelle |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Coding-Agent-Werte mit dem Claude-Code-Harness | [2] |
| Terminal Bench Science 0.1 | 46.5 | DeepSeek-Änderungsprotokoll vom 14. Dez. | [2] |
| SWE-sweep | 13.1 | Coding-Agent-Werte mit dem Claude-Code-Harness | [2] |
| OSWorld V2.1 | 83.3 | Offizielles Offline-Subset (82 Aufgaben, kein Internetzugang) | [2] |
| THU-ResearchMath | 65.7 | Privates 65-Aufgaben-Set der Universität Tsinghua | [2] |

DeepSeek erklärte, dass `1214` die gesamte Laufzeit durch parallele Tool-Aufrufe bei vergleichbarer Ausgabelänge verkürzt und die langlaufende Computernutzung stärkt.[1][2] Der Leitfaden zur Computernutzung von DeepSeek trennt ausdrücklich das Bildschirm-Reasoning und die Aktionsplanung des Modells vom externen Agenten-Framework und lokalen Executor, der Berechtigungen hält und die eigentlichen Desktop-Aktionen ausführt.[1][3]

## Offene Gewichte und API-Zugang zu DeepSeek-V4.1-Flash

Entwickler können entweder die MIT-lizenzierten Gewichte `deepseek-ai/DeepSeek-V4.1-Flash-1214` von Hugging Face selbst hosten oder den gehosteten Endpunkt `deepseek-flash` über OpenAI-kompatible (`https://api.deepseek.com`) oder Anthropic-kompatible (`https://api.deepseek.com/anthropic`) Formate aufrufen.[4][5][6] Die Preisseite von DeepSeek führt `deepseek-flash` mit 1M Kontext, max. 384K Ausgabe, JSON-Ausgabe, Tool-Aufrufen, Responses API und Vision-Unterstützung zu unveränderten Tarifen auf (ab $0.003 außerhalb der Spitzenzeit / $0.006 zur Spitzenzeit pro 1M Cache-Hit-Eingabetokens).[4]

## Hinweise zur Bewertung und nicht verifizierte Punkte zu DeepSeek-V4.1-Flash

Alle Benchmark-Werte vom 14. Dezember 2026 stammen aus den eigenen Release Notes von DeepSeek und spiegeln spezifische Harnesses oder Subsets wider, darunter das 82-Aufgaben-Offline-Subset von OSWorld V2.1 (ohne Internetzugang) sowie ein privates Mathematik-Set der Universität Tsinghua.[2] DeepSeek wies selbst darauf hin, dass 1214 zwar mit größeren Open-Source-Modellen mithält, jedoch weiterhin ein Abstand zu führenden proprietären Modellen besteht.[1]

Mit Stand 15. Dezember 2026 sind unabhängige Reproduktionen der 1214-Benchmarks durch Dritte, vollständige Suite-Vergleiche mit Konkurrenzmodellen, Erfolgsquoten bei realer Desktop-Automatisierung sowie die Kompatibilität über Drittanbieter-Agenten-Frameworks hinweg nicht verifiziert.[2][3]

## Häufig gestellte Fragen

### Was hat sich beim Update auf DeepSeek-V4.1-Flash-1214 am 14. Dezember 2026 geändert?

DeepSeek ersetzte den Oktober-Checkpoint 1017 in Web, App und API durch DeepSeek-V4.1-Flash-1214 und fügte stärkere langlaufende Computernutzung sowie parallele Tool-Aufrufe hinzu, während API-Name deepseek-flash und Preise unverändert blieben. [1][2][4]

### Unter welcher Lizenz werden die Gewichte von DeepSeek-V4.1-Flash-1214 veröffentlicht?

Die offizielle Hugging-Face-Modellkarte für deepseek-ai/DeepSeek-V4.1-Flash-1214 gibt die MIT-Lizenz an. [5]

### Wie wurde der gemeldete Wert von 83.3 in OSWorld V2.1 ermittelt?

Im Änderungsprotokoll von DeepSeek ist vermerkt, dass der Wert von 83.3 auf dem offiziellen Offline-Subset aus 82 Aufgaben ohne Internetzugang ermittelt wurde; eine unabhängige Reproduktion durch Dritte ist nicht verifiziert. [2]

### Kann DeepSeek-V4.1-Flash-1214 einen Desktop-Computer eigenständig steuern?

Nein. Der Leitfaden zur Computernutzung von DeepSeek trennt die Bildschirmanalyse und Aktionsentscheidungen des Modells von einem externen Agenten-Framework und einem lokalen Ausführungsprogramm, das Berechtigungen hält und Desktop-Aktionen ausführt. [1][3]

## Zitierfähige Sätze

- Am 14. Dezember 2026 ersetzte DeepSeek in Web, App und API DeepSeek-V4.1-Flash-1017 durch DeepSeek-V4.1-Flash-1214 und behielt API-Name deepseek-flash sowie Preise unverändert bei. [1][2][4][6]
- DeepSeek-V4.1-Flash-1214 wurde gemeinsam auf NVIDIA- und Ascend-950DT-GPUs trainiert und auf Hugging Face unter der MIT-Lizenz veröffentlicht. [2][5]
- DeepSeek berichtete, dass 1214 parallele Tool-Aufrufe nutzt, um die Echtzeit-Aufgabendauer zu senken, und 83.3 auf dem 82-Aufgaben-Offline-Subset von OSWorld V2.1 sowie 61.1 auf Terminal Bench 4.1 erreichte. [1][2]
- Die Dokumentation von DeepSeek zur Computernutzung unterscheidet das Reasoning des Modells vom externen Agenten-Framework und lokalen Ausführungsprogramm, das Desktop-Anwendungen bedient. [1][3]
- Der technische Bericht arXiv:2609.19969 spezifiziert 552 Mrd. Basisparameter und 196 Mrd. Engram-Parameter (748 Mrd. gesamt), und die gehostete API unterstützt ein 1M-Kontextfenster sowie max. 384K Ausgabe. [4][7]

## Zeitleiste

- 2026-09-10: DeepSeek startet DeepSeek-V4.1-Flash als MIT-lizenziertes multimodales MoE-Modell. [1]
- 2026-09-17: DeepSeek reicht den technischen Bericht arXiv:2609.19969 mit Details zu 552 Mrd. Basis- plus 196 Mrd. Engram-Parametern und 1M Kontext ein. [7]
- 2026-10-17: DeepSeek veröffentlicht den Checkpoint DeepSeek-V4.1-Flash-1017 auf Hugging Face und über die API. [1][2]
- 2026-12-03: Axel Labs demonstriert den Betrieb von DeepSeek-V4.1-Flash-1017 auf einer 24-GB-RTX-4090 plus 468.1 GiB Server-RAM. [8]
- 2026-12-14: DeepSeek aktualisiert Web, App und die API deepseek-flash bei unveränderten Preisen und verbesserter Computernutzung auf das MIT-lizenzierte DeepSeek-V4.1-Flash-1214. [1][2][5]

## Quellen

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. veröffentlicht 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (geprüft 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. veröffentlicht 2026-12-14. https://api-docs.deepseek.com/updates/ (geprüft 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (geprüft 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (geprüft 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. veröffentlicht 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (geprüft 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (geprüft 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. veröffentlicht 2026-09-17. https://arxiv.org/html/2609.19969 (geprüft 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. veröffentlicht 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (geprüft 2026-12-15; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "DeepSeek-V4.1-Flash." Version 65037d38, 2026-12-15. https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/de/wiki/deepseek-v4-1-flash](https://mimirwiki.com/de/wiki/deepseek-v4-1-flash)
