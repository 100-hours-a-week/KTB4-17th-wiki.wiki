# [AI] API 설계 문서

작성일 : YYYY년 M월 D일  
수정일 : YYYY년 M월 D일  
작성자 : [닉네임](https://github.com/깃헙아이디), [닉네임2](https://github.com/깃헙아이디2)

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
| --- | --- | --- |
| POST | `/ai/api/v1/{resource}` | 무엇을 하는 API인지 한 줄 설명 |
| POST | `/ai/api/v1/{resource}` | 무엇을 하는 API인지 한 줄 설명 |
| POST | `/ai/api/v2/{resource}` | 버전이 다르면 v2로 표기 |

## 2. API 입출력 명세

### 2-1) 공통 Enum

여러 API에서 공통으로 사용하는 기준 값(Enum) 목록입니다.

- 항목 A
- 항목 B
- 항목 C

<details>
<summary><b>Pydantic 모델 상세보기</b></summary>

```python
class SomeType(str, Enum):
    VALUE_A = "VALUE_A"
    VALUE_B = "VALUE_B"


class Gender(str, Enum):
    MALE = "MALE"
    FEMALE = "FEMALE"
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
