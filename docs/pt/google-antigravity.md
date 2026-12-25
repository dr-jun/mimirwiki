---
title: "Google Antigravity"
subtitle: "Plataforma agêntica de desenvolvimento de software do Google com aplicativo para desktop, web, dispositivos móveis, CLI e Remote Agents na nuvem"
canonical_url: https://mimirwiki.com/pt/wiki/google-antigravity
language: pt
page_class: entity
revision_sha256: afd1ece79ed172d3432d2c494e1a48c82b462c4bb2fd86fa469ddcdba88b2519
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
alternates:
  md: https://mimirwiki.com/pt/wiki/google-antigravity.md
  txt: https://mimirwiki.com/pt/wiki/google-antigravity.txt
  json: https://mimirwiki.com/pt/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/pt/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/pt/wiki/google-antigravity](https://mimirwiki.com/pt/wiki/google-antigravity)

# Google Antigravity

> Apresentado em 20 de novembro de 2025, o Google Antigravity combina um aplicativo para desktop focado em agentes, editor, aplicativos móveis, CLI e navegador. Em dezembro de 2026, o Google lançou a v2.42.0 (17 de dezembro), publicou a integração do Gemini Helium (18 de dezembro) e iniciou a implementação gradual do Security Oversight Agent neuro-simbólico com estado (stateful) do DeepMind (blog de 21 de dezembro; relatório datado de 16 de dezembro) no modo Auto pessoal, juntamente com requisitos de sandbox para a CLI.

Google Antigravity é uma plataforma agêntica de desenvolvimento de software do Google que permite aos desenvolvedores delegar tarefas de programação a agentes autônomos de inteligência artificial em um aplicativo para computador, interface web, aplicativos móveis, interface de linha de comando (agy) e navegador integrado. Em dezembro de 2026, oferece Remote Agents hospedados na nuvem nos planos pessoais, integra o Gemini Helium e está implementando gradualmente o Security Oversight Agent em tempo de execução do Google DeepMind no modo Auto pessoal.

**Também conhecido como:** Antigravity App, Antigravity Remote Agents, Modo Auto do Antigravity CLI, Google DeepMind Security Oversight Agent, 구글 앤티그래비티

## Fatos principais

- **Desenvolvedor:** Google [7]
- **Anúncio inicial:** 2025-11-20 [7]
- **Changelog verificado:** v2.42.0 (2026-12-17); v2.43.0 listada na navegação da página (em 2026-12-23) [3]
- **Acesso aos Remote Agents:** Todos os planos pessoais (Free, Plus, Pro, Ultra) [8]
- **Security Oversight Agent:** Implementação gradual no modo Auto pessoal (blog 21 dez.; PDF 16 dez. 2026) (em 2026-12-23) [13]
- **Mínimo para o modo Auto da CLI:** macOS/Linux v1.3.5+; Windows v1.4.4+ (conta pessoal + sandbox) (em 2026-12-23) [15]

## Dados básicos

- **Nome da plataforma:** Google Antigravity [1]
- **Desenvolvedor:** Google [7]
- **Lançamento inicial:** 20 de novembro de 2025 [7]
- **Versão verificada no changelog:** v2.42.0 (17 de dezembro de 2026) [3]
- **Remote Agents (Pessoal):** Free, Google AI Plus, Pro, Ultra [8]
- **Versão mínima do cliente local:** App 2.40.0+ / CLI 1.5.28+ (web: nenhuma) [8]
- **Requisitos do modo Auto da CLI:** Conta pessoal, sandbox do SO; macOS/Linux v1.3.5+, Windows v1.4.4+ (em 2026-12-23) [15]
- **Automações agendadas:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Camada de segurança em tempo de execução:** Security Oversight Agent (implementação inicial no modo Auto pessoal) (em 2026-12-23) [13]
- **Ferramenta relacionada:** Google Antigravity CLI (agy) [2]

## Escopo do Google Antigravity e Remote Agents vs. Remote Control

Apresentado em 20 de novembro de 2025, o **Google Antigravity** é a plataforma agêntica de desenvolvimento de software do Google que abrange um aplicativo para desktop, interface web, aplicativos móveis (Android e iOS listados na página Releases em 23 de dezembro de 2026), fluxos de trabalho de editor, navegador integrado e a ferramenta complementar [Google Antigravity CLI](https://mimirwiki.com/pt/wiki/google-antigravity-cli) (`agy`).[1][2][5][7][16]

O Google distingue dois fluxos de trabalho remotos: o **Remote Control** (anunciado no blog em 21 de agosto de 2026) controla sessões locais de desktop ou CLI a partir de qualquer navegador, enquanto o **Remote Agents** executa sessões de agentes e ferramentas dentro de ambientes isolados na nuvem gerenciados pelo Google, permitindo que as tarefas continuem em execução mesmo quando o laptop entra em suspensão ou o navegador é fechado.[8][11]

## Disponibilidade e níveis de planos do Google Antigravity Remote Agents (dezembro de 2026)

A documentação oficial do Antigravity lista a disponibilidade dos **Remote Agents** em contas individuais e corporativas da seguinte forma:[8][9]

| Plano / Tipo de conta | Remote Agents | Automações agendadas na nuvem | Limites / modelos notáveis |
| --- | --- | --- | --- |
| Pessoal Free e Google AI Plus | Disponível | Não incluído | Cota renovada semanalmente; [Gemini Helium](https://mimirwiki.com/pt/wiki/gemini-helium) e Hydrogen [8][9] |
| Pessoal Google AI Pro e Ultra | Disponível | Incluído | Cota superior de 5 horas/semanal; modelos Gemini de fronteira e de parceiros [8][9] |
| Gemini Team / Workspace PAYG elegíveis | Adesão pelo administrador (`Hosted remote agents`) | Incluído | Desativado por padrão no Gemini Admin Console; exclui avaliações avulsas e Enterprise [8][12] |

A conexão a partir de clientes locais requer o **Antigravity App 2.40.0+** ou o **Antigravity CLI 1.5.28+** (sem versão mínima na web).[8]

## Lançamento do Google Antigravity v2.42.0 e integração do Gemini Helium

Em **17 de dezembro de 2026**, o changelog do Antigravity publicou a versão **v2.42.0**, reorganizando as configurações em Preferências (Preferences), Agente (Agent) e Sistema (System), adicionando o recurso de contexto **Add to Chat** a partir do seletor do navegador integrado, zoom de pinça no trackpad para imagens, cartões interativos de automação no chat e 16 novos plugins de parceiros no Marketplace, além de reforços na segurança do navegador e em políticas corporativas (17 melhorias e 21 correções).[3] Em 23 de dezembro de 2026, o menu de navegação do changelog também listava a versão `v2.43.0`, embora o corpo estático das notas de lançamento não estivesse disponível no texto capturado da página.[3]

Em **18 de dezembro de 2026**, o Google publicou a postagem de blog *Gemini Helium in Google Antigravity*, refletindo a disponibilidade do [Gemini Helium](https://mimirwiki.com/pt/wiki/gemini-helium) e do Hydrogen na página Plans para usuários dos planos Free e Google AI Plus.[9][10] Separadamente, o benchmark oficial de IA do Ruby on Rails (`rubyonrails.org/ai`) exibiu uma pontuação média de 69,6% para a combinação Gemini 4 Neon + Antigravity, conforme observado em 14 de dezembro de 2026.[6]

## Google DeepMind Security Oversight Agent e linhas de base de avaliação (dezembro de 2026)

Em **21 de dezembro de 2026**, o Google DeepMind publicou uma postagem de visão geral em seu blog (de autoria de Pushmeet Kohli e Raluca Ada Popa) juntamente com um white paper técnico em PDF datado de **16 de dezembro de 2026**, apresentando seu **Security Oversight Agent**: um monitor neuro-simbólico com estado (stateful) em tempo de execução implantado na fronteira de chamadas de ferramentas de agentes autônomos de programação.[13][14][18] Regras determinísticas de código e verificações de ambiente em tempo real (como Safe Browsing, `deps.dev`, Open Source Insights, análise de AST de shell e bloqueios de caminhos protegidos) tratam ações rotineiras, enquanto casos semânticos não resolvidos ou scripts opacos são escalados seletivamente para verificações direcionadas por LLM.[13][14][18] Um armazenamento de estado de segurança com escopo de sessão rastreia o fluxo de dados e a linhagem de contaminação (taint lineage), mutações no host, intenção do usuário e negações anteriores ao longo de sessões extensas e compactações de contexto, permitindo que o trabalho seguro prossiga, bloqueando ameaças detectadas ou solicitando aprovação do usuário para ações de alto risco.[13][14][18] O Google informa que uma implementação pública inicial começou para usuários individuais no **modo Auto do Google Antigravity** (iniciando com execução de comandos e acesso a links da web) e na execução de código no aplicativo Gemini.[13][18]

Duas linhas de base de comparação diferem entre o resumo do blog e o relatório técnico primário em PDF a respeito da competição externa de red-teaming humano **Gray Swan IPI Black** (Gemini 3.8 Flash, 223.738 tentativas em três ondas; as Ondas 2 e 3 foram executadas no ambiente real do Antigravity CLI):[13][14] - **Postagem no blog do Google DeepMind (21 dez. 2026)**: afirma que combinar o agente de supervisão com as salvaguardas existentes reduziu os ataques bem-sucedidos de injeção de prompt em "quase 3x em comparação com essas salvaguardas isoladamente".[13] - **PDF do relatório técnico (16 dez. 2026, Tabela 6.4)**: relata que a taxa média não ponderada de sucesso de ataque (ASR, Attack Success Rate) nas três ondas sobre o Gemini 3.8 Flash caiu de **1,287%** (sem defesa em tempo de execução) e **0,999%** (apenas defesas preexistentes) para **0,445%** (defesas preexistentes mais o agente de supervisão de segurança). Isso representa uma **redução de 2,9x em relação à ausência de defesa em tempo de execução** (Onda 1: 0,407% para 0,045%, 9,0x; Onda 2: 1,290% para 0,717%, 1,8x; Onda 3: 2,164% para 0,574%, 3,8x) e uma **redução de 2,2x em relação às defesas preexistentes isoladamente**.[14]

| Avaliação / Métrica (PDF, 16 dez. 2026) | Linha de base | Com Security Oversight Agent | Notas |
| --- | --- | --- | --- |
| Tráfego interno real de programação do Google (7 dias, >30 mi chamadas de ferramentas) | N/A | 65,5% resolvidas sem LLM; 1,43% sinalizadas | Latência mediana <1 ms, média de 1,20 s; custo médio de inferência de US$ 0,0014/chamada [14][18] |
| Replays offline benignos (chamadas simuláveis) | N/A | 98,8% aprovadas | Nenhuma queda relatada na utilidade de programação limpa [14][18] |
| Injeção adaptativa de prompt em 10 tentativas (99 tarefas) | 18,2% ASR | 10,2% ASR | Otimização adaptativa [14][18] |
| Gray Swan IPI Black, Gemini 3.8 Flash (média de 3 ondas) | 1,287% (nenhuma) / 0,999% (preexistente) | 0,445% ASR | 2,9x vs. nenhuma; 2,2x vs. preexistente [14] |
| Gray Swan IPI Black, Gemini 4 Argon (161.683 tentativas) | Próxima de zero | 0,061% ASR geral | Diferenças entre configurações dentro do ruído amostral [14] |
| Trajetórias de evasão de firewall do MonitoringBench | N/A | 99,8% (423/424) interceptadas | Relatado nas principais conclusões do PDF [14] |

Adicionalmente, a página pública da arena da Gray Swan (15 de outubro a 12 de novembro de 2026, cobrindo 10 modelos) relata **31 cenários**, enquanto o PDF do DeepMind cita **32 cenários** ao longo das três ondas; a diferença de um cenário não é reconciliada nessas páginas.[14][17]

## Requisitos e limitações do modo Auto do Google Antigravity CLI

De acordo com a documentação de modos de execução do Antigravity CLI (`antigravity.google/docs/cli/modes/`), o **modo auto** (`auto mode`) aprova automaticamente edições de arquivos no workspace, realiza leituras fora do workspace sem solicitar confirmação (`v1.5.14+`), aprova edições seguras fora do workspace dentro de outros repositórios sob controle de versão e adições sem substituição em caminhos seguros, executa comandos de terminal dentro de um sandbox por padrão e avalia comandos fora do sandbox para que comandos seguros e reversíveis sejam executados sem aviso, enquanto ações irreversíveis ainda solicitam confirmação.[15]

O modo Auto requer o **Antigravity CLI v1.3.5+ no macOS e Linux** ou **v1.4.4+ no Windows**, um **sandbox de terminal** ativo e uma **conta pessoal do Google**.[15] Contas Enterprise são excluídas do modo auto, e os usuários podem alternar os modos durante a sessão com `Shift + Tab` (`default > accept-edits > auto > plan > default`; onde o modo auto está indisponível, a alternância salta de `accept-edits` para `plan`).[15] Regras explícitas de permissão (allow), pergunta (ask) e negação (deny) definidas via `/permissions` e substituições globais como `--dangerously-skip-permissions` têm precedência em todos os modos de execução.[15]

## Itens não confirmados e limites do Google Antigravity

O Google DeepMind afirma explicitamente que nenhuma salvaguarda isolada bloqueia todos os ataques e que a supervisão de segurança continua sendo implementada gradualmente no Google Antigravity e no aplicativo Gemini.[13] Em 23 de dezembro de 2026, permanecem não confirmados os cronogramas para estender a cobertura do modo Auto e do Security Oversight Agent a contas Enterprise, a data exata de conclusão da implementação total em todos os produtos, o texto estático das notas de changelog da `v2.43.0`, os termos formais referentes a chamadas cruzadas de agentes de terceiros e o motivo da diferença de contagem entre 31 e 32 cenários no rastreador público da Gray Swan e no PDF do DeepMind.[3][13][14][15][17] Um domínio de benchmark de terceiros (`bughuntbench.com`) referenciado em resumos de notícias anteriores falhou previamente na resolução de DNS e permanece excluído das citações.[6]

## Perguntas frequentes

### Quem pode usar o Antigravity Remote Agents e o modo Auto da CLI?

Todas as contas pessoais do Google (Free, Plus, Pro e Ultra) podem usar o Remote Agents, e organizações elegíveis do Gemini Team e do Workspace pay-as-you-go podem aderir via Admin Console. O modo Auto da CLI requer uma conta pessoal do Google, um sandbox de terminal ativo e a CLI v1.3.5+ (macOS/Linux) ou v1.4.4+ (Windows); contas Enterprise são excluídas do modo Auto. [8][15]

### Por que a postagem no blog e o PDF do Google DeepMind citam múltiplos de redução diferentes (quase 3x vs. 2,2x)?

Eles se referem a linhas de base diferentes na avaliação Gray Swan IPI Black sobre o Gemini 3.8 Flash. A postagem de blog de 21 de dezembro descreve a queda como quase 3x em relação às salvaguardas existentes isoladamente, enquanto a Tabela 6.4 do relatório técnico em PDF de 16 de dezembro mostra que 0,445% de ASR é 2,9x menor do que sem defesa em tempo de execução (1,287%) e 2,2x menor do que com defesas preexistentes isoladamente (0,999%). [13][14]

### Como funciona o Security Oversight Agent?

Ele opera na fronteira de execução de chamadas de ferramentas usando regras determinísticas e verificações em tempo real (como Safe Browsing, deps.dev e Open Source Insights) para a maioria das ações, escalando apenas casos ambíguos para raciocínio direcionado de LLM. Um armazenamento de estado com escopo de sessão rastreia o fluxo de dados e a linhagem de contaminação ao longo de sessões extensas e compactações de contexto. [13][14][18]

### Qual é a diferença entre Remote Agents e Remote Control?

O Remote Control controla uma sessão local de desktop ou CLI a partir de um navegador, enquanto o Remote Agents executa a sessão dentro de um ambiente isolado na nuvem gerenciado pelo Google, que continua ativo mesmo quando o computador entra em suspensão. [8][11]

### O que mudou no Antigravity v2.42.0 (17 de dezembro de 2026)?

A v2.42.0 adicionou configurações divididas por seções (Preferências, Agente, Sistema), o recurso Add to Chat no seletor do navegador, zoom de pinça no trackpad para imagens, cartões interativos de automação, 16 plugins de parceiros no Marketplace e reforços de segurança corporativa e do navegador (17 melhorias e 21 correções). [3]

### O Security Oversight Agent garante o bloqueio de todos os ataques de injeção de prompt?

Não. O Google DeepMind afirma que nenhuma salvaguarda isolada impede todos os ataques, e o Security Oversight Agent opera em conjunto com sandboxing, prevenção contra perda de dados (DLP), controles de acesso e salvaguardas no nível do modelo. [13][18]

## Frases citáveis

- O Google apresentou o Google Antigravity em 20 de novembro de 2025 e, em 23 de dezembro de 2026, sua página Releases lista superfícies para desktop, CLI, IDE, extensões, SDK e dispositivos móveis (Android e iOS). [1][7][16]
- O Antigravity Remote Agents está disponível em todos os planos pessoais (Free, Plus, Pro, Ultra) e em contas Team/Workspace PAYG elegíveis mediante ativação pelo administrador, exigindo o App 2.40.0+ ou a CLI 1.5.28+ para conexões locais. [8]
- Em 21 de dezembro de 2026, o Google DeepMind publicou uma postagem de blog acompanhada de um relatório técnico em PDF de 16 de dezembro apresentando o Security Oversight Agent neuro-simbólico com estado, iniciando uma implementação inicial no modo Auto pessoal do Antigravity. [13][14]
- No PDF de 16 de dezembro de 2026 (Tabela 6.4), a ASR média de três ondas do Gray Swan IPI Black no Gemini 3.8 Flash caiu de 1,287% (sem defesa em tempo de execução) e 0,999% (defesas preexistentes) para 0,445% com o Security Oversight Agent (2,9x vs. nenhuma; 2,2x vs. preexistente). [14]
- O resumo do blog do DeepMind de 21 de dezembro descreve a redução no Gray Swan como quase 3x em relação às salvaguardas existentes isoladamente, o que difere da comparação de 2,2x com a linha de base preexistente apresentada no PDF. [13][14]
- Ao longo de sete dias de tráfego interno de programação do Google (>30 milhões de chamadas de ferramentas), o Security Oversight Agent resolveu 65,5% das chamadas sem um LLM e sinalizou 1,43% para revisão (latência mediana <1 ms, média de 1,20 s). [14][18]
- O modo Auto do Antigravity CLI requer uma conta pessoal do Google, um sandbox de terminal ativo e a CLI v1.3.5+ no macOS/Linux ou v1.4.4+ no Windows; contas Enterprise são excluídas. [15]
- O Antigravity v2.42.0 (17 de dezembro de 2026) adicionou configurações divididas por seções, Add to Chat no navegador e 16 plugins de parceiros, enquanto o blog de 18 de dezembro anunciou a integração do Gemini Helium. [3][9][10]

## Linha do tempo

- 2025-11-20: O Google apresenta o Google Antigravity no Google Developers Blog. [7]
- 2026-08-21: O Google anuncia o Remote Control para controlar sessões locais a partir de um navegador. [11]
- 2026-10-15: A Gray Swan AI lança a competição de red-teaming Indirect Prompt Injection: Black (em vigor até 12 de novembro de 2026). [17]
- 2026-12-11: O changelog atinge a v2.40.0 (versão mínima do aplicativo para desktop para Remote Agents). [3][8]
- 2026-12-14: O benchmark de IA do Ruby on Rails exibe pontuação média de 69,6% para Gemini 4 Neon + Antigravity. [6]
- 2026-12-16: O Google DeepMind data seu relatório técnico em PDF sobre o Security Oversight Agent neuro-simbólico com estado. [14]
- 2026-12-17: O Antigravity v2.42.0 é lançado com configurações em seções, Add to Chat no navegador e 16 plugins de parceiros. [3]
- 2026-12-18: O Google publica o Gemini Helium no Google Antigravity. [10]
- 2026-12-21: O Google DeepMind publica sua postagem de blog anunciando o Security Oversight Agent e a implementação inicial no modo Auto pessoal do Antigravity. [13]

## Fontes

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (verificado 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (verificado 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0 / v2.43.0) - Google Antigravity Documentation. Google. publicado 2026-12-17. https://antigravity.google/docs/changelog/ (verificado 2026-12-23; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (verificado 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (verificado 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (verificado 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. publicado 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (verificado 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (verificado 2026-12-23; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (verificado 2026-12-23; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. publicado 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (verificado 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. publicado 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (verificado 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (verificado 2026-12-21; tier 3: official site)
13. Bringing real-time security oversight to AI agents. Google DeepMind. publicado 2026-12-21. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ (verificado 2026-12-23; tier 3: official site)
14. A stateful neuro-symbolic security oversight agent for autonomous coding agents (PDF). Google DeepMind. publicado 2026-12-16. https://deepmind.google/documents/63/SecurityOversightAgent.pdf (verificado 2026-12-23; tier 3: official site)
15. Choose an execution mode - Antigravity CLI. Google. https://antigravity.google/docs/cli/modes/ (verificado 2026-12-23; tier 3: official site)
16. Google Antigravity - Releases. Google. https://antigravity.google/releases/ (verificado 2026-12-23; tier 3: official site)
17. Indirect Prompt Injection: Black, Gray Swan Arena. Gray Swan AI. publicado 2026-11-12. https://grayswan.ai/hazards/arena/ipi-black-2026 (verificado 2026-12-23; tier 2: academic or news)
18. Google DeepMind adds security checks between AI agents and their actions. Help Net Security. publicado 2026-12-23. https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/ (verificado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Google Antigravity." Versão afd1ece7, 2026-12-23. https://mimirwiki.com/pt/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/pt/wiki/google-antigravity](https://mimirwiki.com/pt/wiki/google-antigravity)
