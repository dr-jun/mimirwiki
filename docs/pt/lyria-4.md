---
title: "Lyria 4"
subtitle: "Modelo generativo de música do Google DeepMind para planejar, criar e editar faixas a partir de entradas de texto e áudio"
canonical_url: https://mimirwiki.com/pt/wiki/lyria-4
language: pt
page_class: entity
revision_sha256: fc83aa5726694c3acb612c27a7a303899f2a8b76d3fccb6b4e9486700ebf52cc
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/lyria-4.md
  txt: https://mimirwiki.com/pt/wiki/lyria-4.txt
  json: https://mimirwiki.com/pt/wiki/lyria-4.json
  jsonld: https://mimirwiki.com/pt/wiki/lyria-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/lyria-4
  ko: https://mimirwiki.com/ko/wiki/lyria-4
  ja: https://mimirwiki.com/ja/wiki/lyria-4
  zh: https://mimirwiki.com/zh/wiki/lyria-4
  es: https://mimirwiki.com/es/wiki/lyria-4
  de: https://mimirwiki.com/de/wiki/lyria-4
  fr: https://mimirwiki.com/fr/wiki/lyria-4
  ru: https://mimirwiki.com/ru/wiki/lyria-4
  it: https://mimirwiki.com/it/wiki/lyria-4
  hi: https://mimirwiki.com/hi/wiki/lyria-4
  ar: https://mimirwiki.com/ar/wiki/lyria-4
---

> Canonical page: [https://mimirwiki.com/pt/wiki/lyria-4](https://mimirwiki.com/pt/wiki/lyria-4)

# Lyria 4

> Anunciado em 15 de dezembro de 2026 como sucessor do Lyria 3.5, o Lyria 4 oferece suporte à geração e edição de faixas de áudio de 45 segundos até aproximadamente 5 minutos (com duração padrão de saída de até 3 minutos) e incorpora a marca d'água SynthID do Google. O lançamento ocorreu no Google Flow Music, na API Gemini, no Google AI Studio, no aplicativo Gemini para assinantes qualificados do Google AI Ultra e no Gemini for Business em prévia privada.

Lyria 4 é um modelo generativo de música desenvolvido pelo Google DeepMind que cria e edita faixas musicais a partir de comandos de texto e entradas de áudio. Diferentemente dos geradores de clipes em etapa única, ele elabora um roteiro estruturado da música antes da síntese, permitindo que os usuários revisem seções específicas ou faixas individuais de instrumentos (stems) sem gerar toda a música novamente.

**Também conhecido como:** Google DeepMind Lyria 4, Google Lyria 4

## Fatos principais

- **Desenvolvedor:** Google DeepMind (treinado em TPUs com JAX e ML Pathways) [2]
- **Data de lançamento:** 15 de dezembro de 2026 (em 2026-12-16) [1]
- **Duração da faixa:** 45 segundos a ~5 minutos (padrão até 3 minutos) (em 2026-12-16) [2]
- **Entradas suportadas:** Apenas texto e áudio (sem entrada de imagem ou vídeo) [2]
- **Marca d'água:** SynthID incorporada ao áudio gerado [2]

## Dados básicos

- **Nome do modelo:** Lyria 4 [1]
- **Desenvolvedor:** Google DeepMind [1]
- **Data de anúncio:** 15 de dezembro de 2026 [1]
- **Antecessor:** Lyria 3.5 (julho de 2026) [2]
- **Modalidades de entrada:** Texto e áudio (melodias cantaroladas, vocais, riffs) [2]
- **Duração de saída:** 45 segundos a ~5 minutos (padrão até 3 minutos) [2]
- **Canais de distribuição:** Google Flow Music, API Gemini, AI Studio, app Gemini [2]

## Planejamento musical, entrada de áudio e edição direcionada no Lyria 4

O Google DeepMind apresentou o Lyria 4 em 15 de dezembro de 2026, descrevendo-o como uma mudança da geração musical em etapa única para a coprodução iterativa em estúdio.[1][4] Antes de sintetizar o áudio, o Lyria 4 constrói um esboço estruturado da canção com marcações de tempo abrangendo introdução, crescente, verso, refrão, ponte e encerramento, além de andamento (BPM), instrumentação, estilo e letra.[1][5]

Como a geração é ancorada nessa estrutura, os usuários podem enviar suas próprias melodias cantaroladas, gravações vocais, loops de bateria ou riffs instrumentais e construir arranjos completos ao redor deles.[1][3][5][6] O Lyria 4 também oferece suporte a preenchimento direcionado de seções (inpainting), geração e troca de stems (como substituir bateria, baixo, teclados ou vocais) e tradução de letras entre idiomas ou adaptação de gênero sem gerar toda a faixa novamente.[1][3][6]

## Especificações do cartão do modelo, pilha de treinamento e controles de segurança

De acordo com o Model Card oficial do Lyria 4 publicado pelo Google DeepMind, o modelo foi treinado em Tensor Processing Units (TPUs) do Google usando JAX e ML Pathways.[2] Em avaliações internas humanas e automatizadas em comparação com o Lyria 3.5, o DeepMind relatou avanços na preferência geral, na fidelidade de áudio e na coesão, além de menos alucinações vocais e erros de pronúncia.[2]

| Especificação | Detalhe do Model Card oficial | Fonte |
| --- | --- | --- |
| Comprimento da faixa | 45 segundos a aproximadamente 5 minutos (saída padrão até 3 minutos) | [2] |
| Modalidades de entrada | Apenas texto e áudio (imagem e vídeo não suportados atualmente) | [2] |
| Política de envio vocal | O envio de vocais humanos pode ser restrito por região e regras de segurança, incluindo restrições a vozes de menores | [2] |
| Procedência | Marca d'água SynthID para identificação de áudio gerado | [2] |

## Lançamento no Google Flow Music, Gemini e APIs para desenvolvedores

No lançamento em 15 de dezembro de 2026, o Google iniciou a distribuição do Lyria 4 em cinco canais: Google Flow Music (acompanhado por uma reformulação do produto), a API Gemini, o Google AI Studio, o aplicativo Gemini para assinantes qualificados do Google AI Ultra e o Gemini for Business em prévia privada via API.[1][2][3][5] Reportagens independentes do 9to5Google e do Android Authority destacaram o ritmo acelerado após o Lyria 3 Pro em março de 2026 e o Lyria 3.5 em julho de 2026, apontando a criação ancorada em áudio e a edição de stems como as principais novidades.[5][6]

## Escopo do Lyria 4 e itens não verificados

Este artigo baseia-se no anúncio do Google DeepMind de 15 de dezembro de 2026, no Model Card oficial do Lyria 4, na visão geral do produto, no anúncio do Google Labs sobre o Flow Music e nas reportagens independentes do 9to5Google e do Android Authority.[1][2][3][4][5][6]

Em 16 de dezembro de 2026, permanecem sem confirmação a cobertura regional exata por produto do Google, benchmarks independentes de escuta às cegas realizados por terceiros e as taxas reais de sucesso na edição de seções ou stems.[1][2]

## Perguntas frequentes

### Qual é a duração das músicas que o Lyria 4 consegue gerar?

De acordo com o cartão do modelo do Google DeepMind, o Lyria 4 oferece suporte à geração e edição de faixas entre 45 segundos e aproximadamente 5 minutos de duração, com saída padrão de até 3 minutos. [2][5]

### O que diferencia o Lyria 4 das versões anteriores do Lyria?

O Lyria 4 planeja um roteiro da música com marcações de tempo antes de gerar o áudio, aceita gravações de áudio do usuário como melodias cantaroladas ou riffs e permite preenchimento direcionado (inpainting) e substituição de stems instrumentais sem regenerar a música inteira. [1][5][6]

### Onde o Lyria 4 está disponível?

Em seu lançamento em 15 de dezembro de 2026, o Lyria 4 foi disponibilizado no Google Flow Music, na API Gemini, no Google AI Studio, no aplicativo Gemini para assinantes qualificados do Google AI Ultra e no Gemini for Business em prévia privada. [1][2][3]

### Quais restrições de entrada e segurança se aplicam ao Lyria 4?

O Lyria 4 aceita apenas entradas de texto e áudio (não imagens ou vídeos), incorpora marca d'água SynthID e restringe o envio de vocais humanos conforme a região e as políticas de segurança, incluindo proteções contra vozes de menores. [2]

## Frases citáveis

- Em 15 de dezembro de 2026, o Google DeepMind anunciou o Lyria 4, um modelo de geração e coprodução musical que planeja uma estrutura organizada de música antes de sintetizar o áudio. [1][5]
- O cartão do modelo do Google DeepMind afirma que o Lyria 4 gera e edita faixas de áudio entre 45 segundos e aproximadamente 5 minutos, com duração padrão de saída de até 3 minutos. [2]
- O Lyria 4 oferece suporte a entradas de áudio de referência como melodias cantaroladas ou gravações vocais, preenchimento direcionado de seções, substituição de stems e tradução de letras entre idiomas sem regenerar toda a faixa. [1][3][6]
- O Lyria 4 foi treinado em TPUs do Google com JAX e ML Pathways, incorpora marcas d'água SynthID e aceita apenas entradas de texto e áudio. [2]
- No lançamento, o Lyria 4 começou a ser distribuído no Google Flow Music, na API Gemini, no Google AI Studio, no aplicativo Gemini para assinantes qualificados do Google AI Ultra e no Gemini for Business em prévia privada. [1][2][3]

## Linha do tempo

- 2026-07: O Google lança o Lyria 3.5 no Google Flow Music como antecessor do Lyria 4. [5][6]
- 2026-12-15: O Google DeepMind e o Google Labs lançam o Lyria 4 com planejamento musical, entrada de áudio e edição de stems no Flow Music, na API Gemini, no AI Studio e no aplicativo Gemini. [1][2][3][5][6]

## Fontes

1. Lyria 4: Evolving music generation into co-production. Google DeepMind (The Keyword). publicado 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/ (verificado 2026-12-16; tier 3: official site)
2. Lyria 4 - Model Card. Google DeepMind. publicado 2026-12-15. https://deepmind.google/models/model-cards/lyria-4/ (verificado 2026-12-16; tier 3: official site)
3. Introducing Lyria 4 in Google Flow Music. Google Labs (The Keyword). publicado 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/ (verificado 2026-12-16; tier 3: official site)
4. Lyria 4. Google DeepMind. https://deepmind.google/models/lyria/ (verificado 2026-12-16; tier 3: official site)
5. Lyria 4 lets you start songs with hummed melody, vocal sample as Google Flow Music gets redesign. 9to5Google. publicado 2026-12-15. https://9to5google.com/2026/12/15/lyria-4-music/ (verificado 2026-12-16; tier 2: academic or news)
6. Google's new Lyria 4 lets you turn an audio sample into a full song. Android Authority. publicado 2026-12-15. https://www.androidauthority.com/google-lyria-4-released-flow-music-3746731/ (verificado 2026-12-16; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Lyria 4." Versão fc83aa57, 2026-12-16. https://mimirwiki.com/pt/wiki/lyria-4
---

Canonical page: [https://mimirwiki.com/pt/wiki/lyria-4](https://mimirwiki.com/pt/wiki/lyria-4)
