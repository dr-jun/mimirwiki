---
title: "Tinker Serving"
subtitle: "Serviço gerenciado de inferência sem servidor da Thinking Machines Lab para modelos personalizados por ajuste fino no Tinker"
canonical_url: https://mimirwiki.com/pt/wiki/tinker-serving
language: pt
page_class: entity
revision_sha256: 1adcd36ac683742e362731828e32e10edfeb4cdc5032659d32eed59d1b2d1bd5
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/tinker-serving.md
  txt: https://mimirwiki.com/pt/wiki/tinker-serving.txt
  json: https://mimirwiki.com/pt/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/pt/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/pt/wiki/tinker-serving](https://mimirwiki.com/pt/wiki/tinker-serving)

# Tinker Serving

> O Tinker Serving é o serviço gerenciado de inferência em produção da Thinking Machines Lab para modelos personalizados no Tinker. Lançado em beta pública em 9 de dezembro de 2026, usa endpoints com capacidade pré-provisionada nos Estados Unidos, isolados de picos de treinamento. No lançamento, oferecia sete modelos com contexto de 256 mil tokens, APIs compatíveis com OpenAI e Anthropic e um SDK de inferência de baixo nível com streaming. A meta de disponibilidade na beta é de pelo menos 99,9%.

O Tinker Serving é um serviço gerenciado de inferência sem servidor, lançado em beta pública pela Thinking Machines Lab em 9 de dezembro de 2026 para disponibilizar modelos personalizados por ajuste fino na plataforma Tinker. Ele permite que desenvolvedores encaminhem solicitações de produção a checkpoints LoRA salvos por meio de endpoints dedicados, sem exportar os pesos dos modelos nem gerenciar a infraestrutura de implantação.

**Também conhecido como:** Tinker Serving (beta pública)

## Fatos principais

- **Desenvolvedora:** Thinking Machines Lab [1]
- **Lançamento da beta pública:** 2026-12-09 (sem lista de espera) [1]
- **Modelos compatíveis na beta:** 7 modelos (todos com contexto de 256 mil tokens em inferência) (em 2026-12-11) [1]
- **Meta de disponibilidade na beta:** Pelo menos 99,9% (meta, sem acordo de nível de serviço) (em 2026-12-11) [1]
- **Região de implantação:** Estados Unidos (EUA) (em 2026-12-11) [2]

## Dados básicos

- **Nome do serviço:** Tinker Serving [1]
- **Provedora:** Thinking Machines Lab [1]
- **Status do lançamento:** Beta pública (lançada em 2026-12-09) (em 2026-12-11) [1]
- **Plataforma de origem:** Tinker (anunciado em 2025-10-01) [6]
- **Endpoint de inferência:** https://serving.thinkingmachines.dev [3]
- **APIs compatíveis:** OpenAI, Anthropic Messages e SDK de inferência [1]
- **Modelo de cobrança:** Tarifas de pré-preenchimento e amostragem por milhão de tokens (em 2026-12-11) [4]
- **Região de inferência:** Estados Unidos (em 2026-12-11) [2]
- **Repositório do SDK:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## Histórico do Tinker Serving e lançamento da beta pública

Em 1º de outubro de 2025, a Thinking Machines Lab anunciou o Tinker como uma API gerenciada para o ajuste fino de modelos de linguagem com pesos abertos por meio de adaptação de baixo posto (LoRA) em clusters de computação compartilhados. A API foi acompanhada de um SDK Python de código aberto, disponibilizado sob a licença Apache-2.0.[5][6] Em 9 de dezembro de 2026, a Thinking Machines Lab lançou o Tinker Serving em beta pública, sem lista de espera para quem já tinha uma chave de API do Tinker.[1]

O Tinker Serving foi projetado para integrar os fluxos de trabalho de pós-treinamento diretamente à inferência em aplicações. Assim, as equipes podem disponibilizar checkpoints personalizados sem exportar pesos nem operar clusters de inferência separados.[1] Desenvolvedores externos como a BottleCap AI também publicaram modelos com pesos abertos submetidos a pós-treinamento, como o Qwen4-35B-A3B, um dos sete modelos-base incluídos na beta do Tinker Serving.[1][7]

## Arquitetura, APIs e fluxo de trabalho com checkpoints no Tinker Serving

O Tinker Serving separa a inferência em produção das tarefas de treinamento usando endpoints de inferência dedicados, com capacidade priorizada e pré-provisionada e monitoramento em tempo real do estado do serviço.[1] Segundo a Thinking Machines Lab, a inferência em produção é otimizada para reduzir o tempo até o primeiro token (TTFT) e fica isolada de picos de carga de treinamento. Na beta, a meta de disponibilidade é de pelo menos 99,9%.[1]

Os desenvolvedores treinam um checkpoint LoRA a partir de um modelo-base compatível com o serviço, salvam os pesos com `save_weights_for_sampler` e aguardam o término da sessão de treinamento antes de enviar solicitações a `https://serving.thinkingmachines.dev`.[3] As solicitações incluem uma cadeia de caracteres que combina o identificador do modelo de inferência e o caminho `tinker://` do checkpoint, separados por ponto e vírgula.[3] O Tinker Serving oferece endpoints compatíveis com a OpenAI (`/prod/oai/api/v1` para `/chat/completions` e `/completions`), endpoints compatíveis com a Anthropic (`/prod/anthropic/api` para `/v1/messages` e `/v1/messages/count_tokens`) e um SDK de inferência de baixo nível com streaming que disponibiliza os tokens brutos e as probabilidades logarítmicas completas (logprobs).[1][3]

## Modelos compatíveis com o Tinker Serving e preços na beta

Durante a beta pública, a inferência no Tinker Serving tem as mesmas tarifas por milhão de tokens que a amostragem padrão do Tinker, com desconto para tokens de entrada reutilizados do cache na etapa de pré-preenchimento.[1][4] Em 11 de dezembro de 2026, havia sete modelos disponíveis no Tinker Serving, cada um com uma janela de contexto de 256 mil tokens em inferência. Os módulos LoRA permanecem compatíveis com diferentes comprimentos de contexto do mesmo modelo-base.[4]

| Modelo | Contexto | Pré-preenchimento (US$/1 milhão) | Pré-preenchimento em cache (US$/1 milhão) | Amostragem (US$/1 milhão) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256 mil | 0,30 | 0,03 | 1,00 |
| Inkling 2 Mini | 256 mil | 0,15 | 0,015 | 0,50 |
| GLM-5.3 | 256 mil | 3,78 | 0,756 | 12,15 |
| GLM-5.3-Flash | 256 mil | 0,60 | 0,12 | 1,40 |
| DeepSeek-V4.1-Flash-1017 | 256 mil | 0,35 | 0,035 | 1,40 |
| Qwen4-35B-A3B | 256 mil | 0,12 | 0,012 | 0,96 |
| Qwen3.8-27B | 256 mil | 0,50 | 0,10 | 3,50 |

Os usuários devem aceitar o adendo do Tinker Serving (Tinker Serving Addendum) e configurar a cobrança antes de enviar solicitações de inferência. Os checkpoints podem ser baixados a qualquer momento.[3][4]

## Tratamento de dados no Tinker Serving e limites da beta pública

Segundo a documentação do Tinker Serving, a Thinking Machines Lab não usa os prompts, as saídas nem os checkpoints dos clientes para treinar ou ajustar seus modelos. A empresa também não retém os prompts nem as saídas após a conclusão da solicitação, seja ela enviada pela API compatível com a OpenAI, pela API compatível com a Anthropic ou pelo SDK de inferência.[2] A triagem de confiança e segurança é uma exceção. Classificadores automatizados de segurança examinam uma amostra de solicitações em busca de violações das regras de uso aceitável. Os itens sinalizados são retidos por 30 dias ou por um período maior se houver exigência legal. Consultas de clientes empresariais sobre a possibilidade de optar por não participar são tratadas por e-mail.[2]

Em 11 de dezembro de 2026, o Tinker Serving operava na região dos Estados Unidos com um conjunto limitado de recursos na beta e limites padrão de simultaneidade para preservar a confiabilidade do serviço.[1][2] Não foram divulgadas medições independentes de disponibilidade, garantias contratuais formais de nível de serviço, datas de encerramento da beta nem planos de expansão para outros modelos ou regiões geográficas.[1][2]

## Perguntas frequentes

### Qual é a diferença entre o Tinker Serving e o treinamento no Tinker?

O treinamento no Tinker executa tarefas de ajuste fino, como atualizações LoRA. O Tinker Serving usa endpoints de inferência separados e dedicados, com capacidade pré-provisionada, otimização para reduzir o tempo até o primeiro token e isolamento em relação aos picos de carga de treinamento. [1][6]

### Quais APIs as aplicações podem usar para acessar o Tinker Serving?

As aplicações podem acessar o Tinker Serving pelas rotas compatíveis com a OpenAI (/chat/completions e /completions), pelas rotas compatíveis com a API Messages da Anthropic (/v1/messages e /v1/messages/count_tokens) ou por um SDK de inferência de baixo nível com streaming que disponibiliza os tokens brutos e as probabilidades logarítmicas completas (logprobs). [1][3]

### Quais modelos são compatíveis com a beta pública do Tinker Serving?

No lançamento, em 9 de dezembro de 2026, o Tinker Serving oferecia sete modelos com contexto de 256 mil tokens: Inkling 2 Small, Inkling 2 Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B e Qwen4-35B-A3B. [1][4]

### A disponibilidade de 99,9% é um resultado medido ou uma meta da beta?

A Thinking Machines Lab define uma disponibilidade de pelo menos 99,9% como meta para o período da beta pública. O percentual não corresponde a uma medição histórica nem constitui uma garantia contratual formal. [1][2]

### A Thinking Machines Lab usa prompts ou saídas do Tinker Serving para treinar modelos?

Não. Segundo a documentação do Tinker Serving, prompts, saídas e checkpoints não são usados para treinar ou ajustar modelos nem são retidos após a conclusão da solicitação, exceto pela retenção de 30 dias quando um classificador automatizado de segurança sinaliza uma solicitação da amostra. [2]

## Frases citáveis

- A Thinking Machines Lab lançou o Tinker Serving em beta pública em 9 de dezembro de 2026, sem lista de espera para quem já tinha uma chave de API do Tinker. [1]
- O Tinker Serving usa endpoints de inferência dedicados, com capacidade pré-provisionada e isolada de picos de carga de treinamento, e tem como meta uma disponibilidade de pelo menos 99,9% durante a beta. [1]
- O Tinker Serving oferece APIs compatíveis com a OpenAI, APIs compatíveis com a API Messages da Anthropic e um SDK de inferência de baixo nível com streaming que disponibiliza os tokens brutos e as probabilidades logarítmicas completas (logprobs). [1][3]
- No lançamento da beta pública, o Tinker Serving oferecia sete modelos com contexto de 256 mil tokens e cobrava as mesmas tarifas por milhão de tokens que a amostragem padrão do Tinker. [1][4]
- O Tinker Serving opera na região dos Estados Unidos e não usa prompts, saídas nem checkpoints dos clientes para treinar modelos da Thinking Machines Lab. [2]
- Para disponibilizar um modelo ajustado no Tinker Serving, os desenvolvedores salvam os pesos LoRA com save_weights_for_sampler e, após o término da sessão de treinamento, enviam o identificador do modelo de inferência e o caminho do checkpoint separados por ponto e vírgula. [3]

## Linha do tempo

- 2025-10-01: A Thinking Machines Lab anuncia o Tinker em beta privada como uma API gerenciada para o ajuste fino de modelos com pesos abertos por meio de LoRA. [6]
- 2026-12-08: A Thinking Machines Lab adiciona o Qwen4-35B-A3B ao conjunto de modelos do Tinker. [1]
- 2026-12-09: A Thinking Machines Lab lança o Tinker Serving em beta pública para sete modelos, com suporte a APIs compatíveis com a OpenAI e a Anthropic e a um SDK de inferência com streaming. [1]

## Fontes

1. Tinker Serving: Public Beta. Thinking Machines Lab. publicado 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (verificado 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (verificado 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (verificado 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (verificado 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (verificado 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. publicado 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (verificado 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. publicado 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (verificado 2026-12-11; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Tinker Serving." Versão 1adcd36a, 2026-12-11. https://mimirwiki.com/pt/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/pt/wiki/tinker-serving](https://mimirwiki.com/pt/wiki/tinker-serving)
