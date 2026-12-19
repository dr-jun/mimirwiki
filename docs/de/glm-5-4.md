---
title: "GLM-5.4"
subtitle: "Multimodales Coding-Modell von Z.ai mit Loop Transformer im Maßstab von 750 Mrd. Parametern, nun auf Amazon Bedrock verfügbar"
canonical_url: https://mimirwiki.com/de/wiki/glm-5-4
language: de
page_class: entity
revision_sha256: 5d4aaa03b174749416392896b6447f9fb49a63aca77e67463889bc00b9f52a14
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Nach den Rollouts Anfang Dezember bei ZCode, AutoClaw und Vercel AI Gateway machte AWS GLM 5.4 am 4. Dezember 2026 für berechtigte Unternehmenskunden auf Amazon Bedrock allgemein verfügbar (General Availability) und veröffentlichte am 18. Dezember 2026 einen ausführlichen Implementierungsbeitrag. Auf Bedrock läuft GLM 5.4 ausschließlich über regionsübergreifende Inferenzprofile: Global (`global.zai.glm-5.4`, 1,40 $ / 4,40 $ pro 1 Mio. Input-/Output-Token) und US-geografisch (`us.zai.glm-5.4`, 1,54 $ / 4,84 $). Die tatsächliche Latenz je Region und Vergleiche der Kosten für Self-Hosting sind weiterhin nicht bestätigt.

GLM-5.4 ist ein Flaggschiff-Modell von Z.ai für multimodales Coding und mehrstufiges Schlussfolgern. Es basiert auf einer Loop-Transformer-Architektur, die 28 Schichten des GLM-5-Basismodells in zwei Iterationen durchläuft, im Maßstab von 750 Mrd. Parametern. Das Modell unterstützt ein Kontextfenster von 1 Mio. Token und bis zu 128K Ausgabe-Token.

**Auch bekannt als:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## Wichtige Fakten

- **Entwickler und Architektur:** Z.ai; Loop Transformer (28 GLM-5-Schichten x 2, Maßstab 750 Mrd.) [3]
- **Kontext und Ausgabe:** 1 Mio. Token Eingabe, maximal 128K Ausgabe; Eingabe als Text, Bild und Video [3]
- **Bedrock-GA-Datum:** 4. Dezember 2026 (AWS-Leitfaden veröffentlicht am 18. Dezember 2026) [1]
- **Bedrock-Inferenzprofile:** Nur Global (global.zai.glm-5.4) und US (us.zai.glm-5.4) [3]
- **Standardpreise auf Bedrock:** Global 1,40 $ / 4,40 $; US 1,54 $ / 4,84 $ pro 1 Mio. Token [3]

## Grunddaten

- **Entwickler:** Z.ai [1]
- **Architektur:** Loop Transformer (Maßstab 750 Mrd. Parameter) [1]
- **Kontext / maximale Ausgabe:** 1 Mio. Token / 128K Token [3]
- **Eingabemodalitäten:** Text, Bild, Video (Ausgabe: Text) [3]
- **Aufwand für Schlussfolgerungen:** low, high, max (Standard: max) [3]
- **Bedrock-Start:** 4. Dezember 2026 (berechtigte Kunden) [3]
- **Bedrock-Endpunkt:** bedrock-runtime (nur regionsübergreifende Inferenz) [3]
- **Aktualisierung des Bedrock-Leitfadens:** 18. Dezember 2026 [2]

## Loop-Transformer-Architektur und Modalitäten

GLM-5.4 ist das erste Modell von Z.ai, das auf einer Loop-Transformer-Architektur aufbaut. Es durchläuft pro Vorwärtsdurchlauf 28 Schichten des GLM-5-Basismodells in zwei Iterationen, im Maßstab von 750 Mrd. Parametern, ohne zusätzliche Parameter.[1][3] Z.ai gibt an, dass die Intelligenz mit Modellen von 2 bis 3 Bio. Parametern vergleichbar ist. Hinzu kommen ein Kontextfenster von 1 Mio. Token, bis zu 128K Ausgabe-Token und ein konfigurierbarer Aufwand für Schlussfolgerungen (`low`, `high` oder `max`, Standard ist `max`).[1][3]

Auf Amazon Bedrock akzeptiert GLM 5.4 Text-, Bild- und Videoeingaben und erzeugt Textausgaben. Unterstützt werden die Responses-, Chat-Completions-, Converse- und Invoke-APIs auf `bedrock-runtime`.[3] Laut AWS-Dokumentation gilt bis zur Veröffentlichung einer eigenen GLM-5.4-Lizenz auf Hugging Face die Lizenz von GLM 5.3.[3]

## Verfügbarkeit auf Amazon Bedrock: GA am 4. Dezember gegenüber Leitfaden am 18. Dezember

Zwei verschiedene Veröffentlichungstermine im Dezember 2026 markieren den Rollout von GLM 5.4 auf Amazon Bedrock. AWS kündigte die allgemeine Verfügbarkeit für berechtigte Unternehmenskunden am **4. Dezember 2026** an und veröffentlichte am **18. Dezember 2026** den praxisnahen Implementierungsleitfaden für Konsole, Python-API und OpenCode.[1][2][3]

Entscheidend ist, dass Bedrock für GLM 5.4 **keine** regionsinterne On-Demand-Inferenz unterstützt. Aufrufer müssen eines von zwei regionsübergreifenden Inferenzprofilen (Cross-Region Inference, CRIS) verwenden:[2][3]

| Inferenzprofil | Modell-ID | Routing-Umfang | Eingabe / Ausgabe (pro 1 Mio. Token) | Cache-Lesen / -Schreiben (30 Min.) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | Unterstützte kommerzielle AWS-Regionen weltweit | 1,40 $ / 4,40 $ | 0,26 $ / 1,75 $ [2][3] |
| US-geografisches CRIS | `us.zai.glm-5.4` | Beschränkt auf unterstützte US-AWS-Regionen | 1,54 $ / 4,84 $ | 0,286 $ / 1,925 $ [2][3] |

Unterstützte Bedrock-Funktionen auf `bedrock-runtime` umfassen Response-Streaming, implizites und explizites Prompt-Caching (Responses- und Chat-Completions-API), Guardrails, Modellevaluierung, Prompt-Management, Flows und Agents.[3] Der Zugang ist auf berechtigte Kunden beschränkt. AWS fordert interessierte Teams auf, sich an ihren Account Team zu wenden.[3]

## Verfügbarkeit bei Z.ai, Vercel und Coding-Tools

Vor dem Bedrock-Start wurde GLM-5.4 am 1. Dezember 2026 im Vercel AI Gateway eingeführt und am 3. Dezember 2026 in AutoClaw gestartet. Z.ai hob dabei die native Bildeingabe hervor, etwa zum Lesen von Screenshots oder Berichten, sowie das Laden vollständiger Projektdokumentation in das Kontextfenster von 1 Mio. Token.[6][8] Z.ai stellt außerdem eine eigene Dokumentation für agentisches Coding mit GLM-5.4 über ZCode bereit.[7] AWS hebt erweiterte Coding-Szenarien hervor, darunter das Entwickeln von Spielen, das Erstellen von Videos sowie das Entwerfen von 3D- und Maschinenmodellen.[1]

## Nicht bestätigte Punkte

Die geprüften AWS-Ankündigungen und die Modellkarte veröffentlichen keine praxisnahen Latenzmessungen je Region, keine vollständigen Kriterien für die Berechtigung von Kunden und keinen Vergleich der Gesamtkosten mit einem Self-Hosting-Betrieb.[2][3] Zudem vermerkt die Modellkarte von AWS, dass bis Dezember 2026 keine eigenständige Lizenzdatei für GLM 5.4 auf Hugging Face veröffentlicht war.[3]

## Häufig gestellte Fragen

### Wann startete GLM 5.4 auf Amazon Bedrock, und wann erschien der Leitfaden im AWS-Blog?

Die allgemeine Verfügbarkeit auf Amazon Bedrock begann am 4. Dezember 2026 (vermerkt in den AWS-Neuigkeiten What's New und auf der Modellkarte von Bedrock). Der Implementierungsleitfaden im AWS Machine Learning Blog wurde am 18. Dezember 2026 veröffentlicht. [1][2][3]

### Worin unterscheiden sich die Global- und US-Inferenzprofile auf Bedrock?

Global (`global.zai.glm-5.4`) leitet Anfragen an unterstützte kommerzielle AWS-Regionen weltweit weiter und kostet 1,40 $ / 4,40 $ pro 1 Mio. Eingabe-/Ausgabe-Token. US (`us.zai.glm-5.4`) hält die Inferenz innerhalb unterstützter US-AWS-Regionen und kostet 1,54 $ / 4,84 $ pro 1 Mio. Token. Regionsinterne On-Demand-Inferenz wird nicht unterstützt. [2][3]

### Welche Modellgröße und welches Kontextfenster hat GLM 5.4?

AWS beschreibt GLM 5.4 als Loop Transformer, der 28 GLM-5-Schichten in zwei Iterationen im Maßstab von 750 Mrd. Parametern durchläuft. Das Kontextfenster umfasst 1 Mio. Token, die Ausgabe bis zu 128K Token. [1][3]

### Welche Lizenz gilt derzeit auf Amazon Bedrock?

Die Modellkarte von Bedrock vermerkt, dass bis zur Veröffentlichung der GLM-5.4-Lizenz auf Hugging Face die Lizenz von GLM 5.3 gilt. [3]

## Zitierfähige Sätze

- GLM-5.4 ist das erste Loop-Transformer-Modell von Z.ai. Es nutzt 28 Schichten des GLM-5-Basismodells in zwei Iterationen im Maßstab von 750 Mrd. Parametern, mit einem Kontextfenster von 1 Mio. Token und maximal 128K Ausgabe-Token. [1][3]
- Amazon Bedrock machte GLM 5.4 am 4. Dezember 2026 für berechtigte Kunden allgemein verfügbar. AWS veröffentlichte am 18. Dezember 2026 einen Implementierungsleitfaden für Konsole, Python und OpenCode. [1][2][3]
- Bedrock unterstützt GLM 5.4 ausschließlich über regionsübergreifende Inferenzprofile: global.zai.glm-5.4 (kommerzielle Regionen weltweit) und us.zai.glm-5.4 (nur US-Regionen). [2][3]
- Die Standardpreise auf Bedrock betragen 1,40 $ Eingabe / 4,40 $ Ausgabe pro 1 Mio. Token beim Global-CRIS-Profil und 1,54 $ / 4,84 $ beim US-CRIS-Profil. [3]
- Laut Modellkarte von Bedrock gilt die Lizenz von GLM 5.3, bis eine Lizenz für GLM 5.4 auf Hugging Face veröffentlicht wird. [3]
- Anfang Dezember 2026 wurde GLM-5.4 im Vercel AI Gateway (1. Dezember) und in AutoClaw (3. Dezember) eingeführt. [6][8]

## Zeitleiste

- 2026-12-01: Vercel kündigte die Verfügbarkeit von GLM 5.4 im Vercel AI Gateway an. [8]
- 2026-12-03: Das AutoClaw-Team von Z.ai kündigte GLM-5.4 in AutoClaw mit nativer Bildeingabe und 1 Mio. Token Kontext an. [6]
- 2026-12-04: GLM 5.4 wurde auf Amazon Bedrock für berechtigte Unternehmenskunden allgemein verfügbar. [1][3]
- 2026-12-06: 9to5Amazon fasste die Bedrock-Preise (1,40 $ / 4,40 $ Global), die Regionsunterstützung und die Modell-IDs zusammen. [5]
- 2026-12-18: Der AWS Machine Learning Blog veröffentlichte einen Implementierungsleitfaden, der zwischen den regionsübergreifenden Inferenzprofilen Global und US unterscheidet. [2]

## Quellen

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). veröffentlicht 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (geprüft 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. veröffentlicht 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (geprüft 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. veröffentlicht 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (geprüft 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (geprüft 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. veröffentlicht 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (geprüft 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). veröffentlicht 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (geprüft 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (geprüft 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. veröffentlicht 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (geprüft 2026-12-19; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "GLM-5.4." Version 5d4aaa03, 2026-12-19. https://mimirwiki.com/de/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/de/wiki/glm-5-4](https://mimirwiki.com/de/wiki/glm-5-4)
