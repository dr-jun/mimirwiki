---
title: "GLM-5.4"
subtitle: "Multimodales Open-Weight-Programmiermodell von Z.ai auf Loop-Transformer-Basis mit 1 Mio. Token Kontext"
canonical_url: https://mimirwiki.com/de/wiki/glm-5-4
language: de
page_class: entity
revision_sha256: c1f16e929b68ec3f45d2ebe1b5ecb20a24a4266d8f8787c4563c2d5b0c574808
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
alternates:
  md: https://mimirwiki.com/de/wiki/glm-5-4.md
  txt: https://mimirwiki.com/de/wiki/glm-5-4.txt
  json: https://mimirwiki.com/de/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/de/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/de/wiki/glm-5-4](https://mimirwiki.com/de/wiki/glm-5-4)

# GLM-5.4

> Nachdem GLM-5.4 bereits über Vercel AI Gateway (1. Dezember 2026), AutoClaw (3. Dezember) und Amazon Bedrock (4. Dezember) verfügbar war, wurden die offiziellen Modellgewichte sowie die eigenständige GLM-5.4-Lizenz am 23. Dezember 2026 auf Hugging Face (`zai-org/GLM-5.4`) veröffentlicht. Die Lizenz erlaubt die kostenlose kommerzielle Nutzung, mit der Ausnahme, dass MaaS-Anbieter, deren Gesamtumsatz (einschließlich verbundener Unternehmen) in zwölf aufeinanderfolgenden Monaten 1 Milliarde US-Dollar übersteigt, vorab eine Sicherheitsprüfung von Z.AI bestehen müssen. SGLang führt 60 verifizierte und 21 nicht verifizierte Konfigurationsrezepte auf.

GLM-5.4 ist ein multimodales Flaggschiff-Modell für Programmierung und mehrstufiges logisches Schließen (Reasoning), das von Z.ai auf Basis einer Loop-Transformer-Architektur (`glm_loop`) entwickelt wurde. Es verfügt über 78 eindeutige physische Sprachschichten, die pro Vorwärtsdurchlauf in 106 Schichtdurchläufen (`26 + 28×2 + 24`) ausgeführt werden, und unterstützt ein Kontextfenster von 1 Million Token sowie bis zu 128K Ausgabe-Token.

**Auch bekannt als:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## Wichtige Fakten

- **Entwickler & Gewichte:** Z.ai; Open Weights auf Hugging Face am 23. Dez. 2026 (Stand 2026-12-23) [8]
- **Loop-Schichtanzahl:** 78 eindeutige Schichten / 106 Durchläufe (26+28×2+24) [10]
- **Modellgröße (SGLang):** ~744 Mrd. Zielparameter (~754 Mrd. mit MTP), ~42 Mrd. aktiv [13]
- **Kontext & Ausgabe:** 1 Mio. Token Eingabe, max. 128K Ausgabe (mxfp8/bf16) [10]
- **Lizenzbedingung:** Sicherheitsprüfung für MaaS-Anbieter >1 Mrd. USD / 12 Mon. [11]

## Grunddaten

- **Entwickler:** Z.ai [9]
- **Architektur:** Loop Transformer (glm_loop, 78 eindeutig / 106 Durchläufe) [10]
- **Backbone-Größe:** ~744 Mrd. Ziel (~754 Mrd. inkl. MTP), ~42 Mrd. aktiv [13]
- **Gewichte veröffentlicht:** 2026-12-23T11:21:22Z (Hugging Face) (Stand 2026-12-23) [8]
- **Lizenz:** GLM-5.4 License (aktualisiert 2026-12-23T15:32:13Z) [8]
- **Kontext / max. Ausgabe:** 1 Mio. Token (1.048.576) / 128K Token [12]
- **Eingabemodalitäten:** Video, Bild, Text, Datei (Ausgabe: Text) [12]
- **Bedrock-Start:** 4. Dezember 2026 (nur CRIS) [3]
- **Bedrock-Preise:** Global 1,40 $/4,40 $; USA 1,54 $/4,84 $ pro 1 Mio. Token [3]

## Loop-Transformer-Architektur und Modalitäten von GLM-5.4

GLM-5.4 ist das erste Modell von Z.ai, das auf einer Loop-Transformer-Architektur aufbaut (`model_type: "glm_loop"`, Architektur `GlmLoopForConditionalGeneration`).[1][10] In der Datei `config.json` weist das Text-Backbone (`glm_loop_text`) den Wert `num_hidden_layers: 78` auf, bestehend aus **`loop_prelude_layers: 26`**, **`loop_layers: 28`** und **`loop_coda_layers: 24`** (`26 + 28 + 24 = 78` eindeutige physische Decoder-Schichten, was 78 Einträgen in `layer_types` und `mlp_layer_types` entspricht).[10] Mit **`loop_cycles: 2`** werden die mittleren 28 Schichten pro Vorwärtsdurchlauf zweimal durchlaufen, was in der Verarbeitungsreihenfolge **`26 + (28 × 2) + 24 = 106` Schichtausführungen** anstelle von 106 separaten Gewichtsschichten ergibt.[10] Zu den wichtigsten Konfigurationswerten gehören `dtype: "bfloat16"`, `hidden_size: 6144`, `num_attention_heads: 64`, `n_routed_experts: 256`, `num_experts_per_tok: 8`, `first_k_dense_replace: 3`, `loop_swa_window: 128`, `max_position_embeddings: 1048576` (1 Mio. Token), `num_nextn_predict_layers: 1`, `vocab_size: 154880` sowie `mxfp8`-Quantisierungsmetadaten (`fmt: "e4m3"`, `scale_fmt: "ue8m0"`, `weight_block_size: [1, 32]`); der Vision-Encoder (`glm_loop_vision`) verwendet `hidden_size: 1024`, `out_hidden_size: 6144` und `depth: 24`.[10]

Z.ai gibt in seiner Modellkarte (Model Card) und Dokumentation an, dass GLM-5.4 ein Intelligenzniveau erreicht, das mit Modellen im Bereich von **2 bis 3 Billionen Parametern (2T bis 3T)** vergleichbar ist; hierbei handelt es sich um eine Herstellerangabe ohne unabhängige Überprüfung durch Dritte.[9][12] Die API-Dokumentation von Z.ai nennt Video-, Bild-, Text- und Dateieingaben, Textausgabe, eine Kontextlänge von 1 Mio. Token, maximal 128K Ausgabe-Token sowie empfohlene Einstellungen von `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` und `thinking.clear_thinking: false`.[12]

## Offene Gewichte, Self-Hosting und Lizenz von GLM-5.4

Am **23. Dezember 2026** veröffentlichte Z.ai die offiziellen offenen Modellgewichte (Open Weights) von GLM-5.4 auf Hugging Face (`zai-org/GLM-5.4`). Dies markierte die Freigabe der Gewichte für ein Modell, das bereits Anfang Dezember über Cloud-APIs angeboten wurde, und nicht eine völlig neue Modelleinführung.[7][8] Die Commits-API des Repositorys verzeichnet den initialen Commit (`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`) um **`2026-12-23T11:21:22.000Z`** sowie einen `Update LICENSE`-Commit (`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`) um **`2026-12-23T15:32:13.000Z`**.[8] Die Modellkarte führt Unterstützung für lokales Serving über **SGLang**, **vLLM**, **TokenSpeed** und **Transformers** auf.[9]

Der Bereitstellungsleitfaden von SGLang beschreibt GLM-5.4 als ein multimodales LoopLM-MoE-Modell mit **~744 Mrd. Zielparametern** (**~754 Mrd.** einschließlich des einschichtigen NextN-MTP-Moduls auf der physischen Schicht 78), mit **~42 Mrd. physisch aktiven Parametern** (**~56 Mrd.** rechenäquivalenten aktiven Parametern über den erweiterten Durchlauf), Dual-Bank-MLA + DSA Sparse Attention und integriertem MTP.[13] Container-Images decken NVIDIA Blackwell und Hopper (`lmsysorg/sglang:glm-5.4`), AMD Instinct MI350X/MI355X (`lmsysorg/sglang-rocm:glm-5.4`), Google Cloud TPU7x (`lmsysorg/sglang-tpu:glm-5.4`) sowie T-HEAD Zhenwu M890/810E PPUs (`lmsysorg/sglang-ppu:glm-5.4`) ab.[13] Zu den von SGLang gemeldeten getesteten aktiven Kontextlängen gehören **991K** auf Blackwell MXFP8, native **1 Mio.** auf Blackwell NVFP4, **~256K bis 320K** auf 8x H200 FP8, bis zu **964K** (`fp8_e4m3` KV) bzw. **578K** (`bfloat16` KV-Pool) auf einem einzelnen Knoten mit Zhenwu M890 MXFP4-FP8, **1 Mio.** (`1.80M` `bfloat16` KV) auf zwei Knoten mit M890 FP8 PP3 sowie **100K bis 120K** Eingabe (`128K` `bfloat16` KV) auf 16x Zhenwu 810E W8A8 INT8.[13] Über **81 Konfigurationsrezepte auf 11 Hardware-Optionen** hinweg kennzeichnet SGLang **60 als verifiziert (Verified)** und **21 als nicht verifiziert (Not Verified)**; insbesondere die Rezepte für **`B200`, `GB200`, `H100`, `MI350X` und `MI355X` werden als Not Verified geführt**, sodass eine aufgeführte Image-Unterstützung keine abgeschlossene Verifizierung bedeutet.[13]

Die eigenständige **GLM-5.4-Lizenz** (GLM-5.4 License, `Copyright (c) 2026 Z.AI`, Kontakt `glmlicense@z.ai`) gewährt kostenlose Rechte zum Nutzen, Kopieren, Modifizieren, Zusammenführen, Veröffentlichen, Verteilen, Unterlizenzieren, Verkaufen, Bereitstellen, Fine-Tuning und Erstellen abgeleiteter Werke, sofern Urheberrechts- und Genehmigungshinweise beibehalten und geltende Gesetze eingehalten werden (Bereitstellung "AS IS", ohne Gewährleistung).[11] Gemäß **Klausel 2 (Clause 2)** bezeichnet **"Model as a Service" (MaaS)** die Gewährung des Zugriffs für Dritte auf Sprachmodell-Inferenz oder Fine-Tuning (etwa über eine API), die eine wesentliche Kontrolle über Eingaben, Parameter oder Trainingsdaten ermöglicht. Ausdrücklich ausgeschlossen sind **(a)** Endnutzerprodukte, bei denen Modellfunktionen ausschließlich in spezifische Funktionen oder Umgebungen eingebettet sind, und **(b)** die bloße Weiterleitung von Anfragen an Modelle, die von Dritten gehostet werden.[11] Betreibt der **Lizenznehmer oder eines seiner verbundenen Unternehmen** ein MaaS-Geschäft **und übersteigt der Gesamtumsatz des Lizenznehmers und seiner verbundenen Unternehmen 1 Milliarde US-Dollar** (oder den Gegenwert) innerhalb eines beliebigen Zeitraums von **12 aufeinanderfolgenden Monaten**, **muss der Lizenznehmer eine Sicherheitsprüfung von Z.AI bestehen, bevor er die Software oder abgeleitete Werke für kommerzielle Zwecke nutzt**, wobei Umfang und Methode der Prüfung "von Z.AI nach billigem Ermessen festgelegt" ("reasonably determined by Z.AI") werden.[11]

## Verfügbarkeit von GLM-5.4 auf Amazon Bedrock: GA am 4. Dez. vs. Leitfaden am 18. Dez.

Zwei unterschiedliche AWS-Veröffentlichungsdaten im Dezember 2026 markieren die Einführung von GLM 5.4 auf Amazon Bedrock: AWS kündigte am **4. Dezember 2026** die allgemeine Verfügbarkeit (General Availability, GA) für berechtigte Unternehmenskunden an und veröffentlichte am **18. Dezember 2026** seinen praxisorientierten Implementierungsleitfaden für Konsole, Python-API und OpenCode.[1][2][3]

Bedrock unterstützt für GLM 5.4 **keine** regionsinterne On-Demand-Inferenz. Aufrufer müssen eines von zwei Profilen für regionsübergreifende Inferenz (Cross-Region Inference, CRIS) verwenden:[2][3]

| Inferenzprofil | Modell-ID | Routing-Umfang | Eingabe / Ausgabe (pro 1 Mio. Token) | Cache-Lesen / -Schreiben (30 Min.) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | Unterstützte kommerzielle AWS-Regionen weltweit | 1,40 $ / 4,40 $ | 0,26 $ / 1,75 $ [2][3] |
| US geographic CRIS | `us.zai.glm-5.4` | Beschränkt auf unterstützte US-amerikanische AWS-Regionen | 1,54 $ / 4,84 $ | 0,286 $ / 1,925 $ [2][3] |

Zu den unterstützten Bedrock-Funktionen auf `bedrock-runtime` gehören Antwort-Streaming, implizites und explizites Prompt-Caching (Responses- und Chat-Completions-APIs), Guardrails, Modellevaluierung, Prompt-Management, Flows und Agents.[3] Der Zugriff ist auf berechtigte Kunden beschränkt; AWS weist interessierte Teams an, sich an ihr Account-Team zu wenden.[3] Zu beachten ist, dass die Modellkarte von AWS Bedrock mit Stand vom 24. Dezember 2026 noch ihren früheren Übergangshinweis anzeigte, wonach die Lizenz von GLM 5.3 gilt, bis eine Lizenz für GLM 5.4 auf Hugging Face veröffentlicht wird, obwohl Z.ai die eigenständige GLM-5.4-Lizenz bereits am 23. Dezember 2026 auf Hugging Face bereitgestellt hatte.[3][11]

## Verfügbarkeit von GLM-5.4 über Z.ai, Vercel und Programmierwerkzeuge

Vor den Veröffentlichungen auf Bedrock und als Open Weights wurde GLM-5.4 am 1. Dezember 2026 auf Vercel AI Gateway eingeführt (`zai/glm-5.4`, mit Routing-Option für Zero Data Retention) und startete am 3. Dezember 2026 in AutoClaw, wobei Z.ai die native Bildeingabe zum Auslesen von Screenshots oder Berichten sowie das Laden vollständiger Projektdokumentationen in das 1-Million-Token-Kontextfenster hervorhob.[5][7] Darüber hinaus stellt Z.ai über ZCode eine eigene Dokumentation für agentisches Programmieren (Agentic Coding) mit GLM-5.4 bereit.[6] AWS hebt erweiterte Programmierszenarien hervor, darunter die Entwicklung von Spielen, die Erstellung von Videos sowie der Entwurf von 3D- und mechanischen Modellen.[1]

## Unbestätigte Angaben zu GLM-5.4

Mit Stand vom 24. Dezember 2026 liegen weder eine unabhängige Überprüfung der Behauptung von Z.ai durch Dritte, dass GLM-5.4 mit Modellen von 2 bis 3 Billionen Parametern mithalten könne, noch unabhängige Benchmarks zu Durchsatz und Gesamtkosten beim Self-Hosting oder Messungen der realen Bedrock-Latenz pro Region vor.[2][3][9][12] Von den 81 Hardware-Rezepten bei SGLang sind weiterhin 21 als **nicht verifiziert (Not Verified)** eingestuft (dies betrifft `B200`, `GB200`, `H100`, `MI350X` und `MI355X`).[13] Die GLM-5.4-Lizenz nennt keine konkreten Bewertungskriterien oder Zeitpläne für die von Z.AI geforderte Sicherheitsprüfung bei MaaS-Betreibern mit einem Zwölfmonatsumsatz von über 1 Milliarde US-Dollar, und die Modellkarte von AWS Bedrock hatte ihren vorläufigen Hinweis auf die Lizenz von GLM 5.3 nach der Veröffentlichung auf Hugging Face am 23. Dezember noch nicht aktualisiert.[3][11]

## Häufig gestellte Fragen

### Wann wurden die offenen Gewichte von GLM-5.4 auf Hugging Face veröffentlicht?

Z.ai registrierte den initialen Commit von GLM-5.4 auf Hugging Face (`zai-org/GLM-5.4`) am 23. Dezember 2026 um 11:21:22 UTC und aktualisierte die eigenständige LICENSE-Datei um 15:32:13 UTC. Der Cloud-API-Zugang über Vercel AI Gateway (1. Dezember) und Amazon Bedrock (4. Dezember) ging der Veröffentlichung der offenen Gewichte voraus. [1][7][8]

### Wie viele Schichten hat GLM-5.4 tatsächlich in der config.json?

GLM-5.4 verfügt über 78 eindeutige physische Decoder-Schichten (`loop_prelude_layers: 26`, `loop_layers: 28`, `loop_coda_layers: 24`). Da die mittleren 28 Schichten zweimal durchlaufen werden (`loop_cycles: 2`), führt jeder Vorwärtsdurchlauf in der Verarbeitungsreihenfolge 106 Schichtdurchläufe aus (`26 + 28×2 + 24 = 106`). [10]

### Wer muss gemäß der GLM-5.4-Lizenz die Sicherheitsprüfung von Z.AI bestehen?

Gemäß Klausel 2 (Clause 2) muss ein Lizenznehmer vor der kommerziellen Nutzung eine Sicherheitsprüfung von Z.AI bestehen, wenn er oder ein verbundenes Unternehmen ein Model-as-a-Service-Geschäft (MaaS) betreibt, das Dritten wesentliche Kontrolle über Eingaben, Parameter oder Trainingsdaten einräumt, und der Gesamtumsatz des Lizenznehmers und seiner verbundenen Unternehmen in zwölf aufeinanderfolgenden Monaten 1 Milliarde US-Dollar übersteigt. Eingebettete Endnutzerprodukte und einfache Weiterleitungen sind davon ausgenommen. [11]

### Welche Hardware-Rezepte sind im SGLang-Leitfaden zu GLM-5.4 noch nicht verifiziert?

Von 81 Rezepten über 11 Hardware-Optionen hinweg führt SGLang 60 als verifiziert (Verified) und 21 als nicht verifiziert (Not Verified) auf. Die Gruppe der nicht verifizierten Rezepte umfasst B200, GB200, H100, MI350X und MI355X. [13]

### Wie unterscheiden sich das globale und das US-Inferenzprofil auf Bedrock?

Das globale Profil (`global.zai.glm-5.4`) leitet Anfragen an unterstützte kommerzielle AWS-Regionen weltweit zu einem Preis von 1,40 $/4,40 $ pro 1 Mio. Eingabe-/Ausgabe-Token weiter. Das US-Profil (`us.zai.glm-5.4`) beschränkt die Inferenz auf unterstützte US-amerikanische AWS-Regionen zu 1,54 $/4,84 $ pro 1 Mio. Token. Regionsinterne On-Demand-Inferenz wird nicht unterstützt. [2][3]

### Warum erwähnt die Modellkarte von AWS Bedrock noch die Lizenz von GLM 5.3?

Mit Stand vom 24. Dezember 2026 zeigte die Modellkarte von AWS Bedrock noch einen früheren Übergangshinweis an, dem zufolge die Lizenz von GLM 5.3 gilt, bis die Lizenz von GLM 5.4 auf Hugging Face erscheint, obwohl Z.ai die eigenständige GLM-5.4-Lizenz bereits am 23. Dezember 2026 auf Hugging Face veröffentlicht hatte. [3][11]

## Zitierfähige Sätze

- Z.ai veröffentlichte die offiziellen offenen Gewichte von GLM-5.4 am 23. Dezember 2026 um 11:21:22 UTC auf Hugging Face (zai-org/GLM-5.4) und aktualisierte die zugehörige LICENSE-Datei um 15:32:13 UTC. [8]
- Die Datei config.json von GLM-5.4 definiert 78 eindeutige physische Schichten (26 Prelude + 28 Loop + 24 Coda) sowie loop_cycles 2, was zu 106 Schichtausführungen pro Vorwärtsdurchlauf führt. [10]
- Z.ai behauptet, dass GLM-5.4 eine mit Modellen von 2 bis 3 Billionen Parametern vergleichbare Intelligenz erreicht, wobei keine unabhängige Überprüfung dieser Angabe angeführt wird. [9][12]
- SGLang beschreibt GLM-5.4 mit ~744 Mrd. Zielparametern (~754 Mrd. einschließlich einschichtigem NextN-MTP) und ~42 Mrd. physisch aktiven Parametern und listet 60 verifizierte sowie 21 nicht verifizierte Rezepte auf (nicht verifiziert: B200, GB200, H100, MI350X, MI355X). [13]
- Gemäß Klausel 2 der GLM-5.4-Lizenz müssen MaaS-Anbieter, deren Gesamtumsatz einschließlich verbundener Unternehmen in zwölf aufeinanderfolgenden Monaten 1 Milliarde US-Dollar übersteigt, vor einer kommerziellen Nutzung die Sicherheitsprüfung von Z.AI bestehen. [11]
- Amazon Bedrock stellte GLM 5.4 am 4. Dezember 2026 für berechtigte Kunden ausschließlich über globale (1,40 $/4,40 $ pro 1 Mio.) und US-amerikanische (1,54 $/4,84 $) regionsübergreifende Inferenzprofile allgemein zur Verfügung. [1][2][3]
- Mit Stand vom 24. Dezember 2026 hatte die Modellkarte von AWS Bedrock ihren vorläufigen Hinweis auf die Lizenz von GLM 5.3 trotz der Lizenzveröffentlichung auf Hugging Face am 23. Dezember noch nicht aktualisiert. [3][11]
- Bereits Anfang Dezember 2026 startete GLM-5.4 auf Vercel AI Gateway (1. Dez.) und in AutoClaw (3. Dez.). [5][7]

## Zeitleiste

- 2026-12-01: Vercel kündigte die Verfügbarkeit von GLM 5.4 auf Vercel AI Gateway an. [7]
- 2026-12-03: Das AutoClaw-Team von Z.ai gab die Bereitstellung von GLM-5.4 in AutoClaw mit nativer Bildverarbeitung und 1 Mio. Token Kontext bekannt. [5]
- 2026-12-04: GLM 5.4 wurde auf Amazon Bedrock allgemein verfügbar (für berechtigte Unternehmenskunden). [1][3]
- 2026-12-06: 9to5Amazon fasste die Bedrock-Preise (1,40 $/4,40 $ Global), die Regionsunterstützung und die Modell-IDs zusammen. [4]
- 2026-12-18: Der AWS Machine Learning Blog veröffentlichte einen Implementierungsleitfaden mit Unterscheidung zwischen globalen und US-amerikanischen Profilen für regionsübergreifende Inferenz. [2]
- 2026-12-23: Z.ai veröffentlichte die offiziellen GLM-5.4-Gewichte (11:21:22 UTC) und aktualisierte die eigenständige GLM-5.4-Lizenz (15:32:13 UTC) auf Hugging Face. [8][11]

## Quellen

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). veröffentlicht 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (geprüft 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. veröffentlicht 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (geprüft 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. veröffentlicht 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (geprüft 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. veröffentlicht 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (geprüft 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). veröffentlicht 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (geprüft 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (geprüft 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. veröffentlicht 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (geprüft 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. veröffentlicht 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (geprüft 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. veröffentlicht 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (geprüft 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. veröffentlicht 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (geprüft 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. veröffentlicht 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (geprüft 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (geprüft 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (geprüft 2026-12-24; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "GLM-5.4." Version c1f16e92, 2026-12-24. https://mimirwiki.com/de/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/de/wiki/glm-5-4](https://mimirwiki.com/de/wiki/glm-5-4)
