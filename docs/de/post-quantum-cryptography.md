---
title: "Post-Quanten-Kryptographie"
subtitle: "Was wann ausläuft und was es ersetzt"
canonical_url: https://mimirwiki.com/de/wiki/post-quantum-cryptography
language: de
page_class: concept
revision_sha256: 3bcf1527012af5794339b15845c9b489452ce60592e677f2e39842305f9d102b
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/de/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/de/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/de/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/de/wiki/post-quantum-cryptography](https://mimirwiki.com/de/wiki/post-quantum-cryptography)

# Post-Quanten-Kryptographie

> Post-Quanten-Kryptographie (PQC) ist eine gegen Quantencomputer resistente Verschlüsselung. Laut dem NIST-Zeitplan vom 30. Dezember 2026 sind die verbreiteten Kurven P-256 und Ed25519 für neue Anwendungen nur noch bis zum 31. Dezember 2027 zulässig. Das NIST plant, RSA nach dem 31. Dezember 2028 als veraltet (deprecated) einzustufen und quantenverwundbare Public-Key-Verschlüsselung nach dem 31. Dezember 2032 zu untersagen (disallowed). Die Ersatzstandards sind ML-KEM, ML-DSA und SLH-DSA. Dieser Zeitplan ersetzt die im Oktober 2026 genannten Fristen für 2030 und 2035. Organisationen können AES weiterhin verwenden.

Post-Quanten-Kryptographie (PQC) bezeichnet eine Reihe von Verschlüsselungs- und digitalen Signaturverfahren, die Angriffen sowohl von heutigen Computern als auch von künftigen Quantencomputern standhalten sollen. Mit asymmetrischer Kryptographie (Public-Key-Kryptographie) können zwei Computer einen gemeinsamen geheimen Schlüssel vereinbaren oder einander authentifizieren; PQC ersetzt ältere Public-Key-Verfahren, die künftige Quantencomputer brechen könnten. Das US-amerikanische National Institute of Standards and Technology (NIST), die zuständige Bundesbehörde für Standards, veröffentlichte im August 2024 seine ersten drei endgültigen PQC-Standards.

**Auch bekannt als:** PQC, Quantenresistente Kryptographie, NIST PQC

## Wichtige Fakten

- **Erste NIST-PQC-Standards:** ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205), 13. August 2024 [4]
- **Stichtag für Neunutzung von P-256 und Ed25519:** Unzulässig nach dem 31. Dezember 2027 (seit Dezember 2026 als veraltet eingestuft) (Stand 2026-12-30) [1]
- **Veraltungsdatum für RSA:** Als veraltet eingestuft nach dem 31. Dezember 2028 (2048 Bit oder größer) (Stand 2026-12-30) [2]
- **Ziel für vollständige Abschaffung:** Geplante Untersagung nach dem 31. Dezember 2032 (Stand 2026-12-30) [1]
- **Status von AES und SHA-2:** AES sowie SHA-256, SHA-384 und SHA-512 bleiben zulässig (Stand 2026-12-30) [10]
- **Prioritäre Fristen für US-Bundesbehörden:** Schlüsselaustausch bis 31. Dez. 2030; Signaturen bis 31. Dez. 2031 (EO 14412) [6]

## Grunddaten

- **Abkürzung:** PQC [1]
- **Standardisierungsorganisation:** National Institute of Standards and Technology (NIST) [4]
- **Standard für Schlüsselaustausch:** ML-KEM (FIPS 203) [1]
- **Gitterbasierter Signaturstandard:** ML-DSA (FIPS 204) [1]
- **Hashbasierter Signaturstandard:** SLH-DSA (FIPS 205) [1]
- **Veröffentlichung der ersten Standards:** 13. August 2024 [4]
- **Überarbeiteter NIST-Zeitplan:** 30. Dezember 2026 [1]
- **Sofort als veraltet eingestuft:** Elliptische Kurven unter 384 Bit (einschließlich P-256 und Ed25519) (Stand 2026-12-30) [1]
- **Sofort untersagt:** DSA-Signaturen; Finite-Field-Diffie-Hellman mit Parametern vom Typ FIPS 186 (Stand 2026-12-30) [10]
- **P-256 und Ed25519 untersagt:** Nach dem 31. Dezember 2027 (Ausnahme für Bestandsprüfungen) (Stand 2026-12-30) [1]
- **RSA und P-384+ als veraltet eingestuft:** Nach dem 31. Dezember 2028 (Stand 2026-12-30) [1]
- **Geplante allgemeine Untersagung:** Nach dem 31. Dezember 2032 (Stand 2026-12-30) [1]
- **Unveränderte Verschlüsselung:** AES (FIPS 197) bleibt für alle Verwendungszwecke zulässig (Stand 2026-12-30) [2]
- **Browser-Unterstützung für Schlüsselaustausch:** Chrome 131+, Edge 131+, Firefox 132+ (Desktop), Safari 26+ (Stand 2026-06-24) [11]

## Was Post-Quanten-Kryptographie ist

Post-Quanten-Kryptographie (PQC) schützt digitale Nachrichten und Konten vor Angriffen sowohl durch heutige Computer als auch durch künftige Quantencomputer.[5] Die alltägliche Online-Sicherheit stützt sich auf asymmetrische Kryptographie (Public-Key-Kryptographie).[5] Mit Public-Key-Kryptographie können zwei Computer bei der ersten Verbindungsaufnahme einen gemeinsamen geheimen Schlüssel vereinbaren oder gegenseitig ihre Identität bestätigen.[5]

Zu den gängigen Public-Key-Verfahren gehören RSA und die Elliptische-Kurven-Kryptographie, zu der weit verbreitete Kurven wie P-256 und Ed25519 zählen.[1] Websites und Apps verwenden zudem digitale Signaturen, also Werte, die nachweisen, wer Daten gesendet hat, und belegen, dass der Inhalt unversehrt geblieben ist.[5]

Forschende warnen davor, dass ein künftiger Quantencomputer die mathematischen Probleme hinter RSA und der Elliptische-Kurven-Verschlüsselung weitaus schneller lösen könnte als herkömmliche Computer.[1][5] Sicherheitsbehörden verweisen zudem auf Angriffe nach dem Prinzip „Jetzt sammeln, später entschlüsseln“ (harvest now, decrypt later), bei denen Angreifer verschlüsselte Daten heute speichern, um sie später mit einem Quantencomputer zu entschlüsseln.[5][6] Zur frühzeitigen Vorbereitung veröffentlichte das US-amerikanische National Institute of Standards and Technology (NIST), die zuständige Bundesbehörde für Standards, am 13. August 2024 seine ersten drei endgültigen PQC-Standards.[4]

## Zeitplan des NIST für die Post-Quanten-Kryptographie

Am 30. Dezember 2026 aktualisierte das NIST seine Seiten zu Übergängen bei kryptographischen Algorithmen (Cryptographic Algorithm Transitions) mit einem beschleunigten Zeitplan für die Abschaffung quantenverwundbarer Public-Key-Verschlüsselung.[1][2] Die folgende Tabelle fasst die Statusdaten des NIST mit Stand vom 30. Dezember 2026 zusammen.[1][2][10]

| Zeitpunkt | Algorithmus | Status |
| --- | --- | --- |
| Ab sofort (Dezember 2026) | Elliptische-Kurven-Kryptographie unter 384 Bit (einschließlich P-256 und Ed25519) | Veraltet (Deprecated) |
| Ab sofort (Dezember 2026) | Digitale DSA-Signaturen | Untersagt (Disallowed) |
| Ab sofort (Dezember 2026) | Finite-Field-Diffie-Hellman mit Parametern vom Typ FIPS 186 | Untersagt (Disallowed) |
| Nach dem 31. Dezember 2027 | Elliptische-Kurven-Kryptographie unter 384 Bit | Untersagt (Prüfung alter Signaturen und Lesen älterer geschützter Daten ausgenommen) |
| Nach dem 31. Dezember 2028 | RSA (2048 Bit oder größer) und elliptische Kurven ab 384 Bit (P-384 und höher) | Veraltet (Deprecated) |
| Nach dem 31. Dezember 2032 | Gesamte quantenverwundbare Public-Key-Verschlüsselung | Untersagung geplant |

Das NIST definiert jeden Status in seinem Übergangsleitfaden genau.[2] Veraltet (Deprecated) bedeutet, dass eine Organisation den Algorithmus weiterhin verwenden darf, dieser jedoch ein Sicherheitsrisiko birgt, das der Anwender bewerten muss.[2] Untersagt (Disallowed) bedeutet, dass eine Organisation den Algorithmus für diesen Zweck nicht mehr einsetzen darf.[2] Bestandsnutzung (Legacy use) erlaubt die Überprüfung älterer Signaturen oder die Neuberechnung von Schlüsseln ausschließlich für Daten, die von Systemen bereits zuvor geschützt wurden.[2]

Dieser Zeitplan vom 30. Dezember ersetzt den älteren Plan aus dem NIST Internal Report (IR) 8547 vom 27. Oktober 2026.[1][9] Jener Oktober-Bericht hatte die Einstufung als veraltet für RSA und Elliptische-Kurven-Kryptographie nach 2030 und die Untersagung nach 2035 vorgesehen.[9] Das NIST erklärte am 30. Dezember 2026, dass die Statusangaben und Daten auf seiner Übergangsseite die Richtlinien in SP 800-131A und NIST IR 8547 ablösen.[1]

## Was herkömmliche Verschlüsselung in der Post-Quanten-Kryptographie ersetzt

Das NIST veröffentlichte am 13. August 2024 drei endgültige Post-Quanten-Standards, um quantenverwundbare Verfahren für den Schlüsselaustausch und digitale Signaturen zu ersetzen.[4] Die folgende Tabelle ordnet gängigen Sicherheitsaufgaben die älteren Algorithmen und ihre jeweiligen NIST-Nachfolger zu.[1][2][4]

| Aufgabe | Aktueller Algorithmus | Ersatzstandard |
| --- | --- | --- |
| Vereinbarung eines gemeinsamen geheimen Schlüssels | Elliptic-Curve Diffie-Hellman (ECDH), RSA | ML-KEM (FIPS 203) |
| Digitale Signaturen | ECDSA, Ed25519, RSA | ML-DSA (FIPS 204) |
| Hashbasierte digitale Signaturen | ECDSA, Ed25519, RSA | SLH-DSA (FIPS 205) |
| Verschlüsselung von Daten mit einem gemeinsamen Schlüssel | AES | AES weiterhin verwenden |

ML-KEM (FIPS 203) und ML-DSA (FIPS 204) beruhen auf mathematischen Gitterproblemen, während SLH-DSA (FIPS 205) auf Hashfunktionen basiert.[4][5] Beide mathematischen Familien sind darauf ausgelegt, sowohl für klassische Computer als auch für Quantencomputer schwer lösbar zu bleiben.[5]

Organisationen müssen symmetrische Verschlüsselungsverfahren, die gespeicherte Daten oder Netzwerkverkehr mit einem gemeinsamen Schlüssel sichern, nicht ersetzen.[2] Das NIST stuft AES (FIPS 197) mit Stand vom 30. Dezember 2026 weiterhin für alle Verwendungszwecke als zulässig ein.[2] Ebenso bleiben beim NIST die Hashfunktionen SHA-256, SHA-384 und SHA-512 für alle Verwendungszwecke zulässig.[10]

## Was US-Behörden bei der Migration auf Post-Quanten-Kryptographie zuerst empfehlen

Am 30. Dezember 2026 veröffentlichten fünf US-Regierungsbehörden eine weiterführende gemeinsame Erklärung zur Post-Quanten-Kryptographie.[3] In der Erklärung werden diese fünf Behörden aufgeführt.[3]

- **ODNI:** Office of the Director of National Intelligence, das die US-Nachrichtendienste koordiniert.[3]
- **ONCD:** Office of the National Cyber Director, das Büro des Weißen Hauses für Cyberpolitik.[3]
- **NSA:** National Security Agency, der Nachrichtendienst des US-Verteidigungsministeriums.[3]
- **CISA:** Cybersecurity and Infrastructure Security Agency, die US-Bundesbehörde für Cyberabwehr.[3]
- **NIST:** National Institute of Standards and Technology, die US-Bundesbehörde für Standards.[3]

Die gemeinsame Erklärung benannte zwei Dringlichkeitsstufen für sensible Systeme.[3]

- **Sofortige Risikominderung (am verwundbarsten):** DSA, als veraltet eingestufte Diffie-Hellman-Gruppen wie die IKE-Gruppen 22, 23 und 24 sowie paarungsbasierte Elliptische-Kurven-Kryptographie.[3]
- **Rascher Übergang:** Elliptische-Kurven-Kryptographie über Primkörpern außer P-384 oder P-521, einschließlich ECDH P-256, ECDSA P-256 und Ed25519.[3]

Die Behörden rieten Organisationen, hochwertige Güter (high-value assets) sowie Daten, die über viele Jahre hinweg geheim bleiben müssen, vorrangig zu behandeln.[3] Sie hoben zudem Schlüssel hervor, die für Authentifizierungs- und Vertrauenssysteme sowie für über das Internet erreichbare Systeme genutzt werden.[3] Die Erklärung richtet sich als Empfehlung an den privaten Sektor: Darin heißt es, dass die Behörden zur Migration raten und diese nachdrücklich befürworten.[3]

Für US-Bundesbehörden gelten bereits verbindliche Fristen gemäß der am 22. Juni 2026 unterzeichneten Executive Order 14412.[6] Diese Anordnung verpflichtet Bundesbehörden, hochwertige Güter und Systeme mit hoher Auswirkung (high-impact systems) bis zum 31. Dezember 2030 auf PQC-Schlüsselaustausch umzustellen.[6] Dieselben Systeme müssen von den Behörden bis zum 31. Dezember 2031 auf digitale PQC-Signaturen umgestellt werden.[6] Nationale Sicherheitssysteme folgen der Commercial National Security Algorithm (CNSA) 2.0 Suite der NSA und nutzen CNSA 1.0, bis CNSA 2.0 einsatzbereit ist.[3]

## Warum Zeitpläne für Post-Quanten-Kryptographie vorgezogen wurden und was Alltagsnutzer tun

Im Jahr 2026 legten führende US-amerikanische KI-Labore (frontier AI labs) mathematische Schwachstellen in einigen traditionellen Public-Key-Verschlüsselungsverfahren offen, was am 2. Dezember 2026 zu einer gemeinsamen Erklärung des Weißen Hauses führte.[1][3][7] Am 5. Dezember 2026 erklärten OpenAI und Anthropic, dass Tests unveröffentlichter KI-Modelle bereits bestehende mathematische Schwachstellen in Teilen der Internet-Kryptographie aufgedeckt hatten.[8] Beide Unternehmen meldeten diese Erkenntnisse der US-Regierung.[8] Beide Firmen gaben an, dass die Erkenntnisse keine unmittelbare Bedrohung für die Öffentlichkeit darstellen und die PQC-Standards des NIST nicht betreffen, hielten jedoch Angriffsmethoden und Entdeckungsdaten zurück.[8]

Das NIST bewertete die Forschungsergebnisse und erklärte am 30. Dezember 2026, dass es weiterhin volles Vertrauen in seine finalisierten PQC-Standards habe.[1] Zugleich forderten US-Behörden Organisationen auf, mit größerer Dringlichkeit und klarer Priorisierung auf PQC umzusteigen.[3] Das NIST weist darauf hin, dass niemand weiß, wann ein Quantencomputer erscheinen wird, der heutige Verschlüsselungen brechen kann.[5] Schätzungen von Fachleuten reichen von wenigen Jahren bis zu mehreren Jahrzehnten.[5]

Für alltägliche Internetnutzer enthalten gängige Browser und Betriebssysteme bereits standardmäßig einen Post-Quanten-Schlüsselaustausch, sofern die aufgerufene Website ebenfalls PQC unterstützt.[9][11] Eine am 24. Juni 2026 aktualisierte Dokumentation von Cloudflare führt die standardmäßige Unterstützung des Post-Quanten-Schlüsselaustauschs in großen Browsern auf.[11]

- **Chrome:** Ab Version 131.[11]
- **Edge:** Ab Version 131.[11]
- **Firefox:** Ab Version 132 auf dem Desktop.[11]
- **Safari:** Ab Version 26, einschließlich iOS 26 und macOS 26.[11]

Digitale Post-Quanten-Signaturen befinden sich für Chrome noch in Planung und sind in Safari, Edge oder Firefox noch nicht eingeführt.[11] Wer diese oder neuere Browserversionen nutzt, erhält den Post-Quanten-Schlüsselaustausch, ohne Einstellungen ändern zu müssen.[11]

## Häufig gestellte Fragen

### Was ist Post-Quanten-Kryptographie?

Post-Quanten-Kryptographie (PQC) ist eine Reihe von Algorithmen für Verschlüsselung und digitale Signaturen, die Angriffen sowohl von heutigen Computern als auch von künftigen Quantencomputern standhalten sollen. Das NIST veröffentlichte im August 2024 seine ersten drei endgültigen PQC-Standards, um ältere Public-Key-Verschlüsselungsverfahren wie RSA und die Elliptische-Kurven-Kryptographie zu ersetzen. [1][4][5]

### Wann sind P-256 und Ed25519 nach dem Post-Quanten-Zeitplan des NIST nicht mehr zulässig?

Nach dem Post-Quanten-Zeitplan des NIST vom 30. Dezember 2026 sind P-256 und Ed25519 nach dem 31. Dezember 2027 für neue Signaturen und den Schlüsselaustausch untersagt. Das NIST hat elliptische Kurven unter 384 Bit bereits im Dezember 2026 als veraltet (deprecated) eingestuft, sodass nach 2027 nur noch Bestandsprüfungen und der Zugriff auf ältere geschützte Daten zulässig bleiben. [1][2]

### Wann mustert das NIST RSA zugunsten der Post-Quanten-Kryptographie aus?

Das NIST plant, RSA-Schlüssel mit 2048 Bit oder mehr nach dem 31. Dezember 2028 als veraltet einzustufen und jegliche quantenverwundbare Public-Key-Verschlüsselung nach dem 31. Dezember 2032 zu untersagen. Dieser Zeitplan vom 30. Dezember 2026 ersetzt den NIST-Plan vom Oktober 2026, der die Einstufung als veraltet nach 2030 und die Untersagung nach 2035 vorgesehen hatte. [1][2][9]

### Was ersetzt RSA und elliptische Kurven in der Post-Quanten-Kryptographie?

Das NIST ersetzt den Schlüsselaustausch mittels RSA und elliptischen Kurven durch ML-KEM (FIPS 203) sowie digitale Signaturen mittels RSA und elliptischen Kurven durch ML-DSA (FIPS 204) oder SLH-DSA (FIPS 205). Alle drei Standards wurden vom NIST am 13. August 2024 finalisiert. [1][4]

### Ersetzt Post-Quanten-Kryptographie AES?

Post-Quanten-Kryptographie ersetzt AES nicht, da AES Daten mit einem gemeinsamen symmetrischen Schlüssel statt mit Public-Key-Mathematik verschlüsselt. Das NIST führt AES (FIPS 197) mit Stand vom 30. Dezember 2026 neben den Hashfunktionen SHA-256, SHA-384 und SHA-512 weiterhin als für alle Verwendungszwecke zulässig. [2][10]

### Müssen normale Internetnutzer wegen der Post-Quanten-Kryptographie etwas unternehmen?

Normale Internetnutzer mit einem aktuellen Browser erhalten Post-Quanten-Kryptographie bereits automatisch, ohne Einstellungen ändern zu müssen. Chrome 131+, Edge 131+, Firefox 132+ auf dem Desktop und Safari 26+ aktivieren den Post-Quanten-Schlüsselaustausch standardmäßig; er kommt zum Einsatz, sobald auch der Server der Website ihn unterstützt. [9][11]

## Zitierfähige Sätze

- Das NIST finalisierte am 13. August 2024 seine ersten drei Standards für Post-Quanten-Kryptographie: ML-KEM (FIPS 203), ML-DSA (FIPS 204) und SLH-DSA (FIPS 205). [4]
- Am 30. Dezember 2026 stufte das NIST Elliptische-Kurven-Kryptographie unter 384 Bit, einschließlich P-256 und Ed25519, als veraltet ein und legte fest, dass eine Neunutzung nach dem 31. Dezember 2027 untersagt ist. [1][2]
- Gemäß dem NIST-Zeitplan vom 30. Dezember 2026 werden RSA (2048 Bit oder größer) und elliptische Kurven ab 384 Bit nach dem 31. Dezember 2028 als veraltet eingestuft, und quantenverwundbare Public-Key-Algorithmen sollen nach dem 31. Dezember 2032 untersagt werden. [1][2]
- Das NIST erklärte am 30. Dezember 2026, dass sein aktualisierter Zeitplan für Übergänge bei kryptographischen Algorithmen (Cryptographic Algorithm Transitions) die Übergangsrichtlinien für 2030 und 2035 in NIST IR 8547 und SP 800-131A ablöst. [1][9]
- Das NIST führt AES (FIPS 197) sowie die Hashfunktionen SHA-256, SHA-384 und SHA-512 mit Stand vom 30. Dezember 2026 als für alle Verwendungszwecke zulässig. [2][10]
- Am 30. Dezember 2026 empfahlen ODNI, ONCD, NSA, CISA und NIST eine sofortige Risikominderung bei DSA, als veraltet eingestuften Diffie-Hellman-Gruppen und paarungsbasierter Elliptische-Kurven-Kryptographie. [3]
- Die am 22. Juni 2026 unterzeichnete Executive Order 14412 weist US-Bundesbehörden an, hochwertige Güter und Systeme mit hoher Auswirkung bis zum 31. Dezember 2030 auf Post-Quanten-Schlüsselaustausch und bis zum 31. Dezember 2031 auf digitale Signaturen umzustellen. [6]
- Am 5. Dezember 2026 erklärten OpenAI und Anthropic gemeinsam, dass mathematische Schwachstellen, die beim Testen unveröffentlichter Modelle gefunden wurden, die Post-Quanten-Standards des NIST nicht betreffen und keine unmittelbare Bedrohung für die Öffentlichkeit darstellen. [8]

## Zeitleiste

- 2024-08-13: Das NIST veröffentlicht seine ersten drei endgültigen Standards für Post-Quanten-Kryptographie: ML-KEM (FIPS 203), ML-DSA (FIPS 204) und SLH-DSA (FIPS 205). [4]
- 2026-06-22: Das Weiße Haus erlässt die Executive Order 14412 und legt darin Fristen in den Jahren 2030 und 2031 für die Post-Quanten-Migration prioritärer Systeme von US-Bundesbehörden fest. [6]
- 2026-10-27: Das NIST veröffentlicht den Abschlussbericht IR 8547, der für quantenverwundbare Public-Key-Verschlüsselung ursprünglich eine Einstufung als veraltet nach 2030 und eine Untersagung nach 2035 vorsieht. [9]
- 2026-12-02: Das Weiße Haus veröffentlicht eine gemeinsame Erklärung zu jüngsten Fortschritten bei Kryptographie- und Cybersicherheitsfähigkeiten. [7]
- 2026-12-05: Anthropic und OpenAI berichten gemeinsam über die Entdeckung mathematischer Schwachstellen in Teilen der Internet-Kryptographie bei Tests unveröffentlichter Modelle und betonen zugleich, dass die PQC-Standards des NIST unberührt bleiben. [8]
- 2026-12-30: Das NIST veröffentlicht seinen beschleunigten Zeitplan für die Algorithmenumstellung mit Fristen in den Jahren 2027, 2028 und 2032, und fünf US-Behörden veröffentlichen weiterführende Migrationsprioritäten. [1][2][3]

## Quellen

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). veröffentlicht 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (geprüft 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). veröffentlicht 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (geprüft 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). veröffentlicht 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (geprüft 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). veröffentlicht 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (geprüft 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (geprüft 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. veröffentlicht 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (geprüft 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. veröffentlicht 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (geprüft 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. veröffentlicht 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (geprüft 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. veröffentlicht 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (geprüft 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. veröffentlicht 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (geprüft 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. veröffentlicht 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (geprüft 2026-12-31; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Post-Quanten-Kryptographie." Version 3bcf1527, 2026-12-31. https://mimirwiki.com/de/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/de/wiki/post-quantum-cryptography](https://mimirwiki.com/de/wiki/post-quantum-cryptography)
