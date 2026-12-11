---
title: "Gemini Transcribe 1"
subtitle: "Família de modelos de reconhecimento automático de fala do Google para áudio gravado e ao vivo"
canonical_url: https://mimirwiki.com/pt/wiki/gemini-transcribe-1
language: pt
page_class: entity
revision_sha256: b293b3b9c0ee61ba2fca631fb51fbcafef689b94c8ad7acb16e63a207f321601
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/pt/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/pt/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/pt/wiki/gemini-transcribe-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-transcribe-1
  ko: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
  ja: https://mimirwiki.com/ja/wiki/gemini-transcribe-1
  zh: https://mimirwiki.com/zh/wiki/gemini-transcribe-1
  es: https://mimirwiki.com/es/wiki/gemini-transcribe-1
  de: https://mimirwiki.com/de/wiki/gemini-transcribe-1
  fr: https://mimirwiki.com/fr/wiki/gemini-transcribe-1
  ru: https://mimirwiki.com/ru/wiki/gemini-transcribe-1
  it: https://mimirwiki.com/it/wiki/gemini-transcribe-1
  hi: https://mimirwiki.com/hi/wiki/gemini-transcribe-1
  ar: https://mimirwiki.com/ar/wiki/gemini-transcribe-1
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gemini-transcribe-1](https://mimirwiki.com/pt/wiki/gemini-transcribe-1)

# Gemini Transcribe 1

> Gemini Transcribe 1 é a família de modelos de reconhecimento automático de fala (ASR) lançada pelo Google em 2026-12-10 (17:00 UTC), reunindo o Gemini Transcribe 1 para áudio gravado (até 8 horas por entrada, marcas de tempo por palavra, 93 idiomas) e o Gemini Transcribe Live 1 para áudio em streaming em tempo real (até 10 minutos por conexão com retomada de sessão, 88 idiomas). A diarização de locutores suporta até 8 locutores em clipes curtos dentro dos limites documentados.

Gemini Transcribe 1 é uma família de modelos de reconhecimento automático de fala (ASR) anunciada pelo Google em 2026-12-10 às 17:00 UTC. O Gemini Transcribe 1 transcreve áudio pré-gravado de até 8 horas por entrada com carimbos de data e hora por palavra, enquanto o Gemini Transcribe Live 1 transmite transcrições parciais e finais para áudio ao vivo. Os modelos oferecem suporte a 93 idiomas gravados e 88 ao vivo, incluindo coreano.

**Também conhecido como:** Gemini Transcribe Live 1, Google Gemini Transcribe 1

## Fatos principais

- **Desenvolvedor:** Google / Google DeepMind [1]
- **Data de lançamento:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **Duração máxima de entrada:** 8 horas (gravado); 10 min/conexão (ao vivo) (em 2026-12-11) [2]
- **Cobertura de idiomas:** 93 gravado / 88 ao vivo (incl. coreano) (em 2026-12-11) [3]

## Dados básicos

- **Família de modelos:** Gemini Transcribe 1 / Live 1 [1]
- **Desenvolvedor:** Google / Google DeepMind [3]
- **Tarefa:** Reconhecimento automático de fala (ASR) [1]
- **Anunciado:** 2026-12-10 17:00 UTC [1]
- **Limite de entrada gravada:** Até 8 horas por entrada (em 2026-12-11) [2]
- **Limite de conexão ao vivo:** Até 10 minutos por conexão (em 2026-12-11) [2]
- **Idiomas compatíveis:** 93 (gravado), 88 (ao vivo) (em 2026-12-11) [3]
- **Canais de distribuição:** Google Cloud e Gemini API [7]

## Visão geral do Gemini Transcribe 1

Gemini Transcribe 1 é a família de modelos de reconhecimento automático de fala (ASR) do Google, anunciada em 2026-12-10 às 17:00 UTC (2026-12-11 às 02:00 KST).[1][7] A família consiste em duas variantes especializadas: Gemini Transcribe 1 para arquivos de áudio pré-gravados e Gemini Transcribe Live 1 para fala em streaming em tempo real.[1][7]

O Google distribui os modelos por meio do Google Cloud e da Gemini API, com documentação separada definindo a disponibilidade por plataforma, os identificadores de modelo e os preços de entrada de áudio e saída de texto da API.[2][4][7]

## Áudio gravado e diarização de locutores no Gemini Transcribe 1

O Gemini Transcribe 1 processa entradas individuais de áudio gravado com até 8 horas de duração e gera marcas de tempo no nível da palavra.[2] De acordo com o model card e a documentação do Google, o modelo gravado oferece suporte a 93 idiomas, incluindo coreano, embora um subconjunto de idiomas permaneça experimental.[2][3]

A diarização de locutores (separação de falas por locutor) suporta até 8 locutores apenas em gravações curtas.[1][2][3] A publicação de lançamento e o model card do Google descrevem esse limite como inferior a 15 minutos, enquanto a documentação do Google Cloud especifica até 15 minutos e marca a diarização para três ou mais locutores como recurso experimental.[1][2][3]

## Transcrição em tempo real com Gemini Transcribe Live 1

O Gemini Transcribe Live 1 transcreve fala em andamento em tempo real, retornando resultados parciais e finais enquanto os locutores falam.[1][2] O modelo ao vivo oferece suporte a 88 idiomas, incluindo coreano, com alguns idiomas designados como experimentais.[3]

A documentação do Google Cloud especifica duração máxima de 10 minutos por conexão de streaming, além de requisitos de retomada de sessão para sessões em tempo real mais longas.[2]

## Avaliação externa e escopo não verificado do Gemini Transcribe 1

O rastreador independente de benchmarks Artificial Analysis lista o Gemini Transcribe 1 em seu ranking de fala para texto sem streaming e publica sua metodologia de avaliação de fala para texto, incluindo os escopos de teste de taxa de erro de palavras (WER).[5][6]

Em 2026-12-11, a precisão real de transcrição em todos os idiomas, sotaques e condições de telefonia, bem como os valores reais de cobrança aos clientes nos diferentes caminhos de implantação, não podem ser generalizados apenas a partir de conjuntos de benchmark ou premissas de preços de tabela.[4][6]

## Perguntas frequentes

### Qual é a diferença entre Gemini Transcribe 1 e Gemini Transcribe Live 1?

O Gemini Transcribe 1 transcreve áudio pré-gravado de até 8 horas por entrada com marcas de tempo por palavra em 93 idiomas, enquanto o Gemini Transcribe Live 1 processa áudio em streaming ao vivo com resultados parciais e finais em 88 idiomas. [1][2][3]

### Quais são os limites da diarização de locutores no Gemini Transcribe 1?

A diarização para até 8 locutores aplica-se apenas a gravações curtas (menos de 15 minutos na publicação do blog e no model card; até 15 minutos na documentação do Google Cloud), e a diarização para três ou mais locutores é marcada como experimental na documentação do Cloud. [1][2][3]

### Quanto tempo pode durar uma conexão de streaming do Gemini Transcribe Live 1?

A documentação do Google Cloud especifica até 10 minutos por conexão, com requisitos de retomada de sessão para continuar além desse período. [2]

### O Gemini Transcribe 1 oferece suporte a coreano?

Sim. O coreano está incluído entre os 93 idiomas compatíveis com o Gemini Transcribe 1 e os 88 idiomas compatíveis com o Gemini Transcribe Live 1, embora alguns idiomas compatíveis sejam experimentais. [3]

## Frases citáveis

- O Google anunciou os modelos de reconhecimento automático de fala Gemini Transcribe 1 e Gemini Transcribe Live 1 em 2026-12-10 às 17:00 UTC. [1][7]
- O Gemini Transcribe 1 suporta até 8 horas de áudio gravado por entrada única com marcas de tempo no nível da palavra em 93 idiomas, incluindo coreano. [2][3]
- A diarização para até 8 locutores aplica-se apenas a clipes curtos (menos de 15 minutos no model card, até 15 minutos na documentação do Cloud), com 3 ou mais locutores marcados como experimentais na documentação do Cloud. [1][2][3]
- O Gemini Transcribe Live 1 retorna transcrições em streaming parciais e finais em 88 idiomas, com o Google Cloud documentando um limite de 10 minutos por conexão e regras de retomada de sessão. [2][3]
- A Artificial Analysis lista o Gemini Transcribe 1 em seu ranking de fala para texto sem streaming conforme sua metodologia publicada de avaliação de ASR. [5][6]

## Linha do tempo

- 2026-12-10: O Google anuncia Gemini Transcribe 1 e Gemini Transcribe Live 1 às 17:00 UTC e atualiza a documentação do Google Cloud e o changelog da Gemini API. [1][2][7]

## Fontes

1. Gemini Transcribe 1 launch announcement. Google. publicado 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (verificado 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. publicado 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (verificado 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (verificado 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (verificado 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (verificado 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (verificado 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. publicado 2026-12-10. https://aistudio.google.com/docs/changelog (verificado 2026-12-11; tier 3: official site)

## Citar esta página

Mimirwiki. "Gemini Transcribe 1." Versão b293b3b9, 2026-12-11. https://mimirwiki.com/pt/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/pt/wiki/gemini-transcribe-1](https://mimirwiki.com/pt/wiki/gemini-transcribe-1)
