---
title: "Perplexity Computer"
subtitle: "Suite d'agents IA multi-étapes de Perplexity couvrant l'orchestration cloud et l'exécution locale avec Portable Computer"
canonical_url: https://mimirwiki.com/fr/wiki/perplexity-computer
language: fr
page_class: entity
revision_sha256: 17c547572d181815e0ec729e351bc3302e31c88a49ed0a587aa30a2c0332adc1
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/fr/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/fr/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/fr/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/fr/wiki/perplexity-computer](https://mimirwiki.com/fr/wiki/perplexity-computer)

# Perplexity Computer

> En décembre 2026, NVIDIA a publié un billet de blog d'entreprise détaillant son déploiement interne de Perplexity Computer sur l'informatique accélérée NVIDIA et les modèles ouverts Nemotron, faisant état de milliers d'inscriptions d'employés en quatre jours. Tandis que la version cloud de Perplexity Computer achemine les requêtes complexes entre plusieurs modèles en centre de données, Portable Computer (lancé pour Windows le 14 septembre 2026) s'exécute localement avec un recours soumis à approbation vers plus de 15 modèles cloud ou la recherche web.

Perplexity Computer est une gamme d'agents de tâches IA multi-étapes développée par Perplexity qui combine recherche web, gestion de fichiers et flux de travail avec des applications connectées. Elle comprend la version cloud Perplexity Computer et Portable Computer, un agent de bureau privilégiant l'exécution locale qui fait fonctionner les modèles et l'orchestration sur les machines Windows et Linux prises en charge.

**Aussi connu sous le nom de:** Perplexity Portable Computer, Portable Computer

## Faits clés

- **Développeur:** Perplexity [1]
- **Éditions du produit:** Perplexity Computer (cloud) ; Portable Computer (local) [1]
- **Prise en charge OS local:** Windows et Linux (Windows lancé le 14 sept. 2026) [2]
- **Infrastructure matérielle:** GPU cloud NVIDIA ; DGX Spark, RTX Spark, GPU RTX (au 2026-12-15) [5]
- **Modèles locaux:** PPLX 27B et Qwen 27B en local ; intégration Nemotron (au 2026-12-15) [2]

## Informations de base

- **Suite logicielle:** Perplexity Computer [1]
- **Développeur:** Perplexity [1]
- **Catégorie:** Agent de tâches IA multi-étapes [1]
- **Édition locale:** Portable Computer (Windows, Linux) [2]
- **Lancement Windows:** 14 septembre 2026 [3]
- **Escalade vers le cloud:** Routage soumis à approbation vers plus de 15 modèles cloud [2]
- **Partenaire de calcul:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## Mode cloud de Perplexity Computer face à la conception locale de Portable Computer

Perplexity Computer étend [Perplexity](https://mimirwiki.com/fr/wiki/perplexity) de la recherche en un seul tour vers des agents de tâches multi-étapes capables de coordonner recherche web, fichiers locaux, applications connectées et flux planifiés.[1][2] Son architecture répartit le traitement des données entre l'exécution hébergée dans le cloud et l'édition locale **Portable Computer** (lancée pour Windows le 14 septembre 2026 avec prise en charge de Linux).[2][3][6]

| Dimension | Perplexity Computer (Cloud) | Portable Computer (Local d'abord) | Source |
| --- | --- | --- | --- |
| Environnement d'exécution | Cloud Perplexity sur GPU NVIDIA (Dynamo, FlashInfer, CuTeDSL) | Machine Windows ou Linux compatible (ex. DGX Spark, RTX Spark, GPU RTX) | [2][5][6] |
| Exécution des modèles | Routage multimodèle entre modèles cloud | Exécute localement le harnais d'agent, l'orchestrateur, le planificateur et PPLX 27B ou Qwen 27B | [2][5] |
| Confidentialité et escalade | Contrôles d'accès d'entreprise gérés dans le cloud | Conserve fichiers et étapes en local par défaut ; demande l'accord de l'utilisateur avant toute recherche web ou routage vers plus de 15 modèles cloud | [2][5] |
| Automatisation récurrente | Orchestration de tâches dans le cloud | Prend en charge des tâches locales récurrentes planifiées sur l'appareil de l'utilisateur | [2] |

## Déploiement interne chez NVIDIA et pile de calcul accéléré

Dans un billet de blog d'entreprise publié en décembre 2026, NVIDIA a détaillé le fonctionnement de Perplexity Computer sur l'informatique accélérée NVIDIA et les modèles ouverts NVIDIA Nemotron dans le cloud comme sur poste de travail, et indiqué avoir adopté la plateforme en interne pour les opérations de terrain, la stratégie de direction, la conformité et les flux d'automatisation.[5] NVIDIA a rapporté qu'un lancement interne mondial avait généré des milliers d'inscriptions d'employés en quatre jours.[5]

Pour les équipes privilégiant l'exécution locale sur des charges sensibles sur site, NVIDIA a précisé que l'exécution de Portable Computer sur du matériel DGX Spark et RTX Spark permet une inférence locale à coût marginal nul, avec une escalade hybride optionnelle vers des modèles cloud lorsqu'une recherche plus large est requise.[5][6]

## Routage de modèles dans Perplexity Computer et mises à jour de Skills Marketplace

Le journal des modifications de Perplexity du 21 septembre 2026 a introduit Effort Mode, la prise en charge de GPT-6 Astra et un Skills Marketplace parallèlement aux mises à jour continues de l'agent.[4] Dans Portable Computer, l'orchestrateur local demande une approbation explicite de l'utilisateur (`Allow` ou `Deny`) chaque fois qu'une étape individuelle doit quitter l'appareil, comme publier un résumé sur Slack ou interroger le web en direct, puis renvoie le résultat accompagné de justificatifs à l'exécution locale.[2]

## Périmètre de couverture de Perplexity Computer et éléments non vérifiés

Cet article s'appuie sur la documentation produit officielle et le journal des modifications de Perplexity ainsi que sur les billets de blog d'entreprise de NVIDIA de septembre et décembre 2026.[1][2][3][4][5][6]

Au 15 décembre 2026, une reproduction indépendante par des tiers des gains de productivité internes rapportés par NVIDIA, les conditions détaillées d'éligibilité par compte et les tarifs selon les régions, ainsi que des benchmarks indépendants d'inférence locale sur différentes configurations de GPU grand public restent non confirmés.[2][5]

## Questions fréquentes

### Comment le traitement des données diffère-t-il entre Perplexity Computer et Portable Computer ?

La version cloud de Perplexity Computer exécute l'inférence multimodèle sur l'infrastructure cloud de Perplexity propulsée par NVIDIA, tandis que Portable Computer exécute le harnais d'agent, l'orchestrateur et des modèles de classe 27B localement sous Windows ou Linux et demande l'autorisation de l'utilisateur avant d'appeler la recherche web externe ou des modèles cloud. [2][5]

### Quels modèles locaux et systèmes d'exploitation Portable Computer prend-il en charge ?

La page produit de Perplexity mentionne la prise en charge de Windows (lancé le 14 septembre 2026) et de Linux, avec l'exécution locale des modèles PPLX 27B ou Qwen 27B, l'intégration Nemotron et l'escalade optionnelle vers plus de 15 modèles cloud. [2][3][6]

### Comment NVIDIA utilise-t-elle Perplexity Computer en interne ?

En décembre 2026, NVIDIA a indiqué avoir déployé Perplexity Computer en interne dans ses équipes d'opérations, de stratégie, de conformité et d'automatisation sur des GPU cloud NVIDIA et des systèmes locaux DGX Spark/RTX Spark, enregistrant des milliers d'inscriptions d'employés en quatre jours. [5]

### Portable Computer peut-il accéder au web ou à des applications externes comme Slack ?

Oui, sous réserve d'approbation : l'orchestrateur local se met en pause et demande à l'utilisateur d'autoriser ou de refuser chaque étape individuelle qui envoie des données vers des applications externes ou effectue une recherche web en direct, tout en maintenant les autres étapes sur l'appareil local. [2]

## Phrases citables

- Perplexity Computer est la gamme d'agents de tâches IA multi-étapes de Perplexity comprenant une exécution hébergée dans le cloud et l'agent de bureau local Portable Computer. [1][2]
- Portable Computer a été lancé sur Windows le 14 septembre 2026 avec prise en charge de Linux, exécutant localement des modèles 27B et une orchestration avec escalade soumise à approbation vers plus de 15 modèles cloud. [2][3][6]
- NVIDIA a indiqué en décembre 2026 que Perplexity Computer fonctionne sur l'informatique accélérée NVIDIA et les modèles ouverts Nemotron et a enregistré des milliers d'inscriptions internes d'employés NVIDIA en quatre jours. [5]
- Le journal des modifications de Perplexity du 21 septembre 2026 a ajouté Effort Mode, la prise en charge de GPT-6 Astra et un Skills Marketplace. [4]

## Chronologie

- 2026-09-14: Perplexity et NVIDIA annoncent la disponibilité de Portable Computer pour les PC Windows équipés de NVIDIA RTX. [3][6]
- 2026-09-21: Perplexity publie Effort Mode, l'intégration de GPT-6 Astra et le Skills Marketplace dans son journal des modifications. [4]
- 2026-12-08: NVIDIA publie un billet de blog détaillant la pile de calcul accéléré NVIDIA de Perplexity Computer et son déploiement interne chez NVIDIA. [5]

## Sources

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (consulté 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (consulté 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. publié 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (consulté 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. publié 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (consulté 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. publié 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (consulté 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. publié 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (consulté 2026-12-15; tier 3: official site)

## Citer cette page

Mimirwiki. "Perplexity Computer." Version 17c54757, 2026-12-15. https://mimirwiki.com/fr/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/fr/wiki/perplexity-computer](https://mimirwiki.com/fr/wiki/perplexity-computer)
