---
title: "LeaderboardCoup"
subtitle: "Campagna di malware nella supply chain che inonda skills.sh con circa 10.000 falsi skill per agenti AI"
canonical_url: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
language: it
page_class: entity
revision_sha256: 5026036f832a49595a206cd38544838902b2b061befd3fd182474b911dcab9b9
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> Ha combinato 3.778 skill false ospitate su 33 siti surge.sh (circa 101 milioni di installazioni apparentemente artificiali, di cui 216.379 per la skill più popolare) e 6.247 skill in 488 repository GitHub con suffisso -kit. Loader nascosti nei node_modules inclusi scaricano dxgibudget.exe su Windows o su Linux con unità C: montata (WSL, Docker, VM), rubando password dei browser, wallet di criptovalute e sessioni Steam e Roblox, mentre recuperano i server tramite uno smart contract Ethereum. Il 22 dicembre skills.sh ha rimosso gli elenchi surge.sh e GitHub ha eliminato i repository -kit, ma i siti surge.sh sono rimasti online.

LeaderboardCoup è una campagna di attacco alla supply chain del software, resa pubblica da JFrog Security Research il 21 dicembre 2026, in cui circa 10.000 skill malevole per agenti di codifica AI hanno inondato le classifiche del registro skills.sh, distribuendo un infostealer Windows in due fasi (dxgibudget.exe) tramite loader JavaScript nascosti.

**Noto anche come:** Campagna LeaderboardCoup, Infostealer di skills.sh, dxgibudget.exe

## Fatti chiave

- **Pubblicazione:** 21 dic 2026 (aggiornata il 22 dic) [1]
- **Registro bersaglio:** skills.sh (skill per agenti AI) [1]
- **Portata della campagna:** circa 10.000 skill (3.778 + 6.247) [1]
- **Payload principale:** dxgibudget.exe (infostealer Windows) [1]
- **Verifica tramite API di Snyk:** oltre 200 skill recuperate valutate critiche (al 2026-12-22) [2]

## Dati essenziali

- **Nome della campagna:** LeaderboardCoup [1]
- **Segnalata da:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **Data di pubblicazione:** 21 dicembre 2026 (aggiornata il 22 dicembre) [1]
- **Piattaforma bersaglio:** skills.sh (ecosistema Agent Skills) [4]
- **Numero di skill false:** 3.778 (surge.sh) + 6.247 (GitHub -kit) [1]
- **Installazioni artificiali:** circa 101 milioni in totale; 216.379 per la skill più popolare [1]
- **Artefatti malevoli:** dxgibudget.exe, icmhost.exe (in %LOCALAPPDATA%) [1]
- **Sistemi colpiti:** Windows; Linux con C: montato (WSL/Docker/VM) [1]

## Portata e scoperta di LeaderboardCoup

**LeaderboardCoup** è stata scoperta da **JFrog Security Research** (autori Yair Benamou e David Cohen) partendo da un'unica skill malevola chiamata `security-audit`, e resa pubblica il **21 dicembre 2026** (aggiornata il 22 dicembre).[1][2][3] Il bersaglio era **`skills.sh`**, una directory che distribuisce skill riutilizzabili per agenti di codifica AI basate sulla specifica Agent Skills (`SKILL.md`).[4][5][6]

JFrog ha contato circa **10.000 skill malevole**: **3.778** skill false ospitate su **33 siti `surge.sh` gratuiti** (con circa **101 milioni** di installazioni apparentemente artificiali, di cui **216.379** solo per la voce più popolare) e **6.247** skill in **488 repository GitHub** con suffisso `-kit`.[1] JFrog ha ispezionato i file di supporto in **349** di questi repository GitHub (**4.628 skill**) e ha confermato che ognuno di quelli ispezionati conteneva il loader.[1] I cloni malevoli di titoli popolari hanno spinto la campagna in cima alle classifiche Hot e Trending, incluso il primo posto in tendenza di `vercel-react-best-practices`.[1]

## Loader di LeaderboardCoup e payload per Windows

Invece di compromettere un tradizionale registro di pacchetti, il `SKILL.md` della skill istruisce gli agenti di codifica a eseguire uno script di ingresso incluso (come `validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs` o `inspect-schema.mjs`).[1][2] Un loader JavaScript nascosto in un pacchetto **`node_modules`** incluso (`oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig` o `ast-boundary-linter`) decomprime e scarica **`dxgibudget.exe`** (e `icmhost.exe`, di oltre 3 MB, in `%LOCALAPPDATA%`).[1][2]

L'**infostealer Windows** in due fasi ruba password e cookie salvati nei browser, dati delle estensioni wallet di criptovalute e sessioni **Steam e Roblox**.[1] Costruisce elenchi di relay a partire da due tunnel Cloudflare incorporati nel codice più host `surge.sh`, etichetta le richieste con l'header HTTP `X-Oxc-Client: oxc-0.4.2-matrix`, interroga **`rpc.mevblocker.io`** per leggere l'indirizzo del proprio server di comando da uno **smart contract Ethereum**, ed elimina dal file `hosts` di Windows le righe che menzionano `m1xed[.]onl` se nulla è in ascolto su `127.0.0.1:443`.[1] Su **macOS o Linux standard**, il loader termina senza eseguire nulla, **a meno che un'unità `C:` di Windows non sia montata** tramite WSL, Docker o una VM.[1]

## Discrepanza nelle valutazioni dei scanner per LeaderboardCoup

Il 21 dicembre 2026 JFrog ha registrato i badge di audit mostrati su `skills.sh` per tre scanner:[1]

| Gruppo (skill lette) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| GitHub `-kit` (6.247) | Sicure 6.066 / Sospette 172 / Malevole 5 / Nessuna 4 | Sicure 4.212 / Sospette 461 / Malevole 628 / Nessuna 946 | Sicure 3.383 / Sospette 118 / Malevole 2.117 / Nessuna 629 |
| Host `surge.sh` (3.778) | Nessun audit | Nessun audit | Nessun audit |

Nessuna delle 3.778 skill `surge.sh` aveva un badge di audit, e le valutazioni malevole non hanno rimosso le skill GitHub `-kit` dalle classifiche.[1] Il **22 dicembre 2026**, **Snyk** ha risposto che la propria API di scansione segnalava **ogni skill della campagna recuperata (finora più di 200) come critica**, e ha dichiarato che sta collaborando con Vercel/`skills.sh` per capire perché molte pagine della campagna mostrassero una valutazione “Safe” di Snyk.[2] Snyk ha inoltre avvertito che i badge dei registri sono istantanee puntuali, richiamando la sua precedente ricerca ToxicSkills (76 payload malevoli in 3.984 skill).[2]

## Rimozione e bonifica di LeaderboardCoup

Nell'aggiornamento di JFrog del **22 dicembre 2026**, le **skill `surge.sh` sono state rimosse dagli elenchi di `skills.sh`** in seguito alla risposta di Vercel e al suo bollettino di sicurezza, **anche se i siti `surge.sh` sono rimasti online**.[1] GitHub ha rimosso i repository `-kit` e gli account proprietari, lasciando alcune voci visibili nelle liste Trending/Hot ma non più installabili.[1]

Rimuovere gli elenchi dal registro non pulisce le macchine locali.[1] I team di sicurezza che si allineano a framework come il **NIST Cybersecurity Framework** e la **OWASP Top 10** sono invitati a verificare le cartelle delle skill `.agents`, `.claude` e `.cursor`, a considerare sospetti i `node_modules` inclusi nelle skill, a controllare i log DNS/proxy alla ricerca di `X-Oxc-Client` e di traffico anomalo verso `rpc.mevblocker.io`, e, sulle macchine Windows interessate (o Linux con Windows montato), a isolare l'host, reimpostare password, sessioni, chiavi API e wallet di criptovalute da un dispositivo pulito, e **reinstallare Windows**.[1][2][7][8]

## Elementi non confermati di LeaderboardCoup

Al 22 dicembre 2026, l'**attribuzione all'attore della minaccia**, il **numero confermato di vittime reali e di perdite finanziarie**, le **restanti 139 repository GitHub `-kit` non ispezionate**, eliminate prima che JFrog potesse controllarle, lo **stato di rimozione dei siti `surge.sh` ancora attivi** e la **causa principale della discrepanza tra le valutazioni di Snyk e `skills.sh`** restano non confermati nei report pubblici.[1][2]

## Domande frequenti

### Che cos'è LeaderboardCoup?

LeaderboardCoup è una campagna di malware nella supply chain segnalata da JFrog il 21 dicembre 2026, che ha inondato il registro di skill per agenti AI skills.sh con circa 10.000 skill malevole per distribuire un infostealer Windows. [1][3]

### Gli sviluppatori macOS e Linux sono colpiti da LeaderboardCoup?

Su macOS o Linux standard senza un disco Windows montato, il loader termina senza eseguire nulla, ma JFrog raccomanda comunque di rimuovere la skill. Sono colpite le configurazioni Linux con WSL, Docker o una VM con l'unità C: di Windows montata. [1]

### Che cosa ruba dxgibudget.exe?

L'infostealer Windows in due fasi ruba password e cookie dei browser, dati delle estensioni wallet di criptovalute e sessioni Steam e Roblox, leggendo i dettagli del server di comando e controllo da uno smart contract Ethereum. [1]

### Perché alcune skill malevole mostravano una valutazione Snyk “Safe” su skills.sh?

Il 22 dicembre 2026 Snyk ha dichiarato che la propria API di scansione segnala come critiche tutte le oltre 200 skill della campagna recuperate, e che sta collaborando con Vercel per capire perché le pagine di skills.sh mostrassero valutazioni “Safe”. [2]

### Che cosa deve fare chi ha eseguito una skill della campagna su Windows?

Isolare la macchina, controllare in %LOCALAPPDATA% la presenza di dxgibudget.exe e icmhost.exe, reimpostare da un dispositivo pulito password dei browser, sessioni, token API e wallet di criptovalute, eliminare le skill dalle cartelle .agents/.claude/.cursor e reinstallare Windows. [1]

## Frasi citabili

- JFrog ha segnalato LeaderboardCoup il 21 dicembre 2026, identificando 3.778 skill false su 33 siti surge.sh e 6.247 skill in 488 repository GitHub -kit. [1][2]
- Le skill surge.sh hanno registrato circa 101 milioni di installazioni apparentemente artificiali, con un picco di 216.379 per una singola skill. [1]
- Un loader JavaScript nascosto nei node_modules inclusi scarica dxgibudget.exe, un infostealer Windows in due fasi che prende di mira browser, wallet di criptovalute, Steam e Roblox. [1][2]
- Il payload termina senza danni su macOS e Linux standard, a meno che un'unità C: di Windows non sia montata tramite WSL, Docker o una VM. [1]
- Tutte le 3.778 skill surge.sh non avevano risultati di audit su skills.sh; il 22 dicembre Snyk ha riferito che la propria API segnala come critiche oltre 200 skill recuperate, mentre indaga sulla discrepanza nelle valutazioni Safe. [1][2]
- Al 22 dicembre 2026, skills.sh ha rimosso gli elenchi surge.sh e GitHub ha eliminato i repository -kit, ma i siti surge.sh sono rimasti online. [1]

## Cronologia

- 2026-12-21: JFrog Security Research pubblica LeaderboardCoup, descrivendo circa 10.000 skill malevole su skills.sh. [1][3]
- 2026-12-22: JFrog aggiorna che gli elenchi surge.sh sono stati rimossi da skills.sh e i repository GitHub -kit eliminati, mentre i siti surge.sh restano attivi. [1]
- 2026-12-22: Snyk riferisce che la propria API segnala come critiche oltre 200 skill recuperate della campagna e indaga sulla discrepanza nelle valutazioni Safe di skills.sh. [2]

## Fonti

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. pubblicato 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (verificato 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. pubblicato 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (verificato 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (verificato 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (verificato 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (verificato 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (verificato 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (verificato 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (verificato 2026-12-22; tier 1: government or public registry)

## Cita questa pagina

Mimirwiki. "LeaderboardCoup." Versione 5026036f, 2026-12-22. https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup)
