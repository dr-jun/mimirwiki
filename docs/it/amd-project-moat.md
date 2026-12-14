---
title: "AMD Project MOAT"
subtitle: "Iniziativa open source di AMD che utilizza agenti di programmazione per portare repository GPU CUDA su HIP e ROCm"
canonical_url: https://mimirwiki.com/it/wiki/amd-project-moat
language: it
page_class: entity
revision_sha256: 031b55a8a1f76bf583323571bda0b2317773ec8b8e2e2730f2de6440f537c680
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/it/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/it/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/it/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/it/wiki/amd-project-moat](https://mimirwiki.com/it/wiki/amd-project-moat)

# AMD Project MOAT

> In un post tecnico dell'11 dicembre 2026 con i risultati al 30 novembre 2026, AMD ha dichiarato che Project MOAT ha esaminato 587 repository candidati, ne ha adottati 179 nell'organizzazione GitHub AMD-Ecosystem, ha compilato e superato le suite di test su GPU AMD per 127 porting, ha aperto 119 pull request upstream e ne ha ottenute 38 unite o integrate nei progetti originali (tra cui FAISS di Meta e barney e cuBQL di NVIDIA).

AMD Project MOAT è un'iniziativa di porting software e un framework di strumenti open source (`AMD-Ecosystem/moat`) creato da AMD che orchestra agenti di programmazione per convertire repository software GPU CUDA open source verso lo stack HIP e ROCm di AMD.

**Noto anche come:** Project MOAT, AMD-Ecosystem/moat

## Fatti chiave

- **Sviluppatore:** AMD (ROCm / AMD-Ecosystem) [1]
- **Data di annuncio:** 11 dicembre 2026 (dati al 30 novembre) [1]
- **Repository adottati e portati:** 179 adottati; 127 superano i test su GPU [1]
- **PR upstream:** 119 aperte; 38 unite o integrate [1]
- **Stack software di destinazione:** HIP e AMD ROCm [2]

## Dati essenziali

- **Nome del progetto:** AMD Project MOAT [1]
- **Organizzazione:** AMD (AMD-Ecosystem) [1]
- **Stack di destinazione:** HIP / ROCm [2]
- **Agenti utilizzati:** Agenti di programmazione pronti all'uso (Claude Code, Codex) [1]
- **Porting testati su GPU:** 127 su 179 repository adottati (al 30 nov. 2026) [1]
- **PR unite upstream:** 38 su 119 aperte (al 30 nov. 2026) [1]

## Come Project MOAT utilizza HIP, HIPIFY e gli agenti di programmazione

AMD Project MOAT (`AMD-Ecosystem/moat`) è uno strumento di orchestrazione open source progettato per guidare agenti di programmazione commerciali come Claude Code o Codex registrando lo stato di porting di ciascun repository, in modo da poter riprendere il lavoro su macchine diverse.[1] Si basa su Heterogeneous-Compute Interface for Portability (HIP) di AMD, sugli strumenti di traduzione HIPIFY e sullo stack di programmazione ROCm, che consentono al codice GPU C++ scritto per CUDA di funzionare su GPU AMD oltre che su hardware NVIDIA.[2][3][4][5][6]

Oltre alla traduzione del codice, AMD ha segnalato di aver raccolto 93 schemi di errori di runtime (su oltre 330 voci) in una competenza IA aperta di AMD per guidare i futuri sviluppatori umani e gli agenti.[1]

## Distinzione tra completamento del porting, test hardware e integrazioni upstream

Il rapporto di AMD dell'11 dicembre 2026 (con dati al 30 novembre 2026) separa le diverse fasi del porting software su GPU anziché considerarle equivalenti.[1] Su 587 repository candidati valutati, AMD ha adottato e duplicato 179 progetti nell'organizzazione GitHub AMD-Ecosystem.[1]

Tra questi 179 progetti, 127 porting sono stati compilati e hanno superato le rispettive suite di test su GPU AMD (di cui 105 su entrambe le ampiezze di wavefront AMD e su Windows).[1] Successivamente, AMD ha aperto 119 pull request presso i manutentori originali, 38 delle quali risultavano unite o integrate alla data del rapporto, inclusi FAISS di Meta e barney e cuBQL di NVIDIA.[1]

## Consumo di token e scoperta di bug nei progetti upstream

AMD ha reso noto che la campagna di porting ha consumato circa 111 milioni di token di agenti e incontrato 1.992 compilazioni fallite durante le iterazioni automatizzate.[1] Il processo di test ha portato alla luce almeno 70 bug latenti nei progetti open source oggetto di porting, 45 segnalazioni aperte contro ROCm e le librerie GPU AMD, oltre a 8 bug del compilatore in LLVM.[1]

## Manutenzione a lungo termine e prestazioni dei carichi di lavoro non confermate

Al 14 dicembre 2026 restano non verificati la manutenzione a lungo termine dei porting integrati da parte dei proprietari esterni dei repository, l'esito di accettazione delle pull request ancora aperte e benchmark indipendenti di prestazioni e compatibilità per specifici carichi di lavoro su tutti i repository portati.[1]

## Domande frequenti

### Qual è la differenza tra porting adottato, superamento dei test GPU e integrazione upstream in Project MOAT?

L'adozione indica il fork di un repository in AMD-Ecosystem (179); il test hardware indica la compilazione e il superamento della suite di test su GPU AMD (127); l'integrazione upstream indica che i manutentori del progetto originale hanno accettato la pull request (38 su 119 aperte). [1]

### Verso quale stack software Project MOAT porta il codice CUDA?

Project MOAT converte i repository CUDA verso lo stack software HIP (Heterogeneous-Compute Interface for Portability) e ROCm di AMD, affiancando strumenti come HIPIFY. [2][3][4][5]

### Quali agenti di programmazione ha utilizzato AMD in Project MOAT?

AMD ha dichiarato che MOAT è uno strumento open source in AMD-Ecosystem/moat che guida agenti di programmazione standard come Claude Code o Codex registrando lo stato del progetto. [1]

### Quali bug sono emersi durante lo sforzo di porting di Project MOAT di AMD?

AMD ha riferito di aver individuato almeno 70 bug latenti nei progetti portati, aperto 45 segnalazioni contro ROCm e le librerie GPU AMD e identificato 8 bug nel compilatore LLVM. [1]

## Frasi citabili

- L'11 dicembre 2026, AMD ha riferito che Project MOAT ha esaminato 587 repository CUDA, ne ha adottati 179 in AMD-Ecosystem e ha raggiunto 127 porting capaci di superare le proprie suite di test su GPU AMD al 30 novembre 2026. [1]
- AMD ha aperto 119 pull request upstream tramite Project MOAT, di cui 38 unite o integrate al 30 novembre 2026, inclusi FAISS di Meta e barney e cuBQL di NVIDIA. [1]
- Project MOAT impiega strumenti di orchestrazione open source (AMD-Ecosystem/moat) per guidare agenti di programmazione come Claude Code o Codex nel porting di codice CUDA su AMD HIP e ROCm. [1][2][5]
- AMD ha dichiarato che Project MOAT ha utilizzato circa 111 milioni di token di agenti, registrato 1.992 compilazioni fallite e scoperto almeno 70 bug latenti nei progetti, 45 problemi su ROCm/librerie e 8 bug del compilatore LLVM. [1]

## Cronologia

- 2026-11-21: AMD pubblica la documentazione aggiornata della Guida alla programmazione ROCm per lo sviluppo GPU con HIP e ROCm. [6]
- 2026-11-30: Data di chiusura delle metriche di Project MOAT: 179 repository adottati, 127 test su GPU AMD superati, 119 PR upstream aperte, 38 unite. [1]
- 2026-12-11: AMD annuncia pubblicamente i risultati di Project MOAT sul blog ufficiale ROCm. [1]

## Fonti

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. pubblicato 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (verificato 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (verificato 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (verificato 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (verificato 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (verificato 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. pubblicato 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (verificato 2026-12-14; tier 3: official site)

## Cita questa pagina

Mimirwiki. "AMD Project MOAT." Versione 031b55a8, 2026-12-14. https://mimirwiki.com/it/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/it/wiki/amd-project-moat](https://mimirwiki.com/it/wiki/amd-project-moat)
