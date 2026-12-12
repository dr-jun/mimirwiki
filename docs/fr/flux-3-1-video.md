---
title: "FLUX 3.1 Video"
subtitle: "Modèle d’IA multimodal de Black Forest Labs pour la génération et le montage de vidéos à partir de références"
canonical_url: https://mimirwiki.com/fr/wiki/flux-3-1-video
language: fr
page_class: entity
revision_sha256: 0a1e090f2016c1eb8449fd4705338b4b1e9e2a985865255b5e24005590440f20
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/fr/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/fr/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/fr/wiki/flux-3-1-video.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-video
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-video
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-video
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-video
  es: https://mimirwiki.com/es/wiki/flux-3-1-video
  de: https://mimirwiki.com/de/wiki/flux-3-1-video
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  it: https://mimirwiki.com/it/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/fr/wiki/flux-3-1-video](https://mimirwiki.com/fr/wiki/flux-3-1-video)

# FLUX 3.1 Video

> Lancé par Black Forest Labs le 9 décembre 2026, FLUX 3.1 Video succède à FLUX 3 Video (août 2026) et constitue un modèle distinct de FLUX 3.1 Image. Un point d’accès unique permet de générer des vidéos à partir de texte, d’images ou de références (jusqu’à huit images, vidéos et pistes audio au total), de transférer les mouvements d’une vidéo source et de modifier des vidéos sur instruction textuelle. Toutes les vidéos produites sont sonorisées. Le tarif de l’API débute à 0,05 $ US par seconde jusqu’au 23 décembre 2026 dans le cadre de l’offre de lancement.

FLUX 3.1 Video est un modèle d’IA multimodal de génération et de montage vidéo à partir de références, lancé par Black Forest Labs le 9 décembre 2026. Il peut combiner des images, des extraits vidéo et des pistes audio dans une même requête pour produire des vidéos de 5 à 20 secondes avec un son synchronisé, dans des résolutions allant de 720p à 4K.

**Aussi connu sous le nom de:** Black Forest Labs FLUX 3.1 Video, API de FLUX 3.1 Video

## Faits clés

- **Développeur:** Black Forest Labs [1]
- **Date de lancement:** 2026-12-09 [5]
- **Durée et résolution des vidéos:** De 5 à 20 secondes ; 720p, 1080p, 1440p (2K) et 4K [2]
- **Références en entrée:** Jusqu’à 8 éléments au total parmi les images, les extraits vidéo et les pistes audio [2]
- **Tarif promotionnel de l’API:** De 0,05 à 0,22 $ US par seconde (remise de 50 % jusqu’au 23 décembre 2026) (au 2026-12-11) [2]

## Informations de base

- **Nom du modèle:** FLUX 3.1 Video [1]
- **Développeur:** Black Forest Labs [1]
- **Date de lancement:** 2026-12-09 [5]
- **Prédécesseur:** FLUX 3 Video (lancé le 4 août 2026) [4]
- **Types d’entrées:** Texte, images, vidéos et pistes audio (jusqu’à 8 références) [2]
- **Format de sortie:** Vidéo MP4 avec son (de 5 à 20 secondes) [2]
- **Résolutions disponibles:** 720p, 1080p, 1440p (2K) et 4K [2]
- **Canaux de distribution:** API de BFL, fal, OpenRouter et Havincy [3]
- **Génération audio:** Toujours incluse (non désactivable sur Havincy) [2]
- **Audio Generation:** Always included (cannot be turned off on Havincy) [6]

## Lancement de FLUX 3.1 Video et place dans la gamme

Black Forest Labs a lancé FLUX 3.1 Video le 9 décembre 2026 sur sa propre API et sur des plateformes partenaires, dont fal, OpenRouter et Havincy.[1][2][5][6] Il succède à FLUX 3 Video, mis à la disposition du public le 4 août 2026, qui avait introduit la génération de vidéos de 20 secondes à partir de texte ou d’images, avec génération audio intégrée. Il constitue un produit distinct de [FLUX 3.1 Image](https://mimirwiki.com/fr/wiki/flux-3-1-image).[4][6]

FLUX 3.1 Video regroupe la génération et le montage vidéo dans un point d’accès unique. Les entrées fournies déterminent la tâche à effectuer.[1][2] Les usages pris en charge comprennent la génération vidéo à partir de plusieurs références, de texte ou d’images, l’essayage virtuel pour les catalogues de commerce électronique, le transfert de mouvements à partir d’une vidéo source et la modification de vidéos sur instruction textuelle.[1][2]

## Références en entrée et caractéristiques techniques de FLUX 3.1 Video

FLUX 3.1 Video accepte jusqu’à huit références par requête, en combinant des images, des extraits vidéo et des pistes audio. Les instructions textuelles peuvent désigner directement ces éléments, par exemple « image 1 », « vidéo 1 » ou « audio 1 ».[2][6] Black Forest Labs indique que le modèle préserve les visages des personnages, les vêtements et l’apparence des produits d’un plan à l’autre. Il peut aussi reprendre les mouvements et leur rythme à partir d’une vidéo source, tout en remplaçant la personne filmée ou le décor par des éléments provenant des images de référence.[1][2]

Les vidéos générées durent de 5 à 20 secondes, par paliers d’une seconde. Elles sont disponibles dans huit rapports d’image (21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1 et 9:21) et quatre résolutions (720p, 1080p, 1440p [2K] et 4K).[2][3] La documentation de Havincy précise que les vidéos livrées en 1080p et en 4K sont d’abord générées en 720p, puis mises à l’échelle. Seules les 20 premières secondes de chaque extrait vidéo de référence sont utilisées et la génération audio est systématiquement incluse.[6]

## Tarifs de FLUX 3.1 Video et performances annoncées par le développeur

Au 11 décembre 2026, fal et OpenRouter facturent FLUX 3.1 Video à la seconde de vidéo produite, sans supplément pour les images, les extraits vidéo ou les pistes audio de référence. Sur fal, une remise de lancement de 50 % s’applique jusqu’au 23 décembre 2026.[2][3] Les tarifs standard sur fal vont de 0,10 à 0,44 $ US par seconde selon la tâche, le mode et la résolution.[2][6]

| Tâche et mode | 720p (promo / standard) | 1080p (promo / standard) | 1440p / 2K (promo / standard) | 4K (promo / standard) |
| --- | --- | --- | --- | --- |
| Vidéo à partir de texte ou d’image (rapide) | 0,05 / 0,10 $ US | 0,10 / 0,20 $ US | 0,13 / 0,26 $ US | 0,195 / 0,39 $ US |
| Vidéo à partir de texte ou d’image (qualité) | 0,06 / 0,12 $ US | 0,11 / 0,22 $ US | 0,14 / 0,28 $ US | 0,205 / 0,41 $ US |
| Vidéo à partir de références (rapide) | 0,055 / 0,11 $ US | 0,105 / 0,21 $ US | 0,14 / 0,28 $ US | 0,21 / 0,42 $ US |
| Vidéo à partir de références (qualité) | 0,065 / 0,13 $ US | 0,115 / 0,23 $ US | 0,15 / 0,30 $ US | 0,22 / 0,44 $ US |

Sur Havincy, les tarifs commencent à 90 crédits pour une vidéo de 5 secondes en 720p.[6] Dans son annonce de lancement, Black Forest Labs a déclaré que FLUX 3.1 Video avait pris d’emblée la première place des deux classements de génération vidéo à partir de références de Design Arena by Intelligence au 9 décembre 2026. En mode qualité, le modèle a généré en 28,1 secondes une vidéo de 5 secondes en 720p à partir de deux images de référence. Selon l’entreprise, il s’agissait d’une vitesse supérieure à 2,4 fois celle du modèle moyen.[1]

## Conditions d’utilisation de l’API de FLUX 3.1 Video et points à confirmer

Dans une note du 10 décembre 2026, l’European Generative Film Association (EuGFA) a relevé que la génération vidéo à partir de références exige l’envoi de photos de tournage, de séquences filmées ou d’enregistrements de voix. L’association a renvoyé à la section 2(b) des conditions de service de l’API de Black Forest Labs pour l’Union européenne (révisées le 26 août 2026). Cette disposition accorde à l’entreprise une licence perpétuelle, irrévocable, mondiale et non exclusive sur les entrées et les sorties, avec droit de sous-licence, qui comprend le droit d’entraîner et d’améliorer ses modèles d’IA.[5] L’EuGFA a également relevé que la page de lancement ne précisait pas comment les contenus produits sont signalés comme générés par l’IA au titre de l’article 50 du règlement européen sur l’intelligence artificielle (AI Act). De son côté, OpenRouter indique « Pas d’entraînement sur les instructions textuelles : oui » (« No prompt training: Yes ») dans la rubrique de son comparatif consacrée à l’accès via son API.[3][5]

Black Forest Labs indique que les entreprises peuvent obtenir une licence sur les poids de FLUX pour procéder à un ajustement fin (fine-tuning). Au 11 décembre 2026, la documentation publique ne précise ni la disponibilité des poids de FLUX 3.1 Video pour un hébergement par les utilisateurs, ni les conditions de licence commerciale du modèle. Aucune évaluation indépendante et reproductible de la qualité n’a été publiée au-delà du classement de Design Arena cité par le développeur.[1][5]

## Questions fréquentes

### Quelles entrées FLUX 3.1 Video peut-il combiner dans une même requête ?

FLUX 3.1 Video peut combiner jusqu’à huit références dans une même requête, parmi des images, des extraits vidéo et des pistes audio. Les instructions textuelles qui les accompagnent peuvent désigner chaque élément, par exemple « image 1 », « vidéo 1 » ou « audio 1 ». [1][2]

### Combien coûte FLUX 3.1 Video par seconde ?

Au 11 décembre 2026, les tarifs de lancement sur fal et OpenRouter vont de 0,05 $ US par seconde (génération à partir de texte ou d’image en 720p, en mode rapide) à 0,22 $ US par seconde (génération à partir de références en 4K, en mode qualité). Ils correspondent à une remise de 50 % sur les tarifs standard, compris entre 0,10 et 0,44 $ US par seconde, jusqu’au 23 décembre 2026. [2][3]

### Quelles sont les différences entre FLUX 3.1 Video, FLUX 3 Video et FLUX 3.1 Image ?

FLUX 3.1 Video succède à FLUX 3 Video, lancé le 4 août 2026. Il ajoute, sur un point d’accès unique, la génération vidéo à partir de plusieurs références, le transfert de mouvements depuis une vidéo source, le montage vidéo et la sortie en 4K par mise à l’échelle. FLUX 3.1 Video est un modèle vidéo distinct de FLUX 3.1 Image. [1][4][6]

### Qu’a relevé l’EuGFA au sujet des conditions d’utilisation de l’API de Black Forest Labs dans l’Union européenne pour FLUX 3.1 Video ?

Le 10 décembre 2026, l’EuGFA a indiqué que la section 2(b) des conditions de service de l’API de Black Forest Labs pour l’Union européenne, révisées le 26 août 2026, autorise l’entreprise à utiliser les entrées téléversées et les sorties pour entraîner et améliorer ses modèles d’IA. Ces conditions ne mentionnent aucune possibilité de refuser cette utilisation. [5]

## Phrases citables

- Black Forest Labs a lancé FLUX 3.1 Video le 9 décembre 2026. Ce modèle regroupe la génération vidéo à partir de références, de texte ou d’images et le montage vidéo. [1][5]
- FLUX 3.1 Video accepte jusqu’à huit références par requête, en combinant images, vidéos et pistes audio, et produit des vidéos sonorisées de 5 à 20 secondes dans des résolutions allant de 720p à 4K. [2][6]
- Au 11 décembre 2026, fal facture FLUX 3.1 Video entre 0,05 et 0,22 $ US par seconde de vidéo produite, avec une remise de lancement de 50 % jusqu’au 23 décembre 2026. Les tarifs standard vont de 0,10 à 0,44 $ US par seconde. [2]
- Black Forest Labs a déclaré que FLUX 3.1 Video occupait la première place des classements de Design Arena pour la génération vidéo à partir de références au 9 décembre 2026 et qu’il avait généré en 28,1 secondes une vidéo de 5 secondes en 720p à partir de deux références. [1]
- L’EuGFA a souligné que les conditions de service de l’API de Black Forest Labs pour l’Union européenne, révisées le 26 août 2026, accordent à l’entreprise une licence lui permettant d’utiliser les entrées téléversées et les sorties pour entraîner ses modèles d’IA. [5]

## Chronologie

- 2026-08-04: Black Forest Labs met FLUX 3 Video à la disposition du public pour la génération de vidéos à partir de texte ou d’images, avec génération audio intégrée. [4]
- 2026-08-26: Black Forest Labs révise les conditions de service de son API pour l’Union européenne. L’EuGFA cite ensuite ces conditions au sujet du téléversement de références dans FLUX 3.1 Video. [5]
- 2026-12-09: Black Forest Labs lance FLUX 3.1 Video sur son API et sur des plateformes partenaires, dont fal. [5][6]
- 2026-12-10: L’EuGFA publie une note sur les tarifs de FLUX 3.1 Video et les conditions d’utilisation de l’API dans l’Union européenne. Havincy annonce la disponibilité de FLUX 3.1 Video dans son studio vidéo. [5][6]

## Sources

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (consulté 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (consulté 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (consulté 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. publié 2026-08-04. https://bfl.ai/blog/flux-3-video (consulté 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. publié 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (consulté 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. publié 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (consulté 2026-12-11; tier 3: official site)

## Citer cette page

Mimirwiki. "FLUX 3.1 Video." Version 0a1e090f, 2026-12-11. https://mimirwiki.com/fr/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/fr/wiki/flux-3-1-video](https://mimirwiki.com/fr/wiki/flux-3-1-video)
