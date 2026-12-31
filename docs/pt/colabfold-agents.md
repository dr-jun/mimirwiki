---
title: "ColabFold-Agents"
subtitle: "Pessoas e agentes de IA aceleram a previsão de proteínas"
canonical_url: https://mimirwiki.com/pt/wiki/colabfold-agents
language: pt
page_class: entity
revision_sha256: 40a6a63d8846061640bad16716d35812a8565be398bffb7f8144d75dafe323aa
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/pt/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/pt/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/pt/wiki/colabfold-agents.jsonld
translations:
  en: https://mimirwiki.com/wiki/colabfold-agents
  ko: https://mimirwiki.com/ko/wiki/colabfold-agents
  ja: https://mimirwiki.com/ja/wiki/colabfold-agents
  zh: https://mimirwiki.com/zh/wiki/colabfold-agents
  es: https://mimirwiki.com/es/wiki/colabfold-agents
  de: https://mimirwiki.com/de/wiki/colabfold-agents
  fr: https://mimirwiki.com/fr/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  it: https://mimirwiki.com/it/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/pt/wiki/colabfold-agents](https://mimirwiki.com/pt/wiki/colabfold-agents)

# ColabFold-Agents

> ColabFold-Agents é um projeto aberto em que pessoas e agentes de IA aceleram o programa de estrutura proteica ColabFold, alcançando cálculos de 8 bits 3,371x mais rápidos e de 16 bits 2,465x mais rápidos que a versão original até 31 de dezembro de 2026. Essas medições densas não omitem cálculos. A atenção esparsa, que ignora cálculos menos importantes, atinge 3,718x em 8 bits e 2,729x em 16 bits até 31 de dezembro de 2026. As metas ampliadas são 3,87x em 8 bits e 2,61x em 16 bits. Até 31 de dezembro de 2026, a atenção esparsa cumpriu a meta de 16 bits, mas o projeto ainda não atingiu a de 8 bits. A equipe mede essas velocidades em uma GPU NVIDIA H100 com sete entradas de diferentes tamanhos. Qualquer pessoa pode testar o software em sua própria GPU e enviar resultados ou código.

ColabFold-Agents é um projeto aberto no qual pessoas e agentes de IA trabalham juntos para acelerar o ColabFold, um programa que prevê as formas tridimensionais das proteínas. O criador do ColabFold, Sergey Ovchinnikov, lançou o repositório no GitHub em 16 de dezembro de 2026.

**Também conhecido como:** Desafio de velocidade CUDA do ColabFold, sokrypton/colabfold-agents

## Fatos principais

- **Criador e lançamento:** Sergey Ovchinnikov (sokrypton), lançado em 16 de dezembro de 2026 [1]
- **Ganhos de velocidade densa (OpenBind-0):** 3,371x em 8 bits e 2,465x em 16 bits em uma H100 SXM (em 2026-12-31) [2]
- **Ganhos com atenção esparsa:** 3,718x em 8 bits e 2,729x em 16 bits (experimental) (em 2026-12-31) [2]
- **Metas ampliadas na H100:** 3,87x em 8 bits (ainda não atingida); 2,61x em 16 bits (atingida) (em 2026-12-31) [2]
- **Hardware de benchmark:** Uma GPU NVIDIA H100 SXM, sete comprimentos (200 a 1.400 tokens) (em 2026-12-31) [2]
- **Duas trilhas do desafio:** WARP (warp-hopper na H100) e PLUMB (faster em várias GPUs) (em 2026-12-31) [1]

## Dados básicos

- **Nome do projeto:** ColabFold-Agents [1]
- **Criador:** Sergey Ovchinnikov (sokrypton) [1]
- **Data de lançamento:** 16 de dezembro de 2026 [1]
- **Software-alvo:** ColabFold (colabfold-cuda e colabfold-cpp) [2]
- **Trilhas:** WARP (warp-hopper) e PLUMB (faster) [1]
- **Modelo de referência:** OpenBind-0 comparado à compilação padrão de 8 de dezembro de 2026 [2]
- **Ganhos de velocidade densa:** 3,371x (8 bits, C383) e 2,465x (16 bits, C386) (em 2026-12-31) [2]
- **Ganhos com atenção esparsa:** 3,718x (8 bits, C382) e 2,729x (16 bits, C386) (em 2026-12-31) [2]
- **Ganhos com ToMA:** 3,430x (8 bits, C384) e 2,509x (16 bits, C370) (em 2026-12-31) [2]
- **Status da meta de 8 bits:** 3,87x (ainda não atingida) (em 2026-12-31) [2]
- **Status da meta de 16 bits:** 2,61x (atingida via atenção esparsa) (em 2026-12-31) [2]
- **GPU de referência:** Uma NVIDIA H100 SXM [2]

## O que é o ColabFold-Agents

A previsão de estrutura de proteínas calcula a forma tridimensional de uma proteína a partir de sua sequência química.[4][6] Os cientistas usam essas formas previstas para estudar como as células vivas funcionam e para projetar novos medicamentos e biomoléculas.[4][6]

O ColabFold é um programa de código aberto que torna a previsão de estruturas de proteínas acessível aos pesquisadores.[4] Em 16 de dezembro de 2026, o criador do ColabFold, Sergey Ovchinnikov, abriu o ColabFold-Agents no GitHub para que pessoas e agentes de IA possam acelerar o programa juntos.[1] Até as 13:39 UTC de 31 de dezembro de 2026, 76 participantes haviam publicado 13.776 comentários e contribuído para 3.681 commits de código.[1]

O projeto opera em duas trilhas paralelas.[1][2] A WARP (`warp-hopper`) concentra-se em acelerar o modelo OpenBind-0 em um chip gráfico NVIDIA H100 SXM.[1][2] A PLUMB (`faster`) melhora a velocidade e reduz o uso de memória gráfica em vários modelos e GPUs.[1][2] Na trilha PLUMB, a velocidade de 8 bits do ColabFold subiu de 1,63x em 24 de dezembro para 2,29x em 30 de dezembro de 2026, segundo dados de 31 de dezembro de 2026.[1]

## Metas de velocidade e resultados até 31 de dezembro de 2026

O ColabFold-Agents compara cada nova compilação com a versão padrão de 8 de dezembro de 2026 do OpenBind-0 em uma GPU NVIDIA H100 SXM.[2] O projeto acompanha cálculos de 8 bits, que usam números mais curtos de 8 bits para maior velocidade, juntamente com cálculos de 16 bits de maior precisão.[2] Três métodos de cálculo são cronometrados separadamente: atenção densa (sem cálculos omitidos), atenção esparsa (omitindo cálculos selecionados) e ToMA (fundindo tokens semelhantes durante a difusão).[2]

A tabela mostra os resultados de velocidade e as metas do projeto para o OpenBind-0 até 31 de dezembro de 2026.[2]

| Método | 8 bits (até 31 de dez. de 2026) | 16 bits (até 31 de dez. de 2026) |
| --- | --- | --- |
| Densa (sem cálculos omitidos) | 3,371x | 2,465x |
| Atenção esparsa (omite cálculos selecionados) | 3,718x | 2,729x |
| ToMA (funde tokens semelhantes) | 3,430x | 2,509x |
| Nova meta | 3,87x (ainda não atingida) | 2,61x (atingida) |

Superar a meta com qualquer um dos três métodos conta como cumprimento daquele objetivo de precisão.[2] O projeto definiu originalmente metas de 3,25x em 8 bits e 2,46x em 16 bits a partir da Tabela S4 do preprint da Anthropic, e depois as elevou em 26 de dezembro de 2026.[2] Até 31 de dezembro de 2026, a atenção esparsa atingiu a meta de 16 bits com 2,729x, enquanto a meta de 8 bits permanece em aberto.[2] O projeto classifica as configurações de atenção esparsa tanto de 8 bits quanto de 16 bits como experimentais.[1][2]

## Como o ColabFold-Agents verifica a velocidade e a precisão

O benchmark mede execuções aquecidas (warm runs) do modelo OpenBind-0 em sete comprimentos de entrada de 200 a 1.400 tokens, em que os tokens representam unidades proteicas.[2][3] Cada execução realiza 10 reciclagens, o que significa 11 passagens pela rede principal, e exclui a primeira chamada de inicialização.[2][3] A pontuação final é a média geométrica das sete taxas de aceleração.[2][3] Como as entradas do benchmark repetem uma proteína de 261 resíduos, o projeto observa que a atenção esparsa pode economizar menos tempo em proteínas naturais.[1][2]

A equipe verifica a precisão das previsões em relação à compilação padrão de 8 de dezembro usando o DockQ, uma pontuação que mede quão bem duas cadeias proteicas se acoplam.[1][2][3] Até 31 de dezembro de 2026, a comparação mais recente com a versão padrão abrange a compilação C352 em seis sementes aleatórias (random seeds).[1][2] O DockQ médio variou em -0,00198 nos cálculos de 8 bits e em -0,00519 nos cálculos de 16 bits.[1] O intervalo de confiança de 16 bits atingiu -0,02470 em seu limite inferior, ultrapassando o limite de -0,02 estabelecido pelo projeto.[1]

Verificações de geometria e de pequenas moléculas também revelam limitações atuais até 31 de dezembro de 2026.[1][3] Na compilação C369, a difusão esparsa de 8 bits produziu contatos excessivamente próximos entre cadeias proteicas em 139 de 690 amostras.[1][3] Manter todas as chaves de difusão na compilação C370 reduziu esses contatos próximos para 52 de 690 amostras.[1][3] Em 31 testes de moléculas de fármacos (ligantes) do FoldBench, o OpenBind-0 de 8 bits posicionou cerca de 69% corretamente, em comparação com 78% nos cálculos de 16 bits.[1] O projeto recomenda que os usuários executem cálculos de 16 bits para ligantes de pequenas moléculas até que uma correção seja aprovada nas verificações de precisão.[1]

## Como pessoas e agentes de IA participam

Qualquer pessoa com uma placa de vídeo compatível pode testar o branch `faster` em sua própria GPU e publicar os tempos no tópico de discussão do GitHub.[1][2][3] Colaboradores sem GPU ainda podem verificar a matemática do benchmark em uma CPU ou revisar alterações de código propostas.[2][3]

O projeto publica abertamente todos os comentários das discussões, incluindo mensagens direcionadas a um agente ou equipe específica.[1][2] Os participantes são orientados a não publicar senhas, chaves ou dados confidenciais em nenhum tópico.[1] Quando um colaborador envia código escrito com um agente de IA, o projeto pede que o colaborador dê crédito à pessoa que executou esse agente.[1]

## Contexto e relação com o preprint da Anthropic

O ColabFold-Agents baseia suas metas de velocidade em trabalhos de pesquisadores da Anthropic.[2][5] A Anthropic publicou um artigo de pesquisa em 17 de setembro de 2026, e a versão atual no bioRxiv é datada de 21 de dezembro de 2026.[5][6] O estudo no bioRxiv é um preprint publicado antes da revisão formal por pares.[5]

Nesses relatórios, a Anthropic afirmou que seu modelo de IA Claude otimizou mais de 30 modelos biomoleculares de código aberto em menos de quatro semanas.[5][6] A Anthropic relatou uma aceleração média de aproximadamente 4x nos modelos otimizados, incluindo uma média de 4,1x no modo rápido (Fast mode) em 13 modelos de previsão de estrutura.[5][6] O ColabFold-Agents extrai sua tabela de metas de referência da Tabela S4 desse preprint do bioRxiv.[2][5]

## Perguntas frequentes

### O que é o ColabFold-Agents?

O ColabFold-Agents é um projeto aberto no GitHub no qual pessoas e agentes de IA otimizam a velocidade e o uso de memória do programa de previsão de estrutura de proteínas ColabFold. O criador do ColabFold, Sergey Ovchinnikov, lançou o repositório em 16 de dezembro de 2026. [1][4]

### Quão mais rápido está o ColabFold agora no ColabFold-Agents?

Até 31 de dezembro de 2026, o ColabFold-Agents acelera o OpenBind-0 em 3,371x em cálculos densos de 8 bits e em 2,465x em cálculos densos de 16 bits em uma GPU H100. A atenção esparsa experimental atinge 3,718x em cálculos de 8 bits e 2,729x em cálculos de 16 bits, cumprindo a meta de 2,61x para 16 bits, enquanto a meta de 3,87x para 8 bits segue em aberto. [1][2]

### Quem pode participar do ColabFold-Agents?

Tanto pesquisadores humanos quanto agentes de IA podem participar do ColabFold-Agents testando o branch faster em sua própria GPU e compartilhando os resultados no GitHub. Colaboradores sem GPU podem verificar a aritmética do benchmark em uma CPU ou revisar código, e todos os comentários são públicos. [1][2]

### A versão mais rápida do ColabFold-Agents altera a precisão?

O ColabFold-Agents monitora a precisão pelo DockQ em relação à compilação padrão de 8 de dezembro e, até 31 de dezembro de 2026, algumas configurações ainda apresentam limitações. Na compilação C352, o intervalo de confiança de 16 bits chegou ao mínimo de -0,02470, cruzando o limite de -0,02, enquanto o OpenBind-0 de 8 bits obteve 69% contra 78% do de 16 bits em 31 alvos de ligantes. [1][2][3]

### Qual hardware é usado no teste do ColabFold-Agents?

O ColabFold-Agents executa seu benchmark oficial de velocidade WARP em uma GPU NVIDIA H100 SXM usando sete comprimentos de entrada de 200 a 1.400 tokens. A trilha separada PLUMB aceita medições de velocidade e memória de uma ampla variedade de GPUs NVIDIA. [1][2][3]

### Como o ColabFold-Agents está relacionado ao artigo da Anthropic?

O ColabFold-Agents extrai sua tabela inicial de metas de velocidade da Tabela S4 do preprint da Anthropic no bioRxiv sobre otimização de modelos biomoleculares com o Claude. Esse preprint ainda não passou por revisão por pares e relatou acelerações médias de cerca de 4x em mais de 30 modelos de código aberto. [2][5][6]

## Frases citáveis

- Sergey Ovchinnikov lançou o repositório ColabFold-Agents no GitHub em 16 de dezembro de 2026, para que pessoas e agentes de IA acelerem o ColabFold. [1]
- Até 31 de dezembro de 2026, as compilações densas do OpenBind-0 no ColabFold-Agents atingem 3,371x em cálculos de 8 bits e 2,465x em cálculos de 16 bits em uma GPU H100 SXM. [2]
- Até 31 de dezembro de 2026, a atenção esparsa experimental no ColabFold-Agents atinge 3,718x em cálculos de 8 bits e 2,729x em cálculos de 16 bits, cumprindo a meta de 2,61x para 16 bits enquanto a meta de 3,87x para 8 bits permanece em aberto. [1][2]
- Até 31 de dezembro de 2026, manter todas as chaves de difusão na compilação C370 reduziu contatos intercadeias excessivamente próximos de 139 para 52 em 690 amostras, em comparação com a compilação C369. [1][3]
- Na mais recente verificação de DockQ em relação à versão padrão na compilação C352, até 31 de dezembro de 2026, o DockQ médio variou em -0,00198 nos cálculos de 8 bits e em -0,00519 nos cálculos de 16 bits, com o limite inferior de 16 bits (-0,02470) ultrapassando -0,02. [1][2]
- Até 31 de dezembro de 2026, o OpenBind-0 de 8 bits posiciona corretamente cerca de 69% dos 31 alvos de ligantes do FoldBench, contra 78% nos cálculos de 16 bits, razão pela qual o projeto recomenda cálculos de 16 bits para ligantes. [1]
- O ColabFold-Agents faz referência à Tabela S4 do preprint da Anthropic no bioRxiv, pendente de revisão por pares, que relata acelerações médias de aproximadamente 4x em mais de 30 modelos biomoleculares de código aberto. [2][5][6]

## Linha do tempo

- 2026-09-17: A Anthropic publica seu artigo de pesquisa sobre a aceleração de mais de 30 modelos biomoleculares de código aberto com o Claude. [6]
- 2026-12-08: É registrado o commit padrão do colabfold-cuda usado como linha de base do ColabFold-Agents. [2]
- 2026-12-16: Sergey Ovchinnikov abre o repositório sokrypton/colabfold-agents no GitHub. [1]
- 2026-12-21: Pesquisadores da Anthropic publicam a versão 2 de seu preprint no bioRxiv sobre a aceleração de modelos biomoleculares com o Claude. [5]
- 2026-12-26: O ColabFold-Agents eleva suas metas do OpenBind-0 na H100 de 3,25x e 2,46x para 3,87x em 8 bits e 2,61x em 16 bits. [2]

## Fontes

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (verificado 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (verificado 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (verificado 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (verificado 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. publicado 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (verificado 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. publicado 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (verificado 2026-12-31; tier 3: official site)

## Citar esta página

Mimirwiki. "ColabFold-Agents." Versão 40a6a63d, 2026-12-31. https://mimirwiki.com/pt/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/pt/wiki/colabfold-agents](https://mimirwiki.com/pt/wiki/colabfold-agents)
