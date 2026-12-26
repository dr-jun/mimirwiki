---
title: "Tencent Hy4.1 Flash"
subtitle: "Modelo multimodal MoE de pesos abertos com 220B de parâmetros, memória Engram de 63,5B e contexto de 1M da Tencent Hunyuan"
canonical_url: https://mimirwiki.com/pt/wiki/hy4-1-flash
language: pt
page_class: entity
revision_sha256: 4235eeaecd3186f3d75d8dc03fa0b134710416f7dc72a66a3a0abf02360d035b
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/hy4-1-flash.md
  txt: https://mimirwiki.com/pt/wiki/hy4-1-flash.txt
  json: https://mimirwiki.com/pt/wiki/hy4-1-flash.json
  jsonld: https://mimirwiki.com/pt/wiki/hy4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hy4-1-flash
  ko: https://mimirwiki.com/ko/wiki/hy4-1-flash
  ja: https://mimirwiki.com/ja/wiki/hy4-1-flash
  zh: https://mimirwiki.com/zh/wiki/hy4-1-flash
  es: https://mimirwiki.com/es/wiki/hy4-1-flash
  de: https://mimirwiki.com/de/wiki/hy4-1-flash
  fr: https://mimirwiki.com/fr/wiki/hy4-1-flash
  ru: https://mimirwiki.com/ru/wiki/hy4-1-flash
  it: https://mimirwiki.com/it/wiki/hy4-1-flash
  hi: https://mimirwiki.com/hi/wiki/hy4-1-flash
  ar: https://mimirwiki.com/ar/wiki/hy4-1-flash
---

> Canonical page: [https://mimirwiki.com/pt/wiki/hy4-1-flash](https://mimirwiki.com/pt/wiki/hy4-1-flash)

# Tencent Hy4.1 Flash

> Tencent Hy4.1 Flash (Hy4.1-flash) é um modelo multimodal MoE de pesos abertos lançado pela Tencent Hunyuan em 24 de dezembro de 2026, voltado para edição de escritório, desenvolvimento frontend e tarefas de uso de computador. Totaliza ~220B de parâmetros (backbone de linguagem de 155,5B, tabela Engram de 63,5B, ViT de 0,43B e drafter DFly2.1 de 0,85B), com ~12B ativos por token e contexto de 1.048.576 tokens (saída máxima de 65.536 no OpenRouter). O preço padrão de API no OpenRouter é US$ 0,07 para entrada, US$ 0,281 para saída e US$ 0,003 para leitura em cache por 1M de tokens. A Tencent relata 74,9% de sucesso no OSWorld 2.1 (+6,8 pontos sobre o Hy4 flash), ainda sem verificação independente. Usa a Tencent Hy License 1.0 (não Apache-2.0): serviços MaaS acima de US$ 50M em receita anual ou 100M de MAU exigem licença comercial separada, exceto para uso interno.

Tencent Hy4.1 Flash (tencent/Hy4.1-flash) é um modelo multimodal de inteligência artificial baseado em mistura de especialistas (Mixture-of-Experts, MoE) e de pesos abertos, lançado pela Tencent Hunyuan em 24 de dezembro de 2026. Aceitando entradas de texto e imagem para produzir texto, o modelo totaliza cerca de 220 bilhões de parâmetros (incluindo 63,5B de parâmetros de memória n-grama Engram), com cerca de 12B de parâmetros ativos por token e uma janela de contexto de 1 milhão de tokens, licenciado sob a licença personalizada Tencent Hy License, Version 1.0.

**Também conhecido como:** Hy4.1 Flash, Hy4.1-flash, tencent/Hy4.1-flash, 텐센트 Hy4.1 플래시

## Fatos principais

- **Desenvolvedor / Lançamento:** Tencent Hunyuan; 24 de dezembro de 2026 [7]
- **Arquitetura:** MoE de 220B (backbone de 155,5B + Engram de 63,5B + ViT de 0,43B + DFly2.1 de 0,85B); ~12B ativos [5]
- **Contexto / Saída Máxima:** 1M de tokens (1.048.576); máximo de 65.536 de saída (OpenRouter) [3]
- **Preço de Tabela da API (OpenRouter):** US$ 0,07 entrada / US$ 0,281 saída / US$ 0,003 leitura em cache por 1M de tokens (em 2026-12-26) [3]
- **Licença:** Tencent Hy License 1.0 (MaaS com receita >US$ 50M ou >100M de MAU exige licença separada) [6]

## Dados básicos

- **Nome do Modelo:** Tencent Hy4.1 Flash (tencent/Hy4.1-flash) [7]
- **Desenvolvedor:** Tencent Hunyuan [4]
- **Data de Lançamento:** 24 de dezembro de 2026 [3]
- **Modalidades:** Entrada de texto e imagem -> saída de texto [5]
- **Divisão de Parâmetros:** MoE de 155,5B + Engram de 63,5B + ViT de 0,43B + DFly2.1 de 0,85B (~220B no total) [5]
- **Parâmetros Ativos:** 11,3B texto + 0,43B visão (~12B/token; 16 de 512 roteados + 1 compartilhado) [5]
- **Janela de Contexto:** 1.048.576 tokens (receita do vLLM testa 131.072 tokens) [1]
- **Preço de Tabela da API:** US$ 0,07 entrada / US$ 0,281 saída / US$ 0,003 leitura em cache por 1M de tokens [3]
- **Quantização Oficial:** BF16 e INT4 (tencent/Hy4.1-flash-INT4); compilações GGUF AngelSlim [8]
- **Licença:** Tencent Hy License, Version 1.0 (personalizada; não é Apache-2.0) [6]

## Lançamento, modalidades e ecossistema de implantação

A Tencent Hunyuan lançou o **Tencent Hy4.1 Flash** (`tencent/Hy4.1-flash`) em **24 de dezembro de 2026**, atualizando o modelo anterior Hy4 flash para tarefas cotidianas de edição de escritório, desenvolvimento frontend e uso de computador (navegação na web, preenchimento de formulários e organização de arquivos).[3][5][7][10] O modelo aceita nativamente entradas de texto e imagem, gera saída em texto e permite ativar ou desativar o raciocínio, além de suportar chamadas de ferramentas (tool calling) e saídas estruturadas.[3][5]

Juntamente com os pesos em BF16 e a versão oficial em INT4 (`tencent/Hy4.1-flash-INT4`) no Hugging Face, a Tencent e desenvolvedores da comunidade publicaram compilações GGUF (`AngelSlim/Hy4.1-flash-GGUF`), uma receita de execução para **vLLM** e um guia prático (cookbook) para **SGLang**.[1][2][8][9]

## Arquitetura, memória Engram e requisitos de execução local

De acordo com os arquivos oficiais `README.md` no GitHub e `config.json`, o Hy4.1 Flash mantém um **backbone de linguagem de 42 camadas** (1 camada feed-forward densa + 41 camadas MoE, dimensão oculta de 3.072, vocabulário de 120.832) conectadas por meio de Hyper-Connections de identidade (`iHC`).[5][10] Em comparação com o Hy4, a Tencent destaca três elementos principais de arquitetura: **atenção híbrida** (atenção esparsa comprimida IndexPool intercalada na proporção 1:3 com atenção de janela deslizante), **LatentMoE** (**16 especialistas ativos entre 512 roteados**, mais 1 especialista compartilhado) e **embeddings de n-gramas Engram** recuperados por consultas de hash multi-head.[5]

| Componente | Parâmetros Relatados | Função / Observação |
| --- | --- | --- |
| **Backbone de linguagem (MoE)** | 155,5B | 42 camadas (1 densa + 41 MoE); **11,3B ativos** por token [5] |
| **Memória n-grama Engram** | 63,5B | Arredondado para 64B na introdução do README; **tabelas de ~127 GB** mantidas na RAM do host por padrão no vLLM [1][5] |
| **Codificador de visão (ViT)** | 0,43B | Adaptado de `SigLIP2-So400m-Patch16-Res512` (ativo para entradas visuais) [5] |
| **Drafter DFly2.1** | 0,85B | Drafter integrado de 5 camadas para decodificação especulativa, reutilizando cache KV e índices esparsos [5] |

Embora o checkpoint suporte uma janela de contexto de **1.048.576 tokens** (`config.json` e OpenRouter), a **receita do vLLM** observa que `131.072` tokens é o maior contexto testado em seu exemplo de implantação, que **uma imagem Docker dedicada `vllm/vllm-openai:hy41-flash`** é necessária (nenhum pacote wheel oficial do vLLM suporta o modelo até o momento) e que as **tabelas Engram de 127 GB** permanecem na **RAM do host por padrão**, além da memória da GPU.[1][10] Para quantização local, o repositório `AngelSlim/Hy4.1-flash-GGUF` disponibiliza as variantes `Q4_K_M` (`156,79 GiB`, 6,05 bpw no total / 5,27 bpw excluindo Engram), `SPARK-4Bit` (`151,3 GiB`), `SPARK-4Bit-Fast` (`148,6 GiB`), `Q3_K` (`144,70 GiB`) e `IQ2-AH` (`125,73 GiB`).[9]

## Preços de API e benchmarks divulgados pela empresa

No **OpenRouter** (verificado em 26 de dezembro de 2026), o preço padrão de tabela da API para `tencent/hy4.1-flash` é igual ao do Hy4 flash: **US$ 0,07 por 1M de tokens de entrada**, **US$ 0,281 por 1M de tokens de saída** e **US$ 0,003 por 1M de tokens de entrada lidos em cache** (com descontos promocionais temporários listados por provedores, como Tencent Cloud a `US$ 0,035 / US$ 0,1405 / US$ 0,0015` e DeepInfra a `US$ 0,056 / US$ 0,2248 / US$ 0,0024`).[3][11] O OpenRouter indica uma janela de contexto de `1.048.576` tokens e até **`65.536` tokens de saída (completion)**.[3]

Em seu `README.md` no GitHub, a **Tencent relata internamente** a integração do ambiente `WorkBuddy` ao aprendizado por reforço e a obtenção de uma **taxa de sucesso de tarefas de `74,9%` no `OSWorld 2.1`**, descrita como **+6,8 pontos percentuais** acima do Hy4 flash.[5][11] Reproduções independentes de benchmarks por terceiros (como avaliações da Vals AI ou da Artificial Analysis) ainda não foram confirmadas.[11]

## Tencent Hy License, Version 1.0 (não é Apache-2.0)

O Hy4.1 Flash **não** é distribuído sob as licenças Apache-2.0 ou MIT. Seu arquivo `LICENSE` declara explicitamente que a **`Tencent Hy License, Version 1.0`** "não é a Apache License, Version 2.0, e não é endossada por nem afiliada à Apache Software Foundation."[6]

Nos termos da **Seção 10 (Termos Comerciais Adicionais / Additional Commercial Terms)**, operadores de serviços de **Modelo como Serviço (Model-as-a-Service, MaaS)** (que oferecem a terceiros acesso remoto a inferência ou ajuste fino, por exemplo, via API) devem obter uma **licença separada por escrito** da Tencent (`hy_partners@tencent.com`) antes de usar ou continuar usando o modelo ou trabalhos derivados caso **qualquer um** dos seguintes limites seja atingido:[6]

- **Limite de receita (Seção 10.2(a)):** A receita bruta global agregada exceda **US$ 50 milhões** (ou valor equivalente) em qualquer período consecutivo de 12 meses, independentemente de ser proveniente do modelo.[6]
- **Limite de usuários (Seção 10.2(b)):** Qualquer produto ou serviço fornecido pelo operador tenha mais de **100 milhões de usuários ativos mensais (MAU)** em qualquer mês civil.[6]

A **Seção 10.3 (Uso Interno / Internal Use)** isenta o uso exclusivamente interno no qual nem o modelo, nem trabalhos derivados, nem suas saídas sejam disponibilizados a terceiros.[6]

## Itens não confirmados

Até 26 de dezembro de 2026, os seguintes pontos permanecem sem confirmação nas fontes citadas:

- **Benchmarks independentes:** A pontuação no `OSWorld 2.1` (`74,9%`), as alegações sobre desenvolvimento frontend e os ganhos de velocidade do DFly2.1 provêm exclusivamente dos materiais de lançamento da própria Tencent; nenhuma pontuação em rankings independentes foi confirmada até o momento.[5][11]
- **Hardware exato para servir contexto de 1M:** Embora o modelo anuncie contexto de 1 milhão de tokens, a receita publicada para vLLM testa até `131.072` tokens; os perfis de memória e latência com o contexto completo de 1M não estão confirmados.[1]
- **Duração dos preços promocionais:** A duração dos descontos temporários de provedores no OpenRouter (50% de desconto na Tencent Cloud e 20% na DeepInfra) não é informada no resumo citado.[3]

## Perguntas frequentes

### O Tencent Hy4.1 Flash é lançado sob licença Apache-2.0 ou MIT?

Não. Ele utiliza a licença personalizada Tencent Hy License, Version 1.0, que declara explicitamente não ser a Apache-2.0. A Seção 10 exige uma licença separada por escrito para provedores de MaaS que ultrapassem US$ 50 milhões em receita bruta global em 12 meses ou 100 milhões de usuários ativos mensais, exceto para uso exclusivamente interno (Seção 10.3). [6]

### Quanto custa o Tencent Hy4.1 Flash via API?

O preço padrão de tabela da API no OpenRouter é de US$ 0,07 por milhão de tokens de entrada, US$ 0,281 por milhão de tokens de saída e US$ 0,003 por milhão de tokens lidos em cache, mantendo os mesmos valores do Hy4 flash. Alguns provedores listavam descontos promocionais temporários no OpenRouter em 26 de dezembro de 2026. [3][11]

### Qual é o número de parâmetros e o tamanho do contexto do Hy4.1 Flash?

O modelo possui cerca de 220B de parâmetros totais (backbone MoE de 155,5B, memória Engram de 63,5B, ViT de 0,43B e drafter DFly2.1 de 0,85B), com cerca de 12B ativos por token (11,3B para texto + 0,43B para visão). Ele suporta uma janela de contexto de 1M de tokens (1.048.576), embora a receita de implantação publicada para o vLLM teste 131.072 tokens. [1][5][10]

### Quanta memória de hardware é necessária para executar o Hy4.1 Flash localmente?

Na configuração padrão do vLLM, as tabelas Engram de 127 GB permanecem na RAM do host separadamente da memória da GPU, sendo necessária uma imagem Docker dedicada (vllm/vllm-openai:hy41-flash). As compilações GGUF da comunidade variam de 125,73 GiB (IQ2-AH) a 156,79 GiB (Q4_K_M). [1][9]

### A pontuação de 74,9% no OSWorld 2.1 foi verificada de forma independente?

Não. A taxa de sucesso de tarefas de 74,9% no OSWorld 2.1 (+6,8 pontos em relação ao Hy4 flash) é um número divulgado pela própria empresa no README do GitHub da Tencent; avaliações independentes de terceiros ainda não foram confirmadas. [5][11]

## Frases citáveis

- A Tencent Hunyuan lançou o Hy4.1 Flash (tencent/Hy4.1-flash) em 24 de dezembro de 2026 como um modelo multimodal MoE de pesos abertos (~220B no total: backbone de 155,5B, Engram de 63,5B, ViT de 0,43B e DFly2.1 de 0,85B; ~12B ativos por token) com contexto de 1.048.576 tokens. [5][7][10]
- O OpenRouter lista preços padrão de API de US$ 0,07 para entrada, US$ 0,281 para saída e US$ 0,003 para leitura em cache por 1M de tokens (máximo de 65.536 tokens de saída), igualando as tarifas do Hy4 flash. [3][11]
- A Tencent relata internamente uma taxa de sucesso de tarefas de 74,9% no OSWorld 2.1 (+6,8 pontos percentuais sobre o Hy4 flash); a reprodução independente do benchmark ainda não foi confirmada. [5][11]
- A receita do vLLM informa que o Hy4.1 Flash requer a imagem Docker dedicada vllm/vllm-openai:hy41-flash, testa até 131.072 tokens de contexto e mantém tabelas Engram de 127 GB na RAM do host por padrão. [1]
- A Tencent Hy License, Version 1.0 (não Apache-2.0) exige uma licença comercial separada para negócios MaaS que ultrapassem US$ 50 milhões em receita bruta global em 12 meses ou 100 milhões de MAU, com isenção para uso exclusivamente interno. [6]

## Linha do tempo

- 2026-12-24: A Tencent Hunyuan lançou o Hy4.1 Flash de pesos abertos (BF16 e INT4) no Hugging Face e no GitHub sob a licença Tencent Hy License 1.0. [3][6][7][8]
- 2026-12-26: O OpenRouter listou as tarifas padrão de API (US$ 0,07 / US$ 0,281 / US$ 0,003) e foram publicadas receitas de execução (vLLM, SGLang e GGUF AngelSlim). [1][2][3][9]

## Fontes

1. tencent/Hy4.1-flash vLLM Recipe. vLLM Recipes. https://recipes.vllm.ai/tencent/Hy4.1-flash (verificado 2026-12-26; tier 2: academic or news)
2. Hy4.1-flash Cookbook. SGLang Documentation. https://docs.sglang.io/cookbook/autoregressive/Tencent/Hy4.1-flash (verificado 2026-12-26; tier 2: academic or news)
3. Tencent: Hy4.1 flash - API Pricing & Providers. OpenRouter. publicado 2026-12-24. https://openrouter.ai/tencent/hy4.1-flash (verificado 2026-12-26; tier 2: academic or news)
4. Tencent-Hunyuan/Hy4.1-flash (GitHub Repository). GitHub (Tencent Hunyuan). https://github.com/Tencent-Hunyuan/Hy4.1-flash (verificado 2026-12-26; tier 3: official site)
5. Tencent-Hunyuan/Hy4.1-flash README.md. GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/README.md (verificado 2026-12-26; tier 3: official site)
6. Tencent-Hunyuan/Hy4.1-flash LICENSE (Tencent Hy License, Version 1.0). GitHub (Tencent Hunyuan). https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4.1-flash/main/LICENSE (verificado 2026-12-26; tier 3: official site)
7. tencent/Hy4.1-flash (Model Card). Hugging Face (Tencent). publicado 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash (verificado 2026-12-26; tier 3: official site)
8. tencent/Hy4.1-flash-INT4 (Model Card). Hugging Face (Tencent). publicado 2026-12-24. https://huggingface.co/tencent/Hy4.1-flash-INT4 (verificado 2026-12-26; tier 3: official site)
9. AngelSlim/Hy4.1-flash-GGUF (Quantized GGUF Builds). Hugging Face (AngelSlim). https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF (verificado 2026-12-26; tier 3: official site)
10. tencent/Hy4.1-flash config.json. Hugging Face (Tencent). https://huggingface.co/tencent/Hy4.1-flash/raw/main/config.json (verificado 2026-12-26; tier 3: official site)
11. Tencent gives developers a new office AI model at the same usage prices. Superpower Daily. publicado 2026-12-24. https://superpowerdaily.com/posts/tencent-gives-developers-a-new-office-ai-model-at-the-same-usage-prices (verificado 2026-12-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Tencent Hy4.1 Flash." Versão 4235eeae, 2026-12-26. https://mimirwiki.com/pt/wiki/hy4-1-flash
---

Canonical page: [https://mimirwiki.com/pt/wiki/hy4-1-flash](https://mimirwiki.com/pt/wiki/hy4-1-flash)
