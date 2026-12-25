---
title: "Shai-Hulud (ver de chaîne d'approvisionnement)"
subtitle: "Famille de vers auto-propagateurs de chaîne d'approvisionnement logicielle ciblant npm, GitHub et les identifiants de développeurs"
canonical_url: https://mimirwiki.com/fr/wiki/shai-hulud
language: fr
page_class: entity
revision_sha256: c377d118b6b2cc2682ed52597bf34fa3cc8ff7fecfb464780729d237e8d26a7b
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/shai-hulud.md
  txt: https://mimirwiki.com/fr/wiki/shai-hulud.txt
  json: https://mimirwiki.com/fr/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/fr/wiki/shai-hulud.jsonld
translations:
  en: https://mimirwiki.com/wiki/shai-hulud
  ko: https://mimirwiki.com/ko/wiki/shai-hulud
  ja: https://mimirwiki.com/ja/wiki/shai-hulud
  zh: https://mimirwiki.com/zh/wiki/shai-hulud
  es: https://mimirwiki.com/es/wiki/shai-hulud
  de: https://mimirwiki.com/de/wiki/shai-hulud
  pt: https://mimirwiki.com/pt/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  it: https://mimirwiki.com/it/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/fr/wiki/shai-hulud](https://mimirwiki.com/fr/wiki/shai-hulud)

# Shai-Hulud (ver de chaîne d'approvisionnement)

> Shai-Hulud est une famille de vers auto-propagateurs de chaîne d'approvisionnement apparue en septembre 2025, qui dérobe des identifiants npm, GitHub et cloud afin d'infecter automatiquement d'autres paquets. Les vagues ultérieures ont inclus Shai-Hulud 2.0, Mini Shai-Hulud (npm et PyPI) ainsi que ChainDrop en août 2026. L'attribution complète des auteurs reste non confirmée, et les défenseurs recommandent de désactiver les scripts d'installation, de renouveler les secrets et d'utiliser des jetons à courte durée de vie.

Shai-Hulud est une famille de vers auto-propagés de chaîne d'approvisionnement logicielle observée pour la première fois en septembre 2025, ciblant l'écosystème de paquets npm et les pipelines CI/CD des développeurs. Plutôt que de s'appuyer uniquement sur du typosquattage isolé, les variantes récoltent des identifiants de développeurs, de dépôts et de services cloud sur les machines infectées ou les exécuteurs de compilation, puis republient automatiquement des versions compromises des paquets en aval accessibles grâce à ces jetons. Entre la fin de 2025 et août 2026, les chercheurs en sécurité ont documenté plusieurs vagues, notamment Shai-Hulud 2.0, Mini Shai-Hulud (couvrant à la fois npm et PyPI) et la campagne ChainDrop d'août 2026. La paternité globale de ces campagnes reste non confirmée, bien que l'Unit 42 de Palo Alto Networks ait attribué les vagues de Mini Shai-Hulud de mai 2026 à TeamPCP tout en soulignant que l'activité d'imitateurs complique l'attribution.

**Aussi connu sous le nom de:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## Faits clés

- **Première vague observée:** 15 septembre 2025 (plus de 180 paquets npm en 24 h) [2]
- **Ampleur de la vague ChainDrop:** Plus de 400 paquets distincts (Veracode/Unit 42) / plus de 1 300 versions de paquets (CSA) (au 2026-08-06) [1]
- **Écosystèmes touchés:** npm (toutes les vagues) ; PyPI également touché lors de Mini Shai-Hulud en mai 2026 [3]
- **Statut de l'attribution:** Non confirmée dans l'ensemble ; l'Unit 42 a attribué les vagues de mai 2026 à TeamPCP (au 2026-07-15) [4]

## Informations de base

- **Catégorie:** Famille de vers auto-propagateurs de chaîne d'approvisionnement logicielle [1]
- **Première vague documentée:** 2025-09-15 (npm) [2]
- **Vagues nommées:** Shai-Hulud, Shai-Hulud 2.0, Shai-Hulud: The Third Coming, Mini Shai-Hulud, ChainDrop [1]
- **Registres ciblés:** npm (principal), PyPI (vague de mai 2026) [3]
- **Étape d'exécution:** Scripts de cycle de vie des paquets (postinstall / preinstall) [2]
- **Cibles principales:** Jetons npm, jetons GitHub, identifiants cloud/CI/CD, hooks d'IDE locaux [6]
- **Attribution:** Non confirmée dans l'ensemble ; imitateurs signalés [4]
- **Principaux organismes rapporteurs:** CSA Singapour, AWS Security, Microsoft, Unit 42, Veracode [1]

## Variantes de Shai-Hulud et chronologie des campagnes documentées

Les avis de sécurité distinguent plusieurs vagues entre septembre 2025 et août 2026, en relevant des différences dans les indicateurs d'ampleur (paquets distincts par rapport aux versions publiées) ainsi que dans la manière dont les chercheurs classent les variantes ultérieures.[1][3][4]

| Campagne / nom | Période signalée | Périmètre rapporté par les sources | Classification dans la source |
| --- | --- | --- | --- |
| Shai-Hulud (initiale) | 15 septembre 2025 | Plus de 180 paquets npm en 24 heures (AWS) | Première vague de ver auto-propagateur (faisant suite à la compromission distincte de Chalk/Debug du 8 sept. touchant 18 paquets) |
| Shai-Hulud 2.0 | Du 24 nov. au 1er déc. 2025 | Des centaines de paquets npm, incluant des comptes de mainteneurs liés à Zapier, PostHog et Postman (Microsoft) | Deuxième vague majeure ajoutant l'exécution `preinstall` et des charges utiles basées sur Bun |
| Shai-Hulud: The Third Coming | Débutée le 22 avril 2026 | Relevée par l'Unit 42 (nombre de paquets non précisé dans le résumé) | Campagne distincte d'avril 2026 faisant référence au nom Shai-Hulud |
| Mini Shai-Hulud | 29 avril et 11 mai 2026 | Plus de 170 paquets npm et 2 paquets PyPI répartis sur 404 versions (Microsoft) | Résurgence suivie par Microsoft touchant simultanément npm et PyPI |
| ChainDrop | Début août 2026 (avis du 6 août) | Plus de 400 paquets distincts (Veracode, Unit 42) ou plus de 1 300 versions de paquets / 2 milliards de téléchargements mensuels (CSA Singapour), dont `keyv`, `cacheable`, `flat-cache` | La CSA la qualifie de « variante issue de la famille de logiciels malveillants Shai-Hulud » ; Veracode cite Microsoft l'identifiant comme une « variante de Mini Shai-Hulud » |

L'attribution globale de la vague initiale de Shai-Hulud, de Shai-Hulud 2.0 et de ChainDrop n'est pas confirmée dans les avis examinés.[1][2][3] L'Unit 42 de Palo Alto Networks a attribué deux vagues de Mini Shai-Hulud de mai 2026 à `TeamPCP`, tout en avertissant que l'activité d'imitateurs rend toute attribution ultérieure de plus en plus difficile.[4]

## Mécanisme conceptuel et évolution de Shai-Hulud

Contrairement aux paquets ponctuels de typosquatting, un ver de chaîne d'approvisionnement détourne les processus standards d'installation de paquets et les identités de mainteneurs de confiance.[2][5]

- **Déclenchement initial lors de l'installation :** Les premières infections de septembre 2025 exploitaient des hooks `postinstall`, tandis que Shai-Hulud 2.0, Mini Shai-Hulud et ChainDrop se sont orientés vers des scripts de cycle de vie `preinstall` ou des dépendances optionnelles, afin que le code s'exécute automatiquement lors de l'installation habituelle des dépendances, avant même le lancement des tests ou des revues de code.[2][3][6]
- **Collecte d'identifiants :** Une fois exécutées sur le poste de travail d'un développeur ou sur un agent d'exécution CI/CD, les variantes analysent les fichiers, les points de terminaison de métadonnées cloud ou (dans le cas de ChainDrop, selon l'Unit 42) la mémoire vive de l'agent de compilation à la recherche de jetons de publication npm, de jetons GitHub, d'identifiants cloud, de secrets Kubernetes/Vault et de clés SSH.[3][5][6]
- **Auto-propagation et persistance :** Les jetons de publication récupérés servent à télécharger des paquets légitimes en aval, à y injecter le chargeur sans altérer visiblement le fonctionnement attendu, à incrémenter le numéro de version corrective (patch) et à les republier.[5][6] Les variantes ultérieures ont également établi une persistance au sein des outils locaux de développement tels que les hooks de configuration de VS Code ou de Claude Code, créé des dépôts GitHub de repli pour l'exfiltration (usurpant parfois le nom de développeurs connus dans les métadonnées de commits ou affichant des descriptions mentionnant Shai-Hulud) et, dans le cas de ChainDrop, interrogé des contrats intelligents Ethereum afin de localiser dynamiquement l'infrastructure de commande et de contrôle.[1][3][5][6]

Veracode a par ailleurs signalé que plusieurs vagues de ChainDrop comportaient des signatures de provenance ou SLSA valides, démontrant que la seule présence d'une signature ne suffit pas à détecter des versions compromises publiées à l'aide d'identifiants de mainteneurs dérobés.[5]

## Contrôles défensifs et recommandations de réponse aux incidents face à Shai-Hulud

Les avis publiés par la CSA Singapour, AWS Security, Microsoft, l'Unit 42 de Palo Alto Networks et Veracode convergent vers des contrôles préventifs multicouches et un confinement rapide des identifiants, plutôt que de s'appuyer uniquement sur des analyses ponctuelles de vulnérabilités.[1][2][3][4][5][6]

- **Contrôle d'exécution et hygiène des dépendances :** Désactiver les scripts automatiques de cycle de vie lors de l'installation (`--ignore-scripts`) lorsque cela est possible, imposer des fichiers de verrouillage de dépendances (lockfiles) épinglés sur des versions vérifiées ou des hachages SHA de commits, appliquer des périodes de temporisation (cooldown) avant d'adopter des versions fraîchement publiées, tenir à jour les nomenclatures logicielles et de pipelines (SBOM et PBOM), et exécuter en continu des analyses de composition logicielle (SCA) ou des pare-feu de paquets sur l'ensemble des dépôts et pipelines CI/CD.[1][5][6]
- **Durcissement des identifiants :** Éliminer les jetons cloud et de publication à longue durée de vie au profit d'une authentification OpenID Connect (OIDC) à courte durée de vie et de la publication approuvée npm (trusted publishing), appliquer le principe du moindre privilège aux identités CI/CD, et imposer une authentification multifacteur résistante à l'hameçonnage (telle que WebAuthn plutôt que les seuls codes TOTP) ainsi que la vérification des signatures de commits.[2][3][6]
- **Confinement et remédiation après exposition :** Considérer tout poste de travail ou agent de compilation ayant installé un paquet touché comme potentiellement compromis ; l'isoler et le reconstruire à partir de sources saines, révoquer et renouveler immédiatement tous les secrets npm, GitHub, cloud, SSH, Kubernetes et Vault accessibles, et auditer les dépôts GitHub, les flux de travail Actions ainsi que les hooks d'outils de développement afin de détecter des ajouts non autorisés ou des dépôts portant des marqueurs Shai-Hulud.[1][2][3][5]
- **Surveillance du trafic sortant et de l'exécution :** Restreindre le trafic réseau sortant (egress) des agents CI/CD, utiliser des agents de compilation éphémères, et corréler la télémétrie des postes, des conteneurs et de l'exécution afin de détecter les lancements inattendus de scripts ou les anomalies d'accès aux secrets.[3][6]

## Limites des signalements et éléments non confirmés concernant Shai-Hulud

Au 23 décembre 2026, plusieurs éléments publics clés demeurent non confirmés dans les avis officiels.[1][4] Premièrement, aucun acte d'accusation judiciaire ni aucune attribution conjointe concluante n'identifie les opérateurs derrière le ver initial Shai-Hulud de septembre 2025, Shai-Hulud 2.0 ou la campagne ChainDrop d'août 2026, et l'Unit 42 a spécifiquement souligné que l'activité d'imitateurs brouille l'attribution.[1][4] Deuxièmement, le montant total des pertes financières subies par les organisations touchées à travers le monde n'est pas compilé publiquement dans les avis examinés.[1][5]

Troisièmement, le nombre de paquets signalés varie selon que les avis comptabilisent les paquets distincts (par exemple, plus de 400 chez Veracode et l'Unit 42 pour ChainDrop) ou les versions individuelles publiées (plus de 1 300 versions de paquets selon la CSA Singapour), et les sources examinées n'annoncent aucun calendrier ferme pour un blocage entièrement automatisé des paquets malveillants sur npm et PyPI.[1][5][6]

## Questions fréquentes

### ChainDrop est-il considéré comme faisant partie de la famille Shai-Hulud ?

Oui, selon la formulation des avis officiels. La CSA Singapour décrit ChainDrop comme une variante auto-propagatrice issue de la famille de logiciels malveillants Shai-Hulud, et Veracode cite Microsoft Threat Intelligence qui l'identifie comme une variante de Mini Shai-Hulud. [1][5]

### Qui est derrière Shai-Hulud et ChainDrop ?

L'attribution globale pour la vague initiale de Shai-Hulud, Shai-Hulud 2.0 et ChainDrop reste non confirmée dans les avis examinés. L'Unit 42 de Palo Alto Networks a attribué les vagues de Mini Shai-Hulud de mai 2026 à TeamPCP tout en avertissant que l'activité d'imitateurs complique les attributions futures. [1][4]

### Les signatures de provenance ou SLSA garantissent-elles qu'un paquet est protégé contre ChainDrop ?

Non. Veracode a rapporté que des signatures de provenance/SLSA valides figuraient sur plusieurs vagues de ChainDrop, car des identifiants légitimes de mainteneurs avaient été utilisés pour publier les mises à jour malveillantes. [5]

### Quelles sont les défenses prioritaires recommandées par les agences de sécurité ?

Les principales recommandations consistent à désactiver les scripts de cycle de vie à l'installation (`--ignore-scripts`), épingler les dépendances et appliquer des délais de temporisation sur les paquets, passer à des jetons OIDC à courte durée de vie ou à la publication approuvée npm avec authentification à deux facteurs WebAuthn, isoler et reconstruire les agents CI/CD compromis, et renouveler immédiatement tous les jetons et secrets cloud accessibles. [1][2][3][6]

## Phrases citables

- Le ver npm initial Shai-Hulud est apparu le 15 septembre 2025, compromettant plus de 180 paquets npm en 24 heures selon AWS Security. [2]
- Microsoft a documenté Shai-Hulud 2.0 (du 24 novembre au 1er décembre 2025) ainsi que la résurgence de Mini Shai-Hulud du 11 mai 2026 touchant plus de 170 paquets npm et 2 paquets PyPI à travers 404 versions malveillantes. [3]
- La CSA Singapour classe ChainDrop (août 2026) comme une variante de la famille Shai-Hulud affectant plus de 1 300 versions de paquets npm cumulant 2 milliards de téléchargements mensuels ; Veracode et l'Unit 42 citent plus de 400 paquets distincts. [1][5][6]
- L'attribution globale de Shai-Hulud et de ChainDrop n'est pas confirmée, bien que l'Unit 42 ait attribué les vagues de Mini Shai-Hulud de mai 2026 à TeamPCP tout en relevant une activité d'imitateurs. [4]
- Veracode a signalé que plusieurs vagues de ChainDrop portaient des signatures de provenance/SLSA valides, de sorte que la seule vérification des signatures n'a pas empêché la compromission. [5]
- Les défenseurs recommandent de désactiver les scripts de cycle de vie (`--ignore-scripts`), de renouveler les identifiants exposés, d'adopter des jetons OIDC à courte durée de vie et la publication approuvée avec authentification à deux facteurs WebAuthn, et d'imposer des agents CI/CD éphémères ainsi qu'un suivi SBOM/PBOM. [1][2][3][6]

## Chronologie

- 2025-09-08: Une compromission distincte de mainteneurs npm sur Chalk/Debug touche 18 paquets (une semaine avant Shai-Hulud). [2]
- 2025-09-15: Le ver npm auto-propagateur initial Shai-Hulud compromet plus de 180 paquets en 24 heures. [2]
- 2025-11-24: Shai-Hulud 2.0 commence à utiliser des hooks preinstall et des charges utiles basées sur Bun (observé jusqu'au 1er décembre 2025). [3]
- 2026-04-22: L'Unit 42 observe une campagne utilisant la chaîne 'Shai-Hulud: The Third Coming', suivie de Mini Shai-Hulud le 29 avril. [4]
- 2026-05-11: Microsoft documente la résurgence de Mini Shai-Hulud touchant à la fois npm et PyPI (404 versions malveillantes). [3]
- 2026-08-06: La CSA Singapour publie l'avis AD-2026-009 sur la variante ChainDrop affectant keyv et des paquets npm associés. [1]

## Sources

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). publié 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (consulté 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. publié 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (consulté 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. publié 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (consulté 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. publié 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (consulté 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. publié 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (consulté 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. publié 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (consulté 2026-12-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Shai-Hulud (ver de chaîne d'approvisionnement)." Version c377d118, 2026-12-23. https://mimirwiki.com/fr/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/fr/wiki/shai-hulud](https://mimirwiki.com/fr/wiki/shai-hulud)
