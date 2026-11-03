
## 1. MLOps 설계

## 현재 진행하는 학습 내용

1. 연습대화  : 상대방의 말투를 학습해 실제 대화처럼 느껴지게 만드는 것이 목표. 
- 데이터 : 온보딩 과정에서 제공받은 답변 
- 사용  : 연습 대화시 상대방의 말투를 조금더 잘 반영함.
- 

- 학습 실행
- 모델 어댑터 저장
- 토크나이저 저장
- 데이터 정보와 학습 설정 저장
- RunPod 저장소 업로드와 완료 표시


2. 문장 생성 -시뮬레이션, 연습대화시 문장을 자연스럽게 생성하는 작업.

## GPU서버,serverless비교 

Bedrock Custom Model Import
- 활성 시간 5분 : 0.28 
- 5분간 호출 없으면 GPU 0대로 줄임.
 예상)
연습대화 페르소나에서는 온보딩 과정에서만 GPU를 사용함. (신규 고객이 들어올 때만  GPU사용하면 됨)
따라서 하루에 1~3시간 이내로 예상함. 3시간 기준으로 하루 10달러 비용발생 

GPU를 VM으로 사용하는 경우 가장 낮은 사양인 g4dn.xlarge를 기준으로 0.65


## 모니터링 도구 

1. Langfuse

- 작업이 어떤 모델로 처리되는지  확인 할 수 있음.  모델에 들어간 입출력을 볼 수 있음.
- 추론 서버가 실패하면 api호출로 처리됨 (GPU추론 서버 통하는 건 kanana)
<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/2fb76cf0-948c-41a4-a1ad-cb516d94aa8f" />



2. DCGM : GPU의 상태를 확인할 수 있음.

- 직접 GPU있는 인스턴스에 추가 한후 Prometheus 수집항목에 추가함.
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/7444ce52-5ef2-4ef9-85e7-9d3450daa4b0" />

3. vLLM/ metrics :   추론 서버의 처리 상태와 성능을 확인하는 지표 제공 

- 처리 중인 요청수, 대기 요청수, 응답 시간, 토큰 처리량 볼수 있음.
- dev의  Prometheus에 15초 마다 GPU서버 접근해서 확인하도록 설정함.

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/3ef34685-0859-4fa1-962c-73d8081edc7c" />




## 2. MLOPs 서빙 계획
<img width="740" height="435" alt="스크린샷 2026-10-21 오후 1 09 57" src="https://github.com/user-attachments/assets/7cbaa60c-e0cf-441c-8c3a-a8d659ad9007" />


### GPU비교 

- Bedrock Custom Model Import : 
- SageMaker 비동기 추론


### 추론 서버에 GPU가 필요한 이유 


## 3.MLOps 진행 

### 3-1 학습 서빙 

학습용 pod → runpod의 S3 →  aws S3 → 추론 서버 서빙 

- 학습 완료후 → 완료 태그 생성 되서  runpod s3 저장  : 학습 코드상 저장되서 기록됨.
- aws 서버(festapi) 에서 10분마다 runpod에 변경사항 있는지 조회함: festapi 서버  timer
- 변경사항 있으면 aws s3로 가져옴  : festapi서버가 복사해옴
- GPU 추론 서버에 모델 변경함 : CD에서 수행. (현재는 수동)




!! GPU쪽으로 좀더 알아보기 
