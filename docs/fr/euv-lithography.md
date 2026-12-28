---
title: "Lithographie dans l'ultraviolet extrême (EUV)"
subtitle: "Procédé de gravure de puces utilisant une lumière de 13,5 nm"
canonical_url: https://mimirwiki.com/fr/wiki/euv-lithography
language: fr
page_class: concept
revision_sha256: 997d7b83977dade7413a0dd248192f3e233180999a605ea265f0325d223c3511
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/euv-lithography.md
  txt: https://mimirwiki.com/fr/wiki/euv-lithography.txt
  json: https://mimirwiki.com/fr/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/fr/wiki/euv-lithography.jsonld
translations:
  en: https://mimirwiki.com/wiki/euv-lithography
  ko: https://mimirwiki.com/ko/wiki/euv-lithography
  ja: https://mimirwiki.com/ja/wiki/euv-lithography
  zh: https://mimirwiki.com/zh/wiki/euv-lithography
  es: https://mimirwiki.com/es/wiki/euv-lithography
  de: https://mimirwiki.com/de/wiki/euv-lithography
  pt: https://mimirwiki.com/pt/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  it: https://mimirwiki.com/it/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/fr/wiki/euv-lithography](https://mimirwiki.com/fr/wiki/euv-lithography)

# Lithographie dans l'ultraviolet extrême (EUV)

> La lithographie dans l'ultraviolet extrême (EUV) imprime les couches les plus complexes des puces avancées avec une lumière de 13,5 nm. Seul ASML fabrique ces machines, qui coûtent environ 180 millions de dollars chacune, ou près de 380 millions de dollars pour le nouveau modèle à haute ouverture numérique (High-NA), selon Tom's Hardware. Elles n'ont jamais été vendues à la Chine. Le groupe de recherche Epoch AI estime que la fabrication des puces d'IA de Nvidia a absorbé entre 5,8 et 8,9 % de la capacité mondiale d'EUV en 2026.

La lithographie dans l'ultraviolet extrême (EUV) est un procédé de fabrication de puces qui imprime des motifs de circuits sur des plaquettes de silicium à l'aide d'une lumière de très courte longueur d'onde, de 13,5 nanomètres. Les fabricants de semi-conducteurs l'utilisent pour tracer les lignes les plus fines des puces avancées destinées à l'intelligence artificielle et aux smartphones. Comme même l'air absorbe cette lumière, les machines fonctionnent sous vide et emploient des miroirs plutôt que des lentilles. L'entreprise néerlandaise ASML est le seul fabricant de machines EUV.

**Aussi connu sous le nom de:** EUV, EUVL, Lithographie EUV, EUV à haute ouverture numérique (High-NA EUV)

## Faits clés

- **Longueur d'onde:** 13,5 nm, soit plus de 14 fois plus courte que la lumière de 193 nm des machines plus anciennes [2]
- **Fabricant:** ASML uniquement ; 48 systèmes EUV livrés en 2025 [7]
- **Prix (Tom's Hardware):** Environ 180 millions de dollars (NXE:3800E) ; environ 380 millions de dollars (EXE:5200B, High-NA) (au 2026-05-01) [7]
- **Résolution:** 13 nm (EUV standard) ; 8 nm (High-NA EUV) [3]
- **Part utilisée pour les puces d'IA de Nvidia (estimation Epoch AI):** 5,8 à 8,9 % de la capacité mondiale d'EUV en 2026 (au 2026-12-22) [1]

## Informations de base

- **Longueur d'onde:** 13,5 nm [2]
- **Source lumineuse:** Plasma laser par gouttelettes d'étain (50 000 fois par seconde) [2]
- **Optique:** Trajet sous vide, miroirs multicouches, réticule réfléchissant [3]
- **EUV standard (NXE):** ON de 0,33 (0.33 NA), résolution de 13 nm [3]
- **High-NA EUV (EXE):** ON de 0,55 (0.55 NA), résolution de 8 nm [3]
- **Fabricant:** ASML (le seul) [1]
- **Livraisons en 2025:** 48 machines EUV (Tom's Hardware) [7]
- **Prix annoncés:** Environ 180 millions de dollars (NXE:3800E) ; environ 380 millions de dollars (EXE:5200B) (au 2026-05-01) [7]

## Comment la lithographie dans l'ultraviolet extrême génère la lumière et imprime les circuits

Pour générer une lumière de 13,5 nm, la lithographie EUV commerciale projette des gouttelettes d'étain en fusion d'environ 25 micromètres de large à 70 mètres par seconde, selon [ASML](https://mimirwiki.com/fr/wiki/asml).[2] Une première impulsion laser, plus faible, aplatit chaque gouttelette, puis une seconde impulsion, plus puissante, la vaporise en un plasma qui émet une lumière dans l'ultraviolet extrême ; ce cycle se répète 50 000 fois par seconde.[2]

Comme l'air absorbe la lumière de 13,5 nm, l'ensemble du trajet optique est maintenu sous vide.[3] Au lieu de lentilles en verre, les systèmes EUV font rebondir la lumière sur des miroirs multicouches afin de réduire d'un facteur quatre le motif du circuit provenant d'un réticule réfléchissant (le masque servant de modèle maître) sur la plaquette de silicium.[3] Les fabricants de puces n'impriment pas chaque couche en EUV : seules les couches les plus complexes y recourent, tandis que les couches plus simples utilisent encore d'anciens équipements dans l'ultraviolet profond (DUV).[3]

## Comparaison entre DUV, EUV et High-NA EUV

Une longueur d'onde plus courte permet de tracer des lignes plus fines. Les anciennes machines dans l'ultraviolet profond (DUV) équipées d'un laser au fluorure d'argon utilisent une lumière de 193 nm, tandis que la lumière EUV est plus de 14 fois plus courte.[2] L'ouverture numérique (ON, ou NA en anglais pour numerical aperture) décrit la quantité de lumière que le système optique peut capter, et une ouverture numérique plus élevée permet également d'obtenir des lignes plus fines.[3][6]

| Méthode | Longueur d'onde | ON (NA) | Plus petit motif | Exemple de machine |
| --- | --- | --- | --- | --- |
| DUV (fluorure d'argon) | 193 nm [2] | 1,35 (immersion NXT:2100i) [7] | 38 nm (ASML) [2] | TWINSCAN NXT:2100i [7] |
| EUV (basse ON / low-NA) | 13,5 nm [2] | 0,33 [3] | 13 nm [3] | NXE:3800E [7] |
| High-NA EUV | 13,5 nm [2] | 0,55 [3] | 8 nm [3] | EXE:5200B [7] |

L'EUV à haute ouverture numérique (High-NA EUV) entraîne de nouvelles difficultés, selon *Semiconductor Engineering*. L'image reste nette sur une plage de hauteurs plus restreinte, et la zone imprimée en une seule exposition est réduite dans une direction, de sorte que les grands circuits peuvent devoir être assemblés à partir de deux expositions.[6]

## Histoire de la lithographie EUV, du laboratoire à l'usine

Selon le récit historique d'ASML, le chercheur japonais Hiroo Kinoshita a projeté les premières images EUV au milieu des années 1980 et a présenté ses résultats lors d'une conférence en 1986.[4] ASML a commencé à développer des systèmes EUV en 1997 et a livré ses premiers prototypes au centre de recherche belge imec ainsi qu'à l'université d'État de New York à Albany (State University of New York at Albany) en 2006.[4]

En 2010, ASML a expédié son premier équipement de préproduction, le `NXE:3100`, à un laboratoire de recherche de Samsung. Il a fallu neuf années supplémentaires avant que des clients ne commercialisent des produits fabriqués avec l'EUV.[4] ASML affirme avoir investi plus de 6 milliards d'euros sur 17 ans pour amener l'EUV au stade de la production industrielle.[3]

## Fabricant, prix, utilisateurs des machines EUV et règles d'exportation vers la Chine

L'entreprise néerlandaise ASML est la seule à fabriquer des machines EUV.[1][7] Selon *Tom's Hardware* (1er mai 2026), ASML a livré 48 systèmes EUV en 2025, au prix d'environ 180 millions de dollars pour un `NXE:3800E` et d'environ 380 millions de dollars pour un modèle High-NA `EXE:5200B`.[7] TrendForce a rapporté le 17 juillet 2025 qu'ASML avait confirmé sa première livraison d'un système High-NA `EXE:5200`, qui serait liée aux préparatifs du procédé `14A` d'Intel.[9]

- **Intel :** Prévoit d'utiliser le High-NA EUV pour son procédé `14A`, en visant une production d'essai (risk production) en 2027 (*Tom's Hardware*).[7]
- **SK hynix :** A installé un système High-NA commercial dans son usine M16 à Icheon, en Corée du Sud, en septembre 2025 (*Tom's Hardware*).[7]
- **[Samsung Electronics](https://mimirwiki.com/fr/wiki/samsung-foundry) :** A reçu son premier `EXE:5200B` en octobre 2025 (*Tom's Hardware*).[7]
- **TSMC :** A déclaré qu'il n'utiliserait pas le High-NA EUV pour ses nœuds `A16` ou `A14` (*Tom's Hardware*).[7]
- **imec :** A annoncé l'arrivée d'un système High-NA `EXE:5200` d'ASML le 18 mars 2026.[5]

Aucune machine EUV n'a jamais été vendue à la Chine. Les ventes sont bloquées depuis 2019 sous la pression des États-Unis, bien que des clients chinois aient passé commande, selon *Tom's Hardware*.[7] La loi américaine de modernisation des contrôles à l'exportation ([Export Controls Modernization Act](https://mimirwiki.com/fr/wiki/export-controls-modernization-act)), adoptée par le Congrès en décembre 2026, pourrait également affecter des machines moins avancées ainsi que leur maintenance si elle est promulguée, d'après BBC News.[8]

## Estimation de la capacité EUV utilisée par les puces d'IA de Nvidia

Le 22 décembre 2026, le groupe de recherche Epoch AI a publié une estimation fondée sur un modèle évaluant la part de la capacité mondiale d'impression de plaquettes en EUV consacrée à la fabrication des puces d'IA de [Nvidia](https://mimirwiki.com/fr/wiki/nvidia).[1] Une exposition correspond au passage unique d'une plaquette de silicium dans une machine EUV pour imprimer une couche de circuit.[1]

| Année | Part de la capacité mondiale d'EUV (fourchette estimée) | Expositions (estimation) |
| --- | --- | --- |
| 2023 | 0,6 à 1,2 % [1] | 0,73 million [1] |
| 2025 | 4,1 à 6,6 % [1] | 7,4 millions [1] |
| 2026 | 5,8 à 8,9 % [1] | 12,6 millions [1] |

Environ 60 % de cette croissance provient de la [mémoire à large bande passante (HBM)](https://mimirwiki.com/fr/wiki/hbm4e) associée aux puces, selon Epoch AI.[1] En 2026, le nombre d'expositions destinées aux puces de Nvidia a augmenté d'environ 72 %, tandis que la capacité mondiale d'EUV progressait de 24 à 25 %.[1] Ces estimations reposent sur l'hypothèse que les puces sont imprimées deux trimestres avant leur vente, de sorte que les chiffres à partir du deuxième trimestre 2026 s'appuient en partie sur des prévisions commerciales.[1] Nvidia et ses fournisseurs publient peu de données sous-jacentes.[1]

## Questions fréquentes

### Qu'est-ce que la lithographie dans l'ultraviolet extrême (EUV) ?

La lithographie dans l'ultraviolet extrême (EUV) est un procédé de fabrication de semi-conducteurs qui imprime des circuits sur des plaquettes de silicium à l'aide d'une lumière de 13,5 nanomètres. Les fabricants l'utilisent pour les couches les plus complexes des puces avancées et emploient d'anciennes machines dans l'ultraviolet profond (DUV) pour le reste. [2][3]

### Qui fabrique les machines de lithographie EUV ?

L'entreprise néerlandaise ASML est la seule à fabriquer des machines EUV. Elle en a livré 48 en 2025, selon Tom's Hardware. [1][7]

### Combien coûte une machine EUV ?

Une machine EUV coûte environ 180 millions de dollars (modèle NXE:3800E d'ASML), et le modèle plus récent à haute ouverture numérique (High-NA) EXE:5200B coûte environ 380 millions de dollars, selon Tom's Hardware en mai 2026. [7]

### Quelle est la différence entre le High-NA EUV et l'EUV standard ?

Le High-NA EUV utilise la même lumière de 13,5 nm mais en capte davantage : l'ouverture numérique (ON, ou NA) passe de 0,33 à 0,55. Cela permet d'imprimer des motifs de 8 nm, contre 13 nm pour l'EUV standard. En contrepartie, la surface imprimée en une seule exposition est plus petite dans une direction. [3][6]

### La Chine peut-elle acheter des machines de lithographie EUV ?

Non. Aucune machine EUV n'a jamais été vendue à la Chine, et les ventes sont bloquées depuis 2019 sous la pression des États-Unis, selon Tom's Hardware. La loi américaine Export Controls Modernization Act, adoptée par le Congrès en décembre 2026, pourrait également toucher des machines moins avancées et la maintenance si elle entre en vigueur. [7][8]

### Quelle part de la capacité mondiale d'EUV les puces d'IA de Nvidia utilisent-elles ?

La fabrication des puces d'IA de Nvidia a mobilisé une part estimée entre 5,8 et 8,9 % de la capacité mondiale d'EUV en 2026, contre 0,6 à 1,2 % en 2023, selon Epoch AI. Environ 60 % de cette hausse provient de la mémoire à large bande passante associée aux puces. [1]

## Phrases citables

- La lithographie dans l'ultraviolet extrême (EUV) imprime des circuits de puces à l'aide d'une lumière de 13,5 nm, soit une longueur d'onde plus de 14 fois plus courte que les 193 nm du DUV au fluorure d'argon. [2]
- Selon ASML, la lumière EUV est générée 50 000 fois par seconde en frappant des gouttelettes d'étain en fusion (d'environ 25 micromètres de large, se déplaçant à 70 m/s) avec deux impulsions laser sous vide. [2][3]
- ASML produit deux gammes d'EUV : les systèmes NXE à ouverture numérique de 0,33 (résolution de 13 nm) et les systèmes High-NA EXE à ouverture numérique de 0,55 (résolution de 8 nm). [3]
- ASML a lancé son programme EUV en 1997, livré ses premiers prototypes en 2006 et expédié la machine de préproduction NXE:3100 à Samsung en 2010. [4]
- ASML est le seul fabricant de machines EUV ; il en a livré 48 en 2025, et elles coûtent environ 180 millions de dollars (NXE:3800E) ou 380 millions de dollars (High-NA EXE:5200B), selon Tom's Hardware. [1][7]
- Intel prévoit d'utiliser le High-NA EUV pour son procédé 14A, SK hynix et Samsung Electronics ont reçu des machines High-NA en 2025, et TSMC a indiqué qu'il n'utiliserait pas le High-NA pour ses procédés A16 et A14. [7]
- Epoch AI estime que la fabrication des puces d'IA de Nvidia a représenté de 5,8 à 8,9 % de la capacité mondiale d'EUV en 2026, contre 0,6 à 1,2 % en 2023. [1]
- Aucune machine EUV n'a jamais été vendue à la Chine ; les ventes sont bloquées depuis 2019 sous la pression des États-Unis, selon Tom's Hardware. [7]

## Chronologie

- 1986: Hiroo Kinoshita présente les premières images EUV projetées lors d'une conférence. [4]
- 1997: ASML entame le développement commercial de la lithographie EUV. [4]
- 2006: ASML livre ses premiers prototypes de machines EUV à l'imec en Belgique et à l'université d'État de New York à Albany (State University of New York at Albany). [4]
- 2010: ASML livre son premier équipement EUV de préproduction, le NXE:3100, à un laboratoire de recherche de Samsung. [4]
- 2025-07-17: TrendForce rapporte qu'ASML a confirmé sa première livraison d'un système High-NA EUV EXE:5200, qui serait liée aux préparatifs du procédé 14A d'Intel. [9]
- 2025-09: SK hynix installe un système High-NA EUV commercial dans son usine M16 à Icheon (Tom's Hardware). [7]
- 2025-10: Samsung Electronics reçoit son premier système High-NA EUV EXE:5200B (Tom's Hardware). [7]
- 2026-03-18: L'imec annonce l'arrivée d'un système High-NA EUV EXE:5200 d'ASML. [5]
- 2026-12-22: Epoch AI estime que la fabrication des puces d'IA de Nvidia a absorbé entre 5,8 et 8,9 % de la capacité mondiale d'EUV en 2026. [1]

## Sources

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. publié 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (consulté 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (consulté 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (consulté 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. publié 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (consulté 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. publié 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (consulté 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (consulté 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. publié 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (consulté 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. publié 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (consulté 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. publié 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (consulté 2026-12-28; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Lithographie dans l'ultraviolet extrême (EUV)." Version 997d7b83, 2026-12-28. https://mimirwiki.com/fr/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/fr/wiki/euv-lithography](https://mimirwiki.com/fr/wiki/euv-lithography)
