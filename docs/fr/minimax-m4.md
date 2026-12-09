---
title: "MiniMax M4"
subtitle: "Modèle de fondation nativement multimodal à mélange d’experts, lancé par MiniMax en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/minimax-m4
language: fr
page_class: entity
revision_sha256: 351270570ef6b15217242f9a64d90e14a15df17c1e5ff3a6ab52ab9ae3756256
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/minimax-m4.md
  txt: https://mimirwiki.com/fr/wiki/minimax-m4.txt
  json: https://mimirwiki.com/fr/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/fr/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/fr/wiki/minimax-m4](https://mimirwiki.com/fr/wiki/minimax-m4)

# MiniMax M4

> MiniMax M4 est le modèle phare nativement multimodal à mélange d’experts (MoE) présenté par MiniMax le 3 décembre 2026. Il compte 2 740 milliards de paramètres, dont 66 milliards sont activés par jeton, et dispose d’une fenêtre de contexte d’un million de jetons. Il est conçu pour fonctionner sur diverses familles de puces avec des ressources de calcul limitées. Au 6 décembre 2026, il est accessible via l’API MiniMax (0,80 $ US en entrée et 3,10 $ US en sortie par million de jetons), M Plan et MiniMax Code. La publication de ses poids a été annoncée.

MiniMax M4 (identifiant du modèle : MiniMax-M4) est un modèle d’intelligence artificielle nativement multimodal à mélange d’experts (MoE), développé par MiniMax, une entreprise basée à Shanghai. Il compte 2 740 milliards de paramètres au total, dont 66 milliards sont activés par jeton, et dispose d’une fenêtre de contexte d’un million de jetons.

**Aussi connu sous le nom de:** MiniMax-M4

## Faits clés

- **Développeur:** MiniMax (Shanghai, Chine) [7]
- **Date de lancement:** 2026-12-03 (API et plateforme) [3]
- **Nombre de paramètres:** 2 740 milliards au total, dont 66 milliards actifs par jeton (MoE) [1]
- **Fenêtre de contexte:** 1 000 000 de jetons [5]
- **Tarifs de l’API:** 0,80 $ US en entrée et 3,10 $ US en sortie par million de jetons (au 2026-12-03) [4]

## Informations de base

- **Développeur:** MiniMax [1]
- **Identifiant du modèle:** MiniMax-M4 [5]
- **Architecture:** Mélange d’experts (MoE) nativement multimodal [1]
- **Nombre total de paramètres:** 2 740 milliards [1]
- **Paramètres actifs:** 66 milliards par jeton [1]
- **Fenêtre de contexte:** 1 000 000 de jetons [5]
- **Compatibilité de l’API:** Compatible avec les API d’Anthropic et d’OpenAI [5]
- **Disponibilité des poids:** Publication des poids annoncée (au 2026-12-06) [5]

## Architecture de MiniMax M4 et conception sous contraintes de calcul

MiniMax M4 est un modèle nativement multimodal à mélange d’experts (MoE) qui compte 2 740 milliards de paramètres au total et en active 66 milliards par jeton. Cette architecture lui confère une grande capacité tout en évitant, pour chaque jeton, le coût d’inférence associé à un modèle dense.[1][5][7] Sa fenêtre de contexte atteint 1 000 000 de jetons et le paramètre `effort` permet de régler la profondeur du raisonnement.[5]

Dans un billet de recherche publié le 4 décembre 2026, MiniMax indique avoir développé M4 en concevant conjointement le matériel et le logiciel pour plusieurs familles de puces. L’entreprise a introduit des composants architecturaux tels que MSA2 et MFlashKV pour réduire la dépendance à la capacité de la mémoire à large bande passante (HBM), tout en recherchant un équilibre entre l’efficacité de l’entraînement et celle de l’inférence, car l’apprentissage par renforcement et l’évaluation représentaient de 30 % à 40 % des ressources de calcul consacrées à la recherche et au développement.[1]

## Accès à l’API MiniMax M4, tarifs et disponibilité des poids

MiniMax a lancé MiniMax M4 le 3 décembre 2026 via l’API MiniMax, les abonnements M Plan et MiniMax Code. L’API propose des points de terminaison compatibles avec Anthropic (`https://api.minimax.io/anthropic`) et OpenAI (`https://api.minimax.io/v1`).[3][5]

Selon la grille tarifaire publiée par MiniMax le 3 décembre 2026, MiniMax-M4 coûte 0,80 $ US par million de jetons en entrée, 3,10 $ US par million de jetons en sortie et 0,05 $ US par million de jetons lus dans le cache des invites. Pour MiniMax-M3.1-Flash, les tarifs sont de 0,15 $ US en entrée et de 0,60 $ US en sortie par million de jetons.[4] MiniMax présente M4 comme son modèle phare à poids ouverts et tient à jour un dépôt GitHub public qui contient son rapport technique. La documentation officielle indique que les poids téléchargeables seront publiés ultérieurement.[2][5][6]

## Évaluations publiées par le développeur et domaines d’application visés

Selon MiniMax, M4 vise des tâches en plusieurs étapes qui font appel à des outils, notamment la programmation, l’auto-amélioration récursive (RSI), la conception de puces et de circuits analogiques, la finance et les activités d’entreprise, l’utilisation d’ordinateurs, la modélisation 3D, le jeu vidéo et la production vidéo.[1][5][7] D’après VentureBeat, sur les 30 évaluations présentées dans le rapport technique de 78 pages, MiniMax annonce les meilleurs résultats parmi les modèles à poids ouverts sur 27 tests de référence, avec notamment 33,0 sur FrontierCode-AA 2.0, 44,0 sur SWE-Marathon v1.2 et 80,0 sur OSWorld v2.1.[7] Ces chiffres proviennent des évaluations publiées par le développeur. Leur reproduction par des tiers indépendants reste à confirmer.[1][7]

## Éléments non confirmés au 6 décembre 2026

Au 6 décembre 2026, la date exacte de publication des poids téléchargeables de MiniMax M4, les conditions définitives de leur licence et la reproduction des résultats des tests de référence par des tiers indépendants restent à confirmer.[2][5][7]

## Questions fréquentes

### Pourquoi MiniMax M4 compte-t-il moins de paramètres actifs que de paramètres au total ?

MiniMax M4 utilise une architecture à mélange d’experts (MoE) qui compte 2 740 milliards de paramètres au total. Seuls 66 milliards sont activés par jeton, ce qui permet de concilier la capacité du modèle et l’efficacité de l’inférence. [1][7]

### Comment les développeurs peuvent-ils accéder à MiniMax M4 ?

Au 6 décembre 2026, MiniMax M4 est disponible via l’API payante de MiniMax, qui propose des points de terminaison compatibles avec Anthropic et OpenAI, ainsi que via M Plan et MiniMax Code. La mise à disposition des poids ouverts en téléchargement a été annoncée. [5][7]

### Quels sont les tarifs de l’API pour MiniMax-M4 ?

Au 3 décembre 2026, l’API MiniMax facture MiniMax-M4 à 0,80 $ US par million de jetons en entrée, 3,10 $ US par million de jetons en sortie et 0,05 $ US par million de jetons lus dans le cache des invites. [4]

### Les résultats de MiniMax M4 aux tests de référence ont-ils été vérifiés de manière indépendante ?

Non. Les résultats des 30 évaluations proviennent du rapport technique et du billet de blog de MiniMax. Au 6 décembre 2026, leur reproduction par des tiers indépendants reste à confirmer. [1][7]

## Phrases citables

- MiniMax M4 est un modèle nativement multimodal à mélange d’experts qui compte 2 740 milliards de paramètres au total et en active 66 milliards par jeton. Sa fenêtre de contexte est d’un million de jetons. [1][5]
- MiniMax a lancé MiniMax M4 le 3 décembre 2026 via l’API MiniMax, M Plan et MiniMax Code, et a annoncé la publication ultérieure des poids téléchargeables. [3][5]
- Au 3 décembre 2026, l’API MiniMax facture MiniMax-M4 à 0,80 $ US par million de jetons en entrée, 3,10 $ US par million de jetons en sortie et 0,05 $ US par million de jetons lus dans le cache. [4]
- MiniMax indique que l’apprentissage par renforcement et l’évaluation ont représenté de 30 % à 40 % du total des ressources de calcul consacrées à la recherche et au développement de M4. [1]
- Le rapport technique de MiniMax évalue M4 sur 30 tests de référence. Parmi les résultats publiés par le développeur figurent un score de 80,0 sur OSWorld v2.1 et un score de 44,0 sur SWE-Marathon v1.2. [7]

## Chronologie

- 2026-06-01: MiniMax lance MiniMax M3 pour le raisonnement en mode agent, la programmation et les tâches qui nécessitent un contexte long. [3]
- 2026-10-19: MiniMax lance MiniMax M3.1 Flash, un modèle multimodal de programmation à poids ouverts. [3]
- 2026-12-03: MiniMax lance MiniMax M4 sur sa plateforme API, M Plan et MiniMax Code, avec des tarifs de 0,80 $ US en entrée et de 3,10 $ US en sortie par million de jetons. [3][4][5]
- 2026-12-04: MiniMax Research publie un billet technique sur MiniMax M4 qui détaille la conception conjointe du matériel et du logiciel pour plusieurs familles de puces. [1]

## Sources

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. publié 2026-12-04. https://www.minimax.io/blog/m4 (consulté 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (consulté 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. publié 2026-12-03. https://platform.minimax.io/docs/release-notes/models (consulté 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. publié 2026-12-03. https://platform.minimax.io/docs/pricing/overview (consulté 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. publié 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (consulté 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (consulté 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. publié 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (consulté 2026-12-06; tier 2: academic or news)

## Citer cette page

Mimirwiki. "MiniMax M4." Version 35127057, 2026-12-06. https://mimirwiki.com/fr/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/fr/wiki/minimax-m4](https://mimirwiki.com/fr/wiki/minimax-m4)
