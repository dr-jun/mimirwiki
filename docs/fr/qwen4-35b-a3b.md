---
title: "Qwen4-35B-A3B"
subtitle: "Modèle multimodal à poids ouverts de l’équipe Qwen d’Alibaba, à mélange d’experts et à attention hybride"
canonical_url: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
language: fr
page_class: entity
revision_sha256: c240505ea3b746311c82bbcd2d997f1466f87edaae331ecddc5788a1bcb0884f
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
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

> Canonical page: [https://mimirwiki.com/fr/wiki/qwen4-35b-a3b](https://mimirwiki.com/fr/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Disponible sur Hugging Face, GitHub et QwenCloud, Qwen4-35B-A3B accepte du texte, des images et des vidéos, avec une fenêtre de contexte native d’un million de jetons. Son architecture hybride combine 30 couches Gated DeltaNet et 10 couches Qwen Sparse Attention, avec 256 experts soumis au routage (8 actifs par jeton) et un expert partagé. ISTA-DASLab a publié des versions GGUF pour GPU de 16 Go, tandis qu’Atomic Chat affirme avoir exécuté une version à 2 bits sur un iPhone 16 Pro en déportant des données vers la mémoire flash.

Qwen4-35B-A3B est un modèle de langage à poids ouverts, nativement multimodal, qui repose sur un mélange d’experts (Mixture-of-Experts, MoE). L’équipe Qwen d’Alibaba l’a publié le 4 décembre 2026 sous licence Apache 2.0.

**Aussi connu sous le nom de:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Faits clés

- **Développeur:** Équipe Qwen d’Alibaba [1]
- **Date de publication:** 2026-12-04 [2]
- **Licence:** Apache 2.0 [2]
- **Fenêtre de contexte:** 1 000 000 de jetons (native) [2]
- **Tarifs de l’API:** 0,06 $ US par million de jetons en entrée et 0,36 $ US par million en sortie (au 2026-12-08) [5]

## Informations de base

- **Développeur:** Équipe Qwen d’Alibaba [1]
- **Première publication:** 2026-12-04 [2]
- **Architecture:** Mélange d’experts (MoE) avec Gated DeltaNet et Qwen Sparse Attention [4]
- **Paramètres (chiffres officiels):** Environ 35 milliards de paramètres principaux (environ 3 milliards actifs), 20 milliards pour les plongements de n-grammes et 2 milliards pour la prédiction multijetons (MTP) [2]
- **Experts:** 256 experts soumis au routage (8 actifs) et 1 expert partagé [2]
- **Modalités:** Texte, images et vidéos en entrée, texte en sortie [2]
- **Licence:** Apache 2.0 [3]
- **Démonstrations d’exécution locale:** Version GGUF d’ISTA-DASLab pour GPU de 16 Go et démonstration d’Atomic Chat sur iPhone [7]

## Présentation et publication de Qwen4-35B-A3B

L’équipe Qwen d’Alibaba a présenté Qwen4-35B-A3B le 4 décembre 2026. Elle a publié les poids aux formats standard et FP8 sur Hugging Face, ouvert le dépôt `QwenLM/Qwen4` sur GitHub et mis à disposition des points d’accès à l’API gérée sur QwenCloud.[1][2][3][6] Distribué sous licence Apache 2.0, Qwen4-35B-A3B est un modèle de fondation nativement multimodal qui traite du texte, des images et des vidéos pour produire du texte. Il prend en charge la génération standard et un mode de raisonnement prolongé.[2][5]

## Architecture de Qwen4-35B-A3B et décompte des paramètres

Qwen4-35B-A3B utilise une architecture à attention hybride de 40 couches, réparties selon un rapport de 3 à 1. Dix couches d’attention parcimonieuse Qwen Sparse Attention (QSA) s’intercalent entre 30 couches d’attention linéaire Gated DeltaNet. Cette architecture permet une fenêtre de contexte native d’un million de jetons.[1][2][4] Chaque bloc MoE sélectionne, pour chaque jeton, 8 experts parmi les 256 disponibles par routage et fait également intervenir un expert partagé.[2]

Le périmètre du décompte des paramètres varie selon les sources officielles. La fiche du modèle sur Hugging Face et la page de QwenCloud indiquent environ 35 milliards de paramètres principaux, dont environ 3 milliards actifs, auxquels s’ajoutent 20 milliards de paramètres de plongement de n-grammes et 2 milliards de paramètres de prédiction multijetons (Multi-Token Prediction, MTP). Le blog technique de Hugging Face fait état d’environ 3,8 milliards de paramètres actifs, de 20,5 milliards de paramètres de plongement par couche (Per-Layer Embedding, PLE) et d’environ 56 milliards de paramètres au total.[2][4][5]

## Déploiement de Qwen4-35B-A3B et tarifs de l’API

Pour l’inférence en auto-hébergement, Alibaba fournit les poids standard et une version officielle `Qwen4-35B-A3B-FP8` sur Hugging Face. Le déploiement avec vLLM et SGLang est documenté.[2][3] Au 8 décembre 2026, l’API gérée de QwenCloud accepte jusqu’à 991 000 jetons en entrée, avec un maximum de 128 000 jetons en sortie en mode standard et de 256 000 jetons en sortie en mode raisonnement. Le tarif par million de jetons est de 0,06 $ US en entrée, de 0,36 $ US en sortie et de 0,003 $ US pour les jetons d’entrée mis en cache.[5][6]

## Quantifications communautaires et démonstrations d’exécution locale de Qwen4-35B-A3B

Le 6 décembre 2026, ISTA-DASLab a publié des versions GGUF de Qwen4-35B-A3B quantifiées sur un faible nombre de bits avec sa méthode GSQ-RCO, dont les variantes `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` et `IQ3_S`.[7] Dans la configuration `IQ3_XXS`, les poids occupent 14,03 Go de mémoire GPU, tandis que les plongements de jetons et de n-grammes sont déportés vers la mémoire vive du système pour permettre l’exécution sur des GPU grand public de 16 Go. La fiche du modèle en ligne indique des performances moyennes équivalant à 100,2 % de celles du modèle d’origine sur cinq tâches. La reproductibilité de ce résultat par des tiers reste à confirmer.[7]

Le 6 décembre 2026 à 18 h 41 UTC, l’équipe d’Atomic Chat a publié une vidéo dans laquelle elle affirme avoir exécuté Qwen4-35B-A3B localement sur un iPhone 16 Pro.[8][9] Selon sa publication, les développeurs ont produit une version GGUF de 24 Go quantifiée à 2 bits, qui conserverait 80 % de l’exactitude du modèle d’origine. Pour respecter la limite de 8 Go de mémoire vive, ils disent avoir déporté les poids des experts et une table Engram de 12 Go vers le stockage flash.[8] Aucun élément ne permet d’établir que le fichier utilisé par Atomic Chat correspond à la version GGUF publiée par ISTA-DASLab. Au 8 décembre 2026, la méthode de mesure du taux d’exactitude annoncé de 80 %, la disponibilité du fichier de démonstration en téléchargement public, le débit de génération de jetons, le comportement thermique, l’incidence sur la batterie et la compatibilité avec d’autres appareils restent à vérifier de manière indépendante.[7][8]

## Questions fréquentes

### Pourquoi certaines sources indiquent-elles 35 milliards de paramètres pour Qwen4-35B-A3B et d’autres 56 milliards ?

La fiche du modèle publiée par Alibaba et la page de QwenCloud comptent séparément environ 35 milliards de paramètres principaux, dont environ 3 milliards actifs, 20 milliards de paramètres de plongement de n-grammes et 2 milliards de paramètres de prédiction multijetons. Le blog de Hugging Face inclut les paramètres principaux et les 20,5 milliards de paramètres de plongement par couche dans un total d’environ 56 milliards de paramètres, dont environ 3,8 milliards actifs. [2][4][5]

### Qwen4-35B-A3B peut-il fonctionner sur un GPU grand public de 16 Go ?

Oui, avec une version GGUF quantifiée sur un faible nombre de bits, comme la variante IQ3_XXS d’ISTA-DASLab. Elle conserve 14,03 Go de poids sur le GPU et déporte les plongements de jetons et de n-grammes vers la mémoire vive du système. Les évaluations indépendantes de la qualité sur différents types de tâches restent limitées. [7]

### Comment Atomic Chat affirme-t-elle avoir exécuté Qwen4-35B-A3B localement sur un iPhone 16 Pro ?

Dans une publication sur X datée du 6 décembre 2026, les développeurs d’Atomic Chat déclarent avoir utilisé une version GGUF de 24 Go quantifiée à 2 bits. Ils disent avoir déporté les poids des experts et une table Engram de 12 Go vers le stockage flash pour respecter la limite de 8 Go de mémoire vive. Le taux d’exactitude annoncé de 80 %, la vitesse d’exécution et la disponibilité du fichier restent à vérifier de manière indépendante. [8][9]

### Sous quelle licence Qwen4-35B-A3B est-il distribué et quels sont les tarifs de son API sur QwenCloud ?

Qwen4-35B-A3B et Qwen4-35B-A3B-FP8 sont distribués sous licence Apache 2.0. QwenCloud affiche un tarif de 0,06 $ US par million de jetons en entrée, de 0,36 $ US par million en sortie et de 0,003 $ US par million de jetons d’entrée mis en cache. [2][3][5][6]

## Phrases citables

- Qwen4-35B-A3B combine 30 couches d’attention linéaire Gated DeltaNet et 10 couches Qwen Sparse Attention, soit 40 couches réparties selon un rapport de 3 à 1, avec une fenêtre de contexte native d’un million de jetons. [1][2][4]
- La documentation officielle indique environ 35 milliards de paramètres principaux, dont environ 3 milliards actifs, auxquels s’ajoutent 20 milliards de paramètres de plongement de n-grammes et 2 milliards de paramètres de prédiction multijetons (MTP). Le blog de Hugging Face compte environ 3,8 milliards de paramètres actifs et 56 milliards au total. [2][4][5]
- Pour l’API de Qwen4-35B-A3B, QwenCloud affiche un tarif par million de jetons de 0,06 $ US en entrée, de 0,36 $ US en sortie et de 0,003 $ US pour les jetons d’entrée mis en cache. [5][6]
- La version GGUF IQ3_XXS d’ISTA-DASLab place 14,03 Go de poids sur le GPU et les plongements dans la mémoire vive du système. Sa fiche indique des performances moyennes équivalant à 100,2 % de celles du modèle d’origine sur cinq tâches. [7]
- Le 6 décembre 2026, Atomic Chat a affirmé avoir exécuté une version GGUF de Qwen4-35B-A3B de 24 Go, quantifiée à 2 bits, sur un iPhone 16 Pro avec 8 Go de mémoire vive en déportant les poids des experts et une table Engram de 12 Go vers la mémoire flash. Les chiffres d’exactitude et de performance restent des déclarations des développeurs. [8][9]

## Chronologie

- 2026-12-04: L’équipe Qwen d’Alibaba publie Qwen4-35B-A3B et Qwen4-35B-A3B-FP8 sous licence Apache 2.0 sur Hugging Face, GitHub et QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face publie une présentation technique de l’architecture à 40 couches qui combine Gated DeltaNet et Qwen Sparse Attention. [4]
- 2026-12-06: ISTA-DASLab publie des versions GGUF quantifiées avec GSQ-RCO qui permettent de loger 14,03 Go de poids sur des GPU de 16 Go en plaçant les plongements dans la mémoire vive du système. [7]
- 2026-12-06: Atomic Chat publie une démonstration dans laquelle l’équipe affirme avoir exécuté localement une version GGUF de Qwen4-35B-A3B de 24 Go, quantifiée à 2 bits, sur un iPhone 16 Pro en déportant une partie des données vers le stockage flash. [8]

## Sources

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). publié 2026-12-04. https://github.com/QwenLM/Qwen4 (consulté 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. publié 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (consulté 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. publié 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (consulté 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. publié 2026-12-04. https://huggingface.co/blog/qwen4 (consulté 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. publié 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (consulté 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. publié 2026-12-04. https://docs.qwencloud.com/changelog/models (consulté 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). publié 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (consulté 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). publié 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (consulté 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. publié 2026-12-08. https://atomic.chat/ (consulté 2026-12-08; tier 3: official site)

## Citer cette page

Mimirwiki. "Qwen4-35B-A3B." Version c240505e, 2026-12-08. https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/fr/wiki/qwen4-35b-a3b](https://mimirwiki.com/fr/wiki/qwen4-35b-a3b)
