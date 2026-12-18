---
title: "Crush (Charm)"
subtitle: "Agente di programmazione IA da terminale multipiattaforma di Charmbracelet con supporto per più LLM, LSP e MCP"
canonical_url: https://mimirwiki.com/it/wiki/charm-crush
language: it
page_class: entity
revision_sha256: 36d4958849d042ab846558262b63089ea92f609f6adc80af3bb3ca88437e7a6a
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/charm-crush.md
  txt: https://mimirwiki.com/it/wiki/charm-crush.txt
  json: https://mimirwiki.com/it/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/it/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/it/wiki/charm-crush](https://mimirwiki.com/it/wiki/charm-crush)

# Crush (Charm)

> Distribuito come binario collegato staticamente per sistemi macOS, Linux, Windows, Android e BSD, Crush viene eseguito per impostazione predefinita in un'interfaccia utente da terminale (TUI) e supporta l'automazione headless, il cambio di modello a metà sessione e sessioni per singolo progetto. Rilasciato in versione v1.0.0 il 10 dicembre 2026 UTC, Crush ha introdotto un pannello terminale interattivo con passaggio della tastiera all'utente (ctrl+t), la compattazione del contesto con conservazione della coda recente e un sito di documentazione dedicato sotto licenza FSL-1.1-MIT.

Crush è un agente di programmazione IA basato su terminale sviluppato da Charmbracelet, Inc. che collega i modelli linguistici di grandi dimensioni (LLM), i Language Server Protocol (LSP) e gli strumenti Model Context Protocol (MCP) scelti dallo sviluppatore direttamente alle codebase locali e ai flussi di lavoro nella shell.

**Noto anche come:** Crush, Charm Crush, charmbracelet/crush

## Fatti chiave

- **Sviluppatore:** Charmbracelet, Inc. [6]
- **Rilascio v1.0.0:** 10 dicembre 2026 (15:43 UTC) [1]
- **Licenza:** FSL-1.1-MIT (MIT dopo 2 anni) [6]
- **Estensioni:** LSP, MCP (http/stdio/sse), Channels [2]
- **Piattaforme:** macOS, Linux, Windows, BSD, Android [2]

## Dati essenziali

- **Sviluppatore:** Charmbracelet, Inc. [6]
- **Categoria:** Agente di programmazione IA da terminale (TUI / CLI) [1]
- **Versione 1.0.0:** 10 dicembre 2026 UTC [1]
- **Licenza:** FSL-1.1-MIT [6]
- **Supporto modelli:** Multimodello; API OpenAI/Anthropic [2]
- **Documentazione:** crush.charm.land [1]

## Architettura di base ed ecosistema

Costruito sull'ecosistema da terminale Charm, Crush è un agente di programmazione collegato staticamente che funziona per impostazione predefinita in un'interfaccia utente da terminale completa (TUI) e può essere eseguito anche in modalità headless.[1][2] Anziché vincolare gli sviluppatori a un unico fornitore di modelli, Crush supporta diversi provider LLM e API personalizzate compatibili con OpenAI o Anthropic, consentendo agli utenti di cambiare modello a metà sessione mantenendo il contesto della conversazione e di gestire più sessioni per progetto.[2][3]

Crush integra i Language Server Protocol (LSP) per l'analisi del codice, estende le funzionalità tramite server Model Context Protocol (MCP) su `http`, `stdio` e `sse` e supporta l'invio di eventi in tempo reale nelle sessioni tramite Claude Channels.[2] Il supporto nativo copre macOS, Linux, Windows (PowerShell e WSL), Android, FreeBSD, OpenBSD e NetBSD, con pacchetti disponibili tramite Homebrew, npm, Winget, Arch AUR, FreeBSD pkg e `go install`.[2][7]

## Versione 1.0.0: terminali interattivi e compattazione

Pubblicata il 10 dicembre 2026 (15:43 UTC), la versione Crush v1.0.0 ha introdotto un sito di documentazione dedicato (`crush.charm.land`) e un terminale interattivo ancorato sopra l'editor.[1][3] A differenza della precedente esecuzione non interattiva dei comandi che poteva bloccarsi in attesa di input, il terminale interattivo permette all'agente di pilotare programmi come `git commit`, un REPL Python, `gh auth login` o TUI a schermo intero sotto la supervisione dell'utente, oppure di cedere il controllo della tastiera all'utente tramite `ctrl+t` per inserire password, codici 2FA o messaggi di commit prima di restituire il controllo all'agente.[1]

La versione 1.0.0 ha inoltre rinnovato la compattazione del contesto per le sessioni lunghe: Crush conserva testualmente la parte più recente della conversazione (configurabile tramite `compaction tail-tokens`, con valore predefinito al 15% della finestra di contesto), riassume solo i messaggi precedenti, riduce i vecchi output degli strumenti, mostra una scheda riepilogativa salvando la trascrizione completa in un file locale e offre una memoria opzionale tra compattazioni (`observe-memory`).[1][4]

## Permessi degli strumenti e licenza

Per impostazione predefinita, Crush chiede l'approvazione dell'utente prima di eseguire gli strumenti, con un comportamento dei permessi regolabile tramite opzioni di configurazione affinché team e singoli sviluppatori possano bilanciare automazione e sicurezza.[4][5]

Crush v1.0.0 è distribuito sotto la Functional Source License, versione 1.1, MIT Future License (`FSL-1.1-MIT`), copyright 2025-2026 Charmbracelet, Inc.[6] Secondo la FSL-1.1-MIT, ciascuna versione rilasciata diventa inoltre concessa in licenza secondo i termini della licenza MIT due anni dopo la data di pubblicazione.[6]

## Fattori prestazionali non confermati

Le note di rilascio e la documentazione ufficiali descrivono l'architettura, le opzioni di configurazione e i metodi di installazione multipiattaforma di Crush.[1][2][4][7] Al 13 dicembre 2026, i benchmark indipendenti di completamento delle attività tra diversi sistemi operativi e provider LLM collegati, così come l'impatto quantitativo della compattazione con conservazione della coda su grandi codebase multi-file, restano non confermati.[1][4]

## Domande frequenti

### Che cos'è Crush di Charm?

Crush è un agente di programmazione IA da terminale di Charmbracelet che collega LLM, LSP e server MCP selezionati dallo sviluppatore alle codebase locali su macOS, Linux, Windows, Android e BSD. [1][2]

### Come funziona il terminale interattivo in Crush v1.0.0?

Crush v1.0.0 aggiunge un vero terminale interattivo ancorato sopra l'editor in cui l'agente può interagire con programmi come git commit o gh auth login e gli utenti possono premere ctrl+t in qualsiasi momento per assumere o restituire il controllo della tastiera. [1]

### Come gestisce Crush le sessioni di programmazione lunghe?

La compattazione della v1.0.0 conserva letteralmente la parte più recente della conversazione (per impostazione predefinita il 15% della finestra di contesto), riassume i turni precedenti, riduce i vecchi output degli strumenti e salva la trascrizione completa in un file. [1][4]

### Quale licenza adotta Crush v1.0.0?

Crush v1.0.0 utilizza la Functional Source License 1.1 con MIT Future License (FSL-1.1-MIT), in base alla quale ogni versione pubblicata consente anche l'applicazione dei termini MIT due anni dopo il rilascio. [6]

## Frasi citabili

- Charmbracelet ha rilasciato Crush v1.0.0 il 10 dicembre 2026 (15:43 UTC) come agente di programmazione IA da terminale multipiattaforma collegato staticamente. [1][2]
- Crush v1.0.0 ha introdotto un terminale interattivo ancorato sopra l'editor con passaggio del controllo della tastiera tramite ctrl+t tra l'agente di programmazione e l'utente. [1]
- Crush supporta il cambio di modello a metà sessione tra più provider, il contesto LSP, i server MCP (http, stdio, sse) e la compattazione di sessione con conservazione della coda. [1][2][4]
- Crush v1.0.0 è distribuito sotto licenza FSL-1.1-MIT, che concede i termini della licenza MIT a una versione due anni dopo la sua pubblicazione. [6]

## Cronologia

- 2026-12-10: Charmbracelet pubblica Crush v1.0.0 su GitHub (15:43 UTC), introducendo terminali interattivi, compattazione con conservazione della coda e il sito di documentazione crush.charm.land. [1][3]

## Fonti

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). pubblicato 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (verificato 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). pubblicato 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (verificato 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (verificato 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (verificato 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (verificato 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). pubblicato 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (verificato 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (verificato 2026-12-13; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Crush (Charm)." Versione 36d49588, 2026-12-13. https://mimirwiki.com/it/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/it/wiki/charm-crush](https://mimirwiki.com/it/wiki/charm-crush)
