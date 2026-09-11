작성일 : 2026년 09월 08일<br/>
수정일 : 2026년 09월 11일<br/>
작성자 : lena.cho, yuta.jeong

> **이 문서의 전제**
> 1. 정본 `[AI]-API-설계-문서.md`의 활성 API는 13개다. 이 중 `GET /jobs/{jobId}`는 조회 전용이고 대화 정리 위임 2개 API는 P14 한 흐름으로 묶이므로, 실제 생성 파이프라인은 **11종**이다.
> 2. **모델을 부르는 단계와 코드로 끝나는 단계를 같은 그림에 그린다.** 만세력 계산·발화 통계·랜드마크 계측·검증기는 GPU를 쓰지 않지만 파이프라인의 정식 단계다.
> 3. 단계 분리의 기준은 "쪼개면 빨라지는가"가 아니라 **"쪼개면 각각 따로 테스트·교체·재시도할 수 있는가"** 이다.
> 4. **AI 서버는 요청 간 상태를 프로세스에 두지 않으며(인스턴스 무상태), 데이터는 AI 전용 PostgreSQL을 정본으로 보유한다.** 백엔드 RDB는 조회하지 않고, 필요한 외부 데이터는 요청 본문으로 받는다. Job 상태·진행률·결과의 정본은 `ai_job`이며 Redis는 큐다. `pgvector`는 v1 미사용

---

## 목차

1. [멀티스텝 도입 판단과 전체 지도](#1-멀티스텝-도입-판단과-전체-지도)
2. [페르소나 파이프라인](#2-페르소나-파이프라인)
3. [비전 파이프라인](#3-비전-파이프라인)
4. [사주 파이프라인](#4-사주-파이프라인)
5. [대화 파이프라인](#5-대화-파이프라인)
6. [리포트 파이프라인](#6-리포트-파이프라인)
7. [대화 정리 위임 파이프라인](#7-대화-정리-위임-파이프라인)
8. [전체-모델·도구·프레임워크](#8-전체-모델도구프레임워크)
9. [기대 효과와 멀티스텝이 불필요한 구간](#9-기대-효과와-멀티스텝이-불필요한-구간)

---

## 1. 멀티스텝 도입 판단과 전체 지도

### 1-2) 활성 파이프라인 11종 요약
|   # | 파이프라인              | 엔드포인트                                               | 패턴        | 단계 수 · 결정적/모델    | 오케스트레이션                         |
| --: | ------------------ | --------------------------------------------------- | --------- | ---------------- | ------------------------------- |
|  P1 | 페르소나 빌드 (문답+요약 통합) | `POST /personas/{buildId}/build`                    | A · 동기    | 15 · 9/6         | LangGraph `persona_build_graph` |
| ~~P2~~ | ~~추가(되묻기) 질의응답 → 재요약~~ | ~~P1으로 통합~~ | — | — | — |
| ~~P3~~ | ~~가치관 특성 요약~~ | ~~P1으로 통합~~ | — | — | — |
|  P4 | 카카오톡 기반 말투 추출      | `POST /personas/{personaId}/style-extractions`      | **C · Job** | 6 · 5/1          | Job worker + 체인 1                    |
| ~~P5~~ | ~~대화 기반 특성 추출~~ | ~~`POST /personas/{personaId}/trait-extractions`~~ | ~~A · 동기~~ | ~~5 · 4/1~~ | ~~폐기됨~~ |
|  P6 | 대표 사진 정면 인식        | `POST /profile-images/{id}/verifications`           | A · 동기    | 7 · 6/1          | CV 파이프 + VLM 1                  |
|  P7 | 관상 분석              | `POST /face-analyses`                               | C · Job   | 5 · 3/2          | LangGraph `face_analysis_graph` |
|  P8 | 사주 분석              | `POST /saju-readings`                               | C · Job   | 7 · 6/1          | LangGraph `saju_reading_graph`  |
|  P9 | 연습 대화 (AI–User)    | `POST /practice-sessions/{id}/messages`             | A · 동기    | 5 · 4/1          | 단일 체인 + 가드                      |
| P10 | 시뮬레이션 (AI–AI)      | `POST /simulation-sessions/{id}/runs`               | B · SSE   | 7 · 6/1 (라운드 루프) | LangGraph 루프 + SSE              |
| P11 | 시뮬레이션 리포트          | `POST /simulation-sessions/{id}/reports`            | A · 동기    | 5 · 4/1          | 단일 체인 + 검증기                     |
| P12 | 관상 궁합 리포트          | `POST /face-compatibility-reports`                  | A · 동기    | 5 · 4/1          | 단일 체인 + 문단 검증                   |
| P13 | 사주 궁합 리포트          | `POST /saju-compatibility-reports`                  | A · 동기    | 5 · 4/1          | 단일 체인 + 문단 검증                   |
| P14 | 대화 정리 위임           | `.../exit-delegations/{id}/drafts` → `.../messages` | A · 동기 2회 | 8 · 6/2          | 2단 체인 · 사람 개입                   |


> **활성 11개 파이프라인의 전체 단계 75개 중 모델을 호출하는 단계는 18개(24%)**입니다. P2·P3은 P1의 내부 단계로 합산하고, 폐기된 P5는 제외했습니다.
> 나머지 57개(76%)는 계측·통계·규칙·검증으로 CPU에서 끝나며 모델 호출 비용이 없습니다.

### 1-3) 모든 파이프라인이 공유하는 3단 골격

```mermaid
flowchart LR
    IN["요청<br/>Pydantic 검증"] --> A["assembler<br/>입력 정규화 · 컨텍스트 조립<br/>결정적"]
    A --> D["결정적 엔진<br/>파싱 · 계측 · 계산 · 통계"]
    D --> M["agent · graph<br/>모델 추론"]
    M --> P["postprocessor<br/>스키마 강제 · 범위 절단 · ID 되붙임<br/>결정적"]
    P --> OUT["응답<br/>camelCase JSON"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class M model
    class A,D,P rule
```

| 단계              | 책임                                                 | 실패 시                             |
| --------------- | -------------------------------------------------- | -------------------------------- |
| `assembler`     | 경로 ID와 본문 ID 대조, 토큰 예산 내로 컨텍스트 축소, PII 마스킹         | `400` / `422` — 모델을 부르지 않고 즉시 반환 |
| 결정적 엔진          | 만세력·파싱·랜드마크 계측·통계, 모델 사용 X                         | 도메인 예외 → `422`                   |
| `agent · graph` | 프롬프트 렌더링, 구조화 출력 강제, 재시도·타임아웃                      | 타임아웃 → `504`, 서킷 오픈 → `503`      |
| `postprocessor` | 3문단 강제, 등급 1자 검증, 라벨 20자 절단, `observationCount` 범위 | **모델에 되묻지 않고 코드로 교정**            |

- 스키마 위반을 모델에 되묻지 않아 요청 횟수 줄였습니다.

---
### 1-4) 백엔드 연동 3패턴

파이프라인 내부를 보기 전에, **백엔드와 AI 서버가 어느 지점에서 만나는지** 3개 패턴으로 정리합니다.
AI 서버는 **요청 간 상태를 프로세스에 두지 않으며(인스턴스 무상태), 데이터는 AI 전용 PostgreSQL을 정본으로 보유합니다.** 백엔드 RDB는 AI가 직접 조회하지 않고 필요한 외부 데이터는 요청 본문으로 받습니다.

- 백엔드는 인증·인가·쿼터·리소스 ID 선발급을 담당 
- AI 서버는 전달받은 선발급 ID로 자기 스키마에 결과를 기록

#### 패턴 A · 동기 JSON — 페르소나 빌드 · 연습 대화 · 리포트

```mermaid
sequenceDiagram
    participant APP as 모바일 앱
    participant BE as 백엔드 · 채팅/페르소나
    participant AI as AI 추론 서버

    APP->>BE: POST /api/v1/practice/sessions/{id}/messages
    BE->>AI: POST /ai/api/v1/practice-sessions/{id}/messages<br/>memberId + targetId + messageId + userMessage
    Note over AI: ai_practice_chat 기록 · 15초 타임아웃<br/>회원·쿼터는 조회하지 않음
    AI-->>BE: sessionId · messageId · aiResponse · status · completedTurns
    BE->>BE: 메시지 저장 · 턴 +1 · AIModelRun 기록
    BE-->>APP: 응답 + quota 객체 동봉
```

#### 패턴 B · SSE 스트림 — 가상 소개팅

```mermaid
sequenceDiagram
    participant APP as 모바일 앱
    participant BE as 백엔드
    participant AI as AI 추론 서버

    APP->>BE: 가상 소개팅 시작 · S-ai-01
    BE->>BE: 쿼터 차감 · 하루 20대화 5명
    BE->>AI: POST /ai/api/v1/simulation-sessions/{id}/runs<br/>memberId + targetId
    AI-->>BE: 200 text/event-stream
    loop 8라운드 · 발화 16건
        AI-->>BE: event message · 완성 발화 1건
        BE->>BE: Spring 메시지 저장
        BE-->>APP: 말풍선 중계
    end
    Note over BE,APP: 30초 초과 시 백엔드가 대기 문구 전환
    AI-->>BE: event completed
    BE->>BE: 세션 ENDED 투영 · 보류/완료 상태 확정
    BE-->>APP: 완료
```


#### 패턴 C · 비동기 Job — 관상 · 사주 · 말투 추출

```mermaid
sequenceDiagram
    participant APP as 모바일 앱
    participant BE as 백엔드 · 분석
    participant AI as AI 추론 서버
    participant PUSH as 푸시

    APP->>BE: 비동기 분석 시작
    BE->>BE: 인증·쿼터 확인 · jobId/리소스 ID 선발급 · 입력 전처리
    BE->>AI: POST face-analyses | saju-readings | style-extractions<br/>jobId + resourceId + 최소 페이로드
    AI->>AI: ai_job QUEUED 기록 · worker 큐 등록
    AI-->>BE: JobHandleResponse 202<br/>jobId · resourceType · resourceId · QUEUED
    Note over AI: worker가 결정적 단계와 모델 단계를 실행하고 progress를 단조 증가시킴
    loop 진행률 폴링
        BE->>AI: GET /ai/api/v1/jobs/{jobId}
        AI-->>BE: status · progress · result 또는 error
        BE-->>APP: 진행률 · 99% 도달 시 취소 비활성
    end
    AI->>AI: 도메인 결과 기록/갱신 · ai_job COMPLETED
    AI-->>BE: COMPLETED · 전용 result 모델 반환
    BE->>BE: Spring 투영 갱신
    BE->>PUSH: 완료 알림
    PUSH-->>APP: 푸시
```

---

## 2. 페르소나 파이프라인

페르소나는 **문답(가치관)과 Spring이 전처리한 발화 배열(말투)이 역할을 나눠 하나의 페르소나 문서를 만드는** 구조입니다.

### 2-1) 페르소나 빌드 (온보딩 질의응답 + 특성 요약 통합)

`POST /ai/api/v1/personas/{buildId}/build` · 동기

```mermaid
flowchart LR
    IN["answer 1~200자"] --> V["입력 검증<br/>길이 · 경로 ID 대조"]
    V --> S["question_flow_service<br/>진행 규칙 상태기계<br/>10문항"]
    S --> J["qa_judge_agent<br/>답변 충실도 · 관련성 판정"]
    J --> D["decision_service<br/>4개 상태 확정"]
    D --> Q["next_question_validator<br/>문항 번호 · 중복 질문 차단"]
    Q --> OUT["decision · nextQuestion"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class J model
    class V,S,D,Q rule
```

| 단계       | 처리                                                                       | 성격                     | 산출물                        |
| -------- | ------------------------------------------------------------------------ | ---------------------- | -------------------------- |
| ① 검증     | 1~200자, `buildId` 대조                                                     | 결정적                    | 통과 또는 `422`                |
| ② 진행 규칙  | 다음 문항 번호 결정, 추가 질문 소진 여부 확인                                              | 결정적                    | `questionNo`, `isFollowup` |
| ③ 충실도 판정 | 답변이 질문과 무관한가 · 정보량이 충분한가                                                 | **LLM** `persona-qa@n` | 판정 라벨                      |
| ④ 상태 확정  | `QUESTION_READY` · `ANSWER_ACCEPTED` · `FOLLOWUP_REQUIRED` · `COMPLETED` | 결정적                    | `decision`                 |
| ⑤ 후처리    | 이미 물은 문항 재출제 차단                                                          | 결정적                    | `nextQuestion`             |

- `build_sessions.current_step`(1~10)이 어디까지 왔는지를, `build_items`가 단계별 질문·답변을 1행씩 보관합니다.
- 기본 10문항이며, 중도 이탈한 세션은 `IN_PROGRESS`로 남았다가 폐기됩니다.

### 2-2) 추가 가치관 질의응답 및 재응답 *(→ `build` 내부 흐름으로 통합)*

> ~~`build-answers`(FOLLOWUP 분기) → `build-summary`~~ → `build` 단일 엔드포인트 내부에서 처리

```mermaid
flowchart LR
    A["답변 판정<br/>FOLLOWUP_REQUIRED"] --> B["추가 질문 생성<br/>직전 답변의 빈 축을 겨냥"]
    B --> C["재답변 수집<br/>1회 한정"]
    C --> D{"2회차도 무관?"}
    D -- "예" --> E["다음 문항으로 이동<br/>결정적 · 모델 재호출 없음"]
    D -- "아니오" --> F["followup 수락"]
    E --> G["summary_step<br/>기본 + 추가 문답 병합"]
    F --> G
    G --> H["4축 재요약<br/>관계 속도 · 갈등 대처<br/>여가 성향 · 연락 빈도"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class B,H model
    class A,C,E,F,G rule
```

| 단계 | 처리 | 성격 | 비고 |
| --- | --- | --- | --- |
| ① 되묻기 판정 | 답변 무관·정보 부족 여부 | LLM | P1 ③과 동일 호출 재사용 |
| ② 추가 질문 생성 | 비어 있는 축을 겨냥한 1문항 | **LLM** `persona-qa@n` | 20자 내외 · 원 질문 반복 금지 |
| ③ 재답변 수집 | 1회 한정 | 결정적 | 2회차도 무관하면 **모델 호출 없이** 다음 문항 |
| ④ 병합 | `QuestionAnswer.followup`으로 원 문답에 종속 저장 | 결정적 | 문답 순서 보존 |
| ⑤ 재요약 | 기본 + 추가를 함께 넣어 4축 재산출 | **LLM** `persona-summary@n` | 추가 문답만 따로 요약하지 않음 |

### 2-3) 가치관 특성 요약 *(→ `build` 내부 흐름으로 통합)*

> ~~`POST /ai/api/v1/personas/{buildId}/build-summary`~~ → `build` 단일 엔드포인트 내부에서 처리

```mermaid
flowchart TB
    IN["문답 10건 + followup"] --> A["assembler<br/>문답 정규화 · PII 마스킹"]
    A --> B["persona_summary_agent<br/>4축 성향 요약"]
    A --> C["trait 후보 추출<br/>동일 호출의 구조화 출력"]
    B --> D["system_prompt_builder<br/>Persona.system_prompt 조립"]
    C --> E["trait_normalizer<br/>카테고리 30자 · 라벨 20자<br/>최대 5개 절단"]
    D --> F["저장 · 응답 조립<br/>응답은 personalitySummary만 반환"]
    E --> F

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class B,C model
    class A,D,E,F rule
```

| 단계 | 처리 | 성격 | 산출물 |
| --- | --- | --- | --- |
| ① 조립 | 문답 순서 고정, 실명·연락처 마스킹 | 결정적 | 프롬프트 변수 |
| ② 4축 요약 | 관계 속도 / 갈등 대처 / 여가 성향 / 연락 빈도 | **LLM** | `personalitySummary` |
| ③ 특성 후보 | 카테고리·라벨·관찰 횟수 | **LLM** (②와 1회 호출, 구조화 출력) | `traits[]` |
| ④ 시스템 프롬프트 조립 | 요약을 페르소나 지시문 템플릿에 주입 | 결정적 | `systemPrompt` |
| ⑤ 정규화 | 길이 절단, 중복 라벨 병합, 5개 초과분 폐기 | 결정적 | 저장 가능한 `traits` |

### 2-4) 카카오톡 기반 말투 추출

`POST /ai/api/v1/personas/{personaId}/style-extractions` · **비동기 Job 202**

```mermaid
flowchart LR
    IN["memberId · jobId<br/>sourceContentSha256<br/>utterances[] 최소 100건"] --> P1["요청·멱등 검증<br/>경로 personaId · Job ID · SHA-256"]
    P1 --> P2["발화 정규화·재마스킹<br/>각 1~500자<br/>Spring 전처리 결과 방어 검증"]
    P2 --> P3["style_stats_service<br/>길이 · 종결어미 · 이모지<br/>문장부호 · 자모 축약 빈도"]
    P3 --> P4["sampling_service<br/>층화 추출 최대 300건<br/>토큰 예산 제어"]
    P4 --> P5["style_profile_agent<br/>CommunicationStyle 생성"]
    P5 --> P6["원문 미암기 검증<br/>최장 공통 n-gram"]
    P6 --> OUT["ai_job.result<br/>CommunicationStyle<br/>persona.system_prompt 갱신"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class P5 model
    class P1,P2,P3,P4,P6 rule
```

| 단계 | 처리 | 성격 | 도구 |
| --- | --- | --- | --- |
| ① 요청·멱등 검증 | `personaId`, `memberId`, `jobId`, 64자 `sourceContentSha256` 확인 | 결정적 | Pydantic · idempotency guard |
| ② 정규화·재마스킹 | Spring이 보낸 내 발화 100건 이상, 각 1~500자 검증. PII를 방어적으로 한 번 더 마스킹 | 결정적 | `shared/privacy` |
| ③ 통계 | 평균 길이, 종결어미 top-k, 이모지율, 물음표·느낌표 비율 | 결정적 | `collections.Counter` |
| ④ 샘플링 | 길이 기준 층화 후 최대 **300건**만 선별 | 결정적 | 토큰 예산 계산기 |
| ⑤ 문체 판정 | `toneLabels`, `sentenceLength`, `emojiUsage` 생성 | **LLM** `style-profile@n` | `CommunicationStyle` 구조화 출력 |
| ⑥ 미암기 검증·저장 | 연속 일치 어절 검사 후 `persona.system_prompt`와 `ai_job.result` 갱신 | 결정적 | n-gram 비교 |

- 카카오톡 파일 파싱·내 발화 분리·1차 마스킹은 Spring 책임이다. AI 서버는 `utterances[]`만 받고 **원문 txt와 발화 배열을 저장하지 않는다.**
- 즉시 응답은 `JobHandleResponse` 202이며 결과는 `GET /jobs/{jobId}`의 `result`에서 조회한다.

### ~~2-5) 대화 기반 특성 추출~~ *(폐기됨)*

> ~~`POST /ai/api/v1/personas/{personaId}/trait-extractions`~~ — API 정본에서 폐기됨. trait-extractions 엔드포인트가 삭제되었으므로 이 파이프라인은 더 이상 존재하지 않음.

### 2-6) 구현 · 의사코드 · 병목

- 사용 도구: Pydantic 검증 · 멱등 가드 · PII 재마스킹 · 빈도 통계 · 층화 샘플링 · n-gram 미암기 검증

```python
# src/features/persona/style/services/style_extract_service.py
async def submit_style_job(req: StyleExtractionRequest, persona_id: int) -> JobHandleResponse:
    await idempotency_guard.check(
        job_id=req.job_id,
        resource_id=persona_id,
        source_hash=req.source_content_sha256,
    )
    await jobs.enqueue(
        job_id=req.job_id,
        resource_type="STYLE_EXTRACTION",
        resource_id=persona_id,
        payload=req,
    )
    return JobHandleResponse(
        job_id=req.job_id,
        resource_type="STYLE_EXTRACTION",
        resource_id=persona_id,
        status="QUEUED",
    )


async def process_style_job(req: StyleExtractionRequest, persona_id: int) -> CommunicationStyle:
    # 파일 파싱과 내 발화 분리는 Spring에서 끝난다. AI는 방어적 재마스킹부터 수행한다.
    masked = [pii_masker.mask(normalize(u)) for u in req.utterances]
    stats = style_stats(masked)
    samples = stratified_sample(masked, n=min(300, len(masked)), budget_tokens=TOKEN_BUDGET)

    # 모델 호출 1회
    profile = await model.generate(
        prompt_id="style-profile@3",
        variables={"stats": stats.as_prompt(), "samples": "\n".join(samples)},
        schema=CommunicationStyle,
        max_tokens=800,
        timeout_s=12.0,
    )

    # 생성문이 발화를 그대로 복창하면 결과를 반려한다.
    if longest_common_ngram(profile.model_dump_json(), masked) > NGRAM_LIMIT:
        profile = strip_verbatim(profile)

    # req.utterances는 Job 처리 후 저장·로깅하지 않는다.
    await personas.apply_communication_style(persona_id, profile)
    return profile
```

---

## 3. 비전 파이프라인
### 3-1) 대표 사진 정면 인식 · 관상 파이프라인의 입력 게이트

`POST /ai/api/v1/profile-images/{profileImageId}/verifications` · 동기

```mermaid
flowchart LR
    IN["단기 서명 URL"] --> S1["image_fetcher<br/>스트림 취득 · EXIF 회전 보정"]
    S1 --> S2["선 리사이즈 후 디코딩<br/>모델 입력 해상도"]
    S2 --> S3["얼굴 검출<br/>MediaPipe FaceMesh"]
    S3 --> S4["자세 추정<br/>랜드마크 → solvePnP<br/>yaw · pitch · roll"]
    S4 --> S5["가림 · 품질 판정<br/>라플라시안 분산 · 히스토그램"]
    S5 --> S6["VLM 보조 판정<br/>선글라스 · 마스크 · AI 생성 이미지"]
    S6 --> S7["임계값 규칙<br/>각도 15도 초과 → 실패"]
    S7 --> OUT["isFrontal · confidence<br/>reasonCode"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class S6 model
    class S1,S2,S3,S4,S5,S7 rule
```

| 단계      | 처리                           | 성격                       | 도구                 | 비정면 판정 사유 (`reason`) |
| ------- | ---------------------------- | ------------------------ | ------------------ | -------------------- |
| ① 취득    | 서명 URL 스트림, EXIF 회전 보정       | 결정적                      | httpx · Pillow     | 이미지 취득 실패            |
| ② 전처리   | **모델 입력 해상도로 선 리사이즈 후 디코딩**  | 결정적                      | Pillow draft 모드    | —                    |
| ③ 얼굴 검출 | 468 랜드마크, 다중 얼굴 시 최대 면적 1개   | 결정적 CV                   | MediaPipe FaceMesh | 얼굴을 찾지 못함            |
| ④ 자세 추정 | 랜드마크 6점 → PnP로 head pose 3축  | 결정적 CV                   | OpenCV `solvePnP`  | 얼굴 각도 15° 초과         |
| ⑤ 품질    | 흐림(라플라시안 분산) · 밝기(히스토그램 평균)  | 결정적 CV                   | OpenCV             | 밝기·화질 미달             |
| ⑥ 보조 판정 | 모자·선글라스·마스크 가림, AI 생성 이미지 여부 | **VLM** `face-frontal@n` | Qwen3-VL 8B        | 모자·선글라스·마스크 가림       |
| ⑦ 규칙 판정 | 임계값 조합으로 최종 `isFrontal` 확정   | 결정적                      | 규칙 표               | —                    |

- 결과는 동기 응답(`profileImageId`, `isFrontal`, `confidence`, `reasonCode`, `reason`)으로만 반환하며 **AI DB에는 저장하지 않는다.** Spring이 필요한 상태를 관리한다.
- 검사에 쓴 원본과 중간 계측값도 저장하지 않는다.
- 알고리즘 + VLM 결합 방식
- 랜드마크와 기하 계산으로 먼저 거르고, **모호한 케이스(가림·AI 생성)만 VLM으로 넘깁니다.**
### 3-2) 관상 분석

`POST /ai/api/v1/face-analyses` · 비동기 Job

```mermaid
flowchart LR
    IN["memberId · analysisId · jobId<br/>profileImageId · measurementSchemaVersion<br/>measurements"] --> A["요청·멱등 검증<br/>ID · 스키마 버전"]
    A --> B["measurement_validator<br/>허용 키 · 범위 · 필수값"]
    B --> C["face_interpret_agent<br/>계측값 해석"]
    C --> D["face_summary_agent<br/>요약 문장 생성"]
    D --> E["후처리·저장<br/>FaceAnalysisResult<br/>ai_job COMPLETED"]
    E --> OUT["GET /jobs/{jobId}<br/>result: FaceAnalysisResult"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class C,D model
    class A,B,E rule
```

| # | 단계 | 처리 | 성격 | 진행률 |
| --: | --- | --- | --- | ---: |
| ① | 요청·멱등 검증 | 경로/본문 ID, `jobId`, `measurementSchemaVersion` 확인 | 결정적 | 10% |
| ② | 계측값 검증 | `measurements` 허용 키·범위·필수값 검증 | 결정적 | 30% |
| ③ | 해석 | 계측값을 관상 해석 초안으로 변환 | **LLM** `face-interpret@n` | 70% |
| ④ | 요약 | 사용자에게 보여 줄 한 문단 요약 생성 | **LLM** `face-summary@n` | 90% |
| ⑤ | 후처리·저장 | `FaceAnalysisResult` 강제, 결과 저장, Job 완료 | 결정적 | 100% |

- `FaceAnalysisRequest`는 `measurements`를 필수로 받는다. 이미지 취득·랜드마크·VLM 계측은 이 엔드포인트의 입력 전 단계이며 `imageKey` 분기는 없다.
- `face_analysis_result`는 `summary` 한 컬럼만 저장한다.
- `ai_job.result`는 `FaceAnalysisResult` 전용 모델을 담는다.
- 요청의 계측값은 처리 중 메모리에서만 사용하며 DB·로그·캐시에 저장하지 않는다.

### 3-3) 구현 · 의사코드 — `face_analysis_graph`

- 사용 도구: Pydantic 검증 · 계측 스키마 검증기 · LangGraph 진행률/재시도

```python
# src/features/face/graphs/face_analysis_graph.py
def build_face_analysis_graph() -> StateGraph:
    g = StateGraph(FaceAnalysisState)

    g.add_node("validate",  measurement_validate_node)  # ② 범위 검증 progress 30
    g.add_node("interpret", interpretation_node)         # ③ 해석 LLM progress 70
    g.add_node("summarize", summary_node)                # ④ 요약 LLM progress 90
    g.add_node("finalize",  finalize_node)               # ⑤ 저장·완료 progress 100

    g.add_edge("validate", "interpret")
    g.add_edge("interpret", "summarize")
    g.add_edge("summarize", "finalize")
    g.set_entry_point("validate")
    return g.compile()
```

| 그래프로 얻는 것 | 설명                                                               |
| --------- | ---------------------------------------------------------------- |
| 진행률       | 노드 경계마다 `ai_job.progress`를 단조 증가시킨다. `GET /jobs/{jobId}`에는 `status`와 `progress`를 반환한다 |
| 부분 재시도    | 일시적인 모델 오류는 해당 해석/요약 노드만 1회 재시도한다 |
| 취소        | 노드 경계에서 취소 신호를 확인. 사용자가 99% 전에 취소하면 다음 노드로 넘어가지 않음               |
| 관측        | LangSmith 트레이스의 span이 노드 단위라 병목 노드가 바로 드러남                       |

---

## 4. 사주 파이프라인
### 4-1) 사주 분석

`POST /ai/api/v1/saju-readings` · 비동기

```mermaid
flowchart LR
    IN["생년월일 · 출생시각<br/>성별 · 양력/음력"] --> S1["입력 정규화<br/>음력→양력 · 윤달 처리<br/>시각 null 허용"]
    S1 --> S2["manseryeok_service<br/>절기 기준 간지 변환<br/>년 · 월 · 일 · 시주"]
    S2 --> S3["element_balance_service<br/>오행 분포 집계<br/>일간 · 십신 산출"]
    S3 --> S4["프롬프트 조립<br/>간지 · 오행 · 성별"]
    S4 --> S5["saju_reading_agent<br/>일주 요약 · 오늘/올해 운세<br/>오행 밸런스 · 연애 스타일"]
    S5 --> S6["검증기<br/>스키마 · 단정 표현 차단"]
    S6 --> OUT["summary · detailResult"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class S5 model
    class S1,S2,S3,S4,S6 rule
```

| 단계 | 처리 | 성격 | 산출물 |
| --- | --- | --- | --- |
| ① 정규화 | `birthTime` null 허용, 표준 일시로 변환 · 요청 스냅샷을 `saju_analysis.input_snapshot`에 보존 | 결정적 | 표준 일시 |
| ② 간지 변환 | **절기 기준 월주**, 야자시 처리, 시각 미상 시 시주 제외 | 결정적 · 수 ms | `pillars` 4주 |
| ③ 오행 집계 | 천간·지지 → 오행 5분류 카운트, `dayMaster` 산출 | 결정적 | `elements`, `dayMaster` |
| ④ 조립 | 간지 문자열 + 오행 분포를 프롬프트 변수로 | 결정적 | 프롬프트 |
| ⑤ 풀이 생성 | 일주 요약 / 오늘의 운세 / 올해의 운세 / 오행 밸런스 / 연애 스타일 | **LLM** `saju-narrate@n` | 서술문 |
| ⑥ 검증 | 스키마, 단정적 예언 표현 차단, 문단 길이 | 결정적 | 교정된 본문 |
| ⑦ 결과 반환 | `JobStatusResponse.result` | 결정적 | `SajuReadingResult` |

- 간지 4주·일간·오행 분포는 `saju_analysis_result.detail_result`(JSON)에 저장
- 사람이 읽는 풀이문은 `summary`에 저장
- 요청 시점의 생년월일시·성별은 `saju_analysis.input_snapshot`에 그대로 보존 
	- 재시도 시 확인 후 저장값 불러오기 가능
-  생년월일시는 **간지로 변환된 뒤** 모델에 전달됩니다. 
	- 원본 생년월일이 프롬프트에 들어가지 않으므로 상용 API 폴백 시에도 식별 위험이 낮습니다.

### 4-2) 구현 · 의사코드

- 사용도구 :  만세력 간지 테이블 · 절기 계산 · 오행 분포 집계 

```python
# src/features/saju/reading/services/saju_reading_service.py
class SajuReadingService:
    def __init__(
        self,
        calculator: ManseryeokCalculator,    # ② 결정적
        balancer: ElementBalanceService,     # ③ 결정적
        model: ModelClient,                  # ⑤ 모델 포트
        postprocessor: SajuResultPostprocessor,  # ⑥ 결정적
        jobs: JobQueue,
    ) -> None: ...

    async def run(self, req: SajuReadingRequest, job_id: str) -> SajuReadingResult:
        # ① 입력 정규화 — 음/양력, 윤달, 시각 미상
        birth = normalize_birth(req.birth_date, req.birth_time, req.calendar_type)
        await self.jobs.update_progress(job_id, 10)

        # ②③ 결정적 계산 — 수 ms, 비용 0, 같은 입력에 같은 출력
        pillars = self.calculator.compute(birth)          # 절기 기준 월주, 야자시 처리
        elements = self.balancer.distribute(pillars)      # 오행 분포 · 일간
        await self.jobs.update_progress(job_id, 40)

        # ④⑤ 조립 후 모델 1회 호출
        draft = await self.model.generate(
            prompt_id="saju-narrate@2",
            variables={
                "pillars": pillars.as_prompt(),
                "day_master": elements.day_master.as_prompt(),
                "elements": elements.as_prompt(),
                "gender": req.gender,
                "birth_time_known": str(birth.time_known),
            },
            schema=SajuNarrationDraft,
            max_tokens=1200,
            timeout_s=25.0,
        )
        await self.jobs.update_progress(job_id, 90)

        # ⑥⑦ 후처리 — 스키마 강제, ID 되붙임
        return self.postprocessor.finalize(req, pillars, elements, draft)
```

---

## 5. 대화 파이프라인
### 5-1) 연습 대화 AI–User

`POST /ai/api/v1/practice-sessions/{sessionId}/messages` · 동기

```mermaid
flowchart LR
    IN["memberId · targetId · messageId<br/>userMessage 1~500자"] --> A["retry_guard_service<br/>messageId 중복 생성 차단"]
    A --> B["컨텍스트 조립<br/>targetId 페르소나<br/>AI DB의 최근 대화"]
    B --> C["practice_reply_agent<br/>상대 페르소나 1턴 응답"]
    C --> D["safety_guard<br/>페르소나 이탈 · 금칙 표현"]
    D --> E["후처리<br/>길이 · ID 되붙임"]
    E --> OUT["aiResponse · status"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class C model
    class A,B,D,E rule
```

| 단계       | 처리                                      | 성격                   | 비고               |
| -------- | --------------------------------------- | -------------------- | ---------------- |
| ① 재시도 가드 | 같은 `messageId`로 두 번 오면 최초 결과 재사용   | 결정적                  | 쿼터·중복 생성 방지      |
| ② 조립     | **system 지시문 + 페르소나 문서를 템플릿으로 고정**      | 결정적                  | 프롬프트 캐싱 대상 (B10) |
| ③ 생성     | 상대 페르소나로서 1턴 응답                         | **LLM** `practice@n` | 토큰 스트리밍          |
| ④ 안전 검사  | 페르소나에 근거 없는 사실 진술 차단                    | 결정적 + 규칙             | 정성 지표 P4(귀속 정확성) |
| ⑤ 후처리    | 길이 제한, `messageId`·`sessionId`·`completedTurns` 되붙임 | 결정적                  | —                |

- 매 턴 동일한 지시문·페르소나 문서를 재전송하는 대신 프리픽스를 고정해 프롬프트 캐싱 대상으로 만들었습니다. 
- 최대 20턴이며 실패한 요청은 턴을 소진하지 않는다. 폐기된 `trait-extractions` 후속 호출은 없다.

### 5-2) 시뮬레이션 AI–AI

`POST /ai/api/v1/simulation-sessions/{sessionId}/runs` · SSE

```mermaid
flowchart TB
    IN["memberId + targetId"] --> A["assembler<br/>두 페르소나 문서 조립"]
    A --> L{"고정 라운드 루프<br/>8라운드 · 발화 16건"}
    L --> C["turn_planner<br/>화자 전환 · 주제 전개<br/>결정적 규칙 + 상태"]
    C --> D["utterance_generator<br/>persona_speaker_agent"]
    D --> E["message_buffer_service<br/>토큰 스트림 → 발화 1건 버퍼링"]
    E --> F["80자 제한 · 안전 검사"]
    F --> G["sse_publisher<br/>message 이벤트 1건"]
    G --> H["termination_checker<br/>8라운드 도달 판정"]
    H -- "미도달" --> L
    H -- "도달" --> I["completed 이벤트 · 연결 종료"]

    X["cancellation_service<br/>연결 종료 → LLM 취소 전파"] -.-> D

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class D model
    class A,C,E,F,G,H,I,X rule
```

| 단계 | 처리 | 성격 | 비고 |
| --- | --- | --- | --- |
| ① 조립 | 두 페르소나 시스템 프롬프트를 각각 고정 | 결정적 | 라운드 전체에서 재사용 |
| ② 턴 계획 | 화자 전환, 주제 전개 단계 | 결정적 규칙 + 상태 | LangGraph state |
| ③ 발화 생성 | 화자 페르소나로 1발화 | **LLM** `simulation@n` | 라운드당 2회 |
| ④ 버퍼링 | 토큰 → **완성 발화 단위**로 모음 | 결정적 | 반쪽 문장을 내보내지 않음 |
| ⑤ 발행 | `message` 이벤트 1건 | 결정적 | Spring이 즉시 RDB 저장 |
| ⑥ 종료 판정 | 서버 정책의 8라운드 도달 | 결정적 | `completed` 발행 |
| ⑦ 취소 전파 | 연결 종료 → 진행 중 LLM 요청 취소 | 결정적 | **사용자가 취소했는데 GPU가 계속 도는 것을 막음** |

- 발화 단위로 끊어 완성된 것부터 내보내며 **AI DB에는 저장하지 않는다.** Spring이 수신한 메시지를 저장한다.
- 중간에 끊겨도 Spring에 도달한 대화는 남고 Spring이 세션 상태를 마감한다.

> 정본 요청에는 `maxRounds`가 없다. 현재 8라운드는 서버 정책 상수이며 변경 시 설정과 종료 조건을 함께 검증한다.

### 5-3) 구현 · 의사코드 · 병목

- 사용 도구 : 발화 단위 버퍼(`BufferedEmitter`) · 취소 스코프 · 턴 플래너 · 안전 검사 

```python
# src/features/conversation/simulation/services/run_service.py
async def run_simulation(req: SimulationRequest, session_id: int) -> AsyncIterator[ServerSentEvent]:
    state = SimulationState(member_id=req.member_id, target_id=req.target_id)

    async with cancel_scope() as scope:                 # 연결 종료 → LLM 요청까지 취소 전파
        for round_no in range(1, SIMULATION_ROUNDS + 1):  # 현재 정책: 8라운드
            for speaker in ("MY_PERSONA", "TARGET_PERSONA"):
                plan = turn_planner.next(state, speaker)          # 결정적 — 화자 · 주제 전개

                buf = BufferedEmitter(max_chars=80)               # 토큰 → 발화 1건
                async for token in model.stream(
                    prompt_id="simulation@3",
                    variables=plan.as_variables(),
                    max_tokens=160,
                ):
                    if scope.cancelled:
                        return                                     # 완성된 발화까지만 발행됨
                    buf.push(token)

                text = safety_guard(buf.flush())                   # 결정적 후처리
                state.append(speaker, text)
                yield sse("message", SimulationMessageEvent(
                    session_id=session_id, message=text, status="RUNNING",
                ))

            if termination_checker.should_stop(state, round_no):   # 결정적
                break

    yield sse("completed", SimulationCompletedEvent(
        session_id=session_id, message=None, status="ENDED",
    ))
```

---

## 6. 리포트 파이프라인군 

> 한 번 생성했던 문장을 재생성하지 않는 것을 목표로 함
### 6-1) 시뮬레이션 리포트 

`POST /ai/api/v1/simulation-sessions/{sessionId}/reports` · 동기

```mermaid
flowchart LR
    IN["memberId · message"] --> A["입력 검증<br/>sessionId 경로 · 빈 문자열 차단"]
    A --> B["정본 확인<br/>sessionId single-flight"]
    B --> C["simulation_report_agent<br/>점수 · 4축 등급 · 요약"]
    C --> D["정수 점수·등급 검증<br/>0~100 · 허용 등급"]
    D --> E["ai_simulation_report 저장<br/>본문은 AI DB 정본"]
    E --> OUT["reportId · status<br/>실패 시 reason"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class C model
    class A,B,D,E rule
```

| 단계 | 처리 | 성격 | 비고 |
| --- | --- | --- | --- |
| ① 입력 검증 | `memberId`와 `message` 필수, 빈 본문 차단 | 결정적 | 요청에 `reportId`나 대화 배열은 없음 |
| ② 정본 가드 | `session_id` 기준 single-flight | 결정적 | 동시 POST를 한 번만 문장화 |
| ③ 채점·요약 | 종합 점수 + 대화 호흡·질문 주고받기·호감 표현·주도권 균형 | **LLM** `sim-report@n` | 구조화 출력 |
| ④ 결과 검증 | 점수는 정수 0~100, 등급은 허용 집합으로 제한 | 결정적 | 모델 재호출 없음 |
| ⑤ 저장·응답 | 전체 리포트는 AI DB에 저장하고 상태 응답만 반환 | 결정적 | `reportId`, `status`, `reason` |

- 성공 응답에 전체 점수·등급·본문을 노출하지 않는다. 1회 생성, 재조회 O / 재생성 X.
### 6-2) 관상 · 사주 궁합 리포트

`POST /ai/api/v1/face-compatibility-reports` · 동기
`POST /ai/api/v1/saju-compatibility-reports` · 동기

```mermaid
flowchart LR
    IN["compatibilityId<br/>최초 1회 members 정확히 2명"] --> A["정본 가드<br/>compatibilityId single-flight"]
    A --> B["members 검증·복원<br/>관상: resultId+계측<br/>사주: readingId+pillars"]
    B --> C["compatibility_score_service<br/>AI 서버에서 정수 score 산출"]
    C --> D["compat_report_agent<br/>도메인별 설명 생성"]
    D --> E["응답 스키마 검증·저장"]
    E --> OUT["compatibilityId · score<br/>관상: strengths/friction/advice<br/>사주: fiveElementBasis/relationshipPattern/caution"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class D model
    class A,B,C,E rule
```

| 단계 | 처리 | 성격 | 담당 |
| --- | --- | --- | --- |
| ① 정본 가드 | `compatibilityId`로 기존 결과 조회 · single-flight | 결정적 | AI |
| ② 입력 검증·복원 | 최초 요청은 전용 `members` 모델 2명 필수, 재생성은 AI DB의 저장 입력 재사용 | 결정적 | AI |
| ③ 채점 | 두 사람의 계측/간지 근거로 정수 `score` 산출 | 결정적 | AI |
| ④ 문장화 | 관상 또는 사주 응답 필드에 맞는 설명 생성 | **LLM** `compat-report@n` | AI |
| ⑤ 검증·저장 | 0~100 및 필수 문자열 검증 후 도메인 테이블 저장 | 결정적 | AI |

- 정본: `face_compatibility` · `saju_compatibility` 
- 동시 POST는 애플리케이션 single-flight로 한 번만 통과
- 두 엔드포인트는 동기 200이며 `jobId`를 사용하지 않는다.
- `score`와 도메인별 설명은 응답하고 `detail_report`(관상) · `detail_result`(사주)에 저장한다.

### 6-3) 구현 · 의사코드

- 사용 도구: 정본 가드(single-flight) · 전용 members 검증 · 정수 점수 정규화 · 도메인별 응답 스키마 검증기

```python
# src/features/compatibility/postprocessors/result_validator.py
def finalize_compatibility(kind: str, compatibility_id: int, draft: CompatDraft):
    payload = draft.model_dump()
    payload["compatibility_id"] = compatibility_id
    payload["score"] = clamp(round(payload["score"]), 0, 100)

    response_model = (
        FaceCompatibilityResponse
        if kind == "face"
        else SajuCompatibilityResponse
    )
    return response_model.model_validate(payload)
```

---

## 7. 대화 정리 위임 파이프라인 

### 7-1) 대화 정리 위임

`POST .../exit-delegations/{delegationId}/drafts` → `POST .../messages` · 동기 2회(유저 확인 분기)

```mermaid
flowchart TB
    subgraph D1["1단 · 초안 생성"]
        direction LR
        A1["requesterMemberId · endType<br/>recentMessages 1~20건 검증"] --> A2["pii_masker"]
        A2 --> A3["exit_draft_agent<br/>선택한 endType의 초안 3건"]
        A3 --> A4["draft_diversity_service<br/>문장 다양성 검증<br/>endingMessages 저장"]
    end

    A4 --> H["사용자 선택<br/>미리보기 → 정리 시작"]

    subgraph D2["2단 · 발신 문장"]
        direction LR
        B1["memberId · targetId · endType<br/>recentMessages · endingMessages"] --> B2["exit_message_agent<br/>실제 발신 문장 1건"]
        B2 --> B3["safety_guard_service<br/>비난 · 인신공격 차단"]
        B3 --> B4["응답 조립<br/>messageId · status<br/>endTurns · endReason"]
    end

    H --> D2
    D2 --> OUT["roomId · messageId · aiResponse<br/>status · endTurns · endReason"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class A3,B2 model
    class A1,A2,A4,B1,B3,B4,H rule
```

| 단계 | 처리 | 성격 | 비고 |
| --- | --- | --- | --- |
| ① 입력 검증 | `requesterMemberId`, `endType`, `recentMessages` 1~20건 | 결정적 | `GENTLE` / `DIRECT` / `CASUAL` |
| ② 마스킹 | 실명·연락처 | 결정적 | — |
| ③ 초안 3건 | 선택한 `endType`에 맞는 3건 생성 | **LLM** `exit-draft@n` | 1회 호출 · 3건 동시 생성 |
| ④ 다양성 검증·저장 | 3건이 실질적으로 다른지 검증 후 `ending_messages` 저장 | 결정적 | 유사도 임계 초과 시 1회 재생성 |
| ⑤ **사용자 선택** | 미리보기 후 선택한 초안을 `endingMessages`로 전달 | 사람 | 두 번째 요청도 `endType`, `recentMessages` 포함 |
| ⑥ 발신 문장 | 전달된 `endingMessages` + 최근 이력 기반 최종 1건 | **LLM** `exit-message@n` | — |
| ⑦ 안전 검사 | 비난·인신공격·협박 표현 차단 | 결정적 + 규칙 | **실제로 상대에게 발신되는 문장** |
| ⑧ 응답 조립 | `roomId`, `messageId`, `aiResponse`, `status`, `endTurns`, `endReason` | 결정적 | 정본 응답 모델 강제 |

---

### 7-2) 구현 · 병목

- 사용 도구 — Pydantic enum/길이 검증 · PII 마스킹 · 유사도 기반 다양성 검사 · 응답 스키마 검증

| 병목 · 위험 | 발생 단계 | 대응 |
| --- | --- | --- |
| 되돌릴 수 없는 발신 | ⑥⑦ | 초안과 발신을 **다른 요청으로 분리**. 사이에 사용자 확인이 들어감 |
| 초안 3건이 사실상 같음 | ④ | 유사도 임계 초과 시 **1회만** 재생성. 무한 재시도 없음 |
| 안전 위반 문장 | ⑦ | 비난·인신공격·협박 표현을 결정적 규칙으로 차단 |
| 상태 오염 | ⑧ | `status`, `endTurns`, `endReason`만 정본 응답에 포함하고 Spring이 채팅 상태를 결정 |


---

## 8. 전체 — 모델·도구·프레임워크

### 8-1) 오케스트레이션 프레임워크

| 후보 | 적용 대상 | 선택 여부 | 이유 |
| --- | --- | --- | --- |
| **LangGraph** | P1, P7, P8, P10 — 상태·분기·루프가 있는 4종 | **채택** | 되묻기 분기, 라운드 루프, Job 단계별 진행률이 전부 **상태 전이**다. 노드 단위로 재시도·취소를 걸 수 있고, 노드 하나가 곧 진행률 1구간이 된다 |
| **LangChain (LCEL · structured output chain)** | P4, P6, P9, P11~P14 — 단일 호출 7종 | **채택** | 프롬프트 렌더 → 호출 → JSON Schema 파싱까지가 전부. 그래프로 감쌀 이유가 없다 |
| **LangSmith** | 전 파이프라인 | **채택** | 단계별 소요 시간·토큰이 트레이스에 그대로 남아 병목 판별(step2 §2-1)의 1차 도구가 된다 |
| 직접 배선 (async 함수 조합) | — | 부분 채택 | 결정적 구간(파싱·계측·통계)은 프레임워크에 올리지 않는다. **모델을 안 부르는 코드에 체인 추상화를 씌우면 스택트레이스만 깊어진다** |
| AutoGen · CrewAI 류 멀티에이전트 | P10 후보 | **미채택** | 시뮬레이션은 화자 2명이 교대하는 **고정 루프**다. 에이전트가 런타임에 역할·도구를 스스로 고를 필요가 없고, 자율성이 늘수록 8라운드·80자 제약을 지키기 어려워진다 |
| MCP | 도구 호출 전반 | **미채택** | 우리 코드가 컴파일 타임에 정해진 호출만 수행한다. 도구 발견이 필요 없고 계약 1벌을 더 얹게 된다 (자세한 근거는 `[AI]-표준화된-도구-통합-및-외부-API-활용-설계.md` §2) |

### 8-2) 모델

| 계층 | 용도 | 후보 | 배치 |
| --- | --- | --- | --- |
| **LLM · API** | 폴백 · 품질 비교 | GLM 4.7 / 5.3 Flash, Qwen3.7 Flash, Gemini 2.5 Flash Lite | 마스킹 페이로드 한정 |
| **LLM · Open** | 자체 서빙 기본 | Qwen 3.5 (4B, 3B), Deepseek V4 Flash, GLM | vLLM · GPU |
| **Vision · 정면 인식** | 랜드마크·자세 추정 | **MediaPipe FaceMesh** (Open) | CPU · `ai-api` 인프로세스 |
| **Vision · 관상 계측** | `FaceAnalysisRequest.measurements` 생성 전처리 | Qwen3-VL 8B Instruct (API) / Qwen-VL-Instruct 8B, Gemma 3 27B (Open) | **API 입력 전 내부 처리 · 상용 API 금지** |


### 8-3) 결정적 도구 - 알고리즘

| 도구 | 대체한 모델 작업 | 사용 파이프라인 | 효과 |
| --- | --- | --- | --- |
| 만세력 간지 테이블 · 절기 계산 | "생년월일로 사주 팔자를 뽑아줘" | P8 | 같은 입력에 **항상 같은 간지** · 수 ms · 비용 0 |
| 오행 분포 집계 | "오행 균형을 계산해줘" | P8, P12·P13 입력 | 재현 가능 · 검증 가능 |
| 궁합 점수 규칙 | "두 사람의 궁합 점수를 매겨줘" | P12, P13 (**AI 서버**) | 정수 점수를 재현 가능하게 산출 |
| 발화 배열 검증·PII 재마스킹 | "파일에서 내 발화를 골라줘" | P4 | Spring 전처리 결과만 받아 원문 파일의 AI 유입을 차단 |
| 빈도 통계 (`Counter`) | "말투 특징을 통계로 알려줘" | P4 | 정성 지표 P2 측정에 그대로 재사용 |
| 층화 샘플링 · 토큰 예산 계산기 | — | P4 | 모델 입력을 **300건으로 상한** |
| MediaPipe FaceMesh 468 랜드마크 | "얼굴이 정면인지 봐줘" | P6 | GPU 도달 요청 수 감소 |
| OpenCV `solvePnP` head pose | "고개가 얼마나 돌아갔어?" | P6 | 15° 임계값을 **수치로** 판정 |
| 라플라시안 분산 · 히스토그램 | "사진이 흐린지 봐줘" | P6 | 재현 가능한 품질 게이트 |
| 기하 계측 (비율 계산) | "얼굴형과 이마 비율을 알려줘" | P7 입력 전처리 | 같은 사진 → 같은 계측값 |
| n-gram 최장 공통 부분 비교 | "원문을 외워서 뱉지는 않았지?" | P4 | 정성 지표 P3(원문 미암기) 자동 판정 |
| 응답·등급 검증기 | "형식이 틀렸으니 다시 답해줘" | P1, P11~P14 | **요청 1건이 호출 2~3건으로 증폭되는 것을 차단** |
| 유사도 기반 다양성 검사 | "초안 3개가 서로 다른지 봐줘" | P14 | 재생성 1회 상한 |
| PII 마스킹 정규식 | — | 전 파이프라인 | 상용 API 폴백 시 전송 가능 등급으로 낮춤 |

---

## 9. 기대 효과와 멀티스텝이 불필요한 구간

### 9-1) 멀티스텝 도입으로 얻는 것

| 이점 | 구체적 근거 | 관련 서비스 요구 |
| --- | --- | --- |
| **비용** | 활성 75단계 중 모델 호출 18개(24%). 만세력·통계·계측·검증이 GPU 밖에서 끝남 | 모든 AI 기능 무료 · 일일 한도로만 제어 |
| **재현성** | 같은 생년월일 → 같은 간지, 같은 사진 → 같은 계측값 | 정성 지표 "재현성", "관상 계측 안정성" |
| **체감 지연** | 발화 단위 SSE, 노드 단위 진행률 | 라운드당 4~8초 · 첫 반응까지의 침묵이 이탈을 만듦 |
| **부분 재시도** | 일시적 오류가 난 해석·요약 노드만 재실행 | Job 실패 시 전체 흐름을 처음부터 다시 쓰지 않음 |
| **개인정보** | 발화는 Spring 마스킹 후 전달하고 얼굴 계측값은 저장·캐시하지 않음 | 원본 미저장 · 외부 전송 경계 강제 |
| **테스트** | 결정적 단계는 모델 mock 없이 ms 단위 테스트 | 프롬프트 수정 시 회귀 범위가 해당 `agents/`로 한정 |
| **교체 가능성** | 만세력 라이브러리 교체가 LLM 평가와 무관 | 모듈 경계 = 파이프라인 단계 경계 |
| **호출 상한** | 되묻기 1회, 재시도 1회, 검증 실패는 코드 교정 | 요청 1건이 LLM 호출 2~3건으로 증폭되는 것 차단 |

### 9-2) 멀티스텝을 쓰지 않은 구간과 그 이유

| 구간 | 판단 | 근거 |
| --- | --- | --- |
| **연습 대화 1턴 (P9)** | 모델 호출 1회 고정 | 대화는 TTFT가 품질로 인식된다. 판정·재작성 단계를 넣으면 체감 지연이 두 배가 된다. 검증은 전부 결정적 후처리로 처리 |
| **요약과 특성 추출 (P1 내부)** | 한 번의 구조화 출력으로 병합 | 같은 문답에서 나오는 두 관점이라 나누면 서로 다른 근거를 참조하게 된다 |
| **궁합 채점** | 결정적 단계로 유지 | AI 서버가 전용 `members` 입력을 검증하고 정수 점수를 산출하므로 LLM 재호출이 필요 없다 |
| **리포트 재조회** | 파이프라인 없음 · DB GET | 정본은 DB 행이다. 이 경로에 LLM 구간이 있으면 설계 오류 |
| **RAG · 외부 검색** | v1 미도입 | 실시간 외부 왕복이 끼면 15초 SLA의 p95를 예측할 수 없다. 페르소나는 `persona` 행과 요청 스냅샷만으로 완결된다 |
| **벡터 검색 · 임베딩** | v1 미도입 | 파이프라인 안의 유사도 판정은 전부 요청 1건 안에서 끝나 저장이 필요 없다. 저장형 벡터가 필요한 것은 추천·매칭 정렬뿐이고 그것은 AI 서버 엔드포인트가 아니다 ([[§8-5](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#8-5-%EB%B2%A1%ED%84%B0-%EA%B2%80%EC%83%89-pgvector-%EB%8F%84%EC%9E%85-%ED%8C%90%EB%8B%A8)](#8-5-벡터-검색-pgvector-도입-판단)) |
| **음성 (STT · TTS · VAD)** | 해당 없음 | 연습 대화·가상 소개팅 모두 텍스트 기반. v2 이후 음성 도입 시 재검토 |
| **이미지·영상 생성** | 해당 없음 | 활성 API 13개 중 이미지를 **생성**하는 기능이 없다. 사진은 업로드된 것을 판정·계측할 뿐 |
| **자율 멀티에이전트** | 미채택 | 시뮬레이션은 화자 2명이 교대하는 고정 루프다. 자율성이 늘수록 8라운드·80자 제약을 지키기 어렵다 |

### 9-3) 서비스 시나리오와의 정합 — 변경이 들어왔을 때

| 변경 요구 | 영향 범위 | 재검증 대상 |
| --- | --- | --- |
| 만세력 라이브러리 교체 | `saju/calculation` 1개 모듈 | 계산 스냅샷 테스트만. LLM 평가 세트 무변경 |
| 관상 문구 톤 변경 | `face-interpret@n` 프롬프트 버전 | 해당 프롬프트 평가 케이스. 계측·전처리 무변경 |
| 정면 판정 임계값 15° → 12° | P6 ⑦ 규칙 표 상수 | 라벨 테스트셋 재측정. 모델 무변경 |
| 카카오톡 내보내기 포맷 변경 | Spring 파서 | Spring 파서 단위 테스트. P4 입력 `utterances[]`와 모델은 무변경 |
| 시뮬레이션 8라운드 → 6라운드 | 서버 정책 상수 | 루프 종료 조건과 SSE 회귀 테스트 |
| 궁합 채점 규칙 변경 | AI `compatibility_score_service` | P12·P13 결정적 점수 테스트 |
| VLM 모델 교체 | `model-serving` 설정 | 계측 안정성 지표 재측정. 파이프라인 코드 무변경 |

**모든 행에서 "모델을 바꿔도 계산이 안 흔들리고, 계산을 바꿔도 모델 평가를 다시 안 돌린다"가 성립합니다.** 이것이 이 서비스에서 멀티스텝 구조를 채택한 실질적인 이유입니다.
