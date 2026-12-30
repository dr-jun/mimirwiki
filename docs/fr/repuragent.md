---
title: "RepurAgent"
subtitle: "Agents d'IA cherchant de nouveaux usages à des médicaments existants"
canonical_url: https://mimirwiki.com/fr/wiki/repuragent
language: fr
page_class: entity
revision_sha256: 9162e75ef54d160e628a00d672fa1ea67ed3947409375a7deb1e4cd3d740d088
date_modified: 2026-12-29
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

> RepurAgent est un système d'IA de l'université d'Uppsala dédié au repositionnement de médicaments, qui a réduit 5 159 composés à 81 candidats à haute confiance pour une maladie rare dans un article publié le 23 décembre 2026 dans npj Digital Medicine. Six agents d'IA spécialisés se répartissent les tâches de recherche tandis qu'un scientifique humain approuve chaque plan avant son exécution. Lors d'un test en aveugle sur la leucémie myéloïde aiguë, 18 % des candidats de RepurAgent étaient à la fois nouveaux et plausibles, contre 3 % pour un modèle de langage standard. Sur des données publiées de criblage contre la COVID-19, son classement correspondait étroitement aux choix des experts (AUC-ROC de 0,987, où 1 représente une correspondance parfaite). Les médicaments proposés doivent encore être testés lors de nouvelles expériences en laboratoire.

RepurAgent est un système d'intelligence artificielle open source qui aide les scientifiques à rechercher de nouvelles utilisations médicales pour des médicaments déjà approuvés (repositionnement de médicaments). Des chercheurs de l'université d'Uppsala en Suède ont conçu RepurAgent en collaboration avec le consortium européen REMEDi4ALL.

**Aussi connu sous le nom de:** Repuragent, Drug Repurposing Agentic System

## Faits clés

- **Développeurs:** Université d'Uppsala avec le consortium européen REMEDi4ALL [1]
- **Article évalué par les pairs:** Publié le 23 décembre 2026 dans npj Digital Medicine [1]
- **Architecture multi-agents:** 6 agents d'IA coordonnés avec approbation humaine obligatoire du plan [1]
- **Résultat du test sur la leucémie:** 18 % de candidats nouveaux et plausibles contre 3 % pour GPT-5.2 [1]
- **Criblage pour une maladie rare:** 81 sélections à haute confiance parmi 5 159 composés pour le DMS [1]
- **Licence et accès:** Code local gratuit sous licence MIT ; application web soumise à approbation [6]

## Informations de base

- **Nom du système:** RepurAgent (Drug Repurposing Agentic System) [5]
- **Développeurs:** Université d'Uppsala (Bio-informatique pharmaceutique) et REMEDi4ALL [1]
- **Publication scientifique:** npj Digital Medicine (23 décembre 2026) [1]
- **DOI:** 10.1038/s41746-026-03749-1 [1]
- **Architecture:** 6 agents (Planification, Superviseur, Recherche, Prédiction, Données, Rapport) [1]
- **Supervision humaine:** Un scientifique doit approuver un plan explicite avant l'exécution [1]
- **Test LMA (nouveau + plausible):** RepurAgent 18 %, GPT-5.2 3 %, Google Co-Scientist 12,5 % [1]
- **Classement COVID-19 (AUC-ROC):** 0,987 sans règles prédéfinies ; 1,00 avec règles prédéfinies [1]
- **Priorisation pour le DMS:** 81 candidats à haute confiance sur 5 159 composés [1]
- **Licence:** Licence MIT (code local sur GitHub) [6]
- **Application web hébergée:** repuragent.serve.scilifelab.se (approbation manuelle des comptes) [5]

## Ce qu'est RepurAgent

RepurAgent est un système d'intelligence artificielle multi-agents open source conçu pour soutenir le repositionnement de médicaments, c'est-à-dire la recherche de nouvelles utilisations médicales pour des médicaments déjà approuvés.[1][5] Des chercheurs de l'université d'Uppsala en Suède ont développé RepurAgent à l'aide d'outils, de jeux de données et de procédures opératoires normalisées issus du consortium européen REMEDi4ALL.[1][8]

De nombreux outils informatiques s'arrêtent après avoir généré une liste initiale de médicaments candidats.[2] L'université d'Uppsala a conçu RepurAgent pour assister les chercheurs tout au long du cycle de recherche, y compris la recherche bibliographique, la prédiction de l'innocuité, l'analyse des données d'essais biologiques et la rédaction de rapports étayés par des preuves.[1][2]

Les auteurs ont mis en ligne la version 1 de la prépublication sur bioRxiv le 22 avril 2026 et l'ont mise à jour le 13 août 2026.[3][4] Dinh Long Huynh a ensuite présenté RepurAgent lors d'un atelier de la conférence NeurIPS 2026 à Paris le 13 décembre 2026.[2] La revue à comité de lecture npj Digital Medicine a accepté l'article le 17 décembre 2026 et l'a publié le 23 décembre 2026.[1]

## Fonctionnement des six agents d'IA et de la validation humaine

RepurAgent répartit une requête de recherche entre six agents d'IA, qui sont des programmes capables de décider de leur prochaine étape et d'utiliser des outils pour accomplir une tâche.[1][5] Un scientifique humain examine, modifie et approuve un plan explicite avant que les agents ne lancent la moindre analyse.[1]

| Agent | Rôle principal |
| --- | --- |
| Planification (Planning) | Décompose la requête de l'utilisateur en étapes exécutables à l'aide de protocoles et d'exécutions antérieures |
| Superviseur (Supervisor) | Attribue chaque étape à un agent spécialisé, vérifie les résultats et suit l'avancement |
| Recherche (Research) | Fouille les publications scientifiques et construit des graphes reliant gènes, protéines, voies biologiques et médicaments |
| Prédiction (Prediction) | Exécute des modèles pré-entraînés pour estimer la circulation des médicaments dans l'organisme et leur toxicité éventuelle |
| Analyse de données (Data analysis) | Fusionne les tableaux expérimentaux, attribue des scores aux composés et classe les médicaments candidats |
| Rapport (Report) | Compile la synthèse finale directement liée aux preuves recueillies |

Dans la version 2 du code source local, le superviseur enregistre le flux de travail actif dans un fichier de planification et isole le contexte de chaque agent spécialisé.[5] Le système conserve également une mémoire épisodique des exécutions antérieures réussies et consulte 11 documents de procédures opératoires normalisées de REMEDi4ALL.[5]

## Résultats d'évaluation publiés sur trois maladies

L'article publié le 23 décembre 2026 dans npj Digital Medicine a évalué RepurAgent dans trois scénarios de maladies couvrant la génération d'hypothèses et l'analyse de données expérimentales.[1]

| Maladie | Tâche | Résultat rapporté |
| --- | --- | --- |
| Leucémie myéloïde aiguë (cancer du sang) | Des experts ont évalué les candidats en aveugle sans connaître le système source | Sélections nouvelles et plausibles : RepurAgent 18 %, GPT-5.2 3 %, Google Co-Scientist 12,5 % |
| COVID-19 | Réanalyse d'un jeu de données publié issu d'un criblage antiviral | Correspondance étroite avec les choix des experts sans règles prédéfinies (AUC-ROC de 0,987) et exacte avec règles prédéfinies (1,00) |
| Déficit multiple en sulfatases (maladie génétique ultra-rare) | Classement de 5 159 composés selon leur potentiel de repositionnement | Identification de 81 candidats à haute confiance ; des experts externes ont corroboré indépendamment 1 candidat prometteur |

Lors de l'évaluation sur la leucémie, le modèle de langage standard (GPT-5.2) a obtenu des scores supérieurs à ceux de RepurAgent en matière de plausibilité (0,79 contre 0,57) et de potentiel de développement (0,58 contre 0,40).[1] Les auteurs expliquent que 37 % des principales suggestions du modèle standard étaient des médicaments déjà utilisés contre la leucémie myéloïde aiguë, contre 7 % pour RepurAgent.[1]

Les chercheurs n'ont pas pu réexécuter Google Co-Scientist en externe et ont comparé RepurAgent à l'unique ensemble de candidats publié pour Co-Scientist.[1] L'article précise que cette comparaison ne permet pas de déterminer la supériorité globale d'un système.[1] L'indice AUC-ROC mesure la précision d'un classement sur une échelle de 0 à 1. L'article rapporte que RepurAgent a reproduit les classements des experts en quelques minutes, contre plusieurs semaines d'analyse manuelle.[1]

## Limites de l'étude et conflits d'intérêts

L'article désigne les tests en laboratoire des médicaments proposés comme la prochaine étape la plus importante.[1] Les candidats contre la leucémie n'ont pas fait l'objet d'expériences, et le cas de la COVID-19 reposait sur la réanalyse de données déjà publiées.[1]

Pour le déficit multiple en sulfatases, des experts externes ont retenu l'un des 81 candidats comme prometteur. L'article ne le nomme pas en raison de contraintes liées à la propriété intellectuelle.[1] Les suggestions de RepurAgent demeurent des hypothèses qui doivent encore être vérifiées expérimentalement.[1]

Dans les déclarations d'éthique de l'article, deux auteurs (Jordi Carreras Puigvert et Ola Spjuth) déclarent détenir des parts dans l'entreprise suédoise Pixl Bio AB.[1]

## Accès et exécution de RepurAgent par les chercheurs

L'université d'Uppsala distribue la version locale mono-utilisateur de RepurAgent sur GitHub sous licence MIT, ce qui permet de la télécharger gratuitement et de l'exécuter localement.[5][6] L'exécution locale de RepurAgent nécessite soit Docker Desktop, soit Python 3.12 ou une version ultérieure avec un environnement d'exécution Java pour les modèles de prédiction CPSign, ainsi qu'une clé API OpenAI.[5]

Les exécutions locales stockent les conversations, les fichiers importés et les bases de données directement sur l'ordinateur de l'utilisateur et ne rendent l'espace de travail accessible que sur la machine locale.[5] L'université d'Uppsala héberge également une version accessible via un navigateur à l'adresse repuragent.serve.scilifelab.se qui ne nécessite aucune installation locale, bien que le personnel vérifie et approuve manuellement les demandes de nouveaux comptes.[1][5] Les développeurs peuvent inspecter le code source de la version web hébergée dans le dépôt distinct pharmbio/repuragent-web sur GitHub.[1][5][7]

## Questions fréquentes

### Qu'est-ce que RepurAgent ?

RepurAgent est un système d'IA multi-agents open source créé par l'université d'Uppsala et le consortium REMEDi4ALL pour aider les scientifiques à trouver de nouvelles utilisations médicales à des médicaments existants. Six agents spécialisés gèrent la planification, la recherche bibliographique, la prédiction de l'innocuité, l'analyse de données et la rédaction de rapports sous supervision humaine. [1][5][8]

### RepurAgent a-t-il découvert un nouveau médicament ?

Non. RepurAgent a classé des médicaments candidats, et aucun d'entre eux n'est devenu un traitement. Il a réduit 5 159 composés à 81 candidats pour le déficit multiple en sulfatases, et l'article indique que des expériences en laboratoire sont encore nécessaires. [1]

### RepurAgent a-t-il fait l'objet d'une publication dans une revue à comité de lecture ?

Oui, la revue à comité de lecture npj Digital Medicine a accepté l'étude sur RepurAgent le 17 décembre 2026 et l'a publiée le 23 décembre 2026. Les auteurs avaient auparavant mis en ligne deux versions de prépublication sur bioRxiv en avril et en août 2026. [1][3][4]

### Comment RepurAgent se compare-t-il à Google Co-Scientist ?

Lors de l'évaluation sur la leucémie myéloïde aiguë, des experts en aveugle ont jugé 18 % des candidats de RepurAgent à la fois nouveaux et plausibles, contre 12,5 % pour Google Co-Scientist et 3 % pour GPT-5.2. Les auteurs soulignent qu'ils ont évalué Co-Scientist à partir d'une seule liste publiée de candidats, de sorte que cette comparaison ne permet pas d'établir la supériorité globale d'un système. [1]

### L'utilisation de RepurAgent est-elle gratuite ?

L'université d'Uppsala fournit gratuitement le code source local de RepurAgent sous licence MIT, bien que les utilisateurs locaux doivent fournir leur propre clé API OpenAI. Les chercheurs peuvent également demander l'accès à la version web hébergée par SciLifeLab, où le personnel approuve les comptes manuellement. [5][6][7]

### RepurAgent nécessite-t-il une intervention humaine ?

Oui, RepurAgent exige une supervision humaine au début de chaque tâche. Un scientifique doit examiner et approuver un plan d'exécution explicite avant que les six agents d'IA ne lancent des recherches, des prédictions ou des analyses de données. [1][5]

## Phrases citables

- Des chercheurs de l'université d'Uppsala ont publié l'étude évaluée par les pairs sur RepurAgent dans npj Digital Medicine le 23 décembre 2026, après son acceptation le 17 décembre 2026. [1]
- RepurAgent utilise six agents d'IA spécialisés et exige qu'un scientifique humain approuve un plan explicite avant d'exécuter les tâches. [1][5]
- Lors d'un test en aveugle sur la leucémie myéloïde aiguë, 18 % des candidats de RepurAgent ont été jugés à la fois nouveaux et plausibles, contre 3 % pour GPT-5.2 et 12,5 % pour Google Co-Scientist. [1]
- GPT-5.2 a obtenu des scores supérieurs à ceux de RepurAgent en matière de plausibilité globale (0,79 contre 0,57) et de potentiel de développement (0,58 contre 0,40), principalement parce que 37 % des choix de GPT-5.2 étaient des médicaments déjà connus contre la leucémie, contre 7 % pour RepurAgent. [1]
- Sur des données rétrospectives de criblage contre la COVID-19, RepurAgent a reproduit le classement des composés établi par les experts avec un AUC-ROC de 0,987 sans règles prédéfinies et de 1,00 avec règles prédéfinies. [1]
- Pour le déficit multiple en sulfatases, RepurAgent a réduit 5 159 composés à 81 candidats à haute confiance, et des experts externes ont corroboré un candidat prometteur dont le nom n'est pas divulgué pour des raisons de propriété intellectuelle. [1]
- L'université d'Uppsala distribue le code local de RepurAgent sous licence MIT et héberge une version web soumise à approbation manuelle dont le code source est publié sur GitHub. [5][6][7]

## Chronologie

- 2026-04-22: Des chercheurs de l'université d'Uppsala mettent en ligne la version 1 de la prépublication de RepurAgent sur bioRxiv. [4]
- 2026-08-13: Les auteurs publient la version 2 de la prépublication de RepurAgent sur bioRxiv. [3]
- 2026-12-13: Dinh Long Huynh présente RepurAgent lors de l'atelier ML4Molecules de la conférence NeurIPS 2026 à Paris. [2]
- 2026-12-17: La revue à comité de lecture npj Digital Medicine accepte le manuscrit consacré à RepurAgent. [1]
- 2026-12-23: npj Digital Medicine publie en ligne l'article évalué par les pairs sur RepurAgent avec le DOI 10.1038/s41746-026-03749-1. [1]

## Sources

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. publié 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (consulté 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. Uppsala University. publié 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (consulté 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. publié 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (consulté 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. publié 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (consulté 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (consulté 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (consulté 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (consulté 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (consulté 2026-12-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "RepurAgent." Version 9162e75e, 2026-12-29. https://mimirwiki.com/fr/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/fr/wiki/repuragent](https://mimirwiki.com/fr/wiki/repuragent)
