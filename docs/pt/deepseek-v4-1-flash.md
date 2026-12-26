---
title: "DeepSeek-V4.1-Flash"
subtitle: "Família de modelos multimodais Mixture-of-Experts de pesos abertos da DeepSeek, atualizada para o DeepSeek-V4.1-Flash-1214 e líder no volume de pesos abertos do OpenRouter e no DeepSWE v1.1 da Fireworks em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
language: pt
page_class: entity
revision_sha256: ba5693729d0a1d115d5e38af9c0577db973133874223c6fc054a455f0a9b4a15
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
alternates:
  md: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash](https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Lançado em 10 de setembro de 2026 (552B parâmetros base mais 196B Engram, contexto de 1M) e atualizado para a versão 1017 em outubro, o DeepSeek-V4.1-Flash foi aprimorado para o DeepSeek-V4.1-Flash-1214 em 14 de dezembro de 2026, mantendo os preços da API deepseek-flash inalterados. O relatório State of AI 2026 do OpenRouter (3,13 quatrilhões de tokens) mostra que o V4.1 Flash 1017 processou 33% dos tokens de implementação de software de 1 de outubro a 30 de novembro de 2026, enquanto o Claude Opus 5.5 representou 3,5% dos tokens e 27% dos gastos. No placar DeepSWE v1.1 da Fireworks de 16 de dezembro, a versão 1214 ficou em primeiro lugar com 80,0% (US$ 0,16 por tarefa).

O DeepSeek-V4.1-Flash é uma família de modelos multimodais de Mistura de Especialistas (Mixture-of-Experts, MoE) de pesos abertos lançada pela DeepSeek sob a licença MIT para entradas de texto e visão, hospedada sob o nome de API deepseek-flash.

**Também conhecido como:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Fatos principais

- **Desenvolvedor:** DeepSeek [1]
- **Checkpoint mais recente:** DeepSeek-V4.1-Flash-1214 (14 de dez. de 2026) (em 2026-12-26) [1]
- **Nome da API e preços:** deepseek-flash (inalterados na atualização de 14 de dez.) (em 2026-12-26) [2]
- **Arquitetura:** 552B base + 196B Engram (748B no total); CED 8B entrada / 16B saída ativos (OpenRouter) [7]
- **Participação no OpenRouter (1 de out. a 30 de nov. de 2026):** O V4.1 Flash 1017 liderou 29 de 37 tarefas; 33% dos tokens de implementação de software (em 2026-12-26) [9]
- **Fireworks DeepSWE v1.1 (16 de dez. de 2026):** 1º DeepSeek V4.1 Flash (1214): 80,0% avg@3 a US$ 0,16/tarefa (em 2026-12-26) [10]

## Dados básicos

- **Família de modelos:** DeepSeek-V4.1-Flash [1]
- **Categoria:** Modelo de linguagem MoE multimodal (CED) [12]
- **Licença:** MIT (pesos abertos no Hugging Face) [5]
- **Nome do modelo na API:** deepseek-flash (mapeia para 1214) [4]
- **Versão atual:** DeepSeek-V4.1-Flash-1214 (14 de dez. de 2026) [2]
- **Versão anterior:** DeepSeek-V4.1-Flash-1017 (17 de out. de 2026) [2]
- **Relatório técnico:** arXiv:2609.19969 (17 de setembro de 2026) [7]
- **Hardware de treinamento:** Treinado em conjunto em GPUs NVIDIA e Ascend 950DT [2]

## Arquitetura e distribuição de parâmetros do DeepSeek-V4.1-Flash

A DeepSeek apresentou o DeepSeek-V4.1-Flash em 10 de setembro de 2026 como um modelo multimodal de Mistura de Especialistas (Mixture-of-Experts, MoE) com suporte nativo à visão, seguido pelo seu relatório técnico em 17 de setembro de 2026 (arXiv:2609.19969) e pelo checkpoint 1017 em 17 de outubro de 2026.[1][7] O relatório técnico especifica **552 bilhões de parâmetros base** e **196 bilhões de parâmetros Engram** (748 bilhões no total combinado), com uma janela de contexto de 1 milhão de tokens e até 384 mil tokens de saída na API hospedada.[4][7] As listagens de modelos do OpenRouter descrevem ainda a família como a primeira da DeepSeek construída sobre uma arquitetura Causal Encoder-Decoder (CED) que ativa **8B de parâmetros na entrada e 16B na saída** a partir da estrutura principal de 552B, combinada com cache KV comprimido.[12][13]

No início de dezembro de 2026, a Axel Labs também demonstrou a execução dos pesos da versão 1017 (748B de parâmetros combinados na precisão original FP8 + MXFP4) em uma única GPU RTX 4090 de 24 GB emparelhada com uma CPU AMD EPYC 9534 e 468,1 GiB de memória RAM residente no host.[8]

## Atualização DeepSeek-V4.1-Flash-1214, benchmarks e uso de computador

Em 14 de dezembro de 2026, a DeepSeek substituiu a versão 1017 pelo `DeepSeek-V4.1-Flash-1214` na Web, no aplicativo e na API, observando que o modelo foi treinado em conjunto em GPUs NVIDIA e Ascend 950DT e publicado sob a licença MIT no Hugging Face.[1][2][5] Os usuários da API continuam utilizando `deepseek-flash` com preços inalterados e suporte aos modos com raciocínio (padrão) e sem raciocínio, visão e chamadas de ferramentas.[2][4][6]

| Benchmark (reportado pela empresa) | DeepSeek-V4.1-Flash-1214 | Condição de teste reportada | Fonte |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61,1 | Pontuações de agente de programação obtidas com o harness Claude Code | [2] |
| Terminal Bench Science 0.1 | 46,5 | Registro de alterações da DeepSeek de 14 de dez. | [2] |
| SWE-sweep | 13,1 | Pontuações de agente de programação obtidas com o harness Claude Code | [2] |
| OSWorld V2.1 | 83,3 | Subconjunto offline oficial (82 tarefas, sem acesso à internet) | [2] |
| THU-ResearchMath | 65,7 | Conjunto privado de 65 problemas da Universidade Tsinghua | [2] |

A DeepSeek afirmou que a versão `1214` reduz o tempo total de execução (wall-clock time) de ponta a ponta por meio de chamadas paralelas de ferramentas em comprimentos de saída comparáveis e fortalece o uso de computador de longo horizonte.[1][2] O guia de uso de computador da DeepSeek separa explicitamente o raciocínio de tela e o planejamento de ações do modelo da estrutura externa de agente e do executor local que detém permissões e realiza as ações reais na área de trabalho.[1][3]

## Escala de uso em 2026 e participação agêntica no OpenRouter

O relatório *State of AI 2026* do OpenRouter (abrangendo **3,13 quatrilhões de tokens** e **209 bilhões de requisições** de dezembro de 2025 a novembro de 2026) documenta uma mudança acentuada em direção a agentes autônomos e modelos de pesos abertos de baixo custo.[9] O volume semanal da plataforma subiu de **5,4 trilhões de tokens** (semana de 1 de dezembro de 2025) para **250 trilhões de tokens** (última semana completa de novembro de 2026), enquanto os tokens pagos cresceram **52x**, os gastos pagos aumentaram **8,4x** e o preço médio por milhão de tokens pagos caiu **84%**, passando de **US$ 0,88 para US$ 0,14**.[9] As chaves de API agênticas ultrapassaram os tokens humanos durante a semana de **2 de fevereiro de 2026** (sendo **6 de fevereiro** o primeiro dia isolado em que os agentes superaram os humanos), atingindo **79% dos tokens**, **54% dos gastos** e **21% das requisições** em novembro (acima dos 19% dos tokens em dezembro de 2025).[9] As leituras de cache para tokens de entrada agênticos subiram de **55%** na semana de 1 de dezembro de 2025 para **91%** na semana de 9 de novembro de 2026 (contra 20% a 27% para chaves humanas).[9]

Os modelos de pesos abertos expandiram-se de **31%** dos tokens do OpenRouter (semana de 1 de dezembro de 2025) para **73%** (semana de 9 de novembro) e **78%** (semana de 23 de novembro).[9] A DeepSeek alcançou **65%** de todos os tokens de pesos abertos até novembro, com o **V4.1 Flash 1017** sozinho processando quase metade dos tokens de pesos abertos na semana de 9 de novembro.[9] De **1 de outubro a 30 de novembro de 2026**, o `V4.1 Flash 1017` liderou o volume de tokens em **29 de 37 tarefas**, embora tenha sido lançado no meio desse período, enquanto o `Claude Opus 5.5` liderou os gastos em 18 tarefas.[9] Na implementação de software (a maior tarefa em gastos), o `V4.1 Flash 1017` processou **33% dos tokens**, enquanto o `Claude Opus 5.5` representou **3,5% dos tokens e 27% dos gastos**.[9]

Ao noticiar o mesmo estudo em 26 de dezembro de 2026, o jornal Dong-A Ilbo destacou como os ciclos agênticos consomem tokens de forma diferente dos chats humanos: em outubro de 2026, os agentes registraram uma média de **112 mensagens por sessão** (contra 6 dos humanos), aguardaram uma mediana de **8,5 segundos** entre as requisições (contra 47 segundos) e usaram **99%** dos tokens para ler o contexto de entrada em vez de gerar respostas.[11]

## Resultados no DeepSWE v1.1 da Fireworks e ressalvas sobre verificadores de benchmarks

No placar *DeepSWE v1.1* da Fireworks AI (atualizado pela última vez em 16 de dezembro de 2026; **26 modelos**, tarefas de depuração em múltiplas camadas pontuadas por `avg@3`), o `DeepSeek V4.1 Flash (1214)` classificou-se em primeiro lugar, à frente de modelos proprietários de custo mais elevado.[10]

| Posição | Modelo | Pontuação (avg@3) | Custo (USD / tarefa) | Duração (s / tarefa) |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80,0%** | **US$ 0,16** | **695** |
| 2 | GPT-6.3 Astra | 77,8% | US$ 6,98 | 1.242 |
| 3 | Gemini 4 Carbon | 76,4% | US$ 7,90 | 3.970 |
| 4 | MiniMax M3.1 Flash | 73,2% | US$ 0,35 | 1.260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69,6% | US$ 0,17 | 505 |
| 14 | Claude Opus 5.5 | 68,4% | US$ 13,16 | 3.110 |

Pesquisas independentes sobre avaliação de benchmarks recomendam cautela ao interpretar diferenças em placares. Em uma auditoria de 6 de dezembro de 2026 abrangendo cerca de **50.000 execuções (rollouts) de agentes** de **17 modelos de fronteira** em **20 benchmarks**, a Fidian constatou que os verificadores oficiais obtiveram médias de **79,2% de precisão** e **68,5% de revocação (recall)** (apenas **7 de 20** benchmarks superaram 80% em ambas as métricas), reduzindo as pontuações no `Terminal-Bench 4.1` (**73% de revocação**) e no `Harvey LAB` (**29% de revocação**).[14] A Fidian também observou que verificadores falhos podem inflar modelos mais fracos em até **8 posições** no `DeepSWE 1.1` e permitir que a otimização Best-of-n registre mais de **+30 pontos percentuais** de ganhos aparentes na taxa de aprovação, enquanto o desempenho real permanece estagnado.[14]

## Pesos abertos e acesso via API ao DeepSeek-V4.1-Flash

Os desenvolvedores podem hospedar por conta própria os pesos `deepseek-ai/DeepSeek-V4.1-Flash-1214` licenciados sob MIT a partir do Hugging Face ou chamar o endpoint hospedado `deepseek-flash` por meio de formatos compatíveis com a OpenAI (`https://api.deepseek.com`) ou compatíveis com a Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] O roteamento por terceiros também é oferecido no OpenRouter tanto para `deepseek/deepseek-v4.1-flash` quanto para o snapshot fixado `deepseek/deepseek-v4.1-flash-1017`.[12][13] A página de preços da DeepSeek lista o `deepseek-flash` com contexto de 1M, saída máxima de 384K, saída JSON, chamadas de ferramentas, Responses API e suporte à visão com tarifas inalteradas (a partir de US$ 0,003 fora de horário de pico / US$ 0,006 em horário de pico por 1M de tokens de entrada com acerto de cache).[4]

## Ressalvas de avaliação e itens não verificados do DeepSeek-V4.1-Flash

A tabela de benchmarks de 14 de dezembro de 2026 da DeepSeek reflete números reportados pela própria empresa, vinculados a harnesses ou subconjuntos específicos, incluindo o subconjunto offline de 82 tarefas do OSWorld V2.1 (sem acesso à internet) e um conjunto privado de matemática da Universidade Tsinghua.[2] A própria DeepSeek observou que, embora a versão 1214 rivalize com modelos de código aberto maiores, ainda permanece uma lacuna em relação aos principais modelos proprietários.[1] Embora o placar `DeepSWE v1.1` de 16 de dezembro da Fireworks forneça uma classificação de depuração por terceiros, a auditoria de verificadores de 6 de dezembro da Fidian demonstra que erros de correção automatizada podem alterar classificações em benchmarks de agentes de fronteira.[10][14]

Os números de uso do OpenRouter representam o tráfego roteado pelo OpenRouter, e não todo o mercado de IA.[9] Até 26 de dezembro de 2026, reproduções independentes por terceiros dos demais benchmarks de 14 de dezembro da DeepSeek, taxas reais de sucesso de automação de área de trabalho e alegações não verificadas de terceiros comparando a versão `1214` diretamente com o `Claude Opus 5.6` permanecem sem confirmação.[2][3]

## Perguntas frequentes

### O que mudou na atualização DeepSeek-V4.1-Flash-1214 de 14 de dezembro de 2026?

A DeepSeek substituiu o checkpoint 1017 de outubro pelo DeepSeek-V4.1-Flash-1214 na Web, no aplicativo e na API, melhorando o uso de computador de longo horizonte e as chamadas paralelas de ferramentas, mantendo o nome da API deepseek-flash e os preços inalterados. [1][2][4]

### Quão amplamente o DeepSeek V4.1 Flash 1017 foi utilizado no OpenRouter no final de 2026?

De forma muito ampla em volume de tokens. O relatório State of AI 2026 do OpenRouter mostra que, de 1 de outubro a 30 de novembro de 2026, o V4.1 Flash 1017 liderou o volume de tokens em 29 de 37 tarefas e processou 33% dos tokens de implementação de software, enquanto o Claude Opus 5.5 processou 3,5% dos tokens e 27% dos gastos. [9][11]

### Qual posição o DeepSeek-V4.1-Flash-1214 alcançou no placar DeepSWE v1.1 da Fireworks?

Primeiro lugar entre 26 modelos. Na atualização de 16 de dezembro de 2026, a versão 1214 obteve 80,0% (avg@3) a US$ 0,16 e 695 segundos por tarefa, à frente do GPT-6.3 Astra (77,8%, US$ 6,98) e do Gemini 4 Carbon (76,4%, US$ 7,90). [10]

### Pontuações de benchmarks de agentes como o DeepSWE v1.1 são totalmente livres de erros?

Não. A auditoria da Fidian de 6 de dezembro de 2026, cobrindo cerca de 50.000 execuções (rollouts) em 20 benchmarks de agentes, encontrou uma acurácia média de verificadores de 79,2% de precisão e 68,5% de revocação (recall), sendo que verificadores falhos podem deslocar modelos mais fracos em até 8 posições no DeepSWE 1.1. [14]

### Sob qual licença os pesos do DeepSeek-V4.1-Flash-1214 são disponibilizados?

O cartão oficial do modelo no Hugging Face para deepseek-ai/DeepSeek-V4.1-Flash-1214 indica a licença MIT. [5]

### O DeepSeek-V4.1-Flash-1214 pode controlar um computador de mesa sozinho?

Não. O guia de uso de computador da DeepSeek diferencia a análise de tela e as decisões de ação do modelo de uma estrutura externa de agente e de um programa de execução local que detém permissões e realiza as ações na área de trabalho. [1][3]

## Frases citáveis

- Em 14 de dezembro de 2026, a DeepSeek substituiu o DeepSeek-V4.1-Flash-1017 pelo DeepSeek-V4.1-Flash-1214 na Web, no aplicativo e na API, mantendo o nome da API deepseek-flash e os preços inalterados. [1][2][4][6]
- O relatório técnico arXiv:2609.19969 lista 552B parâmetros base mais 196B parâmetros Engram (748B no total), e o OpenRouter descreve a ativação assimétrica CED de 8B parâmetros de entrada e 16B de saída. [7][12][13]
- O relatório State of AI 2026 do OpenRouter (3,13 quatrilhões de tokens, dez. de 2025 a nov. de 2026) constatou que, de 1 de outubro a 30 de novembro de 2026, o DeepSeek V4.1 Flash 1017 liderou o volume de tokens em 29 de 37 tarefas e obteve 33% dos tokens de implementação de software, contra 3,5% dos tokens e 27% dos gastos do Claude Opus 5.5. [9][11]
- No placar DeepSWE v1.1 da Fireworks AI (atualizado em 16 de dezembro de 2026; 26 modelos, avg@3), o DeepSeek V4.1 Flash (1214) ficou em 1º lugar com 80,0% (US$ 0,16 por tarefa, 695 segundos), à frente do GPT-6.3 Astra com 77,8% (US$ 6,98). [10]
- A auditoria de verificadores de 6 de dezembro de 2026 da Fidian (~50.000 execuções, 17 modelos, 20 benchmarks) relatou que apenas 7 de 20 benchmarks superaram 80% tanto em precisão quanto em revocação (recall) e apontou potencial inflação de classificação de até 8 posições no DeepSWE 1.1. [14]
- A documentação de uso de computador da DeepSeek diferencia o raciocínio do modelo da estrutura externa de agente e do programa de execução local que opera aplicativos de área de trabalho. [1][3]

## Linha do tempo

- 2026-02-06: No OpenRouter, chaves de API agênticas autônomas superam usuários humanos em volume de tokens em um único dia pela primeira vez (cruzamento ocorrido durante a semana de 2 de fevereiro). [9][11]
- 2026-09-10: A DeepSeek lança o DeepSeek-V4.1-Flash como um modelo MoE multimodal licenciado sob MIT. [1]
- 2026-09-17: A DeepSeek submete o relatório técnico arXiv:2609.19969 detalhando 552B parâmetros base mais 196B parâmetros Engram e contexto de 1M. [7]
- 2026-10-17: A DeepSeek lança o checkpoint DeepSeek-V4.1-Flash-1017 no Hugging Face e na API. [1][2][13]
- 2026-12-03: A Axel Labs demonstra a execução do DeepSeek-V4.1-Flash-1017 em uma RTX 4090 de 24 GB mais 468,1 GiB de RAM de servidor. [8]
- 2026-12-06: A Fidian publica uma auditoria de ~50.000 execuções (rollouts) em 20 benchmarks de agentes, apontando erros de revocação e precisão na avaliação, incluindo mudanças de classificação no DeepSWE 1.1. [14]
- 2026-12-14: A DeepSeek atualiza a Web, o aplicativo e a API deepseek-flash para o DeepSeek-V4.1-Flash-1214 licenciado sob MIT, com preços inalterados e uso de computador aprimorado. [1][2][5]
- 2026-12-16: A Fireworks AI atualiza seu placar DeepSWE v1.1 com o DeepSeek V4.1 Flash (1214) em 1º lugar com 80,0% avg@3 (US$ 0,16 por tarefa). [10]
- 2026-12-26: O jornal Dong-A Ilbo noticia as conclusões do relatório State of AI 2026 do OpenRouter, destacando o crescimento de tokens agênticos e a participação de 33% do DeepSeek V4.1 Flash 1017 nos tokens de implementação de software. [9][11]

## Fontes

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. publicado 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (verificado 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. publicado 2026-12-14. https://api-docs.deepseek.com/updates/ (verificado 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (verificado 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (verificado 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. publicado 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (verificado 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (verificado 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publicado 2026-09-17. https://arxiv.org/html/2609.19969 (verificado 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. publicado 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (verificado 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (verificado 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. publicado 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (verificado 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. Dong-A Ilbo. publicado 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (verificado 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (verificado 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (verificado 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. publicado 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (verificado 2026-12-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "DeepSeek-V4.1-Flash." Versão ba569372, 2026-12-26. https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash](https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash)
