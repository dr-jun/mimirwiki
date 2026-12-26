---
title: "Tencent Hy4.1 Flash"
subtitle: "Multimodales 220B-MoE-Modell mit offenen Gewichten, 63,5B-Engram-Speicher und 1M-Kontext von Tencent Hunyuan"
canonical_url: https://mimirwiki.com/de/wiki/hy4-1-flash
language: de
page_class: entity
revision_sha256: bfa1de4817c1e0c62c5ac2883d3d055fa26efc486246b2b82a5d85764bf7b42a
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/de/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/de/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/de/wiki/hy4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hy4-1-flash
  ko: https://mimirwiki.com/ko/wiki/hy4-1-flash
  ja: https://mimirwiki.com/ja/wiki/hy4-1-flash
  zh: https://mimirwiki.com/zh/wiki/hy4-1-flash
  es: https://mimirwiki.com/es/wiki/hy4-1-flash
  fr: https://mimirwiki.com/fr/wiki/hy4-1-flash
  pt: https://mimirwiki.com/pt/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  it: https://mimirwiki.com/it/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/de/wiki/hy4-1-flash](https://mimirwiki.com/de/wiki/hy4-1-flash)

# Tencent Hy4.1 Flash

> Tencent Hy4.1 Flash (Hy4.1-flash) ist ein am 24. Dezember 2026 von Tencent Hunyuan veröffentlichtes multimodales Open-Weight-MoE-Modell für Büroaufgaben, Frontend-Entwicklung und Computernutzung. Es umfasst ca. 220 Mrd. Parameter (155,5 Mrd. Sprach-Backbone, 63,5 Mrd. Engram-Tabelle, 0,43 Mrd. ViT, 0,85 Mrd. DFly2.1-Drafter) mit ca. 12 Mrd. aktiven Parametern pro Token und 1.048.576 Token Kontext (max. 65.536 Ausgabe-Token auf OpenRouter). Die regulären API-Listenpreise auf OpenRouter betragen 0,07 $ (Input), 0,281 $ (Output) und 0,003 $ (Cached Read) pro 1 Mio. Token. Tencent meldet 74,9 % Erfolgsquote bei OSWorld 2.1 (+6,8 Punkte gegenüber Hy4 flash), was unabhängig noch unbestätigt ist. Unter der Tencent Hy License 1.0 (nicht Apache-2.0) benötigen MaaS-Anbieter ab 50 Mio. US$ Jahresumsatz oder 100 Mio. MAU eine Zusatzlizenz (außer intern).

Tencent Hy4.1 Flash (tencent/Hy4.1-flash) ist ein multimodales KI-Modell auf Basis einer Mixture-of-Experts-Architektur (MoE) mit offenen Gewichten (Open-Weight), das am 24. Dezember 2026 von Tencent Hunyuan veröffentlicht wurde. Es verarbeitet Text- und Bildeingaben zur Textausgabe und umfasst insgesamt rund 220 Milliarden Parameter (darunter 63,5 Mrd. Parameter im Engram-N-Gramm-Speicher), wovon etwa 12 Mrd. Parameter pro Token aktiv sind. Das Modell verfügt über ein Kontextfenster von 1 Million Token und steht unter der eigenen Lizenz Tencent Hy License, Version 1.0.

**Auch bekannt als:** Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash, 텐센트 Hy4.1 플래시

## Wichtige Fakten

- **Entwickler / Veröffentlichung:** Tencent Hunyuan; 24. Dezember 2026 [7]
- **Architektur:** 220 Mrd. MoE (155,5 Mrd. Backbone + 63,5 Mrd. Engram + 0,43 Mrd. ViT + 0,85 Mrd. DFly2.1); ca. 12 Mrd. aktiv [5]
- **Kontext / Max. Ausgabe:** 1 Mio. Token (1.048.576); max. 65.536 Ausgabe-Token (OpenRouter) [3]
- **API-Listenpreis (OpenRouter):** 0,07 $ Input / 0,281 $ Output / 0,003 $ Cached Read pro 1 Mio. Token (Stand 2026-12-26) [3]
- **Lizenz:** Tencent Hy License 1.0 (MaaS >50 Mio. $ Umsatz oder >100 Mio. MAU erfordert separate Lizenz) [6]

## Grunddaten

- **Modellname:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **Entwickler:** Tencent Hunyuan [4]
- **Veröffentlichungsdatum:** 24. Dezember 2026 [3]
- **Modalitäten:** Text- & Bildeingabe -> Textausgabe [5]
- **Parameteraufteilung:** 155,5 Mrd. MoE + 63,5 Mrd. Engram + 0,43 Mrd. ViT + 0,85 Mrd. DFly2.1 (ca. 220 Mrd. gesamt) [5]
- **Aktive Parameter:** 11,3 Mrd. Text + 0,43 Mrd. Vision (ca. 12 Mrd./Token; 16 von 512 gerouteten + 1 geteilter Experte) [5]
- **Kontextfenster:** 1.048.576 Token (vLLM-Anleitung testet 131.072 Token) [1]
- **API-Listenpreise:** 0,07 $ Input / 0,281 $ Output / 0,003 $ Cached Read pro 1 Mio. Token [3]
- **Offizielle Quantisierung:** BF16 & INT4 (tencent/Hy4.1-flash-INT4); AngelSlim-GGUF-Builds [8]
- **Lizenz:** Tencent Hy License, Version 1.0 (eigene Lizenz; nicht Apache-2.0) [6]

## Veröffentlichung, Modalitäten und Bereitstellungs-Ökosystem

Tencent Hunyuan veröffentlichte **Tencent Hy4.1 Flash** (`tencent/Hy4.1-flash`) am **24. Dezember 2026** als Aktualisierung des Vorgängermodells Hy4 flash für alltägliche Büro- und Textbearbeitung, Frontend-Entwicklung sowie Computer-Use-Aufgaben (Webnavigation, Ausfüllen von Formularen und Dateiverwaltung).[3][5][7][10] Es verarbeitet nativ Text- und Bildeingaben, gibt Text aus und ermöglicht das Ein- und Ausschalten von Reasoning-Schritten sowie Tool-Aufrufe (Tool Calling) und strukturierte Ausgaben (Structured Outputs).[3][5]

Neben den BF16- und offiziellen INT4-Gewichten (`tencent/Hy4.1-flash-INT4`) auf Hugging Face veröffentlichten Tencent und Entwickler aus der Community auch GGUF-Builds (`AngelSlim/Hy4.1-flash-GGUF`), eine **vLLM**-Bereitstellungsanleitung (Serving Recipe) sowie ein **SGLang**-Cookbook.[1][2][8][9]

## Architektur, Engram-Speicher und Anforderungen für den lokalen Betrieb

Laut den offiziellen Dateien `README.md` auf GitHub und `config.json` behält Hy4.1 Flash einen **Sprach-Backbone mit 42 Schichten** bei (1 dichte Feed-Forward-Schicht + 41 MoE-Schichten, Hidden Size 3.072, Vokabulargröße 120.832), die über Identity Hyper-Connections (`iHC`) verbunden sind.[5][10] Im Vergleich zu Hy4 nennt Tencent drei zentrale Designelemente: **hybride Attention** (komprimierte Sparse Attention mittels IndexPool im Wechsel von 1:3 mit Sliding-Window-Attention), **LatentMoE** (**16 aktive von 512 gerouteten Experten** plus 1 geteilter Experte) sowie **Engram-N-Gramm-Embeddings**, die über Multi-Head-Hash-Lookups abgerufen werden.[5]

| Komponente | Gemeldete Parameter | Rolle / Anmerkung |
| --- | --- | --- |
| **Sprach-Backbone (MoE)** | 155,5 Mrd. | 42 Schichten (1 dicht + 41 MoE); **11,3 Mrd. aktiv** pro Token [5] |
| **Engram-N-Gramm-Speicher** | 63,5 Mrd. | In der README-Einleitung auf 64 Mrd. gerundet; **ca. 127 GB große Tabellen** verbleiben in vLLM standardmäßig im Host-RAM [1][5] |
| **Vision-Encoder (ViT)** | 0,43 Mrd. | Adaptiert von `SigLIP2-So400m-Patch16-Res512` (aktiv bei Bildeingaben) [5] |
| **DFly2.1-Drafter** | 0,85 Mrd. | Integrierter 5-Schichten-Drafter für spekulatives Dekodieren unter Wiederverwendung von KV-Cache & Sparse-Indizes [5] |

Obwohl der Checkpoint ein Kontextfenster von **1.048.576 Token** unterstützt (`config.json` und OpenRouter), weist die **vLLM-Anleitung** darauf hin, dass `131.072` Token der längste im Bereitstellungsbeispiel getestete Kontext sind, dass **ein dediziertes Docker-Image `vllm/vllm-openai:hy41-flash`** benötigt wird (noch unterstützt kein veröffentlichtes vLLM-Wheel das Modell) und dass die **127 GB großen Engram-Tabellen** zusätzlich zum GPU-Speicher **standardmäßig im Host-RAM** liegen.[1][10] Für die lokale Quantisierung führt `AngelSlim/Hy4.1-flash-GGUF` die Varianten `Q4_K_M` (`156,79 GiB`, 6,05 bpw gesamt / 5,27 bpw ohne Engram), `SPARK-4Bit` (`151,3 GiB`), `SPARK-4Bit-Fast` (`148,6 GiB`), `Q3_K` (`144,70 GiB`) und `IQ2-AH` (`125,73 GiB`) auf.[9]

## API-Preise und vom Unternehmen gemeldete Benchmarks

Auf **OpenRouter** (geprüft am 26. Dezember 2026) entsprechen die regulären API-Listenpreise für `tencent/hy4.1-flash` denen von Hy4 flash: **0,07 $ pro 1 Mio. Eingabe-Token**, **0,281 $ pro 1 Mio. Ausgabe-Token** und **0,003 $ pro 1 Mio. zwischengespeicherte Lese-Token (Cached Input Read)** (wobei einzelne Anbieter zeitlich begrenzte Aktionsrabatte ausweisen, darunter Tencent Cloud mit `0,035 $ / 0,1405 $ / 0,0015 $` und DeepInfra mit `0,056 $ / 0,2248 $ / 0,0024 $`).[3][11] OpenRouter gibt ein Kontextfenster von `1.048.576` Token und bis zu **`65.536` Ausgabe-Token (Completion Tokens)** an.[3]

In der GitHub-Datei `README.md` **berichtet Tencent selbst**, das `WorkBuddy`-Harness in das Reinforcement Learning integriert und eine **Aufgabenerfolgsquote von `74,9 %` bei `OSWorld 2.1`** erreicht zu haben, was als Steigerung um **+6,8 Prozentpunkte** gegenüber Hy4 flash beschrieben wird.[5][11] Unabhängige Benchmark-Reproduktionen durch Dritte (wie Evaluierungen von Vals AI oder Artificial Analysis) wurden bislang noch nicht bestätigt.[11]

## Tencent Hy License, Version 1.0 (nicht Apache-2.0)

Hy4.1 Flash wird **nicht** unter der Apache-2.0- oder MIT-Lizenz veröffentlicht. Die zugehörige `LICENSE`-Datei stellt ausdrücklich klar, dass die **`Tencent Hy License, Version 1.0`** nicht die Apache License, Version 2.0 ist und weder von der Apache Software Foundation unterstützt wird noch mit ihr verbunden ist ("is not the Apache License, Version 2.0, and is not endorsed by or affiliated with the Apache Software Foundation.").[6]

Gemäß **Abschnitt 10 (Additional Commercial Terms / Zusätzliche kommerzielle Bedingungen)** müssen Betreiber eines **Model-as-a-Service-Geschäfts (MaaS)** (die Dritten Fernzugriff auf Inferenz oder Fine-Tuning gewähren, z. B. per API) eine **separate schriftliche Lizenz** von Tencent (`hy_partners@tencent.com`) einholen, bevor sie das Modell oder abgeleitete Werke nutzen oder weiter nutzen, sofern **einer** der folgenden Schwellenwerte erreicht wird:[6]

- **Umsatzschwelle (Abschn. 10.2(a)):** Der gesamte weltweite Bruttoumsatz übersteigt in einem beliebigen zusammenhängenden Zeitraum von 12 Monaten **50 Millionen US-Dollar** (oder den Gegenwert), unabhängig davon, ob dieser Umsatz durch das Modell erzielt wurde.[6]
- **Nutzerschwelle (Abschn. 10.2(b)):** Ein beliebiges vom Betreiber bereitgestelltes Produkt oder ein Dienst verzeichnet in einem Kalendermonat mehr als **100 Millionen monatlich aktive Nutzer (MAU)**.[6]

**Abschnitt 10.3 (Internal Use / Interne Nutzung)** nimmt die ausschließlich interne Nutzung aus, sofern weder das Modell noch abgeleitete Werke oder deren Ausgaben Dritten zugänglich gemacht werden.[6]

## Unbestätigte Angaben

Mit Stand vom 26. Dezember 2026 sind die folgenden Punkte in den zitierten Quellen noch unbestätigt:

- **Unabhängige Benchmarks:** Das Ergebnis bei `OSWorld 2.1` (`74,9 %`), die Angaben zur Frontend-Entwicklung sowie die Beschleunigungen durch DFly2.1 stammen ausschließlich aus Tencents eigenen Veröffentlichungsmaterialien; ein unabhängiger Leaderboard-Wert ist bislang nicht bestätigt.[5][11]
- **Genaue Server-Hardware für 1M-Kontext:** Während das Modell mit einem 1M-Kontext beworben wird, testet die veröffentlichte vLLM-Anleitung bis zu `131.072` Token; Speicher- und Latenzprofile bei vollem 1M-Kontext sind unbestätigt.[1]
- **Dauer der Aktionspreise:** Die Laufzeit der vorübergehenden Anbieter-Rabatte auf OpenRouter (50 % Rabatt bei Tencent Cloud, 20 % Rabatt bei DeepInfra) wird in der zitierten Übersicht nicht genannt.[3]

## Häufig gestellte Fragen

### Wird Tencent Hy4.1 Flash unter der Apache-2.0- oder MIT-Lizenz veröffentlicht?

Nein. Es nutzt die eigene Lizenz Tencent Hy License, Version 1.0, die ausdrücklich festhält, dass es sich nicht um Apache-2.0 handelt. Abschnitt 10 schreibt eine separate schriftliche Lizenz für MaaS-Anbieter vor, die einen weltweiten 12-Monats-Bruttoumsatz von 50 Millionen US-Dollar oder 100 Millionen monatlich aktive Nutzer überschreiten; ausgenommen ist die ausschließlich interne Nutzung (Abschnitt 10.3). [6]

### Wie viel kostet Tencent Hy4.1 Flash über die API?

Die regulären API-Listenpreise auf OpenRouter betragen unverändert zu Hy4 flash 0,07 $ pro Million Eingabe-Token, 0,281 $ pro Million Ausgabe-Token und 0,003 $ pro Million zwischengespeicherte Lese-Token (Cached Read). Einige Anbieter führten auf OpenRouter mit Stand vom 26. Dezember 2026 zeitlich begrenzte Aktionsrabatte auf. [3][11]

### Wie hoch sind Parameteranzahl und Kontextlänge von Hy4.1 Flash?

Es verfügt über rund 220 Milliarden Gesamtparameter (155,5 Mrd. MoE-Backbone, 63,5 Mrd. Engram-Speicher, 0,43 Mrd. ViT und 0,85 Mrd. DFly2.1-Drafter), wovon etwa 12 Mrd. pro Token aktiv sind (11,3 Mrd. Text + 0,43 Mrd. Vision). Es unterstützt ein Kontextfenster von 1 Million Token (1.048.576), wenngleich die veröffentlichte vLLM-Bereitstellungsanleitung 131.072 Token testet. [1][5][10]

### Welcher Hardware-Speicher wird benötigt, um Hy4.1 Flash lokal auszuführen?

In der Standardkonfiguration von vLLM verbleiben die 127 GB großen Engram-Tabellen getrennt vom GPU-Speicher im Host-RAM, und es wird ein spezielles Docker-Image (vllm/vllm-openai:hy41-flash) benötigt. GGUF-Builds aus der Community reichen von 125,73 GiB (IQ2-AH) bis 156,79 GiB (Q4_K_M). [1][9]

### Ist der Wert von 74,9 % bei OSWorld 2.1 unabhängig verifiziert?

Nein. Die Aufgabenerfolgsquote von 74,9 % bei OSWorld 2.1 (+6,8 Punkte gegenüber Hy4 flash) ist eine unternehmenseigene Angabe aus Tencents GitHub-README; unabhängige Benchmark-Auswertungen durch Dritte sind bislang nicht bestätigt. [5][11]

## Zitierfähige Sätze

- Tencent Hunyuan veröffentlichte Hy4.1 Flash (tencent/Hy4.1-flash) am 24. Dezember 2026 als multimodales Open-Weight-MoE-Modell (ca. 220 Mrd. gesamt: 155,5 Mrd. Backbone, 63,5 Mrd. Engram, 0,43 Mrd. ViT, 0,85 Mrd. DFly2.1; ca. 12 Mrd. aktiv pro Token) mit einem Kontext von 1.048.576 Token. [5][7][10]
- OpenRouter führt reguläre API-Preise von 0,07 $ für Input, 0,281 $ für Output und 0,003 $ für Cached Read pro 1 Mio. Token auf (max. 65.536 Ausgabe-Token), was den Preisen von Hy4 flash entspricht. [3][11]
- Tencent meldet selbst eine Aufgabenerfolgsquote von 74,9 % bei OSWorld 2.1 (+6,8 Prozentpunkte gegenüber Hy4 flash); eine unabhängige Reproduktion des Benchmarks ist noch nicht bestätigt. [5][11]
- Laut der vLLM-Anleitung erfordert Hy4.1 Flash das dedizierte Docker-Image vllm/vllm-openai:hy41-flash, wurde bis 131.072 Kontext-Token getestet und hält die 127 GB großen Engram-Tabellen standardmäßig im Host-RAM. [1]
- Die Tencent Hy License, Version 1.0 (nicht Apache-2.0) schreibt für MaaS-Unternehmen mit mehr als 50 Millionen US-Dollar weltweitem 12-Monats-Bruttoumsatz oder 100 Millionen MAU eine separate kommerzielle Lizenz vor, mit einer Ausnahme für die rein interne Nutzung. [6]

## Zeitleiste

- 2026-12-24: Tencent Hunyuan veröffentlichte das Open-Weight-Modell Hy4.1 Flash (BF16 und INT4) auf Hugging Face und GitHub unter der Tencent Hy License 1.0. [3][6][7][8]
- 2026-12-26: OpenRouter listete die regulären API-Tarife (0,07 $/0,281 $/0,003 $) und Bereitstellungsanleitungen bzw. Builds (vLLM, SGLang, AngelSlim GGUF) wurden veröffentlicht. [1][2][3][9]

## Quellen

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (geprüft 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (geprüft 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. veröffentlicht 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (geprüft 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub Repository). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (geprüft 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (geprüft 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (geprüft 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (Model Card). Hugging Face (Tencent). veröffentlicht 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (geprüft 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (Model Card). Hugging Face (Tencent). veröffentlicht 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (geprüft 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (Quantized GGUF Builds). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (geprüft 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (geprüft 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. veröffentlicht 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (geprüft 2026-12-26; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Tencent Hy4.1 Flash." Version bfa1de48, 2026-12-26. https://mimirwiki.com/de/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/de/wiki/hy4-1-flash](https://mimirwiki.com/de/wiki/hy4-1-flash)
