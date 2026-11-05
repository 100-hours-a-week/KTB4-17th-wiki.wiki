

## 1. 현재 진행하는 모델 

1. 연습대화  
- 목적: 상대방의 성향과 말투를 학습해 실제 대화처럼 느껴지게 만드는 것이 목표.  
- 데이터 : 온보딩 과정에서 제공받은 답변에서 추출된 내용을 RAG를 붙임 
- 추론 서버 사용  : 연습 대화랑 시뮬레이션에서 상대방의 말투를 조금더 잘 반영하는데 사용됨. 


<br>
2. 문장 생성 
- 목적: 시뮬레이션, 연습대화시 문장을 자연스럽게 생성하는 작업.
- 데이터:  사용자의 추출된 페르소나 지표를 기반
- 추론서버:  모델이 사용자와 유사한 답변을 생성하는것이 목표.



## 2. 추론 서버에 GPU가 필요한 이유 

추론서버가 직접 입력을 읽고 결과를 새로 계산해야함. 있는 답을 찾는게 아니라서  모델 내부에서는 많은 계산이 필요함. 
 
현재 사용하는 Kanana 모델(35B)는  35억 개의 숫자로 구성된 모델로  사용자 답변이 들어오면 이 숫자들을 이용해 문장의 의미를 처리하고 어떤 성향 태그를 출력할지 계산함. 
 
CPU가 복잡한 일을 처리하는 작업을 한다면 GPU는 비슷한 계산을 동시에 수행하는 많은 작업을 처리하기 때문에  비슷한 곱셈과 덧셈을 대량으로 반복하는 언어모델과 잘 맞음.



## 3. GPU서버,serverless비교  / GPU 산정 (부하테스트 후 결정)

[비교] 
1. Bedrock Custom Model Import
- 활성 시간 5분 : 0.28 (5분당)
- 5분간 호출 없으면 GPU 0대로 줄임.

2. SageMaker 
- ml.g4dn.xlarge  GPU가 켜진 만큼 과금 : 0.96(시간당)
- 정책 설정해서 조건에 맞으면 축소

3. VM GPU
- G4dn.xlarge  On-Demand: 0.647(시간당)
- EC2에 요청해서 사용함


[산정]

모델 -1 : 
- 모델 저장 : 7.1GB 
- 호출당 사용 토큰량  : 



## 4. 모니터링 도구 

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



---

 


## 5. MLOps 진행 상황 


<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/ac605510-f5f1-4865-979d-f99e07ed98aa" />


### 3-1 학습 서빙 

학습용 pod → runpod의 S3 →  aws S3 → 추론 서버 서빙 

- 학습 완료후 → 완료 태그 생성 되서  runpod s3 저장  : 학습 코드상 저장되서 기록됨.
- aws 서버(festapi) 에서 10분마다 runpod에 변경사항 있는지 조회함: festapi 서버  timer
- 변경사항 있으면 aws s3로 가져옴  : festapi서버가 복사해옴
- GPU 추론 서버에 모델 변경함 : 현재는 수동이기 때문 CD작업이 필요함.









