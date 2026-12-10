---
title: "Agente Gemini"
subtitle: "Agente de IA corporativo do Google para trabalho em várias etapas entre aplicativos e agentes colaboradores especializados"
canonical_url: https://mimirwiki.com/pt/wiki/gemini-agent
language: pt
page_class: entity
revision_sha256: 1441ab8392916e9add6de98aa8462813346ab236fb952cb61237f4203d496d13
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gemini-agent.md
  txt: https://mimirwiki.com/pt/wiki/gemini-agent.txt
  json: https://mimirwiki.com/pt/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/pt/wiki/gemini-agent.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-agent
  ko: https://mimirwiki.com/ko/wiki/gemini-agent
  ja: https://mimirwiki.com/ja/wiki/gemini-agent
  zh: https://mimirwiki.com/zh/wiki/gemini-agent
  es: https://mimirwiki.com/es/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  fr: https://mimirwiki.com/fr/wiki/gemini-agent
  ru: https://mimirwiki.com/ru/wiki/gemini-agent
  it: https://mimirwiki.com/it/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gemini-agent](https://mimirwiki.com/pt/wiki/gemini-agent)

# Agente Gemini

> O agente Gemini é o agente de IA corporativo do Google que executa tarefas em várias etapas no Google Workspace e em ferramentas empresariais conectadas usando execução persistente na nuvem e memória compartilhada. Anunciado em outubro de 2026 e expandido globalmente em 9 de dezembro de 2026, é otimizado para Gemini 4 Neon, oferece suporte a minis pessoais e de equipe, e permite aos administradores habilitar modelos Anthropic Claude e modelos OpenAI em prévia.

O agente Gemini é um agente de inteligência artificial corporativo desenvolvido pelo Google que conecta dados e ferramentas empresariais para executar fluxos de trabalho em várias etapas no Google Workspace e em aplicativos de terceiros. Apresentado em 8 de outubro de 2026, iniciou sua expansão global em 9 de dezembro de 2026 com agentes especializados chamados minis e um console de administração unificado.

**Também conhecido como:** Gemini agent for business, Gemini Minis

## Fatos principais

- **Desenvolvedor:** Google (Google Cloud e Workspace) [1]
- **Anúncio inicial:** 2026-10-08 (Gemini at Work) [4]
- **Expansão global:** 2026-12-09 (lançamento gradual) (em 2026-12-09) [1]
- **Modelo principal:** Otimizado para Gemini 4 Neon (em 2026-12-09) [3]
- **Console de administração:** gemini.admin.google.com (em 2026-12-09) [2]

## Dados básicos

- **Desenvolvedor:** Google [1]
- **Anúncio inicial:** 2026-10-08 [4]
- **Início do lançamento global:** 2026-12-09 (em 2026-12-09) [1]
- **Agentes especializados:** Minis pessoais e minis de equipe (prévia) (em 2026-12-09) [2]
- **Modelos suportados:** Família Gemini 4; Claude 5.5 opcional; prévia da OpenAI (em 2026-12-09) [3]
- **Padrão de integração:** Conectores nativos e Model Context Protocol (MCP) [3]
- **Ambiente de execução:** microVMs do Agent Compute Engine (sandboxes isolados) [6]
- **Diretórios de identidade:** Google Cloud Identity, Microsoft Entra ID, Okta (em 2026-12-09) [3]
- **Console de administração:** gemini.admin.google.com (em 2026-12-09) [2]

## Visão geral e histórico de lançamento do agente Gemini

O agente Gemini é um agente de IA para o trabalho apresentado pelo CEO do Google Cloud, Thomas Kurian, no Gemini at Work em 8 de outubro de 2026 para executar trabalho de conhecimento em várias etapas, análise de dados, geração de mídia e programação a partir de objetivos de alto nível.[4] Diferentemente de ferramentas de chat de turno único, o agente Gemini é executado de forma persistente na nuvem na web, em dispositivos móveis (iOS e Android), via CLI e em aplicativos integrados, mantendo memória de sessão, semântica, procedimental e episódica entre dispositivos.[3][4]

Em 9 de dezembro de 2026, o CEO do Google e da Alphabet, Sundar Pichai, junto ao Google Cloud e ao Google Workspace anunciou uma expansão global gradual do agente Gemini acompanhada de agentes especializados chamados minis e de um console de administração unificado.[1][2][3] Uma reportagem independente do The Verge confirmou o lançamento gradual das integrações com o Workspace, das opções multimodelo e dos minis de equipe em prévia.[7] A partir de 9 de dezembro de 2026, o lançamento começou para novos clientes de autoatendimento do Google Workspace Business Standard e Business Plus (tanto dentro dos aplicativos do Workspace quanto na experiência independente na web e em dispositivos móveis) e para clientes Business Starter (apenas na experiência independente web e móvel).[2] Clientes elegíveis existentes dos planos Business e Enterprise serão incluídos nas semanas seguintes, enquanto Enterprise Starter, Google Workspace for Education e contas pessoais do Google One ficam excluídos do lançamento inicial; datas exatas de acesso por organização e a disponibilidade regional final não foram divulgadas.[2]

## Integração no Google Workspace e minis

O agente Gemini opera diretamente dentro de aplicativos do Google Workspace, incluindo Gmail, Google Chat, Docs, Sheets, Slides, Drive e Calendar.[2][3] No AI Inbox do Gmail, os usuários podem delegar tarefas em várias etapas com um clique, como extrair cronogramas do Drive para redigir respostas ou consolidar conversas com fornecedores em planilhas de acompanhamento do Sheets, enquanto etapas de confirmação humana pausam a ação antes do envio de mensagens externas ou convites de calendário.[2]

Para separar o contexto privado do usuário dos fluxos compartilhados da equipe, o Google introduziu um modelo de agente duplo com agentes especializados chamados minis.[2][3] Os minis pessoais atuam como extensões privadas do agente Gemini de um usuário individual sob suas permissões existentes e não podem enviar comunicações externas sem aprovação explícita.[2][3] Os minis de equipe funcionam como agentes colaboradores com conta dedicada do Workspace, endereço de e-mail (`name@agents.yourcompany.com`), armazenamento no Drive, Calendar e computador na nuvem; eles começam sem acesso a dados privados e veem apenas pastas, tópicos ou espaços do Chat compartilhados explicitamente com eles.[2][3] No Google Chat e no Google Docs, colegas podem usar `@mention` em um mini de equipe para triar problemas ou propor edições rastreadas no histórico de versões sob sua própria identidade verificada.[2] O lançamento em prévia começou com os minis de equipe, com os minis pessoais e a colaboração multiusuário para minis de equipe no Chat, Docs e e-mail previstos para ondas seguintes.[2]

## Escolha de modelos e fundamentação em dados corporativos

O agente Gemini é otimizado para o Gemini 4 Neon e faz roteamento dinâmico entre o Gemini 4 Argon e o Gemini 4 Hydrogen conforme a complexidade da tarefa e as necessidades de latência.[3] O Google também oferece suporte a modelos fundacionais de terceiros dentro do mesmo perímetro de segurança por meio de habilitação opcional do administrador: a partir de 9 de dezembro de 2026, administradores podem ativar o [Claude](https://mimirwiki.com/pt/wiki/claude) Opus 5.5 e o Claude Sonnet 5.5 da Anthropic no Google Cloud, com os modelos da OpenAI programados para entrar em prévia na semana seguinte.[1][3][7]

Para acessar dados corporativos sem copiar tabelas, o agente Gemini se conecta ao Agentic Data Cloud do Google, incluindo o Knowledge Catalog (habilitado por padrão em prévia para definições semânticas de negócios e aplicação de acesso) e o Borderless Lakehouse para consultas diretas no BigQuery, bancos de dados operacionais, AWS, Azure, Databricks e Snowflake.[3] O Google informou em seus próprios benchmarks que fundamentar agentes no Knowledge Catalog gerou precisão quase 4 vezes maior, até 33% menos latência e até 75% menos tokens.[1][3] Por meio de conectores nativos e do padrão aberto [Model Context Protocol](https://mimirwiki.com/pt/wiki/model-context-protocol) (MCP), o agente Gemini integra-se a mais de 20 parceiros validados no lançamento, incluindo Salesforce (com Slack e Tableau), Jira, Microsoft 365, ServiceNow, GitHub e Workday.[2][3]

## Infraestrutura de computação e governança corporativa

O agente Gemini executa tarefas dentro de sandboxes microVM efêmeros isolados por hardware e alimentados pelo Agent Compute Engine, revelado pelo Google Cloud em 22 de outubro de 2026.[3][6] Executada com a unidade de processamento de infraestrutura (IPU) de descarga Titanium do Google, cada microVM usa compartilhamento de memória copy-on-write, ponto de verificação e restauração rápidos para pausas ociosas, persistência dedicada em Hyperdisk e Agent Identity baseada em SPIFFE verificada criptograficamente, com credenciais de serviço injetadas fora do sandbox.[6]

Para supervisão em toda a organização, o Google lançou um console de administração unificado (`gemini.admin.google.com`) em 9 de dezembro de 2026, permitindo que equipes de TI e segurança gerenciem agentes, responsáveis humanos designados, conectores, habilidades, disponibilidade de modelos, regras de conformidade e limites de gastos em tempo real.[2][3][5] O tráfego de saída para ferramentas passa pelo Agent Gateway com inspeção do Model Armor contra injeção de prompts e vazamento de dados, enquanto cada chamada de ferramenta é registrada em trilhas de auditoria imutáveis.[3][6] O Google afirma que prompts, dados e contextos do Workspace e de ambientes corporativos não são usados para treinar modelos fundacionais do Gemini sem permissão explícita, e a criação de minis de equipe vem desativada por padrão para organizações empresariais até ser habilitada pelos administradores.[2][3]

## Perguntas frequentes

### O que é o agente Gemini?

O agente Gemini é o agente de IA corporativo do Google que se conecta ao Google Workspace, a bancos de dados empresariais e a ferramentas de terceiros para concluir trabalhos em várias etapas na nuvem. Foi anunciado em 8 de outubro de 2026 e iniciou uma expansão global gradual em 9 de dezembro de 2026. [1][3][4]

### Qual é a diferença entre minis pessoais e minis de equipe?

Minis pessoais funcionam sob a identidade e as permissões do Workspace de um usuário individual para tarefas privadas e exigem aprovação do usuário para comunicações externas. Minis de equipe recebem conta verificada e e-mail próprios do Workspace (`name@agents.yourcompany.com`), começam sem acesso a dados privados e acessam apenas arquivos e espaços compartilhados explicitamente com eles. [2][3]

### O agente Gemini pode usar modelos da Anthropic ou da OpenAI?

Sim. Embora seja otimizado para o Gemini 4 Neon com roteamento dinâmico entre modelos Gemini 4, os administradores podem optar por ativar Anthropic Claude Opus 5.5 e Claude Sonnet 5.5 a partir de 9 de dezembro de 2026, com os modelos da OpenAI entrando em prévia na semana seguinte. [1][3][7]

### Quais planos do Google Workspace recebem o lançamento inicial de dezembro de 2026?

A partir de 9 de dezembro de 2026, o lançamento começou para novos clientes de autoatendimento Business Standard e Business Plus (nos aplicativos e na versão independente) e Business Starter (apenas web e móvel independente). Planos Business e Enterprise elegíveis existentes serão incluídos nas semanas seguintes, enquanto Enterprise Starter, Education e contas pessoais do Google One ficam inicialmente excluídos. [2]

### Como o Google protege e governa o agente Gemini?

As tarefas rodam em microVMs efêmeros isolados por hardware do Agent Compute Engine com Agent Identity criptográfica, inspeção de firewall do Agent Gateway, defesas contra injeção de prompts do Model Armor e controles centralizados em gemini.admin.google.com. O Google afirma que dados corporativos do Workspace não são usados para treinar modelos fundacionais sem permissão. [2][3][6]

## Frases citáveis

- O Google Cloud apresentou pela primeira vez o agente Gemini como um agente de IA universal para o trabalho em 8 de outubro de 2026, no Gemini at Work. [4]
- Em 9 de dezembro de 2026, o Google iniciou uma expansão global gradual do agente Gemini no Google Workspace junto com agentes especializados chamados minis e o console de administração gemini.admin.google.com. [1][2][3]
- Minis de equipe recebem uma conta dedicada do Workspace e endereço de e-mail (`name@agents.yourcompany.com`) sem acesso padrão a dados privados de usuários. [2][3]
- A partir de 9 de dezembro de 2026, administradores do agente Gemini podem habilitar Anthropic Claude Opus 5.5 e Claude Sonnet 5.5 no Google Cloud, com modelos da OpenAI programados para prévia na semana seguinte. [1][3][7]
- A disponibilidade inicial de 9 de dezembro de 2026 abrange novos clientes de autoatendimento do Workspace Business Standard, Business Plus e Business Starter (somente versão independente), excluindo Enterprise Starter, Education e contas pessoais do Google One. [2]
- O agente Gemini executa tarefas em microVMs efêmeros isolados por hardware sustentados por Agent Compute Engine, Agent Gateway e Model Armor do Google Cloud. [3][6]

## Linha do tempo

- 2026-10-08: O CEO do Google Cloud, Thomas Kurian, apresenta o agente Gemini para o trabalho no Gemini at Work 2026. [4]
- 2026-10-15: O Google Cloud detalha fluxos de trabalho para startups, conectividade MCP e limites de gastos em tempo real no Cloud Billing para o agente Gemini. [5]
- 2026-10-22: O Google Cloud revela as microVMs do Agent Compute Engine e a governança ampliada do Agent Gateway que alimentam o agente Gemini. [6]
- 2026-12-09: O Google anuncia a expansão global gradual do agente Gemini no Google Workspace, o lançamento em prévia dos minis de equipe, o opt-in multimodelo e o console de administração unificado. [1][2][3][7]

## Fontes

1. Gemini agent for business expands globally. Google. publicado 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (verificado 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. publicado 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (verificado 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. publicado 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (verificado 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. publicado 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (verificado 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. publicado 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (verificado 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. publicado 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (verificado 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. publicado 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (verificado 2026-12-10; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Agente Gemini." Versão 1441ab83, 2026-12-10. https://mimirwiki.com/pt/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/pt/wiki/gemini-agent](https://mimirwiki.com/pt/wiki/gemini-agent)
