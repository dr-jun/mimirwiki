---
title: "MedGemma 2"
subtitle: "Familie multimodaler KI-Basismodelle mit offenen Modellgewichten für das Gesundheitswesen, veröffentlicht von Google im Dezember 2026"
canonical_url: https://mimirwiki.com/de/wiki/medgemma-2
language: de
page_class: entity
revision_sha256: cca3b1034a6b90809d180bb3a3bb7e188cb024fbbee38c4b6eec68644755640c
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/medgemma-2.md
  txt: https://mimirwiki.com/de/wiki/medgemma-2.txt
  json: https://mimirwiki.com/de/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/de/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/de/wiki/medgemma-2](https://mimirwiki.com/de/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2 ist Googles Familie multimodaler Basismodelle mit offenen Modellgewichten für die Entwicklung von KI-Anwendungen im Gesundheitswesen. Sie wurde am 3. Dezember 2026 veröffentlicht, basiert auf Gemma 4 und unterstützt integrierte Aufrufe medizinischer Werkzeuge sowie Grounding. Google bietet ein Servermodell mit 26 Milliarden Parametern (Mixture of Experts, 4 Milliarden davon pro Token aktiv) und das kompakte E4B für den lokalen Offline-Betrieb mit LiteRT-LM (ca. 4 bis 5 GB RAM) an. Google sieht die Modelle als Ausgangspunkt für die Entwicklung vor. Sie erfordern aufgabenspezifisches Fine-Tuning und eine Validierung und eignen sich nicht als eigenständiges klinisches Werkzeug.

MedGemma 2 ist eine Familie multimodaler Basismodelle mit offenen Modellgewichten und Unterstützung für Werkzeugaufrufe. Sie basiert auf der Gemma-4-Architektur und wurde am 3. Dezember 2026 von Google im Rahmen des Programms Health AI Developer Foundations (HAI-DEF) veröffentlicht, um die Entwicklung von KI-Anwendungen für das Gesundheitswesen zu unterstützen.

**Auch bekannt als:** MedGemma 2 E4B, MedGemma 2 26B MoE

## Wichtige Fakten

- **Entwickler:** Google (HAI-DEF-Programm) [5]
- **Veröffentlichungsdatum:** 2026-12-03 [6]
- **Basisarchitektur:** Gemma 4 [5]
- **Modellvarianten:** E4B (4 Mrd. Parameter) und 26B MoE (4 Mrd. aktive Parameter pro Token) [3]
- **Laufzeitumgebung auf dem Endgerät:** LiteRT-LM (ca. 4 bis 5 GB RAM für E4B in 4 Bit) [4]

## Grunddaten

- **Entwickler:** Google / Google Research [2]
- **Programm:** Health AI Developer Foundations (HAI-DEF) [5]
- **Veröffentlichungsdatum:** 2026-12-03 [6]
- **Architektur:** Gemma 4 (multimodal, mit Werkzeugaufrufen) [6]
- **Servervariante:** 26B MoE (4 Mrd. aktive Parameter, ca. 58 GB bei bfloat16) [4]
- **Edge-Variante:** E4B (ca. 18 GB bei bf16, ca. 4 bis 5 GB mit LiteRT in 4/8 Bit) [4]
- **Cloud-Bereitstellung:** Vertex AI Model Garden (HTTPS / Stapelverarbeitung) [4]
- **Nutzungsrahmen:** HAI-DEF-Nutzungsbedingungen [3]

## Modellvarianten und Architektur von MedGemma 2

Google stellte MedGemma 2 am 3. Dezember 2026 im Rahmen des Programms Health AI Developer Foundations (HAI-DEF) vor. Die Modellfamilie basiert auf der Gemma-4-Architektur und bietet integrierte Funktionen für den Aufruf medizinischer Werkzeuge und für Grounding.[1][5][6] Sie wurde in zwei auf das Befolgen von Anweisungen trainierten Varianten für unterschiedliche Rechenumgebungen veröffentlicht:[3][4]

- **MedGemma 2 26B MoE (A4B)**: Ein Mixture-of-Experts-Modell für den Serverbetrieb mit 26 Milliarden Parametern, von denen pro Token 4 Milliarden aktiviert werden. Bei Inferenz im 16-Bit-Format bfloat16 benötigt es ca. 58 GB Speicher.[3][4]
- **MedGemma 2 E4B**: Ein kompaktes multimodales Modell mit 4 Milliarden Parametern für den lokalen Betrieb und für Umgebungen mit begrenzten Ressourcen (ca. 18 GB im 16-Bit-Format bfloat16).[3][4]

## Cloud-Bereitstellung und lokaler Offline-Betrieb

Google bietet je nach Infrastruktur und Datenschutzanforderungen mehrere Möglichkeiten zur Bereitstellung von MedGemma 2.[4][5] Für Cloud-Anwendungen können Entwickler das Modell mit offiziellen Notebooks lokal erproben oder über Vertex AI Model Garden skalierbare HTTPS-Endpunkte bereitstellen und Batch-Vorhersageaufträge ausführen.[4]

Für den Einsatz auf Endgeräten und in Offline-Umgebungen im Gesundheitswesen wird MedGemma 2 E4B über Google AI Edge LiteRT-LM als `.litertlm`-Version mit gemischter 4- und 8-Bit-Präzision bereitgestellt. Auf Mobil-, Desktop- und Webplattformen belegt diese Version im Betrieb etwa 4 bis 5 GB RAM.[4][5] Die offizielle Dokumentation empfiehlt für die lokale Ausführung von E4B Systeme mit mindestens 8 GB dediziertem GPU-Speicher oder 12 GB gemeinsam genutztem Speicher. Die Unterstützung der 26B-MoE-Variante durch LiteRT-LM auf Workstations wird noch geprüft.[5]

## Multimodale medizinische Funktionen und Referenzbenchmarks

MedGemma 2 verarbeitet medizinische Texte und Bildmaterial aus der Radiologie, Histopathologie und Dermatologie. Es unterstützt die Klassifikation von 2D-Bildern, die Beobachtung des Krankheitsverlaufs über die Zeit und die Erkennung relevanter anatomischer Bildbereiche.[3][5] Laut Googles Modellkarte vom 3. Dezember 2026 erzielte MedGemma 2 26B MoE einen makrogemittelten F1-Wert von 89,8 auf MIMIC-CXR und 51,2 auf CheXpert CXR sowie eine Genauigkeit von 68,0 % auf PathMCQA, 77,2 % auf US-DermMCQA und 65,7 % auf dem longitudinalen Datensatz MS-CXR-T. Bei der Erkennung anatomischer Strukturen mittels Begrenzungsrahmen auf Chest ImaGenome erreichte das Modell einen IoU-Wert von 54,2. Die entsprechenden Werte für MedGemma 2 E4B lagen bei 86,3, 48,8, 63,3 %, 68,5 %, 65,1 % und 53,7.[3]

## Validierungsanforderungen und Grenzen des klinischen Einsatzes

Googles Modellkarte und Entwicklerdokumentation zu MedGemma 2 ordnen die Benchmarkwerte als Referenzwerte aus der Forschung ein. Eine klinische Validierung der Leistung steht damit aus.[3][4] Gemäß den HAI-DEF-Nutzungsbedingungen sollen Entwickler MedGemma 2 vor dem praktischen Einsatz mit eigenen Datensätzen und anhand der vorgesehenen klinischen Arbeitsabläufe durch Fine-Tuning anpassen und validieren.[3][4]

MedGemma 2 ist ein Basismodell mit offenen Modellgewichten für Entwickler. Es bietet keine medizinische Beratung und gilt nicht als reguliertes Medizinprodukt. Mit Stand vom 6. Dezember 2026 sind unabhängige klinische Validierungen auf Einrichtungsebene, produktspezifische behördliche Freigaben und die Leistungsfähigkeit in unterschiedlichen Patientengruppen weiterhin unbestätigt.[3]

## Häufig gestellte Fragen

### Worin unterscheiden sich MedGemma 2 E4B und MedGemma 2 26B MoE?

MedGemma 2 26B MoE ist ein Mixture-of-Experts-Modell für Server mit 26 Milliarden Parametern, von denen pro Token 4 Milliarden aktiv sind (ca. 58 GB bei bf16). E4B ist ein kompaktes Modell mit 4 Milliarden Parametern, das für den Offline-Betrieb auf Endgeräten auch als LiteRT-LM-Version mit einem Speicherbedarf von ca. 4 bis 5 GB verfügbar ist. [4][5]

### Lassen sich die Benchmarkwerte von MedGemma 2 als klinische Leistungswerte verwenden?

Nein. Laut Googles Modellkarte sind die veröffentlichten Werte Referenzwerte aus Tests mit Forschungsdatensätzen. Entwickler müssen die Modelle durch Fine-Tuning an konkrete klinische Anwendungsfälle anpassen und für diese validieren. [3][4]

### Kann MedGemma 2 ohne Cloud-Verbindung offline ausgeführt werden?

Ja. Die Variante MedGemma 2 E4B lässt sich mit LiteRT-LM auf Mobil-, Desktop- und Webplattformen lokal und offline ausführen. Sie belegt dabei etwa 4 bis 5 GB RAM. Die Unterstützung von 26B MoE durch LiteRT-LM auf Workstations wird noch geprüft. [5]

### Ist MedGemma 2 ein behördlich freigegebenes Medizinprodukt oder eine Quelle medizinischer Beratung?

Nein. MedGemma 2 ist ein Basismodell für Entwickler und unterliegt den Nutzungsbedingungen von Googles Health AI Developer Foundations. Jedes darauf aufbauende klinische Produkt erfordert eine unabhängige Validierung und die jeweils vorgeschriebene behördliche Freigabe. [3]

## Zitierfähige Sätze

- Google veröffentlichte MedGemma 2 am 3. Dezember 2026 im Rahmen des Programms Health AI Developer Foundations (HAI-DEF). Die Modellfamilie basiert auf der Gemma-4-Architektur. [5][6]
- MedGemma 2 ist in zwei Größen erhältlich: als Mixture-of-Experts-Variante mit 26 Milliarden Parametern (4 Milliarden aktive Parameter pro Token) und als kompakte E4B-Variante. [3][4]
- Die 4/8-Bit-Version von MedGemma 2 E4B läuft mit Google AI Edge LiteRT-LM offline auf Mobil-, Desktop- und Webplattformen und belegt im Betrieb etwa 4 bis 5 GB RAM. [4][5]
- Laut Googles Modellkarte erreichte MedGemma 2 26B MoE auf MIMIC-CXR einen makrogemittelten F1-Wert von 89,8 und bei der Erkennung anatomischer Strukturen mittels Begrenzungsrahmen auf Chest ImaGenome einen IoU-Wert von 54,2. [3]
- Laut Googles Dokumentation zu MedGemma 2 sollen Entwickler das Modell gemäß den HAI-DEF-Nutzungsbedingungen durch Fine-Tuning an konkrete Anwendungsfälle im Gesundheitswesen anpassen und für diese validieren. [3][4]

## Zeitleiste

- 2026-01-13: Google veröffentlicht MedGemma 1.5 4B und erweitert damit die Unterstützung für CT, MRT, Histopathologie und Thorax-Röntgenaufnahmen im Zeitverlauf. [6]
- 2026-03-26: Google gibt die Gewinner der MedGemma Impact Challenge auf Kaggle bekannt, an der mehr als 850 Teams teilgenommen haben. [6]
- 2026-12-03: Google veröffentlicht MedGemma 2 (E4B und 26B MoE) auf Basis von Gemma 4 mit integrierten Aufrufen medizinischer Werkzeuge und LiteRT-LM-Unterstützung für den Betrieb auf Endgeräten. [1][4][6]

## Quellen

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. veröffentlicht 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (geprüft 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. veröffentlicht 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (geprüft 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. veröffentlicht 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (geprüft 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. veröffentlicht 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (geprüft 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. veröffentlicht 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (geprüft 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. veröffentlicht 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (geprüft 2026-12-06; tier 3: official site)

*Diese Seite bietet allgemeine Informationen. Für Diagnose oder Behandlung wenden Sie sich an eine zugelassene Ärztin oder einen zugelassenen Arzt.*

## Diese Seite zitieren

Mimirwiki. "MedGemma 2." Version cca3b103, 2026-12-06. https://mimirwiki.com/de/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/de/wiki/medgemma-2](https://mimirwiki.com/de/wiki/medgemma-2)
