---
title: "Aurora Silicon"
subtitle: "Versão beta do Linux para Macs M1 a M6 e MacBook Neo"
canonical_url: https://mimirwiki.com/pt/wiki/aurora-silicon
language: pt
page_class: entity
revision_sha256: 050395df1e8587d0c47666c0c615fdd432488c1ccceeb8ddc6a3e08dec5c850d
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/pt/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/pt/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/pt/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/pt/wiki/aurora-silicon](https://mimirwiki.com/pt/wiki/aurora-silicon)

# Aurora Silicon

> O Aurora Silicon é uma versão beta de código aberto lançada em 22 de dezembro de 2026 que instala o Linux ao lado do macOS na maioria dos Macs com chips M1 a M6 e no MacBook Neo. Exige o macOS 27.2 ou posterior, mantém o macOS intacto e permite aos usuários escolher o sistema na inicialização. Os recursos suportados variam conforme o modelo de Mac, por isso os usuários precisam consultar primeiro o painel de validação de hardware do projeto.

O Aurora Silicon é um programa de código aberto que instala o Linux ao lado do macOS em computadores Mac com chips M1 a M6 da Apple e no MacBook Neo. O Linux é um sistema operacional que executa um computador, semelhante ao Windows ou ao macOS. Lançado em versão beta pública em 22 de dezembro de 2026, ele mantém o macOS intacto para que os usuários escolham qual sistema iniciar.

**Também conhecido como:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## Fatos principais

- **Status de lançamento:** Beta público lançado em 22 de dezembro de 2026 (em 2026-12-29) [1]
- **Hardware compatível:** Maioria dos Macs M1 a M6 e MacBook Neo (varia por modelo) (em 2026-12-29) [1]
- **Versão mínima do macOS:** macOS 27.2 ou posterior (em 2026-12-29) [1]
- **Comportamento de dual-boot:** Mantém o macOS intacto; escolha do sistema segurando o botão liga/desliga (em 2026-12-29) [9]
- **Opções de Linux:** 6 distribuições: Omarchy (principal), Fedora, Arch ARM, Debian, NixOS, baseada no Ubuntu (em 2026-12-29) [9]
- **Teste independente:** O Phoronix (28 de dez. de 2026) considerou a velocidade do Linux no Mac mini M6 competitiva frente ao macOS 27.3.1 (em 2026-12-29) [8]

## Dados básicos

- **Nome:** Aurora Silicon [1]
- **Tipo:** Instalador e plataforma Linux de código aberto para Macs com Apple Silicon [1]
- **Data de lançamento do beta:** 22 de dezembro de 2026 [1]
- **Chips alvo:** Macs Apple M1 a M6 e MacBook Neo [1]
- **macOS exigido:** macOS 27.2 ou posterior [1]
- **Distribuição principal:** Omarchy (além de Fedora, Arch Linux ARM, Debian, NixOS e baseada no Ubuntu) [9]
- **Dual boot:** Sim (o macOS não é apagado) [9]
- **Projeto de driver para Windows:** Glass (em desenvolvimento, ainda não lançado) [5]
- **Painel de validação de hardware:** github.com/aurora-silicon/hardware-validation [3]
- **Site oficial:** aurorasilicon.org [1]

## O que é o Aurora Silicon

O Aurora Silicon é um projeto de código aberto que leva o Linux para Macs com Apple Silicon ao lado do macOS.[1][2] O Linux é um sistema operacional de computador, assim como o Windows ou o macOS.[1] Lançado em versão beta em 22 de dezembro de 2026, o Aurora Silicon junta-se a outros dois projetos que oferecem Linux em Macs com chips da Apple.[7][9][11]

| Projeto | Chips listados como suportados | Status (dezembro de 2026) |
| --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Instalador oficial disponível |
| Gravity Linux | M4, MacBook Neo | Suporte ao M4 anunciado em 13 de dezembro de 2026 |
| Aurora Silicon | M1 a M6, MacBook Neo | Beta lançado em 22 de dezembro de 2026 |

Cada projeto abrange uma gama diferente de hardware da Apple e segue sua própria abordagem de desenvolvimento.[7][9][11]

## Quais Macs foram testados

O Aurora Silicon é voltado para a maioria dos Macs com chips M1 a M6 e para o MacBook Neo, exigindo o macOS 27.2 ou posterior.[1][2] Como o suporte de hardware varia acentuadamente entre os modelos, o projeto publica um painel de validação em tempo real, cujo conteúdo foi resumido por veículos de tecnologia no final de dezembro de 2026.[3][9][10]

| Modelo de Mac | Status de validação |
| --- | --- |
| MacBook Neo | 31 recursos funcionando, 3 parciais |
| Mac mini M6 | Instalador testado |
| MacBook Air M5 de 13 polegadas | Instalador testado |
| MacBook Pro M6 de 14 polegadas | Ainda não testado |
| iMac M6 | Não testado (experimental) |

Recomenda-se que os usuários verifiquem seu modelo exato no painel de validação de hardware antes de instalar.[3][10]

## Como funciona a instalação

Para instalar o Aurora Silicon, os usuários atualizam o sistema para o macOS 27.2 ou posterior, fazem backup do Mac e abrem o instalador baixado em `aurorasilicon.org`.[1][4][9][10] O macOS permanece instalado, e os usuários escolhem entre o macOS e o Linux segurando o botão liga/desliga ao ligar o computador.[9] Usuários atuais do Asahi Linux podem migrar com um único comando, sem precisar reinstalar.[1][10]

O instalador oferece seis distribuições Linux que compartilham o mesmo kernel.[1][9]

- Omarchy (opção principal)
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Edição baseada no Ubuntu

## Recursos anunciados e testes independentes

No anúncio da versão beta, o projeto listou diversos recursos suportados que variam conforme o modelo de Mac.[1][9][10]

- Drivers gráficos personalizados para Vulkan 1.4 e OpenGL 4.6
- Suporte ao Steam e a jogos de Windows
- Telas de 120Hz e HDR
- Touch ID, Thunderbolt e decodificação de vídeo por hardware

Todos os recursos listados provêm do próprio anúncio beta do projeto e dependem do modelo do Mac.[1][10] Um projeto separado de drivers do Aurora Silicon chamado `Glass` tem como objetivo inicializar o Windows diretamente em Macs com Apple Silicon, mas ainda não foi lançado.[5][9]

Testes da mídia independente começaram logo após o lançamento.[8] Em 28 de dezembro de 2026, o Phoronix comparou o Aurora Silicon com o macOS 27.3.1 em um Mac mini M6 de 12 núcleos com 16GB de memória.[8] A publicação classificou o desempenho do Linux como muito competitivo.[8] Separadamente, um desenvolvedor do projeto relatou uma duração de bateria em repouso até 2,8 vezes maior em um teste com um único dispositivo, realizado em um MacBook Pro M4 Max de 16 polegadas com brilho reduzido.[6]

## Limitações da versão beta e política de desenvolvimento com IA

Por se tratar de uma versão beta, os desenvolvedores do Aurora Silicon alertam que erros ocorrem e que um pequeno número de Macs pode falhar ao inicializar o Linux.[1] O site gHacks também destacou a recomendação de salvar arquivos abertos antes de fechar a tampa do notebook.[10]

Os desenvolvedores do Aurora Silicon afirmam que fazem uso intenso de ferramentas de programação com IA (inteligência artificial), enquanto humanos orientam, revisam e testam os resultados.[10] As regras do projeto proíbem o envio de relatórios de bugs ou contribuições de código ao Asahi Linux, pois os dois projetos mantêm políticas diferentes sobre código assistido por IA.[10]

## Perguntas frequentes

### Quais Macs podem executar o Aurora Silicon?

O Aurora Silicon é voltado para a maioria dos Macs Apple com chips M1 a M6 e para o MacBook Neo com macOS 27.2 ou posterior. O suporte a recursos varia conforme a máquina, por isso os usuários devem consultar o painel de validação de hardware do projeto para o seu modelo. [1][2][3]

### Qual é a diferença entre o Aurora Silicon e o Asahi Linux?

O Asahi Linux oferece um instalador oficial para Macs M1, M2 e M3, enquanto o Aurora Silicon disponibiliza uma versão beta voltada para Macs M1 a M6 e o MacBook Neo. Os dois projetos também adotam políticas diferentes em relação ao código assistido por IA. [7][9][10]

### Como faço para instalar o Aurora Silicon?

Atualize o macOS para a versão 27.2 ou posterior, faça backup dos seus arquivos e execute o instalador disponível em aurorasilicon.org. Usuários atuais do Asahi Linux podem migrar com um único comando sem reinstalar. [1][4][9][10]

### O Aurora Silicon apaga o macOS?

Não. O Aurora Silicon instala o Linux ao lado do macOS em uma configuração de inicialização dupla (dual-boot), e você segura o botão liga/desliga ao iniciar para escolher qual sistema operacional carregar. [1][9]

### O Aurora Silicon pode executar jogos de Windows ou o próprio Windows?

O projeto informa que o Steam e jogos de Windows podem rodar no Linux usando recursos de CPU projetados para o Rosetta, dependendo do modelo do Mac. A inicialização do próprio Windows por meio do driver Glass do projeto ainda está em desenvolvimento e não foi lançada. [1][5][9]

### É seguro usar o Aurora Silicon como sistema principal?

O Aurora Silicon é uma versão beta com riscos conhecidos, incluindo bugs e casos raros em que o Linux não inicializa em um Mac. O projeto recomenda fazer backup antes, e o gHacks aconselha salvar o trabalho antes de fechar a tampa do notebook. [1][10]

## Frases citáveis

- O Aurora Silicon foi lançado como beta público em 22 de dezembro de 2026, voltado para a maioria dos Macs Apple M1 a M6 e para o MacBook Neo com macOS 27.2 ou posterior. [1][2]
- O Aurora Silicon instala o Linux ao lado do macOS sem apagar o macOS, e os usuários seguram o botão liga/desliga na inicialização para escolher um sistema operacional. [1][9]
- O instalador oferece seis distribuições: Omarchy, Fedora, Arch Linux ARM, Debian, NixOS e uma edição baseada no Ubuntu, além de permitir que usuários do Asahi Linux migrem com um único comando. [1][9][10]
- De acordo com o painel de validação do projeto resumido em reportagens, o MacBook Neo tem 31 recursos funcionando e 3 parciais, enquanto o MacBook Pro M6 de 14 polegadas e o iMac M6 permanecem sem testes. [3][9][10]
- Em 28 de dezembro de 2026, o Phoronix testou o Aurora Silicon em um Mac mini M6 de 12 núcleos com 16GB de RAM em comparação com o macOS 27.3.1 e classificou seu desempenho em Linux como muito competitivo. [8]
- Um desenvolvedor do projeto mediu uma duração de bateria em repouso até 2,8 vezes maior em um MacBook Pro M4 Max de 16 polegadas com brilho reduzido. [6]
- O driver Glass do Aurora Silicon para inicializar o Windows diretamente em Macs com Apple Silicon ainda está em desenvolvimento, e as regras do projeto proíbem enviar bugs ou código ao Asahi Linux devido a políticas divergentes sobre IA. [5][9][10]

## Linha do tempo

- 2026-12-13: O projeto independente Gravity Linux anuncia suporte para Macs M4 e o MacBook Neo. [11]
- 2026-12-22: O Aurora Silicon lança sua versão beta pública para Macs M1 a M6 e o MacBook Neo. [1][2][7]
- 2026-12-28: O Phoronix publica uma análise independente no Mac mini M6 comparando o Aurora Silicon com o macOS 27.3.1. [8]

## Fontes

1. The Aurora Beta is here. Aurora Silicon. publicado 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (verificado 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. publicado 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (verificado 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (verificado 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (verificado 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (verificado 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). publicado 2026-12. https://axxzywastaken.github.io/aurora-feed/ (verificado 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. publicado 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (verificado 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. publicado 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (verificado 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. publicado 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (verificado 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. publicado 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (verificado 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. publicado 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (verificado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Aurora Silicon." Versão 050395df, 2026-12-29. https://mimirwiki.com/pt/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/pt/wiki/aurora-silicon](https://mimirwiki.com/pt/wiki/aurora-silicon)
