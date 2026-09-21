<html><head></head><body><h1>인스턴스 사양 계산 상세</h1>
<h2>CPU</h2>
<p><code>예상 QPS × SQL당 CPU 시간 ÷ 목표 CPU 사용률(70%)</code></p>
<p>÷0.70은 피크에서도 약 30% 여유를 남기기 위한 목표 사용률이다. (참고: <a href="https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html">AWS RDS 권장 CPU 사용률 가이드</a>)</p>
<p>SQL당 CPU 시간은 각 범주에서 <strong>가장 비싼 SQL</strong>을 대표값으로 잡아 보수적으로 산정했다. 실측상 읽기는 채팅 이력 조회(89.5 µs), 쓰기는 채팅 쓰기(110.2 µs)가 가장 높다.</p>

구분 | 계산 | 필요 vCPU
-- | -- | --
Writer 쓰기 (피크) | 712 × 0.0001102 ÷ 0.70 | 0.112
Reader 읽기 (피크) | 1,545 × 0.0000895 ÷ 0.70 | 0.198
Reader 읽기 (비피크) | 171 × 0.0000895 ÷ 0.70 | 0.022


<ul>
<li><strong>연결 메모리(0.19)</strong> = 활성 연결 200개까지 올려 측정한 실측 증가분(연결당 약 1,016 KiB × 200 ≈ 0.19 GiB)의 상한값. MySQL은 연결 스레드마다 별도 버퍼를 할당한다. (<a href="https://dev.mysql.com/doc/refman/8.0/en/memory-use.html">MySQL: How MySQL Uses Memory</a>)</li>
<li><strong>Buffer Pool 외 MySQL 메모리(0.31)</strong> = 측정값</li>
<li><strong>Buffer Pool</strong> = 읽기 0.8 GiB(캐시 미가정) + 쓰기 7일 캐시 가정 시 인덱스 약 6.3 GiB 기준 산정. (<a href="https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-resize.html">MySQL: Configuring InnoDB Buffer Pool Size</a>)</li>
</ul>
<blockquote>
<p>RAM 식의 ÷0.7은 Buffer Pool + 기타 메모리가 전체 RAM의 약 70%를 넘지 않도록 두는 값이다. MySQL은 Buffer Pool을 시스템 메모리의 50~75%로 권장하고, RDS도 4 GiB 초과 인스턴스에서 Buffer Pool을 메모리의 0.75배로 자동 설정한다. (<a href="https://dev.mysql.com/doc/refman/8.0/en/memory-use.html">MySQL 메모리 권장</a>, <a href="https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.MySQL.CommonDBATasks.Config.Size.8.4.html">RDS Buffer Pool 자동 설정</a>)</p>
</blockquote>
<h2>최종 선택</h2>
<p>단일 인스턴스로 통합하면 Writer 기준 RAM(10.7 GiB)이 지배적이므로, 이 값을 수용하는 16 GiB 메모리 최적화 인스턴스 <code>db.r6g.large</code>(2 vCPU / 16 GiB)를 선택했다.</p>
<h2>참고 자료</h2>
<ul>
<li><a href="https://dev.mysql.com/doc/refman/8.0/en/memory-use.html">MySQL 8.0 — How MySQL Uses Memory (Buffer Pool 권장 50~75%, 연결별 메모리)</a></li>
<li><a href="https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-resize.html">MySQL 8.0 — Configuring InnoDB Buffer Pool Size</a></li>
<li><a href="https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.MySQL.CommonDBATasks.Config.Size.8.4.html">AWS RDS — MySQL Buffer Pool 자동 설정(innodb_dedicated_server, 4 GiB 초과 시 메모리 × 0.75)</a></li>
<li><a href="https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html">AWS RDS — Best Practices</a></li>
</ul></body></html># 인스턴스 사양 계산 상세

## CPU

`예상 QPS × SQL당 CPU 시간 ÷ 목표 CPU 사용률(70%)`

÷0.70은 피크에서도 약 30% 여유를 남기기 위한 목표 사용률이다. (참고: [[AWS RDS 권장 CPU 사용률 가이드](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html))

SQL당 CPU 시간은 각 범주에서 **가장 비싼 SQL**을 대표값으로 잡아 보수적으로 산정했다. 실측상 읽기는 채팅 이력 조회(89.5 µs), 쓰기는 채팅 쓰기(110.2 µs)가 가장 높다.

| 구분 | 계산 | 필요 vCPU |
| --- | --- | --- |
| Writer 쓰기 (피크) | 712 × 0.0001102 ÷ 0.70 | 0.112 |
| Reader 읽기 (피크) | 1,545 × 0.0000895 ÷ 0.70 | 0.198 |
| Reader 읽기 (비피크) | 171 × 0.0000895 ÷ 0.70 | 0.022 |

가장 비싼 SQL 기준으로도 피크 CPU는 Writer·Reader 합산 약 **0.31 vCPU**로, 단일 인스턴스(2 vCPU) 대비 여유가 크다.

## RAM

`(Buffer Pool + 기타 MySQL 메모리 + 연결 메모리) ÷ 0.7`

| 구분 | 계산 | 필요 RAM |
| --- | --- | --- |
| Writer (피크) | (7 + 0.31 + 0.19) ÷ 0.7 | 10.71 GiB |
| Reader (피크) | (0.8 + 0.31 + 0.19) ÷ 0.7 | 1.86 GiB |

- **연결 메모리(0.19)** = 활성 연결 200개까지 올려 측정한 실측 증가분(연결당 약 1,016 KiB × 200 ≈ 0.19 GiB)의 상한값. MySQL은 연결 스레드마다 별도 버퍼를 할당한다. ([[MySQL: How MySQL Uses Memory](https://dev.mysql.com/doc/refman/8.0/en/memory-use.html)](https://dev.mysql.com/doc/refman/8.0/en/memory-use.html))
- **Buffer Pool 외 MySQL 메모리(0.31)** = 측정값
- **Buffer Pool** = 읽기 0.8 GiB(캐시 미가정) + 쓰기 7일 캐시 가정 시 인덱스 약 6.3 GiB 기준 산정. ([[MySQL: Configuring InnoDB Buffer Pool Size](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-resize.html)](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-resize.html))

> RAM 식의 ÷0.7은 Buffer Pool + 기타 메모리가 전체 RAM의 약 70%를 넘지 않도록 두는 값이다. MySQL은 Buffer Pool을 시스템 메모리의 50~75%로 권장하고, RDS도 4 GiB 초과 인스턴스에서 Buffer Pool을 메모리의 0.75배로 자동 설정한다. ([[MySQL 메모리 권장](https://dev.mysql.com/doc/refman/8.0/en/memory-use.html)](https://dev.mysql.com/doc/refman/8.0/en/memory-use.html), [[RDS Buffer Pool 자동 설정](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.MySQL.CommonDBATasks.Config.Size.8.4.html)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.MySQL.CommonDBATasks.Config.Size.8.4.html))

## 최종 선택

단일 인스턴스로 통합하면 Writer 기준 RAM(10.7 GiB)이 지배적이므로, 이 값을 수용하는 16 GiB 메모리 최적화 인스턴스 `db.r6g.large`(2 vCPU / 16 GiB)를 선택했다.

## 참고 자료

- [[MySQL 8.0 — How MySQL Uses Memory (Buffer Pool 권장 50~75%, 연결별 메모리)](https://dev.mysql.com/doc/refman/8.0/en/memory-use.html)](https://dev.mysql.com/doc/refman/8.0/en/memory-use.html)
- [[MySQL 8.0 — Configuring InnoDB Buffer Pool Size](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-resize.html)](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-resize.html)
- [[AWS RDS — MySQL Buffer Pool 자동 설정(innodb_dedicated_server, 4 GiB 초과 시 메모리 × 0.75)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.MySQL.CommonDBATasks.Config.Size.8.4.html)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.MySQL.CommonDBATasks.Config.Size.8.4.html)
- [[AWS RDS — Best Practices](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html)