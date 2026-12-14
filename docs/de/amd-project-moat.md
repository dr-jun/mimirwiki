---
title: "AMD Project MOAT"
subtitle: "Open-Source-Initiative von AMD zur Portierung von CUDA-GPU-Repositories auf HIP und ROCm mithilfe von Coding-Agents"
canonical_url: https://mimirwiki.com/de/wiki/amd-project-moat
language: de
page_class: entity
revision_sha256: 89682a07e95f44c820a428e1d04cb8af65b6ac2627512604558d43cd210c2f35
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/de/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/de/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/de/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/de/wiki/amd-project-moat](https://mimirwiki.com/de/wiki/amd-project-moat)

# AMD Project MOAT

> In einem technischen Blogbeitrag vom 11. Dezember 2026 mit Zahlen zum Stand 30. November 2026 gab AMD bekannt, dass Project MOAT 587 Kandidaten-Repositories geprüft, 179 in die GitHub-Organisation AMD-Ecosystem aufgenommen, für 127 Portierungen Tests auf AMD-GPUs erfolgreich ausgeführt, 119 Upstream-Pull-Requests eröffnet und 38 Pull-Requests (darunter Metas FAISS sowie NVIDIAs barney und cuBQL) in die Ursprungsprojekte eingebracht hat.

AMD Project MOAT ist eine von AMD entwickelte Open-Source-Portierungsinitiative und Tool-Umgebung (`AMD-Ecosystem/moat`), die Coding-Agents orchestriert, um quelloffene CUDA-GPU-Software-Repositories auf den HIP- und ROCm-Stack von AMD zu übertragen.

**Auch bekannt als:** Project MOAT, AMD-Ecosystem/moat

## Wichtige Fakten

- **Entwickler:** AMD (ROCm / AMD-Ecosystem) [1]
- **Veröffentlichungsdatum:** 11. Dezember 2026 (Stand 30. November) [1]
- **Übernommene & portierte Repos:** 179 übernommen; 127 bestehen GPU-Tests [1]
- **Upstream-Pull-Requests:** 119 eröffnet; 38 zusammengeführt oder integriert [1]
- **Ziel-Software-Stack:** HIP und AMD ROCm [2]

## Grunddaten

- **Projektname:** AMD Project MOAT [1]
- **Organisation:** AMD (AMD-Ecosystem) [1]
- **Ziel-Stack:** HIP / ROCm [2]
- **Eingesetzte Agents:** Standard-Coding-Agents (Claude Code, Codex) [1]
- **GPU-getestete Portierungen:** 127 von 179 übernommenen Repos (Stand 30. Nov. 2026) [1]
- **Upstream zusammengeführte PRs:** 38 von 119 eröffneten (Stand 30. Nov. 2026) [1]

## Wie Project MOAT HIP, HIPIFY und Coding-Agents nutzt

AMD Project MOAT (`AMD-Ecosystem/moat`) ist ein Open-Source-Orchestrierungswerkzeug, das handelsübliche Coding-Agents wie Claude Code oder Codex steuert und zugleich den Portierungsstatus pro Repository erfasst, sodass Arbeiten auf anderen Rechnern fortgesetzt werden können.[1] Es baut auf AMDs Heterogeneous-Compute Interface for Portability (HIP), den HIPIFY-Übersetzungswerkzeugen und dem ROCm-Programmierstack auf, mit denen für CUDA geschriebener C++-GPU-Code neben NVIDIA-Hardware auch AMD-GPUs ansprechen kann.[2][3][4][5][6]

Über die reine Code-Übersetzung hinaus dokumentierte AMD nach eigenen Angaben 93 Laufzeitfehlermuster (aus mehr als 330 Einträgen) in einem offenen AMD-AI-Skill, um künftige menschliche Entwickler und Agent-Systeme bei Portierungen anzuleiten.[1]

## Unterscheidung zwischen Portierung, Hardware-Tests und Upstream-Merges

Der Bericht von AMD vom 11. Dezember 2026 (mit Stand vom 30. November 2026) trennt die einzelnen Meilensteine bei der Portierung von GPU-Software klar voneinander, anstatt sie gleichzusetzen.[1] Aus 587 geprüften Kandidaten-Repositories übernahm und forke AMD 179 Projekte in die GitHub-Organisation AMD-Ecosystem.[1]

Von diesen 179 Projekten ließen sich 127 Portierungen auf AMD-GPUs bauen und bestanden ihre eigenen Testsuiten (darunter 105, die sowohl auf beiden AMD-Wavefront-Breiten als auch unter Windows liefen).[1] Anschließend eröffnete AMD 119 Pull-Requests bei den ursprünglichen Maintainern, von denen bis zum Stichtag des Berichts 38 zusammengeführt oder integriert wurden, darunter Metas FAISS sowie NVIDIAs barney und cuBQL.[1]

## Token-Verbrauch und entdeckte Fehler in Upstream-Projekten

AMD legte offen, dass die Portierungskampagne während der automatisierten Iterationen rund 111 Millionen Agent-Tokens verbrauchte und 1.992 fehlgeschlagene Builds verzeichnete.[1] Die Testläufe deckten mindestens 70 latente Fehler in den portierten Open-Source-Projekten auf, führten zu 45 gemeldeten Problemen bei ROCm und AMD-GPU-Bibliotheken und brachten 8 Compiler-Fehler in LLVM ans Licht.[1]

## Unbestätigte langfristige Wartung und Workload-Leistung

Mit Stand vom 14. Dezember 2026 bleiben die langfristige Pflege der integrierten Portierungen durch die externen Projektbetreuer, die Annahmechancen der noch offenen Pull-Requests sowie unabhängige Workload-spezifische Leistungs- und Kompatibilitätsbenchmarks über alle portierten Repositories hinweg unbestätigt.[1]

## Häufig gestellte Fragen

### Worin liegt bei Project MOAT der Unterschied zwischen Übernahme, bestandenen GPU-Tests und einem Upstream-Merge?

Übernahme bedeutet das Forken eines Repositories in AMD-Ecosystem (179); Hardware-Test bedeutet das Kompilieren und Bestehen der Testsuite auf AMD-GPUs (127); Upstream-Merge bedeutet, dass die Maintainer des Originalprojekts den Pull-Request akzeptiert haben (38 von 119 eröffneten). [1]

### Auf welchen Software-Stack portiert Project MOAT den CUDA-Code?

Project MOAT portiert CUDA-Repositories auf den HIP- (Heterogeneous-Compute Interface for Portability) und ROCm-Software-Stack von AMD und ergänzt Werkzeuge wie HIPIFY. [2][3][4][5]

### Welche Coding-Agents hat AMD in Project MOAT eingesetzt?

Laut AMD ist MOAT ein Open-Source-Tool unter AMD-Ecosystem/moat, das Standard-Coding-Agents wie Claude Code oder Codex ansteuert und dabei den Projektstatus speichert. [1]

### Welche Fehler wurden bei AMDs Portierungsinitiative Project MOAT gefunden?

AMD meldete mindestens 70 latente Fehler in den portierten Projekten, 45 eingereichte Fehlerberichte gegen ROCm und AMD-GPU-Bibliotheken sowie 8 identifizierte LLVM-Compiler-Fehler. [1]

## Zitierfähige Sätze

- Am 11. Dezember 2026 berichtete AMD, dass Project MOAT 587 CUDA-Repositories prüfte, 179 in AMD-Ecosystem aufnahm und bis zum 30. November 2026 bei 127 Portierungen eigene Testsuiten auf AMD-GPUs erfolgreich durchlief. [1]
- AMD eröffnete über Project MOAT 119 Upstream-Pull-Requests, von denen bis zum 30. November 2026 insgesamt 38 zusammengeführt oder integriert wurden, darunter Metas FAISS sowie NVIDIAs barney und cuBQL. [1]
- Project MOAT verwendet Open-Source-Orchestrierungstools (AMD-Ecosystem/moat), um Coding-Agents wie Claude Code oder Codex bei der Portierung von CUDA-Code auf AMD HIP und ROCm zu steuern. [1][2][5]
- AMD gab an, dass Project MOAT rund 111 Millionen Agent-Tokens verbrauchte, 1.992 fehlgeschlagene Builds durchlief und mindestens 70 latente Projektfehler, 45 ROCm-/Bibliotheksprobleme sowie 8 LLVM-Compiler-Fehler aufdeckte. [1]

## Zeitleiste

- 2026-11-21: AMD veröffentlicht eine aktualisierte Dokumentation des ROCm Programming Guide für die GPU-Entwicklung mit HIP und ROCm. [6]
- 2026-11-30: Stichtag für die Kennzahlen von Project MOAT: 179 übernommene Repos, 127 bestandene AMD-GPU-Tests, 119 eröffnete Upstream-PRs, 38 zusammengeführt. [1]
- 2026-12-11: AMD veröffentlicht die Ergebnisse von Project MOAT offiziell im ROCm-Blog. [1]

## Quellen

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. veröffentlicht 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (geprüft 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (geprüft 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (geprüft 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (geprüft 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (geprüft 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. veröffentlicht 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (geprüft 2026-12-14; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "AMD Project MOAT." Version 89682a07, 2026-12-14. https://mimirwiki.com/de/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/de/wiki/amd-project-moat](https://mimirwiki.com/de/wiki/amd-project-moat)
