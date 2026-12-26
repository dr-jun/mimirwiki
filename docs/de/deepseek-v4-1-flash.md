---
title: "DeepSeek-V4.1-Flash"
subtitle: "Multimodale Mixture-of-Experts-Modellfamilie mit offenen Gewichten von DeepSeek, aktualisiert auf DeepSeek-V4.1-Flash-1214 und im Dezember 2026 führend beim Open-Weight-Volumen auf OpenRouter sowie auf Fireworks DeepSWE v1.1"
canonical_url: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
language: de
page_class: entity
revision_sha256: fad0f180e526f56e1487bd7d79ebdca1be6447bef789deb47c2a5fa17c6fd4ad
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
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

> DeepSeek-V4.1-Flash wurde am 10. September 2026 vorgestellt (552 Mrd. Basis- plus 196 Mrd. Engram-Parameter, 1 Mio. Token Kontext), im Oktober auf 1017 aktualisiert und am 14. Dezember 2026 bei unveränderten deepseek-flash-API-Preisen auf DeepSeek-V4.1-Flash-1214 aufgewertet. Laut dem Bericht State of AI 2026 von OpenRouter (3,13 Billiarden Token) verarbeitete V4.1 Flash 1017 vom 1. Oktober bis 30. November 2026 33 % der Token für Software-Implementierung, während Claude Opus 5.5 auf 3,5 % der Token und 27 % der Ausgaben kam. Auf der DeepSWE-v1.1-Bestenliste von Fireworks vom 16. Dezember belegte 1214 mit 80,0 % (0,16 USD pro Aufgabe) den ersten Platz.

DeepSeek-V4.1-Flash ist eine multimodale Mixture-of-Experts-(MoE-)Modellfamilie mit offenen Gewichten (Open Weights), die von DeepSeek unter der MIT-Lizenz für Text- und Bildeingaben veröffentlicht wurde und über die API unter dem Namen deepseek-flash bereitgestellt wird.

**Auch bekannt als:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Wichtige Fakten

- **Entwickler:** DeepSeek [1]
- **Aktueller Checkpoint:** DeepSeek-V4.1-Flash-1214 (14. Dez. 2026) (Stand 2026-12-26) [1]
- **API-Name & Preisgestaltung:** deepseek-flash (unverändert beim Update am 14. Dez.) (Stand 2026-12-26) [2]
- **Architektur:** 552 Mrd. Basis + 196 Mrd. Engram (748 Mrd. gesamt); CED 8 Mrd. Eingabe / 16 Mrd. Ausgabe aktiv (OpenRouter) [7]
- **OpenRouter-Anteil (1. Okt. bis 30. Nov. 2026):** V4.1 Flash 1017 führte bei 29 von 37 Aufgaben; 33 % der Token für Software-Implementierung (Stand 2026-12-26) [9]
- **Fireworks DeepSWE v1.1 (16. Dez. 2026):** Platz 1 DeepSeek V4.1 Flash (1214): 80,0 % avg@3 bei 0,16 USD/Aufgabe (Stand 2026-12-26) [10]

## Grunddaten

- **Modellfamilie:** DeepSeek-V4.1-Flash [1]
- **Kategorie:** Multimodales MoE-Sprachmodell (CED) [12]
- **Lizenz:** MIT (offene Gewichte auf Hugging Face) [5]
- **API-Modellname:** deepseek-flash (verweist auf 1214) [4]
- **Aktuelle Version:** DeepSeek-V4.1-Flash-1214 (14. Dez. 2026) [2]
- **Vorherige Version:** DeepSeek-V4.1-Flash-1017 (17. Okt. 2026) [2]
- **Technischer Bericht:** arXiv:2609.19969 (17. September 2026) [7]
- **Trainings-Hardware:** Gemeinsam trainiert auf NVIDIA- und Ascend-950DT-GPUs [2]

## Architektur und Parameteraufteilung von DeepSeek-V4.1-Flash

DeepSeek stellte DeepSeek-V4.1-Flash am 10. September 2026 als multimodales Mixture-of-Experts-(MoE-)Modell mit nativer Bildverarbeitung (Vision) vor, gefolgt vom technischen Bericht am 17. September 2026 (arXiv:2609.19969) und dem Checkpoint 1017 am 17. Oktober 2026.[1][7] Der technische Bericht nennt **552 Milliarden Basisparameter** und **196 Milliarden Engram-Parameter** (insgesamt 748 Milliarden Parameter), ein Kontextfenster von 1 Million Token sowie bis zu 384.000 Ausgabetoken über die gehostete API.[4][7] Die Modellbeschreibungen auf OpenRouter bezeichnen die Familie zudem als erste Entwicklung von DeepSeek auf Basis einer Causal-Encoder-Decoder-(CED-)Architektur, die aus dem 552-Milliarden-Backbone **8 Mrd. Parameter bei der Eingabe und 16 Mrd. bei der Ausgabe** aktiviert, kombiniert mit komprimiertem KV-Caching.[12][13]

Anfang Dezember 2026 demonstrierte Axel Labs außerdem die Ausführung der 1017-Gewichte (748 Mrd. Gesamtparameter in originaler FP8- + MXFP4-Präzision) auf einer einzelnen RTX-4090-GPU mit 24 GB VRAM in Kombination mit einer AMD-EPYC-9534-CPU und 468,1 GiB belegtem Host-RAM.[8]

## Update auf DeepSeek-V4.1-Flash-1214, Benchmarks und Computernutzung

Am 14. Dezember 2026 ersetzte DeepSeek die Version 1017 im Web, in der App und über die API durch `DeepSeek-V4.1-Flash-1214` und gab an, dass das Modell gemeinsam auf GPUs von NVIDIA und des Typs Ascend 950DT trainiert und unter der MIT-Lizenz auf Hugging Face veröffentlicht wurde.[1][2][5] API-Nutzer verwenden weiterhin `deepseek-flash` zu unveränderten Preisen und mit Unterstützung für den Thinking-Modus (Standard) sowie den Non-Thinking-Modus, Bildverarbeitung (Vision) und Funktionsaufrufe (Tool Calls).[2][4][6]

| Benchmark (Herstellerangabe) | DeepSeek-V4.1-Flash-1214 | Berichtete Testbedingung | Quelle |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61,1 | Coding-Agent-Werte ermittelt mit Claude-Code-Harness | [2] |
| Terminal Bench Science 0.1 | 46,5 | DeepSeek-Änderungsprotokoll vom 14. Dez. | [2] |
| SWE-sweep | 13,1 | Coding-Agent-Werte ermittelt mit Claude-Code-Harness | [2] |
| OSWorld V2.1 | 83,3 | Offizielle Offline-Teilmenge (82 Aufgaben, kein Internetzugang) | [2] |
| THU-ResearchMath | 65,7 | Privater Satz aus 65 Aufgaben der Tsinghua-Universität | [2] |

Laut DeepSeek verkürzt `1214` bei vergleichbaren Ausgabelängen die gesamte Ausführungszeit (Wall-Clock-Zeit) durch parallele Tool-Aufrufe und verbessert die langfristige Computernutzung (Long-Horizon Computer Use).[1][2] Der Leitfaden zur Computernutzung von DeepSeek trennt ausdrücklich die Bildschirmanalyse und Aktionsplanung des Modells vom externen Agenten-Framework und der lokalen Ausführungsumgebung, welche die Berechtigungen verwaltet und die tatsächlichen Desktop-Aktionen ausführt.[1][3]

## Nutzungsumfang 2026 und Agenten-Anteil auf OpenRouter

Der Bericht *State of AI 2026* von OpenRouter (der **3,13 Billiarden Token** und **209 Milliarden Anfragen** von Dezember 2025 bis November 2026 abdeckt) dokumentiert eine deutliche Verschiebung hin zu autonomen Agenten und kostengünstigen Open-Weight-Modellen.[9] Das wöchentliche Plattformvolumen stieg von **5,4 Billionen Token** (Woche ab 1. Dezember 2025) auf **250 Billionen Token** (letzte volle Novemberwoche 2026), während bezahlte Token um das **52-Fache** und die Ausgaben um das **8,4-Fache** wuchsen und der Durchschnittspreis pro Million bezahlter Token um **84 %** von **0,88 USD auf 0,14 USD** fiel.[9] Agentische API-Schlüssel überholten menschliche Token in der Woche ab dem **2. Februar 2026** (wobei der **6. Februar** der erste Einzeltag war, an dem Agenten Menschen übertrafen) und erreichten im November **79 % der Token**, **54 % der Ausgaben** und **21 % der Anfragen** (gegenüber 19 % der Token im Dezember 2025).[9] Die Cache-Lesezugriffe bei agentischen Eingabetoken stiegen von **55 %** in der Woche ab dem 1. Dezember 2025 auf **91 %** in der Woche ab dem 9. November 2026 (im Vergleich zu 20 % bis 27 % bei menschlichen Schlüsseln).[9]

Open-Weight-Modelle bauten ihren Anteil an den OpenRouter-Token von **31 %** (Woche ab 1. Dezember 2025) auf **73 %** (Woche ab 9. November) und **78 %** (Woche ab 23. November) aus.[9] DeepSeek erreichte bis November **65 %** aller Open-Weight-Token, wobei allein **V4.1 Flash 1017** in der Woche ab dem 9. November fast die Hälfte der Open-Weight-Token verarbeitete.[9] Vom **1. Oktober bis 30. November 2026** führte `V4.1 Flash 1017` das Tokenvolumen in **29 von 37 Aufgaben** an, obwohl es erst während dieses Zeitraums erschien, während `Claude Opus 5.5` bei 18 Aufgaben die Ausgaben anführte.[9] Bei der Software-Implementierung (der nach Ausgaben größten Aufgabe) verarbeitete `V4.1 Flash 1017` **33 % der Token**, wohingegen auf `Claude Opus 5.5` **3,5 % der Token und 27 % der Ausgaben** entfielen.[9]

In einem Bericht über dieselbe Studie hob die Zeitung Dong-A Ilbo am 26. Dezember 2026 hervor, wie unterschiedlich agentische Schleifen Token im Vergleich zu menschlichen Chats verbrauchen: Im Oktober 2026 kamen Agenten auf durchschnittlich **112 Nachrichten pro Sitzung** (gegenüber 6 bei Menschen), warteten im Median **8,5 Sekunden** zwischen Anfragen (gegenüber 47 Sekunden) und nutzten **99 %** der Token zum Lesen von Eingabekontext statt zur Generierung von Antworten.[11]

## Ergebnisse bei Fireworks DeepSWE v1.1 und Vorbehalte bei Benchmark-Prüfern

Auf der *DeepSWE v1.1*-Bestenliste von Fireworks AI (zuletzt aktualisiert am 16. Dezember 2026; **26 Modelle**, mehrschichtige Debugging-Aufgaben, bewertet nach `avg@3`) belegte `DeepSeek V4.1 Flash (1214)` den ersten Platz vor teureren proprietären Modellen.[10]

| Rang | Modell | Wert (avg@3) | Kosten (USD / Aufgabe) | Dauer (s / Aufgabe) |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80,0 %** | **0,16 USD** | **695** |
| 2 | GPT-6.3 Astra | 77,8 % | 6,98 USD | 1.242 |
| 3 | Gemini 4 Carbon | 76,4 % | 7,90 USD | 3.970 |
| 4 | MiniMax M3.1 Flash | 73,2 % | 0,35 USD | 1.260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69,6 % | 0,17 USD | 505 |
| 14 | Claude Opus 5.5 | 68,4 % | 13,16 USD | 3.110 |

Unabhängige Untersuchungen zur Bewertung von Benchmarks mahnen zur Vorsicht bei der Interpretation von Abständen auf Bestenlisten. In einer Prüfung vom 6. Dezember 2026 von rund **50.000 Agenten-Durchläufen (Rollouts)** von **17 Spitzenmodellen** über **20 Benchmarks** hinweg stellte Fidian fest, dass offizielle Verifizierer im Durchschnitt eine **Präzision (Precision) von 79,2 %** und eine **Trefferquote (Recall) von 68,5 %** erreichten (nur **7 von 20** Benchmarks übertrafen 80 % in beiden Metriken), was die Ergebnisse bei `Terminal-Bench 4.1` (**73 % Recall**) und `Harvey LAB` (**29 % Recall**) drückte.[14] Fidian wies außerdem darauf hin, dass fehlerhafte Verifizierer schwächere Modelle bei `DeepSWE 1.1` um bis zu **8 Plätze** nach oben verzerren können und es einer Best-of-n-Optimierung ermöglichen, scheinbare Zuwächse der Bestehensquote von über **+30 Prozentpunkten** zu verzeichnen, während die tatsächliche Leistung unverändert bleibt.[14]

## Offene Gewichte und API-Zugang für DeepSeek-V4.1-Flash

Entwickler können entweder die unter der MIT-Lizenz stehenden Gewichte `deepseek-ai/DeepSeek-V4.1-Flash-1214` von Hugging Face selbst hosten oder den gehosteten Endpunkt `deepseek-flash` über OpenAI-kompatible (`https://api.deepseek.com`) oder Anthropic-kompatible (`https://api.deepseek.com/anthropic`) Formate aufrufen.[4][5][6] Drittanbieter-Routing wird zudem auf OpenRouter sowohl für `deepseek/deepseek-v4.1-flash` als auch für den fixierten Snapshot `deepseek/deepseek-v4.1-flash-1017` angeboten.[12][13] Die Preisseite von DeepSeek führt `deepseek-flash` mit 1 Mio. Token Kontext, maximal 384.000 Ausgabetoken, JSON-Ausgabe, Tool-Aufrufen, Responses API und Bildverarbeitung (Vision) zu unveränderten Tarifen auf (ab 0,003 USD außerhalb der Spitzenzeiten / 0,006 USD zu Spitzenzeiten pro 1 Mio. Eingabetoken bei Cache-Treffern).[4]

## Einschränkungen bei der Evaluierung von DeepSeek-V4.1-Flash und unbestätigte Angaben

Die Benchmark-Tabelle von DeepSeek vom 14. Dezember 2026 gibt vom Unternehmen gemeldete Werte wieder, die an bestimmte Testumgebungen (Harnesses) oder Teilmengen gebunden sind, darunter die 82 Aufgaben umfassende Offline-Teilmenge von OSWorld V2.1 (ohne Internetzugang) und ein privater Mathematik-Aufgabensatz der Tsinghua-Universität.[2] DeepSeek merkte selbst an, dass 1214 zwar mit größeren Open-Source-Modellen mithalten kann, jedoch weiterhin ein Abstand zu führenden proprietären Modellen besteht.[1] Obwohl die `DeepSWE v1.1`-Bestenliste von Fireworks vom 16. Dezember eine unabhängige Debugging-Rangliste liefert, zeigt das Verifizierer-Audit von Fidian vom 6. Dezember, dass automatisierte Bewertungsfehler die Platzierungen bei Benchmarks für Spitzenagenten verschieben können.[10][14]

Die Nutzungszahlen von OpenRouter bilden den über OpenRouter geleiteten Datenverkehr ab und nicht den gesamten KI-Markt.[9] Mit Stand vom 26. Dezember 2026 sind unabhängige Reproduktionen der übrigen DeepSeek-Benchmarks vom 14. Dezember, Erfolgsquoten bei der Desktop-Automatisierung im Praxiseinsatz sowie unüberprüfte Behauptungen Dritter, die `1214` direkt mit `Claude Opus 5.6` vergleichen, noch unbestätigt.[2][3]

## Häufig gestellte Fragen

### Was hat sich mit dem Update auf DeepSeek-V4.1-Flash-1214 am 14. Dezember 2026 geändert?

DeepSeek ersetzte den Oktober-Checkpoint 1017 im Web, in der App und über die API durch DeepSeek-V4.1-Flash-1214. Dabei wurden die langfristige Computernutzung (Long-Horizon Computer Use) und parallele Tool-Aufrufe verbessert, während der API-Name deepseek-flash und die Preisgestaltung unverändert blieben. [1][2][4]

### Wie stark wurde DeepSeek V4.1 Flash 1017 Ende 2026 auf OpenRouter genutzt?

Gemessen am Tokenvolumen sehr stark. Der Bericht State of AI 2026 von OpenRouter zeigt, dass V4.1 Flash 1017 vom 1. Oktober bis 30. November 2026 das Tokenvolumen bei 29 von 37 Aufgaben anführte und 33 % der Token für Software-Implementierung verarbeitete, während auf Claude Opus 5.5 3,5 % der Token und 27 % der Ausgaben entfielen. [9][11]

### Welchen Platz belegte DeepSeek-V4.1-Flash-1214 auf der DeepSWE-v1.1-Bestenliste von Fireworks?

Platz eins von 26 Modellen. Im Update vom 16. Dezember 2026 erzielte 1214 einen Wert von 80,0 % (avg@3) bei 0,16 USD und 695 Sekunden pro Aufgabe und lag damit vor GPT-6.3 Astra (77,8 %, 6,98 USD) und Gemini 4 Carbon (76,4 %, 7,90 USD). [10]

### Sind Ergebnisse von Agenten-Benchmarks wie DeepSWE v1.1 vollständig fehlerfrei?

Nein. Die Prüfung von rund 50.000 Durchläufen über 20 Agenten-Benchmarks hinweg durch Fidian vom 6. Dezember 2026 ergab eine durchschnittliche Verifizierer-Genauigkeit von 79,2 % Präzision und 68,5 % Recall, wobei fehlerhafte Verifizierer schwächere Modelle bei DeepSWE 1.1 um bis zu 8 Plätze verschieben können. [14]

### Unter welcher Lizenz werden die Gewichte von DeepSeek-V4.1-Flash-1214 veröffentlicht?

Die offizielle Modellkarte auf Hugging Face für deepseek-ai/DeepSeek-V4.1-Flash-1214 gibt die MIT-Lizenz an. [5]

### Kann DeepSeek-V4.1-Flash-1214 einen Desktop-Computer eigenständig steuern?

Nein. Der Leitfaden zur Computernutzung von DeepSeek unterscheidet zwischen der Bildschirmanalyse und den Aktionsentscheidungen des Modells einerseits und einem externen Agenten-Framework sowie einem lokalen Ausführungsprogramm andererseits, das die Berechtigungen hält und die Desktop-Aktionen durchführt. [1][3]

## Zitierfähige Sätze

- Am 14. Dezember 2026 ersetzte DeepSeek DeepSeek-V4.1-Flash-1017 im Web, in der App und über die API durch DeepSeek-V4.1-Flash-1214, während der API-Name deepseek-flash und die Preisgestaltung unverändert blieben. [1][2][4][6]
- Der technische Bericht arXiv:2609.19969 führt 552 Mrd. Basis- plus 196 Mrd. Engram-Parameter auf (748 Mrd. insgesamt), und OpenRouter beschreibt eine asymmetrische CED-Aktivierung von 8 Mrd. Eingabe- und 16 Mrd. Ausgabeparametern. [7][12][13]
- Der Bericht State of AI 2026 von OpenRouter (3,13 Billiarden Token, Dez. 2025 bis Nov. 2026) ergab, dass DeepSeek V4.1 Flash 1017 vom 1. Oktober bis 30. November 2026 das Tokenvolumen bei 29 von 37 Aufgaben anführte und 33 % der Token für Software-Implementierung übernahm, gegenüber 3,5 % der Token und 27 % der Ausgaben für Claude Opus 5.5. [9][11]
- Auf der DeepSWE-v1.1-Bestenliste von Fireworks AI (aktualisiert am 16. Dezember 2026; 26 Modelle, avg@3) belegte DeepSeek V4.1 Flash (1214) mit 80,0 % (0,16 USD pro Aufgabe, 695 Sekunden) Platz 1 vor GPT-6.3 Astra mit 77,8 % (6,98 USD). [10]
- Das Verifizierer-Audit von Fidian vom 6. Dezember 2026 (~50.000 Durchläufe, 17 Modelle, 20 Benchmarks) berichtete, dass nur 7 von 20 Benchmarks sowohl bei der Präzision als auch beim Recall über 80 % lagen, und wies auf mögliche Rangaufwertungen von bis zu 8 Plätzen bei DeepSWE 1.1 hin. [14]
- Die Dokumentation zur Computernutzung von DeepSeek unterscheidet das Schlussfolgern des Modells vom externen Agenten-Framework und dem lokalen Ausführungsprogramm, das Desktop-Anwendungen bedient. [1][3]

## Zeitleiste

- 2026-02-06: Auf OpenRouter übertreffen autonome agentische API-Schlüssel beim Tokenvolumen an einem einzelnen Tag erstmals menschliche Nutzer (der Übergang erfolgt in der Woche ab dem 2. Februar). [9][11]
- 2026-09-10: DeepSeek veröffentlicht DeepSeek-V4.1-Flash als multimodales MoE-Modell unter der MIT-Lizenz. [1]
- 2026-09-17: DeepSeek reicht den technischen Bericht arXiv:2609.19969 ein, der 552 Mrd. Basis- plus 196 Mrd. Engram-Parameter sowie 1 Mio. Token Kontext beschreibt. [7]
- 2026-10-17: DeepSeek veröffentlicht den Checkpoint DeepSeek-V4.1-Flash-1017 auf Hugging Face und über die API. [1][2][13]
- 2026-12-03: Axel Labs demonstriert die Ausführung von DeepSeek-V4.1-Flash-1017 auf einer einzelnen RTX 4090 mit 24 GB sowie 468,1 GiB Server-RAM. [8]
- 2026-12-06: Fidian veröffentlicht eine Prüfung von rund 50.000 Durchläufen über 20 Agenten-Benchmarks hinweg und weist auf Bewertungsfehler bei Recall und Präzision einschließlich Rangverschiebungen bei DeepSWE 1.1 hin. [14]
- 2026-12-14: DeepSeek aktualisiert Web, App und die deepseek-flash-API bei unveränderten Preisen und verbesserter Computernutzung auf das MIT-lizenzierte DeepSeek-V4.1-Flash-1214. [1][2][5]
- 2026-12-16: Fireworks AI aktualisiert seine DeepSWE-v1.1-Bestenliste, auf der DeepSeek V4.1 Flash (1214) mit 80,0 % avg@3 (0,16 USD pro Aufgabe) Platz 1 belegt. [10]
- 2026-12-26: Dong-A Ilbo berichtet über die Ergebnisse des Berichts State of AI 2026 von OpenRouter und hebt das Wachstum agentischer Token sowie den Tokenanteil von 33 % von DeepSeek V4.1 Flash 1017 bei der Software-Implementierung hervor. [9][11]

## Quellen

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. veröffentlicht 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (geprüft 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. veröffentlicht 2026-12-14. https://api-docs.deepseek.com/updates/ (geprüft 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (geprüft 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (geprüft 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. veröffentlicht 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (geprüft 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (geprüft 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. veröffentlicht 2026-09-17. https://arxiv.org/html/2609.19969 (geprüft 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. veröffentlicht 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (geprüft 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (geprüft 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. veröffentlicht 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (geprüft 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. Dong-A Ilbo. veröffentlicht 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (geprüft 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (geprüft 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (geprüft 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. veröffentlicht 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (geprüft 2026-12-26; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "DeepSeek-V4.1-Flash." Version fad0f180, 2026-12-26. https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/de/wiki/deepseek-v4-1-flash](https://mimirwiki.com/de/wiki/deepseek-v4-1-flash)
