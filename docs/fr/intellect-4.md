---
title: "INTELLECT-4"
subtitle: "Modèle de langage récursif sous licence MIT à 284 milliards de paramètres (13 milliards actifs) publié par Prime Intellect"
canonical_url: https://mimirwiki.com/fr/wiki/intellect-4
language: fr
page_class: entity
revision_sha256: 20c963cd99e68951c66faca03500c82d44e6e3656178b3d35100052abacd49e6
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/intellect-4.md
  txt: https://mimirwiki.com/fr/wiki/intellect-4.txt
  json: https://mimirwiki.com/fr/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/fr/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/fr/wiki/intellect-4](https://mimirwiki.com/fr/wiki/intellect-4)

# INTELLECT-4

> INTELLECT-4 est un modèle MoE exclusivement textuel de 284 milliards de paramètres (13 milliards actifs) sous licence MIT, publié le 18 décembre 2026 par Prime Intellect pour des tâches agentiques de longue durée, avec une fenêtre contextuelle d'un million de jetons, des poids MXFP8 et trois niveaux d'effort de raisonnement (low, high, max). Dans le tableau comparatif de 14 bancs d'essai publié par Prime Intellect utilisant différents environnements d'exécution selon les modèles, INTELLECT-4 obtient une moyenne globale de 54,3 % et arrive en tête sur 7 lignes (dont une égalité), mais affiche une moyenne de 43,2 % en programmation, derrière Inkling 2 Small (45,8 %) et GLM-5.3 Flash (45,0 %).

INTELLECT-4 (également écrit PrimeIntellect/INTELLECT-4) est un modèle de langage récursif (RLM, recursive language model) à mélange d'experts (MoE, Mixture-of-Experts) comptant 284 milliards de paramètres au total, dont 13 milliards de paramètres actifs par jeton, et doté d'une fenêtre contextuelle d'un million de jetons, publié par Prime Intellect le 18 décembre 2026 sous licence MIT. Post-entraîné à partir de DeepSeek-V4-Flash-Base sur l'infrastructure Model Factory de Prime Intellect, INTELLECT-4 est exclusivement textuel, distribué principalement en précision MXFP8, et conçu conjointement avec l'environnement d'exécution (harness) Prime Agent pour écrire et exécuter du code Python dans un noyau persistant, appeler des outils depuis le code, compacter son propre contexte et déléguer des sous-tâches à des sous-agents. Son rapport technique associé (arXiv:2612.35428) a été soumis le 21 décembre 2026 et révisé en version v2 le 22 décembre 2026.

**Aussi connu sous le nom de:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## Faits clés

- **Dates de sortie / rapport:** Modèle publié le 2026-12-18 ; arXiv:2612.35428 v1 le 2026-12-21, v2 le 2026-12-22 [3]
- **Architecture / Échelle:** MoE de 284 Md au total, 13 Md actifs ; contexte de 1 M de jetons ; texte uniquement ; MXFP8 [2]
- **Modèle de base / Licence:** DeepSeek-V4-Flash-Base ; licence MIT [2]
- **Entraînement par RL:** 1 130 étapes sur 9,5 jours avec 456 GPU B200 (> 5 M de trajectoires) [1]
- **Moyenne globale / Programmation:** 54,3 % au global (en tête sur 7/14 lignes, 1 égalité) ; 43,2 % en programmation (auto-déclaré, environnements mixtes) (au 2026-12-18) [1]

## Informations de base

- **Développeur:** Prime Intellect [1]
- **Date de sortie du modèle:** 2026-12-18 [1]
- **Rapport technique:** arXiv:2612.35428 (v1 2026-12-21, v2 2026-12-22 ; 53 pages) [3]
- **Architecture:** Mélange d'experts (Mixture-of-Experts, DeepSeek-V4-Flash) [2]
- **Paramètres:** 284 Md au total / 13 Md actifs par jeton [2]
- **Modèle de base:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **Fenêtre contextuelle / Modalité:** 1 M de jetons / Texte uniquement [2]
- **Précision / Poids:** MXFP8 (dépôt BF16 distinct également lié) [2]
- **Efforts de raisonnement:** low, high, max (par défaut : max) [2]
- **Licence:** MIT [2]
- **Déploiement (vLLM):** Attendu dans vLLM 0.37.0 (version nightly requise auparavant) (au 2026-12-25) [2]

## Présentation, dates et spécifications techniques d'INTELLECT-4

Prime Intellect a publié INTELLECT-4 le 18 décembre 2026 sur son blog et sur Hugging Face (`PrimeIntellect/INTELLECT-4`), avant de mettre en ligne son rapport technique de 53 pages intitulé `INTELLECT-4: Technical Report` (`arXiv:2612.35428`), dont la version 1 a été soumise le 21 décembre 2026 et la version 2 révisée le 22 décembre 2026.[1][2][3] Le modèle est post-entraîné à partir de `deepseek-ai/DeepSeek-V4-Flash-Base`, un point de contrôle (checkpoint) de base publié pour la première fois sur Hugging Face le 22 avril 2026, et se distingue des autres versions de la famille DeepSeek telles que DeepSeek-V4-Flash-0731 (le modèle de comparaison partageant le même point de contrôle de base).[2][8]

Selon la fiche officielle du modèle (model card), INTELLECT-4 repose sur une architecture à mélange d'experts comptant 284 milliards de paramètres au total et 13 milliards de paramètres actifs par jeton, prend en charge une fenêtre contextuelle d'un million de jetons, accepte uniquement des entrées textuelles et est distribué sous licence MIT.[2] Les poids sont publiés en précision MXFP8, avec un dépôt BF16 distinct (`PrimeIntellect/INTELLECT-4-BF16`) lié depuis la fiche du modèle, et le modèle prend en charge trois modes d'effort de raisonnement : `low`, `high` et `max` (`max` par défaut).[2] INTELLECT-4 omet le modèle de conversation Jinja et requiert à la place la bibliothèque personnalisée `renderers` de Prime Intellect pour construire les invites (prompts) et analyser les appels d'outils ainsi que les traces de raisonnement.[2]

## Protocole d'entraînement et conception du modèle de langage récursif

INTELLECT-4 a été entraîné nativement comme un modèle de langage récursif (RLM) conçu conjointement avec l'environnement d'exécution Prime Agent.[1][2] Plutôt que de s'appuyer uniquement sur des boucles d'échanges en texte brut, le modèle opère au sein d'un noyau Python REPL persistant dans lequel il traite le contexte sous forme de variables, appelle des outils par programmation depuis le code, compacte son propre contexte pour poursuivre au-delà de la fenêtre contextuelle nominale et génère des sous-agents pour les sous-tâches.[1][2][6]

Prime Intellect indique avoir exécuté l'intégralité du pipeline de post-entraînement sur sa plateforme Model Factory, combinant la génération de données, l'ajustement fin supervisé (SFT, supervised fine-tuning), l'apprentissage par renforcement (RL, reinforcement learning) asynchrone et l'évaluation.[1] Data Factory a produit 5,2 millions de séquences SFT et environ 21 400 tâches de RL couvrant le génie logiciel, le travail en terminal, le travail intellectuel en entreprise et les sciences.[1] Le RL asynchrone s'est déroulé sur 1 130 étapes pendant 9,5 jours sur 456 GPU NVIDIA B200, générant plus de 5 millions de trajectoires d'exécution (rollouts), avec plus de 20 000 trajectoires simultanées et plus de 60 000 microVM isolées Prime Sandboxes actives au pic d'utilisation, chaque trajectoire individuelle pouvant durer jusqu'à 48 heures.[1][3] Les trois niveaux d'effort de raisonnement ont été entraînés au cours d'une seule exécution de RL ; sur DeepSWE pendant le RL, le niveau d'effort `max` est passé de 38,0 % à 56,6 % (moyenne des cinq derniers points de contrôle), tandis que l'effort `low` a terminé au-dessus du score `max` initial tout en utilisant 33 % de jetons en moins.[1]

## Résultats aux bancs d'essai et réserves méthodologiques

Tous les résultats aux bancs d'essai ci-dessous correspondent aux chiffres publiés par Prime Intellect dans son billet de blog du 18 décembre 2026, sa fiche de modèle et son rapport technique sur 14 suites d'évaluation agentiques.[1][2][3] La comparaison n'a pas maintenu des environnements d'exécution constants d'un modèle à l'autre : Prime Intellect a évalué INTELLECT-4 dans Prime Agent, GLM-5.3 Flash dans Claude Code, DeepSeek-V4-Flash-0731 dans DeepSeek Harness, ainsi qu'Inkling 2 et Beam 1.0 dans Pi, en retenant pour chaque cellule le score le plus élevé entre un résultat déjà publié et la propre évaluation de Prime Intellect.[1][2]

| Banc d'essai | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (texte uniquement) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

Au global, Prime Intellect rapporte une moyenne non pondérée de 54,3 % pour INTELLECT-4, devant Inkling 2 Small (54,0 %), GLM-5.3 Flash (49,3 %), DeepSeek-V4-Flash-0731 (48,0 %), Beam 1.0 (45,3 %) et Inkling 2 Mini (40,9 %), INTELLECT-4 arrivant en tête sur 7 des 14 lignes (six victoires franches et une égalité avec Inkling 2 Small sur PI-OfficeQA v2 à 76,3) et surpassant DeepSeek-V4-Flash-0731, issu de la même base, sur 13 des 14 suites.[1][2][3] Dans la même répartition par catégorie, cependant, INTELLECT-4 affiche une moyenne en programmation de 43,2 %, derrière Inkling 2 Small (45,8 %) et GLM-5.3 Flash (45,0 %), tout en menant sur le travail intellectuel (knowledge work) à 62,0 % contre 59,8 % pour Inkling 2 Small.[1] La fiche du modèle précise que PI-AutomationBench et PI-OfficeQA v2 sont des variantes auditées par Prime Intellect comportant des spécifications de tâches corrigées, et que sur GDP.pdf le modèle exclusivement textuel lit du texte extrait par LiteParse.[2] Une analyse indépendante publiée par P.K. Sharma le 19 décembre 2026 a calculé que l'écart global non arrondi par rapport à Inkling 2 Small est de 0,35 point (ce qui signifie qu'une variation de 4,9 points sur une seule ligne pourrait inverser la première place) et a signalé que ni Artificial Analysis ni Vals Index ne référençaient INTELLECT-4 à cette date.[7]

## Pile logicielle open source et prérequis de déploiement avec vLLM

Aux côtés des poids du modèle, Prime Intellect répertorie cinq dépôts open source associés à INTELLECT-4 : `prime-rl`, `verifiers`, `prime-agent`, `nano-rlm` et `renderers`.[2] Le dépôt `prime-rl` (licence Apache 2.0) fournit une infrastructure asynchrone de RL et de SFT prenant en charge FSDP2, vLLM, le parallélisme d'experts et de contexte, l'entraînement en FP8/MXFP8/NVFP4, ainsi qu'une recette `intellect-4`.[4] La bibliothèque `verifiers` gère les environnements et les évaluations de RL reliés à l'Environments Hub de Prime Intellect et à `prime-rl`.[5] `prime-agent` (licence MIT) implémente l'environnement d'exécution Python REPL persistant avec des sous-agents via `rlm.spawn(...)`, la continuité assurée par un démon, les mises à jour continues de l'état de l'environnement `/refine`, ainsi que les modes `/goal` et `/autonomous` ; sa documentation avertit que ses processus de travail (workers) et de noyau ne constituent pas un bac à sable (sandbox) de sécurité, car les commandes Python et shell générées par le modèle s'exécutent avec les permissions de l'utilisateur.[6]

Pour l'auto-hébergement, la fiche du modèle spécifie un déploiement via vLLM avec les options `--tokenizer-mode intellect4`, `--reasoning-parser intellect4`, `--tool-call-parser intellect4` et `--enable-auto-tool-choice`, accompagné d'un exemple utilisant `--tensor-parallel-size 4` et `--kv-cache-dtype fp8`.[2] La prise en charge se trouve sur la branche `main` de vLLM et est attendue dans la version `0.37.0` de vLLM ; d'ici la sortie de cette version, les utilisateurs doivent installer une version nightly de vLLM.[2] Prime Intellect recommande comme paramètres d'échantillonnage une température de `1.0` et un top-p de `0.95`.[2] INTELLECT-4 est également accessible via Prime Inference et OpenRouter selon le billet de blog d'annonce.[1]

## Détails non confirmés et périmètre

Au 25 décembre 2026, les reproductions indépendantes par des tiers des scores d'INTELLECT-4 sur les 14 bancs d'essai, les résultats d'évaluation en langue coréenne, ainsi que les budgets complets de calcul SFT ou les coûts financiers d'entraînement en dollars n'ont pas été confirmés dans les sources citées.[1][2][3][7] La fiche officielle du modèle note que l'ensemble définitif des langues prises en charge au-delà de l'anglais reste à finaliser, et Prime Intellect n'a pas publié les 5,2 millions de séquences SFT ni les quelque 21 400 tâches de RL générées par Data Factory.[1][2] La question de savoir si tous les modèles concurrents obtiendraient des scores différents au sein de Prime Agent, ou quelles seraient les performances d'INTELLECT-4 face à ses concurrents dans un environnement d'exécution unique et standardisé sur l'ensemble des 14 suites, n'est pas établie dans le tableau de publication public.[1][2][3]

## Questions fréquentes

### Qu'est-ce qu'INTELLECT-4 et quand a-t-il été publié ?

INTELLECT-4 est un modèle de langage récursif sous licence MIT comptant 284 milliards de paramètres (dont 13 milliards actifs), publié par Prime Intellect le 18 décembre 2026. Son rapport technique associé (arXiv:2612.35428) a été soumis le 21 décembre 2026 et révisé en version v2 le 22 décembre 2026. [1][2][3]

### Quels sont le nombre de paramètres, la fenêtre contextuelle et le modèle de base d'INTELLECT-4 ?

INTELLECT-4 possède 284 milliards de paramètres au total dont 13 milliards actifs par jeton dans une architecture à mélange d'experts (Mixture-of-Experts), une fenêtre contextuelle d'un million de jetons, une entrée exclusivement textuelle, des poids en MXFP8 (ainsi qu'un dépôt BF16 lié) et trois modes d'effort de raisonnement (low, high et max). Il est post-entraîné à partir de deepseek-ai/DeepSeek-V4-Flash-Base. [2][8]

### INTELLECT-4 est-il meilleur qu'Inkling 2 Small et GLM-5.3 Flash ?

Dans le tableau de 14 bancs d'essai publié par Prime Intellect (utilisant différents environnements d'exécution pour chaque modèle), INTELLECT-4 se classe premier au global avec 54,3 % contre Inkling 2 Small (54,0 %) et GLM-5.3 Flash (49,3 %), arrivant en tête sur 7 des 14 lignes dont une égalité. Toutefois, sur les bancs d'essai de programmation, INTELLECT-4 obtient une moyenne de 43,2 %, derrière Inkling 2 Small (45,8 %) et GLM-5.3 Flash (45,0 %), et aucune reproduction indépendante des bancs d'essai n'a été confirmée. [1][2][7]

### Comment exécuter INTELLECT-4 localement avec vLLM ?

L'auto-hébergement d'INTELLECT-4 nécessite vLLM avec les options intellect4 pour le mode de tokenisation, l'analyseur de raisonnement et l'analyseur d'appels d'outils ; sa prise en charge est attendue dans vLLM 0.37.0 (ce qui requiert une version nightly de vLLM auparavant). La fiche du modèle utilise un parallélisme de tenseurs à 4 voies, un cache KV en FP8 et des paramètres d'échantillonnage recommandés d'une température de 1,0 et d'un top-p de 0,95. [2]

### Quels outils open source Prime Intellect a-t-il publiés avec INTELLECT-4 ?

Prime Intellect associe les poids du modèle sous licence MIT à prime-rl (cadriciel asynchrone de RL/SFT sous licence Apache 2.0), verifiers (bibliothèque d'environnements de RL), prime-agent (environnement d'exécution RLM sous licence MIT), nano-rlm et renderers. Le jeu de données d'entraînement lui-même n'est pas répertorié comme publié. [1][2][4][5][6]

### Comment INTELLECT-4 a-t-il été entraîné ?

INTELLECT-4 a fait l'objet d'un ajustement fin supervisé sur 5,2 millions de séquences issues de Data Factory, suivi d'un apprentissage par renforcement asynchrone sur 1 130 étapes pendant 9,5 jours sur 456 GPU B200. L'exécution de RL a traité environ 21 400 tâches et généré plus de 5 millions de trajectoires à travers jusqu'à plus de 60 000 microVM isolées. [1][3]

## Phrases citables

- Prime Intellect a publié INTELLECT-4 le 18 décembre 2026 sous licence MIT et a soumis le rapport technique arXiv:2612.35428 le 21 décembre 2026 (version v2 révisée le 22 décembre 2026). [1][2][3]
- INTELLECT-4 est un modèle à mélange d'experts exclusivement textuel doté de 284 milliards de paramètres au total et 13 milliards actifs, d'une fenêtre contextuelle d'un million de jetons, de poids MXFP8 et de réglages d'effort de raisonnement low, high et max, post-entraîné à partir de DeepSeek-V4-Flash-Base. [2][8]
- L'apprentissage par renforcement asynchrone d'INTELLECT-4 s'est déroulé sur 1 130 étapes pendant 9,5 jours sur 456 GPU NVIDIA B200 avec plus de 5 millions de trajectoires d'exécution. [1][3]
- Dans la comparaison auto-publiée par Prime Intellect sur 14 bancs d'essai utilisant différents environnements d'exécution selon les modèles, INTELLECT-4 obtient une moyenne globale de 54,3 % (en tête sur 7 des 14 lignes dont une égalité à 76,3 sur PI-OfficeQA v2) et de 62,0 % sur le travail intellectuel. [1][2][3]
- Dans la même répartition des bancs d'essai de Prime Intellect, INTELLECT-4 obtient une moyenne de 43,2 % sur les bancs d'essai de programmation, derrière Inkling 2 Small (45,8 %) et GLM-5.3 Flash (45,0 %). [1]
- L'auto-hébergement d'INTELLECT-4 avec vLLM requiert le mode de tokenisation, l'analyseur de raisonnement et l'analyseur d'appels d'outils intellect4 ; la prise en charge est attendue dans vLLM 0.37.0, une version nightly étant nécessaire avant cette sortie. [2]

## Chronologie

- 2026-04-22: Le point de contrôle DeepSeek-V4-Flash-Base est publié sur Hugging Face par deepseek-ai. [8]
- 2026-12-18: Prime Intellect publie les poids du modèle INTELLECT-4 (licence MIT) conjointement avec son billet de blog d'annonce. [1][2]
- 2026-12-21: Prime Intellect soumet INTELLECT-4: Technical Report (arXiv:2612.35428 v1). [3]
- 2026-12-22: INTELLECT-4: Technical Report est révisé en version 2 (arXiv:2612.35428v2). [3]

## Sources

1. INTELLECT-4. Prime Intellect. publié 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (consulté 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). publié 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (consulté 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. publié 2026-12-21. https://arxiv.org/abs/2612.35428 (consulté 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (consulté 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (consulté 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (consulté 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. publié 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (consulté 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). publié 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (consulté 2026-12-25; tier 3: official site)

## Citer cette page

Mimirwiki. "INTELLECT-4." Version 20c963cd, 2026-12-25. https://mimirwiki.com/fr/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/fr/wiki/intellect-4](https://mimirwiki.com/fr/wiki/intellect-4)
