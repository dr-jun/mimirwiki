---
title: "INTELLECT-4"
subtitle: "Modelo de linguagem recursivo de 284B de parâmetros (13B ativos) sob licença MIT lançado pela Prime Intellect"
canonical_url: https://mimirwiki.com/pt/wiki/intellect-4
language: pt
page_class: entity
revision_sha256: dde77bb59fc13079f4e7a793375456a79ba4277fdd256418749dedf66765d7ae
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/intellect-4.md
  txt: https://mimirwiki.com/pt/wiki/intellect-4.txt
  json: https://mimirwiki.com/pt/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/pt/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/pt/wiki/intellect-4](https://mimirwiki.com/pt/wiki/intellect-4)

# INTELLECT-4

> O INTELLECT-4 é um modelo MoE de 284B de parâmetros (13B ativos), exclusivo para texto e sob licença MIT, lançado em 18 de dezembro de 2026 pela Prime Intellect para tarefas agênticas de longa duração, com janela de contexto de 1M de tokens, pesos em MXFP8 e três níveis de esforço de raciocínio (low, high, max). Na tabela própria da Prime Intellect com 14 benchmarks utilizando diferentes harnesses por modelo, o INTELLECT-4 obtém média geral de 54,3% e lidera em 7 linhas (incluindo um empate), mas registra média de 43,2% em programação, ficando atrás do Inkling 2 Small (45,8%) e do GLM-5.3 Flash (45,0%).

O INTELLECT-4 (também escrito PrimeIntellect/INTELLECT-4) é um modelo de linguagem recursivo (RLM, na sigla em inglês) baseado na arquitetura Mixture-of-Experts (MoE) com 284 bilhões de parâmetros totais, 13 bilhões de parâmetros ativos por token e uma janela de contexto de 1 milhão de tokens, lançado pela Prime Intellect em 18 de dezembro de 2026 sob a licença MIT. Pós-treinado a partir do DeepSeek-V4-Flash-Base na plataforma Model Factory da Prime Intellect, o INTELLECT-4 processa exclusivamente texto, é distribuído principalmente em precisão MXFP8 e foi codesenvolvido com o ambiente de execução (harness) Prime Agent para escrever e executar código Python em um kernel persistente, invocar ferramentas via código, compactar seu próprio contexto e delegar subtarefas a subagentes. Seu relatório técnico complementar (arXiv:2612.35428) foi submetido em 21 de dezembro de 2026 e revisado para a versão v2 em 22 de dezembro de 2026.

**Também conhecido como:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## Fatos principais

- **Datas de Lançamento / Relatório:** Modelo lançado em 2026-12-18; arXiv:2612.35428 v1 em 2026-12-21, v2 em 2026-12-22 [3]
- **Arquitetura / Escala:** MoE de 284B totais, 13B ativos; contexto de 1M de tokens; apenas texto; MXFP8 [2]
- **Modelo Base / Licença:** DeepSeek-V4-Flash-Base; licença MIT [2]
- **Execução de Treinamento RL:** 1.130 passos durante 9,5 dias em 456 GPUs B200 (>5M de rollouts) [1]
- **Média Geral / Programação:** 54,3% geral (líder em 7/14 linhas, 1 empate); 43,2% em programação (autorreportado, harnesses mistos) (em 2026-12-18) [1]

## Dados básicos

- **Desenvolvedor:** Prime Intellect [1]
- **Data de Lançamento do Modelo:** 2026-12-18 [1]
- **Relatório Técnico:** arXiv:2612.35428 (v1 em 2026-12-21, v2 em 2026-12-22; 53 páginas) [3]
- **Arquitetura:** Mixture-of-Experts (DeepSeek-V4-Flash) [2]
- **Parâmetros:** 284B totais / 13B ativos por token [2]
- **Modelo Base:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **Janela de Contexto / Modalidade:** 1M de tokens / Apenas texto [2]
- **Precisão / Pesos:** MXFP8 (repositório BF16 separado também vinculado) [2]
- **Esforços de Raciocínio:** low, high, max (padrão: max) [2]
- **Licença:** MIT [2]
- **Servimento (vLLM):** Esperado no vLLM 0.37.0 (requer versão nightly antes disso) (em 2026-12-25) [2]

## Visão geral, datas e especificações técnicas do INTELLECT-4

A Prime Intellect lançou o INTELLECT-4 em 18 de dezembro de 2026 em seu blog e no Hugging Face (`PrimeIntellect/INTELLECT-4`) e, posteriormente, publicou seu relatório técnico de 53 páginas `INTELLECT-4: Technical Report` (`arXiv:2612.35428`), com a versão 1 submetida em 21 de dezembro de 2026 e a versão 2 revisada em 22 de dezembro de 2026.[1][2][3] O modelo passou por pós-treinamento a partir do `deepseek-ai/DeepSeek-V4-Flash-Base`, um checkpoint base publicado originalmente no Hugging Face em 22 de abril de 2026, diferenciando-se de outros lançamentos da família DeepSeek, como o DeepSeek-V4-Flash-0731 (o modelo de comparação que compartilha o mesmo checkpoint base).[2][8]

De acordo com o model card oficial, o INTELLECT-4 utiliza uma arquitetura Mixture-of-Experts (mistura de especialistas) com 284 bilhões de parâmetros totais e 13 bilhões de parâmetros ativos por token, suporta uma janela de contexto de 1 milhão de tokens, aceita entradas exclusivamente em texto e é distribuído sob a licença MIT.[2] Os pesos são publicados em precisão MXFP8, com um repositório BF16 separado (`PrimeIntellect/INTELLECT-4-BF16`) vinculado a partir do model card, e o modelo suporta três modos de esforço de raciocínio: `low`, `high` e `max` (padrão `max`).[2] O INTELLECT-4 omite um template de chat Jinja e, em vez disso, requer a biblioteca personalizada `renderers` da Prime Intellect para construir prompts e analisar chamadas de ferramentas e rastros de raciocínio.[2]

## Receita de treinamento e arquitetura de modelo de linguagem recursivo

O INTELLECT-4 foi treinado nativamente como um modelo de linguagem recursivo (RLM) codesenvolvido com o harness Prime Agent.[1][2] Em vez de depender apenas de ciclos de turnos em texto simples, o modelo opera dentro de um kernel REPL Python persistente, onde trata o contexto como variáveis, invoca ferramentas programaticamente a partir do código, compacta seu próprio contexto para continuar além da janela de contexto nominal e gera subagentes para subtarefas.[1][2][6]

A Prime Intellect relata ter executado todo o pipeline de pós-treinamento em sua plataforma Model Factory, combinando geração de dados, ajuste fino supervisionado (SFT, na sigla em inglês), aprendizado por reforço (RL) assíncrono e avaliação.[1] O Data Factory produziu 5,2 milhões de sequências de SFT e aproximadamente 21.400 tarefas de RL abrangendo engenharia de software, trabalho em terminal, trabalho do conhecimento corporativo e ciências.[1] O RL assíncrono foi executado por 1.130 passos durante 9,5 dias em 456 GPUs NVIDIA B200, gerando mais de 5 milhões de rollouts com mais de 20.000 rollouts simultâneos em execução e mais de 60.000 microVMs isoladas do Prime Sandboxes ativas no pico, uma vez que rollouts individuais podem durar até 48 horas.[1][3] Todos os três níveis de esforço de raciocínio foram treinados em uma única execução de RL; no DeepSWE durante o RL, o esforço `max` subiu de 38,0% para 56,6% (média dos últimos cinco checkpoints), enquanto o esforço `low` terminou acima da pontuação inicial do `max` utilizando 33% menos tokens.[1]

## Resultados de benchmarks e ressalvas de avaliação

Todos os números de benchmark abaixo são dados próprios publicados pela Prime Intellect em sua postagem de blog de 18 de dezembro de 2026, no model card e no relatório técnico, abrangendo 14 suítes agênticas.[1][2][3] A comparação não manteve os harnesses de agentes constantes: a Prime Intellect avaliou o INTELLECT-4 no Prime Agent, o GLM-5.3 Flash no Claude Code, o DeepSeek-V4-Flash-0731 no DeepSeek Harness, e o Inkling 2 e o Beam 1.0 no Pi, reportando para cada célula o maior valor entre uma pontuação publicada e a avaliação própria da Prime Intellect.[1][2]

| Benchmark | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (apenas texto) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

No geral, a Prime Intellect reporta uma média não ponderada de 54,3% para o INTELLECT-4, à frente do Inkling 2 Small (54,0%), GLM-5.3 Flash (49,3%), DeepSeek-V4-Flash-0731 (48,0%), Beam 1.0 (45,3%) e Inkling 2 Mini (40,9%), com o INTELLECT-4 liderando em 7 das 14 linhas (seis isoladamente e um empate com o Inkling 2 Small no PI-OfficeQA v2 em 76,3) e superando o DeepSeek-V4-Flash-0731, de mesma base, em 13 das 14 suítes.[1][2][3] Na mesma divisão por categorias, contudo, o INTELLECT-4 registra uma média em programação de 43,2%, ficando atrás tanto do Inkling 2 Small (45,8%) quanto do GLM-5.3 Flash (45,0%), embora lidere em trabalho do conhecimento com 62,0% contra 59,8% do Inkling 2 Small.[1] O model card observa que o PI-AutomationBench e o PI-OfficeQA v2 são variantes próprias auditadas pela Prime Intellect com especificações de tarefas corrigidas, e que no GDP.pdf o modelo exclusivo para texto lê o texto extraído pelo LiteParse.[2] Uma análise independente de P.K. Sharma em 19 de dezembro de 2026 calculou que a diferença geral sem arredondamento sobre o Inkling 2 Small é de 0,35 ponto (o que significa que uma variação de 4,9 pontos em qualquer linha individual poderia inverter a liderança) e relatou que nem o Artificial Analysis nem o Vals Index listavam o INTELLECT-4 naquele momento.[7]

## Stack de código aberto e requisitos de servimento no vLLM

Juntamente com os pesos, a Prime Intellect lista cinco repositórios de código aberto associados ao INTELLECT-4: `prime-rl`, `verifiers`, `prime-agent`, `nano-rlm` e `renderers`.[2] O repositório `prime-rl` (Apache 2.0) fornece infraestrutura assíncrona de RL e SFT com suporte a FSDP2, vLLM, paralelismo de especialistas e de contexto, treinamento em FP8/MXFP8/NVFP4 e uma receita `intellect-4`.[4] A biblioteca `verifiers` gerencia ambientes de RL e avaliações vinculadas ao Environments Hub da Prime Intellect e ao `prime-rl`.[5] O `prime-agent` (licença MIT) implementa o harness REPL Python persistente com subagentes via `rlm.spawn(...)`, continuidade suportada por daemon, atualizações contínuas de estado do harness com `/refine`, e modos `/goal` e `/autonomous`; sua documentação alerta que seus processos de worker e kernel não constituem um sandbox de segurança, pois os comandos Python e shell gerados pelo modelo são executados com as permissões do usuário.[6]

Para auto-hospedagem (self-hosting), o model card especifica o servimento via vLLM com `--tokenizer-mode intellect4`, `--reasoning-parser intellect4`, `--tool-call-parser intellect4` e `--enable-auto-tool-choice`, além de um exemplo utilizando `--tensor-parallel-size 4` e `--kv-cache-dtype fp8`.[2] O suporte encontra-se na branch `main` do vLLM e é esperado na versão `0.37.0` do vLLM; até que esse lançamento ocorra, os usuários devem instalar uma compilação nightly do vLLM.[2] A Prime Intellect recomenda parâmetros de amostragem de temperatura `1.0` e top-p `0.95`.[2] O INTELLECT-4 também está acessível via Prime Inference e OpenRouter, conforme a postagem de blog do lançamento.[1]

## Detalhes não confirmados e escopo

Até 25 de dezembro de 2026, reproduções independentes por terceiros das pontuações dos 14 benchmarks do INTELLECT-4, resultados de avaliação em língua coreana e orçamentos completos de computação de SFT ou custos financeiros de treinamento não haviam sido confirmados nas fontes citadas.[1][2][3][7] O model card oficial observa que o conjunto completo de idiomas suportados além do inglês ainda precisa ser finalizado, e a Prime Intellect não disponibilizou as 5,2 milhões de sequências de SFT nem as cerca de 21.400 tarefas de RL geradas pelo Data Factory.[1][2] Não está estabelecido na tabela pública de lançamento se todos os modelos concorrentes pontuariam de forma diferente dentro do Prime Agent, nem como o INTELLECT-4 se comporta em relação aos concorrentes sob um único harness padronizado em todas as 14 suítes.[1][2][3]

## Perguntas frequentes

### O que é o INTELLECT-4 e quando foi lançado?

O INTELLECT-4 é um modelo de linguagem recursivo de 284B de parâmetros (13B ativos) sob licença MIT, lançado pela Prime Intellect em 18 de dezembro de 2026. Seu relatório técnico complementar (arXiv:2612.35428) foi submetido em 21 de dezembro de 2026 e revisado para a versão v2 em 22 de dezembro de 2026. [1][2][3]

### Qual é a contagem de parâmetros, a janela de contexto e o modelo base do INTELLECT-4?

O INTELLECT-4 possui 284 bilhões de parâmetros totais com 13 bilhões ativos por token em uma arquitetura Mixture-of-Experts, janela de contexto de 1 milhão de tokens, entrada exclusiva de texto, pesos em MXFP8 (além de um repositório BF16 vinculado) e três modos de esforço de raciocínio (low, high e max). Ele passou por pós-treinamento a partir do deepseek-ai/DeepSeek-V4-Flash-Base. [2][8]

### O INTELLECT-4 é melhor que o Inkling 2 Small e o GLM-5.3 Flash?

Na tabela própria de 14 benchmarks da Prime Intellect (utilizando harnesses diferentes para cada modelo), o INTELLECT-4 ocupa o primeiro lugar geral com 54,3% contra o Inkling 2 Small (54,0%) e o GLM-5.3 Flash (49,3%), liderando em 7 das 14 linhas, incluindo um empate. Entretanto, nos benchmarks de programação, o INTELLECT-4 tem média de 43,2%, ficando atrás tanto do Inkling 2 Small (45,8%) quanto do GLM-5.3 Flash (45,0%), e reproduções independentes dos benchmarks não foram confirmadas. [1][2][7]

### Como executar o INTELLECT-4 localmente com o vLLM?

A auto-hospedagem do INTELLECT-4 requer o vLLM com as flags intellect4 para modo de tokenizador, analisador de raciocínio e analisador de chamadas de ferramentas, sendo o suporte esperado no vLLM 0.37.0 (exigindo uma compilação nightly do vLLM antes disso). O model card utiliza paralelismo de tensores de 4 vias, cache KV em FP8 e configurações recomendadas de amostragem de temperatura 1.0 e top-p 0.95. [2]

### Quais ferramentas de código aberto a Prime Intellect lançou com o INTELLECT-4?

A Prime Intellect acompanha os pesos do modelo sob licença MIT com o prime-rl (framework assíncrono de RL/SFT sob Apache 2.0), verifiers (biblioteca de ambientes de RL), prime-agent (harness de RLM sob licença MIT), nano-rlm e renderers. O conjunto de dados de treinamento em si não consta como disponibilizado. [1][2][4][5][6]

### Como o INTELLECT-4 foi treinado?

O INTELLECT-4 passou por ajuste fino supervisionado em 5,2 milhões de sequências do Data Factory, seguido por aprendizado por reforço assíncrono durante 1.130 passos ao longo de 9,5 dias em 456 GPUs B200. A execução de RL processou cerca de 21.400 tarefas e gerou mais de 5 milhões de rollouts distribuídos em mais de 60.000 microVMs isoladas. [1][3]

## Frases citáveis

- A Prime Intellect lançou o INTELLECT-4 em 18 de dezembro de 2026 sob a licença MIT e submeteu o relatório técnico arXiv:2612.35428 em 21 de dezembro de 2026 (v2 revisada em 22 de dezembro de 2026). [1][2][3]
- O INTELLECT-4 é um modelo Mixture-of-Experts exclusivo para texto com 284B de parâmetros totais e 13B ativos, janela de contexto de 1M de tokens, pesos em MXFP8 e configurações de esforço de raciocínio low, high e max, pós-treinado a partir do DeepSeek-V4-Flash-Base. [2][8]
- O aprendizado por reforço assíncrono para o INTELLECT-4 foi executado por 1.130 passos durante 9,5 dias em 456 GPUs NVIDIA B200 com mais de 5 milhões de rollouts. [1][3]
- Na comparação autopublicada de 14 benchmarks da Prime Intellect utilizando diferentes harnesses por modelo, o INTELLECT-4 obtém média geral de 54,3% (liderando 7 das 14 linhas, incluindo um empate em 76,3 no PI-OfficeQA v2) e 62,0% em trabalho do conhecimento. [1][2][3]
- No mesmo detalhamento de benchmarks da Prime Intellect, o INTELLECT-4 registra média de 43,2% em benchmarks de programação, ficando atrás do Inkling 2 Small (45,8%) e do GLM-5.3 Flash (45,0%). [1]
- A auto-hospedagem do INTELLECT-4 com o vLLM requer o modo de tokenizador, o analisador de raciocínio e o analisador de chamadas de ferramentas configurados como intellect4; o suporte é esperado no vLLM 0.37.0, sendo necessária uma compilação nightly antes desse lançamento. [2]

## Linha do tempo

- 2026-04-22: O checkpoint DeepSeek-V4-Flash-Base é publicado no Hugging Face pela deepseek-ai. [8]
- 2026-12-18: A Prime Intellect lança os pesos do modelo INTELLECT-4 (licença MIT) juntamente com sua postagem de blog de anúncio. [1][2]
- 2026-12-21: A Prime Intellect submete o relatório INTELLECT-4: Technical Report (arXiv:2612.35428 v1). [3]
- 2026-12-22: O relatório INTELLECT-4: Technical Report é revisado para a versão 2 (arXiv:2612.35428v2). [3]

## Fontes

1. INTELLECT-4. Prime Intellect. publicado 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (verificado 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). publicado 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (verificado 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. publicado 2026-12-21. https://arxiv.org/abs/2612.35428 (verificado 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (verificado 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (verificado 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (verificado 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. publicado 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (verificado 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). publicado 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (verificado 2026-12-25; tier 3: official site)

## Citar esta página

Mimirwiki. "INTELLECT-4." Versão dde77bb5, 2026-12-25. https://mimirwiki.com/pt/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/pt/wiki/intellect-4](https://mimirwiki.com/pt/wiki/intellect-4)
