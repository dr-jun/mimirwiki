---
title: "Nanolize (NVlabs/nanolize)"
subtitle: "Cadriciel open source sous licence Apache-2.0 de NVIDIA Research conçu pour réduire la taille des bases de code destinées aux agents de programmation par IA et produire des films 3D via Nano Code2Video"
canonical_url: https://mimirwiki.com/fr/wiki/nanolize
language: fr
page_class: entity
revision_sha256: 837935404a6385d6383ca433df7ab8a6283f24dd319f10899eefc5cc0af4f262
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/nanolize.md
  txt: https://mimirwiki.com/fr/wiki/nanolize.txt
  json: https://mimirwiki.com/fr/wiki/nanolize.json
  jsonld: https://mimirwiki.com/fr/wiki/nanolize.jsonld
translations:
  en: https://mimirwiki.com/wiki/nanolize
  ko: https://mimirwiki.com/ko/wiki/nanolize
  ja: https://mimirwiki.com/ja/wiki/nanolize
  zh: https://mimirwiki.com/zh/wiki/nanolize
  es: https://mimirwiki.com/es/wiki/nanolize
  de: https://mimirwiki.com/de/wiki/nanolize
  pt: https://mimirwiki.com/pt/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  it: https://mimirwiki.com/it/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/fr/wiki/nanolize](https://mimirwiki.com/fr/wiki/nanolize)

# Nanolize (NVlabs/nanolize)

> Publié par NVIDIA Research (NVlabs) en décembre 2026 sous licence Apache-2.0, Nanolize sépare la réécriture de dépôts de la vérification en figeant des tests de comportement sur le code d'origine avant d'évaluer les réécritures compactes. Dans la prépublication arXiv du 7 décembre 2026 (arXiv:2612.10354, non évaluée par les pairs), les auteurs rapportent une baisse moyenne des jetons de code de 45,3 % sur neuf dépôts (715 tests figés) et de 58,8 % sur 14 autres dépôts en sept langages (603 tests), ainsi qu'une réduction de 36,0 % sur la démonstration Detectron2 (222 tests). Au 26 décembre 2026, le dépôt GitHub comptait 3 363 étoiles, 249 forks et aucune version étiquetée.

Nanolize (NVlabs/nanolize) est un cadriciel open source sous licence Apache-2.0 publié par NVIDIA Research en décembre 2026 qui utilise des agents d'IA pour réécrire des dépôts logiciels en bases de code plus compactes tout en préservant leur comportement, afin de réduire le coût en jetons (tokens) et la charge cognitive des agents de programmation. Le même dépôt inclut également Nano Code2Video, une compétence (skill) et un environnement d'orchestration multi-agents Slurm qui génère des films 3D sous Blender à partir de briefs écrits.

**Aussi connu sous le nom de:** nanolize, NVlabs/nanolize, Nano Code2Video

## Faits clés

- **Développeur et licence:** NVIDIA Research (NVlabs), Apache-2.0 [5]
- **Rapport technique:** arXiv:2612.10354 (prépublication du 7 déc. 2026, non évaluée par les pairs) [1]
- **Métriques du dépôt:** 3 363 étoiles, 249 forks, 0 version étiquetée (au 26 déc. 2026) (au 2026-12-26) [3]
- **Réduction de jetons rapportée par les auteurs:** 45,3 % moy. (9 dépôts), 58,8 % moy. (14 dépôts) ; démo Detectron2 -36,0 % (222 tests) [1]
- **Outils compagnons inclus:** nano-skill et Nano Code2Video (skill + environnement multi-agents Slurm) [4]

## Informations de base

- **Nom:** Nanolize (NVlabs/nanolize) [3]
- **Organisation:** NVIDIA Research (NVlabs) [5]
- **Licence:** Licence Apache 2.0 [5]
- **Langage principal:** Python [3]
- **Création du dépôt:** 4 décembre 2026 [3]
- **Versions étiquetées:** Aucune publiée (au 26 décembre 2026) [7]
- **Prépublication:** arXiv:2612.10354v1 (7 décembre 2026) [2]
- **Auteur principal:** Yukang Chen (avec 13 coauteurs, dont Song Han) [1]

## Présentation de Nanolize et séparation entre réécriture et vérification

Nanolize (`NVlabs/nanolize`) a été créé sur GitHub le 4 décembre 2026 sous la **licence Apache 2.0** (copyright NVIDIA Corporation & Affiliates) afin de limiter l'embonpoint logiciel qui augmente les coûts en jetons lorsque des agents de programmation par IA lisent, modifient et exécutent des dépôts.[3][5] La prépublication associée, *Nanolize Code with Agents* (`arXiv:2612.10354`, soumise le 7 décembre 2026 par Yukang Chen, Weian Mao, Yi Ge et 11 coauteurs dont Song Han), soutient que la simple réduction du nombre de lignes laisse subsister des couches de compatibilité, des branches optionnelles et des abstractions dispersées.[1][2]

À la place, Nanolize sépare la **réécriture** de la **vérification**.[1] Un agent reconstruit le dépôt cible de zéro à partir d'une spécification comportementale dérivée de la base de code d'origine (en conservant soit toutes les fonctionnalités, soit un sous-ensemble choisi), tandis que les tests et les sorties de référence du dépôt initial sont renforcés et figés sous forme de vérifications comportementales avant que le moindre code réécrit ne soit testé.[1] Le dépôt fournit également `nano-skill`, décrit comme aidant les agents à écrire un code épuré dès le départ.[4]

## Réduction du code rapportée par les auteurs et résultats sur Detectron2

Tous les résultats quantitatifs publiés proviennent de la prépublication arXiv des auteurs datée du 7 décembre 2026 et de la page officielle du projet, et non d'évaluations indépendantes menées par des tiers.[1][6]

- **Neuf dépôts open source** : la taille moyenne du code mesurée en jetons a diminué de **45,3 %**, tout en réussissant l'ensemble des **715 vérifications comportementales figées**.[1]
- **14 dépôts supplémentaires (sept langages, dont C, C++, Rust et Go)** : la taille moyenne du code a diminué de **58,8 %**, en réussissant l'ensemble des **603 vérifications comportementales figées**.[1]
- **Démonstration du projet sur Detectron2** : sur la page officielle du projet, la réécriture de Detectron2 a réduit les **576 472** jetons d'origine de **36,0 %** tout en validant **222** vérifications comportementales.[6]
- **Compréhension en aval par les agents** : sur des tâches distinctes de compréhension de Detectron2, la prépublication rapporte que les agents de programmation ont consommé **36,5 % de jetons en moins** en utilisant la base de code réécrite par rapport à l'originale.[1]

## Compétence, harnais d'orchestration et coûts de production rapportés pour Nano Code2Video

Outre la simplification de code, le dépôt `NVlabs/nanolize` comprend **Nano Code2Video**, qui transforme un brief écrit en un film rendu avec Blender via une compétence mono-agent (`nano-code2video/skill/`) ou un environnement d'orchestration multi-agents sous Slurm (`nano-code2video/harness/`).[4] Le fichier README du projet publie les chiffres suivants, déclarés par les auteurs, pour sept productions de démonstration individuelles.[4]

| Film | Durée | Sessions d'agents | Jetons (M) | Coût du modèle (USD) | Heures GPU |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232 s | 14 271 | 23 381 | 14 660,39 $ | 500,43 |
| Rally in the Rain | 40 s | 515 | 6 281 | 4 518,60 $ | 731,30 |
| Space Elevator | 28 s | 1 103 | 1 833 | 1 211,43 $ | 39,44 |
| Nano Interstellar | 30 s | 761 | 1 039 | 703,72 $ | 25,40 |
| The Last Bowl | 30 s | 364 | 1 088 | 691,30 $ | 41,18 |
| Relay Station | 15 s | 172 | 598 | 376,60 $ | 22,81 |
| The Watchmaker | 15 s | 181 | 548 | 358,44 $ | 25,08 |

Le README précise explicitement que ces chiffres correspondent à des **productions individuelles** : le décompte des agents suit les sessions ayant une utilisation enregistrée, le coût des modèles s'appuie sur les tarifs historiques des API et **exclut les frais de GPU**, et les heures GPU comptabilisent la capacité allouée, y compris les temps d'inactivité entre les rendus.[4]

## Licence, état du dépôt et versions publiées

Le dépôt `NVlabs/nanolize` est distribué sous la **licence Apache 2.0**, qui autorise l'utilisation commerciale, la modification et la redistribution sous réserve des conditions habituelles de mention et d'attribution propres à la licence Apache-2.0.[5] Au 26 décembre 2026, le dépôt GitHub indiquait Python comme langage principal, **3 363 étoiles**, **249 forks** et **13 tickets ouverts (issues)**.[3] La page officielle des versions (releases) sur GitHub ne comportait **aucune version étiquetée**, ce qui signifie que les utilisateurs suivent la branche continue `main` ainsi que des branches de démonstration spécifiques telles que `code2video-apollo-11` et `code2video-rally`.[4][7]

## Réserves scientifiques et éléments non vérifiés

Le rapport technique associé (`arXiv:2612.10354v1`) est une **prépublication**, et son acceptation dans une conférence ou une revue à comité de lecture n'a pas été confirmée.[1][2] Au 26 décembre 2026, aucune reproduction indépendante par des tiers des pourcentages de réduction de jetons annoncés (45,3 %, 58,8 %, 36,0 % et 36,5 %) ni des coûts et heures GPU de Nano Code2Video n'avait été publiée ou vérifiée.[1][4][6] Les nombres d'étoiles, de forks et de tickets GitHub évoluent au fil du temps et reflètent un instantané pris le 26 décembre 2026.[3]

## Questions fréquentes

### En quoi Nanolize diffère-t-il d'une compression de code ou d'un remaniement (refactoring) ordinaire ?

Nanolize réécrit un dépôt de zéro à partir d'une spécification comportementale au lieu de raccourcir les lignes existantes. Il fige des vérifications comportementales issues de la base de code d'origine avant de tester la réécriture, dans le but d'éliminer les couches optionnelles et les abstractions dispersées qui gonflent les coûts en jetons des agents de programmation par IA. [1]

### Dans quelle mesure Nanolize réduit-il le nombre de jetons, et ces chiffres sont-ils vérifiés de manière indépendante ?

Dans la prépublication arXiv du 7 décembre 2026 et sur la page du projet, les auteurs rapportent une réduction moyenne de 45,3 % sur neuf dépôts (715 tests), de 58,8 % sur 14 dépôts en sept langages (603 tests) et de 36,0 % sur la démonstration Detectron2 (222 tests). Tous ces chiffres sont communiqués par les auteurs, et aucune reproduction indépendante n'a été confirmée. [1][6]

### Nanolize peut-il être utilisé gratuitement dans des projets commerciaux ?

Oui, selon les termes de la licence Apache 2.0 présente dans le dépôt, qui autorisent l'utilisation commerciale, la modification et la redistribution moyennant les exigences habituelles d'attribution et de mention. [5]

### Qu'est-ce que Nano Code2Video au sein du dépôt Nanolize ?

Il s'agit d'une compétence mono-agent et d'un environnement d'orchestration multi-agents sous Slurm compagnons qui transforment des briefs écrits en films d'animation 3D rendus sous Blender. Le README rapporte des chiffres pour des productions de démonstration individuelles telles qu'Apollo 11 (232 secondes, 14 660,39 $ de coût de modèle hors frais de GPU, et 500,43 heures GPU allouées). [4]

### Nanolize dispose-t-il d'une version stable étiquetée ou d'un article évalué par les pairs ?

Non. Au 26 décembre 2026, la page des versions GitHub ne répertoriait aucune version étiquetée, et le document arXiv:2612.10354v1 est une prépublication sans acceptation confirmée par un comité de lecture. [1][7]

## Phrases citables

- NVlabs/nanolize est distribué sous la licence Apache 2.0 (copyright 2026 NVIDIA Corporation & Affiliates) et ne comptait aucune version étiquetée sur GitHub au 26 décembre 2026. [5][7]
- La prépublication arXiv:2612.10354 du 7 décembre 2026 sépare la réécriture de la vérification en figeant des tests de comportement sur la base de code d'origine avant d'évaluer les implémentations réécrites. [1][2]
- Les auteurs rapportent des réductions moyennes de jetons de code de 45,3 % sur neuf dépôts (715 tests figés) et de 58,8 % sur 14 dépôts supplémentaires en sept langages (603 tests), ainsi que 36,5 % de jetons en moins en aval sur des tâches de compréhension de Detectron2. [1]
- La page officielle du projet présente la démonstration de réécriture de Detectron2 comme réduisant les 576 472 jetons d'origine de 36,0 % tout en validant 222 vérifications comportementales. [6]
- Les coûts des démonstrations Nano Code2Video figurant dans le README (comme Apollo 11 avec un coût de modèle de 14 660,39 $ et 500,43 heures GPU) correspondent à des journaux de productions individuelles basés sur des tarifs historiques et excluant les frais de GPU. [4]

## Chronologie

- 2026-12-04: NVIDIA Research crée le dépôt GitHub NVlabs/nanolize sous licence Apache-2.0. [3][5]
- 2026-12-07: Yukang Chen et 13 coauteurs soumettent la prépublication « Nanolize Code with Agents » (arXiv:2612.10354v1). [1][2]
- 2026-12-26: NVlabs/nanolize totalise 3 363 étoiles, 249 forks et 0 version étiquetée sur GitHub. [3][7]

## Sources

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. publié 2026-12-07. https://arxiv.org/abs/2612.10354 (consulté 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. publié 2026-12-07. https://arxiv.org/html/2612.10354v1 (consulté 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (consulté 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (consulté 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (consulté 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (consulté 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (consulté 2026-12-26; tier 3: official site)

## Citer cette page

Mimirwiki. "Nanolize (NVlabs/nanolize)." Version 83793540, 2026-12-26. https://mimirwiki.com/fr/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/fr/wiki/nanolize](https://mimirwiki.com/fr/wiki/nanolize)
