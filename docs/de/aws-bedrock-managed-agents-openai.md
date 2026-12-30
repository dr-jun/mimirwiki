---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS betreibt OpenAIs Codex-Agentenschleife (Vorschau)"
canonical_url: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
language: de
page_class: entity
revision_sha256: b4c225254553ff0e19a05b60d149aeb51f11dc71a1403c8a95fe4476d5c84577
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) ist ein am 28. Dezember 2026 eingeführter AWS-Vorschaudienst, der die Codex-Agentenschleife von OpenAI während der Vorschau ohne separate BMA-Gebühr ausführt. Kunden zahlen nur für die Inferenz der OpenAI-Modelle auf Bedrock sowie für die AWS-Ressourcen, die ihre Agenten nutzen. Gesprächszustand und Modellaufrufe verbleiben innerhalb von Amazon Bedrock, während Befehle und Werkzeuge auf Rechenressourcen unter Kontrolle des Kunden ausgeführt werden. Entwickler authentifizieren sich über AWS-IAM-Anmeldedaten und SigV4-Signierung statt über einen OpenAI-API-Schlüssel.

Amazon Bedrock Managed Agents for OpenAI (BMA) ist ein Cloud-Dienst von AWS, der am 28. Dezember 2026 in einer Vorschauversion (Preview) eingeführt wurde und auf OpenAI basierende KI-Agenten auf Amazon Bedrock betreibt. Ein KI-Agent ist ein Programm, das seinen nächsten Schritt selbstständig bestimmt und Werkzeuge in einer Schleife ausführt, bis eine Aufgabe abgeschlossen ist.

**Auch bekannt als:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## Wichtige Fakten

- **Einführung und Status:** Am 28. Dezember 2026 von AWS als Vorschau veröffentlicht [1]
- **Verwaltete Engine:** Führt OpenAIs Codex-Agentenschleife über Pfade der OpenAI Agents API aus [1]
- **Preise in der Vorschau:** Keine zusätzliche BMA-Gebühr; Abrechnung nach OpenAI-Modellnutzung und AWS-Ressourcen [2]
- **Authentifizierung:** AWS-IAM-Rollen und SigV4-Signierung; kein OpenAI-API-Schlüssel erforderlich [2]
- **Unterstützte Regionen:** us-east-1, us-east-2, us-west-2 und ap-south-1 (Mumbai) [2]
- **Isolationsgrenze in der Vorschau:** Keine benutzerbezogene Trennung innerhalb desselben AWS-Kontos und derselben Region [4]

## Grunddaten

- **Dienstname:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **Anbieter:** Amazon Web Services (AWS) mit Modellen und Laufzeitgerüst (Harness) von OpenAI [2]
- **Veröffentlichungsstatus:** Vorschau (eingeführt am 28. Dezember 2026) [1]
- **Agentengerüst:** OpenAI-Codex-Agentenschleife [1]
- **API-Format:** OpenAI Agents API unter /openai/v1/ [2]
- **Authentifizierung:** AWS-IAM-Anmeldedaten und Signature Version 4 (SigV4) [2]
- **Vorschau-Regionen:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **Gebühren in der Vorschau:** Keine zusätzliche BMA-Gebühr; reguläre Gebühren für Bedrock-Modelle und AWS-Ressourcen [2]
- **Datenweitergabe an OpenAI:** Keine; OpenAI-Modelle laufen innerhalb von Amazon Bedrock [4]
- **Sitzungslöschung:** Nach dem Löschen sofort unzugänglich; vollständige Löschung innerhalb von 31 Tagen [4]
- **Anforderung für Selbst-Hosting:** codex 0.154.0 oder höher (Exec-Server) [3]
- **Referenz-Repository:** github.com/openai-on-aws/bedrock-managed-agents [5]

## Funktionsweise von Amazon Bedrock Managed Agents for OpenAI

Amazon Bedrock Managed Agents for OpenAI (BMA) ist ein Cloud-Dienst, den AWS am 28. Dezember 2026 in einer Vorschauversion vorgestellt hat.[1] Er führt KI-Agenten auf Basis von OpenAI-Modellen aus, sodass Teams weder eine eigene Agentenschleife (agent loop) programmieren noch Gesprächsverläufe selbst speichern müssen.[1][2]

BMA betreibt das Codex-Laufzeitgerüst (harness) von OpenAI hinter Endpunkten, die der Agents API von OpenAI unter /openai/v1/ nachempfunden sind.[1][2] Im Beispielablauf von AWS gleicht ein Finanzagent eine Lieferantenrechnung über 18.400 US-Dollar mit einer Bestellung über 16.000 US-Dollar für 400 Monitorarme ab.[1] Sobald der Agent die Überberechnung von 2.400 US-Dollar erkennt, verhängt er eine Zahlungssperre und benachrichtigt die zuständigen Mitarbeiter.[1] Darüber hinaus veröffentlicht AWS funktionsfähige Referenzvorlagen und Beispiele im GitHub-Repository openai-on-aws/bedrock-managed-agents.[2][5]

Zwei weitere Bedrock-Dienste tragen ähnliche Namen. Claude Managed Agents for Amazon Bedrock befindet sich seit dem 1. Dezember 2026 in der Vorschau und führt die Claude-Modelle von Anthropic aus.[6][8] Amazon Bedrock AgentCore kann die Befehle des Agenten ausführen und dessen Werkzeuge anbinden.[1][2]

## Von AWS innerhalb von BMA verwaltete Funktionen

AWS betreibt die Agentenschleife, die Modellaufrufe und den Sitzungsverlauf auf Amazon Bedrock, sodass sich Kundenanwendungen auf Werkzeuge und Geschäftsregeln konzentrieren können.[1][2] Die folgende Tabelle führt die sechs Kernfunktionen auf, die AWS innerhalb von BMA verwaltet.[1]

| Funktion | Aufgabe von BMA |
| --- | --- |
| Agentenschleife (Agent loop) | Ruft das Modell auf, führt angeforderte Werkzeuge aus und gibt Ergebnisse zurück, bis die Aufgabe endet |
| Sitzungsspeicherung | Speichert den Gesprächsverlauf, sodass Aufgaben pausiert und Stunden oder Tage später fortgesetzt werden können |
| Kontextverdichtung (Context compaction) | Verdichtet wachsende Gespräche, um innerhalb des Kontextfensters des Modells zu bleiben |
| Subagenten-Orchestrierung | Verteilt bei Aktivierung unabhängige Aufgaben auf parallele Subagenten |
| Werkzeugkoordination | Leitet Werkzeugaufrufe an Kunden-Rechenressourcen, MCP-Server oder das AgentCore Gateway weiter |
| Steuerung (Steering) | Nimmt während eines Durchlaufs neue Benutzeranweisungen entgegen oder bricht einen aktiven Lauf ab |

Teams können entweder wiederverwendbare Agentenkonfigurationen in BMA speichern oder einen Agenten direkt beim Öffnen einer Sitzung definieren.[2] Wiederverwendbare Anweisungen, sogenannte Fähigkeiten (skills), sowie Werkzeugserver auf Basis des Model Context Protocol (MCP) lassen sich ebenfalls an jeden Agenten anbinden.[1][2]

## Drei Optionen zur Ausführung von Befehlen und Werkzeugen

BMA führt das Modell und die Agentenschleife aus.[2] Befehle und lokale Werkzeuge laufen hingegen im eigenen AWS-Konto des Kunden oder auf einem Rechner unter dessen Kontrolle.[2] Kunden wählen eine von drei Optionen.[1][2]

| Option | Erforderliche Vorbereitung | Beste Eignung |
| --- | --- | --- |
| Keine (None) | Keine zusätzliche Rechenumgebung | Reine Gesprächsaufgaben oder ausschließlich entfernte Werkzeuge |
| Selbst gehostet (Self-hosted) | Rechner, Arbeitsbereich, Netzwerk und Codex-Exec-Server | Teams mit vorhandenen Entwicklerrechnern oder Containern |
| AgentCore Runtime | AgentCore-Runtime-Container mit laufendem Exec-Server | Teams, die von AWS verwaltete Rechenleistung im eigenen Konto wünschen |

Beim Einsatz eines selbst gehosteten Rechners oder Containers benötigen Kunden codex in Version 0.154.0 oder höher, die den Konnektor codex exec-server bereitstellt.[3] Der Exec-Server baut eine ausgehende Verbindung zu BMA auf und nimmt keine eingehenden Verbindungen vom Dienst entgegen.[2]

## Sicherheit, Datenresidenz und Zugriffsbeschränkungen in der Vorschau

Anwendungen authentifizieren sich gegenüber BMA mit Anmeldedaten einer AWS-IAM-Rolle und einer Signierung nach Signature Version 4 (SigV4) anstelle eines OpenAI-API-Schlüssels.[1][2] Da AWS die OpenAI-Modelle innerhalb von Amazon Bedrock betreibt, übermittelt BMA weder Sitzungsdaten noch Eingabeaufforderungen (Prompts) an OpenAI.[4]

BMA speichert Gesprächselemente und Ereignisse im Ruhezustand verschlüsselt innerhalb der AWS-Region der jeweiligen Sitzung, bis der Kunde die Sitzung löscht.[4] Standardmäßig verschlüsselt AWS gespeicherte Datensätze mit einem AWS-eigenen Schlüssel; Konten können stattdessen einen vom Kunden verwalteten AWS-KMS-Schlüssel hinterlegen.[1][4] Das Löschen einer Sitzung sperrt den Zugriff sofort; die endgültige Datenlöschung beginnt nach 28 Tagen und ist innerhalb von 31 Tagen abgeschlossen.[4] AWS CloudTrail protokolliert Verwaltungs-API-Aufrufe von BMA automatisch, während die Protokollierung von Sitzungsdatenereignissen einen erweiterten Ereignisselektor erfordert und separate CloudTrail-Gebühren für Datenereignisse verursacht.[1][4]

Die Vorschau unterliegt einer wesentlichen Einschränkung: BMA trennt Benutzer nicht innerhalb desselben Kontos und derselben Region.[4] Jede Person, die dort über IAM-Berechtigungen für BMA-Sitzungen und -Agenten verfügt, kann sämtliche Sitzungen und gespeicherten Agenten einsehen, nutzen und löschen, einschließlich solcher, die von anderen Personen erstellt wurden.[4]

## Preise, unterstützte Regionen und Voraussetzungen

Während der Vorschau erhebt AWS keine zusätzliche Gebühr für BMA selbst.[2] Kunden zahlen die regulären Tarife von Amazon Bedrock für die Modellinferenz von OpenAI.[2][7] Darüber hinaus kommen die Konten für die von ihren Agenten genutzten AWS-Ressourcen auf, darunter AgentCore Runtime, Amazon ECR, Amazon S3, CloudWatch Logs und Netzwerkübertragungen.[2] Laut AWS können sich die Preise für BMA mit der allgemeinen Verfügbarkeit ändern.[2]

AWS bietet die BMA-Vorschau in vier Regionen an:[2]

- US East (Nord-Virginia, us-east-1)[2]
- US East (Ohio, us-east-2)[2]
- US West (Oregon, us-west-2)[2]
- Asia Pacific (Mumbai, ap-south-1)[2]

Die Region Asia Pacific (Seoul) ist nicht auf der Liste der Vorschau-Regionen aufgeführt.[2] Für den Einstieg sind ein AWS-Konto in einer unterstützten Region, Bedrock-Zugriff auf OpenAI-Modelle sowie zwei IAM-Rollen erforderlich.[1][3] Kunden geben Modelle über eine Inferenzprofil-ID mit geografischem Präfix an, etwa us.openai.gpt-5.4 (nur USA) oder global.openai.gpt-5.6-luna (jede kommerzielle Region).[1][3] In der Region Mumbai akzeptiert BMA ausschließlich die Inferenzprofil-Präfixe global und in.[3]

## Häufig gestellte Fragen

### Was ist Amazon Bedrock Managed Agents for OpenAI?

Amazon Bedrock Managed Agents for OpenAI (BMA) ist ein am 28. Dezember 2026 gestarteter Vorschaudienst von AWS, der die Codex-Agentenschleife von OpenAI auf Amazon Bedrock ausführt. AWS verwaltet die Gesprächsspeicherung, die Weiterleitung von Werkzeugaufrufen und die Modellaufrufe, während Befehle in einer vom Kunden kontrollierten Rechenumgebung laufen. [1][2]

### Was kostet Amazon Bedrock Managed Agents for OpenAI?

Während der Vorschauphase berechnet AWS keine separate Gebühr für BMA. Kunden zahlen für die Nutzung der OpenAI-Modelle zu den Preisen von Amazon Bedrock sowie für AWS-Ressourcen wie AgentCore Runtime, S3, CloudWatch Logs und Netzwerkdienste. AWS weist darauf hin, dass sich die Preisgestaltung von BMA bei allgemeiner Verfügbarkeit ändern kann. [2][7]

### Benötige ich einen OpenAI-API-Schlüssel, um Amazon Bedrock Managed Agents zu nutzen?

Nein, Entwickler benötigen für die Nutzung von BMA keinen OpenAI-API-Schlüssel. Anwendungen signieren Anfragen mit Anmeldedaten von AWS-IAM-Rollen und SigV4, und AWS betreibt die OpenAI-Modelle innerhalb von Amazon Bedrock, ohne Sitzungsdaten an OpenAI weiterzugeben. [2][4]

### Wo führt Amazon Bedrock Managed Agents Befehle und Werkzeuge aus?

Befehle und lokale Werkzeuge werden außerhalb der verwalteten Schleife von Bedrock in einer Ausführungsumgebung ausgeführt, die der Kunde kontrolliert. Teams können zwischen keiner lokalen Umgebung für rein entfernte Aufgaben, einem selbst gehosteten Rechner mit codex 0.154.0 oder höher oder einem Container in Amazon Bedrock AgentCore Runtime wählen. [1][2][3]

### Ist Amazon Bedrock Managed Agents for OpenAI allgemein verfügbar?

Nein, mit Stand Dezember 2026 befindet sich BMA in der Vorschau und ist noch nicht allgemein verfügbar. AWS bietet die Vorschau in vier Regionen an: US East (Nord-Virginia, us-east-1), US East (Ohio, us-east-2), US West (Oregon, us-west-2) und Asia Pacific (Mumbai, ap-south-1); Seoul ist nicht aufgeführt. [1][2]

### Wie unterscheidet sich Bedrock Managed Agents for OpenAI von Claude Managed Agents auf Bedrock?

Amazon Bedrock Managed Agents for OpenAI führt OpenAI-Modelle mit der Codex-Agentenschleife von OpenAI aus. Claude Managed Agents for Amazon Bedrock befindet sich seit dem 1. Dezember 2026 in der Vorschau und betreibt die Claude-Modelle von Anthropic. [1][6][8]

## Zitierfähige Sätze

- AWS hat Amazon Bedrock Managed Agents for OpenAI (BMA) am 28. Dezember 2026 als Vorschau eingeführt und führt damit die Codex-Agentenschleife von OpenAI auf Amazon Bedrock aus. [1]
- BMA stellt Endpunkte nach dem Vorbild der OpenAI Agents API unter /openai/v1/ bereit und authentifiziert Aufrufe über AWS IAM und SigV4 statt über einen OpenAI-API-Schlüssel. [2]
- Während der Vorschau erhebt AWS keine separate BMA-Gebühr und stellt Kunden lediglich die Inferenz von OpenAI-Modellen auf Bedrock sowie AWS-Ressourcen wie AgentCore Runtime, ECR, S3, CloudWatch Logs und Netzwerkdienste in Rechnung. [2][7]
- Die BMA-Vorschau ist in vier AWS-Regionen verfügbar: us-east-1, us-east-2, us-west-2 und ap-south-1 (Mumbai). [2]
- BMA speichert Gesprächsdaten verschlüsselt in der AWS-Region der Sitzung, ohne sie an OpenAI zu senden, macht gelöschte Sitzungen sofort unzugänglich und schließt die Löschung innerhalb von 31 Tagen ab. [4]
- In der Vorschau bietet BMA keine benutzerbezogene Isolation, sodass jeder mit IAM-Zugriff auf BMA-Sitzungen und -Agenten im selben Konto und derselben Region alle Einträge einsehen, nutzen und löschen kann. [4]
- BMA erfordert Inferenzprofil-IDs mit geografischem Präfix (wobei Mumbai nur die Präfixe global. und in. akzeptiert) und setzt für selbst gehostete Ausführungsumgebungen codex 0.154.0 oder höher voraus. [3]

## Zeitleiste

- 2026-12-01: AWS kündigte die Vorschau von Claude Managed Agents for Amazon Bedrock an, einem ähnlichen Dienst für die Claude-Modelle von Anthropic. [8]
- 2026-12-28: AWS führte Amazon Bedrock Managed Agents for OpenAI (BMA) als Vorschau in vier AWS-Regionen ein. [1][2]

## Quellen

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. veröffentlicht 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (geprüft 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (geprüft 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (geprüft 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (geprüft 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (geprüft 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. veröffentlicht 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (geprüft 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (geprüft 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). veröffentlicht 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (geprüft 2026-12-29; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." Version b4c22525, 2026-12-29. https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai)
