---
title: "OpenRouter Verified ZDR"
subtitle: "Nível de retenção zero de dados (ZDR) com maiores garantias, sondas canário e inferência criptografada :tee, anunciados pela OpenRouter em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
language: pt
page_class: entity
revision_sha256: 645ae89116acd91319f9a66da655b7c0c74d89f91bf0c35044510cc756c6aefd
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr.jsonld
translations:
  en: https://mimirwiki.com/wiki/openrouter-verified-zdr
  ko: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
  ja: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
  zh: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
  es: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
  de: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
  fr: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  it: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/pt/wiki/openrouter-verified-zdr](https://mimirwiki.com/pt/wiki/openrouter-verified-zdr)

# OpenRouter Verified ZDR

> Após incidentes de processamento de dados por provedores terceirizados em novembro de 2026, a OpenRouter introduziu um modelo de políticas de dados com quatro níveis (em vigor em 24 de dezembro de 2026, segundo publicações da empresa), lançou o Verified ZDR em 127 modelos no primeiro dia (gratuito em todos os planos, por adesão voluntária), ativou sondas canário em 1.436 endpoints, publicou metadados de segurança dos provedores e liberou endpoints de enclave :tee em 16 modelos. Todos os padrões de verificação e contagens são relatados pela própria OpenRouter.

OpenRouter Verified ZDR é um nível de roteamento opcional anunciado pelo roteador de modelos de IA OpenRouter em 21 de dezembro de 2026 que restringe solicitações de API a provedores de inferência com retenção zero de dados (ZDR) que atendem a requisitos além de meras promessas contratuais: seja uma auditoria independente trimestral com base na definição de ZDR da OpenRouter ou a avaliação de segurança de fornecedores da Stripe, combinada com sondas canário automatizadas e impressão digital (fingerprinting).

**Também conhecido como:** Verified ZDR, OpenRouter ZDR, OpenRouter :tee

## Fatos principais

- **Data do anúncio:** 21 de dezembro de 2026 (os quatro níveis entram em vigor em 24 de dezembro de 2026) (em 2026-12-21) [1]
- **Cobertura no primeiro dia:** 127 modelos no Verified ZDR (dado da empresa; alternância gratuita por adesão voluntária em todos os planos) (em 2026-12-21) [1]
- **Caminhos de qualificação:** Auditoria independente trimestral (Modal primeiro) ou avaliação de segurança de fornecedor da Stripe [1]
- **Escopo das sondas canário:** 1.436 endpoints em 88 provedores (contagem pública de ZDR: 1.165 e 1.162 em duas publicações) (em 2026-12-21) [3]
- **Endpoints criptografados :tee:** 16 modelos em 4 provedores (NEAR AI, Chutes, Cohere, Tinfoil); sem fallback (em 2026-12-21) [4]

## Dados básicos

- **Operador:** OpenRouter, Inc. [1]
- **Anunciado em:** 21 de dezembro de 2026 [1]
- **Implantação dos níveis de provedores:** Em vigor em 24 de dezembro de 2026 (4 níveis) [2]
- **Comportamento padrão:** Alternância por adesão voluntária (usuários de ZDR existentes permanecem no ZDR Padrão) [1]
- **Preço:** Gratuito em todos os planos (declaração da OpenRouter) [2]
- **Primeiro provedor com auditoria independente:** Modal (em 2026-12-21) [1]
- **Alternativa de avaliação de segurança:** Avaliação de segurança de fornecedor da Stripe (ex.: Google Vertex, Amazon Bedrock, OpenAI) [1]
- **Total de provedores listados:** 105 provedores de inferência (58 rotulados como retenção zero) (em 2026-12-21) [5]
- **Inferência criptografada (:tee):** Criptografia da OpenRouter até o enclave (não é criptografia ponta a ponta do cliente até o enclave) [4]

## Contexto e implantação de dezembro de 2026

A OpenRouter anunciou o **Verified ZDR** junto com sondas canário, transparência de segurança dos provedores e endpoints de inferência criptografada `:tee` em **21 de dezembro de 2026**, segundo suas publicações oficiais no blog.[1][2][3][4][5] Segundo um resumo independente da explainx.ai, as mudanças seguiram um aviso de incidente da OpenRouter de 22 de novembro de 2026, que relatava que pesquisadores de segurança constataram que alguns provedores terceirizados de inferência haviam comprometido dados ou deixado de cumprir políticas de dados declaradas. A OpenRouter afirmou que as descobertas não indicavam violação da própria OpenRouter e disse ter desligado três provedores e removido 125 endpoints da elegibilidade para ZDR.[7]

A OpenRouter afirma que a maior parte dos detalhes de verificação, o desenho das auditorias e as contagens de implantação refletem o programa próprio da empresa, e não um padrão setorial externo, e observa que o **Verified ZDR** é gratuito em todos os planos como configuração de privacidade opcional.[1][2] Usuários de ZDR existentes não são automaticamente restringidos ao Verified ZDR: eles permanecem no ZDR Padrão (que roteia entre endpoints Padrão e Verificados) até ativarem “Somente Verified ZDR”.[1]

## Níveis de provedores e qualificação para o Verified ZDR

Segundo o anúncio da OpenRouter e o resumo da explainx.ai, a OpenRouter classifica os provedores de inferência em **quatro níveis**, em vigor a partir de **24 de dezembro de 2026**:[2][7]

| Nível | Descrição (segundo a OpenRouter / explainx.ai) |
| --- | --- |
| Provisório | Classificação padrão ou inicial relatada pela explainx.ai[7] |
| Retenção para Segurança | Apenas monitoramento de abuso, nunca usado para treinar modelos (resumo da explainx.ai)[7] |
| ZDR Padrão | Compromisso contratual de retenção zero, além de sondagem canário automatizada e impressão digital[1][7] |
| Verified ZDR | Requisitos do ZDR Padrão mais uma auditoria independente trimestral ou a avaliação de segurança de fornecedor da Stripe[1][2] |

A OpenRouter descreve dois caminhos de qualificação para o **Verified ZDR** (abrangendo **127 modelos no primeiro dia**):[1] - **Auditoria independente trimestral**: a OpenRouter afirma que auditores terceirizados aprovados analisam os compromissos do provedor, diagramas de arquitetura, políticas de retenção, exceções documentadas e o mapeamento completo do fluxo de dados, dos gateways de borda até o mecanismo de inferência. Os provedores pagam diretamente ao auditor (a OpenRouter não cobra taxa), o relatório completo e sem edições vai diretamente para a OpenRouter, e os auditores devem apresentar uma declaração de conflito de interesses de 24 meses. A OpenRouter lista a **Modal** como o primeiro provedor com auditoria independente.[1][2] - **Avaliação de segurança de fornecedor da Stripe**: plataformas de nuvem de grande porte e laboratórios de primeira parte que geralmente não abrem o código de serviço proprietário a auditorias externas (exemplos citados pela OpenRouter: Google Vertex, Amazon Bedrock e [OpenAI](https://mimirwiki.com/pt/wiki/openai)) podem se qualificar ao serem aprovados na avaliação de segurança de fornecedor da Stripe.[1]

## Sondas canário e divulgações de transparência de segurança

A OpenRouter afirma que executa **sondas canário** agendadas, fixadas em endpoints individuais, incorporando armadilhas novas e de uso único (como credenciais de privilégio zero ou links e nomes de host exclusivos) ao tráfego comum.[2][3] Se uma armadilha for acionada após o término de uma resposta, ela deixa um rastro que leva ao endpoint, sinalizando uma violação de ZDR ou um vazamento ou uso indevido em endpoints não ZDR.[2][3] Duas publicações da OpenRouter, divulgadas em 21 de dezembro de 2026, mostram uma pequena discrepância de três endpoints na contagem pública de ZDR:[2][3] - `provider-canary-testing`: "1.436 endpoints em 88 provedores, incluindo todos os **1.165** da lista pública de ZDR."[3] - `securing-the-inference-supply-chain`: "1.436 endpoints em 88 provedores, incluindo todos os **1.162** da lista pública de ZDR."[2]

A OpenRouter também publicou uma visão de **Transparência de Segurança dos Provedores** que abrange **105** provedores de inferência, lançada deliberadamente antes de as divulgações estarem completas:[5] - **64 de 105** listam ao menos um campo de segurança. - **53** listam uma auditoria SOC 2 ou ISO 27001. - **45** listam regiões de subprocessadores e **36** listam regiões de data centers. - **25** listam a data do último teste de penetração. - Entre **58** provedores rotulados como retenção zero, **40** exibem ao menos um campo e **35** listam SOC 2 ou ISO 27001.[5]

## Endpoints :tee com enclaves de hardware e limites de escopo

A OpenRouter lançou slugs de modelo **`:tee`** que roteiam requisições para **ambientes de execução confiável (TEEs)** atestados, em **16 modelos de quatro provedores**: **NEAR AI**, **Chutes**, **Cohere** e **Tinfoil** (incluindo variantes de [DeepSeek](https://mimirwiki.com/pt/wiki/deepseek) V4.1 Flash, GLM 5.1/5.3, Kimi K3/K3.1 Pro, Qwen e Gemma 4).[4]

Limites técnicos importantes documentados pela OpenRouter:[4] - **Não é criptografia ponta a ponta do cliente até o enclave**: a OpenRouter afirma explicitamente que ainda vê as requisições em texto simples antes de selá-las para o enclave atestado. A criptografia cobre o trecho entre a OpenRouter e o enclave do provedor, e não o trecho a partir do dispositivo do usuário.[4] - **Sem fallback**: requisições com `:tee` nunca recorrem a endpoints sem TEE; se nenhum enclave atestado estiver disponível, a chamada falha com erro em vez de ser roteada para outro lugar.[4] - **Sem armazenamento de conteúdo**: a OpenRouter afirma não armazenar o conteúdo de prompts ou respostas de requisições `:tee`.[4]

## Exceções, ferramentas e itens não confirmados

A documentação de ZDR da OpenRouter identifica duas exclusões importantes de escopo:[6] - **Plugins e ferramentas de servidor**: a aplicação de ZDR vale para o roteamento de inferência, não para plugins ou ferramentas de servidor. Quando o ZDR é imposto por configurações da conta ou guardrails, as ferramentas de servidor Web Search e Web Fetch e o plugin Web Search rejeitam o backend Firecrawl.[6] - **Aviso de triagem de CSAM**: um banner de atualização planejada datado de 27 de outubro de 2026 na documentação de ZDR da OpenRouter afirma que a OpenRouter fará a triagem, em trânsito, de todas as requisições de inferência, inclusive o tráfego ZDR, em busca de material de abuso sexual infantil (CSAM), e que o conteúdo sinalizado pode ser retido para revisão humana, denúncia e preservação exigida por lei (embora o aviso afirme que isso não autoriza retenção geral nem treinamento de modelos).[6] - **Aplicação por grupo de modelos**: a documentação lista cinco escopos separados: [Anthropic](https://mimirwiki.com/pt/wiki/anthropic), [OpenAI](https://mimirwiki.com/pt/wiki/openai), Google, SpaceXSI e todos os demais modelos.[6]

Todos os critérios de auditoria, a cobertura dos canários e as alegações de conformidade dos provedores vêm das próprias divulgações da OpenRouter em 21 de dezembro de 2026. Nenhum relatório de auditoria independente de terceiros nem avaliação pública verificando os controles da própria OpenRouter estava disponível nas fontes analisadas.[1][7] Além disso, a explainx.ai citou 17 de dezembro de 2026 como data da publicação da OpenRouter sobre testes e auditorias, enquanto a página da OpenRouter exibe 21 de dezembro de 2026.[2][7]

## Perguntas frequentes

### O que é o OpenRouter Verified ZDR?

O OpenRouter Verified ZDR é um nível de roteamento opcional, anunciado em 21 de dezembro de 2026, que restringe as requisições de API a provedores de retenção zero de dados que passam por uma auditoria independente trimestral com base na definição de ZDR da OpenRouter ou pela avaliação de segurança de fornecedor da Stripe, além da sondagem canário. [1][2]

### O Verified ZDR é ativado por padrão ou é pago?

A OpenRouter afirma que o Verified ZDR é gratuito em todos os planos, mas é opcional, por adesão voluntária. Usuários de ZDR existentes permanecem no ZDR Padrão (roteando para endpoints Padrão e Verificados) até ativarem “Somente Verified ZDR”. [1][2]

### O :tee oferece criptografia ponta a ponta a partir do dispositivo do usuário?

Não. A OpenRouter afirma que ainda vê a requisição em texto simples antes de selá-la para o enclave atestado do provedor. A criptografia se aplica da OpenRouter até o enclave, e as requisições :tee não recorrem a provedores sem TEE. [4]

### O ZDR se aplica a plugins e à triagem de CSAM?

A documentação da OpenRouter afirma que o ZDR se aplica ao roteamento de inferência, e não a plugins ou ferramentas de servidor (por exemplo, o Firecrawl é rejeitado sob aplicação de ZDR). Um aviso de atualização planejada datado de 27 de outubro de 2026 também afirma que todas as requisições, inclusive o tráfego ZDR, serão triadas em trânsito quanto a CSAM, com itens sinalizados retidos quando exigido por lei. [6]

### As alegações de verificação da OpenRouter foram auditadas independentemente por terceiros?

As fontes analisadas até 23 de dezembro de 2026 se baseiam nos anúncios e na documentação da própria OpenRouter. Nenhum relatório de auditoria independente publicado que verifique os controles internos da plataforma da OpenRouter ou a eficácia dos testes canário foi incluído nessas fontes. [1][7]

## Frases citáveis

- A OpenRouter anunciou o Verified ZDR, a sondagem canário, a transparência de segurança dos provedores e a inferência criptografada :tee em 21 de dezembro de 2026, com 127 modelos Verified ZDR no primeiro dia. [1][3][4][5]
- O Verified ZDR exige uma auditoria independente trimestral (com a Modal listada em primeiro lugar) ou a avaliação de segurança de fornecedor da Stripe (exemplos: Google Vertex, Amazon Bedrock, OpenAI). [1]
- A OpenRouter relata sondagem canário em 1.436 endpoints e 88 provedores, listando 1.165 endpoints ZDR públicos em uma publicação e 1.162 em outra, divulgadas no mesmo dia. [2][3]
- Os endpoints :tee foram lançados em 16 modelos da NEAR AI, Chutes, Cohere e Tinfoil, criptografando o tráfego da OpenRouter até o enclave (não a partir do dispositivo do cliente), sem fallback. [4]
- Dos 105 provedores de inferência listados na divulgação de transparência da OpenRouter, 64 listam ao menos um campo de segurança e 53 listam SOC 2 ou ISO 27001; entre os 58 provedores rotulados como ZDR, 40 exibem ao menos um campo e 35 listam SOC 2 ou ISO 27001. [5]
- A documentação de ZDR da OpenRouter afirma que o ZDR se aplica ao roteamento de inferência, e não a plugins ou ferramentas, e inclui um aviso de atualização planejada de 27 de outubro de 2026 sobre a triagem de CSAM em trânsito para todas as requisições, inclusive o tráfego ZDR. [6]

## Linha do tempo

- 2026-10-27: Data do aviso de atualização planejada exibido na documentação de ZDR da OpenRouter sobre a triagem de CSAM em trânsito para todas as requisições de inferência, inclusive o tráfego ZDR. [6]
- 2026-11-22: A OpenRouter publicou um aviso sobre incidentes de processamento de dados envolvendo provedores de inferência terceirizados, desligando três provedores e removendo 125 endpoints da elegibilidade para ZDR (segundo a explainx.ai). [7]
- 2026-12-21: A OpenRouter publicou anúncios apresentando o Verified ZDR, a sondagem canário, a transparência de segurança dos provedores e a inferência criptografada :tee. [1][2][3][4][5]
- 2026-12-24: Data prevista de entrada em vigor do modelo de quatro níveis de políticas de dados de provedores da OpenRouter. [2][7]

## Fontes

1. Introducing Verified ZDR on OpenRouter. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (verificado 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (verificado 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (verificado 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (verificado 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. publicado 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (verificado 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (verificado 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. publicado 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (verificado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "OpenRouter Verified ZDR." Versão 645ae891, 2026-12-23. https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/pt/wiki/openrouter-verified-zdr](https://mimirwiki.com/pt/wiki/openrouter-verified-zdr)
