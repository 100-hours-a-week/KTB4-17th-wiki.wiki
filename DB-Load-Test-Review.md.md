# MySQL 단일 DB 초기 CPU/RAM 사양 추정


<h1>MySQL DB 부하 테스트 결과 및 인스턴스 사양 검토</h1>
<h2>1. 목적과 테스트 범위</h2>
<p>처음에 고려했던 확장 방식은 쓰기 DB와 읽기 DB를 분리하고 읽기 DB를 확장하는 방식으로 진행하려고 했다. 그러기 위해서 테스트를 통해서 DB의 인스턴스를 산정하려던 도중 DB에 생각보다 큰 CPU와 RAM이 필요하지 않아 1대의 RDB를 가정하고 다시 부하테스트를 진행하려고 한다. (CPU 1대 미만으로 계산됨)</p>
<p>프로필 조회, 좋아요, 매칭, 채팅 부하를 바탕으로 CPU와 RAM을 계산했다. . Backend 2대와 채팅 서버 2대가 같은 DB를 사용한다고 가정했다. AI 서버 2대는 별도 DB를 사용하기 때문에 DB산정에서 제외했다.</p>

설정 | 값
-- | --
테스트 DB | 로컬 Docker MySQL Server
DB 리소스 | 2 vCPU / 메모리 한도 4GiB
InnoDB 버퍼 풀 설정 | 1GiB
max_connections | 151 (레퍼런스 자료 출처에 포함)
앱 연결 상한 | Backend 2대 + 채팅 2대, 태스크당 풀 최대 10개씩 (레퍼런스 자료 출처에 포함)
채팅 태스크 설정 | 태스크당 2 vCPU, 소켓 처리 스레드 4개
테스트 데이터 | 사용자 126,000명, 전체 DB 데이터 약 182MiB
실제 실행 시간 | 시나리오별 워밍업 30초 + 측정 240초


<p>메모리 여유를 보수적으로 확보하기 위해 <strong>사용률 50%를 자체 기준</strong>으로 설정했다. 로컬 테스트에서 측정한 최대 메모리 사용량 1.18GiB에 적용하면 필요 용량은 2.36GiB이므로 <strong>4GiB 인스턴스를  후보</strong>로 선정했습니다.</p>
<h2>6. 현재 측정의 한계</h2>
<ol>
<li>
<p><strong>로컬 환경에서 측정했다.</strong> 테스트 DB가 노트북의 Docker에서 실행되어 디스크 쓰기 지연과 CPU 성능이 운영 RDS와 다를 수 있다.</p>
</li>
<li>
<p><strong>운영 테이블,인덱스,데이터 규모가 동일하지 못했다.</strong> Backend 기능의 SQL은 구현 전 가정이고 채팅 SQL도 실제  부하테스트에서 사용한 MongoDB 호출을 MySQL 스키마로 옮긴 가정이다. 테스트 데이터가 작아 버퍼 풀 적중률 100%로 나타났다. 실제 SQL의 실행 횟수와 운영 규모에서 발생할 읽기와 쓰기에 대한  부하는 측정이 추후에 필요하다.</p>
</li>
<li>
<p><strong>사용자 행동에 따른 부하가 달라질 수 있다.</strong> 기능별 요청 비율과 채팅 전송,읽음에는 추정값이 포함돼 있다. 실제 사용자가 특정 시간에 더 자주 접속하거나 일부 기능에 요청이 집중되면 같은 사용자 수에서도 DB QPS와 쓰기 경합이 달라진다. 운영 로그나 실제 행동 자료로 요청 비율을 보정해야 한다.</p>
</li>
<li>
<p>참고자료</p>
</li>
</ol>
<p>CPU 공식 :<a href="https://neo4j.com/developer/kb/capacity-planning-example/">https://neo4j.com/developer/kb/capacity-planning-example/</a></p>
<p>안정적인 목표 사용률 aws공식 : <a href="https://docs.aws.amazon.com/ko_kr/wellarchitected/latest/reliability-pillar/rel_adapt_to_changes_proactive_adapt_auto.html">https://docs.aws.amazon.com/ko_kr/wellarchitected/latest/reliability-pillar/rel_adapt_to_changes_proactive_adapt_auto.html</a></p>
<p>service demand 테스트 결과 : <a href="https://docs.aws.amazon.com/ko_kr/whitepapers/latest/optimizing-mysql-on-ec2-using-amazon-ebs/mysql-benchmark-observations-and-considerations.html">https://docs.aws.amazon.com/ko_kr/whitepapers/latest/optimizing-mysql-on-ec2-using-amazon-ebs/mysql-benchmark-observations-and-considerations.html</a></p>
<p>memory공식 명시 :</p>
<p><a href="https://www.packtpub.com/en-us/learning/how-to-tutorials/getting-started-innodb">https://www.packtpub.com/en-us/learning/how-to-tutorials/getting-started-innodb</a></p>
<p>mysql 기준 innodb_buffer_pool = 50~75%권장 : <a href="https://dev.mysql.com/doc/refman/8.0/en/memory-use.html">https://dev.mysql.com/doc/refman/8.0/en/memory-use.html</a></p>
<p>테스트 커넥션풀=10 근거자료: <a href="https://github.com/brettwooldridge/HikariCP">https://github.com/brettwooldridge/HikariCP</a></p>
<!-- notionvc: 0337e753-0563-4c93-aac3-1f5f70190b89 -->