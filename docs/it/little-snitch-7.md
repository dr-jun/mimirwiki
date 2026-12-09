---
title: "Little Snitch 7"
subtitle: "Firewall per applicazioni e strumento di monitoraggio della rete per macOS, sviluppato da Objective Development, che introduce la funzione Research Assistant su richiesta"
canonical_url: https://mimirwiki.com/it/wiki/little-snitch-7
language: it
page_class: entity
revision_sha256: c747771d3346e7c0fb08448c42eb59ae9ff2d2d0db8d542833bdd5a1d9e2d982
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/little-snitch-7.md
  txt: https://mimirwiki.com/it/wiki/little-snitch-7.txt
  json: https://mimirwiki.com/it/wiki/little-snitch-7.json
  jsonld: https://mimirwiki.com/it/wiki/little-snitch-7.jsonld
translations:
  en: https://mimirwiki.com/wiki/little-snitch-7
  ko: https://mimirwiki.com/ko/wiki/little-snitch-7
  ja: https://mimirwiki.com/ja/wiki/little-snitch-7
  zh: https://mimirwiki.com/zh/wiki/little-snitch-7
  es: https://mimirwiki.com/es/wiki/little-snitch-7
  de: https://mimirwiki.com/de/wiki/little-snitch-7
  fr: https://mimirwiki.com/fr/wiki/little-snitch-7
  pt: https://mimirwiki.com/pt/wiki/little-snitch-7
  ru: https://mimirwiki.com/ru/wiki/little-snitch-7
  hi: https://mimirwiki.com/hi/wiki/little-snitch-7
  ar: https://mimirwiki.com/ar/wiki/little-snitch-7
---

> Canonical page: [https://mimirwiki.com/it/wiki/little-snitch-7](https://mimirwiki.com/it/wiki/little-snitch-7)

# Little Snitch 7

> Little Snitch 7 (versione 7.0, build 8100) è un firewall per applicazioni pubblicato da Objective Development il 7 dicembre 2026 e compatibile con le versioni da macOS 15.4 a macOS 27. Introduce negli avvisi di connessione la funzione Research Assistant, che su richiesta fornisce spiegazioni sulle destinazioni sconosciute tramite un server proxy nell’UE, consultando Anthropic quando la risposta non è in cache. Sostituisce inoltre il precedente menu di stato con un Centro di Controllo interattivo.

Little Snitch 7 è la settima versione principale del firewall per applicazioni e strumento di monitoraggio della rete per macOS di Objective Development. Pubblicato il 7 dicembre 2026, mostra le connessioni di rete delle applicazioni e consente di autorizzare o bloccare il traffico mediante regole personalizzate.

**Noto anche come:** Little Snitch 7.0, Little Snitch di Objective Development

## Fatti chiave

- **Sviluppatore:** Objective Development (Austria) [1]
- **Data di pubblicazione:** 2026-12-07 (versione 7.0, build 8100) (al 2026-12-08) [2]
- **Versioni di macOS supportate:** Da macOS 15.4 a macOS 27 (compatibilità prevista fino a macOS 30) (al 2026-12-08) [3]
- **Aggiornamenti di sicurezza:** Previsti fino alla fine di dicembre 2031 (al 2026-12-08) [3]
- **Condizioni di aggiornamento:** Gratuito per le licenze acquistate dal 1° aprile 2026 incluso (al 2026-12-08) [3]

## Dati essenziali

- **Sviluppatore:** Objective Development [1]
- **Piattaforma:** macOS (dalla versione 15.4 alla 27) [3]
- **Ultima versione:** 7.0 (build 8100, 2026-12-07) [2]
- **Categoria:** Firewall per applicazioni e strumento di monitoraggio della rete [1]
- **Nuova funzione negli avvisi:** Research Assistant su richiesta [2]
- **Nuova interfaccia:** Centro di Controllo interattivo [2]
- **Prova e demo:** Prova completa di 30 giorni e demo ripetibile di 3 ore [3]
- **Pagina ufficiale:** obdev.at/products/littlesnitch [1]

## Funzionalità e compatibilità di Little Snitch 7

Little Snitch 7 (versione 7.0, build 8100) è stato pubblicato da Objective Development il 7 dicembre 2026 come successore di Little Snitch 6.[2][6] Monitora l’attività di rete in entrata e in uscita su macOS, mostra un avviso quando un’applicazione tenta di stabilire una connessione sconosciuta e consente di creare regole permanenti o temporanee per autorizzare o bloccare le connessioni.[1][2]

Secondo la pagina di download di Objective Development, Little Snitch 7.0 funziona su macOS 27 Golden Gate, supporta le versioni da macOS 15.4 a macOS 27 e dovrebbe essere compatibile con le versioni successive fino a macOS 30. Gli aggiornamenti di sicurezza sono previsti fino alla fine di dicembre 2031.[3] Le licenze acquistate dal 1° aprile 2026 incluso comprendono Little Snitch 7. Per chi possiede una licenza precedente è disponibile un aggiornamento a pagamento, oltre a una prova integrata di 30 giorni con tutte le funzionalità che conserva le regole esistenti sia quando si passa a una versione più recente sia quando si torna a una precedente.[2][3]

## Research Assistant e condizioni di trasmissione dei dati

Quando compare un avviso di connessione per un’app priva di una politica di accesso a Internet (Internet Access Policy) fornita dallo sviluppatore, Little Snitch 7 mette a disposizione il pulsante facoltativo Research Assistant (scorciatoia da tastiera `H` o `?`). La funzione spiega quale processo sta tentando di connettersi, perché probabilmente contatta un determinato server e quali potrebbero essere le conseguenze di un blocco.[2][5] La decisione di autorizzare o bloccare la connessione resta un’operazione manuale distinta. Gli utenti possono disattivare del tutto il pulsante Research Assistant nelle impostazioni avanzate.[5]

Secondo l’informativa sulla privacy di Research Assistant di Objective Development, aggiornata il 28 ottobre 2026, la funzione non si avvia mai automaticamente né opera in background e, prima dell’invio, mostra i campi esatti da trasmettere nell’anteprima «Quali dati verranno trasmessi?» («What will be transmitted?»).[4][5] Ogni richiesta trasmette soltanto i metadati tecnici di una singola connessione: il nome del processo con gli identificativi della firma del codice (ID del codice e ID del team, usati per rilevare eventuali tentativi di impersonificazione), il nome host o l’indirizzo IP del server, la porta, il protocollo di trasporto, la direzione della connessione, il componente che ha effettuato la richiesta e un codice di lingua di due lettere. Non vengono inviati percorsi dei file, nomi utente, chiavi di licenza, identificativi dei dispositivi o contenuti del traffico.[2][4] Le richieste viaggiano su una connessione cifrata fino a un server di Objective Development nell’Unione europea. Il server consulta un fornitore esterno di intelligenza artificiale (attualmente Anthropic) soltanto se la risposta non è in cache, per cui il Mac dell’utente non contatta mai direttamente tale fornitore.[2][4]

## Centro di Controllo e novità nel filtraggio della rete

Little Snitch 7 sostituisce il menu di stato delle versioni precedenti con un Centro di Controllo (Control Center) interattivo, riscritto da zero.[2] Dal Centro di Controllo è possibile autorizzare temporaneamente le connessioni bloccate di recente, per esempio per riprendere un download interrotto, bloccare temporaneamente i processi attivi di recente, sospendere il filtro di rete per cinque minuti, aprire direttamente una connessione in Network Monitor o la regola corrispondente nell’elenco delle regole e interagire con il grafico del traffico in tempo reale.[2]

## Limiti e aspetti da verificare

All’8 dicembre 2026 non risultano pubblicate valutazioni indipendenti sull’accuratezza delle spiegazioni di Research Assistant per i domini poco noti o registrati di recente, né sulla copertura delle descrizioni dei server conservate in cache.[2][4]

## Domande frequenti

### Research Assistant di Little Snitch 7 invia automaticamente i dati delle connessioni?

No. Secondo la documentazione di Objective Development, Research Assistant non si avvia mai automaticamente né opera in background. Invia i dati di una singola connessione soltanto su richiesta esplicita dell’utente, che può esaminarli prima dell’invio. [2][4][5]

### Quali dati trasmette Research Assistant e a chi li invia?

Trasmette soltanto metadati tecnici (nome del processo e identificativi della firma del codice, nome host o indirizzo IP, porta, protocollo, direzione, componente e codice della lingua) a un server di Objective Development nell’UE. Il server consulta Anthropic soltanto se la risposta non è in cache. Sono esclusi i percorsi dei file, i nomi utente, le chiavi di licenza, gli identificativi dei dispositivi e i contenuti del traffico. [2][4]

### Quali versioni di macOS supporta Little Snitch 7?

Little Snitch 7.0 è compatibile con le versioni da macOS 15.4 a macOS 27 Golden Gate. È prevista la compatibilità fino a macOS 30, con aggiornamenti di sicurezza fino alla fine di dicembre 2031. [3]

### In che cosa si distingue il Centro di Controllo di Little Snitch 7 dal precedente menu di stato?

Il Centro di Controllo è un’interfaccia interattiva riprogettata da zero. Consente di autorizzare temporaneamente le connessioni bloccate di recente, bloccare temporaneamente i processi attivi, sospendere il filtro per cinque minuti, consultare i grafici del traffico in tempo reale e accedere direttamente alle regole. [2]

## Frasi citabili

- Objective Development ha pubblicato Little Snitch 7.0 (build 8100) per macOS il 7 dicembre 2026. [2]
- Little Snitch 7.0 supporta le versioni da macOS 15.4 a macOS 27 Golden Gate, con aggiornamenti di sicurezza previsti fino alla fine di dicembre 2031. [3]
- Research Assistant di Little Snitch 7 si attiva soltanto su richiesta esplicita dell’utente e trasmette i metadati tecnici della connessione a un server di Objective Development nell’UE, che consulta Anthropic quando la risposta non è in cache. [2][4]
- L’informativa sulla privacy di Objective Development specifica che Research Assistant non trasmette percorsi dei file, nomi utente, chiavi di licenza, identificativi dei dispositivi o contenuti del traffico di rete. [4]
- Little Snitch 7 sostituisce il precedente menu di stato con un Centro di Controllo interattivo che permette di autorizzare o bloccare temporaneamente le connessioni e di sospendere il filtro per cinque minuti. [2]

## Cronologia

- 2026-04-01: Data a partire dalla quale le nuove licenze di Little Snitch includono Little Snitch 7 senza costi aggiuntivi. [2][3]
- 2026-10-28: Objective Development aggiorna l’informativa sulla privacy di Research Assistant, spiegando come il proxy nell’UE gestisce le richieste e quali dati personali sono esclusi dalla trasmissione. [4]
- 2026-12-07: Objective Development pubblica Little Snitch 7.0 (build 8100), che introduce Research Assistant e il Centro di Controllo riprogettato. [2]

## Fonti

1. Little Snitch: Network Monitor and Application Firewall for macOS. Objective Development. https://www.obdev.at/products/littlesnitch/index.html (verificato 2026-12-08; tier 3: official site)
2. Release Notes - Little Snitch (7.0, build 8100). Objective Development. pubblicato 2026-12-07. https://www.obdev.at/products/littlesnitch/releasenotes.html (verificato 2026-12-08; tier 3: official site)
3. Download Little Snitch 7.0. Objective Development. https://www.obdev.at/products/littlesnitch/download.html (verificato 2026-12-08; tier 3: official site)
4. Objective Development: Research Assistant Privacy Statement. Objective Development. pubblicato 2026-10-28. https://www.obdev.at/privacy/research-assistant-privacy-statement.html (verificato 2026-12-08; tier 3: official site)
5. Connection Alert - Research Assistant (Little Snitch 7 Help). Objective Development. https://help.obdev.at/littlesnitch7/alert-research-assistant (verificato 2026-12-08; tier 3: official site)
6. What's new in Little Snitch 6. Objective Development. https://www.obdev.at/products/littlesnitch/whatsnew.html (verificato 2026-12-08; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Little Snitch 7." Versione c747771d, 2026-12-08. https://mimirwiki.com/it/wiki/little-snitch-7
---

Canonical page: [https://mimirwiki.com/it/wiki/little-snitch-7](https://mimirwiki.com/it/wiki/little-snitch-7)
