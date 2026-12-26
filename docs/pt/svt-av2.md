---
title: "SVT-AV2 (Scalable Video Technology for AV2)"
subtitle: "Codificador de software de código aberto sob licença BSD-3-Clause-Clear para o formato de vídeo AV2 da AOMedia, com sua primeira versão oficial v0.1 lançada em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/svt-av2
language: pt
page_class: entity
revision_sha256: 24e39d209d7aa3ef127d791de0d60adacade9b5b90803127a416a1023725531d
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/svt-av2.md
  txt: https://mimirwiki.com/pt/wiki/svt-av2.txt
  json: https://mimirwiki.com/pt/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/pt/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/svt-av2](https://mimirwiki.com/pt/wiki/svt-av2)

# SVT-AV2 (Scalable Video Technology for AV2)

> Após o lançamento da especificação AV2 v1.0.0 e do código de referência libavm pela AOMedia em 28 de maio de 2026, o repositório SVT-AV2 (criado em 26 de março de 2026) tornou-se publicamente testável em dezembro de 2026 e marcou sua primeira versão oficial, v0.1 (commit 3864e44), datada de 22 de dezembro de 2026 e publicada no GitHub em 25 de dezembro de 2026 (01:19 UTC). O SVT-AV2 v0.1 suporta codificação de acesso aleatório (VOD) com entrada YUV/Y4M de 8 e 10 bits, predefinições MRS (-2) a M5 (padrão M5) e codificação multivista (2 a 4 vistas), gerando saída IVF ou OBU bruto verificada de forma bit-exata contra o libavm v1.0.0. Em 26 de dezembro de 2026, contava com 250 estrelas, 18 forks e 27 issues abertas no GitHub; síntese de grão de filme, HDR, tempo real, modo sem perdas e benchmarks independentes seguem pendentes.

O SVT-AV2 (Scalable Video Technology for AV2) é um codificador de vídeo de código aberto por software para a especificação de codificação de vídeo AV2 da Alliance for Open Media (AOMedia), desenvolvido pelo AOMedia Software Implementation Working Group (SIWG). Distribuído sob a licença BSD 3-Clause Clear License, o projeto baseia-se na arquitetura do SVT-AV1 e disponibiliza tanto uma biblioteca de codificação quanto uma ferramenta de linha de comando denominadas svtav2.

**Também conhecido como:** Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2, Codificador AV2

## Fatos principais

- **Grupo de Trabalho:** AOMedia Software Implementation Working Group (SIWG) [5]
- **Licença:** BSD 3-Clause Clear License + AOMedia Patent License 1.0 [6]
- **Primeiro Lançamento Oficial:** v0.1 (tag em 22 de dez. de 2026; publicado em 25 de dez. de 2026 às 01:19 UTC; commit 3864e44) [3]
- **Nome do Binário / Biblioteca:** svtav2 (CLI e biblioteca codificadora) [1]
- **Métricas no GitHub:** 250 estrelas, 18 forks, 27 issues abertas (em 26 de dez. de 2026) (em 2026-12-26) [2]
- **Especificação do Codec Base:** AV2 v1.0.0 (lançada em 28 de maio de 2026 pela AOMedia) [8]

## Dados básicos

- **Nome:** SVT-AV2 (svtav2) [5]
- **Organização:** Alliance for Open Media (SIWG) [5]
- **Linguagem Principal:** C (com SIMD para x86-64 e AArch64) [2]
- **Licença:** BSD 3-Clause Clear License [6]
- **Repositório Criado:** 26 de março de 2026 [2]
- **Última Versão:** v0.1 (tag em 2026-12-22; publicada em 2026-12-25) [4]
- **Referência de Bitstream:** libavm v1.0.0 (especificação AV2) [5]
- **Plataformas (CI):** Linux, macOS, Windows (64 bits em x86-64 e AArch64) [7]

## Relação com o SVT-AV1 e a especificação AV2

O SVT-AV2 implementa o formato de codificação de vídeo de nova geração **AV2** da AOMedia sobre a arquitetura multithread baseada em processos Scalable Video Technology (SVT), herdada do SVT-AV1 (criado pela Intel em parceria com a Netflix e adotado pelo SIWG da AOMedia em agosto de 2020).[5] A AOMedia lançou a especificação **AV2 Bitstream & Decoding Process Specification v1.0.0** e seu software de referência `avm` em **28 de maio de 2026**, destacando metas voltadas a maior eficiência de compressão, streaming, radiodifusão, videoconferência, RA/RV (AR/VR), transmissão em tela dividida e melhor tratamento de conteúdo de tela.[8][9]

Voltado para produção de vídeo sob demanda (VOD), comunicação em tempo real (RTC), transmissão ao vivo e imagens estáticas, o SVT-AV2 distribui tanto sua biblioteca codificadora quanto sua aplicação de linha de comando sob o nome `svtav2`.[5] Coberturas técnicas independentes do Phoronix observaram que a Intel e organizações parceiras lideram o desenvolvimento como um projeto formal da AOMedia, posicionando-o como o caminho sucessor do SVT-AV1.[10][11]

## Lançamento da versão v0.1 em dezembro de 2026 e escopo atual de recursos

Após candidatos a lançamento anteriores, como o `v0.1-rc2` noticiado em 19 de dezembro de 2026, o repositório `AOMediaCodec/SVT-AV2` publicou sua primeira versão oficial, **`v0.1`**, marcada com tag em 22 de dezembro de 2026 (commit `3864e44`, verificado via GPG por Christopher Degawa) e disponibilizada no GitHub em 25 de dezembro de 2026 às 01:19 UTC.[3][4][11] O registro completo de alterações (changelog) da versão `v0.1` lista:

- **Codificador (Encoder)**: O modo VBR de passagem única amplia o intervalo máximo de quantização (q) conforme o tamanho de um grande excesso de bits de quadro (frame overshoot) (#609); otimizações para a transformada entre componentes (Cross-component transform, CCTX) utilizando correlação de coeficientes U/V e para a transformada secundária interquadros (Inter Secondary Transform, IST) (#612).[4]
- **Arm**: Adicionada uma implementação em Neon de interpolação bicúbica de gradiente com alta profundidade de bits para refinamento de fluxo óptico (#611).[4]
- **Compilação e CI**: Reimportado o arquivo `PATENTS` do `avm` e renomeado `PATENTS.md` para `PATENTS` (#610); compilações de pull requests de forks fazem checkout do commit exato do topo (head) do PR e localizam a ação de compilação em modo cone (#613).[4]

De acordo com o arquivo README do repositório, a versão `v0.1` verifica a reconstrução bit-exata em comparação ao `libavm v1.0.0`, suporta codificação de **acesso aleatório (VOD)** com as predefinições **MRS (-2), MR (-1) e M0 a M5** (padrão M5), controle de taxa via CRF (padrão), CQP, CRF limitado (capped CRF) e VBR de 1 ou 2 passagens (CBR apenas em modo experimental de baixa latência), entrada YUV bruto ou Y4M de **8 bits/10 bits** (4:2:0, 4:2:2, 4:4:4), **fluxos multivista de 2 a 4 vistas**, e saída em IVF ou OBU bruto.[5] Os recursos **ainda não suportados** incluem síntese de grão de filme, metadados HDR, sinalização de descrição de cores, redimensionamento/escalonamento de referência, quadros de comutação (switch frames), codificação sem perdas (lossless), segmentação (`--aq-mode 1`, mapas de ROI) e modo em tempo real (`--rtc`); as versões principais (upstream) do FFmpeg, GStreamer, HandBrake e libavif ainda não integram o SVT-AV2 (existe uma série de patches em `ffmpeg_plugin/` para o FFmpeg n9.0).[5][11]

## Requisitos de compilação, suporte a SIMD e licenciamento

O SVT-AV2 é compilado com CMake apenas em plataformas de 64 bits (arquiteturas de 32 bits não são suportadas); compilações para x86-64 também exigem o NASM.[5][7] A integração contínua abrange **Linux x86-64** (GCC, Clang), **macOS** em Apple Silicon e x86-64 (Apple Clang) e **Windows x86-64** (Visual Studio 2019, MinGW-w64 GCC).[7]

O despacho dinâmico de CPU em tempo de execução seleciona a implementação SIMD mais rápida suportada: **SSE2, SSSE3, SSE4.1, AVX2 e AVX-512** em x86-64, e **Neon** (incluindo RDM, DotProd, I8MM), **SVE** e **SVE2** em AArch64.[7] A documentação recomenda múltiplos núcleos aliados a AVX2 ou Neon, observando que as predefinições de MRS até M0 podem consumir mais de 1 GB de memória mesmo em clipes curtos, dependendo da resolução, do lookahead e do nível de paralelismo (`--lp`, de 0 a 6).[7]

O codificador é licenciado sob a **BSD 3-Clause Clear License** (copyright 2021, Alliance for Open Media), que permite a redistribuição comercial mediante preservação de avisos legais, ao mesmo tempo em que declara explicitamente **não conceder licença de patente expressa ou implícita** dentro do próprio arquivo BSD; o README do repositório destaca o uso conjunto com a **Alliance for Open Media Patent License 1.0**.[5][6]

## Atividade do repositório e itens não confirmados

Em 26 de dezembro de 2026, a captura da API do GitHub para `AOMediaCodec/SVT-AV2` registrava **250 estrelas**, **18 forks**, **14 observadores (watchers)** e **27 issues abertas** (repositório criado em 26 de março de 2026; linguagem principal C).[2] Observa-se que o arquivo `README.md` informa que o projeto mantém atualmente no máximo 10 pull requests abertos simultaneamente e aceita contribuições assistidas por IA cuidadosamente revisadas, conforme a política da AOMedia.[5]

Até 26 de dezembro de 2026, **nenhum benchmark independente de eficiência de compressão BD-rate ou de velocidade de codificação** comparando o SVT-AV2 `v0.1` com o SVT-AV1 ou o `libavm` havia sido publicado (o Phoronix observou que testes preliminares em CPU estavam apenas começando em 25 de dezembro), e **os cronogramas de lançamento comercial de decodificadores AV2 em hardware** permanecem não confirmados nas fontes citadas.[5][10]

## Perguntas frequentes

### Como o SVT-AV2 difere do SVT-AV1 e quando a especificação AV2 foi lançada?

O SVT-AV2 tem como alvo o codec de vídeo AV2 mais recente da AOMedia, reutilizando a arquitetura SVT multithread introduzida pelo SVT-AV1. A AOMedia lançou a especificação AV2 v1.0.0 e seu software de referência em 28 de maio de 2026. [5][8]

### O que mudou no primeiro lançamento oficial v0.1 do SVT-AV2?

O SVT-AV2 v0.1 (marcado com tag em 22 de dezembro de 2026) ampliou o intervalo máximo de quantização (q) do modo VBR de passagem única para grandes excessos de bits (#609), otimizou as transformadas CCTX e IST (#612), adicionou interpolação bicúbica de gradiente de alta profundidade de bits em Arm Neon (#611), renomeou PATENTS.md para PATENTS a partir do avm (#610) e corrigiu checkouts de CI para pull requests de forks (#613). [4]

### O SVT-AV2 pode ser incluído em softwares comerciais de streaming?

Sim, sob os termos da licença BSD 3-Clause Clear License (juntamente com a AOMedia Patent License 1.0 mencionada no README), desde que os avisos de direitos autorais e de isenção de responsabilidade sejam preservados. Vale notar que a v0.1 é uma versão inicial cujas opções de linha de comando (CLI), saída e API podem mudar entre commits. [5][6]

### Quais são os nomes da biblioteca e da ferramenta de linha de comando do SVT-AV2?

Tanto a biblioteca codificadora quanto o executável de linha de comando recebem o nome svtav2. [1][5]

### Quais plataformas, CPUs e recursos são suportados ou estão ausentes na versão v0.1?

O SVT-AV2 compila em Linux, macOS e Windows de 64 bits com suporte SIMD em x86-64 (até AVX-512, exigindo NASM) e AArch64 (Neon, SVE, SVE2). A codificação de acesso aleatório (VOD) de 8/10 bits e fluxos multivista de 2 a 4 vistas já funcionam, enquanto síntese de grão de filme, metadados HDR, codificação sem perdas, segmentação, modo em tempo real e suporte oficial integrado (upstream) no FFmpeg/HandBrake ainda não estão incluídos. [5][7]

## Frases citáveis

- O SVT-AV2 v0.1 (commit 3864e44, marcado com tag em 22 de dezembro de 2026 e publicado em 25 de dezembro de 2026) é o primeiro lançamento oficial do codificador AV2 por software do SIWG da AOMedia. [3][4]
- A AOMedia lançou a especificação AV2 v1.0.0 e o código de referência libavm em 28 de maio de 2026. [8]
- O SVT-AV2 é distribuído sob a BSD 3-Clause Clear License (que se isenta da concessão de patentes) em conjunto com a AOMedia Patent License 1.0 referenciada no README. [5][6]
- Em 26 de dezembro de 2026, o repositório AOMediaCodec/SVT-AV2 possuía 250 estrelas, 18 forks e 27 issues abertas no GitHub; benchmarks independentes de BD-rate e velocidade permanecem não confirmados. [2][10]

## Linha do tempo

- 2020-08: O antecessor SVT-AV1 é adotado pelo AOMedia Software Implementation Working Group. [5]
- 2026-03-26: O repositório AOMediaCodec/SVT-AV2 é criado no GitHub. [2]
- 2026-05-28: A AOMedia lança a especificação AV2 Bitstream & Decoding Process Specification v1.0.0 e o código de referência AVM. [8]
- 2026-12-19: O Phoronix noticia a disponibilidade pública inicial do SVT-AV2 no candidato a lançamento v0.1-rc2. [11]
- 2026-12-22: O SVT-AV2 v0.1 (commit 3864e44) recebe a tag de primeiro lançamento oficial. [3]
- 2026-12-25: O SVT-AV2 v0.1 é publicado no GitHub Releases (01:19 UTC) e noticiado pelo Phoronix. [4][10]

## Fontes

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (verificado 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (verificado 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. publicado 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (verificado 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. publicado 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (verificado 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (verificado 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (verificado 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (verificado 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. publicado 2026-05-28. https://av2.aomedia.org/ (verificado 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (verificado 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. publicado 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (verificado 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. publicado 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (verificado 2026-12-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "SVT-AV2 (Scalable Video Technology for AV2)." Versão 24e39d20, 2026-12-26. https://mimirwiki.com/pt/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/pt/wiki/svt-av2](https://mimirwiki.com/pt/wiki/svt-av2)
