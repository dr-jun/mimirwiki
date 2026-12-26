---
title: "Freenet (Freenet 1.0)"
subtitle: "Rust-basierte dezentrale Peer-to-Peer-Webplattform, veröffentlicht als v1.0.0 am 25. Dezember 2026, unabhängig vom älteren Java-basierten Hyphanet"
canonical_url: https://mimirwiki.com/de/wiki/freenet
language: de
page_class: entity
revision_sha256: e301e1a36a982631c69ed8eff74b91d9ca7b457393fa6db9a2cfef248f6fa620
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/freenet.md
  txt: https://mimirwiki.com/de/wiki/freenet.txt
  json: https://mimirwiki.com/de/wiki/freenet.json
  jsonld: https://mimirwiki.com/de/wiki/freenet.jsonld
translations:
  en: https://mimirwiki.com/wiki/freenet
  ko: https://mimirwiki.com/ko/wiki/freenet
  ja: https://mimirwiki.com/ja/wiki/freenet
  zh: https://mimirwiki.com/zh/wiki/freenet
  es: https://mimirwiki.com/es/wiki/freenet
  fr: https://mimirwiki.com/fr/wiki/freenet
  pt: https://mimirwiki.com/pt/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  it: https://mimirwiki.com/it/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/de/wiki/freenet](https://mimirwiki.com/de/wiki/freenet)

# Freenet (Freenet 1.0)

> Mit dem Release am 25. Dezember 2026 (freenet-core v1.0.0) ermöglicht Freenet 1.0 nutzerbetriebenen Knoten, gemeinsam Bandbreite, Speicher und Rechenleistung bereitzustellen, um im Browser zugängliche Echtzeitanwendungen ohne zentrale Server zu betreiben. Zum Start gelistete Anwendungen umfassen River (Gruppenchat), Atlas (Verzeichnis mit über 180 Apps und Publikationen), Delta, freenet-git, Fora, Freebird und FreeHole. Anders als Hyphanet (das ursprüngliche Freenet) garantiert die neue Rust-Architektur keine starke Anonymität auf Netzwerkebene. Web-Gateways wie river.freenet.org und atlas.freenet.org warnen, dass Schlüssel verschlüsselt auf dem Gateway-Server liegen, während volle Privatsphäre einen lokalen Knoten erfordert. Unabhängige Sicherheitsaudits und große Benchmarks sind bislang unbestätigt.

Freenet (v1.0.0, Kern-Repository freenet/freenet-core) ist eine in Rust geschriebene, unter der AGPL lizenzierte dezentrale Peer-to-Peer-Plattform, die am 25. Dezember 2026 von Ian Clarke als serverfreie Alternative zum World Wide Web für Echtzeitanwendungen veröffentlicht wurde. Sie löst den früheren Codenamen Locutus ab und ist getrennt vom ursprünglichen, 1999 gestarteten Java-basierten anonymen Datenspeicher, der unabhängig unter dem Namen Hyphanet weitergeführt wird.

**Auch bekannt als:** Freenet 1.0, freenet-core, Locutus

## Wichtige Fakten

- **Aktuelle Version:** v1.0.0 (25. Dezember 2026, Ende der Alpha-Phase) [6]
- **Sprache & Lizenz:** Rust / AGPLv3 (Apps auf Freenet müssen nicht unter der AGPL stehen) [1]
- **GitHub-Resonanz:** 3.229 Stars, 205 Forks, 44 Watchers (Stand: 26. Dez. 2026) (Stand 2026-12-26) [5]
- **Hauptanwendungen:** River, Atlas (>180 Einträge), Delta, freenet-git [3]
- **Trennung vom Altprojekt:** Ursprüngliches Java-Freenet (1999) wurde 2023 in Hyphanet umbenannt [10]
- **Plattformen:** Windows, macOS, Linux, Docker, Nix (noch keine mobile App) [6]

## Grunddaten

- **Gründer:** Ian Clarke (Freenet Project Inc., gemeinnützige 501(c)(3)-Organisation) [3]
- **Kern-Repository:** github.com/freenet/freenet-core [5]
- **Früherer Codename:** Locutus (bis 2023) [1]
- **Kernlizenz:** GNU Affero General Public License (AGPLv3) [1]
- **Release v1.0.0:** 25. Dezember 2026 (15:58 UTC) [6]
- **Ursprüngliches Schwesterprojekt:** Hyphanet (ursprüngliches Java-basiertes Freenet) [10]
- **Unterstützte Clients:** Webbrowser oder native Apps über die Freenet-API [3]
- **Mobilunterstützung:** Noch keine (Stand: v1.0.0) [6]

## Veröffentlichung von Freenet 1.0 und serverfreies Peer-to-Peer-Design

Am **25. Dezember 2026** kündigte Gründer Ian Clarke die Veröffentlichung von **Freenet 1.0** an (`freenet/freenet-core` `v1.0.0`, womit die Alpha-Phase nach einem Jahr Live-Netzwerkbetrieb endete).[3][6] Neu entwickelt in **Rust** unter der **AGPLv3**-Lizenz (`freenet-core` verzeichnete am 26. Dezember 2026 **3.229 Stars**, **205 Forks** und **44 Watchers**, ergänzt durch `freenet/web` mit 369 Stars), fungiert Freenet als dezentrale Rechen- und Anwendungsschicht statt als statischer Dateispeicher.[1][2][5][7]

Jeder Nutzer, der einen Knoten (Node) betreibt, stellt einen kleinen Teil an Bandbreite, Speicherplatz und Rechenleistung bereit, sodass Anwendungen ohne zentralen Server oder Eigentümer über die Peers verteilt bleiben.[3] Der Zugriff auf Apps erfolgt über gängige Webbrowser oder native Clients, die die Freenet-API aufrufen; Version `1.0` sichert dabei **Abwärtskompatibilität** für bereits bereitgestellte Contract- und Delegate-Schnittstellen zu.[3] Das Release `v1.0.0` liefert Desktop-Installationsprogramme für **Windows (`freenet.exe`), macOS (`Freenet.dmg`) und Linux** sowie Anleitungen für Docker und Nix, weist jedoch darauf hin, dass es **noch keine mobile App** gibt.[6]

## Anwendungen (River, Atlas, Delta, freenet-git) und Vertrauensgrenze bei Gateways

Die offizielle Website von Freenet und die Ankündigung zum Start heben bereits im Netzwerk laufende Peer-to-Peer-Anwendungen hervor:[3][4]

- **River**: Dezentraler Gruppenchat, der sich wie Signal oder WhatsApp anfühlen soll, jedoch ohne zentralen Betreiber auskommt.[3][4]
- **Atlas**: Netzwerkinterne Verzeichnisplattform mit **mehr als 180** gelisteten Apps, Blogs und Publikationen.[3]
- **Delta & freenet-git**: Hervorgehoben neben Community-Anwendungen wie Foren/Imageboards (`Fora`), Spielen (`FreeChess`, `VoxRedux`), kollaborativen Zeichenflächen (`FreePlace`), verschlüsseltem Dateitransfer (`FreeHole`), Microblogging (`Freebird`) und Suche (`clover-search`).[3][4]

Gehostete Web-Gateways ermöglichen es Besuchern, Anwendungen vor der Installation eines eigenen Knotens auszuprobieren. Sowohl **`atlas.freenet.org`** als auch **`river.freenet.org`** blenden jedoch ausdrückliche Warnhinweise ein, dass Daten und Kontozugangsschlüssel verschlüsselt auf dem jeweiligen Server gespeichert werden (**"Stored encrypted on this server. Install Freenet for full privacy."**), wobei Atlas darauf hinweist, dass der Betreiber des Gateways den serverseitig gespeicherten Zugangsschlüssel auslesen kann.[6][8][9]

## Abgrenzung zum ursprünglichen Freenet (Hyphanet)

Unabhängige Technologieberichte (OpenNET) sowie die Website des ursprünglichen Entwicklerteams betonen, dass **Freenet 1.0** und **Hyphanet** trotz gemeinsamer Wurzeln eigenständige, voneinander getrennte Systeme sind.[1][10]

| Merkmal | Hyphanet (ursprüngliches Freenet, 1999) | Freenet 1.0 (früherer Codename Locutus) |
| --- | --- | --- |
| Programmiersprache | Java [1] | Rust (`freenet-core`, AGPLv3) [1][2] |
| Hauptfokus | Zensurresistenter anonymer Datenspeicher & statische Seiten (Opennet / Friend-to-Friend) [1][10] | Dezentrale Echtzeit-Webanwendungen & verteilte Berechnung [1][3] |
| Namenswechsel | 2023 in Hyphanet umbenannt [10] | Übernahm 2023 den Namen Freenet von Locutus [1][10] |
| Anonymitätsmodell | Starker Schutz von Privatsphäre und Anonymität [10] | Garantiert **keine** starke Anonymität auf Netzwerkebene [1] |

## Experimenteller Status, Sicherheitsaudits und unbestätigte Benchmarks

Sowohl der Blogbeitrag vom 25. Dezember als auch die Veröffentlichungshinweise zu `v1.0.0` weisen ausdrücklich darauf hin, dass `1.0` das Ende der Alpha-Phase und keine fertige Software markiert: Freenet enthalte weiterhin Fehler (**"still has bugs"**), bleibe in vielerlei Hinsicht **"experimental"** (experimentell) und benötige eine breitere Nutzung unter realen Bedingungen, um Routing- und Synchronisationsprobleme aufzudecken.[3][6] Mit Stand vom 26. Dezember 2026 sind weder der Abschluss eines **unabhängigen externen Sicherheitsaudits** noch **groß angelegte Benchmarks zu Netzwerkleistung oder Latenz** bestätigt.[3][6]

## Häufig gestellte Fragen

### Worin unterscheidet sich Freenet 1.0 vom älteren Freenet (heute Hyphanet)?

Es handelt sich um getrennte Codebasen und Architekturen. Der ursprüngliche Java-basierte anonyme Datenspeicher von 1999 wurde 2023 in Hyphanet umbenannt, während Freenet 1.0 (früher Codename Locutus) eine Neuentwicklung in Rust für dezentrale Echtzeit-Webanwendungen ist, die keine starke Anonymität auf Netzwerkebene garantiert. [1][10]

### Wie funktionieren Anwendungen wie River ohne zentrale Server?

Jeder Nutzer mit einem Freenet-Knoten stellt Bandbreite, Speicherplatz und Rechenleistung bereit, sodass Anwendungen verteilt über die teilnehmenden Peers statt auf Unternehmens-Cloud-Servern laufen. Version 1.0 sichert Abwärtskompatibilität für bereitgestellte Contract- und Delegate-Schnittstellen zu. [3]

### Welcher Datenschutzunterschied besteht zwischen Web-Gateways und einem lokalen Freenet-Knoten?

Gehostete Gateways wie river.freenet.org und atlas.freenet.org speichern den Zugangsschlüssel verschlüsselt auf dem Gateway-Server, wodurch der Gateway-Betreiber diese Vertrauensgrenze kontrolliert. Für volle Peer-to-Peer-Privatsphäre ist die lokale Installation von Freenet erforderlich. [6][8][9]

### Was sind River, Atlas, Delta und freenet-git?

Sie sind zentrale Anwendungen und Komponenten des Freenet-Ökosystems: River ist ein dezentraler Gruppenchat, Atlas ein netzwerkinternes Verzeichnis mit über 180 Apps und Publikationen, und Delta sowie freenet-git werden neben Community-Apps wie Fora, Freebird und FreeHole aufgeführt. [3][4]

### Ist Freenet 1.0 produktionsreif gehärtet und für Mobilgeräte verfügbar?

Nein. Version v1.0.0 beendet die Alpha-Phase für Windows, macOS, Linux, Docker und Nix, aber es gibt noch keine mobile App. Ian Clarke beschreibt die Plattform weiterhin als experimentell und fehlerbehaftet; unabhängige Sicherheitsaudits und groß angelegte Benchmarks sind bislang unbestätigt. [3][6]

## Zitierfähige Sätze

- Freenet 1.0 (freenet/freenet-core v1.0.0) startete am 25. Dezember 2026 als Rust-basierte, unter AGPLv3 lizenzierte dezentrale Peer-to-Peer-Plattform für serverfreie Echtzeitanwendungen. [1][2][3][6]
- Freenet 1.0 (früher Codename Locutus) ist getrennt vom ursprünglichen Java-basierten Freenet von 1999, das als Hyphanet weitergeführt wird; Freenet 1.0 garantiert keine Anonymität auf Netzwerkebene. [1][10]
- Zu den zum Start gelisteten Ökosystem-Anwendungen gehören River (Gruppenchat), Atlas (Verzeichnis mit über 180 Apps/Publikationen), Delta und freenet-git, zugänglich über Browser oder native API-Clients. [3][4]
- Die gehosteten Gateways river.freenet.org und atlas.freenet.org warnen, dass Kontoschlüssel verschlüsselt auf dem Gateway-Server gespeichert werden, und verweisen Nutzer für volle Privatsphäre auf eine lokale Freenet-Installation. [6][8][9]
- Stand 26. Dezember 2026 bietet Freenet 1.0 keine mobile App, wird vom Gründer weiterhin als experimentell und fehlerbehaftet beschrieben und verfügt über keine bestätigten unabhängigen Sicherheitsaudits oder groß angelegten Leistungsbenchmarks. [3][6]

## Zeitleiste

- 1999: Das ursprüngliche Freenet-Projekt startet als dezentraler anonymer Datenspeicher. [1][10]
- 2023: Das Team des ursprünglichen Java-Freenet benennt sein Netzwerk in Hyphanet um, während die neue Rust-Neuentwicklung (Codename Locutus) den Namen Freenet übernimmt. [1][10]
- 2026-12-25: Ian Clarke veröffentlicht Freenet 1.0 (freenet/freenet-core v1.0.0), beendet die Alpha-Phase und sagt Abwärtskompatibilität für Contracts zu. [3][6]
- 2026-12-26: OpenNET und XERJ berichten über Freenet 1.0; freenet-core erreicht 3.229 GitHub-Stars. [1][2][5]

## Quellen

1. Freenet 1.0 release news. OpenNET. veröffentlicht 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (geprüft 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. veröffentlicht 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (geprüft 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. veröffentlicht 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (geprüft 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (geprüft 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (geprüft 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. veröffentlicht 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (geprüft 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (geprüft 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (geprüft 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (geprüft 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (geprüft 2026-12-26; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Freenet (Freenet 1.0)." Version e301e1a3, 2026-12-26. https://mimirwiki.com/de/wiki/freenet
---

Canonical page: [https://mimirwiki.com/de/wiki/freenet](https://mimirwiki.com/de/wiki/freenet)
