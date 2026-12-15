---
title: "DeepSeek-V4.1-Flash"
subtitle: "Família de modelos multimodais MoE de pesos abertos da DeepSeek, atualizada para DeepSeek-V4.1-Flash-1214 em 14 de dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
language: pt
page_class: entity
revision_sha256: b4096d2aea71c9d232ccb7bfb8738e6ba349288bfef35570298e589a2775930c
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash](https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Lançado em 10 de setembro de 2026 (com 552B parâmetros base mais 196B Engram e janela de contexto de 1M de tokens) e atualizado para o checkpoint 1017 em outubro, o DeepSeek-V4.1-Flash foi atualizado em 14 de dezembro de 2026 para DeepSeek-V4.1-Flash-1214 na Web, App e API mantendo o nome de API deepseek-flash e os preços inalterados. A versão 1214 sob licença MIT aprimora o uso prolongado do computador e chamadas paralelas de ferramentas, relatando 83.3 no subconjunto offline de 82 tarefas do OSWorld V2.1.

DeepSeek-V4.1-Flash é uma família de modelos multimodais Mixture-of-Experts (MoE) de pesos abertos lançada pela DeepSeek sob licença MIT para entradas de texto e visão, disponibilizada pelo nome de API deepseek-flash.

**Também conhecido como:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## Fatos principais

- **Desenvolvedor:** DeepSeek [1]
- **Checkpoint mais recente:** DeepSeek-V4.1-Flash-1214 (14 dez 2026) (em 2026-12-15) [1]
- **Nome da API e preços:** deepseek-flash (inalterados na atualização de 14 dez) (em 2026-12-15) [2]
- **Arquitetura:** 552B base + 196B Engram (748B total), MoE [7]
- **Licença e contexto:** Licença MIT / contexto de 1M, saída máx. de 384K (em 2026-12-15) [4]

## Dados básicos

- **Família de modelos:** DeepSeek-V4.1-Flash [1]
- **Categoria:** Modelo de linguagem multimodal MoE [4]
- **Licença:** MIT (pesos abertos no Hugging Face) [5]
- **Nome do modelo na API:** deepseek-flash (mapeia para 1214) [4]
- **Versão atual:** DeepSeek-V4.1-Flash-1214 (14 dez 2026) [2]
- **Versão anterior:** DeepSeek-V4.1-Flash-1017 (17 out 2026) [2]
- **Relatório técnico:** arXiv:2609.19969 (17 de setembro de 2026) [7]
- **Hardware de treinamento:** Treinado em conjunto em GPUs NVIDIA e Ascend 950DT [2]

## Arquitetura e detalhamento de parâmetros do DeepSeek-V4.1-Flash

A DeepSeek lançou o DeepSeek-V4.1-Flash em 10 de setembro de 2026 como um modelo multimodal Mixture-of-Experts (MoE) com suporte nativo a visão, seguido por seu relatório técnico em 17 de setembro de 2026 (arXiv:2609.19969) e pelo checkpoint 1017 em 17 de outubro de 2026.[1][7] O relatório técnico especifica **552 bilhões de parâmetros base** e **196 bilhões de parâmetros Engram** (748 bilhões no total), com janela de contexto de 1 milhão de tokens e até 384K tokens de saída na API hospedada.[4][7]

No início de dezembro de 2026, a Axel Labs também demonstrou a execução dos pesos 1017 (748B parâmetros combinados na precisão original FP8 + MXFP4) em uma única GPU RTX 4090 de 24 GB combinada com uma CPU AMD EPYC 9534 e 468.1 GiB de RAM residente no host.[8]

## Atualização DeepSeek-V4.1-Flash-1214, benchmarks e uso do computador

Em 14 de dezembro de 2026, a DeepSeek substituiu a versão 1017 por `DeepSeek-V4.1-Flash-1214` na Web, App e API, informando que o modelo foi treinado em conjunto em GPUs NVIDIA e Ascend 950DT e publicado sob licença MIT no Hugging Face.[1][2][5] Os usuários da API continuam utilizando `deepseek-flash` com preços inalterados e suporte aos modos com raciocínio (padrão) e sem raciocínio, visão e chamadas de ferramentas.[2][4][6]

| Benchmark (divulgado pela empresa) | DeepSeek-V4.1-Flash-1214 | Condição de teste relatada | Fonte |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Pontuações de agente de código obtidas com o harness Claude Code | [2] |
| Terminal Bench Science 0.1 | 46.5 | Registro de alterações da DeepSeek de 14 de dezembro | [2] |
| SWE-sweep | 13.1 | Pontuações de agente de código obtidas com o harness Claude Code | [2] |
| OSWorld V2.1 | 83.3 | Subconjunto offline oficial (82 tarefas, sem acesso à internet) | [2] |
| THU-ResearchMath | 65.7 | Conjunto privado de 65 problemas da Universidade Tsinghua | [2] |

A DeepSeek afirmou que o `1214` reduz o tempo total de execução por meio de chamadas paralelas de ferramentas com comprimentos de saída comparáveis e fortalece o uso prolongado do computador.[1][2] O guia de uso do computador da DeepSeek separa explicitamente o raciocínio de tela e o planejamento de ações do modelo em relação ao framework externo de agente e ao executor local que detém as permissões e realiza as ações reais na área de trabalho.[1][3]

## Pesos abertos e acesso via API do DeepSeek-V4.1-Flash

Os desenvolvedores podem auto-hospedar os pesos sob licença MIT `deepseek-ai/DeepSeek-V4.1-Flash-1214` a partir do Hugging Face ou chamar o endpoint hospedado `deepseek-flash` via formatos compatíveis com OpenAI (`https://api.deepseek.com`) ou Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] A página de preços da DeepSeek lista `deepseek-flash` com contexto de 1M, saída máxima de 384K, saída JSON, chamadas de ferramentas, Responses API e suporte a visão com tarifas inalteradas (a partir de US$ 0.003 fora do pico / US$ 0.006 no pico por 1M de tokens de entrada com acerto em cache).[4]

## Ressalvas de avaliação e itens não verificados do DeepSeek-V4.1-Flash

Todos os números de benchmark de 14 de dezembro de 2026 vêm das próprias notas de lançamento da DeepSeek e refletem harnesses ou subconjuntos específicos, incluindo o subconjunto offline de 82 tarefas do OSWorld V2.1 (sem acesso à internet) e um conjunto privado de matemática da Universidade Tsinghua.[2] A própria DeepSeek observou que, embora o 1214 rivalize com modelos de código aberto maiores, ainda há uma lacuna em relação aos principais modelos proprietários.[1]

Até 15 de dezembro de 2026, reproduções independentes de terceiros dos benchmarks do 1214, comparações em suítes completas contra modelos concorrentes, taxas reais de sucesso em automação de desktop e compatibilidade entre frameworks de agentes de terceiros não foram verificadas.[2][3]

## Perguntas frequentes

### O que mudou na atualização DeepSeek-V4.1-Flash-1214 de 14 de dezembro de 2026?

A DeepSeek substituiu o checkpoint 1017 de outubro pelo DeepSeek-V4.1-Flash-1214 na Web, App e API, adicionando uso mais robusto do computador em longos horizontes e chamadas paralelas de ferramentas, mantendo o nome de API deepseek-flash e os preços inalterados. [1][2][4]

### Sob qual licença os pesos do DeepSeek-V4.1-Flash-1214 são lançados?

O cartão oficial do modelo no Hugging Face para deepseek-ai/DeepSeek-V4.1-Flash-1214 lista a licença MIT. [5]

### Como foi avaliada a pontuação relatada de 83.3 no OSWorld V2.1?

O registro de alterações da DeepSeek observa que a pontuação de 83.3 foi avaliada no subconjunto offline oficial de 82 tarefas sem acesso à internet, e não foi verificada reprodução independente por terceiros. [2]

### O DeepSeek-V4.1-Flash-1214 pode controlar um computador desktop sozinho?

Não. O guia de uso do computador da DeepSeek distingue a análise de tela e as decisões de ação do modelo de um framework externo de agente e um programa de execução local que detém permissões e realiza as ações na área de trabalho. [1][3]

## Frases citáveis

- Em 14 de dezembro de 2026, a DeepSeek substituiu o DeepSeek-V4.1-Flash-1017 pelo DeepSeek-V4.1-Flash-1214 na Web, App e API, mantendo o nome de API deepseek-flash e os preços inalterados. [1][2][4][6]
- O DeepSeek-V4.1-Flash-1214 foi treinado em conjunto em GPUs NVIDIA e Ascend 950DT e publicado no Hugging Face sob licença MIT. [2][5]
- A DeepSeek relatou que o 1214 usa chamadas paralelas de ferramentas para reduzir o tempo real de tarefa e alcançou 83.3 no subconjunto offline de 82 tarefas do OSWorld V2.1 e 61.1 no Terminal Bench 4.1. [1][2]
- A documentação de uso do computador da DeepSeek distingue o raciocínio do modelo do framework externo de agente e do programa de execução local que opera aplicativos de desktop. [1][3]
- O relatório técnico arXiv:2609.19969 especifica 552B parâmetros base e 196B parâmetros Engram (748B no total), e a API hospedada suporta janela de contexto de 1M e saída máxima de 384K. [4][7]

## Linha do tempo

- 2026-09-10: A DeepSeek lança o DeepSeek-V4.1-Flash como um modelo multimodal MoE sob licença MIT. [1]
- 2026-09-17: A DeepSeek envia o relatório técnico arXiv:2609.19969 detalhando 552B parâmetros base mais 196B Engram e contexto de 1M. [7]
- 2026-10-17: A DeepSeek publica o checkpoint DeepSeek-V4.1-Flash-1017 no Hugging Face e na API. [1][2]
- 2026-12-03: A Axel Labs demonstra a execução do DeepSeek-V4.1-Flash-1017 em uma RTX 4090 de 24 GB mais 468.1 GiB de RAM de servidor. [8]
- 2026-12-14: A DeepSeek atualiza Web, App e a API deepseek-flash para o DeepSeek-V4.1-Flash-1214 sob licença MIT, mantendo preços e aprimorando o uso do computador. [1][2][5]

## Fontes

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. publicado 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (verificado 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. publicado 2026-12-14. https://api-docs.deepseek.com/updates/ (verificado 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (verificado 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (verificado 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. publicado 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (verificado 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (verificado 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publicado 2026-09-17. https://arxiv.org/html/2609.19969 (verificado 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. publicado 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (verificado 2026-12-15; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepSeek-V4.1-Flash." Versão b4096d2a, 2026-12-15. https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash](https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash)
