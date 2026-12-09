---
title: "Cryptographie post-quantique"
subtitle: "Algorithmes cryptographiques conçus pour résister aux attaques menées à l’aide d’ordinateurs classiques ou de futurs ordinateurs quantiques"
canonical_url: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
language: fr
page_class: concept
revision_sha256: aec9ebbfece184d124e91f6f4862aa8fbdaa821e3e0dc6d3da096c17a0e85f40
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/fr/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/fr/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/fr/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/fr/wiki/post-quantum-cryptography](https://mimirwiki.com/fr/wiki/post-quantum-cryptography)

# Cryptographie post-quantique

> La cryptographie post-quantique (PQC) désigne des algorithmes de chiffrement et de signature numérique conçus pour résister aux attaques d’ordinateurs classiques et de futurs ordinateurs quantiques. Le NIST a finalisé ses principales normes (FIPS 203 ML-KEM, FIPS 204 ML-DSA et FIPS 205 SLH-DSA) en août 2024 et publié son rapport de transition NIST IR 8547 en octobre 2026. En décembre 2026, le NIST a réaffirmé sa confiance dans ses normes tout en préparant un calendrier de retrait accéléré, et OpenAI et Anthropic ont avancé au premier semestre 2027 leur objectif de migration.

La cryptographie post-quantique (PQC) regroupe des algorithmes cryptographiques conçus pour protéger les informations électroniques contre les attaques menées à l’aide d’ordinateurs classiques ou de futurs ordinateurs quantiques à grande échelle. Elle comprend des mécanismes d’encapsulation de clés qui permettent d’établir des clés secrètes partagées, ainsi que des schémas de signature numérique qui servent à authentifier les données et les signataires. L’Institut national des normes et de la technologie des États-Unis (National Institute of Standards and Technology, NIST) a finalisé ses trois premières normes de cryptographie post-quantique, FIPS 203, FIPS 204 et FIPS 205, le 13 août 2024.

**Aussi connu sous le nom de:** PQC, Cryptographie résistante aux attaques quantiques

## Faits clés

- **Premières normes du NIST:** FIPS 203, FIPS 204, FIPS 205 (13 août 2024) [1]
- **Rapport de transition du NIST:** NIST IR 8547 (27 octobre 2026) [2]
- **Orientations du NIST de décembre 2026:** Révision du calendrier de retrait et priorité aux systèmes à haut risque (au 2026-12-03) [3]
- **Échéance visée par OpenAI et Anthropic:** Premier semestre 2027 (plus tôt pour les systèmes critiques) (au 2026-12-05) [6]
- **Principales fonctions:** Encapsulation de clés et signatures numériques [1]

## Informations de base

- **Sigle:** PQC [1]
- **Catégorie:** Cryptographie à clé publique [1]
- **Organisme de normalisation:** Institut national des normes et de la technologie des États-Unis (National Institute of Standards and Technology, NIST) [1]
- **Encapsulation de clés:** FIPS 203 (ML-KEM) [1]
- **Signature fondée sur les réseaux euclidiens:** FIPS 204 (ML-DSA) [1]
- **Signature fondée sur le hachage:** FIPS 205 (SLH-DSA) [1]
- **Orientations pour la transition:** NIST IR 8547 (octobre 2026) [2]
- **Modèle de menace:** Attaques classiques, attaques assistées par l’IA et futures attaques quantiques [3]

## Présentation de la cryptographie post-quantique et modèle de menace

La cryptographie post-quantique (PQC) répond au risque que de futurs ordinateurs quantiques à grande échelle ou des méthodes de cryptanalyse avancées puissent casser des systèmes à clé publique largement déployés, comme RSA et la cryptographie sur courbes elliptiques.[1][10] La migration vers la cryptographie post-quantique implique de remplacer systématiquement les anciens mécanismes d’échange de clés et de signature numérique dans les réseaux, les systèmes de signature de logiciels et les infrastructures.[1][2]

Les agences de sécurité soulignent également la menace dite « collecter maintenant, déchiffrer plus tard » (*Harvest Now, Decrypt Later*). Elle consiste, pour des adversaires, à recueillir dès aujourd’hui des données chiffrées afin de les déchiffrer lorsque des moyens de calcul plus puissants ou des méthodes mathématiques plus efficaces seront disponibles.[9] Le NIST coordonne un effort international de normalisation avec l’industrie, le monde universitaire et les gouvernements afin de remplacer, dans les produits et les protocoles, les algorithmes vulnérables aux attaques quantiques.[1]

## Normes de cryptographie post-quantique du NIST

Le 13 août 2024, le NIST a publié les versions définitives de ses trois premières normes fédérales de traitement de l’information (Federal Information Processing Standards, FIPS) consacrées à la cryptographie post-quantique : FIPS 203 (ML-KEM, un mécanisme d’encapsulation de clés fondé sur des réseaux euclidiens modulaires et destiné à établir des secrets partagés), FIPS 204 (ML-DSA, une norme de signature numérique fondée sur des réseaux euclidiens modulaires) et FIPS 205 (SLH-DSA, une norme de signature numérique sans état fondée sur le hachage).[1]

En octobre 2026, le NIST a publié le rapport final NIST IR 8547 (*Transition to Post-Quantum Cryptography Standards*) pour aider les organisations à abandonner les algorithmes vulnérables aux attaques quantiques au profit de la cryptographie post-quantique normalisée.[2] Le 3 décembre 2026, après avoir examiné les travaux de recherche récents, le NIST a réaffirmé sa confiance dans la sécurité de ses normes post-quantiques définitives. Il a annoncé qu’il réévaluait les normes vulnérables aux attaques quantiques et qu’il publierait un calendrier de retrait révisé et accéléré, donnant la priorité aux systèmes à haut risque et aux systèmes critiques.[3]

## Orientations du gouvernement américain et déclarations de l’industrie en décembre 2026

Le 2 décembre 2026, la Maison-Blanche a publié une déclaration commune sur les progrès récents en matière de cryptographie et de cybersécurité. Les organismes américains chargés de la sécurité (NSA, ONCD et CISA) ont estimé que les avancées récentes de l’IA ne constituaient pas une menace immédiate et généralisée pour les systèmes cryptographiques en service. La NSA a toutefois appelé à accélérer la transition vers la cryptographie post-quantique.[4][8][9][10] Le même jour, neuf grandes entreprises technologiques (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI et Oracle) ont publié une déclaration commune soutenant les orientations du gouvernement américain visant à accélérer la migration vers les normes post-quantiques du NIST.[5]

Le 5 décembre 2026, OpenAI et Anthropic ont publié le même communiqué conjoint. Elles y ont indiqué que leurs équipes de recherche avaient découvert, indépendamment l’une de l’autre, des faiblesses mathématiques préexistantes dans certains mécanismes cryptographiques qui protègent Internet, lors d’essais de modèles encore inédits. Elles les ont rapidement signalées au gouvernement américain, qui a fait référence à ces résultats le 2 décembre.[6][7] Selon l’évaluation des deux entreprises, ces résultats ne remettent pas en cause les normes post-quantiques du NIST, sont sans lien avec les publications récentes d’Anthropic sur la cryptographie fondée sur les réseaux euclidiens et ne présentent aucune menace immédiate pour le public.[6][7] Les deux laboratoires ont annoncé qu’ils avançaient au premier semestre 2027 la migration de leurs propres systèmes, initialement prévue à un horizon de plusieurs années. La migration des systèmes critiques doit s’achever plus tôt. Les laboratoires ont également restreint l’accès aux résultats et gardé confidentiels les méthodes d’attaque et le calendrier des découvertes.[6][7][8]

## Détails techniques non confirmés au 6 décembre 2026

Au 6 décembre 2026, ni les agences américaines ni OpenAI et Anthropic n’avaient rendu publics les anciens algorithmes cryptographiques précisément concernés par les faiblesses mathématiques signalées, les dates exactes des découvertes ou les méthodes sous-jacentes.[6][7][8] L’évaluation selon laquelle ces résultats ne remettent pas en cause les normes post-quantiques du NIST et ne présentent pas de menace immédiate pour le public repose sur les déclarations des laboratoires et des agences concernés. L’achèvement effectif de la migration, système par système, dans les différentes organisations reste à confirmer.[3][6]

## Questions fréquentes

### Qu’est-ce que la cryptographie post-quantique ?

La cryptographie post-quantique (PQC) regroupe des algorithmes à clé publique conçus pour protéger les échanges de clés et les signatures numériques contre les attaques menées à l’aide d’ordinateurs classiques ou de futurs ordinateurs quantiques à grande échelle. [1][9]

### Quelles normes de cryptographie post-quantique le NIST a-t-il finalisées ?

Le 13 août 2024, le NIST a finalisé FIPS 203 (ML-KEM, pour l’encapsulation de clés), FIPS 204 (ML-DSA, pour les signatures numériques fondées sur des réseaux euclidiens modulaires) et FIPS 205 (SLH-DSA, pour les signatures numériques sans état fondées sur le hachage). [1]

### Qu’ont annoncé OpenAI et Anthropic le 5 décembre 2026 ?

OpenAI et Anthropic ont déclaré conjointement avoir découvert, indépendamment l’une de l’autre, des faiblesses mathématiques préexistantes dans certains mécanismes cryptographiques utilisés sur Internet, lors d’essais de modèles encore inédits. Elles les ont signalées au gouvernement américain et ont estimé que ces découvertes ne remettaient pas en cause les normes post-quantiques du NIST et ne présentaient pas de menace immédiate pour le public. Elles ont avancé au premier semestre 2027 leur propre échéance de migration. [6][7]

### Comment le NIST a-t-il réagi aux annonces de décembre 2026 sur les recherches en cryptographie ?

Le 3 décembre 2026, le NIST a réaffirmé sa confiance dans ses normes post-quantiques, invité les organisations à donner la priorité aux systèmes à haut risque et aux systèmes critiques, et annoncé la publication prochaine d’un calendrier révisé et accéléré de retrait des algorithmes vulnérables aux attaques quantiques. [3]

## Phrases citables

- Le NIST a publié ses trois premières normes définitives de cryptographie post-quantique, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) et FIPS 205 (SLH-DSA), le 13 août 2024. [1]
- En octobre 2026, le NIST a publié le rapport final NIST IR 8547, qui détaille la transition vers les normes de cryptographie post-quantique. [2]
- Le 3 décembre 2026, le NIST a réaffirmé sa confiance dans ses normes post-quantiques et annoncé son intention de publier un calendrier révisé et accéléré de retrait des normes vulnérables aux attaques quantiques. [3]
- Le 2 décembre 2026, neuf entreprises technologiques (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI et Oracle) ont soutenu les orientations du gouvernement américain visant à accélérer la migration vers les normes post-quantiques du NIST. [5]
- Le 5 décembre 2026, OpenAI et Anthropic ont annoncé conjointement qu’elles avançaient leur propre migration vers la cryptographie post-quantique au premier semestre 2027 et que celle de leurs systèmes critiques s’achèverait plus tôt. [6][7]

## Chronologie

- 2024-08-13: Le NIST finalise ses trois premières normes de cryptographie post-quantique : FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) et FIPS 205 (SLH-DSA). [1]
- 2026-10-27: Le NIST publie le rapport final IR 8547 sur la transition vers les normes de cryptographie post-quantique. [2]
- 2026-12-02: La Maison-Blanche publie une déclaration commune sur les avancées en cryptographie, et neuf entreprises technologiques soutiennent l’accélération de la migration vers les normes post-quantiques du NIST. [4][5]
- 2026-12-03: Le NIST réaffirme sa confiance dans ses normes post-quantiques et annonce la publication prochaine d’un calendrier de retrait révisé et accéléré. [3]
- 2026-12-05: OpenAI et Anthropic annoncent avoir découvert indépendamment des faiblesses mathématiques lors d’essais de modèles encore inédits et avancent au premier semestre 2027 leur échéance de migration vers la cryptographie post-quantique. [6][7][8]

## Sources

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). publié 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (consulté 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). publié 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (consulté 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). publié 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (consulté 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publié 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (consulté 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. publié 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (consulté 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. publié 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (consulté 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publié 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (consulté 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. publié 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (consulté 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. publié 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (consulté 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. publié 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (consulté 2026-12-06; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Cryptographie post-quantique." Version aec9ebbf, 2026-12-06. https://mimirwiki.com/fr/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/fr/wiki/post-quantum-cryptography](https://mimirwiki.com/fr/wiki/post-quantum-cryptography)
