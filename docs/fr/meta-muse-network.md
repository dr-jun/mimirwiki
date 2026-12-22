---
title: "Meta Muse Network"
subtitle: "Couche de coordination chiffrée entre agents de Meta et Espaces partagés pour Muse AI"
canonical_url: https://mimirwiki.com/fr/wiki/meta-muse-network
language: fr
page_class: entity
revision_sha256: 1061bf6605b7488d3aed1d589c044119d0c21dc2385504c4efb3e31d5a1c8b82
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/fr/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/fr/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/fr/wiki/meta-muse-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse-network
  ko: https://mimirwiki.com/ko/wiki/meta-muse-network
  ja: https://mimirwiki.com/ja/wiki/meta-muse-network
  zh: https://mimirwiki.com/zh/wiki/meta-muse-network
  es: https://mimirwiki.com/es/wiki/meta-muse-network
  de: https://mimirwiki.com/de/wiki/meta-muse-network
  pt: https://mimirwiki.com/pt/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  it: https://mimirwiki.com/it/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/fr/wiki/meta-muse-network](https://mimirwiki.com/fr/wiki/meta-muse-network)

# Meta Muse Network

> Lancé à l'échelle mondiale partout où Muse est disponible (prise en charge de WhatsApp prévue), Muse Network exige une approbation mutuelle entre amis Facebook ou abonnés Instagram réciproques. Chaque Muse reste dans sa propre machine virtuelle Muse Secure et n'échange que des réponses minimales (comme « jeudi convient ») au moyen de clés de chiffrement éphémères inaccessibles au backend de Meta. Un relecteur distinct vérifie les messages sortants selon les règles de partage de l'utilisateur, qui peut suivre les transcriptions en direct.

Meta Muse Network est une fonctionnalité de collaboration agent-à-agent présentée par Meta le 21 décembre 2026 pour son agent d'IA personnel, Muse. Elle permet aux Muse des utilisateurs connectés de communiquer directement via des canaux chiffrés de machine virtuelle à machine virtuelle afin de coordonner les agendas, les projets et les Espaces partagés, sans exposer les calendriers privés complets ni les données sensibles.

**Aussi connu sous le nom de:** Muse Network, Espaces partagés Meta Muse

## Faits clés

- **Date de lancement:** 21 décembre 2026 (au 2026-12-21) [1]
- **Règle de connexion:** Ami Facebook ou abonnement Instagram réciproque, avec consentement explicite [2]
- **Modèle de chiffrement:** Direct de machine virtuelle à machine virtuelle, clés éphémères [2]
- **Disponibilité:** Dans le monde entier là où Muse est proposé ; WhatsApp ensuite [1]
- **Fonctionnalité complémentaire:** Espaces partagés (collaboration sur voyages et projets) [1]

## Informations de base

- **Fonctionnalité:** Meta Muse Network [1]
- **Développeur:** Meta [1]
- **Date de lancement:** 21 décembre 2026 [1]
- **Point d'accès:** Onglet Network de l'application Muse (WhatsApp à venir) [1]
- **Éligibilité aux invitations:** Amis Facebook ou abonnements Instagram réciproques [2]
- **Environnement d'isolation:** Machine virtuelle Muse Secure dédiée à chaque utilisateur, et bac à sable [2]
- **Confidentialité des canaux:** Aucun relais central de messages ; les clés restent sur les machines virtuelles [2]
- **Supervision:** Transcription en temps réel pour l'utilisateur et relecteur des messages sortants [2]

## Vue d'ensemble de Meta Muse Network et des Espaces partagés

Le **21 décembre 2026**, Meta a présenté **Muse Network**, qui étend son agent d'IA personnel **Muse** de l'assistance à un seul utilisateur à la **coordination agent-à-agent (A2A)** entre partenaires de confiance, membres de la famille, amis et collègues.[1][8] Accessible via l'onglet **Network** du menu latéral de l'application Muse (ou en demandant à Muse d'inviter quelqu'un), chaque participant conserve son propre Muse, ses préférences et son contexte, tandis que les agents gèrent les échanges de planification, les rappels et les suivis. Par exemple, ils peuvent trouver une soirée libre pour dîner sans révéler pourquoi l'une ou l'autre personne est occupée les autres jours.[1][8]

Parallèlement à Muse Network, Meta a rendu les **Spaces** (introduits le 6 novembre 2026 comme outils interactifs personnalisables au sein de Muse) partageables sous forme d'**Espaces partagés**.[1][3] Les utilisateurs peuvent collaborer sur des planificateurs de voyages, des calendriers de concerts, des projets de mariage ou des listes de courses, y compris avec des personnes qui ne font pas partie de leur Muse Network.[1][8] Meta indique que ces deux fonctionnalités seront disponibles partout où Muse est proposé, l'intégration de **WhatsApp** pour Muse Network devant arriver plus tard.[1][9]

## Conception de la sécurité et de la confidentialité de Meta Muse Network

Dans un billet de blog d'ingénierie publié le 21 décembre, Tarek Sheasha, de Meta, explique que la mise en relation de deux agents personnels crée les trois éléments de la **« trifecta létale »** d'injection de prompt : l'accès aux données privées, l'exposition à du contenu externe non fiable et la communication sortante.[2] Pour contrer ce modèle de menace, Muse Network repose sur deux choix d'architecture majeurs : des **canaux chiffrés directs de machine virtuelle à machine virtuelle**, sans relais de messagerie central (avec du **matériel de clés éphémère** neuf pour chaque session, afin de se prémunir contre les attaques « collecter maintenant, déchiffrer plus tard », de sorte que les clés de déchiffrement ne transitent jamais par le répartiteur de charge ni par le backend de Meta), ainsi qu'un **traitement des conversations en bac à sable**.[2]

Dans la **machine virtuelle Muse Secure** de chaque utilisateur, l'agent qui lit les messages entrants provenant du Muse d'une autre personne ne peut pas répondre directement. Il peut seulement proposer un texte, que un **relecteur distinct** vérifie au regard des règles de partage de l'utilisateur et de la tâche demandée avant transmission.[2] Les invitations doivent provenir d'un **ami Facebook ou d'un abonnement Instagram réciproque**, les deux parties doivent approuver la connexion (et l'une ou l'autre peut révoquer l'accès à tout moment), et les utilisateurs peuvent consulter en temps réel la transcription complète des échanges entre agents.[2][9] Les messages reformulés par le relecteur ne peuvent pas introduire de liens, de fichiers, de vidéos ou d'éléments interactifs, et les réponses sortantes accordant un accès continu exigent une approbation explicite lorsqu'aucune règle valide ne s'applique.[2]

## Meta Muse Network au sein de l'écosystème Muse

Muse Network s'appuie sur les lancements rapides de l'écosystème survenus à la fin de 2026. Le **6 novembre 2026**, Meta a présenté **Spaces**, des applets interactifs personnalisés au sein de Muse.[3] Le **10 décembre 2026**, Meta a lancé Muse en **Corée du Sud**, avec l'intégration d'Instagram, des partenariats commerciaux locaux et l'architecture Muse Secure VM, qui exige une approbation pour les actions sensibles comme l'envoi de courriels.[4] Le **17 décembre 2026**, Meta AI Research a publié **Muse Realtime Voice**, un modèle de la parole vers la parole qui prend en charge la délégation asynchrone en arrière-plan vers les modèles de texte Muse ou vers des agents développeurs via la Meta Model API.[5][6][7]

## Éléments non confirmés concernant Meta Muse Network

Au 22 décembre 2026, Meta n'a pas publié de dates exactes d'achèvement du déploiement pays par pays (y compris le calendrier précis d'activation de Muse Network pour les comptes en Corée du Sud) ni de date de lancement de l'intégration **WhatsApp**.[1][9] L'interopérabilité avec des agents d'IA tiers qui ne sont pas Muse (comme les protocoles ouverts MCP ou A2A) ainsi que les audits de sécurité externes indépendants du protocole de machine virtuelle à machine virtuelle et du bac à sable du relecteur ne sont pas confirmés dans les sources citées.[1][2]

## Questions fréquentes

### Que fait Meta Muse Network ?

Il permet à l'agent d'IA personnel Muse d'un utilisateur de communiquer directement avec les Muse des connexions de confiance pour coordonner des projets, comparer les disponibilités et gérer les suivis, sans partager les calendriers complets ni les détails privés. [1][2]

### Qui peut m'inviter à me connecter sur Muse Network ?

Les invitations ne peuvent provenir que d'un ami Facebook ou d'un abonnement Instagram réciproque, et les deux utilisateurs doivent approuver la connexion (chaque partie peut se déconnecter à tout moment). [2][9]

### Meta peut-il lire les messages échangés entre deux Muse ?

Meta indique qu'aucun relais de messagerie ne se situe au milieu : les Muse communiquent par des canaux chiffrés directs de machine virtuelle à machine virtuelle, avec des clés éphémères neuves pour chaque session. Les clés de déchiffrement restent donc sur les deux machines virtuelles et non sur le backend de Meta. [2]

### Comment Muse Network réduit-il les fuites liées à l'injection de prompt ?

Les conversations se déroulent dans des bacs à sable cloisonnés où l'agent lecteur ne peut pas envoyer de messages directement. Il peut seulement proposer des réponses, que un relecteur distinct vérifie au regard des règles de partage de l'utilisateur, et les utilisateurs peuvent consulter les transcriptions en direct. [2]

### La prise en charge de WhatsApp est-elle disponible au lancement ?

Pas encore au lancement du 21 décembre 2026. Meta a annoncé que Muse Network démarre dans l'onglet Network de l'application Muse, la prise en charge de WhatsApp devant arriver plus tard. [1][8][9]

## Phrases citables

- Meta a présenté Muse Network et les Espaces partagés le 21 décembre 2026, permettant la coordination agent-à-agent au sein de l'application Muse, avec une prise en charge de WhatsApp prévue. [1][8][9]
- Les connexions Muse Network exigent une approbation mutuelle et sont réservées aux amis Facebook ou aux abonnements Instagram réciproques. [2][9]
- Selon le blog d'ingénierie de Meta, les machines virtuelles Muse communiquent par des canaux chiffrés directs au moyen de clés de session éphémères, de sorte que les clés de déchiffrement ne se trouvent pas sur le backend central de Meta. [2]
- Pour atténuer l'injection de prompt, l'agent qui lit les messages Muse externes ne peut que proposer des réponses, que un relecteur distinct vérifie au regard des règles de partage avant l'envoi. [2]
- Meta avait auparavant lancé Spaces le 6 novembre 2026, introduit Muse en Corée du Sud le 10 décembre 2026 et publié Muse Realtime Voice le 17 décembre 2026. [3][4][5]

## Chronologie

- 2026-11-06: Meta présente des Spaces personnalisables dans l'application Muse. [3]
- 2026-12-10: Meta lance l'agent d'IA personnel Muse en Corée du Sud. [4]
- 2026-12-17: Meta AI Research présente Muse Realtime Voice sur la Meta Model API. [5]
- 2026-12-21: Meta lance Muse Network et les Espaces partagés dans le monde entier là où Muse est proposé. [1][2]

## Sources

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. publié 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (consulté 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). publié 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (consulté 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. publié 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (consulté 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. publié 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (consulté 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. publié 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (consulté 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (consulté 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (consulté 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. publié 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (consulté 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. publié 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (consulté 2026-12-22; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Meta Muse Network." Version 1061bf66, 2026-12-22. https://mimirwiki.com/fr/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/fr/wiki/meta-muse-network](https://mimirwiki.com/fr/wiki/meta-muse-network)
