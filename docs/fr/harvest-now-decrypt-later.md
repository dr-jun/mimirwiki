---
title: "Récolter maintenant, déchiffrer plus tard"
subtitle: "Modèle de menace cybersécurité à long terme motivant la migration immédiate vers la cryptographie post-quantique"
canonical_url: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
language: fr
page_class: concept
revision_sha256: 73f184a4a79e48b63eff568963e8612ea4bb2d40daa28f6f95a5b867067b2692
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later.jsonld
translations:
  en: https://mimirwiki.com/wiki/harvest-now-decrypt-later
  ko: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
  ja: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
  zh: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
  es: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
  de: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
  pt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  it: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later](https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later)

# Récolter maintenant, déchiffrer plus tard

> Contrairement aux attaques qui exigent de briser immédiatement le chiffrement, HNDL ne nécessite que l'interception ou le vol de données, un stockage peu coûteux et de la patience, ce qui rend vulnérables aujourd'hui les secrets à longue durée de vie, tels que les dossiers de santé, les secrets d'État et la propriété intellectuelle. La publication NIST IR 8547 (octobre 2026) cite HNDL comme une raison centrale pour laquelle les agences fédérales américaines font face à des échéances strictes de migration post-quantique (31 décembre 2030 pour l'établissement de clés ; 31 décembre 2031 pour les signatures numériques), tandis que les rumeurs de violation de Cloudflare de décembre 2026 sont restées non étayées.

Récolter maintenant, déchiffrer plus tard (HNDL), également appelé stocker maintenant, déchiffrer plus tard (SNDL) ou déchiffrement rétrospectif, est un modèle de menace en cybersécurité dans lequel des adversaires collectent aujourd'hui des données chiffrées et les conservent pour les déchiffrer lorsqu'une technologie de déchiffrement suffisamment capable, telle qu'un ordinateur quantique pertinent pour la cryptanalyse, sera disponible.

**Aussi connu sous le nom de:** HNDL, Stocker maintenant, déchiffrer plus tard, SNDL, Déchiffrement rétrospectif

## Faits clés

- **Noms alternatifs:** Stocker maintenant, déchiffrer plus tard (SNDL), déchiffrement rétrospectif [1]
- **Normes PQC du NIST:** FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) [6]
- **Échéances fédérales américaines:** Établissement de clés : 31 déc. 2030 ; signatures : 31 déc. 2031 ; objectif global : 2035 [6]
- **Cible des services publics de New York (NY PSC):** Plan PQC pour les systèmes critiques visant le 15 mars 2027 [2]
- **Statut de Cloudflare (déc. 2026):** 73 % du trafic humain chiffré en PQ ; objectif de suite complète en 2027 ; violation démentie [5]

## Informations de base

- **Catégorie:** Modèle de menace cryptographique à long terme [1]
- **Alias:** HNDL, SNDL, déchiffrement rétrospectif [1]
- **Cible principale:** Trafic chiffré à clé publique protégeant des secrets à longue durée de vie [1]
- **Défense principale:** Accord de clés par cryptographie post-quantique (PQC) [4]
- **Recommandations clés américaines:** NIST IR 8547 (oct. 2026) ; avis de la NSA (2 déc. 2026) [6]
- **Non confirmé:** Calendrier du déchiffrement quantique pratique [1]

## Fonctionnement du modèle de menace

Une attaque HNDL ne nécessite aucun ordinateur quantique aujourd'hui. Un adversaire a seulement besoin d'un accès au trafic réseau chiffré ou à des textes chiffrés volés, d'un stockage à faible coût et de patience pour attendre de futures avancées en déchiffrement (souvent appelées Q-Day).[1] La question centrale du risque n'est donc pas strictement de savoir quand arrivera le déchiffrement quantique, mais si les données transmises ou archivées aujourd'hui seront encore sensibles à ce moment-là.[1]

Le NIST IR 8547 explique que les algorithmes à clé publique utilisés pour établir des clés secrètes partagées sur des réseaux publics sont vulnérables à l'algorithme de Shor sur un futur ordinateur quantique pertinent pour la cryptanalyse.[6] Comme les dossiers médicaux, les secrets d'État, la propriété intellectuelle et les identifiants à longue durée de vie peuvent rester précieux pendant des décennies, leur protection exige de migrer vers la cryptographie post-quantique (PQC) avant que des adversaires puissent déchiffrer les captures stockées.[1][6]

## Normes de transition et échéances réglementaires

En 2024, le NIST a finalisé ses trois premières normes PQC : FIPS 203 (ML-KEM pour l'encapsulation de clés), FIPS 204 (ML-DSA pour les signatures numériques) et FIPS 205 (SLH-DSA pour les signatures sans état fondées sur le hachage).[3][6] Comme les transitions cryptographiques historiques prennent de 10 à 20 ans, le NIST IR 8547 (octobre 2026) appelle à des inventaires cryptographiques immédiats et à un déploiement précoce.[6]

| Autorité / directive | Jalon / échéance | Périmètre |
| --- | --- | --- |
| NSM-10 (fédéral américain) | 2035 | Migration fédérale globale vers la PQC [6] |
| EO 14412 / OMB M-26-15 | 31 déc. 2030 | Établissement de clés sur les systèmes les plus sensibles [6] |
| EO 14412 / OMB M-26-15 | 31 déc. 2031 | Signatures numériques sur les systèmes les plus sensibles [6] |
| Ordonnance de la NY PSC (11 déc. 2026) | 15 mars 2027 | Cible pour les systèmes les plus critiques des services publics d'électricité, de gaz et de vapeur de New York [2] |
| Feuille de route de Cloudflare | 2027 (avancée depuis 2029) | Couverture post-quantique complète sur l'ensemble des produits [4][5] |

## Développements de décembre 2026 et rumeurs non vérifiées

L'intérêt du public a fortement augmenté en décembre 2026, à la suite d'une série d'annonces de recherche, d'avis gouvernementaux et d'affirmations virales sur les réseaux sociaux.[2][5][7] Il est essentiel de distinguer le statut vérifié de la cryptographie des spéculations :

- **Recherche théorique sur les réseaux (30 nov. 2026) :** Anthropic a publié quatre articles mathématiques, accompagnés de formalisations en Lean, proposant des stratégies quantiques théoriques liées à Module-LWE et Module-SIS. L'examen cryptographique de Cloudflare du 1er décembre a souligné que ces travaux sont purement théoriques et ne compromettent pas les systèmes ML-KEM ou ML-DSA déployés.[5]
- **Avis gouvernementaux (2 et 11 déc. 2026) :** La NSA a conseillé aux opérateurs et fournisseurs de systèmes de sécurité nationale d'accélérer immédiatement la migration PQC, tandis que la CISA et le Bureau du directeur national de la cybersécurité ont noté que les avancées en IA ne représentaient pas une rupture opérationnelle immédiate.[1][2][7] Le 11 décembre, la Commission des services publics de l'État de New York a ordonné aux services publics critiques d'examiner l'avis de la NSA et de rédiger des plans PQC faisant référence au NIST IR 8547.[2]
- **Rumeurs de piratage de Cloudflare (8-9 déc. 2026) :** Des comptes crypto sur X ont affirmé que Cloudflare avait été piratée, après une satire visant les mises en garde du PDG Matthew Prince sur l'IA et la cryptographie. Cloudflare a démenti toute violation (« Nous fonctionnons normalement » ; le directeur financier Thomas Seifert a déclaré « Nous n'avons pas été compromis »), bien que son action ait chuté de 7 % le 9 décembre.[7]

## Défenses pratiques déployées aujourd'hui

La principale défense technique contre HNDL consiste à déployer l'accord de clés PQC, souvent en mode hybride combinant des algorithmes classiques et post-quantiques, sur les connexions TLS avant que des données sensibles ne traversent des réseaux non fiables.[1][4] Cloudflare a indiqué le 1er décembre 2026 que 73 % du trafic humain vers son réseau était déjà chiffré en post-quantique, et a mis à jour sa documentation TLS/SSL post-quantique le 18 décembre 2026.[4][5]

Les organisations qui gèrent des dossiers à longue durée de vie commencent généralement par des inventaires cryptographiques, des plans de migration priorisés selon les risques et des contrôles compensatoires lorsque les équipements existants ne peuvent pas être mis à niveau immédiatement, comme le prescrivent à la fois le NIST IR 8547 et l'ordonnance de la NY PSC sur les services publics.[2][6] Les délais de déchiffrement quantique pratique restent incertains, et l'élément déclencheur exact de la hausse de consultation de Wikipédia du 17 décembre n'est pas établi par ces sources techniques.

## Questions fréquentes

### En quoi HNDL se distingue-t-il de la cryptographie post-quantique (PQC) en général ?

HNDL est le modèle de menace consistant à voler des données chiffrées aujourd'hui pour les déchiffrer dans le futur ; la PQC désigne la famille d'algorithmes résistants aux ordinateurs quantiques (tels que ML-KEM et ML-DSA) conçus pour se défendre contre cette menace et contre les futures attaques quantiques. [1][6]

### Les articles d'Anthropic du 30 novembre 2026 ont-ils brisé un chiffrement déployé ?

Non. L'examen cryptographique de Cloudflare du 1er décembre a indiqué que ces articles relèvent de la recherche théorique pure sur les problèmes de réseaux (Module-LWE et Module-SIS) et n'affectent pas la sécurité des systèmes cryptographiques déployés. [5]

### Cloudflare a-t-elle été piratée en décembre 2026 ?

Aucune violation crédible n'a été confirmée. Cloudflare a publiquement démenti les rumeurs virales sur X le 8 décembre, et le directeur financier Thomas Seifert a réaffirmé lors de la conférence de Barclays le 9 décembre que Cloudflare n'avait pas été compromise. [7]

### Pourquoi se concentrer sur les échéances de 2030 et 2031 si aucune date n'est confirmée pour le déchiffrement quantique pratique ?

Parce que les transitions cryptographiques historiques prennent de 10 à 20 ans, et que les données chiffrées à longue durée de vie récoltées aujourd'hui pourraient encore être sensibles lorsque le déchiffrement arrivera à maturité. [1][6]

## Phrases citables

- Récolter maintenant, déchiffrer plus tard (HNDL), également connu sous le nom de stocker maintenant, déchiffrer plus tard (SNDL) ou déchiffrement rétrospectif, consiste à stocker aujourd'hui des données chiffrées pour les déchiffrer lorsque les capacités de déchiffrement futures seront arrivées à maturité. [1]
- Le NIST IR 8547 (octobre 2026) identifie HNDL comme un moteur majeur de la migration PQC et énumère FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) et FIPS 205 (SLH-DSA) comme les trois premières normes PQC. [6]
- En vertu de l'EO 14412 et de l'OMB M-26-15, les systèmes fédéraux américains les plus sensibles doivent adopter la PQC pour l'établissement de clés d'ici le 31 décembre 2030 et pour les signatures numériques d'ici le 31 décembre 2031, tandis que la NSM-10 maintient 2035 comme objectif global. [6]
- Le 1er décembre 2026, Cloudflare a décrit les articles sur la cryptographie fondée sur les réseaux publiés par Anthropic le 30 novembre comme purement théoriques et a indiqué que 73 % du trafic humain sur Cloudflare était chiffré en post-quantique. [5]
- Le 3 décembre 2026, Cloudflare a avancé son objectif de feuille de route post-quantique complète de 2029 à 2027. [4][5]
- Le 11 décembre 2026, la Commission des services publics de l'État de New York a demandé aux services publics critiques d'électricité, de gaz et de vapeur d'examiner l'avis de la NSA du 2 décembre et de viser l'adoption de la PQC sur leurs systèmes les plus critiques d'ici le 15 mars 2027. [2]
- Cloudflare a démenti les rumeurs virales du 8 décembre 2026 sur les réseaux sociaux selon lesquelles elle aurait été piratée, affirmant qu'elle fonctionnait normalement et qu'elle n'avait pas été compromise. [7]

## Chronologie

- 2024-08-13: Le NIST a publié un aperçu de ses premières normes de cryptographie post-quantique finalisées. [3]
- 2026-10-21: Publication du NIST IR 8547, décrivant les échéances fédérales de transition PQC (2030, 2031, 2035). [6]
- 2026-11-30: Anthropic a publié quatre articles mathématiques théoriques sur la cryptographie fondée sur les réseaux. [5]
- 2026-12-01: Cloudflare a publié une évaluation affirmant que la PQC déployée demeure sûre (73 % du trafic humain chiffré en PQ). [5]
- 2026-12-02: La NSA a publié un avis appelant à accélérer immédiatement la transition PQC. [2][7]
- 2026-12-03: Cloudflare a avancé son objectif de suite complète post-quantique de 2029 à 2027. [5]
- 2026-12-08: Des comptes crypto ont diffusé des rumeurs non vérifiées de piratage de Cloudflare, que Cloudflare a démenties. [7]
- 2026-12-11: La NY PSC a publié une ordonnance PQC visant le 15 mars 2027 pour les systèmes critiques des services publics. [2]

## Sources

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. publié 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (consulté 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. publié 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (consulté 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). publié 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (consulté 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. publié 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (consulté 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. publié 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (consulté 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). publié 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (consulté 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. publié 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (consulté 2026-12-18; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Récolter maintenant, déchiffrer plus tard." Version 73f184a4, 2026-12-18. https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later](https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later)
