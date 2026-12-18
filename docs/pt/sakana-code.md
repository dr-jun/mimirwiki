---
title: "Sakana Code"
subtitle: "Infraestrutura de agente de programação de código aberto lançada pela Sakana AI"
canonical_url: https://mimirwiki.com/pt/wiki/sakana-code
language: pt
page_class: entity
revision_sha256: d73b2bad430e8e81199aea1e5f52408cabd9c3b883b9cfd476853cdcd511d64a
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/sakana-code.md
  txt: https://mimirwiki.com/pt/wiki/sakana-code.txt
  json: https://mimirwiki.com/pt/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/pt/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/pt/wiki/sakana-code](https://mimirwiki.com/pt/wiki/sakana-code)

# Sakana Code

> A Sakana AI introduziu o Sakana Code para permitir que desenvolvedores e não engenheiros inspecionem repositórios, executem comandos controlados por permissão e gerem relatórios ou gráficos com fontes a partir de documentos locais e planilhas. O motor principal e a CLI são publicados no GitHub sob a licença Apache 2.0 com uma arquitetura de plug-ins que abrange o loop de controle, o conjunto de ferramentas, a interface de usuário, o prompt de sistema editável e o middleware WebAssembly. Embora o software de infraestrutura em si seja de código aberto, a execução do modelo padrão Fugu Max v2 exige uma conta na Sakana API Platform cobrada por token, com um crédito promocional gratuito de 10 dólares oferecido até 31 de janeiro de 2027.

O Sakana Code é uma infraestrutura de agente de programação extensível e de código aberto lançada pela Sakana AI em 15 de dezembro de 2026, oferecendo um aplicativo de desktop e uma interface de linha de comando associados por padrão ao modelo de orquestração Fugu Max v2.

**Também conhecido como:** SakanaCode, Sakana AI Coding Agent

## Fatos principais

- **Desenvolvedor:** Sakana AI [1]
- **Data de Lançamento:** 15 de dezembro de 2026 [1]
- **Licença:** Apache 2.0 (motor principal e CLI) [1]
- **Modelo Padrão:** Fugu Max v2 (Sakana API Platform) [1]
- **Plataformas:** Aplicativo de desktop para macOS; CLI para macOS e Linux (suporte para Windows planejado) [1]

## Dados básicos

- **Desenvolvedor:** Sakana AI [1]
- **Lançamento Inicial:** 15 de dezembro de 2026 [1]
- **Repositório:** github.com/SakanaAI/SakanaCode [2]
- **Licença:** Apache 2.0 [2]
- **Modelo Padrão:** Fugu Max v2 [1]
- **Preços da API:** $1,00 de entrada / $4,50 de saída / $0,10 em cache por 1 milhão de tokens [4]

## Visão Geral e Arquitetura

O Sakana Code é uma infraestrutura de agente de programação projetada para orquestrar modelos de linguagem em fluxos de trabalho de desenvolvimento de software e análise de documentos. Anunciado pela Sakana AI em 15 de dezembro de 2026, ele é distribuído como um aplicativo de desktop para macOS junto com uma interface de linha de comando para macOS e Linux, com suporte para Windows listado como planejado. O código-fonte do motor principal e da CLI é publicado no repositório público do GitHub SakanaAI/SakanaCode sob a licença Apache 2.0. Em vez de fixar um único fluxo de trabalho, a infraestrutura expõe uma arquitetura de plug-ins modular que permite aos desenvolvedores substituir ou estender o loop de controle do agente, o conjunto de ferramentas disponível, a interface de usuário, o prompt de sistema editável e o middleware baseado em WebAssembly.[1][2][5]

## Capacidades e Fluxos de Trabalho

Além de ler e editar código-fonte, o Sakana Code pode inspecionar arquivos locais, executar comandos de shell com permissão explícita do usuário e analisar documentos de negócios ou planilhas para produzir relatórios e gráficos com fontes. De acordo com as notas de lançamento da Sakana AI e a cobertura da imprensa tecnológica japonesa, o cliente de desktop também suporta a importação de arquivos do Google Drive para que usuários não engenheiros possam combinar documentos em nuvem com a análise do espaço de trabalho local. Avisos de permissão e instruções de sistema editáveis são integrados à infraestrutura para que as equipes possam inspecionar e restringir a forma como o agente interage com ambientes locais.[1][5][6]

## Modelo Padrão e Preços da API

O Sakana Code é associado por padrão ao Fugu Max v2, uma versão atualizada do modelo de orquestração Fugu Max da Sakana AI introduzida pela primeira vez em setembro de 2026. É importante distinguir o software de infraestrutura de código aberto do serviço de modelo hospedado: embora o Sakana Code em si seja distribuído sob a licença Apache 2.0, chamar o Fugu Max v2 exige o registro na Sakana API Platform. No catálogo de modelos da Sakana API Platform, o Fugu Max v2 é precificado em $1,00 por milhão de tokens de entrada, $4,50 por milhão de tokens de saída e $0,10 por milhão de tokens de entrada em cache. Para incentivar a adoção precoce, a Sakana AI ofereceu 10 dólares em créditos de API gratuitos até 31 de janeiro de 2027, o que a ITmedia relatou estar limitado às primeiras 5.000 contas.[1][3][4][6]

## Disponibilidade e Detalhes Não Confirmados

No lançamento, o aplicativo de desktop é limitado ao macOS, enquanto os usuários de Linux são atendidos por meio da CLI e o suporte ao Windows permanece como um item futuro no roteiro. Como o lançamento ocorreu em 15 de dezembro de 2026, comparações de benchmarks independentes de terceiros com outras infraestruturas concorrentes de agentes de programação, níveis de implantação empresarial ou regional, e o gasto típico de tokens no mundo real sob cargas de trabalho pesadas de várias etapas ainda não foram documentados de forma independente.[1][5][6]

## Perguntas frequentes

### O Sakana Code é totalmente gratuito para uso?

O motor principal e a CLI do Sakana Code são de código aberto sob a licença Apache 2.0, mas o uso do modelo hospedado padrão Fugu Max v2 exige uma conta na Sakana API Platform cobrada por token, com um crédito promocional de 10 dólares disponível até 31 de janeiro de 2027. [1][2][4][6]

### Quais sistemas operacionais o Sakana Code suporta no lançamento?

No lançamento em 15 de dezembro de 2026, o Sakana Code suporta um aplicativo de desktop para macOS e uma CLI para macOS e Linux, com suporte para Windows planejado. [1][5]

### Como os desenvolvedores podem personalizar o Sakana Code?

O Sakana Code fornece uma arquitetura de plug-ins que permite substituir ou estender o loop de controle, o conjunto de ferramentas, a interface de usuário, o prompt de sistema editável e o middleware WebAssembly. [1][2]

### Usuários não engenheiros podem usar o Sakana Code para documentos que não sejam de programação?

Sim. O Sakana Code suporta a análise de documentos locais e planilhas para produzir relatórios e gráficos com fontes, e seu aplicativo de desktop pode importar arquivos do Google Drive. [1][5][6]

## Frases citáveis

- A Sakana AI lançou o Sakana Code em 15 de dezembro de 2026 como uma infraestrutura de agente de programação extensível com um aplicativo de desktop para macOS e uma CLI para macOS e Linux. [1][5]
- O motor principal e a CLI do Sakana Code são publicados no GitHub sob a licença Apache 2.0 com suporte a plug-ins para o loop de controle, conjunto de ferramentas, interface de usuário e middleware WebAssembly. [1][2]
- O Sakana Code usa o Fugu Max v2 como seu modelo de orquestração padrão por meio da Sakana API Platform. [1][4]
- Os preços da API do Fugu Max v2 estão listados em $1,00 por milhão de tokens de entrada, $4,50 por milhão de tokens de saída e $0,10 por milhão de tokens de entrada em cache. [4][6]
- A Sakana AI ofereceu um crédito de API promocional de 10 dólares até 31 de janeiro de 2027, relatado pela ITmedia como disponível para as primeiras 5.000 contas. [1][6]

## Linha do tempo

- 2026-09-11: A Sakana AI apresenta o modelo de orquestração Fugu Max. [3]
- 2026-12-15: A Sakana AI lança o Sakana Code (aplicativo de desktop e CLI) sob a licença Apache 2.0 junto com o Fugu Max v2 na Sakana API Platform. [1][2][5]
- 2027-01-31: Data de término programada para a promoção de lançamento de 10 dólares em créditos de API gratuitos. [1][6]

## Fontes

1. Sakana Code Release. Sakana AI. publicado 2026-12-15. https://sakana.ai/sakana-code-release/ (verificado 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (verificado 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. publicado 2026-09-11. https://sakana.ai/fugu-max-release/ (verificado 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (verificado 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). publicado 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (verificado 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. publicado 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (verificado 2026-12-17; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Sakana Code." Versão d73b2bad, 2026-12-17. https://mimirwiki.com/pt/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/pt/wiki/sakana-code](https://mimirwiki.com/pt/wiki/sakana-code)
