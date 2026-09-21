## 1-1. V2 예상 MAU 및 DAU

> “글램”을 벤치마킹하여 160배 성장률을 기준으로 선정.<sup>[1]</sup>

<table>
  <thead>
    <tr>
      <th></th>
      <th>V1</th>
      <th>V2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>DAU</th>
      <td>1,775명</td>
      <td>280,000명</td>
    </tr>
    <tr>
      <th>MAU</th>
      <td>2,795명</td>
      <td>420,000명</td>
    </tr>
  </tbody>
</table>

## 1-2. V2 예상 RPS 및 동시 접속자

`RPS 계산`: DAU × 1일 세션 수 × 세션당 요청 수 ÷ 86,400

`동시 접속자 계산`: DAU × 1일 세션 수 × 평균 세션 시간 ÷ 86,400

<table>
  <thead>
    <tr>
      <th></th>
      <th>RPS</th>
      <th>동시 접속자</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>평균</th>
      <td>272</td>
      <td>2,333</td>
    </tr>
    <tr>
      <th>피크</th>
      <td>1,470</td>
      <td>12,598</td>
    </tr>
  </tbody>
</table>

## 1-3. 사용자 행동과 기능별 사용량

### 1-3-1. 사용자 행동 모델

```text
사용자 활동 시작
      │
      ├─ 전체 프로필 조회 2회
      │  └─ 회당 10명, 총 20명 확인
      │
      ├─ 상세 프로필 조회 4회
      │
      ├─ 좋아요 등록 6회
      │  └─ 프로필 확인 인원의 30%
      │
      ├─ 세션 연결 요청 4회
      │
      └─ 채팅 메시지
```

### 1-3-2. REST API 요청량

<table>
  <thead>
    <tr>
      <th>기능</th>
      <th>사용자 1인당 사용량</th>
      <th>평균 처리량</th>
      <th>피크 처리량</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>전체 프로필 조회 API</th>
      <td>2회/일</td>
      <td>38 RPS</td>
      <td>205 RPS</td>
    </tr>
    <tr>
      <th>상세 프로필 조회 API</th>
      <td>4회/일</td>
      <td>77 RPS</td>
      <td>415 RPS</td>
    </tr>
    <tr>
      <th>좋아요 등록 API</th>
      <td>6회/일</td>
      <td>116 RPS</td>
      <td>626 RPS</td>
    </tr>
    <tr>
      <th>매칭 및 채팅방 생성 API</th>
      <td>15.6회/월</td>
      <td>38 RPS</td>
      <td>205 RPS</td>
    </tr>
    <tr>
      <th>세션 연결 요청</th>
      <td>4회/일</td>
      <td>77 req/s</td>
      <td>420 req/s</td>
    </tr>
    <tr>
      <th>채팅 메시지</th>
      <td>월 6,552만 건</td>
      <td>25.3 msg/s</td>
      <td>136.5 msg/s</td>
    </tr>
  </tbody>
</table>

### 1-3-3. 채팅 요청량

> 사용자 한 명은 하나의 채팅방에서 평균 9건의 텍스트 메시지와 1건의 이미지 메시지를 전송한다고 가정한다.<sup>[2]</sup>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>계산식</th>
      <th>월간 예상량</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>채팅방 생성 수</th>
      <td>매칭 수와 동일</td>
      <td>3,276,000개</td>
    </tr>
    <tr>
      <th>텍스트 메시지 수</th>
      <td>3,276,000 × 9건</td>
      <td>29,484,000건</td>
    </tr>
    <tr>
      <th>이미지 메시지 수</th>
      <td>3,276,000 × 1건</td>
      <td>3,276,000건</td>
    </tr>
    <tr>
      <th>전체 메시지 수</th>
      <td>텍스트 + 이미지</td>
      <td>32,760,000건</td>
    </tr>
    <tr>
      <th>텍스트 본문 저장량</th>
      <td>29,484,000 × 10자 × 3B</td>
      <td>약 884.52MB</td>
    </tr>
    <tr>
      <th>이미지 저장량</th>
      <td>3,276,000 × 2MB</td>
      <td>약 6,552GB</td>
    </tr>
    <tr>
      <th>이미지 저장량 환산</th>
      <td>6,552GB ÷ 1,000</td>
      <td>약 6.5TB</td>
    </tr>
  </tbody>
</table>

### 1-3-4. AI 기능별 요청량

> AI 기능별 일일 이용 횟수 제한을 기준으로 처리량을 산정하였다.

#### 중앙값

<table>
  <thead>
    <tr>
      <th>기능</th>
      <th>사용자 1인당 사용량</th>
      <th>평균 처리량</th>
      <th>피크 처리량</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>AI 연습 대화</th>
      <td>20회</td>
      <td>64 RPS</td>
      <td>350 RPS</td>
    </tr>
    <tr>
      <th>AI 시뮬레이션</th>
      <td>3회</td>
      <td>9 RPS</td>
      <td>52 RPS</td>
    </tr>
  </tbody>
</table>

#### 최악

<table>
  <thead>
    <tr>
      <th>기능</th>
      <th>사용자 1인당 사용량</th>
      <th>평균 처리량</th>
      <th>피크 처리량</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>AI 연습 대화</th>
      <td>30회</td>
      <td>97 RPS</td>
      <td>525 RPS</td>
    </tr>
    <tr>
      <th>AI 시뮬레이션</th>
      <td>5회</td>
      <td>16 RPS</td>
      <td>87.5 RPS</td>
    </tr>
  </tbody>
</table>

**참고 자료**

<sup>[1]</sup> 글램 성장률 관련 참고 자료  
<sup>[2]</sup> *Dating Apps and Data* 분석 자료: https://arxiv.org/pdf/1607.03320
