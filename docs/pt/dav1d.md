---
title: "dav1d (decodificador AV1)"
subtitle: "Decodificador de CPU multiplataforma e de código aberto para o formato de vídeo AV1 mantido pela VideoLAN"
canonical_url: https://mimirwiki.com/pt/wiki/dav1d
language: pt
page_class: entity
revision_sha256: 7af45efa6db9866a7351a6bcccb93525025c4f75b3ad8f18c813657806fe6a7e
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/pt/wiki/dav1d.md
  txt: https://mimirwiki.com/pt/wiki/dav1d.txt
  json: https://mimirwiki.com/pt/wiki/dav1d.json
  jsonld: https://mimirwiki.com/pt/wiki/dav1d.jsonld
translations:
  en: https://mimirwiki.com/wiki/dav1d
  ko: https://mimirwiki.com/ko/wiki/dav1d
  ja: https://mimirwiki.com/ja/wiki/dav1d
  zh: https://mimirwiki.com/zh/wiki/dav1d
  es: https://mimirwiki.com/es/wiki/dav1d
  de: https://mimirwiki.com/de/wiki/dav1d
  fr: https://mimirwiki.com/fr/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  it: https://mimirwiki.com/it/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/pt/wiki/dav1d](https://mimirwiki.com/pt/wiki/dav1d)

# dav1d (decodificador AV1)

> O dav1d é um decodificador AV1 por software, gratuito e de código aberto, criado por colaboradores do VideoLAN, VLC e FFmpeg com apoio da AOMedia. Ele permite a reprodução rápida de AV1 via CPU em navegadores como Firefox e Chrome, ferramentas de mídia como VLC e FFmpeg, dispositivos Android 12+ e aplicativos da Meta e Netflix. A versão 1.6.0 ('Concorde', 2026-12-26) introduziu um escalonador majoritariamente livre de bloqueios (lock-free), entregando decodificação 1080p cerca de 40% mais rápida com 64 threads em testes dos desenvolvedores.

O dav1d é um decodificador por software multiplataforma e de código aberto para o formato de vídeo AV1, desenvolvido pelas comunidades VideoLAN, VLC e FFmpeg com patrocínio da Alliance for Open Media (AOMedia). O nome é um acrônimo recursivo para 'dav1d is an AV1 decoder' (dav1d é um decodificador AV1). Escrito em C99 e linguagem assembly otimizada manualmente, o dav1d decodifica vídeo AV1 em CPUs de uso geral em computadores, dispositivos móveis e sistemas embarcados quando a decodificação dedicada por hardware não está disponível. A versão 1.6.0 ('Concorde'), lançada em 2026-12-26, reformulou o escalonador de tarefas para reduzir a contenção de threads em processadores com alto número de núcleos.

**Também conhecido como:** libdav1d, decodificador dav1d

## Fatos principais

- **Último lançamento:** 1.6.0 ('Concorde'), 2026-12-26 (em 2026-12-27) [1]
- **Licença:** BSD de 2 cláusulas (BSD 2-Clause) [4]
- **Linguagem e compilação:** C99 e assembly; Meson e Ninja [4]
- **Decodificação 1080p com 64 threads na 1.6.0:** Cerca de 40% mais rápida com o novo escalonador (medido pelos desenvolvedores) (em 2026-12-26) [1]
- **Projeto sucessor:** dav2d (decodificador AV2, anunciado em 2026-05-31) [12]

## Dados básicos

- **Nome completo:** dav1d is an AV1 decoder [3]
- **Desenvolvedores:** Comunidades VideoLAN, VLC e FFmpeg (patrocinado pela AOMedia) [3]
- **Anúncio inicial:** 2018-10-01 [3]
- **Primeiro lançamento oficial:** 0.1.0 ('Gazelle'), 2018-12-11 [16]
- **Último lançamento:** 1.6.0 ('Concorde'), 2026-12-26 (em 2026-12-27) [1]
- **Lançamento anterior:** 1.5.5 ('Sonic'), 2026-11-27 [2]
- **Licença:** BSD de 2 cláusulas (BSD 2-Clause) [4]
- **Escrito em:** C99 e assembly SIMD [4]
- **Sistema de compilação:** Meson e Ninja [4]
- **Cobertura do formato:** Todos os recursos do AV1; 8, 10 e 12 bits; 4:2:0, 4:2:2, 4:4:4, monocromático [16]
- **Vulnerabilidade corrigida:** CVE-2024-1580 (corrigida na 1.4.0) [2]

## Papel do dav1d na reprodução de vídeo AV1

O dav1d decodifica o AV1, um codec de vídeo livre de royalties publicado pela Alliance for Open Media, diretamente na CPU de um dispositivo.[3][5] O presidente da VideoLAN, Jean-Baptiste Kempf, apresentou o projeto em 2018-10-01 escrevendo que o decodificador de referência do AV1 era uma base de código de pesquisa com muito a melhorar.[3] As comunidades por trás do VideoLAN, VLC e FFmpeg construíram o dav1d para ser pequeno, rápido, com suporte adequado a múltiplas threads e portátil entre sistemas operacionais e arquiteturas de processador.[3][4]

Muitos dispositivos não possuíam um decodificador de hardware para AV1 quando o formato surgiu, e celulares de preço mais baixo em particular muitas vezes ainda carecem de um, de modo que navegadores e aplicativos de vídeo decodificam o AV1 via software na CPU.[5][8] O dav1d suporta toda a especificação do AV1, incluindo profundidades de cor de 8, 10 e 12 bits, bem como os perfis 4:2:0, 4:2:2, 4:4:4 e monocromático.[16] Ele é escrito em C99 com otimizações em assembly específicas para cada arquitetura, compilado com Meson e Ninja, e distribuído sob a licença permissiva BSD de 2 cláusulas (BSD 2-Clause) para que tanto softwares de código aberto quanto proprietários possam incorporá-lo.[3][4]

## Onde o dav1d é utilizado

O dav1d serve como o decodificador AV1 por software padrão ou integrado nos principais navegadores web, sistemas operacionais móveis, frameworks de mídia e aplicativos de streaming.[5][8][9] Em uma publicação de lançamento de 2026-07-17 para a versão 1.5.4, o desenvolvedor Jean-Baptiste Kempf estimou que o dav1d estava "provavelmente rodando em bilhões de dispositivos".[15] De forma semelhante, a AOMedia lista Google Chrome, Safari, Mozilla Firefox, Microsoft Edge, Android, iOS, Windows, macOS, Linux, FFmpeg e VLC entre as plataformas e ferramentas que utilizam a biblioteca.[5]

| Software ou plataforma | Papel do dav1d | Data de início ou relato |
| --- | --- | --- |
| Mozilla Firefox | Decodificador AV1 padrão em computadores (Windows, macOS, Linux) a partir do Firefox 67 | Maio de 2019[9] |
| Aplicativo Netflix para Android | Reprodução de AV1 por software com suporte a fluxos de 10 bits | 2020-02-05[11] |
| Meta (Facebook e Instagram Reels) | Decodificador AV1 no reprodutor de vídeo para iOS e Android, escolhido após testes de desempenho | 2023-02-21[10] |
| Android 12 e posteriores | Entregue por meio da atualização de sistema do Google Play de março de 2024; os aplicativos precisavam aderir manualmente no início | Relato de 2024-04-19[8] |
| Chrome, Safari, Firefox, Edge | Reprodução de AV1 em navegadores web (visão geral da AOMedia) | Visão geral de 2026-04-29[5] |
| VLC | Reprodução de AV1 (visão geral da AOMedia) | Visão geral de 2026-04-29[5] |
| FFmpeg | Decodificador `libdav1d`, habilitado em tempo de compilação com `--enable-libdav1d` | Documentação do FFmpeg, verificada em 2026-12-27[17] |

## Mudanças e desempenho no dav1d 1.6.0 Concorde

O dav1d 1.6.0, de codinome 'Concorde', foi lançado em 2026-12-26 como o primeiro lançamento da série Concorde.[1][2] A versão compreende 137 commits de 8 colaboradores, com mais de 100 commits de autoria de Henrik Gramner.[1] Sua mudança central de engenharia substitui o escalonador de tarefas anterior por um projeto majoritariamente livre de bloqueios (lock-free) que usa ordenação explícita de memória para rastreamento de progresso, uma pilha de tarefas pendentes sem bloqueios, nenhum mutex por quadro e ativações de threads enviadas apenas quando o trabalho está pronto.[1][2] De acordo com o anúncio de lançamento, essas alterações reduziram as trocas de contexto de threads para um vigésimo do nível anterior com 64 threads.[1]

A atualização também constrói máscaras de filtro de loop na passagem de reconstrução em vez da passagem de decodificação de entropia, para que o próximo quadro possa começar mais cedo.[1][2] As informações de bloco mantidas entre as duas passagens agora são compactadas em 8, 16 ou 24 bytes por bloco, o que torna esse buffer quatro vezes menor.[1] Juntamente com paletas, níveis de filtro de loop e tabelas de probabilidade menores, isso reduziu o pico de uso de memória em 1080p de 6% a 17% quando o processamento paralelo de quadros (frame threading, que decodifica vários quadros ao mesmo tempo) está ativado, e tornou a decodificação de 2% a 3% mais rápida em um AMD Ryzen 7950X nos testes dos desenvolvedores.[1] Otimizações adicionais abrangem granulação de filme (film grain) x86 AVX2, granulação de filme AArch64 e código de predição/movimento de alta profundidade de bits, salto de filtro de loop de máscara vazia, salto de CDEF e tratamento de argumentos de interface de linha de comando (CLI).[2]

Os ganhos de velocidade abaixo vêm dos desenvolvedores do dav1d, que decodificaram um clipe em 1080p antes e depois do novo escalonador; Phoronix e Linuxiac relataram os mesmos números.[1][6][7] Com o escalonador antigo, a velocidade de decodificação quase parava de subir após 12 threads e caía além de 32.[1] A publicação de lançamento observa que outras máquinas apresentarão números diferentes.[1]

| Contagem de threads | Ganho de velocidade com o novo escalonador (clipe 1080p) | Medido por |
| --- | --- | --- |
| 4 ou 8 threads | Cerca de 2% a 3% mais rápido | Desenvolvedores do dav1d[1] |
| 32 threads | Cerca de 12% mais rápido | Desenvolvedores do dav1d[1] |
| 64 threads | Cerca de 40% mais rápido, com 20 vezes menos trocas de contexto | Desenvolvedores do dav1d[1] |

## Histórico de lançamentos do dav1d

Após seu anúncio em 2018-10-01, o dav1d alcançou seu primeiro lançamento oficial, 0.1.0 ('Gazelle'), em 2018-12-11, com suporte completo à especificação AV1 até 12 bits.[3][16] Durante a ramificação 1.5.x 'Sonic', o trabalho concentrou-se amplamente na portabilidade e em conjuntos de instruções mais recentes, como RISC-V, além de manutenção contínua em ARM e x86.[15] A versão 1.5.4 chegou em 2026-07-17 e a 1.5.5 em 2026-11-27, precedendo imediatamente a 1.6.0 em 2026-12-26.[1][2][15]

Em 2026-12-27, a página do projeto na VideoLAN ainda listava a 1.5.4 como o lançamento mais recente, enquanto o registro de alterações `NEWS` no repositório de código-fonte já cobria a 1.5.5 e a 1.6.0.[2][4] As correções de erros na 1.6.0 também abordam a saída de camadas espaciais, relatórios de erros de decodificação, acessos fora dos limites com passos (strides) negativos, uma falha de pilha desalinhada em x86-32 e a rejeição de dimensões de quadro superdimensionadas e grupos de blocos (tile groups) inválidos.[2]

## Atualizações de segurança, rav1d e sucessor dav2d

Decodificadores de vídeo complexos processam fluxos de mídia não confiáveis e são monitorados de perto quanto a falhas de segurança de memória.[14] O CVE-2024-1580 descreveu um estouro de inteiro (integer overflow) no dav1d acionado por vídeos com tamanhos de quadro muito grandes, o que poderia corromper a memória.[13] O registro de alterações do dav1d lista a correção na versão 1.4.0, e a entrada no National Vulnerability Database (NVD) dos EUA recomenda a atualização para versões posteriores à 1.4.0.[2][13] As pontuações base do CVSS 3.1 no NVD diferem conforme o avaliador: o NIST classifica a falha como 8.8 (Alta) e o Google, que a relatou, classifica como 5.9 (Média).[13]

Dois projetos relacionados surgiram a partir do dav1d.[12][14] Primeiro, a iniciativa Prossimo do ISRG e a Immunant criaram o **rav1d**, uma conversão para Rust com segurança de memória que traduz o código C do dav1d enquanto reutiliza suas rotinas em assembly otimizadas manualmente já existentes.[14] Segundo, em 2026-05-31, a VideoLAN anunciou o **dav2d**, um decodificador separado de código aberto sob a mesma licença no estilo BSD para o codec de vídeo sucessor AV2.[12] Kempf escreveu na publicação de lançamento da 1.6.0 que a maior parte do trabalho agora vai para o dav2d, e que o dav1d permanecerá porque o AV1 "estará lá por muito tempo".[1]

## Perguntas frequentes

### O que é o dav1d?

O dav1d é um decodificador por software gratuito e de código aberto para o formato de vídeo AV1, escrito em C99 e assembly pelas comunidades VideoLAN, VLC e FFmpeg com patrocínio da Alliance for Open Media. Ele é executado em CPUs sob a licença BSD de 2 cláusulas (BSD 2-Clause) para permitir a reprodução rápida de AV1 em computadores, celulares e aplicativos. [3][4]

### Quais programas e sistemas operacionais usam o dav1d?

O dav1d é usado no VLC, no FFmpeg (por meio de seu decodificador `libdav1d`), no Firefox para computadores (o padrão desde o Firefox 67 em maio de 2019), em dispositivos Android 12 e mais recentes (desde a atualização de sistema do Google Play de março de 2024), nos aplicativos Facebook e Instagram Reels da Meta e no aplicativo da Netflix para Android. A AOMedia também lista Chrome, Safari, Edge, iOS, Windows, macOS e Linux. [5][8][9][10][11][17]

### Quão mais rápido é o dav1d 1.6.0?

No próprio teste dos desenvolvedores em um clipe de 1080p, o novo escalonador no dav1d 1.6.0 tornou a decodificação cerca de 40% mais rápida com 64 threads, cerca de 12% mais rápida com 32 threads e de 2% a 3% mais rápida com 4 ou 8 threads. O pico de uso de memória com processamento paralelo de quadros (frame threading) caiu de 6% a 17% em 1080p. Os desenvolvedores observam que outras máquinas apresentarão números diferentes. [1]

### Celulares sem um decodificador de hardware AV1 ainda podem reproduzir vídeo AV1?

Sim. Um celular sem um decodificador de hardware AV1 pode decodificar AV1 em sua CPU com um decodificador por software como o dav1d. Dispositivos Android 12 e mais recentes receberam o dav1d por meio da atualização de sistema do Google Play de março de 2024, e o 9to5Google relatou que a maioria deles pode reproduzir pelo menos vídeo em 720p a 30 quadros por segundo dessa maneira, embora os aplicativos precisassem aderir manualmente no início. [5][8]

### Como o dav1d difere do dav2d?

O dav1d decodifica o formato de vídeo AV1 finalizado em 2018, enquanto o dav2d é um projeto mais recente da VideoLAN anunciado em 2026-05-31 para decodificar o AV2, o codec sucessor da Alliance for Open Media. Ambos usam uma licença de código aberto no estilo BSD, e o dav1d continua recebendo manutenção paralelamente ao desenvolvimento do dav2d. [1][12]

## Frases citáveis

- O dav1d é um decodificador de software AV1 de código aberto escrito em C99 e assembly sob a licença BSD de 2 cláusulas (BSD 2-Clause). [4]
- O dav1d 1.6.0 ('Concorde') foi anunciado em 2026-12-26 com 137 commits de 8 colaboradores, mais de 100 deles por Henrik Gramner. [1]
- No teste dos desenvolvedores em um clipe de 1080p, o escalonador introduzido no dav1d 1.6.0 foi cerca de 40% mais rápido com 64 threads e causou 20 vezes menos trocas de contexto. [1]
- O dav1d 1.6.0 reduziu o pico de uso de memória com processamento paralelo de quadros de 6% a 17% em 1080p e tornou seu buffer de informações de bloco quatro vezes menor. [1]
- O Firefox 67 habilitou o dav1d por padrão em computadores Windows, macOS e Linux em maio de 2019. [9]
- Dispositivos Android 12 e mais recentes receberam o dav1d via atualização de sistema do Google Play de março de 2024, permitindo a decodificação por software em 720p30 na maioria dos aparelhos. [8]
- O CVE-2024-1580, um estouro de inteiro em tamanhos de quadro AV1 muito grandes que o dav1d corrigiu na versão 1.4.0, possui pontuações CVSS 3.1 de 8.8 pelo NIST e 5.9 pelo Google. [2][13]
- A VideoLAN anunciou o dav2d em 2026-05-31 como um decodificador AV2 de código aberto dando continuidade ao trabalho iniciado com o dav1d. [12]

## Linha do tempo

- 2018-10-01: Jean-Baptiste Kempf apresenta publicamente o dav1d em nome das comunidades VideoLAN, VLC e FFmpeg. [3]
- 2018-12-11: O primeiro lançamento oficial, dav1d 0.1.0 ('Gazelle'), chega com suporte completo à especificação AV1, incluindo 12 bits. [16]
- 2019-05: O Firefox 67 habilita o dav1d como seu decodificador AV1 padrão em plataformas de computador. [9]
- 2020-02-05: A Netflix começa a transmitir AV1 de 10 bits no Android usando o dav1d. [11]
- 2023-02-21: A Meta detalha a implantação do dav1d como um decodificador AV1 em nível de aplicativo para o Facebook e Instagram Reels. [10]
- 2024-02-19: O CVE-2024-1580, um estouro de inteiro corrigido no dav1d 1.4.0, é publicado no NVD. [2][13]
- 2024-04-19: O 9to5Google relata a distribuição do dav1d para dispositivos Android 12+ por meio da atualização de sistema do Google Play de março de 2024. [8]
- 2024-09-09: A iniciativa Prossimo do ISRG publica o primeiro artigo técnico sobre o rav1d, uma conversão para Rust do código C do dav1d. [14]
- 2026-05-31: A VideoLAN anuncia o dav2d, um decodificador de código aberto para o AV2. [12]
- 2026-07-17: O dav1d 1.5.4 é lançado com otimizações para RISC-V e ARM. [15]
- 2026-11-27: O dav1d 1.5.5 ('Sonic') é lançado com otimizações de CDEF e vetores de movimento. [2]
- 2026-12-26: O dav1d 1.6.0 ('Concorde') é lançado com um escalonador de tarefas majoritariamente livre de bloqueios. [1]

## Fontes

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. publicado 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (verificado 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (verificado 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. publicado 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (verificado 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (verificado 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. publicado 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (verificado 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. publicado 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (verificado 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. publicado 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (verificado 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. publicado 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (verificado 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. publicado 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (verificado 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. publicado 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (verificado 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. publicado 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (verificado 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. publicado 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (verificado 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. publicado 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (verificado 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. publicado 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (verificado 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. publicado 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (verificado 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. publicado 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (verificado 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (verificado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "dav1d (decodificador AV1)." Versão 7af45efa, 2026-12-27. https://mimirwiki.com/pt/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/pt/wiki/dav1d](https://mimirwiki.com/pt/wiki/dav1d)
