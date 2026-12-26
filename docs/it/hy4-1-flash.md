---
title: "Tencent Hy4.1 Flash"
subtitle: "Modello multimodale MoE open-weight da 220B con memoria Engram da 63,5B e contesto da 1M di Tencent Hunyuan"
canonical_url: https://mimirwiki.com/it/wiki/hy4-1-flash
language: it
page_class: entity
revision_sha256: 0f3878fe2df0291dac75fbe21f584cbb8eb7ad5ee300b2f66d88490bc3caba9a
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/it/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/it/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/it/wiki/hy4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hy4-1-flash
  ko: https://mimirwiki.com/ko/wiki/hy4-1-flash
  ja: https://mimirwiki.com/ja/wiki/hy4-1-flash
  zh: https://mimirwiki.com/zh/wiki/hy4-1-flash
  es: https://mimirwiki.com/es/wiki/hy4-1-flash
  de: https://mimirwiki.com/de/wiki/hy4-1-flash
  fr: https://mimirwiki.com/fr/wiki/hy4-1-flash
  pt: https://mimirwiki.com/pt/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/it/wiki/hy4-1-flash](https://mimirwiki.com/it/wiki/hy4-1-flash)

# Tencent Hy4.1 Flash

> Tencent Hy4.1 Flash (Hy4.1-flash) è un modello MoE multimodale open-weight rilasciato da Tencent Hunyuan il 24 dicembre 2026 per editing d'ufficio, sviluppo frontend e attività computer-use. Conta ~220B di parametri (backbone linguistico 155,5B, tabella Engram 63,5B, ViT 0,43B, drafter DFly2.1 0,85B) con ~12B attivi per token e finestra di contesto da 1.048.576 token (max output 65.536 su OpenRouter). Il listino API standard su OpenRouter è di $0,07 input, $0,281 output e $0,003 lettura cache per 1M di token. Tencent dichiara un tasso di successo del 74,9% su OSWorld 2.1 (+6,8 punti rispetto a Hy4 flash), non verificato in modo indipendente. Usa la Tencent Hy License 1.0 (non Apache-2.0): i servizi MaaS oltre 50M US$ di ricavi annui o 100M di MAU richiedono una licenza commerciale separata, salvo l'uso interno.

Tencent Hy4.1 Flash (tencent/Hy4.1-flash) è un modello di IA multimodale open-weight Mixture-of-Experts (MoE) rilasciato da Tencent Hunyuan il 24 dicembre 2026. Accetta input di testo e immagini per generare testo e conta circa 220 miliardi di parametri (inclusi 63,5B di parametri di memoria n-gram Engram), con circa 12B di parametri attivi per token e una finestra di contesto di 1M di token, distribuito con la licenza proprietaria Tencent Hy License, Version 1.0.

**Noto anche come:** Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash, 텐센트 Hy4.1 플래시

## Fatti chiave

- **Sviluppatore / Rilascio:** Tencent Hunyuan; 24 dicembre 2026 [7]
- **Architettura:** MoE da 220B (backbone 155,5B + Engram 63,5B + ViT 0,43B + DFly2.1 0,85B); ~12B attivi [5]
- **Contesto / Output max:** 1M di token (1.048.576); completamento max 65.536 (OpenRouter) [3]
- **Prezzo di listino API (OpenRouter):** $0,07 input / $0,281 output / $0,003 lettura cache per 1M di token (al 2026-12-26) [3]
- **Licenza:** Tencent Hy License 1.0 (MaaS >50M $ di ricavi o >100M MAU richiede licenza separata) [6]

## Dati essenziali

- **Nome del modello:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **Sviluppatore:** Tencent Hunyuan [4]
- **Data di rilascio:** 24 dicembre 2026 [3]
- **Modalità:** Input testo e immagini -> output testo [5]
- **Ripartizione parametri:** MoE 155,5B + Engram 63,5B + ViT 0,43B + DFly2.1 0,85B (~220B totali) [5]
- **Parametri attivi:** 11,3B testo + 0,43B visione (~12B/token; 16 su 512 instradati + 1 condiviso) [5]
- **Finestra di contesto:** 1.048.576 token (la guida vLLM testa 131.072 token) [1]
- **Prezzi di listino API:** $0,07 in / $0,281 out / $0,003 lettura cache per 1M di token [3]
- **Quantizzazione ufficiale:** BF16 e INT4 (tencent/Hy4.1-flash-INT4); build GGUF AngelSlim [8]
- **Licenza:** Tencent Hy License, Version 1.0 (personalizzata; non Apache-2.0) [6]

## Rilascio, modalità ed ecosistema di deployment

Tencent Hunyuan ha rilasciato **Tencent Hy4.1 Flash** (`tencent/Hy4.1-flash`) il **24 dicembre 2026**, aggiornando il precedente modello Hy4 flash per l'editing quotidiano di documenti d'ufficio, lo sviluppo frontend e le attività di utilizzo del computer (computer-use: navigazione web, compilazione di moduli e organizzazione di file).[3][5][7][10] Accetta nativamente input di testo e immagini, genera testo e consente di attivare o disattivare il ragionamento (reasoning) insieme alla chiamata di strumenti (tool calling) e agli output strutturati.[3][5]

Accanto ai pesi BF16 e INT4 ufficiali (`tencent/Hy4.1-flash-INT4`) su Hugging Face, Tencent e gli sviluppatori della community hanno pubblicato build GGUF (`AngelSlim/Hy4.1-flash-GGUF`), una guida di serving per **vLLM** e un cookbook per **SGLang**.[1][2][8][9]

## Architettura, memoria Engram e requisiti di serving locale

Secondo i file ufficiali `README.md` su GitHub e `config.json`, Hy4.1 Flash mantiene un **backbone linguistico a 42 livelli** (1 livello feed-forward denso + 41 livelli MoE, dimensione nascosta 3.072, dimensione del vocabolario 120.832) connessi tramite identity Hyper-Connections (`iHC`).[5][10] Rispetto a Hy4, Tencent elenca tre elementi progettuali chiave: **attenzione ibrida** (attenzione sparsa compressa IndexPool intercalata in rapporto 1:3 con attenzione a finestra scorrevole), **LatentMoE** (**16 esperti attivi su 512 instradati** più 1 esperto condiviso) ed **embedding n-gram Engram** recuperati tramite ricerche hash multi-testa (multi-head hash lookups).[5]

| Componente | Parametri dichiarati | Ruolo / Nota |
| --- | --- | --- |
| **Backbone linguistico (MoE)** | 155,5B | 42 livelli (1 denso + 41 MoE); **11,3B attivi** per token [5] |
| **Memoria n-gram Engram** | 63,5B | Arrotondati a 64B nell'introduzione del README; **~127 GB di tabelle** mantenute per impostazione predefinita nella RAM dell'host in vLLM [1][5] |
| **Encoder visivo (ViT)** | 0,43B | Adattato da `SigLIP2-So400m-Patch16-Res512` (attivo per input visivi) [5] |
| **Drafter DFly2.1** | 0,85B | Drafter integrato a 5 livelli per la decodifica speculativa che riutilizza cache KV e indici sparsi [5] |

Sebbene il checkpoint supporti una finestra di contesto di **1.048.576 token** (`config.json` e OpenRouter), la **guida vLLM** segnala che `131.072` token è il contesto massimo testato nel suo esempio di serving, che è richiesta **un'immagine Docker dedicata `vllm/vllm-openai:hy41-flash`** (nessun pacchetto wheel rilasciato di vLLM supporta ancora il modello) e che i **127 GB di tabelle Engram** risiedono per impostazione predefinita nella **RAM dell'host**, in aggiunta alla memoria della GPU.[1][10] Per la quantizzazione locale, `AngelSlim/Hy4.1-flash-GGUF` elenca `Q4_K_M` (`156,79 GiB`, 6,05 bpw totali / 5,27 bpw escluso Engram), `SPARK-4Bit` (`151,3 GiB`), `SPARK-4Bit-Fast` (`148,6 GiB`), `Q3_K` (`144,70 GiB`) e `IQ2-AH` (`125,73 GiB`).[9]

## Prezzi API e benchmark dichiarati dall'azienda

Su **OpenRouter** (verificato il 26 dicembre 2026), il prezzo di listino standard dell'API per `tencent/hy4.1-flash` corrisponde a quello di Hy4 flash: **$0,07 per 1M di token di input**, **$0,281 per 1M di token di output** e **$0,003 per 1M di token di input letti dalla cache** (con sconti promozionali temporanei indicati dai provider, come Tencent Cloud a `$0,035 / $0,1405 / $0,0015` e DeepInfra a `$0,056 / $0,2248 / $0,0024`).[3][11] OpenRouter riporta una finestra di contesto di `1.048.576` token e fino a **`65.536` token di completamento**.[3]

Nel proprio `README.md` su GitHub, **Tencent dichiara** di aver integrato l'harness `WorkBuddy` nell'apprendimento per rinforzo (reinforcement learning) e di aver ottenuto un **tasso di successo nei task del `74,9%` su `OSWorld 2.1`**, descritto come **+6,8 punti percentuali** rispetto a Hy4 flash.[5][11] Riproduzioni indipendenti dei benchmark da parte di terzi (come le valutazioni di Vals AI o Artificial Analysis) non sono ancora state confermate.[11]

## Tencent Hy License, Version 1.0 (non Apache-2.0)

Hy4.1 Flash **non** è rilasciato con licenza Apache-2.0 o MIT. Il relativo file `LICENSE` dichiara esplicitamente che la **`Tencent Hy License, Version 1.0`** "non è la Apache License, Version 2.0, e non è approvata da né affiliata alla Apache Software Foundation."[6]

Ai sensi della **Sezione 10 (Termini commerciali aggiuntivi / Additional Commercial Terms)**, gli operatori di un'attività **Model-as-a-Service (MaaS)** (che forniscono a terzi accesso remoto all'inferenza o al fine-tuning, ad esempio tramite API) devono ottenere una **licenza scritta separata** da Tencent (`hy_partners@tencent.com`) prima di utilizzare o continuare a utilizzare il modello o opere derivate qualora venga raggiunta **una qualsiasi** delle seguenti soglie:[6]

- **Soglia di ricavi (Sez. 10.2(a)):** i ricavi lordi mondiali aggregati superano i **50 milioni di US$** (o equivalente) in qualsiasi periodo di 12 mesi consecutivi, indipendentemente dal fatto che derivino dal modello.[6]
- **Soglia di utenti (Sez. 10.2(b)):** qualsiasi prodotto o servizio fornito dall'operatore conta più di **100 milioni di utenti attivi mensili (MAU)** in un qualsiasi mese solare.[6]

La **Sezione 10.3 (Uso interno / Internal Use)** esenta l'uso esclusivamente interno in cui né il modello, né le opere derivate, né i relativi output vengono resi disponibili a terzi.[6]

## Elementi non confermati

Al 26 dicembre 2026, i seguenti elementi rimangono non confermati nelle fonti citate:

- **Benchmark indipendenti:** `OSWorld 2.1` (`74,9%`), le affermazioni sullo sviluppo frontend e le accelerazioni di DFly2.1 provengono esclusivamente dai materiali di rilascio di Tencent; nessun punteggio su classifiche indipendenti è ancora confermato.[5][11]
- **Hardware esatto per il serving con contesto da 1M:** sebbene il modello dichiari un contesto di 1M, la guida pubblicata per vLLM testa fino a `131.072` token; i profili di memoria e latenza all'intero contesto di 1M non sono confermati.[1]
- **Durata dei prezzi promozionali:** la durata degli sconti temporanei dei provider su OpenRouter (50% di sconto su Tencent Cloud, 20% su DeepInfra) non è specificata nel riepilogo citato.[3]

## Domande frequenti

### Tencent Hy4.1 Flash è rilasciato con licenza Apache-2.0 o MIT?

No. Utilizza la licenza personalizzata Tencent Hy License, Version 1.0, che dichiara esplicitamente di non essere la Apache-2.0. La Sezione 10 richiede una licenza scritta separata per i provider MaaS che superano i 50 milioni di US$ di ricavi lordi mondiali in 12 mesi o i 100 milioni di utenti attivi mensili, salvo l'uso esclusivamente interno (Sezione 10.3). [6]

### Quanto costa Tencent Hy4.1 Flash tramite API?

Il prezzo di listino standard dell'API su OpenRouter è di $0,07 per milione di token di input, $0,281 per milione di token di output e $0,003 per milione di token letti dalla cache, invariato rispetto a Hy4 flash. Alcuni provider indicavano sconti promozionali temporanei su OpenRouter al 26 dicembre 2026. [3][11]

### Quali sono il numero di parametri e la lunghezza del contesto di Hy4.1 Flash?

Conta circa 220B di parametri totali (backbone MoE da 155,5B, memoria Engram da 63,5B, ViT da 0,43B e drafter DFly2.1 da 0,85B) con circa 12B attivi per token (11,3B testo + 0,43B visione). Supporta una finestra di contesto di 1M di token (1.048.576), sebbene la guida di serving pubblicata per vLLM testi 131.072 token. [1][5][10]

### Quale memoria hardware serve per eseguire Hy4.1 Flash in locale?

Nella configurazione predefinita di vLLM, i 127 GB di tabelle Engram rimangono nella RAM dell'host separatamente dalla memoria della GPU ed è richiesta un'immagine Docker dedicata (vllm/vllm-openai:hy41-flash). Le build GGUF della community variano da 125,73 GiB (IQ2-AH) a 156,79 GiB (Q4_K_M). [1][9]

### Il punteggio del 74,9% su OSWorld 2.1 è verificato in modo indipendente?

No. Il tasso di successo nei task del 74,9% su OSWorld 2.1 (+6,8 punti rispetto a Hy4 flash) è un dato dichiarato dall'azienda nel README di GitHub di Tencent; valutazioni di benchmark indipendenti di terze parti non sono ancora confermate. [5][11]

## Frasi citabili

- Tencent Hunyuan ha rilasciato Hy4.1 Flash (tencent/Hy4.1-flash) il 24 dicembre 2026 come modello MoE multimodale open-weight (~220B totali: backbone 155,5B, Engram 63,5B, ViT 0,43B, DFly2.1 0,85B; ~12B attivi per token) con contesto da 1.048.576 token. [5][7][10]
- OpenRouter riporta un prezzo standard dell'API di $0,07 in input, $0,281 in output e $0,003 per lettura dalla cache ogni 1M di token (max 65.536 token di completamento), in linea con le tariffe di Hy4 flash. [3][11]
- Tencent dichiara un tasso di successo nei task del 74,9% su OSWorld 2.1 (+6,8 punti percentuali rispetto a Hy4 flash); la riproduzione indipendente del benchmark non è ancora confermata. [5][11]
- La guida vLLM segnala che Hy4.1 Flash richiede l'immagine Docker dedicata vllm/vllm-openai:hy41-flash, testa fino a 131.072 token di contesto e mantiene per impostazione predefinita 127 GB di tabelle Engram nella RAM dell'host. [1]
- La Tencent Hy License, Version 1.0 (non Apache-2.0) richiede una licenza commerciale separata per le attività MaaS che superano i 50 milioni di US$ di ricavi lordi globali in 12 mesi o i 100 milioni di MAU, con un'esenzione per l'uso esclusivamente interno. [6]

## Cronologia

- 2026-12-24: Tencent Hunyuan ha rilasciato il modello open-weight Hy4.1 Flash (BF16 e INT4) su Hugging Face e GitHub con licenza Tencent Hy License 1.0. [3][6][7][8]
- 2026-12-26: OpenRouter ha pubblicato le tariffe standard dell'API ($0,07/$0,281/$0,003) e sono state rese disponibili le guide di serving (vLLM, SGLang, AngelSlim GGUF). [1][2][3][9]

## Fonti

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (verificato 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (verificato 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. pubblicato 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (verificato 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub Repository). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (verificato 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (verificato 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (verificato 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (Model Card). Hugging Face (Tencent). pubblicato 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (verificato 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (Model Card). Hugging Face (Tencent). pubblicato 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (verificato 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (Quantized GGUF Builds). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (verificato 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (verificato 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. pubblicato 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (verificato 2026-12-26; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Tencent Hy4.1 Flash." Versione 0f3878fe, 2026-12-26. https://mimirwiki.com/it/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/it/wiki/hy4-1-flash](https://mimirwiki.com/it/wiki/hy4-1-flash)
