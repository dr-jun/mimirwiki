---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "Modèle de recherche multi-agent MoE à poids ouverts de 321 milliards de paramètres, post-entraîné à partir de GLM-5.3-Flash"
canonical_url: https://mimirwiki.com/fr/wiki/hydra-1-flash
language: fr
page_class: entity
revision_sha256: c0d28f3b9c3a410995dbcba253c447571d8b2d78bfff5ac0404b5b111e87061f
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/fr/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/fr/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/fr/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/fr/wiki/hydra-1-flash](https://mimirwiki.com/fr/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> Hydra 1 Flash (Perplexity Hydra 1 Flash) est un modèle de recherche MoE à poids ouverts de 321 milliards de paramètres publié par Perplexity le 16 décembre 2026 (licence MIT), post-entraîné depuis zai-org/GLM-5.3-Flash par RL multi-agent asynchrone. Le 21 décembre 2026, Perplexity a mis en ligne une prépublication (arXiv:2612.35149, non évaluée par les pairs). Lors des tests indépendants de Vals AI (au 25 décembre 2026), il obtient 55,77 % (13e/54, 0,09 $/test) sur Legal Research Bench v2 et 63,52 % (26e/60, 0,06 $/test) sur Finance Agent v2.1, avec un contexte de 1M jetons, 33k max en sortie, 0,15 $/0,50 $ par million de jetons (entrée/sortie) et une entrée texte uniquement. Ses poids FP8 sur Hugging Face totalisent 328,34 Go en 62 fragments safetensors. Les chiffres GB300 et résultats WANDR/DSQA-300/BrowseComp-300 de Perplexity sont distingués des tests tiers.

Hydra 1 Flash (perplexity-ai/hydra-1-flash) est un modèle d'IA de recherche web multi-agent à poids ouverts publié par Perplexity le 16 décembre 2026 sous licence MIT. Reposant sur le modèle de base à mélange d'experts (Mixture-of-Experts, MoE) de 321 milliards de paramètres zai-org/GLM-5.3-Flash, il est post-entraîné par apprentissage par renforcement (RL) asynchrone à grande échelle afin que des agents pairs puissent explorer le web en direct, exécuter du code dans des bacs à sable (sandboxes) et se coordonner par messagerie directe entre pairs. Perplexity a accompagné cette publication d'un environnement d'exécution open source (github.com/perplexityai/hydra) et d'une prépublication arXiv datée du 21 décembre 2026 (arXiv:2612.35149, avant évaluation par les pairs).

**Aussi connu sous le nom de:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## Faits clés

- **Développeur / Publication:** Perplexity (États-Unis) ; publié le 16 décembre 2026 [2]
- **Modèle de base / Architecture:** zai-org/GLM-5.3-Flash (MoE de 321B, 45 couches, 288 experts routés, 8 actifs/jeton) [7]
- **Licence / Prépublication:** Licence MIT (poids) ; prépublication arXiv:2612.35149 (2026-12-21, non évaluée par les pairs) [1]
- **Scores indépendants (Vals AI):** Legal Research Bench v2 : 55,77 % (13e/54) ; Finance Agent v2.1 : 63,52 % (26e/60) (au 2026-12-25) [2]
- **Contexte / Tarification / Poids:** Contexte de 1M, sortie max de 33k, 0,15 $/0,50 $ par million de jetons ; 328,34 Go en safetensors FP8 [2]

## Informations de base

- **Nom du modèle:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **Développeur:** Perplexity [2]
- **Date de sortie:** 16 décembre 2026 [2]
- **Modèle de base:** zai-org/GLM-5.3-Flash (MoE de 321B) [5]
- **Architecture (config.json):** Glm5NextForConditionalGeneration (45 couches, dimension cachée 4096, 288 experts routés / 1 partagé, 8 actifs) [7]
- **Format / Taille des poids:** FP8 safetensors (62 fragments, 328,34 Go / 305,79 Gio ; total du dépôt 328,37 Go) [7]
- **Licence:** Licence MIT (poids Hugging Face) [6]
- **Contexte / Sortie max:** Contexte de 1M (1 048 576 plongements pos.) / sortie de 33k (paramètre d'éval. à 32 768) [2]
- **Coût par jeton (Vals AI):** 0,15 $ en entrée / 0,50 $ en sortie par million de jetons [2]
- **Modalités d'entrée (Vals AI):** Texte uniquement (image, vidéo et fichier indiqués comme non pris en charge) [2]
- **Article de recherche:** arXiv:2612.35149 (prépublication, soumise le 2026-12-21) [1]

## Publication, licence et statut de prépublication

Perplexity a publié **Hydra 1 Flash** (`perplexity-ai/hydra-1-flash`) le **16 décembre 2026** en tant que modèle de recherche à poids ouverts distribué sous **licence MIT**, comme l'attestent la fiche du modèle sur Hugging Face et son fichier `LICENSE`.[2][5][6] L'infrastructure d'exécution d'agents (harness) ainsi que l'interface en ligne de commande (CLI) interactive qui l'accompagnent sont publiées sur `github.com/perplexityai/hydra`.[4][9] La publication spécialisée indépendante TMC Insight a couvert ce lancement le 17 décembre 2026, soulignant la volonté de Perplexity de réduire les coûts de recherche multi-agent grâce à un modèle à poids ouverts sous licence MIT.[3]

L'article technique associé, *Hydra: Scaling Multi-Agent Reinforcement Learning for Research* (`arXiv:2612.35149`, rédigé par Arnav Gudibande et neuf co-auteurs), a été soumis le **21 décembre 2026**.[1] S'agissant d'une **prépublication avant évaluation par les pairs**, ses affirmations méthodologiques internes et ses conclusions scientifiques sont attribuées aux auteurs de Perplexity et non à un consensus validé par les pairs.[1]

## Modèle de base, architecture et fichiers de poids sur Hugging Face

Les balises de métadonnées sur Hugging Face confirment qu'Hydra 1 Flash dérive de **`zai-org/GLM-5.3-Flash`** (`base_model:quantized:zai-org/GLM-5.3-Flash`, `glm5_next`, `fp8`, `safetensors`).[5][8] Son fichier `config.json` spécifie l'architecture `Glm5NextForConditionalGeneration` avec une quantification FP8 (`weight_block_size: [128, 128]`, activations dynamiques) et une architecture dorsale textuelle comportant **45 couches**, une dimension cachée de **4 096**, **288 experts routés** (**8 experts actifs par jeton** plus **1 expert partagé**), `max_position_embeddings: 1,048,576` et une taille de vocabulaire de `154 880`.[7]

Le dépôt Hugging Face (`74` fichiers au total) distribue **62 fragments `.safetensors` représentant un total de 328 337 455 904 octets (328,34 Go / 305,79 Gio)** sur disque ; la taille totale du dépôt sur l'ensemble des fichiers s'élève à **328 366 460 197 octets (328,37 Go / 305,82 Gio)**.[7] La mémoire vidéo (VRAM) requise à l'exécution dépend du moteur d'inférence, de la longueur du cache KV et de la taille des lots (batch size), et n'est pas mentionnée dans les métadonnées des fichiers sur Hugging Face.

## Échelle d'entraînement et affirmations déclarées par Perplexity

Selon le billet de blog de Perplexity et la prépublication `arXiv:2612.35149`, Hydra entraîne des équipes d'agents partageant les mêmes poids de politique au sein de bacs à sable d'exécution de code, où chaque agent effectue des recherches web, analyse les pages récupérées et se coordonne avec ses pairs via une messagerie directe et un espace de travail partagé.[1][4] Pour les tâches fondées sur des tableaux, Perplexity précise que les résolveurs (solvers) et les évaluateurs (graders) partagent le même tableau, et que les résolveurs peuvent soumettre un verdict explicite `unverified` (non vérifié) afin de décourager les réponses hasardeuses.[4]

L'ensemble des chiffres ci-dessous relatifs à la puissance de calcul d'entraînement et aux bancs d'essai internes proviennent **du blog et de la prépublication de Perplexity** :[1][4]

- **Calcul et jetons :** Perplexity indique avoir entraîné le modèle MoE de 321 milliards de paramètres lors de son cycle final de RL asynchrone sur **1 000 GPU NVIDIA GB300 pendant environ cinq jours**, en mobilisant plus de **200 milliards de jetons** à travers jusqu'à **12 000 bacs à sable web en direct simultanés**, **plus de 70 000 tâches** et **plus de 300 000 trajectoires (rollouts) à long horizon** ; l'ensemble des expérimentations menées sur un mois a consommé environ **43 000 milliards (43 trillions) de jetons**.[1][4]
- **Bancs d'essai internes :** La prépublication affirme qu'Hydra fait progresser la frontière de Pareto qualité-coût sur **`WANDR`**, **`DSQA-300`** et **`BrowseComp-300`** (en précisant que BrowseComp-300 et DSQA-300 étaient exclus du mélange d'entraînement).[1][4]
- **Affirmation de comparaison des coûts :** Le blog de Perplexity (également cité par TMC Insight) soutient que sur `WANDR`, à niveau d'effort de raisonnement élevé, Hydra 1 Flash égale Claude Opus 5.5 pour moins d'un cinquième du coût total par tâche (en comptabilisant les jetons, la recherche et la récupération).[3][4]

## Évaluation indépendante par Vals AI et spécifications de l'API

Contrairement aux suites d'évaluation internes de Perplexity, **Vals AI** publie des évaluations indépendantes ainsi que des spécifications tarifaires standardisées pour Perplexity Hydra 1 Flash (fournisseur : Perplexity ; `temperature: 1`, `top_p: 1`, `max_output_tokens: 32,768`, `reasoning_effort: high`).[2]

| Métrique / Banc d'essai (Vals AI) | Score / Valeur | Classement | Coût par test | Latence |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55,77 % (±3,45) | **13e / 54** | 0,09 $ | 4 min 41 s |
| **Finance Agent v2.1** | 63,52 % (±2,05) | **26e / 60** | 0,06 $ | 94,47 s |
| **Précision globale affichée** | 59,64 % | N/A | N/A | 3 min 8 s moy. |
| **Contexte / Sortie max** | 1M / 33k jetons | N/A | 0,15 $ ent. / 0,50 $ sort. (par 1M) | N/A |
| **Modalités d'entrée** | Texte uniquement | N/A | Image, vidéo et fichier non pris en charge | N/A |

La prépublication de Perplexity et TMC Insight relèvent que son score sur Legal Research Bench v2 le place au **premier rang des modèles à poids ouverts** sur ce banc d'essai, sans entraînement juridique spécialisé.[1][3] Son classement général plus modeste sur Finance Agent v2.1 (26e sur 60) montre que les performances varient sensiblement selon les domaines.[2]

## Éléments non confirmés et limites

Au 25 décembre 2026, plusieurs aspects demeurent non confirmés dans les sources citées :

- **Évaluation par les pairs :** `arXiv:2612.35149` est une prépublication et n'a pas fait l'objet d'une évaluation formelle par les pairs dans une revue ou une conférence.[1]
- **Reproduction indépendante des suites internes :** `WANDR`, `DSQA-300`, `BrowseComp-300`, ainsi que les chiffres relatifs aux coûts d'entraînement sur GB300, n'ont pas été reproduits de manière indépendante par des évaluateurs tiers.[1][4]
- **Exigences exactes en VRAM locale :** Seule l'empreinte disque sur Hugging Face (`328,34 Go` répartis sur 62 fragments safetensors FP8) est directement renseignée ; la quantité exacte de VRAM GPU nécessaire pour des longueurs spécifiques de cache KV et une exécution multi-agent simultanée n'est pas confirmée.[7]
- **Entrées non textuelles :** Vals AI indique que l'envoi d'images, de vidéos et de fichiers n'est pas pris en charge sur le point de terminaison (endpoint) Perplexity évalué.[2]

## Questions fréquentes

### Quel modèle de base et quelle licence Perplexity Hydra 1 Flash utilise-t-il ?

Hydra 1 Flash est post-entraîné à partir de zai-org/GLM-5.3-Flash (un modèle MoE de 321 milliards de paramètres) et ses poids sont publiés sur Hugging Face sous licence MIT, conjointement avec un environnement d'exécution de recherche open source sur GitHub. [5][6][8][9]

### Quelles sont les performances d'Hydra 1 Flash sur les bancs d'essai indépendants ?

Lors des évaluations indépendantes de Vals AI, Hydra 1 Flash a obtenu 55,77 % ± 3,45 (13e sur 54, 0,09 $ par test) sur Legal Research Bench v2 et 63,52 % ± 2,05 (26e sur 60, 0,06 $ par test) sur Finance Agent v2.1. Perplexity et TMC Insight soulignent qu'il s'est classé premier parmi les modèles à poids ouverts sur Legal Research Bench v2, tandis que son classement général sur Finance Agent v2.1 était plus bas. [1][2][3]

### Quel espace disque occupent les poids d'Hydra 1 Flash ?

Le point de contrôle (checkpoint) FP8 sur Hugging Face comprend 62 fragments safetensors totalisant 328,34 Go (305,79 Gio) sur disque, soit 328,37 Go (305,82 Gio) sur l'ensemble des 74 fichiers du dépôt. Les besoins exacts en VRAM GPU à l'exécution dépendent de la configuration de déploiement et de la longueur de contexte, et ne sont pas précisés dans les métadonnées des fichiers. [7]

### Quelles sont la longueur de contexte, la tarification et les entrées prises en charge par Hydra 1 Flash ?

Vals AI indique une fenêtre de contexte de 1 million de jetons, une sortie maximale de 33k jetons (32 768 dans les paramètres d'évaluation), un tarif d'API de 0,15 $ par million de jetons en entrée et de 0,50 $ par million de jetons en sortie, ainsi qu'une entrée exclusivement textuelle (les entrées d'images, de vidéos et de fichiers sont marquées comme non prises en charge). [2]

### L'article de recherche sur Hydra 1 Flash a-t-il été évalué par les pairs ?

Non. Le document arXiv:2612.35149 (soumis le 21 décembre 2026) est une prépublication avant évaluation par les pairs ; les chiffres de coût d'entraînement sur GB300 ainsi que les résultats sur WANDR, DSQA-300 et BrowseComp-300 constituent des déclarations de Perplexity et non des évaluations reproduites de manière indépendante. [1][4]

## Phrases citables

- Perplexity a publié Hydra 1 Flash (perplexity-ai/hydra-1-flash) le 16 décembre 2026 sous licence MIT, post-entraîné à partir du modèle de base MoE de 321 milliards de paramètres zai-org/GLM-5.3-Flash. [2][5][6][8]
- arXiv:2612.35149 (soumis le 21 décembre 2026) est une prépublication avant évaluation par les pairs. [1]
- Les métadonnées Hugging Face recensent 62 fragments safetensors FP8 totalisant 328,34 Go (305,79 Gio) sur disque, avec 45 couches, 288 experts routés (8 actifs/jeton) et une valeur max_position_embeddings de 1 048 576. [7]
- Perplexity déclare avoir effectué l'entraînement sur 1 000 GPU NVIDIA GB300 pendant environ cinq jours (> 200 milliards de jetons RL ; ~43 000 milliards de jetons sur un mois d'expérimentations) et faire progresser la frontière de Pareto sur WANDR, DSQA-300 et BrowseComp-300. [1][4]
- Sur les bancs d'essai indépendants de Vals AI (au 25 décembre 2026), Hydra 1 Flash a obtenu 55,77 % ± 3,45 (13e/54, 0,09 $/test) sur Legal Research Bench v2 et 63,52 % ± 2,05 (26e/60, 0,06 $/test) sur Finance Agent v2.1, avec un contexte de 1M, une sortie maximale de 33k, un tarif de 0,15 $/0,50 $ par million de jetons et une entrée texte uniquement. [2]

## Chronologie

- 2026-12-16: Perplexity publie Hydra 1 Flash (licence MIT) sur Hugging Face ainsi que l'environnement d'exécution open source Hydra sur GitHub. [2][5][9]
- 2026-12-17: TMC Insight publie une analyse sectorielle indépendante portant sur les affirmations d'efficacité économique d'Hydra 1 Flash et son résultat sur Legal Research Bench v2. [3]
- 2026-12-21: Les chercheurs de Perplexity soumettent la prépublication arXiv:2612.35149 (« Hydra: Scaling Multi-Agent Reinforcement Learning for Research »). [1]

## Sources

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. publié 2026-12-21. https://arxiv.org/abs/2612.35149 (consulté 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. publié 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (consulté 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). publié 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (consulté 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. publié 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (consulté 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. publié 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (consulté 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (consulté 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (consulté 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (consulté 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (consulté 2026-12-25; tier 3: official site)

## Citer cette page

Mimirwiki. "Hydra 1 Flash (Perplexity)." Version c0d28f3b, 2026-12-25. https://mimirwiki.com/fr/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/fr/wiki/hydra-1-flash](https://mimirwiki.com/fr/wiki/hydra-1-flash)
