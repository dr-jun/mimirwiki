---
title: "Meta Muse"
subtitle: "Ecossistema de agentes de IA pessoais da Meta, que abrange os aplicativos Muse, a API Realtime Voice e os modelos Glimmer 1.5"
canonical_url: https://mimirwiki.com/pt/wiki/meta-muse
language: pt
page_class: entity
revision_sha256: 289f731b1d4ba2cb069279aa514d717cd6aea302debeb631038a9099c6f6d4a0
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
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

> O Meta Muse começou em setembro de 2026 como um agente de IA pessoal com tecnologia Muse Spark e se expandiu para o Reino Unido (23 de novembro) e a União Europeia (7 de dezembro, para maiores de 18 anos). Em 17 de dezembro de 2026, a Meta lançou a API speech-to-speech Muse Realtime Voice, com suporte a 11 idiomas, incluindo coreano, mais de 200 vozes predefinidas e preço de US$ 0,02 por minuto de sessão. No mesmo mês, a Meta divulgou os pesos do Muse Glimmer 1.5 30B sob licença Apache 2.0, seguidos pelas quantizações GGUF de 2 e 3 bits da Magnitude.

O Meta Muse é um ecossistema de agentes de IA pessoais e uma família de modelos apresentada pela Meta em 8 de setembro de 2026, que executa tarefas aprovadas pelo usuário em computadores virtuais isolados na nuvem. Em dezembro de 2026, a Meta expandiu o Muse para a União Europeia, lançou a API Muse Realtime Voice e divulgou o modelo de pesos abertos Muse Glimmer 1.5 30B.

**Também conhecido como:** Muse, Muse Realtime Voice, 메타 뮤즈

## Fatos principais

- **Lançamento inicial:** 2026-09-08 (EUA); Reino Unido 2026-11-23; UE 2026-12-07 [6]
- **API Realtime Voice:** Lançada em 2026-12-17 (US$ 0,02/min de tempo de sessão) (em 2026-12-21) [12]
- **Idiomas de voz / vozes predefinidas:** 11 idiomas, incluindo coreano; mais de 200 vozes [13]
- **Modelo de pesos abertos:** Muse Glimmer 1.5 30B (Apache 2.0, dezembro de 2026) [17]
- **GGUF local (Magnitude):** IQ3_XXS 11,29 GB / IQ2_XXS 8,63 GB [19]

## Dados básicos

- **Desenvolvedor:** Meta (Meta Superintelligence Labs) [6]
- **Lançamento inicial:** 8 de setembro de 2026 (Estados Unidos) [1]
- **Expansões:** Reino Unido (23 de nov. de 2026), UE (7 de dez. de 2026, 18+) [6]
- **API Realtime Voice:** 17 de dezembro de 2026 (WebSocket S2S) [12]
- **Preço de voz:** US$ 0,02 por minuto (tempo de relógio, por segundo) [14]
- **Idiomas de voz:** 11 (EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS) [13]
- **Modelo de pesos abertos:** Muse Glimmer 1.5 30B (29,6B densos, contexto de mais de 1M) [17]
- **Integração no varejo:** Walmart Agent Gateway (24 de nov. de 2026), Gopuff [5]

## Lançamento do agente pessoal Meta Muse e expansão global

Em 8 de setembro de 2026, a Meta apresentou o **Muse**, um agente de IA pessoal que roda em um computador virtual isolado na nuvem para cada usuário e executa tarefas aprovadas em aplicativos e sites conectados, sem expor senhas ou dados de cartão.[1][7][9] O serviço chegou ao Reino Unido em 23 de novembro, integrou compras da Black Friday por meio do Agent Gateway da Walmart e da Gopuff em 24 de novembro, e foi lançado em toda a **União Europeia em 7 de dezembro de 2026**, para adultos com 18 anos ou mais, nos sistemas iOS e Android, em `muse.ai` e no WhatsApp. A empresa afirma que as conversas no Muse e os dados das máquinas virtuais não são compartilhados com os sistemas de anúncios da Meta.[2][3][5][6][10][11]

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

## Itens não confirmados do Meta Muse em 21 de dezembro de 2026

Em 21 de dezembro de 2026, ainda não havia avaliações independentes de terceiros sobre a qualidade conversacional e a latência do Muse Realtime Voice em coreano. Também não havia benchmarks independentes que verificassem as métricas de concordância dos GGUF da Magnitude, informadas pela própria empresa.[12][19] Permanecem não confirmados os volumes de transações comerciais da integração com a Walmart, as cotas exatas de assinatura paga na UE e qualquer cronograma de lançamento do agente de consumo Muse na Coreia do Sul.[3][6][10]

## Perguntas frequentes

### O que é o Muse Realtime Voice e quanto custa?

Lançado em 17 de dezembro de 2026, o Muse Realtime Voice é a API speech-to-speech via WebSocket da Meta. Ele oferece suporte a 11 idiomas (incluindo coreano), mais de 200 vozes predefinidas e delegação assíncrona de tarefas. O modo Standard custa US$ 0,02 por minuto de sessão conectada (incluindo silêncio), cobrado por segundo. As chamadas delegadas a modelos são cobradas separadamente. [12][13][14]

### O coreano é suportado no Muse Realtime Voice?

Sim. O post oficial de lançamento da Meta e a documentação da Model API listam o coreano entre os 11 idiomas validados, ao lado de inglês, francês, alemão, espanhol, português, italiano, mandarim, japonês, hindi e malaio. [12][13]

### Onde o modo Contributor está disponível na plataforma da Meta?

A documentação de preços da Meta especifica que o modo Contributor, que permite treinar futuros modelos da Meta com conteúdo do usuário, está disponível somente com uma assinatura do Muse Code. [14]

### Como as versões GGUF do Muse Glimmer 1.5 da Magnitude se comparam ao Q4_K da Meta?

Segundo o model card da Magnitude, o IQ3_XXS (11,29 GB) é 28% menor que o Q4_K da Meta (15,69 GB). Ele tem KL forward de 0,06468 e concordância Top-1 de 92,48% em relação ao BF16, contra 0,09468 e 90,26% do Q4_K da Meta. O IQ2_XXS tem 8,63 GB e concordância Top-1 de 88,45%. São métricas informadas pela própria empresa. [19]

## Frases citáveis

- A Meta lançou o Muse nos Estados Unidos em 8 de setembro de 2026, no Reino Unido em 23 de novembro e na UE (para maiores de 18 anos) em 7 de dezembro de 2026. [1][2][6][10]
- Em 17 de dezembro de 2026, a Meta lançou a API speech-to-speech Muse Realtime Voice, com 11 idiomas, incluindo coreano, e mais de 200 vozes predefinidas. [12][13]
- O Muse Realtime Voice custa US$ 0,02 por minuto de tempo de sessão conectada (incluindo silêncio), com chamadas delegadas no servidor cobradas à parte. [13][14]
- A documentação de preços da Meta afirma que o modo Contributor está disponível somente com uma assinatura do Muse Code. [14]
- O Muse Glimmer 1.5 30B é um transformador causal denso de 29,6B, sob Apache 2.0, com 52 camadas, GQA 16:1, contexto de mais de 1M e suporte nativo a visão e vídeo. [17]
- O README da Magnitude informa IQ3_XXS (11,29 GB, 92,48% Top-1) e IQ2_XXS (8,63 GB, 88,45% Top-1), junto com os arquivos DFlash-2 de 1,88 GB e ViT-G/14 de 1,66 GB. [19]
- Em 21 de dezembro de 2026, não havia avaliações independentes sobre a qualidade de voz em coreano do Muse Realtime Voice nem verificações independentes das métricas GGUF da Magnitude. [12][19]

## Linha do tempo

- 2026-09-08: A Meta apresenta o Muse como agente de IA pessoal nos Estados Unidos. [1][7]
- 2026-11-23: A Meta lança o Muse no Reino Unido. [2]
- 2026-11-24: A Walmart anuncia integração de compras da Black Friday via Walmart Agent Gateway. [3][4]
- 2026-12-07: A Meta lança o Muse em toda a União Europeia para maiores de 18 anos. [6][10]
- 2026-12-17: A Meta apresenta a API speech-to-speech Muse Realtime Voice (US$ 0,02/min, 11 idiomas, incluindo coreano). [12][13][14]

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

## Citar esta página

Mimirwiki. "Meta Muse." Versão 289f731b, 2026-12-21. https://mimirwiki.com/pt/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/pt/wiki/meta-muse](https://mimirwiki.com/pt/wiki/meta-muse)
