---
title: "TailRemote"
subtitle: "Bureau à distance gratuit accessible dans un navigateur Web"
canonical_url: https://mimirwiki.com/fr/wiki/tailremote
language: fr
page_class: entity
revision_sha256: b7b036a312536c0d8f2f270ad72a663dc46316c7c3c2009ab65d828ac30f9d55
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/tailremote.md
  txt: https://mimirwiki.com/fr/wiki/tailremote.txt
  json: https://mimirwiki.com/fr/wiki/tailremote.json
  jsonld: https://mimirwiki.com/fr/wiki/tailremote.jsonld
translations:
  en: https://mimirwiki.com/wiki/tailremote
  ko: https://mimirwiki.com/ko/wiki/tailremote
  ja: https://mimirwiki.com/ja/wiki/tailremote
  zh: https://mimirwiki.com/zh/wiki/tailremote
  es: https://mimirwiki.com/es/wiki/tailremote
  de: https://mimirwiki.com/de/wiki/tailremote
  pt: https://mimirwiki.com/pt/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  it: https://mimirwiki.com/it/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/fr/wiki/tailremote](https://mimirwiki.com/fr/wiki/tailremote)

# TailRemote

> TailRemote permet d'afficher et de contrôler un ordinateur sous macOS, Windows ou Linux dans un navigateur Web. Il suffit d'installer une application hôte d'environ 0,5 Mo sur l'ordinateur cible, puis d'ouvrir un lien ou de scanner un code QR. Le logiciel est gratuit (AGPL-3.0) et ne nécessite aucun compte. Les deux appareils doivent partager Tailscale ou le même réseau local. Lancé le 2 décembre 2026, il est passé en version 2.5.1 le 26 décembre.

TailRemote est un logiciel libre et gratuit de bureau à distance permettant d'afficher et de contrôler un autre ordinateur depuis un navigateur Web. L'utilisateur installe un petit programme hôte d'environ 0,5 Mo sur l'ordinateur à contrôler, puis s'y connecte depuis un autre appareil sans installer d'application cliente. Les deux appareils doivent partager un réseau privé tel que Tailscale ou le même réseau domestique ou professionnel.

**Aussi connu sous le nom de:** LewisOrton/tailremote, TailRTC

## Faits clés

- **Prix et licence:** Gratuit, open source (AGPL-3.0), aucun compte requis [1]
- **Taille de l'installateur hôte:** 0,51 Mo (macOS), 0,53 Mo (Windows), ~0,33 Mo (Linux) (au 2026-12-29) [2]
- **Prérequis pour le client:** Tout navigateur Web (aucune application cliente requise) [1]
- **Première version:** 2 décembre 2026 [2]
- **Dernière version:** v2.5.1 (26 décembre 2026) (au 2026-12-29) [3]
- **Étoiles GitHub:** 19 875 (29 décembre 2026) (au 2026-12-29) [2]

## Informations de base

- **Développeur:** Lewis Orton [1]
- **Type:** Logiciel hôte de bureau à distance [1]
- **Première version:** 2 décembre 2026 [2]
- **Dernière version:** 2.5.1 (26 décembre 2026) (au 2026-12-29) [3]
- **Licence:** GNU AGPL-3.0 [2]
- **Langage principal:** C (avec API natives des systèmes d'exploitation) [2]
- **Plateformes hôtes:** macOS 14.0+ (Apple silicon), Windows 10/11 x64, Linux Wayland [2]
- **Plateformes clientes:** Navigateur Web ; applications natives en accès anticipé via Steam [1]
- **Modes réseau:** Tailscale (par défaut) ou mode direct LAN / VPN (Direct Mode) [4]
- **Protocole de diffusion:** WebRTC pair-à-pair (moteur sur mesure TailRTC) [2]
- **Étoiles GitHub:** 19 875 (29 décembre 2026) (au 2026-12-29) [2]
- **Affiliation:** Non affilié à Tailscale Inc. [1]

## Présentation de TailRemote et fonctionnement de la diffusion d'écran

TailRemote est un logiciel open source de bureau à distance développé par Lewis Orton et publié pour la première fois le 2 décembre 2026.[1][2] Au lieu d'installer un client lourd sur les deux ordinateurs, les utilisateurs installent un programme hôte d'environ un demi-mégaoctet sur la machine qu'ils souhaitent contrôler.[1][2] Pour afficher et manipuler cet ordinateur, ils ouvrent une adresse privée dans un navigateur Web ou scannent un code QR sur un ordinateur portable, une tablette ou un téléphone.[1][2]

TailRemote transmet la vidéo, l'audio et les commandes entre les appareils à l'aide de WebRTC, un standard de navigateur permettant la diffusion en direct pair-à-pair sans application supplémentaire.[2][6] Le projet s'appuie sur son propre moteur en langage C appelé TailRTC et sur les interfaces natives du système pour maintenir la taille des installateurs autour de 0,5 Mo.[1][2] TailRemote est gratuit sous licence AGPL-3.0, ne nécessite aucun compte et n'est pas affilié à Tailscale.[1][2] La version 2.5.1 est sortie le 26 décembre 2026.[3] La page GitHub comptait 19 875 étoiles le 29 décembre 2026.[2]

## Installation et configuration de TailRemote

TailRemote fonctionne comme hôte sur macOS, Windows et les systèmes Linux utilisant le système d'affichage Wayland.[2] Le tableau ci-dessous présente la configuration requise pour l'hôte et la taille des installateurs d'après le dépôt GitHub de TailRemote.[2]

| Plateforme hôte | Configuration requise | Taille du fichier |
| --- | --- | --- |
| Linux | Système d'affichage Wayland ; paquets Arch, Ubuntu ou Debian | Environ 0,33 Mo |
| macOS | macOS 14.0 ou version ultérieure sur puce Apple silicon | 0,51 Mo |
| Windows | Windows 10 ou 11, 64 bits (x64) | 0,53 Mo |

La configuration de TailRemote sur l'ordinateur hôte s'effectue en trois étapes :[2] 1. Installer le programme hôte sur l'ordinateur à contrôler et accorder les autorisations Enregistrement de l'écran (Screen Recording) et Accessibilité (Accessibility) sous macOS.[2] 2. Activer les certificats HTTPS (HTTPS Certificates) dans la console d'administration Tailscale, ou basculer TailRemote en mode LAN / VPN.[2] 3. Ouvrir l'adresse Web générée dans un navigateur ou scanner le code QR depuis l'appareil de visualisation.[2]

Tailscale est un service réseau qui relie les appareils d'un utilisateur au sein d'un réseau privé chiffré (appelé tailnet).[5] TailRemote n'enferme pas les utilisateurs dans Tailscale ; le mode LAN / VPN fonctionne sur un réseau local ou avec Headscale, NetBird, ZeroTier ou une configuration WireGuard sur mesure.[1][2] Le site du projet propose également des instructions de configuration pour des outils de programmation par IA ainsi que des applications natives en accès anticipé pour téléphones, tablettes, ordinateurs de bureau et Steam Deck via Steam.[1][2]

## Modes réseau et politique de sécurité de TailRemote

Selon la politique de sécurité du projet, la sécurité de TailRemote dépend du choix entre le mode Tailscale et le mode LAN / VPN.[4] Dans le mode Tailscale par défaut, la signalisation et le flux multimédia de l'écran circulent de manière chiffrée au sein du réseau Tailscale de l'utilisateur via HTTPS (port 7443) et WebRTC, sans passer par des serveurs TailRemote.[1][4] Toutefois, le mode Tailscale est conçu pour un accès sans surveillance et n'affiche ni fenêtre de connexion supplémentaire ni invite d'approbation par session.[4] Tout appareil autorisé par les règles d'accès Tailscale de l'utilisateur peut contrôler l'hôte immédiatement.[4]

En mode LAN / VPN (appelé mode direct ou Direct Mode), l'interface Web, la connexion et la signalisation WebRTC circulent en HTTP simple non chiffré, tandis que les flux multimédias utilisent le chiffrement WebRTC.[4] Le projet avertit que sur un réseau non fiable, un attaquant peut intercepter le jeton d'accès ou le témoin de session (cookie), ou altérer la négociation de connexion (handshake).[4] La politique recommande aux utilisateurs d'exécuter le mode LAN / VPN uniquement sur un réseau privé de confiance ou à l'intérieur d'un VPN chiffré.[4] Les utilisateurs ne doivent jamais exposer directement le port du mode direct sur l'Internet public.[4] Le mode direct utilise un code d'accès à 6 caractères avec limitation du débit de tentatives.[4]

Pour déverrouiller un ordinateur verrouillé ou répondre aux invites d'administrateur, TailRemote propose des utilitaires d'arrière-plan privilégiés facultatifs.[4] Sous Windows, cet utilitaire s'exécute en tant que service LocalSystem dans un dossier réservé aux administrateurs ; sous macOS, il utilise un démon de lancement (launch daemon) strictement local.[4] La politique précise que TailRemote ne collecte aucune donnée d'analyse ni de télémétrie, bien qu'il vérifie les mises à jour sur updates.tailremote.com et télécharge les fichiers d'interface Web non anglophones depuis dl.tailremote.com.[4]

Le 19 décembre 2026, le projet a publié un avis de sécurité concernant la version Linux.[4] Un autre utilisateur sur le même ordinateur pouvait activer le mode LAN / VPN et obtenir son jeton d'accès.[4] Le projet a évalué cette gravité comme faible.[4] Aucun rapport d'audit de sécurité indépendant ne figure sur le site Web ou le dépôt GitHub du projet au 29 décembre 2026.[1][4]

## Comparaison de TailRemote avec d'autres outils de bureau à distance

TailRemote publie sur sa page GitHub un tableau comparatif face à quatre outils de bureau à distance reconnus.[2] Le tableau ci-dessous reflète le propre tableau comparatif de TailRemote et répertorie certaines différences.[2]

| Programme | Aucune application cliente requise | Utilisable sans compte ni frais | Fonctionne sans réseau privé |
| --- | --- | --- | --- |
| Moonlight et Sunshine | Non | Oui | Non |
| Parsec | Navigateur Chromium sur hôtes Windows | Compte requis | Compte requis |
| RustDesk | Offre Pro payante ou client Web en aperçu | Oui (serveur auto-hébergé) | Oui |
| TailRemote | Oui | Oui | Non |
| TeamViewer | Offre payante ou compte requis | Non | Oui |

Le développeur rapporte également des tests de vitesse atteignant jusqu'à 120 images par seconde, et 53,2 images par seconde sur une liaison de 9 500 kilomètres avec une latence de 240 ms.[1][2] Ces deux chiffres proviennent des propres mesures du développeur.[1][2]

## Limites et cadre de conception de TailRemote

TailRemote est conçu pour contrôler ses propres ordinateurs au sein d'un réseau privé ; il ne prend donc pas en charge l'assistance à distance ponctuelle pour une personne extérieure au réseau sans passer par un VPN.[2] Les hôtes macOS nécessitent une puce Apple silicon et macOS 14.0 ou une version ultérieure, et les hôtes Linux exigent un environnement de bureau Wayland.[2]

Certaines fonctionnalités mentionnées dans le tableau comparatif du développeur, notamment la redirection de manette de jeu (gamepad pass-through) et la diffusion couleur à sous-échantillonnage de chrominance 4:4:4, sont indiquées comme prévues plutôt que disponibles au 29 décembre 2026.[2] TailRemote est open source mais n'accepte pas les requêtes de tirage (pull requests) de code externes, qui sont fermées automatiquement.[2] Les utilisateurs externes peuvent toutefois soumettre des rapports de bogues ou des demandes de fonctionnalités sur GitHub.[2] Le programme étant distribué sous licence AGPL-3.0, les organisations qui le modifient et le déploient sur un réseau doivent vérifier les règles de partage du code source prévues par cette licence.[2]

## Questions fréquentes

### TailRemote est-il gratuit ?

Oui. TailRemote est gratuit et open source sous licence AGPL-3.0, sans paliers payants, limites de postes ni compte fournisseur requis. [1][2]

### TailRemote nécessite-t-il Tailscale ?

Non. Tailscale est le mode par défaut car il gère automatiquement les certificats HTTPS et le réseau privé, mais TailRemote dispose également d'un mode LAN / VPN. Ce mode fonctionne sur un réseau domestique ou professionnel, ou via Headscale, NetBird, ZeroTier ou un réseau WireGuard sur mesure. [1][2]

### Quels ordinateurs TailRemote peut-il contrôler ?

TailRemote contrôle macOS 14.0 ou version ultérieure sur puce Apple silicon, Windows 10 ou 11 en 64 bits, ainsi que Linux avec Wayland (Arch, Ubuntu ou Debian). Les trois installateurs hôtes mesurent environ 0,5 Mo ou moins. [2]

### Faut-il une application pour afficher un écran TailRemote ?

Non. Il suffit d'ouvrir le lien Web de l'hôte ou de scanner son code QR dans un navigateur classique sur un ordinateur portable, une tablette ou un téléphone. Des applications natives facultatives en accès anticipé pour appareils mobiles, ordinateurs de bureau et Steam Deck sont également proposées via Steam. [1][2]

### TailRemote est-il sûr ?

La sécurité de TailRemote dépend du mode réseau choisi. En mode Tailscale, le trafic reste chiffré à l'intérieur du réseau privé Tailscale, sans invite de connexion supplémentaire au-delà des règles d'accès Tailscale. En mode LAN / VPN, la connexion et la signalisation utilisent le protocole HTTP non chiffré. Le projet recommande d'utiliser ce mode uniquement sur un réseau de confiance ou un VPN chiffré, et jamais sur l'Internet public. [4]

### En quoi TailRemote diffère-t-il de RustDesk et TeamViewer ?

D'après le tableau comparatif de TailRemote, ce dernier utilise un hôte de 0,5 Mo, s'ouvre dans n'importe quel navigateur sans application cliente et ne nécessite aucun compte, tout en exigeant un réseau privé. TeamViewer et RustDesk prennent en charge les connexions ponctuelles sans VPN, et TeamViewer exige un compte ou un abonnement payant pour l'affichage dans un navigateur. [2]

## Phrases citables

- TailRemote est un logiciel hôte gratuit et open source (AGPL-3.0) de bureau à distance créé par Lewis Orton, qui diffuse les écrans vers un navigateur Web via WebRTC sans application cliente. [1][2][6]
- Les installateurs hôtes de TailRemote pèsent 0,51 Mo sur macOS (Apple silicon, 14.0+), 0,53 Mo sur Windows 10/11 64 bits et environ 0,33 Mo sur Linux Wayland. [2]
- TailRemote est sorti initialement le 2 décembre 2026, a atteint la version 2.5.1 le 26 décembre 2026 et comptait 19 875 étoiles GitHub le 29 décembre 2026. [2][3]
- Dans le mode Tailscale par défaut, TailRemote s'appuie sur les règles d'accès Tailscale et n'affiche aucune boîte de dialogue de confirmation supplémentaire ni invite de connexion secondaire. [4]
- En mode LAN / VPN, TailRemote envoie les données de connexion et la signalisation WebRTC via HTTP non chiffré et avertit les utilisateurs de ne jamais exposer le port sur l'Internet public ou sur des réseaux non fiables. [4]
- TailRemote ne prend pas en charge l'assistance à distance ponctuelle sans réseau privé ni VPN et n'accepte pas les requêtes de tirage (pull requests) de code externes. [2]
- Les performances publiées de TailRemote de 120 images/s et 53,2 images/s (avec une latence de 240 ms) proviennent des propres bancs d'essai du développeur. [1][2]

## Chronologie

- 2026-12-02: Lewis Orton publie le dépôt TailRemote sur GitHub sous licence AGPL-3.0. [2]
- 2026-12-19: Sortie de TailRemote 2.3.0 et publication d'un avis de sécurité de faible gravité (GHSA-jf8j-f946-vph2) concernant l'interface de contrôle local sous Linux. [3][4]
- 2026-12-21: TailRemote 2.4.0 ajoute des paquets Linux pour Ubuntu et Debian ainsi qu'une prise en charge élargie de Wayland. [3]
- 2026-12-26: TailRemote 2.5.1 intègre la négociation automatique HDR10 et des correctifs spécifiques aux plateformes. [3]

## Sources

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. TailRemote (Lewis Orton). https://tailremote.com/ (consulté 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote (consulté 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). publié 2026-12-26. https://github.com/LewisOrton/tailremote/releases (consulté 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote/security (consulté 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. Tailscale. https://tailscale.com/docs/how-to/quickstart (consulté 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (consulté 2026-12-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "TailRemote." Version b7b036a3, 2026-12-29. https://mimirwiki.com/fr/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/fr/wiki/tailremote](https://mimirwiki.com/fr/wiki/tailremote)
