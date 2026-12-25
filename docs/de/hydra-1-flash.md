---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "Open-Weight-Multi-Agenten-Forschungsmodell (321 Mrd. Parameter, MoE), nachtrainiert auf Basis von GLM-5.3-Flash"
canonical_url: https://mimirwiki.com/de/wiki/hydra-1-flash
language: de
page_class: entity
revision_sha256: c31e9f7aa692ebed7f3e36b7f2e040195c502c257889615a6044996cc9490121
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/de/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/de/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/de/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/de/wiki/hydra-1-flash](https://mimirwiki.com/de/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> Hydra 1 Flash (Perplexity Hydra 1 Flash) ist ein am 16. Dezember 2026 unter MIT-Lizenz veröffentlichtes Open-Weight-Forschungsmodell (321 Mrd. Parameter, MoE), das von zai-org/GLM-5.3-Flash mittels asynchronem Multi-Agenten-RL nachtrainiert wurde. Am 21. Dezember 2026 folgte ein Preprint (arXiv:2612.35149, ohne Peer-Review). In unabhängigen Tests von Vals AI (Stand 25. Dezember 2026) erzielte es 55,77 % (Platz 13 von 54; 0,09 $/Test) im Legal Research Bench v2 und 63,52 % (Platz 26 von 60; 0,06 $/Test) im Finance Agent v2.1, bei 1 Mio. Kontextfenster, max. 33.000 Ausgabe-Tokens, 0,15 $/0,50 $ pro 1 Mio. Eingabe-/Ausgabe-Tokens und reiner Texteingabe. Die FP8-Gewichte auf Hugging Face umfassen 328,34 GB in 62 safetensors-Shards. Perplexitys eigene GB300-Trainingsdaten und WANDR/DSQA-300/BrowseComp-300-Werte werden getrennt ausgewiesen.

Hydra 1 Flash (perplexity-ai/hydra-1-flash) ist ein von Perplexity am 16. Dezember 2026 unter der MIT-Lizenz veröffentlichtes Open-Weight-KI-Modell für Multi-Agenten-Webrecherche. Aufbauend auf dem Mixture-of-Experts-Basismodell (MoE) zai-org/GLM-5.3-Flash mit 321 Milliarden Parametern wurde es mittels großskaligem asynchronem Reinforcement Learning (RL) nachtrainiert, sodass gleichgestellte Agenten (Peer Agents) das Live-Web durchsuchen, Code in Sandboxes ausführen und sich über direkte Peer-Nachrichten koordinieren können. Perplexity veröffentlichte begleitend ein Open-Source-Testframework (Harness unter github.com/perplexityai/hydra) sowie am 21. Dezember 2026 ein arXiv-Preprint (arXiv:2612.35149, vor dem Peer-Review).

**Auch bekannt als:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## Wichtige Fakten

- **Entwickler / Veröffentlichung:** Perplexity (USA); veröffentlicht am 16. Dezember 2026 [2]
- **Basismodell / Architektur:** zai-org/GLM-5.3-Flash (321 Mrd. MoE, 45 Schichten, 288 geroutete Experten, 8 aktiv/Token) [7]
- **Lizenz / Preprint:** MIT-Lizenz (Gewichte); Preprint arXiv:2612.35149 (21.12.2026, ohne Peer-Review) [1]
- **Unabhängige Werte (Vals AI):** Legal Research Bench v2: 55,77 % (Platz 13/54); Finance Agent v2.1: 63,52 % (Platz 26/60) (Stand 2026-12-25) [2]
- **Kontext / Preise / Gewichte:** 1 Mio. Kontext, max. 33k Ausgabe, 0,15 $/0,50 $ pro 1 Mio. Tokens; 328,34 GB FP8 safetensors [2]

## Grunddaten

- **Modellname:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **Entwickler:** Perplexity [2]
- **Veröffentlichungsdatum:** 16. Dezember 2026 [2]
- **Basismodell:** zai-org/GLM-5.3-Flash (321 Mrd. MoE) [5]
- **Architektur (config.json):** Glm5NextForConditionalGeneration (45 Schichten, Hidden Size 4096, 288 geroutete / 1 geteilter Experte, 8 aktiv) [7]
- **Gewichtsformat / Größe:** FP8 safetensors (62 Shards, 328,34 GB / 305,79 GiB; Repo gesamt 328,37 GB) [7]
- **Lizenz:** MIT-Lizenz (Hugging-Face-Gewichte) [6]
- **Kontext / Max. Ausgabe:** 1 Mio. Kontext (1.048.576 Pos.-Embeddings) / 33k Ausgabe (32.768 in Evaluierung) [2]
- **Token-Kosten (Vals AI):** 0,15 $ Eingabe / 0,50 $ Ausgabe pro 1 Mio. Tokens [2]
- **Eingabemodalitäten (Vals AI):** Nur Text (Bild, Video, Datei als nicht unterstützt markiert) [2]
- **Forschungspapier:** arXiv:2612.35149 (Preprint, eingereicht am 21.12.2026) [1]

## Veröffentlichung, Lizenzierung und Preprint-Status

Perplexity veröffentlichte **Hydra 1 Flash** (`perplexity-ai/hydra-1-flash`) am **16. Dezember 2026** als Open-Weight-Forschungsmodell unter der **MIT-Lizenz**, was in der Hugging-Face-Modellkarte sowie der `LICENSE`-Datei bestätigt wird.[2][5][6] Die zugehörige Agenten-Laufzeitumgebung (Agent Harness) und das interaktive CLI sind unter `github.com/perplexityai/hydra` veröffentlicht.[4][9] Die unabhängige Fachpublikation TMC Insight berichtete am 17. Dezember 2026 über die Veröffentlichung und hob Perplexitys Vorstoß hervor, die Kosten für Multi-Agenten-Recherchen durch ein Open-Weight-Modell unter MIT-Lizenz zu senken.[3]

Das begleitende technische Fachpapier *Hydra: Scaling Multi-Agent Reinforcement Learning for Research* (`arXiv:2612.35149`, verfasst von Arnav Gudibande und neun Mitautoren) wurde am **21. Dezember 2026** eingereicht.[1] Da es sich um ein **Preprint vor dem Peer-Review** handelt, werden die darin enthaltenen methodischen Angaben und Forschungsergebnisse den Autoren von Perplexity zugeschrieben und stellen noch keinen begutachteten wissenschaftlichen Konsens dar.[1]

## Basismodell, Architektur und Gewichtsdateien auf Hugging Face

Metadaten-Tags auf Hugging Face bestätigen, dass Hydra 1 Flash von **`zai-org/GLM-5.3-Flash`** abgeleitet ist (`base_model:quantized:zai-org/GLM-5.3-Flash`, `glm5_next`, `fp8`, `safetensors`).[5][8] Die Datei `config.json` spezifiziert die Architektur `Glm5NextForConditionalGeneration` mit FP8-Quantisierung (`weight_block_size: [128, 128]`, dynamische Aktivierungen) sowie ein Text-Backbone mit **45 Schichten**, einer Hidden Size von **4.096**, **288 gerouteten Experten** (**8 aktive Experten pro Token** zuzüglich **1 geteilten Experten**), `max_position_embeddings: 1,048,576` und einer Vokabulargröße von `154,880`.[7]

Das Hugging-Face-Repository (insgesamt `74` Dateien) umfasst **62 `.safetensors`-Shard-Dateien mit insgesamt 328.337.455.904 Bytes (328,34 GB / 305,79 GiB)** Speicherbedarf auf der Festplatte; die Gesamtgröße des Repositorys über alle Dateien hinweg beträgt **328.366.460.197 Bytes (328,37 GB / 305,82 GiB)**.[7] Der tatsächliche VRAM-Bedarf zur Laufzeit hängt vom Serving-Framework, der KV-Cache-Länge sowie der Batch-Größe ab und ist in den Dateimetadaten auf Hugging Face nicht angegeben.

## Trainingsumfang und Eigenangaben von Perplexity

Laut dem Blogbeitrag von Perplexity und `arXiv:2612.35149` trainiert Hydra Teams von Agenten mit denselben Policy-Gewichten innerhalb von Sandboxes zur Codeausführung, in denen jeder Agent Websuchen durchführt, abgerufene Seiten analysiert und sich über Direktnachrichten sowie einen gemeinsamen Arbeitsbereich (Workspace) mit anderen Agenten abstimmt.[1][4] Für tabellenbasierte Aufgaben gibt Perplexity an, dass Löser (Solvers) und Bewerter (Graders) dieselbe Tabelle nutzen und Löser explizit das Urteil `unverified` (unbestätigt) abgeben können, um Raten entgegenzuwirken.[4]

Alle nachfolgenden Angaben zur Trainingsrechenleistung und zu internen Benchmarks stammen aus **Perplexitys eigenem Blog und Preprint**:[1][4]

- **Rechenleistung und Tokens:** Perplexity berichtet, das 321B-MoE-Modell im finalen asynchronen RL-Durchlauf etwa **fünf Tage lang auf 1.000 NVIDIA-GB300-GPUs** trainiert zu haben. Dabei wurden über **200 Milliarden Tokens** über bis zu **12.000 gleichzeitige Live-Web-Sandboxes**, **mehr als 70.000 Aufgaben** und **über 300.000 Rollouts mit langem Zeithorizont** verarbeitet; die gesamten Experimente über einen Monat hinweg verbrauchten rund **43 Billionen Tokens**.[1][4]
- **Interne Benchmarks:** Dem Preprint zufolge verschiebt Hydra die Qualitäts-Kosten-Pareto-Front auf **`WANDR`**, **`DSQA-300`** und **`BrowseComp-300`** (wobei angegeben wird, dass BrowseComp-300 und DSQA-300 nicht Teil der Trainingsdatenmischung waren).[1][4]
- **Kostenvergleich:** In Perplexitys Blog (ebenfalls von TMC Insight zitiert) wird angegeben, dass Hydra 1 Flash auf `WANDR` bei hohem Reasoning-Aufwand das Niveau von Claude Opus 5.5 zu weniger als einem Fünftel der gesamten Kosten pro Aufgabe erreicht (einschließlich Tokens, Suche und Abruf).[3][4]

## Unabhängige Evaluierung durch Vals AI und API-Spezifikationen

Im Gegensatz zu den internen Testreihen von Perplexity führt **Vals AI** unabhängige Evaluierungen sowie standardisierte Preisspezifikationen für Perplexity Hydra 1 Flash auf (Anbieter: Perplexity; `temperature: 1`, `top_p: 1`, `max_output_tokens: 32,768`, `reasoning_effort: high`).[2]

| Metrik / Benchmark (Vals AI) | Ergebnis / Wert | Rang | Kosten pro Test | Latenz |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55,77 % (±3,45) | **#13 / 54** | 0,09 $ | 4 Min. 41 Sek. |
| **Finance Agent v2.1** | 63,52 % (±2,05) | **#26 / 60** | 0,06 $ | 94,47 Sek. |
| **Angezeigte Gesamtgenauigkeit** | 59,64 % | k. A. | k. A. | Ø 3 Min. 8 Sek. |
| **Kontext / Max. Ausgabe** | 1 Mio. / 33k Tokens | k. A. | 0,15 $ Ein / 0,50 $ Aus (pro 1 Mio.) | k. A. |
| **Eingabemodalitäten** | Nur Text | k. A. | Bild, Video, Datei nicht unterstützt | k. A. |

Das Preprint von Perplexity und TMC Insight heben hervor, dass das Ergebnis im Legal Research Bench v2 den **ersten Platz unter den Open-Weight-Modellen** in diesem Benchmark ohne spezialisiertes juristisches Training belegte.[1][3] Die niedrigere Gesamtplatzierung im Finance Agent v2.1 (Platz 26 von 60) deutet darauf hin, dass die Leistung je nach Fachgebiet erheblich variiert.[2]

## Unbestätigte Punkte und Einschränkungen

Mit Stand vom 25. Dezember 2026 sind mehrere Aspekte in den zitierten Quellen noch unbestätigt:

- **Peer-Review:** `arXiv:2612.35149` ist ein Preprint und hat noch kein formelles Peer-Review-Verfahren einer Fachzeitschrift oder Konferenz durchlaufen.[1]
- **Unabhängige Reproduktion interner Testreihen:** Die Ergebnisse für `WANDR`, `DSQA-300` und `BrowseComp-300` sowie die Angaben zu den GB300-Trainingskosten wurden bislang nicht unabhängig von Dritten reproduziert.[1][4]
- **Genauer lokaler VRAM-Bedarf:** Lediglich der Festplattenspeicherbedarf auf Hugging Face (`328,34 GB` über 62 FP8-safetensors-Shards) ist direkt ausgewiesen; der exakte GPU-VRAM-Bedarf bei spezifischen KV-Cache-Längen und gleichzeitiger Multi-Agenten-Nutzung ist unbestätigt.[7]
- **Nicht-textuelle Eingaben:** Vals AI führt Bild-, Video- und Datei-Uploads für den evaluierten Perplexity-Endpunkt als nicht unterstützt auf.[2]

## Häufig gestellte Fragen

### Welches Basismodell und welche Lizenz verwendet Perplexity Hydra 1 Flash?

Hydra 1 Flash wurde auf Basis von zai-org/GLM-5.3-Flash (einem MoE-Modell mit 321 Milliarden Parametern) nachtrainiert. Die Modellgewichte sind auf Hugging Face unter der MIT-Lizenz veröffentlicht, begleitet von einem Open-Source-Forschungsframework (Harness) auf GitHub. [5][6][8][9]

### Wie schneidet Hydra 1 Flash in unabhängigen Benchmarks ab?

In den unabhängigen Evaluierungen von Vals AI erzielte Hydra 1 Flash 55,77 % ± 3,45 (Platz 13 von 54; 0,09 $ pro Test) im Legal Research Bench v2 und 63,52 % ± 2,05 (Platz 26 von 60; 0,06 $ pro Test) im Finance Agent v2.1. Perplexity und TMC Insight weisen darauf hin, dass es im Legal Research Bench v2 den ersten Platz unter den Open-Weight-Modellen belegte, während der Gesamtrang im Finance Agent v2.1 niedriger ausfiel. [1][2][3]

### Wie viel Speicherplatz benötigen die Gewichte von Hydra 1 Flash?

Der FP8-Checkpoint auf Hugging Face umfasst 62 safetensors-Shards mit insgesamt 328,34 GB (305,79 GiB) auf der Festplatte beziehungsweise 328,37 GB (305,82 GiB) über alle 74 Dateien des Repositorys hinweg. Der genaue GPU-VRAM-Bedarf zur Laufzeit hängt von der Serving-Konfiguration und der Kontextlänge ab und wird in den Dateimetadaten nicht angegeben. [7]

### Wie lauten Kontextlänge, Preise und unterstützte Eingaben von Hydra 1 Flash?

Vals AI verzeichnet ein Kontextfenster von 1 Million Tokens, maximal 33.000 Ausgabe-Tokens (32.768 in den Benchmark-Einstellungen), API-Preise von 0,15 $ pro 1 Million Eingabe-Tokens und 0,50 $ pro 1 Million Ausgabe-Tokens sowie reine Texteingabe (Bild-, Video- und Dateieingaben sind als nicht unterstützt markiert). [2]

### Ist das Forschungspapier zu Hydra 1 Flash begutachtet (peer-reviewed)?

Nein. Bei arXiv:2612.35149 (eingereicht am 21. Dezember 2026) handelt es sich um ein Preprint vor dem Peer-Review, und die Angaben von Perplexity zu den GB300-Trainingskosten sowie die Ergebnisse für WANDR, DSQA-300 und BrowseComp-300 sind unternehmenseigene Angaben und keine unabhängig reproduzierten Evaluierungen. [1][4]

## Zitierfähige Sätze

- Perplexity veröffentlichte Hydra 1 Flash (perplexity-ai/hydra-1-flash) am 16. Dezember 2026 unter der MIT-Lizenz, nachtrainiert auf Basis des 321B-MoE-Basismodells zai-org/GLM-5.3-Flash. [2][5][6][8]
- arXiv:2612.35149 (eingereicht am 21. Dezember 2026) ist ein Preprint vor dem Peer-Review. [1]
- Die Metadaten auf Hugging Face verzeichnen 62 FP8-safetensors-Shards mit insgesamt 328,34 GB (305,79 GiB) Festplattenspeicher, 45 Schichten, 288 gerouteten Experten (8 aktiv/Token) und max_position_embeddings von 1.048.576. [7]
- Nach eigenen Angaben trainierte Perplexity das Modell rund fünf Tage lang auf 1.000 NVIDIA-GB300-GPUs (>200 Mrd. RL-Tokens; ~43 Bio. Tokens über einen Monat an Experimenten) und verschob die Pareto-Front auf WANDR, DSQA-300 und BrowseComp-300. [1][4]
- In unabhängigen Benchmarks von Vals AI (Stand 25. Dezember 2026) erzielte Hydra 1 Flash 55,77 % ± 3,45 (Platz 13/54; 0,09 $/Test) im Legal Research Bench v2 und 63,52 % ± 2,05 (Platz 26/60; 0,06 $/Test) im Finance Agent v2.1, bei 1 Mio. Kontext, max. 33k Ausgabe, 0,15 $/0,50 $ pro 1 Mio. Tokens und reiner Texteingabe. [2]

## Zeitleiste

- 2026-12-16: Perplexity veröffentlichte Hydra 1 Flash (MIT-Lizenz) auf Hugging Face zusammen mit dem quelloffenen Hydra-Harness auf GitHub. [2][5][9]
- 2026-12-17: TMC Insight veröffentlichte eine unabhängige Branchenberichterstattung zu den Kosteneffizienz-Angaben von Hydra 1 Flash und dem Ergebnis im Legal Research Bench v2. [3]
- 2026-12-21: Forscher von Perplexity reichten das Preprint arXiv:2612.35149 ('Hydra: Scaling Multi-Agent Reinforcement Learning for Research') ein. [1]

## Quellen

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. veröffentlicht 2026-12-21. https://arxiv.org/abs/2612.35149 (geprüft 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. veröffentlicht 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (geprüft 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). veröffentlicht 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (geprüft 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. veröffentlicht 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (geprüft 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. veröffentlicht 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (geprüft 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (geprüft 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (geprüft 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (geprüft 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (geprüft 2026-12-25; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Hydra 1 Flash (Perplexity)." Version c31e9f7a, 2026-12-25. https://mimirwiki.com/de/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/de/wiki/hydra-1-flash](https://mimirwiki.com/de/wiki/hydra-1-flash)
