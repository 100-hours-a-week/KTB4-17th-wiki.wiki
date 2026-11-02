# Namespace


### [namespace와 pod 분리 우선순위]

1. **장애 범위** : 특정 기능이 죽었을 때 영향이 크거나 다른 기능이 동작에 영향이 가면 안되는 경우 분리한다.
2. **확장 방식** : 트래픽 패턴, 통신 방식, 동기/비동기에 따라서 스케일링 단위가 다르면 분리한다. 
3. **배포주기**  : 중요 기능중 다른 서비스와 배포하는 주기가 다르면 분리한다.



#### [장애 범위]
:서비스마다 장애가 났을 때 멈추는 기능의 범위가 다른데 인증 같은 경우는 장애가 나면 로그인과 토큰 검증이 막혀 사실상 전체 서비스가 멈추기 때문에 다른 서비스 장애에 휘말리지 않도록 단독으로 두어야한다. 채팅, 좋아요, 마이페이지는 서로 별도의 기능이기 때문에 한 기능에 장애가 나도 나머지는 정상 동작하도록 장애를 분리한다.
```
- 인증   
- 유저(마이페이지)
- 온보딩
- 채팅 
- 추천(홈,좋아요,목록) 
```
#### [확장 방식]
: 각각 부하 방식이 달라 쓰는 자원이 다르다. 웹소켓 같은 경우는 연결이 계속 자원을 차지하기 때문에 pod가 연결할 수 있는 동시 연결수를 기준으로 방식으로 확장해야하나 polling은 일은 작은데 요청량이 많아 실제 처리 중인 작업을 고려하는 방식으로 확장해야함
```
- 일반 채팅 (websocket 통신)
- AI 연습대화 (동기 작업)
- AI 시뮬레이션(비동기 작업)
- AI 대화정리 (polling방식)
```
#### [배포주기]
: 페르소나는 VLLM모델 학습을 시키고 얼굴 인식은 opencv를 사용하기 때문에 서로 배포하는 주기가 달라 분리한다.
```
- AI 얼굴 정면 인식
- AI 페르소나 생성

```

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
#### [네이밍 규칙]

**name: user-api**
이름만 보고 어떤 서비스의 어떤 Pod인지 알 수 있고 kubectl 조회나 로그 검색에서 바로 구분된다.

**version: v1.2.1**
 장애가 났을 때 어느 배포에서 생긴 문제인지 추적하고 롤백할 수 있고 배포 주기가 얼마나 되는지 예측할 수 있다.

**team: user**
장애가 나거나 알림이 왔을 때 처리할 담당을 바로 알 수 있다. 

**component: api-server, worker, batch**
api-server은  배포중 일정수 이상의 pod가 필요하고 응답시간과 응답수로 확장하는데 worker는 큐의 길이로 확장한다. 역할에 따라 확장 기준과 배포 정책이 달라 구분한다.

**framework: spring**
Spring과 FastAPI 는  준비되는 시간이 다르고 메모리 사용량이  다르기 때문에 프레임워크별로 리소스를 다르게 설정한다.

**resource: cpu , gpu**
GPU 노드는 비싸고 수가 적기 때문에 GPU가 필요한 AI Pod만 GPU 노드에 배치하고 일반 API Pod가 GPU 노드를 사용하는 것을 막기위한 목적이다.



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



### 부하테스트 

```
[테스트로 사용한 api]
be : GET /api/v1/users/me/profile
ai : GET /ai/api/v2/practice?user_id={userId}&limit=20 
채팅 : GET /api/v1/chat-rooms/{chatRoomId}/messages?size=20
```


대상 | 평균 CPU/최대CPU | 메모리 평균 /최대 | p95 / p99
-- | -- | -- | --
백엔드 | 871.54m/1,558.25m | 711.06MB/712.08m | 842.28ms / 986.41ms
채팅 | 1,261.29 / 1,675.10m | 710.77 / 727.4m | 1,338.32 / 2,335.27ms
AI | 702.06/ 997.43m | 263.56 / 275.18m | 127.92 / 300.81ms





<!-- notionvc: 91dd4000-c97d-49e6-8586-278f33d7b71a -->


