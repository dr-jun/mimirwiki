---
title: "Crush (Charm)"
subtitle: "Agente de programação com IA multiplataforma em terminal da Charmbracelet com suporte a múltiplos LLMs, LSPs e MCP"
canonical_url: https://mimirwiki.com/pt/wiki/charm-crush
language: pt
page_class: entity
revision_sha256: a730071b11be95077ed6135d4a238659712f9c77b3931bd54b02f6fb3243983c
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/charm-crush.md
  txt: https://mimirwiki.com/pt/wiki/charm-crush.txt
  json: https://mimirwiki.com/pt/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/pt/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/pt/wiki/charm-crush](https://mimirwiki.com/pt/wiki/charm-crush)

# Crush (Charm)

> Distribuído como um binário vinculado estaticamente para sistemas macOS, Linux, Windows, Android e BSD, o Crush é executado por padrão em uma interface de usuário em terminal (TUI) e oferece suporte a automação headless, troca de modelo no meio da sessão e sessões por projeto. Lançado na versão v1.0.0 em 10 de dezembro de 2026 (UTC), o Crush adicionou um painel de terminal interativo com transferência de controle do teclado para o usuário (ctrl+t), compactação de contexto com preservação da cauda da conversa e um site de documentação dedicado sob a licença FSL-1.1-MIT.

Crush é um agente de programação com IA baseado em terminal desenvolvido pela Charmbracelet, Inc. que conecta os grandes modelos de linguagem (LLMs), protocolos de servidor de linguagem (LSPs) e ferramentas do protocolo de contexto de modelo (MCP) escolhidos pelo desenvolvedor diretamente a bases de código locais e fluxos de trabalho no shell.

**Também conhecido como:** Crush, Charm Crush, charmbracelet/crush

## Fatos principais

- **Desenvolvedor:** Charmbracelet, Inc. [6]
- **Lançamento v1.0.0:** 10 de dezembro de 2026 (15:43 UTC) [1]
- **Licença:** FSL-1.1-MIT (MIT após 2 anos) [6]
- **Extensões:** LSP, MCP (http/stdio/sse), Channels [2]
- **Plataformas:** macOS, Linux, Windows, BSD, Android [2]

## Dados básicos

- **Desenvolvedor:** Charmbracelet, Inc. [6]
- **Categoria:** Agente de programação com IA em terminal (TUI / CLI) [1]
- **Versão 1.0.0:** 10 de dezembro de 2026 UTC [1]
- **Licença:** FSL-1.1-MIT [6]
- **Suporte a modelos:** Multimodelo; APIs OpenAI/Anthropic [2]
- **Documentação:** crush.charm.land [1]

## Arquitetura principal e ecossistema

Construído sobre o ecossistema de terminal Charm, o Crush é um agente de programação vinculado estaticamente que opera por padrão em uma interface de usuário de terminal completa (TUI) e também pode ser executado em modo headless.[1][2] Em vez de prender desenvolvedores a um único fornecedor de modelos, o Crush oferece suporte a múltiplos provedores de LLM e APIs personalizadas compatíveis com OpenAI ou Anthropic, permitindo alternar de modelo no meio da sessão preservando o contexto da conversa e manter várias sessões por projeto.[2][3]

O Crush integra protocolos de servidor de linguagem (LSPs) para inteligência de código, expande recursos por meio de servidores do protocolo de contexto de modelo (MCP) via `http`, `stdio` e `sse` e permite o envio de eventos em tempo real para as sessões por meio do Claude Channels.[2] O suporte nativo abrange macOS, Linux, Windows (PowerShell e WSL), Android, FreeBSD, OpenBSD e NetBSD, com pacotes disponíveis via Homebrew, npm, Winget, Arch AUR, FreeBSD pkg e `go install`.[2][7]

## Versão 1.0.0: terminais interativos e compactação

Lançado em 10 de dezembro de 2026 (15:43 UTC), o Crush v1.0.0 apresentou um site de documentação dedicado (`crush.charm.land`) e um terminal interativo acoplado acima do editor.[1][3] Diferentemente da execução anterior de comandos não interativos que podia travar diante de solicitações de entrada, o terminal interativo permite que o agente opere programas como `git commit`, um REPL Python, `gh auth login` ou TUIs em tela cheia enquanto o usuário acompanha, ou transfira o controle do teclado ao usuário via `ctrl+t` para tarefas como digitar senhas, códigos 2FA ou mensagens de commit antes de devolver o controle ao agente.[1]

A versão 1.0.0 também reformulou a compactação de contexto para sessões longas: o Crush preserva literalmente a parte mais recente da conversa (configurável via `compaction tail-tokens`, com padrão de 15% da janela de contexto), resume apenas as mensagens anteriores, reduz saídas antigas de ferramentas, exibe um cartão de resumo enquanto salva a transcrição completa em um arquivo local e oferece memória opcional entre compactações (`observe-memory`).[1][4]

## Permissões de ferramentas e licenciamento

Por padrão, o Crush solicita a aprovação do usuário antes de executar ferramentas, com o comportamento de permissões ajustável por opções de configuração para que equipes e usuários individuais possam equilibrar automação e segurança.[4][5]

O Crush v1.0.0 é distribuído sob a Functional Source License, versão 1.1, MIT Future License (`FSL-1.1-MIT`), com direitos autorais 2025-2026 da Charmbracelet, Inc.[6] Sob a FSL-1.1-MIT, cada versão lançada passa a ser adicionalmente licenciada sob a Licença MIT dois anos após sua data de publicação.[6]

## Fatores de desempenho não confirmados

As notas de lançamento e a documentação oficiais descrevem a arquitetura, as opções de configuração e os métodos de instalação multiplataforma do Crush.[1][2][4][7] Até 13 de dezembro de 2026, benchmarks independentes de conclusão de tarefas entre sistemas operacionais e provedores de LLM conectados, bem como o impacto quantitativo da compactação com preservação de cauda em grandes bases de código com múltiplos arquivos, permanecem não confirmados.[1][4]

## Perguntas frequentes

### O que é o Crush da Charm?

Crush é um agente de programação com IA baseado em terminal desenvolvido pela Charmbracelet que conecta LLMs, LSPs e servidores MCP selecionados pelo desenvolvedor a bases de código locais no macOS, Linux, Windows, Android e BSD. [1][2]

### Como funciona o terminal interativo no Crush v1.0.0?

O Crush v1.0.0 adiciona um terminal interativo real acoplado acima do editor onde o agente pode operar programas interativos (como git commit ou gh auth login) e os usuários podem pressionar ctrl+t a qualquer momento para assumir ou devolver o controle do teclado. [1]

### Como o Crush lida com sessões de programação longas?

Sua compactação na v1.0.0 mantém literalmente a parte mais recente da conversa (por padrão 15% da janela de contexto), resume turnos anteriores, reduz saídas antigas de ferramentas e salva a transcrição completa em um arquivo. [1][4]

### Qual licença o Crush v1.0.0 utiliza?

O Crush v1.0.0 utiliza a Functional Source License 1.1 com MIT Future License (FSL-1.1-MIT), sob a qual cada versão lançada passa a permitir adicionalmente os termos da licença MIT dois anos após o lançamento. [6]

## Frases citáveis

- A Charmbracelet lançou o Crush v1.0.0 em 10 de dezembro de 2026 (15:43 UTC) como um agente de programação com IA multiplataforma em terminal vinculado estaticamente. [1][2]
- O Crush v1.0.0 introduziu um terminal interativo acoplado acima do editor com transferência de teclado via ctrl+t entre o agente de programação e o usuário. [1]
- O Crush oferece suporte a troca de modelo no meio da sessão entre vários provedores, contexto LSP, servidores MCP (http, stdio, sse) e compactação de sessão com preservação da cauda. [1][2][4]
- O Crush v1.0.0 é licenciado sob a FSL-1.1-MIT, que concede os termos da licença MIT a uma versão dois anos após sua publicação. [6]

## Linha do tempo

- 2026-12-10: A Charmbracelet lança o Crush v1.0.0 no GitHub (15:43 UTC), introduzindo terminais interativos, compactação com preservação de cauda e o site de documentação crush.charm.land. [1][3]

## Fontes

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). publicado 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (verificado 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). publicado 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (verificado 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (verificado 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (verificado 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (verificado 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). publicado 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (verificado 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (verificado 2026-12-13; tier 3: official site)

## Citar esta página

Mimirwiki. "Crush (Charm)." Versão a730071b, 2026-12-13. https://mimirwiki.com/pt/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/pt/wiki/charm-crush](https://mimirwiki.com/pt/wiki/charm-crush)
