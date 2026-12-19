# AI Paper Digest — 2026-12-19

- 한국어 PDF 본문 요약 완료: **1편**
- arXiv candidates retrieved: **150**
- Scores represent **keyword relevance only**, not research quality.
- 완료된 한국어 PDF 본문 요약만 표시합니다. 실패·미완료 결과는 저장하지 않습니다.

## 1. Building Agentic Inference Platforms: The Case for Storage

- arXiv: https://arxiv.org/abs/2612.29155
- Published (UTC): 2026-12-17T17:06:47Z
- Topics: LLM, Agent
- Keyword relevance: 40/100
- Authors: Jonathan Terner, Lei Pan, Vasily Tarasov, Radu Stoica, Animesh Trivedi
- Summary source: fulltext_llm_ko
- PDF pages: 26

## 연구 목적
* AI 플랫폼 설계자들이 에이전틱 워크로드(agentic workloads)를 지원하기 위해 스토리지에 대해 던지는 질문(DRAM 외 추가 스토리지 필요성 및 용량, 스토리지 속도, 대역폭 요구사항, 에이전틱 워크로드에 도움이 되는 스토리지 특성)을 분석하는 것 [p. 1]
* 에이전틱 추론을 위한 1차 용량 모델(first-order capacity model)을 개발하고, 스토리지 성능의 상·하한선을 분석하는 것 [p. 1]
* 컴퓨팅(GPU)과 용량 간의 결합을 끊어내어 스토리지 계층을 일급(first-class) 리소스로 도입하는 아키텍처적 당위성을 주장하는 것 [p. 1, 5]

## 핵심 아이디어 및 방법
* **외부 공유 스토리지 계층 도입:** KV 캐시 등 추론 상태를 위한 외부 공유 티어(예: 분산 파일 시스템, NVMe 플래시, JBOD/JBOF 인클로저)를 인프라 설계의 일급 리소스로 도입 [p. 1, 4, 5]
* **연산과 메모리 용량의 분리 (Decoupling):** 컴퓨팅 풋프린트를 건드리지 않고도 분산 스토리지를 통해 용량과 대역폭을 확장하며, 유휴 세션을 스토리지로 오프로딩하여 GPU 재연산 비용을 I/O 복원으로 대체 [p. 1, 4]
* **분석적 용량 모델 (Analytical Capacity Model):** 1차 원리에 기반하여 상주 세션(resident sessions)과 전체 세션 집단 간의 용량 부족분(capacity deficit)을 수치화하고 사전 계획 지침 제공 [p. 6]
* **Mamba 체크포인트 보존 정책 (Mamba Checkpoint Retention):** Dense 모드, 보존 간격(Retention Interval), Align 모드, Marconi 정책 등을 통해 Mamba-2 하이브리드 모델의 순환 상태(recurrent state)를 효율적으로 관리 [p. 25-26]

## 실험 및 주요 결과
* **플릿 배포 용량 결손 (Capacity Deficit):** 활발히 토큰을 생성 중인 세션들만 유지하도록 사이징된 플릿은, 전체 세션 집단이 요구하는 상태의 **8%에서 31%**까지만 도달할 수 있으며 나머지는 DRAM 외의 티어(스토리지)에 의존해야 함 [p. 1, 6]
* **레퍼런스 아키텍처 대비 한계:** 현재 NVIDIA 파트너 레퍼런스 아키텍처(2025)가 할당하는 가속기당 읽기 처리량은 에이전틱 플릿이 끌어낼 수 있는 수준보다 대략 **4배 낮음** [p. 1]
* **모델별 용량 모델 적용 결과 (120,000 토큰 컨텍스트, 총 20,000개 세션, 5% HBM 상주 기준):**
  * **MiniMax-M2 (GQA):** 작업 세트 554.3 TiB, 스토리지 부족분 503.1 TiB, 스토리지 부하는 2,847개 세션(14%) [p. 10]
  * **GLM-5.3 (MLA):** 작업 세트 196.1 TiB, 스토리지 부족분 144.9 TiB, 스토리지 부하는 6,220개 세션(31%) [p. 10]
* **데이터셋:** Claude Code 프록시 트레이스에서 파생된 WekaTrace 코퍼스(183개 세션, 44,990개 모델 요청) 및 시뮬레이션 데이터(20,000개 세션, 2.40억 토큰 규모) 활용 [p. 7, 20, 23-24]

## 한계 및 주의점
* 생산 엔진(Production engines)이 사용하는 추가적인 메커니즘들(예: GLM과 DeepSeek 등이 사용하는 데이터 병렬 어텐션 등)은 모델링되지 않았음 [p. 22]
* 본문에 제시된 분석은 특정 가정(예: 5% 상주율, 세션당 120,000 토큰 고정 등)을 기반으로 하므로 워크로드 특성에 따라 결과가 달라질 수 있음 [p. 6, 7, 18]

## AI 엔지니어 관점에서 볼 점
* 에이전틱 워크로드는 수 십~수 백 턴과 대규모 문맥(20만~200만 토큰)이 누적되고, GPU 비활성 상태가 수 시간~수 일 동안 지속될 수 있으므로 기존 HBM/DRAM 중심의 메모리 관리에서 벗어나 NVMe 기반의 외부 공유 스토리지 계층을 필수로 고려해야 한다 [p. 3, 4].
* 스토리지 계층은 단순한 백업을 넘어, 프리필(prefill) 연산 비용을 캐시 검색(cache retrieval)으로 대체하고 분리형 프리필/디코드 아키텍처 간 상태를 공유하는 핵심 인프라로 설계되어야 한다 [p. 5, 14, 15].

에이전틱 워크로드에서 누적되는 방대한 KV 캐시와 순환 상태를 효율적으로 관리하기 위해, 외부 공유 스토리지를 일급 인프라 계층으로 도입하여 컴퓨팅과 용량의 결합을 분리해야 한다.
