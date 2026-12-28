---
title: "GitReels"
subtitle: "Webdienst, der GitHub-Repositorys in 20-sekündige animierte Reels verwandelt"
canonical_url: https://mimirwiki.com/de/wiki/gitreels
language: de
page_class: entity
revision_sha256: d96f30de035823873e3a3b4ef1e96324f91dcb0b438ce8e7b1e9d387d60129d9
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/gitreels.md
  txt: https://mimirwiki.com/de/wiki/gitreels.txt
  json: https://mimirwiki.com/de/wiki/gitreels.json
  jsonld: https://mimirwiki.com/de/wiki/gitreels.jsonld
translations:
  en: https://mimirwiki.com/wiki/gitreels
  ko: https://mimirwiki.com/ko/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  zh: https://mimirwiki.com/zh/wiki/gitreels
  es: https://mimirwiki.com/es/wiki/gitreels
  fr: https://mimirwiki.com/fr/wiki/gitreels
  pt: https://mimirwiki.com/pt/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  it: https://mimirwiki.com/it/wiki/gitreels
  hi: https://mimirwiki.com/hi/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/de/wiki/gitreels](https://mimirwiki.com/de/wiki/gitreels)

# GitReels

> GitReels (gitreels.com) verwandelt ein GitHub-Projekt in ein 20-sekündiges animiertes Vorstellungsvideo, wofür Claude die README-Datei des Projekts auswertet. Zur Nutzung wird in der Projektadresse "hub" durch "reels" ersetzt: Aus github.com/owner/repo wird gitreels.com/owner/repo. Existiert noch kein Reel, lässt es sich nach Anmeldung über GitHub generieren. Reels können als WebP oder MP4 heruntergeladen werden, und jedermann kann per Pull Request vorschlagen, ein Reel in eine README-Datei aufzunehmen. Am 28. Dezember 2026 führte die Startseite 546 aktuelle Reels auf.

GitReels (gitreels.com) ist ein Webdienst, der ein 20-sekündiges animiertes Video, ein sogenanntes Reel, erstellt, um ein Softwareprojekt auf GitHub vorzustellen. [Claude](/wiki/claude) liest die README-Datei des Projekts aus und veranschaulicht, welche Funktion das Projekt erfüllt und warum es nützlich ist. Das Reel lässt sich am Anfang der README-Datei einbinden oder als WebP-Bild beziehungsweise MP4-Video herunterladen.

**Auch bekannt als:** gitreels.com, GitReels README Reel Generator

## Wichtige Fakten

- **Website & URL-Regel:** gitreels.com/owner/repo (hub durch reels ersetzen) [1]
- **Länge & Formate:** 20-sekündiges Reel; Downloads als WebP und MP4 [2]
- **Öffentlicher Katalog (28.12.2026):** 546 aktuelle Reels auf der Startseite (Stand 2026-12-28) [1]
- **Preis für Textanzeigen:** 29 US-Dollar pro Woche zzgl. Steuern (Abwicklung über Polar) (Stand 2026-12-28) [6]
- **Gemeldete Besucher:** 3.661 seit dem 10.12.2026 (Angabe der Website) (Stand 2026-12-28) [6]

## Grunddaten

- **Name:** GitReels [1]
- **Typ:** Webdienst [1]
- **Website:** https://gitreels.com/ [1]
- **URL-Muster:** gitreels.com/owner/repo [1]
- **KI-Auswertung:** Claude (liest die README-Datei des Repositorys) [1]
- **Ausgabeformate:** 20-sekündiges Reel, WebP, MP4, README-Abzeichen (Badges) [2]
- **Sprachen der Oberfläche:** Englisch, Koreanisch, Chinesisch [1]
- **Anmeldung:** GitHub-Konto [3]
- **Sponsoren-Textanzeige:** 29 US-Dollar pro Woche zzgl. Steuern (bis zu 6 rotierende Anzeigen) (Stand 2026-12-28) [6]
- **Zugehöriges Werkzeug:** dr-jun/awesome-showreels (MIT-Lizenz) [4]

## Was GitReels ist

GitReels (`gitreels.com`) ist ein Webdienst, der 20-sekündige animierte Vorstellungsvideos, sogenannte Reels, für GitHub-Repositorys erstellt.[1] [Claude](https://mimirwiki.com/de/wiki/claude) liest die jeweilige README-Datei eines Repositorys und erzeugt eine kurze Motion-Graphics-Zusammenfassung (animierte Grafiken), die zeigt, was das Projekt tut und welchen Nutzen es bietet.[1]

Die Benutzeroberfläche der Website steht auf Englisch (`EN`), Koreanisch (`한`) und Chinesisch (`中`) zur Verfügung.[1] Laut der Datei `robots.txt` hält GitReels die Repository-Seiten für automatisierte Webcrawler zugänglich und blockiert lediglich Pfade unter `/api/`.[7]

## Erstellen und Herunterladen eines Reels auf GitReels

GitReels nutzt einen Arbeitsablauf auf Basis einer URL-Ersetzung, um die Reel-Seite eines Repositorys zu öffnen oder neu anzulegen.[1][3]

1. Eine GitHub-Repository-Adresse wie `github.com/owner/repo` aufrufen und `hub` durch `reels` ersetzen, sodass die Adresse `gitreels.com/owner/repo` lautet.[1] 2. Besitzt das Repository noch kein Reel, erfolgt die Anforderung zur Generierung nach einer Anmeldung mit einem GitHub-Konto.[3] Angemeldete Eigentümer eines Repositorys können zudem ein selbst erstelltes Reel hochladen.[2][3] 3. Nach der Erstellung bewahrt die Reel-Seite mehrere Versionen des Reels eines Repositorys auf (beispielsweise `v1` bis `v4` bei `dr-jun/awesome-showreels`).[2] 4. Das fertige Reel lässt sich entweder im Format `WebP` (animiertes Bild) oder `MP4` (Video) herunterladen.[2]

## Einbinden von GitReels in eine README-Datei und Senden von Pull Requests

GitReels stellt kopierbare Code-Schnipsel in `GitHub HTML` und `Markdown` bereit, die für den oberen Bereich der Datei `README.md` eines Repositorys vorgesehen sind, ergänzt durch Abzeichen (Badges) wie "Made with GitReels" und "Reel of the Week".[2]

Selbst wenn ein Besucher nicht Eigentümer des Repositorys ist, bietet GitReels eine Ein-Klick-Schaltfläche an, um die Aufnahme des Reels per Pull Request (einem Änderungsvorschlag auf GitHub) vorzuschlagen.[2] Dieser Vorschlag geht an den Eigentümer des Repositorys, der ihn zusammenführen (mergen) oder schließen kann.[2]

## Öffentlicher Katalog, Ranglisten und persönliche Bibliothek von GitReels

Mit Stand vom 28. Dezember 2026 zeigte die Startseite von GitReels 546 aktuelle Reels an, sortierbar nach Zufall (Random), Neueste (Newest), Meiste Sterne (Most stars), Meistgesehen (Most watched) und Name.[1]

GitReels erfasst Repositorys, die ein Reel in ihre README-Datei einbinden, und führt Ranglisten nach wöchentlichen Aufrufen sowie Gesamtaufrufen.[3][5] Jeden Freitag erhalten die zehn bestplatzierten Repositorys das Abzeichen "Reel of the Week".[3][5] Besucher können gespeicherte oder mit "Gefällt mir" markierte Reels zudem in Ordnern auf der Seite `Library` sammeln; ohne Anmeldung bleibt diese Bibliothek lokal im verwendeten Browser gespeichert, während eine Anmeldung über GitHub sie geräteübergreifend synchronisiert.[5]

## Werbung auf GitReels und das Werkzeug awesome-showreels

GitReels verkauft rotierende Textanzeigen für 29 US-Dollar pro Woche zuzüglich Steuern, abgewickelt über Polar. Diese verteilen sich auf bis zu sechs Sponsorenplätze, die auf breiten Bildschirmen neben den Seiteninhalten und auf Reel-Seiten unterhalb der README angezeigt werden.[6] Am 28. Dezember 2026 wies die Werbeseite 3.661 Besucher seit dem 10. Dezember 2026 aus (eine Eigenangabe der Website).[6]

Der Link "How reels are made" auf der Website verweist auf das GitHub-Repository `dr-jun/awesome-showreels`.[1][4] Das unter der MIT-Lizenz veröffentlichte `awesome-showreels` ist eine Agenten-Erweiterung (Agent Skill) für Claude Code, Codex CLI und Gemini CLI, die ein Repository, eine wissenschaftliche Arbeit oder eine Idee in ein MP4-Showreel umwandelt.[4]

## Häufig gestellte Fragen

### Was ist GitReels?

GitReels (gitreels.com) ist ein Webdienst, der 20-sekündige animierte Vorstellungsvideos (Reels) für GitHub-Repositorys erstellt, indem Claude die jeweilige README-Datei des Repositorys ausliest. Die Benutzeroberfläche unterstützt Englisch, Koreanisch und Chinesisch. [1]

### Wie erstelle ich ein Reel für mein GitHub-Repository?

Ersetzen Sie in der Repository-URL "hub" durch "reels", sodass aus github.com/owner/repo die Adresse gitreels.com/owner/repo wird. Existiert noch kein Reel, melden Sie sich mit GitHub an, um eines zu generieren, oder laden Sie als Eigentümer des Repositorys ein selbst erstelltes Reel hoch. [1][2][3]

### Muss ich mich anmelden?

Das Ansehen bestehender Reels erfordert keine Anmeldung, und gespeicherte oder favorisierte Reels lassen sich lokal im Browser ablegen. Eine Anmeldung über GitHub ist erforderlich, um ein Reel für ein Repository ohne bisheriges Reel zu generieren, ein eigenes Reel hochzuladen, Vorschläge per Pull Request zu senden oder die eigene Bibliothek über mehrere Geräte hinweg zu synchronisieren. [2][3][5]

### Kann ich das Reel als Video herunterladen?

Ja. Die Reel-Seiten bieten Downloads sowohl im WebP-Format (animiertes Bild) als auch im MP4-Format (Video) an und bewahren mehrere Versionen des Reels eines Repositorys auf (etwa v1 bis v4). [2]

### Wie füge ich ein Reel zu einer README-Datei hinzu, die mir nicht gehört?

Kopieren Sie auf der Reel-Seite den Code-Schnipsel für GitHub HTML oder Markdown oder nutzen Sie die Ein-Klick-Vorschlagsschaltfläche, um dem Eigentümer des Repositorys einen Pull Request (einen Änderungsvorschlag auf GitHub) zu senden. Der Eigentümer kann diesen annehmen und zusammenführen oder schließen. [2]

### Was ist das "Reel of the Week"?

GitReels erstellt anhand der wöchentlichen Aufrufe eine Rangliste der Repositorys, die ein Reel in ihre README-Datei eingebunden haben. Jeden Freitag erhalten die zehn bestplatzierten Repositorys das Abzeichen "Reel of the Week". [2][3][5]

## Zitierfähige Sätze

- GitReels (gitreels.com) erstellt 20-sekündige animierte Vorstellungs-Reels für GitHub-Repositorys, indem Claude die README-Datei ausliest. [1]
- Das Ändern von "hub" zu "reels" in einer GitHub-Adresse (von github.com/owner/repo zu gitreels.com/owner/repo) öffnet die Reel-Seite des Repositorys; existiert noch kein Reel, ist für die Neu-Generierung eine Anmeldung über GitHub erforderlich. [1][3]
- GitReels bietet Downloads als WebP und MP4 an und speichert mehrere Reel-Versionen pro Repository, beispielsweise v1 bis v4 bei dr-jun/awesome-showreels. [2]
- GitReels stellt kopierbare README-Schnipsel in GitHub HTML und Markdown sowie eine Ein-Klick-Funktion für Pull-Request-Vorschläge bereit, die sich an Mitwirkende richtet, denen das Repository nicht gehört. [2]
- Mit Stand vom 28. Dezember 2026 zeigte die Startseite von GitReels 546 aktuelle Reels an, sortierbar nach Zufall (Random), Neueste (Newest), Meiste Sterne (Most stars), Meistgesehen (Most watched) und Name. [1]
- GitReels führt anhand der wöchentlichen Aufrufe eine Rangliste über Repositorys, die Reels in ihre README einbetten, und verleiht den Top 10 jeden Freitag das Abzeichen "Reel of the Week". [3][5]
- GitReels verkauft über Polar rotierende Textanzeigen für 29 US-Dollar pro Woche zuzüglich Steuern und wies auf seiner Werbeseite 3.661 Besucher seit dem 10. Dezember 2026 aus. [6]
- GitReels verlinkt unter "How reels are made" auf das unter der MIT-Lizenz stehende Repository dr-jun/awesome-showreels, eine Erweiterung (Skill) für Claude Code, Codex CLI und Gemini CLI zur Erstellung von MP4-Showreels. [1][4]

## Quellen

1. GitReels: any GitHub repo, a 20-second reel. GitReels. https://gitreels.com/ (geprüft 2026-12-28; tier 3: official site)
2. dr-jun/awesome-showreels · GitReels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (geprüft 2026-12-28; tier 3: official site)
3. expo/expo · GitReels. GitReels. https://gitreels.com/expo/expo (geprüft 2026-12-28; tier 3: official site)
4. GitHub - dr-jun/awesome-showreels: Agent skill for Claude Code, Codex & Gemini CLI that turns any repo, paper, or idea into a styled MP4 showreel.. GitHub. https://github.com/dr-jun/awesome-showreels (geprüft 2026-12-28; tier 3: official site)
5. Your library · GitReels. GitReels. https://gitreels.com/library (geprüft 2026-12-28; tier 3: official site)
6. Advertise on GitReels · GitReels. GitReels. https://gitreels.com/advertise (geprüft 2026-12-28; tier 3: official site)
7. GitReels robots.txt. GitReels. https://gitreels.com/robots.txt (geprüft 2026-12-28; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "GitReels." Version d96f30de, 2026-12-28. https://mimirwiki.com/de/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/de/wiki/gitreels](https://mimirwiki.com/de/wiki/gitreels)
