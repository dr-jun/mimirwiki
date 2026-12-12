---
title: "FLUX 3.1 Video"
subtitle: "Modelo multimodal de IA da Black Forest Labs para geração e edição de vídeo com base em referências"
canonical_url: https://mimirwiki.com/pt/wiki/flux-3-1-video
language: pt
page_class: entity
revision_sha256: 5cef7ed2babd999da64474b836f178249fe72a93298f68a9ae90e4d5d52ed679
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/pt/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/pt/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/pt/wiki/flux-3-1-video.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-video
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-video
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-video
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-video
  es: https://mimirwiki.com/es/wiki/flux-3-1-video
  de: https://mimirwiki.com/de/wiki/flux-3-1-video
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  it: https://mimirwiki.com/it/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/pt/wiki/flux-3-1-video](https://mimirwiki.com/pt/wiki/flux-3-1-video)

# FLUX 3.1 Video

> O FLUX 3.1 Video é um modelo de vídeo por IA lançado pela Black Forest Labs em 9 de dezembro de 2026. Sucede o FLUX 3 Video, de agosto de 2026, e é distinto do FLUX 3.1 Image. Um único endpoint permite gerar vídeos a partir de texto, imagens ou até 8 referências combinadas de imagem, vídeo e áudio, além de transferir movimentos de um vídeo-guia e editar vídeos por instruções textuais. Todos os vídeos incluem som. O preço da API começa em US$ 0,05 por segundo na promoção de lançamento, válida até 23 de dezembro de 2026.

O FLUX 3.1 Video é um modelo multimodal de IA para geração e edição de vídeo com base em referências, lançado pela Black Forest Labs em 9 de dezembro de 2026. Aceita combinações de imagens, clipes de vídeo e faixas de áudio em uma única solicitação para gerar vídeos de 5 a 20 segundos com som sincronizado e resoluções de 720p a 4K.

**Também conhecido como:** Black Forest Labs FLUX 3.1 Video, API do FLUX 3.1 Video

## Fatos principais

- **Desenvolvedora:** Black Forest Labs [1]
- **Data de lançamento:** 2026-12-09 [5]
- **Duração e resolução dos clipes:** De 5 a 20 segundos; 720p, 1080p, 1440p/2K, 4K [2]
- **Entradas de referência:** Até 8 referências no total, entre imagens, clipes de vídeo e áudio [2]
- **Preço promocional da API:** De US$ 0,05 a US$ 0,22 por segundo (50% de desconto até 23 de dezembro de 2026) (em 2026-12-11) [2]

## Dados básicos

- **Nome do modelo:** FLUX 3.1 Video [1]
- **Desenvolvedora:** Black Forest Labs [1]
- **Data de lançamento:** 2026-12-09 [5]
- **Antecessor:** FLUX 3 Video (lançado em 4 de agosto de 2026) [4]
- **Modalidades de entrada:** Texto, imagem, vídeo e áudio (até 8 referências) [2]
- **Formato de saída:** Vídeo MP4 com som (de 5 a 20 segundos) [2]
- **Resoluções compatíveis:** 720p, 1080p, 1440p/2K, 4K [2]
- **Proporções de tela:** 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1, 9:21 [3]
- **Canais de distribuição:** API da BFL, fal, OpenRouter, Havincy [2]
- **Geração de áudio:** Sempre incluída (não pode ser desativada no Havincy) [6]

## Lançamento do FLUX 3.1 Video e evolução da linha de produtos

A Black Forest Labs lançou o FLUX 3.1 Video em 9 de dezembro de 2026 por meio de sua API e de plataformas parceiras, entre elas fal, OpenRouter e Havincy.[1][2][5][6] O modelo sucede o FLUX 3 Video, disponibilizado ao público em geral em 4 de agosto de 2026, que introduziu a geração de vídeos de 20 segundos com áudio nativo a partir de texto e de imagens. O FLUX 3.1 Video é um produto distinto do [FLUX 3.1 Image](https://mimirwiki.com/pt/wiki/flux-3-1-image).[4][6]

O FLUX 3.1 Video reúne geração e edição em um único endpoint, cuja tarefa é determinada pelas entradas fornecidas.[1][2] Os fluxos de trabalho compatíveis incluem geração de vídeo a partir de múltiplas referências, geração a partir de texto ou imagem, prova virtual para catálogos de comércio eletrônico, transferência de movimentos de um vídeo-guia e edição de vídeo por instruções textuais.[1][2]

## Entradas de referência e especificações técnicas do FLUX 3.1 Video

O FLUX 3.1 Video aceita até 8 referências combinadas (imagens, clipes de vídeo e faixas de áudio) em uma única solicitação. As instruções textuais podem mencionar diretamente cada arquivo, por exemplo, imagem 1, vídeo 1 ou áudio 1.[2][6] Segundo a Black Forest Labs, o modelo preserva os rostos e as roupas dos personagens e a aparência dos produtos de um plano para outro. Também pode extrair os movimentos e seu ritmo de um vídeo-guia e substituir a pessoa em cena ou o cenário por elementos das imagens de referência.[1][2]

Os clipes gerados têm de 5 a 20 segundos, em incrementos de 1 segundo, com oito proporções de tela (21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1 e 9:21) e resoluções de 720p, 1080p, 1440p (2K) e 4K.[2][3] A documentação da plataforma parceira Havincy informa que os vídeos entregues em 1080p e 4K são gerados em 720p e têm a resolução ampliada no processamento final. A documentação também informa que apenas os primeiros 20 segundos de cada clipe de referência são usados e que a geração de áudio está sempre incluída.[6]

## Preços do FLUX 3.1 Video e desempenho divulgado pela desenvolvedora

Em 11 de dezembro de 2026, fal e OpenRouter cobravam pelo FLUX 3.1 Video por segundo de vídeo gerado, sem cobrança separada por imagens, clipes ou áudios de referência. No fal, o desconto de lançamento de 50% vai até 23 de dezembro de 2026.[2][3] Os preços de tabela no fal variam de US$ 0,10 a US$ 0,44 por segundo, conforme a tarefa, o modo e a resolução.[2][6]

| Modo e tarefa | 720p (promoção / tabela) | 1080p (promoção / tabela) | 1440p / 2K (promoção / tabela) | 4K (promoção / tabela) |
| --- | --- | --- | --- | --- |
| Geração de vídeo a partir de texto ou imagem (rápido) | US$ 0,05 / US$ 0,10 | US$ 0,10 / US$ 0,20 | US$ 0,13 / US$ 0,26 | US$ 0,195 / US$ 0,39 |
| Geração de vídeo a partir de texto ou imagem (qualidade) | US$ 0,06 / US$ 0,12 | US$ 0,11 / US$ 0,22 | US$ 0,14 / US$ 0,28 | US$ 0,205 / US$ 0,41 |
| Geração de vídeo a partir de referências (rápido) | US$ 0,055 / US$ 0,11 | US$ 0,105 / US$ 0,21 | US$ 0,14 / US$ 0,28 | US$ 0,21 / US$ 0,42 |
| Geração de vídeo a partir de referências (qualidade) | US$ 0,065 / US$ 0,13 | US$ 0,115 / US$ 0,23 | US$ 0,15 / US$ 0,30 | US$ 0,22 / US$ 0,44 |

No Havincy, os preços começam em 90 créditos por um clipe de 5 segundos em 720p.[6] No anúncio de lançamento, a Black Forest Labs informou que o FLUX 3.1 Video estreou em primeiro lugar nas duas classificações de geração de vídeo a partir de referências do Design Arena, da Intelligence, em 9 de dezembro de 2026. No modo de qualidade, o modelo gerou em 28,1 segundos um vídeo de 5 segundos em 720p a partir de duas imagens de referência. Segundo a empresa, o modelo foi mais de 2,4 vezes mais rápido que a média dos modelos.[1]

## Termos da API do FLUX 3.1 Video e detalhes ainda não confirmados

Em um informe de 10 de dezembro de 2026, a Associação Europeia de Cinema Generativo (European Generative Film Association, EuGFA) observou que a geração de vídeo a partir de referências exige o envio de fotografias de produção, material filmado ou gravações de voz. A associação destacou a seção 2(b) dos Termos de Serviço da API da Black Forest Labs para a União Europeia (UE), revisados em 26 de agosto de 2026. A seção concede à empresa uma licença perpétua, irrevogável, mundial, não exclusiva e sublicenciável sobre as entradas e saídas, incluindo o direito de treinar e aprimorar seus modelos de IA.[5] A EuGFA também observou que a página de lançamento não especificava como os resultados são identificados como gerados por IA nos termos do artigo 50 do Regulamento de Inteligência Artificial da UE (EU AI Act). Na comparação de APIs do OpenRouter, a entrada referente à API acessada pela plataforma exibe a indicação "Sem treinamento com instruções textuais: sim" ("No prompt training: Yes").[3][5]

A Black Forest Labs afirma que empresas podem licenciar os pesos dos modelos FLUX para ajuste fino. Em 11 de dezembro de 2026, a documentação pública ainda não detalhava a disponibilidade dos pesos do FLUX 3.1 Video para hospedagem própria nem seus termos de licenciamento comercial. Também não haviam sido publicados testes de qualidade independentes e reproduzíveis além da classificação do Design Arena citada pela desenvolvedora.[1][5]

## Perguntas frequentes

### Quais entradas o FLUX 3.1 Video pode combinar em uma única solicitação?

O FLUX 3.1 Video pode combinar até 8 referências, entre imagens, clipes de vídeo e faixas de áudio, em uma única solicitação, junto com instruções textuais que identificam cada entrada como imagem 1, vídeo 1 ou áudio 1. [1][2]

### Quanto custa o FLUX 3.1 Video por segundo?

Em 11 de dezembro de 2026, os preços promocionais de lançamento no fal e no OpenRouter variavam de US$ 0,05 por segundo (geração rápida em 720p a partir de texto ou imagem) a US$ 0,22 por segundo (geração em 4K a partir de referências, no modo de qualidade). A promoção oferece 50% de desconto até 23 de dezembro de 2026 sobre os preços de tabela, que variam de US$ 0,10 a US$ 0,44 por segundo. [2][3]

### Como o FLUX 3.1 Video se diferencia do FLUX 3 Video e do FLUX 3.1 Image?

O FLUX 3.1 Video sucede o FLUX 3 Video, lançado em 4 de agosto de 2026, e acrescenta, em um único endpoint, geração de vídeo a partir de múltiplas referências, transferência de movimentos de um vídeo-guia, edição de vídeo e saída com resolução ampliada para 4K. É um modelo de vídeo distinto do FLUX 3.1 Image. [1][4][6]

### O que a EuGFA observou sobre os termos da API do FLUX 3.1 Video da Black Forest Labs para a UE?

Em 10 de dezembro de 2026, a EuGFA informou que a seção 2(b) dos Termos de Serviço da API da Black Forest Labs para a UE, revisados em 26 de agosto de 2026, permite que a empresa use as entradas enviadas e as saídas geradas para treinar e aprimorar seus modelos de IA. Os termos não mencionam a possibilidade de recusar esse uso. [5]

## Frases citáveis

- A Black Forest Labs lançou o FLUX 3.1 Video em 9 de dezembro de 2026 como um modelo que reúne a geração de vídeo a partir de referências, texto e imagens, além da edição de vídeo. [1][5]
- O FLUX 3.1 Video aceita até 8 referências combinadas de imagem, vídeo e áudio por solicitação e gera vídeos de 5 a 20 segundos com som, em resoluções de 720p a 4K. [2][6]
- Em 11 de dezembro de 2026, o fal cobrava de US$ 0,05 a US$ 0,22 por segundo de vídeo gerado pelo FLUX 3.1 Video, com desconto de lançamento de 50% até 23 de dezembro de 2026. Os preços de tabela variavam de US$ 0,10 a US$ 0,44 por segundo. [2]
- A Black Forest Labs informou que, em 9 de dezembro de 2026, o FLUX 3.1 Video ocupava o primeiro lugar nas classificações de geração de vídeo a partir de referências do Design Arena e havia gerado um clipe de 5 segundos em 720p a partir de duas referências em 28,1 segundos. [1]
- A EuGFA destacou que os Termos de Serviço da API da Black Forest Labs para a UE, de 26 de agosto de 2026, concedem uma licença para usar as entradas enviadas e as saídas geradas no treinamento de modelos de IA. [5]

## Linha do tempo

- 2026-08-04: A Black Forest Labs disponibiliza ao público em geral o FLUX 3 Video para gerar vídeos com áudio nativo a partir de texto e imagens. [4]
- 2026-08-26: A Black Forest Labs revisa seus Termos de Serviço da API para a UE, posteriormente citados pela EuGFA em relação ao envio de referências ao FLUX 3.1 Video. [5]
- 2026-12-09: A Black Forest Labs lança o FLUX 3.1 Video em sua API e em plataformas parceiras, entre elas o fal. [5][6]
- 2026-12-10: A EuGFA publica um informe sobre os preços do FLUX 3.1 Video e os termos da API para a UE, e o Havincy anuncia a disponibilidade do FLUX 3.1 Video em seu estúdio de vídeo. [5][6]

## Fontes

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (verificado 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (verificado 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (verificado 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. publicado 2026-08-04. https://bfl.ai/blog/flux-3-video (verificado 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. publicado 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (verificado 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. publicado 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (verificado 2026-12-11; tier 3: official site)

## Citar esta página

Mimirwiki. "FLUX 3.1 Video." Versão 5cef7ed2, 2026-12-11. https://mimirwiki.com/pt/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/pt/wiki/flux-3-1-video](https://mimirwiki.com/pt/wiki/flux-3-1-video)
