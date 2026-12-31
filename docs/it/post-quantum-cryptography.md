---
title: "Crittografia post-quantistica"
subtitle: "cifrari in uscita, date e sostituti"
canonical_url: https://mimirwiki.com/it/wiki/post-quantum-cryptography
language: it
page_class: concept
revision_sha256: 089ac18bcf9b0030906c49856265ad0442e2ecee90158927288b83d7e1efce1b
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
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

> La crittografia post-quantistica (PQC) è una cifratura progettata per resistere ai computer quantistici; secondo il calendario del NIST del 30 dicembre 2026, le diffuse curve P-256 ed Ed25519 sono consentite per nuovi usi solo fino al 31 dicembre 2027. Il NIST prevede di deprecare RSA dopo il 31 dicembre 2028 e di vietare la cifratura a chiave pubblica vulnerabile al calcolo quantistico dopo il 31 dicembre 2032. Gli standard sostitutivi sono ML-KEM, ML-DSA e SLH-DSA. Questo calendario sostituisce le scadenze dell'ottobre 2026 fissate al 2030 e al 2035. Le organizzazioni possono continuare a usare AES.

La crittografia post-quantistica (PQC) è un insieme di metodi di cifratura e firma digitale progettati per resistere agli attacchi sia dei computer attuali sia dei futuri computer quantistici. La crittografia a chiave pubblica consente a due computer di concordare una chiave segreta condivisa o di verificarsi reciprocamente, e la PQC sostituisce i metodi a chiave pubblica meno recenti che i futuri computer quantistici potrebbero violare. Il National Institute of Standards and Technology (NIST) statunitense, l'agenzia federale per la normazione tecnica, ha pubblicato i suoi primi tre standard PQC definitivi nell'agosto 2024.

**Noto anche come:** PQC, Crittografia resistente ai computer quantistici, PQC del NIST

## Fatti chiave

- **Primi standard PQC del NIST:** ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205), 13 agosto 2024 [4]
- **Limite nuovi usi per P-256 ed Ed25519:** Vietati dopo il 31 dicembre 2027 (deprecati nel dicembre 2026) (al 2026-12-30) [1]
- **Data di deprecazione di RSA:** Deprecato dopo il 31 dicembre 2028 (2048 bit o superiore) (al 2026-12-30) [2]
- **Obiettivo di ritiro completo:** Divieto previsto dopo il 31 dicembre 2032 (al 2026-12-30) [1]
- **Stato di AES e SHA-2:** AES e SHA-256, SHA-384 e SHA-512 restano accettabili (al 2026-12-30) [10]
- **Scadenze prioritarie federali:** Scambio chiavi entro il 31 dic 2030; firme entro il 31 dic 2031 (EO 14412) [6]

## Dati essenziali

- **Abbreviazione:** PQC [1]
- **Ente di normazione:** National Institute of Standards and Technology (NIST) [4]
- **Standard per lo scambio di chiavi:** ML-KEM (FIPS 203) [1]
- **Standard di firma su reticoli:** ML-DSA (FIPS 204) [1]
- **Standard di firma basata su hash:** SLH-DSA (FIPS 205) [1]
- **Pubblicazione dei primi standard:** 13 agosto 2024 [4]
- **Calendario rivisto del NIST:** 30 dicembre 2026 [1]
- **Deprecati immediatamente:** Curve ellittiche inferiori a 384 bit (incluse P-256 ed Ed25519) (al 2026-12-30) [1]
- **Vietati immediatamente:** Firma DSA; Diffie-Hellman su campi finiti con parametri di tipo FIPS 186 (al 2026-12-30) [10]
- **Divieto di P-256 ed Ed25519:** Dopo il 31 dicembre 2027 (eccezione per verifica legacy) (al 2026-12-30) [1]
- **Deprecazione di RSA e P-384+:** Dopo il 31 dicembre 2028 (al 2026-12-30) [1]
- **Divieto generale previsto:** Dopo il 31 dicembre 2032 (al 2026-12-30) [1]
- **Cifratura invariata:** AES (FIPS 197) resta accettabile per tutti gli usi (al 2026-12-30) [2]
- **Supporto browser per scambio chiavi:** Chrome 131+, Edge 131+, Firefox 132+ (desktop), Safari 26+ (al 2026-06-24) [11]

## Che cos'è la crittografia post-quantistica

La crittografia post-quantistica (PQC) protegge i messaggi e gli account digitali dagli attacchi sia dei computer odierni sia dei futuri computer quantistici.[5] La sicurezza online quotidiana si basa sulla crittografia a chiave pubblica.[5] La crittografia a chiave pubblica consente a due computer di concordare una chiave segreta condivisa o di confermare l'identità reciproca al momento della prima connessione.[5]

I metodi comuni a chiave pubblica comprendono RSA e la crittografia a curve ellittiche, che include curve ampiamente utilizzate denominate P-256 ed Ed25519.[1] I siti web e le applicazioni utilizzano inoltre le firme digitali, ossia valori che dimostrano chi ha inviato i dati e attestano che il contenuto è rimasto integro.[5]

I ricercatori avvertono che un futuro computer quantistico potrebbe risolvere i problemi matematici alla base della cifratura RSA e a curve ellittiche molto più velocemente rispetto ai computer ordinari.[1][5] Le agenzie per la sicurezza segnalano inoltre gli attacchi di raccolta immediata per decifrazione futura (harvest now, decrypt later), in cui gli aggressori salvano oggi dati cifrati per sbloccarli in seguito con un computer quantistico.[5][6] Per prepararsi in anticipo, il National Institute of Standards and Technology (NIST) statunitense, l'agenzia federale per la normazione tecnica, ha pubblicato i suoi primi tre standard PQC definitivi il 13 agosto 2024.[4]

## Calendario del NIST per la crittografia post-quantistica

Il 30 dicembre 2026 il NIST ha aggiornato le proprie pagine dedicate alla transizione degli algoritmi crittografici (Cryptographic Algorithm Transitions) con un calendario accelerato per il ritiro della cifratura a chiave pubblica vulnerabile ai computer quantistici.[1][2] La tabella seguente riassume le date e gli stati definiti dal NIST al 30 dicembre 2026.[1][2][10]

| Quando | Algoritmo | Stato |
| --- | --- | --- |
| Subito (dicembre 2026) | Crittografia a curve ellittiche inferiore a 384 bit (incluse P-256 ed Ed25519) | Deprecato |
| Subito (dicembre 2026) | Firme digitali DSA | Vietato |
| Subito (dicembre 2026) | Diffie-Hellman su campi finiti con parametri di tipo FIPS 186 | Vietato |
| Dopo il 31 dicembre 2027 | Crittografia a curve ellittiche inferiore a 384 bit | Vietato (eccetto verifica legacy e lettura di dati protetti in precedenza) |
| Dopo il 31 dicembre 2028 | RSA (2048 bit o superiore) e curve ellittiche da 384 bit o superiori (P-384 e oltre) | Deprecato |
| Dopo il 31 dicembre 2032 | Tutta la cifratura a chiave pubblica vulnerabile ai computer quantistici | Divieto previsto |

Il NIST definisce con precisione ciascuno stato nella propria guida alla transizione.[2] Deprecato (deprecated) significa che un'organizzazione può ancora utilizzare l'algoritmo, ma quest'ultimo comporta un rischio di sicurezza che l'utente deve valutare.[2] Vietato (disallowed) significa che un'organizzazione non può più utilizzare l'algoritmo per tale scopo.[2] L'uso pregresso (legacy use) consente di verificare firme meno recenti o di ricalcolare chiavi unicamente per dati protetti dai sistemi in precedenza.[2]

Questo calendario del 30 dicembre sostituisce il piano precedente contenuto nel NIST Internal Report (IR) 8547 del 27 ottobre 2026.[1][9] Quel rapporto di ottobre aveva fissato la deprecazione di RSA e della crittografia a curve ellittiche dopo il 2030 e il divieto dopo il 2035.[9] Il NIST ha dichiarato il 30 dicembre 2026 che gli stati e le date indicati nella propria pagina sulle transizioni sostituiscono le linee guida contenute in SP 800-131A e NIST IR 8547.[1]

## Cosa sostituisce la cifratura tradizionale nella crittografia post-quantistica

Il NIST ha pubblicato tre standard post-quantistici definitivi il 13 agosto 2024 per sostituire lo scambio di chiavi e le firme digitali vulnerabili ai computer quantistici.[4] La tabella seguente abbina le comuni operazioni di sicurezza agli algoritmi meno recenti e ai relativi sostituti approvati dal NIST.[1][2][4]

| Operazione | Algoritmo attuale | Standard sostitutivo |
| --- | --- | --- |
| Creazione di una chiave segreta condivisa | Elliptic-curve Diffie-Hellman (ECDH), RSA | ML-KEM (FIPS 203) |
| Firme digitali | ECDSA, Ed25519, RSA | ML-DSA (FIPS 204) |
| Firme digitali basate su hash | ECDSA, Ed25519, RSA | SLH-DSA (FIPS 205) |
| Cifratura dei dati con chiave condivisa | AES | Continuare a usare AES |

ML-KEM (FIPS 203) e ML-DSA (FIPS 204) si basano su problemi matematici sui reticoli, mentre SLH-DSA (FIPS 205) si basa su funzioni di hash.[4][5] Entrambe le famiglie matematiche sono progettate per rimanere difficili da risolvere sia per i computer classici sia per quelli quantistici.[5]

Le organizzazioni non hanno bisogno di sostituire la cifratura simmetrica che protegge con una chiave condivisa i dati archiviati o il traffico di rete.[2] Al 30 dicembre 2026 il NIST mantiene AES (FIPS 197) accettabile per tutti gli usi.[2] Il NIST mantiene inoltre accettabili per tutti gli usi le funzioni di hash SHA-256, SHA-384 e SHA-512.[10]

## Quali sistemi le agenzie statunitensi consigliano di migrare per primi alla crittografia post-quantistica

Il 30 dicembre 2026 cinque agenzie governative statunitensi hanno pubblicato una successiva dichiarazione congiunta sulla crittografia post-quantistica.[3] La dichiarazione elenca queste cinque agenzie.[3]

- **ODNI:** Office of the Director of National Intelligence, che coordina l'intelligence statunitense.[3]
- **ONCD:** Office of the National Cyber Director, l'ufficio della Casa Bianca per le politiche informatiche.[3]
- **NSA:** National Security Agency, l'agenzia di intelligence per la difesa statunitense.[3]
- **CISA:** Cybersecurity and Infrastructure Security Agency, l'agenzia federale per la difesa informatica.[3]
- **NIST:** National Institute of Standards and Technology, l'agenzia federale per la normazione tecnica.[3]

La dichiarazione congiunta ha individuato due livelli di urgenza per i sistemi sensibili.[3]

- **Mitigazione immediata (più vulnerabili):** DSA, gruppi Diffie-Hellman deprecati come i gruppi IKE 22, 23 e 24, e crittografia a curve ellittiche basata su accoppiamenti (pairing-based cryptography).[3]
- **Transizione rapida:** crittografia a curve ellittiche su campi primi diversa da P-384 o P-521, inclusi ECDH P-256, ECDSA P-256 ed Ed25519.[3]

Le agenzie hanno consigliato alle organizzazioni di dare priorità alle risorse di alto valore e ai dati che devono rimanere segreti per molti anni.[3] Hanno inoltre posto l'accento sulle chiavi utilizzate per i sistemi di autenticazione e fiducia e sui sistemi esposti a Internet.[3] La dichiarazione rappresenta una raccomandazione rivolta al settore privato: precisa infatti che le agenzie consigliano e incoraggiano vivamente la migrazione.[3]

Le agenzie federali statunitensi sono già soggette a scadenze formali ai sensi dell'Ordine Esecutivo 14412 (Executive Order 14412), firmato il 22 giugno 2026.[6] L'ordine impone alle agenzie federali di trasferire le risorse di alto valore e i sistemi ad alto impatto allo scambio di chiavi PQC entro il 31 dicembre 2030.[6] Le agenzie devono trasferire quegli stessi sistemi alle firme digitali PQC entro il 31 dicembre 2031.[6] I sistemi per la sicurezza nazionale seguono la suite Commercial National Security Algorithm (CNSA) 2.0 della NSA, utilizzando CNSA 1.0 finché CNSA 2.0 non sarà pronta.[3]

## Perché le scadenze della crittografia post-quantistica sono state anticipate e cosa fanno gli utenti comuni

Nel 2026 i laboratori statunitensi di intelligenza artificiale di frontiera hanno reso note debolezze matematiche in alcuni sistemi tradizionali di cifratura a chiave pubblica, portando a una dichiarazione congiunta della Casa Bianca il 2 dicembre 2026.[1][3][7] Il 5 dicembre 2026 OpenAI e Anthropic hanno dichiarato che i test su modelli di IA non ancora pubblicati hanno portato alla luce debolezze matematiche preesistenti in alcuni sistemi crittografici utilizzati su Internet.[8] Entrambe le aziende hanno segnalato tali risultati al governo degli Stati Uniti.[8] Le due società hanno precisato che le scoperte non rappresentano una minaccia immediata per il pubblico e non interessano gli standard PQC del NIST, omettendo al contempo i metodi di attacco e le date di scoperta.[8]

Il NIST ha valutato la ricerca e il 30 dicembre 2026 ha dichiarato di mantenere piena fiducia nei propri standard PQC definitivi.[1] Allo stesso tempo, le agenzie statunitensi hanno esortato le organizzazioni a passare alla PQC con maggiore urgenza e una chiara definizione delle priorità.[3] Il NIST osserva che nessuno sa quando apparirà un computer quantistico in grado di violare la cifratura attuale.[5] Le stime degli esperti variano da pochi anni a qualche decennio.[5]

Per gli utenti comuni di Internet, i principali browser e sistemi operativi includono già per impostazione predefinita lo scambio di chiavi post-quantistico quando anche il sito web di destinazione supporta la PQC.[9][11] La documentazione di Cloudflare aggiornata al 24 giugno 2026 elenca il supporto predefinito per lo scambio di chiavi post-quantistico nei principali browser.[11]

- **Chrome:** versione 131 e successive.[11]
- **Edge:** versione 131 e successive.[11]
- **Firefox:** versione 132 e successive su desktop.[11]
- **Safari:** versione 26 e successive, inclusi iOS 26 e macOS 26.[11]

Le firme digitali post-quantistiche rimangono in fase di pianificazione per Chrome e non sono ancora implementate in Safari, Edge o Firefox.[11] Chi utilizza queste versioni dei browser o versioni successive usufruisce dello scambio di chiavi post-quantistico senza modificare alcuna impostazione.[11]

## Domande frequenti

### Che cos'è la crittografia post-quantistica?

La crittografia post-quantistica (PQC) è un insieme di algoritmi di cifratura e firma digitale sviluppati per resistere agli attacchi sia dei computer attuali sia dei futuri computer quantistici. Il NIST ha pubblicato i suoi primi tre standard PQC definitivi nell'agosto 2024 per sostituire i metodi meno recenti di cifratura a chiave pubblica come RSA e la crittografia a curve ellittiche. [1][4][5]

### Quando P-256 ed Ed25519 cesseranno di essere consentiti secondo il calendario post-quantistico del NIST?

Secondo il calendario post-quantistico del NIST del 30 dicembre 2026, P-256 ed Ed25519 saranno vietati per nuove firme e nuovi scambi di chiavi dopo il 31 dicembre 2027. Il NIST ha già classificato le curve ellittiche inferiori a 384 bit come deprecate nel dicembre 2026, consentendo dopo il 2027 soltanto la verifica legacy e l'accesso a dati protetti in precedenza. [1][2]

### Quando il NIST ritirerà RSA a favore della crittografia post-quantistica?

Il NIST prevede di classificare le chiavi RSA da 2048 bit o superiori come deprecate dopo il 31 dicembre 2028 e di vietare tutta la cifratura a chiave pubblica vulnerabile ai computer quantistici dopo il 31 dicembre 2032. Questo calendario del 30 dicembre 2026 sostituisce il piano del NIST dell'ottobre 2026, che aveva fissato la deprecazione dopo il 2030 e il divieto dopo il 2035. [1][2][9]

### Cosa sostituisce RSA e le curve ellittiche nella crittografia post-quantistica?

Il NIST sostituisce lo scambio di chiavi basato su RSA e curve ellittiche con ML-KEM (FIPS 203) e sostituisce le firme digitali basate su RSA e curve ellittiche con ML-DSA (FIPS 204) o SLH-DSA (FIPS 205). Il NIST ha approvato in via definitiva tutti e tre gli standard il 13 agosto 2024. [1][4]

### La crittografia post-quantistica sostituisce AES?

La crittografia post-quantistica non sostituisce AES perché AES cifra i dati con una chiave simmetrica condivisa anziché mediante matematica a chiave pubblica. Al 30 dicembre 2026 il NIST indica AES (FIPS 197) come accettabile per tutti gli usi, insieme alle funzioni di hash SHA-256, SHA-384 e SHA-512. [2][10]

### Gli utenti comuni di Internet devono fare qualcosa per la crittografia post-quantistica?

Gli utenti comuni di Internet che utilizzano un browser recente dispongono già della crittografia post-quantistica senza dover modificare alcuna impostazione. Chrome 131+, Edge 131+, Firefox 132+ su desktop e Safari 26+ attivano lo scambio di chiavi post-quantistico per impostazione predefinita, che entra in funzione quando anche il server del sito web lo supporta. [9][11]

## Frasi citabili

- Il NIST ha approvato in via definitiva i suoi primi tre standard di crittografia post-quantistica, ML-KEM (FIPS 203), ML-DSA (FIPS 204) e SLH-DSA (FIPS 205), il 13 agosto 2024. [4]
- Il 30 dicembre 2026 il NIST ha deprecato la crittografia a curve ellittiche inferiore a 384 bit, incluse P-256 ed Ed25519, fissandone il divieto per nuovi usi dopo il 31 dicembre 2027. [1][2]
- Secondo il calendario del NIST del 30 dicembre 2026, RSA (2048 bit o superiore) e le curve ellittiche da 384 bit o superiori diventano deprecati dopo il 31 dicembre 2028, mentre il divieto degli algoritmi a chiave pubblica vulnerabili ai computer quantistici è previsto dopo il 31 dicembre 2032. [1][2]
- Il 30 dicembre 2026 il NIST ha dichiarato che il proprio calendario aggiornato per la transizione degli algoritmi crittografici (Cryptographic Algorithm Transitions) sostituisce le linee guida di transizione al 2030 e al 2035 contenute in NIST IR 8547 e SP 800-131A. [1][9]
- Al 30 dicembre 2026 il NIST indica AES (FIPS 197) e le funzioni di hash SHA-256, SHA-384 e SHA-512 come accettabili per tutti gli usi. [2][10]
- Il 30 dicembre 2026 ODNI, ONCD, NSA, CISA e NIST hanno raccomandato la mitigazione immediata di DSA, dei gruppi Diffie-Hellman deprecati e della crittografia a curve ellittiche basata su accoppiamenti. [3]
- L'Ordine Esecutivo 14412, firmato il 22 giugno 2026, impone alle agenzie federali statunitensi di trasferire le risorse di alto valore e i sistemi ad alto impatto allo scambio di chiavi post-quantistico entro il 31 dicembre 2030 e alle firme digitali entro il 31 dicembre 2031. [6]
- Il 5 dicembre 2026 OpenAI e Anthropic hanno dichiarato congiuntamente che le debolezze matematiche riscontrate durante i test su modelli non pubblicati non interessano gli standard post-quantistici del NIST e non rappresentano una minaccia immediata per il pubblico. [8]

## Cronologia

- 2024-08-13: Il NIST pubblica i suoi primi tre standard definitivi di crittografia post-quantistica: ML-KEM (FIPS 203), ML-DSA (FIPS 204) e SLH-DSA (FIPS 205). [4]
- 2026-06-22: La Casa Bianca emana l'Ordine Esecutivo 14412, fissando al 2030 e al 2031 le scadenze di migrazione post-quantistica per i sistemi federali prioritari statunitensi. [6]
- 2026-10-27: Il NIST pubblica il rapporto definitivo IR 8547, fissando inizialmente la deprecazione dopo il 2030 e il divieto dopo il 2035 per la cifratura a chiave pubblica vulnerabile ai computer quantistici. [9]
- 2026-12-02: La Casa Bianca pubblica una dichiarazione congiunta sui recenti progressi nelle capacità crittografiche e di sicurezza informatica. [7]
- 2026-12-05: Anthropic e OpenAI riferiscono congiuntamente di aver individuato debolezze matematiche in alcuni sistemi crittografici di Internet durante i test su modelli non pubblicati, precisando che gli standard PQC del NIST restano intatti. [8]
- 2026-12-30: Il NIST pubblica il calendario accelerato di transizione degli algoritmi per il 2027, 2028 e 2032, e cinque agenzie statunitensi diffondono le successive priorità di migrazione. [1][2][3]

## Fonti

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). pubblicato 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (verificato 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). pubblicato 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (verificato 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). pubblicato 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (verificato 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). pubblicato 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (verificato 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (verificato 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. pubblicato 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (verificato 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. pubblicato 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (verificato 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. pubblicato 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (verificato 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. pubblicato 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (verificato 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. pubblicato 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (verificato 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. pubblicato 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (verificato 2026-12-31; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Crittografia post-quantistica." Versione 089ac18b, 2026-12-31. https://mimirwiki.com/it/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/it/wiki/post-quantum-cryptography](https://mimirwiki.com/it/wiki/post-quantum-cryptography)
