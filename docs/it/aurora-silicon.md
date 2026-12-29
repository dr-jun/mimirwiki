---
title: "Aurora Silicon"
subtitle: "Beta di Linux per Mac da M1 a M6 e MacBook Neo"
canonical_url: https://mimirwiki.com/it/wiki/aurora-silicon
language: it
page_class: entity
revision_sha256: 478d77eb8931b9a2de751b74a8247e7be840964571178c7587fe28a874d80799
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/it/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/it/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/it/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/it/wiki/aurora-silicon](https://mimirwiki.com/it/wiki/aurora-silicon)

# Aurora Silicon

> Aurora Silicon è una beta open source distribuita il 22 dicembre 2026 che installa Linux insieme a macOS sulla maggior parte dei Mac da M1 a M6 e sul MacBook Neo. Richiede macOS 27.2 o versioni successive, mantiene intatto macOS e consente agli utenti di selezionare il sistema all'avvio. Le funzionalità supportate variano in base al modello di Mac, pertanto gli utenti devono consultare prima la bacheca di convalida hardware del progetto.

Aurora Silicon è un programma open source che installa Linux affiancandolo a macOS sui Mac dotati di chip Apple da M1 a M6 e sul MacBook Neo. Linux è un sistema operativo che gestisce il funzionamento di un computer, analogamente a Windows o macOS. Distribuito in beta pubblica il 22 dicembre 2026, mantiene intatto macOS permettendo agli utenti di scegliere quale sistema avviare.

**Noto anche come:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## Fatti chiave

- **Stato di rilascio:** Beta pubblica distribuita il 22 dicembre 2026 (al 2026-12-29) [1]
- **Hardware di riferimento:** La maggior parte dei Mac da M1 a M6 e il MacBook Neo (varia per modello) (al 2026-12-29) [1]
- **Versione minima di macOS:** macOS 27.2 o successivo (al 2026-12-29) [1]
- **Funzionamento in dual-boot:** Mantiene intatto macOS; scelta del sistema tenendo premuto il tasto di accensione (al 2026-12-29) [9]
- **Opzioni Linux:** 6 distribuzioni: Omarchy (principale), Fedora, Arch ARM, Debian, NixOS, basata su Ubuntu (al 2026-12-29) [9]
- **Test indipendente:** Phoronix (28 dic 2026) ha rilevato velocità di Linux su Mac mini M6 competitive con macOS 27.3.1 (al 2026-12-29) [8]

## Dati essenziali

- **Nome:** Aurora Silicon [1]
- **Tipo:** Programma di installazione e piattaforma Linux open source per Mac con Apple Silicon [1]
- **Data di rilascio della beta:** 22 dicembre 2026 [1]
- **Chip supportati:** Mac con Apple da M1 a M6 e MacBook Neo [1]
- **macOS richiesto:** macOS 27.2 o successivo [1]
- **Distribuzione principale:** Omarchy (oltre a Fedora, Arch Linux ARM, Debian, NixOS, basata su Ubuntu) [9]
- **Dual boot:** Sì (macOS non viene eliminato) [9]
- **Progetto driver per Windows:** Glass (in fase di sviluppo, non ancora distribuito) [5]
- **Bacheca di convalida hardware:** github.com/aurora-silicon/hardware-validation [3]
- **Sito web ufficiale:** aurorasilicon.org [1]

## Che cos'è Aurora Silicon

Aurora Silicon è un progetto open source che porta Linux sui Mac con Apple Silicon affiancandolo a macOS.[1][2] Linux è un sistema operativo per computer come Windows o macOS.[1] Distribuito in versione beta il 22 dicembre 2026, Aurora Silicon si affianca ad altri due progetti che offrono Linux sui Mac con chip Apple.[7][9][11]

| Progetto | Chip indicati come supportati | Stato (dicembre 2026) |
| --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Programma di installazione ufficiale disponibile |
| Gravity Linux | M4, MacBook Neo | Supporto M4 annunciato il 13 dicembre 2026 |
| Aurora Silicon | Da M1 a M6, MacBook Neo | Beta distribuita il 22 dicembre 2026 |

Ciascun progetto copre una diversa gamma di hardware Apple e segue un proprio approccio di sviluppo.[7][9][11]

## Quali Mac sono testati

Aurora Silicon si rivolge alla maggior parte dei Mac da M1 a M6 e al MacBook Neo, richiedendo macOS 27.2 o versioni successive.[1][2] Poiché il supporto hardware varia notevolmente tra i diversi modelli, il progetto pubblica una bacheca di convalida aggiornata in tempo reale che le testate tecnologiche hanno sintetizzato a fine dicembre 2026.[3][9][10]

| Modello di Mac | Stato di convalida |
| --- | --- |
| MacBook Neo | 31 funzionalità operative, 3 parziali |
| Mac mini M6 | Programma di installazione testato |
| MacBook Air M5 da 13 pollici | Programma di installazione testato |
| MacBook Pro M6 da 14 pollici | Non ancora testato |
| iMac M6 | Non testato (sperimentale) |

Si consiglia agli utenti di verificare il proprio modello esatto sulla bacheca di convalida hardware prima di procedere all'installazione.[3][10]

## Come funziona l'installazione

Per installare Aurora Silicon, gli utenti aggiornano il sistema a macOS 27.2 o successivo, effettuano un backup del proprio Mac e aprono il programma di installazione scaricato da `aurorasilicon.org`.[1][4][9][10] macOS rimane installato e gli utenti scelgono tra macOS e Linux tenendo premuto il tasto di accensione all'avvio del computer.[9] Gli attuali utenti di Asahi Linux possono passare ad Aurora Silicon con un singolo comando senza dover reinstallare.[1][10]

Il programma di installazione offre sei distribuzioni Linux che condividono lo stesso kernel.[1][9]

- Omarchy (opzione principale)
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Edizione basata su Ubuntu

## Funzionalità annunciate e test indipendenti

Nell'annuncio della beta, il progetto ha elencato diverse funzionalità supportate che variano a seconda del modello di Mac.[1][9][10]

- Driver grafici personalizzati Vulkan 1.4 e OpenGL 4.6
- Supporto per Steam e giochi per Windows
- Schermi a 120Hz e HDR
- Touch ID, Thunderbolt e decodifica video hardware

Tutte le funzionalità elencate provengono dall'annuncio ufficiale della beta del progetto e dipendono dal modello di Mac.[1][10] Un progetto separato di driver di Aurora Silicon denominato `Glass` mira ad avviare Windows direttamente sui Mac con Apple Silicon, ma non è ancora stato distribuito.[5][9]

I test dei media indipendenti sono iniziati poco dopo il lancio.[8] Il 28 dicembre 2026, Phoronix ha confrontato Aurora Silicon con macOS 27.3.1 su un Mac mini M6 a 12 core con 16GB di memoria.[8] Ha definito le prestazioni di Linux molto competitive.[8] Separatamente, uno sviluppatore del progetto ha segnalato un'autonomia della batteria in inattività fino a 2,8 volte superiore in un test su singolo dispositivo effettuato su un MacBook Pro M4 Max da 16 pollici con luminosità ridotta.[6]

## Limiti della beta e politica di sviluppo con IA

Poiché Aurora Silicon è una versione beta, gli sviluppatori avvertono della presenza di bug e della possibilità che un numero ristretto di Mac non riesca ad avviare Linux.[1] Anche gHacks ha riportato il consiglio di salvare i file aperti prima di chiudere lo schermo di un portatile.[10]

Gli sviluppatori di Aurora Silicon dichiarano di fare ampio uso di strumenti di programmazione basati sull'IA, mentre gli esseri umani guidano, revisionano e testano i risultati.[10] Le regole del progetto vietano l'invio di segnalazioni di bug o contributi di codice ad Asahi Linux poiché i due progetti adottano politiche differenti sul codice assistito dall'IA.[10]

## Domande frequenti

### Quali Mac possono eseguire Aurora Silicon?

Aurora Silicon si rivolge alla maggior parte dei Mac con chip Apple da M1 a M6 e al MacBook Neo con macOS 27.2 o successivo. Il supporto delle funzionalità varia in base alla macchina, pertanto gli utenti dovrebbero consultare la bacheca di convalida hardware del progetto per il proprio modello. [1][2][3]

### In che modo Aurora Silicon si differenzia da Asahi Linux?

Asahi Linux fornisce un programma di installazione ufficiale per i Mac M1, M2 e M3, mentre Aurora Silicon offre una versione beta destinata ai Mac da M1 a M6 e al MacBook Neo. I due progetti adottano inoltre politiche diverse riguardo al codice assistito dall'IA. [7][9][10]

### Come si installa Aurora Silicon?

Occorre aggiornare macOS alla versione 27.2 o successiva, eseguire il backup dei propri file e avviare il programma di installazione da aurorasilicon.org. Gli attuali utenti di Asahi Linux possono effettuare il passaggio con un singolo comando senza reinstallare. [1][4][9][10]

### Aurora Silicon elimina macOS?

No. Aurora Silicon installa Linux affiancandolo a macOS in una configurazione dual-boot; tenendo premuto il tasto di accensione all'avvio è possibile scegliere quale sistema operativo caricare. [1][9]

### Aurora Silicon può eseguire giochi per Windows o Windows stesso?

Il progetto afferma che Steam e i giochi per Windows possono funzionare su Linux sfruttando funzionalità della CPU progettate per Rosetta, a seconda del modello di Mac. L'avvio diretto di Windows tramite il driver Glass del progetto è invece ancora in fase di sviluppo e non è stato ancora distribuito. [1][5][9]

### È sicuro usare Aurora Silicon come sistema principale?

Aurora Silicon è una versione beta con rischi noti, inclusi bug e rari casi in cui Linux non si avvia su un Mac. Il progetto raccomanda di effettuare prima un backup e gHacks consiglia di salvare il lavoro prima di chiudere lo schermo del portatile. [1][10]

## Frasi citabili

- Aurora Silicon è stato lanciato in beta pubblica il 22 dicembre 2026, rivolgendosi alla maggior parte dei Mac con Apple da M1 a M6 e al MacBook Neo con macOS 27.2 o successivo. [1][2]
- Aurora Silicon installa Linux insieme a macOS senza eliminare quest'ultimo, e gli utenti tengono premuto il tasto di accensione all'avvio per scegliere il sistema operativo. [1][9]
- Il programma di installazione offre sei distribuzioni: Omarchy, Fedora, Arch Linux ARM, Debian, NixOS e un'edizione basata su Ubuntu, e consente agli utenti di Asahi Linux di passare al sistema con un solo comando. [1][9][10]
- Secondo la bacheca di convalida del progetto sintetizzata dai resoconti giornalistici, il MacBook Neo conta 31 funzionalità operative e 3 parziali, mentre il MacBook Pro M6 da 14 pollici e l'iMac M6 rimangono non testati. [3][9][10]
- Il 28 dicembre 2026, Phoronix ha testato Aurora Silicon su un Mac mini M6 a 12 core con 16GB di RAM confrontandolo con macOS 27.3.1 e ha definito molto competitive le sue prestazioni su Linux. [8]
- Uno sviluppatore del progetto ha misurato un'autonomia della batteria in inattività fino a 2,8 volte superiore su un singolo MacBook Pro M4 Max da 16 pollici con luminosità ridotta. [6]
- Il driver Glass di Aurora Silicon per l'avvio diretto di Windows sui Mac con Apple Silicon è ancora in fase di sviluppo e le regole del progetto vietano di inviare bug o codice ad Asahi Linux a causa delle diverse politiche sull'IA. [5][9][10]

## Cronologia

- 2026-12-13: Il progetto separato Gravity Linux annuncia il supporto per i Mac M4 e il MacBook Neo. [11]
- 2026-12-22: Aurora Silicon distribuisce la sua beta pubblica per i Mac da M1 a M6 e il MacBook Neo. [1][2][7]
- 2026-12-28: Phoronix pubblica una recensione indipendente su Mac mini M6 confrontando Aurora Silicon con macOS 27.3.1. [8]

## Fonti

1. The Aurora Beta is here. Aurora Silicon. pubblicato 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (verificato 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. pubblicato 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (verificato 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (verificato 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (verificato 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (verificato 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). pubblicato 2026-12. https://axxzywastaken.github.io/aurora-feed/ (verificato 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. pubblicato 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (verificato 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. pubblicato 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (verificato 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. pubblicato 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (verificato 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. pubblicato 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (verificato 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. pubblicato 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (verificato 2026-12-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Aurora Silicon." Versione 478d77eb, 2026-12-29. https://mimirwiki.com/it/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/it/wiki/aurora-silicon](https://mimirwiki.com/it/wiki/aurora-silicon)
