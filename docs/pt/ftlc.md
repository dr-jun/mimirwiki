---
title: "FTLC (Faster Than Light Compiler)"
subtitle: "Compilador C23 e C++23 de processo único lançado pela Rysana, Inc. em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/ftlc
language: pt
page_class: entity
revision_sha256: a792bc0c7e340a7d5edb9a8ef18e7214904d38c4b0b17f3a8cdd7a8fb4d228ea
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/ftlc.md
  txt: https://mimirwiki.com/pt/wiki/ftlc.txt
  json: https://mimirwiki.com/pt/wiki/ftlc.json
  jsonld: https://mimirwiki.com/pt/wiki/ftlc.jsonld
translations:
  en: https://mimirwiki.com/wiki/ftlc
  ko: https://mimirwiki.com/ko/wiki/ftlc
  ja: https://mimirwiki.com/ja/wiki/ftlc
  zh: https://mimirwiki.com/zh/wiki/ftlc
  es: https://mimirwiki.com/es/wiki/ftlc
  de: https://mimirwiki.com/de/wiki/ftlc
  fr: https://mimirwiki.com/fr/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  it: https://mimirwiki.com/it/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/pt/wiki/ftlc](https://mimirwiki.com/pt/wiki/ftlc)

# FTLC (Faster Than Light Compiler)

> O FTLC (Faster Than Light Compiler) é um compilador C23 e C++23 gratuito, sob licença MIT, da Rysana, Inc., que transforma código-fonte em um executável estático em um único processo, lendo cabeçalhos uma vez e omitindo etapas separadas de montagem e vinculação. A Rysana relata compilações 405x mais rápidas que o GCC 16 com `-O3` em média (média geométrica) em projetos selecionados por ela, enquanto Daniel Lemire, professor de ciência da computação que o testou de forma independente, mediu compilações 41x mais rápidas que o GCC em um núcleo e código gerado 8% mais lento em média em 13 bibliotecas. Apenas Linux x86-64 é estável até 2026-12-27, e não há suporte para vinculação de bibliotecas pré-compiladas nem para AddressSanitizer.

O FTLC (Faster Than Light Compiler) é um compilador C23 e C++23 de código aberto publicado pela Rysana, Inc. sob a licença MIT com uma exceção de tempo de execução. Ele compila todos os arquivos de código-fonte juntos em um único comando, lê cada cabeçalho uma única vez, inclui suas próprias bibliotecas padrão de C e C++ e emite um executável estático dentro de um único processo, sem montador ou vinculador separados. O primeiro lançamento público, 0.4.22, surgiu em 2026-12-25, seguido pela versão 0.4.28 em 2026-12-27. Até 2026-12-27, apenas a plataforma Linux x86-64 é marcada como estável, enquanto outros quatro alvos permanecem experimentais.

**Também conhecido como:** FTLC, Faster Than Light Compiler

## Fatos principais

- **Desenvolvedor:** Rysana, Inc. [10]
- **Primeiro e último lançamentos:** 0.4.22 (2026-12-25); 0.4.28 (2026-12-27) (em 2026-12-27) [5]
- **Licença:** MIT com exceção de tempo de execução (partes matemáticas sob Apache-2.0 WITH LLVM-exception) [10]
- **Plataforma estável:** Apenas Linux x86-64 (outros 4 alvos experimentais) (em 2026-12-27) [4]
- **Teste externo de compilação (Lemire, 13 bibliotecas):** 4,1 s vs 169 s no GCC 16.2 (1 núcleo, 41x) [7]

## Dados básicos

- **Nome completo:** Faster Than Light Compiler (FTLC) [1]
- **Entidade jurídica:** Rysana, Inc. [10]
- **Repositório:** github.com/rysana-os/ftlc [2]
- **Primeiro lançamento público:** 0.4.22 (2026-12-25) [5]
- **Último lançamento:** 0.4.28 (2026-12-27) (em 2026-12-27) [5]
- **Linguagens:** C23 (gnu23 por padrão) e C++23 [3]
- **Otimização padrão:** -O3 (base Haswell em x86-64) [11]
- **Licença:** MIT com exceção de tempo de execução [10]
- **Alvo estável:** Linux x86-64 (em 2026-12-27) [4]
- **Alvos experimentais:** Linux arm64, macOS (Apple silicon), Windows (x64), WebAssembly (WASI) (em 2026-12-27) [4]

## Arquitetura, desenvolvedor e licença do FTLC

O FTLC é publicado pela Rysana, Inc. por meio de seu repositório no GitHub `rysana-os/ftlc`, com sua primeira tag pública (`0.4.22`) datada de 2026-12-25 e a versão `0.4.28` publicada em 2026-12-27.[2][5][10] Sua documentação inclui um guia para agentes de programação com IA, e o compilador aceita a sintaxe de opções do GCC (`CC=ftlc`, `CXX=ftlc`) e pode exibir erros em formato JSON com `--diagnostics-format=json`.[6]

Cadeias de ferramentas convencionais de C e C++ reanalisam cabeçalhos para cada unidade de tradução e passam arquivos intermediários por executáveis separados de pré-processador, compilador, montador e vinculador.[1] O FTLC compila todos os arquivos de código-fonte juntos em uma única invocação, lê cada cabeçalho uma vez, empacota suas próprias bibliotecas de C e C++ e grava o código de máquina diretamente como um executável estático no Linux (ou vinculado exclusivamente às bibliotecas do sistema no macOS e no Windows).[1][3] Embora a página do produto da Rysana descreva o pipeline como não utilizando "nenhum arquivo objeto", o professor da Universidade de Quebec (University of Quebec) Daniel Lemire observou que passar a opção `-c` grava o código-fonte dentro de arquivos `.o`, de modo que a geração de código de máquina ainda aguarda até o momento da vinculação.[1][7] A otimização padrão é `-O3`, e programas compilados para x86-64 têm como alvo processadores Haswell (2013) ou mais recentes, a menos que outro valor de `-march` seja especificado.[11]

O FTLC é distribuído sob a licença MIT com uma exceção de tempo de execução que estabelece que os programas compilados não carregam nenhum aviso ou condição da licença do FTLC.[10] Funções matemáticas selecionadas no tempo de execução derivam da LLVM libc e das Arm Optimized Routines sob a licença `Apache-2.0 WITH LLVM-exception`, que da mesma forma isenta a saída compilada de carregar avisos de atribuição.[10]

## Comparação de medições de compilação e execução do FTLC

Os números de velocidade publicados para o FTLC variam amplamente conforme o código compilado, a versão do FTLC, o processador e o número de threads atribuídos aos outros compiladores.[1][7][8] A Rysana relata médias geométricas em seus próprios projetos selecionados e mostra o RocksDB compilando em 1,98 segundo contra o GCC 16 e o Clang 23 em thread única.[1] Os avaliadores independentes Daniel Lemire (Universidade de Quebec) e Sean Pedersen realizaram avaliações separadas em 2026-12-26 usando as versões 0.4.24 e 0.4.22, respectivamente.[7][8]

| Fonte | Versão e flags do FTLC | Compilador comparado e CPU | Configuração de threads | Resultado do tempo de compilação | Velocidade do código gerado |
| --- | --- | --- | --- | --- | --- |
| Página do produto da Rysana[1] | Versão não informada, `-O3` | GCC 16 (`-O3`), Clang 23 (RocksDB); CPU não informada | GCC e Clang com 1 thread (RocksDB); média geométrica do conjunto de projetos | 405x mais rápido vs GCC 16 (média geom.); RocksDB: 1,98 s vs GCC 19 min 7 s, Clang 15 min 57 s | 1,21x mais rápido vs GCC 16; binários 1,74x menores (média geom.) |
| Daniel Lemire[7] | `0.4.24`, `-O3 -march=native` | GCC 16.2 (`-O3 -march=native`); Intel Xeon Gold 6548N (Linux) | 1 núcleo (13 bibliotecas no total); também testado com todos os núcleos | 1 núcleo: 4,1 s vs 169 s (41x; por biblioteca 15x a 72x); todos os núcleos: 2,4 s vs 75 s | Média de 8% mais lento vs GCC 16.2; bug no CRoaring ~20x mais lento |
| Sean Pedersen[8] | `0.4.22`, `-O3 -march=haswell` | GCC 16.2, Clang 23.1; contêiner em notebook Intel i7-8550U | GCC e Clang com 1 thread (5 programas) | SQLite: 1,0 s vs GCC 68 s, Clang 23 s; faixa de 23x a 128x vs GCC, 13x a 58x vs Clang | Misto, amplamente semelhante (ex.: manipulação de strings em Lua 144 ms vs 208 ms; LZ4 412 vs 406 MB/s) |

Lemire também verificou o GCC 16.2 com a otimização desativada (`-O0`) nas mesmas 13 bibliotecas, onde o GCC levou 78 segundos, enquanto o FTLC totalmente otimizado permaneceu 19 vezes mais rápido.[7] Ele concluiu: "Eu não distribuiria software compilado com o FTLC hoje" e classificou um compilador que compila 40 vezes mais rápido que o GCC com código apenas 8% mais lento em média como "impressionante".[7] O site de notícias MACCUS comparou ambos os testes externos com os números da Rysana em 2026-12-27.[9]

## Suporte a plataformas e arquiteturas do FTLC

Embora o destaque de marketing da Rysana mencione x86-64, arm64 e WebAssembly em Linux, macOS e Windows, o arquivo `docs/targets.md` do repositório atribui diferentes níveis de estabilidade a cada plataforma.[1][4] Cada alvo é distribuído como seu próprio binário de compilador, sem nenhuma flag `-target` para compilação cruzada.[4] A documentação define "experimental" como aprovado na própria suíte de testes do FTLC, mas com uso limitado no mundo real.[4]

| Plataforma-alvo | Status (em 2026-12-27) | Método de distribuição |
| --- | --- | --- |
| Linux x86-64 | Estável | Binário lançado[4] |
| Linux arm64 | Experimental | Binário lançado[4] |
| macOS (Apple silicon) | Experimental | Binário lançado[4] |
| Windows (x64) | Experimental | Binário lançado[4] |
| WebAssembly (WASI) | Experimental | Compilado a partir de `src/`[4] |

## Recursos não suportados, compatibilidade e bugs do FTLC

O FTLC documenta omissões deliberadas em relação ao GCC e ao Clang em `docs/differences.md`.[3] Bibliotecas pré-compiladas `.o`, `.a` e `.so` não podem ser vinculadas (portanto, flags de dependência como `-lz` ou `-lssl` falham, a menos que os arquivos de código-fonte das dependências sejam passados na linha de comando), e bibliotecas compartilhadas não são suportadas (`dlopen` retorna nulo).[3][6] OpenMP, cobertura de código (`--coverage`) e sanitizadores além de `-fsanitize=undefined` (o que significa ausência de AddressSanitizer) estão ausentes.[3] Lacunas na linguagem e na biblioteca padrão incluem `std::wregex` (erro de compilação), módulos do C++20 além de `import std;` e `import std.compat;`, funções de Bessel, `iconv`, gramáticas de expressões regulares POSIX (lançando exceção em tempo de execução), resolução de DNS via `getaddrinfo` no Linux (apenas endereços numéricos, `localhost` e `/etc/hosts`) e executáveis sem randomização PIE no Linux e no Windows.[3]

Nos testes de Daniel Lemire em 2026-12-26, cinco de suas bibliotecas compilaram sem nenhuma alteração: `EWAHBoolArray`, `fast_double_parser`, `fastmod`, `streamvbyte` e `xor_singleheader`; as demais precisaram de um pequeno script adaptador ou de algumas linhas editadas.[7] As contagens de aprovação nas suítes de testes relatadas por Lemire foram `fast_float` 19 de 19, `ada` 386 de 462, `simdutf` 93 de 96, `simdjson` 156 de 180 e `CRoaring` 15 de 27.[7] A maioria dos testes ausentes ocorreu porque o FTLC se recusou a compilar os programas de teste correspondentes (por exemplo, dois programas `ada` não compilados responderam por 76 testes).[7] Um teste do `simdjson` que simulava falha de alocação de memória compilou e retornou um resultado incorreto, enquanto dois testes que verificavam a rejeição de código inválido falharam.[7] Separadamente, um benchmark de tamanho de interseção do `CRoaring` rodou cerca de 20 vezes mais devagar no FTLC (33 ms contra 1,6 ms no GCC 16.2) por causa de um bug na forma como o FTLC codifica instruções de 128 bits.[7] Lemire escreveu um patch experimental para isso, o que levou o `CRoaring` como um todo de 20% mais lento que o GCC para 4% mais rápido.[7]

## Perguntas frequentes

### Por que o FTLC compila mais rápido que o GCC ou o Clang?

O FTLC compila todos os arquivos de código-fonte juntos em um comando dentro de um único processo, lê cada arquivo de cabeçalho apenas uma vez e omite etapas separadas de montador e vinculador. Isso evita analisar repetidamente cabeçalhos compartilhados e gravar arquivos objeto intermediários. [1][3]

### Sob quais condições o número de velocidade de compilação de 405x do FTLC foi obtido?

A página do produto da Rysana apresenta 405x como uma média geométrica sobre seu próprio conjunto de projetos, em comparação com o GCC 16 em `-O3`, e não informa o processador nem a versão do FTLC. Seu exemplo com o RocksDB (1,98 segundo no FTLC, 19 minutos e 7 segundos no GCC 16, 15 minutos e 57 segundos no Clang 23) executou o GCC e o Clang em uma única thread. No teste independente de núcleo único de Daniel Lemire em 13 bibliotecas, o ganho sobre o GCC foi de 41x. [1][7]

### O FTLC está pronto para software em produção?

Daniel Lemire, que testou a versão 0.4.24 em 2026-12-26, escreveu: "Eu não distribuiria software compilado com o FTLC hoje." O FTLC se recusou a compilar alguns de seus programas de teste, um teste do `simdjson` forneceu uma resposta incorreta e uma operação do `CRoaring` rodou cerca de 20 vezes mais devagar por causa de um bug. Até 2026-12-27, apenas o Linux x86-64 é rotulado como estável, e AddressSanitizer e bibliotecas compartilhadas não são suportados. [3][4][7]

### Quais sistemas operacionais e CPUs o FTLC suporta?

Até 2026-12-27, o Linux x86-64 é o único alvo estável. Linux arm64, macOS em Apple silicon, Windows (x64) e WebAssembly (WASI, compilado a partir do código-fonte) são rotulados como experimentais, o que significa que passam nos próprios testes do FTLC, mas têm uso limitado no mundo real. Cada alvo utiliza seu próprio binário, sem flag `-target`. [4]

### O uso do FTLC é gratuito?

Sim. O FTLC é lançado sob a licença MIT pela Rysana, Inc. com uma exceção de tempo de execução para que os programas compilados não carreguem nenhum aviso ou condição de licença. O código matemático incorporado da LLVM libc e das Arm Optimized Routines utiliza `Apache-2.0 WITH LLVM-exception`, que traz a mesma isenção para a saída compilada. [10]

### O FTLC pode vincular bibliotecas pré-compiladas?

Não. O FTLC vincula apenas código que ele mesmo compila, de modo que arquivos pré-compilados `.o`, `.a` e `.so` e flags como `-lz` ou `-lssl` produzem erros. As bibliotecas de dependência devem ser compiladas a partir do código-fonte junto com o programa. [3][6]

## Frases citáveis

- O primeiro lançamento público do FTLC, 0.4.22, foi publicado em 2026-12-25, e a versão 0.4.28 surgiu em 2026-12-27. [5]
- O FTLC é licenciado sob a licença MIT pela Rysana, Inc. com uma exceção de tempo de execução que isenta executáveis compilados de requisitos de aviso. [10]
- Até 2026-12-27, o Linux x86-64 é o único alvo estável do FTLC, enquanto Linux arm64, macOS em Apple silicon, Windows x64 e WebAssembly WASI são experimentais. [4]
- A Rysana relata uma compilação 405x mais rápida em média geométrica e execução 1,21x mais rápida em comparação com o GCC 16 `-O3`, além de uma compilação do RocksDB em 1,98 segundo contra o GCC 16 em thread única (19 min 7 s). [1]
- Daniel Lemire mediu o FTLC 0.4.24 em 4,1 segundos contra 169 segundos do GCC 16.2 (41x) em um núcleo Intel Xeon Gold 6548N em 13 bibliotecas, com código gerado 8% mais lento em média. [7]
- Sean Pedersen mediu o FTLC 0.4.22 compilando o SQLite em 1,0 segundo contra 68 segundos do GCC 16.2 em thread única e 23 segundos do Clang 23.1 em thread única em um notebook i7-8550U. [8]
- O FTLC não pode vincular arquivos pré-compilados `.o`, `.a` ou `.so` e carece de OpenMP, AddressSanitizer, `std::wregex`, geração de bibliotecas compartilhadas e resolução de DNS no Linux. [3]
- Cinco das bibliotecas de Daniel Lemire compilaram com o FTLC 0.4.24 sem nenhuma alteração; as demais precisaram de um script adaptador ou de pequenas edições. [7]

## Linha do tempo

- 2026-12-25: A Rysana, Inc. publica o FTLC 0.4.22, o primeiro lançamento público no GitHub. [5]
- 2026-12-26: O FTLC 0.4.24 é lançado; Daniel Lemire e Sean Pedersen publicam benchmarks independentes do compilador. [5][7][8]
- 2026-12-27: O FTLC 0.4.28 é lançado no GitHub, e o MACCUS cobre os resultados dos benchmarks externos. [5][9]

## Fontes

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (verificado 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (verificado 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (verificado 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (verificado 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (verificado 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (verificado 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. publicado 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (verificado 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. publicado 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (verificado 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. publicado 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (verificado 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (verificado 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (verificado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "FTLC (Faster Than Light Compiler)." Versão a792bc0c, 2026-12-27. https://mimirwiki.com/pt/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/pt/wiki/ftlc](https://mimirwiki.com/pt/wiki/ftlc)
