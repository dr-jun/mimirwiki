---
title: "Crittografia post-quantistica"
subtitle: "Algoritmi crittografici progettati per resistere agli attacchi sia dei computer convenzionali sia dei futuri computer quantistici"
canonical_url: https://mimirwiki.com/it/wiki/post-quantum-cryptography
language: it
page_class: concept
revision_sha256: 4ee507297521b034c437ab0e8384c74ce1d298d1e180cb7936eec5e6eba24b48
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/it/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/it/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/it/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/it/wiki/post-quantum-cryptography](https://mimirwiki.com/it/wiki/post-quantum-cryptography)

# Crittografia post-quantistica

> La crittografia post-quantistica (PQC) comprende algoritmi di cifratura e di firma digitale progettati per resistere agli attacchi dei computer convenzionali e dei futuri computer quantistici. Il NIST ha finalizzato i principali standard (FIPS 203 ML-KEM, FIPS 204 ML-DSA e FIPS 205 SLH-DSA) nell'agosto 2024 e ha pubblicato il rapporto sulla transizione NIST IR 8547 nell'ottobre 2026. Nel dicembre 2026, il NIST ha ribadito la fiducia nei propri standard PQC e ha avviato la revisione del calendario per accelerare la dismissione degli standard vulnerabili. OpenAI e Anthropic hanno anticipato al primo semestre del 2027 l'obiettivo della propria migrazione alla PQC.

La crittografia post-quantistica (PQC) è una classe di algoritmi crittografici progettati per proteggere le informazioni digitali dagli attacchi sia dei computer convenzionali sia dei futuri computer quantistici su larga scala. Comprende meccanismi di incapsulamento delle chiavi per stabilire chiavi segrete condivise e schemi di firma digitale per autenticare i dati e i firmatari. Il National Institute of Standards and Technology (NIST) degli Stati Uniti ha finalizzato i suoi primi tre standard PQC, FIPS 203, FIPS 204 e FIPS 205, il 13 agosto 2024.

**Noto anche come:** PQC, Crittografia resistente agli attacchi quantistici

## Fatti chiave

- **Primi standard del NIST:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **Rapporto del NIST sulla transizione:** NIST IR 8547 (2026-10-27) [2]
- **Indicazioni del NIST di dicembre 2026:** Revisione del calendario di dismissione con priorità ai sistemi ad alto rischio (al 2026-12-03) [3]
- **Obiettivo di OpenAI e Anthropic:** Primo semestre del 2027 (prima per i sistemi critici) (al 2026-12-05) [6]
- **Funzioni principali:** Incapsulamento delle chiavi e firme digitali [1]

## Dati essenziali

- **Sigla:** PQC [1]
- **Categoria:** Crittografia a chiave pubblica [1]
- **Ente di standardizzazione:** National Institute of Standards and Technology (NIST) [1]
- **Incapsulamento delle chiavi:** FIPS 203 (ML-KEM) [1]
- **Firma basata su reticoli:** FIPS 204 (ML-DSA) [1]
- **Firma basata su funzioni di hash:** FIPS 205 (SLH-DSA) [1]
- **Linee guida per la transizione:** NIST IR 8547 (ottobre 2026) [2]
- **Modello di minaccia:** Attacchi classici, attacchi assistiti dall'IA e futuri attacchi quantistici [3]

## Panoramica della crittografia post-quantistica e modello di minaccia

La crittografia post-quantistica (PQC) affronta il rischio che futuri computer quantistici su larga scala o metodi crittoanalitici avanzati possano compromettere sistemi a chiave pubblica ampiamente utilizzati, come RSA e la crittografia a curve ellittiche.[1][10] La migrazione alla PQC comporta la sostituzione sistematica dei meccanismi tradizionali di scambio delle chiavi e di firma digitale nelle reti, nei processi di firma del software e nelle infrastrutture.[1][2]

Le agenzie per la sicurezza richiamano inoltre l'attenzione sulla minaccia detta «raccogliere oggi, decifrare domani» (*Harvest Now, Decrypt Later*), in cui gli aggressori raccolgono oggi dati cifrati per decifrarli quando saranno disponibili risorse di calcolo più potenti o metodi matematici più efficaci.[9] Il NIST coordina un'iniziativa internazionale di standardizzazione con l'industria, il mondo accademico e i governi per sostituire, nei prodotti e nei protocolli, gli algoritmi vulnerabili agli attacchi quantistici.[1]

## Standard del NIST per la crittografia post-quantistica

Il 13 agosto 2024 il NIST ha pubblicato i suoi primi tre standard federali definitivi per l'elaborazione delle informazioni (Federal Information Processing Standards, FIPS) dedicati alla crittografia post-quantistica: FIPS 203 (ML-KEM, un meccanismo di incapsulamento delle chiavi basato su reticoli modulari per stabilire segreti condivisi), FIPS 204 (ML-DSA, uno standard di firma digitale basato su reticoli modulari) e FIPS 205 (SLH-DSA, uno standard di firma digitale senza stato basato su funzioni di hash).[1]

Nell'ottobre 2026 il NIST ha pubblicato il rapporto finale NIST IR 8547 (*Transition to Post-Quantum Cryptography Standards*) per guidare le organizzazioni nel passaggio dagli algoritmi vulnerabili agli attacchi quantistici agli standard PQC.[2] Il 3 dicembre 2026, dopo aver valutato le ricerche recenti, il NIST ha ribadito la fiducia nella sicurezza dei propri standard PQC definitivi. Ha inoltre annunciato che sta riesaminando gli standard vulnerabili agli attacchi quantistici e che pubblicherà un calendario aggiornato per accelerarne la dismissione, con priorità ai sistemi ad alto rischio e a quelli critici.[3]

## Indicazioni del governo statunitense e dichiarazioni del settore nel dicembre 2026

Il 2 dicembre 2026 la Casa Bianca ha pubblicato una dichiarazione congiunta sui recenti progressi nelle capacità crittografiche e di cibersicurezza. Gli organismi statunitensi per la sicurezza (NSA, ONCD e CISA) hanno valutato che i recenti progressi dell'IA non costituiscono una minaccia immediata e diffusa per la crittografia in uso. La NSA ha comunque sollecitato un passaggio più rapido alla PQC.[4][8][9][10] Lo stesso giorno, nove grandi aziende tecnologiche (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI e Oracle) hanno diffuso una dichiarazione congiunta a sostegno delle indicazioni del governo statunitense per accelerare la migrazione agli standard PQC del NIST.[5]

Il 5 dicembre 2026 OpenAI e Anthropic hanno pubblicato la stessa dichiarazione congiunta, nella quale hanno reso noto che, durante i test di modelli non ancora rilasciati, i due gruppi di ricerca avevano individuato in modo indipendente debolezze matematiche preesistenti in alcuni sistemi crittografici a protezione di Internet. Le avevano segnalate tempestivamente al governo statunitense, che aveva fatto riferimento a quei risultati il 2 dicembre.[6][7] Secondo la valutazione di entrambe le aziende, i risultati non riguardano gli standard PQC del NIST, non sono collegati ai recenti studi di Anthropic sulla crittografia basata su reticoli e non costituiscono una minaccia immediata per il pubblico.[6][7] Entrambi i laboratori hanno annunciato di aver anticipato al primo semestre del 2027 la migrazione dei propri sistemi, inizialmente prevista a distanza di diversi anni. Per i sistemi critici il completamento è previsto prima. I laboratori hanno limitato l'accesso ai risultati e tenuto riservati i metodi di attacco e la cronologia delle scoperte.[6][7][8]

## Dettagli tecnici ancora da confermare al 6 dicembre 2026

Al 6 dicembre 2026, né le agenzie statunitensi né OpenAI e Anthropic avevano reso noti gli specifici algoritmi crittografici tradizionali interessati dalle debolezze matematiche segnalate, le date esatte delle scoperte o i metodi alla base dei risultati.[6][7][8] La valutazione secondo cui i risultati non incidono sugli standard PQC del NIST e non costituiscono una minaccia immediata per il pubblico si basa sulle dichiarazioni dei laboratori e delle agenzie coinvolti. Il completamento effettivo della migrazione dei singoli sistemi nelle varie organizzazioni resta da confermare.[3][6]

## Domande frequenti

### Che cos'è la crittografia post-quantistica?

La crittografia post-quantistica (PQC) è un insieme di algoritmi a chiave pubblica progettati per proteggere lo scambio delle chiavi e le firme digitali dagli attacchi sia dei computer convenzionali sia dei futuri computer quantistici su larga scala. [1][9]

### Quali standard di crittografia post-quantistica ha finalizzato il NIST?

Il 13 agosto 2024 il NIST ha finalizzato FIPS 203 (ML-KEM per l'incapsulamento delle chiavi), FIPS 204 (ML-DSA per le firme digitali basate su reticoli modulari) e FIPS 205 (SLH-DSA per le firme digitali senza stato basate su funzioni di hash). [1]

### Che cosa hanno annunciato OpenAI e Anthropic il 5 dicembre 2026?

In una dichiarazione congiunta hanno riferito che, durante i test di modelli non ancora rilasciati, i rispettivi gruppi hanno individuato in modo indipendente debolezze matematiche preesistenti in alcuni sistemi crittografici usati su Internet e le hanno segnalate al governo statunitense. Secondo la loro valutazione, i risultati non incidono sugli standard PQC del NIST e non costituiscono una minaccia immediata per il pubblico. Le due aziende hanno inoltre anticipato al primo semestre del 2027 l'obiettivo della propria migrazione alla PQC. [6][7]

### Come ha risposto il NIST ai rapporti di ricerca sulla crittografia del dicembre 2026?

Il 3 dicembre 2026 il NIST ha ribadito la fiducia nei propri standard PQC, ha invitato le organizzazioni a dare priorità ai sistemi ad alto rischio e a quelli critici e ha annunciato che avrebbe presto pubblicato un calendario aggiornato per accelerare la dismissione degli algoritmi vulnerabili agli attacchi quantistici. [3]

## Frasi citabili

- Il 13 agosto 2024 il NIST ha pubblicato i suoi primi tre standard definitivi di crittografia post-quantistica: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA). [1]
- Nell'ottobre 2026 il NIST ha pubblicato il rapporto finale NIST IR 8547, che descrive nel dettaglio la transizione agli standard di crittografia post-quantistica. [2]
- Il 3 dicembre 2026 il NIST ha ribadito la fiducia nei propri standard PQC e ha annunciato che intende aggiornare il calendario per accelerare la dismissione degli standard vulnerabili agli attacchi quantistici. [3]
- Il 2 dicembre 2026 nove aziende tecnologiche (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI e Oracle) hanno sostenuto le indicazioni del governo statunitense per accelerare la migrazione agli standard PQC del NIST. [5]
- Il 5 dicembre 2026 OpenAI e Anthropic hanno annunciato congiuntamente di aver anticipato al primo semestre del 2027 la propria migrazione alla PQC, con il completamento anticipato per i sistemi critici. [6][7]

## Cronologia

- 2024-08-13: Il NIST finalizza i suoi primi tre standard PQC: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA). [1]
- 2026-10-27: Il NIST pubblica il rapporto finale IR 8547 sulla transizione agli standard di crittografia post-quantistica. [2]
- 2026-12-02: La Casa Bianca diffonde una dichiarazione congiunta sui progressi della crittografia e nove aziende tecnologiche sostengono una migrazione più rapida agli standard PQC del NIST. [4][5]
- 2026-12-03: Il NIST ribadisce la fiducia nei propri standard PQC e annuncia che pubblicherà un calendario aggiornato per accelerare la dismissione degli standard vulnerabili. [3]
- 2026-12-05: OpenAI e Anthropic rendono nota la scoperta indipendente di debolezze matematiche durante i test di modelli non ancora rilasciati e anticipano al primo semestre del 2027 l'obiettivo della propria migrazione alla PQC. [6][7][8]

## Fonti

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). pubblicato 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (verificato 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). pubblicato 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (verificato 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). pubblicato 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (verificato 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. pubblicato 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (verificato 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. pubblicato 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (verificato 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. pubblicato 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (verificato 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. pubblicato 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (verificato 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. pubblicato 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (verificato 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. pubblicato 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (verificato 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. pubblicato 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (verificato 2026-12-06; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Crittografia post-quantistica." Versione 4ee50729, 2026-12-06. https://mimirwiki.com/it/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/it/wiki/post-quantum-cryptography](https://mimirwiki.com/it/wiki/post-quantum-cryptography)
