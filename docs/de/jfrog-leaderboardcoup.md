---
title: "LeaderboardCoup"
subtitle: "Malware-Kampagne in der Lieferkette, die skills.sh mit rund 10.000 gefälschten KI-Agent-Skills überflutet"
canonical_url: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
language: de
page_class: entity
revision_sha256: a70fd54583b9fb410d6876e928e642a3aa97e6e730a5694f96fcd048202ad6a5
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> Die Kampagne kombinierte 3.778 gefälschte Skills auf 33 surge.sh-Seiten (rund 101 Mio. scheinbar künstliche Installationen, davon 216.379 beim Top-Skill) mit 6.247 Skills in 488 GitHub-Repositories mit dem Suffix „-kit“. In mitgelieferten node_modules versteckte Loader legen dxgibudget.exe unter Windows oder unter Linux mit eingebundenem C:-Laufwerk (WSL, Docker, VM) ab. Der Infostealer entwendet Browser-Passwörter, Krypto-Wallets sowie Steam- und Roblox-Sitzungen und ermittelt die Command-Server über einen Ethereum-Smart-Contract. Bis zum 22. Dezember entfernte skills.sh die surge.sh-Einträge und GitHub löschte die -kit-Repositories, die surge.sh-Seiten blieben jedoch online.

LeaderboardCoup ist eine Angriffskampagne auf die Software-Lieferkette, die JFrog Security Research am 21. Dezember 2026 offengelegt hat. Rund 10.000 bösartige Skills für KI-Coding-Agenten überfluteten die Bestenlisten der Registry skills.sh und lieferten über versteckte JavaScript-Loader einen zweistufigen Infostealer für Windows (dxgibudget.exe) aus.

**Auch bekannt als:** LeaderboardCoup-Kampagne, skills.sh-Infostealer, dxgibudget.exe

## Wichtige Fakten

- **Offengelegt:** 21. Dez. 2026 (aktualisiert 22. Dez.) [1]
- **Zielregistry:** skills.sh (KI-Agent-Skills) [1]
- **Umfang der Kampagne:** rund 10.000 Skills (3.778 + 6.247) [1]
- **Primäre Nutzlast:** dxgibudget.exe (Windows-Infostealer) [1]
- **Snyk-API-Prüfung:** >200 wiederhergestellte Skills als kritisch eingestuft (Stand 2026-12-22) [2]

## Grunddaten

- **Kampagnenname:** LeaderboardCoup [1]
- **Entdeckt von:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **Offenlegungsdatum:** 21. Dezember 2026 (aktualisiert 22. Dezember) [1]
- **Zielplattform:** skills.sh (Agent-Skills-Ökosystem) [4]
- **Anzahl gefälschter Skills:** 3.778 (surge.sh) + 6.247 (GitHub -kit) [1]
- **Künstliche Installationen:** rund 101 Mio. insgesamt; 216.379 beim Top-Skill [1]
- **Malware-Artefakte:** dxgibudget.exe, icmhost.exe (%LOCALAPPDATA%) [1]
- **Betroffene Systeme:** Windows; Linux mit eingebundenem C:-Laufwerk (WSL/Docker/VM) [1]

## Umfang und Entdeckung von LeaderboardCoup

**LeaderboardCoup** wurde von **JFrog Security Research** (Autoren: Yair Benamou und David Cohen) aufgedeckt, ausgehend von einem einzelnen bösartigen Skill namens `security-audit`, und am **21. Dezember 2026** öffentlich offengelegt (aktualisiert am 22. Dezember).[1][2][3] Ziel war **`skills.sh`**, ein Verzeichnis wiederverwendbarer Skills für KI-Coding-Agenten, das auf der Spezifikation Agent Skills (`SKILL.md`) basiert.[4][5][6]

JFrog zählte rund **10.000 bösartige Skills**: **3.778** gefälschte Skills, gehostet auf **33 kostenlosen `surge.sh`-Seiten** (mit etwa **101 Mio.** scheinbar künstlichen Installationen, davon **216.379** allein beim Top-Eintrag), sowie **6.247** Skills in **488 GitHub-Repositories**, deren Name auf `-kit` endet.[1] JFrog untersuchte Hilfsdateien in **349** dieser GitHub-Repositories (**4.628 Skills**) und bestätigte, dass jede untersuchte Datei den Loader enthielt.[1] Bösartige Klone populärer Titel brachten die Kampagne an die Spitze der Hot- und Trending-Listen, darunter auf Platz 1 der Trending-Liste der Skill `vercel-react-best-practices`.[1]

## LeaderboardCoup-Loader und Windows-Nutzlast

Statt eine klassische Paket-Registry zu kompromittieren, weist die `SKILL.md` des Skills den Coding-Agenten an, ein mitgeliefertes Einstiegsskript auszuführen (etwa `validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs` oder `inspect-schema.mjs`).[1][2] Ein JavaScript-Loader, der in einem mitgelieferten **`node_modules`**-Paket verborgen ist (`oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig` oder `ast-boundary-linter`), entpackt und lädt **`dxgibudget.exe`** herunter (sowie `icmhost.exe`, über 3 MB groß, in `%LOCALAPPDATA%`).[1][2]

Der zweistufige **Windows-Infostealer** entwendet gespeicherte Browser-Passwörter und Cookies, Daten von Krypto-Wallet-Erweiterungen sowie **Steam- und Roblox-Sitzungen**.[1] Er erstellt Relay-Listen aus zwei fest codierten Cloudflare-Tunneln und `surge.sh`-Hosts, kennzeichnet Anfragen mit dem HTTP-Header `X-Oxc-Client: oxc-0.4.2-matrix`, fragt **`rpc.mevblocker.io`** ab, um die Adresse seines Command-Servers aus einem **Ethereum-Smart-Contract** zu lesen, und entfernt Zeilen mit `m1xed[.]onl` aus der Windows-Datei `hosts`, wenn auf `127.0.0.1:443` nichts lauscht.[1] Auf **macOS oder gewöhnlichem Linux** beendet sich der Loader, ohne etwas auszuführen, **es sei denn, ein Windows-Laufwerk `C:` ist eingebunden**, und zwar über WSL, Docker oder eine VM.[1]

## Abweichende Scanner-Bewertungen bei LeaderboardCoup

Am 21. Dezember 2026 hielt JFrog die Audit-Abzeichen fest, die auf `skills.sh` über drei Scanner hinweg angezeigt wurden:[1]

| Gruppe (gelesene Skills) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| GitHub `-kit` (6.247) | Safe 6.066 / Verdächtig 172 / Bösartig 5 / Keine 4 | Safe 4.212 / Verdächtig 461 / Bösartig 628 / Keine 946 | Safe 3.383 / Verdächtig 118 / Bösartig 2.117 / Keine 629 |
| `surge.sh`-Hosts (3.778) | Kein Audit | Kein Audit | Kein Audit |

Keines der 3.778 `surge.sh`-Skills trug ein Audit-Abzeichen, und bösartige Bewertungen entfernten die GitHub-`-kit`-Skills nicht aus den Rankings.[1] Am **22. Dezember 2026** erklärte **Snyk**, die eigene Scanning-API markiere **jeden wiederhergestellten Kampagnen-Skill (bisher mehr als 200) als kritisch**. Zusammen mit Vercel/`skills.sh` untersuche man, warum viele Kampagnenseiten bei Snyk eine Bewertung als Safe zeigten.[2] Snyk wies außerdem darauf hin, dass Registry-Abzeichen Momentaufnahmen sind, und verwies auf die frühere Studie ToxicSkills (76 bösartige Nutzlasten in 3.984 Skills).[2]

## Reaktion und Gegenmaßnahmen bei LeaderboardCoup

In JFrogs Update vom **22. Dezember 2026** wurden **`surge.sh`-Skills aus den Listings von `skills.sh` entfernt**, nachdem Vercel reagiert und eine Sicherheitsmitteilung veröffentlicht hatte, **die `surge.sh`-Seiten selbst blieben jedoch online**.[1] GitHub entfernte die `-kit`-Repositories und die Owner-Konten. Einige Einträge sind deshalb noch in den Trending- und Hot-Listen sichtbar, lassen sich aber nicht mehr installieren.[1]

Das Entfernen von Registry-Einträgen bereinigt lokale Rechner nicht.[1] Sicherheitsteams, die sich an Rahmenwerken wie dem **NIST Cybersecurity Framework** und den **OWASP Top 10** orientieren, wird empfohlen, die Skill-Ordner `.agents`, `.claude` und `.cursor` zu prüfen, in Skills mitgelieferte `node_modules` als verdächtig zu behandeln sowie DNS- und Proxy-Logs auf `X-Oxc-Client` und auffälligen Verkehr zu `rpc.mevblocker.io` zu untersuchen. Auf betroffenen Windows-Rechnern (oder Linux-Systemen mit eingebundenem Windows-Laufwerk) sollte man den Host isolieren, Passwörter, Sitzungen, API-Schlüssel und Krypto-Wallets von einem sauberen Gerät aus erneuern und **Windows neu installieren**.[1][2][7][8]

## Ungeklärte Punkte bei LeaderboardCoup

Stand 22. Dezember 2026 bleiben in öffentlichen Berichten ungeklärt: die **Zuordnung zu einem Bedrohungsakteur**, die **bestätigte Zahl realer Opfer und finanzieller Schäden**, die **übrigen 139 nicht untersuchten GitHub-`-kit`-Repositories**, die vor einer Prüfung durch JFrog gelöscht wurden, der **Status der Entfernung der noch erreichbaren `surge.sh`-Hosts** sowie die **endgültige Ursache der abweichenden Bewertungen von Snyk und `skills.sh`**.[1][2]

## Häufig gestellte Fragen

### Was ist LeaderboardCoup?

LeaderboardCoup ist eine Malware-Kampagne in der Lieferkette, die JFrog am 21. Dezember 2026 offengelegt hat. Sie überflutete die Registry skills.sh für KI-Agent-Skills mit rund 10.000 bösartigen Skills, um einen Windows-Infostealer zu verbreiten. [1][3]

### Sind Entwickler unter macOS und Linux von LeaderboardCoup betroffen?

Unter macOS oder gewöhnlichem Linux ohne eingebundenes Windows-Laufwerk beendet sich der Loader, ohne etwas auszuführen. JFrog empfiehlt dennoch, den Skill zu entfernen. Betroffen sind Linux-Umgebungen unter WSL, Docker oder in einer VM mit eingebundenem Windows-Laufwerk C:. [1]

### Was stiehlt dxgibudget.exe?

Der zweistufige Windows-Infostealer entwendet Browser-Passwörter und Cookies, Daten von Krypto-Wallet-Erweiterungen sowie Steam- und Roblox-Sitzungen. Die Angaben zur Steuerung liest er aus einem Ethereum-Smart-Contract. [1]

### Warum zeigten einige bösartige Skills auf skills.sh eine Snyk-Bewertung als „Safe“?

Snyk erklärte am 22. Dezember 2026, die eigene Scanning-API markiere alle mehr als 200 wiederhergestellten Kampagnen-Skills als kritisch. Zusammen mit Vercel untersuche man, warum die Seiten von skills.sh dennoch Safe-Bewertungen anzeigten. [2]

### Was sollte man tun, wenn ein Kampagnen-Skill unter Windows ausgeführt wurde?

Den Rechner isolieren, %LOCALAPPDATA% auf dxgibudget.exe und icmhost.exe prüfen, Browser-Passwörter, Sitzungen, API-Token und Krypto-Wallets von einem sauberen Gerät aus erneuern, Skills aus den Ordnern .agents, .claude und .cursor entfernen und Windows neu installieren. [1]

## Zitierfähige Sätze

- JFrog hat LeaderboardCoup am 21. Dezember 2026 offengelegt und 3.778 gefälschte Skills auf 33 surge.sh-Seiten sowie 6.247 Skills in 488 GitHub-`-kit`-Repositories identifiziert. [1][2]
- Die surge.sh-Skills verzeichneten rund 101 Mio. scheinbar künstliche Installationen, mit einem Höchstwert von 216.379 für einen einzelnen Skill. [1]
- Ein JavaScript-Loader, der in mitgelieferten node_modules verborgen ist, lädt dxgibudget.exe herunter, einen zweistufigen Windows-Infostealer, der es auf Browser, Krypto-Wallets, Steam und Roblox abgesehen hat. [1][2]
- Die Nutzlast beendet sich auf macOS und gewöhnlichem Linux ohne Wirkung, sofern nicht ein Windows-Laufwerk C: über WSL, Docker oder eine VM eingebunden ist. [1]
- Alle 3.778 surge.sh-Skills hatten auf skills.sh kein Audit-Ergebnis. Snyk meldete am 22. Dezember, die eigene API markiere über 200 wiederhergestellte Skills als kritisch, während man die abweichende Safe-Bewertung untersuche. [1][2]
- Bis zum 22. Dezember 2026 entfernte skills.sh die surge.sh-Einträge und GitHub löschte die -kit-Repositories, die surge.sh-Seiten selbst blieben jedoch online. [1]

## Zeitleiste

- 2026-12-21: JFrog Security Research veröffentlicht LeaderboardCoup mit Details zu rund 10.000 bösartigen Skills auf skills.sh. [1][3]
- 2026-12-22: JFrog meldet im Update, dass surge.sh-Einträge von skills.sh entfernt und GitHub-`-kit`-Repositories gelöscht wurden, während die surge.sh-Seiten online bleiben. [1]
- 2026-12-22: Snyk meldet, die eigene API markiere über 200 wiederhergestellte Kampagnen-Skills als kritisch, und untersucht die abweichende Safe-Bewertung auf skills.sh. [2]

## Quellen

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. veröffentlicht 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (geprüft 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. veröffentlicht 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (geprüft 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (geprüft 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (geprüft 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (geprüft 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (geprüft 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (geprüft 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (geprüft 2026-12-22; tier 1: government or public registry)

## Diese Seite zitieren

Mimirwiki. "LeaderboardCoup." Version a70fd545, 2026-12-22. https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup)
