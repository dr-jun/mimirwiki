---
title: "GCPU"
subtitle: "Runtime experimental de código aberto que executa o agendamento de agentes de IA, sistemas de arquivos virtuais e ferramentas dentro da VRAM de GPUs NVIDIA"
canonical_url: https://mimirwiki.com/pt/wiki/gcpu
language: pt
page_class: entity
revision_sha256: f82c8ef3b6c2f126308f5cceb92bafa30b4f5341fdabd83eab1d519e35630fd7
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gcpu.md
  txt: https://mimirwiki.com/pt/wiki/gcpu.txt
  json: https://mimirwiki.com/pt/wiki/gcpu.json
  jsonld: https://mimirwiki.com/pt/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gcpu](https://mimirwiki.com/pt/wiki/gcpu)

# GCPU

> Amplamente noticiado pela mídia de tecnologia em meados de dezembro de 2026, o GCPU mantém os espaços de trabalho dos agentes e suas ferramentas na VRAM para evitar idas e vindas à CPU do host. Seus benchmarks em A100 relatam TTFT de 80 ms com 16 usuários (contra 193 ms do vLLM) e 0,72 s contra 94,0 s em 1.000 turnos sequenciais de ferramentas. Análises independentes observam que a alegação de '130x mais rápido' compara um sandbox persistente na VRAM com a criação de um novo sandbox bwrap do Linux a cada turno, que se reduz a cerca de 3,5x em tarefas Python e que não há criptografia de memória por hardware nas GPUs A100. A localização da desenvolvedora e os ganhos gerais de desempenho permanecem não confirmados.

O GCPU é um runtime experimental de código aberto sob a licença Apache 2.0, desenvolvido pela Generated Computers, projetado para executar um modelo de IA, um escalonador de agentes, um sistema de arquivos virtual e ferramentas de desenvolvedor (bash, git, python3, sqlite3) dentro de um único grafo CUDA persistente em uma GPU NVIDIA, congelando o processo de inicialização da CPU após a inicialização do sistema.

**Também conhecido como:** Generated Computers GCPU, GCPU, SO de agentes para GPU

## Fatos principais

- **Projeto / Licença:** Generated Computers / Apache 2.0 (Python, CUDA, C++) [1]
- **Mecanismo central:** Grafo CUDA persistente que abriga o modelo, o escalonador, o VFS na VRAM e as ferramentas (bash/git/python3/sqlite3) [1]
- **Hardware testado:** NVIDIA A100-SXM4-80GB (CUDA 12.8; processo de inicialização da CPU pausado via SIGSTOP) [2]
- **Benchmarks relatados em A100:** 80 ms vs. 193 ms de TTFT (16 usuários); 0,72 s vs. 94,0 s (1.000 turnos de ferramentas) [1]
- **Ressalva de segurança:** O root do host pode ler os espaços de trabalho nas A100; MIG e CC de hardware não foram testados [3]

## Dados básicos

- **Nome:** GCPU [1]
- **Desenvolvedora:** Generated Computers [1]
- **Licença:** Apache 2.0 [1]
- **Linguagens principais:** Python, CUDA, C++ [6]
- **Plataforma-alvo:** GPUs NVIDIA (testada principalmente na A100-SXM4-80GB) [1]
- **Sobrecarga de memória:** ~160 MiB por agente (além dos pesos do modelo) [2]

## Arquitetura residente na GPU e ciclo de execução

Pilhas convencionais de agentes de IA invocam o modelo na GPU e depois retornam, pela memória do host, à CPU para executar comandos de shell, inspecionar arquivos ou rodar testes antes de transferir as saídas de volta à GPU.[1][4] O GCPU move o escalonador, a memória por agente, um sistema de arquivos virtual na VRAM (sbx_vfs.h) e versões residentes na GPU de bash, git, python3 e sqlite3 dentro de um único grafo CUDA persistente em uma GPU NVIDIA.[1][2][6] Após inicializar o sistema e carregar os pesos do modelo (construído sobre um fluxo de trabalho do vLLM 0.32, que exige cerca de 160 MiB por agente por padrão), o processo de inicialização no host é pausado via SIGSTOP enquanto a GPU executa internamente o escalonamento dos agentes, a decodificação e os turnos de ferramentas.[1][2]

## Benchmarks relatados e contexto independente

Em uma NVIDIA A100-SXM4-80GB, o README do GCPU relata tempo até o primeiro token (TTFT) de 80 ms com 16 usuários simultâneos, contra 193 ms do vLLM; retomada em múltiplos turnos de 37,5 ms contra 58,0 ms; 0,00 núcleos de CPU usados a 2.471 tokens/s durante a veiculação; e 0,72 segundo contra 94,0 segundos em 1.000 turnos sequenciais de ferramentas (cerca de 130x mais rápido).[1] Análises independentes publicadas pela Tokenstrom e pela TechMeasured entre 16 e 17 de dezembro de 2026 esclareceram que a manchete de '130x mais rápido' mede a sobrecarga de inicialização do sandbox: o GCPU reutiliza um sandbox já aberto na VRAM, enquanto a referência inicia um novo sandbox bwrap do Linux a cada comando.[5][6] A Tokenstrom observou que, em cargas de trabalho Python mais pesadas, a vantagem caiu para 3,5x com 8 núcleos de CPU, que a decodificação pura ficou a cerca de 1% do vLLM e que um teste em H100 do Qwen4-35B-A3B mostrou o GCPU 14,9% mais lento que o vLLM no batch 1 e 27,1% mais rápido no batch 64.[5]

## Limites de isolamento e de hardware

A própria documentação de segurança do GCPU observa que, embora verificações de software isolem lexicalmente os espaços de trabalho dos agentes dentro do sistema de arquivos na VRAM e usem uma jaula de host bwrap/seccomp quando a execução externa está habilitada, as GPUs NVIDIA A100 não possuem o modo de Computação Confidencial (CC) de hardware e foram testadas com MIG desabilitado.[3] Consequentemente, o root da máquina host ainda pode ler o espaço de trabalho de todos os agentes, mesmo no modo de software criptografado.[3][5][6] Executar GPUs que não são A100 exige sobrescrever as configurações de ARCH, GPUs de consumo não são oficialmente testadas, e a chamada de ferramentas por token-id do GCPU está acoplada aos formatos de tokenizer do Qwen3.5 e do Qwen4 para o modo completo de agente residente na GPU.[2][5]

## Detalhes não confirmados sobre a organização e a generalização

Em 18 de dezembro de 2026, permanecem não confirmados: a localização geográfica e a estrutura corporativa da Generated Computers; o desempenho em escala de produção em tarefas gerais de programação e cargas corporativas fora de scripts controlados; e o isolamento imposto por hardware com MIG da NVIDIA ou Computação Confidencial.[3][5][6]

## Perguntas frequentes

### O que o GCPU faz de diferente das configurações padrão de agentes de IA?

O GCPU coloca o modelo, o escalonador, o sistema de arquivos virtual e versões de bash, git, python3 e sqlite3 dentro de um grafo CUDA persistente na VRAM de uma GPU NVIDIA, congelando o processo de inicialização da CPU após o start para evitar idas e vindas ao host durante os turnos de ferramentas. [1][2]

### O que o benchmark de '130x mais rápido' do GCPU realmente mede?

Verificações independentes explicam que ele compara 1.000 turnos sequenciais de ferramentas reutilizando um sandbox VRAM já aberto (0,72 s) com a criação de um novo sandbox bwrap do Linux a cada turno (94,0 s). Em tarefas Python reais, o ganho cai para cerca de 3,5x com 8 núcleos de CPU. [1][5][6]

### Quais GPUs e modelos são oficialmente testados com o GCPU?

A NVIDIA A100-SXM4-80GB é a placa principal totalmente testada (GPUs de consumo não são oficialmente testadas). O modo completo de ferramentas residente na GPU depende dos formatos de tokenizer e de chamada de ferramentas do Qwen3.5 e do Qwen4, enquanto outros modelos funcionam apenas no modo de API de chat. [1][2][5]

### O GCPU é isolado por hardware contra uma máquina host comprometida?

Não. A documentação de segurança do GCPU afirma que o root do host pode ler o espaço de trabalho de todos os agentes nas A100 testadas, pois elas não possuem Computação Confidencial de hardware, e os modos de hardware MIG/CC permanecem não testados. [3][5][6]

## Frases citáveis

- O GCPU é um projeto de código aberto sob licença Apache 2.0, desenvolvido pela Generated Computers, que executa a decodificação do modelo, o escalonamento, um sistema de arquivos virtual na VRAM e as ferramentas bash/git/python3/sqlite3 dentro de um grafo CUDA persistente em uma GPU NVIDIA. [1][2][6]
- Em uma A100-SXM4-80GB, o GCPU relata 80 ms vs. 193 ms de TTFT com 16 usuários e 0,72 s vs. 94,0 s em 1.000 turnos sequenciais de ferramentas. [1][4]
- Análises independentes esclareceram que o número de 130x reflete a reutilização de sandbox persistente vs. a inicialização do bwrap a cada vez, reduzindo-se para cerca de 3,5x em tarefas Python, com os resultados do Qwen4-35B-A3B em H100 ficando 14,9% atrás do vLLM no batch 1 e 27,1% à frente no batch 64. [5][6]
- A documentação de segurança do GCPU observa que MIG e Computação Confidencial de hardware permanecem não testados e que o root do host pode ler os espaços de trabalho dos agentes nas GPUs A100. [3][5][6]

## Linha do tempo

- 2026-12-14: Um texto técnico destaca a arquitetura de turnos de ferramentas residente na GPU do GCPU para agentes de programação. [7]
- 2026-12-16: Tom's Hardware e Tokenstrom publicam cobertura e verificações de benchmark examinando a alegação de sandbox de 130x do GCPU. [4][5]
- 2026-12-18: A TechMeasured analisa a metodologia de benchmark em A100 do GCPU e os limites de segurança diante de root no host. [6]

## Fontes

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (verificado 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (verificado 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (verificado 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. publicado 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (verificado 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. publicado 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (verificado 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. publicado 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (verificado 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. publicado 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (verificado 2026-12-18; tier 2: academic or news)

## Citar esta página

Mimirwiki. "GCPU." Versão f82c8ef3, 2026-12-18. https://mimirwiki.com/pt/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/pt/wiki/gcpu](https://mimirwiki.com/pt/wiki/gcpu)
