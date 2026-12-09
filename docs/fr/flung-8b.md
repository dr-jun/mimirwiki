---
title: "FLUNG 8B"
subtitle: "Modèle de langage à flux de Black Forest Labs qui génère du texte en débruitant de façon itérative et en parallèle les jetons de blocs de 128"
canonical_url: https://mimirwiki.com/fr/wiki/flung-8b
language: fr
page_class: entity
revision_sha256: 01b33376e3fc613eae766876cc341ccbaaa29e7dd07c20b4714cb6c27e45c1e3
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/flung-8b.md
  txt: https://mimirwiki.com/fr/wiki/flung-8b.txt
  json: https://mimirwiki.com/fr/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/fr/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/fr/wiki/flung-8b](https://mimirwiki.com/fr/wiki/flung-8b)

# FLUNG 8B

> FLUNG 8B est un modèle de langage à flux à poids ouverts, entraîné à partir de zéro par Black Forest Labs sur environ 1 000 milliards de jetons de texte provenant de sources ouvertes et publié le 3 décembre 2026 sous licence CC-BY-NC-4.0. En débruitant en parallèle les jetons de blocs de 128, il produit 2 à 4 jetons par passe avant, contre un seul pour les modèles autorégressifs, et jusqu’à 6,5 avec l’arrêt anticipé selon les essais du développeur.

FLUNG 8B (abréviation de FLUx + laNGuage) est un modèle de langage à flux développé par la société allemande Black Forest Labs et publié le 3 décembre 2026. Il génère du texte en affinant de manière itérative et en parallèle les jetons de blocs de 128, par appariement variationnel de flux (variational flow matching).

**Aussi connu sous le nom de:** FLUNG, Black Forest Labs FLUNG 8B

## Faits clés

- **Développeur:** Black Forest Labs (Allemagne) [1]
- **Date de publication:** 3 décembre 2026 (arXiv:2612.06003) (au 2026-12-08) [4]
- **Méthode d’entraînement:** Appariement variationnel de flux (environ 1 000 milliards de jetons issus de sources ouvertes) [4]
- **Taille des blocs et débit:** Blocs de 128 jetons, jusqu’à 6,5 jetons par passe avant avec l’arrêt anticipé (au 2026-12-03) [1]
- **Licence:** CC-BY-NC-4.0 (usage non commercial) (au 2026-12-08) [6]

## Informations de base

- **Développeur:** Black Forest Labs [1]
- **Date de publication:** 3 décembre 2026 [1]
- **Type de modèle:** Modèle de langage à flux (appariement variationnel de flux) [4]
- **Données d’entraînement:** Environ 1 000 milliards de jetons (données provenant exclusivement de sources ouvertes) [4]
- **Taille des blocs:** 128 jetons [1]
- **Débit en décodage parallèle:** 2 à 4 jetons par passe avant (4,8 à 6,5 avec l’arrêt anticipé) [1]
- **Licence:** CC-BY-NC-4.0 [6]
- **Prépublication et poids:** arXiv:2612.06003 / Hugging Face [2]

## Différences entre FLUNG 8B et les modèles de langage autorégressifs

Les grands modèles de langage autorégressifs classiques génèrent le texte de manière séquentielle, à raison d’un jeton par passe avant du réseau neuronal.[1] Black Forest Labs a présenté FLUNG 8B (FLUx + laNGuage) le 3 décembre 2026, en même temps que la prépublication `arXiv:2612.06003`. Ce modèle de langage à flux a été entraîné à partir de zéro par appariement variationnel de flux sur environ 1 000 milliards de jetons de texte provenant de sources ouvertes.[1][4]

Pour générer du texte, FLUNG 8B débruite les jetons en parallèle par blocs de 128 au fil de plusieurs étapes, alors qu’un modèle autorégressif les prédit un par un.[1] Black Forest Labs rapporte que, dans une comparaison contrôlée entre modèles d’un milliard de paramètres utilisant les mêmes données, le même outil de segmentation en jetons et le même budget de calcul, le modèle à flux a mieux préservé la qualité en décodage parallèle que les modèles de référence à diffusion discrète.[1][4]

## Essais du développeur et nombre de jetons par passe avant

Dans l’évaluation de Black Forest Labs, le nombre de jetons par passe avant (tok/fwd) mesure le nombre moyen de jetons produits à chaque passe avant du réseau neuronal sur un bloc de 128 jetons. Pour les modèles autorégressifs, cette valeur est de 1 tok/fwd.[1] Avec 64 étapes de débruitage par bloc de 128 jetons, FLUNG 8B produit environ 2 tok/fwd, contre environ 4 tok/fwd avec 32 étapes. En activant l’arrêt anticipé dès que la sortie du bloc se stabilise, ce débit atteint 4,8 tok/fwd avec un maximum de 64 étapes et jusqu’à 6,5 tok/fwd avec un maximum de 32 étapes. La distillation a par ailleurs réduit le nombre de passes avant d’un facteur allant jusqu’à 13 par rapport au modèle enseignant complet.[1][4]

Selon Black Forest Labs, FLUNG 8B égale ou dépasse les modèles antérieurs à diffusion discrète en source ouverte dans les tests de mathématiques, de programmation et de suivi des consignes. Il égale ou dépasse iLLaDA 8B sur GSM8K et dans les tests de programmation, mais obtient un score inférieur sur MATH. Sur MT-Bench, il égale LLaDA et Dream et se classe derrière LLaDA 1.5 et iLLaDA 8B.[1]

## Poids publiés, configuration et conditions de licence

Les 3 et 4 décembre 2026, Black Forest Labs a publié sur Hugging Face (`black-forest-labs/flung-8b`) les poids de FLUNG 8B, le fichier de configuration du modèle (`config.json`) et sa documentation d’utilisation.[2][3][5] Les poids sont distribués sous la licence Creative Commons Attribution - Pas d’utilisation commerciale 4.0 International (`cc-by-nc-4.0`), qui autorise la recherche et les usages non commerciaux et exclut le déploiement commercial sans restriction.[2][6]

## Évaluations indépendantes à confirmer

Au 8 décembre 2026, les évaluations par des tiers indépendants restent à confirmer au-delà de la publication et du billet de blog de Black Forest Labs. Elles concernent la qualité des sorties de FLUNG 8B, la latence mesurée en temps réel et le coût de mise en service sur du matériel standard, ainsi que les compromis pratiques par rapport aux modèles autorégressifs optimisés.[1][4]

## Questions fréquentes

### En quoi FLUNG 8B diffère-t-il des modèles de langage autorégressifs ?

Les modèles autorégressifs produisent les jetons les uns après les autres, à raison d’un jeton par passe avant. FLUNG 8B est un modèle de langage à flux entraîné par appariement variationnel de flux. Il débruite en parallèle les jetons de blocs de 128 en plusieurs étapes. [1][4]

### Que mesure le nombre de jetons par passe avant (tok/fwd) pour FLUNG 8B ?

Il mesure le nombre moyen de jetons générés à chaque passe avant du réseau neuronal. Dans les essais du développeur, FLUNG 8B produit 2 tok/fwd avec 64 étapes par bloc de 128 jetons, 4 avec 32 étapes et jusqu’à 6,5 tok/fwd avec l’arrêt anticipé. [1]

### Les poids de FLUNG 8B peuvent-ils être utilisés à des fins commerciales ?

Non. Dans le dépôt public sur Hugging Face, les poids de FLUNG 8B sont distribués sous la licence CC-BY-NC-4.0, qui réserve leur utilisation aux usages non commerciaux. [2][6]

### FLUNG 8B a-t-il été initialisé à partir d’un modèle autorégressif ?

Non. Black Forest Labs indique que FLUNG 8B a été entraîné à partir de zéro par appariement variationnel de flux sur environ 1 000 milliards de jetons provenant exclusivement de données de sources ouvertes. [1][4]

## Phrases citables

- Black Forest Labs a publié FLUNG 8B et la prépublication technique arXiv:2612.06003 le 3 décembre 2026. [1][4]
- FLUNG 8B a été entraîné à partir de zéro par appariement variationnel de flux sur environ 1 000 milliards de jetons de données textuelles provenant de sources ouvertes. [4]
- FLUNG 8B débruite en parallèle les jetons de blocs de 128. Dans les essais du développeur, il atteint 2 tok/fwd avec 64 étapes, 4 tok/fwd avec 32 étapes et jusqu’à 6,5 tok/fwd avec l’arrêt anticipé. [1]
- Black Forest Labs rapporte que la distillation de FLUNG réduit le nombre de passes avant d’un facteur allant jusqu’à 13 par rapport au modèle complet. [1][4]
- Les poids de FLUNG 8B disponibles sur Hugging Face sont distribués sous la licence non commerciale CC-BY-NC-4.0. [2][6]

## Chronologie

- 2026-12-03: Black Forest Labs annonce FLUNG 8B et publie la prépublication technique arXiv:2612.06003. [1][4]
- 2026-12-04: Les poids du modèle, le fichier config.json et les fichiers de licence CC-BY-NC-4.0 sont publiés sur Hugging Face (black-forest-labs/flung-8b). [3][5][6]

## Sources

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. publié 2026-12-03. https://bfl.ai/research/flung (consulté 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). publié 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (consulté 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). publié 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (consulté 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). publié 2026-12-03. https://arxiv.org/abs/2612.06003 (consulté 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). publié 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (consulté 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). publié 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (consulté 2026-12-08; tier 3: official site)

## Citer cette page

Mimirwiki. "FLUNG 8B." Version 01b33376, 2026-12-08. https://mimirwiki.com/fr/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/fr/wiki/flung-8b](https://mimirwiki.com/fr/wiki/flung-8b)
