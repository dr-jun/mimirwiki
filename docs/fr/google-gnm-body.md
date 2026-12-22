---
title: "Google GNM Body"
subtitle: "Modèle paramétrique 3D du corps humain entier en préversion, sous licence Apache 2.0, au sein de l'écosystème GNM de Google"
canonical_url: https://mimirwiki.com/fr/wiki/google-gnm-body
language: fr
page_class: entity
revision_sha256: aef6bcb9c13d058ce0054cddab4ae461931a3ed35a32f38d45b06722117131a3
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/fr/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/fr/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/fr/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/fr/wiki/google-gnm-body](https://mimirwiki.com/fr/wiki/google-gnm-body)

# Google GNM Body

> Faisant partie de l'écosystème GNM (prononcé comme « genome »), GNM Body associe 352 dimensions d'identité découplées (61 modes d'échelle axiale squelettique et 291 modes de surface et de parties) à l'espace d'expressions faciales de 383 dimensions de GNM Head, ainsi qu'un squelette de 88 articulations à skinning linéaire par mélange (LBS) procédural de type swing-twist. Il fonctionne nativement avec NumPy, JAX, PyTorch et TensorFlow, sous Python 3.12+ (testé sur 3.13). Cette préversion initiale ne contient pas de correctifs de pose entraînés, que Google prévoit d'ajouter ultérieurement sans modifier l'API.

Google GNM Body (Generative aNthropometric Model of the Human Body) est un modèle paramétrique 3D du corps humain entier, ouvert, purement linéaire et différentiable, publié en préversion par Google le 21 décembre 2026 sous licence Apache 2.0. Il réunit le corps, la tête, le visage, les yeux, les dents, la langue et les mains articulées dans une seule topologie de 37 105 sommets.

**Aussi connu sous le nom de:** GNM Body, Modèle génératif anthropométrique du corps humain (Generative aNthropometric Model of the Human Body), google/GNM

## Faits clés

- **Préversion:** 21 décembre 2026 (v4.0) [4]
- **Licence:** Apache 2.0 [6]
- **Topologie du maillage:** 37 105 sommets / 74 000 triangles [3]
- **Identité / expression:** 352 dimensions d'identité / 383 dimensions d'expression [3]
- **Backends et Python:** NumPy, JAX, PyTorch, TF (Python 3.12+) [3]

## Informations de base

- **Nom:** Google GNM Body (préversion) [1]
- **Développeur:** Google [8]
- **Écosystème:** GNM (prononcé « genome ») [2]
- **Licence:** Apache 2.0 (usage commercial et recherche) [6]
- **Hauteur du gabarit:** 1,708 m (pose en A, pieds posés au sol) [3]
- **Sommets / faces:** 37 105 sommets ; 37 000 quadrilatères / 74 000 triangles [3]
- **Squelette:** 64 articulations de contrôle + 24 articulations auxiliaires de torsion = 88 articulations LBS [3]
- **Étoiles GitHub (au 22 décembre):** 8 092 étoiles / 726 forks [8]

## Vue d'ensemble de Google GNM Body et de l'écosystème

**Google GNM Body** étend **GNM** (Generative aNthropometric Model, prononcé `/ˈdʒiː.noʊm/` comme *genome*), l'écosystème ouvert de Google dédié aux modèles humains paramétriques 3D et aux outils de perception, hébergé sur `google/GNM` sous licence **Apache 2.0** (utilisation libre à des fins commerciales et non commerciales).[2][4][6] Parmi les jalons antérieurs du dépôt figurent le rapport technique de **GNM Head** (`arXiv:2607.23687`) publié le 28 juillet 2026, puis **GNM Prediction** (inférence et ajustement monoculaires de la tête) le 17 décembre 2026, suivi de la préversion de **GNM Body** le **21 décembre 2026**.[4][5]

Les poids sont distribués via Hugging Face (`google/gnm-v4`) à l'aide du sélecteur `GNMVariant.BODY`, aux côtés de `GNMVariant.HEAD`.[7] Bien que les deux modèles partagent la même API et le même espace d'expressions faciales à 383 dimensions, **les coefficients d'identité de Head et de Body ne sont pas interchangeables**.[1][7] Au 22 décembre 2026, le dépôt `google/GNM` (créé le 23 mars 2026) comptait **8 092 étoiles** et **726 forks**.[8]

## Espace de formes et squelettage de Google GNM Body

GNM Body utilise un maillage unique de **37 105 sommets** (37 000 quadrilatères / 74 000 triangles) couvrant la peau de tout le corps, les mains, les globes oculaires, les dents, les gencives et la langue, avec une hauteur de **1,708 m** en pose en A, pieds posés au sol, sans paramètre.[3] Sa formulation purement linéaire ne contient aucune couche neuronale et sépare **352 dimensions d'identité** des **383 dimensions d'expression faciale** :[1][3]

| Sous-espace | Dimensions | Portée |
| --- | --- | --- |
| Échelle du squelette (`skel_*`) | 61 | Échelles axiales par os (5 tronc/cou/tête, 48 bras/mains/doigts, 8 jambes/pieds/orteils) |
| Identité corporelle résiduelle (`body_000..099`) | 100 | Déformations des tissus mous et de la morphologie sur squelette fixe |
| Deltas d'identité de la tête | 183 | Visage/tête (100), dents et gencives (80), globes oculaires (3) |
| Deltas d'identité des mains (`hand_000..007`) | 8 | Modes bilatéraux orthogonaux pour les mains |
| Expressions faciales (partagées avec Head) | 383 | Yeux gauche et droit (100 chacun), partie basse du visage (150), langue (32), pupille (1) |

Pour l'articulation (**195 DoF**), GNM Body associe **64 articulations de contrôle alignées sur les os** à **24 articulations auxiliaires de torsion swing-twist procédurales** (soit **88 articulations LBS** au total) afin de réduire l'effet « emballage de bonbon » (candy-wrapper) lors des torsions des membres.[1][3] Une matrice `skeletal_pca_mapping` de 61 × 61 permet aux développeurs d'échantillonner des proportions humaines corrélées à partir de variables latentes gaussiennes centrées réduites, ou de modifier directement la longueur de chaque os.[3]

## Limites de la préversion de Google GNM Body et configuration

Le guide de GNM Body précise **Python 3.12+** (la page principale de l'écosystème indique des tests sous **Python 3.13**) et fournit des backends natifs **NumPy, JAX, PyTorch et TensorFlow** avec des dimensions de lot arbitraires.[2][3]

Google inclut sur la page du projet un **avertissement de préversion du modèle** explicite : cette version initiale est livrée **sans correctifs de pose entraînés** et repose uniquement sur le skinning linéaire par mélange (LBS) avec le squelette swing-twist à 88 articulations.[1] Google indique que les correctifs de pose entraînés arriveront dans une version future **sans modifier l'API**, afin que les premiers adoptants puissent migrer sans heurts.[1]

## Points non confirmés de Google GNM Body

Au 22 décembre 2026, la documentation officielle ne précise ni la **date de sortie des correctifs de pose entraînés**, ni un **modèle complet de perception et d'ajustement du corps** comparable à GNM Head Prediction, ni des **mesures quantitatives de précision** comparant GNM Body à des modèles paramétriques de corps tiers tels que SMPL-X ou MHR.[1][4][5]

## Questions fréquentes

### Qu'est-ce que Google GNM Body ?

Google GNM Body est un modèle paramétrique 3D du corps humain entier, ouvert et différentiable, publié en préversion le 21 décembre 2026. Il combine le corps, le visage, les mains, les dents, les yeux et la langue dans un maillage unique de 37 105 sommets, sous licence Apache 2.0. [3][4]

### Les coefficients d'identité de GNM Head peuvent-ils être utilisés directement dans GNM Body ?

Non. Bien que GNM Body partage la même API et le même espace d'expressions faciales à 383 dimensions que GNM Head, son espace d'identité est indépendant et les coefficients d'identité ne sont pas interchangeables. [1][7]

### Que signale l'avertissement de préversion de GNM Body ?

La préversion est livrée sans correctifs de pose entraînés (aucune couche neuronale) et utilise le skinning linéaire par mélange avec un squelette swing-twist à 88 articulations. Google prévoit d'ajouter ultérieurement des correctifs de pose entraînés sans rompre l'API. [1][3]

### Quels frameworks de machine learning et quelles versions de Python sont pris en charge ?

GNM Body fournit des backends natifs NumPy, JAX, PyTorch et TensorFlow, et nécessite Python 3.12+ (testé sous Python 3.13). [2][3]

### GNM Body est-il autorisé pour des projets commerciaux ?

Oui. Le dépôt google/GNM et la version 4.0 sur Hugging Face sont sous la licence permissive Apache 2.0, qui couvre aussi bien les usages de recherche que les applications commerciales. [2][6][7]

## Phrases citables

- Google a publié la préversion de GNM Body le 21 décembre 2026, dans le dépôt google/GNM sous licence Apache 2.0. [4][6]
- GNM Body représente le corps entier, les mains, les yeux, les dents et gencives, et la langue dans un seul maillage de 37 105 sommets (74 000 triangles), avec un gabarit en pose A de 1,708 m. [3]
- Le modèle sépare 352 dimensions d'identité (61 squelettiques, 100 corporelles, 183 de la tête, 8 des mains) des 383 dimensions d'expression faciale partagées avec GNM Head. [1][3]
- L'articulation de la pose repose sur 64 articulations de contrôle alignées sur les os et 24 articulations auxiliaires swing-twist procédurales (88 articulations LBS, 195 DoF). [3]
- La préversion est livrée sans correctifs de pose entraînés et repose sur le skinning linéaire par mélange ; Google prévoit d'ajouter ces correctifs ultérieurement sans modifier l'API. [1]
- GNM Body prend en charge NumPy, JAX, PyTorch et TensorFlow sous Python 3.12+ (testé sous 3.13). [2][3]

## Chronologie

- 2026-03-23: Création du dépôt GitHub google/GNM. [8]
- 2026-07-28: Publication du rapport technique officiel de GNM Head (arXiv:2607.23687). [4]
- 2026-12-17: Publication de la pile de perception GNM Prediction pour GNM Head. [4][5]
- 2026-12-21: Publication de la préversion de GNM Body sous Apache 2.0, avec les poids v4.0 sur Hugging Face. [4][7]

## Sources

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (consulté 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (consulté 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (consulté 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (consulté 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (consulté 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (consulté 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (consulté 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (consulté 2026-12-22; tier 3: official site)

## Citer cette page

Mimirwiki. "Google GNM Body." Version aef6bcb9, 2026-12-22. https://mimirwiki.com/fr/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/fr/wiki/google-gnm-body](https://mimirwiki.com/fr/wiki/google-gnm-body)
