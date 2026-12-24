---
title: "GLM-5.4"
subtitle: "Modèle de codage multimodal à poids ouverts de Z.ai basé sur l'architecture Loop Transformer avec un contexte de 1 million de jetons"
canonical_url: https://mimirwiki.com/fr/wiki/glm-5-4
language: fr
page_class: entity
revision_sha256: 66e0c4296e51440c45dfd0d814b485510028c4023ecf98e8f5bf79d6ca8c124c
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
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

> Déjà disponible via Vercel AI Gateway (1er décembre 2026), AutoClaw (3 décembre) et Amazon Bedrock (4 décembre), GLM-5.4 a vu ses poids officiels et sa licence autonome GLM-5.4 License publiés sur Hugging Face (`zai-org/GLM-5.4`) le 23 décembre 2026. La licence autorise une utilisation commerciale gratuite, à l'exception des fournisseurs MaaS dont le chiffre d'affaires cumulé (titulaire et affiliés) dépasse 1 milliard de dollars sur toute période de 12 mois consécutifs, qui doivent au préalable valider l'examen de sécurité de Z.AI. SGLang répertorie 60 configurations vérifiées et 21 non vérifiées.

GLM-5.4 est un modèle phare multimodal dédié au codage et au raisonnement en plusieurs étapes, développé par Z.ai sur une architecture Loop Transformer (`glm_loop`). Il comporte 78 couches physiques de langage uniques exécutées sur 106 passages de couches par passe avant (`26 + 28×2 + 24`), et prend en charge une fenêtre de contexte de 1 million de jetons ainsi que jusqu'à 128K jetons en sortie.

**Aussi connu sous le nom de:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## Faits clés

- **Développeur et poids:** Z.ai ; poids ouverts sur Hugging Face le 23 déc. 2026 (au 2026-12-23) [8]
- **Nombre de couches en boucle:** 78 couches uniques / 106 passages (26+28×2+24) [10]
- **Échelle (SGLang):** ~744B cibles (~754B avec MTP), ~42B actifs [13]
- **Contexte et sortie:** 1M de jetons en entrée, 128K max en sortie (mxfp8/bf16) [10]
- **Condition de licence:** Examen de sécurité pour les fournisseurs MaaS > 1 Md $ / 12 mois [11]

## Informations de base

- **Développeur:** Z.ai [9]
- **Architecture:** Loop Transformer (glm_loop, 78 couches uniques / 106 passages) [10]
- **Échelle de l'architecture:** ~744B cibles (~754B incl. MTP), ~42B actifs [13]
- **Publication des poids:** 2026-12-23T11:21:22Z (Hugging Face) (au 2026-12-23) [8]
- **Licence:** GLM-5.4 License (mise à jour le 2026-12-23T15:32:13Z) [8]
- **Contexte / sortie max:** 1M de jetons (1 048 576) / 128K jetons [12]
- **Modalités d'entrée:** Vidéo, image, texte, fichier (sortie : texte) [12]
- **Lancement sur Bedrock:** 4 décembre 2026 (CRIS uniquement) [3]
- **Tarification Bedrock:** Mondial 1,40 $/4,40 $ ; États-Unis 1,54 $/4,84 $ par million [3]

## Architecture Loop Transformer et modalités de GLM-5.4

GLM-5.4 est le premier modèle de Z.ai conçu sur une architecture Loop Transformer (`model_type: "glm_loop"`, architecture `GlmLoopForConditionalGeneration`).[1][10] Dans le fichier `config.json`, le tronc textuel (`glm_loop_text`) présente `num_hidden_layers: 78`, comprenant **`loop_prelude_layers: 26`**, **`loop_layers: 28`** et **`loop_coda_layers: 24`** (`26 + 28 + 24 = 78` couches physiques uniques de décodeur, ce qui correspond aux 78 entrées dans `layer_types` et `mlp_layer_types`).[10] Avec **`loop_cycles: 2`**, les 28 couches intermédiaires s'exécutent deux fois par passe avant, ce qui génère **`26 + (28 × 2) + 24 = 106` exécutions de couches** dans l'ordre de traitement plutôt que 106 couches de poids distinctes.[10] Les valeurs clés de configuration incluent `dtype: "bfloat16"`, `hidden_size: 6144`, `num_attention_heads: 64`, `n_routed_experts: 256`, `num_experts_per_tok: 8`, `first_k_dense_replace: 3`, `loop_swa_window: 128`, `max_position_embeddings: 1048576` (1 million de jetons), `num_nextn_predict_layers: 1`, `vocab_size: 154880`, ainsi que des métadonnées de quantification `mxfp8` (`fmt: "e4m3"`, `scale_fmt: "ue8m0"`, `weight_block_size: [1, 32]`) ; l'encodeur de vision (`glm_loop_vision`) utilise `hidden_size: 1024`, `out_hidden_size: 6144` et `depth: 24`.[10]

Z.ai indique dans sa fiche de modèle et sa documentation que GLM-5.4 atteint des niveaux d'intelligence comparables aux **modèles de 2 à 3 billions (2T à 3T) de paramètres** ; il s'agit d'une affirmation du développeur sans vérification indépendante par des tiers.[9][12] La documentation de l'API de Z.ai répertorie les entrées de type vidéo, image, texte et fichier, une sortie textuelle, une longueur de contexte de 1 million de jetons, un maximum de 128K jetons en sortie, ainsi que des paramètres recommandés tels que `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` et `thinking.clear_thinking: false`.[12]

## Poids ouverts, auto-hébergement et licence de GLM-5.4

Le **23 décembre 2026**, Z.ai a publié les poids ouverts officiels de GLM-5.4 sur Hugging Face (`zai-org/GLM-5.4`), marquant la mise à disposition des poids d'un modèle déjà proposé via des API cloud plus tôt en décembre plutôt que le lancement d'un tout nouveau modèle.[7][8] L'API des commits du dépôt enregistre le commit initial (`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`) à **`2026-12-23T11:21:22.000Z`** et un commit `Update LICENSE` (`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`) à **`2026-12-23T15:32:13.000Z`**.[8] La fiche du modèle mentionne la prise en charge du déploiement local via **SGLang**, **vLLM**, **TokenSpeed** et **Transformers**.[9]

Le guide de déploiement de SGLang décrit GLM-5.4 comme un modèle multimodal à mélange d'experts (MoE) de type LoopLM comptant **environ 744 milliards de paramètres cibles** (**environ 754 milliards** en incluant le module NextN MTP à 1 couche situé à la couche physique 78), avec **environ 42 milliards de paramètres actifs physiques** (**environ 56 milliards** de paramètres actifs équivalents en calcul sur la passe étendue), une attention creuse à double banque MLA + DSA et un module MTP intégré.[13] Les images de conteneurs couvrent les architectures NVIDIA Blackwell et Hopper (`lmsysorg/sglang:glm-5.4`), AMD Instinct MI350X/MI355X (`lmsysorg/sglang-rocm:glm-5.4`), Google Cloud TPU7x (`lmsysorg/sglang-tpu:glm-5.4`) et les PPU T-HEAD Zhenwu M890/810E (`lmsysorg/sglang-ppu:glm-5.4`).[13] Les contextes actifs testés et rapportés par SGLang comprennent **991K** sur Blackwell en MXFP8, **1M** natif sur Blackwell en NVFP4, **environ 256K à 320K** sur 8x H200 en FP8, jusqu'à **964K** (cache KV `fp8_e4m3`) ou **578K** (pool KV `bfloat16`) sur un nœud unique Zhenwu M890 en MXFP4-FP8, **1M** (cache KV `bfloat16` de `1.80M`) sur deux nœuds M890 en FP8 PP3, et **100K à 120K** en entrée (cache KV `bfloat16` de `128K`) sur 16x Zhenwu 810E en W8A8 INT8.[13] Sur l'ensemble des **81 configurations (recipes) réparties sur 11 options matérielles**, SGLang en marque **60 comme vérifiées (Verified)** et **21 comme non vérifiées (Not Verified)** ; plus précisément, **les configurations `B200`, `GB200`, `H100`, `MI350X` et `MI355X` sont répertoriées comme non vérifiées**, de sorte que la prise en charge indiquée d'une image ne signifie pas que la vérification est achevée.[13]

La licence autonome **GLM-5.4 License** (`Copyright (c) 2026 Z.AI`, contact `glmlicense@z.ai`) accorde gratuitement les droits d'utiliser, copier, modifier, fusionner, publier, distribuer, accorder des sous-licences, vendre, déployer, affiner (fine-tune) et créer des œuvres dérivées, à condition que les mentions de droit d'auteur et d'autorisation soient conservées et que les lois applicables soient respectées (fourni « EN L'ÉTAT » ["AS IS"], sans garantie).[11] En vertu de la **Clause 2**, l'expression **« Modèle en tant que service » ("Model as a Service", MaaS)** désigne le fait de fournir à un tiers un accès à l'inférence ou à l'affinage du modèle de langage (par exemple via une API) lui permettant d'exercer un contrôle significatif sur les entrées, les paramètres ou les données d'entraînement, en excluant explicitement **(a)** les produits destinés aux utilisateurs finaux dont les capacités du modèle sont uniquement intégrées dans des fonctionnalités ou des environnements spécifiques, et **(b)** le simple relais de requêtes vers des modèles hébergés par des tiers.[11] Si le **titulaire de la licence ou l'un de ses affiliés** exploite une activité MaaS **et que le chiffre d'affaires cumulé du titulaire et de ses affiliés dépasse 1 milliard de dollars américains** (ou l'équivalent) sur **toute période de 12 mois consécutifs**, le titulaire **doit réussir l'examen de sécurité de Z.AI avant d'utiliser le Logiciel ou des œuvres dérivées à des fins commerciales**, la portée et la méthode de cet examen étant « raisonnablement déterminées par Z.AI ».[11]

## Disponibilité de GLM-5.4 sur Amazon Bedrock : disponibilité générale du 4 déc. contre guide du 18 déc.

Deux dates de publication distinctes d'AWS en décembre 2026 jalonnent le déploiement de GLM 5.4 sur Amazon Bedrock : AWS a annoncé la disponibilité générale pour les clients professionnels éligibles le **4 décembre 2026**, puis a publié son guide pratique d'implémentation couvrant la console, l'API Python et OpenCode le **18 décembre 2026**.[1][2][3]

Bedrock ne prend **pas** en charge l'inférence à la demande au sein d'une même région pour GLM 5.4. Les appelants doivent utiliser l'un des deux profils d'inférence inter-régions (cross-Region inference, CRIS) :[2][3]

| Profil d'inférence | ID du modèle | Portée du routage | Entrée / Sortie (par million de jetons) | Lecture / écriture du cache (30 min) |
| --- | --- | --- | --- | --- |
| CRIS mondial (Global CRIS) | `global.zai.glm-5.4` | Régions commerciales AWS prises en charge dans le monde entier | 1,40 $ / 4,40 $ | 0,26 $ / 1,75 $ [2][3] |
| CRIS géographique États-Unis (US geographic CRIS) | `us.zai.glm-5.4` | Limité aux régions AWS américaines prises en charge | 1,54 $ / 4,84 $ | 0,286 $ / 1,925 $ [2][3] |

Les fonctionnalités Bedrock prises en charge sur `bedrock-runtime` incluent la diffusion de réponses en continu (streaming), la mise en cache implicite et explicite des invites (API Responses et Chat Completions), les garde-fous (Guardrails), l'évaluation de modèles, la gestion des invites, les flux (Flows) et les agents (Agents).[3] L'accès est restreint aux clients éligibles ; AWS invite les équipes intéressées à contacter leur équipe chargée du compte.[3] Il convient de noter qu'au 24 décembre 2026, la fiche du modèle sur AWS Bedrock affichait encore sa note provisoire antérieure indiquant que la licence de GLM 5.3 s'appliquait jusqu'à la publication d'une licence GLM 5.4 sur Hugging Face, bien que Z.ai ait mis en ligne la licence autonome GLM-5.4 License sur Hugging Face le 23 décembre 2026.[3][11]

## Disponibilité de GLM-5.4 sur Z.ai, Vercel et les outils de codage

Avant les mises à disposition sur Bedrock et en poids ouverts, GLM-5.4 a été déployé sur Vercel AI Gateway le 1er décembre 2026 (`zai/glm-5.4`, avec une option de routage sans conservation des données [Zero Data Retention]), et lancé dans AutoClaw le 3 décembre 2026, où Z.ai a mis en avant l'entrée visuelle native permettant de lire des captures d'écran ou des rapports et de charger la documentation complète d'un projet dans sa fenêtre de contexte de 1 million de jetons.[5][7] Z.ai fournit également une documentation dédiée au codage agentique pour GLM-5.4 via ZCode.[6] AWS souligne des scénarios de codage étendus incluant la création de jeux, la production de vidéos ainsi que la conception de modèles 3D et mécaniques.[1]

## Éléments non confirmés concernant GLM-5.4

Au 24 décembre 2026, aucune vérification indépendante par des tiers de l'affirmation de Z.ai selon laquelle GLM-5.4 égale les modèles de 2 à 3 billions (2T à 3T) de paramètres, aucun banc d'essai indépendant sur le débit et le coût total en auto-hébergement, ni aucune mesure réelle de latence par région sur Bedrock ne sont disponibles.[2][3][9][12] Parmi les 81 configurations matérielles de SGLang, 21 demeurent **non vérifiées (Not Verified)** (couvrant `B200`, `GB200`, `H100`, `MI350X` et `MI355X`).[13] La licence GLM-5.4 License ne publie pas de critères d'évaluation concrets ni de délais pour l'examen de sécurité exigé par Z.AI auprès des opérateurs MaaS dépassant 1 milliard de dollars de chiffre d'affaires sur 12 mois, et la fiche du modèle d'AWS Bedrock n'avait pas encore mis à jour sa note provisoire relative à la licence GLM 5.3 à la suite de la publication sur Hugging Face le 23 décembre.[3][11]

## Questions fréquentes

### Quand les poids ouverts de GLM-5.4 ont-ils été publiés sur Hugging Face ?

Z.ai a enregistré le commit initial de GLM-5.4 sur Hugging Face (`zai-org/GLM-5.4`) le 23 décembre 2026 à 11:21:22 UTC et a mis à jour le fichier autonome LICENSE à 15:32:13 UTC. L'accès via API cloud sur Vercel AI Gateway (1er décembre) et Amazon Bedrock (4 décembre) a précédé la publication des poids ouverts. [1][7][8]

### Combien de couches GLM-5.4 possède-t-il réellement dans config.json ?

GLM-5.4 comporte 78 couches physiques uniques de décodeur (`loop_prelude_layers: 26`, `loop_layers: 28`, `loop_coda_layers: 24`). Comme les 28 couches intermédiaires s'exécutent deux fois (`loop_cycles: 2`), chaque passe avant exécute 106 passages de couches dans l'ordre de traitement (`26 + 28×2 + 24 = 106`). [10]

### Qui doit passer l'examen de sécurité de Z.AI au titre de la licence GLM-5.4 License ?

En vertu de la Clause 2, si un titulaire de licence ou l'un de ses affiliés exploite une activité de Modèle en tant que service (Model as a Service, MaaS) offrant à des tiers un contrôle significatif sur les entrées, les paramètres ou les données d'entraînement, et que le chiffre d'affaires cumulé du titulaire et de ses affiliés dépasse 1 milliard de dollars sur toute période de 12 mois consécutifs, il doit réussir l'examen de sécurité de Z.AI avant toute utilisation commerciale. Les produits destinés aux utilisateurs finaux avec fonctionnalités intégrées et le simple relais de requêtes en sont exclus. [11]

### Quelles configurations matérielles restent non vérifiées dans le guide GLM-5.4 de SGLang ?

Sur 81 configurations réparties sur 11 options matérielles, SGLang en répertorie 60 comme vérifiées (Verified) et 21 comme non vérifiées (Not Verified). Le groupe non vérifié couvre les configurations B200, GB200, H100, MI350X et MI355X. [13]

### En quoi les profils d'inférence mondial (Global) et américain (US) sur Bedrock diffèrent-ils ?

Le profil mondial (`global.zai.glm-5.4`) achemine les requêtes vers les régions commerciales AWS prises en charge dans le monde entier au tarif de 1,40 $/4,40 $ par million de jetons en entrée/sortie. Le profil américain (`us.zai.glm-5.4`) maintient l'inférence au sein des régions AWS américaines prises en charge au tarif de 1,54 $/4,84 $ par million de jetons. L'inférence à la demande au sein d'une seule région n'est pas prise en charge. [2][3]

### Pourquoi la fiche du modèle d'AWS Bedrock mentionne-t-elle encore la licence de GLM 5.3 ?

Au 24 décembre 2026, la fiche du modèle sur AWS Bedrock affichait toujours une mention provisoire antérieure indiquant que la licence de GLM 5.3 s'applique jusqu'à ce que la licence de GLM 5.4 apparaisse sur Hugging Face, bien que Z.ai ait publié la licence autonome GLM-5.4 License sur Hugging Face le 23 décembre 2026. [3][11]

## Phrases citables

- Z.ai a publié les poids ouverts officiels de GLM-5.4 sur Hugging Face (zai-org/GLM-5.4) le 23 décembre 2026 à 11:21:22 UTC et a mis à jour son fichier LICENSE à 15:32:13 UTC. [8]
- Le fichier config.json de GLM-5.4 définit 78 couches physiques uniques (26 prélude + 28 boucle + 24 coda) et loop_cycles à 2, ce qui entraîne 106 exécutions de couches par passe avant. [10]
- Z.ai affirme que GLM-5.4 atteint une intelligence comparable aux modèles de 2 à 3 billions (2T à 3T) de paramètres, bien qu'aucune vérification indépendante de cette affirmation ne soit citée. [9][12]
- SGLang caractérise GLM-5.4 comme ayant environ 744 milliards de paramètres cibles (environ 754 milliards en incluant le module NextN MTP à 1 couche) avec environ 42 milliards de paramètres actifs physiques, et répertorie 60 configurations vérifiées et 21 non vérifiées (non vérifiées : B200, GB200, H100, MI350X, MI355X). [13]
- En vertu de la Clause 2 de la licence GLM-5.4 License, les fournisseurs MaaS dont le chiffre d'affaires cumulé du titulaire et de ses affiliés dépasse 1 milliard de dollars sur toute période de 12 mois consécutifs doivent réussir l'examen de sécurité de Z.AI avant toute utilisation commerciale. [11]
- Amazon Bedrock a rendu GLM 5.4 généralement disponible pour les clients éligibles le 4 décembre 2026 strictement via les profils d'inférence inter-régions mondial (1,40 $/4,40 $ par million) et américain (1,54 $/4,84 $). [1][2][3]
- Au 24 décembre 2026, la fiche du modèle d'AWS Bedrock n'avait pas encore mis à jour sa note provisoire faisant référence à la licence GLM 5.3 malgré la publication de la licence sur Hugging Face le 23 décembre. [3][11]
- Plus tôt en décembre 2026, GLM-5.4 a été lancé sur Vercel AI Gateway (1er déc.) et dans AutoClaw (3 déc.). [5][7]

## Chronologie

- 2026-12-01: Vercel a annoncé la disponibilité de GLM 5.4 sur Vercel AI Gateway. [7]
- 2026-12-03: L'équipe AutoClaw de Z.ai a annoncé le déploiement de GLM-5.4 dans AutoClaw avec vision native et contexte de 1 million de jetons. [5]
- 2026-12-04: GLM 5.4 est devenu généralement disponible sur Amazon Bedrock (clients professionnels éligibles). [1][3]
- 2026-12-06: 9to5Amazon a résumé la tarification Bedrock (1,40 $/4,40 $ pour le profil mondial), la prise en charge des régions et les identifiants de modèles. [4]
- 2026-12-18: Le blog AWS Machine Learning a publié un guide d'implémentation distinguant les profils d'inférence inter-régions mondial et américain. [2]
- 2026-12-23: Z.ai a publié les poids officiels de GLM-5.4 (11:21:22 UTC) et mis à jour la licence autonome GLM-5.4 License (15:32:13 UTC) sur Hugging Face. [8][11]

## Sources

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). publié 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (consulté 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. publié 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (consulté 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. publié 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (consulté 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. publié 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (consulté 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publié 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (consulté 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (consulté 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. publié 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (consulté 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. publié 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (consulté 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. publié 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (consulté 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. publié 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (consulté 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. publié 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (consulté 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (consulté 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (consulté 2026-12-24; tier 3: official site)

## Citer cette page

Mimirwiki. "GLM-5.4." Version 66e0c429, 2026-12-24. https://mimirwiki.com/fr/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/fr/wiki/glm-5-4](https://mimirwiki.com/fr/wiki/glm-5-4)
