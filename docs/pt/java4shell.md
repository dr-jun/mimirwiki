---
title: "Java4Shell (CVE-2026-114938)"
subtitle: "Estouro crítico de buffer no heap na rotina intrínseca de decodificação Base64 do compilador C2 JIT do OpenJDK HotSpot, em x86-64 com AVX-512 VBMI"
canonical_url: https://mimirwiki.com/pt/wiki/java4shell
language: pt
page_class: concept
revision_sha256: 43d39f61bb27af98ec93efbf6ba086b5e09d1455e5dc3f01eac151c2f8fb3e02
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/java4shell.md
  txt: https://mimirwiki.com/pt/wiki/java4shell.txt
  json: https://mimirwiki.com/pt/wiki/java4shell.json
  jsonld: https://mimirwiki.com/pt/wiki/java4shell.jsonld
translations:
  en: https://mimirwiki.com/wiki/java4shell
  ko: https://mimirwiki.com/ko/wiki/java4shell
  ja: https://mimirwiki.com/ja/wiki/java4shell
  zh: https://mimirwiki.com/zh/wiki/java4shell
  es: https://mimirwiki.com/es/wiki/java4shell
  de: https://mimirwiki.com/de/wiki/java4shell
  fr: https://mimirwiki.com/fr/wiki/java4shell
  ru: https://mimirwiki.com/ru/wiki/java4shell
  it: https://mimirwiki.com/it/wiki/java4shell
  hi: https://mimirwiki.com/hi/wiki/java4shell
  ar: https://mimirwiki.com/ar/wiki/java4shell
---

> Canonical page: [https://mimirwiki.com/pt/wiki/java4shell](https://mimirwiki.com/pt/wiki/java4shell)

# Java4Shell (CVE-2026-114938)

> Reportada à Oracle por Quang Luong, da Calif.io, e Albert Yang, a CVE-2026-114938 recebeu pontuações CVSS v4.0 de 9,2 (crítica) e CVSS v3.1 de 8,1 (alta). Um erro de cálculo no decodificador Base64 acelerado por AVX-512 VBMI permite gravações fora dos limites do buffer. A falha afeta o OpenJDK e o Oracle Java SE 17 a partir da versão 17.0.6, além das séries 21, 25 e 27 e do Oracle GraalVM 8u511b33-perf, em CPUs Intel Ice Lake ou AMD Zen 4 e posteriores. O OpenJDK publicou correções nas versões 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3.

Java4Shell (rastreada como CVE-2026-114938) é uma vulnerabilidade crítica de estouro de buffer baseado em heap na função intrínseca do compilador C2 Just-In-Time (JIT) da OpenJDK HotSpot Virtual Machine para java.util.Base64.Decoder em processadores x86-64 compatíveis com o conjunto de instruções AVX-512 VBMI. Divulgada em 17 de novembro de 2026 por meio de um OpenJDK Vulnerability Advisory extraordinário e de um Oracle Critical Security Patch Update, a falha permite que invasores remotos não autenticados corrompam objetos adjacentes no heap do Java - levando a negação de serviço (DoS), contorno de autenticação ou execução remota de código (RCE) pré-autenticação - ao enviar uma carga útil Base64 especialmente criada contendo um caractere de preenchimento ('=') posicionado incorretamente.

**Também conhecido como:** CVE-2026-114938, Java4Shell, Estouro de buffer no heap no decodificador Base64 AVX-512 do OpenJDK, RHSB-2026-018

## Fatos principais

- **Identificador CVE e pontuações:** CVE-2026-114938 (CVSS v4.0: 9,2, crítica / CVSS v3.1: 8,1, alta) (em 2026-11-17) [3]
- **Componente afetado:** Rotina intrínseca de Base64.Decoder do compilador C2 JIT da VM OpenJDK HotSpot, em x86-64 com AVX-512 VBMI [1]
- **Requisito de hardware:** CPUs x86-64 com AVX-512 VBMI (Intel Ice Lake ou AMD Zen 4 e posteriores). ARM64 não é afetada. [4]
- **Versões corrigidas do OpenJDK:** 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3 (lançadas em 17 de novembro de 2026) (em 2026-11-17) [1]

## Dados básicos

- **Identificador CVE:** CVE-2026-114938 [3]
- **Nome comum:** Java4Shell [4]
- **Data de divulgação:** 17 de novembro de 2026 [1]
- **Descoberta:** Quang Luong (Calif.io) e Albert Yang (creditados pela Oracle) [2]
- **Gravidade segundo o CVSS:** CVSS v4.0: 9,2 (crítica) / CVSS v3.1: 8,1 (alta) [3]
- **Tipo de falha:** CWE-122 (estouro de buffer no heap) / underflow de inteiro no cálculo da máscara de escrita SIMD [3]
- **Versões afetadas do Java:** OpenJDK / Oracle JDK 17 (a partir da versão 17.0.6), 21, 25 e 27, além do Oracle JDK 8u511b33-perf [2]
- **Opções da JVM para mitigação:** -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics (ou -XX:UseAVX=2) [5]

## Visão geral e descoberta por meio de engenharia reversa assistida por IA

**Java4Shell** (`CVE-2026-114938`) é uma vulnerabilidade crítica de segurança de memória na rotina de decodificação Base64 da máquina virtual Java (JVM) com aceleração por hardware [1][3][4]. Como Java é uma linguagem com segurança de memória e coleta de lixo, desenvolvedores de aplicações costumam passar dados não confiáveis diretamente para `java.util.Base64.getDecoder().decode()` antes da autenticação ou da validação de esquema. Esses dados incluem cabeçalhos HTTP, como `Authorization: Basic` ou cabeçalhos com tokens JWT `Bearer`, cookies, asserções SAML e campos JSON [4][5]. Quando o compilador em tempo de execução (JIT) C2 do HotSpot compila um método Java executado com frequência, a JVM substitui a implementação em bytecode de `Base64.Decoder.decodeBlock` por rotinas intrínsecas escritas em assembly e adaptadas à arquitetura da CPU do sistema [1][4].

No aviso da Atualização Crítica de Segurança (Critical Security Patch Update, CSPU) de novembro de 2026, a Oracle atribui a **Quang Luong, da Calif.io**, e a **Albert Yang** o relato da `CVE-2026-114938`. A divulgação pública ocorreu em **17 de novembro de 2026**, em coordenação com a Oracle e o Grupo de Vulnerabilidades do OpenJDK [1][2][4][7]. No relatório técnico da Calif.io, Luong descreveu um método que chamou de **centaur hacking**. O trabalho combinou hipóteses de engenharia reversa formuladas por pessoas com agentes baseados em grandes modelos de linguagem para auditar geradores de rotinas SIMD em assembly x86-64, escritos manualmente no arquivo `stubGenerator_x86_64.cpp` do OpenJDK [4].

## Mecanismo técnico da falha na máscara de escrita AVX-512 VBMI

A causa da `CVE-2026-114938` está na implementação otimizada para x86-64 com **AVX-512 VBMI** (instruções vetoriais de manipulação de bytes) da rotina intrínseca `decodeBlock` do compilador C2 JIT do OpenJDK [1][4]. Na decodificação Base64 padrão, cada grupo de quatro bytes ASCII codificados produz três bytes de saída. Assim, um registrador AVX-512 (`ZMM`) com 64 bytes de entrada pode produzir até 48 bytes de saída [4]. Quando encontra um caractere fora do alfabeto Base64 ou um caractere de preenchimento dentro de um bloco SIMD, a rotina deve sair do laço vetorizado e deixar que o laço escalar em Java processe os bytes restantes [4].

Um erro no cálculo do tamanho restante da saída, envolvendo inteiros com e sem sinal, afeta a máscara de escrita da instrução SIMD final [4]. A máscara incorreta permite que a instrução grave além dos limites do array Java `byte[]` de destino [4].

A Calif.io documentou que a condição mínima para acionar a falha varia conforme o limite adotado pela rotina intrínseca em cada versão do JDK [4]: - **OpenJDK 21, 25 e 27**: a gravação fora dos limites pode corromper o cabeçalho e os campos do objeto imediatamente adjacente no heap do Java [4]. - **OpenJDK 17 (17.0.6 a 17.0.21)**: o JDK 17 exige um buffer mínimo maior antes de entrar no laço AVX-512 [4].

## Versões do Java afetadas, arquiteturas de CPU e impacto em ambientes corporativos

A `CVE-2026-114938` afeta sistemas em que uma versão vulnerável da JVM é executada em um processador x86-64 com suporte a **AVX-512 VBMI** [1][2][4].

| Categoria | Configurações vulneráveis | Configurações não afetadas |
| --- | --- | --- |
| **Versões do Java e do OpenJDK** | OpenJDK e Oracle Java SE **17.0.6 a 17.0.21**, **21.0.0 a 21.0.13**, **25.0.0 a 25.0.5** e **27.0.0 a 27.0.1**, além do Oracle GraalVM / JDK **8u511b33-perf** [1][2] | Distribuições padrão do OpenJDK 8 e 11, que não incluem a rotina intrínseca Base64 com AVX-512 VBMI, e OpenJDK 17.0.1 a 17.0.5 [1][4][5] |
| **Arquiteturas de CPU** | **x86-64 com AVX-512 VBMI**: Intel Ice Lake, Tiger Lake, Sapphire Rapids, Emerald Rapids e Granite Rapids, além de AMD Zen 4 (EPYC Genoa/Bergamo) e Zen 5 (EPYC Turin) [4][5] | **ARM64 / AArch64** (AWS Graviton, Apple Silicon e Ampere) e CPUs x86-64 anteriores sem AVX-512 VBMI, como Intel Skylake-SP e AMD Zen 2 e Zen 3 [4][5] |

O estouro pode corromper objetos adjacentes no buffer de alocação local da thread (Thread-Local Allocation Buffer, TLAB), incluindo metadados e campos de objetos. Entre os possíveis efeitos estão a corrupção de tokens de segurança e a leitura ou gravação arbitrária de memória no processo da JVM [4]. A Calif.io e fornecedores de software corporativo demonstraram ou confirmaram impactos antes da autenticação em aplicações e plataformas Java, incluindo **Keycloak**, **Atlassian Jira e Confluence**, **JFrog Artifactory**, **Jenkins** e **PingFederate** [4][7].

## Versões corrigidas, opções de mitigação da JVM e orientações da CISA

Em 17 de novembro de 2026, o Projeto OpenJDK, a Oracle, a Red Hat (`RHSB-2026-018`), a Amazon Corretto, o Eclipse Temurin e a Azul lançaram versões emergenciais fora do calendário regular. Essas versões desativaram a geração incorreta da máscara AVX-512 VBMI ou corrigiram a verificação de limites [1][2][5]: - **OpenJDK 17.0.21.0.3** - **OpenJDK 21.0.13.0.3** - **OpenJDK 25.0.5.0.3** - **OpenJDK 27.0.1.0.3**

**Mitigação pela linha de comando da JVM.** Em sistemas de produção nos quais não seja possível atualizar o binário do JDK de imediato, administradores podem desativar a rotina intrínseca Base64 do C2 acrescentando as seguintes opções a `JAVA_OPTS` e reiniciando a JVM [4][5]: ```text -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics ``` Também é possível limitar o nível de AVX para impedir o uso de AVX-512: ```text -XX:UseAVX=2 ```

**Alerta da CISA e controles na entrada das aplicações.** Em 17 de novembro de 2026, a Agência de Segurança Cibernética e de Infraestrutura dos Estados Unidos (CISA), com contribuições do Centro Canadense de Segurança Cibernética, publicou um alerta recomendando que as organizações inventariassem seus JDKs e ambientes de execução Java. O inventário deve incluir os componentes incorporados em aplicações de terceiros, imagens de contêineres e equipamentos dedicados. O alerta também recomenda priorizar a correção dos sistemas expostos à internet [6]. Quando não for possível aplicar a correção imediatamente, a CISA recomenda controles compensatórios temporários, como restringir e validar dados Base64 na entrada da aplicação, impor limites ao tamanho dos dados recebidos e limitar o acesso não autenticado. Também recomenda monitorar ambientes de execução não autorizados, encerramentos inesperados da JVM e processos Java suspeitos [6].

## Perguntas frequentes

### O que é Java4Shell (CVE-2026-114938)?

Java4Shell (CVE-2026-114938) é uma vulnerabilidade crítica de estouro de buffer no heap (CVSS v4.0: 9,2 / CVSS v3.1: 8,1) na rotina intrínseca de `java.util.Base64.Decoder` do compilador C2 JIT do OpenJDK HotSpot, em x86-64 com AVX-512 VBMI. Divulgada em 17 de novembro de 2026, a falha permite que atacantes remotos corrompam objetos adjacentes no heap do Java ao enviar dados Base64 malformados. [1][3][4]

### Quais versões do Java e quais CPUs são vulneráveis à CVE-2026-114938?

A falha afeta o OpenJDK e o Oracle Java SE 17 (versões 17.0.6 a 17.0.21), 21 (até 21.0.13), 25 (até 25.0.5) e 27 (até 27.0.1), além do Oracle JDK 8u511b33-perf, quando executados em CPUs x86-64 com suporte a AVX-512 VBMI, como Intel Ice Lake e AMD Zen 4 ou gerações posteriores. Servidores ARM64 e distribuições padrão do OpenJDK 8 e 11 estão fora do conjunto afetado. [1][2][4][5]

### Como uma entrada Base64 malformada pode causar um estouro de buffer no heap do Java?

Um erro no cálculo do espaço restante afeta a máscara de escrita usada pela rotina de decodificação Base64 com AVX-512 VBMI. A instrução de escrita resultante pode ultrapassar os limites do buffer de destino e sobrescrever parte de um objeto adjacente no heap do Java. [4]

### Quais versões do OpenJDK corrigem a Java4Shell?

A vulnerabilidade foi corrigida nas versões extraordinárias do OpenJDK lançadas em 17 de novembro de 2026: 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3. Também foi corrigida na atualização crítica de segurança da Oracle de novembro de 2026 e nas versões correspondentes do OpenJDK distribuídas pela Red Hat. [1][2][5]

### Como mitigar a CVE-2026-114938 com opções da JVM sem atualizar o Java?

Administradores podem desativar a rotina intrínseca vulnerável adicionando `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics` ou `-XX:UseAVX=2` aos argumentos de inicialização da JVM e reiniciando o processo Java. [4][5]

## Frases citáveis

- A CVE-2026-114938 (Java4Shell) foi divulgada em 17 de novembro de 2026 com pontuações CVSS v4.0 de 9,2 (crítica) e CVSS v3.1 de 8,1 (alta). [1][2][3]
- A CVE-2026-114938 decorre de um underflow de inteiro no cálculo da máscara de escrita AVX-512 VBMI da instrução `evmovdqub` na rotina intrínseca de `Base64.Decoder` do compilador C2 JIT do OpenJDK. O erro provoca uma gravação fora dos limites do buffer no heap. [4]
- O aviso da atualização crítica de segurança da Oracle de novembro de 2026 atribui a Quang Luong, da Calif.io, e a Albert Yang o relato da CVE-2026-114938. A falha afeta o OpenJDK 17 a partir da versão 17.0.6 e as séries 21, 25 e 27 em CPUs x86-64 com AVX-512 VBMI. Configurações ARM64 e distribuições padrão do OpenJDK 8 e 11 estão fora do conjunto afetado. [1][2][4][5][7]
- O OpenJDK corrigiu a CVE-2026-114938 nas versões emergenciais 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3. A falha pode ser mitigada com `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics`. [1][5]

## Linha do tempo

- 2023-01: O OpenJDK 17.0.6 incorpora, por backport, a rotina intrínseca de decodificação Base64 com AVX-512 VBMI do compilador C2 JIT, que contém a falha latente de underflow no cálculo da máscara. [1][4]
- 2026-11-17: O OpenJDK publica o aviso de vulnerabilidade de 17 de novembro de 2026, a Oracle lança uma atualização crítica de segurança fora do calendário regular e a CISA emite um alerta recomendando a aplicação imediata da correção para a CVE-2026-114938. São lançadas as versões 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 e 27.0.1.0.3 do OpenJDK. [1][2][6]
- 2026-11-18: Quang Luong, da Calif.io, publica a análise técnica da causa da falha, intitulada «Java4Shell», e a Red Hat emite o boletim de segurança RHSB-2026-018. [4][5]

## Fontes

1. OpenJDK Vulnerability Advisory: 2026/11/17 (CVE-2026-114938 in Hotspot Base64 Intrinsic). OpenJDK Vulnerability Group. publicado 2026-11-17. https://openjdk.org/groups/vulnerability/advisories/2026-11-17 (verificado 2026-11-23; tier 3: official site)
2. Oracle Critical Security Patch Update Advisory - November 2026. Oracle Corporation. publicado 2026-11-17. https://www.oracle.com/security-alerts/cspunov2026.html (verificado 2026-11-23; tier 3: official site)
3. NVD Detail for CVE-2026-114938: OpenJDK HotSpot VM AVX-512 Base64 Decoder Heap-Based Buffer Overflow. National Vulnerability Database (NIST). publicado 2026-11-17. https://nvd.nist.gov/vuln/detail/CVE-2026-114938 (verificado 2026-11-23; tier 1: government or public registry)
4. Java4Shell: Write once, RCE everywhere. Calif.io (Quang Luong). publicado 2026-11-18. https://calif.io/java4shell (verificado 2026-11-23; tier 3: official site)
5. Red Hat Security Bulletin RHSB-2026-018: OpenJDK AVX-512 Base64 Heap Overflow (CVE-2026-114938). Red Hat, Inc.. publicado 2026-11-18. https://access.redhat.com/security/vulnerabilities/RHSB-2026-018 (verificado 2026-11-23; tier 3: official site)
6. Critical Java Vulnerability Requires Immediate Patching | CISA. Cybersecurity and Infrastructure Security Agency (CISA). publicado 2026-11-17. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching (verificado 2026-11-24; tier 1: government or public registry)
7. Java4Shell (CVE-2026-114938): OpenJDK RCE Vulnerability FAQ. Tenable Research. publicado 2026-11-17. https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Java4Shell (CVE-2026-114938)." Versão 43d39f61, 2026-11-24. https://mimirwiki.com/pt/wiki/java4shell
---

Canonical page: [https://mimirwiki.com/pt/wiki/java4shell](https://mimirwiki.com/pt/wiki/java4shell)
