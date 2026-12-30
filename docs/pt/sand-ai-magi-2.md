---
title: "MAGI-2"
subtitle: "Modelo de pesos abertos da Sand AI para vídeo com som"
canonical_url: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
language: pt
page_class: entity
revision_sha256: 1168e57d6a0657cd51a9764291a58879bf544e5ebd3279821bb5db5b3a65e137
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/pt/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/pt/wiki/sand-ai-magi-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/sand-ai-magi-2
  ko: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
  ja: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
  zh: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
  es: https://mimirwiki.com/es/wiki/sand-ai-magi-2
  de: https://mimirwiki.com/de/wiki/sand-ai-magi-2
  fr: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  it: https://mimirwiki.com/it/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/sand-ai-magi-2](https://mimirwiki.com/pt/wiki/sand-ai-magi-2)

# MAGI-2

> O MAGI-2 é um modelo de IA de pesos abertos da Sand AI que gera vídeo e áudio estéreo simultaneamente a partir de texto ou mídia de referência, licenciado gratuitamente apenas para uso não comercial. O uso comercial, que inclui qualquer uso por uma organização com fins lucrativos, requer uma licença por escrito da Sand AI, independentemente do porte ou receita. Os pesos lançados geram vídeo em 540p ou 720p com som estéreo de 44,1 kHz usando 482 bilhões de parâmetros totais e cerca de 27 bilhões ativos por token. Executar o modelo de 965 GB com o código padrão exige oito GPUs com cerca de 240 GB de memória cada. A ferramenta independente vLLM-Omni pode executá-lo em oito GPUs de 80 GB.

O MAGI-2 é um modelo de IA que gera vídeo e som sincronizado em uma única passagem a partir de comandos de texto ou de mídia. A Sand AI lançou o MAGI-2 como um modelo de pesos abertos (open-weight model), o que significa que qualquer pessoa pode baixar seus arquivos de pesos do modelo.

**Também conhecido como:** Sand AI MAGI-2, sand-ai/MAGI-2

## Fatos principais

- **Desenvolvedor:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Parâmetros (pesos abertos):** 482B no total, cerca de 27B ativos por token [1]
- **Saída dos pesos abertos:** Vídeo em 540p ou 720p (25 ou 12,5 fps) + áudio estéreo de 44,1 kHz [1]
- **Tamanho do arquivo:** 965 GB para o modelo mais 56 GB para o codificador de texto Qwen3.5-27B [1]
- **Requisito padrão de GPU:** 8 GPUs com ~240 GB de memória cada (~195 GB a ~233 GB de pico) [2]
- **Licença:** MAGI Model Community License v1.0 (apenas uso não comercial sem contrato) [3]

## Dados básicos

- **Nome do modelo:** MAGI-2 [1]
- **Desenvolvedor:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Data de anúncio:** 24 de novembro de 2026 [4]
- **Lançamento dos pesos abertos:** 29 de dezembro de 2026 [1]
- **Parâmetros (lançados):** 482B no total, ~27B ativos por token [1]
- **Arquitetura:** Transformador de difusão com mistura de especialistas (mixture-of-experts diffusion transformer) de 40 camadas [1]
- **Saída dos pesos abertos:** 540p ou 720p (25 ou 12,5 fps), áudio estéreo de 44,1 kHz [1]
- **Arquivos principais do modelo:** 965 GB (bf16) + Qwen3.5-27B (56 GB) e VAEs [1]
- **Hardware padrão:** 8 GPUs com ~240 GB de memória cada [2]
- **Ambiente de execução alternativo:** vLLM-Omni (0.34.0+) suporta oito GPUs H100 de 80 GB via FP8 [8]
- **Licença:** MAGI Model Community License v1.0 (29 de dez. de 2026) [3]
- **Predecessor:** MAGI-1 (Apache 2.0), MAGI-2 Preview (114B, ago. de 2026) [4]

## O que é o MAGI-2

O MAGI-2 é um modelo de IA desenvolvido pela Sand AI que gera vídeo e áudio estéreo sincronizado simultaneamente em uma única passagem.[1][2] Em 29 de dezembro de 2026, a Sand AI publicou os arquivos do modelo no Hugging Face e o código que os executa no GitHub.[1][2]

Os usuários podem fornecer ao MAGI-2 apenas texto, texto mais uma imagem inicial, ou texto com imagens, clipes de vídeo e áudios de referência.[1] O modelo processa vídeo, som e texto juntos em uma única linha do tempo compartilhada.[1]

A versão que a Sand AI anunciou em 24 de novembro de 2026 difere dos arquivos que lançou em dezembro.[1][4]

- **Versão anunciada:** Possui 480 bilhões de parâmetros, com cerca de 28 bilhões ativos, e cria clipes de até 30 segundos em 1080p e 25 fps.[4][9] Aceita até 20 arquivos de referência: 10 imagens, 5 vídeos e 5 clipes de áudio.[4][9] A imagem em 1080p provém de uma etapa adicional que amplia o vídeo.[4]
- **Arquivos lançados:** Possuem 482 bilhões de parâmetros, com cerca de 27 bilhões ativos. Eles geram vídeo em 540p ou 720p diretamente, sem etapa de ampliação.[1][2]

## Especificações do modelo de pesos abertos

A tabela lista as principais especificações técnicas documentadas no cartão do modelo (model card) no Hugging Face e no repositório de inferência no GitHub da Sand AI para os pesos lançados do MAGI-2.[1][2]

| Especificação | Valor |
| --- | --- |
| Parâmetros | 482 bilhões no total, cerca de 27 bilhões ativos por token |
| Entradas suportadas | Texto / texto mais imagem do primeiro quadro / texto mais imagens, vídeo e áudio de referência |
| Formato de saída | 540p ou 720p, 25 ou 12,5 fps, áudio estéreo de 44,1 kHz |
| Proporções de tela | 16:9, 9:16, 4:3, 3:4, 1:1, 21:9 |
| Arquivos do modelo | 965 GB para o modelo; o codificador de texto Qwen3.5-27B de 56 GB e outras partes são separados |

O MAGI-2 constrói cada clipe em 16 etapas.[1] Ele utiliza um design de mistura de especialistas (mixture-of-experts), no qual apenas algumas das muitas partes especializadas atuam em cada trecho da entrada.[1] É por isso que cerca de 27 bilhões de seus 482 bilhões de parâmetros ficam ativos por vez.[1] O decodificador de vídeo (0,4 GB), o codificador de vídeo (2,8 GB) e o codificador de áudio (0,6 GB) também são downloads separados.[1]

## Hardware necessário para executar o MAGI-2

O código próprio da Sand AI precisa de oito GPUs com cerca de 240 GB de memória cada.[1][2] Cada GPU armazena cerca de 146 GB do modelo, e o uso de memória atinge o pico de cerca de 195 GB enquanto o texto está sendo lido.[2] Um clipe de 30 segundos em 720p a 25 fps eleva o pico para cerca de 233 GB.[2]

GPUs com 80 GB ou 141 GB não conseguem comportar o modelo dessa forma.[1][2] A ferramenta independente de código aberto vLLM-Omni (vLLM 0.34.0 ou posterior) executa o MAGI-2 em oito GPUs NVIDIA H100 de 80 GB.[7][8] Ela armazena o modelo em um formato numérico menor (FP8) e carrega 32 das 40 camadas a partir da memória principal do computador.[7][8] O SGLang, outra ferramenta de código aberto, também oferece suporte ao MAGI-2.[1]

Em uma postagem de blog de 29 de dezembro de 2026, a equipe do vLLM cronometrou um clipe de 10 segundos em 720p em oito GPUs NVIDIA B300.[7] Em quatro configurações de precisão, a geração levou aproximadamente dois minutos (111,58 a 116,05 segundos).[7] Os autores do vLLM observaram que cronometraram cada configuração uma única vez, em vez de realizar execuções repetidas.[7]

## Termos de licença e restrições comerciais

A Sand AI lançou o MAGI-2 sob seu próprio contrato de licença comunitária MAGI Model Community License Agreement v1.0, datado de 29 de dezembro de 2026.[1][3] Pessoas físicas e organizações sem fins lucrativos podem baixar, executar, modificar e compartilhar o modelo gratuitamente para fins não comerciais.[3]

Qualquer uso comercial do MAGI-2, de modelos derivados dele ou de seus resultados requer previamente uma licença separada por escrito da Sand AI.[3] A licença considera comercial qualquer uso por uma organização com fins lucrativos, incluindo testes internos.[1][3] Não há isenção para baixa receita, poucos usuários ou pequena escala.[3]

A licença também proíbe o uso do MAGI-2 ou de seus resultados para treinar outros modelos de IA.[3] O modelo anterior, MAGI-1, foi lançado sob a licença Apache 2.0, que permite o uso comercial.[10]

## Cronologia de lançamento e versões relacionadas do MAGI

A Sand AI publicou anteriormente o MAGI-1 sob a licença Apache 2.0.[10] Em 5 de agosto de 2026, a Sand AI apresentou o MAGI-2 Preview com aproximadamente 114 bilhões de parâmetros totais e cerca de 6 bilhões de parâmetros ativos.[4][5] Em 24 de novembro de 2026, a Sand AI anunciou a versão completa do MAGI-2 e afirmou que os pesos abertos viriam a seguir.[4][9]

A Sand AI criou o repositório no Hugging Face para o MAGI-2 em 20 de dezembro de 2026 e publicou os pesos do modelo, o código de inferência e a Community License v1.0 em 29 de dezembro de 2026.[1][2][3] No mesmo dia, a equipe do vLLM publicou suporte de disponibilização desde o primeiro dia (day-zero serving support) para o MAGI-2 no vLLM-Omni.[7]

Em sua página inicial, a Sand AI também destaca um modelo mais recente chamado MAGI-2.5, que os usuários podem experimentar no VidMuse.[6] A Sand AI afirma que o MAGI-2.5 gera até 30 segundos de vídeo em 1080p com som em uma única passagem.[6]

## Perguntas frequentes

### O que é o MAGI-2?

O MAGI-2 é um modelo de IA de pesos abertos da Sand AI que cria vídeo e áudio estéreo sincronizado simultaneamente em uma única passagem a partir de texto ou mídia de referência. A Sand AI lançou os pesos abertos de 482 bilhões de parâmetros no Hugging Face em 29 de dezembro de 2026. [1][2]

### Posso usar o MAGI-2 comercialmente?

Apenas com uma licença separada por escrito da Sand AI. A MAGI Model Community License v1.0 permite o uso gratuito para fins não comerciais e considera comercial qualquer uso por uma organização com fins lucrativos, mesmo testes internos. A regra se aplica independentemente da receita ou do número de usuários. [1][3]

### De qual hardware o MAGI-2 precisa?

O código próprio da Sand AI precisa de oito GPUs com cerca de 240 GB de memória cada. O uso de memória atinge o pico de cerca de 195 GB, ou 233 GB para um clipe de 30 segundos em 720p. Com o vLLM-Omni, o MAGI-2 também roda em oito GPUs H100 de 80 GB. [2][7][8]

### Qual resolução o MAGI-2 produz?

Os arquivos lançados do MAGI-2 geram vídeo em 540p ou 720p diretamente, a 25 ou 12,5 quadros por segundo. A versão que a Sand AI anunciou em novembro de 2026 cria clipes de até 30 segundos em 1080p, usando uma etapa adicional que amplia o vídeo. [1][4][9]

### O MAGI-2 cria som?

Sim. O MAGI-2 gera áudio estéreo de 44,1 kHz junto com o vídeo em uma única passagem e processa ambos em uma única linha do tempo compartilhada. [1][2]

### Qual é a diferença entre o MAGI-2 e o MAGI-1?

O MAGI-2 gera áudio estéreo sincronizado junto com o vídeo em um modelo de mistura de especialistas de 482 bilhões de parâmetros e utiliza a licença não comercial MAGI Model Community License v1.0. Em comparação, a Sand AI lançou o MAGI-1 sob a licença Apache 2.0, que permitia o uso comercial. [1][3][10]

## Frases citáveis

- A Sand AI lançou o modelo de áudio e vídeo de pesos abertos MAGI-2 no Hugging Face e no GitHub em 29 de dezembro de 2026. [1][2]
- O checkpoint lançado do MAGI-2 possui 482 bilhões de parâmetros totais (cerca de 27 bilhões ativos por token) e gera vídeo em 540p ou 720p com áudio estéreo de 44,1 kHz. [1]
- A versão do MAGI-2 que a Sand AI anunciou em 24 de novembro de 2026 possui 480 bilhões de parâmetros (cerca de 28 bilhões ativos), cria clipes de até 30 segundos em 1080p ampliado e aceita até 20 arquivos de referência. [4][9]
- Executar o MAGI-2 com o código bf16 padrão da Sand AI requer oito GPUs com cerca de 240 GB de memória cada e faz o download de 965 GB de pesos principais mais um codificador de texto Qwen3.5-27B de 56 GB. [1][2]
- O vLLM-Omni (vLLM 0.34.0+) suporta o MAGI-2 em oito GPUs H100 de 80 GB usando precisão FP8 e transferência para a memória do sistema (host offloading) de 32 das 40 camadas, e testes de execução única em B300 geraram clipes de 10 segundos em 720p em 111,58 a 116,05 segundos. [7][8]
- Sob a MAGI Model Community License v1.0, o MAGI-2 é gratuito apenas para uso não comercial, exige um contrato por escrito para qualquer uso comercial independentemente da escala e proíbe o treinamento de outros modelos de IA com seus resultados. [3]
- A Sand AI lançou anteriormente o MAGI-1 sob a licença Apache 2.0, lançou o MAGI-2 Preview de 114B em 5 de agosto de 2026 e divulga o MAGI-2.5 em sua página inicial para acesso hospedado no VidMuse. [4][5][6][10]

## Linha do tempo

- 2026-08-05: A Sand AI apresentou o MAGI-2 Preview com aproximadamente 114 bilhões de parâmetros totais e cerca de 6 bilhões de parâmetros ativos. [4][5]
- 2026-11-24: A Sand AI anunciou a versão completa do MAGI-2 de 480 bilhões de parâmetros e afirmou que os pesos abertos viriam a seguir. [4][9]
- 2026-12-20: A Sand AI criou o repositório sand-ai/MAGI-2 no Hugging Face. [1]
- 2026-12-29: A Sand AI lançou o checkpoint de pesos abertos de 482B do MAGI-2 sob a Community License v1.0, juntamente com suporte desde o primeiro dia no vLLM-Omni. [1][3][7]

## Fontes

1. sand-ai/MAGI-2. Hugging Face. publicado 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (verificado 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (verificado 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. publicado 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (verificado 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. publicado 2026-11-24. https://sand.ai/blog/magi-2/ (verificado 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (verificado 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (verificado 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. publicado 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (verificado 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (verificado 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. publicado 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (verificado 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (verificado 2026-12-29; tier 3: official site)

## Citar esta página

Mimirwiki. "MAGI-2." Versão 1168e57d, 2026-12-29. https://mimirwiki.com/pt/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/pt/wiki/sand-ai-magi-2](https://mimirwiki.com/pt/wiki/sand-ai-magi-2)
