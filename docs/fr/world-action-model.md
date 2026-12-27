---
title: "Modèle monde-action (WAM)"
subtitle: "Type de modèle d'IA pour robots qui prédit comment une scène va évoluer et ce que le robot doit faire"
canonical_url: https://mimirwiki.com/fr/wiki/world-action-model
language: fr
page_class: concept
revision_sha256: 35fb0ccddc18452645902e57fe30ecf0f690d8a2743f5669aea1f9c4bc5a3b62
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/world-action-model.md
  txt: https://mimirwiki.com/fr/wiki/world-action-model.txt
  json: https://mimirwiki.com/fr/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/fr/wiki/world-action-model.jsonld
translations:
  en: https://mimirwiki.com/wiki/world-action-model
  ko: https://mimirwiki.com/ko/wiki/world-action-model
  ja: https://mimirwiki.com/ja/wiki/world-action-model
  zh: https://mimirwiki.com/zh/wiki/world-action-model
  es: https://mimirwiki.com/es/wiki/world-action-model
  de: https://mimirwiki.com/de/wiki/world-action-model
  pt: https://mimirwiki.com/pt/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  it: https://mimirwiki.com/it/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/fr/wiki/world-action-model](https://mimirwiki.com/fr/wiki/world-action-model)

# Modèle monde-action (WAM)

> Un modèle monde-action (WAM) est un modèle d'IA pour robots qui prédit l'évolution d'une scène ainsi que les actions à effectuer. La plupart des WAM partent d'un modèle de génération vidéo, tandis que les modèles vision-langage-action (VLA) reposent sur un modèle entraîné sur des images et du texte. Dans une prépublication de décembre 2026, un WAM a surpassé un modèle VLA conçu et entraîné de manière équivalente sur 62 tâches simulées sur 114. Dans la même étude, un autre modèle VLA, π0.5, a fait mieux que les deux sur un robot réel, réussissant 93 essais sur 100 contre 78 et 72. Générer la vidéo du futur rend aussi de nombreux WAM lents.

Un modèle monde-action (en anglais world action model, ou WAM) est un modèle d'IA destiné à la robotique qui prédit comment la scène devant le robot va évoluer et quelles actions le robot doit entreprendre. La plupart s'appuient sur des modèles entraînés à générer de la vidéo, apprenant ainsi le mouvement des objets à partir de grands volumes d'images animées. Ils sont généralement comparés aux modèles vision-langage-action (VLA), qui partent de modèles entraînés sur des images et du texte et passent directement de la vue actuelle et d'une instruction à une action. La majorité des comparaisons publiées datent de 2026 et ne favorisent pas toutes la même approche.

**Aussi connu sous le nom de:** WAM, World Action Model, modèle d'action sur le monde

## Faits clés

- **Ce qu'il prédit:** Scènes futures et actions du robot [1]
- **Principaux types:** En cascade (futur d'abord, puis action) et conjoint (les deux ensemble) [2]
- **Modèles de NVIDIA:** DreamZero et GR00T 2 (au 2026-12-27) [1]
- **Coût de génération de la vidéo future, sur un test:** 399,91 ms par prédiction au lieu de 83,25 ms [8]
- **Essais réussis sur robot réel, dans une étude:** WAM 78, VLA équivalent 72, π0.5 (VLA) 93, sur 100 chacun [8]

## Informations de base

- **Abréviation:** WAM [1]
- **Domaine:** Robotique, IA incarnée [2]
- **Prédit:** États futurs du monde et actions du robot [2]
- **Types:** En cascade, conjoint [2]
- **Point de départ habituel:** Modèle vidéo préentraîné [9]
- **Premier exemple de l'idée:** UniPi (2023) [4]
- **Modèles de NVIDIA:** DreamZero, GR00T 2 [1]
- **Autres modèles évalués dans des tests publiés:** LingBot-VA, Cosmos-Policy, Fast-WAM [9]
- **Généralement comparé à:** Modèles vision-langage-action (VLA) [9]

## Ce qu'est un modèle monde-action et en quoi il diffère d'un modèle VLA

Le glossaire de NVIDIA décrit un modèle monde-action comme un modèle d'IA robotique qui prédit les états futurs du monde conjointement avec les actions du robot.[1] Une étude de synthèse mise en ligne en mai 2026 propose une définition similaire et distingue deux types. Les modèles **en cascade** prédisent d'abord le futur, puis en déduisent les actions. Les modèles **conjoints** prédisent le futur et les actions simultanément.[2]

Un simple **modèle du monde** (world model) prédit comment une scène va évoluer, mais ne contrôle pas de robot. Un modèle monde-action relie cette prédiction à des actions que le robot peut exécuter.[12]

|  | Modèle vision-langage-action (VLA) | Modèle monde-action (WAM) |
| --- | --- | --- |
| Point de départ | Un modèle entraîné sur des images et du texte[1][9] | Un modèle entraîné sur de la vidéo[1][9] |
| Ce qu'il apprend | Passer de la vue actuelle et d'une instruction à une action[1][2] | Comment la scène va évoluer, ainsi que l'action associée[1][2] |
| En fonctionnement sur le robot | Prédit directement l'action[1] | Prédit aussi les images futures, ou saute cette étape pour gagner du temps, comme le fait Fast-WAM[7] |
| Points faibles signalés | Nouveaux mouvements physiques dans des lieux inconnus[3] | Lent lorsqu'il génère le futur ; moins performant lorsque la caméra ou la position initiale du robot change[9] |

La frontière entre les deux n'est pas nette. Les auteurs de JAM, une prépublication d'octobre 2026, soutiennent que le débat confond trois choix distincts : de quel modèle préentraîné partir, s'il faut inclure la prédiction du futur lors de l'entraînement, et s'il faut conserver cette prédiction lorsque le robot fonctionne.[11]

## Historique des modèles monde-action et exemples notables

L'idée de contrôler un robot par le biais d'une vidéo générée a précédé le terme lui-même. **UniPi**, déposé sur arXiv le 31 janvier 2023 et présenté à la conférence NeurIPS 2023, générait une vidéo de l'objectif décrit dans une instruction textuelle, puis extrayait de cette vidéo les actions du robot.[4]

- **DreamZero** (chercheurs de NVIDIA, 17 février 2026) repose sur un modèle vidéo de 14 milliards de paramètres et commande un robot 7 fois par seconde. Lors des tests robotiques réalisés par ses auteurs, il s'est généralisé à de nouvelles tâches et à de nouveaux lieux plus de deux fois mieux que les modèles VLA existants.[3]
- **Fast-WAM** (17 mars 2026) apprend à partir de vidéos du futur pendant l'entraînement, mais n'en génère pas lorsque le robot est en marche. Ses auteurs indiquent une durée de 190 ms par prédiction, soit une exécution plus de 4 fois plus rapide que celle des WAM qui imaginent d'abord le futur.[7]
- **GR00T 2** (NVIDIA, novembre 2026) prédit simultanément la vidéo future et les actions du robot. NVIDIA en avait donné un aperçu le 16 mars 2026 sous le nom de GR00T N2.[5][6] Il a été entraîné sur 402 730 heures de vidéos filmées par des personnes à la première personne, 10 184 heures de démonstrations avec une pince manuelle et 23 500 heures de travail robotique téléopéré.[5] Sur 50 tâches auxquelles le robot ne s'était jamais exercé, NVIDIA rapporte 40 % de réussite sans démonstration et 95 % après cinq démonstrations par tâche.[5] En date du 27 décembre 2026, la page du projet indique une disponibilité du code en décembre.[5]

## Tests comparant les modèles monde-action aux modèles VLA

Deux prépublications comparent directement ces approches. Les chiffres ci-dessous sont ceux des auteurs, et aucune des deux pages arXiv ne mentionne d'acceptation par une revue ou une conférence.[8][9] LIBERO, RoboTwin et RoboCasa sont des ensembles de tâches simulées destinés à tester la manipulation d'objets par des robots. LIBERO-Plus et RoboTwin 2.0-Plus y ajoutent des variations telles que des changements d'éclairage, d'arrière-plan ou de formulation.[8][9]

| Test | WAM | VLA |
| --- | --- | --- |
| 114 tâches simulées, modèles équivalents (décembre 2026)[8] | W-WAM a remporté 62 tâches, avec 20 égalités | Q-VLA a remporté le reste |
| Bras robotique réel, 4 tâches, 100 essais par modèle[8] | W-WAM : 78 réussis | Q-VLA : 72 ; **π0.5 : 93** |
| Même robot avec objets perturbateurs, 120 essais par modèle[8] | W-WAM : 40,0 % | Q-VLA : 26,7 % ; **π0.5 : 68,3 %** |
| RoboTwin 2.0-Plus (version de juillet 2026)[9] | **LingBot-VA : 74,2 %** ; Fast-WAM : 72,7 % | π0.5 : 58,6 % |
| LIBERO-Plus (version de juillet 2026)[9] | Cosmos-Policy : 82,2 % | **π0.5 : 85,7 %** |

Dans l'étude de décembre, W-WAM et Q-VLA ont été entraînés sur les mêmes données robotiques avec le même type de module d'action, afin de permettre une comparaison directe. L'autre modèle VLA, π0.5, bénéficiait de son propre entraînement robotique antérieur, et les auteurs l'utilisent comme référence externe.[8] Lorsqu'ils ont retiré la composante vidéo de l'entraînement de W-WAM, celui-ci s'est retrouvé derrière Q-VLA dans les six configurations testées.[8]

D'autres travaux cherchent à simplifier les WAM. JAM ne conserve la prédiction du futur que pendant l'entraînement et a obtenu 64,5 % sur LIBERO-Plus, contre 55,3 % pour Fast-WAM.[11] FAR prédit les actions directement à partir de caractéristiques d'images fixes et a affiché un score de 98,50 % sur LIBERO.[10]

## Vitesse et autres limites des modèles monde-action

Générer le futur prend du temps. Dans l'étude de décembre 2026, laisser W-WAM générer la vidéo future a fait passer son taux de réussite sur LIBERO-Plus de 87,17 % à 90,31 %, mais chaque prédiction a pris 399,91 ms au lieu de 83,25 ms, soit 4,8 fois plus de temps.[8] L'étude de juillet 2026 a constaté que les WAM qui prédisent les états futurs en cours d'exécution étaient au moins 4,8 fois plus lents que π0.5, qui n'avait besoin que de 63 ms. Fast-WAM, qui saute cette étape, était 3,0 fois plus lent d'après les mesures publiées par ses propres auteurs.[9]

Les WAM ont bien résisté aux changements d'éclairage, au bruit d'image ou à la modification de l'agencement des objets, mais ils sont restés fragiles face aux changements d'angle de caméra ou de position de départ du robot.[9] NVIDIA relève deux autres difficultés : les modèles entraînés sur de la vidéo 2D peuvent mal évaluer la profondeur, et le transfert d'un modèle vers un robot de morphologie différente nécessite encore un entraînement supplémentaire.[1]

## Questions fréquentes

### Qu'est-ce qu'un modèle monde-action ?

Un modèle monde-action (WAM) est un modèle d'IA pour robots qui prédit comment la scène va évoluer et quelles actions le robot doit entreprendre. La plupart reposent sur des modèles entraînés à générer de la vidéo. [1][2][9]

### Quelle est la différence entre un modèle du monde et un modèle monde-action ?

Un modèle du monde prédit comment une scène va évoluer. Un modèle monde-action fournit également les actions qu'un robot doit exécuter, ce qui permet de l'utiliser pour commander le robot. [12]

### Quelle est la différence entre un WAM et un modèle VLA ?

Un modèle VLA part d'un modèle entraîné sur des images et du texte et passe directement de la vue actuelle à une action. Un WAM part généralement d'un modèle vidéo et apprend comment la scène va évoluer en même temps que l'action. [1][9]

### Les modèles monde-action sont-ils meilleurs que les modèles VLA ?

Cela dépend du test. Dans une prépublication de décembre 2026, un WAM a battu un modèle VLA entraîné de façon équivalente sur 62 tâches simulées sur 114. Le modèle VLA π0.5 a fait mieux que les deux sur un robot réel, réussissant 93 essais sur 100 contre 78 pour le WAM. [8]

### Pourquoi les modèles monde-action sont-ils lents ?

Beaucoup d'entre eux génèrent des images du futur avant que le robot ne bouge, ce qui demande beaucoup de calculs. Lors d'un test, chaque prédiction prenait 399,91 ms avec la vidéo future et 83,25 ms sans elle. Fast-WAM et les architectures similaires sautent cette étape lorsque le robot fonctionne. [7][8]

### Le modèle GR00T 2 de NVIDIA est-il un modèle monde-action ?

Oui. NVIDIA décrit GR00T 2, présenté en novembre 2026, comme un modèle monde-action qui prédit simultanément la vidéo future et les actions du robot. NVIDIA en avait donné un aperçu en mars 2026 sous le nom de GR00T N2. [5][6]

## Phrases citables

- Un modèle monde-action est un modèle d'IA pour robots qui prédit les états futurs du monde conjointement avec les actions du robot. [1][2]
- Une étude de synthèse de mai 2026 divise les modèles monde-action en modèles en cascade, qui prédisent d'abord le futur, et modèles conjoints, qui prédisent simultanément le futur et les actions. [2]
- UniPi, mis en ligne en janvier 2023, générait une vidéo de l'objectif visé et extrayait de cette vidéo les actions du robot. [4]
- En novembre 2026, NVIDIA a présenté GR00T 2, un modèle monde-action entraîné sur 402 730 heures de vidéos humaines filmées à la première personne. [5]
- Dans une prépublication de décembre 2026, le modèle monde-action W-WAM a battu le modèle VLA équivalent Q-VLA sur 62 tâches simulées sur 114, avec 20 égalités. [8]
- Sur un bras robotique réel dans la même prépublication, le modèle VLA π0.5 a réussi 93 essais sur 100, W-WAM 78 et Q-VLA 72. [8]
- Générer la vidéo future a fait passer le temps par prédiction de W-WAM de 83,25 ms à 399,91 ms dans une prépublication de décembre 2026. [8]

## Chronologie

- 2023-01-31: UniPi, qui contrôle un robot à l'aide de vidéos générées, est mis en ligne sur arXiv. [4]
- 2026-02-17: Des chercheurs de NVIDIA publient DreamZero, un modèle monde-action doté de 14 milliards de paramètres. [3]
- 2026-03-16: NVIDIA présente un aperçu de GR00T N2, baptisé plus tard GR00T 2. [6]
- 2026-03-17: Fast-WAM est mis en ligne sur arXiv. [7]
- 2026-05-12: Une étude de synthèse définit les modèles monde-action et les classe en types en cascade et conjoints. [2]
- 2026-11: NVIDIA présente GR00T 2. [5]
- 2026-12-24: Une prépublication compare un WAM et un modèle VLA conçus et entraînés de manière équivalente. [8]

## Sources

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (consulté 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). publié 2026-05-12. https://arxiv.org/abs/2605.12090 (consulté 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). publié 2026-02-17. https://arxiv.org/abs/2602.15922 (consulté 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). publié 2023-01-31. https://arxiv.org/abs/2302.00111 (consulté 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. publié 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (consulté 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. publié 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (consulté 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). publié 2026-03-17. https://arxiv.org/abs/2603.16666 (consulté 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). publié 2026-12-24. https://arxiv.org/abs/2612.41454 (consulté 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). publié 2026-07-30. https://arxiv.org/abs/2603.22078 (consulté 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). publié 2026-12-04. https://arxiv.org/abs/2612.07966 (consulté 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). publié 2026-10-27. https://arxiv.org/abs/2610.37219 (consulté 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). publié 2026-07-01. https://arxiv.org/abs/2607.00836 (consulté 2026-12-27; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Modèle monde-action (WAM)." Version 35fb0ccd, 2026-12-27. https://mimirwiki.com/fr/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/fr/wiki/world-action-model](https://mimirwiki.com/fr/wiki/world-action-model)
