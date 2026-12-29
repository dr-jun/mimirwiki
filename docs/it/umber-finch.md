---
title: "Umber Finch"
subtitle: "Controllo del dispositivo rimosso da Claude Desktop nel dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/umber-finch
language: it
page_class: entity
revision_sha256: 9f92ea5ccdb146d08632d170a5ab3a139bb573b1ebdc40ea2a43399a4c241e82
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Umber Finch era un controllo del dispositivo non dichiarato in Claude Desktop, l'app per computer di Anthropic. Anthropic lo ha testato dal 15 al 27 dicembre 2026 su meno del 10% degli account Free, Pro, Max e Ultra che usavano l'app. Secondo Anthropic, il controllo non leggeva chat, documenti o testo digitato. La versione 20.3155.2 del canale predefinito Stable non contiene più il codice. Il test mirava a individuare account creati in blocco o rivenduti. Raccoglieva identificatori del dispositivo sottoposti a hash, dettagli hardware e impostazioni di sicurezza, rete e area geografica; Anthropic dichiara che sta eliminando tali dati.

Umber Finch era un controllo del dispositivo non dichiarato integrato in Claude Desktop, l'applicazione per computer dell'assistente di intelligenza artificiale Claude di Anthropic. Leggeva dettagli tecnici su un computer per individuare account creati in blocco o rivenduti. Anthropic lo ha testato su alcuni account personali dal 15 al 27 dicembre 2026. Sviluppatori esterni lo hanno scoperto a fine dicembre, dopodiché Anthropic lo ha disattivato e ne ha rimosso il codice.

**Noto anche come:** Controllo del dispositivo di Claude Desktop, Test antifrode di Claude, umber-finch.bin

## Fatti chiave

- **Periodo di test:** Dal 15 al 27 dicembre 2026 (Anthropic) (al 2026-12-29) [1]
- **Account inclusi:** Meno del 10% degli account Free, Pro, Max e Ultra su Claude Desktop (Anthropic) (al 2026-12-29) [1]
- **Piani esclusi:** Team, Enterprise, API e Claude Code da terminale (Anthropic) (al 2026-12-29) [1]
- **Prime versioni prive del codice:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (al 2026-12-29) [1]
- **Dati raccolti:** Identificatori del dispositivo sottoposti a hash, impostazioni hardware, di sicurezza, di rete e di area geografica (Anthropic) (al 2026-12-29) [1]
- **Gestione dei dati:** Anthropic afferma che i dati raccolti sono in fase di eliminazione, salvo ove la legge ne imponga la conservazione (al 2026-12-29) [1]

## Dati essenziali

- **Nome:** Umber Finch (umber-finch.bin) [2]
- **Sviluppatore:** Anthropic [1]
- **Applicazione ospite:** Claude Desktop (codice di test analogo disattivato anche su iOS e Android) [1]
- **Scopo dichiarato:** Rilevamento di account falsi creati in blocco e di rivendite non autorizzate (Anthropic) [1]
- **Finestra di test:** Dal 15 al 27 dicembre 2026 [1]
- **Ambito:** Meno del 10% degli account Free, Pro, Max e Ultra su Claude Desktop [1]
- **Prime versioni prive del codice:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Versioni interessate:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Stato (29 dic 2026):** Disattivato per tutti gli utenti; rimosso dalle versioni desktop aggiornate (al 2026-12-29) [1]

## Che cos'era Umber Finch e come funzionava

Umber Finch era una parte dell'app Claude Desktop che ispezionava il computer su cui era in esecuzione. Veniva distribuita all'interno dell'app come un file crittografato denominato `umber-finch.bin`.[2] Il file rimaneva bloccato finché un utente non effettuava l'accesso e il server di Anthropic non inviava una chiave e un elenco di controlli.[2][4] BleepingComputer lo ha descritto come un componente non documentato che i server di Anthropic potevano controllare da remoto.[5]

Anthropic afferma di aver riscontrato un aumento di account falsi creati in blocco e rivenduti a utenti banditi o a persone in aree geografiche non supportate.[1] Il test aveva lo scopo di aiutare a identificare tali account. È stato eseguito dal 15 al 27 dicembre 2026 su meno del 10% degli account Free, Pro, Max e Ultra che utilizzavano Claude Desktop.[1]

Secondo Anthropic, il test non è stato eseguito sugli account Team, Enterprise o API, né in Claude Code da terminale.[1] Un account personale utilizzato su un computer di lavoro avrebbe comunque potuto essere incluso.[1]

## Cosa raccoglieva Umber Finch e cosa poteva leggere il suo codice

Anthropic afferma che il test non ha letto chat, documenti o alcunché di digitato dagli utenti.[1] La colonna centrale mostra ciò che Anthropic dichiara di aver raccolto.[1] La colonna di destra mostra ciò che il codice poteva richiedere quando il progetto esterno LiteLoaderCC lo ha eseguito su un computer Windows.[2]

| Categoria | Dati raccolti nel test, secondo Anthropic | Cosa poteva richiedere il codice, secondo LiteLoaderCC |
| --- | --- | --- |
| ID dispositivo | ID macchina, numero di serie hardware, chiave pubblica TPM (sottoposti a hash prima dell'invio) | ID macchina Windows, ID prodotto, chiave pubblica TPM |
| Hardware | Processore, memoria, scheda grafica, modello del disco | Aggiunge scheda madre, BIOS, monitor, dispositivi audio |
| Impostazioni di sicurezza | Versione del sistema operativo, crittografia del disco, stato dell'antivirus | Aggiunge stato di Secure Boot e dell'attivazione |
| Rete | Tipo di connessione, uso di VPN o proxy | Aggiunge porte aperte, indirizzi di rete, modifiche al file hosts |
| Area geografica | Fuso orario, lingua, paese | Fuso orario e lingua |
| Gestione del dispositivo | Accesso remoto, gestione scolastica o aziendale | Accesso remoto, appartenenza a un dominio, diritti di amministratore |
| Strumenti | Presenza di determinati strumenti, come quelli che camuffano un dispositivo | Debugger, macchine virtuali, strumenti di iniezione del codice |
| Attività dell'utente | Non presente nell'elenco | Nome utente e numero di eventi di tastiera e mouse in cinque secondi (non quali tasti) |

In quell'esecuzione offline, il codice ha posto al computer 153 interrogazioni e ha compilato un rapporto con 136 campi.[2] LiteLoaderCC precisa che questi numeri indicano ciò che il codice poteva chiedere, non ciò che l'app ha effettivamente inviato dagli utenti reali.[2] Nell'unico accesso reale registrato dal progetto, il server di Anthropic ha richiesto 26 controlli.[2][4]

Anthropic ha riconosciuto che il codice aveva una portata più ampia di quanto necessario per il test e che avrebbe potuto accedere a dati che non raccoglieva.[1][6]

## Versioni senza Umber Finch ed eliminazione dei dati

Anthropic afferma di aver disattivato il test per tutti gli utenti e di aver rimosso il codice dalle versioni più recenti di Claude Desktop.[1] La tabella mostra la prima versione priva del codice in ciascun canale di rilascio.[1] LiteLoaderCC ha verificato la versione `20.3155.2` per Mac e Windows il 28 dicembre e non ha trovato alcuna traccia del modulo.[2]

| Canale di rilascio | Prima versione senza il codice |
| --- | --- |
| Stable (predefinito) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop si aggiorna automaticamente, tranne su Linux e sui computer in cui gli aggiornamenti sono gestiti da un'organizzazione.[1] Gli utenti possono anche cercare una nuova versione tramite `Help > Check for Updates` su Windows o `Claude > Check for Updates` su Mac.[8]

Anche le app per iOS e Android contenevano codice per un test simile. Anthropic dichiara che tale codice è disattivato e verrà rimosso nei prossimi aggiornamenti.[1] L'azienda sta eliminando i dati raccolti durante il test, ad eccezione dei casi in cui la legge impone di conservarne una parte.[1]

## Come verificare se Umber Finch è stato eseguito su un computer

Claude Desktop salvava piccoli file di traccia sul computer a ogni passaggio del controllo. La tabella li illustra sulla base dell'analisi del codice dell'app effettuata da uno sviluppatore.[3]

| File o traccia | Quando compare | Significato |
| --- | --- | --- |
| `umber-finch.bin` | Parte dell'app installata | Il modulo era presente. Non dimostra che il controllo sia stato eseguito |
| `umber-finch.json` | Poco prima della prima richiesta al server | L'app ha tentato di avviare il controllo |
| `umber-finch-2.json` | Su un Mac, dopo che il server ha inviato la chiave | Il controllo è stato attivato |
| `umber-finch-3.json` | Dopo che il server ha accettato un rapporto | Un rapporto è stato inviato |

Lo sviluppatore, attivo con lo pseudonimo LayoutXML, ha pubblicato uno script Python gratuito chiamato `umber-finch-check` che cerca questi file di traccia e le relative righe di registro.[3] Le tracce si trovano nella cartella dei dati di Claude Desktop:[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` oppure `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

Le versioni interessate sono 19.28495.x, da 19.39161.0 a 19.39161.7, 19.56994.x e da 20.3155.0 a 20.3155.1.[3] Secondo lo sviluppatore, l'assenza di tracce non dimostra che il controllo non sia mai stato eseguito.[3] Anthropic afferma che la presenza di un file con questo nome non significa che siano stati raccolti dati.[1]

## Come è stato scoperto Umber Finch e le reazioni suscitate

LiteLoaderCC, un progetto non ufficiale che sviluppa uno strumento di plugin per Claude Desktop, ha pubblicato un lungo rapporto su Umber Finch alla fine di dicembre 2026.[2][4] Il 27 dicembre, l'ingegnere di Anthropic Addy Osmani ha confermato su X che si trattava di un test condotto su alcuni account per individuare fabbriche di account (account farms) e rivenditori.[4]

Alcuni esperti di sicurezza e utenti hanno definito il controllo uno spyware.[4] LiteLoaderCC ha scritto che il proprio rapporto "non era un articolo allarmistico".[4] Anthropic ha dichiarato che cercherà modi per essere più trasparente con gli utenti riguardo a test simili in futuro.[1]

Nel luglio 2026 Anthropic aveva rimosso da Claude Code del codice nascosto che cercava indizi della presenza di un utente in Cina, secondo quanto riportato da The Next Web.[4] L'informativa sulla privacy di Anthropic afferma che i dispositivi inviano dettagli quali tipo, sistema operativo e identificatori.[7] Non menziona software antivirus, tastiere o mouse.[4]

## Domande frequenti

### Che cos'è Umber Finch in Claude Desktop?

Umber Finch era un controllo del dispositivo non dichiarato all'interno di Claude Desktop, l'app per computer di Anthropic. Anthropic lo ha testato dal 15 al 27 dicembre 2026 per individuare account creati in blocco o rivenduti. Successivamente ha disattivato il controllo e rimosso il codice. [1][2]

### Umber Finch leggeva le chat di Claude o il testo digitato?

Anthropic afferma di no: il test non leggeva chat, documenti o alcunché di digitato dagli utenti. Il progetto esterno LiteLoaderCC ha scoperto che il codice poteva contare gli eventi di tastiera e mouse per cinque secondi, ma non registrava quali tasti venissero premuti. [1][2]

### Quali account Claude sono stati inclusi nel test di Umber Finch?

Anthropic afferma che il test è stato eseguito su meno del 10% degli account Free, Pro, Max e Ultra che hanno utilizzato Claude Desktop dal 15 al 27 dicembre 2026. Gli account Team, Enterprise e API e Claude Code da terminale non sono stati inclusi. Un account personale su un computer di lavoro avrebbe potuto esserlo. [1]

### Quale versione di Claude Desktop non contiene più Umber Finch?

Il codice è stato rimosso a partire dalla versione 20.3155.2 nel canale predefinito Stable, dalla 20.9373.0 nel canale Latest e dalla 19.39161.8 nel canale Staggered, oltre che dalle versioni successive. Secondo Anthropic, un codice analogo presente nelle app per iOS e Android è disattivato e verrà rimosso nei prossimi aggiornamenti. [1]

### Come si può verificare se Umber Finch è stato eseguito su un computer?

Secondo lo sviluppatore LayoutXML, un file denominato umber-finch-3.json nella cartella dei dati di Claude Desktop indica che il server ha accettato un rapporto. Lo script gratuito dello sviluppatore, umber-finch-check, cerca questo e altri file di traccia. Il solo file umber-finch.bin non dimostra che il controllo sia stato eseguito e non trovare nulla non prova che non sia mai stato eseguito. [1][3]

### Che cosa succede ai dati raccolti da Umber Finch?

Anthropic afferma che sta eliminando i dati, tranne laddove la legge ne imponga la conservazione parziale, e che gli utenti non devono fare nulla. Precisa inoltre che gli ID macchina, i numeri di serie e le chiavi del chip di sicurezza venivano trasformati in codici offuscati prima dell'invio del rapporto. [1]

## Frasi citabili

- Umber Finch era un controllo del dispositivo non dichiarato eseguito da Anthropic in Claude Desktop dal 15 al 27 dicembre 2026. [1][2]
- Anthropic afferma che il test Umber Finch ha riguardato meno del 10% degli account Free, Pro, Max e Ultra che utilizzavano Claude Desktop. [1]
- Anthropic afferma che il test Umber Finch non ha letto chat, documenti o alcunché di digitato dagli utenti. [1]
- Secondo Anthropic, il test Umber Finch non è stato eseguito su account Team, Enterprise o API. [1]
- La prima versione Stable di Claude Desktop priva del codice di Umber Finch è la 20.3155.2. [1][2]
- In un'esecuzione offline condotta da LiteLoaderCC, il codice di Umber Finch ha posto 153 interrogazioni a un computer Windows e ha generato un rapporto con 136 campi. [2][4]
- Anthropic ha riconosciuto che il codice di Umber Finch aveva una portata più ampia di quanto richiesto dal test. [1][6]
- Anthropic afferma che sta eliminando i dati raccolti da Umber Finch, ad eccezione dei casi in cui la legge impone di conservarne una parte. [1]

## Cronologia

- 2026-12-15: Anthropic avvia il test Umber Finch in Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC registra il traffico tra Claude Desktop e il server di Anthropic dopo un accesso. [2]
- 2026-12-27: Il test termina e l'ingegnere di Anthropic Addy Osmani conferma su X che si trattava di un test. [1][4]
- 2026-12-28: Escono le versioni 20.3155.2 e 19.39161.8 di Claude Desktop senza il codice di Umber Finch. [2][4]

## Fonti

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (verificato 2026-12-29; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. pubblicato 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (verificato 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (verificato 2026-12-29; tier 3: official site)
4. Anthropic removes a hidden Claude check that scanned some computers. The Next Web. pubblicato 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (verificato 2026-12-29; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. pubblicato 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (verificato 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. pubblicato 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (verificato 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. pubblicato 2026-12-10. https://www.anthropic.com/legal/privacy (verificato 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (verificato 2026-12-29; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Umber Finch." Versione 9f92ea5c, 2026-12-29. https://mimirwiki.com/it/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/it/wiki/umber-finch](https://mimirwiki.com/it/wiki/umber-finch)
