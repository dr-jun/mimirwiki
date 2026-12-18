---
title: "EmbeddingGemma for Biomedicine"
subtitle: "Googles multimodales biomedizinisches Embedding-Modell mit offenen Gewichten für lokale medizinische Suche, Klassifikation und RAG"
canonical_url: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
language: de
page_class: entity
revision_sha256: aec07128cb420f218a2e5ef0b4843420410ee9af6084bcb308f8ba68e3237629
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/de/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/de/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/de/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/de/wiki/embeddinggemma-biomed](https://mimirwiki.com/de/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> Auf Basis von EmbeddingGemma 2 (auf Basis von Gemma 4) ermöglicht der unifizierte Checkpoint mit 740M Parametern Entwicklern das Laden von 270M aktiven Parametern für reine Texte (~550 MB Speicher) oder 440M für Text und Vision (~880 MB in bfloat16). Er unterstützt ein Kontextfenster von 8.192 Tokens, Matryoshka-Kürzung auf 512 oder 256 Dimensionen sowie die On-Device-Ausführung mit LiteRT-LM. Google berichtet über Erfolge bei 32 von 33 primären biomedizinischen Aufgaben im Vergleich zu spezialisierten Baselines, weist jedoch darauf hin, dass die Gewichte den HAI-DEF-Nutzungsbedingungen unterliegen und vor jeder klinischen Produktanwendung eine aufgabenspezifische Validierung erfordern. Eine unabhängige Reproduzierbarkeit in Krankenhäusern ist noch nicht bestätigt.

EmbeddingGemma for Biomedicine ist ein kompaktes, multimodales Embedding-Modell mit offenen Gewichten, das von Google am 17. Dezember 2026 im Rahmen der Health AI Developer Foundations (HAI-DEF) veröffentlicht wurde und medizinische Bilder, klinische Texte sowie Einzelzell-Genexpressionsprofile in einen gemeinsamen 768-dimensionalen Vektorraum abbildet.

**Auch bekannt als:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## Wichtige Fakten

- **Entwickler:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **Veröffentlichungsdatum:** 17. Dezember 2026 [1]
- **Architektur und Größe:** EmbeddingGemma 2 / Gemma 4 Basis; 740M unifiziert (270M Text, 440M Text+Vision) [2]
- **Ausgabe und Kontext:** 768d Vektoren (kürzbar auf 512d/256d via MRL); 8.192-Token-Kontext [2]
- **Nutzungsbedingungen:** Health AI Developer Foundations (HAI-DEF) Nutzungsbedingungen [6]

## Grunddaten

- **Entwickler:** Google Health / Google [1]
- **Veröffentlichungsdatum:** 17. Dezember 2026 [1]
- **Basisarchitektur:** EmbeddingGemma 2 (auf Basis von Gemma 4) [2]
- **Modalitäten:** Medizinische Bilder (2D/Multiview), klinische Texte, Einzelzell-Genexpression [2]
- **Vektordimension:** 768d (MRL-Kürzung auf 512d oder 256d) [2]
- **On-Device-Unterstützung:** LiteRT-LM Pakete (270M, 440M, 740M) [3]

## Übersicht und multimodaler Anwendungsbereich

Am 17. Dezember 2026 veröffentlichte Google EmbeddingGemma for Biomedicine als Teil seiner Health AI Developer Foundations (HAI-DEF) Suite[1][2]. Anstatt direkte Prosa-Antworten zu generieren, gibt das Modell numerische Embeddings aus, sodass Entwickler lokale, private Such-, Klassifizierungs- und Retrieval-Augmented Generation (RAG)-Workflows über heterogene Gesundheitsdaten hinweg aufbauen können, ohne Patientenakten an externe Server zu übertragen[2]. Es projiziert 2D- und Multiview-Medizinbilder (Radiologie, Mammographie, Dermatologie, Ophthalmologie, Histopathologie), klinische Texte (elektronische Gesundheitsakten, Notizen, Leitlinien, biomedizinische Literatur) und serialisierte Einzelzell-Genexpressionsprofile in einen einzigen 768-dimensionalen Vektorraum[2]

## Modulares Design, Kontextfenster und On-Device-Ausführung

Der auf EmbeddingGemma 2 (mit Gemma 4) basierende, unifizierte Checkpoint mit 740M Parametern ist modular aufgebaut: Entwickler können 270M aktive Parameter für reine Text-Workloads (ca. 550 MB aktiver Speicher in bfloat16) oder 440M aktive Parameter für Text und Vision (ca. 880 MB in bfloat16) laden, wobei alle Varianten in denselben Vektorraum projizieren[2]. Das Modell unterstützt ein Kontextfenster von 8.192 Tokens, das in der Lage ist, vollständige Radiologieberichte, multiressenbasierte FHIR-Patientenzusammenfassungen oder vieransichtige Screening-Mammographien in einem Durchgang zu kodieren, und unterstützt die Matryoshka Representation Learning (MRL) Kürzung von 768 auf 512 oder 256 Dimensionen für kleinere Vektorindizes[2]. Google vertreibt die Gewichte über Google Cloud Model Garden, Hugging Face, Kaggle, ein Google-Health GitHub-Repository und LiteRT-LM On-Device-Pakete, die in Google AI Edge dokumentiert sind[3][4][5]

## Entwicklerbewertungen und Nutzungsbedingungen

In seiner Entwicklerdokumentation berichtet Google, dass EmbeddingGemma for Biomedicine spezialisierte Baselines bei 32 von 33 primären biomedizinischen Aufgaben übertrifft, darunter 26 von 27 Bild- und klinischen Text-Benchmarks gegen MedSigLIP und alle 6 menschlichen Einzelzell-Linear-Probe-Benchmarks gegen scFoundation[2]. Die Fusion von Multiview-Mammographien steigerte das Zero-Shot BI-RADS AUROC auf VinDr-Mammo von 63.91 (Einzelansicht) auf 75.29 (vier Ansichten), und die Kopplung des Modells mit MedGemma 2 26B A4B verbesserte die Leistung über alle 10 klinischen und multimodalen RAG-Benchmarks hinweg[2]. Die Modellgewichte unterliegen den Nutzungsbedingungen der Health AI Developer Foundations, und die Modellkarte von Google weist darauf hin, dass gemeldete Ergebnisse spezifische Evaluations-Benchmarks widerspiegeln und nachfolgende Anwendungen eine dedizierte aufgabenspezifische Validierung erfordern[3][6]

## Unbestätigte klinische Leistungen und Einschränkungen

Stand 18. Dezember 2026 sind die unabhängige Reproduzierbarkeit in Krankenhausumgebungen für Suche und Klassifikation, die realen operativen Rechenkosten in verschiedenen klinischen IT-Umgebungen sowie die behördliche Zulassung kommerzieller Endbenutzerprodukte auf Basis von EmbeddingGemma for Biomedicine unbestätigt[2][3][6]

## Häufig gestellte Fragen

### Was gibt EmbeddingGemma for Biomedicine aus?

Es gibt 768-dimensionale numerische Vektoren (kürzbar auf 512 oder 256 Dimensionen über Matryoshka Representation Learning) für Ähnlichkeitssuche, Klassifikation und RAG-Retrieval aus, anstatt freien klinischen Text zu generieren. [2]

### Welche biomedizinischen Datentypen können gemeinsam eingebettet werden?

Es kodiert 2D- und Multiview-Medizinbilder (Radiologie, Mammographie, Dermatologie, Ophthalmologie, Histopathologie), klinische Texte (EHR, Notizen, Leitlinien, Literatur) und serialisierte Einzelzell-Genexpressionsprofile in einen gemeinsamen Vektorraum. [2]

### Kann EmbeddingGemma for Biomedicine lokal oder auf dem Gerät ausgeführt werden?

Ja. Es benötigt ca. 550 MB (270M nur Text) oder 880 MB (440M Text und Vision) in bfloat16 und wird mit LiteRT-LM On-Device-Paketen für lokale Krankenhaus- oder Edge-Workflows vertrieben. [2][3][4]

### Welche Lizenz oder Bedingungen regeln die Modellgewichte?

Die Nutzung der Gewichte von EmbeddingGemma for Biomedicine unterliegt den Google Health AI Developer Foundations (HAI-DEF) Nutzungsbedingungen, und nachgelagerte Medizinprodukte erfordern eine unabhängige, aufgabenspezifische Validierung. [3][6]

## Zitierfähige Sätze

- Google hat EmbeddingGemma for Biomedicine am 17. Dezember 2026 unter den HAI-DEF-Bedingungen veröffentlicht, um medizinische Bilder, klinische Texte und Einzelzellprofile in einen gemeinsamen 768-dimensionalen Vektorraum abzubilden. [1][2]
- Der modulare Checkpoint mit 740M Parametern ermöglicht das Laden von 270M aktiven Parametern für Text (~550 MB) oder 440M für Text und Vision (~880 MB in bfloat16), mit einem 8.192-Token-Kontextfenster und MRL-Kürzung auf 512 oder 256 Dimensionen. [2]
- Google berichtet über Erfolge bei 32 von 33 primären biomedizinischen Aufgaben gegenüber spezialisierten Baselines (darunter 26 von 27 gegen MedSigLIP und 6 von 6 gegen scFoundation) sowie Verbesserungen über 10 RAG-Benchmarks mit MedGemma 2 26B A4B. [2]
- Die Gewichte werden über Model Garden, Hugging Face, Kaggle, GitHub und LiteRT-LM unter HAI-DEF-Nutzungsbedingungen vertrieben; vor dem klinischen Einsatz ist eine aufgabenspezifische Validierung erforderlich. [3][4][5][6]

## Zeitleiste

- 2024-11-15: Google aktualisiert die Health AI Developer Foundations (HAI-DEF) Nutzungsbedingungen für offene Gesundheits-KI-Modellgewichte. [6]
- 2026-12-17: Google kündigt EmbeddingGemma for Biomedicine an und veröffentlicht Entwicklerdokumentation, Modellkarte und offene Gewichte. [1][2][3]
- 2026-12-18: Google AI Edge aktualisiert die LiteRT-LM On-Device-Bereitstellungsdokumentation für EmbeddingGemma for Biomedicine. [4]

## Quellen

1. EmbeddingGemma for Biomedicine Official Announcement. Google. veröffentlicht 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (geprüft 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. veröffentlicht 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (geprüft 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. veröffentlicht 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (geprüft 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. veröffentlicht 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (geprüft 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (geprüft 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. veröffentlicht 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (geprüft 2026-12-18; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "EmbeddingGemma for Biomedicine." Version aec07128, 2026-12-18. https://mimirwiki.com/de/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/de/wiki/embeddinggemma-biomed](https://mimirwiki.com/de/wiki/embeddinggemma-biomed)
