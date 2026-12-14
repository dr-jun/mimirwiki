---
title: "Agnes Video 3.0 Preview"
subtitle: "Modelo preliminar de geração de texto para vídeo da Agnes AI com suporte a saída audiovisual em 1080p via API"
canonical_url: https://mimirwiki.com/pt/wiki/agnes-video-3
language: pt
page_class: entity
revision_sha256: 8be04dd919c9f821da86f122a8aa9feb0a597587127e8f22927416bf46029f7a
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/pt/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/pt/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/pt/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/pt/wiki/agnes-video-3](https://mimirwiki.com/pt/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> Em dezembro de 2026, a Agnes AI anunciou que o Agnes Video 3.0 Preview alcançou o primeiro lugar no ranking de texto para vídeo AA-Video-T2V v2.1 da Artificial Analysis, com pontuação Elo de 1.178 em 6.362 votos comparativos cegos por pares. A documentação oficial da API lista a geração de texto para vídeo em 1080p ao preço de tabela de USD 0,08 por segundo (US$ 4,80 por minuto), enquanto análises independentes de desenvolvedores apontam restrições operacionais como polling assíncrono e limites de taxa.

Agnes Video 3.0 Preview (ID do modelo: agnes-video-3.0-preview) é um modelo preliminar de geração de texto para vídeo desenvolvido pela Agnes AI que produz vídeo em 1080p com áudio sincronizado a partir de prompts de texto por meio de uma API assíncrona.

**Também conhecido como:** agnes-video-3.0-preview, Agnes Video 3.0

## Fatos principais

- **Desenvolvedora:** Agnes AI [1]
- **ID de modelo da API:** agnes-video-3.0-preview [1]
- **Resolução e preço de tabela:** 1080p a USD 0,08 por segundo [1]
- **Posição informada no ranking:** 1º lugar no AA-Video-T2V v2.1 (Elo 1.178) [2]
- **Modalidade:** Texto para vídeo com áudio [2]

## Dados básicos

- **Nome do modelo:** Agnes Video 3.0 Preview [1]
- **ID do modelo:** agnes-video-3.0-preview [1]
- **Desenvolvedora:** Agnes AI [1]
- **Formato de saída:** Vídeo 1080p com som (até 15 s) [4]
- **Preço de tabela:** USD 0,08/s (USD 4,80/min) [1]
- **Anúncio:** Dezembro de 2026 [2]

## Recursos do modelo e especificação da API

Agnes Video 3.0 Preview (identificador de API `agnes-video-3.0-preview`) é o modelo em fase preliminar de geração de texto para vídeo da Agnes AI, que gera vídeos em 1080p com som a partir de prompts de texto.[1][2] A documentação oficial informa um preço de tabela de USD 0,08 por segundo (equivalente a USD 0,40 para um clipe de 5 segundos ou USD 4,80 por minuto), com acesso prioritário fornecido por meio de créditos do Agent Plan convertidos a partir do preço de tabela.[1][4][6]

A API opera de forma assíncrona: os desenvolvedores enviam uma tarefa de criação de texto para vídeo e consultam seu status periodicamente (polling) até a conclusão para obter o vídeo gerado.[1] Os materiais de lançamento da Agnes AI afirmam que o modelo gera até 15 segundos de vídeo com áudio, enquanto análises técnicas independentes observam que a API preliminar oferece suporte apenas a texto para vídeo.[4][5]

## Resultado no ranking da Artificial Analysis

Em comunicado de imprensa de 11 de dezembro de 2026 distribuído via PR Newswire, a Agnes AI informou que, em 9 de dezembro de 2026, o Agnes Video 3.0 Preview ficou em primeiro lugar no ranking de texto para vídeo AA-Video-T2V v2.1 da Artificial Analysis, com pontuação Elo de 1.178 baseada em 6.362 votos comparativos cegos por pares.[2][3] Nesse benchmark, os avaliadores comparam dois vídeos gerados com som a partir do mesmo prompt de texto sem visualizar os nomes dos modelos.[2]

A Agnes AI relatou que o modelo superou tanto o Utopai X quanto o Wan 3.0 em seis pontos Elo no momento do anúncio e ficou em primeiro lugar em Iluminação e Materiais, Sincronização de Áudio e quatro das dez categorias de casos de uso avaliadas.[2] Como o ranking da Artificial Analysis é atualizado continuamente à medida que novos modelos e votos são adicionados, as classificações publicadas representam um retrato do momento da medição.[3]

## Restrições de produção e análises de desenvolvedores

Análises independentes de desenvolvedores publicadas em 10 e 12 de dezembro de 2026 examinaram as diferenças entre as posições no ranking e o comportamento da API em produção.[4][6] As avaliações destacaram margens Elo estreitas no topo do ranking, variação de classificação por categoria, limites de taxa da API (relatados entre 2 e 5 solicitações por minuto, conforme o plano), tempos limite no polling assíncrono e cobrança por conversão de créditos sob os termos do Agent Plan.[1][4][6]

## Disponibilidade geral e termos de longo prazo não confirmados

Em 13 de dezembro de 2026, a reprodutibilidade independente em conjuntos externos de avaliação de vídeo, a data de encerramento da fase preliminar e os preços, limites de taxa e expansão de recursos após a fase preliminar (como suporte a imagem para vídeo) ainda não haviam sido confirmados pela Agnes AI.[1][4]

## Perguntas frequentes

### O que o Agnes Video 3.0 Preview gera e qual é o seu preço?

O Agnes Video 3.0 Preview gera vídeo em 1080p com áudio sincronizado a partir de prompts de texto por meio da API agnes-video-3.0-preview, ao preço de tabela de USD 0,08 por segundo (US$ 0,40 por 5 segundos). [1][4]

### O que o ranking da Artificial Analysis mediu?

O ranking AA-Video-T2V v2.1 utiliza comparações humanas cegas por pares de resultados de texto para vídeo com áudio. A Agnes AI informou uma pontuação Elo de 1.178 obtida a partir de 6.362 votos em dezembro de 2026. [2][3]

### Como as condições da API em produção diferem das posições no ranking?

Enquanto o ranking mede a preferência visual e sonora em comparações cegas por pares, o uso da API em produção está sujeito a polling assíncrono de tarefas, limites de taxa, regras de créditos do Agent Plan e restrições de entrada apenas de texto para vídeo. [1][4][6]

### Quando o Agnes Video 3.0 sairá da fase preliminar?

Em 13 de dezembro de 2026, a Agnes AI ainda não havia anunciado uma data para o fim da fase preliminar nem definido os preços e a disponibilidade posteriores. [1][4]

## Frases citáveis

- Agnes Video 3.0 Preview (agnes-video-3.0-preview) é o modelo preliminar de texto para vídeo em 1080p da Agnes AI, com preço listado de USD 0,08 por segundo na documentação oficial da API. [1][4]
- A Agnes AI anunciou que o Agnes Video 3.0 Preview alcançou o primeiro lugar no ranking AA-Video-T2V v2.1 da Artificial Analysis com pontuação Elo de 1.178 em 6.362 votos cegos. [2][3]
- No retrato divulgado do AA-Video-T2V v2.1, o Agnes Video 3.0 Preview superou Utopai X e Wan 3.0 por seis pontos Elo e ficou em primeiro lugar em Iluminação e Materiais e em Sincronização de Áudio. [2]
- Análises independentes de desenvolvedores apontaram que o uso em produção envolve polling assíncrono, limites de taxa da API, conversão de créditos do Agent Plan e suporte exclusivo a texto para vídeo. [1][4][6]

## Linha do tempo

- 2026-12-09: A Agnes AI anuncia que o Agnes Video 3.0 Preview alcançou o 1º lugar no ranking de texto para vídeo da Artificial Analysis (Elo 1.178). [2]
- 2026-12-10: Veículos de tecnologia e publicações para desenvolvedores analisam os parâmetros da API, o preço (US$ 0,08/s) e os limites de taxa do Agnes Video 3.0 Preview. [5][6]
- 2026-12-11: A Agnes AI distribui comunicado pela PR Newswire detalhando o resultado do benchmark AA-Video-T2V v2.1 com 6.362 votos. [2]
- 2026-12-12: A Nureta publica uma análise independente sobre preços, limites e termos de política de conteúdo da API do Agnes Video 3.0 Preview. [4]

## Fontes

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (verificado 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). publicado 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (verificado 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (verificado 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. publicado 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (verificado 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. publicado 2026-12-10. https://www.ithome.com/1/039/640.htm (verificado 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. publicado 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (verificado 2026-12-13; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Agnes Video 3.0 Preview." Versão 8be04dd9, 2026-12-13. https://mimirwiki.com/pt/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/pt/wiki/agnes-video-3](https://mimirwiki.com/pt/wiki/agnes-video-3)
