---
title: "Amazon Shopping MCP"
subtitle: "Protocolo de comércio entre agentes que conecta a descoberta do Instinct ao checkout do Alexa for Shopping"
canonical_url: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
language: pt
page_class: entity
revision_sha256: b49919dd7a1652f186c0ac1cdb784b46fbd7a60df87f4203a60201480ecdfcdd
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/pt/wiki/amazon-shopping-mcp](https://mimirwiki.com/pt/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> Disponível para todos os usuários do Instinct nos EUA pelo iMessage e pelo RCS, sem necessidade de vincular uma conta Amazon, a integração combina o contexto pessoal do Instinct com o catálogo da Amazon, que tem centenas de milhões de produtos. O Instinct, no entanto, não conclui compras: os usuários seguem um link de transferência para o Alexa for Shopping, no site ou no aplicativo da Amazon, para pesquisar detalhes e finalizar a compra. A TechCrunch observou que a medida contrasta com o bloqueio do agente Muse, da Meta, pela Amazon em setembro de 2026.

O Shopping Model Context Protocol (MCP) da Amazon é uma integração de comércio entre agentes, apresentada em 21 de dezembro de 2026, que permite a um assistente de IA externo (começando pelo Instinct) obter recomendações de produtos personalizadas do Alexa for Shopping, mantendo o login da conta e a finalização da compra dentro da Amazon.

**Também conhecido como:** Amazon Shopping Model Context Protocol, Parceria Amazon Instinct, MCP do Alexa for Shopping

## Fatos principais

- **Data de lançamento:** 21 de dezembro de 2026 (somente EUA) [1]
- **Primeiro parceiro:** Instinct (iMessage e RCS) [1]
- **Base do protocolo:** Shopping MCP (Model Context Protocol) [1]
- **Conta necessária:** Não para descoberta; sim para checkout [1]
- **Responsável pelo checkout:** Alexa for Shopping (aplicativo e web da Amazon) [2]

## Dados básicos

- **Nome da integração:** Amazon Shopping MCP [1]
- **Operador:** Amazon (AI Commerce) [1]
- **Primeiro agente externo:** Instinct (fundador: Noah Shinn) [1]
- **Data de lançamento:** 21 de dezembro de 2026 [1]
- **Canais:** iMessage e RCS (usuários dos EUA) [1]
- **Escopo do catálogo:** Centenas de milhões de produtos [1]
- **Destino da transferência:** Alexa for Shopping (aplicativo / web) [2]
- **Padrão de base:** Model Context Protocol (MCP) [6]

## Visão geral do Amazon Shopping MCP e lançamento com o Instinct

Em **21 de dezembro de 2026**, a **Amazon** anunciou uma parceria com o assistente pessoal de IA **Instinct** (fundado por **Noah Shinn**), o primeiro acordo divulgado que conecta um agente de IA externo à loja da Amazon por meio do **Shopping Model Context Protocol (MCP)** da empresa.[1][2][3] O **MCP** é um padrão aberto (mantido em `modelcontextprotocol`, com revisões de especificação como `2025-11-25`) criado para conectar modelos de IA a ferramentas e fontes de dados externas.[6][7][8]

Ed Banti, vice-presidente de AI Commerce da Amazon, afirmou que a integração permite que **usuários do Instinct nos EUA**, pelo **iMessage** e pelo **RCS**, recebam recomendações personalizadas do **Alexa for Shopping** em todo o catálogo da Amazon, com centenas de milhões de itens.[1][5]

## Fluxo do Amazon Shopping MCP e modelo de transferência

A integração separa a **descoberta de produtos** do **checkout**:[1][2]

| Etapa | Plataforma | Conta necessária? |
| --- | --- | --- |
| Descoberta e filtragem | Instinct (iMessage / RCS) | Sem configuração nem login na Amazon |
| Pesquisa aprofundada e carrinho | Alexa for Shopping (aplicativo / web da Amazon) | Opcional até a compra |
| Finalização da compra | Aplicativo / web da Amazon | Sim (login na conta Amazon) |

Usando exemplos como tênis de corrida para maratona ou ingredientes para torta de maçã, filtrados por CEP, a Amazon explicou que o Instinct lembra as preferências informadas entre conversas, refina as opções e envia ao usuário um **link de transferência** para continuar no **Alexa for Shopping**, no site ou no aplicativo da própria Amazon, onde é possível revisar itens complementares e preços e concluir a compra com segurança.[1][3]

## Contexto estratégico do Amazon Shopping MCP

A TechCrunch e a The Next Web descreveram o modelo do Instinct como uma abordagem de geração de leads que permite à Amazon participar do comércio agêntico **em seus próprios termos**, sem ceder o controle do checkout nem as taxas de transação.[2][3] A TechCrunch observou que a Amazon **bloqueou o agente de compras Muse, da Meta**, em sua plataforma de e-commerce em **setembro de 2026**, depois que a Meta indicou que o Muse poderia cobrar um percentual das transações viabilizadas pelo agente.[2][3]

Os termos comerciais entre a Amazon e o Instinct **não foram divulgados**.[2]

## Amazon Shopping MCP: itens não confirmados

Até 22 de dezembro de 2026, os **termos financeiros ou de divisão de receita** do acordo com o Instinct, as **especificações técnicas de API e esquema** do endpoint proprietário do Shopping MCP da Amazon, as **datas de lançamento internacional** além dos EUA e os **prazos para a integração de outros agentes de IA externos** não foram divulgados nas fontes analisadas.[1][2]

## Perguntas frequentes

### O que é o Amazon Shopping MCP?

É a integração de comércio entre agentes da Amazon, baseada no conceito do Model Context Protocol (MCP), que permite a assistentes de IA externos, como o Instinct, solicitar recomendações personalizadas de produtos da Amazon ao Alexa for Shopping. [1][3]

### Os usuários podem comprar produtos diretamente no Instinct?

Não. O Instinct cuida da descoberta e das recomendações e, em seguida, fornece um link para continuar no Alexa for Shopping, no aplicativo ou no site da Amazon, onde a compra é finalizada. [1][2]

### Os usuários do Instinct precisam vincular uma conta Amazon?

Não é preciso conta nem configuração para descobrir recomendações da Amazon dentro do Instinct pelo iMessage ou pelo RCS, mas é necessário fazer login em uma conta Amazon para concluir a compra. [1][2]

### Como isso difere da postura da Amazon em relação ao Muse, da Meta?

A TechCrunch informou que a Amazon bloqueou o Muse da Meta em setembro de 2026, por preocupações com agentes que cobram uma parcela das transações, enquanto o Instinct devolve o consumidor ao aplicativo ou ao site da Amazon para finalizar a compra. [2][3]

### Onde a integração entre a Amazon e o Instinct está disponível?

No lançamento, em 21 de dezembro de 2026, ela está disponível para todos os usuários do Instinct nos EUA, pelo iMessage e pelo RCS. [1][5]

## Frases citáveis

- Em 21 de dezembro de 2026, a Amazon fez parceria com o Instinct por meio do Shopping Model Context Protocol (MCP) da Amazon, para recomendações de compras entre agentes. [1][3]
- O recurso está disponível para todos os usuários do Instinct nos EUA pelo iMessage e pelo RCS, sem necessidade de vincular uma conta Amazon para a descoberta de produtos. [1][5]
- O Instinct não consegue concluir compras; os usuários clicam em um link de transferência para o Alexa for Shopping, no aplicativo ou no site da Amazon, para finalizar a compra. [1][2]
- Os termos comerciais da parceria entre Amazon e Instinct não foram divulgados. [2]
- Em setembro de 2026, a Amazon já havia bloqueado o agente de compras Muse, da Meta, em sua plataforma de e-commerce. [2][3]

## Linha do tempo

- 2026-09: A Amazon bloqueia o agente de compras Muse, da Meta, em sua plataforma de e-commerce. [2]
- 2026-12-21: A Amazon e o Instinct lançam recomendações de compras por iMessage e RCS nos EUA, baseadas no Shopping MCP e no Alexa for Shopping. [1][2]

## Fontes

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. publicado 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (verificado 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. publicado 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (verificado 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). publicado 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (verificado 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (verificado 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). publicado 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (verificado 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (verificado 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (verificado 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (verificado 2026-12-22; tier 3: official site)

## Citar esta página

Mimirwiki. "Amazon Shopping MCP." Versão b49919dd, 2026-12-22. https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/pt/wiki/amazon-shopping-mcp](https://mimirwiki.com/pt/wiki/amazon-shopping-mcp)
