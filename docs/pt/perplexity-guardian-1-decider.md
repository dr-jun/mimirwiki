---
title: "Perplexity Guardian 1 Decider"
subtitle: "Modelo de decisão de cibersegurança que avalia registros e sessões de agentes de IA em busca de violações de política"
canonical_url: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
language: pt
page_class: entity
revision_sha256: 0d57d1316ade038b575fb6e019a6d1054a799a23ffd497dcb21405232c0019a6
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> Lançado em meados de dezembro de 2026 (changelog da API: 15 de dezembro; cobertura pública do anúncio: 16 de dezembro), o Guardian 1 Decider analisa registros, sessões de agentes, atividade de endpoints, mensagens de phishing e riscos de injeção de prompt em uma janela de contexto de 262.144 tokens. Custa US$ 0,02 por milhão de tokens de entrada, com saída gratuita, e funciona em POST /v1/decisions ou na API de Lote assíncrona. Avaliações autorreportadas mostram AUPRC de 0,9229 em um conjunto interno de 5.463 casos e AUPRC médio de 0,8136 em 48 benchmarks externos, sem nenhum testador externo pré-lançamento identificado.

O Perplexity Guardian 1 Decider (ID do modelo: guardian-1-decider) é um modelo de decisão de cibersegurança disponibilizado pela API de Decisões da Perplexity. Em vez de gerar texto, ele avalia registros, sessões de agentes de IA ou conteúdo não confiável em relação a perguntas de política em linguagem simples e retorna probabilidades calibradas.

**Também conhecido como:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## Fatos principais

- **ID do modelo e alias:** guardian-1-decider / guardian-decider-latest [1]
- **Datas de lançamento na API:** 15 de dez. de 2026 (changelog); 16 de dez. (cobertura da imprensa) (em 2026-12-16) [2]
- **Preço:** US$ 0,02 por 1 milhão de tokens de entrada (saída gratuita) [1]
- **Janela de contexto:** 262.144 tokens (256K) [1]
- **Avaliação baseada em SecDetect:** AUPRC de 0,9229 (5.463 casos, autorreportado) [8]

## Dados básicos

- **Nome:** Guardian 1 Decider [1]
- **Desenvolvedor:** Perplexity AI [1]
- **ID do modelo:** guardian-1-decider [1]
- **Alias contínuo:** guardian-decider-latest [1]
- **Endpoint:** POST /v1/decisions (API síncrona e API de Lote) [1]
- **Janela de contexto:** 262.144 tokens (estado + 1 pergunta) [1]
- **Tipos de pergunta:** noul, choice (até 255), score (até 10); sem locate [1]
- **Preço:** US$ 0,02 por 1 milhão de tokens de entrada; saída gratuita [1]

## Visão geral e lançamento do Perplexity Guardian 1 Decider

O Perplexity Guardian 1 Decider é o primeiro modelo da família de cibersegurança Perplexity Guardian e roda na API de Decisões da Perplexity (`POST /v1/decisions`).[1][8] O changelog da API da Perplexity lista o suporte a `guardian-1-decider` a partir de 15 de dezembro de 2026, enquanto a VentureBeat e a TMC Insight relatam o anúncio público da Perplexity em 16 de dezembro de 2026.[2][7][8] Diferentemente dos modelos generativos de chat, um modelo de decisão retorna pontuações numéricas tipadas em vez de prosa, o que permite que pipelines de software comparem probabilidades com limites fixos.[1][3]

Seus usos principais documentados abrangem cinco tarefas de triagem de segurança: verificação de injeção de prompt em páginas da web ou saídas de ferramentas, auditoria de sessões de agentes de IA em relação a declarações de política, registros de auditoria de nuvem e identidade, árvores de processos de endpoints e comandos de shell, e verificação de mensagens de phishing recebidas.[1] A Perplexity recomenda que equipes que implantam portões baseados em limites fixem `guardian-1-decider` em vez do alias contínuo `guardian-decider-latest`, pois as distribuições de probabilidade podem mudar entre versões.[1] A VentureBeat observou que, entre seis lançamentos de segurança de IA analisados no fim de 2026, o Guardian foi o único oferecido por meio de uma API de autoatendimento.[7]

## API, preços e implantação do Perplexity Guardian 1 Decider

O Guardian 1 Decider aceita strings, objetos JSON ou arrays como `state`, incluindo imagens, com uma janela de contexto de **262.144 tokens (256K)** que cobre o estado e uma pergunta; solicitações acima desse limite falham com HTTP 400.[1] Os formatos de pergunta compatíveis são `noul` (sim/não com probabilidade de 0 a 1), `choice` (até 255 opções) e `score` (até 10 níveis ordenados).[1][3] Ele não oferece suporte a perguntas `locate` de extração de trechos e retorna HTTP 400 com `"Locate is not enabled for this model"` quando elas são solicitadas.[1][2] Chamadas síncronas aceitam `mode: "web_grounding"`, e os padrões do guia de início rápido da API de Decisões padrão se aplicam.[1][4]

O preço hospedado é de **US$ 0,02 por milhão de tokens de entrada**, com saída gratuita e sem taxa por solicitação, igual ao de `pplx-decider-v1.3`.[1][8] Para tarefas assíncronas, como reprocessamento de registros ou auditorias noturnas de sessões, a API de Lote aceita arquivos JSONL com até 50.000 solicitações a `/v1/decisions` (768.000 bytes por linha, excluindo imagens inline), com conclusão alvo em 24 horas; `mode` não é suportado no modo lote, e há um limite documentado de 10 solicitações por segundo.[1][2][5] Em contraste, a ferramenta local da barra de menus da Perplexity, **Decider for Mac**, roda o modelo de uso geral de 4B `pplx-decider-flash-v1.2` em `http://127.0.0.1:8080/v1/decisions`, e não o Guardian 1 Decider (e o `pplx-decider-flash-v1.2` na API hospedada está programado para ser descontinuado em 28 de dezembro de 2026).[2][6]

## Benchmarks e economia da triagem do Perplexity Guardian 1 Decider

Na avaliação autorreportada pela Perplexity, com 5.463 casos contendo 2.342 violações de política, o Guardian 1 Decider atingiu **AUPRC de 0,9229** (área sob a curva precisão-revocação), à frente do `pplx-decider-v1.3` (0,8736) e do Jev 1.14 (0,8164).[8] O post do blog da Perplexity se referiu a todo o conjunto de 5.463 casos como SecDetect, mas um porta-voz da empresa disse à VentureBeat que ele combina 4.463 casos internos do SecDetect com 1.000 casos do BrowseSafe++.[7] Com falsos positivos limitados a 1%, o Guardian detectou 806 de 2.342 violações (34,4%); com taxa de falsos positivos de 5%, detectou 1.759 (75,1%).[7][8] Em 48 benchmarks externos de segurança executados pela Perplexity, os resultados foram bem mais próximos: o Guardian teve AUPRC médio de **0,8136**, contra 0,8120 do Claude Haiku 5.5 e 0,8063 do Decider v1.3.[7][8]

A Perplexity também publicou projeções internas de custo de triagem para 30 dias, com base em quase 11 bilhões de tokens de entrada em cerca de 460.000 solicitações offline executadas entre 10 de novembro e 3 de dezembro de 2026: **US$ 136** para o Decider Flash v1.3, **US$ 272** para o Guardian 1 Decider e o Decider v1.3, **US$ 572** para o Jev 1.14, **US$ 1.362** para o Claude Haiku 5.5 e **US$ 27.235** para o Claude Sonnet 5.5 (excluindo custos de revisão humana e de investigação posterior).[8] A Perplexity afirmou que triar mais de 250.000 sessões de agentes custaria aproximadamente US$ 217, e que sua triagem interna sinalizou 14.513 chamadas que levaram a 225 atualizações de regras de detecção mescladas, reduzindo em 90% o volume de alertas da regra mais ruidosa.[8]

## Limitações e itens não confirmados do Perplexity Guardian 1 Decider

Revisores independentes destacaram lacunas de transparência em relação aos testes e à governança da implantação. A VentureBeat relatou que, embora um porta-voz da Perplexity tenha dito que consultores, parceiros e colaboradores externos testaram o Guardian antes do lançamento, a Perplexity não identificou nenhum testador externo pré-lançamento, e seu benchmark interno SecDetect não tem data de publicação anunciada.[7] A TMC Insight também alertou que o preço baixo de inferência não considera os custos de triagem por analistas e aconselhou líderes de segurança a revisar o tratamento de registros sensíveis (como tokens, senhas e dados pessoais) antes de transmitir registros de produção a uma API hospedada.[8]

Até 21 de dezembro de 2026, a arquitetura do modelo base subjacente, a contagem de parâmetros, a composição dos dados de treinamento e as reproduções independentes por terceiros das pontuações de benchmark da Perplexity não foram divulgadas na documentação nem nas fontes de notícias analisadas.[1][7][8]

## Perguntas frequentes

### O que é o Perplexity Guardian 1 Decider?

É um modelo de decisão de cibersegurança oferecido pela API de Decisões da Perplexity (POST /v1/decisions), que avalia registros, sessões de agentes de IA ou conteúdo não confiável em perguntas de sim/não, de escolha ou de pontuação em linguagem simples, e retorna probabilidades em vez de texto gerado. [1][3]

### Quanto custa o Guardian 1 Decider e qual é o limite de contexto?

Custa US$ 0,02 por milhão de tokens de entrada, com saída gratuita e sem taxa por solicitação. Sua janela de contexto é de 262.144 tokens (256K), cobrindo a entrada de estado mais uma pergunta. [1]

### O Guardian 1 Decider oferece suporte a perguntas locate ou roda no Decider for Mac?

Não nos dois casos. O Guardian 1 Decider retorna HTTP 400 para perguntas locate de extração de trechos, e o Decider for Mac roda localmente o modelo separado pplx-decider-flash-v1.2 de 4B, e não o Guardian 1 Decider. [1][6]

### Como o Guardian 1 Decider se saiu nos benchmarks?

Nas avaliações executadas pela própria Perplexity, obteve AUPRC de 0,9229 em um conjunto de 5.463 casos (4.463 do SecDetect mais 1.000 do BrowseSafe++, segundo um porta-voz citado pela VentureBeat) e AUPRC médio de 0,8136 em 48 benchmarks externos, muito próximo do 0,8120 do Claude Haiku 5.5. [7][8]

### As avaliações do Guardian 1 Decider foram verificadas de forma independente?

Não. Segundo a VentureBeat, até 18 de dezembro de 2026 não havia nenhum testador externo pré-lançamento identificado nem reprodução por terceiros, e o SecDetect não tem data de publicação anunciada. [7]

## Frases citáveis

- O changelog da API da Perplexity adicionou o suporte a guardian-1-decider a partir de 15 de dezembro de 2026, enquanto a VentureBeat e a TMC Insight relataram o anúncio público em 16 de dezembro de 2026. [2][7][8]
- O Guardian 1 Decider custa US$ 0,02 por milhão de tokens de entrada, com saída gratuita, e tem uma janela de contexto de 262.144 tokens. [1]
- O Guardian 1 Decider responde a perguntas noul, choice (até 255 opções) e score (até 10 níveis), e rejeita perguntas locate com HTTP 400. [1][2]
- Na avaliação da Perplexity com 5.463 casos (2.342 violações), o Guardian 1 Decider atingiu AUPRC de 0,9229, detectando 34,4% das violações com 1% de FPR e 75,1% com 5% de FPR. [7][8]
- Em 48 benchmarks externos de segurança executados pela Perplexity, o Guardian 1 Decider teve AUPRC médio de 0,8136, contra 0,8120 do Claude Haiku 5.5. [7][8]
- A Perplexity não identificou nenhum testador externo pré-lançamento para o Guardian 1 Decider, e o SecDetect não tem data de publicação anunciada. [7]

## Linha do tempo

- 2026-11-10: Início da janela de carga de trabalho de triagem offline interna da Perplexity (até 3 de dezembro), usada nas projeções de custo. [8]
- 2026-12-15: O changelog da API da Perplexity registra a disponibilidade de guardian-1-decider na API de Decisões. [2]
- 2026-12-16: A VentureBeat e a TMC Insight relatam o anúncio público do Guardian 1 Decider pela Perplexity. [7][8]
- 2026-12-18: A VentureBeat publica uma análise comparativa de seis modelos de segurança de IA, destacando a API de autoatendimento do Guardian e os testadores não identificados. [7]
- 2026-12-28: Data programada para a descontinuação da versão hospedada do pplx-decider-flash-v1.2 (sem relação com o Guardian 1 Decider). [2]

## Fontes

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (verificado 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. publicado 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (verificado 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (verificado 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (verificado 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (verificado 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (verificado 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. publicado 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (verificado 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. publicado 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (verificado 2026-12-21; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Perplexity Guardian 1 Decider." Versão 0d57d131, 2026-12-21. https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider)
