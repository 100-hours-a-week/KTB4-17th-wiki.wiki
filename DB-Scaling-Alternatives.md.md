# 그외 고려한 확장 방식

## Read Replica 승격 
— 재부팅,수동 전환으로 Blue-Green 대비 다운타임 불리함.


복제본을 더 큰 사양으로 띄운 뒤 주 DB로 승격하는 방식이다. 승격 시 인스턴스가 재부팅되어 수 분이 소요되고, 비동기 복제라 데이터 유실을 막으려면 승격 전 쓰기 중단과 복제 지연 해소를 기다려야 한다. 또한 승격된 인스턴스는 자기 엔드포인트를 유지하므로 애플리케이션이 쓰기 대상을 수동으로 전환해야 한다.

동일한 더 큰 인스턴스로 복제 후 전환을 관리형으로 자동화하고 엔드포인트 전환까지 처리하는 Blue-Green이 다운타임·운영 측면에서 더 유리해 채택하지 않았다.

## Read Replication (읽기 수평 확장) 
<img width="574" height="381" alt="스크린샷 2026-09-16 오후 10 15 05 복사본 2" src="https://github.com/user-attachments/assets/4bb87e84-9224-4925-83f9-51e1d103320f" />


Write DB 사양을 고정하고 Read DB를 상시 1대 + 피크 시 추가하는 구조. 중단 시간이나 리샤딩 부담 없이 Read DB를 확장·축소할 수 있다. 다만 현재 부하는 단일 인스턴스 용량의 약 1/3 이내라 초기부터 분리할 근거가 없어, 읽기 부하가 임계치에 근접하면 RDS 리드 레플리카로 필요 시점에 적용한다.

> 초기 설계에서는 이 방식을 채택으로 두었으나, 단일 RDS로 충분하다는 부하 테스트 결과에 따라 "필요 시점에 적용하는 후보"로 조정했다.

```
                ┌──────────────┐
                │   Backend    │
                └──────┬───────┘
                       │
          ┌────────────┴────────────┐
          │                         │
       Write                      Read
          │                         │
          ▼                ┌────────┴────────┐
  ┌──────────────┐         ▼                 ▼
  │   Write DB   │  복제  ┌──────────────┐ ┌──────────────┐
  │   상시 고정   │ ─────▶ │  Read DB 1   │ │  Read DB 2   │
  └──────────────┘       │     상시      │ │  피크 때만     │
          │              └──────────────┘ └──────▲───────┘
          └──────────────────── 복제 ─────────────┘
```

<details>
<summary><strong>Replica 동작 방식</strong></summary>

<img width="500" alt="데이터베이스 복제 구조" src="https://github.com/user-attachments/assets/54ea2071-06ce-407a-9262-3051dc76a097" />

1. 사용자가 Write 요청을 보낸다.
2. Write DB가 데이터를 변경한다.
3. Write DB가 변경 내용을 로그에 기록한다.
4. Write DB가 Read DB의 반영을 기다리지 않고 클라이언트에 성공 응답을 보낸다.
5. Read DB가 로그를 가져와 Relay Log에 저장한다.
6. Replica의 스레드가 Relay Log를 순서대로 반영한다.
7. 일정 시간이 지나면 Write DB와 Read DB의 상태가 같아진다.

</details>

## Write DB 샤딩
 — 리샤딩 축소가 어렵고 전환 시 쓰기 중단 필요

Read/Write DB를 분리한 뒤 Write DB만 샤딩해 쓰기 I/O를 여러 노드로 분산하는 구조. 피크/비피크 트래픽 차이가 약 9배라 피크에 맞춰 확장된 상태를 유지하면 낭비가 크고, 비피크에 축소하려면 리샤딩이 필요한데 이 과정에서 데이터 재배치와 쓰기 중단이 발생해 채택하지 않았다.

<img width="500" alt="쓰기 DB 샤딩 구조" src="https://github.com/user-attachments/assets/d23cd825-9e32-4c7c-af09-c4c265725340" />

**샤드 축소가 어려운 이유**

1. **샤딩 키 재배치가 필요하다.** 일관된 해싱으로 이동 범위를 줄일 수는 있어도 데이터 재배치 자체를 없앨 수는 없다.
2. **무중단 축소가 어렵다.** 전환 중 쓰기 요청을 위한 별도 큐와 재처리가 필요하다.
3. **마이그레이션 중 쓰기를 동기화해야 한다.** 쓰기 DB는 변경이 계속 발생해 동기화 지연이 완전히 사라지는 시점을 보장하기 어렵고, 최종 전환 시점에는 정합성을 위해 짧게라도 쓰기를 중단해야 한다.

<details>
<summary><strong>리샤딩을 통한 샤드 축소 순서</strong></summary>

<img width="500" alt="샤드 축소 및 데이터 마이그레이션 과정" src="https://github.com/user-attachments/assets/404c21a3-4aa8-42ec-9ed6-01568e8af886" />

1. 제거할 샤드를 선정하고 축소 작업을 준비한다.
2. 제거할 샤드가 담당하던 키 범위를 어느 샤드로 이전할지 결정한다.
3. 기존 데이터를 새로운 담당 샤드로 복사한다.
4. 복사 중 들어온 추가 쓰기를 새 담당 샤드에 동기화하고 데이터를 검증한다.
5. 제거 대상 샤드의 쓰기를 일시 중단한다. (요청을 큐에 보관하는 등의 처리 필요)
6. 트래픽을 새 담당 샤드로 전환한다.
7. 전환을 확인한 후 기존 샤드를 제거한다.

</details>

**참고 자료**

- [[MongoDB 공식 문서 — 샤드 클러스터에서 샤드 제거](https://www.mongodb.com/ko-kr/docs/manual/tutorial/remove-shards-from-cluster/)](https://www.mongodb.com/ko-kr/docs/manual/tutorial/remove-shards-from-cluster/)

## Aurora Serverless v2 — 피크 시점이 명확해 상시 자동 스케일링은 비용 비효율

부하에 따라 다운타임 없이 용량이 자동 조절되는 관리형 서비스로, 부하 발생 시점을 특정할 수 없는 경우에 적합하다. 그러나 본 서비스는 피크가 오후 8~10시로 명확해 자동 스케일링의 이점이 크지 않고 비용이 비싸다.

- 예상 비용: (1 ACU × 22h + 8 ACU × 2h) × 30일 × $0.20 = **$228/월 (약 30만 원)**

**참고 자료**

- [[올리브영 기술 블로그 — 피크 시점을 예측할 수 없는 경우 Aurora Serverless v2 채택 사례](https://oliveyoung.tech/2026-02-10/esl-series-2/)](https://oliveyoung.tech/2026-02-10/esl-series-2/)
- [[Aurora 수직 자동 확장 구현(Lambda 기반) 사례](https://palark.com/blog/aws-rds-aurora-vertical-autoscaling/)](https://palark.com/blog/aws-rds-aurora-vertical-autoscaling/)