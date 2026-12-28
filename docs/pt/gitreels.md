---
title: "GitReels"
subtitle: "Serviço web que transforma repositórios do GitHub em reels animados de 20 segundos"
canonical_url: https://mimirwiki.com/pt/wiki/gitreels
language: pt
page_class: entity
revision_sha256: 112dc6b913bf4773aa2a997f4fb61e10e02ad786e9c4fb11474a350240af8dd5
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gitreels.md
  txt: https://mimirwiki.com/pt/wiki/gitreels.txt
  json: https://mimirwiki.com/pt/wiki/gitreels.json
  jsonld: https://mimirwiki.com/pt/wiki/gitreels.jsonld
translations:
  en: https://mimirwiki.com/wiki/gitreels
  ko: https://mimirwiki.com/ko/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  zh: https://mimirwiki.com/zh/wiki/gitreels
  es: https://mimirwiki.com/es/wiki/gitreels
  de: https://mimirwiki.com/de/wiki/gitreels
  fr: https://mimirwiki.com/fr/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  it: https://mimirwiki.com/it/wiki/gitreels
  hi: https://mimirwiki.com/hi/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gitreels](https://mimirwiki.com/pt/wiki/gitreels)

# GitReels

> O GitReels (gitreels.com) transforma um projeto do GitHub em um vídeo animado de apresentação de 20 segundos. O Claude lê o README do projeto para criá-lo. Para usá-lo, substitua "hub" por "reels" no endereço do projeto: github.com/owner/repo torna-se gitreels.com/owner/repo. Se o projeto ainda não tiver um reel, inicie sessão com o GitHub para criar um. Os reels podem ser baixados em WebP ou MP4, e qualquer pessoa pode propor a adição de um reel a um README por meio de um pull request. A página inicial listava 546 novos reels em 28 de dezembro de 2026.

O GitReels (gitreels.com) é um serviço web que cria um vídeo animado de 20 segundos, chamado reel, para apresentar um projeto de software do GitHub. O [Claude](/wiki/claude) lê o arquivo README do projeto e mostra o que o projeto faz e por que ele é útil. O reel pode ser colocado no topo do README ou baixado como uma imagem WebP ou um vídeo MP4.

**Também conhecido como:** gitreels.com, Gerador de Reels de README GitReels

## Fatos principais

- **Site e regra de URL:** gitreels.com/owner/repo (substituir hub por reels) [1]
- **Duração e formatos do reel:** Reel de 20 segundos; downloads em WebP e MP4 [2]
- **Catálogo público (28/12/2026):** 546 novos reels na página inicial (em 2026-12-28) [1]
- **Tarifa de anúncio em texto:** US$ 29 por semana antes de impostos (pago via Polar) (em 2026-12-28) [6]
- **Visitantes informados:** 3.661 desde 10/12/2026 (número informado pelo site) (em 2026-12-28) [6]

## Dados básicos

- **Nome:** GitReels [1]
- **Tipo:** Serviço web [1]
- **Site:** https://gitreels.com/ [1]
- **Padrão de URL:** gitreels.com/owner/repo [1]
- **Leitor de IA:** Claude (lê o README do repositório) [1]
- **Formatos de saída:** Reel de 20 segundos, WebP, MP4, selos para README [2]
- **Idiomas da interface:** Inglês, coreano, chinês [1]
- **Login:** Conta do GitHub [3]
- **Anúncio patrocinado em texto:** US$ 29 por semana antes de impostos (até 6 anúncios rotativos) (em 2026-12-28) [6]
- **Ferramenta relacionada:** dr-jun/awesome-showreels (licença MIT) [4]

## O que é o GitReels

O GitReels (`gitreels.com`) é um serviço web que gera vídeos animados de apresentação de 20 segundos, chamados reels, para repositórios do GitHub.[1] O [Claude](https://mimirwiki.com/pt/wiki/claude) lê o arquivo README de cada repositório e produz um breve resumo em gráficos animados (motion graphics) mostrando o que o projeto faz e por que ele é relevante.[1]

O site oferece sua interface em inglês (`EN`), coreano (`한`) e chinês (`中`).[1] De acordo com seu arquivo `robots.txt`, o GitReels mantém as páginas de repositórios abertas para rastreadores automatizados e bloqueia apenas os caminhos `/api/`.[7]

## Como criar e baixar um reel no GitReels

O GitReels utiliza um fluxo de substituição de URL para criar ou abrir a página de reel de um repositório.[1][3]

1. Abra o endereço de um repositório do GitHub, como `github.com/owner/repo`, e altere `hub` para `reels` para que se torne `gitreels.com/owner/repo`.[1] 2. Se o repositório ainda não tiver um reel, inicie sessão com uma conta do GitHub para solicitar a geração.[3] Os proprietários de repositórios que iniciarem sessão também podem enviar um reel criado por eles mesmos.[2][3] 3. Depois de gerado, a página do reel mantém várias versões do reel de um repositório (por exemplo, de `v1` a `v4` em `dr-jun/awesome-showreels`).[2] 4. Baixe o reel finalizado no formato `WebP` (imagem animada) ou `MP4` (vídeo).[2]

## Adição do GitReels a um README e envio de pull requests

O GitReels fornece trechos de código copiáveis em `GitHub HTML` e `Markdown` projetados para ficar no topo do arquivo `README.md` de um repositório, juntamente com selos como "Made with GitReels" e "Reel of the Week".[2]

Mesmo que o visitante não seja o proprietário do repositório, o GitReels oferece um botão de um clique para sugerir a adição do reel como um pull request (uma proposta de edição no GitHub).[2] Essa proposta chega ao proprietário do repositório, que pode mesclá-la (merge) ou fechá-la.[2]

## Catálogo público, classificações e biblioteca pessoal do GitReels

Em 28 de dezembro de 2026, a página inicial do GitReels exibia 546 novos reels, classificáveis por Aleatório (Random), Mais recentes (Newest), Mais estrelas (Most stars), Mais assistidos (Most watched) e Nome (Name).[1]

O GitReels monitora os repositórios que inserem um reel dentro de seu README e os classifica por visualizações semanais e visualizações totais.[3][5] Todas as sextas-feiras, os 10 repositórios mais bem classificados recebem o selo "Reel of the Week".[3][5] Os visitantes também podem organizar reels salvos ou curtidos em pastas dentro da página `Library`; sem iniciar sessão, essa biblioteca permanece armazenada apenas no navegador atual, enquanto iniciar sessão com o GitHub a sincroniza entre dispositivos.[5]

## Publicidade no GitReels e ferramenta awesome-showreels

O GitReels vende anúncios rotativos em texto por US$ 29 por semana antes de impostos, processados via Polar, distribuídos em até seis espaços de patrocínio posicionados ao lado das páginas em telas largas e abaixo do README nas páginas de reels.[6] Em 28 de dezembro de 2026, a página de publicidade informou 3.661 visitantes desde 10 de dezembro de 2026 (um número declarado pelo próprio site).[6]

O link "How reels are made" do site aponta para o repositório do GitHub `dr-jun/awesome-showreels`.[1][4] Lançado sob a licença MIT, o `awesome-showreels` é uma habilidade de agente (agent skill) para Claude Code, Codex CLI e Gemini CLI que transforma um repositório, artigo científico ou ideia em um vídeo de demonstração (showreel) em MP4.[4]

## Perguntas frequentes

### O que é o GitReels?

O GitReels (gitreels.com) é um serviço web que cria vídeos animados de apresentação de 20 segundos (reels) para repositórios do GitHub usando o Claude para ler o README de cada repositório. Ele oferece interface em inglês, coreano e chinês. [1]

### Como faço um reel para o meu repositório do GitHub?

Substitua "hub" por "reels" no URL do repositório para que github.com/owner/repo se torne gitreels.com/owner/repo. Se ainda não existir um reel, inicie sessão com o GitHub para gerar um, ou envie um reel criado por você mesmo caso seja o proprietário do repositório. [1][2][3]

### Preciso iniciar sessão?

Navegar pelos reels existentes não exige login, e os reels salvos ou curtidos podem ser mantidos localmente no navegador. Iniciar sessão com o GitHub é necessário para gerar um reel para um repositório que ainda não tenha um, enviar seu próprio reel, mandar sugestões via pull request ou sincronizar sua biblioteca entre dispositivos. [2][3][5]

### Posso baixar o reel como vídeo?

Sim. As páginas de reels oferecem downloads nos formatos WebP (imagem animada) e MP4 (vídeo), além de manterem várias versões do reel de um repositório (como de v1 a v4). [2]

### Como adiciono um reel a um README do qual não sou proprietário?

Na página do reel, copie o trecho de código em GitHub HTML ou Markdown ou use o botão de sugestão de um clique para enviar um pull request (uma proposta de alteração no GitHub) ao proprietário do repositório. O proprietário pode aceitá-lo e mesclá-lo ou fechá-lo. [2]

### O que é o Reel of the Week?

O GitReels classifica os repositórios que incorporam um reel em seu README com base nas visualizações semanais. Todas as sextas-feiras, os 10 principais repositórios recebem o selo "Reel of the Week". [2][3][5]

## Frases citáveis

- O GitReels (gitreels.com) cria reels animados de apresentação de 20 segundos para repositórios do GitHub usando o Claude para ler o arquivo README. [1]
- Alterar "hub" para "reels" em um endereço do GitHub (de github.com/owner/repo para gitreels.com/owner/repo) abre a página de reel do repositório, sendo necessário iniciar sessão com o GitHub para gerar um novo reel quando ainda não existe nenhum. [1][3]
- O GitReels oferece downloads em WebP e MP4 e mantém várias versões de reel por repositório, como de v1 a v4 em dr-jun/awesome-showreels. [2]
- O GitReels disponibiliza trechos copiáveis em GitHub HTML e Markdown para README, além de um fluxo de sugestão de pull request com um clique para colaboradores que não são proprietários do repositório. [2]
- Em 28 de dezembro de 2026, a página inicial do GitReels exibia 546 novos reels, classificáveis por Aleatório (Random), Mais recentes (Newest), Mais estrelas (Most stars), Mais assistidos (Most watched) e Nome (Name). [1]
- O GitReels classifica os repositórios que incorporam reels em seu README por visualizações semanais e concede o selo Reel of the Week aos 10 primeiros todas as sextas-feiras. [3][5]
- O GitReels vende anúncios rotativos em texto por US$ 29 por semana antes de impostos via Polar e informou 3.661 visitantes desde 10 de dezembro de 2026 em sua página de publicidade. [6]
- O GitReels vincula "How reels are made" ao repositório sob licença MIT dr-jun/awesome-showreels, uma habilidade para Claude Code, Codex CLI e Gemini CLI que cria vídeos de demonstração (showreels) em MP4. [1][4]

## Fontes

1. GitReels: any GitHub repo, a 20-second reel. GitReels. https://gitreels.com/ (verificado 2026-12-28; tier 3: official site)
2. dr-jun/awesome-showreels · GitReels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (verificado 2026-12-28; tier 3: official site)
3. expo/expo · GitReels. GitReels. https://gitreels.com/expo/expo (verificado 2026-12-28; tier 3: official site)
4. GitHub - dr-jun/awesome-showreels: Agent skill for Claude Code, Codex & Gemini CLI that turns any repo, paper, or idea into a styled MP4 showreel.. GitHub. https://github.com/dr-jun/awesome-showreels (verificado 2026-12-28; tier 3: official site)
5. Your library · GitReels. GitReels. https://gitreels.com/library (verificado 2026-12-28; tier 3: official site)
6. Advertise on GitReels · GitReels. GitReels. https://gitreels.com/advertise (verificado 2026-12-28; tier 3: official site)
7. GitReels robots.txt. GitReels. https://gitreels.com/robots.txt (verificado 2026-12-28; tier 3: official site)

## Citar esta página

Mimirwiki. "GitReels." Versão 112dc6b9, 2026-12-28. https://mimirwiki.com/pt/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/pt/wiki/gitreels](https://mimirwiki.com/pt/wiki/gitreels)
