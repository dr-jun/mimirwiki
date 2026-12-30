---
title: "RepurAgent"
subtitle: "Agentes de IA que procuram novos usos para medicamentos existentes"
canonical_url: https://mimirwiki.com/pt/wiki/repuragent
language: pt
page_class: entity
revision_sha256: 05e79e9332870dd986eaab23ac2804d3b47083e02b50da1b66d11e5dfc4b661c
date_modified: 2026-12-29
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

> O RepurAgent é um sistema de IA da Universidade de Uppsala para reposicionamento de fármacos que reduziu 5.159 compostos a 81 candidatos de alta confiança para uma doença rara, conforme artigo publicado na npj Digital Medicine em 23 de dezembro de 2026. Seis agentes de IA especializados dividem as tarefas enquanto um cientista aprova cada plano antes da execução. Em um teste cego de leucemia mieloide aguda, 18% dos candidatos do RepurAgent foram considerados inéditos e plausíveis, contra 3% de um modelo de linguagem padrão. Em dados publicados de triagem da COVID-19, sua classificação coincidiu de perto com as escolhas de especialistas (AUC-ROC de 0,987, onde 1 é correspondência perfeita). Os fármacos propostos ainda exigem novos testes em laboratório. O código para uso local é gratuito sob a Licença MIT.

O RepurAgent é um sistema de inteligência artificial (IA) de código aberto que ajuda cientistas a buscar novos usos médicos para medicamentos já aprovados (reposicionamento de fármacos). Pesquisadores da Universidade de Uppsala, na Suécia, desenvolveram o RepurAgent em parceria com o consórcio europeu REMEDi4ALL.

**Também conhecido como:** Repuragent, Sistema Agêntico de Reposicionamento de Fármacos (Drug Repurposing Agentic System)

## Fatos principais

- **Desenvolvedores:** Universidade de Uppsala com o consórcio europeu REMEDi4ALL [1]
- **Artigo revisado por pares:** Publicado em 23 de dezembro de 2026 na npj Digital Medicine [1]
- **Arquitetura de agentes:** 6 agentes de IA coordenados com aprovação humana obrigatória do plano [1]
- **Resultado no teste de leucemia:** 18% de candidatos inéditos e plausíveis vs. 3% para o GPT-5.2 [1]
- **Triagem para doença rara:** 81 escolhas de alta confiança entre 5.159 compostos para MSD [1]
- **Licença e acesso:** Código local gratuito sob Licença MIT; aplicativo web sujeito a aprovação [6]

## Dados básicos

- **Nome do sistema:** RepurAgent (Drug Repurposing Agentic System) [5]
- **Desenvolvedores:** Universidade de Uppsala (Bioinformática Farmacêutica) e REMEDi4ALL [1]
- **Publicação científica:** npj Digital Medicine (23 de dezembro de 2026) [1]
- **DOI:** 10.1038/s41746-026-03749-1 [1]
- **Arquitetura:** 6 agentes (Planejamento, Supervisor, Pesquisa, Predição, Dados, Relatório) [1]
- **Supervisão humana:** Um cientista deve aprovar um plano explícito antes da execução [1]
- **Teste de LMA (inédito + plausível):** RepurAgent 18%, GPT-5.2 3%, Google Co-Scientist 12,5% [1]
- **Classificação de COVID-19 (AUC-ROC):** 0,987 sem regras predefinidas; 1,00 com regras predefinidas [1]
- **Priorização para MSD:** 81 candidatos de alta confiança entre 5.159 compostos [1]
- **Licença:** Licença MIT (código local no GitHub) [6]
- **Aplicativo web hospedado:** repuragent.serve.scilifelab.se (aprovação manual de conta) [5]

## O que é o RepurAgent

O RepurAgent é um sistema multiagente de inteligência artificial de código aberto desenvolvido para apoiar o reposicionamento de fármacos, a busca por novos usos médicos para medicamentos já aprovados.[1][5] Pesquisadores da Universidade de Uppsala, na Suécia, desenvolveram o RepurAgent utilizando ferramentas, conjuntos de dados e procedimentos operacionais padrão do consórcio europeu REMEDi4ALL.[1][8]

Muitas ferramentas computacionais encerram sua atuação após gerar uma lista inicial de fármacos candidatos.[2] A Universidade de Uppsala projetou o RepurAgent para auxiliar em todo o ciclo de pesquisa, incluindo buscas na literatura, predição de segurança, análise de dados de ensaios e elaboração de relatórios baseados em evidências.[1][2]

Os autores publicaram a versão 1 da pré-impressão (preprint) no bioRxiv em 22 de abril de 2026 e a atualizaram em 13 de agosto de 2026.[3][4] Posteriormente, Dinh Long Huynh apresentou o RepurAgent em um workshop da NeurIPS 2026 em Paris, em 13 de dezembro de 2026.[2] A revista científica revisada por pares npj Digital Medicine aceitou o artigo em 17 de dezembro de 2026 e o publicou em 23 de dezembro de 2026.[1]

## Como funcionam os seis agentes de IA e a revisão humana

O RepurAgent divide uma solicitação de pesquisa entre seis agentes de IA, que são programas capazes de decidir seu próximo passo e usar ferramentas para concluir uma tarefa.[1][5] Um cientista humano revisa, edita e aprova um plano explícito antes que os agentes executem qualquer análise.[1]

| Agente | Função principal |
| --- | --- |
| Planejamento (Planning) | Divide a solicitação do usuário em etapas executáveis usando protocolos e execuções anteriores |
| Supervisor | Atribui cada etapa a um agente especialista, verifica resultados e acompanha o progresso |
| Pesquisa (Research) | Busca artigos científicos e constrói grafos conectando genes, proteínas, vias biológicas e fármacos |
| Predição (Prediction) | Executa modelos pré-treinados para estimar como os fármacos se movem no organismo e sua possível toxicidade |
| Análise de dados (Data analysis) | Mescla tabelas experimentais, pontua compostos e classifica candidatos a fármacos |
| Relatório (Report) | Compila o resumo final vinculado diretamente às evidências coletadas |

Na versão 2 da base de código local, o supervisor salva o fluxo de trabalho ativo dentro de um arquivo de plano e isola o contexto de cada especialista.[5] O sistema também armazena memória episódica de execuções anteriores bem-sucedidas e consulta 11 documentos de procedimentos operacionais padrão do REMEDi4ALL.[5]

## Resultados de avaliação publicados em três doenças

O artigo publicado na npj Digital Medicine em 23 de dezembro de 2026 avaliou o RepurAgent em três cenários de doenças, abrangendo geração de hipóteses e análise de dados experimentais.[1]

| Doença | Tarefa | Resultado relatado |
| --- | --- | --- |
| Leucemia mieloide aguda (câncer no sangue) | Especialistas em avaliação cega pontuaram os candidatos sem conhecer o sistema de origem | Escolhas inéditas e plausíveis: RepurAgent 18%, GPT-5.2 3%, Google Co-Scientist 12,5% |
| COVID-19 | Reanalisou um conjunto de dados publicados de triagem antiviral | Coincidiu de perto com as escolhas de especialistas sem regras predefinidas (AUC-ROC 0,987) e exatamente com regras predefinidas (1,00) |
| Deficiência múltipla de sulfatases (distúrbio genético ultrarraro) | Classificou 5.159 compostos pelo potencial de reposicionamento | Sinalizou 81 candidatos de alta confiança; especialistas externos corroboraram separadamente 1 candidato promissor |

Na avaliação de leucemia, o modelo de linguagem padrão (GPT-5.2) obteve pontuação superior à do RepurAgent em plausibilidade (0,79 vs. 0,57) e viabilidade de desenvolvimento (developability, 0,58 vs. 0,40).[1] Os autores explicam que 37% das principais sugestões do modelo padrão eram fármacos já utilizados para leucemia mieloide aguda, em comparação com 7% no caso do RepurAgent.[1]

Os pesquisadores não puderam reexecutar o Google Co-Scientist externamente e compararam o RepurAgent com o único conjunto de candidatos publicado pelo Co-Scientist.[1] O artigo ressalta que essa comparação não permite determinar a superioridade geral entre os sistemas.[1] A métrica AUC-ROC mede a precisão de uma classificação em uma escala de 0 a 1. O estudo relata que o RepurAgent reproduziu classificações de especialistas em minutos, em comparação com várias semanas de análise manual.[1]

## Limitações do estudo e conflitos de interesse

O artigo aponta os testes laboratoriais dos fármacos propostos como o próximo passo mais importante.[1] Os candidatos para leucemia não foram testados em experimentos, e o caso da COVID-19 reanalisou dados que já haviam sido publicados.[1]

Para a deficiência múltipla de sulfatases (MSD), especialistas externos destacaram um dos 81 candidatos como promissor. O artigo não revela seu nome devido a restrições de propriedade intelectual.[1] As sugestões do RepurAgent são hipóteses que ainda precisam ser testadas.[1]

Nas declarações éticas do artigo, dois autores (Jordi Carreras Puigvert e Ola Spjuth) informam possuir participações societárias na empresa sueca Pixl Bio AB.[1]

## Como pesquisadores acessam e executam o RepurAgent

A Universidade de Uppsala disponibiliza a versão local para usuário único do RepurAgent no GitHub sob a Licença MIT, permitindo download gratuito e execução local.[5][6] Executar o RepurAgent localmente requer Docker Desktop ou Python 3.12 ou superior com um ambiente de execução Java (Java runtime) para os modelos de predição CPSign, além de uma chave de API da OpenAI.[5]

As execuções locais armazenam conversas, arquivos enviados e bancos de dados diretamente no computador do usuário e disponibilizam o espaço de trabalho apenas na máquina local.[5] A Universidade de Uppsala também hospeda uma versão acessível via navegador em repuragent.serve.scilifelab.se que não exige instalação local, embora a equipe verifique e aprove manualmente novas solicitações de conta.[1][5] Desenvolvedores podem inspecionar o código-fonte da versão web hospedada no repositório separado pharmbio/repuragent-web no GitHub.[1][5][7]

## Perguntas frequentes

### O que é o RepurAgent?

O RepurAgent é um sistema multiagente de IA de código aberto criado pela Universidade de Uppsala e pelo consórcio REMEDi4ALL para ajudar cientistas a encontrar novos usos médicos para medicamentos existentes. Seis agentes especializados cuidam do planejamento, pesquisa bibliográfica, predição de segurança, análise de dados e elaboração de relatórios sob supervisão humana. [1][5][8]

### O RepurAgent descobriu um novo medicamento?

Não. O RepurAgent classificou fármacos candidatos, e nenhum deles se tornou um tratamento até o momento. Ele reduziu 5.159 compostos a 81 candidatos para a deficiência múltipla de sulfatases, e o artigo afirma que experimentos em laboratório ainda são necessários. [1]

### O RepurAgent foi publicado em uma revista revisada por pares?

Sim, a revista científica revisada por pares npj Digital Medicine aceitou o estudo do RepurAgent em 17 de dezembro de 2026 e o publicou em 23 de dezembro de 2026. Anteriormente, os autores publicaram duas versões de pré-impressão no bioRxiv em abril e agosto de 2026. [1][3][4]

### Como o RepurAgent se compara ao Google Co-Scientist?

Na avaliação de leucemia mieloide aguda, especialistas em teste cego classificaram 18% dos candidatos do RepurAgent como inéditos e plausíveis, em comparação com 12,5% do Google Co-Scientist e 3% do GPT-5.2. Os autores observam que avaliaram o Co-Scientist com base em uma única lista publicada de candidatos, de modo que a comparação não determina a superioridade geral do sistema. [1]

### O uso do RepurAgent é gratuito?

A Universidade de Uppsala fornece gratuitamente o código-fonte local do RepurAgent sob a Licença MIT, embora os usuários locais precisem fornecer sua própria chave de API da OpenAI. Pesquisadores também podem solicitar acesso à versão web hospedada no SciLifeLab, onde a equipe aprova as contas manualmente. [5][6][7]

### O RepurAgent precisa de um humano?

Sim, o RepurAgent exige supervisão humana no início de cada tarefa. Um cientista deve revisar e aprovar um plano de execução explícito antes que os seis agentes de IA realizem buscas, predições ou análises de dados. [1][5]

## Frases citáveis

- Pesquisadores da Universidade de Uppsala publicaram o estudo revisado por pares sobre o RepurAgent na revista npj Digital Medicine em 23 de dezembro de 2026, após aceitação em 17 de dezembro de 2026. [1]
- O RepurAgent utiliza seis agentes de IA especializados e exige que um cientista humano aprove um plano explícito antes de executar as tarefas. [1][5]
- Em um teste cego de leucemia mieloide aguda, 18% dos candidatos do RepurAgent foram classificados como inéditos e plausíveis, em comparação com 3% do GPT-5.2 e 12,5% do Google Co-Scientist. [1]
- O GPT-5.2 obteve pontuação superior à do RepurAgent em plausibilidade geral (0,79 vs. 0,57) e viabilidade de desenvolvimento (0,58 vs. 0,40), em grande parte porque 37% das escolhas do GPT-5.2 eram medicamentos já conhecidos para leucemia, contra 7% no RepurAgent. [1]
- Em dados retrospectivos de triagem da COVID-19, o RepurAgent correspondeu às classificações de compostos feitas por especialistas com uma AUC-ROC de 0,987 sem regras predefinidas e de 1,00 com regras predefinidas. [1]
- Para a deficiência múltipla de sulfatases, o RepurAgent reduziu 5.159 compostos a 81 candidatos de alta confiança, e especialistas externos corroboraram um candidato promissor cujo nome não foi revelado por razões de propriedade intelectual. [1]
- A Universidade de Uppsala distribui o código local do RepurAgent sob a Licença MIT e hospeda uma versão web com aprovação manual cujo código-fonte é publicado no GitHub. [5][6][7]

## Linha do tempo

- 2026-04-22: Pesquisadores da Universidade de Uppsala publicaram a versão 1 da pré-impressão do RepurAgent no bioRxiv. [4]
- 2026-08-13: Os autores lançaram a versão 2 da pré-impressão do RepurAgent no bioRxiv. [3]
- 2026-12-13: Dinh Long Huynh apresentou o RepurAgent no workshop ML4Molecules da NeurIPS 2026, em Paris. [2]
- 2026-12-17: A revista científica revisada por pares npj Digital Medicine aceitou o manuscrito do RepurAgent. [1]
- 2026-12-23: A npj Digital Medicine publicou on-line o artigo revisado por pares do RepurAgent com o DOI 10.1038/s41746-026-03749-1. [1]

## Fontes

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. publicado 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (verificado 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. Uppsala University. publicado 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (verificado 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. publicado 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (verificado 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. publicado 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (verificado 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (verificado 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (verificado 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (verificado 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (verificado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "RepurAgent." Versão 05e79e93, 2026-12-29. https://mimirwiki.com/pt/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/pt/wiki/repuragent](https://mimirwiki.com/pt/wiki/repuragent)
