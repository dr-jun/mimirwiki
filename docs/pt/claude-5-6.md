---
title: "Claude Opus 5.6 e Claude Sonnet 5.6"
subtitle: "Modelos de linguagem carro-chefe e intermediário da Anthropic lançados com preços de tokens de API inalterados"
canonical_url: https://mimirwiki.com/pt/wiki/claude-5-6
language: pt
page_class: entity
revision_sha256: abd44cf81b66dcd9d7255370b05cbf24e09112c07dbe0e18824a6192e5cb09be
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

> Lançados em 21 de dezembro de 2026 nas plataformas da Anthropic, no Claude Duet e no AWS Bedrock, o Opus 5.6 e o Sonnet 5.6 suportam uma janela de contexto de 1 milhão de tokens com tarifas fixas por token (US$ 4/US$ 20 e US$ 2/US$ 10 por MTok; 50% de desconto via Batch API). Ambos adotam o Structured Outputs v2, que não garante mais correspondência de esquema e utiliza o motivo de parada `schema_enforcement_failed` (HTTP 200 na API do Claude; erro 400 no Bedrock por enquanto). O Opus 5.6 também exige retenção de 30 dias como Modelo Coberto (Covered Model).

O Claude Opus 5.6 e o Claude Sonnet 5.6 são os grandes modelos de linguagem carro-chefe e intermediário da Anthropic, lançados em 21 de dezembro de 2026. Eles mantêm os preços padrão de API da geração 5.5 anterior (US$ 4/US$ 20 e US$ 2/US$ 10 por milhão de tokens), ao mesmo tempo em que introduzem capacidades expandidas de programação, científicas e espaciais, juntamente com o Structured Outputs v2.

**Também conhecido como:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6, Structured Outputs v2

## Fatos principais

- **Data de lançamento:** 21 de dezembro de 2026 (em 2026-12-21) [1]
- **Preço da API do Opus 5.6:** US$ 4 entrada / US$ 20 saída por MTok [3]
- **Preço da API do Sonnet 5.6:** US$ 2 entrada / US$ 10 saída por MTok [3]
- **Structured Outputs v2:** schema_enforcement_failed (API 200 / Bedrock 400) (em 2026-12-21) [9]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (1º) / Sonnet 5.6: 59 (em 2026-12-22) [7]

## Dados básicos

- **Modelos:** Claude Opus 5.6 e Claude Sonnet 5.6 [1]
- **Desenvolvedora:** Anthropic [1]
- **Data de lançamento:** 21 de dezembro de 2026 [1]
- **IDs no AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Modo rápido do Opus 5.6:** US$ 8 / US$ 40 por MTok (velocidade até 2,5x maior, GCP) [1]
- **Desconto da Batch API:** 50% de desconto nos tokens de entrada e saída [3]
- **Structured Outputs v2:** Sem garantia de esquema; schema_enforcement_failed [9]
- **Retenção do Opus 5.6:** Retenção de segurança de 30 dias para Modelo Coberto (Covered Model) [6]
- **Padrão do plano gratuito:** Claude Sonnet 5.6 no claude.ai [1]

## Visão geral e lançamento do Claude Opus 5.6 e Claude Sonnet 5.6

Em 21 de dezembro de 2026, a Anthropic lançou simultaneamente o **Claude Opus 5.6** (carro-chefe) e o **Claude Sonnet 5.6** (intermediário) no claude.ai, na API da Claude Platform, no **Claude Duet** e no Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` e `global.anthropic.claude-sonnet-5-6`).[1][2] A Anthropic tornou o **Sonnet 5.6** o novo modelo padrão para o **plano gratuito (Free plan)** do claude.ai e introduziu o **Claude 3D Builds**, um novo tipo de artefato que aproveita o raciocínio espacial aprimorado para criar e refinar modelos 3D a partir de prompts em linguagem natural.[1][7]

Junto com o lançamento, a Anthropic anunciou uma promoção de fim de ano oferecendo até o dobro dos limites de uso em planos qualificados Pro, Max, Ultra, Team e Enterprise baseados em assentos, de 21 de dezembro de 2026 até 3 de janeiro de 2027 às 16h PT (para contas criadas antes de 21 de dezembro às 10h PT), além de uma redefinição gratuita e única de uso resgatável até 24 de dezembro.[1]

## Preços, retenção e alterações de API do Claude 5.6

Os preços padrão dos tokens de API permanecem inalterados em relação à geração 5.5, inclusive em toda a **janela de contexto de 1 milhão de tokens** (cobrada na mesma tarifa por token acima de 200 mil tokens).[3][7] O **Claude Opus 5.6** custa **US$ 4 por milhão de tokens de entrada** e **US$ 20 por milhão de tokens de saída**, enquanto o **Claude Sonnet 5.6** custa **US$ 2 na entrada** e **US$ 10 na saída**.[3] A **Batch API** assíncrona aplica um **desconto de 50%** tanto nos tokens de entrada quanto nos de saída.[3] Um **modo rápido (fast mode)** opcional para o Opus 5.6 executa até 2,5x mais rápido por **US$ 8 na entrada / US$ 40 na saída por milhão de tokens** (disponível no Google Cloud no lançamento e chegando em breve à Claude Platform nativa; incompatível com a Batch API).[1][3]

Diversos detalhes de migração afetam os desenvolvedores que atualizam para o Claude 5.6. O **guia de migração** da Anthropic para `claude-sonnet-5-6` observa que o pensamento (thinking) não pode ser desativado, o esforço padrão muda de `high` para `medium`, edições em turnos de conversa anteriores retornam erros por padrão e verificações de **pensamento preservado (preserved thinking)** se aplicam a blocos de pensamento anteriores.[4][5] Separadamente, uma entrada no registro de alterações de 21 de dezembro de 2026 aponta que os **resumos de pensamento não são mais transmitidos por streaming** no Opus 5.6 e no Sonnet 5.6; cada resumo chega de uma só vez após a conclusão do raciocínio.[4][9] Além disso, a Anthropic designa o **Claude Opus 5.6** como um **Modelo Coberto (Covered Model)** sob sua política de segurança de 9 de junho de 2026, exigindo **retenção de 30 dias** de prompts e saídas em todas as plataformas (os planos de consumidor para web, desktop e dispositivos móveis já possuíam retenção e não são afetados).[6]

## Mudança incompatível do Structured Outputs v2 no Claude 5.6

Em 21 de dezembro de 2026, a Anthropic anunciou o **Structured Outputs v2** como uma mudança incompatível (breaking change) para o **Claude Opus 5.6** e o **Claude Sonnet 5.6**, abrangendo tanto **saídas JSON** quanto **uso estrito de ferramentas (`strict: true`)**.[9] Diferentemente das gerações anteriores, a API **não garante mais** que uma resposta corresponda ao esquema JSON fornecido; nos raros casos em que não consegue corresponder, ela termina com o novo motivo de parada **`schema_enforcement_failed`**.[9][11]

| Plataforma ou recurso | Comportamento em incompatibilidade de esquema | Notas de cobrança e nova tentativa |
| --- | --- | --- |
| API do Claude (direta) | **HTTP 200** (não é um erro); `stop_reason: "schema_enforcement_failed"`, `stop_details: null`; entregue via `message_delta` em streams; `content` pode estar vazio ou truncado [11] | Cobrado pela resposta; os SDKs oficiais **não** tentam novamente de forma automática [10][11] |
| Amazon Bedrock | **Erro 400** ("por enquanto"), ou stream terminando em erro; o JSON 400 informa "the response could not be completed to match the schema" (erros de stream podem omitir o motivo) [9][11] | Tratar tanto o motivo de parada quanto o erro 400 [9] |
| Resultados da Batch API | O tipo de resultado é **`succeeded`** [11] | Verificar `stop_reason` dentro de cada resultado antes de fazer o parsing [11] |
| Compatibilidade com SDK da OpenAI | `finish_reason` mapeia para **`length`** [11] | Mesmo valor usado ao atingir o limite de tokens [11] |
| Tópicos de mensagens (threads) | A resposta pode permanecer no tópico [11] | Iniciar um novo tópico sem a mensagem com falha [11] |

O guia de solução de problemas da Anthropic instrui os desenvolvedores a fazer o parsing de JSON apenas quando `stop_reason` for `end_turn` (selecionando o último bloco `text`) e a executar ferramentas estritas apenas em `tool_use`, observando que chamadas de ferramentas estritas sem correspondência e chamadas subsequentes são omitidas, enquanto chamadas anteriores podem permanecer.[11] Em um resultado `schema_enforcement_failed`, os desenvolvedores devem descartar a resposta e tentar novamente a partir do código da aplicação, reconhecendo que **ferramentas de servidor já podem ter sido executadas e podem rodar novamente** na nova tentativa.[11] Auxiliares dos SDKs oficiais, como `parse()` e auxiliares de stream, lançam `pydantic.ValidationError` (Python) ou `AnthropicError` (TypeScript) em JSON truncado sem nomear o motivo de parada.[11] A documentação oficial também aconselha reservar cerca do dobro da saída esperada em `max_tokens` (incluindo pensamento), marcar valores potencialmente ausentes como obrigatórios e anuláveis (`{"type": "null"}` em `anyOf`), descartar chamadas de ferramentas transmitidas por stream sem `content_block_stop` e aumentar tempos limite curtos de inatividade, pois eventos `ping` de streaming e partes da saída podem ter **até 30 segundos de intervalo**.[4][10][11]

Em contrapartida, o **Claude Mythos Preview e modelos de versão 5.5 ou inferior** **não** retornam `schema_enforcement_failed`.[12] A documentação oficial observa que esses modelos anteriores podem alterar a capitalização de `enum`/`const`, ignorar propriedades opcionais listadas antes das obrigatórias, transmitir em fragmentos menores e aceitar palavras-chave fora do padrão, como `nullable` do OpenAPI (que modelos posteriores rejeitam com erro).[12]

## Benchmarks e capacidades do Claude 5.6

Em relatórios de benchmark citados pelo AI Times (fazendo referência ao Artificial Analysis Intelligence Index, **AAII v5.1**, no esforço máximo de raciocínio), o **Claude Opus 5.6** ficou em primeiro lugar com **65 pontos**, à frente do Claude Fable 5.2 (62), GPT-6.3 Astra (61) e Opus 5.5 (55).[7] O **Claude Sonnet 5.6** subiu 7 pontos em relação ao Sonnet 5.5 (52), alcançando **59 pontos** e empatando com o Google Gemini 4 Neon.[7] O AI Times também informou que o Opus 5.6 liderou o índice de agentes de programação da Artificial Analysis (60 pontos contra 59 do Gemini 4 Neon e 58 do Opus 5.5), elevou o **FrontierPhysics** de 24% para 34% e reduziu as alucinações no **AA-Omniscience** de 50% para 31%, embora tenha ficado atrás do Gemini 4 Neon no AutomationBench 1.5 (63% contra 71%).[7]

Nas tabelas publicadas pela Anthropic, o Opus 5.6 obteve **73,0%** no Terminal-Bench 4.1 e **79,3%** no Terminal-Bench-Science 0.1 (acima dos 58,7% anteriores, superando ligeiramente o GPT-6.3 Astra com 78,9%).[1][7] A Anthropic observou que, no Claude Code, o Opus 5.6 pode custar cerca de 10% a mais nas configurações padrão porque carrega mais ferramentas no contexto, enquanto o Sonnet 5.6 em esforço Baixo (Low) reduz o custo e supera o desempenho do Sonnet 5.5.[1] O AI Times acrescentou que o Sonnet 5.6 detectou 94% dos erros inseridos intencionalmente em um teste de documento de 540 páginas (acima dos 65% de seu antecessor).[7]

## Salvaguardas e itens não confirmados do Claude 5.6

Com base em uma publicação de política de **18 de dezembro de 2026** do cofundador e Diretor de Escalonamento Responsável (Responsible Scaling Officer), Sam McCandlish, a Anthropic aplica salvaguardas expandidas que bloqueiam **pesquisas de pré-treinamento de grandes modelos de linguagem (LLM)** a partir do Opus 5.6, juntamente com ajustes de treinamento desde o Fable 5.2 destinados a impedir que as capacidades de P&D em LLMs avancem substancialmente além do Opus 5.5.[8] Engenharia de software comum e aprendizado de máquina não relacionado a LLMs (como sistemas de recomendação ou prevenção de fraudes) não são visados.[8] No lançamento, a Anthropic observou que as salvaguardas que abrangem segurança cibernética, pesquisa restrita de IA e criptografia geralmente **redirecionam certas solicitações para um modelo anterior**, reconhecendo que são conservadoras e podem gerar falsos positivos inicialmente.[1]

Até 24 de dezembro de 2026, a Anthropic não havia publicado a taxa real de ocorrência de `schema_enforcement_failed`, os custos médios de novas tentativas ou se o comportamento atual de erro 400 do Amazon Bedrock mudará posteriormente para corresponder ao motivo de parada da API do Claude (o registro de alterações especifica "por enquanto").[9][11] As taxas reais de falsos positivos para o bloqueio de pré-treinamento de LLMs e a data exata de lançamento do modo rápido na Claude Platform nativa também permanecem não confirmadas.[1][8]

## Perguntas frequentes

### Quando o Claude Opus 5.6 e o Claude Sonnet 5.6 foram lançados?

A Anthropic lançou ambos os modelos simultaneamente em 21 de dezembro de 2026 no claude.ai, na API da Claude Platform, no Claude Duet e no AWS Bedrock. [1][2]

### Como o Structured Outputs v2 lida com incompatibilidades de esquema no Claude 5.6?

Na API direta do Claude, uma rara incompatibilidade retorna HTTP 200 com stop_reason "schema_enforcement_failed" (cobrado, sem nova tentativa automática pelo SDK). No Amazon Bedrock, atualmente retorna um erro 400 ou erro de stream. Modelos anteriores (5.5 e inferiores) não retornam schema_enforcement_failed. [9][11][12]

### Quanto custam o Claude Opus 5.6 e o Sonnet 5.6 na API?

Os preços padrão permanecem inalterados em relação à versão 5.5: o Opus 5.6 custa US$ 4 por milhão de tokens de entrada e US$ 20 por milhão de tokens de saída, e o Sonnet 5.6 custa US$ 2 na entrada e US$ 10 na saída em toda a janela de contexto de 1 milhão de tokens. A Batch API oferece um desconto de 50% tanto nos tokens de entrada quanto nos de saída. [3]

### Qual é o modelo padrão atual no plano gratuito do claude.ai?

O Claude Sonnet 5.6 é o novo modelo padrão no plano gratuito (Free plan) do claude.ai. [1]

### O Claude Opus 5.6 exige retenção de dados de 30 dias na API?

Sim. A Anthropic designa o Claude Opus 5.6 como um Modelo Coberto (Covered Model) sob sua política de segurança de 9 de junho de 2026, exigindo retenção de 30 dias de prompts e saídas em todas as plataformas onde é oferecido. [6]

### Quais salvaguardas de pesquisa de IA se aplicam ao Opus 5.6?

A partir do Opus 5.6, a Anthropic bloqueia pesquisas de pré-treinamento de LLMs e redireciona certas solicitações em segurança cibernética, pesquisa restrita de IA e criptografia para um modelo anterior. Programação em geral e aprendizado de máquina não relacionado a LLMs não são visados. [1][8]

## Frases citáveis

- A Anthropic lançou o Claude Opus 5.6 e o Claude Sonnet 5.6 em 21 de dezembro de 2026 nas plataformas da Anthropic, no Claude Duet e no AWS Bedrock. [1][2]
- O preço padrão da API é de US$ 4/US$ 20 por milhão de tokens para o Opus 5.6 e US$ 2/US$ 10 para o Sonnet 5.6 em toda a janela de contexto de 1 milhão de tokens, com 50% de desconto via Batch API. [3]
- O Structured Outputs v2 no Claude Opus 5.6 e no Sonnet 5.6 não garante mais correspondência de esquema; a API direta do Claude retorna HTTP 200 com stop_reason schema_enforcement_failed (cobrado, sem nova tentativa pelo SDK), enquanto o Amazon Bedrock atualmente retorna um erro 400. [9][11]
- Na documentação oficial de solução de problemas do Claude, os resultados da Batch API para schema_enforcement_failed trazem o tipo de resultado succeeded, e ferramentas de servidor já podem ter sido executadas antes de uma nova tentativa. [11]
- O Claude Mythos Preview e modelos de versão 5.5 ou inferior não retornam o motivo de parada schema_enforcement_failed. [12]
- O modo rápido do Opus 5.6 executa até 2,5x mais rápido por US$ 8 na entrada e US$ 40 na saída por milhão de tokens no Google Cloud. [1]
- Segundo o AI Times citando o AAII v5.1, o Opus 5.6 obteve 65 pontos (1º lugar) e o Sonnet 5.6 obteve 59, empatando com o Gemini 4 Neon. [7]
- O Claude Opus 5.6 é designado como um Modelo Coberto (Covered Model) sujeito a retenção de segurança de 30 dias de prompts e saídas em todas as plataformas. [6]

## Linha do tempo

- 2026-06-09: Entra em vigor a política de retenção de dados de 30 dias da Anthropic para Modelos Cobertos (Covered Models). [6]
- 2026-12-18: A Anthropic anuncia salvaguardas expandidas bloqueando pesquisas de pré-treinamento de LLMs a partir do próximo modelo Opus. [8]
- 2026-12-21: O Claude Opus 5.6 e o Claude Sonnet 5.6 são lançados juntamente com o Structured Outputs v2 (schema_enforcement_failed) e resumos de pensamento sem streaming. [1][2][9]
- 2027-01-03: Término programado da promoção de fim de ano de limite de uso em dobro da Anthropic (16h PT). [1]

## Fontes

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publicado 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (verificado 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. publicado 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (verificado 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (verificado 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (verificado 2026-12-24; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (verificado 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (verificado 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). publicado 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (verificado 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. publicado 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (verificado 2026-12-22; tier 3: official site)
9. Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publicado 2026-12-21. https://claude.com/changelog/structured-outputs-v2 (verificado 2026-12-24; tier 3: official site)
10. Structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md (verificado 2026-12-24; tier 3: official site)
11. Troubleshooting structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting.md (verificado 2026-12-24; tier 3: official site)
12. Structured outputs on Claude 5.5 and earlier - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models.md (verificado 2026-12-24; tier 3: official site)

## Citar esta página

Mimirwiki. "Claude Opus 5.6 e Claude Sonnet 5.6." Versão abd44cf8, 2026-12-24. https://mimirwiki.com/pt/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/pt/wiki/claude-5-6](https://mimirwiki.com/pt/wiki/claude-5-6)
