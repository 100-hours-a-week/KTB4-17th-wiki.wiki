<html><head></head><body><h1>read/write 분리 검토 및 부하 테스트</h1>
<p>예상 QPS만으로는 SQL 한 건이 쓰는 CPU 시간이나 연결·데이터에 필요한 메모리를 알기 어렵다. 이를 보완하기 위해 로컬 Docker 환경(MySQL 8.0.40, 2 vCPU / 4 GiB, Buffer Pool 1 GiB)에서 부하 테스트를 진행했다.</p>
<p>당초 확장 전략에서 검토한 read/write 분리 + Read DB ASG 구성을 전제로, 피크/비피크의 read·write QPS를 나눠 사양을 산정했다.</p>
<p>다만 현재 애플리케이션 코드가 완성되지 않아 실제 쿼리 패턴 대신 대표 SQL로 구성한 세미 테스트이므로, 여기서 나온 값은 초기 후보다. 최종 인스턴스(<code>db.r6g.large</code>)에서 실제 트래픽으로 재검증한다.</p>
<h2>SQL 유형별 실측</h2>

SQL 유형 | CPU 시간/건 | 달성 QPS | 오류율
-- | -- | -- | --
프로필 조회 | 36.2 µs | 11,290 | 0%
채팅 이력 조회 | 89.5 µs | 9,808 | 0%
받은 좋아요 조회 | 45.8 µs | 12,441 | 0%
매칭 조회 | 45.0 µs | 12,222 | 0%
좋아요 쓰기 | 101.7 µs | 5,141 | 0%
채팅 쓰기 | 110.2 µs | 2,108 | 0%
가상 매칭 데이터 쓰기 | 105.2 µs | 2,534 | 0%


<h2>분리하지 않은 이유</h2>
<p>read/write 분리와 확장 방식을 고려해 테스트했으나, 현재 부하 수준에서는 Writer와 Reader를 물리적으로 분리할 근거를 확인하지 못했다.</p>
<p>위 표의 달성 QPS를 처리 용량으로 보면, 쓰기 SQL 중 처리량이 가장 낮은 채팅 쓰기(2,108 QPS)를 보수적 기준으로 삼아도 피크 쓰기 712 QPS는 약 <strong>34%</strong> 수준이다. 피크 읽기 1,545 QPS는 처리량이 가장 낮은 읽기인 채팅 이력 조회(9,808 QPS) 대비 약 16% 수준으로 더 여유가 있다. 즉 피크에서도 단일 인스턴스 처리 용량의 약 1/3 이내에 머문다.</p>
<p>분리를 전제로 산정한 값을 단일 인스턴스에 합쳐도 되는 이유는, 합산 시 Writer 기준 RAM(약 10.7 GiB)이 지배적이라 Reader 요구(약 1.9 GiB)가 그 안에 흡수되고, CPU도 Writer·Reader를 더해 약 0.3 vCPU 수준이라 단일 인스턴스(2 vCPU)에 충분히 들어가기 때문이다. 따라서 물리적으로 나눠서 얻는 이득이 없다.</p>
<p>또한 RDS는 리드 레플리카 추가나 인스턴스 확장을 필요한 시점에 손쉽게 적용할 수 있으므로, 초기부터 DB를 분리하기보다 실제 부하가 임계치에 근접하는 시점에 관리형 확장 기능으로 대응하는 것이 합리적이라고 판단했다.</p></body></html>




### 출처 

CPU 공식 :https://neo4j.com/developer/kb/capacity-planning-example/

안정적인 목표 사용률 aws공식 : https://docs.aws.amazon.com/ko_kr/wellarchitected/latest/reliability-pillar/rel_adapt_to_changes_proactive_adapt_auto.html

service demand 테스트 결과 : https://docs.aws.amazon.com/ko_kr/whitepapers/latest/optimizing-mysql-on-ec2-using-amazon-ebs/mysql-benchmark-observations-and-considerations.html

memory공식 명시 : https://www.packtpub.com/en-us/learning/how-to-tutorials/getting-started-innodb

mysql 기준 innodb_buffer_pool = 50~75%권장 : https://dev.mysql.com/doc/refman/8.0/en/memory-use.html

max_conn=151 https://dev.mysql.com/worklog/task/?id=9704