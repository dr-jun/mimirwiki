---
title: "Kanana-2-o-1.3b"
subtitle: "Modelo omnimodal compacto de IA da Kakao que processa texto, imagens e áudio no próprio dispositivo e responde em texto"
canonical_url: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
language: pt
page_class: entity
revision_sha256: d6e6eeae21bd1ddbc1a6a05dbbe39a605adb9ae3a0f86397a33f4da387b15a53
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b.md
  txt: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b.txt
  json: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b.json
  jsonld: https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/kanana-2-o-1-3b
  ko: https://mimirwiki.com/ko/wiki/kanana-2-o-1-3b
  ja: https://mimirwiki.com/ja/wiki/kanana-2-o-1-3b
  zh: https://mimirwiki.com/zh/wiki/kanana-2-o-1-3b
  es: https://mimirwiki.com/es/wiki/kanana-2-o-1-3b
  de: https://mimirwiki.com/de/wiki/kanana-2-o-1-3b
  fr: https://mimirwiki.com/fr/wiki/kanana-2-o-1-3b
  ru: https://mimirwiki.com/ru/wiki/kanana-2-o-1-3b
  it: https://mimirwiki.com/it/wiki/kanana-2-o-1-3b
  hi: https://mimirwiki.com/hi/wiki/kanana-2-o-1-3b
  ar: https://mimirwiki.com/ar/wiki/kanana-2-o-1-3b
---

> Canonical page: [https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b](https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b)

# Kanana-2-o-1.3b

> Kanana-2-o-1.3b é um modelo omnimodal leve da Kakao para execução no próprio dispositivo, lançado em 11 de dezembro de 2026 sob a Kanana Open License, junto com uma variante W4A16 quantizada em 4 bits e um modelo auxiliar DFlash2 para decodificação especulativa. Combina um modelo de linguagem de 1,29 bilhão de parâmetros com codificadores compactos de visão e áudio, somando 1,53 bilhão de parâmetros. Oferece transcrição e tradução de fala em fluxo contínuo entre coreano e inglês, diarização de até 7 falantes em áudios de até 20 minutos e chamadas de ferramentas.

Kanana-2-o-1.3b é um modelo omnimodal compacto de IA para execução no próprio dispositivo, lançado pela Kakao em 11 de dezembro de 2026 no Hugging Face sob a Kanana Open License. Com cerca de 1,53 bilhão de parâmetros distribuídos entre os componentes de linguagem, visão e áudio, o modelo aceita entradas combinadas de texto, imagem e áudio em coreano e inglês e gera respostas em texto.

**Também conhecido como:** kanana-2-o-1.3b, Kakao Kanana-2-o-1.3b

## Fatos principais

- **Desenvolvedora:** Kakao Corp. [1]
- **Data de lançamento:** 2026-12-11 (Hugging Face) [1]
- **Total de parâmetros:** 1,53 bilhão (LLM de 1,29 bilhão mais codificadores de visão e áudio) [3]
- **Modalidades:** Entrada de texto, imagem e áudio; saída em texto [3]
- **Licença:** Kanana Open License (uso comercial sujeito a condições) [4]

## Dados básicos

- **Nome do modelo:** Kanana-2-o-1.3b [3]
- **Desenvolvedora:** Kakao Corp. [1]
- **Data de lançamento:** 2026-12-11 [1]
- **Idiomas:** Coreano, inglês [3]
- **Total de parâmetros:** 1,53 bilhão (LLM de 1,29 bilhão, codificadores de 238,5 milhões) [3]
- **Variantes lançadas:** Base (BF16), W4A16 de 4 bits e modelo auxiliar DFlash2 [1]
- **Reconhecimento automático de fala (ASR) com múltiplos falantes:** Até 7 falantes e até 20 minutos [3]
- **Licença:** Kanana Open License (datada de 2025-07-17) [4]
- **Repositório:** huggingface.co/kakaocorp/kanana-2-o-1.3b [3]

## Arquitetura e variantes lançadas do Kanana-2-o-1.3b

Após apresentar seu plano de desenvolvimento no if(kakao)26, em outubro de 2026, e lançar separadamente os codificadores de visão (outubro de 2026) e de áudio (dezembro de 2026), a Kakao lançou o Kanana-2-o-1.3b no Hugging Face em 11 de dezembro de 2026.[1][2][3] Projetado para execução local em smartphones e dispositivos com recursos limitados, sem transmitir fotos ou gravações de voz a servidores externos, o modelo combina cinco módulos que totalizam 1,53 bilhão de parâmetros.[1][3]

| Componente | Nome do módulo | Parâmetros |
| --- | --- | --- |
| Modelo de linguagem | kanana-2-1.3b-instruct | 1,29 bilhão |
| Codificador de visão | kanana-2-vision-encoder-tiny | 98,7 milhões |
| Projetor de visão | Agregador de fragmentos 2 × 2 (MLP) | 6,8 milhões |
| Codificador de áudio | kanana-2-audio-encoder-tiny | 122 milhões |
| Projetor de áudio | C-Abstractor unidimensional (1-D) | 11 milhões |
| Total | Kanana-2-o-1.3b | 1,53 bilhão |

Além dos pesos do modelo base em BF16, a Kakao publicou uma variante quantizada em 4 bits no ramo `w4a16`, que reduz o uso de memória a cerca de um terço, e um ramo auxiliar, `dflash2`, que fornece um modelo auxiliar para acelerar a geração por decodificação especulativa.[1][3][5][6]

## Recursos omnimodais e de fala do Kanana-2-o-1.3b

O Kanana-2-o-1.3b processa texto, imagens e áudio em uma única solicitação e gera respostas em texto em coreano e inglês.[1][3] Por exemplo, uma pessoa pode enviar a foto de um aviso junto com uma pergunta falada para que o modelo interprete as duas entradas em conjunto, ou digitar instruções referentes a um trecho de áudio.[1][3]

Segundo a ficha oficial do modelo no Hugging Face, o Kanana-2-o-1.3b oferece transcrição de fala em texto (STT) e tradução entre coreano e inglês em fluxo contínuo, com saída em blocos curtos de texto enquanto o áudio ainda está sendo recebido. Também oferece reconhecimento automático de fala (ASR) com identificação de falantes e marcações de tempo para até 7 falantes em áudios de até 20 minutos, além de chamadas de funções ou ferramentas acionadas por solicitações digitadas ou faladas por meio da interface de ferramentas da OpenAI.[3] O modelo pode ser carregado com o Hugging Face Transformers (`trust_remote_code=True`) ou implantado com o vLLM.[3]

## Resultados de avaliação e testes de referência de fala em coreano do Kanana-2-o-1.3b

No anúncio de lançamento de 11 de dezembro de 2026, a Kakao informou ter avaliado o Kanana-2-o-1.3b em 52 testes de referência distribuídos em 6 domínios. Segundo a empresa, o modelo obteve médias de 74,1 em compreensão de imagens em coreano (13,1 pontos acima do HyperCLOVAX-SEED-Omni-8B da Naver, na comparação da Kakao) e de 65,6 em compreensão de áudio em coreano (0,3 ponto acima do Raon-Speech-9B da Krafton).[1]

A ficha oficial do modelo cita dois artigos sobre avaliação de fala em coreano. O primeiro apresenta KVoiceBench, KOpenAudioBench e KMMAU (arXiv:2605.27984, com 12.345 amostras de perguntas e respostas faladas em coreano, ou SpokenQA, e de compreensão de áudio). O segundo apresenta o KoALa-Bench (arXiv:2604.19782, publicado na EMNLP 2026), que abrange seis tarefas de compreensão de fala em coreano, fidelidade, questões sobre a cultura coreana e questões de compreensão auditiva do CSAT.[3][7][8]

## Termos da licença do Kanana-2-o-1.3b e aspectos ainda não verificados

O Kanana-2-o-1.3b é distribuído sob o Kanana Open License Agreement (acordo de licença aberta Kanana, datado de 17 de julho de 2025). O acordo concede uma licença limitada, não exclusiva, mundial e isenta de royalties para usar, modificar e redistribuir o modelo, desde que sejam respeitadas as diretrizes de IA responsável da Kakao, preservados os avisos, identificadas as modificações e exibida a expressão "Powered by Kanana" nas interfaces ou na documentação pertinentes.[4] A seção 4.1 exige uma licença comercial separada da Kakao para oferecer ou revender a terceiros acesso ao modelo por API ou serviços em nuvem, incorporar o modelo a soluções de integração de sistemas ou de instalação local destinadas a terceiros, ou oferecer ou revender o modelo incorporado a produtos de terceiros que o executem no próprio dispositivo. Fora dos casos previstos na seção 4.1, a seção 4.2 permite usar o modelo para desenvolver e operar serviços próprios sem uma licença comercial separada.[4] A Kakao não reivindica direitos sobre o conteúdo gerado.[4]

Em 12 de dezembro de 2026, ainda estavam por verificar as medições independentes da velocidade de inferência por dispositivo, do uso de memória e do consumo de bateria em diferentes smartphones, a qualidade em situações reais com gravações longas e dialetos regionais do coreano e as determinações de licenciamento comercial para modelos de negócio específicos, avaliados caso a caso.[1][3][4]

## Perguntas frequentes

### Quais entradas e saídas o Kanana-2-o-1.3b aceita?

O Kanana-2-o-1.3b aceita texto, imagens e áudio, separadamente ou em uma única solicitação combinada, e responde em texto. O modelo funciona em coreano e inglês e oferece compreensão de documentos e fotos, transcrição e tradução de fala em fluxo contínuo, transcrição com múltiplos falantes e chamadas de ferramentas por comandos digitados ou falados. [1][3]

### Em que versões o Kanana-2-o-1.3b é oferecido para execução no próprio dispositivo?

Além dos pesos em BF16 do modelo base de 1,53 bilhão de parâmetros, a Kakao lançou um ramo W4A16 quantizado em 4 bits, que reduz o uso de memória a cerca de um terço, e um ramo com o modelo auxiliar DFlash2, que acelera a geração por decodificação especulativa. [1][5][6]

### Quais são os limites da transcrição com múltiplos falantes no Kanana-2-o-1.3b?

Segundo a ficha oficial do modelo publicada pela Kakao, o Kanana-2-o-1.3b oferece reconhecimento automático de fala com identificação de falantes e marcações de tempo para conversas com até 7 falantes e duração de até 20 minutos. [3]

### O Kanana-2-o-1.3b pode ser usado comercialmente sob a Kanana Open License?

Sim, sob certas condições. A seção 4.2 permite usar o Kanana-2-o-1.3b para desenvolver e operar serviços próprios sem uma licença comercial separada, desde que sejam cumpridas as regras de atribuição e de IA responsável. A seção 4.1 exige uma licença comercial separada da Kakao para oferecer ou revender o modelo a terceiros por API ou serviços em nuvem, em soluções de integração de sistemas ou de instalação local, ou incorporado a produtos que o executem no próprio dispositivo. [4]

### Quais testes de referência foram citados na avaliação de áudio em coreano do Kanana-2-o-1.3b?

A Kakao informou ter usado 52 testes de referência em 6 domínios, com médias de 74,1 em compreensão de imagens em coreano e 65,6 em compreensão de áudio em coreano. A ficha do modelo no Hugging Face cita KVoiceBench, KOpenAudioBench, KMMAU (arXiv:2605.27984) e KoALa-Bench (arXiv:2604.19782). [1][3][7][8]

## Frases citáveis

- A Kakao lançou o Kanana-2-o-1.3b no Hugging Face em 11 de dezembro de 2026 como um modelo omnimodal para execução no próprio dispositivo, com entradas de texto, imagem e áudio e saídas em texto. [1][3]
- O Kanana-2-o-1.3b tem 1,53 bilhão de parâmetros no total e combina o modelo de linguagem kanana-2-1.3b-instruct, de 1,29 bilhão de parâmetros, com codificadores compactos de visão (98,7 milhões) e áudio (122 milhões) e seus projetores. [3]
- Além dos pesos do modelo base em BF16, a Kakao publicou um ramo W4A16 quantizado em 4 bits, que reduz o uso de memória a cerca de um terço, e um ramo com o modelo auxiliar DFlash2 para decodificação especulativa. [1][5][6]
- O Kanana-2-o-1.3b oferece transcrição e tradução de fala em fluxo contínuo entre coreano e inglês, além de diarização de até 7 falantes em áudios de até 20 minutos. [3]
- Na avaliação da Kakao, que abrangeu 52 testes de referência em 6 domínios, o Kanana-2-o-1.3b obteve médias de 74,1 em compreensão de imagens em coreano e 65,6 em compreensão de áudio em coreano. [1]
- A Kanana Open License permite operar serviços próprios sem uma licença comercial separada. É necessária uma licença comercial separada da Kakao para oferecer ou revender o modelo a terceiros por API ou serviços em nuvem, em soluções de integração de sistemas ou de instalação local, ou incorporado a produtos que o executem no próprio dispositivo. [4]

## Linha do tempo

- 2025-07-17: A Kakao registra a data do Kanana Open License Agreement, que rege os lançamentos dos modelos Kanana. [4]
- 2026-10: A Kakao apresenta seu plano de desenvolvimento omnimodal de código aberto no if(kakao)26 e lança seu codificador de visão. [1]
- 2026-12: A Kakao lança seu codificador de áudio separadamente, antes do lançamento do modelo omnimodal integrado. [1]
- 2026-12-11: A Kakao lança o Kanana-2-o-1.3b no Hugging Face com os ramos BF16, W4A16 e DFlash2, acompanhado de uma publicação técnica em seu blog. [1][2][3]

## Fontes

1. 카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해. Kakao Corp.. publicado 2026-12-11. https://www.kakaocorp.com/page/detail/12224?lang=KOR (verificado 2026-12-12; tier 3: official site)
2. 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기. Kakao Tech. publicado 2026-12-11. https://tech.kakao.com/posts/853 (verificado 2026-12-12; tier 3: official site)
3. kakaocorp/kanana-2-o-1.3b Model Card. Kakao Corp. (Hugging Face). publicado 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b (verificado 2026-12-12; tier 3: official site)
4. Kanana Open License Agreement. Kakao Corp.. publicado 2025-07-17. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/raw/main/LICENSE (verificado 2026-12-12; tier 3: official site)
5. kakaocorp/kanana-2-o-1.3b (w4a16 branch). Kakao Corp. (Hugging Face). publicado 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/w4a16 (verificado 2026-12-12; tier 3: official site)
6. kakaocorp/kanana-2-o-1.3b (dflash2 branch). Kakao Corp. (Hugging Face). publicado 2026-12-11. https://huggingface.co/kakaocorp/kanana-2-o-1.3b/tree/dflash2 (verificado 2026-12-12; tier 3: official site)
7. KVoiceBench, KOpenAudioBench, and KMMAU: Agent-Driven Korean Speech Benchmarks for Evaluating SpeechLMs. arXiv. publicado 2026-05-27. https://arxiv.org/abs/2605.27984 (verificado 2026-12-12; tier 2: academic or news)
8. KoALa-Bench: Evaluating Large Audio Language Models on Korean Speech Understanding and Faithfulness. arXiv. publicado 2026-03-30. https://arxiv.org/abs/2604.19782 (verificado 2026-12-12; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Kanana-2-o-1.3b." Versão d6e6eeae, 2026-12-12. https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b
---

Canonical page: [https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b](https://mimirwiki.com/pt/wiki/kanana-2-o-1-3b)
