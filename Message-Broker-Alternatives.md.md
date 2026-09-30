# 그외 대안 비교

## RDS 주기 조회

브로커 없이 각 채팅 서버나 클라이언트가 RDS를 주기적으로 조회할 수는 있지만 조회 간격이  동시 접속자 12.8만 명을 모두 5분마다 조회하는 구성은 평균 약 427조회/초를 추가한다. 현재는 정상 상황의 즉시 알림을 위해 Pub/Sub을 사용하고, RDS 조회는 누락 복구 경로로 둔다. 주기 동기화를 도입한다면 조회 대상과 간격을 RDS 부하 테스트로 정한다.

## Amazon SQS

SQS는 현재 원하는 팬아웃 기능을 사용하려면 하나의 메세지를 또 여러개로 보내주는 aws서비스를 사용해야한다. 현재는 두 서버가 같은 Valkey 채널을 구독하는 구조가 더 단순하므로 SNS와 SQS 조합은 선택하지 않았다. (https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html), [SNS·SQS 팬아웃](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)

## Apache Kafka
Kafka를 사용이 가능하긴 하지만 같은 소비자 그룹에 속한 서버는 메시지 하나를 한 서버만 나눠 받으므 두 서버 모두 받으려면 서버마다 별도의 그룹이 있어여 한다. 채팅 메시지는 이미 RDS에 저장하고 있으므로 Kafka에 이벤트를 따로 저장하고 관리할 필요가 없다. 그래서 현재는 설정이 간단한 Valkey Pub/Sub을 선택했다.[Apache Kafka 소비자 문서](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)


## Redis OSS
Redis OSS도 Pub/Sub을 지원 하지만 현재 서비스에는 Redis OSS에만 필요한 기능이나 기존 Redis 전용 의존성이 없다. Valkey는 Redis와 호환되는 Pub/Sub 기능을 제공하므로 현재 구현 방식을 그대로 사용할 수 있고 AWS 기준 동일 조건에서 Redis OSS보다 노드 비용도 20% 낮아 Valkey Pub/Sub을 선택했다.