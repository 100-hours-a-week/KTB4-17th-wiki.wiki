작성일 : 2026년 09월 10일<br/>
수정일 : 2026년 09월 14일<br/>
작성자 : lena.cho, yuta.jeong

> 계약 정본은 `AI서버_API_스키마_v3.0.md`이며, 이 문서는 **최종 확정 엔드포인트 14개 전체**를 기준으로 합니다. 관상·사주·궁합 4종은 구현이 V2이지만 **용량·SLA·Job 시나리오에 모두 포함**합니다 — 인프라를 V1에 맞춰 잘라 두면 V2에서 배포 단위를 다시 세워야 하기 때문입니다.
> 
> 
> 인프라는 계약 아래쪽에서만 움직이며 **이 설계로 계약이 바뀌는 항목은 없습니다.** 배포 단위 3개(`ai-api` · `ai-worker` · `model-serving`)는 step3 확정본을 그대로 씁니다.
> 

**패턴 분포 — 동기 9 (모델 호출) + 조회 1 · SSE 1 · Job 3.** 모델을 쓰는 엔드포인트 13개 중 **VLM은 2개**(4 · 10), 나머지는 LLM입니다.

### 목차

1. 확장성을 고려한 배포 아키텍처
2. 인프라 기술 및 서비스 명세
3. 모니터링 대상 지표와 수집·시각화
4. 부하 시뮬레이션과 부하 테스트
5. 향후 성장과 안정 운영 기여

---

## 1. 확장성을 고려한 배포 아키텍처

### 1-1) 전체 구조

```mermaid
flowchart TB
    BE["백엔드 서버 (Spring)<br/>(요청 주체 · 쿼터·과금 소유 · Job 폴링)"]

    subgraph EDGE["엣지"]
        GW["API Gateway / ALB<br/>· mTLS · 내부망 토큰<br/>· Rate Limit (user/IP)<br/>· SSE 타임아웃 예외 경로<br/>· 업로드 2MB 상한"]
    end

    subgraph APP["애플리케이션 계층 · CPU · 오토스케일"]
        API1["ai-api #1"]
        API2["ai-api #2"]
        API3["ai-api #N<br/>(HPA: 인플라이트·SSE 연결 수)"]
        W1["ai-worker #1"]
        W2["ai-worker #M<br/>(KEDA: Stream lag)"]
    end

    subgraph GPU["model-serving · GPU · Modal"]
        M1["vLLM LLM #1"]
        M2["vLLM LLM #2..K<br/>(max_containers 상한)"]
        V1["vLLM VLM<br/>(정면 판정 · 관상 계측 · min=0)"]
    end

    subgraph DATA["데이터 계층 · VPC 내부"]
        RQ[("Redis<br/>Streams 큐 · 캐시")]
        PG[("PostgreSQL (AI 전용)<br/>정본 · ai_job · persona<br/>리포트 · pgvector")]
        OS[("Object Storage<br/>읽기 전용 · 서명 URL")]
    end

    subgraph OBS["관측 계층"]
        OTEL["OTel Collector"]
        PROM["Prometheus"]
        GRAF["Grafana + Alertmanager"]
        LOKI["Loki (구조화 로그)"]
        LS["LangSmith (트레이스)"]
    end

    BE -->|"REST 14개 · SSE"| GW
    GW --> API1 & API2 & API3
    API1 -->|"동기 9 · SSE 1"| M1
    API3 -->|"Job 접수 202 × 3종"| RQ
    RQ --> W1 & W2
    W1 -->|"STYLE · FACE · SAJU"| M2
    W1 -->|"관상 계측"| V1
    API2 -->|"정면 판정"| V1
    W2 --> PG
    API1 --> PG
    API1 --> RQ
    V1 -.->|"서명 URL 1회 취득"| OS

    API1 & W1 & M1 & V1 --> OTEL
    OTEL --> PROM & LOKI
    PROM --> GRAF
    API1 -.-> LS
```

### 1-2) 트래픽 분산 — 14개를 3개 경로로 흘린다

| 패턴 | 엔드포인트 | 경로 | 분산 방식 | 주의점 |
| --- | --- | --- | --- | --- |
| A. 동기 JSON (**9 + 조회 1**) | #1 · #3 · #4 · #6 · #7 · #8 · #9 · #12 · #13 · (#14) | GW → `ai-api` → `model-serving` | 라운드로빈 · **최소 인플라이트 우선** | 15초 SLA. GW 타임아웃 20초로 두어 애플리케이션 타임아웃이 먼저 떨어지게 함. **#1 `/build`는 10문답 일괄이라 prefill이 가장 긴 동기 요청** |
| B. SSE 스트림 (**1**) | #5 `/simulation-sessions/.../runs` | GW → `ai-api`(연결 유지) → `model-serving` | 커넥션 단위 고정. 세션 어피니티 불필요 | GW 유휴 타임아웃을 **SSE 경로만 예외**. 배포 시 graceful drain 90초. 발화 단위 전송 |
| C. 비동기 Job (**3**) | #2 `STYLE_EXTRACTION` · #10 `FACE_ANALYSIS` · #11 `SAJU_READING` | `ai-api` 접수(202) → **Redis Streams** → `ai-worker` 컨슈머 그룹 → 백엔드 폴링 #14 | **큐가 곧 로드밸런서.** `XREADGROUP` pull | 컨슈머 그룹 **lag**이 스케일 신호이자 백프레셔. 같은 리소스에 진행 중 Job이 있으면 `409` single-flight |
- SSE는 커넥션을 수십 초 잡고 있으면서 CPU는 거의 쓰지 않습니다. CPU 사용률을 스케일 신호로 쓰면 **연결이 가득 차서 새 요청을 못 받는데도 CPU가 낮아 축소되는** 상황이 생깁니다. 그래서 `ai-api`의 신호는 CPU가 아니라 인플라이트 요청 수와 활성 SSE 연결 수입니다.
- **패턴 C의 3종은 성격이 다릅니다.** 세 종을 같은 Stream·같은 워커 풀에 두되 `resource_type` 라벨로 지표를 분리합니다 — 워커 풀을 나누면 V2 이전에는 관상·사주 컨슈머가 놀기 때문입니다.
- `ai-api`가 파일을 받아 파싱·마스킹·샘플링을 **접수 시점에 동기로** 끝내고, Job 페이로드에는 발화 300건만 넣습니다(원문 비저장 정책 · step6 §3-5). 파싱은 2MB 파일도 CPU 수 초(step3 §3-4)라 202 응답 안에 듭니다.

### 1-3) 오토스케일링 정책

| 배포 단위 | 스케일 신호 | 확장 임계 | 축소 임계 | min / max | 쿨다운 |
| --- | --- | --- | --- | --- | --- |
| `ai-api` | 파드당 인플라이트 요청 + 활성 SSE 연결 | 파드당 `[-]` 초과 (초기값 40) | 파드당 15 미만 5분 지속 | 2 / 20 | 확장 30초 · 축소 5분 |
| `ai-worker` | **Redis Streams 컨슈머 그룹 lag** (KEDA `redis-streams`) | 컨슈머당 미처리 Job `[-]` 초과 (초기값 5) | lag 0 · 3분 지속 | 1 / 10 | 확장 60초 · 축소 5분 |
| `model-serving` (LLM) | `vllm:num_requests_waiting` + `vllm:gpu_cache_usage_perc` | 대기 `[-]` 초과(초기값 8) **또는** KV 캐시 85% 초과 | 대기 0 · 이용률 30% 미만 10분 | **1 / 8** | 확장 즉시 · 축소 10분 |
| `model-serving` (VLM) | 동일 | 대기 4 초과 | 동일 | **0 / 3** | 축소 15분 |

### 1-4) 콜드 스타트 대응

| 대응 | 내용 | 효과 |
| --- | --- | --- |
| `min_containers=1` (LLM) | 상시 워밍 1대 | 첫 요청이 콜드 스타트를 맞지 않음 |
| `buffer_containers` | 요청이 붙기 시작하면 1대 선제 기동 | 확장이 대기보다 먼저 일어남 |
| 가중치 볼륨 마운트 | 이미지 풀에서 가중치 제외 | 기동 시간 `[-]`초 단축 |
| `startup` 프로브 | 로딩 완료 전 트래픽 차단 | 첫 요청 타임아웃 방지 |
| 온보딩 사전 예열 | 백엔드 가입 이벤트 → VLM 예열 호출 | 사진 6장 스파이크 대비. #4가 15초 SLA를 지키는 실질 장치 |

### 1-5) 폭주 방지 통제

| 구분 | 문제 | 방지책 | 배치 계층 · 구현 위치 | 초기 설정값 | 위반 시 응답 | 관측 지표 |
| --- | --- | --- | --- | --- | --- | --- |
| **사용자 요청** | 순간 트래픽 폭증 | Rate Limit, User/IP Quota | **게이트웨이** | user 60 req/min · IP 300 req/min · 업로드 2MB | `429` · `413` | `gateway_ratelimit_dropped_total` |
| **Agent** | 한 요청이 여러 LLM 호출로 증폭 | Max Agent Steps, Call Limit | `ai-api` · `shared/llm/routing` | 연습·정리 **턴당 ≤ 2**(생성 + 재생성 1) · SSE 발화 ≤ 16 · `/build` 1 · 관상 Job VLM 1 + LLM 1 | 조기 종료 · 안전 템플릿 | `llm_calls_per_request` |
| **L2 재생성** | 출력 검사 실패 → 재생성으로 호출 2배 | **재생성 1회 상한** → 실패 시 안전 템플릿 | `ai-api` · L2 검사기 | 1회 | `moderation.action: TEMPLATED` | `moderation_events_total{action="REGENERATED"}` |
| **토큰** | 긴 입출력으로 GPU 장시간 점유 | Input/Output/Total Token Budget · **입력 축소** | `ai-api` · `budget_guard` + vLLM `max_model_len` | `/build` in `[-]` · 말투는 **파일 전체가 아니라 샘플 300발화만** · out 1,024 | `413` / 절단 | `ai_tokens_total{feature,dir}` |
| **동시 요청** | 너무 많은 Agent 동시 실행 | Queue, Concurrency Limit, Backpressure | `ai-api` · `concurrency_limiter` | 파드당 동시 LLM 호출 `[-]` (초기 32) | 대기 → 타임아웃 `503` | `inflight_requests`, `limiter_wait_seconds` |
| **vLLM** | 요청 대기 증가, VRAM/OOM | Sequence·Batch Token·Queue Limit | **`model-serving`** · `serving_config.yaml` | `max_num_seqs=[-]` · `max_num_batched_tokens=[-]` | 큐잉 후 거절 | `vllm:num_requests_waiting`, `vllm:gpu_cache_usage_perc` |
| **Modal** | 트래픽에 따라 GPU 계속 증설 | **`max_containers` 설정** | **`model-serving`** · Modal 데코레이터 | **LLM `max_containers=8` · VLM 3** | 상한 도달 시 큐잉 → 폴백 | `modal_container_count`, `gpu_container_hours` |
| **실패 요청** | 무한 Retry로 트래픽 증폭 | Retry 횟수 제한 | `shared/resilience/retry_policy` | **최대 2회** 지수 백오프 + 지터 · Job 재시도 2회 후 DLQ | 소진 시 `503` / `FAILED` | `llm_retry_total{attempt}`, `job_dlq_total` |
| **외부 Tool/API** | 장애 API가 Agent 전체를 묶음 | Timeout, Circuit Breaker | `shared/resilience` | 타임아웃 `[-]`초 · 실패율 50%/30초 시 오픈 | 폴백 사다리 | `circuit_state{provider}`, `fallback_total{step}` |
| **사용자 중단** | 취소했는데 GPU 계속 생성 | Client → Agent → vLLM Cancellation | `shared/streaming/cancel_scope` | 연결 종료 감지 즉시 abort | 완성분만 저장 | `cancelled_requests_total`, `wasted_gpu_seconds` |
| **반복 요청** | 같은 입력을 계속 LLM 처리 | 리포트는 **DB 정본 GET**, 사주 간지·관상 해설은 캐시 | `ai-api` · PostgreSQL · Redis | 캐시 키에 `promptVersion`·`modelId` | 중복 POST → 기존 행 | `cache_hit_ratio`, `report_regeneration_rate` |
| **리포트 재진입** | 캐시 미스로 다른 문장 재생성 | 생성 POST / 조회 GET 분리 + unique·멱등 | `features/*/compatibility` · PG unique | `(user, target, type)` unique | 중복 POST → 기존 행 반환 | `duplicate_generate_total` |
| **Job 중복** | 같은 리소스에 Job 중복 접수 | **single-flight** | `features/jobs` · `ai_job` unique | `(resource_id, resource_type, RUNNING)` | `409` | `duplicate_job_total` |
| **모델 비용** | 모든 요청을 큰 모델로 | Model Routing, 경량 모델 | `shared/llm/routing` | 판정·추출·요약은 light tier, 대화·해설은 기본 | — | `ai_cost_usd_total{model,feature}` |
| **모델 연산량** | 모델이 크고 느림 | 양자화·경량화·프리픽스 캐싱 | `model-serving` 태그 · 프롬프트 블록 순서 고정 | 양자화 `[-]` (step2 측정 후) | — | `vllm:time_per_output_token_seconds`, 프리픽스 캐시 적중률 |
| **운영** | 비용 증가를 늦게 발견 | RPS·Token·Queue·GPU·Container·Cost/request 모니터링 | **관측 계층** (3장) | 알림 규칙 11종 | Slack 경보 | 3-4절 |

```mermaid
flowchart LR
    A["① 게이트웨이<br/>Rate Limit·Quota·2MB"] --> B["② ai-api<br/>L0 입력검사·Step·Token·Concurrency"]
    B --> C["③ 큐·백프레셔<br/>Job 3종은 여기서 흡수"]
    C --> D["④ model-serving<br/>Seq·Batch·Queue Limit"]
    D --> E["⑤ Modal<br/>max_containers"]
    E --> F["⑥ 폴백·취소·L2<br/>Circuit·Cancel·재생성 1회"]
```

**앞 단계가 뒤 단계의 부하를 줄이는 순서**입니다. 게이트웨이에서 거른 요청은 토큰 예산을 소비하지 않고, L0에서 차단된 입력은 **모델을 호출하지 않으며**, `max_containers`에 걸린 요청은 비용을 만들지 않습니다. `max_containers`를 마지막에 둔 이유는 **앞 단계가 전부 실패해도 비용이 유한하기 때문**입니다. 이 값은 성능 장치가 아니라 **회계 장치**입니다.

---

## 2. 인프라 기술 및 서비스 명세

### 2-1) 컨테이너 이미지 3종

`ai-api`와 `ai-worker`는 **같은 코드베이스·같은 이미지**를 쓰고 엔트리포인트만 다릅니다. `model-serving`만 베이스 이미지가 다릅니다.

| 이미지 | 베이스 | 엔트리포인트 | 크기 목표 | 자원 |
| --- | --- | --- | --- | --- |
| `ai-app:{git-sha}` | `python:3.12-slim` | `uvicorn main:app` (api) / `python -m worker` (worker) | 500MB 이하 | CPU |
| `model-serving:{model-id}-{quant}` | `nvidia/cuda:*-runtime` + vLLM | `vllm serve` (OpenAI 호환) | `[-]` (가중치 제외) | **GPU** |
| `ai-migrate:{git-sha}` | `ai-app`과 동일 | `alembic upgrade head` | 동일 | CPU · 1회성 |

### 2-2) 계층별 명세

| 계층 | 기술 | 사양(초기값) | 선정 근거 |
| --- | --- | --- | --- |
| 컨테이너 | Docker (멀티스테이지 · 비루트) | 이미지 3종 | 로컬·CI·운영이 같은 실행 단위 |
| 오케스트레이션 (CPU) | Kubernetes (관리형 EKS/GKE) 또는 ECS | `ai-api` 2 vCPU / 4GB × 2~20
`ai-worker` 2 vCPU / 4GB × 1~10 | HPA·KEDA·롤링·graceful drain 표준 제공 |
| 오케스트레이션 (GPU) | **Modal** (서버리스 GPU) | LLM GPU `[-]` × `max_containers=8` · VLM × 3 | 평시 1대·피크 3대 **간헐 부하**에 시간 과금이 유리 |
| 모델 서빙 | vLLM (OpenAI 호환) | 연속 배치 · 프리픽스 캐싱 · `max_num_seqs` `[-]` | step6 확정. 프레임워크 교체가 호출부에 영향 없음 |
| 게이트웨이 | API Gateway / ALB | Rate Limit · mTLS · SSE 예외 경로 · 업로드 2MB | GPU까지 가는 요청 수를 **가장 앞에서** 제한 |
| 큐 · 캐시 | **관리형 Redis 7** · **VPC 프라이빗 서브넷** | 2GB 단일 노드 · AOF · TLS · AUTH | Streams 큐 3종 + 사주·관상·검색 캐시. **공개 엔드포인트 없음.** 배치 근거 2-4절 |
| 정본 저장소 | **관리형 PostgreSQL (AI 전용)** + `pgvector` · 프라이빗 서브넷 | `[-]` vCPU · 읽기 복제 0 → 1(10x) · 자동 백업 · PITR | `ai_job` · `persona` · 리포트 3종 · `knowledge_chunk` 정본. 백엔드 MySQL은 조회하지 않음 |
| 객체 저장소 | S3/GCS 호환 | 읽기 전용 · 단기 서명 URL | 사진 원본 1회 취득 (#4 · #10) |
| 관측 | OTel Collector · Prometheus · Grafana · Loki · Alertmanager | 메트릭 15일 / 로그 7일 | 3장 |
| 트레이스 | LangSmith | 프롬프트·토큰·단계별 소요 | step2에서 사용 중 |
| 부하 테스트 | k6 (HTTP) + Locust (SSE·Job) | 4-3절 | Locust는 SSE 유지·폴링 시나리오 기술에 유리 |

### 2-3) 데이터 계층 배치 — Redis·PostgreSQL은 어디서 도는가

```mermaid
flowchart LR
    subgraph VPC["클라우드 VPC (우리 계정)"]
        direction TB
        subgraph PUB["퍼블릭 서브넷"]
            GW["API Gateway / ALB"]
        end
        subgraph PRIV["프라이빗 서브넷 · 인터넷 인바운드 없음"]
            API["ai-api 파드"]
            WK["ai-worker 파드"]
            RDS[("관리형 Redis<br/>Streams 큐 · 캐시")]
            PGS[("관리형 PostgreSQL<br/>ai_job · persona · 리포트 · pgvector")]
        end
    end
    subgraph EXT["VPC 밖"]
        MODAL["Modal · model-serving<br/>vLLM LLM · VLM"]
        OSS[("Object Storage<br/>서명 URL")]
        API3P["상용 API 폴백"]
    end

    GW --> API
    API <--> RDS
    WK <--> RDS
    API --> PGS
    WK --> PGS
    API -->|"HTTPS 아웃바운드<br/>추론 요청만"| MODAL
    WK -->|"HTTPS 아웃바운드"| MODAL
    MODAL -.->|"서명 URL 취득"| OSS
    API -->|"NAT 경유"| API3P
```

| 요소 | 배치 | 접근 주체 | 인터넷 노출 | 근거 |
| --- | --- | --- | --- | --- |
| **Redis** | 관리형 · **앱과 같은 VPC 프라이빗 서브넷** | `ai-api` · `ai-worker` **만** | **없음** (보안그룹 + AUTH + TLS) | 큐·캐시는 애플리케이션 전용. GPU 쪽에서 쓸 일 없음 |
| **PostgreSQL** | 관리형 · 같은 프라이빗 서브넷 | `ai-api` · `ai-worker` **만** | **없음** | 정본. 백엔드도 직접 붙지 않음(REST로만) |
| `model-serving` | **Modal (VPC 밖)** | VPC에서 **아웃바운드 HTTPS만** | 토큰 보호 엔드포인트 | 추론만 하는 무상태 서비스 |
| Object Storage | 리전 버킷 | `model-serving`이 서명 URL로 1회 취득 | 서명 URL만 | 읽기 전용 |

---

## 3. 모니터링 대상 지표와 수집·시각화

### 3-1) 수집 파이프라인

```mermaid
flowchart LR
    subgraph SRC["수집원"]
        A1["ai-api / ai-worker<br/>prometheus-fastapi-instrumentator"]
        A2["model-serving<br/>vLLM /metrics"]
        A3["Redis / PostgreSQL<br/>exporter"]
        A4["게이트웨이 액세스 로그"]
    end
    A1 & A3 & A4 --> OT["OTel Collector"]
    A2 -->|"Modal은 스크레이프 불가<br/>OTLP push"| OT
    OT --> P["Prometheus<br/>(15일)"]
    OT --> L["Loki<br/>(7일)"]
    A1 -.->|"프롬프트·토큰·단계"| LS["LangSmith"]
    P --> G["Grafana 대시보드 4종"]
    P --> AM["Alertmanager → Slack"]
```

### 3-2) 지표 카탈로그

#### ① 서비스 SLA 지표 — 사용자가 체감하는 것

| 지표 | 출처 | 라벨 | 임계(SLO) | 왜 보는가 |
| --- | --- | --- | --- | --- |
| 동기 요청 p95 / **p99** | `ai-api` | `endpoint` (9개) | p95 **15초** | 15초 초과가 곧 `MODEL_TIMEOUT` 화면 고착 — **평균이 아니라 꼬리가 이탈을 만듦.** #1 `/build`와 #4 정면 판정(VLM 콜드 스타트)은 별도 감시 |
| **SSE 첫 `message` p95 / p99** | `ai-api` + vLLM | — | **5초** | 첫 발화가 늦으면 "멈췄다"고 인식. 가상 소개팅의 지배 지표 |
| Job 완료 시간 p95 | `ai-worker` | `resource_type` (`STYLE_EXTRACTION` · `FACE_ANALYSIS` · `SAJU_READING`) | 관상·사주 **20~40초** · 말투 1~3분 | 진행률만 돌고 결과가 안 오는 상황 감지. 3종의 시간 척도가 달라 **라벨 분리 필수** |
| 리포트 재조회 p95 | `ai-api` · 백엔드 | `report_type` | 수백 ms | **이 경로에 LLM이 있으면 설계 오류** |
| 오류율 (5xx / 전체) | `ai-api` | `status`, `error_code` | < **1%** | 에러 버짓 |
| SSE 조기 종료율 | `ai-api` | — | `[-]` | 사용자 중단 / 서버 장애 구분 |

#### ② 모델·GPU 지표 — 용량이 부족한가

| 지표 | 출처 | 임계 | 왜 보는가 |
| --- | --- | --- | --- |
| `vllm:num_requests_waiting` | vLLM (LLM · VLM 별도) | > 8, 5분 | **오토스케일 신호이자 포화 신호** |
| `vllm:num_requests_running` | vLLM | — | 실제 동시 처리 수 |
| `vllm:gpu_cache_usage_perc` | vLLM | > 85% | KV 캐시 포화 → 선점 → 지연 급등 |
| **프리픽스 캐시 적중률** | vLLM | `[-]` | 시스템 프롬프트 블록 고정이 실제로 적중하는지. 페르소나 문서가 매 턴 재전송되므로 적중률이 곧 prefill 절감 |
| `vllm:time_to_first_token_seconds` | vLLM | p99 < 5초 | prefill 병목 (#1 `/build` · #2 말투 300발화 · RAG 근거 1,500토큰) |
| `vllm:time_per_output_token_seconds` | vLLM | `[-]` | decode 병목. 양자화 효과 검증 |
| GPU 이용률 · VRAM | Modal | VRAM > 90% | **스케일 신호로는 쓰지 않고** OOM 예측에만 |
| 콜드 스타트 시간 · 컨테이너 수 | Modal (LLM · VLM 별도) | `max_containers` 도달 시 경보 | `min_containers` 근거 · VLM `min=0`이 #4 SLA를 깨는지 |

#### ③ 큐·워커·안전 지표

| 지표 | 출처 | 임계 | 왜 보는가 |
| --- | --- | --- | --- |
| **Stream 컨슈머 그룹 lag** | Redis (`XINFO GROUPS`) | > 100, 5분 | `ai-worker` 스케일 신호 + 백프레셔 |
| Job 큐 대기 시간 p95 | `ai-worker` · `resource_type` | `[-]` | lag보다 사용자 체감에 가까움. 말투 Job이 관상·사주를 막는지 |
| **`XPENDING` 잔류** | Redis | 10분 이상 | 컨슈머가 죽어 claim되지 않은 Job → `XAUTOCLAIM` |
| Redis 메모리 · evicted keys | exporter | 80% · **evicted > 0** | `volatile-lru` 전제(2-4절) 위반 감시 |
| `ai_job` 상태 분포 · `409` 비율 · DLQ | PostgreSQL · `ai-api` | `FAILED` 급증 | **정본이 DB이므로 여기가 진실.** `409`는 single-flight 동작 확인 |
| **`moderation_events_total`** | `ai-api` | `layer`, `category`, `action` | **L0 차단율**(모델 미호출 비율) · **L2 재생성률**(호출 증폭) · `TEMPLATED` 비율(품질 저하 체감) |
| 카카오톡 파싱 실패율 · 발화 부족(`422`) | `ai-api` | `[-]` | 말투 Job이 접수 단계에서 걸러지는 비율. 파서 회귀 감지 |

#### ④ 비용 지표

| 지표 | 계산 | 임계 | 왜 보는가 |
| --- | --- | --- | --- |
| **요청당 비용** | `ai_cost_usd_total / requests_total` | 기능별 `[-]` | AI 비용이 **전액 서비스 부담**. 단가가 오르면 즉시 보여야 함 |
| 기능별 일·월 토큰 | `token_meter` | 예산 80% 경고 | step6 `budget_guard` 입력 |
| GPU 컨테이너-시간 | Modal (LLM · VLM 별도) | 일 예산 `[-]` | 시간 과금이라 이 값이 곧 비용 |
| 폴백 호출 비율 | `meta.provider` | > 10% | 상용 API 비중이 늘면 비용 구조가 바뀜 |
| **재생성 비용 비율** | `REGENERATED` 호출 토큰 / 전체 | `[-]` | L2 재생성이 비용의 몇 %인지 |
| 캐시 적중률 | Redis | `[-]` | 사주·관상·검색 캐시가 호출을 실제로 줄이는지 (step2 §3-1 원칙 1) |
| 낭비 GPU 시간 | 취소 요청의 생성 시간 합 | `[-]` | 취소 전파 동작 증명 |

### 3-3) Grafana 대시보드 4종

| # | 대시보드 | 주 사용자 | 패널 구성 |
| --- | --- | --- | --- |
| 1 | **서비스 SLA** | 전체 팀 · 상시 표출 | 엔드포인트 14개별 p50/p95/p99 · SSE 첫 `message` · 오류율 · 에러 버짓 · RPS · SLA 위반 건수 |
| 2 | **모델 서빙** | AI 파트 | LLM/VLM 각각 — vLLM 대기/실행 · KV 캐시 · **프리픽스 캐시 적중률** · TTFT/TPOT · 컨테이너 수 vs `max_containers` · 콜드 스타트 · 모델 태그별 비교 |
| 3 | **큐 · Job · 안전** | AI 파트 | 컨슈머 그룹 lag · `XPENDING` · Redis 메모리·eviction · **`resource_type` 3종별** 상태 분포·완료 시간 · DLQ · `moderation_event` 추이 · 재생성률 · 파싱 실패율 |
| 4 | **비용** | 팀 리드 | 요청당 비용 · 기능별 토큰·비용 스택 · GPU 컨테이너-시간(LLM/VLM) · 예산 게이지 · 폴백 비율 · 재생성 비용 비율 · 캐시 적중률 |

**공통 변수** `feature`, `endpoint`, `model_id`, `prompt_version`, `resource_type`. 프롬프트 버전을 올린 직후 지연·비용·재생성률이 어떻게 변했는지 **버전 단위로 비교**하기 위해서입니다.

### 3-4) 로깅 규격

```json
{
  "ts": "2026-09-14T20:14:02.113Z",
  "level": "INFO",
  "request_id": "req_01H...",     // 게이트웨이 X-Request-Id
  "run_id": "run_01H...",         // meta.runId — LangSmith 트레이스 키
  "job_id": "job_01H...",         // Job 3종만
  "resource_type": "SAJU_READING",
  "feature": "saju",
  "endpoint": "POST /saju-readings",
  "model_id": "...", "prompt_version": "saju-narrate@2",
  "input_tokens": 812, "output_tokens": 143, "prefix_cache_hit": true,
  "latency_ms": 2740, "provider": "self", "cached": false, "degraded": false,
  "moderation": { "flagged": false },      // 카테고리·액션만. 원문·matched 텍스트 없음
  "status": 200
}
```

| 규칙 | 내용 |
| --- | --- |
| 상관 키 | `request_id → run_id → 서빙 로그`가 한 값으로 이어짐 |
| **PII 금지** | 카카오톡 원문·실명·연락처·이미지 URL·계측값·생년월일시는 **로그에 남기지 않음.** `shared/privacy`가 마스킹 후 통계(`maskedEntities`)만 기록. `moderation_event`도 규칙 ID만 |
| 샘플링 | INFO 10%, **ERROR·SLA 위반·폴백·취소·L0 차단은 100%** |
| 보존 | 7일(Loki) · 감사 로그 30일 |

---

## 4. 부하 시뮬레이션과 부하 테스트

### 4-1) 트래픽 모델

MAU가 미확정 → **가정값을 명시한 파라미터 모델**로 산출

| 파라미터 | 가정값 | 근거 |
| --- | --- | --- |
| MAU | 10,000 | **가정** (확정 필요) |
| DAU / MAU | 20% → DAU **2,000** | 데이팅 서비스 일반 수준 |
| 쿼터 소진율 (대화형) | 10% | 1인 월 상한 29,200건(step6)은 100% 소진 가정이라 실제와 차이 큼 |
| 쿼터 소진율 (관상·사주) | 30% | 1일 1회라 소진율이 상대적으로 높음 |
| L2 재생성률 | 5% | **가정** — `moderation_event` 집계 후 확정 |
| 저녁 피크 집중도 | 20~23시에 **40%** | step2 §1-3 "저녁 지속형 피크" |
| 순간 스파이크 계수 | 피크 평균의 **1.5배** | 턴 간 간격이 짧아 버스트 |

**DAU 1인당 일 모델 호출**

| # | 기능 | 상한 | 소진율 적용 | LLM | VLM |
| --- | --- | --- | --- | --- | --- |
| 7 | 연습 대화 | 30세션 × 20턴 | 3세션 | 60 |  |
|  | └ L2 재생성 | — | 5% | 3 |  |
| 5 | 가상 소개팅 | 20대화 × 8라운드 × 2발화 | 2대화 | 32 |  |
| 6 | 시뮬 리포트 | 대화당 1회 | 2 | 2 |  |
| 3 | 특성 추출 | 세션 종료 시 1회 | 3세션 | 3 |  |
| 10 | 관상 분석 | 1일 1회 | 0.3 | 0.3 | 0.3 |
| 11 | 사주 풀이 | 1일 1회 | 0.3 (만세력 0) | 0.3 |  |
| 12·13 | 궁합 리포트 | 매칭 발생 시 | 1건 가정 | 1 |  |
| 8·9 | 정리 위임 | 드묾 | — | 0.2 |  |
| 2 | 말투 추출 Job | 생애 3회 (카카오톡 업로드) | — | 0.05 |  |
|  | **합계** |  |  | **≈ 102** | **0.3** |

**온보딩(신규 가입 1인)** — #1 `/build` 1회(10문답 일괄) + #4 사진 검증 6장(VLM) + #2 말투 Job(카카오톡 업로드 시) = LLM 2 · VLM 6.

**→ 일 LLM 호출 ≈ 2,000 × 102 = 203,700건 · VLM 600건 + 온보딩분**

| 구간 | 산출 | RPS |
| --- | --- | --- |
| 비피크 (21시간, 60%) | 122,220 / 75,600초 | **1.6** |
| 저녁 피크 평균 (3시간, 40%) | 81,480 / 10,800초 | **7.5** |
| 순간 스파이크 | 7.5 × 1.5 | **11.3** |
| 여유 설계 기준 | 11.3 × 1.5 | **17.0** |

### 4-2) 큐잉 시뮬레이션

컨테이너 1대를 서버로 보는 M/M/c 모형. 컨테이너당 동시 슬롯 16 · 요청당 평균 처리 3초(가정)에서 **컨테이너 처리량 μ = 5.33 req/s**.

| 부하 | 컨테이너 | 이용률 ρ | 대기 확률 | 평균 대기 | **p95 대기** | p95 총 응답 |
| --- | --- | --- | --- | --- | --- | --- |
| 비피크 1.6 RPS | **1** | 0.30 | 0.300 | 80ms | 480ms | 3.48초 |
|  | 2 | 0.15 | 0.039 | 4ms | 0 | 3.00초 |
| 피크 평균 7.5 RPS | 2 | 0.70 | 0.581 | 183ms | 774ms | 3.77초 |
|  | **3** | 0.47 | 0.204 | 24ms | 166ms | 3.17초 |
| 순간 스파이크 11.3 RPS | 3 | 0.71 | 0.502 | 107ms | 491ms | 3.49초 |
|  | **4** | 0.53 | 0.204 | 20ms | 140ms | 3.14초 |
| 여유 17.0 RPS | 4 | 0.80 | 0.591 | 136ms | 570ms | 3.57초 |
|  | **5** | 0.64 | 0.285 | 29ms | 180ms | 3.18초 |
|  | 6 | 0.53 | 0.125 | 8ms | 61ms | 3.06초 |

### 4-3) 부하 테스트 시나리오

| # | 시나리오 | 도구 | 부하 프로파일 | 합격 기준 |
| --- | --- | --- | --- | --- |
| S1 | **베이스라인** | k6 | 동시성 1 → 14개 엔드포인트 각각 | 기능별 p50/p95 기록 (step2 §1-6 표 채우기). **#1 `/build` 10문답 일괄이 15초 안에 드는지 첫 확인** |
| S2 | **저녁 피크 지속** | Locust | 7.5 RPS · 30분 (연습 65% + 시뮬 SSE 30% + 리포트·특성 5%) | 동기 p95 < 15초 · SSE 첫 `message` p95 < 5초 · 오류율 < 1% · 컨테이너 ≤ 3 |
| S3 | **순간 스파이크** | k6 | 1.6 → 17.0 RPS 60초 램프업 | **스케일 반응 시간** · 램프 구간 오류율 < 2% · 콜드 스타트 영향 |
| S4 | **온보딩 스파이크** | Locust | 1시간 1,000명 가입 = `/build` 0.3 RPS + **VLM 1.7 RPS** + 말투 Job 1,000건(2MB 파일) | **VLM `min=0` 콜드 스타트가 #4의 15초 SLA 안에 드는지** · `ai-api` HPA · 파싱 CPU 부하 · 말투 Job 소화 시간 |
| S5 | **Job 폭주 격리** | Locust | `SAJU_READING` 500 + `FACE_ANALYSIS` 300 + `STYLE_EXTRACTION` 200 동시 접수 | lag 상승 → KEDA 증설 → **연습 대화 p95 무영향**(step3 §7-3 주장 검증) · `resource_type`별 완료 시간 · 말투 Job이 관상·사주를 막지 않는지 · `409` single-flight |
| S6 | **한계 탐색** | k6 | p95가 SLA를 넘을 때까지 증가 | **최대 처리 RPS** · `max_containers` 도달 시 폴백 동작 |
| S7 | **장애 주입** | 수동 | `model-serving` 1대 강제 종료 · 상용 API 429 · **Redis 재기동** | 서킷 → 폴백 전환 시간 · **재기동 후 큐 재구성 배치가 `PENDING` Job 3종을 회수하는지** · 비전은 폴백 없이 사전 생성본으로 가는지 |

### 4-4) 실측 기록 템플릿

| 시나리오 | RPS | 동기 p95 | SSE 첫 `message` p95 | 오류율 | LLM 컨테이너(peak) | VLM 컨테이너 | GPU 이용률 | KV 캐시 | 프리픽스 적중 | 요청당 비용 | 판정 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | 1 | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` |
| S2 | 7.5 | `[-]` | `[-]` | `[-]` | `[-]` | — | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` |
| S3 | 1.6→17.0 | `[-]` | `[-]` | `[-]` | `[-]` | — | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` |
| S4 | 온보딩 | `[-]` | — | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` |
| S5 | Job 1,000 | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` |
| S6 | 한계 | `[-]` | `[-]` | `[-]` | `[-]` | — | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` |
| S7 | 장애 | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` | `[-]` |

---

## 5. 향후 성장과 안정 운영 기여

### 5-1) 사용자 100배 시나리오

| 규모 | DAU | 피크 스파이크 RPS | 이론 최소 대수 | **운영 기준(ρ≤0.7)** | `max_containers` | 병목이 옮겨가는 지점 |
| --- | --- | --- | --- | --- | --- | --- |
| 현재 1x | 2,000 | 11.3 | 4 (ρ0.53) | **4** | 8 | 없음 — 지연은 처리 시간이 지배 |
| **10x** | 20,000 | 113 | 24 (ρ0.88) | **31** | 40 | **PostgreSQL** — 대화 이력·리포트 행 누적 → 읽기 복제 1 + 파티셔닝
**Redis** → 복제본 1 + failover, 큐·캐시 분리 |
| **100x** | 200,000 | 1,130 | 215 (ρ0.99) | **303** | `[-]` | **GPU 비용이 지배** → 양자화·경량 모델 라우팅·상용 API 하이브리드 비중 재산정
Modal 시간 과금 → 예약형 GPU 재검토(2-3절) |

**규모가 커질수록 이용률을 높게 가져갈 수 있지만**(1x는 ρ0.53이어야 p95 대기 140ms, 100x는 ρ0.99에서도 163ms) **운영 기준은 ρ 0.7로 고정**합니다. 이론값은 오토스케일 반응 지연과 콜드 스타트를 0으로 가정한 값입니다.

**100배 시점의 결론은 "303대로 늘린다"가 아닙니다.** GPU 비용이 지배하는 순간 답은 **요청당 연산량 축소**로 넘어갑니다. 프롬프트 블록 순서 고정(프리픽스 캐싱)이 이 전환의 첫 단계이고, 3-2절 ④의 요청당 비용 지표가 전환 시점을 알려줍니다.

**V2 관상·사주·궁합이 켜질 때** — Job은 이미 있는 Stream·워커 풀에 `resource_type` 2종이 추가될 뿐이고, 관상 계측 VLM은 `min=0` 풀에 그대로 얹힙니다. 지식 검색 캐시는 Redis 2GB 산정에 이미 들어 있습니다(2-4절). **배포 단위·스케일 신호·Redis 배치 어느 것도 바뀌지 않습니다** — 14개 전체를 기준으로 설계한 이유입니다.

### 5-2) 구조가 성장을 흡수하는 방식

| 성장 상황 | 대응 | 무엇을 안 건드리는가 |
| --- | --- | --- |
| 저녁 피크 6배 | `model-serving` + `ai-api`만 증설 | `ai-worker` 무관 (관상·사주는 쿼터로 상한이 걸린 평탄 부하) |
| 온보딩 캠페인 | `ai-api` + VLM 증설 + 사전 예열, 말투 Job은 큐가 흡수 | LLM 서빙은 `/build` 1콜뿐이라 영향 작음 |
| 관상·사주·말투 Job 폭주 | KEDA가 `ai-worker`만 증설 | **연습 대화 p95 무영향** (S5) |
| 모델 교체·양자화 | `model-serving` 태그 전환 | `ai-api` 재기동 없음 → **진행 중 SSE 유지** |
| 프롬프트 개선 | `ai-api` 롤링 (≈3분) | GPU 재기동 없음 |
| 만세력·카카오톡 파서 교체 | `ai-app` 롤링 · 결정적 모듈 골든 테스트 | 모델·GPU·프롬프트 무관 (step3 ④) |
| L2 오탐 급증 | 사전·정규식 갱신 → `ai-api` 롤링 | 모델·GPU 무관 |
| GPU 비용 급증 | `serving_config.yaml`의 `max_containers` 1줄 | 코드·계약 무변경 |
| V2 관상·사주 도입 | `JobResourceType` 값 활성 + 워커 핸들러 | 인프라 무변경 |

### 5-3) 단일 장애점과 대응

| 요소 | 위험 | 대응 | 잔존 위험 |
| --- | --- | --- | --- |
| `model-serving` (LLM) | 대화형 전 기능 정지 | 다중 컨테이너 + 서킷 → **상용 API 폴백**(step6 2단) | 폴백 품질 차이 → `meta.provider` 분리 집계 |
| `model-serving` (VLM) | 사진 검증·관상 정지 → **온보딩 차단** | 상용 폴백 불가(얼굴 외부 전송 금지) → 컨테이너 다중화(max 3) + 관상은 **사전 생성본**(step6 4단) + 쿼터 복원 | **가용성 단일 지점.** 정면 판정은 사전 생성본이 없어 검증 보류 후 재시도 |
| PostgreSQL | 정본·리포트·대화 이력 소실 | 자동 백업 · PITR · 10x 시 읽기 복제 | 단일 AZ 장애 시 복구 시간 `[-]` |
| Redis | 큐 유실 → Job 3종 증발 | **VPC 내부 관리형 + AOF `everysec`** · 기동 시 `ai_job` 정본으로 **큐 재구성** | **복제본 0** — 노드 장애 시 복구까지 Job 접수 중단. 대화형 9개는 정상 |
| 게이트웨이 | 전면 차단 | 관리형 다중 AZ | — |
| Modal 사업자 장애 | GPU 전면 정지 | 상용 API 폴백으로 텍스트 흡수 | 비전 2종 중단 감수 |

### 5-4) 이 설계가 기여하는 것

- **사용자 100배(DAU 20만)까지 아키텍처 변경 없이 대응 가능합니다.** 늘어나는 것은 `max_containers` 값과 DB 읽기 복제뿐이고, 코드·API 계약·모듈 경계는 그대로입니다. V2 기능 4종이 켜져도 마찬가지입니다 — 14개 전체를 기준으로 설계했기 때문입니다.
- **비용이 트래픽에 비례하되 상한이 있습니다.** 평시 1대·피크 3대 오토스케일은 상시 3대 고정 대비 **월 GPU 컨테이너-시간 2,160 → 900시간(약 58% 절감)**이며, VLM `min=0`으로 비전 GPU의 유휴 비용은 0입니다. `max_containers`가 이상 트래픽의 비용 상한을 고정합니다.
- **장애가 기능 단위로 갇힙니다.** Job 폭주는 큐에, 모델 장애는 폴백 사다리에, 비전 장애는 온보딩·관상에, 예산 초과는 기능 플래그에 갇혀 서비스 전체 중단이 되지 않습니다.
- **호출 증폭이 관측됩니다.** L2 재생성 1회 상한은 호출을 최대 2배로 만듭니다. 재생성률 지표와 알림 #11이 이 증폭을 비용 청구서보다 먼저 드러냅니다.
- **모니터링이 다음 최적화의 입력이 됩니다.** step2 베이스라인이 `[-]`로 비어 있는데 S1~S6이 그 값을 채우고, `moderation_event` 집계가 분류기 도입 판단을, 프리픽스 캐시 적중률이 프롬프트 블록 설계 검증을, `resource_type`별 Job 완료 시간이 워커 풀 분리 시점을 제공합니다.