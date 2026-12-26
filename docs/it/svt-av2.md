---
title: "SVT-AV2 (Scalable Video Technology for AV2)"
subtitle: "Encoder software open-source con licenza BSD-3-Clause-Clear per il formato video AV2 di AOMedia, con la prima versione ufficiale v0.1 pubblicata a dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/svt-av2
language: it
page_class: entity
revision_sha256: 86a91abd19a7e9e360e0e4926b15e2965a92a02ea7426c0e6998b9aa19b6c748
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/svt-av2.md
  txt: https://mimirwiki.com/it/wiki/svt-av2.txt
  json: https://mimirwiki.com/it/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/it/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/it/wiki/svt-av2](https://mimirwiki.com/it/wiki/svt-av2)

# SVT-AV2 (Scalable Video Technology for AV2)

> Dopo il rilascio della specifica AV2 v1.0.0 e del codice di riferimento libavm da parte di AOMedia il 28 maggio 2026, il repository SVT-AV2 (creato il 26 marzo 2026) è divenuto testabile pubblicamente a dicembre 2026, raggiungendo la prima versione ufficiale v0.1 (commit 3864e44), taggata il 22 dicembre 2026 e pubblicata su GitHub il 25 dicembre 2026 (01:19 UTC). SVT-AV2 v0.1 supporta la codifica ad accesso casuale (VOD) con input YUV/Y4M a 8 e 10 bit, preset da MRS (-2) a M5 (predefinito M5) e codifica multi-vista (da 2 a 4 viste), generando output IVF o raw OBU verificato bit-exact rispetto a libavm v1.0.0. Al 26 dicembre 2026 contava 250 stelle, 18 fork e 27 issue aperte su GitHub; sintesi della grana della pellicola, metadati HDR, modalità real-time e codifica lossless non sono ancora supportati. I benchmark indipendenti di velocità e BD-rate restano non confermati.

SVT-AV2 (Scalable Video Technology for AV2) è un encoder video software open-source per la specifica di codifica video AV2 dell'Alliance for Open Media (AOMedia), sviluppato nell'ambito dell'AOMedia Software Implementation Working Group (SIWG). Distribuito con licenza BSD 3-Clause Clear License, si basa sull'architettura di SVT-AV1 e fornisce sia una libreria di codifica sia uno strumento a riga di comando denominati svtav2.

**Noto anche come:** Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2, Encoder AV2

## Fatti chiave

- **Gruppo di lavoro:** AOMedia Software Implementation Working Group (SIWG) [5]
- **Licenza:** BSD 3-Clause Clear License + AOMedia Patent License 1.0 [6]
- **Prima versione ufficiale:** v0.1 (taggata il 22 dic 2026; pubblicata il 25 dic 2026 alle 01:19 UTC; commit 3864e44) [3]
- **Nome binario / libreria:** svtav2 (CLI e libreria encoder) [1]
- **Metriche GitHub:** 250 stelle, 18 fork, 27 issue aperte (al 26 dic 2026) (al 2026-12-26) [2]
- **Specifica del codec sottostante:** AV2 v1.0.0 (rilasciata il 28 maggio 2026 da AOMedia) [8]

## Dati essenziali

- **Nome:** SVT-AV2 (svtav2) [5]
- **Organizzazione:** Alliance for Open Media (SIWG) [5]
- **Linguaggio principale:** C (con SIMD x86-64 e AArch64) [2]
- **Licenza:** BSD 3-Clause Clear License [6]
- **Creazione del repository:** 26 marzo 2026 [2]
- **Ultima versione:** v0.1 (tag 2026-12-22; pubblicata il 2026-12-25) [4]
- **Riferimento bitstream:** libavm v1.0.0 (specifica AV2) [5]
- **Piattaforme (CI):** Linux, macOS, Windows (x86-64 e AArch64 a 64 bit) [7]

## Rapporto con SVT-AV1 e la specifica AV2

SVT-AV2 implementa il formato di codifica video di nuova generazione **AV2** di AOMedia sull'architettura multi-thread e basata su processi Scalable Video Technology (SVT), ereditata da SVT-AV1 (fondato da Intel con Netflix e adottato dall'AOMedia SIWG nell'agosto 2020).[5] AOMedia ha rilasciato la specifica **AV2 Bitstream & Decoding Process Specification v1.0.0** e il relativo software di riferimento `avm` il **28 maggio 2026**, evidenziando obiettivi legati a una maggiore efficienza di compressione, streaming, broadcasting, videoconferenze, AR/VR, distribuzione split-screen e una migliore gestione dei contenuti dello schermo.[8][9]

Destinato ad ambienti di produzione VOD, comunicazioni in tempo reale (RTC), live streaming e immagini statiche, SVT-AV2 distribuisce sia la libreria di codifica sia l'applicazione a riga di comando con il nome `svtav2`.[5] La copertura giornalistica tecnologica indipendente di Phoronix ha osservato che Intel e le organizzazioni partner guidano lo sviluppo come progetto formale di AOMedia, inquadrandolo come il percorso successore di SVT-AV1.[10][11]

## Versione v0.1 di dicembre 2026 e funzionalità attuali

Dopo le precedenti release candidate come la `v0.1-rc2` segnalata il 19 dicembre 2026, `AOMediaCodec/SVT-AV2` ha pubblicato la sua prima versione ufficiale, **`v0.1`**, taggata il 22 dicembre 2026 (commit `3864e44`, verificato tramite GPG da Christopher Degawa) e rilasciata su GitHub il 25 dicembre 2026 alle 01:19 UTC.[3][4][11] Il changelog completo della versione `v0.1` elenca:

- **Encoder**: la modalità VBR a passaggio singolo amplia l'intervallo massimo di q in base all'entità di un elevato sforamento della dimensione del fotogramma (frame overshoot) (#609); ottimizzazioni per la trasformata tra componenti (Cross-component transform, CCTX) tramite la correlazione dei coefficienti U/V e per la trasformata secondaria inter-frame (Inter Secondary Transform, IST) (#612).[4]
- **Arm**: aggiunta un'implementazione Neon dell'interpolazione bicubica del gradiente ad alta profondità di bit per il perfezionamento del flusso ottico (#611).[4]
- **Build e CI**: reimportato il file `PATENTS` da `avm` e rinominato `PATENTS.md` in `PATENTS` (#610); le build delle pull request provenienti da fork eseguono il checkout dell'esatto commit head della PR e individuano l'azione di compilazione in modalità cone (#613).[4]

Secondo il file README del repository, la versione `v0.1` verifica la ricostruzione bit-exact rispetto a `libavm v1.0.0`, supporta la codifica ad **accesso casuale (VOD)** con preset **MRS (-2), MR (-1), da M0 a M5** (M5 predefinito), il controllo del bitrate tramite CRF (predefinito), CQP, capped CRF e VBR a 1/2 passaggi (CBR solo in modalità sperimentale a bassa latenza), input raw YUV o Y4M a **8 bit/10 bit** (4:2:0, 4:2:2, 4:4:4), **da 2 a 4 flussi multi-vista** e output IVF o raw OBU.[5] Le funzionalità **non ancora supportate** includono la sintesi della grana della pellicola, i metadati HDR, la segnalazione della descrizione del colore, il ridimensionamento/scaling dei riferimenti, gli switch frame, la codifica lossless, la segmentazione (`--aq-mode 1`, mappe ROI) e la modalità in tempo reale (`--rtc`); le versioni upstream di FFmpeg, GStreamer, HandBrake e libavif non integrano ancora SVT-AV2 (esiste una serie di patch in `ffmpeg_plugin/` per FFmpeg n9.0).[5][11]

## Requisiti di compilazione, supporto SIMD e licenze

SVT-AV2 si compila con CMake esclusivamente su piattaforme a 64 bit (i target a 32 bit non sono supportati); le build x86-64 richiedono inoltre NASM.[5][7] L'integrazione continua (CI) copre **Linux x86-64** (GCC, Clang), **macOS** su Apple Silicon e x86-64 (Apple Clang) e **Windows x86-64** (Visual Studio 2019, MinGW-w64 GCC).[7]

Il dispatch della CPU a runtime seleziona l'implementazione SIMD più veloce supportata: **SSE2, SSSE3, SSE4.1, AVX2 e AVX-512** su x86-64, e **Neon** (inclusi RDM, DotProd, I8MM), **SVE** e **SVE2** su AArch64.[7] La documentazione raccomanda l'uso di molti core insieme ad AVX2 o Neon, segnalando che i preset da MRS a M0 possono consumare oltre 1 GB di memoria anche su brevi clip a seconda della risoluzione, del lookahead e del livello di parallelismo (`--lp`, da 0 a 6).[7]

L'encoder è rilasciato sotto la **BSD 3-Clause Clear License** (copyright 2021, Alliance for Open Media), che consente la ridistribuzione commerciale nel rispetto degli obblighi di avviso, pur non concedendo esplicitamente **alcuna licenza brevettuale espressa o implicita** all'interno del file BSD stesso; il README del repository segnala l'abbinamento con la **Alliance for Open Media Patent License 1.0**.[5][6]

## Attività del repository ed elementi non confermati

Al 26 dicembre 2026, lo snapshot delle API di GitHub per `AOMediaCodec/SVT-AV2` registrava **250 stelle**, **18 fork**, **14 watcher** e **27 issue aperte** (creato il 26 marzo 2026; linguaggio principale C).[2] Si noti che `README.md` specifica che il progetto mantiene attualmente al massimo 10 pull request aperte e accoglie contributi assistiti dall'IA attentamente revisionati secondo la politica di AOMedia.[5]

Al 26 dicembre 2026, **nessun benchmark indipendente sull'efficienza di compressione BD-rate o sulla velocità di codifica** che confrontasse SVT-AV2 `v0.1` con SVT-AV1 o `libavm` era stato pubblicato (Phoronix ha osservato che i test preliminari su CPU stavano appena iniziando il 25 dicembre), e le **tempistiche di distribuzione commerciale dei decoder hardware AV2** rimangono non confermate nelle fonti citate.[5][10]

## Domande frequenti

### In che modo SVT-AV2 si differenzia da SVT-AV1 e quando è stata rilasciata la specifica AV2?

SVT-AV2 è progettato per il più recente codec video AV2 di AOMedia, riutilizzando al contempo l'architettura multi-thread SVT introdotta da SVT-AV1. AOMedia ha rilasciato la specifica AV2 v1.0.0 e il software di riferimento il 28 maggio 2026. [5][8]

### Cosa è cambiato nella prima versione ufficiale SVT-AV2 v0.1?

SVT-AV2 v0.1 (taggata il 22 dicembre 2026) ha ampliato l'intervallo massimo di q in VBR a passaggio singolo per forti sforamenti di dimensione (#609), ottimizzato le trasformate CCTX e IST (#612), aggiunto l'interpolazione bicubica del gradiente ad alta profondità di bit per Arm Neon (#611), rinominato PATENTS.md in PATENTS da avm (#610) e corretto i checkout della CI per le PR da fork (#613). [4]

### SVT-AV2 può essere incluso in software di streaming commerciale?

Sì, secondo i termini della BSD 3-Clause Clear License (unitamente alla AOMedia Patent License 1.0 indicata nel README), a condizione che vengano mantenute le note di copyright e di esclusione di responsabilità. Si noti che la v0.1 è una versione preliminare le cui opzioni CLI, l'output e le API possono variare tra un commit e l'altro. [5][6]

### Quali sono i nomi della libreria e dello strumento a riga di comando di SVT-AV2?

Sia la libreria dell'encoder sia l'eseguibile a riga di comando si chiamano svtav2. [1][5]

### Quali piattaforme, CPU e funzionalità sono supportate o assenti nella versione v0.1?

SVT-AV2 si compila su Linux, macOS e Windows a 64 bit con istruzioni SIMD x86-64 (fino ad AVX-512, richiede NASM) e AArch64 (Neon, SVE, SVE2). La codifica ad accesso casuale (VOD) a 8/10 bit e i flussi multi-vista da 2 a 4 viste funzionano, mentre la sintesi della grana della pellicola, i metadati HDR, la codifica lossless, la segmentazione, la modalità in tempo reale e il supporto upstream in FFmpeg/HandBrake non sono ancora inclusi. [5][7]

## Frasi citabili

- SVT-AV2 v0.1 (commit 3864e44, taggata il 22 dicembre 2026 e pubblicata il 25 dicembre 2026) è la prima versione ufficiale dell'encoder software AV2 dell'AOMedia SIWG. [3][4]
- AOMedia ha rilasciato la specifica AV2 v1.0.0 e il codice di riferimento libavm il 28 maggio 2026. [8]
- SVT-AV2 è distribuito con licenza BSD 3-Clause Clear License (che esclude concessioni brevettuali) affiancata dalla AOMedia Patent License 1.0 citata nel README. [5][6]
- Al 26 dicembre 2026, AOMediaCodec/SVT-AV2 contava 250 stelle, 18 fork e 27 issue aperte su GitHub; i benchmark indipendenti di BD-rate e velocità restano non confermati. [2][10]

## Cronologia

- 2020-08: Il predecessore SVT-AV1 viene adottato dall'AOMedia Software Implementation Working Group. [5]
- 2026-03-26: Viene creato il repository GitHub AOMediaCodec/SVT-AV2. [2]
- 2026-05-28: AOMedia rilascia la specifica AV2 Bitstream & Decoding Process Specification v1.0.0 e il codice di riferimento AVM. [8]
- 2026-12-19: Phoronix segnala la prima disponibilità pubblica di SVT-AV2 alla release candidate v0.1-rc2. [11]
- 2026-12-22: SVT-AV2 v0.1 (commit 3864e44) viene taggata come prima versione ufficiale. [3]
- 2026-12-25: SVT-AV2 v0.1 viene pubblicata su GitHub Releases (01:19 UTC) e trattata da Phoronix. [4][10]

## Fonti

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (verificato 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (verificato 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. pubblicato 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (verificato 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. pubblicato 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (verificato 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (verificato 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (verificato 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (verificato 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. pubblicato 2026-05-28. https://av2.aomedia.org/ (verificato 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (verificato 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. pubblicato 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (verificato 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. pubblicato 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (verificato 2026-12-26; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "SVT-AV2 (Scalable Video Technology for AV2)." Versione 86a91abd, 2026-12-26. https://mimirwiki.com/it/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/it/wiki/svt-av2](https://mimirwiki.com/it/wiki/svt-av2)
