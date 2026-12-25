---
title: "Java4Shell (CVE-2026-114938)"
subtitle: "Overflow critico di un buffer nell'heap nella funzione intrinseca di decodifica Base64 del compilatore JIT C2 di OpenJDK HotSpot per x86-64 con AVX-512 VBMI"
canonical_url: https://mimirwiki.com/it/wiki/java4shell
language: it
page_class: concept
revision_sha256: f5ab8a68237cf4d7b88ef6969ca5ffc8a2dada197eb2aa9be5a3aa347a4b79ee
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/java4shell.md
  txt: https://mimirwiki.com/it/wiki/java4shell.txt
  json: https://mimirwiki.com/it/wiki/java4shell.json
  jsonld: https://mimirwiki.com/it/wiki/java4shell.jsonld
translations:
  en: https://mimirwiki.com/wiki/java4shell
  ko: https://mimirwiki.com/ko/wiki/java4shell
  ja: https://mimirwiki.com/ja/wiki/java4shell
  zh: https://mimirwiki.com/zh/wiki/java4shell
  es: https://mimirwiki.com/es/wiki/java4shell
  de: https://mimirwiki.com/de/wiki/java4shell
  fr: https://mimirwiki.com/fr/wiki/java4shell
  pt: https://mimirwiki.com/pt/wiki/java4shell
  ru: https://mimirwiki.com/ru/wiki/java4shell
  hi: https://mimirwiki.com/hi/wiki/java4shell
  ar: https://mimirwiki.com/ar/wiki/java4shell
---

> Canonical page: [https://mimirwiki.com/it/wiki/java4shell](https://mimirwiki.com/it/wiki/java4shell)

# Java4Shell (CVE-2026-114938)

> Segnalata a Oracle da Quang Luong di Calif.io e Albert Yang, CVE-2026-114938 ha un punteggio di 9,2 in CVSS v4.0 (criticità critica) e di 8,1 in CVSS v3.1 (criticità alta). Un errore di calcolo nella decodifica Base64 vettoriale può causare una scrittura oltre i limiti del buffer nell'heap Java. La falla interessa alcune versioni di OpenJDK, Oracle Java SE e Oracle GraalVM su CPU x86-64 con AVX-512 VBMI. È corretta in OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3.

Java4Shell (tracciata come CVE-2026-114938) è una vulnerabilità critica di buffer overflow basato su heap nella funzione intrinseca del compilatore C2 Just-In-Time (JIT) della OpenJDK HotSpot Virtual Machine per java.util.Base64.Decoder su processori x86-64 che supportano il set di istruzioni AVX-512 VBMI. Divulgata il 17 novembre 2026 tramite un avviso fuori banda OpenJDK Vulnerability Advisory e un Oracle Critical Security Patch Update, la falla consente ad attaccanti remoti non autenticati di corrompere oggetti adiacenti nell'heap di Java - portando a Denial of Service (DoS), bypass dell'autenticazione o esecuzione di codice da remoto (RCE) pre-autenticazione - inviando un payload Base64 appositamente predisposto contenente un carattere di riempimento ('=') posizionato in modo errato.

**Noto anche come:** CVE-2026-114938, Java4Shell, Overflow nell'heap del decoder Base64 AVX-512 di OpenJDK, RHSB-2026-018

## Fatti chiave

- **Identificativo CVE e punteggi:** CVE-2026-114938 (CVSS v4.0: 9,2, gravità critica / CVSS v3.1: 8,1, gravità alta) (al 2026-11-17) [3]
- **Componente interessato:** Funzione intrinseca Base64.Decoder del compilatore JIT C2 della VM OpenJDK HotSpot per x86-64 con AVX-512 VBMI [1]
- **Requisito hardware:** CPU x86-64 con AVX-512 VBMI (Intel Ice Lake e successivi o AMD Zen 4 e successivi). ARM64 non è interessata. [4]
- **Versioni di OpenJDK con la correzione:** 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3 (rilasciate il 17 novembre 2026) (al 2026-11-17) [1]

## Dati essenziali

- **Identificativo CVE:** CVE-2026-114938 [3]
- **Nome comune:** Java4Shell [4]
- **Data di divulgazione:** 17 novembre 2026 [1]
- **Autori della segnalazione:** Quang Luong (Calif.io) e Albert Yang, citati da Oracle [2]
- **Gravità secondo CVSS:** CVSS v4.0: 9,2 (critica) / CVSS v3.1: 8,1 (alta) [3]
- **Tipo di vulnerabilità:** CWE-122 (overflow di un buffer nell'heap) / underflow di un intero nel calcolo della maschera di scrittura SIMD [3]
- **Versioni di Java interessate:** OpenJDK e Oracle JDK 17 (dalla versione 17.0.6), 21, 25 e 27, oltre a Oracle JDK 8u511b33-perf [2]
- **Mitigazione tramite opzioni della JVM:** -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics (oppure -XX:UseAVX=2) [5]

## Panoramica e scoperta tramite «centaur hacking»

**Java4Shell** (`CVE-2026-114938`) è una vulnerabilità critica relativa alla sicurezza della memoria nella routine di decodifica Base64 con accelerazione hardware della macchina virtuale Java [1][3][4]. Poiché Java è un linguaggio con garanzie di sicurezza della memoria e gestione automatica della memoria tramite garbage collection, gli sviluppatori passano abitualmente a `java.util.Base64.getDecoder().decode()` dati non attendibili, come intestazioni HTTP (`Authorization: Basic` o token JWT di tipo `Bearer`), cookie, asserzioni SAML e campi JSON, prima dell'autenticazione o della convalida dello schema [4][5]. Quando il compilatore just-in-time (JIT) C2 di HotSpot compila un metodo Java eseguito di frequente, la JVM sostituisce l'implementazione in bytecode di `Base64.Decoder.decodeBlock` con funzioni intrinseche scritte a mano in assembly e ottimizzate per l'architettura della CPU in uso [1][4].

Nell'avviso Critical Security Patch Update (CSPU) di novembre 2026, Oracle attribuisce a **Quang Luong di Calif.io** e **Albert Yang** la segnalazione di `CVE-2026-114938`. La divulgazione pubblica, coordinata con Oracle e con l'OpenJDK Vulnerability Group, è avvenuta il **17 novembre 2026** [1][2][4][7]. Nel resoconto tecnico di Calif.io, Luong ha spiegato di aver individuato il difetto con un metodo da lui chiamato **«centaur hacking»**. Il metodo combina ipotesi formulate da una persona durante il reverse engineering con l'uso di agenti basati su modelli linguistici di grandi dimensioni per esaminare generatori di routine SIMD x86-64 scritte a mano in assembly, presenti nel file `stubGenerator_x86_64.cpp` di OpenJDK [4].

## Meccanismo tecnico dell'underflow nella maschera AVX-512 VBMI

La causa di `CVE-2026-114938` si trova nel percorso di decodifica ottimizzato per x86-64 con **AVX-512 VBMI** (Vector Byte Manipulation Instructions) della funzione intrinseca `decodeBlock` del compilatore JIT C2 di OpenJDK [1][4]. Nella decodifica Base64 standard, ogni quattro byte ASCII codificati producono tre byte in uscita. Un registro AVX-512 (`ZMM`) contenente 64 byte di input Base64 produce quindi fino a 48 byte decodificati [4]. Quando la funzione incontra un carattere estraneo all'alfabeto Base64 o un carattere di riempimento in una posizione inattesa, il percorso vettoriale dovrebbe cedere l'elaborazione dei byte rimanenti al ciclo scalare Java [4].

Un errore nella gestione dei valori con e senza segno può provocare un underflow nel calcolo della lunghezza residua usata dall'ultima scrittura SIMD con maschera [4]. La maschera risultante abilita la scrittura dell'intero registro nell'array Java `byte[]` di destinazione, anche quando lo spazio disponibile è inferiore [4].

Calif.io ha documentato due casi riproducibili, legati alle diverse soglie di attivazione della funzione intrinseca nelle versioni del JDK [4]: - **OpenJDK 21, 25 e 27**: la scrittura fuori dai limiti raggiunge l'intestazione e i campi dell'oggetto successivo nell'heap Java [4]. - **OpenJDK 17 (dalla versione 17.0.6 alla 17.0.21)**: il controllo eseguito prima di entrare nel ciclo AVX-512 richiede un buffer minimo più grande [4].

## Versioni di Java, architetture di CPU e applicazioni aziendali interessate

Lo sfruttamento di `CVE-2026-114938` richiede sia una build vulnerabile della JVM sia un processore x86-64 che supporti **AVX-512 VBMI** [1][2][4]:

| Aspetto | Configurazioni vulnerabili | Configurazioni non interessate |
| --- | --- | --- |
| **Versioni di Java e OpenJDK** | OpenJDK e Oracle Java SE **da 17.0.6 a 17.0.21**, **da 21.0.0 a 21.0.13**, **da 25.0.0 a 25.0.5** e **da 27.0.0 a 27.0.1**. Oracle GraalVM / JDK **8u511b33-perf** [1][2] | Le versioni standard di OpenJDK 8 e 11, prive della funzione intrinseca Base64 per AVX-512 VBMI, e OpenJDK da 17.0.1 a 17.0.5 [1][4][5] |
| **Architetture di CPU** | **x86-64 con AVX-512 VBMI**: Intel Ice Lake, Tiger Lake, Sapphire Rapids, Emerald Rapids e Granite Rapids. AMD Zen 4 (EPYC Genoa/Bergamo) e Zen 5 (EPYC Turin) [4][5] | **ARM64 / AArch64** (AWS Graviton, Apple Silicon, Ampere) e processori x86-64 meno recenti privi di AVX-512 VBMI, come Intel Skylake-SP e AMD Zen 2 e Zen 3 [4][5] |

L'overflow nell'heap può danneggiare i metadati e i campi dell'oggetto successivo nel buffer di allocazione locale al thread (Thread-Local Allocation Buffer, TLAB). Tra le possibili conseguenze figurano la corruzione dei token di sicurezza e la lettura o scrittura arbitraria di memoria all'interno del processo JVM [4]. Calif.io e alcuni fornitori di software aziendale hanno dimostrato o confermato effetti prima dell'autenticazione in applicazioni e middleware Java diffusi, tra cui **Keycloak**, **Atlassian Jira e Confluence**, **JFrog Artifactory**, **Jenkins** e **PingFederate** [4][7].

## Versioni corrette, opzioni di mitigazione della JVM e indicazioni della CISA

Il 17 novembre 2026 il progetto OpenJDK, Oracle, Red Hat (`RHSB-2026-018`), Amazon Corretto, Eclipse Temurin e Azul hanno pubblicato build di emergenza al di fuori del ciclo ordinario. Queste build disabilitano la generazione della maschera AVX-512 VBMI difettosa o ne correggono i controlli sui limiti [1][2][5]: - **OpenJDK 17.0.21.0.3** - **OpenJDK 21.0.13.0.3** - **OpenJDK 25.0.5.0.3** - **OpenJDK 27.0.1.0.3**

**Mitigazioni tramite la riga di comando della JVM**. Sui sistemi di produzione in cui il JDK non può essere aggiornato subito, gli amministratori possono disabilitare la funzione intrinseca Base64 del compilatore C2 aggiungendo queste opzioni a `JAVA_OPTS` e riavviando la JVM [4][5]: ```text -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics ``` In alternativa, possono limitare AVX a un livello inferiore ad AVX-512: ```text -XX:UseAVX=2 ```

**Avviso della CISA e misure ai punti di ingresso delle applicazioni**. Il 17 novembre 2026 la Cybersecurity and Infrastructure Security Agency (CISA) degli Stati Uniti, con il contributo del Canadian Centre for Cyber Security, ha pubblicato un avviso in cui invita le organizzazioni a censire i JDK e gli ambienti di esecuzione Java, compresi quelli inclusi in applicazioni di terze parti, immagini di container e apparati, e a dare priorità all'aggiornamento dei sistemi esposti a Internet [6]. Se non è possibile applicare subito le correzioni, la CISA raccomanda misure compensative temporanee come limitare e convalidare i dati Base64 all'ingresso dell'applicazione, imporre limiti alle dimensioni dell'input e restringere l'accesso senza autenticazione. Raccomanda inoltre di monitorare la presenza di ambienti di esecuzione non autorizzati, arresti anomali della JVM e processi Java sospetti [6].

## Domande frequenti

### Che cos'è Java4Shell (CVE-2026-114938)?

Java4Shell (CVE-2026-114938) è una vulnerabilità critica di overflow di un buffer nell'heap (CVSS v4.0: 9,2 / CVSS v3.1: 8,1). Interessa la funzione intrinseca per java.util.Base64.Decoder del compilatore JIT C2 di OpenJDK HotSpot su x86-64 con AVX-512 VBMI. Divulgata il 17 novembre 2026, consente ad aggressori remoti di corrompere oggetti adiacenti nell'heap Java inviando stringhe Base64 malformate. [1][3][4]

### Quali versioni di Java e quali CPU sono vulnerabili a CVE-2026-114938?

La falla interessa OpenJDK e Oracle Java SE 17 (da 17.0.6 a 17.0.21), 21 (fino alla 21.0.13), 25 (fino alla 25.0.5) e 27 (fino alla 27.0.1), oltre a Oracle JDK 8u511b33-perf, solo quando vengono eseguiti su CPU x86-64 con supporto per AVX-512 VBMI, come Intel Ice Lake e successivi o AMD Zen 4 e successivi. I server ARM64 e le build standard di OpenJDK 8 e 11 non sono interessati. [1][2][4][5]

### Come può la decodifica Base64 causare un overflow di un buffer nell'heap Java?

Nella funzione intrinseca decodeBlock per AVX-512 VBMI, un carattere di riempimento in una posizione inattesa può causare un underflow nel calcolo della lunghezza residua. La conseguente maschera SIMD abilita la scrittura dell'intero registro, superando i limiti del buffer di destinazione e danneggiando l'oggetto adiacente nell'heap Java. [4]

### Quali versioni di OpenJDK correggono Java4Shell?

La vulnerabilità è corretta nelle versioni straordinarie di OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3, pubblicate il 17 novembre 2026, nonché nel corrispondente Critical Security Patch Update di Oracle di novembre 2026 e nelle build OpenJDK di Red Hat. [1][2][5]

### Come si può mitigare CVE-2026-114938 tramite le opzioni della JVM senza aggiornare Java?

Gli amministratori possono disabilitare la funzione intrinseca vulnerabile aggiungendo '-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics' alle opzioni di avvio della JVM. In alternativa possono escludere il percorso AVX-512 con '-XX:UseAVX=2'. In entrambi i casi occorre riavviare il processo Java. [4][5]

## Frasi citabili

- CVE-2026-114938 (Java4Shell) è stata divulgata il 17 novembre 2026 con un punteggio di 9,2 in CVSS v4.0 (gravità critica) e di 8,1 in CVSS v3.1 (gravità alta). [1][2][3]
- CVE-2026-114938 deriva da un underflow nel calcolo della maschera di scrittura AVX-512 VBMI per l'istruzione evmovdqub nella funzione intrinseca Base64.Decoder del compilatore JIT C2 di OpenJDK. L'errore provoca una scrittura oltre i limiti del buffer nell'heap. [4]
- Nell'avviso Critical Security Patch Update di novembre 2026, Oracle attribuisce a Quang Luong di Calif.io e ad Albert Yang la segnalazione di CVE-2026-114938. La falla interessa OpenJDK 17 a partire dalla 17.0.6 e le serie 21, 25 e 27 su CPU x86-64 con AVX-512 VBMI. ARM64 e le versioni standard di OpenJDK 8 e 11 non sono interessate. [1][2][4][5][7]
- OpenJDK ha corretto CVE-2026-114938 nelle versioni di emergenza 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3. La vulnerabilità può essere mitigata con -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics. [1][5]

## Cronologia

- 2023-01: OpenJDK 17.0.6 integra tramite backport la funzione intrinseca di decodifica Base64 per AVX-512 VBMI del compilatore JIT C2, che contiene il difetto latente nel calcolo della maschera. [1][4]
- 2026-11-17: OpenJDK pubblica l'avviso di vulnerabilità del 17 novembre 2026, Oracle rilascia un Critical Security Patch Update straordinario e la CISA diffonde un avviso che sollecita l'applicazione immediata delle correzioni per CVE-2026-114938. Vengono rilasciate le versioni di OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3. [1][2][6]
- 2026-11-18: Quang Luong di Calif.io pubblica l'analisi tecnica della causa della vulnerabilità («Java4Shell») e Red Hat diffonde il bollettino di sicurezza RHSB-2026-018. [4][5]

## Fonti

1. OpenJDK Vulnerability Advisory: 2026/11/17 (CVE-2026-114938 in Hotspot Base64 Intrinsic). OpenJDK Vulnerability Group. pubblicato 2026-11-17. https://openjdk.org/groups/vulnerability/advisories/2026-11-17 (verificato 2026-11-23; tier 3: official site)
2. Oracle Critical Security Patch Update Advisory - November 2026. Oracle Corporation. pubblicato 2026-11-17. https://www.oracle.com/security-alerts/cspunov2026.html (verificato 2026-11-23; tier 3: official site)
3. NVD Detail for CVE-2026-114938: OpenJDK HotSpot VM AVX-512 Base64 Decoder Heap-Based Buffer Overflow. National Vulnerability Database (NIST). pubblicato 2026-11-17. https://nvd.nist.gov/vuln/detail/CVE-2026-114938 (verificato 2026-11-23; tier 1: government or public registry)
4. Java4Shell: Write once, RCE everywhere. Calif.io (Quang Luong). pubblicato 2026-11-18. https://calif.io/java4shell (verificato 2026-11-23; tier 3: official site)
5. Red Hat Security Bulletin RHSB-2026-018: OpenJDK AVX-512 Base64 Heap Overflow (CVE-2026-114938). Red Hat, Inc.. pubblicato 2026-11-18. https://access.redhat.com/security/vulnerabilities/RHSB-2026-018 (verificato 2026-11-23; tier 3: official site)
6. Critical Java Vulnerability Requires Immediate Patching | CISA. Cybersecurity and Infrastructure Security Agency (CISA). pubblicato 2026-11-17. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching (verificato 2026-11-24; tier 1: government or public registry)
7. Java4Shell (CVE-2026-114938): OpenJDK RCE Vulnerability FAQ. Tenable Research. pubblicato 2026-11-17. https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Java4Shell (CVE-2026-114938)." Versione f5ab8a68, 2026-11-24. https://mimirwiki.com/it/wiki/java4shell
---

Canonical page: [https://mimirwiki.com/it/wiki/java4shell](https://mimirwiki.com/it/wiki/java4shell)
