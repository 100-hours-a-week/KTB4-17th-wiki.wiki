# Namespace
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
			└── Auth API Service
			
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


