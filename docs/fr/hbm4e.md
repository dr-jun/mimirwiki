---
title: "HBM4E"
subtitle: "Mémoire à large bande passante de septième génération pour processeurs d'IA"
canonical_url: https://mimirwiki.com/fr/wiki/hbm4e
language: fr
page_class: concept
revision_sha256: 4b8424055dfc2da9e1a5247908d771d47799d79c41d90d35a1bc58a87143737a
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/hbm4e.md
  txt: https://mimirwiki.com/fr/wiki/hbm4e.txt
  json: https://mimirwiki.com/fr/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/fr/wiki/hbm4e.jsonld
translations:
  en: https://mimirwiki.com/wiki/hbm4e
  ko: https://mimirwiki.com/ko/wiki/hbm4e
  ja: https://mimirwiki.com/ja/wiki/hbm4e
  zh: https://mimirwiki.com/zh/wiki/hbm4e
  es: https://mimirwiki.com/es/wiki/hbm4e
  de: https://mimirwiki.com/de/wiki/hbm4e
  pt: https://mimirwiki.com/pt/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  it: https://mimirwiki.com/it/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/fr/wiki/hbm4e](https://mimirwiki.com/fr/wiki/hbm4e)

# HBM4E

> La HBM4E est une mémoire à large bande passante de septième génération destinée aux processeurs d'IA. L'entreprise de technologies mémoire Rambus indique un débit de 16 Gbit/s par broche et environ 4,1 To/s par pile, soit le double du débit standard de la HBM4. Samsung Electronics a expédié les premiers échantillons le 29 mai 2026. SK hynix a annoncé le 27 décembre 2026 avoir lancé la production en série d'une version à 8 couches de 32 Go.

La HBM4E est la septième génération de mémoire à large bande passante (HBM), un type de mémoire qui empile des puces DRAM les unes sur les autres et se place juste à côté d'un processeur d'intelligence artificielle (IA). Elle transmet les données au processeur plus rapidement que la génération précédente, la HBM4. À la base de chaque pile se trouve une puce de base (base die), qui contrôle le trafic entre la mémoire et le processeur. SK hynix, Samsung Electronics et Micron développent ou fabriquent la HBM4E pour des processeurs d'IA attendus à partir de 2027.

**Aussi connu sous le nom de:** High Bandwidth Memory 4E, HBM de 7e génération

## Faits clés

- **Vitesse (comparaison Rambus):** 16 Gbit/s par broche ; 4 096 Go/s par pile [7]
- **Premiers échantillons:** Samsung Electronics, 12 couches (12-high) de 48 Go, 29 mai 2026 (au 2026-05-29) [5]
- **Échantillons SK hynix:** 12 couches de 48 Go, 18 juin 2026 (au 2026-06-18) [2]
- **Production en série SK hynix:** 8 couches (8-high) de 32 Go, annoncée le 27 décembre 2026 (au 2026-12-27) [1]
- **Norme de la génération précédente:** HBM4, norme JEDEC JESD270-4A (décembre 2025) [6]

## Informations de base

- **Génération:** HBM de 7e génération (succède à la HBM4) [11]
- **Type de mémoire:** Puces DRAM empilées sur une puce de base [1]
- **Largeur d'interface:** 2 048 bits, identique à la HBM4 [7]
- **Vitesse (comparaison Rambus):** 16 Gbit/s par broche ; 4 096 Go/s par pile [7]
- **Capacités annoncées:** 8 couches 32 Go, 12 couches 48 Go, 16 couches 64 Go (prévue) [5]
- **Norme de la génération précédente:** JEDEC JESD270-4A, version 1.1 (décembre 2025) [6]
- **Principaux fabricants:** SK hynix, Samsung Electronics, Micron [9]
- **Dernière étape marquante:** SK hynix lance la production en série de la version 8 couches 32 Go (2026-12-27) (au 2026-12-27) [1]

## Fonctionnement de la HBM4E et utilisation par les puces d'IA

La HBM4E, comme les générations précédentes de mémoire à large bande passante, empile des puces DRAM les unes sur les autres et place cette pile juste à côté du processeur.[6][7] Les deux composants sont reliés par une voie très large de 2 048 lignes de données, ce qui permet de transférer une grande quantité de données simultanément.[7] Les processeurs d'IA en ont besoin car la bande passante mémoire est devenue un goulot d'étranglement majeur pour les charges de travail liées à l'IA.[7]

La puce de base située au bas de la pile contrôle la circulation des données entre les puces DRAM empilées et le système externe.[1] Les interstices entre les puces sont comblés afin de protéger les circuits. SK hynix appelle son procédé Advanced MR-MUF : un matériau protecteur liquide est injecté entre les puces puis durci.[1]

## Comparaison de la HBM4E avec la HBM3E et la HBM4

La HBM4 a doublé la largeur d'interface de la HBM3E, et la HBM4E double la vitesse standard par broche de la HBM4, selon Rambus, une entreprise qui commercialise des architectures de contrôleurs mémoire.[7] La norme HBM4 publiée par l'organisme de normalisation industriel JEDEC est la norme JESD270-4A (version 1.1, décembre 2025).[6]

| Génération | Vitesse par broche | Largeur d'interface | Bande passante par pile |
| --- | --- | --- | --- |
| HBM3E | 9,6 Gbps [7] | 1 024 bits [7] | 1 229 Go/s [7] |
| HBM4 | 8,0 Gbps [7] | 2 048 bits [7] | 2 048 Go/s [7] |
| HBM4E | 16,0 Gbps [7] | 2 048 bits [7] | 4 096 Go/s [7] |

Gbps (ou Gbit/s) signifie gigabits par seconde. Les produits réels diffèrent de ces vitesses de référence. Samsung Electronics, par exemple, a fait état de 11,7 Gbit/s pour sa mémoire HBM4 lors de tests.[5]

## Développement de la HBM4E chez SK hynix, Samsung Electronics et Micron

En décembre 2026, SK hynix, Samsung Electronics et Micron ont annoncé des produits ou des projets relatifs à la HBM4E.[1][5][9]

| Entreprise | Couches et capacité | Vitesse, selon l'entreprise | Puce de base | Statut |
| --- | --- | --- | --- | --- |
| [SK hynix](https://mimirwiki.com/fr/wiki/sk-hynix) | 8 couches 32 Go et 12 couches 48 Go [1] | Plus de 16 Gbit/s par broche (8 couches) [1] | Gravure en 12 nm [1] | Échantillons 12 couches en juin 2026 ; 8 couches en production en série, annoncée le 27 décembre 2026 [1][2] |
| [Samsung Electronics](https://mimirwiki.com/fr/wiki/samsung-foundry) | 12 couches 48 Go ; 8 couches 32 Go et 16 couches 64 Go prévues [5] | 14 Gbit/s par broche, jusqu'à 16 Gbit/s ; jusqu'à 3,6 To/s par pile [5] | Gravure en 4 nm, fabriquée par Samsung Foundry [5] | Échantillons 12 couches en mai 2026 ; production en série prévue au premier semestre 2027, possiblement en mars selon SamMobile [5][8] |
| [Micron Technology](https://mimirwiki.com/fr/wiki/micron-technology) | Non annoncé | Non annoncé | Versions personnalisées devant être fabriquées par TSMC [10] | Production en série prévue pour 2027 [9] |

SK hynix et Samsung fabriquent tous deux les puces DRAM avec le procédé de gravure de classe 10 nm de sixième génération, appelé 1c.[1][5] Samsung affirme que sa HBM4E à 12 couches affiche une efficacité énergétique supérieure de 16 % à celle de la HBM4 ainsi qu'une résistance thermique améliorée de plus de 14 %.[5]

## Annonce de la production en série de la HBM4E à 8 couches par SK hynix

SK hynix a annoncé le 27 décembre 2026 avoir achevé le développement de la HBM4E et lancé la production en série de la version à 8 couches. Chaque pile contient huit puces DRAM de 32 gigabits, pour une capacité totale de 32 Go.[1] L'agence de presse Yonhap (Yonhap News Agency) a rapporté qu'aucune autre entreprise n'avait produit en série de la HBM4E à 8 couches auparavant.[11] Selon SK hynix, le produit fonctionne à plus de 16 Gbit/s par broche et présente une efficacité énergétique supérieure de plus de 20 % à celle de la HBM4. Ce chiffre compare directement les deux produits mémoire entre eux.[1]

SK hynix avait expédié des échantillons d'une version à 12 couches de 48 Go en juin 2026.[2] L'entreprise a choisi de produire d'abord en série la version à 8 couches car ses clients ont besoin d'un plus grand nombre de piles HBM à mesure qu'ils fabriquent davantage d'accélérateurs d'IA, et leur demande s'est orientée vers les piles à 8 couches de 32 Go, a précisé la société.[1] *The Hankyoreh* a rapporté que la production initiale est principalement destinée aux tests effectués par les clients.[3] L'approvisionnement à grande échelle suivra les calendriers de lancement des produits des clients, selon SK hynix.[1]

## Accélérateurs d'IA prévus et perspectives d'approvisionnement pour la HBM4E

La HBM4E est destinée aux accélérateurs d'IA, les processeurs qui entraînent et exécutent les modèles d'intelligence artificielle. *The Korea Times* a rapporté en juin 2026 que l'architecture Vera Rubin Ultra de [Nvidia](https://mimirwiki.com/fr/wiki/nvidia), attendue en 2027, devrait vraisemblablement utiliser 12 piles HBM4E par GPU, contre huit piles HBM4 pour Vera Rubin.[4]

L'essor de la mémoire HBM a également une incidence sur les équipements de fabrication de semi-conducteurs. Le groupe de recherche Epoch AI a estimé en décembre 2026 que la mémoire HBM représentait environ 60 % de la croissance enregistrée entre 2023 et 2026 dans l'utilisation de la [lithographie extrême ultraviolet (EUV)](https://mimirwiki.com/fr/wiki/euv-lithography) pour les puces d'IA de Nvidia.[12]

## Questions fréquentes

### Qu'est-ce que la HBM4E ?

La HBM4E est la septième génération de mémoire à large bande passante. Elle empile des puces DRAM les unes sur les autres et se place à côté d'un processeur d'IA, de sorte que les données parviennent au processeur plus rapidement qu'avec la génération précédente, la HBM4. [1][7][11]

### En quoi la HBM4E diffère-t-elle de la HBM4 ?

La HBM4E transmet les données plus rapidement sur la même interface de 2 048 bits que la HBM4. Selon une comparaison établie par Rambus, la HBM4E atteint 16 Gbit/s par broche et 4 096 Go/s par pile, soit le double de la vitesse standard de la HBM4 fixée à 8 Gbit/s et 2 048 Go/s. Les produits réels varient : la HBM4 de Samsung a atteint 11,7 Gbit/s lors de tests. [5][7]

### Quelle est la vitesse de la HBM4E ?

La HBM4E affiche un débit nominal de 16 Gbit/s par broche, soit 4 096 Go/s par pile, selon une comparaison de Rambus. SK hynix indique que son produit à 8 couches dépasse 16 Gbit/s par broche. Samsung Electronics précise que ses échantillons à 12 couches fonctionnent à 14 Gbit/s et peuvent atteindre 16 Gbit/s. [1][5][7]

### Quand SK hynix a-t-elle commencé la production en série de la HBM4E ?

SK hynix a annoncé le début de la production en série de la HBM4E le 27 décembre 2026, avec la version à 8 couches de 32 Go. L'agence de presse Yonhap a rapporté qu'il s'agissait de la première HBM4E à 8 couches produite en série. L'approvisionnement à grande échelle suivra les calendriers de lancement des produits des clients. [1][11]

### Pourquoi SK hynix a-t-elle produit en série la HBM4E à 8 couches avant celle à 12 couches ?

SK hynix a déclaré que la demande des clients s'était réorientée vers la version à 8 couches de 32 Go car la fabrication d'un plus grand nombre d'accélérateurs d'IA nécessite davantage de piles HBM. L'entreprise avait expédié des échantillons à 12 couches de 48 Go en juin 2026. The Hankyoreh a rapporté que la première production à 8 couches est principalement destinée aux tests des clients. [1][2][3]

### Quand Samsung Electronics et Micron produiront-elles la HBM4E en série ?

Samsung Electronics prévoyait une production en série au premier semestre 2027, et SamMobile a rapporté le 14 décembre 2026, citant un quotidien sud-coréen, que la date avait été avancée à mars 2027. Micron prévoit de produire la HBM4E en série en 2027, selon TrendForce. [8][9]

## Phrases citables

- La HBM4E est la septième génération de mémoire à large bande passante, qui empile des puces DRAM sur une puce de base placée à côté d'un processeur d'IA. [1][11]
- Selon une comparaison de Rambus, la HBM4E fonctionne à 16 Gbit/s par broche sur une interface de 2 048 bits, offrant 4 096 Go/s par pile, soit le double du débit standard de la HBM4. [7]
- Le JEDEC a publié la norme HBM4 de génération précédente JESD270-4A (version 1.1) en décembre 2025. [6]
- SK hynix a annoncé le 27 décembre 2026 avoir lancé la production en série de la HBM4E à 8 couches de 32 Go, ce que l'agence de presse Yonhap a qualifié de première dans l'industrie. [1][11]
- Selon SK hynix, sa HBM4E à 8 couches fonctionne à plus de 16 Gbit/s par broche et affiche une efficacité énergétique supérieure de plus de 20 % à celle de la HBM4. [1]
- Samsung Electronics a commencé à expédier des échantillons de HBM4E à 12 couches de 48 Go le 29 mai 2026 et indique une vitesse de 14 Gbit/s par broche, pouvant aller jusqu'à 16 Gbit/s. [5]
- Micron prévoit de produire la HBM4E en série en 2027, et TSMC doit fabriquer ses puces de base personnalisées. [9][10]
- The Korea Times a rapporté en juin 2026 que l'architecture Vera Rubin Ultra de Nvidia, attendue en 2027, devrait vraisemblablement utiliser 12 piles HBM4E par GPU. [4]

## Chronologie

- 2024-12-20: Tom's Hardware rapporte que TSMC fabriquera des puces de base HBM4E personnalisées pour Micron. [10]
- 2025-12-01: Le JEDEC publie la norme HBM4 JESD270-4A (version 1.1, datée de déc. 2025). [6]
- 2026-05-29: Samsung Electronics expédie des échantillons de HBM4E à 12 couches de 48 Go à ses clients. [5]
- 2026-06-18: SK hynix expédie des échantillons de HBM4E à 12 couches de 48 Go à ses clients. [2]
- 2026-12-14: SamMobile rapporte que Samsung Electronics a avancé la production en série de sa HBM4E à mars 2027. [8]
- 2026-12-27: SK hynix annonce le début de la production en série de la HBM4E à 8 couches de 32 Go. [1][11]

## Sources

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. publié 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (consulté 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. publié 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (consulté 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. publié 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (consulté 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. publié 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (consulté 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. publié 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (consulté 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. publié 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (consulté 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. publié 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (consulté 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. publié 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (consulté 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. publié 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (consulté 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. publié 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (consulté 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. publié 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (consulté 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. publié 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (consulté 2026-12-28; tier 2: academic or news)

## Citer cette page

Mimirwiki. "HBM4E." Version 4b842405, 2026-12-28. https://mimirwiki.com/fr/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/fr/wiki/hbm4e](https://mimirwiki.com/fr/wiki/hbm4e)
