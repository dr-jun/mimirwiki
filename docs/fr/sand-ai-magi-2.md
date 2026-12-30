---
title: "MAGI-2"
subtitle: "Modèle à poids ouverts de Sand AI pour la génération de vidéo avec son"
canonical_url: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
language: fr
page_class: entity
revision_sha256: afc5057700951922725075cde67cfc861090564602911d6d99676616167667ab
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/fr/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/fr/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/fr/wiki/sand-ai-magi-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/sand-ai-magi-2
  ko: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
  ja: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
  zh: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
  es: https://mimirwiki.com/es/wiki/sand-ai-magi-2
  de: https://mimirwiki.com/de/wiki/sand-ai-magi-2
  pt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  it: https://mimirwiki.com/it/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/sand-ai-magi-2](https://mimirwiki.com/fr/wiki/sand-ai-magi-2)

# MAGI-2

> MAGI-2 est un modèle d'IA à poids ouverts de Sand AI qui génère conjointement de la vidéo et de l'audio stéréo à partir de texte ou de médias de référence, sous licence gratuite pour un usage non commercial uniquement. Toute utilisation commerciale, y compris par une organisation à but lucratif, nécessite une licence écrite de Sand AI, quels que soient sa taille ou ses revenus. Les poids publiés génèrent des vidéos en 540p ou 720p avec un son stéréo 44,1 kHz, grâce à 482 milliards de paramètres au total dont environ 27 milliards actifs par jeton. Faire tourner ce modèle de 965 Go avec le code par défaut exige huit GPU dotés d'environ 240 Go de mémoire chacun. L'outil distinct vLLM-Omni permet de l'exécuter sur huit GPU de 80 Go.

MAGI-2 est un modèle d'IA qui génère de la vidéo et un son synchronisé en une seule passe à partir de requêtes textuelles ou multimédias. Sand AI a publié MAGI-2 sous la forme d'un modèle à poids ouverts (open-weight), ce qui signifie que tout le monde peut télécharger les fichiers de poids du modèle.

**Aussi connu sous le nom de:** Sand AI MAGI-2, sand-ai/MAGI-2

## Faits clés

- **Développeur:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Paramètres (poids ouverts):** 482 Md au total, environ 27 Md actifs par jeton [1]
- **Sortie de la version à poids ouverts:** Vidéo 540p ou 720p (25 ou 12,5 i/s) + audio stéréo 44,1 kHz [1]
- **Taille des fichiers:** 965 Go pour le modèle plus 56 Go pour l'encodeur de texte Qwen3.5-27B [1]
- **Configuration GPU par défaut:** 8 GPU avec ~240 Go de mémoire chacun (~195 Go à ~233 Go en pic) [2]
- **Licence:** MAGI Model Community License v1.0 (usage non commercial uniquement sans contrat) [3]

## Informations de base

- **Nom du modèle:** MAGI-2 [1]
- **Développeur:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Date d'annonce:** 24 novembre 2026 [4]
- **Publication des poids ouverts:** 29 décembre 2026 [1]
- **Paramètres (version publiée):** 482 Md au total, ~27 Md actifs par jeton [1]
- **Architecture:** Transformeur de diffusion à mélange d'experts (mixture-of-experts) à 40 couches [1]
- **Sortie de la version à poids ouverts:** 540p ou 720p (25 ou 12,5 i/s), audio stéréo 44,1 kHz [1]
- **Fichiers principaux du modèle:** 965 Go (bf16) + Qwen3.5-27B (56 Go) et VAE [1]
- **Matériel par défaut:** 8 GPU avec ~240 Go de mémoire chacun [2]
- **Environnement d'exécution alternatif:** vLLM-Omni (0.34.0+) prend en charge huit GPU H100 de 80 Go en FP8 [8]
- **Licence:** MAGI Model Community License v1.0 (29 déc. 2026) [3]
- **Prédécesseur:** MAGI-1 (Apache 2.0), MAGI-2 Preview (114 Md, août 2026) [4]

## Présentation de MAGI-2

MAGI-2 est un modèle d'IA développé par Sand AI qui génère conjointement de la vidéo et un son stéréo synchronisé en une seule passe.[1][2] Le 29 décembre 2026, Sand AI a publié les fichiers du modèle sur Hugging Face ainsi que le code permettant de les exécuter sur GitHub.[1][2]

Les utilisateurs peuvent fournir à MAGI-2 du texte seul, du texte accompagné d'une image de départ, ou du texte associé à des images, des extraits vidéo et des fichiers audio de référence.[1] Le modèle traite simultanément la vidéo, le son et le texte sur une chronologie partagée.[1]

La version annoncée par Sand AI le 24 novembre 2026 diffère des fichiers mis à disposition en décembre.[1][4]

- **Version annoncée :** Elle compte 480 milliards de paramètres, dont environ 28 milliards actifs, et produit des séquences allant jusqu'à 30 secondes en 1080p à 25 i/s.[4][9] Elle accepte jusqu'à 20 fichiers de référence : 10 images, 5 vidéos et 5 extraits audio.[4][9] L'image en 1080p est obtenue grâce à une étape supplémentaire d'agrandissement de la vidéo.[4]
- **Fichiers publiés :** Ils comptent 482 milliards de paramètres, dont environ 27 milliards actifs. Ils génèrent directement de la vidéo en 540p ou 720p, sans étape d'agrandissement.[1][2]

## Spécifications du modèle à poids ouverts

Le tableau ci-dessous répertorie les principales caractéristiques techniques documentées dans la fiche du modèle sur Hugging Face et dans le dépôt GitHub d'inférence de Sand AI pour les poids publiés de MAGI-2.[1][2]

| Spécification | Valeur |
| --- | --- |
| Paramètres | 482 milliards au total, environ 27 milliards actifs par jeton |
| Entrées prises en charge | Texte / texte plus image de première trame / texte plus images, vidéos et fichiers audio de référence |
| Format de sortie | 540p ou 720p, 25 ou 12,5 i/s, audio stéréo 44,1 kHz |
| Formats d'image | 16:9, 9:16, 4:3, 3:4, 1:1, 21:9 |
| Fichiers du modèle | 965 Go pour le modèle ; l'encodeur de texte Qwen3.5-27B de 56 Go et les autres composants sont séparés |

MAGI-2 construit chaque séquence en 16 étapes.[1] Il repose sur une architecture à mélange d'experts, dans laquelle seuls quelques sous-ensembles spécialisés parmi un grand nombre interviennent sur chaque élément de l'entrée.[1] C'est pourquoi environ 27 milliards de ses 482 milliards de paramètres sont actifs simultanément.[1] Le décodeur vidéo (0,4 Go), l'encodeur vidéo (2,8 Go) et l'encodeur audio (0,6 Go) font également l'objet de téléchargements séparés.[1]

## Matériel requis pour exécuter MAGI-2

Le code officiel de Sand AI nécessite huit GPU disposant d'environ 240 Go de mémoire chacun.[1][2] Chaque GPU héberge environ 146 Go du modèle, et l'utilisation de la mémoire atteint un pic d'environ 195 Go lors de la lecture du texte.[2] Une séquence de 30 secondes en 720p à 25 i/s porte ce pic à environ 233 Go.[2]

Les GPU de 80 Go ou de 141 Go ne peuvent pas charger le modèle de cette manière.[1][2] L'outil open source distinct vLLM-Omni (vLLM 0.34.0 ou version ultérieure) permet d'exécuter MAGI-2 sur huit GPU NVIDIA H100 de 80 Go.[7][8] Il stocke le modèle dans un format numérique plus compact (FP8) et charge 32 des 40 couches depuis la mémoire vive principale de l'ordinateur.[7][8] SGLang, un autre outil open source, prend également en charge MAGI-2.[1]

Dans un billet de blog du 29 décembre 2026, l'équipe de vLLM a mesuré le temps de génération d'une séquence de 10 secondes en 720p sur huit GPU NVIDIA B300.[7] Sur quatre réglages de précision, la génération a pris environ deux minutes (de 111,58 à 116,05 secondes).[7] Les auteurs de vLLM ont précisé avoir chronométré chaque configuration une seule fois plutôt que sur plusieurs exécutions répétées.[7]

## Conditions de licence et restrictions commerciales

Sand AI a publié MAGI-2 sous son propre contrat de licence communautaire, le MAGI Model Community License Agreement v1.0, daté du 29 décembre 2026.[1][3] Les particuliers et les organisations à but non lucratif peuvent télécharger, exécuter, modifier et partager gratuitement le modèle à des fins non commerciales.[3]

Toute utilisation commerciale de MAGI-2, des modèles qui en dérivent ou de ses contenus générés nécessite au préalable une licence écrite distincte auprès de Sand AI.[3] La licence considère toute utilisation par une organisation à but lucratif comme commerciale, y compris les tests internes.[1][3] Aucune exemption n'est prévue en fonction de la faiblesse du chiffre d'affaires, du nombre limité d'utilisateurs ou de la petite échelle du projet.[3]

La licence interdit également d'utiliser MAGI-2 ou ses résultats pour entraîner d'autres modèles d'IA.[3] Le modèle précédent, MAGI-1, avait été publié sous licence Apache 2.0, laquelle autorise un usage commercial.[10]

## Chronologie des versions et modèles MAGI associés

Sand AI avait précédemment publié MAGI-1 sous licence Apache 2.0.[10] Le 5 août 2026, Sand AI a présenté MAGI-2 Preview, doté d'environ 114 milliards de paramètres au total et d'environ 6 milliards de paramètres actifs.[4][5] Le 24 novembre 2026, Sand AI a annoncé la version complète de MAGI-2 en précisant que la publication des poids ouverts suivrait.[4][9]

Sand AI a créé le dépôt Hugging Face de MAGI-2 le 20 décembre 2026, puis a publié les poids du modèle, le code d'inférence et la Community License v1.0 le 29 décembre 2026.[1][2][3] Le même jour, l'équipe de vLLM a publié une prise en charge dès le lancement (day-zero) pour le déploiement de MAGI-2 dans vLLM-Omni.[7]

Sur sa page d'accueil, Sand AI met également en avant un modèle plus récent nommé MAGI-2.5, que les utilisateurs peuvent essayer sur VidMuse.[6] Selon Sand AI, MAGI-2.5 génère jusqu'à 30 secondes de vidéo 1080p avec son en une seule passe.[6]

## Questions fréquentes

### Qu'est-ce que MAGI-2 ?

MAGI-2 est un modèle d'IA à poids ouverts conçu par Sand AI qui crée simultanément de la vidéo et un son stéréo synchronisé en une seule passe à partir de texte ou de médias de référence. Sand AI a publié les poids ouverts de ce modèle de 482 milliards de paramètres sur Hugging Face le 29 décembre 2026. [1][2]

### Puis-je utiliser MAGI-2 à des fins commerciales ?

Uniquement avec une licence écrite distincte délivrée par Sand AI. La licence MAGI Model Community License v1.0 autorise un usage gratuit à des fins non commerciales et qualifie de commerciale toute utilisation par une organisation à but lucratif, même pour des tests internes. Cette règle s'applique quels que soient le chiffre d'affaires ou le nombre d'utilisateurs. [1][3]

### De quel matériel MAGI-2 a-t-il besoin ?

Le code officiel de Sand AI nécessite huit GPU dotés d'environ 240 Go de mémoire chacun. L'utilisation de la mémoire culmine à environ 195 Go, ou 233 Go pour une séquence de 30 secondes en 720p. Avec vLLM-Omni, MAGI-2 peut également fonctionner sur huit GPU H100 de 80 Go. [2][7][8]

### Quelle définition vidéo MAGI-2 produit-il ?

Les fichiers publiés de MAGI-2 génèrent directement des vidéos en 540p ou 720p, à 25 ou 12,5 images par seconde. La version annoncée par Sand AI en novembre 2026 produit des séquences allant jusqu'à 30 secondes en 1080p, au moyen d'une étape supplémentaire d'agrandissement de la vidéo. [1][4][9]

### MAGI-2 génère-t-il du son ?

Oui. MAGI-2 génère un son stéréo à 44,1 kHz en même temps que la vidéo en une seule passe, et traite les deux flux sur une chronologie commune. [1][2]

### En quoi MAGI-2 diffère-t-il de MAGI-1 ?

MAGI-2 génère un son stéréo synchronisé en parallèle de la vidéo au sein d'un modèle à mélange d'experts de 482 milliards de paramètres, et relève de la licence non commerciale MAGI Model Community License v1.0. En comparaison, Sand AI avait publié MAGI-1 sous la licence Apache 2.0, qui autorisait l'utilisation commerciale. [1][3][10]

## Phrases citables

- Sand AI a publié le modèle audio-vidéo à poids ouverts MAGI-2 sur Hugging Face et GitHub le 29 décembre 2026. [1][2]
- Le point de contrôle publié de MAGI-2 compte 482 milliards de paramètres au total (environ 27 milliards actifs par jeton) et produit de la vidéo en 540p ou 720p avec de l'audio stéréo à 44,1 kHz. [1]
- La version de MAGI-2 annoncée par Sand AI le 24 novembre 2026 possède 480 milliards de paramètres (environ 28 milliards actifs), génère des séquences allant jusqu'à 30 secondes en 1080p par agrandissement et accepte jusqu'à 20 fichiers de référence. [4][9]
- L'exécution de MAGI-2 avec le code bf16 par défaut de Sand AI nécessite huit GPU disposant d'environ 240 Go de mémoire chacun et le téléchargement de 965 Go de poids principaux ainsi que d'un encodeur de texte Qwen3.5-27B de 56 Go. [1][2]
- vLLM-Omni (vLLM 0.34.0+) prend en charge MAGI-2 sur huit GPU H100 de 80 Go grâce à la précision FP8 et au délestage sur la mémoire hôte (host offloading) de 32 des 40 couches, et des tests à exécution unique sur B300 ont généré des séquences de 10 secondes en 720p en 111,58 à 116,05 secondes. [7][8]
- Sous la licence MAGI Model Community License v1.0, MAGI-2 est gratuit uniquement pour un usage non commercial, exige un contrat écrit pour toute utilisation commerciale quelle qu'en soit l'échelle, et interdit d'entraîner d'autres modèles d'IA à partir de ses contenus générés. [3]
- Sand AI avait précédemment publié MAGI-1 sous licence Apache 2.0, lancé la version MAGI-2 Preview à 114 milliards de paramètres le 5 août 2026, et met en avant MAGI-2.5 sur sa page d'accueil pour un accès hébergé via VidMuse. [4][5][6][10]

## Chronologie

- 2026-08-05: Sand AI a présenté MAGI-2 Preview avec environ 114 milliards de paramètres au total et environ 6 milliards de paramètres actifs. [4][5]
- 2026-11-24: Sand AI a annoncé la version complète de MAGI-2 à 480 milliards de paramètres et indiqué que des poids ouverts suivraient. [4][9]
- 2026-12-20: Sand AI a créé le dépôt sand-ai/MAGI-2 sur Hugging Face. [1]
- 2026-12-29: Sand AI a publié le point de contrôle à poids ouverts MAGI-2 de 482 milliards de paramètres sous la Community License v1.0, parallèlement à une prise en charge dès le lancement dans vLLM-Omni. [1][3][7]

## Sources

1. sand-ai/MAGI-2. Hugging Face. publié 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (consulté 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (consulté 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. publié 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (consulté 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. publié 2026-11-24. https://sand.ai/blog/magi-2/ (consulté 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (consulté 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (consulté 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. publié 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (consulté 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (consulté 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. publié 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (consulté 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (consulté 2026-12-29; tier 3: official site)

## Citer cette page

Mimirwiki. "MAGI-2." Version afc50577, 2026-12-29. https://mimirwiki.com/fr/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/fr/wiki/sand-ai-magi-2](https://mimirwiki.com/fr/wiki/sand-ai-magi-2)
