---
title: "Java4Shell (CVE-2026-114938)"
subtitle: "Débordement critique de tampon dans le tas lors du décodage Base64 par l’intrinsèque AVX-512 VBMI du compilateur JIT C2 d’OpenJDK HotSpot sur x86-64"
canonical_url: https://mimirwiki.com/fr/wiki/java4shell
language: fr
page_class: concept
revision_sha256: 3b7abad691a006dcabde6e18e50c5c16b6353fd336a5d557f922a171c95fd9f4
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/java4shell.md
  txt: https://mimirwiki.com/fr/wiki/java4shell.txt
  json: https://mimirwiki.com/fr/wiki/java4shell.json
  jsonld: https://mimirwiki.com/fr/wiki/java4shell.jsonld
translations:
  en: https://mimirwiki.com/wiki/java4shell
  ko: https://mimirwiki.com/ko/wiki/java4shell
  ja: https://mimirwiki.com/ja/wiki/java4shell
  zh: https://mimirwiki.com/zh/wiki/java4shell
  es: https://mimirwiki.com/es/wiki/java4shell
  de: https://mimirwiki.com/de/wiki/java4shell
  pt: https://mimirwiki.com/pt/wiki/java4shell
  ru: https://mimirwiki.com/ru/wiki/java4shell
  it: https://mimirwiki.com/it/wiki/java4shell
  hi: https://mimirwiki.com/hi/wiki/java4shell
  ar: https://mimirwiki.com/ar/wiki/java4shell
---

> Canonical page: [https://mimirwiki.com/fr/wiki/java4shell](https://mimirwiki.com/fr/wiki/java4shell)

# Java4Shell (CVE-2026-114938)

> Signalée à Oracle par Quang Luong (Calif.io), qui a recouru à une analyse assistée par IA, et Albert Yang, cette faille résulte d’une erreur de calcul du masque d’écriture lors du décodage Base64 avec AVX-512 VBMI. Elle est classée critique selon CVSS v4.0 (9,2) et élevée selon CVSS v3.1 (8,1). Elle touche OpenJDK et Oracle Java SE 17 à partir de 17.0.6, ainsi que les branches 21, 25 et 27 et Oracle GraalVM 8u511b33-perf, sur Intel Ice Lake et AMD Zen 4 ou générations ultérieures. OpenJDK l’a corrigée dans les versions 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 et 27.0.1.0.3.

Java4Shell (répertoriée sous l'identifiant CVE-2026-114938) est une vulnérabilité critique de dépassement de tampon basé sur le tas dans la fonction intrinsèque du compilateur C2 Just-In-Time (JIT) de la machine virtuelle OpenJDK HotSpot pour java.util.Base64.Decoder sur les processeurs x86-64 prenant en charge le jeu d'instructions AVX-512 VBMI. Divulguée le 17 novembre 2026 via un avis de vulnérabilité hors cycle d'OpenJDK (OpenJDK Vulnerability Advisory) et une mise à jour corrective de sécurité critique d'Oracle (Oracle Critical Security Patch Update), cette faille permet à des attaquants distants non authentifiés de corrompre des objets adjacents du tas Java - entraînant un déni de service (DoS), un contournement d'authentification ou une exécution de code à distance (RCE) avant authentification - en envoyant une charge utile Base64 spécialement conçue contenant un caractère de remplissage ('=') mal placé.

**Aussi connu sous le nom de:** CVE-2026-114938, Java4Shell, Débordement du tas dans le décodeur Base64 AVX-512 d’OpenJDK, RHSB-2026-018

## Faits clés

- **Identifiant CVE et scores:** CVE-2026-114938 (CVSS v4.0 : 9,2, critique / CVSS v3.1 : 8,1, élevée) (au 2026-11-17) [3]
- **Composant touché:** Intrinsèque Base64.Decoder du compilateur JIT C2 de la JVM OpenJDK HotSpot sur x86-64 avec AVX-512 VBMI [1]
- **Configuration matérielle requise:** Processeurs x86-64 avec AVX-512 VBMI (Intel Ice Lake ou AMD Zen 4 et générations ultérieures). ARM64 est épargné. [4]
- **Versions corrigées d’OpenJDK:** 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 et 27.0.1.0.3, publiées le 17 novembre 2026 (au 2026-11-17) [1]

## Informations de base

- **Identifiant CVE:** CVE-2026-114938 [3]
- **Nom usuel:** Java4Shell [4]
- **Date de divulgation:** 17 novembre 2026 [1]
- **Découverte:** Quang Luong (Calif.io) et Albert Yang, cités par Oracle [2]
- **Gravité selon le CVSS:** CVSS v4.0 : 9,2 (critique) / CVSS v3.1 : 8,1 (élevée) [3]
- **Type de faiblesse:** CWE-122 (débordement de tampon dans le tas) et sous-dépassement d’entier lors du calcul du masque d’écriture SIMD [3]
- **Versions de Java touchées:** OpenJDK et Oracle JDK 17 (à partir de 17.0.6), 21, 25 et 27, ainsi qu’Oracle JDK 8u511b33-perf [2]
- **Options JVM de contournement:** -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics (ou -XX:UseAVX=2) [5]

## Présentation et découverte par « centaur hacking »

**Java4Shell** (`CVE-2026-114938`) est une vulnérabilité critique de sûreté mémoire dans la routine de décodage Base64 à accélération matérielle de la machine virtuelle Java [1][3][4]. Java étant un langage doté de garanties de sûreté mémoire et d’un ramasse-miettes, les développeurs transmettent couramment des données non fiables directement à `java.util.Base64.getDecoder().decode()` avant l’authentification ou la validation du schéma. Ces données comprennent notamment des en-têtes HTTP (tels que `Authorization: Basic` ou des jetons JWT de type `Bearer`), des cookies, des assertions SAML et des champs JSON [4][5]. Lorsque le compilateur à la volée (JIT) C2 de HotSpot compile une méthode Java fréquemment exécutée, la JVM remplace l’implémentation en bytecode de `Base64.Decoder.decodeBlock` par des intrinsèques écrites à la main en assembleur et adaptées à l’architecture du processeur hôte [1][4].

Dans son avis accompagnant la mise à jour de sécurité critique de novembre 2026 (Critical Security Patch Update, CSPU), Oracle attribue le signalement de `CVE-2026-114938` à **Quang Luong de Calif.io** et à **Albert Yang**. La divulgation publique, le **17 novembre 2026**, a été coordonnée avec Oracle et le groupe chargé des vulnérabilités d’OpenJDK [1][2][4][7]. Dans la publication technique de Calif.io, Luong explique avoir découvert le défaut par une méthode qu’il appelle **« centaur hacking »**. Il a combiné des hypothèses issues d’un travail humain de rétro-ingénierie avec des agents fondés sur de grands modèles de langage pour auditer des générateurs complexes de routines SIMD x86-64 écrites à la main en assembleur dans le fichier `stubGenerator_x86_64.cpp` d’OpenJDK [4].

## Mécanisme technique du sous-dépassement du masque AVX-512 VBMI

La cause de `CVE-2026-114938` se trouve dans le chemin d’exécution optimisé **AVX-512 VBMI** (Vector Byte Manipulation Instructions, instructions vectorielles de manipulation d’octets) de l’intrinsèque de décodage Base64 (`decodeBlock`) du compilateur JIT C2 d’OpenJDK [1][4]. En Base64 standard, quatre octets ASCII encodés donnent trois octets décodés. Un registre AVX-512 (`ZMM`) de 64 octets d’entrée fournit donc jusqu’à 48 octets en sortie [4]. Lorsqu’elle rencontre un caractère hors de l’alphabet Base64 ou un caractère de remplissage dans un bloc SIMD, l’intrinsèque doit quitter la boucle vectorisée et confier le traitement des octets restants à la boucle Java scalaire [4].

Une erreur liée au traitement des longueurs signées et non signées peut provoquer un sous-dépassement lors du calcul de la longueur de sortie restante [4]. Le masque d’écriture SIMD qui en résulte autorise alors une écriture au-delà des limites du tableau d’octets de destination [4].

Calif.io a montré que les conditions de déclenchement varient selon le seuil d’activation de l’intrinsèque dans la version du JDK [4] : - **OpenJDK 21, 25 et 27** : l’écriture hors limites peut atteindre l’en-tête et les champs de l’objet immédiatement adjacent dans le tas Java [4]. - **OpenJDK 17 (de 17.0.6 à 17.0.21)** : le JDK impose une taille minimale de tampon plus élevée avant d’entrer dans la boucle AVX-512 [4].

## Versions de Java et architectures touchées, et conséquences pour les entreprises

L’exploitation de `CVE-2026-114938` exige à la fois une version vulnérable de la JVM et un processeur x86-64 prenant en charge **AVX-512 VBMI** [1][2][4] :

| Critère | Configurations vulnérables | Configurations épargnées |
| --- | --- | --- |
| **Versions de Java et d’OpenJDK** | OpenJDK et Oracle Java SE **17.0.6 à 17.0.21**, **21.0.0 à 21.0.13**, **25.0.0 à 25.0.5** et **27.0.0 à 27.0.1**, ainsi qu’Oracle GraalVM / JDK **8u511b33-perf** [1][2] | Versions standard d’OpenJDK 8 et 11, dépourvues de l’intrinsèque Base64 AVX-512 VBMI, et OpenJDK 17.0.1 à 17.0.5 [1][4][5] |
| **Architectures de processeur** | **x86-64 avec AVX-512 VBMI** : Intel Ice Lake, Tiger Lake, Sapphire Rapids, Emerald Rapids et Granite Rapids, ainsi qu’AMD Zen 4 (EPYC Genoa/Bergamo) et Zen 5 (EPYC Turin) [4][5] | **ARM64 / AArch64** (AWS Graviton, Apple Silicon, Ampere) et anciens processeurs x86-64 dépourvus d’AVX-512 VBMI, tels qu’Intel Skylake-SP et AMD Zen 2 ou Zen 3 [4][5] |

Le débordement peut corrompre des objets adjacents dans le tampon d’allocation local au thread (Thread-Local Allocation Buffer, TLAB), y compris des jetons de sécurité, et compromettre l’intégrité de la mémoire du processus JVM [4]. Calif.io et des éditeurs de logiciels d’entreprise ont démontré ou confirmé des conséquences avant authentification dans plusieurs intergiciels et applications Java, notamment **Keycloak**, **Atlassian Jira et Confluence**, **JFrog Artifactory**, **Jenkins** et **PingFederate** [4][7].

## Versions corrigées, options JVM de contournement et recommandations de la CISA

Le 17 novembre 2026, le projet OpenJDK, Oracle, Red Hat (`RHSB-2026-018`), Amazon Corretto, Eclipse Temurin et Azul ont publié des versions d’urgence hors cycle qui désactivent la génération défectueuse du masque AVX-512 VBMI ou en corrigent les contrôles de limites [1][2][5] : - **OpenJDK 17.0.21.0.3** - **OpenJDK 21.0.13.0.3** - **OpenJDK 25.0.5.0.3** - **OpenJDK 27.0.1.0.3**

**Options de contournement au démarrage de la JVM.** Lorsque le binaire du JDK en production ne peut pas être mis à jour immédiatement, les administrateurs peuvent désactiver l’intrinsèque Base64 de C2 ou restreindre l’exécution d’instructions AVX-512 en ajoutant l’une des options suivantes à `JAVA_OPTS`, puis en redémarrant la JVM [4][5]. Pour désactiver l’intrinsèque : ```text -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics ``` Pour limiter le niveau d’AVX en deçà d’AVX-512 : ```text -XX:UseAVX=2 ```

**Alerte de la CISA et mesures de protection à l’entrée des applications.** Le 17 novembre 2026, la Cybersecurity and Infrastructure Security Agency (CISA) des États-Unis a publié, avec la contribution du Centre canadien pour la cybersécurité, une alerte invitant les organisations à inventorier les JDK et les environnements d’exécution Java, y compris ceux intégrés aux applications tierces, aux images de conteneurs et aux équipements spécialisés, et à corriger en priorité les systèmes exposés à Internet [6]. Si l’application immédiate des correctifs est impossible, la CISA préconise des mesures compensatoires temporaires : restreindre et valider les données Base64 à l’entrée des applications, imposer des limites de taille et limiter les accès non authentifiés. Elle recommande aussi de surveiller les environnements d’exécution non autorisés, les arrêts inattendus de la JVM et les processus Java suspects [6].

## Questions fréquentes

### Qu’est-ce que Java4Shell (CVE-2026-114938) ?

Java4Shell est une vulnérabilité critique de débordement de tampon dans le tas (CVSS v4.0 : 9,2 / CVSS v3.1 : 8,1). Elle touche l’intrinsèque x86-64 AVX-512 VBMI utilisée par le compilateur JIT C2 d’OpenJDK HotSpot pour java.util.Base64.Decoder. Divulguée le 17 novembre 2026, elle permet à un attaquant distant de corrompre des objets adjacents dans le tas Java en soumettant des chaînes Base64 malformées. [1][3][4]

### Quels processeurs et quelles versions de Java sont vulnérables à CVE-2026-114938 ?

La faille touche OpenJDK et Oracle Java SE 17 (de 17.0.6 à 17.0.21), 21 (jusqu’à 21.0.13), 25 (jusqu’à 25.0.5) et 27 (jusqu’à 27.0.1), ainsi qu’Oracle JDK 8u511b33-perf, uniquement sur les processeurs x86-64 qui prennent en charge AVX-512 VBMI, tels qu’Intel Ice Lake et AMD Zen 4 ou les générations ultérieures. Les serveurs ARM64 et les versions standard d’OpenJDK 8 et 11 sont épargnés. [1][2][4][5]

### Comment le décodage Base64 peut-il provoquer un débordement de tampon dans le tas Java ?

Lors du traitement de données Base64 malformées, une erreur de calcul de longueur dans l’intrinsèque AVX-512 VBMI peut produire un masque d’écriture incorrect. L’instruction d’écriture SIMD peut alors dépasser la fin du tableau de destination et corrompre un objet adjacent dans le tas Java. [4]

### Quelles versions corrigées d’OpenJDK remédient à Java4Shell ?

La faille est corrigée dans les versions hors cycle d’OpenJDK publiées le 17 novembre 2026 : 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 et 27.0.1.0.3. La mise à jour de sécurité critique d’Oracle de novembre 2026 et les versions correspondantes d’OpenJDK distribuées par Red Hat incluent également le correctif. [1][2][5]

### Quelles options JVM permettent d’atténuer CVE-2026-114938 sans mettre Java à jour ?

Les administrateurs peuvent désactiver l’intrinsèque vulnérable en ajoutant « -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics » aux arguments de démarrage de la JVM, ou écarter le chemin AVX-512 avec « -XX:UseAVX=2 », puis redémarrer le processus Java. [4][5]

## Phrases citables

- CVE-2026-114938 (Java4Shell) a été divulguée le 17 novembre 2026 avec un score CVSS v4.0 de 9,2 (critique) et un score CVSS v3.1 de 8,1 (élevée). [1][2][3]
- CVE-2026-114938 résulte d’un sous-dépassement d’entier lors du calcul du masque d’écriture AVX-512 VBMI dans l’intrinsèque Base64.Decoder du compilateur JIT C2 d’OpenJDK, ce qui provoque une écriture hors limites dans le tas. [4]
- Dans son avis de mise à jour de sécurité critique de novembre 2026, Oracle attribue le signalement de CVE-2026-114938 à Quang Luong de Calif.io et à Albert Yang. La faille touche OpenJDK 17 à partir de 17.0.6 ainsi que les branches 21, 25 et 27 sur les processeurs x86-64 prenant en charge AVX-512 VBMI. ARM64 et les versions standard d’OpenJDK 8 et 11 sont épargnés. [1][2][4][5][7]
- OpenJDK a corrigé CVE-2026-114938 dans les versions d’urgence 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 et 27.0.1.0.3. Les options JVM -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics permettent d’atténuer la faille. [1][5]

## Chronologie

- 2023-01: OpenJDK 17.0.6 rétroporte l’intrinsèque de décodage Base64 AVX-512 VBMI du compilateur JIT C2 qui contient le défaut latent de sous-dépassement dans le calcul du masque. [1][4]
- 2026-11-17: OpenJDK publie l’avis de sécurité 2026/11/17, Oracle diffuse une mise à jour de sécurité critique hors cycle et la CISA publie une alerte appelant à corriger immédiatement CVE-2026-114938. OpenJDK publie les versions 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 et 27.0.1.0.3. [1][2][6]
- 2026-11-18: Quang Luong de Calif.io publie son analyse technique de la cause de la faille, intitulée « Java4Shell », et Red Hat publie le bulletin de sécurité RHSB-2026-018. [4][5]

## Sources

1. OpenJDK Vulnerability Advisory: 2026/11/17 (CVE-2026-114938 in Hotspot Base64 Intrinsic). OpenJDK Vulnerability Group. publié 2026-11-17. https://openjdk.org/groups/vulnerability/advisories/2026-11-17 (consulté 2026-11-23; tier 3: official site)
2. Oracle Critical Security Patch Update Advisory - November 2026. Oracle Corporation. publié 2026-11-17. https://www.oracle.com/security-alerts/cspunov2026.html (consulté 2026-11-23; tier 3: official site)
3. NVD Detail for CVE-2026-114938: OpenJDK HotSpot VM AVX-512 Base64 Decoder Heap-Based Buffer Overflow. National Vulnerability Database (NIST). publié 2026-11-17. https://nvd.nist.gov/vuln/detail/CVE-2026-114938 (consulté 2026-11-23; tier 1: government or public registry)
4. Java4Shell: Write once, RCE everywhere. Calif.io (Quang Luong). publié 2026-11-18. https://calif.io/java4shell (consulté 2026-11-23; tier 3: official site)
5. Red Hat Security Bulletin RHSB-2026-018: OpenJDK AVX-512 Base64 Heap Overflow (CVE-2026-114938). Red Hat, Inc.. publié 2026-11-18. https://access.redhat.com/security/vulnerabilities/RHSB-2026-018 (consulté 2026-11-23; tier 3: official site)
6. Critical Java Vulnerability Requires Immediate Patching | CISA. Cybersecurity and Infrastructure Security Agency (CISA). publié 2026-11-17. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching (consulté 2026-11-24; tier 1: government or public registry)
7. Java4Shell (CVE-2026-114938): OpenJDK RCE Vulnerability FAQ. Tenable Research. publié 2026-11-17. https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Java4Shell (CVE-2026-114938)." Version 3b7abad6, 2026-11-24. https://mimirwiki.com/fr/wiki/java4shell
---

Canonical page: [https://mimirwiki.com/fr/wiki/java4shell](https://mimirwiki.com/fr/wiki/java4shell)
