---
title: "Lyria 4"
subtitle: "Modèle génératif musical de Google DeepMind pour planifier, créer et modifier des morceaux à partir de texte et d'audio"
canonical_url: https://mimirwiki.com/fr/wiki/lyria-4
language: fr
page_class: entity
revision_sha256: cf42d116f25c2672831c648a19ccebc7eed09ab13f8f349531eae761a8ce82b3
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/lyria-4.md
  txt: https://mimirwiki.com/fr/wiki/lyria-4.txt
  json: https://mimirwiki.com/fr/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/fr/wiki/lyria-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/lyria-4
  ko: https://mimirwiki.com/ko/wiki/lyria-4
  ja: https://mimirwiki.com/ja/wiki/lyria-4
  zh: https://mimirwiki.com/zh/wiki/lyria-4
  es: https://mimirwiki.com/es/wiki/lyria-4
  de: https://mimirwiki.com/de/wiki/lyria-4
  pt: https://mimirwiki.com/pt/wiki/lyria-4
  ru: https://mimirwiki.com/ru/wiki/lyria-4
  it: https://mimirwiki.com/it/wiki/lyria-4
  hi: https://mimirwiki.com/hi/wiki/lyria-4
  ar: https://mimirwiki.com/ar/wiki/lyria-4
---

> Canonical page: [https://mimirwiki.com/fr/wiki/lyria-4](https://mimirwiki.com/fr/wiki/lyria-4)

# Lyria 4

> Annoncé le 15 décembre 2026 comme successeur de Lyria 3.5, Lyria 4 prend en charge la génération et l'édition de pistes audio d'une durée de 45 secondes à environ 5 minutes (avec une durée de sortie par défaut allant jusqu'à 3 minutes) et intègre le filigrane SynthID de Google. Il a été déployé dans Google Flow Music, l'API Gemini, Google AI Studio, l'application Gemini pour les abonnés éligibles à Google AI Ultra et Gemini pour les entreprises en aperçu privé.

Lyria 4 est un modèle génératif musical développé par Google DeepMind qui crée et modifie des morceaux à partir d'instructions textuelles et d'entrées audio. Contrairement aux générateurs de clips en une seule passe, il établit un plan structuré du morceau avant la synthèse afin que les utilisateurs puissent modifier certaines sections ou des pistes d'instruments (stems) sans régénérer l'ensemble du titre.

**Aussi connu sous le nom de:** Google DeepMind Lyria 4, Google Lyria 4

## Faits clés

- **Développeur:** Google DeepMind (entraîné sur TPU avec JAX et ML Pathways) [2]
- **Date de sortie:** 15 décembre 2026 (au 2026-12-16) [1]
- **Durée des pistes:** 45 secondes à ~5 minutes (par défaut jusqu'à 3 minutes) (au 2026-12-16) [2]
- **Entrées prises en charge:** Texte et audio uniquement (pas d'entrée image ni vidéo) [2]
- **Filigrane:** SynthID intégré dans l'audio généré [2]

## Informations de base

- **Nom du modèle:** Lyria 4 [1]
- **Développeur:** Google DeepMind [1]
- **Date d'annonce:** 15 décembre 2026 [1]
- **Prédécesseur:** Lyria 3.5 (juillet 2026) [2]
- **Modalités d'entrée:** Texte et audio (mélodies fredonnées, voix, riffs) [2]
- **Durée de sortie:** 45 secondes à ~5 minutes (par défaut jusqu'à 3 minutes) [2]
- **Canaux de distribution:** Google Flow Music, API Gemini, AI Studio, application Gemini [2]

## Planification musicale, entrée audio et édition ciblée de Lyria 4

Google DeepMind a présenté Lyria 4 le 15 décembre 2026, le décrivant comme une évolution de la génération musicale en une seule passe vers la coproduction itérative en studio.[1][4] Avant de synthétiser l'audio, Lyria 4 élabore un plan structuré et horodaté du morceau couvrant l'intro, la montée, le couplet, le refrain, le pont et l'outro, ainsi que le tempo (BPM), l'instrumentation, le style et les paroles.[1][5]

La génération étant ancrée sur cette structure, les utilisateurs peuvent importer leurs propres mélodies fredonnées, prises vocales, boucles de batterie ou riffs d'instruments et bâtir des arrangements complets autour d'eux.[1][3][5][6] Lyria 4 prend également en charge le remplissage ciblé de sections (inpainting), la génération et le remplacement de stems (comme la batterie, la basse, les claviers ou le chant), ainsi que la traduction de paroles entre langues ou l'adaptation de genre sans régénérer tout le morceau.[1][3][6]

## Spécifications de la fiche modèle, pile d'entraînement et contrôles de sécurité

Selon la fiche modèle (Model Card) officielle de Lyria 4 publiée par Google DeepMind, le modèle a été entraîné sur des Tensor Processing Units (TPU) de Google à l'aide de JAX et de ML Pathways.[2] Dans des évaluations internes humaines et automatisées par rapport à Lyria 3.5, DeepMind a fait état de progrès sur la préférence globale, la fidélité audio et la cohérence, ainsi que d'une baisse des hallucinations vocales et des erreurs de prononciation.[2]

| Spécification | Détail de la fiche modèle officielle | Source |
| --- | --- | --- |
| Longueur de piste | 45 secondes à environ 5 minutes (sortie par défaut jusqu'à 3 minutes) | [2] |
| Modalités d'entrée | Texte et audio uniquement (image et vidéo non prises en charge actuellement) | [2] |
| Politique d'import vocal | L'import de voix humaines peut être restreint selon la région et les règles de sécurité, y compris les restrictions sur les voix de mineurs | [2] |
| Provenance | Filigrane SynthID pour l'identification de l'audio généré | [2] |

## Déploiement sur Google Flow Music, Gemini et les API développeurs

Lors du lancement le 15 décembre 2026, Google a entamé le déploiement de Lyria 4 sur cinq canaux : Google Flow Music (accompagné d'une refonte du produit), l'API Gemini, Google AI Studio, l'application Gemini pour les abonnés éligibles à Google AI Ultra et Gemini pour les entreprises en aperçu privé via l'API.[1][2][3][5] La couverture indépendante de 9to5Google et d'Android Authority a souligné le rythme rapide après Lyria 3 Pro en mars 2026 et Lyria 3.5 en juillet 2026, mettant en avant la création ancrée sur l'audio et l'édition de stems comme principaux changements.[5][6]

## Périmètre de Lyria 4 et éléments non vérifiés

Cet article s'appuie sur l'annonce de Google DeepMind du 15 décembre 2026, la fiche modèle officielle de Lyria 4, la présentation du produit, l'annonce de Google Labs concernant Flow Music et les articles indépendants de 9to5Google et d'Android Authority.[1][2][3][4][5][6]

Au 16 décembre 2026, la couverture régionale exacte par produit Google, les tests d'écoute à l'aveugle indépendants menés par des tiers et les taux de réussite réels de l'édition de sections ou de stems restent non confirmés.[1][2]

## Questions fréquentes

### Quelle est la durée des morceaux que Lyria 4 peut générer ?

Selon la fiche modèle de Google DeepMind, Lyria 4 prend en charge la génération et l'édition de pistes d'une durée comprise entre 45 secondes et environ 5 minutes, avec une durée de sortie par défaut allant jusqu'à 3 minutes. [2][5]

### Qu'est-ce qui distingue Lyria 4 des versions précédentes de Lyria ?

Lyria 4 planifie une structure horodatée du morceau avant de générer l'audio, accepte les enregistrements audio de l'utilisateur tels que des mélodies fredonnées ou des riffs, et permet l'édition ciblée (inpainting) ainsi que le remplacement de stems instrumentaux sans régénérer l'intégralité du morceau. [1][5][6]

### Où Lyria 4 est-il disponible ?

Lors de son lancement le 15 décembre 2026, Lyria 4 a été déployé dans Google Flow Music, l'API Gemini, Google AI Studio, l'application Gemini pour les abonnés éligibles à Google AI Ultra et Gemini pour les entreprises en aperçu privé. [1][2][3]

### Quelles restrictions d'entrée et de sécurité s'appliquent à Lyria 4 ?

Lyria 4 n'accepte que les entrées texte et audio (pas d'image ni de vidéo), intègre le filigrane SynthID et restreint l'importation de voix humaines selon la région et les politiques de sécurité, y compris les protections concernant les voix de mineurs. [2]

## Phrases citables

- Le 15 décembre 2026, Google DeepMind a annoncé Lyria 4, un modèle de génération et de coproduction musicale qui planifie un plan structuré du morceau avant de synthétiser l'audio. [1][5]
- La fiche modèle de Google DeepMind indique que Lyria 4 génère et édite des pistes audio d'une durée de 45 secondes à environ 5 minutes, avec une sortie par défaut jusqu'à 3 minutes. [2]
- Lyria 4 prend en charge les entrées audio de référence comme les mélodies fredonnées ou les enregistrements vocaux, l'inpainting ciblé de sections, le remplacement de stems et la traduction de paroles entre langues sans régénérer tout le morceau. [1][3][6]
- Lyria 4 a été entraîné sur des TPU de Google avec JAX et ML Pathways, intègre des filigranes SynthID et accepte uniquement les entrées texte et audio. [2]
- Au lancement, Lyria 4 a commencé à être déployé sur Google Flow Music, l'API Gemini, Google AI Studio, l'application Gemini pour les abonnés éligibles à Google AI Ultra et Gemini pour les entreprises en aperçu privé. [1][2][3]

## Chronologie

- 2026-07: Google lance Lyria 3.5 dans Google Flow Music en tant que prédécesseur de Lyria 4. [5][6]
- 2026-12-15: Google DeepMind et Google Labs publient Lyria 4 avec planification musicale, entrée audio et édition de stems sur Flow Music, l'API Gemini, AI Studio et l'application Gemini. [1][2][3][5][6]

## Sources

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). publié 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (consulté 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. publié 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (consulté 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). publié 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (consulté 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (consulté 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. publié 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (consulté 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. publié 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (consulté 2026-12-16; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Lyria 4." Version cf42d116, 2026-12-16. https://mimirwiki.com/fr/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/fr/wiki/lyria-4](https://mimirwiki.com/fr/wiki/lyria-4)
