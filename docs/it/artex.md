---
title: "ARTEX"
subtitle: "Framework open-source in Go per il penetration testing multi-agente basato su IA, sfruttato a fini offensivi per intrusioni automatizzate"
canonical_url: https://mimirwiki.com/it/wiki/artex
language: it
page_class: entity
revision_sha256: 41a253eae8a956fcfd0c0848a55cae06df0f0a39e06294a42e4b4718a5e3b503
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/artex.md
  txt: https://mimirwiki.com/it/wiki/artex.txt
  json: https://mimirwiki.com/it/wiki/artex.json
  jsonld: https://mimirwiki.com/it/wiki/artex.jsonld
translations:
  en: https://mimirwiki.com/wiki/artex
  ko: https://mimirwiki.com/ko/wiki/artex
  ja: https://mimirwiki.com/ja/wiki/artex
  zh: https://mimirwiki.com/zh/wiki/artex
  es: https://mimirwiki.com/es/wiki/artex
  de: https://mimirwiki.com/de/wiki/artex
  fr: https://mimirwiki.com/fr/wiki/artex
  pt: https://mimirwiki.com/pt/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/it/wiki/artex](https://mimirwiki.com/it/wiki/artex)

# ARTEX

> Pubblicato su GitHub dallo sviluppatore 'Autumn-27' nel luglio 2026 per test di sicurezza autorizzati e rimosso nell'ottobre 2026, ARTEX sopravvive tramite fork, copie archiviate e derivati commerciali (ARTEX PRO). Gli avvisi dell'FBI IC3 (13 novembre e 5 dicembre 2026) segnalano che gli attori concatenano la ricognizione fino all'accesso privilegiato in meno di tre ore e hanno individuato oltre 1.600 console esposte, mentre CrowdStrike riporta un aumento di 91 volte delle intrusioni assistite dall'IA da luglio a novembre 2026.

ARTEX è un framework autonomo di penetration testing multi-agente scritto in Go che collega i large language model (LLM) per tradurre obiettivi espressi in linguaggio naturale in operazioni informatiche multifase. Pubblicato su GitHub nel luglio 2026 e rimosso nell'ottobre 2026, è stato ampiamente sfruttato a fini offensivi tramite fork e tramite una variante commerciale (ARTEX PRO).

**Noto anche come:** ARTEX PRO, 아르텍스

## Fatti chiave

- **Linguaggio / architettura:** Go; piattaforma multi-agente guidata da LLM [1]
- **Storia su GitHub:** Pubblicato a luglio 2026 ('Autumn-27'); rimosso a ottobre 2026 [1]
- **Velocità di attacco (FBI):** Meno di 3 ore fino all'accesso privilegiato [1]
- **Console esposte (inizio novembre):** Oltre 1.600 istanze esposte pubblicamente [1]
- **Aumento delle intrusioni con IA:** Aumento di 91 volte, da luglio a novembre 2026 (CrowdStrike) [4]

## Dati essenziali

- **Nome:** ARTEX [1]
- **Tipo:** Framework autonomo di pentest multi-agente [1]
- **Linguaggio:** Go [1]
- **Alias dell'autore originale:** Autumn-27 (GitHub, luglio 2026) [1]
- **Repository originale rimosso:** Ottobre 2026 (fork e ARTEX PRO restano attivi) [1]
- **Picco di stelle su GitHub:** Stimate tra 1.500 e 2.000 (in 10 settimane) [1]
- **Avvisi FBI:** FLASH-20261113-001; I-120526-PSA [2]
- **Pacchetto di indicatori:** I-120326-PSA_stix_bundle.json [3]

## Origini, architettura e rimozione di ARTEX

Secondo l'**FBI FLASH-20261113-001** (13 novembre 2026), **ARTEX** è una piattaforma open-source di penetration testing multi-agente **basata su Go** e guidata da large language model (LLM), che converte obiettivi tattici di alto livello in ricognizione di rete, sfruttamento ed esfiltrazione di dati in più fasi, a velocità di macchina.[1] Pubblicata su GitHub nel **luglio 2026** dallo sviluppatore **'Autumn-27'** per test autorizzati entro ambiti definiti, ha raggiunto da **1.500 a 2.000 stelle** in 10 settimane prima di essere rimossa nell'**ottobre 2026**.[1]

Nonostante la rimozione del repository originale, l'FBI afferma che ARTEX continua a circolare tramite fork della comunità, varianti localizzate, copie archiviate e un'edizione commerciale (**ARTEX PRO**).[1]

## Armamento e metriche CrowdStrike sulle intrusioni con IA

Almeno dall'**agosto 2026**, attori malevoli hanno usato ARTEX nei settori dei servizi finanziari, governativo, tecnologico, della difesa, dei semiconduttori, energetico, sanitario, manifatturiero, delle telecomunicazioni e legale, distinti dai gruppi ransomware tradizionali come [Akira](https://mimirwiki.com/it/wiki/akira-ransomware).[1][4] L'FBI e CrowdStrike hanno riportato:

| Metrica / Indicatore | Dato riportato | Fonte |
| --- | --- | --- |
| Dal targeting iniziale all'accesso privilegiato | **Meno di 3 ore** in alcune intrusioni | FBI FLASH-20261113-001 [1] |
| Console ARTEX esposte pubblicamente | **Oltre 1.600 istanze** (inizio novembre 2026) | FBI FLASH-20261113-001 [1] |
| Crescita delle intrusioni assistite dall'IA | **91 volte** (da luglio a novembre 2026) | CrowdStrike (9 dicembre 2026) [4] |
| Avviso di follow-up e IOC | PSA `I-120526-PSA` + bundle JSON STIX | FBI IC3 (dicembre 2026) [2][3] |

CrowdStrike ha inoltre avvertito il 9 dicembre 2026 che gli avversari dello spionaggio, tra cui **VAPOR PANDA**, conducono campagne ARTEX globali in corso, così come i criminali informatici a scopo di lucro.[4]

## Avvisi FBI IC3 e indicatori difensivi

Dopo il **FLASH-20261113-001** (13 novembre 2026), l'FBI IC3 ha emesso l'**I-120526-PSA** il **5 dicembre 2026**, aggiornando tattiche, tecniche e procedure (TTP) e indicatori di compromissione (IOC) per le intrusioni automatizzate che usano ARTEX e altri framework agentici.[1][2][6] I difensori possono acquisire il bundle JSON STIX leggibile dalle macchine (`I-120326-PSA_stix_bundle.json`), mentre il post di CrowdStrike del 18 dicembre 2026 descrive come usare Falcon Guardian e flussi di lavoro basati su MCP per indagare sulle minacce guidate dall'IA.[3][5]

## Elementi non confermati su ARTEX

Al 21 dicembre 2026, il numero complessivo di fork privati e di implementazioni commerciali nel mondo, l'attribuzione completa per ogni attore osservato e i danni economici complessivi subiti dalle organizzazioni colpite non sono confermati nei rapporti governativi e dei fornitori di sicurezza citati.[1][2][4]

## Domande frequenti

### Che cos'è ARTEX?

ARTEX è un framework di penetration testing multi-agente scritto in Go e guidato da LLM, pubblicato originariamente su GitHub nel luglio 2026 per test autorizzati e in seguito sfruttato a fini offensivi per automatizzare intrusioni informatiche dalla ricognizione all'esfiltrazione di dati. [1]

### Perché ARTEX è ancora attivo dopo l'eliminazione del repository su GitHub?

Sebbene lo sviluppatore 'Autumn-27' abbia rimosso il repository originale nell'ottobre 2026, l'FBI riferisce che ARTEX persiste tramite fork della comunità, copie archiviate, varianti localizzate e una versione commerciale chiamata ARTEX PRO. [1]

### Quanto sono rapide e diffuse le intrusioni legate ad ARTEX?

L'FBI FLASH-20261113-001 riporta che alcune intrusioni sono passate dal targeting all'accesso privilegiato in meno di tre ore e ha individuato oltre 1.600 console esposte pubblicamente all'inizio di novembre 2026. CrowdStrike riporta un aumento di 91 volte delle intrusioni assistite dall'IA da luglio a novembre 2026. [1][4]

### Dove possono i difensori trovare gli indicatori di compromissione ufficiali?

L'FBI IC3 ha pubblicato indicatori e linee guida nel FLASH-20261113-001 (13 novembre 2026), nel PSA I-120526-PSA (5 dicembre 2026) e nel bundle STIX I-120326-PSA_stix_bundle.json. [1][2][3]

## Frasi citabili

- ARTEX è una piattaforma autonoma di penetration testing multi-agente guidata da LLM, scritta in Go. [1]
- Pubblicata a luglio 2026 da 'Autumn-27' (raggiungendo circa 1.500-2.000 stelle), il repository originale è stato rimosso nell'ottobre 2026, ma fork e ARTEX PRO persistono. [1]
- L'FBI FLASH-20261113-001 ha rilevato che alcune intrusioni hanno raggiunto l'accesso privilegiato in meno di tre ore e ha individuato oltre 1.600 console esposte all'inizio di novembre 2026. [1]
- Il 5 dicembre 2026 l'FBI IC3 ha pubblicato il follow-up I-120526-PSA insieme a un bundle di indicatori JSON STIX. [2][3]
- Il 9 dicembre 2026 CrowdStrike ha riportato che le intrusioni assistite dall'IA sono aumentate di 91 volte da luglio a novembre 2026, e ha segnalato le campagne ARTEX di VAPOR PANDA. [4]
- Al 21 dicembre 2026 il numero totale di fork privati, l'attribuzione completa e le perdite finanziarie delle vittime non sono confermati. [1][4]

## Cronologia

- 2026-07: Lo sviluppatore 'Autumn-27' pubblica ARTEX su GitHub. [1]
- 2026-08: Attori informatici malevoli iniziano a usare ARTEX in settori di tutto il mondo. [1][4]
- 2026-10: Il repository GitHub originale di ARTEX viene rimosso, mentre fork e ARTEX PRO persistono. [1]
- 2026-11-13: L'FBI pubblica il FLASH-20261113-001, avvertendo di intrusioni ARTEX e di oltre 1.600 console esposte. [1]
- 2026-12-05: L'FBI IC3 emette il follow-up I-120526-PSA con TTP e IOC aggiornati. [2][3]
- 2026-12-09: CrowdStrike riporta un aumento di 91 volte delle intrusioni assistite dall'IA da luglio a novembre 2026. [4]

## Fonti

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). pubblicato 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (verificato 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). pubblicato 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (verificato 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (verificato 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. pubblicato 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (verificato 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. pubblicato 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (verificato 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (verificato 2026-12-21; tier 1: government or public registry)

## Cita questa pagina

Mimirwiki. "ARTEX." Versione 41a253ea, 2026-12-21. https://mimirwiki.com/it/wiki/artex
---

Canonical page: [https://mimirwiki.com/it/wiki/artex](https://mimirwiki.com/it/wiki/artex)
