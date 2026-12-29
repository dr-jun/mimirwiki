---
title: "Ver Morris"
subtitle: "Le ver Internet de 1988 et son code source original, publié en 2026"
canonical_url: https://mimirwiki.com/fr/wiki/morris-worm
language: fr
page_class: concept
revision_sha256: ff63e39b335efdbac8be87cf7b515a42cbd23a8ec1ac321ff080506bce8cf214
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/morris-worm.md
  txt: https://mimirwiki.com/fr/wiki/morris-worm.txt
  json: https://mimirwiki.com/fr/wiki/morris-worm.json
  jsonld: https://mimirwiki.com/fr/wiki/morris-worm.jsonld
translations:
  en: https://mimirwiki.com/wiki/morris-worm
  ko: https://mimirwiki.com/ko/wiki/morris-worm
  ja: https://mimirwiki.com/ja/wiki/morris-worm
  zh: https://mimirwiki.com/zh/wiki/morris-worm
  es: https://mimirwiki.com/es/wiki/morris-worm
  de: https://mimirwiki.com/de/wiki/morris-worm
  pt: https://mimirwiki.com/pt/wiki/morris-worm
  ru: https://mimirwiki.com/ru/wiki/morris-worm
  it: https://mimirwiki.com/it/wiki/morris-worm
  hi: https://mimirwiki.com/hi/wiki/morris-worm
  ar: https://mimirwiki.com/ar/wiki/morris-worm
---

> Canonical page: [https://mimirwiki.com/fr/wiki/morris-worm](https://mimirwiki.com/fr/wiki/morris-worm)

# Ver Morris

> Le ver Morris était un programme qui s'est copié à travers les débuts d'Internet le 2 novembre 1988. Il a été écrit par Robert Tappan Morris, étudiant de troisième cycle à l'université Cornell. Le FBI estime qu'il a touché environ 6 000 des 60 000 ordinateurs alors en ligne en moins de 24 heures. Il n'a supprimé aucun fichier, mais a ralenti les ordinateurs jusqu'à ce que beaucoup cessent de fonctionner. Morris a été condamné à trois ans de mise à l'épreuve, 400 heures de travaux d'intérêt général et 10 050 dollars d'amende, sans aller en prison. Le code source original a été publié le 28 décembre 2026 et est consultable sur l'Internet Archive.

Le ver Morris était un programme qui se copiait d'un ordinateur à l'autre et qui a perturbé les débuts d'Internet en novembre 1988. Il a été écrit par Robert Tappan Morris, un étudiant de troisième cycle à l'université Cornell (Cornell University). Le FBI estime qu'il a touché environ 6 000 des quelque 60 000 ordinateurs alors connectés en moins de 24 heures. Son code source original est resté inédit pendant 38 ans, jusqu'à sa publication le 28 décembre 2026.

**Aussi connu sous le nom de:** Ver Internet de 1988, Ver Internet de Morris

## Faits clés

- **Diffusion:** 2 novembre 1988, dans la soirée [2]
- **Ordinateurs touchés:** Environ 6 000 sur quelque 60 000 en ligne (estimation du FBI) [2]
- **Coût de nettoyage:** De 200 $ à plus de 53 000 $ par site [4]
- **Condamnation:** Trois ans de mise à l'épreuve, 400 heures de travaux d'intérêt général, 10 050 $ d'amende [4]
- **Conséquence:** La première équipe d'intervention d'urgence informatique aux États-Unis [2]
- **Publication du code source:** 28 décembre 2026, sur l'Internet Archive [1]

## Informations de base

- **Nom:** Ver Morris [2]
- **Type:** Ver informatique autoreproducteur [10]
- **Auteur:** Robert Tappan Morris [2]
- **Diffusion:** 2 novembre 1988, dans la soirée [2]
- **Diffusé depuis:** Un ordinateur du Massachusetts Institute of Technology [4]
- **Systèmes ciblés:** Ordinateurs VAX et Sun-3 exécutant des versions de Berkeley Unix [7]
- **Ordinateurs touchés:** Environ 6 000 (estimation du FBI) [2]
- **Coût de nettoyage:** De 200 $ à plus de 53 000 $ par site [4]
- **Loi:** Computer Fraud and Abuse Act de 1986 [2]
- **Condamnation:** Trois ans de mise à l'épreuve, 400 heures de travaux d'intérêt général, 10 050 $ d'amende [4]
- **Publication du code source:** 28 décembre 2026, 17 fichiers de 1988 sur l'Internet Archive [6]

## Ce qu'a fait le ver Morris en novembre 1988

Le ver Morris a commencé à se propager depuis un ordinateur du Massachusetts Institute of Technology (MIT) dans la soirée du 2 novembre 1988.[2][4] Le FBI estime qu'il a touché environ 6 000 des quelque 60 000 ordinateurs connectés à Internet en moins de 24 heures.[2] Un ver est un programme qui se propage de lui-même, sans s'attacher à un autre programme.[2][10]

Le ver a atteint Harvard, Princeton, Stanford, Johns Hopkins, la NASA et le Lawrence Livermore National Laboratory.[2] Il n'a ni endommagé ni supprimé de fichiers. Il a ralenti les ordinateurs jusqu'à ce que beaucoup cessent de fonctionner, et le courrier électronique a subi des retards pendant plusieurs jours.[2][4]

La plupart des ordinateurs ont été débarrassés du ver en 48 à 72 heures.[7] Un tribunal a par la suite évalué le coût entre 200 $ et plus de 53 000 $ pour chaque site.[4] Selon le FBI, les estimations du préjudice total commençaient à 100 000 $ et atteignaient plusieurs millions.[2]

## Comment le ver Morris s'est propagé

Le ver Morris s'attaquait à deux types d'ordinateurs, le VAX et le Sun-3, lorsqu'ils exécutaient des versions du système d'exploitation Berkeley Unix.[6][7] Une cour d'appel américaine a décrit quatre moyens par lesquels il pouvait s'introduire dans un ordinateur.[4]

| Méthode | Explication simple |
| --- | --- |
| Programme de messagerie (`sendmail`) | Il exploitait une erreur dans le programme qui envoie et reçoit les courriels |
| Programme de recherche d'utilisateurs (`finger`) | Il exploitait une erreur dans le programme qui affiche des informations sur les utilisateurs |
| Ordinateurs de confiance | Il utilisait une fonctionnalité permettant à certains utilisateurs de passer sur un autre ordinateur sans mot de passe |
| Devinette de mots de passe | Il essayait des mots de passe probables, les uns après les autres |

Selon le FBI, le ver s'est largement propagé parce qu'il disposait de plusieurs méthodes d'attaque.[2]

## Pourquoi le ver Morris a paralysé les ordinateurs

L'explication habituelle des dégâts causés par le ver Morris tient à une règle qui le poussait à se copier trop souvent. Le ver demandait à chaque ordinateur s'il en possédait déjà une copie. Même lorsque la réponse était positive, il se copiait à nouveau une fois sur sept.[4] Morris avait sous-estimé la fréquence à laquelle un ordinateur serait interrogé, a écrit la cour d'appel, et de nombreuses copies se sont accumulées sur les mêmes machines.[4]

Le chercheur Sebastian Garcia a avancé une explication différente en décembre 2026, fondée sur sa propre simulation de 60 000 ordinateurs.[1] Le réseau simulé tombait quand même en panne lorsque chaque ver vérifiait la présence d'une copie antérieure. Un ver ayant reçu l'ordre de s'arrêter mettait environ 23 minutes à le faire, explique-t-il, et de nouvelles copies continuaient d'arriver entre-temps.[1]

Une analyse réalisée en 1989 par Donn Seeley avait déjà désigné ces deux problèmes. Elle soulignait qu'un ver pouvait encore accomplir beaucoup de travail après avoir décidé de quitter.[9]

## Procès de Robert Tappan Morris et autres conséquences

Selon le FBI, Robert Tappan Morris est devenu la première personne condamnée en vertu du Computer Fraud and Abuse Act de 1986.[2] Il a été condamné à trois ans de mise à l'épreuve, 400 heures de travaux d'intérêt général, une amende de 10 050 $ ainsi qu'aux frais de son suivi judiciaire.[4] Il n'est pas allé en prison.[2]

| Date | Événement |
| --- | --- |
| 1989 | Les procureurs inculpent Morris |
| Janvier 1990 | Un jury le déclare coupable |
| 16 mai 1990 | Le tribunal de district prononce son jugement |
| 7 mars 1991 | Une cour d'appel confirme la condamnation |

Ces dates proviennent du FBI, de la cour d'appel et de l'Internet Archive.[2][4][6]

Quelques jours après l'attaque, la première équipe d'intervention d'urgence informatique (computer emergency response team) des États-Unis a été créée à Pittsburgh sous la direction du département de la Défense (Department of Defense).[2] Ses alertes de 1988 sont toujours en ligne sur le site de l'université Carnegie Mellon (Carnegie Mellon University).[8] En 1989, le Government Accountability Office des États-Unis a recommandé la création d'un groupe fédéral chargé de coordonner la sécurité d'Internet.[3]

## Le code source original du ver Morris, publié en 2026

Le code source original du ver Morris n'a pas été rendu public pendant 38 ans. Les chercheurs ne connaissaient que des versions reconstituées à partir du programme compilé.[1] Sebastian Garcia, fondateur du Stratosphere Laboratory à l'université technique de Prague (Czech Technical University in Prague), s'est mis en quête de le retrouver.[1][5]

Une institution qui conserve des pièces du procès lui a envoyé une copie d'anciennes bandes magnétiques. Il n'en a pas dévoilé le nom.[1] Cette copie contenait environ 300 fichiers et six versions du ver, datées du 15 octobre au 2 novembre 1988.[1] Garcia a présenté cette découverte lors de la conférence de hackers 40C3 à Hambourg le 28 décembre 2026, et le code a été publié sur l'Internet Archive.[1][5][6]

L'entrée sur l'Internet Archive contient 17 fichiers datant de 1988 :[6]

- 13 fichiers sources en langage C, parmi lesquels `dumb.c`, `hit.c` et `crack.c`
- 1 fichier de construction, `Makefile`
- 3 fichiers compilés : `don.oo`, `mkwds` et `zs`

Garcia a également cherché les indices d'un second auteur. Une partie du code est écrite dans un style différent, mais il juge le résultat non concluant.[1]

## Questions fréquentes

### Qu'était le ver Morris ?

Le ver Morris était un programme qui se copiait d'un ordinateur à l'autre et qui a perturbé les débuts d'Internet en novembre 1988. Contrairement à un virus, un ver se propage de lui-même et ne s'attache pas à un autre programme. [2][10]

### Qui a créé le ver Morris et que lui est-il arrivé ?

Robert Tappan Morris, un étudiant de troisième cycle de 23 ans à l'université Cornell (Cornell University), a écrit le ver. Il a été reconnu coupable en vertu du Computer Fraud and Abuse Act et condamné à trois ans de mise à l'épreuve, 400 heures de travaux d'intérêt général et une amende de 10 050 $. Il n'est pas allé en prison. [2][4]

### Combien d'ordinateurs le ver Morris a-t-il infectés ?

Environ 6 000 ordinateurs ont été touchés en moins de 24 heures, selon une estimation du FBI. Cela représentait environ un dixième des quelque 60 000 ordinateurs connectés à Internet en novembre 1988. [2]

### Le ver Morris a-t-il supprimé des fichiers ?

Non. Selon le FBI, le ver Morris n'a ni endommagé ni supprimé de fichiers. Il a ralenti les ordinateurs jusqu'à ce que beaucoup cessent de fonctionner et a retardé le courrier électronique pendant plusieurs jours. [2][4]

### Pourquoi le ver Morris a-t-il ralenti les ordinateurs ?

De nombreuses copies du ver s'exécutaient simultanément sur le même ordinateur. L'explication habituelle est qu'il se copiait à nouveau une fois sur sept, même lorsqu'une copie était déjà en cours d'exécution. Une simulation publiée en décembre 2026 met en évidence une autre cause : les vers ayant reçu l'ordre de s'arrêter mettaient environ 23 minutes à le faire. [1][4]

### Où peut-on consulter le code source original du ver Morris ?

L'Internet Archive l'héberge depuis le 28 décembre 2026, dans une entrée intitulée Morris Worm Source Code. Cette entrée contient 17 fichiers de 1988 : 13 fichiers sources, un fichier de construction et trois fichiers compilés. [1][6]

## Phrases citables

- Le ver Morris a commencé à se propager depuis un ordinateur du MIT dans la soirée du 2 novembre 1988. [2][4]
- Le FBI estime que le ver Morris a touché environ 6 000 des quelque 60 000 ordinateurs connectés à Internet en moins de 24 heures. [2]
- Le ver Morris n'a ni endommagé ni supprimé de fichiers. [2]
- Robert Tappan Morris a été condamné à trois ans de mise à l'épreuve, 400 heures de travaux d'intérêt général et une amende de 10 050 $. [4]
- La première équipe d'intervention d'urgence informatique des États-Unis a été créée quelques jours après le ver Morris. [2]
- Le code source original du ver Morris a été publié sur l'Internet Archive le 28 décembre 2026. [1][6]
- Dans une simulation réalisée en 2026 par Sebastian Garcia, le réseau est tombé en panne même lorsque chaque copie du ver Morris vérifiait la présence d'une infection antérieure. [1]

## Chronologie

- 1988-10-15: Date de la plus ancienne version du ver qui a été retrouvée. [1]
- 1988-11-02: Le ver est lancé depuis un ordinateur du MIT. [2][4]
- 1989: Les procureurs inculpent Robert Tappan Morris. [2]
- 1990-01: Un jury déclare Morris coupable. [6]
- 1991-03-07: Une cour d'appel confirme la condamnation. [4]
- 2026-12-28: Le code source original est présenté au congrès 40C3 et publié sur l'Internet Archive. [1][5][6]

## Sources

1. The recovery of the Morris Worm's original source code, after 38 years - Stratosphere Laboratory. Stratosphere Laboratory, Czech Technical University in Prague. publié 2026-12-28. https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm (consulté 2026-12-29; tier 2: academic or news)
2. Morris Worm - FBI. Federal Bureau of Investigation. https://www.fbi.gov/history/cases-and-criminals/morris-worm (consulté 2026-12-29; tier 1: government or public registry)
3. Computer Security: Virus Highlights Need for Improved Internet Management. U.S. Government Accountability Office. publié 1989-06-12. https://www.gao.gov/products/imtec-89-57 (consulté 2026-12-29; tier 1: government or public registry)
4. 928 F.2d 504 (United States v. Morris). Public.Resource.Org. publié 1991-03-07. https://law.resource.org/pub/us/case/reporter/F2/928/928.F2d.504.90-1336.774.html (consulté 2026-12-29; tier 2: academic or news)
5. Hunting for the Worm: The Recovery of the Morris Worm's Original Source Code After 38 Years - 40C3. Chaos Computer Club. publié 2026-12-28. https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/ (consulté 2026-12-29; tier 2: academic or news)
6. Morris Worm Source Code : Robert Tappan Morris : Free Download, Borrow, and Streaming : Internet Archive. Internet Archive. https://archive.org/details/morris_worm_source_code_release (consulté 2026-12-29; tier 2: academic or news)
7. RFC 1135: Helminthiasis of the Internet. RFC Editor. publié 1989-12. https://www.rfc-editor.org/info/rfc1135/ (consulté 2026-12-29; tier 1: government or public registry)
8. 1988 CERT Advisories. CMU Software Engineering Institute. publié 1988-12-31. https://www.sei.cmu.edu/library/1988-cert-advisories/ (consulté 2026-12-29; tier 2: academic or news)
9. A Tour of the Worm. Donn Seeley (University of North Carolina copy). publié 1989. http://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html (consulté 2026-12-29; tier 2: academic or news)
10. worm - Glossary | CSRC. NIST. https://csrc.nist.gov/glossary/term/worm (consulté 2026-12-29; tier 1: government or public registry)

## Citer cette page

Mimirwiki. "Ver Morris." Version ff63e39b, 2026-12-29. https://mimirwiki.com/fr/wiki/morris-worm
---

Canonical page: [https://mimirwiki.com/fr/wiki/morris-worm](https://mimirwiki.com/fr/wiki/morris-worm)
