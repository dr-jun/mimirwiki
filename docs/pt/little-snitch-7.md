---
title: "Little Snitch 7"
subtitle: "Firewall de aplicativos e monitor de rede para macOS da Objective Development que introduz um Assistente de Pesquisa sob demanda"
canonical_url: https://mimirwiki.com/pt/wiki/little-snitch-7
language: pt
page_class: entity
revision_sha256: ffc6b9d26bf6766dd888adb1ab10337a46b33bf903a1355260bfc84b415e9d8c
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/little-snitch-7.md
  txt: https://mimirwiki.com/pt/wiki/little-snitch-7.txt
  json: https://mimirwiki.com/pt/wiki/little-snitch-7.json
  jsonld: https://mimirwiki.com/pt/wiki/little-snitch-7.jsonld
translations:
  en: https://mimirwiki.com/wiki/little-snitch-7
  ko: https://mimirwiki.com/ko/wiki/little-snitch-7
  ja: https://mimirwiki.com/ja/wiki/little-snitch-7
  zh: https://mimirwiki.com/zh/wiki/little-snitch-7
  es: https://mimirwiki.com/es/wiki/little-snitch-7
  de: https://mimirwiki.com/de/wiki/little-snitch-7
  fr: https://mimirwiki.com/fr/wiki/little-snitch-7
  ru: https://mimirwiki.com/ru/wiki/little-snitch-7
  it: https://mimirwiki.com/it/wiki/little-snitch-7
  hi: https://mimirwiki.com/hi/wiki/little-snitch-7
  ar: https://mimirwiki.com/ar/wiki/little-snitch-7
---

> Canonical page: [https://mimirwiki.com/pt/wiki/little-snitch-7](https://mimirwiki.com/pt/wiki/little-snitch-7)

# Little Snitch 7

> O Little Snitch 7 (versão 7.0, compilação 8100) é um firewall de aplicativos lançado pela Objective Development em 7 de dezembro de 2026, compatível com o macOS 15.4 a 27. Ele inclui, nos alertas de conexão, um Assistente de Pesquisa sob demanda que explica destinos desconhecidos por meio de um servidor proxy na União Europeia, com consultas à Anthropic quando a informação não está em cache. Também substitui o antigo menu de status por uma Central de Controle interativa.

O Little Snitch 7 é a sétima versão principal do firewall de aplicativos e monitor de rede para macOS da Objective Development. Lançado em 7 de dezembro de 2026, ele exibe as conexões de rede dos aplicativos e permite autorizar ou bloquear o tráfego por meio de regras personalizadas.

**Também conhecido como:** Little Snitch 7.0, Little Snitch da Objective Development

## Fatos principais

- **Desenvolvedora:** Objective Development (Áustria) [1]
- **Data de lançamento:** 2026-12-07 (versão 7.0, compilação 8100) (em 2026-12-08) [2]
- **Versões compatíveis do macOS:** macOS 15.4 a 27 (compatibilidade prevista até o macOS 30) (em 2026-12-08) [3]
- **Atualizações de segurança:** Previstas até o fim de dezembro de 2031 (em 2026-12-08) [3]
- **Política de atualização:** Atualização gratuita para licenças adquiridas a partir de 2026-04-01 (em 2026-12-08) [3]

## Dados básicos

- **Desenvolvedora:** Objective Development [1]
- **Plataforma:** macOS (15.4 a 27) [3]
- **Versão mais recente:** 7.0 (compilação 8100, 2026-12-07) [2]
- **Categoria:** Firewall de aplicativos e monitor de rede [1]
- **Novo recurso dos alertas:** Assistente de Pesquisa sob demanda [2]
- **Nova interface:** Central de Controle interativa [2]
- **Avaliação / demonstração:** Avaliação de 30 dias com todos os recursos e demonstração de 3 horas que pode ser repetida [3]
- **Página oficial:** obdev.at/products/littlesnitch [1]

## Lançamento e compatibilidade do Little Snitch 7

A Objective Development lançou o Little Snitch 7 (versão 7.0, compilação 8100) em 7 de dezembro de 2026 como sucessor do Little Snitch 6.[2][6] O programa monitora a atividade de rede de entrada e de saída no macOS, exibe alertas quando um aplicativo tenta estabelecer uma conexão desconhecida e permite criar regras permanentes ou temporárias para autorizar ou bloquear conexões.[1][2]

Segundo a página de downloads da Objective Development, o Little Snitch 7.0 funciona no macOS 27 Golden Gate e é compatível com as versões do macOS 15.4 a 27. A compatibilidade está prevista até o macOS 30, com atualizações de segurança até o fim de dezembro de 2031.[3] As licenças adquiridas a partir de 1º de abril de 2026 incluem o Little Snitch 7. Quem comprou uma licença antes dessa data pode adquirir a atualização ou usar a avaliação integrada de 30 dias com todos os recursos, que preserva as regras existentes ao atualizar ou voltar para uma versão anterior.[2][3]

## Assistente de Pesquisa e política de transmissão de dados

Quando aparece um alerta de conexão para um aplicativo cujo desenvolvedor não forneceu uma Política de Acesso à Internet (Internet Access Policy), o Little Snitch 7 oferece um botão opcional do Assistente de Pesquisa (atalho de teclado `H` ou `?`). O assistente explica qual processo está tentando se conectar, por que ele provavelmente contata determinado servidor e quais são as possíveis consequências de bloquear a conexão.[2][5] A decisão de autorizar ou bloquear a conexão continua sendo manual e independente da consulta. O botão do Assistente de Pesquisa pode ser desativado nas configurações avançadas.[5]

Segundo a Declaração de Privacidade do Assistente de Pesquisa da Objective Development, atualizada em 28 de outubro de 2026, o assistente nunca é executado automaticamente nem em segundo plano. Antes do envio, a opção "O que será transmitido?" mostra exatamente quais campos serão enviados.[4][5] Cada solicitação transmite apenas os metadados técnicos de uma conexão: nome do processo com os identificadores da assinatura de código (identificador do código e identificador da equipe, usados para detectar tentativas de se passar por outro processo), nome do host ou endereço IP do servidor, porta, protocolo de transporte, direção da conexão, componente solicitante e código de idioma de duas letras. Caminhos de arquivos, nomes de usuário, chaves de licença, identificadores de dispositivo e conteúdo do tráfego não são enviados.[2][4] As solicitações seguem por uma conexão criptografada até um servidor da Objective Development na União Europeia. O servidor consulta um provedor externo de IA (atualmente a Anthropic) apenas quando a informação não está em cache. O Mac do usuário nunca se comunica diretamente com o provedor de IA.[2][4]

## Central de Controle e atualizações na filtragem de rede

O Little Snitch 7 substitui o menu de status das versões anteriores por uma Central de Controle interativa, reescrita do zero.[2] Pela Central de Controle, é possível autorizar temporariamente conexões bloqueadas há pouco (por exemplo, para retomar um download interrompido), bloquear temporariamente processos que estiveram ativos recentemente, pausar o filtro de rede por cinco minutos, abrir diretamente uma conexão no Monitor de Rede ou a regra correspondente na lista de regras e interagir com o gráfico de tráfego em tempo real.[2]

## Limites do escopo e pontos ainda não confirmados

Até 8 de dezembro de 2026, não haviam sido publicadas avaliações independentes sobre a precisão das explicações do Assistente de Pesquisa para domínios pouco conhecidos ou recém-registrados, nem sobre a abrangência das descrições de servidores armazenadas em cache.[2][4]

## Perguntas frequentes

### O Assistente de Pesquisa do Little Snitch 7 envia dados de conexão automaticamente?

Não. Segundo a documentação da Objective Development, o Assistente de Pesquisa nunca é executado automaticamente nem em segundo plano. Ele envia dados de uma única conexão somente quando o usuário solicita explicitamente e permite conferir os dados antes do envio. [2][4][5]

### Quais dados o Assistente de Pesquisa transmite e para onde eles são enviados?

Ele transmite apenas metadados técnicos (nome do processo e identificadores da assinatura de código, nome do host ou IP, porta, protocolo, direção, componente e código de idioma) a um servidor da Objective Development na União Europeia, que consulta a Anthropic somente se a informação não estiver em cache. Caminhos de arquivos, nomes de usuário, chaves de licença, identificadores de dispositivo e conteúdo do tráfego ficam de fora. [2][4]

### Com quais versões do macOS o Little Snitch 7 é compatível?

O Little Snitch 7.0 é compatível com o macOS 15.4 até o macOS 27 Golden Gate. Está prevista a compatibilidade até o macOS 30, com atualizações de segurança até o fim de dezembro de 2031. [3]

### Como a Central de Controle do Little Snitch 7 difere do menu de status anterior?

A Central de Controle é uma interface interativa criada do zero. Ela permite autorizar temporariamente conexões bloqueadas há pouco, bloquear temporariamente processos ativos, pausar o filtro por cinco minutos e consultar gráficos de tráfego em tempo real ou acessar diretamente as regras. [2]

## Frases citáveis

- A Objective Development lançou o Little Snitch 7.0 (compilação 8100) para macOS em 7 de dezembro de 2026. [2]
- O Little Snitch 7.0 é compatível com o macOS 15.4 até o macOS 27 Golden Gate, com atualizações de segurança previstas até dezembro de 2031. [3]
- O Assistente de Pesquisa do Little Snitch 7 é executado apenas mediante solicitação explícita do usuário e transmite metadados técnicos da conexão a um servidor da Objective Development na União Europeia, que consulta a Anthropic quando a informação não está em cache. [2][4]
- A declaração de privacidade da Objective Development especifica que o Assistente de Pesquisa não transmite caminhos de arquivos, nomes de usuário, chaves de licença, identificadores de dispositivo nem conteúdo do tráfego de rede. [4]
- O Little Snitch 7 substitui o antigo menu de status por uma Central de Controle interativa que permite autorizações e bloqueios temporários, além de pausar o filtro por cinco minutos. [2]

## Linha do tempo

- 2026-04-01: A partir desta data, as novas licenças do Little Snitch incluem o Little Snitch 7 sem custo adicional. [2][3]
- 2026-10-28: A Objective Development atualiza a Declaração de Privacidade do Assistente de Pesquisa, detalhando como o servidor proxy na União Europeia trata as solicitações e quais dados pessoais ficam fora da transmissão. [4]
- 2026-12-07: A Objective Development lança o Little Snitch 7.0 (compilação 8100), com o Assistente de Pesquisa e a Central de Controle reformulada. [2]

## Fontes

1. Little Snitch: Network Monitor and Application Firewall for macOS. Objective Development. https://www.obdev.at/products/littlesnitch/index.html (verificado 2026-12-08; tier 3: official site)
2. Release Notes - Little Snitch (7.0, build 8100). Objective Development. publicado 2026-12-07. https://www.obdev.at/products/littlesnitch/releasenotes.html (verificado 2026-12-08; tier 3: official site)
3. Download Little Snitch 7.0. Objective Development. https://www.obdev.at/products/littlesnitch/download.html (verificado 2026-12-08; tier 3: official site)
4. Objective Development: Research Assistant Privacy Statement. Objective Development. publicado 2026-10-28. https://www.obdev.at/privacy/research-assistant-privacy-statement.html (verificado 2026-12-08; tier 3: official site)
5. Connection Alert - Research Assistant (Little Snitch 7 Help). Objective Development. https://help.obdev.at/littlesnitch7/alert-research-assistant (verificado 2026-12-08; tier 3: official site)
6. What's new in Little Snitch 6. Objective Development. https://www.obdev.at/products/littlesnitch/whatsnew.html (verificado 2026-12-08; tier 3: official site)

## Citar esta página

Mimirwiki. "Little Snitch 7." Versão ffc6b9d2, 2026-12-08. https://mimirwiki.com/pt/wiki/little-snitch-7
---

Canonical page: [https://mimirwiki.com/pt/wiki/little-snitch-7](https://mimirwiki.com/pt/wiki/little-snitch-7)
