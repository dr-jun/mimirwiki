---
title: "Consumo de energia e água na inferência de IA"
subtitle: "Eletricidade e água consumidas ao executar um modelo de IA treinado em solicitações de usuários"
canonical_url: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
language: pt
page_class: concept
revision_sha256: 4da90d60efb161b26fab2af6cad8f4791a31b84df9fca9e3b90f034712363079
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
  ko: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
  ja: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
  zh: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
  es: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
  de: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
  fr: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  it: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use)

# Consumo de energia e água na inferência de IA

> O consumo de energia e água na inferência de IA mede a eletricidade e a água necessárias para executar um modelo de IA treinado em solicitações de usuários. Em um relatório técnico datado de 2026-12-09 que analisou uma amostra de 0,1% das solicitações do ChatGPT e do Codex de julho de 2026 com dados de instalações de três provedores de nuvem, a OpenAI estimou a eletricidade por solicitação em mediana de 0,33 Wh (média de 2,9 Wh), a água direta nas instalações em mediana de 0,002 mL (média de 0,97 mL) e a água indireta da geração elétrica em mediana de 0,91 mL (média de 11 mL). Como o uso é fortemente concentrado em tarefas pesadas, mediana e média respondem a perguntas diferentes, e comparações entre empresas exigem fronteiras de medição alinhadas.

O consumo de energia e água na inferência de IA refere-se à eletricidade e à água consumidas quando um modelo de IA treinado processa uma entrada de usuário e calcula uma saída. A demanda computacional varia amplamente conforme a tarefa, de modo que uma consulta breve e uma longa sessão de programação consomem recursos distintos mesmo que cada uma conte como uma única solicitação.

**Também conhecido como:** Consumo energético da inferência de IA, Pegada hídrica da inferência de IA

## Fatos principais

- **Eletricidade por solicitação:** 0,33 Wh mediana / 2,9 Wh média (est. OpenAI jul. 2026) (em 2026-12-09) [2]
- **Água direta por solicitação:** 0,002 mL mediana / 0,97 mL média (instalação) (em 2026-12-09) [2]
- **Água indireta por solicitação:** 0,91 mL mediana / 11 mL média (est. elétrica EUA) (em 2026-12-09) [2]
- **Base amostral:** 0,1% das solicitações do ChatGPT e Codex em julho de 2026 (em 2026-12-09) [2]

## Dados básicos

- **Categoria:** Métrica de infraestrutura e sustentabilidade de IA [1]
- **Escopo:** Inferência operacional do modelo (tempo de execução) [2]
- **Data do relatório da OpenAI:** 2026-12-09 [2]
- **Eletricidade (mediana / média):** 0,33 Wh / 2,9 Wh por solicitação (em 2026-12-09) [2]
- **Água direta (mediana / média):** 0,002 mL / 0,97 mL por solicitação (em 2026-12-09) [2]
- **Água indireta (mediana / média):** 0,91 mL / 11 mL por solicitação (em 2026-12-09) [2]
- **Cobertura de dados de instalações:** 3 provedores de nuvem (>25% da inferência da OpenAI) (em 2026-12-09) [2]

## Definição de consumo de energia e água na inferência de IA

O consumo de energia e água na inferência de IA descreve a eletricidade e a água exigidas durante a etapa de inferência, quando um modelo de IA já treinado recebe um comando do usuário e calcula uma resposta.[1][2] Embora duas interações contem cada uma como uma única solicitação, uma consulta curta de texto e um fluxo prolongado de programação exigem quantidades muito diferentes de computação.[1][3]

O consumo de água em data centers costuma ser dividido entre água direta usada no local para resfriamento das instalações e água indireta associada à geração da eletricidade que alimenta os servidores.[1][6] Segundo orientações do Departamento de Energia dos Estados Unidos para data centers federais, a escolha da arquitetura de resfriamento altera significativamente a quantidade de água direta consumida por uma instalação.[6]

## Estimativas por solicitação da OpenAI para julho de 2026

Em um relatório técnico e texto explicativo datados de 2026-12-09, a OpenAI publicou estimativas por solicitação de energia e água para o uso do ChatGPT e do Codex em julho de 2026.[1][2] De acordo com a Tabela 1 na página 11 do relatório, o consumo de eletricidade foi estimado em mediana de 0,33 Wh e média de 2,9 Wh por solicitação, enquanto o consumo direto de água nas instalações foi estimado em mediana de 0,002 mL e média de 0,97 mL por solicitação.[2]

O consumo indireto de água decorrente da geração elétrica foi estimado separadamente com dados do setor elétrico dos EUA, resultando em mediana de 0,91 mL e média de 11 mL por solicitação.[2] Como a distribuição da computação entre solicitações é fortemente assimétrica devido a cargas intensivas, a mediana reflete um comando leve típico, enquanto a média captura o efeito para cima das solicitações pesadas, fazendo com que as duas estatísticas respondam a perguntas diferentes.[1][3]

## Metodologia de medição e fronteiras de comparação

Pesquisadores da OpenAI analisaram uma amostra de 0,1% das solicitações do ChatGPT e do Codex de julho de 2026 e combinaram esses registros de telemetria com dados de instalações de três provedores de nuvem que representam mais de um quarto da capacidade de inferência da OpenAI.[2] Os números concentram-se na inferência operacional e não incluem tráfego de API nem impactos de ciclo de vida completo, como fabricação de hardware e construção de data centers, enquanto as estimativas de pré-treinamento são tratadas separadamente no relatório.[2]

Comentários metodológicos externos da Watershed e pesquisas anteriores sobre medição de inferência publicadas por pesquisadores do Google (arXiv:2508.15734, agosto de 2025) destacam que estatísticas de diferentes provedores não podem ser comparadas diretamente sem alinhar as fronteiras do sistema.[4][5] Diferenças essenciais de fronteira incluem quais tipos de solicitação são amostrados, como a capacidade ociosa de servidores é alocada, quais sistemas de resfriamento são empregados e se a água indireta da geração elétrica é contabilizada.[4][5][6]

## Escopo não verificado e questões em aberto

Em 2026-12-11, diversas questões agregadas e de verificação permanecem fora da divulgação pública. O relatório da OpenAI não divulga o consumo total de eletricidade ou água de toda a empresa, um ponto também destacado em reportagem independente da WIRED.[2][3]

Além disso, permanece sem verificação quão representativa é a amostra de julho de 2026 do ChatGPT e do Codex para outros períodos ou outros produtos de IA, bem como se pesquisadores independentes conseguem reproduzir os números a partir de dados operacionais brutos.[2][4]

## Perguntas frequentes

### Por que a mediana e a média são tão diferentes no consumo de energia e água da inferência de IA?

As cargas de trabalho por solicitação são muito assimétricas: a maioria dos comandos é curta e leve, enquanto tarefas complexas de programação ou raciocínio exigem muito mais computação. A mediana representa uma solicitação típica, ao passo que a média é puxada para cima pelas solicitações intensivas em cálculo. [1][2][3]

### Qual é a diferença entre uso direto e indireto de água na inferência de IA?

A água direta é consumida no local do data center, principalmente em sistemas de resfriamento. A água indireta é consumida fora da instalação durante a geração de eletricidade que abastece o data center. [1][2][6]

### O que o relatório de inferência da OpenAI de dezembro de 2026 exclui?

As estimativas por solicitação cobrem a inferência operacional de uma amostra de 0,1% das solicitações do ChatGPT e do Codex de julho de 2026. Elas excluem tráfego de API, fabricação de hardware e construção de instalações, e o pré-treinamento é tratado separadamente. [2]

### Os números por solicitação de diferentes empresas de IA podem ser comparados diretamente?

Não sem verificar as fronteiras de medição. As comparações dependem dos tipos de solicitação, da inclusão de capacidade ociosa, da tecnologia local de resfriamento e de se a água indireta da geração elétrica é contabilizada. [4][5][6]

## Frases citáveis

- O relatório da OpenAI de 2026-12-09 (p. 11, Tabela 1) estimou a eletricidade por solicitação do ChatGPT e do Codex em julho de 2026 em mediana de 0,33 Wh e média de 2,9 Wh. [1][2]
- O mesmo relatório estimou o uso direto de água nas instalações em mediana de 0,002 mL e média de 0,97 mL por solicitação, e a água indireta da geração elétrica (com dados dos EUA) em mediana de 0,91 mL e média de 11 mL. [1][2]
- A OpenAI baseou sua análise em uma amostra de 0,1% das solicitações de julho de 2026 combinada com dados de instalações de três provedores de nuvem que representam mais de um quarto de sua capacidade de inferência. [2]
- As estimativas por solicitação da OpenAI cobrem apenas a inferência operacional e excluem tráfego de API, fabricação de hardware e construção de instalações, enquanto o pré-treinamento é tratado separadamente. [2]
- Comparações entre empresas de métricas de energia e água na inferência de IA exigem alinhar fronteiras como composição de solicitações, capacidade ociosa, sistemas de resfriamento e água indireta da geração elétrica. [4][5][6]

## Linha do tempo

- 2025-08-21: Pesquisadores do Google publicam arXiv:2508.15734 detalhando uma metodologia de medição e escopo para o consumo de energia e água da inferência de IA em produção. [5]
- 2026-12-09: A OpenAI publica seu texto explicativo e o relatório técnico 'Inference Water and Energy Use' estimando o consumo por solicitação do ChatGPT e do Codex em julho de 2026; WIRED e Watershed publicam cobertura independente e análise metodológica. [1][2][3][4]

## Fontes

1. How much water and electricity does AI use?. OpenAI. publicado 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (verificado 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. publicado 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (verificado 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. publicado 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (verificado 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. publicado 2026-12-09. https://watershed.com/blog/openai-emissions (verificado 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. publicado 2025-08-21. https://arxiv.org/abs/2508.15734 (verificado 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (verificado 2026-12-11; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "Consumo de energia e água na inferência de IA." Versão 4da90d60, 2026-12-11. https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use)
