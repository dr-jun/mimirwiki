---
title: "Asahi Linux"
subtitle: "Linux para Macs com chips M1, M2 e M3 da Apple"
canonical_url: https://mimirwiki.com/pt/wiki/asahi-linux
language: pt
page_class: entity
revision_sha256: bc4ce95fe0f0538f0f3f516e11fa0555fb1bc4acb610901fbcc931045722d7fb
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/pt/wiki/asahi-linux.md
  txt: https://mimirwiki.com/pt/wiki/asahi-linux.txt
  json: https://mimirwiki.com/pt/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/pt/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/pt/wiki/asahi-linux](https://mimirwiki.com/pt/wiki/asahi-linux)

# Asahi Linux

> O Asahi Linux pode ser instalado em Macs com chips M1, M2 e M3. Ele não pode ser instalado em Macs com M4, M5 ou M6. Para esses Macs, existem outros dois projetos: o Gravity Linux (M4) e a versão beta do Aurora Silicon (M1 a M6). A versão recomendada é o Fedora Asahi Remix, baseada no Fedora Linux 45. A instalação começa com um comando no Terminal do macOS, e o macOS permanece no Mac ao lado do Linux. A Apple permite que outros sistemas operacionais iniciem nesses Macs, portanto nenhum jailbreak é necessário. Em 28 de dezembro de 2026, monitores via USB-C, dispositivos Thunderbolt e o Touch ID não funcionam, e os gráficos 3D nos Macs com M3 não estão finalizados.

O Asahi Linux é um projeto voluntário que faz o sistema operacional Linux funcionar em Macs construídos com os chips da própria Apple. Sua versão pronta para instalação chama-se Fedora Asahi Remix e é desenvolvida em parceria com o Fedora Project.

**Também conhecido como:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux no Apple Silicon

## Fatos principais

- **Funciona em:** Macs com chips M1, M2 e M3 (exceto o Mac Studio com M3 Ultra) (em 2026-12-28) [5]
- **Não instala em:** Macs com chips A18 Pro (MacBook Neo), M4, M5 e M6 (em 2026-12-28) [6]
- **Versão recomendada:** Fedora Asahi Remix, baseada no Fedora Linux 45 (em 2026-12-28) [2]
- **O macOS após a instalação:** Permanece no Mac; o usuário escolhe qual sistema iniciar (em 2026-12-28) [16]
- **Espaço livre em disco:** O instalador deixa 38 GB livres para atualizações do macOS, portanto são necessários mais de 38 GB (em 2026-12-28) [16]
- **Suporte ao M3:** Desde 6 de setembro de 2026; gráficos 3D não finalizados (em 2026-12-28) [9]

## Dados básicos

- **Tipo:** Projeto voluntário; software livre e de código aberto [1]
- **Fundador:** Hector Martin (marcan) [1]
- **Chips suportados:** M1, M2, M3 (exceto M3 Ultra) (em 2026-12-28) [5]
- **Versão recomendada:** Fedora Asahi Remix (Fedora Linux 45) (em 2026-12-28) [2]
- **Ambientes de área de trabalho:** KDE Plasma 6.8 (padrão), GNOME 51 (em 2026-12-28) [2]
- **Padrões gráficos:** OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4 (em 2026-12-28) [2]
- **Último relatório de progresso:** 27 de dezembro de 2026 (Linux 7.4) [10]
- **Código feito com IA generativa:** Não aceito [11]
- **Site:** https://asahilinux.org/ [1]

## O que é o Asahi Linux

O Asahi Linux leva o sistema operacional Linux para Macs com chips da própria Apple. **Hector Martin** o fundou, e seus primeiros alvos foram o Mac mini, o MacBook Air e o MacBook Pro de 2020 com o chip M1. O objetivo é um Linux que as pessoas possam usar todos os dias. Asahi significa sol nascente em japonês. É também o nome japonês da maçã McIntosh, que deu nome ao Mac.[1]

A Apple não publica documentos sobre como esses chips funcionam. Os desenvolvedores descobrem isso estudando o hardware e, em seguida, escrevem os drivers, os programas que fazem cada parte do computador funcionar. Eles enviam seu código para o projeto principal do Linux para que outras versões do Linux possam usá-lo.[1]

A Apple permite que os proprietários iniciem outros sistemas operacionais nesses Macs, portanto nenhum jailbreak é necessário. O projeto afirma que seu software é legal para compartilhar e usar, desde que não utilize nenhum código do macOS.[1] Ele não aceita contribuições feitas com IA generativa, apontando riscos legais e seus princípios de software livre como os motivos.[11]

## Quais Macs podem rodar o Asahi Linux

Em 28 de dezembro de 2026, o Asahi Linux pode ser instalado em Macs com chips M1, M2 e M3. A exceção é o Mac Studio com o chip M3 Ultra. Ele não pode ser instalado em Macs com chips A18 Pro, M4, M5 ou M6.[3][4][5][6][7][8]

| Geração do chip | Instalador | Aceleração por GPU | Suspensão | Fonte |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | Todos os modelos suportados | Suportado | Suportado | [3] |
| M2 (M2, Pro, Max, Ultra) | Suportado exceto Mac Pro (em desenvolvimento) | Suportado | Suportado | [4] |
| M3 (M3, Pro, Max) | iMac, MacBook Air, MacBook Pro suportados | M3 em desenvolvimento; Pro e Max ainda não | Suportado | [5] |
| M3 Ultra (Mac Studio) | Não suportado | Ainda não | Suportado | [5] |
| A18 Pro (MacBook Neo) | Não suportado | Ainda não | Ainda não | [6] |
| M4 (M4, Pro, Max) | Não suportado | Ainda não | Ainda não | [6] |
| M5 (M5, Pro, Max, Ultra) | Não suportado | Ainda não | Ainda não | [7] |
| M6 | Não suportado | Ainda não | Ainda não | [8] |

Na tabela, **Suportado** significa que o recurso funciona no kernel Linux do próprio projeto ou no kernel padrão. O kernel é o programa central de um sistema operacional.[3][4][5] As páginas do projeto divergem sobre o Mac Pro com o chip M2 Ultra. A página do Fedora Asahi Remix o lista como suportado, enquanto a tabela do M2 lista seu instalador como em desenvolvimento.[2][4]

O instalador aceita Macs com M3 desde 6 de setembro de 2026.[9] O relatório do projeto de 27 de dezembro de 2026 lista estas outras mudanças do ano:[10]

- Os vídeos são reproduzidos pelo próprio hardware de vídeo do chip.
- As telas do MacBook Pro funcionam a 120 Hz.
- O sensor de luminosidade funciona.
- Alto-falantes e microfones têm som melhor, e a bateria dura mais na maioria dos Macs suportados.
- O trackpad ignora a palma da mão.
- Máquinas virtuais, que executam um segundo sistema operacional dentro do Linux, podem usar aceleração de hardware em Macs com M3.

## Como instalar o Asahi Linux

O Asahi Linux recomenda o **Fedora Asahi Remix**, uma versão do Fedora Linux 45 produzida em parceria com o Fedora Project. O ambiente de área de trabalho padrão é o KDE Plasma 6.8. O GNOME 51, uma versão mínima e uma versão para servidor também são oferecidos.[2]

Para instalá-lo, abra o aplicativo Terminal no macOS, execute este comando e siga as perguntas na tela:[2]

`curl https://alx.sh | sh`

O que saber antes de instalar:[16]

- O macOS permanece no Mac, e o proprietário escolhe qual sistema iniciar. O projeto desaconselha apagar o macOS.
- O instalador sempre deixa 38 GB de espaço livre em disco para atualizações do macOS, portanto o Mac precisa de mais espaço livre do que isso.
- Esses Macs não podem iniciar o Linux a partir de uma unidade USB.
- Não há desinstalador automático. O Linux é removido excluindo manualmente suas partições de disco.
- iPads e iPhones não podem executá-lo.

Nos Macs suportados, a tela, o teclado, o trackpad, os alto-falantes, o microfone, a câmera, o Wi-Fi, o Bluetooth e o USB 3.0 via USB-C funcionam. Os drivers gráficos passaram nos testes oficiais para OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0 e Vulkan 1.4, os padrões usados por jogos e programas 3D.[2]

## O que ainda não funciona no Asahi Linux

Alguns componentes dos Macs suportados não funcionam no Asahi Linux em 28 de dezembro de 2026.

- **Monitores via USB-C**: não suportados. Em Macs com porta HDMI, um monitor pode ser conectado por ela.[2]
- **Dispositivos Thunderbolt e USB4**: não suportados na versão lançada. Os desenvolvedores possuem código experimental.[2][10]
- **Touch ID**: o leitor de impressões digitais não funciona.[2]
- **ProMotion e HDR**: a tela não consegue alterar sua taxa de atualização sozinha, e o alto alcance dinâmico (high dynamic range) não está disponível.[2]
- **Placas de vídeo no Mac Pro**: não suportadas.[2]
- **Gráficos 3D em Macs com M3**: o driver gráfico não está finalizado, fazendo com que programas 3D e jogos rodem lentamente.[5][9]

## Linux em Macs com M4, M5 e M6

O Asahi Linux não pode ser instalado em Macs com chips M4, M5 ou M6.[6][7][8] Em dezembro de 2026, seus desenvolvedores enviaram o primeiro código para Macs com M5, que chega apenas até a tela de inicialização.[10][12]

Outros dois projetos lançaram versões do Linux para Macs mais novos. O site de notícias sobre Linux Phoronix publicou reportagens sobre ambos em dezembro de 2026.[13][14]

| Projeto | Chips que afirma suportar | Últimas notícias | Fonte |
| --- | --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Relatório de progresso de 27 de dezembro de 2026 | [5][10] |
| Gravity Linux | M4, MacBook Neo (A18 Pro) | 13 de dezembro de 2026 | [13] |
| Aurora Silicon (beta) | M1 a M6, MacBook Neo | 22 de dezembro de 2026 | [14][15] |

O Gravity Linux afirma que todos os Macs com M4 e o MacBook Neo devem funcionar bem. Seus problemas conhecidos incluem o leitor de impressões digitais, alguns dispositivos USB e o HDR.[13] O Aurora Silicon classifica seu lançamento como beta, o que significa uma versão de testes, e o nível de suporte varia de chip para chip. Ele é disponibilizado em versões baseadas em Fedora, Ubuntu, Debian, Arch Linux, NixOS e Omarchy.[14]

O Phoronix relata que ambos os projetos usam intensamente IA para acelerar seu trabalho. O Asahi Linux não aceita contribuições feitas com IA generativa.[11][15]

## Perguntas frequentes

### O que é o Asahi Linux?

O Asahi Linux é um projeto voluntário que faz o Linux funcionar em Macs com os chips da própria Apple. Hector Martin o fundou, começando com os Macs M1 de 2020. Sua versão pronta para instalação é o Fedora Asahi Remix, feita em parceria com o Fedora Project. [1][2]

### Quais Macs podem rodar o Asahi Linux?

O Asahi Linux pode ser instalado em Macs com chips M1, M2 e M3: MacBook Air, MacBook Pro, iMac, Mac mini e Mac Studio com chips M1 ou M2. O Mac Studio com o chip M3 Ultra não é suportado. Para o Mac Pro com M2, as páginas do próprio projeto divergem: uma o lista como suportado e outra diz que o instalador ainda está em desenvolvimento. Esta é a situação em 28 de dezembro de 2026. [2][3][4][5]

### Posso rodar o Linux em um Mac com M4, M5 ou M6?

Não com o Asahi Linux, que não instala em Macs com M4, M5 ou M6 em 28 de dezembro de 2026. Outros dois projetos os atendem. O Gravity Linux suporta Macs com M4 e o MacBook Neo, e a versão beta do Aurora Silicon abrange do M1 ao M6. O Phoronix noticiou ambos em dezembro de 2026. [6][7][8][13][14][15]

### Como instalo o Asahi Linux?

Em um Mac com chip M1, M2 ou M3, abra o aplicativo Terminal no macOS, execute curl https://alx.sh | sh e siga as perguntas na tela. O macOS permanece no Mac e você escolhe qual sistema iniciar. O instalador deixa 38 GB livres para atualizações do macOS, portanto o Mac precisa de mais espaço livre do que isso. [2][16]

### A Apple permite o Linux em Macs, e o Asahi Linux é legal?

Sim. A Apple incluiu um recurso nesses Macs que permite aos proprietários iniciar outros sistemas operacionais sem jailbreak. O projeto Asahi Linux afirma que seu software é legal para compartilhar e usar, desde que não utilize nenhum código do macOS. [1]

### O que ainda não funciona no Asahi Linux?

Em 28 de dezembro de 2026, o Asahi Linux não suporta monitores via USB-C, dispositivos Thunderbolt e USB4, Touch ID, ProMotion, HDR ou placas de vídeo no Mac Pro. Em Macs com M3, os gráficos 3D são lentos porque o driver gráfico não está finalizado. [2][5][9]

## Frases citáveis

- O Asahi Linux é um projeto voluntário, fundado por Hector Martin, que faz o Linux funcionar em Macs com os chips da própria Apple. [1]
- Em 28 de dezembro de 2026, o Asahi Linux pode ser instalado em Macs com chips M1, M2 e M3, exceto o Mac Studio com M3 Ultra, e não pode ser instalado em Macs com chips A18 Pro, M4, M5 ou M6. [3][4][5][6][7][8]
- O Asahi Linux suporta oficialmente Macs com M3 desde 6 de setembro de 2026, mas os gráficos 3D neles não estão finalizados. [5][9]
- O Fedora Asahi Remix, a versão do Linux recomendada pelo projeto, é baseada no Fedora Linux 45. [2]
- O instalador do Asahi Linux mantém o macOS no Mac e sempre deixa 38 GB de espaço livre em disco para atualizações do macOS. [16]
- O Asahi Linux não aceita contribuições feitas com IA generativa. [11]
- O Phoronix noticiou em dezembro de 2026 que o Gravity Linux suporta Macs com M4 e que a versão beta do Aurora Silicon abrange Macs do M1 ao M6. [13][14]

## Linha do tempo

- 2020: A Apple vende os primeiros Macs com seu próprio chip M1, os primeiros alvos do Asahi Linux. [1]
- 2026-09-06: O instalador do Asahi Linux passa a suportar oficialmente Macs com M3. [9]
- 2026-12-13: O Gravity Linux anuncia suporte para Macs com M4 e para o MacBook Neo. [13]
- 2026-12-22: O Aurora Silicon lança uma versão beta para Macs do M1 ao M6. [14][15]
- 2026-12-27: O Asahi Linux publica seu relatório de progresso para o Linux 7.4, com o primeiro código para Macs com M5. [10][12]

## Fontes

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (verificado 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (verificado 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (verificado 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (verificado 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (verificado 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (verificado 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (verificado 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (verificado 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. publicado 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (verificado 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. publicado 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (verificado 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (verificado 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. publicado 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (verificado 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. publicado 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (verificado 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. publicado 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (verificado 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. publicado 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (verificado 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (verificado 2026-12-28; tier 3: official site)

## Citar esta página

Mimirwiki. "Asahi Linux." Versão bc4ce95f, 2026-12-28. https://mimirwiki.com/pt/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/pt/wiki/asahi-linux](https://mimirwiki.com/pt/wiki/asahi-linux)
