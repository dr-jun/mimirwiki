---
title: "Qwen-Image-3.5"
subtitle: "IA d'Alibaba pour créer et retoucher des images : tarifs, limites"
canonical_url: https://mimirwiki.com/fr/wiki/qwen-image-3-5
language: fr
page_class: entity
revision_sha256: 4deb3819cddc157f8c1aead88b788ca0defb999efa2a4c450256413b3efa67bf
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/qwen-image-3-5.md
  txt: https://mimirwiki.com/fr/wiki/qwen-image-3-5.txt
  json: https://mimirwiki.com/fr/wiki/qwen-image-3-5.json
  jsonld: https://mimirwiki.com/fr/wiki/qwen-image-3-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen-image-3-5
  ko: https://mimirwiki.com/ko/wiki/qwen-image-3-5
  ja: https://mimirwiki.com/ja/wiki/qwen-image-3-5
  zh: https://mimirwiki.com/zh/wiki/qwen-image-3-5
  es: https://mimirwiki.com/es/wiki/qwen-image-3-5
  de: https://mimirwiki.com/de/wiki/qwen-image-3-5
  pt: https://mimirwiki.com/pt/wiki/qwen-image-3-5
  ru: https://mimirwiki.com/ru/wiki/qwen-image-3-5
  it: https://mimirwiki.com/it/wiki/qwen-image-3-5
  hi: https://mimirwiki.com/hi/wiki/qwen-image-3-5
  ar: https://mimirwiki.com/ar/wiki/qwen-image-3-5
---

> Canonical page: [https://mimirwiki.com/fr/wiki/qwen-image-3-5](https://mimirwiki.com/fr/wiki/qwen-image-3-5)

# Qwen-Image-3.5

> Qwen-Image-3.5 est un modèle d'IA de génération et de retouche d'images lancé par Alibaba le 30 décembre 2026, facturé sur le palier Singapour International d'Alibaba Cloud à 0,012 $ par image générée en 1K et 0,008 $ par photo en entrée. Il permet de combiner jusqu'à 10 photos en une requête et de générer des arrière-plans transparents. Alibaba affirme que les zones non modifiées restent intactes après plus de 100 retouches, ce qui n'a fait l'objet d'aucune vérification indépendante à ce jour. Alibaba n'ayant pas publié les poids du modèle, une installation locale est impossible.

Qwen-Image-3.5 est un modèle d'IA lancé par Alibaba le 30 décembre 2026 pour la création et la retouche d'images. Les utilisateurs décrivent une scène par écrit pour générer une nouvelle image ou soumettent des photos existantes accompagnées d'instructions textuelles pour les modifier. Alibaba Cloud propose Qwen-Image-3.5 sous forme d'API hébergée plutôt que de fichier téléchargeable.

**Aussi connu sous le nom de:** Qwen Image 3.5, qwen-image-3.5

## Faits clés

- **Date de sortie:** 30 décembre 2026 [1]
- **Développeur:** Alibaba (Alibaba Cloud Model Studio) [1]
- **Tarif Singapour International:** 0,008 $ en entrée, 0,012 $ par sortie 1K, 0,024 $ par sortie 2K (au 2026-12-30) [1]
- **Nombre maximal d'entrées de référence:** Jusqu'à 10 images en entrée par requête (au 2026-12-30) [1]
- **Poids ouverts:** API fermée uniquement ; poids non publiés (au 2026-12-31) [5]
- **Classement en retouche le jour du lancement:** 5e sur Artificial Analysis (Elo 1 197) ; 3e ex aequo sur Arena (1 481) (au 2026-12-30) [6]

## Informations de base

- **Développeur:** Alibaba (équipe Qwen) [5]
- **Plateforme de service:** Alibaba Cloud Model Studio [1]
- **Date de sortie:** 30 décembre 2026 [1]
- **Identifiant du modèle:** qwen-image-3.5 [1]
- **Distribution:** API hébergée uniquement (poids non publiés) (au 2026-12-31) [5]
- **Tarif en entrée (Singapour International):** 0,008 $ par image en entrée (au 2026-12-30) [1]
- **Tarif en sortie (Singapour International):** 0,012 $ (1K) / 0,024 $ (2K) par image (au 2026-12-30) [1]
- **Tarif en sortie (Mondial et Pékin):** 0,011307 $ (1K) / 0,022613 $ (2K) par image (au 2026-12-30) [1]
- **Palier maximal en sortie:** 2K (environ 2 048 pixels) (au 2026-12-30) [2]
- **Images de référence par appel:** 1 à 10 images (au 2026-12-30) [2]
- **Arrière-plan transparent:** Pris en charge via force_rgba (mutuellement exclusif avec consistent_edit) (au 2026-12-30) [2]
- **Invite négative:** Non prise en charge (au 2026-12-30) [1]
- **Limites de débit:** 60 requêtes par minute ; 10 tâches asynchrones simultanées (au 2026-12-30) [1]
- **Conservation des URL de sortie:** 24 heures (au 2026-12-30) [2]

## Présentation de Qwen-Image-3.5

Qwen-Image-3.5 est un modèle d'IA unifié de génération et de retouche d'images lancé par Alibaba le 30 décembre 2026.[1] Les utilisateurs fournissent des descriptions écrites pour générer une nouvelle image, ou transmettent des photos existantes accompagnées d'instructions textuelles pour les modifier.[1][2]

Alibaba a ajouté Qwen-Image-3.5 à la liste des modèles récemment publiés sur Alibaba Cloud Model Studio le 30 décembre 2026.[3] Les développeurs interrogent le modèle via une API, un mécanisme permettant à d'autres logiciels d'envoyer des requêtes à un modèle hébergé.[2] La définition en sortie se décline en paliers 1K (environ 1 024 pixels de côté) et 2K (environ 2 048 pixels de côté).[1][2]

## Tarification de l'API Qwen-Image-3.5 et exemples de coûts

Au 30 décembre 2026, Alibaba Cloud Model Studio facture séparément chaque photo envoyée en entrée et chaque image générée en sortie.[1] Le tableau ci-dessous présente les tarifs officiels par image selon le périmètre de déploiement.[1]

| Périmètre | Photo en entrée (par image) | Sortie 1K (par image) | Sortie 2K (par image) |
| --- | --- | --- | --- |
| Singapour, International | 0,008 $ | 0,012 $ | 0,024 $ |
| Mondial (Singapour, Virginie, Hong Kong, Francfort, Tokyo) | 0,007067 $ | 0,011307 $ | 0,022613 $ |
| Chine (Pékin) | 0,007067 $ | 0,011307 $ | 0,022613 $ |

Étant donné que chaque cycle de retouche renvoie une image en entrée au modèle, les modifications successives facturent les frais d'entrée à chaque étape.[2][6] Le tableau ci-dessous indique des exemples de coûts totaux calculés par OrcaRouter selon les tarifs Singapour International au 30 décembre 2026.[6]

| Tâche | Coût estimé |
| --- | --- |
| Générer une image 1K à partir d'un texte | 0,012 $ |
| Retoucher une photo avec sortie en 1K | 0,020 $ |
| Combiner 10 photos en une sortie 2K | 0,104 $ |
| Retoucher une photo 100 fois de suite (1K) | Environ 2,00 $ |

Des plateformes tierces proposent également Qwen-Image-3.5 à des tarifs distincts.[5] Venice.ai facture à partir de 0,02 $ pour une image générée en 1K et 0,03 $ pour une image en 2K, en ajoutant 0,01 $ par photo en entrée lors des retouches.[5]

## Fonctionnalités de Qwen-Image-3.5

La documentation d'Alibaba Cloud recense cinq fonctionnalités principales pour Qwen-Image-3.5 dans la création et la retouche d'images.[1][2]

- **Fusion multi-images :** Les utilisateurs peuvent soumettre de 1 à 10 photos de référence en une seule requête afin de combiner des personnes, des produits, des arrière-plans et des styles.[1][2]
- **Contrôles de retouche ciblés :** Les utilisateurs peuvent désigner les zones à modifier par sélection de région, masques et annotations au pinceau.[1]
- **Arrière-plans transparents :** L'activation de `force_rgba` produit des arrière-plans transparents, c'est-à-dire des fonds vides permettant de superposer proprement des produits, des logos ou des icônes sur d'autres éléments graphiques.[1][2]
- **Retouche itérative :** L'activation de `consistent_edit` bascule le modèle en mode de retouche itérative, conçu pour modifier une même image plusieurs fois de suite.[2]
- **Texte multilingue intégré à l'image :** Le modèle génère du texte au sein des images dans des dizaines de langues.[1]

La couverture médiatique du lancement rapportée par OrcaRouter a cité dix langues pour le texte intégré aux images : chinois, anglais, japonais, coréen, espagnol, portugais, allemand, français, arabe et hindi.[6] Alibaba affirme que Qwen-Image-3.5 préserve la cohérence au niveau du pixel sur plus de 100 cycles de retouches séquentielles, bien qu'aucune vérification indépendante n'ait encore été publiée.[1][6]

Les paramètres `force_rgba` et `consistent_edit` sont tous deux désactivés par défaut, et les utilisateurs ne peuvent pas activer ces deux options dans une même requête.[2] Les URL des images générées restent actives pendant 24 heures, ce qui oblige les utilisateurs à télécharger leurs fichiers rapidement.[2] Les filigranes visibles sont désactivés par défaut.[2]

## Limites et modalités d'accès à Qwen-Image-3.5

Qwen-Image-3.5 présente plusieurs limites techniques et d'accès documentées par Alibaba Cloud et des évaluateurs tiers au 31 décembre 2026.[1][5][6] Le palier de sortie maximal étant fixé à 2K, le modèle ne produit pas d'images en 4K.[1][5][6] Qwen-Image-3.5 ne prend pas non plus en charge les invites négatives (negative prompts), qui sont des instructions distinctes indiquant à une IA les éléments à exclure.[1][2]

Alibaba Cloud applique des limites de débit de 60 requêtes par minute et de 10 tâches asynchrones simultanées dans toutes les régions répertoriées.[1] OrcaRouter a souligné le jour du lancement qu'Alibaba n'avait publié ni le nombre de paramètres ni de rapport technique pour Qwen-Image-3.5.[6]

Alibaba n'a pas publié les poids du modèle, c'est-à-dire les fichiers nécessaires pour exécuter un modèle localement ; les utilisateurs ne peuvent donc pas télécharger Qwen-Image-3.5 sur leurs propres ordinateurs.[5][6] À l'inverse, l'équipe Qwen d'Alibaba avait précédemment publié les poids de Qwen-Image-2.1 sur Hugging Face sous la licence Qwen Research License.[4] Actuellement, les utilisateurs accèdent à Qwen-Image-3.5 via Alibaba Cloud Model Studio ou des hébergeurs d'API tiers tels que Venice.ai.[1][3][5]

## Classements de Qwen-Image-3.5 le jour du lancement

Des classements indépendants fondés sur le vote à l'aveugle ont publié les premières positions de Qwen-Image-3.5 le 30 décembre 2026, les votants comparant côte à côte des images anonymisées.[6] OrcaRouter, un service de routage de modèles d'IA ayant précisé ne pas commercialiser Qwen-Image-3.5, a rapporté les chiffres du jour de lancement ci-dessous au 30 décembre 2026.[6]

| Classement | Catégorie | Rang | Score |
| --- | --- | --- | --- |
| Artificial Analysis | Retouche d'images (Image Editing) | 5e | 1 197 |
| Artificial Analysis | Retouche au niveau de l'objet (ajout, suppression, remplacement) | 1er | 1 231 |
| Artificial Analysis | Texte vers image (Text-to-Image) | 8e | 1 190 |
| Arena | Retouche d'image unique (Single-Image Edit) | 3e ex aequo | 1 481 |
| Arena | Retouche multi-images (Multi-Image Edit) | 4e | 1 476 |
| Arena | Texte vers image (Text-to-Image) | 8e | - |

Les scores d'Artificial Analysis et d'Arena reposant sur des panels de votants et des échelles différents, il n'est pas possible de comparer directement leurs valeurs numériques.[6] Sur Artificial Analysis, le classement en retouche d'images le jour du lancement s'appuyait sur environ 6 000 votes, soit près d'un tiers du nombre de votes des modèles en tête plus anciens, ce qui signifie que les positions peuvent évoluer à mesure que de nouveaux votes sont enregistrés.[6]

## Questions fréquentes

### Qu'est-ce que Qwen-Image-3.5 ?

Qwen-Image-3.5 est un modèle d'IA hébergé lancé par Alibaba le 30 décembre 2026, destiné à générer des images à partir de texte et à retoucher des photos existantes. Les utilisateurs peuvent soumettre jusqu'à 10 photos de référence en une seule requête et générer des images avec arrière-plan transparent via Alibaba Cloud Model Studio. [1][2]

### Combien coûte Qwen-Image-3.5 par image ?

Sur le périmètre Singapour International d'Alibaba Cloud au 30 décembre 2026, Qwen-Image-3.5 coûte 0,012 $ par image générée en 1K, 0,024 $ par image générée en 2K et 0,008 $ par photo en entrée. La retouche d'une photo vers une sortie 1K revient à 0,020 $, tandis que les périmètres Mondial et Pékin facturent 0,007067 $ par entrée et 0,011307 $ par sortie 1K. [1][6]

### Qwen-Image-3.5 peut-il créer des arrière-plans transparents ?

Qwen-Image-3.5 peut générer des arrière-plans transparents en activant l'option force_rgba pour obtenir une sortie RGBA à quatre canaux. Les utilisateurs ne peuvent pas activer simultanément force_rgba et l'option consistent_edit dans une même requête API, et ces deux options sont désactivées par défaut. [1][2]

### Puis-je télécharger Qwen-Image-3.5 et l'exécuter sur mon propre ordinateur ?

Les utilisateurs ne peuvent pas télécharger Qwen-Image-3.5 pour l'exécuter localement car Alibaba n'a pas publié les poids du modèle au 31 décembre 2026. Le modèle est uniquement accessible via des API hébergées telles qu'Alibaba Cloud Model Studio et Venice.ai, contrairement au modèle antérieur Qwen-Image-2.1. [4][5][6]

### Qwen-Image-3.5 conserve-t-il le reste d'une photo intact après de nombreuses retouches ?

Alibaba affirme que Qwen-Image-3.5 maintient la cohérence des zones non modifiées sur plus de 100 cycles de retouches séquentielles lors de l'utilisation de consistent_edit. Ce chiffre repose sur les propres déclarations d'Alibaba issues des démonstrations de lancement, et aucun test indépendant multi-cycles ne l'a vérifié au 30 décembre 2026. [1][2][6]

### Comment Qwen-Image-3.5 se classe-t-il face aux autres outils de retouche d'images ?

Au 30 décembre 2026, Qwen-Image-3.5 s'est classé 5e en retouche d'images sur Artificial Analysis (1 197) et 1er en retouche au niveau de l'objet (1 231). Sur Arena, Qwen-Image-3.5 a terminé 3e ex aequo en retouche d'image unique (1 481). Ces classements du jour de lancement reposaient sur environ 6 000 votes sur Artificial Analysis et sont susceptibles d'évoluer avec l'arrivée de nouveaux votes. [6]

## Phrases citables

- Alibaba a lancé Qwen-Image-3.5 le 30 décembre 2026 sur Alibaba Cloud Model Studio sous la forme d'une API unifiée de génération et de retouche d'images. [1][3]
- Sur le périmètre Singapour International d'Alibaba Cloud au 30 décembre 2026, Qwen-Image-3.5 facture 0,008 $ par image en entrée, 0,012 $ par image générée en 1K et 0,024 $ par image générée en 2K. [1]
- Qwen-Image-3.5 accepte de 1 à 10 images de référence par requête, plafonne la définition de sortie à 2K, ne prend pas en charge les invites négatives et limite les comptes à 60 requêtes par minute. [1][2]
- Qwen-Image-3.5 prend en charge les sorties RGBA transparentes via force_rgba et la retouche séquentielle via consistent_edit, mais ces deux paramètres sont mutuellement exclusifs et les URL générées expirent au bout de 24 heures. [2]
- Alibaba affirme que Qwen-Image-3.5 maintient une cohérence au niveau du pixel sur plus de 100 cycles de retouches séquentielles, une déclaration du fournisseur sans vérification indépendante au 30 décembre 2026. [1][6]
- Au 31 décembre 2026, Alibaba n'a pas publié les poids de Qwen-Image-3.5, alors que les poids du modèle antérieur Qwen-Image-2.1 avaient été publiés sur Hugging Face sous la licence Qwen Research License. [4][5][6]
- Au 30 décembre 2026, OrcaRouter a rapporté que Qwen-Image-3.5 occupait la 5e place en retouche d'images sur Artificial Analysis (1 197), la 1re place en retouche au niveau de l'objet (1 231), la 3e place ex aequo en retouche d'image unique sur Arena (1 481) et la 8e place en génération de texte vers image dans les deux classements. [6]

## Chronologie

- 2026-12-30: Alibaba lance Qwen-Image-3.5 sur Alibaba Cloud Model Studio ainsi que sur des API tierces. [1][3][5]

## Sources

1. qwen-image-3.5. Alibaba Cloud. publié 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5 (consulté 2026-12-31; tier 3: official site)
2. Qwen-Image image generation and editing text-to-image image-to-image API calling methods. Alibaba Cloud. publié 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference (consulté 2026-12-31; tier 3: official site)
3. Explore Qwen3, Wan2.6 & Latest Models on Model Studio. Alibaba Cloud. publié 2026-12-31. https://www.alibabacloud.com/help/en/model-studio/newly-released-models (consulté 2026-12-31; tier 3: official site)
4. Qwen/Qwen-Image-2.1 · Hugging Face. Qwen. https://huggingface.co/Qwen/Qwen-Image-2.1 (consulté 2026-12-31; tier 3: official site)
5. Qwen Image 3.5: Pricing, Specs & Access | Venice. Venice.ai. https://venice.ai/models/qwen-image-3-5 (consulté 2026-12-31; tier 2: academic or news)
6. Qwen-Image-3.5 Lands at #5 in Image Editing on Artificial Analysis. OrcaRouter. publié 2026-12-30. https://www.orcarouter.ai/blog/qwen-image-3-5-launch-image-editing-rank (consulté 2026-12-31; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Qwen-Image-3.5." Version 4deb3819, 2026-12-31. https://mimirwiki.com/fr/wiki/qwen-image-3-5
---

Canonical page: [https://mimirwiki.com/fr/wiki/qwen-image-3-5](https://mimirwiki.com/fr/wiki/qwen-image-3-5)
