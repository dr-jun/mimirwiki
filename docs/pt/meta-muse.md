---
title: "Meta Muse"
subtitle: "Ecossistema de agentes de IA pessoais da Meta, que abrange os aplicativos Muse, a API Realtime Voice e os modelos Glimmer 1.5"
canonical_url: https://mimirwiki.com/pt/wiki/meta-muse
language: pt
page_class: entity
revision_sha256: a83ff2b8426e59226f0abd6570187933730673c999963c62f2d95d66977f0154
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 29
alternates:
  md: https://mimirwiki.com/pt/wiki/meta-muse.md
  txt: https://mimirwiki.com/pt/wiki/meta-muse.txt
  json: https://mimirwiki.com/pt/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/pt/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/pt/wiki/meta-muse](https://mimirwiki.com/pt/wiki/meta-muse)

# Meta Muse

> O Meta Muse começou em setembro de 2026 como um agente de IA pessoal com tecnologia Muse Spark, expandindo-se para o Reino Unido (23 de novembro), a UE (7 de dezembro, 18+), a Coreia do Sul (10 de dezembro, KST, no iOS, no Android e em muse.ai, com 9 parceiros locais) e a Índia (16 de dezembro de 2026 UTC). Em 21 de outubro de 2026 (relatado pela Fortune em 22 de outubro), o CEO Mark Zuckerberg afirmou que mais de 10 milhões de usuários nos EUA e no Canadá haviam configurado o Muse, com 1 em cada 4 usando-o diariamente e compras como principal uso (compra média acima de US$ 200). Em 3 de dezembro, a Zocdoc anunciou agendamentos médicos em tempo real via MCP. Em 17 de dezembro, a Meta lançou a API Muse Realtime Voice (US$ 0,02/min, 11 idiomas, incluindo coreano).

O Meta Muse é um ecossistema de agentes de IA pessoais e uma família de modelos apresentada pela Meta em 8 de setembro de 2026, que executa tarefas aprovadas pelo usuário em computadores virtuais isolados na nuvem. No fim de 2026, a Meta expandiu o Muse para o Reino Unido, a União Europeia, a Coreia do Sul (10 de dezembro, KST) e a Índia (16 de dezembro de 2026 UTC; exibido como 15 de dezembro PT), conectou integrações de compras e agendamento médico, lançou a API Muse Realtime Voice e divulgou o modelo de pesos abertos Muse Glimmer 1.5 30B.

**Também conhecido como:** Muse, Muse Realtime Voice, 메타 뮤즈

## Fatos principais

- **Lançamentos regionais:** EUA 09-08; Reino Unido 11-23; UE 12-07; KR 12-10; IN 12-16 [28]
- **API Realtime Voice:** Lançada em 2026-12-17 (US$ 0,02/min de tempo de sessão) (em 2026-12-21) [12]
- **Idiomas de voz / vozes predefinidas:** 11 idiomas, incluindo coreano; mais de 200 vozes [13]
- **Modelo de pesos abertos:** Muse Glimmer 1.5 30B (Apache 2.0, dezembro de 2026) [17]
- **GGUF local (Magnitude):** IQ3_XXS 11,29 GB / IQ2_XXS 8,63 GB [19]
- **Uso e compras (out. 2026):** 10M+ usuários EUA/CA; 1/4 diário; pedido médio >US$ 200 (em 2026-10-22) [22]

## Dados básicos

- **Desenvolvedor:** Meta (Meta Superintelligence Labs) [6]
- **Lançamento inicial:** 8 de setembro de 2026 (Estados Unidos) [1]
- **Expansões:** Reino Unido (23 nov.), UE (7 dez., 18+), KR (10 dez.), IN (16 dez.) [28]
- **API Realtime Voice:** 17 de dezembro de 2026 (WebSocket S2S) [12]
- **Preço de voz:** US$ 0,02 por minuto (tempo de relógio, por segundo) [14]
- **Idiomas de voz:** 11 (EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS) [13]
- **Modelo de pesos abertos:** Muse Glimmer 1.5 30B (29,6B densos, contexto de mais de 1M) [17]
- **Comércio e agendamento:** Walmart (24 nov.), Gopuff, Zocdoc MCP (3 dez.), 9 apps KR, KakaoPay (15 dez.) [27]
- **Adoção relatada:** 10M+ EUA/CA; 1 em 4 diário; média >US$ 200 (teleconf. 21 out.) (em 2026-10-22) [22]

## Lançamento do Meta Muse, expansão global, compras e agendamento na Zocdoc

A Meta apresentou o **Muse** em 8 de setembro de 2026 como um agente de IA pessoal que roda em um computador virtual isolado na nuvem (`Muse Secure VM`) por usuário, supervisionado por um agente de segurança separado (`Sentinel`), para executar tarefas aprovadas em aplicativos e sites conectados sem expor senhas ou dados de cartão em texto simples.[1][7][9][20][21] Após começar nos Estados Unidos e no Canadá, os lançamentos se expandiram para o Japão, Singapura, México, Austrália, **Reino Unido (23 de novembro)** e **União Europeia (7 de dezembro de 2026)** para adultos com 18 anos ou mais no iOS, no Android, em `muse.ai` e no WhatsApp (na ocasião do lançamento na UE em 7 de dezembro, a Meta afirmou que as conversas do Muse e os dados da VM não eram compartilhados com os sistemas de anúncios da Meta).[2][6][10][11][21] Em **18 de dezembro de 2026**, a Meta anunciou o **Interests**, um conector opcional que resume os interesses e as preferências de compras do usuário a partir das conversas no Muse e compartilha apenas esse resumo (e não a conversa completa) com os perfis na conta Meta do usuário, incluindo Facebook e Instagram.[24] A Meta informou que não usará o Interests para personalizar anúncios antes de **31 de março de 2027**.[24][25] O Interests vem ativado por padrão para novos usuários do Muse que tenham outros perfis em sua conta Meta, enquanto usuários existentes precisam ativá-lo por conta própria; qualquer usuário pode editar, excluir itens ou desativá-lo nas configurações, embora as conversas anteriores à ativação também sejam usadas no resumo e o cronograma de lançamento na Coreia do Sul não tenha sido divulgado (AI타임스).[24][25]

Em **10 de dezembro de 2026 (horário padrão da Coreia, KST)**, a Meta lançou o Muse na **Coreia do Sul** no iOS, no Android e em `muse.ai`, com recursos básicos gratuitos e planos de assinatura pagos para uso mais intenso.[20][21] Os serviços parceiros coreanos no dia do lançamento são **11st (11번가), MyRealTrip (마이리얼트립), Musinsa/29CM (무신사/29CM), Socar (쏘카), Yogiyo (요기요), Genie Music (지니뮤직), CJ OnStyle (CJ온스타일), CJ Olive Young (CJ올리브영) e Gmarket (G마켓)**, ao lado dos parceiros globais Agoda, AliExpress e Spotify.[20] Em **15 de dezembro de 2026**, a Meta anunciou uma parceria de pagamentos com o **KakaoPay** que permite vincular o KakaoPay na Carteira (Wallet) do aplicativo Muse para pagar em estabelecimentos nacionais que aceitam KakaoPay, com revisão do pedido, aprovação do pagamento, escolha do método de pagamento e autenticação por PIN realizadas diretamente pelo usuário; a Meta informou que o lançamento do recurso estava previsto para os dias seguintes.[29] Em **16 de dezembro de 2026** (UTC; datado de 15 de dezembro PT na sala de imprensa dos EUA da Meta), a Meta lançou o Muse na **Índia**, conectando no lançamento serviços como Zomato, Swiggy, Blinkit, BigBasket, MakeMyTrip, ixigo, Paytm Travel, BookMyShow e District.[28]

Na **teleconferência de resultados da Meta de 21 de outubro de 2026** (relatada pela Fortune em 22 de outubro), o CEO Mark Zuckerberg afirmou que **mais de 10 milhões de usuários** nos EUA e no Canadá haviam configurado agentes Muse, com **um quarto usando-o diariamente** e **compras** como o caso de uso mais comum (compra média acima de **US$ 200**).[22] A demanda levou a Meta a trabalhar com a **Stripe** para elevar limites de crédito na primeira semana, e a empresa planeja cobrar das empresas uma taxa de transação quando o Muse ajudar a concluir uma venda, mantendo o acesso básico para consumidores gratuito, a menos que queiram mais tokens ou modelos avançados.[22] As integrações de varejo também adicionaram o Agent Gateway da Walmart e a Gopuff em 24 de novembro.[3][5] Em **3 de dezembro de 2026**, a **Zocdoc** anunciou o agendamento médico em tempo real dentro do Muse por meio de seu servidor Model Context Protocol (MCP), abrangendo mais de **200.000 profissionais verificados** em mais de **200 especialidades** e **10.000 planos de seguro** (as consultas típicas em toda a rede geral da Zocdoc ocorrem entre 24 e 72 horas a partir da reserva, referindo-se à data da consulta, e não ao prazo de confirmação nem a um número exclusivo do Muse), tornando o Muse o primeiro agente de IA parceiro a oferecer verificações de franquia do seguro (deductible) com tecnologia Zocdoc para seguradoras elegíveis; o anúncio não informa se consultas odontológicas estão incluídas.[23][26][27]

## API Muse Realtime Voice (17 de dezembro de 2026)

Em **17 de dezembro de 2026**, a Meta apresentou o **Muse Realtime Voice**, um modelo speech-to-speech via WebSocket disponível na Meta Model API. Ele permite a delegação assíncrona de tarefas a agentes de back-end, pelo cliente ou pelo servidor, enquanto a conversa continua.[12][13] O serviço oferece suporte a **11 idiomas validados** (inglês, francês, alemão, espanhol, português, italiano, mandarim, japonês, **coreano**, hindi e malaio), **mais de 200 vozes predefinidas**, persona e tempo de pausa configuráveis, além dos tutoriais oficiais (cookbooks) do LiveKit e do Pipecat.[12][13][15]

No modo Standard da Meta Model API (sem treinamento com conteúdo do usuário), o tempo de sessão custa **US$ 0,02 por minuto** (cobrado por segundo, incluindo silêncio). Os tokens de modelos de texto delegados no servidor e as buscas na web são cobrados à parte.[13][14] Para comparação, a documentação de preços lista o Muse Image 2 a US$ 0,01 por imagem. Ela também especifica que o **modo Contributor** (que permite à Meta treinar com prompts, código e contexto) está disponível somente com uma assinatura do Muse Code.[14]

## Muse Glimmer 1.5 30B e quantizações GGUF da Magnitude

A Meta Superintelligence Labs divulgou o **[Muse Glimmer 1.5 30B](https://mimirwiki.com/pt/wiki/muse-glimmer-1-5)** em dezembro de 2026, sob licença Apache 2.0. Trata-se de um transformador causal denso de 29,6 bilhões de parâmetros, com 52 camadas, atenção com portões local/global em padrão repetitivo 3:1, GQA 16:1 (32 cabeçalhos Q / 2 KV), contexto de mais de 1 milhão de tokens e suporte nativo a imagem e vídeo.[17] Ele se soma a lançamentos multimodais irmãos, como o [Muse Video 2](https://mimirwiki.com/pt/wiki/muse-video-2).

O desenvolvedor independente **Magnitude** publicou quantizações GGUF Block-GPTQ com QAD apenas de escala e professor BF16, a partir dos pesos BF16 de 59,2 GB da Meta. Junto com elas, publicou o drafter especulativo DFlash-2 da Meta (`1,88 GB`) e o projetor de visão ViT-G/14 (`1,66 GB`). Os endpoints locais compatíveis com OpenAI e Anthropic são servidos na porta `10100`:[19]

| Variante | Tamanho | KL forward vs. BF16 | Concordância Top-1 | EAR |
| --- | --- | --- | --- | --- |
| BF16 original | 59,2 GB | 0 | 100% | 100% |
| Meta `Q4_K` (referência QAT) | 15,69 GB | 0,09468 | 90,26% | 90,78% |
| Magnitude `IQ3_XXS` (3 bits) | 11,29 GB | 0,06468 | 92,48% | 92,71% |
| Magnitude `IQ2_XXS` (2 bits) | 8,63 GB | 0,13810 | 88,45% | 88,51% |

## Itens não confirmados do Meta Muse em 24 de dezembro de 2026

Em 24 de dezembro de 2026, ainda não havia avaliações independentes de terceiros sobre a qualidade conversacional e a latência do Muse Realtime Voice em coreano, nem benchmarks independentes que verificassem as métricas de concordância dos GGUF da Magnitude, informadas pela própria empresa.[12][19] Os volumes de transações comerciais da integração com a Walmart, os preços e cotas exatos das assinaturas pagas na UE e na Coreia do Sul, e se a integração de agendamento da Zocdoc no Muse inclui dentistas também não são informados nas fontes citadas.[3][6][10][20][23]

## Perguntas frequentes

### O que é o Muse Realtime Voice e quanto custa?

Lançado em 17 de dezembro de 2026, o Muse Realtime Voice é a API speech-to-speech via WebSocket da Meta. Ele oferece suporte a 11 idiomas (incluindo coreano), mais de 200 vozes predefinidas e delegação assíncrona de tarefas. O modo Standard custa US$ 0,02 por minuto de sessão conectada (incluindo silêncio), cobrado por segundo. As chamadas delegadas a modelos são cobradas separadamente. [12][13][14]

### O coreano é suportado no Muse Realtime Voice?

Sim. O post oficial de lançamento da Meta e a documentação da Model API listam o coreano entre os 11 idiomas validados, ao lado de inglês, francês, alemão, espanhol, português, italiano, mandarim, japonês, hindi e malaio. [12][13]

### Onde o modo Contributor está disponível na plataforma da Meta?

A documentação de preços da Meta especifica que o modo Contributor, que permite treinar futuros modelos da Meta com conteúdo do usuário, está disponível somente com uma assinatura do Muse Code. [14]

### Como as versões GGUF do Muse Glimmer 1.5 da Magnitude se comparam ao Q4_K da Meta?

Segundo o model card da Magnitude, o IQ3_XXS (11,29 GB) é 28% menor que o Q4_K da Meta (15,69 GB). Ele tem KL forward de 0,06468 e concordância Top-1 de 92,48% em relação ao BF16, contra 0,09468 e 90,26% do Q4_K da Meta. O IQ2_XXS tem 8,63 GB e concordância Top-1 de 88,45%. São métricas informadas pela própria empresa. [19]

### Quando o Meta Muse foi lançado na Coreia do Sul e quais serviços locais estão conectados?

O Meta Muse foi lançado na Coreia do Sul em 10 de dezembro de 2026 (horário padrão da Coreia, KST), no iOS, no Android e em muse.ai, com recursos básicos gratuitos e planos de assinatura pagos para maior uso. Os serviços parceiros coreanos no dia do lançamento são 11st (11번가), MyRealTrip (마이리얼트립), Musinsa/29CM (무신사/29CM), Socar (쏘카), Yogiyo (요기요), Genie Music (지니뮤직), CJ OnStyle (CJ온스타일), CJ Olive Young (CJ올리브영) e Gmarket (G마켓), além dos parceiros globais Agoda, AliExpress e Spotify. [20][21]

### Quantas pessoas usam o Meta Muse e quais integrações de compras e agendamento médico existem?

Em 21 de outubro de 2026 (relatado pela Fortune em 22 de outubro), Mark Zuckerberg afirmou que mais de 10 milhões de usuários nos EUA e no Canadá haviam configurado o Muse, com 1 em cada 4 usando-o diariamente, compras como principal caso de uso, compra média acima de US$ 200, limites de crédito na Stripe elevados e plano de cobrar taxas das empresas sobre vendas. Em 3 de dezembro de 2026, a Zocdoc anunciou agendamentos médicos em tempo real via MCP (mais de 200.000 profissionais, mais de 200 especialidades, 10.000 planos de seguro, consultas típicas na rede geral da Zocdoc entre 24 e 72 horas a partir da reserva e verificações de franquia do seguro (deductible) para seguradoras elegíveis); o anúncio não menciona se atendimento odontológico está incluído. [22][23][26][27]

### As conversas do Meta Muse são usadas para anúncios?

No lançamento na UE em 7 de dezembro de 2026, a Meta afirmou que as conversas do Muse e os dados da VM não eram compartilhados com seus sistemas de anúncios. Em 18 de dezembro de 2026, a Meta apresentou o Interests, um conector opcional que resume interesses e preferências de compras das conversas do Muse (compartilhando apenas o resumo, e não a conversa completa) com os perfis na conta Meta do usuário, incluindo Facebook e Instagram. A Meta afirma que não usará o Interests para personalizar anúncios antes de 31 de março de 2027. Ele vem ativado por padrão para novos usuários com outros perfis em sua conta Meta, usuários existentes precisam ativá-lo manualmente, qualquer pessoa pode desativá-lo ou editá-lo nas configurações, conversas anteriores são incluídas no resumo e nenhum cronograma de lançamento na Coreia do Sul foi divulgado (AI타임스). [24][25]

## Frases citáveis

- A Meta lançou o Muse nos Estados Unidos em 8 de setembro de 2026, no Reino Unido em 23 de novembro, na UE (para maiores de 18 anos) em 7 de dezembro, na Coreia do Sul em 10 de dezembro (KST) e na Índia em 16 de dezembro de 2026 (UTC; 15 de dezembro PT). [1][2][6][10][20][21][28]
- Em 17 de dezembro de 2026, a Meta lançou a API speech-to-speech Muse Realtime Voice, com 11 idiomas, incluindo coreano, e mais de 200 vozes predefinidas. [12][13]
- O Muse Realtime Voice custa US$ 0,02 por minuto de tempo de sessão conectada (incluindo silêncio), com chamadas delegadas no servidor cobradas à parte. [13][14]
- A documentação de preços da Meta afirma que o modo Contributor está disponível somente com uma assinatura do Muse Code. [14]
- O Muse Glimmer 1.5 30B é um transformador causal denso de 29,6B, sob Apache 2.0, com 52 camadas, GQA 16:1, contexto de mais de 1M e suporte nativo a visão e vídeo. [17]
- O README da Magnitude informa IQ3_XXS (11,29 GB, 92,48% Top-1) e IQ2_XXS (8,63 GB, 88,45% Top-1), junto com os arquivos DFlash-2 de 1,88 GB e ViT-G/14 de 1,66 GB. [19]
- Em 24 de dezembro de 2026, não havia avaliações independentes sobre a qualidade de voz em coreano nem verificações independentes das métricas GGUF da Magnitude. [12][19]
- Em 21 de outubro de 2026 (Fortune, 22 out.), mais de 10 milhões de usuários nos EUA e no Canadá haviam configurado o Muse (1 em 4 diariamente; compras como principal uso, pedido médio acima de US$ 200); em 3 de dezembro, a Zocdoc anunciou agendamento médico via MCP cobrindo mais de 200.000 profissionais em mais de 200 especialidades e verificações de franquia do seguro (deductible) para seguradoras elegíveis. [22][23][26][27]

## Linha do tempo

- 2026-09-08: A Meta apresenta o Muse como agente de IA pessoal nos Estados Unidos. [1][7]
- 2026-10-21: Mark Zuckerberg relata na teleconferência de resultados da Meta (Fortune, 22 out.) que 10M+ usuários nos EUA e no Canadá configuraram o Muse, com 1 em 4 diariamente, compras com média acima de US$ 200 e limites de crédito na Stripe elevados. [22]
- 2026-11-23: A Meta lança o Muse no Reino Unido. [2]
- 2026-11-24: A Walmart anuncia integração de compras da Black Friday via Walmart Agent Gateway. [3][4]
- 2026-12-03: A Zocdoc anuncia agendamento médico em tempo real e verificações de franquia do seguro (deductible) para seguradoras elegíveis no Muse via MCP (consultas típicas na rede geral da Zocdoc entre 24 e 72 horas a partir da reserva; inclusão odontológica não informada). [23][26][27]
- 2026-12-07: A Meta lança o Muse em toda a União Europeia para maiores de 18 anos. [6][10]
- 2026-12-10: A Meta lança o Muse na Coreia do Sul (KST) no iOS, no Android e em muse.ai, com 9 serviços parceiros coreanos, acesso básico gratuito e planos pagos. [20][21]
- 2026-12-15: A Meta anuncia parceria de pagamento com o KakaoPay para o Muse na Coreia do Sul (vinculação na Wallet, aprovação do usuário e PIN obrigatórios; lançamento previsto para os dias seguintes). [29]
- 2026-12-16: A Meta lança o Muse na Índia (UTC; 15 de dezembro PT na sala de imprensa dos EUA da Meta) com integrações locais como Zomato, Swiggy, Blinkit e MakeMyTrip. [28]
- 2026-12-17: A Meta apresenta a API speech-to-speech Muse Realtime Voice (US$ 0,02/min, 11 idiomas, incluindo coreano). [12][13][14]
- 2026-12-18: A Meta anuncia o conector opcional Interests, que compartilha um resumo de interesses das conversas com Facebook e Instagram (sem uso para personalização de anúncios antes de 31 de março de 2027; ativado por padrão para novos usuários com outros perfis vinculados na conta Meta). [24][25]

## Fontes

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. publicado 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (verificado 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. publicado 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (verificado 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. publicado 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (verificado 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. publicado 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (verificado 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. publicado 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (verificado 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. publicado 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (verificado 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). publicado 2026-09-08. https://muse.ai/blog/how-we-designed-muse (verificado 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. publicado 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (verificado 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). publicado 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (verificado 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). publicado 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (verificado 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. publicado 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (verificado 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. publicado 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (verificado 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (verificado 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (verificado 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (verificado 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (verificado 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (verificado 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (verificado 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (verificado 2026-12-21; tier 2: academic or news)
20. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Newsroom Korea. publicado 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (verificado 2026-12-24; tier 3: official site)
21. 메타, 개인 AI 에이전트 '뮤즈' 한국 출시...국내 시장 경쟁 본격화. AI타임스. publicado 2026-12-10. https://www.aitimes.com/news/articleView.html?idxno=218278 (verificado 2026-12-24; tier 2: academic or news)
22. Mark Zuckerberg says over 10 million people used Meta's Muse and demand prompted Stripe to raise credit limits. Fortune. publicado 2026-10-22. https://fortune.com/2026/10/22/mark-zuckerberg-meta-muse-stripe-credit-limit-shopping/ (verificado 2026-12-24; tier 2: academic or news)
23. Zocdoc Brings Real-Time Appointment Booking to Meta's Muse AI Agent. HLTH. publicado 2026-12-04. https://hlth.com/insights/news/zocdoc-brings-real-time-appointment-booking-to-meta-s-muse-ai-agent (verificado 2026-12-24; tier 2: academic or news)
24. Introducing the Muse Interests Connector. Meta (Muse Blog). publicado 2026-12-18. https://muse.ai/blog/muse-interests-connector (verificado 2026-12-24; tier 3: official site)
25. 메타, AI 비서 '뮤즈'와 나눈 과거 대화까지 광고에 활용. AI타임스. publicado 2026-12-20. https://www.aitimes.com/news/articleView.html?idxno=218651 (verificado 2026-12-24; tier 2: academic or news)
26. Zocdoc Integrates Real-Time Booking and Deductible Checks into Meta's Muse. HIT Consultant. publicado 2026-12-03. https://hitconsultant.net/2026/12/03/zocdoc-brings-appointment-booking-deductible-checks-muse-meta/ (verificado 2026-12-24; tier 2: academic or news)
27. Zocdoc Brings Seamless, Reliable Appointment Booking to Muse, from Meta. PR Newswire (Zocdoc). publicado 2026-12-03. https://www.prnewswire.com/news-releases/zocdoc-brings-seamless-reliable-appointment-booking-to-muse-from-meta-302957024.html (verificado 2026-12-24; tier 3: official site)
28. Muse is Now in India and Connects People with the Brands they Love and Use Daily. Meta Newsroom. publicado 2026-12-16. https://about.fb.com/news/2026/12/muse-is-now-in-india-and-connects-people-with-the-brands-they-love-and-use-daily/ (verificado 2026-12-24; tier 3: official site)
29. Muse에 카카오페이 결제 연동...한국 이용자 쇼핑 편의 높인다. Meta Newsroom Korea. publicado 2026-12-15. https://about.fb.com/ko/news/2026/12/muse-partners-with-kakao-pay/ (verificado 2026-12-24; tier 3: official site)

## Citar esta página

Mimirwiki. "Meta Muse." Versão a83ff2b8, 2026-12-24. https://mimirwiki.com/pt/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/pt/wiki/meta-muse](https://mimirwiki.com/pt/wiki/meta-muse)
