---
title: "Widget della schermata Home di Claude (Claude Home Screen Widgets)"
subtitle: "Funzione beta nelle app mobili Claude di Anthropic per generare widget personalizzati iOS, iPadOS e Android dalla chat"
canonical_url: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
language: it
page_class: entity
revision_sha256: 80c5002a3cfe1ca9d74866b01c065c2e5fd4f3171e6b1204a96d1bca61f91343
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/it/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/it/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/it/wiki/claude-home-screen-widgets.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-home-screen-widgets
  ko: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
  ja: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
  zh: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
  es: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  fr: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
  pt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
  ru: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/it/wiki/claude-home-screen-widgets](https://mimirwiki.com/it/wiki/claude-home-screen-widgets)

# Widget della schermata Home di Claude (Claude Home Screen Widgets)

> Annunciata il 14 dicembre 2026, la funzione Claude Home Screen Widgets è disponibile in beta per gli abbonati individuali ai piani Pro, Max e Ultra su iOS 26.4 o successivo, iPadOS 26.4 o successivo e Android 12 o successivo (con Android System WebView 140 o successivo). I widget generati vengono salvati in Artifacts, possono collegarsi a un'app autorizzata o a siti web approvati con permesso esplicito e si aggiornano automaticamente in background (in genere ogni 15-60 minuti).

Claude Home Screen Widgets è una funzione beta nelle app mobili Claude di Anthropic che consente agli utenti di descrivere in linguaggio naturale nella chat un pannello informativo personalizzato e posizionarlo sulla schermata Home del proprio iPhone, iPad o dispositivo Android. È distinta dal widget standard di collegamento rapido di Claude che apre una nuova chat.

**Noto anche come:** Widget Claude, Claude Phone Widgets, Claude Home Screen Widgets

## Fatti chiave

- **Sviluppatore:** Anthropic (app mobili Claude) [1]
- **Annuncio della beta:** 14 dicembre 2026 (al 2026-12-16) [1]
- **Piani idonei:** Piani individuali Pro, Max e Ultra (beta) (al 2026-12-16) [2]
- **Requisiti Apple:** iOS 26.4+ o iPadOS 26.4+ (formato extra large: iOS 27) (al 2026-12-16) [3]
- **Requisiti Android:** Android 12+ e Android System WebView 140+ (al 2026-12-16) [4]

## Dati essenziali

- **Nome della funzione:** Claude Home Screen Widgets [2]
- **Sviluppatore:** Anthropic [1]
- **Prodotto principale:** Claude (app iOS, iPadOS, Android) [2]
- **Fase di rilascio:** Beta (annunciata il 14 dicembre 2026) [1]
- **Idoneità dell'account:** Piani individuali Pro, Max e Ultra [2]
- **Archiviazione e modifica:** Salvati in Artifacts; modificati tramite chat [3]
- **Aggiornamento in background:** In genere ogni 15-60 minuti (sospeso dopo 7 giorni di inattività) [1]

## Creazione dei Claude Home Screen Widgets e flusso in Artifacts

Presentata da Anthropic il 14 dicembre 2026, la funzione Claude Home Screen Widgets consente agli utenti mobili di generare mini-pannelli personali descrivendo in una chat di Claude ciò che desiderano visualizzare e l'aspetto voluto, oppure partendo da modelli in Settings > Widgets.[1][2][3][4] Anthropic precisa che non è possibile creare widget nelle chat in incognito e che i modelli Opus o Sonnet più recenti offrono i risultati migliori.[3][4]

Una volta generati, i widget vengono archiviati in Artifacts affinché gli utenti possano riaprirli, modificarli o risolvere problemi via chat (inclusa un'opzione 'Fix with Claude' se un widget non si carica) senza distribuire software tramite un app store.[3][5] Sui dispositivi Apple, i widget piccoli possono comparire anche in StandBy, CarPlay e nella schermata di blocco di iPad, mentre iOS nasconde i widget se sull'app Claude è attivato il blocco tramite Face ID o Touch ID.[3][6]

## Requisiti di piattaforma, autorizzazioni e comportamento di aggiornamento

Il Centro assistenza di Anthropic specifica prerequisiti di sistema distinti per i dispositivi Apple e Android, oltre ai controlli di accesso per singolo widget.[1][3][4]

| Piattaforma | OS minimo / Runtime | Note principali | Fonte |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 o iPadOS 26.4 o successivo | La dimensione extra large richiede iPhone con iOS 27; i widget piccoli funzionano in StandBy e CarPlay | [3][6] |
| Android | Android 12 o successivo, Android System WebView 140+ | Distinto dal widget predefinito di Claude per avviare una nuova chat | [4] |

Ogni widget può collegarsi a una singola app associata a Claude o a siti web approvati dall'utente, e Claude richiede l'autorizzazione prima di concedere l'accesso.[1][3][4] I widget continuano ad aggiornarsi quando l'app Claude è chiusa, in genere ogni 15-60 minuti, ma gli aggiornamenti in background si sospendono se l'utente non apre l'app Claude per sette giorni.[1] Anthropic segnala inoltre che i widget che richiedono a Claude di eseguire attività possono consumare i limiti di utilizzo del piano dell'utente.[1][3]

## Casi d'uso pubblicati e copertura indipendente

Anthropic ha evidenziato esempi di prompt tra cui pannelli di preparazione alle riunioni con pulsanti per partecipare, liste di controllo e conti alla rovescia per lanci, visualizzatori di ordini per negozi su Android collegati a fogli di calcolo e tabelloni segnapunti.[1][6] Articoli indipendenti di TechCrunch e MacRumors hanno descritto la funzione come mini-app sul dispositivo generate dal linguaggio naturale, osservando che permette di collocare viste dinamiche basate su Claude direttamente accanto alle app mobili standard.[5][6]

## Ambito ed elementi non verificati di Claude Home Screen Widgets

Questo articolo si basa sull'annuncio della funzione di Anthropic del 14 dicembre 2026, sul changelog ufficiale, sulla documentazione del Centro assistenza iOS e Android e sulla copertura indipendente di TechCrunch e MacRumors.[1][2][3][4][5][6]

Al 16 dicembre 2026, restano non confermati una data di disponibilità generale successiva alla beta, lo stato di attivazione per singolo account e gli intervalli reali di aggiornamento tra specifiche app di terze parti collegate.[1][3][4]

## Domande frequenti

### Chi può utilizzare Claude Home Screen Widgets?

Dal 14 dicembre 2026, la funzione è disponibile in beta per gli abbonati individuali ai piani Claude Pro, Max e Ultra che utilizzano l'app mobile aggiornata di Claude su dispositivi iOS, iPadOS e Android supportati. [1][2][3][4]

### Quali versioni del sistema operativo sono richieste?

I dispositivi Apple richiedono iOS 26.4 o iPadOS 26.4 o successivo (con iOS 27 richiesto per il formato extra large su iPhone), mentre i dispositivi Android richiedono Android 12 o successivo oltre ad Android System WebView 140 o successivo. [3][4]

### Come accedono ai dati e si aggiornano i widget di Claude?

Ogni widget può utilizzare un'app collegata o siti web approvati con il consenso dell'utente, si aggiorna in genere ogni 15-60 minuti quando l'app Claude è chiusa e sospende gli aggiornamenti se l'app non viene aperta per sette giorni. [1][3]

### I Claude Home Screen Widgets incidono sui limiti di utilizzo?

Anthropic dichiara che i widget possono invocare Claude per riassumere o elaborare informazioni e che le attività delegate a Claude possono essere conteggiate nei limiti di utilizzo dell'abbonato. [1][3]

## Frasi citabili

- Il 14 dicembre 2026, Anthropic ha lanciato Claude Home Screen Widgets in beta per i piani individuali Pro, Max e Ultra su iOS, iPadOS e Android. [1][2]
- La documentazione ufficiale del Centro assistenza di Claude specifica requisiti minimi di iOS 26.4 o iPadOS 26.4 sui dispositivi Apple (iOS 27 per i widget extra large su iPhone) e Android 12 con Android System WebView 140 o successivo su Android. [3][4]
- I widget personalizzati vengono creati tramite la chat di Claude o i modelli in Settings > Widgets, archiviati in Artifacts e non possono essere creati nelle chat in incognito. [3][4]
- Ogni widget può collegarsi a un'app associata dall'utente o a siti web approvati con autorizzazione esplicita e si aggiorna in genere ogni 15-60 minuti, sospendendosi se l'app Claude non viene aperta per sette giorni. [1][3]
- La copertura indipendente di TechCrunch e MacRumors ha descritto Claude Home Screen Widgets come mini-app in linguaggio naturale posizionate direttamente sulle schermate Home mobili senza pubblicazione su app store. [5][6]

## Cronologia

- 2026-12-14: Anthropic annuncia Claude Home Screen Widgets in beta per gli abbonati Pro, Max e Ultra e pubblica le guide del Centro assistenza per iOS e Android. [1][2][3][4][6]
- 2026-12-15: TechCrunch pubblica un articolo sul lancio dei widget personalizzati di Claude da parte di Anthropic su iOS e Android. [5]

## Fonti

1. Make your own phone widgets with Claude. Anthropic (Claude). pubblicato 2026-12-14. https://claude.com/resources/articles/make-widgets (verificato 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). pubblicato 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (verificato 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. pubblicato 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (verificato 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. pubblicato 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (verificato 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. pubblicato 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (verificato 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. pubblicato 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (verificato 2026-12-16; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Widget della schermata Home di Claude (Claude Home Screen Widgets)." Versione 80c5002a, 2026-12-16. https://mimirwiki.com/it/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/it/wiki/claude-home-screen-widgets](https://mimirwiki.com/it/wiki/claude-home-screen-widgets)
