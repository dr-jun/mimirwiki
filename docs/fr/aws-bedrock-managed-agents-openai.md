---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS exécute la boucle d'agent Codex d'OpenAI (préversion)"
canonical_url: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
language: fr
page_class: entity
revision_sha256: 42ed852a0a28f44c636d40fc8e463cb17a2ad0fdabad755cfc2a7f662abb0afe
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) est un service AWS en préversion lancé le 28 décembre 2026, qui exécute la boucle d'agent Codex d'OpenAI sans frais BMA distincts durant la préversion. Les clients ne paient que l'inférence des modèles OpenAI sur Bedrock et les ressources AWS consommées par leurs agents. L'état des conversations et les appels aux modèles restent dans Amazon Bedrock, tandis que les commandes et les outils s'exécutent sur une infrastructure de calcul contrôlée par le client. Les développeurs s'authentifient avec des identifiants AWS IAM et la signature SigV4 au lieu d'une clé API OpenAI.

Amazon Bedrock Managed Agents for OpenAI (BMA) est un service cloud d'AWS lancé en préversion le 28 décembre 2026, qui exploite des agents d'IA basés sur OpenAI sur Amazon Bedrock. Un agent d'IA est un programme qui décide de sa prochaine étape et exécute des outils en boucle jusqu'à l'achèvement d'une tâche.

**Aussi connu sous le nom de:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## Faits clés

- **Lancement et statut:** Publié en préversion par AWS le 28 décembre 2026 [1]
- **Moteur géré:** Exécute la boucle d'agent Codex d'OpenAI via les chemins de l'API OpenAI Agents [1]
- **Tarification en préversion:** Aucun frais BMA supplémentaire ; paiement selon l'utilisation des modèles OpenAI et des ressources AWS [2]
- **Authentification:** Rôles AWS IAM et signature SigV4 ; aucune clé API OpenAI requise [2]
- **Régions prises en charge:** us-east-1, us-east-2, us-west-2 et ap-south-1 (Mumbai) [2]
- **Limite d'isolation en préversion:** Aucune isolation par utilisateur au sein d'un même compte et d'une même région AWS [4]

## Informations de base

- **Nom du service:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **Fournisseur:** Amazon Web Services (AWS) avec modèles et environnement d'exécution (harness) tiers d'OpenAI [2]
- **Statut de publication:** Préversion (lancée le 28 décembre 2026) [1]
- **Environnement d'agent:** Boucle d'agent OpenAI Codex [1]
- **Format d'API:** API OpenAI Agents sous /openai/v1/ [2]
- **Authentification:** Identifiants AWS IAM et Signature Version 4 (SigV4) [2]
- **Régions de la préversion:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **Frais en préversion:** Aucun frais BMA supplémentaire ; tarifs standards des modèles Bedrock et des ressources AWS [2]
- **Partage de données avec OpenAI:** Aucun ; les modèles OpenAI s'exécutent au sein d'Amazon Bedrock [4]
- **Effacement des sessions:** Inaccessible immédiatement dès la suppression ; effacé sous 31 jours [4]
- **Prérequis d'auto-hébergement:** codex 0.154.0 ou version ultérieure (serveur d'exécution) [3]
- **Dépôt de référence:** github.com/openai-on-aws/bedrock-managed-agents [5]

## Fonctionnement d'Amazon Bedrock Managed Agents for OpenAI

Amazon Bedrock Managed Agents for OpenAI (BMA) est un service cloud introduit en préversion par AWS le 28 décembre 2026.[1] Il exécute des agents d'IA reposant sur les modèles d'OpenAI, évitant ainsi aux équipes d'avoir à programmer leur propre boucle d'agent ou à stocker elles-mêmes les conversations.[1][2]

BMA exécute l'environnement d'exécution (harness) Codex d'OpenAI derrière des points de terminaison calqués sur l'API Agents d'OpenAI sous /openai/v1/.[1][2] Dans le flux de travail donné en exemple par AWS, un agent financier vérifie une facture fournisseur de 18 400 $ par rapport à un bon de commande de 16 000 $ portant sur 400 bras de moniteur.[1] Lorsque l'agent détecte la surfacturation de 2 400 $, il suspend le paiement et alerte le personnel.[1] AWS publie également des modèles de référence fonctionnels et des exemples dans le dépôt GitHub openai-on-aws/bedrock-managed-agents.[2][5]

Deux autres services Bedrock portent des noms similaires. Claude Managed Agents for Amazon Bedrock, en préversion depuis le 1er décembre 2026, exécute les modèles Claude d'Anthropic.[6][8] Amazon Bedrock AgentCore permet quant à lui d'exécuter les commandes de l'agent et d'y connecter ses outils.[1][2]

## Capacités gérées par AWS au sein de BMA

AWS gère la boucle d'agent, les appels aux modèles et l'historique des sessions sur Amazon Bedrock afin que les applications clientes puissent se concentrer sur les outils et les règles métier.[1][2] Le tableau ci-dessous répertorie les six fonctions principales prises en charge par AWS dans BMA.[1]

| Capacité | Ce que BMA prend en charge |
| --- | --- |
| Boucle d'agent | Appelle le modèle, exécute les outils demandés et renvoie les résultats jusqu'à la fin de la tâche |
| Stockage de session | Sauvegarde l'historique des conversations pour permettre d'interrompre le travail et de le reprendre des heures ou des jours plus tard |
| Compaction du contexte | Condense les conversations volumineuses pour respecter la fenêtre de contexte du modèle |
| Orchestration de sous-agents | Répartit les tâches indépendantes entre des sous-agents parallèles lorsque l'option est activée |
| Coordination des outils | Achemine les appels d'outils vers les ressources de calcul du client, les serveurs MCP ou AgentCore Gateway |
| Pilotage (Steering) | Accepte de nouvelles instructions utilisateur en cours d'étape ou annule une exécution active |

Les équipes peuvent soit enregistrer des configurations d'agent réutilisables dans BMA, soit définir un agent directement à la volée lors de l'ouverture d'une session.[2] Des instructions réutilisables appelées compétences (skills) ainsi que des serveurs d'outils Model Context Protocol (MCP) peuvent également être associés à chaque agent.[1][2]

## Trois options pour exécuter les commandes et les outils

BMA exécute le modèle et la boucle d'agent.[2] Les commandes et les outils locaux s'exécutent dans le compte AWS du client ou sur une machine qu'il contrôle.[2] Les clients choisissent l'une des trois options suivantes.[1][2]

| Option | Ce que vous préparez | Cas d'usage idéal |
| --- | --- | --- |
| Aucune (None) | Aucune configuration de calcul supplémentaire | Tâches purement conversationnelles ou utilisant uniquement des outils distants |
| Auto-hébergée (Self-hosted) | Machine, espace de travail, réseau et serveur d'exécution Codex | Équipes utilisant des machines de développement ou des conteneurs existants |
| AgentCore Runtime | Conteneur AgentCore Runtime exécutant le serveur d'exécution | Équipes souhaitant une puissance de calcul gérée par AWS dans leur propre compte |

Lors de l'utilisation d'une machine ou d'un conteneur auto-hébergé, les clients doivent disposer de codex version 0.154.0 ou ultérieure, qui fournit le connecteur codex exec-server.[3] Le serveur d'exécution ouvre une connexion sortante vers BMA et n'accepte aucune connexion entrante provenant du service.[2]

## Sécurité, résidence des données et limites d'accès de la préversion

Les applications s'authentifient auprès de BMA à l'aide d'identifiants de rôle AWS IAM et de la signature Signature Version 4 (SigV4) plutôt qu'avec une clé API OpenAI.[1][2] Comme AWS héberge les modèles OpenAI au sein d'Amazon Bedrock, BMA n'envoie aucune donnée de session ni aucune requête (prompt) à OpenAI.[4]

BMA stocke les éléments et événements de conversation chiffrés au repos dans la région AWS de la session jusqu'à ce que le client supprime celle-ci.[4] Par défaut, AWS chiffre les enregistrements stockés à l'aide d'une clé appartenant à AWS, tout en permettant aux comptes de fournir à la place une clé AWS KMS gérée par le client.[1][4] La suppression d'une session bloque immédiatement l'accès ; l'effacement complet débute au 28e jour et s'achève dans un délai de 31 jours.[4] AWS CloudTrail enregistre automatiquement les appels d'API de gestion de BMA, tandis que la journalisation des événements de données de session nécessite un sélecteur d'événements avancé et entraîne des frais distincts liés aux événements de données CloudTrail.[1][4]

La préversion comporte une limite importante : BMA ne sépare pas les utilisateurs au sein d'un même compte et d'une même région.[4] Toute personne disposant d'autorisations IAM pour les sessions et agents BMA dans cet espace peut consulter, utiliser et supprimer l'ensemble des sessions et des agents enregistrés, y compris ceux créés par d'autres utilisateurs.[4]

## Tarification, régions prises en charge et prérequis

Durant la préversion, AWS ne facture aucuns frais supplémentaires pour BMA lui-même.[2] Les clients paient les tarifs standards d'Amazon Bedrock pour l'inférence des modèles OpenAI.[2][7] Les comptes paient également les ressources AWS utilisées par leurs agents, notamment AgentCore Runtime, Amazon ECR, Amazon S3, CloudWatch Logs et les services réseau.[2] AWS précise que la tarification de BMA est susceptible d'évoluer lors de la disponibilité générale.[2]

AWS propose la préversion de BMA dans quatre régions :[2]

- USA Est (Virginie du Nord, us-east-1)[2]
- USA Est (Ohio, us-east-2)[2]
- USA Ouest (Oregon, us-west-2)[2]
- Asie-Pacifique (Mumbai, ap-south-1)[2]

La région Asie-Pacifique (Séoul) ne figure pas dans la liste des régions de la préversion.[2] Pour démarrer, il faut disposer d'un compte AWS dans une région prise en charge, d'un accès Bedrock aux modèles OpenAI et de deux rôles IAM.[1][3] Les clients désignent les modèles à l'aide d'un identifiant de profil d'inférence préfixé par une zone géographique, tel que us.openai.gpt-5.4 (États-Unis uniquement) ou global.openai.gpt-5.6-luna (toute région commerciale).[1][3] Dans la région de Mumbai, BMA n'accepte que les préfixes de profil d'inférence global et in.[3]

## Questions fréquentes

### Qu'est-ce qu'Amazon Bedrock Managed Agents for OpenAI ?

Amazon Bedrock Managed Agents for OpenAI (BMA) est un service AWS en préversion lancé le 28 décembre 2026, qui exécute la boucle d'agent Codex d'OpenAI sur Amazon Bedrock. AWS gère le stockage des conversations, le routage des outils et les appels aux modèles, tandis que les commandes s'exécutent sur une infrastructure de calcul contrôlée par le client. [1][2]

### Combien coûte Amazon Bedrock Managed Agents for OpenAI ?

AWS ne facture aucuns frais distincts pour BMA pendant la période de préversion. Les clients paient l'utilisation des modèles OpenAI aux tarifs d'Amazon Bedrock, ainsi que les ressources AWS telles qu'AgentCore Runtime, S3, CloudWatch Logs et le réseau. AWS indique que la tarification de BMA pourra évoluer lors de sa disponibilité générale. [2][7]

### Ai-je besoin d'une clé API OpenAI pour utiliser Amazon Bedrock Managed Agents ?

Non, les développeurs n'ont pas besoin d'une clé API OpenAI pour utiliser BMA. Les applications signent les requêtes avec des identifiants de rôle AWS IAM et SigV4, et AWS exécute les modèles OpenAI au sein d'Amazon Bedrock sans partager les données de session avec OpenAI. [2][4]

### Où Amazon Bedrock Managed Agents exécute-t-il les commandes et les outils ?

Les commandes et les outils locaux s'exécutent en dehors de la boucle gérée par Bedrock, dans un environnement d'exécution contrôlé par le client. Les équipes peuvent choisir de n'utiliser aucun environnement local pour les tâches purement distantes, une machine auto-hébergée exécutant codex 0.154.0 ou version ultérieure, ou un conteneur Amazon Bedrock AgentCore Runtime. [1][2][3]

### Amazon Bedrock Managed Agents for OpenAI est-il en disponibilité générale ?

Non, en décembre 2026, BMA est disponible en préversion et non en disponibilité générale. AWS propose cette préversion dans quatre régions : USA Est (Virginie du Nord, us-east-1), USA Est (Ohio, us-east-2), USA Ouest (Oregon, us-west-2) et Asie-Pacifique (Mumbai, ap-south-1) ; Séoul n'est pas incluse. [1][2]

### En quoi Bedrock Managed Agents for OpenAI diffère-t-il de Claude Managed Agents sur Bedrock ?

Amazon Bedrock Managed Agents for OpenAI exécute les modèles OpenAI à l'aide de la boucle d'agent Codex d'OpenAI. Claude Managed Agents for Amazon Bedrock, en préversion depuis le 1er décembre 2026, exécute les modèles Claude d'Anthropic. [1][6][8]

## Phrases citables

- AWS a lancé Amazon Bedrock Managed Agents for OpenAI (BMA) en préversion le 28 décembre 2026, exécutant la boucle d'agent Codex d'OpenAI sur Amazon Bedrock. [1]
- BMA expose des points de terminaison conformes à l'API Agents d'OpenAI sous /openai/v1/ et authentifie les appels via AWS IAM et SigV4 plutôt qu'avec une clé API OpenAI. [2]
- AWS ne facture aucuns frais BMA distincts pendant la préversion, facturant uniquement aux clients l'inférence des modèles OpenAI sur Bedrock et les ressources AWS telles qu'AgentCore Runtime, ECR, S3, CloudWatch Logs et le réseau. [2][7]
- La préversion de BMA est disponible dans quatre régions AWS : us-east-1, us-east-2, us-west-2 et ap-south-1 (Mumbai). [2]
- BMA conserve les données de conversation chiffrées dans la région AWS de la session sans les transmettre à OpenAI, rend les sessions supprimées immédiatement inaccessibles et achève leur effacement sous 31 jours. [4]
- Dans sa préversion, BMA ne propose aucune isolation par utilisateur, ce qui signifie que toute personne disposant d'un accès IAM aux sessions et agents BMA dans le même compte et la même région peut tous les consulter, les utiliser et les supprimer. [4]
- BMA exige des identifiants de profil d'inférence préfixés par zone géographique (Mumbai n'acceptant que les préfixes global. et in.) et requiert codex 0.154.0 ou version ultérieure pour les environnements d'exécution auto-hébergés. [3]

## Chronologie

- 2026-12-01: AWS annonce la préversion de Claude Managed Agents for Amazon Bedrock, un service similaire destiné aux modèles Claude d'Anthropic. [8]
- 2026-12-28: AWS lance Amazon Bedrock Managed Agents for OpenAI (BMA) en préversion dans quatre régions AWS. [1][2]

## Sources

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. publié 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (consulté 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (consulté 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (consulté 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (consulté 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (consulté 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. publié 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (consulté 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (consulté 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). publié 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (consulté 2026-12-29; tier 3: official site)

## Citer cette page

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." Version 42ed852a, 2026-12-29. https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai)
