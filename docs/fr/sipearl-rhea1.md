---
title: "SiPearl Rhea1"
subtitle: "Processeur européen à 80 cœurs Arm Neoverse V1 conçu par SiPearl pour le calcul haute performance et les serveurs de centres de données souverains"
canonical_url: https://mimirwiki.com/fr/wiki/sipearl-rhea1
language: fr
page_class: entity
revision_sha256: 078d45dbc1a445f092946f7b61b0ab8468d5c0e7144623b64b353182b83e31ee
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/fr/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/fr/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/fr/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/fr/wiki/sipearl-rhea1](https://mimirwiki.com/fr/wiki/sipearl-rhea1)

# SiPearl Rhea1

> Le SiPearl Rhea1 est un processeur européen de première génération pour serveurs haute performance. Fabriqué selon le procédé N6 de TSMC, il compte 61 milliards de transistors, 80 cœurs Arm Neoverse V1, quatre piles HBM intégrées au boîtier, quatre canaux DDR5 et 104 lignes PCIe Gen5. SiPearl a livré les premiers Rhea1 à Bull en septembre 2026 pour le supercalculateur européen JUPITER. Le 3 décembre 2026, SiPearl et la jeune entreprise néerlandaise Axelera AI ont présenté un serveur d’IA souverain européen associant des Rhea1 à quatre accélérateurs d’IA Europa sur PCIe.

Le SiPearl Rhea1 est un processeur de serveur (CPU) à 80 cœurs Arm Neoverse V1, conçu par SiPearl, entreprise française de semi-conducteurs sans usine de fabrication, dans le cadre de l’European Processor Initiative (EPI). Il est destiné aux supercalculateurs exascale et aux centres de données souverains dédiés à l’intelligence artificielle (IA).

**Aussi connu sous le nom de:** Rhea1, RHEA1, processeur SiPearl Rhea1

## Faits clés

- **Concepteur:** SiPearl (France, projet EPI) [6]
- **Architecture et cœurs:** 80 cœurs Arm Neoverse V1 (ARMv8.4, deux unités SVE de 256 bits par cœur) [4]
- **Procédé et transistors:** TSMC N6, 61 milliards de transistors [4]
- **Mémoire et entrées-sorties:** 4 piles HBM, 4 canaux DDR5 et 104 lignes PCIe Gen5 [4]
- **Déploiements en 2026:** JUPITER (Bull, septembre 2026) et serveur Axelera AI (décembre 2026) (au 2026-12-03) [2]

## Informations de base

- **Concepteur:** SiPearl (fondée en juin 2019) [6]
- **Programme d’origine:** European Processor Initiative (EPI) [4]
- **Procédé de fabrication:** TSMC N6 (61 milliards de transistors) [4]
- **Cœurs et jeu d’instructions:** 80 cœurs Arm Neoverse V1 (ARMv8.4 avec SVE) [4]
- **Hiérarchie des caches:** 64 Ko de cache L1 et 1 Mo de cache L2 par cœur, 80 Mo de cache système (SLC, CMN-700) [4]
- **Sous-système mémoire:** 4 piles HBM intégrées au boîtier et 4 canaux DDR5 [4]
- **Connectivité d’entrées-sorties:** 104 lignes PCIe Gen5 [4]
- **Premier déploiement en calcul haute performance:** Supercalculateur JUPITER (via Bull, septembre 2026) [2]

## Microarchitecture et hiérarchie mémoire du SiPearl Rhea1

SiPearl, concepteur français de semi-conducteurs sans usine de fabrication, a développé le Rhea1 dans le cadre de l’European Processor Initiative (EPI), soutenue par l’Union européenne, à la suite d’un accord de licence conclu avec Arm en avril 2020. Le processeur est fabriqué selon le procédé N6 de TSMC et compte 61 milliards de transistors.[4][6] Il intègre 80 cœurs Arm Neoverse V1 qui implémentent le jeu d’instructions ARMv8.4. Chaque cœur possède deux unités vectorielles de 256 bits (Scalable Vector Extension, SVE), qui prennent en charge les formats FP64 et FP32 pour les simulations scientifiques, ainsi que BF16 et INT8 pour les charges de travail d’IA.[4]

Chaque cœur dispose de caches L1 de 64 Ko et d’un cache L2 privé de 1 Mo. Le réseau maillé Arm CoreLink CMN-700 relie les cœurs à un cache système de 80 Mo (System Level Cache, SLC).[4] Pour répondre aux besoins des applications limitées par la bande passante ou par la capacité mémoire, le Rhea1 associe quatre piles de mémoire à haute bande passante (High Bandwidth Memory, HBM) intégrées au boîtier et quatre canaux DDR5 pouvant accueillir jusqu’à deux modules DIMM chacun. Il offre également 104 lignes PCIe Gen5 pour les accélérateurs, le réseau et le stockage.[4]

## Livraison à Bull pour le supercalculateur européen JUPITER

SiPearl a annoncé en mai 2026 la mise en service initiale des premières puces Rhea1, dont ses ingénieurs ont présenté les détails en octobre 2026. Le 22 septembre 2026, Bull, qui fait partie du groupe Atos, a annoncé que SiPearl lui avait livré les premiers processeurs Rhea1 pour les intégrer à JUPITER, le supercalculateur en service le plus rapide d’Europe.[2][4][5]

Dans les systèmes de calcul haute performance (HPC) comme JUPITER, le Rhea1 assure les fonctions de processeur hôte et de processeur de calcul. Sa bande passante mémoire élevée répond aux besoins des programmes scientifiques qui sollicitent fortement la mémoire, notamment en mécanique des fluides numérique et en modélisation météorologique.[2][4]

## Serveur d’IA souverain européen présenté avec Axelera AI en décembre 2026

Le 3 décembre 2026, lors du Tech Creators Summit au palais de l’Élysée à Paris, SiPearl et Axelera AI, jeune entreprise néerlandaise spécialisée dans les puces, ont présenté un serveur d’IA souverain européen associant des processeurs Rhea1 de SiPearl à des accélérateurs d’IA Europa sur PCIe d’Axelera AI.[1][7]

Dans cette architecture, le Rhea1 sert de processeur hôte généraliste européen et gère l’orchestration du système, la mémoire et les 104 lignes d’entrées-sorties PCIe Gen5. Quatre accélérateurs Europa distincts de 45 watts chacun, connectés en PCIe, prennent en charge les calculs d’inférence d’IA.[4][7] Selon The Register, cette collaboration vise à offrir aux administrations publiques, aux centres de recherche et aux entreprises d’Europe une solution de remplacement aux puces pour serveurs d’IA conçues aux États-Unis. Le journal situe les accélérateurs Europa dans le segment des puces d’inférence à plus faible consommation et réserve la comparaison avec les GPU haut de gamme aux puces destinées à l’entraînement de modèles dans les très grands centres de données.[7]

## Périmètre du déploiement commercial et résultats de tests encore non confirmés

La mise en service initiale des puces Rhea1, les premières livraisons à Bull pour JUPITER et l’annonce du serveur développé avec Axelera AI sont confirmées. Le déploiement commercial à plus grande échelle en est encore à ses débuts.[1][2][4] Au 6 décembre 2026, les volumes de production en série du serveur SiPearl-Axelera AI, les régions de livraison visées, les prix et les résultats de tests indépendants sur les performances et la consommation électrique des systèmes équipés de Rhea1 restent à confirmer.[1][7]

## Questions fréquentes

### Comment les processeurs SiPearl Rhea1 et les accélérateurs Axelera AI se répartissent-ils les tâches dans le nouveau serveur ?

Le Rhea1 sert de processeur hôte Arm à 80 cœurs et gère la mémoire système (HBM et DDR5), les charges de travail et les 104 lignes PCIe Gen5. Quatre accélérateurs Axelera AI Europa sur PCIe de 45 watts chacun prennent en charge les calculs spécialisés d’inférence d’IA. [4][7]

### Quel est le lien entre le déploiement du Rhea1 dans le supercalculateur JUPITER et le serveur d’IA ?

Les deux systèmes utilisent le même processeur de serveur européen, le Rhea1. Bull a reçu les premiers exemplaires en septembre 2026 pour les intégrer à JUPITER, destiné au calcul haute performance. Le serveur présenté le 3 décembre 2026 associe le Rhea1 à des accélérateurs Axelera AI pour des applications d’IA souveraine dans les entreprises et le secteur public. [1][2][7]

### Pourquoi le Rhea1 associe-t-il les mémoires HBM et DDR5 ?

Les quatre piles HBM intégrées au boîtier offrent une bande passante élevée pour les tâches de calcul haute performance limitées par les accès à la mémoire, comme la modélisation météorologique et la mécanique des fluides. Les quatre canaux DDR5 offrent une grande capacité mémoire pour les jeux de données volumineux et les charges de travail sensibles à la latence. [4]

### Les résultats de tests indépendants et les volumes de production en série sont-ils disponibles ?

Non. Au 6 décembre 2026, les résultats des tests indépendants de performances et de consommation électrique, les volumes de production en série du serveur et le calendrier des livraisons commerciales n’avaient pas encore été publiés. [7]

## Phrases citables

- Le SiPearl Rhea1 est un processeur de serveur à 80 cœurs Arm Neoverse V1 développé dans le cadre de l’European Processor Initiative. Il est fabriqué selon le procédé N6 de TSMC et compte 61 milliards de transistors. [4][6]
- Le Rhea1 associe quatre piles HBM intégrées au boîtier, quatre canaux de mémoire DDR5, 80 Mo de cache système, deux unités SVE de 256 bits par cœur et 104 lignes PCIe Gen5. [4]
- Le 22 septembre 2026, Bull a confirmé la livraison des premiers processeurs SiPearl Rhea1 destinés au supercalculateur européen JUPITER. [2]
- Le 3 décembre 2026, SiPearl et Axelera AI ont annoncé un serveur d’IA souverain européen associant des processeurs Rhea1 à quatre accélérateurs d’IA Europa sur PCIe. [1][7]
- Au 6 décembre 2026, les volumes de production en série du serveur d’IA, les régions de livraison et les résultats de tests indépendants sur les performances et la consommation électrique restent à confirmer. [7]

## Chronologie

- 2019-06-01: Philippe Notton fonde SiPearl en France pour commercialiser les technologies issues de l’European Processor Initiative (EPI). [6]
- 2020-04-01: SiPearl signe avec Arm un accord de licence pour utiliser la plateforme Neoverse V1 dans la conception du Rhea1. [6]
- 2026-05-01: SiPearl annonce la mise en service initiale du processeur Rhea1. [5]
- 2026-09-22: Bull annonce avoir reçu les premiers processeurs SiPearl Rhea1 destinés au supercalculateur européen JUPITER. [2]
- 2026-12-03: À Paris, SiPearl et Axelera AI présentent un serveur d’IA souverain européen associant des processeurs Rhea1 à des accélérateurs d’IA Europa. [1][7]

## Sources

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. publié 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (consulté 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). publié 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (consulté 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. publié 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (consulté 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. publié 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (consulté 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. publié 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (consulté 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. publié 2026-08-04. https://sipearl.com/european-processor (consulté 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. publié 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (consulté 2026-12-06; tier 2: academic or news)

## Citer cette page

Mimirwiki. "SiPearl Rhea1." Version 078d45db, 2026-12-06. https://mimirwiki.com/fr/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/fr/wiki/sipearl-rhea1](https://mimirwiki.com/fr/wiki/sipearl-rhea1)
