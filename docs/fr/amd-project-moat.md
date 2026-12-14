---
title: "AMD Project MOAT"
subtitle: "Initiative open source d'AMD utilisant des agents de programmation pour porter des dépôts GPU CUDA vers HIP et ROCm"
canonical_url: https://mimirwiki.com/fr/wiki/amd-project-moat
language: fr
page_class: entity
revision_sha256: 466eec54de20823e9d5839629468bd325d2ef0b7a726f49eea3dfe45a43635e2
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/fr/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/fr/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/fr/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/fr/wiki/amd-project-moat](https://mimirwiki.com/fr/wiki/amd-project-moat)

# AMD Project MOAT

> Dans un article technique publié le 11 décembre 2026 présentant les résultats au 30 novembre 2026, AMD indique que Project MOAT a évalué 587 dépôts candidats, en a adopté 179 dans l'organisation GitHub AMD-Ecosystem, a compilé et validé les suites de tests sur GPU AMD pour 127 portages, ouvert 119 demandes de tirage (PR) en amont et obtenu 38 fusions ou intégrations en amont (dont FAISS de Meta et barney et cuBQL de NVIDIA).

AMD Project MOAT est une initiative de portage logiciel et un cadre d'outillage open source (`AMD-Ecosystem/moat`) créés par AMD pour orchestrer des agents de programmation afin de porter des dépôts logiciels GPU CUDA open source vers la pile HIP et ROCm d'AMD.

**Aussi connu sous le nom de:** Project MOAT, AMD-Ecosystem/moat

## Faits clés

- **Développeur:** AMD (ROCm / AMD-Ecosystem) [1]
- **Date d'annonce:** 11 décembre 2026 (données au 30 novembre) [1]
- **Dépôts adoptés et portés:** 179 adoptés ; 127 validés sur GPU [1]
- **PR en amont:** 119 ouvertes ; 38 fusionnées ou intégrées [1]
- **Pile logicielle cible:** HIP et AMD ROCm [2]

## Informations de base

- **Nom du projet:** AMD Project MOAT [1]
- **Organisation:** AMD (AMD-Ecosystem) [1]
- **Pile cible:** HIP / ROCm [2]
- **Agents utilisés:** Agents de programmation grand public (Claude Code, Codex) [1]
- **Portages testés sur GPU:** 127 sur 179 dépôts adoptés (au 30 nov. 2026) [1]
- **PR fusionnées en amont:** 38 sur 119 ouvertes (au 30 nov. 2026) [1]

## Comment Project MOAT utilise HIP, HIPIFY et les agents de programmation

AMD Project MOAT (`AMD-Ecosystem/moat`) est un outil d'orchestration open source conçu pour piloter des agents de programmation standard tels que Claude Code ou Codex tout en enregistrant l'état de portage de chaque dépôt afin de pouvoir reprendre le travail sur d'autres machines.[1] Il s'appuie sur l'interface Heterogeneous-Compute Interface for Portability (HIP) d'AMD, les utilitaires de traduction HIPIFY et la pile de programmation ROCm, qui permettent au code GPU C++ écrit pour CUDA de cibler les GPU AMD parallèlement au matériel NVIDIA.[2][3][4][5][6]

Au-delà de la traduction de code, AMD indique avoir consigné 93 schémas d'anomalies d'exécution (parmi plus de 330 entrées) dans une compétence IA ouverte d'AMD afin de guider les futurs développeurs humains et agents.[1]

## Distinguer achèvement du portage, tests matériels et fusions en amont

Le rapport d'AMD du 11 décembre 2026 (reflétant les chiffres au 30 novembre 2026) distingue les différentes étapes du portage logiciel GPU plutôt que de les traiter comme équivalentes.[1] Sur 587 dépôts candidats examinés, AMD a adopté et dupliqué 179 projets dans l'organisation GitHub AMD-Ecosystem.[1]

Parmi ces 179 projets, 127 portages ont été compilés et ont réussi leurs propres suites de tests sur GPU AMD (dont 105 sur les deux largeurs de wavefront AMD et sous Windows).[1] Ensuite, AMD a ouvert 119 demandes de tirage auprès des mainteneurs d'origine, dont 38 avaient été fusionnées ou intégrées à la date du rapport, notamment FAISS de Meta ainsi que barney et cuBQL de NVIDIA.[1]

## Consommation de jetons et découverte de bogues en amont

AMD a indiqué que la campagne de portage a consommé environ 111 millions de jetons d'agents et rencontré 1 992 échecs de compilation au cours des itérations automatisées.[1] Le processus de test a mis au jour au moins 70 bogues latents dans les projets open source portés, entraîné le dépôt de 45 tickets concernant ROCm et les bibliothèques GPU d'AMD, et révélé 8 bogues de compilateur dans LLVM.[1]

## Maintenance à long terme et performances applicatives non confirmées

Au 14 décembre 2026, la maintenance à long terme des portages fusionnés par les propriétaires externes des dépôts, l'issue des demandes de tirage encore ouvertes ainsi que des benchmarks indépendants de performance et de compatibilité par charge de travail sur l'ensemble des dépôts portés restent non vérifiés.[1]

## Questions fréquentes

### Quelle est la différence entre un portage adopté, la réussite des tests GPU et une fusion en amont dans Project MOAT ?

L'adoption consiste à dupliquer un dépôt dans AMD-Ecosystem (179) ; le test matériel consiste à compiler et à réussir sa suite de tests sur GPU AMD (127) ; la fusion en amont signifie que les mainteneurs du projet d'origine ont accepté la demande de tirage (38 sur 119 ouvertes). [1]

### Vers quelle pile logicielle Project MOAT porte-t-il le code CUDA ?

Project MOAT porte les dépôts CUDA vers la pile logicielle HIP (Heterogeneous-Compute Interface for Portability) et ROCm d'AMD, en complément d'outils comme HIPIFY. [2][3][4][5]

### Quels agents de programmation AMD a-t-il utilisés dans Project MOAT ?

AMD a indiqué que MOAT est un outil open source hébergé dans AMD-Ecosystem/moat qui pilote des agents de programmation standard tels que Claude Code ou Codex tout en enregistrant l'état des projets. [1]

### Quels bogues ont été découverts durant l'effort de portage Project MOAT d'AMD ?

AMD a signalé la découverte d'au moins 70 bogues latents dans les projets portés, le dépôt de 45 tickets concernant ROCm et les bibliothèques GPU d'AMD, et l'identification de 8 bogues dans le compilateur LLVM. [1]

## Phrases citables

- Le 11 décembre 2026, AMD a indiqué que Project MOAT avait examiné 587 dépôts CUDA, en avait adopté 179 dans AMD-Ecosystem et avait obtenu 127 portages réussissant leurs propres suites de tests sur GPU AMD au 30 novembre 2026. [1]
- AMD a ouvert 119 demandes de tirage en amont via Project MOAT, dont 38 étaient fusionnées ou intégrées au 30 novembre 2026, incluant FAISS de Meta et barney et cuBQL de NVIDIA. [1]
- Project MOAT s'appuie sur des outils d'orchestration open source (AMD-Ecosystem/moat) pour piloter des agents de programmation tels que Claude Code ou Codex lors du portage de code CUDA vers AMD HIP et ROCm. [1][2][5]
- AMD a rapporté que Project MOAT a consommé environ 111 millions de jetons d'agents, rencontré 1 992 échecs de compilation et mis au jour au moins 70 bogues latents, 45 tickets ROCm/bibliothèques et 8 bogues du compilateur LLVM. [1]

## Chronologie

- 2026-11-21: AMD publie une version mise à jour du Guide de programmation ROCm pour le développement GPU sous HIP et ROCm. [6]
- 2026-11-30: Date d'arrêté des indicateurs de Project MOAT : 179 dépôts adoptés, 127 tests GPU AMD réussis, 119 PR ouvertes en amont, 38 fusionnées. [1]
- 2026-12-11: AMD annonce publiquement les résultats de Project MOAT sur le blog officiel ROCm. [1]

## Sources

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. publié 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (consulté 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (consulté 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (consulté 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (consulté 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (consulté 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. publié 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (consulté 2026-12-14; tier 3: official site)

## Citer cette page

Mimirwiki. "AMD Project MOAT." Version 466eec54, 2026-12-14. https://mimirwiki.com/fr/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/fr/wiki/amd-project-moat](https://mimirwiki.com/fr/wiki/amd-project-moat)
