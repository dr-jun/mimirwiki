---
title: "OpenAI Voyager"
subtitle: "Programme sur invitation destiné aux entreprises et à la recherche offrant un accès restreint à GPT-Ada"
canonical_url: https://mimirwiki.com/fr/wiki/openai-voyager
language: fr
page_class: entity
revision_sha256: 69d3fda20a614ea0963fff908855450f20f83a176971cefac77473f57604905f
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/openai-voyager.md
  txt: https://mimirwiki.com/fr/wiki/openai-voyager.txt
  json: https://mimirwiki.com/fr/wiki/openai-voyager.json
  jsonld: https://mimirwiki.com/fr/wiki/openai-voyager.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-voyager
  ko: https://mimirwiki.com/ko/wiki/openai-voyager
  ja: https://mimirwiki.com/ja/wiki/openai-voyager
  zh: https://mimirwiki.com/zh/wiki/openai-voyager
  es: https://mimirwiki.com/es/wiki/openai-voyager
  de: https://mimirwiki.com/de/wiki/openai-voyager
  pt: https://mimirwiki.com/pt/wiki/openai-voyager
  ru: https://mimirwiki.com/ru/wiki/openai-voyager
  it: https://mimirwiki.com/it/wiki/openai-voyager
  hi: https://mimirwiki.com/hi/wiki/openai-voyager
  ar: https://mimirwiki.com/ar/wiki/openai-voyager
---

> Canonical page: [https://mimirwiki.com/fr/wiki/openai-voyager](https://mimirwiki.com/fr/wiki/openai-voyager)

# OpenAI Voyager

> Via Voyager, OpenAI restreint l'accès à GPT-Ada, un modèle de raisonnement à long horizon atteignant, comme GPT-6.3 Astra, le niveau Critique en cybersécurité et le niveau Élevé pour les risques biologiques, chimiques et d'auto-amélioration de l'IA selon le cadre Preparedness Framework d'OpenAI. Les démonstrations couvrent la conception de puces, l'optimisation de noyaux GPU, des prototypes de jeux jouables (21 décembre), le moteur expérimental en Rust jillclimb et des études d'animation 3D modifiables dans Animating worlds (23 décembre), sans tarification publique ni disponibilité générale annoncées.

OpenAI Voyager est un programme de partenariat et d'accès anticipé sur invitation lancé le 21 décembre 2026, accordant aux entreprises et aux organismes de recherche sélectionnés un accès restreint à des capacités d'IA de pointe non disponibles dans les offres grand public. Son modèle inaugural est GPT-Ada.

**Aussi connu sous le nom de:** GPT-Ada, Accès restreint Voyager

## Faits clés

- **Date de lancement:** 21 décembre 2026 (au 2026-12-21) [1]
- **Dernière démonstration:** Animating worlds (23 déc. 2026, assistée par l'humain) (au 2026-12-23) [9]
- **Modèle inaugural:** GPT-Ada (accès restreint, aucun tarif d'API publique) [8]
- **Premiers partenaires:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **Dépôt jillclimb:** 674 étoiles / 47 forks (Apache 2.0, Rust) (au 2026-12-22) [6]

## Informations de base

- **Programme:** OpenAI Voyager [1]
- **Opérateur:** OpenAI [1]
- **Date de lancement:** 21 décembre 2026 [1]
- **Modèle d'accès:** Sur invitation, sélection au cas par cas [2]
- **Premier modèle:** GPT-Ada (nommé d'après Ada Lovelace) [8]
- **Partenaires initiaux:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Aperçu d'animation:** Animating worlds (23 déc. 2026) [9]
- **Démo open source:** openai/jillclimb (moteur JS/Wasm en Rust) [4]
- **Disponibilité générale:** Non annoncée (aucune tarification publique) [8]

## Présentation d'OpenAI Voyager et accès restreint

Présenté le **21 décembre 2026**, **OpenAI Voyager** est un programme sur invitation conçu pour offrir à des entreprises et institutions de recherche vérifiées un accès anticipé et contrôlé à des modèles de pointe qui ne sont pas encore proposés dans ChatGPT ni via l'API publique.[1][8] Les organisations soumettent leur candidature via un formulaire d'intérêt destiné aux entreprises en précisant les problématiques de R&D qu'elles souhaitent explorer.[2] Parmi les partenaires de la première vague cités par OpenAI figurent **AMD**, **Shopify**, **Higgsfield**, **Epic Games** et **Diode Computers**.[1]

OpenAI articule explicitement Voyager autour de la gouvernance de la sécurité : à l'instar de GPT-6.3 Astra, **GPT-Ada** (nommé en hommage à la mathématicienne Ada Lovelace) atteint le seuil **Critique** (Critical) d'OpenAI en cybersécurité ainsi que les seuils **Élevés** (High) pour les capacités biologiques et chimiques et l'auto-amélioration de l'IA dans le cadre du Preparedness Framework.[1][8] VentureBeat a souligné que le maintien de GPT-Ada hors des offres publiques, bien qu'il présente les mêmes évaluations de risque formelles que GPT-6.3 Astra, suscite des inquiétudes quant à une économie de l'IA à deux vitesses favorisant les grandes entreprises au détriment des développeurs indépendants.[8]

## Capacités et performances de GPT-Ada dans OpenAI Voyager

Selon VentureBeat, GPT-Ada accepte des entrées texte, image, audio et vidéo, génère du texte et fonctionne selon des budgets de raisonnement configurables ainsi qu'un mode Persistant (Persistent) en temps simulé, conçu pour des boucles d'ingénierie s'étalant sur plusieurs jours.[8] Parmi les résultats marquants issus des évaluations d'OpenAI et des vérifications de SemiAnalysis figurent la conception d'un cœur de processeur **RISC-V (RV64GC)** 64 bits à exécution dans le désordre capable de démarrer Linux en simulation (90 % des exécutions à effort maximal ont rempli tous les critères avec un débit estimé de 5,0× la référence, contre 2,1× pour GPT-6.3 Astra), la réécriture de noyaux GPU sur Kimi K3.1-Pro (SemiAnalysis a estimé que les coûts matériels à trafic équivalent passaient de 100 millions de dollars à seulement 28 millions de dollars) et l'augmentation de plus de 30 % du débit de Codex sur GPT-6.3 Astra à latence comparable.[8]

Dans un billet complémentaire consacré au développement de jeux vidéo daté du 21 décembre 2026, OpenAI a décrit la création en deux semaines de deux prototypes jouables avec GPT-Ada : une adaptation interactive du film d'animation **CRITTERZ** (avec Native Foreign et Amersia, publiée sous forme d'aperçus de recherche sur Mac et Windows) et un prototype original d'objets destructibles sous **Unreal Engine** (**Bite Size Town** selon CellCog) éclairé par des spécialistes d'Epic Games.[3][11] Parmi les témoignages de partenaires mis en avant sur la page de lancement d'OpenAI, AMD a salué des résultats de conception de puces auparavant impossibles, tandis qu'un ingénieur principal (staff engineer) de Shopify a fait état d'avancées réalisées en deux heures surpassant plusieurs jours de travail avec les modèles précédents.[1]

## OpenAI Voyager et le moteur Rust jillclimb

À titre de démonstration publique d'ingénierie, OpenAI a publié **`openai/jillclimb`** sur GitHub (créé le **16 décembre 2026** ; licence Apache 2.0 ; **674 étoiles** et **47 forks** au 22 décembre 2026).[4][6] Conçu avec `#![forbid(unsafe_code)]` et `#![no_std]` sans aucune dépendance externe, le dépôt intègre les interpréteurs **jillclimb** (JavaScript) et **willclimb** (WebAssembly), dotés de budgets d'exécution (fuel) et de mémoire, de futures `Send` reprenables et d'instantanés d'état versionnés.[5] OpenAI précise qu'il s'agit d'un projet expérimental, fourni « en l'état » (as is) et exclu de son programme de prime aux bogues (bug bounty).[5]

D'après OpenAI, environ **70 agents GPT-Ada simultanés** ont collaboré pendant deux jours, consommant **3 000 heures-agents cumulées**, une moyenne d'environ 270 processeurs (CPU) et plus de 1 Tio de RAM (plus de 12 000 heures-vCPU et près de 50 000 heures-Gio de RAM), supervisés par un seul ingénieur ayant envoyé 2 130 mots répartis en 88 messages selon VentureBeat.[1][8] Trois jours plus tôt seulement (le 18 décembre), une étude distincte d'OpenAI sur la supervision avertissait que les décisions internes de conception de recherche prises par Codex avaient été multipliées par 16 entre avril et novembre, alors que les chercheurs n'identifiaient correctement les actions de leur agent lors de décisions importantes que dans 51 % des cas (contre un seuil aléatoire de 33 %).[7]

## Aperçu Animating worlds d'OpenAI Voyager (23 décembre 2026)

Le **23 décembre 2026**, OpenAI a publié **Animating worlds**, un aperçu de recherche distinct de sa démonstration de développement de jeux du 21 décembre, accompagné d'une vidéo de deux minutes diffusée sur X.[9][10] La page s'ouvre explicitement sur cet avertissement : « Ce que vous allez voir a été créé par des humains à l'aide de l'un de nos modèles Voyager » ("What you are about to see was created by humans using one of our Voyager models"), présentant les scènes comme des œuvres collaboratives entre l'humain et le modèle plutôt que comme des productions automatisées générées à partir d'une seule requête.[9][10] Au lieu de renvoyer uniquement une séquence vidéo figée, GPT-Ada écrit du code et pilote des outils 3D professionnels pour construire des personnages, des environnements, des éclairages et des trajectoires de caméra sous forme d'éléments modifiables indépendamment, que les artistes peuvent ajuster de manière conversationnelle ou manuelle.[9][11]

Les courtes études d'animation présentées sur la page comprennent : une simulation physique continue de tissu emportant une écharpe rouge depuis un étal de marché jusque sur les cornes d'une chèvre des montagnes (intitulée « Provenance » selon Inven Global ; CellCog rapporte 7 488 points simulés) ; une simulation de courants sous-marins sur **9 millions de cellules de grille** sous une cité de glace avec réflexion et réfraction sur une surface de verre (« Linea ») ; une goutte de pluie se détachant d'une feuille, simulée à une résolution de **0,14 millimètre** pour la gravité, la tension superficielle et la courbure due au vent ; un nid d'oiseau modélisé avec **quatre types de fibres simulées** à l'intérieur d'une machine rouillée ; et la chute d'une station spatiale (« Fall ») pour laquelle GPT-Ada a calculé plus de **12 millions de trajets lumineux simulés** afin de rendre l'éclairage des nuages par la foudre, ainsi que la vitesse et la rotation de la voile lors de son détachement.[9][10][11] Une autre séquence fait évoluer une scène de dinosaure à travers **11 étapes itératives**, d'une vallée au coucher du soleil puis sous l'orage jusqu'à l'ajout d'une crête à plumes, d'une corne recourbée, d'un gros plan sur l'œil et d'une armure métallique, tandis qu'une étude audio (**The Manta Express**, 30 secondes) synchronise des effets sonores avec le rythme à l'écran et la physique en vue d'un ajustement manuel.[9][10]

## Éléments non confirmés concernant OpenAI Voyager

Au 24 décembre 2026, OpenAI n'avait annoncé ni calendrier de disponibilité générale, ni tarification d'API publique, ni nombre de paramètres, ni taille de fenêtre de contexte pour GPT-Ada, et n'avait pas non plus arrêté de critères publics définitifs d'éligibilité pour rejoindre Voyager.[1][8][9] Tant les prototypes de jeux du 21 décembre (dont les aperçus téléchargeables sont indépendants de l'accès au modèle GPT-Ada) que les scènes d'**Animating worlds** du 23 décembre constituent des aperçus de recherche guidés par des humains et sélectionnés par OpenAI, et non des évaluations tierces indépendantes ; le nombre total d'heures passées par les artistes ainsi que les taux d'échec du modèle avant d'aboutir aux plans publiés n'ont pas été divulgués.[3][9][11] Les témoignages des partenaires et les affirmations antérieures relatives aux performances (notamment sur RISC-V, les estimations de coûts liés aux noyaux GPU et les résultats FrontierMath Erdős rapportés à 25/68 par VentureBeat) n'ont pas non plus fait l'objet d'une reproduction externe à grande échelle.[1][8]

## Questions fréquentes

### Qu'est-ce qu'OpenAI Voyager ?

OpenAI Voyager est un programme de partenariat et d'accès anticipé sur invitation lancé le 21 décembre 2026, qui offre aux entreprises et aux équipes de recherche sélectionnées un accès restreint à GPT-Ada. [1][2]

### Qu'a présenté OpenAI dans Animating worlds le 23 décembre 2026 ?

Animating worlds montre en aperçu comment des artistes collaborent avec GPT-Ada pour créer des scènes 3D, des simulations physiques et des effets sonores synchronisés, tout en conservant la possibilité de modifier indépendamment les personnages, l'éclairage, les caméras et l'audio à la main ou par des requêtes successives. [9][10]

### Les scènes d'Animating worlds ont-elles été créées automatiquement à partir d'une seule requête ?

Non. OpenAI indique explicitement que les scènes présentées ont été créées par des humains à l'aide de l'un de ses modèles Voyager, et que les artistes peuvent retoucher chaque élément par conversation ou par édition manuelle. [9]

### Les développeurs peuvent-ils acheter un accès à GPT-Ada via l'API publique ?

Non. Au 24 décembre 2026, GPT-Ada n'est disponible ni dans ChatGPT ni dans les offres d'API publiques, sans tarification publiée ni date de disponibilité générale ; les organisations doivent postuler via le formulaire d'intérêt Voyager d'OpenAI. [2][8][9]

### Qu'est-ce que openai/jillclimb ?

Il s'agit d'un moteur expérimental open source JavaScript (jillclimb) et WebAssembly (willclimb) écrit entièrement en Rust sûr (safe) et no_std sous licence Apache 2.0, créé en deux jours par environ 70 agents GPT-Ada simultanés. Il est exclu du programme de prime aux bogues d'OpenAI. [1][5][6]

### Quels seuils du Preparedness Framework GPT-Ada atteint-il ?

OpenAI indique qu'à l'instar de GPT-6.3 Astra, GPT-Ada atteint le seuil Critique (Critical) en cybersécurité ainsi que les seuils Élevés (High) pour les capacités biologiques et chimiques et pour l'auto-amélioration de l'IA. [1]

## Phrases citables

- OpenAI a lancé Voyager le 21 décembre 2026 sous la forme d'un programme sur invitation offrant un accès restreint à son modèle inaugural GPT-Ada. [1][8]
- OpenAI déclare que GPT-Ada atteint le seuil Critique en cybersécurité et le seuil Élevé pour les risques biologiques, chimiques et d'auto-amélioration de l'IA selon son Preparedness Framework, égalant GPT-6.3 Astra. [1]
- Le 23 décembre 2026, OpenAI a publié Animating worlds, montrant GPT-Ada construire des scènes 3D modifiables, des simulations physiques et des effets sonores synchronisés via du code et des outils 3D. [9][10]
- La page Animating worlds précise explicitement que ses scènes ont été créées par des humains à l'aide de l'un des modèles Voyager d'OpenAI, sans divulguer de tarification publique ni de disponibilité générale. [9][11]
- Environ 70 agents GPT-Ada simultanés ont construit openai/jillclimb en deux jours, utilisant 3 000 heures-agents, plus de 12 000 heures-vCPU et près de 50 000 heures-Gio de RAM. [1]
- Au 22 décembre 2026, le dépôt GitHub sous licence Apache 2.0 openai/jillclimb (créé le 16 décembre 2026) comptait 674 étoiles et 47 forks. [6]
- VentureBeat a rapporté que GPT-Ada avait conçu en simulation un cœur RISC-V RV64GC démarrant Linux, et SemiAnalysis a estimé que ses optimisations de noyaux pourraient réduire une facture matérielle de 100 millions à 28 millions de dollars. [8]
- Dans l'étude d'OpenAI du 18 décembre 2026 sur la supervision, les chercheurs ont répondu correctement aux questions à choix multiples portant sur les décisions clés de leurs agents dans 51 % des cas, contre une base aléatoire de 33 %. [7]

## Chronologie

- 2026-12-16: Création du dépôt GitHub openai/jillclimb. [6]
- 2026-12-18: OpenAI publie son étude sur la supervision humaine de la recherche assistée par des agents. [7]
- 2026-12-21: OpenAI annonce Voyager, GPT-Ada et des prototypes complémentaires de développement de jeux vidéo (CRITTERZ et Unreal Engine). [1][3][8]
- 2026-12-23: OpenAI publie Animating worlds, présentant en aperçu des études d'animation 3D modifiable et de son assistées par l'humain avec GPT-Ada. [9][10]

## Sources

1. Introducing OpenAI Voyager. OpenAI. publié 2026-12-21. https://openai.com/index/voyager/ (consulté 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (consulté 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. publié 2026-12-21. https://openai.com/index/next-generation-game-development/ (consulté 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). publié 2026-12-16. https://github.com/openai/jillclimb (consulté 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (consulté 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (consulté 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. publié 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (consulté 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. publié 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (consulté 2026-12-22; tier 2: academic or news)
9. Animating worlds. OpenAI. publié 2026-12-23. https://openai.com/index/animating-worlds/ (consulté 2026-12-24; tier 3: official site)
10. "Make the dinosaur mechanical": OpenAI shows how GPT-Ada animates editable worlds. Inven Global. publié 2026-12-23. https://www.invenglobal.com/articles/30422/make-the-dinosaur-mechanical-openai-shows-how-gpt-ada-animates-editable-worlds (consulté 2026-12-24; tier 2: academic or news)
11. GPT-Ada Makes Films You Can Still Edit. CellCog. publié 2026-12-23. https://cellcog.ai/blog/gpt-ada-animation-film/ (consulté 2026-12-24; tier 2: academic or news)

## Citer cette page

Mimirwiki. "OpenAI Voyager." Version 69d3fda2, 2026-12-24. https://mimirwiki.com/fr/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/fr/wiki/openai-voyager](https://mimirwiki.com/fr/wiki/openai-voyager)
