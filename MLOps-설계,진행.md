
## 1. MLOps 설계

## 현재 진행하는 학습 내용

1. 상대방의 채팅에 대해서 모델이 다음 답변을 예측할때 페르소나를 입힌 답변을 생성하는 모델을 학습

2. 사용자의 답변에 대한 분석을 하는 모델에서 정확성을 학습


## GPU서버,serverless비교 


## 모니터링 도구 

1. Langfuse

- 작업이 어떤 모델로 처리되는지  확인 할 수 있음.  모델에 들어간 입출력을 볼 수 있음.
- 추론 서버가 실패하면 api호출로 처리됨 (GPU추론 서버 통하는 건 kanana)

<img width="2364" height="1796" alt="image" src="https://github.com/user-attachments/assets/efd7d9e5-7644-4119-85a8-17fbc27853f1" />
<img width="2364" height="1796" alt="image" src="https://github.com/user-attachments/assets/28b27da0-3bfa-4d21-baf3-0aa8bca2f4d6" />


2. DCGM : GPU의 상태를 확인할 수 있음.

- 직접 GPU있는 인스턴스에 추가 한후 Prometheus 수집항목에 추가함.
<img width="1736" height="962" alt="image" src="https://github.com/user-attachments/assets/7444ce52-5ef2-4ef9-85e7-9d3450daa4b0" />

3. vLLM/ metrics :   추론 서버의 처리 상태와 성능을 확인하는 지표 제공 

- 처리 중인 요청수, 대기 요청수, 응답 시간, 토큰 처리량 볼수 있음.
- dev의  Prometheus에 15초 마다 GPU서버 접근해서 확인하도록 설정함.

<img width="1768" height="1238" alt="image" src="https://github.com/user-attachments/assets/3ef34685-0859-4fa1-962c-73d8081edc7c" />




## 2. MLOPs 서빙
<img width="740" height="435" alt="스크린샷 2026-10-21 오후 1 09 57" src="https://github.com/user-attachments/assets/7cbaa60c-e0cf-441c-8c3a-a8d659ad9007" />



## 3.



