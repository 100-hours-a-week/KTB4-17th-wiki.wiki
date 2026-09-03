<!-- obsidian --><h1 data-heading="[AI] 추론 성능 최적화">[AI] 추론 성능 최적화</h1>
<p>최초 작성일 : 2026년 9월 3일<br>
작성자 : [-]</p>
<hr>
<h2 data-heading="목차">목차</h2>
<hr>
<blockquote>
<p><strong>목표</strong></p>
<ol>
<li>사용자가 기다릴 수 있는 만큼의 Latency</li>
<li>조금은 느리지만 정확도를 가져가기</li>
<li>사용자가 자신의 페르소나가 잘 반영되었다 라고 느끼는 것 우선시</li>
</ol>
</blockquote>
<h2 data-heading="1. 서비스 흐름에서의 AI와 최적화 대상">1. 서비스 흐름에서의 AI와 최적화 대상</h2>
<h3 data-heading="1.1 AI로 운영되는 영역 및 발생 가능한 문제">1.1 AI로 운영되는 영역 및 발생 가능한 문제</h3>
<p>본 서비스에서 모델 추론이 발생하는 영역은 크게 <strong>페르소나 에이전트(LLM)</strong> 와 <strong>비전 모델(VLM · 로컬 CV)</strong> 2가지입니다.</p>

구분 | 기능군 | 대표 엔드포인트 | 모델 성격
-- | -- | -- | --
페르소나 에이전트 | 페르소나 생성·학습 | /persona/values, /persona/traits/extract, /persona/style/extract, /onboarding/summary, /chats/{roomId}/exit-delegation/drafts | [-]
페르소나 에이전트 | 페르소나 대화 | /onboarding/answers, /simulation, /practice/sessions/{sessionId}/messages, /chats/{roomId}/exit-delegation/messages | [-]
페르소나 에이전트 | 리포트 생성 | /simulation/{sessionId}/report, /face/compatibility/report, /saju/compatibility/report | [-]
페르소나 에이전트 | 풀이·분석 | /face/analyses ②③, /face/analyses/{analysisId}/reinterpret, /saju/readings 해설부 | [-]
비전 모델 | 얼굴 인식 | /photos/verify | [-]
비전 모델 | 관상 계측 | /face/analyses ① | [-]
모델 미사용 | 궁합 채점 · 만세력 | /face/compatibility, /saju/compatibility, /saju/readings 계산부 | 모델 미사용 (200ms · 비용 0)

