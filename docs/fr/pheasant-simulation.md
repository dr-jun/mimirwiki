---
title: "Simulation galactique PHEASANT"
subtitle: "Simulation exascale de la Voie lactée étoile par étoile, accélérée par l'IA et indépendante de l'architecture, atteignant 5 400 milliards de particules sur Frontier, Aurora et JUPITER"
canonical_url: https://mimirwiki.com/fr/wiki/pheasant-simulation
language: fr
page_class: concept
revision_sha256: a0140d0f92b434dd94288d9819810e71d3c8560263108febc13f952eda054bec
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/fr/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/fr/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/fr/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/fr/wiki/pheasant-simulation](https://mimirwiki.com/fr/wiki/pheasant-simulation)

# Simulation galactique PHEASANT

> Selon la prépublication du 2 décembre 2026 (arXiv:2612.04351v1, non reproduite indépendamment), PHEASANT a atteint 5 400 milliards de particules (résolution de 0,22 masse solaire), soit environ 10 000 fois plus que les précédents modèles de pointe de la Voie lactée. Sur les trois systèmes exascale testés, les exécutions ont simulé 5 400 milliards de particules à 101 milliards de particules par seconde (GP/s) sur OLCF Frontier (37 908 GPU AMD), 4 800 milliards à 144 GP/s avec un noyau gravitationnel FP32 à 976 PFLOP/s sur Aurora (60 236 GPU Intel) et 2 300 milliards à 135 GP/s sur JSC JUPITER (20 736 GPU NVIDIA). Le débit a presque décuplé par rapport au banc d'essai sur Fugaku (148 900 nœuds, 15 GP/s). Basé sur ASURA-FDPS-ML, il associe des noyaux SYCL/CUDA à un modèle de substitution par IA pour la rétroaction des supernovas.

PHEASANT est un cadre de simulation astrophysique accéléré par l'intelligence artificielle et une collaboration internationale dirigée par Keiya Hirashima (RIKEN, Japon), qui modélise une galaxie de la masse de la Voie lactée jusqu'aux étoiles individuelles à travers de multiples échelles physiques et spatio-temporelles. Décrit dans la prépublication arXiv du 2 décembre 2026 arXiv:2612.04351 (SC26 / finaliste du prix ACM Gordon Bell 2026), il s'exécute de manière portable sur des supercalculateurs à GPU Intel, AMD et NVIDIA.

**Aussi connu sous le nom de:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, Building a Milky Way, Star by Star

## Faits clés

- **Nombre maximal de particules:** 5 400 milliards (Frontier) ; 4 800 milliards (Aurora) ; 2 300 milliards (JUPITER) [rapporté par les auteurs] [2]
- **Débit maximal:** 144 milliards de particules/s (BP/s) sur Aurora (60 236 GPU), noyau de gravité FP32 à 976 PFLOP/s [1]
- **Résolution en masse:** 0,22 masse solaire (échelle de la Voie lactée étoile par étoile) [3]
- **Institution principale:** RIKEN (Wako, Japon) avec des collaborateurs japonais, américains et européens [2]
- **Article et statut:** arXiv:2612.04351v1 (prépublication du 2 déc. 2026 ; SC26 / finaliste du prix Gordon Bell 2026) [1]

## Informations de base

- **Nom du projet:** PHEASANT [3]
- **Premier auteur:** Keiya Hirashima (RIKEN, Japon) [2]
- **Auteurs / Rapport:** 17 auteurs ; RIKEN-iTHEMS-Report-26 [1]
- **Lignée du code:** ASURA-FDPS-ML (N-corps/SPH + modèle de substitution par IA) [4]
- **Portabilité GPU:** SYCL (Intel, AMD), CUDA (NVIDIA), tri arborescent HIP, CPU x86 et Arm [2]
- **Systèmes exascale:** Aurora (Argonne, États-Unis), Frontier (OLCF, États-Unis), JUPITER (JSC, Allemagne) [1]
- **Site du projet:** pheasant-galaxy.org [3]

## Présentation du projet et collaboration internationale

PHEASANT, dont le site officiel arbore le slogan « Building a Milky Way, Star by Star » (Construire une Voie lactée, étoile par étoile), vise à résoudre individuellement les étoiles de façon continue au sein d'un modèle complet de galaxie de la masse de la Voie lactée, couvrant des échelles allant du disque entier (10 kpc × 10 kpc) jusqu'aux régions de formation d'étoiles (500 pc × 500 pc) et aux jeunes associations stellaires (100 pc × 100 pc).[3]

La prépublication du 2 décembre 2026 `arXiv:2612.04351v1` (`RIKEN-iTHEMS-Report-26`, mentionnant SC26 comme référence de publication et « 2026 ACM Gordon Bell Prize Finalist ») répertorie 17 auteurs dirigés par **Keiya Hirashima** (RIKEN, Wako, Japon) aux côtés de collaborateurs de l'**Université de Tokyo** (*The University of Tokyo*), de l'**Université de Kobe** (*Kobe University*), de **Preferred Networks, Inc.**, du **Matsue College**, de l'**Université de Tsukuba** (*University of Tsukuba*), du **Flatiron Institute** (New York, États-Unis) et de l'**Université de Barcelone** (*Universitat de Barcelona*, Espagne), entre autres coauteurs.[1][2] Toutes les valeurs ci-dessous sont des mesures de prépublication rapportées par les auteurs.[1]

## Comparaison du passage à l'échelle sur les supercalculateurs Aurora, Frontier, JUPITER et Fugaku

Plutôt que de se lier à un seul fournisseur de matériel, l'équipe a exécuté des bancs d'essai à pleine échelle sur trois supercalculateurs exascale à GPU et les a comparés à son précédent banc d'essai sur CPU réalisé sur le système japonais Fugaku.[2]

| Système (Lieu / GPU) | Nœuds / GPU | Plus grande exécution (Particules) | Débit (milliards de part./s, BP/s) | Ratio de crête CPU/GPU |
| --- | --- | --- | --- | --- |
| Aurora (US / Intel PVC) | 10 040 / 60 236 | 4 800 milliards | 144 BP/s | 6,4 % |
| Frontier (US / AMD MI250X) | 9 477 / 37 908 | 5 400 milliards | 101 BP/s | 1,9 % |
| JUPITER (DE / NVIDIA GH200) | 5 184 / 20 736 | 2 300 milliards | 135 BP/s | 10,0 % |
| Fugaku (JP / CPU Fujitsu A64FX) | 148 900 nœuds | ~10x plus petit que les nouvelles exécutions | 15 BP/s | CPU uniquement |

Sur Aurora, le noyau d'interaction gravitationnelle a atteint **976 PFLOP/s en FP32** ; le débit global de particules représentait environ trois fois celui d'une précédente simulation N-corps/SPH de référence et près de dix fois le banc d'essai de l'équipe à 1,5 × 10^10 particules/seconde sur Fugaku.[1][2] L'article souligne que Frontier a atteint le plus grand nombre total de particules (**5 400 milliards**, offrant une résolution de 0,22 masse solaire) car la capacité de la mémoire hôte limite le nombre de particules par nœud, et que la mémoire hôte plus importante de Frontier ainsi que son nombre inférieur de processus MPI offraient davantage de marge qu'Aurora.[2][3]

## Conception indépendante de l'architecture et modélisation de substitution par IA

PHEASANT prolonge la base de code antérieure des auteurs, **`ASURA-FDPS-ML`** (`arXiv:2410.23346`), qui répartit les processus MPI en groupes principaux (*Main*) et de réserve (*Pool*) et a introduit un modèle de substitution par IA (*AI surrogate model*) pour la rétroaction des supernovas à courte échelle de temps, réduisant le coût de calcul d'environ 75 % dans cette étude de 2024.[2][4]

Afin de rester **indépendant de l'architecture** (portable d'un fournisseur de matériel à l'autre sans réécrire le moteur physique), le code implémente les noyaux de gravité et d'interaction à la fois en **SYCL** (ciblant les GPU Intel et AMD) et en **CUDA** (ciblant les GPU NVIDIA), complétés par des chemins CPU **x86 et Arm** optimisés pour les interactions hydrodynamiques.[2][3] Pour la construction d'arbres distribués sur les systèmes AMD, l'équipe a accéléré le tri de Morton et la réorganisation des particules à l'aide de HIP, hipCUB et rocPRIM.[2]

## Contexte astrophysique et visualisations

La prépublication situe la modélisation étoile par étoile de la Voie lactée aux côtés d'observations galactiques multi-longueurs d'onde telles que la vue d'ensemble en 3D de la zone moléculaire centrale (*Central Molecular Zone*, CMZ ; `arXiv:2410.17334`), de cadres astrophysiques natifs pour GPU tels que Shamrock (`arXiv:2503.09713`), et de simulations hydrodynamiques cosmologiques à mille milliards de particules (`arXiv:2510.03557`).[5][6][7] Le site officiel `pheasant-galaxy.org` héberge des descriptions du projet ainsi que des films de visualisation issus des simulations PHEASANT.[3]

## Détails non confirmés

Bien que `arXiv:2612.04351v1` mentionne le statut de finaliste `2026 ACM Gordon Bell Prize Finalist` et indique une référence SC26 (`10.1109/SC51908.2026.00007`), les sources citées ne précisent pas si l'article a remporté le prix Gordon Bell, et ne contiennent ni reproductions indépendantes des bancs d'essai par des tiers, ni calendrier de diffusion publique pour l'ensemble des données brutes de simulation à 5 400 milliards de particules.[1][2][3]

## Questions fréquentes

### Combien de particules supplémentaires PHEASANT simule-t-il par rapport aux modèles antérieurs de la Voie lactée ?

Sa plus grande exécution a atteint 5 400 milliards de particules avec une résolution de 0,22 masse solaire, soit environ 10 000 fois plus de particules que les précédentes simulations de pointe de la Voie lactée selon les auteurs. [1][2]

### Quel supercalculateur a exécuté 5 400 milliards de particules contre 144 milliards de particules par seconde ?

OLCF Frontier (37 908 GPU AMD) a traité le plus grand nombre de particules avec 5 400 milliards de particules (101 milliards de particules/s). Aurora (60 236 GPU Intel) a atteint le débit le plus élevé à 144 milliards de particules/s avec 4 800 milliards de particules, tandis que JSC JUPITER (20 736 GPU NVIDIA) a atteint 135 milliards de particules/s avec 2 300 milliards de particules. [2]

### Comment le modèle de substitution par IA accélère-t-il la rétroaction des supernovas ?

Au lieu d'intégrer directement à chaque pas de temps des simulations coûteuses d'explosions de supernovas à courte échelle temporelle, PHEASANT s'appuie sur ASURA-FDPS-ML, qui utilise un modèle de substitution entraîné pour approximer la rétroaction des supernovas, réduisant le coût de calcul d'environ 75 % dans l'étude de 2024. [3][4]

### Que signifie la conception indépendante de l'architecture dans PHEASANT ?

Cela signifie que le cadre de simulation s'exécute efficacement sur des GPU et CPU de différents fournisseurs sans être enfermé dans l'écosystème d'un constructeur unique, en combinant SYCL, CUDA, des bibliothèques de tri HIP ainsi que des noyaux CPU optimisés pour x86 et Arm. [2][3]

### Où les lecteurs peuvent-ils consulter les visualisations et les détails techniques de PHEASANT ?

Les visualisations et les résumés du projet sont hébergés sur le site officiel pheasant-galaxy.org, tandis que la méthodologie technique complète et les tableaux de performance figurent dans la prépublication en libre accès arXiv:2612.04351v1. [2][3]

## Phrases citables

- Les exécutions rapportées par les auteurs dans arXiv:2612.04351v1 ont atteint 5 400 milliards de particules à 101 milliards de particules/s (BP/s) sur Frontier (37 908 GPU), 4 800 milliards de particules à 144 BP/s sur Aurora (60 236 GPU) et 2 300 milliards de particules à 135 BP/s sur JUPITER (20 736 GPU). [2]
- Sur Aurora, le noyau de gravité FP32 a atteint 976 PFLOP/s, ce qui représente un gain de débit presque décuplé par rapport au précédent banc d'essai de l'équipe à 15 BP/s sur Fugaku. [1][2]
- PHEASANT utilise SYCL, CUDA, le tri arborescent HIP/hipCUB/rocPRIM et l'hydrodynamique sur CPU x86/Arm pour fonctionner sur des supercalculateurs équipés de GPU Intel, AMD et NVIDIA. [2][3]
- Le modèle de substitution sous-jacent ASURA-FDPS-ML a réduit le coût de calcul de la rétroaction des supernovas d'environ 75 % dans la prépublication de l'équipe en 2024 (arXiv:2410.23346). [4]

## Chronologie

- 2024-10: Hirashima et al. publient arXiv:2410.23346, introduisant la modélisation de substitution ASURA-FDPS-ML pour la rétroaction des supernovas (réduction des coûts d'environ 75 %). [4]
- 2025-03: La prépublication du cadre SPH sur GPU en SYCL Shamrock (arXiv:2503.09713) paraît dans le contexte plus large de l'astrophysique exascale. [6]
- 2025-10: Une prépublication d'hydrodynamique cosmologique à mille milliards de particules (arXiv:2510.03557) fournit un point de comparaison de performance. [7]
- 2026-12-02: L'équipe dirigée par le RIKEN publie arXiv:2612.04351v1, présentant des exécutions PHEASANT allant jusqu'à 5 400 milliards de particules (Frontier) et 144 milliards de particules/s (Aurora). [1][2]

## Sources

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. publié 2026-12-02. https://arxiv.org/abs/2612.04351 (consulté 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. publié 2026-12-02. https://arxiv.org/html/2612.04351v1 (consulté 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (consulté 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. publié 2024-10. https://arxiv.org/abs/2410.23346 (consulté 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. publié 2024-10. https://arxiv.org/abs/2410.17334 (consulté 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. publié 2025-03. https://arxiv.org/abs/2503.09713 (consulté 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. publié 2025-10. https://arxiv.org/abs/2510.03557 (consulté 2026-12-26; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Simulation galactique PHEASANT." Version a0140d0f, 2026-12-26. https://mimirwiki.com/fr/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/fr/wiki/pheasant-simulation](https://mimirwiki.com/fr/wiki/pheasant-simulation)
