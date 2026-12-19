---
title: "GLM-5.4"
subtitle: "Modèle multimodal de codage de Z.ai basé sur un Loop Transformer à l'échelle de 750 milliards de paramètres, désormais disponible sur Amazon Bedrock"
canonical_url: https://mimirwiki.com/fr/wiki/glm-5-4
language: fr
page_class: entity
revision_sha256: 16e4e2025ee94d9801ec19d41e2fac39579f74a4cea2660ff0b0be3bf0c308fb
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/glm-5-4.md
  txt: https://mimirwiki.com/fr/wiki/glm-5-4.txt
  json: https://mimirwiki.com/fr/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/fr/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/fr/wiki/glm-5-4](https://mimirwiki.com/fr/wiki/glm-5-4)

# GLM-5.4

> Après les déploiements de début décembre sur ZCode, AutoClaw et Vercel AI Gateway, AWS a rendu GLM 5.4 généralement disponible (GA) auprès des clients entreprise éligibles sur Amazon Bedrock le 4 décembre 2026, et a publié un guide d'implémentation détaillé le 18 décembre 2026. Sur Bedrock, GLM 5.4 fonctionne uniquement via des profils d'inférence inter-régions : Global (`global.zai.glm-5.4`, 1,40 $ / 4,40 $ par million de jetons en entrée/sortie) et géographique US (`us.zai.glm-5.4`, 1,54 $ / 4,84 $). La latence réelle par région et les comparaisons de coût d'auto-hébergement restent non confirmées.

GLM-5.4 est un modèle multimodal phare de codage et de raisonnement en plusieurs étapes, développé par Z.ai sur une architecture Loop Transformer qui exécute 28 couches du modèle de base GLM-5 en deux itérations, à l'échelle de 750 milliards de paramètres. Il prend en charge une fenêtre de contexte de 1 million de jetons et une sortie pouvant atteindre 128 000 jetons.

**Aussi connu sous le nom de:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## Faits clés

- **Développeur et architecture:** Z.ai ; Loop Transformer (28 couches GLM-5 x 2, échelle de 750 milliards de paramètres) [3]
- **Contexte et sortie:** Entrée de 1 million de jetons, sortie maximale de 128 000 jetons ; entrée texte, image et vidéo [3]
- **Date de disponibilité générale sur Bedrock:** 4 décembre 2026 (guide AWS publié le 18 décembre 2026) [1]
- **Profils d'inférence Bedrock:** Global (global.zai.glm-5.4) et US (us.zai.glm-5.4) uniquement [3]
- **Tarifs standard Bedrock:** Global 1,40 $ / 4,40 $ ; US 1,54 $ / 4,84 $ par million de jetons [3]

## Informations de base

- **Développeur:** Z.ai [1]
- **Architecture:** Loop Transformer (échelle de 750 milliards de paramètres) [1]
- **Contexte / sortie maximale:** 1 million de jetons / 128 000 jetons [3]
- **Modalités d'entrée:** Texte, image, vidéo (sortie : texte) [3]
- **Effort de raisonnement:** low, high, max (par défaut : max) [3]
- **Lancement sur Bedrock:** 4 décembre 2026 (clients éligibles) [3]
- **Point de terminaison Bedrock:** bedrock-runtime (inférence inter-régions uniquement) [3]
- **Mise à jour du guide Bedrock:** 18 décembre 2026 [2]

## Architecture Loop Transformer et modalités

GLM-5.4 est le premier modèle de Z.ai construit sur une architecture Loop Transformer. Il exécute 28 couches du modèle de base GLM-5 en deux itérations par passe avant, à l'échelle de 750 milliards de paramètres, sans ajouter de paramètres.[1][3] Z.ai indique une intelligence comparable à celle de modèles de 2 000 à 3 000 milliards de paramètres, avec une fenêtre de contexte de 1 million de jetons, une sortie pouvant atteindre 128 000 jetons et un effort de raisonnement configurable (`low`, `high` ou `max`, par défaut `max`).[1][3]

Sur Amazon Bedrock, GLM 5.4 accepte en entrée du texte, des images et des vidéos, et produit du texte en sortie. Il prend en charge les API Responses, Chat Completions, Converse et Invoke sur `bedrock-runtime`.[3] La documentation AWS précise que, tant qu'une licence dédiée à GLM 5.4 n'est pas publiée sur Hugging Face, c'est la licence de GLM 5.3 qui s'applique.[3]

## Disponibilité sur Amazon Bedrock : GA du 4 décembre et guide du 18 décembre

Deux dates de publication distinctes en décembre 2026 marquent le déploiement de GLM 5.4 sur Amazon Bedrock : AWS a annoncé la disponibilité générale pour les clients entreprise éligibles le **4 décembre 2026**, et a publié son guide pratique couvrant la console, l'API Python et OpenCode le **18 décembre 2026**.[1][2][3]

Point essentiel, Bedrock ne prend **pas** en charge l'inférence à la demande dans une même région pour GLM 5.4. Les appelants doivent utiliser l'un des deux profils d'inférence inter-régions (CRIS) :[2][3]

| Profil d'inférence | ID de modèle | Périmètre de routage | Entrée / Sortie (par million de jetons) | Lecture / écriture du cache (30 min) |
| --- | --- | --- | --- | --- |
| CRIS global | `global.zai.glm-5.4` | Régions AWS commerciales prises en charge dans le monde entier | 1,40 $ / 4,40 $ | 0,26 $ / 1,75 $ [2][3] |
| CRIS géographique US | `us.zai.glm-5.4` | Limité aux régions AWS américaines prises en charge | 1,54 $ / 4,84 $ | 0,286 $ / 1,925 $ [2][3] |

Les fonctionnalités Bedrock prises en charge sur `bedrock-runtime` incluent le streaming des réponses, la mise en cache des invites implicite et explicite (API Responses et Chat Completions), Guardrails, l'évaluation de modèles, la gestion des invites, Flows et Agents.[3] L'accès est réservé aux clients éligibles ; AWS demande aux équipes intéressées de contacter leur responsable de compte.[3]

## Disponibilité dans l'écosystème Z.ai, Vercel et les outils de codage

Avant le lancement sur Bedrock, GLM-5.4 a été déployé sur Vercel AI Gateway le 1er décembre 2026, puis lancé dans AutoClaw le 3 décembre 2026. Z.ai y a mis en avant l'entrée visuelle native, permettant de lire des captures d'écran ou des rapports et de charger la documentation complète d'un projet dans la fenêtre de contexte de 1 million de jetons.[6][8] Z.ai fournit également une documentation dédiée au codage agentique avec GLM-5.4 via ZCode.[7] AWS met en avant des scénarios de codage étendus, tels que la création de jeux et de vidéos, ainsi que la conception de modèles 3D et mécaniques.[1]

## Points non confirmés

Les annonces AWS et la fiche modèle examinées ne publient ni mesures de latence réelle par région, ni critères complets d'éligibilité des clients, ni comparaison de coût total avec un déploiement auto-hébergé.[2][3] Par ailleurs, la fiche modèle AWS indique qu'un fichier de licence Hugging Face autonome pour GLM 5.4 n'était pas encore publié en décembre 2026.[3]

## Questions fréquentes

### Quand GLM 5.4 a-t-il été lancé sur Amazon Bedrock, par rapport au guide du blog AWS ?

La disponibilité générale sur Amazon Bedrock a eu lieu le 4 décembre 2026 (enregistrée à la fois dans les nouveautés AWS et sur la fiche modèle Bedrock), tandis que le guide d'implémentation du blog AWS Machine Learning a été publié le 18 décembre 2026. [1][2][3]

### En quoi les profils d'inférence Global et US de Bedrock diffèrent-ils ?

Global (`global.zai.glm-5.4`) achemine les requêtes vers les régions AWS commerciales prises en charge dans le monde, à 1,40 $ / 4,40 $ par million de jetons en entrée/sortie. US (`us.zai.glm-5.4`) maintient l'inférence dans les régions AWS américaines prises en charge, à 1,54 $ / 4,84 $ par million de jetons. L'inférence à la demande dans une même région n'est pas prise en charge. [2][3]

### Quelle est l'échelle du modèle et la fenêtre de contexte de GLM 5.4 ?

AWS décrit GLM 5.4 comme un Loop Transformer exécutant 28 couches GLM-5 en deux itérations, à l'échelle de 750 milliards de paramètres, avec une fenêtre de contexte de 1 million de jetons et une sortie pouvant atteindre 128 000 jetons. [1][3]

### Quelle licence s'applique actuellement sur Amazon Bedrock ?

La fiche modèle Bedrock indique que, tant que la licence GLM 5.4 n'est pas publiée sur Hugging Face, c'est la licence GLM 5.3 qui s'applique. [3]

## Phrases citables

- GLM-5.4 est le premier modèle Loop Transformer de Z.ai, réutilisant 28 couches du modèle de base GLM-5 en deux itérations, à l'échelle de 750 milliards de paramètres, avec une fenêtre de contexte de 1 million de jetons et une sortie maximale de 128 000 jetons. [1][3]
- Amazon Bedrock a rendu GLM 5.4 généralement disponible auprès des clients éligibles le 4 décembre 2026, et AWS a publié un guide d'implémentation (console, Python et OpenCode) le 18 décembre 2026. [1][2][3]
- Bedrock prend en charge GLM 5.4 strictement via des profils d'inférence inter-régions : global.zai.glm-5.4 (régions commerciales dans le monde) et us.zai.glm-5.4 (régions américaines uniquement). [2][3]
- Le tarif standard Bedrock est de 1,40 $ en entrée / 4,40 $ en sortie par million de jetons pour le CRIS global, et de 1,54 $ / 4,84 $ pour le CRIS US. [3]
- La fiche modèle Bedrock indique que la licence GLM 5.3 s'applique tant qu'une licence GLM 5.4 n'est pas publiée sur Hugging Face. [3]
- Plus tôt en décembre 2026, GLM-5.4 a été lancé sur Vercel AI Gateway (1er décembre) et dans AutoClaw (3 décembre). [6][8]

## Chronologie

- 2026-12-01: Vercel a annoncé la disponibilité de GLM 5.4 sur Vercel AI Gateway. [8]
- 2026-12-03: L'équipe Z.ai AutoClaw a annoncé GLM-5.4 disponible dans AutoClaw, avec entrée visuelle native et contexte de 1 million de jetons. [6]
- 2026-12-04: GLM 5.4 est devenu généralement disponible sur Amazon Bedrock (clients entreprise éligibles). [1][3]
- 2026-12-06: 9to5Amazon a résumé les tarifs Bedrock ($1,40 / 4,40 $ en Global), la prise en charge régionale et les identifiants de modèle. [5]
- 2026-12-18: Le blog AWS Machine Learning a publié un guide d'implémentation distinguant les profils d'inférence inter-régions Global et US. [2]

## Sources

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). publié 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (consulté 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. publié 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (consulté 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. publié 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (consulté 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (consulté 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. publié 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (consulté 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publié 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (consulté 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (consulté 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. publié 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (consulté 2026-12-19; tier 3: official site)

## Citer cette page

Mimirwiki. "GLM-5.4." Version 16e4e202, 2026-12-19. https://mimirwiki.com/fr/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/fr/wiki/glm-5-4](https://mimirwiki.com/fr/wiki/glm-5-4)
