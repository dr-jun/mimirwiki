---
title: "MiniCPM-o 5.5"
subtitle: "Modelo aberto de IA que ouve, assiste e fala ao mesmo tempo"
canonical_url: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
language: pt
page_class: entity
revision_sha256: 0806f15806aaed6b6c1f19b0efe9a1085db281aa20ad098cf58f2a0cf22ae6e7
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/pt/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/pt/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/pt/wiki/minicpm-o-5-5](https://mimirwiki.com/pt/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> O MiniCPM-o 5.5 é um modelo aberto de IA que ouve e fala ao mesmo tempo, com pesos gratuitos lançados sob a licença Apache 2.0 em 29 de dezembro de 2026. O MiniCPM-o 5.5 reage imediatamente quando o usuário interrompe ou altera um pedido e aciona ferramentas, como busca, enquanto ainda fala. O modelo possui 35 bilhões de parâmetros (valores numéricos internos aprendidos) e ativa cerca de 3 bilhões por vez. Os desenvolvedores afirmam que o MiniCPM-o 5.5 pode ser executado localmente em um iPad M4. Suas etiquetas oficiais de idioma listam apenas inglês e chinês.

O MiniCPM-o 5.5 é um modelo aberto de inteligência artificial (IA) que processa continuamente vídeo de câmera e áudio ao vivo enquanto fala e utiliza ferramentas externas. Pesquisadores do grupo THUNLP da Universidade de Tsinghua (Tsinghua University) e da empresa chinesa de IA ModelBest desenvolveram o MiniCPM-o 5.5 como um novo lançamento da série MiniCPM-o. A ModelBest abriu inicialmente o acesso via API em 23 de dezembro de 2026, e a OpenBMB lançou os pesos do modelo para download sob a licença Apache License 2.0 em 29 de dezembro de 2026.

**Também conhecido como:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## Fatos principais

- **Lançamento da API:** 23 de dezembro de 2026 [1]
- **Lançamento dos pesos do modelo:** 29 de dezembro de 2026 (Hugging Face e ModelScope) [1]
- **Licença:** Apache License 2.0 (código e pesos do modelo gratuitos) [2]
- **Tamanho do modelo:** 35 bilhões de parâmetros totais, cerca de 3 bilhões ativos por etapa (35B-A3B MoE) [6]
- **Etiquetas oficiais de idioma:** Apenas inglês e chinês (em 2026-12-30) [2]
- **Formatos de pesos:** BF16, GGUF, GPTQ, AWQ e INT4 [2]

## Dados básicos

- **Desenvolvedor:** THUNLP da Universidade de Tsinghua e ModelBest (OpenBMB) [6]
- **Data de lançamento da API:** 2026-12-23 [1]
- **Data de lançamento dos pesos do modelo:** 2026-12-29 [1]
- **Licença:** Apache License 2.0 [2]
- **Arquitetura:** Mistura de Especialistas (Mixture-of-Experts, MoE) 35B-A3B [1]
- **Parâmetros totais:** 35 bilhões [6]
- **Parâmetros ativos:** Cerca de 3 bilhões por etapa de inferência [6]
- **Janela de contexto:** 256K tokens (informado pelo Sina) [7]
- **Etiquetas oficiais de idioma:** Inglês, chinês [2]
- **Formatos publicados:** BF16, GGUF, GPTQ, AWQ, INT4 [2]
- **Meta de memória no dispositivo:** 7,58 GiB após otimização (reduzido de 42,4 GiB, dado do desenvolvedor) [1]
- **Aplicativo complementar para desktop:** CPM-o Desktop (Apache 2.0) [5]

## O que é o MiniCPM-o 5.5

O MiniCPM-o 5.5 é um modelo aberto de IA multimodal que assiste a vídeos ao vivo, ouve áudio, fala e aciona ferramentas externas ao mesmo tempo.[1][2] O laboratório de processamento de linguagem natural da Universidade de Tsinghua (THUNLP) e a empresa chinesa de IA ModelBest construíram o modelo no âmbito do projeto OpenBMB.[1][6] Os desenvolvedores descrevem o MiniCPM-o 5.5 como o que chamam de o primeiro modelo de agente omnimodal nativo full-duplex do mundo.[1][6]

A ModelBest apresentou o MiniCPM-o 5.5 em seu evento TechDay em 23 de dezembro de 2026, abrindo uma demonstração online e uma API para desenvolvedores.[1][6] Seis dias depois, em 29 de dezembro de 2026, a OpenBMB disponibilizou em código aberto os pesos do modelo para download, a documentação e os guias de implantação.[1] Reportagens anteriores do Pandaily e do Sina em 24 de dezembro cobriram o lançamento da API antes de os arquivos para download se tornarem públicos.[6][7] A tabela abaixo resume as especificações principais publicadas no GitHub e no Hugging Face da OpenBMB e em reportagens da imprensa até 30 de dezembro de 2026.[1][2][6]

| Item | Detalhes |
| --- | --- |
| Lançamento da API | 23 de dezembro de 2026 |
| Lançamento dos pesos do modelo | 29 de dezembro de 2026 |
| Licença | Apache 2.0 |
| Tamanho | 35 bilhões de parâmetros totais, cerca de 3 bilhões ativos por vez |
| Idiomas listados | Inglês, chinês |
| Formatos de arquivo | BF16, GGUF, GPTQ, AWQ, INT4 |

Parâmetros são os números internos aprendidos que um modelo de IA utiliza para compreender entradas e gerar respostas.[6] O MiniCPM-o 5.5 utiliza uma arquitetura de Mistura de Especialistas (Mixture-of-Experts, MoE) que armazena 35 bilhões de parâmetros no total, ativando apenas cerca de 3 bilhões em cada etapa.[6][7] O portal Sina informou que o MiniCPM-o 5.5 suporta uma janela de contexto de 256K tokens, o que define a quantidade de histórico de conversa que o modelo consegue manter ativa.[7]

## Como o MiniCPM-o 5.5 ouve, fala e age

O MiniCPM-o 5.5 utiliza interação full-duplex, um modo de comunicação bidirecional semelhante a uma chamada telefônica, no qual ambos os lados podem falar e ouvir simultaneamente.[1][2] Sistemas de voz anteriores normalmente aguardam o usuário parar de falar antes de processar uma resposta.[2][7] O MiniCPM-o 5.5 continua lendo quadros da câmera ao vivo e áudio do microfone mesmo enquanto fala ou executa ferramentas externas.[1][2]

A OpenBMB explica que o MiniCPM-o 5.5 opera sobre uma estrutura chamada OmniAgent-Flow.[1][2] O OmniAgent-Flow utiliza multiplexação por divisão de tempo (time-division multiplexing, TDM), uma técnica de escalonamento que divide cada segundo em intervalos rápidos para vídeo, áudio, fala, raciocínio e chamadas de ferramentas.[1][2] Como todos os fluxos compartilham uma única linha do tempo, o modelo se ajusta imediatamente quando o usuário interrompe ou altera as instruções.[1][2] O Pandaily observou que o modelo anterior MiniCPM-o 4.5 conseguia assistir, ouvir e falar ao mesmo tempo, enquanto o MiniCPM-o 5.5 adiciona raciocínio em tempo real e uso de ferramentas durante a conversa.[6]

Os desenvolvedores também podem personalizar o MiniCPM-o 5.5 por meio de uma camada chamada DuFlex.[1][2] A DuFlex permite aos desenvolvedores configurar o que o modelo monitora em transmissões de vídeo ou de tela, quando ele permanece em silêncio e se as respostas aparecem como fala ou cartões visuais.[2][6] Para tarefas mais longas, a OpenBMB lançou um aplicativo de código aberto chamado CPM-o Desktop.[5] O CPM-o Desktop mantém o MiniCPM-o 5.5 conduzindo a conversa ao vivo em primeiro plano enquanto envia tarefas longas para o segundo plano.[1][5] Por meio de um barramento de mensagens chamado AgentBus, o aplicativo coordena ferramentas de programação em segundo plano, como Codex e Claude Code.[1][5]

## Execução do MiniCPM-o 5.5 em um dispositivo ou servidor

A OpenBMB projetou o MiniCPM-o 5.5 para ser executado tanto em dispositivos locais quanto em motores de inferência em servidores.[1][2] A quantização é um método de compressão que armazena os números de um modelo com menor precisão, para que ele ocupe menos memória e rode mais rápido.[2][3] A OpenBMB afirma que seu software de escalonamento antecipado de especialistas Lookahead Expert Scheduling 2.0 (LES 2.0) e as otimizações de quantização reduziram o uso de memória no dispositivo em 82 por cento, passando de 42,4 GiB para 7,58 GiB.[1][2]

A OpenBMB relata que essas otimizações reduzem a latência de decisão P95 (o tempo necessário para os 5 por cento mais lentos das decisões por quadro) de 2,28 segundos para 0,88 segundo.[1][2] Com base nessas alterações, a OpenBMB afirma que o MiniCPM-o 5.5 pode executar interação full-duplex em tempo real localmente em um iPad M4.[1][2] Para computadores Mac com Apple Silicon, o repositório do CPM-o Desktop destaca uma configuração local Q4_K_M em um clique, recomendando 32 GB de memória unificada e cerca de 23 GiB para download.[5] O repositório GGUF no Hugging Face lista arquivos compactados, como 21,2 GB para Q4_K_M de 4 bits e 36,9 GB para Q8_0 de 8 bits.[3] O arquivo F16 de 16 bits sem compressão tem 69,4 GB.[3]

Para desenvolvedores que operam servidores locais ou em nuvem, a OpenBMB lista suporte para vLLM, vLLM-Omni, SGLang-Omni, llama.cpp, llama.cpp-omni e Hugging Face Transformers.[1][2] Na página oficial de modelos suportados pelo vLLM (Supported Models), o openbmb/MiniCPM-o-5_5 aparece sob a arquitetura MiniCPMO com uma observação de saída de texto.[4] A OpenBMB também afirma que o modelo foi executado em chips Huawei Ascend, Intel, AMD, MetaX, Houmo AI e Calculet desde o dia do lançamento, com mais chips suportados por meio do FlagOS.[1]

## Pontuações de testes do MiniCPM-o 5.5 divulgadas pelos desenvolvedores

A OpenBMB publicou pontuações de testes de desempenho (benchmarks) para o MiniCPM-o 5.5 em suas páginas no GitHub e no Hugging Face.[1][2] Todas as pontuações na tabela abaixo foram medidas e relatadas diretamente pelos desenvolvedores, e a OpenBMB descreve os resultados como o estado da arte entre modelos omnimodais com menos de 100 bilhões de parâmetros.[1][2]

| Teste | MiniCPM-o 5.5 | Modelo de comparação |
| --- | --- | --- |
| Omni-StreamingEval | 76,6 | Doubao-Seed-Realtime-1.0 61,5 |
| FDB v1.5 | 86,4 | GPT-Live-1 80,1 |
| FDB v3 | 60,0 | Gemini 4 Live 59,0 |

As pontuações apresentadas anteriormente no evento TechDay da ModelBest, em 23 de dezembro, diferiram ligeiramente em dois benchmarks.[6][7] O Pandaily e o Sina relataram números da apresentação do TechDay de 75,1 no Omni-StreamingEval e 88,3 no FDB v1.5, além de 60 por cento no FDB v3.[6][7] O Pandaily também informou pontuações dos desenvolvedores de 37 no OmniLiveAct, o teste próprio da ModelBest para uso de ferramentas durante transmissões ao vivo, e 87,7 no teste de agente de voz tau-Voice.[6]

O Sina divulgou números adicionais de avaliação da ModelBest comparando o MiniCPM-o 5.5 com o modelo de visão e linguagem MiniCPM-V 4.7 35B-A3B.[7] Nesses testes dos desenvolvedores, o MiniCPM-o 5.5 obteve média de 70,8 em compreensão visual e 79,4 em tarefas de linguagem.[7] A ModelBest apresentou esses resultados como evidência de que a adição de voz ao vivo preservou as capacidades essenciais de texto e imagem.[7]

## Licença, downloads e suporte a idiomas do MiniCPM-o 5.5

A OpenBMB distribui o código e os pesos do modelo MiniCPM-o 5.5 sob a licença Apache License 2.0.[1][2] Uma licença de software define os termos legais para o uso de códigos ou arquivos de modelos, e a Apache 2.0 permite o uso gratuito pessoal, acadêmico e comercial mediante atribuição.[1][2] O aplicativo complementar CPM-o Desktop da OpenBMB também é publicado sob a licença Apache License 2.0.[5]

Os usuários podem baixar os arquivos do MiniCPM-o 5.5 no Hugging Face e no ModelScope, enquanto a documentação e o código de configuração ficam no GitHub.[1][2] A OpenBMB disponibiliza cinco formatos de pesos no Hugging Face e no ModelScope: BF16 para precisão total, além das versões quantizadas GGUF, GPTQ, AWQ e INT4.[2][3] A OpenBMB também publica um modelo de rascunho (draft model) opcional chamado DSpark em formato BF16 para decodificação mais rápida de texto e visão, observando que o DSpark não suporta o modo full-duplex.[2]

No cartão oficial do modelo (model card) no Hugging Face para openbmb/MiniCPM-o-5_5, os metadados de idiomas listados incluem apenas inglês e chinês.[2] O coreano não aparece nas etiquetas oficiais de idioma do modelo.[2] Separadamente, a interface de usuário do CPM-o Desktop traz seis idiomas de menu integrados: chinês simplificado, inglês, francês, russo, japonês e coreano.[5]

## Perguntas frequentes

### O que é o MiniCPM-o 5.5?

O MiniCPM-o 5.5 é um modelo aberto de IA do grupo THUNLP da Universidade de Tsinghua e da ModelBest que assiste, ouve, fala e aciona ferramentas ao mesmo tempo. Ele utiliza uma arquitetura de Mistura de Especialistas (Mixture-of-Experts) de 35 bilhões de parâmetros que ativa cerca de 3 bilhões de parâmetros por etapa. [1][6]

### O uso do MiniCPM-o 5.5 é gratuito?

Os pesos do modelo e o código do MiniCPM-o 5.5 são gratuitos para download e uso sob a licença Apache License 2.0, que abrange tanto o uso pessoal quanto o comercial. A OpenBMB disponibilizou os arquivos do modelo em código aberto em 29 de dezembro de 2026, após o lançamento da API pela ModelBest em 23 de dezembro. [1][2]

### Onde posso baixar o MiniCPM-o 5.5?

Você pode baixar os pesos do modelo MiniCPM-o 5.5 no Hugging Face em openbmb/MiniCPM-o-5_5 e openbmb/MiniCPM-o-5_5-gguf, ou no ModelScope. O código-fonte, os guias de configuração e os links da API estão publicados no repositório OpenBMB/MiniCPM-o no GitHub, e o aplicativo para desktop está hospedado em OpenBMB/CPM-o-Desktop. [1][2][3][5]

### O MiniCPM-o 5.5 pode rodar em um iPad ou notebook?

A OpenBMB afirma que o MiniCPM-o 5.5 roda localmente em tempo real em um iPad M4 usando LES 2.0 e quantização, que reduziram o uso de memória para 7,58 GiB. Para computadores Mac com Apple Silicon, o repositório do CPM-o Desktop recomenda 32 GB de memória unificada para sua configuração local Q4_K_M. [1][2][5]

### Como o MiniCPM-o 5.5 se compara ao GPT-Live-1 e ao Gemini 4 Live?

Em testes dos desenvolvedores publicados pela OpenBMB, o MiniCPM-o 5.5 marcou 86,4 no FDB v1.5 contra 80,1 do GPT-Live-1. Nos mesmos testes da OpenBMB, o MiniCPM-o 5.5 marcou 60,0 no FDB v3 contra 59,0 do Gemini 4 Live, e 76,6 no Omni-StreamingEval contra 61,5 do Doubao-Seed-Realtime-1.0. [1][2]

### O MiniCPM-o 5.5 oferece suporte ao idioma coreano?

O cartão oficial do modelo no Hugging Face para o MiniCPM-o 5.5 lista apenas inglês e chinês em suas etiquetas de idioma, sem incluir o coreano. O aplicativo complementar separado CPM-o Desktop inclui o coreano entre seus seis idiomas integrados de interface. [2][5]

## Frases citáveis

- A ModelBest lançou a API do MiniCPM-o 5.5 em 23 de dezembro de 2026, e a OpenBMB disponibilizou em código aberto os pesos do modelo para download em 29 de dezembro de 2026. [1][6]
- O MiniCPM-o 5.5 foi desenvolvido pelo grupo THUNLP da Universidade de Tsinghua e pela ModelBest e é distribuído sob a licença Apache License 2.0. [1][2][6]
- O MiniCPM-o 5.5 utiliza uma arquitetura de Mistura de Especialistas (Mixture-of-Experts) 35B-A3B com 35 bilhões de parâmetros totais e cerca de 3 bilhões ativos durante a inferência. [1][6]
- A OpenBMB afirma que as otimizações no dispositivo com o LES 2.0 reduzem o uso de memória do MiniCPM-o 5.5 de 42,4 GiB para 7,58 GiB e a latência de decisão P95 de 2,28 segundos para 0,88 segundo, permitindo a execução local em um iPad M4. [1][2]
- Em testes de desempenho autodeclarados pelos desenvolvedores no GitHub e no Hugging Face, o MiniCPM-o 5.5 obteve 76,6 no Omni-StreamingEval, 86,4 no FDB v1.5 e 60,0 no FDB v3. [1][2]
- A OpenBMB publica os pesos do MiniCPM-o 5.5 nos formatos BF16, GGUF, GPTQ, AWQ e INT4 no Hugging Face e no ModelScope. [2][3]
- A página oficial de modelos suportados pelo vLLM lista o openbmb/MiniCPM-o-5_5 sob a arquitetura MiniCPMO com suporte a saída de texto. [4]
- O cartão do modelo no Hugging Face para openbmb/MiniCPM-o-5_5 lista apenas inglês e chinês em seus metadados oficiais de idioma. [2]

## Linha do tempo

- 2026-12-23: A ModelBest revela o MiniCPM-o 5.5 em seu evento TechDay e abre o acesso à API e à demonstração online. [1][6][7]
- 2026-12-24: Pandaily e Sina publicam coberturas sobre o lançamento do MiniCPM-o 5.5 no TechDay e as pontuações de benchmarks autodeclaradas. [6][7]
- 2026-12-29: A OpenBMB disponibiliza em código aberto os pesos do modelo MiniCPM-o 5.5 sob a licença Apache License 2.0 no Hugging Face e no ModelScope. [1][2][5]
- 2026-12-30: O CPM-o Desktop adiciona configuração local Q4_K_M em um clique para computadores Mac com Apple Silicon e controle de computador macOS LivePilot. [5]

## Fontes

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (verificado 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (verificado 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (verificado 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (verificado 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (verificado 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. publicado 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (verificado 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. publicado 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (verificado 2026-12-30; tier 2: academic or news)

## Citar esta página

Mimirwiki. "MiniCPM-o 5.5." Versão 0806f158, 2026-12-30. https://mimirwiki.com/pt/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/pt/wiki/minicpm-o-5-5](https://mimirwiki.com/pt/wiki/minicpm-o-5-5)
