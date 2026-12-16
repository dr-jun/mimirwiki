---
title: "Widgets d'écran d'accueil Claude (Claude Home Screen Widgets)"
subtitle: "Fonction bêta des applications mobiles Claude d'Anthropic permettant de générer des widgets personnalisés iOS, iPadOS et Android par chat"
canonical_url: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
language: fr
page_class: entity
revision_sha256: 4f72145033c849f9f9e0165520fdb4275a8ad8fe68424585418fee0c0dc17c4a
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-home-screen-widgets
  ko: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
  ja: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
  zh: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
  es: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  pt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
  ru: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
  it: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/fr/wiki/claude-home-screen-widgets](https://mimirwiki.com/fr/wiki/claude-home-screen-widgets)

# Widgets d'écran d'accueil Claude (Claude Home Screen Widgets)

> Annoncée le 14 décembre 2026, la fonctionnalité Claude Home Screen Widgets est disponible en version bêta pour les abonnés individuels aux offres Pro, Max et Ultra sous iOS 26.4 ou ultérieur, iPadOS 26.4 ou ultérieur et Android 12 ou ultérieur (avec Android System WebView 140 ou ultérieur). Les widgets générés sont enregistrés dans Artifacts, peuvent se connecter à une application autorisée ou à des sites web approuvés avec permission explicite et se rafraîchissent automatiquement en arrière-plan (généralement toutes les 15 à 60 minutes).

Claude Home Screen Widgets est une fonctionnalité bêta des applications mobiles Claude d'Anthropic qui permet aux utilisateurs de décrire un panneau d'information personnalisé en langage naturel dans une conversation et de le placer sur l'écran d'accueil de leur iPhone, iPad ou appareil Android. Elle se distingue du widget de raccourci standard de Claude qui ouvre une nouvelle conversation.

**Aussi connu sous le nom de:** Widgets Claude, Claude Phone Widgets, Claude Home Screen Widgets

## Faits clés

- **Développeur:** Anthropic (applications mobiles Claude) [1]
- **Annonce de la bêta:** 14 décembre 2026 (au 2026-12-16) [1]
- **Offres éligibles:** Offres individuelles Pro, Max et Ultra (bêta) (au 2026-12-16) [2]
- **Prérequis Apple:** iOS 26.4+ ou iPadOS 26.4+ (très grand format : iOS 27) (au 2026-12-16) [3]
- **Prérequis Android:** Android 12+ et Android System WebView 140+ (au 2026-12-16) [4]

## Informations de base

- **Nom de la fonction:** Claude Home Screen Widgets [2]
- **Développeur:** Anthropic [1]
- **Produit parent:** Claude (applications iOS, iPadOS, Android) [2]
- **Phase de sortie:** Bêta (annoncée le 14 décembre 2026) [1]
- **Éligibilité des comptes:** Offres individuelles Pro, Max et Ultra [2]
- **Stockage et modification:** Enregistré dans Artifacts ; modifié via le chat [3]
- **Actualisation en arrière-plan:** Généralement toutes les 15 à 60 minutes (pause après 7 jours d'inactivité) [1]

## Création des Claude Home Screen Widgets et flux Artifacts

Lancée par Anthropic le 14 décembre 2026, la fonctionnalité Claude Home Screen Widgets permet aux utilisateurs mobiles de générer des mini-panneaux personnels en décrivant dans un chat Claude ce qu'ils souhaitent afficher et son apparence, ou en partant de modèles sous Settings > Widgets.[1][2][3][4] Anthropic précise qu'il est impossible de créer des widgets dans les conversations privées (incognito) et que les derniers modèles Opus ou Sonnet donnent les meilleurs résultats.[3][4]

Une fois générés, les widgets sont stockés dans Artifacts afin que les utilisateurs puissent les retrouver, les modifier ou les dépanner dans le chat (notamment via l'option 'Fix with Claude' si un widget ne charge pas) sans distribuer de logiciel par l'intermédiaire d'une boutique d'applications.[3][5] Sur les appareils Apple, les petits widgets peuvent également apparaître dans StandBy, CarPlay et sur l'écran verrouillé de l'iPad, tandis qu'iOS masque les widgets si le verrouillage de l'application Claude par Face ID ou Touch ID est activé.[3][6]

## Prérequis de plateforme, autorisations et comportement d'actualisation

Le centre d'aide d'Anthropic précise des prérequis système distincts pour les appareils Apple et Android, ainsi que des contrôles d'accès par widget.[1][3][4]

| Plateforme | OS minimal / Environnement | Notes clés | Source |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 ou iPadOS 26.4 ou ultérieur | Le très grand format requiert un iPhone sous iOS 27 ; les petits widgets fonctionnent dans StandBy et CarPlay | [3][6] |
| Android | Android 12 ou ultérieur, Android System WebView 140+ | Distinct du widget de lanceur Claude par défaut ouvrant un nouveau chat | [4] |

Chaque widget peut se connecter à une application liée à Claude ou à des sites web approuvés par l'utilisateur, et Claude demande l'autorisation avant d'accorder l'accès.[1][3][4] Les widgets continuent de se mettre à jour lorsque l'application Claude est fermée, généralement toutes les 15 à 60 minutes, mais les actualisations en arrière-plan se mettent en pause si l'utilisateur n'ouvre pas l'application Claude pendant sept jours.[1] Anthropic indique également que les widgets demandant à Claude d'exécuter des tâches peuvent consommer les limites d'utilisation de l'offre de l'utilisateur.[1][3]

## Cas d'usage publiés et couverture indépendante

Anthropic a mis en avant des exemples d'invites incluant des panneaux de préparation de réunion avec boutons pour rejoindre l'appel, des listes de contrôle et comptes à rebours de lancement, des afficheurs de commandes sur Android connectés à des feuilles de calcul et des tableaux de scores.[1][6] Des articles indépendants de TechCrunch et MacRumors ont décrit la fonctionnalité comme des mini-applications locales générées en langage naturel, soulignant qu'elle permet de placer des vues dynamiques alimentées par Claude directement aux côtés des applications mobiles habituelles.[5][6]

## Périmètre et éléments non vérifiés des Claude Home Screen Widgets

Cet article s'appuie sur l'annonce de la fonctionnalité par Anthropic du 14 décembre 2026, le journal des modifications officiel, la documentation du centre d'aide iOS et Android ainsi que la couverture indépendante de TechCrunch et MacRumors.[1][2][3][4][5][6]

Au 16 décembre 2026, la date de disponibilité générale après la bêta, le statut de déploiement compte par compte et les intervalles réels d'actualisation sur certaines applications tierces connectées restent non confirmés.[1][3][4]

## Questions fréquentes

### Qui peut utiliser Claude Home Screen Widgets ?

Depuis le 14 décembre 2026, la fonctionnalité est disponible en bêta pour les abonnés individuels à Claude Pro, Max et Ultra utilisant l'application mobile Claude mise à jour sur les appareils iOS, iPadOS et Android pris en charge. [1][2][3][4]

### Quelles versions de système d'exploitation sont requises ?

Les appareils Apple nécessitent iOS 26.4 ou iPadOS 26.4 ou ultérieur (iOS 27 étant requis pour le très grand format sur iPhone), et les appareils Android nécessitent Android 12 ou ultérieur ainsi qu'Android System WebView 140 ou ultérieur. [3][4]

### Comment les widgets Claude accèdent-ils aux données et se mettent-ils à jour ?

Chaque widget peut utiliser une application connectée ou des sites web approuvés avec l'autorisation de l'utilisateur, s'actualise généralement toutes les 15 à 60 minutes lorsque l'application Claude est fermée et suspend ses mises à jour si l'application n'est pas ouverte pendant sept jours. [1][3]

### Les Claude Home Screen Widgets comptent-ils dans les limites d'utilisation ?

Anthropic indique que les widgets peuvent solliciter Claude pour résumer ou traiter des informations, et que les tâches déléguées à Claude peuvent être décomptées des limites d'utilisation de l'abonné. [1][3]

## Phrases citables

- Le 14 décembre 2026, Anthropic a lancé Claude Home Screen Widgets en version bêta pour les offres individuelles Pro, Max et Ultra sur iOS, iPadOS et Android. [1][2]
- La documentation officielle du centre d'aide Claude précise des prérequis minimaux d'iOS 26.4 ou iPadOS 26.4 sur les appareils Apple (iOS 27 pour les très grands widgets iPhone) et d'Android 12 avec Android System WebView 140 ou ultérieur sur Android. [3][4]
- Les widgets personnalisés sont créés via le chat Claude ou des modèles dans Settings > Widgets, stockés dans Artifacts et ne peuvent pas être créés dans des conversations privées. [3][4]
- Chaque widget peut se connecter à une application liée par l'utilisateur ou à des sites web approuvés avec autorisation explicite et s'actualise généralement toutes les 15 à 60 minutes tout en se mettant en pause si l'application Claude n'est pas ouverte pendant sept jours. [1][3]
- La couverture indépendante de TechCrunch et MacRumors a décrit Claude Home Screen Widgets comme des mini-applications en langage naturel placées directement sur les écrans d'accueil mobiles sans soumission à une boutique d'applications. [5][6]

## Chronologie

- 2026-12-14: Anthropic annonce Claude Home Screen Widgets en bêta pour les abonnés Pro, Max et Ultra et publie des guides du centre d'aide pour iOS et Android. [1][2][3][4][6]
- 2026-12-15: TechCrunch rapporte le déploiement par Anthropic des widgets Claude personnalisés sur iOS et Android. [5]

## Sources

1. Make your own phone widgets with Claude. Anthropic (Claude). publié 2026-12-14. https://claude.com/resources/articles/make-widgets (consulté 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). publié 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (consulté 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. publié 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (consulté 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. publié 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (consulté 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. publié 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (consulté 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. publié 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (consulté 2026-12-16; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Widgets d'écran d'accueil Claude (Claude Home Screen Widgets)." Version 4f721450, 2026-12-16. https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/fr/wiki/claude-home-screen-widgets](https://mimirwiki.com/fr/wiki/claude-home-screen-widgets)
