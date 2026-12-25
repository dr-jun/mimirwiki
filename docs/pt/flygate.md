---
title: "FlyGate"
subtitle: "Fluxo de trabalho de agentes de IA de código aberto que conecta a predição de ligação de fármacos pré-comercialização e a revisão de eventos adversos pós-comercialização"
canonical_url: https://mimirwiki.com/pt/wiki/flygate
language: pt
page_class: entity
revision_sha256: f6b5e68e1589bdaa81c35cca5860a8d74bf0ab8f8c34e525f201e620f2dae5a3
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/flygate.md
  txt: https://mimirwiki.com/pt/wiki/flygate.txt
  json: https://mimirwiki.com/pt/wiki/flygate.json
  jsonld: https://mimirwiki.com/pt/wiki/flygate.jsonld
translations:
  en: https://mimirwiki.com/wiki/flygate
  ko: https://mimirwiki.com/ko/wiki/flygate
  ja: https://mimirwiki.com/ja/wiki/flygate
  zh: https://mimirwiki.com/zh/wiki/flygate
  es: https://mimirwiki.com/es/wiki/flygate
  de: https://mimirwiki.com/de/wiki/flygate
  fr: https://mimirwiki.com/fr/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  it: https://mimirwiki.com/it/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/pt/wiki/flygate](https://mimirwiki.com/pt/wiki/flygate)

# FlyGate

> O FlyGate é um fluxo de trabalho de agentes de IA de código aberto sob licença Apache-2.0 que integra a predição de ligação pré-comercialização (FlyDiscovery) à triagem de eventos adversos pós-comercialização do FAERS da FDA (FlyVigilance) e a um crítico de alegações em três estágios. A equipe FlyGate venceu o hackathon realizado paralelamente ao AI Day Seoul em novembro de 2026, recebendo um sistema NVIDIA DGX Spark. Segundo os materiais do projeto, as métricas de avaliação baseiam-se em reproduções autodeclaradas, não configurando monitoramento em tempo real ou aconselhamento clínico.

FlyGate (Project-FlyGate) é um projeto de software de IA agêntica de código aberto (Apache-2.0) desenvolvido na Coreia do Sul que conecta a previsão de ligação fármaco-alvo pré-comercialização (FlyDiscovery) e a revisão de eventos adversos pós-comercialização (FlyVigilance) em um único fluxo de trabalho projetado para rejeitar alegações que vão além das evidências de suporte. Seu código-fonte e sua documentação estão publicados no GitHub com um painel web em flygate.kr e uma interface de linha de comando (CLI) local que exige uma chave de API da NVIDIA.

**Também conhecido como:** Project-FlyGate, FlyDiscovery, FlyVigilance

## Fatos principais

- **Licença:** Apache-2.0 (código aberto) [5]
- **Módulos:** FlyDiscovery (pré-comercialização) + FlyVigilance (pós-comercialização) [5]
- **Prêmio em hackathon:** Vencedor (NVIDIA DGX Spark) no hackathon do AI Day Seoul 2026 (finais em 10 de nov. de 2026) (em 2026-11-15) [1]
- **Escopo de dados FAERS (autodeclarado):** 2012T4 a 2026T2 (55 trimestres; 17.585.242 casos únicos) (em 2026-09-28) [6]
- **Requisitos de execução:** macOS, Linux ou Windows WSL; Python 3.10+; chave de API da NVIDIA (chave TypeSafe opcional) [5]

## Dados básicos

- **Nome do Projeto:** FlyGate (Project-FlyGate) [5]
- **Componentes:** FlyDiscovery (pré-comercialização) e FlyVigilance (pós-comercialização) [5]
- **Licença:** Apache-2.0 [5]
- **Composição da Equipe:** Equipe de 5 integrantes composta por pesquisadores de descoberta de fármacos/IA médica e um farmacêutico em exercício [2]
- **Prêmio:** Vencedor do hackathon, contemplado com o NVIDIA DGX Spark (AI Day Seoul 2026) (em 2026-11-15) [1]
- **Tecnologias Principais:** NVIDIA Nemotron, BioNeMo NIM, Agent Skills, NemoClaw/OpenShell/OpenClaw, TypeSafe AI Jev [7]
- **Site:** https://flygate.kr/ [4]
- **Repositório:** github.com/Team-FlyGate/Project-FlyGate [5]

## Visão geral do FlyGate, composição da equipe e prêmio no hackathon de 2026

O **FlyGate** (`Project-FlyGate`) é um projeto de agentes de IA de código aberto (Apache-2.0) que integra a análise de ligação de candidatos a fármacos pré-comercialização e a revisão de eventos adversos pós-comercialização em um único fluxo de trabalho, utilizando uma camada crítica para bloquear conclusões que excedam as evidências citadas.[4][5] De acordo com o Digital Insight (11 de novembro de 2026), a equipe FlyGate é formada por cinco integrantes, incluindo pesquisadores de descoberta de fármacos e IA médica e um farmacêutico em exercício; a documentação do projeto descreve ainda formações que abrangem análise de biodados, ômicas espacial e de célula única (single-cell and spatial omics), pesquisa de IA em patologia e radiologia, ciência de dados hospitalares e revisão especializada em farmácia.[2][5]

Em novembro de 2026, o FlyGate venceu um hackathon coorganizado pela [NVIDIA](https://mimirwiki.com/pt/wiki/nvidia) e pela Fastcampus (Day1Company), com finais realizadas em 10 de novembro de 2026 no COEX, em Seul, durante o NVIDIA AI Day Seoul 2026.[1][2] Segundo o blog oficial da NVIDIA (datado de 15 de novembro de 2026 na página) e o Blockchain.News (16 de novembro de 2026), cinco finalistas construíram agentes utilizando o ambiente de execução OpenShell, e a equipe vencedora, FlyGate, recebeu um sistema NVIDIA DGX Spark.[1][3]

As fontes utilizam nomes diferentes para o evento de hackathon:[1][2][3][4] - **Blog oficial da NVIDIA** (15 de novembro de 2026) e **Blockchain.News** (16 de novembro de 2026): "Hangul Day hackathon" (hackathon do Dia do Hangul, coorganizado com a Fastcampus).[1][3] - **Digital Insight** (11 de novembro de 2026): "Agentic AI 해커톤" (Agentic AI Hackathon), realizado no programa Agentic AI 10x Bootcamp Community Day do NVIDIA AI Day Seoul 2026.[2] - **Site e repositório do projeto** (`flygate.kr`, README do GitHub): "NVIDIA Korea Agentic AI Hackathon 2026" (e "NVIDIA Agentic AI Hackathon 2026" nos materiais gráficos de premiação).[4][5]

## Arquitetura em dois estágios do FlyGate e pilha de tecnologias NVIDIA

De acordo com a documentação de arquitetura do projeto (`ARCHITECTURE.md`, v3.0.0, datada de 28 de setembro de 2026), o FlyGate combina dois módulos por meio da CLI `flygate` dentro de uma implantação **NVIDIA NemoClaw**, **OpenClaw** e **OpenShell**, utilizando o empacotamento **NVIDIA Agent Skills**.[5][7] Regras determinísticas e consultas SQL processam verificações que não exigem geração de linguagem, um modelo de julgamento não autorregressivo (**Jev** da TypeSafe AI) retorna probabilidades para perguntas fixas em uma única passagem, e modelos de linguagem **NVIDIA Nemotron** cuidam da redação de memorandos de avaliação, da estruturação de formulários nacionais coreanos e das verificações de segurança.[5][7]

- **Etapa 1: FlyDiscovery (pré-comercialização)**: Utiliza o inibidor aprovado de PARP1 **niraparibe** (niraparib) como caso de demonstração e invoca modelos **NVIDIA BioNeMo NIM** em sequência: **MSA-Search** (alinhamento múltiplo de sequências), **OpenFold3** (predição de estrutura proteína-ligante), **DiffDock** (ancoragem de pose de ligação / docking) e **Boltz-2** (predição de afinidade de ligação), seguidos por um crítico de três estágios alimentado pelo **NVIDIA Nemotron 3 Super** para verificação de vereditos.[5][7]
- **Etapa 2: FlyVigilance (pós-comercialização)**: Processa relatos de eventos adversos do Sistema de Notificação de Eventos Adversos da FDA dos EUA (**FAERS**; escopo do armazém de dados do projeto de **2012T4 a 2026T2**, 55 trimestres, 17.585.242 casos únicos).[5][6] Ele verifica os quatro elementos mínimos de relato do ICH (notificador, paciente, medicamento suspeito, evento adverso) por meio de regras, consulta bulas de medicamentos aprovadas pela FDA via openFDA (excluindo as seções de contraindicação das contagens de reações adversas descritas em bula), executa uma chamada de julgamento de sete perguntas e aplica uma política de decisão com uma rede de segurança de **Eventos Médicos Designados da EMA (DME, 62 termos preferenciais do MedDRA)**.[7][8] Estatísticas de desproporcionalidade (**PRR**, **ROR**, **IC025** e um limiar de **SDR** de critério triplo: critérios de Evans somados a ROR025 > 1 e IC025 > 0) são calculadas em SQL para que os modelos não possam alterar os números.[7] A prioridade de revisão é apresentada como uma **classe de farmacovigilância (PV class)** (status na bula × SDR) acompanhada de sinalizadores como alerta em caixa (boxed warning), viés de notificação e suporte na literatura, em vez de apenas uma nota única baseada em letra.[7][8]
- **Modo coreano e camada crítica**: Inclui a estruturação de formulários nacionais de notificação da Coreia (aviso MFDS 2023-057), o algoritmo coreano de avaliação de causalidade ver 2.0 e um modo de regra de notificação coreana de 15 dias (baseado em reações adversas graves a medicamentos cuja causalidade não pode ser descartada).[7][8] Memorandos escalonados do Sistema 2 redigidos pelo **Nemotron 3 Super** (com fallback para Ultra 550B e 3.5 Lightning 30B) passam por um crítico de três estágios: (T1) verificação de existência do ID de evidência, (T2) verificação por oráculo numérico (tolerância de ±1,1% em relação aos dados de origem) e (T3) 13 regras contra superinterpretação combinadas com o **Nemotron Safety Guard 8B v3** e o **Nemotron 3.5 Content Safety** (política personalizada de farmacovigilância) verificados por alegação.[5][6][7]
- **Visualização de conectoma**: O painel inclui uma visualização do conectoma de Drosophila **MaleCNS v1.0** (49.244 neurônios, CC-BY 4.0) usada exclusivamente para ilustrar a topologia de roteamento do agente, e não como evidência clínica.[4][5][7]

## Resultados e condições das avaliações autodeclaradas do FlyGate

Todos os números de desempenho publicados em `flygate.kr` e em `EVALUATION.md` (datado de 28 de setembro de 2026) são **autoavaliações do projeto** produzidas por scripts no repositório; nenhuma auditoria independente de benchmark por terceiros foi verificada.[4][5][6] Segundo os materiais do projeto, as medições foram conduzidas sob as seguintes condições:[4][5][6]

| Área de avaliação (materiais do projeto) | Condição de avaliação | Resultado relatado |
| --- | --- | --- |
| Triagem pós-comercialização (FlyVigilance) | 440 casos reais do FAERS 2026T2 (250 graves, 190 não graves), **códigos de desfecho mascarados**; vs. pergunta única ao mesmo modelo de julgamento | 247/250 casos graves chegaram à revisão (vs. 234/250; p de McNemar = 0,0044); fila de prioridade humana caiu de 302 para 138 casos (p = 3,6e-48); não graves escalonados caíram de 68 para 3 [6][8] |
| Latência de julgamento reflexo | Julgamento de 7 perguntas (TypeSafe AI Jev) vs. geração autorregressiva do Nemotron 3.5 Lightning (27 casos); painel também relata mediana para n=440 | Mediana de 296 ms vs. 2.286 ms (27 casos); painel cita mediana de 295,7 ms (n=440) [4][6] |
| Conjuntos públicos de referência (modo baseado em conhecimento) | OMOP (387 pares avaliáveis) e EU-ADR (93 pares), nomes de medicamentos e reações visíveis | AUC de 0,960 (OMOP) e 0,983 (EU-ADR), vs. melhores métricas estatísticas de 0,815 e 0,919 [6] |
| Verificação prospectiva de SDR (Harpaz) | Relatos legados do AERS pré-2013 (2004T1 a 2012T3; 57 positivos, 70 negativos) | SDR de critério triplo sinalizou 21/57 alterações de bula com 1/70 falso alarme (VPP 0,95) [6] |
| Teste de injeção no crítico de superinterpretação | 8 casos graves reais com alegações falsas deliberadamente inseridas e alegações de controle válidas | 31/31 alegações falsas rejeitadas; 6/6 controles válidos aprovados (de 6/8 memorandos aprovados pelo crítico) [6] |
| Camada isolada de proteção de política de PV | 50 frases escritas manualmente (não usadas para ajustar a política); Safety Guard 8B v3 vs. Content Safety + política de PV | Acurácia de 0,58 a 0,84; nas alegações injetadas, 7/7 de causalidade por PRR e 8/8 de incidência fabricada detectadas (1/6 falso positivo em controle válido) [6] |
| Leitura e reclassificação de literatura | 598 artigos do PubMed (vs. indexação MEDLINE); 575 artigos em 30 pares para o reclassificador (reranker) Nemotron | Concordância de desenho de estudo de 92,0%; proporção de artigos relevantes no top 6 de 0,650 a 0,850 [6] |
| Predições pré-comercialização (FlyDiscovery) | PARP1 PDB `4R6E` cadeia A + niraparibe (350 átomos CA); 39 compostos do ChEMBL | RMSD CA do OpenFold3 de 1,0 Å; redocking do DiffDock de 0,71 Å; correlação de Spearman do Boltz-2 de 0,767 [4][5] |

Os materiais do projeto também relatam resultados piloto mais modestos: em um piloto com o **SIDER 4.1** (31 medicamentos, 64.796 pares, dados de bula de 2015), os critérios de Evans atingiram sensibilidade de **0,304** (e mais da metade dos pares descritos em bula não acionou um SDR), e em um piloto com o **Open Targets 26.09** (17.472 pares mapeados), a pontuação de associação alvo-doença alcançou AUC de **0,559**, com 68,4% das linhas pontuando zero.[6]

## Configuração do FlyGate, registro de revisão farmacêutica e limitações declaradas

O código-fonte do FlyGate é distribuído sob a licença **Apache-2.0** em `github.com/Team-FlyGate/Project-FlyGate`.[5] Os materiais do projeto listam macOS, Linux ou Windows WSL, Python 3.10+ e uma **chave de API da NVIDIA** (com uma chave TypeSafe listada como opcional) como requisitos de instalação.[5] A instalação é documentada via `./scripts/install_flygate.sh`, expondo a CLI `flygate` interativa e via script (`discover`, `signals`, `grade`, `triage`, `critic`, `kr-causality` e `watch`).[5] Dentro de sua política de sandbox OpenShell (`agent/policy/flygate.yaml`), as conexões de saída são negadas por padrão (deny-by-default), sem caminho permitido para e-mail, aplicativos de mensagens, portais regulatórios ou GitHub para o envio externo de relatórios, e o agente é executado como um usuário `sandbox` sem privilégios de root.[5][7]

De acordo com o arquivo `PHARMACIST_REVIEW.md` (datado de 28 de setembro de 2026), o projeto incorporou 15 itens de revisão elaborados por um farmacêutico em exercício, incluindo a separação entre a gravidade do alerta em caixa (boxed warning) e a certeza da evidência, a exclusão das seções de contraindicação das contagens de reações adversas descritas em bula, a adição da rede de segurança de 62 termos DME da EMA, a sinalização de viés de notificação (observando, por exemplo, que 94,9% dos relatos de isotretinoína e doença inflamatória intestinal no FAERS entre 2012T4 e 2026T2 vieram de advogados) e a medição da triagem com códigos de desfecho mascarados.[8]

Tanto o site `flygate.kr` quanto a documentação do projeto declaram limites operacionais explícitos:[4][5][7][8] - **Reprodução armazenada, não vigilância em tempo real**: O painel web reproduz resultados de avaliação salvos e **não** constitui um sistema de monitoramento de pacientes em tempo real.[4] - **Não é autoridade clínica ou regulatória**: O FlyGate é uma ferramenta de pesquisa e suporte à decisão e **não substitui o diagnóstico clínico ou as decisões regulatórias**.[4] - **Determinação final humana**: Não há caminho automatizado para submissão externa de relatos; as determinações finais de notificação e causalidade permanecem sob responsabilidade humana.[4][5][7] - **Bulas nacionais não integradas**: A documentação do projeto observa que as bulas de medicamentos do MFDS (Coreia do Sul) ainda não são consultadas automaticamente porque o portal público bloqueia a coleta automatizada (crawling), de modo que o status na bula nacional é marcado como não verificado.[8]

## Perguntas frequentes

### O que é o FlyGate e qual a diferença entre o FlyDiscovery e o FlyVigilance?

O FlyGate é um fluxo de trabalho de agentes de IA de código aberto sob licença Apache-2.0 construído sobre ferramentas da NVIDIA. O FlyDiscovery abrange a predição de estrutura de alvos pré-comercialização, ancoragem molecular (docking) e avaliação de afinidade de ligação usando modelos BioNeMo NIM (demonstrado com niraparibe e PARP1), enquanto o FlyVigilance abrange a triagem de eventos adversos pós-comercialização do FAERS da FDA, consulta de bulas, estatísticas de desproporcionalidade, leitura de literatura e verificação de alegações. [5][7]

### O FlyGate pode ser usado para diagnóstico clínico, monitoramento de pacientes ou submissões regulatórias?

Não. O site oficial do FlyGate afirma que seu painel reproduz resultados de avaliação armazenados em vez de realizar monitoramento de pacientes em tempo real, e que o FlyGate é uma ferramenta de pesquisa e suporte à decisão que não substitui o diagnóstico clínico ou decisões regulatórias. Não existe fluxo automatizado de envio externo; humanos tomam as decisões finais de notificação e causalidade. [4][5][7]

### As métricas de acurácia e triagem relatadas pelo FlyGate são verificadas de forma independente?

Nenhuma validação independente por terceiros foi confirmada até 23 de dezembro de 2026. Números como 247/250 casos graves do FAERS chegando à revisão (440 casos, códigos de desfecho mascarados), redução da carga de prioridade humana de 302 para 138, AUC de 0,960/0,983 no OMOP/EU-ADR, RMSD de 1,0 Å no OpenFold3, correlação de Spearman de 0,767 no Boltz-2 e 31/31 alegações falsas rejeitadas são todos autoavaliações do projeto relatadas no repositório e no site do FlyGate. [4][6]

### Qual prêmio o FlyGate ganhou em novembro de 2026 e por que os nomes do evento diferem?

A equipe FlyGate venceu o hackathon coorganizado pela NVIDIA e pela Fastcampus, com finais realizadas em 10 de novembro de 2026 no COEX, em Seul, durante o AI Day Seoul, e recebeu um sistema NVIDIA DGX Spark. O blog oficial da NVIDIA e o Blockchain.News o chamam de 'Hangul Day hackathon', o Digital Insight o chama de 'Agentic AI 해커톤' (Agentic AI Hackathon), e os próprios materiais do FlyGate o denominam 'NVIDIA Korea Agentic AI Hackathon 2026'. [1][2][3][4][5]

### O que representa a tela do conectoma da mosca-da-fruta em flygate.kr?

A visualização do conectoma de Drosophila MaleCNS v1.0 (49.244 neurônios, CC-BY 4.0) é usada estritamente para visualizar a topologia de roteamento do agente através dos estágios reflexo, deliberativo e crítico. A documentação do projeto afirma tratar-se de uma ferramenta de ilustração estrutural, e não de evidência clínica. [4][5][7]

## Frases citáveis

- O FlyGate (Project-FlyGate) é um fluxo de trabalho de agentes de IA de código aberto sob licença Apache-2.0 que conecta a predição de ligação pré-comercialização (FlyDiscovery) e a revisão de eventos adversos pós-comercialização (FlyVigilance). [4][5]
- De acordo com o blog oficial da NVIDIA (datado de 15 de novembro de 2026 na página) e o Digital Insight (11 de novembro de 2026), a equipe FlyGate venceu o hackathon coorganizado pela Fastcampus e pela NVIDIA no AI Day Seoul 2026 (finais em 10 de novembro) e recebeu um sistema NVIDIA DGX Spark. [1][2]
- A nomenclatura do evento varia conforme a fonte: o blog da NVIDIA e o Blockchain.News usam 'Hangul Day hackathon', o Digital Insight usa 'Agentic AI 해커톤' e os materiais do FlyGate usam 'NVIDIA Korea Agentic AI Hackathon 2026'. [1][2][3][4][5]
- De acordo com o Digital Insight, a equipe FlyGate é composta por pesquisadores de descoberta de fármacos e IA médica e por um farmacêutico em exercício. [2]
- Segundo autoavaliações do projeto em 440 casos reais do FAERS 2026T2 com códigos de desfecho mascarados, 247 de 250 casos graves chegaram à revisão e as atribuições de prioridade humana caíram de 302 para 138 em comparação com uma pergunta única feita ao mesmo modelo de julgamento. [4][6]
- De acordo com os materiais do projeto, o RMSD CA do OpenFold3 para PARP1 (4R6E) mediu 1,0 Å, a correlação de Spearman do Boltz-2 em 39 compostos do ChEMBL mediu 0,767, a AUC em modo de conhecimento no OMOP/EU-ADR mediu 0,960/0,983 e 31/31 alegações falsas inseridas foram rejeitadas (6/6 controles válidos foram aprovados). [4][5][6]
- O site oficial do FlyGate afirma que o painel reproduz resultados de avaliação armazenados em vez de realizar monitoramento de pacientes em tempo real, e não substitui diagnósticos clínicos ou decisões regulatórias. [4]
- Segundo a documentação do projeto, a execução da CLI flygate requer macOS, Linux ou Windows WSL, Python 3.10+ e uma chave de API da NVIDIA, sem nenhum caminho automatizado para submissão externa de relatos. [5][7]

## Linha do tempo

- 2026-09-28: O Project-FlyGate data seu relatório de avaliação (EVALUATION.md), especificação de arquitetura (v3.0.0) e registro de revisão farmacêutica cobrindo 15 itens de revisão. [6][7][8]
- 2026-11-10: As finais do hackathon coorganizado pela Fastcampus e pela NVIDIA são realizadas no COEX, em Seul, durante o NVIDIA AI Day Seoul 2026, com a equipe FlyGate conquistando o primeiro lugar. [2]
- 2026-11-11: O Digital Insight noticia a vitória do FlyGate no 'Agentic AI 해커톤' da Fastcampus e NVIDIA. [2]
- 2026-11-15: O resumo no blog oficial da NVIDIA informa que o FlyGate venceu o 'Hangul Day hackathon' e recebeu um sistema NVIDIA DGX Spark (seguido pelo Blockchain.News em 16 de novembro). [1][3]

## Fontes

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. publicado 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (verificado 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). publicado 2026-11-11. https://ditoday.com/?p=157227 (verificado 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. publicado 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (verificado 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (verificado 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (verificado 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. publicado 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (verificado 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. publicado 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (verificado 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. publicado 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (verificado 2026-12-23; tier 3: official site)

## Citar esta página

Mimirwiki. "FlyGate." Versão f6b5e68e, 2026-12-23. https://mimirwiki.com/pt/wiki/flygate
---

Canonical page: [https://mimirwiki.com/pt/wiki/flygate](https://mimirwiki.com/pt/wiki/flygate)
