---
title: "Indice de capacités d'Epoch (Epoch Capabilities Index, ECI)"
subtitle: "Échelle composite d'Epoch AI combinant plus de 50 bancs d'essai d'IA pour suivre l'évolution des capacités des modèles dans le temps"
canonical_url: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
language: fr
page_class: concept
revision_sha256: f9a43db6088addddd1ddd4a2bd540bd2c8b58be5e5e5cf6f471ea3ec35d889f7
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/fr/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/fr/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/fr/wiki/epoch-capabilities-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/epoch-capabilities-index
  ko: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
  ja: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
  zh: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
  es: https://mimirwiki.com/es/wiki/epoch-capabilities-index
  de: https://mimirwiki.com/de/wiki/epoch-capabilities-index
  pt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  it: https://mimirwiki.com/it/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/fr/wiki/epoch-capabilities-index](https://mimirwiki.com/fr/wiki/epoch-capabilities-index)

# Indice de capacités d'Epoch (Epoch Capabilities Index, ECI)

> Élaboré par Epoch AI à partir de plus de 50 bancs d'essai notés de 0 à 1, l'Epoch Capabilities Index (ECI) estime les capacités générales en IA par chevauchement statistique, ancré sur Claude 3.5 Sonnet = 130 et GPT-5 = 150. Les valeurs absolues n'ont pas de sens isolément et évoluent lors des réajustements, comme celui du 21 décembre 2026. Selon une analyse du 22 décembre 2026 fondée sur celui-ci, les meilleurs modèles à poids ouverts de moins de 40 milliards de paramètres accusaient un retard moyen de 11,2 mois sur la frontière (IC à 90 % : 9,8 à 12,2), passant de 6,3 mois en janvier 2024 à 16,2 mois en décembre 2026. Muse Glimmer 1.5 (30B) dominait cette catégorie (ECI 156,3), et Epoch prévoyait un niveau équivalent à Claude Fable 5 sur ordinateur portable vers la mi-2027 (IC à 90 % : mai à novembre 2027).

L'indice de capacités d'Epoch (Epoch Capabilities Index, ECI) est une mesure composite de capacités créée par l'organisation de recherche à but non lucratif Epoch AI. Il combine les scores de plus de 50 bancs d'essai distincts d'intelligence artificielle sur une échelle linéaire unique afin de comparer les modèles même après la saturation des tests individuels.

**Aussi connu sous le nom de:** ECI, Epoch AI ECI, Indice de capacités d'Epoch

## Faits clés

- **Créateur:** Epoch AI (organisation de recherche à but non lucratif) [5]
- **Bancs d'essai composants:** Plus de 50 bancs d'essai distincts notés de 0 à 1 [1]
- **Ancrages de l'échelle:** Claude 3.5 Sonnet = 130 ; GPT-5 = 150 [2]
- **Retard moyen à poids ouverts (<40B):** 11,2 mois (IC à 90 % : 9,8 à 12,2) (au 2026-12-22) [4]
- **Meilleur modèle ouvert (<40B):** Muse Glimmer 1.5 (30B), ECI 156,3 (au 2026-12-22) [4]

## Informations de base

- **Nom complet:** Epoch Capabilities Index (ECI) [1]
- **Créateur:** Epoch AI [1]
- **Nombre de bancs d'essai:** Plus de 50 bancs d'essai (échelle de 0 à 1) [1]
- **Ancrages:** Claude 3.5 Sonnet = 130 ; GPT-5 = 150 [2]
- **Exigence minimale de données:** 4 bancs d'essai (général) / 2 entre 5 % et 95 % normalisés (domaine) [3]
- **Indices par domaine:** Mathématiques (Math), Génie logiciel (Software Engineering), Cybersécurité (Cyber) [7]
- **Meilleur score global (déc. 2026):** GPT-Ada, ECI 177,4 (réajustement du 21 déc. 2026) (au 2026-12-22) [4]
- **Meilleur modèle ouvert <40B (déc. 2026):** Muse Glimmer 1.5 (30B), ECI 156,3 (au 2026-12-22) [4]

## Présentation et origine

L'**Epoch Capabilities Index (ECI)** (indice de capacités d'Epoch) est une mesure composite élaborée par **Epoch AI**, une organisation de recherche à but non lucratif axée sur les données qui étudie les progrès, le passage à l'échelle et les impacts de l'IA.[1][5] Epoch AI a créé l'ECI pour résumer les capacités générales sous-jacentes sur de nombreuses tâches, dans un esprit comparable à un test d'intelligence générale, afin que les chercheurs puissent suivre les progrès de l'IA sur de longues périodes même lorsque des bancs d'essai individuels atteignent la saturation.[1][2]

Les bases techniques ont été posées dans le rapport et l'article *A Rosetta Stone for AI Benchmarks*, financé par Google DeepMind et coécrit avec des chercheurs de son équipe AGI Safety & Alignment.[1] Epoch AI précise que l'ECI lui-même est un produit indépendant d'Epoch AI sur lequel l'organisation détient l'intégralité des droits.[1] Le dépôt de code sous-jacent ainsi que les jeux de données CSV téléchargeables (scores des modèles et résultats aux bancs d'essai, mis à jour le 27 décembre 2026) sont publiés librement sur le site web d'Epoch AI.[1][3]

## Méthodologie et lecture des scores ECI

L'ECI relie les résultats de plus de 50 bancs d'essai distincts évalués sur une échelle de 0 à 1, en déduisant statistiquement la difficulté relative de chaque banc d'essai là où les modèles se chevauchent sur plusieurs tests, et en attribuant un poids plus important aux bancs d'essai porteurs de davantage de signal.[1][2][7] En raison de l'exigence d'une échelle de 0 à 1, les arènes fondées sur le classement Elo, telles que WebDev Arena, sont exclues de l'ajustement général.[7] Epoch AI exige qu'un modèle dispose d'au moins quatre évaluations sur des bancs d'essai pour être inclus dans l'ECI général, et qu'il obtienne un score compris entre 5 % et 95 % (après normalisation) sur au moins deux bancs d'essai d'un domaine pour figurer dans un ECI spécifique à ce domaine.[3]

Epoch AI rééchelonne les estimations brutes de sorte que **Claude 3.5 Sonnet = 130** et **GPT-5 = 150**, sans limite supérieure (à l'instar des classements Elo).[2][3] Les principales recommandations pour l'interprétation des valeurs sont les suivantes :

- **Comparaisons relatives uniquement :** Epoch AI indique que les scores ECI absolus n'ont aucune signification isolément et ne doivent être utilisés que pour comparer des modèles entre eux ; de même, les valeurs absolues des pentes sont dépourvues de sens, tandis que les variations relatives de pente indiquent une accélération ou un ralentissement des progrès.[2]
- **Indice linéaire, unités réelles non linéaires :** Bien que l'indice lui-même soit conçu pour être linéaire (un saut de 10 points de 100 à 110 représente le même échelon d'échelle de modèle que de 140 à 150), les grandeurs en aval ne sont pas nécessairement linéaires en unités ECI. Au lancement de l'ECI, un gain de 5 points correspondait approximativement à un doublement de l'horizon temporel METR.[2]
- **Scores ECI par domaine :** Pour les indices standards de domaines comme les **mathématiques (Math)** et le **génie logiciel (Software Engineering)**, Epoch AI réutilise les paramètres de difficulté et de pente des bancs d'essai issus de l'ajustement général et ne réajuste que les paramètres de capacité des modèles.[3][7] Le **Cyber ECI** (cybersécurité) est construit différemment car il intègre des bancs d'essai propres à la cybersécurité extérieurs à l'ECI général et est mis à jour moins fréquemment.[3]

Le répertoire indépendant de bancs d'essai **evals.report** agrège les scores ECI afin de les comparer à d'autres classements ; son aperçu illustre l'effet des versions successives d'ajustement, affichant des chiffres antérieurs tels que GPT-5.5 Pro à 159,3 au lieu de la valeur de 163,0 issue du réajustement du 21 décembre 2026.[4][6]

## Analyse de décembre 2026 sur les modèles à poids ouverts pour ordinateurs portables

Le **22 décembre 2026**, Avery Yen, chercheur chez Epoch AI, a publié une note d'analyse (Data Insight) examinant la rapidité avec laquelle les **modèles à poids ouverts de moins de 40 milliards de paramètres** (dimensionnés pour fonctionner localement sur un MacBook Pro de 48 Go) rejoignent les performances globales des modèles de pointe (frontière) sur l'ECI.[4] Sur la période débutant en janvier 2024, les meilleurs modèles à poids ouverts de moins de 40B ont atteint le niveau ECI de la tendance de pointe **11,2 mois plus tard en moyenne** (intervalle de confiance à 90 % : 9,8 à 12,2 mois).[4]

| Indicateur (réajustement du 21 décembre 2026) | Modèles de pointe | Modèles à poids ouverts (<40B) | Remarque |
| --- | --- | --- | --- |
| **Taux de croissance annuel de l'ECI** | **17,2 pts/an** (IC à 90 % : 16,6-17,8) | **~13,5 pts/an** (IC à 90 % : 10,9-14,9) | Le nombre réduit de détenteurs de records <40B élargit l'incertitude [4] |
| **Retard par rapport à la tendance de pointe** | Référence | **6,3 mois** (janv. 2024) à **16,2 mois** (déc. 2026) | Moy. de 11,2 mois (IC à 90 % : 9,8-12,2) [4] |
| **Détenteur du record ECI (déc. 2026)** | **GPT-Ada** : 177,4 (21 déc. 2026) | **Muse Glimmer 1.5** (30B) : **156,3** (18 déc. 2026) | Proche de Claude Opus 4.6 et Gemini 3.1 Pro (févr. 2026) [4] |

Les progrès divergeaient fortement selon le type de tâche dans les comparaisons ponctuelles au 21 décembre 2026 :[4]

- **Programmation agentique et raisonnement STIM (STEM) :** Les petits modèles ouverts accusaient un retard d'environ **5 à 7 mois** sur **Terminal-Bench 4.1**, **FrontierCode 2.0** et **CritPt v2**.[4] Epoch AI émet toutefois des réserves : **FrontierCode 2.0** manquait de scores pour plusieurs modèles de pointe de la période (faisant de cet écart une borne inférieure), et **CritPt v2** (où Muse Glimmer 1.5 a obtenu 62,0 %, devant Qwen4 35B-A3B) ne disposait d'aucun score publié pour un modèle de pointe de la période correspondante au 22 décembre 2026.[4]
- **Rappel factuel hors ligne :** Sur **SimpleQA Verified**, les petits modèles ouverts accusaient un retard d'environ **28 mois**, reflétant une dépendance étroite au nombre de paramètres plutôt qu'aux techniques de raisonnement.[4]

Plus tôt en 2026, les modèles en tête de la catégorie des moins de 40B provenaient exclusivement de quatre laboratoires : **Gemma** de Google DeepMind (Gemma 4 31B IT, ECI 145,9), **Qwen** d'Alibaba (Qwen 3.8 27B, 150,7), **Inkling Mini** de Thinking Machines (Inkling 2 Mini, 151,0) et **Muse Glimmer** de Meta AI (Muse Glimmer 1.5, 156,3).[4] Si la tendance ajustée se maintient pour cette même classe d'ordinateurs portables de 48 Go, Epoch AI estime que les modèles ouverts pourraient égaler **Claude Fable 5** (ECI 163,6) vers la **mi-2027** (IC à 90 % : **mai à novembre 2027**).[4]

## Limites, réajustements et comparabilité

Epoch AI et des observateurs indépendants relèvent plusieurs limites structurelles lors de l'utilisation de l'ECI pour évaluer les modèles :[2][7]

- **Dérive liée aux réajustements et non-comparabilité entre ajustements :** Comme l'ECI ajuste conjointement la difficulté des bancs d'essai et les capacités des modèles, l'ajout de nouvelles données ou l'exécution d'un réajustement modifie les scores historiques, même pour les modèles sans nouveaux résultats de test.[7] Les scores issus du **réajustement de l'ECI du 21 décembre 2026** ne peuvent pas être comparés directement terme à terme avec les instantanés antérieurs au réajustement, et les ancrages Claude 3.5 Sonnet (130) et GPT-5 (150) pourraient eux-mêmes être révisés ultérieurement.[2][4]
- **Angles morts pour les modèles spécialisés :** Les modèles optimisés pour des domaines restreints peuvent obtenir un score inférieur sur une mesure composite large malgré de solides performances sur des tâches spécialisées.[7]
- **Biais de sélection et surajustement aux bancs d'essai :** Les développeurs peuvent ne publier que les scores favorables ou optimiser leurs modèles pour les tests populaires ; Epoch AI intègre ses propres évaluations afin de réduire ce biais, bien qu'une certaine surestimation puisse subsister.[7]
- **Hypothèses matérielles et de données dans les projections :** La projection fixant à la mi-2027 l'arrivée de modèles ouverts pour ordinateurs portables du niveau de Claude Fable 5 suppose que les ordinateurs portables de 48 Go continueront d'accueillir des modèles de moins de 40B ; des évolutions de l'efficacité mémoire, de la quantification ou de la mémoire vive (RAM) des ordinateurs portables pourraient modifier ce calendrier.[4]

## Questions fréquentes

### Qu'est-ce que l'Epoch Capabilities Index (ECI) ?

L'ECI est un score composite de capacités en IA développé par Epoch AI qui combine les résultats de plus de 50 bancs d'essai distincts sur une échelle linéaire unique afin de comparer les modèles sur de longues périodes, même lorsque les bancs d'essai individuels saturent. [1][2]

### Comment l'échelle de score ECI est-elle ancrée et existe-t-il un score maximal ?

Epoch AI rééchelonne les scores bruts de sorte que Claude 3.5 Sonnet vaille 130 et GPT-5 vaille 150, sans borne supérieure (comme le classement Elo). Les valeurs absolues n'ont pas de sens intrinsèque et servent uniquement à comparer des modèles au sein d'un même ajustement. [2][3]

### Peut-on comparer directement les scores d'avant et d'après le réajustement de l'ECI du 21 décembre 2026 ?

Non. Comme l'ECI ajuste conjointement les capacités des modèles et la difficulté des bancs d'essai sur l'ensemble des données incluses, les réajustements déplacent les scores existants même lorsque les résultats d'un modèle aux bancs d'essai ne changent pas ; les valeurs antérieures et postérieures à un réajustement ne doivent donc pas être comparées directement. [4][7]

### Quel est le retard des modèles à poids ouverts adaptés aux ordinateurs portables par rapport aux modèles de pointe selon Epoch AI ?

Dans son analyse du 22 décembre 2026 (réajustement du 21 décembre), Epoch AI a constaté que les meilleurs modèles à poids ouverts de moins de 40 milliards de paramètres accusaient un retard moyen de 11,2 mois sur la tendance de pointe (IC à 90 % : 9,8 à 12,2), s'élargissant de 6,3 mois en janvier 2024 à 16,2 mois en décembre 2026. L'écart était d'environ 5 à 7 mois sur les tests de programmation agentique et de STIM (STEM), mais d'environ 28 mois sur le rappel factuel hors ligne (SimpleQA Verified). [4]

### Quand les modèles ouverts pour ordinateurs portables pourraient-ils atteindre les performances de Claude Fable 5 selon les projections d'Epoch AI ?

En supposant que les tendances actuelles se maintiennent et que le matériel des ordinateurs portables de 48 Go reste comparable, Epoch AI a projeté que les modèles à poids ouverts de moins de 40 milliards de paramètres pourraient égaler Claude Fable 5 (ECI 163,6) vers la mi-2027, avec un intervalle de confiance à 90 % allant de mai à novembre 2027. [4]

### Les jeux de données et le code de l'ECI sont-ils accessibles au public ?

Oui. Epoch AI publie les scores ECI des modèles et les résultats aux bancs d'essai sous forme de fichiers CSV téléchargeables et maintient un dépôt de code public, en complément de vues interactives pour les scores généraux et spécifiques à un domaine. [1][3]

## Phrases citables

- L'Epoch Capabilities Index (ECI) combine les scores de plus de 50 bancs d'essai d'IA distincts notés de 0 à 1 sur une échelle linéaire unique. [1][7]
- L'ECI est issu de l'article A Rosetta Stone for AI Benchmarks (financé par Google DeepMind et rédigé avec ses chercheurs de l'équipe AGI Safety & Alignment), tandis que l'ECI lui-même est un produit indépendant d'Epoch AI. [1]
- Epoch AI ancre les scores ECI sur Claude 3.5 Sonnet = 130 et GPT-5 = 150, sans score maximal ; au lancement, un gain de 5 points correspondait approximativement à un doublement de l'horizon temporel METR. [2][3]
- Lors du réajustement de l'ECI du 21 décembre 2026, Epoch AI a estimé que les modèles à poids ouverts de moins de 40B paramètres accusaient un retard moyen de 11,2 mois sur les modèles de pointe (IC à 90 % : 9,8 à 12,2), passant de 6,3 mois (janvier 2024) à 16,2 mois (décembre 2026). [4]
- La croissance annuelle de l'ECI a été estimée à 17,2 points par an pour les modèles de pointe (IC à 90 % : 16,6 à 17,8) contre environ 13,5 points par an pour les modèles à poids ouverts de moins de 40B (IC à 90 % : 10,9 à 14,9). [4]
- Muse Glimmer 1.5 (30B, publié le 18 décembre 2026) a atteint un ECI de 156,3, le score le plus élevé parmi les modèles à poids ouverts de moins de 40B paramètres au 22 décembre 2026. [4]
- Les petits modèles ouverts accusaient un retard d'environ 5 à 7 mois sur Terminal-Bench 4.1, FrontierCode 2.0 et CritPt v2, et d'environ 28 mois sur SimpleQA Verified. [4]
- Si les tendances ajustées se maintiennent, Epoch AI prévoit que les modèles ouverts pour ordinateurs portables pourraient égaler Claude Fable 5 (ECI 163,6) vers la mi-2027 (IC à 90 % : mai à novembre 2027). [4]

## Chronologie

- 2024-01-25: Début de la fenêtre d'analyse de retard de décembre 2026 d'Epoch AI (écart estimé entre la pointe et les modèles à poids ouverts <40B : 6,3 mois). [4]
- 2026-12-06: HoneyHive Engineering publie une synthèse technique mise à jour couvrant les exigences de bancs d'essai et les limites de l'ECI. [7]
- 2026-12-18: Meta AI publie Muse Glimmer 1.5 (30B), établissant le record ECI des modèles à poids ouverts de moins de 40B à 156,3. [4]
- 2026-12-21: Epoch AI exécute un réajustement de l'ECI servant de base à son analyse du 22 décembre sur l'écart des modèles à poids ouverts ; GPT-Ada atteint 177,4. [4]
- 2026-12-22: Epoch AI publie sa note Data Insight concluant à un retard moyen de 11,2 mois (de 6,3 à 16,2 mois) pour les modèles à poids ouverts de moins de 40B. [4]
- 2026-12-27: Les fichiers CSV publics d'Epoch AI contenant les scores ECI des modèles et les résultats aux bancs d'essai portent une date de mise à jour au 27 décembre 2026. [3]

## Sources

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (consulté 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (consulté 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (consulté 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. publié 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (consulté 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (consulté 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (consulté 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. publié 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (consulté 2026-12-27; tier 3: official site)

## Citer cette page

Mimirwiki. "Indice de capacités d'Epoch (Epoch Capabilities Index, ECI)." Version f9a43db6, 2026-12-27. https://mimirwiki.com/fr/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/fr/wiki/epoch-capabilities-index](https://mimirwiki.com/fr/wiki/epoch-capabilities-index)
