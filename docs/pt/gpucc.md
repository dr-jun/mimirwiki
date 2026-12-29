---
title: "gpucc"
subtitle: "Um compilador C experimental executado em uma GPU NVIDIA"
canonical_url: https://mimirwiki.com/pt/wiki/gpucc
language: pt
page_class: entity
revision_sha256: ce1afc0eaa596013c39c1f604f5ca0e667a63d3d2a48d3877cf63ff4e2e75a7e
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gpucc.md
  txt: https://mimirwiki.com/pt/wiki/gpucc.txt
  json: https://mimirwiki.com/pt/wiki/gpucc.json
  jsonld: https://mimirwiki.com/pt/wiki/gpucc.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpucc
  ko: https://mimirwiki.com/ko/wiki/gpucc
  ja: https://mimirwiki.com/ja/wiki/gpucc
  zh: https://mimirwiki.com/zh/wiki/gpucc
  es: https://mimirwiki.com/es/wiki/gpucc
  de: https://mimirwiki.com/de/wiki/gpucc
  fr: https://mimirwiki.com/fr/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  it: https://mimirwiki.com/it/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gpucc](https://mimirwiki.com/pt/wiki/gpucc)

# gpucc

> O gpucc é um compilador C experimental de código aberto executado em GPUs NVIDIA que compilou o kernel Linux 6.12.6, com 1,46 milhão de linhas, em 0,57 segundo em testes do desenvolvedor em uma RTX 3090 já aquecida (1,10 segundo na inicialização a frio), contra 27,60 segundos com o gcc -O2. Como o gpucc realiza otimização mínima (nível -O0 a -O1), seus programas compilados rodam de 2 a 7 vezes mais devagar que o gcc -O2 em laços intensivos em computação. O desenvolvedor alerta para não usar o gpucc em compilações de produção.

O gpucc é um compilador C de código aberto que converte código-fonte C em código de máquina executável em uma unidade de processamento gráfico (GPU) da NVIDIA. O usuário do GitHub kklemon publicou o projeto em 25 de dezembro de 2026 sob a licença MIT.

**Também conhecido como:** compilador gpucc, kklemon/gpucc

## Fatos principais

- **Desenvolvedor e lançamento:** Usuário do GitHub kklemon (criado em 25 de dezembro de 2026; licença MIT) (em 2026-12-27) [3]
- **Compilação do Linux 6.12.6 SMP:** 567 ms com daemon aquecido / 1,10 s na inicialização a frio (RTX 3090) [2]
- **Comparação de referência:** 27,60 s com gcc 13.3.0 -O2 -j32 (EPYC 7H12 com 31 vCPUs) [2]
- **Velocidade do binário compilado:** 2x a 7x mais lento que gcc -O2 em laços intensivos em computação [1]
- **Requisitos:** Linux (x86_64), GPU NVIDIA, CUDA Toolkit (nvcc), cc/gcc [1]
- **Estado de maturidade:** Prova de conceito experimental inicial; não indicado para produção [1]

## Dados básicos

- **Nome do projeto:** gpucc (kklemon/gpucc) [1]
- **Tipo:** Compilador C experimental hospedado em GPU [1]
- **Primeira publicação:** 2026-12-25 (última atualização em 2026-12-27) [3]
- **Licença:** Licença MIT [3]
- **Implementação:** CUDA (gera arquivos-objeto ELF64 x86-64) [1]
- **SO necessário:** Linux (x86_64) [1]
- **Hardware necessário:** GPU NVIDIA com CUDA Toolkit (nvcc) [1]
- **Linux 6.12.6 SMP (1,46 milhão de linhas):** 567 ms aquecido / 1,10 s a frio (teste do desenvolvedor) [2]
- **Prontidão para produção:** Experimental; o desenvolvedor desaconselha o uso em produção [1]

## O que é o gpucc

Um compilador traduz o código-fonte escrito por pessoas em instruções de máquina que um computador consegue executar. O gpucc é um compilador C de código aberto escrito em CUDA que executa quase todo o fluxo de compilação (compilation pipeline) em uma GPU NVIDIA.[1][4]

O usuário do GitHub kklemon publicou o repositório em 25 de dezembro de 2026 sob a licença MIT, com commits até 27 de dezembro de 2026.[1][3][5] Em testes divulgados pelo desenvolvedor, as saídas para zlib, Lua 5.4, zstd, mbedTLS e SQLite coincidiram com as do gcc -O2, e os kernels Linux 6.12.6 compilados inicializaram na máquina virtual QEMU.[1][2]

Trata-se de um projeto diferente do GPUCC do Google, de 2016, um compilador de código aberto que gera programas executados em GPUs.[7]

## Benchmarks de tempo de compilação do desenvolvedor

Todos os benchmarks abaixo provêm do repositório do desenvolvedor em uma NVIDIA RTX 3090, comparada ao gcc 13.3.0 (-j32) em 31 CPUs virtuais de um AMD EPYC 7H12.[1][2][4]

| Base de código | Linhas de código | gpucc (inicialização a frio) | gpucc (daemon aquecido) | gcc (-j32) |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 294.000 | 212 ms | 62,8 ms | 3.839 ms (-O0) |
| FFmpeg 7.1 (C puro) | 905.000 | 426 ms | 215 ms | 7,49 s (-O0) |
| Linux 6.12.6 (monoprocessador) | 614.000 | 544 ms | 246 ms | 11,55 s (-O2) |
| Linux 6.12.6 (multiprocessador) | 1.460.000 | 1,10 s | 567 ms | 27,60 s (-O2) |

O Linux 6.12.6 não compila com gcc -O0, de modo que as linhas referentes ao kernel comparam o gpucc com o gcc -O2.[2] Como os dois compiladores operam em níveis de otimização diferentes, as taxas brutas de aceleração não podem ser comparadas diretamente.[2]

## Velocidade dos programas compilados

Atualmente, o gpucc realiza otimização mínima de código (aproximadamente no nível de -O0 a -O1), razão pela qual os programas que ele compila são executados mais lentamente que os otimizados com gcc -O2.[1][2] Em laços intensivos em computação, os benchmarks do desenvolvedor mostram binários do gpucc rodando cerca de 2 a 7 vezes mais devagar que o gcc -O2.[1]

| Carga de trabalho | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| Compressão de 4 MB com zlib | 0,093 s | 0,112 s | 0,036 s |
| Lua 5.4 fib(32) | 0,908 s | 0,497 s | 0,198 s |
| Compressão de 4 MB com zstd | 0,059 s | 0,033 s | 0,019 s |
| SHA-256 de 16 MB com mbedTLS | 0,674 s | 0,176 s | 0,093 s |
| 10.000 linhas SQL no SQLite | 0,095 s | 0,061 s | 0,038 s |

Todos os binários desta tabela produziram saída idêntica à do gcc -O2 nos testes de verificação do desenvolvedor.[2]

## Requisitos de sistema e limitações atuais

Compilar e executar o gpucc requer Linux em hardware x86_64, uma GPU NVIDIA e o CUDA Toolkit (nvcc).[1] Um compilador hospedeiro, como cc ou gcc, também é necessário para a vinculação (linking) final.[1]

O desenvolvedor alerta que o gpucc é uma prova de conceito inicial e não deve ser usado em compilações de produção.[1]

- **Cobertura da linguagem**: O suporte a C99 e GNU C é incompleto.[1]
- **Mensagens de erro**: Os diagnósticos de erros de sintaxe são mínimos.[1]
- **Assembly inline**: Cerca de 8% das funções do kernel Linux com assembly inline complexo recorrem à CPU hospedeira.[1]
- **Recursos ausentes**: Símbolos de depuração (-g) e vinculação nativa na GPU permanecem no roteiro de desenvolvimento.[1]

## Como o gpucc compila C em uma GPU

Primeiro, a CPU hospedeira copia os arquivos-fonte desduplicados para a memória da GPU uma única vez.[1][6] Em seguida, kernels CUDA na GPU realizam o pré-processamento, a divisão do texto em tokens, a correspondência de chaves, a análise sintática e a geração de código de máquina x86-64.[1][6]

Arquivos de cabeçalho comuns são processados uma vez e compartilhados entre os arquivos-fonte dentro da memória da GPU.[1] Por fim, a GPU grava arquivos-objeto ELF64 (.o), que a CPU hospedeira salva em disco e vincula usando cc ou gcc.[1] No modo daemon, o gpucc permanece em execução em segundo plano e economiza os cerca de 150 ms necessários para inicializar o CUDA.[1]

## Perguntas frequentes

### O que é o gpucc?

O gpucc é um compilador C experimental de código aberto que executa seu fluxo de compilação em uma GPU NVIDIA usando CUDA. O usuário do GitHub kklemon publicou o projeto em 25 de dezembro de 2026 sob a licença MIT. [1][3]

### Quão rápido o gpucc compila o kernel Linux?

Em testes do desenvolvedor em uma RTX 3090, o gpucc compilou o kernel Linux 6.12.6 SMP, de 1,46 milhão de linhas, em 567 ms (daemon aquecido) ou 1,10 segundo (inicialização a frio). O gcc 13.3.0 -O2 -j32 levou 27,60 segundos em 31 CPUs virtuais, embora o Linux exija -O2 no gcc, o que faz os níveis de otimização diferirem. [2][4]

### Os programas compilados com o gpucc são tão rápidos quanto os compilados com o GCC?

Não. Atualmente, o gpucc realiza otimização mínima, de modo que seus binários compilados rodam cerca de 2 a 7 vezes mais devagar que os do gcc -O2 em laços intensivos em computação. Por exemplo, o teste SHA-256 de 16 MB com mbedTLS levou 0,674 segundo com o gpucc, contra 0,093 segundo com o gcc -O2. [1][2]

### De qual hardware o gpucc precisa?

O gpucc requer um sistema Linux x86_64, uma GPU NVIDIA, o CUDA Toolkit (nvcc) e um compilador C hospedeiro, como cc ou gcc, para a vinculação. [1]

### Posso usar o gpucc em produção?

Não, ele não se destina a compilações de produção. O desenvolvedor descreve o gpucc como uma prova de conceito inicial, com suporte incompleto a C99 e GNU C e mensagens de erro mínimas. [1]

### O gpucc é o mesmo que o GPUCC do Google?

Não, são projetos diferentes. O gpucc de kklemon roda em uma GPU NVIDIA e compila programas C para CPUs x86-64. O GPUCC do Google, de 2016, é um compilador que gera programas CUDA executados em GPUs. [1][7]

## Frases citáveis

- O usuário do GitHub kklemon publicou o gpucc em 25 de dezembro de 2026 sob a licença MIT como um compilador C experimental baseado em CUDA executado em GPUs NVIDIA. [1][3]
- Em testes do desenvolvedor em uma NVIDIA RTX 3090, o gpucc compilou o kernel Linux 6.12.6 SMP de 1,46 milhão de linhas em 567 ms (daemon aquecido) ou 1,10 s (inicialização a frio), em comparação com 27,60 s para o gcc 13.3.0 -O2 -j32. [2][4]
- O Linux 6.12.6 não compila com gcc -O0, portanto os tempos de compilação do kernel comparam a otimização mínima do gpucc com o gcc -O2. [2]
- Programas compilados pelo gpucc rodam cerca de 2 a 7 vezes mais devagar que o gcc -O2 em laços intensivos em computação, incluindo 0,674 s contra 0,093 s no SHA-256 de 16 MB do mbedTLS. [1][2]
- Testes do desenvolvedor verificaram saídas idênticas às do gcc -O2 em zlib, Lua 5.4, zstd, mbedTLS e SQLite, além de inicializar kernels Linux 6.12.6 compilados no QEMU. [1][2]
- O gpucc requer Linux (x86_64), uma GPU NVIDIA, CUDA Toolkit (nvcc) e cc/gcc para vinculação, enquanto cerca de 8% das funções do kernel com assembly inline complexo recorrem à CPU hospedeira. [1]
- O desenvolvedor desaconselha o uso do gpucc em compilações de produção. Trata-se de um projeto diferente do GPUCC do Google de 2016, um compilador que gera programas para GPUs. [1][7]

## Linha do tempo

- 2026-12-25: O usuário do GitHub kklemon publica o repositório gpucc sob a licença MIT. [3]
- 2026-12-27: As atualizações mais recentes de benchmarks e documentação são enviadas para kklemon/gpucc. [1][3]
- 2026-12-29: O MyDrivers, um site chinês de notícias de tecnologia, noticia o teste de compilação do Linux 6.12.6 em 0,57 segundo em uma RTX 3090. [4]

## Fontes

1. GitHub - kklemon/gpucc. GitHub (kklemon). publicado 2026-12-27. https://github.com/kklemon/gpucc (verificado 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (verificado 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (verificado 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). publicado 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (verificado 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (verificado 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (verificado 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. publicado 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (verificado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "gpucc." Versão ce1afc0e, 2026-12-29. https://mimirwiki.com/pt/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/pt/wiki/gpucc](https://mimirwiki.com/pt/wiki/gpucc)
