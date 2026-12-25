---
title: "FlyGate"
subtitle: "Flux de travail open source d'agents d'IA reliant la prédiction de liaison médicamenteuse pré-commercialisation et l'examen des effets indésirables post-commercialisation"
canonical_url: https://mimirwiki.com/fr/wiki/flygate
language: fr
page_class: entity
revision_sha256: 738d472f7ecdc88cf884b22a0de538efedc92567b4cc20180372c929a8ef4074
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/flygate.md
  txt: https://mimirwiki.com/fr/wiki/flygate.txt
  json: https://mimirwiki.com/fr/wiki/flygate.json
  jsonld: https://mimirwiki.com/fr/wiki/flygate.jsonld
translations:
  en: https://mimirwiki.com/wiki/flygate
  ko: https://mimirwiki.com/ko/wiki/flygate
  ja: https://mimirwiki.com/ja/wiki/flygate
  zh: https://mimirwiki.com/zh/wiki/flygate
  es: https://mimirwiki.com/es/wiki/flygate
  de: https://mimirwiki.com/de/wiki/flygate
  pt: https://mimirwiki.com/pt/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  it: https://mimirwiki.com/it/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/fr/wiki/flygate](https://mimirwiki.com/fr/wiki/flygate)

# FlyGate

> FlyGate est un flux de travail open source (Apache-2.0) d'agents d'IA associant la prédiction de liaison pré-commercialisation (FlyDiscovery) au triage post-commercialisation des effets indésirables de la base FAERS de la FDA (FlyVigilance), complété par un évaluateur critique en trois étapes. L'équipe Team FlyGate a remporté le hackathon organisé en marge de l'AI Day Seoul en novembre 2026 et a reçu un système NVIDIA DGX Spark. Selon la documentation du projet, les mesures d'évaluation reposent sur des relectures auto-déclarées et ne constituent ni une surveillance en temps réel ni un avis clinique.

FlyGate (Project-FlyGate) est un projet logiciel d'IA agentique open source (Apache-2.0) développé en Corée du Sud qui relie la prédiction de la liaison médicament-cible avant la mise sur le marché (FlyDiscovery) et l'examen des événements indésirables après la mise sur le marché (FlyVigilance) dans un flux de travail unique conçu pour rejeter les affirmations qui dépassent les preuves justificatives. Son code source et sa documentation sont publiés sur GitHub avec un tableau de bord web sur flygate.kr et une interface en ligne de commande (CLI) locale nécessitant une clé API NVIDIA.

**Aussi connu sous le nom de:** Project-FlyGate, FlyDiscovery, FlyVigilance

## Faits clés

- **Licence:** Apache-2.0 (open source) [5]
- **Modules:** FlyDiscovery (pré-commercialisation) + FlyVigilance (post-commercialisation) [5]
- **Prix de hackathon:** Lauréat (système NVIDIA DGX Spark) au hackathon de l'AI Day Seoul 2026 (finale le 10 novembre 2026) (au 2026-11-15) [1]
- **Périmètre des données FAERS (auto-déclaré):** 2012T4 à 2026T2 (55 trimestres ; 17 585 242 cas uniques) (au 2026-09-28) [6]
- **Prérequis d'exécution:** macOS, Linux ou Windows WSL ; Python 3.10+ ; clé d'API NVIDIA (clé TypeSafe facultative) [5]

## Informations de base

- **Nom du projet:** FlyGate (Project-FlyGate) [5]
- **Composants:** FlyDiscovery (pré-commercialisation) et FlyVigilance (post-commercialisation) [5]
- **Licence:** Apache-2.0 [5]
- **Composition de l'équipe:** Équipe de 5 personnes composée de chercheurs en IA médicale et découverte de médicaments ainsi que d'un pharmacien en exercice [2]
- **Récompense:** Lauréat du hackathon, récipiendaire d'un système NVIDIA DGX Spark (AI Day Seoul 2026) (au 2026-11-15) [1]
- **Technologies clés:** NVIDIA Nemotron, BioNeMo NIM, Agent Skills, NemoClaw/OpenShell/OpenClaw, TypeSafe AI Jev [7]
- **Site web:** https://flygate.kr/ [4]
- **Dépôt:** github.com/Team-FlyGate/Project-FlyGate [5]

## Présentation de FlyGate, composition de l'équipe et prix du hackathon 2026

**FlyGate** (`Project-FlyGate`) est un projet d'agents d'IA open source (Apache-2.0) qui réunit l'analyse de liaison de candidats-médicaments pré-commercialisation et l'examen des effets indésirables post-commercialisation dans un seul flux de travail, en recourant à une couche critique destinée à bloquer toute conclusion allant au-delà des preuves citées.[4][5] Selon Digital Insight (11 novembre 2026), Team FlyGate est une équipe de cinq personnes réunissant des chercheurs en découverte de médicaments et en IA médicale ainsi qu'un pharmacien en exercice ; la documentation du projet précise que leurs parcours couvrent l'analyse de données biologiques, l'omique unicellulaire et spatiale, la recherche en IA appliquée à l'anatomopathologie et à la radiologie, la science des données hospitalières et la révision spécialisée en pharmacie.[2][5]

En novembre 2026, FlyGate a remporté un hackathon coorganisé par [NVIDIA](https://mimirwiki.com/fr/wiki/nvidia) et Fastcampus (Day1Company), dont la finale s'est tenue le 10 novembre 2026 au COEX de Séoul lors du NVIDIA AI Day Seoul 2026.[1][2] D'après le blog officiel de NVIDIA (daté du 15 novembre 2026 sur la page) et Blockchain.News (16 novembre 2026), cinq équipes finalistes ont développé des agents à l'aide de l'environnement d'exécution OpenShell, et l'équipe lauréate, FlyGate, s'est vu attribuer un système NVIDIA DGX Spark.[1][3]

Les sources désignent l'événement sous différents noms :[1][2][3][4] - **Blog officiel de NVIDIA** (15 novembre 2026) et **Blockchain.News** (16 novembre 2026) : « Hangul Day hackathon » (hackathon du jour du hangeul, coorganisé avec Fastcampus).[1][3] - **Digital Insight** (11 novembre 2026) : « Agentic AI 해커톤 » (Agentic AI Hackathon), organisé dans le cadre du programme Agentic AI 10x Bootcamp Community Day lors du NVIDIA AI Day Seoul 2026.[2] - **Site et dépôt du projet** (`flygate.kr`, README GitHub) : « NVIDIA Korea Agentic AI Hackathon 2026 » (ainsi que « NVIDIA Agentic AI Hackathon 2026 » sur les visuels de la récompense).[4][5]

## Architecture en deux étapes de FlyGate et pile technologique NVIDIA

Selon la documentation d'architecture du projet (`ARCHITECTURE.md`, v3.0.0, datée du 28 septembre 2026), FlyGate associe deux modules via l'outil en ligne de commande `flygate` au sein d'un déploiement **NVIDIA NemoClaw**, **OpenClaw** et **OpenShell**, empaqueté au format **NVIDIA Agent Skills**.[5][7] Des règles déterministes et des requêtes SQL exécutent les contrôles ne nécessitant pas de génération textuelle, un modèle de jugement non autorégressif (**Jev** de TypeSafe AI) renvoie en une seule passe des probabilités sur des questions fixes, tandis que les modèles de langage **NVIDIA Nemotron** prennent en charge la rédaction des notes d'évaluation, la structuration des formulaires réglementaires sud-coréens et les contrôles de sécurité.[5][7]

- **Étape 1 : FlyDiscovery (pré-commercialisation)** : utilise l'inhibiteur approuvé de PARP1 **niraparib** comme cas de démonstration et appelle successivement plusieurs modèles **NVIDIA BioNeMo NIM** : **MSA-Search** (alignement de séquences multiples), **OpenFold3** (prédiction de structure protéine-ligand), **DiffDock** (amarrage moléculaire des poses de liaison) et **Boltz-2** (prédiction d'affinité de liaison), suivis d'un évaluateur critique en trois étapes propulsé par **NVIDIA Nemotron 3 Super** pour vérifier la décision.[5][7]
- **Étape 2 : FlyVigilance (post-commercialisation)** : traite les signalements d'effets indésirables issus de la base américaine FDA Adverse Event Reporting System (**FAERS** ; l'entrepôt du projet couvre la période de **2012T4 à 2026T2**, soit 55 trimestres et 17 585 242 cas uniques).[5][6] Le module vérifie par règles les quatre éléments minimaux d'un signalement selon l'ICH (déclarant, patient, médicament suspecté, effet indésirable), consulte les notices approuvées par la FDA via openFDA (en excluant les sections relatives aux contre-indications du décompte des effets indésirables répertoriés), exécute une évaluation à sept questions et applique une politique de décision intégrant un filet de sécurité fondé sur la liste des événements médicaux désignés de l'Agence européenne des médicaments (**EMA Designated Medical Events, DME**, 62 termes préférés MedDRA).[7][8] Les statistiques de disproportionnalité (**PRR**, **ROR**, **IC025**, ainsi qu'un seuil de signal de disproportionnalité **SDR** à triple critère : critères d'Evans combinés à ROR025 > 1 et IC025 > 0) sont calculées directement en SQL afin d'empêcher toute altération numérique par les modèles.[7] La priorité d'examen est présentée sous forme de **classe de pharmacovigilance (PV class)** (statut de la notice × SDR) assortie d'indicateurs tels que la présence d'un avertissement encadré (boxed warning), un biais de déclaration ou un appui bibliographique, plutôt que sous la forme d'une simple note alphabétique unique.[7][8]
- **Mode coréen et couche critique** : intègre la structuration des formulaires nationaux sud-coréens (avis 2023-057 du MFDS), l'algorithme coréen d'évaluation de l'imputabilité version 2.0, ainsi qu'un mode dédié à la règle coréenne de déclaration sous 15 jours (applicable aux effets indésirables graves pour lesquels un lien de causalité ne peut être exclu).[7][8] Les notes d'analyse approfondie (Système 2) rédigées par **Nemotron 3 Super** (avec repli sur Ultra 550B et 3.5 Lightning 30B) passent par un évaluateur critique en trois étapes : (T1) vérification de l'existence des identifiants de preuves, (T2) contrôle par oracle numérique (tolérance de ±1,1 % par rapport aux données sources) et (T3) application de 13 règles contre la surinterprétation combinées à **Nemotron Safety Guard 8B v3** et **Nemotron 3.5 Content Safety** (politique de pharmacovigilance personnalisée) vérifiées pour chaque affirmation.[5][6][7]
- **Visualisation du connectome** : le tableau de bord intègre une vue du connectome de drosophile **MaleCNS v1.0** (49 244 neurones, licence CC-BY 4.0) employée exclusivement pour illustrer la topologie de routage des agents, et non comme preuve clinique.[4][5][7]

## Résultats et conditions des évaluations auto-déclarées de FlyGate

L'ensemble des mesures de performance publiées sur `flygate.kr` et dans `EVALUATION.md` (daté du 28 septembre 2026) provient d'**auto-évaluations du projet** générées par des scripts présents dans le dépôt ; aucun audit de performance indépendant par un tiers n'a été vérifié.[4][5][6] Selon la documentation du projet, les mesures ont été réalisées dans les conditions suivantes :[4][5][6]

| Domaine évalué (documentation du projet) | Conditions d'évaluation | Résultat déclaré |
| --- | --- | --- |
| Triage post-commercialisation (FlyVigilance) | 440 cas réels FAERS 2026T2 (250 graves, 190 non graves), **codes d'issue masqués** ; comparé à une question unique posée au même modèle de jugement | 247/250 cas graves transmis pour examen (contre 234/250 ; p de McNemar = 0,0044) ; file prioritaire humaine réduite de 302 à 138 cas (p = 3,6e-48) ; cas non graves transmis réduits de 68 à 3 [6][8] |
| Latence du jugement réflexe | Jugement à 7 questions (TypeSafe AI Jev) contre génération autorégressive Nemotron 3.5 Lightning (27 cas) ; médiane sur n=440 également indiquée sur le tableau de bord | Médiane de 296 ms contre 2 286 ms (27 cas) ; le tableau de bord indique une médiane de 295,7 ms (n=440) [4][6] |
| Jeux de référence publics (mode fondé sur les connaissances) | OMOP (387 paires évaluables) et EU-ADR (93 paires), noms des médicaments et des réactions visibles | AUC de 0,960 (OMOP) et 0,983 (EU-ADR), contre 0,815 et 0,919 pour les meilleures mesures statistiques [6] |
| Contrôle prospectif de SDR (Harpaz) | Anciens signalements AERS antérieurs à 2013 (2004T1 à 2012T3 ; 57 positifs, 70 négatifs) | Le SDR à triple critère a détecté 21/57 modifications de notice pour 1/70 fausse alerte (VPP de 0,95) [6] |
| Test d'injection de l'évaluateur contre la surinterprétation | 8 cas graves réels comportant de fausses affirmations introduites volontairement et des affirmations témoins valides | 31/31 fausses affirmations rejetées ; 6/6 témoins valides acceptés (sur 6/8 notes validées par l'évaluateur) [6] |
| Couche de garde de la politique PV seule | 50 phrases rédigées manuellement (non utilisées pour calibrer la politique) ; Safety Guard 8B v3 contre Content Safety + politique PV | Exactitude portée de 0,58 à 0,84 ; sur les affirmations injectées, 7/7 confusions causalité/PRR et 8/8 incidences inventées interceptées (1/6 faux positif sur témoins valides) [6] |
| Lecture et reclassement bibliographiques | 598 articles PubMed (comparés à l'indexation MEDLINE) ; 575 articles sur 30 paires pour le reclasseur Nemotron | Concordance sur le schéma d'étude de 92,0 % ; part d'articles pertinents dans le top 6 portée de 0,650 à 0,850 [6] |
| Prédictions pré-commercialisation (FlyDiscovery) | PARP1 PDB `4R6E` chaîne A + niraparib (350 atomes CA) ; 39 composés ChEMBL | RMSD CA OpenFold3 de 1,0 Å ; ré-amarrage DiffDock de 0,71 Å ; corrélation de Spearman Boltz-2 de 0,767 [4][5] |

La documentation du projet mentionne également des résultats pilotes plus faibles : lors d'un essai pilote sur **SIDER 4.1** (31 médicaments, 64 796 paires, données de notices de 2015), les critères d'Evans ont atteint une sensibilité de **0,304** (plus de la moitié des paires répertoriées dans les notices n'ayant pas déclenché de SDR), et lors d'un essai pilote sur **Open Targets 26.09** (17 472 paires mises en correspondance), le score d'association cible-maladie a obtenu une AUC de **0,559**, avec 68,4 % des lignes affichant un score nul.[6]

## Installation de FlyGate, journal de révision pharmaceutique et limites déclarées

Le code source de FlyGate est distribué sous licence **Apache-2.0** à l'adresse `github.com/Team-FlyGate/Project-FlyGate`.[5] La documentation mentionne comme prérequis d'installation macOS, Linux ou Windows WSL, Python 3.10+ et une **clé d'API NVIDIA** (une clé TypeSafe étant indiquée comme facultative).[5] L'installation s'effectue via le script `./scripts/install_flygate.sh`, qui expose l'interface en ligne de commande interactive et scriptable `flygate` (`discover`, `signals`, `grade`, `triage`, `critic`, `kr-causality` et `watch`).[5] Conformément à sa politique de bac à sable OpenShell (`agent/policy/flygate.yaml`), les connexions sortantes sont refusées par défaut sans aucun canal autorisé vers la messagerie électronique, les plateformes de messagerie, les portails réglementaires ou GitHub pour soumettre des rapports externes, et l'agent s'exécute sous un utilisateur non privilégié `sandbox`.[5][7]

Selon le fichier `PHARMACIST_REVIEW.md` (daté du 28 septembre 2026), le projet a intégré 15 points de révision formulés par un pharmacien en exercice, notamment la distinction entre la gravité d'un avertissement encadré (boxed warning) et le niveau de certitude des preuves, l'exclusion des sections de contre-indications du décompte des effets indésirables figurant sur la notice, l'ajout du filet de sécurité des 62 termes DME de l'EMA, le signalement des biais de déclaration (en relevant par exemple que 94,9 % des déclarations FAERS associant l'isotrétinoïne aux maladies inflammatoires chroniques de l'intestin entre 2012T4 et 2026T2 provenaient d'avocats) et l'évaluation du triage avec masquage des codes d'issue.[8]

Le site `flygate.kr` ainsi que la documentation du projet énoncent explicitement plusieurs limites opérationnelles :[4][5][7][8] - **Relecture de données enregistrées et non surveillance en temps réel** : le tableau de bord web rejoue des résultats d'évaluation sauvegardés et **n'est pas** un système de suivi de patients en direct.[4] - **Absence d'autorité clinique ou réglementaire** : FlyGate est un outil de recherche et d'aide à la décision qui **ne remplace ni le diagnostic clinique ni les décisions réglementaires**.[4] - **Décision finale humaine** : il n'existe aucun mécanisme automatisé de soumission externe de rapports ; les décisions finales de déclaration et d'imputabilité reviennent exclusivement à des opérateurs humains.[4][5][7] - **Notices nationales non intégrées** : la documentation précise que les notices médicamenteuses sud-coréennes du MFDS ne font pas encore l'objet de requêtes automatiques car le portail public bloque l'indexation automatisée ; le statut des notices nationales est donc indiqué comme non vérifié.[8]

## Questions fréquentes

### Qu'est-ce que FlyGate et quelle est la différence entre FlyDiscovery et FlyVigilance ?

FlyGate est un flux de travail open source (Apache-2.0) d'agents d'IA conçu à partir des outils NVIDIA. FlyDiscovery couvre la phase pré-commercialisation avec la prédiction de structure cible, l'amarrage moléculaire et l'évaluation de l'affinité de liaison via les modèles BioNeMo NIM (illustré sur le niraparib et PARP1), tandis que FlyVigilance assure la phase post-commercialisation comprenant le triage des effets indésirables de la base FAERS de la FDA, la consultation des notices, les statistiques de disproportionnalité, l'analyse bibliographique et la vérification des affirmations. [5][7]

### FlyGate peut-il être utilisé pour le diagnostic clinique, le suivi de patients ou les soumissions réglementaires ?

Non. Le site officiel de FlyGate précise que son tableau de bord rejoue des résultats d'évaluation préenregistrés plutôt que d'effectuer un suivi de patients en direct, et que FlyGate est un outil de recherche et d'aide à la décision qui ne remplace ni un diagnostic clinique ni une décision réglementaire. Il n'existe aucune voie d'envoi externe automatisée ; les décisions finales de signalement et d'imputabilité relèvent d'opérateurs humains. [4][5][7]

### Les mesures de précision et de triage annoncées par FlyGate sont-elles vérifiées de manière indépendante ?

Aucune validation indépendante par un tiers n'a été confirmée au 23 décembre 2026. Les chiffres tels que les 247/250 cas graves FAERS transmis pour examen (sur 440 cas avec codes d'issue masqués), la réduction de la charge prioritaire humaine de 302 à 138 cas, les AUC OMOP/EU-ADR de 0,960/0,983, le RMSD OpenFold3 de 1,0 Å, la corrélation de Spearman Boltz-2 de 0,767 et le rejet de 31/31 fausses affirmations proviennent tous d'auto-évaluations publiées dans le dépôt et sur le site web de FlyGate. [4][6]

### Quel prix FlyGate a-t-il remporté en novembre 2026 et pourquoi le nom de l'événement varie-t-il ?

Team FlyGate a remporté le hackathon coorganisé par NVIDIA et Fastcampus, dont la finale a eu lieu le 10 novembre 2026 au COEX de Séoul lors de l'AI Day Seoul, recevant un système NVIDIA DGX Spark. Le blog officiel de NVIDIA et Blockchain.News le désignent sous le nom de « Hangul Day hackathon », Digital Insight l'appelle « Agentic AI 해커톤 » (Agentic AI Hackathon) et les supports propres à FlyGate mentionnent le « NVIDIA Korea Agentic AI Hackathon 2026 ». [1][2][3][4][5]

### Que représente l'écran du connectome de drosophile sur flygate.kr ?

La visualisation du connectome de drosophile MaleCNS v1.0 (49 244 neurones, licence CC-BY 4.0) sert exclusivement à représenter la topologie de routage de l'agent à travers les étapes de réflexe, de délibération et d'évaluation critique. La documentation du projet indique qu'il s'agit d'un outil d'illustration structurelle et non d'une preuve clinique. [4][5][7]

## Phrases citables

- FlyGate (Project-FlyGate) est un flux de travail open source (Apache-2.0) d'agents d'IA reliant la prédiction de liaison pré-commercialisation (FlyDiscovery) et l'examen des effets indésirables post-commercialisation (FlyVigilance). [4][5]
- Selon le blog officiel de NVIDIA (daté du 15 novembre 2026 sur la page) et Digital Insight (11 novembre 2026), Team FlyGate a remporté le hackathon coorganisé par Fastcampus et NVIDIA lors de l'AI Day Seoul 2026 (finale le 10 novembre) et a reçu un système NVIDIA DGX Spark. [1][2]
- La dénomination de l'événement varie selon les sources : le blog de NVIDIA et Blockchain.News emploient « Hangul Day hackathon », Digital Insight utilise « Agentic AI 해커톤 » et les documents de FlyGate mentionnent « NVIDIA Korea Agentic AI Hackathon 2026 ». [1][2][3][4][5]
- Selon Digital Insight, Team FlyGate réunit des chercheurs en découverte de médicaments et en IA médicale ainsi qu'un pharmacien en exercice. [2]
- D'après les auto-évaluations du projet sur 440 cas réels FAERS 2026T2 avec masquage des codes d'issue, 247 des 250 cas graves ont été transmis pour examen et les affectations prioritaires humaines ont diminué de 302 à 138 par rapport à une question unique soumise au même modèle de jugement. [4][6]
- Selon la documentation du projet, le RMSD CA d'OpenFold3 sur PARP1 (4R6E) a été mesuré à 1,0 Å, la corrélation de Spearman de Boltz-2 sur 39 composés ChEMBL à 0,767, l'AUC en mode connaissances sur OMOP/EU-ADR à 0,960/0,983, et 31/31 fausses affirmations introduites ont été rejetées (6/6 témoins valides acceptés). [4][5][6]
- Le site officiel de FlyGate précise que le tableau de bord rejoue des résultats d'évaluation enregistrés au lieu d'assurer un suivi de patients en direct, et qu'il ne remplace ni le diagnostic clinique ni les décisions réglementaires. [4]
- Selon la documentation du projet, l'exécution de l'interface en ligne de commande flygate requiert macOS, Linux ou Windows WSL, Python 3.10+ et une clé d'API NVIDIA, sans aucun canal automatisé de soumission externe de rapports. [5][7]

## Chronologie

- 2026-09-28: Project-FlyGate date son rapport d'évaluation (EVALUATION.md), sa spécification d'architecture (v3.0.0) et son journal de révision pharmaceutique couvrant 15 points d'examen. [6][7][8]
- 2026-11-10: La finale du hackathon coorganisé par Fastcampus et NVIDIA se tient au COEX de Séoul durant le NVIDIA AI Day Seoul 2026, où Team FlyGate décroche la première place. [2]
- 2026-11-11: Digital Insight rapporte la victoire de FlyGate lors de l'« Agentic AI 해커톤 » organisé par Fastcampus et NVIDIA. [2]
- 2026-11-15: Le billet récapitulatif du blog officiel de NVIDIA annonce la victoire de FlyGate au « Hangul Day hackathon » et la remise d'un système NVIDIA DGX Spark (suivi par Blockchain.News le 16 novembre). [1][3]

## Sources

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. publié 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (consulté 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). publié 2026-11-11. https://ditoday.com/?p=157227 (consulté 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. publié 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (consulté 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (consulté 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (consulté 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. publié 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (consulté 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. publié 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (consulté 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. publié 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (consulté 2026-12-23; tier 3: official site)

## Citer cette page

Mimirwiki. "FlyGate." Version 738d472f, 2026-12-23. https://mimirwiki.com/fr/wiki/flygate
---

Canonical page: [https://mimirwiki.com/fr/wiki/flygate](https://mimirwiki.com/fr/wiki/flygate)
