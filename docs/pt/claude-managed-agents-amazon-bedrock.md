---
title: "Claude Managed Agents para o Amazon Bedrock"
subtitle: "Serviço de visualização prévia do Amazon Bedrock que gerencia loops de agentes Claude, sessões e execução de ferramentas na conta do cliente"
canonical_url: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
language: pt
page_class: entity
revision_sha256: bc5fde88a0428fcad693ddc7150f28845280b5ce9729c323b2bb0e71ae83700c
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock)

# Claude Managed Agents para o Amazon Bedrock

> Anunciado em visualização prévia em 1 de dezembro de 2026 e detalhado pela AWS em 11 de dezembro, o Claude Managed Agents para o Amazon Bedrock executa um ambiente de agente ajustado para o Claude e o ciclo de vida de sessões em 14 Regiões da AWS na América do Norte, América do Sul, Europa e Ásia-Pacífico. Enquanto o Amazon Bedrock orquestra turnos, novas tentativas, armazenamentos de memória e fluxos de eventos, ferramentas integradas como bash e arquivos são executadas dentro de um executor de ferramentas na conta AWS do cliente (via AgentCore Runtime ou auto-hospedado) usando funções do IAM, Amazon S3 e Gateways do AgentCore.

O Claude Managed Agents para o Amazon Bedrock (Claude Managed Agents for Amazon Bedrock) é um serviço em visualização prévia pública da Amazon Web Services (AWS) e da Anthropic que gerencia o loop de agentes, sessões, eventos e chamadas de modelos para agentes autônomos baseados em Claude dentro do Amazon Bedrock, executando ferramentas integradas em um executor de ferramentas controlado pelo cliente.

**Também conhecido como:** Claude Managed Agents no Bedrock, Bedrock Claude Managed Agents

## Fatos principais

- **Provedores:** Amazon Web Services (AWS) e Anthropic [1]
- **Lançamento da Prévia:** 1 de dezembro de 2026 (visualização prévia pública) [1]
- **Regiões Suportadas:** 14 Regiões da AWS em 4 continentes (em 2026-12-12) [5]
- **Execução de Ferramentas:** AgentCore Runtime ou executor auto-hospedado [7]
- **Estágio de Lançamento:** Visualização prévia pública (data de disponibilidade geral não anunciada) (em 2026-12-12) [5]

## Dados básicos

- **Nome do Serviço:** Claude Managed Agents para o Amazon Bedrock [1]
- **Plataforma:** Amazon Bedrock (AWS) [1]
- **Parceiro de Modelo:** Anthropic (Claude) [3]
- **Prévia Anunciada:** 1 de dezembro de 2026 [1]
- **Cobertura Regional:** 14 Regiões da AWS (prévia) [5]
- **Estados de Sessão:** ocioso (idle), em execução (running), encerrado (terminated) [6]

## Arquitetura e Modelo de Execução

A AWS anunciou o Claude Managed Agents para o Amazon Bedrock em visualização prévia pública em 1 de dezembro de 2026, seguido por uma visão geral do produto pela Anthropic em 2 de dezembro e por uma postagem no blog de arquitetura técnica da AWS em 11 de dezembro.[1][2][3] O serviço fornece APIs componíveis e um ambiente de agente ajustado especificamente para modelos Claude, gerenciando chamadas de ferramentas, tratamento de contexto, novas tentativas, chamadas de coordenador e subagentes, e armazenamentos de memória persistente dentro da infraestrutura da AWS.[3][4][5]

No modelo de implantação do Bedrock, o Amazon Bedrock executa o loop do agente e as invocações de modelo, enquanto ferramentas integradas como bash e arquivos são executadas dentro de um executor de ferramentas na conta AWS do próprio cliente.[7] Os clientes podem implantar o executor de ferramentas como um contêiner por sessão no Amazon Bedrock AgentCore Runtime (sustentado por um repositório do Amazon ECR chamado cma-tool-runner) ou conectar um executor de ferramentas auto-hospedado em suas próprias máquinas.[5][7] Os recursos do IAM necessários incluem ClaudeManagedAgentsSessionRole, CmaToolRunnerRuntimeRole (ou CmaSelfHostedToolRunnerRole) e uma política ClaudeManagedAgentsCaller.[7]

## Sessões, Eventos e Disponibilidade Regional

Cada sessão representa uma conversa com um agente que persiste o estado entre os turnos até ser arquivada ou excluída.[6] Uma sessão transita entre três estados: ocioso (idle, aguardando entrada do usuário, aprovação de chamada de ferramenta ou resultados de ferramentas personalizadas), em execução (running, executando ativamente um turno ou ferramenta integrada) e encerrado (terminated, finalizado por arquivo ou falha, não aceitando mais eventos).[6] Quando um turno é concluído, um evento session.status_idle relata stop_reason.type como end_turn, requires_action ou retries_exhausted, com recusas de modelo exibidas em stop_details.[6]

Durante a visualização prévia, o Claude Managed Agents para o Amazon Bedrock está disponível em 14 Regiões da AWS: Leste dos EUA (N. Virgínia), Leste dos EUA (Ohio), Oeste dos EUA (Oregon), Canadá (Central), América do Sul (São Paulo), Europa (Frankfurt), Europa (Irlanda), Europa (Londres), Europa (Estocolmo), Ásia-Pacífico (Mumbai), Ásia-Pacífico (Seul), Ásia-Pacífico (Singapura), Ásia-Pacífico (Sydney) e Ásia-Pacífico (Tóquio).[5]

## Limites da Prévia e Itens Não Confirmados

A documentação da AWS define vários limites da prévia em comparação com a API independente da Anthropic.[5] Os modelos devem ser especificados pelo ID do perfil de inferência do Amazon Bedrock (por exemplo, us.anthropic.claude-sonnet-5-5), nomes simples de modelos Claude são recusados e inference_geo não pode ser definido diretamente.[5] As ferramentas integradas web_fetch e web_search não estão disponíveis (a pesquisa na web é roteada por meio de um Gateway do AgentCore), os servidores MCP devem ser conectados por meio de Gateways do AgentCore, e não há API de ambientes, API de habilidades da Anthropic, API de arquivos ou API de cofres; os clientes montam pastas/arquivos do Amazon S3 no tempo de execução e buscam credenciais de curta duração no AWS Secrets Manager.[5]

Dentro de um projeto, não há isolamento integrado por usuário além das permissões do IAM no projeto, e a identidade do usuário final JWT/on-behalf-of é restrita à visualização prévia privada.[5] Em 12 de dezembro de 2026, uma data de disponibilidade geral (GA), alterações de preços ou SLA pós-prévia e benchmarks independentes em escala de produção permanecem não confirmados.[1][5]

## Pré-requisitos da Conta e Funções do IAM

A AWS fornece fluxos de trabalho de console e um modelo do AWS CloudFormation para provisionar o IAM e os pré-requisitos de tempo de execução em uma conta de cliente.[7] A execução gerenciada de ferramentas usa ClaudeManagedAgentsSessionRole (assumido pelo serviço como o execution_identity do agente), CmaToolRunnerRuntimeRole para o contêiner do AgentCore, um repositório do Amazon ECR chamado cma-tool-runner, um AgentCore Runtime chamado cma_tool_runner e a política ClaudeManagedAgentsCaller.[7]

Os clientes que executam ferramentas estritamente em suas próprias máquinas podem omitir o repositório do ECR e o AgentCore Runtime e, em vez disso, provisionar CmaSelfHostedToolRunnerRole juntamente com a função de sessão e a política de chamador, enquanto a política de chamador nega explicitamente bedrock:CreateAnthropicSessionConnection para que os chamadores do aplicativo não possam anexar um executor de ferramentas diretamente.[7]

## Perguntas frequentes

### O que o Claude Managed Agents para o Amazon Bedrock gerencia?

O Amazon Bedrock gerencia o loop de agentes ajustado para o Claude, sessões, eventos, novas tentativas, armazenamentos de memória e chamadas de modelos, enquanto ferramentas integradas como bash e arquivos são executadas em um executor de ferramentas dentro da conta AWS do cliente ou em uma máquina auto-hospedada. [3][4][7]

### Quais Regiões da AWS suportam a visualização prévia?

A visualização prévia está disponível em 14 Regiões da AWS: N. Virgínia, Ohio, Oregon, Canadá (Central), São Paulo, Frankfurt, Irlanda, Londres, Estocolmo, Mumbai, Seul, Singapura, Sydney e Tóquio. [5]

### Quais são as principais limitações da prévia em comparação com as APIs independentes da Anthropic?

Os modelos devem usar IDs de perfil de inferência do Bedrock, as ferramentas integradas web_fetch e web_search não estão disponíveis (use o AgentCore Gateway em vez disso), os servidores MCP exigem Gateways do AgentCore, e arquivos/credenciais usam o Amazon S3 e o AWS Secrets Manager em vez das APIs de arquivos ou cofres da Anthropic. [5]

### Como uma sessão relata seu status de execução?

As sessões transitam pelos estados ocioso (idle), em execução (running) e encerrado (terminated); quando um turno para, o evento session.status_idle relata stop_reason.type como end_turn, requires_action ou retries_exhausted. [6]

## Frases citáveis

- A AWS anunciou o Claude Managed Agents para o Amazon Bedrock em visualização prévia pública em 1 de dezembro de 2026 e publicou seu guia passo a passo de arquitetura técnica em 11 de dezembro de 2026. [1][2][3]
- A visualização prévia está disponível em 14 Regiões da AWS na América do Norte, América do Sul, Europa e Ásia-Pacífico, incluindo Ásia-Pacífico (Seul). [5]
- O Amazon Bedrock executa o loop de agentes e as chamadas de modelos, enquanto ferramentas integradas são executadas em um executor de ferramentas na conta do cliente no AgentCore Runtime ou em máquinas auto-hospedadas sob funções do IAM. [4][5][7]
- Os limites da prévia exigem IDs de perfil de inferência do Bedrock, roteiam MCP e pesquisa na web por meio de Gateways do AgentCore, substituem as APIs de arquivos e cofres da Anthropic pelo Amazon S3 e pelo AWS Secrets Manager, e restringem a identidade JWT à visualização prévia privada. [5]

## Linha do tempo

- 2026-12-01: A AWS anuncia a visualização prévia pública do Claude Managed Agents para o Amazon Bedrock. [1]
- 2026-12-02: A Anthropic publica sua visão geral de produtos do Claude Managed Agents para o Amazon Bedrock juntamente com a Plataforma Claude na AWS. [3]
- 2026-12-11: A AWS publica um artigo aprofundado no Blog de Machine Learning detalhando a arquitetura da prévia, sessões e o executor de ferramentas na conta do cliente. [2]

## Fontes

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (verificado 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). publicado 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (verificado 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). publicado 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (verificado 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (verificado 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (verificado 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (verificado 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (verificado 2026-12-12; tier 3: official site)

## Citar esta página

Mimirwiki. "Claude Managed Agents para o Amazon Bedrock." Versão bc5fde88, 2026-12-12. https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock)
