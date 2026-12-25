---
title: "Shai-Hulud (Lieferkettenwurm)"
subtitle: "Sich selbst verbreitende Software-Lieferkettenwurm-Familie mit Fokus auf npm, GitHub und Entwickler-Zugangsdaten"
canonical_url: https://mimirwiki.com/de/wiki/shai-hulud
language: de
page_class: entity
revision_sha256: ac05ee2337baa74d562011dc078f05c8da623d4caa13069cfc2387b1757e5c56
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/shai-hulud.md
  txt: https://mimirwiki.com/de/wiki/shai-hulud.txt
  json: https://mimirwiki.com/de/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/de/wiki/shai-hulud.jsonld
translations:
  en: https://mimirwiki.com/wiki/shai-hulud
  ko: https://mimirwiki.com/ko/wiki/shai-hulud
  ja: https://mimirwiki.com/ja/wiki/shai-hulud
  zh: https://mimirwiki.com/zh/wiki/shai-hulud
  es: https://mimirwiki.com/es/wiki/shai-hulud
  fr: https://mimirwiki.com/fr/wiki/shai-hulud
  pt: https://mimirwiki.com/pt/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  it: https://mimirwiki.com/it/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/de/wiki/shai-hulud](https://mimirwiki.com/de/wiki/shai-hulud)

# Shai-Hulud (Lieferkettenwurm)

> Shai-Hulud ist eine im September 2025 aufgetauchte Familie sich selbst verbreitender Lieferkettenwürmer, die npm-, GitHub- und Cloud-Zugangsdaten entwendet, um automatisch weitere Pakete zu infizieren. Spätere Wellen umfassten Shai-Hulud 2.0, Mini Shai-Hulud (npm und PyPI) sowie ChainDrop im August 2026. Eine vollständige Zuordnung zu Bedrohungsakteuren ist weiterhin unbestätigt; zur Abwehr werden das Deaktivieren von Installationsskripten, das Rotieren von Geheimnissen und der Einsatz kurzlebiger Token empfohlen.

Shai-Hulud ist eine Familie sich selbst verbreitender Software-Lieferkettenwürmer, die erstmals im September 2025 beobachtet wurde und auf das npm-Paket-Ökosystem sowie CI/CD-Pipelines von Entwicklern abzielt. Anstatt sich ausschließlich auf isoliertes Typosquatting zu verlassen, sammeln die Varianten Entwickler-, Repository- und Cloud-Zugangsdaten von infizierten Rechnern oder Build-Runnern und veröffentlichen automatisch manipulierte Versionen nachgelagerter Pakete neu, die über diese Token erreichbar sind. Zwischen Ende 2025 und August 2026 dokumentierten Sicherheitsforscher mehrere Wellen, darunter Shai-Hulud 2.0, Mini Shai-Hulud (das sowohl npm als auch PyPI umfasste) und die ChainDrop-Kampagne im August 2026. Die Gesamturheberschaft über die Kampagnen hinweg bleibt unbestätigt, obwohl Unit 42 von Palo Alto Networks die Mini-Shai-Hulud-Wellen vom Mai 2026 TeamPCP zuschrieb und zugleich anmerkte, dass Nachahmeraktivitäten die Zuordnung erschweren.

**Auch bekannt als:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## Wichtige Fakten

- **Erste beobachtete Welle:** 15. September 2025 (über 180 npm-Pakete in 24 Std.) [2]
- **Umfang der ChainDrop-Welle:** Über 400 verschiedene Pakete (Veracode/Unit 42) / über 1.300 Paketversionen (CSA) (Stand 2026-08-06) [1]
- **Betroffene Ökosysteme:** npm (alle Wellen); PyPI zusätzlich im Mai 2026 bei Mini Shai-Hulud betroffen [3]
- **Attributionsstatus:** Insgesamt unbestätigt; Unit 42 schrieb die Wellen vom Mai 2026 TeamPCP zu (Stand 2026-07-15) [4]

## Grunddaten

- **Kategorie:** Familie sich selbst verbreitender Software-Lieferkettenwürmer [1]
- **Erste dokumentierte Welle:** 2025-09-15 (npm) [2]
- **Benannte Wellen:** Shai-Hulud, Shai-Hulud 2.0, Shai-Hulud: The Third Coming, Mini Shai-Hulud, ChainDrop [1]
- **Angriffsziel-Paketregister:** npm (primär), PyPI (Welle vom Mai 2026) [3]
- **Ausführungsphase:** Paket-Lebenszyklusskripte (postinstall / preinstall) [2]
- **Primäre Ziele:** npm-Token, GitHub-Token, Cloud-/CI/CD-Zugangsdaten, lokale IDE-Hooks [6]
- **Attribution:** Insgesamt unbestätigt; Trittbrettfahrer vermerkt [4]
- **Wichtige meldende Stellen:** CSA Singapore, AWS Security, Microsoft, Unit 42, Veracode [1]

## Shai-Hulud-Varianten und dokumentierter Zeitverlauf der Kampagnen

Sicherheitswarnungen unterscheiden mehrere Wellen zwischen September 2025 und August 2026 und verweisen auf Unterschiede bei den Größenmetriken (einzelne Pakete gegenüber veröffentlichten Versionen) sowie bei der Klassifizierung späterer Varianten durch Forscher.[1][3][4]

| Kampagne / Name | Gemeldeter Zeitraum | Von Quellen gemeldeter Umfang | Klassifizierung in der Quelle |
| --- | --- | --- | --- |
| Shai-Hulud (initial) | 15. September 2025 | Über 180 npm-Pakete innerhalb von 24 Stunden (AWS) | Erste sich selbst verbreitende Wurmwelle (nach der separaten Kompromittierung von 18 Chalk-/Debug-Paketen am 8. Sept.) |
| Shai-Hulud 2.0 | 24. Nov. bis 1. Dez. 2025 | Hunderte npm-Pakete, darunter Maintainer-Konten mit Bezug zu Zapier, PostHog und Postman (Microsoft) | Zweite große Welle mit zusätzlicher `preinstall`-Ausführung und Bun-basierten Payloads |
| Shai-Hulud: The Third Coming | Beginn am 22. April 2026 | Von Unit 42 vermerkt (Paketanzahl in der Zusammenfassung nicht genannt) | Separate Kampagne im April 2026 mit Bezugnahme auf den Namen Shai-Hulud |
| Mini Shai-Hulud | 29. April und 11. Mai 2026 | Über 170 npm- und 2 PyPI-Pakete über 404 Versionen hinweg (Microsoft) | Von Microsoft verfolgtes Wiederaufflammen, das gleichzeitig npm und PyPI betraf |
| ChainDrop | Anfang August 2026 (Warnmeldung am 6. Aug.) | Über 400 verschiedene Pakete (Veracode, Unit 42) bzw. über 1.300 Paketversionen / 2 Mrd. monatliche Downloads (CSA Singapore), inkl. `keyv`, `cacheable`, `flat-cache` | CSA bezeichnet sie als "Variante aus der Shai-Hulud-Malware-Familie"; Veracode zitiert Microsoft mit der Einstufung als "Mini-Shai-Hulud-Variante" |

Eine Gesamtattribution für die ursprüngliche Shai-Hulud-Welle, Shai-Hulud 2.0 und ChainDrop wird in den ausgewerteten Sicherheitswarnungen nicht bestätigt.[1][2][3] Palo Alto Networks Unit 42 schrieb zwei Mini-Shai-Hulud-Wellen vom Mai 2026 der Gruppe `TeamPCP` zu, warnte jedoch davor, dass Aktivitäten von Trittbrettfahrern eine nachfolgende Zuordnung zunehmend erschweren.[4]

## Funktionsprinzip und Weiterentwicklung von Shai-Hulud

Im Gegensatz zu vereinzelten Typosquatting-Paketen nutzt ein Lieferkettenwurm reguläre Paketinstallationsabläufe und vertrauenswürdige Maintainer-Identitäten als Waffe.[2][5]

- **Initiale Auslösung während der Installation:** Frühe Infektionen im September 2025 nutzten `postinstall`-Hooks, während Shai-Hulud 2.0, Mini Shai-Hulud und ChainDrop auf `preinstall`-Lebenszyklusskripte oder optionale Abhängigkeiten wechselten, sodass Schadcode bei der routinemäßigen Installation von Abhängigkeiten automatisch ausgeführt wird, noch bevor Tests oder Überprüfungen stattfinden.[2][3][6]
- **Abgreifen von Zugangsdaten:** Sobald die Varianten auf einer Entwickler-Workstation oder einem CI/CD-Runner aktiv sind, durchsuchen sie Dateien, Cloud-Metadaten-Endpunkte oder (bei ChainDrop laut Unit 42) den Arbeitsspeicher laufender Build-Runner nach npm-Veröffentlichungstoken, GitHub-Token, Cloud-Zugangsdaten, Kubernetes-/Vault-Geheimnissen und SSH-Schlüsseln.[3][5][6]
- **Selbstverbreitung und Persistenz:** Erbeutete Veröffentlichungstoken werden genutzt, um legitime nachgelagerte Pakete herunterzuladen, den Loader einzuschleusen, ohne die erwartete Funktionalität sichtbar zu beeinträchtigen, Patch-Versionsnummern zu erhöhen und die Pakete erneut zu veröffentlichen.[5][6] Spätere Varianten verankerten sich zudem dauerhaft in lokalen Entwicklerwerkzeugen wie Konfigurations-Hooks von VS Code oder Claude Code, legten Ausweich-Repositories auf GitHub zur Datenexfiltration an (wobei in Commit-Metadaten mitunter bekannte Entwicklernamen vorgetäuscht oder Beschreibungen mit Bezug auf Shai-Hulud verwendet wurden) und fragten bei ChainDrop Ethereum-Smart-Contracts ab, um die Command-and-Control-Infrastruktur dynamisch zu ermitteln.[1][3][5][6]

Veracode wies außerdem darauf hin, dass mehrere Wellen von ChainDrop gültige Provenienz- oder SLSA-Signaturen aufwiesen. Dies zeigt, dass das bloße Vorhandensein einer Signatur nicht ausreicht, um kompromittierte Releases zu erkennen, die mithilfe gestohlener Maintainer-Zugangsdaten veröffentlicht wurden.[5]

## Schutzmaßnahmen und Empfehlungen zur Vorfallreaktion bei Shai-Hulud

Sicherheitswarnungen von CSA Singapore, AWS Security, Microsoft, Palo Alto Networks Unit 42 und Veracode stimmen darin überein, dass mehrschichtige präventive Kontrollen und eine rasche Eindämmung kompromittierter Zugangsdaten erforderlich sind, statt sich allein auf punktuelle Schwachstellenscans zu verlassen.[1][2][3][4][5][6]

- **Ausführungskontrolle und Abhängigkeitshygiene:** Automatische Lebenszyklusskripte während der Installation nach Möglichkeit deaktivieren (`--ignore-scripts`), Lockfiles für Abhängigkeiten mit Bindung an geprüfte Versionen oder Commit-SHAs durchsetzen, Abkühlphasen (Package Cooldowns) vor der Übernahme neu veröffentlichter Releases anwenden, aktuelle Software- und Pipeline-Stücklisten (SBOMs und PBOMs) pflegen sowie kontinuierliche Software Composition Analysis (SCA) oder Paket-Firewalls über Repositories und CI/CD-Pipelines hinweg einsetzen.[1][5][6]
- **Härtung von Zugangsdaten:** Langlebige Veröffentlichungs- und Cloud-Token zugunsten kurzlebiger Authentifizierung über OpenID Connect (OIDC) und vertrauenswürdiger Veröffentlichung bei npm (Trusted Publishing) abschaffen, CI/CD-Identitäten nach dem Prinzip minimaler Rechte (Least Privilege) beschränken sowie Phishing-resistente Multi-Faktor-Authentifizierung (etwa WebAuthn statt ausschließlich TOTP) und die Überprüfung von Commit-Signaturen durchsetzen.[2][3][6]
- **Eindämmung und Wiederherstellung nach Kontakt:** Jede Workstation und jeden Build-Runner, auf denen ein betroffenes Paket installiert wurde, als potenziell kompromittiert behandeln; Systeme isolieren und aus sauberen Quellen neu aufsetzen, alle erreichbaren npm-, GitHub-, Cloud-, SSH-, Kubernetes- und Vault-Geheimnisse umgehend widerrufen und rotieren sowie GitHub-Repositories, Actions-Workflows und Hooks von Entwicklerwerkzeugen auf unautorisierte Ergänzungen oder Repositories mit Shai-Hulud-Merkmalen überprüfen.[1][2][3][5]
- **Egress- und Laufzeitüberwachung:** Ausgehenden Netzwerkverkehr (Egress) von CI/CD-Runnern einschränken, kurzlebige (ephemere) Build-Agenten verwenden und Telemetriedaten von Endpunkten, Containern und Laufzeitumgebungen korrelieren, um unerwartete Skriptstarts oder Anomalien beim Zugriff auf Geheimnisse zu erkennen.[3][6]

## Grenzen der Berichterstattung und unbestätigte Details zu Shai-Hulud

Mit Stand vom 23. Dezember 2026 sind wesentliche öffentliche Fakten über offizielle Sicherheitswarnungen hinweg weiterhin unbestätigt.[1][4] Erstens gibt es weder eine Anklageschrift von Strafverfolgungsbehörden noch eine abschließende behördenübergreifende Attribution, die die Hintermänner des ursprünglichen Shai-Hulud-Wurms vom September 2025, von Shai-Hulud 2.0 oder der ChainDrop-Kampagne vom August 2026 identifiziert; Unit 42 betonte ausdrücklich, dass Trittbrettfahrer-Aktivitäten die Zuordnung verwischen.[1][4] Zweitens sind die finanziellen Gesamtschäden bei betroffenen Organisationen weltweit in den ausgewerteten Sicherheitswarnungen nicht öffentlich erfasst.[1][5]

Drittens weichen die gemeldeten Paketzahlen voneinander ab, je nachdem, ob Sicherheitswarnungen einzelne Pakete zählen (beispielsweise über 400 bei Veracode und Unit 42 für ChainDrop) oder einzelne veröffentlichte Versionen (über 1.300 Paketversionen bei CSA Singapore); zudem nennen die untersuchten Quellen keinen verbindlichen Zeitplan für eine vollautomatische Blockierung schadhafter Pakete über npm und PyPI hinweg.[1][5][6]

## Häufig gestellte Fragen

### Gilt ChainDrop als Teil der Shai-Hulud-Familie?

Ja, nach dem Wortlaut offizieller Sicherheitswarnungen. CSA Singapore beschreibt ChainDrop als sich selbst verbreitende Variante aus der Shai-Hulud-Malware-Familie, und Veracode verweist auf Microsoft Threat Intelligence, wo die Schadsoftware als Mini-Shai-Hulud-Variante eingestuft wird. [1][5]

### Wer steckt hinter Shai-Hulud und ChainDrop?

Die Gesamtattribution für die ursprüngliche Shai-Hulud-Welle, Shai-Hulud 2.0 und ChainDrop ist in den ausgewerteten Sicherheitswarnungen weiterhin unbestätigt. Palo Alto Networks Unit 42 schrieb die Mini-Shai-Hulud-Wellen vom Mai 2026 der Gruppe TeamPCP zu, warnte jedoch, dass Trittbrettfahrer-Aktivitäten eine künftige Zuordnung erschweren. [1][4]

### Garantieren Provenienz- oder SLSA-Signaturen, dass ein Paket vor ChainDrop sicher ist?

Nein. Veracode berichtete, dass mehrere Wellen von ChainDrop gültige Provenienz-/SLSA-Signaturen aufwiesen, da legitime Maintainer-Zugangsdaten verwendet wurden, um schadhafte Updates zu veröffentlichen. [5]

### Welche Abwehrmaßnahmen werden von Sicherheitsbehörden und Fachstellen mit höchster Priorität empfohlen?

Zu den wichtigsten Empfehlungen zählen das Deaktivieren von Lebenszyklusskripten bei der Installation (`--ignore-scripts`), das Fixieren von Abhängigkeiten (Pinning) samt Abkühlphasen für neue Pakete, der Wechsel zu kurzlebiger OIDC-Authentifizierung oder vertrauenswürdiger npm-Veröffentlichung (Trusted Publishing) mit WebAuthn-2FA, das Isolieren und Neuaufsetzen kompromittierter CI/CD-Runner sowie das sofortige Rotieren aller erreichbaren Token und Cloud-Geheimnisse. [1][2][3][6]

## Zitierfähige Sätze

- Der ursprüngliche npm-Wurm Shai-Hulud trat am 15. September 2025 auf und kompromittierte laut AWS Security innerhalb von 24 Stunden mehr als 180 npm-Pakete. [2]
- Microsoft dokumentierte Shai-Hulud 2.0 (24. November bis 1. Dezember 2025) sowie das Wiederaufflammen von Mini Shai-Hulud am 11. Mai 2026, das sich über mehr als 170 npm-Pakete und 2 PyPI-Pakete mit insgesamt 404 schadhaften Versionen erstreckte. [3]
- CSA Singapore stuft ChainDrop (August 2026) als Variante der Shai-Hulud-Familie ein, die über 1.300 npm-Paketversionen mit zusammen 2 Milliarden monatlichen Downloads betraf; Veracode und Unit 42 nennen über 400 verschiedene Pakete. [1][5][6]
- Die Gesamturheberschaft von Shai-Hulud und ChainDrop ist unbestätigt, obwohl Unit 42 die Mini-Shai-Hulud-Wellen vom Mai 2026 TeamPCP zuschrieb und zugleich auf Trittbrettfahrer-Aktivitäten hinwies. [4]
- Veracode berichtete, dass mehrere ChainDrop-Wellen gültige Provenienz-/SLSA-Signaturen trugen, sodass eine Signaturprüfung allein eine Kompromittierung nicht verhinderte. [5]
- Verteidiger empfehlen das Deaktivieren von Lebenszyklusskripten (`--ignore-scripts`), das Rotieren offengelegter Zugangsdaten, die Einführung kurzlebiger OIDC-Token und vertrauenswürdiger Veröffentlichung (Trusted Publishing) mit WebAuthn-2FA sowie die Durchsetzung kurzlebiger (ephemerer) CI/CD-Runner und einer SBOM-/PBOM-Nachverfolgung. [1][2][3][6]

## Zeitleiste

- 2025-09-08: Eine separate Kompromittierung eines Chalk-/Debug-Maintainers auf npm betrifft 18 Pakete (eine Woche vor Shai-Hulud). [2]
- 2025-09-15: Der erste sich selbst verbreitende npm-Wurm Shai-Hulud kompromittiert innerhalb von 24 Stunden mehr als 180 Pakete. [2]
- 2025-11-24: Shai-Hulud 2.0 beginnt mit der Nutzung von preinstall-Hooks und Bun-basierten Payloads (beobachtet bis zum 1. Dezember 2025). [3]
- 2026-04-22: Unit 42 beobachtet eine Kampagne mit der Zeichenkette 'Shai-Hulud: The Third Coming', gefolgt von Mini Shai-Hulud am 29. April. [4]
- 2026-05-11: Microsoft dokumentiert das Wiederaufflammen von Mini Shai-Hulud über sowohl npm als auch PyPI hinweg (404 schadhafte Versionen). [3]
- 2026-08-06: CSA Singapore veröffentlicht die Sicherheitswarnung AD-2026-009 zur ChainDrop-Variante, die keyv und verwandte npm-Pakete betrifft. [1]

## Quellen

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). veröffentlicht 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (geprüft 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. veröffentlicht 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (geprüft 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. veröffentlicht 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (geprüft 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. veröffentlicht 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (geprüft 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. veröffentlicht 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (geprüft 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. veröffentlicht 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (geprüft 2026-12-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Shai-Hulud (Lieferkettenwurm)." Version ac05ee23, 2026-12-23. https://mimirwiki.com/de/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/de/wiki/shai-hulud](https://mimirwiki.com/de/wiki/shai-hulud)
