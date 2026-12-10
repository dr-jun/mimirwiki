---
title: "Agent Gemini"
subtitle: "Agent d'IA d'entreprise de Google pour le travail multi-étapes entre applications et les agents collaborateurs spécialisés"
canonical_url: https://mimirwiki.com/fr/wiki/gemini-agent
language: fr
page_class: entity
revision_sha256: d5be0d357ca6c5e679af9dc38a70d46496658c6068d97d757be86062e4edaaf0
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/gemini-agent.md
  txt: https://mimirwiki.com/fr/wiki/gemini-agent.txt
  json: https://mimirwiki.com/fr/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/fr/wiki/gemini-agent.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-agent
  ko: https://mimirwiki.com/ko/wiki/gemini-agent
  ja: https://mimirwiki.com/ja/wiki/gemini-agent
  zh: https://mimirwiki.com/zh/wiki/gemini-agent
  es: https://mimirwiki.com/es/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  pt: https://mimirwiki.com/pt/wiki/gemini-agent
  ru: https://mimirwiki.com/ru/wiki/gemini-agent
  it: https://mimirwiki.com/it/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/fr/wiki/gemini-agent](https://mimirwiki.com/fr/wiki/gemini-agent)

# Agent Gemini

> L'agent Gemini est l'agent d'IA professionnelle de Google qui exécute des tâches multi-étapes dans Google Workspace et les outils d'entreprise connectés grâce à une exécution persistante dans le cloud et une mémoire partagée. Annoncé en octobre 2026 et étendu à l'échelle mondiale le 9 décembre 2026, il est optimisé pour Gemini 4 Neon, prend en charge des minis personnels et d'équipe, et permet aux administrateurs d'activer les modèles Anthropic Claude et des modèles OpenAI en aperçu.

L'agent Gemini est un agent d'intelligence artificielle d'entreprise développé par Google qui connecte les données et les outils professionnels pour exécuter des flux de travail multi-étapes dans Google Workspace et des applications tierces. Présenté le 8 octobre 2026, il a amorcé son déploiement mondial le 9 décembre 2026 avec des agents spécialisés appelés minis et une console d'administration unifiée.

**Aussi connu sous le nom de:** Gemini agent for business, Gemini Minis

## Faits clés

- **Développeur:** Google (Google Cloud et Workspace) [1]
- **Annonce initiale:** 2026-10-08 (Gemini at Work) [4]
- **Expansion mondiale:** 2026-12-09 (déploiement progressif) (au 2026-12-09) [1]
- **Modèle principal:** Optimisé pour Gemini 4 Neon (au 2026-12-09) [3]
- **Console d'administration:** gemini.admin.google.com (au 2026-12-09) [2]

## Informations de base

- **Développeur:** Google [1]
- **Annonce initiale:** 2026-10-08 [4]
- **Début du déploiement mondial:** 2026-12-09 (au 2026-12-09) [1]
- **Agents spécialisés:** Minis personnels et minis d'équipe (aperçu) (au 2026-12-09) [2]
- **Modèles pris en charge:** Famille Gemini 4 ; Claude 5.5 en opt-in ; OpenAI en aperçu (au 2026-12-09) [3]
- **Standard d'intégration:** Connecteurs natifs et Model Context Protocol (MCP) [3]
- **Environnement d'exécution:** microVMs Agent Compute Engine (bacs à sable isolés) [6]
- **Annuaires d'identité:** Google Cloud Identity, Microsoft Entra ID, Okta (au 2026-12-09) [3]
- **Console d'administration:** gemini.admin.google.com (au 2026-12-09) [2]

## Présentation générale et historique du déploiement de l'agent Gemini

L'agent Gemini est un agent d'IA professionnelle présenté par le PDG de Google Cloud, Thomas Kurian, lors de Gemini at Work le 8 octobre 2026 afin d'exécuter des tâches de connaissance en plusieurs étapes, de l'analyse de données, de la génération multimédia et du développement logiciel à partir d'objectifs de haut niveau.[4] Contrairement aux outils conversationnels à tour unique, l'agent Gemini fonctionne de manière persistante dans le cloud sur le web, sur mobile (iOS et Android), en ligne de commande (CLI) et dans les applications intégrées, tout en conservant une mémoire de session, sémantique, procédurale et épisodique entre les appareils.[3][4]

Le 9 décembre 2026, Sundar Pichai (PDG de Google et Alphabet), Google Cloud et Google Workspace ont annoncé une expansion mondiale progressive de l'agent Gemini accompagnée d'agents spécialisés appelés minis et d'une console d'administration unifiée.[1][2][3] Un reportage indépendant de The Verge a confirmé le déploiement progressif des intégrations Workspace, des options multimodèles et des minis d'équipe en aperçu.[7] À compter du 9 décembre 2026, le déploiement a débuté pour les nouveaux clients en libre-service Google Workspace Business Standard et Business Plus (à la fois dans les applications Workspace et en expérience autonome web et mobile) ainsi que pour les clients Business Starter (uniquement en version autonome web et mobile).[2] Les clients Business et Enterprise existants éligibles seront intégrés au fil des semaines suivantes, tandis qu'Enterprise Starter, Google Workspace for Education et les comptes personnels Google One sont exclus du déploiement initial ; les dates exactes par organisation et la disponibilité régionale finale restent non communiquées.[2]

## Intégration dans Google Workspace et minis

L'agent Gemini opère directement au sein des applications Google Workspace, notamment Gmail, Google Chat, Docs, Sheets, Slides, Drive et Calendar.[2][3] Dans l'AI Inbox de Gmail, les utilisateurs peuvent déléguer des tâches multi-étapes en un clic, comme récupérer des calendriers dans Drive pour rédiger des réponses ou regrouper des échanges fournisseurs dans des tableaux de suivi Sheets, tandis que des étapes de confirmation humaine mettent l'exécution en pause avant tout envoi de message externe ou d'invitation d'agenda.[2]

Afin de séparer le contexte privé de l'utilisateur des flux partagés de l'équipe, Google a introduit un modèle à double agent reposant sur des agents spécialisés appelés minis.[2][3] Les minis personnels agissent comme des extensions privées de l'agent Gemini d'un utilisateur individuel sous ses autorisations existantes et ne peuvent envoyer aucune communication externe sans approbation explicite.[2][3] Les minis d'équipe agissent comme des agents collaborateurs dotés d'un compte Workspace dédié, d'une adresse e-mail (`name@agents.yourcompany.com`), d'un stockage Drive, d'un Calendar et d'un ordinateur dans le cloud ; ils démarrent sans accès aux données privées et ne voient que les dossiers, fils ou espaces Chat explicitement partagés avec eux.[2][3] Dans Google Chat et Google Docs, les collègues peuvent utiliser `@mention` sur un mini d'équipe pour trier des incidents ou proposer des modifications suivies dans l'historique des versions sous sa propre identité vérifiée.[2] Le déploiement en aperçu a commencé par les minis d'équipe, tandis que les minis personnels et la collaboration multi-utilisateurs pour les minis d'équipe dans Chat, Docs et les e-mails sont prévus dans des vagues ultérieures.[2]

## Choix de modèles et ancrage sur les données d'entreprise

L'agent Gemini est optimisé pour Gemini 4 Neon et effectue un routage dynamique entre Gemini 4 Argon et Gemini 4 Hydrogen selon la complexité de la tâche et les contraintes de latence.[3] Google prend également en charge des modèles de fondation tiers au sein du même périmètre de sécurité via un opt-in administrateur : à compter du 9 décembre 2026, les administrateurs peuvent activer [Claude](https://mimirwiki.com/fr/wiki/claude) Opus 5.5 et Claude Sonnet 5.5 d'Anthropic sur Google Cloud, et les modèles OpenAI doivent entrer en aperçu la semaine suivante.[1][3][7]

Pour accéder aux données d'entreprise sans copier les tables, l'agent Gemini se connecte à Agentic Data Cloud de Google, incluant Knowledge Catalog (activé par défaut en aperçu pour les définitions métier sémantiques et le contrôle d'accès) et Borderless Lakehouse pour l'interrogation sur place de BigQuery, des bases opérationnelles, d'AWS, d'Azure, de Databricks et de Snowflake.[3] Google a indiqué dans ses propres benchmarks que l'ancrage des agents dans Knowledge Catalog produisait une précision près de 4 fois supérieure, jusqu'à 33% de latence en moins et jusqu'à 75% de jetons en moins.[1][3] Via des connecteurs natifs et le protocole ouvert [Model Context Protocol](https://mimirwiki.com/fr/wiki/model-context-protocol) (MCP), l'agent Gemini s'intègre à plus de 20 partenaires validés dès le lancement, dont Salesforce (avec Slack et Tableau), Jira, Microsoft 365, ServiceNow, GitHub et Workday.[2][3]

## Infrastructure de calcul et gouvernance d'entreprise

L'agent Gemini exécute les tâches dans des bacs à sable microVM éphémères, isolés au niveau matériel et alimentés par Agent Compute Engine, dévoilé par Google Cloud le 22 octobre 2026.[3][6] Exécutée avec l'unité de traitement d'infrastructure (IPU) de déchargement Titanium de Google, chaque microVM utilise le partage de mémoire copy-on-write, des points de contrôle et restaurations rapides pour les pauses d'inactivité, une persistance Hyperdisk dédiée et une identité d'agent (Agent Identity) basée sur SPIFFE et vérifiée cryptographiquement, avec injection des identifiants de service hors du bac à sable.[6]

Pour la supervision à l'échelle de l'organisation, Google a lancé une console d'administration unifiée (`gemini.admin.google.com`) le 9 décembre 2026, permettant aux équipes informatiques et de sécurité de gérer les agents, les propriétaires humains désignés, les connecteurs, les compétences, la disponibilité des modèles, les règles de conformité et les plafonds de dépenses en temps réel.[2][3][5] Le trafic sortant vers les outils transite par Agent Gateway avec filtrage Model Armor contre l'injection de prompts et les fuites de données, tandis que chaque appel d'outil est consigné dans des journaux d'audit immuables.[3][6] Google indique que les prompts, données et contextes Workspace et d'entreprise ne sont pas utilisés pour entraîner les modèles de fondation Gemini sans autorisation explicite, et la création de minis d'équipe est désactivée par défaut pour les organisations d'entreprise jusqu'à activation par les administrateurs.[2][3]

## Questions fréquentes

### Qu'est-ce que l'agent Gemini ?

L'agent Gemini est l'agent d'IA d'entreprise de Google qui se connecte à Google Workspace, aux bases de données d'entreprise et aux outils tiers pour accomplir des tâches multi-étapes dans le cloud. Il a été annoncé le 8 octobre 2026 et a entamé une expansion mondiale progressive le 9 décembre 2026. [1][3][4]

### Quelle est la différence entre les minis personnels et les minis d'équipe ?

Les minis personnels fonctionnent sous l'identité et les autorisations Workspace d'un utilisateur individuel pour des tâches privées et nécessitent une validation de l'utilisateur pour toute communication externe. Les minis d'équipe reçoivent leur propre compte Workspace vérifié et leur adresse e-mail (`name@agents.yourcompany.com`), démarrent sans accès aux données privées et n'accèdent qu'aux fichiers et espaces explicitement partagés avec eux. [2][3]

### L'agent Gemini peut-il utiliser des modèles d'Anthropic ou d'OpenAI ?

Oui. Bien qu'il soit optimisé pour Gemini 4 Neon avec un routage dynamique entre les modèles Gemini 4, les administrateurs peuvent activer en opt-in Anthropic Claude Opus 5.5 et Claude Sonnet 5.5 depuis le 9 décembre 2026, et les modèles OpenAI entrent en aperçu la semaine suivante. [1][3][7]

### Quelles offres Google Workspace bénéficient du déploiement initial de décembre 2026 ?

À partir du 9 décembre 2026, le déploiement a commencé pour les nouveaux clients en libre-service Business Standard et Business Plus (dans les applications et en version autonome) et Business Starter (web et mobile autonome uniquement). Les offres Business et Enterprise existantes éligibles suivent au cours des semaines suivantes, tandis qu'Enterprise Starter, Education et les comptes personnels Google One sont exclus au départ. [2]

### Comment Google sécurise-t-il et gouverne-t-il l'agent Gemini ?

Les tâches s'exécutent dans des microVMs Agent Compute Engine éphémères et isolées au niveau matériel, avec Agent Identity cryptographique, inspection pare-feu Agent Gateway, protections anti-injection de prompts Model Armor et contrôles centralisés sur gemini.admin.google.com. Google déclare que les données d'entreprise Workspace ne servent pas à entraîner les modèles de fondation sans autorisation. [2][3][6]

## Phrases citables

- Google Cloud a présenté pour la première fois l'agent Gemini comme agent d'IA universel pour le travail le 8 octobre 2026 lors de Gemini at Work. [4]
- Le 9 décembre 2026, Google a lancé une expansion mondiale progressive de l'agent Gemini dans Google Workspace avec des agents spécialisés appelés minis et la console d'administration gemini.admin.google.com. [1][2][3]
- Les minis d'équipe reçoivent un compte Workspace dédié et une adresse e-mail (`name@agents.yourcompany.com`) sans aucun accès par défaut aux données privées des utilisateurs. [2][3]
- Depuis le 9 décembre 2026, les administrateurs de l'agent Gemini peuvent activer en opt-in Anthropic Claude Opus 5.5 et Claude Sonnet 5.5 sur Google Cloud, les modèles OpenAI étant prévus en aperçu la semaine suivante. [1][3][7]
- La disponibilité initiale du 9 décembre 2026 couvre les nouveaux clients en libre-service Workspace Business Standard, Business Plus et Business Starter (version autonome uniquement), à l'exclusion d'Enterprise Starter, d'Education et des comptes personnels Google One. [2]
- L'agent Gemini exécute ses tâches dans des microVMs éphémères isolées au niveau matériel, soutenues par Agent Compute Engine, Agent Gateway et Model Armor de Google Cloud. [3][6]

## Chronologie

- 2026-10-08: Le PDG de Google Cloud, Thomas Kurian, présente l'agent Gemini pour le travail lors de Gemini at Work 2026. [4]
- 2026-10-15: Google Cloud détaille les flux de travail pour startups, la connectivité MCP et les plafonds de dépenses Cloud Billing en temps réel pour l'agent Gemini. [5]
- 2026-10-22: Google Cloud dévoile les microVMs Agent Compute Engine et la gouvernance étendue Agent Gateway qui alimentent l'agent Gemini. [6]
- 2026-12-09: Google annonce l'expansion mondiale progressive de l'agent Gemini dans Google Workspace, le déploiement en aperçu des minis d'équipe, l'opt-in multimodèle et la console d'administration unifiée. [1][2][3][7]

## Sources

1. Gemini agent for business expands globally. Google. publié 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (consulté 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. publié 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (consulté 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. publié 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (consulté 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. publié 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (consulté 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. publié 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (consulté 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. publié 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (consulté 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. publié 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (consulté 2026-12-10; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Agent Gemini." Version d5be0d35, 2026-12-10. https://mimirwiki.com/fr/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/fr/wiki/gemini-agent](https://mimirwiki.com/fr/wiki/gemini-agent)
