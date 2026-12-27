---
title: "dav1d (decodificatore AV1)"
subtitle: "Decodificatore CPU open source e multipiattaforma per il formato video AV1 mantenuto da VideoLAN"
canonical_url: https://mimirwiki.com/it/wiki/dav1d
language: it
page_class: entity
revision_sha256: da92e144708b28f28ce687ec1fef439546bd82b15e6ec6aafaf7b80c36dfc846
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/it/wiki/dav1d.md
  txt: https://mimirwiki.com/it/wiki/dav1d.txt
  json: https://mimirwiki.com/it/wiki/dav1d.json
  jsonld: https://mimirwiki.com/it/wiki/dav1d.jsonld
translations:
  en: https://mimirwiki.com/wiki/dav1d
  ko: https://mimirwiki.com/ko/wiki/dav1d
  ja: https://mimirwiki.com/ja/wiki/dav1d
  zh: https://mimirwiki.com/zh/wiki/dav1d
  es: https://mimirwiki.com/es/wiki/dav1d
  de: https://mimirwiki.com/de/wiki/dav1d
  fr: https://mimirwiki.com/fr/wiki/dav1d
  pt: https://mimirwiki.com/pt/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/it/wiki/dav1d](https://mimirwiki.com/it/wiki/dav1d)

# dav1d (decodificatore AV1)

> dav1d è un decodificatore software libero e open source per AV1 sviluppato dai collaboratori di VideoLAN, VLC e FFmpeg con il supporto di AOMedia. Consente una rapida riproduzione AV1 su CPU in browser come Firefox e Chrome, strumenti multimediali quali VLC e FFmpeg, dispositivi con Android 12 o versioni successive e app di Meta e Netflix. La versione 1.6.0 ('Concorde', 2026-12-26) ha introdotto uno scheduler quasi interamente lock-free, offrendo nei test degli sviluppatori una decodifica a 1080p su 64 thread più veloce di circa il 40%.

dav1d è un decodificatore software open source e multipiattaforma per il formato video AV1, sviluppato dalle comunità di VideoLAN, VLC e FFmpeg con la sponsorizzazione della Alliance for Open Media (AOMedia). Il nome è un acronimo ricorsivo dell'inglese 'dav1d is an AV1 decoder' (dav1d è un decodificatore AV1). Scritto in C99 e in assembly ottimizzato manualmente, dav1d decodifica i video AV1 su CPU generiche di dispositivi desktop, mobili ed embedded quando non è disponibile la decodifica hardware dedicata. La versione 1.6.0 ('Concorde'), pubblicata il 2026-12-26, ha rinnovato lo scheduler dei task per ridurre la contesa tra thread sui processori con un elevato numero di core.

**Noto anche come:** libdav1d, decodificatore dav1d

## Fatti chiave

- **Ultima versione:** 1.6.0 ('Concorde'), 2026-12-26 (al 2026-12-27) [1]
- **Licenza:** BSD a 2 clausole (BSD 2-Clause) [4]
- **Linguaggio e compilazione:** C99 e assembly; Meson e Ninja [4]
- **Decodifica 1080p a 64 thread nella 1.6.0:** Circa il 40% più veloce con il nuovo scheduler (misurato dagli sviluppatori) (al 2026-12-26) [1]
- **Progetto successore:** dav2d (decodificatore AV2, annunciato il 2026-05-31) [12]

## Dati essenziali

- **Nome completo:** dav1d is an AV1 decoder [3]
- **Sviluppatori:** Comunità di VideoLAN, VLC e FFmpeg (sponsorizzato da AOMedia) [3]
- **Annuncio iniziale:** 2018-10-01 [3]
- **Prima versione ufficiale:** 0.1.0 ('Gazelle'), 2018-12-11 [16]
- **Ultima versione:** 1.6.0 ('Concorde'), 2026-12-26 (al 2026-12-27) [1]
- **Versione precedente:** 1.5.5 ('Sonic'), 2026-11-27 [2]
- **Licenza:** BSD a 2 clausole (BSD 2-Clause) [4]
- **Scritto in:** C99 e assembly SIMD [4]
- **Sistema di compilazione:** Meson e Ninja [4]
- **Supporto del formato:** Tutte le funzionalità AV1; 8, 10 e 12 bit; 4:2:0, 4:2:2, 4:4:4, monocromatico [16]
- **Vulnerabilità corretta:** CVE-2024-1580 (risolta nella versione 1.4.0) [2]

## Ruolo di dav1d nella riproduzione video AV1

dav1d decodifica AV1, un codec video privo di royalty pubblicato dalla Alliance for Open Media, direttamente sulla CPU del dispositivo.[3][5] Il presidente di VideoLAN Jean-Baptiste Kempf ha presentato il progetto il 2018-10-01, scrivendo che il decodificatore di riferimento di AV1 era una base di codice di ricerca con ampi margini di miglioramento.[3] Le comunità di VideoLAN, VLC e FFmpeg hanno progettato dav1d affinché fosse compatto, veloce, con una gestione ottimale del multithreading e portabile tra diversi sistemi operativi e architetture di processori.[3][4]

Molti dispositivi erano privi di un decodificatore hardware AV1 al debutto del formato e i telefoni di fascia economica, in particolare, ne sono spesso tuttora sprovvisti; pertanto, i browser e le applicazioni video decodificano AV1 via software sulla CPU.[5][8] dav1d supporta l'intera specifica AV1, incluse le profondità di colore a 8, 10 e 12 bit, nonché i profili 4:2:0, 4:2:2, 4:4:4 e monocromatico.[16] È scritto in C99 con ottimizzazioni assembly specifiche per architettura, compilato tramite Meson e Ninja e distribuito sotto la licenza permissiva BSD a 2 clausole (BSD 2-Clause), così da poter essere integrato sia nel software open source sia in quello proprietario.[3][4]

## Dove viene utilizzato dav1d

dav1d funge da decodificatore software AV1 predefinito o integrato nei principali browser web, sistemi operativi mobili, framework multimediali e app di streaming.[5][8][9] In un post di rilascio del 2026-07-17 per la versione 1.5.4, lo sviluppatore Jean-Baptiste Kempf ha stimato che dav1d fosse "probabilmente in esecuzione su miliardi di dispositivi".[15] Analogamente, AOMedia annovera Google Chrome, Safari, Mozilla Firefox, Microsoft Edge, Android, iOS, Windows, macOS, Linux, FFmpeg e VLC tra le piattaforme e gli strumenti che impiegano la libreria.[5]

| Software o piattaforma | Ruolo di dav1d | Data di adozione o segnalazione |
| --- | --- | --- |
| Mozilla Firefox | Decodificatore AV1 predefinito su desktop (Windows, macOS, Linux) a partire da Firefox 67 | Maggio 2019[9] |
| App Android di Netflix | Riproduzione software AV1 con supporto per flussi a 10 bit | 2020-02-05[11] |
| Meta (Reels di Facebook e Instagram) | Decodificatore AV1 nel lettore video per iOS e Android, scelto in seguito a test di benchmark | 2023-02-21[10] |
| Android 12 e successivi | Distribuito tramite l'aggiornamento di sistema Google Play di marzo 2024; inizialmente richiedeva l'adesione esplicita (opt-in) delle app | Segnalazione del 2024-04-19[8] |
| Chrome, Safari, Firefox, Edge | Riproduzione AV1 nei browser web (panoramica AOMedia) | Panoramica del 2026-04-29[5] |
| VLC | Riproduzione AV1 (panoramica AOMedia) | Panoramica del 2026-04-29[5] |
| FFmpeg | Decodificatore `libdav1d`, abilitato in fase di compilazione con `--enable-libdav1d` | Documentazione di FFmpeg, verificata il 2026-12-27[17] |

## Novità e prestazioni in dav1d 1.6.0 Concorde

dav1d 1.6.0, nome in codice 'Concorde', è stato pubblicato il 2026-12-26 come prima versione della serie Concorde.[1][2] Il rilascio comprende 137 commit da 8 collaboratori, di cui oltre 100 realizzati da Henrik Gramner.[1] La principale modifica ingegneristica sostituisce il precedente scheduler dei task con un'architettura quasi interamente lock-free che utilizza un ordinamento esplicito della memoria per il tracciamento dell'avanzamento, uno stack lock-free per i task in attesa, nessun mutex per fotogramma e risvegli dei thread inviati solo quando il lavoro è pronto.[1][2] Secondo l'annuncio di rilascio, tali modifiche hanno ridotto i cambi di contesto (context switch) dei thread a un ventesimo del livello precedente con 64 thread.[1]

L'aggiornamento costruisce inoltre le maschere del filtro di loop (loop filter) nel passaggio di ricostruzione anziché in quello di decodifica entropica, consentendo un avvio anticipato del fotogramma successivo.[1][2] Le informazioni sui blocchi conservate tra i due passaggi sono ora compattate in 8, 16 o 24 byte per blocco, rendendo tale buffer quattro volte più piccolo.[1] Insieme alla riduzione delle dimensioni delle tavolozze, dei livelli del filtro di loop e delle tabelle di probabilità, ciò ha ridotto il picco di utilizzo della memoria a 1080p dal 6% al 17% quando il frame threading (la decodifica simultanea di più fotogrammi) è attivo, e ha reso la decodifica dal 2% al 3% più veloce su un AMD Ryzen 7950X nei test degli sviluppatori.[1] Ulteriori ottimizzazioni riguardano la grana della pellicola (film grain) AVX2 su x86, la grana della pellicola e il codice di predizione e movimento ad alta profondità di bit su AArch64, l'omissione del filtro di loop in caso di maschera vuota, l'omissione del filtro CDEF e la gestione degli argomenti della riga di comando (CLI).[2]

Gli incrementi di velocità riportati di seguito provengono dagli sviluppatori di dav1d, che hanno decodificato un filmato a 1080p prima e dopo l'introduzione del nuovo scheduler; Phoronix e Linuxiac hanno riportato i medesimi dati.[1][6][7] Con il vecchio scheduler, la velocità di decodifica smetteva quasi di crescere oltre i 12 thread e diminuiva oltre i 32.[1] Il post di rilascio precisa che altre macchine forniranno valori differenti.[1]

| Numero di thread | Incremento di velocità con il nuovo scheduler (filmato 1080p) | Misurato da |
| --- | --- | --- |
| 4 o 8 thread | Circa dal 2% al 3% più veloce | Sviluppatori di dav1d[1] |
| 32 thread | Circa il 12% più veloce | Sviluppatori di dav1d[1] |
| 64 thread | Circa il 40% più veloce, con 20 volte meno cambi di contesto | Sviluppatori di dav1d[1] |

## Cronologia delle versioni di dav1d

Dopo l'annuncio del 2018-10-01, dav1d ha raggiunto la prima versione ufficiale, 0.1.0 ('Gazelle'), il 2018-12-11, con pieno supporto alla specifica AV1 fino a 12 bit.[3][16] Nel corso del ramo 1.5.x 'Sonic', il lavoro si è concentrato in gran parte sulla portabilità e su set di istruzioni più recenti come RISC-V, oltre alla manutenzione continua su ARM e x86.[15] La versione 1.5.4 è stata distribuita il 2026-07-17 e la 1.5.5 il 2026-11-27, precedendo immediatamente la 1.6.0 del 2026-12-26.[1][2][15]

Al 2026-12-27, la pagina del progetto su VideoLAN indicava ancora la 1.5.4 come ultima versione, mentre il registro delle modifiche `NEWS` nel repository del codice sorgente copriva già le versioni 1.5.5 e 1.6.0.[2][4] Le correzioni di bug nella 1.6.0 riguardano anche l'output dei livelli spaziali, la segnalazione degli errori di decodifica, gli accessi fuori dai limiti (out-of-bounds) con stride negativi, un arresto anomalo dovuto a stack non allineato su x86-32 e il rifiuto di dimensioni dei fotogrammi eccessive e gruppi di riquadri (tile group) non validi.[2]

## Aggiornamenti di sicurezza, rav1d e il successore dav2d

I decodificatori video complessi elaborano flussi multimediali non attendibili e sono attentamente monitorati per individuare bug legati alla sicurezza della memoria.[14] La vulnerabilità CVE-2024-1580 descriveva un overflow di interi (integer overflow) in dav1d innescato da video con fotogrammi di dimensioni molto grandi, in grado di corrompere la memoria.[13] Il registro delle modifiche di dav1d riporta la correzione nella versione 1.4.0 e la voce nel National Vulnerability Database (NVD) statunitense raccomanda l'aggiornamento a una versione successiva alla 1.4.0.[2][13] I punteggi di base CVSS 3.1 sull'NVD variano a seconda del valutatore: il NIST assegna alla falla un punteggio di 8.8 (Alto), mentre Google, che l'ha segnalata, la valuta 5.9 (Medio).[13]

Da dav1d sono nati due progetti correlati.[12][14] In primo luogo, l'iniziativa Prossimo dell'ISRG e Immunant hanno creato **rav1d**, un porting in Rust sicuro per la memoria (memory-safe) che traduce il codice C di dav1d riutilizzando le sue routine assembly esistenti ottimizzate manualmente.[14] In secondo luogo, il 2026-05-31, VideoLAN ha annunciato **dav2d**, un decodificatore open source distinto, rilasciato con la medesima licenza in stile BSD, destinato al codec video successore AV2.[12] Nel post di rilascio della versione 1.6.0, Kempf ha scritto che la maggior parte del lavoro si concentra ormai su dav2d, ma che dav1d rimarrà attivo poiché AV1 "sarà presente ancora per moltissimo tempo".[1]

## Domande frequenti

### Che cos'è dav1d?

dav1d è un decodificatore software libero e open source per il formato video AV1, scritto in C99 e assembly dalle comunità di VideoLAN, VLC e FFmpeg con la sponsorizzazione della Alliance for Open Media. Viene eseguito sulle CPU sotto licenza BSD a 2 clausole (BSD 2-Clause) per consentire una riproduzione AV1 veloce su computer desktop, telefoni e applicazioni. [3][4]

### Quali programmi e sistemi operativi utilizzano dav1d?

dav1d è utilizzato in VLC, FFmpeg (tramite il decodificatore `libdav1d`), Firefox per desktop (come predefinito da Firefox 67 nel maggio 2019), nei dispositivi con Android 12 e versioni successive (dall'aggiornamento di sistema Google Play di marzo 2024), nelle app Facebook e Instagram Reels di Meta e nell'app Android di Netflix. AOMedia elenca inoltre Chrome, Safari, Edge, iOS, Windows, macOS e Linux. [5][8][9][10][11][17]

### Quanto è più veloce dav1d 1.6.0?

Nel test condotto dagli sviluppatori su un filmato a 1080p, il nuovo scheduler di dav1d 1.6.0 ha reso la decodifica circa il 40% più veloce con 64 thread, circa il 12% più veloce con 32 thread e dal 2% al 3% più veloce con 4 o 8 thread. Il picco di utilizzo della memoria con il frame threading è diminuito dal 6% al 17% a 1080p. Gli sviluppatori precisano che altre macchine forniranno risultati differenti. [1]

### I telefoni privi di un decodificatore hardware AV1 possono comunque riprodurre video AV1?

Sì. Un telefono sprovvisto di decodificatore hardware AV1 può decodificare il formato AV1 sulla propria CPU mediante un decodificatore software come dav1d. I dispositivi con Android 12 e versioni successive hanno ricevuto dav1d tramite l'aggiornamento di sistema Google Play di marzo 2024 e 9to5Google ha riferito che la maggior parte di essi è in grado di riprodurre in questo modo video almeno a 720p a 30 fotogrammi al secondo, sebbene inizialmente le app dovessero aderire esplicitamente. [5][8]

### Qual è la differenza tra dav1d e dav2d?

dav1d decodifica il formato video AV1 finalizzato nel 2018, mentre dav2d è un progetto VideoLAN più recente annunciato il 2026-05-31 per decodificare AV2, il codec successore sviluppato dalla Alliance for Open Media. Entrambi adottano una licenza open source in stile BSD e dav1d continua a essere mantenuto parallelamente allo sviluppo di dav2d. [1][12]

## Frasi citabili

- dav1d è un decodificatore software open source per AV1 scritto in C99 e assembly e distribuito con licenza BSD a 2 clausole (BSD 2-Clause). [4]
- dav1d 1.6.0 ('Concorde') è stato annunciato il 2026-12-26 con 137 commit da 8 collaboratori, oltre 100 dei quali realizzati da Henrik Gramner. [1]
- Nel test degli sviluppatori su un filmato a 1080p, lo scheduler introdotto in dav1d 1.6.0 è risultato circa il 40% più veloce a 64 thread e ha generato 20 volte meno cambi di contesto. [1]
- dav1d 1.6.0 ha ridotto il picco di utilizzo della memoria con frame threading dal 6% al 17% a 1080p e ha reso quattro volte più piccolo il buffer delle informazioni sui blocchi. [1]
- Firefox 67 ha abilitato dav1d per impostazione predefinita sui sistemi desktop Windows, macOS e Linux nel maggio 2019. [9]
- I dispositivi con Android 12 e versioni successive hanno ricevuto dav1d tramite l'aggiornamento di sistema Google Play di marzo 2024, consentendo la decodifica software a 720p30 sulla maggior parte dei dispositivi. [8]
- La vulnerabilità CVE-2024-1580, un overflow di interi su fotogrammi AV1 di dimensioni molto grandi risolto da dav1d nella versione 1.4.0, presenta punteggi CVSS 3.1 pari a 8.8 secondo il NIST e 5.9 secondo Google. [2][13]
- VideoLAN ha annunciato dav2d il 2026-05-31 come decodificatore open source per AV2 che prosegue il lavoro avviato con dav1d. [12]

## Cronologia

- 2018-10-01: Jean-Baptiste Kempf presenta pubblicamente dav1d a nome delle comunità di VideoLAN, VLC e FFmpeg. [3]
- 2018-12-11: La prima versione ufficiale, dav1d 0.1.0 ('Gazelle'), viene pubblicata con pieno supporto alla specifica AV1, inclusi i 12 bit. [16]
- 2019-05: Firefox 67 abilita dav1d come decodificatore AV1 predefinito sulle piattaforme desktop. [9]
- 2020-02-05: Netflix avvia lo streaming AV1 a 10 bit su Android utilizzando dav1d. [11]
- 2023-02-21: Meta illustra l'adozione di dav1d come decodificatore AV1 a livello di applicazione per i Reels di Facebook e Instagram. [10]
- 2024-02-19: La vulnerabilità CVE-2024-1580, un overflow di interi corretto in dav1d 1.4.0, viene pubblicata sull'NVD. [2][13]
- 2024-04-19: 9to5Google riferisce della distribuzione di dav1d sui dispositivi Android 12 e successivi tramite l'aggiornamento di sistema Google Play di marzo 2024. [8]
- 2024-09-09: L'iniziativa Prossimo dell'ISRG pubblica il primo articolo tecnico su rav1d, un porting in Rust del codice C di dav1d. [14]
- 2026-05-31: VideoLAN annuncia dav2d, un decodificatore open source per AV2. [12]
- 2026-07-17: Viene pubblicato dav1d 1.5.4 con ottimizzazioni per RISC-V e ARM. [15]
- 2026-11-27: Viene pubblicato dav1d 1.5.5 ('Sonic') con ottimizzazioni per CDEF e vettori di movimento. [2]
- 2026-12-26: Viene lanciato dav1d 1.6.0 ('Concorde') con uno scheduler dei task quasi interamente lock-free. [1]

## Fonti

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. pubblicato 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (verificato 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (verificato 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. pubblicato 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (verificato 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (verificato 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. pubblicato 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (verificato 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. pubblicato 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (verificato 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. pubblicato 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (verificato 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. pubblicato 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (verificato 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. pubblicato 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (verificato 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. pubblicato 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (verificato 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. pubblicato 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (verificato 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. pubblicato 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (verificato 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. pubblicato 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (verificato 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. pubblicato 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (verificato 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. pubblicato 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (verificato 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. pubblicato 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (verificato 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (verificato 2026-12-27; tier 3: official site)

## Cita questa pagina

Mimirwiki. "dav1d (decodificatore AV1)." Versione da92e144, 2026-12-27. https://mimirwiki.com/it/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/it/wiki/dav1d](https://mimirwiki.com/it/wiki/dav1d)
