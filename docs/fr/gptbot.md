---
title: "GPTBot"
subtitle: "Robot d’exploration du Web utilisé par OpenAI pour collecter des données d’entraînement destinées aux modèles de fondation d’IA générative"
canonical_url: https://mimirwiki.com/fr/wiki/gptbot
language: fr
page_class: entity
revision_sha256: 1cdc1e78093ba84d68f70c9e1a0ca4adb0cd32e5b9d4b0ceab4bed9c598d696c
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/gptbot.md
  txt: https://mimirwiki.com/fr/wiki/gptbot.txt
  json: https://mimirwiki.com/fr/wiki/gptbot.json
  jsonld: https://mimirwiki.com/fr/wiki/gptbot.jsonld
translations:
  en: https://mimirwiki.com/wiki/gptbot
  ko: https://mimirwiki.com/ko/wiki/gptbot
  ja: https://mimirwiki.com/ja/wiki/gptbot
  zh: https://mimirwiki.com/zh/wiki/gptbot
  es: https://mimirwiki.com/es/wiki/gptbot
  de: https://mimirwiki.com/de/wiki/gptbot
  pt: https://mimirwiki.com/pt/wiki/gptbot
  ru: https://mimirwiki.com/ru/wiki/gptbot
  it: https://mimirwiki.com/it/wiki/gptbot
  hi: https://mimirwiki.com/hi/wiki/gptbot
  ar: https://mimirwiki.com/ar/wiki/gptbot
---

> Canonical page: [https://mimirwiki.com/fr/wiki/gptbot](https://mimirwiki.com/fr/wiki/gptbot)

# GPTBot

> Fin 2026, GPTBot s’identifie par GPTBot/1.4 (+https://openai.com/gptbot) dans l’en-tête User-Agent. OpenAI publie ses plages IPv4 de sortie vérifiables à l’adresse openai.com/gptbot.json (18 blocs CIDR au 22 septembre 2026). Un site peut bloquer GPTBot dans son fichier robots.txt (RFC 9309) pour exclure la collecte à des fins d’entraînement tout en autorisant OAI-SearchBot (39 blocs IPv4) pour rester visible dans la recherche ChatGPT. L’IETF élabore également les spécifications AI Preferences (aipref) et Web Bot Auth, cette dernière portant sur les signatures cryptographiques.

GPTBot est le robot d'indexation Web automatisé principal exploité par OpenAI pour découvrir et récupérer des contenus Web publics susceptibles d'être utilisés pour entraîner des modèles de fondation d'intelligence artificielle générative. Il fonctionne aux côtés de trois agents utilisateurs distincts d'OpenAI ayant des rôles fonctionnels séparés : OAI-SearchBot (pour l'indexation de recherche de ChatGPT), OAI-AdsBot (pour la vérification des pages de destination publicitaires) et ChatGPT-User (pour la navigation en temps réel initiée par l'utilisateur et les actions des GPT personnalisés).

**Aussi connu sous le nom de:** GPTBot/1.4, OAI-SearchBot, OAI-AdsBot, ChatGPT-User

## Faits clés

- **Exploitant:** OpenAI (OpenAI OpCo, LLC) [1]
- **Identifiant User-Agent actuel:** GPTBot/1.4 (+https://openai.com/gptbot) (au 2026-11-23) [1]
- **Plages d’adresses IP publiées:** 18 préfixes IPv4 au format CIDR dans openai.com/gptbot.json (mis à jour le 22 septembre 2026) (au 2026-11-23) [2]
- **Autres agents OpenAI:** OAI-SearchBot/1.4 (recherche), OAI-AdsBot/1.0 (publicité), ChatGPT-User/1.0 (actions des utilisateurs) (au 2026-11-23) [1]

## Informations de base

- **Exploitant:** OpenAI [1]
- **Fonction principale:** Exploration des contenus publics du Web pour l’entraînement de modèles de fondation d’IA générative [1]
- **Chaîne User-Agent:** Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot) [1]
- **Liste de préfixes pour la vérification IP:** https://openai.com/gptbot.json (18 préfixes IPv4 au 22 septembre 2026) [2]
- **Robot d’indexation pour la recherche:** OAI-SearchBot/1.4 (https://openai.com/searchbot.json, 39 préfixes IPv4) [1]
- **Protocole d’exclusion:** Protocole d’exclusion des robots (Robots Exclusion Protocol, RFC 9309 de l’IETF / robots.txt) [5]
- **Spécifications en cours d’élaboration:** AI Preferences (aipref) et Web Bot Auth (webbotauth) de l’IETF [6]

## Présentation et classification des robots d’exploration d’OpenAI

Lancé par OpenAI en août 2023 et passé à la version 1.4 en 2026, **GPTBot** est le robot d’exploration qu’OpenAI utilise pour collecter des textes et des médias publics sur Internet afin d’entraîner et d’améliorer ses modèles de fondation d’IA générative [1]. Les éditeurs de sites souhaitent souvent distinguer la collecte de données d’entraînement, l’indexation par les moteurs de recherche, les vérifications de conformité publicitaire et la récupération de pages en temps réel à la demande d’un utilisateur. OpenAI répartit donc son trafic HTTP automatisé entre quatre agents utilisateurs, chacun disposant de règles `robots.txt` et de listes d’adresses IP qui lui sont propres [1] :

| Identifiant User-Agent | Version actuelle | Fonction et utilisation pour l’entraînement des modèles | URL de la liste de préfixes IP |
| --- | --- | --- | --- |
| `GPTBot` | `GPTBot/1.4` | Explore des contenus susceptibles de servir à l’entraînement des modèles de fondation d’IA générative d’OpenAI. Évite les contenus derrière un accès payant, les sources riches en données permettant d’identifier des personnes et les contenus contraires aux règles d’OpenAI [1]. | `https://openai.com/gptbot.json` (18 préfixes IPv4 au 22 septembre 2026) [2] |
| `OAI-SearchBot` | `OAI-SearchBot/1.4` | Indexe les sites pour afficher des liens et des résumés dans les fonctions de recherche de ChatGPT. Ne sert **pas** à entraîner les modèles de fondation d’OpenAI [1]. | `https://openai.com/searchbot.json` (39 préfixes IPv4 au 2 janvier 2026) [3] |
| `OAI-AdsBot` | `OAI-AdsBot/1.0` | Vérifie la qualité, la sécurité et la conformité aux règles des pages de destination des annonceurs. Ne sert **pas** à entraîner les modèles de fondation [1]. | Publiée dans la documentation d’OpenAI sur ses robots d’exploration [1] |
| `ChatGPT-User` | `ChatGPT-User/1.0` | Intervient lorsqu’un utilisateur demande à ChatGPT ou à un GPT personnalisé de récupérer une page Web précise en temps réel. Ne sert **pas** à la collecte passive de données pour l’entraînement des modèles de fondation [1]. | `https://openai.com/chatgpt-user.json` (mise à jour le 6 novembre 2026) [4] |

Fin 2026, la valeur complète de l’en-tête HTTP `User-Agent` envoyé par GPTBot est `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` [1].

## Refus de la collecte et contrôle de l’accès avec robots.txt

GPTBot respecte le protocole d’exclusion des robots, normalisé par la **RFC 9309 de l’IETF** [1][5]. Les administrateurs peuvent interdire à GPTBot de collecter des contenus sur l’ensemble d’un domaine ou limiter son accès à certains répertoires en ajoutant des règles `User-agent: GPTBot` au fichier `/robots.txt` de leur site [1][5].

OpenAI dissocie la collecte de données d’entraînement de l’indexation pour la recherche. Un éditeur qui souhaite exclure son site de l’entraînement des modèles d’IA tout en permettant que des liens vers ses pages soient cités dans la recherche ChatGPT peut bloquer `GPTBot` et autoriser explicitement `OAI-SearchBot` [1] :

```text User-agent: GPTBot Disallow: /

User-agent: OAI-SearchBot Allow: / ```

OpenAI indique qu’après une modification des règles du fichier `robots.txt` d’un site, il peut s’écouler environ 24 heures avant que son réseau de robots mette à jour les règles en cache et cesse d’envoyer des requêtes [1].

## Vérification des adresses IP et authentification cryptographique des robots Web

Des robots de collecte tiers usurpent régulièrement l’identifiant `GPTBot` dans leurs en-têtes HTTP. L’en-tête `User-Agent` seul ne suffit donc pas pour appliquer des règles de pare-feu ou établir des statistiques de trafic [1][8]. OpenAI publie des listes de préfixes IP au format JSON, lisibles par machine, pour permettre aux opérateurs de réseaux et aux réseaux de diffusion de contenu (CDN) de vérifier l’origine du trafic au niveau IP [1][2][3][4] : - **`gptbot.json`** : contient 18 blocs IPv4 au format CIDR, dont `20.171.206.0/24`, `52.230.152.0/24`, `20.168.17.192/28`, `172.182.202.0/25`, `172.182.204.0/24` et `172.182.214.0/24`, à la date de création indiquée par l’horodatage `2026-09-22T00:00:00Z` [2]. - **`searchbot.json`** : contient 39 blocs IPv4 au format CIDR à la date indiquée par l’horodatage `2026-01-02T07:01:00.000000Z` [3]. - **`chatgpt-user.json`** : contient plusieurs dizaines de blocs IPv4 de sortie régionaux au format CIDR, mis à jour à la date indiquée par l’horodatage `2026-11-06T00:00:00Z` [4].

En complément des listes d’adresses IP autorisées, des fournisseurs de services de sécurité en périphérie de réseau, comme Cloudflare, et le **groupe de travail Web Bot Auth (`webbotauth`) de l’IETF** ont introduit pour les agents automatisés les signatures cryptographiques de messages HTTP, fondées sur la RFC 9421 [7][8]. Les robots d’exploration et agents d’IA vérifiés ajoutent les en-têtes `Signature` et `Signature-Input`. La signature se vérifie au moyen d’une clé Ed25519 ou RSA figurant dans un répertoire public. Les serveurs d’origine et les pare-feu d’applications Web (WAF) peuvent ainsi vérifier cryptographiquement l’identité du robot sans dépendre de la consultation de plages IP, une méthode sujette aux erreurs [7][8].

## AI Preferences (aipref) de l’IETF et effets sur l’écosystème du Web

L’essor rapide des robots qui collectent des données pour l’entraînement de l’IA a suscité un débat sur la pertinence de `robots.txt` pour exprimer des règles relatives au droit d’auteur et à l’utilisation de contenus pour l’apprentissage automatique. Conçu en 1994, ce fichier visait à éviter que les robots d’indexation ne surchargent les serveurs, tout en permettant aux sites de bénéficier du trafic apporté en retour par les moteurs de recherche [5][6].

Pour répondre à ce besoin, l’IETF a chargé son **groupe de travail AI Preferences (`aipref`)** de normaliser un vocabulaire lisible par machine et des mécanismes permettant d’associer aux contenus numériques des préférences sur les usages autorisés ou refusés pour les systèmes d’IA [6]. Les spécifications en cours, dont `draft-ietf-aipref-vocab` (vocabulaire pour exprimer des préférences d’utilisation par l’IA) et `draft-ietf-aipref-attach` (mécanismes permettant d’associer ces préférences aux contenus par des extensions de `robots.txt` et des en-têtes HTTP `Content-Usage`), distinguent le traitement automatisé général, l’entraînement des modèles de fondation (`train-ai` / `ai`) et l’utilisation de contenus comme sources pour la recherche ou l’inférence [6]. Les données de télémétrie réseau publiées par Cloudflare dans ses rapports sur le trafic lié à l’IA indiquent par ailleurs que `GPTBot` figure régulièrement parmi les robots d’IA qui génèrent le plus de trafic dans le monde, aux côtés de Bytespider, ClaudeBot et Google-Extended. Ces volumes favorisent l’adoption à grande échelle de services de contrôle de l’exploration par les robots d’IA et de dispositifs de facturation par requête d’exploration [8].

## Questions fréquentes

### Quelle est la différence entre GPTBot et OAI-SearchBot ?

GPTBot (GPTBot/1.4) explore les pages Web publiques pour collecter des données d’entraînement destinées aux modèles de fondation d’IA générative d’OpenAI. OAI-SearchBot (OAI-SearchBot/1.4) explore les sites uniquement pour les indexer et afficher des liens vers leurs pages dans les fonctions de recherche de ChatGPT. Il ne sert pas à entraîner les modèles de fondation d’OpenAI. [1]

### Comment un site peut-il bloquer GPTBot tout en restant visible dans la recherche ChatGPT ?

L’administrateur peut ajouter au fichier /robots.txt à la racine du site un bloc contenant « User-agent: GPTBot » suivi de « Disallow: / » et un autre contenant « User-agent: OAI-SearchBot » suivi de « Allow: / ». OpenAI ne peut alors plus collecter le contenu du site pour l’entraînement de ses modèles, tandis que les pages restent accessibles pour l’indexation et peuvent être citées dans les réponses de recherche de ChatGPT. [1][5]

### Comment vérifier qu’une requête attribuée à GPTBot provient bien d’OpenAI ?

Les administrateurs peuvent comparer l’adresse IP source de la requête aux blocs CIDR officiels publiés par OpenAI à l’adresse https://openai.com/gptbot.json (18 préfixes IPv4 en septembre 2026). Ils peuvent aussi utiliser les mécanismes de vérification des robots proposés par les CDN et les signatures de messages HTTP normalisées dans le cadre de Web Bot Auth de l’IETF. [1][2][7][8]

### Qu’est-ce que ChatGPT-User et pourquoi fonctionne-t-il différemment de GPTBot ?

ChatGPT-User (ChatGPT-User/1.0) intervient en temps réel lorsqu’un utilisateur demande à ChatGPT ou à une action d’un GPT personnalisé de consulter une URL précise. Ses adresses IP de sortie sont publiées séparément à l’adresse https://openai.com/chatgpt-user.json. Ses requêtes ne servent pas à la collecte passive de données pour l’entraînement des modèles de fondation. [1][4]

### Quelles normes de l’IETF encadrent les robots d’exploration d’IA comme GPTBot ?

La RFC 9309 de l’IETF, qui définit le protocole d’exclusion des robots, régit la manière dont GPTBot respecte les règles de robots.txt. Le groupe de travail AI Preferences (aipref) de l’IETF élabore un vocabulaire normalisé (draft-ietf-aipref-vocab) et des règles permettant d’exprimer le refus de l’entraînement d’IA via HTTP ou robots.txt. Le groupe de travail Web Bot Auth (webbotauth) normalise l’authentification cryptographique des robots. [5][6][7]

## Phrases citables

- OpenAI répartit son trafic Web entre quatre agents utilisateurs distincts : GPTBot/1.4 (entraînement des modèles), OAI-SearchBot/1.4 (indexation pour la recherche), OAI-AdsBot/1.0 (vérification des pages de destination publicitaires) et ChatGPT-User/1.0 (requêtes déclenchées par les utilisateurs). [1]
- La liste officielle des plages IP de GPTBot publiée par OpenAI (https://openai.com/gptbot.json) contient 18 préfixes IPv4 au format CIDR depuis sa mise à jour du 22 septembre 2026. [2]
- La liste officielle des plages IP d’OAI-SearchBot publiée par OpenAI (https://openai.com/searchbot.json) contient 39 préfixes IPv4 au format CIDR depuis sa mise à jour du 2 janvier 2026. [3]
- Bloquer GPTBot dans robots.txt empêche OpenAI d’explorer un site pour entraîner ses modèles de fondation, tandis qu’autoriser OAI-SearchBot permet de conserver l’indexation dans les résultats de recherche de ChatGPT. [1][5]
- Le groupe de travail AI Preferences (aipref) de l’IETF élabore draft-ietf-aipref-vocab et draft-ietf-aipref-attach pour normaliser l’expression, sous une forme lisible par machine, des préférences relatives à l’entraînement et aux autres usages par l’IA. [6]

## Chronologie

- 2022-09: L’IETF publie la RFC 9309, qui normalise le protocole d’exclusion des robots (robots.txt). [5]
- 2023-08: OpenAI lance GPTBot, permet aux sites de bloquer son accès via robots.txt et publie ses plages d’adresses IP de sortie. [1]
- 2024-07: OpenAI introduit OAI-SearchBot pour dissocier l’indexation pour la recherche de la collecte effectuée par GPTBot pour l’entraînement des modèles de fondation. [1]
- 2026-01-02: OpenAI met à jour searchbot.json, qui répertorie désormais 39 blocs IPv4 au format CIDR pour OAI-SearchBot. [3]
- 2026-09-22: OpenAI porte à 18 le nombre de préfixes IPv4 au format CIDR dans gptbot.json lors du passage de GPTBot à l’identifiant User-Agent GPTBot/1.4. [1][2]
- 2026-11-06: OpenAI met à jour dans chatgpt-user.json les plages d’adresses IPv4 de sortie utilisées pour la navigation en temps réel à la demande des utilisateurs de ChatGPT. [4]

## Sources

1. Overview of OpenAI Crawlers (GPTBot/1.4, OAI-SearchBot/1.4, OAI-AdsBot/1.0, ChatGPT-User/1.0). OpenAI Platform Documentation. https://platform.openai.com/docs/bots (consulté 2026-11-23; tier 3: official site)
2. OpenAI GPTBot Official IPv4 CIDR Prefix Manifest (gptbot.json). OpenAI. publié 2026-09-22. https://openai.com/gptbot.json (consulté 2026-11-23; tier 3: official site)
3. OpenAI OAI-SearchBot Official IPv4 CIDR Prefix Manifest (searchbot.json). OpenAI. publié 2026-01-02. https://openai.com/searchbot.json (consulté 2026-11-23; tier 3: official site)
4. OpenAI ChatGPT-User Official IPv4 CIDR Prefix Manifest (chatgpt-user.json). OpenAI. publié 2026-11-06. https://openai.com/chatgpt-user.json (consulté 2026-11-23; tier 3: official site)
5. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publié 2022-09. https://www.rfc-editor.org/rfc/rfc9309 (consulté 2026-11-23; tier 1: government or public registry)
6. IETF AI Preferences (aipref) Working Group Charter and Active Drafts (draft-ietf-aipref-vocab, draft-ietf-aipref-attach). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (consulté 2026-11-23; tier 1: government or public registry)
7. IETF Web Bot Auth (webbotauth) Working Group Charter. Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (consulté 2026-11-23; tier 1: government or public registry)
8. From Googlebot to GPTBot: Who's Crawling Your Site and Cryptographic Bot Verification. Cloudflare. publié 2025-05. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (consulté 2026-11-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "GPTBot." Version 1cdc1e78, 2026-11-24. https://mimirwiki.com/fr/wiki/gptbot
---

Canonical page: [https://mimirwiki.com/fr/wiki/gptbot](https://mimirwiki.com/fr/wiki/gptbot)
