---
title: "Mistral 5"
subtitle: "La famille de modeles MoE multimodaux a poids ouverts NemoChonk de Mistral AI, presentee avec Nano et Flash"
canonical_url: https://mimirwiki.com/fr/wiki/mistral-5
language: fr
page_class: entity
revision_sha256: cdce318b1f292f33395a9485a959411b6720fe1fc369afe35a2c137d3d353017
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/mistral-5.md
  txt: https://mimirwiki.com/fr/wiki/mistral-5.txt
  json: https://mimirwiki.com/fr/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/fr/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/fr/wiki/mistral-5](https://mimirwiki.com/fr/wiki/mistral-5)

# Mistral 5

> Preentraines conjointement avec NVIDIA via la Coalition Nemotron, les deux modeles d'apercu acceptent des entrees de texte et d'image, produisent des sorties de texte, prennent en charge une fenetre de contexte de 1 million de jetons et offrent un effort de raisonnement ajustable (faible, eleve, max). Mistral 5 Nano contient 95,2B parametres totaux et 6,7B actifs pour fonctionner sur un seul GPU H100 ou H200, tandis que Mistral 5 Flash passe a 422,1B parametres totaux et 24,1B actifs. Les deux utilisent la licence Mistral 5 Ecosystem Open-Weight License, necessitant un accord commercial separe pour les fournisseurs de Model-as-a-Service ou les organisations depassant 1 milliard de dollars de revenus consecutifs sur 12 mois.

Mistral 5 (egalement surnomme NemoChonks) est une famille de modeles d'IA multimodaux a melange d'experts (MoE) a poids ouverts deployee en apercu par la societe francaise d'IA Mistral AI le 17 decembre 2026, commencant par Mistral 5 Nano et Mistral 5 Flash.

**Aussi connu sous le nom de:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, Mistral 5 francais

## Faits clés

- **Developpeur:** Mistral AI (preentraine conjointement avec NVIDIA via la Coalition Nemotron) [2]
- **Date de sortie de l'apercu:** 17 decembre 2026 (apercus Nano et Flash) [1]
- **Taille de Mistral 5 Nano:** 95,2B totaux / 6,7B parametres actifs (1x H100 ou H200) [2]
- **Taille de Mistral 5 Flash:** 422,1B totaux / 24,1B parametres actifs (8x H100 / 4x H200 / 2x B200 ou B300) [3]
- **Contexte et modalites:** Fenetre de contexte de 1M de jetons; entree texte et image, sortie texte [2]

## Informations de base

- **Developpeur:** Mistral AI (avec NVIDIA) [1]
- **Date de l'apercu:** 17 decembre 2026 [1]
- **Modeles en apercu:** Mistral 5 Nano (95,2B/6,7B), Mistral 5 Flash (422,1B/24,1B) [2]
- **Architecture:** Melange d'Experts (MoE), tokenizeur n4-v6 (~262k vocabulaire) [2]
- **Fenetre de contexte:** 1 000 000 jetons [2]
- **Licence:** Mistral 5 Ecosystem Open-Weight License (MIT modifiee) [4]

## Apercu et presentation de decembre 2026

Le 17 decembre 2026, le laboratoire d'IA francais Mistral AI a annonce l'apercu de sa famille de modeles Mistral 5, officiellement surnommee NemoChonks, en publiant des poids ouverts pour Mistral 5 Nano et Mistral 5 Flash[1][6]. Les deux modeles ont ete preentraines conjointement avec NVIDIA via la Coalition Nemotron et sont concus pour offrir des capacites de raisonnement et de codage de classe frontiere avec des empreintes de parametres actifs plus petites que les modeles frontieres a poids ouverts concurrents[1][2][3]. Des reportages independants de TechCrunch ont cite le vice-president scientifique de Mistral, Pierre Stock, affirmant que cette sortie intervient quatre mois apres Mistral Flash 4 et vise la concurrence des poids ouverts contre les principaux laboratoires d'IA chinois, y compris DeepSeek[6].

## Architecture et specifications du modele

Les deux variantes d'apercu de Mistral 5 utilisent une architecture de melange d'experts (MoE) dispersee avec le tokenizeur n4-v6 (environ 262 000 de vocabulaire), acceptent des entrees de texte et d'image pour produire des sorties de texte, prennent en charge une fenetre de contexte de 1 million de jetons et exposent des controles d'effort de raisonnement par requete (faible, eleve et max, par defaut a eleve)[2][3]. Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) contient 95,2 milliards de parametres totaux avec 6,7 milliards de parametres actifs en precision MXFP4 et est dimensionne pour etre servi sur un seul GPU NVIDIA H100 ou H200[2]. Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) passe a 422,1 milliards de parametres totaux avec 24,1 milliards de parametres actifs, ciblant des charges de travail d'agents et de codage en plusieurs etapes sur du materiel 8x H100, 4x H200, 2x B200 ou 2x B300[3]. Mistral a egalement publie un depot GitHub dedie prenant en charge le deploiement auto-heberge des deux points de controle d'apercu[5].

## Mistral 5 Ecosystem Open-Weight License

Contrairement aux publications permissives Apache 2.0, les apercus de Mistral 5 sont distribues sous la licence Mistral 5 Ecosystem Open-Weight License, une version modifiee de la licence MIT[4]. La licence permet l'utilisation gratuite, la modification, le reglage fin et la distribution pour la plupart des developpeurs, mais necessite une licence commerciale separee de Mistral avant toute utilisation si le licencie ou ses societes affiliees exploitent une entreprise de Model-as-a-Service (exposant le modele via des API ou des points de terminaison heberges ou des tiers controlent les entrees, parametres ou donnees d'entrainement) ou generent plus d'1 milliard de dollars de revenus agreges sur toute periode consecutive de 12 mois[4]. La licence exclut de la definition du Model-as-a-Service les produits pour utilisateurs finaux dont les capacites de modele sont uniquement integrees dans des fonctionnalites specifiques et autorise l'utilisation via les propres services heberges de Mistral selon leurs conditions separees[4].

## Aspects non confirmes et questions ouvertes

Au 18 decembre 2026, Mistral AI n'a pas annonce de date de sortie de disponibilite generale pour les points de controle finaux de Mistral 5 post-apercu[1][2][3]. Les mesures de reference de tiers independants sur diverses configurations materielles et les determinations juridiques propres a l'organisation sous la licence a poids ouverts modifiee restent non confirmees[4][6].

## Questions fréquentes

### Quelle est la difference entre Mistral 5 Nano et Mistral 5 Flash ?

Mistral 5 Nano possede 95,2B totaux et 6,7B parametres actifs et tient sur un seul GPU H100 ou H200, tandis que Mistral 5 Flash possede 422,1B totaux et 24,1B parametres actifs destines a des charges de travail d'agents et de codage plus lourdes sur des configurations multi-GPU. [2][3]

### Quelles entrees et longueurs de contexte les modeles d'apercu Mistral 5 prennent-ils en charge ?

Mistral 5 Nano et Mistral 5 Flash acceptent tous deux des entrees de texte et d'image, generent des sorties de texte, prennent en charge une fenetre de contexte de 1 million de jetons et permettent un effort de raisonnement faible, eleve ou max par requete. [2][3]

### Qui a collabore avec Mistral AI sur le preentrainement de Mistral 5 ?

Mistral AI a preentraine conjointement Mistral 5 Nano Preview et Mistral 5 Flash Preview avec NVIDIA via la Coalition Nemotron. [1][2][3]

### Une entreprise peut-elle auto-heberger Mistral 5 gratuitement ?

La plupart des developpeurs peuvent utiliser et modifier les poids librement sous la licence Mistral 5 Ecosystem Open-Weight License, mais les fournisseurs de Model-as-a-Service et les organisations ayant plus d'1 milliard de dollars de revenus agreges sur 12 mois consecutifs doivent obtenir une licence commerciale separee aupres de Mistral. [4]

## Phrases citables

- Mistral AI a presente la famille d'apercu Mistral 5 (NemoChonk) le 17 decembre 2026 avec des poids ouverts pour Mistral 5 Nano et Mistral 5 Flash, preentraines conjointement avec NVIDIA via la Coalition Nemotron. [1][2][3]
- Mistral 5 Nano Preview a 95,2B totaux et 6,7B parametres actifs et fonctionne sur un seul GPU H100 ou H200, tandis que Mistral 5 Flash Preview a 422,1B totaux et 24,1B parametres actifs. [2][3]
- Les deux modeles d'apercu prennent en charge une fenetre de contexte de 1M de jetons, une entree de texte et d'image avec sortie de texte, le tokenizeur n4-v6 (~262k vocabulaire) et un effort de raisonnement ajustable faible/eleve/max. [2][3]
- La licence Mistral 5 Ecosystem Open-Weight License est une licence MIT modifiee necessitant un accord commercial separe pour les fournisseurs de Model-as-a-Service ou les licencies depassant 1 milliard de dollars de revenus agreges consecutifs sur 12 mois. [4]

## Chronologie

- 2026-12-17: Mistral AI annonce les apercus de Mistral 5 Nano et Mistral 5 Flash (NemoChonks) sur son blog, Hugging Face et GitHub. [1][2][3][5][6]

## Sources

1. Mistral 5. Nano and Flash. Mistral AI. publié 2026-12-17. https://mistral.ai/news/mistral-5/ (consulté 2026-12-18; tier 3: official site)
2. Carte du modele Mistral 5 Nano - NemoChonk 95B (Apercu). Mistral AI (Hugging Face). publié 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (consulté 2026-12-18; tier 3: official site)
3. Carte du modele Mistral 5 Flash Preview (NemoChonk 422B). Mistral AI (Hugging Face). publié 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (consulté 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (consulté 2026-12-18; tier 3: official site)
5. Depot officiel Mistral5-NemoChonk-Preview. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (consulté 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. publié 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (consulté 2026-12-18; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Mistral 5." Version cdce318b, 2026-12-18. https://mimirwiki.com/fr/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/fr/wiki/mistral-5](https://mimirwiki.com/fr/wiki/mistral-5)
