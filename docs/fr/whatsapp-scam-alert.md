---
title: "WhatsApp Scam Alert"
subtitle: "Fonctionnalité de sécurité facultative sur l'appareil avertissant des messages potentiellement frauduleux d'inconnus"
canonical_url: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
language: fr
page_class: entity
revision_sha256: 41526bc2de05bb093a401be898245311fa81a19b00d6602835cd6f7cf727a0c6
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert.md
  txt: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert.txt
  json: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert.json
  jsonld: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert.jsonld
translations:
  en: https://mimirwiki.com/wiki/whatsapp-scam-alert
  ko: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
  ja: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
  zh: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
  es: https://mimirwiki.com/es/wiki/whatsapp-scam-alert
  de: https://mimirwiki.com/de/wiki/whatsapp-scam-alert
  pt: https://mimirwiki.com/pt/wiki/whatsapp-scam-alert
  ru: https://mimirwiki.com/ru/wiki/whatsapp-scam-alert
  it: https://mimirwiki.com/it/wiki/whatsapp-scam-alert
  hi: https://mimirwiki.com/hi/wiki/whatsapp-scam-alert
  ar: https://mimirwiki.com/ar/wiki/whatsapp-scam-alert
---

> Canonical page: [https://mimirwiki.com/fr/wiki/whatsapp-scam-alert](https://mimirwiki.com/fr/wiki/whatsapp-scam-alert)

# WhatsApp Scam Alert

> Lancée publiquement le 8 décembre 2026 après un aperçu technique en version bêta en août 2026, la fonctionnalité WhatsApp Scam Alert fonctionne entièrement sur le téléphone de l'utilisateur : aucun texte de message ne quitte l'appareil pour être classifié ni n'est signalé automatiquement à WhatsApp ou à Meta. Lorsqu'elle est activée dans Paramètres > Compte > Scam Alert, elle met en pause les discussions suspectes provenant de contacts inconnus, affiche des informations contextuelles sur l'expéditeur telles que sa région et les groupes communs, et permet de bloquer et signaler le contact ou de marquer la discussion comme fiable. Le déploiement débute dans les pays largement anglophones, avec d'autres langues prévues pour 2027.

WhatsApp Scam Alert est une fonctionnalité de sécurité facultative exécutée sur l'appareil, annoncée par Meta et WhatsApp le 8 décembre 2026, qui utilise un modèle local d'apprentissage automatique pour avertir les utilisateurs lorsqu'un message entrant provenant d'un expéditeur inconnu peut être une escroquerie, tout en préservant le chiffrement de bout en bout.

**Aussi connu sous le nom de:** Alerte aux arnaques sur WhatsApp, Scam Alert sur l'appareil WhatsApp

## Faits clés

- **Développeur:** Meta / WhatsApp [1]
- **Lancement public:** 8 décembre 2026 [1]
- **Modèle de traitement:** Classification ML facultative sur l'appareil [2]
- **Chemin d'activation:** Paramètres > Compte > Scam Alert [1]
- **Déploiement initial:** Pays largement anglophones (au 2026-12-13) [1]

## Informations de base

- **Plateforme:** WhatsApp (Meta) [1]
- **Aperçu bêta:** 12 août 2026 (Meta Engineering) [2]
- **Date de lancement:** 8 décembre 2026 [1]
- **Mode par défaut:** Facultatif (activation volontaire) [1]
- **Architecture de confidentialité:** ML sur l'appareil ; chiffrement de bout en bout [2]
- **Extension linguistique:** Autres langues prévues pour 2027 [1]

## Fonctionnement de WhatsApp Scam Alert

Le 8 décembre 2026, Meta a officiellement lancé Scam Alert sur WhatsApp à la suite d'annonces plus larges d'outils anti-escroquerie en mars 2026 et d'un aperçu technique en août 2026.[1][2][6] Lorsqu'elle est activée par l'utilisateur (`Paramètres` > `Compte` > `Scam Alert`), la fonctionnalité évalue les messages provenant d'expéditeurs inconnus à l'aide d'un classificateur d'apprentissage automatique exécuté sur l'appareil.[1][2][4]

Si le modèle détecte une escroquerie probable, Scam Alert met la discussion en pause et affiche un contexte supplémentaire, comme la provenance du message et les éventuels groupes en commun.[1][5] L'utilisateur choisit ensuite de bloquer et signaler l'expéditeur ou de marquer la discussion comme fiable pour poursuivre la conversation, avec la possibilité facultative de partager un faux positif avec WhatsApp afin d'améliorer la détection.[1]

## Chiffrement de bout en bout et conception sur l'appareil

Dans son article technique du 12 août 2026, Meta Engineering a expliqué que Scam Alert exécute la classification de texte entièrement sur le matériel mobile, de sorte qu'aucun contenu de message personnel ne quitte l'appareil pour être analysé et que rien n'est automatiquement signalé à WhatsApp, à Meta ou à des tiers.[2] Les messages personnels restent chiffrés de bout en bout, afin que personne en dehors de la discussion, y compris WhatsApp, ne puisse les lire.[1][2]

Meta a publié cette architecture parallèlement à son déploiement bêta et a sollicité son programme de primes aux bogues ainsi que des chercheurs externes en sécurité pour vérifier les garanties de confidentialité sur l'appareil.[2]

## Déploiement initial et coopération contre la fraude

Meta a indiqué le 8 décembre 2026 que Scam Alert est d'abord déployé dans les pays où l'anglais est largement parlé, avec une extension à d'autres langues prévue pour l'année suivante (2027).[1][4][5] Le même jour, le Securities and Exchange Board of India (SEBI) a mis en avant la collaboration en matière de prévention de la fraude financière en Inde dans le cadre plus large de la lutte contre les escroqueries sur les plateformes de messagerie.[3]

WhatsApp positionne Scam Alert comme une couche de sécurité supplémentaire s'ajoutant aux contrôles existants tels que les restrictions d'invitation aux groupes, la mise en sourdine des appels inconnus et la vérification en deux étapes.[1]

## Performances non confirmées et portée du déploiement

Bien que Meta indique que Scam Alert peut occasionnellement déclencher des avertissements sur des discussions légitimes (permettant aux utilisateurs de les marquer comme fiables), les documents officiels ne divulguent pas de taux quantitatifs de détection ni de faux positifs.[1][2] Au 13 décembre 2026, les calendriers exacts de disponibilité par pays, par langue et par appareil au-delà du lancement initial en anglais restent non confirmés.[1][4]

## Questions fréquentes

### WhatsApp Scam Alert compromet-il le chiffrement de bout en bout ?

Non. Selon Meta et Meta Engineering, Scam Alert exécute un modèle d'apprentissage automatique entièrement sur le téléphone de l'utilisateur, de sorte qu'aucun contenu de message ne quitte l'appareil pour être classifié ni n'est signalé automatiquement. [1][2]

### Quand WhatsApp Scam Alert affiche-t-il un avertissement ?

Une fois activée, la fonctionnalité évalue les messages d'expéditeurs inconnus et met la discussion en pause si le modèle local identifie une escroquerie probable, en affichant des détails comme la région de l'expéditeur et les groupes communs afin que l'utilisateur puisse bloquer, signaler ou continuer. [1][5]

### Comment les utilisateurs activent-ils WhatsApp Scam Alert ?

Meta indique aux utilisateurs éligibles d'ouvrir Paramètres, d'aller dans Compte et de sélectionner Scam Alert ; la fonctionnalité est facultative et contrôlée par l'utilisateur. [1][4]

### Où WhatsApp Scam Alert est-il disponible en décembre 2026 ?

Meta a commencé à le déployer le 8 décembre 2026 dans les pays où l'anglais est largement parlé, avec d'autres langues prévues pour 2027. [1][4]

## Phrases citables

- Meta a lancé WhatsApp Scam Alert le 8 décembre 2026 comme une fonctionnalité facultative avertissant les utilisateurs de messages potentiellement frauduleux provenant d'expéditeurs inconnus. [1][4][5]
- Selon Meta Engineering, Scam Alert effectue la classification de texte entièrement sur l'appareil de l'utilisateur sans envoyer le contenu des messages hors de l'appareil ni le signaler automatiquement à WhatsApp ou Meta. [1][2]
- Lorsqu'il est déclenché, Scam Alert met la discussion en pause, affiche le contexte de l'expéditeur comme sa région et les groupes communs, et permet de bloquer et signaler ou de marquer la conversation comme fiable. [1][5]
- Le déploiement a débuté dans les pays largement anglophones, avec davantage de langues prévues pour 2027, parallèlement à une coopération anti-fraude soulignée par le SEBI en Inde. [1][3]

## Chronologie

- 2026-03-11: Meta annonce des outils anti-escroquerie plus larges alimentés par l'IA sur l'ensemble de ses plateformes. [6]
- 2026-08-12: Meta Engineering publie un aperçu technique de Scam Alert sur l'appareil lors de tests bêta limités. [2]
- 2026-12-08: Meta lance WhatsApp Scam Alert dans les pays largement anglophones tandis que le SEBI souligne la coopération anti-fraude en Inde. [1][3][5]
- 2026-12-12: WIRED publie un article sur le fonctionnement de WhatsApp Scam Alert et la manière dont les utilisateurs peuvent l'activer. [4]

## Sources

1. Introducing Scam Alert on WhatsApp. Meta Newsroom. publié 2026-12-08. https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/ (consulté 2026-12-13; tier 3: official site)
2. How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees. Engineering at Meta. publié 2026-08-12. https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/ (consulté 2026-12-13; tier 3: official site)
3. SEBI Launch Speech on Digital Financial Fraud Prevention. Securities and Exchange Board of India (SEBI). publié 2026-12-08. https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796712857612.pdf (consulté 2026-12-13; tier 1: government or public registry)
4. WhatsApp Launches a Scam Alert Tool: Here's How It Works and How to Turn It On. WIRED. publié 2026-12-12. https://www.wired.com/story/whatsapp-launches-a-scam-alert-tool-heres-how-it-works-and-how-to-turn-it-on/ (consulté 2026-12-13; tier 2: academic or news)
5. WhatsApp adds Scam Alert feature that can flag fraudulent messages. Engadget. publié 2026-12-08. https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/ (consulté 2026-12-13; tier 2: academic or news)
6. Meta Launches New Anti-Scam Tools, Deploys AI Technology to Fight Scammers. Meta Newsroom. publié 2026-03-11. https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/ (consulté 2026-12-13; tier 3: official site)

## Citer cette page

Mimirwiki. "WhatsApp Scam Alert." Version 41526bc2, 2026-12-13. https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
---

Canonical page: [https://mimirwiki.com/fr/wiki/whatsapp-scam-alert](https://mimirwiki.com/fr/wiki/whatsapp-scam-alert)
