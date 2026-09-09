<h2 data-heading="목차">목차</h2>
<ol>
<li><a href="#1-멀티스텝-도입-판단과-전체-지도" data-href="#1-멀티스텝-도입-판단과-전체-지도" class="internal-link">멀티스텝 도입 판단과 전체 지도</a></li>
<li><a href="#2-페르소나-파이프라인" data-href="#2-페르소나-파이프라인" class="internal-link">페르소나 파이프라인</a></li>
<li><a href="#3-비전-파이프라인" data-href="#3-비전-파이프라인" class="internal-link">비전 파이프라인</a></li>
<li><a href="#4-사주-파이프라인" data-href="#4-사주-파이프라인" class="internal-link">사주 파이프라인</a></li>
<li><a href="#5-대화-파이프라인" data-href="#5-대화-파이프라인" class="internal-link">대화 파이프라인</a></li>
<li><a href="#6-리포트-파이프라인" data-href="#6-리포트-파이프라인" class="internal-link">리포트 파이프라인</a></li>
<li><a href="#7-대화-정리-위임-파이프라인" data-href="#7-대화-정리-위임-파이프라인" class="internal-link">대화 정리 위임 파이프라인</a></li>
<li><a href="#8-전체-모델도구프레임워크" data-href="#8-전체-모델도구프레임워크" class="internal-link">전체 - 모델·도구·프레임워크</a></li>
<li><a href="#9-기대-효과와-멀티스텝이-불필요한-구간" data-href="#9-기대-효과와-멀티스텝이-불필요한-구간" class="internal-link">기대 효과와 멀티스텝이 불필요한 구간</a></li>
</ol>
<hr>
<h2 data-heading="1. 멀티스텝 도입 판단과 전체 지도">1. 멀티스텝 도입 판단과 전체 지도</h2>
<h3 data-heading="1-2) 파이프라인 14종 요약">1-2) 파이프라인 14종 요약</h3>

# | 파이프라인 | 엔드포인트 | 패턴 | 단계 수 · 결정적/모델 | 오케스트레이션
-- | -- | -- | -- | -- | --
P1 | 온보딩 가치관 질의응답 | POST /personas/{buildId}/build-answers | A · 동기 | 5 · 4/1 | LangGraph 노드 1개 + 상태기계
P2 | 추가(되묻기) 질의응답 → 재요약 | build-answers → build-summary | A · 동기 | 5 · 2/3 | LangGraph persona_build_graph
P3 | 가치관 특성 요약 | POST /personas/{buildId}/build-summary | A · 동기 | 5 · 3/2 | LangGraph 분기 2 + 병합
P4 | 카카오톡 기반 말투 추출 | POST /personas/{personaId}/style-extractions | A · 동기 | 8 · 7/1 | 결정적 파이프 + 체인 1
P5 | 대화 기반 특성 추출 | POST /personas/{personaId}/trait-extractions | A · 동기 | 5 · 4/1 | 단일 체인 + 후처리
P6 | 대표 사진 정면 인식 | POST /profile-images/{id}/verifications | A · 동기 | 7 · 6/1 | CV 파이프 + VLM 1
P7 | 관상 분석 (V+LM) | POST /face-analyses | C · Job | 9 · 6/3 | LangGraph face_analysis_graph
P8 | 사주 분석 | POST /saju-readings | C · Job | 7 · 6/1 | LangGraph saju_reading_graph
P9 | 연습 대화 (AI–User) | POST /practice-sessions/{id}/messages | A · 동기 | 5 · 4/1 | 단일 체인 + 가드
P10 | 시뮬레이션 (AI–AI) | POST /simulation-sessions/{id}/runs | B · SSE | 7 · 6/1 (라운드 루프) | LangGraph 루프 + SSE
P11 | 시뮬레이션 리포트 | POST /simulation-sessions/{id}/reports | A · 동기 | 5 · 4/1 | 단일 체인 + 검증기
P12 | 관상 궁합 리포트 | POST /face-compatibility-reports | A · 동기 | 5 · 4/1 | 단일 체인 + 문단 검증
P13 | 사주 궁합 리포트 | POST /saju-compatibility-reports | A · 동기 | 5 · 4/1 | 단일 체인 + 문단 검증
P14 | 대화 정리 위임 | .../exit-delegations/{id}/drafts → .../messages | A · 동기 2회 | 8 · 6/2 | 2단 체인 · 사람 개입


<p><strong>모든 행에서 "모델을 바꿔도 계산이 안 흔들리고, 계산을 바꿔도 모델 평가를 다시 안 돌린다"가 성립합니다.</strong> 이것이 이 서비스에서 멀티스텝 구조를 채택한 실질적인 이유입니다.</p>## **단계 4: 멀티스텝 AI/파이프라인 구현 검토 (모델 유형별)**

Why: 

복잡한 AI 응용에서 여러 모델이나 모듈을 순차적으로 호출하는 파이프라인이 필요할 수 있다. 

텍스트 기반 서비스라면 LangChain을 활용해 질의·검색·응답을 체인으로 구성할 수 있다. 비전이나 음성 서비스에서는 객체 탐지→특징 추출→분류 같은 전처리·후처리 단계가 이어지며, 이 흐름을 체계적으로 설계해야 한다. 

이러한 복잡성이 모든 서비스에 필요한 것은 아니므로, 자신의 서비스에 멀티스텝 파이프라인이 유의미한지 검토하여 선택한다.

설계 과제:

- **LLM 서비스: 기존처럼 LangChain이나 유사 프레임워크를 사용해 질의 처리 흐름을 설계한다.**
- **비전 서비스: 객체 검출, 특징 추출, 분류, 자세추정 등으로 구성된 파이프라인을 설계하고, 각 모듈 간 인터페이스와 병목을 식별한다.**
- 음성 서비스: 음성 전처리, 음성 인식(또는 임베딩 추출), 의미 분석 단계로 구성된 파이프라인을 정의한다. 필요한 경우 TTS, STT, VAD 모듈을 포함한다.
- 이미지/영상 생성 서비스: 생성 과정에서 필요한 여러 단계를 체계화한다. 예를 들어, Text-to-Image 생성에서 참고 이미지/텍스트를 검색한 뒤 이미지 생성 모델을 호출하여 고해상도 이미지를 생성하고, 후처리로 스타일 변환이나 압축을 수행한다. Text-to-Video 생성의 경우, 프롬프트 분석, 레퍼런스 영상 검색, 생성 모델 호출, 프레임 일관성 후처리 등을 설계한다.
- **기타 모델: 필요에 따라 여러 알고리즘이나 도구를 조합해야 한다면, 해당 흐름을 명확히 정의한다.**

제출 항목:

- [ ]  설계한 멀티스텝 체인/파이프라인의 다이어그램(각 단계와 역할 설명).
- [ ]  사용한 모델·도구·프레임워크 목록, 선택 이유와 기대 효과.
- [ ]  구현 코드의 일부 또는 의사코드(프롬프트 구성, 모듈 호출 함수 등).
- [ ]  멀티스텝 구조 도입으로 기대되는 이점과 서비스 요구와의 관련성 / 멀티스텝이 불필요하다고 판단한 이유

---

작성일 : 2026년 09월 08일<br/>
수정일 : 2026년 09월 09일<br/>
작성자 : lena.cho, yuta.jeong

> **이 문서의 전제**
> 1. 파이프라인의 단위는 **엔드포인트 1건**이다. 확정 API 15개(`[AI] API 설계 문서 v1` 기준) 각각이 하나의 체인으로 대응된다.
> 2. **모델을 부르는 단계와 코드로 끝나는 단계를 같은 그림에 그린다.** 만세력 계산·카카오톡 파싱·통계·랜드마크 계측·검증기는 GPU를 쓰지 않지만 파이프라인의 정식 단계다.
> 3. 단계 분리의 기준은 "쪼개면 빨라지는가"가 아니라 **"쪼개면 각각 따로 테스트·교체·재시도할 수 있는가"** 이다.
> 4. **AI 서버는 요청 간 상태를 프로세스에 두지 않으며(인스턴스 무상태), 데이터는 AI 전용 PostgreSQL을 정본으로 보유한다.** 백엔드 RDB는 조회하지 않고, 필요한 외부 데이터는 요청 본문으로 받는다. Job 상태·진행률·결과의 정본은 `ai_job`이며 Redis는 큐다. `pgvector`는 v1 미사용([[§8-5](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#8-5-%EB%B2%A1%ED%84%B0-%EA%B2%80%EC%83%89-pgvector-%EB%8F%84%EC%9E%85-%ED%8C%90%EB%8B%A8)](#8-5-벡터-검색-pgvector-도입-판단)).

---

## 목차

1. [[멀티스텝 도입 판단과 전체 지도](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#1-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-%EB%8F%84%EC%9E%85-%ED%8C%90%EB%8B%A8%EA%B3%BC-%EC%A0%84%EC%B2%B4-%EC%A7%80%EB%8F%84)](#1-멀티스텝-도입-판단과-전체-지도)
2. [[페르소나 파이프라인](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#2-%ED%8E%98%EB%A5%B4%EC%86%8C%EB%82%98-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](#2-페르소나-파이프라인)
3. [[비전 파이프라인](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#3-%EB%B9%84%EC%A0%84-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](#3-비전-파이프라인)
4. [[사주 파이프라인](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#4-%EC%82%AC%EC%A3%BC-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](#4-사주-파이프라인)
5. [[대화 파이프라인](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#5-%EB%8C%80%ED%99%94-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](#5-대화-파이프라인)
6. [[리포트 파이프라인](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#6-%EB%A6%AC%ED%8F%AC%ED%8A%B8-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](#6-리포트-파이프라인)
7. [[대화 정리 위임 파이프라인](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#7-%EB%8C%80%ED%99%94-%EC%A0%95%EB%A6%AC-%EC%9C%84%EC%9E%84-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](#7-대화-정리-위임-파이프라인)
8. [[전체 - 모델·도구·프레임워크](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#8-%EC%A0%84%EC%B2%B4-%EB%AA%A8%EB%8D%B8%EB%8F%84%EA%B5%AC%ED%94%84%EB%A0%88%EC%9E%84%EC%9B%8C%ED%81%AC)](#8-전체-모델도구프레임워크)
9. [[기대 효과와 멀티스텝이 불필요한 구간](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#9-%EA%B8%B0%EB%8C%80-%ED%9A%A8%EA%B3%BC%EC%99%80-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D%EC%9D%B4-%EB%B6%88%ED%95%84%EC%9A%94%ED%95%9C-%EA%B5%AC%EA%B0%84)](#9-기대-효과와-멀티스텝이-불필요한-구간)

---

## 1. 멀티스텝 도입 판단과 전체 지도

### 1-2) 파이프라인 14종 요약
|   # | 파이프라인              | 엔드포인트                                               | 패턴        | 단계 수 · 결정적/모델    | 오케스트레이션                         |
| --: | ------------------ | --------------------------------------------------- | --------- | ---------------- | ------------------------------- |
|  P1 | 온보딩 가치관 질의응답       | `POST /personas/{buildId}/build-answers`            | A · 동기    | 5 · 4/1          | LangGraph 노드 1개 + 상태기계          |
|  P2 | 추가(되묻기) 질의응답 → 재요약 | `build-answers` → `build-summary`                   | A · 동기    | 5 · 2/3          | LangGraph `persona_build_graph` |
|  P3 | 가치관 특성 요약          | `POST /personas/{buildId}/build-summary`            | A · 동기    | 5 · 3/2          | LangGraph 분기 2 + 병합             |
|  P4 | 카카오톡 기반 말투 추출      | `POST /personas/{personaId}/style-extractions`      | A · 동기    | 8 · 7/1          | 결정적 파이프 + 체인 1                  |
|  P5 | 대화 기반 특성 추출        | `POST /personas/{personaId}/trait-extractions`      | A · 동기    | 5 · 4/1          | 단일 체인 + 후처리                     |
|  P6 | 대표 사진 정면 인식        | `POST /profile-images/{id}/verifications`           | A · 동기    | 7 · 6/1          | CV 파이프 + VLM 1                  |
|  P7 | 관상 분석 **(V+LM)**   | `POST /face-analyses`                               | C · Job   | 9 · 6/3          | LangGraph `face_analysis_graph` |
|  P8 | 사주 분석              | `POST /saju-readings`                               | C · Job   | 7 · 6/1          | LangGraph `saju_reading_graph`  |
|  P9 | 연습 대화 (AI–User)    | `POST /practice-sessions/{id}/messages`             | A · 동기    | 5 · 4/1          | 단일 체인 + 가드                      |
| P10 | 시뮬레이션 (AI–AI)      | `POST /simulation-sessions/{id}/runs`               | B · SSE   | 7 · 6/1 (라운드 루프) | LangGraph 루프 + SSE              |
| P11 | 시뮬레이션 리포트          | `POST /simulation-sessions/{id}/reports`            | A · 동기    | 5 · 4/1          | 단일 체인 + 검증기                     |
| P12 | 관상 궁합 리포트          | `POST /face-compatibility-reports`                  | A · 동기    | 5 · 4/1          | 단일 체인 + 문단 검증                   |
| P13 | 사주 궁합 리포트          | `POST /saju-compatibility-reports`                  | A · 동기    | 5 · 4/1          | 단일 체인 + 문단 검증                   |
| P14 | 대화 정리 위임           | `.../exit-delegations/{id}/drafts` → `.../messages` | A · 동기 2회 | 8 · 6/2          | 2단 체인 · 사람 개입                   |


> **전체 단계 86개 중 모델을 호출하는 단계는 20개(23%)** 입니다. 
> 나머지 77%는 파싱·계측·통계·규칙·검증으로 CPU에서 끝나며 비용이 0입니다. 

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

#### 패턴 A · 동기 JSON — 페르소나 · 연습 대화

```mermaid
sequenceDiagram
    participant APP as 모바일 앱
    participant BE as 백엔드 · 채팅/페르소나
    participant AI as AI 추론 서버

    APP->>BE: POST /api/v1/practice/sessions/{id}/messages
    BE->>BE: 상대 PersonaDocument · history 조립
    BE->>AI: POST /ai/api/v1/practice-sessions/{id}/messages<br/>targetPersona + history + userMessage
    Note over AI: ai_practice_chat 기록 · 15초 타임아웃<br/>회원·쿼터는 조회하지 않음
    AI-->>BE: aiResponse · status · meta 반환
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
    BE->>AI: POST /ai/api/v1/simulation-sessions/{id}/runs<br/>myPersona + targetPersona (둘 다 필수)
    AI-->>BE: 200 text/event-stream · started
    loop 8라운드 · 발화 16건
        AI->>AI: ai_simulation_message 1행 기록
        AI-->>BE: event message · 완성 발화 1건
        BE-->>APP: 말풍선 중계
    end
    Note over BE,APP: 30초 초과 시 백엔드가 대기 문구 전환
    AI-->>BE: event completed
    BE->>BE: 세션 ENDED 투영 · 보류/완료 상태 확정
    BE-->>APP: 완료
```


#### 패턴 C · 비동기 Job — 관상 · 사주

```mermaid
sequenceDiagram
    participant APP as 모바일 앱
    participant BE as 백엔드 · 분석
    participant OBJ as 객체 저장소
    participant AI as AI 추론 서버
    participant PUSH as 푸시

    APP->>BE: 관상 분석 시작 · S-face-14
    BE->>BE: 일일 1회 쿼터 차감 · AnalysisJob 생성
    BE->>OBJ: 단기 서명 URL 발급
    BE->>AI: POST /ai/api/v1/face-analyses<br/>Idempotency-Key + imageKey
    AI-->>BE: jobId (QUEUED)
    AI->>OBJ: 원본 읽기 · 읽기 전용
    Note over AI: ① CV 랜드마크 계측 → landmarks<br/>② VLM 정성 계측 → metrics<br/>③ 해석 LLM → interpretation<br/>④ 풀이 LLM → reading
    loop 진행률 폴링
        BE->>AI: GET /ai/api/v1/jobs/{jobId}
        AI-->>BE: progress · stage
        BE-->>APP: 진행률 · 99% 도달 시 취소 비활성
    end
    AI->>AI: face_analysis_result 기록 · ai_job COMPLETED
    AI-->>BE: COMPLETED · result 반환 · sourceRetained false
    BE->>BE: 투영 갱신 · 원본 폐기 확인
    BE->>PUSH: 완료 알림
    PUSH-->>APP: 푸시
```

---

## 2. 페르소나 파이프라인

페르소나는 **문답(가치관)과 대화 파일(말투)이 역할을 나눠 하나의 페르소나 문서를 만드는** 구조입니다. 

### 2-1) 온보딩 가치관 질의응답

`POST /ai/api/v1/personas/{buildId}/build-answers` · 동기

```mermaid
flowchart LR
    IN["answer 1~200자"] --> V["입력 검증<br/>길이 · 경로 ID 대조"]
    V --> S["question_flow_service<br/>진행 규칙 상태기계<br/>기본 5문항 · 문항당 추가 1"]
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

- `build_sessions.current_step`(0~5)이 어디까지 왔는지를, `build_items`가 단계별 질문·답변을 1행씩 보관합니다. 
- 기본 5문항에 문항당 추가 1개가 붙어 최대 10턴이며, 중도 이탈한 세션은 `IN_PROGRESS`로 남았다가 폐기됩니다.

### *2-2) 추가 가치관 질의응답 및 재응답*

`build-answers`(FOLLOWUP 분기) → `build-summary` · 동기

```mermaid
flowchart LR
    A["답변 판정<br/>FOLLOWUP_REQUIRED"] --> B["추가 질문 생성<br/>직전 답변의 빈 축을 겨냥"]
    B --> C["재답변 수집<br/>1회 한정"]
    C --> D{"2회차도 무관?"}
    D -- "예" --> E["다음 문항으로 이동<br/>결정적 · 모델 재호출 없음"]
    D -- "아니오" --> F["followup 수락"]
    E --> G["build-summary<br/>기본 + 추가 문답 병합"]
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

### 2-3) 가치관 특성 요약 

`POST /ai/api/v1/personas/{buildId}/build-summary` · 동기

```mermaid
flowchart TB
    IN["문답 5건 + followup"] --> A["assembler<br/>문답 정규화 · PII 마스킹"]
    A --> B["persona_summary_agent<br/>4축 성향 요약"]
    A --> C["trait 후보 추출<br/>동일 호출의 구조화 출력"]
    B --> D["system_prompt_builder<br/>Persona.system_prompt 조립"]
    C --> E["trait_normalizer<br/>카테고리 30자 · 라벨 20자<br/>최대 5개 절단"]
    D --> F["응답 조립<br/>systemPrompt · personalitySummary · traits"]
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

`POST /ai/api/v1/personas/{personaId}/style-extractions` · 동기 

```mermaid
flowchart LR
    IN["내보내기 파일<br/>txt · csv · 최대 20MB"] --> P1["포맷 판별<br/>안드로이드 · iOS · PC 3종"]
    P1 --> P2["kakao_export_parser<br/>정규식 라인 파싱"]
    P2 --> P3["utterance_filter_service<br/>내 발화만 분리<br/>상대 발화 즉시 폐기"]
    P3 --> P4["pii_masker<br/>이름 · 연락처 · 링크"]
    P4 --> P5["style_stats_service<br/>길이 · 종결어미 · 이모지<br/>문장부호 · 자모 축약 빈도"]
    P5 --> P6["sampling_service<br/>층화 추출 300건<br/>토큰 예산 제어"]
    P6 --> P7["style_profile_agent<br/>문체 판정"]
    P7 --> P8["원문 미암기 검증<br/>최장 공통 n-gram"]
    P8 --> OUT["styleProfile<br/>systemPromptPatch"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class P7 model
    class P1,P2,P3,P4,P5,P6,P8 rule
```

| 단계 | 처리 | 성격 | 도구 |
| --- | --- | --- | --- |
| ① 포맷 판별 | 헤더 패턴으로 내보내기 3종 구분 | 결정적 | 정규식 |
| ② 파싱 | `날짜 · 발신자 · 본문` 3필드 분해, 시스템 메시지 제거 | 결정적 | 정규식 · CSV 리더 |
| ③ 발화 분리 | 내 발화만 남기고 **상대 발화 즉시 폐기** | 결정적 | 발신자 매칭 |
| ④ 마스킹 | 실명·연락처·URL 치환 | 결정적 | `shared/privacy` |
| ⑤ 통계 | 평균 길이, 종결어미 top-k, 이모지율, 물음표·느낌표 비율, 응답 간격 분포 | 결정적 | `collections.Counter` |
| ⑥ 샘플링 | 길이·시간대 층화 후 **300건**만 선별 | 결정적 | 토큰 예산 계산기 |
| ⑦ 문체 판정 | 말투 톤·호칭·어미 성향 서술 + `systemPromptPatch` | **LLM** `style-profile@n` | 구조화 출력 |
| ⑧ 미암기 검증 | 생성문과 원본의 연속 일치 어절 수 측정 | 결정적 | n-gram 비교 |
- 대화 원문은 **AI 서버에 저장하지 않고 상용 API로도 전송하지 않습니다.**

### 2-5) 대화 기반 특성 추출

`POST /ai/api/v1/personas/{personaId}/trait-extractions` · 동기

```mermaid
flowchart LR
    IN["연습 대화 transcript"] --> A["chat_history_filter<br/>사용자 발화만 · 500자 제한"]
    A --> B["transcript_assembler<br/>최근 N턴 + 이전 요약 압축"]
    B --> C["trait_extract_agent<br/>특성 후보 추출"]
    C --> D["trait_dedup_service<br/>동일 특성 병합"]
    D --> E["observationCount 산정<br/>1~32767 범위 강제 · 최대 5개"]
    E --> OUT["traits[]"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class C model
    class A,B,D,E rule
```

| 단계      | 처리                                        | 성격                        | 비고                              |
| ------- | ----------------------------------------- | ------------------------- | ------------------------------- |
| ① 필터    | AI 응답 제외, 사용자 발화만 근거로 사용                  | 결정적                       | 상대 발화로 사용자 특성을 만들지 않기 위함        |
| ② 압축    | 최근 N턴 원문 + 그 이전은 요약                       | 결정적                       | B10 대응                          |
| ③ 추출    | 카테고리·라벨·관찰 횟수 후보                          | **LLM** `trait-extract@n` | 최대 5개                           |
| ④ 병합    | 표기만 다른 동일 특성 통합                           | 결정적                       | 문자열 정규화 + 동의어 표                 |
| ⑤ 범위 강제 | `observationCount` 범위(1~32767), 라벨 20자 절단 | 결정적                       | `persona_trait` 유니크 충돌 시 가산(누적) |

### 2-6) 구현 · 의사코드 · 병목

- 사용 도구: 카카오톡 정규식 파서 · 빈도 통계 · 층화 샘플링 · n-gram 미암기 검증 · 라벨 정규화

```python
# src/features/persona/style/services/style_extract_service.py
async def extract_style(req: PersonaStyleExtractRequest) -> PersonaStyleExtractResponse:
    # ①② 파싱 — 모델 호출 없음
    fmt = detect_export_format(req.exported_text)          # 안드로이드 · iOS · PC
    lines = KakaoExportParser(fmt).parse(req.exported_text)

    # ③ 내 발화만 남기고 상대 발화는 이 시점에 사라진다
    mine = filter_my_utterances(lines, owner=req.member_id)
    if len(mine) < MIN_MESSAGES:                            # 대화 100건 미만
        raise ValidationError("insufficient_messages")

    # ④ 마스킹 ⑤ 통계 — 모델에 넣기 전에 끝낸다
    masked = [pii_masker.mask(u.text) for u in mine]
    stats = style_stats(masked)      # 평균 길이 · 종결어미 top-k · 이모지율 · 문장부호 비율

    # ⑥ 샘플링 — 파일이 2MB여도 모델 입력은 300건으로 고정
    samples = stratified_sample(masked, n=300, budget_tokens=TOKEN_BUDGET)

    # ⑦ 모델 호출 1회
    profile = await model.generate(
        prompt_id="style-profile@3",
        variables={"stats": stats.as_prompt(), "samples": "\n".join(samples)},
        schema=StyleProfileDraft,
        max_tokens=800,
        timeout_s=12.0,
    )

    # ⑧ 원문 미암기 검증 — 생성문이 원본을 그대로 복창하면 패치를 반려한다
    if longest_common_ngram(profile.system_prompt_patch, masked) > NGRAM_LIMIT:
        profile = strip_verbatim(profile)

    return PersonaStyleExtractResponse(
        build_id=req.build_id,
        status="COMPLETED",
        source_message_count=len(mine),
        style_profile=profile.to_dict() | {"stats": stats.to_dict()},
        system_prompt_patch=profile.system_prompt_patch,
    )
    # req.exported_text 는 이 함수를 벗어나지 않는다. 저장 · 로깅하지 않는다.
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

- 결과 : **`photo_verification`1행  저장** (`is_frontal` · `confidence DECIMAL(3,2)` · `reason TEXT`).
- 검사에 쓴 원본과 중간 계측값 저장 X
- 알고리즘 + VLM 결합 방식
- 랜드마크와 기하 계산으로 먼저 거르고, **모호한 케이스(가림·AI 생성)만 VLM으로 넘깁니다.**
### 3-2) 관상 분석 V+LM

`POST /ai/api/v1/face-analyses` · 비동기 Job

```mermaid
flowchart TB
    subgraph PRE["① 전처리 · 결정적"]
        direction LR
        A1["서명 URL 취득"] --> A2["EXIF 보정 · 리사이즈"] --> A3["FaceMesh 468 랜드마크"]
    end

    subgraph MEAS["② 계측"]
        direction LR
        B1["기하 계측<br/>얼굴형 3분류 · 이마 폭 비<br/>눈 간격 비 · 턱선 각도<br/>결정적"] --> B2["VLM 정성 계측<br/>인상 · 분위기<br/>부위별 서술"]
        B2 --> B3["measurement_validator<br/>범위 · 필수 키 검증"]
    end

    subgraph INTERP["③ 해석 · 문장화"]
        direction LR
        C1["face_interpret_agent<br/>부위별 해석<br/>이마 · 눈매 · 입매 · 턱선"] --> C2["요약 · 유형 판정<br/>오행 5분류 · 성향 태그"]
    end

    subgraph POST["④ 후처리 · 결정적"]
        direction LR
        D1["스키마 강제 · 문구 길이"] --> D2["원본 폐기<br/>sourceRetained false"]
    end

    PRE --> MEAS --> INTERP --> POST
    POST --> OUT["JobResponse.result<br/>FaceAnalysisResultData"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class B2,C1,C2 model
    class A1,A2,A3,B1,B3,D1,D2 rule
```

|   # | 단계            | 처리                                         | 성격                          | 진행률 |
| --: | ------------- | ------------------------------------------ | --------------------------- | --- |
|   ① | 이미지 취득        | 단기 서명 URL, 읽기 전용                           | 결정적 I/O                     | 5%  |
|   ② | 전처리           | EXIF 회전 보정, 선 리사이즈 후 디코딩                   | 결정적                         | 10% |
|   ③ | 랜드마크 검출       | FaceMesh 468점                              | 결정적 CV                      | 20% |
|   ④ | **기하 계측**     | 얼굴형(계란·각·둥근), 삼정 비율, 이마 폭 비, 눈 간격 비, 턱선 각도 | 결정적 CV                      | 35% |
|   ⑤ | **VLM 정성 계측** | 랜드마크로 안 나오는 인상·분위기·피부 톤                    | **VLM** `face-frontal@n` 계열 | 55% |
|   ⑥ | 계측값 검증        | 범위·필수 키, 이상치 시 재시도 1회                      | 결정적                         | 60% |

> - 요청(`FaceAnalysisRequest`)에 `measurements`값이 들어오면 ④⑤를 건너뛰고 **⑥부터** 시작
> - `imageKey`만 오면 ①부터 전 구간을 실행합니다. 어느 경로든 계측값은 Job 수명 동안만 메모리에 존재

| ⑦   | **해석 LLM** | 계측값 → 부위별 해석문                   | **LLM** `face-interpret@n` | 80%  |     |
| --- | ---------- | ------------------------------- | -------------------------- | ---- | --- |
| ⑧   | **풀이 LLM** | 오행 5분류 유형 요약 + 성향 태그 + 궁합 높은 유형 | **LLM** `face-interpret@n` | 95%  |     |
| ⑨   | 후처리·폐기     | 스키마 강제, 원본·계측값 폐기 증명            | 결정적                        | 100% |     |
- `face_analysis_result`는 `summary` 한 컬럼만 저장
- 부위별 해석·오행 5분류 유형·성향 태그는 **`summary` 본문에 직렬화** 
	- `ai_job.result`가 `FaceAnalysisResultData` 구조를 그대로 담습니다.
- ④/⑤와 ⑦/⑧ 나누어 재시도 시 많은 시간과 비용이 투자되지 않도록 함.

### 3-3) 구현 · 의사코드 — `face_analysis_graph`

- 사용도구 : MediaPipe FaceMesh · OpenCV `solvePnP` · 라플라시안 분산 · 히스토그램 · 기하 비율 계측

```python
# src/features/face/graphs/face_analysis_graph.py
def build_face_analysis_graph() -> StateGraph:
    g = StateGraph(FaceAnalysisState)

    g.add_node("fetch",       fetch_image_node)        # ① 서명 URL · EXIF 보정      progress 10
    g.add_node("landmark",    landmark_node)           # ③ FaceMesh 468             progress 20
    g.add_node("geometry",    geometry_measure_node)   # ④ 기하 계측 (결정적)         progress 35
    g.add_node("vlm",         vlm_measure_node)        # ⑤ VLM 정성 계측             progress 55
    g.add_node("validate",    measurement_validate_node)  # ⑥ 범위 검증              progress 60
    g.add_node("interpret",   interpretation_node)     # ⑦ 해석 LLM                 progress 80
    g.add_node("summarize",   summary_node)            # ⑧ 풀이 LLM                 progress 95
    g.add_node("finalize",    finalize_node)           # ⑨ 스키마 강제 · 원본 폐기     progress 100

    g.add_edge("fetch", "landmark")
    g.add_edge("landmark", "geometry")
    g.add_edge("geometry", "vlm")          # 좌표로 나오는 값을 먼저 확정한 뒤 VLM에 넘긴다
    g.add_edge("vlm", "validate")
    g.add_conditional_edges(
        "validate",
        lambda s: "retry" if s.measurement_invalid and s.attempt < 2 else "ok",
        {"retry": "vlm", "ok": "interpret"},   # 계측 이상치는 VLM만 1회 재시도
    )
    g.add_edge("interpret", "summarize")
    g.add_edge("summarize", "finalize")
    g.set_entry_point("fetch")
    return g.compile()
```

| 그래프로 얻는 것 | 설명                                                               |
| --------- | ---------------------------------------------------------------- |
| 진행률       | 노드 1개 = `progress` 1구간. `GET /jobs/{jobId}`의 `stage`가 노드 이름과 1:1 |
| 부분 재시도    | 계측 이상치는 **`vlm` 노드만** 다시 돈다. 다운로드·랜드마크를 재실행하지 않음                 |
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
| ⑦ 결과 반환 | `JobResponse.result` | 결정적 | `SajuReadingResultData` |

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

    async def run(self, req: SajuReadingRequest, job_id: str) -> SajuReadingResultData:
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
                "sex": req.sex,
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
### *5-1) 연습 대화 AI–User*

`POST /ai/api/v1/practice-sessions/{sessionId}/messages` · 동기

```mermaid
flowchart LR
    IN["userMessage 500자 이내"] --> A["retry_guard_service<br/>isRetry 중복 생성 차단"]
    A --> B["컨텍스트 조립<br/>상대 페르소나 스냅샷<br/>최근 N턴 + 이전 요약"]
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
| ① 재시도 가드 | 같은 `practiceChatId`로 두 번 오면 최초 결과 재사용   | 결정적                  | 쿼터·중복 생성 방지      |
| ② 조립     | **system 지시문 + 페르소나 문서를 템플릿으로 고정**      | 결정적                  | 프롬프트 캐싱 대상 (B10) |
| ③ 생성     | 상대 페르소나로서 1턴 응답                         | **LLM** `practice@n` | 토큰 스트리밍          |
| ④ 안전 검사  | 페르소나에 근거 없는 사실 진술 차단                    | 결정적 + 규칙             | 정성 지표 P4(귀속 정확성) |
| ⑤ 후처리    | 길이 제한, `practiceChatId`·`sessionId` 되붙임 | 결정적                  | —                |

- 매 턴 동일한 지시문·페르소나 문서를 재전송하는 대신 프리픽스를 고정해 프롬프트 캐싱 대상으로 만들었습니다. 
- *20턴 소진 또는 10턴 이상 진행 후 종료 시의 피드백 생성은 **별도 파이프라인(특성 추출)** 으로 분리되어, 대화 턴의 지연에 섞이지 않습니다. -?*

### *5-2) 시뮬레이션 AI–AI *

`POST /ai/api/v1/simulation-sessions/{sessionId}/runs` · SSE

```mermaid
flowchart TB
    IN["myPersona + targetPersona<br/>둘 다 필수"] --> A["assembler<br/>두 페르소나 문서 조립"]
    A --> B["started 이벤트 발행"]
    B --> L{"라운드 루프<br/>8라운드 · 발화 16건"}
    L --> C["turn_planner<br/>화자 전환 · 주제 전개<br/>결정적 규칙 + 상태"]
    C --> D["utterance_generator<br/>persona_speaker_agent"]
    D --> E["message_buffer_service<br/>토큰 스트림 → 발화 1건 버퍼링"]
    E --> F["80자 제한 · 안전 검사"]
    F --> G["sse_publisher<br/>message 이벤트 1건"]
    G --> H["termination_checker<br/>maxRounds 도달 판정"]
    H -- "미도달" --> L
    H -- "도달" --> I["completed 이벤트 · 연결 종료"]

    X["cancellation_service<br/>연결 종료 → LLM 취소 전파"] -.-> D

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class D model
    class A,B,C,E,F,G,H,I,X rule
```

| 단계 | 처리 | 성격 | 비고 |
| --- | --- | --- | --- |
| ① 조립 | 두 페르소나 시스템 프롬프트를 각각 고정 | 결정적 | 라운드 전체에서 재사용 |
| ② 턴 계획 | 화자 전환, 주제 전개 단계 | 결정적 규칙 + 상태 | LangGraph state |
| ③ 발화 생성 | 화자 페르소나로 1발화 | **LLM** `simulation@n` | 라운드당 2회 |
| ④ 버퍼링 | 토큰 → **완성 발화 단위**로 모음 | 결정적 | 반쪽 문장을 내보내지 않음 |
| ⑤ 발행 | `message` 이벤트 1건 | 결정적 | 백엔드가 즉시 RDB 저장 |
| ⑥ 종료 판정 | `maxRounds` 도달 | 결정적 | `completed` 발행 |
| ⑦ 취소 전파 | 연결 종료 → 진행 중 LLM 요청 취소 | 결정적 | **사용자가 취소했는데 GPU가 계속 도는 것을 막음** |

- 발화 단위로 끊어 **완성된 것부터 내보내고 저장**
- 중간에 끊겨도 그때까지의 대화가 남고 세션은 `CANCELED`로 마감

> 서류상 `maxRounds`는 최대 10 -?

### 5-3) 구현 · 의사코드 · 병목

- 사용 도구 : 발화 단위 버퍼(`BufferedEmitter`) · 취소 스코프 · 턴 플래너 · 안전 검사 

```python
# src/features/conversation/simulation/services/run_service.py
async def run_simulation(req: SimulationRequest, session_id: int) -> AsyncIterator[ServerSentEvent]:
    state = SimulationState(me=req.my_persona, partner=req.target_persona, max_rounds=req.max_rounds)
    yield sse("started", SimulationStartedEvent(session_id=session_id, started_at=now()))

    async with cancel_scope() as scope:                 # 연결 종료 → LLM 요청까지 취소 전파
        for round_no in range(1, state.max_rounds + 1):
            for speaker in ("MY_PERSONA", "TARGET_PERSONA"):
                plan = turn_planner.next(state, speaker)          # 결정적 — 화자 · 주제 전개

                buf = BufferedEmitter(max_chars=80)               # 토큰 → 발화 1건
                async for token in model.stream(
                    prompt_id="simulation@3",
                    variables=plan.as_variables(),
                    max_tokens=160,
                ):
                    if scope.cancelled:
                        return                                     # 완성된 발화까지만 저장됨
                    buf.push(token)

                text = safety_guard(buf.flush())                   # 결정적 후처리
                state.append(speaker, text)
                yield sse("message", SimulationMessageEvent(
                    session_id=session_id,
                    message=SimulationMessage(
                        sequence_no=state.sequence_no, speaker=speaker, text=text,
                    ),
                ))

            if termination_checker.should_stop(state, round_no):   # 결정적
                break

    yield sse("completed", SimulationCompletedEvent(
        session_id=session_id, message_count=state.sequence_no, finished_at=now(),
    ))
```

---

## 6. 리포트 파이프라인군 

> 한 번 생성했던 문장을 재생성하지 않는 것을 목표로 함
### 6-1) 시뮬레이션 리포트 

`POST /ai/api/v1/simulation-sessions/{sessionId}/reports` · 동기

```mermaid
flowchart LR
    IN["대화 전문 · reportId"] --> A["정본 확인<br/>세션당 1행 · 없을 때만 생성<br/>single-flight"]
    A --> B["transcript 조립<br/>발화 순서 · 화자 라벨"]
    B --> C["simulation_report_agent<br/>점수 · 4축 등급 · 요약"]
    C --> D["score_normalizer<br/>0~100 Decimal"]
    D --> E["grade_validator<br/>A~D 1자 · 4개 축 필수"]
    E --> OUT["overallScore · 등급 4종<br/>summary · detailResult"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class C model
    class A,B,D,E rule
```

| 단계 | 처리 | 성격 | 비고 |
| --- | --- | --- | --- |
| ① 정본 가드 | `ai_simulation_report`는 세션당 1행(1:1). `session_id` 기준 single-flight | 결정적 | 동시 POST를 한 번만 문장화 |
| ② 조립 | 화자 라벨 부착, 발화 순서 고정 | 결정적 | — |
| ③ 채점·요약 | 종합 점수 + 대화 호흡·질문 주고받기·호감 표현·주도권 균형 | **LLM** `sim-report@n` | 구조화 출력 |
| ④ 점수 정규화 | `Decimal(5,2)` · 0~100 클램프 | 결정적 | — |
| ⑤ 등급 검증 | 4개 축 각 `CHAR(1)`, 허용 집합 밖이면 기본 등급으로 대체 | 결정적 | 모델 재호출 없음 |

- 1회 생성, 재조회 O / 재생성 X
### *6-2) 관상 · 사주 궁합 리포트*

`POST /ai/api/v1/face-compatibility-reports` · 동기
`POST /ai/api/v1/saju-compatibility-reports` · 동기

```mermaid
flowchart LR
    BE["백엔드<br/>오행 5x5 표 조회 · 점수 산출"] --> IN["score + detailReport<br/>양쪽 summary"]
    IN --> A["정본 가드<br/>결과 ID 쌍 조회<br/>single-flight"]
    A --> B["입력 조립<br/>시점 고정 · 나/상대"]
    B --> C["compat_report_agent<br/>3문단 문장화"]
    C --> D["paragraph_validator<br/>3문단 강제 · 500~1000자"]
    D --> OUT["report[3]"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class C model
    class BE,A,B,D rule
```

| 단계 | 처리 | 성격 | 담당 |
| --- | --- | --- | --- |
| ⓪ **채점** | 오행 5×5 표 조회 → `score` 산출 | 결정적 | **백엔드** (AI 서버에서 이관됨) |
| ① 정본 가드 | 두 결과 ID 쌍으로 기존 행 조회 · single-flight | 결정적 | AI |
| ② 조립 | "당신/상대" 시점 고정 — `(A→B)`와 `(B→A)`는 다른 문장 | 결정적 | AI |
| ③ 문장화 | 오행 근거 · 성향 · 주의점 3문단 | **LLM** `compat-report@n` | AI |
| ④ 문단 검증 | 3문단 정확히, 500~1000자 | 결정적 | AI |

- 정본: `face_compatibility` · `saju_compatibility` 
- 동시 POST는 애플리케이션 single-flight로 한 번만 통과
- 3문단은 `detail_report`(관상) · `detail_result`(사주) JSON에 점수와 함께 저장

### 6-3) 구현 · 의사코드

- 사용 도구 : 정본 가드(기존 행 조회 · single-flight) · 점수 정규화 · 등급 검증기 · 문단 검증기

```python
# src/features/*/postprocessors/paragraph_validator.py
def finalize_report(draft: CompatReportDraft) -> list[str]:
    paras = [p.strip() for p in draft.report if p.strip()]

    if len(paras) > 3:                       # 초과분은 마지막 문단에 병합
        paras = paras[:2] + [" ".join(paras[2:])]
    while len(paras) < 3:                    # 부족분은 규칙 문구로 채움 — 모델을 다시 부르지 않음
        paras.append(FALLBACK_PARAGRAPH[len(paras)])

    total = sum(len(p) for p in paras)
    if total > MAX_CHARS:                    # 500~1000자
        paras = [truncate_sentence_safe(p, MAX_CHARS // 3) for p in paras]
    return paras
```

---

## 7. 대화 정리 위임 파이프라인 

### 7-1) 대화 정리 위임

`POST .../exit-delegations/{delegationId}/drafts` → `POST .../messages` · 동기 2회(유저 확인 분기)

```mermaid
flowchart TB
    subgraph D1["1단 · 초안 생성"]
        direction LR
        A1["chat_history_filter<br/>TEXT만 · 삭제 제외<br/>1000자 제한"] --> A2["pii_masker"]
        A2 --> A3["exit_draft_agent<br/>톤별 초안 3건"]
        A3 --> A4["draft_diversity_service<br/>3건이 서로 다른 톤인지 검증"]
    end

    A4 --> H["사용자 선택<br/>미리보기 → 정리 시작"]

    subgraph D2["2단 · 발신 문장"]
        direction LR
        B1["selectedDraft + 대화 이력"] --> B2["exit_message_agent<br/>실제 발신 문장 1건"]
        B2 --> B3["safety_guard_service<br/>비난 · 인신공격 차단"]
        B3 --> B4["end_recommendation_service<br/>recommendChatEnd · endReason 30자"]
    end

    H --> D2
    D2 --> OUT["message · recommendChatEnd"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class A3,B2 model
    class A1,A2,A4,B1,B3,B4,H rule
```

| 단계 | 처리 | 성격 | 비고 |
| --- | --- | --- | --- |
| ① 이력 필터 | `TEXT`만, 삭제 메시지 제외, 1000자 제한 | 결정적 | 이미지 메시지는 근거로 쓰지 않음 |
| ② 마스킹 | 실명·연락처 | 결정적 | — |
| ③ 초안 3건 | 마무리 톤별 | **LLM** `exit-draft@n` | 1회 호출 · 3건 동시 생성 |
| ④ 다양성 검증 | 3건이 실질적으로 다른지 | 결정적 | 유사도 임계 초과 시 1회 재생성 |
| ⑤ **사용자 선택** | 미리보기 → 정리 시작 | 사람 | 초안은 저장하지 않음 |
| ⑥ 발신 문장 | 선택 초안 + 이력 기반 최종 1건 | **LLM** `exit-message@n` | — |
| ⑦ 안전 검사 | 비난·인신공격·협박 표현 차단 | 결정적 + 규칙 | **실제로 상대에게 발신되는 문장** |
| ⑧ 종료 권고 | `recommendChatEnd`, `endReason` 30자 | 결정적 | **`Match.end_reason`을 자동 변경하지 않음** |

---

### 7-2) 구현 · 병목

- 사용 도구 — 이력 필터(TEXT·삭제 제외·1000자) · PII 마스킹 · 유사도 기반 다양성 검사 · 종료 권고 규칙

| 병목 · 위험 | 발생 단계 | 대응 |
| --- | --- | --- |
| 되돌릴 수 없는 발신 | ⑥⑦ | 초안과 발신을 **다른 요청으로 분리**. 사이에 사용자 확인이 들어감 |
| 초안 3건이 사실상 같음 | ④ | 유사도 임계 초과 시 **1회만** 재생성. 무한 재시도 없음 |
| 안전 위반 문장 | ⑦ | 비난·인신공격·협박 표현을 결정적 규칙으로 차단 |
| 상태 오염 | ⑧ | `recommendChatEnd`는 권고일 뿐 **`Match.end_reason`을 자동 변경하지 않음** |


---

## 8. 전체 — 모델·도구·프레임워크

### 8-1) 오케스트레이션 프레임워크

| 후보 | 적용 대상 | 선택 여부 | 이유 |
| --- | --- | --- | --- |
| **LangGraph** | P2, P3, P7, P8, P10 — 상태·분기·루프가 있는 5종 | **채택** | 되묻기 분기, 라운드 루프, Job 단계별 진행률이 전부 **상태 전이**다. 노드 단위로 재시도·취소를 걸 수 있고, 노드 하나가 곧 진행률 1구간이 된다 |
| **LangChain (LCEL · structured output chain)** | P1, P4, P5, P9, P11~P14 — 단일 호출 8종 | **채택** | 프롬프트 렌더 → 호출 → JSON Schema 파싱까지가 전부. 그래프로 감쌀 이유가 없다 |
| **LangSmith** | 전 파이프라인 | **채택** | 단계별 소요 시간·토큰이 트레이스에 그대로 남아 병목 판별(step2 §2-1)의 1차 도구가 된다 |
| 직접 배선 (async 함수 조합) | — | 부분 채택 | 결정적 구간(파싱·계측·통계)은 프레임워크에 올리지 않는다. **모델을 안 부르는 코드에 체인 추상화를 씌우면 스택트레이스만 깊어진다** |
| AutoGen · CrewAI 류 멀티에이전트 | P10 후보 | **미채택** | 시뮬레이션은 화자 2명이 교대하는 **고정 루프**다. 에이전트가 런타임에 역할·도구를 스스로 고를 필요가 없고, 자율성이 늘수록 8라운드·80자 제약을 지키기 어려워진다 |
| MCP | 도구 호출 전반 | **미채택** | 우리 코드가 컴파일 타임에 정해진 호출만 수행한다. 도구 발견이 필요 없고 계약 1벌을 더 얹게 된다 (자세한 근거는 `외부_도구_통합_설계.md` §2) |

### 8-2) 모델

| 계층 | 용도 | 후보 | 배치 |
| --- | --- | --- | --- |
| **LLM · API** | 폴백 · 품질 비교 | GLM 4.7 / 5.3 Flash, Qwen3.7 Flash, Gemini 2.5 Flash Lite | 마스킹 페이로드 한정 |
| **LLM · Open** | 자체 서빙 기본 | Qwen 3.5 (4B, 3B), Deepseek V4 Flash, GLM | vLLM · GPU |
| **Vision · 정면 인식** | 랜드마크·자세 추정 | **MediaPipe FaceMesh** (Open) | CPU · `ai-api` 인프로세스 |
| **Vision · 관상 계측** | 정성 계측 | Qwen3-VL 8B Instruct (API) / Qwen-VL-Instruct 8B, Gemma 3 27B (Open) | **자체 서빙 전용 · 상용 API 금지** |


### 8-3) 결정적 도구 - 알고리즘

| 도구 | 대체한 모델 작업 | 사용 파이프라인 | 효과 |
| --- | --- | --- | --- |
| 만세력 간지 테이블 · 절기 계산 | "생년월일로 사주 팔자를 뽑아줘" | P8 | 같은 입력에 **항상 같은 간지** · 수 ms · 비용 0 |
| 오행 분포 집계 | "오행 균형을 계산해줘" | P8, P12·P13 입력 | 재현 가능 · 검증 가능 |
| 오행 5×5 궁합 표 | "두 사람의 궁합 점수를 매겨줘" | P12, P13 (**백엔드**) | 목록 다건 채점을 LLM 없이 처리 |
| 카카오톡 파서 (정규식 · CSV) | "이 대화 파일에서 내 발화만 골라줘" | P4 | 2MB 파일이 입력 토큰이 되지 않음 |
| 빈도 통계 (`Counter`) | "말투 특징을 통계로 알려줘" | P4 | 정성 지표 P2 측정에 그대로 재사용 |
| 층화 샘플링 · 토큰 예산 계산기 | — | P4 | 모델 입력을 **300건으로 상한** |
| MediaPipe FaceMesh 468 랜드마크 | "얼굴이 정면인지 봐줘" | P6, P7 | GPU 도달 요청 수 감소 |
| OpenCV `solvePnP` head pose | "고개가 얼마나 돌아갔어?" | P6 | 15° 임계값을 **수치로** 판정 |
| 라플라시안 분산 · 히스토그램 | "사진이 흐린지 봐줘" | P6 | 재현 가능한 품질 게이트 |
| 기하 계측 (비율 계산) | "얼굴형과 이마 비율을 알려줘" | P7 | 같은 사진 → 같은 계측값 |
| n-gram 최장 공통 부분 비교 | "원문을 외워서 뱉지는 않았지?" | P4 | 정성 지표 P3(원문 미암기) 자동 판정 |
| 문단·등급 검증기 | "형식이 틀렸으니 다시 답해줘" | P3, P11~P14 | **요청 1건이 호출 2~3건으로 증폭되는 것을 차단** |
| 유사도 기반 다양성 검사 | "초안 3개가 서로 다른지 봐줘" | P14 | 재생성 1회 상한 |
| PII 마스킹 정규식 | — | 전 파이프라인 | 상용 API 폴백 시 전송 가능 등급으로 낮춤 |

---

## 9. 기대 효과와 멀티스텝이 불필요한 구간

### 9-1) 멀티스텝 도입으로 얻는 것

| 이점 | 구체적 근거 | 관련 서비스 요구 |
| --- | --- | --- |
| **비용** | 전체 86단계 중 모델 호출 20개(23%). 만세력·파싱·통계·계측·검증이 GPU 밖에서 끝남 | 모든 AI 기능 무료 · 일일 한도로만 제어 |
| **재현성** | 같은 생년월일 → 같은 간지, 같은 사진 → 같은 계측값 | 정성 지표 "재현성", "관상 계측 안정성" |
| **체감 지연** | 발화 단위 SSE, 노드 단위 진행률 | 라운드당 4~8초 · 첫 반응까지의 침묵이 이탈을 만듦 |
| **부분 재시도** | 계측 이상치는 VLM 노드만 재실행 | Job 실패 시 20~40초를 처음부터 다시 쓰지 않음 |
| **개인정보** | 대화 원문·얼굴 계측값이 결정적 단계를 벗어나지 못함 | 원본 미저장 · 상대 발화 즉시 폐기 정책 |
| **테스트** | 결정적 단계는 모델 mock 없이 ms 단위 단위 테스트 | 프롬프트 수정 시 회귀 범위가 해당 `agents/`로 한정 |
| **교체 가능성** | 만세력 라이브러리 교체가 LLM 평가와 무관 | 모듈 경계 = 파이프라인 단계 경계 |
| **호출 상한** | 되묻기 1회, 재시도 1회, 검증 실패는 코드 교정 | 요청 1건이 LLM 호출 2~3건으로 증폭되는 것 차단 |

### 9-2) 멀티스텝을 쓰지 않은 구간과 그 이유

| 구간 | 판단 | 근거 |
| --- | --- | --- |
| **연습 대화 1턴 (P9)** | 모델 호출 1회 고정 | 대화는 TTFT가 품질로 인식된다. 판정·재작성 단계를 넣으면 체감 지연이 두 배가 된다. 검증은 전부 결정적 후처리로 처리 |
| **요약과 특성 추출 (P3 ②③)** | 한 번의 구조화 출력으로 병합 | 같은 문답에서 나오는 두 관점이라 나누면 서로 다른 근거를 참조하게 된다 |
| **궁합 채점** | 파이프라인 자체를 제거 | 5×5 고정 표 조회다. 모델이 필요 없고 백엔드로 이관했다 |
| **리포트 재조회** | 파이프라인 없음 · DB GET | 정본은 DB 행이다. 이 경로에 LLM 구간이 있으면 설계 오류 |
| **RAG · 외부 검색** | v1 미도입 | 실시간 외부 왕복이 끼면 15초 SLA의 p95를 예측할 수 없다. 페르소나는 `persona` 행과 요청 스냅샷만으로 완결된다 |
| **벡터 검색 · 임베딩** | v1 미도입 | 파이프라인 안의 유사도 판정은 전부 요청 1건 안에서 끝나 저장이 필요 없다. 저장형 벡터가 필요한 것은 추천·매칭 정렬뿐이고 그것은 AI 서버 엔드포인트가 아니다 ([[§8-5](https://github.com/100-hours-a-week/KTB4-17th-wiki/wiki/%5BAI%5D-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0#8-5-%EB%B2%A1%ED%84%B0-%EA%B2%80%EC%83%89-pgvector-%EB%8F%84%EC%9E%85-%ED%8C%90%EB%8B%A8)](#8-5-벡터-검색-pgvector-도입-판단)) |
| **음성 (STT · TTS · VAD)** | 해당 없음 | 연습 대화·가상 소개팅 모두 텍스트 기반. v2 이후 음성 도입 시 재검토 |
| **이미지·영상 생성** | 해당 없음 | 15개 엔드포인트 중 이미지를 **생성**하는 기능이 없다. 사진은 업로드된 것을 판정·계측할 뿐 |
| **자율 멀티에이전트** | 미채택 | 시뮬레이션은 화자 2명이 교대하는 고정 루프다. 자율성이 늘수록 8라운드·80자 제약을 지키기 어렵다 |

### 9-3) 서비스 시나리오와의 정합 — 변경이 들어왔을 때

| 변경 요구 | 영향 범위 | 재검증 대상 |
| --- | --- | --- |
| 만세력 라이브러리 교체 | `saju/calculation` 1개 모듈 | 계산 스냅샷 테스트만. LLM 평가 세트 무변경 |
| 관상 문구 톤 변경 | `face-interpret@n` 프롬프트 버전 | 해당 프롬프트 평가 케이스. 계측·전처리 무변경 |
| 정면 판정 임계값 15° → 12° | P6 ⑦ 규칙 표 상수 | 라벨 테스트셋 재측정. 모델 무변경 |
| 카카오톡 내보내기 포맷 변경 | P4 ① 포맷 판별 + 파서 | 파서 단위 테스트. 모델 무변경 |
| 시뮬레이션 8라운드 → 6라운드 | `maxRounds` 파라미터 | 없음 (루프 종료 조건) |
| 궁합 채점 규칙 변경 | **백엔드만** | AI 서버 무변경 |
| VLM 모델 교체 | `model-serving` 설정 | 계측 안정성 지표 재측정. 파이프라인 코드 무변경 |

**모든 행에서 "모델을 바꿔도 계산이 안 흔들리고, 계산을 바꿔도 모델 평가를 다시 안 돌린다"가 성립합니다.** 이것이 이 서비스에서 멀티스텝 구조를 채택한 실질적인 이유입니다.