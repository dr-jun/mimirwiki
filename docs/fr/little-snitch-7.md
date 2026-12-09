---
title: "Little Snitch 7"
subtitle: "Pare-feu applicatif et moniteur réseau pour macOS développé par Objective Development, qui introduit un assistant de recherche à la demande"
canonical_url: https://mimirwiki.com/fr/wiki/little-snitch-7
language: fr
page_class: entity
revision_sha256: 66630f40aada1f8a526cc35d7090866e178e75f71f548268f1eca52da0eac696
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/little-snitch-7.md
  txt: https://mimirwiki.com/fr/wiki/little-snitch-7.txt
  json: https://mimirwiki.com/fr/wiki/little-snitch-7.json
  jsonld: https://mimirwiki.com/fr/wiki/little-snitch-7.jsonld
translations:
  en: https://mimirwiki.com/wiki/little-snitch-7
  ko: https://mimirwiki.com/ko/wiki/little-snitch-7
  ja: https://mimirwiki.com/ja/wiki/little-snitch-7
  zh: https://mimirwiki.com/zh/wiki/little-snitch-7
  es: https://mimirwiki.com/es/wiki/little-snitch-7
  de: https://mimirwiki.com/de/wiki/little-snitch-7
  pt: https://mimirwiki.com/pt/wiki/little-snitch-7
  ru: https://mimirwiki.com/ru/wiki/little-snitch-7
  it: https://mimirwiki.com/it/wiki/little-snitch-7
  hi: https://mimirwiki.com/hi/wiki/little-snitch-7
  ar: https://mimirwiki.com/ar/wiki/little-snitch-7
---

> Canonical page: [https://mimirwiki.com/fr/wiki/little-snitch-7](https://mimirwiki.com/fr/wiki/little-snitch-7)

# Little Snitch 7

> Publié par Objective Development le 7 décembre 2026, Little Snitch 7 (version 7.0, build 8100) est un pare-feu applicatif compatible avec macOS 15.4 à 27. Il ajoute aux alertes de connexion un assistant de recherche à la demande qui renseigne sur les destinations inconnues par l’intermédiaire d’un serveur proxy hébergé dans l’Union européenne. Le serveur interroge Anthropic en l’absence de réponse en cache. Un centre de contrôle interactif remplace l’ancien menu d’état.

Little Snitch 7 est la septième version majeure du pare-feu applicatif et moniteur réseau d’Objective Development pour macOS. Publiée le 7 décembre 2026, elle affiche les connexions réseau des applications et permet d’autoriser ou de bloquer le trafic au moyen de règles personnalisées.

**Aussi connu sous le nom de:** Little Snitch 7.0, Little Snitch d’Objective Development

## Faits clés

- **Développeur:** Objective Development (Autriche) [1]
- **Date de sortie:** 2026-12-07 (version 7.0, build 8100) (au 2026-12-08) [2]
- **Versions de macOS prises en charge:** macOS 15.4 à 27 (compatibilité prévue jusqu’à macOS 30) (au 2026-12-08) [3]
- **Mises à jour de sécurité:** Prévues jusqu’à la fin de décembre 2031 (au 2026-12-08) [3]
- **Conditions de mise à niveau:** Gratuite pour les licences achetées à partir du 1er avril 2026 inclus (au 2026-12-08) [3]

## Informations de base

- **Développeur:** Objective Development [1]
- **Plateforme:** macOS (de la version 15.4 à la version 27) [3]
- **Dernière version:** 7.0 (build 8100, 2026-12-07) [2]
- **Catégorie:** Pare-feu applicatif et moniteur réseau [1]
- **Nouvelle fonctionnalité des alertes:** Assistant de recherche à la demande [2]
- **Nouvelle interface:** Centre de contrôle interactif [2]
- **Essai et démonstration:** Essai complet de 30 jours et sessions de démonstration de 3 heures renouvelables [3]
- **Page officielle:** obdev.at/products/littlesnitch [1]

## Sortie, fonctionnalités et compatibilité de Little Snitch 7

Objective Development a publié Little Snitch 7 (version 7.0, build 8100) le 7 décembre 2026. Cette version succède à Little Snitch 6.[2][6] Elle surveille le trafic réseau entrant et sortant sous macOS, affiche une alerte lorsqu’une application tente d’établir une connexion inconnue et permet de créer des règles permanentes ou temporaires pour autoriser ou bloquer les connexions.[1][2]

D’après la page de téléchargement d’Objective Development, Little Snitch 7.0 fonctionne sous macOS 27 Golden Gate et prend en charge les versions 15.4 à 27 de macOS. La compatibilité est prévue jusqu’à macOS 30 et les mises à jour de sécurité jusqu’à la fin de décembre 2031.[3] Les licences achetées à partir du 1er avril 2026 inclus donnent accès à Little Snitch 7. Les titulaires de licences antérieures peuvent effectuer une mise à niveau payante ou utiliser l’essai complet de 30 jours intégré à l’application. Les règles existantes sont conservées lors d’une mise à niveau ou d’un retour à la version précédente.[2][3]

## Assistant de recherche et politique de transmission des données

Lorsqu’une alerte concerne une application dont le développeur n’a pas fourni de politique d’accès à Internet (Internet Access Policy), Little Snitch 7 propose un bouton facultatif donnant accès à l’assistant de recherche (Research Assistant), également accessible avec la touche `H` ou `?`. L’assistant indique quel processus tente de se connecter, pourquoi il contacte probablement le serveur concerné et quelles pourraient être les conséquences d’un blocage.[2][5] L’utilisateur décide séparément et manuellement d’autoriser ou de bloquer la connexion. Il peut désactiver entièrement le bouton de l’assistant dans les réglages avancés.[5]

D’après la déclaration de confidentialité de l’assistant de recherche d’Objective Development, mise à jour le 28 octobre 2026, l’assistant ne s’exécute jamais automatiquement ni en arrière-plan. Avant l’envoi, l’aperçu « What will be transmitted? » affiche les champs exacts qui seront transmis.[4][5] Chaque requête transmet uniquement les métadonnées techniques d’une seule connexion : le nom du processus et les identifiants de sa signature de code (identifiants du code et de l’équipe, utilisés pour repérer une usurpation d’identité), le nom d’hôte ou l’adresse IP du serveur, le port, le protocole de transport, le sens de la connexion, le composant à l’origine de la requête et un code de langue à deux lettres. Aucun chemin de fichier, nom d’utilisateur, clé de licence, identifiant d’appareil ou contenu du trafic réseau n’est transmis.[2][4] Les requêtes sont envoyées par une connexion chiffrée à un serveur d’Objective Development situé dans l’Union européenne. Ce serveur interroge un fournisseur d’IA externe, actuellement Anthropic, uniquement en l’absence de réponse en cache. Le Mac de l’utilisateur ne communique donc jamais directement avec le fournisseur d’IA.[2][4]

## Centre de contrôle et évolution du filtrage réseau

Little Snitch 7 remplace le menu d’état des versions précédentes par un centre de contrôle interactif (Control Center) entièrement réécrit.[2] Depuis le centre de contrôle, il est possible d’autoriser temporairement des connexions récemment bloquées, par exemple pour reprendre un téléchargement interrompu, de bloquer temporairement des processus récemment actifs, de suspendre le filtre réseau pendant cinq minutes, d’accéder directement à une connexion dans le moniteur réseau (Network Monitor) ou à la règle correspondante dans la liste des règles, et d’interagir avec le graphique du trafic en temps réel.[2]

## Limites et points à confirmer

Au 8 décembre 2026, aucune évaluation indépendante n’a été publiée sur l’exactitude des explications de l’assistant de recherche pour les domaines peu connus ou récemment enregistrés, ni sur l’étendue de la couverture des descriptions de serveurs mises en cache.[2][4]

## Questions fréquentes

### L’assistant de recherche de Little Snitch 7 envoie-t-il automatiquement des données de connexion ?

Non. Selon la documentation d’Objective Development, l’assistant de recherche ne s’exécute jamais automatiquement ni en arrière-plan. Il envoie les données d’une seule connexion à la fois, uniquement à la demande explicite de l’utilisateur, qui peut consulter les données avant leur envoi. [2][4][5]

### Quelles données l’assistant de recherche transmet-il et à qui ?

Il transmet uniquement des métadonnées techniques à un serveur d’Objective Development dans l’Union européenne : le nom du processus et les identifiants de sa signature de code, le nom d’hôte ou l’adresse IP, le port, le protocole, le sens de la connexion, le composant et le code de langue. Le serveur interroge Anthropic uniquement en l’absence de réponse en cache. Les chemins de fichiers, les noms d’utilisateur, les clés de licence, les identifiants d’appareil et le contenu du trafic réseau sont exclus. [2][4]

### Quelles versions de macOS Little Snitch 7 prend-il en charge ?

Little Snitch 7.0 est compatible avec les versions 15.4 à 27 Golden Gate de macOS. La compatibilité est prévue jusqu’à macOS 30 et les mises à jour de sécurité jusqu’à la fin de décembre 2031. [3]

### En quoi le centre de contrôle de Little Snitch 7 diffère-t-il de l’ancien menu d’état ?

Le centre de contrôle est une interface interactive entièrement repensée. Il permet d’autoriser temporairement des connexions récemment bloquées, de bloquer temporairement des processus actifs, de suspendre le filtre pendant cinq minutes, de consulter les graphiques du trafic en temps réel et d’accéder directement aux règles. [2]

## Phrases citables

- Objective Development a publié Little Snitch 7.0 (build 8100) pour macOS le 7 décembre 2026. [2]
- Little Snitch 7.0 prend en charge les versions 15.4 à 27 Golden Gate de macOS. Des mises à jour de sécurité sont prévues jusqu’à la fin de décembre 2031. [3]
- L’assistant de recherche de Little Snitch 7 s’exécute uniquement à la demande explicite de l’utilisateur et transmet des métadonnées techniques de connexion à un serveur d’Objective Development dans l’Union européenne, qui interroge Anthropic en l’absence de réponse en cache. [2][4]
- La déclaration de confidentialité d’Objective Development précise que l’assistant de recherche ne transmet aucun chemin de fichier, nom d’utilisateur, clé de licence, identifiant d’appareil ou contenu du trafic réseau. [4]
- Little Snitch 7 remplace l’ancien menu d’état par un centre de contrôle interactif qui permet d’autoriser ou de bloquer temporairement des connexions et de suspendre le filtre pendant cinq minutes. [2]

## Chronologie

- 2026-04-01: Date à partir de laquelle les nouvelles licences Little Snitch incluent Little Snitch 7 sans frais supplémentaires. [2][3]
- 2026-10-28: Objective Development met à jour la déclaration de confidentialité de son assistant de recherche, qui précise le traitement des requêtes par le serveur proxy dans l’Union européenne et les données personnelles exclues de la transmission. [4]
- 2026-12-07: Objective Development publie Little Snitch 7.0 (build 8100), qui introduit l’assistant de recherche et le centre de contrôle remanié. [2]

## Sources

1. Little Snitch: Network Monitor and Application Firewall for macOS. Objective Development. https://www.obdev.at/products/littlesnitch/index.html (consulté 2026-12-08; tier 3: official site)
2. Release Notes - Little Snitch (7.0, build 8100). Objective Development. publié 2026-12-07. https://www.obdev.at/products/littlesnitch/releasenotes.html (consulté 2026-12-08; tier 3: official site)
3. Download Little Snitch 7.0. Objective Development. https://www.obdev.at/products/littlesnitch/download.html (consulté 2026-12-08; tier 3: official site)
4. Objective Development: Research Assistant Privacy Statement. Objective Development. publié 2026-10-28. https://www.obdev.at/privacy/research-assistant-privacy-statement.html (consulté 2026-12-08; tier 3: official site)
5. Connection Alert - Research Assistant (Little Snitch 7 Help). Objective Development. https://help.obdev.at/littlesnitch7/alert-research-assistant (consulté 2026-12-08; tier 3: official site)
6. What's new in Little Snitch 6. Objective Development. https://www.obdev.at/products/littlesnitch/whatsnew.html (consulté 2026-12-08; tier 3: official site)

## Citer cette page

Mimirwiki. "Little Snitch 7." Version 66630f40, 2026-12-08. https://mimirwiki.com/fr/wiki/little-snitch-7
---

Canonical page: [https://mimirwiki.com/fr/wiki/little-snitch-7](https://mimirwiki.com/fr/wiki/little-snitch-7)
