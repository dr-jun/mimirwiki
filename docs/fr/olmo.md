---
title: "Olmo (Open Language Model, OLMo)"
subtitle: "Famille de modèles de langage ouverts de l'Allen Institute for AI publiant poids, données d'entraînement et code"
canonical_url: https://mimirwiki.com/fr/wiki/olmo
language: fr
page_class: entity
revision_sha256: d4fa6d2d479cf8e5c0c1b7d03e29a02b5e7c117c52b065248479401715584e84
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/olmo.md
  txt: https://mimirwiki.com/fr/wiki/olmo.txt
  json: https://mimirwiki.com/fr/wiki/olmo.json
  jsonld: https://mimirwiki.com/fr/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/fr/wiki/olmo](https://mimirwiki.com/fr/wiki/olmo)

# Olmo (Open Language Model, OLMo)

> Présentée pour la première fois dans un article de recherche de février 2024, la famille Olmo est développée par Ai2 avec des poids ouverts, les données d'entraînement Dolma et le code d'entraînement. Le 10 décembre 2026, à NeurIPS, Ai2 et Google Cloud ont donné un premier aperçu de la prochaine génération d'Olmo, un modèle à mélange d'experts comptant 72,6 milliards de paramètres au total et 4,1 milliards de paramètres actifs, préentraîné sur 14 billions de jetons en 17,8 jours à l'aide de 3 072 puces Google Cloud TPU v4, le post-entraînement étant en cours pour une sortie visée début 2027.

Olmo (Open Language Model, initialement stylisé OLMo) est une famille de modèles de langage ouverts développée par l'Allen Institute for AI (Ai2), qui publie les poids des modèles ainsi que les données d'entraînement, le code d'entraînement et les protocoles d'évaluation afin de soutenir une recherche reproductible sur les modèles de langage.

**Aussi connu sous le nom de:** Olmo, OLMo, Open Language Model

## Faits clés

- **Développeur:** Allen Institute for AI (Ai2) [1]
- **Premier article:** 1er février 2024 (arXiv:2402.00838) [4]
- **Nouvelle architecture:** MoE 72,6 Md totaux / 4,1 Md actifs (au 2026-12-10) [1]
- **Préentraînement TPU:** 14T de jetons en 17,8 jours (3 072 TPU v4) [1]
- **Sortie visée:** Début 2027 (post-entraînement en cours) (au 2026-12-13) [1]

## Informations de base

- **Développeur:** Allen Institute for AI (Ai2) [1]
- **Sortie initiale:** Février 2024 (article OLMo) [4]
- **Artefacts ouverts:** Poids, données Dolma, code d'entraînement [1]
- **Paramètres (prochain):** 72,6 Md totaux / 4,1 Md actifs par jeton [1]
- **Matériel d'entraînement:** 3 072 puces Google Cloud TPU v4 [1]
- **Étape actuelle:** Post-entraînement (cible début 2027) (au 2026-12-13) [1]

## Mission de science ouverte et lignée du modèle

L'Allen Institute for AI (Ai2) a lancé OLMo (Open Language Model) dans un article du 1er février 2024 (`arXiv:2402.00838`) pour répondre à la fermeture croissante des modèles de langage commerciaux, en publiant les poids avec les données d'entraînement (Dolma), le code d'entraînement et les suites d'évaluation.[1][3][4] Chaque version d'Olmo parue depuis février 2024 inclut ces artefacts afin que les chercheurs externes puissent auditer les données, reproduire les entraînements et étudier directement le comportement du modèle.[1][3]

Avant d'entraîner une nouvelle génération sur TPU, Google Cloud a démontré en septembre 2026 qu'il pouvait reproduire le préentraînement et l'entraînement intermédiaire d'Olmo 3 7B sur Cloud TPU avec MaxText, obtenant des résultats conformes à ceux d'Ai2 sous PyTorch et validant la portabilité de la méthode Olmo.[1][7]

## Architecture MoE de nouvelle génération de décembre 2026

Le 10 décembre 2026, lors de NeurIPS à Atlanta, Ai2 et Google Cloud ont présenté les détails préliminaires de la prochaine version d'Olmo.[1][2][6] Le modèle repose sur une architecture à mélange d'experts (MoE) dotée de 72,6 milliards de paramètres totaux et de 4,1 milliards de paramètres actifs par jeton : chaque couche MoE achemine chaque jeton vers 8 des 256 experts routés ainsi que vers un expert partagé qui traite tous les jetons.[1]

S'appuyant sur Olmo Hybrid, l'architecture combine deux mécanismes d'attention selon un ratio d'attention hybride de 7:1, dans lequel une couche sur huit applique une attention complète sur les jetons précédents.[1] Lors des évaluations préliminaires d'Ai2, le modèle préentraîné a égalé ou dépassé Olmo 3 32B tout en mobilisant environ 70 % de calcul d'entraînement en moins.[1]

## Campagne de préentraînement sur Google Cloud TPU v4

Ai2 a conçu l'architecture du modèle, les données d'entraînement Dolma, le protocole et les évaluations, tandis que Google Cloud a fourni le matériel TPU v4 et collaboré à la co-conception adaptée au matériel à travers JAX, MaxText, Cloud Pathways (contrôleur unique sur 768 hôtes), les noyaux personnalisés Pallas et Google Kubernetes Engine (GKE).[1][5]

En utilisant une seule tranche de 3 072 puces Google Cloud TPU v4, l'équipe a préentraîné le modèle sur 14 billions de jetons en 17,8 jours (422 heures réelles).[1] Sur ces 422 heures, 406,5 heures (96,3 %) ont été consacrées aux étapes d'entraînement, 7,0 heures (1,7 %) aux points de contrôle et à l'évaluation, et 8,4 heures (2,0 %) à la reprise après des redémarrages imprévus, avec une utilisation maximale des FLOPs du modèle (MFU) avoisinant les 30 %.[1]

## Calendrier de sortie et éléments non confirmés

Ai2 a achevé le préentraînement en novembre 2026 et indiqué le 10 décembre 2026 que le post-entraînement était toujours en cours, avec une fenêtre de publication visée début 2027.[1][6]

Au 13 décembre 2026, le nom définitif du modèle de nouvelle génération, sa date de sortie exacte et ses performances finales après post-entraînement ne sont pas encore confirmés, et la réduction d'environ 70 % du calcul d'entraînement correspond à une comparaison interne préliminaire d'Ai2 face à Olmo 3 32B.[1][6]

## Questions fréquentes

### Qu'est-ce qui distingue Olmo des modèles à poids ouverts uniquement ?

Depuis sa première sortie en février 2024, la famille Olmo d'Ai2 publie non seulement les poids du modèle, mais aussi les données d'entraînement (Dolma), le code d'entraînement et les protocoles d'évaluation afin que les chercheurs puissent reproduire et auditer l'ensemble de la chaîne. [1][3][4]

### Quels sont les nombres de paramètres du prochain Olmo annoncé en décembre 2026 ?

Il s'agit d'un modèle à mélange d'experts comptant 72,6 milliards de paramètres au total et 4,1 milliards de paramètres actifs par jeton, qui dirige chaque jeton vers 8 des 256 experts routés plus un expert partagé. [1]

### Comment la nouvelle génération d'Olmo a-t-elle été préentraînée ?

Ai2 et Google Cloud l'ont préentraînée sur 14 billions de jetons en 17,8 jours (422 heures) à l'aide d'une seule tranche de 3 072 puces Google Cloud TPU v4 exécutant JAX, MaxText, Cloud Pathways, Pallas et GKE. [1][5]

### Le modèle Olmo de nouvelle génération est-il déjà publié ?

Non. Au 13 décembre 2026, le post-entraînement est toujours en cours ; Ai2 vise une sortie début 2027, et le nom définitif du modèle ainsi que les scores d'évaluation complets ne sont pas encore confirmés. [1][6]

## Phrases citables

- Ai2 a introduit OLMo pour la première fois dans un article du 1er février 2024 (arXiv:2402.00838) et a publié les poids, les données d'entraînement Dolma et le code d'entraînement pour toute la famille Olmo. [1][3][4]
- Le 10 décembre 2026, Ai2 a dévoilé les premiers résultats de préentraînement de son modèle à mélange d'experts Olmo de nouvelle génération, doté de 72,6 milliards de paramètres totaux et de 4,1 milliards de paramètres actifs par jeton. [1][2][6]
- Le modèle Olmo de nouvelle génération a été préentraîné sur 14 billions de jetons en 17,8 jours à l'aide de 3 072 puces Google Cloud TPU v4 avec JAX, MaxText et Cloud Pathways. [1][5]
- Selon des évaluations préliminaires, Ai2 a fait état de performances équivalentes ou supérieures à celles d'Olmo 3 32B avec environ 70 % de calcul d'entraînement en moins, tandis que le post-entraînement se poursuit vers un objectif début 2027. [1][6]

## Chronologie

- 2024-02-01: Ai2 publie l'article fondateur d'OLMo (arXiv:2402.00838), lançant sa famille de modèles de langage ouverts avec poids, données et code. [4]
- 2026-09-24: Google Cloud publie une étude de cas reproduisant le préentraînement et l'entraînement intermédiaire d'Olmo 3 7B sur TPU avec MaxText. [7]
- 2026-12-10: Ai2 et Google Cloud présentent à NeurIPS les premiers résultats du prochain Olmo MoE 72,6 Md/4,1 Md préentraîné sur 14 billions de jetons avec 3 072 puces TPU v4. [1][2][6]

## Sources

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). publié 2026-12-10. https://allenai.org/blog/google-cloud-neurips (consulté 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (consulté 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (consulté 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). publié 2024-02-01. https://arxiv.org/abs/2402.00838 (consulté 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. publié 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (consulté 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. publié 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (consulté 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. publié 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (consulté 2026-12-13; tier 3: official site)

## Citer cette page

Mimirwiki. "Olmo (Open Language Model, OLMo)." Version d4fa6d2d, 2026-12-13. https://mimirwiki.com/fr/wiki/olmo
---

Canonical page: [https://mimirwiki.com/fr/wiki/olmo](https://mimirwiki.com/fr/wiki/olmo)
