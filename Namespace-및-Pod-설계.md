# Namespace


[namespace 분리 우선순위]

1. 장애 범위 : 특정 기능이 죽었을 때 영향이 크거나 다른 기능이 동작에 영향이 가면 안되는 경우 분리한다.
2. 확장 방식 : 트래픽 패턴, 통신 방식, 동기/비동기에 따라서 스케일링 단위가 다르면 분리한다. 
3. 배포주기  : 중요 기능중 다른 서비스와 배포하는 주기가 다르면 분리한다.



[장애 범위]
- 인증   
- 유저(마이페이지)
- 온보딩
- 채팅 
- 추천(홈,좋아요,목록) 

[확장 방식]
: 각각 부하 방식이 달라 쓰는 자원이 다르다. 웹소켓 같은 경우는 연결이 계속 자원을 차지하기 때문에 pod가 연결할 수 있는 동시 연결수를 기준으로 방식으로 확장해야하나 polling은 일은 작은데 요청량이 많아 실제 처리 중인 작업을 고려하는 방식으로 확장해야함

- 일반 채팅 (websocket 통신)
- AI 연습대화 (동기 작업)
- AI 시뮬레이션(비동기 작업)
- AI 대화정리 (polling방식)

[배포주기]
: 페르소나는 VLLM모델 학습을 시키고 얼굴 인식은 opencv를 사용하기 때문에 서로 배포하는 주기가 달라 분리한다.

- AI 얼굴 정면 인식
- AI 페르소나 생성

```
User Namespace
			│
			├── User API Service
			├── Onboarding API Service
			├── Onboarding Persona AI Service
			└── Onboarding Face Certify AI Service
			
Chat Namespace
			│
			├── Chat API Service
			├── Chat Socket Service
			├── Chat AI Practice Service
			├── Chat AI Simulation Service
			└── Chat AI CleanUp Service
			
Recommend Namespace
			│
			├── Recommend API Service (홈, 좋아요, 추천 목록 조회 등)
			└── Recommend Batch Job

Auth Namespace
			│
			└── Auth API Service(인증)
			
LLM Namespace
			│
			└── vLLM Model

---
1. 알림 관련 워크로드 결정 필요
2. metric, monitoring 이나 util 쪽 namespace는 추후 결정
3. resourceQuata, LimitRange도 추후 결정
```
# Pod
### 1. Pod 종류 선정
```
User Namespace
			│
			├── User API Service - Deployment
			├── Onboarding API Service - Deployment
			├── Onboarding Persona AI Service - Deployment
			├── Image Worker Service - Deployment
			└── Onboarding Face Certify AI Service - Deployment
			
Chat Namespace
			│
			├── Chat API Service - Deployment
			├── Chat Socket Service - Deployment
			├── Chat AI Practice Service - Deployment
			├── Chat AI Simulation Service - Deployment
			└── Chat AI CleanUp Service - Deployment
			
Recommend Namespace
			│
			├── Recommend API Service (홈, 좋아요, 추천 목록 조회 등) - Deployment
			└── Recommend Batch Job - CronJob

Auth Namespace
			│
			└── Auth API Service - Deployment
			
LLM Namespace
			│
			└── vLLM Model - Deployment
```
### 2. Pod Labeling 설정
```Labeling 종류```
```
name: user-api
version: v1.2.1
team: user
component: api-server
framework: spring
resource : cpu,gpu
```
### 3. Request/Limit & Qos Class

Pod | Request | Limit | Qos Class
-- | -- | -- | --
User API Service Pod | 1cpu, 2mem | 2cpu, 4mem | Burstable
Onboarding API Service Pod | 1cpu, 2mem | 2cpu, 4mem | Burstable
Onboarding Persona AI Service | 0.5cpu, 1mem | 1cpu, 2mem | Burstable
Onboarding Face Certify AI Service | 2cpu, 4mem | 2cpu, 4mem | Guaranteed
Chat API Service | 1cpu, 2mem | 2cpu, 4mem | Burstable
Chat Socket Service | 1cpu, 2mem | 2cpu, 4mem | Burstable
Chat AI Practice Service | 0.5cpu, 1mem | 1cpu, 2mem | Burstable
Chat AI Simulation Service | 0.5cpu, 1mem | 1cpu, 2mem | Burstable
Chat AI CleanUp Service | 0.5cpu, 1mem | 1cpu, 2mem | Burstable
Recommend API Service | 1cpu, 2mem | 2cpu, 4mem | Burstable
Recommend Batch Job |   |   |  
Auth API Service | 1cpu, 2mem | 2cpu, 4mem | Burstable
vLLM Model | 12cpu, 31mem | 12cpu, 31mem | Guaranteed


<!-- notionvc: 91dd4000-c97d-49e6-8586-278f33d7b71a -->


