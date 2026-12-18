---
title: "EmbeddingGemma for Biomedicine"
subtitle: "O modelo de embedding biomédico multimodal de pesos abertos da Google para busca médica local, classificação e RAG"
canonical_url: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
language: pt
page_class: entity
revision_sha256: 557b64cc328ab009e3d18b81776a5c038cf6f9cd0888542460e360fee9b66a14
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/pt/wiki/embeddinggemma-biomed](https://mimirwiki.com/pt/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> Construído sobre o EmbeddingGemma 2 (com base no Gemma 4), o ponto de verificação unificado de 740M de parâmetros permite aos desenvolvedores carregar 270M de parâmetros ativos para texto puro (~550 MB de memória) ou 440M para texto e visão (~880 MB em bfloat16), suportando uma janela de contexto de 8.192 tokens, truncamento Matryoshka para 512 ou 256 dimensões e execução local com LiteRT-LM. A Google relata vitórias em 32 de 33 tarefas biomédicas principais em comparação com linhas de base especializadas, observando que os pesos estão sujeitos aos Termos de Uso do HAI-DEF e exigem validação específica de tarefa antes de qualquer uso em produtos clínicos. A reprodutibilidade hospitalar independente permanece não confirmada.

O EmbeddingGemma for Biomedicine é um modelo de embedding multimodal compacto de pesos abertos lançado pela Google em 17 de dezembro de 2026 sob as Fundamentações de Desenvolvedor de IA em Saúde (HAI-DEF), que mapeia imagens médicas, texto clínico e perfis de expressão gênica de célula única em um espaço vetorial compartilhado de 768 dimensões.

**Também conhecido como:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## Fatos principais

- **Desenvolvedor:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **Data de lançamento:** 17 de dezembro de 2026 [1]
- **Arquitetura e tamanho:** EmbeddingGemma 2 / base Gemma 4; 740M unificado (270M texto, 440M texto+visão) [2]
- **Saída e contexto:** Vetores de 768d (truncáveis para 512d/256d via MRL); contexto de 8.192 tokens [2]
- **Termos de uso:** Termos de Uso do Health AI Developer Foundations (HAI-DEF) [6]

## Dados básicos

- **Desenvolvedor:** Google Health / Google [1]
- **Data de lançamento:** 17 de dezembro de 2026 [1]
- **Arquitetura base:** EmbeddingGemma 2 (construído sobre o Gemma 4) [2]
- **Modalidades:** Imagens médicas (2D/multivisão), texto clínico, expressão gênica de célula única [2]
- **Dimensão vetorial:** 768d (truncamento MRL para 512d ou 256d) [2]
- **Suporte em dispositivo:** Pacotes LiteRT-LM (270M, 440M, 740M) [3]

## Visão geral e escopo multimodal

Em 17 de dezembro de 2026, a Google lançou o EmbeddingGemma for Biomedicine como parte de seu pacote Health AI Developer Foundations (HAI-DEF)[1][2]. Em vez de gerar respostas em prosa diretamente, o modelo produz embeddings numéricos para que os desenvolvedores possam construir fluxos de trabalho de busca local e privada, classificação e geração aumentada por recuperação (RAG) em dados de saúde heterogéneos sem transmitir registros de pacientes para servidores externos[2]. Ele projeta imagens médicas 2D e de múltiplas visões (radiologia, mamografia, dermatologia, oftalmologia, histopatologia), texto clínico (registros de saúde eletrónicos, notas, diretrizes, literatura biomédica) e perfis de expressão gênica de célula única serializados em um único espaço vetorial de 768 dimensões[2]

## Design modular, janela de contexto e execução em dispositivo

Construído sobre o EmbeddingGemma 2 (que usa o Gemma 4), o ponto de verificação unificado de 740M de parâmetros é modular: os desenvolvedores podem carregar 270M de parâmetros ativos para cargas de trabalho apenas de texto (aproximadamente 550 MB de memória ativa em bfloat16) ou 440M de parâmetros ativos para texto e visão (aproximadamente 880 MB em bfloat16), com todas as variantes a projetarem-se no mesmo espaço vetorial[2]. O modelo suporta uma janela de contexto de 8.192 tokens capaz de codificar relatórios de radiologia completos, resumos de pacientes FHIR de múltiplos recursos ou mamografias de triagem de quatro visões numa única passagem, e suporta o truncamento Matryoshka Representation Learning (MRL) de 768 para 512 ou 256 dimensões para índices vetoriais menores[2]. A Google distribui os pesos através do Google Cloud Model Garden, Hugging Face, Kaggle, um repositório GitHub do Google Health e pacotes em dispositivo LiteRT-LM documentados no Google AI Edge[3][4][5]

## Avaliações de desenvolvedores e termos de uso

Na sua documentação para desenvolvedores, a Google relata que o EmbeddingGemma for Biomedicine supera as linhas de base especializadas em 32 de 33 tarefas biomédicas principais, incluindo 26 de 27 benchmarks de imagem e texto clínico contra o MedSigLIP e todos os 6 benchmarks de sonda linear de células únicas humanas contra o scFoundation[2]. A fusão de mamografias de múltiplas visões elevou o AUROC BI-RADS zero-shot no VinDr-Mammo de 63.91 (visão única) para 75.29 (quatro visões), e emparelhar o modelo com o MedGemma 2 26B A4B melhorou o desempenho em todos os 10 benchmarks de RAG clínico e multimodal[2]. Os pesos do modelo são regidos pelos Termos de Uso do Health AI Developer Foundations, e o cartão de modelo da Google observa que as pontuações relatadas refletem benchmarks de avaliação específicos e que as aplicações subsequentes exigem validação dedicada específica para cada tarefa[3][6]

## Desempenho clínico não confirmado e limitações

Até 18 de dezembro de 2026, a reprodutibilidade em ambientes hospitalares independentes para busca e classificação, os custos operacionais de computação em tempo real em diversos ambientes de TI clínica e a aprovação regulatória de qualquer produto comercial de usuário final construído sobre o EmbeddingGemma for Biomedicine permanecem não confirmados[2][3][6]

## Perguntas frequentes

### O que o EmbeddingGemma for Biomedicine produz?

Ele produz vetores numéricos de 768 dimensões (truncáveis para 512 ou 256 dimensões via Matryoshka Representation Learning) para busca de similaridade, classificação e recuperação RAG, em vez de gerar texto clínico de forma livre. [2]

### Quais tipos de dados biomédicos ele pode embutir conjuntamente?

Ele codifica imagens médicas 2D e de múltiplas visões (radiologia, mamografia, dermatologia, oftalmologia, histopatologia), texto clínico (prontuários, notas, diretrizes, literatura) e perfis de expressão gênica de célula única serializados em um espaço vetorial compartilhado. [2]

### O EmbeddingGemma for Biomedicine pode ser executado localmente ou no dispositivo?

Sim. Ele usa cerca de 550 MB (270M apenas texto) ou 880 MB (440M texto e visão) em bfloat16 e é distribuído com pacotes LiteRT-LM em dispositivo para fluxos de trabalho locais em hospitais ou na borda. [2][3][4]

### Qual licença ou termos regem os pesos do modelo?

O uso dos pesos do EmbeddingGemma for Biomedicine é regido pelos Termos de Uso do Health AI Developer Foundations (HAI-DEF) da Google, e os produtos médicos derivados exigem validação independente específica para cada tarefa. [3][6]

## Frases citáveis

- A Google lançou o EmbeddingGemma for Biomedicine em 17 de dezembro de 2026 sob os termos do HAI-DEF para mapear imagens médicas, texto clínico e perfis de célula única em um espaço vetorial compartilhado de 768 dimensões. [1][2]
- O ponto de verificação modular de 740M de parâmetros permite carregar 270M de parâmetros ativos para texto (~550 MB) ou 440M para texto e visão (~880 MB em bfloat16), com uma janela de contexto de 8.192 tokens e truncamento MRL para 512 ou 256 dimensões. [2]
- A Google relata vitórias em 32 de 33 tarefas biomédicas principais sobre linhas de base especializadas (incluindo 26 de 27 contra o MedSigLIP e 6 de 6 contra o scFoundation) e melhorias em 10 benchmarks de RAG com o MedGemma 2 26B A4B. [2]
- Os pesos são distribuídos via Model Garden, Hugging Face, Kaggle, GitHub e LiteRT-LM sob os Termos de Uso do HAI-DEF, sendo necessária validação específica de tarefa antes da implantação clínica. [3][4][5][6]

## Linha do tempo

- 2024-11-15: A Google atualiza os Termos de Uso do Health AI Developer Foundations (HAI-DEF) que regem os pesos dos seus modelos abertos de IA em saúde. [6]
- 2026-12-17: A Google anuncia o EmbeddingGemma for Biomedicine e publica documentação para desenvolvedores, cartão de modelo e pesos abertos. [1][2][3]
- 2026-12-18: O Google AI Edge atualiza a documentação de implantação em dispositivo LiteRT-LM para o EmbeddingGemma for Biomedicine. [4]

## Fontes

1. EmbeddingGemma for Biomedicine Official Announcement. Google. publicado 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (verificado 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. publicado 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (verificado 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. publicado 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (verificado 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. publicado 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (verificado 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (verificado 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. publicado 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (verificado 2026-12-18; tier 3: official site)

## Citar esta página

Mimirwiki. "EmbeddingGemma for Biomedicine." Versão 557b64cc, 2026-12-18. https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/pt/wiki/embeddinggemma-biomed](https://mimirwiki.com/pt/wiki/embeddinggemma-biomed)
