---
title: "MedGemma 2"
subtitle: "Famille de modèles de fondation multimodaux à poids ouverts pour l’IA en santé, publiée par Google en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/medgemma-2
language: fr
page_class: entity
revision_sha256: 824b4843dc81a73cec561169f99906c050339030408c27c877fcc43c38c82213
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/medgemma-2.md
  txt: https://mimirwiki.com/fr/wiki/medgemma-2.txt
  json: https://mimirwiki.com/fr/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/fr/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/medgemma-2](https://mimirwiki.com/fr/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2 est une famille de modèles de fondation multimodaux à poids ouverts pour les développeurs d’IA en santé. Publiée par Google le 3 décembre 2026, elle repose sur Gemma 4 et intègre l’appel natif d’outils médicaux et l’ancrage des réponses dans les données. Elle comprend un modèle serveur à mélange d’experts de 26 milliards de paramètres, dont 4 milliards sont actifs par jeton, et un modèle léger E4B exécutable localement et hors ligne via LiteRT-LM, avec environ 4 à 5 Go de RAM. Google la présente comme une base de développement qui exige un ajustement fin et une validation propres à chaque tâche avant tout usage clinique, et non comme un outil clinique autonome.

MedGemma 2 est une famille de modèles de fondation multimodaux à poids ouverts, capables d’appeler des outils. Fondée sur l’architecture Gemma 4, elle a été publiée par Google le 3 décembre 2026 dans le cadre du programme Health AI Developer Foundations (HAI-DEF) pour aider les développeurs à créer des applications d’IA dans le domaine de la santé.

**Aussi connu sous le nom de:** MedGemma 2 E4B, MedGemma 2 26B MoE

## Faits clés

- **Développeur:** Google (programme HAI-DEF) [5]
- **Date de publication:** 2026-12-03 [6]
- **Architecture de base:** Gemma 4 [5]
- **Variantes du modèle:** E4B (4 milliards de paramètres) et 26B MoE (4 milliards de paramètres actifs par jeton) [3]
- **Environnement d’exécution locale:** LiteRT-LM (environ 4 à 5 Go de RAM pour E4B en 4 bits) [4]

## Informations de base

- **Développeur:** Google / Google Research [2]
- **Programme:** Health AI Developer Foundations (HAI-DEF) [5]
- **Date de publication:** 2026-12-03 [6]
- **Architecture:** Gemma 4 (multimodalité et appel d’outils) [6]
- **Variante pour serveur:** 26B MoE (4 milliards de paramètres actifs, environ 58 Go en bfloat16) [4]
- **Variante pour les appareils en périphérie:** E4B (environ 18 Go en bf16, environ 4 à 5 Go avec LiteRT en 4/8 bits) [4]
- **Déploiement dans le cloud:** Vertex AI Model Garden (HTTPS / traitement par lots) [4]
- **Gouvernance:** Conditions d’utilisation de HAI-DEF [3]

## Variantes et architecture de MedGemma 2

Google a présenté MedGemma 2 le 3 décembre 2026 dans le cadre du programme Health AI Developer Foundations (HAI-DEF). Cette famille repose sur l’architecture Gemma 4 et intègre l’appel natif d’outils médicaux ainsi que l’ancrage des réponses dans les données.[1][5][6] Elle est proposée en deux variantes ajustées pour suivre des instructions et conçues pour des environnements de calcul différents :[3][4]

- **MedGemma 2 26B MoE (A4B)** : modèle à mélange d’experts de 26 milliards de paramètres, dont 4 milliards sont activés par jeton, destiné au déploiement sur serveur. Il nécessite environ 58 Go de mémoire pour l’inférence au format bfloat16 sur 16 bits.[3][4]
- **MedGemma 2 E4B** : modèle multimodal léger de 4 milliards de paramètres, conçu pour les environnements aux ressources limitées et le déploiement local. Il occupe environ 18 Go au format bfloat16 sur 16 bits.[3][4]

## Déploiement dans le cloud et exécution locale hors ligne

Google propose plusieurs modes de déploiement de MedGemma 2 selon l’infrastructure et les exigences de confidentialité.[4][5] Pour préparer un déploiement dans le cloud, les développeurs peuvent faire des essais en local avec les notebooks officiels. Vertex AI Model Garden permet de déployer des points de terminaison HTTPS capables de monter en charge et de lancer des tâches de prédiction par lots.[4]

Pour les usages de santé sur des appareils en périphérie et hors ligne, MedGemma 2 E4B est distribué via Google AI Edge LiteRT-LM au format `.litertlm`, en précision mixte sur 4 et 8 bits. Son exécution sur les plateformes mobiles, de bureau et web mobilise environ 4 à 5 Go de RAM.[4][5] La documentation officielle recommande au moins 8 Go de mémoire GPU dédiée ou 12 Go de mémoire partagée pour exécuter E4B en local. La prise en charge de la variante 26B MoE sur station de travail via LiteRT-LM est encore à l’étude.[5]

## Capacités médicales multimodales et résultats des évaluations de référence

MedGemma 2 traite des textes médicaux et des images de radiologie, d’histopathologie et de dermatologie. Il prend en charge la classification d’images 2D, le suivi de l’évolution des maladies dans le temps et la détection de régions anatomiques d’intérêt.[3][5] Dans la fiche de modèle publiée par Google le 3 décembre 2026, MedGemma 2 26B MoE a obtenu un score F1 macro de 89,8 sur MIMIC-CXR et de 51,2 sur CheXpert CXR, des taux de réponses correctes de 68,0 % sur PathMCQA, de 77,2 % sur US-DermMCQA et de 65,7 % sur le jeu de données longitudinal MS-CXR-T, ainsi qu’un score d’intersection sur union (IoU) de 54,2 pour la détection de boîtes englobantes de structures anatomiques sur Chest ImaGenome. Les résultats de MedGemma 2 E4B étaient respectivement de 86,3, 48,8, 63,3 %, 68,5 %, 65,1 % et 53,7.[3]

## Exigences de validation et limites d’usage clinique

La fiche de modèle et la documentation de Google à l’intention des développeurs précisent que les scores publiés sont issus d’évaluations de référence menées à des fins de recherche et ne constituent pas des mesures de performance clinique validées.[3][4] Avant tout déploiement en conditions réelles, il est attendu des développeurs qu’ils procèdent à l’ajustement fin et à la validation de MedGemma 2 sur leurs propres processus cliniques cibles et jeux de données, conformément aux conditions d’utilisation de HAI-DEF.[3][4]

MedGemma 2 est un modèle de fondation à poids ouverts destiné aux développeurs. Il ne fournit pas de conseils médicaux et ne constitue pas un dispositif médical réglementé. Au 6 décembre 2026, les validations cliniques indépendantes à l’échelle d’établissements, les autorisations réglementaires propres aux produits et les performances auprès de populations de patients diverses restent à confirmer.[3]

## Questions fréquentes

### Quelles sont les différences entre MedGemma 2 E4B et MedGemma 2 26B MoE ?

MedGemma 2 26B MoE est un modèle à mélange d’experts destiné aux serveurs. Il compte 26 milliards de paramètres, dont 4 milliards sont activés par jeton, et nécessite environ 58 Go en bf16. E4B est un modèle léger de 4 milliards de paramètres, également proposé dans une version LiteRT-LM d’environ 4 à 5 Go pour une exécution hors ligne sur des appareils en périphérie. [4][5]

### Les scores d’évaluation de MedGemma 2 peuvent-ils servir de mesures de performance clinique ?

Non. La fiche de modèle de Google précise que les scores publiés proviennent d’évaluations de référence sur des jeux de données de recherche. Les développeurs doivent procéder à l’ajustement fin et à la validation des modèles pour des usages cliniques précis. [3][4]

### MedGemma 2 peut-il fonctionner hors ligne, sans connexion au cloud ?

Oui. La variante MedGemma 2 E4B s’exécute localement et hors ligne via LiteRT-LM sur les plateformes mobiles, de bureau et web, en mobilisant environ 4 à 5 Go de RAM. La prise en charge de 26B MoE sur station de travail via LiteRT-LM est à l’étude. [5]

### MedGemma 2 est-il un dispositif médical autorisé ou une source de conseils médicaux ?

Non. MedGemma 2 est un modèle de fondation destiné aux développeurs et régi par les conditions d’utilisation du programme Health AI Developer Foundations de Google. Tout produit clinique qui en dérive doit faire l’objet d’une validation indépendante et obtenir les autorisations réglementaires applicables. [3]

## Phrases citables

- Google a publié MedGemma 2 le 3 décembre 2026 dans le cadre du programme Health AI Developer Foundations (HAI-DEF). La famille de modèles repose sur l’architecture Gemma 4. [5][6]
- MedGemma 2 est proposé en deux tailles : une variante à mélange d’experts de 26 milliards de paramètres, dont 4 milliards sont actifs par jeton, et une variante légère E4B. [3][4]
- Avec Google AI Edge LiteRT-LM, la version en précision mixte sur 4 et 8 bits de MedGemma 2 E4B s’exécute hors ligne sur les plateformes mobiles, de bureau et web, en mobilisant environ 4 à 5 Go de RAM. [4][5]
- Selon la fiche de modèle de Google, MedGemma 2 26B MoE a obtenu un score F1 macro de 89,8 sur MIMIC-CXR et un score d’intersection sur union (IoU) de 54,2 pour la détection de boîtes englobantes de structures anatomiques sur Chest ImaGenome. [3]
- La documentation de Google sur MedGemma 2 indique qu’il est attendu des développeurs qu’ils procèdent à l’ajustement fin et à la validation du modèle pour des usages précis dans le domaine de la santé, conformément aux conditions d’utilisation de HAI-DEF. [3][4]

## Chronologie

- 2026-01-13: Google lance MedGemma 1.5 4B, qui étend la prise en charge de la tomodensitométrie (TDM), de l’imagerie par résonance magnétique (IRM), de l’histopathologie et des séries de radiographies thoraciques réalisées au fil du temps. [6]
- 2026-03-26: Google annonce les lauréats du MedGemma Impact Challenge sur Kaggle, auquel ont participé plus de 850 équipes. [6]
- 2026-12-03: Google publie MedGemma 2 (E4B et 26B MoE), fondé sur Gemma 4, avec l’appel natif d’outils médicaux et la prise en charge de l’exécution sur des appareils en périphérie via LiteRT-LM. [1][4][6]

## Sources

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. publié 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (consulté 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. publié 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (consulté 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. publié 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (consulté 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. publié 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (consulté 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. publié 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (consulté 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. publié 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (consulté 2026-12-06; tier 3: official site)

*Cette page fournit des informations générales. Pour un diagnostic ou un traitement, consultez un professionnel de santé agréé.*

## Citer cette page

Mimirwiki. "MedGemma 2." Version 824b4843, 2026-12-06. https://mimirwiki.com/fr/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/fr/wiki/medgemma-2](https://mimirwiki.com/fr/wiki/medgemma-2)
