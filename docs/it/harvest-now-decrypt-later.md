---
title: "Harvest now, decrypt later (raccogli ora, decifra dopo)"
subtitle: "Modello di minaccia di cybersicurezza a lungo termine che impone la migrazione immediata alla crittografia post-quantistica"
canonical_url: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
language: it
page_class: concept
revision_sha256: cffbd5a52ef79ad7cddb9a001c8ea94a2c3d9b1cef3e96962df78fbe38c8bbcb
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later.jsonld
translations:
  en: https://mimirwiki.com/wiki/harvest-now-decrypt-later
  ko: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
  ja: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
  zh: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
  es: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
  de: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
  fr: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
  pt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/it/wiki/harvest-now-decrypt-later](https://mimirwiki.com/it/wiki/harvest-now-decrypt-later)

# Harvest now, decrypt later (raccogli ora, decifra dopo)

> A differenza degli attacchi che richiedono di violare subito la cifratura, l'HNDL richiede solo l'intercettazione o il furto di dati, uno spazio di archiviazione economico e pazienza, rendendo oggi vulnerabili i segreti a lunga durata come cartelle cliniche, segreti di Stato e proprietà intellettuale. Il NIST IR 8547 (ottobre 2026) cita l'HNDL come motivo centrale per cui le agenzie federali statunitensi affrontano scadenze stringenti per la migrazione post-quantistica (31 dicembre 2030 per lo scambio di chiavi; 31 dicembre 2031 per le firme digitali), mentre le voci di una violazione di Cloudflare del dicembre 2026 sono rimaste non confermate.

Harvest now, decrypt later (HNDL), detto anche store now, decrypt later (SNDL) o decifrazione retrospettiva, è un modello di minaccia nella cybersicurezza in cui un avversario raccoglie oggi dati cifrati e li conserva per decifrarli quando diventerà disponibile una tecnologia di decifrazione sufficientemente avanzata, come un computer quantistico crittoanaliticamente rilevante.

**Noto anche come:** HNDL, Store now, decrypt later, SNDL, Decifrazione retrospettiva

## Fatti chiave

- **Nomi alternativi:** Store now, decrypt later (SNDL), decifrazione retrospettiva [1]
- **Standard PQC del NIST:** FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) [6]
- **Scadenze federali USA:** Scambio di chiavi 31 dic 2030; firme 31 dic 2031; obiettivo complessivo 2035 [6]
- **Obiettivo delle utility NY PSC:** Piano PQC per i sistemi critici entro il 15 marzo 2027 [2]
- **Stato di Cloudflare (dic 2026):** 73% del traffico umano cifrato in PQ; obiettivo di copertura completa nel 2027; violazione smentita [5]

## Dati essenziali

- **Categoria:** Modello di minaccia crittografica a lungo termine [1]
- **Alias:** HNDL, SNDL, decifrazione retrospettiva [1]
- **Obiettivo principale:** Traffico cifrato a chiave pubblica che protegge segreti a lunga durata [1]
- **Difesa principale:** Accordo di chiavi con crittografia post-quantistica (PQC) [4]
- **Principali linee guida USA:** NIST IR 8547 (ott 2026); avviso NSA (2 dic 2026) [6]
- **Non confermato:** Tempistica della decifrazione quantistica pratica [1]

## Come funziona il modello di minaccia

Un attacco HNDL non richiede oggi alcun computer quantistico. A un avversario servono solo accesso al traffico di rete cifrato o a cifrari sottratti, uno spazio di archiviazione a basso costo e pazienza, per attendere futuri progressi nella decifrazione (spesso chiamati Q-Day).[1] La questione centrale del rischio non è quindi strettamente quando arriverà la decifrazione quantistica, ma se i dati trasmessi o archiviati oggi saranno ancora sensibili quando ciò accadrà.[1]

Il NIST IR 8547 spiega che gli algoritmi a chiave pubblica usati per stabilire chiavi segrete condivise su reti pubbliche sono vulnerabili all'algoritmo di Shor su un futuro computer quantistico crittoanaliticamente rilevante.[6] Poiché cartelle cliniche, segreti di Stato, proprietà intellettuale e credenziali a lunga durata possono restare preziosi per decenni, difenderli richiede la migrazione alla crittografia post-quantistica (PQC) prima che gli avversari possano decifrare le acquisizioni archiviate.[1][6]

## Standard di transizione e scadenze normative

Nel 2024 il NIST ha finalizzato i primi tre standard PQC: FIPS 203 (ML-KEM per l'incapsulamento delle chiavi), FIPS 204 (ML-DSA per le firme digitali) e FIPS 205 (SLH-DSA per le firme basate su hash senza stato).[3][6] Poiché le transizioni crittografiche storiche richiedono da 10 a 20 anni per essere completate, il NIST IR 8547 (ottobre 2026) sollecita inventari crittografici immediati e un'adozione anticipata.[6]

| Autorità / direttiva | Traguardo / scadenza | Ambito |
| --- | --- | --- |
| NSM-10 (USA federale) | 2035 | Migrazione federale complessiva verso la PQC [6] |
| EO 14412 / OMB M-26-15 | 31 dic 2030 | Scambio di chiavi sui sistemi più sensibili [6] |
| EO 14412 / OMB M-26-15 | 31 dic 2031 | Firme digitali sui sistemi più sensibili [6] |
| Ordinanza NY PSC (11 dic 2026) | 15 mar 2027 | Obiettivo per i sistemi più critici delle utility elettriche, del gas e del vapore di New York [2] |
| Roadmap Cloudflare | 2027 (anticipata dal 2029) | Copertura post-quantistica completa su tutta la suite di prodotti [4][5] |

## Sviluppi del dicembre 2026 e voci non verificate

L'attenzione pubblica è cresciuta bruscamente nel dicembre 2026, in seguito a una serie di annunci di ricerca, avvisi governativi e affermazioni virali sui social media.[2][5][7] Distinguere lo stato verificato della crittografia dalle speculazioni è essenziale:

- **Ricerca teorica sui reticoli (30 nov 2026):** Anthropic ha pubblicato quattro articoli matematici con formalizzazioni in Lean che propongono strategie quantistiche teoriche legate a Module-LWE e Module-SIS. La revisione crittografica di Cloudflare dell'1 dicembre ha sottolineato che il lavoro è puramente teorico e non compromette i sistemi ML-KEM o ML-DSA in uso.[5]
- **Avvisi governativi (2 e 11 dic 2026):** La NSA ha invitato gli operatori e i fornitori di sistemi di sicurezza nazionale ad accelerare immediatamente la migrazione PQC, mentre CISA e l'Office of the National Cyber Director hanno osservato che i progressi dell'IA non rappresentano una rottura operativa immediata.[1][2][7] L'11 dicembre la New York Public Service Commission ha ordinato alle utility critiche di esaminare l'avviso NSA e di redigere piani PQC che facciano riferimento al NIST IR 8547.[2]
- **Voci di hacking di Cloudflare (8-9 dic 2026):** Account di criptovalute su X hanno affermato che Cloudflare era stata violata, dopo una satira rivolta agli avvertimenti del CEO Matthew Prince sull'IA e la crittografia. Cloudflare ha negato qualsiasi violazione («Stiamo operando normalmente»; il CFO Thomas Seifert ha dichiarato «Non siamo stati compromessi»), anche se il 9 dicembre le sue azioni sono calate del 7%.[7]

## Difese pratiche già adottate oggi

La principale difesa tecnica contro l'HNDL è l'adozione dello scambio di chiavi PQC, spesso in modalità ibrida che combina algoritmi classici e post-quantistici, nelle connessioni TLS prima che i dati sensibili attraversino reti non attendibili.[1][4] Cloudflare ha riferito l'1 dicembre 2026 che il 73% del traffico umano verso la sua rete era già cifrato in modo post-quantistico, e ha aggiornato la propria documentazione SSL/TLS post-quantistica il 18 dicembre 2026.[4][5]

Le organizzazioni che gestiscono archivi a lunga durata di solito iniziano con inventari crittografici, piani di migrazione prioritizzati in base al rischio e controlli compensativi dove le apparecchiature legacy non possono essere aggiornate subito, come indicato sia nel NIST IR 8547 sia nell'ordinanza della PSC di New York per le utility.[2][6] I tempi della decifrazione quantistica pratica restano incerti, e queste fonti tecniche non stabiliscono quale sia stato il fattore scatenante dell'impennata di visualizzazioni di Wikipedia del 17 dicembre.

## Domande frequenti

### In cosa l'HNDL differisce dalla crittografia post-quantistica (PQC) in generale?

L'HNDL è il modello di minaccia che consiste nel rubare oggi dati cifrati per decifrarli in futuro; la PQC è la famiglia di algoritmi resistenti ai computer quantistici (come ML-KEM e ML-DSA) progettati per difendersi da questa minaccia e dagli attacchi quantistici futuri. [1][6]

### Gli articoli di Anthropic del 30 novembre 2026 hanno violato la crittografia in uso?

No. La revisione crittografica di Cloudflare dell'1 dicembre ha affermato che gli articoli sono una ricerca puramente teorica sui problemi dei reticoli (Module-LWE e Module-SIS) e non influiscono sulla sicurezza dei sistemi crittografici in uso. [5]

### Cloudflare è stata hackerata nel dicembre 2026?

Non è stata confermata alcuna violazione credibile. Cloudflare ha smentito pubblicamente le voci virali su X l'8 dicembre, e il CFO Thomas Seifert ha ribadito alla conferenza di Barclays del 9 dicembre che Cloudflare non è stata compromessa. [7]

### Perché concentrarsi sulle scadenze 2030 e 2031 se per la decifrazione quantistica pratica non esiste una data confermata?

Perché le transizioni crittografiche storiche richiedono da 10 a 20 anni e i dati cifrati a lunga durata raccolti oggi potrebbero ancora essere sensibili quando la decifrazione sarà matura. [1][6]

## Frasi citabili

- Harvest now, decrypt later (HNDL), noto anche come store now, decrypt later (SNDL) o decifrazione retrospettiva, consiste nell'archiviare oggi dati cifrati per decifrarli quando le future capacità di decifrazione saranno mature. [1]
- Il NIST IR 8547 (ottobre 2026) identifica l'HNDL come un fattore determinante per la migrazione PQC ed elenca FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA) come i primi tre standard PQC. [6]
- In base all'EO 14412 e all'OMB M-26-15, i sistemi federali statunitensi più sensibili devono adottare la PQC per lo scambio di chiavi entro il 31 dicembre 2030 e per le firme digitali entro il 31 dicembre 2031, mentre la NSM-10 mantiene il 2035 come obiettivo complessivo. [6]
- Il 1 dicembre 2026 Cloudflare ha descritto gli articoli di Anthropic sulla crittografia basata sui reticoli, pubblicati il 30 novembre, come puramente teorici e ha riferito che il 73% del traffico umano su Cloudflare era cifrato in modo post-quantistico. [5]
- Il 3 dicembre 2026 Cloudflare ha anticipato la scadenza della propria roadmap post-quantistica completa, dal 2029 al 2027. [4][5]
- L'11 dicembre 2026 la New York Public Service Commission ha ordinato alle utility critiche elettriche, del gas e del vapore di esaminare l'avviso NSA del 2 dicembre e di puntare all'adozione PQC sui loro sistemi più critici entro il 15 marzo 2027. [2]
- Cloudflare ha smentito le voci virali sui social media dell'8 dicembre 2026 secondo cui sarebbe stata hackerata, affermando di operare normalmente e di non essere stata compromessa. [7]

## Cronologia

- 2024-08-13: Il NIST ha pubblicato una panoramica dei primi standard di crittografia post-quantistica finalizzati. [3]
- 2026-10-21: È stato pubblicato il NIST IR 8547, che delinea le scadenze federali per la transizione PQC (2030, 2031, 2035). [6]
- 2026-11-30: Anthropic ha pubblicato quattro articoli matematici teorici sulla crittografia basata sui reticoli. [5]
- 2026-12-01: Cloudflare ha pubblicato una valutazione che conferma che la PQC in uso resta sicura (73% del traffico umano cifrato in PQ). [5]
- 2026-12-02: La NSA ha emesso un avviso che sollecita un'accelerazione immediata della transizione PQC. [2][7]
- 2026-12-03: Cloudflare ha anticipato al 2027 l'obiettivo post-quantistico per l'intera suite, prima fissato al 2029. [5]
- 2026-12-08: Account di criptovalute hanno diffuso voci non verificate di un hacking di Cloudflare, che Cloudflare ha smentito. [7]
- 2026-12-11: La New York PSC ha emesso un'ordinanza PQC con obiettivo al 15 marzo 2027 per i sistemi critici delle utility. [2]

## Fonti

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. pubblicato 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (verificato 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. pubblicato 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (verificato 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). pubblicato 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (verificato 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. pubblicato 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (verificato 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. pubblicato 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (verificato 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). pubblicato 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (verificato 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. pubblicato 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (verificato 2026-12-18; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Harvest now, decrypt later (raccogli ora, decifra dopo)." Versione cffbd5a5, 2026-12-18. https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/it/wiki/harvest-now-decrypt-later](https://mimirwiki.com/it/wiki/harvest-now-decrypt-later)
