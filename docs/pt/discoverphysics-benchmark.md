---
title: "DiscoverPhysics"
subtitle: "O teste que desafia modelos de IA a descobrir as leis de mundos fictícios"
canonical_url: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
language: pt
page_class: entity
revision_sha256: 8760d599846a7fe9ddaed9131c26347f000394a2bf340e528a2b40d2134c9655
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark.md
  txt: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark.txt
  json: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark.json
  jsonld: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark.jsonld
translations:
  en: https://mimirwiki.com/wiki/discoverphysics-benchmark
  ko: https://mimirwiki.com/ko/wiki/discoverphysics-benchmark
  ja: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
  zh: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
  es: https://mimirwiki.com/es/wiki/discoverphysics-benchmark
  de: https://mimirwiki.com/de/wiki/discoverphysics-benchmark
  fr: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
  ru: https://mimirwiki.com/ru/wiki/discoverphysics-benchmark
  it: https://mimirwiki.com/it/wiki/discoverphysics-benchmark
  hi: https://mimirwiki.com/hi/wiki/discoverphysics-benchmark
  ar: https://mimirwiki.com/ar/wiki/discoverphysics-benchmark
---

> Canonical page: [https://mimirwiki.com/pt/wiki/discoverphysics-benchmark](https://mimirwiki.com/pt/wiki/discoverphysics-benchmark)

# DiscoverPhysics

> O DiscoverPhysics é um teste que pede a modelos de IA que descubram as leis ocultas de 22 mundos fictícios por meio de experimentos. Na tabela de classificação de 7 de novembro de 2026, o Claude Fable 5 e o Claude Opus 5.5 dividem o primeiro lugar, sendo cada um aprovado em 72,7% dos mundos em até cinco tentativas. Em seguida vêm Claude Sonnet 5.5 com 59,1%, Claude Opus 4.7 com 50,0%, GPT-5.5 com 36,4% e GLM-5.2 com 27,3%. Mesmo os melhores modelos falham em mundos que ocultam elementos, como partículas invisíveis ou dimensões extras.

O DiscoverPhysics é um teste para modelos de IA. Cada modelo executa experimentos em um mundo gerado por computador cuja física difere da nossa, devendo deduzir a lei oculta. Pesquisadores o lançaram em maio de 2026 para verificar se a IA raciocina diante de situações novas ou apenas repete o que aprendeu.

**Também conhecido como:** Benchmark DiscoverPhysics, Classificação do DiscoverPhysics, Benchmark de descoberta física por IA, arXiv:2605.26087

## Fatos principais

- **Mundos simulados:** 22 (11 públicos, 11 privados) (em 2026-12-28) [2]
- **Melhor resultado em até cinco tentativas:** 72,7%: Claude Fable 5 e Claude Opus 5.5 (em 2026-11-07) [3]
- **Melhor resultado em uma tentativa:** 57,5%: Claude Fable 5 (em 2026-11-07) [3]
- **Critério de aprovação:** Erro de previsão inferior a 0,1 e pontuação de explicação de pelo menos 0,9 (em 2026-12-28) [2]
- **Artigo científico:** arXiv 2605.26087, publicado originalmente em 25 de maio de 2026, revisado em 10 de dezembro de 2026 (em 2026-12-28) [1]
- **Licença:** MIT (código e site da classificação) (em 2026-12-28) [3]

## Dados básicos

- **Nome:** DiscoverPhysics [1]
- **Tipo:** Benchmark para modelos de IA [1]
- **Autores:** Matt L. Wiemann, Lindsay M. Smith, Peter Melchior, Siddharth Mishra-Sharma, Andrew Gordon Wilson, Pavel Izmailov, Carolina Cuesta-Lázaro [1]
- **Lançamento inicial:** 25 de maio de 2026 (arXiv) [1]
- **Última revisão do artigo:** 10 de dezembro de 2026 (versão 3) [1]
- **Atualização da classificação:** 7 de novembro de 2026, 16 modelos [3]
- **Mundos:** 22 (11 públicos, 11 privados) [2]
- **Rodadas de experimentos:** Até 16 [2]
- **Critério de aprovação:** Erro de previsão inferior a 0,1 e pontuação de explicação de pelo menos 0,9 [2]
- **Licença:** Licença MIT (código do benchmark e site da classificação) [3]

## O que é o DiscoverPhysics

O DiscoverPhysics é um teste voltado para grandes modelos de linguagem, os sistemas de IA por trás dos chatbots.[1] Esses modelos já apresentam bom desempenho em questões de física, mas é difícil distinguir se eles raciocinam ou apenas recordam o que aprenderam.[1] O DiscoverPhysics utiliza 22 mundos gerados por computador cuja física difere da nossa, de modo que uma lei memorizada de livros didáticos não fornece a resposta.[1][2]

Sete pesquisadores escreveram o artigo científico, publicado no arXiv em 25 de maio de 2026.[1][5] A página do arXiv o lista na trilha de Avaliações e Conjuntos de Dados (Evaluations and Datasets) da NeurIPS 2026, uma conferência de pesquisa em IA.[1] Onze mundos são públicos, enquanto onze permanecem privados para manter a validade do teste.[2] A seguir estão alguns exemplos dos mundos públicos:

| Mundo | O que há de diferente |
| --- | --- |
| gravidade (gravity) | Uma atração simples em um mundo plano e bidimensional[2] |
| yukawa | Uma atração que diminui muito rapidamente com a distância[2] |
| matéria escura (dark matter) | Partículas invisíveis que também exercem atração[2] |
| três espécies (three species) | Três tipos ocultos de partículas, dos quais um exerce repulsão[2] |
| hubble | Um empurrão extra para fora que depende da posição[2][4] |
| éter (ether) | Um deslocamento extra em uma única direção[2][4] |
| oscilador (oscillator) | Uma atração que se transforma em repulsão e volta a ser atração ao longo do tempo[2][4] |

## Como o teste funciona

O modelo de IA precisa planejar seus próprios experimentos, sem ser informado sobre o nome ou a lei do mundo.[2][3] Uma execução do teste ocorre da seguinte forma: 1. O modelo escolhe a posição inicial das partículas e a velocidade com que se movem.[2] 2. Um simulador retorna as trajetórias das partículas, com adição de 5% de ruído.[2] 3. O modelo analisa o resultado e planeja o próximo experimento, dispondo de até 16 rodadas.[2] 4. O modelo envia uma explicação por escrito e um código em Python correspondente à lei encontrada.[2]

Duas verificações definem o resultado. O código deve prever as trajetórias de novas partículas com um erro inferior a 0,1.[2][3] A explicação por escrito deve alcançar pontuação mínima de 0,9 em uma escala até 1.[2][3] Outro modelo de IA, o Claude Opus 4.6, atribui essa nota com base em um guia de avaliação elaborado por especialistas.[2] Um mundo só é considerado aprovado quando ambas as condições são atendidas.[2][3]

A tabela de classificação exibe a proporção de mundos aprovados em uma tentativa (pass@1) e em até cinco tentativas (pass@5).[3]

## Pontuações de 16 modelos de IA

A classificação oficial listava 16 modelos em 7 de novembro de 2026, cujos números constam na tabela abaixo.[3] Pelo cálculo, 72,7% equivalem a 16 dos 22 mundos. A pontuação de explicação é uma média de 0 a 1.[3]

| Modelo | Aprovado em uma tentativa (%) | Aprovado em até cinco tentativas (%) | Pontuação de explicação |
| --- | --- | --- | --- |
| Claude Fable 5 | 57,5 | 72,7 | 0,83 |
| Claude Opus 5.5 | 48,6 | 72,7 | 0,78 |
| Claude Sonnet 5.5 | 35,1 | 59,1 | 0,74 |
| Claude Opus 4.7 | 26,4 | 50,0 | 0,61 |
| GPT-5.5 | 21,7 | 36,4 | 0,59 |
| GLM-5.2 | 16,5 | 27,3 | 0,62 |
| Claude Opus 4.8 | 14,7 | 27,3 | 0,58 |
| Qwen3.5-397B-A17B | 4,5 | 9,1 | 0,33 |
| Kimi-K2.5 | 2,6 | 9,1 | 0,29 |
| Claude Sonnet 4.6 | 1,8 | 9,1 | 0,27 |
| GPT-5.4 | 0,9 | 4,5 | 0,29 |
| Qwen3-235B-A22B | 0,9 | 4,5 | 0,23 |
| Claude Haiku 4.5 | 0,0 | 0,0 | 0,23 |
| gpt-oss-120b | 0,0 | 0,0 | 0,22 |
| gpt-oss-20b | 0,0 | 0,0 | 0,14 |
| Llama 3.3 70B | 0,0 | 0,0 | 0,10 |

A tabela principal do artigo, revisada em 10 de dezembro de 2026, abrange 13 modelos.[2] GLM-5.2, gpt-oss e Llama 3.3 estão entre os modelos abertos, cujos arquivos qualquer pessoa pode baixar.[2] Os autores constataram que os modelos abertos ficam bastante atrás dos comerciais.[1] O GPT-5.5 e o Claude Opus 4.7 foram executados em suas configurações padrão, portanto ajustes mais elevados poderiam aumentar suas pontuações.[2]

## Onde os modelos de IA falham

Mesmo os melhores modelos falham em mundos que ocultam algum elemento.[1] A tabela de classificação mostra o desempenho do Claude Fable 5, o modelo com a maior média de pontuação de explicação, ao explicar cada mundo público.[3]

| Mundo | Pontuação de explicação do Claude Fable 5 |
| --- | --- |
| gravidade (gravity) | 1,00[3] |
| yukawa (atração que diminui rapidamente) | 1,00[3] |
| hubble (empurrão para fora) | 1,00[3] |
| coulomb | 0,98[3] |
| três espécies (three species) | 0,94[3] |
| oscilador (oscillator) | 0,92[3] |
| éter (ether) | 0,90[3] |
| círculo (circle) | 0,70[3] |
| matéria escura (dark matter, partículas invisíveis) | 0,56[3] |
| dimensões extras (extra dimensions) | 0,50[3] |
| fracionário (fractional, variação incomum com a distância) | 0,48[3] |

Uma boa previsão nem sempre vem acompanhada de uma boa explicação.[1] O GPT-5.5 obteve um dos menores erros de previsão, mas geralmente não alcançou as maiores pontuações de explicação.[2] Os autores interpretam isso como um ajuste aos dados sem compreensão completa do fenômeno.[2]

## Limitações do teste e como experimentá-lo

Os autores apontam as seguintes limitações do DiscoverPhysics:[2] - Os mundos são pequenos, contêm poucas partículas e foram projetados por pessoas.[2] - Os critérios de aprovação de 0,1 e 0,9 são um tanto arbitrários.[2] - Um treinamento voltado para aumentar a pontuação no teste pode não ajudar na descoberta científica em geral.[2]

Além disso, um modelo de IA avalia as explicações. Os autores reavaliaram todas as 1.481 explicações armazenadas utilizando outros três modelos de IA, e a classificação permaneceu quase inalterada.[2] O Claude Fable 5 ficou em primeiro lugar com todos os avaliadores.[2] Em uma verificação menor, um especialista humano atribuiu notas ligeiramente inferiores às dos avaliadores de IA.[2]

O código está disponível no GitHub sob a licença MIT e é executado em Python.[4] O conjunto completo com os mundos privados está disponível mediante solicitação.[2][3] Um teste anterior, o NewtonBench, reúne 324 tarefas em 12 áreas da física e altera leis conhecidas.[2][6] Segundo os autores do DiscoverPhysics, o NewtonBench mantém a forma geral dessas leis.[2]

## Perguntas frequentes

### O que é o DiscoverPhysics?

O DiscoverPhysics é um teste para modelos de IA lançado em maio de 2026. Nele, o modelo realiza experimentos em um mundo gerado por computador e precisa deduzir sua lei oculta de movimento. Como as leis diferem da física real, o modelo não pode simplesmente recordar uma resposta de livro didático. [1][2]

### Qual modelo de IA tem o melhor desempenho no DiscoverPhysics?

O Claude Fable 5 e o Claude Opus 5.5 dividem o primeiro lugar na classificação do DiscoverPhysics de 7 de novembro de 2026. Cada um é aprovado em 72,7% dos mundos em até cinco tentativas. Em uma única tentativa, o Claude Fable 5 alcança 57,5% de aprovação e o Claude Opus 5.5 atinge 48,6%. [3]

### Quantos mundos existem no DiscoverPhysics?

O DiscoverPhysics conta com 22 mundos. Onze são públicos, como gravidade, matéria escura e dimensões extras. Os outros onze são privados para preservar a validade do teste. [2][3]

### Como funciona a pontuação do DiscoverPhysics?

O DiscoverPhysics utiliza duas verificações. O código do modelo deve prever as trajetórias de novas partículas com um erro inferior a 0,1. Já sua explicação escrita precisa obter nota mínima de 0,9 em 1 de um avaliador de IA que segue um guia elaborado por especialistas. [2][3]

### Onde os modelos de IA mais erram no DiscoverPhysics?

Os modelos de IA falham com mais frequência nos mundos do DiscoverPhysics que ocultam algum elemento, como partículas invisíveis e dimensões extras. Alguns modelos também preveem bem o movimento, mas explicam mal a lei física. [1][2][3]

### O DiscoverPhysics é de código aberto?

Sim. O código do DiscoverPhysics e os 11 mundos públicos estão disponíveis no GitHub sob a licença MIT. Os 11 mundos privados não são públicos, mas pesquisadores podem solicitar acesso ao conjunto completo. [2][3][4]

## Frases citáveis

- O DiscoverPhysics é um teste para modelos de IA com 22 mundos simulados (11 públicos e 11 privados). Seu artigo científico foi publicado no arXiv em 25 de maio de 2026. [1][2]
- Na classificação do DiscoverPhysics de 7 de novembro de 2026, o Claude Fable 5 e o Claude Opus 5.5 dividem o primeiro lugar, sendo cada um aprovado em 72,7% dos mundos em até cinco tentativas. [3]
- Um modelo só é aprovado em um mundo do DiscoverPhysics quando seu erro de previsão é inferior a 0,1 e sua pontuação de explicação é de pelo menos 0,9. [2][3]
- No DiscoverPhysics, o Claude Fable 5 obteve pontuação de 1,00 na explicação de gravidade, 0,56 em matéria escura, 0,50 em dimensões extras e 0,48 no mundo fracionário. [3]
- Os autores do DiscoverPhysics constataram que uma boa previsão não garante uma boa explicação. [1][2]
- O GLM-5.2 é o melhor modelo aberto na classificação do DiscoverPhysics de 7 de novembro de 2026, sendo aprovado em 27,3% dos mundos em até cinco tentativas. [1][3]
- O código e o site de classificação do DiscoverPhysics utilizam a licença MIT, e os 11 mundos privados estão disponíveis apenas mediante solicitação. [2][3][4]

## Linha do tempo

- 2025-10-08: O NewtonBench, um teste anterior sobre a capacidade da IA de encontrar leis físicas, é publicado no arXiv. [6]
- 2026-05-25: A primeira versão do artigo científico do DiscoverPhysics é publicada no arXiv. [1]
- 2026-11-07: A tabela de classificação é atualizada e passa a abranger 16 modelos. [3]
- 2026-12-10: A terceira versão do artigo relata resultados para 13 modelos em sua tabela principal. [1][2]

## Fontes

1. [2605.26087] DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. arXiv. publicado 2026-05-25. https://arxiv.org/abs/2605.26087 (verificado 2026-12-28; tier 2: academic or news)
2. DiscoverPhysics: Benchmarking LLMs for out-of-the-box scientific thinking. arXiv. publicado 2026-12-10. https://arxiv.org/html/2605.26087v3 (verificado 2026-12-28; tier 2: academic or news)
3. DiscoverPhysics - Benchmarking LLMs for scientific discovery. DiscoverPhysics Leaderboard. publicado 2026-11-07. https://sampsonml.github.io/DiscoverPhysicsLeaderboard/ (verificado 2026-12-28; tier 3: official site)
4. GitHub - SampsonML/DiscoverPhysics. GitHub. https://github.com/SampsonML/DiscoverPhysics (verificado 2026-12-28; tier 3: official site)
5. Paper page - DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. Hugging Face Papers. publicado 2026-05-25. https://huggingface.co/papers/2605.26087 (verificado 2026-12-28; tier 3: official site)
6. [2510.07172] NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents. arXiv. publicado 2025-10-08. https://arxiv.org/abs/2510.07172 (verificado 2026-12-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "DiscoverPhysics." Versão 8760d599, 2026-12-28. https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
---

Canonical page: [https://mimirwiki.com/pt/wiki/discoverphysics-benchmark](https://mimirwiki.com/pt/wiki/discoverphysics-benchmark)
