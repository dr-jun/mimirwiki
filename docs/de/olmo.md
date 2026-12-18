---
title: "Olmo (Open Language Model, OLMo)"
subtitle: "Offene Sprachmodellfamilie des Allen Institute for AI mit freigegebenen Gewichten, Trainingsdaten und Code"
canonical_url: https://mimirwiki.com/de/wiki/olmo
language: de
page_class: entity
revision_sha256: c29cea893c6cbd68c7eb0e6533b6c00a2c9ab778b7f3c0437d7446ce58e33f45
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/olmo.md
  txt: https://mimirwiki.com/de/wiki/olmo.txt
  json: https://mimirwiki.com/de/wiki/olmo.json
  jsonld: https://mimirwiki.com/de/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/de/wiki/olmo](https://mimirwiki.com/de/wiki/olmo)

# Olmo (Open Language Model, OLMo)

> Die erstmals im Februar 2024 in einem Forschungspapier vorgestellte Olmo-Familie wird von Ai2 mit offenen Gewichten, Dolma-Trainingsdaten und Trainingscode entwickelt. Am 10. Dezember 2026 gaben Ai2 und Google Cloud auf der NeurIPS einen ersten Einblick in die nächste Olmo-Generation, ein Mixture-of-Experts-Modell mit 72,6 Milliarden Gesamtparametern und 4,1 Milliarden aktiven Parametern, das in 17,8 Tagen auf 14 Billionen Token mit 3.072 Google Cloud TPU v4-Chips vortrainiert wurde; das Post-Training läuft noch und die Veröffentlichung ist für Anfang 2027 geplant.

Olmo (Open Language Model, ursprünglich OLMo geschrieben) ist eine vom Allen Institute for AI (Ai2) entwickelte Familie offener Sprachmodelle, die Modellgewichte zusammen mit Trainingsdaten, Trainingscode und Evaluationsverfahren veröffentlicht, um reproduzierbare Forschung zu Sprachmodellen zu unterstützen.

**Auch bekannt als:** Olmo, OLMo, Open Language Model

## Wichtige Fakten

- **Entwickler:** Allen Institute for AI (Ai2) [1]
- **Erstes Paper:** 1. Februar 2024 (arXiv:2402.00838) [4]
- **Neue Architektur:** 72,6 Mrd. gesamt / 4,1 Mrd. aktiv MoE (Stand 2026-12-10) [1]
- **TPU-Vortraining:** 14 Bio. Token in 17,8 Tagen (3.072 TPU v4) [1]
- **Ziel-Release:** Anfang 2027 (Post-Training läuft) (Stand 2026-12-13) [1]

## Grunddaten

- **Entwickler:** Allen Institute for AI (Ai2) [1]
- **Erstveröffentlichung:** Februar 2024 (OLMo-Paper) [4]
- **Offene Artefakte:** Gewichte, Dolma-Daten, Trainingscode [1]
- **Parameter (Neu):** 72,6 Mrd. gesamt / 4,1 Mrd. aktiv je Token [1]
- **Trainingshardware:** 3.072 Google Cloud TPU v4-Chips [1]
- **Aktuelle Phase:** Post-Training (Ziel Anfang 2027) (Stand 2026-12-13) [1]

## Open-Science-Auftrag und Modelllinie

Das Allen Institute for AI (Ai2) stellte OLMo (Open Language Model) in einem Paper vom 1. Februar 2024 (`arXiv:2402.00838`) vor, um der zunehmenden Abschottung kommerzieller Sprachmodelle entgegenzuwirken, indem Gewichte zusammen mit Trainingsdaten (Dolma), Trainingscode und Evaluationssuiten veröffentlicht wurden.[1][3][4] Seit Februar 2024 enthält jede Olmo-Veröffentlichung diese Artefakte, sodass externe Forschende Daten prüfen, Trainingsläufe reproduzieren und das Modellverhalten direkt untersuchen können.[1][3]

Vor dem Training einer neuen Generation auf TPUs zeigte Google Cloud im September 2026, dass es das Vortraining und das Zwischen-Training von Olmo 3 7B auf Cloud TPUs mit MaxText reproduzieren konnte, wobei die ursprünglichen PyTorch-Ergebnisse von Ai2 erreicht wurden und die Portabilität des Olmo-Rezepts bestätigt wurde.[1][7]

## MoE-Architektur der nächsten Generation vom Dezember 2026

Am 10. Dezember 2026 präsentierten Ai2 und Google Cloud auf der NeurIPS in Atlanta vorläufige Details zur nächsten Version von Olmo.[1][2][6] Das Modell nutzt eine Mixture-of-Experts-Architektur (MoE) mit 72,6 Milliarden Gesamtparametern und 4,1 Milliarden aktiven Parametern pro Token: Jede MoE-Schicht leitet jeden Token an 8 von 256 gerouteten Experten sowie an einen gemeinsamen Experten weiter, der jeden Token verarbeitet.[1]

Aufbauend auf Olmo Hybrid kombiniert die Architektur zwei Aufmerksamkeitsmechanismen in einem hybriden Aufmerksamkeitsverhältnis von 7:1, bei dem jede achte Schicht vollständige Aufmerksamkeit über vorherige Token anwendet.[1] In vorläufigen Evaluationen von Ai2 schnitt das vortrainierte Modell bei rund 70 % geringerem Trainingsrechenaufwand mindestens genauso gut ab wie Olmo 3 32B.[1]

## Vortraining auf Google Cloud TPU v4

Ai2 entwickelte die Modellarchitektur, die Dolma-Trainingsdaten, das Trainingsrezept und die Evaluationen, während Google Cloud die TPU-v4-Hardware bereitstellte und beim hardwarebewussten Co-Design über JAX, MaxText, Cloud Pathways (Einzel-Controller über 768 Hosts), benutzerdefinierte Pallas-Kernel und Google Kubernetes Engine (GKE) zusammenarbeitete.[1][5]

Auf einem einzigen Slice aus 3.072 Google Cloud TPU v4-Chips trainierte das Team das Modell in 17,8 Tagen (422 Laufzeitstunden) auf 14 Billionen Token vor.[1] Von diesen 422 Stunden entfielen 406,5 Stunden (96,3 %) auf Trainingsschritte, 7,0 Stunden (1,7 %) auf Checkpointing und Evaluation sowie 8,4 Stunden (2,0 %) auf die Wiederherstellung nach ungeplanten Neustarts, bei einer maximalen Modell-FLOPs-Auslastung (MFU) von etwa 30 %.[1]

## Zeitplan und unbestätigte Angaben

Ai2 schloss das Vortraining im November 2026 ab und berichtete am 10. Dezember 2026, dass das Post-Training noch andauere, mit einem angepeilten Veröffentlichungszeitraum Anfang 2027.[1][6]

Mit Stand vom 13. Dezember 2026 sind der endgültige Name des Modells der nächsten Generation, das genaue Veröffentlichungsdatum und die abschließenden Benchmark-Ergebnisse nach dem Post-Training noch nicht bestätigt; zudem beruht die Angabe von rund 70 % weniger Trainingsrechenaufwand auf einem vorläufigen internen Vergleich von Ai2 mit Olmo 3 32B.[1][6]

## Häufig gestellte Fragen

### Was unterscheidet Olmo von Modellen, die nur offene Gewichte bereitstellen?

Seit der Erstveröffentlichung im Februar 2024 gibt die Olmo-Familie von Ai2 nicht nur Modellgewichte, sondern auch Trainingsdaten (Dolma), Trainingscode und Evaluationsverfahren frei, damit Forschende die gesamte Pipeline reproduzieren und prüfen können. [1][3][4]

### Welche Parameterzahlen hat das im Dezember 2026 angekündigte Olmo der nächsten Generation?

Es handelt sich um ein Mixture-of-Experts-Modell mit 72,6 Milliarden Gesamtparametern und 4,1 Milliarden aktiven Parametern pro Token, das jeden Token an 8 von 256 gerouteten Experten sowie einen gemeinsamen Experten weiterleitet. [1]

### Wie wurde das Olmo der nächsten Generation vortrainiert?

Ai2 und Google Cloud trainierten es in 17,8 Tagen (422 Stunden) auf 14 Billionen Token auf einem einzigen Slice aus 3.072 Google Cloud TPU v4-Chips mit JAX, MaxText, Cloud Pathways, Pallas und GKE vor. [1][5]

### Ist das Olmo-Modell der nächsten Generation bereits veröffentlicht?

Nein. Mit Stand vom 13. Dezember 2026 läuft das Post-Training noch; Anfang 2027 ist das angepeilte Veröffentlichungsfenster von Ai2, und der endgültige Modellname sowie die vollständigen Evaluationsergebnisse stehen noch nicht fest. [1][6]

## Zitierfähige Sätze

- Ai2 stellte OLMo erstmals in einem Paper vom 1. Februar 2024 (arXiv:2402.00838) vor und hat in der gesamten Olmo-Familie Gewichte, Dolma-Trainingsdaten und Trainingscode veröffentlicht. [1][3][4]
- Am 10. Dezember 2026 stellte Ai2 erste Vortrainingsergebnisse für sein Olmo-Mixture-of-Experts-Modell der nächsten Generation mit 72,6 Milliarden Gesamtparametern und 4,1 Milliarden aktiven Parametern pro Token vor. [1][2][6]
- Das Olmo der nächsten Generation wurde in 17,8 Tagen auf 14 Billionen Token mit 3.072 Google Cloud TPU v4-Chips unter Einsatz von JAX, MaxText und Cloud Pathways vortrainiert. [1][5]
- In vorläufigen Evaluationen berichtete Ai2 über eine Leistung auf dem Niveau von Olmo 3 32B oder darüber bei rund 70 % geringerem Trainingsrechenaufwand, während das Post-Training bis zum Zieltermin Anfang 2027 fortgesetzt wird. [1][6]

## Zeitleiste

- 2024-02-01: Ai2 veröffentlicht das ursprüngliche OLMo-Paper (arXiv:2402.00838) und startet seine offene Sprachmodellfamilie mit Gewichten, Daten und Code. [4]
- 2026-09-24: Google Cloud veröffentlicht eine Fallstudie zur Reproduktion von Vortraining und Zwischen-Training von Olmo 3 7B auf TPUs mit MaxText. [7]
- 2026-12-10: Ai2 und Google Cloud teilen auf der NeurIPS erste Ergebnisse für das nächste 72,6B/4,1B-MoE-Olmo, das auf 14 Billionen Token über 3.072 TPU v4-Chips vortrainiert wurde. [1][2][6]

## Quellen

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). veröffentlicht 2026-12-10. https://allenai.org/blog/google-cloud-neurips (geprüft 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (geprüft 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (geprüft 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). veröffentlicht 2024-02-01. https://arxiv.org/abs/2402.00838 (geprüft 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. veröffentlicht 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (geprüft 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. veröffentlicht 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (geprüft 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. veröffentlicht 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (geprüft 2026-12-13; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Olmo (Open Language Model, OLMo)." Version c29cea89, 2026-12-13. https://mimirwiki.com/de/wiki/olmo
---

Canonical page: [https://mimirwiki.com/de/wiki/olmo](https://mimirwiki.com/de/wiki/olmo)
