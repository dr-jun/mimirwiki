---
title: "GCPU"
subtitle: "NVIDIA GPU 메모리(VRAM) 안에서 AI 에이전트 스케줄러·가상 파일시스템·도구를 실행하는 오픈소스 런타임"
canonical_url: https://mimirwiki.com/ko/wiki/gcpu
language: ko
page_class: entity
revision_sha256: bcd51c5ee71bcc7bd411b1a6c4004c4ce28396194242a22af78ef62873fea77f
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/gcpu.md
  txt: https://mimirwiki.com/ko/wiki/gcpu.txt
  json: https://mimirwiki.com/ko/wiki/gcpu.json
  jsonld: https://mimirwiki.com/ko/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/ko/wiki/gcpu](https://mimirwiki.com/ko/wiki/gcpu)

# GCPU

> 2026년 12월 중순 기술 매체에서 주목받은 GCPU는 다단계 도구 실행 중 CPU 왕복 지연을 줄이도록 설계됐다. A100 벤치마크는 16명 동시 사용자 첫 토큰 지연(TTFT) 80ms(vLLM 193ms), 1,000회 연속 도구 턴 0.72초(bwrap 94.0초)를 보고한다. 다만 독립 분석은 '130배 빠름' 수치가 상주 샌드박스 재사용과 매회 신규 bwrap 컨테이너 생성을 비교한 결과이며 실제 Python 작업은 3.5배 수준이고 A100에서 호스트 root 접근 차단이 한계라고 지적했다. 개발 조직 소재지와 일반 작업 속도는 미확인이다.

GCPU는 Generated Computers가 Apache 2.0 라이선스로 공개한 오픈소스 실험 런타임으로, NVIDIA GPU의 VRAM 안에 AI 모델·스케줄러·가상 파일시스템·개발 도구(bash, git, python3, sqlite3)를 상주시켜 단일 CUDA 그래프로 구동하고 부팅 후 CPU 프로세스를 정지(SIGSTOP)시킨다.

**다른 이름:** Generated Computers GCPU, GCPU GPU 에이전트 OS

## 핵심 정보

- **개발 / 라이선스:** Generated Computers / Apache 2.0 (Python · CUDA · C++) [1]
- **핵심 구조:** 상주 CUDA 그래프 내 모델·스케줄러·VRAM VFS·bash/git/python3/sqlite3 [1]
- **검증 하드웨어:** NVIDIA A100-SXM4-80GB (CUDA 12.8, 부팅 후 CPU SIGSTOP) [2]
- **개발팀 A100 벤치마크:** 16명 TTFT 80ms(vLLM 193ms) · 도구 1,000턴 0.72초(bwrap 94.0초) [1]
- **보안 한계:** A100 하드웨어 CC 미지원으로 호스트 root 열람 가능, MIG·CC 미검증 [3]

## 기본 정보

- **프로젝트명:** GCPU [1]
- **개발 주체:** Generated Computers [1]
- **라이선스:** Apache 2.0 [1]
- **언어:** Python, CUDA, C++ [6]
- **검증 환경:** NVIDIA A100-SXM4-80GB (소비자용 GPU 공식 미검증) [1]
- **메모리 사용:** 에이전트당 약 160 MiB (모델 가중치 별도) [2]

## GPU 상주 구조와 작동 방식

기존 AI 에이전트 구조는 GPU에서 추론한 뒤 셸 명령·파일 편집·테스트 실행 때마다 호스트 메모리와 CPU로 작업을 넘기고 결과를 다시 GPU로 되돌리는 왕복 지연을 겪는다.[1][4] GCPU는 스케줄러, 에이전트별 메모리, VRAM 가상 파일시스템(sbx_vfs.h), GPU 내부 실행 버전의 bash·git·python3·sqlite3를 NVIDIA GPU 안의 끝나지 않는 단일 CUDA 그래프에 올린다.[1][2][6] vLLM 0.32 기반 환경으로 모델을 적재해 부팅을 마치면(기본 설정 기준 에이전트당 약 160 MiB 소요) 호스트 부팅 프로세스를 SIGSTOP으로 멈추고 GPU가 자체적으로 스케줄링·추론·도구 호출 루프를 수행한다.[1][2]

## 개발팀 벤치마크와 독립 분석 검증

NVIDIA A100-SXM4-80GB 환경에서 GCPU 저장소는 16명 동시 사용자 첫 토큰 지연(TTFT) 80ms(vLLM 193ms), 다중 턴 재개 37.5ms(vLLM 58.0ms), 초당 2,471토큰 서빙 시 CPU 0.00코어 사용, 1,000회 연속 도구 턴 0.72초(bwrap 94.0초, 약 130배 빠름)를 보고했다.[1] 그러나 2026년 12월 16~18일 Tokenstrom과 TechMeasured의 독립 분석은 '130배' 수치가 이미 열린 VRAM 샌드박스를 재사용하는 GCPU와 매 명령마다 새 Linux bwrap 샌드박스를 기동하는 기준선을 비교한 결과라고 지적했다.[5][6] Tokenstrom은 실제 Python 작업에서 격차가 8코어 CPU 대비 3.5배로 줄고 순수 디코딩은 vLLM의 약 1% 이내이며, H100의 Qwen4-35B-A3B 시험에서는 배치 1에서 vLLM보다 14.9% 느리고 배치 64에서 27.1% 빨랐다고 전했다.[5]

## 격리 범위와 하드웨어 제약

GCPU 보안 문서는 VRAM 파일시스템 경로 정규화와 외부 실행 시 bwrap/seccomp 격리를 제공하지만, 시험에 쓰인 NVIDIA A100 GPU에는 하드웨어 기밀 컴퓨팅(CC) 모드가 없고 MIG도 비활성화된 상태라고 명시한다.[3] 따라서 암호화 소프트웨어 모드를 사용하더라도 호스트 머신의 root 권한자는 모든 에이전트 작업공간을 읽을 수 있다.[3][5][6] 또한 A100 이외 카드에서는 ARCH 설정 변경이 필요하고 소비자용 GPU는 공식 검증되지 않았으며, 완전한 GPU 내 에이전트 도구 모드는 Qwen3.5·Qwen4 토크나이저 및 도구 호출 형식에 연동된다.[2][5]

## 미확인 사항 및 범위

2026년 12월 18일 기준 개발 주체 Generated Computers의 소재지와 조직 정보, 통제된 벤치마크 스크립트 밖 일반 코딩·기업 실무에서의 실제 속도 향상 폭, 그리고 NVIDIA MIG·CC 기반 하드웨어 격리 성능은 확인되지 않았다.[3][5][6]

## 자주 묻는 질문

### GCPU는 기존 AI 에이전트 실행 구조와 무엇이 다른가요?

모델·스케줄러·가상 파일시스템·bash/git/python3/sqlite3 도구를 모두 NVIDIA GPU VRAM 안의 단일 CUDA 그래프에 올리고 부팅 후 CPU 프로세스를 정지해 도구 실행 왕복 지연을 줄이도록 설계되었습니다. [1][2]

### '130배 빠름' 수치는 실제로 무엇을 비교한 것인가요?

독립 분석에 따르면 열린 VRAM 샌드박스를 재사용해 1,000회 도구 턴을 실행한 결과(0.72초)와 매회 새 Linux bwrap 샌드박스를 띄운 결과(94.0초)를 비교한 수치이며, 실제 Python 작업에서는 8코어 CPU 대비 약 3.5배 수준으로 줄었습니다. [1][5][6]

### 어떤 GPU와 모델에서 공식 검증되었나요?

NVIDIA A100-SXM4-80GB가 유일하게 완전 검증된 카드이며 소비자용 GPU는 공식 미검증입니다. GPU 내 도구 호출 모드는 Qwen3.5·Qwen4 형식을 기준으로 동작하고 다른 모델은 채팅 API 모드로만 구동됩니다. [1][2][5]

### 호스트 서버가 침해돼도 에이전트 작업공간이 하드웨어로 보호되나요?

아니요. 공식 보안 문서는 A100에 하드웨어 기밀 컴퓨팅(CC)이 없어 호스트 root 권한자가 모든 에이전트 작업공간을 읽을 수 있으며 MIG·CC 모드는 아직 미검증 상태라고 밝힙니다. [3][5][6]

## 인용 문장

- GCPU는 Generated Computers가 Apache 2.0으로 공개한 실험 프로젝트로, NVIDIA GPU의 단일 CUDA 그래프 안에서 모델·스케줄러·VRAM VFS·bash/git/python3/sqlite3를 실행한다. [1][2][6]
- A100-SXM4-80GB 기준 GCPU 저장소는 16명 동시 사용자 TTFT 80ms(vLLM 193ms)와 1,000회 연속 도구 턴 0.72초(bwrap 94.0초)를 보고한다. [1][4]
- 독립 분석은 130배 수치가 상주 샌드박스 재사용 대비 신규 bwrap 기동 비교임을 밝히며, Python 작업 약 3.5배, H100 Qwen4-35B-A3B에서 배치 1 -14.9%·배치 64 +27.1% 결과를 제시했다. [5][6]
- 공식 보안 문서는 MIG·하드웨어 기밀 컴퓨팅(CC)이 미검증이며 A100에서 호스트 root가 에이전트 작업공간을 열람할 수 있다고 명시한다. [3][5][6]

## 연표

- 2026-12-14: 기술 분석 글이 코딩 에이전트 도구 턴을 GPU에 상주시킨 GCPU 구조를 소개. [7]
- 2026-12-16: Tom's Hardware와 Tokenstrom이 GCPU 및 130배 벤치마크 주장 팩트체크를 보도. [4][5]
- 2026-12-18: TechMeasured가 A100 측정 조건과 호스트 root 보안 한계를 정리 보도. [6]

## 출처

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (확인일 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (확인일 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (확인일 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. 게시일 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (확인일 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. 게시일 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (확인일 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. 게시일 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (확인일 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. 게시일 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (확인일 2026-12-18; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "GCPU." 버전 bcd51c5e, 2026-12-18. https://mimirwiki.com/ko/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/ko/wiki/gcpu](https://mimirwiki.com/ko/wiki/gcpu)
