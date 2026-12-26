---
title: "Ling-3.3-flash"
subtitle: "MIT-lizenziertes natives multimodales MoE-Sprachmodell mit 560 Mrd. Parametern (25 Mrd. aktiv) von inclusionAI (Ant Group) und 1-Mio.-Token-Kontextfenster"
canonical_url: https://mimirwiki.com/de/wiki/ling-3-3-flash
language: de
page_class: entity
revision_sha256: 6f4d81743066ab0854d6c1d6a9ce1cf267a233a1576e697e513ce9693cb6f2fa
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/de/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/de/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/de/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/de/wiki/ling-3-3-flash](https://mimirwiki.com/de/wiki/ling-3-3-flash)

# Ling-3.3-flash

> Das am 24. Dezember 2026 unter der MIT-Lizenz veröffentlichte Ling-3.3-flash folgt auf Ling-3.2-flash (7. Dezember 2026) bei gleicher Parametergröße mit komprimierter spärlicher Aufmerksamkeit (Compressed Sparse Attention), einem 72-schichtigen MoE-Backbone (512 geroutete Experten, 8 aktiv) und optionalem spekulativem DSpark-Decoding. Laut Selbstauskunft der Modellkarte stiegen die Werte gegenüber Ling-3.2-flash deutlich beim Artificial Analysis Intelligence Index v5.1.1 (30 auf 41), Terminal-Bench-Science 0.1 (19,1 % auf 39,0 %), HLE Diamond (18,5 auf 37,1) und AutomationBench-AA (64,4 auf 78,7). Offizielle vLLM- und SGLang-Bereitstellungsrezepte decken H200-, B200-, B300- und GB300-GPUs ab.

Ling-3.3-flash ist ein natives multimodales Mixture-of-Experts-(MoE)-Sprachmodell mit offenen Gewichten (Open-Weight), das von inclusionAI (Ant Group) am 24. Dezember 2026 unter der MIT-Lizenz veröffentlicht wurde. Es umfasst 560 Mrd. Gesamtparameter (in der SGLang-Dokumentation mit ca. 564 Mrd. angegeben), von denen 25 Mrd. pro Token aktiv sind. Das Modell verarbeitet Text-, Bild- und Videoeingaben über ein Kontextfenster von 1.048.576 Token mit Block-FP8-Gewichten.

**Auch bekannt als:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## Wichtige Fakten

- **Entwickler & Lizenz:** inclusionAI (Ant Group), MIT-Lizenz [3]
- **Veröffentlichungsdatum:** 24. Dezember 2026 (17 Tage nach Ling-3.2-flash) [3]
- **Parameter:** 560 Mrd. gesamt (ca. 564 Mrd. laut SGLang), 25 Mrd. aktiv pro Token [5]
- **Kontext & Modalitäten:** 1.048.576 Token; Text-, Bild- und Videoeingabe [4]
- **Benchmark-Highlights der Modellkarte:** AAII v5.1.1: 41 (+11 ggü. 3.2-flash); AutomationBench-AA: 78,7 (Selbstauskunft) [5]
- **SGLang 4× GB300 DSpark-Gewinn:** 1,36-facher Streaming-Speedup im geom. Mittel (1K c=1: 124,9 auf 201,7 Tok/s) (Stand 2026-12-25) [2]

## Grunddaten

- **Modell-ID:** inclusionAI/Ling-3.3-flash [3]
- **Architektur:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **Backbone-Spezifikationen:** 72 Schichten, 512 Experten (8 aktiv), 1 geteilter Experte, Hidden Size 4.096 [4]
- **Vision-Encoder:** qwen3_moe_vit (27 Schichten, Hidden Size 1.152, Ausgang 4.608) [4]
- **Gewichtsformat:** FP8 (e4m3, 128×128 Blockgröße), ca. 567 GB Speicherbedarf [2]
- **Lizenz:** MIT [3]
- **Vorgänger:** inclusionAI/Ling-3.2-flash (7. Dezember 2026) [6]
- **Hugging-Face-Aktivität:** 1.283 Downloads, 293 Likes (Stand: 26. Dez. 2026) [3]

## Architektur und Parameterkonfiguration von Ling-3.3-flash

Am 24. Dezember 2026 auf Hugging Face unter der **MIT-Lizenz** veröffentlicht (`en`, `zh`, `image-text-to-text`), erscheint `inclusionAI/Ling-3.3-flash` nur 17 Tage nach `Ling-3.2-flash` (7. Dezember 2026) mit derselben nominalen Parametergröße.[3][6] Die Modellkarte nennt **560 Mrd. Gesamtparameter** und **25 Mrd. aktive Parameter pro Token**, während die Bereitstellungsdokumentation von SGLang vom 25. Dezember rund **564 Mrd. Gesamtparameter** und etwa **567 GB** Speicherplatzbedarf für die Gewichte angibt.[2][5]

Die offizielle `config.json` definiert `BailingMoeV3VLForConditionalGeneration` (`bailing_moe_v3_vl`) und kombiniert einen `bailing_hybrid`-Text-Backbone (**72 Schichten**, 4 initiale dichte Schichten, **Hidden Size 4.096**, **512 geroutete Experten** mit **8 aktiven pro Token** plus 1 geteilten Experten, Vokabulargröße **157.184** und **1.048.576 Token** Kontextfenster) mit einem `qwen3_moe_vit`-Vision-Encoder (**27 Schichten**, Hidden Size 1.152, Ausgangs-Hidden-Size 4.608).[4] Die Gewichte nutzen dynamisches **Block-FP8** (`e4m3`, `[128, 128]`-Blöcke), wobei visuelle Schichten, Embeddings, `lm_head` sowie ausgewählte Indexer- und Router-Projektionen unquantisiert bleiben.[4] Da der multimodale Prozessor (`BailingMM2Processor`) als benutzerdefinierter Code ausgeliefert wird, übergeben sowohl vLLM- als auch SGLang-Rezepte das Flag `--trust-remote-code`.[1][2]

## Selbstberichtete Benchmark-Verbesserungen gegenüber Ling-3.2-flash

Alle bis zum 26. Dezember 2026 veröffentlichten Genauigkeits- und Reasoning-Vergleiche stammen aus der offiziellen `Ling-3.3-flash`-Modellkarte (`README.md`) von inclusionAI und nicht von verifizierten unabhängigen Leaderboard-Seiten.[5]

| Benchmark (Selbstauskunft der Modellkarte) | Ling-3.2-flash | Ling-3.3-flash | Veränderung |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 Pkt. |
| Terminal-Bench-Science 0.1 | 19,1 % | **39,0 %** | +19,9 Pp. |
| HLE Diamond | 18,5 | **37,1** | +18,6 Pkt. |
| AutomationBench-AA | 64,4 | **78,7** | +14,3 Pkt. |
| GDP.pdf (alle Anforderungen erfüllt) | 24,8 % | **38,0 %** | +13,2 Pp. |
| AA-Omniscience Halluzinationsrate (niedriger ist besser) | 34,7 % | **20,8 %** | -40 % rel. |
| AA-Omniscience Genauigkeit | 31,8 % | **34,0 %** | +2,2 Pp. |

Die README-Datei verweist auf benutzerdefinierte Anpassungen der Testumgebung (Harness) bei einigen sekundären Evaluierungen der Modellkarte (beispielsweise die Verfeinerung von Bewertungskriterien oder Umgebungen bei Teilmengen von `SkillsBench` und `Toolathlon` sowie die Ausführung von `ProgramBench`, `SWE-Marathon v1.2` und `FrontierSWE v2` mit Claude Code).[5]

## Bereitstellungsrezepte für vLLM und SGLang sowie DSpark-Decoding

Beide großen Open-Source-Inferenz-Engines veröffentlichten unmittelbar nach dem Start dedizierte Bereitstellungsrezepte (Deployment Recipes).[1][2]

- **vLLM Recipes**: Ausgelegt auf **8× H200**-GPUs mit Tensor- und Expertenparallelität (Tensor + Expert Parallelism) unter `vllm` Nightly; unterstützt komprimierte spärliche Aufmerksamkeit (Compressed Sparse Attention), Block-FP8-Gewichte, Bild-/Videoeingaben, Prefix Caching, Chunked Prefill und optionales spekulatives DSpark-Decoding.[1]
- **SGLang Cookbook (aktualisiert am 25. Dezember 2026)**: Stellt das Docker-Image `lmsysorg/sglang:ling-3.3-flash` für NVIDIA-GPUs der Serien **GB300, B300, B200 und H200** bereit, einschließlich automatischer `ling3`-Reasoning- und Tool-Call-Parser, HiCache, Prefill/Decode-Disaggregation sowie optionalem spekulativem **DSpark**-Decoding über den separaten Entwurfs-Checkpoint (Draft Checkpoint) `inclusionAI/Ling-3.3-flash-dspark`.[2]

## SGLang-Durchsatz auf 4× GB300 (TP4) und GSM8K-Messungen

Die SGLang-Dokumentation vom 25. Dezember berichtet über Einzelknoten-Messungen (Single-Node) auf **4× NVIDIA GB300**-GPUs bei Tensorparallelität 4 (TP4), bei denen Standard-Decoding mit **DSpark** verglichen wurde (512 generierte Token, null zwischengespeicherte Eingabe-Token).[2]

| Eingabe-Token | Gleichzeitige Clients | Zielmodell (Ausgabe-Tok/s) | DSpark (Ausgabe-Tok/s) | Speedup |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124,9 | **201,7** | 1,61× |
| 1K | 8 | 729,1 | **925,5** | 1,27× |
| 1K | 16 | 1.163,4 | **1.438,0** | 1,24× |
| 1K | 32 | 1.776,0 | **2.105,6** | 1,19× |
| 8K | 1 | 122,1 | **204,4** | 1,67× |
| 8K | 4 | 365,4 | **495,7** | 1,36× |
| 32K | 1 | 103,0 | **151,6** | 1,47× |
| 32K | 4 | 236,6 | **279,5** | 1,18× |

Über diese acht Workloads hinweg erzielte DSpark im geometrischen Mittel eine **1,36-fache Beschleunigung (Speedup)**.[2] Bei GSM8K (Greedy Decoding, Thinking deaktiviert, 32 gleichzeitige Anfragen, Obergrenze 768 Token) erreichte das Standard-Decoding **1.275/1.319 (96,66 %)** und DSpark **1.273/1.319 (96,51 %)**.[2]

## Verifizierungsstatus und unbestätigte Angaben

Mit Stand vom 26. Dezember 2026 steht eine **unabhängige Verifizierung durch Drittanbieter-Leaderboards** (etwa auf Artificial Analysis selbst) für die zu `Ling-3.3-flash` gemeldeten Ergebnisse bei v5.1.1, `AutomationBench-AA`, `GDP.pdf`, `AA-Omniscience` und `HLE Diamond` noch aus; sämtliche Benchmarks der Modellkarte sind weiterhin Selbstauskünfte des Entwicklers.[5] Der Veröffentlichung lag weder eine begutachtete wissenschaftliche Arbeit (Peer-Reviewed Paper) noch eine URL zu einem eigenständigen technischen Bericht bei.[3][5]

Nutzer, die spekulatives DSpark-Decoding aktivieren möchten, müssen den Zugriff auf das separate Entwurfs-Repository `inclusionAI/Ling-3.3-flash-dspark` prüfen. Zudem weist SGLang ausdrücklich darauf hin, dass vom Standard abweichende Playground-Überschreibungen außerhalb der beiden verifizierten Einzelknoten-GB300-Rezepte nicht verifiziert sind.[2] Zu beachten ist außerdem, dass die `Ling-3.3-flash`-README 560 Mrd. Gesamtparameter angibt, während das SGLang-Cookbook die Parameterzahl auf rund 564 Mrd. rundet.[2][5]

## Häufig gestellte Fragen

### Wie lauten die Parameterzahlen und die Lizenz von Ling-3.3-flash?

Die Modellkarte nennt 560 Mrd. Gesamtparameter (die SGLang-Dokumentation gibt ca. 564 Mrd. an), wovon 25 Mrd. pro Token aktiv sind. Das Modell wurde am 24. Dezember 2026 unter der freizügigen MIT-Lizenz mit Block-FP8-Gewichten (ca. 567 GB auf der Festplatte) veröffentlicht. [2][3][5]

### Wie stark hat sich Ling-3.3-flash gegenüber Ling-3.2-flash verbessert?

Laut Selbstauskunft auf der Modellkarte des Entwicklers stieg Ling-3.3-flash beim Artificial Analysis Intelligence Index v5.1.1 von 30 auf 41, bei Terminal-Bench-Science 0.1 von 19,1 % auf 39,0 %, bei HLE Diamond von 18,5 auf 37,1, bei AutomationBench-AA von 64,4 auf 78,7 und bei GDP.pdf von 24,8 % auf 38,0 %, während die Halluzinationsrate bei AA-Omniscience von 34,7 % auf 20,8 % gesenkt wurde. Eine unabhängige Verifizierung steht noch aus. [5]

### Welche GPUs werden in den offiziellen vLLM- und SGLang-Rezepten unterstützt?

Das Nightly-Rezept von vLLM nutzt standardmäßig 8× H200 mit Tensor- und Expertenparallelität, während das SGLang-Cookbook vom 25. Dezember NVIDIA-GPUs der Modelle GB300, B300, B200 und H200 abdeckt (mit verifizierten Einzelknoten-Benchmarks auf 4× GB300 bei TP4). [1][2]

### Was ist DSpark bei Ling-3.3-flash?

DSpark ist eine optionale Konfiguration für spekulatives Decoding, die den separaten Entwurfs-Checkpoint inclusionAI/Ling-3.3-flash-dspark verwendet. Auf 4× GB300-GPUs maß SGLang im geometrischen Mittel über acht Workloads hinweg eine 1,36-fache Streaming-Beschleunigung bei nahezu identischer GSM8K-Genauigkeit (96,51 % gegenüber 96,66 %). [2]

### Kann Ling-3.3-flash Bilder und lange Videoeingaben verarbeiten?

Ja. Es handelt sich um ein natives multimodales Modell, das einen 27-schichtigen Vision-Encoder mit einem Kontextfenster von 1.048.576 Token kombiniert und Text-, Bild- sowie Videoeingaben unterstützt (wofür --trust-remote-code für den BailingMM2Processor erforderlich ist). [2][4][5]

## Zitierfähige Sätze

- inclusionAI (Ant Group) veröffentlichte Ling-3.3-flash am 24. Dezember 2026 unter der MIT-Lizenz für Text-, Bild- und Videoeingaben mit einem Kontextfenster von 1.048.576 Token. [3][4][5]
- Die config.json definiert einen 72-schichtigen bailing_hybrid-MoE-Backbone (512 Experten, 8 aktiv pro Token, Hidden Size 4.096) mit Block-FP8-Quantisierung (e4m3, 128×128) sowie einen 27-schichtigen qwen3_moe_vit-Vision-Encoder. [4]
- Die Modellkarte meldet in Selbstauskunft Verbesserungen gegenüber Ling-3.2-flash beim Artificial Analysis Intelligence Index v5.1.1 (30 auf 41), Terminal-Bench-Science 0.1 (19,1 % auf 39,0 %), HLE Diamond (18,5 auf 37,1), AutomationBench-AA (64,4 auf 78,7) und bei der AA-Omniscience-Halluzinationsrate (34,7 % auf 20,8 %). [5]
- Auf 4× NVIDIA GB300-GPUs mit TP4 erzielte spekulatives DSpark-Decoding laut SGLang im geometrischen Mittel über acht Workloads hinweg einen 1,36-fachen Streaming-Speedup (Anstieg von 124,9 auf 201,7 Ausgabe-Token/s bei 1K Eingabe und Parallelität 1). [2]
- vLLM Recipes bietet eine Nightly-Bereitstellungskonfiguration für 8× H200-GPUs mit Tensor- und Expertenparallelität, FP8, komprimierter spärlicher Aufmerksamkeit und optionalem DSpark-Decoding. [1]

## Zeitleiste

- 2026-12-07: inclusionAI veröffentlicht Ling-3.2-flash auf Hugging Face. [6]
- 2026-12-24: inclusionAI veröffentlicht Ling-3.3-flash auf Hugging Face unter der MIT-Lizenz mit 560 Mrd./25 Mrd. MoE-Spezifikationen und 1 Mio. Token Kontext. [3][4][5]
- 2026-12-25: SGLang aktualisiert sein Ling-3.3-flash-Cookbook um Durchsatzmessungen auf 4× GB300 (TP4) und GSM8K-Benchmarks sowie DSpark-Unterstützung. [2]

## Quellen

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (geprüft 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. veröffentlicht 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (geprüft 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). veröffentlicht 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (geprüft 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). veröffentlicht 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (geprüft 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). veröffentlicht 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (geprüft 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). veröffentlicht 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (geprüft 2026-12-26; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Ling-3.3-flash." Version 6f4d8174, 2026-12-26. https://mimirwiki.com/de/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/de/wiki/ling-3-3-flash](https://mimirwiki.com/de/wiki/ling-3-3-flash)
