# 프로젝트 이름 Cloud Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Cloud Repository](여기에_클라우드_레포_URL_삽입)

<br />

## 목차
> - [초기 서비스 규모 정의](#초기 서비스 규모 정의)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)


<br />

## 1. 초기 서비스 규모 정의
- 예상 사용자 수
- 예상 Peak Traffic
- 배포 빈도
- 서버 구성요소
- 장애 허용 수준
- 예상 인프라 비용



### 1-1. 예상 사용자수 


- 글램의 DAU user 1% 벤치마킹  : 87000명/100 = 870명
- mau : 870명, DAU : 870명
- 1인당 일평균 앱 실행 횟수 : 6.08회
- 1인당 하루 사용시간 8~12분
- 1일 평균 RPS =  DAU *1인당 평균 접속수 * api요청 총 횟수 / 86400 = 870*6.08*50/86400=3.06 
 
<br>
[시장조사]
사용 연령대 : 25-44세가 데이팅 앱의 83~95%임. 
대부분은 직장인이기 때문에 피크 타임 평일 9-6시 제외. 
<img width="1450" height="970" alt="image" src="https://github.com/user-attachments/assets/4c0cc451-b63c-4662-a6d4-8515359c0bf4" />
<br>
<br>
** 틴더 ** 
25년 8월 사용자수 사용자수 105115명
2024년 기준 공식 틴더 블로그 기준 오후 9~10시피크 타임. 발렌타인 데이 직전 매칭수 10프로 증가. 좋아요 3천만건 증가→ 전체 17%증가 .
25년 8월 기준 일 평균 사용시간  12분 ~13.5분 사용
<img width="1672" height="980" alt="image" src="https://github.com/user-attachments/assets/0a42b265-a35b-48d0-9119-8ff5de1c0d44" />

<br>
<br>

** 글램 **  
22년도 DAU 글램 : 8만 6849명
25년 8월  사용자수 77482명
인당 사용 월 평균 시간 2시간 20분~40분
25년 8월 기준 일 평균 사용 시간  : 8.9~12.55분
<img width="1650" height="1002" alt="image" src="https://github.com/user-attachments/assets/a6901eba-aff2-44c5-8bee-b73630810750" />
<img width="1662" height="970" alt="image" src="https://github.com/user-attachments/assets/25384473-093b-4b0e-8272-cefc65660a9b" />

- 스타트업 초기 아는 선후배 500명에게 연락해 사용자 확보
- ** 큐피스트(글램 회사) ** 1인당 일평균 앱 실행 횟수 : 6.08회 (여성 하루 평균 6.33회, 남성 5.84회 접속)



출처: 
- https://www.mobileindex.com/product-info?pkg=com.tinder&route=app-detail%2Fusage-info%2Fusage-analysis&
- https://www.cupist.com/199f4819-4caa-801c-80e5-e2f8f912ea06
- https://www.epnc.co.kr/news/articleView.html?idxno=220107


---
### 2.예상 Peak Traffic 

- peak time의 20~22시 사용자 45%가 동시 접속기준 
- 피크 계수 = 피크 시간대 사용자 동시 접속율 * 24시간/1인당 하루 사용시간= 0.45 * 24/2=5.4 
- 피크 RPS = 평균 RPS * 피크 계수 =3.06 * 5.4


** kleo라는 데이팅 어플 공식 블로그 **
피크 오후 8~10시 (일일 이용자 45%)
1월 2주 동안 활성 사용자수 150%증가

** 2024년 기준 공식 틴더 블로그 ** 
오후 9~10시피크 타임. 발렌타인 데이 직전 매칭수 10프로 증가. 좋아요 3천만건 증가→ 전체 17%증가.


출처: 
- https://kleo.dating/blog/best-time-to-swipe-on-dating-apps-breakdown-by-day-and-hour
- https://in.tinderpressroom.com/2024-02-08-Tinder-Reveals-That-Romance-is-Far-From-Dead

<br />
---
### 1-2 배포빈도  

** DORA ** 

- 배포 빈도
    - 정기 배포: 총 3회 (v1,v2,v3)
    - MCP개발 기간 중 배포  :
        - v1기준  총  14주 동안 총 11회 진행.
            - 카카오 로그인, 온보딩 -대화 업로드  : ai기능 통합전 배포 1회차
            - 온보딩 -AI정면 인식 통합후 - 배포 2회차
            - 메인 화면 구현 완료후 - 배포 3회차
            - 좋아요 구현 완료 후 - 배포 4회차
            - 채팅 목록 완료 - 배포 5회차
            - 사람-사람과 채팅 구현에서 사진 보내기 전구현후 -배포 6회차
            - 사람-사람과 채팅 구현에서 재전송, 알림 기능 완료, 더보기 기능 완료 후 -배포 7회차
            - ai와 ai대화 리포트 완료후 -배포 8회차
            - 연습 대화 구현 완료 후 - 배포 9회차
            - 마이페이지 목록 구현 완료후 - 배포 10회차
            - 마이페이지 알림 기능 구현 완료 수 배포 11회차
    
- 리드 타임 = 커밋에서 배포까지 걸리는 시간
    - 목표 : 1시간이내

- 평균 복구 시간 = 서비스 중단이 발생할 떄 팀이 서비스를 복원하는데 걸리는 평균 시간.
    - 목표 : 1시간 이내

- 변경 실패율 = 가동 중지 시간, 서비스 저하, 롤백 상황
    - 목표 15%안쪽 목표



<br />



<br />




<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />


