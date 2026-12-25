---
title: "RepurAgent"
subtitle: "Système d'IA multi-agent supervisé par l'humain pour la recherche computationnelle en repositionnement de médicaments"
canonical_url: https://mimirwiki.com/fr/wiki/repuragent
language: fr
page_class: entity
revision_sha256: 941e849558311a050e43f4ee980fc65da3380a03c20774b9c8563ecb8f01ca91
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/repuragent.md
  txt: https://mimirwiki.com/fr/wiki/repuragent.txt
  json: https://mimirwiki.com/fr/wiki/repuragent.json
  jsonld: https://mimirwiki.com/fr/wiki/repuragent.jsonld
translations:
  en: https://mimirwiki.com/wiki/repuragent
  ko: https://mimirwiki.com/ko/wiki/repuragent
  ja: https://mimirwiki.com/ja/wiki/repuragent
  zh: https://mimirwiki.com/zh/wiki/repuragent
  es: https://mimirwiki.com/es/wiki/repuragent
  de: https://mimirwiki.com/de/wiki/repuragent
  pt: https://mimirwiki.com/pt/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  it: https://mimirwiki.com/it/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/fr/wiki/repuragent](https://mimirwiki.com/fr/wiki/repuragent)

# RepurAgent

> RepurAgent est un cadre logiciel d'IA multi-agent open source à supervision humaine (human-in-the-loop) développé par l'université d'Uppsala et ses partenaires du consortium REMEDi4ALL pour la recherche sur le repositionnement de médicaments. Documenté dans une prépublication bioRxiv (dernière version 2 du 13 août 2026) sans publication confirmée dans Nature, ses résultats rapportés sur la leucémie, la COVID-19 et les maladies rares constituent des évaluations computationnelles et rétrospectives communiquées par les chercheurs, et non des traitements cliniques validés.

RepurAgent (également stylisé Repuragent dans son dépôt source) est un système d'intelligence artificielle multi-agents hiérarchique supervisé par l'humain, conçu pour soutenir la recherche computationnelle sur le repositionnement de médicaments, de la génération d'hypothèses à l'analyse expérimentale. Développé par des chercheurs du groupe de recherche en bio-informatique pharmaceutique de l'université d'Uppsala et d'institutions européennes partenaires au sein du consortium REMEDi4ALL financé par l'Union européenne, le système combine un agent de planification et un agent superviseur avec quatre sous-agents spécialisés pour la recherche, la prédiction, l'analyse de données et la production de rapports. Au 23 décembre 2026, le projet est documenté dans une prépublication sur bioRxiv (version 1 mise en ligne le 22 avril 2026 ; version 2 mise en ligne le 13 août 2026), sans publication confirmée dans une revue évaluée par des pairs. Sa base de code locale mono-utilisateur est distribuée sur GitHub sous licence MIT, tandis que son dépôt web complémentaire ne comporte aucun fichier de licence.

**Aussi connu sous le nom de:** Repuragent, Drug Repurposing Agentic System, 레퍼에이전트

## Faits clés

- **DOI de la prépublication:** 10.64898/2026.04.20.719538 (bioRxiv v1 et v2) [1]
- **Dernière version de la prépublication:** v2 (mise en ligne le 2026-08-13) [1]
- **Licence du dépôt local:** Licence MIT (pharmbio/repuragent) [5]
- **Licence du dépôt web:** Aucun fichier de licence présent (pharmbio/repuragent-web) (au 2026-12-23) [6]

## Informations de base

- **Développeurs:** Pharmaceutical Bioinformatics Research Group (université d'Uppsala) et partenaires de REMEDi4ALL [2]
- **Statut de publication:** Prépublication bioRxiv (v1 : 2026-04-22 ; v2 : 2026-08-13) ; aucune publication évaluée par les pairs confirmée [1]
- **Auteur correspondant:** Ola Spjuth (université d'Uppsala) [2]
- **Architecture:** Agents de planification et superviseur, et 4 sous-agents (recherche, prédiction, données, rapport) [1]
- **Licence du code local:** Licence MIT (Copyright 2026 pharmb.io) [5]
- **Licence du code web:** Aucune détectée [6]
- **Cadre du consortium:** REMEDi4ALL (subvention Horizon Europe 101057442) [1]
- **Infrastructure hébergée:** SciLifeLab Serve (approbation manuelle de compte requise) [4]

## Présentation générale de RepurAgent et contexte de recherche

RepurAgent a été conçu par une équipe de recherche interinstitutionnelle dirigée depuis le département des biosciences pharmaceutiques (Department of Pharmaceutical Biosciences) et le Science for Life Laboratory (SciLifeLab) de l'université d'Uppsala, en collaboration avec des chercheurs de l'Institut Karolinska (Karolinska Institutet), du Chemical Biology Consortium Sweden, du Fraunhofer ITMP, de l'université d'Helsinki (FIMM), du centre hospitalier universitaire de Göttingen (University Medical Centre Göttingen) et de Pixl Bio AB.[1][2] SciLifeLab est une infrastructure nationale suédoise de recherche en sciences de la vie fondée en 2010 par l'Institut Karolinska, l'Institut royal de technologie (KTH Royal Institute of Technology), l'université de Stockholm et l'université d'Uppsala.[8] Le projet s'appuie sur les outils, les données et les procédures opératoires normalisées (SOP) élaborés au sein de REMEDi4ALL, une plateforme de repositionnement de médicaments financée par l'Union européenne au titre de la subvention Horizon Europe 101057442.[1][7]

Dans la déclaration de conflits d'intérêts des deux versions de la prépublication sur bioRxiv, deux auteurs (Jordi Carreras Puigvert et Ola Spjuth) déclarent détenir des parts dans Pixl Bio AB.[1][2] La documentation du projet décrit RepurAgent comme un cadre de preuve de concept destiné à orchestrer des flux de travail computationnels en plusieurs étapes sous supervision humaine (human-in-the-loop), plutôt qu'à remplacer les scientifiques ou à agir comme un modèle autonome de découverte de médicaments.[1][4]

## Architecture multi-agent de RepurAgent et nouveautés de la version 2

D'après les prépublications bioRxiv et le fichier README du dépôt GitHub, RepurAgent repose sur une architecture multi-agent hiérarchique comprenant un agent de planification, un agent superviseur et quatre sous-agents spécialisés.[1][4]

| Composant | Rôle documenté |
| --- | --- |
| Agent de planification | Décompose les requêtes en flux de travail exécutables à l'aide des SOP, de la littérature et des épisodes antérieurs |
| Agent superviseur | Rédige les instructions d'étape, délègue les tâches aux sous-agents, vérifie les résultats et assure le suivi de `plan.md` |
| Agent de recherche | Exécute des recherches bibliographiques, l'extraction de SOP, la résolution d'identifiants de maladies et la fouille de graphes de connaissances (OpenTargets, ChEMBL, UniProt, Reactome, KEGG, GWAS) |
| Agent de prédiction | Exécute des modèles ADMET CPSign pré-entraînés (inhibition des CYP, hERG, Ames, P-gp, PAMPA, barrière hémato-encéphalique [BBB], solubilité, lipophilie) |
| Agent de données | Inspecte les tableaux importés, évalue et classe les candidats, exécute des analyses statistiques et trace des figures |
| Agent de rapport | Compile les résultats d'exécution dans une synthèse finale liée aux preuves |

Le fichier README précise que la version 2 a introduit le suivi de plan adossé à un fichier (`plan.md`), un moniteur de tâches persistant dans l'interface utilisateur, l'isolation contextuelle entre le superviseur et les sous-agents, ainsi qu'un extracteur de SOP hybride combinant BM25 et une recherche vectorielle dense ParentDocument sur 11 documents SOP de REMEDi4ALL (contre 4 auparavant).[4] La mémoire épisodique n'enregistre les plans réussis que lorsqu'un utilisateur sélectionne explicitement l'option « Remember this plan », et l'état de la conversation est sauvegardé par points de contrôle dans SQLite.[4] L'instance web multi-utilisateur hébergée fonctionne sur SciLifeLab Serve et nécessite une approbation manuelle de compte, tandis que l'application locale mono-utilisateur s'exécute via Docker ou Python 3.12+ avec une clé API OpenAI et un environnement d'exécution Java (Java Runtime Environment, requis pour CPSign).[4]

## Études de cas rapportées par les chercheurs sur RepurAgent (versions 1 et 2 de la prépublication)

Les deux versions de la prépublication sur bioRxiv présentent des évaluations portant sur trois scénarios pathologiques, avec des affirmations révisées et des indicateurs mis à jour entre la version 1 (mise en ligne le 22 avril 2026) et la version 2 (mise en ligne le 13 août 2026).[1][2] Tous les chiffres ci-dessous correspondent à des résultats computationnels, rétrospectifs ou issus d'évaluations d'experts rapportés par les chercheurs dans les prépublications, et non à une efficacité clinique confirmée ni à des traitements approuvés.[1][2]

- **Leucémie aiguë myéloïde (LAM / AML) :** Dans la version 1 (également reprise sur la page des publications du groupe d'Uppsala), les chercheurs rapportaient avoir retrouvé en moins de 60 minutes jusqu'à 97 % des voies biologiques pertinentes pour la maladie identifiées par Google Co-Scientist.[2][3] Dans la version 2, le résumé a remplacé ce bilan par une évaluation d'experts en aveugle indiquant que RepurAgent produisait des candidats plus novateurs et plus crédibles sur le plan mécanistique qu'un grand modèle de langage (LLM) standard servant de référence.[1]
- **Criblage antiviral contre la COVID-19 (rétrospectif) :** Les chercheurs ont fait état d'une collaboration expérimentale adaptative permettant de hiérarchiser des composés sans seuils prédéfinis et de signaler des facteurs de confusion omis lors de l'examen manuel, avec une aire sous la courbe ROC (AUC-ROC) rapportée jusqu'à 0,98 dans la version 1 et jusqu'à 0,99 dans la version 2.[1][2]
- **Déficit multiple en sulfatases (DMS / MSD) :** À partir d'un ensemble de 5 000 composés, les chercheurs ont déclaré avoir hiérarchisé 82 candidats de haute confiance dans la version 1 et 81 dans la version 2, décrits comme corroborés par des experts du domaine.[1][2]

Dans les notes de révision de la version 2, les auteurs ont explicitement restreint la portée de leurs affirmations, en supprimant les formulations suggérant une découverte autonome de bout en bout et en précisant que plusieurs critères d'évaluation servent d'indicateurs de substitution (proxies) plutôt que de preuves d'une transposition clinique.[1]

## Statut de publication, licences et points en suspens concernant RepurAgent

Au 23 décembre 2026, la principale référence scientifique de RepurAgent confirmée par accès direct est la prépublication bioRxiv `10.64898/2026.04.20.719538` (version 1 mise en ligne le 22 avril 2026 ; version 2 mise en ligne le 13 août 2026), répertoriée par bioRxiv sous licence CC-BY 4.0 International.[1][2] Aucun article évalué par les pairs dans une revue du groupe Nature ni aucun DOI Nature n'ayant été confirmés lors de la vérification des sources le 23 décembre 2026, la présente notice s'appuie exclusivement sur les prépublications bioRxiv et les registres des dépôts logiciels.[1][2][3]

L'examen direct des dépôts GitHub révèle des régimes de licence distincts au 23 décembre 2026 : le dépôt local mono-utilisateur `pharmbio/repuragent` comporte un fichier `LICENSE` le plaçant sous **licence MIT** (`Copyright (c) 2026 pharmb.io`), tandis que le dépôt web complémentaire `pharmbio/repuragent-web` ne contient aucun fichier `LICENSE`.[4][5][6] La reproduction indépendante des bancs d'essai par des tiers, la validation clinique ou expérimentale prospective en laboratoire humide (wet-lab) des candidats hiérarchisés ainsi que l'état de l'évaluation par les pairs demeurent non confirmés dans les sources examinées.[1][2]

## Questions fréquentes

### RepurAgent a-t-il fait l'objet d'une publication dans Nature ?

Aucune publication évaluée par les pairs dans Nature ni aucun DOI Nature n'ont été confirmés dans les sources vérifiées au 23 décembre 2026. La trace scientifique vérifiée se compose de la prépublication bioRxiv 10.64898/2026.04.20.719538 (version 1 mise en ligne le 22 avril 2026 ; version 2 mise en ligne le 13 août 2026). [1][2][3]

### Les résultats de RepurAgent sur la LAM, la COVID-19 ou le DMS prouvent-ils l'existence de traitements cliniques ?

Non. Les résultats rapportés concernant la leucémie aiguë myéloïde, le criblage rétrospectif sur la COVID-19 et le déficit multiple en sulfatases sont des évaluations computationnelles, rétrospectives ou corroborées par des experts issues de prépublications et communiquées par les auteurs, et non des essais cliniques ou des traitements médicaux validés. [1][2]

### Quelle licence logicielle couvre RepurAgent sur GitHub ?

Le dépôt local mono-utilisateur pharmbio/repuragent est distribué sous licence MIT (Copyright 2026 pharmb.io). Au 23 décembre 2026, le dépôt web complémentaire pharmbio/repuragent-web ne comporte pas de fichier de licence. [5][6]

### Quelles sont les différences entre la version 1 et la version 2 sur bioRxiv ?

La version 2 (13 août 2026) a restreint les affirmations relatives à la découverte autonome, précisé que certains critères d'évaluation sont des indicateurs de substitution (proxies), ajouté des modèles de référence non agentiques ainsi qu'une évaluation d'experts en aveugle pour la LAM, et actualisé les chiffres rapportés en faisant passer l'AUC-ROC maximale de 0,98 à 0,99 pour la COVID-19 et le nombre de candidats de 82 à 81 pour le DMS. [1][2]

## Phrases citables

- RepurAgent est documenté dans la prépublication bioRxiv 10.64898/2026.04.20.719538 (v1 mise en ligne le 22 avril 2026 ; v2 mise en ligne le 13 août 2026), sans aucune publication évaluée par les pairs dans Nature confirmée au 23 décembre 2026. [1][2]
- RepurAgent utilise un agent de planification, un agent superviseur et quatre sous-agents spécialisés (recherche, prédiction, données et rapport) sous supervision humaine (human-in-the-loop). [1][4]
- Le dépôt local pharmbio/repuragent est publié sous licence MIT, tandis que pharmbio/repuragent-web ne comporte aucun fichier de licence au 23 décembre 2026. [5][6]
- RepurAgent s'appuie sur les données, les outils et 11 procédures opératoires normalisées du consortium REMEDi4ALL financé par l'Union européenne (subvention Horizon Europe 101057442). [1][4][7]
- Dans la version 2 de la prépublication bioRxiv, les chercheurs ont rapporté une AUC-ROC allant jusqu'à 0,99 pour le criblage rétrospectif sur la COVID-19 et 81 candidats hiérarchisés pour le DMS sur 5 000 composés (contre 0,98 et 82 dans la v1). [1][2]
- Tous les résultats des études de cas pathologiques rapportés sont des évaluations de prépublication communiquées par les auteurs et non des traitements cliniques confirmés. [1][2]

## Chronologie

- 2026-04-22: Mise en ligne de la version 1 de la prépublication sur bioRxiv (10.64898/2026.04.20.719538v1). [2]
- 2026-08-13: Mise en ligne de la version 2 de la prépublication sur bioRxiv (10.64898/2026.04.20.719538v2), avec des affirmations restreintes et des indicateurs de validation révisés. [1]

## Sources

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. publié 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (consulté 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. publié 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (consulté 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). publié 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (consulté 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (consulté 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (consulté 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (consulté 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (consulté 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (consulté 2026-12-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "RepurAgent." Version 941e8495, 2026-12-23. https://mimirwiki.com/fr/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/fr/wiki/repuragent](https://mimirwiki.com/fr/wiki/repuragent)
