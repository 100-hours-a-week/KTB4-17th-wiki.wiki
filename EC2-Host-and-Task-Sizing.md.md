# 서버 자원 및 Task 사양 검토

<h3>3-1-1. ECS on EC2의 한계점과 Fargate 선정 배경</h3>

<br>

<img width="700" height="490" alt="image" src="https://github.com/user-attachments/assets/d583a5a6-84a8-4cf6-8537-059d60b1106b" />

<h4>1. 설계 배경</h4>

**1-1. 애플리케이션별 스펙**

<p>
부하 테스트 결과를 기준으로 목표 트래픽을 처리하기 위한 애플리케이션별 스펙을 산정하였다.
</p>

<table>
  <thead>
    <tr>
      <th>애플리케이션</th>
      <th>CPU</th>
      <th>Memory</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Spring Boot BE</td>
      <td>2 vCPU</td>
      <td>4 GiB</td>
    </tr>
    <tr>
      <td>Socket</td>
      <td>1 vCPU</td>
      <td>2 GiB</td>
    </tr>
    <tr>
      <td>AI BE</td>
      <td>0.5 vCPU</td>
      <td>1 GiB</td>
    </tr>
  </tbody>
</table>

**1-2. 이중화 및 자원 격리**

<p>
V1의 단일 인스턴스 구조에서 발생할 수 있는 단일 장애점과 컨테이너 간 자원 경합을 개선하기 위해 다음과 같이 구성하였다.
</p>

<ul>
  <li>서로 다른 AZ에 EC2를 배치하여 이중화</li>
  <li>컨테이너별 CPU/Memory 제한</li>
  <li>ECS Service를 통해 Task 이중화</li>
</ul>
**2-3. EC2 시스템 자원 점유**

<p>
EC2에서는 애플리케이션 외에도 OS와 ECS Agent가 자원을 사용한다.
</p>

<p>
실제 <code>c5a.large (2 vCPU / 4 GiB)</code>에서 확인한 가용 메모리는 약 <strong>3.2 GiB</strong>였다.
</p>

<table>
  <thead>
    <tr>
      <th>Task</th>
      <th>Memory</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BE</td>
      <td>2 GiB</td>
    </tr>
    <tr>
      <td>Socket</td>
      <td>1 GiB</td>
    </tr>
    <tr>
      <td>AI</td>
      <td>0.5 GiB</td>
    </tr>
    <tr>
      <td><strong>합계</strong></td>
      <td><strong>3.5 GiB</strong></td>
    </tr>
  </tbody>
</table>

<p>
따라서 기존 계획처럼 하나의 <code>c5a.large</code>에 3개의 Task를 모두 배치할 수 없다.
</p>

<hr>
