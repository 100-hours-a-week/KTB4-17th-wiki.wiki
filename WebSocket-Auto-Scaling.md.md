# WebSocket Auto Scaling 선정 근거

<h4>WebSocket Auto Scaling</h4>

<p><strong>Task 스펙: 0.5 vCPU / 1 GiB</strong></p>

<h5>결정</h5>

<p>
WebSocket은 <strong>Task당 4,000 Connections</strong>를 운영 기준으로 Target Tracking을 적용한다.
</p>

<p>
Task당 동시 Connection 수를 Primary Metric으로 사용하고,
동일한 Connection 수에서도 연결별 상태 및 처리량에 따라 Memory가 먼저 증가하는 상황에 대응하기 위해
<strong>Memory 70%를 Secondary Metric</strong>으로 사용한다.
</p>

<p>
처리량 기준 예상 피크 Task는 4개이며, 가용성을 위해 최소 2개의 Task를 유지한다.
</p>

<p>
Scale-Out Cooldown은 <strong>60초</strong>,
Scale-In Cooldown은 <strong>300초</strong>를 초기값으로 설정한다.
</p>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>설정</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Primary</td><td><strong>4,000 Connections/Task</strong></td></tr>
    <tr><td>Secondary</td><td><strong>Memory 70%</strong></td></tr>
    <tr><td>Min Task</td><td><strong>2</strong></td></tr>
    <tr><td>예상 Peak Task</td><td><strong>4</strong></td></tr>
    <tr><td>Max Task</td><td><strong>8</strong></td></tr>
    <tr><td>Scale-Out Cooldown</td><td><strong>60초</strong></td></tr>
    <tr><td>Scale-In Cooldown</td><td><strong>300초</strong></td></tr>
  </tbody>
</table>

<p>
ECS에서는 Task당 WebSocket Connection 수를 기본 Scaling Metric으로 제공하지 않으므로,
Connection 수를 <strong>CloudWatch Custom Metric</strong>으로 수집하여 Target Tracking에 사용한다.
</p>

<h5>선정 근거</h5>

<p>
Task 1개의 동시 연결 처리량을 확인하기 위해 WebSocket 부하테스트를 진행하였다.
</p>

<table>
  <thead>
    <tr>
      <th>Connections</th>
      <th>Memory</th>
      <th>Memory %</th>
      <th>CPU</th>
      <th>p95</th>
      <th>p99</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1,000</td><td>336 MiB</td><td>32.8%</td><td>16.8%</td><td>5.9 ms</td><td>8.3 ms</td></tr>
    <tr><td>2,000</td><td>473 MiB</td><td>46.2%</td><td>20.8%</td><td>5.2 ms</td><td>7.4 ms</td></tr>
    <tr><td>3,000</td><td>559 MiB</td><td>54.6%</td><td>24.8%</td><td>5.1 ms</td><td>7.5 ms</td></tr>
    <tr><td><strong>4,000</strong></td><td><strong>709 MiB</strong></td><td><strong>69.2%</strong></td><td><strong>30.3%</strong></td><td><strong>5.2 ms</strong></td><td><strong>7.0 ms</strong></td></tr>
    <tr><td>5,000</td><td>799 MiB</td><td>78.0%</td><td>37.1%</td><td>6.3 ms</td><td>282.3 ms</td></tr>
    <tr><td>6,300</td><td>832 MiB</td><td>81.3%</td><td>38.5%</td><td>6.1 ms</td><td>311.6 ms</td></tr>
  </tbody>
</table>

<p>
4,000 Connections까지는 p99가 안정적으로 유지되었지만,
<strong>5,000 Connections부터 p99가 282.3ms로 증가</strong>하였다.
</p>

<p>
따라서 성능 저하가 발생하기 전인
<strong>4,000 Connections를 Task 1개의 운영 기준</strong>으로 설정한다.
</p>

<p>
Memory는 Connection 증가에 따라 증가했지만 Connection 감소 시 동일하게 감소하지 않았다.
</p>

<table>
  <thead>
    <tr>
      <th>상태</th>
      <th>Connection</th>
      <th>Memory</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>피크 테스트 종료 후</td><td>0</td><td>824 MiB</td></tr>
    <tr><td>애플리케이션 재시작 후</td><td>0</td><td>164 MiB</td></tr>
  </tbody>
</table>

<p>
JVM이 확보한 Heap을 즉시 OS에 반환하지 않을 수 있기 때문에
Connection 수가 감소하더라도 Memory 사용량이 함께 감소한다고 보장하기 어렵다.
</p>

<p>
따라서 Memory를 연결 부하를 나타내는 Primary Metric으로 사용하지 않는다.
</p>

<p>
다만 동일한 Connection 수에서도 연결별 상태 및 처리량에 따라 Memory 사용량이 증가할 수 있으므로
<strong>Memory 70%를 Secondary Metric</strong>으로 사용한다.
</p>

<p>
4,000 Connections에서 Memory 사용률이 69.2%,
성능 저하가 발생한 5,000 Connections에서 78.0%였기 때문에
<strong>70%를 초기 운영값</strong>으로 설정한다.
</p>

<p>
현재 예상 동시 접속자는 평균 <strong>2,333명</strong>,
피크 <strong>12,598명</strong>이다.
</p>

<p><code>평균: 2,333 / 4,000 = 0.58 Task</code></p>
<p><code>피크: 12,598 / 4,000 = 3.15 → 4 Tasks</code></p>

<p>
처리량만 고려하면 평상시 1 Task로도 처리 가능하지만
가용성을 위해 <strong>Min Task는 2개</strong>로 설정한다.
</p>

<p>
예상 피크에는 4개의 Task가 필요하며,
현재 서비스의 성장에 대한 여유를 두어 예상 Peak Task의 2배인
<strong>8개를 Max Task</strong>로 설정한다.
</p>

<h5>Cooldown</h5>

<p>
Scale-Out Cooldown은 <strong>60초를 초기값</strong>으로 설정한다.
</p>

<p>
트래픽 증가 시 빠르게 Capacity를 확보하면서 이전 Scale-Out의 영향이 Metric에 반영될 시간을 확보하기 위한 초기값이며,
실제 Task 생성 및 Connection 분산 시간을 측정한 이후 조정한다.
</p>

<p>
Scale-In은 Target Tracking의 기본 동작을 사용한다.
</p>

<p>
WebSocket은 Task가 제거될 경우 기존 Connection이 다른 Task로 자동 이전되지 않고 클라이언트의 재연결이 필요하므로, 연결 종료로 인한 사용자 영향을 줄이기 위해 Scale-In을 Scale-Out보다 보수적으로 수행한다.
</p>

<p>
따라서 <strong>Scale-In Cooldown은 300초를 초기값</strong>으로 설정한다.
</p>
