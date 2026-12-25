---
title: "RepurAgent"
subtitle: "Sistema multiagente de IA supervisionado por humanos para pesquisa computacional de reposicionamento de fármacos"
canonical_url: https://mimirwiki.com/pt/wiki/repuragent
language: pt
page_class: entity
revision_sha256: 0ed071aa739d786677bc026a2c51f0a3851dd69dd59301858a1af852212bca1a
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/repuragent.md
  txt: https://mimirwiki.com/pt/wiki/repuragent.txt
  json: https://mimirwiki.com/pt/wiki/repuragent.json
  jsonld: https://mimirwiki.com/pt/wiki/repuragent.jsonld
translations:
  en: https://mimirwiki.com/wiki/repuragent
  ko: https://mimirwiki.com/ko/wiki/repuragent
  ja: https://mimirwiki.com/ja/wiki/repuragent
  zh: https://mimirwiki.com/zh/wiki/repuragent
  es: https://mimirwiki.com/es/wiki/repuragent
  de: https://mimirwiki.com/de/wiki/repuragent
  fr: https://mimirwiki.com/fr/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  it: https://mimirwiki.com/it/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/pt/wiki/repuragent](https://mimirwiki.com/pt/wiki/repuragent)

# RepurAgent

> O RepurAgent é uma estrutura multiagente de IA de código aberto com supervisão humana (human-in-the-loop), desenvolvida pela Universidade de Uppsala e colaboradores do consórcio REMEDi4ALL para pesquisas de reposicionamento de fármacos. Documentado em um preprint no bioRxiv (versão 2 mais recente, de 13 de agosto de 2026), sem publicação confirmada na revista Nature, seus resultados relatados para leucemia, COVID-19 e doenças raras representam avaliações computacionais e retrospectivas reportadas pelos pesquisadores, e não tratamentos clínicos confirmados.

RepurAgent (também estilizado como Repuragent em seu repositório de código-fonte) é um sistema hierárquico de inteligência artificial multiagente supervisionado por humanos, projetado para apoiar a pesquisa computacional de reposicionamento de fármacos, desde a geração de hipóteses até a análise experimental. Desenvolvido por pesquisadores do Grupo de Pesquisa em Bioinformática Farmacêutica da Universidade de Uppsala e instituições europeias colaboradoras dentro do consórcio REMEDi4ALL, financiado pela União Europeia, o sistema combina um agente de planejamento e um agente supervisor com quatro subagentes especializados em pesquisa, previsão, análise de dados e geração de relatórios. Em 23 de dezembro de 2026, o projeto encontra-se documentado em um pré-print no bioRxiv (versão 1 publicada em 22 de abril de 2026; versão 2 publicada em 13 de agosto de 2026), sem publicação confirmada em periódico revisado por pares. Sua base de código local para usuário único é distribuída no GitHub sob a licença MIT, enquanto seu repositório web complementar não possui arquivo de licença.

**Também conhecido como:** Repuragent, Drug Repurposing Agentic System, 레퍼에이전트

## Fatos principais

- **DOI do preprint:** 10.64898/2026.04.20.719538 (bioRxiv v1 e v2) [1]
- **Versão mais recente do preprint:** v2 (publicada em 2026-08-13) [1]
- **Licença do repositório local:** Licença MIT (pharmbio/repuragent) [5]
- **Licença do repositório web:** Nenhum arquivo de licença presente (pharmbio/repuragent-web) (em 2026-12-23) [6]

## Dados básicos

- **Desenvolvedores:** Grupo de Pesquisa em Bioinformática Farmacêutica (Universidade de Uppsala) e colaboradores do REMEDi4ALL [2]
- **Status do preprint:** Preprint no bioRxiv (v1: 2026-04-22; v2: 2026-08-13); nenhuma publicação revisada por pares confirmada [1]
- **Autor correspondente:** Ola Spjuth (Universidade de Uppsala) [2]
- **Arquitetura:** Planejamento, supervisor e 4 subagentes (pesquisa, predição, dados, relatório) [1]
- **Licença do código local:** Licença MIT (Copyright 2026 pharmb.io) [5]
- **Licença do código web:** Nenhuma detectada [6]
- **Contexto do consórcio:** REMEDi4ALL (subvenção Horizon Europe 101057442) [1]
- **Infraestrutura hospedada:** SciLifeLab Serve (requer aprovação manual de conta) [4]

## Visão geral e contexto de pesquisa do RepurAgent

O RepurAgent foi criado por uma equipe de pesquisa multi-institucional liderada pelo Departamento de Biociências Farmacêuticas e pelo Science for Life Laboratory (SciLifeLab) da Universidade de Uppsala, em conjunto com colaboradores do Karolinska Institutet, Chemical Biology Consortium Sweden, Fraunhofer ITMP, Universidade de Helsinque (FIMM), Centro Médico Universitário de Göttingen (University Medical Centre Göttingen) e Pixl Bio AB.[1][2] O SciLifeLab é uma infraestrutura nacional sueca de pesquisa em ciências da vida fundada em 2010 pelo Karolinska Institutet, Real Instituto de Tecnologia KTH (KTH Royal Institute of Technology), Universidade de Estocolmo e Universidade de Uppsala.[8] O projeto baseia-se em ferramentas, dados e procedimentos operacionais padrão (POPs; em inglês, SOPs) desenvolvidos no âmbito do REMEDi4ALL, uma plataforma de reposicionamento de fármacos financiada pela União Europeia com apoio da subvenção 101057442 do programa Horizon Europe.[1][7]

Na declaração de conflito de interesses de ambos os preprints no bioRxiv, dois autores (Jordi Carreras Puigvert e Ola Spjuth) declaram participação societária na Pixl Bio AB.[1][2] A documentação do projeto descreve o RepurAgent como uma estrutura de prova de conceito concebida para orquestrar fluxos de trabalho computacionais de múltiplas etapas sob supervisão humana (human-in-the-loop), em vez de substituir cientistas humanos ou atuar como um modelo autônomo de descoberta de fármacos.[1][4]

## Arquitetura multiagente do RepurAgent e atualizações da Versão 2

De acordo com os preprints no bioRxiv e o arquivo README do repositório no GitHub, o RepurAgent utiliza um design multiagente hierárquico composto por um agente de planejamento, um agente supervisor e quatro subagentes especializados.[1][4]

| Componente | Função documentada |
| --- | --- |
| Agente de planejamento | Divide solicitações em fluxos de trabalho executáveis usando POPs, literatura e episódios anteriores |
| Agente supervisor | Redige instruções de etapas, delega tarefas aos subagentes, verifica resultados e acompanha o arquivo `plan.md` |
| Agente de pesquisa | Executa buscas na literatura, recuperação de POPs, resolução de identificadores de doenças e mineração de grafos de conhecimento (OpenTargets, ChEMBL, UniProt, Reactome, KEGG, GWAS) |
| Agente de predição | Executa modelos ADMET pré-treinados do CPSign (inibição de CYP, hERG, Ames, P-gp, PAMPA, barreira hematoencefálica [BBB], solubilidade, lipofilicidade) |
| Agente de dados | Inspeciona tabelas enviadas, pontua e classifica candidatos, executa análises estatísticas e gera gráficos |
| Agente de relatório | Compila os resultados da execução em um resumo final vinculado a evidências |

O arquivo README observa que a Versão 2 introduziu rastreamento de plano baseado em arquivo (`plan.md`), um monitor persistente de tarefas na interface do usuário, isolamento de contexto entre o supervisor e os subagentes, e um mecanismo combinado (ensemble) de recuperação de POPs que une busca BM25 e busca densa ParentDocument em 11 documentos de POPs do REMEDi4ALL (expandido de 4).[4] A memória episódica armazena planos bem-sucedidos apenas quando um usuário seleciona explicitamente "Remember this plan" ("Lembrar este plano"), e o estado da conversa é salvo em pontos de verificação no SQLite.[4] A instância web multiusuário hospedada roda no SciLifeLab Serve e requer aprovação manual de conta, enquanto a aplicação local para usuário único é executada via Docker ou Python 3.12+ com uma chave de API da OpenAI e Java Runtime Environment (para o CPSign).[4]

## Estudos de caso do RepurAgent relatados pelos pesquisadores (versões 1 e 2 do preprint)

Ambos os preprints no bioRxiv relatam avaliações em três cenários de doenças, com afirmações revisadas e métricas atualizadas entre a versão 1 (publicada em 22 de abril de 2026) e a versão 2 (publicada em 13 de agosto de 2026).[1][2] Todos os números abaixo são resultados computacionais, retrospectivos ou de avaliação por especialistas relatados pelos pesquisadores nos preprints, e não eficácia clínica confirmada ou tratamentos aprovados.[1][2]

- **Leucemia Mieloide Aguda (LMA / AML):** Na versão 1 (também espelhada na página de publicações do grupo de Uppsala), os pesquisadores relataram recuperar até 97% das vias relevantes para a doença identificadas pelo Google Co-Scientist em até 60 minutos.[2][3] Na versão 2, o resumo substituiu essa síntese por uma avaliação cega de especialistas indicando que o RepurAgent produziu candidatos mais inéditos e mecanisticamente plausíveis do que uma linha de base de modelo de linguagem grande (LLM) padrão.[1]
- **Triagem antiviral para COVID-19 (retrospectiva):** Os pesquisadores relataram colaboração experimental adaptativa priorizando compostos sem limiares predefinidos e sinalizando fatores de confusão não detectados na revisão manual, com AUC-ROC relatada de até 0,98 na versão 1 e até 0,99 na versão 2.[1][2]
- **Deficiência Múltipla de Sulfatases (DMS / MSD):** De um conjunto de 5.000 compostos, os pesquisadores relataram a priorização de 82 candidatos de alta confiança na versão 1 e 81 na versão 2, descritos como corroborados por especialistas da área.[1][2]

Nas notas de rodapé de revisão da versão 2, os autores restringiram explicitamente suas afirmações, removendo termos que sugeriam descoberta autônoma de ponta a ponta e esclarecendo que vários desfechos de avaliação servem como indicadores indiretos (proxies), e não como prova de translação clínica.[1]

## Status de publicação, licenciamento e questões em aberto do RepurAgent

Até 23 de dezembro de 2026, o registro científico primário do RepurAgent confirmado por acesso direto é o preprint no bioRxiv `10.64898/2026.04.20.719538` (versão 1 publicada em 22 de abril de 2026; versão 2 publicada em 13 de agosto de 2026), listado pelo bioRxiv sob uma licença CC-BY 4.0 Internacional.[1][2] Nenhum artigo revisado por pares na revista Nature ou DOI da Nature foi confirmado durante as verificações de fontes em 23 de dezembro de 2026; portanto, este verbete baseia-se exclusivamente nos preprints do bioRxiv e nos registros dos repositórios.[1][2][3]

A inspeção direta dos repositórios no GitHub mostra licenciamentos distintos em 23 de dezembro de 2026: o repositório local para usuário único `pharmbio/repuragent` inclui um arquivo `LICENSE` que o disponibiliza sob a **Licença MIT** (`Copyright (c) 2026 pharmb.io`), ao passo que o repositório web complementar `pharmbio/repuragent-web` não contém nenhum arquivo `LICENSE`.[4][5][6] A replicação independente de benchmarks por terceiros, a validação clínica prospectiva em laboratório experimental (wet-lab) dos candidatos priorizados e o status de revisão por pares permanecem não confirmados nas fontes analisadas.[1][2]

## Perguntas frequentes

### O RepurAgent foi publicado na revista Nature?

Nenhuma publicação revisada por pares na Nature nem DOI da Nature foram confirmados nas fontes verificadas em 23 de dezembro de 2026. O registro científico verificado consiste no preprint do bioRxiv 10.64898/2026.04.20.719538 (versão 1 publicada em 22 de abril de 2026; versão 2 publicada em 13 de agosto de 2026). [1][2][3]

### Os achados do RepurAgent para LMA, COVID-19 ou DMS comprovam tratamentos clínicos?

Não. Os resultados relatados para Leucemia Mieloide Aguda, triagem retrospectiva de COVID-19 e Deficiência Múltipla de Sulfatases são avaliações computacionais, retrospectivas ou corroboradas por especialistas relatadas pelos autores em preprint, e não ensaios clínicos ou tratamentos médicos confirmados. [1][2]

### Qual licença de software cobre o RepurAgent no GitHub?

O repositório local para usuário único pharmbio/repuragent é distribuído sob a Licença MIT (Copyright 2026 pharmb.io). Até 23 de dezembro de 2026, o repositório web complementar pharmbio/repuragent-web não inclui um arquivo de licença. [5][6]

### Como diferem as versões 1 e 2 no bioRxiv?

A versão 2 (13 de agosto de 2026) restringiu afirmações sobre descoberta autônoma, esclareceu que alguns desfechos são indicadores indiretos (proxies), adicionou linhas de base não agênticas e uma avaliação cega por especialistas para LMA, e atualizou os números relatados de AUC-ROC de até 0,98 para 0,99 em COVID-19 e de 82 para 81 candidatos em DMS. [1][2]

## Frases citáveis

- O RepurAgent está documentado no preprint do bioRxiv 10.64898/2026.04.20.719538 (v1 publicada em 22 de abril de 2026; v2 publicada em 13 de agosto de 2026), sem publicação revisada por pares na Nature confirmada até 23 de dezembro de 2026. [1][2]
- O RepurAgent utiliza um agente de planejamento, um agente supervisor e quatro subagentes especializados (pesquisa, predição, dados e relatório) sob supervisão humana (human-in-the-loop). [1][4]
- O repositório local pharmbio/repuragent é licenciado sob a Licença MIT, enquanto o repositório pharmbio/repuragent-web não apresenta arquivo de licença até 23 de dezembro de 2026. [5][6]
- O RepurAgent utiliza dados, ferramentas e 11 procedimentos operacionais padrão do consórcio REMEDi4ALL financiado pela UE (subvenção Horizon Europe 101057442). [1][4][7]
- No preprint v2 do bioRxiv, os pesquisadores relataram AUC-ROC de até 0,99 na triagem retrospectiva de COVID-19 e 81 candidatos priorizados para DMS entre 5.000 compostos (em comparação com 0,98 e 82 na v1). [1][2]
- Todos os resultados relatados nos estudos de caso de doenças são avaliações em preprint reportadas pelos autores, e não tratamentos clínicos confirmados. [1][2]

## Linha do tempo

- 2026-04-22: É publicada a versão 1 do preprint no bioRxiv (10.64898/2026.04.20.719538v1). [2]
- 2026-08-13: É publicada a versão 2 do preprint no bioRxiv (10.64898/2026.04.20.719538v2) com afirmações mais restritas e métricas de validação revisadas. [1]

## Fontes

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. publicado 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (verificado 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. publicado 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (verificado 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). publicado 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (verificado 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (verificado 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (verificado 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (verificado 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (verificado 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (verificado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "RepurAgent." Versão 0ed071aa, 2026-12-23. https://mimirwiki.com/pt/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/pt/wiki/repuragent](https://mimirwiki.com/pt/wiki/repuragent)
