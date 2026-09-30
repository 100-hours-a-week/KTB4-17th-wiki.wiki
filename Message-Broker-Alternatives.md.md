# 그외 대안 비교

## RDS 주기 조회

브로커 없이 각 채팅 서버나 클라이언트가 RDS를 주기적으로 조회할 수는 있지만 조회 간격이  동시 접속자 12.8만 명을 모두 5분마다 조회하는 구성은 평균 약 427조회/초를 추가한다. 현재는 정상 상황의 즉시 알림을 위해 Pub/Sub을 사용하고, RDS 조회는 누락 복구 경로로 둔다. 주기 동기화를 도입한다면 조회 대상과 간격을 RDS 부하 테스트로 정한다.

## Amazon SQS

SQS는 현재 원하는 팬아웃 기능을 사용하려면 하나의 메세지를 또 여러개로 보내주는 aws서비스를 사용해야한다. 현재는 두 서버가 같은 Valkey 채널을 구독하는 구조가 더 단순하므로 SNS와 SQS 조합은 선택하지 않았다. (https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html), [SNS·SQS 팬아웃](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)

## Apache Kafka
Kafka를 사용이 가능하긴 하지만 같은 소비자 그룹에 속한 서버는 메시지 하나를 한 서버만 나눠 받으므 두 서버 모두 받으려면 서버마다 별도의 그룹이 있어여 한다. 채팅 메시지는 이미 RDS에 저장하고 있으므로 Kafka에 이벤트를 따로 저장하고 관리할 필요가 없다. 그래서 현재는 설정이 간단한 Valkey Pub/Sub을 선택했다.[Apache Kafka 소비자 문서](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)


## Redis OSS
Redis OSS도 Pub/Sub을 지원 하지만 현재 서비스에는 Redis OSS에만 필요한 기능이나 기존 Redis 전용 의존성이 없다. Valkey는 Redis와 호환되는 Pub/Sub 기능을 제공하므로 현재 구현 방식을 그대로 사용할 수 있고 AWS 기준 동일 조건에서 Redis OSS보다 노드 비용도 20% 낮아 Valkey Pub/Sub을 선택했다.


## ## Transactional Outbox 문제 고려 

문제 )DB와 메시지 브로커는 서로 다른 시스템이므로 일반적인 DB 트랜잭션 하나로 두 작업을 함께 커밋하거나 롤백할 수 없음.
```
Application
   ├─ Database에 UPDATE
   └─ Message Broker에 PUBLISH
   
   - 메세지브로커와 DB는 서로 독립적으로 실행됨.
   - DB를 먼저 update 경우
   - 메세지를 먼저 보내는 경우 , 두 작업을 동시에 실행해도 원자성은 생기지 않음
```

## Transactional Outbox
원본 테이블과 Outbox 테이블에 같은 트랜잭션으로 저장한 뒤 Relay가 Outbox 데이터를 읽어 이미 존재하는 메시지 브로커에 이벤트를 발행.
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/782fddcc-cd1a-47fc-8107-00b83209e20d" />


#### 현재 도입하지 않는 이유 

발행이 유실되더라도 메시지 원본은 RDS에 저장되어 있고 사용자가 재접속할 때 마지막 수신 이후를 RDS에서 조회해 복구한다. 저장은 됐으나 발행이 실패한 메시지도 복구 조회가 채운다. Outbox가 보장하려는 안전망을 이미 RDS 복구 경로가 제공한다. Outbox 테이블과 Relay는 추가 관리 포인트다. 인프라 운영 인원이 적어 관리 포인트를 최소화하려는 기준과 상충한다.
Relay 폴링 방식은 발행에 지연을 더해 실시간 전달 특성과도 맞지 않는다.

이는 SQS와 Kafka를 채택하지 않은 논리와 동일하다. 브로커나 Outbox가 제공하는 이벤트 내구성은 원본을 RDS에 저장하고 누락을 RDS 조회로 복구하는 현재 설계에서는 중복 투자다. 현재 채팅 피크 부하(전송 68 QPS) 규모에서는 이 중복을 감수할 이득이 작다.

