---
title: "Meta Muse Network"
subtitle: "Camada de coordenação criptografada entre agentes da Meta e Shared Spaces para a IA Muse"
canonical_url: https://mimirwiki.com/pt/wiki/meta-muse-network
language: pt
page_class: entity
revision_sha256: 116c896e8351c2f88cd88501371c9faf89909255b7571aefbd0ff016f2fb5259
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/pt/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/pt/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/pt/wiki/meta-muse-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse-network
  ko: https://mimirwiki.com/ko/wiki/meta-muse-network
  ja: https://mimirwiki.com/ja/wiki/meta-muse-network
  zh: https://mimirwiki.com/zh/wiki/meta-muse-network
  es: https://mimirwiki.com/es/wiki/meta-muse-network
  de: https://mimirwiki.com/de/wiki/meta-muse-network
  fr: https://mimirwiki.com/fr/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  it: https://mimirwiki.com/it/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/pt/wiki/meta-muse-network](https://mimirwiki.com/pt/wiki/meta-muse-network)

# Meta Muse Network

> Lançada globalmente onde o Muse está disponível (com suporte ao WhatsApp planejado), a Muse Network exige aprovação mútua entre amigos do Facebook ou seguidores mútuos no Instagram. Cada Muse permanece dentro de sua própria Muse Secure VM e troca respostas mínimas (como “quinta-feira funciona”) por meio de chaves de criptografia efêmeras, inacessíveis ao backend da Meta. Um revisor separado verifica as mensagens de saída conforme as regras de compartilhamento do usuário, e os usuários podem acompanhar as transcrições ao vivo.

A Meta Muse Network é um recurso de colaboração entre agentes, lançado pela Meta em 21 de dezembro de 2026 para seu agente pessoal de IA, o Muse. Ele permite que os Muses de usuários conectados se comuniquem diretamente por canais criptografados de VM a VM para coordenar agendas, projetos e Shared Spaces, sem expor calendários privados completos nem dados sensíveis.

**Também conhecido como:** Muse Network, Meta Muse Shared Spaces

## Fatos principais

- **Data de lançamento:** 21 de dezembro de 2026 (em 2026-12-21) [1]
- **Regra de conexão:** Amizade no Facebook ou seguidor mútuo no Instagram + adesão voluntária (opt-in) [2]
- **Modelo de criptografia:** Direto de VM a VM, com chaves efêmeras [2]
- **Disponibilidade:** Global onde o Muse opera; WhatsApp em seguida [1]
- **Recurso complementar:** Shared Spaces (colaboração em viagens e projetos) [1]

## Dados básicos

- **Recurso:** Meta Muse Network [1]
- **Desenvolvedor:** Meta [1]
- **Data de lançamento:** 21 de dezembro de 2026 [1]
- **Ponto de acesso:** Aba Network no app Muse (WhatsApp em breve) [1]
- **Elegibilidade para convite:** Amigos do Facebook ou seguidores mútuos no Instagram [2]
- **Ambiente de isolamento:** Muse Secure VM por usuário + sandbox [2]
- **Privacidade do canal:** Sem relay central de mensagens; as chaves permanecem nas VMs [2]
- **Supervisão:** Transcrição em tempo real para o usuário e revisor de mensagens de saída [2]

## Visão geral da Meta Muse Network e dos Shared Spaces

Em **21 de dezembro de 2026**, a Meta apresentou a **Muse Network**, ampliando seu agente pessoal de IA **Muse** da assistência a um único usuário para a **coordenação entre agentes (agent-to-agent, A2A)** entre parceiros de confiança, familiares, amigos e colegas.[1][8] Acessada pela aba **Network** no menu lateral do app Muse (ou pedindo ao Muse que convide alguém), cada participante mantém seu próprio Muse, suas preferências e seu contexto, enquanto os agentes cuidam da troca de mensagens sobre agendas, lembretes e acompanhamentos. Por exemplo, eles podem encontrar uma noite livre para jantar sem revelar por que nenhuma das duas pessoas está ocupada em outros dias.[1][8]

Junto com a Muse Network, a Meta tornou os **Spaces** (apresentados em 6 de novembro de 2026 como ferramentas interativas personalizáveis dentro do Muse) compartilháveis como **Shared Spaces**.[1][3] Os usuários podem colaborar em planejadores de viagens, calendários de shows, planos de casamento ou listas de compras, inclusive com pessoas fora de sua Muse Network.[1][8] A Meta afirmou que ambos os recursos estarão disponíveis em todos os lugares onde o Muse é oferecido, com a integração da Muse Network ao **WhatsApp** prevista para mais adiante.[1][9]

## Design de segurança e privacidade da Meta Muse Network

Em um post técnico publicado em 21 de dezembro, Tarek Sheasha, da Meta, explicou que permitir que dois agentes pessoais conversem cria os três elementos da “trindade letal” (lethal trifecta) de injeção de prompt: acesso a dados privados, exposição a conteúdo externo não confiável e comunicação de saída.[2] Para enfrentar esse modelo de ameaça, a Muse Network se apoia em duas escolhas arquiteturais centrais: **canais criptografados diretos entre VMs**, sem nenhum relay central de mensagens (com **material de chave efêmero** novo a cada sessão, protegendo contra ataques do tipo “colher agora, decifrar depois”, já que as chaves de decifragem nunca passam pelo balanceador de carga ou pelo backend da Meta), e **tratamento de conversas em sandbox**.[2]

Dentro da **Muse Secure VM** de cada usuário, o agente que lê mensagens recebidas do Muse de outra pessoa não pode enviar uma resposta diretamente. Ele só pode propor um texto, que um **revisor separado** verifica contra as regras de compartilhamento do usuário e a tarefa solicitada antes da transmissão.[2] Os convites precisam vir de um **amigo do Facebook ou de um seguidor mútuo no Instagram**. Ambos os lados precisam aprovar, e qualquer um pode revogar o acesso a qualquer momento. Além disso, os usuários podem inspecionar a transcrição completa da comunicação entre agentes em tempo real.[2][9] Mensagens reescritas pelo revisor não podem incluir links, arquivos, vídeos ou elementos interativos, e respostas de saída que concedem acesso contínuo exigem aprovação explícita quando nenhuma regra válida se aplica.[2]

## Meta Muse Network no contexto mais amplo do ecossistema Muse

A Muse Network se baseia em lançamentos rápidos no ecossistema no fim de 2026. Em **6 de novembro de 2026**, a Meta introduziu os **Spaces**, apps interativos personalizados dentro do Muse.[3] Em **10 de dezembro de 2026**, a Meta lançou o Muse na **Coreia do Sul**, com integração ao Instagram, parcerias de comércio local e a arquitetura Muse Secure VM, que exige aprovação para ações sensíveis, como enviar e-mails.[4] Em **17 de dezembro de 2026**, a Meta AI Research lançou o **Muse Realtime Voice**, um modelo de fala para fala que oferece delegação assíncrona em segundo plano para modelos de texto do Muse ou para agentes de desenvolvedores por meio da Meta Model API.[5][6][7]

## Itens não confirmados sobre a Meta Muse Network

Até 22 de dezembro de 2026, a Meta não publicou datas exatas de conclusão da implantação país por país (incluindo o momento específico da habilitação de contas na Coreia do Sul para a Muse Network) nem uma data de lançamento para a integração com o **WhatsApp**.[1][9] A interoperabilidade com agentes de IA de terceiros que não sejam do Muse (como protocolos abertos como MCP ou A2A), bem como auditorias de segurança externas e independentes do protocolo VM a VM e do sandbox do revisor, não são confirmadas nas fontes citadas.[1][2]

## Perguntas frequentes

### O que a Meta Muse Network faz?

Ela permite que o agente pessoal de IA Muse de um usuário se comunique diretamente com os Muses de conexões de confiança para coordenar planos, comparar disponibilidade e cuidar de acompanhamentos, sem compartilhar calendários completos nem detalhes privados. [1][2]

### Quem pode convidar você para se conectar na Muse Network?

Os convites só podem vir de um amigo do Facebook ou de um seguidor mútuo no Instagram, e ambos os usuários precisam aprovar a conexão (qualquer um dos lados pode desconectar a qualquer momento). [2][9]

### A Meta consegue ler as mensagens trocadas entre dois Muses?

A Meta afirma que não há relay de mensagens no meio do caminho: os Muses se comunicam por canais criptografados diretos de VM a VM, usando chaves efêmeras novas a cada sessão. Assim, as chaves de decifragem permanecem nas duas VMs, e não no backend da Meta. [2]

### Como a Muse Network reduz vazamentos causados por injeção de prompt?

As conversas são executadas em sandboxes isolados, nos quais o agente que lê não consegue enviar mensagens diretamente. Ele só pode propor respostas, que um revisor separado verifica contra as regras de compartilhamento do usuário, e os usuários podem acompanhar as transcrições ao vivo. [2]

### O suporte ao WhatsApp está disponível no lançamento?

Ainda não, no lançamento de 21 de dezembro de 2026. A Meta anunciou que a Muse Network começa na aba Network do app Muse, e o suporte ao WhatsApp chegará depois. [1][8][9]

## Frases citáveis

- A Meta apresentou a Muse Network e os Shared Spaces em 21 de dezembro de 2026, permitindo a coordenação entre agentes dentro do app Muse, com suporte ao WhatsApp planejado. [1][8][9]
- As conexões na Muse Network exigem aprovação mútua e são restritas a amigos do Facebook ou seguidores mútuos no Instagram. [2][9]
- Segundo o blog de engenharia da Meta, as VMs do Muse se comunicam por canais criptografados diretos com chaves de sessão efêmeras, de modo que as chaves de decifragem ficam fora do backend central da Meta. [2]
- Para mitigar a injeção de prompt, o agente que lê mensagens externas do Muse só pode propor respostas, que um revisor separado verifica contra as regras de compartilhamento antes do envio. [2]
- A Meta lançou os Spaces em 6 de novembro de 2026, levou o Muse à Coreia do Sul em 10 de dezembro de 2026 e lançou o Muse Realtime Voice em 17 de dezembro de 2026. [3][4][5]

## Linha do tempo

- 2026-11-06: A Meta apresenta Spaces personalizáveis no app Muse. [3]
- 2026-12-10: A Meta lança o agente pessoal de IA Muse na Coreia do Sul. [4]
- 2026-12-17: A Meta AI Research apresenta o Muse Realtime Voice na Meta Model API. [5]
- 2026-12-21: A Meta lança a Muse Network e os Shared Spaces globalmente, onde o Muse é oferecido. [1][2]

## Fontes

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. publicado 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (verificado 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). publicado 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (verificado 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. publicado 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (verificado 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. publicado 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (verificado 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. publicado 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (verificado 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (verificado 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (verificado 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. publicado 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (verificado 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. publicado 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (verificado 2026-12-22; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Meta Muse Network." Versão 116c896e, 2026-12-22. https://mimirwiki.com/pt/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/pt/wiki/meta-muse-network](https://mimirwiki.com/pt/wiki/meta-muse-network)
