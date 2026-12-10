---
title: "GitReels"
subtitle: "Webdienst, der GitHub-Repositorys in 20-sekündige Motion-Graphics-Reels für READMEs umwandelt"
canonical_url: https://mimirwiki.com/de/wiki/gitreels
language: de
page_class: entity
revision_sha256: 839c2e20450a906dc682438b63fdd751137869f39a47e6c61efa50154761b945
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 4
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

> GitReels ist eine Webanwendung unter gitreels.com, die jedes GitHub-Repository in ein 20-sekündiges Motion-Graphics-Reel für den Kopf einer README verwandelt. Durch Ändern von github.com/owner/repo zu gitreels.com/owner/repo liest Claude die Repository-README und erstellt ein einbettbares Reel, das erklärt, was das Projekt ist und warum es relevant ist, ergänzt durch WebP-Vorschauen, README-Badges und eine durchsuchbare öffentliche Reel-Bibliothek.

GitReels ist ein Webdienst unter gitreels.com, der ein GitHub-Repository in ein 20-sekündiges Motion-Graphics-Reel für den oberen Bereich einer Repository-README umwandelt. Nutzer ersetzen in einer GitHub-URL "hub" durch "reels", um mithilfe von Claude ein Reel aus der Repository-README zu erzeugen. Die Plattform bietet WebP-Vorschauen, README-Badge-Snippets sowie eine durchsuchbare öffentliche Bibliothek generierter Reels.

**Auch bekannt als:** gitreels.com, GitReels README-Reel-Generator

## Wichtige Fakten

- **Website:** https://gitreels.com/ [1]
- **Reel-Dauer:** 20 Sekunden [1]
- **Umfang der öffentlichen Bibliothek:** 495 aktuelle Reels (Stand 2026-12-10) [1]
- **Oberflächensprachen:** Englisch, Koreanisch, Chinesisch (Stand 2026-12-10) [1]

## Grunddaten

- **Name:** GitReels [1]
- **Typ:** Webanwendung [1]
- **URL:** https://gitreels.com/ [1]
- **URL-Muster:** gitreels.com/owner/repo [1]
- **KI-Modell:** Claude [1]
- **Ausgabeformat:** 20-Sekunden-Reel, WebP-Vorschau, README-Badges [1]
- **Anmeldemethode:** GitHub [1]
- **Zugehöriges Repository:** dr-jun/awesome-showreels (MIT-Lizenz) [4]

## Überblick zu GitReels

GitReels ist eine unter gitreels.com gehostete Webanwendung, die kurze Motion-Graphics-Reels für GitHub-Repositorys erstellt.[1] Der Dienst konzentriert sich darauf, Software-Repositorys visuell zusammenzufassen, damit Maintainer eine Vorschau am Anfang einer GitHub-README platzieren können.[1]

GitReels verwendet ein URL-Ersetzungsmuster, bei dem das Ersetzen von "hub" durch "reels" in einer GitHub-Adresse (`github.com/owner/repo` zu `gitreels.com/owner/repo`) die Reel-Erstellung für das jeweilige Repository auslöst.[1] Öffentliche Reel-Seiten, etwa der Eintrag für `dr-jun/awesome-showreels`, sind direkt auf der Website abrufbar.[2]

## Erstellungsablauf und Einbettung bei GitReels

GitReels nutzt Claude, um die README des Ziel-Repositorys auszulesen und ein 20-sekündiges Motion-Graphics-Reel zu erzeugen, das erklärt, was das Projekt ist und warum es wichtig ist.[1] Jedes generierte Reel ist für die Einbettung am oberen Rand einer GitHub-README formatiert.[1]

GitReels stellt WebP-Vorschau-Assets sowie einbettbare README-Badge-Snippets bereit, darunter die Badges "Made with GitReels" und "Reel of the Week".[1] Repository-Maintainer können diese Snippets direkt in ihre GitHub-Dokumentation kopieren.[1][2]

## Oberfläche und öffentliche Bibliothek von GitReels

GitReels bietet eine mehrsprachige Weboberfläche mit Unterstützung für Englisch (`EN`), Koreanisch (`한`) und Chinesisch (`中`) sowie die Kontoanmeldung über GitHub.[1] Stand 2026-12-10 zeigt die Startseite eine durchsuchbare öffentliche Bibliothek mit 495 aktuellen Reels.[1]

GitReels ermöglicht es Besuchern, die öffentliche Reel-Bibliothek nach Zufällig (Random), Neueste (Newest), Meiste Sterne (Most stars), Meistgesehen (Most watched) und Name (Name) zu sortieren.[1] Zudem veröffentlicht die Website eine standardmäßige `robots.txt`-Crawler-Richtlinie unter ihrer Root-Domain.[3]

## Verwandtes Open-Source-Ökosystem von GitReels

GitReels wird im unter der MIT-Lizenz veröffentlichten Open-Source-Repository `dr-jun/awesome-showreels` referenziert.[4] Dieses Repository stellt einen Agent-Skill für Claude Code, Codex CLI und Gemini CLI bereit, der ein Repository, Paper, eine Marke oder eine Idee in ein gestaltetes MP4-Showreel umwandelt.[4]

GitReels erscheint direkt in der README von `dr-jun/awesome-showreels` über ein eingebettetes Reel und Badge und verfügt über eine entsprechende öffentliche Seite auf gitreels.com.[2][4] Stand 2026-12-10 machen die öffentlichen Seiten von GitReels keine Angaben zu Preisstufen, monatlich aktiven Nutzern, internen Rendering-Latenzen oder Details der serverseitigen Infrastruktur.[1]

## Häufig gestellte Fragen

### Wie erstellt ein Nutzer ein Reel auf GitReels?

Ein Nutzer ersetzt in einer GitHub-Repository-URL "hub" durch "reels" und ändert github.com/owner/repo zu gitreels.com/owner/repo. GitReels liest daraufhin die Repository-README mit Claude und generiert ein 20-sekündiges Motion-Graphics-Reel. [1]

### Welche Assets stellt GitReels für eine GitHub-README bereit?

GitReels liefert ein 20-sekündiges Motion-Graphics-Reel für den oberen Bereich einer README, eine WebP-Vorschau sowie README-Badge-Snippets wie "Made with GitReels" und "Reel of the Week". [1]

### Welche Sprachen und Sortieroptionen unterstützt die GitReels-Bibliothek?

Stand 2026-12-10 bietet GitReels Oberflächenoptionen auf Englisch, Koreanisch und Chinesisch sowie eine durchsuchbare öffentliche Bibliothek mit 495 Reels, die nach Zufällig, Neueste, Meiste Sterne, Meistgesehen und Name sortierbar ist. [1]

### Wie hängt GitReels mit awesome-showreels zusammen?

Das unter der MIT-Lizenz stehende Repository dr-jun/awesome-showreels ist ein Agent-Skill für Claude Code, Codex CLI und Gemini CLI, der gestaltete MP4-Showreels erstellt und ein GitReels-Reel samt Badge in seiner README einbettet. [2][4]

## Zitierfähige Sätze

- GitReels wandelt ein GitHub-Repository in ein 20-sekündiges Motion-Graphics-Reel um, wenn in der Repository-URL "hub" durch "reels" ersetzt wird. [1]
- GitReels verwendet Claude, um eine Repository-README zu lesen und eine visuelle Zusammenfassung zu erzeugen, die erklärt, was das Projekt ist und warum es relevant ist. [1]
- GitReels stellt WebP-Vorschauen und README-Badge-Snippets bereit, darunter "Made with GitReels" und "Reel of the Week". [1]
- Stand 2026-12-10 zeigt GitReels eine durchsuchbare öffentliche Bibliothek mit 495 aktuellen Reels sowie Oberflächenoptionen auf Englisch, Koreanisch und Chinesisch. [1]
- Das unter der MIT-Lizenz veröffentlichte Repository dr-jun/awesome-showreels verweist auf GitReels, indem es ein GitReels-Reel und ein Badge in seiner README einbettet. [2][4]

## Quellen

1. GitReels official homepage. GitReels. https://gitreels.com/ (geprüft 2026-12-10; tier 3: official site)
2. GitReels sample reel page for dr-jun/awesome-showreels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (geprüft 2026-12-10; tier 3: official site)
3. GitReels robots.txt crawler policy. GitReels. https://gitreels.com/robots.txt (geprüft 2026-12-10; tier 3: official site)
4. dr-jun/awesome-showreels GitHub repository. GitHub. https://github.com/dr-jun/awesome-showreels (geprüft 2026-12-10; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "GitReels." Version 839c2e20, 2026-12-10. https://mimirwiki.com/de/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/de/wiki/gitreels](https://mimirwiki.com/de/wiki/gitreels)
