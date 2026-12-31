---
title: "Cryptographie post-quantique"
subtitle: "chiffrements abandonnés, dates et remplaçants"
canonical_url: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
language: fr
page_class: concept
revision_sha256: b6071af21504907a809e1d4e294a3a00677c38d1db063ef7401dd638a48d7044
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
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

> La cryptographie post-quantique (PQC) est un chiffrement conçu pour résister aux ordinateurs quantiques. Selon le calendrier du NIST du 30 décembre 2026, les courbes répandues P-256 et Ed25519 ne sont autorisées pour de nouveaux usages que jusqu'au 31 décembre 2027. Le NIST prévoit de rendre RSA obsolète après le 31 décembre 2028 et d'interdire le chiffrement à clé publique vulnérable à l'informatique quantique après le 31 décembre 2032. Les normes de remplacement sont ML-KEM, ML-DSA et SLH-DSA. Ce calendrier remplace les échéances d'octobre 2026 fixées à 2030 et 2035. Les organisations peuvent continuer d'utiliser AES.

La cryptographie post-quantique (PQC) est un ensemble de méthodes de chiffrement et de signature numérique conçues pour résister aux attaques des ordinateurs actuels comme des futurs ordinateurs quantiques. La cryptographie à clé publique permet à deux ordinateurs de convenir d'une clé secrète partagée ou de se vérifier mutuellement, et la PQC remplace les anciennes méthodes à clé publique que de futurs ordinateurs quantiques pourraient casser. L'Institut national des normes et de la technologie des États-Unis (National Institute of Standards and Technology, NIST), l'agence fédérale de normalisation, a publié ses trois premières normes finales de PQC en août 2024.

**Aussi connu sous le nom de:** PQC, Cryptographie résistante aux ordinateurs quantiques, NIST PQC

## Faits clés

- **Premières normes PQC du NIST:** ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205), 13 août 2024 [4]
- **Date limite de nouvel usage pour P-256 et Ed25519:** Interdits après le 31 décembre 2027 (obsolètes en décembre 2026) (au 2026-12-30) [1]
- **Date d'obsolescence de RSA:** Obsolète après le 31 décembre 2028 (2048 bits ou plus) (au 2026-12-30) [2]
- **Objectif d'abandon complet:** Interdiction prévue après le 31 décembre 2032 (au 2026-12-30) [1]
- **Statut d'AES et de SHA-2:** AES ainsi que SHA-256, SHA-384 et SHA-512 restent acceptables (au 2026-12-30) [10]
- **Échéances fédérales prioritaires:** Échange de clés d'ici le 31 déc. 2030 ; signatures d'ici le 31 déc. 2031 (EO 14412) [6]

## Informations de base

- **Abréviation:** PQC [1]
- **Organisme de normalisation:** National Institute of Standards and Technology (NIST) [4]
- **Norme d'échange de clés:** ML-KEM (FIPS 203) [1]
- **Norme de signature sur réseaux euclidiens:** ML-DSA (FIPS 204) [1]
- **Norme de signature fondée sur le hachage:** SLH-DSA (FIPS 205) [1]
- **Premières normes publiées:** 13 août 2024 [4]
- **Calendrier révisé du NIST:** 30 décembre 2026 [1]
- **Rendus obsolètes immédiatement:** Courbes elliptiques de moins de 384 bits (y compris P-256 et Ed25519) (au 2026-12-30) [1]
- **Interdits immédiatement:** Signature DSA ; Diffie-Hellman sur corps finis avec paramètres de type FIPS 186 (au 2026-12-30) [10]
- **P-256 et Ed25519 interdits:** Après le 31 décembre 2027 (exception pour la vérification d'anciennes signatures) (au 2026-12-30) [1]
- **RSA et P-384+ rendus obsolètes:** Après le 31 décembre 2028 (au 2026-12-30) [1]
- **Interdiction générale prévue:** Après le 31 décembre 2032 (au 2026-12-30) [1]
- **Chiffrement inchangé:** AES (FIPS 197) reste acceptable pour tous les usages (au 2026-12-30) [2]
- **Prise en charge de l'échange de clés par les navigateurs:** Chrome 131+, Edge 131+, Firefox 132+ (ordinateur), Safari 26+ (au 2026-06-24) [11]

## Ce qu'est la cryptographie post-quantique

La cryptographie post-quantique (PQC) protège les messages et les comptes numériques contre les attaques provenant aussi bien des ordinateurs actuels que des futurs ordinateurs quantiques.[5] La sécurité quotidienne en ligne repose sur la cryptographie à clé publique.[5] La cryptographie à clé publique permet à deux ordinateurs de convenir d'une clé secrète partagée ou de confirmer leur identité respective lors de leur première connexion.[5]

Parmi les méthodes courantes à clé publique figurent RSA et la cryptographie sur les courbes elliptiques, qui comprend des courbes largement utilisées nommées P-256 et Ed25519.[1] Les sites web et les applications emploient également des signatures numériques, qui sont des valeurs prouvant l'identité de l'expéditeur des données et démontrant que le contenu est resté intact.[5]

Les chercheurs avertissent qu'un futur ordinateur quantique pourrait résoudre les problèmes mathématiques sous-jacents au chiffrement RSA et aux courbes elliptiques beaucoup plus rapidement que les ordinateurs ordinaires.[1][5] Les agences de sécurité évoquent également les attaques de type « récolter maintenant, déchiffrer plus tard » (harvest now, decrypt later), dans lesquelles des attaquants sauvegardent aujourd'hui des données chiffrées pour les déverrouiller ultérieurement à l'aide d'un ordinateur quantique.[5][6] Afin de s'y préparer à l'avance, l'Institut national des normes et de la technologie des États-Unis (National Institute of Standards and Technology, NIST), l'agence fédérale de normalisation, a publié ses trois premières normes finales de PQC le 13 août 2024.[4]

## Calendrier de cryptographie post-quantique du NIST

Le 30 décembre 2026, le NIST a mis à jour ses pages consacrées aux transitions d'algorithmes cryptographiques (Cryptographic Algorithm Transitions) avec un calendrier accéléré pour l'abandon du chiffrement à clé publique vulnérable à l'informatique quantique.[1][2] Le tableau ci-dessous résume les dates de statut du NIST au 30 décembre 2026.[1][2][10]

| Échéance | Algorithme | Statut |
| --- | --- | --- |
| Maintenant (décembre 2026) | Cryptographie sur les courbes elliptiques de moins de 384 bits (y compris P-256 et Ed25519) | Obsolète (deprecated) |
| Maintenant (décembre 2026) | Signatures numériques DSA | Interdit (disallowed) |
| Maintenant (décembre 2026) | Diffie-Hellman sur corps finis avec paramètres de type FIPS 186 | Interdit |
| Après le 31 décembre 2027 | Cryptographie sur les courbes elliptiques de moins de 384 bits | Interdit (à l'exception de la vérification d'anciennes signatures et de la lecture d'anciennes données protégées) |
| Après le 31 décembre 2028 | RSA (2048 bits ou plus) et courbes elliptiques de 384 bits ou plus (P-384 et au-delà) | Obsolète |
| Après le 31 décembre 2032 | Tout chiffrement à clé publique vulnérable à l'informatique quantique | Interdiction prévue |

Le NIST définit précisément chaque statut dans son guide de transition.[2] « Obsolète » signifie qu'une organisation peut encore utiliser l'algorithme, mais que celui-ci comporte un risque de sécurité que l'utilisateur doit évaluer.[2] « Interdit » signifie qu'une organisation ne peut plus utiliser l'algorithme à cette fin.[2] L'usage hérité (legacy use) autorise la vérification d'anciennes signatures ou le recalcul de clés uniquement pour des données que les systèmes ont protégées antérieurement.[2]

Ce calendrier du 30 décembre remplace l'ancien plan figurant dans le rapport interne du NIST (NIST Internal Report, IR) 8547 du 27 octobre 2026.[1][9] Ce rapport d'octobre avait fixé l'obsolescence de RSA et de la cryptographie sur les courbes elliptiques après 2030 et leur interdiction après 2035.[9] Le NIST a indiqué le 30 décembre 2026 que les statuts et les dates figurant sur sa page consacrée aux transitions remplacent les lignes directrices de la publication SP 800-131A et du rapport NIST IR 8547.[1]

## Ce qui remplace l'ancien chiffrement dans la cryptographie post-quantique

Le NIST a publié trois normes post-quantiques finales le 13 août 2024 pour remplacer l'échange de clés et les signatures numériques vulnérables à l'informatique quantique.[4] Le tableau ci-dessous associe les tâches de sécurité courantes aux anciens algorithmes et à leurs remplaçants définis par le NIST.[1][2][4]

| Tâche | Algorithme actuel | Norme de remplacement |
| --- | --- | --- |
| Établissement d'une clé secrète partagée | Diffie-Hellman sur courbes elliptiques (ECDH), RSA | ML-KEM (FIPS 203) |
| Signatures numériques | ECDSA, Ed25519, RSA | ML-DSA (FIPS 204) |
| Signatures numériques fondées sur le hachage | ECDSA, Ed25519, RSA | SLH-DSA (FIPS 205) |
| Chiffrement de données avec une clé partagée | AES | Conserver AES |

ML-KEM (FIPS 203) et ML-DSA (FIPS 204) reposent sur des problèmes mathématiques de réseaux euclidiens, tandis que SLH-DSA (FIPS 205) s'appuie sur des fonctions de hachage.[4][5] Ces deux familles mathématiques sont conçues pour rester difficiles à résoudre tant pour les ordinateurs classiques que pour les ordinateurs quantiques.[5]

Les organisations n'ont pas besoin de remplacer le chiffrement symétrique qui verrouille les données stockées ou le trafic réseau à l'aide d'une clé partagée.[2] Le NIST maintient AES (FIPS 197) comme acceptable pour tous les usages au 30 décembre 2026.[2] Le NIST maintient également les fonctions de hachage SHA-256, SHA-384 et SHA-512 comme acceptables pour tous les usages.[10]

## Ce que les agences américaines conseillent de migrer en priorité vers la cryptographie post-quantique

Le 30 décembre 2026, cinq agences gouvernementales américaines ont publié une déclaration conjointe de suivi sur la cryptographie post-quantique.[3] La déclaration énumère ces cinq agences.[3]

- **ODNI:** Bureau du directeur du renseignement national (Office of the Director of National Intelligence), qui coordonne le renseignement américain.[3]
- **ONCD:** Bureau du directeur national de la cybersécurité (Office of the National Cyber Director), le bureau de la Maison-Blanche chargé de la politique cyber.[3]
- **NSA:** Agence nationale de la sécurité (National Security Agency), l'agence américaine du renseignement de défense.[3]
- **CISA:** Agence de cybersécurité et de sécurité des infrastructures (Cybersecurity and Infrastructure Security Agency), l'agence fédérale de cyberdéfense.[3]
- **NIST:** Institut national des normes et de la technologie (National Institute of Standards and Technology), l'agence fédérale de normalisation.[3]

La déclaration conjointe a identifié deux niveaux d'urgence pour les systèmes sensibles.[3]

- **Atténuation immédiate (les plus vulnérables) :** DSA, les groupes Diffie-Hellman obsolètes tels que les groupes IKE 22, 23 et 24, ainsi que la cryptographie à base de couplages sur courbes elliptiques.[3]
- **Transition rapide :** La cryptographie sur courbes elliptiques définies sur un corps premier autres que P-384 ou P-521, notamment ECDH P-256, ECDSA P-256 et Ed25519.[3]

Les agences ont conseillé aux organisations d'accorder la priorité aux actifs de grande valeur et aux données qui doivent rester secrètes pendant de nombreuses années.[3] Elles ont également mis en avant les clés utilisées pour les systèmes d'authentification et de confiance ainsi que les systèmes exposés à Internet.[3] Cette déclaration constitue un avis adressé au secteur privé : elle précise que les agences conseillent et encouragent vivement la migration.[3]

Les agences fédérales américaines sont déjà soumises à des échéances formelles en vertu du décret présidentiel 14412 (Executive Order 14412), signé le 22 juin 2026.[6] Ce décret impose aux agences fédérales de faire passer leurs actifs de grande valeur et leurs systèmes à fort impact à un échange de clés PQC d'ici le 31 décembre 2030.[6] Les agences doivent faire passer ces mêmes systèmes aux signatures numériques PQC d'ici le 31 décembre 2031.[6] Les systèmes de sécurité nationale suivent la suite d'algorithmes Commercial National Security Algorithm (CNSA) 2.0 de la NSA, en utilisant CNSA 1.0 jusqu'à ce que CNSA 2.0 soit prêt.[3]

## Pourquoi les échéances de la cryptographie post-quantique ont été avancées et ce que font les utilisateurs quotidiens

En 2026, des laboratoires américains d'IA de pointe ont divulgué des faiblesses mathématiques dans certains chiffrements traditionnels à clé publique, ce qui a donné lieu à une déclaration conjointe de la Maison-Blanche le 2 décembre 2026.[1][3][7] Le 5 décembre 2026, OpenAI et Anthropic ont déclaré que les tests de modèles d'IA non publiés avaient mis au jour des faiblesses mathématiques préexistantes dans certains mécanismes cryptographiques d'Internet.[8] Les deux entreprises ont signalé ces découvertes au gouvernement américain.[8] Toutes deux ont affirmé que ces résultats ne représentent aucune menace immédiate pour le public et n'affectent pas les normes PQC du NIST, tout en ne divulguant ni les méthodes d'attaque ni les dates de découverte.[8]

Le NIST a évalué ces travaux de recherche et a déclaré le 30 décembre 2026 qu'il gardait toute confiance dans ses normes PQC finalisées.[1] Dans le même temps, les agences américaines ont exhorté les organisations à passer à la PQC avec une urgence accrue et des priorités claires.[3] Le NIST souligne que personne ne sait quand apparaîtra un ordinateur quantique capable de casser le chiffrement actuel.[5] Les estimations des experts vont de quelques années à quelques décennies.[5]

Pour les internautes au quotidien, les principaux navigateurs et systèmes d'exploitation intègrent déjà par défaut l'échange de clés post-quantique lorsque le site web de destination prend également en charge la PQC.[9][11] La documentation de Cloudflare mise à jour le 24 juin 2026 recense la prise en charge par défaut de l'échange de clés post-quantique dans les principaux navigateurs.[11]

- **Chrome:** Version 131 et versions ultérieures.[11]
- **Edge:** Version 131 et versions ultérieures.[11]
- **Firefox:** Version 132 et versions ultérieures sur ordinateur.[11]
- **Safari:** Version 26 et versions ultérieures, y compris sur iOS 26 et macOS 26.[11]

Les signatures numériques post-quantiques restent en phase de planification pour Chrome et ne sont pas encore déployées dans Safari, Edge ou Firefox.[11] Les personnes qui utilisent ces versions de navigateur ou des versions plus récentes bénéficient de l'échange de clés post-quantique sans modifier aucun paramètre.[11]

## Questions fréquentes

### Qu'est-ce que la cryptographie post-quantique ?

La cryptographie post-quantique (PQC) est un ensemble d'algorithmes de chiffrement et de signature numérique conçus pour résister aux attaques des ordinateurs actuels comme des futurs ordinateurs quantiques. Le NIST a publié ses trois premières normes finales de PQC en août 2024 afin de remplacer d'anciens chiffrements à clé publique tels que RSA et la cryptographie sur les courbes elliptiques. [1][4][5]

### Quand P-256 et Ed25519 cesseront-ils d'être autorisés selon le calendrier post-quantique du NIST ?

Selon le calendrier post-quantique du NIST du 30 décembre 2026, P-256 et Ed25519 seront interdits pour les nouvelles signatures et les nouveaux échanges de clés après le 31 décembre 2027. Le NIST a déjà marqué les courbes elliptiques de moins de 384 bits comme obsolètes en décembre 2026, ne laissant autorisés après 2027 que la vérification d'anciennes signatures et l'accès aux anciennes données protégées. [1][2]

### Quand le NIST retirera-t-il RSA au profit de la cryptographie post-quantique ?

Le NIST prévoit de marquer les clés RSA de 2048 bits ou plus comme obsolètes après le 31 décembre 2028 et d'interdire tout chiffrement à clé publique vulnérable à l'informatique quantique après le 31 décembre 2032. Ce calendrier du 30 décembre 2026 remplace le plan d'octobre 2026 du NIST, qui avait fixé l'obsolescence après 2030 et l'interdiction après 2035. [1][2][9]

### Qu'est-ce qui remplace RSA et les courbes elliptiques dans la cryptographie post-quantique ?

Le NIST remplace l'échange de clés reposant sur RSA et les courbes elliptiques par ML-KEM (FIPS 203), et remplace les signatures numériques reposant sur RSA et les courbes elliptiques par ML-DSA (FIPS 204) ou SLH-DSA (FIPS 205). Le NIST a finalisé ces trois normes le 13 août 2024. [1][4]

### La cryptographie post-quantique remplace-t-elle AES ?

La cryptographie post-quantique ne remplace pas AES, car AES chiffre les données à l'aide d'une clé symétrique partagée plutôt qu'avec des mathématiques à clé publique. Le NIST répertorie AES (FIPS 197) comme acceptable pour tous les usages au 30 décembre 2026, tout comme les fonctions de hachage SHA-256, SHA-384 et SHA-512. [2][10]

### Les internautes ordinaires doivent-ils faire quelque chose concernant la cryptographie post-quantique ?

Les internautes ordinaires qui utilisent un navigateur récent bénéficient déjà de la cryptographie post-quantique sans modifier aucun paramètre. Chrome 131+, Edge 131+, Firefox 132+ sur ordinateur et Safari 26+ activent par défaut l'échange de clés post-quantique, qui fonctionne dès lors que le serveur du site web le prend également en charge. [9][11]

## Phrases citables

- Le NIST a finalisé ses trois premières normes de cryptographie post-quantique, ML-KEM (FIPS 203), ML-DSA (FIPS 204) et SLH-DSA (FIPS 205), le 13 août 2024. [4]
- Le 30 décembre 2026, le NIST a rendu obsolète la cryptographie sur les courbes elliptiques de moins de 384 bits, y compris P-256 et Ed25519, et en a fixé l'interdiction pour tout nouvel usage après le 31 décembre 2027. [1][2]
- Selon le calendrier du NIST du 30 décembre 2026, RSA (2048 bits ou plus) et les courbes elliptiques de 384 bits ou plus deviennent obsolètes après le 31 décembre 2028, et l'interdiction des algorithmes à clé publique vulnérables à l'informatique quantique est prévue après le 31 décembre 2032. [1][2]
- Le NIST a déclaré le 30 décembre 2026 que son calendrier mis à jour des transitions d'algorithmes cryptographiques remplace les lignes directrices de transition fixées à 2030 et 2035 dans le rapport NIST IR 8547 et la publication SP 800-131A. [1][9]
- Le NIST répertorie AES (FIPS 197) ainsi que les fonctions de hachage SHA-256, SHA-384 et SHA-512 comme acceptables pour tous les usages au 30 décembre 2026. [2][10]
- Le 30 décembre 2026, l'ODNI, l'ONCD, la NSA, la CISA et le NIST ont conseillé une atténuation immédiate concernant DSA, les groupes Diffie-Hellman obsolètes et la cryptographie sur courbes elliptiques à base de couplages. [3]
- Le décret présidentiel 14412 (Executive Order 14412), signé le 22 juin 2026, ordonne aux agences fédérales américaines de faire passer leurs actifs de grande valeur et leurs systèmes à fort impact à l'échange de clés post-quantique d'ici le 31 décembre 2030 et aux signatures numériques d'ici le 31 décembre 2031. [6]
- Le 5 décembre 2026, OpenAI et Anthropic ont déclaré conjointement que les faiblesses mathématiques découvertes lors des tests de modèles non publiés n'affectent pas les normes post-quantiques du NIST et ne posent aucune menace immédiate pour le public. [8]

## Chronologie

- 2024-08-13: Le NIST publie ses trois premières normes finales de cryptographie post-quantique : ML-KEM (FIPS 203), ML-DSA (FIPS 204) et SLH-DSA (FIPS 205). [4]
- 2026-06-22: La Maison-Blanche publie le décret présidentiel 14412 (Executive Order 14412), fixant à 2030 et 2031 les échéances de migration post-quantique pour les systèmes fédéraux américains prioritaires. [6]
- 2026-10-27: Le NIST publie le rapport final IR 8547, fixant initialement l'obsolescence après 2030 et l'interdiction après 2035 pour le chiffrement à clé publique vulnérable à l'informatique quantique. [9]
- 2026-12-02: La Maison-Blanche publie une déclaration conjointe sur les avancées récentes en matière de capacités cryptographiques et de cybersécurité. [7]
- 2026-12-05: Anthropic et OpenAI signalent conjointement avoir découvert des faiblesses mathématiques dans certains mécanismes cryptographiques d'Internet lors de tests de modèles non publiés, tout en précisant que les normes PQC du NIST ne sont pas affectées. [8]
- 2026-12-30: Le NIST publie son calendrier accéléré de transition des algorithmes pour 2027, 2028 et 2032, et cinq agences américaines publient des priorités de migration complémentaires. [1][2][3]

## Sources

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). publié 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (consulté 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). publié 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (consulté 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). publié 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (consulté 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). publié 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (consulté 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (consulté 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. publié 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (consulté 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publié 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (consulté 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publié 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (consulté 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. publié 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (consulté 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. publié 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (consulté 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. publié 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (consulté 2026-12-31; tier 3: official site)

## Citer cette page

Mimirwiki. "Cryptographie post-quantique." Version b6071af2, 2026-12-31. https://mimirwiki.com/fr/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/fr/wiki/post-quantum-cryptography](https://mimirwiki.com/fr/wiki/post-quantum-cryptography)
