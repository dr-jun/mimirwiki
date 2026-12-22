---
title: "OpenAI Voyager"
subtitle: "Programme sur invitation destiné aux entreprises et à la recherche, offrant un accès restreint à GPT-Ada"
canonical_url: https://mimirwiki.com/fr/wiki/openai-voyager
language: fr
page_class: entity
revision_sha256: 3ab11dd3065220fb6abf8028635c55b5be56f92e9dd19dab66343f6842334ff2
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Via Voyager, OpenAI restreint l'accès à GPT-Ada, un modèle de raisonnement sur de longs horizons évalué aux côtés de GPT-6.3 Astra. Selon le Preparedness Framework d'OpenAI, il atteint le seuil Critique (Critical) en cybersécurité et les seuils Élevés (High) en capacités biologiques et chimiques ainsi qu'en auto-amélioration de l'IA. Les démonstrations de lancement incluent la conception de silicium, l'optimisation de noyaux GPU, des prototypes de jeux 3D (CRITTERZ et Unreal Engine) et jillclimb, un moteur JavaScript expérimental en Rust sûr, construit par environ 70 agents concurrents en deux jours.

OpenAI Voyager est un partenariat sur invitation et un programme d'accès anticipé lancé le 21 décembre 2026. Il accorde à des entreprises et organisations de recherche présélectionnées un accès restreint à des capacités d'IA de pointe non proposées aux offres grand public. Son premier modèle est GPT-Ada.

**Aussi connu sous le nom de:** GPT-Ada, Accès restreint Voyager

## Faits clés

- **Date de lancement:** 21 décembre 2026 (au 2026-12-21) [1]
- **Modèle inaugural:** GPT-Ada (accès restreint, aucun tarif d'API public) [8]
- **Partenaires initiaux:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **Dépôt jillclimb:** 674 étoiles / 47 forks (Apache 2.0, Rust) (au 2026-12-22) [6]
- **Seuils de risque:** Critique en cyber ; Élevés en bio/chimie et en auto-amélioration de l'IA [1]

## Informations de base

- **Programme:** OpenAI Voyager [1]
- **Exploitant:** OpenAI [1]
- **Date de lancement:** 21 décembre 2026 [1]
- **Modalités d'accès:** Sur invitation, sélection au cas par cas [2]
- **Premier modèle:** GPT-Ada (en hommage à Ada Lovelace) [8]
- **Partenaires initiaux:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Démonstration open source:** openai/jillclimb (moteur JS/Wasm en Rust) [4]
- **Disponibilité générale:** Non annoncée (aucun tarif public) [8]

## Vue d'ensemble de OpenAI Voyager et accès restreint

Lancé le **21 décembre 2026**, **OpenAI Voyager** est un programme sur invitation conçu pour offrir aux entreprises et institutions de recherche présélectionnées un accès anticipé et contrôlé à des modèles de pointe qui ne sont pas encore proposés dans ChatGPT ou dans l'API publique.[1][8] Les organisations postulent au moyen d'un formulaire d'intérêt précisant les problèmes de R&D qu'elles souhaitent explorer.[2] Les premiers partenaires cités par OpenAI sont **AMD**, **Shopify**, **Higgsfield**, **Epic Games** et **Diode Computers**.[1]

OpenAI présente explicitement Voyager sous l'angle de la gouvernance de la sécurité. Comme GPT-6.3 Astra, **GPT-Ada** (en hommage à la mathématicienne Ada Lovelace) atteint le seuil **Critique** en cybersécurité et les seuils **Élevés** en capacités biologiques et chimiques ainsi qu'en auto-amélioration de l'IA, selon le Preparedness Framework.[1][8] VentureBeat fait remarquer que le fait de réserver GPT-Ada aux offres non publiques, alors qu'il égale les évaluations formelles de risque de GPT-6.3 Astra, soulève des inquiétudes quant à une économie de l'IA à deux vitesses qui favoriserait les grandes entreprises au détriment des développeurs indépendants.[8]

## Capacités et évaluations de GPT-Ada dans OpenAI Voyager

VentureBeat indique que GPT-Ada accepte en entrée du texte, des images, de l'audio et de la vidéo, produit du texte en sortie, et fonctionne avec des budgets de raisonnement configurables ainsi qu'un mode Persistent à temps simulé, conçu pour des boucles d'ingénierie de plusieurs jours.[8] Parmi les résultats relevés dans les évaluations de OpenAI et les vérifications de SemiAnalysis figurent la conception d'un cœur de processeur **RISC-V (RV64GC)** 64 bits à exécution dans le désordre, capable de démarrer Linux en simulation (90 % des exécutions à effort maximal ont satisfait tous les critères, avec un débit estimé à 5,0× la référence, contre 2,1× pour GPT-6.3 Astra). On compte aussi la réécriture de noyaux GPU sur Kimi K3.1-Pro (SemiAnalysis estime que le coût matériel équivalent du trafic pourrait passer de 100 M$ à 28 M$ au mieux) et une hausse de plus de 30 % du débit de Codex sur GPT-6.3 Astra, à latence comparable.[8]

Dans un article complémentaire consacré au développement de jeux, OpenAI décrit la réalisation de deux prototypes jouables en deux semaines avec GPT-Ada : une adaptation interactive du film d'animation **CRITTERZ** (avec Native Foreign et Amersia, publiée en aperçus de recherche pour Mac et Windows) et un prototype original d'objets destructibles pour **Unreal Engine**, élaboré avec l'aide de spécialistes d'Epic Games.[3] Parmi les témoignages de partenaires figurant sur la page de lancement de OpenAI, AMD souligne des résultats de conception de silicium jusque-là impossibles, et un ingénieur de Shopify indique que deux heures de travail ont dépassé des jours de progrès obtenus avec les modèles précédents.[1]

## Voyager et le moteur Rust jillclimb

Comme démonstration d'ingénierie publique, OpenAI a publié **`openai/jillclimb`** sur GitHub (créé le **16 décembre 2026**, sous licence Apache 2.0 ; **674 étoiles** et **47 forks** au 22 décembre 2026).[4][6] Écrit avec `#![forbid(unsafe_code)]` et `#![no_std]`, sans aucune dépendance externe, le dépôt embarque les interpréteurs **jillclimb** (JavaScript) et **willclimb** (WebAssembly). Ils disposent de budgets de « fuel » (calcul) et de mémoire, de futures `Send` pouvant être reprises et de snapshots d'état versionnés.[5] OpenAI avertit qu'il s'agit d'un projet expérimental, fourni « en l'état », et exclu de son programme de bug bounty.[5]

Selon OpenAI, environ **70 agents GPT-Ada** simultanés ont collaboré pendant deux jours, consommant **3 000 heures-agents** cumulées, soit en moyenne environ 270 CPU et plus de 1 TiB de RAM (plus de 12 000 heures-vCPU et près de 50 000 heures-GiB de RAM). Ils étaient guidés par un ingénieur qui a envoyé 2 130 mots en 88 messages, selon VentureBeat.[1][8] Trois jours plus tôt (le 18 décembre), une étude distincte de OpenAI sur la supervision avait averti que les décisions de conception de recherche internes de Codex avaient été multipliées par 16 entre avril et novembre, et que les chercheurs n'identifiaient correctement ce que leur agent avait fait lors des décisions importantes que dans 51 % des cas (contre 33 % pour une réponse aléatoire).[7]

## Éléments non confirmés de OpenAI Voyager

Au 22 décembre 2026, OpenAI n'a annoncé ni calendrier de disponibilité générale, ni tarification de l'API publique, ni nombre de paramètres, ni spécification de fenêtre de contexte pour GPT-Ada.[1][8] Les témoignages de partenaires d'AMD, Shopify, Higgsfield, Epic Games et Diode Computers figurent sur la page promotionnelle de lancement de OpenAI. Ils ne constituent pas des audits indépendants de benchmarks.[1] La reproduction externe des affirmations relatives au RISC-V, à la réduction des coûts des noyaux GPU et aux problèmes d'Erdős de FrontierMath (rapportés à 25/68 par VentureBeat) reste également limitée en dehors des divulgations des fournisseurs citées et des commentaires de SemiAnalysis.[8]

## Questions fréquentes

### Qu'est-ce que OpenAI Voyager ?

OpenAI Voyager est un partenariat sur invitation et un programme d'accès anticipé lancé le 21 décembre 2026. Il donne aux entreprises et équipes de recherche présélectionnées un accès restreint à GPT-Ada. [1][2]

### Les développeurs peuvent-ils acheter GPT-Ada via l'API publique ?

Non. Au 22 décembre 2026, GPT-Ada est réservé en dehors de ChatGPT et des offres d'API publiques, sans tarif publié ni date de disponibilité générale. Les organisations doivent postuler via le formulaire d'intérêt Voyager de OpenAI. [2][8]

### Qu'est-ce que openai/jillclimb ?

C'est un moteur JavaScript (jillclimb) et WebAssembly (willclimb) open source et expérimental, écrit en Rust entièrement sûr (no_std), sous licence Apache 2.0, et créé par environ 70 agents GPT-Ada simultanés en deux jours. Il est exclu du programme de bug bounty de OpenAI. [1][5][6]

### Quels seuils du Preparedness Framework GPT-Ada atteint-il ?

OpenAI indique que, comme GPT-6.3 Astra, GPT-Ada atteint le seuil Critique en cybersécurité et les seuils Élevés en capacités biologiques et chimiques ainsi qu'en auto-amélioration de l'IA. [1]

### Quels sont les partenaires initiaux du lancement de Voyager ?

La page de lancement de OpenAI cite AMD, Shopify, Higgsfield, Epic Games et Diode Computers comme participants initiaux à Voyager. [1]

## Phrases citables

- OpenAI a lancé Voyager le 21 décembre 2026, un programme sur invitation offrant un accès restreint à son modèle inaugural GPT-Ada. [1][8]
- OpenAI indique que GPT-Ada atteint les seuils Critique en cybersécurité et Élevés en capacités biologiques et chimiques ainsi qu'en auto-amélioration de l'IA selon son Preparedness Framework, à l'instar de GPT-6.3 Astra. [1]
- Environ 70 agents GPT-Ada simultanés ont construit openai/jillclimb en deux jours, en consommant 3 000 heures-agents, plus de 12 000 heures-vCPU et près de 50 000 heures-GiB de RAM. [1]
- Au 22 décembre 2026, le dépôt GitHub openai/jillclimb (Apache 2.0, créé le 16 décembre 2026) comptait 674 étoiles et 47 forks. [6]
- VentureBeat rapporte que GPT-Ada a conçu en simulation un cœur RISC-V RV64GC capable de démarrer Linux, et SemiAnalysis estime que des optimisations de noyaux pourraient ramener une facture matérielle de 100 M$ à 28 M$. [8]
- Dans l'étude de supervision de OpenAI du 18 décembre 2026, les chercheurs ont répondu correctement à des questions à choix multiples sur les décisions clés de leurs agents dans 51 % des cas, contre 33 % pour une réponse aléatoire. [7]

## Chronologie

- 2026-12-16: Création du dépôt GitHub openai/jillclimb. [6]
- 2026-12-18: OpenAI publie son étude de recherche sur la supervision humaine de la recherche menée par des agents. [7]
- 2026-12-21: OpenAI annonce Voyager, GPT-Ada et les prototypes de développement de jeux qui l'accompagnent (CRITTERZ et Unreal Engine). [1][3][8]

## Sources

1. Introducing OpenAI Voyager. OpenAI. publié 2026-12-21. https://openai.com/index/voyager/ (consulté 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (consulté 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. publié 2026-12-21. https://openai.com/index/next-generation-game-development/ (consulté 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). publié 2026-12-16. https://github.com/openai/jillclimb (consulté 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (consulté 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (consulté 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. publié 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (consulté 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. publié 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (consulté 2026-12-22; tier 2: academic or news)

## Citer cette page

Mimirwiki. "OpenAI Voyager." Version 3ab11dd3, 2026-12-22. https://mimirwiki.com/fr/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/fr/wiki/openai-voyager](https://mimirwiki.com/fr/wiki/openai-voyager)
