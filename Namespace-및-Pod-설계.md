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



