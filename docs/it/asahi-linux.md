---
title: "Asahi Linux"
subtitle: "Linux per Mac con chip Apple M1, M2 e M3"
canonical_url: https://mimirwiki.com/it/wiki/asahi-linux
language: it
page_class: entity
revision_sha256: ba9e6a73f29e926836c958856c6bf80b8160d71478727df6b5c468aa0b9fcae5
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/it/wiki/asahi-linux.md
  txt: https://mimirwiki.com/it/wiki/asahi-linux.txt
  json: https://mimirwiki.com/it/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/it/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/it/wiki/asahi-linux](https://mimirwiki.com/it/wiki/asahi-linux)

# Asahi Linux

> Asahi Linux può essere installato sui Mac con chip M1, M2 e M3, ma non sui modelli con M4, M5 o M6. Per questi ultimi esistono altri due progetti: Gravity Linux (M4) e la beta di Aurora Silicon (da M1 a M6). La versione consigliata è Fedora Asahi Remix, basata su Fedora Linux 45. L'installazione si avvia con un singolo comando nel Terminale di macOS e lascia macOS sul Mac accanto a Linux. Apple consente l'avvio di altri sistemi operativi su questi Mac, quindi non serve alcun jailbreak. Al 28 dicembre 2026 non funzionano i monitor via USB-C, i dispositivi Thunderbolt e il Touch ID, mentre la grafica 3D sui Mac M3 non è ancora completata.

Asahi Linux è un progetto di volontariato che permette al sistema operativo Linux di funzionare sui Mac dotati di chip progettati da Apple. La sua versione pronta per l'installazione si chiama Fedora Asahi Remix ed è sviluppata insieme al Fedora Project.

**Noto anche come:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux su Apple Silicon

## Fatti chiave

- **Funziona su:** Mac con chip M1, M2 e M3 (escluso il Mac Studio con M3 Ultra) (al 2026-12-28) [5]
- **Non installabile su:** Mac con chip A18 Pro (MacBook Neo), M4, M5 e M6 (al 2026-12-28) [6]
- **Versione consigliata:** Fedora Asahi Remix, basata su Fedora Linux 45 (al 2026-12-28) [2]
- **macOS dopo l'installazione:** Rimane sul Mac; l'utente sceglie quale sistema avviare (al 2026-12-28) [16]
- **Spazio libero su disco:** Il programma di installazione lascia 38 GB liberi per gli aggiornamenti di macOS, quindi servono più di 38 GB (al 2026-12-28) [16]
- **Supporto M3:** Dal 6 settembre 2026; grafica 3D non completata (al 2026-12-28) [9]

## Dati essenziali

- **Tipo:** Progetto di volontariato; software libero e open source [1]
- **Fondatore:** Hector Martin (marcan) [1]
- **Chip supportati:** M1, M2, M3 (escluso M3 Ultra) (al 2026-12-28) [5]
- **Versione consigliata:** Fedora Asahi Remix (Fedora Linux 45) (al 2026-12-28) [2]
- **Ambienti desktop:** KDE Plasma 6.8 (predefinito), GNOME 51 (al 2026-12-28) [2]
- **Standard grafici:** OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4 (al 2026-12-28) [2]
- **Ultimo rapporto sui progressi:** 27 dicembre 2026 (Linux 7.4) [10]
- **Codice generato con IA generativa:** Non accettato [11]
- **Sito web:** https://asahilinux.org/ [1]

## Che cos'è Asahi Linux

Asahi Linux porta il sistema operativo Linux sui Mac con chip proprietari di Apple. **Hector Martin** ha fondato il progetto, i cui primi obiettivi sono stati i Mac mini, MacBook Air e MacBook Pro del 2020 con chip M1. Lo scopo è offrire un sistema Linux adatto all'uso quotidiano. In giapponese Asahi significa sole nascente ed è anche il nome giapponese della mela McIntosh, da cui deriva il nome del Mac.[1]

Apple non pubblica documentazione sul funzionamento di questi chip. Gli sviluppatori ne studiano direttamente l'hardware per comprenderne il funzionamento e scrivono poi i driver, cioè i programmi che fanno funzionare ciascun componente del computer. Inviano inoltre il proprio codice al progetto principale di Linux affinché altre distribuzioni possano utilizzarlo.[1]

Apple permette ai proprietari di avviare altri sistemi operativi su questi Mac, perciò non è necessario alcun jailbreak. Secondo il progetto, la condivisione e l'uso del suo software sono legali purché non venga ripreso alcun codice da macOS.[1] Il progetto non accetta contributi realizzati con intelligenza artificiale generativa, motivando la scelta con rischi legali e con i propri principi legati al software libero.[11]

## Quali Mac possono eseguire Asahi Linux

Al 28 dicembre 2026, Asahi Linux può essere installato sui Mac con chip M1, M2 e M3, ad eccezione del Mac Studio con chip M3 Ultra. Non può essere installato sui Mac con chip A18 Pro, M4, M5 o M6.[3][4][5][6][7][8]

| Generazione del chip | Programma di installazione | Accelerazione GPU | Sospensione | Fonte |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | Tutti i modelli supportati | Supportata | Supportata | [3] |
| M2 (M2, Pro, Max, Ultra) | Supportato tranne Mac Pro (in lavorazione) | Supportata | Supportata | [4] |
| M3 (M3, Pro, Max) | iMac, MacBook Air, MacBook Pro supportati | M3 in lavorazione; Pro e Max non ancora | Supportata | [5] |
| M3 Ultra (Mac Studio) | Non supportato | Non ancora | Supportata | [5] |
| A18 Pro (MacBook Neo) | Non supportato | Non ancora | Non ancora | [6] |
| M4 (M4, Pro, Max) | Non supportato | Non ancora | Non ancora | [6] |
| M5 (M5, Pro, Max, Ultra) | Non supportato | Non ancora | Non ancora | [7] |
| M6 | Non supportato | Non ancora | Non ancora | [8] |

Nella tabella, **Supportato** (o **Supportata**) indica che la funzione è operativa nel kernel Linux del progetto o in quello standard. Il kernel è il programma centrale di un sistema operativo.[3][4][5] Le pagine del progetto riportano indicazioni diverse per il Mac Pro con chip M2 Ultra: la pagina di Fedora Asahi Remix lo indica come supportato, mentre la tabella relativa a M2 segnala il programma di installazione come in lavorazione.[2][4]

Il programma di installazione accetta i Mac M3 dal 6 settembre 2026.[9] Il rapporto del progetto del 27 dicembre 2026 elenca queste ulteriori novità introdotte nel corso dell'anno:[10]

- I video vengono riprodotti tramite l'hardware video dedicato del chip.
- Gli schermi dei MacBook Pro funzionano a 120 Hz.
- Il sensore di luminosità funziona.
- Altoparlanti e microfoni hanno una resa audio migliore e la batteria dura più a lungo sulla maggior parte dei Mac supportati.
- Il trackpad ignora il tocco del palmo della mano.
- Le macchine virtuali, che eseguono un secondo sistema operativo all'interno di Linux, possono sfruttare l'accelerazione hardware sui Mac M3.

## Come installare Asahi Linux

Asahi Linux consiglia **Fedora Asahi Remix**, una versione di Fedora Linux 45 realizzata in collaborazione con il Fedora Project. L'ambiente desktop predefinito è KDE Plasma 6.8; sono disponibili anche GNOME 51, una versione minimale e una versione server.[2]

Per installarlo, occorre aprire l'applicazione Terminale in macOS, eseguire questo comando e rispondere alle domande mostrate sullo schermo:[2]

`curl https://alx.sh | sh`

Cosa sapere prima dell'installazione:[16]

- macOS rimane sul Mac e il proprietario sceglie quale sistema avviare. Il progetto sconsiglia di cancellare macOS.
- Il programma di installazione lascia sempre 38 GB di spazio libero su disco per gli aggiornamenti di macOS, quindi il Mac deve disporre di una quantità superiore di spazio libero.
- Questi Mac non possono avviare Linux da un'unità USB.
- Non esiste un programma di disinstallazione automatico: Linux si rimuove eliminando manualmente le relative partizioni del disco.
- Non può funzionare su iPad e iPhone.

Sui Mac supportati funzionano schermo, tastiera, trackpad, altoparlanti, microfono, fotocamera, Wi-Fi, Bluetooth e USB 3.0 su porta USB-C. I driver grafici hanno superato i test ufficiali di conformità per OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0 e Vulkan 1.4, gli standard impiegati da videogiochi e programmi 3D.[2]

## Cosa non funziona ancora su Asahi Linux

Al 28 dicembre 2026 alcuni componenti dei Mac supportati non funzionano ancora con Asahi Linux.

- **Monitor tramite USB-C**: non supportati. Sui Mac dotati di porta HDMI è possibile collegare un monitor tramite quest'ultima.[2]
- **Dispositivi Thunderbolt e USB4**: non supportati nella versione rilasciata. Gli sviluppatori dispongono di codice sperimentale.[2][10]
- **Touch ID**: il sensore di impronte digitali non funziona.[2]
- **ProMotion e HDR**: lo schermo non può variare autonomamente la propria frequenza di aggiornamento e l'alta gamma dinamica (high dynamic range) non è disponibile.[2]
- **Schede grafiche nel Mac Pro**: non supportate.[2]
- **Grafica 3D sui Mac M3**: il driver grafico non è ancora completato, pertanto i programmi 3D e i videogiochi funzionano lentamente.[5][9]

## Linux sui Mac M4, M5 e M6

Asahi Linux non può essere installato sui Mac con chip M4, M5 o M6.[6][7][8] Nel dicembre 2026 i suoi sviluppatori hanno inviato il primo codice per i Mac M5, che arriva però soltanto alla schermata di avvio.[10][12]

Altri due progetti hanno pubblicato versioni di Linux per i Mac più recenti. Il sito di notizie su Linux Phoronix ha riferito di entrambi nel dicembre 2026.[13][14]

| Progetto | Chip dichiarati come supportati | Ultime notizie | Fonte |
| --- | --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Rapporto sui progressi del 27 dicembre 2026 | [5][10] |
| Gravity Linux | M4, MacBook Neo (A18 Pro) | 13 dicembre 2026 | [13] |
| Aurora Silicon (beta) | Da M1 a M6, MacBook Neo | 22 dicembre 2026 | [14][15] |

Gravity Linux dichiara che tutti i Mac M4 e il MacBook Neo dovrebbero funzionare bene; tra i problemi noti figurano il sensore di impronte digitali, alcuni dispositivi USB e l'HDR.[13] Aurora Silicon definisce la propria distribuzione una beta, ossia una versione di prova, con un livello di supporto variabile da un chip all'altro. È distribuita in versioni basate su Fedora, Ubuntu, Debian, Arch Linux, NixOS e Omarchy.[14]

Phoronix riferisce che entrambi i progetti fanno ampio uso dell'IA per velocizzare lo sviluppo. Asahi Linux invece non accetta contributi realizzati con intelligenza artificiale generativa.[11][15]

## Domande frequenti

### Che cos'è Asahi Linux?

Asahi Linux è un progetto di volontariato che fa funzionare Linux sui Mac con chip proprietari di Apple. È stato fondato da Hector Martin, a partire dai Mac con chip M1 del 2020. La sua versione pronta per l'installazione è Fedora Asahi Remix, realizzata insieme al Fedora Project. [1][2]

### Quali Mac possono eseguire Asahi Linux?

Asahi Linux può essere installato sui Mac con chip M1, M2 e M3: MacBook Air, MacBook Pro, iMac, Mac mini e Mac Studio con chip M1 o M2. Il Mac Studio con chip M3 Ultra non è supportato. Per il Mac Pro con M2 le pagine stesse del progetto discordano: una lo indica come supportato, mentre un'altra segnala che il programma di installazione è ancora in lavorazione. Questa è la situazione al 28 dicembre 2026. [2][3][4][5]

### Posso eseguire Linux su un Mac M4, M5 o M6?

Non con Asahi Linux, che al 28 dicembre 2026 non si installa sui Mac M4, M5 o M6. Se ne occupano altri due progetti: Gravity Linux supporta i Mac M4 e il MacBook Neo, mentre la beta di Aurora Silicon copre i chip da M1 a M6. Phoronix ha dato notizia di entrambi nel dicembre 2026. [6][7][8][13][14][15]

### Come si installa Asahi Linux?

Su un Mac con chip M1, M2 o M3, apri l'applicazione Terminale in macOS, esegui curl https://alx.sh | sh e segui le domande mostrate sullo schermo. macOS rimane sul Mac e puoi scegliere quale sistema avviare. Il programma di installazione lascia 38 GB liberi per gli aggiornamenti di macOS, quindi il Mac deve avere più spazio libero di tale soglia. [2][16]

### Apple consente Linux sui Mac, e Asahi Linux è legale?

Sì. Apple ha integrato in questi Mac una funzione che permette ai proprietari di avviare altri sistemi operativi senza ricorrere a un jailbreak. Secondo il progetto Asahi Linux, il suo software può essere condiviso e utilizzato legalmente purché non riprenda alcun codice da macOS. [1]

### Cosa non funziona ancora su Asahi Linux?

Al 28 dicembre 2026 Asahi Linux non supporta i monitor tramite USB-C, i dispositivi Thunderbolt e USB4, il Touch ID, il ProMotion, l'HDR né le schede grafiche nel Mac Pro. Sui Mac M3 la grafica 3D è lenta perché il driver grafico non è ancora completato. [2][5][9]

## Frasi citabili

- Asahi Linux è un progetto di volontariato, fondato da Hector Martin, che permette di eseguire Linux sui Mac con chip proprietari di Apple. [1]
- Al 28 dicembre 2026, Asahi Linux può essere installato sui Mac con chip M1, M2 e M3, ad eccezione del Mac Studio con M3 Ultra, e non può essere installato sui Mac con chip A18 Pro, M4, M5 o M6. [3][4][5][6][7][8]
- Asahi Linux supporta ufficialmente i Mac M3 dal 6 settembre 2026, ma su di essi la grafica 3D non è ancora completata. [5][9]
- Fedora Asahi Remix, la versione di Linux consigliata dal progetto, è basata su Fedora Linux 45. [2]
- Il programma di installazione di Asahi Linux mantiene macOS sul Mac e lascia sempre 38 GB di spazio libero su disco per gli aggiornamenti di macOS. [16]
- Asahi Linux non accetta contributi realizzati con intelligenza artificiale generativa. [11]
- Nel dicembre 2026 Phoronix ha riferito che Gravity Linux supporta i Mac M4 e che la beta di Aurora Silicon copre i Mac da M1 a M6. [13][14]

## Cronologia

- 2020: Apple mette in vendita i primi Mac con il proprio chip M1, i primi modelli a cui punta Asahi Linux. [1]
- 2026-09-06: Il programma di installazione di Asahi Linux supporta ufficialmente i Mac M3. [9]
- 2026-12-13: Gravity Linux annuncia il supporto per i Mac M4 e il MacBook Neo. [13]
- 2026-12-22: Aurora Silicon pubblica una versione beta per i Mac da M1 a M6. [14][15]
- 2026-12-27: Asahi Linux pubblica il suo rapporto sui progressi per Linux 7.4, con il primo codice per i Mac M5. [10][12]

## Fonti

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (verificato 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (verificato 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (verificato 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (verificato 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (verificato 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (verificato 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (verificato 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (verificato 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. pubblicato 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (verificato 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. pubblicato 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (verificato 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (verificato 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. pubblicato 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (verificato 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. pubblicato 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (verificato 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. pubblicato 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (verificato 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. pubblicato 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (verificato 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (verificato 2026-12-28; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Asahi Linux." Versione ba9e6a73, 2026-12-28. https://mimirwiki.com/it/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/it/wiki/asahi-linux](https://mimirwiki.com/it/wiki/asahi-linux)
