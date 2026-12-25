---
title: "Neutrino-2"
subtitle: "Derivado comprimido do Inkling-2-Mini lançado pela Fermion Research em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/neutrino-2
language: pt
page_class: entity
revision_sha256: 44286274a5b7718ba30c641f2afb9ca494b03daf7e572c6e7656ccaf62136f10
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/neutrino-2.md
  txt: https://mimirwiki.com/pt/wiki/neutrino-2.txt
  json: https://mimirwiki.com/pt/wiki/neutrino-2.json
  jsonld: https://mimirwiki.com/pt/wiki/neutrino-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/neutrino-2
  ko: https://mimirwiki.com/ko/wiki/neutrino-2
  ja: https://mimirwiki.com/ja/wiki/neutrino-2
  zh: https://mimirwiki.com/zh/wiki/neutrino-2
  es: https://mimirwiki.com/es/wiki/neutrino-2
  de: https://mimirwiki.com/de/wiki/neutrino-2
  fr: https://mimirwiki.com/fr/wiki/neutrino-2
  ru: https://mimirwiki.com/ru/wiki/neutrino-2
  it: https://mimirwiki.com/it/wiki/neutrino-2
  hi: https://mimirwiki.com/hi/wiki/neutrino-2
  ar: https://mimirwiki.com/ar/wiki/neutrino-2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/neutrino-2](https://mimirwiki.com/pt/wiki/neutrino-2)

# Neutrino-2

> O Neutrino-2 não foi treinado do zero; trata-se de uma versão comprimida do modelo de raciocínio em laço de 26,4B de parâmetros Inkling-2-Mini, da Thinking Machines Lab, lançada pela Fermion Research em 2026-12-23. Seus pesos medem 4,80 GB (NVIDIA) ou 4,84 GB (Apple Silicon), e o uso comercial sem licença separada é limitado a organizações registradas com menos de US$ 1 milhão tanto em receita quanto em financiamento total.

O Neutrino-2 é um derivado comprimido e quantizado do Inkling-2-Mini da Thinking Machines Lab (um modelo de raciocínio em laço com 26,4 bilhões de parâmetros), e não um modelo treinado do zero. Lançado pela Fermion Research em 2026-12-23, seus arquivos de pesos medem 4,80 GB para GPUs NVIDIA e 4,84 GB para Apple Silicon, projetados para caber na memória local de notebooks enquanto executam um contexto de 131K tokens em 6,3 GB de RAM com o Fermion-KV. Todos os números de velocidade, memória e benchmarks publicados para o Neutrino-2 são automedições da desenvolvedora; não há confirmação de verificação independente. Ao contrário de seu modelo base sob licença Apache-2.0, o Neutrino-2 é regido pela Fermion Community License 1.1, que restringe o uso comercial gratuito a organizações registradas com menos de US$ 1 milhão tanto em receita anual recente quanto em financiamento acumulado.

**Também conhecido como:** FermionResearch/Neutrino-2

## Fatos principais

- **Origem / Modelo base:** Derivado comprimido do Inkling-2-Mini (26,4B, Apache-2.0) [1]
- **Data de lançamento:** 2026-12-23 (Fermion Research) [4]
- **Tamanho do arquivo de pesos:** 4,80 GB (NVIDIA) / 4,84 GB (Apple Silicon) [1]
- **RAM em execução com contexto de 131K:** 6,3 GB (com Fermion-KV, relatado pela desenvolvedora) [1]
- **Licença:** Fermion Community License 1.1 (uso comercial gratuito <US$ 1M em receita e <US$ 1M em financiamento, mediante registro) [2]

## Dados básicos

- **Nome do modelo:** Neutrino-2 [1]
- **Publicadora:** Fermion Research [1]
- **Modelo base:** thinkingmachines/Inkling-2-Mini (2026-11-20, Apache-2.0) [7]
- **Arquitetura:** Modelo de raciocínio em laço de 26,4B de parâmetros (derivado comprimido) [4]
- **Data de lançamento:** 2026-12-23 [4]
- **Tamanhos dos arquivos de pesos:** 4,80 GB (NVIDIA, 4.795.427.584 B) / 4,84 GB (Apple, 4.841.920.896 B) [1]
- **RAM em execução (contexto de 131K):** 6,3 GB em um MacBook Air de 16 GB (com Fermion-KV; automedição) [1]
- **Velocidade (com / sem cabeça de rascunho de 131 MB):** 102,1 tok/s / 44,4 tok/s (MacBook Air M5; automedição) [1]
- **Média em 9 benchmarks:** 86,97% vs. 88,01% do modelo base (automedição) [1]
- **Licença:** Fermion Community License 1.1 (não Apache-2.0) [2]
- **Legislação aplicável:** Estado de Delaware, EUA [2]

## Origem, modelo base e tamanho dos arquivos

O Neutrino-2 não foi treinado do zero. Trata-se de um derivado quantizado e comprimido do **Inkling-2-Mini** da Thinking Machines Lab, um modelo de raciocínio em laço (looped reasoning) com 26,4 bilhões de parâmetros anunciado em 2026-11-20 sob a licença Apache-2.0 [6][7]. A Fermion Research lançou o Neutrino-2 em 2026-12-23 juntamente com seu ambiente de execução `fermion-research` e suas ferramentas de compressão de cache KV `Fermion-KV` [1][4][5].

Os tamanhos dos arquivos de pesos variam conforme a plataforma de hardware e diferem do consumo de memória em tempo de execução [1]:

- **Arquivo de pesos para GPU NVIDIA**: 4.795.427.584 bytes (**4,80 GB**) [1].
- **Arquivo de pesos para Apple Silicon**: 4.841.920.896 bytes (**4,84 GB**) [1].
- **Taxas de compressão (relatadas pela desenvolvedora)**: 10,87× menor que os pesos de 16 bits de 52,14 GB e 4,07× menor que a versão oficial de 19,53 GB do Inkling-2-Mini [1].
- **RAM em execução com contexto de 131K**: **6,3 GB** em um Apple M5 MacBook Air de 16 GB ao utilizar o `Fermion-KV` (não confunda esse consumo de memória em tempo de execução com os arquivos de pesos de 4,80 GB ou 4,84 GB) [1].
- **Cabeça de rascunho opcional para decodificação especulativa (draft head)**: Distribuída separadamente como um repositório complementar de **131 MB** (`FermionResearch/Neutrino-2-Draft`) [1].

## Medições de velocidade relatadas pela desenvolvedora

Todas as velocidades de decodificação relatadas para o Neutrino-2 são automedições publicadas pela Fermion Research, e nenhuma reprodução independente por terceiros foi confirmada [1][3]. As velocidades dependem fortemente de a cabeça de rascunho opcional de 131 MB para decodificação especulativa estar acoplada ou não [1]:

| Hardware / configuração | Velocidade relatada pela desenvolvedora | Observações |
| --- | --- | --- |
| Apple M5 MacBook Air de 16 GB sem ventoinha **com** cabeça de rascunho de 131 MB | 102,1 tok/s sustentados | Picos em passos isolados de até 150 tok/s; 98,9 tok/s em 32K com Fermion-KV [1][3] |
| Apple M5 MacBook Air de 16 GB sem ventoinha **sem** cabeça de rascunho | 44,4 tok/s | Velocidade autônoma do modelo base [1][3] |
| Uma única NVIDIA H100 (tamanho de lote 288) | 2.073 tok/s | Medição da desenvolvedora em servidor [1][3] |

## Precisão em benchmarks relatada pela desenvolvedora

A Fermion Research comparou o Neutrino-2 (4,80 GB) com o lançamento oficial de 19,53 GB do Inkling-2-Mini em nove benchmarks (total de 11.689 prompts, IFEval estrito ao prompt e sandbox de execução de código) [1]. Nos nove benchmarks, a Fermion Research relata uma média de **86,97%** contra **88,01%** do Inkling-2-Mini (98,8% retidos), observando que a queda mais acentuada ocorreu no benchmark de raciocínio científico em nível de pós-graduação **GPQA-Diamond** (**78,79%** vs. **85,61%**) [1][3]. Não foi confirmada verificação independente dessas pontuações.

| Benchmark (itens) | Neutrino-2 (4,80 GB) | Inkling-2-Mini (19,53 GB) | Retenção (%) |
| --- | --- | --- | --- |
| MATH-500 (500) | 98,40% | 98,40% | 100,0% [1] |
| GSM8K (1.319) | 96,36% | 96,44% | 99,9% [1] |
| HumanEval+ (164) | 93,29% | 92,68% | 100,7% [1] |
| MGSM (11 idiomas, 2.750) | 89,78% | 89,38% | 100,4% [1] |
| IFEval (prompt-strict, 541) | 89,65% | 92,98% | 96,4% [1] |
| MMLU-Pro (2.000) | 82,20% | 84,05% | 97,8% [1] |
| **GPQA-Diamond (396)** | **78,79%** | **85,61%** | **92,0%** [1] |
| BFCL (turno único, 3.641) | 78,06% | 76,13% | 102,5% [1] |
| MBPP+ (378) | 76,19% | 76,46% | 99,6% [1] |
| **Média** | **86,97%** | **88,01%** | **98,8%** [1] |

## Termos da Fermion Community License 1.1

Embora o modelo base original Inkling-2-Mini possua licença Apache-2.0 [6], o próprio Neutrino-2 é distribuído sob a **Fermion Community License 1.1**, e não sob uma licença irrestrita [2]. As principais condições descritas no arquivo `LICENSE.md` do repositório incluem [2]:

- **Limite para uso comercial gratuito**: Permitido apenas para organizações com **ambos** os critérios: menos de **US$ 1.000.000** em receita bruta total no exercício fiscal mais recente **e** menos de **US$ 1.000.000** em financiamento acumulado captado (contabilizando participação societária, notas conversíveis, SAFEs e instrumentos similares) [2].
- **Exigência de registro**: As organizações elegíveis devem se registrar antes do uso comercial em `fermionresearch.com/phonon/register` [2].
- **Período de avaliação**: Qualquer organização pode avaliar o Neutrino-2 por até **30 dias** [2]. Organizações que ultrapassem o limite de receita ou de financiamento necessitam de uma licença comercial separada [2].
- **Legislação aplicável**: Estado de Delaware, EUA (excluídas as normas sobre conflito de leis) [2].

## Contexto do setor e itens não confirmados

O Neutrino-2 surgiu em meio a pesquisas mais amplas voltadas à execução de modelos capazes de raciocínio em notebooks de uso pessoal. Em uma análise de dados de `2026-12-22`, a **Epoch AI** relatou que, desde janeiro de 2024, os modelos de pesos abertos mais avançados e suficientemente compactos para caber em um MacBook de 48 GB apresentaram uma defasagem de aproximadamente 11 meses em relação aos modelos de fronteira [8]. Essa análise da Epoch AI serve estritamente como **contexto do setor** e não avalia nem verifica o Neutrino-2 [8].

Diversos itens permanecem sem confirmação: o endereço físico da sede da Fermion Research (apenas a cláusula de legislação aplicável de Delaware consta na licença) [2]; reproduções independentes por terceiros de benchmarks e velocidade para o Neutrino-2; e resultados de avaliação no idioma coreano (o coreano está ausente da nota publicada sobre o MGSM e dos metadados do modelo) [1].

## Perguntas frequentes

### O Neutrino-2 foi treinado do zero?

Não. Ele é um derivado comprimido e quantizado do Inkling-2-Mini da Thinking Machines Lab (um modelo de raciocínio em laço de 26,4B de parâmetros lançado originalmente em 2026-11-20 sob licença Apache-2.0). [1][7]

### Por que são listadas tanto 102,1 tok/s quanto 44,4 tok/s para a velocidade?

Ambas são automedições da desenvolvedora em um Apple M5 MacBook Air de 16 GB sem ventoinha. A taxa sustentada de 102,1 tok/s (com pico de até 150) inclui a cabeça de rascunho separada de 131 MB para decodificação especulativa; 44,4 tok/s é a velocidade sem a cabeça de rascunho. [1][3]

### O tamanho de download do modelo é 6,3 GB?

Não. Os arquivos de pesos têm 4,80 GB (NVIDIA) e 4,84 GB (Apple Silicon). O valor de 6,3 GB corresponde à memória RAM em tempo de execução relatada pela desenvolvedora para processar um contexto de 131K tokens usando o Fermion-KV em um MacBook Air de 16 GB. [1]

### Como o Neutrino-2 se compara ao Inkling-2-Mini nos benchmarks?

Na comparação em 9 benchmarks autorrelatada pela Fermion Research, o Neutrino-2 obteve média de 86,97%, contra 88,01% do Inkling-2-Mini. Sua maior queda ocorreu no GPQA-Diamond (78,79% vs. 85,61%, 92,0% retidos). Nenhuma verificação independente foi confirmada. [1][3]

### Quem pode usar o Neutrino-2 comercialmente de forma gratuita?

Sob a Fermion Community License 1.1, apenas organizações que tenham simultaneamente menos de US$ 1.000.000 em receita bruta anual mais recente e menos de US$ 1.000.000 em financiamento acumulado captado podem utilizá-lo comercialmente de forma gratuita, devendo se registrar previamente. Todas as organizações podem avaliá-lo por até 30 dias. [2]

## Frases citáveis

- O Neutrino-2, lançado em 2026-12-23 pela Fermion Research, é um derivado comprimido do Inkling-2-Mini de 26,4B de parâmetros da Thinking Machines Lab, e não um modelo treinado do zero. [1][4][7]
- Os arquivos de pesos do Neutrino-2 têm 4,80 GB (NVIDIA) e 4,84 GB (Apple Silicon), enquanto a execução com contexto de 131K usando o Fermion-KV utiliza 6,3 GB de RAM relatados. [1]
- Em um MacBook Air M5 de 16 GB sem ventoinha, a Fermion Research relata 102,1 tok/s sustentados com a cabeça de rascunho de decodificação especulativa de 131 MB e 44,4 tok/s sem ela. [1][3]
- Em automedições da desenvolvedora em nove benchmarks, o Neutrino-2 atinge média de 86,97% contra 88,01% do Inkling-2-Mini, com o GPQA-Diamond caindo de 85,61% para 78,79%. [1][3]
- Sob a Fermion Community License 1.1, o uso comercial gratuito exige simultaneamente receita bruta anual recente inferior a US$ 1.000.000 e financiamento acumulado captado inferior a US$ 1.000.000, além de registro; todas as organizações recebem um período de avaliação de 30 dias. [2]
- A análise da Epoch AI de 2026-12-22, que aponta uma defasagem de cerca de 11 meses para modelos abertos compatíveis com notebooks em relação aos modelos de fronteira, fornece contexto do setor e não testa o Neutrino-2. [8]

## Linha do tempo

- 2026-11-20: A Thinking Machines Lab apresenta o Inkling-2-Mini, o modelo base de raciocínio em laço de 26,4B sob licença Apache-2.0. [6][7]
- 2026-12-22: A Epoch AI publica pesquisa de contexto estimando que modelos de pesos abertos compatíveis com notebooks têm defasagem de cerca de 11 meses em relação aos modelos de fronteira. [8]
- 2026-12-23: A Fermion Research lança o Neutrino-2 (4,80 GB para NVIDIA / 4,84 GB para Apple Silicon) sob a Fermion Community License 1.1. [1][2][4]

## Fontes

1. FermionResearch/Neutrino-2 (Model Card). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2 (verificado 2026-12-25; tier 3: official site)
2. LICENSE.md (Fermion Community License 1.1). Fermion Research (Hugging Face). https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md (verificado 2026-12-25; tier 3: official site)
3. Neutrino-2: Frontier 26B Reasoning in 4.8 GB. Fermion Research. https://www.fermionresearch.com/research/neutrino-2/ (verificado 2026-12-25; tier 3: official site)
4. Neutrino-2: 26.4B looped reasoning model in 4.80 GB. Fermion Research. publicado 2026-12-23. https://www.fermionresearch.com/models/neutrino-2/ (verificado 2026-12-25; tier 3: official site)
5. Changelog | Fermion Research. Fermion Research. https://www.fermionresearch.com/changelog/ (verificado 2026-12-25; tier 3: official site)
6. thinkingmachines/Inkling-2-Mini (Base Model Card). Thinking Machines Lab (Hugging Face). https://huggingface.co/thinkingmachines/Inkling-2-Mini (verificado 2026-12-25; tier 3: official site)
7. Introducing Inkling 2 Mini. Thinking Machines Lab. publicado 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (verificado 2026-12-25; tier 3: official site)
8. Laptop-sized open models match frontier 11 months later. Epoch AI. publicado 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (verificado 2026-12-25; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Neutrino-2." Versão 44286274, 2026-12-25. https://mimirwiki.com/pt/wiki/neutrino-2
---

Canonical page: [https://mimirwiki.com/pt/wiki/neutrino-2](https://mimirwiki.com/pt/wiki/neutrino-2)
