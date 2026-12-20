---
title: "Lumo Code"
subtitle: "Agente di programmazione con IA open source per terminale, incentrato sulla privacy e sviluppato dalla società svizzera Proton"
canonical_url: https://mimirwiki.com/it/wiki/lumo-code
language: it
page_class: entity
revision_sha256: f3ff525c542f39096d25a2c3304e30a6fb10c07ace8b0c61bd349d2b4e3ae661
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/lumo-code.md
  txt: https://mimirwiki.com/it/wiki/lumo-code.txt
  json: https://mimirwiki.com/it/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/it/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/it/wiki/lumo-code](https://mimirwiki.com/it/wiki/lumo-code)

# Lumo Code

> Presentato da Proton il 10 dicembre 2026, Lumo Code è un agente di programmazione con IA open source per terminale. Si distingue per l’infrastruttura in Svizzera e nell’UE, la sincronizzazione delle sessioni con cifratura a conoscenza zero e i controlli rigorosi sui permessi. Supporta il modello predefinito Lumo 2.0 Max (con 50 dollari al mese di crediti API su Lumo Ultra), chiavi API esterne (OpenAI, OpenRouter) e server locali (Ollama, LM Studio).

Lumo Code è un agente di programmazione con IA open source per terminale, presentato dalla società svizzera Proton il 10 dicembre 2026 insieme all’API Lumo, compatibile con OpenAI. Su macOS, Windows e Linux legge, modifica e testa il codice di un progetto, con modalità di autorizzazione, verifica delle sessioni tramite firma e sincronizzazione cifrata con l’account.

**Noto anche come:** Proton Lumo Code, 루모 코드

## Fatti chiave

- **Sviluppatore:** Proton AG (Svizzera) [1]
- **Data dell’annuncio:** 2026-12-10 [1]
- **Piattaforme:** macOS, Windows, Linux (terminale ed editor compatibili con ACP) [1]
- **Modello predefinito:** Lumo 2.0 Max (supporta anche API configurate dall’utente e server locali) [1]
- **Modalità di autorizzazione:** ask (predefinita), auto-edit, plan, yolo [5]

## Dati essenziali

- **Nome del prodotto:** Lumo Code [2]
- **Sviluppatore:** Proton AG (Svizzera) [1]
- **Data di rilascio:** 10 dicembre 2026 [1]
- **Distribuzione:** Open source (programma di installazione da riga di comando) [2]
- **Infrastruttura (modelli Lumo):** Svizzera e UE [1]
- **Provider integrati:** lumo, openai, openrouter, ollama, lmstudio, mock [3]
- **Crediti API inclusi:** 50 dollari al mese con Lumo Ultra [1]
- **Verifica delle sessioni:** Registro concatenato tramite hash e firmato con Ed25519 (lumo verify) [7]

## Lumo Code e il lancio di dicembre 2026

Il 10 dicembre 2026 Proton, società svizzera specializzata nella privacy, ha lanciato **Lumo Code** e l’**API Lumo**, rendendo disponibili come software open source i propri strumenti di sviluppo interni per macOS, Windows e Linux.[1] Dalla directory di un progetto, anche negli editor compatibili con l’Agent Client Protocol (ACP), come Zed, Lumo Code legge i file, modifica il codice, esegue comandi e test, consulta le istruzioni del progetto in `AGENTS.md` o `CLAUDE.md` e si collega a strumenti esterni come GitHub, Slack, Jira, Sentry e Proton Mail tramite server del Model Context Protocol (MCP).[1] Si affianca ad agenti come [OpenAI Codex](https://mimirwiki.com/it/wiki/openai-codex), [Cursor](https://mimirwiki.com/it/wiki/cursor) e [Sakana Code](https://mimirwiki.com/it/wiki/sakana-code).

Proton affianca a Lumo Code l’API Lumo, compatibile con OpenAI, e dichiara che **Lumo Ultra** include **50 dollari al mese di crediti API**, condivisi tra Lumo Code e le applicazioni personalizzate.[1][2]

## Provider dei modelli, piani e cifratura di Lumo Code

Secondo Proton, le richieste elaborate dai modelli Lumo (il modello predefinito è `Lumo 2.0 Max`) vengono gestite su infrastrutture in Svizzera e nell’UE, non vengono mai utilizzate per addestrare i modelli e sono protette dalla cifratura end-to-end U2L di Proton tra il client e Lumo.[1][3] L’accesso diretto con un account Proton è disponibile con i piani compatibili (Lumo Ultra, i piani aziendali Lumo o Proton Visionary). Tutti i piani Lumo consentono di configurare chiavi API proprie o server locali. Le opzioni includono `openai`, `openrouter`, `ollama`, `lmstudio` e la modalità offline `mock`.[3]

Le richieste inviate a provider terzi **non** sono protette dalla cifratura U2L e sono soggette alle condizioni sulla privacy del provider interessato.[3] Una **modalità privacy** facoltativa sostituisce localmente le stringhe sensibili, come indirizzi e-mail, numeri di carta e chiavi, con segnaposto prima di inviare le richieste e ripristina i valori originali quando arrivano le risposte.[2][3]

## Modalità di autorizzazione e conferme in Lumo Code

Lumo Code limita la lettura e la scrittura dei file alla cartella del progetto da cui viene avviato. La combinazione `Shift+Tab` permette di passare ciclicamente tra quattro modalità di autorizzazione.[1][5]

| Modalità | Legge i file | Modifica i file | Esegue comandi |
| --- | --- | --- | --- |
| `ask` (predefinita) | Sì | Chiede conferma | Chiede conferma |
| `auto-edit` | Sì | Sì | Chiede conferma |
| `plan` | Sì | No | No |
| `yolo` | Sì | Sì | Sì |

Secondo la documentazione di Proton, anche in modalità `yolo` o dopo aver premuto `a` per concedere l’autorizzazione per la sessione, i comandi ad alto rischio come `rm -rf`, `sudo`, `doas`, `curl ... | sh`, `git push --force`, `git reset --hard`, `git clean -fdx`, `git checkout .`, `dd`, `mkfs` e `chmod 777` richiedono sempre una conferma.[5] Dopo la lettura di contenuti esterni (una pagina web, un risultato MCP, i risultati di una ricerca sul web o l’output di un comando di rete), Lumo Code chiede conferma per il resto della sessione prima di eseguire comandi di shell, accedere a URL, effettuare chiamate MCP che non sono di sola lettura o modificare file. Per ridurre il rischio di prompt injection, l’unica eccezione è il riutilizzo, fino a 20 volte, dei link così come compaiono in una pagina già acquisita.[5] Proton consiglia di eseguire Lumo Code in un ambiente isolato, come un container, una macchina virtuale (VM) o un container di sviluppo.[5]

## Sessioni, revisione del codice e verifica delle firme in Lumo Code

I registri locali delle sessioni sono salvati in **testo in chiaro** in `~/.lumo/sessions/<project>/` e sono quindi leggibili da chiunque abbia accesso in lettura alla cartella personale dell’utente.[6] Quando si accede a un account Lumo, i messaggi completati vengono cifrati sul computer con una chiave di progetto prima di essere sincronizzati con l’account, così da poterli consultare nelle app Lumo. La sincronizzazione è disattivata se si usa `--no-sync`, `LUMO_NO_SYNC=1` o `LUMO_API_KEY`. Gli output degli strumenti che superano gli 8 KB vengono troncati nelle copie sincronizzate e conservati integralmente in locale.[6] Gli utenti possono riprendere le sessioni (`lumo -c`, `lumo -r`), creare diramazioni (`/fork`, `/rewind`) e scambiare messaggi tra sessioni locali attive (`/peers`).[6]

Premendo `Ctrl+R` o usando `/review` si apre una vista unificata o affiancata delle modifiche apportate dall’agente, con commenti in linea e comandi per annullare le modifiche.[7] Ogni sessione conserva un registro concatenato tramite hash e firmato con una chiave Ed25519 locale (`~/.lumo/keys/device.ed25519`). I comandi `lumo verify` e `/verify` consentono di verificare il registro, compresi quelli dei sottoagenti collegati, e di controllare se i file scritti corrispondono ancora a quanto prodotto dall’agente.[7]

## Aspetti di Lumo Code ancora da confermare

Al 20 dicembre 2026, tutti i dettagli citati sul funzionamento, sulla cifratura e sui piani provengono esclusivamente dal blog ufficiale, dalle pagine di assistenza e dalle guide per sviluppatori di Proton.[1][2][3] Restano da confermare audit indipendenti di terze parti sulla sicurezza o sulla privacy che corroborino le dichiarazioni di Proton sulla cifratura, benchmark sulla qualità del codice in condizioni reali rispetto agli agenti concorrenti ed eventuali modifiche future ai requisiti di accesso ai piani o alle fasce di crediti API.[1][3]

## Domande frequenti

### Che cos’è Lumo Code?

Lumo Code è un agente di programmazione con IA open source per terminale, rilasciato dalla società svizzera Proton il 10 dicembre 2026 insieme all’API Lumo, compatibile con OpenAI. Funziona su macOS, Windows e Linux. [1]

### Come vengono salvate in locale e sincronizzate le sessioni di Lumo Code?

I registri locali delle sessioni sono salvati in testo in chiaro in ~/.lumo/sessions/<project>/. Prima del caricamento, le copie sincronizzate con l’account vengono cifrate in locale con una chiave di progetto e gli output degli strumenti superiori a 8 KB vengono troncati. L’uso di --no-sync, LUMO_NO_SYNC=1 o LUMO_API_KEY disattiva la sincronizzazione con l’account. [6]

### Cosa succede dopo che Lumo Code legge una pagina web o un risultato proveniente da un server MCP esterno?

Per ridurre il rischio di prompt injection, Lumo Code chiede conferma per il resto della sessione prima di eseguire comandi, accedere a URL, chiamare strumenti MCP che non sono di sola lettura o modificare file, anche in modalità auto-edit o yolo. Fanno eccezione i link riutilizzati fino a 20 volte così come compaiono nelle pagine già acquisite. [5]

### Come funziona lumo verify?

Ogni sessione conserva voci concatenate tramite hash e firmate con una chiave Ed25519 locale (~/.lumo/keys/device.ed25519). Il comando lumo verify controlla che le voci non siano state alterate o riordinate, verifica i registri dei sottoagenti collegati e controlla se i file modificati corrispondono ancora a quanto scritto dall’agente. [7]

## Frasi citabili

- Il 10 dicembre 2026 Proton ha presentato Lumo Code e l’API Lumo, compatibile con OpenAI, come strumenti open source per macOS, Windows e Linux. [1]
- Lumo Ultra include 50 dollari al mese di crediti API condivisi tra Lumo Code e le applicazioni personalizzate. I piani compatibili consentono l’accesso diretto con un account Proton. [1][3]
- Proton dichiara che le richieste ai modelli Lumo vengono elaborate in Svizzera e nell’UE, non sono utilizzate per addestrare i modelli e sono protette dalla cifratura U2L. Le chiamate ai provider terzi seguono le politiche dei rispettivi provider. [1][3]
- Lumo Code offre quattro modalità di autorizzazione (ask, auto-edit, plan e yolo) e chiede sempre conferma per comandi distruttivi come rm -rf, sudo e git push --force. [5]
- I registri locali delle sessioni in ~/.lumo/sessions/<project>/ sono in testo in chiaro. Le copie sincronizzate con l’account sono cifrate in locale e gli output degli strumenti sono limitati a 8 KB. [6]
- Ogni sessione conserva un registro concatenato tramite hash, firmato con una chiave Ed25519 locale del dispositivo e verificabile con lumo verify. [7]
- Al 20 dicembre 2026 restano da confermare audit indipendenti sulla privacy, benchmark comparativi sulla qualità del codice ed eventuali modifiche future ai piani. [1][3]

## Cronologia

- 2026-12-10: Proton annuncia Lumo Code e l’API Lumo come prodotti open source, insieme a Lumo Ultra (50 dollari al mese di crediti API). [1]

## Fonti

1. Lumo Code and API: Private AI for coding and building. Proton. pubblicato 2026-12-10. https://proton.me/blog/lumo-code-api (verificato 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (verificato 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (verificato 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (verificato 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (verificato 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (verificato 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (verificato 2026-12-20; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Lumo Code." Versione f3ff525c, 2026-12-20. https://mimirwiki.com/it/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/it/wiki/lumo-code](https://mimirwiki.com/it/wiki/lumo-code)
