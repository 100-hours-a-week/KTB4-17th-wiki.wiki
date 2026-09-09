
작성일 : 2026년 09월 03일  
수정일 : 2026년 09월 09일  
작성자 : [lena.cho](https://github.com/HyeerinCho), [yuta.jeong](https://github.com/hrunj1230)

> 2026-09-08 확정: 사용자 권장안(A) 일괄 채택. 호출자는 Spring만. JSON camelCase. LLM 정본은 AI PostgreSQL, 화면 조회는 Spring+MySQL. 예시 JSON은 계약 예시이며 구현 후 실측으로 교체한다.<br/>
2026-09-09 수정: 엔드포인트 줄이기 및 변경X, saju-reading 부분 스키마X -> 추가, 사주/관상 report 부분 나눠서 재정리, 사주 리딩 'job 핸들' -> 스키마로 재정리, 사주/관상report단 resultID -> result 변경

## 목차

1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [API 입출력 명세](#2-api-입출력-명세)
3. [API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
4. [API 요청 및 응답 예시](#4-api-요청-및-응답-예시)
5. [Pydantic 모델](#5-pydantic-모델)

---

## 1. API 엔드포인트 목록

Base path: `/ai/api/v1`. 프론트는 호출하지 않는다.

| HTTP Method | 엔드포인트 | 기능 설명 | 방식 | 비고 |
| ----------- | --------- | -------- | ---- | ---- |
| POST | `/personas/{buildId}/build-answers` | 현재 답변을 판정하고 다음 기본/추가 질문을 반환 | 동기 200 | 온보딩 문답 |
| POST | `/personas/{buildId}/build-summary` | 10개 기본 문답을 4축 성향·특성으로 요약 | 동기 200 | 가치관 특성 요약 |
| POST | `/personas/{personaId}/trait-extractions` | 연습 대화에서 성향·관심사 특성을 추출 | 동기 200 | 대화 기반 특성 |
| POST | `/personas/{personaId}/style-extractions` | 마스킹된 내 발화에서 말투 프로필을 추출 | 동기 200 | 카카오톡 말투 |
| POST | `/profile-images/{profileImageId}/verifications` | 프로필 사진의 정면 여부를 판정 | 동기 200 | 대표 사진 정면 |
| POST | `/simulation-sessions/{sessionId}/runs` | 두 페르소나 가상 소개팅을 발화 단위 SSE로 스트리밍 | SSE | 시뮬레이션 |
| POST | `/simulation-sessions/{sessionId}/reports` | 가상 소개팅을 분석해 궁합 리포트 생성 | 동기 200 | 시뮬 리포트 |
| POST | `/practice-sessions/{sessionId}/messages` | 상대 페르소나가 연습 메시지에 응답 | 동기 200 | 연습 대화 |
| POST | `/chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts` | 관계 마무리 메시지 초안 3개 생성 | 동기 200 | 대화 정리 초안 |
| POST | `/chat-rooms/{roomId}/exit-delegations/{delegationId}/messages` | 선택한 초안을 발신문 1건으로 보정 | 동기 200 | 대화 정리 발신 |
| POST | `/face-analyses` | 관상 분석 접수 | 비동기 202 | 관상, 구현 V2 |
| POST | `/saju-readings` | 사주 풀이 접수 | 비동기 202 | 사주, 구현 V2 |
| POST | `/face-compatibility-reports` | 두 관상 결과의 궁합 리포트 | 동기 200 | 관상 궁합, V2 |
| POST | `/saju-compatibility-reports` | 두 사주 결과의 궁합 리포트 | 동기 200 | 사주 궁합, V2 |
| GET | `/jobs/{jobId}` | 비동기 작업 상태 조회 (Spring 폴링 전용) | 동기 200 | 작업 상태 |

공통 헤더: `X-Internal-Api-Key`. 사용자 JWT 금지.  
에러: `{ "code", "message", "details" }`.  
멱등: 백엔드 선발급 ID. 성공한 같은 ID 재요청은 모델을 다시 돌리지 않는다.

---

## 2. API 입출력 명세

### 2.1 공통

| 항목 | 값 |
|------|-----|
| JSON | camelCase (`memberId`) |
| PG 컬럼 | snake_case (`member_id`) |
| 시간 | UTC ISO 8601 |
| 점수 | 정수 0~100 |

Spring은 추론에 필요한 최소 필드만 보낸다. 대화 히스토리·페르소나 프롬프트·카톡 원문·사진 바이트는 보내지 않는다. AI가 PostgreSQL에서 읽는다. 필드 제약의 정본은 [5. Pydantic 모델](#5-pydantic-모델)이다.

### 2.2 엔드포인트별

**POST `/personas/{buildId}/build-answers`**

- 입력: `memberId`, `step`(1~10), `questionKind`(BASE\|FOLLOW_UP), `questionSequence`, `question`, `answer`(1~200자). 이전 문답 없음.
- 출력: `nextQuestion`, `completedBaseQuestions`, `totalBaseQuestions`(10), `completed`.
- 무관 답변: 1회 되묻기, 두 번째는 다음 BASE. 되묻기는 10문항에 미포함.
- 저장: `build_sessions`, `build_items`.

**POST `/personas/{buildId}/build-summary`**

- 입력: `memberId`, `personaId`. Q/A 원문 없음.
- 출력: `personalitySummary` 4축(`relationshipPace`, `conflictStyle`, `leisureStyle`, `contactFrequency`) 각 `{summary≤20, description≤45}`, `traits[]`. 불가 시 summary=`아직 파악 중이에요`.
- 저장: `persona`, `persona_trait`.

**POST `/personas/{personaId}/trait-extractions`**

- 입력: `memberId`, `sourceSessionId`.
- 출력: `traits[]` (`COMMUNICATION`\|`INTEREST`\|`RELATIONSHIP`).
- 저장: `persona_trait` upsert. 같은 세션 재요청은 `observationCount` 증가 없음.

**POST `/personas/{personaId}/style-extractions`**

- 입력: `memberId`, `sourceContentSha256`, `utterances[]`(Spring이 추출·마스킹한 내 발화, 최소 100건).
- 출력: `communicationStyle` (`toneLabels`, `sentenceLength`, `emojiUsage`).
- 저장: `persona.system_prompt` 갱신. **원문 txt 미저장.**

**POST `/profile-images/{profileImageId}/verifications`**

- 입력: `memberId`, `imageUrl`(내부 호스트, 단기 토큰). 바이트·계측값 없음.
- 출력: `isFrontal`, `confidence`, `reasonCode`, `reason`.
- 저장: `photo_verification`. 원본 폐기는 Spring.

**POST `/simulation-sessions/{sessionId}/runs`**

- 입력: `memberId`, `myPersonaId`, `targetPersonaId`, `maxRounds=8`.
- 출력: SSE. 발화 커밋 후에만 `message`. 16발화 후 `completed`. 재POST는 `max(sequenceNo)+1`부터.
- 저장: `ai_simulation_session`, `ai_simulation_message`.

**POST `/simulation-sessions/{sessionId}/reports`**

- 입력: `memberId`, `reportId`. 세션 `ENDED`·16발화 전제. 대화 원문 없음.
- 출력: `overallScore`, `summary`, `grades` 4개, `detailResult`.
- 저장: `ai_simulation_report`. 동일 ID 재생성 금지.

**POST `/practice-sessions/{sessionId}/messages`**

- 입력: `memberId`, `messageId`, `userMessage`(1~500자). 히스토리 없음.
- 출력: `aiResponse`, `status`, `completedTurns`. 최대 20턴. 실패는 턴 미소진.
- 저장: `ai_practice_session`, `ai_practice_chat`.

**POST `/chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts`**

- 입력: `requesterMemberId`, `tone`, `recentMessages` 최대 20턴 `{speaker, content}`. 전체 방 로그 없음.
- 출력: `drafts` 길이 3.
- 저장: `chat_delegation` + `draft_candidates`. `chat_room_id`는 논리 참조.

**POST `.../exit-delegations/{delegationId}/messages`**

- 입력: `selectedDraftIndex` (0~2).
- 출력: `message`, `recommendChatEnd`, `endReason`.
- 저장: `selected_draft`, `final_message`.

**POST `/face-analyses`** — 202

- 입력: `memberId`, `analysisId`, `jobId`, `profileImageId`, `measurementSchemaVersion`, `measurements`. 정면 통과 사진만. 계측값은 메모리만.
- 출력: `{ jobId, resourceType: FACE_ANALYSIS, resourceId, status: QUEUED }`.
- 저장: `face_analysis`, `ai_job`. 계측값 미저장. 완료 시 `face_analysis_result`.

**POST `/face-compatibility-reports`** — 202

- 입력: `compatibilityId`, `jobId`. 최초 1회만 `members`(두 사람 계측). 재생성 시 요약/계측 재전송 없음.
- 출력: 완료 시 Job `result`에 `score` + 3문단 (`strengths`/`friction`/`advice`).
- 저장: `face_compatibility`.

**POST `/saju-readings`** — 202

- 입력: `memberId`, `analysisId`, `jobId`, `birthDate`, `birthTime?`, `calendarType`, `isLeapMonth?`, `gender`, `birthPlace?`. 이름 없음. 만 19세 미만 거절.
- 출력: `{ jobId, resourceType, resourceId, status: QUEUED }`.
- 저장: `saju_analysis`, `ai_job`. 완료 시 `saju_analysis_result`.

**POST `/saju-compatibility-reports`** — 202

- 입력: `compatibilityId`, `jobId`. 최초 1회만 `members`(두 사람 사주 계측). 재생성 시 요약/생년월시/계측 재전송 없음.
- 출력: 완료 시 Job `result`에 `score` + 3문단 (`fiveElementBasis`/`relationshipPattern`/`caution`).
- 저장: `saju_compatibility`.

**GET `/jobs/{jobId}`**

- 입력: path의 jobId만. 프론트 호출 금지.
- 출력: `status`, `progress`(단조 비감소), `result` 또는 `error`.
- 저장: 없음. `ai_job` 읽기.

---

## 3. API 역할 및 연동 관계

이 API는 제품의 공개면이 아니라 **Spring 전용 추론 어댑터**다.

```text
모바일 프론트 --(사용자 JWT)--> Spring + MySQL(조회·쿼터·권한)
                                 |
                                 | X-Internal-Api-Key, 최소 페이로드
                                 v
                           FastAPI /ai/api/v1
                                 |
                                 +--> PostgreSQL (LLM/VLM 정본)
                                 +--> LLM / VLM
                                 |
                                 +-- JSON 또는 SSE --> Spring이 MySQL 투영 후 프론트에 응답
```

강화되는 기능: 내 페르소나, 가상 소개팅, 연습 대화, 정면 사진 품질, 관상·사주(V2), 대화 정리 위임.

충돌 시 AI PostgreSQL이 본문에서 이긴다. Spring은 같은 선발급 ID로 재호출해 투영만 고친다. 쿼터는 성공 확정 전에 hold만 한다.

---

## 4. API 요청 및 응답 예시

아래는 **계약 예시**다. FastAPI 구현 후 TestClient 실측으로 교체한다.

### 4.1 문답

요청 `POST /ai/api/v1/personas/{buildId}/build-answers`

```json
{
  "memberId": 1001,
  "step": 1,
  "questionKind": "BASE",
  "questionSequence": 1,
  "question": "쉬는 날에는 주로 무엇을 하나요?",
  "answer": "친구와 전시를 보거나 조용한 카페에 가요."
}
```

응답 200

```json
{
  "buildId": "3ad4d4fb-6097-4ff1-888d-9b0ad9980ad2",
  "accepted": true,
  "completedBaseQuestions": 1,
  "totalBaseQuestions": 10,
  "nextQuestion": {
    "step": 2,
    "questionKind": "BASE",
    "questionSequence": 1,
    "question": "갈등이 생기면 바로 대화하는 편인가요?"
  },
  "completed": false
}
```

### 4.2 요약

요청 `POST /ai/api/v1/personas/{buildId}/build-summary`

```json
{ "memberId": 1001, "personaId": 7001 }
```

응답 200

```json
{
  "personaId": 7001,
  "personalitySummary": {
    "relationshipPace": { "summary": "천천히 알아가는 편", "description": "신뢰가 쌓인 뒤 관계를 깊게 만드는 편이에요." },
    "conflictStyle": { "summary": "대화로 바로 조율", "description": "감정을 정리한 뒤 문제를 직접 이야기해요." },
    "leisureStyle": { "summary": "잔잔한 문화 생활", "description": "전시와 카페처럼 여유 있는 활동을 좋아해요." },
    "contactFrequency": { "summary": "규칙적인 연락 선호", "description": "짧더라도 꾸준히 안부를 나누길 바라요." }
  },
  "traits": [{ "category": "INTEREST", "label": "전시관람", "observationCount": 1 }]
}
```

### 4.3 정면 판정

요청

```json
{
  "memberId": 1001,
  "imageUrl": "https://media.internal.example/profile/3001?token=short-lived"
}
```

응답 200

```json
{
  "profileImageId": 3001,
  "isFrontal": false,
  "confidence": 0.91,
  "reasonCode": "FACE_ANGLE",
  "reason": "얼굴이 정면에서 벗어나 있어요."
}
```

### 4.4 연습 대화

요청 `POST /ai/api/v1/practice-sessions/{sessionId}/messages`

```json
{
  "memberId": 1001,
  "messageId": 8201,
  "userMessage": "주말에는 보통 무엇을 하세요?"
}
```

응답 200

```json
{
  "sessionId": 8101,
  "messageId": 8201,
  "status": "COMPLETED",
  "aiResponse": "저는 전시를 보거나 동네를 산책해요. 어떤 걸 좋아하세요?",
  "completedTurns": 4
}
```

### 4.5 시뮬 SSE (발췌)

요청 `{ "memberId": 1001, "myPersonaId": 7001, "targetPersonaId": 7002, "maxRounds": 8 }`

```text
event: started
data: {"sessionId":9001,"status":"RUNNING","maxRounds":8}

event: message
data: {"sessionId":9001,"sequenceNo":1,"round":1,"speaker":"MY_PERSONA","content":"안녕하세요. 오늘 만나서 반가워요!"}

event: completed
data: {"sessionId":9001,"status":"ENDED","completedRounds":8,"messageCount":16}
```

### 4.6 관상 접수와 Job 조회

요청 `POST /ai/api/v1/face-analyses` → 202

```json
{
  "memberId": 1001,
  "analysisId": 4001,
  "jobId": "job_face_4001",
  "profileImageId": 3001,
  "measurementSchemaVersion": "v1",
  "measurements": { "faceShape": "OVAL", "foreheadWidthRatio": 0.82 }
}
```

응답 202 `{ "jobId": "job_face_4001", "resourceType": "FACE_ANALYSIS", "resourceId": 4001, "status": "QUEUED" }`

`GET /ai/api/v1/jobs/job_face_4001` 응답 200 (계약 예시)

```json
{
  "jobId": "job_face_4001",
  "resourceType": "FACE_ANALYSIS",
  "resourceId": 4001,
  "status": "COMPLETED",
  "progress": 100,
  "result": { "resultId": 4001, "summary": "부드러운 인상과 안정적인 균형이 돋보여요." },
  "error": null
}
```

### 4.6 사주 접수와 Job 조회

요청 `POST /ai/api/v1/saju-readings` → 202

요청 `POST /ai/api/v1/saju-readings` → 202

```json
{
  "memberId": 1001,
  "analysisId": 4001,
  "jobId": "job_saju_4001",
  "birthDate": "2003-01-10",
  "birthTime": "14:20",
  "calendarType": "SOLAR",
  "isLeapMonth": false,
  "gender": "MALE"
}
```

`birthTime` nullable(모르면 `null`) · `calendarType` `SOLAR`\|`LUNAR` · `gender` `MALE`\|`FEMALE` · `isLeapMonth`·`birthPlace` 선택


응답 202 `{ "jobId": "job_saju_4001", "resourceType": "SAJU_READING", "resourceId": 4001, "status": "QUEUED" }`

`GET /ai/api/v1/jobs/job_saju_4001` 응답 200 (계약 예시)

```json
{
  "jobId": "job_saju_4001",
  "resourceType": "SAJU_READING",
  "resourceId": 4001,
  "status": "COMPLETED",
  "progress": 100,
  "result": {
    "readingId": 4001,
    "birthTimeKnown": true,
    "pillars": {
      "year":  { "stem": "壬", "branch": "午", "ko": "임오" },
      "month": { "stem": "癸", "branch": "丑", "ko": "계축" },
      "day":   { "stem": "丁", "branch": "巳", "ko": "정사" },
      "hour":  { "stem": "丁", "branch": "未", "ko": "정미" }
    },
    "dayMaster": { "stem": "丁", "element": "FIRE", "ko": "정화(丁火)" },
    "elements": { "wood": 1, "fire": 3, "earth": 2, "metal": 0, "water": 2 },
    "summary": "정화(丁火) 일간으로 온화하면서도 심지가 뚜렷한 기질이에요. 화 기운이 강한 편이라 추진력이 좋지만, 금(金) 기운이 비어 있어 마무리와 절제가 과제로 남습니다."
  },
  "error": null
}
```

출생 시각을 모르면 `hour`가 `null`, `birthTimeKnown`이 `false`로 내려간다.

```json
{
  "result": {
    "resultId": 4002,
    "birthTimeKnown": false,
    "pillars": {
      "year":  { "stem": "壬", "branch": "午", "ko": "임오" },
      "month": { "stem": "癸", "branch": "丑", "ko": "계축" },
      "day":   { "stem": "丁", "branch": "巳", "ko": "정사" },
      "hour":  null
    },
    "dayMaster": { "stem": "丁", "element": "FIRE", "ko": "정화(丁火)" },
    "elements": { "wood": 1, "fire": 2, "earth": 2, "metal": 0, "water": 2 },
    "summary": "출생 시각 정보가 없어 시주를 제외한 세 기둥으로 해석했습니다."
  }
}
```

### 4.8 사주 궁합 재생성

요청 `POST /ai/api/v1/saju-compatibility-reports` → 202

```json
{
  "compatibilityId": 7001,
  "jobId": "job_saju_cp_7002"
}
```

응답 202

```json
{
  "jobId": "job_saju_cp_7002",
  "resourceType": "SAJU_COMPATIBILITY",
  "resourceId": 7001,
  "status": "QUEUED"
}
```

### 4.9 오류 예시

답변 201자 → 422

```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값을 확인해 주세요.",
  "details": {
    "fields": [{ "field": "answer", "reason": "length_must_be_between_1_and_200" }]
  }
}
```

---

## 5. Pydantic 모델

FastAPI 구현 계약이다. Pydantic v2, 파이썬 3.11+ (`StrEnum`). JSON은 camelCase로 직렬화한다 (`alias_generator=to_camel`, `serialize_by_alias=True`). 선언하지 않은 필드는 `extra="forbid"`로 422다. 경로 파라미터(`buildId`, `personaId`, `sessionId` 등)는 FastAPI `Path`로 받고, 아래는 body·SSE·에러만 정의한다.

`FaceMeasurements`만 `extra="allow"`다. 계측 키는 `measurementSchemaVersion`에 따르며 DB에 저장하지 않는다.

### 5.1 엔드포인트 ↔ 모델

| 엔드포인트 | Request | Response |
|-----------|---------|----------|
| `POST /personas/{buildId}/build-answers` | `BuildAnswerRequest` | `BuildAnswerResponse` |
| `POST /personas/{buildId}/build-summary` | `BuildSummaryRequest` | `BuildSummaryResponse` |
| `POST /personas/{personaId}/trait-extractions` | `TraitExtractionRequest` | `TraitExtractionResponse` |
| `POST /personas/{personaId}/style-extractions` | `StyleExtractionRequest` | `StyleExtractionResponse` |
| `POST /profile-images/{profileImageId}/verifications` | `PhotoVerificationRequest` | `PhotoVerificationResponse` |
| `POST /simulation-sessions/{sessionId}/runs` | `SimulationRunRequest` | SSE `SimulationStartedEvent` / `SimulationMessageEvent` / `SimulationCompletedEvent` |
| `POST /simulation-sessions/{sessionId}/reports` | `SimulationReportRequest` | `SimulationReportResponse` |
| `POST /practice-sessions/{sessionId}/messages` | `PracticeMessageRequest` | `PracticeMessageResponse` |
| `POST /chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts` | `ExitDraftsRequest` | `ExitDraftsResponse` |
| `POST /chat-rooms/{roomId}/exit-delegations/{delegationId}/messages` | `ExitMessageRequest` | `ExitMessageResponse` |
| `POST /face-analyses` | `FaceAnalysisRequest` | `JobHandleResponse` (202) |
| `POST /saju-readings` | `SajuReadingRequest` | `JobHandleResponse` (202) |
| `POST /face-compatibility-reports` | `FaceCompatibilityRequest` | `FaceCompatibilityResponse` |
| `POST /saju-compatibility-reports` | `SajuCompatibilityRequest` | `SajuCompatibilityResponse` |
| `GET /jobs/{jobId}` | path만 | `JobStatusResponse` |
| 공통 에러 | | `ErrorResponse` |

### 5.2 스키마 코드

```python
from datetime import date, datetime, timezone
from enum import StrEnum
from typing import Annotated, Any, Literal
from uuid import UUID

from pydantic import BaseModel, ConfigDict, Field, field_validator, model_validator
from pydantic.alias_generators import to_camel


class ApiModel(BaseModel):
    model_config = ConfigDict(
        alias_generator=to_camel,
        populate_by_name=True,
        extra="forbid",
        serialize_by_alias=True,
    )


# ---------------------------------------------------------------------------
# Enum
# ---------------------------------------------------------------------------


class QuestionKind(StrEnum):
    BASE = "BASE"
    FOLLOW_UP = "FOLLOW_UP"


class TraitCategory(StrEnum):
    COMMUNICATION = "COMMUNICATION"
    INTEREST = "INTEREST"
    RELATIONSHIP = "RELATIONSHIP"


class SentenceLength(StrEnum):
    SHORT = "SHORT"
    MEDIUM = "MEDIUM"
    LONG = "LONG"


class EmojiUsage(StrEnum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"


class ReasonCode(StrEnum):
    NO_FACE = "NO_FACE"
    FACE_ANGLE = "FACE_ANGLE"
    OCCLUDED = "OCCLUDED"
    LOW_LIGHT = "LOW_LIGHT"
    LOW_QUALITY = "LOW_QUALITY"


class SimulationStatus(StrEnum):
    READY = "READY"
    RUNNING = "RUNNING"
    ENDED = "ENDED"
    CANCELED = "CANCELED"
    FAILED = "FAILED"


class SimulationSpeaker(StrEnum):
    MY_PERSONA = "MY_PERSONA"
    TARGET_PERSONA = "TARGET_PERSONA"


class PracticeChatStatus(StrEnum):
    GENERATING = "GENERATING"
    COMPLETED = "COMPLETED"
    FAILED = "FAILED"


class DelegationSpeaker(StrEnum):
    REQUESTER = "REQUESTER"
    TARGET = "TARGET"


class JobStatus(StrEnum):
    QUEUED = "QUEUED"
    PROCESSING = "PROCESSING"
    COMPLETED = "COMPLETED"
    FAILED = "FAILED"
    CANCELED = "CANCELED"


class ResourceType(StrEnum):
    FACE_ANALYSIS = "FACE_ANALYSIS"
    SAJU_ANALYSIS = "SAJU_ANALYSIS"


class Gender(StrEnum):
    FEMALE = "FEMALE"
    MALE = "MALE"


class Grade(StrEnum):
    A = "A"
    B = "B"
    C = "C"
    D = "D"
    E = "E"
    F = "F"


Score = Annotated[int, Field(ge=0, le=100)]
NonEmpty = Annotated[str, Field(min_length=1)]


# ---------------------------------------------------------------------------
# 공통 에러
# ---------------------------------------------------------------------------


class ErrorField(ApiModel):
    field: str
    reason: str


class ErrorDetails(ApiModel):
    fields: list[ErrorField] | None = None


class ErrorResponse(ApiModel):
    code: str
    message: str
    details: ErrorDetails | dict[str, Any] | None = None


# ---------------------------------------------------------------------------
# 문답
# ---------------------------------------------------------------------------


class BuildAnswerRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    step: int = Field(..., ge=1, le=10)
    question_kind: QuestionKind
    question_sequence: int = Field(..., ge=1)
    question: NonEmpty
    answer: str = Field(..., min_length=1, max_length=200)

    @field_validator("answer")
    @classmethod
    def answer_not_blank(cls, value: str) -> str:
        if not value.strip():
            raise ValueError("length_must_be_between_1_and_200")
        return value


class NextQuestion(ApiModel):
    step: int = Field(..., ge=1, le=10)
    question_kind: QuestionKind
    question_sequence: int = Field(..., ge=1)
    question: NonEmpty


class BuildAnswerResponse(ApiModel):
    build_id: UUID
    accepted: bool
    completed_base_questions: int = Field(..., ge=0, le=10)
    total_base_questions: Literal[10] = 10
    next_question: NextQuestion | None = None
    completed: bool

    @model_validator(mode="after")
    def next_question_matches_completed(self) -> BuildAnswerResponse:
        if self.completed and self.next_question is not None:
            raise ValueError("completed_must_not_include_next_question")
        if not self.completed and self.next_question is None:
            raise ValueError("incomplete_must_include_next_question")
        return self


# ---------------------------------------------------------------------------
# 요약 · 특성 · 말투
# ---------------------------------------------------------------------------


class AxisSummary(ApiModel):
    summary: str = Field(..., min_length=1, max_length=20)
    description: str = Field(..., min_length=1, max_length=45)


class PersonalitySummary(ApiModel):
    relationship_pace: AxisSummary
    conflict_style: AxisSummary
    leisure_style: AxisSummary
    contact_frequency: AxisSummary


class TraitItem(ApiModel):
    category: TraitCategory
    label: str = Field(..., min_length=1, max_length=20)
    observation_count: int = Field(..., ge=1)


class BuildSummaryRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    persona_id: int = Field(..., ge=1)


class BuildSummaryResponse(ApiModel):
    persona_id: int
    personality_summary: PersonalitySummary
    traits: list[TraitItem]


class TraitExtractionRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    source_session_id: int = Field(..., ge=1)


class TraitExtractionResponse(ApiModel):
    persona_id: int
    source_session_id: int
    traits: list[TraitItem]


class StyleExtractionRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    source_content_sha256: str = Field(..., pattern=r"^[0-9a-f]{64}$")
    utterances: list[str] = Field(..., min_length=100)

    @field_validator("utterances")
    @classmethod
    def utterance_length(cls, values: list[str]) -> list[str]:
        for item in values:
            if not (1 <= len(item) <= 500):
                raise ValueError("utterance_length_must_be_between_1_and_500")
        return values


class CommunicationStyle(ApiModel):
    tone_labels: list[str] = Field(..., min_length=1)
    sentence_length: SentenceLength
    emoji_usage: EmojiUsage


class StyleExtractionResponse(ApiModel):
    persona_id: int
    communication_style: CommunicationStyle


# ---------------------------------------------------------------------------
# 정면 판정
# ---------------------------------------------------------------------------


class PhotoVerificationRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    image_url: str = Field(..., min_length=1)


class PhotoVerificationResponse(ApiModel):
    profile_image_id: int
    is_frontal: bool
    confidence: float = Field(..., ge=0, le=1)
    reason_code: ReasonCode | None = None
    reason: str | None = None

    @model_validator(mode="after")
    def reason_when_not_frontal(self) -> PhotoVerificationResponse:
        if self.is_frontal:
            if self.reason_code is not None or self.reason is not None:
                raise ValueError("frontal_must_not_include_reason")
        elif self.reason_code is None or not self.reason:
            raise ValueError("non_frontal_requires_reason_code_and_reason")
        return self


# ---------------------------------------------------------------------------
# 시뮬
# ---------------------------------------------------------------------------


class SimulationRunRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    my_persona_id: int = Field(..., ge=1)
    target_persona_id: int = Field(..., ge=1)
    max_rounds: Literal[8] = 8

    @model_validator(mode="after")
    def distinct_personas(self) -> SimulationRunRequest:
        if self.my_persona_id == self.target_persona_id:
            raise ValueError("my_persona_and_target_must_differ")
        return self


class SimulationStartedEvent(ApiModel):
    session_id: int
    status: Literal[SimulationStatus.RUNNING] = SimulationStatus.RUNNING
    max_rounds: Literal[8] = 8


class SimulationMessageEvent(ApiModel):
    session_id: int
    sequence_no: int = Field(..., ge=1, le=16)
    round: int = Field(..., ge=1, le=8)
    speaker: SimulationSpeaker
    content: str = Field(..., min_length=1, max_length=80)


class SimulationCompletedEvent(ApiModel):
    session_id: int
    status: Literal[SimulationStatus.ENDED] = SimulationStatus.ENDED
    completed_rounds: Literal[8] = 8
    message_count: Literal[16] = 16


class SimulationReportRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    report_id: int = Field(..., ge=1)


class SimulationGrades(ApiModel):
    conversation_flow: Grade
    question_exchange: Grade
    interest_expression: Grade
    initiative_balance: Grade


class MatchingPoint(ApiModel):
    text: NonEmpty
    evidence_sequence_nos: list[int] = Field(..., min_length=1)


class SimulationDetailResult(ApiModel):
    matching_points: list[MatchingPoint]
    conflict_points: list[MatchingPoint]
    recommended_openers: list[str]


class SimulationReportResponse(ApiModel):
    report_id: int
    session_id: int
    overall_score: Score
    summary: NonEmpty
    grades: SimulationGrades
    detail_result: SimulationDetailResult


# ---------------------------------------------------------------------------
# 연습 대화
# ---------------------------------------------------------------------------


class PracticeMessageRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    message_id: int = Field(..., ge=1)
    user_message: str = Field(..., min_length=1, max_length=500)


class PracticeMessageResponse(ApiModel):
    session_id: int
    message_id: int
    status: PracticeChatStatus
    ai_response: str | None = None
    completed_turns: int = Field(..., ge=0, le=20)


# ---------------------------------------------------------------------------
# 종료 위임
# ---------------------------------------------------------------------------


class RecentMessage(ApiModel):
    speaker: DelegationSpeaker
    content: NonEmpty


class ExitDraftsRequest(ApiModel):
    requester_member_id: int = Field(..., ge=1)
    tone: str = Field(..., min_length=1, max_length=20)
    recent_messages: list[RecentMessage] = Field(..., min_length=1, max_length=20)


class ExitDraftsResponse(ApiModel):
    delegation_id: int
    drafts: list[str] = Field(..., min_length=3, max_length=3)


class ExitMessageRequest(ApiModel):
    selected_draft_index: int = Field(..., ge=0, le=2)


class ExitMessageResponse(ApiModel):
    delegation_id: int
    message: NonEmpty
    recommend_chat_end: bool
    end_reason: str | None = None


# ---------------------------------------------------------------------------
# 관상 · 사주 · Job (V2)
# ---------------------------------------------------------------------------


class FaceMeasurements(ApiModel):
    model_config = ConfigDict(
        alias_generator=to_camel,
        populate_by_name=True,
        extra="allow",
        serialize_by_alias=True,
    )
    face_shape: str | None = None
    forehead_width_ratio: float | None = None


class FaceAnalysisRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    analysis_id: int = Field(..., ge=1)
    job_id: str = Field(..., min_length=1, max_length=100)
    profile_image_id: int = Field(..., ge=1)
    measurement_schema_version: str = Field(..., min_length=1)
    measurements: FaceMeasurements


class JobHandleResponse(ApiModel):
    job_id: str
    resource_type: ResourceType
    resource_id: int
    status: Literal[JobStatus.QUEUED] = JobStatus.QUEUED


class SajuReadingRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    analysis_id: int = Field(..., ge=1)
    job_id: str = Field(..., min_length=1, max_length=100)
    birth_date: date
    birth_time: str | None = Field(default=None, pattern=r"^([01]\d|2[0-3]):[0-5]\d$")
    gender: Gender

    @field_validator("birth_date")
    @classmethod
    def must_be_adult(cls, value: date) -> date:
        today = datetime.now(timezone.utc).date()
        if value >= today:
            raise ValueError("birth_date_must_be_in_the_past")
        years = today.year - value.year - ((today.month, today.day) < (value.month, value.day))
        if years < 19:
            raise ValueError("must_be_at_least_19_years_old")
        return value


class FaceCompatibilityRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    compatibility_id: int = Field(..., ge=1)
    member_result_id: int = Field(..., ge=1)
    target_result_id: int = Field(..., ge=1)

    @model_validator(mode="after")
    def distinct_results(self) -> FaceCompatibilityRequest:
        if self.member_result_id == self.target_result_id:
            raise ValueError("member_and_target_result_must_differ")
        return self


class FaceCompatibilityReport(ApiModel):
    strengths: NonEmpty
    friction: NonEmpty
    advice: NonEmpty


class FaceCompatibilityResponse(ApiModel):
    compatibility_id: int
    score: Score
    detail_report: FaceCompatibilityReport


class SajuCompatibilityRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    compatibility_id: int = Field(..., ge=1)
    requester_result_id: int = Field(..., ge=1)
    target_result_id: int = Field(..., ge=1)

    @model_validator(mode="after")
    def distinct_results(self) -> SajuCompatibilityRequest:
        if self.requester_result_id == self.target_result_id:
            raise ValueError("requester_and_target_result_must_differ")
        return self


class SajuCompatibilityReport(ApiModel):
    five_element_basis: NonEmpty
    relationship_pattern: NonEmpty
    caution: NonEmpty


class SajuCompatibilityResponse(ApiModel):
    compatibility_id: int
    score: Score
    detail_result: SajuCompatibilityReport


class JobResultData(ApiModel):
    result_id: int
    summary: NonEmpty


class JobError(ApiModel):
    code: str
    message: str


class JobStatusResponse(ApiModel):
    job_id: str
    resource_type: ResourceType
    resource_id: int
    status: JobStatus
    progress: int = Field(..., ge=0, le=100)
    result: JobResultData | None = None
    error: JobError | None = None
    updated_at: datetime | None = None
```
