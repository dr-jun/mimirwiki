---
title: "Conjecture de Beal"
subtitle: "Conjecture de théorie des nombres généralisant le dernier théorème de Fermat selon laquelle les solutions entières positives de x^i + y^j = z^k avec i, j, k >= 3 partagent un facteur premier commun"
canonical_url: https://mimirwiki.com/fr/wiki/beal-conjecture
language: fr
page_class: entity
revision_sha256: b57a1911f5534abef515b0383ebeb27d62582032ef850f3202d4b48b22552cd3
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/fr/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/fr/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/fr/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
  zh: https://mimirwiki.com/zh/wiki/beal-conjecture
  es: https://mimirwiki.com/es/wiki/beal-conjecture
  de: https://mimirwiki.com/de/wiki/beal-conjecture
  pt: https://mimirwiki.com/pt/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  it: https://mimirwiki.com/it/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
  ar: https://mimirwiki.com/ar/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/fr/wiki/beal-conjecture](https://mimirwiki.com/fr/wiki/beal-conjecture)

# Conjecture de Beal

> Le 14 décembre 2026, OpenAI a publié une prépublication de 45 pages ('Beal's conjecture and primes of order three') et des fichiers de formalisation Lean dans son dépôt openai/math en revendiquant une démonstration de la conjecture de Beal. Le 15 décembre 2026, le mathématicien du MIT Andrew Sutherland a publié des vérifications confirmant que les modules Lean d'OpenAI compilent et passent les contrôles automatisés d'exportation, tout en précisant que la preuve Lean diffère de celle de l'article et que l'évaluation indépendante par les pairs et l'attribution du prix restent en attente.

La conjecture de Beal est une conjecture de théorie des nombres stipulant que si x^i + y^j = z^k pour des entiers positifs x, y, z et des exposants entiers i, j, k >= 3, alors x, y et z doivent partager un diviseur premier commun. Formulée en 1993 par Andrew Beal (et indépendamment par Tijdeman et Zagier en 1994), elle généralise le dernier théorème de Fermat et est dotée d'un prix d'un million de dollars pour une démonstration évaluée par les pairs ou un contre-exemple.

**Aussi connu sous le nom de:** Beal Conjecture, Conjecture de Tijdeman-Zagier, Conjecture de Mauldin

## Faits clés

- **Énoncé:** Si x^i + y^j = z^k (i,j,k >= 3), alors pgcd(x,y,z) > 1 [1]
- **Origine:** Andrew Beal (1993 ; annoncée en 1997) ; Tijdeman et Zagier (1994) [1]
- **Prix Beal:** 1 million de dollars pour une démonstration évaluée par les pairs ou un contre-exemple [5]
- **Prépublication du 14 déc. 2026:** Manuscrit OpenAI de 45 pages + formalisation Lean dans openai/math (au 2026-12-16) [1]
- **Statut de vérification MIT:** Compilation isolée Lean v4.34.1 et contrôles d'exportation réussis (15 déc.) (au 2026-12-15) [4]

## Informations de base

- **Nom du problème:** Conjecture de Beal (Beal Conjecture) [1]
- **Domaine:** Théorie des nombres (équations diophantiennes) [1]
- **Équation:** x^i + y^j = z^k (entiers positifs ; i, j, k >= 3) [1]
- **Formulation:** 1993 (Andrew Beal) ; 1994 (Tijdeman-Zagier) [1]
- **Prix:** 1 000 000 $ (Prix Beal, nécessite une preuve évaluée par les pairs) [5]
- **Prépublication récente:** OpenAI (14 décembre 2026 ; 45 pages + code Lean) [1]
- **Statut de révision par les pairs:** En attente d'une évaluation mathématique indépendante par les pairs (au 16 déc. 2026) [6]

## Énoncé de la conjecture de Beal et lien avec le dernier théorème de Fermat

La conjecture de Beal affirme que si des entiers positifs x, y et z vérifient x^i + y^j = z^k avec des exposants entiers i, j, k >= 3, alors un nombre premier divise les trois bases x, y et z.[1][5] De manière équivalente, l'équation n'admet aucune solution en entiers positifs premiers entre eux deux à deux lorsque les trois exposants valent au moins 3.[1][5] Par exemple, 3^3 + 6^3 = 3^5 (27 + 216 = 243) et 2^3 + 2^3 = 2^4 (8 + 8 = 16) partagent chacun un facteur premier commun (respectivement 3 et 2).[5]

Dans le cas particulier d'exposants égaux (i = j = k >= 3), la conjecture est équivalente au dernier théorème de Fermat.[1] Andrew Beal a formulé le problème durant l'été 1993 et l'a annoncé en 1997 avec un prix financier (porté par la suite à 1 million de dollars) pour une preuve évaluée par les pairs ou un contre-exemple ; la même conjecture a été attribuée indépendamment à Robert Tijdeman et Don Zagier en 1994.[1][5][6]

## Prépublication d'OpenAI de décembre 2026 et résultats revendiqués

Le 14 décembre 2026, OpenAI a publié une prépublication de 45 pages intitulée *Beal's conjecture and primes of order three* accompagnée de fichiers de formalisation et de vérification en Lean dans son dépôt public GitHub `openai/math`.[1][2][3] Dans le résumé, OpenAI revendique une démonstration de la conjecture de Beal (et par conséquent une nouvelle démonstration du dernier théorème de Fermat), ainsi que des solutions à l'équation de Nagell-Ljunggren dans les entiers positifs et à l'équation de Catalan signée sur les rationnels.[1] Le manuscrit structure son étape analytique principale autour de bornes sur les nombres premiers apparaissant à l'ordre trois dans les sommes primitives d'entiers 3-pleins (3-full).[1]

## Vérifications Lean du MIT et statut de l'évaluation par les pairs

Le 15 décembre 2026, le mathématicien du MIT Andrew Sutherland a publié un journal de vérification public pour le commit `d8a83e95f278` d'`openai/math` (Lean v4.34.1), en distinguant la formalisation vérifiée par machine en Lean du manuscrit destiné aux lecteurs humains.[4]

| Aspect vérifié | Statut enregistré (15-16 décembre 2026) | Source |
| --- | --- | --- |
| Compilation Lean en bac à sable | Réussie (Lean v4.34.1, 194 secondes, 0 erreur, 0 panique) | [4] |
| Vérificateurs d'exportation | Réussis séquentiellement (après saturation mémoire lors d'une exécution parallèle initiale) ; repose sur d'importants calculs finis du noyau | [4] |
| Alignement article vs Lean | Le document de cadrage d'OpenAI indique que la preuve Lean de la conjecture de Beal diffère de la preuve figurant dans l'article associé | [4] |
| Évaluation indépendante par les pairs | Non encore achevée ; l'AFP et Omni ont relevé que la preuve revendiquée attend un examen indépendant par des mathématiciens | [6] |

## Portée de la conjecture de Beal et éléments non vérifiés

Cet article repose sur la prépublication d'OpenAI du 14 décembre 2026, le dépôt `openai/math` et son README de vérification, la page d'état de vérification du MIT publiée par Andrew Sutherland le 15 décembre, l'explication mathématique de Maths Spelled Out et la dépêche d'Omni du 16 décembre citant l'AFP.[1][2][3][4][5][6]

Au 16 décembre 2026, l'évaluation mathématique indépendante par les pairs de l'article complet et de la formalisation, la vérification de la correspondance entre l'énoncé formel et les axiomes avec la conjecture publiée, ainsi que toute attribution formelle du prix Beal demeurent non confirmées.[4][6]

## Questions fréquentes

### Qu'énonce la conjecture de Beal ?

Elle énonce que si x^i + y^j = z^k en entiers positifs avec des exposants i, j, k tous au moins égaux à 3, alors x, y et z doivent partager un facteur premier commun. [1][5]

### Quel est le lien entre la conjecture de Beal et le dernier théorème de Fermat ?

Lorsque les trois exposants sont égaux (i = j = k >= 3), la conjecture de Beal implique le dernier théorème de Fermat et lui est équivalente. [1][4]

### Qu'a publié OpenAI le 14 décembre 2026 ?

OpenAI a publié une prépublication de 45 pages ('Beal's conjecture and primes of order three') ainsi que du code de formalisation Lean dans son dépôt GitHub openai/math revendiquant une démonstration de la conjecture. [1][2][3]

### Qu'a confirmé le journal de vérification du MIT du 15 décembre 2026 et que reste-t-il en suspens ?

Le mathématicien du MIT Andrew Sutherland a rapporté que la compilation isolée sous Lean v4.34.1 et les vérifications séquentielles d'exportation ont réussi, tout en notant que la preuve Lean diffère de celle de l'article et s'appuie sur d'importants calculs finis du noyau ; l'évaluation indépendante par les pairs et l'examen pour le prix n'ont pas encore eu lieu. [4][6]

## Phrases citables

- La conjecture de Beal affirme que si des entiers positifs x, y, z vérifient x^i + y^j = z^k avec des entiers i, j, k >= 3, alors x, y et z partagent un diviseur premier commun. [1][5]
- Formulée par Andrew Beal en 1993 (et indépendamment par Tijdeman et Zagier en 1994), la conjecture généralise le dernier théorème de Fermat et est assortie d'un prix d'un million de dollars pour une démonstration évaluée par les pairs ou un contre-exemple. [1][5][6]
- Le 14 décembre 2026, OpenAI a publié une prépublication de 45 pages ('Beal's conjecture and primes of order three') et des fichiers de vérification Lean sur github.com/openai/math revendiquant une démonstration. [1][2][3]
- Le 15 décembre 2026, le mathématicien du MIT Andrew Sutherland a rapporté que les modules Lean v4.34.1 d'OpenAI ont passé la compilation isolée et les contrôles séquentiels d'exportation, tout en précisant que la preuve Lean diffère de l'article associé. [4]
- Au 16 décembre 2026, la preuve revendiquée par OpenAI n'avait pas encore fait l'objet d'une évaluation mathématique indépendante par les pairs ni d'une décision relative au prix Beal. [6]

## Chronologie

- 1993: Andrew Beal formule la conjecture (annoncée publiquement en 1997 avec un prix financier ; Tijdeman et Zagier formulent la même conjecture en 1994). [1][5]
- 2026-12-14: OpenAI publie la prépublication de 45 pages 'Beal's conjecture and primes of order three' et les fichiers de formalisation Lean sur github.com/openai/math. [1][2][3]
- 2026-12-15: Le mathématicien du MIT Andrew Sutherland publie des résultats de vérification confirmant la réussite de la compilation isolée Lean v4.34.1 et des contrôles d'exportation tout en signalant des différences avec l'article. [4]

## Sources

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). publié 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (consulté 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (consulté 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (consulté 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). publié 2026-12-15. https://math.mit.edu/~drew/beal/ (consulté 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. publié 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (consulté 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). publié 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (consulté 2026-12-16; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Conjecture de Beal." Version b57a1911, 2026-12-16. https://mimirwiki.com/fr/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/fr/wiki/beal-conjecture](https://mimirwiki.com/fr/wiki/beal-conjecture)
