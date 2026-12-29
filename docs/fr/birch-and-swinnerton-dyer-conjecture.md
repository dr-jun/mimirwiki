---
title: "Conjecture de Birch et Swinnerton-Dyer"
subtitle: "Statut de la démonstration d'OpenAI de décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture
language: fr
page_class: concept
revision_sha256: 0b75c7ad7b483dd0878ab70c18529a0813aa89fc5369b73d532b4e6b89986494
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture.md
  txt: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture.txt
  json: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture.json
  jsonld: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture
  ko: https://mimirwiki.com/ko/wiki/birch-and-swinnerton-dyer-conjecture
  ja: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture
  zh: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture
  es: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture
  de: https://mimirwiki.com/de/wiki/birch-and-swinnerton-dyer-conjecture
  pt: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture
  ru: https://mimirwiki.com/ru/wiki/birch-and-swinnerton-dyer-conjecture
  it: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture
  hi: https://mimirwiki.com/hi/wiki/birch-and-swinnerton-dyer-conjecture
  ar: https://mimirwiki.com/ar/wiki/birch-and-swinnerton-dyer-conjecture
---

> Canonical page: [https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture)

# Conjecture de Birch et Swinnerton-Dyer

> La conjecture de Birch et Swinnerton-Dyer est un célèbre problème mathématique portant sur le nombre de solutions fractionnaires de certaines équations. En décembre 2026, OpenAI a affirmé l'avoir démontrée. Le 29 décembre 2026, le mathématicien du MIT Andrew Sutherland a indiqué que la démonstration lisible par ordinateur avait réussi l'intégralité de ses 88 vérifications. Les articles n'ont pas encore été publiés dans une revue scientifique, et les mathématiciens doivent toujours confirmer que les énoncés vérifiés correspondent bien aux articles. Le prix Clay d'un million de dollars n'a pas été décerné.

La conjecture de Birch et Swinnerton-Dyer est un énoncé mathématique portant sur les courbes elliptiques, des équations de la forme y² = x³ + ax + b. Elle stipule qu'une fonction associée à chaque courbe, appelée fonction L, révèle le nombre de solutions sous forme de fractions que possède l'équation. Elle fait partie des sept problèmes du prix du millénaire, dotés chacun d'un million de dollars, depuis l'an 2000. En décembre 2026, OpenAI a affirmé l'avoir démontrée.

**Aussi connu sous le nom de:** Conjecture BSD, 버치-스위너턴다이어 추측, BSD 추측

## Faits clés

- **Statut du prix:** Problème du prix du millénaire depuis 2000 ; prix d'un million de dollars non décerné (au 2026-12-29) [1]
- **Annonces d'OpenAI:** 4 articles sur le rang (19 déc.) et 8 articles sur la formule complète (datés du 25 déc., mis en ligne le 27 déc.) (au 2026-12-29) [10]
- **Vérification informatique:** 88 vérifications Lean sur 88 réussies sur les machines du MIT au 29 décembre 2026 (au 2026-12-29) [7]
- **Vérifications du premier lot:** 48 vérifications Lean sur 48 réussies au 24 décembre 2026 (au 2026-12-29) [8]
- **Statut de la révision humaine:** Non publié dans une revue ; vérification humaine et consensus en attente (au 2026-12-29) [4]
- **Règle du prix Clay:** Exige une publication, un délai de 2 ans et l'acceptation de la communauté mathématique mondiale (au 2026-12-29) [3]

## Informations de base

- **Nom:** Conjecture de Birch et Swinnerton-Dyer (BSD) [1]
- **Origine:** Années 1960 (Bryan Birch et Peter Swinnerton-Dyer) [11]
- **Organisme du prix:** Institut de mathématiques Clay (Clay Mathematics Institute, prix d'un million de dollars) [1]
- **Année de sélection du prix:** 2000 (l'un des sept problèmes du prix du millénaire) [4]
- **Auteur de l'énoncé officiel:** Andrew Wiles [2]
- **Publication d'OpenAI du 19 déc.:** 4 articles revendiquant la partie sur le rang pour les courbes elliptiques [5]
- **Publication d'OpenAI du 25 déc.:** 8 articles (mis en ligne le 27 déc.) revendiquant la formule complète [10]
- **Vérification informatique indépendante:** Andrew V. Sutherland (MIT) : 88/88 réussies (29 déc. 2026) [7]
- **Publication en revue:** Aucune pour l'instant (au 29 décembre 2026) [4]
- **Prix décerné:** Non (exige 2 ans après publication et un consensus) [3]

## Ce que dit la conjecture en termes simples

Une courbe elliptique est une équation d'apparence simple de la forme `y² = x³ + ax + b`.[1][2] Les mathématiciens cherchent à savoir combien de paires de fractions (nombres rationnels) résolvent cette équation.[1][2] Certaines courbes n'ont qu'une poignée de solutions fractionnaires, tandis que d'autres en possèdent une infinité.[11] Le « rang » de la courbe est le nombre de solutions indépendantes nécessaires pour construire toutes les autres : un rang 0 signifie un nombre fini de solutions, et un rang 1 ou supérieur signifie une infinité de solutions.[11]

Dans les années 1960, les mathématiciens Bryan Birch et Peter Swinnerton-Dyer ont utilisé des calculs informatiques pour repérer une régularité cachée.[9][11] En comptant les solutions pour chaque nombre premier, les mathématiciens forment une fonction propre à la courbe appelée fonction L.[1][2] La conjecture stipule que le nombre de fois où la fonction L s'annule en `s = 1` est égal au rang de la courbe. Une « formule complète » plus forte prédit également la première valeur non nulle de la fonction.[2][10] En 2000, l'Institut de mathématiques Clay (Clay Mathematics Institute) en a fait un problème du prix du millénaire doté d'un million de dollars, Andrew Wiles rédigeant l'énoncé officiel portant sur la question du rang.[1][2][9]

## Les deux publications d'OpenAI en décembre 2026

En décembre 2026, OpenAI a publié deux lots de prépublications et de code vérifiable par machine dans son dépôt public `openai/math`.[5][6][10]

| Caractéristique | Publication du 19 décembre | Publication datée du 25 décembre |
| --- | --- | --- |
| Manuscrits | 4 articles | 8 articles |
| Portée revendiquée | Partie sur le rang pour toutes les courbes elliptiques sur les fractions | Formule complète pour les variétés abéliennes sur les corps de nombres |
| Relation avec le prix | Couvre l'énoncé du prix du millénaire | Plus large que l'énoncé original du prix |
| Vérifications informatiques | 48 sur 48 réussies (24 décembre 2026) | 88 sur 88 réussies (29 décembre 2026) |

Les huit manuscrits datés du 25 décembre ont été mis en ligne sur le dépôt public d'OpenAI le dimanche 27 décembre 2026.[10] Les variétés abéliennes sont des analogues de dimension supérieure des courbes elliptiques, et les corps de nombres sont des systèmes numériques plus vastes construits à partir des fractions.[6] La documentation d'OpenAI du 25 décembre indique également que certaines questions générales connexes restent ouvertes.[6][10]

## Ce que les tests informatiques ont vérifié et ce qu'il reste à faire

OpenAI a rédigé ses démonstrations en Lean, un langage de programmation qui permet à un ordinateur de vérifier chaque étape logique.[7][11] Le mathématicien du MIT Andrew V. Sutherland a téléchargé les démonstrations exportées et a exécuté des vérifications indépendantes sur des ordinateurs isolés.[7] Les fichiers de la publication du 19 décembre ont réussi l'intégralité de ses 48 vérifications le 24 décembre.[8]

Au 29 décembre 2026 (06 h 46 UTC), l'ensemble des 88 vérifications portant sur 11 énoncés cibles ont réussi, mettant à jour de précédents rapports du 28 décembre qui en mentionnaient 70 sur 88.[7][10] Deux énoncés ont été validés tels quels sur le code publié, tandis que neuf l'ont été après l'application de deux petits correctifs fournis par OpenAI (31 lignes ajoutées, 12 supprimées) sans modifier les énoncés.[7] Sur la version non modifiée (commit), le propre vérificateur de Lean a manqué de mémoire avant d'achever ces neuf exportations.[7]

Sutherland a souligné une question cruciale à laquelle la vérification par machine ne répond pas : des humains doivent encore vérifier que les énoncés contrôlés par ordinateur correspondent bien aux affirmations mathématiques figurant dans les articles.[7] Dans une mise à jour du 23 décembre 2026, l'Institut de mathématiques Clay a qualifié la publication du 19 décembre d'historiquement importante. Il a ajouté que parvenir à une compréhension humaine rigoureuse sera ardu.[4]

## Statut du prix Clay d'un million de dollars

Au 29 décembre 2026, l'Institut de mathématiques Clay n'a pas décerné le prix d'un million de dollars.[3][4] Selon le règlement officiel de l'institut, celui-ci n'accepte pas de soumissions directes et n'entame un examen formel qu'une fois trois conditions réunies.[3]

- La démonstration doit être publiée dans un support répondant aux règles de l'institut.
- Au moins deux ans doivent s'écouler après la publication.
- La démonstration doit recueillir l'adhésion générale de la communauté mathématique mondiale.

The Verge a également rapporté que le président de l'Institut de mathématiques Clay, Martin Bridson, avait précédemment déclaré qu'il n'était pas certain qu'une solution produite à l'aide de l'IA soit éligible au prix.[9]

## Pourquoi ce problème est important

Les courbes elliptiques apparaissent dans de nombreux domaines des mathématiques, notamment dans la démonstration du dernier théorème de Fermat.[1] Elles sont également utilisées pour décomposer de grands nombres en facteurs premiers et en cryptographie, les mathématiques qui protègent les données.[1]

Dans sa mise à jour du 23 décembre 2026, l'Institut de mathématiques Clay a placé l'annonce BSD du 19 décembre aux côtés de deux événements antérieurs de 2026 impliquant des revendications mathématiques assistées par l'IA.[4] Il s'agissait d'une déclaration de septembre 2026 concernant des revendications sur le problème de Navier-Stokes et d'une annonce du 20 novembre 2026 portant sur une démonstration formellement vérifiée de l'hypothèse de Riemann.[4]

## Questions fréquentes

### La conjecture de Birch et Swinnerton-Dyer a-t-elle été démontrée ?

Pas officiellement, à la date du 29 décembre 2026. OpenAI a affirmé en décembre 2026 avoir démontré la conjecture, et sa démonstration lisible par ordinateur a réussi les 88 vérifications effectuées par un mathématicien du MIT. Les articles n'ont pas été publiés dans une revue scientifique et les mathématiciens ne sont pas encore parvenus à un consensus. [4][7][10]

### Que dit la conjecture de Birch et Swinnerton-Dyer en termes simples ?

Elle prédit qu'une fonction auxiliaire appelée fonction L permet de savoir si l'équation d'une courbe elliptique possède un nombre fini ou infini de solutions sous forme de fractions. Une version plus forte prédit également la première valeur non nulle de cette fonction. [1][2][11]

### Qui a vérifié la démonstration d'OpenAI de la conjecture de Birch et Swinnerton-Dyer ?

Le mathématicien du MIT Andrew V. Sutherland a vérifié de manière indépendante les fichiers de démonstration Lean d'OpenAI sur des machines isolées. Sa page du 24 décembre indiquait 48 vérifications réussies sur 48 pour la démonstration du rang, et sa mise à jour du 29 décembre enregistrait 88 réussites sur 88 pour la publication de la formule complète. [7][8]

### OpenAI recevra-t-il le prix d'un million de dollars pour la conjecture de Birch et Swinnerton-Dyer ?

Aucun prix n'a été décerné au 29 décembre 2026. Le règlement de l'institut Clay exige une publication, un délai d'attente de deux ans et une large acceptation par les mathématiciens ; de plus, le président de Clay, Martin Bridson, a indiqué que l'éligibilité de l'IA au prix restait incertaine. [3][9]

### Quelle est la différence entre les articles d'OpenAI du 19 décembre et du 25 décembre sur la conjecture de Birch et Swinnerton-Dyer ?

Le lot du 19 décembre contient quatre articles traitant de la partie sur le rang de la conjecture pour les courbes elliptiques sur les fractions. Le lot daté du 25 décembre (mis en ligne le 27 décembre) contient huit articles revendiquant la formule complète, plus générale, pour les variétés abéliennes sur les corps de nombres. [5][6][10]

### Que doit-il encore se passer avant qu'une démonstration de la conjecture de Birch et Swinnerton-Dyer soit acceptée ?

Les mathématiciens doivent vérifier que les énoncés Lean contrôlés par ordinateur correspondent fidèlement aux affirmations des articles et examiner les arguments rédigés pour les humains. Les travaux doivent également être publiés dans une revue qualifiée et résister à au moins deux ans d'examen minutieux. [3][4][7]

## Phrases citables

- L'Institut de mathématiques Clay a sélectionné la conjecture de Birch et Swinnerton-Dyer en 2000 parmi les sept problèmes du prix du millénaire dotés d'un million de dollars. [1][4]
- OpenAI a publié quatre articles le 19 décembre 2026 revendiquant la partie sur le rang de la conjecture, et a mis en ligne le 27 décembre huit articles datés du 25 décembre revendiquant la formule complète. [5][6][10]
- Le mathématicien du MIT Andrew V. Sutherland a signalé la réussite de 48 vérifications Lean sur 48 le 24 décembre 2026 pour la publication portant sur le rang. [8]
- Au 29 décembre 2026 (06 h 46 UTC), Sutherland a signalé la réussite de 88 vérifications Lean sur 88 pour la publication de la formule complète, dont neuf à l'aide de deux petits correctifs des auteurs. [7]
- Sutherland a noté que la vérification par machine ne confirme pas à elle seule que les énoncés formalisés correspondent aux affirmations contenues dans les articles. [7]
- Le 23 décembre 2026, l'Institut de mathématiques Clay a déclaré que le chemin entre l'annonce et une compréhension humaine rigoureuse serait ardu. [4]
- Selon le règlement de l'institut Clay, l'examen en vue du prix exige une publication qualifiée, un délai d'attente de deux ans et l'acceptation générale de la communauté mathématique mondiale. [3]

## Chronologie

- 2000: L'Institut de mathématiques Clay désigne la conjecture comme l'un des sept problèmes du prix du millénaire dotés d'un million de dollars. [1][4]
- 2026-12-19: OpenAI publie quatre prépublications et fichiers Lean revendiquant une démonstration de la partie sur le rang de la conjecture. [5][9]
- 2026-12-23: L'Institut de mathématiques Clay publie une mise à jour prenant acte de l'annonce et soulignant l'arduité de l'examen humain à venir. [4]
- 2026-12-24: Le mathématicien du MIT Andrew V. Sutherland annonce la réussite de 48 vérifications Lean sur 48 pour la publication du 19 décembre. [8]
- 2026-12-27: OpenAI met en ligne huit manuscrits datés du 25 décembre revendiquant la formule complète pour les variétés abéliennes sur les corps de nombres. [6][10]
- 2026-12-29: Sutherland met à jour sa page de vérification au MIT, affichant la réussite des 88 vérifications Lean sur 88 à 06 h 46 UTC. [7]

## Sources

1. Birch and Swinnerton-Dyer Conjecture. Clay Mathematics Institute. https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/ (consulté 2026-12-29; tier 2: academic or news)
2. The Birch and Swinnerton-Dyer Conjecture (Andrew Wiles). Clay Mathematics Institute. https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf (consulté 2026-12-29; tier 2: academic or news)
3. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (consulté 2026-12-29; tier 2: academic or news)
4. Millennium Prize Problems Update. Clay Mathematics Institute. publié 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (consulté 2026-12-29; tier 2: academic or news)
5. History (openai/math). OpenAI. https://github.com/openai/math/blob/main/history.md (consulté 2026-12-29; tier 3: official site)
6. The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields. OpenAI. publié 2026-12-25. https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md (consulté 2026-12-29; tier 3: official site)
7. Verification files for Lean proofs of the Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields and related results. Andrew V. Sutherland, MIT. publié 2026-12-29. https://math.mit.edu/~drew/full-bsd/ (consulté 2026-12-29; tier 2: academic or news)
8. Verification files for Lean proofs of the weak Birch and Swinnerton-Dyer conjecture and related results. Andrew V. Sutherland, MIT. publié 2026-12-24. https://math.mit.edu/~drew/openai-bsd/index.html (consulté 2026-12-29; tier 2: academic or news)
9. OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics. The Verge. publié 2026-12-20. https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem (consulté 2026-12-29; tier 2: academic or news)
10. OpenAI Claims the Full Birch and Swinnerton-Dyer Formula, and Mathematicians Must Now Test It. Latin Times. publié 2026-12-28. https://www.latintimes.com/openai-claims-full-birch-swinnerton-dyer-proof-603553 (consulté 2026-12-29; tier 2: academic or news)
11. OpenAI says its AI proved the Birch and Swinnerton-Dyer rank conjecture. TNW. publié 2026-12-20. https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof (consulté 2026-12-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Conjecture de Birch et Swinnerton-Dyer." Version 0b75c7ad, 2026-12-29. https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture
---

Canonical page: [https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture)
