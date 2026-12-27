---
title: "Bazel"
subtitle: "Sistema open source multilinguaggio per la compilazione e i test derivato dallo strumento interno Blaze di Google"
canonical_url: https://mimirwiki.com/it/wiki/bazel
language: it
page_class: entity
revision_sha256: ba089393589eab97a57e8fb9e9db993a4ea7ab07d7ca6e497d55a3f75140df74
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/bazel.md
  txt: https://mimirwiki.com/it/wiki/bazel.txt
  json: https://mimirwiki.com/it/wiki/bazel.json
  jsonld: https://mimirwiki.com/it/wiki/bazel.jsonld
translations:
  en: https://mimirwiki.com/wiki/bazel
  ko: https://mimirwiki.com/ko/wiki/bazel
  ja: https://mimirwiki.com/ja/wiki/bazel
  zh: https://mimirwiki.com/zh/wiki/bazel
  es: https://mimirwiki.com/es/wiki/bazel
  de: https://mimirwiki.com/de/wiki/bazel
  fr: https://mimirwiki.com/fr/wiki/bazel
  pt: https://mimirwiki.com/pt/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/it/wiki/bazel](https://mimirwiki.com/it/wiki/bazel)

# Bazel

> Bazel automatizza build e test su grandi monorepo e progetti multi-repository in linguaggi come Java, C++, Go, Android e iOS su Linux, macOS e Windows. Il doppio modello di rilascio affianca release rolling bisettimanali (Bazel 10) a versioni LTS guidate dalla release Active 9.4.0 (supportata fino a dicembre 2028), oltre alle versioni Maintenance 8.9.0 e 7.7.3; nell'ottobre 2026, a BazelCon è stata inoltre annunciata la BUILD Foundation sotto la Linux Foundation. Nella issue GitHub #32824 (19 novembre 2026), i manutentori hanno presentato Project Skymetal, una migrazione incrementale da Java a Rust volta a eliminare la JVM. Dai primi prototipi su build con uso intensivo di cache remota, la proposta fissa obiettivi (non risultati già raggiunti) di oltre il 50% di risparmio sul picco RSS e oltre il 25% di riduzione di CPU e tempo totale, senza data di completamento.

Bazel è uno strumento open source per l'automazione della compilazione (build) e dei test del software, rilasciato originariamente da Google e derivato dal suo sistema di build interno, Blaze. Distribuito con licenza Apache-2.0 e scritto principalmente in Java, supporta compilazioni multilinguaggio e multipiattaforma mediante file di configurazione in Starlark, analisi incrementale delle dipendenze, caching ed esecuzione remota.

**Noto anche come:** bazelbuild/bazel, Project Skymetal

## Fatti chiave

- **Licenza:** Apache-2.0 [6]
- **Linguaggio principale:** Java (file BUILD scritti in Starlark) [2]
- **Release LTS attiva:** Bazel 9.4.0 (fine supporto dic. 2028) (al 2026-12-27) [4]
- **Repository GitHub:** 26.251 stelle / 4.750 fork (creato il 12 giugno 2014) (al 2026-12-27) [6]
- **Obiettivi di Project Skymetal:** Oltre 50% sul picco RSS, oltre 25% su CPU/wall-time (obiettivi, non raggiunti) (al 2026-12-27) [7]

## Dati essenziali

- **Progetto:** Bazel (bazelbuild/bazel) [5]
- **Origine interna:** Google Blaze [3]
- **Linguaggio di build:** Starlark [2]
- **Licenza:** Apache-2.0 [6]
- **Linguaggio principale di implementazione:** Java [6]
- **Piattaforme:** Linux, macOS, Windows [1]
- **Creazione del repository:** 12 giugno 2014 [6]
- **Rami LTS supportati:** 9.4.0 (Active), 8.9.0 e 7.7.3 (Maintenance) [4]

## Panoramica, derivazione da Blaze e funzionalità principali

**Bazel** è uno strumento open source di build e test che esegue compilatori, linker e pacchettizzatori su codebase multilinguaggio e multipiattaforma, dai piccoli progetti fino a enormi monorepo.[1][3] Si è evoluto dallo strumento di build interno di Google **Blaze**, il cui nome compare ancora in alcune parti del codice sorgente, sebbene la documentazione del progetto inviti gli utenti a indicare lo strumento open source con il nome Bazel.[3] Il suo repository GitHub (`bazelbuild/bazel`) è stato creato il **12 giugno 2014**, adotta la licenza **Apache-2.0**, è implementato principalmente in **Java** e al 27 dicembre 2026 registrava **26.251 stelle**, **4.750 fork** e **2.549 issue e pull request aperte**.[5][6]

I concetti fondamentali del flusso di lavoro di Bazel includono:[1][2][3]

- **File BUILD in Starlark:** gli sviluppatori dichiarano target di compilazione, input, dipendenze e regole di build nei file `BUILD` utilizzando **Starlark**, un linguaggio di estensione domain-specific progettato per una configurazione deterministica e strutturata.[2]
- **Pipeline di build in tre fasi:** Bazel carica i file `BUILD` pertinenti, analizza input e dipendenze per costruire un grafo delle azioni ed esegue le azioni di compilazione ricompilando in modo incrementale solo i target interessati.[1][2]
- **Caching ed esecuzione remota:** il caching integrato, locale e distribuito, unito all'esecuzione remota opzionale, consente ai team di delegare compilazioni e test a cluster di build remoti su **Linux, macOS e Windows**.[1][3]
- **Regole multilinguaggio:** le regole integrate e quelle mantenute dalla comunità coprono linguaggi ed ecosistemi tra cui **Java, C++, Go, Android e iOS**.[1][3]

## Modello di rilascio e versioni supportate

A partire da Bazel 4.0, il progetto mantiene due canali di rilascio paralleli: **rolling release** pubblicate circa ogni due settimane (allineate alla baseline interna di Blaze in Google, senza backport) e **versioni con supporto a lungo termine (LTS)**.[4]

| Canale | Fase di supporto | Ultima versione | Fine del supporto |
| --- | --- | --- | --- |
| **Bazel 10** | Rolling | Pagina delle rolling release | N/D [4] |
| **Bazel 9** | **Active** | **`9.4.0`** | **Dicembre 2028** [4] |
| **Bazel 8** | Maintenance | `8.9.0` | Dicembre 2027 [4] |
| **Bazel 7** | Maintenance | `7.7.3` | Dicembre 2026 [4] |
| **Bazel 6 / 5 / 4** | Deprecato (Deprecated) | `6.6.0` / `5.4.1` / `4.2.4` | Dic. 2025 / Gen. 2025 / Gen. 2024 [4] |

## BUILD Foundation e BazelCon 2026

Durante la conferenza **BazelCon 2026** ad Amsterdam (oltre 500 ingegneri specializzati in sistemi di build, secondo il resoconto pubblicato da EngFlow il 20 ottobre), i relatori hanno annunciato la creazione della **BUILD Foundation** sotto l'egida della **Linux Foundation**, con l'obiettivo di offrire una sede neutrale rispetto ai fornitori per finanziare gli strumenti di sviluppo e coordinare le roadmap a lungo termine dell'ecosistema a fianco del team principale di Bazel in Google.[8][9]

I resoconti della conferenza hanno inoltre evidenziato l'evoluzione dei carichi di lavoro degli sviluppatori: molteplici agenti di programmazione basati su IA eseguiti in parallelo all'interno di worktree Git avviano istanze concorrenti del server Bazel, aumentando la pressione su memoria e CPU sia sulle macchine locali sia sui sistemi di integrazione continua (CI).[8][9]

## Project Skymetal: proposta di migrazione incrementale a Rust

Il **19 novembre 2026**, il manutentore di Bazel `meisterT` ha aperto la issue GitHub **`#32824`** (*Project Skymetal: Incrementally Porting Bazel from Java to Rust*, con 10 commenti al 27 dicembre 2026), illustrando nel dettaglio un piano esplorativo di migrazione incrementale presentato per la prima volta a BazelCon 2026.[7][8] La proposta punta a un porting che preservi in larga misura il comportamento esistente, mantenendo intatte la Build API e la semantica di Starlark, con l'obiettivo finale di **rimuovere completamente la JVM**, eliminando la latenza di avvio, **da 150 a 300 MB di metaspace** e l'overhead di collegamento tra due heap distinti.[7]

Sulla base dei primi prototipi, la proposta fissa alcuni **obiettivi** (non risultati già raggiunti o rilasciati in produzione) per le compilazioni in cui la maggior parte delle azioni sfrutta la cache remota:[7]

- **Obiettivo di memoria:** **oltre il 50% di risparmio sul picco RSS del processo** (obiettivo, non ancora raggiunto).[7]
- **Obiettivo di prestazioni:** **oltre il 25% di riduzione del consumo di CPU e del tempo totale di esecuzione (wall-time)** (obiettivo, non ancora raggiunto), con benefici cumulativi man mano che vengono migrati ulteriori sottosistemi.[7]

La issue spiega perché sono stati scelti **Rust** e un'architettura **incrementale in-process** rispetto alle alternative: **Go** mantiene l'overhead del garbage collector su heap di grandi dimensioni e percorsi ad alta intensità di Protocol Buffers; **Zig** è stato giudicato non ancora sufficientemente stabile per la scala e il ciclo di vita di Bazel; infine **C++** complica la valutazione concorrente del DAG di Skyframe a causa dei rischi legati a data race e gestione del ciclo di vita della memoria.[7] Rust offre una deallocazione deterministica e garanzie di sicurezza per thread e memoria a tempo di compilazione, potendo inoltre contare su precedenti rilevanti come **`buck2`** e **`starlark-rust`**.[7] Citando vent'anni di **legge di Hyrum (Hyrum's Law)** accumulati nelle regole di build e nelle integrazioni, il team ha scartato una riscrittura da zero affinché Java possa fungere da oracolo continuo, distribuendo le porzioni migrate dietro **feature flag a livelli** e condividendo tipi fondamentali come `PathFragment` tramite un **layout di memoria off-heap `#[repr(C)]` a copia singola**, letto direttamente sul posto da entrambi i linguaggi.[7]

Al 27 dicembre 2026, Project Skymetal rimane una **proposta di tracciamento aperta** senza alcuna tempistica di completamento confermata, senza una decisione su quando iniziare a trasferire il motore Skyframe stesso e senza benchmark di produzione end-to-end verificati.[7]

## Domande frequenti

### A cosa serve Bazel?

Bazel è uno strumento open source per l'automazione della compilazione e dei test derivato dal sistema interno Blaze di Google. Supporta build incrementali, memorizzabili in cache ed eseguibili da remoto per linguaggi e piattaforme quali Java, C++, Go, Android e iOS su Linux, macOS e Windows. [1][3]

### In quale linguaggio sono scritti i file BUILD di Bazel?

I file BUILD di Bazel e le regole di compilazione personalizzate sono scritti in Starlark, un linguaggio di estensione domain-specific strutturato. [2]

### Quali versioni di Bazel sono attualmente supportate?

Bazel 9.4.0 è la versione LTS Active (supportata fino a dicembre 2028), mentre Bazel 8.9.0 (fino a dicembre 2027) e Bazel 7.7.3 (fino a dicembre 2026) si trovano nella fase Maintenance. Bazel 10 segue invece il canale di rilascio rolling bisettimanale. [4]

### Che cos'è Project Skymetal?

Project Skymetal è una proposta per Bazel (issue GitHub #32824, aperta il 19 novembre 2026) volta a effettuare il porting incrementale in-process di Bazel da Java a Rust, preservando la Build API e la semantica di Starlark con l'obiettivo finale di eliminare la JVM. [7]

### Project Skymetal ha già raggiunto un risparmio del 50% di memoria e del 25% di CPU?

No. Nella issue GitHub #32824, il risparmio superiore al 50% sul picco RSS del processo e le riduzioni superiori al 25% di CPU e tempo totale (wall-time) sono indicati esplicitamente come obiettivi basati sui primi prototipi per build con forte uso della cache remota, non come risultati ottenuti in produzione. Non è stata confermata alcuna data di completamento. [7]

### Perché la proposta per Bazel ha scelto Rust invece di Go, Zig o C++?

La issue #32824 osserva che Go mantiene l'overhead del garbage collector su heap di grandi dimensioni, Zig non è stato ritenuto ancora abbastanza stabile per la scala di questa codebase e C++ comporta rischi di data race e gestione dei cicli di vita nella valutazione concorrente del DAG di Skyframe. Rust offre una gestione deterministica della memoria, sicurezza verificata a tempo di compilazione ed esperienze pregresse come buck2 e starlark-rust. [7]

## Frasi citabili

- Bazel è uno strumento open source di build e test con licenza Apache-2.0 derivato dal sistema interno Blaze di Google, che utilizza Starlark per i file BUILD e le regole. [2][3][6]
- Al 27 dicembre 2026, il repository bazelbuild/bazel su GitHub (creato il 12 giugno 2014) contava 26.251 stelle, 4.750 fork e 2.549 issue e pull request aperte, con Java come linguaggio principale. [6]
- La matrice di supporto di Bazel elenca Bazel 10 come Rolling, Bazel 9.4.0 come LTS Active (fine supporto dic. 2028), Bazel 8.9.0 come Maintenance (fine supporto dic. 2027) e Bazel 7.7.3 come Maintenance (fine supporto dic. 2026). [4]
- Durante BazelCon 2026 ad Amsterdam è stata annunciata la BUILD Foundation della Linux Foundation come struttura neutrale rispetto ai fornitori per il finanziamento e il coordinamento dell'ecosistema. [8][9]
- La issue GitHub #32824 (Project Skymetal, aperta il 19 novembre 2026) propone un porting incrementale in-process da Java a Rust con l'obiettivo finale di rimuovere la JVM (inclusi da 150 a 300 MB di metaspace) senza modificare la Build API o la semantica di Starlark. [7]
- Project Skymetal fissa obiettivi (non risultati già raggiunti) di oltre il 50% di risparmio sul picco RSS del processo e oltre il 25% di riduzione di CPU e tempo totale (wall-time) su build ad alto utilizzo di cache remota, sulla base dei primi prototipi. [7]
- Project Skymetal utilizza un layout di memoria off-heap #[repr(C)] a copia singola (ad esempio per PathFragment) condiviso tra Java e Rust durante la migrazione dietro feature flag a livelli. [7]

## Cronologia

- 2014-06-12: Viene creato il repository GitHub bazelbuild/bazel. [6]
- 2026-10-20: EngFlow pubblica il proprio resoconto di BazelCon 2026, trattando l'annuncio della BUILD Foundation e le prime esplorazioni di Google su Skymetal. [8]
- 2026-10-21: Il blog System/5 di Julio Merino pubblica un resoconto di BazelCon 2026 che evidenzia la BUILD Foundation, il carico di concorrenza generato dagli agenti IA e Project Skymetal. [9]
- 2026-11-19: Il manutentore di Bazel meisterT apre la issue GitHub #32824 illustrando il piano di migrazione incrementale da Java a Rust di Project Skymetal e i relativi obiettivi prestazionali. [7]
- 2026-12-27: La issue GitHub #32824 riceve un aggiornamento (10 commenti in totale); bazelbuild/bazel raggiunge 26.251 stelle e 4.750 fork. [6][7]

## Fonti

1. Bazel official homepage. Bazel Project. https://bazel.build/ (verificato 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (verificato 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (verificato 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (verificato 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (verificato 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (verificato 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). pubblicato 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (verificato 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. pubblicato 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (verificato 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). pubblicato 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (verificato 2026-12-27; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Bazel." Versione ba089393, 2026-12-27. https://mimirwiki.com/it/wiki/bazel
---

Canonical page: [https://mimirwiki.com/it/wiki/bazel](https://mimirwiki.com/it/wiki/bazel)
