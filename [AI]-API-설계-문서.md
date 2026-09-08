
작성일 : 2026년 09월 03일  
수정일 : 2026년 09월 03일  
작성자 : [lena.cho](https://github.com/HyeerinCho), [yuta.jeong](https://github.com/hrunj1230)

> [!IMPORTANT]
> 2026/09/03 업데이트  
> (수정) [API 엔드포인트] 전체적인 api url 변경  
> (삭제) [API] 얼굴 계측값 비저장으로 인한 관상 재해석 삭제  
> (수정) [API] AI 시뮬레이션 채팅 비동기 -> 동기 스트리밍으로 변경 ( 채팅 단위로 서버에 전달 중단시 중단 부분까지 서버에서 저장 )  

> [!NOTE]
> 엔드포인트와 페르소나 문답 흐름은 기존 API 초안을 따릅니다. 초안에 상세 요청·응답이 없던 API는 ERD 관계를 기준으로 계약 후보를 작성했으므로 백엔드와 확정 후 구현해야 합니다. `imageKey`, 대화 원문, 얼굴 계측값처럼 DB 컬럼이 아닌 필드는 API 처리 중에만 사용하는 전송 데이터입니다.

---

## 목차

1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [API 입출력 명세](#2-api-입출력-명세)
3. [API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
4. [API 요청 및 응답 예시](#4-api-요청-및-응답-예시)

---

## 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트                                                                     | 기능 설명                               | 비고           |
| ----------- | ------------------------------------------------------------------------- | ----------------------------------- | ------------ |
| POST        | `/ai/api/v1/personas/{buildId}/build-answers`                             | 사용자 답변을 판정하고 다음 기본 질문 또는 추가 질문을 반환  | 온보딩 문답       |
| POST        | `/ai/api/v1/personas/{buildId}/build-summary`                             | 10개 기본 문답과 선택적 추가 문답을 성향 특성으로 요약    | 가치관 특성 요약    |
| POST        | `/ai/api/v1/personas/{personaId}/trait-extractions`                       | 연습 대화에서 사용자 성향·관심사 특성 후보를 추출        | 대화 기반 특성 추출  |
| POST        | `/ai/api/v1/personas/{personaId}/style-extractions`                       | 카카오톡 내보내기 텍스트에서 사용자 말투 프로필을 추출      | 카카오톡 말추 추출   |
| POST        | `/ai/api/v1/profile-images/{profileImageId}/verifications`                | 프로필 사진의 정면 여부를 판정                   | 대표 사진 정면 인식  |
| POST        | `/ai/api/v1/simulation-sessions/{sessionId}/runs`                         | 두 페르소나의 가상 소개팅 대화를 메시지 단위 SSE로 스트리밍 | 시뮬레이션        |
| POST        | `/ai/api/v1/simulation-sessions/{sessionId}/reports`                      | 가상 소개팅 대화를 분석하여 궁합 리포트를 생성          | 시뮬 리포트 생성    |
| POST        | `/ai/api/v1/practice-sessions/{sessionId}/messages`                       | 상대 페르소나가 사용자의 연습 메시지에 응답            | 연습 대화        |
| POST        | `/ai/api/v1/chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts`   | 관계를 마무리하기 위한 메시지 초안 3개를 생성          | 대화 정리 초안     |
| POST        | `/ai/api/v1/chat-rooms/{roomId}/exit-delegations/{delegationId}/messages` | 실제 발신할 관계 정리 메시지 1건과 종료 권고를 반환      | 대화 정리 발신 메세지 |
| POST        | `/ai/api/v1/face-analyses`                                                | 얼굴 Vision 계측값을 바탕으로 관상 분석을 생성       | 관상 분석        |
| POST        | `/ai/api/v1/saju-readings`                                                | 생년월일시를 바탕으로 사주 풀이를 생성               | 사주 풀이        |
| POST        | `/ai/api/v1/face-compatibility-reports`                                   | 두 관상 분석 결과의 궁합 리포트를 생성              | 관상 궁합 리포트    |
| POST        | `/ai/api/v1/saju-compatibility-reports`                                   | 두 사주 분석 결과의 궁합 리포트를 생성              | 사주 궁합 리포트    |
| GET         | `/ai/api/v1/jobs/{jobId}`                                                 | 비동기 작업 상태와 결과를 조회                   | 작업 상태 조회     |

---

## 2. API 입출력 명세

### 2-1) 공통 Enum

- 외부 JSON 필드명은 `camelCase`, Python 속성명은 `snake_case`를 사용합니다.
- ERD의 `BIGINT`는 Python `int`, `DECIMAL(5,2)`는 `Decimal`, `DATETIME(6)`는 `datetime`으로 매핑합니다.
- ERD의 `JSON`은 구조가 확정된 경우 전용 모델을 사용하고, 아직 확정되지 않은 경우에만 `dict[str, Any]`를 사용합니다.
- ID는 백엔드가 생성합니다. AI 서버는 전달받은 ID를 그대로 응답하여 저장 대상을 식별합니다.
- 경로에 포함된 ID는 요청 본문에서 반복하지 않습니다. 라우터가 경로 ID의 존재 여부와 소유권을 검증합니다.
- 관상·사주 등 비동기 작업은 `202 Accepted`와 `jobId`를 반환하고 작업 조회 API로 완료 여부를 확인합니다. 가상 소개팅 실행은 `200 OK` SSE 스트림을 사용합니다.
- API의 `datetime`은 오프셋을 포함한 RFC 3339 문자열을 사용합니다. RDB `DATETIME(6)`에 저장할 기준 시간대는 백엔드와 별도로 확정해야 합니다.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
from datetime import date, datetime
from decimal import Decimal
from enum import Enum
from typing import Any, Literal

from pydantic import BaseModel, ConfigDict, Field


def to_camel(value: str) -> str:
    head, *tail = value.split("_")
    return head + "".join(word.capitalize() for word in tail)


class CamelModel(BaseModel):
    model_config = ConfigDict(
        alias_generator=to_camel,
        populate_by_name=True,
        extra="forbid",
    )


class AsyncJobStatus(str, Enum):
    QUEUED = "QUEUED"
    PROCESSING = "PROCESSING"
    COMPLETED = "COMPLETED"
    FAILED = "FAILED"
    CANCELED = "CANCELED"


class JobResourceType(str, Enum):
    FACE_ANALYSIS = "FACE_ANALYSIS"
    SAJU_ANALYSIS = "SAJU_ANALYSIS"


class JobAcceptedResponse(CamelModel):
    job_id: str = Field(..., description="비동기 작업 ID")
    resource_type: JobResourceType = Field(..., description="작업 대상 리소스 종류")
    resource_id: int = Field(..., gt=0, description="백엔드가 생성한 리소스 ID")
    status: Literal["QUEUED"] = "QUEUED"


class ErrorDetail(CamelModel):
    field: str | None = None
    reason: str


class ErrorResponse(CamelModel):
    code: str
    message: str
    details: list[ErrorDetail] = Field(default_factory=list)
```

</details>

---

### 2-2) 사용자 페르소나

`PersonaBuild`를 작업 단위로 사용하고, 완료 결과를 `Persona`와 `PersonaTrait`에 저장하는 API입니다.

> [!TIP]
> **요청 데이터** : 작업·회원·페르소나 ID와 문답 또는 대화 원문

> [!TIP]
> **응답 데이터** : 다음 질문, 요약, 시스템 프롬프트 또는 특성 후보

#### 2-2-1. 페르소나 질문 생성·답변 판정

경로 변수 `buildId`는 `PersonaBuild.id`, `memberId`는 `PersonaBuild.member_id`와 대응합니다. 기본 질문은 5개이며 각 질문에 추가 질문이 최대 1개 붙을 수 있습니다.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class FollowupAnswer(CamelModel):
    question: str
    answer: str


class PersonaQuestionRequest(CamelModel):
    member_id: int = Field(..., gt=0, description="PersonaBuild.member_id")
    question_no: int = Field(..., ge=1, le=5)
    question: str | None = None
    answer: str | None = None
    followup: FollowupAnswer | None = None


class NextQuestion(CamelModel):
    question_no: int = Field(..., ge=1, le=5)
    question: str
    is_followup: bool


class PersonaQuestionResponse(CamelModel):
    build_id: int = Field(..., gt=0)
    decision: Literal[
        "QUESTION_READY",
        "ANSWER_ACCEPTED",
        "FOLLOWUP_REQUIRED",
        "COMPLETED",
    ]
    current_question_no: int = Field(..., ge=1, le=5)
    next_question: NextQuestion | None = None
```

</details>

#### 2-2-2. 페르소나 요약

5개 기본 답변과 선택적 추가 답변을 최대 5개의 특성으로 요약합니다. 결과는 `Persona.system_prompt`, `Persona.personality_summary`, `PersonaTrait`에 저장할 수 있는 형태로 반환합니다.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class QuestionAnswer(CamelModel):
    question_no: int = Field(..., ge=1, le=5)
    question: str
    answer: str
    followup: FollowupAnswer | None = None


class PersonaInputData(CamelModel):
    questions: list[QuestionAnswer] = Field(..., min_length=5, max_length=5)


class PersonaSummaryRequest(CamelModel):
    member_id: int = Field(..., gt=0, description="PersonaBuild.member_id")
    build_type: Literal["QUESTION_ANSWER"] = "QUESTION_ANSWER"
    input_data: PersonaInputData


class PersonaTraitData(CamelModel):
    category: str = Field(..., max_length=30)
    label: str = Field(..., max_length=20)
    observation_count: int = Field(
        ...,
        ge=1,
        le=32767,
        description="이번 분석에서 관찰된 횟수. 백엔드가 기존 누적값에 반영",
    )


class PersonaSummaryResponse(CamelModel):
    build_id: int = Field(..., gt=0)
    member_id: int = Field(..., gt=0)
    status: Literal["COMPLETED"] = "COMPLETED"
    system_prompt: str
    personality_summary: dict[str, Any]
    traits: list[PersonaTraitData] = Field(..., max_length=5)
```

</details>

#### 2-2-3. 연습 대화 특성 추출

완료된 `AiPracticeSession`의 대화를 입력받아 `PersonaTrait` 후보를 반환합니다.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class PracticeTranscriptItem(CamelModel):
    practice_chat_id: int = Field(..., gt=0, description="AiPracticeChat.id")
    user_message: str = Field(..., max_length=500)
    ai_response: str
    created_at: datetime


class PersonaTraitExtractRequest(CamelModel):
    build_id: int = Field(..., gt=0, description="PersonaBuild.id")
    member_id: int = Field(..., gt=0)
    practice_session_id: int = Field(..., gt=0, description="AiPracticeSession.id")
    messages: list[PracticeTranscriptItem] = Field(..., min_length=1)


class PersonaTraitExtractResponse(CamelModel):
    build_id: int = Field(..., gt=0)
    status: Literal["COMPLETED"] = "COMPLETED"
    traits: list[PersonaTraitData] = Field(..., max_length=5)
```

</details>

#### 2-2-4. 카카오톡 말투 추출

내보내기 원문은 ERD 저장 컬럼이 아니므로 분석 요청 중에만 처리하고 영구 저장하지 않습니다. 결과는 `Persona.personality_summary` 또는 `Persona.system_prompt`를 갱신하는 입력으로 사용합니다.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class PersonaStyleExtractRequest(CamelModel):
    build_id: int = Field(..., gt=0, description="PersonaBuild.id")
    member_id: int = Field(..., gt=0)
    file_name: str = Field(..., max_length=255)
    exported_text: str = Field(..., min_length=1)
    source_from_at: datetime | None = None
    source_to_at: datetime | None = None


class PersonaStyleExtractResponse(CamelModel):
    build_id: int = Field(..., gt=0)
    status: Literal["COMPLETED"] = "COMPLETED"
    source_message_count: int = Field(..., ge=0)
    style_profile: dict[str, Any]
    system_prompt_patch: str
```

</details>

---

### 2-3) AI 가상 소개팅 및 대화 연습

가상 소개팅은 `AiSimulationSession`과 `AiSimulationMessage`, 결과 리포트는 `AiSimulationReport`에 대응합니다. 대화 연습은 `AiPracticeSession`과 `AiPracticeChat`에 대응합니다.

> [!TIP]
> **요청 데이터** : 백엔드 선발급 ID, 페르소나 스냅샷, 대화 내용

> [!TIP]
> **응답 데이터** : 가상 소개팅 SSE 메시지 또는 생성된 대화·리포트

#### 2-3-1. 가상 소개팅 실행

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class PersonaSnapshot(CamelModel):
    persona_id: int = Field(..., gt=0)
    member_id: int = Field(..., gt=0)
    system_prompt: str
    personality_summary: dict[str, Any] | None = None


class SimulationRequest(CamelModel):
    member_id: int = Field(..., gt=0, description="AiSimulationSession.member_id")
    my_persona: PersonaSnapshot
    target_persona: PersonaSnapshot
    max_rounds: int = Field(default=10, ge=1, le=10)


class SimulationMessage(CamelModel):
    sequence_no: int = Field(..., ge=1)
    speaker: Literal["MY_PERSONA", "TARGET_PERSONA"]
    text: str


class SimulationStartedEvent(CamelModel):
    event: Literal["started"] = "started"
    session_id: int = Field(..., gt=0)
    status: Literal["RUNNING"] = "RUNNING"
    started_at: datetime


class SimulationMessageEvent(CamelModel):
    event: Literal["message"] = "message"
    session_id: int = Field(..., gt=0)
    message: SimulationMessage


class SimulationCompletedEvent(CamelModel):
    event: Literal["completed"] = "completed"
    session_id: int = Field(..., gt=0)
    status: Literal["ENDED"] = "ENDED"
    message_count: int = Field(..., ge=1)
    finished_at: datetime


class SimulationErrorEvent(CamelModel):
    event: Literal["error"] = "error"
    session_id: int = Field(..., gt=0)
    status: Literal["FAILED"] = "FAILED"
    code: str
    message: str


SimulationStreamEvent = (
    SimulationStartedEvent
    | SimulationMessageEvent
    | SimulationCompletedEvent
    | SimulationErrorEvent
)
```

</details>

`POST /simulation-sessions/{sessionId}/runs`는 `200 OK`와 `text/event-stream`을 반환합니다. 서버는 완성된 발화 하나마다 `message` 이벤트를 전송하며, 전체 대화가 끝나면 `completed` 이벤트를 전송하고 연결을 닫습니다. 클라이언트가 연결을 종료하면 서버도 진행 중인 LLM 요청을 취소하고 완성된 메시지만 저장한 뒤 `AiSimulationSession.status`를 `CANCELED`로 변경합니다.

> [!NOTE]
> LLM의 토큰 스트림은 AI 서버 내부에서 버퍼링하고, 발화가 완성된 뒤 `SimulationMessage` 단위로 전송합니다. 스트림이 시작된 뒤 발생한 오류는 HTTP 상태 코드를 바꿀 수 없으므로 `error` SSE 이벤트로 전달합니다. `POST` 응답 스트림은 브라우저의 `EventSource`가 아니라 `fetch`의 `ReadableStream`으로 처리합니다.

#### 2-3-2. 가상 소개팅 리포트 생성

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class SimulationReportRequest(CamelModel):
    report_id: int = Field(..., gt=0, description="백엔드가 선발급한 AiSimulationReport.id")
    messages: list[SimulationMessage] = Field(..., min_length=1)


class SimulationReportResponse(CamelModel):
    report_id: int = Field(..., gt=0, description="AiSimulationReport.id")
    session_id: int = Field(..., gt=0)
    status: Literal["COMPLETED"] = "COMPLETED"
    overall_score: Decimal | None = Field(default=None, ge=0, le=100)
    summary: str | None = None
    conversation_flow_grade: str | None = Field(default=None, min_length=1, max_length=1)
    question_exchange_grade: str | None = Field(default=None, min_length=1, max_length=1)
    interest_expression_grade: str | None = Field(default=None, min_length=1, max_length=1)
    initiative_balance_grade: str | None = Field(default=None, min_length=1, max_length=1)
    detail_result: dict[str, Any] | None = None
    created_at: datetime
    completed_at: datetime
```

</details>

#### 2-3-3. 연습 대화 메시지

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class PracticeMessageRequest(CamelModel):
    practice_chat_id: int = Field(..., gt=0, description="백엔드가 선발급한 AiPracticeChat.id")
    member_id: int = Field(..., gt=0)
    target_persona: PersonaSnapshot
    user_message: str = Field(..., min_length=1, max_length=500)
    is_retry: bool = False


class PracticeMessageResponse(CamelModel):
    practice_chat_id: int = Field(..., gt=0, description="AiPracticeChat.id")
    session_id: int = Field(..., gt=0, description="AiPracticeSession.id")
    ai_response: str | None = None
    status: Literal["GENERATING", "COMPLETED", "FAILED"]
    created_at: datetime
    completed_at: datetime | None = None
```

</details>

---

### 2-4) 관계 종료 메시지 위임

`ChatDelegation`을 작업 단위로 사용하고 `ChatMessage.delegation_id`로 AI가 작성한 실제 메시지를 연결합니다.

> [!TIP]
> **요청 데이터** : 위임·요청자 ID와 삭제되지 않은 텍스트 대화 이력

> [!TIP]
> **응답 데이터** : 임시 초안 3개 또는 실제 발신 문장과 종료 권고

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class ChatHistoryItem(CamelModel):
    message_id: int = Field(..., gt=0, description="ChatMessage.id")
    sequence_no: int = Field(..., ge=1)
    sender_member_id: int = Field(..., gt=0)
    message_type: Literal["TEXT", "IMAGE"]
    text_content: str | None = Field(default=None, max_length=1000)
    status: Literal["SENT", "FAILED"]
    created_at: datetime


class ExitDraftRequest(CamelModel):
    requester_member_id: int = Field(..., gt=0)
    messages: list[ChatHistoryItem] = Field(..., min_length=1)


class ExitDraftResponse(CamelModel):
    delegation_id: int = Field(..., gt=0)
    status: Literal["IN_PROGRESS"] = "IN_PROGRESS"
    drafts: list[str] = Field(..., min_length=3, max_length=3)


class ExitMessageRequest(CamelModel):
    requester_member_id: int = Field(..., gt=0)
    selected_draft: str = Field(..., min_length=1, max_length=1000)
    messages: list[ChatHistoryItem] = Field(..., min_length=1)


class ExitMessageResponse(CamelModel):
    delegation_id: int = Field(..., gt=0)
    status: Literal["COMPLETED"] = "COMPLETED"
    message: str = Field(..., min_length=1, max_length=1000)
    recommend_chat_end: bool
    end_reason: str | None = Field(default=None, max_length=30)
```

</details>

---

### 2-5) 관상 분석 및 궁합

관상 작업은 `FaceAnalysis`, 결과는 `FaceAnalysisResult`, 궁합 결과는 `FaceCompatibility`에 대응합니다.

> [!TIP]
> **요청 데이터** : 분석·결과 ID, 사진 참조 키, Vision 계측값 또는 기존 궁합 산출물

> [!TIP]
> **응답 데이터** : 정면 판정, 비동기 Job 정보, 관상·궁합 해석문

> [!NOTE]
> 얼굴 원본 계측값은 최초 관상 분석 요청에서만 사용하고 영구 저장하지 않습니다. 저장된 계측값이 없으므로 관상 재해석 API는 제공하지 않습니다.

> [!NOTE]
> `/face-compatibility-reports`의 `score`와 `detailReport`는 백엔드 또는 선행 분석에서 산출된 입력입니다. AI 서버는 이를 3문단으로 문장화하며, 백엔드는 문단을 `FaceCompatibility.detail_report JSON`에 함께 저장합니다.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class FaceAnalysisRequest(CamelModel):
    analysis_id: int = Field(..., gt=0, description="FaceAnalysis.id")
    result_id: int = Field(..., gt=0, description="백엔드가 선발급한 FaceAnalysisResult.id")
    member_id: int = Field(..., gt=0, description="FaceAnalysis.member_id")
    profile_image_id: int = Field(..., gt=0, description="ProfileImage.id")
    image_key: str = Field(..., max_length=500)
    measurements: dict[str, Any] = Field(..., description="Vision 계측 결과")
    is_retry: bool = False


class PhotoVerifyRequest(CamelModel):
    member_id: int = Field(..., gt=0)
    image_key: str = Field(..., max_length=500)


class PhotoVerifyResponse(CamelModel):
    profile_image_id: int = Field(..., gt=0)
    is_frontal: bool
    confidence: Decimal = Field(..., ge=0, le=1)
    reason: str | None = None


class FaceAnalysisResultData(CamelModel):
    result_id: int = Field(..., gt=0, description="FaceAnalysisResult.id")
    face_analysis_id: int = Field(..., gt=0, description="FaceAnalysisResult.face_analysis_id")
    summary: str
    created_at: datetime


class FaceCompatibilityReportRequest(CamelModel):
    compatibility_id: int = Field(..., gt=0, description="FaceCompatibility.id")
    member_result_id: int = Field(..., gt=0)
    target_result_id: int = Field(..., gt=0)
    member_summary: str = Field(..., description="member_result_id의 FaceAnalysisResult.summary")
    target_summary: str = Field(..., description="target_result_id의 FaceAnalysisResult.summary")
    score: Decimal = Field(..., ge=0, le=100)
    detail_report: dict[str, Any]


class FaceCompatibilityReportResponse(CamelModel):
    compatibility_id: int = Field(..., gt=0)
    score: Decimal = Field(..., ge=0, le=100)
    report: list[str] = Field(..., min_length=3, max_length=3)
    created_at: datetime
```

</details>

`POST /face-analyses`의 즉시 응답은 `JobAcceptedResponse`이며, 완료 후 `JobResponse.result`가 `FaceAnalysisResultData` 구조를 사용합니다.

---

### 2-6) 사주 분석 및 궁합

생년월일과 성별은 `Member`, 출생 시각은 `SajuProfile`, 분석 작업과 결과는 각각 `SajuAnalysis`, `SajuAnalysisResult`, 궁합은 `SajuCompatibility`에 대응합니다.

> [!TIP]
> **요청 데이터** : 분석·결과 ID, 생년월일시·성별 또는 기존 궁합 산출물

> [!TIP]
> **응답 데이터** : 비동기 Job 정보, 사주 풀이 또는 궁합 해석문

> [!NOTE]
> `/saju-compatibility-reports`의 `score`와 `detailResult`는 백엔드 또는 선행 분석에서 산출된 입력입니다. AI 서버는 이를 3문단으로 문장화하며, 백엔드는 문단을 `SajuCompatibility.detail_result JSON`에 함께 저장합니다.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class SajuReadingRequest(CamelModel):
    analysis_id: int = Field(..., gt=0, description="SajuAnalysis.id")
    result_id: int = Field(..., gt=0, description="백엔드가 선발급한 SajuAnalysisResult.id")
    member_id: int = Field(..., gt=0)
    birth_date: date
    birth_time: str | None = Field(default=None, max_length=20)
    sex: Literal["FEMALE", "MALE"]
    is_retry: bool = False


class SajuReadingResultData(CamelModel):
    result_id: int = Field(..., gt=0, description="SajuAnalysisResult.id")
    saju_analysis_id: int = Field(..., gt=0, description="SajuAnalysisResult.saju_analysis_id")
    summary: str
    detail_result: dict[str, Any]
    created_at: datetime


class SajuCompatibilityReportRequest(CamelModel):
    compatibility_id: int = Field(..., gt=0, description="SajuCompatibility.id")
    requester_result_id: int = Field(..., gt=0)
    target_result_id: int = Field(..., gt=0)
    requester_summary: str = Field(..., description="requester_result_id의 SajuAnalysisResult.summary")
    target_summary: str = Field(..., description="target_result_id의 SajuAnalysisResult.summary")
    score: Decimal = Field(..., ge=0, le=100)
    detail_result: dict[str, Any]


class SajuCompatibilityReportResponse(CamelModel):
    compatibility_id: int = Field(..., gt=0)
    score: Decimal = Field(..., ge=0, le=100)
    report: list[str] = Field(..., min_length=3, max_length=3)
    created_at: datetime
```

</details>

`POST /saju-readings`의 즉시 응답은 `JobAcceptedResponse`이며, 완료 후 `JobResponse.result`가 `SajuReadingResultData` 구조를 사용합니다.

---

### 2-7) 비동기 작업 조회

관상·사주 등 비동기 작업은 AI 서버의 작업 저장소에서 관리합니다. 가상 소개팅 실행은 이 Job API를 사용하지 않고 요청 연결에서 직접 SSE를 반환합니다. 현재 `erd.js`에는 Job 엔터티가 없으므로 재시작 후에도 상태 조회가 필요하다면 Redis 또는 RDB Job 테이블 등 별도 영속화 수단이 필요합니다.

> [!TIP]
> **요청 데이터** : 경로 변수 `jobId`

> [!TIP]
> **응답 데이터** : 상태·진행률·결과 또는 오류

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class JobError(CamelModel):
    code: str
    message: str


class JobResponse(CamelModel):
    job_id: str
    resource_type: JobResourceType
    resource_id: int = Field(..., gt=0)
    status: AsyncJobStatus
    progress: int = Field(..., ge=0, le=100)
    result: dict[str, Any] | None = None
    error: JobError | None = None
    created_at: datetime
    updated_at: datetime
```

</details>

---

### 2-8) AI 내부 JSON 스키마

다음 필드는 ERD에서 `JSON`이거나 DB에 저장되지 않는 전송 전용 값입니다. 현재 키 집합이 확정되지 않아 `dict[str, Any]`로 두었으며, 구현 전 백엔드와 `schemaVersion` 및 세부 키를 별도 확정해야 합니다.

| Pydantic 필드 | ERD 또는 저장 위치 | 현재 상태 |
| --- | --- | --- |
| `personality_summary` | `Persona.personality_summary` | 키 미확정 |
| `style_profile` | `Persona.personality_summary` 일부 | API 전송 전용 구조 미확정 |
| `SimulationMessage` | `AiSimulationMessage.content` | 완성된 메시지 이벤트마다 1행으로 저장하는 계약 후보 |
| `detail_result` | `AiSimulationReport.detail_result`, `SajuAnalysisResult.detail_result`, `SajuCompatibility.detail_result` | 도메인별 키 미확정 |
| `detail_report` | `FaceCompatibility.detail_report` | 리포트 문단 포함 방식 미확정 |
| `measurements` | 현재 대응 컬럼 없음 | `FaceAnalysis.input_snapshot` 추가 여부 확인 필요 |

> [!WARNING]
> 이 절의 미확정 JSON 키를 구현 코드에서 Enum이나 필수 필드로 고정하지 않습니다. 계약이 확정되면 전용 Pydantic 모델로 교체합니다.

---

## 3. API 역할 및 연동 관계

### 3-1) 시스템 아키텍처

```text
USER
  ↕
Frontend
  ↕
Backend API Server
  ├─→ RDB
  │    ├─ 사용자·프로필·사진 메타데이터
  │    ├─ 페르소나·분석 작업·분석 결과
  │    └─ 매칭·채팅·AI 위임 데이터
  ├─→ Object Storage (`imageKey`로 사진 참조)
  └─→ AI API Server (FastAPI)
       ├─ 페르소나 생성·특성/말투 추출
       ├─ 가상 소개팅·대화 연습·관계 종료 문장 생성
       ├─ 관상·사주 분석 및 궁합 리포트 생성
       ├─ 가상 소개팅 메시지 SSE 스트리밍
       └─ 관상·사주 비동기 Job 상태 조회
```

권장 책임 경계는 다음과 같습니다.

- 백엔드는 인증·인가, 리소스 ID 생성, DB 조회·저장, 트랜잭션을 담당합니다.
- AI 서버는 요청으로 전달된 데이터만 처리하고 결과와 전달받은 리소스 ID를 반환합니다.
- `memberId`, `sessionId`, `analysisId`, `roomId`의 소유권 검증은 AI 서버 호출 전에 백엔드가 수행합니다.
- 사진 원본과 카카오톡 원문은 최소한으로 전달하며 AI 서버 로그에 남기지 않습니다.
- 경로 ID와 본문 ID를 함께 받는 API는 두 값이 다르면 `400 Bad Request`를 반환합니다.

### 3-2) 데이터 저장소 역할 분리

#### RDB (관계형 데이터)

- 회원, 프로필, 페르소나, 분석 작업, 분석 결과, 채팅과 위임 상태의 기준 데이터입니다.
- AI 서버가 반환한 결과는 백엔드가 트랜잭션으로 저장합니다.

#### Object Storage (파일 데이터)

- 프로필 사진 원본을 저장하며 RDB에는 `ProfileImage.image_key`만 보관합니다.
- AI 서버에는 권한과 만료 시간이 제한된 참조 URL 또는 스트림을 전달하는 방식을 권장합니다.

#### AI 작업 저장소 및 전송 전용 데이터

- Job 상태는 현재 ERD 밖의 저장소에서 관리합니다.
- 카카오톡 원문, 얼굴 계측값, 임시 관계 종료 초안은 별도 정책이 없다면 영구 저장하지 않습니다.

### 3-3) API와 ERD 매핑

| 엔드포인트                                                           | 입력 기준 엔터티                                   | 결과 저장 엔터티                                                    | 비고                                         |
| --------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------ |
| `/personas/{buildId}/build-answers`                             | `PersonaBuild`                              | `PersonaBuild.input_data`, `status`                          | 질문 진행 상태 저장 방식은 백엔드와 확정 필요                 |
| `/personas/{buildId}/build-summary`                             | `PersonaBuild`                              | `Persona`, `PersonaTrait`                                    | 완료 시 `PersonaBuild.finished_at` 갱신         |
| `/personas/{personaId}/trait-extractions`                       | `AiPracticeSession`, `AiPracticeChat`       | `PersonaTrait`                                               | 관찰 횟수는 `observation_count`에 반영             |
| `/personas/{personaId}/style-extractions`                       | `PersonaBuild` + API 전송 원문                  | `Persona`                                                    | 원문을 저장하려면 별도 정책 필요                         |
| `/profile-images/{profileImageId}/verifications`                | `ProfileImage`                              | `ProfileImage.is_frontal`, `Member.face_verification_status` | 사진은 `image_key`로 참조                        |
| `/simulation-sessions/{sessionId}/runs`                         | `AiSimulationSession`, `Persona`            | `AiSimulationMessage`, `AiSimulationSession`                 | 완성된 메시지마다 SSE 전송·저장, 연결 종료 시 `CANCELED` 처리 |
| `/simulation-sessions/{sessionId}/reports`                      | `AiSimulationMessage`                       | `AiSimulationReport`                                         | 점수·4개 등급·상세 JSON 저장                        |
| `/practice-sessions/{sessionId}/messages`                       | `AiPracticeSession`, `Persona`              | `AiPracticeChat`                                             | 재시도 여부는 `is_retry` 사용                      |
| `/chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts`   | `ChatRoom`, `ChatMessage`, `ChatDelegation` | 일시 응답 또는 별도 캐시                                               | ERD에는 초안 전용 컬럼 없음                          |
| `/chat-rooms/{roomId}/exit-delegations/{delegationId}/messages` | `ChatDelegation`, `ChatMessage`             | `ChatMessage`, `ChatDelegation`                              | 실제 메시지에 `delegation_id` 연결                 |
| `/face-analyses`                                                | `FaceAnalysis`, `ProfileImage`              | `FaceAnalysisResult`, `FaceAnalysis`                         | 계측값 저장 위치는 ERD 보완 필요                       |
| `/saju-readings`                                                | `Member`, `SajuProfile`, `SajuAnalysis`     | `SajuAnalysisResult`, `SajuAnalysis`                         | 요청 스냅샷은 `input_snapshot`에 저장               |
| `/face-compatibility-reports`                                   | `FaceCompatibility`, `FaceAnalysisResult`   | `FaceCompatibility.detail_report`                            | 3문단 리포트 반환                                 |
| `/saju-compatibility-reports`                                   | `SajuCompatibility`, `SajuAnalysisResult`   | `SajuCompatibility.detail_result`                            | 3문단 리포트 반환                                 |
| `/jobs/{jobId}`                                                 | AI 작업 저장소                                   | AI 작업 저장소                                                    | 현재 ERD에 Job 엔터티 없음                         |

### 3-4) 주요 처리 흐름

가상 소개팅은 요청 연결을 유지하면서 완성된 메시지를 순서대로 전송합니다.

```text
Backend → AI API : POST /simulation-sessions/{sessionId}/runs
AI API → Backend : started SSE
AI API → Backend : message SSE
Backend → RDB    : 완성된 메시지 저장
AI API → Backend : message SSE
Backend → RDB    : 완성된 메시지 저장
AI API → Backend : completed SSE
Backend → RDB    : 세션 상태를 ENDED로 저장
```

클라이언트가 스트림을 중간에 종료하면 백엔드는 AI API 연결도 종료합니다. AI API는 진행 중인 LLM 요청을 취소하고, 백엔드는 이미 받은 완성 메시지만 유지한 뒤 세션 상태를 `CANCELED`로 저장합니다. 토큰 일부나 완성되지 않은 발화는 저장하지 않습니다.

관상·사주 등 나머지 장시간 작업은 비동기 Job으로 처리합니다.

```text
Backend                         AI API                         RDB
   │                              │                            │
   ├─ 분석 작업 레코드 생성 ──────────────────────────────────→│
   │                              │                            │
   ├─ 리소스 ID + 입력 데이터 ───→│                            │
   │←──── 202 + jobId ────────────┤                            │
   │                              ├─ 모델 추론                  │
   ├─ GET /jobs/{jobId} ─────────→│                            │
   │←──── COMPLETED + result ─────┤                            │
   │                              │                            │
   ├─ 결과·상태 저장 ─────────────────────────────────────────→│
```

### 3-5) ERD에서 추가 확정이 필요한 항목

- `RecommendationBatch`, `RecommendationItem`, `FaceRecommendationBatch`, `FaceRecommendationItem`, `SajuRecommendationBatch`, `SajuRecommendationItem`에 대응하는 추천 생성 API는 기존 API 초안에 없어서 이번 엔드포인트 목록에는 추가하지 않았습니다.
- `ChatDelegation`에는 `chat_room_id`가 없습니다. 위임과 채팅방을 직접 연결해야 한다면 FK 추가를 검토해야 합니다.
- 현재 ERD에는 Job 조회용 엔터티가 없습니다. 비동기 작업 상태를 재시작 후에도 조회해야 한다면 별도 저장 위치를 확정해야 합니다.
- `PersonaBuild.status`, `SajuAnalysis.status`, `AiSimulationSession.status`와 리포트 등급의 허용 값은 ERD 주석에 없으므로 Enum 확정이 필요합니다.
- `ChatParticipant.last_read_sequence_no`는 이름과 달리 `Date`로 선언되어 있습니다. 이번 API에서는 사용하지 않았으며 백엔드 ERD 타입 확인이 필요합니다.
- 관계 종료 권고는 `Match.end_reason`을 자동 변경하지 않습니다. 실제 매치·채팅방 종료 여부와 종료 사유는 백엔드 정책으로 결정합니다.

---

## 4. API 요청 및 응답 예시

> [!TIP]
> 아래 예시는 외부 JSON 규격이므로 모두 `camelCase`를 사용합니다. 관상·사주 비동기 생성 API의 `jobId`는 예시 문자열입니다.

### 4-1) 페르소나 API

#### - 엔드포인트 : `POST /ai/api/v1/personas/500/build-answers`

기능 : 첫 질문을 생성하거나 이전 답변을 판정하여 다음 기본 질문·추가 질문을 반환합니다.

**요청 예시**

```json
{
  "memberId": 15,
  "questionNo": 1,
  "question": null,
  "answer": null,
  "followup": null
}
```

**응답 예시**

```json
{
  "buildId": 500,
  "decision": "QUESTION_READY",
  "currentQuestionNo": 1,
  "nextQuestion": {
    "questionNo": 1,
    "question": "갈등이 생기면 어떻게 해결하는 편인가요?",
    "isFollowup": false
  }
}
```

#### - 엔드포인트 : `POST /ai/api/v1/personas/500/build-summary`

기능 : 완료된 페르소나 문답을 시스템 프롬프트, 성향 요약과 특성 후보로 변환합니다.

**요청 예시**

```json
{
  "memberId": 15,
  "buildType": "QUESTION_ANSWER",
  "inputData": {
    "questions": [
      {
        "questionNo": 1,
        "question": "갈등이 생기면 어떻게 해결하는 편인가요?",
        "answer": "대부분 직접 이야기해요.",
        "followup": null
      },
      {
        "questionNo": 2,
        "question": "연락은 얼마나 자주 하는 편인가요?",
        "answer": "자주 하는 편이에요.",
        "followup": null
      },
      {
        "questionNo": 3,
        "question": "연애할 때 가장 중요한 것은 무엇인가요?",
        "answer": "신뢰가 가장 중요해요.",
        "followup": null
      },
      {
        "questionNo": 4,
        "question": "서운한 일이 생기면 어떻게 표현하나요?",
        "answer": "생각을 정리한 뒤 말해요.",
        "followup": null
      },
      {
        "questionNo": 5,
        "question": "연인과 시간을 어떻게 보내는 걸 좋아하나요?",
        "answer": "같이 활동하는 걸 좋아해요.",
        "followup": null
      }
    ]
  }
}
```

**응답 예시**

```json
{
  "buildId": 500,
  "memberId": 15,
  "status": "COMPLETED",
  "systemPrompt": "상대의 의견을 직접 확인하고 함께 활동하는 대화를 선호한다.",
  "personalitySummary": {
    "communication": "DIRECT",
    "contactFrequency": "HIGH"
  },
  "traits": [
    {
      "category": "COMMUNICATION",
      "label": "직접대화형",
      "observationCount": 2
    }
  ]
}
```

#### - 엔드포인트 : `POST /ai/api/v1/personas/720/trait-extractions`

기능 : 완료된 연습 대화에서 기존 페르소나에 누적할 특성 후보를 추출합니다.

**요청 예시**

```json
{
  "buildId": 501,
  "memberId": 15,
  "practiceSessionId": 801,
  "messages": [
    {
      "practiceChatId": 9001,
      "userMessage": "주말에는 전시회를 자주 봐요.",
      "aiResponse": "어떤 전시를 좋아하세요?",
      "createdAt": "2026-09-03T16:00:00+09:00"
    }
  ]
}
```

**응답 예시**

```json
{
  "buildId": 501,
  "status": "COMPLETED",
  "traits": [
    {
      "category": "INTEREST",
      "label": "전시관람",
      "observationCount": 1
    }
  ]
}
```

#### - 엔드포인트 : `POST /ai/api/v1/personas/720/style-extractions`

기능 : 카카오톡 내보내기 원문에서 말투 특징과 시스템 프롬프트 보정문을 생성합니다.

**요청 예시**

```json
{
  "buildId": 502,
  "memberId": 15,
  "fileName": "KakaoTalkChats.txt",
  "exportedText": "[회원] 안녕! 오늘 하루는 어땠어?",
  "sourceFromAt": "2026-08-01T00:00:00+09:00",
  "sourceToAt": "2026-08-31T23:59:59+09:00"
}
```

**응답 예시**

```json
{
  "buildId": 502,
  "status": "COMPLETED",
  "sourceMessageCount": 1,
  "styleProfile": {
    "tone": "FRIENDLY",
    "sentenceLength": "SHORT"
  },
  "systemPromptPatch": "친근한 반말과 짧은 문장을 사용한다."
}
```

### 4-2) 사진·가상 소개팅·연습 대화 API

#### - 엔드포인트 : `POST /ai/api/v1/profile-images/301/verifications`

기능 : 프로필 사진이 관상 분석에 사용할 수 있는 정면 사진인지 판정합니다.

**요청 예시**

```json
{
  "memberId": 15,
  "imageKey": "profiles/15/main.jpg"
}
```

**응답 예시**

```json
{
  "profileImageId": 301,
  "isFrontal": true,
  "confidence": 0.97,
  "reason": null
}
```

#### - 엔드포인트 : `POST /ai/api/v1/simulation-sessions/1001/runs`

기능 : 두 페르소나의 대화를 생성하고, 완성된 발화를 메시지 단위 SSE로 반환합니다.

**요청 예시**

```json
{
  "memberId": 15,
  "myPersona": {
    "personaId": 720,
    "memberId": 15,
    "systemPrompt": "차분하고 직접적으로 대화한다.",
    "personalitySummary": null
  },
  "targetPersona": {
    "personaId": 721,
    "memberId": 29,
    "systemPrompt": "활발하고 질문을 자주 한다.",
    "personalitySummary": null
  },
  "maxRounds": 10
}
```

**응답 예시 (`200 OK`, `Content-Type: text/event-stream`)**

```text
event: started
data: {"event":"started","sessionId":1001,"status":"RUNNING","startedAt":"2026-09-03T16:00:00+09:00"}

event: message
data: {"event":"message","sessionId":1001,"message":{"sequenceNo":1,"speaker":"MY_PERSONA","text":"안녕하세요. 만나서 반가워요."}}

event: message
data: {"event":"message","sessionId":1001,"message":{"sequenceNo":2,"speaker":"TARGET_PERSONA","text":"저도 반가워요. 오늘 하루는 어떠셨어요?"}}

event: completed
data: {"event":"completed","sessionId":1001,"status":"ENDED","messageCount":20,"finishedAt":"2026-09-03T16:01:00+09:00"}
```

#### - 엔드포인트 : `POST /ai/api/v1/simulation-sessions/1001/reports`

기능 : 가상 소개팅 대화의 점수, 요약, 4개 평가 등급과 상세 결과를 생성합니다.

**요청 예시**

```json
{
  "reportId": 1101,
  "messages": [
    {
      "sequenceNo": 1,
      "speaker": "MY_PERSONA",
      "text": "안녕하세요. 만나서 반가워요."
    }
  ]
}
```

**응답 예시**

```json
{
  "reportId": 1101,
  "sessionId": 1001,
  "status": "COMPLETED",
  "overallScore": 82.5,
  "summary": "질문과 호응이 자연스럽게 이어졌습니다.",
  "conversationFlowGrade": "A",
  "questionExchangeGrade": "B",
  "interestExpressionGrade": "A",
  "initiativeBalanceGrade": "B",
  "detailResult": {
    "strengths": ["적절한 맞장구"]
  },
  "createdAt": "2026-09-03T16:04:50+09:00",
  "completedAt": "2026-09-03T16:05:00+09:00"
}
```

#### - 엔드포인트 : `POST /ai/api/v1/practice-sessions/801/messages`

기능 : 지정된 상대 페르소나 말투로 사용자의 연습 메시지에 응답합니다.

**요청 예시**

```json
{
  "practiceChatId": 9001,
  "memberId": 15,
  "targetPersona": {
    "personaId": 721,
    "memberId": 29,
    "systemPrompt": "활발하고 질문을 자주 한다.",
    "personalitySummary": null
  },
  "userMessage": "오늘 어떤 하루를 보냈어요?",
  "isRetry": false
}
```

**응답 예시**

```json
{
  "practiceChatId": 9001,
  "sessionId": 801,
  "aiResponse": "오전에는 일하고 저녁에는 산책했어요.",
  "status": "COMPLETED",
  "createdAt": "2026-09-03T16:10:00+09:00",
  "completedAt": "2026-09-03T16:10:02+09:00"
}
```

### 4-3) 관계 종료 메시지 API

#### - 엔드포인트 : `POST /ai/api/v1/chat-rooms/2001/exit-delegations/3001/drafts`

기능 : 저장하지 않는 임시 관계 종료 메시지 초안 3개를 생성합니다.

**요청 예시**

```json
{
  "requesterMemberId": 15,
  "messages": [
    {
      "messageId": 12001,
      "sequenceNo": 20,
      "senderMemberId": 15,
      "messageType": "TEXT",
      "textContent": "우리 관계에 대해 이야기하고 싶어.",
      "status": "SENT",
      "createdAt": "2026-09-03T15:50:00+09:00"
    }
  ]
}
```

**응답 예시**

```json
{
  "delegationId": 3001,
  "status": "IN_PROGRESS",
  "drafts": [
    "좋은 분이지만 관계를 여기서 마무리하고 싶어요.",
    "고민 끝에 더는 만남을 이어가기 어렵다고 생각했어요.",
    "그동안 감사했고 앞으로 좋은 인연 만나시길 바랄게요."
  ]
}
```

#### - 엔드포인트 : `POST /ai/api/v1/chat-rooms/2001/exit-delegations/3001/messages`

기능 : 선택한 초안을 대화 맥락에 맞게 보정하고 채팅 종료 권고를 반환합니다.

**요청 예시**

```json
{
  "requesterMemberId": 15,
  "selectedDraft": "좋은 분이지만 관계를 여기서 마무리하고 싶어요.",
  "messages": [
    {
      "messageId": 12001,
      "sequenceNo": 20,
      "senderMemberId": 15,
      "messageType": "TEXT",
      "textContent": "우리 관계에 대해 이야기하고 싶어.",
      "status": "SENT",
      "createdAt": "2026-09-03T15:50:00+09:00"
    }
  ]
}
```

**응답 예시**

```json
{
  "delegationId": 3001,
  "status": "COMPLETED",
  "message": "좋은 분이지만 관계를 여기서 마무리하고 싶어요.",
  "recommendChatEnd": true,
  "endReason": "AI_DELEGATION_COMPLETED"
}
```

### 4-4) 관상·사주 API

#### - 엔드포인트 : `POST /ai/api/v1/face-analyses`

기능 : 얼굴 계측값을 바탕으로 관상 분석 작업을 접수하고 `jobId`를 반환합니다.

**요청 예시**

```json
{
  "analysisId": 4001,
  "resultId": 4101,
  "memberId": 15,
  "profileImageId": 301,
  "imageKey": "profiles/15/main.jpg",
  "measurements": {
    "faceRatio": 1.42,
    "eyeDistanceRatio": 0.31
  },
  "isRetry": false
}
```

**응답 예시**

```json
{
  "jobId": "job_face_4001",
  "resourceType": "FACE_ANALYSIS",
  "resourceId": 4001,
  "status": "QUEUED"
}
```

#### - 엔드포인트 : `POST /ai/api/v1/saju-readings`

기능 : 회원의 생년월일시와 성별로 사주 풀이 작업을 접수하고 `jobId`를 반환합니다.

**요청 예시**

```json
{
  "analysisId": 5001,
  "resultId": 5101,
  "memberId": 15,
  "birthDate": "1997-04-12",
  "birthTime": "14:30",
  "sex": "FEMALE",
  "isRetry": false
}
```

**응답 예시**

```json
{
  "jobId": "job_saju_5001",
  "resourceType": "SAJU_ANALYSIS",
  "resourceId": 5001,
  "status": "QUEUED"
}
```

#### - 엔드포인트 : `POST /ai/api/v1/face-compatibility-reports`

기능 : 선행 관상 궁합 점수와 상세 결과를 사용자용 3문단 리포트로 문장화합니다.

**요청 예시**

```json
{
  "compatibilityId": 6001,
  "memberResultId": 4101,
  "targetResultId": 4102,
  "memberSummary": "차분하고 안정적인 인상입니다.",
  "targetSummary": "활기차고 친근한 인상입니다.",
  "score": 84.3,
  "detailReport": {
    "balance": "GOOD"
  }
}
```

**응답 예시**

```json
{
  "compatibilityId": 6001,
  "score": 84.3,
  "report": [
    "두 사람은 첫인상에서 안정감을 주고받습니다.",
    "표현 방식의 차이를 대화로 조율하면 좋습니다.",
    "서로의 생활 리듬을 존중할수록 관계가 안정됩니다."
  ],
  "createdAt": "2026-09-03T16:20:00+09:00"
}
```

#### - 엔드포인트 : `POST /ai/api/v1/saju-compatibility-reports`

기능 : 선행 사주 궁합 점수와 상세 결과를 사용자용 3문단 리포트로 문장화합니다.

**요청 예시**

```json
{
  "compatibilityId": 7001,
  "requesterResultId": 5101,
  "targetResultId": 5102,
  "requesterSummary": "신중하고 계획적인 성향입니다.",
  "targetSummary": "유연하고 표현력이 좋은 성향입니다.",
  "score": 79.8,
  "detailResult": {
    "elementBalance": "COMPLEMENTARY"
  }
}
```

**응답 예시**

```json
{
  "compatibilityId": 7001,
  "score": 79.8,
  "report": [
    "서로 부족한 기운을 보완하는 조합입니다.",
    "결정 속도가 다를 수 있어 충분한 대화가 필요합니다.",
    "공동 목표를 세우면 장점이 잘 드러납니다."
  ],
  "createdAt": "2026-09-03T16:25:00+09:00"
}
```

### 4-5) 비동기 Job API

#### - 엔드포인트 : `GET /ai/api/v1/jobs/job_face_4001`

기능 : 비동기 작업의 현재 상태, 진행률, 결과 또는 오류를 조회합니다.

**응답 예시**

```json
{
  "jobId": "job_face_4001",
  "resourceType": "FACE_ANALYSIS",
  "resourceId": 4001,
  "status": "COMPLETED",
  "progress": 100,
  "result": {
    "resultId": 4101,
    "faceAnalysisId": 4001,
    "summary": "균형 잡힌 인상으로 해석됩니다.",
    "createdAt": "2026-09-03T16:30:00+09:00"
  },
  "error": null,
  "createdAt": "2026-09-03T16:29:50+09:00",
  "updatedAt": "2026-09-03T16:30:00+09:00"
}
```

#### Status Code

| Status Code | Message | Description |
| --- | --- | --- |
| 200 | `{FUNCTION_NAME}_SUCCESS` | 동기 요청, SSE 스트림 연결 또는 조회 성공 |
| 202 | `{FUNCTION_NAME}_ACCEPTED` | 관상·사주 등 비동기 작업 접수 성공 |
| 400 | `{FUNCTION_NAME}_BAD_REQUEST` | 요청 형식 또는 경로·본문 ID 불일치 |
| 404 | `{RESOURCE_NAME}_NOT_FOUND` | 작업 또는 대상 리소스를 찾을 수 없음 |
| 409 | `{FUNCTION_NAME}_CONFLICT` | 이미 완료·진행 중인 작업과 충돌 |
| 422 | `{FUNCTION_NAME}_VALIDATION_ERROR` | Pydantic 유효성 검사 실패 |
| 500 | `{FUNCTION_NAME}_INTERNAL_SERVER_ERROR` | AI 서버 처리 중 오류 |
| 503 | `{FUNCTION_NAME}_MODEL_UNAVAILABLE` | 모델 제공자 또는 작업 저장소 일시 장애 |
