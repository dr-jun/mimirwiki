---
title: "GPT-Live-1.2"
subtitle: "Modelo de voz em tempo real da OpenAI com vídeo ao vivo full-duplex nativo e compartilhamento de tela"
canonical_url: https://mimirwiki.com/pt/wiki/gpt-live-1-2
language: pt
page_class: entity
revision_sha256: 216231fe2075205a577e5b400ea5877246caef503a8ec620a90af5366c1da358
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gpt-live-1-2.md
  txt: https://mimirwiki.com/pt/wiki/gpt-live-1-2.txt
  json: https://mimirwiki.com/pt/wiki/gpt-live-1-2.json
  jsonld: https://mimirwiki.com/pt/wiki/gpt-live-1-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-live-1-2
  ko: https://mimirwiki.com/ko/wiki/gpt-live-1-2
  ja: https://mimirwiki.com/ja/wiki/gpt-live-1-2
  zh: https://mimirwiki.com/zh/wiki/gpt-live-1-2
  es: https://mimirwiki.com/es/wiki/gpt-live-1-2
  de: https://mimirwiki.com/de/wiki/gpt-live-1-2
  fr: https://mimirwiki.com/fr/wiki/gpt-live-1-2
  ru: https://mimirwiki.com/ru/wiki/gpt-live-1-2
  it: https://mimirwiki.com/it/wiki/gpt-live-1-2
  hi: https://mimirwiki.com/hi/wiki/gpt-live-1-2
  ar: https://mimirwiki.com/ar/wiki/gpt-live-1-2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gpt-live-1-2](https://mimirwiki.com/pt/wiki/gpt-live-1-2)

# GPT-Live-1.2

> O GPT-Live-1.2 é o modelo conversacional em tempo real da OpenAI, apresentado em 18 de dezembro de 2026, que combina escuta e fala simultâneas com entrada de vídeo ao vivo da câmera ou compartilhamento de tela. Ele alimenta o ChatGPT Voice nos planos pagos, o Codex, o Dots e o endpoint v1/live/sessions da API, com preço de US$ 0,05 por minuto para áudio ativo e US$ 0,07 por minuto com vídeo. O GPT-Live-1.2 Quip, somente de áudio, atende usuários Free e Go.

O GPT-Live-1.2 é um modelo de voz em tempo real lançado pela OpenAI em 18 de dezembro de 2026, com vídeo full-duplex nativo, o que permite ouvir, falar e ver ao mesmo tempo. É o modelo de voz padrão para os planos pagos do ChatGPT, o Codex, o Dots e a API da OpenAI. O GPT-Live-1.2 Quip, somente de áudio, é oferecido aos níveis Free e Go.

**Também conhecido como:** gpt-live-1.2, GPT-Live-1.2 Quip

## Fatos principais

- **Data de lançamento:** 18 de dezembro de 2026 [1]
- **ID do modelo na API:** gpt-live-1.2 [5]
- **Preços de sessão na API:** US$ 0,05/min áudio, US$ 0,07/min vídeo, US$ 0,02/min em espera (em 2026-12-18) [5]
- **Novas vozes:** 15 no ChatGPT (41 no total), 10 na API (40 no total) [1]
- **Avaliação de preparação:** Alta para capacidades biológicas e químicas [2]

## Dados básicos

- **Desenvolvedor:** OpenAI [1]
- **Data de lançamento:** 18 de dezembro de 2026 [1]
- **ID do modelo:** gpt-live-1.2 [5]
- **Predecessor:** GPT-Live-1.1 [2]
- **Variante irmã:** GPT-Live-1.2 Quip (somente áudio, sem API) [2]
- **Modalidades de entrada:** Texto, áudio, vídeo (WebRTC) [5]
- **Modalidades de saída:** Texto, áudio [5]
- **Endpoint da API:** v1/live/sessions [5]
- **Preço da API (por minuto):** US$ 0,05 ativo, US$ 0,07 com vídeo, US$ 0,02 em espera (em 2026-12-18) [5]
- **Vozes do ChatGPT:** 41 vozes em 11 idiomas (+15 novas) [1]
- **Vozes da API:** 40 vozes (+10 novas) [1]
- **Avaliação de bio/quím.:** Alta (frontend independente) [2]

## Arquitetura do GPT-Live-1.2 e vídeo full-duplex

O GPT-Live-1.2 estende a arquitetura de áudio full-duplex do GPT-Live-1 ao vídeo ao vivo, processando continuamente a fala e os quadros de vídeo recebidos enquanto gera respostas faladas.[1] Conforme documentado no cartão de sistema (system card), o GPT-Live-1.2 opera como o modelo de frontend em uma arquitetura de duas partes: o frontend cuida da escuta, da fala e da percepção visual, e delega tarefas que exigem raciocínio mais profundo ou execução de ferramentas a um modelo de backend separado.[2] O modelo de frontend não pode chamar ferramentas diretamente; suas únicas ações são delegar uma solicitação ou encerrar a chamada.[2]

A OpenAI afirma que o GPT-Live-1.2 melhora a separação de falantes e o seguimento de instruções em ambientes ruidosos, lida com sotaques mais consistentes entre idiomas e oferece suporte a orientação baseada em câmera, como montagem de móveis, solução de problemas em eletrodomésticos e tradução de placas de rua ou cardápios.[1][4] O compartilhamento de tela permite que usuários de celular conversem sobre aplicativos, formulários ou configurações visíveis do telefone durante uma chamada de voz.[1] O vídeo ao vivo e o compartilhamento de tela substituem a Voz Avançada (Advanced Voice), que a OpenAI descontinuou no início de dezembro de 2026.[1]

## Planos, plataformas e vozes do GPT-Live-1.2

Em 18 de dezembro de 2026, o GPT-Live-1.2 começa a ser implantado como modelo de voz padrão para usuários dos planos Plus, Pro, Business e Enterprise no ChatGPT, no Codex e nas chamadas de voz do Dots.[1][2][3] O vídeo ao vivo e o compartilhamento de tela do telefone estão disponíveis apenas nos aplicativos do ChatGPT para iOS e Android, e as notas de versão da OpenAI informam que ativar o vídeo não consome as cotas de uso mais rapidamente para usuários Plus, Pro e Business.[2][3]

Usuários Free e Go recebem o GPT-Live-1.2 Quip, uma variante somente de áudio que não é oferecida na API da OpenAI.[2][3] A TechCrunch relatou que organizações, incluindo o aplicativo de assistência visual Be My Eyes, estão testando o GPT-Live-1.2.[4] A OpenAI adicionou 15 novas vozes do ChatGPT em inglês (Reino Unido, Índia, Austrália, Irlanda), árabe egípcio, chinês mandarim, espanhol (Espanha) e turco, elevando o ChatGPT para 41 vozes em 11 idiomas, e adicionou 10 novas vozes da API (incluindo coreano), totalizando 40 vozes da API.[1]

## Integração com a API e preços do GPT-Live-1.2

Os desenvolvedores acessam o GPT-Live-1.2 pelo endpoint `v1/live/sessions`, definindo o modelo da sessão como `gpt-live-1.2`, mantendo as chaves de API do projeto no servidor enquanto transmitem o áudio do microfone e, opcionalmente, o vídeo via WebRTC.[5][6] As orientações de migração observam que aplicativos somente de áudio que migram do GPT-Live-1.1 podem manter a configuração de mídia existente, enquanto clientes com vídeo adicionam um transceptor somente de envio de vídeo antes de criar a oferta WebRTC.[7] Os desenvolvedores podem ajustar a propensão à fala (speech eagerness) para controlar quando o assistente começa a responder durante pausas.[5]

| Estado da sessão | Preço por minuto (em 18/12/2026) | Observações |
| --- | --- | --- |
| Ativa (áudio) | US$ 0,05 | Sessão de áudio full-duplex [5] |
| Ativa com vídeo | US$ 0,07 | Entrada de câmera ou vídeo ao vivo [5] |
| Em espera | US$ 0,02 | Sessão conectada ociosa [5] |

O uso do modelo de backend e de ferramentas é cobrado separadamente da duração da sessão ao vivo.[5] Streaming e chamadas de função (via delegação ao backend) são compatíveis.[2][5]

## Avaliações, segurança e limitações do GPT-Live-1.2

A OpenAI afirma que o GPT-Live-1.2 superou ou empatou com todos os outros modelos avaliados em 4 de 5 benchmarks de vídeo e superou todos os demais modelos avaliados em 4 de 5 benchmarks de voz.[1] Essas classificações refletem o conjunto de avaliação e a metodologia próprios da OpenAI.[1]

Segundo a Estrutura de Preparação (Preparedness Framework) da OpenAI, o GPT-Live-1.2 é avaliado como **Alta** para capacidades biológicas e químicas. É a primeira vez que um modelo GPT-Live atinge o limiar Alta em qualquer categoria.[2] Essa classificação aplica-se estritamente ao modelo de frontend GPT-Live-1.2 independente, com a delegação desativada (superando o limiar indicativo de Alta em Solução de Problemas de Virologia de Seleção Múltipla em 14,7 pontos percentuais, enquanto ficou 0,5 ponto percentual abaixo no GPQA Diamond). O GPT-Live-1.2 Quip é avaliado como abaixo de Alta, e ambos os modelos de frontend estão abaixo de Alta para cibersegurança e autoaperfeiçoamento de IA.[2] Adicionar uma mensagem de sistema de segurança biológica aumentou a taxa de respostas seguras em avaliações com entrada de texto (sem delegação), de 96,9% para 99,5% em solicitações biológicas graves, e de 58,3% para 90,3% em testes de jailbreak graves.[2] A OpenAI observa que a voz em tempo real dificulta a triagem antes da reprodução sem acrescentar latência, e que salvaguardas assíncronas não podem retirar informações já faladas.[2]

A OpenAI também reconhece limitações do vídeo, incluindo a perda de movimentos rápidos, a leitura incorreta de textos pequenos ou a afirmação falsa de que uma etapa ignorada foi concluída.[1] Datas de conclusão da implantação por região e por plano, bem como benchmarks independentes de precisão em condições reais de vídeo, não foram confirmadas em 19 de dezembro de 2026.[1][3][4]

## Perguntas frequentes

### Qual é a diferença entre o GPT-Live-1.2 e o GPT-Live-1.2 Quip?

O GPT-Live-1.2 oferece suporte a áudio full-duplex e vídeo ao vivo, atende os planos pagos do ChatGPT, o Codex e o Dots, e está disponível pela API da OpenAI. O GPT-Live-1.2 Quip é somente de áudio, atende usuários Free e Go no ChatGPT, não está disponível na API e é avaliado abaixo do limiar Alta para capacidades biológicas e químicas. [1][2]

### Quanto custa o GPT-Live-1.2 na API da OpenAI?

Em 18 de dezembro de 2026, a OpenAI cobra no endpoint v1/live/sessions US$ 0,05 por minuto para áudio ativo, US$ 0,07 por minuto para áudio ativo com vídeo e US$ 0,02 por minuto em espera. O uso do modelo de backend e de ferramentas é cobrado separadamente. [5]

### Onde o vídeo ao vivo e o compartilhamento de tela são compatíveis no ChatGPT?

O vídeo da câmera ao vivo e o compartilhamento de tela estão disponíveis nos aplicativos do ChatGPT para iOS e Android nos planos Plus, Pro, Business e Enterprise. A OpenAI afirma que ativar o vídeo não consome as cotas de uso mais rapidamente para usuários Plus, Pro e Business. [1][3]

### Por que a OpenAI classificou o GPT-Live-1.2 como Alta para capacidades biológicas e químicas?

Com a delegação ao backend desativada, o modelo de frontend GPT-Live-1.2 independente superou o limiar indicativo de Alta em Solução de Problemas de Virologia de Seleção Múltipla em 14,7 pontos percentuais, ficando 0,5 ponto percentual abaixo no GPQA Diamond. A OpenAI acrescentou instruções de recusa que elevaram as taxas de respostas seguras nas avaliações de texto, mas reconhece os desafios contínuos das salvaguardas de voz de baixa latência. [2]

## Frases citáveis

- A OpenAI lançou o GPT-Live-1.2, com vídeo ao vivo full-duplex nativo, em 18 de dezembro de 2026. [1][2]
- O GPT-Live-1.2 substitui a Voz Avançada (Advanced Voice), descontinuada, para vídeo ao vivo e compartilhamento de tela nos aplicativos do ChatGPT para iOS e Android em planos pagos. [1][3]
- O GPT-Live-1.2 Quip é uma variante somente de áudio para usuários Free e Go do ChatGPT e não está disponível na API da OpenAI. [2]
- Os preços da API da OpenAI para o gpt-live-1.2 em 18 de dezembro de 2026 são US$ 0,05 por minuto ativo, US$ 0,07 por minuto com vídeo e US$ 0,02 por minuto em espera. [5]
- A OpenAI adicionou 15 novas vozes no ChatGPT (41 no total, em 11 idiomas) e 10 novas vozes na API (40 no total). [1]
- Pela Estrutura de Preparação (Preparedness Framework) da OpenAI, o modelo de frontend GPT-Live-1.2 independente é o primeiro modelo GPT-Live classificado como Alta para capacidades biológicas e químicas. [2]

## Linha do tempo

- 2026-12-18: A OpenAI lança o GPT-Live-1.2, o GPT-Live-1.2 Quip, o cartão de sistema, as novas vozes do ChatGPT e da API e o acesso à API v1/live/sessions. [1][2][3]

## Fontes

1. Introducing GPT-Live-1.2 with full-duplex video. OpenAI. publicado 2026-12-18. https://openai.com/index/introducing-gpt-live-1-2/ (verificado 2026-12-19; tier 3: official site)
2. GPT-Live-1.2 system card. OpenAI Deployment Safety Hub. publicado 2026-12-18. https://deploymentsafety.openai.com/gpt-live-1-2 (verificado 2026-12-19; tier 3: official site)
3. ChatGPT release notes. OpenAI Help Center. publicado 2026-12-18. https://help.openai.com/en/articles/6825453-chatgpt-release-notes (verificado 2026-12-19; tier 3: official site)
4. OpenAI adds live video chat to ChatGPT. TechCrunch. publicado 2026-12-18. https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ (verificado 2026-12-19; tier 2: academic or news)
5. GPT-Live-1.2 Model | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/models/gpt-live-1.2 (verificado 2026-12-19; tier 3: official site)
6. Getting started with GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live?site_locale=en (verificado 2026-12-19; tier 3: official site)
7. Migrate to GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live-migration (verificado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "GPT-Live-1.2." Versão 216231fe, 2026-12-19. https://mimirwiki.com/pt/wiki/gpt-live-1-2
---

Canonical page: [https://mimirwiki.com/pt/wiki/gpt-live-1-2](https://mimirwiki.com/pt/wiki/gpt-live-1-2)
