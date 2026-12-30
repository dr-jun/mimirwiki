---
title: "Dither (linguagem de programação)"
subtitle: "Linguagem para desenho e som em CPU e GPU"
canonical_url: https://mimirwiki.com/pt/wiki/dither-lang
language: pt
page_class: entity
revision_sha256: 93b377e4d0bfe029a2ea170c8367eed59a862d24c3548f44233d169bba1268f8
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/dither-lang.md
  txt: https://mimirwiki.com/pt/wiki/dither-lang.txt
  json: https://mimirwiki.com/pt/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/pt/wiki/dither-lang.jsonld
translations:
  en: https://mimirwiki.com/wiki/dither-lang
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  ja: https://mimirwiki.com/ja/wiki/dither-lang
  zh: https://mimirwiki.com/zh/wiki/dither-lang
  es: https://mimirwiki.com/es/wiki/dither-lang
  de: https://mimirwiki.com/de/wiki/dither-lang
  fr: https://mimirwiki.com/fr/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  it: https://mimirwiki.com/it/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
  ar: https://mimirwiki.com/ar/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/pt/wiki/dither-lang](https://mimirwiki.com/pt/wiki/dither-lang)

# Dither (linguagem de programação)

> Dither é uma linguagem de programação criada por Lingdong Huang no MIT Media Lab para desenvolver programas gráficos e de áudio que rodam em CPUs e GPUs. Os programadores podem executar o mesmo código diretamente em modo interpretado ou convertê-lo para C ou JavaScript após finalizar. A linguagem compila o código diretamente em sombreadores (shaders), que são pequenos programas executados na placa gráfica, e tem suporte para Windows, macOS, Linux e navegadores web. Qualquer pessoa pode testar Dither sem instalação em um editor online no navegador, e o desenvolvedor afirma que a linguagem ainda está em desenvolvimento ativo com partes incompletas.

Dither é uma linguagem de programação projetada para programação criativa (creative coding), o que significa escrever programas que desenham imagens e geram som. Lingdong Huang, do grupo Future Sketches no MIT Media Lab, desenvolve a linguagem desde 2025. Os programadores podem executar o código Dither diretamente sem compilação ou convertê-lo para C, JavaScript ou sombreadores (shaders) de placa gráfica.

**Também conhecido como:** dither-lang, linguagem Dither, LingDong Dither

## Fatos principais

- **Criador:** Lingdong Huang (MIT Media Lab, grupo Future Sketches) [7]
- **Primeiro lançamento binário:** v0.0.1 (11 de agosto de 2025) [3]
- **Último lançamento:** v0.0.4 (5 de outubro de 2026) (em 2026-12-30) [3]
- **Plataformas compatíveis:** Windows, macOS, Linux e navegadores web [2]
- **Alvos de execução:** Máquina virtual Dither, C, JavaScript/HTML e shaders de GPU [2]
- **Estado de desenvolvimento:** Em desenvolvimento ativo; alguns componentes não funcionam totalmente (em 2026-12-30) [2]

## Dados básicos

- **Nome:** Dither (dither-lang) [2]
- **Desenvolvedor:** Lingdong Huang [1]
- **Grupo de pesquisa:** Grupo Future Sketches, MIT Media Lab [7]
- **Finalidade:** Programação criativa para gráficos visuais e som [1]
- **Primeiro lançamento binário:** v0.0.1 (11 de agosto de 2025) [3]
- **Último lançamento:** v0.0.4 (5 de outubro de 2026) (em 2026-12-30) [3]
- **Extensão de arquivo:** .dh [2]
- **Modos de execução:** Interpretado (Dither VM) e compilado (C, JavaScript) [2]
- **Suporte a GPU:** Compila código Dither diretamente para shaders [2]
- **Plataformas:** Windows, macOS, Linux e navegadores web [2]
- **Ferramentas de navegador:** Editor de texto online e editor baseado em blocos [1]
- **Licença do repositório:** Nenhuma listada no GitHub (em 2026-12-30) [2]

## O que é Dither

Dither é uma linguagem de programação criada para programação criativa (creative coding), o que significa construir arte visual, gráficos interativos e som por meio de código.[1][2] Lingdong Huang desenvolve a linguagem como estudante do primeiro ano de mestrado no grupo Future Sketches do MIT Media Lab.[1][7] Huang concluiu o bacharelado em ciência da computação e arte pela Universidade Carnegie Mellon (Carnegie Mellon University) em 2019.[7]

O grupo Future Sketches estuda o software como material para arte e design e cria ferramentas voltadas à programação criativa.[8] De acordo com o site oficial de Dither, os programadores podem executar o código imediatamente sem uma etapa de compilação (build), ou converter o código finalizado para C ou JavaScript.[1][2] Os programadores também podem escrever sombreadores (shaders), que são pequenos programas executados em uma placa gráfica (GPU), na mesma linguagem.[1][2]

O site oficial afirma que a sintaxe é familiar para pessoas acostumadas com linguagens semelhantes a C.[1] A página apresenta Dither com o exemplo de saída de uma linha `io.println("hello world from dither!")`.[1]

## Recursos de Dither

A documentação de Dither lista cinco escolhas principais de design da linguagem feitas por seu criador.[1][2]

- **Opção entre interpretado ou compilado:** Os programadores podem executar o código diretamente em modo interpretado durante a edição e depois traduzi-lo para C ou JavaScript quando estiver concluído.[2]
- **Inferência de tipos:** Dither detecta automaticamente o tipo de dados de cada variável, de modo que os programadores não precisam escrever rótulos de tipo em todas as variáveis.[1][2]
- **Matemática de vetores e matrizes integrada:** Operações com vetores e matrizes (grades numéricas usadas para posições 2D e 3D) estão integradas diretamente na sintaxe.[1][2]
- **Bibliotecas de pixels e som:** As bibliotecas padrão concentram-se em exibir pixels na tela e enviar áudio para alto-falantes.[1][2]
- **Editores no navegador:** O site oficial oferece um editor de código online e um editor no estilo Scratch, no qual os usuários arrastam e conectam blocos.[1]

Internamente, Dither primeiro converte o código-fonte em uma representação intermediária de nível mais baixo.[2] Em seguida, traduz esse código intermediário para C ou JavaScript, ou o executa diretamente dentro da máquina virtual Dither (um programa que executa o código passo a passo).[2]

## Como executar Dither

Os usuários podem experimentar Dither sem instalar nenhum software abrindo o editor de código online ou o editor de blocos no site oficial.[1][2] Para uso local, o criador distribui ferramentas de linha de comando para macOS, Windows e Linux, além de um aplicativo desktop para macOS chamado `DitherIDE`.[3]

A tabela abaixo lista as quatro principais opções de linha de comando documentadas no repositório de Dither.[2]

| Comando | O que faz |
| --- | --- |
| `dither -x file.dh` | Executa diretamente em modo interpretado na máquina virtual Dither |
| `dither -xvt c file.dh` | Traduz para C e executa (requer um compilador C como GCC, Clang ou MSVC) |
| `dither -xvt html file.dh` | Traduz para JavaScript e inicia um servidor local para execução em um navegador web |
| `dither -i` | Abre um terminal interativo (shell) para inserir código uma linha por vez |

Compilar Dither a partir do código-fonte requer um compilador C/C++ (GCC, Clang ou MSVC) e o Node.js na versão 18 ou superior, segundo o guia de desenvolvimento do repositório.[4] A execução local de aplicativos gráficos a partir do código-fonte também exige a compilação de um sistema de janelas da plataforma (windowing backend), como Cocoa no macOS ou X11/GLX no Linux.[4]

## Gráficos e som em Dither

Dither mapeia recursos de hardware como gráficos e áudio para as interfaces de programação nativas de cada sistema operacional, mantendo uma única interface consistente na linguagem.[2] O site oficial demonstra quatro módulos criativos principais: desenho 2D (`std/drw`), saída direta de áudio (`std/snd`), renderização 3D acelerada por GPU (`std/rdr`) e sombreadores de fragmentos de GPU (fragment shaders, `std/frag`).[1] O site observa que seu módulo de desenho 2D utiliza comandos semelhantes ao Processing, outra ferramenta criada para programação visual.[1]

O repositório de Dither inclui arquivos `.dh` de exemplo em sua pasta `examples`, abrangendo desenho interativo (`mousepaint.dh`), som (`piano.dh`), iluminação (`light2d.dh`) e pontilhamento digital (dithering, `odither.dh`).[5] O criador Lingdong Huang também mantém um repositório separado no GitHub chamado `dither-sketches`, contendo cenas 3D, jogos e paisagens generativas escritos em Dither.[2][6]

## Estado de desenvolvimento e lançamentos de Dither

Lingdong Huang informa no topo do arquivo README de Dither que a linguagem está em desenvolvimento ativo e que alguns componentes ainda não estão funcionando completamente.[2] A página de lançamentos no GitHub registra quatro versões binárias entre agosto de 2025 e outubro de 2026.[3]

- **v0.0.1 (11 de agosto de 2025):** Primeiro lançamento experimental de linha de comando para macOS, Windows e Linux.[3]
- **v0.0.2 (13 de novembro de 2025):** Adicionou o terminal interativo `-i`, renomeou bibliotecas padrão e expandiu macros.[3]
- **v0.0.3 (3 de abril de 2026):** Introduziu um pacote experimental de 8 MB contendo um IDE desktop para macOS e ferramentas de linha de comando.[3]
- **v0.0.4 (5 de outubro de 2026):** Último lançamento binário até 30 de dezembro de 2026, fornecendo ferramentas CLI para macOS, Windows e Linux e o `DitherIDE` para macOS.[3]

Até 30 de dezembro de 2026, o repositório de Dither no GitHub não lista nenhuma licença de software.[2]

## Perguntas frequentes

### O que é Dither?

Dither é uma linguagem de programação voltada para programação criativa, permitindo que os usuários escrevam programas que desenham imagens e produzem som. Ela suporta a execução direta de código em modo interpretado, a compilação para C ou JavaScript e a compilação de código em shaders de GPU. [1][2]

### Quem criou Dither?

Lingdong Huang criou Dither como estudante do primeiro ano de mestrado no grupo Future Sketches do MIT Media Lab. Huang formou-se pela Universidade Carnegie Mellon (Carnegie Mellon University) em 2019 em ciência da computação e arte. [1][7][8]

### Como posso testar Dither sem instalar?

Qualquer pessoa pode testar Dither em um navegador web usando o Editor Online (Online Editor) ou o Editor de Blocos (Blocks Editor) no estilo Scratch no site oficial de Dither. Os usuários podem editar programas de exemplo e executá-los diretamente na página sem baixar arquivos. [1][2]

### Dither pode ser executada na GPU?

Sim, Dither compila o código escrito na linguagem diretamente em sombreadores (shaders), que são pequenos programas executados em uma placa gráfica (GPU). O site oficial também demonstra renderização 3D acelerada por GPU juntamente com sombreadores de fragmentos (fragment shaders). [1][2]

### Quais sistemas são compatíveis com Dither?

Dither e suas bibliotecas padrão funcionam em Windows, macOS, Linux e navegadores web. O lançamento v0.0.4 de 5 de outubro de 2026 fornece binários de linha de comando para Windows, macOS e Linux, além do aplicativo desktop DitherIDE para macOS. [2][3]

### Dither está concluída?

Não, o desenvolvedor afirma na página do GitHub do projeto que Dither está em desenvolvimento ativo e ainda possui componentes que não funcionam totalmente. Em 30 de dezembro de 2026, a versão mais recente é a v0.0.4, de 5 de outubro de 2026. [2][3]

## Frases citáveis

- Dither é uma linguagem de programação voltada à programação criativa desenvolvida por Lingdong Huang no grupo Future Sketches do MIT Media Lab. [1][7]
- Dither traduz o código-fonte em uma forma intermediária que pode ser executada diretamente na máquina virtual Dither ou compilada para C ou JavaScript. [2]
- Dither compila código Dither diretamente em sombreadores (shaders) de placa gráfica e funciona com suas bibliotecas padrão em Windows, macOS, Linux e navegadores web. [1][2]
- Dither inclui inferência automática de tipos, operações integradas de vetores e matrizes, bibliotecas de pixels e áudio, além de editores de texto e de blocos baseados em navegador. [1][2]
- O primeiro lançamento binário de Dither, v0.0.1, foi publicado em 11 de agosto de 2025, e o lançamento mais recente, v0.0.4, saiu em 5 de outubro de 2026. [3]
- Compilar Dither a partir do código-fonte requer um compilador C/C++ (GCC, Clang ou MSVC) e o Node.js v18 ou superior. [4]
- O desenvolvedor de Dither afirma que a linguagem está em desenvolvimento ativo com componentes incompletos, e o repositório no GitHub não lista nenhuma licença até 30 de dezembro de 2026. [2]

## Linha do tempo

- 2025-08-11: Lingdong Huang publica a v0.0.1, o primeiro lançamento binário experimental de linha de comando de Dither. [3]
- 2025-11-13: Dither v0.0.2 adiciona o terminal interativo -i e bibliotecas padrão atualizadas. [3]
- 2026-04-03: Dither v0.0.3 introduz um pacote experimental com IDE desktop para macOS e CLI. [3]
- 2026-10-05: Dither v0.0.4 disponibiliza binários de linha de comando para macOS, Windows e Linux juntamente com o DitherIDE para macOS. [3]

## Fontes

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (verificado 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. publicado 2026-12-29. https://github.com/LingDong-/dither-lang (verificado 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. publicado 2026-10-05. https://github.com/LingDong-/dither-lang/releases (verificado 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (verificado 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (verificado 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (verificado 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (verificado 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (verificado 2026-12-30; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Dither (linguagem de programação)." Versão 93b377e4, 2026-12-30. https://mimirwiki.com/pt/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/pt/wiki/dither-lang](https://mimirwiki.com/pt/wiki/dither-lang)
