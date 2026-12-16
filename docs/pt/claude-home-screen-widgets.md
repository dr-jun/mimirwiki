---
title: "Widgets da tela inicial do Claude (Claude Home Screen Widgets)"
subtitle: "Recurso beta nos aplicativos móveis do Claude da Anthropic para gerar widgets personalizados para iOS, iPadOS e Android pelo chat"
canonical_url: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
language: pt
page_class: entity
revision_sha256: d9204ad37beecc0fb2f101fe972f7eb024ca85c32ba6dfbd4b619e6d19f72f05
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-home-screen-widgets
  ko: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
  ja: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
  zh: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
  es: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  fr: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
  ru: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
  it: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/pt/wiki/claude-home-screen-widgets](https://mimirwiki.com/pt/wiki/claude-home-screen-widgets)

# Widgets da tela inicial do Claude (Claude Home Screen Widgets)

> Anunciado em 14 de dezembro de 2026, o recurso Claude Home Screen Widgets está disponível em fase beta para assinantes individuais dos planos Pro, Max e Ultra no iOS 26.4 ou posterior, iPadOS 26.4 ou posterior e Android 12 ou posterior (com Android System WebView 140 ou posterior). Os widgets gerados são salvos em Artifacts, podem se conectar a um aplicativo ou a sites aprovados mediante permissão explícita e são atualizados automaticamente em segundo plano (normalmente a cada 15 a 60 minutos).

Claude Home Screen Widgets é um recurso beta nos aplicativos móveis do Claude da Anthropic que permite aos usuários descrever um painel de informações personalizado em linguagem natural no chat e adicioná-lo à tela inicial do iPhone, iPad ou dispositivo Android. Ele é distinto do widget padrão de atalho do Claude que abre uma nova conversa.

**Também conhecido como:** Widgets do Claude, Claude Phone Widgets, Claude Home Screen Widgets

## Fatos principais

- **Desenvolvedora:** Anthropic (aplicativos móveis do Claude) [1]
- **Anúncio do beta:** 14 de dezembro de 2026 (em 2026-12-16) [1]
- **Planos elegíveis:** Planos individuais Pro, Max e Ultra (beta) (em 2026-12-16) [2]
- **Requisitos Apple:** iOS 26.4+ ou iPadOS 26.4+ (extra grande: iOS 27) (em 2026-12-16) [3]
- **Requisitos Android:** Android 12+ e Android System WebView 140+ (em 2026-12-16) [4]

## Dados básicos

- **Nome do recurso:** Claude Home Screen Widgets [2]
- **Desenvolvedora:** Anthropic [1]
- **Produto principal:** Claude (aplicativos iOS, iPadOS e Android) [2]
- **Estágio de lançamento:** Beta (anunciado em 14 de dezembro de 2026) [1]
- **Elegibilidade da conta:** Planos individuais Pro, Max e Ultra [2]
- **Armazenamento e edição:** Salvo em Artifacts; editado via chat [3]
- **Atualização em segundo plano:** Normalmente a cada 15 a 60 minutos (pausa após 7 dias sem uso) [1]

## Criação de Claude Home Screen Widgets e fluxo no Artifacts

Apresentado pela Anthropic em 14 de dezembro de 2026, o recurso Claude Home Screen Widgets permite que usuários móveis gerem minipainéis pessoais descrevendo o que desejam ver e sua aparência em um chat do Claude, ou partindo de modelos em Settings > Widgets.[1][2][3][4] A Anthropic informa que widgets não podem ser criados em conversas anônimas (incognito chats) e que os modelos Opus ou Sonnet mais recentes produzem os melhores resultados.[3][4]

Depois de gerados, os widgets ficam armazenados em Artifacts para que os usuários possam revisitá-los, revisá-los ou corrigir falhas pelo chat (incluindo a opção 'Fix with Claude' caso um widget não carregue) sem distribuir software por meio de uma loja de aplicativos.[3][5] Em dispositivos Apple, widgets pequenos também podem aparecer no StandBy, no CarPlay e na tela bloqueada do iPad, enquanto o iOS oculta widgets se o bloqueio do aplicativo Claude por Face ID ou Touch ID estiver ativado.[3][6]

## Requisitos de plataforma, permissões e comportamento de atualização

A Central de Ajuda da Anthropic especifica pré-requisitos distintos de sistema operacional para dispositivos Apple e Android, além de controles de acesso por widget.[1][3][4]

| Plataforma | SO mínimo / Runtime | Notas principais | Fonte |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 ou iPadOS 26.4 ou posterior | O tamanho extra grande exige iPhone com iOS 27; widgets pequenos funcionam no StandBy e no CarPlay | [3][6] |
| Android | Android 12 ou posterior, Android System WebView 140+ | Distinto do widget padrão do Claude para abrir novo chat | [4] |

Cada widget pode se conectar a um aplicativo vinculado ao Claude ou a sites aprovados pelo usuário, e o Claude solicita permissão antes de conceder acesso.[1][3][4] Os widgets continuam sendo atualizados com o aplicativo do Claude fechado, normalmente a cada 15 a 60 minutos, embora as atualizações em segundo plano sejam pausadas se o usuário não abrir o aplicativo do Claude por sete dias.[1] A Anthropic também observa que widgets que solicitam ao Claude a execução de tarefas podem consumir os limites de uso do plano do usuário.[1][3]

## Casos de uso publicados e cobertura independente

A Anthropic destacou exemplos de comandos que incluem painéis de preparação para reuniões com botões de entrada, listas de verificação e contagem regressiva de lançamento, visualizadores de pedidos de loja no Android conectados a planilhas e placares.[1][6] Reportagens independentes do TechCrunch e do MacRumors descreveram o recurso como miniaplicativos no dispositivo gerados a partir de linguagem natural, observando que ele permite posicionar visualizações dinâmicas com tecnologia Claude diretamente ao lado de aplicativos móveis comuns.[5][6]

## Escopo e itens não verificados de Claude Home Screen Widgets

Este artigo baseia-se no anúncio do recurso pela Anthropic em 14 de dezembro de 2026, no registro oficial de alterações, na documentação da Central de Ajuda para iOS e Android e na cobertura independente do TechCrunch e do MacRumors.[1][2][3][4][5][6]

Em 16 de dezembro de 2026, permanecem sem confirmação uma data de disponibilidade geral após a fase beta, o status de liberação por conta e os intervalos reais de atualização em aplicativos conectados específicos de terceiros.[1][3][4]

## Perguntas frequentes

### Quem pode usar o Claude Home Screen Widgets?

A partir de 14 de dezembro de 2026, o recurso está disponível em beta para assinantes individuais dos planos Claude Pro, Max e Ultra que utilizam o aplicativo móvel atualizado do Claude em dispositivos iOS, iPadOS e Android compatíveis. [1][2][3][4]

### Quais versões do sistema operacional são necessárias?

Dispositivos Apple exigem iOS 26.4 ou iPadOS 26.4 ou posterior (com iOS 27 necessário para o tamanho extra grande no iPhone), e dispositivos Android exigem Android 12 ou posterior além do Android System WebView 140 ou posterior. [3][4]

### Como os widgets do Claude acessam dados e se atualizam?

Cada widget pode usar um aplicativo conectado ou sites aprovados com permissão do usuário, atualiza-se normalmente a cada 15 a 60 minutos quando o aplicativo Claude está fechado e pausa as atualizações caso o aplicativo não seja aberto por sete dias. [1][3]

### O Claude Home Screen Widgets conta para os limites de uso?

A Anthropic afirma que os widgets podem acionar o Claude para resumir ou processar informações, e tarefas delegadas ao Claude podem ser descontadas dos limites de uso do assinante. [1][3]

## Frases citáveis

- Em 14 de dezembro de 2026, a Anthropic lançou o Claude Home Screen Widgets em beta para planos individuais Pro, Max e Ultra no iOS, iPadOS e Android. [1][2]
- A documentação oficial da Central de Ajuda do Claude especifica requisitos mínimos de iOS 26.4 ou iPadOS 26.4 em dispositivos Apple (iOS 27 para widgets extra grandes no iPhone) e Android 12 com Android System WebView 140 ou posterior no Android. [3][4]
- Widgets personalizados são criados pelo chat do Claude ou por modelos em Settings > Widgets, armazenados em Artifacts e não podem ser criados em conversas anônimas. [3][4]
- Cada widget pode se conectar a um aplicativo vinculado pelo usuário ou a sites aprovados com permissão explícita e normalmente é atualizado a cada 15 a 60 minutos, pausando se o aplicativo Claude não for aberto por sete dias. [1][3]
- A cobertura independente do TechCrunch e do MacRumors descreveu o Claude Home Screen Widgets como miniaplicativos em linguagem natural colocados diretamente nas telas iniciais móveis sem envio para lojas de aplicativos. [5][6]

## Linha do tempo

- 2026-12-14: A Anthropic anuncia o Claude Home Screen Widgets em beta para assinantes Pro, Max e Ultra e publica guias da Central de Ajuda para iOS e Android. [1][2][3][4][6]
- 2026-12-15: O TechCrunch noticia o lançamento pela Anthropic de widgets personalizados do Claude no iOS e no Android. [5]

## Fontes

1. Make your own phone widgets with Claude. Anthropic (Claude). publicado 2026-12-14. https://claude.com/resources/articles/make-widgets (verificado 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). publicado 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (verificado 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. publicado 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (verificado 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. publicado 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (verificado 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. publicado 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (verificado 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. publicado 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (verificado 2026-12-16; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Widgets da tela inicial do Claude (Claude Home Screen Widgets)." Versão d9204ad3, 2026-12-16. https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/pt/wiki/claude-home-screen-widgets](https://mimirwiki.com/pt/wiki/claude-home-screen-widgets)
