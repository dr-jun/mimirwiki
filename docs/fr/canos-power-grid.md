---
title: "Modèles de réseau électrique CANOS"
subtitle: "Famille de réseaux de neurones à graphes de Google DeepMind pour le calcul rapide du flux de puissance en courant alternatif et l'optimisation de la congestion des réseaux"
canonical_url: https://mimirwiki.com/fr/wiki/canos-power-grid
language: fr
page_class: concept
revision_sha256: 200066ce56a986f5216a61757ead532d1a550e90d856b997cf38bf9a96ecbc82
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/fr/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/fr/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/fr/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/fr/wiki/canos-power-grid](https://mimirwiki.com/fr/wiki/canos-power-grid)

# Modèles de réseau électrique CANOS

> CANOS est la famille de réseaux de neurones à graphes sous contraintes physiques de Google DeepMind pour l'optimisation des réseaux électriques. Publié à l'origine en mars 2024 pour le flux de puissance optimal en courant alternatif (AC-OPF), le modèle s'est enrichi en décembre 2026 de CANOS-PST (pilotage des transformateurs déphaseurs, avec une réduction des surcharges de 31 % dans des tests synthétiques) et de CANOS-Switch (reconfiguration des commutateurs de postes, avec une réduction des surcharges de 21 % dans des tests synthétiques), avec des accélérations à l'échelle de la milliseconde.

CANOS est une famille de modèles de recherche en réseaux de neurones à graphes développée par Google DeepMind, qui résout l'optimisation des réseaux électriques en courant alternatif tout en respectant la physique du réseau. Prolongeant le solveur AC-OPF de 2024, DeepMind a présenté CANOS-PST et CANOS-Switch le 11 décembre 2026 afin de réduire la congestion des lignes à l'aide de transformateurs déphaseurs et de commutateurs de postes.

**Aussi connu sous le nom de:** CANOS, CANOS-PST, CANOS-Switch

## Faits clés

- **Article CANOS original:** 2024-03-26 (arXiv:2403.17660) [4]
- **Annonce CANOS-PST / Switch:** 2026-12-11 (Google DeepMind) [1]
- **Dispositif de commande CANOS-PST:** Transformateurs déphaseurs (PST) [1]
- **Dispositif de commande CANOS-Switch:** Commutateurs de postes (topologie) [1]
- **Réduction synthétique des surcharges:** 31 % (PST) / 21 % (Switch) (au 2026-12-11) [1]

## Informations de base

- **Développeur:** Google DeepMind [1]
- **Type de modèle:** Réseau de neurones à graphes + flux de puissance différentiable [1]
- **Modèle de base (2024):** CANOS (AC-OPF, jusqu'à 10 000 jeux de barres) [4]
- **Article CANOS-PST:** arXiv:2612.08029 (soumis le 15 octobre 2026) [2]
- **Article CANOS-Switch:** arXiv:2612.11860 (soumis le 7 décembre 2026) [3]
- **Annonce de DeepMind:** 11 décembre 2026 [1]
- **Coût de la congestion aux États-Unis cité:** Plus de 17 milliards de dollars en 2025 (article sur Switch) [3]
- **Jeux de données d'évaluation:** Réseaux synthétiques modélisés sur les États-Unis et données ARPA-E GO [1]

## Contexte des modèles CANOS et base AC-OPF de 2024

La congestion des réseaux de transport d'électricité survient lorsque certaines lignes atteignent leur capacité alors que les lignes voisines disposent encore de marge, ce qui oblige les opérateurs à recourir à des redispatchages de production coûteux ou à des limitations de production.[1][3] La prépublication sur CANOS-Switch indique que les coûts de congestion du transport ont dépassé 17 milliards de dollars en 2025 aux seuls États-Unis.[3]

En mars 2024, des chercheurs ont publié le modèle CANOS d'origine (`arXiv:2403.17660`), un réseau de neurones à graphes entraîné pour le flux de puissance optimal en courant alternatif (AC-OPF). Ce modèle prédisait des solutions dont le coût se situe à moins de 1 % du coût AC-OPF réel, en 33 à 65 millisecondes sur des réseaux allant jusqu'à 10 000 jeux de barres, y compris en cas de perturbations topologiques N-1.[4] Ces travaux s'inscrivent dans un courant de recherche plus large sur les calculs de flux de puissance fondés sur la physique et sur les substituts neuronaux tenant compte de la topologie.[5][6][7]

## CANOS-PST comparé à CANOS-Switch

Le 11 décembre 2026, Google DeepMind a présenté conjointement deux modèles de gestion de la congestion qui étendent CANOS avec un solveur de flux de puissance différentiable intégré, afin que les réglages prédits respectent la physique de l'équilibre des puissances en courant alternatif.[1][2]

| Modèle | Matériel piloté | Classe de problème | Résultat du test synthétique (déc. 2026) |
| --- | --- | --- | --- |
| CANOS (base 2024) | Répartition de la production | AC-OPF | Coût à moins de 1 %, 33 à 65 ms, jusqu'à 10 000 jeux de barres [4] |
| CANOS-PST (`2612.08029`) | Transformateurs déphaseurs (PST) | Contrôle des flux de puissance (réglages de prises en MINLP) | Réduction des surcharges de 31 % (29 PST), 2 à 3 ordres de grandeur plus rapide [1][2] |
| CANOS-Switch (`2612.11860`) | Commutateurs de postes | Optimisation de la topologie (MINLP) | Réduction des surcharges de 21 % (15 commutateurs) contre 10 % pour l'approximation rapide et 20 % pour l'optimiseur lent [1][3] |

DeepMind a évalué les deux nouveaux modèles sur des réseaux synthétiques modélisés d'après les réseaux de transport américains (y compris des réseaux de 37, 617 et 2 000 jeux de barres dans l'article sur CANOS-Switch, et des réseaux de plus de 1 000 postes dans le résumé du billet de blog), ainsi que sur des données du concours d'optimisation de réseaux de l'ARPA-E.[1][3]

## Rôles potentiels de CANOS dans la planification et l'exploitation

Comme les optimiseurs traditionnels de programmation non linéaire en nombres entiers mixtes (MINLP) sont lents à l'échelle d'un réseau réel, DeepMind souligne qu'une inférence à l'échelle de la milliseconde pourrait permettre aux opérateurs d'évaluer des milliers de scénarios candidats, tant pour la gestion quotidienne de la congestion que pour la planification à plus long terme.[1][2] Par exemple, les planificateurs qui examinent des projets de parcs solaires ou éoliens pourraient vérifier si des changements de prises des PST ou des reconfigurations de commutateurs permettent d'exploiter la capacité de transport existante, au lieu de rejeter ces projets d'emblée.[1]

## Limites de CANOS et éléments non confirmés

Google DeepMind présente explicitement CANOS-PST et CANOS-Switch comme des modèles de recherche évalués sur des jeux de données synthétiques, et non sur des réseaux électriques en exploitation.[1] Actuellement, les deux modèles optimisent séparément les PST et les commutateurs de postes, alors que les salles de contrôle réelles coordonnent conjointement plusieurs types d'équipements.[1] Avant tout déploiement opérationnel, DeepMind indique que des experts du domaine doivent mener des tests hors ligne rigoureux et des comparaisons avec les opérations en temps réel. La validation de la sécurité en conditions réelles, les économies réalisées et les calendriers d'adoption par les exploitants de réseau restent non confirmés au 20 décembre 2026.[1]

## Questions fréquentes

### Quelle est la différence entre CANOS-PST et CANOS-Switch ?

CANOS-PST optimise les réglages discrets des prises des transformateurs déphaseurs (PST) pour orienter les flux de puissance sur les lignes, tandis que CANOS-Switch optimise la configuration ouverte ou fermée des commutateurs de postes afin de reconfigurer la topologie du réseau. [1][2][3]

### Quels résultats CANOS-PST et CANOS-Switch ont-ils obtenus lors des tests de DeepMind ?

Sur des réseaux synthétiques modélisés sur les États-Unis comptant plus de 1 000 postes, CANOS-PST a réduit de 31 % le total des surcharges de lignes (avec un résultat comparable à celui d'un optimiseur traditionnel, 2 à 3 ordres de grandeur plus rapide), et CANOS-Switch les a réduites de 21 %, contre 10 % pour un solveur approximatif rapide et 20 % pour un optimiseur plus lent. [1]

### Quand le modèle CANOS d'origine a-t-il été publié ?

L'article original sur CANOS pour l'AC-OPF (arXiv:2403.17660) a été soumis le 26 mars 2024. La prépublication sur CANOS-PST (arXiv:2612.08029) indique une soumission le 15 octobre 2026, et CANOS-Switch (arXiv:2612.11860) a été soumis le 7 décembre 2026. [2][3][4]

### CANOS-PST et CANOS-Switch sont-ils déployés sur des réseaux électriques commerciaux en exploitation ?

Aucun déploiement en exploitation confirmé n'est signalé. Google DeepMind indique que les deux modèles ont été testés sur des jeux de données synthétiques et qu'ils nécessitent des tests hors ligne rigoureux ainsi qu'une évaluation par des experts du domaine avant tout déploiement dans une salle de contrôle. [1]

## Phrases citables

- Google DeepMind a présenté CANOS-PST et CANOS-Switch le 11 décembre 2026, en étendant le solveur AC-OPF CANOS publié en mars 2024. [1][4]
- CANOS-PST prédit les réglages discrets des prises des transformateurs déphaseurs, tandis que CANOS-Switch prédit les configurations des commutateurs de postes. [1][2][3]
- Les deux modèles associent des réseaux de neurones à graphes à un solveur de flux de puissance différentiable intégré qui impose la physique de l'équilibre des puissances en courant alternatif. [1][2]
- Sur des réseaux synthétiques comptant plus de 1 000 postes, DeepMind a rapporté une réduction des surcharges de 31 % pour CANOS-PST (29 PST) et de 21 % pour CANOS-Switch (15 commutateurs). [1]
- La prépublication sur CANOS-Switch cite des coûts de congestion du transport aux États-Unis supérieurs à 17 milliards de dollars en 2025. [3]
- Au 20 décembre 2026, CANOS-PST et CANOS-Switch restent des modèles de recherche évalués sur des données synthétiques, sans calendrier confirmé de déploiement sur un réseau réel. [1]

## Chronologie

- 2024-03-26: Soumission de l'article original sur CANOS, solveur neuronal AC-OPF (arXiv:2403.17660). [4]
- 2026-10-15: Soumission de l'article sur CANOS-PST sur arXiv (arXiv:2612.08029). [2]
- 2026-12-07: Soumission de l'article sur CANOS-Switch sur arXiv (arXiv:2612.11860). [3]
- 2026-12-11: Publication par Google DeepMind de son billet de blog présentant CANOS-PST et CANOS-Switch ensemble. [1]

## Sources

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. publié 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (consulté 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. publié 2026-10-15. https://arxiv.org/abs/2612.08029 (consulté 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. publié 2026-12-07. https://arxiv.org/abs/2612.11860 (consulté 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. publié 2024-03-26. https://arxiv.org/abs/2403.17660 (consulté 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (consulté 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. publié 2026-10-09. https://arxiv.org/abs/2610.13495 (consulté 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. publié 2021-10-06. https://arxiv.org/abs/2110.02672 (consulté 2026-12-20; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Modèles de réseau électrique CANOS." Version 200066ce, 2026-12-20. https://mimirwiki.com/fr/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/fr/wiki/canos-power-grid](https://mimirwiki.com/fr/wiki/canos-power-grid)
