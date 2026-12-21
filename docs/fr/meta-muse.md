---
title: "Meta Muse"
subtitle: "Écosystème d'agents IA personnels de Meta comprenant les applications Muse, l'API Realtime Voice et les modèles Glimmer 1.5"
canonical_url: https://mimirwiki.com/fr/wiki/meta-muse
language: fr
page_class: entity
revision_sha256: c2ae6e61e5ccb9aa3cde41c0d20047ecda12f5a63382d76d6725e6fad26f6294
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/fr/wiki/meta-muse.md
  txt: https://mimirwiki.com/fr/wiki/meta-muse.txt
  json: https://mimirwiki.com/fr/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/fr/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/fr/wiki/meta-muse](https://mimirwiki.com/fr/wiki/meta-muse)

# Meta Muse

> Meta Muse a débuté en septembre 2026 comme agent IA personnel propulsé par Muse Spark. Il s'est ensuite étendu au Royaume-Uni (23 novembre) et à l'Union européenne (7 décembre, 18 ans et plus). Le 17 décembre 2026, Meta a publié l'API vocale speech-to-speech Muse Realtime Voice, qui prend en charge 11 langues dont le coréen, plus de 200 voix prédéfinies et une tarification de 0,02 $ par minute de session. Le même mois, Meta a publié les poids Muse Glimmer 1.5 30B sous licence Apache 2.0, suivis des quantifications GGUF sur 2 et 3 bits de Magnitude.

Meta Muse est un écosystème d'agents IA personnels et une famille de modèles présentés par Meta le 8 septembre 2026. Ces agents exécutent les tâches approuvées par l'utilisateur dans des ordinateurs virtuels cloud isolés. En décembre 2026, Meta a étendu Muse à l'Union européenne, lancé l'API Muse Realtime Voice et publié le modèle Muse Glimmer 1.5 30B à poids ouverts.

**Aussi connu sous le nom de:** Muse, Muse Realtime Voice, 메타 뮤즈

## Faits clés

- **Lancement initial:** 2026-09-08 (États-Unis) ; Royaume-Uni 2026-11-23 ; UE 2026-12-07 [6]
- **API Realtime Voice:** Lancée le 2026-12-17 (0,02 $ par minute de session) (au 2026-12-21) [12]
- **Langues vocales / voix prédéfinies:** 11 langues dont le coréen ; plus de 200 voix [13]
- **Modèle à poids ouverts:** Muse Glimmer 1.5 30B (Apache 2.0, décembre 2026) [17]
- **GGUF local (Magnitude):** IQ3_XXS 11,29 Go / IQ2_XXS 8,63 Go [19]

## Informations de base

- **Développeur:** Meta (Meta Superintelligence Labs) [6]
- **Lancement initial:** 8 septembre 2026 (États-Unis) [1]
- **Déploiements:** Royaume-Uni (23 novembre 2026), UE (7 décembre 2026, 18 ans et plus) [6]
- **API Realtime Voice:** 17 décembre 2026 (WebSocket S2S) [12]
- **Tarification vocale:** 0,02 $ par minute (temps réel, à la seconde) [14]
- **Langues vocales:** 11 (EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS) [13]
- **Version à poids ouverts:** Muse Glimmer 1.5 30B (29,6 B paramètres denses, contexte de plus de 1 M de jetons) [17]
- **Intégration commerce de détail:** Walmart Agent Gateway (24 novembre 2026), Gopuff [5]

## Lancement de l'agent personnel Meta Muse et expansion mondiale

Meta a présenté **Muse** le 8 septembre 2026 comme agent IA personnel fonctionnant dans un ordinateur virtuel cloud isolé par utilisateur. Il exécute des tâches approuvées à travers les applications et sites web connectés, sans exposer les mots de passe ou les numéros de carte bancaire en clair.[1][7][9] Il s'est étendu au Royaume-Uni le 23 novembre et a intégré les achats du Black Friday via l'Agent Gateway de Walmart ainsi que Gopuff le 24 novembre. Il a été lancé dans l'**Union européenne le 7 décembre 2026**, pour les adultes âgés de 18 ans et plus, sur iOS, Android, `muse.ai` et WhatsApp. Meta indique que les conversations Muse et les données des machines virtuelles ne sont pas partagées avec ses systèmes publicitaires.[2][3][5][6][10][11]

## API Muse Realtime Voice (17 décembre 2026)

Le **17 décembre 2026**, Meta a présenté **Muse Realtime Voice**, un modèle speech-to-speech en WebSocket intégré à l'API Meta Model. Il prend en charge la délégation asynchrone de tâches à des agents backend, côté client ou côté serveur, pendant que la conversation se poursuit.[12][13] Il prend en charge **11 langues validées** (anglais, français, allemand, espagnol, portugais, italien, mandarin, japonais, **coréen**, hindi et malais), **plus de 200 voix prédéfinies**, une persona et un réglage des pauses configurables, ainsi que les guides d'intégration officiels LiveKit et Pipecat.[12][13][15]

Dans le mode Standard de l'API Meta Model (sans entraînement sur les contenus utilisateur), le temps de session coûte **0,02 $ par minute**. Ce montant est facturé à la seconde, silences inclus. Les jetons du modèle texte délégué côté serveur et les recherches web sont facturés séparément.[13][14] À titre de comparaison, la documentation tarifaire indique Muse Image 2 à 0,01 $ par image. Elle précise aussi que le **mode Contributor** (qui permet à Meta d'entraîner ses modèles sur les prompts, le code et le contexte) n'est disponible qu'avec un abonnement Muse Code.[14]

## Muse Glimmer 1.5 30B et quantifications GGUF de Magnitude

Meta Superintelligence Labs a publié **[Muse Glimmer 1.5 30B](https://mimirwiki.com/fr/wiki/muse-glimmer-1-5)** en décembre 2026, sous licence Apache 2.0. Il s'agit d'un transformeur causal dense de 29,6 B paramètres à 52 couches, avec une attention à porte alternant un motif 3:1 de couches locales et globales, un GQA 16:1 (32 têtes Q / 2 têtes KV), un contexte de plus de 1 M de jetons et la prise en charge native des images et des vidéos.[17] Il s'inscrit aux côtés de versions multimodales apparentées, comme [Muse Video 2](https://mimirwiki.com/fr/wiki/muse-video-2).

Le développeur indépendant **Magnitude** a publié des quantifications GGUF Block-GPTQ et QAD à échelle seule avec enseignant BF16, à partir des poids BF16 de Meta (59,2 Go). Il a également publié le drafter de décodage spéculatif DFlash-2 de Meta (`1.88 GB`) et le projecteur de vision ViT-G/14 (`1.66 GB`). Ces fichiers servent des points d'accès locaux compatibles OpenAI et Anthropic sur le port `10100` :[19]

| Variante | Taille | KL forward vs. BF16 | Accord Top-1 | EAR |
| --- | --- | --- | --- | --- |
| BF16 original | 59,2 Go | 0 | 100 % | 100 % |
| Meta `Q4_K` (référence QAT) | 15,69 Go | 0,09468 | 90,26 % | 90,78 % |
| Magnitude `IQ3_XXS` (3 bits) | 11,29 Go | 0,06468 | 92,48 % | 92,71 % |
| Magnitude `IQ2_XXS` (2 bits) | 8,63 Go | 0,13810 | 88,45 % | 88,51 % |

## Éléments non confirmés au 21 décembre 2026 pour Meta Muse

Au 21 décembre 2026, les évaluations indépendantes par des tiers de la qualité conversationnelle et de la latence de Muse Realtime Voice en coréen restent indisponibles. Il en va de même pour les benchmarks indépendants vérifiant les métriques d'accord auto-déclarées des GGUF de Magnitude.[12][19] Les volumes de transactions commerciales de l'intégration Walmart, le quota exact d'abonnements payants dans l'UE et tout calendrier de déploiement en Corée du Sud pour l'agent Muse grand public restent également non confirmés.[3][6][10]

## Questions fréquentes

### Qu'est-ce que Muse Realtime Voice et combien coûte-t-il ?

Lancée le 17 décembre 2026, Muse Realtime Voice est l'API WebSocket speech-to-speech de Meta. Elle prend en charge 11 langues (dont le coréen), plus de 200 voix prédéfinies et la délégation asynchrone de tâches. Le mode Standard coûte 0,02 $ par minute de session connectée (silences inclus), facturée à la seconde. Les appels de modèles délégués sont facturés séparément. [12][13][14]

### Le coréen est-il pris en charge par Muse Realtime Voice ?

Oui. L'article de lancement officiel de Meta et la documentation de l'API Model listent le coréen parmi les 11 langues validées, aux côtés de l'anglais, du français, de l'allemand, de l'espagnol, du portugais, de l'italien, du mandarin, du japonais, de l'hindi et du malais. [12][13]

### Où le mode Contributor est-il disponible sur la plateforme de Meta ?

La documentation tarifaire de Meta précise que le mode Contributor (qui permet d'entraîner les futurs modèles de Meta sur les contenus utilisateur) n'est disponible qu'avec un abonnement Muse Code. [14]

### Comment les versions GGUF de Muse Glimmer 1.5 de Magnitude se comparent-elles au Q4_K de Meta ?

Selon la fiche modèle de Magnitude, IQ3_XXS (11,29 Go) est inférieur de 28 % à Meta Q4_K (15,69 Go). Il affiche une KL forward de 0,06468 et un accord Top-1 de 92,48 % avec BF16, contre 0,09468 et 90,26 % pour Meta Q4_K. IQ2_XXS pèse 8,63 Go pour un accord Top-1 de 88,45 %. Ces métriques sont auto-déclarées. [19]

## Phrases citables

- Meta a lancé Muse aux États-Unis le 8 septembre 2026, au Royaume-Uni le 23 novembre et dans l'UE (18 ans et plus) le 7 décembre 2026. [1][2][6][10]
- Le 17 décembre 2026, Meta a publié l'API speech-to-speech Muse Realtime Voice, avec 11 langues dont le coréen et plus de 200 voix prédéfinies. [12][13]
- Muse Realtime Voice coûte 0,02 $ par minute de session connectée (silences inclus), les appels délégués côté serveur étant facturés séparément. [13][14]
- La documentation tarifaire de Meta indique que le mode Contributor n'est disponible qu'avec un abonnement Muse Code. [14]
- Muse Glimmer 1.5 30B est un transformeur causal dense de 29,6 B paramètres sous licence Apache 2.0, avec 52 couches, un GQA 16:1, un contexte de plus de 1 M de jetons et la prise en charge native de la vision et de la vidéo. [17]
- Le README de Magnitude indique IQ3_XXS (11,29 Go, 92,48 % Top-1) et IQ2_XXS (8,63 Go, 88,45 % Top-1), aux côtés des fichiers DFlash-2 (1,88 Go) et ViT-G/14 (1,66 Go). [19]
- Au 21 décembre 2026, les évaluations indépendantes de la qualité vocale en coréen de Muse Realtime Voice et les vérifications indépendantes des métriques GGUF de Magnitude restent indisponibles. [12][19]

## Chronologie

- 2026-09-08: Meta présente Muse comme agent IA personnel aux États-Unis. [1][7]
- 2026-11-23: Meta déploie Muse au Royaume-Uni. [2]
- 2026-11-24: Walmart annonce l'intégration des achats du Black Friday via Walmart Agent Gateway. [3][4]
- 2026-12-07: Meta lance Muse dans l'Union européenne pour les adultes âgés de 18 ans et plus. [6][10]
- 2026-12-17: Meta présente l'API speech-to-speech Muse Realtime Voice (0,02 $/min, 11 langues dont le coréen). [12][13][14]

## Sources

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. publié 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (consulté 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. publié 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (consulté 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. publié 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (consulté 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. publié 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (consulté 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. publié 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (consulté 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. publié 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (consulté 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). publié 2026-09-08. https://muse.ai/blog/how-we-designed-muse (consulté 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. publié 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (consulté 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). publié 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (consulté 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). publié 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (consulté 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. publié 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (consulté 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. publié 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (consulté 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (consulté 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (consulté 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (consulté 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (consulté 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (consulté 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (consulté 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (consulté 2026-12-21; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Meta Muse." Version c2ae6e61, 2026-12-21. https://mimirwiki.com/fr/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/fr/wiki/meta-muse](https://mimirwiki.com/fr/wiki/meta-muse)
