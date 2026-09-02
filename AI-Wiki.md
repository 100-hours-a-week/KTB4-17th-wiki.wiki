# \*23\# AI Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](여기에_AI_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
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

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 |
end_of_line | lf |
indent_style | space |
indent_size | 4 |
insert_final_newline | true |
trim_trailing_whitespace | true |
max_line_length | 88 |

### 2. Linter / Formatter 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 |
함수명 및 변수명 |
상수명 |
모듈/패키지명 |
타입 힌트 |
docstring 스타일 |
최대 라인 길이 |
import 순서 |
매직 넘버 |
전역 변수 |
random seed 고정 |

### 3. 실험 / 모델 네이밍 컨벤션
> 예시 <br>

대상 | 규칙 | 예시
-- | -- | --
실험 이름 | |
모델 체크포인트 | |
데이터셋 버전 | |
config 파일 | |

### 4. 커밋 메시지 컨벤션
> 예시
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build |
chore |
data |
docs |
exp |
feat |
fix |
model |
perf |
refactor |
style |
test |
deploy |

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>exp: 실험 요약 (#이슈번호)

실험 조건과 결과에 대한 간단한 설명 추가

</code></pre>

### 5. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>노트북은 출력(output)을 제거한 후 커밋합니다.</li>
<li>데이터 및 모델 가중치 파일은 레포지토리에 직접 커밋하지 않습니다.</li>
<li>실험 코드는 config로 하이퍼파라미터를 분리하고 하드코딩하지 않습니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>

<br />

## 모델 API 설계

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