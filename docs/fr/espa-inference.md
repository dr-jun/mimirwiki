---
title: "ESPA (assistant IA local)"
subtitle: "Un modèle de 1 600 milliards de paramètres sur portable"
canonical_url: https://mimirwiki.com/fr/wiki/espa-inference
language: fr
page_class: entity
revision_sha256: b2df799ccc1f2ec04338ddf2160baa37d4490913a4711cf1b35ec9b4c5ce8eb1
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/espa-inference.md
  txt: https://mimirwiki.com/fr/wiki/espa-inference.txt
  json: https://mimirwiki.com/fr/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/fr/wiki/espa-inference.jsonld
translations:
  en: https://mimirwiki.com/wiki/espa-inference
  ko: https://mimirwiki.com/ko/wiki/espa-inference
  ja: https://mimirwiki.com/ja/wiki/espa-inference
  zh: https://mimirwiki.com/zh/wiki/espa-inference
  es: https://mimirwiki.com/es/wiki/espa-inference
  de: https://mimirwiki.com/de/wiki/espa-inference
  pt: https://mimirwiki.com/pt/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  it: https://mimirwiki.com/it/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/fr/wiki/espa-inference](https://mimirwiki.com/fr/wiki/espa-inference)

# ESPA (assistant IA local)

> ESPA est un assistant IA local et gratuit créé par le DAGroup de l'Université de Pékin. Il exécute le modèle DeepSeek V4 Pro de 1 600 milliards de paramètres sur un portable doté de 24 Go de mémoire graphique à environ 2,1 jetons par seconde en lisant les fichiers depuis un SSD. Sur ce même appareil, DeepSeek V4.1 Flash atteint environ 9 à 21 jetons par seconde. Des installateurs existent pour Mac, Windows et Linux sous licence MIT pour le code propre à ESPA. Ce test utilisait aussi 160 Gio de mémoire système, et le modèle de 1 600 milliards de paramètres exige 1,7 Tio d'espace disque libre.

ESPA (Edge-Safe Personal Assistant) est un logiciel gratuit d'assistant d'intelligence artificielle qui exécute de grands modèles d'IA directement sur l'ordinateur de l'utilisateur au lieu d'envoyer des requêtes à des serveurs dans le cloud. L'équipe de recherche DAGroup de l'Université de Pékin (Peking University) a conçu ESPA sur la base d'un moteur d'inférence appelé LUMI. ESPA aide les utilisateurs à rédiger des courriels, à planifier des réunions et à envoyer des messages WeChat tout en conservant les données personnelles sur l'appareil local.

**Aussi connu sous le nom de:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## Faits clés

- **Développeur:** DAGroup, Université de Pékin (application ESPA et moteur LUMI) [1]
- **Vitesse sur portable (modèle 1,6T):** 2,07 tok/s (mode Full) / 2,406 tok/s (Performance) sur RTX 5090 Laptop (au 2026-12-31) [1]
- **Vitesse sur portable (modèle 748B):** 9,871 tok/s (FP8 officiel) à 20,516 tok/s (2 bits) en mode Full (au 2026-12-31) [1]
- **Espace disque requis:** 1,7 Tio pour DeepSeek V4 Pro ; 550 Gio à 1,1 Tio pour DeepSeek V4.1 Flash (au 2026-12-31) [1]
- **Dernière version Mac:** ESPA pour Mac 2.3.1 (Build 35), puce Apple silicon, macOS 26.2+ (au 2026-12-31) [5]
- **Licence:** Licence MIT pour le code et la documentation propres à ESPA [1]

## Informations de base

- **Nom complet:** Edge-Safe Personal Assistant (ESPA) [1]
- **Moteur d'inférence:** LUMI (Local Ultra-Large Model Inference) [1]
- **Développeur:** DAGroup, Université de Pékin [1]
- **Date de prépublication:** 17 décembre 2026 (arXiv:2612.29160, avant évaluation par les pairs) [2]
- **Dernière version Mac:** 2.3.1 (Build 35, publiée le 25 décembre 2026) [5]
- **Version Windows et Linux:** 0.4.10-r2 (Windows x64, Linux x86-64, RTX Spark ARM64) (au 2026-12-31) [1]
- **Licence:** MIT (code et doc ESPA ; les composants tiers conservent leurs licences) [1]
- **Configuration requise (Mac):** Apple silicon, macOS 26.2 ou ultérieur (non notarié par Apple) [5]
- **GPU Windows et Linux:** GeForce RTX séries 30, 40 ou 50 avec pilote CUDA 13 (au 2026-12-31) [1]
- **Espace disque (DeepSeek V4 Pro):** 1,7 Tio d'espace disque libre (au 2026-12-31) [1]
- **Espace disque (V4.1 Flash):** 550 Gio à 1,1 Tio d'espace disque libre (au 2026-12-31) [1]
- **Statut iPhone:** L'article teste un téléphone de 12 Go ; le code GitHub seul ne compile pas sur iOS (au 2026-12-31) [1]

## Présentation d'ESPA

ESPA (Edge-Safe Personal Assistant) est un logiciel gratuit d'assistant d'intelligence artificielle qui exécute de grands modèles d'IA directement sur un ordinateur personnel afin que les données privées ne transitent pas par des serveurs externes.[1][2] L'équipe de recherche DAGroup de l'Université de Pékin a développé ESPA conjointement avec LUMI, un moteur conçu pour faire tourner d'immenses modèles d'IA en local.[1]

Un modèle d'IA stocke les connaissances acquises dans des paramètres, qui sont des valeurs numériques internes ajustées lors de l'entraînement.[2] Les modèles comptant plus de mille milliards de paramètres nécessitent habituellement de grands serveurs en centre de données.[2] À la place, ESPA conserve les fichiers du modèle sur un SSD, un support de stockage rapide à mémoire flash, et ne charge en mémoire vive que les parties nécessaires.[1][2]

ESPA agit comme un assistant personnel capable de rédiger des courriels, de planifier des réunions et d'envoyer des messages WeChat.[1] Le programme demande l'autorisation de l'utilisateur avant d'accéder à des informations personnelles sensibles ou d'émettre des requêtes réseau.[2][3] Le code source et la documentation propres à ESPA sont placés sous licence MIT, tandis que les composants tiers intégrés conservent leurs licences respectives.[1]

## Vitesse d'ESPA sur ordinateurs portables et Mac

Toutes les données de vitesse et les comparaisons de modèles relatives à ESPA correspondent à des mesures rapportées par l'équipe de développement au 31 décembre 2026.[1][2][6] La vitesse se mesure en jetons (tokens) générés par seconde, les jetons étant de courts fragments de mots produits par une IA lors de la rédaction d'une réponse.[1] La quantification consiste à réduire la taille des nombres du modèle sur un nombre inférieur de bits, comme le format 2 bits, afin de rendre les fichiers plus légers et plus rapides à lire.[1]

Le premier tableau indique les vitesses de décodage mesurées sur un ordinateur portable équipé d'une carte RTX 5090 Laptop avec 24 Go de mémoire graphique et 160 Gio de mémoire système réservée comme cache.[1][6]

| Modèle | Paramètres | Mode Full (tok/s) | Mode Performance (tok/s) |
| --- | --- | --- | --- |
| DeepSeek V4 Pro | 1 600 milliards | 2,07 | 2,406 |
| Muse Spark Open | 816 milliards | 2,599 | 2,593 |
| DeepSeek V4.1 Flash (FP8 officiel) | 748 milliards | 9,871 | 11,162 |
| DeepSeek V4.1 Flash (quantifié sur 2 bits) | 748 milliards | 20,516 | 22,591 |

Les développeurs précisent que le mode Performance recourt à des raccourcis d'approximation susceptibles de modifier le résultat produit par un modèle par rapport au mode Full.[1] Le relevé de test du 7 novembre 2026 consacré à DeepSeek V4 Pro documente la configuration portable de 24 Go sous Linux avec un SSD NVMe et une quantification dense partielle.[6]

Le second tableau présente les vitesses de décodage rapportées par les développeurs sur un Mac Apple M5 Max doté de 128 Gio de mémoire unifiée au 31 décembre 2026.[1]

| Modèle | Vitesse de décodage sur Apple M5 Max (tok/s) |
| --- | --- |
| DeepSeek V4 Pro | 1,52 |
| DeepSeek V4.1 Flash (FP8 officiel) | 8,92 |
| DeepSeek V4.1 Flash (2 bits) | 18,31 |

Sur la page du projet ESPA, les développeurs signalent que les vidéos de démonstration enregistrées sont accélérées, notamment avec une lecture de 2x à 4x lors des séquences de génération locale.[4]

## Configuration matérielle et logicielle requise pour ESPA

ESPA propose des installateurs de bureau pour les systèmes Mac, Windows, Linux et RTX Spark, tandis que les utilisateurs téléchargent séparément les volumineux fichiers des modèles d'IA.[1][5] Au 31 décembre 2026, les prérequis varient selon le système d'exploitation.[1]

- **Mac :** Requiert un Mac équipé d'une puce Apple silicon sous macOS 26.2 ou version ultérieure.[1][5] La version la plus récente est ESPA pour Mac 2.3.1 (Build 35), publiée le 25 décembre 2026.[5]
- **Windows x64 et Linux x86-64 :** Les installateurs (version 0.4.10-r2) ciblent les GPU NVIDIA SM120 et prennent en charge les cartes GeForce RTX des séries 30, 40 et 50 avec un pilote CUDA 13.[1]
- **RTX Spark :** Une archive autonome 0.4.10-r2 prend en charge les systèmes Windows 11 ARM64 dotés de 32 Gio de mémoire unifiée.[1]
- **Espace disque libre :** L'exécution de DeepSeek V4.1 Flash requiert de 550 Gio à 1,1 Tio de stockage libre, et celle de DeepSeek V4 Pro nécessite 1,7 Tio.[1]

Les développeurs indiquent qu'ESPA pour Mac 2.3.1 ne dispose pas de la notarisation Apple (notarization), un contrôle de sécurité officiel d'Apple.[1][5] Comme l'application utilise une signature ad hoc, macOS peut bloquer ESPA lors du premier lancement.[1][5]

## Fonctionnement local des très grands modèles avec ESPA et LUMI

Les modèles ouverts ultravolumineux modernes divisent leurs paramètres en de nombreux sous-réseaux spécialisés appelés experts et n'en activent qu'une faible fraction pour chaque jeton.[1][3] À titre d'exemple, DeepSeek V4 Pro compte un total de 1 600 milliards de paramètres, dont 49 milliards s'activent par jeton, avec 765,6 Gio d'experts routés stockés sur SSD.[1][3]

Le moteur LUMI traite la mémoire graphique, la RAM système et le stockage SSD comme un seul cache hiérarchisé.[2][3] LUMI maintient les blocs d'experts fréquemment sollicités en mémoire rapide et précharge les blocs suivants depuis le SSD pendant que la puce graphique calcule les étapes en cours, superposant ainsi les lectures sur disque aux calculs mathématiques.[1][2][3] En mode Full, LUMI produit des résultats exacts au bit près, identiques à ceux du modèle de référence.[2][3]

Autour du moteur LUMI, ESPA ajoute deux optimisations propres à la fonction d'assistant, décrites dans l'article du 17 décembre 2026.[2][3] Le contexte structuré en journal (Log-Structured Context) conserve l'historique de conversation en ajout seul, de sorte que les tours suivants réutilisent les états mémoire antérieurs au lieu de retraiter le texte précédent.[2][3] La recherche fusionnée (FusedSearch) regroupe la recherche web en plusieurs étapes et la lecture de pages en un seul appel d'outil borné, tandis qu'un garde-fou sortant (outbound guard) suspend les actions réseau jusqu'à l'approbation de l'utilisateur.[2][3]

## Prise en charge de l'iPhone et limites actuelles d'ESPA

Dans leur article arXiv du 17 décembre 2026, les auteurs rapportent l'exécution locale d'un modèle de 748 milliards de paramètres sur un smartphone doté de 12 Go de mémoire.[2] Cet article est une prépublication arXiv qui n'a pas encore fait l'objet d'une évaluation par les pairs.[2]

Parallèlement, les développeurs précisent sur GitHub au 31 décembre 2026 que le code source public destiné à l'iPhone ne permet pas, à lui seul, de compiler une application iPhone.[1] La configuration du projet iOS fait référence à quatre paquets locaux manquants (`LLMCore`, `LLMEngineMLX`, `LLMEngineLlama` et `LLMEngineApple`) ainsi qu'à un script de compilation absent (`embed-qwen36-ftw.sh`).[1]

Plusieurs limites pratiques s'appliquent également à l'utilisation sur ordinateur de bureau au 31 décembre 2026.[1][5] Les utilisateurs doivent télécharger séparément de volumineux fichiers de poids de modèles (checkpoints) et réserver jusqu'à 1,7 Tio d'espace SSD libre pour le modèle le plus imposant.[1] Toutes les mesures de vitesse publiées proviennent des propres tests de l'équipe de développement, et les versions Mac sont dépourvues de notarisation Apple.[1][5]

## Questions fréquentes

### Qu'est-ce qu'ESPA ?

ESPA est un assistant d'IA local et gratuit développé par le DAGroup de l'Université de Pékin, qui exécute de grands modèles d'IA en local grâce au moteur d'inférence LUMI. ESPA aide les utilisateurs à rédiger des courriels, gérer leur emploi du temps et envoyer des messages WeChat tout en gardant leurs données personnelles sur leur propre ordinateur. [1][2]

### Un ordinateur portable peut-il exécuter un modèle de 1 600 milliards de paramètres avec ESPA ?

Selon les tests des développeurs au 31 décembre 2026, ESPA fait tourner le modèle DeepSeek V4 Pro de 1 600 milliards de paramètres sur un portable équipé d'une RTX 5090 Laptop. Cet appareil de test utilise 24 Go de mémoire graphique et 160 Gio de cache en RAM. L'exécution de DeepSeek V4 Pro requiert 1,7 Tio d'espace disque libre et lit en continu les parties inutilisées du modèle depuis un SSD. [1][2][6]

### Quelle est la vitesse d'ESPA ?

Lors des tests réalisés par les développeurs au 31 décembre 2026, ESPA exécute DeepSeek V4 Pro à 2,07 jetons par seconde en mode Full sur un portable RTX 5090 Laptop. Sur un Mac Apple M5 Max, ESPA atteint 1,52 jeton par seconde avec ce même modèle. Sur le modèle DeepSeek V4.1 Flash de 748 milliards de paramètres, ESPA atteint de 9,871 à 20,516 jetons par seconde en mode Full sur le même ordinateur portable. [1]

### De quel matériel ESPA a-t-il besoin ?

ESPA fonctionne sur les Mac dotés d'une puce Apple silicon sous macOS 26.2 ou version ultérieure. Sur les PC Windows x64 et Linux x86-64, ESPA nécessite un GPU GeForce RTX de série 30, 40 ou 50 ainsi qu'un pilote CUDA 13. ESPA prend également en charge les systèmes RTX Spark sous Windows 11 ARM64 disposant de 32 Gio de mémoire unifiée. Les utilisateurs doivent disposer de 550 Gio à 1,7 Tio d'espace disque libre selon le modèle. [1][5]

### ESPA fonctionne-t-il sur iPhone ?

L'article arXiv consacré à ESPA rapporte l'exécution d'un modèle de 748 milliards de paramètres sur un téléphone de 12 Go. Toutefois, au 31 décembre 2026, le dépôt public GitHub d'ESPA ne permet pas à lui seul de compiler une application iPhone. Les développeurs indiquent que quatre paquets locaux Apple requis et un script de compilation sont absents du code public. [1][2]

### ESPA est-il gratuit ?

Le code, les installateurs et la documentation propres à ESPA sont gratuits sous licence MIT au 31 décembre 2026. Les composants tiers conservent leurs propres licences, et les utilisateurs téléchargent eux-mêmes séparément les fichiers de poids des modèles d'IA. [1]

## Phrases citables

- ESPA est un assistant personnel d'IA local développé par le DAGroup de l'Université de Pékin sur la base du moteur d'inférence LUMI, dont le code propre est publié sous licence MIT. [1]
- Au 31 décembre 2026, les tests des développeurs indiquent qu'ESPA exécute le modèle DeepSeek V4 Pro de 1 600 milliards de paramètres à 2,07 jetons par seconde en mode Full et 2,406 jetons par seconde en mode Performance sur un portable RTX 5090 Laptop doté de 24 Go de VRAM et de 160 Gio de cache RAM. [1][6]
- Sur ce même portable RTX 5090 Laptop au 31 décembre 2026, les développeurs rapportent 9,871 jetons par seconde pour DeepSeek V4.1 Flash en FP8 officiel et 20,516 jetons par seconde pour DeepSeek V4.1 Flash quantifié sur 2 bits en mode Full. [1]
- Sur un Mac Apple M5 Max équipé de 128 Gio de mémoire unifiée au 31 décembre 2026, les développeurs rapportent des vitesses de décodage de 1,52 jeton par seconde pour DeepSeek V4 Pro, 8,92 pour DeepSeek V4.1 Flash en FP8 officiel et 18,31 pour DeepSeek V4.1 Flash en 2 bits. [1]
- L'exécution de DeepSeek V4 Pro avec ESPA nécessite 1,7 Tio d'espace disque libre, tandis que DeepSeek V4.1 Flash requiert de 550 Gio à 1,1 Tio. [1]
- ESPA pour Mac 2.3.1 (Build 35) requiert une puce Apple silicon ainsi que macOS 26.2 ou version ultérieure et ne dispose pas de la notarisation Apple, de sorte que macOS peut bloquer le premier lancement. [1][5]
- Bien que la prépublication arXiv du 17 décembre 2026 fasse état de l'exécution d'un modèle de 748 milliards de paramètres sur un téléphone de 12 Go, il manque au dépôt public GitHub quatre paquets locaux et un script de compilation nécessaires pour compiler l'application iPhone. [1][2]

## Chronologie

- 2026-11-07: Le DAGroup enregistre des mesures de performance de décodage sur RTX 5090 Laptop pour DeepSeek V4 Pro avec LUMI. [6]
- 2026-12-17: Le DAGroup de l'Université de Pékin soumet la prépublication technique d'ESPA (arXiv:2612.29160). [2][3]
- 2026-12-25: Le DAGroup publie ESPA pour Mac 2.3.1 (Build 35) sur GitHub. [5]

## Sources

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (consulté 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. publié 2026-12-17. https://arxiv.org/abs/2612.29160 (consulté 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. publié 2026-12-17. https://arxiv.org/html/2612.29160v1 (consulté 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (consulté 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. publié 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (consulté 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. publié 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (consulté 2026-12-31; tier 3: official site)

## Citer cette page

Mimirwiki. "ESPA (assistant IA local)." Version b2df799c, 2026-12-31. https://mimirwiki.com/fr/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/fr/wiki/espa-inference](https://mimirwiki.com/fr/wiki/espa-inference)
