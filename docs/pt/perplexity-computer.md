---
title: "Perplexity Computer"
subtitle: "Suíte de agentes de IA de múltiplas etapas da Perplexity abrangendo orquestração em nuvem e execução local com o Portable Computer"
canonical_url: https://mimirwiki.com/pt/wiki/perplexity-computer
language: pt
page_class: entity
revision_sha256: bbc313bc62397ef891f07c8ca64b5d75dcf56bfdecb95e93ac35df62c36bc2c1
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/pt/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/pt/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/pt/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/pt/wiki/perplexity-computer](https://mimirwiki.com/pt/wiki/perplexity-computer)

# Perplexity Computer

> Em dezembro de 2026, a NVIDIA publicou uma postagem em seu blog corporativo detalhando sua implantação interna do Perplexity Computer em computação acelerada NVIDIA e modelos abertos Nemotron, relatando milhares de inscrições de funcionários em quatro dias. Enquanto o Perplexity Computer na nuvem roteia consultas complexas entre vários modelos em data centers, o Portable Computer (lançado para Windows em 14 de setembro de 2026) roda localmente com escalonamento mediante aprovação para mais de 15 modelos na nuvem ou busca na web.

Perplexity Computer é uma linha de produtos de agentes de tarefas de IA de múltiplas etapas desenvolvida pela Perplexity que combina pesquisa na web, manipulação de arquivos e fluxos de trabalho com aplicativos conectados. Ela inclui o Perplexity Computer hospedado na nuvem e o Portable Computer, um agente de desktop com prioridade local que executa modelos e orquestração em máquinas Windows e Linux compatíveis.

**Também conhecido como:** Perplexity Portable Computer, Portable Computer

## Fatos principais

- **Desenvolvedor:** Perplexity [1]
- **Edições do produto:** Perplexity Computer (nuvem); Portable Computer (local) [1]
- **Suporte a SO local:** Windows e Linux (Windows lançado em 14 de set de 2026) [2]
- **Pilha de hardware:** GPUs na nuvem da NVIDIA; DGX Spark, RTX Spark, GPUs RTX (em 2026-12-15) [5]
- **Modelos locais:** PPLX 27B, Qwen 27B localmente; integração com Nemotron (em 2026-12-15) [2]

## Dados básicos

- **Suíte de produtos:** Perplexity Computer [1]
- **Desenvolvedor:** Perplexity [1]
- **Categoria:** Agente de tarefas de IA de múltiplas etapas [1]
- **Edição local:** Portable Computer (Windows, Linux) [2]
- **Lançamento no Windows:** 14 de setembro de 2026 [3]
- **Escalonamento em nuvem:** Roteamento mediante aprovação para mais de 15 modelos em nuvem [2]
- **Parceiro de computação:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## Modo em nuvem do Perplexity Computer versus design local-first do Portable Computer

O Perplexity Computer estende a [Perplexity](https://mimirwiki.com/pt/wiki/perplexity) da busca de turno único para agentes de tarefas de múltiplas etapas capazes de coordenar pesquisa na web, arquivos locais, aplicativos conectados e fluxos de trabalho agendados.[1][2] Sua arquitetura divide o processamento de dados entre a execução hospedada na nuvem e a edição local-first **Portable Computer** (lançada para Windows em 14 de setembro de 2026 junto com suporte para Linux).[2][3][6]

| Dimensão | Perplexity Computer (Nuvem) | Portable Computer (Local-First) | Fonte |
| --- | --- | --- | --- |
| Ambiente de execução | Nuvem da Perplexity em GPUs NVIDIA (Dynamo, FlashInfer, CuTeDSL) | Máquina Windows ou Linux compatível (ex.: DGX Spark, RTX Spark, GPUs RTX) | [2][5][6] |
| Execução de modelos | Roteamento multimodelo entre modelos em nuvem | Executa harness de agente, orquestrador, planejador e PPLX 27B ou Qwen 27B localmente | [2][5] |
| Privacidade de dados e escalonamento | Controles de acesso corporativo gerenciados na nuvem | Mantém arquivos e etapas localmente por padrão; solicita aprovação do usuário antes de pesquisar na web ou rotear para mais de 15 modelos em nuvem | [2][5] |
| Automação recorrente | Orquestração de tarefas em nuvem | Suporta tarefas locais recorrentes agendadas na máquina do usuário | [2] |

## Implantação interna na NVIDIA e pilha de computação acelerada

Em uma postagem no blog corporativo em dezembro de 2026, a NVIDIA detalhou como o Perplexity Computer opera sobre computação acelerada NVIDIA e modelos abertos NVIDIA Nemotron tanto na nuvem quanto no desktop, e revelou que adotou a plataforma internamente em operações de campo, estratégia executiva, conformidade e fluxos de automação.[5] A NVIDIA informou que um lançamento interno global gerou milhares de inscrições de funcionários em quatro dias.[5]

Para equipes que priorizam execução local lidando com cargas sensíveis em ambiente interno, a NVIDIA observou que executar o Portable Computer em hardware DGX Spark e RTX Spark oferece inferência local com custo marginal zero e escalonamento híbrido opcional para modelos em nuvem quando uma pesquisa mais ampla é necessária.[5][6]

## Roteamento de modelos do Perplexity Computer e atualizações do Skills Marketplace

O registro de alterações da Perplexity de 21 de setembro de 2026 introduziu o Effort Mode, suporte ao GPT-6 Astra e um Skills Marketplace juntamente com atualizações contínuas do agente.[4] No Portable Computer, o orquestrador local solicita aprovação explícita do usuário (`Allow` ou `Deny`) sempre que uma única etapa precisa sair do dispositivo, como publicar um resumo no Slack ou consultar uma busca web em tempo real, retornando o resultado com recibos para a execução local.[2]

## Escopo de cobertura do Perplexity Computer e itens não verificados

Este artigo baseia-se na documentação oficial do produto e no registro de alterações da Perplexity, além das postagens do blog corporativo da NVIDIA de setembro e dezembro de 2026.[1][2][3][4][5][6]

Em 15 de dezembro de 2026, permanecem sem confirmação independente por terceiros a reprodução das declarações internas de produtividade da NVIDIA, a elegibilidade por nível de conta e faixas de preço por região, bem como benchmarks independentes de inferência local em diferentes configurações de GPUs de consumo.[2][5]

## Perguntas frequentes

### Como o processamento de dados difere entre o Perplexity Computer e o Portable Computer?

O Perplexity Computer na nuvem executa inferência multimodelo na infraestrutura em nuvem da Perplexity baseada em NVIDIA, enquanto o Portable Computer executa o harness de agente, o orquestrador e modelos da classe 27B localmente no Windows ou Linux e solicita aprovação do usuário antes de acionar busca web externa ou modelos em nuvem. [2][5]

### Quais modelos locais e sistemas operacionais o Portable Computer suporta?

A página do produto da Perplexity lista suporte para Windows (lançado em 14 de setembro de 2026) e Linux, executando os modelos locais PPLX 27B ou Qwen 27B com integração ao Nemotron e escalonamento opcional para mais de 15 modelos em nuvem. [2][3][6]

### Como a NVIDIA está usando o Perplexity Computer internamente?

Em dezembro de 2026, a NVIDIA relatou a implantação interna do Perplexity Computer nas equipes de operações, estratégia, conformidade e automação em GPUs em nuvem NVIDIA e sistemas locais DGX Spark/RTX Spark, registrando milhares de inscrições de funcionários em quatro dias. [5]

### O Portable Computer pode acessar a web ou aplicativos externos como o Slack?

Sim, mediante aprovação: o orquestrador local faz uma pausa e pede ao usuário para permitir ou negar qualquer etapa individual que envie dados para aplicativos externos ou execute busca web ao vivo, mantendo as demais etapas no dispositivo local. [2]

## Frases citáveis

- Perplexity Computer é a linha de produtos de agentes de tarefas de IA de múltiplas etapas da Perplexity composta por execução hospedada na nuvem e pelo agente de desktop local-first Portable Computer. [1][2]
- O Portable Computer foi lançado no Windows em 14 de setembro de 2026 com suporte ao Linux, executando modelos 27B locais e orquestração com escalonamento mediante aprovação para mais de 15 modelos em nuvem. [2][3][6]
- A NVIDIA relatou em dezembro de 2026 que o Perplexity Computer roda em computação acelerada NVIDIA e modelos abertos Nemotron e atraiu milhares de inscrições internas de funcionários da NVIDIA em quatro dias. [5]
- O registro de alterações da Perplexity de 21 de setembro de 2026 adicionou o Effort Mode, suporte ao GPT-6 Astra e um Skills Marketplace. [4]

## Linha do tempo

- 2026-09-14: Perplexity e NVIDIA anunciam a disponibilidade do Portable Computer para PCs Windows equipados com NVIDIA RTX. [3][6]
- 2026-09-21: A Perplexity lança o Effort Mode, a integração com o GPT-6 Astra e o Skills Marketplace em seu registro de alterações de produto. [4]
- 2026-12-08: A NVIDIA publica uma postagem no blog detalhando a pilha de computação acelerada NVIDIA do Perplexity Computer e sua implantação interna na NVIDIA. [5]

## Fontes

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (verificado 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (verificado 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. publicado 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (verificado 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. publicado 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (verificado 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. publicado 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (verificado 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. publicado 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (verificado 2026-12-15; tier 3: official site)

## Citar esta página

Mimirwiki. "Perplexity Computer." Versão bbc313bc, 2026-12-15. https://mimirwiki.com/pt/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/pt/wiki/perplexity-computer](https://mimirwiki.com/pt/wiki/perplexity-computer)
