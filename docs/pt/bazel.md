---
title: "Bazel"
subtitle: "Sistema de compilação e testes multilíngue de código aberto derivado da ferramenta interna Blaze do Google"
canonical_url: https://mimirwiki.com/pt/wiki/bazel
language: pt
page_class: entity
revision_sha256: a126d4613dfa96d3e98fcc097af00fb502916193ed0e7a4174389b94673a9099
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/bazel.md
  txt: https://mimirwiki.com/pt/wiki/bazel.txt
  json: https://mimirwiki.com/pt/wiki/bazel.json
  jsonld: https://mimirwiki.com/pt/wiki/bazel.jsonld
translations:
  en: https://mimirwiki.com/wiki/bazel
  ko: https://mimirwiki.com/ko/wiki/bazel
  ja: https://mimirwiki.com/ja/wiki/bazel
  zh: https://mimirwiki.com/zh/wiki/bazel
  es: https://mimirwiki.com/es/wiki/bazel
  de: https://mimirwiki.com/de/wiki/bazel
  fr: https://mimirwiki.com/fr/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  it: https://mimirwiki.com/it/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/pt/wiki/bazel](https://mimirwiki.com/pt/wiki/bazel)

# Bazel

> O Bazel automatiza builds e testes em grandes monorepos e projetos multirrepositório em linguagens como Java, C++, Go, Android e iOS no Linux, macOS e Windows. Seu modelo duplo combina lançamentos contínuos quinzenais (Bazel 10) com suporte de longo prazo (LTS), liderado pela versão LTS Ativa 9.4.0 (suportada até dezembro de 2028) e pelas versões em Manutenção 8.9.0 e 7.7.3; em outubro de 2026, a BazelCon também anunciou a BUILD Foundation, neutra em relação a fornecedores, sob a Linux Foundation. Na issue #32824 do GitHub (19 de novembro de 2026), mantenedores apresentaram o Project Skymetal, uma migração incremental de Java para Rust visando eliminar a JVM. Com base em protótipos iniciais para builds intensivos em cache remoto, a proposta define metas (não resultados alcançados) de 50%+ de redução no pico de RSS e 25%+ de CPU e tempo total, sem data de conclusão confirmada.

O Bazel é uma ferramenta de código aberto para automação de compilação (build) e testes de software, lançada originalmente pelo Google e derivada de seu sistema interno de compilação, o Blaze. Licenciado sob a Apache-2.0 e escrito principalmente em Java, oferece suporte a compilações multilíngues e multiplataforma utilizando arquivos de configuração em Starlark, análise incremental de dependências, armazenamento em cache e execução remota.

**Também conhecido como:** bazelbuild/bazel, Project Skymetal

## Fatos principais

- **Licença:** Apache-2.0 [6]
- **Linguagem principal:** Java (arquivos BUILD escritos em Starlark) [2]
- **Versão LTS ativa:** Bazel 9.4.0 (fim do suporte em dez. de 2028) (em 2026-12-27) [4]
- **Repositório no GitHub:** 26.251 estrelas / 4.750 forks (criado em 12 de junho de 2014) (em 2026-12-27) [6]
- **Metas do Project Skymetal:** 50%+ de economia no pico de RSS, 25%+ em CPU/tempo total (metas, não alcançadas) (em 2026-12-27) [7]

## Dados básicos

- **Projeto:** Bazel (bazelbuild/bazel) [5]
- **Linhagem interna:** Google Blaze [3]
- **Linguagem de build:** Starlark [2]
- **Licença:** Apache-2.0 [6]
- **Linguagem principal de implementação:** Java [6]
- **Plataformas:** Linux, macOS, Windows [1]
- **Criação do repositório:** 12 de junho de 2014 [6]
- **Linhas LTS suportadas:** 9.4.0 (Ativa), 8.9.0 e 7.7.3 (Manutenção) [4]

## Visão geral, linhagem do Blaze e recursos principais

O **Bazel** é uma ferramenta de código aberto de compilação e testes que executa compiladores, vinculadores (linkers) e empacotadores em bases de código multilíngues e multiplataforma, variando de projetos pequenos a monorepos massivos.[1][3] Ele evoluiu a partir da ferramenta interna de compilação do Google, o **Blaze**, cujo nome ainda aparece em partes da base de código, embora a documentação do projeto peça aos usuários que se refiram à ferramenta de código aberto como Bazel.[3] Seu repositório no GitHub (`bazelbuild/bazel`) foi criado em **12 de junho de 2014**, possui a licença **Apache-2.0**, é implementado principalmente em **Java** e registrava **26.251 estrelas**, **4.750 forks** e **2.549 issues e pull requests abertos** em 27 de dezembro de 2026.[5][6]

Os conceitos fundamentais no fluxo de trabalho do Bazel incluem:[1][2][3]

- **Arquivos BUILD em Starlark:** Os desenvolvedores declaram alvos de compilação (build targets), entradas, dependências e regras de compilação em arquivos `BUILD` usando **Starlark**, uma linguagem de extensão específica de domínio projetada para configurações determinísticas e estruturadas.[2]
- **Pipeline de compilação em três fases:** O Bazel carrega os arquivos `BUILD` relevantes, analisa entradas e dependências para construir um grafo de ações e executa as ações de compilação reconstruindo apenas os alvos afetados de forma incremental.[1][2]
- **Armazenamento em cache e execução remota:** O cache local e distribuído integrado, somado à execução remota opcional, permite que as equipes transfiram compilações e testes para clusters de compilação remotos em **Linux, macOS e Windows**.[1][3]
- **Regras multilíngues:** Regras nativas e mantidas pela comunidade abrangem linguagens e ecossistemas como **Java, C++, Go, Android e iOS**.[1][3]

## Modelo de lançamento e versões suportadas

Desde o Bazel 4.0, o projeto mantém duas linhas paralelas de lançamento: **lançamentos contínuos** (rolling releases), gerados aproximadamente a cada duas semanas (alinhados com a linha de base interna do Blaze no Google, sem backports), e **lançamentos de suporte de longo prazo (LTS)**.[4]

| Linha | Estágio de suporte | Última versão | Fim do suporte |
| --- | --- | --- | --- |
| **Bazel 10** | Contínua (Rolling) | Página de rolling release | N/D [4] |
| **Bazel 9** | **Ativa** | **`9.4.0`** | **Dezembro de 2028** [4] |
| **Bazel 8** | Manutenção | `8.9.0` | Dezembro de 2027 [4] |
| **Bazel 7** | Manutenção | `7.7.3` | Dezembro de 2026 [4] |
| **Bazel 6 / 5 / 4** | Descontinuada | `6.6.0` / `5.4.1` / `4.2.4` | Dez. 2025 / Jan. 2025 / Jan. 2024 [4] |

## BUILD Foundation e BazelCon 2026

Na **BazelCon 2026** em Amsterdã (que reuniu mais de 500 engenheiros de build, segundo o resumo de 20 de outubro da EngFlow), os palestrantes anunciaram a **BUILD Foundation** sob a **Linux Foundation** para oferecer uma estrutura neutra em relação a fornecedores, voltada ao financiamento de ferramentas para desenvolvedores e à coordenação de roteiros de longo prazo do ecossistema ao lado da equipe principal do Bazel no Google.[8][9]

Os resumos da conferência também destacaram mudanças nas cargas de trabalho de desenvolvimento: múltiplos agentes paralelos de programação por IA executando dentro de worktrees do Git iniciam servidores Bazel simultâneos, intensificando a pressão sobre memória e CPU tanto em máquinas locais quanto em sistemas de integração contínua (CI).[8][9]

## Project Skymetal: proposta de migração incremental para Rust

Em **19 de novembro de 2026**, o mantenedor do Bazel `meisterT` abriu a issue **`#32824`** no GitHub (*Project Skymetal: Incrementally Porting Bazel from Java to Rust*, com 10 comentários até 27 de dezembro de 2026), detalhando um plano exploratório de migração incremental revelado originalmente na BazelCon 2026.[7][8] A proposta busca uma conversão que preserve majoritariamente o comportamento atual, mantendo intactas a Build API e a semântica da linguagem Starlark, com o objetivo de eventualmente **remover a JVM por completo**, eliminando a latência de inicialização, **150 a 300 MB de metaspace** e a sobrecarga de ponte entre dois heaps (dual-heap bridging).[7]

Com base em protótipos iniciais, a proposta estabelece **metas** (e não resultados já alcançados ou entregues em produção) para compilações em que a maioria das ações atinge o cache remoto:[7]

- **Meta de memória:** **50%+ de economia no pico de RSS do processo** (meta, ainda não alcançada).[7]
- **Meta de desempenho:** **25%+ de redução de CPU e tempo total decorrido (wall-time)** (meta, ainda não alcançada), acumulando ganhos conforme subsistemas adicionais forem migrados.[7]

A issue explica por que o **Rust** e um design **incremental no mesmo processo (in-process)** foram escolhidos em detrimento de outras alternativas: **Go** mantém sobrecarga de coleta de lixo (garbage collection) em grandes heaps e fluxos intensivos em Protocol Buffers; **Zig** foi avaliado como ainda não suficientemente estável para a escala e a longevidade do Bazel; e **C++** complica a avaliação concorrente do grafo acíclico dirigido (DAG) do Skyframe devido a riscos de condições de corrida de dados (data races) e gerenciamento de tempo de vida.[7] O Rust oferece liberação determinística de memória e segurança de threads e memória em tempo de compilação, além de aproveitar projetos anteriores como **`buck2`** e **`starlark-rust`**.[7] Citando vinte anos da **Lei de Hyrum** (Hyrum's Law) acumulados em regras de compilação e integrações, a equipe rejeitou uma reescrita do zero para que o código em Java possa servir como um oráculo contínuo, entregando fatias convertidas sob **feature flags em níveis** e compartilhando tipos fundamentais como `PathFragment` por meio de um **layout de memória fora do heap (off-heap) `#[repr(C)]` de cópia única**, lido diretamente no local por ambas as linguagens.[7]

Em 27 de dezembro de 2026, o Project Skymetal permanece como uma **proposta de acompanhamento em aberto**, sem cronograma de conclusão confirmado, sem decisão sobre quando iniciar a migração do próprio motor Skyframe e sem benchmarks de produção de ponta a ponta verificados.[7]

## Perguntas frequentes

### Para que serve o Bazel?

O Bazel é uma ferramenta de código aberto para automação de compilação e testes derivada do sistema interno Blaze do Google. Ele suporta compilações incrementais, armazenáveis em cache e executáveis remotamente em linguagens como Java, C++, Go, Android e iOS no Linux, macOS e Windows. [1][3]

### Em qual linguagem os arquivos BUILD do Bazel são escritos?

Os arquivos BUILD do Bazel e as regras personalizadas de compilação são escritos em Starlark, uma linguagem de extensão estruturada e específica de domínio. [2]

### Quais versões do Bazel são suportadas atualmente?

O Bazel 9.4.0 é a versão LTS Ativa (suportada até dezembro de 2028), enquanto o Bazel 8.9.0 (até dezembro de 2027) e o Bazel 7.7.3 (até dezembro de 2026) estão em Manutenção. O Bazel 10 opera na linha quinzenal de lançamentos contínuos (rolling releases). [4]

### O que é o Project Skymetal?

O Project Skymetal é uma proposta do Bazel (issue #32824 do GitHub, aberta em 19 de novembro de 2026) para migrar o Bazel incrementalmente de Java para Rust no mesmo processo (in-process), preservando a Build API e a semântica de Starlark com o objetivo de eventualmente eliminar a JVM. [7]

### O Project Skymetal já alcançou 50% de economia de memória e 25% de CPU?

Não. Na issue #32824 do GitHub, a economia de 50%+ no pico de RSS do processo e as reduções de 25%+ em CPU e tempo total (wall-time) são explicitamente declaradas como metas baseadas em protótipos iniciais para compilações intensivas em cache remoto, e não como resultados de produção alcançados. Nenhuma data de conclusão foi confirmada. [7]

### Por que a proposta do Bazel escolheu Rust em vez de Go, Zig ou C++?

A issue #32824 aponta que Go mantém sobrecarga de coleta de lixo (GC) em grandes heaps, Zig foi considerado ainda não suficientemente estável para a escala dessa base de código e C++ traz riscos de corrida de dados e tempo de vida na avaliação concorrente do DAG do Skyframe. O Rust oferece liberação determinística, segurança em tempo de compilação e referências prévias como buck2 e starlark-rust. [7]

## Frases citáveis

- O Bazel é uma ferramenta de compilação e testes de código aberto sob licença Apache-2.0 derivada do sistema interno Blaze do Google, utilizando Starlark para arquivos BUILD e regras. [2][3][6]
- Em 27 de dezembro de 2026, o repositório bazelbuild/bazel no GitHub (criado em 12 de junho de 2014) contava com 26.251 estrelas, 4.750 forks e 2.549 issues e pull requests abertos, tendo Java como sua linguagem principal. [6]
- A matriz de suporte do Bazel lista o Bazel 10 como Contínuo (Rolling), o Bazel 9.4.0 como LTS Ativo (fim do suporte em dez. de 2028), o Bazel 8.9.0 como Manutenção (fim do suporte em dez. de 2027) e o Bazel 7.7.3 como Manutenção (fim do suporte em dez. de 2026). [4]
- Na BazelCon 2026 em Amsterdã, a BUILD Foundation da Linux Foundation foi anunciada como uma organização neutra em relação a fornecedores para financiamento e coordenação do ecossistema. [8][9]
- A issue #32824 do GitHub (Project Skymetal, aberta em 19 de novembro de 2026) propõe uma migração incremental no mesmo processo de Java para Rust visando remover eventualmente a JVM (incluindo 150 a 300 MB de metaspace) sem alterar a Build API ou a semântica do Starlark. [7]
- O Project Skymetal define metas (não resultados alcançados) de 50%+ de economia no pico de RSS do processo e 25%+ de redução de CPU e tempo total (wall-time) em compilações com uso intensivo de cache remoto, com base em prototipagem inicial. [7]
- O Project Skymetal utiliza um layout de memória fora do heap (off-heap) #[repr(C)] de cópia única (como PathFragment) compartilhado entre Java e Rust durante a migração sob feature flags estruturadas em níveis. [7]

## Linha do tempo

- 2014-06-12: O repositório bazelbuild/bazel no GitHub é criado. [6]
- 2026-10-20: A EngFlow publica seu resumo da BazelCon 2026 cobrindo o anúncio da BUILD Foundation e a exploração inicial do Skymetal pelo Google. [8]
- 2026-10-21: O blog System/5, de Julio Merino, publica um resumo da BazelCon 2026 destacando a BUILD Foundation, a sobrecarga de concorrência gerada por agentes de IA e o Project Skymetal. [9]
- 2026-11-19: O mantenedor do Bazel meisterT abre a issue #32824 no GitHub detalhando o plano de migração incremental de Java para Rust e as metas de desempenho do Project Skymetal. [7]
- 2026-12-27: A issue #32824 no GitHub recebe uma atualização (10 comentários no total); o repositório bazelbuild/bazel registra 26.251 estrelas e 4.750 forks. [6][7]

## Fontes

1. Bazel official homepage. Bazel Project. https://bazel.build/ (verificado 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (verificado 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (verificado 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (verificado 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (verificado 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (verificado 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). publicado 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (verificado 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. publicado 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (verificado 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). publicado 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (verificado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "Bazel." Versão a126d461, 2026-12-27. https://mimirwiki.com/pt/wiki/bazel
---

Canonical page: [https://mimirwiki.com/pt/wiki/bazel](https://mimirwiki.com/pt/wiki/bazel)
