---
title: "EmbeddingGemma for Biomedicine"
subtitle: "Le modèle d'embedding biomédical multimodal à poids ouverts de Google pour la recherche médicale locale, la classification et le RAG"
canonical_url: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
language: fr
page_class: entity
revision_sha256: 41567e63b14b0a90d028e6291bed11811f5a45684335ddeb8e45a78d30233d2d
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/fr/wiki/embeddinggemma-biomed](https://mimirwiki.com/fr/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> Construit sur EmbeddingGemma 2 (basé sur Gemma 4), le point de contrôle unifié de 740M de paramètres permet aux développeurs de charger 270M de paramètres actifs pour le texte seul (~550 Mo de mémoire) ou 440M pour le texte et la vision (~880 Mo en bfloat16), prenant en charge une fenêtre de contexte de 8 192 tokens, une troncature Matryoshka à 512 ou 256 dimensions et une exécution sur appareil avec LiteRT-LM. Google fait état de succès sur 32 des 33 tâches biomédicales principales par rapport aux bases de référence spécialisées, tout en notant que les poids relèvent des conditions d'utilisation de HAI-DEF et nécessitent une validation spécifique à la tâche avant toute utilisation dans un produit clinique. La reproductibilité hospitalière indépendante reste non confirmée.

EmbeddingGemma for Biomedicine est un modèle d'embedding multimodal compact à poids ouverts publié par Google le 17 décembre 2026 dans le cadre des Health AI Developer Foundations (HAI-DEF), qui mappe des images médicales, des textes cliniques et des profils d'expression génique de cellule unique dans un espace vectoriel partagé à 768 dimensions.

**Aussi connu sous le nom de:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## Faits clés

- **Développeur:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **Date de sortie:** 17 décembre 2026 [1]
- **Architecture et taille:** EmbeddingGemma 2 / base Gemma 4; 740M unifié (270M texte, 440M texte+vision) [2]
- **Sortie et contexte:** Vecteurs 768d (trunquables à 512d/256d via MRL); contexte de 8 192 tokens [2]
- **Conditions d'utilisation:** Conditions d'utilisation de Health AI Developer Foundations (HAI-DEF) [6]

## Informations de base

- **Développeur:** Google Health / Google [1]
- **Date de sortie:** 17 décembre 2026 [1]
- **Architecture de base:** EmbeddingGemma 2 (construit sur Gemma 4) [2]
- **Modalités:** Images médicales (2D/multivue), texte clinique, expression génique de cellule unique [2]
- **Dimension vectorielle:** 768d (troncature MRL à 512d ou 256d) [2]
- **Prise en charge sur appareil:** Packs LiteRT-LM (270M, 440M, 740M) [3]

## Présentation et portée multimodale

Le 17 décembre 2026, Google a publié EmbeddingGemma for Biomedicine dans le cadre de sa suite Health AI Developer Foundations (HAI-DEF)[1][2]. Plutôt de générer directement des réponses en prose, le modèle produit des embeddings numériques afin que les développeurs puissent créer des flux de travail de recherche locale et privée, de classification et de génération augmentée par récupération (RAG) sur des données de santé hétérogènes sans transmettre les dossiers des patients à des serveurs externes[2]. Il projette des images médicales 2D et multivues (radiologie, mammographie, dermatologie, ophtalmologie, histopathologie), des textes cliniques (dossiers médicaux électroniques, notes, directives, littérature biomédicale) et des profils d'expression génique de cellule unique sérialisés dans un espace vectoriel unique à 768 dimensions[2]

## Conception modulaire, fenêtre de contexte et exécution sur appareil

Construit sur EmbeddingGemma 2 (qui utilise Gemma 4), le point de contrôle unifié de 740M de paramètres est modulaire : les développeurs peuvent charger 270M de paramètres actifs pour les charges de travail textuelles (environ 550 Mo de mémoire active en bfloat16) ou 440M de paramètres actifs pour le texte et la vision (environ 880 Mo en bfloat16), toutes les variantes se projetant dans le même espace vectoriel[2]. Le modèle prend en charge une fenêtre de contexte de 8 192 tokens capable d'encoder des rapports de radiologie complets, des résumés de patients FHIR multi-ressources ou des mammographies de dépistage à quatre vues en une seule passe, et prend en charge la troncature Matryoshka Representation Learning (MRL) de 768 à 512 ou 256 dimensions pour des index vectoriels plus petits[2]. Google distribue les poids via Google Cloud Model Garden, Hugging Face, Kaggle, un dépôt GitHub Google-Health et des packs sur appareil LiteRT-LM documentés dans Google AI Edge[3][4][5]

## Évaluations des développeurs et conditions d'utilisation

Dans sa documentation pour les développeurs, Google indique que EmbeddingGemma for Biomedicine surpasse les bases de référence spécialisées sur 32 des 33 tâches biomédicales principales, dont 26 des 27 benchmarks d'imagerie et de texte clinique par rapport à MedSigLIP et les 6 benchmarks de sonde linéaire de cellules uniques humaines par rapport à scFoundation[2]. La fusion de mammographies multivues a fait passer l'AUROC BI-RADS zero-shot sur VinDr-Mammo de 63.91 (vue unique) à 75.29 (quatre vues), et l'association du modèle avec MedGemma 2 26B A4B a amélioré les performances sur l'ensemble des 10 benchmarks RAG cliniques et multimodaux[2]. Les poids du modèle sont régis par les conditions d'utilisation de Health AI Developer Foundations, et la fiche de modèle de Google note que les scores rapportés reflètent des benchmarks d'évaluation spécifiques et que les applications en aval nécessitent une validation dédiée à chaque tâche[3][6]

## Performances cliniques non confirmées et limites

Au 18 décembre 2026, la reproductibilité en milieu hospitalier indépendant pour la recherche et la classification, les coûts de calcul opérationnels réels dans divers environnements informatiques cliniques et l'approbation réglementaire de tout produit commercial destiné à l'utilisateur final construit sur EmbeddingGemma for Biomedicine restent non confirmés[2][3][6]

## Questions fréquentes

### Que produit EmbeddingGemma for Biomedicine ?

Il produit des vecteurs numériques à 768 dimensions (trunquables à 512 ou 256 dimensions via Matryoshka Representation Learning) pour la recherche de similarité, la classification et la récupération RAG plutôt que de générer du texte clinique libre. [2]

### Quels types de données biomédicales peut-il intégrer conjointement ?

Il encode des images médicales 2D et multivues (radiologie, mammographie, dermatologie, ophtalmologie, histopathologie), des textes cliniques (DSE, notes, directives, littérature) et des profils d'expression génique de cellule unique sérialisés dans un espace vectoriel partagé. [2]

### EmbeddingGemma for Biomedicine peut-il s'exécuter localement ou sur appareil ?

Oui. Il utilise environ 550 Mo (270M texte seul) ou 880 Mo (440M texte et vision) en bfloat16 et est distribué avec des packs LiteRT-LM sur appareil pour des flux de travail locaux en milieu hospitalier ou en périphérie. [2][3][4]

### Quelle licence ou quelles conditions régissent les poids du modèle ?

L'utilisation des poids d'EmbeddingGemma for Biomedicine est régie par les conditions d'utilisation de Google Health AI Developer Foundations (HAI-DEF), et les produits médicaux dérivés nécessitent une validation indépendante spécifique à la tâche. [3][6]

## Phrases citables

- Google a publié EmbeddingGemma for Biomedicine le 17 décembre 2026 sous les conditions de HAI-DEF pour mapper des images médicales, des textes cliniques et des profils de cellule unique dans un espace vectoriel partagé à 768 dimensions. [1][2]
- Le point de contrôle modulaire de 740M de paramètres permet de charger 270M de paramètres actifs pour le texte (~550 Mo) ou 440M pour le texte et la vision (~880 Mo en bfloat16), avec une fenêtre de contexte de 8 192 tokens et une troncature MRL à 512 ou 256 dimensions. [2]
- Google fait état de succès sur 32 des 33 tâches biomédicales principales par rapport aux bases de référence spécialisées (dont 26 sur 27 face à MedSigLIP et 6 sur 6 face à scFoundation) et d'améliorations sur 10 benchmarks RAG avec MedGemma 2 26B A4B. [2]
- Les poids sont distribués via Model Garden, Hugging Face, Kaggle, GitHub et LiteRT-LM sous les conditions d'utilisation de HAI-DEF, avec une validation spécifique à la tâche requise avant le déploiement clinique. [3][4][5][6]

## Chronologie

- 2024-11-15: Google met à jour les conditions d'utilisation de Health AI Developer Foundations (HAI-DEF) régissant les poids de ses modèles d'IA de santé ouverts. [6]
- 2026-12-17: Google annonce EmbeddingGemma for Biomedicine et publie la documentation pour développeurs, la fiche de modèle et les poids ouverts. [1][2][3]
- 2026-12-18: Google AI Edge met à jour la documentation de déploiement sur appareil LiteRT-LM pour EmbeddingGemma for Biomedicine. [4]

## Sources

1. EmbeddingGemma for Biomedicine Official Announcement. Google. publié 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (consulté 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. publié 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (consulté 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. publié 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (consulté 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. publié 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (consulté 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (consulté 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. publié 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (consulté 2026-12-18; tier 3: official site)

## Citer cette page

Mimirwiki. "EmbeddingGemma for Biomedicine." Version 41567e63, 2026-12-18. https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/fr/wiki/embeddinggemma-biomed](https://mimirwiki.com/fr/wiki/embeddinggemma-biomed)
