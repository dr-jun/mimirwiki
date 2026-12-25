---
title: "Neutrino-2"
subtitle: "Dérivé compressé d'Inkling-2-Mini publié par Fermion Research en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/neutrino-2
language: fr
page_class: entity
revision_sha256: 05f97072bdbfff2e093fe1b0d0cd29e4b528571ae731aeb26e5e2a637ed64882
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/neutrino-2.md
  txt: https://mimirwiki.com/fr/wiki/neutrino-2.txt
  json: https://mimirwiki.com/fr/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/fr/wiki/neutrino-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/neutrino-2
  ko: https://mimirwiki.com/ko/wiki/neutrino-2
  ja: https://mimirwiki.com/ja/wiki/neutrino-2
  zh: https://mimirwiki.com/zh/wiki/neutrino-2
  es: https://mimirwiki.com/es/wiki/neutrino-2
  de: https://mimirwiki.com/de/wiki/neutrino-2
  pt: https://mimirwiki.com/pt/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  it: https://mimirwiki.com/it/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/neutrino-2](https://mimirwiki.com/fr/wiki/neutrino-2)

# Neutrino-2

> Neutrino-2 n'est pas entraîné à partir de zéro ; il s'agit d'une version compressée d'Inkling-2-Mini, le modèle de raisonnement bouclé à 26,4 milliards de paramètres de Thinking Machines Lab, publiée par Fermion Research le 23 décembre 2026. Ses poids occupent 4,80 Go (NVIDIA) ou 4,84 Go (Apple Silicon), et son utilisation commerciale sans licence distincte est limitée aux organisations enregistrées totalisant moins de 1 million de dollars de chiffre d'affaires et de financement cumulé.

Neutrino-2 est un dérivé compressé et quantifié du modèle Inkling-2-Mini de Thinking Machines Lab (un modèle de raisonnement bouclé à 26,4 milliards de paramètres), et non un modèle entraîné à partir de zéro. Publié par Fermion Research le 23 décembre 2026, ses fichiers de poids mesurent 4,80 Go pour les GPU NVIDIA et 4,84 Go pour Apple Silicon, conçus pour tenir dans la mémoire locale d'un ordinateur portable tout en exécutant un contexte de 131K jetons dans 6,3 Go de RAM grâce à Fermion-KV. Toutes les données de vitesse, de mémoire et de benchmarks publiées pour Neutrino-2 proviennent d'automesures du développeur ; aucune vérification indépendante n'a été confirmée. Contrairement à son modèle de base sous licence Apache-2.0, Neutrino-2 est régi par la Fermion Community License 1.1, qui restreint l'utilisation commerciale gratuite aux organisations enregistrées affichant moins de 1 million de dollars tant en chiffre d'affaires annuel récent qu'en financement cumulé.

**Aussi connu sous le nom de:** FermionResearch/Neutrino-2

## Faits clés

- **Origine / Modèle de base:** Dérivé compressé d'Inkling-2-Mini (26,4 Md, Apache-2.0) [1]
- **Date de sortie:** 2026-12-23 (Fermion Research) [4]
- **Taille des fichiers de poids:** 4,80 Go (NVIDIA) / 4,84 Go (Apple Silicon) [1]
- **RAM à l'exécution (contexte 131K):** 6,3 Go (avec Fermion-KV, déclaré par le développeur) [1]
- **Licence:** Fermion Community License 1.1 (usage commercial gratuit < 1 M$ CA et < 1 M$ financement, sur inscription) [2]

## Informations de base

- **Nom du modèle:** Neutrino-2 [1]
- **Éditeur:** Fermion Research [1]
- **Modèle de base:** thinkingmachines/Inkling-2-Mini (2026-11-20, Apache-2.0) [7]
- **Architecture:** Modèle de raisonnement bouclé à 26,4 Md de paramètres (dérivé compressé) [4]
- **Date de sortie:** 2026-12-23 [4]
- **Tailles des fichiers de poids:** 4,80 Go (NVIDIA, 4 795 427 584 o) / 4,84 Go (Apple, 4 841 920 896 o) [1]
- **RAM à l'exécution (contexte 131K):** 6,3 Go sur MacBook Air 16 Go (avec Fermion-KV ; automesuré) [1]
- **Vitesse (avec / sans tête de brouillon de 131 Mo):** 102,1 tok/s / 44,4 tok/s (MacBook Air M5 ; automesuré) [1]
- **Moyenne sur 9 benchmarks:** 86,97 % contre 88,01 % pour le modèle de base (automesuré) [1]
- **Licence:** Fermion Community License 1.1 (non Apache-2.0) [2]
- **Droit applicable:** État du Delaware, États-Unis [2]

## Origine, modèle de base et empreinte des fichiers

Neutrino-2 n'a pas été entraîné à partir de zéro. Il s'agit d'un dérivé quantifié et compressé d'**Inkling-2-Mini** de Thinking Machines Lab, un modèle de raisonnement bouclé (looped reasoning model) à 26,4 milliards de paramètres annoncé le 20 novembre 2026 sous licence Apache-2.0 [6][7]. Fermion Research a publié Neutrino-2 le 23 décembre 2026 conjointement avec son moteur d'exécution `fermion-research` et ses outils de compression de cache KV `Fermion-KV` [1][4][5].

La taille des fichiers de poids varie selon la cible matérielle et se distingue de la consommation de mémoire vive à l'exécution [1] :

- **Fichier de poids pour GPU NVIDIA** : 4 795 427 584 octets (**4,80 Go**) [1].
- **Fichier de poids pour Apple Silicon** : 4 841 920 896 octets (**4,84 Go**) [1].
- **Taux de compression (déclarés par le développeur)** : 10,87× plus compact que les poids 16 bits de 52,14 Go et 4,07× plus compact que la version officielle de 19,53 Go d'Inkling-2-Mini [1].
- **RAM à l'exécution pour un contexte de 131K** : **6,3 Go** sur un Apple MacBook Air M5 de 16 Go en utilisant `Fermion-KV` (il convient de ne pas confondre cette empreinte mémoire à l'exécution avec les fichiers de poids de 4,80 Go ou 4,84 Go) [1].
- **Tête de brouillon optionnelle pour le décodage spéculatif** : distribuée séparément sous forme de dépôt complémentaire de **131 Mo** (`FermionResearch/Neutrino-2-Draft`) [1].

## Mesures de vitesse déclarées par le développeur

Toutes les vitesses de décodage rapportées pour Neutrino-2 sont des automesures publiées par Fermion Research, et aucune reproduction indépendante par un tiers n'a été confirmée [1][3]. Les débits dépendent fortement de l'ajout ou non de la tête de brouillon optionnelle de 131 Mo destinée au décodage spéculatif (speculative decoding draft head) [1] :

| Matériel / configuration | Vitesse déclarée par le développeur | Notes |
| --- | --- | --- |
| Apple MacBook Air M5 16 Go sans ventilateur **avec** tête de brouillon de 131 Mo | 102,1 tok/s soutenus | Pics ponctuels jusqu'à 150 tok/s ; 98,9 tok/s à 32K avec Fermion-KV [1][3] |
| Apple MacBook Air M5 16 Go sans ventilateur **sans** tête de brouillon | 44,4 tok/s | Vitesse autonome du modèle de base [1][3] |
| NVIDIA H100 unique (taille de lot de 288) | 2 073 tok/s | Mesure du développeur côté serveur [1][3] |

## Précision aux benchmarks déclarée par le développeur

Fermion Research a comparé Neutrino-2 (4,80 Go) à la version officielle de 19,53 Go d'Inkling-2-Mini sur neuf benchmarks (totalisant 11 689 requêtes, IFEval en mode prompt-strict, bac à sable d'exécution de code) [1]. Sur l'ensemble des neuf évaluations, Fermion Research rapporte une moyenne de **86,97 %** contre **88,01 %** pour Inkling-2-Mini (soit 98,8 % de performances conservées), tout en soulignant que la baisse la plus marquée concerne le benchmark de raisonnement scientifique de niveau doctoral **GPQA-Diamond** (**78,79 %** contre **85,61 %**) [1][3]. Aucune vérification indépendante de ces scores n'a été confirmée.

| Benchmark (éléments) | Neutrino-2 (4,80 Go) | Inkling-2-Mini (19,53 Go) | Conservé (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98,40 % | 98,40 % | 100,0 % [1] |
| GSM8K (1 319) | 96,36 % | 96,44 % | 99,9 % [1] |
| HumanEval+ (164) | 93,29 % | 92,68 % | 100,7 % [1] |
| MGSM (11 langues, 2 750) | 89,78 % | 89,38 % | 100,4 % [1] |
| IFEval (prompt-strict, 541) | 89,65 % | 92,98 % | 96,4 % [1] |
| MMLU-Pro (2 000) | 82,20 % | 84,05 % | 97,8 % [1] |
| **GPQA-Diamond (396)** | **78,79 %** | **85,61 %** | **92,0 %** [1] |
| BFCL (tour unique, 3 641) | 78,06 % | 76,13 % | 102,5 % [1] |
| MBPP+ (378) | 76,19 % | 76,46 % | 99,6 % [1] |
| **Moyenne** | **86,97 %** | **88,01 %** | **98,8 %** [1] |

## Conditions de la Fermion Community License 1.1

Bien que le modèle de base en amont Inkling-2-Mini soit publié sous licence Apache-2.0 [6], Neutrino-2 est distribué sous la **Fermion Community License 1.1** et non sous une licence sans restriction [2]. Les principales conditions énoncées dans le fichier `LICENSE.md` du dépôt comprennent [2] :

- **Seuil d'utilisation commerciale gratuite** : autorisée uniquement pour les organisations cumulant **à la fois** moins de **1 000 000 $ US** de chiffre d'affaires brut total au cours du dernier exercice fiscal clos **et** moins de **1 000 000 $ US** de financements cumulés levés (incluant les capitaux propres, obligations convertibles, accords SAFE et instruments similaires) [2].
- **Obligation d'enregistrement** : les organisations éligibles doivent s'inscrire préalablement à tout usage commercial sur `fermionresearch.com/phonon/register` [2].
- **Période d'évaluation** : toute organisation peut évaluer Neutrino-2 pendant une durée maximale de **30 jours** [2]. Les organisations dépassant le seuil de chiffre d'affaires ou de financement doivent obtenir une licence commerciale distincte [2].
- **Droit applicable** : État du Delaware, États-Unis (à l'exclusion des règles de conflit de lois) [2].

## Contexte industriel et éléments non confirmés

Neutrino-2 s'inscrit dans un mouvement de recherche plus large visant à exécuter des modèles de raisonnement performants sur des ordinateurs portables grand public. Dans une note d'analyse datée du `2026-12-22`, **Epoch AI** a rapporté que depuis janvier 2024, les meilleurs modèles à poids ouverts suffisamment compacts pour tenir sur un MacBook de 48 Go accusent un retard d'environ 11 mois sur les modèles de pointe (frontier models) [8]. Cette analyse d'Epoch AI sert strictement de **contexte industriel** et n'évalue ni ne vérifie Neutrino-2 [8].

Plusieurs éléments demeurent non confirmés : l'adresse physique du siège social de Fermion Research (seule la clause de droit applicable du Delaware figure dans la licence) [2] ; les reproductions indépendantes par des tiers des benchmarks et des vitesses de Neutrino-2 ; ainsi que les résultats d'évaluation en langue coréenne (le coréen est absent de la note publiée sur MGSM et des métadonnées du modèle) [1].

## Questions fréquentes

### Neutrino-2 a-t-il été entraîné à partir de zéro ?

Non. Il s'agit d'un dérivé compressé et quantifié d'Inkling-2-Mini de Thinking Machines Lab (un modèle de raisonnement bouclé à 26,4 milliards de paramètres initialement publié le 20 novembre 2026 sous licence Apache-2.0). [1][7]

### Pourquoi les deux vitesses de 102,1 tok/s et 44,4 tok/s sont-elles mentionnées ?

Les deux chiffres sont des automesures du développeur sur un Apple MacBook Air M5 de 16 Go sans ventilateur. Le débit soutenu de 102,1 tok/s (jusqu'à 150 en crête) inclut la tête de brouillon séparée de 131 Mo pour le décodage spéculatif ; 44,4 tok/s correspond à la vitesse sans cette tête de brouillon. [1][3]

### 6,3 Go correspond-il à la taille de téléchargement du modèle ?

Non. Les fichiers de poids mesurent 4,80 Go (NVIDIA) et 4,84 Go (Apple Silicon). La valeur de 6,3 Go correspond à la mémoire vive (RAM) à l'exécution déclarée par le développeur pour faire tourner un contexte de 131K jetons avec Fermion-KV sur un MacBook Air de 16 Go. [1]

### Comment Neutrino-2 se compare-t-il à Inkling-2-Mini sur les benchmarks ?

Dans le comparatif sur 9 benchmarks auto-déclaré par Fermion Research, Neutrino-2 obtient une moyenne de 86,97 % contre 88,01 % pour Inkling-2-Mini. Sa baisse la plus importante a été observée sur GPQA-Diamond (78,79 % contre 85,61 %, soit 92,0 % conservés). Aucune vérification indépendante n'a été confirmée. [1][3]

### Qui peut utiliser Neutrino-2 gratuitement à des fins commerciales ?

En vertu de la Fermion Community License 1.1, seules les organisations présentant à la fois moins de 1 000 000 $ de chiffre d'affaires brut annuel récent et moins de 1 000 000 $ de financements cumulés levés peuvent l'utiliser gratuitement à des fins commerciales, à condition de s'enregistrer au préalable. Toutes les organisations peuvent l'évaluer pendant un maximum de 30 jours. [2]

## Phrases citables

- Neutrino-2, publié le 23 décembre 2026 par Fermion Research, est un dérivé compressé du modèle Inkling-2-Mini à 26,4 milliards de paramètres de Thinking Machines Lab, et non un modèle entraîné à partir de zéro. [1][4][7]
- Les fichiers de poids de Neutrino-2 mesurent 4,80 Go (NVIDIA) et 4,84 Go (Apple Silicon), tandis que l'exécution d'un contexte de 131K avec Fermion-KV utilise 6,3 Go de RAM selon le développeur. [1]
- Sur un MacBook Air M5 de 16 Go sans ventilateur, Fermion Research rapporte un débit soutenu de 102,1 tok/s avec la tête de brouillon de décodage spéculatif de 131 Mo et de 44,4 tok/s sans celle-ci. [1][3]
- Selon les automesures du développeur sur neuf benchmarks, Neutrino-2 affiche une moyenne de 86,97 % contre 88,01 % pour Inkling-2-Mini, le score sur GPQA-Diamond passant de 85,61 % à 78,79 %. [1][3]
- Sous la Fermion Community License 1.1, l'utilisation commerciale gratuite exige à la fois moins de 1 000 000 $ US de chiffre d'affaires brut annuel récent et moins de 1 000 000 $ US de financements cumulés levés, ainsi qu'un enregistrement préalable ; toutes les organisations bénéficient d'une période d'évaluation de 30 jours. [2]
- L'analyse d'Epoch AI du 22 décembre 2026 constatant un décalage d'environ 11 mois des modèles ouverts adaptés aux ordinateurs portables par rapport aux modèles de pointe fournit un contexte industriel et ne teste pas Neutrino-2. [8]

## Chronologie

- 2026-11-20: Thinking Machines Lab présente Inkling-2-Mini, le modèle de base de raisonnement bouclé à 26,4 milliards de paramètres sous licence Apache-2.0. [6][7]
- 2026-12-22: Epoch AI publie une étude contextuelle estimant que les modèles à poids ouverts adaptés aux ordinateurs portables accusent un retard d'environ 11 mois sur les modèles de pointe. [8]
- 2026-12-23: Fermion Research publie Neutrino-2 (4,80 Go pour NVIDIA / 4,84 Go pour Apple Silicon) sous la Fermion Community License 1.1. [1][2][4]

## Sources

1. FermionResearch/Neutrino-2 (Model Card). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (consulté 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (consulté 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (consulté 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. publié 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (consulté 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (consulté 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (Base Model Card). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (consulté 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. publié 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (consulté 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. publié 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (consulté 2026-12-25; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Neutrino-2." Version 05f97072, 2026-12-25. https://mimirwiki.com/fr/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/fr/wiki/neutrino-2](https://mimirwiki.com/fr/wiki/neutrino-2)
