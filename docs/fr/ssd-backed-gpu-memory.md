---
title: "Mémoire GPU adossée à des SSD"
subtitle: "Comment les serveurs d'IA permettent aux GPU de lire les données directement depuis des SSD lorsque la mémoire rapide vient à manquer"
canonical_url: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
language: fr
page_class: concept
revision_sha256: 4bc6afe2b028cc05e830f0791e50477c2db19dcb8c5b02b038b94dc163b6357e
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory)

# Mémoire GPU adossée à des SSD

> La mémoire GPU adossée à des SSD permet aux GPU des serveurs d'IA de lire les données directement depuis des SSD lorsque leur mémoire rapide (HBM) manque d'espace, sans la remplacer. Le logiciel SCADA de NVIDIA permet à un GPU de récupérer uniquement les données nécessaires par blocs de 512 octets, sans faire transiter chaque requête par le processeur central (CPU). En novembre 2026, Kioxia et NVIDIA ont illustré ce concept avec 144 SSD totalisant environ 1,1 pétaoctet. Le SSD GP1 de Kioxia, conçu pour cet usage, est en phase de test auprès de partenaires sélectionnés, et des échantillons d'évaluation du modèle plus rapide GP2 sont prévus d'ici fin 2027. Aucune date de lancement commercial n'a été annoncée.

La mémoire GPU adossée à des SSD (SSD-backed GPU memory) est une méthode permettant aux processeurs graphiques (GPU) des serveurs d'IA de lire des données directement depuis des disques à semi-conducteurs (SSD) lorsque leur propre mémoire rapide s'épuise. Cette mémoire rapide, appelée mémoire à large bande passante (HBM, pour high-bandwidth memory), est placée juste à côté du GPU. Ce procédé ne supprime pas la mémoire HBM, mais élargit le volume de données accessible par un GPU. Kioxia et NVIDIA en ont fait la démonstration en novembre 2026 avec une baie de serveurs regroupant 144 SSD, soit environ 1,1 pétaoctet.

**Aussi connu sous le nom de:** Extension de mémoire GPU adossée à des SSD (SSD-backed GPU Memory Expansion), Extension de la mémoire GPU par SSD, Mémoire GPU étendue sur SSD

## Faits clés

- **Rôle dans les serveurs d'IA:** Étend la mémoire GPU utilisable grâce aux SSD ; ne remplace pas la mémoire HBM (au 2026-12-28) [4]
- **Logiciel NVIDIA:** SCADA (Scaled Accelerated Data Access), lectures fines par blocs de 512 octets (au 2026-12-28) [2]
- **Démonstration en baie de nov. 2026:** 144 SSD Kioxia XD8 de 7,68 To (1 105,92 To calculés, environ 1,1 Po) sur une baie GB200 NVL72 (au 2026-11-25) [2]
- **Participants à Storage-Next:** Plus de 40 entreprises des secteurs du stockage, de la mémoire flash et des contrôleurs (au 2026-08-19) [7]
- **Feuille de route des SSD dédiés:** Kioxia GP1 en test chez des partenaires sélectionnés ; échantillons d'évaluation du GP2 d'ici fin 2027 (au 2026-11-27) [4]

## Informations de base

- **Concept:** Mémoire GPU adossée à des SSD (SSD-backed GPU memory) [2]
- **Mémoire principale complétée:** Mémoire à large bande passante (HBM) [2]
- **Cadriciel principal:** NVIDIA SCADA (Scaled Accelerated Data Access) [2]
- **Initiative industrielle:** NVIDIA Storage-Next (plus de 40 participants en août 2026) (au 2026-08-19) [7]
- **Taille des blocs de lecture:** 512 octets (contre 4 Ko pour les lectures NVMe habituelles) [6]
- **Capacité de la démo de nov. 2026:** 144 SSD de 7,68 To (environ 1,1 Po bruts ; 1 105,92 To calculés) (au 2026-11-25) [2]
- **Exemples de SSD dédiés:** Kioxia GP1 (jusqu'à 10 millions d'IOPS), GP2 (> 18 millions d'IOPS) (au 2026-11-27) [4]
- **Statut commercial:** Preuve de concept et tests partenaires ; aucune date de lancement annoncée (au 2026-12-28) [4]

## Qu'est-ce que la mémoire GPU adossée à des SSD et pourquoi les serveurs d'IA en ont besoin

Avec la mémoire GPU adossée à des SSD, un serveur d'IA conserve de vastes ensembles de données sur des disques à semi-conducteurs (SSD), et ses GPU lisent directement sur ces supports les petits fragments dont ils ont besoin.[1][2] Les accélérateurs d'IA modernes s'appuient sur la **mémoire à large bande passante (HBM)**, composée de puces mémoire très rapides empilées juste à côté du GPU comme la prochaine génération [HBM4E](https://mimirwiki.com/fr/wiki/hbm4e), tandis que les grands serveurs stockent des téraoctets de données sur des supports plus lents à base de [mémoire flash NAND 3D](https://mimirwiki.com/fr/wiki/3d-nand-flash).[2][4]

À mesure que les modèles d'IA traitent des entrées plus longues et interrogent d'immenses bases de connaissances, la taille des jeux de données dépasse souvent la capacité de la mémoire HBM ou de la mémoire vive (DRAM) du système.[2][7] Travailler uniquement au sein de la mémoire HBM oblige les logiciels à découper les tâches en lots plus restreints et à transférer sans cesse les données entre la mémoire rapide et le stockage plus lent.[2] Selon TrendForce citant Nikkei, la mémoire GPU adossée à des SSD permet aux SSD de prendre en charge une partie de ce besoin de capacité sans éliminer la mémoire HBM, car celle-ci demeure nettement plus rapide que le stockage flash.[4]

## Fonctionnement de NVIDIA SCADA comparé à GPUDirect Storage

Les serveurs classiques font transiter les requêtes de stockage du GPU par le processeur central (CPU), le système de fichiers du système d'exploitation et la mémoire du CPU avant d'atteindre un SSD.[7][8] [NVIDIA](https://mimirwiki.com/fr/wiki/nvidia) emploie deux approches logicielles apparentées pour raccourcir ce chemin : **GPUDirect Storage (GDS)** et **SCADA (Scaled Accelerated Data Access)**, officiellement présenté lors de la conférence Future of Memory and Storage (FMS 2026) en août 2026 parallèlement au passage en code ouvert de `cuFile`.[7][8]

| Caractéristique | GPUDirect Storage (GDS) | NVIDIA SCADA | Source |
| --- | --- | --- | --- |
| Chemin de données | Voie d'accès direct à la mémoire entre le stockage et la mémoire GPU, contournant la mémoire tampon intermédiaire du CPU | Permet au GPU d'initier et de gérer directement les lectures sur le stockage sans faire passer chaque requête par le CPU et le système de fichiers | [7][8] |
| Granularité de lecture | Transferts d'entrées-sorties standards par fichiers et par blocs | Lectures fines de 512 octets permettant aux GPU de ne récupérer que les tranches nécessaires | [2][6][8] |
| Objectif principal | Désengorger la bande passante et réduire la charge du CPU lors des transferts de stockage | Permettre aux GPU d'accéder aux données sur SSD avec des taux élevés de lecture aléatoire, comme une mémoire étendue | [2][7][8] |

La lecture par unités de **512 octets** est déterminante, car les SSD NVMe standards des centres de données lisent habituellement par blocs de 4 kilooctets, ce qui gaspille la bande passante du bus lorsqu'une tâche d'IA ne requiert qu'une recherche minuscule.[6] Lors du salon FMS 2026, Micron a effectué une démonstration de SCADA reliant 44 SSD Micron 9650 PCIe 6.0 (le PCIe étant la voie de communication à haut débit interne à un serveur) à trois GPU NVIDIA H100 via trois commutateurs Broadcom, atteignant environ 230 millions d'**IOPS** (opérations d'entrée-sortie par seconde, mesure du nombre de petites lectures traitées chaque seconde par un support) en lecture aléatoire de 512 octets sur un seul serveur.[7]

## Démonstration à l'échelle d'une baie par Kioxia et NVIDIA en novembre 2026

Les 25 et 26 novembre 2026, Kioxia et NVIDIA ont annoncé une démonstration de preuve de concept à l'échelle d'une baie associant le logiciel NVIDIA SCADA à des SSD NVMe Kioxia de la gamme XD8 sur une baie **NVIDIA GB200 NVL72** (qui relie 36 CPU Grace et 72 GPU Blackwell répartis sur 18 nœuds de serveurs).[1][2][3]

| Élément | Spécification de la démonstration | Source |
| --- | --- | --- |
| Plateforme serveur | Baie NVIDIA GB200 NVL72 (18 nœuds de serveurs, 72 GPU Blackwell) | [2][3] |
| Matériel SSD | 144 SSD NVMe E1.S Kioxia gamme XD8 de 7,68 To (8 par nœud) | [2] |
| Capacité SSD brute (baie) | Environ 1,1 Po annoncé (1 105,92 To calculés à partir de 144 x 7,68 To) | [2] |
| Capacité SSD brute (par nœud) | Annoncée à près de 60 To (61,44 To calculés à partir de 8 x 7,68 To) | [2] |
| Logiciel et unité d'accès | Logiciel NVIDIA SCADA, lectures de 512 octets | [2] |
| Échelle cible illustrée | Potentiel de prise en charge de 2 000 milliards de vecteurs de 512 octets sur l'ensemble de l'architecture | [1][2] |

Les deux entreprises ont présenté ces travaux comme une démonstration de preuve de concept illustrant un potentiel technique, précisant qu'elles poursuivaient l'évaluation de la faisabilité technique et des performances de SCADA ainsi que de l'architecture Storage-Next.[1][2] Le chiffre de 2 000 milliards de vecteurs correspond à une échelle de capacité que l'architecture pourrait accueillir plutôt qu'à une mesure achevée de vitesse de requête ; TrendForce a relevé que Kioxia n'avait publié ni capacité utilisable par GPU, ni latence de recherche, ni mesures de débit, ni calendrier de commercialisation.[2][4]

## Charges de travail d'IA adaptées à la mémoire GPU adossée à des SSD

La mémoire GPU adossée à des SSD cible les charges de travail d'inférence d'IA à forte intensité de données, qui génèrent d'immenses quantités de petites recherches aléatoires au sein de jeux de données trop volumineux pour la seule mémoire HBM.[2][6][7]

- **Bases de données vectorielles** : les systèmes de recherche par IA enregistrent le sens des textes ou des images sous forme de **vecteurs** (listes de nombres) et extraient les éléments correspondants lors de la génération augmentée par récupération ; Kioxia et NVIDIA ont cité les bases comptant plusieurs milliers de milliards de vecteurs comme cible principale.[1][2][7]
- **Réseaux de neurones graphiques (GNN)** : les modèles d'IA qui analysent des relations représentées par des points reliés par des lignes doivent parcourir de vastes ensembles de données chaînées susceptibles de dépasser la mémoire GPU.[1][2]
- **Cache KV pour l'IA à long contexte et agentique** : au cours d'une conversation, un modèle d'IA conserve des valeurs de calcul intermédiaires appelées **cache clé-valeur (KV)** afin de ne pas recalculer les mots précédents ; à mesure que les fenêtres de contexte atteignent des millions de jetons et que de nombreux agents d'IA s'exécutent simultanément, le cache KV déborde de la mémoire HBM et de la DRAM vers des niveaux de mémoire flash à haute endurance tels que la solution Context Memory Storage (CMX) de NVIDIA et les SSD CM9 de Kioxia.[5][6][7]

## Initiative Storage-Next et SSD dédiés à l'accès par GPU

Pour concevoir des supports optimisés pour les petites lectures initiées par les GPU plutôt que pour le stockage serveur conventionnel, NVIDIA pilote la collaboration **Storage-Next**, qui réunissait en août 2026 plus de 40 fournisseurs de systèmes de stockage, de mémoire flash et de contrôleurs, dont DDN, Kioxia et Micron.[5][7] Les développements connexes de SSD d'entreprise menés par Kioxia sont également présentés dans l'article [Kioxia Leo SSD](https://mimirwiki.com/fr/wiki/kioxia-leo-ssd).

- **Annonce de la gamme Kioxia GP (16 mars 2026)** : Kioxia a annoncé sa gamme Super High IOPS GP fondée sur la mémoire de classe stockage XL-FLASH pour des lectures de 512 octets initiées par GPU, en indiquant au lancement que des échantillons d'évaluation parviendraient à des clients sélectionnés d'ici fin 2026.[5]
- **GP1 (août 2026)** : dévoilé au salon FMS 2026 et doté de mémoire XL-FLASH de deuxième génération ainsi que d'une interface PCIe 6.0, le GP1 délivre jusqu'à 10 millions d'IOPS en lecture aléatoire par SSD.[7] TrendForce a rapporté en novembre 2026 que Kioxia avait commencé à fournir des prototypes GP1 à certains partenaires pour des tests de preuve de concept.[4]
- **GP2 (26 novembre 2026)** : exploitant la mémoire XL-FLASH de troisième génération, le GP2 dépasse 18 millions d'IOPS en lecture aléatoire, soit près du double du GP1, avec des échantillons d'évaluation prévus pour des clients sélectionnés d'ici fin 2027.[4]
- **Objectif 2028** : TrendForce a indiqué que Kioxia visait jusqu'à 100 millions d'IOPS en lecture aléatoire en 2028 avec un SSD de nouvelle génération de la gamme GP associant PCIe 7.0, mémoire XL-FLASH de troisième génération et un contrôleur amélioré.[4]
- **CM9 pour le cache KV** : parallèlement à la gamme GP, Kioxia a présenté le SSD PCIe 5.0 CM9 (25,6 To, certifié pour 3 écritures complètes du disque par jour) destiné au stockage du cache KV, dont l'expédition des échantillons devait débuter au troisième trimestre 2026.[5][6]

## Questions fréquentes

### Qu'est-ce que la mémoire GPU adossée à des SSD ?

C'est une méthode permettant aux GPU des serveurs d'IA de lire des données directement sur des disques à semi-conducteurs (SSD), par fragments aussi réduits que 512 octets, lorsque leur propre mémoire rapide (HBM) est saturée. Elle est développée pour l'interrogation de très grandes bases de données vectorielles, les réseaux de neurones graphiques et le stockage du cache KV utilisé par les modèles d'IA lors de longues conversations. [1][2][6]

### La mémoire GPU adossée à des SSD remplace-t-elle la mémoire HBM ?

Non. La mémoire HBM demeure placée à côté du GPU et continue de traiter les opérations les plus rapides, tandis que les SSD accueillent les vastes ensembles de données qui ne tiennent pas dans la mémoire HBM. [2][4]

### Qu'est-ce que NVIDIA SCADA ?

NVIDIA SCADA (Scaled Accelerated Data Access) est un cadriciel présenté en août 2026 qui permet aux GPU d'initier et de gérer directement des lectures fines de 512 octets sur des SSD NVMe sans faire transiter chaque requête par un CPU et un système de fichiers. Bien qu'il porte le même acronyme, il n'a aucun lien avec les systèmes industriels de contrôle et d'acquisition de données SCADA. [2][7]

### En quoi NVIDIA SCADA diffère-t-il de GPUDirect Storage ?

GPUDirect Storage établit un chemin de données direct entre le stockage et la mémoire GPU afin que les transferts évitent un passage temporaire par la mémoire du CPU. SCADA va plus loin en laissant le GPU initier et gérer directement de minuscules lectures de 512 octets sur le stockage, contournant ainsi le traitement de chaque requête par le CPU et le système de fichiers. [7][8]

### Qu'ont démontré Kioxia et NVIDIA avec la mémoire GPU adossée à des SSD ?

En novembre 2026, Kioxia et NVIDIA ont présenté une preuve de concept associant une baie NVIDIA GB200 NVL72 (18 nœuds de serveurs) à 144 SSD Kioxia XD8 de 7,68 To (environ 1,1 pétaoctet brut, soit 1 105,92 To calculés) et au logiciel SCADA. La démonstration a mis en évidence la capacité potentielle de prendre en charge 2 000 milliards de vecteurs de 512 octets, tandis que les deux entreprises poursuivent l'évaluation de la faisabilité et des performances. [1][2][4]

### Quand les SSD conçus pour la mémoire GPU adossée à des SSD seront-ils disponibles ?

En novembre 2026, Kioxia avait déjà commencé à fournir des prototypes GP1 (jusqu'à 10 millions d'IOPS) à des partenaires sélectionnés pour des tests, et prévoit de livrer des échantillons d'évaluation du GP2 (plus de 18 millions d'IOPS) à certains clients d'ici fin 2027. Un modèle de nouvelle génération de la gamme GP visant 100 millions d'IOPS est prévu pour 2028, et aucune date de commercialisation générale n'a été publiée. [4][5][7]

## Phrases citables

- La mémoire GPU adossée à des SSD permet aux GPU des serveurs d'IA de lire des données directement sur des SSD NVMe par tranches de 512 octets afin d'étendre la capacité mémoire effective sans supprimer la mémoire HBM. [2][4]
- NVIDIA a officiellement présenté SCADA (Scaled Accelerated Data Access) lors du salon FMS 2026 en août 2026 pour permettre aux GPU d'initier et de gérer directement les lectures sur le stockage sans faire passer chaque requête par un CPU et un système de fichiers. [7]
- Dans le cadre d'une preuve de concept en novembre 2026, Kioxia et NVIDIA ont équipé une baie NVIDIA GB200 NVL72 (18 nœuds de serveurs) de 144 SSD Kioxia XD8 de 7,68 To, offrant environ 1,1 Po de capacité brute (1 105,92 To calculés) et illustrant le potentiel de prise en charge de 2 000 milliards de vecteurs de 512 octets. [1][2]
- Lors du salon FMS 2026, Micron a exécuté NVIDIA SCADA sur 44 SSD Micron 9650 PCIe 6.0 et trois GPU NVIDIA H100 pour atteindre environ 230 millions d'IOPS en lecture aléatoire de 512 octets à partir d'un seul serveur. [7]
- L'initiative Storage-Next de NVIDIA dédiée aux SSD à accès direct par GPU regroupait en août 2026 plus de 40 entreprises des secteurs du stockage, de la mémoire flash et des contrôleurs. [7]
- Kioxia a dévoilé le SSD PCIe 6.0 GP1 (jusqu'à 10 millions d'IOPS en lecture aléatoire) en août 2026 ainsi que le SSD GP2 (plus de 18 millions d'IOPS, échantillons d'évaluation prévus d'ici fin 2027) le 26 novembre 2026. [4][7]
- TrendForce a rapporté que Kioxia visait jusqu'à 100 millions d'IOPS en lecture aléatoire en 2028 avec un SSD PCIe 7.0 de la gamme GP et que le test en baie de Kioxia et NVIDIA demeurait au stade de la validation technique, sans publication de mesures de latence ni de date de commercialisation. [4]

## Chronologie

- 2026-03-16: Kioxia annonce les SSD Super High IOPS de la gamme GP pour les charges de travail d'IA à lectures de 512 octets initiées par GPU dans le cadre de NVIDIA Storage-Next, en visant de premiers échantillons d'évaluation d'ici fin 2026. [5]
- 2026-08: Au salon FMS 2026, NVIDIA présente SCADA et porte Storage-Next à plus de 40 participants, Kioxia dévoile le SSD GP1 à 10 millions d'IOPS et Micron réalise une démonstration atteignant environ 230 millions d'IOPS en blocs de 512 octets sur un seul serveur. [7]
- 2026-11-25: Kioxia et NVIDIA annoncent une preuve de concept sur baie GB200 NVL72 équipée de 144 SSD XD8 (environ 1,1 Po) illustrant le potentiel de prise en charge de 2 000 milliards de vecteurs. [1][2]
- 2026-11-26: Kioxia dévoile le SSD GP2 délivrant plus de 18 millions d'IOPS en lecture aléatoire, avec des échantillons d'évaluation destinés à des clients sélectionnés prévus d'ici fin 2027. [4]

## Sources

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. Kioxia Corporation. publié 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (consulté 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. Kioxia America. publié 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (consulté 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (consulté 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. publié 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (consulté 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. Kioxia America. publié 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (consulté 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. ServeTheHome. publié 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (consulté 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. NAND Research. publié 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (consulté 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. NVIDIA. publié 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (consulté 2026-12-28; tier 3: official site)

## Citer cette page

Mimirwiki. "Mémoire GPU adossée à des SSD." Version 4bc6afe2, 2026-12-28. https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory)
