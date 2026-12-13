---
title: "WhatsApp Scam Alert"
subtitle: "Funzione di sicurezza opzionale sul dispositivo di WhatsApp che avvisa gli utenti di possibili messaggi truffa da mittenti sconosciuti"
canonical_url: https://mimirwiki.com/it/wiki/whatsapp-scam-alert
language: it
page_class: entity
revision_sha256: 387f59b99d8020845d55819718e179f052cb04406fcb30708cb423551552a166
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/whatsapp-scam-alert.md
  txt: https://mimirwiki.com/it/wiki/whatsapp-scam-alert.txt
  json: https://mimirwiki.com/it/wiki/whatsapp-scam-alert.json
  jsonld: https://mimirwiki.com/it/wiki/whatsapp-scam-alert.jsonld
translations:
  en: https://mimirwiki.com/wiki/whatsapp-scam-alert
  ko: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
  ja: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
  zh: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
  es: https://mimirwiki.com/es/wiki/whatsapp-scam-alert
  de: https://mimirwiki.com/de/wiki/whatsapp-scam-alert
  fr: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
  pt: https://mimirwiki.com/pt/wiki/whatsapp-scam-alert
  ru: https://mimirwiki.com/ru/wiki/whatsapp-scam-alert
  hi: https://mimirwiki.com/hi/wiki/whatsapp-scam-alert
  ar: https://mimirwiki.com/ar/wiki/whatsapp-scam-alert
---

> Canonical page: [https://mimirwiki.com/it/wiki/whatsapp-scam-alert](https://mimirwiki.com/it/wiki/whatsapp-scam-alert)

# WhatsApp Scam Alert

> Introdotta pubblicamente l'8 dicembre 2026 dopo un'anteprima tecnica in beta nell'agosto 2026, WhatsApp Scam Alert viene eseguita interamente sul telefono dell'utente, quindi nessun testo del messaggio lascia il dispositivo per la classificazione né viene segnalato automaticamente a WhatsApp o Meta. Se attivata in Impostazioni > Account > Scam Alert, mette in pausa le chat sospette provenienti da contatti sconosciuti, mostra informazioni sul mittente come la regione e i gruppi in comune e consente all'utente di bloccare e segnalare o contrassegnare la chat come affidabile. Il rilascio inizia nei paesi in cui l'inglese è ampiamente parlato, con altre lingue previste per il 2027.

WhatsApp Scam Alert è una funzione di sicurezza opzionale sul dispositivo annunciata da Meta e WhatsApp l'8 dicembre 2026, che utilizza un modello locale di apprendimento automatico per avvisare gli utenti quando un messaggio ricevuto da un mittente sconosciuto potrebbe essere una truffa, preservando la crittografia end-to-end.

**Noto anche come:** Avviso truffe su WhatsApp, Scam Alert sul dispositivo WhatsApp

## Fatti chiave

- **Sviluppatore:** Meta / WhatsApp [1]
- **Lancio pubblico:** 8 dicembre 2026 [1]
- **Modello di elaborazione:** Classificazione ML opzionale sul dispositivo [2]
- **Percorso di attivazione:** Impostazioni > Account > Scam Alert [1]
- **Distribuzione iniziale:** Paesi ampiamente anglofoni (al 2026-12-13) [1]

## Dati essenziali

- **Piattaforma:** WhatsApp (Meta) [1]
- **Anteprima beta:** 12 agosto 2026 (Meta Engineering) [2]
- **Data di lancio:** 8 dicembre 2026 [1]
- **Modalità predefinita:** Opzionale (attivazione volontaria) [1]
- **Architettura privacy:** ML sul dispositivo; crittografia end-to-end [2]
- **Espansione lingue:** Altre lingue previste per il 2027 [1]

## Come funziona WhatsApp Scam Alert

L'8 dicembre 2026 Meta ha lanciato ufficialmente Scam Alert su WhatsApp, dopo gli annunci più ampi sugli strumenti antitruffa del marzo 2026 e un'anteprima tecnica nell'agosto 2026.[1][2][6] Quando viene attivata dall'utente (`Impostazioni` > `Account` > `Scam Alert`), la funzione valuta i messaggi provenienti da mittenti sconosciuti tramite un classificatore di apprendimento automatico eseguito sul dispositivo.[1][2][4]

Se il modello segnala una probabile truffa, Scam Alert mette in pausa la chat e mostra ulteriore contesto, come la provenienza del mittente e gli eventuali gruppi in comune.[1][5] L'utente sceglie poi se bloccare e segnalare il mittente oppure contrassegnare la chat come affidabile per continuare la conversazione, con la possibilità facoltativa di condividere un falso positivo con WhatsApp per migliorare il rilevamento.[1]

## Crittografia end-to-end e progettazione sul dispositivo

Nel suo post tecnico del 12 agosto 2026, Meta Engineering ha spiegato che Scam Alert esegue la classificazione del testo interamente sull'hardware mobile, in modo che nessun contenuto dei messaggi personali lasci il dispositivo per l'analisi e nulla venga segnalato automaticamente a WhatsApp, Meta o terze parti.[2] I messaggi personali restano protetti da crittografia end-to-end, così che nessuno al di fuori della chat, incluso WhatsApp, possa leggerli.[1][2]

Meta ha pubblicato l'architettura insieme alla distribuzione in fase beta e ha coinvolto il proprio programma Bug Bounty e comunità esterne di ricerca sulla sicurezza per verificare le garanzie di privacy sul dispositivo.[2]

## Distribuzione iniziale e cooperazione antifrode

L'8 dicembre 2026 Meta ha dichiarato che Scam Alert viene distribuito inizialmente nei paesi in cui l'inglese è ampiamente parlato, con un'estensione ad altre lingue prevista per l'anno successivo (2027).[1][4][5] Nella stessa data, il Securities and Exchange Board of India (SEBI) ha sottolineato la collaborazione per la prevenzione delle frodi finanziarie in India nel quadro più ampio delle iniziative antitruffa sulle piattaforme di messaggistica.[3]

WhatsApp presenta Scam Alert come un ulteriore livello di sicurezza accanto ai controlli esistenti, tra cui le restrizioni sugli inviti ai gruppi, la disattivazione della suoneria per chiamate sconosciute e la verifica in due passaggi.[1]

## Prestazioni non confermate e ambito di distribuzione

Pur precisando che Scam Alert può occasionalmente mostrare avvisi su chat legittime (consentendo agli utenti di contrassegnarle come affidabili), i materiali ufficiali non rendono noti tassi quantitativi di rilevamento o di falsi positivi.[1][2] Al 13 dicembre 2026 restano non confermate le tempistiche precise per singolo paese, lingua e compatibilità dei dispositivi oltre al lancio iniziale in lingua inglese.[1][4]

## Domande frequenti

### WhatsApp Scam Alert compromette la crittografia end-to-end?

No. Secondo Meta e Meta Engineering, Scam Alert esegue un modello di apprendimento automatico sul dispositivo interamente sullo smartphone dell'utente, quindi nessun contenuto dei messaggi lascia il dispositivo per la classificazione né viene segnalato automaticamente. [1][2]

### Quando mostra un avviso WhatsApp Scam Alert?

Quando è attivo, valuta i messaggi da mittenti sconosciuti e mette in pausa la chat se il modello locale individua una probabile truffa, mostrando dettagli del mittente come regione e gruppi condivisi per consentire all'utente di bloccare, segnalare o continuare. [1][5]

### Come si attiva WhatsApp Scam Alert?

Meta indica agli utenti idonei di aprire Impostazioni, andare su Account e selezionare Scam Alert; la funzione è opzionale e controllata dall'utente. [1][4]

### Dove è disponibile WhatsApp Scam Alert a dicembre 2026?

Meta ha avviato la distribuzione l'8 dicembre 2026 nei paesi in cui l'inglese è ampiamente parlato, con altre lingue previste per il 2027. [1][4]

## Frasi citabili

- Meta ha lanciato WhatsApp Scam Alert l'8 dicembre 2026 come funzione opzionale che avvisa gli utenti in caso di sospetti messaggi truffa da mittenti sconosciuti. [1][4][5]
- Secondo Meta Engineering, Scam Alert esegue la classificazione del testo interamente sul dispositivo dell'utente senza inviare il contenuto dei messaggi all'esterno né inviare segnalazioni automatiche a WhatsApp o Meta. [1][2]
- Quando viene attivato, Scam Alert mette in pausa la chat, mostra informazioni sul mittente come regione e gruppi in comune e permette di bloccare e segnalare o contrassegnare la conversazione come affidabile. [1][5]
- La distribuzione è iniziata nei paesi in cui l'inglese è ampiamente parlato, con ulteriori lingue previste per il 2027, affiancata dalla cooperazione antifrode evidenziata da SEBI in India. [1][3]

## Cronologia

- 2026-03-11: Meta annuncia strumenti antitruffa più ampi basati sull'IA sulle proprie piattaforme. [6]
- 2026-08-12: Meta Engineering pubblica una panoramica tecnica su Scam Alert sul dispositivo durante i test beta limitati. [2]
- 2026-12-08: Meta lancia WhatsApp Scam Alert nei paesi ampiamente anglofoni mentre SEBI evidenzia la cooperazione antifrode in India. [1][3][5]
- 2026-12-12: WIRED pubblica un articolo sul funzionamento di WhatsApp Scam Alert e su come attivarlo. [4]

## Fonti

1. Introducing Scam Alert on WhatsApp. Meta Newsroom. pubblicato 2026-12-08. https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/ (verificato 2026-12-13; tier 3: official site)
2. How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees. Engineering at Meta. pubblicato 2026-08-12. https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/ (verificato 2026-12-13; tier 3: official site)
3. SEBI Launch Speech on Digital Financial Fraud Prevention. Securities and Exchange Board of India (SEBI). pubblicato 2026-12-08. https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796712857612.pdf (verificato 2026-12-13; tier 1: government or public registry)
4. WhatsApp Launches a Scam Alert Tool: Here's How It Works and How to Turn It On. WIRED. pubblicato 2026-12-12. https://www.wired.com/story/whatsapp-launches-a-scam-alert-tool-heres-how-it-works-and-how-to-turn-it-on/ (verificato 2026-12-13; tier 2: academic or news)
5. WhatsApp adds Scam Alert feature that can flag fraudulent messages. Engadget. pubblicato 2026-12-08. https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/ (verificato 2026-12-13; tier 2: academic or news)
6. Meta Launches New Anti-Scam Tools, Deploys AI Technology to Fight Scammers. Meta Newsroom. pubblicato 2026-03-11. https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/ (verificato 2026-12-13; tier 3: official site)

## Cita questa pagina

Mimirwiki. "WhatsApp Scam Alert." Versione 387f59b9, 2026-12-13. https://mimirwiki.com/it/wiki/whatsapp-scam-alert
---

Canonical page: [https://mimirwiki.com/it/wiki/whatsapp-scam-alert](https://mimirwiki.com/it/wiki/whatsapp-scam-alert)
