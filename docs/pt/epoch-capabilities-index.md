---
title: "Epoch Capabilities Index (ECI)"
subtitle: "Escala composta da Epoch AI que combina mais de 50 benchmarks de IA para acompanhar as capacidades dos modelos ao longo do tempo"
canonical_url: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
language: pt
page_class: concept
revision_sha256: a236e3df7a70b65e9d8aa804ed35946039d14b46993cc94295399d937e645fc2
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/pt/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/pt/wiki/epoch-capabilities-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/epoch-capabilities-index
  ko: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
  ja: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
  zh: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
  es: https://mimirwiki.com/es/wiki/epoch-capabilities-index
  de: https://mimirwiki.com/de/wiki/epoch-capabilities-index
  fr: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  it: https://mimirwiki.com/it/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/pt/wiki/epoch-capabilities-index](https://mimirwiki.com/pt/wiki/epoch-capabilities-index)

# Epoch Capabilities Index (ECI)

> Criado pela Epoch AI a partir de mais de 50 benchmarks em escala de 0 a 1, o Epoch Capabilities Index (ECI) estima a capacidade geral de IA por sobreposição estatística entre modelos, ancorado em Claude 3.5 Sonnet = 130 e GPT-5 = 150. A Epoch AI alerta que valores absolutos não têm sentido isolado e mudam em reajustes (refits), como o de 21 de dezembro de 2026. Em análise de 22 de dezembro de 2026 com esse reajuste, estimou-se que os principais modelos de pesos abertos com menos de 40 bilhões de parâmetros ficaram 11,2 meses atrás da fronteira em média (IC 90%: 9,8 a 12,2), passando de 6,3 meses em janeiro de 2024 para 16,2 meses em dezembro de 2026. O Muse Glimmer 1.5 (30B) liderou a classe com ECI 156,3, e projeta-se nível equivalente ao Claude Fable 5 em modelos abertos para laptops em meados de 2027 (IC 90%: maio a novembro de 2027).

O Epoch Capabilities Index (ECI, Índice de Capacidades da Epoch) é uma métrica composta de capacidade criada pela organização de pesquisa sem fins lucrativos Epoch AI. Ele combina pontuações de mais de 50 benchmarks distintos de inteligência artificial em uma única escala linear para que os modelos possam ser comparados mesmo após a saturação de testes individuais.

**Também conhecido como:** ECI, Epoch AI ECI, Índice de Capacidades da Epoch

## Fatos principais

- **Criador:** Epoch AI (organização de pesquisa sem fins lucrativos) [5]
- **Benchmarks componentes:** Mais de 50 benchmarks distintos de escala 0 a 1 [1]
- **Âncoras da escala:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Atraso médio de pesos abertos <40B:** 11,2 meses (IC 90%: 9,8 a 12,2) (em 2026-12-22) [4]
- **Maior modelo aberto <40B:** Muse Glimmer 1.5 (30B), ECI 156,3 (em 2026-12-22) [4]

## Dados básicos

- **Nome completo:** Epoch Capabilities Index (ECI) [1]
- **Criador:** Epoch AI [1]
- **Número de benchmarks:** Mais de 50 benchmarks (escala de 0 a 1) [1]
- **Âncoras:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Requisito mínimo de dados:** 4 benchmarks (geral) / 2 entre 5% e 95% normalizados (domínio) [3]
- **Índices de domínio:** Matemática, Engenharia de Software, Cibersegurança (Cyber) [7]
- **Líder geral em dez. de 2026:** GPT-Ada, ECI 177,4 (reajuste de 21 de dez. de 2026) (em 2026-12-22) [4]
- **Líder aberto <40B em dez. de 2026:** Muse Glimmer 1.5 (30B), ECI 156,3 (em 2026-12-22) [4]

## Visão geral e origem

O **Epoch Capabilities Index (ECI)** é uma métrica composta desenvolvida pela **Epoch AI**, uma organização de pesquisa sem fins lucrativos orientada por dados que estuda o progresso, o escalonamento e os impactos da IA.[1][5] A Epoch AI criou o ECI para sintetizar a capacidade subjacente ampla em diversas tarefas, de forma semelhante em espírito a um teste de inteligência geral, permitindo que pesquisadores acompanhem o avanço da IA por longos períodos mesmo após benchmarks individuais atingirem a saturação.[1][2]

As bases técnicas foram estabelecidas no relatório e artigo *A Rosetta Stone for AI Benchmarks*, financiado pela Google DeepMind e escrito em coautoria com pesquisadores de sua equipe de Segurança e Alinhamento de AGI (AGI Safety & Alignment).[1] A Epoch AI ressalta que o ECI em si é um produto independente da Epoch AI sobre o qual a organização detém plenos direitos.[1] Tanto o repositório de código subjacente quanto os conjuntos de dados em formato CSV disponíveis para download (pontuações de modelos e resultados de benchmarks, atualizados em 27 de dezembro de 2026) são publicados abertamente no site da Epoch AI.[1][3]

## Metodologia e como interpretar as pontuações do ECI

O ECI articula resultados de mais de 50 benchmarks distintos avaliados em uma escala de 0 a 1, inferindo estatisticamente a dificuldade relativa de cada benchmark sempre que há sobreposição de modelos em múltiplos testes e atribuindo maior peso aos benchmarks com maior sinal estatístico.[1][2][7] Devido à exigência da escala de 0 a 1, arenas baseadas no sistema Elo, como a WebDev Arena, são excluídas do ajuste geral.[7] A Epoch AI exige que um modelo tenha pelo menos quatro avaliações em benchmarks para ser incluído no ECI geral, e que obtenha pontuação entre 5% e 95% (após normalização) em ao menos dois benchmarks de uma área para receber um ECI específico de domínio.[3]

A Epoch AI reescala as estimativas brutas para que **Claude 3.5 Sonnet = 130** e **GPT-5 = 150**, sem limite superior (de forma semelhante às classificações Elo).[2][3] As principais orientações para interpretar os valores incluem:

- **Apenas comparações relativas:** A Epoch AI afirma que as pontuações absolutas do ECI não têm significado isoladamente e devem ser comparadas apenas entre modelos; da mesma forma, valores absolutos de inclinação não têm sentido próprio, enquanto mudanças relativas na inclinação indicam progresso mais rápido ou mais lento.[2]
- **Índice linear, unidades do mundo real não lineares:** Embora o índice em si seja projetado para ser linear (um salto de 10 pontos de 100 para 110 representa o mesmo incremento de escala do modelo que de 140 para 150), grandezas práticas derivadas não são necessariamente lineares em unidades do ECI. No lançamento do ECI, um ganho de 5 pontos correspondia aproximadamente à duplicação do horizonte de tempo do METR.[2]
- **Pontuações do ECI específicas por domínio:** Para **Matemática** (Math), **Engenharia de Software** (Software Engineering) e outros índices de domínio padrão, a Epoch AI reutiliza os parâmetros de dificuldade e inclinação dos benchmarks obtidos no ajuste geral e recalcula apenas os parâmetros de capacidade dos modelos.[3][7] O **Cyber ECI** é construído de maneira diferente, pois incorpora benchmarks específicos da área cibernética fora do ECI geral e é atualizado com menor frequência.[3]

O diretório independente de benchmarks **evals.report** agrega pontuações do ECI para comparação ao lado de outras tabelas de classificação; seu registro ilustra o efeito de ajustes versionados, exibindo números anteriores como o GPT-5.5 Pro com 159,3 em vez do valor de 163,0 obtido no reajuste de 21 de dezembro de 2026.[4][6]

## Análise de dezembro de 2026 sobre modelos de pesos abertos para laptops

Em **22 de dezembro de 2026**, o pesquisador Avery Yen, da Epoch AI, publicou um estudo (Data Insight) examinando a velocidade com que **modelos de pesos abertos com menos de 40 bilhões de parâmetros** (dimensionados para execução local em um MacBook Pro de 48 GB) alcançam o desempenho geral de fronteira no ECI.[4] Ao longo do período iniciado em janeiro de 2024, os principais modelos de pesos abertos abaixo de 40B atingiram o nível de ECI da tendência de fronteira **11,2 meses depois, em média** (intervalo de confiança de 90%: 9,8 a 12,2 meses).[4]

| Métrica (reajuste de 21 de dezembro de 2026) | Modelos de fronteira | Modelos de pesos abertos (<40B) | Observação |
| --- | --- | --- | --- |
| **Taxa anual de crescimento do ECI** | **17,2 pts/ano** (IC 90%: 16,6-17,8) | **~13,5 pts/ano** (IC 90%: 10,9-14,9) | Menor número de recordistas <40B amplia a incerteza [4] |
| **Atraso em relação à tendência de fronteira** | Linha de base | **6,3 meses** (jan. de 2024) a **16,2 meses** (dez. de 2026) | Média de 11,2 meses (IC 90%: 9,8-12,2) [4] |
| **Detentor do recorde de ECI (dez. de 2026)** | **GPT-Ada**: 177,4 (21 de dez. de 2026) | **Muse Glimmer 1.5** (30B): **156,3** (18 de dez. de 2026) | Próximo ao Claude Opus 4.6 e ao Gemini 3.1 Pro (fev. de 2026) [4] |

O progresso divergiu acentuadamente conforme o tipo de tarefa em comparações pontuais até 21 de dezembro de 2026:[4]

- **Programação agêntica e raciocínio em STEM:** Modelos abertos pequenos ficaram cerca de **5 a 7 meses** atrás no **Terminal-Bench 4.1**, **FrontierCode 2.0** e **CritPt v2**.[4] A Epoch AI aponta ressalvas: o **FrontierCode 2.0** não dispunha de pontuações para vários modelos de fronteira do período (tornando a diferença um limite inferior), e o **CritPt v2** (no qual o Muse Glimmer 1.5 marcou 62,0%, à frente do Qwen4 35B-A3B) não tinha nenhuma pontuação de fronteira do período correspondente publicada até 22 de dezembro de 2026.[4]
- **Recuperação factual offline:** No **SimpleQA Verified**, os pequenos modelos abertos apresentaram um atraso de aproximadamente **28 meses**, refletindo uma forte dependência da contagem de parâmetros em vez de técnicas de raciocínio.[4]

Os líderes anteriores de 2026 na categoria abaixo de 40B vieram exclusivamente de quatro laboratórios: **Gemma**, da Google DeepMind (Gemma 4 31B IT, ECI 145,9), **Qwen**, da Alibaba (Qwen 3.8 27B, 150,7), **Inkling Mini**, da Thinking Machines (Inkling 2 Mini, 151,0), e **Muse Glimmer**, da Meta AI (Muse Glimmer 1.5, 156,3).[4] Se a tendência ajustada se mantiver na mesma classe de laptops de 48 GB, a Epoch AI estima que modelos abertos poderão igualar o **Claude Fable 5** (ECI 163,6) por volta de **meados de 2027** (IC 90%: **maio a novembro de 2027**).[4]

## Limitações, reajustes e comparabilidade

A Epoch AI e observadores independentes apontam diversas limitações estruturais ao usar o ECI para avaliar modelos:[2][7]

- **Desvio por reajuste (refit drift) e não comparabilidade entre ajustes:** Como o ECI ajusta conjuntamente as dificuldades dos benchmarks e as capacidades dos modelos, a adição de novos dados ou a execução de um novo ajuste (refit) desloca as pontuações históricas mesmo para modelos sem novos resultados de testes.[7] As pontuações do **reajuste do ECI de 21 de dezembro de 2026** não podem ser comparadas diretamente, um a um, com registros anteriores ao reajuste, e as próprias âncoras Claude 3.5 Sonnet (130) e GPT-5 (150) podem ser revistas futuramente.[2][4]
- **Pontos cegos para especialistas:** Modelos ajustados para domínios restritos podem obter pontuações mais baixas em uma métrica composta ampla, apesar de apresentarem forte desempenho em tarefas especializadas.[7]
- **Viés de seleção e otimização para benchmarks:** Desenvolvedores podem divulgar apenas pontuações favoráveis ou otimizar modelos para testes populares; a Epoch AI incorpora avaliações próprias para reduzir esse viés, embora alguma superestimação possa persistir.[7]
- **Premissas de hardware e dados nas projeções:** A projeção para meados de 2027 de modelos abertos para laptops em nível equivalente ao Claude Fable 5 pressupõe que laptops de 48 GB continuarão acomodando modelos com menos de 40B de parâmetros; mudanças na eficiência de memória, na quantização ou na RAM dos laptops poderiam alterar esse cronograma.[4]

## Perguntas frequentes

### O que é o Epoch Capabilities Index (ECI)?

O ECI é uma pontuação composta de capacidade de IA desenvolvida pela Epoch AI que combina resultados de mais de 50 benchmarks distintos em uma única escala linear para comparar modelos ao longo de extensos períodos, mesmo quando benchmarks individuais saturam. [1][2]

### Como a escala de pontuação do ECI é ancorada e existe uma pontuação máxima?

A Epoch AI reescala as pontuações brutas de modo que o Claude 3.5 Sonnet equivalha a 130 e o GPT-5 a 150, sem limite superior (semelhante ao sistema Elo). Os números absolutos não têm significado isolado e destinam-se apenas à comparação de modelos dentro do mesmo ajuste. [2][3]

### As pontuações anteriores e posteriores ao reajuste do ECI de 21 de dezembro de 2026 podem ser comparadas diretamente?

Não. Como o ECI ajusta conjuntamente as habilidades dos modelos e as dificuldades dos benchmarks em todos os dados incluídos, os reajustes deslocam pontuações existentes mesmo quando os resultados de benchmark de um modelo não mudam; portanto, valores pré e pós-reajuste não devem ser comparados diretamente. [4][7]

### Quão atrás dos modelos de fronteira estão os modelos de pesos abertos para laptops segundo a Epoch AI?

Em sua análise de 22 de dezembro de 2026 (reajuste de 21 de dezembro), a Epoch AI constatou que os principais modelos de pesos abertos com menos de 40 bilhões de parâmetros ficaram 11,2 meses atrás da tendência de fronteira em média (IC 90%: 9,8 a 12,2), ampliando a diferença de 6,3 meses em janeiro de 2024 para 16,2 meses em dezembro de 2026. O atraso foi de cerca de 5 a 7 meses em testes de programação agêntica e STEM, mas de cerca de 28 meses em recuperação factual offline (SimpleQA Verified). [4]

### Quando a Epoch AI projeta que modelos abertos para laptops poderão atingir o desempenho do Claude Fable 5?

Assumindo que as tendências atuais e o hardware de laptops de 48 GB permaneçam comparáveis, a Epoch AI projetou que modelos de pesos abertos com menos de 40 bilhões de parâmetros poderiam igualar o Claude Fable 5 (ECI 163,6) por volta de meados de 2027, com um intervalo de confiança de 90% entre maio e novembro de 2027. [4]

### Os conjuntos de dados e o código do ECI estão disponíveis publicamente?

Sim. A Epoch AI publica as pontuações dos modelos no ECI e os resultados dos benchmarks como arquivos CSV para download e mantém um repositório público de código, além de visualizações interativas para pontuações gerais e específicas por domínio. [1][3]

## Frases citáveis

- O Epoch Capabilities Index (ECI) combina pontuações de mais de 50 benchmarks distintos de IA de escala 0 a 1 em uma única escala linear. [1][7]
- O ECI originou-se do artigo A Rosetta Stone for AI Benchmarks (financiado pela Google DeepMind e escrito com seus pesquisadores de AGI Safety & Alignment), enquanto o ECI em si é um produto independente da Epoch AI. [1]
- A Epoch AI ancora as pontuações do ECI em Claude 3.5 Sonnet = 130 e GPT-5 = 150, sem pontuação máxima; no lançamento, um ganho de 5 pontos correspondia aproximadamente à duplicação do horizonte de tempo do METR. [2][3]
- A partir do reajuste do ECI de 21 de dezembro de 2026, a Epoch AI estimou que modelos de pesos abertos com menos de 40B de parâmetros ficaram 11,2 meses atrás dos modelos de fronteira em média (IC 90%: 9,8 a 12,2), aumentando de 6,3 meses (janeiro de 2024) para 16,2 meses (dezembro de 2026). [4]
- O crescimento anual do ECI foi estimado em 17,2 pontos por ano para modelos de fronteira (IC 90%: 16,6 a 17,8) contra cerca de 13,5 pontos por ano para modelos de pesos abertos abaixo de 40B (IC 90%: 10,9 a 14,9). [4]
- O Muse Glimmer 1.5 (30B, lançado em 18 de dezembro de 2026) alcançou ECI 156,3, a maior pontuação entre modelos de pesos abertos com menos de 40B de parâmetros até 22 de dezembro de 2026. [4]
- Modelos abertos pequenos ficaram cerca de 5 a 7 meses atrás no Terminal-Bench 4.1, FrontierCode 2.0 e CritPt v2, e cerca de 28 meses atrás no SimpleQA Verified. [4]
- Se as tendências ajustadas se mantiverem, a Epoch AI projeta que modelos abertos para laptops poderão igualar o Claude Fable 5 (ECI 163,6) por volta de meados de 2027 (IC 90%: maio a novembro de 2027). [4]

## Linha do tempo

- 2024-01-25: Início da janela de análise de atraso de dezembro de 2026 da Epoch AI (diferença estimada entre fronteira e pesos abertos <40B: 6,3 meses). [4]
- 2026-12-06: A HoneyHive Engineering publica uma visão geral técnica atualizada abordando os requisitos de benchmark e as limitações do ECI. [7]
- 2026-12-18: A Meta AI lança o Muse Glimmer 1.5 (30B), estabelecendo o recorde do ECI para pesos abertos abaixo de 40B em 156,3. [4]
- 2026-12-21: A Epoch AI executa um reajuste do ECI utilizado como base para sua análise de defasagem de pesos abertos de 22 de dezembro; o GPT-Ada atinge 177,4. [4]
- 2026-12-22: A Epoch AI publica seu Data Insight constatando um atraso médio de 11,2 meses (de 6,3 a 16,2 meses) para modelos de pesos abertos abaixo de 40B. [4]
- 2026-12-27: Os arquivos CSV públicos da Epoch AI com pontuações de modelos no ECI e resultados de benchmarks trazem data de atualização de 27 de dezembro de 2026. [3]

## Fontes

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (verificado 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (verificado 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (verificado 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. publicado 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (verificado 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (verificado 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (verificado 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. publicado 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (verificado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "Epoch Capabilities Index (ECI)." Versão a236e3df, 2026-12-27. https://mimirwiki.com/pt/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/pt/wiki/epoch-capabilities-index](https://mimirwiki.com/pt/wiki/epoch-capabilities-index)
