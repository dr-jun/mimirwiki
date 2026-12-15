---
title: "DeepSeek-V4.1-Flash"
subtitle: "Famille de modèles multimodaux MoE à poids ouverts de DeepSeek, mise à jour vers DeepSeek-V4.1-Flash-1214 le 14 décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
language: fr
page_class: entity
revision_sha256: 1a0888c65b89d9bdece09d1668d8a5d9614f741f1959646df2e57db33029693c
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash](https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Lancé le 10 septembre 2026 (avec 552B paramètres de base, 196B Engram et une fenêtre de contexte de 1M de tokens) puis mis à jour vers le checkpoint 1017 en octobre, DeepSeek-V4.1-Flash a été remplacé le 14 décembre 2026 par DeepSeek-V4.1-Flash-1214 sur Web, App et API tout en conservant le nom d'API deepseek-flash et sa tarification. Publiée sous licence MIT, la version 1214 améliore l'usage prolongé de l'ordinateur ainsi que les appels parallèles d'outils, et affiche 83.3 sur le sous-ensemble hors ligne de 82 tâches d'OSWorld V2.1.

DeepSeek-V4.1-Flash est une famille de modèles multimodaux à mélange d'experts (MoE) à poids ouverts publiée par DeepSeek sous licence MIT pour les entrées texte et vision, accessible via le nom d'API deepseek-flash.

**Aussi connu sous le nom de:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## Faits clés

- **Développeur:** DeepSeek [1]
- **Dernier checkpoint:** DeepSeek-V4.1-Flash-1214 (14 déc. 2026) (au 2026-12-15) [1]
- **Nom d'API et tarification:** deepseek-flash (inchangés lors de la mise à jour du 14 déc.) (au 2026-12-15) [2]
- **Architecture:** 552B base + 196B Engram (748B au total), MoE [7]
- **Licence et contexte:** Licence MIT / contexte 1M, sortie max. 384K (au 2026-12-15) [4]

## Informations de base

- **Famille de modèles:** DeepSeek-V4.1-Flash [1]
- **Catégorie:** Modèle de langage multimodal MoE [4]
- **Licence:** MIT (poids ouverts sur Hugging Face) [5]
- **Nom de modèle API:** deepseek-flash (pointe vers 1214) [4]
- **Version actuelle:** DeepSeek-V4.1-Flash-1214 (14 déc. 2026) [2]
- **Version précédente:** DeepSeek-V4.1-Flash-1017 (17 oct. 2026) [2]
- **Rapport technique:** arXiv:2609.19969 (17 septembre 2026) [7]
- **Matériel d'entraînement:** Entraînement conjoint sur GPU NVIDIA et Ascend 950DT [2]

## Architecture et répartition des paramètres de DeepSeek-V4.1-Flash

DeepSeek a présenté DeepSeek-V4.1-Flash le 10 septembre 2026 comme un modèle multimodal à mélange d'experts (MoE) doté d'une prise en charge native de la vision, suivi de son rapport technique le 17 septembre 2026 (arXiv:2609.19969) et du checkpoint 1017 le 17 octobre 2026.[1][7] Le rapport technique précise **552 milliards de paramètres de base** et **196 milliards de paramètres Engram** (748 milliards au total), avec une fenêtre de contexte de 1 million de tokens et jusqu'à 384K tokens en sortie sur l'API hébergée.[4][7]

Début décembre 2026, Axel Labs a également démontré l'exécution des poids 1017 (748B paramètres combinés en précision d'origine FP8 + MXFP4) sur un seul GPU RTX 4090 de 24 Go associé à un processeur AMD EPYC 9534 et à 468.1 GiB de RAM hôte résidente.[8]

## Mise à jour DeepSeek-V4.1-Flash-1214, benchmarks et contrôle d'ordinateur

Le 14 décembre 2026, DeepSeek a remplacé la version 1017 par `DeepSeek-V4.1-Flash-1214` sur Web, App et API, en précisant que le modèle a été entraîné conjointement sur des GPU NVIDIA et Ascend 950DT et publié sous licence MIT sur Hugging Face.[1][2][5] Les utilisateurs de l'API continuent d'appeler `deepseek-flash` à tarification inchangée, avec prise en charge des modes avec réflexion (par défaut) et sans réflexion, de la vision et des appels d'outils.[2][4][6]

| Benchmark (déclaré par l'entreprise) | DeepSeek-V4.1-Flash-1214 | Condition de test déclarée | Source |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Scores d'agent de code obtenus avec le harnais Claude Code | [2] |
| Terminal Bench Science 0.1 | 46.5 | Journal des modifications DeepSeek du 14 décembre | [2] |
| SWE-sweep | 13.1 | Scores d'agent de code obtenus avec le harnais Claude Code | [2] |
| OSWorld V2.1 | 83.3 | Sous-ensemble officiel hors ligne (82 tâches, sans accès internet) | [2] |
| THU-ResearchMath | 65.7 | Jeu privé de 65 problèmes de l'Université Tsinghua | [2] |

DeepSeek indique que `1214` réduit le temps d'exécution réel grâce aux appels parallèles d'outils pour des longueurs de sortie comparables et renforce l'usage prolongé de l'ordinateur.[1][2] Le guide d'utilisation de l'ordinateur de DeepSeek sépare explicitement le raisonnement à l'écran et la planification d'actions du modèle du framework d'agent externe et de l'exécuteur local qui détient les autorisations et effectue les actions réelles sur le bureau.[1][3]

## Poids ouverts et accès API de DeepSeek-V4.1-Flash

Les développeurs peuvent soit auto-héberger les poids sous licence MIT `deepseek-ai/DeepSeek-V4.1-Flash-1214` depuis Hugging Face, soit appeler le point de terminaison hébergé `deepseek-flash` via les formats compatibles OpenAI (`https://api.deepseek.com`) ou Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] La page tarifaire de DeepSeek indique pour `deepseek-flash` un contexte de 1M, une sortie maximale de 384K, la sortie JSON, les appels d'outils, l'API Responses et la prise en charge de la vision à des tarifs inchangés (à partir de $0.003 en heures creuses / $0.006 en heures pleines par million de tokens d'entrée avec succès de cache).[4]

## Limites d'évaluation et éléments non vérifiés pour DeepSeek-V4.1-Flash

Tous les résultats de benchmarks du 14 décembre 2026 proviennent des propres notes de version de DeepSeek et reflètent des harnais ou sous-ensembles spécifiques, notamment le sous-ensemble hors ligne de 82 tâches d'OSWorld V2.1 (sans accès internet) et un jeu privé de mathématiques de l'Université Tsinghua.[2] DeepSeek a lui-même indiqué que, bien que 1214 rivalise avec des modèles open source plus volumineux, un écart subsiste par rapport aux principaux modèles propriétaires.[1]

Au 15 décembre 2026, les reproductions indépendantes par des tiers des benchmarks de 1214, les comparaisons sur suites complètes face aux modèles concurrents, les taux de réussite en automatisation bureautique réelle ainsi que la compatibilité avec les frameworks d'agents tiers n'ont pas été vérifiés.[2][3]

## Questions fréquentes

### Qu'est-ce qui a changé dans la mise à jour DeepSeek-V4.1-Flash-1214 du 14 décembre 2026 ?

DeepSeek a remplacé le checkpoint 1017 d'octobre par DeepSeek-V4.1-Flash-1214 sur Web, App et API, en renforçant le contrôle d'ordinateur sur de longues séquences et les appels parallèles d'outils tout en conservant le nom d'API deepseek-flash et la tarification inchangés. [1][2][4]

### Sous quelle licence les poids de DeepSeek-V4.1-Flash-1214 sont-ils publiés ?

La fiche officielle du modèle sur Hugging Face pour deepseek-ai/DeepSeek-V4.1-Flash-1214 indique la licence MIT. [5]

### Comment le score annoncé de 83.3 sur OSWorld V2.1 a-t-il été évalué ?

Le journal des modifications de DeepSeek précise que le score de 83.3 a été évalué sur le sous-ensemble officiel hors ligne de 82 tâches sans accès internet, et aucune reproduction indépendante par un tiers n'a été vérifiée. [2]

### DeepSeek-V4.1-Flash-1214 peut-il contrôler un ordinateur de bureau par lui-même ?

Non. Le guide de contrôle d'ordinateur de DeepSeek distingue l'analyse d'écran et les décisions d'action du modèle d'un framework d'agent externe et d'un programme d'exécution local qui détient les autorisations et effectue les actions sur le bureau. [1][3]

## Phrases citables

- Le 14 décembre 2026, DeepSeek a remplacé DeepSeek-V4.1-Flash-1017 par DeepSeek-V4.1-Flash-1214 sur Web, App et API tout en conservant le nom d'API deepseek-flash et les tarifs inchangés. [1][2][4][6]
- DeepSeek-V4.1-Flash-1214 a été entraîné conjointement sur GPU NVIDIA et Ascend 950DT et publié sur Hugging Face sous licence MIT. [2][5]
- DeepSeek a indiqué que 1214 utilise les appels parallèles d'outils pour réduire la durée réelle des tâches et a obtenu 83.3 sur le sous-ensemble hors ligne de 82 tâches d'OSWorld V2.1 et 61.1 sur Terminal Bench 4.1. [1][2]
- La documentation de contrôle d'ordinateur de DeepSeek distingue le raisonnement du modèle du framework d'agent externe et du programme d'exécution local qui pilote les applications de bureau. [1][3]
- Le rapport technique arXiv:2609.19969 spécifie 552B paramètres de base et 196B paramètres Engram (748B au total), et l'API hébergée prend en charge une fenêtre de contexte de 1M et une sortie maximale de 384K. [4][7]

## Chronologie

- 2026-09-10: DeepSeek lance DeepSeek-V4.1-Flash en tant que modèle multimodal MoE sous licence MIT. [1]
- 2026-09-17: DeepSeek soumet le rapport technique arXiv:2609.19969 détaillant 552B paramètres de base plus 196B Engram et un contexte de 1M. [7]
- 2026-10-17: DeepSeek publie le checkpoint DeepSeek-V4.1-Flash-1017 sur Hugging Face et sur l'API. [1][2]
- 2026-12-03: Axel Labs démontre l'exécution de DeepSeek-V4.1-Flash-1017 sur une RTX 4090 de 24 Go avec 468.1 GiB de RAM serveur. [8]
- 2026-12-14: DeepSeek met à jour Web, App et l'API deepseek-flash vers DeepSeek-V4.1-Flash-1214 sous licence MIT, sans changement de prix et avec un contrôle d'ordinateur amélioré. [1][2][5]

## Sources

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. publié 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (consulté 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. publié 2026-12-14. https://api-docs.deepseek.com/updates/ (consulté 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (consulté 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (consulté 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. publié 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (consulté 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (consulté 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publié 2026-09-17. https://arxiv.org/html/2609.19969 (consulté 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. publié 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (consulté 2026-12-15; tier 3: official site)

## Citer cette page

Mimirwiki. "DeepSeek-V4.1-Flash." Version 1a0888c6, 2026-12-15. https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash](https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash)
