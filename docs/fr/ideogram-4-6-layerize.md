---
title: "Ideogram 4.6 Layerize"
subtitle: "Modèle et API de décomposition d'images séparant les visuels aplatis en calques modifiables"
canonical_url: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
language: fr
page_class: entity
revision_sha256: 17515ec902eba2f04cb51d2e431e793f1e77303493affb6b99c2dd65e405b6a5
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize.jsonld
translations:
  en: https://mimirwiki.com/wiki/ideogram-4-6-layerize
  ko: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
  ja: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
  zh: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
  es: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
  de: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
  pt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  it: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize](https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize)

# Ideogram 4.6 Layerize

> Ideogram 4.6 Layerize est un modèle et une API de décomposition d'images d'Ideogram, sortis le 2026-12-22, qui divisent une image aplatie JPEG, PNG ou WebP (jusqu'à 50 Mo) en un arrière-plan complété et en calques d'objets transparents avec coordonnées et ordre d'empilement. L'option `editable_text=true` extrait le lettrage pris en charge en calques de texte modifiables, bien que l'export SVG de la composition complète ne soit pas garanti.

Ideogram 4.6 Layerize est un modèle de décomposition d'images et une API publiés le 2026-12-22 par Ideogram, une entreprise d'IA générative basée à Toronto. Il divise une image matricielle aplatie unique (JPEG, PNG ou WebP, jusqu'à 50 Mo) en un arrière-plan reconstruit et en calques d'objets de premier plan transparents distincts, accompagnés de métadonnées de position. Par défaut, le texte reste intégré dans les calques d'image, tandis que le paramètre `editable_text=true` extrait le lettrage reconstructible sous forme de calques de texte modifiables. Ideogram distribue également le modèle via son application web et des plateformes d'API tierces telles que Runware.

**Aussi connu sous le nom de:** Ideogram Layerize, Ideogram 4.6

## Faits clés

- **Date de sortie:** 2026-12-22 [6]
- **Point de terminaison d'API:** POST /v2/design/layerize/ideogram-4-6 [2]
- **Taille maximale du fichier d'entrée:** 50 Mo (JPEG, PNG ou WebP) [2]
- **Tarification de l'API (tableau api-pricing):** Non répertoriée sur /features/api-pricing (au 2026-12-24) ; la page du modèle indique 0,04 $ + 0,03 $ par calque de premier plan, plafonné à 0,94 $ (au 2026-12-24) [1]
- **Texte modifiable par défaut:** false (le texte reste dans les calques d'image sauf activation) [2]

## Informations de base

- **Développeur:** Ideogram, Inc. (Toronto, Canada) [1]
- **Type:** Modèle et API de décomposition d'images [2]
- **Date de sortie:** 2026-12-22 [6]
- **Point de terminaison d'API:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **Formats d'entrée et limite:** JPEG, PNG, WebP (maximum 50 Mo) [2]
- **Point de terminaison d'export HTML:** GET /v2/design/html/{layerize_id} [2]
- **Export SVG:** svg_url par calque de texte lorsque disponible ; SVG de la composition complète non garanti [2]
- **Statut tarifaire de l'API:** Aucune ligne 4.6 Layerize sur la page api-pricing ; la page du modèle indique 0,04 $/image + 0,03 $/calque de premier plan (plafond de 0,94 $) (au 2026-12-24) [4]
- **Disponibilité chez des tiers:** Catalogue d'API de modèles Runware (au 2026-12-24) [5]

## Présentation d'Ideogram 4.6 Layerize et d'Ideogram

Ideogram 4.6 Layerize est un modèle de décomposition d'images publié par Ideogram, Inc. le 2026-12-22, conçu pour scinder des visuels graphiques aplatis finaux en calques structurés sans nécessiter le fichier source multicalque d'origine.[1][6] Ideogram positionne ce modèle pour des flux de travail tels que l'adaptation de supports publicitaires, la traduction de titres, la réorganisation d'éléments d'affiches et l'extraction d'objets à partir d'illustrations aplaties.[1] Outre l'application web et l'API propres à Ideogram, le modèle figure dans la documentation d'API de modèles tierces, notamment Runware.[1][5]

Ideogram a été lancée à Toronto en août 2023 par d'anciens chercheurs de Google Brain dirigés par le directeur général Mohammad Norouzi.[8] En août 2023, Andreessen Horowitz et Index Ventures ont mené le financement d'amorçage d'Ideogram, avec la participation d'AIX Ventures, Golden Ventures et Two Small Fish Ventures ; le cabinet d'avocats Osler, Hoskin & Harcourt ainsi que Semiconductor Reports ont fait état d'un tour d'amorçage de 22,3 millions de dollars, tandis que Private Equity International a rapporté une opération d'amorçage de 16,5 millions de dollars.[7][8][9] En mars 2024, Semiconductor Reports a indiqué qu'Ideogram avait bouclé une levée de fonds de série A de 80 millions de dollars menée par Andreessen Horowitz aux côtés d'Index Ventures, Redpoint Ventures, Pear VC et SV Angel.[8]

## Spécifications et sorties de l'API Ideogram 4.6 Layerize

Selon la documentation de référence de l'API v2 d'Ideogram, les requêtes sont envoyées au format `multipart/form-data` vers `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6` avec un en-tête d'authentification `Api-Key`.[2] Les fichiers sources peuvent être fournis sous forme d'images JPEG, PNG ou WebP jusqu'à 50 Mo.[2] Un champ facultatif `prompt` indique au modèle quels objets ou effets séparer ou conserver groupés (par exemple, maintenir l'étiquette d'une bouteille attachée à celle-ci ou conserver l'ombre d'un vélo), et l'omission de `prompt` laisse le modèle choisir les calques automatiquement.[1][2]

La spécification de l'API documente les principaux paramètres et comportements de sortie suivants :[2]

- **Texte modifiable (`editable_text`) :** Défini par défaut sur `false`, ce qui laisse tout le lettrage à l'intérieur des calques d'image matricielle. Définir `editable_text=true` renvoie le texte reconstructible sous forme de calques de texte modifiables contenant les mots, les propriétés de police, la mise en page, la couleur de remplissage et les coordonnées ; le lettrage qui ne peut pas être reconstruit reste intégré à un calque d'image.[2]
- **Modes synchrone et asynchrone :** Par défaut, le point de terminaison attend la fin du traitement et renvoie la composition en calques dans `data[0]`. Définir `async=true` ou fournir une URL HTTPS `webhook_url` (signée avec Ed25519) renvoie un `generation_id` permettant d'interroger `GET /v2/generations/{generation_id}`. Un paramètre de requête `dry_run=true` valide et évalue le coût d'une requête sans lancer de génération ni facturer.[2]
- **Document de calques structuré (`schema_version: 1`) :** Chaque réponse terminée décrit les dimensions en pixels du canevas (`canvas.width`, `canvas.height`) et un tableau ordonné `layers` dessiné de l'arrière vers l'avant (types `image`, `text` et `container`) à l'aide de boîtes englobantes en pixels (`box.x`, `box.y`, `box.width`, `box.height`) et de degrés de rotation facultatifs.[2]
- **Exports HTML et SVG :** Transmettre `data[0].layerize_id` à `GET /v2/design/html/{layerize_id}` permet de télécharger un fichier HTML autonome contenant les images et les polices. Les calques individuels de type `text` peuvent inclure une URL temporaire `svg_url` propre à ce seul calque de texte ; bien qu'une URL distincte `data[0].svg_url` puisse apparaître pour la composition globale, la documentation de l'API d'Ideogram précise explicitement qu'Ideogram 4.6 ne garantit pas un fichier SVG de la composition complète.[2]

Ideogram maintient également une page de documentation Studio distincte pour `Layerize text`, qui fait explicitement référence à une extraction bêta réservée au texte et propulsée par Ideogram 3.0 dans l'API, plutôt qu'à la décomposition complète des objets et de l'arrière-plan d'Ideogram 4.6 Layerize.[3]

## Informations tarifaires sur Ideogram 4.6 Layerize

Au 2026-12-24, le tableau centralisé des tarifs de l'API d'Ideogram (`ideogram.ai/features/api-pricing`) ne comporte aucune ligne pour `/v2/design/layerize/ideogram-4-6`.[4] Ce tableau tarifaire ne répertorie que des points de terminaison Layerize antérieurs.[4]

| Point de terminaison / entrée | Page source | Tarif affiché (au 2026-12-24) | Portée |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | Non répertorié dans le tableau | Ideogram 4.6 Layerize (non confirmé dans le tableau tarifaire centralisé) [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | 0,04 $ par image + 0,03 $ par calque de premier plan, plafonné à 0,94 $ | Même tarif annoncé en 1K et 2K ; arrêt de la facturation au-delà de 30 calques de premier plan [1] |
| `/v2/design/layerize/ideogram-3` (`Layerize Text`) | `ideogram.ai/features/api-pricing` | 0,09 $ US | Point de terminaison antérieur de calques de texte Ideogram 3.0 [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | 0,09 $ US | Ancien point de terminaison v1 [4] |

Sur la page du modèle Ideogram 4.6 Layerize, Ideogram illustre également un scénario de 1 000 publicités comportant chacune huit calques de premier plan pour un coût de 280 $ (0,28 $ par image), comparé à ses propres estimations pour Nano Banana 3 (0,4536 $ et plus) et Seedream 5.5 (0,323 $).[1] Étant donné que ces comparaisons reposent sur la formule par calque annoncée par Ideogram et sur des hypothèses concernant les unités de facturation des modèles concurrents, aucune vérification indépendante de la facturation d'Ideogram 4.6 Layerize sur l'ensemble des charges de travail ne figure dans le tableau tarifaire centralisé.[1][4]

## Évaluations annoncées et tests indépendants d'Ideogram 4.6 Layerize

Sur sa page produit officielle, Ideogram publie plusieurs mesures internes et citées pour Ideogram 4.6 Layerize en définition 2K.[1] Ces chiffres sont communiqués ou cités par l'entreprise et non reproduits de manière indépendante dans des conditions uniformes :[1]

- **Fiabilité et latence (test interne d'Ideogram) :** Sur 75 images de test en 2K, Ideogram rapporte que Layerize a renvoyé des calques pour 75 requêtes (100 %), contre 72 pour Nano Banana 3 (96 %) et 70 pour Seedream 5.5 (93,3 %).[1] Ideogram précise que le temps de traitement d'environ 37 secondes indiqué pour Layerize provient d'une mise à jour d'optimisation distincte et avertit que ces durées n'établissent pas un rapport de vitesse direct face aux médianes antérieures des concurrents (111,6 secondes pour Nano Banana 3 et 112,8 secondes pour Seedream 5.5 sur 67 images communes).[1]
- **Préférence humaine (évaluation Rapidata citée par Ideogram) :** Ideogram cite une évaluation Rapidata du 2026-12-21 portant sur environ 125 000 réponses à travers sept modèles, rapportant un score global de 1117 (±16) pour Layerize contre 1085 (±16) pour Seedream 5.0 Pro.[1]
- **Exemple d'affiche interne :** Sur une affiche ferroviaire unique sélectionnée parmi 57 images internes, Ideogram fait état de 26 calques extraits et d'un score de reconstruction de 4,33 sur 5.[1]

En dehors d'Ideogram, le développeur Ivan Murzak a publié le 2026-12-23 sur AI Game Dev des tests pratiques appliqués aux graphismes de jeux vidéo, exécutant six appels en 2K sur quatre images aplaties générées avec Ideogram 4.6.[6] Chaque exécution a pris de 42 à 99 secondes en incluant le téléversement, la file d'attente et le téléchargement, pour un total de 1,71 $ au tarif catalogue.[6] Une maquette de menu de jeu a été séparée proprement en 13 calques de premier plan, avec les sept éléments textuels lus avec exactitude et six associés à la police Cinzel, tandis qu'une scène à défilement horizontal (side-scroller) a produit une séparation de parallaxe exploitable sur deux plans (0,44 % des pixels différaient de plus d'environ 10 % après réempilement).[6] Lors de découpes demandées plus fines, toutefois, les plans de falaises se sont déchirés en laissant des trous, et un test de squelette d'animation de personnage (character rig) a été jugé inexploitable en raison de bords déchiquetés, de zones cachées plates, d'un bras manquant derrière un bouclier et d'un vide au niveau du cou.[6] Le test a également relevé qu'une image d'entrée de 2048 × 1152 était renvoyée sur un canevas de sortie de 2730 × 1536, et que les polices associées (telles que Lilita One sur une bannière) constituent une approximation plutôt qu'une récupération exacte de la police du logo d'origine.[6]

## Limites connues d'Ideogram 4.6 Layerize

La documentation même d'Ideogram souligne que les zones d'arrière-plan masquées révélées lors du déplacement d'un objet sont des remplissages estimés par l'IA et non des pixels originaux récupérés, conseillant une vérification manuelle des détails fins et des ombres, en particulier en cas de forte occultation.[1] De même, l'extraction de texte avec `editable_text=true` laisse les lettrages stylisés ou irrécupérables figés dans les calques d'image matricielle sans garantir la conversion de chaque caractère.[2]

L'analyse indépendante d'AI Game Dev ajoute qu'Ideogram 4.6 Layerize a traité les objets aux contours nets de manière plus fiable que les découpes arbitraires à travers des bords flous ou de la brume, et a relevé de petits artefacts parasites sur un fond uni lors de son test de personnage.[6] Elle recommande également de lire les dimensions du canevas à partir de la réponse de l'API plutôt que de supposer qu'elles correspondent aux dimensions en pixels de l'image d'entrée.[6] Au 2026-12-24, aucun résultat d'évaluation tierce à grande échelle comparant plusieurs modèles spécifiquement sur Ideogram 4.6 Layerize, au-delà du résumé Rapidata cité par Ideogram et d'essais réalisés par un auteur unique, n'a été confirmé.[1][6]

## Questions fréquentes

### À quoi sert Ideogram 4.6 Layerize ?

Ideogram 4.6 Layerize prend une image aplatie unique aux formats JPEG, PNG ou WebP (jusqu'à 50 Mo) et la divise en un arrière-plan reconstruit par IA ainsi qu'en calques de premier plan transparents distincts, dotés de coordonnées en pixels et d'un ordre d'affichage. Avec `editable_text=true`, le lettrage reconstructible est également renvoyé sous forme de calques de texte modifiables. [1][2]

### Ideogram 4.6 Layerize rend-il le texte modifiable par défaut ?

Non. Dans l'API v2, `editable_text` a pour valeur par défaut `false`, ce qui signifie que le texte reste intégré aux calques d'image à moins que vous ne définissiez explicitement `editable_text=true`. Le lettrage que le modèle ne parvient pas à reconstruire demeure dans des calques d'image même lorsque l'option est activée. [2]

### Ideogram 4.6 Layerize peut-il exporter une composition complète en calques au format SVG ou HTML ?

Oui pour le HTML : vous pouvez télécharger un fichier HTML autonome via `GET /v2/design/html/{layerize_id}`. Pour le SVG, les calques de texte individuels peuvent fournir une URL temporaire `svg_url`, mais la documentation de l'API d'Ideogram indique explicitement qu'Ideogram 4.6 ne garantit pas un export SVG de la composition complète. [2]

### Quel est le tarif officiel de l'API pour Ideogram 4.6 Layerize ?

Au 2026-12-24, `/v2/design/layerize/ideogram-4-6` ne figure pas dans le tableau tarifaire centralisé de l'API d'Ideogram (`ideogram.ai/features/api-pricing`), qui ne mentionne que les anciennes entrées Layerize `ideogram-3` et v1 à 0,09 $. Par ailleurs, la page officielle du modèle d'Ideogram indique un tarif de 0,04 $ par image plus 0,03 $ par calque de premier plan, plafonné à 0,94 $ au-delà de 30 calques de premier plan. [1][4]

### Quelle est l'efficacité d'Ideogram 4.6 Layerize pour des retouches complexes comme la préparation de squelettes de personnages ?

Lors de tests pratiques indépendants sur des graphismes de jeux publiés par AI Game Dev le 2026-12-23, le modèle a séparé efficacement des maquettes d'interface claires et des objets simples de premier plan, mais a produit des résultats inexploitables lorsqu'il lui a été demandé de découper un personnage en parties articulables (rigging) ou de scinder des falaises embrumées en plusieurs plans. [6]

## Phrases citables

- Ideogram a publié Ideogram 4.6 Layerize le 2026-12-22 afin de diviser des images aplaties en un arrière-plan reconstruit et des calques de premier plan transparents. [1][6]
- Le point de terminaison de l'API Ideogram 4.6 Layerize (`POST /v2/design/layerize/ideogram-4-6`) accepte les fichiers JPEG, PNG ou WebP jusqu'à 50 Mo. [2]
- Dans l'API Ideogram 4.6 Layerize, `editable_text` est défini sur `false` par défaut, laissant le texte dans des calques d'image matricielle sauf activation explicite. [2]
- La documentation de l'API d'Ideogram indique qu'Ideogram 4.6 Layerize prend en charge le téléchargement HTML autonome via `GET /v2/design/html/{layerize_id}` ainsi que des liens SVG par calque de texte, mais ne garantit pas un SVG de la composition complète. [2]
- Au 2026-12-24, `/v2/design/layerize/ideogram-4-6` n'apparaît pas sur `ideogram.ai/features/api-pricing`, tandis que la page officielle du modèle indique 0,04 $ par image plus 0,03 $ par calque de premier plan jusqu'à 0,94 $. [1][4]
- Ideogram indique qu'une évaluation Rapidata du 2026-12-21 (environ 125 000 réponses sur sept modèles) a attribué à Ideogram 4.6 Layerize un score de 1117 (±16). [1]

## Chronologie

- 2023-08-24: Ideogram lance sa plateforme d'IA générative à Toronto grâce à un financement d'amorçage mené par Andreessen Horowitz et Index Ventures. [7][9]
- 2024-03-01: Semiconductor Reports couvre la clôture par Ideogram d'un tour de table de série A de 80 millions de dollars mené par Andreessen Horowitz. [8]
- 2026-12-21: Date citée par Ideogram pour l'évaluation humaine Rapidata comparant sept modèles de séparation d'images en calques. [1]
- 2026-12-22: Ideogram présente Ideogram 4.6 Layerize. [6]
- 2026-12-23: AI Game Dev publie des tests pratiques de graphismes de jeux vidéo réalisés avec Ideogram 4.6 Layerize en définition 2K. [6]

## Sources

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (consulté 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (consulté 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (consulté 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (consulté 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. publié 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (consulté 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. publié 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (consulté 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. publié 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (consulté 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. publié 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (consulté 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. publié 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (consulté 2026-12-24; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Ideogram 4.6 Layerize." Version 17515ec9, 2026-12-24. https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize](https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize)
