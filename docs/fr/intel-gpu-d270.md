---
title: "Intel GPU D270 (Crescent Island)"
subtitle: "GPU de centre de données Xe3P d'Intel conçu sous la forme d'une carte PCIe refroidie par air de 350 W pour l'inférence d'IA"
canonical_url: https://mimirwiki.com/fr/wiki/intel-gpu-d270
language: fr
page_class: entity
revision_sha256: e99816767b5306acae112cc9dbb973859289d4593e70b1133d2fe6d7a174e7cc
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/fr/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/fr/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/fr/wiki/intel-gpu-d270.jsonld
translations:
  en: https://mimirwiki.com/wiki/intel-gpu-d270
  ko: https://mimirwiki.com/ko/wiki/intel-gpu-d270
  ja: https://mimirwiki.com/ja/wiki/intel-gpu-d270
  zh: https://mimirwiki.com/zh/wiki/intel-gpu-d270
  es: https://mimirwiki.com/es/wiki/intel-gpu-d270
  de: https://mimirwiki.com/de/wiki/intel-gpu-d270
  pt: https://mimirwiki.com/pt/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  it: https://mimirwiki.com/it/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/fr/wiki/intel-gpu-d270](https://mimirwiki.com/fr/wiki/intel-gpu-d270)

# Intel GPU D270 (Crescent Island)

> L'Intel GPU D270 est le modèle phare de la gamme d'inférence GPU D-Series d'Intel, dévoilé sous le nom de Crescent Island le 14 octobre 2025 et nommé officiellement à l'OCP Global Summit le 12 octobre 2026. Il réunit 32 cœurs Xe3P (256 moteurs vectoriels et 256 moteurs XMX), jusqu'à 1,3 PFLOPS de calcul FP8 de crête et une enveloppe PCIe 5.0 x16 refroidie par air de 350 W. La carte d'Intel embarque 160 Go de mémoire LPDDR5X, et jusqu'à 480 Go via les partenaires ODM. L'échantillonnage client a débuté en octobre 2026 (cible du second semestre 2026), avec une disponibilité générale prévue en 2027 et un tarif non communiqué. Lors des mesures préliminaires d'Intel sur une carte de préproduction le 12 décembre 2026 (Qwen4-35B-A3B, MXFP4, TP1), vLLM et SGLang ont approché 1 000 jetons générés/s sous 8 ms de TPOT moyen et dépassé 2 000 jetons/s sous 30 ms.

L'Intel GPU D270 (anciennement connu sous le nom de code Crescent Island) est un processeur graphique de centre de données développé par Intel pour l'inférence en intelligence artificielle plutôt que pour le rendu graphique 3D. Reposant sur la microarchitecture Xe3P au format carte PCIe 5.0 x16 refroidie par air de 350 W, il est équipé de 160 Go de mémoire LPDDR5X sur la carte d'Intel et jusqu'à 480 Go dans les configurations partenaires et ODM.

**Aussi connu sous le nom de:** Crescent Island, Intel GPU D-Series, D270

## Faits clés

- **Architecture:** Intel Xe3P (32 cœurs : 256 moteurs vectoriels, 256 moteurs XMX) [4]
- **Configuration mémoire:** 160 Go de LPDDR5X (carte Intel) ; jusqu'à 480 Go (partenaires ODM) [4]
- **Format / TDP:** Carte PCIe 5.0 x16 refroidie par air de 350 W [4]
- **Échantillonnage / Disponibilité:** Échantillonnage débuté en oct. 2026 (S2 2026) ; disponibilité générale prévue en 2027 [4]
- **Prix / Tests tiers:** Prix et tests indépendants non communiqués en déc. 2026 [4]

## Informations de base

- **Nom du produit:** Intel GPU D270 (GPU D-Series) [4]
- **Nom de code:** Crescent Island [2]
- **Fabricant:** Intel Corporation [2]
- **Microarchitecture:** Xe3P (dédiée à l'inférence, sans blocs 3D, ray tracing ni affichage) [4]
- **Spécifications de calcul (Intel):** 32 cœurs Xe3P, 32 Mo de L2, 1,3 PFLOPS FP8 de crête, FP4-FP64 [4]
- **Mémoire:** 160 Go de LPDDR5X (carte Intel) ; jusqu'à 480 Go (cartes ODM/partenaires) [4]
- **Bande passante annoncée (Intel):** 1,5 To/s [4]
- **Enveloppe thermique / Bus:** 350 W, refroidissement par air, PCIe 5.0 x16 [4]
- **Bloc multimédia:** 4 encodeurs et 4 décodeurs [4]
- **Échantillonnage client:** Débuté en octobre 2026 (cible S2 2026) [4]

## Historique des annonces et positionnement dédié à l'inférence

Intel a dévoilé le GPU de centre de données sous le nom de code Crescent Island le 14 octobre 2025 lors de l'OCP Global Summit, en le positionnant comme un accélérateur d'inférence optimisé en consommation et en coût pour les serveurs d'entreprise standards refroidis par air.[2][5] En juin, lors du Computex 2026, la couverture médiatique a mis en avant la conception PCIe refroidie par air de 350 W d'Intel ainsi que des configurations partenaires allant jusqu'à 480 Go de LPDDR5X.[6] En août 2026, à l'occasion de la conférence Hot Chips 2026, les architectes d'Intel ont détaillé l'orientation de Crescent Island sur le ratio jetons par watt, la grande capacité mémoire et les logiciels ouverts pour l'inférence d'IA agentique.[3]

Le 12 octobre 2026, lors de l'OCP Global Summit, Intel a officiellement baptisé la gamme Intel GPU D-Series, menée par le D270, et confirmé le lancement de l'échantillonnage auprès des clients.[4] Intel vise une disponibilité générale en 2027, bien que les dates exactes de commercialisation et les tarifs restent non divulgués.[4][6]

## Architecture et caractéristiques matérielles annoncées

Selon les informations communiquées par Intel et rapportées par Jon Peddie Research, le D270 est la première puce reposant sur Xe3P, un dérivé de Xe3 optimisé pour l'inférence.[4] Intel a supprimé le matériel de ray tracing, les unités graphiques 3D et les pipelines d'affichage afin de consacrer la surface de la puce au calcul matriciel et vectoriel.[4]

| Caractéristique | Valeur annoncée | Notes |
| --- | --- | --- |
| Cœurs | 32 cœurs Xe3P | 8 moteurs vectoriels + 8 moteurs matriciels XMX par cœur (256 de chaque)[4] |
| Profondeur systolique XMX | Profondeur de 16 | Contre une profondeur de 4 sur Xe3[4] |
| Cache | 32 Mo de cache L2 unifié | Fichier de registres de 1 Mo et 512 Ko de L1 par cœur[4] |
| Calcul FP8 de crête | 1,3 PFLOPS | Prise en charge des types de données de FP4 à FP64[4][6] |
| Mémoire (carte Intel) | 160 Go de LPDDR5X | Jusqu'à 480 Go sur les versions ODM/partenaires[4] |
| Bande passante mémoire (Intel) | 1,5 To/s | Caractéristique communiquée par l'entreprise[4] |
| Bloc multimédia | 4 encodeurs / 4 décodeurs | Prise en charge vidéo pour les pipelines multimodaux[4] |
| Puissance / Format | 350 W, refroidissement par air | Carte PCIe 5.0 x16[4] |

Intel indique qu'une seule carte peut exécuter des modèles comptant jusqu'à 300 milliards de paramètres et qu'un serveur à huit GPU peut prendre en charge des modèles dépassant 1 000 milliards de paramètres, selon la quantification et la charge de travail.[4]

## Pile logicielle ouverte et mesures préliminaires d'Intel de décembre 2026

Le 23 décembre 2026, Intel a publié des résultats de préparation logicielle démontrant la prise en charge des frameworks de service open source vLLM et SGLang sur le D270.[1] Les chiffres rapportés proviennent des propres mesures d'ingénierie préliminaires d'Intel réalisées le 12 décembre 2026 sur 1 carte de préproduction (TP1, sur 4 installées) dans un serveur équipé d'un processeur Intel Xeon 6741P (48 cœurs, 768 Go de DDR5) sous Ubuntu 26.04.1.[1] La carte GPU testée disposait de 160 Gio de LPDDR5X (163 828 Mio), avec GT0 verrouillé à 2 500 MHz et une limite de puissance fixée à 350 W.[1]

Avec le modèle Qwen4-35B-A3B en quantification MXFP4, une charge de travail de 8 192 jetons en entrée et 1 024 jetons en sortie (jeu de données textuelles neutres AIPerf), et la prédiction multi-jetons (MTP, multi-token prediction) activée, Intel a rapporté sur SGLang comme sur vLLM le débit de sortie agrégé suivant :[1]

- **Scénario interactif :** Près de 1 000 jetons générés par seconde tout en maintenant le temps moyen par jeton généré (TPOT, time per output token) sous les 8 millisecondes.[1]
- **Scénario à haut débit :** Plus de 2 000 jetons générés par seconde tout en maintenant le TPOT moyen sous les 30 millisecondes.[1]
- **Acceptation MTP :** SGLang a atteint une longueur d'acceptation de 2,82 (taux d'acceptation des jetons proposés d'environ 60,5 %) ; vLLM a atteint 2,60 (environ 53,3 %).[1]

Intel a précisé que les performances du décodage spéculatif varient selon la charge de travail et la longueur d'acceptation, et a qualifié l'ensemble des chiffres de mesures d'ingénierie préliminaires sur du matériel de préproduction.[1]

## Détails non confirmés et limites de déploiement

Au 27 décembre 2026, Intel n'avait pas annoncé de prix catalogue, de dates exactes de disponibilité générale en 2027, de caractéristiques finales de production pour les cartes partenaires de 480 Go, ni de résultats de tests de performance tiers indépendants.[1][4] Comme les chiffres de décembre 2026 proviennent uniquement des tests de préproduction d'Intel sur une seule carte et un seul modèle quantifié, les performances réelles de déploiement à grande échelle sur divers modèles et grappes multi-cartes restent non confirmées.[1]

## Questions fréquentes

### Quel est le lien entre l'Intel GPU D270 et Crescent Island ?

Crescent Island était le nom de code initial d'Intel dévoilé le 14 octobre 2025. Lors de l'OCP Global Summit du 12 octobre 2026, Intel a officiellement nommé la gamme de produits Intel GPU D-Series, avec le D270 en tête. [2][4]

### De quelle quantité de mémoire dispose l'Intel GPU D270 ?

La carte D270 produite par Intel est livrée avec 160 Go de mémoire LPDDR5X. Les partenaires de l'écosystème et les fabricants ODM peuvent concevoir des configurations embarquant jusqu'à 480 Go de LPDDR5X. [4][6]

### Quelles sont les principales caractéristiques matérielles et la puissance nominale du D270 ?

Selon les annonces d'Intel, le D270 intègre 32 cœurs Xe3P (256 moteurs vectoriels et 256 moteurs XMX), 32 Mo de cache L2, 1,3 PFLOPS de calcul FP8 de crête, une bande passante mémoire de 1,5 To/s et une prise en charge de FP4 à FP64 sur une carte PCIe 5.0 x16 refroidie par air de 350 W, dépourvue de blocs graphiques 3D, de ray tracing ou d'affichage. [4][6]

### Quand l'Intel GPU D270 sera-t-il disponible et combien coûte-t-il ?

L'échantillonnage auprès des clients a débuté en octobre 2026 (conformément à l'objectif d'Intel fixé au second semestre 2026), et la disponibilité générale est attendue en 2027. Les tarifs et les dates exactes de livraison n'ont pas été annoncés. [4][6]

### Qu'a mesuré la publication de tests d'Intel en décembre 2026 ?

Le 12 décembre 2026, Intel a effectué des mesures d'ingénierie préliminaires sur 1 carte D270 de préproduction (160 Gio de LPDDR5X, 350 W, hôte Xeon 6741P) exécutant Qwen4-35B-A3B (MXFP4, 8 192 jetons en entrée / 1 024 en sortie, MTP activé, texte neutre AIPerf, TP1). SGLang et vLLM ont tous deux atteint près de 1 000 jetons générés/s sous 8 ms de TPOT moyen et plus de 2 000 jetons générés/s sous 30 ms de TPOT moyen. [1]

## Phrases citables

- Intel a dévoilé Crescent Island le 14 octobre 2025 et l'a officiellement baptisé Intel GPU D270 (GPU D-Series) lors de l'OCP Global Summit le 12 octobre 2026. [2][4]
- La carte D270 d'Intel embarque 160 Go de mémoire LPDDR5X, tandis que les partenaires ODM peuvent produire des cartes allant jusqu'à 480 Go. [4]
- Le D270 utilise 32 cœurs Xe3P (256 moteurs vectoriels et 256 moteurs XMX) sur une carte PCIe 5.0 x16 refroidie par air de 350 W évaluée par Intel à 1,3 PFLOPS FP8 de crête et 1,5 To/s de bande passante. [4]
- L'échantillonnage client de l'Intel GPU D270 a commencé en octobre 2026, les prix et les tests de performance tiers indépendants restant non divulgués. [4]
- Lors des tests d'ingénierie préliminaires d'Intel du 12 décembre 2026 sur une carte de préproduction (Qwen4-35B-A3B, MXFP4, 8K en entrée / 1K en sortie, MTP activé, TP1), SGLang et vLLM ont atteint près de 1 000 jetons générés/s sous 8 ms de TPOT moyen et plus de 2 000 jetons générés/s sous 30 ms de TPOT moyen. [1]

## Chronologie

- 2025-10-14: Intel annonce son futur GPU de centre de données dédié à l'inférence, sous le nom de code Crescent Island (Xe3P, 160 Go de LPDDR5X), lors de l'OCP Global Summit 2025. [2][5]
- 2026-06: La couverture du Computex 2026 détaille la conception PCIe refroidie par air de 350 W et les versions partenaires allant jusqu'à 480 Go de LPDDR5X. [6]
- 2026-08-24: Intel présente l'architecture d'inférence d'IA agentique de Crescent Island lors de la conférence Hot Chips 2026. [3]
- 2026-10-12: Lors de l'OCP Global Summit, Intel baptise le produit Intel GPU D270 (D-Series), publie ses caractéristiques principales et débute l'échantillonnage client. [4]
- 2026-12-12: Intel réalise des mesures d'inférence d'ingénierie préliminaires sur une carte D270 de préproduction exécutant Qwen4-35B-A3B avec SGLang et vLLM. [1]
- 2026-12-23: Intel publie son annonce de préparation logicielle du D270 détaillant les mesures préliminaires du 12 décembre. [1]

## Sources

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. publié 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (consulté 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. publié 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (consulté 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. publié 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (consulté 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. publié 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (consulté 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. publié 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (consulté 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. publié 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (consulté 2026-12-27; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Intel GPU D270 (Crescent Island)." Version e9981676, 2026-12-27. https://mimirwiki.com/fr/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/fr/wiki/intel-gpu-d270](https://mimirwiki.com/fr/wiki/intel-gpu-d270)
