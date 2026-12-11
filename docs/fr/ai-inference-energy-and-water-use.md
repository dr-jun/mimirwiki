---
title: "Consommation d'énergie et d'eau de l'inférence IA"
subtitle: "Électricité et eau consommées lors de l'exécution d'un modèle d'IA entraîné sur les requêtes des utilisateurs"
canonical_url: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
language: fr
page_class: concept
revision_sha256: cfd14124e85736a7ad76953fe1c45bd398165b27d0db72b8dce151a9773f4397
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
  ko: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
  ja: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
  zh: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
  es: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
  de: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
  pt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  it: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use)

# Consommation d'énergie et d'eau de l'inférence IA

> La consommation d'énergie et d'eau de l'inférence IA mesure l'électricité et l'eau nécessaires pour exécuter un modèle d'IA entraîné sur les requêtes des utilisateurs. Dans un rapport technique daté du 2026-12-09 analysant un échantillon de 0,1 % des requêtes ChatGPT et Codex de juillet 2026 avec les données d'installations de trois fournisseurs cloud, OpenAI a estimé l'électricité par requête à une médiane de 0,33 Wh (moyenne de 2,9 Wh), l'eau directe des installations à une médiane de 0,002 mL (moyenne de 0,97 mL) et l'eau indirecte liée à la production électrique à une médiane de 0,91 mL (moyenne de 11 mL). L'usage étant fortement déséquilibré vers les tâches lourdes, la médiane et la moyenne répondent à des questions différentes, et toute comparaison entre entreprises exige d'aligner les périmètres de mesure.

La consommation d'énergie et d'eau de l'inférence IA désigne l'électricité et l'eau consommées lorsqu'un modèle d'IA entraîné traite une entrée utilisateur et calcule une sortie. La demande de calcul varie fortement selon la tâche, si bien qu'une requête brève et une longue session de programmation consomment des ressources différentes même si chacune compte pour une seule requête.

**Aussi connu sous le nom de:** Consommation énergétique de l'inférence IA, Empreinte hydrique de l'inférence IA

## Faits clés

- **Électricité par requête:** 0,33 Wh médiane / 2,9 Wh moyenne (est. OpenAI juil. 2026) (au 2026-12-09) [2]
- **Eau directe par requête:** 0,002 mL médiane / 0,97 mL moyenne (installation) (au 2026-12-09) [2]
- **Eau indirecte par requête:** 0,91 mL médiane / 11 mL moyenne (est. électricité É.-U.) (au 2026-12-09) [2]
- **Base d'échantillonnage:** 0,1 % des requêtes ChatGPT et Codex de juillet 2026 (au 2026-12-09) [2]

## Informations de base

- **Catégorie:** Indicateur d'infrastructure et de durabilité IA [1]
- **Périmètre:** Inférence opérationnelle du modèle (exécution) [2]
- **Date du rapport d'OpenAI:** 2026-12-09 [2]
- **Électricité (médiane / moyenne):** 0,33 Wh / 2,9 Wh par requête (au 2026-12-09) [2]
- **Eau directe (médiane / moyenne):** 0,002 mL / 0,97 mL par requête (au 2026-12-09) [2]
- **Eau indirecte (médiane / moyenne):** 0,91 mL / 11 mL par requête (au 2026-12-09) [2]
- **Couverture des données sites:** 3 fournisseurs cloud (>25 % de l'inférence d'OpenAI) (au 2026-12-09) [2]

## Définition de la consommation d'énergie et d'eau de l'inférence IA

La consommation d'énergie et d'eau de l'inférence IA décrit l'électricité et l'eau requises pendant la phase d'inférence, lorsqu'un modèle d'IA déjà entraîné reçoit une invite utilisateur et calcule une réponse.[1][2] Même si deux interactions comptent chacune comme une seule requête, une recherche textuelle brève et un flux de programmation prolongé nécessitent des volumes de calcul très différents.[1][3]

La consommation d'eau des centres de données est généralement divisée entre l'eau directe utilisée sur site pour le refroidissement des installations et l'eau indirecte associée à la production de l'électricité alimentant les serveurs.[1][6] Selon les recommandations du département américain de l'Énergie relatives aux centres de données fédéraux, le choix de l'architecture de refroidissement modifie sensiblement la quantité d'eau directe consommée par un site.[6]

## Estimations par requête d'OpenAI pour juillet 2026

Dans un rapport technique et un article explicatif datés du 2026-12-09, OpenAI a publié des estimations par requête de la consommation d'énergie et d'eau pour l'utilisation de ChatGPT et de Codex en juillet 2026.[1][2] Selon le tableau 1 en page 11 du rapport, la consommation électrique a été estimée à une médiane de 0,33 Wh et une moyenne de 2,9 Wh par requête, tandis que la consommation directe d'eau des installations a été estimée à une médiane de 0,002 mL et une moyenne de 0,97 mL par requête.[2]

La consommation indirecte d'eau issue de la production d'électricité a été estimée séparément à partir des données du secteur électrique américain, aboutissant à une médiane de 0,91 mL et une moyenne de 11 mL par requête.[2] La distribution du calcul selon les requêtes étant fortement asymétrique en raison des charges intensives, la médiane reflète une requête légère habituelle tandis que la moyenne traduit l'effet à la hausse des requêtes lourdes, de sorte que les deux statistiques répondent à des questions différentes.[1][3]

## Méthodologie de mesure et limites de comparaison

Les chercheurs d'OpenAI ont analysé un échantillon de 0,1 % des requêtes ChatGPT et Codex de juillet 2026 et croisé ces données de télémétrie avec les relevés d'installations de trois fournisseurs cloud représentant plus d'un quart de la capacité d'inférence d'OpenAI.[2] Les chiffres portent sur l'inférence opérationnelle et n'incluent ni le trafic API ni les impacts sur l'ensemble du cycle de vie, tels que la fabrication du matériel et la construction des centres de données, tandis que les estimations liées au pré-entraînement sont traitées séparément dans le rapport.[2]

Les analyses méthodologiques externes de Watershed et les travaux antérieurs de chercheurs de Google sur la mesure de l'inférence (arXiv:2508.15734, août 2025) soulignent que les statistiques de différents fournisseurs ne peuvent pas être comparées directement sans harmoniser les périmètres du système.[4][5] Les principales différences de périmètre concernent les types de requêtes échantillonnées, l'allocation de la capacité serveur inactive, les systèmes de refroidissement utilisés et la prise en compte ou non de l'eau indirecte liée à la production d'électricité.[4][5][6]

## Périmètre non vérifié et questions ouvertes

Au 2026-12-11, plusieurs questions d'agrégation et de vérification restent en dehors de la publication publique. Le rapport d'OpenAI ne divulgue pas la consommation totale d'électricité ou d'eau à l'échelle de l'entreprise, un point également relevé par l'enquête indépendante de WIRED.[2][3]

En outre, la représentativité de l'échantillon de juillet 2026 de ChatGPT et Codex pour d'autres périodes ou d'autres produits d'IA, ainsi que la possibilité pour des chercheurs indépendants de reproduire les chiffres à partir de données opérationnelles brutes, demeurent non vérifiées.[2][4]

## Questions fréquentes

### Pourquoi la médiane et la moyenne diffèrent-elles autant pour la consommation d'énergie et d'eau de l'inférence IA ?

Les charges de travail par requête sont fortement asymétriques : la plupart des invites sont courtes et légères, tandis que les tâches complexes de programmation ou de raisonnement exigent beaucoup plus de calcul. La médiane représente une requête typique, alors que la moyenne est tirée vers le haut par les requêtes très gourmandes en calcul. [1][2][3]

### Quelle est la différence entre l'eau directe et l'eau indirecte dans l'inférence IA ?

L'eau directe est consommée sur site dans le centre de données, principalement pour les systèmes de refroidissement. L'eau indirecte est consommée hors site lors de la production de l'électricité qui alimente le centre de données. [1][2][6]

### Qu'exclut le rapport d'OpenAI de décembre 2026 sur l'inférence ?

Les estimations par requête couvrent l'inférence opérationnelle pour un échantillon de 0,1 % des requêtes ChatGPT et Codex de juillet 2026. Elles excluent le trafic API, la fabrication du matériel et la construction des installations, et le pré-entraînement est traité séparément. [2]

### Peut-on comparer directement les chiffres par requête de différentes entreprises d'IA ?

Pas sans vérifier les périmètres de mesure. Les comparaisons dépendent des types de requêtes, de l'inclusion de la capacité inactive, des technologies locales de refroidissement et de la prise en compte de l'eau indirecte issue de la production électrique. [4][5][6]

## Phrases citables

- Le rapport d'OpenAI du 2026-12-09 (p. 11, tableau 1) a estimé l'électricité par requête de ChatGPT et Codex en juillet 2026 à une médiane de 0,33 Wh et une moyenne de 2,9 Wh. [1][2]
- Le même rapport a estimé l'eau directe des installations à une médiane de 0,002 mL et une moyenne de 0,97 mL par requête, et l'eau indirecte liée à la production électrique (à partir de données américaines) à une médiane de 0,91 mL et une moyenne de 11 mL. [1][2]
- OpenAI a fondé son analyse sur un échantillon de 0,1 % des requêtes de juillet 2026 combiné aux données d'installations de trois fournisseurs cloud représentant plus d'un quart de sa capacité d'inférence. [2]
- Les estimations par requête d'OpenAI ne couvrent que l'inférence opérationnelle et excluent le trafic API, la fabrication du matériel et la construction des installations, tandis que le pré-entraînement est abordé séparément. [2]
- Les comparaisons entre entreprises des indicateurs d'énergie et d'eau de l'inférence IA exigent d'aligner des périmètres tels que la répartition des requêtes, la capacité inactive, les systèmes de refroidissement et l'eau indirecte liée à la production électrique. [4][5][6]

## Chronologie

- 2025-08-21: Des chercheurs de Google publient arXiv:2508.15734 détaillant une méthodologie de mesure et un périmètre pour la consommation d'énergie et d'eau de l'inférence IA en production. [5]
- 2026-12-09: OpenAI publie son article explicatif et le rapport technique « Inference Water and Energy Use » estimant la consommation par requête de ChatGPT et Codex en juillet 2026 ; WIRED et Watershed publient une couverture indépendante et une analyse méthodologique. [1][2][3][4]

## Sources

1. How much water and electricity does AI use?. OpenAI. publié 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (consulté 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. publié 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (consulté 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. publié 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (consulté 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. publié 2026-12-09. https://watershed.com/blog/openai-emissions (consulté 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. publié 2025-08-21. https://arxiv.org/abs/2508.15734 (consulté 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (consulté 2026-12-11; tier 1: government or public registry)

## Citer cette page

Mimirwiki. "Consommation d'énergie et d'eau de l'inférence IA." Version cfd14124, 2026-12-11. https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use)
