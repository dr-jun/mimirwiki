---
title: "Lumo Code"
subtitle: "Agent d’IA de programmation open source pour le terminal, développé par Proton, société établie en Suisse, et axé sur la confidentialité"
canonical_url: https://mimirwiki.com/fr/wiki/lumo-code
language: fr
page_class: entity
revision_sha256: e2b64150773d302c90d8e1300638402f6f9711ea2644f1706fb977e21bab467c
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/lumo-code.md
  txt: https://mimirwiki.com/fr/wiki/lumo-code.txt
  json: https://mimirwiki.com/fr/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/fr/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/fr/wiki/lumo-code](https://mimirwiki.com/fr/wiki/lumo-code)

# Lumo Code

> Présenté par Proton le 10 décembre 2026, Lumo Code est un agent d’IA de programmation open source pour le terminal. Il s’appuie sur une infrastructure en Suisse et dans l’Union européenne, une synchronisation des sessions avec chiffrement à accès nul et des contrôles d’autorisation stricts. Il prend en charge le modèle par défaut Lumo 2.0 Max de Proton, avec 50 dollars de crédits API par mois sur Lumo Ultra, ainsi que les clés API externes (OpenAI, OpenRouter) et les serveurs locaux (Ollama, LM Studio).

Lumo Code est un agent d’IA de programmation open source pour le terminal, présenté le 10 décembre 2026 par Proton, société établie en Suisse, en même temps que l’API Lumo compatible avec OpenAI. Sous macOS, Windows et Linux, il lit, modifie et teste le code des projets. Il propose des modes d’autorisation, la vérification des sessions par signature et la synchronisation chiffrée avec le compte.

**Aussi connu sous le nom de:** Proton Lumo Code, 루모 코드

## Faits clés

- **Développeur:** Proton AG (Suisse) [1]
- **Date d’annonce:** 2026-12-10 [1]
- **Plateformes:** macOS, Windows, Linux (terminal et éditeurs compatibles ACP) [1]
- **Modèle par défaut:** Lumo 2.0 Max (clés API personnelles et serveurs locaux également pris en charge) [1]
- **Modes d’autorisation:** ask (par défaut), auto-edit, plan, yolo [5]

## Informations de base

- **Nom du produit:** Lumo Code [2]
- **Développeur:** Proton AG (Suisse) [1]
- **Date de sortie:** 10 décembre 2026 [1]
- **Distribution:** Open source (programme d’installation en ligne de commande) [2]
- **Infrastructure (modèles Lumo):** Suisse et Union européenne [1]
- **Fournisseurs intégrés:** lumo, openai, openrouter, ollama, lmstudio, mock [3]
- **Crédits API inclus:** 50 dollars par mois avec Lumo Ultra [1]
- **Vérification des sessions:** Journal chaîné par hachage et signé avec Ed25519 (lumo verify) [7]

## Présentation de Lumo Code et lancement en décembre 2026

Proton, entreprise suisse spécialisée dans la confidentialité, a lancé **Lumo Code** et l’**API Lumo** le 10 décembre 2026, en publiant ses outils de développement internes sous forme de logiciels open source pour macOS, Windows et Linux.[1] Depuis un répertoire de projet, ainsi que dans les éditeurs compatibles avec l’Agent Client Protocol (ACP), comme Zed, Lumo Code lit des fichiers, modifie du code, exécute des commandes et des tests, consulte les instructions du projet dans `AGENTS.md` ou `CLAUDE.md` et se connecte à des outils externes via des serveurs du Model Context Protocol (MCP), notamment pour GitHub, Slack, Jira, Sentry et Proton Mail.[1] Il rejoint des agents tels qu’[OpenAI Codex](https://mimirwiki.com/fr/wiki/openai-codex), [Cursor](https://mimirwiki.com/fr/wiki/cursor) et [Sakana Code](https://mimirwiki.com/fr/wiki/sakana-code).

Proton associe Lumo Code à l’API Lumo compatible avec OpenAI et indique que **Lumo Ultra** comprend **50 dollars de crédits API par mois**, à partager entre Lumo Code et les applications personnalisées.[1][2]

## Fournisseurs de modèles, abonnements et chiffrement dans Lumo Code

Selon Proton, les requêtes traitées par les modèles Lumo, dont `Lumo 2.0 Max` est le modèle par défaut, sont exécutées sur une infrastructure située en Suisse et dans l’Union européenne, ne servent jamais à entraîner des modèles et bénéficient du chiffrement de bout en bout U2L de Proton entre le client et Lumo.[1][3] La connexion directe avec un compte Proton est proposée avec les offres compatibles (Lumo Ultra, les offres Lumo pour les entreprises ou Proton Visionary). Toutes les offres Lumo permettent de configurer ses propres clés API ou des serveurs locaux, avec notamment `openai`, `openrouter`, `ollama` et `lmstudio`, ainsi qu’un mode hors ligne `mock`.[3]

Les requêtes envoyées à des fournisseurs tiers externes ne bénéficient **pas** du chiffrement U2L et sont soumises aux conditions de confidentialité du fournisseur concerné.[3] Un **mode de confidentialité** facultatif remplace localement les données sensibles, comme les adresses e-mail, les numéros de carte et les clés, par des marqueurs avant l’envoi de la requête, puis rétablit les valeurs d’origine à la réception de la réponse.[2][3]

## Modes d’autorisation et demandes de confirmation dans Lumo Code

Lumo Code limite la lecture et l’écriture de fichiers au dossier de projet depuis lequel il a été lancé. Il propose quatre modes d’autorisation, que l’on peut faire défiler avec `Shift+Tab` :[1][5]

| Mode | Lecture de fichiers | Modification de fichiers | Exécution de commandes |
| --- | --- | --- | --- |
| `ask` (par défaut) | Oui | Demande préalable | Demande préalable |
| `auto-edit` | Oui | Oui | Demande préalable |
| `plan` | Oui | Non | Non |
| `yolo` | Oui | Oui | Oui |

Selon la documentation de Proton, les commandes à haut risque telles que `rm -rf`, `sudo`, `doas`, `curl ... \| sh`, `git push --force`, `git reset --hard`, `git clean -fdx`, `git checkout .`, `dd`, `mkfs` et `chmod 777` nécessitent toujours une confirmation, même en mode `yolo` ou après avoir appuyé sur `a` pour accorder une autorisation valable pour la session.[5] Dès qu’une session lit un contenu externe (page web, résultat MCP, recherche sur le web ou sortie d’une commande réseau), Lumo Code demande une confirmation avant toute commande shell, toute récupération d’URL, tout appel MCP qui dépasse la lecture seule et toute modification de fichier, jusqu’à la fin de la session. Cette mesure vise à réduire le risque d’injection d’instructions (prompt injection), avec une exception permettant de réutiliser à l’identique les liens trouvés dans une page récupérée, jusqu’à 20 fois.[5] Proton recommande d’exécuter Lumo Code dans un environnement isolé, comme un conteneur, une machine virtuelle (VM) ou un conteneur de développement.[5]

## Sessions, revue du code et vérification des signatures dans Lumo Code

Les journaux de session locaux sont enregistrés **en texte brut** dans `~/.lumo/sessions/<project>/`. Toute personne disposant d’un accès en lecture au dossier personnel de l’utilisateur peut donc les consulter.[6] Lorsque l’utilisateur est connecté à un compte Lumo, sauf s’il utilise `--no-sync`, `LUMO_NO_SYNC=1` ou `LUMO_API_KEY`, les messages terminés sont chiffrés sur son ordinateur avec une clé propre au projet avant d’être synchronisés avec son compte pour être consultables dans les applications Lumo. Les sorties d’outils de plus de 8 Ko sont tronquées dans les copies synchronisées et conservées intégralement en local.[6] Les utilisateurs peuvent reprendre une session (`lumo -c`, `lumo -r`), créer une branche (`/fork`, `/rewind`) et échanger des messages entre sessions locales actives (`/peers`).[6]

`Ctrl+R` (ou `/review`) ouvre une vue unifiée ou côte à côte des modifications apportées par l’agent, avec des fonctions de commentaire en ligne et d’annulation des modifications.[7] Chaque session tient un journal dont les entrées sont chaînées par hachage et signées avec une clé Ed25519 locale (`~/.lumo/keys/device.ed25519`). La commande `lumo verify` (ou `/verify`) permet de vérifier ce journal et les journaux liés des sous-agents, ainsi que de contrôler si les fichiers écrits correspondent toujours à ce que l’agent a produit.[7]

## Points non confirmés concernant Lumo Code

Au 20 décembre 2026, toutes les informations citées sur les aspects techniques, le chiffrement et les abonnements proviennent exclusivement du blog officiel, des pages d’assistance et des guides pour développeurs de Proton.[1][2][3] L’existence d’audits indépendants de sécurité ou de confidentialité qui vérifieraient les affirmations de Proton sur le chiffrement, l’existence d’évaluations comparatives de la qualité du code produit en conditions réelles face aux agents concurrents et les éventuelles modifications futures de l’admissibilité aux abonnements ou des niveaux de crédits API restent à confirmer.[1][3]

## Questions fréquentes

### Qu’est-ce que Lumo Code ?

Lumo Code est un agent d’IA de programmation open source pour le terminal, lancé le 10 décembre 2026 par Proton, société établie en Suisse, en même temps que l’API Lumo compatible avec OpenAI. Il fonctionne sous macOS, Windows et Linux. [1]

### Comment Lumo Code stocke-t-il les sessions en local et dans le compte synchronisé ?

Les journaux de session locaux sont enregistrés en texte brut dans ~/.lumo/sessions/<project>/. Les copies synchronisées avec le compte sont chiffrées en local avec une clé propre au projet avant leur envoi, et les sorties d’outils dépassant 8 Ko y sont tronquées. L’utilisation de --no-sync, de LUMO_NO_SYNC=1 ou de LUMO_API_KEY désactive la synchronisation avec le compte. [6]

### Que se passe-t-il après la lecture d’une page web ou d’un résultat MCP externe par Lumo Code ?

Pour réduire le risque d’injection d’instructions, Lumo Code demande une confirmation avant d’exécuter des commandes, de récupérer des URL, d’appeler des outils MCP qui dépassent la lecture seule ou de modifier des fichiers, jusqu’à la fin de la session, même en mode auto-edit ou yolo. Les liens récupérés peuvent toutefois être réutilisés à l’identique jusqu’à 20 fois. [5]

### Comment fonctionne lumo verify ?

Chaque session consigne des entrées chaînées par hachage et signées avec une clé Ed25519 locale (~/.lumo/keys/device.ed25519). La commande lumo verify vérifie que les entrées n’ont été ni modifiées ni réordonnées, contrôle les journaux liés des sous-agents et vérifie que les fichiers modifiés correspondent toujours à ce que l’agent a écrit. [7]

## Phrases citables

- Le 10 décembre 2026, Proton a présenté Lumo Code et l’API Lumo compatible avec OpenAI comme des outils open source pour macOS, Windows et Linux. [1]
- Lumo Ultra comprend 50 dollars de crédits API par mois, à partager entre Lumo Code et les applications personnalisées. Les offres compatibles permettent de se connecter directement avec un compte Proton. [1][3]
- Selon Proton, les requêtes adressées aux modèles Lumo sont traitées en Suisse et dans l’Union européenne, ne servent pas à entraîner des modèles et bénéficient du chiffrement U2L. Les appels à des fournisseurs tiers sont soumis aux politiques de ces fournisseurs. [1][3]
- Lumo Code propose quatre modes d’autorisation (ask, auto-edit, plan, yolo) et demande toujours une confirmation pour les commandes destructrices telles que rm -rf, sudo et git push --force. [5]
- Les journaux de session locaux dans ~/.lumo/sessions/<project>/ sont en texte brut. Les copies synchronisées avec le compte sont chiffrées en local et les sorties d’outils y sont limitées à 8 Ko. [6]
- Chaque session conserve un journal chaîné par hachage et signé avec une clé Ed25519 locale propre à l’appareil. Ce journal est vérifiable avec lumo verify. [7]
- Au 20 décembre 2026, les audits indépendants de confidentialité, les évaluations comparatives des performances de programmation et les futures modifications des offres restent à confirmer. [1][3]

## Chronologie

- 2026-12-10: Proton annonce Lumo Code et l’API Lumo comme des produits open source, parallèlement à Lumo Ultra (50 dollars de crédits API par mois). [1]

## Sources

1. Lumo Code and API: Private AI for coding and building. Proton. publié 2026-12-10. https://proton.me/blog/lumo-code-api (consulté 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (consulté 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (consulté 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (consulté 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (consulté 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (consulté 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (consulté 2026-12-20; tier 3: official site)

## Citer cette page

Mimirwiki. "Lumo Code." Version e2b64150, 2026-12-20. https://mimirwiki.com/fr/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/fr/wiki/lumo-code](https://mimirwiki.com/fr/wiki/lumo-code)
