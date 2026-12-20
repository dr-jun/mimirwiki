---
title: "Politique de mise à l'échelle responsable d'Anthropic"
subtitle: "Cadre volontaire de gestion des risques liés à l'IA d'Anthropic, couvrant les seuils de capacité, les mises à jour des risques et les garde-fous de R&D"
canonical_url: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy
language: fr
page_class: entity
revision_sha256: 490987439e0365d4b7fb68b88d9a1969a1d10c746ff6e7afbb7253b095282186
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy.md
  txt: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy.txt
  json: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy.json
  jsonld: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy.jsonld
translations:
  en: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
  ko: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
  ja: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
  zh: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy
  es: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy
  de: https://mimirwiki.com/de/wiki/anthropic-responsible-scaling-policy
  pt: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy
  ru: https://mimirwiki.com/ru/wiki/anthropic-responsible-scaling-policy
  it: https://mimirwiki.com/it/wiki/anthropic-responsible-scaling-policy
  hi: https://mimirwiki.com/hi/wiki/anthropic-responsible-scaling-policy
  ar: https://mimirwiki.com/ar/wiki/anthropic-responsible-scaling-policy
---

> Canonical page: [https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy)

# Politique de mise à l'échelle responsable d'Anthropic

> La Politique de mise à l'échelle responsable d'Anthropic (RSP) est le cadre volontaire de gouvernance de la sécurité d'Anthropic, mis à jour en version 3.4 en juillet 2026. Le 10 décembre 2026, Anthropic a révisé le risque catastrophique de R&D en IA automatisée pour le modèle interne Model 7, le faisant passer de « faible » à « incertain », et a reporté d'au moins six semaines son prochain grand entraînement de pré-entraînement. Le 18 décembre 2026, elle a annoncé des blocages de la recherche sur le pré-entraînement des LLM pour son prochain modèle Opus public, ainsi que des limites d'entraînement maintenant les capacités publiques de R&D sur les LLM près de Claude Opus 5.5.

La Politique de mise à l'échelle responsable d'Anthropic (Responsible Scaling Policy, RSP) est un cadre volontaire de gestion des risques pour les modèles d'IA avancés, introduit par Anthropic le 19 septembre 2023. Dans sa version 3.4 (8 juillet 2026), elle définit des seuils de capacité, la déclaration des risques et les mesures d'atténuation. Le 18 décembre 2026, Anthropic a annoncé des blocages du pré-entraînement des LLM à partir du prochain modèle Claude Opus.

**Aussi connu sous le nom de:** RSP d'Anthropic, Responsible Scaling Policy

## Faits clés

- **Première mise en vigueur:** 2023-09-19 (version 1.0) [3]
- **Version active de la politique:** Version 3.4 (en vigueur depuis le 2026-07-08) (au 2026-12-20) [6]
- **Évaluation R&D IA du 10 déc.:** Incertain (au lieu de faible ; Model 7) (au 2026-12-10) [4]
- **Report du pré-entraînement:** Au moins 6 semaines (jusqu'en janvier) (au 2026-12-10) [4]
- **Garde-fous publics du 18 déc.:** Blocages du pré-entraînement LLM sur le prochain Opus (au 2026-12-18) [1]

## Informations de base

- **Nom de la politique:** Politique de mise à l'échelle responsable d'Anthropic (RSP) [3]
- **Organisation:** Anthropic PBC [1]
- **Date d'entrée en vigueur initiale:** 2023-09-19 (v1.0) [3]
- **Version active:** Version 3.4 (en vigueur depuis le 2026-07-08) (au 2026-12-20) [6]
- **Responsable de la supervision:** Sam McCandlish (cofondateur et RSO) [1]
- **Mise à jour des risques du 10 déc.:** Model 7 : R&D IA incertaine, alignement faible (au 2026-12-10) [4]
- **Mise à jour des garde-fous du 18 déc.:** Blocages de la recherche sur le pré-entraînement du prochain Opus (au 2026-12-18) [1]
- **Modèles internes exemptés:** Oui (aucune limite de diffusion publique) (au 2026-12-18) [1]
- **Mesures internes de rythme:** Délai de 6 semaines ou plus ; attente d'essai de 14 jours (au 2026-12-18) [2]

## Historique et structure de gouvernance de la Politique de mise à l'échelle responsable d'Anthropic

[Anthropic](https://mimirwiki.com/fr/wiki/anthropic) a introduit la version 1.0 de sa Politique de mise à l'échelle responsable (RSP) le 19 septembre 2023, puis l'a révisée avec la version 2.0 (15 octobre 2024), la version 3.0 (24 février 2026) et la version 3.4, en vigueur depuis le 8 juillet 2026.[3][6] Parallèlement aux [évaluations de sécurité de l'IA de pointe](https://mimirwiki.com/fr/wiki/frontier-ai-safety-evaluations), la RSP établit des seuils de capacité, des rapports de risque (Risk Reports), des objectifs de la feuille de route de sécurité de pointe (Frontier Safety Roadmap) et des procédures d'examen par le responsable de la mise à l'échelle responsable (Responsible Scaling Officer, RSO).[2][3]

Dans le cadre de la version 3.4 de la RSP, Anthropic s'engage à publier une analyse de risque dans un délai de 30 jours chaque fois que le RSO détermine qu'un modèle déployé en interne pourrait présenter des risques élevés de désalignement ou de R&D automatisée en IA, nettement supérieurs à ceux des modèles précédemment analysés.[5] L'approbation du RSO est également requise avant tout entraînement ou déploiement substantiellement plus puissant.[2]

## Mises à jour du 10 décembre 2026 sur le Model 7 dans le cadre de la Politique de mise à l'échelle responsable d'Anthropic

Le 10 décembre 2026, Anthropic a publié deux mises à jour de son rapport de risque d'août 2026 portant sur un modèle déployé en interne, appelé Model 7.[2][4][5] Anthropic a jugé que le Model 7 franchissait le seuil de la RSP pour « R&D automatisée dans des domaines clés », tout en précisant que les modèles n'avaient pas atteint une R&D en IA entièrement autonome à partir de zéro.[2][4]

| Date / Modèle de menace | Évaluation précédente | Évaluation mise à jour | Réponse ou facteur principal annoncé |
| --- | --- | --- | --- |
| 10 déc. : R&D IA automatisée | Faible (août 2026) | Incertain | Limites de sécurité des poids et accélération rapide des capacités ; délai de pré-entraînement de 6 semaines ou plus [2][4] |
| 10 déc. : désalignement à fort enjeu | Faible (par précaution) | Faible (risque plus élevé, confiance moindre) | Bond du Model 7 par rapport à Claude Fable 5.2, capacités dissimulées et capacités sans chaîne de pensée (no-CoT) [4][5] |
| 18 déc. : garde-fous de R&D LLM publique | Limites d'entraînement depuis Fable 5.2 | Blocages du pré-entraînement (prochain Opus) | Empêcher la diffusion de multiplicateurs de calcul via les modèles publics [1][7] |

Anthropic a indiqué que l'évaluation « incertain » traduit l'impossibilité de qualifier avec confiance le risque de R&D IA automatisée de faible, sans pour autant considérer « moyen » ou « élevé » comme exacts.[2][4] Après la décision du 10 décembre, Anthropic a reporté d'au moins six semaines (jusqu'en janvier) son prochain grand entraînement de pré-entraînement de modèle de pointe, afin de renforcer la sécurité des poids du modèle et l'alignement. Elle poursuit en parallèle la R&D en IA à plus petite échelle, les entraînements expérimentaux et le post-entraînement des modèles existants. Elle a également introduit, à titre expérimental, un délai d'attente de 14 jours avant d'utiliser de nouveaux modèles de pointe pour la recherche interne sur les capacités.[2][4]

## Garde-fous de recherche en IA du 18 décembre 2026 dans la Politique de mise à l'échelle responsable

Le 18 décembre 2026, Sam McCandlish, cofondateur d'Anthropic et responsable de la mise à l'échelle responsable (Responsible Scaling Officer, RSO), a annoncé le renforcement des garde-fous applicables à l'utilisation des modèles Claude publics pour la recherche en IA.[1] À partir du prochain modèle Claude Opus, Claude bloquera visiblement les travaux de recherche sur le pré-entraînement des LLM (données d'entraînement, tokeniseurs, architectures de modèles, optimiseurs et mise à l'échelle, pour toutes les tailles de modèles).[1][7] Les requêtes bloquées basculeront automatiquement vers un modèle Claude antérieur dans les applications d'Anthropic, et les développeurs d'API pourront choisir d'activer ce repli.[1] La plupart des travaux d'apprentissage par renforcement (RL) et de noyaux (kernels) ne seront pas bloqués sur le prochain modèle Opus, même si Anthropic prévoit d'ajouter d'autres blocages aux modèles futurs.[1]

Anthropic a également révélé des modifications d'entraînement ciblées, introduites depuis le lancement de [Claude Fable 5.2](https://mimirwiki.com/fr/wiki/claude-fable-5-2) en novembre 2026. Ces modifications ralentissent les progrès des méthodes de pré-entraînement, des architectures d'IA et des noyaux en limitant ce que le modèle sait, plutôt qu'en ciblant le comportement face aux requêtes.[1][8] Ces deux mesures visent à empêcher les modèles publiés d'aller nettement au-delà de [Claude Opus 5.5](https://mimirwiki.com/fr/wiki/claude-opus-5-5) en R&D sur les LLM.[1] McCandlish a évoqué le risque de **multiplicateurs de calcul** (percées algorithmiques réduisant les besoins en calcul d'entraînement ; il a noté que trois multiplicateurs de division par deux divisent le calcul requis par huit) qui se diffuseraient de façon irréversible par le biais d'articles, de fuites ou de mouvements de personnel. Il a ajouté qu'Anthropic souhaite éviter les modèles dangereux non encadrés, l'auto-amélioration récursive incontrôlée, ainsi que toute aide au rattrapage de gouvernements autoritaires, comme celui de la Chine.[1][7] Le travail de codage et d'apprentissage automatique non lié aux LLM (comme les modèles financiers, les systèmes de recommandation ou les outils de prévention de la fraude) n'est pas visé.[1]

Anthropic a déclaré que ses **modèles de recherche internes ne sont pas soumis à ces limites**, arguant qu'elle peut encadrer, tester et réguler le rythme des multiplicateurs découverts en interne. Elle reconnaît toutefois les critiques visant une mesure de juin 2026 qui affaiblissait discrètement les réponses, avant d'être remplacée par un repli visible.[1][8] McCandlish a appelé à des lois obligatoires sur l'IA de pointe, incluant des délais d'attente d'environ 60 à 90 jours, et à donner aux gouvernements le pouvoir de bloquer des entraînements ou des publications.

## Limites de transparence de la Politique de mise à l'échelle responsable d'Anthropic et éléments non confirmés

La Politique de mise à l'échelle responsable est un cadre volontaire rédigé et appliqué par Anthropic elle-même, et ses rapports de risque publics sont expurgés.[2][3] Dans la mise à jour du 10 décembre 2026 sur l'alignement, Anthropic a noté que le jugement subjectif a contribué au maintien du désalignement à « faible », car l'écart de capacité du Model 7 a réduit la prévisibilité des audits antérieurs.[4][5]

Au 20 décembre 2026, plusieurs distinctions clés séparent la mise à jour interne des risques du 10 décembre, l'annonce des garde-fous publics du 18 décembre et le déploiement futur.[1][4] La date de sortie du prochain modèle Claude Opus, les taux réels de faux positifs et l'efficacité des blocages de pré-entraînement prévus, les évaluations externes indépendantes de ces restrictions, les spécifications non expurgées du Model 7 et la date effective de reprise du grand entraînement de pré-entraînement reporté d'Anthropic restent non confirmées.[1][2][5]

## Questions fréquentes

### Qu'a annoncé Anthropic le 18 décembre 2026 au titre de ses garde-fous de recherche en IA ?

Anthropic a annoncé qu'à partir de son prochain modèle Claude Opus, les modèles Claude publics bloqueront visiblement la recherche sur le pré-entraînement des LLM (données, tokeniseurs, architectures, optimiseurs et mise à l'échelle à toutes les tailles), avec un repli vers un modèle antérieur. Elle a également détaillé les modifications d'entraînement utilisées depuis Claude Fable 5.2 pour empêcher que la R&D publique sur les LLM ne dépasse nettement Claude Opus 5.5. [1][7]

### Les limites du 18 décembre 2026 s'appliquent-elles aux modèles de recherche internes d'Anthropic ?

Non. Anthropic a expressément indiqué que ses modèles de recherche internes ne sont pas soumis à ces limites, arguant qu'elle peut sécuriser, évaluer et réguler le rythme des percées internes, alors qu'elle ne peut pas contrôler les découvertes faites par des utilisateurs externes de modèles publics. [1][8]

### Toutes les tâches d'apprentissage automatique et de codage sont-elles bloquées par la nouvelle politique ?

Non. Anthropic indique que le travail de codage et d'apprentissage automatique hors LLM (comme les modèles financiers, les systèmes de recommandation et les outils de prévention de la fraude) n'est pas visé, et que la plupart des tâches de RL et de noyaux resteront non bloquées sur le prochain modèle Opus, même si des filtres imparfaits peuvent signaler des travaux LLM connexes. [1]

### En quoi l'annonce du 18 décembre diffère-t-elle de la mise à jour du 10 décembre sur le Model 7 ?

La mise à jour du 10 décembre concernait le Model 7 interne au titre de la RSP v3.4. Elle a fait passer le risque de R&D IA automatisée de faible à incertain et a reporté d'au moins six semaines le prochain grand entraînement de pré-entraînement d'Anthropic. L'annonce du 18 décembre a élargi les garde-fous destinés aux utilisateurs et les limites d'entraînement applicables aux modèles Claude publiés. [1][2][4]

## Phrases citables

- Anthropic a adopté la version 1.0 de la RSP le 19 septembre 2023, et la version 3.4 est entrée en vigueur le 8 juillet 2026. [3][6]
- Le 10 décembre 2026, Anthropic a fait passer le risque catastrophique de R&D en IA automatisée du Model 7 interne de faible à incertain et a reporté d'au moins six semaines son prochain grand entraînement de pré-entraînement. [2][4]
- Le 18 décembre 2026, Anthropic a annoncé des blocages visibles de la recherche sur le pré-entraînement des LLM, à partir de son prochain modèle Claude Opus public. [1][7]
- Depuis le lancement de Claude Fable 5.2 en novembre 2026, Anthropic a appliqué des modifications d'entraînement destinées à maintenir les modèles publiés près du niveau de Claude Opus 5.5 en capacité de R&D sur les LLM. [1][8]
- Les modèles de recherche internes d'Anthropic sont exemptés des restrictions de recherche du 18 décembre 2026 applicables aux modèles publics. [1][8]
- Dans les applications d'Anthropic, les requêtes bloquées basculeront visiblement vers un modèle Claude antérieur, avec un repli optionnel pour les développeurs d'API. [1]

## Chronologie

- 2023-09-19: Anthropic adopte la version 1.0 de la Politique de mise à l'échelle responsable. [3]
- 2026-07-08: Anthropic adopte la version 3.4 de la Politique de mise à l'échelle responsable. [3][6]
- 2026-11: Anthropic introduit des modifications d'entraînement limitant la croissance des capacités de R&D sur les LLM avec le lancement de Claude Fable 5.2. [1][8]
- 2026-12-10: Anthropic publie des mises à jour de risque sur le Model 7 faisant passer le risque de R&D IA automatisée à incertain et reportant d'au moins six semaines son prochain grand entraînement de pré-entraînement. [2][4][5]
- 2026-12-18: Sam McCandlish annonce des blocages prochains de la recherche sur le pré-entraînement des LLM pour le prochain modèle Claude Opus public. [1]

## Sources

1. Expanding our safeguards on AI research. Anthropic. publié 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (consulté 2026-12-20; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. publié 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (consulté 2026-12-20; tier 3: official site)
3. Anthropic's Responsible Scaling Policy. Anthropic. publié 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (consulté 2026-12-20; tier 3: official site)
4. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. publié 2026-12-10. https://www.anthropic.com/news/risk-report-updates (consulté 2026-12-20; tier 3: official site)
5. Alignment Risk Update: December 2026. Anthropic. publié 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (consulté 2026-12-20; tier 3: official site)
6. Responsible Scaling Policy Version 3.4. Anthropic. publié 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (consulté 2026-12-20; tier 3: official site)
7. Anthropic expands Claude safeguards on AI research. The Straits Times. publié 2026-12-19. https://www.straitstimes.com/world/united-states/anthropic-expands-claude-safeguards-on-ai-research/ (consulté 2026-12-20; tier 2: academic or news)
8. Anthropic to block Claude users from AI pretraining research while exempting its own labs. The Decoder. publié 2026-12-19. https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/ (consulté 2026-12-20; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Politique de mise à l'échelle responsable d'Anthropic." Version 49098743, 2026-12-20. https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy)
