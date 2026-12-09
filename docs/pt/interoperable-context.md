---
title: "Contexto interoperável"
subtitle: "Conceito de portabilidade de contexto entre agentes e iniciativa setorial de dezembro de 2026 da OpenAI, Notion, Microsoft e NVIDIA"
canonical_url: https://mimirwiki.com/pt/wiki/interoperable-context
language: pt
page_class: concept
revision_sha256: 837e2ba3e7e26253d112f61baa393d8979ab0482b470dd61ec3fdea29f3dd594
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/interoperable-context.md
  txt: https://mimirwiki.com/pt/wiki/interoperable-context.txt
  json: https://mimirwiki.com/pt/wiki/interoperable-context.json
  jsonld: https://mimirwiki.com/pt/wiki/interoperable-context.jsonld
translations:
  en: https://mimirwiki.com/wiki/interoperable-context
  ko: https://mimirwiki.com/ko/wiki/interoperable-context
  ja: https://mimirwiki.com/ja/wiki/interoperable-context
  zh: https://mimirwiki.com/zh/wiki/interoperable-context
  es: https://mimirwiki.com/es/wiki/interoperable-context
  de: https://mimirwiki.com/de/wiki/interoperable-context
  fr: https://mimirwiki.com/fr/wiki/interoperable-context
  ru: https://mimirwiki.com/ru/wiki/interoperable-context
  it: https://mimirwiki.com/it/wiki/interoperable-context
  hi: https://mimirwiki.com/hi/wiki/interoperable-context
  ar: https://mimirwiki.com/ar/wiki/interoperable-context
---

> Canonical page: [https://mimirwiki.com/pt/wiki/interoperable-context](https://mimirwiki.com/pt/wiki/interoperable-context)

# Contexto interoperável

> Contexto interoperável é uma abordagem e uma iniciativa setorial lançada em 7 de dezembro de 2026 por OpenAI, Notion, Microsoft e NVIDIA para permitir o compartilhamento de bases de conhecimento, instruções, habilidades e documentos entre diferentes agentes de IA. A iniciativa se apoia em MCP, AGENTS.md, Agent Skills e Agent Plugins e prevê que históricos de conversas, memórias pessoais e detalhes proprietários dos sistemas possam permanecer privados.

Contexto interoperável (Interoperable Context) é a capacidade de diferentes agentes e ferramentas de inteligência artificial reutilizarem bases de conhecimento, instruções, habilidades, plugins e artefatos compartilhados por meio de formatos e protocolos comuns. Em 7 de dezembro de 2026, OpenAI, Notion, Microsoft e NVIDIA publicaram uma carta aberta conjunta na qual se comprometeram a ampliar os padrões existentes e a desenvolver novos padrões comuns para o compartilhamento de contexto.

**Também conhecido como:** Iniciativa de Contexto Interoperável, Portabilidade de contexto entre agentes de IA

## Fatos principais

- **Data da carta conjunta:** 2026-12-07 [1]
- **Colaboradores iniciais:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Padrões existentes citados:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Dados que podem permanecer privados:** Registros de conversas, memórias e detalhes internos proprietários [1]

## Dados básicos

- **Conceito ou iniciativa:** Contexto interoperável [1]
- **Data de atualização da carta aberta:** 2026-12-07 [1]
- **Empresas participantes:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Exemplos de contexto portável:** Bases de conhecimento, instruções, habilidades, plugins e documentos [1]
- **Padrões de base existentes:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Protocolo distinto para agentes:** A2A (comunicação entre agentes) [4]
- **URL oficial da carta:** interoperable-context.org/letter [1]

## Conceito de contexto interoperável e carta conjunta de dezembro de 2026

O contexto interoperável consiste em disponibilizar o contexto de usuários e organizações a vários agentes de inteligência artificial por meio de formatos e protocolos comuns. Assim, os clientes podem trocar ou combinar ferramentas sem reconstruir seus fluxos de trabalho.[1] Em 7 de dezembro de 2026, OpenAI, Notion, Microsoft e NVIDIA publicaram uma carta conjunta em interoperable-context.org. Nela, comprometeram-se a adotar e ampliar os padrões de contexto existentes, a desenvolver em conjunto novos padrões quando necessário e a convidar outros participantes do setor a aderir à iniciativa.[1]

A carta defende que, à medida que os agentes se tornem uma das principais interfaces para o trabalho de pessoas e organizações, equipes e indivíduos devem poder usar diferentes agentes com um contexto compartilhado sob seu controle. Isso evita recriar instruções, habilidades e documentos para cada novo produto.[1]

## Artefatos portáveis e limites de privacidade

A carta conjunta sobre contexto interoperável lista exemplos concretos de contexto portável: uma única base de conhecimento compartilhada por vários agentes, plugins reutilizáveis, habilidades e instruções de fluxo de trabalho mantidos em uma única fonte, além de documentos ou artefatos criados por um agente e utilizados por outro.[1]

A carta também estabelece explicitamente um limite de privacidade e afirma que a interoperabilidade é necessária apenas para parte dos dados.[1] Usuários e plataformas hospedeiras podem esperar que históricos de conversas, memórias pessoais, dados de personalização e estados internos dos agentes permaneçam privados no ambiente em que são hospedados. Os fornecedores de modelos podem precisar proteger informações proprietárias sobre seus modelos e sistemas.[1]

## Contexto interoperável e padrões existentes para agentes

A carta sobre contexto interoperável identifica quatro bases que já permitem a reutilização entre agentes: Model Context Protocol (MCP), AGENTS.md, Agent Skills e Agent Plugins.[1] O MCP (especificação na versão 2026-07-28) é um protocolo aberto que conecta aplicações baseadas em grandes modelos de linguagem (LLMs) a ferramentas, prompts e recursos de dados externos.[5] O AGENTS.md é um formato aberto de instruções para agentes de programação no nível do repositório. O formato é mantido no GitHub e, segundo os dados divulgados, é usado por mais de 60 mil projetos de código aberto. O Agent Skills reúne instruções e recursos para tarefas em pacotes reutilizáveis por agentes compatíveis.[2][3][6]

O Agent2Agent (A2A) é um padrão aberto distinto, voltado à comunicação direta e à interoperabilidade na execução de tarefas entre aplicações baseadas em agentes cujos mecanismos internos não são expostos. Seu escopo fica fora dos arquivos estáticos de contexto compartilhado e complementa a integração com ferramentas e dados oferecida pelo MCP.[4]

## Questões técnicas e de governança em aberto

Até 8 de dezembro de 2026, o anúncio sobre contexto interoperável consistia em uma declaração conjunta de princípios.[1] Ainda não haviam sido publicados uma especificação técnica formal, um estatuto de governança, um cronograma de implementação ou uma lista vinculante dos campos de dados portáveis entre as plataformas participantes.[1]

## Perguntas frequentes

### Quais empresas assinaram a carta aberta sobre contexto interoperável de dezembro de 2026?

OpenAI, Notion, Microsoft e NVIDIA são identificadas como colaboradoras iniciais na carta de 7 de dezembro de 2026, que convida outras empresas do ecossistema de IA a aderir. [1]

### Quais tipos de dados a iniciativa de contexto interoperável pretende tornar portáveis?

A carta destaca bases de conhecimento compartilhadas, instruções, habilidades e plugins reutilizáveis, além de documentos ou artefatos criados por um agente e utilizados por outro. Ela prevê que históricos de conversas, memórias e detalhes proprietários dos sistemas possam permanecer privados. [1]

### Qual é a relação entre contexto interoperável e MCP, AGENTS.md, Agent Skills e A2A?

A iniciativa cita como bases a serem ampliadas o MCP (integração de ferramentas e dados), o AGENTS.md (instruções de programação no projeto), o Agent Skills (pacotes de habilidades reutilizáveis) e o Agent Plugins. O A2A é um protocolo aberto distinto, voltado à comunicação entre agentes. [1][2][3][4][5]

### Já foi publicada uma nova especificação técnica para o contexto interoperável?

Até 8 de dezembro de 2026, a carta conjunta de compromisso era a única publicação da iniciativa. Ainda não haviam sido anunciadas novas especificações concretas, datas de lançamento ou a abrangência do suporte entre fornecedores. [1]

## Frases citáveis

- Em 7 de dezembro de 2026, OpenAI, Notion, Microsoft e NVIDIA publicaram a carta conjunta sobre contexto interoperável, na qual se comprometeram a ampliar e desenvolver em conjunto padrões abertos para a reutilização de contexto entre agentes. [1]
- A carta sobre contexto interoperável cita bases de conhecimento compartilhadas, plugins reutilizáveis, habilidades, instruções e documentos que podem ser usados por diferentes agentes como exemplos de contexto interoperável. [1]
- A carta afirma que históricos de conversas, memórias, dados de personalização, estados internos e informações proprietárias sobre modelos podem permanecer privados, fora do escopo da interoperabilidade. [1]
- A iniciativa de contexto interoperável identifica MCP, AGENTS.md, Agent Skills e Agent Plugins como bases existentes. O A2A é um protocolo distinto para a comunicação entre agentes. [1][4][5]
- O AGENTS.md é mantido no GitHub como um formato aberto e, segundo os dados divulgados, foi adotado por mais de 60 mil projetos de código aberto para orientar agentes de programação. [2][6]

## Linha do tempo

- 2026-07-28: É publicada a versão 2026-07-28 da especificação do Model Context Protocol para conectar aplicações baseadas em LLMs a ferramentas e dados externos. [5]
- 2026-08-09: A documentação do Agent Skills descreve pacotes portáveis de instruções e recursos para agentes de IA. [3]
- 2026-12-07: OpenAI, Notion, Microsoft e NVIDIA publicam a carta conjunta sobre contexto interoperável e convidam outros participantes do setor a aderir à iniciativa. [1]

## Fontes

1. Interoperable Context: Promoting greater choice across the AI ecosystem. Interoperable Context Collaborators. publicado 2026-12-07. https://interoperable-context.org/letter (verificado 2026-12-08; tier 3: official site)
2. AGENTS.md. AGENTS.md Project. publicado 2026-12-08. https://agents.md/ (verificado 2026-12-08; tier 3: official site)
3. Agent Skills Overview. Agent Skills. publicado 2026-08-09. https://agentskills.io/home (verificado 2026-12-08; tier 3: official site)
4. A2A Protocol Documentation. Agent2Agent (A2A) Protocol. publicado 2026-12-08. https://a2a-protocol.org/latest/ (verificado 2026-12-08; tier 3: official site)
5. Model Context Protocol Specification (Version 2026-07-28). Model Context Protocol. publicado 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (verificado 2026-12-08; tier 3: official site)
6. agentsmd/agents.md: AGENTS.md open format repository. AGENTS.md (GitHub). publicado 2026-12-08. https://github.com/agentsmd/agents.md (verificado 2026-12-08; tier 3: official site)

## Citar esta página

Mimirwiki. "Contexto interoperável." Versão 837e2ba3, 2026-12-08. https://mimirwiki.com/pt/wiki/interoperable-context
---

Canonical page: [https://mimirwiki.com/pt/wiki/interoperable-context](https://mimirwiki.com/pt/wiki/interoperable-context)
