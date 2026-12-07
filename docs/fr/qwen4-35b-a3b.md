---
title: "Qwen4-35B-A3B"
subtitle: "Modèle multimodal à poids ouverts de l’équipe Qwen d’Alibaba, à attention hybride et à mélange d’experts"
canonical_url: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
language: fr
page_class: entity
revision_sha256: 379b40336eeec129dfdcf5a589bf637ffb3504b3fd6c6628adb7ec190305f793
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

# Qwen4-35B-A3B

> Diffusé sur Hugging Face, ModelScope, GitHub et QwenCloud, Qwen4-35B-A3B accepte du texte, des images et des vidéos en entrée et génère du texte. Sa fenêtre de contexte native est d’un million de jetons. Son architecture hybride combine 30 couches d’attention linéaire Gated DeltaNet et 10 couches Qwen Sparse Attention, avec 256 experts routés, dont 8 actifs par jeton, et un expert partagé. La documentation officielle indique environ 35 milliards de paramètres principaux, dont 3 milliards actifs, auxquels s’ajoutent 20 milliards de paramètres d’embedding de n-grammes et 2 milliards de paramètres MTP. Le blog technique de Hugging Face indique environ 3,8 milliards de paramètres actifs et 56 milliards au total, en comptant les embeddings propres à chaque couche.

Qwen4-35B-A3B est un modèle de langage à poids ouverts, nativement multimodal et fondé sur un mélange d’experts (Mixture-of-Experts, MoE), publié par l’équipe Qwen d’Alibaba le 4 décembre 2026 sous licence Apache 2.0.

**Aussi connu sous le nom de:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Faits clés

- **Équipe de développement:** Équipe Qwen d’Alibaba [1]
- **Date de publication:** 4 décembre 2026 [2]
- **Licence:** Apache 2.0 [2]
- **Fenêtre de contexte:** 1 000 000 de jetons (native) [2]
- **Architecture:** MoE hybride à 40 couches (attention linéaire et clairsemée dans un rapport de 3 à 1) [4]
- **Tarifs de l’API:** 0,06 $ par million de jetons en entrée et 0,36 $ par million en sortie [5]

## Informations de base

- **Équipe de développement:** Équipe Qwen d’Alibaba [1]
- **Première publication:** 4 décembre 2026 [2]
- **Architecture:** MoE combinant Gated DeltaNet et Qwen Sparse Attention [4]
- **Paramètres (chiffres officiels):** Environ 35 milliards de paramètres principaux, dont environ 3 milliards actifs, plus 20 milliards pour les embeddings de n-grammes et 2 milliards pour la prédiction de plusieurs jetons (MTP) [2]
- **Experts:** 256 experts routés (8 actifs) et 1 expert partagé [2]
- **Modalités:** Texte, images et vidéos en entrée, texte en sortie [2]
- **Licence:** Apache 2.0 [3]

## Présentation et publication

L’équipe Qwen d’Alibaba a présenté Qwen4-35B-A3B le 4 décembre 2026. Elle a publié les poids ouverts aux formats standard et FP8 sur Hugging Face, ainsi que le dépôt GitHub `QwenLM/Qwen4`, et a mis à disposition des points d’accès à l’API hébergée sur QwenCloud.[1][2][3][6] Distribué sous licence Apache 2.0, ce modèle de fondation nativement multimodal traite du texte, des images et des vidéos pour produire du texte. Il propose un mode de génération de réponses standard et un mode de raisonnement étendu.[2][5]

## Architecture et décompte des paramètres

Qwen4-35B-A3B utilise une architecture à attention hybride composée de 40 couches dans un rapport de 3 à 1. Les 30 couches d’attention linéaire Gated DeltaNet sont entrecoupées de 10 couches d’attention clairsemée Qwen Sparse Attention (QSA), ce qui permet une fenêtre de contexte native d’un million de jetons.[1][2][4] Dans chaque bloc MoE, le mécanisme de routage sélectionne 8 experts parmi 256 pour chaque jeton, et un expert partagé intervient également.[2]

Le périmètre du décompte des paramètres varie légèrement selon les sources officielles. La fiche du modèle sur Hugging Face et la page de QwenCloud indiquent environ 35 milliards de paramètres principaux, dont 3 milliards actifs, auxquels s’ajoutent 20 milliards de paramètres pour les embeddings de n-grammes et 2 milliards pour la prédiction de plusieurs jetons (multi-token prediction, MTP). L’article technique de Hugging Face fait état d’environ 3,8 milliards de paramètres actifs, de 20,5 milliards de paramètres pour les embeddings propres à chaque couche (per-layer embeddings, PLE) et d’environ 56 milliards de paramètres au total.[2][4][5]

## Déploiement et tarifs de l’API

Pour l’inférence sur une infrastructure autogérée, Alibaba fournit sur Hugging Face les poids au format standard ainsi qu’une version officielle `Qwen4-35B-A3B-FP8`. La documentation décrit comment servir le modèle avec des infrastructures logicielles telles que vLLM et SGLang.[2][3] L’API hébergée par QwenCloud accepte jusqu’à 991 000 jetons en entrée. La sortie est limitée à 128 000 jetons en mode standard et à 256 000 jetons en mode de raisonnement. Les tarifs par million de jetons sont de 0,06 $ en entrée, de 0,36 $ en sortie et de 0,003 $ pour les jetons d’entrée mis en cache.[5][6]

## Quantifications communautaires et questions ouvertes

Le 6 décembre 2026, ISTA-DASLab a publié des quantifications sur un faible nombre de bits de Qwen4-35B-A3B au format GGUF, obtenues par sa méthode GSQ-RCO. Elles comprennent les variantes `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` et `IQ3_S`.[7] Dans la configuration `IQ3_XXS`, les poids conservés en mémoire GPU occupent 14,03 Go. Les embeddings de jetons et de n-grammes sont chargés dans la mémoire vive du système, ce qui permet d’exécuter le modèle sur des GPU grand public dotés de 16 Go de mémoire.[7]

Des médias coréens spécialisés dans l’IA ont cité un taux moyen de récupération des performances de 99,6 % sur cinq tâches pour `IQ3_XXS`. La fiche en ligne du modèle d’ISTA-DASLab indique 100,2 % sur les cinq tâches d’évaluation.[7] Au 7 décembre 2026, la révision exacte du fichier à l’origine du premier chiffre reste à établir, et la reproductibilité des deux résultats par des tiers indépendants reste à confirmer.

## Questions fréquentes

### Pourquoi certaines sources indiquent-elles 35 milliards de paramètres pour Qwen4-35B-A3B et d’autres 56 milliards ?

L’écart tient à la manière de comptabiliser les tables de paramètres auxiliaires. La fiche du modèle d’Alibaba et QwenCloud indiquent environ 35 milliards de paramètres principaux, dont environ 3 milliards actifs, et comptent séparément les 20 milliards de paramètres d’embedding de n-grammes et les 2 milliards de paramètres de prédiction de plusieurs jetons. L’article technique de Hugging Face inclut les paramètres principaux et les 20,5 milliards de paramètres d’embedding propres à chaque couche dans un total d’environ 56 milliards, dont environ 3,8 milliards actifs. [2][4][5]

### Qwen4-35B-A3B peut-il fonctionner sur un GPU grand public doté de 16 Go de mémoire ?

Oui, avec une version GGUF quantifiée sur un faible nombre de bits, comme la variante IQ3_XXS d’ISTA-DASLab. Celle-ci conserve 14,03 Go de poids sur le GPU et place les embeddings de jetons et de n-grammes dans la mémoire vive du système. Les vérifications indépendantes des performances et de la qualité pour différents usages restent limitées. [7]

### Sous quelle licence Qwen4-35B-A3B est-il publié ?

Qwen4-35B-A3B et Qwen4-35B-A3B-FP8 sont tous deux publiés sous licence Apache 2.0. [1][2][3]

### Quelles sont les limites et les tarifs de l’API QwenCloud pour Qwen4-35B-A3B ?

QwenCloud indique une limite de 991 000 jetons en entrée, de 128 000 jetons en sortie en mode standard et de 256 000 jetons en sortie en mode de raisonnement. Les tarifs par million de jetons sont de 0,06 $ en entrée, de 0,36 $ en sortie et de 0,003 $ pour les jetons d’entrée mis en cache. [5][6]

## Phrases citables

- Qwen4-35B-A3B compte 40 couches, réparties dans un rapport de 3 à 1 entre 30 couches d’attention linéaire Gated DeltaNet et 10 couches Qwen Sparse Attention, avec une fenêtre de contexte native d’un million de jetons. [1][2][4]
- La documentation officielle indique environ 35 milliards de paramètres principaux, dont environ 3 milliards actifs, auxquels s’ajoutent 20 milliards de paramètres d’embedding de n-grammes et 2 milliards de paramètres MTP. Le blog de Hugging Face indique environ 3,8 milliards de paramètres actifs et 56 milliards de paramètres au total. [2][4][5]
- QwenCloud affiche pour l’API de Qwen4-35B-A3B des tarifs par million de jetons de 0,06 $ en entrée, de 0,36 $ en sortie et de 0,003 $ pour les jetons d’entrée mis en cache. [5][6]
- La version GGUF IQ3_XXS d’ISTA-DASLab conserve 14,03 Go de poids sur le GPU et place les embeddings dans la mémoire vive du système. La fiche du modèle indique un taux moyen de récupération des performances de 100,2 % sur cinq tâches. La reproductibilité indépendante de ce résultat reste à confirmer. [7]

## Chronologie

- 2026-12-04: L’équipe Qwen d’Alibaba publie Qwen4-35B-A3B et Qwen4-35B-A3B-FP8 sous licence Apache 2.0 sur Hugging Face, GitHub et QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face publie une présentation technique décrivant l’architecture à 40 couches qui combine Gated DeltaNet et Qwen Sparse Attention, ainsi que les embeddings propres à chaque couche. [4]
- 2026-12-06: ISTA-DASLab publie les variantes GGUF quantifiées par GSQ-RCO (IQ2_S, Q2_K_XL, IQ3_XXS, IQ3_S). Leurs poids tiennent dans la mémoire de cartes graphiques de 16 Go, les embeddings étant chargés dans la mémoire vive du système. [7]

## Sources

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). publié 2026-12-04. https://github.com/QwenLM/Qwen4 (consulté 2026-12-07; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. publié 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (consulté 2026-12-07; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. publié 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (consulté 2026-12-07; tier 3: official site)
4. Qwen4 Technical Overview. Hugging Face Blog. publié 2026-12-04. https://huggingface.co/blog/qwen4 (consulté 2026-12-07; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. publié 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (consulté 2026-12-07; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. publié 2026-12-04. https://docs.qwencloud.com/changelog/models (consulté 2026-12-07; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). publié 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (consulté 2026-12-07; tier 3: official site)

## Citer cette page

Mimirwiki. "Qwen4-35B-A3B." Version 379b4033, 2026-12-07. https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
