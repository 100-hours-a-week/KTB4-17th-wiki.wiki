# \*23\# AI Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](여기에_AI_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [모델 API 설계](#모델 API 설계)
> - [모델 추론 성능 최적화](#모델 추론 성능 최적화)
> - [서비스 아키텍처 모듈화](#서비스 아키텍처 모듈화)
> - [트러블 슈팅](#트러블-슈팅)
> - [데이터 파이프라인](#데이터-파이프라인)
> - [모델 아키텍처](#모델-아키텍처)
> - [실험 관리](#실험-관리)
> - [평가 지표](#평가-지표)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 모델 API 설계
<h3>1.2 전체 목록</h3>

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


<h2>3. 설계 전제</h2>
<p>AI 서버는 <strong>무상태</strong>다. <code>userId</code>·<code>sessionId</code>는 로그·추적용이고 그 값으로 DB를 조회하지 않는다.</p>

항목 | 규칙
-- | --
인증 | 서비스 간 인증(mTLS 또는 X-Service-Token). 회원 토큰을 받지 않는다
컨텍스트 | 페르소나·대화 내역·특성 사전을 매 요청 본문에 실어 보낸다
저장 | AI 서버는 저장하지 않는다. 결과를 반환하고 끝, 저장은 백엔드
쿼터·과금 | 백엔드 전담
사용자 문구 | 백엔드가 만든다. AI는 코드와 개발자용 영문 메시지만 반환
알림·푸시 | 백엔드 발송


<h4>채점 — <code>POST /face/compatibility</code> · <code>POST /saju/compatibility</code></h4>
<p>목록 화면용이다. <strong>부록 A의 표에서 점수를 꺼내므로 LLM을 쓰지 않는다.</strong></p>
<pre><code class="language-tsx">// 관상
interface FaceCompatRequest {
  me: { userId: string; element: Element; elementScores: Record&lt;Element, number&gt; };
  candidates: { userId: string; element: Element; elementScores: Record&lt;Element, number&gt; }[];  // 최대 50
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
    relation: &quot;GENERATED_BY&quot; | &quot;GENERATING&quot; | &quot;SAME&quot; | &quot;CONTROLLING&quot; | &quot;CONTROLLED_BY&quot;;
    reason: string;                 // 카드용 한 줄, 최대 40자
    complementBonus: number;        // 오행 보완 가산, -5 ~ +10
  }[];
  method: &quot;RULE_TABLE&quot;;
  meta: { latencyMs: number; tableVersion: string };
}
</code></pre>
<pre><code class="language-json">// Request
{
  &quot;me&quot;: { &quot;userId&quot;: &quot;usr_01HZQC&quot;, &quot;element&quot;: &quot;WOOD&quot;,
          &quot;elementScores&quot;: { &quot;WOOD&quot;: 41, &quot;FIRE&quot;: 12, &quot;EARTH&quot;: 18, &quot;METAL&quot;: 21, &quot;WATER&quot;: 8 } },
  &quot;candidates&quot;: [
    { &quot;userId&quot;: &quot;usr_01HZQQ&quot;, &quot;element&quot;: &quot;FIRE&quot;,
      &quot;elementScores&quot;: { &quot;WOOD&quot;: 14, &quot;FIRE&quot;: 46, &quot;EARTH&quot;: 20, &quot;METAL&quot;: 12, &quot;WATER&quot;: 8 } },
    { &quot;userId&quot;: &quot;usr_01HZQS&quot;, &quot;element&quot;: &quot;METAL&quot;,
      &quot;elementScores&quot;: { &quot;WOOD&quot;: 9, &quot;FIRE&quot;: 11, &quot;EARTH&quot;: 22, &quot;METAL&quot;: 48, &quot;WATER&quot;: 10 } }
  ]
}

// Response 200
{
  &quot;scores&quot;: [
    { &quot;userId&quot;: &quot;usr_01HZQQ&quot;, &quot;score&quot;: 85, &quot;relation&quot;: &quot;GENERATING&quot;, &quot;complementBonus&quot;: 0,
      &quot;reason&quot;: &quot;목이 화를 살리는 조합이라 서로를 끌어줘요&quot; },
    { &quot;userId&quot;: &quot;usr_01HZQS&quot;, &quot;score&quot;: 55, &quot;relation&quot;: &quot;CONTROLLED_BY&quot;, &quot;complementBonus&quot;: 10,
      &quot;reason&quot;: &quot;부딪힐 수 있지만 부족한 금을 채워주는 상대예요&quot; }
  ],
  &quot;method&quot;: &quot;RULE_TABLE&quot;,
  &quot;meta&quot;: { &quot;latencyMs&quot;: 42, &quot;tableVersion&quot;: &quot;wuxing@1.0&quot; }
}
</code></pre>
<p><strong>정렬·차단 제외·페이지네이션은 백엔드가 한다.</strong> AI는 점수만 매긴다.</p>
<h4>리포트 — <code>POST /face/compatibility/report</code> · <code>POST /saju/compatibility/report</code></h4>
<pre><code class="language-tsx">interface FaceCompatReportRequest {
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
  paragraphs: { kind: &quot;BASIS&quot; | &quot;CHEMISTRY&quot; | &quot;CAUTION&quot;; text: string }[];  // 정확히 3개
  totalLength: number;              // 500~1000자
  disclosure: { chip: &quot;AI 생성&quot;; text: string };
  scoreBasisExposed: false;
  meta: { runId: string; cached: boolean; cacheKeyVersion: string };
}
</code></pre>
<pre><code class="language-json">// Job.result (본문 축약)
{
  &quot;score&quot;: 85,
  &quot;headline&quot;: &quot;서로의 속도를 채워주는 조합이에요&quot;,
  &quot;paragraphs&quot;: [
    { &quot;kind&quot;: &quot;BASIS&quot;,     &quot;text&quot;: &quot;두 분은 목(木)과 화(火)로 이어지는 상생 관계입니다. ...&quot; },
    { &quot;kind&quot;: &quot;CHEMISTRY&quot;, &quot;text&quot;: &quot;한 분은 생각을 정리한 뒤 말하고, 다른 한 분은 ...&quot; },
    { &quot;kind&quot;: &quot;CAUTION&quot;,   &quot;text&quot;: &quot;다만 속도 차이가 오래 이어지면 한쪽이 지칠 수 있습니다. ...&quot; }
  ],
  &quot;totalLength&quot;: 742,
  &quot;disclosure&quot;: { &quot;chip&quot;: &quot;AI 생성&quot;, &quot;text&quot;: &quot;AI가 만든 해석이에요. 재미로 봐주세요.&quot; },
  &quot;scoreBasisExposed&quot;: false,
  &quot;meta&quot;: { &quot;runId&quot;: &quot;run_01HZR9&quot;, &quot;cached&quot;: false, &quot;cacheKeyVersion&quot;: &quot;compat-report@5|gpt-x&quot; }
}
</code></pre>
<p><code>precomputed</code>를 넘기면 <strong>목록에서 본 점수와 상세 점수가 달라지는 사고를 막는다.</strong></p>
<p><code>paragraphs</code>를 3개 고정으로 강제한 이유는 화면정의서가 “오행 근거 · 성향 · 주의점 3문단”으로 명시하기 때문이다. 자유 텍스트면 LLM이 문단 수를 흔들어 레이아웃이 깨진다.</p>
<!-- notionvc: 5b8f700b-ef27-479a-b2e2-b09d430a4a0e -->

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

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## 데이터 파이프라인

### 1. 데이터셋 개요
| 데이터셋 | 출처 | 규모 | 라이선스 | 비고 |
|------|------|------|------|------|
|  |  |  |  |  |

### 2. 데이터 스키마
| 컬럼/필드 | 타입 | 설명 | 결측 처리 |
|------|------|------|------|
|  |  |  |  |

### 3. 전처리 흐름
> 수집 → 정제 → 라벨링 → 분할(train/valid/test) → 피처 생성 흐름도 또는 설명 삽입

### 4. 데이터 버전 관리
> 저장 위치, 버전 관리 도구(DVC 등), 갱신 주기 작성

<br />

## 모델 아키텍처
> 모델 구조 이미지 또는 링크 삽입

| 항목 | 내용 |
|------|------|
| 태스크 유형 |  |
| 베이스 모델 |  |
| 입력 / 출력 |  |
| 학습 방식 |  |
| 학습 환경 (GPU 등) |  |

<br />

## 실험 관리

### 1. 실험 추적 도구
> 사용 도구(MLflow, W&B 등) 및 대시보드 링크 작성

### 2. 실험 기록
| 실험 ID | 변경 사항 | 하이퍼파라미터 | 주요 지표 | 결과/결론 |
|------|------|------|------|------|
|  |  |  |  |  |

### 3. 모델 버전 관리
| 버전 | 학습 데이터 | 성능 | 배포 여부 | 비고 |
|------|------|------|------|------|
|  |  |  |  |  |

<br />

## 평가 지표
> 예시 <br>

| 지표 | 정의 | 목표 값 | 선정 이유 |
|------|------|------|------|
|  |  |  |  |

<br />

## 배포 환경 및 CI/CD 파이프라인
> 학습 파이프라인, 모델 레지스트리, 서빙 환경, 재학습 트리거, 모니터링 구성 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Ruff / Flake8 |  |  |
| Black / isort |  |  |
| mypy |  |  |
| pytest + coverage |  |  |
| nbstripout |  |  |
| pre-commit |  |  |
| DVC |  |  |
| SonarQube |  |  |