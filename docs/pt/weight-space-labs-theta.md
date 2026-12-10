---
title: "Theta (Weight Space Labs)"
subtitle: "Família de autoencoders variacionais baseados em transformers treinada diretamente em pesos de redes neurais"
canonical_url: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
language: pt
page_class: entity
revision_sha256: 2420da297a03f725a6d537a425038bbab2173c51b231a3e6f07fed7e447d1548
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/pt/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/pt/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/pt/wiki/weight-space-labs-theta](https://mimirwiki.com/pt/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta é uma família de autoencoders transformer de pesos abertos (200M, 1B e 3B parâmetros) lançada pela Weight Space Labs em 8 de dezembro de 2026 sob a MIT License. Treinada em 50.000 redes neurais selecionadas do Hugging Face totalizando cerca de 170 bilhões de tokens de 256 pesos, a Theta comprime os pesos em 2x para um espaço latente diferenciável destinado a embeddings de modelos, reconstrução e otimização no espaço latente.

Theta é uma família de autoencoders variacionais baseados em transformers desenvolvida pela Weight Space Labs que codifica pesos de redes neurais treinadas em um espaço latente compacto e diferenciável e os decodifica de volta em pesos funcionais. Lançada em 8 de dezembro de 2026 sob a MIT License nos tamanhos 200M, 1B e 3B, a versão Theta-3B foi treinada em 50.000 modelos selecionados do Hugging Face.

**Também conhecido como:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## Fatos principais

- **Desenvolvedor:** Weight Space Labs (com a Univ. de St.Gallen) [1]
- **Data de lançamento:** 2026-12-08 [1]
- **Tamanhos de modelo:** Theta-200M, Theta-1B, Theta-3B [3]
- **Conjunto de treinamento:** 50.000 modelos selecionados do Hugging Face (~170B tokens) [1]
- **Licença:** MIT License [2]

## Dados básicos

- **Desenvolvedor:** Weight Space Labs (cofundadores Damian Borth, Boris Knyazev) [4]
- **Colaborador de pesquisa:** University of St.Gallen [1]
- **Data de lançamento:** 2026-12-08 [1]
- **Checkpoints:** Theta-200M, Theta-1B, Theta-3B [3]
- **Arquitetura:** Autoencoder variacional transformer (cVAE) com LAPE [1]
- **Tokenização:** 256 pesos por token; latente 128-d (compressão 2x) [1]
- **Dados de treinamento:** 50.000 modelos selecionados (~170B tokens de pesos) de 3,2M+ [1]
- **Licença:** MIT License (código e checkpoints) [2]
- **Distribuição:** GitHub (weightspacelabs/theta) e Hugging Face [2]

## Visão geral da Theta e contexto do aprendizado no espaço de pesos

Theta é uma família de modelos fundacionais para pesos de redes neurais lançada em 8 de dezembro de 2026 pela Weight Space Labs, uma startup fundada em 2026 pelo CEO Damian Borth (University of St.Gallen) e pelo CTO Boris Knyazev (University of Montreal), em colaboração com pesquisadores da University of St.Gallen.[1][4] A Weight Space Labs informou contar com suporte computacional da Lyceum, DCAI e Nebius, além de financiamento do Next Frontier AI Challenge da SPRIND, e publicou o código (`wsl-theta`) e os checkpoints (Theta-200M, Theta-1B e Theta-3B) sob a MIT License no GitHub e no Hugging Face.[2][3][4]

Theta baseia-se no aprendizado no espaço de pesos (weight space learning), uma área de pesquisa que trata os pesos de modelos treinados como uma modalidade de dados.[1][4] Seus predecessores acadêmicos diretos incluem o SANE (Schurholt et al., submetido ao arXiv em 14 de junho de 2024 e aceito na ICML 2024), que introduziu hiper-representações sequenciais baseadas em tokens para pesos de redes, e um estudo posterior de Falk et al. (arXiv, 2 de outubro de 2025) demonstrando que codificadores de pesos podem ser treinados em modelos heterogêneos de repositórios públicos como o Hugging Face em vez de coleções geradas em laboratório.[1][5][6] Esses trabalhos anteriores estabelecem a linhagem de pesquisa, e não uma verificação independente dos benchmarks próprios da Theta.[1]

## Arquitetura da Theta, tokenização de pesos e LAPE

Theta utiliza uma arquitetura simétrica de autoencoder variacional transformer pre-norm (cVAE) que opera em janelas de 2.048 tokens de pesos (524.288 pesos por janela).[1] Cada matriz de pesos é dividida linha por linha (neurônio por neurônio) em tokens de pesos de 256 dimensões, com preenchimento por zeros quando uma linha não completa seu último token; sob esse esquema, uma ResNet-50 de 25,6 milhões de parâmetros resulta em aproximadamente 100.000 tokens.[1] O codificador comprime cada token de 256 pesos em um vetor latente gaussiano de 128 dimensões (compressão de 2x dos pesos brutos), e o decodificador reconstrói os pesos a partir do espaço latente.[1]

Para lidar com 2.345 classes de arquiteturas distintas em seu conjunto de treinamento sem camadas equivariantes a permutações projetadas manualmente, a Theta combina índices sinusoidais `[row, column]` com uma incorporação posicional aumentada por linguagem (LAPE) que codifica o nome do módulo e o formato de cada tensor por meio de um codificador de texto.[1] Um embedding textual de 512 dimensões da descrição do modelo também modula cada bloco do decodificador via LayerNorm adaptativa (AdaLN), omitido em 10% das amostras de treinamento para permitir decodificação incondicional.[1]

## Conjunto de treinamento e escala computacional da Theta

A Weight Space Labs selecionou o conjunto de treinamento da Theta a partir de um instantâneo de 11 de novembro de 2026 com mais de 3,2 milhões de repositórios do Hugging Face.[1] Entre 934.000 modelos que armazenavam pesos no formato safetensors com metadados de contagem de parâmetros, a equipe pontuou os candidatos segundo quatro critérios com pesos iguais (popularidade, originalidade, influência e documentação) e excluiu duplicatas reenviadas, checkpoints quantizados e checkpoints acima de 200 GB.[1]

O conjunto resultante contém 50.000 modelos selecionados que totalizam cerca de 170 bilhões de tokens de pesos em quatro domínios equilibrados: texto, visão, visão-linguagem (VLM) e outros (incluindo fala, áudio, políticas de aprendizado por reforço e séries temporais), abrangendo 55 das 57 tarefas oficiais de pipelines do Hugging Face com tamanho mediano de 282 milhões de parâmetros (excluindo checkpoints de LLM de 7B-70B).[1] Segundo o texto técnico publicado pelos cofundadores em 9 de dezembro de 2026 no Nebius Science, cada modelo base Theta treinou por 80.000 passos em 170 bilhões de tokens em um único nó GPU 8xH100, com a Theta-3B levando cerca de nove dias e meio em FP8.[4]

## Avaliações reportadas e limitações documentadas da Theta

A Weight Space Labs avaliou os checkpoints pré-treinados da Theta em três tarefas: embedding de modelos, reconstrução de pesos comprimidos 2x com refinamento e otimização no espaço latente.[1][3] Entre os 50.000 modelos de treinamento, o vizinho mais próximo de um modelo no espaço latente da Theta pertenceu ao mesmo domínio em 94% dos casos sem rótulos.[1][4] Em seis classificadores de visão cuja acurácia top-1 média original era de 77,7%, a Theta-3B alcançou 55,0% de acurácia top-1 média imediatamente após a decodificação e 65,3% após 10 passos de refinamento no espaço latente (no ImageNet ResNet-50, 60,4% decodificado e 67,4% após 10 passos contra 76,3% original; no ImageNet ViT-S, 0,8% decodificado e 30,6% após 10 passos contra 79,4% original).[3]

Na otimização latente (executando Adam sobre variáveis latentes em vez de pesos brutos), a Theta-3B obteve um ganho médio geométrico de velocidade em passos de 1,46x sobre o Adam em uma CNN para CIFAR-10 (2,11x; 2,81x para a Theta-200M com restrição de casca), um pequeno ViT no CIFAR-10 (1,20x) e um Higgs MLP (1,24x).[3] Os autores observam explicitamente que a reconstrução ainda não é sem perdas, que os ganhos de velocidade no treinamento ainda não escalam de forma uniforme com o tamanho do modelo e que os benchmarks de avaliação no espaço de pesos permanecem fragmentados.[4] A qualidade de reconstrução em grandes modelos de linguagem, os custos operacionais em produção e reproduções independentes de terceiros ainda não foram verificados.[1][3][4]

## Perguntas frequentes

### O que é a Theta da Weight Space Labs?

Theta é uma família de autoencoders variacionais transformer de pesos abertos (Theta-200M, Theta-1B e Theta-3B) lançada em 8 de dezembro de 2026 sob a MIT License. Ela codifica pesos de redes neurais treinadas em um espaço latente compacto com compressão 2x e os decodifica de volta em pesos funcionais. [1][2][3]

### Em quais dados a Theta-3B foi treinada?

A Theta-3B foi treinada em 50.000 redes neurais de pesos abertos totalizando cerca de 170 bilhões de tokens de 256 pesos, selecionadas de um instantâneo de 11 de novembro de 2026 com mais de 3,2 milhões de modelos do Hugging Face nas áreas de texto, visão, visão-linguagem e outros domínios. [1]

### A Theta reconstrói redes neurais sem perda de acurácia?

Não. Na avaliação publicada pela Weight Space Labs em seis modelos de visão (77,7% de acurácia top-1 média original), a Theta-3B atingiu 55,0% diretamente após a decodificação e 65,3% após 10 passos de refinamento latente, evidenciando perda mensurável de compressão. [3][4]

### Como a Theta lida com diferentes arquiteturas de redes neurais?

A Theta divide as matrizes de pesos linha por linha em tokens de 256 pesos e combina índices sinusoidais de linha e coluna com LAPE (incorporação posicional aumentada por linguagem), que codifica o nome e o formato de cada tensor via codificador de texto para identificar tipos de camadas em 2.345 classes de arquiteturas. [1]

### Qual é a relação da Theta com SANE e HuggingSANE?

A Theta parte diretamente do SANE (2024), que introduziu hiper-representações sequenciais de tokens de pesos, e de Falk et al. (2025, HuggingSANE), que treinou codificadores de pesos em modelos heterogêneos do Hugging Face, ampliando a abordagem para 50.000 modelos multidomínio, 3B parâmetros, espaço latente variacional e condicionamento textual. [1][5][6]

## Frases citáveis

- A Weight Space Labs lançou Theta-200M, Theta-1B e Theta-3B sob a MIT License em 8 de dezembro de 2026 via GitHub e Hugging Face. [1][2][3]
- A Theta-3B foi treinada em 50.000 modelos selecionados do Hugging Face totalizando cerca de 170 bilhões de tokens de 256 pesos, escolhidos entre mais de 3,2 milhões de repositórios. [1]
- A Theta comprime tokens de pesos de 256 dimensões em variáveis latentes gaussianas de 128 dimensões (compressão 2x) usando um autoencoder variacional transformer com incorporações posicionais aumentadas por linguagem (LAPE). [1]
- Na avaliação da Weight Space Labs em seis classificadores de visão (77,7% de acurácia top-1 média original), a Theta-3B atingiu 55,0% após decodificação e 65,3% após 10 passos de refinamento latente. [3][4]
- A Theta-3B treinou por 80.000 passos em 170 bilhões de tokens de pesos durante cerca de nove dias e meio em FP8 em um único nó GPU 8xH100. [4]
- Nos testes de otimização latente da Weight Space Labs, a Theta-3B alcançou ganho médio geométrico de 1,46x em passos sobre o Adam em uma CNN CIFAR-10, um pequeno ViT e um Higgs MLP. [3]

## Linha do tempo

- 2024-06-14: Schurholt, Mahoney e Borth submetem o artigo SANE ao arXiv, introduzindo representações sequenciais baseadas em tokens para o espaço de pesos. [5]
- 2025-10-02: Falk et al. submetem ao arXiv um artigo posterior demonstrando aprendizado de representações no espaço de pesos em modelos heterogêneos de hubs públicos como o Hugging Face. [6]
- 2026-12-08: A Weight Space Labs lança checkpoints e código de Theta-200M, Theta-1B e Theta-3B sob a MIT License no GitHub e no Hugging Face. [1][2][3]
- 2026-12-09: Os cofundadores da Weight Space Labs, Damian Borth e Boris Knyazev, publicam um panorama técnico no Nebius Science detalhando o treinamento em FP8 da Theta e suas limitações em aberto. [4]

## Fontes

1. Introducing Theta. Weight Space Labs. publicado 2026-12-08. https://weightspacelabs.ai/theta/ (verificado 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (verificado 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (verificado 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). publicado 2026-12-09. https://nebius.science/stories/theta-foundation-model (verificado 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). publicado 2024-06-14. https://arxiv.org/abs/2406.09997 (verificado 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). publicado 2025-10-02. https://arxiv.org/abs/2510.02096 (verificado 2026-12-10; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Theta (Weight Space Labs)." Versão 2420da29, 2026-12-10. https://mimirwiki.com/pt/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/pt/wiki/weight-space-labs-theta](https://mimirwiki.com/pt/wiki/weight-space-labs-theta)
