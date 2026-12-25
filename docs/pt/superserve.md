---
title: "Superserve"
subtitle: "Plataforma de sandbox em microVMs Firecracker com SDKs, CLI e servidor MCP de código aberto (Apache-2.0) para agentes de IA de longa execução"
canonical_url: https://mimirwiki.com/pt/wiki/superserve
language: pt
page_class: entity
revision_sha256: b6e3bfb968e6fb6f3ca3e323f47afe12168b53a2d3d89707fbb836aea3211704
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/superserve.md
  txt: https://mimirwiki.com/pt/wiki/superserve.txt
  json: https://mimirwiki.com/pt/wiki/superserve.json
  jsonld: https://mimirwiki.com/pt/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/pt/wiki/superserve](https://mimirwiki.com/pt/wiki/superserve)

# Superserve

> De acordo com o site e o repositório no GitHub da Superserve, a plataforma é voltada a ambientes de execução de agentes como Claude Code, Codex, Cursor, OpenCode, Hermes e OpenClaw, utilizando máquinas virtuais isoladas faturadas em um serviço gerenciado a partir de US$ 20/mês (além de um período de avaliação gratuita limitado). O repositório sob licença Apache-2.0 abrange os SDKs clientes, a CLI, o servidor MCP e o código do console, mas não o ambiente de execução (runtime) hospedado do servidor Firecracker. As métricas de desempenho e as declarações de conformidade provêm de materiais do próprio projeto e não passaram por auditoria independente nas fontes analisadas.

Superserve é uma plataforma de sandbox na nuvem construída sobre microVMs Firecracker para agentes de inteligência artificial (IA) de longa execução, fornecendo discos persistentes, pausa e retomada com estado da VM preservado, bifurcação de instantâneos, regras de saída e um intermediário de segredos com troca de credenciais. Seu repositório público no GitHub (superserve-ai/superserve) é licenciado sob a Apache-2.0 e distribui os SDKs de TypeScript e Python, a interface de linha de comando (CLI), o servidor do Model Context Protocol (MCP), o console web e a documentação.

**Também conhecido como:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## Fatos principais

- **Escopo de código aberto / Licença:** Apache-2.0 (SDKs, CLI, servidor MCP, console, documentação; não inclui o runtime do servidor) [1]
- **Linguagens de SDK suportadas:** TypeScript (@superserve/sdk 0.15.0) e Python (superserve 0.15.0, Python >=3.9) [2]
- **Pacotes CLI / MCP:** @superserve/cli (2.0.0) e @superserve/mcp (0.8.0) [1]
- **Preços do serviço gerenciado (site):** Avaliação gratuita limitada; planos pagos a partir de US$ 20/mês (US$ 20 de uso incluídos) (em 2026-12-23) [3]
- **Implantação em VPC:** VPC na AWS, GCP ou Azure (integração para parceiros iniciais; sem runtime público auto-hospedado) [3]
- **Repositório no GitHub:** 533 estrelas, 63 forks (criado em 10 de out. de 2025; último envio em 22 de dez. de 2026) (em 2026-12-23) [1]

## Dados básicos

- **Nome do projeto:** Superserve [3]
- **Repositório:** github.com/superserve-ai/superserve [1]
- **Licença do repositório:** Apache License 2.0 [1]
- **Stack do monorepo:** Bun workspaces, Turborepo, uv, console em Next.js 16, documentação em Mintlify [2]
- **SDKs:** TypeScript (@superserve/sdk), Python (superserve) [2]
- **Virtualização (declaração do site):** MicroVMs Firecracker em servidores bare-metal com armazenamento NVMe [3]
- **Integrações de agentes (site):** Claude Code, Codex, Cursor, LangChain, OpenCode, Kilo Code, Hermes, OpenClaw, Agno [3]
- **Status de conformidade (declaração do site):** Declara conformidade com HIPAA; SOC 2 Tipo II em auditoria (em 2026-12-23) [3]
- **Site oficial:** https://www.superserve.ai/ [3]

## Visão geral e escopo de código aberto

**Superserve** é uma plataforma de sandbox na nuvem projetada para agentes de inteligência artificial (IA) de longa execução que necessitam de ambientes persistentes ao longo de múltiplas interações, dias ou semanas.[3] De acordo com o site do projeto e sua listagem em diretórios de produtos, cada sandbox é executado como uma **microVM Firecracker** (uma tecnologia de virtualização leve) em servidores bare-metal com armazenamento NVMe, isolando-o de outros sandboxes e da máquina local do desenvolvedor.[3][7]

A inspeção do repositório público no GitHub (`superserve-ai/superserve`, criado em 10 de outubro de 2025; 533 estrelas e 63 forks em 23 de dezembro de 2026) revela uma distinção importante de escopo:[1][2] - **O que é código aberto (Apache-2.0)**: `packages/` contém `cli` (`@superserve/cli`), `mcp` (`@superserve/mcp`), `python-sdk` (`superserve`, Python >=3.9), `sdk` (`@superserve/sdk`), `ui`, `tailwind-config` e `typescript-config`; `apps/` contém `console` (painel em Next.js 16), `mcp` e `ui-docs`; além de `docs/` (Mintlify) e testes de ponta a ponta (end-to-end), gerenciados com Bun workspaces, Turborepo e uv.[1][2] O site do projeto declara de forma semelhante que os "SDKs em TypeScript e Python, a CLI e o servidor MCP estão no GitHub sob a licença Apache-2.0".[3] - **O que não está no repositório público**: O hipervisor de microVM Firecracker hospedado e o ambiente de execução do servidor de plano de controle (control-plane) não constam no repositório.[1] Para infraestrutura privada, o site descreve a opção **"Implantar em sua própria VPC"** ("Deploy in your own VPC") na AWS, GCP ou Azure para um pequeno grupo de parceiros iniciais, em vez de documentação de auto-hospedagem (self-hosting) em código aberto.[3]

## Recursos, servidor MCP e controles de segurança (declarações do projeto)

De acordo com o site da Superserve, comunicados no blog e resumos em diretórios de terceiros, a plataforma oferece as seguintes capacidades:[3][4][6][7] - **Pausa, retomada e bifurcação de instantâneos (snapshot forking)**: A pausa salva pontos de verificação (checkpoints) da memória, dos processos em execução e do estado do sistema de arquivos em disco, interrompendo a cobrança de computação durante a ociosidade; comandos subsequentes ou chamadas `connect()` retomam o sandbox. Os instantâneos permitem criar bifurcações independentes a partir de um estado preparado compartilhado para execuções ou avaliações em paralelo.[3][7] - **Rede programável**: Suporta listas de permissão e bloqueio de saída (egress) por CIDR e domínio, registro de requisições HTTP/HTTPS de saída (permitidas, bloqueadas ou com falha) e URLs de pré-visualização públicas ou protegidas por token.[3][7] - **Intermediário de segredos (secrets broker)**: Descrições no blog do projeto e em marketplaces afirmam que as chaves de API não são inseridas diretamente dentro do sandbox; em vez disso, variáveis de ambiente armazenam tokens de proxy, e as credenciais reais são substituídas na borda da rede (network edge) apenas para hosts de destino aprovados, com auditoria de uso.[4][7] - **Interfaces e integrações**: Suporta TypeScript, Python, API REST, CLI (`superserve mcp serve`) e `@superserve/mcp` (documentado no CorpusIQ para configurações MCP via stdio utilizando `SUPERSERVE_API_KEY` ou autenticação via CLI em `~/.superserve/config.json`).[3][6] Publicações no blog feitas entre maio e novembro de 2026 descrevem integrações com avaliações Harbor/Terminal-Bench, Cursor Cloud Agents, Phaser, Claude Managed Agents, Hermes e OpenClaw.[4] - **Declarações sobre preços e conformidade**: A Superserve informa que os usuários podem começar com uma avaliação gratuita limitada (sem necessidade de cartão), com planos pagos a partir de **US$ 20/mês** incluindo US$ 20 de uso, além das modalidades Pro e Enterprise.[3] Seu site afirma estar em **"conformidade com HIPAA"** ("HIPAA compliant"), ter o **"SOC 2 Tipo II em auditoria"** ("SOC 2 Type II in audit") e disponibiliza um link para uma central de confiança (trust center).[3]

## Versões de pacotes e comparações não verificadas

Em 23 de dezembro de 2026, a branch `main` do repositório no GitHub lista `@superserve/sdk` **0.15.0**, `superserve` para Python **0.15.0**, `@superserve/cli` **2.0.0** e `@superserve/mcp` **0.8.0**.[1] Uma publicação anterior da comunidade no daily.dev (14 de maio de 2026) mencionava uma versão mais antiga do SDK, `0.6.0`.[5]

A página inicial da Superserve exibe um gráfico de latência de inicialização atribuído a **"ComputeSDK, Oct 23, 2026"**, mostrando a mediana de tempo desde `create()` até o primeiro comando em 100 sandboxes simultâneos (`0,41 s` para a Superserve, em comparação com os valores listados para Cloudflare `0,68 s`, Vercel `0,72 s`, Modal `1,07 s`, Daytona `1,09 s`, E2B `1,44 s` e Google Cloud Run `3,12 s`).[3] Como a metodologia de teste subjacente do ComputeSDK, a configuração de hardware e o conjunto de dados brutos não foram abertos nem verificados de forma independente nesta revisão, esses números são registrados unicamente como **declarações exibidas pelo projeto**, e não como uma classificação de desempenho estabelecida de modo independente.[3]

## Limitações e itens não confirmados

Em 23 de dezembro de 2026, os seguintes itens não haviam sido confirmados nas fontes revisadas:[1][3] - Auditorias de segurança independentes de terceiros sobre o isolamento do sandbox, resistência a ataques de canal lateral (side-channel) ou certificação SOC 2 Tipo II concluída (listada pelo site como "em auditoria").[3] - Tabelas completas de preços para as modalidades Pro e Enterprise, limites exatos de crédito da avaliação gratuita e termos de acordo de nível de serviço (SLA).[3] - Reprodução independente ou metodologia bruta por trás do gráfico de latência do ComputeSDK exibido na página inicial da Superserve.[3] - Código público de implantação auto-hospedada ou instruções para executar o backend Firecracker fora do serviço gerenciado da Superserve ou do programa de VPC para parceiros iniciais.[1][3]

## Perguntas frequentes

### Todo o backend da Superserve é de código aberto?

Não. O repositório no GitHub sob licença Apache-2.0 (superserve-ai/superserve) contém os SDKs em TypeScript e Python, a CLI, o servidor MCP, o console em Next.js, os pacotes de interface de usuário, a documentação e os testes. O ambiente de execução hospedado de microVMs Firecracker e o plano de controle não estão incluídos nesse repositório; o uso em nuvem privada é oferecido por meio de integração em VPC para parceiros iniciais. [1][2][3]

### Quais linguagens de SDK e ferramentas a Superserve disponibiliza?

O repositório inclui TypeScript (@superserve/sdk 0.15.0), Python (superserve 0.15.0, exigindo Python 3.9 ou superior), uma CLI (@superserve/cli 2.0.0), um servidor MCP (@superserve/mcp 0.8.0) e uma API REST. [1][2][3]

### Como funciona o intermediário de segredos da Superserve segundo os materiais do projeto?

De acordo com o blog e a listagem em marketplace da Superserve, as chaves de API não são armazenadas diretamente dentro do sandbox. As variáveis de ambiente contêm tokens de proxy, e a plataforma substitui o token pela credencial real na borda da rede apenas para hosts de destino aprovados, registrando o uso. [4][7]

### Foi verificado de forma independente que a Superserve é mais rápida que E2B, Modal ou Daytona?

A página inicial da Superserve cita um gráfico do ComputeSDK datado de 23 de outubro de 2026 que indica uma mediana de tempo de inicialização de 0,41 s para 100 sandboxes simultâneos. Como a metodologia de teste subjacente e os dados brutos não foram verificados de forma independente nas fontes revisadas, não há confirmação independente de que a Superserve seja mais rápida que plataformas concorrentes. [3]

### Quais detalhes de preços e conformidade a Superserve declara?

Seu site informa uma avaliação gratuita limitada sem necessidade de cartão e planos pagos a partir de US$ 20/mês (incluindo US$ 20 de uso), com modalidades Pro e Enterprise para sandboxes maiores. A empresa afirma estar em conformidade com a HIPAA e ter a certificação SOC 2 Tipo II atualmente em auditoria. [3]

## Frases citáveis

- O repositório no GitHub superserve-ai/superserve é licenciado sob a Apache-2.0 e distribui os SDKs em TypeScript (@superserve/sdk 0.15.0) e Python (superserve 0.15.0, >=3.9), @superserve/cli (2.0.0), @superserve/mcp (0.8.0), a interface do console e a documentação, mas não o ambiente de execução hospedado do servidor Firecracker. [1][2]
- A Superserve descreve seus sandboxes como microVMs Firecracker com suporte a pausa/retomada (preservando memória, processos e disco), bifurcação de instantâneos, regras de saída por CIDR/domínio, registro de requisições e substituição de credenciais na borda. [3][4][7]
- O site da Superserve declara que os planos pagos começam em US$ 20/mês (US$ 20 de uso incluídos), que a implantação em nuvem privada ocorre via integração em VPC na AWS/GCP/Azure para parceiros iniciais e afirma conformidade com HIPAA e SOC 2 Tipo II em auditoria. [3]
- A página inicial da Superserve exibe um gráfico de latência de inicialização atribuído ao ComputeSDK (23 de out. de 2026) indicando 0,41 s para a Superserve, mas a metodologia bruta e a verificação independente não foram revisadas. [3]
- O CorpusIQ documenta a configuração de @superserve/mcp via SUPERSERVE_API_KEY ou autenticação pela CLI (~/.superserve/config.json) utilizando transporte stdio. [6]

## Linha do tempo

- 2025-10-10: O repositório público no GitHub superserve-ai/superserve foi criado. [1]
- 2026-05-14: O daily.dev destacou o repositório, mencionando a versão anterior 0.6.0 do SDK. [5]
- 2026-06-19: A Superserve publicou um artigo no blog apresentando a substituição de credenciais na borda do Superserve Secrets (após uma publicação de 12 de junho sobre integração com Claude Managed Agents). [4]
- 2026-10-01: A Superserve publicou um artigo de integração sobre a execução de Cursor Cloud Agents em sandboxes da Superserve. [4]
- 2026-11-04: A Superserve publicou um guia sobre a execução de avaliações Harbor e Terminal-Bench em sandboxes paralelos na nuvem. [4]
- 2026-12-22: Commit mais recente enviado para a branch main de superserve-ai/superserve (observado em 23 de dez. de 2026). [1]

## Fontes

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (verificado 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (verificado 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (verificado 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (verificado 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. publicado 2026-05-14. https://daily.dev/posts/yba8xuinv (verificado 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (verificado 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (verificado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Superserve." Versão b6e3bfb9, 2026-12-23. https://mimirwiki.com/pt/wiki/superserve
---

Canonical page: [https://mimirwiki.com/pt/wiki/superserve](https://mimirwiki.com/pt/wiki/superserve)
