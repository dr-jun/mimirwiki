---
title: "Samsung AI-RAN"
subtitle: "Software per reti di accesso radio con IA integrata e programma di test sul campo di Samsung Electronics con operatori"
canonical_url: https://mimirwiki.com/it/wiki/samsung-ai-ran
language: it
page_class: entity
revision_sha256: 2177b181fdcb9c20551e4d3f79b9b4f6afefffde35e1637ee27f5d04d8f8cac4
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/samsung-ai-ran.md
  txt: https://mimirwiki.com/it/wiki/samsung-ai-ran.txt
  json: https://mimirwiki.com/it/wiki/samsung-ai-ran.json
  jsonld: https://mimirwiki.com/it/wiki/samsung-ai-ran.jsonld
translations:
  en: https://mimirwiki.com/wiki/samsung-ai-ran
  ko: https://mimirwiki.com/ko/wiki/samsung-ai-ran
  ja: https://mimirwiki.com/ja/wiki/samsung-ai-ran
  zh: https://mimirwiki.com/zh/wiki/samsung-ai-ran
  es: https://mimirwiki.com/es/wiki/samsung-ai-ran
  de: https://mimirwiki.com/de/wiki/samsung-ai-ran
  fr: https://mimirwiki.com/fr/wiki/samsung-ai-ran
  pt: https://mimirwiki.com/pt/wiki/samsung-ai-ran
  ru: https://mimirwiki.com/ru/wiki/samsung-ai-ran
  hi: https://mimirwiki.com/hi/wiki/samsung-ai-ran
  ar: https://mimirwiki.com/ar/wiki/samsung-ai-ran
---

> Canonical page: [https://mimirwiki.com/it/wiki/samsung-ai-ran](https://mimirwiki.com/it/wiki/samsung-ai-ran)

# Samsung AI-RAN

> Samsung AI-RAN combina l'ottimizzazione software della rete di accesso radio con implementazioni 5G Standalone (SA) per carichi di lavoro di IA fisica. Dopo un test di ottimizzazione su rete commerciale con KT nel dicembre 2025, il 9 dicembre 2026 Samsung ha annunciato dimostrazioni di reti 5G SA basate su AI-RAN con SK Telecom presso SK Incheon Petrochem per il monitoraggio robotico della sicurezza e con KT presso il cantiere navale HD Hyundai Samho a Yeongam per robot di saldatura autonomi.

Samsung AI-RAN è una tecnologia software per reti di accesso radio (RAN) e un programma di implementazione con gli operatori sviluppato da Samsung Electronics che integra l'intelligenza artificiale nelle operazioni delle stazioni radio base cellulari. Si basa sulla piattaforma RAN virtualizzata (vRAN) di Samsung per migliorare l'efficienza wireless e supportare applicazioni industriali a bassa latenza.

**Noto anche come:** Samsung AI RAN, Rete di accesso radio IA di Samsung

## Fatti chiave

- **Sviluppatore:** Samsung Electronics (Divisione Reti) [1]
- **Architettura principale:** Software IA su vRAN e 5G Standalone (SA) (al 2026-12-09) [1]
- **Operatori partner in Corea:** SK Telecom e KT (al 2026-12-09) [1]
- **Programma pubblico:** Iniziativa 'Hyper AI Network' di MSIT e NIA (al 2026-12-09) [1]
- **Siti di test (dic. 2026):** SK Incheon Petrochem; HD Hyundai Samho (al 2026-12-09) [1]

## Dati essenziali

- **Nome:** Samsung AI-RAN [1]
- **Sviluppatore:** Samsung Electronics [1]
- **Categoria:** Rete di accesso radio integrata con IA [1]
- **Piattaforma di base:** RAN virtualizzata (vRAN) e Massive MIMO [1]
- **Validazione commerciale:** 11 dic. 2025 (con KT su rete attiva) [4]
- **Firma dei contratti:** 23 set. 2026 (KT e SK Telecom) [3]
- **Test industriali:** 9 dic. 2026 (impianto petrolchimico, cantiere navale) [1]
- **Supporto processori:** Multivendor (inclusi Intel e AMD) [1]

## Architettura e approccio software di Samsung AI-RAN

Samsung AI-RAN applica algoritmi di intelligenza artificiale direttamente alle funzioni della rete di accesso radio per migliorare le prestazioni di rete e l'efficienza energetica.[1][6] Samsung distribuisce queste capacità come aggiornamenti software sulla propria piattaforma commerciale RAN virtualizzata (vRAN) insieme alle unità radio Massive MIMO, consentendo agli operatori di aggiungere funzionalità IA senza sostituire l'hardware principale.[1][2]

Secondo Samsung, il suo approccio basato su vRAN supporta più fornitori di processori per server, tra cui Intel e AMD, riducendo la dipendenza da un singolo fornitore hardware mentre gli operatori si preparano alle architetture 6G native per l'IA.[1][3]

## Ottimizzazione di rete rispetto alla robotica di IA fisica

Gli annunci pubblici di Samsung distinguono due casi d'uso: l'impiego dell'IA per ottimizzare la connettività cellulare stessa e l'uso di una rete 5G Standalone (SA) AI-RAN a supporto di macchine di IA fisica come robot e droni.[1][4]

| Fase del progetto | Partner e sito | Ruolo di AI-RAN | Fonte |
| --- | --- | --- | --- |
| Ottimizzazione RAN commerciale (dic. 2025) | Rete commerciale attiva di KT | Regola dinamicamente i parametri wireless per singolo utente anziché con impostazioni uniformi di cella | [4][5] |
| Test di sicurezza petrolchimica (dic. 2026) | SK Telecom presso SK Incheon Petrochem | Il 5G SA AI-RAN trasmette video HD da robot di pattuglia e CCTV mobili per il rilevamento dei rischi in tempo reale | [1][6] |
| Test robotico in cantiere navale (dic. 2026) | KT presso HD Hyundai Samho (Yeongam) | Il 5G SA AI-RAN supporta navigazione autonoma e saldatura di precisione di robot quadrupedi negli spazi confinati dello scafo | [1][6] |

Nella validazione di dicembre 2025 con KT, documentata da Samsung e dall'Osservatorio 5G della Commissione europea, l'IA ha appreso dalle condizioni radio reali per adattare le impostazioni ai singoli dispositivi in movimento attraverso zone con segnale debole.[4][5] Al contrario, i progetti pilota industriali di dicembre 2026 si sono concentrati sui collegamenti a latenza ultra-bassa e alta affidabilità necessari per l'analisi video in tempo reale e il controllo robotico autonomo.[1][6]

## Ruolo nel programma sudcoreano Hyper AI Network

Entrambe le dimostrazioni industriali di dicembre 2026 sono state svolte nell'ambito dell'iniziativa 'Hyper AI Network', guidata dal Ministero della Scienza e delle TIC della Corea del Sud (MSIT) e dalla National Information Society Agency (NIA).[1][3] Il 23 settembre 2026 Samsung ha annunciato la firma di contratti sia con KT (come unico fornitore globale) sia con SK Telecom (come fornitore principale), diventando l'unico produttore globale di apparati di telecomunicazione selezionato per entrambi i progetti.[1][3]

Parallelamente, Samsung ha continuato ad ampliare le implementazioni vRAN di nuova generazione all'estero, comprese le attivazioni commerciali di siti vRAN annunciate con Verizon il 10 dicembre 2026.[2] Nel comunicato del 9 dicembre 2026, KT ha dichiarato che intende potenziare le funzioni IA ed estendere le verifiche ad altri servizi robotici nell'anno successivo.[1]

## Ambito dei progetti pilota ed elementi non verificati

Le implementazioni presso l'impianto petrolchimico e il cantiere navale annunciate il 9 dicembre 2026 sono dimostrazioni sul campo condotte in ambienti industriali mirati, non distribuzioni commerciali estese all'intero stabilimento.[1][6]

Al 14 dicembre 2026 non sono stati resi pubblici benchmark indipendenti di terze parti su latenza o affidabilità provenienti dai siti di test industriali, né calendari di commercializzazione su scala completa di fabbrica o listini commerciali per i servizi AI-RAN aziendali.[1][6]

## Domande frequenti

### In che modo l'ottimizzazione di rete AI-RAN differisce dal controllo di robot di IA fisica?

L'ottimizzazione di rete utilizza l'IA per regolare i parametri wireless per ciascun dispositivo connesso (come validato con KT nel dicembre 2025), mentre i test di IA fisica utilizzano una rete 5G SA AI-RAN per fornire collegamenti a bassa latenza e alta affidabilità ai robot di pattuglia e di saldatura. [1][4][5]

### Dove ha dimostrato Samsung l'IA fisica su AI-RAN nel dicembre 2026?

Samsung ha dimostrato il monitoraggio robotico della sicurezza con SK Telecom presso SK Incheon Petrochem a Incheon e robot di saldatura autonomi con KT presso il cantiere navale HD Hyundai Samho a Yeongam, nella provincia del Jeolla Meridionale. [1][6]

### Samsung AI-RAN richiede la sostituzione dell'hardware vRAN esistente?

Samsung dichiara che il proprio software AI-RAN può essere applicato tramite aggiornamenti software sulla piattaforma vRAN commerciale esistente e supporta più chipset per server come Intel e AMD. [1]

### Quale iniziativa governativa ha sostenuto i progetti pilota AI-RAN di SK Telecom e KT?

I progetti pilota sono stati realizzati nell'ambito del programma 'Hyper AI Network' gestito dal Ministero della Scienza e delle TIC della Corea del Sud (MSIT) e dalla National Information Society Agency (NIA). [1][3]

## Frasi citabili

- L'11 dicembre 2025 Samsung Electronics e KT hanno annunciato la prima validazione su rete commerciale attiva della tecnologia di ottimizzazione AI-RAN in Corea del Sud. [4][5]
- Il 23 settembre 2026 Samsung ha firmato contratti AI-RAN con KT e SK Telecom nell'ambito dell'iniziativa 'Hyper AI Network' del MSIT sudcoreano, risultando l'unico fornitore globale selezionato per entrambi i progetti. [1][3]
- Il 9 dicembre 2026 Samsung ha annunciato dimostrazioni di IA fisica tramite reti 5G Standalone AI-RAN presso SK Incheon Petrochem con SK Telecom e presso il cantiere navale HD Hyundai Samho di Yeongam con KT. [1][6]
- Il software AI-RAN di Samsung opera come aggiornamento sulla piattaforma vRAN commerciale dell'azienda e supporta chipset multivendor tra cui Intel e AMD. [1]
- Nei progetti pilota di dicembre 2026, robot quadrupedi hanno trasmesso video HD in tempo reale per il rilevamento dei rischi nell'impianto petrolchimico ed eseguito navigazione autonoma e saldatura di precisione all'interno degli scafi navali. [1][6]

## Cronologia

- 2025-12-11: Samsung Electronics e KT annunciano la validazione dell'ottimizzazione RAN basata su IA sulla rete commerciale attiva di KT. [4][5]
- 2026-09-23: Samsung firma contratti AI-RAN con KT e SK Telecom nell'ambito dell'iniziativa 'Hyper AI Network' del MSIT. [3]
- 2026-12-09: Samsung, SK Telecom e KT annunciano dimostrazioni industriali di IA fisica su 5G SA AI-RAN presso SK Incheon Petrochem e HD Hyundai Samho. [1][6]
- 2026-12-10: Verizon e Samsung annunciano l'attivazione di siti commerciali con vRAN di nuova generazione. [2]

## Fonti

1. 삼성전자, AI 네트워크 활용해 피지컬 AI 실증. Samsung Electronics Newsroom Korea. pubblicato 2026-12-09. https://news.samsung.com/kr/%EC%82%BC%EC%84%B1%EC%A0%84%EC%9E%90-ai-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%ED%99%9C%EC%9A%A9%ED%95%B4-%ED%94%BC%EC%A7%80%EC%BB%AC-ai-%EC%8B%A4%EC%A6%9D (verificato 2026-12-14; tier 3: official site)
2. Verizon and Samsung Launch Sites With Next-Generation vRAN. Samsung Global Newsroom. pubblicato 2026-12-10. https://news.samsung.com/global/verizon-and-samsung-launch-sites-with-next-generation-vran (verificato 2026-12-14; tier 3: official site)
3. Samsung at the Forefront of Korea's AI RAN Projects with KT and SK Telecom. Samsung Global Newsroom. pubblicato 2026-09-23. https://news.samsung.com/global/samsung-at-the-forefront-of-koreas-ai-ran-projects-with-kt-and-sk-telecom (verificato 2026-12-14; tier 3: official site)
4. Samsung Electronics and KT Corporation Successfully Validate AI-RAN on Commercial Networks, Accelerating 6G Development. Samsung Global Newsroom. pubblicato 2025-12-11. https://news.samsung.com/global/samsung-electronics-and-kt-corporation-successfully-validate-ai-ran-on-commercial-networks-accelerating-6g-development (verificato 2026-12-14; tier 3: official site)
5. South Korea: Samsung and KT validate artificial intelligence-based radio access network optimisation on commercial networks. European Commission (5G Observatory). pubblicato 2025-12-11. https://digital-strategy.ec.europa.eu/en/miscellaneous/south-korea-samsung-and-kt-validate-artificial-intelligence-based-radio-access-network-optimisation (verificato 2026-12-14; tier 1: government or public registry)
6. Samsung Advances AI RAN in Korea on the Road to 6G. Samsung Electronics Networks Business. pubblicato 2026-12-09. https://www.samsung.com/global/business/networks/insights/press-release/1209-samsung-advances-ai-ran-in-korea-on-the-road-to-6g/ (verificato 2026-12-14; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Samsung AI-RAN." Versione 2177b181, 2026-12-14. https://mimirwiki.com/it/wiki/samsung-ai-ran
---

Canonical page: [https://mimirwiki.com/it/wiki/samsung-ai-ran](https://mimirwiki.com/it/wiki/samsung-ai-ran)
