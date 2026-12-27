---
title: "Modelo de mundo e ação (WAM)"
subtitle: "Tipo de modelo de IA para robôs que prevê como uma cena mudará e o que o robô deve fazer"
canonical_url: https://mimirwiki.com/pt/wiki/world-action-model
language: pt
page_class: concept
revision_sha256: 9838270e8a12f823f0453cd441fc370397e6d7c4fcdee0ef61f6a09c6b1229d5
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/world-action-model.md
  txt: https://mimirwiki.com/pt/wiki/world-action-model.txt
  json: https://mimirwiki.com/pt/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/pt/wiki/world-action-model.jsonld
translations:
  en: https://mimirwiki.com/wiki/world-action-model
  ko: https://mimirwiki.com/ko/wiki/world-action-model
  ja: https://mimirwiki.com/ja/wiki/world-action-model
  zh: https://mimirwiki.com/zh/wiki/world-action-model
  es: https://mimirwiki.com/es/wiki/world-action-model
  de: https://mimirwiki.com/de/wiki/world-action-model
  fr: https://mimirwiki.com/fr/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  it: https://mimirwiki.com/it/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/pt/wiki/world-action-model](https://mimirwiki.com/pt/wiki/world-action-model)

# Modelo de mundo e ação (WAM)

> Um modelo de mundo e ação (WAM, na sigla em inglês) é um modelo de IA para robôs que prevê como uma cena mudará juntamente com as ações que o robô deve executar. A maioria dos WAMs parte de um modelo de geração de vídeo, enquanto os modelos de visão, linguagem e ação (VLA) partem de um modelo treinado em imagens e texto. Em uma pré-publicação de dezembro de 2026, um WAM superou um modelo VLA construído e treinado de forma equivalente em 62 de 114 tarefas simuladas. No mesmo estudo, outro modelo VLA, o π0.5, teve desempenho superior a ambos em um robô real, concluindo 93 de 100 tentativas contra 78 e 72. A geração de vídeo futuro também torna muitos WAMs lentos.

Um modelo de mundo e ação (em inglês: world action model, ou WAM) é um modelo de inteligência artificial (IA) para robôs que prevê como a cena à frente do robô mudará e quais ações o robô deve tomar. A maioria é construída sobre modelos treinados para gerar vídeo, de modo que aprendem como os objetos se movem a partir de grandes volumes de filmagens. Eles costumam ser comparados com os modelos de visão, linguagem e ação (em inglês: vision-language-action, ou VLA), que são construídos sobre modelos treinados em imagens e texto e passam diretamente da visualização atual e de uma instrução para uma ação. A maior parte das comparações publicadas data de 2026 e nem todas favorecem a mesma abordagem.

**Também conhecido como:** WAM, Modelo de Mundo e Ação, modelo de mundo-ação

## Fatos principais

- **O que prevê:** Cenas futuras e ações do robô [1]
- **Principais tipos:** Em cascata (primeiro o futuro, depois a ação) e conjunto (ambos simultaneamente) [2]
- **Modelos da NVIDIA:** DreamZero e GR00T 2 (em 2026-12-27) [1]
- **Custo de gerar vídeo futuro, em um teste:** 399,91 ms por previsão em vez de 83,25 ms [8]
- **Tentativas concluídas em robô real, em um estudo:** WAM 78, VLA equivalente 72, π0.5 (VLA) 93, de 100 cada [8]

## Dados básicos

- **Sigla:** WAM [1]
- **Área:** Robótica, IA incorporada [2]
- **Prevê:** Estados futuros do mundo e ações do robô [2]
- **Tipos:** Em cascata, conjunto [2]
- **Ponto de partida habitual:** Modelo de vídeo pré-treinado [9]
- **Exemplo inicial da ideia:** UniPi (2023) [4]
- **Modelos da NVIDIA:** DreamZero, GR00T 2 [1]
- **Outros modelos em testes publicados:** LingBot-VA, Cosmos-Policy, Fast-WAM [9]
- **Geralmente comparado com:** Modelos de visão, linguagem e ação (VLA) [9]

## O que é um modelo de mundo e ação e como ele difere de um modelo VLA

O glossário da NVIDIA descreve um modelo de mundo e ação como um modelo de IA para robótica que prevê estados futuros do mundo juntamente com as ações do robô.[1] Uma revisão publicada em maio de 2026 apresenta uma definição semelhante e separa dois tipos. Os modelos **em cascata** (cascaded) primeiro preveem o futuro e depois calculam as ações a partir dele. Os modelos **conjuntos** (joint) preveem o futuro e as ações ao mesmo tempo.[2]

Um **modelo de mundo** (world model) comum prevê como uma cena mudará, mas não controla um robô. Um modelo de mundo e ação conecta essa previsão a ações que o robô pode executar.[12]

|  | Modelo de visão, linguagem e ação (VLA) | Modelo de mundo e ação (WAM) |
| --- | --- | --- |
| Ponto de partida | Um modelo treinado em imagens e texto[1][9] | Um modelo treinado em vídeo[1][9] |
| O que aprende | Ir da visualização atual e de uma instrução para uma ação[1][2] | Como a cena mudará, juntamente com a ação[1][2] |
| Quando o robô opera | Prevê a ação diretamente[1] | Prevê imagens futuras também, ou pula essa etapa para economizar tempo, como faz o Fast-WAM[7] |
| Pontos fracos relatados | Novos movimentos físicos em locais desconhecidos[3] | Lento ao gerar o futuro; mais fraco quando a câmera ou a posição inicial do robô muda[9] |

A fronteira entre os dois não é rígida. Os autores do JAM, uma pré-publicação de outubro de 2026, argumentam que o debate mistura três escolhas distintas: de qual modelo pré-treinado partir, se o treinamento deve incluir a previsão do futuro e se essa previsão deve ser mantida quando o robô opera.[11]

## História dos modelos de mundo e ação e exemplos conhecidos

A ideia de controlar um robô por meio de vídeo gerado surgiu antes do próprio nome. O **UniPi**, publicado no arXiv em 31 de janeiro de 2023 e apresentado na conferência NeurIPS 2023, gerava um vídeo do objetivo descrito em uma instrução de texto e, em seguida, extraía as ações do robô a partir desse vídeo.[4]

- **DreamZero** (pesquisadores da NVIDIA, 17 de fevereiro de 2026) é construído sobre um modelo de vídeo com 14 bilhões de parâmetros e controla um robô 7 vezes por segundo. Nos próprios testes em robôs realizados pelos autores, ele generalizou para novas tarefas e locais mais que o dobro de vezes melhor do que os modelos VLA existentes.[3]
- **Fast-WAM** (17 de março de 2026) aprende a partir de vídeo futuro durante o treinamento, mas não o gera quando o robô está em operação. Seus autores relatam 190 ms por previsão, sendo mais de 4 vezes mais rápido do que os WAMs que imaginam o futuro primeiro.[7]
- **GR00T 2** (NVIDIA, novembro de 2026) prevê vídeo futuro e ações do robô em conjunto. A NVIDIA havia apresentado uma prévia dele em 16 de março de 2026 sob o nome GR00T N2.[5][6] Ele foi treinado em 402.730 horas de vídeo filmadas por pessoas a partir de seu próprio ponto de vista, 10.184 horas de demonstrações com uma garra manual e 23.500 horas de trabalho robótico controlado remotamente.[5] Em 50 tarefas que o robô nunca havia praticado, a NVIDIA relata 40% de sucesso sem demonstração e 95% após cinco demonstrações por tarefa.[5] Em 27 de dezembro de 2026, a página do projeto listava o código como disponível em dezembro.[5]

## Testes comparando modelos de mundo e ação com modelos VLA

Duas pré-publicações comparam as abordagens diretamente. Os números abaixo são dos próprios autores, e nenhuma das páginas no arXiv menciona aceitação por periódico ou conferência.[8][9] LIBERO, RoboTwin e RoboCasa são conjuntos de tarefas simuladas para testar como robôs manipulam objetos. LIBERO-Plus e RoboTwin 2.0-Plus adicionam variações como diferentes iluminações, planos de fundo ou formulações de texto.[8][9]

| Teste | WAM | VLA |
| --- | --- | --- |
| 114 tarefas simuladas, modelos equivalentes (dezembro de 2026)[8] | W-WAM venceu 62 tarefas, com 20 empates | Q-VLA venceu o restante |
| Braço robótico real, 4 tarefas, 100 tentativas por modelo[8] | W-WAM: 78 concluídas | Q-VLA: 72; **π0.5: 93** |
| Mesmo robô com objetos distratores, 120 tentativas por modelo[8] | W-WAM: 40,0% | Q-VLA: 26,7%; **π0.5: 68,3%** |
| RoboTwin 2.0-Plus (versão de julho de 2026)[9] | **LingBot-VA: 74,2%**; Fast-WAM: 72,7% | π0.5: 58,6% |
| LIBERO-Plus (versão de julho de 2026)[9] | Cosmos-Policy: 82,2% | **π0.5: 85,7%** |

No estudo de dezembro, o W-WAM e o Q-VLA foram treinados nos mesmos dados robóticos com o mesmo tipo de módulo de ação, permitindo uma comparação direta. O outro modelo VLA, o π0.5, possuía seu próprio treinamento robótico prévio, e os autores o utilizam como referência externa.[8] Quando removeram a parte de vídeo do treinamento do W-WAM, ele ficou atrás do Q-VLA em todos os seis cenários testados.[8]

Outros trabalhos buscam simplificar os WAMs. O JAM mantém a previsão do futuro apenas durante o treinamento e obteve 64,5% no LIBERO-Plus, contra 55,3% do Fast-WAM.[11] O FAR prevê ações diretamente a partir de características fixas de imagem e relatou 98,50% no LIBERO.[10]

## Velocidade e outros limites dos modelos de mundo e ação

Gerar o futuro leva tempo. No estudo de dezembro de 2026, permitir que o W-WAM gerasse vídeo futuro aumentou sua taxa de sucesso no LIBERO-Plus de 87,17% para 90,31%, mas cada previsão levou 399,91 ms em vez de 83,25 ms, ou seja, 4,8 vezes mais tempo.[8] O estudo de julho de 2026 constatou que os WAMs que preveem estados futuros durante a execução eram pelo menos 4,8 vezes mais lentos do que o π0.5, que precisava de 63 ms. O Fast-WAM, que pula essa etapa, foi 3,0 vezes mais lento de acordo com as medições de seus próprios autores.[9]

Os WAMs mantiveram bom desempenho quando a iluminação, o ruído da imagem ou a disposição dos objetos mudaram, mas permaneceram vulneráveis a alterações no ângulo da câmera ou na posição inicial do robô.[9] A NVIDIA aponta mais dois problemas: modelos treinados em vídeo bidimensional podem calcular mal a profundidade, e transferir um modelo para um robô com formato diferente ainda requer treinamento adicional.[1]

## Perguntas frequentes

### O que é um modelo de mundo e ação?

Um modelo de mundo e ação (WAM) é um modelo de IA para robôs que prevê como a cena mudará e quais ações o robô deve tomar. A maioria é construída sobre modelos treinados para gerar vídeo. [1][2][9]

### Qual é a diferença entre um modelo de mundo e um modelo de mundo e ação?

Um modelo de mundo prevê como uma cena mudará. Um modelo de mundo e ação também fornece as ações que um robô deve executar, podendo assim ser usado para controlar o robô. [12]

### Qual é a diferença entre um WAM e um modelo VLA?

Um modelo VLA parte de um modelo treinado em imagens e texto e vai diretamente da visualização atual para uma ação. Um WAM geralmente parte de um modelo de vídeo e aprende como a cena mudará juntamente com a ação. [1][9]

### Os modelos de mundo e ação são melhores do que os modelos VLA?

Depende do teste. Em uma pré-publicação de dezembro de 2026, um WAM superou um modelo VLA treinado de forma equivalente em 62 de 114 tarefas simuladas. O modelo VLA π0.5 saiu-se melhor do que ambos em um robô real, concluindo 93 de 100 tentativas contra 78 do WAM. [8]

### Por que os modelos de mundo e ação são lentos?

Muitos deles geram imagens do futuro antes que o robô se mova, o que exige grande capacidade computacional. Em um teste, cada previsão levou 399,91 ms com vídeo futuro e 83,25 ms sem ele. O Fast-WAM e arquiteturas semelhantes pulam essa etapa quando o robô está em operação. [7][8]

### O GR00T 2 da NVIDIA é um modelo de mundo e ação?

Sim. A NVIDIA descreve o GR00T 2, lançado em novembro de 2026, como um modelo de mundo e ação que prevê vídeo futuro e ações do robô em conjunto. A NVIDIA havia apresentado uma prévia dele em março de 2026 como GR00T N2. [5][6]

## Frases citáveis

- Um modelo de mundo e ação é um modelo de IA para robôs que prevê estados futuros do mundo juntamente com ações do robô. [1][2]
- Uma revisão de maio de 2026 divide os modelos de mundo e ação em modelos em cascata, que preveem o futuro primeiro, e modelos conjuntos, que preveem o futuro e as ações simultaneamente. [2]
- O UniPi, publicado em janeiro de 2023, gerava um vídeo do objetivo e extraía as ações do robô a partir desse vídeo. [4]
- A NVIDIA lançou o GR00T 2, um modelo de mundo e ação treinado em 402.730 horas de vídeo humano em primeira pessoa, em novembro de 2026. [5]
- Em uma pré-publicação de dezembro de 2026, o modelo de mundo e ação W-WAM superou o modelo VLA equivalente Q-VLA em 62 de 114 tarefas simuladas, com 20 empates. [8]
- Em um braço robótico real na mesma pré-publicação, o modelo VLA π0.5 concluiu 93 de 100 tentativas, o W-WAM 78 e o Q-VLA 72. [8]
- Gerar vídeo futuro elevou o tempo por previsão do W-WAM de 83,25 ms para 399,91 ms em uma pré-publicação de dezembro de 2026. [8]

## Linha do tempo

- 2023-01-31: O UniPi, que controla um robô por meio de vídeo gerado, é publicado no arXiv. [4]
- 2026-02-17: Pesquisadores da NVIDIA publicam o DreamZero, um modelo de mundo e ação com 14 bilhões de parâmetros. [3]
- 2026-03-16: A NVIDIA apresenta uma prévia do GR00T N2, posteriormente batizado de GR00T 2. [6]
- 2026-03-17: O Fast-WAM é publicado no arXiv. [7]
- 2026-05-12: Uma revisão define os modelos de mundo e ação e os divide nos tipos em cascata e conjunto. [2]
- 2026-11: A NVIDIA lança o GR00T 2. [5]
- 2026-12-24: Uma pré-publicação compara um WAM e um modelo VLA construídos e treinados de forma equivalente. [8]

## Fontes

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (verificado 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). publicado 2026-05-12. https://arxiv.org/abs/2605.12090 (verificado 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). publicado 2026-02-17. https://arxiv.org/abs/2602.15922 (verificado 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). publicado 2023-01-31. https://arxiv.org/abs/2302.00111 (verificado 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. publicado 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (verificado 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. publicado 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (verificado 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). publicado 2026-03-17. https://arxiv.org/abs/2603.16666 (verificado 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). publicado 2026-12-24. https://arxiv.org/abs/2612.41454 (verificado 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). publicado 2026-07-30. https://arxiv.org/abs/2603.22078 (verificado 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). publicado 2026-12-04. https://arxiv.org/abs/2612.07966 (verificado 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). publicado 2026-10-27. https://arxiv.org/abs/2610.37219 (verificado 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). publicado 2026-07-01. https://arxiv.org/abs/2607.00836 (verificado 2026-12-27; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Modelo de mundo e ação (WAM)." Versão 9838270e, 2026-12-27. https://mimirwiki.com/pt/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/pt/wiki/world-action-model](https://mimirwiki.com/pt/wiki/world-action-model)
