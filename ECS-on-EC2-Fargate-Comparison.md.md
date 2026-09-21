# ECS on EC2와 Fargate 비교

<details>
<summary><strong>1차: ECS on EC2 설계</strong></summary>

<br>

<h3>용량 공급자 비용 비교 (2 CPU / 4 GiB 기준)</h3>

<table>
  <thead>
    <tr>
      <th></th>
      <th>EC2 (c5a.large)</th>
      <th>ECS 관리형 인스턴스 (c5a.large)</th>
      <th>Fargate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>시간당</td>
      <td>$0.086</td>
      <td>$0.086 + $0.01032</td>
      <td>$0.11356</td>
    </tr>
    <tr>
      <td>한 달</td>
      <td>$61.29</td>
      <td>$69.35</td>
      <td>$81.00</td>
    </tr>
  </tbody>
</table>

<h3>각각의 특징 및 장단점</h3>

<table>
  <thead>
    <tr>
      <th></th>
      <th>EC2</th>
      <th>ECS 관리형 인스턴스</th>
      <th>Fargate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>개요</strong></td>
      <td>EC2 인스턴스를 ECS 클러스터에 등록하여 사용하는 방식</td>
      <td>EC2 인스턴스의 관리 부담을 AWS에 위임하는 관리형 방식</td>
      <td>Task에 필요한 CPU와 Memory만 정의하여 사용하는 서버리스 컴퓨팅 방식</td>
    </tr>
    <tr>
      <td><strong>장점</strong></td>
      <td>
        • 가격이 가장 저렴함<br>
        • 컨테이너 배치 전략을 직접 설정 가능<br>
        • EC2에 직접 접근하여 기존 방식대로 디버깅 가능
      </td>
      <td>
        • OS 보안 업데이트 및 인스턴스 관리 부담 감소
      </td>
      <td>
        • 컴퓨팅 자원을 직접 프로비저닝하거나 관리할 필요 없음<br>
        • Task에 필요한 리소스만 정의하여 사용 가능
      </td>
    </tr>
    <tr>
      <td><strong>단점</strong></td>
      <td>
        • OS 보안 업데이트 직접 관리<br>
        • ASG 구성 및 운영 직접 관리
      </td>
      <td>
        • 컨테이너 배치 전략을 직접 지정할 수 없음<br>
        • SSH 접속이 불가능하여 기존 방식의 디버깅이 어려움
      </td>
      <td>
        • 컨테이너 배치 전략을 직접 지정할 수 없음<br>
        • EC2에 SSH로 접속하는 방식의 디버깅 불가
      </td>
    </tr>
  </tbody>
</table>

<h3>부하 테스트 결과</h3>

<h4>1. Backend 서버</h4>

<table>
  <tr>
    <td>
<img width="430" height="300" alt="image" src="https://github.com/user-attachments/assets/69ab774b-8e2d-45d7-9a87-0a9f614c301f" />
</td>
    <td>
<img width="430" height="300" alt="image" src="https://github.com/user-attachments/assets/34fba6e9-8dc1-4053-adc5-bb6cbf0467ac" />
</td>
  </tr>
</table>

<h4>2. WebSocket 서버</h4>

<table>
  <tr>
    <td>
<img width="430" height="300" alt="image" src="https://github.com/user-attachments/assets/b278a90b-0789-41c1-b2e0-8e6b9478b37f" />
</td>
    <td>
<img width="430" height="300" alt="image" src="https://github.com/user-attachments/assets/484a6f9c-b2db-4e5f-be37-d2355ba7677c" />
</td>
  </tr>
</table>

<h4>3. FastAPI 서버</h4>

<table>
  <tr>
    <td><img width="430" height="300" alt="image" src="https://github.com/user-attachments/assets/0f5f8669-9234-4974-a31a-c1ddec473204" /></td>
    <td>
<img width="430" height="300" alt="image" src="https://github.com/user-attachments/assets/e8032266-0bf9-497c-82a0-3c1ef91d54b4" />
</td>
  </tr>
</table>

<hr>

</details>
<h4>2. 설계 검토</h4>

**2-1. 호스트 장애 도메인 공유**

<p>
하나의 EC2에 BE, Socket, AI Task가 함께 배치된다.
</p>

<p>
컨테이너별 자원 제한을 통해 자원 경합은 완화할 수 있지만, EC2 자체에 장애가 발생하면 해당 인스턴스의 <strong>BE, Socket, AI Task가 동시에 중단된다.</strong>
</p>

<p>
즉, 애플리케이션 간 자원은 격리했지만 동일한 호스트 장애 도메인을 공유한다.
</p>

**2-2. 여유 Capacity 부족**

<p>
비용 절감을 위해 평상시 EC2 Capacity를 현재 Task를 수용할 수 있는 수준으로 구성하였다.
</p>

<p>
이 상태에서 EC2 장애가 발생하고 기존 인스턴스에 Task를 재배치할 Capacity가 없다면 다음 과정이 필요하다.
</p>

<p>
<code>EC2 생성 → ECS Cluster 등록 → Image Pull → Task 실행 → Health Check</code>
</p>

<p>
따라서 새로운 Capacity가 확보되기 전까지 일시적으로 처리 용량이 감소한다.
</p>

<p>
이는 ECS on EC2 자체의 한계가 아니라 <strong>여유 Capacity 없이 구성한 현재 설계의 한계</strong>이다.
</p>

<p>
장애 시 Task를 즉시 재배치하기 위해서는 평상시에도 추가 EC2 Capacity를 확보해야 한다.
</p>
<h4>3-2. ECS Fargate 전환</h4>

<p>
Fargate 전환 시 다음 문제를 개선할 수 있다.
</p>

<table>
  <thead>
    <tr>
      <th>기존 문제</th>
      <th>Fargate 전환</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EC2 시스템 자원 점유</td>
      <td>Task에 필요한 CPU/Memory 직접 할당</td>
    </tr>
    <tr>
      <td>EC2 Capacity 부족</td>
      <td>EC2 Capacity 관리 불필요</td>
    </tr>
    <tr>
      <td>호스트 장애 도메인 공유</td>
      <td>Task 단위 격리</td>
    </tr>
    <tr>
      <td>EC2 Capacity 운영 부담</td>
      <td>AWS에 위임</td>
    </tr>
  </tbody>
</table>

<p>
Task의 CPU/Memory, Task 수, Auto Scaling 정책은 Fargate에서도 관리해야 하며 이는 ECS on EC2에서도 동일하다.
</p>

<p>
차이는 <strong>Task를 실행하기 위한 EC2 Capacity 관리 여부</strong>이다.
</p>

<p>
현재 서비스는 기존 대비 약 <strong>160배 이상 성장</strong>했으며 트래픽이 계속 증가하고 있다. 또한 인프라 운영 인원 2명이 DB, 네트워크, 모니터링, 장애 대응을 함께 담당하고 있다.
</p>

<p>
따라서 EC2 Capacity 관리까지 직접 수행하기보다 해당 영역을 AWS에 위임하고 <strong>Task와 서비스 운영에 집중하는 방향</strong>을 선택하였다.
</p>

<hr>

<h3>4. 비용 비교</h3>

<table>
  <thead>
    <tr>
      <th></th>
      <th>EC2 (c5a.large)</th>
      <th>ECS 관리형 인스턴스 (c5a.large)</th>
      <th>Fargate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2 vCPU / 4 GiB 시간당</td>
      <td>$0.086</td>
      <td>$0.09632</td>
      <td>$0.11356</td>
    </tr>
    <tr>
      <td>월 비용</td>
      <td>$61.29</td>
      <td>$69.35</td>
      <td>$81</td>
    </tr>
  </tbody>
</table>

<p>
단위 자원 기준으로는 Fargate가 가장 비싸다.
</p>

<p>
하지만 현재 설계에서 메모리와 여유 Capacity를 확보하려면 <code>c5a.large</code> <strong>3대</strong>가 필요하다.
</p>

<table>
  <thead>
    <tr>
      <th>구성</th>
      <th>필요 자원</th>
      <th>월 비용</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ECS on EC2</td>
      <td>c5a.large × 3</td>
      <td><strong>$183.87</strong></td>
    </tr>
    <tr>
      <td>Fargate</td>
      <td>3.5 vCPU / 7 GiB</td>
      <td><strong>$141.75</strong></td>
    </tr>
  </tbody>
</table>

<p>
<strong>현재 구성</strong>에서는 EC2의 유휴 Capacity로 인해 <strong>Fargate가 약 $42.12/월 저렴하다.</strong>
</p>

<p>
다만 트래픽이 빠르게 증가할 경우 Fargate의 비용이 EC2보다 높아질 수 있다.
</p>

<hr>

<h3>5. 최종 결정</h3>

<p>
<strong>ECS Fargate를 선택한다.</strong>
</p>

<p><strong>선정 근거:</strong></p>

<ul>
  <li>EC2 3대 구성 대비 현재 비용이 낮음</li>
  <li>호스트 장애 도메인 공유 문제 제거</li>
  <li>EC2 시스템 자원을 고려한 Task 배치 불필요</li>
  <li>빠른 트래픽 성장에 따른 EC2 Capacity Planning 부담 감소</li>
  <li>2명의 인프라 운영 인력을 Task 및 다른 인프라 운영에 집중</li>
</ul>

<p>
따라서 현재 성장 단계에서는 <strong>EC2 Capacity를 직접 최적화하는 것보다 관리 계층을 줄이는 것이 더 적합하다고 판단하였다.</strong>
</p>
