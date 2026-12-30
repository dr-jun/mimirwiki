---
title: "MAGI-2"
subtitle: "Modello a pesi aperti di Sand AI per la generazione di video con audio"
canonical_url: https://mimirwiki.com/it/wiki/sand-ai-magi-2
language: it
page_class: entity
revision_sha256: 1133a5dc2f61bfa9704a329d40b8f804a7fcbeb34108cdb6e6bc4b686abdd8b8
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/it/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/it/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/it/wiki/sand-ai-magi-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/sand-ai-magi-2
  ko: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
  ja: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
  zh: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
  es: https://mimirwiki.com/es/wiki/sand-ai-magi-2
  de: https://mimirwiki.com/de/wiki/sand-ai-magi-2
  fr: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
  pt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/it/wiki/sand-ai-magi-2](https://mimirwiki.com/it/wiki/sand-ai-magi-2)

# MAGI-2

> MAGI-2 è un modello di IA a pesi aperti di Sand AI che genera simultaneamente video e audio stereo da testo o contenuti di riferimento, concesso gratuitamente solo per usi non commerciali. L'uso commerciale, incluso qualsiasi impiego da parte di enti a scopo di lucro, richiede una licenza scritta di Sand AI a prescindere da dimensioni o fatturato. I pesi rilasciati generano video a 540p o 720p con audio stereo a 44,1 kHz tramite 482 miliardi di parametri totali e circa 27 miliardi attivi per token. L'esecuzione del modello da 965 GB con il codice predefinito richiede otto GPU con circa 240 GB di memoria ciascuna. Lo strumento separato vLLM-Omni consente di eseguirlo su otto GPU da 80 GB.

MAGI-2 è un modello di intelligenza artificiale che genera video e audio sincronizzato in un unico passaggio a partire da prompt testuali o multimediali. Sand AI ha pubblicato MAGI-2 come modello a pesi aperti (open-weight), consentendo a chiunque di scaricare i file dei pesi del modello.

**Noto anche come:** Sand AI MAGI-2, sand-ai/MAGI-2

## Fatti chiave

- **Sviluppatore:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Parametri (pesi aperti):** 482 miliardi totali, circa 27 miliardi attivi per token [1]
- **Output (pesi aperti):** Video a 540p o 720p (25 o 12,5 fps) + audio stereo a 44,1 kHz [1]
- **Dimensione dei file:** 965 GB per il modello più 56 GB per il codificatore di testo Qwen3.5-27B [1]
- **Requisiti GPU predefiniti:** 8 GPU con ~240 GB di memoria ciascuna (picco da ~195 GB a ~233 GB) [2]
- **Licenza:** MAGI Model Community License v1.0 (solo uso non commerciale senza contratto) [3]

## Dati essenziali

- **Nome del modello:** MAGI-2 [1]
- **Sviluppatore:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Data di annuncio:** 24 novembre 2026 [4]
- **Rilascio a pesi aperti:** 29 dicembre 2026 [1]
- **Parametri (rilasciati):** 482 miliardi totali, ~27 miliardi attivi per token [1]
- **Architettura:** Diffusion transformer a 40 livelli con miscela di esperti (mixture-of-experts) [1]
- **Output (pesi aperti):** 540p o 720p (25 o 12,5 fps), audio stereo a 44,1 kHz [1]
- **File principali del modello:** 965 GB (bf16) + Qwen3.5-27B (56 GB) e VAE [1]
- **Hardware predefinito:** 8 GPU con ~240 GB di memoria ciascuna [2]
- **Runtime alternativo:** vLLM-Omni (0.34.0+) supporta otto GPU H100 da 80 GB tramite FP8 [8]
- **Licenza:** MAGI Model Community License v1.0 (29 dic 2026) [3]
- **Predecessori:** MAGI-1 (Apache 2.0), MAGI-2 Preview (114 miliardi, ago 2026) [4]

## Che cos'è MAGI-2

MAGI-2 è un modello di intelligenza artificiale sviluppato da Sand AI che genera simultaneamente video e audio stereo sincronizzato in un unico passaggio.[1][2] Il 29 dicembre 2026, Sand AI ha pubblicato i file del modello su Hugging Face e il codice per eseguirli su GitHub.[1][2]

Gli utenti possono fornire a MAGI-2 solo testo, testo abbinato a un'immagine iniziale, oppure testo accompagnato da immagini, clip video e file audio di riferimento.[1] Il modello gestisce video, suono e testo congiuntamente su un'unica linea temporale condivisa.[1]

La versione annunciata da Sand AI il 24 novembre 2026 differisce dai file rilasciati a dicembre.[1][4]

- **Versione annunciata:** Dispone di 480 miliardi di parametri, di cui circa 28 miliardi attivi, e produce clip della durata massima di 30 secondi a 1080p e 25 fps.[4][9] Accetta fino a 20 file di riferimento: 10 immagini, 5 video e 5 clip audio.[4][9] L'immagine a 1080p deriva da un passaggio aggiuntivo che ingrandisce il video.[4]
- **File rilasciati:** Contano 482 miliardi di parametri, con circa 27 miliardi attivi. Generano direttamente video a 540p o 720p, senza alcun passaggio di ingrandimento.[1][2]

## Specifiche del modello a pesi aperti

La tabella elenca le specifiche tecniche principali documentate nella scheda del modello su Hugging Face e nel repository di inferenza su GitHub di Sand AI per i pesi rilasciati di MAGI-2.[1][2]

| Specifica | Valore |
| --- | --- |
| Parametri | 482 miliardi totali, circa 27 miliardi attivi per token |
| Input supportati | Testo / testo più immagine del primo fotogramma / testo più immagini, video e audio di riferimento |
| Formato di output | 540p o 720p, 25 o 12,5 fps, audio stereo a 44,1 kHz |
| Rapporti d'aspetto | 16:9, 9:16, 4:3, 3:4, 1:1, 21:9 |
| File del modello | 965 GB per il modello; il codificatore di testo Qwen3.5-27B da 56 GB e gli altri componenti sono separati |

MAGI-2 costruisce ogni clip in 16 passaggi.[1] Adotta un'architettura a miscela di esperti (mixture-of-experts), nella quale solo poche tra molte componenti specializzate elaborano ciascuna porzione dell'input.[1] Per questo motivo sono attivi circa 27 miliardi dei suoi 482 miliardi di parametri alla volta.[1] Anche il decodificatore video (0,4 GB), il codificatore video (2,8 GB) e il codificatore audio (0,6 GB) costituiscono download separati.[1]

## Hardware necessario per eseguire MAGI-2

Il codice proprietario di Sand AI richiede otto GPU con circa 240 GB di memoria ciascuna.[1][2] Ogni GPU ospita circa 146 GB del modello e l'utilizzo della memoria raggiunge un picco di circa 195 GB durante la lettura del testo.[2] Una clip di 30 secondi a 720p e 25 fps spinge il picco a circa 233 GB.[2]

Le GPU da 80 GB o 141 GB non possono contenere il modello in questa modalità.[1][2] Lo strumento open source separato vLLM-Omni (vLLM 0.34.0 o successivo) esegue MAGI-2 su otto GPU NVIDIA H100 da 80 GB.[7][8] Esso archivia il modello in un formato numerico più compatto (FP8) e carica 32 dei 40 livelli dalla memoria principale del computer.[7][8] Anche SGLang, un altro strumento open source, supporta MAGI-2.[1]

In un post sul blog del 29 dicembre 2026, il team di vLLM ha cronometrato la generazione di una clip di 10 secondi a 720p su otto GPU NVIDIA B300.[7] Su quattro diverse impostazioni di precisione, la generazione ha richiesto circa due minuti (da 111,58 a 116,05 secondi).[7] Gli autori di vLLM hanno precisato di aver cronometrato ciascuna configurazione una sola volta anziché su esecuzioni ripetute.[7]

## Termini di licenza e restrizioni commerciali

Sand AI ha rilasciato MAGI-2 con la propria licenza MAGI Model Community License Agreement v1.0, datata 29 dicembre 2026.[1][3] Privati e organizzazioni senza scopo di lucro possono scaricare, eseguire, modificare e condividere il modello gratuitamente per finalità non commerciali.[3]

Qualsiasi utilizzo commerciale di MAGI-2, dei modelli da esso derivati o dei suoi output richiede preventivamente una licenza scritta separata da parte di Sand AI.[3] La licenza considera commerciale qualsiasi impiego da parte di un'organizzazione a scopo di lucro, inclusi i test interni.[1][3] Non sono previste esenzioni per basso fatturato, numero ridotto di utenti o utilizzo su piccola scala.[3]

La licenza vieta inoltre l'utilizzo di MAGI-2 o dei suoi output per addestrare altri modelli di intelligenza artificiale.[3] Il precedente MAGI-1 era stato rilasciato con licenza Apache 2.0, che consente l'uso commerciale.[10]

## Cronologia dei rilasci e versioni correlate di MAGI

Sand AI aveva precedentemente pubblicato MAGI-1 con licenza Apache 2.0.[10] Il 5 agosto 2026, Sand AI ha presentato MAGI-2 Preview con circa 114 miliardi di parametri totali e circa 6 miliardi di parametri attivi.[4][5] Il 24 novembre 2026, Sand AI ha annunciato la versione completa di MAGI-2, dichiarando che sarebbero seguiti i pesi aperti.[4][9]

Sand AI ha creato il repository Hugging Face per MAGI-2 il 20 dicembre 2026 e ha pubblicato i pesi del modello, il codice di inferenza e la Community License v1.0 il 29 dicembre 2026.[1][2][3] Nello stesso giorno, il team di vLLM ha pubblicato il supporto immediato al rilascio (day-zero) per l'erogazione di MAGI-2 in vLLM-Omni.[7]

Sulla propria homepage, Sand AI mette inoltre in evidenza un modello più recente denominato MAGI-2.5, che gli utenti possono provare su VidMuse.[6] Secondo Sand AI, MAGI-2.5 genera fino a 30 secondi di video a 1080p con audio in un unico passaggio.[6]

## Domande frequenti

### Che cos'è MAGI-2?

MAGI-2 è un modello di intelligenza artificiale a pesi aperti di Sand AI che crea simultaneamente video e audio stereo sincronizzato in un unico passaggio a partire da testo o contenuti multimediali di riferimento. Sand AI ha rilasciato i pesi aperti da 482 miliardi di parametri su Hugging Face il 29 dicembre 2026. [1][2]

### Posso usare MAGI-2 per scopi commerciali?

Solo con una licenza scritta separata concessa da Sand AI. La licenza MAGI Model Community License v1.0 consente l'uso gratuito per finalità non commerciali e considera commerciale qualsiasi impiego da parte di un'organizzazione a scopo di lucro, persino per test interni. La regola si applica indipendentemente dal fatturato o dal numero di utenti. [1][3]

### Di quale hardware ha bisogno MAGI-2?

Il codice proprietario di Sand AI richiede otto GPU con circa 240 GB di memoria ciascuna. L'uso della memoria raggiunge un picco di circa 195 GB, o 233 GB per una clip di 30 secondi a 720p. Con vLLM-Omni, MAGI-2 funziona anche su otto GPU H100 da 80 GB. [2][7][8]

### Quale risoluzione produce MAGI-2?

I file rilasciati di MAGI-2 generano direttamente video a 540p o 720p, a 25 o 12,5 fotogrammi al secondo. La versione annunciata da Sand AI nel novembre 2026 produce clip fino a 30 secondi a 1080p, ricorrendo a un passaggio aggiuntivo che ingrandisce il video. [1][4][9]

### MAGI-2 genera anche il suono?

Sì. MAGI-2 genera audio stereo a 44,1 kHz insieme al video in un unico passaggio, gestendo entrambi su un'unica linea temporale condivisa. [1][2]

### In che cosa differisce MAGI-2 da MAGI-1?

MAGI-2 genera audio stereo sincronizzato insieme al video in un modello a miscela di esperti da 482 miliardi di parametri e adotta la licenza non commerciale MAGI Model Community License v1.0. In confronto, Sand AI aveva rilasciato MAGI-1 con licenza Apache 2.0, che consentiva l'uso commerciale. [1][3][10]

## Frasi citabili

- Sand AI ha rilasciato il modello audio-video a pesi aperti MAGI-2 su Hugging Face e GitHub il 29 dicembre 2026. [1][2]
- Il checkpoint rilasciato di MAGI-2 conta 482 miliardi di parametri totali (circa 27 miliardi attivi per token) e produce video a 540p o 720p con audio stereo a 44,1 kHz. [1]
- La versione di MAGI-2 annunciata da Sand AI il 24 novembre 2026 presenta 480 miliardi di parametri (circa 28 miliardi attivi), genera clip fino a 30 secondi a 1080p tramite ingrandimento e accetta fino a 20 file di riferimento. [4][9]
- L'esecuzione di MAGI-2 con il codice bf16 predefinito di Sand AI richiede otto GPU con circa 240 GB di memoria ciascuna e comporta il download di 965 GB di pesi principali più un codificatore di testo Qwen3.5-27B da 56 GB. [1][2]
- vLLM-Omni (vLLM 0.34.0+) supporta MAGI-2 su otto GPU H100 da 80 GB utilizzando la precisione FP8 e il trasferimento su memoria host (host offloading) di 32 dei 40 livelli; nei test a esecuzione singola su B300 ha generato clip di 10 secondi a 720p in un tempo compreso tra 111,58 e 116,05 secondi. [7][8]
- Ai sensi della licenza MAGI Model Community License v1.0, MAGI-2 è gratuito esclusivamente per uso non commerciale, richiede un contratto scritto per qualsiasi impiego commerciale indipendentemente dalla scala e vieta l'addestramento di altri modelli di IA sui propri output. [3]
- Sand AI ha precedentemente rilasciato MAGI-1 con licenza Apache 2.0, ha lanciato MAGI-2 Preview da 114 miliardi di parametri il 5 agosto 2026 e promuove MAGI-2.5 sulla propria homepage per l'accesso ospitato su VidMuse. [4][5][6][10]

## Cronologia

- 2026-08-05: Sand AI ha presentato MAGI-2 Preview con circa 114 miliardi di parametri totali e circa 6 miliardi di parametri attivi. [4][5]
- 2026-11-24: Sand AI ha annunciato la versione completa di MAGI-2 da 480 miliardi di parametri, anticipando il successivo rilascio dei pesi aperti. [4][9]
- 2026-12-20: Sand AI ha creato il repository sand-ai/MAGI-2 su Hugging Face. [1]
- 2026-12-29: Sand AI ha rilasciato il checkpoint a pesi aperti di MAGI-2 da 482 miliardi di parametri con licenza Community License v1.0, accompagnato dal supporto immediato al lancio in vLLM-Omni. [1][3][7]

## Fonti

1. sand-ai/MAGI-2. Hugging Face. pubblicato 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (verificato 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (verificato 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. pubblicato 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (verificato 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. pubblicato 2026-11-24. https://sand.ai/blog/magi-2/ (verificato 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (verificato 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (verificato 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. pubblicato 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (verificato 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (verificato 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. pubblicato 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (verificato 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (verificato 2026-12-29; tier 3: official site)

## Cita questa pagina

Mimirwiki. "MAGI-2." Versione 1133a5dc, 2026-12-29. https://mimirwiki.com/it/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/it/wiki/sand-ai-magi-2](https://mimirwiki.com/it/wiki/sand-ai-magi-2)
