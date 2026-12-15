---
title: "Agentic Resource Discovery (ARD)"
subtitle: "Especificação aberta de descoberta federada que permite aos clientes de IA localizar ferramentas externas, habilidades, servidores MCP e agentes antes da invocação"
canonical_url: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
language: pt
page_class: concept
revision_sha256: 46f64d5bbd2407404c3deb357b50147c1ad26631052e9b6265f8d4bd22489aff
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/pt/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/pt/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/pt/wiki/agentic-resource-discovery](https://mimirwiki.com/pt/wiki/agentic-resource-discovery)

# Agentic Resource Discovery (ARD)

> Publicada como Proposta v0.91 em 26 de agosto de 2026 (elaborada por colaboradores do Google e da Hugging Face junto com R.V. Guha), a especificação ARD integra-se ao AI Catalog (/.well-known/ai-catalog.json) por meio de manifestos /.well-known/ard.json e consultas POST /search. Em 14 de dezembro de 2026, o Google Developers Blog destacou o alinhamento do ecossistema entre SAP Agent Gateway, AWS, Microsoft e GitHub, Cisco, Snowflake, Hugging Face e Google, além de pesquisas conjuntas em confiança criptográfica com o MIT Media Lab e a Cisco Outshift.

Agentic Resource Discovery (ARD) é uma especificação aberta de descoberta que permite aos clientes de IA consultar serviços de descoberta federados para localizar capacidades externas, como agentes, servidores MCP, habilidades, plugins e APIs antes de invocá-los. O ARD atua estritamente antes da execução e baseia-se em inventários legíveis por máquina do AI Catalog.

**Também conhecido como:** ARD, Agent Resource Discovery, Descoberta de Recursos Agênticos

## Fatos principais

- **Versão da especificação:** Proposta v0.91 (26 de agosto de 2026) (em 2026-12-15) [3]
- **Manifestos Well-Known:** /.well-known/ard.json e /.well-known/ai-catalog.json [1]
- **Tipos de recursos indexados:** Plugins de agente, habilidades, servidores MCP, agentes A2A [1]
- **Status do rascunho IETF:** Internet-Draft individual (30 out 2026; não é RFC) (em 2026-12-15) [6]
- **Alinhamento do ecossistema:** SAP, AWS, Microsoft/GitHub, Cisco, Snowflake, HF, Google (em 2026-12-15) [1]

## Dados básicos

- **Nome da especificação:** Agentic Resource Discovery (ARD) [2]
- **Abreviação:** ARD [2]
- **Versão da proposta:** v0.91 (datada de 26 de agosto de 2026) [3]
- **Autores da v0.91:** Junjie Bu (Google), R.V. Guha, Shaun Smith (HF) [3]
- **Camada complementar:** AI Catalog (ai-catalog.io) [4]
- **Formato de descrição:** Nós e espaços de nomes JSON-LD [3]
- **Submissão ao IETF:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **Limite de escopo:** Apenas descoberta pré-invocação (não é um runtime) [2]

## Propósito do Agentic Resource Discovery e relação com o AI Catalog

Agentic Resource Discovery (ARD) define como clientes de IA perguntam a serviços de descoberta ('finders') quais capacidades externas existem para determinada tarefa antes de executar qualquer ação.[2][3] O ARD explicitamente não é um ambiente de execução e não substitui protocolos como MCP, A2A ou Agent Skills; assim que um cliente localiza uma entrada correspondente, ele invoca esse recurso usando seu próprio protocolo nativo e controles de acesso.[1][2]

O ARD opera sobre a especificação complementar AI Catalog: publicadores expõem inventários de recursos legíveis por máquina em `/.well-known/ai-catalog.json`, enquanto o ARD define manifestos prontos para busca (`/.well-known/ard.json`), consultas `POST /search` em tempo de execução e encaminhamentos federados entre múltiplos finders independentes utilizando descrições JSON-LD.[1][3][4][5]

## Tipos de recursos indexados pelo Agentic Resource Discovery

De acordo com a visão geral de 14 de dezembro de 2026 do Google Developers Blog, o AI Catalog e os finders do ARD atualmente indexam quatro categorias principais de recursos para que os clientes carreguem progressivamente apenas as ferramentas ou os agentes necessários para um fluxo de trabalho.[1]

| Tipo de recurso | Empacotamento / Descritor | Como o ARD resolve | Fonte |
| --- | --- | --- | --- |
| Plugins de agente | Manifesto `plugin.json` com `skills/` e `mcp.json` opcionais | Indexado para descoberta de pacotes antes do carregamento | [1] |
| Habilidades de agente | Instruções `SKILL.md` e pacotes com múltiplos arquivos | Classificado via `representativeQueries` para divulgação progressiva | [1] |
| Clientes e servidores MCP | MCP Server Cards | `POST /search` resolve endpoints de transporte remotos e versões de protocolo | [1] |
| Agentes A2A | Agent Card, `urn:air:<publisher>:...`, manifesto de confiança assinado | Vincula capacidades de agentes pares a uma identidade verificável do publicador | [1] |

## Alinhamento do ecossistema do Agentic Resource Discovery e status do rascunho IETF

Em 14 de dezembro de 2026, o Google Developers Blog relatou o alinhamento do ecossistema em torno da descoberta aberta de agentes envolvendo SAP (que integrou o AI Catalog e o ARD ao SAP Agent Gateway em disponibilidade geral), AWS, Microsoft e GitHub, Cisco, Snowflake, Hugging Face e Google, além de implementações de referência listadas pelo grupo de trabalho do ARD.[1][7] A publicação também destacou pesquisas conjuntas do MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) e Google para conectar catálogos corporativos e desenvolvedores independentes com confiança criptográfica.[1]

Em paralelo, um Internet-Draft individual do IETF, `draft-jimenez-dawn-ard-initial-contact-00` (elaborado por Jaime Jimenez, Junjie Bu e Jari Arkko, atualizado pela última vez em 30 de outubro de 2026), documenta os mecanismos de contato inicial do ARD.[6] O IETF Datatracker observa que se trata de uma submissão individual sem fluxo RFC definido, sem endosso do IETF e sem status formal no processo de padrões do IETF.[6]

## Limites de padronização e adoção do Agentic Resource Discovery

Em 15 de dezembro de 2026, o ARD v0.91 permanece como uma proposta de especificação, e o documento complementar do IETF é um Internet-Draft individual, e não um padrão adotado por grupo de trabalho ou uma RFC finalizada.[3][6]

A interoperabilidade real entre fornecedores, as taxas de adoção em produção na AWS, Microsoft/GitHub, Cisco, Snowflake e demais plataformas citadas, bem como o escopo exato de recursos suportado pela implementação de cada fornecedor, requerem verificação independente fornecedor por fornecedor.[1][7]

## Perguntas frequentes

### O Agentic Resource Discovery (ARD) substitui o MCP ou o A2A?

Não. O ARD atua estritamente antes da invocação para ajudar clientes de IA a encontrar recursos externos. Uma vez descobertos, servidores MCP, agentes A2A, habilidades ou APIs são invocados por meio de seus próprios protocolos nativos e controles de acesso. [1][2]

### Como o ARD e o AI Catalog funcionam juntos?

O AI Catalog define como publicadores listam recursos em /.well-known/ai-catalog.json, enquanto o ARD se baseia nele com manifestos /.well-known/ard.json, consultas POST /search em tempo de execução e encaminhamentos federados entre finders. [1][4][5]

### O ARD é um padrão oficial RFC do IETF?

Não. Em 15 de dezembro de 2026, draft-jimenez-dawn-ard-initial-contact-00 (atualizado em 30 de outubro de 2026) é um Internet-Draft individual sem fluxo RFC nem endosso formal do IETF, e a especificação ARD v0.91 é uma proposta. [3][6]

### Quais plataformas foram citadas como alinhadas em torno do ARD em dezembro de 2026?

Em 14 de dezembro de 2026, o Google Developers Blog citou o SAP Agent Gateway (disponibilidade geral), AWS, Microsoft e GitHub, Cisco, Snowflake, Hugging Face e Google, além de pesquisas conjuntas com o MIT Media Lab e a Cisco Outshift. [1]

## Frases citáveis

- Agentic Resource Discovery (ARD) é uma especificação aberta de descoberta pré-invocação (Proposta v0.91, 26 de agosto de 2026) que usa JSON-LD para ajudar clientes de IA a localizar ferramentas externas, habilidades, servidores MCP e agentes. [2][3]
- O ARD baseia-se no AI Catalog (/.well-known/ai-catalog.json) definindo manifestos /.well-known/ard.json, consultas POST /search e encaminhamentos federados entre finders independentes. [1][4][5]
- Em 14 de dezembro de 2026, o Google Developers Blog relatou alinhamento em torno da descoberta aberta de agentes envolvendo SAP Agent Gateway (GA), AWS, Microsoft e GitHub, Cisco, Snowflake, Hugging Face e Google. [1]
- Pesquisa conjunta do MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) e Google explora a conexão entre catálogos corporativos e desenvolvedores independentes com confiança criptográfica. [1]
- O documento IETF draft-jimenez-dawn-ard-initial-contact-00 (atualizado em 30 de outubro de 2026) é um Internet-Draft individual sem endosso formal do IETF ou status de RFC. [6]

## Linha do tempo

- 2026-08-26: É publicada a Proposta v0.91 da especificação ARD, reformulando a camada de descrição de descoberta federada em JSON-LD e espaços de nomes. [3]
- 2026-10-30: O Internet-Draft individual draft-jimenez-dawn-ard-initial-contact-00 sobre o contato inicial do ARD é atualizado no IETF Datatracker. [6]
- 2026-12-14: O Google Developers Blog detalha a integração do ARD e do AI Catalog no SAP Agent Gateway, o alinhamento amplo de plataformas e a pesquisa conjunta sobre confiança com o MIT Media Lab e a Cisco Outshift. [1]

## Fontes

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. publicado 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (verificado 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (verificado 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. publicado 2026-08-26. https://agenticresourcediscovery.org/spec/ (verificado 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (verificado 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (verificado 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. publicado 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (verificado 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (verificado 2026-12-15; tier 3: official site)

## Citar esta página

Mimirwiki. "Agentic Resource Discovery (ARD)." Versão 46f64d5b, 2026-12-15. https://mimirwiki.com/pt/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/pt/wiki/agentic-resource-discovery](https://mimirwiki.com/pt/wiki/agentic-resource-discovery)
