---
title: "TailRemote"
subtitle: "Área de trabalho remota gratuita que abre em um navegador web"
canonical_url: https://mimirwiki.com/pt/wiki/tailremote
language: pt
page_class: entity
revision_sha256: c4f8ab3a0655955aa8d8bdc094c36b03f38b87b8bda089eaba71eccee3cf1f5f
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/tailremote.md
  txt: https://mimirwiki.com/pt/wiki/tailremote.txt
  json: https://mimirwiki.com/pt/wiki/tailremote.json
  jsonld: https://mimirwiki.com/pt/wiki/tailremote.jsonld
translations:
  en: https://mimirwiki.com/wiki/tailremote
  ko: https://mimirwiki.com/ko/wiki/tailremote
  ja: https://mimirwiki.com/ja/wiki/tailremote
  zh: https://mimirwiki.com/zh/wiki/tailremote
  es: https://mimirwiki.com/es/wiki/tailremote
  de: https://mimirwiki.com/de/wiki/tailremote
  fr: https://mimirwiki.com/fr/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  it: https://mimirwiki.com/it/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/pt/wiki/tailremote](https://mimirwiki.com/pt/wiki/tailremote)

# TailRemote

> O TailRemote permite visualizar e controlar um computador com macOS, Windows ou Linux em um navegador web. Basta instalar um aplicativo anfitrião de cerca de 0,5 MB no computador de destino e, em seguida, abrir um link ou escanear um código QR. O software é gratuito (licença AGPL-3.0) e não exige conta. Ambos os dispositivos devem compartilhar o Tailscale ou a mesma rede local. Foi lançado em 2 de dezembro de 2026, e a versão 2.5.1 chegou em 26 de dezembro.

TailRemote é um programa gratuito e de código aberto de área de trabalho remota que permite visualizar e controlar outro computador em um navegador web. Você instala um pequeno programa anfitrião (host) de cerca de 0,5 MB no computador que deseja controlar e se conecta a partir de outro dispositivo sem instalar um aplicativo visualizador. Ambos os dispositivos devem compartilhar uma rede privada, como o Tailscale ou a mesma rede doméstica ou corporativa.

**Também conhecido como:** LewisOrton/tailremote, TailRTC

## Fatos principais

- **Preço e licença:** Gratuito, código aberto (AGPL-3.0), sem necessidade de conta [1]
- **Tamanho do instalador do host:** 0,51 MB (macOS), 0,53 MB (Windows), ~0,33 MB (Linux) (em 2026-12-29) [2]
- **Requisito para visualização:** Qualquer navegador web (sem necessidade de aplicativo visualizador) [1]
- **Lançamento inicial:** 2 de dezembro de 2026 [2]
- **Versão mais recente:** v2.5.1 (26 de dezembro de 2026) (em 2026-12-29) [3]
- **Estrelas no GitHub:** 19.875 (29 de dezembro de 2026) (em 2026-12-29) [2]

## Dados básicos

- **Desenvolvedor:** Lewis Orton [1]
- **Tipo:** Software host de área de trabalho remota [1]
- **Lançamento inicial:** 2 de dezembro de 2026 [2]
- **Versão mais recente:** 2.5.1 (26 de dezembro de 2026) (em 2026-12-29) [3]
- **Licença:** GNU AGPL-3.0 [2]
- **Linguagem principal:** C (com APIs nativas do sistema operacional) [2]
- **Plataformas de host:** macOS 14.0+ (Apple silicon), Windows 10/11 x64, Linux Wayland [2]
- **Plataformas de visualização:** Navegador web; aplicativos nativos em acesso antecipado via Steam [1]
- **Modos de rede:** Tailscale (padrão) ou Modo Direto via LAN / VPN [4]
- **Protocolo de transmissão:** WebRTC ponto a ponto (motor próprio TailRTC) [2]
- **Estrelas no GitHub:** 19.875 (29 de dezembro de 2026) (em 2026-12-29) [2]
- **Afiliação:** Não afiliado à Tailscale Inc. [1]

## O que é o TailRemote e como ele transmite telas

O TailRemote é um programa de área de trabalho remota de código aberto desenvolvido por Lewis Orton e lançado originalmente em 2 de dezembro de 2026.[1][2] Em vez de instalar um cliente pesado em ambos os computadores, os usuários instalam um programa anfitrião (host) de aproximadamente meio megabyte na máquina que desejam controlar.[1][2] Para visualizar e operar esse computador, basta abrir um endereço privado em um navegador web ou escanear um código QR em um notebook, tablet ou celular.[1][2]

O TailRemote envia vídeo, áudio e comandos de entrada entre dispositivos usando o WebRTC, um padrão de navegador para transmissão ao vivo ponto a ponto (peer-to-peer) sem aplicativos extras.[2][6] O projeto utiliza seu próprio motor em linguagem C, chamado TailRTC, e interfaces nativas do sistema para manter o tamanho dos instaladores próximo de 0,5 MB.[1][2] O TailRemote é gratuito sob a licença AGPL-3.0, não exige criação de conta e não possui afiliação com a Tailscale.[1][2] A versão 2.5.1 foi lançada em 26 de dezembro de 2026.[3] A página do projeto no GitHub registrava 19.875 estrelas em 29 de dezembro de 2026.[2]

## Como instalar e configurar o TailRemote

O TailRemote funciona como host em sistemas macOS, Windows e Linux que utilizam o sistema de exibição Wayland.[2] A tabela abaixo lista os requisitos de sistema do host e os tamanhos dos instaladores conforme o repositório do TailRemote no GitHub.[2]

| Plataforma do host | Requisitos | Tamanho do arquivo |
| --- | --- | --- |
| Linux | Sistema de exibição Wayland; pacotes para Arch, Ubuntu ou Debian | Cerca de 0,33 MB |
| macOS | macOS 14.0 ou superior em Apple silicon | 0,51 MB |
| Windows | Windows 10 ou 11, 64 bits (x64) | 0,53 MB |

A configuração do TailRemote envolve três etapas no computador host:[2] 1. Instalar o programa host no computador a ser controlado e conceder as permissões de Gravação de Tela (Screen Recording) e Acessibilidade (Accessibility) no macOS.[2] 2. Ativar os Certificados HTTPS (HTTPS Certificates) no painel de administração do Tailscale, ou alternar o TailRemote para o modo LAN / VPN.[2] 3. Abrir o endereço web gerado em um navegador ou escanear o código QR no dispositivo de visualização.[2]

O Tailscale é um serviço de rede que interliga os dispositivos de um usuário dentro de uma rede privada criptografada (chamada tailnet).[5] O TailRemote não restringe os usuários ao Tailscale; o modo LAN / VPN funciona em uma rede local ou com Headscale, NetBird, ZeroTier ou configurações personalizadas de WireGuard.[1][2] O site do projeto também oferece instruções de configuração para ferramentas de programação com IA e aplicativos nativos em acesso antecipado para celulares, tablets, computadores de mesa e Steam Deck por meio do Steam.[1][2]

## Modos de rede e política de segurança do TailRemote

A segurança do TailRemote depende da escolha entre o modo Tailscale ou o modo LAN / VPN, de acordo com a política de segurança do projeto.[4] No modo Tailscale padrão, a sinalização e a mídia de tela trafegam criptografadas dentro da rede Tailscale do usuário via HTTPS (porta 7443) e WebRTC, sem passar por servidores do TailRemote.[1][4] No entanto, o modo Tailscale foi projetado para acesso não supervisionado e não exibe tela de login adicional nem solicitação de aprovação por sessão.[4] Qualquer dispositivo autorizado pelas regras de acesso do Tailscale do usuário pode controlar o host imediatamente.[4]

No modo LAN / VPN (chamado Modo Direto, ou Direct Mode), a interface web, o login e a sinalização WebRTC trafegam por HTTP simples sem criptografia, enquanto a mídia utiliza a criptografia do WebRTC.[4] O projeto alerta que, em uma rede não confiável, um invasor pode interceptar o token de acesso ou o cookie de sessão, ou adulterar a negociação da conexão (handshake).[4] A política orienta os usuários a executar o modo LAN / VPN apenas em uma rede privada confiável ou dentro de uma VPN criptografada.[4] Os usuários nunca devem expor a porta do Modo Direto diretamente à internet pública.[4] O Modo Direto utiliza um código de acesso de 6 caracteres com limitação de tentativas (rate limiting).[4]

Para desbloquear um computador bloqueado ou responder a solicitações de administrador, o TailRemote oferece processos auxiliares opcionais em segundo plano com privilégios elevados.[4] No Windows, esse auxiliar é executado como um serviço LocalSystem em uma pasta restrita a administradores; no macOS, utiliza um daemon de inicialização (launch daemon) exclusivamente local.[4] A política afirma que o TailRemote não coleta dados analíticos nem telemetria, embora verifique atualizações em updates.tailremote.com e baixe arquivos de tradução da interface web em outros idiomas a partir de dl.tailremote.com.[4]

Em 19 de dezembro de 2026, o projeto publicou um aviso de segurança referente à versão para Linux.[4] Outro usuário no mesmo computador poderia ativar o modo LAN / VPN e obter seu token de acesso.[4] O projeto classificou a gravidade como baixa.[4] Nenhum relatório de auditoria de segurança de terceiros constava no site do projeto ou no repositório do GitHub até 29 de dezembro de 2026.[1][4]

## Comparação do TailRemote com outras ferramentas de área de trabalho remota

O TailRemote publica um quadro comparativo com quatro ferramentas conhecidas de área de trabalho remota em sua página no GitHub.[2] A tabela abaixo reflete o comparativo elaborado pelo próprio TailRemote e lista diferenças selecionadas.[2]

| Programa | Dispensa aplicativo visualizador | Uso sem conta ou pagamento | Funciona sem rede privada |
| --- | --- | --- | --- |
| Moonlight e Sunshine | Não | Sim | Não |
| Parsec | Navegador Chromium em hosts Windows | Exige conta | Exige conta |
| RustDesk | Plano Pro pago ou cliente web em prévia | Sim (servidor auto-hospedado) | Sim |
| TailRemote | Sim | Sim | Não |
| TeamViewer | Exige plano pago ou conta | Não | Sim |

O desenvolvedor também relata testes de velocidade de até 120 quadros por segundo, além de 53,2 quadros por segundo em uma conexão de 9.500 quilômetros com atraso (latência) de 240 ms.[1][2] Ambos os números são medições realizadas pelo próprio desenvolvedor.[1][2]

## Limitações e fronteiras de projeto do TailRemote

O TailRemote foi projetado para controlar os próprios computadores dentro de uma rede privada; por isso, não oferece suporte a assistência remota avulsa (ad-hoc) para pessoas fora da sua rede sem o uso de uma VPN.[2] Hosts com macOS exigem processadores Apple silicon e macOS 14.0 ou superior, e hosts com Linux exigem um ambiente de área de trabalho baseado em Wayland.[2]

Alguns recursos listados na tabela comparativa do desenvolvedor, incluindo redirecionamento de controle de videogame (gamepad pass-through) e transmissão de cor com amostragem de croma 4:4:4, constam como planejados, e não lançados, até 29 de dezembro de 2026.[2] O TailRemote tem código aberto, mas não aceita contribuições externas de código via pull requests, que são fechadas automaticamente.[2] Usuários externos ainda podem registrar relatórios de bugs ou sugestões de recursos no GitHub.[2] Como o programa é licenciado sob a AGPL-3.0, organizações que o modificarem e o disponibilizarem em rede devem revisar as regras de compartilhamento de código-fonte da licença.[2]

## Perguntas frequentes

### O TailRemote é gratuito?

Sim. O TailRemote é gratuito e de código aberto sob a licença AGPL-3.0, sem planos pagos, limites de dispositivos ou exigência de conta junto ao fornecedor. [1][2]

### O TailRemote precisa do Tailscale?

Não. O Tailscale é o modo padrão porque gerencia certificados HTTPS e a rede privada automaticamente, mas o TailRemote também conta com um modo LAN / VPN. Esse modo funciona em redes domésticas ou corporativas, bem como sobre Headscale, NetBird, ZeroTier ou WireGuard personalizado. [1][2]

### Quais computadores o TailRemote pode controlar?

O TailRemote controla computadores com macOS 14.0 ou superior em Apple silicon, Windows 10 ou 11 de 64 bits e Linux com Wayland (Arch, Ubuntu ou Debian). Os instaladores do host para as três plataformas têm cerca de 0,5 MB ou menos. [2]

### Preciso de um aplicativo para visualizar a tela do TailRemote?

Não. Você pode abrir o link web do host ou escanear o código QR em um navegador comum no notebook, tablet ou celular. Aplicativos nativos opcionais em acesso antecipado para dispositivos móveis, computadores e Steam Deck também são oferecidos via Steam. [1][2]

### O TailRemote é seguro?

A segurança do TailRemote depende do modo de rede escolhido. No modo Tailscale, o tráfego permanece criptografado dentro da sua rede privada Tailscale, sem tela de login extra além das regras de acesso do próprio Tailscale. No modo LAN / VPN, o login e a sinalização usam HTTP sem criptografia. O projeto recomenda usar esse modo apenas em redes confiáveis ou VPNs criptografadas, nunca na internet pública. [4]

### Qual é a diferença entre o TailRemote, o RustDesk e o TeamViewer?

Segundo a tabela comparativa do TailRemote, o programa utiliza um host de 0,5 MB, abre em qualquer navegador sem aplicativo visualizador e não exige conta, mas requer uma rede privada. O TeamViewer e o RustDesk oferecem conexões avulsas (ad-hoc) sem VPN, e o TeamViewer exige uma conta ou plano pago para visualização pelo navegador. [2]

## Frases citáveis

- O TailRemote é um software host gratuito e de código aberto (licença AGPL-3.0) para área de trabalho remota, criado por Lewis Orton, que transmite telas para um navegador web via WebRTC sem necessidade de aplicativo visualizador. [1][2][6]
- Os instaladores do host do TailRemote medem 0,51 MB no macOS (Apple silicon, 14.0+), 0,53 MB no Windows 10/11 de 64 bits e cerca de 0,33 MB no Linux com Wayland. [2]
- O TailRemote foi lançado inicialmente em 2 de dezembro de 2026, alcançou a versão 2.5.1 em 26 de dezembro de 2026 e somava 19.875 estrelas no GitHub em 29 de dezembro de 2026. [2][3]
- No modo Tailscale padrão, o TailRemote baseia-se nas regras de acesso do Tailscale e não exibe caixa de diálogo de confirmação adicional nem tela secundária de login. [4]
- No modo LAN / VPN, o TailRemote envia o login e a sinalização WebRTC por HTTP sem criptografia e alerta os usuários para nunca exporem a porta à internet pública ou a redes não confiáveis. [4]
- O TailRemote não oferece suporte a assistência remota avulsa (ad-hoc) sem uma rede privada ou VPN e não aceita pull requests externos de código. [2]
- Os números publicados de desempenho do TailRemote de 120 quadros por segundo (120fps) e 53,2 quadros por segundo (53.2fps, com atraso de 240 ms) provêm de testes realizados pelo próprio desenvolvedor. [1][2]

## Linha do tempo

- 2026-12-02: Lewis Orton publica o repositório do TailRemote no GitHub sob a licença AGPL-3.0. [2]
- 2026-12-19: O TailRemote 2.3.0 é lançado, e um aviso de segurança de baixa gravidade (GHSA-jf8j-f946-vph2) sobre a interface de controle local no Linux é publicado. [3][4]
- 2026-12-21: O TailRemote 2.4.0 adiciona pacotes Linux para Ubuntu e Debian, além de suporte ampliado ao Wayland. [3]
- 2026-12-26: O TailRemote 2.5.1 é lançado com negociação automática de HDR10 e correções específicas de plataforma. [3]

## Fontes

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. TailRemote (Lewis Orton). https://tailremote.com/ (verificado 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote (verificado 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). publicado 2026-12-26. https://github.com/LewisOrton/tailremote/releases (verificado 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote/security (verificado 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. Tailscale. https://tailscale.com/docs/how-to/quickstart (verificado 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (verificado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "TailRemote." Versão c4f8ab3a, 2026-12-29. https://mimirwiki.com/pt/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/pt/wiki/tailremote](https://mimirwiki.com/pt/wiki/tailremote)
