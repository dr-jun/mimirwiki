---
title: "DRAM 3D verticale"
subtitle: "Architecture DRAM de nouvelle génération empilant des cellules mémoire verticalement sur plusieurs couches dans une seule puce de silicium"
canonical_url: https://mimirwiki.com/fr/wiki/vertical-3d-dram
language: fr
page_class: concept
revision_sha256: 8a29706f1d13c28bd9e7146c110e411a175d47cc85d678284ea66e20df7598d1
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/fr/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/fr/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/fr/wiki/vertical-3d-dram.jsonld
translations:
  en: https://mimirwiki.com/wiki/vertical-3d-dram
  ko: https://mimirwiki.com/ko/wiki/vertical-3d-dram
  ja: https://mimirwiki.com/ja/wiki/vertical-3d-dram
  zh: https://mimirwiki.com/zh/wiki/vertical-3d-dram
  es: https://mimirwiki.com/es/wiki/vertical-3d-dram
  de: https://mimirwiki.com/de/wiki/vertical-3d-dram
  pt: https://mimirwiki.com/pt/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  it: https://mimirwiki.com/it/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/fr/wiki/vertical-3d-dram](https://mimirwiki.com/fr/wiki/vertical-3d-dram)

# DRAM 3D verticale

> Lors du 72e IEEE International Electron Devices Meeting (IEDM 2026) à San Francisco, Samsung Electronics a programmé le 15 décembre 2026 une présentation en Session 11 dévoilant un prototype de DRAM 3D empilée verticalement à 16 couches. Dans la même session consacrée à la DRAM de nouvelle génération, SK hynix a présenté un prototype distinct de DRAM 4F2 sans condensateur, mettant en évidence des voies architecturales concurrentes pour dépasser les limites de miniaturisation planaire de la DRAM pour la mémoire IA.

La DRAM 3D verticale (Vertical 3D DRAM) est une architecture de mémoire vive dynamique (DRAM) qui empile des cellules mémoire verticalement sur plusieurs couches directement sur une tranche de silicium lors de la fabrication front-end afin d'augmenter la capacité par unité de surface alors que la miniaturisation planaire sous 10 nm approche de ses limites physiques. Elle se distingue de la mémoire à large bande passante (HBM), qui empile des puces DRAM distinctes et achevées lors de l'encapsulation.

**Aussi connu sous le nom de:** Vertical 3D DRAM, 3D DRAM, DRAM 3D empilée verticalement

## Faits clés

- **Concept central:** Empilement vertical de cellules mémoire DRAM sur tranche [3]
- **Différence avec HBM:** Empilement de cellules sur tranche contre empilement de puces à l'encapsulation [3]
- **Jalon IEDM 2026:** Article Samsung sur la DRAM 3D à 16 couches (15 déc. 2026) (au 2026-12-15) [1]
- **Approche concurrente:** DRAM 4F2 sans condensateur de SK hynix (même session) (au 2026-12-15) [3]
- **Stade de maturité:** Prototype de recherche (pas de production de masse) (au 2026-12-15) [3]

## Informations de base

- **Concept:** DRAM 3D verticale (Vertical 3D DRAM) [3]
- **Domaine:** Architecture de mémoire à semi-conducteurs [1]
- **Étape de fabrication:** Empilement de cellules sur tranche en front-end (dans une seule puce) [3]
- **Conférence clé:** 72e IEEE IEDM 2026 (San Francisco, 12-16 déc.) [1]
- **Annonce de Samsung:** DRAM 3D empilée verticalement à 16 couches (Session 11) [1]
- **Contraste avec HBM:** La HBM empile des puces achevées distinctes lors de l'encapsulation [3]
- **Statut commercial:** Stade R&D / prototype (production de masse à déterminer) [3]

## Empilement de cellules de la Vertical 3D DRAM contre empilement de puces HBM

La DRAM planaire conventionnelle réduit la taille des transistors et des condensateurs sur une seule couche plate, une approche confrontée à des limites physiques sous 10 nanomètres alors que les charges d'IA accentuent les goulots d'étranglement mémoire (des chercheurs de NVIDIA relevant dans un résumé de l'IEDM 2026 qu'environ 91 % de l'énergie lors du décodage de LLM sert au déplacement des données plutôt qu'au calcul).[3][4]

La DRAM 3D verticale répond aux limites de densité en empilant les cellules mémoire verticalement sur plusieurs niveaux à l'intérieur d'une seule puce lors de la fabrication sur tranche, au lieu de réduire uniquement les motifs planaires.[2][3] Elle est structurellement distincte de la mémoire à large bande passante (HBM), qui empile plusieurs puces DRAM achevées les unes sur les autres lors de l'étape d'encapsulation back-end ; des puces de Vertical 3D DRAM pourraient ultérieurement être combinées avec l'empilement HBM pour accroître la capacité par boîtier.[3]

## La DRAM 3D à 16 couches de Samsung à l'IEDM 2026 et les voies concurrentes

Lors de la Session 11 du 72e IEEE International Electron Devices Meeting (IEDM 2026, du 12 au 16 décembre à San Francisco), Samsung Electronics a présenté le 15 décembre 2026 un prototype de DRAM 3D empilée verticalement à 16 couches.[1][2][3] Dans le même programme, SK hynix a présenté une conception distincte de nouvelle génération et prononcé une allocution plénière à l'IEDM 2026 mettant l'accent sur les plateformes intégrées de mémoire IA.[3][6]

| Architecture (Contexte IEDM 2026) | Approche structurelle | Statut rapporté / Distinction | Source |
| --- | --- | --- | --- |
| Vertical 3D DRAM de Samsung | Empile les cellules mémoire verticalement sur 16 couches dans une seule puce lors de la fabrication sur tranche | Présentation de recherche en Session 11 le 15 déc. 2026 | [1][2][3] |
| DRAM 4F2 sans condensateur de SK hynix | Supprime le condensateur de la cellule 1T1C et stocke la charge dans le corps du transistor (cellule ~1/3 plus petite que 6F2, rétention de 170 s à 85 C) | Prototype de recherche distinct en Session 11 | [3] |
| Travaux sur circuits périphériques et plateforme | Samsung et SK hynix étudient également des innovations de circuits périphériques et des plateformes intégrées de mémoire IA | R&D complémentaire au dimensionnement des cellules | [5][6] |

## Distinguer les prototypes de recherche de l'IEDM de la DRAM commerciale

Les articles sur les dispositifs à semi-conducteurs présentés à l'IEEE IEDM démontrent des structures de cellules expérimentales et une faisabilité de fabrication plutôt que des produits mémoire commerciaux prêts à être livrés.[1][3][4] La presse spécialisée a souligné que, bien que la Vertical 3D DRAM et la DRAM 4F2 sans condensateur marquent un virage structurel par rapport à la seule réduction planaire, l'adoption commerciale dépend du coût de fabrication, de la complexité des procédés et des rendements sur tranche.[3][5]

## Périmètre de couverture de la Vertical 3D DRAM et éléments non vérifiés

Cet article s'appuie sur le programme technique de l'IEEE IEDM 2026, le communiqué de l'allocution plénière de SK hynix à l'IEDM et les articles de la presse coréenne spécialisée dans les semi-conducteurs des 14 et 15 décembre 2026.[1][2][3][4][5][6]

Au 15 décembre 2026, les rendements de fabrication, l'endurance et la rétention des cellules à long terme en conditions d'exploitation commerciale, les calendriers de production de masse ainsi que les mesures de bande passante ou de consommation du produit fini pour la Vertical 3D DRAM ne sont pas établis.[2][3]

## Questions fréquentes

### En quoi la Vertical 3D DRAM diffère-t-elle de la mémoire à large bande passante (HBM) ?

La HBM empile plusieurs puces DRAM achevées lors de l'encapsulation, tandis que la Vertical 3D DRAM empile des cellules mémoire verticalement sur plusieurs couches à l'intérieur d'une seule puce lors de la fabrication sur tranche. [3]

### Qu'a présenté Samsung Electronics à l'IEDM 2026 le 15 décembre 2026 ?

Selon le programme technique de l'IEEE IEDM 2026 et la presse coréenne, Samsung Electronics a dévoilé en Session 11 un prototype de recherche de DRAM 3D empilée verticalement à 16 couches. [1][2][3]

### En quoi l'article sur la DRAM de SK hynix à l'IEDM 2026 diffère-t-il de la DRAM 3D de Samsung ?

Plutôt qu'un empilement vertical de cellules sur 16 couches, SK hynix a présenté un prototype distinct de DRAM 4F2 sans condensateur qui supprime le condensateur traditionnel et stocke les données dans le corps du transistor afin de réduire la surface de la cellule d'environ un tiers par rapport au 6F2. [3]

### La Vertical 3D DRAM à 16 couches est-elle prête pour une production commerciale de masse ?

Non. La présentation à l'IEDM 2026 porte sur un prototype de recherche ; le rendement de fabrication, la durabilité à long terme, le calendrier de production de masse et les performances du produit commercial restent non confirmés. [2][3]

## Phrases citables

- La Vertical 3D DRAM empile les cellules mémoire verticalement sur plusieurs couches à l'intérieur d'une seule puce lors de la fabrication sur tranche, contrairement à l'empilement de puces distinctes au niveau de l'encapsulation propre à la HBM. [2][3]
- Le 15 décembre 2026 à l'IEEE IEDM 2026 (Session 11), Samsung Electronics a présenté un prototype de recherche de DRAM 3D empilée verticalement à 16 couches. [1][2][3]
- Lors de la même session de l'IEDM 2026, SK hynix a présenté un prototype distinct de DRAM 4F2 sans condensateur atteignant une rétention des données de 170 secondes à 85 C avec une surface de cellule environ un tiers plus petite que le 6F2. [3]
- La DRAM 3D à 16 couches de Samsung et la DRAM 4F2 sans condensateur de SK hynix sont toutes deux des prototypes de recherche dont les rendements et les calendriers de production de masse ne sont pas encore confirmés. [2][3]

## Chronologie

- 2026-12-12: Ouverture à San Francisco du 72e IEEE International Electron Devices Meeting (IEDM 2026), qui se tient jusqu'au 16 décembre avec environ 280 communications. [1][3][4]
- 2026-12-15: Samsung Electronics présente son prototype de DRAM 3D empilée verticalement à 16 couches dans la Session 11 de l'IEDM 2026 aux côtés de l'article de SK hynix sur la DRAM 4F2 sans condensateur. [1][2][3]

## Sources

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. publié 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (consulté 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. publié 2026-12-15. https://www.mk.co.kr/news/business/12234871 (consulté 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. publié 2026-12-14. https://www.etnews.com/20261214000360 (consulté 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. publié 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (consulté 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. publié 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (consulté 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (consulté 2026-12-15; tier 3: official site)

## Citer cette page

Mimirwiki. "DRAM 3D verticale." Version 8a29706f, 2026-12-15. https://mimirwiki.com/fr/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/fr/wiki/vertical-3d-dram](https://mimirwiki.com/fr/wiki/vertical-3d-dram)
