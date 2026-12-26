---
title: "Ladybird (browser web)"
subtitle: "Browser web open source indipendente sviluppato da zero dall'organizzazione non-profit Ladybird Browser Initiative, in versione alpha pubblica dal 23 novembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/ladybird-browser
language: it
page_class: entity
revision_sha256: 6cd98075ed125a1dd7a92a6e7aebc7f4cbd64da3e193e360969839c0b375c49d
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/ladybird-browser.md
  txt: https://mimirwiki.com/it/wiki/ladybird-browser.txt
  json: https://mimirwiki.com/it/wiki/ladybird-browser.json
  jsonld: https://mimirwiki.com/it/wiki/ladybird-browser.jsonld
translations:
  en: https://mimirwiki.com/wiki/ladybird-browser
  ko: https://mimirwiki.com/ko/wiki/ladybird-browser
  ja: https://mimirwiki.com/ja/wiki/ladybird-browser
  zh: https://mimirwiki.com/zh/wiki/ladybird-browser
  es: https://mimirwiki.com/es/wiki/ladybird-browser
  de: https://mimirwiki.com/de/wiki/ladybird-browser
  fr: https://mimirwiki.com/fr/wiki/ladybird-browser
  pt: https://mimirwiki.com/pt/wiki/ladybird-browser
  ru: https://mimirwiki.com/ru/wiki/ladybird-browser
  hi: https://mimirwiki.com/hi/wiki/ladybird-browser
  ar: https://mimirwiki.com/ar/wiki/ladybird-browser
---

> Canonical page: [https://mimirwiki.com/it/wiki/ladybird-browser](https://mimirwiki.com/it/wiki/ladybird-browser)

# Ladybird (browser web)

> Avviato originariamente all'interno di SerenityOS e divenuto progetto indipendente nel 2024, Ladybird ha rilasciato la sua prima alpha pubblica a rilascio continuo per macOS e Linux il 23 novembre 2026 con licenza BSD-2-Clause. Finanziato da donazioni e sponsorizzazioni senza accordi sul motore di ricerca predefinito né criptovalute, ha raggiunto circa 10.000 utenti giornalieri e 3.762 segnalazioni nei primi otto giorni. La versione 2026.52.0 (22 dicembre 2026) ha introdotto barre laterali ridimensionabili per le estensioni, messaggistica nativa, elenchi di compilazione automatica per Bitwarden, finestre di autenticazione HTTP, supporto alle chiamate Microsoft Teams e garbage collection JavaScript in inattività, aumentando il punteggio Speedometer 3 di circa il 3%.

Ladybird è un browser web libero e open source basato su un motore indipendente scritto da zero anziché derivato da un fork di Chromium, Gecko o WebKit, sostenuto dall'organizzazione non-profit statunitense 501(c)(3) Ladybird Browser Initiative.

**Noto anche come:** Ladybird, Ladybird Browser, Ladybird Browser Initiative

## Fatti chiave

- **Sviluppatore e governance:** Ladybird Browser Initiative (non-profit statunitense 501(c)(3)) [1]
- **Licenza:** BSD-2-Clause [4]
- **Lancio dell'alpha pubblica:** 23 novembre 2026 (macOS e Linux) [6]
- **Ultima versione alpha:** 2026.52.0 (22 dicembre 2026) (al 2026-12-26) [3]
- **Popolarità su GitHub:** 72.822 stelle, 3.515 fork (al 26 dicembre 2026) (al 2026-12-26) [4]
- **Modello di finanziamento:** Solo donazioni e sponsorizzazioni; nessun accordo sui motori di ricerca né token crypto [5]

## Dati essenziali

- **Categoria:** Browser e motore web indipendente [5]
- **Origine:** Separato da SerenityOS nel 2024 [1]
- **Organizzazione:** Ladybird Browser Initiative (non-profit 501(c)(3)) [5]
- **Licenza:** BSD-2-Clause [4]
- **Piattaforme:** macOS e Linux (nessuna build per Windows o dispositivi mobili al momento) [1]
- **Versione attuale:** 2026.52.0 (alpha), 22 dicembre 2026 [3]
- **Utilizzo iniziale dell'alpha:** ~10.000 utenti giornalieri (controlli di aggiornamento automatico, 30 nov 2026) [7]
- **Repository:** github.com/LadybirdBrowser/ladybird [4]

## Motore indipendente, origini e governance non-profit

Ladybird è un browser web multipiattaforma scritto da zero senza effettuare fork di Chromium, Gecko o WebKit.[5] Ha avuto origine come visualizzatore web all'interno del sistema operativo amatoriale SerenityOS prima di separarsi come progetto indipendente nel 2024.[1][5] In seguito a tale scissione, Ladybird ha iniziato a utilizzare librerie di terze parti per attività standard come la decodifica di immagini e audio, invece di scrivere internamente ogni dipendenza.[5]

Il progetto è sostenuto dalla **Ladybird Browser Initiative**, un'organizzazione non-profit statunitense 501(c)(3) finanziata interamente tramite donazioni e sponsorizzazioni aziendali.[1][5] Il sito ufficiale dichiara di non accettare accordi per motori di ricerca predefiniti, token crittografici o altre forme di monetizzazione degli utenti.[5] Nella newsletter di novembre 2026, l'iniziativa ha accolto Lovable come sponsor Gold e Polar come sponsor Silver.[7] Al 26 dicembre 2026, il suo repository GitHub con licenza `BSD-2-Clause` contava **72.822 stelle** e **3.515 fork**.[4]

## Alpha pubblica del 23 novembre 2026 e telemetria della prima settimana

Il 23 novembre 2026, Andreas Kling ha annunciato le prime build alpha pubbliche scaricabili di Ladybird per **macOS e Linux** su un canale di aggiornamento automatico continuo (rolling), eliminando la precedente necessità di compilare dal codice sorgente.[1][6] Kling ha precisato chiaramente che le build alpha presenteranno malfunzionamenti su alcuni siti e si bloccheranno occasionalmente, avvertendo inoltre che "non facciamo alcuna promessa sulla sicurezza oggi" ("we make no promises about security today") e invitando i ricercatori a segnalare direttamente le vulnerabilità.[6] I resoconti di arresto anomalo (crash report) vengono visualizzati localmente affinché gli utenti possano ispezionarli prima di scegliere se inviarli, e il browser supporta WebDriver e il protocollo Firefox DevTools per gli sviluppatori.[6][7]

Nella newsletter del progetto del 30 novembre 2026, Ladybird ha registrato circa **10.000 utenti giornalieri** sulla base dei controlli di aggiornamento automatico.[7] Durante i primi otto giorni, gli utenti hanno inviato **3.762 segnalazioni di feedback**, composte da **2.315 segnalazioni di siti non funzionanti** (su quasi 1.200 siti distinti, guidati da YouTube, Google, Twitch, GitHub e X) e **1.447 segnalazioni di crash** (circa 420 firme distinte), di cui circa un quarto già risolto.[7] Due terzi di tali segnalazioni provenivano da Linux, coprendo **33 distribuzioni**, **14 ambienti desktop**, **69 versioni del kernel**, **92 build di driver grafici** e **186 modelli di GPU**.[7]

## Principali novità della versione 2026.52.0 (22 dicembre 2026)

Rilasciata il 22 dicembre 2026, la versione `2026.52.0 (alpha)` ha ampliato le API per le estensioni, i controlli dell'interfaccia utente desktop e la compatibilità web su macOS e Linux.[2][3]

| Area | PR verificate | Sintesi della modifica |
| --- | --- | --- |
| Estensioni | `#18670`, `#18949` | Barra laterale delle estensioni ridimensionabile e persistente al cambio di scheda; attivazione opzionale delle estensioni nelle finestre private (disattivata per impostazione predefinita) [3] |
| Estensioni | `#19127`, `#19060`, `#18952`, `#18843`, `#19062` | Messaggistica nativa con applicazioni locali, scorciatoie da tastiera, sostituzione della pagina nuova scheda, accesso ad account online e installazione di vecchie estensioni non firmate da `addons.mozilla.org` [3] |
| Compilazione automatica gestori password | `#19053` | I suggerimenti di compilazione automatica di Bitwarden appaiono in un elenco sotto i campi di accesso [3] |
| Interfaccia utente | `#18036`, `#18112`, `#19486` | Finestre di richiesta nome utente/password per l'autenticazione HTTP, suggerimenti nei moduli tramite `<datalist>` e selezione multipla con trascinamento delle cartelle in `about:bookmarks` [3] |
| Barra degli indirizzi e IDN | `#19088`, `#19076`, `#17678`, `#19050`, `#18608` | Completamento automatico dopo una singola visita, apertura di dispositivi sulla rete locale, IDN in alfabeto nativo (salvo casi confondibili), zoom delle immagini al clic e icona dell'applicazione aggiornata [3] |
| Compatibilità web | `#19144` | È ora possibile partecipare alle chiamate di Microsoft Teams [3] |
| Rendering e siti | `#16396`, `#18476`, `#19227`, `#19398`, `#18915`, `#18415`, `#18689`, `#18540`, `#18694`, `#19047`, `#18698` | Marcatori SVG e `<animateTransform>`, `shape-outside`, `text-autospace`, funzioni CSS `ident()`/`random-item()`/`revert-rule`, correzioni per Google Store, merge request di GitLab, espn.com, ricerca Yahoo e falsi blocchi di rilevamento degli strumenti di sviluppo [3] |

## Prestazioni, stabilità e rafforzamento della sicurezza nella 2026.52.0

La versione `2026.52.0` ha introdotto la garbage collection JavaScript incrementale e in stato di inattività (`#19270`, `#19419`), che secondo le note di rilascio aumenta il punteggio **Speedometer 3 di circa il 3%**.[3] La disattivazione predefinita del processo di scheda pre-avviato di riserva (`#18450`) consente di risparmiare circa **15 MB** di memoria (con un'impostazione per ripristinarlo), mentre le modifiche `#18792`, `#19299`, `#19154` e `#19202` riutilizzano le connessioni aperte, riducono la memoria delle schede su Linux e velocizzano la funzione Visualizza sorgente pagina (View Page Source) sugli script minificati.[3]

Le correzioni di stabilità hanno risolto i blocchi video dei partecipanti Chrome nelle chiamate come Google Meet (`#19200`), gli arresti anomali all'avvio su Linux con nomi di file di font non UTF-8 (`#19414`), i crash su determinati telefoni e schede ARM Linux (`#19450`) e gli arresti anomali del processo grafico su macOS (`#19455`, `#19089`).[3] Gli aggiornamenti per la sicurezza e la privacy hanno introdotto la cancellazione dei cookie di sessione al riavvio a meno che le schede non vengano ripristinate (`#18666`), impedito ai processi web di falsificare URL `blob:` cross-site (`#19496`), bloccato fughe non autorizzate di modifiche ai cookie nelle pagine in sandbox (`#19493`) ed esteso l'applicazione della Content Security Policy alle operazioni di prefetch (`#19485`).[3]

## Limitazioni ed elementi non confermati

Nonostante la rapida iterazione, Ladybird rimane una versione alpha iniziale. Non esiste ancora una build per Windows (prevista in seguito), né un'applicazione mobile, né il supporto per la riproduzione multimediale protetta da DRM per servizi come Netflix.[1] La panoramica di `browsers.to` rileva che test indipendenti hanno collocato Ladybird ben al di sotto della metà del punteggio Speedometer di Chrome e segnala l'assenza di un gestore di password integrato o della sincronizzazione tra dispositivi.[1] Si noti che la sintesi di `browsers.to` afferma ancora che Ladybird è privo di estensioni, mentre le note di rilascio della versione continua `2026.52.0` documentano l'espansione delle API WebExtension.[1][3]

Per quanto riguarda i gestori di password di terze parti, la versione `2026.52.0` conferma esplicitamente il supporto ai suggerimenti di compilazione automatica di Bitwarden (`#19053`), mentre l'integrazione con **1Password** non è menzionata nelle note di rilascio della `2026.52.0` e rimane non confermata.[3] Anche la verifica indipendente del miglioramento di circa il 3% su Speedometer 3 dichiarato dal progetto e un'ampia compatibilità con le applicazioni web nell'uso reale rimangono parimenti non confermate.[3]

## Domande frequenti

### Ladybird è basato su Chromium, Firefox Gecko o WebKit?

No. Ladybird è costruito su un motore browser indipendente scritto da zero, avviato originariamente all'interno di SerenityOS e separato in un progetto autonomo nel 2024. [1][5]

### Come viene finanziato Ladybird?

È gestito dalla Ladybird Browser Initiative, un'organizzazione non-profit statunitense 501(c)(3) finanziata esclusivamente da donazioni e sponsorizzazioni, senza accordi per motori di ricerca predefiniti, token crittografici o monetizzazione degli utenti. [1][5][7]

### Ladybird è pronto a sostituire un browser quotidiano per quanto riguarda la sicurezza e per gli utenti Windows?

No. A dicembre 2026 è una versione alpha per macOS e Linux priva di build per Windows, di app mobile e di streaming DRM come Netflix, accompagnata da un esplicito avvertimento del fondatore secondo cui non viene ancora fornita alcuna garanzia sulla sicurezza. [1][6]

### Quali funzionalità principali sono arrivate in Ladybird 2026.52.0?

La versione del 22 dicembre 2026 ha aggiunto barre laterali ridimensionabili per le estensioni, estensioni opzionali nelle finestre private, messaggistica nativa, finestre di autenticazione HTTP, suggerimenti <datalist>, elenchi di compilazione automatica per Bitwarden (#19053), supporto alle chiamate Microsoft Teams (#19144) e pulizia JS in inattività con un miglioramento di Speedometer 3 di circa il 3% (#19270, #19419). [2][3]

### Ladybird 2026.52.0 conferma il supporto per 1Password?

No. Le note di rilascio della versione 2026.52.0 confermano il supporto ai suggerimenti di compilazione automatica di Bitwarden (#19053), ma non menzionano 1Password, pertanto l'integrazione con 1Password rimane non confermata. [3]

## Frasi citabili

- Ladybird utilizza un motore browser scritto da zero anziché derivato da un fork di Chromium, Gecko o WebKit, sostenuto dall'organizzazione non-profit statunitense 501(c)(3) Ladybird Browser Initiative. [1][5]
- Il progetto ha lanciato build alpha pubbliche a rilascio continuo per macOS e Linux il 23 novembre 2026 con licenza BSD-2-Clause, precisando al contempo di non offrire ancora garanzie sulla sicurezza. [4][6]
- Nei primi otto giorni di alpha, Ladybird ha registrato circa 10.000 utenti giornalieri (tramite controlli di aggiornamento automatico) e 3.762 segnalazioni di feedback inviate dagli utenti (2.315 siti non funzionanti, 1.447 crash). [7]
- La versione 2026.52.0 (22 dicembre 2026) ha aggiunto gli elenchi di suggerimenti per la compilazione automatica di Bitwarden (#19053), il supporto alle chiamate di Microsoft Teams (#19144) e la pulizia JavaScript in inattività che aumenta Speedometer 3 di circa il 3% (#19270, #19419). [2][3]
- A dicembre 2026, Ladybird è privo di una build per Windows, di un'app mobile e della riproduzione DRM per servizi come Netflix, e il supporto a 1Password non è elencato nelle note di rilascio della versione 2026.52.0. [1][3]

## Cronologia

- 2024: Ladybird si separa da SerenityOS per diventare un progetto di browser open source indipendente. [1][5]
- 2026-11-23: Andreas Kling lancia le build alpha pubbliche a rilascio continuo di Ladybird per macOS e Linux. [1][6]
- 2026-11-30: La newsletter di novembre riporta circa 10.000 utenti giornalieri, 3.762 segnalazioni di feedback nei primi otto giorni e i nuovi sponsor Lovable e Polar. [7]
- 2026-12-22: Ladybird rilascia la versione 2026.52.0 (alpha) con barre laterali per le estensioni, elenchi di compilazione automatica Bitwarden, supporto alle chiamate Microsoft Teams e un incremento di circa il 3% su Speedometer 3 grazie alla pulizia JS in inattività. [2][3]

## Fonti

1. Ladybird Browser: Features, Privacy & Review. browsers.to. https://browsers.to/ladybird (verificato 2026-12-26; tier 2: academic or news)
2. Ladybird Release Notes - December 2026 Latest Updates. Releasebot. pubblicato 2026-12-23. https://releasebot.io/updates/ladybirdbrowser (verificato 2026-12-26; tier 2: academic or news)
3. Ladybird 2026.52.0 (alpha). GitHub. pubblicato 2026-12-22. https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0 (verificato 2026-12-26; tier 3: official site)
4. LadybirdBrowser/ladybird repository. GitHub. https://github.com/LadybirdBrowser/ladybird (verificato 2026-12-26; tier 3: official site)
5. Ladybird: A truly independent web browser. Ladybird Browser Initiative. https://ladybird.org/ (verificato 2026-12-26; tier 3: official site)
6. Ladybird is now in alpha. Ladybird Browser Initiative. pubblicato 2026-11-23. https://ladybird.org/posts/alpha/ (verificato 2026-12-26; tier 3: official site)
7. This Month in Ladybird (November 2026). Ladybird Browser Initiative. pubblicato 2026-11-30. https://ladybird.org/newsletter/2026-11-30/ (verificato 2026-12-26; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Ladybird (browser web)." Versione 6cd98075, 2026-12-26. https://mimirwiki.com/it/wiki/ladybird-browser
---

Canonical page: [https://mimirwiki.com/it/wiki/ladybird-browser](https://mimirwiki.com/it/wiki/ladybird-browser)
