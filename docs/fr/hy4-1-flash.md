---
title: "Tencent Hy4.1 Flash"
subtitle: "Modèle multimodal MoE à poids ouverts de 220 Md de paramètres avec mémoire Engram de 63,5 Md et contexte de 1 M par Tencent Hunyuan"
canonical_url: https://mimirwiki.com/fr/wiki/hy4-1-flash
language: fr
page_class: entity
revision_sha256: 4a2e3a5491e44f20ee3d1fbdc18bbc356b2bbd54607dd60b0ff683a02f698507
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/fr/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/fr/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/fr/wiki/hy4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hy4-1-flash
  ko: https://mimirwiki.com/ko/wiki/hy4-1-flash
  ja: https://mimirwiki.com/ja/wiki/hy4-1-flash
  zh: https://mimirwiki.com/zh/wiki/hy4-1-flash
  es: https://mimirwiki.com/es/wiki/hy4-1-flash
  de: https://mimirwiki.com/de/wiki/hy4-1-flash
  pt: https://mimirwiki.com/pt/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  it: https://mimirwiki.com/it/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/fr/wiki/hy4-1-flash](https://mimirwiki.com/fr/wiki/hy4-1-flash)

# Tencent Hy4.1 Flash

> Tencent Hy4.1 Flash (Hy4.1-flash) est un modèle MoE multimodal à poids ouverts publié par Tencent Hunyuan le 24 décembre 2026 pour la bureautique, le développement frontend et l'utilisation d'ordinateur. Il compte ~220 Md de paramètres (tronc linguistique 155,5 Md, table Engram 63,5 Md, ViT 0,43 Md, drafter DFly2.1 0,85 Md), ~12 Md actifs par jeton et un contexte de 1 048 576 jetons (sortie max. 65 536 sur OpenRouter). Le tarif API standard sur OpenRouter est de 0,07 $ en entrée, 0,281 $ en sortie et 0,003 $ en lecture de cache par million de jetons. Tencent annonce un score non vérifié de 74,9 % sur OSWorld 2.1 (+6,8 points sur Hy4 flash). Sous Tencent Hy License 1.0 (non Apache-2.0), les services MaaS dépassant 50 M$ US de revenus annuels ou 100 M d'utilisateurs actifs mensuels requièrent une licence commerciale distincte, hors usage interne.

Tencent Hy4.1 Flash (tencent/Hy4.1-flash) est un modèle d'intelligence artificielle multimodal à mélange d'experts (Mixture-of-Experts, MoE) à poids ouverts publié par Tencent Hunyuan le 24 décembre 2026. Acceptant du texte et des images en entrée pour produire du texte, il totalise environ 220 milliards de paramètres (dont 63,5 Md de paramètres de mémoire n-gramme Engram) avec environ 12 Md de paramètres actifs par jeton et une fenêtre de contexte de 1 million de jetons, sous licence personnalisée Tencent Hy License, Version 1.0.

**Aussi connu sous le nom de:** Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash, 텐센트 Hy4.1 플래시

## Faits clés

- **Développeur / Sortie:** Tencent Hunyuan ; 24 décembre 2026 [7]
- **Architecture:** MoE de 220 Md (tronc 155,5 Md + Engram 63,5 Md + ViT 0,43 Md + DFly2.1 0,85 Md) ; ~12 Md actifs [5]
- **Contexte / Sortie max.:** 1 M de jetons (1 048 576) ; 65 536 max. en complétion (OpenRouter) [3]
- **Prix catalogue API (OpenRouter):** 0,07 $ entrée / 0,281 $ sortie / 0,003 $ lecture en cache par 1 M de jetons (au 2026-12-26) [3]
- **Licence:** Tencent Hy License 1.0 (MaaS > 50 M$ de revenus ou > 100 M MAU requiert une licence distincte) [6]

## Informations de base

- **Nom du modèle:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **Développeur:** Tencent Hunyuan [4]
- **Date de sortie:** 24 décembre 2026 [3]
- **Modalités:** Entrée texte et image -> sortie texte [5]
- **Répartition des paramètres:** 155,5 Md MoE + 63,5 Md Engram + 0,43 Md ViT + 0,85 Md DFly2.1 (~220 Md au total) [5]
- **Paramètres actifs:** 11,3 Md texte + 0,43 Md vision (~12 Md/jeton ; 16 routés sur 512 + 1 partagé) [5]
- **Fenêtre de contexte:** 1 048 576 jetons (la recette vLLM teste 131 072 jetons) [1]
- **Tarification catalogue API:** 0,07 $ entrée / 0,281 $ sortie / 0,003 $ lecture en cache par 1 M de jetons [3]
- **Quantification officielle:** BF16 et INT4 (tencent/Hy4.1-flash-INT4) ; versions GGUF AngelSlim [8]
- **Licence:** Tencent Hy License, Version 1.0 (personnalisée ; non Apache-2.0) [6]

## Sortie, modalités et écosystème de déploiement

Tencent Hunyuan a publié **Tencent Hy4.1 Flash** (`tencent/Hy4.1-flash`) le **24 décembre 2026**, mettant à jour le modèle précédent Hy4 flash pour l'édition bureautique courante, le développement frontend et les tâches d'utilisation d'ordinateur (navigation web, remplissage de formulaires et organisation de fichiers).[3][5][7][10] Il accepte nativement du texte et des images en entrée, produit du texte en sortie et permet d'activer ou de désactiver le raisonnement en complément de l'appel d'outils et des sorties structurées.[3][5]

Outre les poids BF16 et INT4 officiels (`tencent/Hy4.1-flash-INT4`) sur Hugging Face, Tencent et des contributeurs communautaires ont publié des versions GGUF (`AngelSlim/Hy4.1-flash-GGUF`), une recette de déploiement **vLLM** et un guide pratique (**cookbook**) **SGLang**.[1][2][8][9]

## Architecture, mémoire Engram et exigences d'hébergement local

Selon les fichiers officiels `README.md` et `config.json` sur GitHub, Hy4.1 Flash conserve un **tronc linguistique à 42 couches** (1 couche feed-forward dense + 41 couches MoE, dimension cachée de 3 072, taille de vocabulaire de 120 832) reliées par des hyper-connexions d'identité (identity Hyper-Connections, `iHC`).[5][10] Par rapport à Hy4, Tencent cite trois éléments architecturaux clés : une **attention hybride** (attention creuse compressée IndexPool entrelacée dans un rapport 1:3 avec une attention à fenêtre glissante), **LatentMoE** (**16 experts actifs sur 512 routés** plus 1 expert partagé) et des **plongements n-grammes Engram** récupérés via des recherches par hachage multi-têtes.[5]

| Composant | Paramètres annoncés | Rôle / Remarque |
| --- | --- | --- |
| **Tronc linguistique (MoE)** | 155,5 Md | 42 couches (1 dense + 41 MoE) ; **11,3 Md actifs** par jeton [5] |
| **Mémoire n-gramme Engram** | 63,5 Md | Arrondi à 64 Md dans l'introduction du README ; **~127 Go de tables** conservées en RAM hôte par défaut dans vLLM [1][5] |
| **Encodeur de vision (ViT)** | 0,43 Md | Adapté de `SigLIP2-So400m-Patch16-Res512` (actif pour les entrées visuelles) [5] |
| **Drafter DFly2.1** | 0,85 Md | Module de décodage spéculatif intégré à 5 couches réutilisant le cache KV et les indices creux [5] |

Bien que le point de contrôle prenne en charge une fenêtre de contexte de **1 048 576 jetons** (`config.json` et OpenRouter), la **recette vLLM** précise que `131 072` jetons est le contexte le plus long testé dans son exemple de déploiement, qu'**une image Docker dédiée `vllm/vllm-openai:hy41-flash`** est requise (aucun paquet wheel vLLM publié ne prend encore le modèle en charge) et que les **tables Engram de 127 Go** résident **par défaut dans la RAM hôte** en plus de la mémoire GPU.[1][10] Pour la quantification locale, `AngelSlim/Hy4.1-flash-GGUF` répertorie les formats `Q4_K_M` (`156,79 Gio`, 6,05 bpw au total / 5,27 bpw hors Engram), `SPARK-4Bit` (`151,3 Gio`), `SPARK-4Bit-Fast` (`148,6 Gio`), `Q3_K` (`144,70 Gio`) et `IQ2-AH` (`125,73 Gio`).[9]

## Tarification API et évaluations annoncées par l'entreprise

Sur **OpenRouter** (vérifié le 26 décembre 2026), le tarif catalogue standard de l'API pour `tencent/hy4.1-flash` est identique à celui de Hy4 flash : **0,07 $ par million de jetons d'entrée**, **0,281 $ par million de jetons de sortie** et **0,003 $ par million de jetons d'entrée lus en cache** (avec des remises promotionnelles temporaires affichées par certains fournisseurs, tels que Tencent Cloud à `0,035 $ / 0,1405 $ / 0,0015 $` et DeepInfra à `0,056 $ / 0,2248 $ / 0,0024 $`).[3][11] OpenRouter indique une fenêtre de contexte de `1 048 576` jetons et jusqu'à **`65 536` jetons de complétion**.[3]

Dans son fichier `README.md` sur GitHub, **Tencent déclare** avoir intégré l'environnement d'évaluation (`harness`) `WorkBuddy` à l'apprentissage par renforcement et atteint un **taux de réussite des tâches de `74,9 %` sur `OSWorld 2.1`**, présenté comme supérieur de **+6,8 points de pourcentage** à celui de Hy4 flash.[5][11] Aucune reproduction indépendante par des tiers (telle que des évaluations de Vals AI ou d'Artificial Analysis) n'a encore été confirmée.[11]

## Tencent Hy License, Version 1.0 (non Apache-2.0)

Hy4.1 Flash n'est **pas** publié sous licence Apache-2.0 ou MIT. Son fichier `LICENSE` indique explicitement que la **`Tencent Hy License, Version 1.0`** « n'est pas la licence Apache, Version 2.0, et n'est ni approuvée par l'Apache Software Foundation ni affiliée à celle-ci » (« is not the Apache License, Version 2.0, and is not endorsed by or affiliated with the Apache Software Foundation »).[6]

En vertu de la **Section 10 (Conditions commerciales supplémentaires)**, les opérateurs d'une activité de **modèle en tant que service (Model-as-a-Service, MaaS)** (offrant à des tiers un accès à distance à l'inférence ou à l'ajustement fin, par exemple via une API) doivent obtenir une **licence écrite distincte** auprès de Tencent (`hy_partners@tencent.com`) avant d'utiliser ou de continuer à utiliser le modèle ou des œuvres dérivées si **l'un ou l'autre** des seuils suivants est atteint :[6]

- **Seuil de chiffre d'affaires (Sec. 10.2(a)) :** le chiffre d'affaires brut mondial cumulé dépasse **50 millions de dollars américains** (ou l'équivalent) sur toute période de 12 mois consécutifs, qu'il provienne ou non du modèle.[6]
- **Seuil d'utilisateurs (Sec. 10.2(b)) :** tout produit ou service fourni par l'opérateur compte plus de **100 millions d'utilisateurs actifs mensuels (MAU)** au cours d'un mois civil donné.[6]

La **Section 10.3 (Usage interne)** exempte l'utilisation strictement interne dans laquelle ni le modèle, ni les œuvres dérivées, ni leurs sorties ne sont mis à la disposition de tiers.[6]

## Éléments non confirmés

Au 26 décembre 2026, les éléments suivants restent non confirmés dans les sources citées :

- **Évaluations indépendantes :** le score sur `OSWorld 2.1` (`74,9 %`), les performances revendiquées en développement frontend et les gains de vitesse de DFly2.1 proviennent uniquement des documents de lancement de Tencent ; aucun score sur un classement indépendant n'est encore confirmé.[5][11]
- **Matériel exact pour le déploiement avec contexte de 1 M :** bien que le modèle annonce un contexte de 1 M de jetons, la recette publiée par vLLM teste jusqu'à `131 072` jetons ; les profils de mémoire et de latence sur l'intégralité du contexte de 1 M ne sont pas confirmés.[1]
- **Durée des tarifs promotionnels :** la durée des remises temporaires des fournisseurs sur OpenRouter (50 % de réduction chez Tencent Cloud, 20 % chez DeepInfra) n'est pas précisée dans le résumé cité.[3]

## Questions fréquentes

### Tencent Hy4.1 Flash est-il publié sous licence Apache-2.0 ou MIT ?

Non. Il utilise la licence personnalisée Tencent Hy License, Version 1.0, qui précise explicitement ne pas être la licence Apache-2.0. La section 10 exige une licence écrite distincte pour les fournisseurs MaaS dépassant 50 millions de dollars américains de chiffre d'affaires brut mondial sur 12 mois ou 100 millions d'utilisateurs actifs mensuels, à l'exception d'un usage strictement interne (section 10.3). [6]

### Combien coûte Tencent Hy4.1 Flash via l'API ?

Le tarif catalogue standard de l'API sur OpenRouter est de 0,07 $ par million de jetons d'entrée, 0,281 $ par million de jetons de sortie et 0,003 $ par million de jetons lus en cache, inchangé par rapport à Hy4 flash. Certains fournisseurs affichaient des remises promotionnelles temporaires sur OpenRouter au 26 décembre 2026. [3][11]

### Quels sont le nombre de paramètres et la taille de contexte de Hy4.1 Flash ?

Il compte environ 220 Md de paramètres au total (tronc MoE de 155,5 Md, mémoire Engram de 63,5 Md, ViT de 0,43 Md et drafter DFly2.1 de 0,85 Md) avec environ 12 Md de paramètres actifs par jeton (11,3 Md pour le texte + 0,43 Md pour la vision). Il prend en charge une fenêtre de contexte de 1 M de jetons (1 048 576), bien que la recette de déploiement publiée pour vLLM teste 131 072 jetons. [1][5][10]

### Quelle mémoire matérielle est nécessaire pour exécuter Hy4.1 Flash en local ?

Dans la configuration par défaut de vLLM, les tables Engram de 127 Go restent dans la RAM hôte séparément de la mémoire GPU, et une image Docker dédiée (vllm/vllm-openai:hy41-flash) est requise. Les versions GGUF communautaires vont de 125,73 Gio (IQ2-AH) à 156,79 Gio (Q4_K_M). [1][9]

### Le score de 74,9 % sur OSWorld 2.1 est-il vérifié de manière indépendante ?

Non. Le taux de réussite des tâches de 74,9 % sur OSWorld 2.1 (+6,8 points par rapport à Hy4 flash) est un chiffre communiqué par l'entreprise dans le README GitHub de Tencent ; aucune évaluation indépendante par des tiers n'est encore confirmée. [5][11]

## Phrases citables

- Tencent Hunyuan a publié Hy4.1 Flash (tencent/Hy4.1-flash) le 24 décembre 2026 en tant que modèle MoE multimodal à poids ouverts (~220 Md au total : tronc de 155,5 Md, Engram de 63,5 Md, ViT de 0,43 Md, DFly2.1 de 0,85 Md ; ~12 Md actifs par jeton) avec un contexte de 1 048 576 jetons. [5][7][10]
- OpenRouter affiche un tarif API standard de 0,07 $ en entrée, 0,281 $ en sortie et 0,003 $ en lecture de cache par million de jetons (65 536 jetons de complétion au maximum), identique aux tarifs de Hy4 flash. [3][11]
- Tencent annonce un taux de réussite des tâches de 74,9 % sur OSWorld 2.1 (+6,8 points de pourcentage par rapport à Hy4 flash) ; aucune reproduction indépendante de ce benchmark n'est encore confirmée. [5][11]
- La recette vLLM indique que Hy4.1 Flash nécessite l'image Docker dédiée vllm/vllm-openai:hy41-flash, teste jusqu'à 131 072 jetons de contexte et conserve par défaut les tables Engram de 127 Go dans la RAM hôte. [1]
- La licence Tencent Hy License, Version 1.0 (non Apache-2.0) exige une licence commerciale distincte pour les activités MaaS dépassant 50 millions de dollars américains de chiffre d'affaires brut mondial sur 12 mois ou 100 millions de MAU, avec une exemption pour un usage strictement interne. [6]

## Chronologie

- 2026-12-24: Tencent Hunyuan a publié le modèle à poids ouverts Hy4.1 Flash (BF16 et INT4) sur Hugging Face et GitHub sous licence Tencent Hy License 1.0. [3][6][7][8]
- 2026-12-26: OpenRouter a référencé les tarifs API standards (0,07 $ / 0,281 $ / 0,003 $) et des recettes de déploiement (vLLM, SGLang, AngelSlim GGUF) ont été publiées. [1][2][3][9]

## Sources

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (consulté 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (consulté 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. publié 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (consulté 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub Repository). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (consulté 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (consulté 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (consulté 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (Model Card). Hugging Face (Tencent). publié 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (consulté 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (Model Card). Hugging Face (Tencent). publié 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (consulté 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (Quantized GGUF Builds). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (consulté 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (consulté 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. publié 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (consulté 2026-12-26; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Tencent Hy4.1 Flash." Version 4a2e3a54, 2026-12-26. https://mimirwiki.com/fr/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/fr/wiki/hy4-1-flash](https://mimirwiki.com/fr/wiki/hy4-1-flash)
