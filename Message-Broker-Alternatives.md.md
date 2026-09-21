# 그외 대안 비교

## RDS 주기 조회

브로커 없이 각 채팅 서버나 클라이언트가 RDS를 주기적으로 조회할 수 있다. 하지만 조회 간격이 알림 지연의 상한에 영향을 주고, 동시 접속자 12.8만 명을 모두 5분마다 조회하는 구성은 평균 약 **427조회/초**를 추가한다. 현재는 정상 상황의 즉시 알림을 위해 Pub/Sub을 사용하고, RDS 조회는 누락 복구 경로로 둔다. 주기 동기화를 도입한다면 조회 대상과 간격을 RDS 부하 테스트로 정한다.

## Amazon SQS

SQS의 롱 폴링은 메시지가 들어오면 즉시 응답할 수 있으므로, 폴링 자체를 실시간 요구에 맞지 않는 이유로 보지 않는다. 다만 단일 큐를 두 채팅 서버가 함께 소비하면 한 서버만 해당 이벤트를 받는다. 두 서버가 모두 자신의 WebSocket 연결을 확인하려면 SNS 토픽과 서버별 SQS 큐를 사용한 팬아웃 같은 구성이 추가된다. 현재 두 서버의 온라인 알림에는 동일 Valkey 채널 구독이 더 단순하다. 내구성 있는 이벤트 전달이 요구되면 SNS+SQS를 다시 비교한다. [AWS SQS 롱 폴링](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html), [SNS·SQS 팬아웃](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)

## Apache Kafka

Kafka도 현재 처리량에서 사용할 수 있다. 다만 같은 소비자 그룹에 속한 두 서버는 각 레코드를 한 서버만 소비하므로, 두 서버 모두 받으려면 서버별 소비자 그룹 등 별도 구성이 필요하다. 현재는 메시지 원본을 RDS에 저장하고 이벤트 로그 재생, 여러 독립 소비자, 스트림 처리 요구가 없다. 따라서 토픽·파티션·소비자 그룹·오프셋을 관리하는 비용을 들일 근거가 약하다. 이런 요구가 생기면 Kafka를 재검토한다. [Apache Kafka 소비자 문서](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

오프라인 사용자가 오래 있다는 사실만으로 SQS나 Kafka의 이벤트가 장기간 쌓인다고 주장하지 않는다. 서버가 온라인 알림 이벤트를 처리하는 시점과 사용자가 채팅 메시지를 읽는 시점은 별개다.
