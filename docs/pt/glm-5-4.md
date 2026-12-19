---
title: "GLM-5.4"
subtitle: "Modelo multimodal de programação da Z.ai em escala de 750B, baseado em Loop Transformer, agora disponível no Amazon Bedrock"
canonical_url: https://mimirwiki.com/pt/wiki/glm-5-4
language: pt
page_class: entity
revision_sha256: fb5fb96f8c6dfe5465d6c92682dbbdde3cfe7a7a4e66c488102072d0fc146b8b
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/glm-5-4.md
  txt: https://mimirwiki.com/pt/wiki/glm-5-4.txt
  json: https://mimirwiki.com/pt/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/pt/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/pt/wiki/glm-5-4](https://mimirwiki.com/pt/wiki/glm-5-4)

# GLM-5.4

> Após os lançamentos no início de dezembro nas plataformas ZCode, AutoClaw e Vercel AI Gateway, a AWS disponibilizou o GLM 5.4 de forma geral para clientes corporativos elegíveis no Amazon Bedrock, em 4 de dezembro de 2026, e publicou um guia detalhado de implementação em 18 de dezembro de 2026. No Bedrock, o GLM 5.4 funciona exclusivamente por meio de perfis de inferência entre regiões: Global (`global.zai.glm-5.4`, US$ 1,40/US$ 4,40 por 1 milhão de tokens de entrada/saída) e geográfico dos EUA (`us.zai.glm-5.4`, US$ 1,54/US$ 4,84). A latência real por região e as comparações de custo com hospedagem própria permanecem não confirmadas.

O GLM-5.4 é um modelo multimodal de referência para programação e raciocínio em várias etapas, desenvolvido pela Z.ai sobre uma arquitetura Loop Transformer. Ele executa 28 camadas do modelo base GLM-5 em duas iterações, em escala de 750 bilhões de parâmetros, e oferece suporte a uma janela de contexto de 1 milhão de tokens e a até 128 mil tokens de saída.

**Também conhecido como:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## Fatos principais

- **Desenvolvedor e arquitetura:** Z.ai; Loop Transformer (28 camadas do GLM-5 x 2, escala de 750B) [3]
- **Contexto e saída:** Entrada de 1M tokens, saída máxima de 128K; entrada de texto, imagem e vídeo [3]
- **Data de disponibilidade geral no Bedrock:** 4 de dezembro de 2026 (guia da AWS publicado em 18 de dezembro de 2026) [1]
- **Perfis de inferência do Bedrock:** Apenas Global (global.zai.glm-5.4) e EUA (us.zai.glm-5.4) [3]
- **Preço padrão no Bedrock:** Global US$ 1,40/US$ 4,40; EUA US$ 1,54/US$ 4,84 por 1 milhão de tokens [3]

## Dados básicos

- **Desenvolvedor:** Z.ai [1]
- **Arquitetura:** Loop Transformer (escala de 750 bilhões de parâmetros) [1]
- **Contexto / saída máxima:** 1 milhão de tokens / 128 mil tokens [3]
- **Modalidades de entrada:** Texto, imagem, vídeo (saída: texto) [3]
- **Esforço de raciocínio:** low, high, max (padrão: max) [3]
- **Lançamento no Bedrock:** 4 de dezembro de 2026 (clientes elegíveis) [3]
- **Endpoint do Bedrock:** bedrock-runtime (somente inferência entre regiões) [3]
- **Atualização do guia do Bedrock:** 18 de dezembro de 2026 [2]

## Arquitetura Loop Transformer e modalidades

O GLM-5.4 é o primeiro modelo da Z.ai baseado em arquitetura Loop Transformer. Ele executa 28 camadas do modelo base GLM-5 em duas iterações por passagem direta, em escala de 750 bilhões de parâmetros, sem adicionar parâmetros.[1][3] A Z.ai afirma que sua inteligência é comparável à de modelos de 2 a 3 trilhões de parâmetros, combinada a uma janela de contexto de 1 milhão de tokens, até 128 mil tokens de saída e esforço de raciocínio configurável (`low`, `high` ou `max`, com `max` como padrão).[1][3]

No Amazon Bedrock, o GLM 5.4 aceita entradas de texto, imagem e vídeo e produz saída de texto, com suporte às APIs Responses, Chat Completions, Converse e Invoke no `bedrock-runtime`.[3] A documentação da AWS observa que, até que uma licença específica do GLM 5.4 seja publicada no Hugging Face, aplica-se a licença do GLM 5.3.[3]

## Disponibilidade no Amazon Bedrock: disponibilidade geral em 4 de dezembro vs. guia de 18 de dezembro

Duas datas distintas de publicação da AWS em dezembro de 2026 marcam o lançamento do GLM 5.4 no Amazon Bedrock: a AWS anunciou a disponibilidade geral para clientes corporativos elegíveis em **4 de dezembro de 2026** e publicou seu guia prático de console, API em Python e OpenCode em **18 de dezembro de 2026**.[1][2][3]

É importante destacar que o Bedrock **não** oferece suporte à inferência sob demanda dentro da região para o GLM 5.4. Os chamadores devem usar um de dois perfis de inferência entre regiões (CRIS):[2][3]

| Perfil de inferência | ID do modelo | Escopo de roteamento | Entrada / Saída (por 1 milhão de tokens) | Leitura / escrita de cache (30 min) |
| --- | --- | --- | --- | --- |
| CRIS global | `global.zai.glm-5.4` | Regiões comerciais da AWS compatíveis no mundo todo | US$ 1,40 / US$ 4,40 | US$ 0,26 / US$ 1,75 [2][3] |
| CRIS geográfico dos EUA | `us.zai.glm-5.4` | Restrito às regiões compatíveis dos EUA | US$ 1,54 / US$ 4,84 | US$ 0,286 / US$ 1,925 [2][3] |

Os recursos compatíveis do Bedrock no `bedrock-runtime` incluem streaming de respostas, cache de prompts implícito e explícito (APIs Responses e Chat Completions), Guardrails, avaliação de modelos, gerenciamento de prompts, Flows e Agents.[3] O acesso é restrito a clientes elegíveis, e a AWS orienta as equipes interessadas a entrar em contato com a equipe de conta da AWS.[3]

## Disponibilidade na Z.ai, na Vercel e em ferramentas de programação

Antes do lançamento no Bedrock, o GLM-5.4 foi disponibilizado no Vercel AI Gateway em 1º de dezembro de 2026 e lançado no AutoClaw em 3 de dezembro de 2026. Nessa ocasião, a Z.ai destacou a entrada nativa de imagens para ler capturas de tela ou relatórios e o carregamento de documentação completa de projetos na janela de contexto de 1 milhão de tokens.[6][8] A Z.ai também oferece documentação dedicada de programação agêntica para o GLM-5.4 por meio do ZCode.[7] A AWS destaca cenários estendidos de programação, como a criação de jogos, a produção de vídeos e o design de modelos 3D e mecânicos.[1]

## Itens não confirmados

Os comunicados da AWS e o model card analisados não publicam medições de latência real por região, critérios completos de qualificação para clientes elegíveis nem comparação total de custos com implantações em infraestrutura própria.[2][3] Além disso, o model card da AWS observa que um arquivo de licença independente do GLM 5.4 no Hugging Face ainda não havia sido publicado em dezembro de 2026.[3]

## Perguntas frequentes

### Quando o GLM 5.4 foi lançado no Amazon Bedrock em comparação com o guia do blog da AWS?

A disponibilidade geral no Amazon Bedrock ocorreu em 4 de dezembro de 2026 (registrada tanto no What's New da AWS quanto no model card do Bedrock), enquanto o guia de implementação do AWS Machine Learning Blog foi publicado em 18 de dezembro de 2026. [1][2][3]

### Em que os perfis de inferência Global e US do Bedrock diferem?

O perfil Global (`global.zai.glm-5.4`) direciona as solicitações para regiões comerciais da AWS compatíveis no mundo todo, a US$ 1,40/US$ 4,40 por 1 milhão de tokens de entrada/saída. O perfil US (`us.zai.glm-5.4`) mantém a inferência dentro das regiões compatíveis dos EUA, a US$ 1,54/US$ 4,84 por 1 milhão de tokens. A inferência sob demanda dentro da região não é suportada. [2][3]

### Qual é a escala e a janela de contexto do GLM 5.4?

A AWS descreve o GLM 5.4 como um Loop Transformer que executa 28 camadas do GLM-5 em duas iterações, em escala de 750 bilhões de parâmetros, com janela de contexto de 1 milhão de tokens e até 128 mil tokens de saída. [1][3]

### Qual licença se aplica atualmente no Amazon Bedrock?

O model card do Bedrock observa que, até a publicação da licença do GLM 5.4 no Hugging Face, aplica-se a licença do GLM 5.3. [3]

## Frases citáveis

- O GLM-5.4 é o primeiro modelo Loop Transformer da Z.ai, reutilizando 28 camadas do modelo base GLM-5 em duas iterações, em escala de 750 bilhões de parâmetros, com janela de contexto de 1 milhão de tokens e saída máxima de 128 mil tokens. [1][3]
- O Amazon Bedrock disponibilizou o GLM 5.4 de forma geral para clientes elegíveis em 4 de dezembro de 2026, e a AWS publicou um guia de implementação em console, Python e OpenCode em 18 de dezembro de 2026. [1][2][3]
- O Bedrock oferece suporte ao GLM 5.4 exclusivamente por meio de perfis de inferência entre regiões: global.zai.glm-5.4 (regiões comerciais em todo o mundo) e us.zai.glm-5.4 (somente regiões dos EUA). [2][3]
- O preço padrão do Bedrock é US$ 1,40 de entrada / US$ 4,40 de saída por 1 milhão de tokens no CRIS global, e US$ 1,54 / US$ 4,84 no CRIS dos EUA. [3]
- O model card do Bedrock observa que a licença do GLM 5.3 se aplica até que uma licença do GLM 5.4 seja publicada no Hugging Face. [3]
- No início de dezembro de 2026, o GLM-5.4 foi lançado no Vercel AI Gateway (1º de dezembro) e no AutoClaw (3 de dezembro). [6][8]

## Linha do tempo

- 2026-12-01: A Vercel anunciou a disponibilidade do GLM 5.4 no Vercel AI Gateway. [8]
- 2026-12-03: A Z.ai AutoClaw Team anunciou o GLM-5.4 ativo no AutoClaw, com visão nativa e contexto de 1 milhão de tokens. [6]
- 2026-12-04: O GLM 5.4 tornou-se geralmente disponível no Amazon Bedrock (clientes corporativos elegíveis). [1][3]
- 2026-12-06: A 9to5Amazon resumiu os preços do Bedrock (US$ 1,40/US$ 4,40 no perfil global), o suporte por região e os IDs dos modelos. [5]
- 2026-12-18: O AWS Machine Learning Blog publicou um guia de implementação que distingue os perfis de inferência entre regiões global e dos EUA. [2]

## Fontes

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). publicado 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (verificado 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. publicado 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (verificado 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. publicado 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (verificado 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (verificado 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. publicado 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (verificado 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publicado 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (verificado 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (verificado 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. publicado 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (verificado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "GLM-5.4." Versão fb5fb96f, 2026-12-19. https://mimirwiki.com/pt/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/pt/wiki/glm-5-4](https://mimirwiki.com/pt/wiki/glm-5-4)
