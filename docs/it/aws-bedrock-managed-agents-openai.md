---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS esegue il ciclo agente Codex di OpenAI (in anteprima)"
canonical_url: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
language: it
page_class: entity
revision_sha256: 42c7e14ca36ec5802b01aa1bae4fdaa71f418e20e6a6e82f56b8776f5cf5a515
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) è un servizio AWS in anteprima lanciato il 28 dicembre 2026 che esegue il ciclo agente Codex di OpenAI senza costi aggiuntivi per BMA durante l'anteprima. I clienti pagano solo per l'inferenza dei modelli OpenAI su Bedrock e per le risorse AWS consumate dai propri agenti. Lo stato della conversazione e le chiamate ai modelli rimangono all'interno di Amazon Bedrock, mentre i comandi e gli strumenti vengono eseguiti su risorse di calcolo controllate dal cliente. Gli sviluppatori si autenticano tramite credenziali AWS IAM e firma SigV4 anziché con una chiave API di OpenAI.

Amazon Bedrock Managed Agents for OpenAI (BMA) è un servizio cloud di AWS lanciato in anteprima il 28 dicembre 2026 che gestisce agenti di intelligenza artificiale basati su modelli di OpenAI su Amazon Bedrock. Un agente di intelligenza artificiale è un programma che decide il passo successivo ed esegue strumenti in un ciclo finché un compito non termina.

**Noto anche come:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## Fatti chiave

- **Lancio e stato:** Rilasciato in anteprima da AWS il 28 dicembre 2026 [1]
- **Motore gestito:** Esegue il ciclo agente Codex di OpenAI tramite i percorsi di OpenAI Agents API [1]
- **Prezzi in anteprima:** Nessun costo aggiuntivo per BMA; si pagano l'uso dei modelli OpenAI e le risorse AWS [2]
- **Autenticazione:** Ruoli AWS IAM e firma SigV4; nessuna chiave API di OpenAI necessaria [2]
- **Regioni supportate:** us-east-1, us-east-2, us-west-2 e ap-south-1 (Mumbai) [2]
- **Limite di isolamento in anteprima:** Nessun isolamento per singolo utente all'interno dello stesso account e della stessa Regione AWS [4]

## Dati essenziali

- **Nome del servizio:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **Fornitore:** Amazon Web Services (AWS) con modelli di terze parti e ambiente di esecuzione (harness) di OpenAI [2]
- **Stato del rilascio:** Anteprima (lanciata il 28 dicembre 2026) [1]
- **Ambiente agente:** Ciclo agente OpenAI Codex [1]
- **Formato API:** OpenAI Agents API sotto /openai/v1/ [2]
- **Autenticazione:** Credenziali AWS IAM e Signature Version 4 (SigV4) [2]
- **Regioni dell'anteprima:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **Costi dell'anteprima:** Nessun costo aggiuntivo per BMA; tariffe standard per i modelli Bedrock e le risorse AWS [2]
- **Condivisione dati con OpenAI:** Nessuna; i modelli OpenAI vengono eseguiti all'interno di Amazon Bedrock [4]
- **Cancellazione della sessione:** Inaccessibile immediatamente alla cancellazione; eliminata entro 31 giorni [4]
- **Requisito per hosting autonomo:** codex 0.154.0 o successivo (exec server) [3]
- **Repository di riferimento:** github.com/openai-on-aws/bedrock-managed-agents [5]

## Cosa fa Amazon Bedrock Managed Agents for OpenAI

Amazon Bedrock Managed Agents for OpenAI (BMA) è un servizio cloud introdotto da AWS in anteprima il 28 dicembre 2026.[1] Esegue agenti di intelligenza artificiale basati sui modelli di OpenAI, consentendo ai team di non dover scrivere il proprio ciclo agente o archiviare autonomamente le conversazioni.[1][2]

BMA esegue l'ambiente di controllo (harness) Codex di OpenAI dietro endpoint modellati su Agents API di OpenAI sotto /openai/v1/.[1][2] Nel flusso di lavoro di esempio di AWS, un agente finanziario verifica una fattura fornitore da 18.400 dollari rispetto a un ordine d'acquisto da 16.000 dollari per 400 bracci porta-monitor.[1] Quando rileva il sovrapprezzo di 2.400 dollari, l'agente blocca il pagamento e avvisa il personale.[1] AWS pubblica inoltre modelli di riferimento funzionanti ed esempi nel repository GitHub openai-on-aws/bedrock-managed-agents.[2][5]

Altri due servizi Bedrock hanno nomi simili. Claude Managed Agents for Amazon Bedrock, in anteprima dal 1° dicembre 2026, esegue i modelli Claude di Anthropic.[6][8] Amazon Bedrock AgentCore può eseguire i comandi dell'agente e collegarne gli strumenti.[1][2]

## Funzionalità gestite da AWS all'interno di BMA

AWS gestisce il ciclo agente, le chiamate ai modelli e la cronologia delle sessioni su Amazon Bedrock, in modo che le applicazioni dei clienti possano concentrarsi sugli strumenti e sulle regole aziendali.[1][2] La tabella elenca le sei funzioni principali gestite da AWS all'interno di BMA.[1]

| Funzionalità | Cosa gestisce BMA |
| --- | --- |
| Ciclo agente (agent loop) | Chiama il modello, esegue gli strumenti richiesti e restituisce i risultati finché il compito non termina |
| Archiviazione delle sessioni | Salva la cronologia delle conversazioni affinché il lavoro possa essere messo in pausa e ripreso ore o giorni dopo |
| Compattazione del contesto | Condensa le conversazioni in crescita per rimanere entro la finestra di contesto del modello |
| Orchestrazione di sotto-agenti | Suddivide il lavoro indipendente tra sotto-agenti paralleli quando abilitato |
| Coordinamento degli strumenti | Instrada le chiamate degli strumenti verso le risorse di calcolo del cliente, i server MCP o AgentCore Gateway |
| Direzione in corso d'opera (steering) | Accetta nuove istruzioni dall'utente a metà turno o annulla un'esecuzione attiva |

I team possono salvare configurazioni di agenti riutilizzabili in BMA oppure definire un agente in linea all'apertura di una sessione.[2] A ciascun agente è inoltre possibile collegare istruzioni riutilizzabili chiamate competenze (skills) e server di strumenti Model Context Protocol (MCP).[1][2]

## Tre opzioni per l'esecuzione di comandi e strumenti

BMA esegue il modello e il ciclo agente.[2] I comandi e gli strumenti locali vengono eseguiti nell'account AWS del cliente o su una macchina sotto il suo controllo.[2] I clienti scelgono una delle tre opzioni.[1][2]

| Opzione | Cosa preparare | Caso d'uso ideale |
| --- | --- | --- |
| Nessuna (None) | Nessuna configurazione di calcolo aggiuntiva | Attività di sola conversazione o solo strumenti remoti |
| Hosting autonomo (Self-hosted) | Macchina, area di lavoro, rete e Codex exec server | Team che utilizzano macchine di sviluppo o container esistenti |
| AgentCore Runtime | Container AgentCore Runtime che esegue l'exec server | Team che desiderano risorse di calcolo gestite da AWS nel proprio account |

Quando utilizzano una macchina o un container in hosting autonomo, i clienti necessitano della versione 0.154.0 o successiva di codex, che fornisce il connettore codex exec-server.[3] L'exec server apre una connessione in uscita verso BMA e non accetta connessioni in entrata dal servizio.[2]

## Sicurezza, residenza dei dati e limiti di accesso nell'anteprima

Le applicazioni si autenticano su BMA con le credenziali dei ruoli AWS IAM e la firma Signature Version 4 (SigV4) anziché con una chiave API di OpenAI.[1][2] Poiché AWS ospita i modelli OpenAI all'interno di Amazon Bedrock, BMA non invia dati di sessione o prompt a OpenAI.[4]

BMA archivia gli elementi e gli eventi della conversazione crittografati a riposo all'interno della Regione AWS della sessione finché il cliente non elimina la sessione stessa.[4] Per impostazione predefinita, AWS crittografa i record archiviati con una chiave di proprietà di AWS e consente agli account di fornire invece una chiave AWS KMS gestita dal cliente.[1][4] L'eliminazione di una sessione blocca immediatamente l'accesso, mentre la cancellazione completa inizia a 28 giorni e termina entro 31 giorni.[4] AWS CloudTrail registra automaticamente le chiamate alle API di gestione di BMA, mentre la registrazione degli eventi relativi ai dati di sessione richiede un selettore di eventi avanzato e comporta addebiti separati per gli eventi di dati di CloudTrail.[1][4]

L'anteprima presenta un limite importante: BMA non separa gli utenti all'interno di uno stesso account e di una stessa Regione.[4] Chiunque disponga delle autorizzazioni IAM per le sessioni e gli agenti BMA in tale contesto può visualizzare, utilizzare ed eliminare ogni sessione e agente salvato, inclusi quelli creati da altre persone.[4]

## Prezzi, Regioni supportate e prerequisiti

Durante l'anteprima, AWS non applica alcun costo aggiuntivo per BMA in sé.[2] I clienti pagano le tariffe standard di Amazon Bedrock per l'inferenza dei modelli OpenAI.[2][7] Gli account pagano inoltre per le risorse AWS utilizzate dai propri agenti, tra cui AgentCore Runtime, Amazon ECR, Amazon S3, CloudWatch Logs e i servizi di rete.[2] AWS dichiara che i prezzi di BMA sono soggetti a modifiche al momento della disponibilità generale.[2]

AWS offre l'anteprima di BMA in quattro Regioni:[2]

- US East (Virginia settentrionale, us-east-1)[2]
- US East (Ohio, us-east-2)[2]
- US West (Oregon, us-west-2)[2]
- Asia Pacific (Mumbai, ap-south-1)[2]

La Regione Asia Pacific (Seul) non figura nell'elenco delle Regioni dell'anteprima.[2] Per iniziare sono necessari un account AWS in una Regione supportata, l'accesso su Bedrock ai modelli OpenAI e due ruoli IAM.[1][3] I clienti specificano i modelli tramite un ID di profilo di inferenza con prefisso geografico, come us.openai.gpt-5.4 (solo Stati Uniti) o global.openai.gpt-5.6-luna (qualsiasi Regione commerciale).[1][3] Nella Regione di Mumbai, BMA accetta solo i prefissi dei profili di inferenza global e in.[3]

## Domande frequenti

### Cos'è Amazon Bedrock Managed Agents for OpenAI?

Amazon Bedrock Managed Agents for OpenAI (BMA) è un servizio AWS in anteprima lanciato il 28 dicembre 2026 che esegue il ciclo agente Codex di OpenAI su Amazon Bedrock. AWS gestisce l'archiviazione delle conversazioni, l'instradamento degli strumenti e le chiamate ai modelli, mentre i comandi vengono eseguiti su risorse di calcolo controllate dal cliente. [1][2]

### Quanto costa Amazon Bedrock Managed Agents for OpenAI?

AWS non addebita alcuna tariffa separata per BMA durante il periodo di anteprima. I clienti pagano l'utilizzo dei modelli OpenAI ai prezzi di Amazon Bedrock più le risorse AWS come AgentCore Runtime, S3, CloudWatch Logs e la rete. AWS precisa che i prezzi di BMA potrebbero variare al momento della disponibilità generale. [2][7]

### Serve una chiave API di OpenAI per usare Amazon Bedrock Managed Agents?

No, gli sviluppatori non hanno bisogno di una chiave API di OpenAI per utilizzare BMA. Le applicazioni firmano le richieste con le credenziali dei ruoli AWS IAM e SigV4, e AWS esegue i modelli OpenAI all'interno di Amazon Bedrock senza condividere i dati di sessione con OpenAI. [2][4]

### Dove esegue i comandi e gli strumenti Amazon Bedrock Managed Agents?

I comandi e gli strumenti locali vengono eseguiti al di fuori del ciclo gestito di Bedrock, in un ambiente di esecuzione controllato dal cliente. I team possono scegliere di non avere alcun ambiente locale per le attività esclusivamente remote, di usare una macchina in hosting autonomo con codex 0.154.0 o versione successiva, oppure un container Amazon Bedrock AgentCore Runtime. [1][2][3]

### Amazon Bedrock Managed Agents for OpenAI è disponibile a livello generale?

No, a dicembre 2026 BMA è in fase di anteprima e non in disponibilità generale. AWS offre l'anteprima in quattro Regioni: US East (Virginia settentrionale, us-east-1), US East (Ohio, us-east-2), US West (Oregon, us-west-2) e Asia Pacific (Mumbai, ap-south-1), mentre Seul non è presente nell'elenco. [1][2]

### In che modo Bedrock Managed Agents for OpenAI differisce da Claude Managed Agents su Bedrock?

Amazon Bedrock Managed Agents for OpenAI esegue i modelli OpenAI con il ciclo agente Codex di OpenAI. Claude Managed Agents for Amazon Bedrock, in anteprima dal 1° dicembre 2026, esegue invece i modelli Claude di Anthropic. [1][6][8]

## Frasi citabili

- AWS ha lanciato Amazon Bedrock Managed Agents for OpenAI (BMA) in anteprima il 28 dicembre 2026, eseguendo il ciclo agente Codex di OpenAI su Amazon Bedrock. [1]
- BMA espone endpoint conformi a Agents API di OpenAI sotto /openai/v1/ e autentica le chiamate con AWS IAM e SigV4 anziché con una chiave API di OpenAI. [2]
- AWS non applica alcun costo separato per BMA durante l'anteprima, fatturando ai clienti solo l'inferenza dei modelli OpenAI su Bedrock e le risorse AWS come AgentCore Runtime, ECR, S3, CloudWatch Logs e la rete. [2][7]
- L'anteprima di BMA è disponibile in quattro Regioni AWS: us-east-1, us-east-2, us-west-2 e ap-south-1 (Mumbai). [2]
- BMA conserva i dati delle conversazioni crittografati nella Regione AWS della sessione senza inviarli a OpenAI, rende le sessioni eliminate immediatamente inaccessibili e completa la cancellazione entro 31 giorni. [4]
- Nell'anteprima, BMA non prevede isolamento per singolo utente: chiunque disponga di accesso IAM alle sessioni e agli agenti BMA nello stesso account e nella stessa Regione può visualizzarli, utilizzarli ed eliminarli tutti. [4]
- BMA richiede ID di profilo di inferenza con prefisso geografico (con Mumbai che accetta solo i prefissi global. e in.) e richiede codex 0.154.0 o versione successiva per gli ambienti di esecuzione in hosting autonomo. [3]

## Cronologia

- 2026-12-01: AWS ha annunciato l'anteprima di Claude Managed Agents for Amazon Bedrock, un servizio analogo per i modelli Claude di Anthropic. [8]
- 2026-12-28: AWS ha lanciato Amazon Bedrock Managed Agents for OpenAI (BMA) in anteprima in quattro Regioni AWS. [1][2]

## Fonti

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. pubblicato 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (verificato 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (verificato 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (verificato 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (verificato 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (verificato 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. pubblicato 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (verificato 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (verificato 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). pubblicato 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (verificato 2026-12-29; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." Versione 42c7e14c, 2026-12-29. https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai)
