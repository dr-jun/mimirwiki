---
title: "AMD Project MOAT"
subtitle: "Iniciativa de código aberto da AMD que usa agentes de programação para portar repositórios CUDA para HIP e ROCm"
canonical_url: https://mimirwiki.com/pt/wiki/amd-project-moat
language: pt
page_class: entity
revision_sha256: 0ffab18e5f12245888ea8cf1fbe8642491a6e9e74cd1fc290a134c2c20eba381
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/pt/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/pt/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/pt/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/pt/wiki/amd-project-moat](https://mimirwiki.com/pt/wiki/amd-project-moat)

# AMD Project MOAT

> Em uma publicação técnica de 11 de dezembro de 2026 com resultados até 30 de novembro de 2026, a AMD informou que o Project MOAT avaliou 587 repositórios candidatos, adotou 179 na organização AMD-Ecosystem no GitHub, compilou e aprovou em suítes de testes em GPUs AMD para 127 portabilidades, abriu 119 pull requests nos projetos originais e teve 38 pull requests mesclados ou integrados (incluindo o FAISS da Meta e barney e cuBQL da NVIDIA).

AMD Project MOAT é uma iniciativa de portabilidade de software e estrutura de ferramentas de código aberto (`AMD-Ecosystem/moat`) criada pela AMD para orquestrar agentes de programação na portabilidade de repositórios de software GPU CUDA de código aberto para a pilha HIP e ROCm da AMD.

**Também conhecido como:** Project MOAT, AMD-Ecosystem/moat

## Fatos principais

- **Desenvolvedor:** AMD (ROCm / AMD-Ecosystem) [1]
- **Data de anúncio:** 11 de dezembro de 2026 (dados de 30 de nov.) [1]
- **Repositórios adotados e portados:** 179 adotados; 127 aprovados em testes de GPU [1]
- **PRs nos projetos originais:** 119 abertos; 38 mesclados ou integrados [1]
- **Pilha de software alvo:** HIP e AMD ROCm [2]

## Dados básicos

- **Nome do projeto:** AMD Project MOAT [1]
- **Organização:** AMD (AMD-Ecosystem) [1]
- **Pilha alvo:** HIP / ROCm [2]
- **Agentes utilizados:** Agentes de programação padrão (Claude Code, Codex) [1]
- **Portabilidades testadas em GPU:** 127 de 179 repositórios adotados (em 30 de nov. de 2026) [1]
- **PRs mesclados na origem:** 38 de 119 abertos (em 30 de nov. de 2026) [1]

## Como o Project MOAT usa HIP, HIPIFY e agentes de programação

O AMD Project MOAT (`AMD-Ecosystem/moat`) é uma ferramenta de orquestração de código aberto projetada para conduzir agentes de programação prontos para uso, como Claude Code ou Codex, enquanto registra o estado de portabilidade por repositório para que o trabalho possa ser retomado entre máquinas.[1] Ele se baseia na Heterogeneous-Compute Interface for Portability (HIP) da AMD, nos utilitários de tradução HIPIFY e na pilha de programação ROCm, que permitem que código GPU em C++ escrito para CUDA execute em GPUs da AMD ao lado de hardware NVIDIA.[2][3][4][5][6]

Além da tradução de código, a AMD relatou ter registrado 93 padrões de falhas em tempo de execução (entre mais de 330 entradas) em uma habilidade aberta de IA da AMD para orientar futuros desenvolvedores humanos e agentes.[1]

## Distinção entre conclusão da portabilidade, testes em hardware e mesclagens na origem

O relatório da AMD de 11 de dezembro de 2026 (refletindo contagens até 30 de novembro de 2026) separa marcos distintos na portabilidade de software GPU em vez de tratá-los como equivalentes.[1] Dos 587 repositórios candidatos analisados, a AMD adotou e bifurcou 179 para a organização AMD-Ecosystem no GitHub.[1]

Desses 179 projetos, 127 portabilidades compilaram e passaram em suas próprias suítes de testes em GPUs AMD (incluindo 105 aprovadas em ambas as larguras de wavefront da AMD e no Windows).[1] Em seguida, a AMD abriu 119 pull requests para os mantenedores originais, dos quais 38 haviam sido mesclados ou integrados até a data do relatório, incluindo o FAISS da Meta e barney e cuBQL da NVIDIA.[1]

## Custo de tokens e descoberta de falhas nos projetos originais

A AMD divulgou que a campanha de portabilidade consumiu aproximadamente 111 milhões de tokens de agentes e enfrentou 1.992 falhas de compilação durante as iterações automatizadas.[1] O processo de testes revelou pelo menos 70 bugs latentes em projetos de código aberto portados, 45 problemas registrados contra o ROCm e bibliotecas de GPU da AMD e 8 bugs de compilador no LLVM.[1]

## Manutenção de longo prazo e desempenho de carga de trabalho não confirmados

Em 14 de dezembro de 2026, permanecem sem verificação a manutenção de longo prazo das portabilidades mescladas pelos proprietários externos dos repositórios, os resultados de aceitação dos pull requests ainda abertos e benchmarks independentes de desempenho e compatibilidade por carga de trabalho em todos os repositórios portados.[1]

## Perguntas frequentes

### Qual é a diferença entre adoção, aprovação em testes de GPU e mesclagem na origem no Project MOAT?

Adoção significa bifurcar um repositório na AMD-Ecosystem (179); teste em hardware significa compilar e passar em sua suíte de testes em GPUs AMD (127); mesclagem na origem significa que os mantenedores do projeto original aceitaram o pull request (38 de 119 abertos). [1]

### Para qual pilha de software o Project MOAT porta o código CUDA?

O Project MOAT porta repositórios CUDA para a pilha de software HIP (Heterogeneous-Compute Interface for Portability) e ROCm da AMD, complementando ferramentas como o HIPIFY. [2][3][4][5]

### Quais agentes de programação a AMD usou no Project MOAT?

A AMD informou que o MOAT é uma ferramenta de código aberto em AMD-Ecosystem/moat que aciona agentes de programação padrão como Claude Code ou Codex enquanto registra o estado do projeto. [1]

### Quais falhas foram descobertas durante o esforço de portabilidade do Project MOAT da AMD?

A AMD relatou ter encontrado pelo menos 70 bugs latentes nos projetos portados, aberto 45 registros contra o ROCm e bibliotecas de GPU da AMD e identificado 8 bugs no compilador LLVM. [1]

## Frases citáveis

- Em 11 de dezembro de 2026, a AMD informou que o Project MOAT avaliou 587 repositórios CUDA, adotou 179 na AMD-Ecosystem e alcançou 127 portabilidades aprovadas em suas próprias suítes de testes em GPUs AMD até 30 de novembro de 2026. [1]
- A AMD abriu 119 pull requests nos projetos originais por meio do Project MOAT, com 38 mesclados ou integrados até 30 de novembro de 2026, incluindo o FAISS da Meta e barney e cuBQL da NVIDIA. [1]
- O Project MOAT usa ferramentas de orquestração de código aberto (AMD-Ecosystem/moat) para acionar agentes de programação como Claude Code ou Codex ao portar código CUDA para AMD HIP e ROCm. [1][2][5]
- A AMD relatou que o Project MOAT usou cerca de 111 milhões de tokens de agentes, enfrentou 1.992 falhas de compilação e revelou pelo menos 70 bugs latentes em projetos, 45 problemas no ROCm e bibliotecas e 8 bugs no compilador LLVM. [1]

## Linha do tempo

- 2026-11-21: A AMD publica documentação atualizada do Guia de Programação ROCm para desenvolvimento em GPU com HIP e ROCm. [6]
- 2026-11-30: Data de corte das métricas do Project MOAT: 179 repositórios adotados, 127 aprovados em testes de GPU AMD, 119 PRs abertos na origem e 38 mesclados. [1]
- 2026-12-11: A AMD anuncia publicamente os resultados do Project MOAT no blog oficial do ROCm. [1]

## Fontes

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. publicado 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (verificado 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (verificado 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (verificado 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (verificado 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (verificado 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. publicado 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (verificado 2026-12-14; tier 3: official site)

## Citar esta página

Mimirwiki. "AMD Project MOAT." Versão 0ffab18e, 2026-12-14. https://mimirwiki.com/pt/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/pt/wiki/amd-project-moat](https://mimirwiki.com/pt/wiki/amd-project-moat)
