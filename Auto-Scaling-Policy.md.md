# BE Auto Scaling 선정 근거

<h4>BE Auto Scaling</h4>

<p><strong>Task 스펙: 1 vCPU / 2 GiB</strong></p>

<h5>결정</h5>

<p>
BE는 <strong>Task당 500 RPS</strong>를 운영 기준으로 Target Tracking을 적용한다.
</p>

<p>
일반적인 트래픽 증가는 <code>ALB RequestCountPerTarget</code>으로 대응하고,
동일한 RPS에서도 연산량이 높은 요청으로 CPU 부하가 증가하는 상황에 대응하기 위해
<strong>CPU 60%를 Secondary Metric</strong>으로 사용한다.
</p>

<p>
처리량 기준 예상 피크 Task는 3개이며, 가용성을 위해 최소 2개의 Task를 유지한다.
</p>

<p>
Scale-Out은 트래픽 증가에 빠르게 대응하기 위해 <strong>60초</strong>,
Scale-In은 반복적인 Task 증감을 방지하기 위해 <strong>300초</strong>의 Cooldown을 초기값으로 설정한다.
</p>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>설정</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Primary</td><td><strong>30,000 req/min/Task (500 RPS)</strong></td></tr>
    <tr><td>Secondary</td><td><strong>CPU 60%</strong></td></tr>
    <tr><td>Min Task</td><td><strong>2</strong></td></tr>
    <tr><td>예상 Peak Task</td><td><strong>3</strong></td></tr>
    <tr><td>Max Task</td><td><strong>6</strong></td></tr>
    <tr><td>Scale-Out Cooldown</td><td><strong>60초</strong></td></tr>
    <tr><td>Scale-In Cooldown</td><td><strong>300초</strong></td></tr>
  </tbody>
</table>

<h5>선정 근거</h5>

<p>
Task 1개의 적정 처리량을 확인하기 위해 실제 서비스의 READ : WRITE = 3 : 4 비율로 부하테스트를 진행하였다.
</p>

<table>
  <thead>
    <tr>
      <th>RPS</th>
      <th>CPU</th>
      <th>p95</th>
      <th>p99</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>200</td><td>23.6%</td><td>4.1 ms</td><td>48.8 ms</td></tr>
    <tr><td>400</td><td>29.6%</td><td>6.3 ms</td><td>89.7 ms</td></tr>
    <tr><td><strong>500</strong></td><td><strong>42.8%</strong></td><td><strong>2.7 ms</strong></td><td><strong>43.3 ms</strong></td></tr>
    <tr><td>600</td><td>41.6%</td><td>83.7 ms</td><td>185.8 ms</td></tr>
    <tr><td>800</td><td>59.6%</td><td>105.0 ms</td><td>211.6 ms</td></tr>
  </tbody>
</table>

<p>
500 RPS까지는 안정적인 응답시간을 유지했지만,
<strong>600 RPS부터 p95가 83.7ms로 증가</strong>하였다.
</p>

<p>
따라서 성능 저하가 발생하기 전인 <strong>500 RPS를 Task 1개의 운영 기준</strong>으로 설정하였다.
</p>

<p><code>500 RPS × 60초 = 30,000 req/min/Task</code></p>

<p>
CPU는 RPS 증가와 일정하게 비례하지 않고 동일한 RPS에서도 변동성이 크게 나타났다.
</p>

<table>
  <thead>
    <tr>
      <th>RPS</th>
      <th>CPU 평균</th>
      <th>최소</th>
      <th>최대</th>
      <th>변동계수</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>200</td><td>23.8%</td><td>16.3%</td><td>29.0%</td><td>14.6%</td></tr>
    <tr><td>400</td><td>30.5%</td><td>24.0%</td><td>37.6%</td><td>13.9%</td></tr>
    <tr><td>500</td><td>45.6%</td><td>26.3%</td><td>97.5%</td><td>50.8%</td></tr>
    <tr><td>600</td><td>43.5%</td><td>25.6%</td><td>63.2%</td><td>29.4%</td></tr>
    <tr><td>800</td><td>53.9%</td><td>30.6%</td><td>72.5%</td><td>23.4%</td></tr>
  </tbody>
</table>

<p>
따라서 CPU를 요청량을 대표하는 Primary Metric으로 사용하지 않는다.
</p>

<p>
다만 동일한 RPS에서도 연산량이 높은 요청이 특정 Task에 집중될 경우
RPS가 500에 도달하기 전에 CPU가 먼저 높아질 수 있다.
이를 보완하기 위해 <strong>CPU 60%를 Secondary Metric</strong>으로 사용한다.
</p>

<p>
60%는 RPS 기반 Scale-Out보다 CPU가 먼저 포화되는 상황에 대응하기 위한 초기 운영값이며,
운영 데이터를 통해 재조정한다.
</p>

<p>현재 예상 트래픽은 평균 <strong>272 RPS</strong>, 피크 <strong>1,470 RPS</strong>이다.</p>

<p><code>평균: 272 / 500 = 0.54 Task</code></p>
<p><code>피크: 1,470 / 500 = 2.94 → 3 Tasks</code></p>

<p>
처리량만 고려하면 평상시 1 Task로도 처리 가능하지만,
가용성을 위해 <strong>Min Task는 2개</strong>로 설정한다.
</p>

<p>
예상 피크에는 3개의 Task가 필요하며,
현재 서비스가 빠르게 성장하고 있는 점을 고려하여 예상 Peak Task의 2배인
<strong>6개를 Max Task</strong>로 설정한다.
</p>

<h5>Cooldown</h5>

<p>
Scale-Out Cooldown은 <strong>60초를 초기값</strong>으로 설정한다.
</p>

<p>
현재 서비스는 순간적인 Spike보다 수 시간에 걸쳐 피크까지 트래픽이 증가하는 패턴을 가지며,
500 RPS에서 Scale-Out을 시작한다.
</p>

<p>
Scale-Out 이후 추가된 Capacity가 Metric에 반영될 시간을 확보하면서도
트래픽 증가에 빠르게 대응할 수 있도록 60초를 초기값으로 사용하고,
실제 Task 생성 및 트래픽 분산 시간을 측정한 이후 조정한다.
</p>

<p>
Scale-In은 Target Tracking의 기본 동작을 사용하며,
일시적인 트래픽 감소에 따른 반복적인 Task 증감을 줄이기 위해
<strong>300초를 초기값</strong>으로 설정한다.
</p>

<hr>
