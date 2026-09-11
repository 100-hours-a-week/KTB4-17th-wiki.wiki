
작성일 : 2026년 09월 03일  
수정일 : 2026년 09월 09일  
작성자 : [lena.cho](https://github.com/HyeerinCho), [yuta.jeong](https://github.com/hrunj1230)

> 2026-09-08 확정: 사용자 권장안(A) 일괄 채택. 호출자는 Spring만. JSON camelCase. LLM 정본은 AI PostgreSQL, 화면 조회는 Spring+MySQL. 예시 JSON은 계약 예시이며 구현 후 실측으로 교체한다.<br/>
   2026-09-09 수정: 엔드포인트 줄이기 및 변경X, saju-reading 부분 스키마X -> 추가, 사주/관상 report 부분 나눠서 재정리, 사주 리딩 'job 핸들' -> 스키마로 재정리, 사주/관상report단 resultID -> result 변경
   2026-09-10 수정: 온보딩 페르소나 질문 - 성향 요약 파이프라인 압축 (build-answers + build-summary)

## 목차

1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [API 입출력 명세](#2-api-입출력-명세)
3. [API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
4. [API 요청 및 응답 예시](#4-api-요청-및-응답-예시)
5. [Pydantic 모델](#5-pydantic-모델)

---

## 1. API 엔드포인트 목록

Base path: `/ai/api/v1`. 프론트는 호출하지 않는다.

| HTTP Method | 엔드포인트                                                           | 기능 설명                          | 방식         | 비고             |
| ----------- | --------------------------------------------------------------- | ------------------------------ | ---------- | -------------- |
| POST        | `/personas/{buildId}/build`                                     | 10개 기본 문답을 생성하고 4축 성향·특성으로 요약  | 동기 200     | 온보딩 문답 + 특성 요약 |
| POST        | `/personas/{personaId}/style-extractions`                       | 카카오톡 대화에서 말투 프로필을 추출           | 비동기 202    | 카카오톡 말투        |
| POST        | `/profile-images/{profileImageId}/verifications`                | 프로필 사진의 정면 여부를 판정              | 동기 200     | 대표 사진 정면       |
| POST        | `/simulation-sessions/{sessionId}/runs`                         | 두 페르소나 가상 소개팅을 발화 단위 SSE로 스트리밍 | SSE        | 시뮬레이션          |
| POST        | `/simulation-sessions/{sessionId}/reports`                      | 가상 소개팅을 분석해 궁합 리포트 생성          | 동기 200     | 시뮬 리포트         |
| POST        | `/practice-sessions/{sessionId}/messages`                       | 상대 페르소나가 연습 메시지에 응답            | 동기 200     | 연습 대화          |
| POST        | `/chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts`   | 관계 마무리 메시지 초안 3개 생성            | 동기 200     | 대화 정리 초안       |
| POST        | `/chat-rooms/{roomId}/exit-delegations/{delegationId}/messages` | 선택한 초안을 발신문 1건으로 보정            | 동기 200     | 대화 정리 발신       |
| POST        | `/face-analyses`                                                | 관상 분석 접수                       | 비동기 202    | 관상, 구현 V2      |
| POST        | `/saju-readings`                                                | 사주 풀이 접수                       | 비동기 202    | 사주, 구현 V2      |
| POST        | `/face-compatibility-reports`                                   | 두 관상 결과의 궁합 리포트                | 동기 200     | 관상 궁합, V2      |
| POST        | `/saju-compatibility-reports`                                   | 두 사주 결과의 궁합 리포트                | 동기 200     | 사주 궁합, V2      |
| GET         | `/jobs/{jobId}`                                                 | 비동기 작업 상태 조회 (Spring 폴링 전용)    | 동기 200     | 작업 상태          |
| ~~POST~~    | ~~`/personas/{personaId}/trait-extractions`~~                   | ~~연습 대화에서 성향·관심사 특성을 추출~~      | ~~동기 200~~ | ~~대화 기반 특성~~   |

에러: `{ "code", "message", "details" }`.  
멱등: 이미 성공한 동일 ID 에대한 재요청은 모델에 대한 호출로 처리하지 않고 결과값을 그대로 다시 반환한다.

---

## 2. API 입출력 명세

### 2.1 공통

| 항목    | 값                        |
| ----- | ------------------------ |
| JSON  | camelCase (`memberId`)   |
| PG 컬럼 | snake_case (`member_id`) |
| 시간    | UTC ISO 8601             |
| 점수    | 정수 0~100. 단, `confidence`는 0~1 실수 |

Spring은 추론에 필요한 최소 필드만 보낸다. llm결과값은 PostgreSQL로 관리 .
필드 제약의 정본은 [Pydantic 모델](#5-pydantic-모델)

### 2.2 엔드포인트별

**POST `/personas/{buildId}/build`**

- 기능: 10개 기본 문답을 생성하고 4축 성향·특성으로 요약
- 입력: `memberId`, `questionKind`(BASE\|FOLLOW_UP), `answer`(1~200자).
- 출력: `buildId`, `nextQuestion`, `completed`, `personalitySummary` 4축(`relationshipPace`, `conflictStyle`, `leisureStyle`, `contactFrequency`)
- 무관 답변: 1회 되묻기, 두 번째는 다음 BASE. 되묻기는 10문항에 미포함.
- 저장: `member_id`,`build_sessions`, `build_items`, `step`(1~10),`context` ,`personalitySummary` 4축(`relationshipPace`, `conflictStyle`, `leisureStyle`, `contactFrequency`)

**POST `/personas/{personaId}/style-extractions`** — 202

- 기능: 카카오톡 대화에서 말투 프로필을 추출
- 입력: `memberId`, `jobId`, `sourceContentSha256`, `utterances[]`(Spring이 추출·마스킹한 내 발화, 최소 100건).
- 출력: `{ jobId, resourceType: STYLE_EXTRACTION, resourceId, status: QUEUED }`.
- 저장: `member_id`,`persona.system_prompt` 갱신. **원문 txt 미저장.** 완료 시 Job `result`는 `CommunicationStyle` 전용 모델이다.

**POST `/profile-images/{profileImageId}/verifications`**

- 기능: 프로필 사진의 정면 여부를 판정
- 입력: `memberId`, `imageUrl`(내부 호스트, 단기 토큰). 바이트·계측값 없음.
- 출력: `profileImageId`, `isFrontal`, `confidence`, `reasonCode`, `reason`.
- ~~저장: `photo_verification`. 원본 폐기는 Spring.~~

**POST `/simulation-sessions/{sessionId}/runs`**

- 기능: 두 페르소나 가상 소개팅을 발화 단위 SSE로 스트리밍
- 입력: `memberId`, `targetId`.
- 출력: SSE. 채팅 블럭 `message`. `status`.
- ~~저장: `ai_simulation_session`, `ai_simulation_message`.~~

**POST `/simulation-sessions/{sessionId}/reports`**

- 기능: 가상 소개팅을 분석해 궁합 리포트 생성
- 입력: `memberId`, `message`.
- 출력: `reportId`, `status`(`SUCCESS`\|`FAILED`), `reason`(실패 시).
- 저장: `member_id`,`reportId`,`ai_simulation_report`. 리포트 본문은 DB 저장, 응답에는 상태만 반환.

**POST `/practice-sessions/{sessionId}/messages`**

- 기능: 상대 페르소나가 연습 메시지에 응답
- 입력: `memberId`, `targetId`,`messageId`, `userMessage`(1~500자). 히스토리 없음.
- 출력: `sessionId`, `messageId`, `aiResponse`, `status`, `completedTurns`. 최대 20턴. 실패는 턴 미소진.
- 저장: `member_id`, `target_id`,`message_id`,`ai_practice_session`, `ai_practice_chat`.

**POST `/chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts`**

- 기능: 관계 마무리 메시지 초안 3개 생성
- 입력: `requesterMemberId`, `endType`, `recentMessages` 최대 20턴 `{speaker, content}`. 전체 방 로그 없음.
- 출력: `roomId`,`endingMessages` .
- 저장:`member_id`,`room_id`, `ending_messages`

**POST `/chat-rooms/{roomId}/exit-delegations/{delegationId}/messages`**

- 기능: 초안을 기반으로 종료 채팅 메시지 생성
- 입력: `memberId`, `targetId`,`endType`, `recentMessages` 최대 20턴 ,`endingMessages`
- 출력: `roomId`, `messageId`, `aiResponse`, `status`, `endTurns`,`endReason`.
- 저장: `member_id`, `room_id`, `end_type`, `ending_messages`.

**POST `/face-analyses`** — 202

- 기능: 관상 분석 접수
- 입력: `memberId`, `analysisId`, `jobId`, `profileImageId`, `measurementSchemaVersion`, `measurements`. 정면 통과 사진만. 계측값은 메모리만.
- 출력: `{ jobId, resourceType: FACE_ANALYSIS, resourceId, status: QUEUED }`.
- 저장: `face_analysis`, `ai_job`. 계측값 미저장. 완료 시 `face_analysis_result`.

**POST `/face-compatibility-reports`**

- 기능: 두 관상 결과의 궁합 리포트
- 입력: `compatibilityId`. 최초 1회만 `members`(두 사람 계측). 재생성 시 요약/계측 재전송 없음.
- 출력: `compatibilityId`, `score`, `strengths`, `friction`, `advice`.
- 저장: `face_compatibility`.

**POST `/saju-readings`** — 202

- 기능: 사주 풀이 접수
- 입력: `memberId`, `analysisId`, `jobId`, `birthDate`, `birthTime?`, `calendarType`, `isLeapMonth?`, `gender`, `birthPlace?`. 이름 없음. 만 19세 미만 거절.
- 출력: `{ jobId, resourceType: SAJU_ANALYSIS, resourceId, status: QUEUED }`.
- 저장: `saju_analysis`, `ai_job`. 완료 시 `saju_analysis_result`.

**POST `/saju-compatibility-reports`**

- 기능: 두 사주 결과의 궁합 리포트
- 입력: `compatibilityId`. 최초 1회만 `members`(두 사람 사주 계측). 재생성 시 요약/생년월시/계측 재전송 없음.
- 출력: `compatibilityId`, `score`, `fiveElementBasis`, `relationshipPattern`, `caution`.
- 저장: `saju_compatibility`.

**GET `/jobs/{jobId}`**

- 기능: 비동기 작업 상태 조회 (Spring 폴링 전용)
- 입력: path의 jobId만. 프론트 호출 금지.
- 출력: `status`, `progress`(단조 비감소), `result` 또는 `error`.
- 저장: 없음. `ai_job` 읽기.

~~**POST `/personas/{personaId}/trait-extractions`**~~

- ~~기능: 연습 대화에서 성향·관심사 특성을 추출~~
- ~~입력: `memberId`, `sourceSessionId`.~~
- ~~출력: `traits[]` (`COMMUNICATION`\|`INTEREST`\|`RELATIONSHIP`).~~
- ~~저장: `persona_trait` upsert. 같은 세션 재요청은 `observationCount` 증가 없음.~~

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

강화되는 기능: 내 페르소나, 가상 소개팅, 연습 대화, 정면 사진 품질, 카카오톡 말투 추출, 관상·사주(V2), 대화 종료 위임.

충돌 시 AI PostgreSQL이 본문에서 이긴다. Spring은 같은 선발급 ID로 재호출해 투영만 고친다. 쿼터는 성공 확정 전에 hold만 한다.

---

## 4. API 요청 및 응답 예시

아래는 **계약 예시**다. FastAPI 구현 후 TestClient 실측으로 교체한다.

### 4.1 온보딩 문답 + 성향 요약

요청 `POST /ai/api/v1/personas/{buildId}/build`

```json
{
  "memberId": 1001,
  "questionKind": "BASE",
  "answer": "친구와 전시를 보거나 조용한 카페에 가요."
}
```

응답 200 (진행 중)

```json
{
  "buildId": "3ad4d4fb-6097-4ff1-888d-9b0ad9980ad2",
  "nextQuestion": {
    "questionKind": "BASE",
    "question": "갈등이 생기면 바로 대화하는 편인가요?"
  },
  "completed": false,
  "personalitySummary": null
}
```

응답 200 (10문항 완료 시)

```json
{
  "buildId": "3ad4d4fb-6097-4ff1-888d-9b0ad9980ad2",
  "nextQuestion": null,
  "completed": true,
  "personalitySummary": {
    "relationshipPace": { "summary": "천천히 알아가는 편", "description": "신뢰가 쌓인 뒤 관계를 깊게 만드는 편이에요." },
    "conflictStyle": { "summary": "대화로 바로 조율", "description": "감정을 정리한 뒤 문제를 직접 이야기해요." },
    "leisureStyle": { "summary": "잔잔한 문화 생활", "description": "전시와 카페처럼 여유 있는 활동을 좋아해요." },
    "contactFrequency": { "summary": "규칙적인 연락 선호", "description": "짧더라도 꾸준히 안부를 나누길 바라요." }
  }
}
```

### 4.2 카카오톡 말투 추출

요청 `POST /ai/api/v1/personas/{personaId}/style-extractions` → 202

```json
{
  "memberId": 1001,
  "jobId": "job_style_5001",
  "sourceContentSha256": "a1b2c3d4e5f6...64자hex",
  "utterances": ["ㅋㅋ 그치", "오 진짜?", "... 100건 이상 ..."]
}
```

응답 202

```json
{
  "jobId": "job_style_5001",
  "resourceType": "STYLE_EXTRACTION",
  "resourceId": 5001,
  "status": "QUEUED"
}
```

`GET /ai/api/v1/jobs/job_style_5001` 완료 시

```json
{
  "jobId": "job_style_5001",
  "resourceType": "STYLE_EXTRACTION",
  "resourceId": 5001,
  "status": "COMPLETED",
  "progress": 100,
  "result": {
    "toneLabels": ["친근함", "캐주얼"],
    "sentenceLength": "SHORT",
    "emojiUsage": "HIGH"
  },
  "error": null
}
```

### 4.3 정면 판정

요청 `POST /ai/api/v1/profile-images/{profileImageId}/verifications`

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
  "targetId": 2001,
  "messageId": 8201,
  "userMessage": "주말에는 보통 무엇을 하세요?"
}
```

응답 200

```json
{
  "sessionId": 8101,
  "messageId": 8201,
  "aiResponse": "저는 전시를 보거나 동네를 산책해요. 어떤 걸 좋아하세요?",
  "status": "COMPLETED",
  "completedTurns": 4
}
```

### 4.5 시뮬 SSE

요청 `POST /ai/api/v1/simulation-sessions/{sessionId}/runs`

```json
{ "memberId": 1001, "targetId": 2001 }
```

```text
event: message
data: {"sessionId":9001,"message":"안녕하세요. 오늘 만나서 반가워요!","status":"RUNNING"}

event: message
data: {"sessionId":9001,"message":"반가워요! 오늘 날씨가 좋네요.","status":"RUNNING"}

event: completed
data: {"sessionId":9001,"message":null,"status":"ENDED"}
```

### 4.6 시뮬 리포트

요청 `POST /ai/api/v1/simulation-sessions/{sessionId}/reports`

```json
{ "memberId": 1001, "message": "시뮬레이션 대화 내용 요약..." }
```

응답 200 (성공)

```json
{
  "reportId": 9501,
  "status": "SUCCESS",
  "reason": null
}
```

응답 200 (실패)

```json
{
  "reportId": 9501,
  "status": "FAILED",
  "reason": "대화 내용이 분석에 충분하지 않습니다."
}
```

### 4.7 대화 종료 초안

요청 `POST /ai/api/v1/chat-rooms/{roomId}/exit-delegations/{delegationId}/drafts`

```json
{
  "requesterMemberId": 1001,
  "endType": "GENTLE",
  "recentMessages": [
    { "speaker": "REQUESTER", "content": "요즘 바쁘신가 봐요." },
    { "speaker": "TARGET", "content": "네 좀 정신없었어요." }
  ]
}
```

응답 200

```json
{
  "roomId": 5001,
  "endingMessages": [
    "바쁘신 와중에 연락해 주셔서 고마웠어요. 서로 좋은 인연으로 남으면 좋겠습니다.",
    "짧은 시간이었지만 즐거웠어요. 앞으로도 좋은 일만 가득하길 바랄게요.",
    "대화 나눌 수 있어서 좋았어요. 좋은 만남 이어가시길 응원합니다."
  ]
}
```

### 4.8 대화 종료 메시지

요청 `POST /ai/api/v1/chat-rooms/{roomId}/exit-delegations/{delegationId}/messages`

```json
{
  "memberId": 1001,
  "targetId": 2001,
  "endType": "GENTLE",
  "recentMessages": [
    { "speaker": "REQUESTER", "content": "요즘 바쁘신가 봐요." },
    { "speaker": "TARGET", "content": "네 좀 정신없었어요." }
  ],
  "endingMessages": ["바쁘신 와중에 연락해 주셔서 고마웠어요. 서로 좋은 인연으로 남으면 좋겠습니다."]
}
```

응답 200

```json
{
  "roomId": 5001,
  "messageId": 6001,
  "aiResponse": "바쁘신 와중에 연락해 주셔서 고마웠어요. 서로 좋은 인연으로 남으면 좋겠습니다. 좋은 하루 보내세요.",
  "status": "SUCCESS",
  "endTurns": 1,
  "endReason": "상호 합의 종료"
}
```

### 4.9 관상 접수와 Job 조회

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

응답 202

```json
{ "jobId": "job_face_4001", "resourceType": "FACE_ANALYSIS", "resourceId": 4001, "status": "QUEUED" }
```

`GET /ai/api/v1/jobs/job_face_4001` 완료 시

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

### 4.10 관상 궁합

요청 `POST /ai/api/v1/face-compatibility-reports`

```json
{
  "compatibilityId": 6001,
  "members": [
    { "resultId": 4001, "faceShape": "OVAL", "foreheadWidthRatio": 0.82 },
    { "resultId": 4002, "faceShape": "ROUND", "foreheadWidthRatio": 0.75 }
  ]
}
```

응답 200

```json
{
  "compatibilityId": 6001,
  "score": 78,
  "strengths": "두 사람 모두 안정적인 인상으로 편안한 분위기를 만들어요.",
  "friction": "이목구비 균형 차이로 첫인상 온도차가 있을 수 있어요.",
  "advice": "서로의 표정 변화에 관심을 기울이면 더 깊은 소통이 됩니다."
}
```

### 4.11 사주 접수와 Job 조회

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

응답 202

```json
{ "jobId": "job_saju_4001", "resourceType": "SAJU_ANALYSIS", "resourceId": 4001, "status": "QUEUED" }
```

`GET /ai/api/v1/jobs/job_saju_4001` 완료 시

```json
{
  "jobId": "job_saju_4001",
  "resourceType": "SAJU_ANALYSIS",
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
    "summary": "정화(丁火) 일간으로 온화하면서도 심지가 뚜렷한 기질이에요."
  },
  "error": null
}
```

출생 시각을 모르면 `hour`가 `null`, `birthTimeKnown`이 `false`로 내려간다.

```json
{
  "result": {
    "readingId": 4002,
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

### 4.12 사주 궁합

요청 `POST /ai/api/v1/saju-compatibility-reports` — 최초 생성

```json
{
  "compatibilityId": 7001,
  "members": [
    { "readingId": 4001, "pillars": { "year": "임오", "month": "계축", "day": "정사", "hour": "정미" } },
    { "readingId": 4003, "pillars": { "year": "경진", "month": "기묘", "day": "갑자", "hour": "을축" } }
  ]
}
```

응답 200

```json
{
  "compatibilityId": 7001,
  "score": 72,
  "fiveElementBasis": "화(火)와 목(木)이 상생하여 에너지 흐름이 자연스러워요.",
  "relationshipPattern": "한쪽이 이끌고 다른 쪽이 받쳐주는 보완형 관계에요.",
  "caution": "금(金) 기운이 양쪽 모두 약해 현실적 판단에서 마찰이 생길 수 있어요."
}
```

요청 — 재생성 (members 없이)

```json
{
  "compatibilityId": 7001
}
```

응답 200

```json
{
  "compatibilityId": 7001,
  "score": 74,
  "fiveElementBasis": "화(火)와 목(木)이 상생하여 에너지 흐름이 자연스러워요.",
  "relationshipPattern": "서로의 부족한 기운을 채워주는 보완형 궁합이에요.",
  "caution": "금(金) 기운 부족으로 계획 실행력에서 갈등이 생길 수 있어요."
}
```

### 4.13 오류 예시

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
| `POST /personas/{buildId}/build` | `BuildRequest` | `BuildResponse` |
| `POST /personas/{personaId}/style-extractions` | `StyleExtractionRequest` | `JobHandleResponse` (202) |
| `POST /profile-images/{profileImageId}/verifications` | `PhotoVerificationRequest` | `PhotoVerificationResponse` |
| `POST /simulation-sessions/{sessionId}/runs` | `SimulationRunRequest` | SSE `SimulationMessageEvent` / `SimulationCompletedEvent` |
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
| ~~`POST /personas/{personaId}/trait-extractions`~~ | ~~`TraitExtractionRequest`~~ | ~~`TraitExtractionResponse`~~ |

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
    RUNNING = "RUNNING"
    ENDED = "ENDED"
    FAILED = "FAILED"


class PracticeChatStatus(StrEnum):
    COMPLETED = "COMPLETED"
    FAILED = "FAILED"


class ReportStatus(StrEnum):
    SUCCESS = "SUCCESS"
    FAILED = "FAILED"


class EndType(StrEnum):
    GENTLE = "GENTLE"
    DIRECT = "DIRECT"
    CASUAL = "CASUAL"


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
    STYLE_EXTRACTION = "STYLE_EXTRACTION"


class CalendarType(StrEnum):
    SOLAR = "SOLAR"
    LUNAR = "LUNAR"


class Gender(StrEnum):
    FEMALE = "FEMALE"
    MALE = "MALE"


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
# 온보딩 문답 + 성향 요약  POST /personas/{buildId}/build
# ---------------------------------------------------------------------------


class BuildRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    question_kind: QuestionKind
    answer: str = Field(..., min_length=1, max_length=200)

    @field_validator("answer")
    @classmethod
    def answer_not_blank(cls, value: str) -> str:
        if not value.strip():
            raise ValueError("length_must_be_between_1_and_200")
        return value


class NextQuestion(ApiModel):
    question_kind: QuestionKind
    question: NonEmpty


class AxisSummary(ApiModel):
    summary: str = Field(..., min_length=1, max_length=20)
    description: str = Field(..., min_length=1, max_length=45)


class PersonalitySummary(ApiModel):
    relationship_pace: AxisSummary
    conflict_style: AxisSummary
    leisure_style: AxisSummary
    contact_frequency: AxisSummary


class BuildResponse(ApiModel):
    build_id: UUID
    next_question: NextQuestion | None = None
    completed: bool
    personality_summary: PersonalitySummary | None = None

    @model_validator(mode="after")
    def consistency(self) -> "BuildResponse":
        if self.completed and self.next_question is not None:
            raise ValueError("completed_must_not_include_next_question")
        if not self.completed and self.next_question is None:
            raise ValueError("incomplete_must_include_next_question")
        if self.completed and self.personality_summary is None:
            raise ValueError("completed_must_include_personality_summary")
        return self


# ---------------------------------------------------------------------------
# 카카오톡 말투 추출  POST /personas/{personaId}/style-extractions — 202
# ---------------------------------------------------------------------------


class StyleExtractionRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    job_id: str = Field(..., min_length=1, max_length=100)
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
    """Job 완료 시 result에 포함되는 말투 프로필."""
    tone_labels: list[str] = Field(..., min_length=1)
    sentence_length: SentenceLength
    emoji_usage: EmojiUsage


# 즉시 응답은 JobHandleResponse(202). CommunicationStyle은 Job result에 포함.


# ---------------------------------------------------------------------------
# 정면 판정  POST /profile-images/{profileImageId}/verifications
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
    def reason_when_not_frontal(self) -> "PhotoVerificationResponse":
        if self.is_frontal:
            if self.reason_code is not None or self.reason is not None:
                raise ValueError("frontal_must_not_include_reason")
        elif self.reason_code is None or not self.reason:
            raise ValueError("non_frontal_requires_reason_code_and_reason")
        return self


# ---------------------------------------------------------------------------
# 시뮬레이션  POST /simulation-sessions/{sessionId}/runs (SSE)
# ---------------------------------------------------------------------------


class SimulationRunRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    target_id: int = Field(..., ge=1)


class SimulationMessageEvent(ApiModel):
    session_id: int
    message: str | None = None
    status: SimulationStatus


class SimulationCompletedEvent(ApiModel):
    session_id: int
    message: None = None
    status: Literal[SimulationStatus.ENDED] = SimulationStatus.ENDED


# ---------------------------------------------------------------------------
# 시뮬 리포트  POST /simulation-sessions/{sessionId}/reports
# ---------------------------------------------------------------------------


class SimulationReportRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    message: NonEmpty


class SimulationReportResponse(ApiModel):
    report_id: int
    status: ReportStatus
    reason: str | None = None

    @model_validator(mode="after")
    def reason_on_failure(self) -> "SimulationReportResponse":
        if self.status == ReportStatus.FAILED and not self.reason:
            raise ValueError("failed_must_include_reason")
        if self.status == ReportStatus.SUCCESS and self.reason is not None:
            raise ValueError("success_must_not_include_reason")
        return self


# ---------------------------------------------------------------------------
# 연습 대화  POST /practice-sessions/{sessionId}/messages
# ---------------------------------------------------------------------------


class PracticeMessageRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    target_id: int = Field(..., ge=1)
    message_id: int = Field(..., ge=1)
    user_message: str = Field(..., min_length=1, max_length=500)


class PracticeMessageResponse(ApiModel):
    session_id: int
    message_id: int
    ai_response: str | None = None
    status: PracticeChatStatus
    completed_turns: int = Field(..., ge=0, le=20)


# ---------------------------------------------------------------------------
# 대화 종료 위임  POST /chat-rooms/{roomId}/exit-delegations/{delegationId}/...
# ---------------------------------------------------------------------------


class RecentMessage(ApiModel):
    speaker: DelegationSpeaker
    content: NonEmpty


class ExitDraftsRequest(ApiModel):
    requester_member_id: int = Field(..., ge=1)
    end_type: EndType
    recent_messages: list[RecentMessage] = Field(..., min_length=1, max_length=20)


class ExitDraftsResponse(ApiModel):
    room_id: int
    ending_messages: list[str] = Field(..., min_length=3, max_length=3)


class ExitMessageRequest(ApiModel):
    member_id: int = Field(..., ge=1)
    target_id: int = Field(..., ge=1)
    end_type: EndType
    recent_messages: list[RecentMessage] = Field(..., min_length=1, max_length=20)
    ending_messages: list[str] = Field(..., min_length=1)


class ExitMessageResponse(ApiModel):
    room_id: int
    message_id: int
    ai_response: NonEmpty
    status: ReportStatus
    end_turns: int = Field(..., ge=0)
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
    calendar_type: CalendarType
    is_leap_month: bool = False
    gender: Gender
    birth_place: str | None = Field(default=None, max_length=100)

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


# -- 관상 궁합 --


class FaceCompatibilityMember(ApiModel):
    result_id: int = Field(..., ge=1)
    face_shape: str | None = None
    forehead_width_ratio: float | None = None


class FaceCompatibilityRequest(ApiModel):
    compatibility_id: int = Field(..., ge=1)
    members: list[FaceCompatibilityMember] | None = Field(default=None, min_length=2, max_length=2)


class FaceCompatibilityResponse(ApiModel):
    compatibility_id: int
    score: Score
    strengths: NonEmpty
    friction: NonEmpty
    advice: NonEmpty


# -- 사주 궁합 --


class SajuPillarsSummary(ApiModel):
    year: str
    month: str
    day: str
    hour: str | None = None


class SajuCompatibilityMember(ApiModel):
    reading_id: int = Field(..., ge=1)
    pillars: SajuPillarsSummary


class SajuCompatibilityRequest(ApiModel):
    compatibility_id: int = Field(..., ge=1)
    members: list[SajuCompatibilityMember] | None = Field(default=None, min_length=2, max_length=2)


class SajuCompatibilityResponse(ApiModel):
    compatibility_id: int
    score: Score
    five_element_basis: NonEmpty
    relationship_pattern: NonEmpty
    caution: NonEmpty


# -- Job result 모델 --


class FaceAnalysisResult(ApiModel):
    result_id: int
    summary: NonEmpty


class SajuPillar(ApiModel):
    stem: str
    branch: str
    ko: str


class SajuPillars(ApiModel):
    year: SajuPillar
    month: SajuPillar
    day: SajuPillar
    hour: SajuPillar | None = None


class DayMaster(ApiModel):
    stem: str
    element: str
    ko: str


class FiveElements(ApiModel):
    wood: int = Field(..., ge=0)
    fire: int = Field(..., ge=0)
    earth: int = Field(..., ge=0)
    metal: int = Field(..., ge=0)
    water: int = Field(..., ge=0)


class SajuReadingResult(ApiModel):
    reading_id: int
    birth_time_known: bool
    pillars: SajuPillars
    day_master: DayMaster
    elements: FiveElements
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
    result: FaceAnalysisResult | SajuReadingResult | CommunicationStyle | None = None
    error: JobError | None = None
    updated_at: datetime | None = None


# ---------------------------------------------------------------------------
# 폐기 (취소선 처리됨 — 참조용으로만 보존)
# ---------------------------------------------------------------------------


# class TraitExtractionRequest(ApiModel):
#     member_id: int = Field(..., ge=1)
#     source_session_id: int = Field(..., ge=1)
#
#
# class TraitExtractionResponse(ApiModel):
#     persona_id: int
#     source_session_id: int
#     traits: list[TraitItem]
```
