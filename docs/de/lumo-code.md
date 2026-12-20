---
title: "Lumo Code"
subtitle: "Quelloffener KI-Programmieragent für das Terminal mit Schwerpunkt Datenschutz, entwickelt vom Schweizer Unternehmen Proton"
canonical_url: https://mimirwiki.com/de/wiki/lumo-code
language: de
page_class: entity
revision_sha256: 4c24ec2ff7b566f56f46a0c280476e45638f176847679249e4f23baed1f83839
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/lumo-code.md
  txt: https://mimirwiki.com/de/wiki/lumo-code.txt
  json: https://mimirwiki.com/de/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/de/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/de/wiki/lumo-code](https://mimirwiki.com/de/wiki/lumo-code)

# Lumo Code

> Proton stellte Lumo Code am 10. Dezember 2026 vor. Der quelloffene KI-Programmieragent für das Terminal setzt auf Infrastruktur in der Schweiz und der EU, verschlüsselte Sitzungssynchronisierung ohne Zugriff des Anbieters und strenge Berechtigungskontrollen. Er unterstützt Protons Standardmodell Lumo 2.0 Max (mit 50 US-Dollar monatlichem API-Guthaben bei Lumo Ultra), eigene API-Schlüssel für OpenAI und OpenRouter sowie lokale Server wie Ollama und LM Studio.

Lumo Code ist ein quelloffener KI-Programmieragent für das Terminal, den das Schweizer Unternehmen Proton am 10. Dezember 2026 zusammen mit der OpenAI-kompatiblen Lumo API vorgestellt hat. Unter macOS, Windows und Linux liest, bearbeitet und testet er Projektcode und bietet Freigabemodi, die Überprüfung signierter Sitzungsprotokolle und eine verschlüsselte Synchronisierung mit dem Benutzerkonto.

**Auch bekannt als:** Proton Lumo Code, 루모 코드

## Wichtige Fakten

- **Entwickler:** Proton AG (Schweiz) [1]
- **Ankündigungsdatum:** 2026-12-10 [1]
- **Plattformen:** macOS, Windows, Linux (Terminal und Editoren mit ACP-Unterstützung) [1]
- **Standardmodell:** Lumo 2.0 Max (auch mit eigenen API-Schlüsseln oder lokalen Servern nutzbar) [1]
- **Berechtigungsmodi:** ask (Standard), auto-edit, plan, yolo [5]

## Grunddaten

- **Produktname:** Lumo Code [2]
- **Entwickler:** Proton AG (Schweiz) [1]
- **Veröffentlichungsdatum:** 10. Dezember 2026 [1]
- **Vertrieb:** Quelloffen (Installation über die Kommandozeile) [2]
- **Infrastruktur (Lumo-Modelle):** Schweiz und EU [1]
- **Integrierte Anbieter:** lumo, openai, openrouter, ollama, lmstudio, mock [3]
- **Enthaltenes API-Guthaben:** 50 US-Dollar pro Monat bei Lumo Ultra [1]
- **Sitzungsüberprüfung:** Per Hashwert verkettetes, mit Ed25519 signiertes Protokoll (lumo verify) [7]

## Überblick über Lumo Code und Veröffentlichung im Dezember 2026

Das Schweizer Datenschutzunternehmen Proton veröffentlichte am 10. Dezember 2026 **Lumo Code** und die **Lumo API**. Damit stellte es intern entwickelte Werkzeuge für die Softwareentwicklung als quelloffene Software für macOS, Windows und Linux bereit.[1] Lumo Code arbeitet in einem Projektverzeichnis und lässt sich auch in Editoren mit Unterstützung für das Agent Client Protocol wie Zed einsetzen. Es liest Dateien, bearbeitet Code, führt Befehle und Tests aus, liest Projektanweisungen aus `AGENTS.md` oder `CLAUDE.md` und bindet externe Dienste wie GitHub, Slack, Jira, Sentry und Proton Mail über Server für das Model Context Protocol (MCP) an.[1] Es gehört damit zur selben Kategorie wie Agenten wie [OpenAI Codex](https://mimirwiki.com/de/wiki/openai-codex), [Cursor](https://mimirwiki.com/de/wiki/cursor) und [Sakana Code](https://mimirwiki.com/de/wiki/sakana-code).

Proton bietet Lumo Code zusammen mit der OpenAI-kompatiblen Lumo API an. Laut Proton enthält **Lumo Ultra** ein **monatliches API-Guthaben von 50 US-Dollar**, das sich Lumo Code und eigene Anwendungen teilen.[1][2]

## Modellanbieter, Tarife und Verschlüsselung bei Lumo Code

Laut Proton werden Anfragen an Lumo-Modelle (standardmäßig `Lumo 2.0 Max`) auf Infrastruktur in der Schweiz und der EU verarbeitet und nie für das Modelltraining verwendet. Zwischen dem Client und Lumo kommt Protons U2L-Ende-zu-Ende-Verschlüsselung zum Einsatz.[1][3] Die direkte Anmeldung mit einem Proton-Konto ist bei Lumo Ultra, den Lumo-Geschäftstarifen und Proton Visionary möglich. In allen Lumo-Tarifen lassen sich eigene API-Schlüssel oder lokale Server konfigurieren. Unterstützt werden unter anderem `openai`, `openrouter`, `ollama`, `lmstudio` und der Offline-Modus `mock`.[3]

Anfragen an externe Anbieter sind **nicht** U2L-verschlüsselt und unterliegen den Datenschutzbestimmungen des jeweiligen Anbieters.[3] Ein optionaler **Datenschutzmodus** ersetzt sensible Zeichenfolgen wie E-Mail-Adressen, Kartennummern und Schlüssel vor dem Versand einer Anfrage lokal durch Platzhalter und setzt die ursprünglichen Werte nach Erhalt der Antwort wieder ein.[2][3]

## Berechtigungsmodi und Freigaben bei Lumo Code

Lumo Code beschränkt den Lese- und Schreibzugriff auf das Projektverzeichnis, aus dem es gestartet wurde. Mit `Shift+Tab` lässt sich zwischen vier Berechtigungsmodi wechseln.[1][5]

| Modus | Liest Dateien | Bearbeitet Dateien | Führt Befehle aus |
| --- | --- | --- | --- |
| `ask` (Standard) | Ja | Nach Rückfrage | Nach Rückfrage |
| `auto-edit` | Ja | Ja | Nach Rückfrage |
| `plan` | Ja | Nein | Nein |
| `yolo` | Ja | Ja | Ja |

Laut Protons Dokumentation erfordern riskante Befehle wie `rm -rf`, `sudo`, `doas`, `curl ... | sh`, `git push --force`, `git reset --hard`, `git clean -fdx`, `git checkout .`, `dd`, `mkfs` und `chmod 777` immer eine Freigabe, auch im Modus `yolo` oder nach Drücken von `a` (für die Sitzung zulassen).[5] Sobald Lumo Code in einer Sitzung externe Inhalte liest, etwa eine Webseite, ein MCP-Ergebnis, Ergebnisse einer Websuche oder die Ausgabe eines Netzwerkbefehls, verlangt es für den Rest der Sitzung eine Freigabe für Shell-Befehle, URL-Abrufe, schreibende oder anderweitig verändernde MCP-Aufrufe sowie Dateiänderungen. Das soll das Risiko von Prompt-Injection-Angriffen mindern. Ausgenommen sind bis zu 20 erneute Abrufe von Links, die unverändert aus einer abgerufenen Seite übernommen wurden.[5] Proton empfiehlt, Lumo Code in einem Container, einer virtuellen Maschine (VM) oder einer isolierten Umgebung in Form eines Entwicklungscontainers auszuführen.[5]

## Sitzungen, Code-Review und signierte Protokolle bei Lumo Code

Lokale Sitzungsprotokolle liegen als **Klartext** unter `~/.lumo/sessions/<project>/`. Alle Personen mit Lesezugriff auf das Benutzerverzeichnis können sie einsehen.[6] Bei Anmeldung mit einem Lumo-Konto werden vollständige Nachrichten auf dem Rechner mit einem Projektschlüssel verschlüsselt und anschließend mit dem Konto synchronisiert, damit sie in Lumo-Apps verfügbar sind. Wird `--no-sync`, `LUMO_NO_SYNC=1` oder `LUMO_API_KEY` verwendet, entfällt die Synchronisierung. Werkzeugausgaben über 8 KB werden in synchronisierten Kopien gekürzt und lokal vollständig gespeichert.[6] Sitzungen lassen sich fortsetzen (`lumo -c`, `lumo -r`) und verzweigen (`/fork`, `/rewind`). Aktive lokale Sitzungen können untereinander Nachrichten austauschen (`/peers`).[6]

Mit `Ctrl+R` oder `/review` öffnet sich eine Vergleichsansicht der Änderungen des Agenten. Sie zeigt die Unterschiede in einer gemeinsamen oder zweispaltigen Ansicht und ermöglicht Kommentare direkt an den Änderungen sowie deren Rücknahme.[7] Jede Sitzung führt ein über Hashwerte verkettetes Protokoll, das mit einem lokalen Ed25519-Schlüssel (`~/.lumo/keys/device.ed25519`) signiert wird. Mit `lumo verify` oder `/verify` lassen sich das Protokoll und die verknüpften Protokolle untergeordneter Agenten überprüfen. Die Prüfung ermittelt außerdem, ob die geschriebenen Dateien noch der Ausgabe des Agenten entsprechen.[7]

## Offene Fragen zu Lumo Code

Alle hier angeführten Angaben zu Technik, Verschlüsselung und Tarifen stammen mit Stand vom 20. Dezember 2026 ausschließlich aus dem offiziellen Blog, den Supportseiten und den Entwicklerleitfäden von Proton.[1][2][3] Unbestätigt bleiben unabhängige Sicherheits- oder Datenschutzaudits, die Protons Angaben zur Verschlüsselung überprüfen, praxisnahe Vergleichstests zur Qualität des erzeugten Codes gegenüber konkurrierenden Agenten sowie mögliche künftige Änderungen daran, welche Abonnements die Nutzung erlauben oder wie hoch das jeweilige API-Guthaben ausfällt.[1][3]

## Häufig gestellte Fragen

### Was ist Lumo Code?

Lumo Code ist ein quelloffener KI-Programmieragent für das Terminal. Das Schweizer Unternehmen Proton veröffentlichte ihn am 10. Dezember 2026 zusammen mit der OpenAI-kompatiblen Lumo API. Er läuft unter macOS, Windows und Linux. [1]

### Wie speichert Lumo Code Sitzungen lokal, und wie synchronisiert es sie?

Lokale Sitzungsprotokolle liegen im Klartext unter ~/.lumo/sessions/<project>/. Kopien für das Benutzerkonto werden vor dem Hochladen lokal mit einem Projektschlüssel verschlüsselt. Werkzeugausgaben über 8 KB werden dabei gekürzt. Die Synchronisierung mit dem Konto lässt sich mit --no-sync, LUMO_NO_SYNC=1 oder LUMO_API_KEY deaktivieren. [6]

### Was passiert, nachdem Lumo Code eine Webseite oder eine externe MCP-Ausgabe gelesen hat?

Um das Risiko von Prompt Injection zu verringern, verlangt Lumo Code für den Rest der Sitzung eine Bestätigung, bevor es Befehle ausführt, URLs abruft, MCP-Werkzeuge mit Schreibzugriff oder anderen verändernden Funktionen aufruft oder Dateien bearbeitet. Das gilt auch in den Modi auto-edit und yolo. Ausgenommen sind bis zu 20 erneute Abrufe von Links, die unverändert aus einer abgerufenen Seite übernommen wurden. [5]

### Wie funktioniert lumo verify?

Jede Sitzung protokolliert Einträge, die über Hashwerte miteinander verkettet und mit einem lokalen Ed25519-Schlüssel (~/.lumo/keys/device.ed25519) signiert sind. lumo verify prüft, ob Einträge verändert oder umsortiert wurden, kontrolliert die verknüpften Protokolle untergeordneter Agenten und überprüft, ob bearbeitete Dateien noch dem entsprechen, was der Agent geschrieben hat. [7]

## Zitierfähige Sätze

- Proton stellte Lumo Code und die OpenAI-kompatible Lumo API am 10. Dezember 2026 als quelloffene Werkzeuge für macOS, Windows und Linux vor. [1]
- Lumo Ultra umfasst 50 US-Dollar monatliches API-Guthaben, das sich Lumo Code und eigene Anwendungen teilen. Unterstützte Tarife ermöglichen die direkte Anmeldung mit einem Proton-Konto. [1][3]
- Laut Proton werden Anfragen an Lumo-Modelle in der Schweiz und der EU verarbeitet, nicht für das Modelltraining verwendet und mit U2L verschlüsselt. Für Aufrufe externer Anbieter gelten deren jeweilige Datenschutzbestimmungen. [1][3]
- Lumo Code bietet vier Berechtigungsmodi (ask, auto-edit, plan, yolo) und verlangt bei Befehlen mit potenziell destruktiven Auswirkungen wie rm -rf, sudo und git push --force immer eine Freigabe. [5]
- Lokale Sitzungsprotokolle unter ~/.lumo/sessions/<project>/ liegen im Klartext vor. Mit dem Konto synchronisierte Kopien werden lokal verschlüsselt. Werkzeugausgaben sind in diesen Kopien auf 8 KB begrenzt. [6]
- Jede Sitzung führt ein über Hashwerte verkettetes Protokoll, das mit einem lokalen Ed25519-Geräteschlüssel signiert und mit lumo verify überprüfbar ist. [7]
- Unabhängige Datenschutzaudits, Vergleichstests zur Qualität des erzeugten Codes und künftige Tarifänderungen sind mit Stand vom 20. Dezember 2026 unbestätigt. [1][3]

## Zeitleiste

- 2026-12-10: Proton kündigt Lumo Code und die Lumo API als quelloffene Produkte zusammen mit Lumo Ultra an (50 US-Dollar monatliches API-Guthaben). [1]

## Quellen

1. Lumo Code and API: Private AI for coding and building. Proton. veröffentlicht 2026-12-10. https://proton.me/blog/lumo-code-api (geprüft 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (geprüft 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (geprüft 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (geprüft 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (geprüft 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (geprüft 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (geprüft 2026-12-20; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Lumo Code." Version 4c24ec2f, 2026-12-20. https://mimirwiki.com/de/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/de/wiki/lumo-code](https://mimirwiki.com/de/wiki/lumo-code)
