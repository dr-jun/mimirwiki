---
title: "ESPA (assistente de IA local)"
subtitle: "Modelo de 1,6 trilhão de parâmetros em um notebook"
canonical_url: https://mimirwiki.com/pt/wiki/espa-inference
language: pt
page_class: entity
revision_sha256: 6bcaae961c4b587e8d94fcccd7ab92e0a8319f7f3bd0d39ce49be27c6f7c6e47
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/espa-inference.md
  txt: https://mimirwiki.com/pt/wiki/espa-inference.txt
  json: https://mimirwiki.com/pt/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/pt/wiki/espa-inference.jsonld
translations:
  en: https://mimirwiki.com/wiki/espa-inference
  ko: https://mimirwiki.com/ko/wiki/espa-inference
  ja: https://mimirwiki.com/ja/wiki/espa-inference
  zh: https://mimirwiki.com/zh/wiki/espa-inference
  es: https://mimirwiki.com/es/wiki/espa-inference
  de: https://mimirwiki.com/de/wiki/espa-inference
  fr: https://mimirwiki.com/fr/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  it: https://mimirwiki.com/it/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/pt/wiki/espa-inference](https://mimirwiki.com/pt/wiki/espa-inference)

# ESPA (assistente de IA local)

> O ESPA é um assistente de IA gratuito executado no dispositivo, criado pelo DAGroup da Universidade de Pequim, que roda o modelo DeepSeek V4 Pro de 1,6 trilhão de parâmetros em um notebook com 24 GB de memória gráfica a cerca de 2,1 tokens por segundo, transmitindo arquivos do modelo a partir de um SSD. No mesmo notebook, o DeepSeek V4.1 Flash roda a aproximadamente 9 a 21 tokens por segundo. Há instaladores disponíveis para Mac, Windows e Linux sob a licença MIT para o código próprio do ESPA. Esse teste também utilizou 160 GiB de memória do sistema, e o modelo de 1,6 trilhão de parâmetros exige 1,7 TiB de espaço livre em disco.

O ESPA (Edge-Safe Personal Assistant) é um programa gratuito de assistente de IA que executa grandes modelos de IA diretamente no computador do próprio usuário, em vez de enviar solicitações para servidores na nuvem. A equipe de pesquisa DAGroup da Universidade de Pequim (Peking University) desenvolveu o ESPA sobre um motor de inferência chamado LUMI. O ESPA ajuda os usuários a redigir e-mails, agendar reuniões e enviar mensagens no WeChat, mantendo os dados pessoais no dispositivo local.

**Também conhecido como:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## Fatos principais

- **Desenvolvedor:** DAGroup, Universidade de Pequim (aplicativo ESPA e motor LUMI) [1]
- **Velocidade do modelo 1,6T em notebook:** 2,07 tok/s (modo Completo) / 2,406 tok/s (Desempenho) em RTX 5090 Laptop (em 2026-12-31) [1]
- **Velocidade do modelo 748B em notebook:** 9,871 tok/s (FP8 oficial) a 20,516 tok/s (2 bits) no modo Completo (em 2026-12-31) [1]
- **Espaço em disco necessário:** 1,7 TiB para DeepSeek V4 Pro; 550 GiB a 1,1 TiB para DeepSeek V4.1 Flash (em 2026-12-31) [1]
- **Compilação mais recente para Mac:** ESPA for Mac 2.3.1 (Build 35), Apple silicon, macOS 26.2+ (em 2026-12-31) [5]
- **Licença:** Licença MIT para o código e a documentação próprios do ESPA [1]

## Dados básicos

- **Nome completo:** Edge-Safe Personal Assistant (ESPA) [1]
- **Motor de inferência:** LUMI (Local Ultra-Large Model Inference) [1]
- **Desenvolvedor:** DAGroup, Universidade de Pequim [1]
- **Data do preprint:** 17 de dezembro de 2026 (arXiv:2612.29160, antes da revisão por pares) [2]
- **Versão mais recente para Mac:** 2.3.1 (Build 35, lançada em 25 de dezembro de 2026) [5]
- **Compilação para Windows e Linux:** 0.4.10-r2 (Windows x64, Linux x86-64, RTX Spark ARM64) (em 2026-12-31) [1]
- **Licença:** MIT (código e documentação do ESPA; partes de terceiros mantêm licenças próprias) [1]
- **Requisito para Mac:** Apple silicon, macOS 26.2 ou posterior (sem autenticação oficial da Apple) [5]
- **GPU para Windows e Linux:** GeForce RTX séries 30, 40 ou 50 com driver CUDA 13 (em 2026-12-31) [1]
- **Espaço em disco (DeepSeek V4 Pro):** 1,7 TiB de espaço livre em disco (em 2026-12-31) [1]
- **Espaço em disco (V4.1 Flash):** 550 GiB a 1,1 TiB de espaço livre em disco (em 2026-12-31) [1]
- **Status no iPhone:** Artigo testa celular de 12 GB; código-fonte no GitHub não compila o app iOS sozinho (em 2026-12-31) [1]

## O que é o ESPA

O ESPA (Edge-Safe Personal Assistant) é um programa gratuito de assistente de IA que executa grandes modelos de IA diretamente em um computador pessoal para que os dados privados fiquem fora de servidores externos.[1][2] A equipe de pesquisa DAGroup da Universidade de Pequim desenvolveu o ESPA em conjunto com o LUMI, um motor criado para rodar modelos gigantescos de IA localmente.[1]

Um modelo de IA armazena o conhecimento aprendido em parâmetros, que são valores numéricos internos ajustados durante o treinamento.[2] Modelos com mais de um trilhão de parâmetros geralmente exigem grandes servidores de centros de dados.[2] Em vez disso, o ESPA mantém os arquivos do modelo em um SSD, uma unidade rápida de armazenamento em estado sólido, e carrega na memória apenas as partes necessárias.[1][2]

O ESPA atua como um assistente pessoal que redige e-mails, agenda reuniões e envia mensagens no WeChat.[1] O ESPA solicita a permissão do usuário antes de acessar informações pessoais confidenciais ou enviar solicitações de rede.[2][3] O código-fonte e a documentação próprios do ESPA utilizam a licença MIT, enquanto os componentes de terceiros incluídos mantêm suas próprias licenças.[1]

## Velocidade do ESPA em notebooks e Macs

Todos os números de velocidade e comparações de modelos para o ESPA são medições divulgadas pela equipe de desenvolvimento até 31 de dezembro de 2026.[1][2][6] A velocidade é medida em tokens de saída por segundo, onde tokens são pequenos fragmentos de palavras que uma IA gera ao escrever uma resposta.[1] Quantização significa reduzir os números do modelo para menos bits, como o formato de 2 bits, para tornar os arquivos menores e mais rápidos de ler.[1]

A primeira tabela lista as velocidades de decodificação medidas em um notebook com RTX 5090 Laptop com 24 GB de memória gráfica e 160 GiB de memória do sistema reservados como cache.[1][6]

| Modelo | Parâmetros | Modo Completo (tok/s) | Modo Desempenho (tok/s) |
| --- | --- | --- | --- |
| DeepSeek V4 Pro | 1,6 trilhão | 2,07 | 2,406 |
| Muse Spark Open | 816 bilhões | 2,599 | 2,593 |
| DeepSeek V4.1 Flash (FP8 oficial) | 748 bilhões | 9,871 | 11,162 |
| DeepSeek V4.1 Flash (quantizado em 2 bits) | 748 bilhões | 20,516 | 22,591 |

Os desenvolvedores observam que o modo Desempenho (Performance mode) usa atalhos aproximados que podem alterar a saída de um modelo em comparação com o modo Completo (Full mode).[1] O registro de benchmark do DeepSeek V4 Pro de 7 de novembro de 2026 documenta a configuração do notebook de 24 GB no Linux com um SSD NVMe e quantização densa parcial.[6]

A segunda tabela lista as velocidades de decodificação informadas pelos desenvolvedores em um Mac com Apple M5 Max e 128 GiB de memória unificada até 31 de dezembro de 2026.[1]

| Modelo | Velocidade de decodificação no Apple M5 Max (tok/s) |
| --- | --- |
| DeepSeek V4 Pro | 1,52 |
| DeepSeek V4.1 Flash (FP8 oficial) | 8,92 |
| DeepSeek V4.1 Flash (2 bits) | 18,31 |

Na página do projeto ESPA, os desenvolvedores informam que os vídeos de demonstração gravados estão acelerados, incluindo reprodução de 2x a 4x nos clipes de geração local.[4]

## Requisitos de hardware e software para o ESPA

O ESPA oferece instaladores de computador para sistemas Mac, Windows, Linux e RTX Spark, enquanto os usuários baixam os grandes arquivos de modelos de IA separadamente.[1][5] Os requisitos até 31 de dezembro de 2026 variam de acordo com o sistema operacional.[1]

- **Mac:** Requer um Mac com Apple silicon executando macOS 26.2 ou posterior.[1][5] O lançamento mais recente é o ESPA for Mac 2.3.1 (Build 35), publicado em 25 de dezembro de 2026.[5]
- **Windows x64 e Linux x86-64:** Os instaladores (versão 0.4.10-r2) são voltados para GPUs NVIDIA SM120 e oferecem suporte às placas GeForce RTX das séries 30, 40 e 50 com driver CUDA 13.[1]
- **RTX Spark:** Um pacote autônomo 0.4.10-r2 oferece suporte a sistemas Windows 11 ARM64 com 32 GiB de memória unificada.[1]
- **Espaço livre em disco:** Executar o DeepSeek V4.1 Flash requer de 550 GiB a 1,1 TiB de armazenamento livre, e o DeepSeek V4 Pro requer 1,7 TiB.[1]

Os desenvolvedores afirmam que o ESPA for Mac 2.3.1 não possui autenticação oficial da Apple (Apple notarization), uma verificação oficial de segurança da Apple.[1][5] Como o aplicativo usa assinatura ad hoc, o macOS pode bloquear o ESPA na primeira inicialização.[1][5]

## Como o ESPA e o LUMI executam modelos enormes localmente

Modelos abertos ultragrandes modernos dividem seus parâmetros em muitas sub-redes especializadas chamadas especialistas (experts) e ativam apenas uma pequena fração para cada token.[1][3] Por exemplo, o DeepSeek V4 Pro possui 1,6 trilhão de parâmetros totais, dos quais 49 bilhões são ativados por token, com 765,6 GiB de especialistas roteados armazenados no SSD.[1][3]

O motor LUMI trata a memória gráfica, a RAM do sistema e o armazenamento SSD como um único cache em camadas.[2][3] O LUMI mantém blocos de especialistas usados com frequência na memória rápida e pré-carrega os próximos blocos do SSD enquanto o chip gráfico calcula as etapas atuais, sobrepondo leituras de disco aos cálculos matemáticos.[1][2][3] No modo Completo, o LUMI produz saídas exatas em nível de bit, idênticas às do modelo de referência.[2][3]

Em torno do motor LUMI, o ESPA adiciona duas otimizações de assistente descritas no artigo de 17 de dezembro de 2026.[2][3] O contexto estruturado em registro (Log-Structured Context) mantém o histórico de conversas apenas para anexação, de modo que os turnos seguintes reutilizam estados de memória anteriores em vez de reprocessar textos antigos.[2][3] O FusedSearch combina pesquisa na web em várias etapas e leitura de páginas em uma única chamada de ferramenta delimitada, enquanto uma proteção de saída retém ações de rede até que o usuário as aprove.[2][3]

## Suporte do ESPA para iPhone e limitações atuais

Em seu artigo no arXiv de 17 de dezembro de 2026, os autores relatam a execução local de um modelo de 748 bilhões de parâmetros em um smartphone com 12 GB de memória.[2] Esse artigo é um preprint no arXiv que ainda não passou por revisão por pares.[2]

Ao mesmo tempo, os desenvolvedores afirmam no GitHub, em 31 de dezembro de 2026, que o código-fonte público para iPhone não consegue compilar um aplicativo de iPhone por conta própria.[1] A configuração do projeto iOS faz referência a quatro pacotes locais ausentes (`LLMCore`, `LLMEngineMLX`, `LLMEngineLlama` e `LLMEngineApple`) e a um script de compilação ausente (`embed-qwen36-ftw.sh`).[1]

Várias limitações práticas também se aplicam ao uso em computadores até 31 de dezembro de 2026.[1][5] Os usuários devem baixar grandes pontos de verificação (checkpoints) de modelos separadamente e reservar até 1,7 TiB de espaço livre em SSD para o maior modelo.[1] Todos os números de velocidade publicados provêm dos próprios testes da equipe de desenvolvimento, e as compilações para Mac não possuem autenticação oficial da Apple.[1][5]

## Perguntas frequentes

### O que é o ESPA?

O ESPA é um assistente de IA gratuito executado no dispositivo, desenvolvido pelo DAGroup da Universidade de Pequim, que roda grandes modelos de IA localmente usando o motor de inferência LUMI. O ESPA ajuda os usuários a redigir e-mails, gerenciar agendas e enviar mensagens no WeChat, mantendo os dados pessoais em seu próprio computador. [1][2]

### Um notebook pode rodar um modelo de 1,6 trilhão de parâmetros com o ESPA?

De acordo com testes dos desenvolvedores até 31 de dezembro de 2026, o ESPA executa o modelo DeepSeek V4 Pro de 1,6 trilhão de parâmetros em um notebook com RTX 5090 Laptop. Esse notebook de teste utiliza 24 GB de memória gráfica e 160 GiB de cache na RAM. A execução do DeepSeek V4 Pro exige 1,7 TiB de espaço livre em disco e transmite partes não utilizadas do modelo a partir de um SSD. [1][2][6]

### Qual é a velocidade do ESPA?

Em testes dos desenvolvedores até 31 de dezembro de 2026, o ESPA executa o DeepSeek V4 Pro a 2,07 tokens por segundo no modo Completo em um notebook com RTX 5090 Laptop. Em um Mac com Apple M5 Max, o ESPA atinge 1,52 token por segundo nesse mesmo modelo. No DeepSeek V4.1 Flash de 748 bilhões de parâmetros, o ESPA alcança de 9,871 a 20,516 tokens por segundo no modo Completo no mesmo notebook. [1]

### De qual hardware o ESPA precisa?

O ESPA roda em Macs com Apple silicon e macOS 26.2 ou posterior. Em PCs com Windows x64 e Linux x86-64, o ESPA precisa de uma GPU GeForce RTX das séries 30, 40 ou 50 e de um driver CUDA 13. O ESPA também oferece suporte a sistemas RTX Spark com Windows 11 ARM64 e 32 GiB de memória unificada. Os usuários precisam de 550 GiB a 1,7 TiB de espaço livre em disco, dependendo do modelo. [1][5]

### O ESPA funciona no iPhone?

O artigo do ESPA no arXiv relata a execução de um modelo de 748 bilhões de parâmetros em um celular de 12 GB. No entanto, até 31 de dezembro de 2026, o repositório público do ESPA no GitHub não consegue compilar um aplicativo para iPhone sozinho. Os desenvolvedores observam que quatro pacotes locais necessários da Apple e um script de compilação estão ausentes no código público. [1][2]

### O ESPA é gratuito?

O código próprio, os instaladores e a documentação do ESPA são gratuitos sob a licença MIT até 31 de dezembro de 2026. Os componentes de terceiros mantêm suas próprias licenças, e os próprios usuários baixam separadamente os arquivos de pesos dos modelos de IA. [1]

## Frases citáveis

- O ESPA é um assistente pessoal de IA executado no dispositivo, desenvolvido pelo DAGroup da Universidade de Pequim sobre o motor de inferência LUMI, com seu código próprio disponibilizado sob a licença MIT. [1]
- Até 31 de dezembro de 2026, testes dos desenvolvedores indicam que o ESPA executa o modelo DeepSeek V4 Pro de 1,6 trilhão de parâmetros a 2,07 tokens por segundo no modo Completo e a 2,406 tokens por segundo no modo Desempenho em um notebook com RTX 5090 Laptop, 24 GB de VRAM e 160 GiB de cache na RAM. [1][6]
- No mesmo notebook com RTX 5090 Laptop, até 31 de dezembro de 2026, os desenvolvedores relatam 9,871 tokens por segundo para o DeepSeek V4.1 Flash em FP8 oficial e 20,516 tokens por segundo para o DeepSeek V4.1 Flash quantizado em 2 bits no modo Completo. [1]
- Em um Mac com Apple M5 Max e 128 GiB de memória unificada, até 31 de dezembro de 2026, os desenvolvedores relatam velocidades de decodificação de 1,52 token por segundo para o DeepSeek V4 Pro, 8,92 para o DeepSeek V4.1 Flash em FP8 oficial e 18,31 para o DeepSeek V4.1 Flash de 2 bits. [1]
- Executar o DeepSeek V4 Pro com o ESPA requer 1,7 TiB de espaço livre em disco, enquanto o DeepSeek V4.1 Flash requer de 550 GiB a 1,1 TiB. [1]
- O ESPA for Mac 2.3.1 (Build 35) exige Apple silicon e macOS 26.2 ou posterior e não possui autenticação oficial da Apple, de modo que o macOS pode bloquear a primeira inicialização. [1][5]
- Embora o preprint no arXiv de 17 de dezembro de 2026 relate a execução de um modelo de 748 bilhões de parâmetros em um celular de 12 GB, o repositório público no GitHub não inclui quatro pacotes locais e um script de compilação necessários para compilar o aplicativo para iPhone. [1][2]

## Linha do tempo

- 2026-11-07: O DAGroup registra benchmarks de decodificação em notebook com RTX 5090 Laptop para o DeepSeek V4 Pro sob o LUMI. [6]
- 2026-12-17: O DAGroup da Universidade de Pequim submete o preprint técnico do ESPA (arXiv:2612.29160). [2][3]
- 2026-12-25: O DAGroup lança o ESPA for Mac 2.3.1 (Build 35) no GitHub. [5]

## Fontes

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (verificado 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. publicado 2026-12-17. https://arxiv.org/abs/2612.29160 (verificado 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. publicado 2026-12-17. https://arxiv.org/html/2612.29160v1 (verificado 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (verificado 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. publicado 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (verificado 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. publicado 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (verificado 2026-12-31; tier 3: official site)

## Citar esta página

Mimirwiki. "ESPA (assistente de IA local)." Versão 6bcaae96, 2026-12-31. https://mimirwiki.com/pt/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/pt/wiki/espa-inference](https://mimirwiki.com/pt/wiki/espa-inference)
