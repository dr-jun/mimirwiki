---
title: "Claude Opus 5.6 e Claude Sonnet 5.6"
subtitle: "Modelos de linguagem topo de linha e de porte intermediário da Anthropic, lançados com preços por token da API inalterados"
canonical_url: https://mimirwiki.com/pt/wiki/claude-5-6
language: pt
page_class: entity
revision_sha256: 643fbf8939b395437cbcd0b6d27d811cb60d0f7217f164f0f69de8c1c335b3d6
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/claude-5-6.md
  txt: https://mimirwiki.com/pt/wiki/claude-5-6.txt
  json: https://mimirwiki.com/pt/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/pt/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/pt/wiki/claude-5-6](https://mimirwiki.com/pt/wiki/claude-5-6)

# Claude Opus 5.6 e Claude Sonnet 5.6

> Lançados em 21 de dezembro de 2026 nas plataformas da Anthropic, no Claude Duet e no AWS Bedrock, o Opus 5.6 e o Sonnet 5.6 oferecem uma janela de contexto de 1 milhão de tokens com preço padrão fixo por token ($4/$20 e $2/$10 por MTok; 50% de desconto pela Batch API). O Sonnet 5.6 tornou-se o modelo padrão do plano gratuito do claude.ai. Ambos aplicam o pensamento preservado (preserved thinking). O Opus 5.6 está sujeito à retenção de dados de 30 dias para Covered Model (modelo abrangido), e salvaguardas conservadoras de redirecionamento de requisições abrangem cibersegurança, criptografia e pesquisa de pré-treinamento de LLMs.

Claude Opus 5.6 e Claude Sonnet 5.6 são os grandes modelos de linguagem topo de linha e de porte intermediário da Anthropic, lançados em 21 de dezembro de 2026. Mantêm os preços padrão da API da geração 5.5 anterior ($4/$20 e $2/$10 por milhão de tokens) e ampliam as capacidades em programação, pesquisa científica, raciocínio espacial e salvaguardas de segurança.

**Também conhecido como:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## Fatos principais

- **Data de lançamento:** 21 de dezembro de 2026 (em 2026-12-21) [1]
- **Preço da API do Opus 5.6:** $4 de entrada / $20 de saída por MTok [3]
- **Preço da API do Sonnet 5.6:** $2 de entrada / $10 de saída por MTok [3]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (1º) / Sonnet 5.6: 59 (em 2026-12-22) [7]
- **Janela de contexto:** 1 milhão de tokens a preço padrão [3]

## Dados básicos

- **Modelos:** Claude Opus 5.6 e Claude Sonnet 5.6 [1]
- **Desenvolvedor:** Anthropic [1]
- **Data de lançamento:** 21 de dezembro de 2026 [1]
- **IDs no AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Modo rápido do Opus 5.6:** $8 / $40 por MTok (até 2,5x mais rápido, GCP) [1]
- **Desconto da Batch API:** 50% de desconto em tokens de entrada e de saída [3]
- **Retenção do Opus 5.6:** Retenção de segurança de 30 dias para Covered Model [6]
- **Modelo padrão do plano gratuito:** Claude Sonnet 5.6 no claude.ai [1]

## Visão geral e lançamento do Claude Opus 5.6 e do Claude Sonnet 5.6

Em 21 de dezembro de 2026, a Anthropic lançou simultaneamente o **Claude Opus 5.6** (topo de linha) e o **Claude Sonnet 5.6** (porte intermediário) no claude.ai, na API da Claude Platform, no **Claude Duet** e no Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` e `global.anthropic.claude-sonnet-5-6`).[1][2] A Anthropic tornou o **Sonnet 5.6** o novo modelo padrão do **plano gratuito** do claude.ai e introduziu o **Claude 3D Builds**, um novo tipo de artefato que usa o raciocínio espacial aprimorado para criar e refinar modelos 3D a partir de prompts em linguagem natural.[1][7]

Junto com o lançamento, a Anthropic anunciou uma promoção de fim de ano que oferece até o dobro dos limites de uso nos planos Pro, Max, Ultra, Team e Enterprise com assentos elegíveis, de 21 de dezembro de 2026 a 3 de janeiro de 2027, até as 16h (horário do Pacífico, PT) (para contas criadas antes de 21 de dezembro às 10h PT), além de uma redefinição única e gratuita de uso, resgatável até 24 de dezembro.[1]

## Preços, retenção e mudanças na API do Claude 5.6

Os preços padrão da API por token permanecem inalterados em relação à geração 5.5, inclusive em toda a **janela de contexto de 1 milhão de tokens** (cobrada à mesma taxa por token acima de 200 mil tokens).[3][7] O **Claude Opus 5.6** custa **$4 por milhão de tokens de entrada** e **$20 por milhão de tokens de saída**, enquanto o **Claude Sonnet 5.6** custa **$2 de entrada** e **$10 de saída**.[3] A **Batch API** assíncrona aplica um **desconto de 50%** sobre tokens de entrada e de saída.[3] Um **modo rápido** opcional para o Opus 5.6 roda até 2,5x mais rápido, a **$8 de entrada / $40 de saída por milhão de tokens** (disponível no Google Cloud no lançamento e chegando à Claude Platform nativa; incompatível com a Batch API).[1][3]

Dois detalhes técnicos de migração afetam os desenvolvedores. Primeiro, o **guia de migração** da Anthropic para `claude-sonnet-5-6` observa que o pensamento não pode ser desativado, que o esforço padrão passa de `high` para `medium` e que edições em turnos anteriores da conversa retornam erros por padrão, além de verificações de **pensamento preservado (preserved thinking)** em blocos de pensamento anteriores.[4][5] Segundo, a Anthropic classifica o **Claude Opus 5.6** como **Covered Model** (modelo abrangido) pela sua política de segurança de 9 de junho de 2026, exigindo **retenção de 30 dias** de prompts e saídas em todas as plataformas (os planos de consumo web, desktop e mobile já tinham retenção e não são afetados).[6]

## Benchmarks e capacidades do Claude 5.6

Nos dados de benchmark citados pelo AI Times (com referência ao Artificial Analysis Intelligence Index, **AAII v5.1**, com esforço de raciocínio máximo), o **Claude Opus 5.6** ficou em primeiro lugar com **65 pontos**, à frente do Claude Fable 5.2 (62), do GPT-6.3 Astra (61) e do Opus 5.5 (55).[7] O **Claude Sonnet 5.6** subiu 7 pontos em relação ao Sonnet 5.5 (52), chegando a **59 pontos** e empatando com o Google Gemini 4 Neon.[7] O AI Times também relatou que o Opus 5.6 liderou o índice de agentes de programação do Artificial Analysis (60 pontos, contra 59 do Gemini 4 Neon e 58 do Opus 5.5), elevou o **FrontierPhysics** de 24% para 34% e reduziu as alucinações do **AA-Omniscience** de 50% para 31%, enquanto ficou atrás do Gemini 4 Neon no AutomationBench 1.5 (63% contra 71%).[7]

Nas tabelas publicadas pela Anthropic, o Opus 5.6 obteve **73,0%** no Terminal-Bench 4.1 e **79,3%** no Terminal-Bench-Science 0.1 (ante 58,7%, superando por pouco o GPT-6.3 Astra, com 78,9%).[1][7] A Anthropic observou que, no Claude Code, o Opus 5.6 pode custar cerca de 10% a mais com as configurações padrão, pois carrega mais ferramentas no contexto, enquanto o Sonnet 5.6 com esforço baixo (Low) reduz o custo e supera o Sonnet 5.5.[1] O AI Times acrescentou que o Sonnet 5.6 identificou 94% dos erros plantados intencionalmente em um teste com documento de 540 páginas (contra 65% de seu antecessor).[7]

## Salvaguardas do Claude 5.6 e itens não confirmados

Com base em um post de política de 18 de dezembro de 2026 do cofundador e Responsible Scaling Officer Sam McCandlish, a Anthropic aplica salvaguardas ampliadas que bloqueiam a **pesquisa de pré-treinamento de modelos de linguagem grandes (LLM)** a partir do Opus 5.6, somadas a ajustes de treinamento desde o Fable 5.2 destinados a impedir que as capacidades de P&D de LLMs avancem substancialmente além do Opus 5.5.[8] A engenharia de software comum e o aprendizado de máquina não baseado em LLMs (como sistemas de recomendação ou prevenção a fraudes) não são alvo.[8] No lançamento, a Anthropic observou que as salvaguardas que abrangem cibersegurança, pesquisa de IA restrita e criptografia geralmente **redirecionam certas requisições para um modelo anterior** e reconheceu que são conservadoras e podem gerar falsos positivos no início.[1]

Até 22 de dezembro de 2026, o acesso direto ao artigo de lançamento original do Artificial Analysis retornou HTTP 404 durante a verificação; por isso, o AAII v5.1 e as comparações de custo por tarefa se baseiam no relato do AI Times que cita o Artificial Analysis.[7] As taxas reais de falsos positivos do bloqueio de pré-treinamento em tarefas limítrofes de ajuste fino ou pesquisa, bem como a data exata em que o modo rápido chegará à Claude Platform nativa, permanecem não confirmadas nas fontes citadas.[1][8]

## Perguntas frequentes

### Quando o Claude Opus 5.6 e o Claude Sonnet 5.6 foram lançados?

A Anthropic lançou os dois modelos simultaneamente em 21 de dezembro de 2026 no claude.ai, na API da Claude Platform, no Claude Duet e no AWS Bedrock. [1][2]

### Quanto custam o Claude Opus 5.6 e o Sonnet 5.6 na API?

Os preços padrão não mudaram em relação à 5.5: o Opus 5.6 custa $4 por milhão de tokens de entrada e $20 por milhão de tokens de saída, e o Sonnet 5.6 custa $2 de entrada e $10 de saída em toda a janela de contexto de 1 milhão de tokens. A Batch API oferece 50% de desconto sobre tokens de entrada e de saída. [3]

### Qual é agora o modelo padrão do plano gratuito do claude.ai?

O Claude Sonnet 5.6 é o novo modelo padrão do plano gratuito do claude.ai. [1]

### O Claude Opus 5.6 exige retenção de dados de 30 dias na API?

Sim. A Anthropic classifica o Claude Opus 5.6 como Covered Model (modelo abrangido) pela sua política de segurança de 9 de junho de 2026, exigindo retenção de 30 dias de prompts e saídas em toda plataforma em que for oferecido. [6]

### Quais salvaguardas de pesquisa em IA se aplicam ao Opus 5.6?

A partir do Opus 5.6, a Anthropic bloqueia a pesquisa de pré-treinamento de LLMs e redireciona certas requisições de cibersegurança, pesquisa de IA restrita e criptografia para um modelo anterior. Programação geral e aprendizado de máquina não baseado em LLMs não são alvo. [1][8]

## Frases citáveis

- A Anthropic lançou o Claude Opus 5.6 e o Claude Sonnet 5.6 em 21 de dezembro de 2026 nas plataformas da Anthropic, no Claude Duet e no AWS Bedrock. [1][2]
- O preço padrão da API é $4/$20 por milhão de tokens para o Opus 5.6 e $2/$10 para o Sonnet 5.6 em toda a janela de contexto de 1 milhão de tokens, com 50% de desconto pela Batch API. [3]
- O modo rápido do Opus 5.6 roda até 2,5x mais rápido, a $8 de entrada e $40 de saída por milhão de tokens, no Google Cloud. [1]
- Segundo o AI Times, citando o AAII v5.1, o Opus 5.6 obteve 65 (1º) e o Sonnet 5.6 obteve 59, empatando com o Gemini 4 Neon. [7]
- O Claude Opus 5.6 é classificado como Covered Model, sujeito à retenção de segurança de prompts e saídas por 30 dias em todas as plataformas. [6]
- A partir do Opus 5.6, a Anthropic aplica salvaguardas que bloqueiam a pesquisa de pré-treinamento de LLMs e redirecionam requisições sinalizadas de cibersegurança, criptografia e pesquisa de IA para um modelo anterior. [1][8]

## Linha do tempo

- 2026-06-09: Entra em vigor a política de retenção de dados de 30 dias da Anthropic para Covered Models. [6]
- 2026-12-18: A Anthropic anuncia salvaguardas ampliadas que bloqueiam a pesquisa de pré-treinamento de LLMs a partir do próximo modelo Opus. [8]
- 2026-12-21: Claude Opus 5.6 e Claude Sonnet 5.6 são lançados na Anthropic, no Claude Duet e no AWS Bedrock. [1][2]
- 2027-01-03: Término previsto da promoção de fim de ano da Anthropic com limite de uso dobrado (16h PT). [1]

## Fontes

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publicado 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (verificado 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. publicado 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (verificado 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (verificado 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (verificado 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (verificado 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (verificado 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). publicado 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (verificado 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. publicado 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (verificado 2026-12-22; tier 3: official site)

## Citar esta página

Mimirwiki. "Claude Opus 5.6 e Claude Sonnet 5.6." Versão 643fbf89, 2026-12-22. https://mimirwiki.com/pt/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/pt/wiki/claude-5-6](https://mimirwiki.com/pt/wiki/claude-5-6)
