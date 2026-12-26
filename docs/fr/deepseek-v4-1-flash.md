---
title: "DeepSeek-V4.1-Flash"
subtitle: "Famille de modèles multimodaux à mélange d'experts (Mixture-of-Experts) à poids ouverts de DeepSeek, mise à jour vers DeepSeek-V4.1-Flash-1214 et en tête du volume à poids ouverts sur OpenRouter ainsi que du classement Fireworks DeepSWE v1."
canonical_url: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
language: fr
page_class: entity
revision_sha256: 56d8406873c93f3ad8d7b3a5467e94eba63c40574e8eca93ef35bea9482b8154
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
alternates:
  md: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash](https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Lancé le 10 septembre 2026 (552 milliards de paramètres de base plus 196 milliards de paramètres Engram, fenêtre de contexte de 1 million de jetons) et mis à jour vers la version 1017 en octobre, DeepSeek-V4.1-Flash est passé à DeepSeek-V4.1-Flash-1214 le 14 décembre 2026 sans changement tarifaire pour l'API deepseek-flash. Le rapport State of AI 2026 d'OpenRouter (3,13 billiards de jetons) montre que V4.1 Flash 1017 a traité 33 % des jetons d'implémentation logicielle du 1er octobre au 30 novembre 2026, tandis que Claude Opus 5.5 a représenté 3,5 % des jetons et 27 % des dépenses. Dans le classement DeepSWE v1.1 de Fireworks du 16 décembre, la version 1214 s'est classée première avec un score de 80,0 % (0,16 $ par tâche).

DeepSeek-V4.1-Flash est une famille de modèles multimodaux à mélange d'experts (Mixture-of-Experts, MoE) à poids ouverts publiée par DeepSeek sous licence MIT pour les entrées textuelles et visuelles, hébergée sous le nom d'API deepseek-flash.

**Aussi connu sous le nom de:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Faits clés

- **Développeur:** DeepSeek [1]
- **Dernier point de contrôle:** DeepSeek-V4.1-Flash-1214 (14 déc. 2026) (au 2026-12-26) [1]
- **Nom d'API et tarification:** deepseek-flash (inchangés lors de la mise à jour du 14 déc.) (au 2026-12-26) [2]
- **Architecture:** 552 Md de base + 196 Md Engram (748 Md au total) ; CED avec 8 Md actifs en entrée / 16 Md en sortie (OpenRouter) [7]
- **Part sur OpenRouter (1er oct. au 30 nov. 2026):** V4.1 Flash 1017 en tête sur 29 des 37 tâches ; 33 % des jetons d'implémentation logicielle (au 2026-12-26) [9]
- **Fireworks DeepSWE v1.1 (16 déc. 2026):** N° 1 DeepSeek V4.1 Flash (1214) : 80,0 % avg@3 à 0,16 $/tâche (au 2026-12-26) [10]

## Informations de base

- **Famille de modèles:** DeepSeek-V4.1-Flash [1]
- **Catégorie:** Modèle de langage multimodal MoE (CED) [12]
- **Licence:** MIT (poids ouverts sur Hugging Face) [5]
- **Nom du modèle d'API:** deepseek-flash (pointe vers 1214) [4]
- **Version actuelle:** DeepSeek-V4.1-Flash-1214 (14 déc. 2026) [2]
- **Version précédente:** DeepSeek-V4.1-Flash-1017 (17 oct. 2026) [2]
- **Rapport technique:** arXiv:2609.19969 (17 septembre 2026) [7]
- **Matériel d'entraînement:** Entraînement conjoint sur GPU NVIDIA et Ascend 950DT [2]

## Architecture et répartition des paramètres de DeepSeek-V4.1-Flash

DeepSeek a présenté DeepSeek-V4.1-Flash le 10 septembre 2026 en tant que modèle multimodal à mélange d'experts (Mixture-of-Experts, MoE) doté d'une prise en charge native de la vision, suivi de son rapport technique le 17 septembre 2026 (arXiv:2609.19969) et du point de contrôle 1017 le 17 octobre 2026.[1][7] Le rapport technique spécifie **552 milliards de paramètres de base** et **196 milliards de paramètres Engram** (soit un total combiné de 748 milliards), avec une fenêtre de contexte de 1 million de jetons et jusqu'à 384 000 jetons en sortie sur l'API hébergée.[4][7] Les fiches de modèles d'OpenRouter précisent en outre que cette famille est la première de DeepSeek construite sur une architecture encodeur-décodeur causal (Causal Encoder-Decoder, CED) qui active **8 milliards de paramètres en entrée et 16 milliards en sortie** à partir de l'architecture principale de 552 milliards, associée à une mise en cache KV compressée.[12][13]

Début décembre 2026, Axel Labs a également démontré l'exécution des poids 1017 (748 milliards de paramètres combinés en précision d'origine FP8 + MXFP4) sur un seul GPU RTX 4090 de 24 Go couplé à un processeur AMD EPYC 9534 et à 468,1 Gio de mémoire vive hôte résidente.[8]

## Mise à jour DeepSeek-V4.1-Flash-1214, bancs d'essai et utilisation informatique

Le 14 décembre 2026, DeepSeek a remplacé la version 1017 par `DeepSeek-V4.1-Flash-1214` sur le Web, l'application mobile et l'API, indiquant que le modèle avait été entraîné conjointement sur des GPU NVIDIA et Ascend 950DT et publié sous licence MIT sur Hugging Face.[1][2][5] Les utilisateurs de l'API continuent d'appeler `deepseek-flash` à une tarification inchangée, avec la prise en charge des modes avec réflexion (par défaut) et sans réflexion, de la vision et des appels d'outils.[2][4][6]

| Banc d'essai (communiqué par l'entreprise) | DeepSeek-V4.1-Flash-1214 | Conditions de test déclarées | Source |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61,1 | Scores d'agent de codage obtenus avec le harnais Claude Code | [2] |
| Terminal Bench Science 0.1 | 46,5 | Journal des modifications DeepSeek du 14 déc. | [2] |
| SWE-sweep | 13,1 | Scores d'agent de codage obtenus avec le harnais Claude Code | [2] |
| OSWorld V2.1 | 83,3 | Sous-ensemble officiel hors ligne (82 tâches, sans accès à Internet) | [2] |
| THU-ResearchMath | 65,7 | Ensemble privé de 65 problèmes de l'université Tsinghua | [2] |

DeepSeek a déclaré que la version `1214` réduit le temps d'exécution réel de bout en bout grâce à des appels d'outils parallèles à longueur de sortie comparable, tout en renforçant l'utilisation informatique à long horizon (computer use).[1][2] Le guide d'utilisation informatique de DeepSeek distingue explicitement le raisonnement visuel sur écran et la planification d'actions du modèle d'une part, et le cadre d'agent externe ainsi que l'exécuteur local qui détient les autorisations et effectue les actions réelles sur le bureau d'autre part.[1][3]

## Échelle d'utilisation en 2026 et part agentique sur OpenRouter

Le rapport *State of AI 2026* d'OpenRouter (couvrant **3,13 billiards de jetons**  -  3,13 quadrillions en échelle courte  -  et **209 milliards de requêtes** de décembre 2025 à novembre 2026) documente une nette transition vers les agents autonomes et les modèles à poids ouverts à faible coût.[9] Le volume hebdomadaire de la plateforme est passé de **5,4 billions de jetons** (semaine du 1er décembre 2025) à **250 billions de jetons** (dernière semaine complète de novembre 2026), tandis que les jetons payants ont été multipliés par **52**, les dépenses payantes par **8,4**, et que le prix moyen par million de jetons payants a chuté de **84 %**, passant de **0,88 $ à 0,14 $**.[9] Les clés d'API agentiques ont dépassé le volume de jetons humains au cours de la semaine du **2 février 2026** (le **6 février** marquant la première journée où les agents ont surpassé les humains), atteignant **79 % des jetons**, **54 % des dépenses** et **21 % des requêtes** en novembre (contre 19 % des jetons en décembre 2025).[9] Les lectures en cache pour les jetons d'entrée agentiques sont passées de **55 %** lors de la semaine du 1er décembre 2025 à **91 %** lors de la semaine du 9 novembre 2026 (contre 20 % à 27 % pour les clés humaines).[9]

Les modèles à poids ouverts sont passés de **31 %** des jetons OpenRouter (semaine du 1er décembre 2025) à **73 %** (semaine du 9 novembre) puis **78 %** (semaine du 23 novembre).[9] DeepSeek a atteint **65 %** de l'ensemble des jetons à poids ouverts en novembre, **V4.1 Flash 1017** traitant à lui seul près de la moitié des jetons à poids ouverts au cours de la semaine du 9 novembre.[9] Du **1er octobre au 30 novembre 2026**, `V4.1 Flash 1017` a dominé le volume de jetons dans **29 des 37 tâches**, bien qu'il ait été lancé en cours de période, tandis que `Claude Opus 5.5` arrivait en tête des dépenses dans 18 tâches.[9] Dans l'implémentation logicielle (la tâche la plus importante en termes de dépenses), `V4.1 Flash 1017` a traité **33 % des jetons**, alors que `Claude Opus 5.5` a représenté **3,5 % des jetons et 27 % des dépenses**.[9]

Dans un article consacré à cette même étude le 26 décembre 2026, le quotidien *Dong-A Ilbo* a souligné à quel point la consommation de jetons des boucles agentiques diffère des conversations humaines : en octobre 2026, les agents envoyaient en moyenne **112 messages par session** (contre 6 pour les humains), observaient un délai médian de **8,5 secondes** entre les requêtes (contre 47 secondes) et utilisaient **99 %** des jetons pour lire le contexte d'entrée plutôt que pour générer des réponses.[11]

## Résultats sur Fireworks DeepSWE v1.1 et réserves sur les vérificateurs de bancs d'essai

Dans le classement *DeepSWE v1.1* de Fireworks AI (mis à jour le 16 décembre 2026 ; **26 modèles**, tâches de débogage multicouches évaluées selon la métrique `avg@3`), `DeepSeek V4.1 Flash (1214)` s'est classé premier devant des modèles propriétaires plus coûteux.[10]

| Rang | Modèle | Score (avg@3) | Coût (USD / tâche) | Durée (s / tâche) |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80,0 %** | **0,16 $** | **695** |
| 2 | GPT-6.3 Astra | 77,8 % | 6,98 $ | 1 242 |
| 3 | Gemini 4 Carbon | 76,4 % | 7,90 $ | 3 970 |
| 4 | MiniMax M3.1 Flash | 73,2 % | 0,35 $ | 1 260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69,6 % | 0,17 $ | 505 |
| 14 | Claude Opus 5.5 | 68,4 % | 13,16 $ | 3 110 |

Des recherches indépendantes sur la notation des bancs d'essai appellent à la prudence lors de l'interprétation des écarts dans les classements. Dans un audit publié le 6 décembre 2026 portant sur environ **50 000 exécutions d'agents** (rollouts) issues de **17 modèles de pointe** sur **20 bancs d'essai**, Fidian a constaté que les vérificateurs officiels affichaient en moyenne une **précision de 79,2 %** et un **rappel de 68,5 %** (seuls **7 des 20** bancs d'essai dépassaient 80 % sur les deux mesures), réduisant artificiellement les scores sur `Terminal-Bench 4.1` (**73 % de rappel**) et `Harvey LAB` (**29 % de rappel**).[14] Fidian a également relevé que des vérificateurs défaillants peuvent faire remonter des modèles plus faibles jusqu'à **8 places** sur `DeepSWE 1.1` et permettre à l'optimisation Best-of-n d'afficher des gains apparents de taux de réussite supérieurs à **+30 points de pourcentage** alors que les performances réelles stagnent.[14]

## Poids ouverts et accès à l'API de DeepSeek-V4.1-Flash

Les développeurs peuvent soit héberger eux-mêmes les poids `deepseek-ai/DeepSeek-V4.1-Flash-1214` sous licence MIT depuis Hugging Face, soit appeler le point de terminaison hébergé `deepseek-flash` via les formats compatibles OpenAI (`https://api.deepseek.com`) ou Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] Un routage tiers est également proposé sur OpenRouter pour `deepseek/deepseek-v4.1-flash` ainsi que pour l'instantané figé `deepseek/deepseek-v4.1-flash-1017`.[12][13] La page de tarification de DeepSeek indique que `deepseek-flash` offre un contexte de 1 million de jetons, une sortie maximale de 384 000 jetons, une sortie JSON, les appels d'outils, l'API Responses et la prise en charge de la vision à des tarifs inchangés (à partir de 0,003 $ en heures creuses / 0,006 $ en heures pleines par million de jetons d'entrée trouvés en cache).[4]

## Limites d'évaluation de DeepSeek-V4.1-Flash et éléments non vérifiés

Le tableau de résultats publié par DeepSeek le 14 décembre 2026 reflète des chiffres communiqués par l'entreprise et liés à des harnais ou sous-ensembles spécifiques, notamment le sous-ensemble hors ligne de 82 tâches d'OSWorld V2.1 (sans accès à Internet) et un jeu privé de problèmes mathématiques de l'université Tsinghua.[2] DeepSeek a elle-même souligné que, bien que la version 1214 rivalise avec des modèles open source de plus grande taille, un écart subsiste par rapport aux principaux modèles propriétaires.[1] Même si le tableau `DeepSWE v1.1` de Fireworks du 16 décembre fournit un classement indépendant pour le débogage, l'audit des vérificateurs réalisé par Fidian le 6 décembre démontre que les erreurs de notation automatisée peuvent modifier les classements sur les bancs d'essai d'agents de pointe.[10][14]

Les chiffres d'utilisation d'OpenRouter représentent le trafic acheminé via OpenRouter et non l'ensemble du marché de l'IA.[9] Au 26 décembre 2026, les reproductions indépendantes par des tiers des autres bancs d'essai publiés par DeepSeek le 14 décembre, les taux de réussite réels de l'automatisation de bureau ainsi que les affirmations tierces non vérifiées comparant directement la version `1214` à `Claude Opus 5.6` demeurent non confirmés.[2][3]

## Questions fréquentes

### Qu'est-ce qui a changé dans la mise à jour DeepSeek-V4.1-Flash-1214 du 14 décembre 2026 ?

DeepSeek a remplacé le point de contrôle 1017 d'octobre par DeepSeek-V4.1-Flash-1214 sur le Web, l'application mobile et l'API, améliorant l'utilisation informatique à long horizon et les appels d'outils parallèles tout en conservant le nom d'API deepseek-flash et sa tarification inchangés. [1][2][4]

### Quelle a été l'ampleur de l'utilisation de DeepSeek V4.1 Flash 1017 sur OpenRouter fin 2026 ?

Elle a été très importante en volume de jetons. Le rapport State of AI 2026 d'OpenRouter montre que du 1er octobre au 30 novembre 2026, V4.1 Flash 1017 est arrivé en tête du volume de jetons dans 29 des 37 tâches et a traité 33 % des jetons d'implémentation logicielle, tandis que Claude Opus 5.5 a représenté 3,5 % des jetons et 27 % des dépenses. [9][11]

### À quel rang s'est classé DeepSeek-V4.1-Flash-1214 dans le classement DeepSWE v1.1 de Fireworks ?

Premier sur 26 modèles. Dans la mise à jour du 16 décembre 2026, la version 1214 a obtenu un score de 80,0 % (avg@3) pour un coût de 0,16 $ et une durée de 695 secondes par tâche, devant GPT-6.3 Astra (77,8 %, 6,98 $) et Gemini 4 Carbon (76,4 %, 7,90 $). [10]

### Les scores des bancs d'essai d'agents comme DeepSWE v1.1 sont-ils totalement exempts d'erreurs ?

Non. L'audit de Fidian du 6 décembre 2026, portant sur environ 50 000 exécutions à travers 20 bancs d'essai d'agents, a révélé une exactitude moyenne des vérificateurs de 79,2 % en précision et de 68,5 % en rappel, des vérificateurs défaillants pouvant faire varier le classement de modèles plus faibles jusqu'à 8 places sur DeepSWE 1.1. [14]

### Sous quelle licence les poids de DeepSeek-V4.1-Flash-1214 sont-ils publiés ?

La fiche officielle du modèle deepseek-ai/DeepSeek-V4.1-Flash-1214 sur Hugging Face indique la licence MIT. [5]

### DeepSeek-V4.1-Flash-1214 peut-il contrôler un ordinateur de bureau de manière autonome ?

Non. Le guide d'utilisation informatique de DeepSeek distingue l'analyse de l'écran et les décisions d'action prises par le modèle d'un cadre d'agent externe et d'un programme d'exécution local qui détient les autorisations et réalise les actions sur le bureau. [1][3]

## Phrases citables

- Le 14 décembre 2026, DeepSeek a remplacé DeepSeek-V4.1-Flash-1017 par DeepSeek-V4.1-Flash-1214 sur le Web, l'application mobile et l'API tout en conservant le nom d'API deepseek-flash et sa tarification inchangés. [1][2][4][6]
- Le rapport technique arXiv:2609.19969 indique 552 milliards de paramètres de base plus 196 milliards de paramètres Engram (748 milliards au total), et OpenRouter décrit une activation asymétrique CED de 8 milliards de paramètres en entrée et 16 milliards en sortie. [7][12][13]
- Le rapport State of AI 2026 d'OpenRouter (3,13 billiards de jetons, de déc. 2025 à nov. 2026) a établi que du 1er octobre au 30 novembre 2026, DeepSeek V4.1 Flash 1017 a dominé le volume de jetons dans 29 des 37 tâches et capté 33 % des jetons d'implémentation logicielle, contre 3,5 % des jetons et 27 % des dépenses pour Claude Opus 5.5. [9][11]
- Dans le classement DeepSWE v1.1 de Fireworks AI (mis à jour le 16 décembre 2026 ; 26 modèles, avg@3), DeepSeek V4.1 Flash (1214) s'est classé n° 1 avec 80,0 % (0,16 $ par tâche, 695 secondes), devant GPT-6.3 Astra à 77,8 % (6,98 $). [10]
- L'audit des vérificateurs réalisé par Fidian le 6 décembre 2026 (~50 000 exécutions, 17 modèles, 20 bancs d'essai) a rapporté que seuls 7 des 20 bancs d'essai dépassaient 80 % à la fois en précision et en rappel, et a signalé une inflation potentielle du classement pouvant atteindre 8 places sur DeepSWE 1.1. [14]
- La documentation d'utilisation informatique de DeepSeek distingue le raisonnement du modèle du cadre d'agent externe et du programme d'exécution local qui manipule les applications de bureau. [1][3]

## Chronologie

- 2026-02-06: Sur OpenRouter, les clés d'API d'agents autonomes dépassent pour la première fois les utilisateurs humains en volume quotidien de jetons (franchissement intervenu au cours de la semaine du 2 février). [9][11]
- 2026-09-10: DeepSeek lance DeepSeek-V4.1-Flash sous la forme d'un modèle multimodal MoE sous licence MIT. [1]
- 2026-09-17: DeepSeek soumet le rapport technique arXiv:2609.19969 détaillant 552 milliards de paramètres de base plus 196 milliards de paramètres Engram et un contexte de 1 million de jetons. [7]
- 2026-10-17: DeepSeek publie le point de contrôle DeepSeek-V4.1-Flash-1017 sur Hugging Face et sur son API. [1][2][13]
- 2026-12-03: Axel Labs démontre l'exécution de DeepSeek-V4.1-Flash-1017 sur une carte RTX 4090 de 24 Go associée à 468,1 Gio de mémoire vive serveur. [8]
- 2026-12-06: Fidian publie un audit d'environ 50 000 exécutions sur 20 bancs d'essai d'agents, mettant en évidence des erreurs de rappel et de précision dans la notation, y compris des décalages de rang sur DeepSWE 1.1. [14]
- 2026-12-14: DeepSeek met à niveau le Web, l'application mobile et l'API deepseek-flash vers DeepSeek-V4.1-Flash-1214 sous licence MIT, sans changement de prix et avec une utilisation informatique améliorée. [1][2][5]
- 2026-12-16: Fireworks AI met à jour son classement DeepSWE v1.1, plaçant DeepSeek V4.1 Flash (1214) au 1er rang avec un score de 80,0 % avg@3 (0,16 $ par tâche). [10]
- 2026-12-26: Le quotidien Dong-A Ilbo rend compte des conclusions du rapport State of AI 2026 d'OpenRouter, soulignant la croissance des jetons agentiques et la part de 33 % détenue par DeepSeek V4.1 Flash 1017 dans les jetons d'implémentation logicielle. [9][11]

## Sources

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. publié 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (consulté 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. publié 2026-12-14. https://api-docs.deepseek.com/updates/ (consulté 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (consulté 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (consulté 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. publié 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (consulté 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (consulté 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publié 2026-09-17. https://arxiv.org/html/2609.19969 (consulté 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. publié 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (consulté 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (consulté 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. publié 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (consulté 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. Dong-A Ilbo. publié 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (consulté 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (consulté 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (consulté 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. publié 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (consulté 2026-12-26; tier 2: academic or news)

## Citer cette page

Mimirwiki. "DeepSeek-V4.1-Flash." Version 56d84068, 2026-12-26. https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash](https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash)
