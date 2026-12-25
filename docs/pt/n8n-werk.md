---
title: "n8n Werk"
subtitle: "Espaço de trabalho desktop de código aberto (Apache-2.0) para programação com agentes (prévia de pesquisa) do n8n Labs"
canonical_url: https://mimirwiki.com/pt/wiki/n8n-werk
language: pt
page_class: entity
revision_sha256: fb0b9ec8350398c914330c5575752b62cff3a93f592ad02a36b4f089fadf874c
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/n8n-werk.md
  txt: https://mimirwiki.com/pt/wiki/n8n-werk.txt
  json: https://mimirwiki.com/pt/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/pt/wiki/n8n-werk.jsonld
translations:
  en: https://mimirwiki.com/wiki/n8n-werk
  ko: https://mimirwiki.com/ko/wiki/n8n-werk
  ja: https://mimirwiki.com/ja/wiki/n8n-werk
  zh: https://mimirwiki.com/zh/wiki/n8n-werk
  es: https://mimirwiki.com/es/wiki/n8n-werk
  de: https://mimirwiki.com/de/wiki/n8n-werk
  fr: https://mimirwiki.com/fr/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  it: https://mimirwiki.com/it/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/pt/wiki/n8n-werk](https://mimirwiki.com/pt/wiki/n8n-werk)

# n8n Werk

> O n8n Werk (n8n-io/werk) é um espaço de trabalho desktop gratuito e de código aberto (Apache-2.0) em prévia de pesquisa do n8n Labs, distinto da plataforma n8n e do n8n Assistant. Criado em 10 de dezembro de 2026, o repositório TypeScript alcançou 750 estrelas, 65 forks e 1.785 commits até 25 de dezembro de 2026, com a versão v0.1.103 (2026-12-25). Seus recursos incluem threads paralelas via Git worktree, revisão humana antes da mesclagem, diagramas visuais e protótipos clicáveis, bots autônomos em segundo plano e uso de modelos próprios. O PR #246, adicionando base Windows x64 e suporte a WSL 2, foi mesclado em 24 de dezembro de 2026, e a v0.1.103 traz instaladores para macOS, Linux AppImage e Windows setup.exe. Os Termos de Uso do Werk afirmam que não restringem os direitos da Apache-2.0.

O n8n Werk (github.com/n8n-io/werk) é um espaço de trabalho desktop de código aberto para agentes de programação desenvolvido pelo n8n Labs (n8n GmbH, Berlim) e lançado em dezembro de 2026 sob a Licença Apache 2.0 (Apache License 2.0) como uma prévia inicial de pesquisa (research preview). Separado da plataforma principal de automação de fluxos de trabalho baseada em nós do n8n, o Werk executa sua própria infraestrutura de agente (agent harness) personalizável, threads de programação paralelas baseadas em Git worktree, saídas visuais de diagramas e protótipos, além de bots autônomos recorrentes usando as chaves ou assinaturas de provedores de modelos do próprio usuário.

**Também conhecido como:** Werk, n8n-io/werk, 엔에이트엔 워크

## Fatos principais

- **Desenvolvedor / Status:** n8n Labs (n8n GmbH, Berlim); prévia inicial de pesquisa (early research preview) [5]
- **Licença / Termos:** Apache License 2.0; os Termos do Werk não restringem os direitos da Apache-2.0 [5]
- **Versão mais recente (2026-12-25):** v0.1.103 (2026-12-25T13:24Z; macOS, Linux AppImage, Windows setup.exe) (em 2026-12-25) [2]
- **Métricas do GitHub (2026-12-25):** 750 estrelas, 65 forks, 1.785 commits, 30 issues abertas (TypeScript) (em 2026-12-25) [1]
- **Windows x64 (PR #246):** Mesclado em 2026-12-24T22:15Z (incluído a partir da v0.1.102) (em 2026-12-25) [6]

## Dados básicos

- **Nome do produto:** n8n Werk (repositório: n8n-io/werk) [1]
- **Desenvolvedor:** n8n Labs / n8n GmbH (Novalisstr. 10, Berlim, Alemanha) [5]
- **Estágio de desenvolvimento:** Prévia de pesquisa (Research preview) [5]
- **Repositório criado em:** 10 de dezembro de 2026 [1]
- **Linguagem principal:** TypeScript [1]
- **Licença do código-fonte:** Apache License 2.0 [1]
- **Versão mais recente:** v0.1.103 (25 de dezembro de 2026) (em 2026-12-25) [2]
- **Resumo do GitHub (2026-12-25):** 750 estrelas, 65 forks, 1.785 commits (em 2026-12-25) [1]
- **Artefatos de lançamento (v0.1.103):** macOS (.dmg/.zip), Linux x86_64 (.AppImage), Windows x64 (-setup.exe), CLI (.tgz) [2]

## Distinção da plataforma principal de automação n8n

O n8n Werk é um **produto separado** da plataforma consolidada de automação de fluxos de trabalho baseada em nós do n8n e do `n8n Assistant` (que constrói, executa e corrige fluxos de trabalho do n8n a partir de instruções em linguagem natural para equipes Enterprise auto-hospedadas).[8] Desenvolvido pelo **n8n Labs** como uma **prévia de pesquisa** (research preview) inicial, o Werk é um espaço de trabalho desktop independente focado em engenharia de software e programação com agentes, em vez de nós de fluxo de trabalho do tipo arrastar e soltar.[5][7][8]

O repositório do GitHub `n8n-io/werk` o descreve como "um espaço de trabalho de agentes de código aberto com seu próprio harness SoTA e bots autônomos" ("an open-source agent workspace with its own SoTA harness and autonomous bots").[1] ("SoTA" é a descrição do próprio projeto, e não uma afirmação avaliada por benchmarks independentes.)

## Principais recursos e abordagem de uso do próprio modelo

De acordo com o repositório do projeto e a cobertura independente da Create With (`2026-12-21`) e da AIAgentsList, o Werk combina diversos recursos em um único aplicativo desktop:[1][7][8]

- **Threads paralelas com Git worktree:** Os usuários podem executar múltiplas tarefas de programação lado a lado em Git worktrees isoladas e revisar as alterações propostas antes de aceitá-las na base de código.[7][8]
- **Infraestrutura de agente (agent harness) personalizável:** Diferentemente de wrappers estritamente vinculados a agentes de CLI externos, o Werk executa seu próprio agent harness que os desenvolvedores podem modificar.[1][7][8]
- **Artefatos visuais e bots autônomos:** As threads podem gerar diagramas e protótipos clicáveis juntamente com o código, e tarefas recorrentes podem ser delegadas a bots autônomos em segundo plano.[1][7][8]
- **Traga seu próprio modelo (bring your own model):** Os usuários conectam suas próprias chaves de API ou assinaturas de provedores de modelos (como acesso ao Claude ou ao ChatGPT).[7][8]

## Licença Apache-2.0 e Termos de Uso do Werk

O código-fonte do `n8n-io/werk` é distribuído sob a **Apache License 2.0**.[1] Paralelamente, a n8n GmbH mantém os **Termos de Uso do Werk** (Werk Terms of Use, atualizados pela última vez em **21 de dezembro de 2026**), que regem o uso do Werk conforme distribuído pelo n8n e quaisquer serviços que o n8n opere para ele.[5] Os Termos declaram explicitamente que **"nada nestes Termos restringe os direitos que essa licença concede"** ("nothing in these Terms restricts the rights that licence grants"), confirmando que os direitos sobre o código-fonte sob a Apache-2.0 permanecem irrestritos.[5]

## Lançamentos de dezembro de 2026, métricas do repositório e PR #246

Em **25 de dezembro de 2026** (`23:00 UTC`), o repositório `n8n-io/werk` (criado em 10 de dezembro de 2026) registra **750 estrelas**, **65 forks**, **30 issues abertas** e **1.785 commits**, disponibilizando lançamentos diários rápidos:[1][2]

| Marco / Lançamento | Data e hora (UTC) | Detalhes notáveis |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | Correção do menu de contexto de diagramas, perfil AppArmor para AppImage Linux no Ubuntu 24.04+, telemetria `worktree_created` [4] |
| **v0.1.101** | 2026-12-24 12:49 | Atualizações contínuas do desktop/núcleo antes da mesclagem para Windows [3] |
| **PR #246 mesclado** | 2026-12-24 22:15 | Mesclou a **base para Windows x64**, adaptadores de plataforma, smoke test de CI, sandbox restrito do Windows e núcleo WSL 2 [6] |
| **v0.1.102** | 2026-12-24 22:39 | Primeiro lançamento incorporando os arquivos de instalação para Windows x64 do PR #246 [2] |
| **v0.1.103 (mais recente)** | 2026-12-25 13:24 | DX de criação de mods e acesso MCP somente leitura, otimizações de desempenho multiplataforma, gatilho de revisão de quadro; inclui `mac.dmg`, `linux-x86_64.AppImage` e `setup.exe` [2] |

Observe que algumas listagens anteriores em diretórios de terceiros (como a AIAgentsList) ainda descrevem o Werk como limitado a Macs com Apple Silicon e Linux sem suporte ao Windows, refletindo o estado anterior à mesclagem do PR #246 em 24 de dezembro de 2026 e aos lançamentos subsequentes do instalador para Windows.[2][6][7]

## Itens não confirmados e limitações da prévia de pesquisa

Até 25 de dezembro de 2026, os seguintes pontos permanecem sem confirmação nas fontes citadas:

- **Roteiro de versão hospedada/corporativa:** Nenhum cronograma de lançamento ou preço confirmado para uma edição hospedada, em nuvem ou corporativa gerenciada do n8n Werk.[7]
- **Auditorias de segurança e benchmarks independentes:** Nenhuma auditoria de segurança de terceiros ou benchmark independente de programação comparando o harness do Werk com agentes de programação concorrentes foi confirmado.[7]
- **Estabilidade para produção:** Os Termos oficiais e listagens independentes designam o Werk como uma **prévia de pesquisa** (research preview) inicial, e não como uma versão estável com suporte para produção.[5][7][8]

## Perguntas frequentes

### Qual é a diferença entre o n8n Werk e a plataforma principal de automação n8n?

O n8n Werk é um espaço de trabalho desktop separado, construído para programação paralela com agentes de IA, harnesses personalizados, protótipos visuais e bots autônomos, em vez da ferramenta de automação de fluxos de trabalho baseada em nós do n8n ou do n8n Assistant. [1][8]

### Qual licença o n8n Werk utiliza e os Termos de Uso a restringem?

O código-fonte é licenciado sob a Apache License 2.0. Os Termos de Uso do Werk da n8n GmbH (atualizados em 21 de dezembro de 2026) declaram explicitamente que nada nos Termos restringe os direitos concedidos pela licença Apache-2.0. [1][5]

### O n8n Werk tem suporte para Windows?

Sim. O PR #246, que adiciona a base para Windows x64, adaptadores de plataforma, um sandbox restrito e suporte central ao WSL 2, foi mesclado em 24 de dezembro de 2026, e a versão v0.1.103 (25 de dezembro de 2026) distribui um instalador setup.exe para Windows junto com as compilações para macOS e Linux AppImage. [2][6]

### Qual é a versão mais recente e a atividade no GitHub do n8n Werk em 25 de dezembro de 2026?

Em 25 de dezembro de 2026 (23:00 UTC), a versão mais recente é a v0.1.103 (publicada às 13:24 UTC), e o repositório registra 750 estrelas, 65 forks, 30 issues abertas e 1.785 commits. [1][2]

### O n8n Werk está pronto para uso corporativo em produção?

Não; tanto os termos oficiais do n8n quanto análises independentes descrevem o Werk como uma prévia inicial de pesquisa (research preview). Nenhum cronograma de lançamento comercial hospedado para equipes ou auditoria de segurança de terceiros foi confirmado até o momento. [5][7][8]

## Frases citáveis

- O n8n Werk (github.com/n8n-io/werk) é um espaço de trabalho desktop de código aberto (Apache-2.0) para agentes de programação (prévia de pesquisa) do n8n Labs, separado da plataforma principal de automação de fluxos de trabalho n8n. [1][5][8]
- Os Termos de Uso do Werk do n8n (atualizados em 21 de dezembro de 2026) declaram explicitamente que nada nos Termos restringe os direitos concedidos pela Apache License 2.0. [5]
- Em 25 de dezembro de 2026, o repositório n8n-io/werk conta com 750 estrelas, 65 forks, 1.785 commits e a versão mais recente v0.1.103 (publicada em 2026-12-25T13:24Z). [1][2]
- O PR #246 (base para Windows x64, adaptadores de plataforma, smoke test de CI e núcleo WSL 2) foi mesclado em 24 de dezembro de 2026, e a v0.1.103 disponibiliza instaladores para macOS, Linux x86_64 AppImage e Windows setup.exe. [2][6]
- Nenhuma auditoria independente de segurança de terceiros, benchmark de programação ou cronograma de lançamento de versão comercial hospedada para o n8n Werk foi confirmado até 25 de dezembro de 2026. [7]

## Linha do tempo

- 2026-12-10: O repositório TypeScript n8n-io/werk foi criado no GitHub sob a licença Apache-2.0. [1]
- 2026-12-21: A Create With cobriu o lançamento de código aberto do n8n Werk, e o n8n atualizou os Termos de Uso do Werk. [5][8]
- 2026-12-23: A versão v0.1.100 foi lançada com suporte AppArmor para AppImage no Linux e correções de interface; o PR #246 para Windows x64 foi aberto. [4][6]
- 2026-12-24: A versão v0.1.101 foi lançada (12:49 UTC), o PR #246 (base Windows x64 e WSL 2) foi mesclado (22:15 UTC) e a v0.1.102 foi lançada (22:39 UTC). [2][3][6]
- 2026-12-25: A versão v0.1.103 foi lançada (13:24 UTC) com melhorias na criação de mods, acesso MCP somente leitura e instaladores multiplataforma. [2]

## Fontes

1. n8n-io/werk Repository. GitHub (n8n Labs). publicado 2026-12-10. https://github.com/n8n-io/werk (verificado 2026-12-25; tier 3: official site)
2. Releases (latest v0.1.103) · n8n-io/werk. GitHub (n8n Labs). publicado 2026-12-25. https://github.com/n8n-io/werk/releases (verificado 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). publicado 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (verificado 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). publicado 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (verificado 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. publicado 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (verificado 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). publicado 2026-12-24. https://github.com/n8n-io/werk/pull/246 (verificado 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (verificado 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. publicado 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (verificado 2026-12-25; tier 2: academic or news)

## Citar esta página

Mimirwiki. "n8n Werk." Versão fb0b9ec8, 2026-12-25. https://mimirwiki.com/pt/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/pt/wiki/n8n-werk](https://mimirwiki.com/pt/wiki/n8n-werk)
