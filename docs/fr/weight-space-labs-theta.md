---
title: "Theta (Weight Space Labs)"
subtitle: "Famille d'autoencodeurs variationnels à transformateurs entraînée directement sur des poids de réseaux neuronaux"
canonical_url: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
language: fr
page_class: entity
revision_sha256: aad8ee1f8302085868d1d3926408702f9236efb333c2c69d8ff23efddb64f2e8
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/fr/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/fr/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/fr/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/fr/wiki/weight-space-labs-theta](https://mimirwiki.com/fr/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta est une famille d'autoencodeurs à transformateurs à poids ouverts (200M, 1B et 3B paramètres) publiée par Weight Space Labs le 8 décembre 2026 sous MIT License. Entraînée sur 50 000 réseaux neuronaux sélectionnés de Hugging Face totalisant environ 170 milliards de jetons de 256 poids, Theta compresse les poids d'un facteur 2 dans un espace latent différentiable pour l'intégration de modèles, la reconstruction et l'optimisation en espace latent.

Theta est une famille d'autoencodeurs variationnels à transformateurs développée par Weight Space Labs qui encode les poids de réseaux neuronaux entraînés dans un espace latent compact et différentiable, puis les décode en poids fonctionnels. Publiée le 8 décembre 2026 sous MIT License en versions 200M, 1B et 3B, Theta-3B a été entraînée sur 50 000 modèles sélectionnés de Hugging Face.

**Aussi connu sous le nom de:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## Faits clés

- **Développeur:** Weight Space Labs (avec l'Univ. de Saint-Gall) [1]
- **Date de sortie:** 2026-12-08 [1]
- **Tailles de modèles:** Theta-200M, Theta-1B, Theta-3B [3]
- **Jeu d'entraînement:** 50 000 modèles Hugging Face sélectionnés (~170 Md jetons) [1]
- **Licence:** MIT License [2]

## Informations de base

- **Développeur:** Weight Space Labs (cofondateurs Damian Borth, Boris Knyazev) [4]
- **Collaborateur de recherche:** University of St.Gallen [1]
- **Date de sortie:** 2026-12-08 [1]
- **Checkpoints:** Theta-200M, Theta-1B, Theta-3B [3]
- **Architecture:** Autoencodeur variationnel à transformateur (cVAE) avec LAPE [1]
- **Tokenisation:** 256 poids par jeton ; espace latent 128-d (compression 2x) [1]
- **Données d'entraînement:** 50 000 modèles sélectionnés (~170 Md jetons de poids) sur 3,2M+ [1]
- **Licence:** MIT License (code et checkpoints) [2]
- **Distribution:** GitHub (weightspacelabs/theta) et Hugging Face [2]

## Présentation de Theta et contexte de l'apprentissage dans l'espace des poids

Theta est une famille de modèles de fondation pour les poids de réseaux neuronaux publiée le 8 décembre 2026 par Weight Space Labs, une jeune entreprise fondée en 2026 par le PDG Damian Borth (University of St.Gallen) et le directeur technique Boris Knyazev (University of Montreal), en collaboration avec des chercheurs de la University of St.Gallen.[1][4] Weight Space Labs a indiqué bénéficier de capacités de calcul fournies par Lyceum, DCAI et Nebius, ainsi que d'un financement du Next Frontier AI Challenge de SPRIND, et a publié le code (`wsl-theta`) et les checkpoints (Theta-200M, Theta-1B et Theta-3B) sous MIT License sur GitHub et Hugging Face.[2][3][4]

Theta s'inscrit dans l'apprentissage dans l'espace des poids (weight space learning), un domaine de recherche qui considère les poids de modèles entraînés comme une modalité de données.[1][4] Ses prédécesseurs académiques directs comprennent SANE (Schurholt et al., soumis à arXiv le 14 juin 2024 et accepté à ICML 2024), qui a introduit des hyper-représentations séquentielles par jetons des poids de réseaux, ainsi qu'une étude ultérieure de Falk et al. (arXiv, 2 octobre 2025) montrant que des encodeurs de poids peuvent être entraînés sur des modèles hétérogènes issus de dépôts publics tels que Hugging Face plutôt que sur des ensembles générés en laboratoire.[1][5][6] Ces publications antérieures établissent la filiation scientifique sans constituer une vérification indépendante des résultats propres à Theta.[1]

## Architecture de Theta, tokenisation des poids et LAPE

Theta repose sur une architecture symétrique d'autoencodeur variationnel à transformateur pre-norm (cVAE) opérant sur des fenêtres de 2 048 jetons de poids (524 288 poids par fenêtre).[1] Chaque matrice de poids est découpée ligne par ligne (neurone par neurone) en jetons de poids de dimension 256, avec remplissage par zéros lorsqu'une ligne ne remplit pas le dernier jeton ; selon ce schéma, un ResNet-50 de 25,6 millions de paramètres représente environ 100 000 jetons.[1] L'encodeur compresse chaque jeton de 256 poids en un vecteur latent gaussien de 128 dimensions (une compression d'un facteur 2 des poids bruts), et le décodeur reconstruit les poids depuis l'espace latent.[1]

Afin de gérer 2 345 classes d'architectures distinctes dans son jeu d'entraînement sans couches équivariantes aux permutations conçues à la main, Theta associe des indices sinusoïdaux `[row, column]` à un encodage positionnel augmenté par le langage (LAPE) qui projette le nom du module et la forme de chaque tenseur via un encodeur de texte.[1] Un vecteur textuel de 512 dimensions décrivant le modèle module également chaque bloc du décodeur par LayerNorm adaptative (AdaLN), supprimée sur 10 % des exemples d'entraînement afin de permettre un décodage inconditionnel.[1]

## Jeu de données d'entraînement et échelle de calcul de Theta

Weight Space Labs a constitué le jeu d'entraînement de Theta à partir d'un instantané du 11 novembre 2026 regroupant plus de 3,2 millions de dépôts Hugging Face.[1] Parmi 934 000 modèles stockant leurs poids au format safetensors avec métadonnées de nombre de paramètres, l'équipe a noté les candidats selon quatre critères à pondération égale (popularité, originalité, influence et documentation) et a exclu les doublons réimportés, les checkpoints quantifiés et ceux dépassant 200 Go.[1]

Le jeu final rassemble 50 000 modèles sélectionnés totalisant environ 170 milliards de jetons de poids répartis dans quatre domaines équilibrés : texte, vision, vision-langage (VLM) et autres (notamment parole, audio, politiques d'apprentissage par renforcement et séries temporelles), couvrant 55 des 57 tâches officielles de pipelines Hugging Face avec une taille médiane de 282 millions de paramètres (hors checkpoints LLM de 7B-70B).[1] Selon l'article technique publié le 9 décembre 2026 par les cofondateurs sur Nebius Science, chaque modèle Theta a été entraîné pendant 80 000 étapes sur 170 milliards de jetons sur un seul nœud GPU 8xH100, Theta-3B nécessitant environ neuf jours et demi en FP8.[4]

## Évaluations rapportées et limites documentées de Theta

Weight Space Labs a évalué les checkpoints préentraînés de Theta sur trois tâches : l'intégration de modèles, la reconstruction de poids compressés 2x avec affinage et l'optimisation dans l'espace latent.[1][3] Sur les 50 000 modèles d'entraînement, le plus proche voisin d'un modèle dans l'espace latent de Theta appartenait au même domaine dans 94 % des cas sans étiquettes.[1][4] Sur six classificateurs de vision affichant une précision top-1 moyenne originale de 77,7 %, Theta-3B a atteint 55,0 % de précision top-1 moyenne immédiatement après décodage et 65,3 % après 10 étapes d'affinage dans l'espace latent (pour ImageNet ResNet-50, 60,4 % après décodage et 67,4 % après 10 étapes contre 76,3 % à l'origine ; pour ImageNet ViT-S, 0,8 % après décodage et 30,6 % après 10 étapes contre 79,4 % à l'origine).[3]

En optimisation latente (exécution d'Adam sur les variables latentes plutôt que sur les poids bruts), Theta-3B a obtenu une accélération moyenne géométrique de 1,46x en nombre d'étapes par rapport à Adam sur un CNN CIFAR-10 (2,11x ; 2,81x pour Theta-200M avec contrainte de coque), un petit ViT sur CIFAR-10 (1,20x) et un Higgs MLP (1,24x).[3] Les auteurs indiquent explicitement que la reconstruction n'est pas encore sans perte, que les gains de vitesse d'entraînement ne croissent pas encore uniformément avec la taille du modèle et que les benchmarks d'évaluation en espace des poids restent fragmentés.[4] La qualité de reconstruction des grands modèles de langage, les coûts d'exploitation en production et les reproductions indépendantes par des tiers n'ont pas été vérifiés.[1][3][4]

## Questions fréquentes

### Qu'est-ce que Theta de Weight Space Labs ?

Theta est une famille d'autoencodeurs variationnels à transformateurs à poids ouverts (Theta-200M, Theta-1B et Theta-3B) publiée le 8 décembre 2026 sous MIT License. Elle encode les poids de réseaux neuronaux entraînés dans un espace latent compact compressé 2x, puis les décode en poids fonctionnels. [1][2][3]

### Sur quelles données Theta-3B a-t-il été entraîné ?

Theta-3B a été entraîné sur 50 000 réseaux neuronaux à poids ouverts totalisant environ 170 milliards de jetons de 256 poids, sélectionnés dans un instantané du 11 novembre 2026 de plus de 3,2 millions de modèles Hugging Face couvrant le texte, la vision, la vision-langage et d'autres domaines. [1]

### Theta reconstruit-il les réseaux neuronaux sans perte de précision ?

Non. Dans l'évaluation publiée par Weight Space Labs sur six modèles de vision (77,7 % de précision top-1 moyenne d'origine), Theta-3B a obtenu 55,0 % directement après décodage et 65,3 % après 10 étapes d'affinage latent, ce qui montre une perte de compression mesurable. [3][4]

### Comment Theta prend-il en charge différentes architectures de réseaux neuronaux ?

Theta découpe les matrices de poids ligne par ligne en jetons de 256 poids et associe des indices sinusoïdaux ligne-colonne à LAPE (encodage positionnel augmenté par le langage), qui encode le nom et la forme de chaque tenseur via un encodeur de texte afin d'identifier les types de couches parmi 2 345 classes d'architectures. [1]

### Quel est le lien entre Theta, SANE et HuggingSANE ?

Theta s'appuie directement sur SANE (2024), qui a introduit les hyper-représentations séquentielles de jetons de poids, et sur Falk et al. (2025, HuggingSANE), qui ont entraîné des encodeurs de poids sur des modèles hétérogènes de Hugging Face, en portant l'approche à 50 000 modèles multidomaines, 3B paramètres, un espace latent variationnel et un conditionnement textuel. [1][5][6]

## Phrases citables

- Weight Space Labs a publié Theta-200M, Theta-1B et Theta-3B sous MIT License le 8 décembre 2026 sur GitHub et Hugging Face. [1][2][3]
- Theta-3B a été entraîné sur 50 000 modèles Hugging Face sélectionnés totalisant environ 170 milliards de jetons de 256 poids, choisis parmi plus de 3,2 millions de dépôts. [1]
- Theta compresse des jetons de poids de 256 dimensions en vecteurs latents gaussiens de 128 dimensions (compression 2x) via un autoencodeur variationnel à transformateur muni d'encodages positionnels augmentés par le langage (LAPE). [1]
- Dans l'évaluation de Weight Space Labs sur six classificateurs de vision (77,7 % de précision top-1 moyenne d'origine), Theta-3B a atteint 55,0 % après décodage et 65,3 % après 10 étapes d'affinage latent. [3][4]
- Theta-3B a été entraîné pendant 80 000 étapes sur 170 milliards de jetons de poids en environ neuf jours et demi en FP8 sur un seul nœud GPU 8xH100. [4]
- Dans les essais d'optimisation latente de Weight Space Labs, Theta-3B a obtenu une accélération moyenne géométrique de 1,46x en nombre d'étapes face à Adam sur un CNN CIFAR-10, un petit ViT et un Higgs MLP. [3]

## Chronologie

- 2024-06-14: Schurholt, Mahoney et Borth soumettent l'article SANE sur arXiv, introduisant des représentations séquentielles par jetons de l'espace des poids. [5]
- 2025-10-02: Falk et al. soumettent sur arXiv un article démontrant l'apprentissage de représentations dans l'espace des poids sur des modèles hétérogènes de dépôts publics comme Hugging Face. [6]
- 2026-12-08: Weight Space Labs publie les checkpoints et le code de Theta-200M, Theta-1B et Theta-3B sous MIT License sur GitHub et Hugging Face. [1][2][3]
- 2026-12-09: Les cofondateurs de Weight Space Labs, Damian Borth et Boris Knyazev, publient un aperçu technique sur Nebius Science détaillant l'entraînement FP8 de Theta et ses limites ouvertes. [4]

## Sources

1. Introducing Theta. Weight Space Labs. publié 2026-12-08. https://weightspacelabs.ai/theta/ (consulté 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (consulté 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (consulté 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). publié 2026-12-09. https://nebius.science/stories/theta-foundation-model (consulté 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). publié 2024-06-14. https://arxiv.org/abs/2406.09997 (consulté 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). publié 2025-10-02. https://arxiv.org/abs/2510.02096 (consulté 2026-12-10; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Theta (Weight Space Labs)." Version aad8ee1f, 2026-12-10. https://mimirwiki.com/fr/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/fr/wiki/weight-space-labs-theta](https://mimirwiki.com/fr/wiki/weight-space-labs-theta)
