# \*23\# AI Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](여기에_AI_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [모델 API 설계](#모델-API-설계)
> - [모델 추론 성능 최적화](#모델-추론-성능-최적화)
> - [서비스 아키텍처 모듈화](#서비스-아키텍처-모듈화)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 모델 API 설계
<h2>1. 전체 목록</h2>

기능 | 카테고리 | 사용자 | Method | URL | param | 설명 | 기타
-- | -- | -- | -- | -- | -- | -- | --
온보딩 문답 1턴 | 온보딩 | 유저 | POST | /onboarding/answers | body | 사용자 답변을 판정하고 다음 질문을 반환합니다. | 동기 · 15초 · 되묻기 1회
가치관 특성 요약 | 온보딩 | 유저 | POST | /onboarding/summary | body | 문답 10문항을 최대 5개 성향 특성으로 요약합니다. | 동기 · 10초 · 특성 사전을 요청에 실어 보냄
페르소나 생성·학습 | 페르소나 | 유저 | POST | /persona | body | MBTI·라이프스타일·가치관·말투를 하나의 페르소나로 조립합니다. | 비동기 · 30~90초
대화 기반 특성 추출 | 페르소나 | 시스템 | POST | /persona/traits/extract | body | 연습 대화에서 성향·관심사 특성 후보를 뽑습니다. | 비동기 · 10~30초 · 연습 대화 종료 시
카카오톡 말투 추출 | 페르소나 | 유저 | POST | /persona/style/extract | body | 카카오톡 내보내기 파일에서 말투 프로필을 뽑습니다. | 비동기 · 30~120초
페르소나 특성 조회·삭제 | 페르소나 | 유저 | GET·DELETE | ~~/persona/traits~~ | — | 저장된 특성을 읽고 지웁니다. | 백엔드 CRUD. AI 범위 아님
대표 사진 정면 인식 | 사진 | 유저 | POST | /photos/verify | body | 대표 사진이 정면인지 판정합니다. | 동기 · 2~5초 · passed 불리언
AI 가상 소개팅 | 시뮬레이션 | 유저 | POST | /simulation | body | 두 페르소나가 8라운드 자동 대화합니다. | 비동기 · SSE · 30~60초
시뮬 리포트 생성 | 시뮬레이션 | 유저 | POST | /simulation/{sessionId}/report | sessionId, body | 소개팅 대화를 분석해 궁합 리포트를 만듭니다. | 비동기 · 10~20초
연습 대화 1턴 | 연습대화 | 유저 | POST | /practice/sessions/{sessionId}/messages | sessionId, body | 상대 페르소나가 사용자 메시지에 답합니다. | 동기 · 15초
대화 정리 초안 | 대화정리 | 유저 | POST | /chats/{roomId}/exit-delegation/drafts | roomId, body | 관계를 마무리할 문장 3개를 만듭니다. | 비동기 · 5~15초 · 번호만 붙은 문장 3개
대화 정리 발신 메시지 | 대화정리 | 시스템 | POST | /chats/{roomId}/exit-delegation/messages | roomId, body | 지금 보낼 문장 1건과 종료 권고를 반환합니다. | 동기 · 15초 · 스케줄러가 호출
관상 분석 | 관상 | 유저 | POST | /face/analyses | body | Vision 계측 → 해석 → 풀이 3단계를 실행합니다. | 비동기 · 20~40초
관상 재해석 | 관상 | 백엔드 | POST | /face/analyses/{analysisId}/reinterpret | analysisId, body | 저장된 계측값으로 해석·풀이만 다시 만듭니다. | 비동기 · 10~20초 · Vision 미실행
사주 풀이 | 사주 | 유저 | POST | /saju/readings | body | 생년월일시분으로 사주를 세우고 운세를 풀이합니다. | 비동기 · 10~20초 · 음력·윤달 지원
관상 궁합 채점 | 궁합 | 유저 | POST | /face/compatibility | body | 후보 최대 50명의 관상 궁합 점수를 매깁니다. | 동기 · 200ms · LLM 미사용
사주 궁합 채점 | 궁합 | 유저 | POST | /saju/compatibility | body | 후보 최대 50명의 사주 궁합 점수를 매깁니다. | 동기 · 200ms · LLM 미사용
관상 궁합 리포트 | 궁합 | 유저 | POST | /face/compatibility/report | body | 두 사람의 관상 궁합을 3문단 해설로 풀어씁니다. | 비동기 · 10~20초
사주 궁합 리포트 | 궁합 | 유저 | POST | /saju/compatibility/report | body | 두 사람의 사주 궁합을 3문단 해설로 풀어씁니다. | 비동기 · 10~20초
작업 상태 조회 | 공통 | 백엔드 | GET | /jobs/{jobId} | jobId | 비동기 작업 상태와 결과를 조회합니다. | 동기
작업 이벤트 스트림 | 공통 | 백엔드 | GET | /jobs/{jobId}/events | jobId | 진행률·중간 산출물을 SSE로 흘려보냅니다. | SSE


## 5. 카테고리별 상세

### 5.1 온보딩

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 온보딩 문답 1턴 | 유저 | `POST` | `/onboarding/answers` | 동기 · 15초 |
| 가치관 특성 요약 | 유저 | `POST` | `/onboarding/summary` | 동기 · 10초 |

#### `POST /onboarding/answers`

사용자 답변을 판정하고 다음 질문을 반환한다.

```ts
interface AnswerRequest {
  userId: string;
  sessionId: string;
  totalQuestions: 10;
  history: QaTurn[];
  current: {
    questionId: string;
    questionText: string;
    answer: string;                 // 1~200자
    followUpAttempt: 0 | 1;
  };
}

interface QaTurn {
  questionId: string;
  questionText: string;
  answer: string;
  accepted: boolean;
  followUpText?: string;
}

interface AnswerResponse {
  accepted: boolean;
  skipped: boolean;                 // 되묻기 2회 실패로 넘어갔는지
  followUp: { text: string; attempt: 1; maxAttempts: 1 } | null;
  next: { questionId: string; questionText: string; index: number } | null;
  progress: { answered: number; total: 10 };
  completed: boolean;
  meta: { runId: string; promptVersion: string; latencyMs: number };
}
```

<details>
<summary><b>예시 — 무관한 답변이 들어온 경우</b></summary>

```jsonc
// Request
{ "userId": "usr_01HZQC", "sessionId": "onb_01HZQ5", "totalQuestions": 10,
  "history": [],
  "current": { "questionId": "q_01", "questionText": "주말엔 주로 뭐 하세요?",
               "answer": "ㅋㅋㅋ", "followUpAttempt": 0 } }

// Response 200
{ "accepted": false, "skipped": false,
  "followUp": { "text": "혹시 주말에 주로 뭘 하시는지 한 번만 더 여쭤봐도 될까요?",
                "attempt": 1, "maxAttempts": 1 },
  "next": null,
  "progress": { "answered": 0, "total": 10 },
  "completed": false,
  "meta": { "runId": "run_01HZQ5A", "promptVersion": "onboarding-qa@3", "latencyMs": 1840 } }
```

</details>

되묻기는 문항 수에 포함하지 않는다. 타임아웃 시 `MODEL_TIMEOUT`을 반환하고 **백엔드가 문항을 소진 처리하지 않는다.**

#### `POST /onboarding/summary`

> **[#2](#2-가치관-특성-사전--요청에-실어-보냄) 반영** — 특성 사전(`traitDictionary`)을 요청에 실어 보낸다.

```ts
interface SummaryRequest {
  userId: string;
  sessionId: string;
  history: QaTurn[];                          // 10문항 전체
  traitDictionary: DictEntry[];               // 필수. DB에 정리된 특성 목록
  maxTraits: 5;
  lifestyleHint?: LifestyleProfile;
}

interface DictEntry { key: string; label: string; description?: string; }

interface SummaryResponse {
  traits: ValueTrait[];             // 0~5. key는 사전 안에서만 선택
  unmapped: string[];               // 사전에 없어서 버린 성향 설명. 사전 확장 근거
  insufficient: boolean;
  meta: { runId: string; promptVersion: string; inputTokens: number; outputTokens: number };
}
```

<details>
<summary><b>예시 — Request · Response</b></summary>

```jsonc
// Request (사전 축약)
{
  "userId": "usr_01HZQC", "sessionId": "onb_01HZQ5",
  "history": [ /* 10문항 */ ],
  "traitDictionary": [
    { "key": "relationship_pace",  "label": "관계 속도" },
    { "key": "conflict_style",     "label": "갈등 대처" },
    { "key": "leisure",            "label": "여가 성향" },
    { "key": "contact_frequency",  "label": "연락 빈도" },
    { "key": "expression_style",   "label": "표현 방식" },
    { "key": "planning_style",     "label": "계획 성향" }
  ],
  "maxTraits": 5
}

// Response 200
{
  "traits": [
    { "key": "relationship_pace", "label": "천천히 알아가는 편",
      "description": "처음엔 조심스럽지만 편해지면 먼저 연락해요",
      "confidence": "HIGH",
      "evidence": ["처음엔 낯가리는데 친해지면 제가 더 연락 많이 해요"] },
    { "key": "conflict_style", "label": "부딪히면 일단 멈춰요",
      "description": "감정이 가라앉은 다음에 다시 얘기하는 쪽이에요",
      "confidence": "MEDIUM", "evidence": ["싸우면 좀 있다가 말해요"] },
    { "key": "leisure", "label": "밖으로 도는 편",
      "description": "주말엔 러닝이나 전시를 챙겨요",
      "confidence": "HIGH", "evidence": ["주말엔 러닝하고 가끔 전시 봐요"] },
    { "key": "contact_frequency", "label": "필요할 때만",
      "description": "연락 텀에 여유가 있는 쪽을 편하게 느껴요",
      "confidence": "MEDIUM", "evidence": ["연락은 필요할 때만 하는 게 편해요"] }
  ],
  "unmapped": ["동물을 매우 좋아함 — 사전에 해당 키 없음"],
  "insufficient": false,
  "meta": { "runId": "run_01HZQ5B", "promptVersion": "value-summary@2",
            "inputTokens": 1420, "outputTokens": 310 }
}
```

</details>

`traitDictionary`가 비어 있으면 `TRAIT_DICTIONARY_EMPTY`(400)를 반환한다. **AI가 임의 키를 만들지 않으므로 백엔드는 반환된 `key`를 그대로 FK처럼 쓸 수 있다.**

<sub>[↑ 목차로](#목차)</sub>

---

### 5.2 페르소나

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 페르소나 생성·학습 | 유저 | `POST` | `/persona` | 비동기 · 30~90초 |
| 대화 기반 특성 추출 | 시스템 | `POST` | `/persona/traits/extract` | 비동기 · 10~30초 |
| 카카오톡 말투 추출 | 유저 | `POST` | `/persona/style/extract` | 비동기 · 30~120초 |
| ~~특성 조회·삭제~~ | 유저 | — | — | **백엔드 담당** |

#### `POST /persona`

```ts
interface PersonaBuildRequest {
  userId: string;
  lifestyle: LifestyleProfile;      // MBTI · 음주 · 흡연 · 종교 등 개별 컬럼
  valueTraits: ValueTrait[];
  speechStyle?: SpeechStyle;
  observedTraits?: ObservedTrait[];
  rebuildReason?: "INITIAL" | "PROFILE_UPDATED" | "STYLE_UPDATED" | "TRAITS_UPDATED";
}

// Job.result
interface PersonaBuildResult {
  persona: PersonaDocument;
  coverage: { lifestyle: boolean; valueTraits: boolean; speechStyle: boolean; observedTraits: boolean };
  warnings: string[];
}
```

<details>
<summary><b>예시 — Request · Job.result</b></summary>

```jsonc
// Request
{
  "userId": "usr_01HZQC",
  "lifestyle": {
    "height": 172, "bodyType": "AVERAGE", "education": "UNIVERSITY",
    "job": "IT·개발", "region": "경기 성남시",
    "religion": "NONE", "drinking": "SOMETIMES", "smoking": "NONE", "mbti": "INFP",
    "interestTags": ["러닝", "사진", "위스키", "전시"],
    "datingStyleTags": ["느린 템포", "대화 중시"],
    "bio": "평일엔 코드 짜고 주말엔 뛰어요."
  },
  "valueTraits": [ /* 5.1 결과 */ ],
  "speechStyle": { "avgSentenceLength": 24, "emojiRate": 0.08, "questionRate": 0.31,
                   "formality": "POLITE", "endings": ["~해요", "ㅋㅋ"],
                   "fillers": ["아 근데"], "responseTempo": "FAST",
                   "sampleUtterances": ["아 근데 그거 저도 봤어요 ㅋㅋ"] },
  "rebuildReason": "INITIAL"
}

// Job.result
{
  "persona": {
    "personaId": "psn_01HZQ8", "version": 1, "builtAt": "2026-09-01T04:12:31Z",
    "lifestyle": { "...": "입력 정규화" },
    "valueTraits": [ "..." ], "speechStyle": { "...": "..." }, "observedTraits": [],
    "systemPrompt": "당신은 28세 INFP 개발자입니다. 짧고 빠른 호흡으로 존댓말을 쓰고 ...",
    "promptVersion": "persona@4"
  },
  "coverage": { "lifestyle": true, "valueTraits": true, "speechStyle": true, "observedTraits": false },
  "warnings": []
}
```

</details>

`systemPrompt`를 응답에 실어 보내는 이유는 **디버깅**(대화가 이상할 때 어떤 지시문이었는지 확인)과 **일관성**(시뮬레이션·연습이 이 문자열을 그대로 재사용)이다.

#### `POST /persona/traits/extract`

**AI-User 연습 대화가 끝난 시점에만** 호출한다. AI-AI 시뮬레이션에서는 추출하지 않는다. 사용자가 직접 쓴 문장이 아니기 때문이다.

```ts
interface TraitExtractRequest {
  userId: string;
  source: "PRACTICE_SESSION";
  sessionId: string;
  turns: Turn[];                    // 세션 전체
  existingTraits?: ObservedTrait[]; // 중복 판정용
  maxNewTraits?: number;            // 기본 5
}

// Job.result
interface TraitExtractResult {
  candidates: TraitCandidate[];
  userTurnCount: number;
  insufficient: boolean;            // 사용자 발화 5건 미만
}

interface TraitCandidate {
  matchedTraitId: string | null;    // 기존 특성과 같으면 그 ID
  category: "CONVERSATION_STYLE" | "INTEREST" | "RELATIONSHIP";
  label: string;                    // 최대 20자
  evidence: string[];               // 최대 2건
  confidence: number;               // 0~1
}
```

<details>
<summary><b>예시 — Job.result</b></summary>

```jsonc
{
  "candidates": [
    { "matchedTraitId": "trt_01HZQ9", "category": "CONVERSATION_STYLE",
      "label": "짧고 빠른 호흡", "confidence": 0.86,
      "evidence": ["네 좋아요", "저도 그래요 ㅋㅋ"] },
    { "matchedTraitId": null, "category": "INTEREST",
      "label": "위스키 바 탐방", "confidence": 0.72,
      "evidence": ["요즘 성수 쪽 바 찾아다녀요"] }
  ],
  "userTurnCount": 11, "insufficient": false
}
```

</details>

`matchedTraitId`가 핵심이다. **같은 특성 반복인지 판정하는 의미 비교는 AI가, 관찰 횟수 +1과 신뢰 단계 판정은 백엔드가** 한다. 이렇게 갈라야 "짧게 답하는 편"과 "짧고 빠른 호흡"이 별개로 쌓이는 사고를 막는다.

#### `POST /persona/style/extract`

> **[#9](#9-말투-추출-최소-요건--2mb는-비용-부담이-아니다) 반영** — 샘플링 파라미터 노출.

```ts
interface StyleExtractRequest {
  userId: string;
  file: {
    url: string;                    // 단기 서명 URL
    fileName: string;
    byteSize: number;               // 최대 20MB
    format: "KAKAO_TXT" | "KAKAO_CSV";
  };
  ownerHint: { displayName: string };   // 파일에서 '나'를 식별할 이름
  sampling?: {
    minOwnMessages?: number;        // 기본 100
    maxOwnMessages?: number;        // 기본 3000
    lookbackMonths?: number;        // 기본 6
    llmSampleSize?: number;         // 기본 300
  };
}

// Job.result
interface StyleExtractResult {
  speechStyle: SpeechStyle;
  stats: {
    totalMessages: number;
    ownMessages: number;            // 파일 전체에서 추출된 내 발화
    analyzedMessages: number;       // 상한 적용 후 실제 분석에 쓴 수
    llmSampledMessages: number;     // LLM에 들어간 수
    maskedEntities: number;
    partnerCount: number;           // 대화 상대 수
    periodFrom: string;
    periodTo: string;
  };
  quality: {
    level: "LOW" | "MEDIUM" | "HIGH";
    reasons: string[];              // "대화 상대 1명 — 관계 특화 말투일 수 있음"
  };
  retention: { sourceDeleted: true; partnerUtterancesDiscarded: true };
}
```

<details>
<summary><b>예시 — 2MB 파일 Job.result</b></summary>

```jsonc
{
  "speechStyle": {
    "avgSentenceLength": 24, "emojiRate": 0.08, "questionRate": 0.31,
    "formality": "POLITE",
    "endings": ["~해요", "~인 것 같아요", "ㅋㅋ"],
    "fillers": ["아 근데", "그니까"],
    "responseTempo": "FAST",
    "sampleUtterances": ["아 근데 그거 저도 봤어요 ㅋㅋ", "주말엔 보통 뛰어요", "오 그럼 그때 봬요"]
  },
  "stats": {
    "totalMessages": 35120, "ownMessages": 17480,
    "analyzedMessages": 3000, "llmSampledMessages": 300,
    "maskedEntities": 47, "partnerCount": 4,
    "periodFrom": "2026-03-02", "periodTo": "2026-08-24"
  },
  "quality": { "level": "HIGH", "reasons": [] },
  "retention": { "sourceDeleted": true, "partnerUtterancesDiscarded": true }
}
```

</details>

`ownMessages`가 `minOwnMessages` 미만이면 `CONTENT_TOO_SHORT`(422)를 반환한다.

**`quality.level` 판정 기준**

| level | 조건 |
| --- | --- |
| `HIGH` | 분석 발화 300건 이상 + 기간 1개월 이상 + 상대 2명 이상 |
| `MEDIUM` | 분석 발화 300건 이상, 나머지 중 하나 미달 |
| `LOW` | 분석 발화 100~299건 |

`retention` 두 필드는 "내 발화만 추출 / 상대 발화 즉시 폐기 / 원본 미보관" 정책을 **응답으로 증명**한다. 백엔드가 감사 로그에 남기면 사후 검증이 가능하다.

<sub>[↑ 목차로](#목차)</sub>

---

### 5.3 사진

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 대표 사진 정면 인식 | 유저 | `POST` | `/photos/verify` | 동기 · 2~5초 |

#### `POST /photos/verify`

> **[#1](#1-정면-인식-실패-문구--실측값-제외-확정) 반영** — 실측 각도를 반환하지 않는다.

```ts
interface PhotoVerifyRequest {
  userId: string;
  image: {
    url: string;
    mimeType: "image/jpeg" | "image/png" | "image/heic" | "image/heif";
    byteSize: number;               // 최대 10MB
  };
}

interface PhotoVerifyResponse {
  passed: boolean;
  failureReasons: FailureReason[];  // passed=false일 때만
  sourceRetained: false;
  meta: { runId: string; latencyMs: number; modelVersion: string };
}

type FailureReason = "NO_FACE" | "MULTIPLE_FACES" | "NOT_FRONTAL" | "OCCLUDED" | "LOW_QUALITY";
```

<details>
<summary><b>예시 — 통과 · 미통과</b></summary>

```jsonc
// Response — 통과
{ "passed": true, "failureReasons": [], "sourceRetained": false,
  "meta": { "runId": "run_01HZQB", "latencyMs": 2310, "modelVersion": "frontal@1.2" } }

// Response — 미통과
{ "passed": false, "failureReasons": ["NOT_FRONTAL", "OCCLUDED"], "sourceRetained": false,
  "meta": { "runId": "run_01HZQB2", "latencyMs": 2604, "modelVersion": "frontal@1.2" } }
```

</details>

**백엔드 문구 매핑**

| 코드 | 문구 |
| --- | --- |
| `NOT_FRONTAL` | 얼굴이 정면이 아니에요 (허용 15도) |
| `NO_FACE` | 얼굴을 찾지 못했어요 |
| `MULTIPLE_FACES` | 얼굴이 여러 명 보여요 |
| `OCCLUDED` | 얼굴이 가려져 있어요 |
| `LOW_QUALITY` | 사진이 어둡거나 흐려요 |

`passed: false`는 **오류가 아니라 정상 응답**이다.

<sub>[↑ 목차로](#목차)</sub>

---

### 5.4 시뮬레이션

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| AI 가상 소개팅 | 유저 | `POST` | `/simulation` | 비동기 · SSE |
| 시뮬 리포트 생성 | 유저 | `POST` | `/simulation/{sessionId}/report` | 비동기 · 10~20초 |

#### `POST /simulation`

> **[#8](#8-시뮬레이션-컨텍스트--품질-검증-과제로-유지) 반영** — `includeRawProfile` 플래그로 컨텍스트 A/B 검증.

```ts
interface SimulationRequest {
  sessionId: string;
  me:      { userId: string; persona: PersonaDocument };   // 둘 다 필수
  partner: { userId: string; persona: PersonaDocument };
  config?: {
    rounds?: number;                // 기본 8
    maxTurnLength?: number;         // 기본 80자
    openingTopicHint?: string;
    includeRawProfile?: boolean;    // 기본 false. 자기소개·태그 원문 추가 여부
  };
}

// Job.result
interface SimulationResult {
  sessionId: string;
  rounds: number;
  turns: SimulationTurn[];          // rounds * 2
  endedReason: "COMPLETED" | "ABORTED" | "MODEL_ERROR";
  meta: { includeRawProfile: boolean; promptVersion: string };
}

interface SimulationTurn {
  seq: number; round: number;
  speaker: "ME" | "PARTNER";
  text: string;                     // 최대 80자
  generatedAt: string;
}
```

**SSE 이벤트**

```text
event: round
data: {"round":6,"turns":[{"seq":11,"round":6,"speaker":"ME","text":"..."},
                          {"seq":12,"round":6,"speaker":"PARTNER","text":"..."}]}
event: delayed
data: {"elapsedSeconds":31}
event: completed
data: {"sessionId":"sim_01HZQD","rounds":8}
```

<details>
<summary><b>예시 — Job.result (축약)</b></summary>

```jsonc
{
  "sessionId": "sim_01HZQD", "rounds": 8,
  "turns": [
    { "seq": 1, "round": 1, "speaker": "ME",
      "text": "안녕하세요, 프로필 보고 반가웠어요", "generatedAt": "2026-09-01T02:11:08Z" },
    { "seq": 2, "round": 1, "speaker": "PARTNER",
      "text": "저도요! 러닝 하신다고 봤는데 자주 뛰세요?", "generatedAt": "2026-09-01T02:11:13Z" }
  ],
  "endedReason": "COMPLETED",
  "meta": { "includeRawProfile": false, "promptVersion": "simulation@4" }
}
```

</details>

**두 페르소나를 모두 보내야 한다.** AI-AI 대화라 양쪽 발화를 생성해야 하고, AI 서버는 무상태라 내 페르소나도 조회할 수 없다.

#### `POST /simulation/{sessionId}/report`

```ts
interface SimulationReportRequest {
  turns: SimulationTurn[];          // 백엔드가 저장했던 대화 그대로
  me:      { userId: string; nickname: string };
  partner: { userId: string; nickname: string };
}

// Job.result
interface SimulationReport {
  overallScore: number;             // 0~100
  breakdown: MetricScore[];         // 4개 고정
  temperature: { round: number; value: number }[];
  highlight: { round: number; speaker: "ME" | "PARTNER"; quote: string } | null;
  strengths: TitledNote[];          // 최대 3
  frictions: TitledNote[];          // 최대 3
  openers: string[];                // 최대 3 · 각 40자
}

interface MetricScore {
  metric: "CONVERSATION_RHYTHM" | "QUESTION_EXCHANGE" | "AFFECTION" | "INITIATIVE_BALANCE";
  score: number;                    // 0~100
  grade: "A" | "B" | "C" | "D";
  comment: string;                  // 최대 40자
}

interface TitledNote { title: string; description: string; }  // 12자 / 45자
```

<details>
<summary><b>예시 — Job.result</b></summary>

```jsonc
{
  "overallScore": 78,
  "breakdown": [
    { "metric": "CONVERSATION_RHYTHM", "score": 88, "grade": "A", "comment": "말이 끊기지 않고 자연스럽게 오갔어요" },
    { "metric": "QUESTION_EXCHANGE",   "score": 74, "grade": "B", "comment": "질문이 한쪽으로 살짝 기울어요" },
    { "metric": "AFFECTION",           "score": 71, "grade": "B", "comment": "호감 표현이 조심스러운 편이에요" },
    { "metric": "INITIATIVE_BALANCE",  "score": 62, "grade": "C", "comment": "대화를 이끄는 쪽이 대체로 정해져 있어요" }
  ],
  "temperature": [ {"round":1,"value":42},{"round":2,"value":51},{"round":3,"value":55},
                   {"round":4,"value":63},{"round":5,"value":71},{"round":6,"value":88},
                   {"round":7,"value":74},{"round":8,"value":69} ],
  "highlight": { "round": 6, "speaker": "PARTNER",
                 "quote": "저도 그 전시 갔었는데 마지막 방이 제일 좋았어요" },
  "strengths": [ { "title": "속도가 잘 맞아요", "description": "답장 호흡이 비슷해서 대화가 늘어지지 않았어요" } ],
  "frictions": [ { "title": "약속 잡는 방식", "description": "한쪽은 미리, 한쪽은 즉흥을 선호할 수 있어요" } ],
  "openers": ["그 전시 마지막 방 얘기 더 듣고 싶어요"]
}
```

</details>

`overallScore`는 `breakdown` 4개의 가중 평균이며 가중치는 서버 설정이다.

<sub>[↑ 목차로](#목차)</sub>

---

### 5.5 연습 대화

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 연습 대화 1턴 | 유저 | `POST` | `/practice/sessions/{sessionId}/messages` | 동기 · 15초 |

#### `POST /practice/sessions/{sessionId}/messages`

```ts
interface PracticeMessageRequest {
  userId: string;
  partner: { userId: string; persona: PersonaDocument };   // 필수
  myPersona?: PersonaDocument;      // 선택. 추천 답변을 내 말투로 맞출 때
  history: Turn[];                  // 지금까지 대화 전체
  message: { clientMessageId: string; text: string };      // 1~500자
  config?: { suggestionCount?: number };                   // 기본 2, 각 20자
}

interface PracticeMessageResponse {
  reply: { text: string; generatedAt: string };
  suggestions: string[];            // 0~2
  turnIndex: number;
  meta: { runId: string; promptVersion: string; latencyMs: number };
}
```

<details>
<summary><b>예시 — Request · Response</b></summary>

```jsonc
// Request
{
  "userId": "usr_01HZQC",
  "partner": { "userId": "usr_01HZQP", "persona": { "personaId": "psn_01HZR2", "...": "..." } },
  "history": [
    { "seq": 1, "speaker": "USER", "text": "안녕하세요! 프로필 보고 연락드렸어요" },
    { "seq": 2, "speaker": "AI",   "text": "안녕하세요 :) 저도 프로필 재밌게 봤어요" }
  ],
  "message": { "clientMessageId": "cmsg_01HZQH", "text": "러닝 자주 하세요?" }
}

// Response 200
{
  "reply": { "text": "일주일에 두세 번은 뛰어요! 혹시 러닝하세요?", "generatedAt": "2026-09-01T02:20:11Z" },
  "suggestions": ["저도 뛰어요", "어디서 주로 뛰세요?"],
  "turnIndex": 2,
  "meta": { "runId": "run_01HZQH", "promptVersion": "practice@3", "latencyMs": 3120 }
}
```

</details>

**20턴 상한은 AI 서버가 강제하지 않는다.** 백엔드가 `history` 길이로 판단해 21번째 요청을 보내지 않는다. 타임아웃 시 백엔드는 턴을 소진 처리하지 않는다.

<sub>[↑ 목차로](#목차)</sub>

---

### 5.6 대화 정리

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 대화 정리 초안 | 유저 | `POST` | `/chats/{roomId}/exit-delegation/drafts` | 비동기 · 5~15초 |
| 대화 정리 발신 메시지 | 시스템 | `POST` | `/chats/{roomId}/exit-delegation/messages` | 동기 · 15초 |

#### `POST /chats/{roomId}/exit-delegation/drafts`

> **[#7](#7-대화-정리-초안--톤-제거-번호만) 반영** — 톤 개념 삭제. 번호 붙은 문장 3개만 반환한다.

```ts
interface ExitDraftRequest {
  userId: string;
  myPersona: PersonaDocument;       // 내 말투로 써야 자연스럽다
  partner: { nickname: string };
  recentMessages: Turn[];           // 최근 20턴
  draftCount?: number;              // 기본 3
}

// Job.result
interface ExitDraftResult {
  drafts: { index: number; text: string }[];   // 1, 2, 3
}
```

<details>
<summary><b>예시 — Job.result</b></summary>

```jsonc
{
  "drafts": [
    { "index": 1, "text": "며칠 얘기 나눠보니 좋은 분인 건 알겠는데, 제가 마음이 잘 안 붙는 것 같아요. 먼저 연락 주셨던 것도 고마웠어요." },
    { "index": 2, "text": "솔직히 말씀드리면 제가 더 이어가기는 어려울 것 같아요. 짧지만 얘기 나눠서 좋았습니다." },
    { "index": 3, "text": "여기까지인 것 같아요. 좋은 하루 보내세요." }
  ]
}
```

</details>

문장 3개는 서로 다른 결로 나오도록 프롬프트에서 지시하지만 **톤 라벨을 붙이지 않는다.** 사용자는 라벨이 아니라 실제 문장을 보고 고른다.

#### `POST /chats/{roomId}/exit-delegation/messages`

백엔드 스케줄러가 **발신 시점마다** 호출한다. 3~5시간 랜덤 지연, 3회 상한, 1일 무응답 타임아웃은 전부 백엔드가 관리한다.

```ts
interface ExitMessageRequest {
  userId: string;
  myPersona: PersonaDocument;
  selectedDraft: { index: number; text: string };   // 사용자가 고른 문장
  conversation: Turn[];             // 위임 시작 이후 전체
  state: {
    sentCount: number;              // 지금까지 AI가 보낸 수 (0부터)
    maxOutbound: number;            // 기본 3
    hoursSincePartnerReply: number;
  };
}

interface ExitMessageResponse {
  message: string | null;           // 보낼 문장. 없으면 null
  shouldTerminate: boolean;         // 종료 권고
  terminateReason: "MAX_MESSAGES_REACHED" | "PARTNER_ACKNOWLEDGED" | "PARTNER_NO_REPLY" | null;
  meta: { runId: string; promptVersion: string };
}
```

<details>
<summary><b>예시 — 상대가 붙잡으려 답장한 경우 (2번째 발신)</b></summary>

```jsonc
// Request
{
  "userId": "usr_01HZQC",
  "myPersona": { "personaId": "psn_01HZQ8", "...": "..." },
  "selectedDraft": { "index": 1, "text": "며칠 얘기 나눠보니 ..." },
  "conversation": [
    { "seq": 1, "speaker": "ME",      "text": "며칠 얘기 나눠보니 ..." },
    { "seq": 2, "speaker": "PARTNER", "text": "혹시 제가 뭐 실수한 게 있을까요? 한 번만 더 만나보면 안 될까요" }
  ],
  "state": { "sentCount": 1, "maxOutbound": 3, "hoursSincePartnerReply": 4.2 }
}

// Response 200
{
  "message": "실수하신 건 전혀 없어요. 제 쪽 문제라 더 이어가는 게 서로한테 안 좋을 것 같아요. 좋게 기억할게요",
  "shouldTerminate": false, "terminateReason": null,
  "meta": { "runId": "run_01HZQK2", "promptVersion": "exit@2" }
}
```

</details>

<details>
<summary><b>예시 — 1일 넘게 무응답</b></summary>

```jsonc
// Request
{ "state": { "sentCount": 1, "maxOutbound": 3, "hoursSincePartnerReply": 26.0 }, "...": "..." }

// Response 200
{ "message": null, "shouldTerminate": true, "terminateReason": "PARTNER_NO_REPLY",
  "meta": { "runId": "run_01HZQK3", "promptVersion": "exit@2" } }
```

</details>

`shouldTerminate`는 **권고**이고 최종 종료는 백엔드가 결정한다.

<sub>[↑ 목차로](#목차)</sub>

---

### 5.7 관상

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 관상 분석 | 유저 | `POST` | `/face/analyses` | 비동기 · 20~40초 |
| 관상 재해석 | 백엔드 | `POST` | `/face/analyses/{analysisId}/reinterpret` | 비동기 · 10~20초 · Vision 미실행 |

**3단계 파이프라인**

```mermaid
flowchart LR
    A["원본 사진"] --> B["① Vision<br/>간격·비율·형태 계측"]
    B --> C["metrics<br/>결정적 수치"]
    C --> D["② 해석 LLM<br/>수치 → 유형·부위 특징"]
    D --> E["interpretation"]
    E --> F["③ 풀이 LLM<br/>사용자용 문장"]
    F --> G["reading"]
    C -. "reinterpret 재투입" .-> D
```

#### `POST /face/analyses`

```ts
interface FaceAnalysisRequest {
  userId: string;
  image: {
    url: string;
    mimeType: "image/jpeg" | "image/png" | "image/heic" | "image/heif";
    byteSize: number;               // 최대 10MB
    isNewUpload: boolean;           // true면 분석 후 원본 삭제
  };
}

// Job.result
interface FaceAnalysisResult {
  analysisId: string;
  metrics: FaceMetrics;             // ① 결정적
  interpretation: FaceInterpretation;
  reading: FaceReading;             // 화면 노출값
  sourceRetained: false;
  pipeline: { visionVersion: string; interpretPromptVersion: string; readingPromptVersion: string };
}

interface FaceMetrics {
  landmarkVersion: string;
  ratios: {
    faceLengthToWidth: number;
    upperMiddleLower: [number, number, number];   // 삼정 비율, 합 1.0
    eyeSpacingToEyeWidth: number;
    noseWidthToFaceWidth: number;
    mouthWidthToFaceWidth: number;
    jawWidthToCheekWidth: number;
    foreheadHeightToFaceLength: number;
  };
  shapes: {
    faceOutline: "OVAL" | "ROUND" | "SQUARE" | "HEART" | "LONG" | "DIAMOND";
    eyeShape: "ROUND" | "ALMOND" | "UPTURNED" | "DOWNTURNED" | "MONOLID";
    eyebrowShape: "STRAIGHT" | "ARCHED" | "ANGLED" | "ROUNDED";
    noseShape: "STRAIGHT" | "ROUNDED" | "UPTURNED" | "AQUILINE";
    lipShape: "FULL" | "THIN" | "BOW" | "WIDE";
    jawLine: "SOFT" | "DEFINED" | "ANGULAR";
  };
  quality: { brightness: number; sharpness: number; yawDeg: number; pitchDeg: number };
}

interface FaceInterpretation {
  element: Element;
  elementScores: Record<Element, number>;        // 합 100
  parts: { part: "FOREHEAD"|"EYES"|"EYEBROWS"|"NOSE"|"MOUTH"|"JAW";
           finding: string; basis: string[] }[];
  personalityTags: string[];        // 최대 5
}

interface FaceReading {
  typeName: string;                 // "목형"
  summary: string;                  // 최대 45자
  tags: string[];                   // 최대 5
  partReadings: { part: string; text: string }[];   // 각 최대 60자
  compatibleElements: Element[];
  disclosure: { chip: "AI 생성"; text: string };
}
```

<details>
<summary><b>예시 — Job.result (축약)</b></summary>

```jsonc
{
  "analysisId": "fca_01HZQN",
  "metrics": {
    "landmarkVersion": "mp-face-mesh@478",
    "ratios": { "faceLengthToWidth": 1.42, "upperMiddleLower": [0.34, 0.33, 0.33],
                "eyeSpacingToEyeWidth": 1.08, "noseWidthToFaceWidth": 0.24,
                "mouthWidthToFaceWidth": 0.38, "jawWidthToCheekWidth": 0.81,
                "foreheadHeightToFaceLength": 0.34 },
    "shapes": { "faceOutline": "OVAL", "eyeShape": "ALMOND", "eyebrowShape": "STRAIGHT",
                "noseShape": "STRAIGHT", "lipShape": "THIN", "jawLine": "SOFT" },
    "quality": { "brightness": 0.62, "sharpness": 0.78, "yawDeg": 3.1, "pitchDeg": -1.4 }
  },
  "interpretation": {
    "element": "WOOD",
    "elementScores": { "WOOD": 41, "FIRE": 12, "EARTH": 18, "METAL": 21, "WATER": 8 },
    "parts": [
      { "part": "FOREHEAD", "finding": "이마가 높고 평평하다",
        "basis": ["ratios.foreheadHeightToFaceLength", "ratios.upperMiddleLower"] },
      { "part": "EYES", "finding": "눈매가 길고 간격이 넓다",
        "basis": ["shapes.eyeShape", "ratios.eyeSpacingToEyeWidth"] }
    ],
    "personalityTags": ["신중함", "계획형", "관찰형"]
  },
  "reading": {
    "typeName": "목형", "summary": "차분하게 관계를 쌓아가는 인상이에요",
    "tags": ["차분함", "계획형", "신중함"],
    "partReadings": [
      { "part": "FOREHEAD", "text": "생각을 정리한 뒤 말하는 편으로 보여요" },
      { "part": "EYES",     "text": "상대를 오래 관찰하는 눈매예요" }
    ],
    "compatibleElements": ["FIRE", "WATER"],
    "disclosure": { "chip": "AI 생성", "text": "AI가 만든 해석이에요. 재미로 봐주세요." }
  },
  "sourceRetained": false,
  "pipeline": { "visionVersion": "face-vision@1.4",
                "interpretPromptVersion": "face-interpret@3",
                "readingPromptVersion": "face-reading@5" }
}
```

</details>

`interpretation.parts[].basis`는 **어떤 수치를 근거로 그 소견을 냈는지** 남긴다. 관상은 검증 가능한 도메인이 아니라서, 최소한 근거 추적은 돼야 프롬프트를 고칠 수 있다.

얼굴 미검출 시 `FACE_NOT_DETECTED`(422)를 반환하고 ②③을 실행하지 않는다.

#### `POST /face/analyses/{analysisId}/reinterpret`

```ts
interface ReinterpretRequest {
  metrics: FaceMetrics;             // 저장해둔 계측값
  stages?: ("INTERPRET" | "READING")[];   // 기본 둘 다
}
// 응답은 FaceAnalysisResult에서 metrics 제외
```

`metrics`는 같은 사진이면 항상 같으므로 **프롬프트만 바꿔 재실행할 때 Vision 비용이 들지 않는다.** 파이프라인에서 가장 비싼 단계를 건너뛴다.

<sub>[↑ 목차로](#목차)</sub>

---

### 5.8 사주

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 사주 풀이 | 유저 | `POST` | `/saju/readings` | 비동기 · 10~20초 |

#### `POST /saju/readings`

> **[#4](#4-사주-규칙을-프롬프트로--별도-api는-필요-없다) · [#5](#5-음력윤달-지원-확정) · [#6](#6-오늘의-운세--저장-후-재사용) 반영** — `computation.mode` 추가, 음력·윤달 지원, `precomputed` 재사용.

```ts
interface SajuReadingRequest {
  userId: string;
  name: string;                     // 실명. 사주 외 용도 금지
  birth: {
    date: string;                   // "1998-02-17"
    time: string | null;            // "09:35" 분 단위. 모르면 null
    calendar: "SOLAR" | "LUNAR";
    isLeapMonth: boolean;           // LUNAR일 때만 유효. 기본 false
    timezone: string;               // "Asia/Seoul"
  };
  gender: "MALE" | "FEMALE";
  targetDate?: string;              // 오늘의 운세 기준일. 기본 서버 현재일(KST)
  precomputed?: {                   // 재호출 시 계산 생략
    pillars: SajuPillars;
    fiveElements: ElementBalance;
  };
}

// Job.result
interface SajuReadingResult {
  readingId: string;
  resolvedBirth: {
    solarDate: string;
    lunarDate: string | null;
    isLeapMonth: boolean;
    appliedSolarTerm: string;       // 월주 판정에 쓴 절기
    yajasiApplied: boolean;         // 야자시 보정 여부
  };
  pillars: SajuPillars;
  fiveElements: ElementBalance;
  todayFortune: TodayFortune;
  yearFortune: YearFortune;
  loveStyle: { headline: string; body: string };
  disclosure: { chip: "AI 생성"; text: string };
  computation: {
    mode: "RULE_ENGINE" | "HYBRID" | "PROMPT_ONLY";
    deterministic: boolean;
    ruleEngine: string | null;      // "saju-rule@2.1.0" 또는 null
    narrationPromptVersion: string;
    pillarsReused: boolean;         // precomputed를 썼는지
  };
}

interface SajuPillars {
  included: ("YEAR" | "MONTH" | "DAY" | "HOUR")[];
  year: Pillar; month: Pillar; day: Pillar; hour: Pillar | null;
  dayMaster: string;                // 일간 "甲"
  dayPillarName: string;            // "갑자"
}
interface Pillar { stem: string; branch: string; name: string; }

interface ElementBalance {
  counts: Record<Element, number>;
  dominant: Element;
  lacking: Element[];
}

interface TodayFortune {
  date: string;
  headline: string;                 // 최대 25자
  body: string;                     // 최대 200자
  indicators: { key: "LOVE" | "WEALTH" | "CONDITION"; score: number; comment: string }[];
}

interface YearFortune {
  year: number;
  ganji: string;                    // "병오"
  headline: string;
  body: string;                     // 최대 300자
  goodPeriods: { label: string; reason: string }[];
  cautionPeriods: { label: string; reason: string }[];
}
```

<details>
<summary><b>예시 — 음력 입력 · Job.result (본문 축약)</b></summary>

```jsonc
// Request — 음력 윤달 입력
{
  "userId": "usr_01HZQC", "name": "조혜린",
  "birth": { "date": "1998-02-17", "time": "09:35",
             "calendar": "LUNAR", "isLeapMonth": false, "timezone": "Asia/Seoul" },
  "gender": "FEMALE"
}

// Job.result
{
  "readingId": "sjr_01HZQR",
  "resolvedBirth": {
    "solarDate": "1998-03-14", "lunarDate": "1998-02-17", "isLeapMonth": false,
    "appliedSolarTerm": "경칩", "yajasiApplied": false
  },
  "pillars": {
    "included": ["YEAR", "MONTH", "DAY", "HOUR"],
    "year":  { "stem": "戊", "branch": "寅", "name": "무인" },
    "month": { "stem": "乙", "branch": "卯", "name": "을묘" },
    "day":   { "stem": "甲", "branch": "子", "name": "갑자" },
    "hour":  { "stem": "己", "branch": "巳", "name": "기사" },
    "dayMaster": "甲", "dayPillarName": "갑자"
  },
  "fiveElements": { "counts": { "WOOD": 3, "FIRE": 1, "EARTH": 2, "METAL": 0, "WATER": 2 },
                    "dominant": "WOOD", "lacking": ["METAL"] },
  "todayFortune": {
    "date": "2026-09-01", "headline": "먼저 말을 꺼내기 좋은 날",
    "body": "묵혀둔 연락을 정리하기 좋습니다. 오전보다 오후에 흐름이 부드럽습니다.",
    "indicators": [
      { "key": "LOVE",      "score": 82, "comment": "먼저 다가가면 잘 받아줘요" },
      { "key": "WEALTH",    "score": 61, "comment": "큰 지출은 미루는 게 좋아요" },
      { "key": "CONDITION", "score": 74, "comment": "저녁에 체력이 떨어질 수 있어요" }
    ]
  },
  "yearFortune": {
    "year": 2026, "ganji": "병오", "headline": "관계가 넓어지는 해",
    "body": "새로운 인연이 늘어나는 시기입니다. ...",
    "goodPeriods":   [ { "label": "3~4월", "reason": "일간을 돕는 목(木) 기운이 강해집니다" } ],
    "cautionPeriods":[ { "label": "8월",   "reason": "부족한 금(金)이 더 약해집니다" } ]
  },
  "loveStyle": { "headline": "천천히 확인하고 움직여요", "body": "..." },
  "disclosure": { "chip": "AI 생성", "text": "AI가 만든 해석이에요. 재미로 봐주세요." },
  "computation": { "mode": "HYBRID", "deterministic": true,
                   "ruleEngine": "saju-rule@2.1.0",
                   "narrationPromptVersion": "saju-narrate@5",
                   "pillarsReused": false }
}
```

</details>

`birth.time`이 `null`이면 `included`에서 `HOUR`가 빠지고 `hour: null`이 된다. 시주를 제외하고 풀이한다는 정책이 스키마로 드러난다.

**재호출 패턴**

| 상황 | 호출 | 비용 |
| --- | --- | :---: |
| 최초 풀이 | `precomputed` 없이 | 전체 |
| 저장본 재조회 | **AI 호출 없음** — 백엔드가 DB에서 반환 | 0 |
| 날짜만 갱신 | `precomputed` + 새 `targetDate` | 해설만 |

<sub>[↑ 목차로](#목차)</sub>

---

### 5.9 궁합

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 관상 궁합 채점 | 유저 | `POST` | `/face/compatibility` | 동기 · 200ms · LLM 미사용 |
| 사주 궁합 채점 | 유저 | `POST` | `/saju/compatibility` | 동기 · 200ms · LLM 미사용 |
| 관상 궁합 리포트 | 유저 | `POST` | `/face/compatibility/report` | 비동기 · 10~20초 |
| 사주 궁합 리포트 | 유저 | `POST` | `/saju/compatibility/report` | 비동기 · 10~20초 |

#### 궁합 채점 API

`POST /face/compatibility` · `POST /saju/compatibility` — 목록 화면용이다.
**[부록 A](#부록-a-오행-궁합-점수-테이블)의 표에서 점수를 꺼내므로 LLM을 쓰지 않는다.**

```ts
// 관상
interface FaceCompatRequest {
  me: { userId: string; element: Element; elementScores: Record<Element, number> };
  candidates: { userId: string; element: Element; elementScores: Record<Element, number> }[];  // 최대 50
}

// 사주
interface SajuCompatRequest {
  me: { userId: string; dayPillarName: string; dayMaster: string; fiveElements: ElementBalance };
  candidates: { userId: string; dayPillarName: string; dayMaster: string; fiveElements: ElementBalance }[];
}

interface CompatResponse {
  scores: {
    userId: string;
    score: number;                  // 0~100
    relation: "GENERATED_BY" | "GENERATING" | "SAME" | "CONTROLLING" | "CONTROLLED_BY";
    reason: string;                 // 카드용 한 줄, 최대 40자
    complementBonus: number;        // 오행 보완 가산, -5 ~ +10
  }[];
  method: "RULE_TABLE";
  meta: { latencyMs: number; tableVersion: string };
}
```

<details>
<summary><b>예시 — Request · Response</b></summary>

```jsonc
// Request
{
  "me": { "userId": "usr_01HZQC", "element": "WOOD",
          "elementScores": { "WOOD": 41, "FIRE": 12, "EARTH": 18, "METAL": 21, "WATER": 8 } },
  "candidates": [
    { "userId": "usr_01HZQQ", "element": "FIRE",
      "elementScores": { "WOOD": 14, "FIRE": 46, "EARTH": 20, "METAL": 12, "WATER": 8 } },
    { "userId": "usr_01HZQS", "element": "METAL",
      "elementScores": { "WOOD": 9, "FIRE": 11, "EARTH": 22, "METAL": 48, "WATER": 10 } }
  ]
}

// Response 200
{
  "scores": [
    { "userId": "usr_01HZQQ", "score": 85, "relation": "GENERATING", "complementBonus": 0,
      "reason": "목이 화를 살리는 조합이라 서로를 끌어줘요" },
    { "userId": "usr_01HZQS", "score": 55, "relation": "CONTROLLED_BY", "complementBonus": 10,
      "reason": "부딪힐 수 있지만 부족한 금을 채워주는 상대예요" }
  ],
  "method": "RULE_TABLE",
  "meta": { "latencyMs": 42, "tableVersion": "wuxing@1.0" }
}
```

</details>

**정렬·차단 제외·페이지네이션은 백엔드가 한다.** AI는 점수만 매긴다.

#### 궁합 리포트 API

`POST /face/compatibility/report` · `POST /saju/compatibility/report`

```ts
interface FaceCompatReportRequest {
  me:      { userId: string; nickname: string; interpretation: FaceInterpretation };
  partner: { userId: string; nickname: string; interpretation: FaceInterpretation };
  precomputed?: { score: number; relation: string };   // 채점 결과 재사용
}

interface SajuCompatReportRequest {
  me:      { userId: string; nickname: string; pillars: SajuPillars; fiveElements: ElementBalance };
  partner: { userId: string; nickname: string; pillars: SajuPillars; fiveElements: ElementBalance };
  precomputed?: { score: number; relation: string };
}

// Job.result — 공통
interface CompatReport {
  score: number;
  headline: string;                 // 최대 30자
  paragraphs: { kind: "BASIS" | "CHEMISTRY" | "CAUTION"; text: string }[];  // 정확히 3개
  totalLength: number;              // 500~1000자
  disclosure: { chip: "AI 생성"; text: string };
  scoreBasisExposed: false;
  meta: { runId: string; cached: boolean; cacheKeyVersion: string };
}
```

<details>
<summary><b>예시 — Job.result (본문 축약)</b></summary>

```jsonc
{
  "score": 85,
  "headline": "서로의 속도를 채워주는 조합이에요",
  "paragraphs": [
    { "kind": "BASIS",     "text": "두 분은 목(木)과 화(火)로 이어지는 상생 관계입니다. ..." },
    { "kind": "CHEMISTRY", "text": "한 분은 생각을 정리한 뒤 말하고, 다른 한 분은 ..." },
    { "kind": "CAUTION",   "text": "다만 속도 차이가 오래 이어지면 한쪽이 지칠 수 있습니다. ..." }
  ],
  "totalLength": 742,
  "disclosure": { "chip": "AI 생성", "text": "AI가 만든 해석이에요. 재미로 봐주세요." },
  "scoreBasisExposed": false,
  "meta": { "runId": "run_01HZR9", "cached": false, "cacheKeyVersion": "compat-report@5|gpt-x" }
}
```

</details>

`precomputed`를 넘기면 **목록에서 본 점수와 상세 점수가 달라지는 사고를 막는다.**

`paragraphs`를 3개 고정으로 강제한 이유는 화면정의서가 "오행 근거 · 성향 · 주의점 3문단"으로 명시하기 때문이다. 자유 텍스트면 LLM이 문단 수를 흔들어 레이아웃이 깨진다.

<sub>[↑ 목차로](#목차)</sub>

---

### 5.10 공통

| 기능 | 사용자 | Method | URL | 기타 |
| --- | :---: | :---: | --- | --- |
| 작업 상태 조회 | 백엔드 | `GET` | `/jobs/{jobId}` | 동기 |
| 작업 이벤트 스트림 | 백엔드 | `GET` | `/jobs/{jobId}/events` | SSE |

스키마는 [4.2 비동기 Job](#42-비동기-job)을 따른다.

<sub>[↑ 목차로](#목차)</sub>


### 서비스 아키텍처 전체
<img width="700" alt="image" src="https://github.com/user-attachments/assets/b9986b16-0bb8-412d-a3df-8c2afb0b2612" />

- `업무 데이터`에서 AI 추론 서버로 X → 무상태 설계(들어온 요청만 처리, 기억X)
- `규칙 모듈`에서 궁합 채점과 간지 계산 모델 호출 X 계산
- 객체 저장소 → 사진/대화 파일은 서명 URL로 전달

### AI 추론 서버 내부 모듈 구성
<img width="1100" alt="image" src="https://github.com/user-attachments/assets/cda2c4e6-3cd9-43d8-8a13-09acf4fad82d" />



## 모델 추론 성능 최적화

### 1. 성능 목표
| 지표 | 정의 | 목표 값 | 측정 조건 |
|------|------|------|------|
| 지연 시간(Latency) |  |  |  |
| 처리량(Throughput) |  |  |  |
| 메모리 / GPU 사용량 |  |  |  |
| 비용 |  |  |  |

### 2. 최적화 기법 적용 내역
| 기법 | 적용 여부 | 적용 내용 | 효과 |
|------|------|------|------|
| 배치 처리 |  |  |  |
| 캐싱 |  |  |  |
| 비동기 처리 |  |  |  |
| 모델 경량화 (양자화/증류) |  |  |  |
| 서빙 엔진 최적화 |  |  |  |

### 3. 성능 측정 결과
| 버전 | 조건 | 개선 전 | 개선 후 | 개선율 |
|------|------|------|------|------|
|  |  |  |  |  |

### 4. 부하 테스트
> 테스트 도구, 시나리오, 결과 작성

<br />

## 서비스 아키텍처 모듈화

### 1. 아키텍처 구성도
> 아키텍처 이미지 또는 링크 삽입

### 2. 모듈 구조
| 모듈 | 역할 | 의존 관계 | 비고 |
|------|------|------|------|
| `src/data` |  |  |  |
| `src/features` |  |  |  |
| `src/models` |  |  |  |
| `src/inference` |  |  |  |
| `src/api` |  |  |  |
| `configs/` |  |  |  |

### 3. 모듈 분리 기준
> 계층 분리 원칙, 의존성 방향, 인터페이스 정의 기준 작성

### 4. 설정 및 환경 분리
| 항목 | 관리 방식 | 비고 |
|------|------|------|
| 하이퍼파라미터 |  |  |
| 환경 변수 / 시크릿 |  |  |
| 모델 경로 및 버전 |  |  |

<br />


---

## 부록 A. 오행 궁합 점수 테이블

> **[#3](#3-오행-궁합-점수-테이블--무엇을-말한-것인지) 답변** — 이 표가 "따로 있는 것"이다. 별도 시스템이 아니라 서버 설정값이다.

### A.1 오행 관계

```text
상생(生)  목 → 화 → 토 → 금 → 수 → 목
상극(剋)  목 → 토 → 수 → 화 → 금 → 목
```

### A.2 기본 점수 (행 = 나, 열 = 상대)

| 나 \ 상대 | 목(WOOD) | 화(FIRE) | 토(EARTH) | 금(METAL) | 수(WATER) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **목** | 70 | 85 | 55 | 45 | 90 |
| **화** | 90 | 70 | 85 | 55 | 45 |
| **토** | 45 | 90 | 70 | 85 | 55 |
| **금** | 55 | 45 | 90 | 70 | 85 |
| **수** | 85 | 55 | 45 | 90 | 70 |

### A.3 관계 유형과 배점 근거

| 관계 | 점수 | `relation` | 의미 |
| --- | ---: | --- | --- |
| 피생 (상대가 나를 생함) | **90** | `GENERATED_BY` | 상대가 나를 북돋우는 조합 |
| 상생 (내가 상대를 생함) | **85** | `GENERATING` | 내가 상대를 이끄는 조합 |
| 비화 (같은 오행) | **70** | `SAME` | 편하지만 자극이 적음 |
| 상극 (내가 상대를 극함) | **55** | `CONTROLLING` | 내가 주도하되 부딪힘 |
| 피극 (상대가 나를 극함) | **45** | `CONTROLLED_BY` | 눌리는 느낌이 드는 조합 |

**표가 비대칭인 점에 유의한다.** 목형인 내가 수형 상대를 보면 90점이지만, 수형 상대가 나를 보면 85점이다. 오행 관계 자체가 방향성을 갖기 때문이다. **점수는 상대에게 공개하지 않으므로 문제가 되지 않는다.**

### A.4 오행 보완 가산

기본 점수에 `complementBonus`를 더한 뒤 0~100으로 자른다.

| 조건 | 가산 |
| --- | ---: |
| 상대의 `dominant`가 내 `lacking`에 있음 | **+10** |
| 상대의 `dominant`가 내 `dominant`와 같음 | **-5** |
| 그 외 | 0 |

```text
최종 점수 = clamp(기본 점수 + complementBonus, 0, 100)
```

### A.5 카드 사유 문구 템플릿

`reason`은 LLM이 아니라 이 템플릿에서 생성한다.

| 관계 | 템플릿 |
| --- | --- |
| `GENERATED_BY` | `{상대오행}이 {내오행}을 살려주는 조합이라 편하게 기댈 수 있어요` |
| `GENERATING` | `{내오행}이 {상대오행}을 살리는 조합이라 서로를 끌어줘요` |
| `SAME` | `같은 {내오행} 기운이라 말이 잘 통해요` |
| `CONTROLLING` | `{내오행}이 {상대오행}을 누르는 관계라 속도 차이가 날 수 있어요` |
| `CONTROLLED_BY` | `{상대오행}이 {내오행}을 누르는 관계라 조율이 필요해요` |
| 보완 가산 시 접미 | `+ 부족한 {오행}을 채워주는 상대예요` |

**이 표의 숫자는 서버 설정으로 둔다.** 운영 중 궁합 점수 분포가 한쪽으로 쏠리면 배포 없이 조정할 수 있어야 한다. `tableVersion`을 응답에 실어 어떤 버전으로 매겨진 점수인지 추적한다.

<sub>[↑ 목차로](#목차)</sub>

---

## 부록 B. 캐시 정책

> **[#10](#10-궁합-리포트-캐시-키--프롬프트-버전을-포함한다) 답변** — 상세 설명은 해당 절 참조.

| 항목 | 값 |
| --- | --- |
| 캐시 키 | `myId + partnerId + promptVersion + modelId` |
| TTL | 7일 |
| 캐시 대상 | 궁합 리포트, 관상 `reading`, 사주 해설 |
| 캐시 제외 | 시뮬레이션, 연습 대화, 정리 위임 (매번 달라야 함) |
| 히트 표시 | `meta.cached`, `meta.cacheKeyVersion` |

**저장(DB)과 캐시는 다르다.** 저장된 리포트는 프롬프트를 고쳐도 바꾸지 않는다. 사용자가 어제 본 글이 오늘 달라지면 혼란스럽다. 캐시만 자동 무효화된다.

<sub>[↑ 목차로](#목차)</sub>

---

## 부록 C. 관측과 비용

| 필드 | 설명 |
| --- | --- |
| `runId`, `requestId` | 호출 식별자, 백엔드 요청 ID |
| `feature` | ONBOARDING / PERSONA / TRAIT / STYLE / PHOTO / SIMULATION / PRACTICE / EXIT / FACE / SAJU / COMPAT |
| `stage` | 다단계 파이프라인 단계. `FACE_VISION` / `FACE_INTERPRET` / `FACE_READING` 등 |
| `modelId`, `promptVersion` | 모델·프롬프트 버전 |
| `inputTokens`, `outputTokens`, `costMicros` | 비용 집계 |
| `latencyMs`, `retryCount` | 성능 |
| `safetyVerdict` | PASS / BLOCKED / FLAGGED |
| `piiRedacted` | 개인정보 제거 적용 여부 |
| `cached` | 캐시 히트 여부 |

**단계별 절감 포인트**

| 기능 | 비싼 단계 | 절감 |
| --- | --- | --- |
| 관상 | ① Vision | `metrics` 저장 + `reinterpret`로 ②③만 재실행 |
| 사주 | 해설 LLM | `pillars`·`fiveElements` 저장 후 `precomputed`로 재사용 |
| 궁합 채점 | 없음 | 규칙 테이블. LLM 미사용 |
| 궁합 리포트 | 해설 LLM | 7일 캐시 |
| 시뮬레이션 | 8라운드 생성 | 요약 메모리 + 최근 N턴만 컨텍스트 유지 |
| 말투 추출 | 없음에 가까움 | 통계는 코드, LLM은 샘플 300건만 |

<sub>[↑ 목차로](#목차)</sub>
