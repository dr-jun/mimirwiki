---
title: "MiniCPM-o 5.5"
subtitle: "Modèle d'IA ouvert qui écoute, regarde et parle en même temps"
canonical_url: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
language: fr
page_class: entity
revision_sha256: 18cf8ac89dbacc6a947e9ea3885af4c8920562c747fc59a5aff9c91b9c6cbc87
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/fr/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/fr/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/fr/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/fr/wiki/minicpm-o-5-5](https://mimirwiki.com/fr/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5 est un modèle d'IA ouvert qui écoute et parle simultanément, dont les poids gratuits sous licence Apache 2.0 ont été publiés le 29 décembre 2026. MiniCPM-o 5.5 réagit immédiatement lorsqu'un utilisateur l'interrompt ou modifie une requête, et il fait appel à des outils comme la recherche tout en continuant de parler. Le modèle compte 35 milliards de paramètres (valeurs numériques internes apprises) et en active environ 3 milliards à la fois. Les développeurs indiquent que MiniCPM-o 5.5 peut fonctionner localement sur un iPad M4. Ses balises de langues officielles mentionnent uniquement l'anglais et le chinois.

MiniCPM-o 5.5 est un modèle d'intelligence artificielle ouvert qui traite en continu la vidéo en direct d'une caméra et le flux audio tout en parlant et en utilisant des outils externes. Des chercheurs du groupe THUNLP de l'université Tsinghua (Tsinghua University) et de l'entreprise chinoise d'IA ModelBest ont développé MiniCPM-o 5.5 comme nouvelle version de la série MiniCPM-o. ModelBest a d'abord ouvert l'accès à son API le 23 décembre 2026, puis OpenBMB a publié les poids téléchargeables du modèle sous licence Apache 2.0 (Apache License 2.0) le 29 décembre 2026.

**Aussi connu sous le nom de:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## Faits clés

- **Sortie de l'API:** 23 décembre 2026 [1]
- **Publication des poids du modèle:** 29 décembre 2026 (Hugging Face et ModelScope) [1]
- **Licence:** Licence Apache 2.0 (code et poids du modèle gratuits) [2]
- **Taille du modèle:** 35 milliards de paramètres au total, environ 3 milliards actifs par étape (MoE 35B-A3B) [6]
- **Balises de langues officielles:** Anglais et chinois uniquement (au 2026-12-30) [2]
- **Formats des poids:** BF16, GGUF, GPTQ, AWQ et INT4 [2]

## Informations de base

- **Développeur:** THUNLP de l'université Tsinghua et ModelBest (OpenBMB) [6]
- **Date de sortie de l'API:** 2026-12-23 [1]
- **Date de publication des poids:** 2026-12-29 [1]
- **Licence:** Licence Apache 2.0 [2]
- **Architecture:** Mélange d'experts (Mixture-of-Experts, MoE) 35B-A3B [1]
- **Paramètres totaux:** 35 milliards [6]
- **Paramètres actifs:** Environ 3 milliards par étape d'inférence [6]
- **Fenêtre de contexte:** 256K jetons (selon Sina) [7]
- **Balises de langues officielles:** Anglais, chinois [2]
- **Formats publiés:** BF16, GGUF, GPTQ, AWQ, INT4 [2]
- **Mémoire cible sur appareil:** 7,58 Gio après optimisation (contre 42,4 Gio initialement, chiffre du développeur) [1]
- **Application de bureau associée:** CPM-o Desktop (Apache 2.0) [5]

## Présentation de MiniCPM-o 5.5

MiniCPM-o 5.5 est un modèle d'IA multimodal ouvert capable de regarder une vidéo en direct, d'écouter de l'audio, de parler et d'appeler des outils externes simultanément.[1][2] Le laboratoire de traitement automatique du langage naturel de l'université Tsinghua (THUNLP) et l'entreprise chinoise d'IA ModelBest ont conçu ce modèle dans le cadre du projet OpenBMB.[1][6] Les développeurs présentent MiniCPM-o 5.5 comme ce qu'ils appellent le premier modèle d'agent omnimodal natif en duplex intégral (full-duplex) au monde.[1][6]

ModelBest a dévoilé MiniCPM-o 5.5 lors de son événement TechDay le 23 décembre 2026, en ouvrant une démonstration en ligne ainsi qu'une API destinée aux développeurs.[1][6] Six jours plus tard, le 29 décembre 2026, OpenBMB a publié en libre accès les poids téléchargeables du modèle, la documentation et les guides de déploiement.[1] Des articles publiés précédemment par Pandaily et Sina le 24 décembre avaient couvert le lancement de l'API avant la mise à disposition publique des fichiers téléchargeables.[6][7] Le tableau ci-dessous résume les caractéristiques principales publiées sur les pages GitHub et Hugging Face d'OpenBMB ainsi que dans la presse au 30 décembre 2026.[1][2][6]

| Élément | Détails |
| --- | --- |
| Sortie de l'API | 23 décembre 2026 |
| Publication des poids du modèle | 29 décembre 2026 |
| Licence | Apache 2.0 |
| Taille | 35 milliards de paramètres au total, environ 3 milliards actifs simultanément |
| Langues répertoriées | Anglais, chinois |
| Formats de fichiers | BF16, GGUF, GPTQ, AWQ, INT4 |

Les paramètres sont les valeurs numériques internes apprises qu'un modèle d'IA utilise pour interpréter les entrées et générer des réponses.[6] MiniCPM-o 5.5 repose sur une architecture à mélange d'experts (Mixture-of-Experts, MoE) qui stocke un total de 35 milliards de paramètres tout en n'en activant qu'environ 3 milliards à chaque étape.[6][7] Sina a rapporté que MiniCPM-o 5.5 prend en charge une fenêtre de contexte de 256K jetons (tokens), ce qui détermine la quantité d'historique de conversation que le modèle peut maintenir active.[7]

## Fonctionnement de l'écoute, de la parole et de l'action de MiniCPM-o 5.5

MiniCPM-o 5.5 utilise une interaction en duplex intégral, un mode de communication bidirectionnel semblable à un appel téléphonique où les deux interlocuteurs peuvent parler et écouter en même temps.[1][2] Les systèmes vocaux antérieurs attendent généralement que l'utilisateur ait fini de parler avant de traiter une réponse.[2][7] MiniCPM-o 5.5 continue de lire les images de la caméra en direct et le son du microphone même pendant qu'il s'exprime ou exécute des outils externes.[1][2]

OpenBMB explique que MiniCPM-o 5.5 fonctionne sur un cadriciel (framework) nommé OmniAgent-Flow.[1][2] OmniAgent-Flow recourt au multiplexage temporel (time-division multiplexing, TDM), une technique d'ordonnancement qui découpe chaque seconde en intervalles rapides dédiés à la vidéo, à l'audio, à la parole, au raisonnement et aux appels d'outils.[1][2] Comme tous les flux partagent une chronologie unique, le modèle s'ajuste immédiatement lorsqu'un utilisateur l'interrompt ou modifie ses instructions.[1][2] Pandaily a souligné que le modèle précédent MiniCPM-o 4.5 pouvait déjà regarder, écouter et parler simultanément, tandis que MiniCPM-o 5.5 y ajoute le raisonnement en direct et l'utilisation d'outils au cours de la conversation.[6]

Les développeurs peuvent également personnaliser MiniCPM-o 5.5 grâce à une couche logicielle appelée DuFlex.[1][2] DuFlex permet de configurer ce que le modèle surveille dans les flux vidéo ou les partages d'écran, les moments où il garde le silence et la présentation des réponses sous forme vocale ou de fiches visuelles.[2][6] Pour les tâches plus longues, OpenBMB a publié une application open source nommée CPM-o Desktop.[5] CPM-o Desktop maintient MiniCPM-o 5.5 disponible au premier plan pour la conversation en direct tout en envoyant les tâches longues en arrière-plan.[1][5] Par l'intermédiaire d'un bus de messages appelé AgentBus, l'application coordonne des outils de programmation en arrière-plan tels que Codex et Claude Code.[1][5]

## Exécution de MiniCPM-o 5.5 sur un appareil ou un serveur

OpenBMB a conçu MiniCPM-o 5.5 pour s'exécuter aussi bien sur des appareils locaux que sur des moteurs d'inférence pour serveurs.[1][2] La quantification (quantization) est une méthode de compression qui enregistre les valeurs numériques d'un modèle avec une précision réduite afin qu'il occupe moins de mémoire et fonctionne plus rapidement.[2][3] OpenBMB affirme que son logiciel d'ordonnancement anticipé des experts (Lookahead Expert Scheduling 2.0, LES 2.0) et ses optimisations de quantification réduisent l'utilisation de la mémoire sur appareil de 82 pour cent, la faisant passer de 42,4 Gio à 7,58 Gio.[1][2]

OpenBMB indique que ces optimisations abaissent la latence de décision P95, soit le temps nécessaire pour les 5 pour cent de décisions par trame les plus lentes, de 2,28 secondes à 0,88 seconde.[1][2] Sur la base de ces améliorations, OpenBMB déclare que MiniCPM-o 5.5 peut exécuter une interaction en duplex intégral en temps réel localement sur un iPad M4.[1][2] Pour les ordinateurs Mac dotés d'une puce Apple Silicon, le dépôt de CPM-o Desktop mentionne une installation locale en un clic au format Q4_K_M qui recommande 32 Go de mémoire unifiée et environ 23 Gio d'espace pour le téléchargement.[5] Le dépôt GGUF sur Hugging Face répertorie des fichiers compressés tels que la version 4 bits Q4_K_M de 21,2 Go et la version 8 bits Q8_0 de 36,9 Go.[3] Le fichier non compressé 16 bits F16 pèse 69,4 Go.[3]

Pour les développeurs exploitant des serveurs locaux ou infonuagiques (cloud), OpenBMB mentionne la prise en charge de vLLM, vLLM-Omni, SGLang-Omni, llama.cpp, llama.cpp-omni et Hugging Face Transformers.[1][2] Sur la page officielle des modèles pris en charge par vLLM (Supported Models), openbmb/MiniCPM-o-5_5 figure sous l'architecture MiniCPMO avec une mention précisant la sortie texte.[4] OpenBMB précise également que le modèle fonctionne dès le jour de sa sortie sur des puces Huawei Ascend, Intel, AMD, MetaX, Houmo AI et Calculet, et que d'autres puces sont prises en charge par l'intermédiaire de FlagOS.[1]

## Résultats aux tests de MiniCPM-o 5.5 communiqués par les développeurs

OpenBMB a publié des scores d'évaluation (benchmarks) pour MiniCPM-o 5.5 sur ses pages GitHub et Hugging Face.[1][2] Chaque résultat figurant dans le tableau ci-dessous a été mesuré et communiqué directement par les développeurs, et OpenBMB qualifie ces performances d'état de l'art parmi les modèles omnimodaux comptant moins de 100 milliards de paramètres.[1][2]

| Test | MiniCPM-o 5.5 | Modèle comparé |
| --- | --- | --- |
| Omni-StreamingEval | 76,6 | Doubao-Seed-Realtime-1.0 61,5 |
| FDB v1.5 | 86,4 | GPT-Live-1 80,1 |
| FDB v3 | 60,0 | Gemini 4 Live 59,0 |

Les scores présentés précédemment lors de l'événement TechDay de ModelBest le 23 décembre différaient légèrement sur deux bancs d'essai.[6][7] Pandaily et Sina ont rapporté des chiffres issus de la présentation du TechDay de 75,1 sur Omni-StreamingEval et de 88,3 sur FDB v1.5, accompagnés de 60 pour cent sur FDB v3.[6][7] Pandaily a également mentionné des scores communiqués par le développeur de 37 sur OmniLiveAct, le propre test de ModelBest évaluant l'utilisation d'outils pendant les flux en direct, et de 87,7 sur le test d'agent vocal tau-Voice.[6]

Sina a relayé d'autres chiffres d'évaluation de ModelBest comparant MiniCPM-o 5.5 au modèle vision-langage MiniCPM-V 4.7 35B-A3B.[7] Lors de ces tests réalisés par les développeurs, MiniCPM-o 5.5 a obtenu une moyenne de 70,8 en compréhension visuelle et de 79,4 sur les tâches linguistiques.[7] ModelBest a présenté ces résultats comme la preuve que l'ajout de la voix en direct préservait les capacités fondamentales de traitement du texte et de l'image.[7]

## Licence, téléchargements et prise en charge linguistique de MiniCPM-o 5.5

OpenBMB distribue le code et les poids du modèle MiniCPM-o 5.5 sous la licence Apache 2.0.[1][2] Une licence logicielle fixe les conditions juridiques d'utilisation du code ou des fichiers d'un modèle, et la licence Apache 2.0 autorise gratuitement un usage personnel, commercial et de recherche sous réserve de mentionner la source (attribution).[1][2] L'application complémentaire CPM-o Desktop d'OpenBMB est elle aussi publiée sous licence Apache 2.0.[5]

Les utilisateurs peuvent télécharger les fichiers de MiniCPM-o 5.5 depuis Hugging Face et ModelScope, tandis que la documentation et le code d'installation sont hébergés sur GitHub.[1][2] OpenBMB propose cinq formats de poids sur Hugging Face et ModelScope : BF16 pour la pleine précision, ainsi que des versions quantifiées en GGUF, GPTQ, AWQ et INT4.[2][3] OpenBMB publie en outre un modèle d'ébauche facultatif (draft model) nommé DSpark au format BF16 pour accélérer le décodage du texte et de la vision, tout en précisant que DSpark ne prend pas en charge le mode duplex intégral.[2]

Sur la fiche officielle du modèle openbmb/MiniCPM-o-5_5 sur Hugging Face, les métadonnées linguistiques répertoriées n'incluent que l'anglais et le chinois.[2] Le coréen n'apparaît pas dans les balises de langues officielles du modèle.[2] Par ailleurs, l'interface utilisateur de CPM-o Desktop intègre six langues de menu : le chinois simplifié, l'anglais, le français, le russe, le japonais et le coréen.[5]

## Questions fréquentes

### Qu'est-ce que MiniCPM-o 5.5 ?

MiniCPM-o 5.5 est un modèle d'IA ouvert issu du groupe THUNLP de l'université Tsinghua et de ModelBest qui regarde, écoute, parle et appelle des outils simultanément. Il s'appuie sur une architecture à mélange d'experts de 35 milliards de paramètres qui active environ 3 milliards de paramètres par étape. [1][6]

### L'utilisation de MiniCPM-o 5.5 est-elle gratuite ?

Les poids et le code du modèle MiniCPM-o 5.5 peuvent être téléchargés et utilisés gratuitement sous la licence Apache 2.0, qui couvre aussi bien un usage personnel que commercial. OpenBMB a publié les fichiers du modèle en open source le 29 décembre 2026, à la suite du lancement de l'API par ModelBest le 23 décembre. [1][2]

### Où puis-je télécharger MiniCPM-o 5.5 ?

Vous pouvez télécharger les poids du modèle MiniCPM-o 5.5 sur Hugging Face sous les références openbmb/MiniCPM-o-5_5 et openbmb/MiniCPM-o-5_5-gguf, ou sur ModelScope. Le code source, les guides d'installation et les liens vers l'API sont publiés dans le dépôt GitHub OpenBMB/MiniCPM-o, tandis que l'application de bureau est hébergée sur OpenBMB/CPM-o-Desktop. [1][2][3][5]

### MiniCPM-o 5.5 peut-il fonctionner sur un iPad ou un ordinateur portable ?

OpenBMB affirme que MiniCPM-o 5.5 fonctionne localement en temps réel sur un iPad M4 grâce à LES 2.0 et à la quantification, qui réduisent la mémoire requise à 7,58 Gio. Pour les Mac dotés d'une puce Apple Silicon, le dépôt de CPM-o Desktop recommande 32 Go de mémoire unifiée pour sa configuration locale Q4_K_M. [1][2][5]

### Comment MiniCPM-o 5.5 se compare-t-il à GPT-Live-1 et à Gemini 4 Live ?

Lors des tests de développement publiés par OpenBMB, MiniCPM-o 5.5 a obtenu un score de 86,4 sur FDB v1.5 contre 80,1 pour GPT-Live-1. Dans ces mêmes tests d'OpenBMB, MiniCPM-o 5.5 a atteint 60,0 sur FDB v3 contre 59,0 pour Gemini 4 Live, et 76,6 sur Omni-StreamingEval contre 61,5 pour Doubao-Seed-Realtime-1.0. [1][2]

### MiniCPM-o 5.5 prend-il en charge le coréen ?

La fiche officielle du modèle MiniCPM-o 5.5 sur Hugging Face ne mentionne que l'anglais et le chinois dans ses balises de langues, sans inclure le coréen. L'application complémentaire distincte CPM-o Desktop intègre quant à elle le coréen parmi ses six langues d'interface. [2][5]

## Phrases citables

- ModelBest a lancé l'API de MiniCPM-o 5.5 le 23 décembre 2026, et OpenBMB a publié en libre accès les poids téléchargeables du modèle le 29 décembre 2026. [1][6]
- MiniCPM-o 5.5 a été développé par le groupe THUNLP de l'université Tsinghua et ModelBest, et il est distribué sous la licence Apache 2.0. [1][2][6]
- MiniCPM-o 5.5 repose sur une architecture à mélange d'experts 35B-A3B comptant 35 milliards de paramètres au total, dont environ 3 milliards sont actifs lors de l'inférence. [1][6]
- OpenBMB affirme que les optimisations sur appareil avec LES 2.0 réduisent l'utilisation mémoire de MiniCPM-o 5.5 de 42,4 Gio à 7,58 Gio et la latence de décision P95 de 2,28 secondes à 0,88 seconde, permettant une exécution locale sur un iPad M4. [1][2]
- Lors de tests d'évaluation communiqués par les développeurs sur GitHub et Hugging Face, MiniCPM-o 5.5 a obtenu des scores de 76,6 sur Omni-StreamingEval, 86,4 sur FDB v1.5 et 60,0 sur FDB v3. [1][2]
- OpenBMB publie les poids de MiniCPM-o 5.5 aux formats BF16, GGUF, GPTQ, AWQ et INT4 sur Hugging Face et ModelScope. [2][3]
- La page officielle des modèles pris en charge par vLLM répertorie openbmb/MiniCPM-o-5_5 sous l'architecture MiniCPMO avec prise en charge de la sortie texte. [4]
- La fiche du modèle openbmb/MiniCPM-o-5_5 sur Hugging Face ne mentionne que l'anglais et le chinois dans ses métadonnées linguistiques officielles. [2]

## Chronologie

- 2026-12-23: ModelBest dévoile MiniCPM-o 5.5 lors de son événement TechDay et ouvre l'accès à l'API ainsi qu'à une démonstration en ligne. [1][6][7]
- 2026-12-24: Pandaily et Sina publient des articles sur le lancement de MiniCPM-o 5.5 au TechDay et sur les scores d'évaluation communiqués par le développeur. [6][7]
- 2026-12-29: OpenBMB publie en open source les poids du modèle MiniCPM-o 5.5 sous licence Apache 2.0 sur Hugging Face et ModelScope. [1][2][5]
- 2026-12-30: CPM-o Desktop ajoute une installation locale Q4_K_M en un clic pour les Mac Apple Silicon ainsi que le contrôle d'ordinateur macOS LivePilot. [5]

## Sources

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (consulté 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (consulté 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (consulté 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (consulté 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (consulté 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. publié 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (consulté 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. publié 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (consulté 2026-12-30; tier 2: academic or news)

## Citer cette page

Mimirwiki. "MiniCPM-o 5.5." Version 18cf8ac8, 2026-12-30. https://mimirwiki.com/fr/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/fr/wiki/minicpm-o-5-5](https://mimirwiki.com/fr/wiki/minicpm-o-5-5)
