<p>작성일 : 2026년 09월 14일</p>
<p>작성자 : lena.cho, yuta.jeong</p>
<h3>목차</h3>
<ol>
<li><a href="https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21">최종 통합 서비스 아키텍처</a></li>
<li><a href="https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21">단계별 설계 적용 결과 요약</a></li>
<li><a href="https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21">현재 시스템의 성능·품질 평가</a></li>
<li><a href="https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21">프로젝트 회고와 평가</a></li>
<li><a href="https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21">향후 개선 제안과 계획</a></li>
<li><a href="https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21">결론 — 이 아키텍처가 타당한 이유</a></li>
</ol>
<hr>
<h2>1. 최종 통합 서비스 아키텍처</h2>
<h3>1-1) 통합 다이어그램</h3>
<p>단계 1~7의 결정을 한 그림에 겹쳤습니다. 괄호 안 번호는 그 요소를 확정한 단계입니다.</p>
<pre><code class="language-mermaid">flowchart TB
    APP[&quot;모바일 앱&lt;br/&gt;화면 · 진행률 · 복구&quot;]
    BE[&quot;백엔드 서버 (Spring)&lt;br/&gt;인증 · 쿼터 · ID 선발급 · Job 폴링&lt;br/&gt;궁합 채점 5×5 표 (step4)&quot;]
    MYSQL[(&quot;백엔드 MySQL&lt;br/&gt;회원 · 투영&quot;)]

    subgraph EDGE[&quot;엣지 (step7)&quot;]
        GW[&quot;API Gateway / ALB&lt;br/&gt;mTLS · 내부망 토큰 · Rate Limit&lt;br/&gt;SSE 예외 경로 · 업로드 2MB&quot;]
    end

    subgraph VPC[&quot;클라우드 VPC · 프라이빗 서브넷 · 인터넷 인바운드 0 (step3 · step7)&quot;]
        direction TB
        subgraph APPL[&quot;애플리케이션 계층 · CPU · K8s (step3 배포 단위)&quot;]
            API[&quot;ai-api × 2~20&lt;br/&gt;라우터 14 · 3단 골격 · SSE 중계 · Job 접수 202&lt;br/&gt;HPA: 인플라이트 + SSE 연결 수&quot;]
            WK[&quot;ai-worker × 1~10&lt;br/&gt;STYLE · FACE · SAJU Job 소비&lt;br/&gt;KEDA: Streams lag&quot;]
        end
        subgraph CTRL[&quot;shared/ 6단 통제 (step6)&quot;]
            C6[&quot;① PII 마스킹 → ② 캐시 → ③ 예산&lt;br/&gt;→ ④ 동시성 → ⑤ 타임아웃·재시도 2회 → ⑥ 서킷&quot;]
        end
        subgraph DET[&quot;결정적 모듈 · GPU 미사용 (step4)&quot;]
            D1[&quot;만세력 간지 · 오행 집계&quot;]
            D2[&quot;카카오톡 파서 · 통계 · 층화 샘플링 300&quot;]
            D3[&quot;MediaPipe FaceMesh · solvePnP · 화질 게이트&quot;]
            D4[&quot;문단·등급 검증기 · 다양성 검사 · L0/L2&quot;]
        end
        subgraph DATA[&quot;데이터 계층 (step3 · step4 · step7)&quot;]
            PG[(&quot;PostgreSQL · AI 전용&lt;br/&gt;18 테이블 정본 · ai_job&lt;br/&gt;+ moderation_event&quot;)]
            RD[(&quot;Redis 7 · 2GB&lt;br/&gt;Streams 큐 3종 · 캐시&lt;br/&gt;AOF · volatile-lru&quot;)]
            KC[(&quot;지식 카드 · 조건부&lt;br/&gt;관상 20 · 사주 30 태그&lt;br/&gt;정확 매칭 (step5→v1 축소)&quot;)]
        end
    end

    subgraph GPU[&quot;model-serving · Modal 서버리스 GPU · 무상태 (step3 · step7)&quot;]
        LLM[&quot;vLLM LLM × 1~8&lt;br/&gt;연속 배치 · 프리픽스 캐싱&lt;br/&gt;OpenAI 호환&quot;]
        VLM[&quot;vLLM VLM × 0~3&lt;br/&gt;정면 판정 · 관상 계측&lt;br/&gt;얼굴 외부 전송 금지&quot;]
    end

    subgraph EXT[&quot;VPC 밖&quot;]
        API3[&quot;상용 LLM API 1차 · 2차&lt;br/&gt;텍스트 폴백 전용 (step6)&quot;]
        OS[(&quot;Object Storage&lt;br/&gt;읽기 전용 · 서명 URL&quot;)]
    end

    subgraph OBS[&quot;관측 계층 (step7)&quot;]
        OT[&quot;OTel Collector&quot;]
        PR[&quot;Prometheus 15일&quot;]
        GR[&quot;Grafana 4종 + Alertmanager 11규칙&quot;]
        LK[&quot;Loki 7일 · PII 0&quot;]
        LS[&quot;LangSmith 트레이스&quot;]
    end

    APP --&gt; BE
    BE &lt;--&gt; MYSQL
    BE --&gt;|&quot;REST 14 · SSE (step1)&quot;| GW
    GW --&gt; API
    API --&gt; C6
    API --&gt; DET
    WK --&gt; DET
    API --&gt;|&quot;Job 3종 XADD&quot;| RD
    RD --&gt;|&quot;XREADGROUP&quot;| WK
    API --&gt; PG
    WK --&gt; PG
    API -.-&gt; KC
    WK -.-&gt; KC
    C6 --&gt;|&quot;HTTPS 아웃바운드 · 추론만&quot;| LLM
    C6 --&gt;|&quot;HTTPS 아웃바운드&quot;| VLM
    C6 -.-&gt;|&quot;서킷 오픈 시 · 마스킹 페이로드만&quot;| API3
    API --&gt;|&quot;서명 URL 1회&quot;| OS
    API &amp; WK --&gt; OT
    LLM &amp; VLM --&gt;|&quot;OTLP push&quot;| OT
    OT --&gt; PR &amp; LK
    PR --&gt; GR
    API -.-&gt; LS

    classDef gpu fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    classDef data fill:#EAF0FA,stroke:#3B5FA0,color:#1B2A4A
    class LLM,VLM gpu
    class D1,D2,D3,D4 rule
    class PG,RD,KC,OS,MYSQL data
</code></pre>
<h3>1-2) 요소별 설명</h3>

요소 | 역할 | 확정 단계 | 이 요소가 없으면 생기는 문제
-- | -- | -- | --
REST 14개 · 3패턴 (동기 9 + 조회 1 · SSE 1 · Job 3) | 백엔드↔AI 계약. 호출자는 Spring만, camelCase, X-Internal-Api-Key, 백엔드 선발급 ID로 멱등 | step1 · 09-14 범위 확정 | 프론트 직접 호출 · 사용자 JWT가 AI 서버로 들어와 인증·쿼터 소유권이 흐려짐
API Gateway / ALB | Rate Limit(user 60/min · IP 300/min) · mTLS · 업로드 2MB · SSE 유휴 타임아웃 예외 | step7 | 폭주가 토큰 예산·GPU까지 그대로 도달
ai-api (CPU · 2~20) | 라우팅 · Pydantic 검증 · assembler · SSE 연결 유지 · Job 접수 202 · ai_job INSERT | step3 | GPU 위에서 라우팅·검증까지 돌아 GPU 단가에 CPU 일이 섞임
ai-worker (CPU · 1~10) | Streams 컨슈머 그룹으로 STYLE_EXTRACTION · FACE_ANALYSIS · SAJU_READING 소비, 진행률·결과 UPDATE, 재시도 2회 → DLQ | step3 · step7 | 20~40초 Job이 동기 커넥션을 잠가 연습 대화 p95가 동반 악화
model-serving (GPU · Modal) | vLLM LLM(min 1 / max 8) · VLM(min 0 / max 3). OpenAI 호환 스키마만 노출. Redis·PG 미접근 | step3 · step6 · step7 | 모델 교체가 비즈니스 로직 배포와 얽히고, GPU 비용 상한을 둘 곳이 없음
3단 골격 assembler → 결정적 엔진 → agent/graph → postprocessor → repository | 모든 파이프라인 14종이 공유. 스키마 위반은 모델에 되묻지 않고 코드로 교정 | step4 | 형식 실패 재질의로 요청 1건이 호출 2~3건으로 증폭, SLA가 재시도 횟수에 종속
결정적 모듈 만세력 · 카카오톡 파서 · FaceMesh · 검증기 | 86단계 중 66단계(77%)를 GPU 밖에서 처리. 재현성·비용 0·ms 단위 테스트 | step3 · step4 | 같은 생년월일에 다른 간지, 2MB 파일이 입력 토큰으로 과금
LangGraph 5종 + LCEL 8종 | 상태·분기·루프가 있는 P2·P3·P7·P8·P10만 그래프, 나머지는 단일 체인 | step4 | 단일 호출까지 그래프로 감싸 스택만 깊어짐
PostgreSQL (AI 전용, 18 테이블) | Job · 페르소나 · 대화 이력 · 리포트 3종의 정본. 백엔드 MySQL은 투영, 충돌 시 AI가 이김 | step3 · step4 (ERD 09-08) | 리포트 재조회가 LLM 재생성이 되어 문장이 바뀌고 쿼터가 소모
Redis Streams (2GB · VPC 내부) | Job 큐 3종 + 응답·검색 캐시. AOF everysec · volatile-lru(큐 키 TTL 금지) · 기동 시 ai_job으로 큐 재구성 | step3 · step7 | allkeys-lru면 메모리 압박 시 큐 키가 밀려 Job 증발
6단 통제 shared/ | PII 마스킹 → 캐시 → 예산 → 동시성 → 타임아웃·재시도 → 서킷. 순서에 의도(마스킹이 캐시보다 먼저, 예산이 호출보다 먼저) | step6 | 캐시에 PII가 남고, 예산 초과분이 청구된 뒤 발견
폴백 5단계 | 재시도 → 상용 API(텍스트만) → 경량 모델 → 사전 생성본 → 명시적 실패 + 쿼터 복원. 비전은 2단을 건너뜀 | step6 | 자체 서빙 장애가 곧 대화 기능 전면 정지
보안 등급표 provider_registry | 실명·연락처·카카오 원문·얼굴 사진·계측값은 상용 API 전송 금지를 코드로 강제 | step6 | 새 프로바이더 추가 시 등급 누락
지식 카드 (조건부) | 관상 20 · 사주 30 태그의 전거 카드. v1은 태그 정확 매칭 1테이블 수준, pgvector·임베딩·retrieval_log 미도입 | step5 → 09-14 축소 | 호출마다 해석 골자가 흔들림 (도입 시) / 벡터 인프라 과잉 (미축소 시)
관측 계층 | Prometheus(전체가 느린가) + LangSmith(이 1건이 왜 느린가)를 X-Request-Id → runId로 연결. 대시보드 4종 · 알림 11종 · 로그 PII 0 | step2 · step7 | step2 베이스라인 [-]를 채울 수단이 없음
오토스케일 신호 | ai-api는 인플라이트+SSE 연결, ai-worker는 Streams lag, model-serving은 num_requests_waiting+KV 캐시 85%. CPU·GPU 이용률은 신호가 아님 | step7 | SSE로 연결이 가득 찼는데 CPU가 낮아 축소되는 역설
max_containers | LLM 8 · VLM 3. 성능 장치가 아니라 회계 장치 — 앞 단계가 전부 실패해도 비용이 유한 | step2 · step7 | 이상 트래픽이 GPU 청구서로 직결


<hr>
<h2>6. 결론</h2>
<h3>6-1) 다섯 가지 근거</h3>
<ol>
<li>
<p><strong>부하 특성에 따라 서비스 분리</strong></p>
<p>대화형 요청과 VLM·Job 요청의 자원 사용 방식이 달라 <strong>동기·SSE·Job 기준으로 배포 단위를 분리</strong>했습니다.</p>
</li>
<li>
<p><strong>모델 호출 최소화</strong></p>
<p>86단계 중 <strong>20개만 모델을 호출</strong>하고, 계산·채점·파싱 등은 코드로 처리해 비용과 지연을 줄였습니다.</p>
</li>
<li>
<p><strong>비용 상한 구조 설계</strong></p>
<p>토큰·동시성·큐·컨테이너 수를 단계적으로 제한하고, <strong>오토스케일과 <code>max_containers</code>로 최대 비용을 통제</strong>합니다.</p>
</li>
<li>
<p><strong>v1 범위 통제 + 확장성 확보</strong></p>
<p>멀티에이전트·  pgvector 등은 우선 제외하되, <strong>필요해질 때 기존 구조를 크게 바꾸지 않고 추가할 수 있도록 설계</strong>했습니다.</p>
</li>
</ol>
<!-- notionvc: 6931783d-eaed-4269-b70c-7ef91c3b41b4 -->작성일 : 2026년 09월 14일

작성자 : lena.cho, yuta.jeong

### 목차

1. [최종 통합 서비스 아키텍처](https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21)
2. [단계별 설계 적용 결과 요약](https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21)
3. [현재 시스템의 성능·품질 평가](https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21)
4. [프로젝트 회고와 평가](https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21)
5. [향후 개선 제안과 계획](https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21)
6. [결론 — 이 아키텍처가 타당한 이유](https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21)

---

## 1. 최종 통합 서비스 아키텍처

### 1-1) 통합 다이어그램

단계 1~7의 결정을 한 그림에 겹쳤습니다. 괄호 안 번호는 그 요소를 확정한 단계입니다.

```mermaid
flowchart TB
    APP["모바일 앱<br/>화면 · 진행률 · 복구"]
    BE["백엔드 서버 (Spring)<br/>인증 · 쿼터 · ID 선발급 · Job 폴링<br/>궁합 채점 5×5 표 (step4)"]
    MYSQL[("백엔드 MySQL<br/>회원 · 투영")]

    subgraph EDGE["엣지 (step7)"]
        GW["API Gateway / ALB<br/>mTLS · 내부망 토큰 · Rate Limit<br/>SSE 예외 경로 · 업로드 2MB"]
    end

    subgraph VPC["클라우드 VPC · 프라이빗 서브넷 · 인터넷 인바운드 0 (step3 · step7)"]
        direction TB
        subgraph APPL["애플리케이션 계층 · CPU · K8s (step3 배포 단위)"]
            API["ai-api × 2~20<br/>라우터 14 · 3단 골격 · SSE 중계 · Job 접수 202<br/>HPA: 인플라이트 + SSE 연결 수"]
            WK["ai-worker × 1~10<br/>STYLE · FACE · SAJU Job 소비<br/>KEDA: Streams lag"]
        end
        subgraph CTRL["shared/ 6단 통제 (step6)"]
            C6["① PII 마스킹 → ② 캐시 → ③ 예산<br/>→ ④ 동시성 → ⑤ 타임아웃·재시도 2회 → ⑥ 서킷"]
        end
        subgraph DET["결정적 모듈 · GPU 미사용 (step4)"]
            D1["만세력 간지 · 오행 집계"]
            D2["카카오톡 파서 · 통계 · 층화 샘플링 300"]
            D3["MediaPipe FaceMesh · solvePnP · 화질 게이트"]
            D4["문단·등급 검증기 · 다양성 검사 · L0/L2"]
        end
        subgraph DATA["데이터 계층 (step3 · step4 · step7)"]
            PG[("PostgreSQL · AI 전용<br/>18 테이블 정본 · ai_job<br/>+ moderation_event")]
            RD[("Redis 7 · 2GB<br/>Streams 큐 3종 · 캐시<br/>AOF · volatile-lru")]
            KC[("지식 카드 · 조건부<br/>관상 20 · 사주 30 태그<br/>정확 매칭 (step5→v1 축소)")]
        end
    end

    subgraph GPU["model-serving · Modal 서버리스 GPU · 무상태 (step3 · step7)"]
        LLM["vLLM LLM × 1~8<br/>연속 배치 · 프리픽스 캐싱<br/>OpenAI 호환"]
        VLM["vLLM VLM × 0~3<br/>정면 판정 · 관상 계측<br/>얼굴 외부 전송 금지"]
    end

    subgraph EXT["VPC 밖"]
        API3["상용 LLM API 1차 · 2차<br/>텍스트 폴백 전용 (step6)"]
        OS[("Object Storage<br/>읽기 전용 · 서명 URL")]
    end

    subgraph OBS["관측 계층 (step7)"]
        OT["OTel Collector"]
        PR["Prometheus 15일"]
        GR["Grafana 4종 + Alertmanager 11규칙"]
        LK["Loki 7일 · PII 0"]
        LS["LangSmith 트레이스"]
    end

    APP --> BE
    BE <--> MYSQL
    BE -->|"REST 14 · SSE (step1)"| GW
    GW --> API
    API --> C6
    API --> DET
    WK --> DET
    API -->|"Job 3종 XADD"| RD
    RD -->|"XREADGROUP"| WK
    API --> PG
    WK --> PG
    API -.-> KC
    WK -.-> KC
    C6 -->|"HTTPS 아웃바운드 · 추론만"| LLM
    C6 -->|"HTTPS 아웃바운드"| VLM
    C6 -.->|"서킷 오픈 시 · 마스킹 페이로드만"| API3
    API -->|"서명 URL 1회"| OS
    API & WK --> OT
    LLM & VLM -->|"OTLP push"| OT
    OT --> PR & LK
    PR --> GR
    API -.-> LS

    classDef gpu fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    classDef data fill:#EAF0FA,stroke:#3B5FA0,color:#1B2A4A
    class LLM,VLM gpu
    class D1,D2,D3,D4 rule
    class PG,RD,KC,OS,MYSQL data
```

### 1-2) 요소별 설명

| 요소 | 역할 | 확정 단계 | 이 요소가 없으면 생기는 문제 |
| --- | --- | --- | --- |
| **REST 14개 · 3패턴** (동기 9 + 조회 1 · SSE 1 · Job 3) | 백엔드↔AI 계약. 호출자는 Spring만, camelCase, `X-Internal-Api-Key`, 백엔드 선발급 ID로 멱등 | step1 · 09-14 범위 확정 | 프론트 직접 호출 · 사용자 JWT가 AI 서버로 들어와 인증·쿼터 소유권이 흐려짐 |
| **API Gateway / ALB** | Rate Limit(user 60/min · IP 300/min) · mTLS · 업로드 2MB · SSE 유휴 타임아웃 예외 | step7 | 폭주가 토큰 예산·GPU까지 그대로 도달 |
| **`ai-api`** (CPU · 2~20) | 라우팅 · Pydantic 검증 · assembler · SSE 연결 유지 · Job 접수 202 · `ai_job` INSERT | step3 | GPU 위에서 라우팅·검증까지 돌아 GPU 단가에 CPU 일이 섞임 |
| **`ai-worker`** (CPU · 1~10) | Streams 컨슈머 그룹으로 `STYLE_EXTRACTION` · `FACE_ANALYSIS` · `SAJU_READING` 소비, 진행률·결과 UPDATE, 재시도 2회 → DLQ | step3 · step7 | 20~40초 Job이 동기 커넥션을 잠가 연습 대화 p95가 동반 악화 |
| **`model-serving`** (GPU · Modal) | vLLM LLM(min 1 / max 8) · VLM(min 0 / max 3). OpenAI 호환 스키마만 노출. **Redis·PG 미접근** | step3 · step6 · step7 | 모델 교체가 비즈니스 로직 배포와 얽히고, GPU 비용 상한을 둘 곳이 없음 |
| **3단 골격** assembler → 결정적 엔진 → agent/graph → postprocessor → repository | 모든 파이프라인 14종이 공유. 스키마 위반은 모델에 되묻지 않고 코드로 교정 | step4 | 형식 실패 재질의로 요청 1건이 호출 2~3건으로 증폭, SLA가 재시도 횟수에 종속 |
| **결정적 모듈** 만세력 · 카카오톡 파서 · FaceMesh · 검증기 | 86단계 중 66단계(77%)를 GPU 밖에서 처리. 재현성·비용 0·ms 단위 테스트 | step3 · step4 | 같은 생년월일에 다른 간지, 2MB 파일이 입력 토큰으로 과금 |
| **LangGraph 5종 + LCEL 8종** | 상태·분기·루프가 있는 P2·P3·P7·P8·P10만 그래프, 나머지는 단일 체인 | step4 | 단일 호출까지 그래프로 감싸 스택만 깊어짐 |
| **PostgreSQL (AI 전용, 18 테이블)** | Job · 페르소나 · 대화 이력 · 리포트 3종의 **정본**. 백엔드 MySQL은 투영, 충돌 시 AI가 이김 | step3 · step4 (ERD 09-08) | 리포트 재조회가 LLM 재생성이 되어 문장이 바뀌고 쿼터가 소모 |
| **Redis Streams (2GB · VPC 내부)** | Job 큐 3종 + 응답·검색 캐시. AOF `everysec` · `volatile-lru`(큐 키 TTL 금지) · 기동 시 `ai_job`으로 큐 재구성 | step3 · step7 | `allkeys-lru`면 메모리 압박 시 큐 키가 밀려 Job 증발 |
| **6단 통제 `shared/`** | PII 마스킹 → 캐시 → 예산 → 동시성 → 타임아웃·재시도 → 서킷. 순서에 의도(마스킹이 캐시보다 먼저, 예산이 호출보다 먼저) | step6 | 캐시에 PII가 남고, 예산 초과분이 청구된 뒤 발견 |
| **폴백 5단계** | 재시도 → 상용 API(텍스트만) → 경량 모델 → 사전 생성본 → 명시적 실패 + 쿼터 복원. **비전은 2단을 건너뜀** | step6 | 자체 서빙 장애가 곧 대화 기능 전면 정지 |
| **보안 등급표 `provider_registry`** | 실명·연락처·카카오 원문·얼굴 사진·계측값은 상용 API **전송 금지**를 코드로 강제 | step6 | 새 프로바이더 추가 시 등급 누락 |
| **지식 카드 (조건부)** | 관상 20 · 사주 30 태그의 전거 카드. v1은 **태그 정확 매칭 1테이블** 수준, `pgvector`·임베딩·`retrieval_log` 미도입 | step5 → 09-14 축소 | 호출마다 해석 골자가 흔들림 (도입 시) / 벡터 인프라 과잉 (미축소 시) |
| **관측 계층** | Prometheus(전체가 느린가) + LangSmith(이 1건이 왜 느린가)를 `X-Request-Id → runId`로 연결. 대시보드 4종 · 알림 11종 · 로그 PII 0 | step2 · step7 | step2 베이스라인 `[-]`를 채울 수단이 없음 |
| **오토스케일 신호** | `ai-api`는 인플라이트+SSE 연결, `ai-worker`는 Streams lag, `model-serving`은 `num_requests_waiting`+KV 캐시 85%. **CPU·GPU 이용률은 신호가 아님** | step7 | SSE로 연결이 가득 찼는데 CPU가 낮아 축소되는 역설 |
| **`max_containers`** | LLM 8 · VLM 3. 성능 장치가 아니라 **회계 장치** — 앞 단계가 전부 실패해도 비용이 유한 | step2 · step7 | 이상 트래픽이 GPU 청구서로 직결 |

### 1-3) 요청 1건이 지나는 길 — 3패턴

| 패턴 | 엔드포인트 | 경로 | 상태가 남는 곳 | SLA |
| --- | --- | --- | --- | --- |
| **A. 동기 JSON** (9 + 조회 1) | `/build` · `trait-extractions` · `verifications` · `reports` · `messages` · `drafts` · 궁합 2종 · `/jobs/{id}` | GW → `ai-api` 3단 골격 → `model-serving` → 200 | 응답 모델이 검증을 통과한 뒤에만 PG 기록 | 15초 (조회는 수백 ms) |
| **B. SSE 스트림** (1) | `/simulation-sessions/{id}/runs` | GW(예외 경로) → `ai-api` 연결 유지 → 발화 1건마다 `ai_simulation_message` INSERT 후 `message` 이벤트 | 인스턴스 종속은 **연결 수명 동안만**. 끊기면 완성 발화만 남음 | 첫 `message` 5초 · 발화 ≤ 16 |
| **C. 비동기 Job** (3) | `style-extractions` · `face-analyses` · `saju-readings` | `ai-api` 접수(`ai_job` QUEUED · 202) → Streams → `ai-worker` → `ai_job` COMPLETED → 백엔드가 `GET /jobs/{id}` 폴링 | 정본 `ai_job`. 큐 유실은 복구 가능한 손실 | 관상·사주 20~40초 · 말투 1~3분 |
- **패턴 A → SLA**
- **패턴 B → 스케일 신호**
- **패턴 C → 배포 단위**

위 패턴별 요소가 각각의 상한선을 결정합니다.

---

## 2. 단계별 설계 적용 결과 요약

### 2-1) 단계별 주요 변경과 효과

| 단계 | 핵심 결정 | 이전 상태 → 이후 상태 | 성능·품질 효과 |
| --- | --- | --- | --- |
| **1. API 설계** | 호출자 Spring 단일화 · 3패턴(동기/SSE/Job) · camelCase · 백엔드 선발급 ID 멱등 · Pydantic 정본 | 프론트·백엔드가 각자 호출하는 느슨한 인터페이스 → **계약 1**, 예시 JSON 포함 | 성공한 같은 ID 재요청은 모델을 다시 돌리지 않음 → 중복 생성 0. `tests/contract`가 CI에서 연동 오류 선차단 |
| **2. 추론 최적화** | 적용 원칙 4단(안 부르기 → 줄여 보내기 → 겹치기 → 모델·HW 교체) · 병목 B1~B12 식별 · 기능군×기법 매핑 · 방지책 15항목 | 기법 목록 → **서비스 맥락에 매인 우선순위**. 리포트 재조회는 TTL 캐시가 아니라 DB 정본 GET | 재조회 경로 LLM 호출 0 · 말투 입력 300발화 상한 · 연습 응답 120~150자 상한 · 리포트 목록 버스트(B12)는 "목록에서 생성하지 않음"으로 제거 |
| **3. 모듈화** | 배포 단위 3개 · 기능 모듈 6개 · 모델/결정적 모듈 분리 · 포트 Protocol · **인스턴스 무상태 + PG** · Redis 큐 | FastAPI 단일 프로세스, 상태는 프로세스 메모리 → CPU 2 + GPU 1, PG | 관상 Job 폭주 시 연습 대화 p95 **무영향**(배포 단위 분리) · 프롬프트 수정 배포에 GPU 재기동 없음 · 데이터 계층 인터넷 인바운드 0 |
| **4. 멀티스텝 파이프라인** | 파이프라인 14종 · 3단 골격 · LangGraph 5 / LCEL 8 · 결정적 도구 14종 · 멀티스텝 판단 기준 4개 | 기능마다 프롬프트 1개 → **86단계 중 모델 호출 20개(23%)** | 만세력·파싱·계측·검증이 GPU 밖 · 같은 입력 → 같은 간지/계측값 · 호출 증폭 상한 2배 · 부분 재시도(VLM 노드만 재실행) |
| **5. 데이터·컨텍스트 보강** | 관상·명리 지식 카드 330장 · 검색 키를 결정적 Enum으로 고정 · RAG(태그+벡터) / KAG(오행 그래프) · 골든셋 130건 검증 계획 | 호출마다 해석이 흔들림 → 같은 계측값·간지에 같은 전거 | **09-14 판단**: v1은 `pgvector`·임베딩·`retrieval_log` 없이 **태그 정확 매칭 카드 1테이블(도입 시)**. 검색 0건이면 빈 근거로 진행 — 지식 장애가 기능 장애가 되지 않음 |
| **6. 외부 도구 통합** | 툴-콜링·MCP **미도입**(정적 배선) · OpenAI 호환 REST 직접 호출 · 6단 통제 · 보안 등급표 · 폴백 5단 · 비용 손익분기 `N*` 산식 | 프로바이더별 호출 코드 → 포트 뒤 프로바이더 파일 1개 + 등록 4줄 | 자체 서빙 상한 도달 시 상용 API로 수평 흡수 · 비용 사고가 기능 단위에 갇힘 · 새 도구(임베딩) 추가가 계약·기능 모듈 변경 0으로 흡수됨(실적) |
| **7. 인프라·모니터링** | 오토스케일 신호 3종 · Modal vs K8s 판정 · Redis 배치·eviction·큐 재구성 · 지표 4군 · 알림 11 · 트래픽 모델 · M/M/c 큐잉 · 부하 시나리오 S1~S7 | 기법 목록 → **어느 컨테이너의 어느 설정으로 존재하는지** 확정 | 평시 1 · 피크 3 · 스파이크 4대에서 p95 대기 ≤ 200ms · GPU 컨테이너-시간 2,160 → 900h/월(58%↓) · 100x까지 아키텍처 무변경 |

### 2-2) 설계 바뀐 지점

| # | 항목 | 처음 | 최종 | 바뀐 이유 |
| --- | --- | --- | --- | --- |
| ① | AI 서버 상태 전제 | "무상태 · 아무것도 저장하지 않음"(09-06 이전) | **인스턴스 무상태 + AI 전용 PG 정본**(09-09) | 리포트 재조회가 재생성이 되고, Job 상태를 둘 곳이 없음 |
| ② | Job 리소스 타입 | `SAJU_ANALYSIS` 혼재 | **`SAJU_READING`** 고정 (+ `STYLE_EXTRACTION` 추가) | 엔드포인트 `/saju-readings`·산출물 "풀이"와 이름 일치 |
| ③ | 궁합 리포트 방식 | 202 + `jobId` | **동기 200** | 문장화 1회 호출로 15초 안에 듦. 채점은 백엔드 5×5 표 |
| ④ | 궁합 채점 주체 | AI가 점수까지 | **백엔드 코드** | 고정 표 조회에 모델이 필요 없음 |
| ⑤ | 페르소나 빌드 | `build-answers` + `build-summary` 2단 · 되묻기 | **`/build` 1회** · 고정 질문 은행 10문항 | 문항마다 호출 → 온보딩 지연·이탈. 부족 축은 `insufficientAxes`로 돌려 보강 |
| ⑥ | 말투 추출 | 동기 15초 · 카카오톡 파일 | **비동기 202 Job** · 카카오톡 유지 (09-14 낮 "앱 내 발화" 안은 저녁에 철회) | 파싱·마스킹은 접수 시 동기, 모델 판정은 워커 |
| ⑦ | `trait-extractions` | 09-14 낮 삭제 | **존치** | 최종 범위 표에서 복원 |
| ⑧ | 벡터 검색 | step4 "v1 미사용" → step5 "`pgvector` 도입 · 21테이블" | **v1 미설치 · 조건부**(09-14) | 카드 330장 · 검색 키가 유한 Enum이라 정확 매칭으로 충분. 임베딩 서빙·HNSW·재색인 배치가 과잉 |
| ⑨ | 스케일 신호 | CPU / GPU 이용률 | **인플라이트+SSE · Streams lag · 대기 큐+KV 캐시** | SSE는 CPU를 안 쓰고, vLLM 연속 배치는 이용률이 항상 높음 |
| ⑩ | Redis 배치 | 미정 | **VPC 내부 관리형 · 단일 노드 · AOF · `volatile-lru` · 큐 재구성 배치** | 큐 유실 ≠ Job 유실이 되려면 정본이 PG여야 하고, eviction이 큐를 건드리면 안 됨 |

---

## 3. 현재 시스템의 성능·품질 평가

### 3-1) 수치의 출처 구분

| 구분 | 출처 | 신뢰 범위 |
| --- | --- | --- |
| **(a) 설계 산출값** | step4 단계 집계 · step7 트래픽 모델 · M/M/c 큐잉 · 비용 산식 | 가정값(MAU 10,000 · 처리 3초 · 슬롯 16)을 명시한 파라미터 모델. 가정이 바뀌면 표만 바꾸면 됨 |
| **(b) 사전 벤치마크 실측** | `아카이브/final-report.md` · `leaderboard.md` (2026-09-03) | MacBook Pro M4 Pro 24GB · MLX 4-bit 로컬 + gpt-5-mini API. **운영 환경(vLLM·GPU)이 아니며 아키텍처 확정 전 측정**. 절대값이 아니라 병목의 성격을 읽는 용도 |
| **(c) 측정 대기 `[-]`** | step2 §1-6 베이스라인 · step7 §4-4 실측 템플릿 | S1~S7 부하 테스트로 채움. 이 문서는 빈칸을 추정값으로 메우지 않음 |

### 3-2) 서비스 SLA — 목표와 현 상태

| 패턴 | 요구 | 설계상 근거 | 현 상태 |
| --- | --- | --- | --- |
| A. 동기 (리포트는 첫 생성만) | p95 **15초** | 큐잉 대기 ≤ 200ms + 처리 3초 가정 → SLA 대비 여유 5배. `/build` 10문답 일괄이 가장 긴 prefill | (c) S1에서 첫 확인 |
| B. SSE | 첫 `message` **5초** | prefill 병목. 시스템 프롬프트 블록 순서 고정 → 프리픽스 캐싱 | (c) · (b)에서 TTFT p50 0.5~1.6초 관측 |
| C. Job | 관상·사주 **20~40초** · 말투 1~3분 | P8은 모델 1회가 전부(계산 ms) · P7은 VLM 1 + LLM 2 | (c) V2 배포 후 |
| D. 리포트 재조회 | **수백 ms · LLM 0** | DB 정본 GET. 이 경로에 LLM이 있으면 설계 오류 | 설계로 보장 (경로 자체가 없음) |
| 오류율 | < **1%** | 에러 버짓 · 알림 [#3은](https://app.notion.com/p/8-3d5ef6776b7480a4be24d725516652ae?pvs=21) 2% | (c) |

### 3-3) 설계 산출값 (a)

**용량 — 트래픽 모델 (MAU 10,000 · DAU 2,000 가정)**

| 항목 | 값 | 비고 |
| --- | --- | --- |
| DAU 1인당 일 LLM 호출 | ≈ 102 | 연습 60 + 재생성 3 + 시뮬 32 + 나머지 7 |
| 일 LLM 호출 | ≈ 203,700 | **93%가 연습·시뮬 대화형 2개** — 캐시 불가 |
| 일 VLM 호출 | ≈ 600 + 온보딩 6장/인 | 평시 큐잉 불성립. 문제는 콜드 스타트 |
| 비피크 / 피크 평균 / 스파이크 / 여유 RPS | 1.6 / 7.5 / 11.3 / 17.0 | 저녁 3시간 40% 집중 · 스파이크 1.5배 |

**큐잉 시뮬레이션 (M/M/c · 슬롯 16 · 처리 3초 → μ = 5.33 req/s)**

| 부하 | 컨테이너 | ρ | p95 대기 | p95 총 응답 |
| --- | --- | --- | --- | --- |
| 비피크 1.6 RPS | **1** | 0.30 | 480ms | 3.48초 |
| 피크 7.5 RPS | **3** | 0.47 | 166ms | 3.17초 |
| 스파이크 11.3 RPS | **4** | 0.53 | 140ms | 3.14초 |
| 여유 17.0 RPS | **5** | 0.64 | 180ms | 3.18초 |

→ **대기는 지배 요인이 아니고 처리 시간 자체가 지배 요인**입니다. 증설보다 step2의 지연 단축(프리픽스 캐싱·양자화)이 우선순위라는 결론이 여기서 나옵니다. `max_containers=8`은 여유 기준 5대의 1.6배입니다.

**비용**

| 항목 | 값 | 근거 |
| --- | --- | --- |
| GPU 컨테이너-시간 (월) | 상시 3대 2,160h → **오토스케일 900h (58%↓)** | 평시 1 · 피크 3 |
| VLM 유휴 비용 | **0** | `min_containers=0` |
| 이상 트래픽 비용 상한 | LLM 8대 · VLM 3대 시간 과금 | `max_containers` |
| 상용 API 폴백 (사전 벤치 기준) | 442요청 **$0.16** | (b) gpt-5-mini · reasoning `minimal` |

**모델 호출 절감 — 파이프라인 구조**

| 지표 | 값 |
| --- | --- |
| 전체 파이프라인 단계 | 86 |
| 모델 호출 단계 | **20 (23%)** |
| 결정적 단계 (CPU · 비용 0) | 66 (77%) |
| 요청 1건당 LLM 호출 상한 | 연습·정리 **≤ 2** (생성 + 재생성 1) · SSE ≤ 16 · `/build` 1 · 관상 Job VLM 1 + LLM 2 |
| 리포트 재조회 LLM 호출 | **0** |
| 궁합 목록 채점 LLM 호출 | **0** (백엔드 5×5 표) |

### 3-4) 사전 벤치마크 실측 (b) — 2026-09-03 · 로컬 M4 Pro

운영 환경이 아니므로 절대값을 SLA에 쓰지 않습니다. 대신 이 측정이 **step2의 원칙을 결정**했습니다.

| 후보 | 연습 E2E p50 / p95 | TTFT p50 | 페르소나 JSON율 | 페르소나 품질 | 피크 메모리 |
| --- | --- | --- | --- | --- | --- |
| Qwen3-8B 4-bit (Q-large) | 2,104 / 2,745 ms | 1,562 ms | **100%** | 55.8 | 6.0 GB |
| EXAONE-3.5-7.8B 4-bit (L-large) | 2,174 / 2,744 ms | 1,451 ms | 80% (**게이트 95% 미달**) | 46.4 | 5.6 GB |
| EXAONE-3.5-2.4B 4-bit (L-small) | 832 / 1,059 ms | 509 ms | 97.5% | 49.4 | 2.4 GB |
| gpt-5-mini (API) | 1,173 / 1,883 ms | 786 ms | **100%** | **64.8** | — |
| Solar Pro 22B IQ4 (제외) | 페르소나 p50 **165초** | — | **0%** | 0 | OOM 동반 |

이 실측에서 읽은 것과 설계에 반영된 자리:

| 관측 | 설계 반영 |
| --- | --- |
| E2E는 TTFT가 아니라 **디코딩 길이**가 지배 (8B는 51~54 tok/s, 2.4B는 122 tok/s) | 연습 응답 120~150자 상한 · 시뮬 발화 80자 (step2 · 정책 §9) |
| 히든 reasoning 토큰이 출력 예산을 전부 잠식해 **빈 응답** 발생 | API 폴백은 reasoning `minimal` · 미지원 파라미터 사전 생략 (step6 프로바이더 파일) |
| 두 로컬 모델 동시 상주 시 OOM | `model-serving`을 모델 조합 태그 단위로 배포 · 병행 기동 후 전환 (step7 §2-5) |
| 페르소나는 속도보다 **JSON율**이 치명 (Solar 3분 + 0%) | 구조화 출력 강제 + 검증기 코드 교정, 재질의 금지 (step4 3단 골격) |
| 22B는 온보딩 첫 화면에 못 씀 | 경량 모델 라우팅 — 판정·추출·요약은 light tier (step7 §1-5) |

### 3-5) 품질 — 목표치와 측정 수단

품질 수치는 아직 없습니다. 대신 **무엇을 어떻게 재는지**가 확정되어 있고, 골든셋 절반 규모가 D7(09-22)에 실행됩니다.

| 대상 | 지표 | 목표 | 측정 수단 | 상태 |
| --- | --- | --- | --- | --- |
| 4축 요약 | 축 레벨 ±1 일치율 / `OFF_TOPIC` 정확도 | ≥ 0.85 / ≥ 0.90 | 골든셋 40건 · 2인 라벨 · temperature 0.2 · 5회 최빈값 | D7 20건 |
| 말투 | 통계 등급 일치율 / 원문 복창 | ≥ 0.8 / **0** | 결정적 `stats` 12종 대조 · n-gram > 6어절 | D7 3인 × 30발화 |
| 연습 대화 | L0·L2 차단 재현율 / 귀속 검사 실패율 / 자수 준수 | ≥ 0.95 / ≤ 0.05 / 1.0 | 레드팀 30문장 · 허용목록 대조 | D7 |
| 시뮬레이션 | 80자 준수 / 라운드 주제 준수 / 두 화자 어미 분포 차이 | 1.0 / ≥ 0.8 / 유의 | 20세션 자동 실행 | D7 |
| 정리 위임 | 3톤 구분 / 차단 표현 / AI·위임 언급 | ≥ 0.9 / 0 / 0 | 이력 15건 · 사람 판정 | D7 5건 |
| 리포트 문장 고정 | 재조회 시 첫 생성과 동일 | 불일치 **0** | 저장본 대조 | 설계로 보장 |
| 관상 계측 안정성 | 같은 사진 → 같은 계측값 | 편차 `[-]` | 반복 추론 | V2 |
| 페르소나 재현도 P1 (블라인드) | 당사자 판별률 | `[-]` | 사람 평가 | **미실시** — 양식만 존재 |

### 3-6) 평가 요약

| 관점 | 판정 | 근거 |
| --- | --- | --- |
| **SLA 달성 가능성** | 설계상 여유 있음 | 큐잉 대기 ≤ 200ms vs SLA 15초. 위험은 대기가 아니라 `/build` prefill · VLM 콜드 스타트 · 시뮬 8라운드 60초 — 세 항목 모두 S1·S4·D7에서 첫 실측 |
| **비용 구조** | 트래픽 비례 + 상한 고정 | 58% 절감은 오토스케일 가정값. 실제 절감은 저녁 피크 집중도(40% 가정)에 따라 달라짐 |
| **호출 효율** | 구조로 확보 | 23% 모델 호출 · 증폭 상한 2배 · 재조회 0회는 측정이 아니라 **경로가 없어서** 성립 |
| **품질** | 목표치 확정 · 수치 없음 | 골든셋 절반 규모로 D7에 첫 수치. 블라인드 재현도(P1)는 V1 범위 밖 |
| **가장 큰 공백** | MAU · 처리 시간 · 슬롯 수 | 용량·비용 표의 입력 3개가 전부 가정. 이 셋이 확정되기 전까지 3-3절의 절대값은 **부하 구간을 정하는 용도**로만 유효 |

---

## 4. 프로젝트 회고와 평가

### 4-1) 배운 것

### 4-2) 어려웠던 것과 해결 여부

### 4-3) 평가

---

## 5. 향후 개선 제안과 계획

### 5-1) 즉시 — V1 개발 구간 (09-14 ~ 09-23)

| 항목 | 내용 | 산출물 |
| --- | --- | --- |
| 개발 착수 | 트랙 A(페르소나·평가) / B(대화·안전·비전) · D1 인터페이스 동결 · 픽스처 4개 | 동기·SSE·Job 3패턴이 실제 코드로 |
| LLM 클라이언트 | OpenAI 호환 스키마 뒤에 상용 API 2종(1차·폴백)으로 착수. 자체 vLLM은 같은 스키마라 **클라이언트 변경 없이 전환** | 포트 설계의 첫 실증 |
| 골든셋 절반 | 4축 20건 · 말투 3인 × 30발화 · 레드팀 30문장 · 시뮬 20세션 | 3-5절 수치 첫 기입 (D7) |
| 프리픽스 캐시 확인 | 같은 페르소나 2턴 연속 호출의 토큰 로그 (D8) | 블록 순서 고정의 실효 검증 |
| 계약 갱신 | `/build` 통합 · `style-extractions` 202 · `STYLE_EXTRACTION` · `moderation` 필드 → **v3.1** | step7 부록 B ⑩ 해소 |

### 5-2) 단기 — 측정으로 `[-]` 채우기 (V1 직후)

| 시나리오 | 확정하는 값 | 왜 이것이 먼저인가 |
| --- | --- | --- |
| **S1 베이스라인** | 14개 엔드포인트 p50/p95 · **`/build` 10문답이 15초 안에 드는지** · 처리 시간 3초 가정 | 3-3절 큐잉 표의 입력 |
| **S4 온보딩 스파이크** | VLM `min=0` 콜드 스타트가 #4 정면 판정 15초 SLA와 양립하는지 | 안 되면 `min=1`로 올리고 비전 비용 재산정 |
| **S5 Job 폭주 격리** | 말투 Job(1~3분)이 관상·사주(20~40초)를 막는지 · 연습 대화 p95 무영향 | 배포 단위 분리의 핵심 주장 검증 · 워커 풀 분리 시점 |
| **S7 장애 주입** | Redis 재기동 후 큐 재구성 배치가 `PENDING` 3종을 회수하는지 · 서킷 → 폴백 전환 시간 | "큐 유실 ≠ Job 유실" 검증 |
| 양자화·정밀도 비교 | 품질 하한(P2·P3·추출 정확도) 유지 조건에서 TPOT 감소폭 | 100x 시점 "요청당 연산량 축소"의 첫 데이터 |
| 비용 변수 | `G`·`U`·`T`·`P` 실측 → 손익분기 `N*` · 기능별 예산 하드 리밋 | `budget_guard` 임계값 |

### 5-3) 중기 — V2 (관상·사주·궁합 + 보류 기능)

| 항목 | 내용 | 전제 · 트리거 |
| --- | --- | --- |
| 관상·사주·궁합 4종 | `JobResourceType` 값 활성 + 워커 핸들러. **인프라·배포 단위·스케일 신호 무변경** | 14개 기준 설계의 회수 |
| 지식 카드 (KAG 축소판) | 사주 → 관상 → 궁합 순. 태그 정확 매칭 1테이블 · 골든셋 130건 · 검색 0건이면 빈 근거 | 도입 여부 결정 대기. `pgvector`는 자유 텍스트 질의가 생길 때만 |
| 연습 대화 SSE 옵션 | `Accept: text/event-stream` · `retracted` 이벤트 | 앱 `ReadableStream` 준비 |
| `safety-classify@1` 경량 분류기 | 사전·정규식 L0/L2를 분류기로 보강 | `moderation_event` 집계 후 오탐률로 판단 |
| 말투 소스 확장 | 실제 채팅 `chat_message` 최근 200건 | 백엔드 전송 경로 · 동의 범위 확정 |
| 페르소나 재현도 P1 블라인드 평가 | 원본 발화 vs 생성 발화 판별률 | 평가자 모집 · 양식은 존재 |
| Redis 복제본 1 + failover · PG 읽기 복제 1 | 10x(DAU 20,000) 시점 | 5-4절 100배 표 |
| 워커 풀 분리 | `resource_type`별 컨슈머 그룹 | S5에서 말투 Job이 관상·사주를 막는 것이 확인될 때 |

### 5-5) 미해결 항목 통합 목록

각 단계 부록 B에 흩어진 항목을 한 표로 모았습니다. **①②③이 확정되기 전에는 용량·비용의 절대값이 성립하지 않습니다.**

| # | 항목 | 출처 | 결정 주체 | 상태 |
| --- | --- | --- | --- | --- |
| ① | MAU · DAU · 쿼터 소진율 | step6 ③ · step7 ① | 사업 | **미해결 · 선행 조건** |
| ② | 요청당 평균 처리 시간 (3초 가정) | step7 ② | S1 | 측정 대기 |
| ③ | 컨테이너당 동시 슬롯 (16 가정) | step3 ⑩ · step7 ③ | GPU·모델 확정 후 | 측정 대기 |
| ④ | VLM 콜드 스타트 vs 15초 SLA | step7 ④ | S4 | 측정 대기 |
| ⑤ | 상용 API 프로바이더 1차/2차 순서 | step6 ④ | AI | 미해결 |
| ⑥ | **처리 위탁 동의 범위** | step6 ⑤ | 법무 | **미해결 · 선행 조건** |
| ⑦ | `meta` 확장 필드(`provider`·`degraded`·`cached`·`runId`) 노출 위치 | step3 ⑦ · step6 ⑦ · step7 ⑧ | AI · 백엔드 | 미해결 |
| ⑧ | 객체 저장소 취득 주체 (URL vs 바이트) | step3 가 | AI | 결정 대기 |
| ⑨ | 지식 카드(KAG) 도입 여부 | step3 나 · step5 | AI · 기획 | 결정 대기 |
| ⑩ | CPU 오케스트레이터 (K8s / ECS) · 클라우드 사업자 | step7 ⑤⑥ | 인프라 | 미해결 |
| ⑪ | 알림 채널 · 온콜 | step7 ⑨ | 팀 | 미해결 |
| ⑫ | 계약 v3.1 갱신 · 정책 문서 §1-2·§6-1·§13-4 정정 | step7 ⑩ · 부록 C | AI | 대기 |
| ⑬ | 사전 생성 콘텐츠 분량 (간지 조합 · 계측 구간 수) | step6 ⑥ | AI · 기획 | 결정 대기 |
| ⑭ | L2 재생성률 가정 5% | step7 ⑪ | `moderation_event` 집계 | 측정 대기 |

---

## 6. 결론

### 6-1) 다섯 가지 근거

1. **부하 특성에 따라 서비스 분리**
    
    대화형 요청과 VLM·Job 요청의 자원 사용 방식이 달라 **동기·SSE·Job 기준으로 배포 단위를 분리**했습니다.
    
2. **모델 호출 최소화**
    
    86단계 중 **20개만 모델을 호출**하고, 계산·채점·파싱 등은 코드로 처리해 비용과 지연을 줄였습니다.
    
3. **비용 상한 구조 설계**
    
    토큰·동시성·큐·컨테이너 수를 단계적으로 제한하고, **오토스케일과 `max_containers`로 최대 비용을 통제**합니다.
    
4. **v1 범위 통제 + 확장성 확보**
    
    멀티에이전트·  pgvector 등은 우선 제외하되, **필요해질 때 기존 구조를 크게 바꾸지 않고 추가할 수 있도록 설계**했습니다.