---
title: "TailRemote"
subtitle: "Kostenloser Remote-Desktop für den Webbrowser"
canonical_url: https://mimirwiki.com/de/wiki/tailremote
language: de
page_class: entity
revision_sha256: 0a1075d1a8e73b8c8c77387cceb6d63b0f28d806bcbfc40010bb5f2d5d29c1e3
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/tailremote.md
  txt: https://mimirwiki.com/de/wiki/tailremote.txt
  json: https://mimirwiki.com/de/wiki/tailremote.json
  jsonld: https://mimirwiki.com/de/wiki/tailremote.jsonld
translations:
  en: https://mimirwiki.com/wiki/tailremote
  ko: https://mimirwiki.com/ko/wiki/tailremote
  ja: https://mimirwiki.com/ja/wiki/tailremote
  zh: https://mimirwiki.com/zh/wiki/tailremote
  es: https://mimirwiki.com/es/wiki/tailremote
  fr: https://mimirwiki.com/fr/wiki/tailremote
  pt: https://mimirwiki.com/pt/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  it: https://mimirwiki.com/it/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/de/wiki/tailremote](https://mimirwiki.com/de/wiki/tailremote)

# TailRemote

> Mit TailRemote lassen sich Computer unter macOS, Windows oder Linux im Webbrowser anzeigen und fernsteuern. Dazu wird eine rund 0,5 MB große Host-Anwendung auf dem Zielcomputer installiert und anschließend ein Link geöffnet oder ein QR-Code gescannt. Das Programm ist kostenlos (AGPL-3.0) und erfordert kein Benutzerkonto. Beide Geräte müssen Tailscale nutzen oder sich im selben lokalen Netzwerk befinden. Die Erstveröffentlichung erfolgte am 2. Dezember 2026; Version 2.5.1 folgte am 26. Dezember.

TailRemote ist ein kostenloses, quelloffenes Remote-Desktop-Programm, mit dem sich ein anderer Computer direkt im Webbrowser anzeigen und steuern lässt. Auf dem zu steuernden Computer wird ein kleines Host-Programm von rund 0,5 MB installiert, auf das von einem anderen Gerät aus ohne separate Viewer-App zugegriffen werden kann. Beide Geräte müssen sich im selben privaten Netzwerk befinden, etwa über Tailscale oder im selben Heim- oder Büronetzwerk.

**Auch bekannt als:** LewisOrton/tailremote, TailRTC

## Wichtige Fakten

- **Preis und Lizenz:** Kostenlos, Open Source (AGPL-3.0), kein Konto erforderlich [1]
- **Größe des Host-Installationsprogramms:** 0,51 MB (macOS), 0,53 MB (Windows), ~0,33 MB (Linux) (Stand 2026-12-29) [2]
- **Anforderung zum Betrachten:** Beliebiger Webbrowser (keine Viewer-App erforderlich) [1]
- **Erstveröffentlichung:** 2. Dezember 2026 [2]
- **Aktuelle Version:** v2.5.1 (26. Dezember 2026) (Stand 2026-12-29) [3]
- **GitHub-Sterne:** 19.875 (29. Dezember 2026) (Stand 2026-12-29) [2]

## Grunddaten

- **Entwickler:** Lewis Orton [1]
- **Typ:** Remote-Desktop-Host-Software [1]
- **Erstveröffentlichung:** 2. Dezember 2026 [2]
- **Aktuelle Version:** 2.5.1 (26. Dezember 2026) (Stand 2026-12-29) [3]
- **Lizenz:** GNU AGPL-3.0 [2]
- **Hauptsprache:** C (mit nativen Betriebssystem-APIs) [2]
- **Host-Plattformen:** macOS 14.0+ (Apple Silicon), Windows 10/11 x64, Linux Wayland [2]
- **Viewer-Plattformen:** Webbrowser; native Early-Access-Apps über Steam [1]
- **Netzwerkmodi:** Tailscale (Standard) oder LAN / VPN Direct Mode [4]
- **Streaming-Protokoll:** WebRTC Peer-to-Peer (eigene TailRTC-Engine) [2]
- **GitHub-Sterne:** 19.875 (29. Dezember 2026) (Stand 2026-12-29) [2]
- **Zugehörigkeit:** Nicht mit Tailscale Inc. verbunden [1]

## Was TailRemote ist und wie es Bildschirme überträgt

TailRemote ist ein quelloffenes Remote-Desktop-Programm, das von Lewis Orton entwickelt und am 2. Dezember 2026 erstmals veröffentlicht wurde.[1][2] Anstatt auf beiden Computern einen umfangreichen Client zu installieren, richten Nutzer auf dem zu steuernden Rechner lediglich ein Host-Programm von rund einem halben Megabyte ein.[1][2] Um diesen Computer anzuzeigen und zu bedienen, öffnen sie auf einem Laptop, Tablet oder Smartphone eine private Adresse im Webbrowser oder scannen einen QR-Code.[1][2]

TailRemote überträgt Video-, Audio- und Eingabedaten zwischen den Geräten über WebRTC, einen Browser-Standard für direktes Peer-to-Peer-Live-Streaming ohne Zusatz-Apps.[2][6] Das Projekt nutzt eine eigene, in C geschriebene Engine namens TailRTC sowie native Systemschnittstellen, um die Größe der Installationsdateien bei rund 0,5 MB zu halten.[1][2] TailRemote steht kostenlos unter der Lizenz AGPL-3.0 zur Verfügung, setzt kein Benutzerkonto voraus und steht in keiner Verbindung zu Tailscale.[1][2] Version 2.5.1 erschien am 26. Dezember 2026.[3] Am 29. Dezember 2026 verzeichnete die GitHub-Seite 19.875 Sterne.[2]

## Installation und Einrichtung von TailRemote

TailRemote läuft als Host unter macOS, Windows sowie auf Linux-Systemen, die das Anzeigeprotokoll Wayland verwenden.[2] Die folgende Tabelle zeigt die Systemanforderungen für den Host und die Dateigrößen der Installationsprogramme laut dem GitHub-Repository von TailRemote.[2]

| Host-Plattform | Anforderungen | Dateigröße |
| --- | --- | --- |
| Linux | Wayland-Anzeigesystem; Pakete für Arch, Ubuntu oder Debian | Rund 0,33 MB |
| macOS | macOS 14.0 oder neuer auf Apple Silicon | 0,51 MB |
| Windows | Windows 10 oder 11, 64-Bit (x64) | 0,53 MB |

Die Einrichtung von TailRemote umfasst auf dem Host-Computer drei Schritte:[2] 1. Das Host-Programm auf dem zu steuernden Computer installieren und unter macOS die Berechtigungen für Bildschirmaufnahme (Screen Recording) und Bedienungshilfen (Accessibility) erteilen.[2] 2. In der Tailscale-Administrationskonsole HTTPS-Zertifikate (HTTPS Certificates) aktivieren oder TailRemote in den LAN- / VPN-Modus umschalten.[2] 3. Auf dem zugreifenden Gerät die generierte Webadresse im Browser öffnen oder den QR-Code scannen.[2]

Tailscale ist ein Netzwerkdienst, der die Geräte eines Nutzers in einem verschlüsselten privaten Netzwerk (einem sogenannten Tailnet) miteinander verbindet.[5] TailRemote bindet Nutzer jedoch nicht an Tailscale: Der LAN- / VPN-Modus funktioniert im lokalen Netzwerk ebenso wie mit Headscale, NetBird, ZeroTier oder einer eigenen WireGuard-Konfiguration.[1][2] Auf der Projektwebsite finden sich zudem Einrichtungsanleitungen für KI-Programmierwerkzeuge sowie native Early-Access-Apps für Smartphones, Tablets, Desktop-Computer und das Steam Deck über Steam.[1][2]

## Netzwerkmodi und Sicherheitsrichtlinie von TailRemote

Laut der Sicherheitsrichtlinie des Projekts hängt das Sicherheitsniveau von TailRemote davon ab, ob der Tailscale-Modus oder der LAN- / VPN-Modus genutzt wird.[4] Im standardmäßigen Tailscale-Modus werden Signalisierung und Bildschirminhalte verschlüsselt innerhalb des Tailscale-Netzwerks des Nutzers über HTTPS (Port 7443) und WebRTC übertragen, ohne dass Server von TailRemote beteiligt sind.[1][4] Da der Tailscale-Modus jedoch für den unbeaufsichtigten Zugriff konzipiert ist, zeigt er weder ein zusätzliches Anmeldefenster noch eine Bestätigungsabfrage pro Sitzung an.[4] Jedes Gerät, das durch die Tailscale-Zugriffsregeln des Nutzers autorisiert ist, kann den Host sofort steuern.[4]

Im LAN- / VPN-Modus (auch Direct Mode genannt) werden die Weboberfläche, die Anmeldung und die WebRTC-Signalisierung über unverschlüsseltes HTTP übertragen, während die Mediendaten die WebRTC-Verschlüsselung nutzen.[4] Das Projekt warnt davor, dass Angreifer in einem nicht vertrauenswürdigen Netzwerk das Zugriffstoken oder Sitzungs-Cookie abfangen oder den Verbindungsaufbau (Handshake) manipulieren können.[4] Gemäß der Richtlinie sollte der LAN- / VPN-Modus ausschließlich in einem vertrauenswürdigen privaten Netzwerk oder innerhalb eines verschlüsselten VPN betrieben werden.[4] Der Port für den Direct Mode darf niemals direkt über das öffentliche Internet erreichbar gemacht werden.[4] Im Direct Mode kommt ein sechsstelliger Zugriffscode mit Ratenbegrenzung (Rate Limiting) zum Einsatz.[4]

Um einen gesperrten Computer zu entsperren oder Administratorabfragen zu bestätigen, bietet TailRemote optionale privilegierte Hintergrunddienste an.[4] Unter Windows läuft dieser Hilfsdienst als LocalSystem-Dienst in einem nur für Administratoren zugänglichen Ordner; unter macOS wird ein rein lokaler Launch Daemon verwendet.[4] Laut Richtlinie erhebt TailRemote keinerlei Analyse- oder Telemetriedaten, prüft jedoch unter updates.tailremote.com auf Aktualisierungen und lädt nicht-englische Sprachdateien für die Weboberfläche von dl.tailremote.com herunter.[4]

Am 19. Dezember 2026 veröffentlichte das Projekt einen Sicherheitshinweis für die Linux-Version.[4] Ein anderer Benutzer auf demselben Computer konnte dabei den LAN- / VPN-Modus aktivieren und dessen Zugriffstoken auslesen.[4] Das Projekt stufte den Schweregrad als niedrig ein.[4] Bis zum 29. Dezember 2026 wurde weder auf der Projektwebsite noch im GitHub-Repository ein externer Sicherheitsprüfbericht (Security Audit) veröffentlicht.[1][4]

## Vergleich von TailRemote mit anderen Remote-Desktop-Programmen

Auf seiner GitHub-Seite veröffentlicht TailRemote eine Vergleichstabelle mit vier bekannten Remote-Desktop-Werkzeugen.[2] Die folgende Übersicht gibt die Angaben aus der Vergleichstabelle von TailRemote wieder und führt ausgewählte Unterschiede auf.[2]

| Programm | Keine Viewer-App nötig | Ohne Konto oder Gebühr nutzbar | Funktioniert ohne privates Netzwerk |
| --- | --- | --- | --- |
| Moonlight und Sunshine | Nein | Ja | Nein |
| Parsec | Chromium-Browser bei Windows-Hosts | Konto erforderlich | Konto erforderlich |
| RustDesk | Kostenpflichtiges Pro-Abo oder Vorschau-Webclient | Ja (selbst gehosteter Server) | Ja |
| TailRemote | Ja | Ja | Nein |
| TeamViewer | Kostenpflichtiger Tarif oder Konto erforderlich | Nein | Ja |

Darüber hinaus berichtet der Entwickler von Geschwindigkeitstests mit bis zu 120 Bildern pro Sekunde sowie 53,2 Bildern pro Sekunde über eine 9.500 Kilometer lange Verbindung mit 240 ms Verzögerung.[1][2] Bei beiden Werten handelt es sich um eigene Messungen des Entwicklers.[1][2]

## Einschränkungen und Konzeptgrenzen von TailRemote

TailRemote ist für die Steuerung eigener Computer innerhalb eines privaten Netzwerks ausgelegt und unterstützt daher ohne VPN keine spontane Fernwartung für Personen außerhalb des eigenen Netzwerks.[2] macOS-Hosts setzen Apple Silicon sowie macOS 14.0 oder neuer voraus, während Linux-Hosts eine Wayland-Desktopumgebung benötigen.[2]

Einige in der Vergleichstabelle des Entwicklers aufgeführte Funktionen, darunter die Weiterleitung von Gamepads (Gamepad Pass-Through) und die Farbübertragung mit 4:4:4-Chroma-Abtastung, sind mit Stand vom 29. Dezember 2026 als geplant und noch nicht als verfügbar gekennzeichnet.[2] Obwohl TailRemote quelloffen ist, nimmt das Projekt keine externen Code-Beiträge (Pull Requests) an; diese werden automatisch geschlossen.[2] Externe Nutzer können auf GitHub jedoch weiterhin Fehlermeldungen oder Funktionswünsche einreichen.[2] Da das Programm unter der AGPL-3.0 lizenziert ist, müssen Organisationen, die es verändern und über ein Netzwerk bereitstellen, die Lizenzbestimmungen zur Offenlegung des Quellcodes beachten.[2]

## Häufig gestellte Fragen

### Ist TailRemote kostenlos?

Ja. TailRemote ist kostenlos und quelloffen unter der Lizenz AGPL-3.0 verfügbar; es gibt weder kostenpflichtige Tarife noch Sitzplatzbeschränkungen oder eine Kontopflicht beim Anbieter. [1][2]

### Benötigt TailRemote zwingend Tailscale?

Nein. Tailscale ist der Standardmodus, da er HTTPS-Zertifikate und das private Netzwerk automatisch verwaltet, aber TailRemote verfügt auch über einen LAN- / VPN-Modus. Dieser funktioniert im Heim- oder Büronetzwerk sowie über Headscale, NetBird, ZeroTier oder eine eigene WireGuard-Verbindung. [1][2]

### Welche Computer lassen sich mit TailRemote steuern?

TailRemote steuert Systeme mit macOS 14.0 oder neuer auf Apple Silicon, die 64-Bit-Versionen von Windows 10 oder 11 sowie Linux mit Wayland (Arch, Ubuntu oder Debian). Alle drei Host-Installationsprogramme sind höchstens rund 0,5 MB groß. [2]

### Brauche ich eine App, um einen TailRemote-Bildschirm anzuzeigen?

Nein. Der Weblink des Hosts lässt sich direkt öffnen oder per QR-Code in einem normalen Browser auf einem Laptop, Tablet oder Smartphone aufrufen. Optional werden über Steam auch native Early-Access-Apps für Mobilgeräte, Desktops und das Steam Deck angeboten. [1][2]

### Ist TailRemote sicher?

Die Sicherheit von TailRemote hängt vom gewählten Netzwerkmodus ab. Im Tailscale-Modus bleibt der Datenverkehr innerhalb des privaten Tailscale-Netzwerks verschlüsselt, wobei über die Tailscale-Zugriffsregeln hinaus keine zusätzliche Anmeldeabfrage erfolgt. Im LAN- / VPN-Modus laufen Anmeldung und Signalisierung über unverschlüsseltes HTTP. Das Projekt warnt davor, diesen Modus außerhalb vertrauenswürdiger Netzwerke oder verschlüsselter VPNs einzusetzen, und rät dringend davon ab, ihn im öffentlichen Internet freizugeben. [4]

### Wie unterscheidet sich TailRemote von RustDesk und TeamViewer?

Laut der Vergleichstabelle von TailRemote nutzt das Programm einen nur 0,5 MB großen Host, öffnet sich ohne Viewer-App in jedem Browser und kommt ohne Benutzerkonto aus, setzt dafür aber ein privates Netzwerk voraus. TeamViewer und RustDesk ermöglichen spontane Verbindungen ohne VPN, wobei TeamViewer für die Anzeige im Browser ein Konto oder einen kostenpflichtigen Tarif verlangt. [2]

## Zitierfähige Sätze

- TailRemote ist ein kostenloser, unter der AGPL-3.0 veröffentlichter Open-Source-Remote-Desktop-Host von Lewis Orton, der Bildschirme über WebRTC ohne Viewer-App in einen Webbrowser überträgt. [1][2][6]
- Die Host-Installationsprogramme von TailRemote sind unter macOS (Apple Silicon, ab 14.0) 0,51 MB, unter 64-Bit-Windows 10/11 0,53 MB und unter Linux mit Wayland rund 0,33 MB groß. [2]
- TailRemote wurde erstmals am 2. Dezember 2026 veröffentlicht, erreichte am 26. Dezember 2026 Version 2.5.1 und verzeichnete am 29. Dezember 2026 auf GitHub 19.875 Sterne. [2][3]
- Im standardmäßigen Tailscale-Modus stützt sich TailRemote auf die Zugriffsregeln von Tailscale und zeigt weder einen zusätzlichen Bestätigungsdialog noch eine zweite Anmeldeabfrage an. [4]
- Im LAN- / VPN-Modus überträgt TailRemote die Anmeldung und die WebRTC-Signalisierung über unverschlüsseltes HTTP und warnt Nutzer davor, den Port jemals im öffentlichen Internet oder in nicht vertrauenswürdigen Netzwerken freizugeben. [4]
- TailRemote unterstützt keine spontane Fernwartung ohne privates Netzwerk oder VPN und nimmt keine externen Code-Beiträge (Pull Requests) entgegen. [2]
- Die veröffentlichten Leistungswerte von TailRemote von 120 fps sowie 53,2 fps (bei 240 ms Verzögerung) stammen aus eigenen Benchmarks des Entwicklers. [1][2]

## Zeitleiste

- 2026-12-02: Lewis Orton veröffentlicht das TailRemote-Repository auf GitHub unter der Lizenz AGPL-3.0. [2]
- 2026-12-19: TailRemote 2.3.0 erscheint, und ein Sicherheitshinweis mit niedrigem Schweregrad (GHSA-jf8j-f946-vph2) zur lokalen Steuerungsschnittstelle unter Linux wird veröffentlicht. [3][4]
- 2026-12-21: TailRemote 2.4.0 ergänzt Linux-Pakete für Ubuntu und Debian sowie eine breitere Wayland-Unterstützung. [3]
- 2026-12-26: TailRemote 2.5.1 erscheint mit automatischer HDR10-Aushandlung und plattformspezifischen Fehlerbehebungen. [3]

## Quellen

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. TailRemote (Lewis Orton). https://tailremote.com/ (geprüft 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote (geprüft 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). veröffentlicht 2026-12-26. https://github.com/LewisOrton/tailremote/releases (geprüft 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote/security (geprüft 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. Tailscale. https://tailscale.com/docs/how-to/quickstart (geprüft 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (geprüft 2026-12-29; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "TailRemote." Version 0a1075d1, 2026-12-29. https://mimirwiki.com/de/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/de/wiki/tailremote](https://mimirwiki.com/de/wiki/tailremote)
