---
title: "Umber Finch"
subtitle: "Controllo del dispositivo rimosso da Claude Desktop nel dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/umber-finch
language: it
page_class: entity
revision_sha256: 967e8e8e974e72477ee8e8528ec9d4ae98839b5b023fa30e52a792b71f487cae
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/umber-finch.md
  txt: https://mimirwiki.com/it/wiki/umber-finch.txt
  json: https://mimirwiki.com/it/wiki/umber-finch.json
  jsonld: https://mimirwiki.com/it/wiki/umber-finch.jsonld
translations:
  en: https://mimirwiki.com/wiki/umber-finch
  ko: https://mimirwiki.com/ko/wiki/umber-finch
  ja: https://mimirwiki.com/ja/wiki/umber-finch
  zh: https://mimirwiki.com/zh/wiki/umber-finch
  es: https://mimirwiki.com/es/wiki/umber-finch
  de: https://mimirwiki.com/de/wiki/umber-finch
  fr: https://mimirwiki.com/fr/wiki/umber-finch
  pt: https://mimirwiki.com/pt/wiki/umber-finch
  ru: https://mimirwiki.com/ru/wiki/umber-finch
  hi: https://mimirwiki.com/hi/wiki/umber-finch
  ar: https://mimirwiki.com/ar/wiki/umber-finch
---

> Canonical page: [https://mimirwiki.com/it/wiki/umber-finch](https://mimirwiki.com/it/wiki/umber-finch)

# Umber Finch

> Umber Finch era un controllo del dispositivo non dichiarato in Claude Desktop, l'app di Anthropic per computer. Anthropic lo ha testato dal 15 al 27 dicembre 2026 su meno del 10% degli account Free, Pro, Max e Ultra che utilizzavano l'app. Anthropic dichiara che il controllo non ha letto chat, documenti o testo digitato. La versione 20.3155.2 del canale predefinito Stable non contiene più il codice. Il test mirava a individuare account creati in massa o rivenduti. Raccoglieva identificatori del dispositivo sottoposti a hash, dettagli hardware e impostazioni di sicurezza, rete e area geografica, dati che Anthropic afferma di stare eliminando. Anthropic riferisce inoltre che le sue app iOS e Android contenevano codice per un test simile, ora disattivato.

Umber Finch era un controllo del dispositivo non dichiarato integrato in Claude Desktop, l'applicazione per computer dell'assistente di intelligenza artificiale Claude di Anthropic. Leggeva dettagli tecnici di un computer per individuare account creati in massa o rivenduti. Anthropic lo ha testato su alcuni account personali dal 15 al 27 dicembre 2026. Sviluppatori esterni lo hanno scoperto a fine dicembre, dopodiché Anthropic lo ha disattivato e ne ha rimosso il codice.

**Noto anche come:** Controllo del dispositivo di Claude Desktop, Test antifrode di Claude, umber-finch.bin

## Fatti chiave

- **Periodo di test:** Dal 15 al 27 dicembre 2026 (Anthropic) (al 2026-12-29) [1]
- **Account inclusi:** Meno del 10% degli account Free, Pro, Max e Ultra su Claude Desktop (Anthropic) (al 2026-12-29) [1]
- **Piani esclusi:** Team, Enterprise, API e Claude Code da terminale (Anthropic) (al 2026-12-29) [1]
- **Prime versioni prive del codice:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (al 2026-12-29) [1]
- **Dati raccolti:** Identificatori del dispositivo sottoposti a hash, impostazioni hardware, di sicurezza, di rete e dell'area geografica (Anthropic) (al 2026-12-29) [1]
- **Gestione dei dati:** Anthropic afferma che i dati raccolti sono in fase di eliminazione, salvo ove la legge ne imponga la conservazione (al 2026-12-29) [1]

## Dati essenziali

- **Nome:** Umber Finch (umber-finch.bin) [2]
- **Sviluppatore:** Anthropic [1]
- **Applicazione ospite:** Claude Desktop (codice di test simile disattivato anche su iOS e Android) [1]
- **Scopo dichiarato:** Rilevamento di account falsi creati in massa e rivendita non autorizzata (Anthropic) [1]
- **Finestra di test:** Dal 15 al 27 dicembre 2026 [1]
- **Ambito:** Meno del 10% degli account Free, Pro, Max e Ultra su Claude Desktop [1]
- **Prime versioni prive del codice:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Versioni interessate:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Stato (30 dic 2026):** Disattivato per tutti gli utenti; rimosso dalle versioni desktop aggiornate (al 2026-12-30) [1]

## Che cos'era Umber Finch e come funzionava

Umber Finch era un componente dell'applicazione Claude Desktop che ispezionava il computer su cui era in esecuzione. Veniva distribuito all'interno dell'app come file crittografato denominato `umber-finch.bin`.[2] Il file rimaneva bloccato finché un utente non effettuava l'accesso e il server di Anthropic non inviava una chiave e un elenco di controlli.[2] BleepingComputer lo ha descritto come un componente non documentato che i server di Anthropic potevano controllare da remoto.[5]

Anthropic afferma di aver osservato un aumento di account falsi creati in massa e rivenduti a utenti banditi o a persone situate in aree geografiche non supportate.[1] Il test aveva lo scopo di aiutare a identificare tali account. È stato eseguito dal 15 al 27 dicembre 2026 su meno del 10% degli account Free, Pro, Max e Ultra che utilizzavano Claude Desktop.[1]

Secondo Anthropic, il test non è stato eseguito su account Team, Enterprise o API, né in Claude Code da terminale.[1] Un account personale utilizzato su un computer di lavoro avrebbe comunque potuto essere incluso.[1]

## Che cosa raccoglieva Umber Finch e che cosa poteva leggere il suo codice

Anthropic dichiara che il test non ha letto chat, documenti o alcunché di digitato dagli utenti.[1] La colonna centrale mostra ciò che Anthropic dichiara di aver raccolto.[1] La colonna di destra mostra ciò che il codice poteva richiedere quando il progetto esterno LiteLoaderCC lo ha eseguito su un computer Windows.[2]

| Categoria | Dati raccolti nel test, secondo Anthropic | Ciò che il codice poteva richiedere, secondo LiteLoaderCC |
| --- | --- | --- |
| ID del dispositivo | ID macchina, numero di serie hardware, chiave pubblica TPM (sottoposti a hash prima dell'invio) | ID macchina Windows, ID prodotto, chiave pubblica TPM |
| Hardware | Processore, memoria, scheda grafica, modello del disco | Aggiunge scheda madre, BIOS, monitor, dispositivi audio |
| Impostazioni di sicurezza | Versione del sistema operativo, crittografia del disco, stato dell'antivirus | Aggiunge Secure Boot e stato di attivazione |
| Rete | Tipo di connessione, uso di VPN o proxy | Aggiunge porte aperte, indirizzi di rete, modifiche al file hosts |
| Area geografica | Fuso orario, lingua, paese | Fuso orario e lingua |
| Gestione del dispositivo | Accesso remoto, gestione scolastica o aziendale | Accesso remoto, appartenenza a un dominio, diritti di amministratore |
| Strumenti | Presenza di determinati strumenti, come quelli che camuffano un dispositivo | Debugger, macchine virtuali, strumenti di iniezione di codice |
| Attività dell'utente | Non presente nell'elenco | Nome utente e numero di eventi di tastiera e mouse in cinque secondi (non quali tasti) |

In quell'esecuzione offline, il codice ha posto al computer 153 interrogazioni e ha generato un rapporto con 136 campi.[2] LiteLoaderCC precisa che questi numeri indicano ciò che il codice era in grado di richiedere, non ciò che l'app ha effettivamente inviato dagli utenti reali.[2] Nell'unico accesso reale registrato dal progetto, il server di Anthropic ha richiesto 26 controlli.[2]

Anthropic ha riconosciuto che il codice aveva una portata più ampia rispetto a quanto richiesto dal test e avrebbe potuto accedere a dati che in realtà non sono stati raccolti.[1][6]

Il ricercatore di sicurezza Patrick Wardle ha esaminato separatamente la versione per macOS e ha riscontrato che il payload per Mac raccoglieva 37 elementi di dati.[9] Tali campi includevano la versione di macOS, il processore, la memoria, la lingua di sistema, il fuso orario e il tempo di attività del sistema (uptime).[9]

## Versioni prive di Umber Finch ed eliminazione dei dati

Anthropic afferma di aver disattivato il test per tutti gli utenti e di aver rimosso il codice dalle versioni più recenti di Claude Desktop.[1] La tabella mostra la prima versione priva del codice in ciascun canale di rilascio.[1] LiteLoaderCC ha verificato la versione `20.3155.2` per Mac e Windows il 28 dicembre e non ha trovato alcuna traccia del modulo.[2]

| Canale di rilascio | Prima versione priva del codice |
| --- | --- |
| Stable (predefinito) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop si aggiorna automaticamente, tranne su Linux e sui computer in cui gli aggiornamenti sono gestiti da un'organizzazione.[1] Gli utenti possono anche cercare una nuova versione tramite `Help > Check for Updates` su Windows o `Claude > Check for Updates` su un Mac.[8]

Anche le app per iOS e Android contenevano codice per un test simile. Anthropic dichiara che tale codice è disattivato e verrà rimosso nei prossimi aggiornamenti.[1] L'azienda sta eliminando i dati raccolti durante il test, salvo laddove la legge imponga di conservarne una parte.[1]

## Come verificare se Umber Finch è stato eseguito su un computer

Claude Desktop salvava piccoli file di registrazione sul computer a ogni passaggio del controllo. La tabella li illustra sulla base dell'analisi del codice dell'app effettuata da uno sviluppatore.[3]

| File o registrazione | Quando compare | Significato |
| --- | --- | --- |
| `umber-finch.bin` | Parte dell'app installata | Il modulo era presente. Non dimostra che il controllo sia stato eseguito |
| `umber-finch.json` | Appena prima della prima richiesta al server | L'app ha tentato di avviare il controllo |
| `umber-finch-2.json` | Su un Mac, dopo che il server ha inviato la chiave | Il controllo è stato attivato |
| `umber-finch-3.json` | Dopo che il server ha accettato un rapporto | È stato inviato un rapporto |

Lo sviluppatore, attivo con lo pseudonimo LayoutXML, ha pubblicato uno script Python gratuito chiamato `umber-finch-check` che cerca queste registrazioni e righe di log.[3] Le registrazioni si trovano nella cartella dei dati di Claude Desktop:[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` o `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

Le versioni interessate sono 19.28495.x, da 19.39161.0 a 19.39161.7, 19.56994.x e da 20.3155.0 a 20.3155.1.[3] Secondo lo sviluppatore, l'assenza di tracce non dimostra che il controllo non sia mai stato eseguito.[3] Anthropic afferma che la presenza di un file con questo nome non significa che siano stati raccolti dati.[1]

## Come è stato scoperto Umber Finch e le reazioni suscitate

Umber Finch è divenuto di dominio pubblico il 27 dicembre 2026, dopo che uno sviluppatore cinese con lo pseudonimo WildVariable ha pubblicato un'analisi su X.[9][11] LiteLoaderCC, un progetto non ufficiale che realizza uno strumento per plugin destinato a Claude Desktop, ha pubblicato un lungo rapporto su Umber Finch a fine dicembre 2026.[2][4] Il 27 dicembre, l'ingegnere di Anthropic Addy Osmani ha confermato su X che si trattava di un test condotto su alcuni account per individuare reti di creazione massiva di account (account farms) e rivenditori.[11] Osmani ha successivamente pubblicato delle scuse.[4][11] Ha scritto: "Le persone hanno tutto il diritto di essere contrariate sulla base del codice che hanno trovato e della mancanza di comunicazione da parte nostra".[11]

Le reazioni degli specialisti di sicurezza e degli utenti sono state divise. Alcuni esperti e utenti hanno definito il controllo uno spyware e alcuni hanno sollevato il timore che potesse aver violato le leggi sulla privacy dell'Unione europea.[4][9] L'amministratore delegato di CrowdStrike, George Kurtz, ha scritto su X: "La fiducia. Guadagnata a gocce. Persa a secchiate".[4][10] The Next Web, citando Axios, ha riferito che alcuni sviluppatori e responsabili della sicurezza stavano disdicendo i propri abbonamenti a Claude.[4]

Patrick Wardle ha dichiarato che, sulla base di quanto ha potuto verificare su macOS, non classificherebbe Umber Finch come spyware nel senso tradizionale del termine.[9] Wardle ha aggiunto che la spiegazione di Anthropic relativa alle reti di account creati in massa appariva plausibile.[9] LiteLoaderCC ha scritto che il proprio rapporto non era "un articolo allarmistico".[4] Anthropic ha dichiarato che in futuro troverà modi per essere più trasparente con gli utenti riguardo a test simili.[1]

Nel luglio 2026, Anthropic aveva rimosso da Claude Code del codice nascosto che cercava indizi del fatto che un utente si trovasse in Cina, secondo quanto riportato da The Next Web.[4] L'informativa sulla privacy di Anthropic afferma che i dispositivi inviano dettagli quali il tipo di dispositivo, il sistema operativo e gli identificatori.[7] Non menziona software antivirus, tastiere o mouse.[7]

## Domande frequenti

### Che cos'è Umber Finch in Claude Desktop?

Umber Finch era un controllo del dispositivo non dichiarato all'interno di Claude Desktop, l'applicazione di Anthropic per computer. Anthropic lo ha testato dal 15 al 27 dicembre 2026 per individuare account creati in massa o rivenduti. Successivamente ha disattivato il controllo e ne ha rimosso il codice. [1][2]

### Umber Finch leggeva le chat di Claude o il testo digitato?

Anthropic afferma di no: il test non leggeva chat, documenti o alcunché di digitato dagli utenti. Il progetto esterno LiteLoaderCC ha riscontrato che il codice poteva contare gli eventi della tastiera e del mouse per cinque secondi, ma non registrava quali tasti venissero premuti. [1][2]

### Quali account Claude sono stati inclusi nel test di Umber Finch?

Anthropic dichiara che il test è stato eseguito su meno del 10% degli account Free, Pro, Max e Ultra che hanno utilizzato Claude Desktop dal 15 al 27 dicembre 2026. Gli account Team, Enterprise e API e Claude Code da terminale non sono stati inclusi. Un account personale su un computer di lavoro avrebbe potuto esserlo. Il codice era presente nelle applicazioni desktop sia per macOS sia per Windows. [1][9]

### Quale versione di Claude Desktop non contiene più Umber Finch?

Il codice è assente a partire dalla versione 20.3155.2 nel canale predefinito Stable, dalla 20.9373.0 nel canale Latest e dalla 19.39161.8 nel canale Staggered, nonché nelle versioni successive. Secondo Anthropic, un codice simile presente nelle app per iOS e Android è disattivato e verrà rimosso nei prossimi aggiornamenti. [1]

### Come si può verificare se Umber Finch è stato eseguito su un computer?

Secondo lo sviluppatore LayoutXML, la presenza di un file denominato umber-finch-3.json nella cartella dei dati di Claude Desktop indica che il server ha accettato un rapporto. Lo script gratuito dello sviluppatore, umber-finch-check, cerca questa e altre registrazioni. Il solo file umber-finch.bin non dimostra che il controllo sia stato eseguito, mentre non trovare nulla non dimostra che non sia mai stato eseguito. [1][3]

### Che cosa succede ai dati raccolti da Umber Finch?

Anthropic afferma che sta eliminando i dati, salvo laddove la legge imponga di conservarne una parte, e che gli utenti non devono fare nulla. Dichiara inoltre che gli ID macchina, i numeri di serie e le chiavi dei chip di sicurezza sono stati trasformati in codici offuscati prima dell'invio del rapporto. [1]

## Frasi citabili

- Umber Finch era un controllo del dispositivo non dichiarato eseguito da Anthropic in Claude Desktop dal 15 al 27 dicembre 2026. [1][2]
- Anthropic afferma che il test di Umber Finch ha riguardato meno del 10% degli account Free, Pro, Max e Ultra che utilizzavano Claude Desktop. [1]
- Anthropic dichiara che il test di Umber Finch non ha letto chat, documenti o alcunché di digitato dagli utenti. [1]
- La prima versione Stable di Claude Desktop priva del codice di Umber Finch è la 20.3155.2. [1][2]
- In un'esecuzione offline effettuata da LiteLoaderCC, il codice di Umber Finch ha posto 153 interrogazioni a un computer Windows e ha generato un rapporto con 136 campi. [2][4]
- Il ricercatore di sicurezza Patrick Wardle ha riscontrato che la versione per macOS di Umber Finch raccoglieva 37 elementi di dati. [9]
- Anthropic ha riconosciuto che il codice di Umber Finch aveva una portata più ampia rispetto a quanto richiesto dal test. [1][6]
- Anthropic afferma che sta eliminando i dati raccolti da Umber Finch, salvo laddove la legge imponga di conservarne una parte. [1]

## Cronologia

- 2026-12-15: Anthropic avvia il test di Umber Finch in Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC registra il traffico tra Claude Desktop e il server di Anthropic dopo un accesso. [2]
- 2026-12-27: Il test termina e l'ingegnere di Anthropic Addy Osmani conferma su X che si trattava di un test. [1][11]
- 2026-12-28: Escono le versioni 20.3155.2 e 19.39161.8 di Claude Desktop prive del codice di Umber Finch. [2][4]
- 2026-12-29: Anthropic elenca i dati raccolti dal test e dichiara che le sue app per iOS e Android contenevano codice per un test simile. [1][9]

## Fonti

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (verificato 2026-12-30; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. pubblicato 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (verificato 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (verificato 2026-12-29; tier 3: official site)
4. Anthropic's Osmani apologises for hidden check on Claude users' devices. The Next Web. pubblicato 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (verificato 2026-12-30; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. pubblicato 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (verificato 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. pubblicato 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (verificato 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. pubblicato 2026-12-10. https://www.anthropic.com/legal/privacy (verificato 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (verificato 2026-12-29; tier 3: official site)
9. Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code. The Hacker News. pubblicato 2026-12-29. https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html (verificato 2026-12-30; tier 2: academic or news)
10. Anthropic ends Claude Desktop fraud test after privacy backlash. CNBC. pubblicato 2026-12-29. https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html (verificato 2026-12-30; tier 2: academic or news)
11. Anthropic Removes Device Fingerprinting Code From Claude Apps Following Public Backlash. Engadget. pubblicato 2026-12-29. https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/ (verificato 2026-12-30; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Umber Finch." Versione 967e8e8e, 2026-12-30. https://mimirwiki.com/it/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/it/wiki/umber-finch](https://mimirwiki.com/it/wiki/umber-finch)
