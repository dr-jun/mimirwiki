---
title: "Muse Glimmer 1.5"
subtitle: "Modèle multimodal à poids ouverts de 30 B sous licence Apache 2.0, conçu par Meta pour les flux de travail locaux d'agents et de programmation"
canonical_url: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
language: fr
page_class: entity
revision_sha256: 514e365710fbd9e951adaf5d349638a0c3089894b8046ebc3a3651b88f53e15c
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/fr/wiki/muse-glimmer-1-5](https://mimirwiki.com/fr/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta a publié Muse Glimmer 1.5 sur Hugging Face et dev.meta.ai en précision BF16 complète (59,6 Go), accompagné de points de contrôle quantifiés en 4 bits avec entraînement sensible à la quantification (GGUF, NVFP4, INT4), d'exports ExecuTorch, de drafters de décodage spéculatif DFlash-2 et du moteur d'inférence open source muse-inference. Il accepte les entrées textuelles, d'image et de vidéo, avec un effort de raisonnement réglable de low à xhigh. Avec un cache KV quantifié en 4 bits, il peut traiter une fenêtre de contexte d'un million de jetons dans 32 Go de RAM, mais ses vitesses réelles sur des machines grand public variées restent à confirmer par des tests indépendants plus larges.

Muse Glimmer 1.5 est un modèle de langage multimodal à poids ouverts, dense, de 30 milliards de paramètres, publié par Meta le 18 décembre 2026 sous licence Apache 2.0. Il est destiné à la programmation locale et aux flux de travail agentiques en plusieurs étapes sur du matériel grand public.

**Aussi connu sous le nom de:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## Faits clés

- **Date de publication:** 18 décembre 2026 [1]
- **Architecture et taille:** 30 B denses, multimodal (texte, image, vidéo) [1]
- **Licence:** Apache 2.0 (poids ouverts) [1]
- **Contexte et mémoire:** 1 M de jetons en environ 21,8 à 22,1 GiB (poids et cache KV en 4 bits) [1]
- **Environnements d'exécution locaux:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## Informations de base

- **Développeur:** Meta [1]
- **Date de publication:** 18 décembre 2026 [1]
- **Paramètres:** 30 milliards (dense) [1]
- **Modalités:** Entrées textuelles, d'image et de vidéo [8]
- **Licence:** Apache 2.0 [1]
- **Formats de quantification:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **Drafter spéculatif:** DFlash-2 (points de contrôle assistants) [8]

## Conception du modèle et périmètre de la publication

Présenté le 18 décembre 2026, Muse Glimmer 1.5 conserve l'architecture dense de 30 milliards de paramètres de Muse Glimmer 1.0, tout en améliorant nettement ses capacités de programmation, de raisonnement et d'exécution agentique en plusieurs étapes.[1][6] Il accepte nativement les entrées textuelles, d'image et de vidéo, prend en charge un effort de raisonnement réglable de `low` à `xhigh`, et reste compatible avec les scaffolds et les harnais de Muse Glimmer 1.0.[1][8]

Meta a publié les poids sous la licence permissive Apache 2.0 sur Hugging Face et `dev.meta.ai`, ainsi que `muse-inference`, un moteur d'inférence locale open source construit sur PyTorch, ExecuTorch et Helion.[1] Meta indique que le modèle a été évalué selon le cadre Meta Superintelligence Scaling Framework et qu'il a atteint les seuils de publication avant sa mise à disposition.[1]

## Formats de distribution et mémoire matérielle

Meta a publié huit dépôts dans la collection Muse Glimmer 1.5 afin que les développeurs puissent choisir le format correspondant à leur environnement d'exécution et à leur GPU.[8]

| Point de contrôle | Format | Taille (modèle + drafter DFlash-2) | Cas d'usage principal |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17,4 Go + 1,9 Go | `llama.cpp` sur Apple Silicon, processeurs, AMD/Intel, GPU antérieurs à Blackwell [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | Safetensors NVIDIA ModelOpt | 17,4 Go + 1,9 Go | `SGLang` / `vLLM` sur GPU NVIDIA Blackwell et plus récents [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | Safetensors INT4 compressés | 16,0 Go + 1,8 Go | Auteurs de moteurs et convertisseurs personnalisés (chargement direct standard non prévu) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | Export ExecuTorch | Selon la cible | Déploiement local avec `muse-inference` [8] |
| `Muse-Glimmer-1.5-30B` | Safetensors BF16 | 59,6 Go + 5,5 Go | Recherche en pleine précision et ajustement fin [2][8] |

Selon le tableau de quantification de Meta, les poids ainsi qu'un cache KV de 1 million de jetons en 4 bits occupent environ 22,1 GiB en INT4 (dégradation moyenne de 2,0 % sur 16 benchmarks) et 21,8 GiB en NVFP4 (dégradation de 1,3 %). Ces valeurs excluent environ 2,5 à 3,5 GiB de tampons de calcul et d'activation à l'exécution.[1] Meta indique que les GPU de 24 GiB permettent un contexte de 512 K, ou de 1 M en déportant l'encodeur de vision sur le CPU, tandis que 32 Go de RAM suffisent pour le contexte complet de 1 M.[1]

## Scores de benchmark publiés

Au réglage de raisonnement `xhigh`, Meta annonce des gains marqués par rapport à Muse Glimmer 1.0 (`high`) sur les évaluations agentiques, de programmation, multimodales et multilingues.[1][6]

| Benchmark | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (programmation) | 74,1 | 4,4 | 63,0 |
| Terminal-Bench 4.1-AA | 34,9 | 0,5 | 21,2 |
| FrontierCode-AA 2.0 | 26,2 | 1,3 | 16,1 |
| AutomationBench-AA | 65,0 | 6,8 | 57,9 |
| Agents' Last Exam v1.1 | 39,7 | 13,2 | 28,9 |
| AA-Briefcase v1.1 (Elo) | 1 547 | 480 | 1 485 |
| OSWorld v2.1 (multimodal) | 32,1 | 1,9 | 17,2 |
| VideoMME v2 | 66,0 | 52,3 | 62,8 |

La note méthodologique de Meta précise que les modèles tiers ont été évalués avec des réglages communs, non optimisés pour chaque fournisseur. Les scores peuvent donc ne pas refléter les performances optimisées par chaque fournisseur.[7] Sur l'Intelligence Index publié par Artificial Analysis, le billet de Meta cite les scores de la version v5.0.2 (34 pour 88,65 M de jetons de sortie), tandis que TestingCatalog rapporte un score de 31 sur la version v5.1 selon Artificial Analysis.[1][6]

## Débits annoncés et limites non vérifiées

Meta a publié des courbes de débit de préremplissage (prefill) et de décodage sur NVIDIA RTX 5090 (NVFP4 et INT4), A100, AMD MI300X et Apple M5 Max. Elles montrent que la RTX 5090 (NVFP4) atteint 258,6 jetons/s en décodage pour 128 jetons d'entrée, et 12,9 K jetons/s en préremplissage pour 2 K jetons d'entrée.[1] Cependant, le fichier `GETTING_STARTED.md` de Meta prévient que la prise en charge par les moteurs d'inférence en amont est encore en cours, via des pull requests en brouillon. Les utilisateurs ne doivent donc pas s'attendre à des vitesses optimales tant que ces modifications ne sont pas fusionnées.[8]

La vitesse réelle, l'occupation mémoire soutenue et la fiabilité de l'utilisation d'outils sur des ordinateurs portables grand public variés, des GPU plus anciens et des configurations exclusivement CPU restent non vérifiées en dehors des benchmarks publiés par Meta.

## Questions fréquentes

### Quelle licence utilise Muse Glimmer 1.5 ?

Meta a publié Muse Glimmer 1.5 sous la licence Apache 2.0 pour les poids ouverts. [1][6]

### Quel point de contrôle Hugging Face les utilisateurs grand public doivent-ils choisir ?

Meta recommande Muse-Glimmer-1.5-30B-GGUF (17,4 Go + 1,9 Go avec le drafter inclus) pour `llama.cpp` sur Apple Silicon, les processeurs, AMD/Intel et les GPU antérieurs à Blackwell, et NVFP4 pour SGLang ou vLLM sur les GPU NVIDIA Blackwell et plus récents. Le point de contrôle INT4 est destiné aux auteurs de moteurs et aux convertisseurs personnalisés. [3][4][5][8]

### Quelle quantité de mémoire faut-il pour un contexte d'un million de jetons ?

Avec un cache KV quantifié en 4 bits, les poids et un cache KV de 1 M occupent environ 21,8 GiB (NVFP4) à 22,1 GiB (INT4), hors environ 2,5 à 3,5 GiB de tampons d'exécution. Meta indique que 32 Go de RAM suffisent pour un contexte de 1 M, tandis que les GPU de 24 GiB permettent un contexte de 512 K, ou de 1 M en déportant l'encodeur de vision sur le CPU. [1]

### Des benchmarks matériels indépendants sont-ils déjà disponibles ?

Pas encore dans ces sources publiées le jour de la sortie. Meta indique aussi que l'intégration dans les moteurs en amont est toujours en cours et que les vitesses pourraient s'améliorer une fois ces changements intégrés. [8]

## Phrases citables

- Le 18 décembre 2026, Meta a publié Muse Glimmer 1.5, un modèle multimodal dense de 30 milliards de paramètres (texte, image, vidéo) sous licence Apache 2.0. [1][8]
- Meta distribue cinq variantes principales : BF16 (59,6 Go), GGUF Q4_K (17,4 Go), NVFP4 (17,4 Go), INT4 compressé (16,0 Go) et ExecuTorch, associées aux drafters de décodage spéculatif DFlash-2. [2][3][4][5][8]
- Avec un cache KV quantifié en 4 bits, les poids et un contexte de 1 M occupent environ 21,8 GiB (NVFP4, dégradation de 1,3 %) ou 22,1 GiB (INT4, dégradation de 2,0 %), hors environ 2,5 à 3,5 GiB de tampons d'exécution. [1]
- Au réglage de raisonnement xhigh, Meta annonce DeepSWE v1.1 à 74,1, Terminal-Bench 4.1-AA à 34,9 et AutomationBench-AA à 65,0. [1]
- La note méthodologique de Meta indique que les bases tierces ont été évaluées avec des réglages communs, non optimisés pour chaque fournisseur. [7]
- Meta prévient dans GETTING_STARTED.md que la prise en charge par les moteurs en amont est encore en cours et qu'il ne faut pas attendre de vitesses optimales pour l'instant. [8]

## Chronologie

- 2026-12-04: Meta a utilisé les scores de l'Artificial Analysis Intelligence Index v5.0.2 dans le graphique comparatif de sa publication. [7]
- 2026-12-18: Meta a publié les poids de Muse Glimmer 1.5 (BF16, GGUF, NVFP4, INT4, ExecuTorch), les drafters DFlash-2 et muse-inference, sous licence Apache 2.0. [1][2][8]

## Sources

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. publié 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (consulté 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). publié 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (consulté 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). publié 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (consulté 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). publié 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (consulté 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). publié 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (consulté 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. publié 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (consulté 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (consulté 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). publié 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (consulté 2026-12-19; tier 3: official site)

## Citer cette page

Mimirwiki. "Muse Glimmer 1.5." Version 514e3657, 2026-12-19. https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/fr/wiki/muse-glimmer-1-5](https://mimirwiki.com/fr/wiki/muse-glimmer-1-5)
