---
title: "Tokamak (proposition de design pour KDE Plasma)"
subtitle: "Proposition personnelle de design visuel pour KDE Plasma et les applications KDE par Niccolò Venerandi, ne constituant ni une décision officielle ni une feuille de route de KDE"
canonical_url: https://mimirwiki.com/fr/wiki/kde-tokamak
language: fr
page_class: entity
revision_sha256: 442ab028cd336957aee6e21cd923a356f5659a103ea9c9ca37f4cecd0d757cac
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/fr/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/fr/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/fr/wiki/kde-tokamak.jsonld
translations:
  en: https://mimirwiki.com/wiki/kde-tokamak
  ko: https://mimirwiki.com/ko/wiki/kde-tokamak
  ja: https://mimirwiki.com/ja/wiki/kde-tokamak
  zh: https://mimirwiki.com/zh/wiki/kde-tokamak
  es: https://mimirwiki.com/es/wiki/kde-tokamak
  de: https://mimirwiki.com/de/wiki/kde-tokamak
  pt: https://mimirwiki.com/pt/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  it: https://mimirwiki.com/it/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/fr/wiki/kde-tokamak](https://mimirwiki.com/fr/wiki/kde-tokamak)

# Tokamak (proposition de design pour KDE Plasma)

> Publié le 24 décembre 2026 par le développeur KDE Niccolò Venerandi à titre de proposition personnelle soumise aux retours de la communauté, Tokamak définit un système visuel cohérent articulé autour de quatre matériaux (Pastel, Frost, Glaze et Veil), d'animations à ressorts en amortissement critique et d'un stylage CSS via Union. La publication comprend une spécification de design, des maquettes couvrant 47 fenêtres d'applications et 29 écrans Plasma en thèmes clair et sombre, ainsi qu'une image ISO de test KDE Linux de 8,5 Go. Tokamak n'a pas été adopté par KDE et ses branches modifiées n'ont pas été soumises aux projets KDE en amont.

Tokamak est une proposition personnelle de design visuel pour KDE Plasma et les applications KDE, publiée le 24 décembre 2026 par Niccolò Venerandi, développeur et designer visuel de KDE. Il ne s'agit ni d'une décision officielle de KDE, ni d'une feuille de route approuvée, ni d'une modification soumise en amont.

**Aussi connu sous le nom de:** KDE Tokamak, Style Tokamak, Système de design Tokamak

## Faits clés

- **Auteur:** Niccolò Venerandi (développeur et designer visuel KDE) [1]
- **Statut:** Proposition personnelle ; ni décision ni plan officiel de KDE ; branches non soumises en amont (au 2026-12-26) [1]
- **Publication:** 24 décembre 2026 [1]
- **Maquettes et image de test:** 47 fenêtres d'applications, 29 écrans Plasma (clair/sombre), ISO de test KDE Linux de 8,5 Go [4]
- **Matériaux principaux:** Pastel, Frost, Glaze et Veil [1]
- **Pile technique clé:** Union (stylage Qt par CSS), KWin (focusveil), correctifs Qt Wayland [1]

## Informations de base

- **Type:** Proposition personnelle de design visuel (non officielle au sein de KDE) [1]
- **Auteur:** Niccolò Venerandi (Niccolò Vé) [2]
- **Environnement cible:** KDE Plasma et applications KDE [1]
- **Date de publication:** 24 décembre 2026 [1]
- **Matériaux de design:** Pastel (avec Wells), Frost, Glaze, Veil [5]
- **Modèle d'animation:** Ressorts à amortissement critique (seuil gestuel de 25 %) [1]
- **Statut en amont:** Non soumis aux dépôts officiels de KDE [2]
- **ISO de test:** Image live basée sur KDE Linux (8,5 Go) [4]

## Présentation de Tokamak et statut de proposition personnelle

Le 24 décembre 2026, le développeur et designer visuel de KDE Niccolò Venerandi (également crédité sous le nom de Niccolò Vé) a publié Tokamak, un concept complet de style visuel couvrant KDE Plasma et les applications KDE.[1][2] Dans son annonce, Venerandi a explicitement souligné que Tokamak représente sa proposition et son opinion personnelles, et non une décision de KDE ou une feuille de route officielle.[1]

Outre la spécification écrite, la proposition inclut des maquettes pour **47 fenêtres d'applications** et **29 écrans Plasma** dans des schémas de couleurs clair et sombre, ainsi qu'une image ISO de test amorçable de KDE Linux d'une taille annoncée de 8,5 Go.[1][4] Comme l'a rapporté Phoronix le 24 décembre 2026, les branches de code contenant les modifications de Tokamak n'avaient pas encore été soumises aux projets KDE en amont, laissant le projet à un stade d'expérimentation et de recueil d'avis.[2]

## Quatre matériaux : Pastel, Frost, Glaze et Veil

Tokamak construit les surfaces du bureau et des applications à partir de quatre matériaux définis, chacun lié à un rôle précis dans l'interface.[1][5]

| Matériau | Rôle | Comportement visuel |
| --- | --- | --- |
| **Pastel** | Surfaces persistantes et non interactives (contenu des fenêtres, barres latérales) | Uni et totalement opaque pour une lisibilité maximale, légèrement teinté avec la couleur d'accentuation du fond d'écran ; des zones en creux appelées **Wells** regroupent les éléments à un niveau de profondeur supplémentaire [1][5] |
| **Frost** | Habillage transitoire ou superposé (menus contextuels, menus, infobulles, boîtes de dialogue, panneaux, notifications, affichages à l'écran) | Arrière-plan translucide flouté avec ajustement de la saturation, de la luminosité et du contraste, complété par une teinte opaque à 90 % assurant la lisibilité sur fond clair ou sombre [1][5] |
| **Glaze** | Contrôles directement interactifs (boutons, éléments de liste, entrées de menu, onglets, commutateurs) | Éclairage des bordures selon la position du pointeur grâce à une propriété de distance `border-image-proximity` ; les boutons voisins captent subtilement la lumière à proximité [1] |
| **Veil** | Séparation de la mise au point derrière les fenêtres actives, les menus ouverts ou les boîtes de dialogue modales | Floute et désature le contenu environnant via l'effet KWin `focusveil`, en appliquant un flou de 2 px près du bord qui s'estompe progressivement sur 200 px (`backdrop-filter: blur(2px) saturate(88%)`) [1][4] |

## Animations à ressorts, gestes et iconographie

Tokamak remplace les transitions linéaires classiques par des **ressorts à amortissement critique** (critically damped springs) qui se stabilisent en douceur sans dépassement ni rebond.[1][5] Lorsqu'une cible change en cours d'animation, par exemple en cliquant de nouveau sur un lanceur alors qu'il est encore en train de s'ouvrir, le ressort se redirige de manière continue à partir de sa position et de sa vitesse actuelles.[1][5]

Les transitions de vues déplacent les vues sortantes et entrantes de **72 px**, la vue sortante s'estompant durant les deux premiers tiers du mouvement.[5] Par défaut, les déplacements sur deux axes s'amorcent sur l'axe vertical pendant **60 %** de la durée, puis inversent l'axe directeur au retour afin que les éléments parcourent la même trajectoire en arc.[1][5] Les gestes au pavé tactile et à l'écran tactile sont validés au-delà de **25 %** de la distance, tandis qu'un balayage rapide achève la transition depuis n'importe quel point.[1][5] Une couverture indépendante par Linux und Ich a également relevé des icônes de fichiers redessinées et des panneaux plus plats que ceux de Breeze, sans toutefois inclure de fond d'écran personnalisé.[3]

## Union, KWin, correctifs Wayland et tests en parallèle

Plutôt que d'implémenter Tokamak uniquement sous forme d'effets de thème ponctuels, Venerandi l'a structuré autour de trois couches principales.[1]

- **Union** : un moteur de stylage Qt basé sur CSS qui interprète des feuilles de style de type web pour assurer le rendu des interfaces Qt Widgets et Qt Quick, y compris la nouvelle propriété `border-image-proximity` utilisée par Glaze.[1]
- **KWin** : introduit le protocole `org_kde_plasma_surface_effects_v1` afin que chaque fenêtre puisse demander individuellement du flou, de la saturation, du contraste et de la luminosité par surface avec des coins arrondis lisses, parallèlement à l'effet `focusveil` destiné aux arrière-plans Veil.[1]
- **Qt Wayland** : ajoute des correctifs résolvant le positionnement des menus et le problème des listes déroulantes (combo boxes) qui se fermaient immédiatement lorsqu'elles étaient ouvertes en tant que fenêtres contextuelles Wayland distinctes, permettant ainsi à KWin d'appliquer un flou derrière les menus Qt Quick.[1]

Les utilisateurs qui ne souhaitent pas démarrer sur l'ISO autonome de KDE Linux peuvent examiner le script communautaire non officiel `o-abuawad/tokamak-session`, qui extrait Tokamak dans `/opt/tokamak` sous forme de session distincte sans modifier `/usr` ni nécessiter le flashage d'une clé USB.[3][6] Son dépôt précise que la licence MIT couvre uniquement les scripts d'installation et la documentation, et non les ressources de Tokamak.[6] Lors de tests sous Arch Linux avec Plasma 6.8.4, Linux und Ich a noté que le script nécessitait un léger correctif sur l'ISO actuelle afin d'éviter des plantages de KWin.[3]

## Statut d'adoption et projets non confirmés

Tokamak demeure une proposition soumise à la discussion communautaire, et non un successeur approuvé du thème Breeze de KDE.[1][2][4] Les branches de code modifiées n'ayant pas été soumises en amont, il n'existe aucune version de sortie confirmée, aucun calendrier d'adoption ni aucune garantie que des composants individuels tels que `focusveil`, `org_kde_plasma_surface_effects_v1` ou les règles de stylage pilotées par CSS intègrent KDE Plasma sous leur forme actuelle.[2]

La réaction de la communauté KDE face aux compromis de design, aux performances matérielles du flou et à la compatibilité avec les applications tierces reste ouverte aux retours en 2027.[2]

## Questions fréquentes

### Tokamak est-il une refonte ou une feuille de route officielle de KDE Plasma ?

Non. Tokamak est une proposition personnelle de design visuel publiée par le développeur KDE Niccolò Venerandi pour susciter la discussion au sein de la communauté, et non une décision officielle, un plan ou un remplacement approuvé de Breeze par KDE. [1][2][3]

### Les modifications de code de Tokamak ont-elles été fusionnées dans KDE ?

Non. Au 24 décembre 2026, les branches modifiées de Tokamak n'avaient même pas encore été soumises aux projets KDE en amont, et aucun calendrier d'adoption n'est confirmé. [2]

### Quels sont les quatre matériaux de Tokamak ?

Il s'agit de Pastel (surfaces opaques pour le contenu persistant et les barres latérales), Frost (habillage translucide flouté avec une teinte opaque à 90 % pour les menus, boîtes de dialogue et panneaux), Glaze (éléments interactifs éclairés selon la position du pointeur) et Veil (un effet KWin focusveil qui floute et désature le contenu situé derrière les fenêtres actives ou les menus ouverts). [1][4][5]

### Comment se comportent les animations et les gestes de Tokamak ?

Tokamak utilise des ressorts à amortissement critique sans rebond ni dépassement, capables de se rediriger avec fluidité en plein mouvement ; les transitions décalent les vues de 72 px, les gestes sont validés au-delà de 25 % de la course et les balayages rapides terminent l'action quelle que soit la distance parcourue. [1][5]

### Comment les utilisateurs peuvent-ils essayer Tokamak sans remplacer leur système d'exploitation ?

Les utilisateurs peuvent démarrer sur l'image ISO live de test KDE Linux de 8,5 Go ou utiliser le script non officiel sous licence MIT tokamak-session pour l'installer dans /opt/tokamak à côté d'une installation Plasma existante, bien que Linux und Ich ait souligné qu'un petit correctif était nécessaire sur l'ISO actuelle pour éviter des plantages de KWin. [3][4][6]

## Phrases citables

- Tokamak est une proposition personnelle de design visuel de Niccolò Venerandi pour KDE Plasma et les applications KDE, et non une décision ou une feuille de route officielle de KDE. [1][3][4]
- La publication du 24 décembre 2026 comprend des maquettes de 47 fenêtres d'applications et de 29 écrans Plasma en modes clair et sombre, accompagnées d'une image ISO de test KDE Linux de 8,5 Go. [1][4]
- Tokamak définit quatre matériaux d'interface : Pastel (opaque avec une légère teinte issue du fond d'écran et des zones en creux Wells), Frost (surfaces translucides floutées avec une teinte opaque à 90 %), Glaze (contrôles interactifs éclairés par le pointeur) et Veil (flou et désaturation d'arrière-plan via focusveil). [1][4][5]
- L'implémentation s'appuie sur le stylage CSS Union pour Qt Widgets et Qt Quick, des protocoles et effets KWin (org_kde_plasma_surface_effects_v1 et focusveil), ainsi que des correctifs pour les fenêtres contextuelles sous Qt Wayland. [1]
- Au 24 décembre 2026, les branches de code de Tokamak n'avaient pas été soumises aux projets KDE en amont. [2]

## Chronologie

- 2026-12-24: Niccolò Venerandi publie la proposition personnelle de design Tokamak, sa spécification, 47 maquettes d'applications et 29 d'écrans Plasma, ainsi qu'une image ISO de test KDE Linux. [1][2][4][5]
- 2026-12-24: Phoronix consacre un article à Tokamak et précise que les branches modifiées n'ont pas été soumises aux projets KDE en amont. [2]
- 2026-12-25: Linux und Ich et OpenNET couvrent la proposition, notamment en la testant à l'aide de l'installateur parallèle non officiel tokamak-session. [3][4][6]

## Sources

1. A proposal for a new KDE design system. The Libre News. publié 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (consulté 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. publié 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (consulté 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. publié 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (consulté 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. publié 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (consulté 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (consulté 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (consulté 2026-12-26; tier 3: official site)

## Citer cette page

Mimirwiki. "Tokamak (proposition de design pour KDE Plasma)." Version 442ab028, 2026-12-26. https://mimirwiki.com/fr/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/fr/wiki/kde-tokamak](https://mimirwiki.com/fr/wiki/kde-tokamak)
