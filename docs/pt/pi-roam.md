---
title: "Pi Roam"
subtitle: "Plataforma multijogador experimental de código aberto para agentes de IA da Earendil"
canonical_url: https://mimirwiki.com/pt/wiki/pi-roam
language: pt
page_class: entity
revision_sha256: 6cdb06be2cfa56b9654b2dd4088aae7e7ba71b65624f0f9a2a65274dff664a39
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/pi-roam.md
  txt: https://mimirwiki.com/pt/wiki/pi-roam.txt
  json: https://mimirwiki.com/pt/wiki/pi-roam.json
  jsonld: https://mimirwiki.com/pt/wiki/pi-roam.jsonld
translations:
  en: https://mimirwiki.com/wiki/pi-roam
  ko: https://mimirwiki.com/ko/wiki/pi-roam
  ja: https://mimirwiki.com/ja/wiki/pi-roam
  zh: https://mimirwiki.com/zh/wiki/pi-roam
  es: https://mimirwiki.com/es/wiki/pi-roam
  de: https://mimirwiki.com/de/wiki/pi-roam
  fr: https://mimirwiki.com/fr/wiki/pi-roam
  ru: https://mimirwiki.com/ru/wiki/pi-roam
  it: https://mimirwiki.com/it/wiki/pi-roam
  hi: https://mimirwiki.com/hi/wiki/pi-roam
  ar: https://mimirwiki.com/ar/wiki/pi-roam
---

> Canonical page: [https://mimirwiki.com/pt/wiki/pi-roam](https://mimirwiki.com/pt/wiki/pi-roam)

# Pi Roam

> O Pi Roam é uma plataforma multijogador experimental e de código aberto para agentes de IA lançada em versão alfa pública em 2026-12-21 pela Earendil Inc., distinta tanto do conjunto de ferramentas subjacente Pi quanto da própria Earendil. Auto-hospedado em hardware controlado pelo usuário e acessado pelo navegador, permite que equipes compartilhem sessões e plugins criados por agentes, embora a documentação oficial observe que não se trata de um sistema operacional convencional e que carece de isolamento (sandboxing) na versão alfa.

Pi Roam é um espaço de trabalho e plataforma de código aberto em versão alfa pública, lançado em 2026-12-21 pela corporação de benefício público Earendil Inc., sediada em Viena, para executar, estender e compartilhar agentes de IA entre múltiplos participantes e dispositivos. A documentação oficial descreve o Pi Roam como um "sistema operacional e plataforma agêntica experimental", o que significa que é um ambiente de servidor e plugins auto-hospedado e acessível pelo navegador, em vez de um sistema operacional de kernel de uso geral. O Pi Roam baseia-se no Pi, o arcabouço minimalista de código aberto para agentes de IA criado por Mario Zechner, bem como no ambiente de execução Pi Durable e no sistema Chord.

**Também conhecido como:** Earendil Pi Roam, Pi agentic OS, @earendil-works/pi-roam

## Fatos principais

- **Lançamento da versão alfa pública:** 2026-12-21 [3]
- **Desenvolvedora e sede:** Earendil Inc. (Public Benefit Corporation, Viena) [1]
- **Financiamento semente:** US$ 25 milhões (USV, Accel, Balderton) [1]
- **Repositório e licença:** Monorepo earendil-works/pi (apps/roam), Licença MIT (em 2026-12-24) [7]
- **Downloads semanais do Pi Durable (declaração do CEO):** 2,4 milhões por semana (em 2026-12-21) [1]

## Dados básicos

- **Produto:** Pi Roam (pacote @earendil-works/pi-roam) [7]
- **Estado:** Alfa público (sistema operacional e plataforma agêntica experimental) (em 2026-12-24) [4]
- **Lançamento:** 2026-12-21 [3]
- **Desenvolvedora:** Earendil Inc. (Viena, Public Benefit Corporation) [1]
- **Liderança:** Colin Daymond Hanna (CEO, cofundador); Armin Ronacher (cofundador); Mario Zechner (criador do Pi) [1]
- **Base tecnológica:** Pi, Pi Durable e Chord [3]
- **Licença (GitHub):** Licença MIT na raiz do repositório earendil-works/pi (sem arquivo LICENSE separado dentro de apps/roam) (em 2026-12-24) [7]
- **Estrelas no GitHub (earendil-works/pi):** 129.349 (16.803 forks) (em 2026-12-24) [7]
- **Serviço pago opcional:** Radius (inferência paga e rede Roaming; Roaming gratuito durante o alfa) [2]

## Distinção entre Pi, Pi Roam e Earendil

Pi Roam, Pi e Earendil referem-se a três elementos distintos do mesmo ecossistema que não devem ser confundidos.[3][4]

| Entidade | Categoria | Função | Referência |
| --- | --- | --- | --- |
| Earendil Inc. | Empresa | Corporação de benefício público (Public Benefit Corporation) sediada em Viena, fundada em 2025 por Armin Ronacher e Colin Daymond Hanna | [1][2] |
| Pi (`earendil-works/pi`) | Conjunto de ferramentas de código aberto e CLI | Arcabouço (harness) minimalista e agnóstico de modelo para agentes de IA criado por Mario Zechner, abrangendo Pi AI, Pi Durable e Pi CLI | [3][5][7] |
| Pi Roam (`apps/roam`) | Plataforma experimental | Ambiente multijogador auto-hospedado e acessível pelo navegador, lançado em versão alfa pública em 2026-12-21 sobre o Pi Durable e o Chord | [3][4] |
| Radius | Serviço pago opcional | Serviço comercial da Earendil que fornece inferência de modelos e conectividade Roaming entre dispositivos | [1][5] |

Em 2026-12-21, a Earendil anunciou uma rodada de financiamento semente de US$ 25 milhões liderada pela Union Square Ventures (Fred Wilson), Accel (Daniel Levine) e Balderton Capital (Daniel Waterhouse).[1][2] Entre os investidores-anjo citados na imprensa estão Peter Steinberger (criador do OpenClaw), Tobi Lütke e Cal Henderson.[1][2] De acordo com o TechCrunch e a BeantownMV, o criador do Pi, Mario Zechner, ingressou na Earendil em abril de 2026, trazendo o Pi para a empresa como um acionista relevante.[1][2]

## Como o Pi Roam funciona

A documentação oficial da Earendil define o Pi Roam como um "sistema operacional e plataforma agêntica experimental", e não como um sistema operacional de computador convencional que substitua o Windows, o macOS ou o Linux.[4] Cada usuário executa seu próprio servidor (chamado de Pi) em hardware sob seu controle, mantendo conversas, documentos e credenciais localmente em vez de em uma nuvem de terceiros.[3][4] Aplicativos leves para desktop e navegadores móveis ou de desktop conectam-se a esse servidor por meio de protocolos web abertos, e convidados podem abrir links de sessões compartilhadas em um navegador sem criar uma conta.[2][3]

Quase tudo além de uma base mínima no Pi Roam é estruturado como um plugin, incluindo o aplicativo integrado de programação (Coding), tipos de documentos, ferramentas de agentes, máquinas e provedores de modelos.[3][4] Os plugins são pastas contendo um manifesto `plugin.json` e código, instaláveis via `pi-roam plugin install` a partir de pacotes npm, repositórios git ou diretórios locais, e agentes com acesso à máquina hospedeira podem criar ou modificar plugins em tempo real dentro de uma sessão.[3][4] A Earendil destaca exemplos colaborativos como um bot interno de triagem de problemas (issues), um editor temporário de glifos compartilhado para edição de fontes, colaboração web front-end e um jogo baseado em navegador atualizado por meio de prompts.[1]

O acesso dentro do Pi Roam é organizado em espaços de trabalho aninhados (`Global`, espaços de trabalho de projetos e `sessions`) que contêm itens definidos por plugins (`things`).[4] Pessoas, grupos e agentes de sessão recebem funções (`Viewer`, `Participant`, `Editor`, `Admin` ou `None`) que controlam permissões como Leitura (Read), Escrita (Write) ou Uso (Use) dentro de um local.[4] O Pi Roam não substitui a interface de linha de comando Pi CLI, e a Earendil afirma que os dois produtos ainda não possuem correspondência idêntica entre si.[3]

## Licenciamento e modelo de negócios do Pi e do Pi Roam

No GitHub, em 2026-12-24, o Pi Roam não possui um repositório independente; seu código-fonte reside dentro do diretório `apps/roam` do monorepo `earendil-works/pi` (versão `1.11.0` em `apps/roam/package.json`).[7] O arquivo `LICENSE` na raiz de `earendil-works/pi` corresponde à Licença MIT (`Copyright (c) 2026 Earendil Inc.`), enquanto `apps/roam` não contém um arquivo `LICENSE` separado nem declara um campo `license` próprio em seu `package.json`.[7] Em 2026-12-24, o repositório `earendil-works/pi` contava com 129.349 estrelas no GitHub e 16.803 forks.[7]

O Pi e o Pi Roam são gratuitos para baixar e auto-hospedar sem necessidade de assinatura, enquanto a Earendil opera o Radius como um serviço pago opcional de infraestrutura.[2][5] O Radius oferece inferência em múltiplos modelos por meio de uma única conta e fornece a camada de rede Roaming para acessar remotamente um servidor Pi Roam auto-hospedado a partir de outros dispositivos ou compartilhar links externamente.[2][5] A BeantownMV informou que o Roaming é gratuito durante a fase alfa pública e que o CEO Colin Daymond Hanna planeja adicionar backups, armazenamento e computação remota posteriormente, mantendo o Pi Roam funcional sem o Radius.[2] Ao TechCrunch, Hanna também declarou que o Pi Durable, lançado em outubro de 2026 para agentes de longa execução com recuperação após falhas, é baixado 2,4 milhões de vezes por semana; esse número de downloads é uma afirmação relatada pelo CEO sem auditoria independente citada no artigo.[1]

## Pesquisas e benchmarks que avaliam o arcabouço Pi

Duas avaliações externas publicadas em 2026 examinaram o arcabouço (harness) subjacente Pi (e não a plataforma multijogador Pi Roam lançada em 2026-12-21):[8][9]

- **Benchmark interno da Databricks (2026-07-08):** A Databricks construiu um benchmark interno de programação a partir de pull requests mesclados e escritos por humanos em sua base de código de vários milhões de linhas, abrangendo Python, Go, TypeScript, Scala e Rust, avaliando as conclusões com testes retidos em vez de um juiz baseado em LLM.[9] A Databricks relatou que executar o mesmo modelo com o mesmo esforço de raciocínio em diferentes arcabouços (`Claude Code`/`Codex` versus `Pi`) produziu diferenças de custo por tarefa superiores a 2× em alguns casos, com qualidade semelhante, observando que o Pi enviava cerca de 3× menos contexto por turno.[9]
- **Preprint HarnessTax (`arXiv:2612.05657`, 2026-12-03):** Os pesquisadores Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica e Matei Zaharia avaliaram oito modelos em três arcabouços (Claude Code, Codex e Pi) em quatro benchmarks (SWE-bench Lite, Terminal-Bench 2.0, Terminal-Bench 4.0 e Terminal-Bench Science 0.1).[8] Neste preprint não revisado por pares, o Claude Code custou 2,1× mais que o Pi ao executar o Claude Fable 5 no Terminal-Bench 4.0, sem diferença estatisticamente detectável na taxa de sucesso; os autores atribuíram grande parte do custo adicional a prompts de sistema, definições de ferramentas não utilizadas e contexto acumulado reenviado a cada chamada ao modelo.[8]

O TechCrunch também informou que empresas como DeepSeek, Cloudflare, Vercel e Hugging Face desenvolvem sobre o Pi, enquanto Microsoft, Salesforce, Nvidia e Adobe o integraram.[1] Esses resultados de benchmark aplicam-se a cargas de trabalho de programação de usuário único no arcabouço Pi e não medem o desempenho do servidor multiusuário do Pi Roam.[8][9]

## Limitações da versão alfa pública do Pi Roam

A Earendil lista várias limitações no lançamento alfa público de 2026-12-21 do Pi Roam:[2][3]

- **Sem isolamento (sandboxing) de agentes:** Atualmente, os agentes são executados com acesso total à máquina hospedeira (descrito pela Earendil como "yolo mode"). As funções (`Viewer`, `Participant`, `Editor`, `Admin`) restringem o que usuários e agentes podem acessar dentro do Pi Roam, mas não o que um agente pode executar em um shell na máquina hospedeira.[3][4]
- **Lacunas entre plataformas:** A compilação para desktop no Windows é experimental e está atrás da versão para macOS, e ainda não há aplicativo de desktop para Linux, embora o aplicativo web funcione em navegadores móveis e de desktop.[3]
- **Recursos ausentes e paridade com o terminal:** O Pi Roam ainda não inclui backups integrados ou tarefas agendadas, e ainda não iguala a interface de terminal do Pi CLI.[3]

Em 2026-12-24, os preços comerciais para recursos futuros do Radius (backups, armazenamento, computação remota), certificações de segurança empresarial e benchmarks independentes do próprio Pi Roam ainda não haviam sido confirmados.[2]

## Perguntas frequentes

### O Pi Roam é um sistema operacional convencional?

Não. A documentação oficial chama o Pi Roam de um "sistema operacional e plataforma agêntica experimental". Trata-se de um ambiente de servidor e plugins auto-hospedado e acessível pelo navegador, construído sobre o Pi Durable e o Chord, e não um sistema operacional de kernel que substitua o Windows, o macOS ou o Linux. [3][4]

### Qual é a relação entre Pi, Pi Roam e Earendil?

A Earendil Inc. é a corporação de benefício público (Public Benefit Corporation) sediada em Viena por trás do ecossistema. O Pi é o conjunto minimalista de ferramentas de código aberto para agentes de IA e CLI criado por Mario Zechner (que ingressou na Earendil em abril de 2026). O Pi Roam é uma plataforma multijogador separada, em versão alfa pública, lançada em 2026-12-21 sobre o Pi Durable e o Chord. [1][3]

### O Pi Roam possui seu próprio repositório no GitHub e licença?

Em 2026-12-24, o Pi Roam encontra-se dentro do diretório `apps/roam` do monorepo `earendil-works/pi`, e não em um repositório independente. A raiz do repositório utiliza a Licença MIT (`Copyright (c) 2026 Earendil Inc.`), e `apps/roam` não possui um arquivo `LICENSE` separado. [7]

### O que os estudos HarnessTax e da Databricks realmente testaram?

Ambos os estudos testaram o arcabouço (harness) subjacente Pi, e não o Pi Roam. Em 2026-07-08, a Databricks relatou diferenças de custo por tarefa superiores a 2× em alguns casos de seu benchmark interno de PRs entre Claude Code/Codex e Pi usando o mesmo modelo e esforço. O preprint HarnessTax de 2026-12-03 (`arXiv:2612.05657`) relatou que o Claude Code custou 2,1× mais que o Pi com o Claude Fable 5 no Terminal-Bench 4.0, sem diferença estatisticamente detectável na taxa de sucesso. [8][9]

### O Pi Roam possui isolamento (sandboxing) na versão alfa pública?

Não. A Earendil afirma que os agentes na versão alfa de 2026-12-21 são executados com acesso total à máquina hospedeira, sem isolamento (sandboxing). As funções dentro do Pi Roam controlam o acesso aos objetos do espaço de trabalho, e não o que um agente pode executar em um shell do sistema hospedeiro. [2][3]

## Frases citáveis

- Em 2026-12-21, a corporação de benefício público Earendil Inc., sediada em Viena, lançou o Pi Roam em versão alfa pública juntamente com uma rodada semente de US$ 25 milhões liderada por USV, Accel e Balderton. [1][3]
- A documentação oficial descreve o Pi Roam como um "sistema operacional e plataforma agêntica experimental" executado como um servidor auto-hospedado acessado por navegadores web. [4]
- O criador do Pi, Mario Zechner, ingressou na Earendil em abril de 2026, enquanto Armin Ronacher é cofundador e Colin Daymond Hanna é CEO. [1][2]
- O CEO da Earendil, Colin Daymond Hanna, declarou ao TechCrunch que o Pi Durable é baixado 2,4 milhões de vezes por semana. [1]
- O código-fonte do Pi Roam reside em `apps/roam` dentro do repositório `earendil-works/pi` no GitHub, que utiliza a Licença MIT em sua raiz. [7]
- No preprint HarnessTax de 2026-12-03 (`arXiv:2612.05657`), o Claude Code custou 2,1× mais que o Pi ao executar o Claude Fable 5 no Terminal-Bench 4.0, sem diferença estatisticamente detectável na taxa de sucesso. [8]

## Linha do tempo

- 2025-08-09: O repositório `earendil-works/pi` no GitHub é criado. [7]
- 2026-04: Mario Zechner, criador do Pi, ingressa na Earendil e leva o Pi consigo. [1][2]
- 2026-07-08: A Databricks publica seu benchmark interno de agentes de programação comparando arcabouços como Pi, Claude Code e Codex. [9]
- 2026-12-03: Pesquisadores submetem o preprint HarnessTax (`arXiv:2612.05657`) comparando Claude Code, Codex e Pi em quatro benchmarks. [8]
- 2026-12-21: A Earendil lança o Pi Roam em versão alfa pública e anuncia uma rodada de financiamento semente de US$ 25 milhões. [1][3]

## Fontes

1. Earendil releases Pi Roam, an open source agentic operating system. TechCrunch. publicado 2026-12-21. https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/ (verificado 2026-12-24; tier 2: academic or news)
2. Earendil raises $25 million seed and opens Pi Roam to public testing. Seed Stories (Beantown Media Ventures). publicado 2026-12-21. https://beantownmv.com/earendil-25m-seed-pi-roam/ (verificado 2026-12-24; tier 2: academic or news)
3. Pi Goes Roaming | Earendil. Earendil. publicado 2026-12-21. https://earendil.com/posts/pi-roam/ (verificado 2026-12-24; tier 3: official site)
4. Pi Roam · Pi · Earendil Docs. Earendil. publicado 2026-12-21. https://docs.earendil.com/pi/latest/roam (verificado 2026-12-24; tier 3: official site)
5. Pi: the agent harness that's yours. Earendil. https://pi.dev/ (verificado 2026-12-24; tier 3: official site)
6. Pi Roam: craft anything, with anyone, anywhere. Earendil. https://pi.dev/roam (verificado 2026-12-24; tier 3: official site)
7. GitHub - earendil-works/pi. GitHub / Earendil. https://github.com/earendil-works/pi (verificado 2026-12-24; tier 3: official site)
8. HarnessTax: How Much Does the Harness Matter for Coding Agents?. arXiv. publicado 2026-12-03. https://arxiv.org/abs/2612.05657 (verificado 2026-12-24; tier 2: academic or news)
9. Benchmarking Coding Agents on Databricks' Multi-Million Line Codebase. Databricks. publicado 2026-07-08. https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase (verificado 2026-12-24; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Pi Roam." Versão 6cdb06be, 2026-12-24. https://mimirwiki.com/pt/wiki/pi-roam
---

Canonical page: [https://mimirwiki.com/pt/wiki/pi-roam](https://mimirwiki.com/pt/wiki/pi-roam)
