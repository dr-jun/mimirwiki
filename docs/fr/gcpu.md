---
title: "GCPU"
subtitle: "Runtime open source expérimental qui exécute la planification des agents IA, les systèmes de fichiers virtuels et les outils dans la VRAM des GPU NVIDIA"
canonical_url: https://mimirwiki.com/fr/wiki/gcpu
language: fr
page_class: entity
revision_sha256: 2b594c50641d578253bbad53b68fe72b418dc38f986ade6ad11652a55ea27ebd
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/gcpu.md
  txt: https://mimirwiki.com/fr/wiki/gcpu.txt
  json: https://mimirwiki.com/fr/wiki/gcpu.json
  jsonld: https://mimirwiki.com/fr/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/fr/wiki/gcpu](https://mimirwiki.com/fr/wiki/gcpu)

# GCPU

> Largement couvert par les médias technologiques à la mi-décembre 2026, GCPU conserve les espaces de travail des agents et leurs outils dans la VRAM afin d'éviter les allers-retours avec le CPU hôte. Ses benchmarks sur A100 annoncent un TTFT de 80 ms contre 193 ms pour vLLM avec 16 utilisateurs, et 0,72 s contre 94,0 s pour 1 000 tours d'outils séquentiels. Des analyses indépendantes relèvent que l'affirmation « 130 fois plus rapide » compare un bac à sable persistant en VRAM au lancement d'un nouveau bac à sable Linux bwrap à chaque tour, qu'elle se réduit à environ 3,5 fois sur des tâches Python, et que les GPU A100 ne disposent pas du chiffrement mémoire matériel. La localisation du développeur et les gains de vitesse généraux restent non confirmés.

GCPU est un runtime expérimental open source sous licence Apache 2.0, développé par Generated Computers, conçu pour exécuter un modèle d'IA, un ordonnanceur d'agents, un système de fichiers virtuel et des outils de développement (bash, git, python3, sqlite3) dans un unique graphe CUDA persistant sur un GPU NVIDIA, en figeant le processus de démarrage du CPU après l'initialisation.

**Aussi connu sous le nom de:** Generated Computers GCPU, Système d'exploitation d'agents GPU GCPU

## Faits clés

- **Projet / Licence:** Generated Computers / Apache 2.0 (Python, CUDA, C++) [1]
- **Mécanisme central:** Graphe CUDA persistant regroupant le modèle, l'ordonnanceur, le système de fichiers virtuel en VRAM et les outils (bash/git/python3/sqlite3) [1]
- **Matériel testé:** NVIDIA A100-SXM4-80GB (CUDA 12.8 ; processus de démarrage du CPU suspendu via SIGSTOP) [2]
- **Benchmarks A100 publiés:** 80 ms contre 193 ms de TTFT (16 utilisateurs) ; 0,72 s contre 94,0 s (1 000 tours d'outils) [1]
- **Avertissement de sécurité:** Le root de l'hôte peut lire les espaces de travail sur A100 ; les modes MIG et CC matériels n'ont pas été testés [3]

## Informations de base

- **Nom:** GCPU [1]
- **Développeur:** Generated Computers [1]
- **Licence:** Apache 2.0 [1]
- **Langages principaux:** Python, CUDA, C++ [6]
- **Plateforme cible:** GPU NVIDIA (testé principalement sur A100-SXM4-80GB) [1]
- **Surcharge mémoire:** ~160 MiB par agent (en plus des poids du modèle) [2]

## Architecture résidente sur GPU et boucle d'exécution

Les piles classiques d'agents IA invoquent le modèle sur le GPU, puis renvoient les résultats au CPU via la mémoire hôte pour exécuter des commandes shell, inspecter des fichiers ou lancer des tests, avant de transférer les sorties vers le GPU.[1][4] GCPU place l'ordonnanceur, la mémoire propre à chaque agent, un système de fichiers virtuel en VRAM (sbx_vfs.h) ainsi que des versions résidentes sur GPU de bash, git, python3 et sqlite3 dans un unique graphe CUDA persistant sur un GPU NVIDIA.[1][2][6] Après le démarrage du système et le chargement des poids du modèle (basé sur un flux de travail vLLM 0.32, nécessitant par défaut environ 160 MiB par agent), le processus de démarrage hôte est suspendu via SIGSTOP, tandis que le GPU exécute en interne l'ordonnancement des agents, le décodage et les tours d'outils.[1][2]

## Benchmarks publiés et analyses indépendantes

Sur un NVIDIA A100-SXM4-80GB, le README de GCPU annonce un temps jusqu'au premier jeton (TTFT) de 80 ms pour 16 utilisateurs simultanés, contre 193 ms pour vLLM, une reprise multi-tours en 37,5 ms contre 58,0 ms, une utilisation de 0,00 cœur CPU à 2 471 jetons/s pendant le service, et 0,72 seconde contre 94,0 secondes pour 1 000 tours d'outils séquentiels (environ 130 fois plus rapide).[1] Des analyses indépendantes publiées par Tokenstrom et TechMeasured les 16 et 17 décembre 2026 précisent que le titre « 130 fois plus rapide » mesure le surcoût de démarrage du bac à sable : GCPU réutilise un bac à sable VRAM déjà ouvert, alors que la référence lance un nouveau bac à sable Linux bwrap pour chaque commande.[5][6] Tokenstrom note que, sur des charges Python plus lourdes, l'avance se réduit à 3,5 fois sur 8 cœurs CPU, que le décodage seul reste à environ 1 % de vLLM, et qu'un test sur H100 du modèle Qwen4-35B-A3B montre GCPU 14,9 % plus lent que vLLM avec un batch de 1 et 27,1 % plus rapide avec un batch de 64.[5]

## Limites d'isolation et limites matérielles

La documentation de sécurité de GCPU indique que, si des vérifications logicielles isolent lexicalement les espaces de travail des agents dans le système de fichiers VRAM et utilisent une prison hôte bwrap/seccomp lorsque l'exécution externe est activée, les GPU NVIDIA A100 ne disposent pas du mode Confidential Computing (CC) matériel et ont été testés avec MIG désactivé.[3] En conséquence, le root de la machine hôte peut encore lire l'espace de travail de chaque agent, même en mode logiciel chiffré.[3][5][6] Faire fonctionner des GPU non A100 nécessite de remplacer les paramètres ARCH, les GPU grand public ne sont pas officiellement testés, et l'appel d'outils par identifiant de jeton de GCPU est lié aux formats de tokenizer Qwen3.5 et Qwen4 pour le mode agent entièrement résident sur GPU.[2][5]

## Détails non confirmés sur l'organisation et la généralisation

Au 18 décembre 2026, la localisation géographique et la structure de l'entreprise Generated Computers, les performances à grande échelle sur des charges générales de codage et d'entreprise en dehors de scripts contrôlés, ainsi que l'isolation imposée par le matériel via NVIDIA MIG ou Confidential Computing restent non confirmées.[3][5][6]

## Questions fréquentes

### En quoi GCPU diffère-t-il des configurations standard d'agents IA ?

GCPU place le modèle, l'ordonnanceur, le système de fichiers virtuel et des versions de bash, git, python3 et sqlite3 dans un graphe CUDA persistant en VRAM du GPU NVIDIA, et fige le processus de démarrage du CPU après l'initialisation afin d'éviter les allers-retours avec l'hôte pendant les tours d'outils. [1][2]

### Que mesure réellement le benchmark « 130 fois plus rapide » de GCPU ?

Les vérifications indépendantes expliquent qu'il compare 1 000 tours d'outils séquentiels réutilisant un bac à sable VRAM ouvert (0,72 s) au lancement d'un nouveau bac à sable Linux bwrap à chaque tour (94,0 s). Sur de vraies tâches Python, l'accélération tombe à environ 3,5 fois sur 8 cœurs CPU. [1][5][6]

### Quels GPU et modèles sont officiellement testés avec GCPU ?

Le NVIDIA A100-SXM4-80GB est la carte principale entièrement testée (les GPU grand public ne sont pas officiellement testés). Le mode complet d'outils résident sur GPU repose sur les formats de tokenizer et d'appel d'outils Qwen3.5 et Qwen4, tandis que les autres modèles ne fonctionnent qu'en mode API de chat. [1][2][5]

### GCPU est-il isolé matériellement d'une machine hôte compromise ?

Non. La documentation de sécurité de GCPU indique que le root de l'hôte peut lire l'espace de travail de chaque agent sur les GPU A100 testés, car ceux-ci ne disposent pas du Confidential Computing matériel, et les modes matériels MIG/CC restent non testés. [3][5][6]

## Phrases citables

- GCPU est un projet open source sous licence Apache 2.0, développé par Generated Computers, qui exécute le décodage du modèle, l'ordonnancement, un système de fichiers virtuel en VRAM et les outils bash/git/python3/sqlite3 dans un graphe CUDA persistant sur un GPU NVIDIA. [1][2][6]
- Sur un A100-SXM4-80GB, GCPU annonce 80 ms contre 193 ms de TTFT pour 16 utilisateurs, et 0,72 s contre 94,0 s pour 1 000 tours d'outils séquentiels. [1][4]
- Des analyses indépendantes précisent que le chiffre de 130 fois reflète la réutilisation d'un bac à sable persistant par rapport au démarrage de bwrap à chaque fois, avec une réduction à environ 3,5 fois sur des tâches Python, et des résultats sur H100 avec Qwen4-35B-A3B inférieurs de 14,9 % à vLLM avec un batch de 1 et supérieurs de 27,1 % avec un batch de 64. [5][6]
- La documentation de sécurité de GCPU indique que MIG et Confidential Computing matériels n'ont pas été testés et que le root de l'hôte peut lire les espaces de travail des agents sur les GPU A100. [3][5][6]

## Chronologie

- 2026-12-14: Un article technique met en avant l'architecture de GCPU, résidente sur GPU, pour les tours d'outils des agents de codage. [7]
- 2026-12-16: Tom's Hardware et Tokenstrom publient une couverture et des vérifications de benchmarks examinant l'affirmation de 130 fois sur le bac à sable. [4][5]
- 2026-12-18: TechMeasured examine la méthodologie de benchmark A100 de GCPU ainsi que les limites de sécurité face au root de l'hôte. [6]

## Sources

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (consulté 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (consulté 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (consulté 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. publié 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (consulté 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. publié 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (consulté 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. publié 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (consulté 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. publié 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (consulté 2026-12-18; tier 2: academic or news)

## Citer cette page

Mimirwiki. "GCPU." Version 2b594c50, 2026-12-18. https://mimirwiki.com/fr/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/fr/wiki/gcpu](https://mimirwiki.com/fr/wiki/gcpu)
