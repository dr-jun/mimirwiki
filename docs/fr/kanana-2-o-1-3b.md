---
title: "Kanana-2-o-1.3b"
subtitle: "Modèle d’IA omnimodal compact de Kakao, conçu pour traiter localement du texte, des images et de l’audio et produire des réponses textuelles"
canonical_url: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
language: fr
page_class: entity
revision_sha256: cc0d386e3eb441f9391f622a2c4bfc3137d1f5d9c2f907867410bdfb3a032d05
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/kanana-2-o-1-3b
  ko: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
  ja: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
  zh: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
  es: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
  de: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
  pt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  it: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b](https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b)

# Kanana-2-o-1.3b

> Kanana-2-o-1.3b est un modèle omnimodal léger de Kakao conçu pour fonctionner directement sur l’appareil. Publié le 11 décembre 2026 sous la Kanana Open License, il est accompagné d’une variante W4A16 quantifiée sur 4 bits et d’un modèle auxiliaire DFlash2 pour le décodage spéculatif. Il totalise 1,53 milliard de paramètres, dont 1,29 milliard pour le modèle de langage, complété par de petits encodeurs visuel et audio. Il prend en charge la transcription et la traduction de la parole en continu en coréen et en anglais, la diarisation jusqu’à 7 locuteurs et 20 minutes d’audio, ainsi que l’appel d’outils.

Kanana-2-o-1.3b est un modèle d’IA omnimodal compact conçu pour fonctionner directement sur l’appareil. Kakao l’a publié le 11 décembre 2026 sur Hugging Face sous la licence Kanana Open License. Avec environ 1,53 milliard de paramètres répartis entre ses composants linguistiques, visuels et audio, il accepte des entrées combinant texte, images et audio en coréen et en anglais et produit des réponses textuelles.

**Aussi connu sous le nom de:** kanana-2-o-1.3b, Kakao Kanana-2-o-1.3b

## Faits clés

- **Développeur:** Kakao Corp. [1]
- **Date de publication:** 11 décembre 2026 (Hugging Face) [1]
- **Nombre total de paramètres:** 1,53 milliard (1,29 milliard pour le modèle de langage, plus les encodeurs visuel et audio) [3]
- **Modalités:** Texte, images et audio en entrée, texte en sortie [3]
- **Licence:** Kanana Open License (usage commercial sous conditions) [4]

## Informations de base

- **Nom du modèle:** Kanana-2-o-1.3b [3]
- **Développeur:** Kakao Corp. [1]
- **Date de publication:** 11 décembre 2026 [1]
- **Langues:** Coréen, anglais [3]
- **Nombre total de paramètres:** 1,53 milliard (1,29 milliard pour le modèle de langage, 238,5 millions pour les encodeurs) [3]
- **Variantes publiées:** Modèle de base (BF16), W4A16 sur 4 bits, modèle auxiliaire DFlash2 [1]
- **Reconnaissance automatique de la parole à plusieurs locuteurs:** Jusqu’à 7 locuteurs et 20 minutes [3]
- **Licence:** Kanana Open License (datée du 17 juillet 2025) [4]
- **Dépôt:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## Architecture de Kanana-2-o-1.3b et variantes publiées

Après avoir présenté sa feuille de route lors d’if(kakao)26 en octobre 2026 et publié séparément son encodeur visuel en octobre 2026, puis son encodeur audio en décembre 2026, Kakao a publié Kanana-2-o-1.3b le 11 décembre 2026 sur Hugging Face.[1][2][3] Conçu pour fonctionner localement sur des smartphones et d’autres appareils aux ressources limitées, sans envoyer de photos ni d’enregistrements vocaux à des serveurs externes, le modèle réunit cinq modules qui totalisent 1,53 milliard de paramètres.[1][3]

| Composant | Nom du module | Paramètres |
| --- | --- | --- |
| Modèle de langage | kanana-2-1.3b-instruct | 1,29 milliard |
| Encodeur visuel | kanana-2-vision-encoder-tiny | 98,7 millions |
| Projecteur visuel | Fusion de blocs d’image 2 × 2 (MLP) | 6,8 millions |
| Encodeur audio | kanana-2-audio-encoder-tiny | 122 millions |
| Projecteur audio | C-Abstractor à une dimension | 11 millions |
| Total | Kanana-2-o-1.3b | 1,53 milliard |

En plus des poids du modèle de base au format BF16, Kakao a publié une branche quantifiée sur 4 bits (`w4a16`), qui ramène l’utilisation de la mémoire à environ un tiers, et une branche auxiliaire (`dflash2`), qui fournit un modèle de proposition pour accélérer la génération par décodage spéculatif.[1][3][5][6]

## Capacités omnimodales et fonctions vocales de Kanana-2-o-1.3b

Kanana-2-o-1.3b traite conjointement du texte, des images et de l’audio dans une même requête et génère des réponses textuelles en coréen et en anglais.[1][3] Il est par exemple possible de joindre la photo d’un avis à une question posée à l’oral pour que le modèle interprète les deux ensemble, ou de saisir des instructions faisant référence à un extrait audio.[1][3]

D’après la fiche officielle du modèle sur Hugging Face, Kanana-2-o-1.3b prend en charge la transcription de la parole en texte (STT) et la traduction entre le coréen et l’anglais en continu, avec une sortie textuelle par courts blocs à mesure que l’audio arrive. Il assure aussi la reconnaissance automatique de la parole (ASR) à plusieurs locuteurs, avec des étiquettes de locuteur et des repères temporels, pour un maximum de 7 locuteurs et de 20 minutes d’audio. Enfin, il peut appeler des fonctions ou des outils via l’interface d’outils d’OpenAI à partir de requêtes écrites ou orales.[3] Le modèle peut être chargé avec Hugging Face Transformers (`trust_remote_code=True`) ou déployé avec vLLM.[3]

## Résultats de Kanana-2-o-1.3b et tests de compréhension de la parole en coréen

Dans son annonce du 11 décembre 2026, Kakao indique avoir évalué Kanana-2-o-1.3b sur 52 tests de référence répartis en 6 domaines. Le modèle aurait obtenu un score moyen de 74,1 en compréhension d’images en coréen, soit 13,1 points de plus que HyperCLOVAX-SEED-Omni-8B de Naver dans la comparaison de Kakao, et de 65,6 en compréhension audio en coréen, soit 0,3 point de plus que Raon-Speech-9B de Krafton.[1]

La fiche officielle du modèle cite deux études sur l’évaluation de la parole en coréen. La première présente KVoiceBench, KOpenAudioBench et KMMAU (arXiv:2605.27984, 12 345 exemples couvrant les questions-réponses orales en coréen et la compréhension audio). La seconde présente KoALa-Bench (arXiv:2604.19782, publiée à EMNLP 2026), qui couvre six tâches portant sur la compréhension de la parole en coréen, la fidélité des réponses, ainsi que des questions sur la culture coréenne et des questions de compréhension orale du CSAT.[3][7][8]

## Conditions de licence et points restant à vérifier pour Kanana-2-o-1.3b

Kanana-2-o-1.3b est distribué sous le contrat de licence Kanana Open License Agreement, daté du 17 juillet 2025. Ce contrat accorde une licence limitée, non exclusive, mondiale et sans redevance pour utiliser, modifier et redistribuer le modèle, sous réserve de respecter les directives de Kakao en matière d’IA responsable, de conserver les mentions existantes, de signaler les modifications et d’afficher la mention « Powered by Kanana » dans les interfaces ou la documentation associées.[4] L’article 4.1 exige une licence commerciale distincte de Kakao pour proposer ou revendre à des tiers un accès au modèle par API ou via des services cloud, l’intégrer à des solutions d’intégration de systèmes ou à des solutions sur site destinées à des tiers, ou proposer ou revendre le modèle intégré à des produits de tiers qui l’exécutent localement. En dehors des cas visés à l’article 4.1, l’article 4.2 autorise l’utilisation du modèle pour développer et exploiter ses propres services sans licence commerciale distincte.[4] Kakao ne revendique aucun droit sur les contenus générés.[4]

Au 12 décembre 2026, plusieurs points restent à vérifier : les mesures indépendantes de la vitesse d’inférence, de l’empreinte mémoire et de la consommation de la batterie selon les modèles de smartphones, la qualité en conditions réelles sur les enregistrements longs et les dialectes régionaux du coréen, ainsi que les exigences de licence commerciale applicables au cas par cas à des modèles économiques précis.[1][3][4]

## Questions fréquentes

### Quelles entrées et sorties Kanana-2-o-1.3b prend-il en charge ?

Kanana-2-o-1.3b accepte du texte, des images et de l’audio, séparément ou dans une même requête, en coréen et en anglais. Il répond sous forme de texte. Il prend en charge la compréhension de documents et de photos, la transcription et la traduction de la parole en continu, la transcription à plusieurs locuteurs et l’appel d’outils à partir de requêtes écrites ou orales. [1][3]

### Sous quelles formes Kanana-2-o-1.3b est-il proposé pour l’exécution sur appareil ?

Outre les poids au format BF16 du modèle de base à 1,53 milliard de paramètres, Kakao a publié une branche W4A16 quantifiée sur 4 bits, qui ramène l’utilisation de la mémoire à environ un tiers, et une branche DFlash2 qui fournit un modèle auxiliaire de décodage spéculatif pour accélérer la génération. [1][5][6]

### Quelles sont les limites de la transcription à plusieurs locuteurs de Kanana-2-o-1.3b ?

Selon la fiche officielle du modèle publiée par Kakao, Kanana-2-o-1.3b assure la reconnaissance automatique de la parole pour des conversations comptant jusqu’à 7 locuteurs et durant jusqu’à 20 minutes, avec des étiquettes de locuteur et des repères temporels. [3]

### Kanana-2-o-1.3b peut-il être utilisé à des fins commerciales sous la Kanana Open License ?

Oui, sous certaines conditions. L’article 4.2 permet d’utiliser Kanana-2-o-1.3b pour développer et exploiter ses propres services sans licence commerciale distincte, sous réserve de respecter les règles d’attribution et d’IA responsable. L’article 4.1 exige une licence commerciale distincte de Kakao pour proposer ou revendre le modèle à des tiers via une API ou des services cloud, dans des solutions d’intégration de systèmes ou des solutions sur site, ou en l’intégrant à des produits qui l’exécutent localement. [4]

### Quels tests de référence ont été cités pour l’évaluation audio de Kanana-2-o-1.3b en coréen ?

Kakao indique avoir réalisé 52 tests de référence dans 6 domaines, avec des scores de 74,1 en compréhension d’images en coréen et de 65,6 en compréhension audio en coréen. La fiche du modèle sur Hugging Face cite KVoiceBench, KOpenAudioBench et KMMAU (arXiv:2605.27984), ainsi que KoALa-Bench (arXiv:2604.19782). [1][3][7][8]

## Phrases citables

- Kakao a publié Kanana-2-o-1.3b sur Hugging Face le 11 décembre 2026. Ce modèle omnimodal s’exécute directement sur l’appareil, accepte du texte, des images et de l’audio en entrée et génère des réponses textuelles. [1][3]
- Kanana-2-o-1.3b totalise 1,53 milliard de paramètres. Il associe le modèle de langage kanana-2-1.3b-instruct, qui compte 1,29 milliard de paramètres, à de petits encodeurs visuel (98,7 millions) et audio (122 millions), ainsi qu’à leurs projecteurs. [3]
- En plus des poids de base au format BF16, Kakao a publié une branche W4A16 quantifiée sur 4 bits qui ramène l’utilisation de la mémoire à environ un tiers, et une branche DFlash2 qui fournit un modèle auxiliaire pour le décodage spéculatif. [1][5][6]
- Kanana-2-o-1.3b prend en charge la transcription et la traduction de la parole en continu en coréen et en anglais, ainsi que la diarisation pour un maximum de 7 locuteurs et de 20 minutes d’audio. [3]
- Dans l’évaluation de Kakao, qui réunit 52 tests de référence dans 6 domaines, Kanana-2-o-1.3b a obtenu un score moyen de 74,1 en compréhension d’images en coréen et de 65,6 en compréhension audio en coréen. [1]
- La Kanana Open License autorise l’exploitation de son propre service sans licence commerciale distincte. Une licence commerciale distincte de Kakao est exigée pour proposer ou revendre le modèle à des tiers via une API, des services cloud, des solutions d’intégration de systèmes, des solutions sur site ou des produits qui intègrent le modèle et l’exécutent localement. [4]

## Chronologie

- 2025-07-17: Kakao fixe la date du contrat de licence Kanana Open License Agreement, qui régit la publication des modèles Kanana. [4]
- 2026-10: Kakao présente sa feuille de route open source pour les modèles omnimodaux lors d’if(kakao)26 et publie son encodeur visuel. [1]
- 2026-12: Kakao publie son encodeur audio séparément avant la sortie du modèle omnimodal intégré. [1]
- 2026-12-11: Kakao publie Kanana-2-o-1.3b sur Hugging Face dans les branches BF16, W4A16 et DFlash2, avec un billet technique. [1][2][3]

## Sources

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. publié 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (consulté 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. publié 2026-12-11. https://tech.kakao.com/posts/853 (consulté 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). publié 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (consulté 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. publié 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (consulté 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). publié 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (consulté 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). publié 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (consulté 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. publié 2026-05-27. https://arxiv.org/abs/2605.27984 (consulté 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. publié 2026-03-30. https://arxiv.org/abs/2604.19782 (consulté 2026-12-12; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Kanana-2-o-1.3b." Version cc0d386e, 2026-12-12. https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b](https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b)
