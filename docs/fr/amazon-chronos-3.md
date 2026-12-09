---
title: "Amazon Chronos-3"
subtitle: "Famille de modèles de fondation d’Amazon pour la prévision probabiliste de séries temporelles, sous licence Apache 2.0"
canonical_url: https://mimirwiki.com/fr/wiki/amazon-chronos-3
language: fr
page_class: entity
revision_sha256: e9771a1e6733d79ab2350a5ba3d95dcbec398e83c5c9809e7b372897e43c3257
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/fr/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/fr/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/fr/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/fr/wiki/amazon-chronos-3](https://mimirwiki.com/fr/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Disponible en cinq tailles, de chronos-3-tiny (25 millions de paramètres) à chronos-3-large (1,5 milliard), Chronos-3 réalise des prévisions univariées, multivariées ou tenant compte de covariables, sans entraînement spécifique à la tâche (zero-shot). Par rapport à Chronos-2, le contexte maximal passe de 8 192 à 32 768 pas de temps et le nombre de niveaux de quantiles de 21 à 103 (de 0,001 à 0,999). Chronos-3 peut ajuster ses prévisions à partir de descriptions d’événements qu’un grand modèle de langage (LLM) distinct convertit en texte structuré. Il peut aussi prévoir directement la distribution de la somme, du maximum ou du minimum. Le billet d’annonce, le tag GitHub v3.0.0, le paquet PyPI 3.0.0 et les fiches Hugging Face sont datés du 4 décembre 2026. L’entrée de la rubrique News du README est datée du 6 décembre 2026.

Amazon Chronos-3 est une famille de modèles de fondation à poids ouverts pour la prévision probabiliste de séries temporelles (TSFM), publiée par Amazon Science en décembre 2026 sous licence Apache 2.0.

**Aussi connu sous le nom de:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## Faits clés

- **Développeur:** Amazon Science [1]
- **Date de sortie:** 4 décembre 2026 (rubrique News du README : 6 décembre) [2]
- **Licence:** Apache 2.0 [2]
- **Tailles des modèles:** 5 tailles (25, 46, 156 et 473 millions, et 1,5 milliard de paramètres) [2]
- **Contexte maximal:** 32 768 pas de temps [5]
- **Niveaux de quantiles:** 103 niveaux (de 0,001 à 0,999) [1]

## Informations de base

- **Développeur:** Amazon Science [1]
- **Première publication:** 4 décembre 2026 (v3.0.0) [3]
- **Prédécesseurs:** Chronos (2024), Chronos-2 [7]
- **Tailles des modèles:** De tiny (25 millions de paramètres) à large (1,5 milliard) [2]
- **Longueur du contexte:** Jusqu’à 32 768 pas de temps [5]
- **Quantiles:** 103 niveaux (de 0,001 à 0,999) [1]
- **Licence:** Apache 2.0 [2]

## Présentation et dates de publication

Dans la continuité du cadre de prévision de séries temporelles Chronos, présenté sur arXiv en mars 2024 (arXiv:2403.07815), et de son successeur Chronos-2, Amazon Science a publié Chronos-3, une famille de modèles à poids ouverts sous licence Apache 2.0.[1][7] Le billet d’annonce d’Amazon Science, le tag de version `v3.0.0` du dépôt GitHub `chronos-forecasting`, le paquet PyPI `3.0.0` et les fiches des modèles sur Hugging Face sont datés du 4 décembre 2026. La rubrique News du README du dépôt GitHub indique le 6 décembre 2026.[1][2][3][4][5][6]

## Gamme de modèles et capacités accrues

Chronos-3 se décline en cinq tailles pour des déploiements allant des appareils en périphérie du réseau aux centres de données : `chronos-3-tiny` (25 millions de paramètres, 49,5 Mo), `chronos-3-mini` (46 millions, 92,9 Mo), `chronos-3-small` (156 millions, 311 Mo), `chronos-3-base` (473 millions, 947 Mo) et `chronos-3-large` (1,5 milliard, 3,02 Go).[2][5][6] Les modèles réalisent des prévisions probabilistes univariées, multivariées ou tenant compte de covariables, sans entraînement spécifique à la tâche (zero-shot). Par rapport à Chronos-2, Chronos-3 quadruple la taille maximale de la fenêtre de contexte, qui passe de 8 192 à 32 768 pas de temps, et affine la restitution des prévisions probabilistes en passant de 21 quantiles à 103 niveaux de quantiles compris entre 0,001 et 0,999.[1][2][5]

## Ajustement en langage naturel et prévision d’agrégats

Chronos-3 introduit deux fonctionnalités majeures. La première permet de tenir compte d’éléments qualitatifs comme les jours fériés, les promotions ou les ruptures d’approvisionnement. Dans le système d’Amazon, un grand modèle de langage distinct convertit les descriptions libres de ces événements en texte structuré. Chronos-3 traite ce texte avec l’historique numérique pour ajuster ses prévisions.[1][2]

La seconde permet de prévoir directement les distributions de probabilité de statistiques calculées sur l’horizon de prévision, comme la somme, le maximum ou le minimum. Cette approche dispense d’agréger a posteriori, par la méthode de Monte-Carlo, des échantillons générés pas à pas.[1][2][5]

## Limites actuelles et questions ouvertes

Dans sa documentation de lancement, Amazon indique que l’ajustement fin (fine-tuning) de Chronos-3 sera disponible prochainement. L’inférence sans entraînement spécifique à la tâche (zero-shot) reste donc le principal mode d’utilisation pris en charge par `chronos-forecasting` v3.0.0.[2][3] L’ajustement en langage naturel fait appel à un LLM externe pour structurer les informations propres au domaine avant de les transmettre à Chronos-3. Au 7 décembre 2026, la précision en conditions réelles de production, la latence et le coût de bout en bout, la sensibilité aux erreurs de conversion du LLM et le calendrier exact de prise en charge de l’ajustement fin restent à confirmer.[1][2]

## Questions fréquentes

### Comment fonctionne l’ajustement des prévisions en langage naturel dans Chronos-3 ?

Un LLM distinct transforme les descriptions libres d’événements tels que les jours fériés ou les promotions en texte structuré. Chronos-3 traite ensuite ce texte avec les séries temporelles numériques pour ajuster sa prévision probabiliste. [1][2]

### Chronos-3 prend-il en charge l’ajustement fin dans la version 3.0.0 ?

Pas encore. La documentation de lancement d’Amazon indique que l’ajustement fin sera disponible prochainement. La version 3.0.0 se concentre donc sur les prévisions univariées, multivariées ou tenant compte de covariables, sans entraînement spécifique à la tâche (zero-shot). [2][3]

### Quelles tailles de modèles la famille Chronos-3 comprend-elle ?

Les poids de Chronos-3 sont disponibles sous licence Apache 2.0 en cinq tailles : tiny (25 millions de paramètres, 49,5 Mo), mini (46 millions, 92,9 Mo), small (156 millions, 311 Mo), base (473 millions, 947 Mo) et large (1,5 milliard, 3,02 Go). [2][5][6]

### Quelles améliorations Chronos-3 apporte-t-il par rapport à Chronos-2 ?

Chronos-3 porte la longueur maximale du contexte de 8 192 à 32 768 pas de temps et le nombre de niveaux de quantiles de 21 à 103 (de 0,001 à 0,999). Il ajoute l’ajustement des prévisions en langage naturel et la prévision directe d’agrégats. [1][2][5]

## Phrases citables

- Amazon Chronos-3 est publié sous licence Apache 2.0 en cinq tailles : tiny (25 millions de paramètres), mini (46 millions), small (156 millions), base (473 millions) et large (1,5 milliard). [2][5][6]
- Chronos-3 porte la longueur maximale du contexte de 8 192 pas de temps dans Chronos-2 à 32 768, et le nombre de niveaux de quantiles de 21 à 103, de 0,001 à 0,999. [1][2][5]
- Chronos-3 permet d’ajuster les prévisions en langage naturel grâce à un LLM externe qui convertit les descriptions d’événements en texte structuré. Il peut aussi prévoir directement des agrégats comme la somme, le maximum et le minimum. [1][2]
- Au 7 décembre 2026, la précision en production en présence d’erreurs de conversion du LLM externe, le coût de mise à disposition des prévisions de bout en bout et la date de disponibilité de l’ajustement fin de Chronos-3 restent à confirmer. [1][2]

## Chronologie

- 2024-03-12: Des chercheurs d’Amazon publient l’article fondateur de Chronos (arXiv:2403.07815), consacré à l’utilisation d’architectures de modèles de langage préentraînés pour la prévision de séries temporelles. [7]
- 2026-12-04: Amazon Science publie le billet d’annonce de Chronos-3, la version v3.0.0 sur GitHub, le paquet 3.0.0 sur PyPI et les poids des cinq modèles sous licence Apache 2.0 sur Hugging Face. [1][3][4][5][6]
- 2026-12-06: L’annonce de la sortie de Chronos-3 paraît dans la rubrique News du README du dépôt GitHub chronos-forecasting. [2]

## Sources

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. publié 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (consulté 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). publié 2026-12-06. https://github.com/amazon-science/chronos-forecasting (consulté 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). publié 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (consulté 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). publié 2026-12-04. https://pypi.org/project/chronos-forecasting/ (consulté 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). publié 2026-12-04. https://huggingface.co/amazon/chronos-3-base (consulté 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). publié 2026-12-04. https://huggingface.co/amazon/chronos-3-large (consulté 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. publié 2024-03-12. https://arxiv.org/abs/2403.07815 (consulté 2026-12-07; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Amazon Chronos-3." Version e9771a1e, 2026-12-07. https://mimirwiki.com/fr/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/fr/wiki/amazon-chronos-3](https://mimirwiki.com/fr/wiki/amazon-chronos-3)
