---
title: "Claude Managed Agents pour Amazon Bedrock"
subtitle: "Service de préversion Amazon Bedrock gérant les boucles d'agents Claude, les sessions et l'exécution d'outils dans le compte client"
canonical_url: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
language: fr
page_class: entity
revision_sha256: 1df732c41109cc6da806d6b5587363f8efff9b256ee00310c6ac522bf79c83b8
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock)

# Claude Managed Agents pour Amazon Bedrock

> Annoncé en préversion le 1er décembre 2026 et détaillé par AWS le 11 décembre, Claude Managed Agents pour Amazon Bedrock exécute une infrastructure d'agent optimisée pour Claude et un cycle de vie de session dans 14 régions AWS en Amérique du Nord, en Amérique du Sud, en Europe et en Asie-Pacifique. Tandis qu'Amazon Bedrock orchestre les tours, les nouvelles tentatives, les stockages de mémoire et les flux d'événements, les outils intégrés tels que bash et les outils de fichiers s'exécutent dans un exécuteur d'outils situé dans le compte AWS du client (via AgentCore Runtime ou en auto-hébergement) à l'aide de rôles IAM, d'Amazon S3 et d'AgentCore Gateways.

Claude Managed Agents pour Amazon Bedrock (Claude Managed Agents for Amazon Bedrock) est un service en préversion publique proposé par Amazon Web Services (AWS) et Anthropic qui gère la boucle d'agent, les sessions, les événements et les appels de modèle pour les agents autonomes basés sur Claude au sein d'Amazon Bedrock, tout en exécutant des outils intégrés dans un exécuteur d'outils contrôlé par le client.

**Aussi connu sous le nom de:** Claude Managed Agents sur Bedrock, Bedrock Claude Managed Agents

## Faits clés

- **Fournisseurs:** Amazon Web Services (AWS) et Anthropic [1]
- **Lancement de la préversion:** 1er décembre 2026 (préversion publique) [1]
- **Régions prises en charge:** 14 régions AWS réparties sur 4 continents (au 2026-12-12) [5]
- **Exécution des outils:** AgentCore Runtime ou exécuteur auto-hébergé [7]
- **Étape de sortie:** Préversion publique (date de disponibilité générale non annoncée) (au 2026-12-12) [5]

## Informations de base

- **Nom du service:** Claude Managed Agents pour Amazon Bedrock [1]
- **Plateforme:** Amazon Bedrock (AWS) [1]
- **Partenaire de modèle:** Anthropic (Claude) [3]
- **Annonce de la préversion:** 1er décembre 2026 [1]
- **Couverture régionale:** 14 régions AWS (préversion) [5]
- **États de session:** idle (inactif), running (en cours), terminated (terminé) [6]

## Architecture et modèle d'exécution

AWS a annoncé Claude Managed Agents pour Amazon Bedrock en préversion publique le 1er décembre 2026, suivi d'un aperçu du produit par Anthropic le 2 décembre et d'un article de blog sur l'architecture technique d'AWS le 11 décembre.[1][2][3] Le service fournit des API composables et une infrastructure d'agent spécifiquement optimisée pour les modèles Claude, gérant les appels d'outils, la gestion du contexte, les nouvelles tentatives, les appels de sous-agents coordinateurs et les stockages de mémoire persistants au sein de l'infrastructure AWS.[3][4][5]

Dans le modèle de déploiement de Bedrock, Amazon Bedrock exécute la boucle d'agent et les invocations de modèle, tandis que les outils intégrés tels que bash et les outils de fichiers s'exécutent dans un exécuteur d'outils situé dans le propre compte AWS du client.[7] Les clients peuvent déployer l'exécuteur d'outils sous forme de conteneur par session sur Amazon Bedrock AgentCore Runtime (pris en charge par un référentiel Amazon ECR nommé cma-tool-runner) ou connecter un exécuteur d'outils auto-hébergé sur leurs propres machines.[5][7] Les ressources IAM requises incluent ClaudeManagedAgentsSessionRole, CmaToolRunnerRuntimeRole (ou CmaSelfHostedToolRunnerRole) et une stratégie ClaudeManagedAgentsCaller.[7]

## Sessions, événements et disponibilité régionale

Chaque session représente une conversation avec un agent qui conserve l'état d'un tour à l'autre jusqu'à son archivage ou sa suppression.[6] Une session passe par trois états : idle (en attente d'une entrée utilisateur, d'une approbation d'appel d'outil ou de résultats d'outils personnalisés), running (exécutant activement un tour ou un outil intégré) et terminated (terminée par archivage ou échec, n'acceptant plus aucun événement).[6] Lorsqu'un tour se termine, un événement session.status_idle indique stop_reason.type comme end_turn, requires_action ou retries_exhausted, les refus du modèle étant affichés dans stop_details.[6]

Pendant la préversion, Claude Managed Agents pour Amazon Bedrock est disponible dans 14 régions AWS : USA Est (N. Virginia), USA Est (Ohio), USA Ouest (Oregon), Canada (Centre), Amérique du Sud (São Paulo), Europe (Francfort), Europe (Irlande), Europe (Londres), Europe (Stockholm), Asie-Pacifique (Mumbai), Asie-Pacifique (Séoul), Asie-Pacifique (Singapour), Asie-Pacifique (Sydney) et Asie-Pacifique (Tokyo).[5]

## Limites de la préversion et éléments non confirmés

La documentation d'AWS définit plusieurs limites de préversion par rapport à l'API autonome d'Anthropic.[5] Les modèles doivent être spécifiés par leur ID de profil d'inférence Amazon Bedrock (par exemple, us.anthropic.claude-sonnet-5-5), les noms de modèles Claude simples sont refusés et inference_geo ne peut pas être défini directement.[5] Les outils intégrés web_fetch et web_search ne sont pas disponibles (la recherche web est plutôt acheminée via une passerelle AgentCore Gateway), les serveurs MCP doivent être attachés via des passerelles AgentCore Gateways, et il n'y a pas d'API d'environnements, d'API de compétences Anthropic, d'API de fichiers ou d'API de coffres (vaults) ; les clients montent des dossiers ou fichiers Amazon S3 sur le runtime et récupèrent des identifiants à courte durée de vie depuis AWS Secrets Manager.[5]

Au sein d'un projet, il n'y a pas d'isolation intégrée par utilisateur au-delà des permissions IAM sur le projet, et l'identité d'utilisateur final JWT/on-behalf-of est limitée à la préversion privée.[5] Au 12 décembre 2026, une date de disponibilité générale (GA), des modifications de tarification ou de SLA après la préversion, ainsi que des benchmarks indépendants à l'échelle de la production restent non confirmés.[1][5]

## Conditions préalables du compte et rôles IAM

AWS fournit des flux de travail dans la console et un modèle AWS CloudFormation pour provisionner les prérequis IAM et de runtime dans un compte client.[7] L'exécution d'outils gérés utilise ClaudeManagedAgentsSessionRole (assumé par le service comme execution_identity de l'agent), CmaToolRunnerRuntimeRole pour le conteneur AgentCore, un référentiel Amazon ECR nommé cma-tool-runner, un AgentCore Runtime nommé cma_tool_runner et la stratégie ClaudeManagedAgentsCaller.[7]

Les clients exécutant des outils strictement sur leurs propres machines peuvent omettre le référentiel ECR et le runtime AgentCore et provisionner à la place CmaSelfHostedToolRunnerRole aux côtés du rôle de session et de la stratégie d'appel, tandis que la stratégie d'appel refuse explicitement bedrock:CreateAnthropicSessionConnection afin que les appelants d'application ne puissent pas attacher directement un exécuteur d'outils.[7]

## Questions fréquentes

### Que gère Claude Managed Agents pour Amazon Bedrock ?

Amazon Bedrock gère la boucle d'agent optimisée pour Claude, les sessions, les événements, les nouvelles tentatives, les stockages de mémoire et les appels de modèle, tandis que les outils intégrés tels que bash et les outils de fichiers s'exécutent dans un exécuteur d'outils situé dans le compte AWS du client ou sur une machine auto-hébergée. [3][4][7]

### Quelles régions AWS prennent en charge la préversion ?

La préversion est disponible dans 14 régions AWS : Virginie du Nord, Ohio, Oregon, Canada (Centre), São Paulo, Francfort, Irlande, Londres, Stockholm, Mumbai, Séoul, Singapour, Sydney et Tokyo. [5]

### Quelles sont les principales limites de la préversion par rapport aux API autonomes d'Anthropic ?

Les modèles doivent utiliser les ID de profil d'inférence Bedrock, les outils intégrés web_fetch et web_search ne sont pas disponibles (utilisez plutôt AgentCore Gateway), les serveurs MCP nécessitent des passerelles AgentCore Gateways, et les fichiers/identifiants utilisent Amazon S3 et AWS Secrets Manager au lieu des API de fichiers ou de coffres d'Anthropic. [5]

### Comment une session signale-t-elle son statut d'exécution ?

Les sessions passent par les états idle, running et terminated ; lorsqu'un tour s'arrête, l'événement session.status_idle indique stop_reason.type comme end_turn, requires_action ou retries_exhausted. [6]

## Phrases citables

- AWS a annoncé Claude Managed Agents pour Amazon Bedrock en préversion publique le 1er décembre 2026 et a publié son guide d'architecture technique le 11 décembre 2026. [1][2][3]
- La préversion est disponible dans 14 régions AWS en Amérique du Nord, en Amérique du Sud, en Europe et en Asie-Pacifique, notamment en Asie-Pacifique (Séoul). [5]
- Amazon Bedrock exécute la boucle d'agent et les appels de modèle tandis que les outils intégrés s'exécutent dans un exécuteur d'outils du compte client sur AgentCore Runtime ou sur des machines auto-hébergées sous des rôles IAM. [4][5][7]
- Les limites de la préversion exigent des ID de profil d'inférence Bedrock, acheminent MCP et la recherche web via AgentCore Gateways, remplacent les API de fichiers et de coffres d'Anthropic par Amazon S3 et AWS Secrets Manager, et restreignent l'identité JWT à la préversion privée. [5]

## Chronologie

- 2026-12-01: AWS annonce la préversion publique de Claude Managed Agents pour Amazon Bedrock. [1]
- 2026-12-02: Anthropic publie son aperçu du produit Claude Managed Agents pour Amazon Bedrock parallèlement à Claude Platform sur AWS. [3]
- 2026-12-11: AWS publie un article approfondi sur son blog de Machine Learning détaillant l'architecture de la préversion, les sessions et l'exécuteur d'outils du compte client. [2]

## Sources

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). publié 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (consulté 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). publié 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (consulté 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). publié 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (consulté 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (consulté 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (consulté 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (consulté 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (consulté 2026-12-12; tier 3: official site)

## Citer cette page

Mimirwiki. "Claude Managed Agents pour Amazon Bedrock." Version 1df732c4, 2026-12-12. https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock)
