---
title: "TailRemote"
subtitle: "Desktop remoto gratuito utilizzabile da un browser web"
canonical_url: https://mimirwiki.com/it/wiki/tailremote
language: it
page_class: entity
revision_sha256: 8abd8c8e7eab31c798dd977480bc4f50ad767be95df12112d833fa5f8e49026a
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/tailremote.md
  txt: https://mimirwiki.com/it/wiki/tailremote.txt
  json: https://mimirwiki.com/it/wiki/tailremote.json
  jsonld: https://mimirwiki.com/it/wiki/tailremote.jsonld
translations:
  en: https://mimirwiki.com/wiki/tailremote
  ko: https://mimirwiki.com/ko/wiki/tailremote
  ja: https://mimirwiki.com/ja/wiki/tailremote
  zh: https://mimirwiki.com/zh/wiki/tailremote
  es: https://mimirwiki.com/es/wiki/tailremote
  de: https://mimirwiki.com/de/wiki/tailremote
  fr: https://mimirwiki.com/fr/wiki/tailremote
  pt: https://mimirwiki.com/pt/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/it/wiki/tailremote](https://mimirwiki.com/it/wiki/tailremote)

# TailRemote

> TailRemote consente di visualizzare e controllare un PC macOS, Windows o Linux in un browser web. Basta installare un'app host di circa 0,5 MB sul computer di destinazione, quindi aprire un link o scansionare un codice QR. È gratuito (AGPL-3.0) e non richiede alcun account. Entrambi i dispositivi devono condividere Tailscale o la stessa rete locale. È stato rilasciato il 2 dicembre 2026, seguito dalla versione 2.5.1 il 26 dicembre.

TailRemote è un programma di desktop remoto gratuito e open source che consente di visualizzare e controllare un altro computer tramite un browser web. Si installa un piccolo programma host di circa 0,5 MB sul computer da controllare e ci si connette da un altro dispositivo senza installare un'applicazione di visualizzazione. Entrambi i dispositivi devono condividere una rete privata come Tailscale o la stessa rete domestica o aziendale.

**Noto anche come:** LewisOrton/tailremote, TailRTC

## Fatti chiave

- **Prezzo e licenza:** Gratuito, open source (AGPL-3.0), nessun account richiesto [1]
- **Dimensioni del programma di installazione host:** 0,51 MB (macOS), 0,53 MB (Windows), ~0,33 MB (Linux) (al 2026-12-29) [2]
- **Requisito per la visualizzazione:** Qualsiasi browser web (nessuna app di visualizzazione necessaria) [1]
- **Primo rilascio:** 2 dicembre 2026 [2]
- **Ultima versione:** v2.5.1 (26 dicembre 2026) (al 2026-12-29) [3]
- **Stelle su GitHub:** 19.875 (29 dicembre 2026) (al 2026-12-29) [2]

## Dati essenziali

- **Sviluppatore:** Lewis Orton [1]
- **Tipo:** Software host per desktop remoto [1]
- **Rilascio iniziale:** 2 dicembre 2026 [2]
- **Ultima versione:** 2.5.1 (26 dicembre 2026) (al 2026-12-29) [3]
- **Licenza:** GNU AGPL-3.0 [2]
- **Linguaggio principale:** C (con API native del sistema operativo) [2]
- **Piattaforme host:** macOS 14.0+ (Apple silicon), Windows 10/11 x64, Linux Wayland [2]
- **Piattaforme di visualizzazione:** Browser web; app native in accesso anticipato tramite Steam [1]
- **Modalità di rete:** Tailscale (predefinita) o modalità diretta LAN / VPN (Direct Mode) [4]
- **Protocollo di streaming:** WebRTC peer-to-peer (motore personalizzato TailRTC) [2]
- **Stelle su GitHub:** 19.875 (29 dicembre 2026) (al 2026-12-29) [2]
- **Affiliazione:** Non affiliato con Tailscale Inc. [1]

## Che cos'è TailRemote e come trasmette gli schermi

TailRemote è un programma di desktop remoto open source sviluppato da Lewis Orton e rilasciato per la prima volta il 2 dicembre 2026.[1][2] Invece di installare un client pesante su entrambi i computer, gli utenti installano un programma host di circa mezzo megabyte sulla macchina che desiderano controllare.[1][2] Per visualizzare e utilizzare quel computer, aprono un indirizzo privato in un browser web o scansionano un codice QR da un laptop, un tablet o un telefono.[1][2]

TailRemote invia video, audio e input tra i dispositivi utilizzando WebRTC, uno standard per browser destinato allo streaming peer-to-peer in tempo reale senza app aggiuntive.[2][6] Il progetto utilizza un proprio motore scritto in linguaggio C chiamato TailRTC e interfacce di sistema native per mantenere le dimensioni dei pacchetti di installazione intorno a 0,5 MB.[1][2] TailRemote è gratuito sotto licenza AGPL-3.0, non richiede alcun account e non è affiliato con Tailscale.[1][2] La versione 2.5.1 è uscita il 26 dicembre 2026.[3] La pagina GitHub contava 19.875 stelle al 29 dicembre 2026.[2]

## Come installare e configurare TailRemote

TailRemote funziona come host su sistemi macOS, Windows e Linux che utilizzano il sistema di visualizzazione Wayland.[2] La tabella seguente elenca i requisiti di sistema dell'host e le dimensioni dei file di installazione tratti dal repository GitHub di TailRemote.[2]

| Piattaforma host | Requisiti | Dimensione del file |
| --- | --- | --- |
| Linux | Sistema di visualizzazione Wayland; pacchetti per Arch, Ubuntu o Debian | Circa 0,33 MB |
| macOS | macOS 14.0 o successivo su Apple silicon | 0,51 MB |
| Windows | Windows 10 o 11, 64 bit (x64) | 0,53 MB |

La configurazione di TailRemote richiede tre passaggi sul computer host:[2] 1. Installare il programma host sul computer da controllare e concedere le autorizzazioni di Registrazione schermo (Screen Recording) e Accessibilità (Accessibility) su macOS.[2] 2. Attivare i certificati HTTPS (HTTPS Certificates) nella console di amministrazione di Tailscale, oppure impostare TailRemote in modalità LAN / VPN.[2] 3. Aprire l'indirizzo web generato in un browser o scansionare il codice QR dal dispositivo di visualizzazione.[2]

Tailscale è un servizio di rete che collega i dispositivi di un utente all'interno di una rete privata crittografata (chiamata tailnet).[5] TailRemote non vincola gli utenti a Tailscale; la modalità LAN / VPN funziona su una rete locale oppure con Headscale, NetBird, ZeroTier o configurazioni WireGuard personalizzate.[1][2] Il sito del progetto offre anche istruzioni di configurazione per strumenti di programmazione basati su IA e app native in accesso anticipato per telefoni, tablet, desktop e Steam Deck tramite Steam.[1][2]

## Modalità di rete e politica di sicurezza di TailRemote

Secondo la politica di sicurezza del progetto, la sicurezza di TailRemote dipende dall'utilizzo della modalità Tailscale o della modalità LAN / VPN.[4] Nella modalità Tailscale predefinita, la segnalazione e i flussi multimediali dello schermo viaggiano crittografati all'interno della rete Tailscale dell'utente tramite HTTPS (porta 7443) e WebRTC, senza passare per server di TailRemote.[1][4] Tuttavia, la modalità Tailscale è progettata per l'accesso non presidiato e non mostra alcuna finestra di accesso aggiuntiva né richieste di approvazione per singola sessione.[4] Qualsiasi dispositivo autorizzato dalle regole di accesso Tailscale dell'utente può controllare immediatamente l'host.[4]

Nella modalità LAN / VPN (chiamata Direct Mode), l'interfaccia web, l'accesso e la segnalazione WebRTC viaggiano su semplice HTTP non crittografato, mentre i flussi multimediali utilizzano la crittografia WebRTC.[4] Il progetto avverte che, su una rete non attendibile, un utente malintenzionato può intercettare il token di accesso o il cookie di sessione o manomettere l'handshake di connessione.[4] La politica raccomanda agli utenti di eseguire la modalità LAN / VPN solo su una rete privata fidata o all'interno di una VPN crittografata.[4] Gli utenti non devono mai esporre direttamente la porta della Direct Mode alla rete Internet pubblica.[4] La Direct Mode utilizza un codice di accesso di 6 caratteri con limitazione della frequenza dei tentativi (rate limiting).[4]

Per sbloccare un computer bloccato o rispondere alle richieste di amministrazione, TailRemote offre processi di supporto opzionali con privilegi in background.[4] Su Windows, tale componente viene eseguito come servizio LocalSystem in una cartella riservata agli amministratori; su macOS, utilizza un demone di avvio (launch daemon) esclusivamente locale.[4] La politica dichiara che TailRemote non raccoglie dati di analisi o telemetria, sebbene verifichi la presenza di aggiornamenti su updates.tailremote.com e scarichi i file dell'interfaccia web in lingue diverse dall'inglese da dl.tailremote.com.[4]

Il 19 dicembre 2026, il progetto ha pubblicato un avviso di sicurezza relativo alla versione Linux.[4] Un altro utente sullo stesso computer poteva attivare la modalità LAN / VPN e ottenerne il token di accesso.[4] Il progetto ha classificato la gravità come bassa.[4] Al 29 dicembre 2026, sul sito web del progetto o nel repository GitHub non compare alcun rapporto di audit di sicurezza di terze parti.[1][4]

## Confronto tra TailRemote e altri strumenti di desktop remoto

TailRemote pubblica una tabella comparativa con quattro noti strumenti di desktop remoto sulla propria pagina GitHub.[2] La tabella seguente riflette il prospetto di confronto di TailRemote ed elenca alcune differenze selezionate.[2]

| Programma | Nessuna app di visualizzazione necessaria | Utilizzabile senza account o costi | Funziona senza una rete privata |
| --- | --- | --- | --- |
| Moonlight e Sunshine | No | Sì | No |
| Parsec | Browser Chromium su host Windows | Account richiesto | Account richiesto |
| RustDesk | Piano Pro a pagamento o client web in anteprima | Sì (server auto-ospitato) | Sì |
| TailRemote | Sì | Sì | No |
| TeamViewer | Piano a pagamento o account richiesto | No | Sì |

Lo sviluppatore riporta inoltre test di velocità fino a 120 fotogrammi al secondo e 53,2 fotogrammi al secondo su un collegamento di 9.500 chilometri con 240 ms di ritardo.[1][2] Entrambi i valori derivano dalle misurazioni effettuate dallo sviluppatore stesso.[1][2]

## Limiti e confini progettuali di TailRemote

TailRemote è progettato per controllare i propri computer all'interno di una rete privata, pertanto non supporta l'assistenza remota occasionale a persone esterne alla propria rete senza una VPN.[2] Gli host macOS richiedono Apple silicon e macOS 14.0 o successivo, mentre gli host Linux richiedono un ambiente desktop Wayland.[2]

Alcune funzionalità elencate nella tabella comparativa dello sviluppatore, tra cui il pass-through del gamepad e lo streaming cromatico 4:4:4, risultano contrassegnate come pianificate e non ancora rilasciate al 29 dicembre 2026.[2] TailRemote è open source ma non accetta pull request di codice esterne, che vengono chiuse automaticamente.[2] Gli utenti esterni possono comunque inviare segnalazioni di bug o richieste di funzionalità su GitHub.[2] Poiché il programma è concesso in licenza secondo i termini della AGPL-3.0, le organizzazioni che lo modificano e lo distribuiscono su una rete devono esaminare le regole di condivisione del codice sorgente previste dalla licenza.[2]

## Domande frequenti

### TailRemote è gratuito?

Sì. TailRemote è gratuito e open source sotto licenza AGPL-3.0, senza livelli a pagamento, limiti di postazioni o obbligo di creare un account presso il fornitore. [1][2]

### TailRemote richiede Tailscale?

No. Tailscale è la modalità predefinita perché gestisce automaticamente i certificati HTTPS e la rete privata, ma TailRemote dispone anche di una modalità LAN / VPN. Questa modalità funziona su una rete domestica o aziendale oppure tramite Headscale, NetBird, ZeroTier o WireGuard personalizzato. [1][2]

### Quali computer può controllare TailRemote?

TailRemote controlla macOS 14.0 o successivo su Apple silicon, Windows 10 o 11 a 64 bit e Linux con Wayland (Arch, Ubuntu o Debian). Tutti e tre i programmi di installazione host hanno dimensioni pari o inferiori a circa 0,5 MB. [2]

### Serve un'app per visualizzare uno schermo con TailRemote?

No. È possibile aprire il link web dell'host o scansionare il suo codice QR in un normale browser su un laptop, un tablet o un telefono. Tramite Steam sono inoltre offerte app native opzionali in accesso anticipato per dispositivi mobili, desktop e Steam Deck. [1][2]

### TailRemote è sicuro?

La sicurezza di TailRemote dipende dalla modalità di rete scelta. In modalità Tailscale, il traffico rimane crittografato all'interno della rete privata Tailscale senza ulteriori richieste di accesso oltre alle regole di accesso di Tailscale. In modalità LAN / VPN, l'accesso e la segnalazione utilizzano HTTP non crittografato. Il progetto raccomanda di utilizzare tale modalità solo su una rete fidata o una VPN crittografata, mai sulla rete Internet pubblica. [4]

### In che modo TailRemote si differenzia da RustDesk e TeamViewer?

Secondo la tabella comparativa di TailRemote, TailRemote utilizza un host da 0,5 MB, si apre in qualsiasi browser senza un'app di visualizzazione e non richiede alcun account, pur necessitando di una rete privata. TeamViewer e RustDesk supportano connessioni occasionali senza VPN, e TeamViewer richiede un account o un piano a pagamento per la visualizzazione tramite browser. [2]

## Frasi citabili

- TailRemote è un host per desktop remoto gratuito e open source con licenza AGPL-3.0 creato da Lewis Orton che trasmette gli schermi a un browser web tramite WebRTC senza un'app di visualizzazione. [1][2][6]
- I pacchetti di installazione host di TailRemote misurano 0,51 MB su macOS (Apple silicon, 14.0+), 0,53 MB su Windows 10/11 a 64 bit e circa 0,33 MB su Linux Wayland. [2]
- TailRemote è stato rilasciato per la prima volta il 2 dicembre 2026, ha raggiunto la versione 2.5.1 il 26 dicembre 2026 e contava 19.875 stelle su GitHub il 29 dicembre 2026. [2][3]
- Nella modalità Tailscale predefinita, TailRemote si affida alle regole di accesso di Tailscale e non mostra alcuna finestra di conferma aggiuntiva o richiesta di accesso secondaria. [4]
- In modalità LAN / VPN, TailRemote invia i dati di accesso e la segnalazione WebRTC su HTTP non crittografato e avverte gli utenti di non esporre mai la porta alla rete Internet pubblica o a reti non attendibili. [4]
- TailRemote non supporta l'assistenza remota occasionale senza una rete privata o una VPN e non accetta pull request di codice esterne. [2]
- I dati sulle prestazioni pubblicati da TailRemote di 120 fps e 53,2 fps (con 240 ms di ritardo) provengono dai benchmark effettuati dallo sviluppatore stesso. [1][2]

## Cronologia

- 2026-12-02: Lewis Orton pubblica il repository TailRemote su GitHub sotto licenza AGPL-3.0. [2]
- 2026-12-19: Viene rilasciato TailRemote 2.3.0 e viene pubblicato un avviso di sicurezza di bassa gravità (GHSA-jf8j-f946-vph2) relativo all'interfaccia di controllo locale su Linux. [3][4]
- 2026-12-21: TailRemote 2.4.0 aggiunge i pacchetti Linux per Ubuntu e Debian insieme a un supporto Wayland più ampio. [3]
- 2026-12-26: TailRemote 2.5.1 viene distribuito con la negoziazione automatica HDR10 e correzioni per le varie piattaforme. [3]

## Fonti

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. TailRemote (Lewis Orton). https://tailremote.com/ (verificato 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote (verificato 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). pubblicato 2026-12-26. https://github.com/LewisOrton/tailremote/releases (verificato 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote/security (verificato 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. Tailscale. https://tailscale.com/docs/how-to/quickstart (verificato 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (verificato 2026-12-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "TailRemote." Versione 8abd8c8e, 2026-12-29. https://mimirwiki.com/it/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/it/wiki/tailremote](https://mimirwiki.com/it/wiki/tailremote)
