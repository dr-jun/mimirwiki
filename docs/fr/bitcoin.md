---
title: "Bitcoin"
subtitle: "Réseau de paiement décentralisé de pair à pair et actif numérique natif sécurisés par la preuve de travail et les signatures numériques"
canonical_url: https://mimirwiki.com/fr/wiki/bitcoin
language: fr
page_class: concept
revision_sha256: e3507c5b0dc78f84aca8240624bfba59da5737230d983e84dc8d9a1ab82cc5e9
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/bitcoin.md
  txt: https://mimirwiki.com/fr/wiki/bitcoin.txt
  json: https://mimirwiki.com/fr/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/fr/wiki/bitcoin.jsonld
translations:
  en: https://mimirwiki.com/wiki/bitcoin
  ko: https://mimirwiki.com/ko/wiki/bitcoin
  ja: https://mimirwiki.com/ja/wiki/bitcoin
  zh: https://mimirwiki.com/zh/wiki/bitcoin
  es: https://mimirwiki.com/es/wiki/bitcoin
  de: https://mimirwiki.com/de/wiki/bitcoin
  pt: https://mimirwiki.com/pt/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  it: https://mimirwiki.com/it/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/fr/wiki/bitcoin](https://mimirwiki.com/fr/wiki/bitcoin)

# Bitcoin

> Bitcoin (BTC) est un réseau de paiement décentralisé de pair à pair et un actif numérique présentés en 2008. La preuve de travail fondée sur le hachage empêche la double dépense, tandis que les signatures numériques sur la courbe elliptique secp256k1 (ECDSA et Schnorr selon le BIP 340) authentifient les dépenses. En décembre 2026, le cours du bitcoin a fortement chuté sur fond de craintes liées à des faiblesses cryptographiques découvertes par l’IA. Ni OpenAI ni Anthropic n’ont indiqué que le système de signature de Bitcoin était touché. Les développeurs continuent de discuter de projets de mises à niveau rétrocompatibles, dont le BIP 360, pour atténuer certains risques.

Bitcoin (BTC) désigne un réseau de paiement électronique décentralisé de pair à pair ainsi que son actif numérique natif. Satoshi Nakamoto l’a proposé dans un livre blanc publié le 31 octobre 2008 pour permettre des transactions directes en ligne sans émetteur central ni intermédiaire de confiance.

**Aussi connu sous le nom de:** BTC, Réseau Bitcoin

## Faits clés

- **Publication du livre blanc:** 2008-10-31 (Satoshi Nakamoto) [1]
- **Mécanisme de consensus:** Preuve de travail fondée sur le hachage [1]
- **Schémas de signature:** ECDSA et Schnorr selon le BIP 340 (secp256k1) [3]
- **Norme Taproot:** BIP 341 (SegWit v1, déployé) [4]
- **Projet de protection contre les attaques quantiques:** BIP 360 P2MR (brouillon, numéro attribué le 18 décembre 2024) [5]

## Informations de base

- **Symbole / unité:** BTC (sous-unité : satoshi) [2]
- **Auteur initial:** Satoshi Nakamoto [1]
- **Date du livre blanc:** 2008-10-31 [1]
- **Modèle comptable:** Sorties de transaction non dépensées (UTXO) [2]
- **Courbe elliptique:** secp256k1 [3]
- **BIP déployés relatifs aux signatures:** BIP 340 (Schnorr), BIP 341 (Taproot) [3]
- **BIP de protection à l’état de brouillon:** BIP 360 (Pay-to-Merkle-Root, P2MR) [5]
- **Processus de mise à niveau:** Mises à niveau rétrocompatibles des règles de consensus (soft forks), spécifiées dans des BIP [4]

## Architecture de Bitcoin, preuve de travail et modèle UTXO

Le 31 octobre 2008, Satoshi Nakamoto a proposé Bitcoin comme système de monnaie électronique de pair à pair fondé sur des preuves cryptographiques et conçu pour fonctionner sans intermédiaires financiers.[1] Pour empêcher la double dépense sans autorité centrale, le réseau horodate les transactions en les inscrivant dans une chaîne de blocs qui s’allonge au fil du temps. Chaque bloc repose sur une preuve de travail fondée sur le hachage, et toute modification de la chaîne exige de refaire le travail de calcul correspondant.[1]

Au niveau du protocole, une transaction Bitcoin dépense des satoshis en utilisant comme entrées des sorties de transaction non dépensées (UTXO) issues de transactions antérieures. Elle crée de nouvelles sorties verrouillées par des scripts de clé publique qui définissent les conditions de dépense.[2] Pour déverrouiller une sortie, la personne qui souhaite la dépenser fournit un script de signature valide qui satisfait ces conditions. Un numéro de version de transaction codé sur quatre octets permet d’introduire de nouvelles règles de validation sans invalider les transactions anciennes.[2]

## Signatures sur courbe elliptique et règles de Taproot dans Bitcoin

Bitcoin authentifie traditionnellement les transactions au moyen de signatures ECDSA sur la courbe elliptique secp256k1 et d’empreintes calculées avec SHA-256.[3] Pour améliorer la sécurité démontrable, la résistance à la malléabilité et l’efficacité, la proposition d’amélioration de Bitcoin (Bitcoin Improvement Proposal, BIP) 340, dont le numéro a été attribué le 19 janvier 2020 et qui est désormais déployée, a normalisé les signatures de Schnorr de 64 octets sur secp256k1.[3]

Le BIP 341 (Taproot), désormais déployé, a introduit les règles de dépense de SegWit version 1 au moyen d’une mise à niveau rétrocompatible des règles de consensus (soft fork). Il combine les signatures de Schnorr du BIP 340 avec des branches d’arbres de Merkle afin que les sorties de transaction révèlent le moins d’informations possible sur leurs conditions de dépense dans la chaîne.[4]

## Mises à niveau du consensus et BIP 360 (Pay-to-Merkle-Root)

Modifier les règles de dépense ou les règles cryptographiques de Bitcoin exige une mise à niveau du consensus à l’échelle du réseau. Ces mises à niveau prennent généralement la forme de soft forks spécifiés dans des propositions d’amélioration de Bitcoin (BIP).[4][5] Sur un futur ordinateur quantique capable de compromettre les systèmes cryptographiques (Cryptographically Relevant Quantum Computer, CRQC), l’algorithme de Shor pourrait résoudre le problème du logarithme discret sur les courbes elliptiques et déduire les clés privées à partir des clés publiques exposées. Pour répondre à ce risque, les développeurs ont rédigé le BIP 360 (Pay-to-Merkle-Root, P2MR), qui est à l’état de brouillon et dont le numéro a été attribué le 18 décembre 2024.[5]

Le BIP 360 propose d’introduire par soft fork un type de sortie semblable à Pay-to-Taproot (P2TR), sans possibilité de dépense par la clé (key-path spending). Il vise ainsi à protéger les clés publiques sur courbe elliptique exposées dans la chaîne contre les attaques exploitant une exposition prolongée.[5] Le brouillon du BIP 360 précise que cette protection ne couvre pas les attaques exploitant une exposition de courte durée pendant qu’une transaction attend sa confirmation dans le pool de transactions en attente (mempool). L’introduction de signatures numériques post-quantiques nécessiterait une proposition distincte.[5]

## Chute du cours en décembre 2026 et affirmations non confirmées sur la sécurité

Début décembre 2026, Bitcoin a fait l’objet d’une attention accrue sur les marchés. Une forte baisse de son cours a coïncidé avec des avertissements publics émis par des agences de sécurité américaines et des laboratoires d’IA au sujet de la sécurité cryptographique.[6][7] Le 5 décembre 2026, NPR a interrogé David Pan, journaliste à Bloomberg News, sur la chute de près de moitié du cours du bitcoin par rapport aux niveaux d’octobre, sur fond de craintes que les progrès de l’IA ne menacent le chiffrement des cryptomonnaies. Bitcoin Magazine a rapporté que le cours avait brièvement rebondi vers 45 000 dollars américains après la déclaration commune d’OpenAI et d’Anthropic du 5 décembre.[6][7]

Ni OpenAI ni Anthropic n’ont nommé les algorithmes cryptographiques concernés ni déclaré que les signatures de Bitcoin sur la courbe elliptique secp256k1 étaient touchées.[7] Au 6 décembre 2026, trois points restaient à confirmer : l’existence d’un lien direct entre les faiblesses cryptographiques non divulguées et le système de signature de Bitcoin, la part exacte de la chute du cours en décembre attribuable aux craintes liées à la sécurité et le calendrier éventuel d’adoption du BIP 360.[5][7]

## Questions fréquentes

### Quels algorithmes de signature numérique Bitcoin utilise-t-il ?

Bitcoin utilise traditionnellement ECDSA sur la courbe elliptique secp256k1 avec SHA-256. Il prend également en charge les signatures de Schnorr de 64 octets sur secp256k1 conformément aux normes déployées BIP 340 et BIP 341 (Taproot). [3][4]

### OpenAI et Anthropic ont-ils déclaré que le chiffrement de Bitcoin avait été compromis en décembre 2026 ?

Non. Dans leur déclaration commune du 5 décembre 2026, les deux entreprises n’ont ni nommé les algorithmes concernés ni indiqué si les signatures de Bitcoin sur courbe elliptique étaient touchées. Elles ont déclaré que leurs découvertes ne constituaient pas une menace immédiate pour le public. [7]

### Qu’est-ce que le BIP 360 (Pay-to-Merkle-Root) et est-il déployé sur Bitcoin ?

Le BIP 360 est un projet de soft fork dont le numéro a été attribué le 18 décembre 2024. Il supprime, pour le type de sortie proposé, la possibilité de dépense par la clé offerte par Taproot afin d’atténuer les attaques exploitant l’exposition prolongée des clés publiques. Il reste à déployer. L’ajout de signatures post-quantiques nécessiterait une proposition distincte. [5]

### Comment Bitcoin modifie-t-il ses règles cryptographiques ou ses règles de dépense ?

Les modifications des règles de validation des transactions Bitcoin nécessitent des mises à niveau du consensus spécifiées dans des propositions d’amélioration de Bitcoin (BIP). Le soft fork qui a activé Taproot (BIP 341) en est un exemple. [4][5]

## Phrases citables

- Satoshi Nakamoto a publié le livre blanc de Bitcoin le 31 octobre 2008. Il y proposait un système de monnaie électronique de pair à pair utilisant une preuve de travail fondée sur le hachage. [1]
- Les transactions Bitcoin dépensent des satoshis en utilisant comme entrées des sorties de transaction non dépensées (UTXO) et en vérifiant des signatures numériques sur la courbe elliptique secp256k1. [2][3]
- Les normes BIP 340 et BIP 341, désormais déployées, ont introduit par soft fork les signatures de Schnorr de 64 octets et les règles de dépense de Taproot (SegWit version 1). [3][4]
- Le BIP 360 (Pay-to-Merkle-Root) est un projet de soft fork visant à atténuer les attaques qui exploitent l’exposition prolongée des clés publiques sur courbe elliptique. La mise en œuvre complète de signatures post-quantiques dépasse le périmètre de cette proposition. [5]
- Le 5 décembre 2026, Bitcoin Magazine a rapporté que ni OpenAI ni Anthropic n’avaient indiqué, dans leur déclaration commune sur la cryptographie, que les signatures de Bitcoin sur courbe elliptique étaient touchées. [7]

## Chronologie

- 2008-10-31: Satoshi Nakamoto publie le livre blanc de Bitcoin, qui présente un système de monnaie électronique de pair à pair. [1]
- 2020-01-19: Les numéros 340 et 341 sont attribués aux propositions relatives, respectivement, aux signatures de Schnorr sur secp256k1 et aux règles de dépense de Taproot (SegWit v1). [3][4]
- 2024-12-18: Le numéro 360 est attribué au projet de BIP Pay-to-Merkle-Root (P2MR), qui vise à atténuer les attaques exploitant l’exposition prolongée des clés sur courbe elliptique. [5]
- 2026-12-05: NPR et Bitcoin Magazine rendent compte de la forte chute du cours du bitcoin sur fond de préoccupations liées à la sécurité cryptographique, ainsi que de son rebond vers 45 000 dollars américains après la déclaration commune d’OpenAI et d’Anthropic. [6][7]

## Sources

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). publié 2008-10-31. https://bitcoin.org/bitcoin.pdf (consulté 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (consulté 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). publié 2020-01-19. https://bips.dev/340/ (consulté 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). publié 2020-01-19. https://bips.dev/341/ (consulté 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). publié 2024-12-18. https://bips.dev/360/ (consulté 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. publié 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (consulté 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. publié 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (consulté 2026-12-06; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Bitcoin." Version e3507c5b, 2026-12-06. https://mimirwiki.com/fr/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/fr/wiki/bitcoin](https://mimirwiki.com/fr/wiki/bitcoin)
