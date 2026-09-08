# [AI] 서비스 아키텍처 모듈화

작성일 : 2026년 09월 02일
\n수정일 : 2026년 09월 06일
\n작성자 : [lena.cho](https://github.com/HyeerinCho), [yuta.jeong](https://github.com/hrunj1230)

> [!IMPORTANT]
> 2026/09/04 업데이트 — **확정 API(15개) 반영**
> (수정) [경계] 엔드포인트 20개 → **15개**, 경로 `/ai/api/v1/*` 로 전면 변경
> (삭제) [모듈] **궁합 채점(오행 5×5 표) 모듈 제거** — 점수는 백엔드가 산출해 입력으로 전달, AI 서버는 문장화만 담당
> (삭제) [모듈] **관상 재해석 모듈 제거** — 얼굴 계측값 비저장 정책 확정
> (수정) [배포] 가상 소개팅을 Job 방식 → **요청 연결 직접 SSE(동기 스트리밍)** 로 변경, 중단 시 완성 메시지까지만 저장
> (추가) [배포] 단일 애플리케이션 → **`ai-api` · `ai-worker` · `model-serving` 3개 배포 단위**로 분리

> [!NOTE]
> 이 문서의 엔드포인트·요청·응답 계약은 **`AI서버_API_스키마_v3.0.md`(확정본, 엔드포인트 15개)** 를 따릅니다.

| 관련 문서 | 내용 |
| --- | --- |
| `AI서버_API_스키마_v3.0.md` | 엔드포인트·요청·응답 계약 (정본) |
| `AI_엔드포인트_연동_다이어그램.md` | 도메인 서비스 ↔ 엔드포인트 15개 매핑 |
| `AI서버_구조와_연동관계.md` | 백엔드와의 역할 경계·상호작용 패턴·실패 복구 |
| `모델 추론 성능 최적화.md` | 기능군별 성능 지표와 최적화 계획 |

---

## 목차

1. [서비스 아키텍처 다이어그램](#1-서비스-아키텍처-다이어그램)
2. [각 모듈의 책임과 기능](#2-각-모듈의-책임과-기능)
3. [모듈 간 인터페이스 설계](#3-모듈-간-인터페이스-설계)
4. [모듈화 기대 효과와 장점](#4-모듈화-기대-효과와-장점)
5. [서비스 시나리오 부합 근거](#5-서비스-시나리오-부합-근거)

---

## 1. 서비스 아키텍처 다이어그램

### 1-1) 모듈화 배경

기존 AI 서버는 FastAPI 단일 애플리케이션 안에 라우터 · 프롬프트 · 모델 호출 · 후처리가 한 파일 단위로 섞여 있었습니다. 이 상태에서 실제로 발생한 문제는 세 가지입니다.

| 문제 | 구체적인 증상 | 원인 |
| --- | --- | --- |
| 배포 결합 | 연습 대화 프롬프트 한 줄을 고쳐도 관상·사주 파이프라인까지 같이 재배포 | 기능별 경계 없음 |
| 자원 경합 | 관상 분석(20~40초, GPU 점유) 중 연습 대화(15초 SLA)의 p95가 함께 악화 | 장시간 작업과 실시간 요청이 같은 프로세스·같은 GPU 큐 |
| 스케일 단가 | 라우팅·검증만 하는 CPU 작업까지 GPU 인스턴스 위에서 스케일 아웃 | 추론과 비추론이 같은 배포 단위 |

모듈 경계는 **"무엇이 함께 바뀌고, 무엇이 함께 죽는가"** 를 기준으로 그었습니다.

| # | 기준 | 나눈 결과 | 근거 |
| --- | --- | --- | --- |
| ① | **모델 호출 여부** | 모델 모듈 ↔ 결정적 모듈 | 모델 모듈은 프롬프트·모델 버전에 따라 결과가 흔들리고 비용이 붙습니다. 결정적 모듈은 같은 입력에 항상 같은 값을 내고 비용이 0입니다. |
| ② | **상호작용 패턴** | 동기 11 ↔ SSE 1 ↔ 비동기 Job 2 | 15초 SLA를 지켜야 하는 동기 요청과 40초까지 도는 Job은 요구 자원·실패 처리·스케일 곡선이 다릅니다. |
| ③ | **도메인** | 페르소나 · 대화 · 정리 위임 · 관상 · 사주 · Job | 백엔드 도메인 서비스와 1:1로 맞춰 두면 계약 변경의 영향 범위가 한 모듈에 갇힙니다. |

### 1-2) 모듈화 전후 비교

| 구분 | 모듈화 전 | 모듈화 후 |
| --- | --- | --- |
| 배포 단위 | FastAPI 단일 프로세스 1개 | **`ai-api`(CPU) · `ai-worker`(CPU) · `model-serving`(GPU) 3개** |
| AI 서버 내부 | 엔드포인트가 평면으로 나열 | **API 계층 / 기능 모듈 6개 / 공통 모듈 / 코어** 4층 |
| 추론 코드 | 라우터 함수 안에서 직접 SDK 호출 | **`ModelClient` 포트 뒤로 격리** — 라우터는 모델을 모름 |
| 처리 흐름 | 입력·추론·후처리가 한 함수 | **`assembler` → `agent/graph` → `postprocessor` 3단 고정** |
| 사주 간지 | 해석과 계산이 한 덩어리 | **만세력 계산(결정적) + 해설 생성(모델)** 분리 |
| 말투 추출 | 파일 전체를 모델에 투입 | **파싱·마스킹·통계(결정적) + 문체 판정(모델, 샘플링)** 분리 |
| 궁합 | AI가 점수까지 산출 | **채점은 백엔드**, AI는 3문단 문장화만 — 확정 API 반영 |
| 횡단 관심사 | 기능마다 개별 처리 | **공통 모듈로 승격** — 프롬프트 버전 · 캐시 · PII 마스킹 · 관측 · 회복성 |

### 1-3) 전체 서비스 아키텍처

```mermaid
flowchart TB
    APP["모바일 앱<br/>화면 · 진행률 · 복구"]
    BFF["API Gateway · BFF<br/>회원 토큰 검증"]

    subgraph BE["백엔드 도메인 서비스"]
        direction TB
        D1["프로필 · 온보딩"]
        D2["페르소나"]
        D3["채팅 · 연습"]
        D4["대화 정리 위임"]
        D5["관상 · 사주 분석"]
        DX["쿼터 · 기능 플래그 · 비용 통제"]
    end

    RDB[("RDB<br/>회원 · 페르소나 · 분석 결과<br/>ID 생성 · 트랜잭션")]
    OBJ[("Object Storage<br/>imageKey · 단기 서명 URL")]

    subgraph AI["AI 추론 서버"]
        direction TB
        API["ai-api · CPU<br/>동기 11 · SSE 1 · Job 접수 2 · 조회 1"]
        WRK["ai-worker · CPU<br/>관상 · 사주 Job 소비"]
        SRV["model-serving · GPU<br/>LLM · VLM 추론 전용"]
        JOBQ[("Redis<br/>Job 상태 · 큐 · 캐시")]
    end

    APP --> BFF --> BE
    BE --> RDB
    BE --> OBJ
    BE -->|"HTTPS · mTLS<br/>X-Service-Token"| API
    API -->|"Job 발행"| JOBQ
    JOBQ -->|"Job 소비"| WRK
    API -->|"OpenAI 호환 HTTP"| SRV
    WRK -->|"OpenAI 호환 HTTP"| SRV
    WRK -->|"진행률 · 결과"| JOBQ
    OBJ -. "읽기 전용 서명 URL" .-> API

    classDef gpu fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef store fill:#EEF2F7,stroke:#5A7CA6,color:#1E3350
    class SRV gpu
    class RDB,OBJ,JOBQ store
```

**읽는 법**

- **RDB에서 AI 서버로 가는 선이 없습니다.** AI 서버는 무상태이며, 필요한 데이터는 전부 요청 본문으로 받습니다. 저장·ID 생성·트랜잭션은 백엔드가 전담합니다.
- **GPU는 `model-serving` 하나뿐입니다.** `ai-api`와 `ai-worker`는 CPU 인스턴스이며, GPU 비용은 이 한 박스에만 붙습니다.
- **Object Storage만 점선입니다.** 사진은 본문이 아니라 단기 서명 URL로 전달되고, AI 서버는 읽기 전용으로만 접근합니다.
- **회원 토큰은 AI 서버로 넘어오지 않습니다.** 백엔드가 소유권·쿼터를 검증한 뒤 서비스 토큰으로만 호출합니다.

### 1-4) AI 서버 내부 모듈 구성

```mermaid
flowchart TB
    subgraph L1["API 계층 · ai-api"]
        R1["라우터 15개<br/>경로 ID 검증 · 본문 ID 대조"]
        R2["SSE 중계<br/>버퍼링 · 취소 전파"]
        R3["Job 접수 · 조회<br/>202 발행 · 진행률"]
    end

    subgraph L2["기능 모듈"]
        direction LR
        F1["persona<br/>문답 · 요약 · 특성 · 말투"]
        F2["conversation<br/>시뮬 · 리포트 · 연습"]
        F3["exit_delegation<br/>초안 · 발신"]
        F4["face<br/>정면 · 관상 · 궁합"]
        F5["saju<br/>풀이 · 궁합"]
        F6["jobs<br/>상태 저장소"]
    end

    subgraph L3["처리 3단 · 모든 기능 공통"]
        direction LR
        P1["assembler<br/>입력 검증 · 컨텍스트 조립<br/><b>결정적</b>"]
        P2["agent · graph<br/>모델 추론<br/><b>모델</b>"]
        P3["postprocessor<br/>스키마 강제 · ID 되붙임<br/><b>결정적</b>"]
    end

    subgraph L4["공통 모듈 · shared"]
        direction LR
        S1["llm<br/>프로바이더 · 라우팅 · 프롬프트 레지스트리"]
        S2["vision<br/>VLM 클라이언트"]
        S3["queue · streaming<br/>Job 큐 · SSE · 취소"]
        S4["cache · privacy<br/>캐시 키 · PII 마스킹"]
        S5["resilience · observability<br/>타임아웃 · 서킷 · 토큰 계측"]
    end

    subgraph L5["결정적 엔진 · 모델 미사용"]
        direction LR
        G1["만세력 간지 계산"]
        G2["카카오톡 파서 · 통계"]
        G3["질문 진행 규칙<br/>기본 5 + 추가 1"]
        G4["문단 · 등급 검증기"]
    end

    MODEL["model-serving · GPU<br/>LLM(vLLM) · VLM"]

    L1 --> L2 --> L3
    P1 --> P2 --> P3
    L3 --> L4
    P1 -.-> L5
    P3 -.-> L5
    P2 --> MODEL

    classDef gpu fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class MODEL,P2 gpu
    class L5,G1,G2,G3,G4,P1,P3 rule
```

**초록색은 모델을 호출하지 않는 코드입니다.** 만세력 계산·카카오톡 파싱·질문 진행 규칙·문단 검증은 전부 CPU에서 끝나므로 GPU 큐를 점유하지 않고, 같은 입력에 항상 같은 결과를 냅니다.

### 1-5) 요청 처리 3패턴

확정 API의 15개 엔드포인트는 아래 3가지 패턴 중 하나로 처리됩니다. **패턴이 곧 배포 단위 배치의 근거입니다.**

```mermaid
flowchart LR
    subgraph PA["패턴 A · 동기 JSON · 11개"]
        direction TB
        A1["백엔드 요청"] --> A2["ai-api<br/>assembler"] --> A3["model-serving"] --> A4["postprocessor"] --> A5["200 JSON"]
    end

    subgraph PB["패턴 B · SSE 스트림 · 1개"]
        direction TB
        B1["POST /runs"] --> B2["ai-api<br/>SSE 연결 유지"] --> B3["발화 1건 생성"] --> B4["message 이벤트 전송"]
        B4 --> B3
        B4 --> B5["completed · 연결 종료"]
    end

    subgraph PC["패턴 C · 비동기 Job · 2개"]
        direction TB
        C1["POST 접수"] --> C2["ai-api<br/>202 + jobId"] --> C3["Redis 큐"] --> C4["ai-worker<br/>추론 · 진행률"] --> C5["GET /jobs/{jobId}"]
    end
```

| 패턴 | 대상 엔드포인트 | 처리 위치 | SLA | 실패 처리 |
| --- | --- | --- | --- | --- |
| A. 동기 JSON | 페르소나 4 · 정면 인식 1 · 리포트 1 · 연습 1 · 정리 2 · 궁합 리포트 2 | `ai-api` | 15초 | HTTP 상태 코드로 즉시 반환 |
| B. SSE 스트림 | `/simulation-sessions/{sessionId}/runs` | `ai-api` (연결 유지) | 첫 `message` 이벤트까지 5초 | 스트림 시작 후에는 `error` SSE 이벤트 |
| C. 비동기 Job | `/face-analyses`, `/saju-readings` | `ai-worker` | 20~40초 | `JobResponse.error` + `FAILED` |

**패턴 B와 C를 분리한 이유가 핵심입니다.** SSE는 연결을 오래 잡지만 토큰이 계속 흐르므로 사용자가 기다리는 화면이 살아 있습니다. Job은 연결을 끊고 폴링으로 회수하므로 커넥션을 잡지 않습니다. 두 방식을 한 워커 풀에 섞으면 SSE 커넥션이 워커 슬롯을 점유해 Job 처리량이 무너집니다.

---

## 2. 각 모듈의 책임과 기능

### 2-1) 배포 단위 3개

| 배포 단위 | 자원 | 역할 | 상세 기능 | 왜 이 모듈로 분리했는가 |
| --- | --- | --- | --- | --- |
| **`ai-api`** | CPU · 오토스케일 | 요청 수신과 오케스트레이션 | • 15개 라우팅, 경로 ID와 본문 ID 대조<br/>• 동기 11건 처리<br/>• SSE 스트림 1건 유지·중계·취소 전파<br/>• Job 접수(202) 및 상태 조회 | • 인증·검증·조립은 GPU가 필요 없음<br/>• 트래픽에 맞춰 저렴하게 수평 확장<br/>• 재배포가 잦은 계층(계약 변경)을 GPU 재기동과 분리 |
| **`ai-worker`** | CPU · 큐 길이 기반 스케일 | 장시간 비동기 작업 소비 | • 관상 분석 Job<br/>• 사주 풀이 Job<br/>• 진행률 갱신, 재시도, 만세력 계산 | • 20~40초 작업이 동기 요청 커넥션을 잠그지 않도록 격리<br/>• 실패 시 재시도가 사용자 요청과 무관하게 진행<br/>• 큐 길이만 보고 독립 스케일 |
| **`model-serving`** | **GPU** · 최소 대수 유지 | 모델 추론 전용 | • LLM 텍스트 생성(vLLM)<br/>• VLM 얼굴 정면 판정·계측<br/>• 연속 배치, KV 캐시, 토큰 예산 | • **모델 교체·양자화가 비즈니스 로직 배포와 완전히 분리**<br/>• GPU 비용이 이 단위에만 발생해 단가 측정이 명확<br/>• `max_containers`로 비용 상한을 한 곳에서 통제 |

> [!NOTE]
> **왜 `model-serving`을 독립 서비스로 뺐는가** — 모델 추론은 이 서비스에서 유일하게 GPU를 쓰고, 유일하게 "코드를 안 고쳐도 결과가 바뀌는" 구성 요소입니다. 모델 버전·양자화·배치 파라미터 튜닝은 주 단위로 반복되는 반면, API 계약은 스프린트 단위로 바뀝니다. 변경 주기와 자원 성격이 모두 다르므로 배포를 묶을 이유가 없습니다.

### 2-2) 기능 모듈 6개

| 모듈 경로 | 역할 | 담당 엔드포인트 | 상세 기능 | 왜 이 모듈로 분리했는가 |
| --- | --- | --- | --- | --- |
| `features/persona` | 페르소나 생성·학습 | `POST /persona/{buildId}/build-answers`<br/>`POST /persona/{buildId}/build-summary`<br/>`POST /personas/{personaId}/trait-extractions`<br/>`POST /personas/{personaId}/style-extractions` | • 답변 판정과 다음 질문 결정<br/>• 5문항 요약 → `systemPrompt`·`traits` 생성<br/>• 연습 대화에서 특성 후보 추출<br/>• 카카오톡 원문 파싱·마스킹·문체 판정 | • 온보딩 1회성 스파이크로 트래픽 곡선이 다름<br/>• 유일하게 대용량 원문을 다뤄 PII 처리 책임이 집중<br/>• 프롬프트 개선이 가장 잦은 구간 |
| `features/conversation` | 가상 소개팅·연습 대화 | `POST /simulation-sessions/{sessionId}/runs`<br/>`POST /simulation-sessions/{sessionId}/reports`<br/>`POST /practice-sessions/{sessionId}/messages` | • 두 페르소나 교차 발화 생성 및 SSE 전송<br/>• 클라이언트 중단 시 LLM 요청 취소<br/>• 대화 채점·4개 등급·요약 생성<br/>• 연습 1턴 응답 생성 | • **서비스에서 가장 비싼 호출**(1요청 → 최대 20발화)이라 비용 통제를 한곳에 모음<br/>• SSE·취소 처리는 이 모듈만 필요<br/>• 저녁 피크 지속형 부하로 스케일 신호가 독립 |
| `features/exit_delegation` | 관계 정리 위임 | `POST /chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts`<br/>`POST .../messages` | • 대화 이력 기반 초안 3건 생성<br/>• 선택 초안 보정 후 발신 문장 1건 생성<br/>• 종료 권고·사유 코드 판정 | • 실제 사람에게 발신되는 유일한 출력 → **안전 필터 기준이 가장 엄격**<br/>• 이력 필터링 규칙(삭제·이미지 제외)이 이 모듈 고유 |
| `features/face` | 관상 · 사진 검증 | `POST /profile-images/{profileImageId}/verifications`<br/>`POST /face-analyses`<br/>`POST /face-compatibility-reports` | • 대표 사진 정면 여부 판정(VLM)<br/>• 계측값 검증 후 관상 해설 생성(Job)<br/>• 궁합 점수·상세를 3문단으로 문장화 | • **유일하게 VLM을 쓰는 모듈** → 모델 라우팅 경로가 다름<br/>• 이미지 원본 비보관 정책이 이 모듈에 집중<br/>• 동기·Job 두 패턴이 섞여 있어 내부에서 다시 분리 |
| `features/saju` | 사주 풀이 · 궁합 | `POST /saju-readings`<br/>`POST /saju-compatibility-reports` | • 만세력 간지·오행 계산(모델 미사용)<br/>• 계산 결과 기반 풀이 생성(Job)<br/>• 궁합 점수·상세를 3문단으로 문장화 | • **계산과 해설의 성격이 정반대** — 계산은 결정적·무비용, 해설은 확률적·유비용<br/>• 만세력 라이브러리 교체가 LLM 평가와 무관하게 진행되어야 함 |
| `features/jobs` | 비동기 작업 상태 | `GET /jobs/{jobId}` | • Job 등록·진행률·결과·오류 조회<br/>• TTL 관리, 멱등 키 대조 | • 관상·사주 두 도메인이 공유하는 유일한 횡단 리소스<br/>• 저장소(Redis) 교체가 기능 모듈에 영향을 주지 않도록 격리 |

**합계 15개.** 백엔드 CRUD로 처리하는 페르소나 특성 조회·삭제, 쿼터 조회는 AI 엔드포인트가 아니므로 제외했습니다.

### 2-3) 모델 모듈 — 외부 모델을 호출하는 코드

| 모듈 | 담당 처리 | 모델 성격 | 교체 단위(프롬프트 버전) |
| --- | --- | --- | --- |
| `persona/qa/agents` | 답변 충실도 판정, 추가 질문 문구 생성 | LLM | `persona-qa@n` |
| `persona/summary/agents` | 5문답 → 성향 요약 · 시스템 프롬프트 | LLM | `persona-summary@n` |
| `persona/traits/agents` | 연습 대화 → 특성 후보 | LLM | `trait-extract@n` |
| `persona/style/agents` | 샘플 발화 → 말투 프로필 | LLM | `style-profile@n` |
| `conversation/simulation/agents` | 두 페르소나 교차 발화 | LLM | `simulation@n` |
| `conversation/report/agents` | 점수 · 4개 등급 · 요약 | LLM | `sim-report@n` |
| `conversation/practice/agents` | 상대 페르소나 1턴 응답 | LLM | `practice@n` |
| `exit_delegation/*/agents` | 정리 초안 3건, 발신 문장 1건 | LLM | `exit-draft@n`, `exit-message@n` |
| `face/analysis/agents` | 계측값 → 관상 해설 | LLM | `face-interpret@n` |
| `face/verification/services` | 정면 여부 판정 | **VLM** | `face-frontal@n` |
| `saju/reading/agents` | 간지·오행 → 사주 풀이 | LLM | `saju-narrate@n` |
| `face·saju/compatibility/agents` | 점수·상세 → 3문단 리포트 | LLM | `compat-report@n` |

### 2-4) 결정적 모듈 — 모델을 쓰지 않는 코드

| 모듈 | 담당 처리 | 특성 | 교체 단위 |
| --- | --- | --- | --- |
| `saju/calculation` | 만세력 간지 변환, 오행 분포 계산 | 재현 가능 · 수 ms · 비용 0 | 라이브러리 버전 |
| `persona/style/parsers` | 카카오톡 내보내기 파싱, 내 발화 분리, 통계 집계 | 2MB 파일도 CPU 수 초 · 비용 0 | 파서 버전 |
| `persona/qa/services` | 기본 5문항 + 추가 1문항 진행 규칙, `decision` 판정 | 상태 전이가 코드로 고정 | 규칙 버전 |
| `*/postprocessors` | 3문단 강제, 등급 1자 검증, `observationCount` 범위, 라벨 20자 절단 | 스키마 위반을 모델에 되묻지 않고 코드로 교정 | 검증기 버전 |
| `shared/privacy` | 이름·연락처 마스킹, 원본 폐기 | 정규식 · 결정적 | 마스킹 규칙 버전 |

> [!IMPORTANT]
> **결정적 모듈로 뺀 이유는 비용과 재현성입니다.** 만세력 계산과 카카오톡 파싱은 모두 LLM에 맡길 수 있었지만, 그렇게 하면 같은 생년월일에 다른 간지가 나오고 2MB 파일이 통째로 입력 토큰이 됩니다. 검증기 역시 "형식이 틀리면 다시 물어보기"로 처리하면 요청 1건이 LLM 호출 2~3건으로 증폭됩니다.

> [!NOTE]
> **확정 API에서 사라진 결정적 모듈** — 기존 설계의 오행 5×5 궁합 채점 표는 백엔드로 이관되었습니다. AI 서버에서 채점 테이블과 관련 코드가 통째로 제거되었으며, 이때 다른 모듈은 한 줄도 바뀌지 않았습니다. §5-⑤에서 다시 다룹니다.

### 2-5) 공통 모듈 — 횡단 관심사

| 모듈 | 책임 | 노출 필드 · 신호 |
| --- | --- | --- |
| `shared/llm` | 프로바이더 추상화, 모델 라우팅, 프롬프트 레지스트리 | `meta.promptVersion`, `meta.modelId` |
| `shared/vision` | VLM 클라이언트, 이미지 스트림 취득 | — |
| `shared/queue` | Job 발행·소비, 멱등 키, 재시도 | `jobId`, `status`, `progress` |
| `shared/streaming` | SSE 인코딩, 발화 단위 버퍼링, 취소 스코프 | `event`, `sequenceNo` |
| `shared/cache` | 캐시 키에 프롬프트 버전 포함 → 자동 무효화 | `meta.cached` |
| `shared/privacy` | PII 마스킹, 보관 정책 증명 | `stats.maskedEntities`, `retention.*` |
| `shared/resilience` | 타임아웃, 서킷 브레이커, 동시성 제한, 재시도 상한 | 503 `MODEL_UNAVAILABLE` |
| `shared/observability` | 트레이싱, 토큰·지연 계측 | `meta.runId`, `inputTokens`, `latencyMs` |

**공통 모듈은 기능 모듈에 의존하지 않습니다.** 의존 방향은 항상 `features → shared → core`이며 역방향 import는 CI에서 차단합니다.

### 2-6) 설계 원칙

**관심사의 분리** — 계층 간 의존성은 단방향입니다.

```text
API Layer (HTTP · SSE · Job 접수)
    ↓
Graph Layer (워크플로우 오케스트레이션)
    ↓
Agent Layer (프롬프트 · 모델 호출)
    ↓
Service Layer (비즈니스 규칙 · 결정적 계산)
    ↓
Port Layer (ModelClient · VisionClient · JobQueue)
    ↓
model-serving · Redis · Object Storage
```

**입력 · 추론 · 후처리 3단 고정** — 모든 기능 모듈은 아래 3단을 반드시 거칩니다.

| 단계 | 담당 | 모델 사용 | 테스트 |
| --- | --- | --- | --- |
| ① `assembler` · `services` | 입력 검증, 컨텍스트 조립, 결정적 계산, 토큰 예산 산정 | ✕ | 단위 테스트 |
| ② `agents` · `graphs` | 프롬프트 렌더링, 모델 호출, 구조화 출력 파싱 | ○ | mock + 품질 평가 |
| ③ `postprocessors` | 스키마 강제, 길이·개수 제약, ID 되붙임, 마스킹 증명 필드 | ✕ | 단위 테스트 |

**결정적 우선** — 코드로 답이 나오는 것은 모델에 묻지 않습니다. 이 원칙으로 만세력 계산·질문 진행 규칙·문단 검증·특성 병합이 전부 GPU 밖으로 나왔습니다.

**의존성 방향 강제** — `import-linter` 규칙을 CI에 걸어 역방향·횡방향 import를 차단합니다.

```text
apps → features → shared → core
features 끼리는 import 금지
shared 는 features 를 모름
contracts 는 아무것도 import 하지 않음
```

---

## 3. 모듈 간 인터페이스 설계

### 3-1) 인터페이스 전체 지도

| 구간 | 방식 | 포맷 | 인증 | 실패 처리 |
| --- | --- | --- | --- | --- |
| 백엔드 → `ai-api` | HTTPS 동기 | JSON `camelCase` | mTLS 또는 `X-Service-Token` | HTTP 상태 코드 + `ErrorResponse` |
| 백엔드 → `ai-api` (시뮬) | HTTPS SSE | `text/event-stream` | 동일 | 스트림 시작 후 `error` 이벤트 |
| `ai-api` → Redis | 큐 발행 | JSON 메시지 | 내부망 | 재시도 후 `FAILED` |
| Redis → `ai-worker` | 큐 소비 | 동일 | 내부망 | 최대 2회 재시도, DLQ 이동 |
| `ai-api`·`ai-worker` → `model-serving` | HTTP | **OpenAI 호환 스키마** | 내부망 토큰 | 타임아웃 → 서킷 오픈 |
| `ai-api` → Object Storage | HTTPS GET | 바이너리 | 단기 서명 URL | 404 → `INVALID_REQUEST` |
| 모듈 → 모듈(프로세스 내) | 함수 호출 | **Pydantic 모델** | — | 예외 → `core/error_handlers` |

**"함수 호출 → 네트워크"로의 승격이 쉬운 형태를 유지합니다.** 프로세스 내 모듈 간 호출도 원시 `dict`가 아니라 Pydantic 모델로 주고받으므로, 특정 기능 모듈을 별도 서비스로 떼어낼 때 같은 모델을 요청 본문으로 직렬화하기만 하면 됩니다.

### 3-2) 외부 계약 — 백엔드 ↔ AI 서버 (API 명세)

확정 API 15개의 통신 방식과 담당 모듈입니다.

| # | 엔드포인트 | 방식 | 담당 모듈 | 배포 단위 |
| --- | --- | --- | --- | --- |
| 1 | `POST /ai/api/v1/persona/{buildId}/build-answers` | 동기 | `persona/qa` | `ai-api` |
| 2 | `POST /ai/api/v1/persona/{buildId}/build-summary` | 동기 | `persona/summary` | `ai-api` |
| 3 | `POST /ai/api/v1/personas/{personaId}/trait-extractions` | 동기 | `persona/traits` | `ai-api` |
| 4 | `POST /ai/api/v1/personas/{personaId}/style-extractions` | 동기 | `persona/style` | `ai-api` |
| 5 | `POST /ai/api/v1/profile-images/{profileImageId}/verifications` | 동기 | `face/verification` | `ai-api` |
| 6 | `POST /ai/api/v1/simulation-sessions/{sessionId}/runs` | **SSE** | `conversation/simulation` | `ai-api` |
| 7 | `POST /ai/api/v1/simulation-sessions/{sessionId}/reports` | 동기 | `conversation/report` | `ai-api` |
| 8 | `POST /ai/api/v1/practice-sessions/{sessionId}/messages` | 동기 | `conversation/practice` | `ai-api` |
| 9 | `POST /ai/api/v1/chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts` | 동기 | `exit_delegation/drafts` | `ai-api` |
| 10 | `POST /ai/api/v1/chat-rooms/{roomId}/exit-delegations/{delegationId}/messages` | 동기 | `exit_delegation/messages` | `ai-api` |
| 11 | `POST /ai/api/v1/face-analyses` | **Job 202** | `face/analysis` | 접수 `ai-api` → 실행 `ai-worker` |
| 12 | `POST /ai/api/v1/saju-readings` | **Job 202** | `saju/reading` | 접수 `ai-api` → 실행 `ai-worker` |
| 13 | `POST /ai/api/v1/face-compatibility-reports` | 동기 | `face/compatibility` | `ai-api` |
| 14 | `POST /ai/api/v1/saju-compatibility-reports` | 동기 | `saju/compatibility` | `ai-api` |
| 15 | `GET /ai/api/v1/jobs/{jobId}` | 동기 | `jobs` | `ai-api` |

**공통 규약**

| 항목 | 규약 |
| --- | --- |
| 필드 표기 | 외부 JSON `camelCase` ↔ 내부 Python `snake_case` (`CamelModel.alias_generator`) |
| ID 소유권 | 백엔드가 생성, AI 서버는 받은 ID를 그대로 응답에 되붙임 |
| 경로 ID | 요청 본문에 반복하지 않음. 불일치 시 `400 BAD_REQUEST` |
| 미지정 필드 | `extra="forbid"` — 계약 밖 필드는 422로 즉시 거부 |
| 시각 | 오프셋 포함 RFC 3339 |
| 멱등성 | Job 2건은 `Idempotency-Key` 헤더 24시간 보존 → 동일 키 재요청 시 최초 `jobId` 반환 |

### 3-3) 내부 계약 — 포트 인터페이스

기능 모듈은 구체 구현이 아니라 **Protocol(포트)** 에만 의존합니다. 이것이 모델 서빙 교체가 기능 모듈에 파급되지 않는 이유입니다.

```python
# src/shared/llm/ports.py
from typing import AsyncIterator, Protocol, TypeVar
from pydantic import BaseModel

T = TypeVar("T", bound=BaseModel)


class ModelClient(Protocol):
    """모델 서빙에 대한 유일한 통로. features/*는 이 타입만 import 한다."""

    async def generate(
        self,
        prompt_id: str,          # "simulation@3" — 레지스트리 키
        variables: dict[str, str],
        schema: type[T],         # 구조화 출력 강제
        *,
        max_tokens: int,
        timeout_s: float,
    ) -> T: ...

    async def stream(
        self,
        prompt_id: str,
        variables: dict[str, str],
        *,
        max_tokens: int,
    ) -> AsyncIterator[str]: ...


class VisionClient(Protocol):
    async def analyze(
        self,
        image_url: str,          # 단기 서명 URL
        prompt_id: str,
        schema: type[T],
    ) -> T: ...


# src/shared/queue/ports.py
class JobQueue(Protocol):
    async def enqueue(self, job: "JobEnvelope") -> str: ...
    async def update_progress(self, job_id: str, progress: int) -> None: ...
    async def complete(self, job_id: str, result: BaseModel) -> None: ...
    async def fail(self, job_id: str, code: str, message: str) -> None: ...
```

**기능 모듈이 지켜야 하는 3단 구조 예시**

```python
# src/features/saju/reading/services/saju_reading_service.py
class SajuReadingService:
    def __init__(
        self,
        calculator: ManseryeokCalculator,   # 결정적 모듈
        model: ModelClient,                 # 모델 모듈 포트
        postprocessor: SajuResultPostprocessor,
    ) -> None: ...

    async def run(self, req: SajuReadingRequest) -> SajuReadingResultData:
        pillars = self.calculator.compute(req.birth_date, req.birth_time)   # ① 입력·계산 (모델 미사용)
        draft = await self.model.generate(                                   # ② 추론
            prompt_id="saju-narrate@2",
            variables={"pillars": pillars.as_prompt(), "sex": req.sex},
            schema=SajuNarrationDraft,
            max_tokens=1200,
            timeout_s=25.0,
        )
        return self.postprocessor.finalize(req, pillars, draft)              # ③ 후처리·ID 되붙임
```

**세 줄이 곧 데이터 입력 → 모델 추론 → 결과 후처리의 경계입니다.** ①과 ③은 모델 없이 단위 테스트가 가능하고, ②는 `ModelClient`를 mock으로 갈아끼워 테스트합니다.

### 3-4) 모델 서빙 계약

`model-serving`은 **OpenAI 호환 스키마**만 노출합니다. 프레임워크(vLLM)와 모델을 교체해도 호출부가 바뀌지 않는 표준을 택했습니다.

| 경로 | 용도 | 호출 모듈 |
| --- | --- | --- |
| `POST /v1/chat/completions` | 텍스트 생성 (`stream: true` 지원) | 모든 LLM 에이전트 |
| `POST /v1/chat/completions` + `image_url` | 얼굴 정면 판정·계측 | `face/verification`, `face/analysis` |
| `GET /health`, `GET /metrics` | 헬스체크, 큐 길이·GPU 점유 | 오토스케일러 |

```json
{
  "model": "persona-llm-8b-awq",
  "messages": [{ "role": "system", "content": "..." }],
  "response_format": { "type": "json_schema", "json_schema": { "name": "SajuNarrationDraft", "schema": {} } },
  "max_tokens": 1200,
  "stream": false,
  "metadata": { "runId": "run_01J...", "promptVersion": "saju-narrate@2" }
}
```

**`metadata.runId`가 추적의 축입니다.** 백엔드 `X-Request-Id` → AI `runId` → 서빙 로그가 한 값으로 이어져, 사용자 문의 1건을 세 시스템의 로그에서 동시에 찾을 수 있습니다.

### 3-5) 큐 메시지 포맷

```json
{
  "jobId": "job_face_4001",
  "resourceType": "FACE_ANALYSIS",
  "resourceId": 4001,
  "contractVersion": "1.3.0",
  "idempotencyKey": "be-4001-a1b2",
  "attempt": 1,
  "enqueuedAt": "2026-09-04T16:29:50+09:00",
  "payload": { "analysisId": 4001, "resultId": 4101, "memberId": 15, "profileImageId": 301, "imageKey": "profiles/15/main.jpg", "measurements": {}, "isRetry": false }
}
```

| 필드 | 역할 |
| --- | --- |
| `contractVersion` | 워커가 자신이 아는 계약보다 높은 메시지를 만나면 **소비하지 않고 대기** → 롤링 배포 중 스키마 깨짐 방지 |
| `idempotencyKey` | 같은 키의 메시지가 두 번 들어오면 최초 Job 재사용 |
| `attempt` | 2회 초과 시 DLQ 이동 후 `FAILED` |

### 3-6) 데이터 포맷과 호환성 정책

| 변경 유형 | 버전 | 배포 순서 |
| --- | --- | --- |
| 선택 필드 추가, `Literal` 값 추가 | minor (`1.3.0` → `1.4.0`) | AI 먼저 배포 → 백엔드 나중 (하위 호환) |
| 응답 필드 추가 | minor | AI 먼저. 백엔드는 무시하다가 나중에 사용 |
| 필수 필드 추가, 타입 변경, 필드 삭제 | **major** | 경로에 `v2` 신설 후 병행 운영 → 백엔드 전환 완료 후 `v1` 폐기 |
| 프롬프트 개선(출력 문장만 변경) | 계약 무변경 | AI 단독 배포. `promptVersion`만 상승 |

### 3-7) 오류 계약

AI 서버는 실패를 **분류만** 하고 복구(쿼터 복원·재시도·사용자 문구)는 백엔드가 수행합니다.

| Status | 코드 | 재시도 | 백엔드 동작 |
| --- | --- | --- | --- |
| 400 | `{FUNCTION}_BAD_REQUEST` | ✕ | 경로·본문 ID 불일치 → 백엔드 버그, 알림 |
| 404 | `{RESOURCE}_NOT_FOUND` | ✕ | Job 만료 → 재실행 |
| 409 | `{FUNCTION}_CONFLICT` | ✕ | 이미 진행 중인 작업 반환 |
| 422 | `{FUNCTION}_VALIDATION_ERROR` | ✕ | 입력 재확인. 쿼터 복원 |
| 500 | `{FUNCTION}_INTERNAL_SERVER_ERROR` | ○ | 쿼터 복원 후 재시도 유도 |
| 503 | `{FUNCTION}_MODEL_UNAVAILABLE` | ○ | 서킷 오픈 상태. 백오프 후 재시도 |

**SSE 스트림은 예외입니다.** 헤더 전송 이후에는 상태 코드를 바꿀 수 없으므로 `error` 이벤트로 같은 코드를 전달하고, 백엔드는 그때까지 받은 완성 메시지만 저장한 뒤 세션을 `FAILED`로 마감합니다.

---

## 4. 모듈화 기대 효과와 장점

### 4-1) 개발 측면

| 효과 | 모듈화 전 | 모듈화 후 |
| --- | --- | --- |
| 변경 영향 범위 | 프롬프트 한 줄 수정에도 전체 회귀 테스트 | 해당 `agents/` 파일 + `tests/evaluation` 케이스만 |
| 병렬 작업 | 같은 라우터 파일을 두 명이 수정 → 충돌 | 기능 모듈이 폴더로 갈려 충돌 지점이 `main.py` 등록부 한 줄 |
| 테스트 속도 | 모든 테스트가 모델 mock 필요 | 결정적 모듈은 mock 없이 밀리초 단위 실행 |
| 신규 인원 투입 | 전체 흐름을 알아야 손댈 수 있음 | 담당 기능 모듈 폴더 하나만 이해하면 착수 가능 |
| 계약 안정성 | 백엔드 연동 오류를 통합 시점에 발견 | `tests/contract`가 AI 서버 CI에서 선차단 |

### 4-2) 운영 측면

| 효과 | 근거 |
| --- | --- |
| **장애 격리** | 관상 Job이 밀려도 `ai-worker` 큐만 길어집니다. 연습 대화(`ai-api`)의 p95는 영향을 받지 않습니다. |
| **선택적 스케일** | 저녁 피크에는 `model-serving`만 증설하고, 온보딩 스파이크에는 `ai-api`만 증설합니다. 두 자원의 단가가 다르므로 비용 차이가 큽니다. |
| **GPU 비용 상한** | GPU가 `model-serving` 한 단위에만 있으므로 `max_containers` 한 곳으로 비용 상한을 겁니다. |
| **무중단 모델 교체** | 모델 교체는 `model-serving` 롤링 배포로 끝납니다. `ai-api`는 재기동하지 않으므로 진행 중인 SSE 세션이 끊기지 않습니다. |
| **원인 추적** | `X-Request-Id → runId → 서빙 로그`가 한 값으로 이어져 3개 시스템 로그를 한 번에 조회합니다. |
| **개인정보 정책 증명** | 원문 폐기·마스킹이 `shared/privacy` 한 곳에 있어 감사 대상 코드가 좁습니다. |
| **비용 가시성** | `shared/observability/token_meter`가 기능별 요청당 토큰·비용을 분리 집계해, 어떤 기능이 예산을 쓰는지 즉시 보입니다. |

### 4-3) 정량 목표

| 지표 | 모듈화 전(추정) | 모듈화 후 목표 |
| --- | --- | --- |
| 프롬프트 수정 → 배포 소요 | 전체 빌드·배포 ≈ 12분 | `model-serving` 미포함 배포 ≈ 3분 |
| 관상 Job 폭주 시 연습 대화 p95 | 동반 악화 | **영향 없음** (배포 단위 분리) |
| 단위 테스트 실행 시간 | 모델 mock 포함 ≈ 4분 | 결정적 모듈만 ≈ 20초 |
| GPU 인스턴스 점유 | 라우팅·검증 트래픽까지 GPU 위 | **추론 요청만** |

---

## 5. 서비스 시나리오 부합 근거

모듈 경계가 실제 변경 요구에서 영향 범위를 줄이는지 확인한 사례입니다.

### ① 시뮬레이션 대화 품질 개선 — 가장 잦은 요구

> "가상 소개팅 대화가 너무 딱딱해요. 좀 더 자연스럽게 해주세요."

| 항목 | 내용 |
| --- | --- |
| 변경 파일 | `shared/llm/prompts/versions/simulation_v3.yaml` → `v4` |
| 재배포 | `ai-api`만. `ai-worker`·`model-serving` 무관 |
| 계약 | 무변경 — 백엔드 작업 없음 |
| 캐시 | 캐시 키에 `promptVersion`이 포함되어 **자동 무효화** |
| 검증 | `tests/evaluation/datasets/simulation_cases.jsonl` 회귀만 실행 |

**모듈화 전이라면** 프롬프트 문자열이 라우터 함수 안에 있어 전체 애플리케이션 재배포가 필요했고, 캐시는 수동으로 비워야 했습니다.

### ② 저녁 피크 연습 대화 폭증

> 20~23시에 연습 대화 요청이 평시의 6배.

| 항목 | 내용 |
| --- | --- |
| 스케일 대상 | `model-serving`(GPU) + `ai-api`(CPU) |
| 스케일 제외 | `ai-worker` — 관상·사주는 쿼터로 상한이 걸린 평탄한 부하 |
| 효과 | 필요한 자원만 증설. 워커까지 함께 늘어나 GPU 큐를 나눠 가지는 상황이 발생하지 않음 |

**모듈화 전이라면** 단일 프로세스를 통째로 늘려야 했고, 그 과정에서 Job 처리 컨슈머까지 6배로 늘어 GPU 큐 경합을 스스로 만들었습니다.

### ③ 사용자가 가상 소개팅을 중간에 종료

> 확정 API — "클라이언트가 연결을 종료하면 서버도 진행 중인 LLM 요청을 취소하고 완성된 메시지만 저장한다."

| 항목 | 내용 |
| --- | --- |
| 구현 위치 | `shared/streaming/cancel_scope.py` + `conversation/simulation/services/cancellation_service.py` |
| 파급 | 취소 전파가 공통 모듈에 있어 다른 스트리밍 기능이 추가돼도 같은 코드를 재사용 |
| 비용 효과 | 사용자가 떠난 뒤 GPU가 계속 생성하는 낭비 제거 |

**이 요구는 확정 API에서 새로 들어온 항목입니다.** 스트리밍·취소가 `shared/streaming` 한 곳에 모여 있어 기능 모듈은 취소 스코프를 받아 넘기는 코드만 추가했습니다.

### ④ 만세력 라이브러리 교체

> 특정 연도의 절기 경계 계산이 어긋난다는 제보.

| 항목 | 내용 |
| --- | --- |
| 변경 범위 | `saju/calculation/services/manseryeok_service.py` 1개 파일 |
| 검증 | `tests/unit/.../test_manseryeok_service.py` 골든 케이스 100건 — **모델 호출 0회** |
| 파급 | 해설 프롬프트·API 계약 무변경. LLM 품질 재평가 불필요 |

**계산과 해설을 분리하지 않았다면** 간지 로직 수정이 곧 프롬프트 변경이 되어, 사주 해설 전체를 다시 평가해야 했습니다.

### ⑤ 궁합 채점 책임이 백엔드로 이관 — 이번 API 확정에서 실제 발생

> 확정 API — `/face-compatibility-reports`·`/saju-compatibility-reports`가 `score`와 `detailReport`를 **입력으로 받고** 문장화만 수행하도록 변경.

| 항목 | 내용 |
| --- | --- |
| 삭제된 코드 | 오행 5×5 채점 테이블, 채점 서비스, 채점 전용 엔드포인트 2개 |
| 남은 코드 | `face/compatibility/agents`, `saju/compatibility/agents`(문장화) + `paragraph_validator` |
| 영향받은 다른 모듈 | **없음** — `persona`·`conversation`·`exit_delegation`·`jobs` 무변경 |
| 계약 버전 | major(경로 변경 동반) — `contracts/v1` 갱신 후 백엔드와 동시 전환 |

**이 사례가 모듈 경계의 가장 직접적인 검증입니다.** 도메인 단위로 폴더를 나눠 두었기 때문에, 한 도메인의 책임이 통째로 백엔드로 넘어가는 큰 변경이 **폴더 하나를 지우는 작업**으로 끝났습니다. 채점 로직이 관상 분석·사주 풀이와 한 파일에 섞여 있었다면 두 기능의 회귀 테스트를 모두 다시 돌려야 했습니다.

### ⑥ 관상 재해석 기능 삭제 — 이번 API 확정에서 실제 발생

> 얼굴 계측값 비저장 정책이 확정되어 재해석 엔드포인트 삭제.

| 항목 | 내용 |
| --- | --- |
| 변경 범위 | `face/analysis` 내부의 재해석 경로 + 라우터 1줄 |
| 파급 | 정면 검증(`face/verification`)과 궁합 문장화(`face/compatibility`)는 무변경 |
| 정책 반영 | 원본·계측값 폐기는 `shared/privacy/retention_policy`가 담당하므로 별도 수정 불필요 |

### ⑦ 페르소나 특성 스키마(`personalitySummary`) 키 확정

> 현재 `dict[str, Any]`로 열어 둔 JSON 구조가 확정될 예정.

| 항목 | 내용 |
| --- | --- |
| 변경 범위 | `contracts/v1/persona.py`의 전용 모델 신설 + `persona/summary/postprocessors` |
| 배포 순서 | 응답 필드 추가는 minor → **AI 서버 먼저 배포**, 백엔드는 준비되면 사용 |
| 안전장치 | `tests/contract/test_response_schema_compat.py`가 기존 필드 삭제 여부를 감지 |

### ⑧ 예산 초과 · 모델 제공자 장애

| 상황 | 동작 |
| --- | --- |
| 제공자 장애 | `shared/resilience/circuit_breaker`가 열리고 `fallback_policy`가 보조 프로바이더로 전환. 기능 모듈 코드 무변경 |
| 예산 초과 | 백엔드 기능 플래그로 해당 도메인만 차단. 다른 기능은 정상 동작 |
| GPU 비용 급증 | `model_serving/serving_config.yaml`의 `max_containers`만 조정 |
