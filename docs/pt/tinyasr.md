---
title: "TinyASR"
subtitle: "Modelo gratuito de conversão de fala em texto do Telegram que roda no dispositivo"
canonical_url: https://mimirwiki.com/pt/wiki/tinyasr
language: pt
page_class: entity
revision_sha256: 5ccfa6dcf23946f11db23855165d9594965a3d3bc5d2144a99053fdb217c07de
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/tinyasr.md
  txt: https://mimirwiki.com/pt/wiki/tinyasr.txt
  json: https://mimirwiki.com/pt/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/pt/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/pt/wiki/tinyasr](https://mimirwiki.com/pt/wiki/tinyasr)

# TinyASR

> O TinyASR é o programa gratuito de conversão de fala em texto no dispositivo do Telegram, que mantém o áudio de voz fora de servidores remotos. Cada pacote tem cerca de 30 a 38 MiB (o de coreano tem 36,0 MiB) para 75 idiomas, consumindo cerca de 120 MiB de RAM. Ele funciona em celulares, computadores e navegadores web. Licenciado sob a Apache License 2.0 (alterada da GPL-3.0 em 29 de dezembro de 2026), pode ser usado em aplicativos comerciais. Todos os números publicados de precisão e velocidade provêm de testes do próprio criador.

O TinyASR é um programa gratuito de reconhecimento de fala lançado pelo Telegram que transforma palavras faladas em texto diretamente em um celular ou computador. Como é executado localmente no dispositivo, ele não envia áudio de voz para um servidor remoto. Seus pacotes de idiomas compactados têm cerca de 30 a 38 MiB cada e abrangem 75 idiomas e variantes de escrita.

**Também conhecido como:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## Fatos principais

- **Publicador:** Telegram (Hugging Face: TelegramMessenger/TinyASR) [1]
- **Tamanho do pacote de idioma:** Cerca de 30 a 38 MiB (coreano: 36,0 MiB) (em 2026-12-29) [2]
- **Idiomas suportados:** 75 idiomas e variantes de escrita (em 2026-12-29) [2]
- **Uso de memória:** Cerca de 120 MiB de RAM (em 2026-12-29) [2]
- **Licença:** Apache License 2.0 (alterada da GPL-3.0 em 2026-12-29) (em 2026-12-29) [2]
- **Plataformas:** Dispositivos móveis, desktop e navegadores web (WebAssembly) [2]

## Dados básicos

- **Desenvolvedor / Publicador:** Telegram (GitHub: dkaraush/tinyasr) [1]
- **Tipo:** Biblioteca e modelos de reconhecimento automático de fala no dispositivo [2]
- **Arquitetura do modelo:** Variante do Zipformer (quantizada em INT4) [1]
- **Conjunto de dados de treinamento:** YODAS v3 (ESPnet, CC BY 3.0) [1]
- **Idiomas suportados:** 75 idiomas e variantes de escrita (em 2026-12-29) [2]
- **Tamanho de download por pacote:** Cerca de 30 a 38 MiB compactados (38 pacotes no total) (em 2026-12-29) [1]
- **Tamanho do pacote coreano:** 36,0 MiB (em 2026-12-29) [2]
- **Uso de memória:** Cerca de 120 MiB de RAM (em 2026-12-29) [2]
- **Detector de idioma:** tinylid (78 idiomas, ~4 MiB, codificador Whisper-tiny) [2]
- **Linguagem de execução:** Rust (com API C e WebAssembly) [2]
- **Licença:** Apache License 2.0 (alterada da GPL-3.0 em 2026-12-29) (em 2026-12-29) [2]
- **Demonstração web:** dkaraush.github.io/tinyasr/web/ [4]

## O que é o TinyASR e quais recursos ele inclui

O TinyASR é uma biblioteca e um conjunto de modelos de reconhecimento de fala de código aberto publicados pelo Telegram no Hugging Face e mantidos no GitHub sob o repositório dkaraush/tinyasr.[1][2] Ele converte áudio falado em texto diretamente em celulares, computadores desktop e navegadores web sem enviar o som para servidores na nuvem.[2] A biblioteca é escrita em Rust com uma interface de programação em C e é executada em navegadores por meio de WebAssembly (um formato que executa código rápido dentro de páginas web).[2]

Seus modelos de fala usam uma versão compacta do Zipformer, uma arquitetura de rede neural criada para reconhecimento de fala rápido e com baixo consumo de memória.[1][5] Os modelos são armazenados em formato quantizado de 4 bits (números comprimidos que reduzem o tamanho do arquivo enquanto mantêm a precisão próxima à dos modelos completos).[2] O TinyASR inclui vários recursos integrados de fala:[2] - Ditado ao vivo que atualiza o texto conforme você fala, seguido por uma segunda passagem na gravação completa para maior precisão.[2] - Pontuação automática, uso de maiúsculas, carimbos de tempo por palavra e quebras de parágrafo para textos com mais de 300 caracteres.[2] - Detecção de atividade de voz (Silero VAD) e detecção de fim de turno (end-of-turn detection) para identificar quando a fala começa e termina.[2] - Identificação de idioma falado (tinylid), um módulo de 4 MiB que abrange 78 idiomas, baseado em um codificador Whisper-tiny quantizado.[2][6]

## Cobertura de idiomas, tamanho e velocidade do TinyASR

O TinyASR disponibiliza 38 pacotes de idiomas compactados que, juntos, cobrem 75 idiomas e variantes de escrita.[1][2] Cada pacote baixado tem cerca de 30 a 38 MiB, e alguns pacotes agrupam idiomas relacionados.[2] O pacote de coreano tem 36,0 MiB, o pacote de inglês (compartilhado com russo e ucraniano) tem 31,9 MiB, e o pacote de japonês tem 37,0 MiB.[2] De acordo com a documentação no GitHub, a execução do TinyASR consome cerca de 120 MiB de memória (RAM).[2]

O projeto também publica números de velocidade de processamento obtidos nos testes do próprio criador no modo de segunda passagem com contexto completo:[2] - Samsung Galaxy Z Fold7: cerca de 48 vezes mais rápido que a fala em tempo real.[2] - Apple M5 Pro (4 threads): cerca de 155 vezes mais rápido que a fala em tempo real.[2] - Navegador web via WebAssembly (thread única no M5 Pro): cerca de 65 vezes mais rápido que a fala em tempo real, ou mais de 90 vezes com quatro threads no Chrome.[2]

## Testes de precisão do TinyASR contra Apple, Google e Whisper

Todos os números de precisão publicados para o TinyASR provêm de testes executados pelo criador do projeto, e não por grupos externos.[2][3] A tabela abaixo mostra as taxas de erro do README do criador no conjunto de testes de fala FLEURS, em que uma porcentagem menor significa menos erros.[2]

| Idioma (métrica) | Tamanho do pacote | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| Inglês (taxa de erro de palavras) | 31,9 MiB | 7,8% | 11,6% | 7,4% |
| Alemão (taxa de erro de palavras) | 30,8 MiB (compartilhado com francês) | 7,7% | 13,6% | 6,8% |
| Japonês (taxa de erro de caracteres) | 37,0 MiB | 7,7% | 11,9% | 6,2% |
| Coreano (taxa de erro de caracteres) | 36,0 MiB | 5,5% | 8,2% | 5,3% |
| Espanhol (taxa de erro de palavras) | 30,7 MiB | 5,7% | 7,4% | 4,9% |

No FLEURS, nesses cinco idiomas, o Apple Speech apresentou uma taxa de erro menor que a do TinyASR, enquanto o TinyASR apresentou uma taxa de erro menor que a do Google ML Kit.[2] Os resultados variam entre diferentes conjuntos de dados de teste.[2] No conjunto de testes Common Voice 17 para coreano, a tabela do criador registra 5,1% para o TinyASR, 6,4% para o Apple Speech e 11,9% para o Google ML Kit.[2]

A página mais ampla de benchmarks do criador compara o TinyASR com os modelos Whisper da OpenAI em 73 idiomas e 209 testes.[3][6] No FLEURS em coreano, o TinyASR (taxa de erro de 5,51%) obteve um índice menor que o Whisper Small (7,60%).[3] Os modelos maiores Whisper Large v3 (4,91%) e Whisper Large v3 Turbo (5,14%) obtiveram taxas menores.[3] No Common Voice 17 em coreano, o TinyASR (5,06%) registrou uma taxa menor tanto que o Whisper Small (14,57%) quanto que o Whisper Large v3 (6,17%).[3]

## Como testar ou integrar o TinyASR

Qualquer pessoa pode testar o TinyASR diretamente em um navegador web usando a demonstração ao vivo vinculada na página do projeto em dkaraush.github.io/tinyasr/web/.[2][4] Como a demonstração no navegador é executada via WebAssembly, o processamento de fala ocorre no próprio dispositivo do usuário assim que um pacote de idioma é baixado.[2][4] A demonstração permite que os usuários testem o ditado por microfone sem fazer login ou instalar software nativo.[4]

Os desenvolvedores podem compilar a biblioteca nativa em Rust a partir do GitHub com seus arquivos de cabeçalho em C para aplicativos móveis ou de desktop.[1][2] Pacotes de idiomas quantizados individuais e pontos de verificação (checkpoints) completos de treinamento em float32 também estão hospedados no Hugging Face em TelegramMessenger/TinyASR.[1] O cartão do modelo no Hugging Face observa que o Telegram-Android fornece um exemplo real de integração do TinyASR para ditado ao vivo, legendas e detecção de idioma.[1]

## Mudança de licença, dados de treinamento e limitações do TinyASR

Em 29 de dezembro de 2026, tanto o repositório do GitHub quanto a página do modelo no Hugging Face listam o TinyASR e seus modelos sob a Apache License 2.0.[1][2] Imediatamente após o lançamento, o projeto usava a licença GPL-3.0 antes de mudar para a Apache License 2.0 em 29 de dezembro de 2026, às 12:33 UTC.[2] Sob a Apache License 2.0, os desenvolvedores podem usar o TinyASR em aplicativos gratuitos ou comerciais, desde que mantenham o aviso de direitos autorais e o texto da licença.[2]

Os modelos foram treinados principalmente no YODAS v3, um conjunto de dados de fala do YouTube sob licença Creative Commons (CC BY 3.0) do ESPnet, enquanto o Silero VAD possui uma licença MIT.[1][2] Os usuários devem ter duas limitações em mente.[2][3] Todos os números publicados de velocidade e precisão provêm de testes do próprio criador, e as taxas de erro variam amplamente entre idiomas e conjuntos de dados.[2][3]

## Perguntas frequentes

### O TinyASR funciona sem conexão com a internet?

Sim. Uma vez baixado um pacote de idioma, o TinyASR é executado inteiramente no celular, computador ou navegador sem enviar áudio para um servidor remoto. [2][4]

### O TinyASR oferece suporte ao coreano?

Sim. O TinyASR inclui um pacote de idioma coreano de 36,0 MiB entre seus 75 idiomas e variantes de escrita suportados. Nos testes em coreano do criador, ele registrou uma taxa de erro de caracteres de 5,5% no FLEURS e de 5,1% no Common Voice 17. [2]

### O TinyASR é mais preciso que o reconhecimento de fala da Apple ou do Google?

Os resultados dependem do idioma e do conjunto de testes, e todas as comparações publicadas vêm do criador do TinyASR. No FLEURS para inglês, coreano, japonês, espanhol e alemão, o Apple Speech teve taxas de erro menores que o TinyASR, enquanto o TinyASR teve taxas de erro menores que o Google ML Kit. No Common Voice 17 em coreano, o TinyASR obteve uma taxa de erro menor que ambos. [2][3]

### Qual é o tamanho do TinyASR?

Cada pacote de idioma compactado tem cerca de 30 a 38 MiB para download, e o pacote de coreano tem 36,0 MiB. De acordo com a documentação no GitHub, o TinyASR consome cerca de 120 MiB de RAM durante a execução. [2]

### O TinyASR é gratuito para uso em um aplicativo?

Sim. O TinyASR é gratuito e licenciado sob a Apache License 2.0 desde 29 de dezembro de 2026, após mudar da GPL-3.0 mais cedo naquele mesmo dia. Os desenvolvedores podem incluí-lo em aplicativos comerciais mantendo o aviso de direitos autorais e o texto da licença. [1][2]

### Quem criou o TinyASR?

O Telegram lançou o TinyASR em sua conta TelegramMessenger no Hugging Face, com a biblioteca de execução em Rust e a demonstração web mantidas no GitHub em dkaraush/tinyasr. O cartão no Hugging Face também aponta para o Telegram-Android como um exemplo de integração. [1][2]

## Frases citáveis

- O TinyASR é uma biblioteca de reconhecimento de fala no dispositivo e uma coleção de modelos de 4 bits publicada pelo Telegram que roda em dispositivos móveis, computadores e navegadores web sem enviar áudio para um servidor. [1][2]
- O TinyASR abrange 75 idiomas e variantes de escrita distribuídos em 38 pacotes de idiomas compactados de cerca de 30 a 38 MiB cada, incluindo um pacote de coreano de 36,0 MiB. [1][2]
- De acordo com a documentação do TinyASR no GitHub, a execução da biblioteca consome cerca de 120 MiB de RAM. [2]
- Em 29 de dezembro de 2026, o TinyASR alterou sua licença de GPL-3.0 para Apache License 2.0 tanto no GitHub quanto no Hugging Face. [1][2]
- Nos testes FLEURS do criador para inglês, coreano, japonês, espanhol e alemão, o Apple Speech registrou taxas de erro menores que o TinyASR, enquanto o TinyASR registrou taxas de erro menores que o Google ML Kit. [2]
- No teste Common Voice 17 em coreano realizado pelo criador, o TinyASR registrou uma taxa de erro de caracteres de 5,1%, em comparação com 6,4% do Apple Speech e 11,9% do Google ML Kit. [2]
- O criador do TinyASR relatou velocidades de processamento na segunda passagem de cerca de 48x o tempo real em um Galaxy Z Fold7, 155x em um Apple M5 Pro e 65x em WebAssembly de thread única. [2]
- Os modelos do TinyASR são treinados principalmente no conjunto de dados YODAS v3 do ESPnet e incluem um detector de idioma falado de 4 MiB para 78 idiomas chamado tinylid. [1][2]

## Linha do tempo

- 2022-12-06: A OpenAI publica o artigo de reconhecimento de fala Whisper, cujo codificador tiny serve posteriormente de base para o módulo tinylid do TinyASR. [2][6]
- 2023-10-17: Pesquisadores publicam o artigo do codificador de fala Zipformer, que forma a base da arquitetura do modelo do TinyASR. [1][5]
- 2026-12: O Telegram lança os modelos do TinyASR no Hugging Face juntamente com a biblioteca em Rust, a página de benchmarks e a demonstração para navegador. [1][2][3][4]
- 2026-12-29: O TinyASR muda sua licença de GPL-3.0 para Apache License 2.0 no GitHub e no Hugging Face. [1][2]

## Fontes

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (verificado 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (verificado 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (verificado 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (verificado 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). publicado 2023-10-17. https://arxiv.org/abs/2310.11230 (verificado 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). publicado 2022-12-06. https://arxiv.org/abs/2212.04356 (verificado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "TinyASR." Versão 5ccfa6dc, 2026-12-29. https://mimirwiki.com/pt/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/pt/wiki/tinyasr](https://mimirwiki.com/pt/wiki/tinyasr)
