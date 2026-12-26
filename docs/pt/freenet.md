---
title: "Freenet (Freenet 1.0)"
subtitle: "Plataforma web peer-to-peer descentralizada baseada em Rust, lançada como v1.0.0 em 25 de dezembro de 2026, distinta do legado Hyphanet baseado em Java"
canonical_url: https://mimirwiki.com/pt/wiki/freenet
language: pt
page_class: entity
revision_sha256: 7307ccf0c55d71640f3928f70f5dbe85e0dfc496d6933504a6612060bf5c7227
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/freenet.md
  txt: https://mimirwiki.com/pt/wiki/freenet.txt
  json: https://mimirwiki.com/pt/wiki/freenet.json
  jsonld: https://mimirwiki.com/pt/wiki/freenet.jsonld
translations:
  en: https://mimirwiki.com/wiki/freenet
  ko: https://mimirwiki.com/ko/wiki/freenet
  ja: https://mimirwiki.com/ja/wiki/freenet
  zh: https://mimirwiki.com/zh/wiki/freenet
  es: https://mimirwiki.com/es/wiki/freenet
  de: https://mimirwiki.com/de/wiki/freenet
  fr: https://mimirwiki.com/fr/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  it: https://mimirwiki.com/it/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/pt/wiki/freenet](https://mimirwiki.com/pt/wiki/freenet)

# Freenet (Freenet 1.0)

> Lançado em 25 de dezembro de 2026 (freenet-core v1.0.0), o Freenet 1.0 permite que nós operados por usuários compartilhem largura de banda, armazenamento e poder computacional para hospedar aplicações acessíveis pelo navegador sem servidores centrais. Os aplicativos do ecossistema no lançamento incluem River (chat em grupo), Atlas (diretório com mais de 180 apps e publicações), Delta, freenet-git, Fora, Freebird e FreeHole. Diferente do Hyphanet (o Freenet original), a nova arquitetura em Rust não garante forte anonimato em nível de rede. Gateways web como river.freenet.org e atlas.freenet.org alertam que as chaves ficam criptografadas no servidor do gateway, enquanto a privacidade total exige instalar um nó local do Freenet. Auditorias de segurança independentes e benchmarks em larga escala seguem não confirmados.

O Freenet (v1.0.0, repositório principal freenet/freenet-core) é uma plataforma peer-to-peer descentralizada, baseada em Rust e licenciada sob AGPL, lançada em 25 de dezembro de 2026 por Ian Clarke como uma alternativa sem servidores à World Wide Web para aplicações em tempo real. Ele substitui o antigo codinome Locutus e é separado do armazenamento de dados anônimo original de 1999 baseado em Java, que continua de forma independente sob o nome Hyphanet.

**Também conhecido como:** Freenet 1.0, freenet-core, Locutus

## Fatos principais

- **Última Versão:** v1.0.0 (25 de dezembro de 2026, fim da fase alfa) [6]
- **Linguagem e Licença:** Rust / AGPLv3 (aplicativos no Freenet não precisam usar AGPL) [1]
- **Tração no GitHub:** 3.229 estrelas, 205 forks, 44 observadores (em 26 de dez. de 2026) (em 2026-12-26) [5]
- **Aplicativos Principais:** River, Atlas (>180 listados), Delta, freenet-git [3]
- **Divisão do Projeto Legado:** O Freenet original em Java de 1999 foi renomeado para Hyphanet em 2023 [10]
- **Plataformas:** Windows, macOS, Linux, Docker, Nix (ainda sem app móvel) [6]

## Dados básicos

- **Fundador:** Ian Clarke (Freenet Project Inc., organização sem fins lucrativos 501(c)(3)) [3]
- **Repositório Principal:** github.com/freenet/freenet-core [5]
- **Codinome Anterior:** Locutus (até 2023) [1]
- **Licença Principal:** GNU Affero General Public License (AGPLv3) [1]
- **Lançamento da v1.0.0:** 25 de dezembro de 2026 (15:58 UTC) [6]
- **Contraparte Legada:** Hyphanet (Freenet original baseado em Java) [10]
- **Clientes Suportados:** Navegador web ou aplicativos nativos via API do Freenet [3]
- **Suporte Móvel:** Nenhum até o momento (na v1.0.0) [6]

## Lançamento do Freenet 1.0 e arquitetura peer-to-peer sem servidores

Em **25 de dezembro de 2026**, o fundador Ian Clarke anunciou o lançamento do **Freenet 1.0** (`freenet/freenet-core` `v1.0.0`, encerrando o estágio alfa após um ano de testes em rede ativa).[3][6] Reconstruído em **Rust** sob a licença **AGPLv3** (`freenet-core` contava com **3.229 estrelas**, **205 forks** e **44 observadores** em 26 de dezembro de 2026, ao lado de `freenet/web` com 369 estrelas), o Freenet atua como uma camada descentralizada de computação e aplicações, em vez de um armazenamento de arquivos estáticos.[1][2][5][7]

Cada usuário que executa um nó contribui com uma pequena parcela de largura de banda, armazenamento e poder de processamento para que as aplicações permaneçam distribuídas entre os pares, sem que nenhum servidor central ou operador seja seu proprietário.[3] Os usuários acessam os aplicativos por meio de navegadores web padrão ou clientes nativos que chamam a API do Freenet, e a versão `1.0` assume o compromisso de **retrocompatibilidade** para interfaces de contrato e delegação já implantadas.[3] O lançamento `v1.0.0` inclui instaladores de desktop para **Windows (`freenet.exe`), macOS (`Freenet.dmg`) e Linux**, além de guias para Docker e Nix, observando que **ainda não há aplicativo móvel**.[6]

## Aplicações (River, Atlas, Delta, freenet-git) e limite de confiança dos gateways

O site oficial do Freenet e o anúncio de lançamento destacam aplicações peer-to-peer ativas que já operam na rede:[3][4]

- **River**: Chat em grupo descentralizado projetado para funcionar de modo semelhante ao Signal ou WhatsApp, sem um operador central.[3][4]
- **Atlas**: Diretório de descoberta na rede listando **mais de 180** aplicativos, blogs e publicações.[3]
- **Delta & freenet-git**: Destacados ao lado de aplicativos da comunidade, incluindo fóruns/imageboards (`Fora`), jogos (`FreeChess`, `VoxRedux`), tela colaborativa (`FreePlace`), transferência criptografada de arquivos (`FreeHole`), microblogging (`Freebird`) e busca (`clover-search`).[3][4]

Gateways web hospedados permitem que visitantes testem os aplicativos antes de instalar um nó, mas tanto **`atlas.freenet.org`** quanto **`river.freenet.org`** exibem avisos explícitos de que os dados e as chaves de acesso da conta são **"Armazenados criptografados neste servidor. Instale o Freenet para privacidade total."** (em inglês: *"Stored encrypted on this server. Install Freenet for full privacy."*, com o Atlas observando que quem controla o gateway pode ler a chave de acesso armazenada no servidor).[6][8][9]

## Distinção em relação ao Freenet legado (Hyphanet)

A cobertura independente de tecnologia (OpenNET) e o próprio site da equipe legada enfatizam que o **Freenet 1.0** e o **Hyphanet** são sistemas distintos e separados que compartilham uma linhagem histórica.[1][10]

| Dimensão | Hyphanet (Freenet original, 1999) | Freenet 1.0 (antigo codinome Locutus) |
| --- | --- | --- |
| Linguagem | Java [1] | Rust (`freenet-core`, AGPLv3) [1][2] |
| Foco principal | Armazenamento anônimo de dados resistente à censura e sites estáticos (Opennet / amigo-a-amigo) [1][10] | Aplicações web descentralizadas em tempo real e computação [1][3] |
| Transição de nome | Renomeado para Hyphanet em 2023 [10] | Assumiu o nome Freenet a partir do Locutus em 2023 [1][10] |
| Modelo de anonimato | Fortes proteções de privacidade/anonimato [10] | **Não** garante forte anonimato em nível de rede [1] |

## Status experimental, auditorias de segurança e benchmarks não confirmados

Tanto a publicação no blog de 25 de dezembro quanto as notas de lançamento da `v1.0.0` alertam explicitamente que a versão `1.0` marca o fim da fase alfa, e não um software finalizado: o Freenet **"ainda tem bugs"** (*"still has bugs"*), permanece **"experimental"** em muitos aspectos e precisa de uso mais amplo no mundo real para expor problemas de roteamento e sincronização.[3][6] Até 26 de dezembro de 2026, a conclusão de uma **auditoria de segurança independente por terceiros** e de **benchmarks em larga escala de desempenho ou latência de rede** permanece não confirmada.[3][6]

## Perguntas frequentes

### Como o Freenet 1.0 difere do Freenet mais antigo (agora Hyphanet)?

São bases de código e arquiteturas separadas. O armazenamento de dados anônimo original de 1999 baseado em Java foi renomeado para Hyphanet em 2023, enquanto o Freenet 1.0 (anteriormente sob o codinome Locutus) é uma reescrita em Rust construída para aplicações web descentralizadas em tempo real que não garante forte anonimato em nível de rede. [1][10]

### Como aplicativos como o River funcionam sem servidores centrais?

Cada usuário que executa um nó do Freenet contribui com largura de banda, armazenamento e poder de processamento para que as aplicações operem entre os pares participantes, em vez de em servidores em nuvem de empresas. A versão 1.0 compromete-se com a retrocompatibilidade para interfaces de contrato e delegação já implantadas. [3]

### Qual é a diferença de privacidade entre os gateways web e a instalação de um nó local do Freenet?

Gateways hospedados como river.freenet.org e atlas.freenet.org armazenam sua chave de acesso criptografada no servidor do gateway, de modo que o operador do gateway controla esse limite de segurança. Instalar o Freenet localmente é necessário para obter privacidade peer-to-peer completa. [6][8][9]

### O que são River, Atlas, Delta e freenet-git?

São aplicativos e componentes principais do ecossistema Freenet: River é um chat em grupo descentralizado, Atlas é um diretório na rede que lista mais de 180 aplicativos e publicações, e Delta e freenet-git são listados ao lado de aplicativos comunitários como Fora, Freebird e FreeHole. [3][4]

### O Freenet 1.0 está consolidado para produção e disponível para dispositivos móveis?

Não. O lançamento v1.0.0 encerra a fase alfa para Windows, macOS, Linux, Docker e Nix, mas ainda não há aplicativo móvel, Ian Clarke descreve a plataforma como ainda experimental e sujeita a bugs, e auditorias de segurança independentes e benchmarks em larga escala permanecem não confirmados. [3][6]

## Frases citáveis

- O Freenet 1.0 (freenet/freenet-core v1.0.0) foi lançado em 25 de dezembro de 2026 como uma plataforma peer-to-peer descentralizada baseada em Rust e licenciada sob AGPLv3 para aplicativos em tempo real sem servidores. [1][2][3][6]
- O Freenet 1.0 (anteriormente sob o codinome Locutus) é separado do Freenet original de 1999 baseado em Java, que continua como Hyphanet; o Freenet 1.0 não garante anonimato em nível de rede. [1][10]
- As aplicações do ecossistema listadas no lançamento incluem River (chat em grupo), Atlas (diretório com mais de 180 aplicativos/publicações), Delta e freenet-git, acessados via navegador ou clientes nativos da API. [3][4]
- Os gateways hospedados river.freenet.org e atlas.freenet.org alertam que as chaves de conta são armazenadas criptografadas no servidor do gateway e orientam os usuários a instalar o Freenet localmente para privacidade total. [6][8][9]
- Em 26 de dezembro de 2026, o Freenet 1.0 não oferece aplicativo móvel, continua descrito por seu fundador como experimental e com bugs, e carece de auditorias de segurança independentes confirmadas ou benchmarks de desempenho em larga escala. [3][6]

## Linha do tempo

- 1999: O projeto Freenet original é lançado como um armazenamento de dados anônimo e descentralizado. [1][10]
- 2023: A equipe original do Freenet em Java renomeia sua rede para Hyphanet, enquanto a nova reescrita em Rust (codinome Locutus) adota o nome Freenet. [1][10]
- 2026-12-25: Ian Clarke lança o Freenet 1.0 (freenet/freenet-core v1.0.0), encerrando a fase alfa e comprometendo-se com a retrocompatibilidade de contratos. [3][6]
- 2026-12-26: OpenNET e XERJ cobrem o lançamento do Freenet 1.0; o repositório freenet-core atinge 3.229 estrelas no GitHub. [1][2][5]

## Fontes

1. Freenet 1.0 release news. OpenNET. publicado 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (verificado 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. publicado 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (verificado 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. publicado 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (verificado 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (verificado 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (verificado 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. publicado 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (verificado 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (verificado 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (verificado 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (verificado 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (verificado 2026-12-26; tier 3: official site)

## Citar esta página

Mimirwiki. "Freenet (Freenet 1.0)." Versão 7307ccf0, 2026-12-26. https://mimirwiki.com/pt/wiki/freenet
---

Canonical page: [https://mimirwiki.com/pt/wiki/freenet](https://mimirwiki.com/pt/wiki/freenet)
