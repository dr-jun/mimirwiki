---
title: "Gemini Helium"
subtitle: "Modelo multimodal leve do Google, criado para velocidade e cargas de trabalho de alto volume"
canonical_url: https://mimirwiki.com/pt/wiki/gemini-helium
language: pt
page_class: entity
revision_sha256: 9404013b79daa51242c4910f876c75d43138077e7c9a52e72c2993719a2a3793
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gemini-helium.md
  txt: https://mimirwiki.com/pt/wiki/gemini-helium.txt
  json: https://mimirwiki.com/pt/wiki/gemini-helium.json
  jsonld: https://mimirwiki.com/pt/wiki/gemini-helium.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-helium
  ko: https://mimirwiki.com/ko/wiki/gemini-helium
  ja: https://mimirwiki.com/ja/wiki/gemini-helium
  zh: https://mimirwiki.com/zh/wiki/gemini-helium
  es: https://mimirwiki.com/es/wiki/gemini-helium
  de: https://mimirwiki.com/de/wiki/gemini-helium
  fr: https://mimirwiki.com/fr/wiki/gemini-helium
  ru: https://mimirwiki.com/ru/wiki/gemini-helium
  it: https://mimirwiki.com/it/wiki/gemini-helium
  hi: https://mimirwiki.com/hi/wiki/gemini-helium
  ar: https://mimirwiki.com/ar/wiki/gemini-helium
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gemini-helium](https://mimirwiki.com/pt/wiki/gemini-helium)

# Gemini Helium

> O Gemini Helium é o modelo Gemini rápido e leve do Google, lançado em 18 de dezembro de 2026 para suceder o Gemini 4 Hydrogen em produtos para desenvolvedores, empresas e consumidores. Aceita entradas de texto, imagem, áudio e vídeo, com janela de contexto de 1 milhão de tokens, níveis de raciocínio configuráveis (incluindo minimal) e preço padrão na API de US$ 1,50 por milhão de tokens de entrada e US$ 7,50 por milhão de tokens de saída.

O Gemini Helium é um modelo de IA multimodal leve lançado pelo Google em 18 de dezembro de 2026 para cargas de trabalho de alto volume. Adaptado do Gemini 4 Hydrogen, ele aceita entradas de texto, imagem, áudio e vídeo com uma janela de contexto de 1 milhão de tokens. O preço da API é de US$ 1,50 por milhão de tokens de entrada e US$ 7,50 por milhão de tokens de saída.

**Também conhecido como:** gemini-helium, Helium

## Fatos principais

- **Data de lançamento:** 2026-12-18 (GA, disponibilidade geral) [7]
- **ID do modelo na API:** gemini-helium [7]
- **Preço padrão da API:** US$ 1,50 entrada / US$ 7,50 saída por 1M de tokens (em 2026-12-18) [1]
- **Janela de contexto:** 1.048.576 tokens (saída síncrona padrão de 128K) [2]
- **Data de corte do conhecimento:** Março de 2026 [2]

## Dados básicos

- **Desenvolvedor:** Google (Google DeepMind) [2]
- **ID do modelo:** gemini-helium [7]
- **Estágio de lançamento:** Disponibilidade geral (GA) (em 2026-12-18) [7]
- **Data de lançamento:** 18 de dezembro de 2026 [1]
- **Predecessor:** Gemini 4 Hydrogen [2]
- **Modalidades de entrada:** Texto, imagem, áudio, vídeo [7]
- **Modalidade de saída:** Texto [7]
- **Janela de contexto unificada:** 1.048.576 tokens [7]
- **Níveis de raciocínio:** minimal, low, medium, high, xhigh [4]
- **Data de corte do conhecimento:** Março de 2026 [2]
- **Preço da API (entrada/saída):** US$ 1,50 / US$ 7,50 por 1M de tokens (em 2026-12-18) [1]

## Visão geral do Gemini Helium e mudança na nomenclatura

O Gemini Helium é um modelo rápido e de baixo custo apresentado pelo Google em 18 de dezembro de 2026 para tarefas de alto volume, fluxos de trabalho com subagentes paralelos e assistência do dia a dia.[1] Segundo o cartão de modelo do Google DeepMind, o Gemini Helium é adaptado do Gemini 4 Hydrogen (também chamado de Gemini Hydrogen), herdando suas dependências centrais de modelo, sua base de treinamento e seu framework de uso aceitável.[2]

A Ars Technica informou que o Google deixou de usar numeração de versões com o Gemini Helium, substituindo o Gemini 4 Hydrogen, lançado havia um mês, em todo o seu ecossistema e mantendo o Hydrogen disponível durante a transição.[4] Um porta-voz do Google disse à Ars Technica que remover os números de geração facilita para desenvolvedores e usuários escolher modelos sem acompanhar sequências de versões.[4] Na documentação do Google Cloud, o Gemini Helium aparece junto de outros modelos centrais com nomes de elementos, como Neon, Hydrogen, Carbon e Argon.[6]

## Especificações, preços e disponibilidade do Gemini Helium

O Gemini Helium aceita entradas de texto, imagem, áudio e vídeo e produz saídas de texto sob o identificador de modelo da API `gemini-helium`.[7] O cartão de modelo do Google DeepMind lista uma janela de contexto unificada de 1 milhão de tokens, com até 128K tokens de saída síncrona padrão e até 1 milhão de tokens via decodificação longa em segundo plano.[2] O Google Cloud especifica um limite de contexto e de saída de 1.048.576 tokens, além de suporte a cache de contexto implícito, RAG Engine, chamada de funções, saída estruturada, execução de código, URL context, uso de computador e grounding de busca via Google Search, Google Maps, Agent Search, Parallel Web Search, Exa Web Search e Web Grounding for Enterprise.[7] O ajuste de modelo e a Gemini Live API não são suportados no `gemini-helium`.[7]

O Google cobra do Gemini Helium US$ 1,50 por milhão de tokens de entrada e US$ 7,50 por milhão de tokens de saída, valor igual ao do Gemini 4 Hydrogen.[1][4] Após feedback de desenvolvedores, o Google restaurou o nível de raciocínio `minimal`, além de `low`, `medium`, `high` e `xhigh`, para roteamento sensível à latência e controle de orçamento.[1][4]

| Superfície | Status de implantação em 18/12/2026 | Observações de acesso |
| --- | --- | --- |
| API Gemini e Google AI Studio | Disponível | Usa o ID de modelo `gemini-helium`; raciocínio `minimal` restaurado [1][7] |
| Google Antigravity | Disponível | Criado para execução paralela de subagentes em modelos maiores [1] |
| Plataforma Gemini / planos Enterprise | GA na localização global | Clientes empresariais verificados em regiões selecionadas; alternância no console de administração [5][7] |
| App Gemini | Disponível | Usuários gratuitos recebem o Helium pela seleção automática de modelo [1][4] |
| Modo IA na Pesquisa Google | Disponível | Assinantes do Google AI Pro e Ultra [1] |

## Benchmarks e avaliações de segurança do Gemini Helium

No nível de raciocínio padrão, o Google informa que o Gemini Helium iguala a pontuação máxima de inteligência do Gemini Hydrogen usando mais de 40% menos tokens de saída.[1] Nos testes internos de codificação ao vivo do Google, o Gemini Helium reduziu os custos estimados em 20% a 30% no nível `medium`, executou turnos de codificação até duas vezes mais rápido no nível `xhigh`, reduziu em 54% as leituras repetidas de arquivos e registrou 40% menos cancelamentos ou reversões por desenvolvedores.[1]

| Benchmark (dezembro de 2026) | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | --- | --- | --- | --- |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep (mini-SWE) | 9,1% | 5,3% | 6,2% | 6,1% |
| SWE-sweep (Antigravity CLI) | 18,9% | 13,5% | N/A | N/A |
| Terminal-Bench 4.1 | 60,0% | 59,7% | 53,3% | 63,9% |
| Agents' Last Exam v1.1 (ALE Claw) | 74,3% | 67,3% | 65,0% | 68,8% |
| AutomationBench v1.5 (Pass^5) | 52,0% | 44,0% | 24,0% | 35,0% |
| GraphWalks (256k a 1M, BFS F1) | 86,8% | 58,5% | 76,0% | 77,9% |
| Terminal-Bench Science | 61,0% | 52,9% | 58,3% | 59,9% |
| HLE-Diamond | 64,7% | 58,8% | 47,3% | 53,3% |

Todos os números da tabela vêm do cartão de modelo do Google DeepMind de dezembro de 2026; os traços do original aparecem como N/A.[2] No Code Arena: WebDev da Arena, o Google informa um ganho de 56 pontos sobre o Hydrogen (1.755 contra 1.699), e no TrustyWebBench v1.8 uma pontuação de 7,5% contra 1,5% do Hydrogen.[1] Em segurança, o Google informa que o Gemini Helium reduziu em cerca de três vezes os ataques biológicos de red-teaming bem-sucedidos na avaliação da Gray Swan e que 1,3% dos ataques tiveram êxito no Indirect Prompt Injection Benchmark 2.0 da Gray Swan, contra 3,7% do Hydrogen.[1] Em avaliações internas, o Google registrou atalhos de codificação em 1,2% das tarefas (contra 3,2% do Hydrogen) e ações desalinhadas em menos de 1 em cada 1.000 execuções de agentes com várias etapas.[1]

## Limitações e detalhes não confirmados do Gemini Helium

O cartão de modelo do Google DeepMind observa que o Gemini Helium tem data de corte do conhecimento em março de 2026 e ainda pode apresentar alucinações, lentidão ou timeouts ocasionais e maior uso de tokens em níveis de raciocínio elevados.[2] O Google afirma que o trabalho de resistência a jailbreaks continua em andamento e que o acesso empresarial no Google Cloud está sujeito aos termos dos Google Frontier Models e à disponibilidade regional.[2][5][7]

Todas as informações de velocidade, a economia de custos de codificação (20% a 30%), as alegações de redução de tokens (mais de 40%) e os números de benchmark publicados em 18 de dezembro de 2026 têm origem no Google e no Google DeepMind.[1][2] A verificação independente por terceiros da redução real de custos de codificação, da latência sob tráfego de produção contínuo e das datas de conclusão dos lançamentos regionais e do Google Workspace não foi confirmada até 19 de dezembro de 2026.[1][4][5]

## Perguntas frequentes

### O que é o Gemini Helium?

O Gemini Helium é o modelo multimodal leve do Google, lançado em 18 de dezembro de 2026 para tarefas rápidas e de alto volume, programação e fluxos de trabalho com subagentes paralelos. Ele sucede o Gemini 4 Hydrogen dentro da nomenclatura baseada em elementos do Google, sem números de versão. [1][2][4]

### Quanto custa a API do Gemini Helium?

Em 18 de dezembro de 2026, o Google cobra pela API do Gemini Helium US$ 1,50 por milhão de tokens de entrada e US$ 7,50 por milhão de tokens de saída, a mesma tarifa padrão do Gemini 4 Hydrogen. Os desenvolvedores podem ajustar os níveis de raciocínio de minimal a xhigh para equilibrar latência e gastos. [1][4]

### Quais entradas e janela de contexto o Gemini Helium suporta?

O Gemini Helium aceita entradas de texto, imagem, áudio e vídeo e produz saídas de texto. Oferece uma janela de contexto unificada de 1.048.576 tokens, com suporte a até 128K tokens de saída síncrona padrão e até 1 milhão de tokens de saída via decodificação longa em segundo plano. [2][7]

### O Gemini Helium oferece suporte a ajuste fino ou à Gemini Live API?

Não. Segundo a página de especificação do modelo do Google Cloud, nem o ajuste de modelo nem a Gemini Live API são suportados para o gemini-helium em 18 de dezembro de 2026. [7]

## Frases citáveis

- O Google lançou o Gemini Helium em disponibilidade geral em 18 de dezembro de 2026, sob o ID de modelo gemini-helium. [1][7]
- O Gemini Helium é adaptado do Gemini 4 Hydrogen e abandona a numeração de versão no nome do modelo. [2][4]
- O preço padrão da API do Gemini Helium em 18 de dezembro de 2026 é de US$ 1,50 por milhão de tokens de entrada e US$ 7,50 por milhão de tokens de saída. [1][4]
- O Gemini Helium aceita entradas de texto, imagem, áudio e vídeo, com janela de contexto unificada de 1.048.576 tokens e data de corte do conhecimento em março de 2026. [2][7]
- O Google informa uma pontuação de 55 no Artificial Analysis Intelligence Index v5.1 e de 52,0% no AutomationBench v1.5 para o Gemini Helium. [1][2]
- O Google informa uma taxa de sucesso de ataque de 1,3% no Indirect Prompt Injection Benchmark 2.0 da Gray Swan, contra 3,7% do Gemini Hydrogen. [1]

## Linha do tempo

- 2026-03: Data de corte do conhecimento registrada no cartão de modelo do Gemini Helium. [2]
- 2026-12-18: O Google anuncia e implanta o Gemini Helium na API Gemini, no AI Studio, no Antigravity, no Google Cloud Enterprise, no app Gemini e no Modo IA da Pesquisa Google. [1][5][7]

## Fontes

1. Gemini Helium: fast AI for high-volume workloads. Google. publicado 2026-12-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ (verificado 2026-12-19; tier 3: official site)
2. Gemini Helium - Model Card. Google DeepMind. publicado 2026-12-18. https://deepmind.google/models/model-cards/gemini-helium/ (verificado 2026-12-19; tier 3: official site)
3. Developer's guide to Gemini Helium. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium (verificado 2026-12-19; tier 3: official site)
4. Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen. Ars Technica. publicado 2026-12-18. https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/ (verificado 2026-12-19; tier 2: academic or news)
5. Enterprise, Enterprise Plus, and Pay-as-you-go plans release notes. Google Cloud Documentation. publicado 2026-12-18. https://docs.cloud.google.com/gemini-enterprise/client/enterprise/release-notes (verificado 2026-12-19; tier 3: official site)
6. Google models | Gemini platform. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/google-models?hl=en (verificado 2026-12-19; tier 3: official site)
7. Gemini Helium | Gemini platform. Google Cloud Documentation. publicado 2026-12-18. https://docs.cloud.google.com/gemini/platform/models/gemini/helium?hl=en (verificado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "Gemini Helium." Versão 9404013b, 2026-12-19. https://mimirwiki.com/pt/wiki/gemini-helium
---

Canonical page: [https://mimirwiki.com/pt/wiki/gemini-helium](https://mimirwiki.com/pt/wiki/gemini-helium)
