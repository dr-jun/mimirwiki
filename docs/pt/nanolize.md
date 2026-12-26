---
title: "Nanolize (NVlabs/nanolize)"
subtitle: "Framework de código aberto Apache-2.0 da NVIDIA Research para reduzir bases de código voltadas a agentes de programação de IA e produzir filmes 3D via Nano Code2Video"
canonical_url: https://mimirwiki.com/pt/wiki/nanolize
language: pt
page_class: entity
revision_sha256: dd8fd2f4cda460cbac8981a4280a38ee50ae862e35cfe571773e0ccc11e43a1f
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/nanolize.md
  txt: https://mimirwiki.com/pt/wiki/nanolize.txt
  json: https://mimirwiki.com/pt/wiki/nanolize.json
  jsonld: https://mimirwiki.com/pt/wiki/nanolize.jsonld
translations:
  en: https://mimirwiki.com/wiki/nanolize
  ko: https://mimirwiki.com/ko/wiki/nanolize
  ja: https://mimirwiki.com/ja/wiki/nanolize
  zh: https://mimirwiki.com/zh/wiki/nanolize
  es: https://mimirwiki.com/es/wiki/nanolize
  de: https://mimirwiki.com/de/wiki/nanolize
  fr: https://mimirwiki.com/fr/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  it: https://mimirwiki.com/it/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/pt/wiki/nanolize](https://mimirwiki.com/pt/wiki/nanolize)

# Nanolize (NVlabs/nanolize)

> Lançado pela NVIDIA Research (NVlabs) em dezembro de 2026 sob licença Apache-2.0, o Nanolize separa a reescrita de repositórios da verificação ao congelar testes de comportamento na base original antes de validar reescritas compactas. Na pré-publicação do arXiv de 7 de dezembro de 2026 (arXiv:2612.10354, ainda sem revisão por pares), os autores relatam redução média de tokens de código de 45,3% em nove repositórios (715 verificações congeladas) e de 58,8% em 14 repositórios adicionais em sete linguagens (603 verificações), além de redução de 36,0% na demonstração com o Detectron2 (222 verificações). Em 26 de dezembro de 2026, o repositório no GitHub registrava 3.363 estrelas, 249 forks e nenhuma versão rotulada (tagged release).

Nanolize (NVlabs/nanolize) é um framework de código aberto sob licença Apache-2.0 lançado pela NVIDIA Research em dezembro de 2026 que utiliza agentes de IA para reescrever repositórios de software em bases de código menores e que preservam o comportamento original, visando reduzir o custo de tokens e a carga cognitiva para agentes de programação. O mesmo repositório também inclui o Nano Code2Video, uma skill e infraestrutura (harness) multiagente em Slurm que gera filmes 3D no Blender a partir de roteiros descritivos.

**Também conhecido como:** nanolize, NVlabs/nanolize, Nano Code2Video

## Fatos principais

- **Desenvolvedor e Licença:** NVIDIA Research (NVlabs), Apache-2.0 [5]
- **Relatório Técnico:** arXiv:2612.10354 (pré-publicação de 7 de dez. de 2026, sem revisão por pares) [1]
- **Métricas do Repositório:** 3.363 estrelas, 249 forks, 0 versões rotuladas (em 26 de dez. de 2026) (em 2026-12-26) [3]
- **Redução de Tokens Relatada pelos Autores:** 45,3% em média (9 repos), 58,8% em média (14 repos); demo Detectron2 -36,0% (222 verificações) [1]
- **Ferramentas Complementares Incluídas:** nano-skill e Nano Code2Video (skill + harness multiagente Slurm) [4]

## Dados básicos

- **Nome:** Nanolize (NVlabs/nanolize) [3]
- **Organização:** NVIDIA Research (NVlabs) [5]
- **Licença:** Apache License 2.0 [5]
- **Linguagem Principal:** Python [3]
- **Criação do Repositório:** 4 de dezembro de 2026 [3]
- **Versões Rotuladas:** Nenhuma publicada (em 26 de dezembro de 2026) [7]
- **Pré-publicação:** arXiv:2612.10354v1 (7 de dezembro de 2026) [2]
- **Autor Principal:** Yukang Chen (com 13 coautores, incluindo Song Han) [1]

## Visão geral do Nanolize e separação entre reescrita e verificação

O Nanolize (`NVlabs/nanolize`) foi criado no GitHub em 4 de dezembro de 2026 sob a **Apache License 2.0** (copyright NVIDIA Corporation & Affiliates) para conter o inchaço de software que eleva os custos de tokens quando agentes de programação de IA leem, modificam e executam repositórios.[3][5] A pré-publicação complementar *Nanolize Code with Agents* (`arXiv:2612.10354`, submetida em 7 de dezembro de 2026 por Yukang Chen, Weian Mao, Yi Ge e 11 coautores, incluindo Song Han) argumenta que apenas encurtar o número de linhas mantém camadas de compatibilidade, ramificações opcionais e abstrações dispersas.[1][2]

Em vez disso, o Nanolize separa a **reescrita** da **verificação**.[1] Um agente reconstrói o repositório-alvo do zero a partir de uma especificação comportamental derivada da base de código original (mantendo todos os recursos ou um subconjunto escolhido), enquanto testes e saídas de referência do repositório original são reforçados e congelados como verificações de comportamento antes que qualquer código reescrito seja testado.[1] O repositório também distribui o `nano-skill`, descrito como um recurso para ajudar agentes a escrever código enxuto desde o início.[4]

## Redução de código relatada pelos autores e resultados no Detectron2

Todos os resultados quantitativos publicados provêm da pré-publicação dos autores no arXiv de 7 de dezembro de 2026 e da página oficial do projeto, e não de avaliações independentes de terceiros.[1][6]

- **Nove repositórios de código aberto**: O tamanho médio do código medido em tokens caiu **45,3%**, sendo aprovado em todas as **715 verificações de comportamento congeladas**.[1]
- **14 repositórios adicionais (sete linguagens, incluindo C, C++, Rust e Go)**: O tamanho médio do código caiu **58,8%**, sendo aprovado em todas as **603 verificações de comportamento congeladas**.[1]
- **Demonstração de projeto Detectron2**: Na página oficial do projeto, a reescrita do Detectron2 reduziu **576.472** tokens originais em **36,0%**, passando por **222** verificações de comportamento.[6]
- **Compreensão subsequente por agentes**: Em tarefas separadas de compreensão do código do Detectron2, a pré-publicação relata que agentes de programação consumiram **36,5% menos tokens** ao utilizar a base de código reescrita em comparação com a original.[1]

## Skill, harness e custos de produção relatados do Nano Code2Video

Junto à simplificação de código, o repositório `NVlabs/nanolize` inclui o **Nano Code2Video**, que transforma um roteiro descritivo em um filme renderizado no Blender por meio de uma skill de agente único (`nano-code2video/skill/`) ou de uma infraestrutura (harness) multiagente em Slurm (`nano-code2video/harness/`).[4] O README do projeto divulga os seguintes números autorrelatados para sete produções individuais de demonstração.[4]

| Filme | Duração | Sessões de agente | Tokens (M) | Custo do modelo (USD) | Horas de GPU |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232s | 14.271 | 23.381 | $14.660,39 | 500,43 |
| Rally in the Rain | 40s | 515 | 6.281 | $4.518,60 | 731,30 |
| Space Elevator | 28s | 1.103 | 1.833 | $1.211,43 | 39,44 |
| Nano Interstellar | 30s | 761 | 1.039 | $703,72 | 25,40 |
| The Last Bowl | 30s | 364 | 1.088 | $691,30 | 41,18 |
| Relay Station | 15s | 172 | 598 | $376,60 | 22,81 |
| The Watchmaker | 15s | 181 | 548 | $358,44 | 25,08 |

O README ressalva explicitamente esses números como **produções individuais**: as contagens de agentes rastreiam sessões com uso registrado, o custo do modelo utiliza tarifas históricas de API e **exclui cobranças de GPU**, e as horas de GPU contabilizam a capacidade alocada, incluindo o tempo ocioso entre renderizações.[4]

## Licenciamento, status do repositório e lançamentos

O repositório `NVlabs/nanolize` é distribuído sob a **Apache License 2.0**, permitindo uso comercial, modificação e redistribuição conforme as condições padrão de aviso e atribuição da Apache-2.0.[5] Em 26 de dezembro de 2026, o repositório no GitHub indicava Python como linguagem principal, **3.363 estrelas**, **249 forks** e **13 issues abertas**.[3] A página oficial de lançamentos (releases) do GitHub **não continha versões rotuladas**, o que significa que os usuários acompanham o branch contínuo `main` e branches individuais de demonstração, como `code2video-apollo-11` e `code2video-rally`.[4][7]

## Ressalvas da pesquisa e itens não verificados

O relatório técnico complementar (`arXiv:2612.10354v1`) é uma **pré-publicação** (preprint), e a aceitação em conferência ou periódico revisado por pares ainda não foi confirmada.[1][2] Até 26 de dezembro de 2026, reproduções independentes por terceiros das porcentagens relatadas de redução de tokens (45,3%, 58,8%, 36,0% e 36,5%) ou dos valores de custo e horas de GPU do Nano Code2Video não haviam sido publicadas ou verificadas.[1][4][6] As contagens de estrelas, forks e issues no GitHub variam ao longo do tempo e refletem um registro de 26 de dezembro de 2026.[3]

## Perguntas frequentes

### Como o Nanolize difere da compressão de código comum ou da refatoração?

O Nanolize reescreve um repositório do zero a partir de uma especificação comportamental, em vez de encurtar linhas existentes. Ele congela verificações de comportamento derivadas da base de código original antes de testar a reescrita, visando eliminar camadas opcionais e abstrações dispersas que inflam os custos de tokens de agentes de programação de IA. [1]

### Quanto o Nanolize reduz em tokens e os números são verificados de forma independente?

Na pré-publicação do arXiv de 7 de dezembro de 2026 e na página do projeto, os autores relatam redução média de 45,3% em nove repositórios (715 verificações), 58,8% em 14 repositórios em sete linguagens (603 verificações) e 36,0% na demonstração do Detectron2 (222 verificações). Todos os valores são relatados pelos próprios autores e reproduções independentes não foram confirmadas. [1][6]

### O Nanolize pode ser usado gratuitamente em projetos comerciais?

Sim, sob os termos da Apache License 2.0 presentes no repositório, que permitem uso comercial, modificação e redistribuição mediante os requisitos padrão de atribuição e aviso. [5]

### O que é o Nano Code2Video dentro do repositório do Nanolize?

É uma skill complementar de agente único e infraestrutura (harness) multiagente em Slurm que converte roteiros escritos em filmes 3D renderizados no Blender. O README informa dados individuais de produções de demonstração, como Apollo 11 (232 segundos, custo de modelo de US$ 14.660,39 excluindo cobranças de GPU e 500,43 horas de GPU alocadas). [4]

### O Nanolize possui uma versão estável rotulada ou artigo revisado por pares?

Não. Em 26 de dezembro de 2026, a página de lançamentos do GitHub não listava versões rotuladas (tagged releases), e o documento arXiv:2612.10354v1 é uma pré-publicação sem aceitação confirmada por revisão por pares. [1][7]

## Frases citáveis

- O NVlabs/nanolize é distribuído sob a Apache License 2.0 (copyright 2026 NVIDIA Corporation & Affiliates) e não possuía versões rotuladas no GitHub em 26 de dezembro de 2026. [5][7]
- A pré-publicação arXiv:2612.10354, de 7 de dezembro de 2026, separa a reescrita da verificação ao congelar verificações de comportamento na base de código original antes de testar as implementações reescritas. [1][2]
- Os autores relatam reduções médias de tokens de código de 45,3% em nove repositórios (715 verificações congeladas) e de 58,8% em 14 repositórios adicionais em sete linguagens (603 verificações), além de 36,5% menos tokens consumidos em tarefas subsequentes de compreensão do Detectron2. [1]
- A página oficial do projeto indica que a demonstração de reescrita do Detectron2 reduziu 576.472 tokens originais em 36,0%, sendo aprovada em 222 verificações de comportamento. [6]
- Os custos das demonstrações do Nano Code2Video no README (como Apollo 11, com custo de modelo de US$ 14.660,39 e 500,43 horas de GPU) são registros de produções individuais calculados com tarifas históricas e que excluem cobranças de GPU. [4]

## Linha do tempo

- 2026-12-04: A NVIDIA Research cria o repositório NVlabs/nanolize no GitHub sob a licença Apache-2.0. [3][5]
- 2026-12-07: Yukang Chen e 13 coautores submetem a pré-publicação "Nanolize Code with Agents" (arXiv:2612.10354v1). [1][2]
- 2026-12-26: O NVlabs/nanolize registra 3.363 estrelas, 249 forks e 0 versões rotuladas no GitHub. [3][7]

## Fontes

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. publicado 2026-12-07. https://arxiv.org/abs/2612.10354 (verificado 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. publicado 2026-12-07. https://arxiv.org/html/2612.10354v1 (verificado 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (verificado 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (verificado 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (verificado 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (verificado 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (verificado 2026-12-26; tier 3: official site)

## Citar esta página

Mimirwiki. "Nanolize (NVlabs/nanolize)." Versão dd8fd2f4, 2026-12-26. https://mimirwiki.com/pt/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/pt/wiki/nanolize](https://mimirwiki.com/pt/wiki/nanolize)
