
작성일 : YYYY년 M월 D일  
수정일 : YYYY년 M월 D일  
작성자 : [lena.cho](https://github.com/HyeerinCho), [yuta.jeong](https://github.com/hrunj1230)

> [!IMPORTANT]
> YYYY/MM/DD 업데이트  
> (수정) [API 엔드포인트 목록](#1-api-엔드포인트-목록) 변경 사유 요약

---

## 목차

1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [API 입출력 명세](#2-api-입출력-명세)
3. [API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
4. [API 요청 및 응답 예시](#4-api-요청-및-응답-예시)

---

## 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트 | 기능 설명 |
|---|---|---|
| POST | `/ai/api/v1/onboarding/answers` | 사용자 답변을 판정하고 다음 온보딩 질문을 반환 |
| POST | `/ai/api/v1/onboarding/summary` | 온보딩 10문항의 답변을 최대 5개의 가치관·성향 특성으로 요약 |
| POST | `/ai/api/v1/persona` | MBTI·라이프스타일·가치관·말투를 조합해 하나의 페르소나를 생성·학습 |
| POST | `/ai/api/v1/persona/traits/extract` | 연습 대화에서 사용자의 성향·관심사 특성 후보를 추출 |
| POST | `/ai/api/v1/persona/style/extract` | 카카오톡 내보내기 파일에서 사용자의 말투 프로필을 추출 |
| GET·DELETE | `/ai/api/v1/persona/traits` | 저장된 사용자 특성을 조회하거나 삭제 |
| POST | `/ai/api/v1/photos/verify` | 대표 사진의 정면 여부를 판정 |
| POST | `/ai/api/v1/simulation` | 두 페르소나 간 8라운드 AI 가상 소개팅을 실행 |
| POST | `/ai/api/v1/simulation/{sessionId}/report` | 가상 소개팅 대화를 분석해 궁합 리포트를 생성 |
| POST | `/ai/api/v1/practice/sessions/{sessionId}/messages` | 상대 페르소나가 사용자의 연습 대화 메시지에 응답 |
| POST | `/ai/api/v1/chats/{roomId}/exit-delegation/drafts` | 관계를 마무리하기 위한 메시지 초안 3개를 생성 |
| POST | `/ai/api/v1/chats/{roomId}/exit-delegation/messages` | 실제 발신할 관계 정리 메시지 1건과 종료 권고를 반환 |
| POST | `/ai/api/v1/face/analyses` | 얼굴 이미지의 Vision 계측 결과를 기반으로 관상을 분석하고 풀이를 생성 |
| POST | `/ai/api/v1/face/analyses/{analysisId}/reinterpret` | 저장된 얼굴 계측값을 기반으로 관상 해석·풀이를 재생성 |
| POST | `/ai/api/v1/saju/readings` | 생년월일시분을 기반으로 사주를 구성하고 운세를 풀이 |
| POST | `/ai/api/v1/face/compatibility` | 최대 50명의 후보에 대해 관상 궁합 점수를 계산 |
| POST | `/ai/api/v1/saju/compatibility` | 최대 50명의 후보에 대해 사주 궁합 점수를 계산 |
| POST | `/ai/api/v1/face/compatibility/report` | 관상 궁합 결과를 기반으로 3문단의 궁합 리포트를 생성 |
| POST | `/ai/api/v1/saju/compatibility/report` | 사주 궁합 결과를 기반으로 3문단의 궁합 리포트를 생성 |
| GET | `/ai/api/v1/jobs/{jobId}` | 비동기 작업의 상태와 결과를 조회 |
| GET | `/ai/api/v1/jobs/{jobId}/events` | 비동기 작업의 진행률과 중간 산출물을 SSE로 스트리밍 |

## 2. API 입출력 명세

### 2-1) 공통 Enum

여러 API에서 공통으로 사용하는 기준 값(Enum) 목록입니다.

- Element : 관상, 사주, 궁합 채점, 궁합 리포트
- ElementRelation : 관상 궁합, 사주 궁합
- ConfidenceLevel : 가치관 특성 요약, 말투 추출
- Speaker : 시뮬레이션, 연습 대화, 대화 정리
- Grade : 시뮬 리포트

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
# ─────────────────────────────────────────────
# 1. 공통 Enum
# ─────────────────────────────────────────────
class Element(str, Enum):
    WOOD = "WOOD"
    FIRE = "FIRE"
    EARTH = "EARTH"
    METAL = "METAL"
    WATER = "WATER"


class CompatRelation(str, Enum):
    GENERATED_BY = "GENERATED_BY"      # 피생 · 90
    GENERATING = "GENERATING"          # 상생 · 85
    SAME = "SAME"                      # 비화 · 70
    CONTROLLING = "CONTROLLING"        # 상극 · 55
    CONTROLLED_BY = "CONTROLLED_BY"    # 피극 · 45


class ConfidenceLevel(str, Enum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"


class ImageMimeType(str, Enum):
    JPEG = "image/jpeg"
    PNG = "image/png"
    HEIC = "image/heic"
    HEIF = "image/heif"


class Speaker(str, Enum):
    ME = "ME"
    PARTNER = "PARTNER"


class FacePart(str, Enum):
    FOREHEAD = "FOREHEAD"
    EYES = "EYES"
    EYEBROWS = "EYEBROWS"
    NOSE = "NOSE"
    MOUTH = "MOUTH"
    JAW = "JAW"


class JobStatus(str, Enum):
    QUEUED = "QUEUED"
    RUNNING = "RUNNING"
    SUCCEEDED = "SUCCEEDED"
    FAILED = "FAILED"
    CANCELED = "CANCELED"


class ErrorCode(str, Enum):
    MODEL_TIMEOUT = "MODEL_TIMEOUT"
    TRAIT_DICTIONARY_EMPTY = "TRAIT_DICTIONARY_EMPTY"   # 400
    CONTENT_TOO_SHORT = "CONTENT_TOO_SHORT"             # 422
    FACE_NOT_DETECTED = "FACE_NOT_DETECTED"             # 422
    IMAGE_TOO_LARGE = "IMAGE_TOO_LARGE"
    UNSUPPORTED_FORMAT = "UNSUPPORTED_FORMAT"
    SAFETY_BLOCKED = "SAFETY_BLOCKED"


class Feature(str, Enum):
    ONBOARDING = "ONBOARDING"
    PERSONA = "PERSONA"
    TRAIT = "TRAIT"
    STYLE = "STYLE"
    PHOTO = "PHOTO"
    SIMULATION = "SIMULATION"
    PRACTICE = "PRACTICE"
    EXIT = "EXIT"
    FACE = "FACE"
    SAJU = "SAJU"
    COMPAT = "COMPAT"


class Stage(str, Enum):
    FACE_VISION = "FACE_VISION"
    FACE_INTERPRET = "FACE_INTERPRET"
    FACE_READING = "FACE_READING"
    SAJU_COMPUTE = "SAJU_COMPUTE"
    SAJU_NARRATE = "SAJU_NARRATE"


class SafetyVerdict(str, Enum):
    PASS = "PASS"
    BLOCKED = "BLOCKED"
    FLAGGED = "FLAGGED"
```

</details>

---

### 2-2) {도메인 이름}

이 도메인이 무엇을 하는지 1~2줄 설명.

#### 2-2-1. {요청에 쓰이는 기본 데이터}

어떤 정보를 담는지 한 줄 설명.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class UserData(BaseModel):
    """모델 설명"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    id: int = Field(
        ...,
        description="사용자 테이블의 PK (snowflake)",
        json_schema_extra={"example": 123456789},
    )
    nickname: str = Field(
        min_length=2,
        max_length=10,
        description="닉네임 (2-10자, 공백 및 특수문자 금지)",
    )
```

</details>

#### 2-2-2. {부가 데이터}

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class SubData(BaseModel):
    """모델 설명"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    field_a: str = Field(..., description="설명")
    field_b: int = Field(..., description="설명")
```

</details>

#### 2-2-3. {도메인} API 요청/응답

> [!TIP]
> **요청 데이터** : 기본 데이터, 부가 데이터 리스트

> [!TIP]
> **응답 데이터** : 처리 성공 여부, 대상 ID

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
# Request
class SomeRequest(BaseModel):
    """요청 모델 설명"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    user_data: UserData = Field(..., description="설명")
    sub_data: List[SubData] = Field(..., description="설명")


# Response
class SomeResponse(BaseModel):
    """응답 모델 설명"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    success: bool = Field(..., description="API 호출 성공 여부")
    user_id: int = Field(..., description="처리된 사용자 고유 ID")
```

</details>

---

### 2-3) {두 번째 도메인}

(2-2와 동일한 구조로 반복: 입력 데이터 → 출력 아이템 → 요청/응답 모델)

---

### 2-4) {내부 스키마}

AI 엔진 내부에서만 사용되는 데이터 구조.

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class InternalSchema(BaseModel):
    """내부 스키마 설명"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    name: str = Field(..., description="설명")
    items: List[str] = Field(default_factory=list, description="설명")
```

</details>

---

## 3. API 역할 및 연동 관계

### 3-1) 시스템 아키텍처

```
USER
  ↕
Frontend
  ↕
Backend
  ├─→ ML API Server (FastAPI)
  │   ├─→ POST ai/api/v1/{endpoint_a}  (역할 A)
  │   ├─→ POST ai/api/v1/{endpoint_b}  (역할 B)
  │   └─→ POST ai/api/v1/{endpoint_c}  (역할 C)
  ├─→ MySQL (정형 데이터)
  └─→ MongoDB (비정형 데이터)
```

---

### 3-2) 데이터베이스 역할 분리

#### MySQL (관계형 데이터)

- **저장 데이터**: 사용자, 그룹 등 기본 정보
- **특징**: ACID 보장, 정규화된 구조화 데이터
- **사용 API**: 모든 API의 기본 메타데이터 조회

#### MongoDB (비정형 데이터)

- **저장 데이터**:
  - 항목 A (`SchemaA`)
  - 항목 B (`SchemaB`)
- **특징**: 유연한 스키마, 대용량 텍스트 저장
- **사용 API**: AI 분석 시 내부에서 연결해서 사용

---

## 4. API 요청 및 응답 예시

#### - 엔드포인트 : `POST ai/api/v1/{endpoint_a}`

기능 : 이 API가 언제 호출되고 무엇을 반환하는지 설명

**요청 예시**

```json
{
  "userData": {
    "id": 123456789,
    "nickname": "예시닉네임",
    "gender": "MALE"
  },
  "subData": [
    {
      "targetId": "id_98765",
      "rating": 5,
      "comment": "예시 텍스트"
    }
  ]
}
```

**응답 예시**

```json
{
  "success": true,
  "userId": 123456789
}
```

#### - 엔드포인트 : `POST ai/api/v1/{endpoint_b}`

기능 : 설명

**요청 예시**

```json
{
  "key": "value"
}
```

**응답 예시**

```json
{
  "count": 1,
  "items": [
    { "id": "item_001", "description": "설명" }
  ]
}
```

#### - 엔드포인트 : `POST ai/api/v1/{endpoint_c}`

기능 : 설명

> [!NOTE]
> **요청 및 응답은 /{endpoint_b}와 동일함**

---

#### Status Code

| Status Code | Message | Description |
| --- | --- | --- |
| 200 | {FUNCTION\_NAME}\_SUCCESS | 요청 성공 |
| 400 | {FUNCTION\_NAME}\_BAD\_REQUEST | 잘못된 요청 형식 |
| 500 | {FUNCTION\_NAME}\_INTERNAL\_SERVER\_ERROR | 서버 처리 중 오류 발생 |
