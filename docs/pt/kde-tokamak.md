---
title: "Tokamak (Proposta de Design para o KDE Plasma)"
subtitle: "Proposta pessoal de design visual para o KDE Plasma e aplicativos do KDE por Niccolò Venerandi, não sendo uma decisão ou roteiro oficial do KDE"
canonical_url: https://mimirwiki.com/pt/wiki/kde-tokamak
language: pt
page_class: entity
revision_sha256: 160a3e779e16c6bcfc536789433fd86a3bca51cb0e19151e1dff3627d5a080a0
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/pt/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/pt/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/pt/wiki/kde-tokamak.jsonld
translations:
  en: https://mimirwiki.com/wiki/kde-tokamak
  ko: https://mimirwiki.com/ko/wiki/kde-tokamak
  ja: https://mimirwiki.com/ja/wiki/kde-tokamak
  zh: https://mimirwiki.com/zh/wiki/kde-tokamak
  es: https://mimirwiki.com/es/wiki/kde-tokamak
  de: https://mimirwiki.com/de/wiki/kde-tokamak
  fr: https://mimirwiki.com/fr/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  it: https://mimirwiki.com/it/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/pt/wiki/kde-tokamak](https://mimirwiki.com/pt/wiki/kde-tokamak)

# Tokamak (Proposta de Design para o KDE Plasma)

> Publicada em 24 de dezembro de 2026 pelo desenvolvedor do KDE Niccolò Venerandi como uma proposta pessoal para comentários da comunidade, a iniciativa Tokamak descreve um sistema visual coeso estruturado em torno de quatro materiais (Pastel, Frost, Glaze e Veil), animações de mola criticamente amortecidas e estilização baseada em CSS via Union. O lançamento inclui uma especificação de design, protótipos cobrindo 47 janelas de aplicativos e 29 telas do Plasma em temas claro e escuro, e uma imagem ISO de teste do KDE Linux de 8,5 GB. O Tokamak não foi adotado pelo KDE, e suas ramificações de código modificadas ainda não foram submetidas aos projetos principais (upstream) do KDE.

Tokamak é uma proposta pessoal de design visual para o KDE Plasma e aplicativos do KDE publicada em 24 de dezembro de 2026 pelo desenvolvedor do KDE e designer visual Niccolò Venerandi. Não se trata de uma decisão oficial do KDE, de um roteiro aprovado ou de uma alteração enviada aos repositórios principais (upstream).

**Também conhecido como:** KDE Tokamak, Estilo Tokamak, Sistema de design Tokamak

## Fatos principais

- **Autor:** Niccolò Venerandi (desenvolvedor do KDE e designer visual) [1]
- **Status:** Proposta pessoal; não é uma decisão ou plano oficial do KDE; ramificações não submetidas ao upstream (em 2026-12-26) [1]
- **Publicação:** 24 de dezembro de 2026 [1]
- **Protótipos e Imagem de Teste:** 47 janelas de apps, 29 telas do Plasma (claro/escuro), ISO de teste do KDE Linux de 8,5 GB [4]
- **Materiais Principais:** Pastel, Frost, Glaze e Veil [1]
- **Base Tecnológica:** Union (estilização Qt em CSS), KWin (focusveil), patches para Qt Wayland [1]

## Dados básicos

- **Tipo:** Proposta pessoal de design visual (não é política oficial do KDE) [1]
- **Autor:** Niccolò Venerandi (Niccolò Vé) [2]
- **Ambiente-alvo:** KDE Plasma e aplicativos do KDE [1]
- **Data de Publicação:** 24 de dezembro de 2026 [1]
- **Materiais de Design:** Pastel (com Wells), Frost, Glaze, Veil [5]
- **Modelo de Movimento:** Molas criticamente amortecidas (limite de gesto de 25%) [1]
- **Status no Upstream:** Não submetido aos repositórios principais (upstream) do KDE [2]
- **ISO de Teste:** Imagem live baseada no KDE Linux (8,5 GB) [4]

## Visão geral do Tokamak e status de proposta pessoal

Em 24 de dezembro de 2026, o desenvolvedor do KDE e designer visual Niccolò Venerandi (também creditado como Niccolò Vé) publicou o Tokamak, um conceito abrangente de estilo visual voltado para o KDE Plasma e os aplicativos do KDE.[1][2] Venerandi enfatizou explicitamente no anúncio que o Tokamak representa sua proposta e opinião pessoais, e não uma decisão do KDE ou um roteiro oficial.[1]

Junto com a especificação escrita, a proposta inclui protótipos (mockups) para **47 janelas de aplicativos** e **29 telas do Plasma** nos esquemas de cores claro e escuro, além de uma imagem ISO inicializável de teste do KDE Linux com tamanho relatado de 8,5 GB.[1][4] Conforme noticiado pelo Phoronix em 24 de dezembro de 2026, as ramificações de código contendo as modificações do Tokamak ainda não haviam sido submetidas aos projetos principais (upstream) do KDE, mantendo a iniciativa em um estágio de avaliação e experimentação.[2]

## Quatro materiais: Pastel, Frost, Glaze e Veil

O Tokamak constrói as superfícies da área de trabalho e dos aplicativos a partir de quatro materiais definidos, cada um associado a uma função específica de interface.[1][5]

| Material | Função | Comportamento visual |
| --- | --- | --- |
| **Pastel** | Superfícies persistentes e não interativas (conteúdo de janelas, barras laterais) | Sólido e totalmente opaco para máxima legibilidade, levemente tonalizado com a cor de destaque do papel de parede; áreas rebaixadas chamadas **Wells** agrupam elementos em um nível mais profundo [1][5] |
| **Frost** | Elementos transitórios ou sobrepostos da interface (popups, menus, dicas de ferramentas, diálogos, painéis, notificações, OSDs) | Fundo translúcido e desfocado com ajuste de saturação, brilho e contraste, somado a uma tonalização com 90% de opacidade para garantir legibilidade sobre fundos claros ou escuros [1][5] |
| **Glaze** | Controles diretamente interativos (botões, itens de lista, itens de menu, abas, interruptores) | Iluminação de borda guiada pela posição do cursor usando uma propriedade de distância `border-image-proximity`; botões vizinhos captam sutilmente a luz próxima [1] |
| **Veil** | Separação de foco atrás de janelas ativas, menus abertos ou diálogos modais | Desfoca e dessatura o conteúdo ao redor por meio do efeito `focusveil` do KWin, aplicando desfoque de 2 px próximo à borda com redução gradual ao longo de 200 px (`backdrop-filter: blur(2px) saturate(88%)`) [1][4] |

## Movimento de mola, gestos e iconografia

O Tokamak substitui transições lineares de suavização por **molas criticamente amortecidas** (critically damped springs) que estabilizam suavemente sem ultrapassar o limite (overshoot) ou oscilar.[1][5] Quando um alvo muda no meio da animação, como ao clicar novamente em um lançador enquanto ele ainda está abrindo, a mola redireciona continuamente o movimento a partir de sua posição e velocidade atuais.[1][5]

As transições de visualização deslocam as telas de saída e entrada em **72 px**, com a visualização de saída desaparecendo gradualmente durante os primeiros dois terços do percurso.[5] Movimentos em dois eixos iniciam pelo eixo vertical durante **60%** da duração por padrão e invertem o eixo condutor no retorno para que os elementos percorram o mesmo arco de volta.[1][5] Gestos em touchpads e telas sensíveis ao toque são confirmados após ultrapassarem **25%** da distância, enquanto um movimento rápido (flick) conclui a transição a partir de qualquer ponto.[1][5] Uma análise independente do portal Linux und Ich também destacou ícones de arquivos redesenhados e painéis mais planos em comparação ao tema Breeze, sem incluir um papel de parede personalizado.[3]

## Union, KWin, patches do Wayland e testes paralelos

Em vez de implementar o Tokamak apenas como efeitos improvisados de tema, Venerandi o estruturou em três camadas principais.[1]

- **Union**: Um motor de estilização Qt baseado em CSS que interpreta folhas de estilo no padrão web para renderizar interfaces tanto em Qt Widgets quanto em Qt Quick, incluindo a nova propriedade `border-image-proximity` utilizada pelo Glaze.[1]
- **KWin**: Introduz o protocolo `org_kde_plasma_surface_effects_v1` para que janelas individuais possam solicitar desfoque, saturação, contraste e brilho por superfície com cantos arredondados suaves, além do efeito `focusveil` para os fundos do material Veil.[1]
- **Qt Wayland**: Adiciona correções (patches) para o posicionamento de menus e caixas de combinação (combo boxes) que antes fechavam imediatamente ao serem abertas como janelas popup separadas no Wayland, permitindo ao KWin aplicar desfoque atrás de menus em Qt Quick.[1]

Usuários que não desejam inicializar a imagem ISO autônoma do KDE Linux podem analisar o script não oficial da comunidade `o-abuawad/tokamak-session`, que extrai o Tokamak em `/opt/tokamak` como uma sessão separada sem modificar o diretório `/usr` ou gravar um pendrive USB.[3][6] O repositório informa que a licença MIT cobre apenas os scripts de instalação e a documentação, e não os ativos visuais do Tokamak.[6] Em testes no Arch Linux com o Plasma 6.8.4, o Linux und Ich observou que o script exigiu um pequeno ajuste na ISO atual para evitar falhas (crashes) no KWin.[3]

## Status de adoção e planos não confirmados

O Tokamak permanece como uma proposta para discussão comunitária, e não como um sucessor aprovado para o tema Breeze do KDE.[1][2][4] Como as ramificações de código modificado ainda não foram submetidas aos repositórios principais (upstream), não há versão de lançamento confirmada, cronograma de adoção ou garantia de que componentes individuais como `focusveil`, `org_kde_plasma_surface_effects_v1` ou as regras de estilização baseadas em CSS serão incorporados ao KDE Plasma da forma apresentada.[2]

A reação da comunidade do KDE às escolhas de design, ao desempenho de hardware para efeitos de desfoque e à compatibilidade com aplicativos de terceiros segue aberta para avaliações em 2027.[2]

## Perguntas frequentes

### O Tokamak é um redesign ou roteiro oficial do KDE Plasma?

Não. O Tokamak é uma proposta pessoal de design visual publicada pelo desenvolvedor do KDE Niccolò Venerandi para discussão na comunidade, não sendo uma decisão oficial do KDE, um plano aprovado ou um substituto confirmado para o Breeze. [1][2][3]

### As alterações de código do Tokamak foram integradas ao KDE?

Não. Até 24 de dezembro de 2026, as ramificações modificadas do Tokamak sequer haviam sido submetidas aos projetos principais (upstream) do KDE, e não há cronograma confirmado para sua adoção. [2]

### Quais são os quatro materiais do Tokamak?

São eles: Pastel (superfícies opacas para conteúdo persistente e barras laterais), Frost (elementos translúcidos e desfocados da interface com tonalização de 90% de opacidade para menus, diálogos e painéis), Glaze (controles interativos iluminados pela proximidade do cursor) e Veil (um efeito focusveil do KWin que desfoca e dessatura o conteúdo atrás de janelas ativas ou menus abertos). [1][4][5]

### Como funcionam as animações e os gestos do Tokamak?

O Tokamak utiliza molas criticamente amortecidas que não oscilam nem ultrapassam o ponto final e podem redirecionar o movimento suavemente durante o percurso; as transições deslocam as visualizações em 72 px, os gestos são confirmados após 25% do trajeto e movimentos rápidos (flicks) completam a ação a partir de qualquer distância. [1][5]

### Como os usuários podem testar o Tokamak sem substituir o sistema operacional?

Os usuários podem inicializar a imagem ISO live de teste do KDE Linux de 8,5 GB ou utilizar o script não oficial tokamak-session (sob licença MIT) para instalá-lo em /opt/tokamak ao lado de uma instalação existente do Plasma, embora o site Linux und Ich tenha observado que um pequeno ajuste foi necessário na ISO atual para evitar falhas no KWin. [3][4][6]

## Frases citáveis

- O Tokamak é uma proposta pessoal de design visual de Niccolò Venerandi para o KDE Plasma e aplicativos do KDE, não sendo uma decisão ou roteiro oficial do KDE. [1][3][4]
- A publicação de 24 de dezembro de 2026 inclui protótipos de 47 janelas de aplicativos e 29 telas do Plasma nos modos claro e escuro, acompanhados de uma imagem ISO de teste do KDE Linux de 8,5 GB. [1][4]
- O Tokamak define quatro materiais de interface: Pastel (opaco com leve tonalização do papel de parede e áreas rebaixadas chamadas Wells), Frost (superfícies translúcidas desfocadas com tonalização de 90% de opacidade), Glaze (controles interativos iluminados pelo cursor) e Veil (desfoque e dessaturação de fundo via focusveil). [1][4][5]
- A implementação abrange estilização CSS via Union para Qt Widgets e Qt Quick, protocolos do KWin (org_kde_plasma_surface_effects_v1 e focusveil) e patches de popups para Qt Wayland. [1]
- Em 24 de dezembro de 2026, as ramificações de código do Tokamak ainda não haviam sido submetidas aos projetos principais (upstream) do KDE. [2]

## Linha do tempo

- 2026-12-24: Niccolò Venerandi publica a proposta pessoal de design Tokamak, a especificação, protótipos de 47 aplicativos e 29 telas do Plasma, além de uma ISO de teste do KDE Linux. [1][2][4][5]
- 2026-12-24: O Phoronix noticia o Tokamak e observa que as ramificações modificadas não foram submetidas aos projetos principais (upstream) do KDE. [2]
- 2026-12-25: Os portais Linux und Ich e OpenNET cobrem a proposta, incluindo testes por meio do instalador paralelo não oficial tokamak-session. [3][4][6]

## Fontes

1. A proposal for a new KDE design system. The Libre News. publicado 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (verificado 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. publicado 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (verificado 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. publicado 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (verificado 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. publicado 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (verificado 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (verificado 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (verificado 2026-12-26; tier 3: official site)

## Citar esta página

Mimirwiki. "Tokamak (Proposta de Design para o KDE Plasma)." Versão 160a3e77, 2026-12-26. https://mimirwiki.com/pt/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/pt/wiki/kde-tokamak](https://mimirwiki.com/pt/wiki/kde-tokamak)
