---
title: "Java4Shell (CVE-2026-114938)"
subtitle: "Kritischer Heap-Pufferüberlauf in der Base64-Decoder-Intrinsik des OpenJDK HotSpot C2 JIT für x86-64 mit AVX-512 VBMI"
canonical_url: https://mimirwiki.com/de/wiki/java4shell
language: de
page_class: concept
revision_sha256: c2366f90967ff0958446c315f89808cd0ca1228164309248a6d2d7d5b557032d
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/java4shell.md
  txt: https://mimirwiki.com/de/wiki/java4shell.txt
  json: https://mimirwiki.com/de/wiki/java4shell.json
  jsonld: https://mimirwiki.com/de/wiki/java4shell.jsonld
translations:
  en: https://mimirwiki.com/wiki/java4shell
  ko: https://mimirwiki.com/ko/wiki/java4shell
  ja: https://mimirwiki.com/ja/wiki/java4shell
  zh: https://mimirwiki.com/zh/wiki/java4shell
  es: https://mimirwiki.com/es/wiki/java4shell
  fr: https://mimirwiki.com/fr/wiki/java4shell
  pt: https://mimirwiki.com/pt/wiki/java4shell
  ru: https://mimirwiki.com/ru/wiki/java4shell
  it: https://mimirwiki.com/it/wiki/java4shell
  hi: https://mimirwiki.com/hi/wiki/java4shell
  ar: https://mimirwiki.com/ar/wiki/java4shell
---

> Canonical page: [https://mimirwiki.com/de/wiki/java4shell](https://mimirwiki.com/de/wiki/java4shell)

# Java4Shell (CVE-2026-114938)

> Quang Luong von Calif.io und Albert Yang meldeten die Schwachstelle an Oracle. Luong analysierte sie mit einem KI-gestützten Verfahren, das er „Centaur Hacking“ nennt. Ein Fehler bei der Berechnung der Schreibmaske kann dazu führen, dass der AVX-512-Base64-Decoder über das Ende des Zielpuffers hinausschreibt. Die Schwachstelle ist nach CVSS v4.0 mit 9,2 (kritisch) und nach CVSS v3.1 mit 8,1 (hoch) bewertet. Betroffen sind OpenJDK und Oracle Java SE 17 ab 17.0.6 sowie die Versionsreihen 21, 25 und 27 und Oracle GraalVM 8u511b33-perf auf Prozessoren ab Intel Ice Lake oder AMD Zen 4. OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 und 27.0.1.0.3 beheben den Fehler.

Java4Shell (erfasst als CVE-2026-114938) ist eine kritische Heap-basierte Pufferüberlauf-Schwachstelle im C2-Just-In-Time-(JIT-)Compiler-Intrinsic der OpenJDK HotSpot Virtual Machine für java.util.Base64.Decoder auf x86-64-Prozessoren, die den Befehlssatz AVX-512 VBMI unterstützen. Die am 17. November 2026 über ein außerplanmäßiges OpenJDK Vulnerability Advisory und ein Oracle Critical Security Patch Update offengelegte Schwachstelle ermöglicht es nicht authentifizierten Remote-Angreifern, benachbarte Java-Heap-Objekte zu beschädigen - was zu Denial of Service (DoS), Umgehung der Authentifizierung oder Remote Code Execution (RCE) vor der Authentifizierung führt -, indem eine speziell präparierte Base64-Payload mit einem falsch platzierten Füllzeichen ('=') gesendet wird.

**Auch bekannt als:** CVE-2026-114938, Java4Shell, Heap-Pufferüberlauf im AVX-512-Base64-Decoder von OpenJDK, RHSB-2026-018

## Wichtige Fakten

- **CVE-Kennung und Bewertungen:** CVE-2026-114938 (CVSS v4.0: 9,2, kritisch / CVSS v3.1: 8,1, hoch) (Stand 2026-11-17) [3]
- **Betroffene Komponente:** Base64.Decoder-Intrinsik des C2 JIT der OpenJDK HotSpot VM für x86-64 mit AVX-512 VBMI [1]
- **Hardwarevoraussetzung:** x86-64-Prozessoren mit AVX-512 VBMI (ab Intel Ice Lake oder AMD Zen 4). ARM64 ist nicht betroffen. [4]
- **Korrigierte OpenJDK-Versionen:** 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 und 27.0.1.0.3 (veröffentlicht am 17. November 2026) (Stand 2026-11-17) [1]

## Grunddaten

- **CVE-Kennung:** CVE-2026-114938 [3]
- **Gebräuchlicher Name:** Java4Shell [4]
- **Datum der Offenlegung:** 17. November 2026 [1]
- **Entdecker:** Quang Luong (Calif.io) und Albert Yang (von Oracle genannt) [2]
- **CVSS-Schweregrad:** CVSS v4.0: 9,2 (kritisch) / CVSS v3.1: 8,1 (hoch) [3]
- **Art der Schwachstelle:** CWE-122 (Heap-Pufferüberlauf) / Ganzzahlunterlauf bei der Berechnung der SIMD-Schreibmaske [3]
- **Betroffene Java-Versionen:** OpenJDK und Oracle JDK 17 (ab 17.0.6), 21, 25 und 27 sowie Oracle JDK 8u511b33-perf [2]
- **Abhilfe über JVM-Startoptionen:** -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics (oder -XX:UseAVX=2) [5]

## Überblick und Entdeckung durch „Centaur Hacking“

**Java4Shell** (`CVE-2026-114938`) ist eine kritische Schwachstelle in der hardwarebeschleunigten Base64-Decodierung der Java Virtual Machine, die die Speichersicherheit beeinträchtigt [1][3][4]. Java ist eine speichersichere Sprache mit automatischer Speicherbereinigung. Anwendungsentwickler übergeben daher häufig nicht vertrauenswürdige HTTP-Header (etwa `Authorization: Basic` oder JWTs in `Bearer`-Headern), Cookies, SAML-Assertions und JSON-Felder direkt an `java.util.Base64.getDecoder().decode()`, bevor sie die Authentifizierung oder Schemavalidierung durchführen [4][5]. Kompiliert der HotSpot-C2-Just-in-Time-Compiler (JIT) eine häufig ausgeführte Java-Methode, ersetzt die JVM die Bytecode-Implementierung von `Base64.Decoder.decodeBlock` durch handgeschriebene Assembler-Intrinsiken für die jeweilige Prozessorarchitektur [1][4].

Oracle nennt in seiner Sicherheitsmeldung zum Critical Security Patch Update (CSPU) vom November 2026 **Quang Luong von Calif.io** und **Albert Yang** als Melder von `CVE-2026-114938`. Die öffentliche Bekanntgabe am **17. November 2026** erfolgte in Abstimmung mit Oracle und der OpenJDK Vulnerability Group [1][2][4][7]. In der technischen Veröffentlichung von Calif.io beschrieb Luong sein Verfahren als **„Centaur Hacking“**. Er kombinierte beim Reverse Engineering entwickelte menschliche Hypothesen mit Agenten auf Basis großer Sprachmodelle, um Generatoren für komplexe, handgeschriebene x86-64-SIMD-Assemblerroutinen in OpenJDKs `stubGenerator_x86_64.cpp` zu prüfen [4].

## Ganzzahlunterlauf bei der AVX-512-VBMI-Schreibmaske

Die Ursache von `CVE-2026-114938` liegt im für x86-64 optimierten **AVX-512-VBMI**-Pfad (Vector Byte Manipulation Instructions) der C2-JIT-Intrinsik `decodeBlock` des OpenJDK-Base64-Decoders [1][4]. Bei der standardmäßigen Base64-Decodierung ergeben vier codierte ASCII-Bytes drei decodierte Bytes. Aus einem 64 Byte breiten AVX-512-Register (`ZMM`) mit Base64-Eingabedaten entstehen somit bis zu 48 Byte Ausgabe [4]. Die Intrinsik soll bei einem Zeichen außerhalb des Base64-Alphabets oder einem Füllzeichen die vektorisierte Schleife verlassen und die restlichen Bytes an die skalare Java-Schleife übergeben [4].

Bei der Berechnung der verbleibenden Ausgabelänge kann die fehlerhafte Verarbeitung vorzeichenbehafteter und vorzeichenloser Werte einen Ganzzahlunterlauf verursachen [4]. Die daraus abgeleitete Schreibmaske kann bewirken, dass die SIMD-Speicheroperation über das Ende des Java-Zielarrays vom Typ `byte[]` hinausschreibt [4].

Calif.io wies nach, dass sich der Fehler abhängig von der Mindestpuffergröße der Intrinsik in verschiedenen JDK-Versionen reproduzieren lässt [4]. - **OpenJDK 21, 25 und 27**: Der Schreibzugriff kann das unmittelbar benachbarte Heap-Objekt beschädigen [4]. - **OpenJDK 17 (17.0.6 bis 17.0.21)**: Diese Versionsreihe prüft vor dem Eintritt in die AVX-512-Schleife auf eine größere Mindestpuffergröße [4].

## Betroffene Java-Versionen und Prozessorarchitekturen sowie Auswirkungen auf Unternehmensanwendungen

Für `CVE-2026-114938` müssen zwei Voraussetzungen gleichzeitig vorliegen: eine betroffene JVM-Version und ein x86-64-Prozessor mit **AVX-512 VBMI** [1][2][4].

| Kategorie | Betroffene Konfigurationen | Nicht betroffene Konfigurationen |
| --- | --- | --- |
| **Java- und OpenJDK-Versionen** | OpenJDK und Oracle Java SE **17.0.6 bis 17.0.21**, **21.0.0 bis 21.0.13**, **25.0.0 bis 25.0.5**, **27.0.0 bis 27.0.1** sowie Oracle GraalVM / JDK **8u511b33-perf** [1][2] | Standardversionen von OpenJDK 8 und 11 (ohne AVX-512-VBMI-Base64-Intrinsik) sowie OpenJDK 17.0.1 bis 17.0.5 [1][4][5] |
| **Prozessorarchitekturen** | **x86-64 mit AVX-512 VBMI**: Intel Ice Lake, Tiger Lake, Sapphire Rapids, Emerald Rapids und Granite Rapids sowie AMD Zen 4 (EPYC Genoa/Bergamo) und Zen 5 (EPYC Turin) [4][5] | **ARM64 / AArch64** (AWS Graviton, Apple Silicon, Ampere) sowie ältere x86-64-Prozessoren ohne AVX-512 VBMI (etwa Intel Skylake-SP oder AMD Zen 2 und Zen 3) [4][5] |

Der Heap-Pufferüberlauf kann Metadaten und Felder des nächsten Objekts im lokalen Allokationspuffer eines Threads (Thread-Local Allocation Buffer, TLAB) überschreiben. Dadurch können unter anderem benachbarte Sicherheitstoken beschädigt werden [4]. Calif.io und Anbieter von Unternehmenssoftware demonstrierten oder bestätigten Auswirkungen vor der Authentifizierung bei verbreiteten Java-Anwendungen und Middleware-Produkten, darunter **Keycloak**, **Atlassian Jira und Confluence**, **JFrog Artifactory**, **Jenkins** und **PingFederate** [4][7].

## Korrigierte Versionen, Abhilfe über JVM-Startoptionen und Empfehlungen der CISA

Am 17. November 2026 veröffentlichten das OpenJDK-Projekt, Oracle, Red Hat (`RHSB-2026-018`), Amazon Corretto, Eclipse Temurin und Azul außerplanmäßige Sicherheitsversionen. Diese deaktivieren die fehlerhafte AVX-512-VBMI-Maskenerzeugung oder korrigieren deren Grenzprüfung [1][2][5]. - **OpenJDK 17.0.21.0.3** - **OpenJDK 21.0.13.0.3** - **OpenJDK 25.0.5.0.3** - **OpenJDK 27.0.1.0.3**

**Abhilfe über JVM-Startoptionen.** Auf Produktionssystemen, auf denen sich das JDK nicht sofort aktualisieren lässt, können Administratoren die Base64-Intrinsik von C2 deaktivieren oder die Nutzung von AVX-512 unterbinden. Dazu fügen sie `JAVA_OPTS` eine der folgenden Optionen hinzu und starten die JVM neu [4][5]. ```text -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics ``` Alternativ lässt sich die AVX-Stufe auf einen Wert unterhalb von AVX-512 begrenzen. ```text -XX:UseAVX=2 ```

**CISA-Warnung und Schutzmaßnahmen an Anwendungsgrenzen.** Am 17. November 2026 veröffentlichte die US-amerikanische Cybersecurity and Infrastructure Security Agency (CISA) mit Beiträgen des Canadian Centre for Cyber Security eine Warnung. Sie forderte Organisationen auf, ihre JDKs und Java-Laufzeitumgebungen zu inventarisieren, einschließlich der in Drittanbieteranwendungen, Container-Images und Appliances enthaltenen Versionen, und die Sicherheitsupdates auf aus dem Internet erreichbaren Systemen vorrangig einzuspielen [6]. Falls eine sofortige Aktualisierung nicht möglich ist, empfiehlt die CISA vorübergehende Ersatzmaßnahmen. Dazu zählen die Beschränkung und Validierung von Base64-Eingaben an den Anwendungsgrenzen, Größenlimits für Eingaben und die Einschränkung nicht authentifizierter Zugriffe. Parallel sollen Organisationen auf nicht autorisierte Laufzeitumgebungen, unerwartete JVM-Abstürze und verdächtige Java-Prozesse achten [6].

## Häufig gestellte Fragen

### Was ist Java4Shell (CVE-2026-114938)?

Java4Shell (CVE-2026-114938) ist ein kritischer Heap-Pufferüberlauf in der x86-64-AVX-512-VBMI-Intrinsik des OpenJDK-HotSpot-C2-JIT-Compilers für java.util.Base64.Decoder. Die Schwachstelle wurde am 17. November 2026 offengelegt und mit 9,2 nach CVSS v4.0 sowie 8,1 nach CVSS v3.1 bewertet. Angreifer können aus der Ferne mit fehlerhaften Base64-Eingaben benachbarte Java-Heap-Objekte beschädigen. [1][3][4]

### Welche Java-Versionen und Prozessoren sind von CVE-2026-114938 betroffen?

Betroffen sind OpenJDK und Oracle Java SE 17 (17.0.6 bis 17.0.21), 21 (bis 21.0.13), 25 (bis 25.0.5) und 27 (bis 27.0.1) sowie Oracle JDK 8u511b33-perf. Voraussetzung ist ein x86-64-Prozessor mit AVX-512 VBMI, etwa ab Intel Ice Lake oder AMD Zen 4. ARM64-Server und Standardversionen von OpenJDK 8 und 11 sind nicht betroffen. [1][2][4][5]

### Wie entsteht der Heap-Pufferüberlauf bei der Base64-Decodierung in Java?

Bei der Verarbeitung fehlerhafter Base64-Eingaben kann in der AVX-512-VBMI-Intrinsik decodeBlock ein Ganzzahlunterlauf bei der Längenberechnung auftreten. Die fehlerhafte Schreibmaske führt dazu, dass die SIMD-Speicheroperation über das Ende des Zielarrays hinausschreibt und das benachbarte Java-Heap-Objekt beschädigen kann. [4]

### Welche OpenJDK-Versionen beheben Java4Shell?

Die Schwachstelle wurde in den am 17. November 2026 außerplanmäßig veröffentlichten OpenJDK-Versionen 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 und 27.0.1.0.3 behoben. Die Korrektur ist auch im entsprechenden Oracle Critical Security Patch Update vom November 2026 und in den entsprechenden OpenJDK-Versionen von Red Hat enthalten. [1][2][5]

### Wie lässt sich CVE-2026-114938 ohne Java-Update über JVM-Startoptionen entschärfen?

Administratoren können den anfälligen Ausführungspfad deaktivieren, indem sie die JVM mit den Optionen '-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics' oder alternativ mit '-XX:UseAVX=2' starten. Damit die Änderung wirksam wird, muss der Java-Prozess neu gestartet werden. [4][5]

## Zitierfähige Sätze

- CVE-2026-114938 (Java4Shell) wurde am 17. November 2026 offengelegt und mit 9,2 (kritisch) nach CVSS v4.0 sowie 8,1 (hoch) nach CVSS v3.1 bewertet. [1][2][3]
- CVE-2026-114938 entsteht durch einen Ganzzahlunterlauf bei der Berechnung der AVX-512-VBMI-Schreibmaske in der Base64.Decoder-Intrinsik des OpenJDK C2 JIT. Der daraus folgende Schreibzugriff reicht über das Ende des Heap-Puffers hinaus. [4]
- Oracle nennt in der Sicherheitsmeldung zum Critical Security Patch Update vom November 2026 Quang Luong von Calif.io und Albert Yang als Melder von CVE-2026-114938. Betroffen sind OpenJDK 17 ab 17.0.6 sowie die Versionsreihen 21, 25 und 27 auf x86-64-Prozessoren mit AVX-512 VBMI. ARM64 und die Standardversionen von OpenJDK 8 und 11 sind nicht betroffen. [1][2][4][5][7]
- OpenJDK behob CVE-2026-114938 in den außerplanmäßigen Sicherheitsversionen 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 und 27.0.1.0.3. Die Schwachstelle lässt sich mit den JVM-Startoptionen -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics entschärfen. [1][5]

## Zeitleiste

- 2023-01: OpenJDK 17.0.6 übernimmt die C2-JIT-Intrinsik für die Base64-Decodierung mit AVX-512 VBMI samt dem zunächst unentdeckten Unterlauffehler bei der Maskenberechnung. [1][4]
- 2026-11-17: OpenJDK veröffentlicht die Sicherheitsmeldung 2026/11/17, Oracle stellt ein außerplanmäßiges Critical Security Patch Update bereit und die CISA ruft in einer Warnung dazu auf, CVE-2026-114938 umgehend zu beheben. OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 und 27.0.1.0.3 erscheinen. [1][2][6]
- 2026-11-18: Quang Luong von Calif.io veröffentlicht die technische Ursachenanalyse unter dem Namen „Java4Shell“. Red Hat gibt die Sicherheitsmeldung RHSB-2026-018 heraus. [4][5]

## Quellen

1. OpenJDK Vulnerability Advisory: 2026/11/17 (CVE-2026-114938 in Hotspot Base64 Intrinsic). OpenJDK Vulnerability Group. veröffentlicht 2026-11-17. https://openjdk.org/groups/vulnerability/advisories/2026-11-17 (geprüft 2026-11-23; tier 3: official site)
2. Oracle Critical Security Patch Update Advisory - November 2026. Oracle Corporation. veröffentlicht 2026-11-17. https://www.oracle.com/security-alerts/cspunov2026.html (geprüft 2026-11-23; tier 3: official site)
3. NVD Detail for CVE-2026-114938: OpenJDK HotSpot VM AVX-512 Base64 Decoder Heap-Based Buffer Overflow. National Vulnerability Database (NIST). veröffentlicht 2026-11-17. https://nvd.nist.gov/vuln/detail/CVE-2026-114938 (geprüft 2026-11-23; tier 1: government or public registry)
4. Java4Shell: Write once, RCE everywhere. Calif.io (Quang Luong). veröffentlicht 2026-11-18. https://calif.io/java4shell (geprüft 2026-11-23; tier 3: official site)
5. Red Hat Security Bulletin RHSB-2026-018: OpenJDK AVX-512 Base64 Heap Overflow (CVE-2026-114938). Red Hat, Inc.. veröffentlicht 2026-11-18. https://access.redhat.com/security/vulnerabilities/RHSB-2026-018 (geprüft 2026-11-23; tier 3: official site)
6. Critical Java Vulnerability Requires Immediate Patching | CISA. Cybersecurity and Infrastructure Security Agency (CISA). veröffentlicht 2026-11-17. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching (geprüft 2026-11-24; tier 1: government or public registry)
7. Java4Shell (CVE-2026-114938): OpenJDK RCE Vulnerability FAQ. Tenable Research. veröffentlicht 2026-11-17. https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Java4Shell (CVE-2026-114938)." Version c2366f90, 2026-11-24. https://mimirwiki.com/de/wiki/java4shell
---

Canonical page: [https://mimirwiki.com/de/wiki/java4shell](https://mimirwiki.com/de/wiki/java4shell)
