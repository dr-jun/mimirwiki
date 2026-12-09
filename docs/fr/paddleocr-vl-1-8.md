---
title: "PaddleOCR-VL-1.8"
subtitle: "Modèle vision-langage compact de PaddlePaddle pour l’analyse de documents en deux étapes"
canonical_url: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
language: fr
page_class: entity
revision_sha256: 94454f0b28c312440642a5ca73db66ada8b8e24d1397761606091c325d9ee2f3
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8](https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8 est un modèle d’analyse de documents publié en décembre 2026 par l’équipe de PaddlePaddle sous licence Apache-2.0. Chaîne de traitement par défaut de PaddleOCR 3.8.0, il associe l’analyse de la mise en page par PP-DocLayoutV4 à un modèle vision-langage de reconnaissance de 900 millions de paramètres. Il cible les pages photographiées ou déformées, les caractères rares et les écritures des minorités ethniques de Chine.

PaddleOCR-VL-1.8 est un système vision-langage compact d’analyse de documents, publié par l’équipe de PaddlePaddle en décembre 2026. À partir d’images et de fichiers PDF, il extrait le texte structuré, les tableaux et les formules, et détermine l’ordre de lecture. Il associe un nouveau modèle d’analyse de la mise en page, PP-DocLayoutV4, à un modèle vision-langage de reconnaissance des régions de 900 millions de paramètres. Il constitue la chaîne de traitement par défaut pour l’analyse de…

**Aussi connu sous le nom de:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## Faits clés

- **Développeur:** Équipe de PaddlePaddle [1]
- **Date de publication:** 2026-12-03 (v3.8.0) [6]
- **Taille du modèle de reconnaissance:** 900 millions de paramètres [1]
- **Licence:** Apache-2.0 (au 2026-12-07) [3]

## Informations de base

- **Développeur:** Équipe de PaddlePaddle (Cheng Cui et al.) [2]
- **Rapport technique:** arXiv:2612.04209 (2026-12-02) [2]
- **Version du logiciel:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **Modèle d’analyse de la mise en page:** PP-DocLayoutV4 [2]
- **Modèle de reconnaissance:** Modèle vision-langage de 900 millions de paramètres [1]
- **Licence:** Apache-2.0 (au 2026-12-07) [3]
- **Débit (A100):** 4,34 pages/s (selon le développeur) (au 2026-12-04) [1]
- **Versions requises:** Python 3.9 ou ultérieur et PaddleX 3.8.x (au 2026-12-03) [6]

## Architecture en deux étapes de PaddleOCR-VL-1.8 et PP-DocLayoutV4

PaddleOCR-VL-1.8 conserve l’architecture en deux étapes de la série PaddleOCR-VL, qui sépare l’analyse de la mise en page de la reconnaissance par région.[1][2] Au lieu de soumettre une page dense entière à un grand modèle multimodal de bout en bout, la première étape localise les régions et détermine l’ordre de lecture, ce qui permet au modèle vision-langage de 900 millions de paramètres de lire un élément recadré à la fois.[1]

Pour la première étape, PaddleOCR-VL-1.8 introduit PP-DocLayoutV4. Ce modèle prédit des cadres englobants quadrilatéraux, estime la géométrie de la page afin de permettre une correction facultative des déformations et ordonne les éléments de la mise en page en modélisant conjointement les relations de succession et de précédence en une seule passe avant.[2][6] Dans les documents de plusieurs pages, la chaîne de traitement peut fusionner les tableaux qui s’étendent sur plusieurs pages, reconstituer la hiérarchie des titres et réunir les fragments de paragraphes.[6]

## Reconnaissance des cas rares et écritures prises en charge par PaddleOCR-VL-1.8

PaddleOCR-VL-1.8 cible des difficultés qui persistent dans les numérisations et les photographies de documents réels, notamment les caractères chinois rares, les écritures de minorités ethniques, les livres anciens, les tableaux complexes et les formules mathématiques.[1][2] Selon le rapport technique (arXiv:2612.04209), l’équipe de développement a reconstitué les données d’entraînement du modèle de reconnaissance en combinant l’extraction de données avec décontamination, l’annotation par consensus, la génération ciblée de données synthétiques et des améliorations successives guidées par les erreurs.[2]

Dans les notes de version de PaddleOCR v3.8.0, l’équipe indique que le taux de reconnaissance correcte des caractères chinois rares est passé de 47,92 % à 98,91 %.[6] Sur CMLOCRBench, qui couvre huit écritures de minorités ethniques de Chine, PaddleOCR-VL-1.8 atteint 0,868 selon la mesure 1-CER, soit un taux moyen de reconnaissance correcte de 86,8 %, et prend désormais en charge nativement l’écriture mongole traditionnelle et l’écriture yi standard du Liangshan.[2][6]

## Résultats des évaluations du développeur et débit d’inférence de PaddleOCR-VL-1.8

L’équipe de PaddlePaddle a évalué PaddleOCR-VL-1.8 sur quatre bancs d’essai publics d’analyse de documents. Le modèle y a obtenu un score moyen de 93,58, le meilleur résultat global parmi les modèles spécialisés en reconnaissance optique de caractères (OCR) et les modèles multimodaux généralistes testés par les auteurs.[1][2]

| Banc d’essai | Score communiqué par le développeur |
| --- | --- |
| OmniDocBench v1.6 | 97,44 |
| Real5-OmniDocBench | 94,67 |
| Wild-OmniDocBench | 91,18 |
| MDPBench (17 langues) | 91,02 |

Pour exploiter le modèle en tant que service, l’équipe de PaddlePaddle annonce un débit d’analyse de 4,34 pages par seconde sur un seul GPU NVIDIA A100, avec un nombre élevé de requêtes simultanées.[1] Tous les scores et débits sont communiqués par le développeur. La documentation de la version ne couvre ni la reproduction des résultats par des tiers indépendants ni les performances selon la qualité de numérisation, la langue ou la configuration matérielle.[1][2]

## Déploiement de PaddleOCR-VL-1.8 et intégration à PaddleOCR 3.8.0

PaddleOCR-VL-1.8 est devenu la chaîne de traitement par défaut pour l’analyse de documents dans PaddleOCR v3.8.0, publié le 3 décembre 2026 sous licence Apache-2.0.[3][5][6] Son exécution requiert Python 3.9 ou une version ultérieure, ainsi que PaddleX 3.8.x.[6]

Selon les notes de version et la documentation, les options de déploiement comprennent l’inférence locale, la reconnaissance par région avec Transformers, des images Docker pour une utilisation en ligne ou hors ligne sur les GPU NVIDIA standard et les GPU SM120, avec des images serveur vLLM 0.19.0 communes, ainsi qu’un mode de mise en service à haute stabilité (HPS) utilisant les images et le kit de développement logiciel (SDK) correspondants de PaddleX 3.8.[4][5][6]

## Questions fréquentes

### Qu’est-ce que PaddleOCR-VL-1.8 ?

PaddleOCR-VL-1.8 est un système vision-langage d’analyse de documents en deux étapes, publié par l’équipe de PaddlePaddle en décembre 2026. Il associe le modèle d’analyse de la mise en page PP-DocLayoutV4 à un modèle vision-langage de reconnaissance de 900 millions de paramètres. Il constitue la chaîne de traitement par défaut pour l’analyse de documents dans PaddleOCR 3.8.0. [1][2][6]

### Pourquoi PaddleOCR-VL-1.8 sépare-t-il l’analyse de la mise en page de la reconnaissance du texte ?

Cette séparation permet à PP-DocLayoutV4 de délimiter les régions par des quadrilatères, de déterminer l’ordre de lecture et, si nécessaire, de corriger la géométrie de la page en une seule passe. Le modèle vision-langage compact de 900 millions de paramètres traite ensuite une région recadrée à la fois. [1][2][6]

### Quels scores les développeurs ont-ils publiés pour PaddleOCR-VL-1.8 ?

L’équipe de PaddlePaddle a communiqué des scores de 97,44 sur OmniDocBench v1.6, de 94,67 sur Real5-OmniDocBench, de 91,18 sur Wild-OmniDocBench et de 91,02 sur MDPBench, qui couvre 17 langues. Le score moyen est de 93,58 et le débit annoncé est de 4,34 pages/s sur un seul GPU A100. [1][2]

### Quelles écritures et quelles améliorations de la reconnaissance des cas rares apporte PaddleOCR-VL-1.8 ?

Les développeurs indiquent que le taux de reconnaissance correcte des caractères chinois rares est passé de 47,92 % à 98,91 %. Ils rapportent aussi un taux moyen de reconnaissance correcte de 86,8 % (0,868 selon la mesure 1-CER) sur les huit écritures de minorités ethniques de Chine couvertes par CMLOCRBench, ainsi qu’une prise en charge native de l’écriture mongole traditionnelle et de l’écriture yi standard du Liangshan. [2][6]

## Phrases citables

- PaddleOCR-VL-1.8 associe le modèle d’analyse de la mise en page PP-DocLayoutV4 à un modèle vision-langage de reconnaissance de 900 millions de paramètres dans une chaîne d’analyse de documents en deux étapes. [1][2]
- PaddleOCR-VL-1.8 est devenu la chaîne de traitement par défaut pour l’analyse de documents dans PaddleOCR v3.8.0, publié le 3 décembre 2026. [5][6]
- Dans les évaluations du développeur, PaddleOCR-VL-1.8 a obtenu des scores de 97,44 sur OmniDocBench v1.6, de 94,67 sur Real5-OmniDocBench, de 91,18 sur Wild-OmniDocBench et de 91,02 sur MDPBench. [1][2]
- L’équipe de PaddlePaddle annonce pour PaddleOCR-VL-1.8 un débit d’analyse de 4,34 pages par seconde sur un seul GPU NVIDIA A100. [1]
- PaddleOCR-VL-1.8 atteint 0,868 selon la mesure 1-CER sur les huit écritures de minorités ethniques de Chine couvertes par CMLOCRBench et prend en charge nativement l’écriture mongole traditionnelle et l’écriture yi standard du Liangshan. [2][6]

## Chronologie

- 2026-12-02: L’équipe de PaddlePaddle dépose le rapport technique de PaddleOCR-VL-1.8 sur arXiv (arXiv:2612.04209). [2]
- 2026-12-03: PaddleOCR v3.8.0 est publié sur GitHub. Sa chaîne d’analyse de documents par défaut repose sur PaddleOCR-VL-1.8 et PP-DocLayoutV4. [6][5]
- 2026-12-04: L’équipe de PaddlePaddle publie sur Hugging Face l’article annonçant la sortie de PaddleOCR-VL-1.8. [1]
- 2026-12-06: La fiche du modèle PaddlePaddle/PaddleOCR-VL-1.8 est mise à jour sur Hugging Face sous licence Apache-2.0. [3]

## Sources

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). publié 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (consulté 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). publié 2026-12-02. https://arxiv.org/abs/2612.04209 (consulté 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). publié 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (consulté 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (consulté 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (consulté 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). publié 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (consulté 2026-12-07; tier 3: official site)

## Citer cette page

Mimirwiki. "PaddleOCR-VL-1.8." Version 94454f0b, 2026-12-07. https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8](https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8)
