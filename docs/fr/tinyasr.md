---
title: "TinyASR"
subtitle: "Modèle gratuit de reconnaissance vocale de Telegram exécuté localement sur l'appareil"
canonical_url: https://mimirwiki.com/fr/wiki/tinyasr
language: fr
page_class: entity
revision_sha256: a81cb8039df6474428a5e71a913d1f73ae68647415aee5b8857b6a3d7ce15160
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/tinyasr.md
  txt: https://mimirwiki.com/fr/wiki/tinyasr.txt
  json: https://mimirwiki.com/fr/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/fr/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/fr/wiki/tinyasr](https://mimirwiki.com/fr/wiki/tinyasr)

# TinyASR

> TinyASR est le programme gratuit de transcription vocale locale de Telegram, qui traite l'audio sans serveur distant. Chaque pack pèse environ 30 à 38 Mio (36,0 Mio pour le coréen) pour 75 langues, et consomme environ 120 Mio de RAM. Il fonctionne sur téléphones, ordinateurs et navigateurs Web. Publié sous licence Apache License 2.0 (après un passage depuis la GPL-3.0 le 29 décembre 2026), il est utilisable dans des applications commerciales. Toutes les données publiées sur la précision et la vitesse proviennent des tests réalisés par son créateur.

TinyASR est un programme gratuit de reconnaissance vocale publié par Telegram qui transcrit la parole en texte directement sur un téléphone ou un ordinateur. Comme il s'exécute localement sur l'appareil, il n'envoie aucun enregistrement vocal vers un serveur distant. Ses packs linguistiques compressés pèsent environ 30 à 38 Mio chacun et couvrent 75 langues et variantes d'écriture.

**Aussi connu sous le nom de:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## Faits clés

- **Éditeur:** Telegram (Hugging Face : TelegramMessenger/TinyASR) [1]
- **Taille des packs linguistiques:** Environ 30 à 38 Mio (coréen : 36,0 Mio) (au 2026-12-29) [2]
- **Langues prises en charge:** 75 langues et variantes d'écriture (au 2026-12-29) [2]
- **Utilisation mémoire:** Environ 120 Mio de RAM (au 2026-12-29) [2]
- **Licence:** Apache License 2.0 (remplaçant la GPL-3.0 le 2026-12-29) (au 2026-12-29) [2]
- **Plateformes:** Mobiles, ordinateurs de bureau et navigateurs Web (WebAssembly) [2]

## Informations de base

- **Développeur / Éditeur:** Telegram (GitHub : dkaraush/tinyasr) [1]
- **Type:** Bibliothèque et modèles de reconnaissance automatique de la parole sur appareil [2]
- **Architecture du modèle:** Variante de Zipformer (quantifiée en INT4) [1]
- **Jeu de données d'entraînement:** YODAS v3 (ESPnet, CC BY 3.0) [1]
- **Langues prises en charge:** 75 langues et variantes d'écriture (au 2026-12-29) [2]
- **Taille de téléchargement par pack:** Environ 30 à 38 Mio compressés (38 packs au total) (au 2026-12-29) [1]
- **Taille du pack coréen:** 36,0 Mio (au 2026-12-29) [2]
- **Utilisation mémoire:** Environ 120 Mio de RAM (au 2026-12-29) [2]
- **Détecteur de langue:** tinylid (78 langues, ~4 Mio, encodeur Whisper-tiny) [2]
- **Langage d'exécution:** Rust (avec API C et WebAssembly) [2]
- **Licence:** Apache License 2.0 (remplaçant la GPL-3.0 le 2026-12-29) (au 2026-12-29) [2]
- **Démo Web:** dkaraush.github.io/tinyasr/web/ [4]

## Présentation et fonctionnalités de TinyASR

TinyASR est une bibliothèque open source de reconnaissance vocale accompagnée d'un ensemble de modèles, publiée par Telegram sur Hugging Face et maintenue sur GitHub sous le dépôt dkaraush/tinyasr.[1][2] Elle convertit la parole en texte directement sur les téléphones, les ordinateurs de bureau et les navigateurs Web sans envoyer d'audio vers des serveurs dans le nuage.[2] La bibliothèque est écrite en Rust avec une interface de programmation en C et s'exécute dans les navigateurs grâce à WebAssembly (un format permettant d'exécuter du code rapide au sein des pages Web).[2]

Ses modèles vocaux reposent sur une version compacte de Zipformer, une architecture de réseau neuronal conçue pour une reconnaissance vocale rapide et économe en mémoire.[1][5] Les modèles sont stockés sous une forme quantifiée sur 4 bits (des valeurs numériques compressées qui réduisent la taille des fichiers tout en conservant une précision proche des modèles complets).[2] TinyASR intègre plusieurs fonctionnalités vocales :[2] - Une dictée en direct qui met à jour le texte au fil de la parole, suivie d'une seconde passe sur l'enregistrement complet pour une meilleure précision.[2] - La ponctuation automatique, les majuscules, l'horodatage des mots et le découpage en paragraphes pour les textes de plus de 300 caractères.[2] - La détection d'activité vocale (Silero VAD) et la détection de fin de tour de parole (end-of-turn detection) pour repérer le début et la fin de l'élocution.[2] - L'identification de la langue parlée (tinylid), un module de 4 Mio couvrant 78 langues et fondé sur un encodeur Whisper-tiny quantifié.[2][6]

## Couverture linguistique, taille et vitesse de TinyASR

TinyASR propose 38 packs linguistiques compressés qui couvrent ensemble 75 langues et variantes d'écriture.[1][2] Chaque pack téléchargé pèse environ 30 à 38 Mio, et certains regroupent des langues apparentées.[2] Le pack coréen pèse 36,0 Mio, le pack anglais (partagé avec le russe et l'ukrainien) 31,9 Mio, et le pack japonais 37,0 Mio.[2] Selon la documentation GitHub, l'exécution de TinyASR occupe environ 120 Mio de mémoire vive (RAM).[2]

Le projet publie également des mesures de vitesse de traitement issues des tests de son créateur en mode seconde passe à contexte complet :[2] - Samsung Galaxy Z Fold7 : environ 48 fois plus rapide que la parole en temps réel.[2] - Apple M5 Pro (4 fils d'exécution) : environ 155 fois plus rapide que la parole en temps réel.[2] - Navigateur Web via WebAssembly (un seul fil d'exécution sur M5 Pro) : environ 65 fois plus rapide que la parole en temps réel, ou plus de 90 fois avec quatre fils d'exécution dans Chrome.[2]

## Tests de précision de TinyASR face à Apple, Google et Whisper

Toutes les données de précision publiées pour TinyASR proviennent de tests effectués par le créateur du projet et non par des organismes indépendants.[2][3] Le tableau ci-dessous présente les taux d'erreur issus du fichier README du créateur sur le jeu de test vocal FLEURS, où un pourcentage plus bas indique moins d'erreurs.[2]

| Langue (métrique) | Taille du pack | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| Anglais (taux d'erreur sur les mots) | 31,9 Mio | 7,8 % | 11,6 % | 7,4 % |
| Allemand (taux d'erreur sur les mots) | 30,8 Mio (partagé avec le français) | 7,7 % | 13,6 % | 6,8 % |
| Japonais (taux d'erreur sur les caractères) | 37,0 Mio | 7,7 % | 11,9 % | 6,2 % |
| Coréen (taux d'erreur sur les caractères) | 36,0 Mio | 5,5 % | 8,2 % | 5,3 % |
| Espagnol (taux d'erreur sur les mots) | 30,7 Mio | 5,7 % | 7,4 % | 4,9 % |

Sur FLEURS, pour ces cinq langues, Apple Speech affiche un taux d'erreur inférieur à celui de TinyASR, tandis que TinyASR affiche un taux d'erreur inférieur à celui de Google ML Kit.[2] Les résultats varient selon les jeux de données de test.[2] Sur le jeu de test Common Voice 17 pour le coréen, le tableau du créateur indique 5,1 % pour TinyASR, 6,4 % pour Apple Speech et 11,9 % pour Google ML Kit.[2]

La page d'évaluation plus large du créateur compare TinyASR aux modèles Whisper d'OpenAI sur 73 langues et 209 tests.[3][6] Sur FLEURS en coréen, TinyASR (taux d'erreur de 5,51 %) obtient un taux inférieur à Whisper Small (7,60 %).[3] Les modèles plus volumineux Whisper Large v3 (4,91 %) et Whisper Large v3 Turbo (5,14 %) obtiennent des taux plus bas.[3] Sur Common Voice 17 en coréen, TinyASR (5,06 %) affiche un taux inférieur à la fois à Whisper Small (14,57 %) et à Whisper Large v3 (6,17 %).[3]

## Comment essayer ou intégrer TinyASR

Tout utilisateur peut tester TinyASR directement dans un navigateur Web à l'aide de la démonstration en ligne accessible depuis la page du projet à l'adresse dkaraush.github.io/tinyasr/web/.[2][4] Comme cette démonstration s'exécute via WebAssembly, le traitement vocal a lieu sur l'appareil même de l'utilisateur une fois le pack linguistique téléchargé.[2][4] Elle permet d'essayer la dictée au microphone sans inscription ni installation de logiciel natif.[4]

Les développeurs peuvent compiler la bibliothèque native en Rust depuis GitHub avec ses fichiers d'en-tête C pour des applications mobiles ou de bureau.[1][2] Les différents packs linguistiques quantifiés ainsi que les points de contrôle d'entraînement complets en float32 sont également hébergés sur Hugging Face sous TelegramMessenger/TinyASR.[1] La fiche du modèle sur Hugging Face précise que Telegram-Android constitue un exemple concret d'intégration de TinyASR pour la dictée en direct, le sous-titrage et la détection de langue.[1]

## Changement de licence, données d'entraînement et limites de TinyASR

Depuis le 29 décembre 2026, le dépôt GitHub et la page du modèle sur Hugging Face placent TinyASR et ses modèles sous la licence Apache License 2.0.[1][2] Juste après sa publication, le projet utilisait la licence GPL-3.0 avant de passer à l'Apache License 2.0 le 29 décembre 2026 à 12 h 33 UTC.[2] Sous Apache License 2.0, les développeurs peuvent intégrer TinyASR dans des applications gratuites ou commerciales à condition de conserver la mention de droit d'auteur et le texte de la licence.[2]

Les modèles ont été entraînés principalement sur YODAS v3, un jeu de données vocales YouTube sous licence Creative Commons (CC BY 3.0) issu d'ESPnet, tandis que Silero VAD est placé sous licence MIT.[1][2] Les utilisateurs doivent garder deux limites à l'esprit.[2][3] Toutes les mesures publiées de vitesse et de précision proviennent des propres tests du créateur, et les taux d'erreur varient fortement selon les langues et les jeux de données.[2][3]

## Questions fréquentes

### TinyASR fonctionne-t-il sans connexion Internet ?

Oui. Une fois un pack linguistique téléchargé, TinyASR s'exécute entièrement sur le téléphone, l'ordinateur ou le navigateur sans envoyer d'audio vers un serveur distant. [2][4]

### TinyASR prend-il en charge le coréen ?

Oui. TinyASR inclut un pack linguistique coréen de 36,0 Mio parmi les 75 langues et variantes d'écriture prises en charge. Lors des tests en coréen réalisés par son créateur, il a enregistré un taux d'erreur sur les caractères de 5,5 % sur FLEURS et de 5,1 % sur Common Voice 17. [2]

### TinyASR est-il plus précis que la reconnaissance vocale d'Apple ou de Google ?

Les résultats dépendent de la langue et du jeu de test, et toutes les comparaisons publiées proviennent du créateur de TinyASR. Sur FLEURS pour l'anglais, le coréen, le japonais, l'espagnol et l'allemand, Apple Speech a obtenu des taux d'erreur plus faibles que TinyASR, tandis que TinyASR a obtenu des taux d'erreur plus faibles que Google ML Kit. Sur Common Voice 17 en coréen, TinyASR a affiché un taux d'erreur inférieur aux deux. [2][3]

### Quelle est la taille de TinyASR ?

Chaque pack linguistique compressé pèse environ 30 à 38 Mio au téléchargement, et le pack coréen pèse 36,0 Mio. Selon la documentation GitHub, TinyASR utilise environ 120 Mio de RAM en cours d'exécution. [2]

### TinyASR est-il utilisable gratuitement dans une application ?

Oui. TinyASR est gratuit et distribué sous licence Apache License 2.0 depuis le 29 décembre 2026, après être passé de la licence GPL-3.0 plus tôt le même jour. Les développeurs peuvent l'inclure dans des applications commerciales en conservant la mention de droit d'auteur et le texte de la licence. [1][2]

### Qui a créé TinyASR ?

Telegram a publié TinyASR sous son compte TelegramMessenger sur Hugging Face, tandis que la bibliothèque d'exécution en Rust et la démo Web sont maintenues sur GitHub sous dkaraush/tinyasr. La fiche Hugging Face mentionne également Telegram-Android comme exemple d'intégration. [1][2]

## Phrases citables

- TinyASR est une bibliothèque de reconnaissance vocale locale et une collection de modèles sur 4 bits publiées par Telegram, qui s'exécutent sur appareils mobiles, ordinateurs et navigateurs Web sans envoyer d'audio à un serveur. [1][2]
- TinyASR couvre 75 langues et variantes d'écriture réparties en 38 packs linguistiques compressés d'environ 30 à 38 Mio chacun, dont un pack coréen de 36,0 Mio. [1][2]
- Selon la documentation GitHub de TinyASR, l'exécution de la bibliothèque utilise environ 120 Mio de RAM. [2]
- Le 29 décembre 2026, TinyASR est passé de la licence GPL-3.0 à la licence Apache License 2.0 à la fois sur GitHub et sur Hugging Face. [1][2]
- Dans les tests FLEURS du créateur pour l'anglais, le coréen, le japonais, l'espagnol et l'allemand, Apple Speech a affiché des taux d'erreur plus bas que TinyASR, tandis que TinyASR a affiché des taux d'erreur plus bas que Google ML Kit. [2]
- Dans le test Common Voice 17 en coréen réalisé par le créateur, TinyASR a affiché un taux d'erreur sur les caractères de 5,1 %, contre 6,4 % pour Apple Speech et 11,9 % pour Google ML Kit. [2]
- Le créateur de TinyASR a fait état de vitesses de traitement en seconde passe d'environ 48x le temps réel sur un Galaxy Z Fold7, 155x sur un Apple M5 Pro et 65x en WebAssembly sur un seul fil d'exécution. [2]
- Les modèles TinyASR sont entraînés principalement sur le jeu de données YODAS v3 d'ESPnet et intègrent un détecteur de langue parlée de 4 Mio couvrant 78 langues, appelé tinylid. [1][2]

## Chronologie

- 2022-12-06: OpenAI publie l'article sur la reconnaissance vocale Whisper, dont l'encodeur miniature sert plus tard de base au module tinylid de TinyASR. [2][6]
- 2023-10-17: Des chercheurs publient l'article sur l'encodeur vocal Zipformer, qui sert de fondement à l'architecture des modèles de TinyASR. [1][5]
- 2026-12: Telegram publie les modèles TinyASR sur Hugging Face parallèlement à la bibliothèque Rust, à la page d'évaluation et à la démonstration pour navigateur. [1][2][3][4]
- 2026-12-29: TinyASR passe de la licence GPL-3.0 à la licence Apache License 2.0 sur GitHub et Hugging Face. [1][2]

## Sources

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (consulté 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (consulté 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (consulté 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (consulté 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). publié 2023-10-17. https://arxiv.org/abs/2310.11230 (consulté 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). publié 2022-12-06. https://arxiv.org/abs/2212.04356 (consulté 2026-12-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "TinyASR." Version a81cb803, 2026-12-29. https://mimirwiki.com/fr/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/fr/wiki/tinyasr](https://mimirwiki.com/fr/wiki/tinyasr)
