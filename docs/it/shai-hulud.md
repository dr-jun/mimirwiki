---
title: "Shai-Hulud (worm per la supply chain)"
subtitle: "Famiglia di worm autopropaganti per la supply chain del software mirati a npm, GitHub e alle credenziali degli sviluppatori"
canonical_url: https://mimirwiki.com/it/wiki/shai-hulud
language: it
page_class: entity
revision_sha256: fa7963420b33045a1b0bd725e23be8b5c235bec11708cbf0537422edb4eedff1
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/shai-hulud.md
  txt: https://mimirwiki.com/it/wiki/shai-hulud.txt
  json: https://mimirwiki.com/it/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/it/wiki/shai-hulud.jsonld
translations:
  en: https://mimirwiki.com/wiki/shai-hulud
  ko: https://mimirwiki.com/ko/wiki/shai-hulud
  ja: https://mimirwiki.com/ja/wiki/shai-hulud
  zh: https://mimirwiki.com/zh/wiki/shai-hulud
  es: https://mimirwiki.com/es/wiki/shai-hulud
  de: https://mimirwiki.com/de/wiki/shai-hulud
  fr: https://mimirwiki.com/fr/wiki/shai-hulud
  pt: https://mimirwiki.com/pt/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/it/wiki/shai-hulud](https://mimirwiki.com/it/wiki/shai-hulud)

# Shai-Hulud (worm per la supply chain)

> Shai-Hulud è una famiglia di worm autopropaganti per la supply chain emersa nel settembre 2025, che sottrae credenziali npm, GitHub e cloud per infettare automaticamente ulteriori pacchetti. Le ondate successive hanno incluso Shai-Hulud 2.0, Mini Shai-Hulud (npm e PyPI) e ChainDrop nell'agosto 2026. L'attribuzione complessiva degli attori delle minacce rimane non confermata e gli esperti di sicurezza raccomandano di disabilitare gli script di installazione, ruotare i segreti e utilizzare token a breve scadenza.

Shai-Hulud è una famiglia di worm autopropaganti per la supply chain del software osservata per la prima volta nel settembre 2025, che prende di mira l'ecosistema di pacchetti npm e le pipeline CI/CD degli sviluppatori. Invece di fare affidamento esclusivamente su episodi isolati di typosquatting, le varianti raccolgono credenziali di sviluppatori, repository e servizi cloud da macchine infette o build runner e ripubblicano automaticamente versioni compromesse dei pacchetti a valle raggiungibili tramite tali token. Tra la fine del 2025 e l'agosto 2026, i ricercatori di sicurezza hanno documentato diverse ondate, tra cui Shai-Hulud 2.0, Mini Shai-Hulud (esteso sia a npm che a PyPI) e la campagna ChainDrop dell'agosto 2026. La paternità complessiva delle campagne rimane non confermata, sebbene l'Unit 42 di Palo Alto Networks abbia attribuito le ondate di Mini Shai-Hulud del maggio 2026 a TeamPCP, osservando al contempo che l'attività di emulatori complica l'attribuzione.

**Noto anche come:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## Fatti chiave

- **Prima ondata osservata:** 15 settembre 2025 (oltre 180 pacchetti npm in 24 ore) [2]
- **Portata dell'ondata ChainDrop:** Oltre 400 pacchetti distinti (Veracode/Unit 42) / oltre 1.300 versioni di pacchetti (CSA) (al 2026-08-06) [1]
- **Ecosistemi colpiti:** npm (tutte le ondate); anche PyPI colpito da Mini Shai-Hulud nel maggio 2026 [3]
- **Stato dell'attribuzione:** Non confermata nel complesso; Unit 42 ha attribuito le ondate del maggio 2026 a TeamPCP (al 2026-07-15) [4]

## Dati essenziali

- **Categoria:** Famiglia di worm autopropaganti per la supply chain del software [1]
- **Prima ondata documentata:** 2025-09-15 (npm) [2]
- **Ondate note:** Shai-Hulud, Shai-Hulud 2.0, Shai-Hulud: The Third Coming, Mini Shai-Hulud, ChainDrop [1]
- **Registri presi di mira:** npm (principale), PyPI (ondata del maggio 2026) [3]
- **Fase di esecuzione:** Script del ciclo di vita dei pacchetti (postinstall / preinstall) [2]
- **Bersagli principali:** Token npm, token GitHub, credenziali cloud/CI/CD, hook locali degli IDE [6]
- **Attribuzione:** Nel complesso non confermata; rilevati emulatori [4]
- **Principali enti segnalatori:** CSA Singapore, AWS Security, Microsoft, Unit 42, Veracode [1]

## Varianti di Shai-Hulud e cronologia documentata delle campagne

I bollettini di sicurezza distinguono diverse ondate tra il settembre 2025 e l'agosto 2026, evidenziando differenze nelle metriche di portata (pacchetti distinti rispetto alle versioni pubblicate) e nel modo in cui i ricercatori classificano le varianti successive.[1][3][4]

| Campagna / nome | Finestra temporale segnalata | Portata riportata dalle fonti | Classificazione nella fonte |
| --- | --- | --- | --- |
| Shai-Hulud (iniziale) | 15 settembre 2025 | Oltre 180 pacchetti npm in 24 ore (AWS) | Prima ondata del worm autopropagante (successiva alla distinta compromissione Chalk/Debug dell'8 settembre che ha colpito 18 pacchetti) |
| Shai-Hulud 2.0 | Dal 24 novembre al 1° dicembre 2025 | Centinaia di pacchetti npm, inclusi account di manutentori legati a Zapier, PostHog e Postman (Microsoft) | Seconda grande ondata con l'aggiunta dell'esecuzione tramite `preinstall` e payload basati su Bun |
| Shai-Hulud: The Third Coming | Iniziata il 22 aprile 2026 | Segnalata da Unit 42 (numero di pacchetti non specificato nel riepilogo) | Campagna distinta dell'aprile 2026 che fa riferimento al nome Shai-Hulud |
| Mini Shai-Hulud | 29 aprile e 11 maggio 2026 | Oltre 170 pacchetti npm e 2 pacchetti PyPI su 404 versioni (Microsoft) | Ripresa tracciata da Microsoft che ha coinvolto simultaneamente npm e PyPI |
| ChainDrop | Inizio agosto 2026 (bollettino del 6 agosto) | Oltre 400 pacchetti distinti (Veracode, Unit 42) oppure oltre 1.300 versioni di pacchetti / 2 miliardi di download mensili (CSA Singapore), inclusi `keyv`, `cacheable`, `flat-cache` | CSA la definisce una "variante della famiglia di malware Shai-Hulud"; Veracode cita Microsoft che la identifica come una "variante di Mini Shai-Hulud" |

L'attribuzione complessiva per l'ondata iniziale di Shai-Hulud, Shai-Hulud 2.0 e ChainDrop non risulta confermata nei bollettini esaminati.[1][2][3] La Unit 42 di Palo Alto Networks ha attribuito due ondate di Mini Shai-Hulud del maggio 2026 a `TeamPCP`, avvertendo tuttavia che l'attività di emulatori rende sempre più difficile l'attribuzione successiva.[4]

## Meccanismo concettuale ed evoluzione di Shai-Hulud

A differenza dei singoli pacchetti di typosquatting isolati, un worm per la supply chain sfrutta come arma i normali flussi di lavoro di installazione dei pacchetti e le identità fidate dei manutentori.[2][5]

- **Attivazione iniziale durante l'installazione:** le prime infezioni del settembre 2025 sfruttavano gli hook `postinstall`, mentre Shai-Hulud 2.0, Mini Shai-Hulud e ChainDrop sono passati agli script del ciclo di vita `preinstall` o alle dipendenze opzionali, in modo che il codice venga eseguito automaticamente durante la normale installazione delle dipendenze prima dell'avvio di test o revisioni.[2][3][6]
- **Raccolta delle credenziali:** una volta in esecuzione all'interno della workstation di uno sviluppatore o di un runner CI/CD, le varianti scansionano file, endpoint dei metadati cloud oppure (in ChainDrop, secondo Unit 42) la memoria attiva dei build runner alla ricerca di token di pubblicazione npm, token GitHub, credenziali cloud, segreti Kubernetes/Vault e chiavi SSH.[3][5][6]
- **Autopropagazione e persistenza:** i token di pubblicazione recuperati vengono utilizzati per scaricare pacchetti legittimi a valle, iniettare il loader senza compromettere visibilmente le funzionalità previste, incrementare i numeri di versione di patch e ripubblicarli.[5][6] Le varianti successive hanno inoltre stabilito persistenza all'interno degli strumenti locali per sviluppatori, come gli hook di configurazione di VS Code o Claude Code, creato repository GitHub di ripiego per l'esfiltrazione (talvolta impersonando nomi di sviluppatori noti nei metadati dei commit o riportando descrizioni con riferimenti a Shai-Hulud) e, nel caso di ChainDrop, interrogato smart contract di Ethereum per individuare dinamicamente l'infrastruttura di comando e controllo (command-and-control).[1][3][5][6]

Veracode ha inoltre segnalato che diverse ondate di ChainDrop presentavano firme di provenienza (provenance) o SLSA valide, dimostrando che la sola presenza di una firma non è sufficiente per individuare rilasci compromessi pubblicati tramite credenziali sottratte ai manutentori.[5]

## Controlli difensivi e raccomandazioni di risposta agli incidenti per Shai-Hulud

I bollettini di CSA Singapore, AWS Security, Microsoft, Palo Alto Networks Unit 42 e Veracode convergono su controlli preventivi stratificati e sul rapido contenimento delle credenziali, anziché sulla sola scansione puntuale delle vulnerabilità.[1][2][3][4][5][6]

- **Controllo dell'esecuzione e igiene delle dipendenze:** disabilitare gli script automatici del ciclo di vita durante l'installazione (`--ignore-scripts`) ove possibile, imporre l'uso di file di blocco delle dipendenze (lockfile) vincolati a versioni verificate o SHA di commit, applicare periodi di attesa (cooldown) prima di adottare rilasci appena pubblicati, mantenere aggiornate le distinte base del software e delle pipeline (SBOM e PBOM) ed eseguire analisi continue della composizione del software (SCA, Software Composition Analysis) o firewall per pacchetti sui repository e sulle pipeline CI/CD.[1][5][6]
- **Rafforzamento delle credenziali:** eliminare i token cloud e di pubblicazione a lunga durata a favore dell'autenticazione OpenID Connect (OIDC) a breve scadenza e della pubblicazione fidata (trusted publishing) di npm, applicare ambiti di privilegio minimo alle identità CI/CD e imporre l'autenticazione a più fattori resistente al phishing (come WebAuthn anziché il solo TOTP) insieme alla verifica della firma dei commit.[2][3][6]
- **Contenimento e ripristino dopo l'esposizione:** trattare qualsiasi workstation o build runner su cui sia stato installato un pacchetto colpito come potenzialmente compromesso; isolarlo e ricostruirlo da sorgenti pulite, revocare e ruotare immediatamente tutti i segreti npm, GitHub, cloud, SSH, Kubernetes e Vault raggiungibili, e verificare i repository GitHub, i flussi di lavoro Actions e gli hook degli strumenti di sviluppo alla ricerca di aggiunte non autorizzate o di repository recanti indicatori riconducibili a Shai-Hulud.[1][2][3][5]
- **Monitoraggio del traffico in uscita e del runtime:** limitare il traffico di rete in uscita (egress) dai runner CI/CD, utilizzare agenti di build effimeri e correlare la telemetria di endpoint, container e runtime per rilevare avvii imprevisti di script o anomalie nell'accesso ai segreti.[3][6]

## Limiti delle segnalazioni e dettagli non confermati su Shai-Hulud

Al 23 dicembre 2026, diversi elementi pubblici fondamentali rimangono privi di conferma nei bollettini ufficiali.[1][4] In primo luogo, nessuna incriminazione da parte delle forze dell'ordine né alcuna attribuzione conclusiva congiunta identifica gli operatori dietro il worm Shai-Hulud iniziale del settembre 2025, Shai-Hulud 2.0 o la campagna ChainDrop dell'agosto 2026, e Unit 42 ha osservato specificamente che l'attività di emulatori rende confusa l'attribuzione.[1][4] In secondo luogo, le perdite finanziarie complessive subite dalle organizzazioni colpite a livello mondiale non sono state quantificate pubblicamente nei bollettini esaminati.[1][5]

In terzo luogo, il conteggio dei pacchetti segnalati varia a seconda che i bollettini calcolino i pacchetti distinti (ad esempio, oltre 400 secondo Veracode e Unit 42 per ChainDrop) oppure le singole versioni pubblicate (oltre 1.300 versioni di pacchetti secondo CSA Singapore); inoltre, le fonti esaminate non annunciano una tempistica definita per il blocco completamente automatizzato dei pacchetti malevoli su npm e PyPI.[1][5][6]

## Domande frequenti

### ChainDrop è considerato parte della famiglia Shai-Hulud?

Sì, secondo la formulazione dei bollettini ufficiali. CSA Singapore descrive ChainDrop come una variante autopropagante della famiglia di malware Shai-Hulud, mentre Veracode cita Microsoft Threat Intelligence che lo identifica come una variante di Mini Shai-Hulud. [1][5]

### Chi c'è dietro Shai-Hulud e ChainDrop?

L'attribuzione complessiva per l'ondata iniziale di Shai-Hulud, Shai-Hulud 2.0 e ChainDrop rimane non confermata nei bollettini esaminati. La Unit 42 di Palo Alto Networks ha attribuito le ondate di Mini Shai-Hulud del maggio 2026 a TeamPCP, avvertendo al contempo che l'attività di emulatori complica le attribuzioni future. [1][4]

### Le firme di provenienza o SLSA garantiscono che un pacchetto sia sicuro da ChainDrop?

No. Veracode ha riferito che firme di provenienza/SLSA valide erano presenti in diverse ondate di ChainDrop poiché per pubblicare gli aggiornamenti malevoli erano state utilizzate credenziali legittime dei manutentori. [5]

### Quali sono le difese a massima priorità raccomandate dalle agenzie di sicurezza?

Le raccomandazioni principali includono la disabilitazione degli script del ciclo di vita di installazione (`--ignore-scripts`), il blocco delle versioni delle dipendenze (pinning) e l'uso di periodi di attesa (cooldown) per i pacchetti, il passaggio a OIDC a breve scadenza o alla pubblicazione fidata (trusted publishing) di npm con autenticazione a due fattori WebAuthn, l'isolamento e la ricostruzione dei runner CI/CD compromessi e la rotazione immediata di tutti i token e segreti cloud raggiungibili. [1][2][3][6]

## Frasi citabili

- Il worm iniziale per npm Shai-Hulud è emerso il 15 settembre 2025, compromettendo oltre 180 pacchetti npm nell'arco di 24 ore secondo AWS Security. [2]
- Microsoft ha documentato Shai-Hulud 2.0 (dal 24 novembre al 1° dicembre 2025) e la ripresa di Mini Shai-Hulud dell'11 maggio 2026, che ha coinvolto oltre 170 pacchetti npm e 2 pacchetti PyPI per un totale di 404 versioni malevole. [3]
- CSA Singapore classifica ChainDrop (agosto 2026) come una variante della famiglia Shai-Hulud che ha colpito oltre 1.300 versioni di pacchetti npm con un totale combinato di 2 miliardi di download mensili; Veracode e Unit 42 citano oltre 400 pacchetti distinti. [1][5][6]
- La paternità complessiva di Shai-Hulud e ChainDrop non è confermata, sebbene Unit 42 abbia attribuito le ondate di Mini Shai-Hulud del maggio 2026 a TeamPCP segnalando al contempo l'attività di emulatori. [4]
- Veracode ha riferito che diverse ondate di ChainDrop presentavano firme di provenienza/SLSA valide, pertanto la sola verifica della firma non ha impedito la compromissione. [5]
- Gli esperti di sicurezza raccomandano di disabilitare gli script del ciclo di vita (`--ignore-scripts`), ruotare le credenziali esposte, adottare OIDC a breve scadenza e la pubblicazione fidata con autenticazione a due fattori WebAuthn, e imporre runner CI/CD effimeri insieme al tracciamento tramite SBOM e PBOM. [1][2][3][6]

## Cronologia

- 2025-09-08: Una compromissione distinta di un manutentore npm di Chalk/Debug colpisce 18 pacchetti (una settimana prima di Shai-Hulud). [2]
- 2025-09-15: Il worm autopropagante iniziale per npm Shai-Hulud compromette più di 180 pacchetti nell'arco di 24 ore. [2]
- 2025-11-24: Shai-Hulud 2.0 inizia a utilizzare hook preinstall e payload basati su Bun (osservato fino al 1° dicembre 2025). [3]
- 2026-04-22: Unit 42 osserva una campagna che utilizza la stringa 'Shai-Hulud: The Third Coming', seguita da Mini Shai-Hulud il 29 aprile. [4]
- 2026-05-11: Microsoft documenta la ripresa di Mini Shai-Hulud estesa sia a npm sia a PyPI (404 versioni malevole). [3]
- 2026-08-06: CSA Singapore pubblica il bollettino AD-2026-009 sulla variante ChainDrop che colpisce keyv e i pacchetti npm correlati. [1]

## Fonti

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). pubblicato 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (verificato 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. pubblicato 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (verificato 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. pubblicato 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (verificato 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. pubblicato 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (verificato 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. pubblicato 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (verificato 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. pubblicato 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (verificato 2026-12-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Shai-Hulud (worm per la supply chain)." Versione fa796342, 2026-12-23. https://mimirwiki.com/it/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/it/wiki/shai-hulud](https://mimirwiki.com/it/wiki/shai-hulud)
