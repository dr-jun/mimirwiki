---
title: "Ling-3.3-flash"
subtitle: "Modèle de langage MoE multimodal natif de 560 milliards de paramètres (25 milliards actifs) sous licence MIT par inclusionAI (Ant Group) avec une fenêtre de contexte d'un million de tokens"
canonical_url: https://mimirwiki.com/fr/wiki/ling-3-3-flash
language: fr
page_class: entity
revision_sha256: 2673bd69a9d247b86886d6aa36ef054a566f14f6dbfcd5e90fa7ecd3f45784b2
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/fr/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/fr/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/fr/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/fr/wiki/ling-3-3-flash](https://mimirwiki.com/fr/wiki/ling-3-3-flash)

# Ling-3.3-flash

> Publié le 24 décembre 2026 sous licence MIT, Ling-3.3-flash succède à Ling-3.2-flash (7 décembre 2026) à la même échelle de paramètres, avec une attention clairsemée compressée, un tronc MoE à 72 couches (512 experts routés, 8 actifs) et un décodage spéculatif DSpark optionnel. Dans la fiche du modèle, les scores autodéclarés progressent nettement par rapport à Ling-3.2-flash sur Artificial Analysis Intelligence Index v5.1.1 (de 30 à 41), Terminal-Bench-Science 0.1 (de 19,1 % à 39,0 %), HLE Diamond (de 18,5 à 37,1) et AutomationBench-AA (de 64,4 à 78,7). Les recettes de déploiement officielles vLLM et SGLang couvrent les GPU H200, B200, B300 et GB300.

Ling-3.3-flash est un modèle de langage multimodal natif à poids ouverts de type mélange d'experts (Mixture-of-Experts, MoE) publié par inclusionAI (Ant Group) le 24 décembre 2026 sous licence MIT, comptant 560 milliards de paramètres au total (environ 564 milliards selon la documentation SGLang) dont 25 milliards actifs par token. Il prend en charge les entrées texte, image et vidéo sur une fenêtre de contexte de 1 048 576 tokens avec des poids au format FP8 par blocs.

**Aussi connu sous le nom de:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## Faits clés

- **Développeur et licence:** inclusionAI (Ant Group), licence MIT [3]
- **Date de sortie:** 24 décembre 2026 (17 jours après Ling-3.2-flash) [3]
- **Paramètres:** 560 milliards au total (~564 milliards selon SGLang), 25 milliards actifs par token [5]
- **Contexte et modalités:** 1 048 576 tokens ; entrées texte, image et vidéo [4]
- **Points clés des benchmarks (fiche modèle):** AAII v5.1.1 : 41 (+11 contre 3.2-flash) ; AutomationBench-AA : 78,7 (autodéclaré) [5]
- **Gain DSpark sur SGLang 4× GB300:** Accélération moyenne géométrique en streaming de 1,36× (1K c=1 : de 124,9 à 201,7 tok/s) (au 2026-12-25) [2]

## Informations de base

- **Identifiant du modèle:** inclusionAI/Ling-3.3-flash [3]
- **Architecture:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **Spécifications du tronc:** 72 couches, 512 experts (8 actifs), 1 expert partagé, dimension cachée 4 096 [4]
- **Encodeur de vision:** qwen3_moe_vit (27 couches, dimension cachée 1 152, sortie 4 608) [4]
- **Format des poids:** FP8 (e4m3, blocs 128×128), ~567 Go sur disque [2]
- **Licence:** MIT [3]
- **Prédécesseur:** inclusionAI/Ling-3.2-flash (7 décembre 2026) [6]
- **Activité Hugging Face:** 1 283 téléchargements, 293 mentions « J'aime » (au 26 déc. 2026) [3]

## Architecture et configuration des paramètres de Ling-3.3-flash

Publié sur Hugging Face le 24 décembre 2026 sous **licence MIT** (`en`, `zh`, `image-text-to-text`), `inclusionAI/Ling-3.3-flash` arrive 17 jours après `Ling-3.2-flash` (7 décembre 2026) à la même échelle nominale de paramètres.[3][6] Sa fiche de modèle indique **560 milliards de paramètres au total** et **25 milliards de paramètres actifs par token**, tandis que la documentation de déploiement de SGLang du 25 décembre mentionne environ **564 milliards de paramètres au total** et approximativement **567 Go** d'espace disque pour les poids.[2][5]

Le fichier officiel `config.json` définit `BailingMoeV3VLForConditionalGeneration` (`bailing_moe_v3_vl`), associant un tronc textuel `bailing_hybrid` (**72 couches**, 4 couches denses initiales, **dimension cachée de 4 096**, **512 experts routés** dont **8 actifs par token** plus 1 expert partagé, vocabulaire de **157 184** entrées et contexte de **1 048 576 tokens**) à un encodeur de vision `qwen3_moe_vit` (**27 couches**, dimension cachée de 1 152, dimension cachée de sortie de 4 608).[4] Les poids utilisent une quantification dynamique **FP8 par blocs** (`e4m3`, blocs `[128, 128]`), en laissant non quantifiés les couches visuelles, les plongements (embeddings), `lm_head` ainsi que certaines projections d'indexeur et de routeur.[4] Comme le processeur multimodal (`BailingMM2Processor`) est distribué sous forme de code personnalisé, les recettes vLLM et SGLang requièrent toutes deux l'option `--trust-remote-code`.[1][2]

## Gains autodéclarés sur les benchmarks par rapport à Ling-3.2-flash

Toutes les comparaisons de précision et de raisonnement publiées au 26 décembre 2026 proviennent de la fiche officielle du modèle `Ling-3.3-flash` (`README.md`) d'inclusionAI plutôt que de classements tiers vérifiés.[5]

| Benchmark (autodéclaration de la fiche modèle) | Ling-3.2-flash | Ling-3.3-flash | Évolution |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 pts |
| Terminal-Bench-Science 0.1 | 19,1 % | **39,0 %** | +19,9 pp |
| HLE Diamond | 18,5 | **37,1** | +18,6 pts |
| AutomationBench-AA | 64,4 | **78,7** | +14,3 pts |
| GDP.pdf (toutes exigences satisfaites) | 24,8 % | **38,0 %** | +13,2 pp |
| Taux d'hallucination AA-Omniscience (plus bas est meilleur) | 34,7 % | **20,8 %** | -40 % rel. |
| Précision AA-Omniscience | 31,8 % | **34,0 %** | +2,2 pp |

Le fichier README signale des ajustements personnalisés du banc d'essai sur certaines évaluations secondaires figurant dans la fiche du modèle (par exemple, l'affinement des grilles d'évaluation ou des environnements sur des sous-ensembles de `SkillsBench` et `Toolathlon`, ainsi que l'exécution de `ProgramBench`, `SWE-Marathon v1.2` et `FrontierSWE v2` avec Claude Code).[5]

## Recettes de déploiement vLLM et SGLang et décodage DSpark

Les deux principaux moteurs d'inférence open source ont publié des recettes de déploiement dédiées immédiatement après le lancement.[1][2]

- **vLLM Recipes** : cible **8× GPU H200** avec parallélisme de tenseurs et d'experts (Tensor + Expert Parallelism) sur la version nightly de `vllm`, prenant en charge l'attention clairsemée compressée, les poids FP8 par blocs, les entrées image/vidéo, la mise en cache des préfixes (prefix caching), le préremplissage fragmenté (chunked prefill) et le décodage spéculatif DSpark optionnel.[1]
- **SGLang Cookbook (mis à jour le 25 décembre 2026)** : fournit l'image Docker `lmsysorg/sglang:ling-3.3-flash` couvrant les GPU NVIDIA **GB300, B300, B200 et H200**, les analyseurs automatiques de raisonnement et d'appels d'outils `ling3`, HiCache, la désagrégation préremplissage/décodage (prefill/decode disaggregation) et le décodage spéculatif **DSpark** optionnel utilisant le point de contrôle brouillon distinct `inclusionAI/Ling-3.3-flash-dspark`.[2]

## Mesures de débit SGLang sur 4× GB300 (TP4) et résultats GSM8K

La documentation de SGLang du 25 décembre présente des mesures sur un nœud unique équipé de **4× GPU NVIDIA GB300** avec un parallélisme de tenseurs de 4 (TP4), comparant le décodage standard à **DSpark** (512 tokens générés, zéro token d'entrée en cache).[2]

| Tokens en entrée | Clients simultanés | Cible (tok/s en sortie) | DSpark (tok/s en sortie) | Accélération |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124,9 | **201,7** | 1,61× |
| 1K | 8 | 729,1 | **925,5** | 1,27× |
| 1K | 16 | 1 163,4 | **1 438,0** | 1,24× |
| 1K | 32 | 1 776,0 | **2 105,6** | 1,19× |
| 8K | 1 | 122,1 | **204,4** | 1,67× |
| 8K | 4 | 365,4 | **495,7** | 1,36× |
| 32K | 1 | 103,0 | **151,6** | 1,47× |
| 32K | 4 | 236,6 | **279,5** | 1,18× |

Sur l'ensemble de ces huit charges de travail, DSpark a enregistré une **accélération moyenne géométrique de 1,36×**.[2] Sur GSM8K (décodage glouton, mode de réflexion désactivé, 32 requêtes simultanées, limite de 768 tokens), le décodage standard a obtenu **1 275/1 319 (96,66 %)** et DSpark a obtenu **1 273/1 319 (96,51 %)**.[2]

## État de vérification et éléments non confirmés

Au 26 décembre 2026, **aucune vérification indépendante sur des classements tiers** (tels que la plateforme Artificial Analysis elle-même) n'a été confirmée pour les scores de `Ling-3.3-flash` annoncés sur v5.1.1, `AutomationBench-AA`, `GDP.pdf`, `AA-Omniscience` et `HLE Diamond`, et l'ensemble des benchmarks de la fiche du modèle demeurent des autodéclarations du développeur.[5] Aucun article évalué par les pairs ni aucune URL de rapport technique autonome n'accompagnait la publication.[3][5]

Les utilisateurs qui activent le décodage spéculatif DSpark doivent vérifier l'accès au dépôt brouillon distinct `inclusionAI/Ling-3.3-flash-dspark`, et SGLang précise explicitement que les paramètres personnalisés du Playground en dehors de ses deux recettes GB300 mono-nœud vérifiées ne sont pas validés.[2] À noter également que le README de `Ling-3.3-flash` indique un total de 560 milliards de paramètres, tandis que le guide SGLang arrondit ce nombre à environ 564 milliards.[2][5]

## Questions fréquentes

### Quels sont le nombre de paramètres et la licence de Ling-3.3-flash ?

Sa fiche de modèle indique 560 milliards de paramètres au total (la documentation SGLang mentionne ~564 milliards) dont 25 milliards actifs par token, publié le 24 décembre 2026 sous la licence permissive MIT avec des poids au format FP8 par blocs (~567 Go sur disque). [2][3][5]

### Dans quelle mesure Ling-3.3-flash s'est-il amélioré par rapport à Ling-3.2-flash ?

Selon la fiche de modèle autodéclarée par le développeur, Ling-3.3-flash est passé de 30 à 41 sur Artificial Analysis Intelligence Index v5.1.1, de 19,1 % à 39,0 % sur Terminal-Bench-Science 0.1, de 18,5 à 37,1 sur HLE Diamond, de 64,4 à 78,7 sur AutomationBench-AA et de 24,8 % à 38,0 % sur GDP.pdf, tout en réduisant les hallucinations sur AA-Omniscience de 34,7 % à 20,8 %. Une vérification indépendante n'a pas été confirmée. [5]

### Quels GPU sont pris en charge dans les recettes officielles de vLLM et SGLang ?

La recette nightly de vLLM utilise par défaut 8× H200 avec parallélisme de tenseurs et d'experts (Tensor + Expert Parallelism), tandis que le guide SGLang du 25 décembre couvre les GPU NVIDIA GB300, B300, B200 et H200 (avec des benchmarks vérifiés sur un nœud unique équipé de 4× GB300 en TP4). [1][2]

### Qu'est-ce que DSpark dans Ling-3.3-flash ?

DSpark est une configuration optionnelle de décodage spéculatif utilisant le point de contrôle brouillon distinct inclusionAI/Ling-3.3-flash-dspark. Sur 4× GPU GB300, SGLang a mesuré une accélération moyenne géométrique en streaming de 1,36× sur huit charges de travail, avec une précision quasi identique sur GSM8K (96,51 % contre 96,66 %). [2]

### Ling-3.3-flash peut-il traiter des images et de longues entrées vidéo ?

Oui. Il s'agit d'un modèle multimodal natif combinant un encodeur de vision à 27 couches et une fenêtre de contexte de 1 048 576 tokens, prenant en charge les entrées texte, image et vidéo (nécessitant --trust-remote-code pour BailingMM2Processor). [2][4][5]

## Phrases citables

- inclusionAI (Ant Group) a publié Ling-3.3-flash le 24 décembre 2026 sous licence MIT pour les entrées texte, image et vidéo avec une fenêtre de contexte de 1 048 576 tokens. [3][4][5]
- Le fichier config.json définit un tronc MoE bailing_hybrid à 72 couches (512 experts, 8 actifs par token, dimension cachée de 4 096) avec quantification FP8 par blocs (e4m3, 128×128) et un encodeur de vision qwen3_moe_vit à 27 couches. [4]
- La fiche du modèle autodéclare des gains par rapport à Ling-3.2-flash sur Artificial Analysis Intelligence Index v5.1.1 (de 30 à 41), Terminal-Bench-Science 0.1 (de 19,1 % à 39,0 %), HLE Diamond (de 18,5 à 37,1), AutomationBench-AA (de 64,4 à 78,7) et le taux d'hallucination AA-Omniscience (de 34,7 % à 20,8 %). [5]
- Sur 4× GPU NVIDIA GB300 en TP4, SGLang rapporte que le décodage spéculatif DSpark a atteint une accélération moyenne géométrique en streaming de 1,36× sur huit charges de travail (passant de 124,9 à 201,7 tokens/s en sortie pour une entrée de 1K et une concurrence de 1). [2]
- vLLM Recipes fournit une configuration de déploiement nightly pour 8× GPU H200 utilisant le parallélisme de tenseurs et d'experts, le format FP8, l'attention clairsemée compressée et le décodage DSpark optionnel. [1]

## Chronologie

- 2026-12-07: inclusionAI publie Ling-3.2-flash sur Hugging Face. [6]
- 2026-12-24: inclusionAI publie Ling-3.3-flash sur Hugging Face sous licence MIT avec une architecture MoE de 560B/25B paramètres et un contexte d'un million de tokens. [3][4][5]
- 2026-12-25: SGLang met à jour son guide Ling-3.3-flash avec des mesures de débit sur 4× GB300 TP4 et des benchmarks GSM8K ainsi que la prise en charge de DSpark. [2]

## Sources

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (consulté 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. publié 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (consulté 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). publié 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (consulté 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). publié 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (consulté 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). publié 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (consulté 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). publié 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (consulté 2026-12-26; tier 3: official site)

## Citer cette page

Mimirwiki. "Ling-3.3-flash." Version 2673bd69, 2026-12-26. https://mimirwiki.com/fr/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/fr/wiki/ling-3-3-flash](https://mimirwiki.com/fr/wiki/ling-3-3-flash)
