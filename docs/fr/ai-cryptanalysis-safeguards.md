---
title: "Garde-fous de cryptanalyse pour l'IA"
subtitle: "Règles empêchant Claude, ChatGPT et Gemini d'aider à casser les systèmes de chiffrement couramment utilisés"
canonical_url: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
language: fr
page_class: concept
revision_sha256: e5ec4ab51f37a57ddfcef0a2b46fcff7dee3709aaacbccbbb38c333a7d286422
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards.md
  txt: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards.txt
  json: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards.json
  jsonld: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
  ko: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
  ja: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
  zh: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
  es: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
  de: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
  pt: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
  ru: https://mimirwiki.com/ru/wiki/ai-cryptanalysis-safeguards
  it: https://mimirwiki.com/it/wiki/ai-cryptanalysis-safeguards
  hi: https://mimirwiki.com/hi/wiki/ai-cryptanalysis-safeguards
  ar: https://mimirwiki.com/ar/wiki/ai-cryptanalysis-safeguards
---

> Canonical page: [https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards)

# Garde-fous de cryptanalyse pour l'IA

> En décembre 2026, Anthropic (8 décembre), OpenAI (17 décembre) et Google (27 décembre) ont chacun restreint la capacité de leurs modèles d'IA à aider à mener de nouvelles attaques contre les systèmes de chiffrement couramment utilisés ou contre les problèmes mathématiques sous-jacents. Ces garde-fous ont suivi la révélation que des modèles non publiés avaient permis de déceler des failles dans certains dispositifs cryptographiques existants, bien que les agences gouvernementales et les entreprises aient affirmé que ces découvertes ne représentaient aucune menace immédiate pour le public.

Les garde-fous de cryptanalyse pour l'IA sont des règles d'utilisation et des filtres automatisés qu'Anthropic, OpenAI et Google ont instaurés en décembre 2026 afin que leurs modèles d'IA n'aident personne à trouver de nouveaux moyens de casser le chiffrement protégeant les services bancaires, les messageries et d'autres systèmes en ligne. La cryptanalyse est l'étude des méthodes permettant de casser un chiffrement sans disposer de la clé. Ces règles interdisent ce type de requête, tandis que les filtres la bloquent ou la redirigent vers un modèle antérieur. L'apprentissage et l'utilisation de la cryptographie restent autorisés.

**Aussi connu sous le nom de:** garde-fous de cryptanalyse, restrictions de cryptographie pour l'IA, garde-fous de cryptanalyse de Gemini, garde-fous de cryptanalyse de Claude

## Faits clés

- **Anthropic:** En vigueur depuis le 8 décembre 2026 ; moins de 0,006 % des sessions Claude Opus concernées (estimation de l'entreprise) (au 2026-12-08) [2]
- **OpenAI:** Interdiction dans les règles d'utilisation en vigueur depuis le 17 décembre 2026 (au 2026-12-17) [5]
- **Google:** Déploiement amorcé le 27 décembre 2026 sur Gemini 4 Carbon et Gemini 4 Neon (au 2026-12-27) [1]
- **Passage des entreprises au chiffrement post-quantique:** Premier semestre 2027 (Anthropic et OpenAI) [7]
- **Lettre ouverte demandant un accès pour les chercheurs:** 338 signatures (22 décembre 2026) (au 2026-12-22) [12]

## Informations de base

- **Type:** Règles d'utilisation et filtres automatisés pour modèles d'IA [2]
- **Date d'entrée en vigueur (Anthropic):** 2026-12-08 (élargissement le 2026-12-21) [2]
- **Date d'entrée en vigueur (OpenAI):** 2026-12-17 (programme pilote annoncé le 2026-12-21) [5]
- **Date d'entrée en vigueur (Google):** 2026-12-27 (déploiement initial) [1]
- **Événement contextuel clé:** Avis des agences américaines du 2 déc. ; déclaration Anthropic-OpenAI du 5 déc. [7]
- **Limite de portée:** S'applique uniquement aux clients des trois entreprises [12]
- **Lettre des chercheurs:** 338 signatures au 22 décembre 2026 [12]

## Garde-fous de cryptanalyse pour l'IA instaurés par Anthropic, OpenAI et Google

[Anthropic](https://mimirwiki.com/fr/wiki/anthropic), [OpenAI](https://mimirwiki.com/fr/wiki/openai) et Google ont instauré des garde-fous de cryptanalyse pour l'IA dans cet ordre au cours du mois de décembre 2026.[1][2][5] Le tableau suivant compare les mesures publiées par chaque entreprise.[1][2][5]

| Entreprise | Début | Modèles | Ce qui est interdit | Effet attendu selon l'entreprise |
| --- | --- | --- | --- | --- |
| Anthropic | 2026-12-08 [2] | Claude Opus 5.5, Fable 5.2 et Mythos 5.2 [2] | Mettre au point des moyens nouveaux ou améliorés de casser un chiffrement couramment utilisé, y compris des schémas plus anciens, ou de résoudre les problèmes mathématiques sur lesquels il repose [3] | Moins de 0,006 % des sessions Opus [2] |
| OpenAI | 2026-12-17 [5] | Tous les modèles soumis à ses politiques d'utilisation (Usage Policies) [5] | Développer ou améliorer des attaques contre un chiffrement couramment utilisé, y compris des travaux mathématiques faisant progresser directement et sensiblement une telle attaque [5] | Aucun chiffre dans la politique [5] |
| Google | 2026-12-27 [1] | Gemini 4 Carbon et [Gemini 4 Neon](https://mimirwiki.com/fr/wiki/gemini-4-neon) dans un premier temps [1] | Casser un chiffrement couramment utilisé, affaiblir les problèmes mathématiques difficiles sous-jacents, ou mener des travaux en théorie de la complexité susceptibles d'affecter le chiffrement [1] | Un nombre limité de requêtes très spécifiques [1] |

Anthropic a durci ses filtres le 21 décembre 2026 avec [Claude Opus 5.6 et Sonnet 5.6](https://mimirwiki.com/fr/wiki/claude-5-6). Ceux-ci réagissent à la plupart des recherches en cryptographie, théorie des nombres, théorie de la complexité et algorithmes quantiques, ainsi qu'à certains travaux en géométrie algébrique et en combinatoire, et redirigent ces requêtes vers Opus 5.5 ou Sonnet 5.5.[4] Anthropic a également restreint ces travaux en interne à une petite équipe chargée de tester et de corriger les systèmes de chiffrement à des fins défensives.[4] Google a indiqué qu'elle mettrait à jour sa politique d'utilisation interdite de l'IA générative (Generative AI Prohibited Use Policy) afin d'énoncer plus clairement cette interdiction.[1]

Ces garde-fous ne concernent que les clients de ces trois entreprises. Ils ne s'appliquent ni aux modèles d'autres fournisseurs ni aux modèles à poids ouverts (open-weight) exécutés par des utilisateurs sur leurs propres serveurs.[12]

## Ce que les utilisateurs peuvent encore faire dans le cadre des garde-fous de cryptanalyse pour l'IA

Dans le cadre des garde-fous de cryptanalyse pour l'IA, les trois entreprises autorisent toujours l'apprentissage et l'utilisation du chiffrement.[1][3][5]

- **Anthropic :** Autorise l'apprentissage, l'enseignement, l'explication de recherches publiques, l'utilisation et l'implémentation de la cryptographie, la conception de nouveaux schémas cryptographiques et les travaux mathématiques sans lien avec des attaques.[3]
- **OpenAI :** Autorise l'explication de recherches publiques, l'utilisation de la cryptographie, la conception de nouveaux schémas cryptographiques et la recherche mathématique non liée à des attaques contre des systèmes couramment utilisés.[5]
- **Google :** Indique que les utilisateurs peuvent toujours porter du code vers la [cryptographie post-quantique](https://mimirwiki.com/fr/wiki/post-quantum-cryptography) (un nouveau chiffrement conçu pour résister aux ordinateurs quantiques), sécuriser des logiciels à l'aide de bibliothèques cryptographiques, mener des audits de sécurité, étudier la cryptographie académique et rédiger ou vérifier des démonstrations mathématiques.[1]

Les filtres peuvent également bloquer des travaux légitimes. Google a précisé que des refus injustifiés pouvaient survenir occasionnellement et qu'elle affinait ses filtres.[1] Anthropic a signalé que ses filtres étaient susceptibles de bloquer la conception de nouveaux systèmes de chiffrement ainsi que des recherches mathématiques qui s'y recoupent, notamment en théorie des nombres.[2]

## Pourquoi les garde-fous de cryptanalyse pour l'IA ont été instaurés en décembre 2026

Le 2 décembre 2026, le Bureau du directeur national de la cybersécurité des États-Unis (Office of the National Cyber Director, ONCD), l'Agence de sécurité nationale (National Security Agency, NSA) et l'Agence de cybersécurité et de sécurité des infrastructures (Cybersecurity and Infrastructure Security Agency, CISA) ont publié une déclaration commune indiquant que des entreprises américaines d'IA avaient signalé des découvertes touchant certains systèmes cryptographiques actuellement utilisés.[8] Les agences ont estimé que ces avancées récentes de l'IA ne représentaient pas une « menace immédiate et généralisée » pour cette cryptographie, tout en appelant l'industrie et les administrations à moderniser rapidement leurs infrastructures numériques.[8]

Trois jours plus tard, le 5 décembre 2026, Anthropic et OpenAI ont publié une déclaration commune rapportant que des chercheurs des deux entreprises, lors de tests sur des modèles non publiés, avaient découvert séparément des faiblesses dans certains mécanismes cryptographiques protégeant Internet.[7] Selon les deux entreprises, ces faiblesses résident dans les mathématiques sous-jacentes et ont toujours existé. Elles ont précisé que ces vulnérabilités n'affectaient pas les normes post-quantiques de l'Institut national des normes et de la technologie (National Institute of Standards and Technology, NIST) et ne constituaient pas une menace immédiate pour le public.[7] Ni les entreprises ni les agences n'ont nommé les systèmes de chiffrement concernés.[8][12] Les deux entreprises ont annoncé qu'elles feraient migrer leurs propres systèmes vers la [cryptographie post-quantique](https://mimirwiki.com/fr/wiki/post-quantum-cryptography) d'ici le premier semestre 2027.[7]

## Examen gouvernemental et calendrier post-quantique du NIST

Le 3 décembre 2026, le NIST a déclaré conserver toute sa confiance dans ses normes de cryptographie post-quantique et prévoir la publication d'un calendrier accéléré pour l'abandon progressif des anciens systèmes de chiffrement vulnérables aux ordinateurs quantiques.[9]

Par ailleurs, The Next Web a résumé une dépêche de Reuters du 6 décembre 2026, fondée sur deux sources anonymes, selon laquelle la NSA étudiait des propositions visant à exiger des habilitations de sécurité gouvernementales pour les travaux sensibles du secteur de l'IA en cryptographie, à limiter la mesure dans laquelle les utilisateurs commerciaux d'IA peuvent sonder les systèmes de chiffrement à la recherche de failles, et à accorder à l'agence un droit de regard prioritaire sur les découvertes majeures.[10] Reuters a souligné ne pas pouvoir déterminer si ces propositions deviendraient des règles gouvernementales officielles ni comment elles seraient appliquées.[10]

## Réactions des chercheurs en cryptographie et des entreprises

Le 11 décembre 2026, des chercheurs en cryptographie ont publié une lettre ouverte demandant à Anthropic et OpenAI d'accorder un accès à leurs modèles de pointe sous réserve de garde-fous ciblés contre les abus.[11] La lettre faisait valoir que les défenseurs doivent eux aussi détecter et corriger les failles avant les attaquants, et que, puisque des adversaires peuvent recourir à d'autres modèles, des restrictions générales imposées aux défenseurs risquent de donner l'avantage aux attaquants.[11] Au 22 décembre 2026, 338 personnes avaient signé à titre personnel (207 universitaires, 71 professionnels de l'industrie et 60 étudiants ou chercheurs postdoctoraux), parmi lesquelles Martin Hellman, co-inventeur de la cryptographie à clé publique, ainsi que Joan Daemen et Vincent Rijmen, concepteurs de la norme AES.[12]

Le 21 décembre 2026, le conseil d'administration de l'Association internationale pour la recherche cryptologique (International Association for Cryptologic Research, IACR) s'est opposé à une supervision gouvernementale et à l'obligation d'habilitations de sécurité pour la recherche indépendante, appelant plutôt à un large accès pour les chercheurs et à une procédure de recours en cas de blocage de travaux légitimes.[12] Le même jour, Anthropic a expliqué débuter par des filtres stricts car une seule tentative réussie de contournement pourrait compromettre la confidentialité sur l'ensemble d'Internet, tout en prévoyant de les assouplir ultérieurement.[4] OpenAI, lors de l'annonce de [GPT-6.2 Cyber](https://mimirwiki.com/fr/wiki/gpt-6-cyber), a indiqué prévoir un programme pilote baptisé Daybreak for Cryptography afin d'élargir progressivement l'accès des chercheurs, sans préciser de date de lancement.[6][12]

## Questions fréquentes

### Que sont les garde-fous de cryptanalyse pour l'IA ?

Les garde-fous de cryptanalyse pour l'IA sont des règles d'utilisation et des filtres automatisés instaurés par Anthropic, OpenAI et Google en décembre 2026. Ils empêchent les modèles d'IA de ces entreprises d'aider à trouver de nouveaux moyens de casser les systèmes de chiffrement couramment utilisés ou de résoudre les problèmes mathématiques sous-jacents. [1][2][5]

### ChatGPT, Claude ou Gemini répondent-ils encore aux questions sur la cryptographie ?

Oui. ChatGPT, Claude et Gemini continuent d'expliquer les recherches publiées et d'aider les utilisateurs à étudier le chiffrement, à l'utiliser dans des logiciels et à faire migrer du code vers les normes post-quantiques. Les requêtes ressemblant à une recherche de nouvelles attaques peuvent être bloquées, et Claude Opus 5.6 ainsi que Sonnet 5.6 redirigent la plupart des travaux de recherche en cryptographie vers les modèles 5.5 antérieurs. [1][3][4][5]

### L'IA a-t-elle déjà cassé des systèmes de chiffrement couramment utilisés ?

Anthropic et OpenAI ont indiqué le 5 décembre 2026 que leurs modèles non publiés avaient détecté des faiblesses dans certains systèmes de chiffrement protégeant Internet. Elles n'ont ni précisé quel chiffrement était touché ni publié d'attaque, et ont affirmé que ces découvertes ne constituaient pas une menace immédiate pour le public. [7][12]

### Les applications bancaires et de messagerie sont-elles sûres ?

Les agences américaines et les deux entreprises ont déclaré qu'il n'existait aucune menace immédiate. Le 2 décembre 2026, les agences ont affirmé que les récentes avancées de l'IA ne représentaient pas une menace immédiate et généralisée pour le chiffrement concerné, et le 5 décembre, Anthropic et OpenAI ont formulé le même constat à l'égard du public. Aucune d'entre elles n'a nommé le chiffrement touché. [7][8][12]

### Quels modèles d'IA sont soumis à ces restrictions ?

Les règles d'Anthropic couvrent Claude Opus 5.5, Fable 5.2 et Mythos 5.2, avec des filtres plus stricts sur Opus 5.6 et Sonnet 5.6. L'interdiction d'OpenAI s'applique à tous les modèles régis par ses politiques d'utilisation (Usage Policies). Google a commencé par Gemini 4 Carbon et Gemini 4 Neon le 27 décembre 2026. [1][2][4][5]

### Pourquoi des cryptographes s'opposent-ils à ces garde-fous ?

Des cryptographes estiment que les défenseurs ont eux aussi besoin des meilleurs modèles d'IA pour détecter et corriger les failles, et soulignent que les attaquants peuvent utiliser d'autres modèles. Leur lettre ouverte comptait 338 signatures au 22 décembre 2026 et demande un accès pour les chercheurs assorti de garde-fous ciblés contre les abus. Le conseil d'administration de l'Association internationale pour la recherche cryptologique s'est également opposé à l'imposition d'habilitations de sécurité gouvernementales pour la recherche indépendante. [11][12]

## Phrases citables

- Anthropic (8 décembre), OpenAI (17 décembre) et Google (27 décembre) ont chacun instauré des garde-fous de cryptanalyse pour l'IA en décembre 2026 afin de bloquer toute aide à de nouvelles attaques contre les systèmes de chiffrement couramment utilisés. [1][2][5]
- Le 2 décembre 2026, l'ONCD, la NSA et la CISA ont déclaré que les récentes découvertes liées à l'IA ne représentaient pas une menace immédiate et généralisée pour la cryptographie existante, tout en appelant à une modernisation accélérée des infrastructures. [8]
- Le 5 décembre 2026, Anthropic et OpenAI ont annoncé que des chercheurs testant des modèles non publiés avaient découvert des faiblesses dans certains mécanismes cryptographiques protégeant Internet. [7]
- Anthropic a estimé que ses garde-fous de cryptanalyse du 8 décembre 2026 touchaient moins de 0,006 % des sessions Claude Opus ; des filtres plus stricts sur Claude Opus 5.6 et Sonnet 5.6 ont suivi le 21 décembre. [2][4]
- Google a commencé à déployer des garde-fous de cryptanalyse sur Gemini 4 Carbon et Gemini 4 Neon le 27 décembre 2026 et a indiqué que des refus injustifiés pouvaient survenir occasionnellement. [1]
- Le 3 décembre 2026, le NIST a réaffirmé sa confiance dans ses normes de cryptographie post-quantique et a annoncé un calendrier accéléré pour le retrait des algorithmes vulnérables à l'informatique quantique. [9]
- Au 22 décembre 2026, 338 personnes, dont Martin Hellman, Joan Daemen et Vincent Rijmen, avaient signé une lettre ouverte demandant à Anthropic et OpenAI d'accorder aux chercheurs en cryptographie un accès à leurs meilleurs modèles avec des garde-fous ciblés contre les abus. [11][12]
- Les garde-fous de cryptanalyse pour l'IA instaurés par Anthropic, OpenAI et Google s'appliquent uniquement à leurs clients et ne lient ni les autres fournisseurs d'IA ni les modèles à poids ouverts exécutés localement. [12]

## Chronologie

- 2026-12-02: L'ONCD, la NSA et la CISA publient une déclaration commune appelant à accélérer les mises à niveau de sécurité tout en affirmant que les récentes avancées de l'IA ne posent aucune menace immédiate et généralisée. [8]
- 2026-12-03: Le NIST réaffirme sa confiance dans ses normes post-quantiques et annonce la publication prochaine d'un calendrier accéléré de retrait des systèmes de chiffrement vulnérables à l'informatique quantique. [9]
- 2026-12-05: Anthropic et OpenAI publient une déclaration commune révélant des faiblesses découvertes à l'aide de modèles non publiés et s'engagent à achever leur migration post-quantique d'ici le premier semestre 2027. [7]
- 2026-12-06: Reuters (résumé par The Next Web le 7 déc.) rapporte que la NSA envisage des habilitations de sécurité, des limites pour les utilisateurs et un droit de regard prioritaire pour les travaux de cryptographie liés à l'IA. [10]
- 2026-12-08: Anthropic met à jour sa politique d'utilisation (Usage Policy) et déploie des garde-fous de cryptanalyse sur Claude Opus 5.5, Fable 5.2 et Mythos 5.2. [2][3]
- 2026-12-11: Des chercheurs en cryptographie publient une lettre ouverte demandant à Anthropic et OpenAI un accès aux modèles encadré par des garde-fous ciblés. [11]
- 2026-12-17: OpenAI met à jour ses politiques d'utilisation (Usage Policies) pour interdire le développement ou l'amélioration d'attaques contre les systèmes cryptographiques couramment utilisés. [5]
- 2026-12-21: Anthropic déploie des filtres de routage plus stricts sur Opus 5.6 et Sonnet 5.6, OpenAI annonce le programme pilote Daybreak for Cryptography et le conseil d'administration de l'IACR s'oppose aux habilitations gouvernementales. [4][6][12]
- 2026-12-27: Google entame le déploiement de garde-fous de cryptanalyse dédiés sur Gemini 4 Carbon et Neon. [1]

## Sources

1. Dedicated cryptanalysis safeguards for Gemini. Google DeepMind. publié 2026-12-27. https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/ (consulté 2026-12-28; tier 3: official site)
2. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic. publié 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (consulté 2026-12-28; tier 3: official site)
3. Usage Policy. Anthropic. https://www.anthropic.com/legal/aup (consulté 2026-12-28; tier 3: official site)
4. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publié 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (consulté 2026-12-28; tier 3: official site)
5. Usage policies. OpenAI. publié 2026-12-17. https://openai.com/policies/usage-policies/ (consulté 2026-12-28; tier 3: official site)
6. Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak. OpenAI. publié 2026-12-21. https://openai.com/index/introducing-gpt-6-2-cyber/ (consulté 2026-12-28; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publié 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (consulté 2026-12-28; tier 3: official site)
8. Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities. National Security Agency. publié 2026-12-02. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/ (consulté 2026-12-28; tier 1: government or public registry)
9. NIST Statement on Implications of Recent Research on Cryptographic Security. NIST. publié 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (consulté 2026-12-28; tier 1: government or public registry)
10. NSA weighs security clearances for AI cryptography work, Reuters reports. The Next Web. publié 2026-12-07. https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters (consulté 2026-12-28; tier 2: academic or news)
11. A Statement from Cryptography Researchers. cryptography-letter.ai. publié 2026-12-11. https://cryptography-letter.ai/ (consulté 2026-12-28; tier 2: academic or news)
12. AI Cryptanalysis Restricted by Anthropic and OpenAI. PostQuantum.com. publié 2026-12-21. https://postquantum.com/quantum-policy/ai-cryptanalysis-restrictions-nsa/ (consulté 2026-12-28; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Garde-fous de cryptanalyse pour l'IA." Version e5ec4ab5, 2026-12-28. https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
---

Canonical page: [https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards)
