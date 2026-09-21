# 메시지 브로커 도입 근거

채팅 서버가 두 대이면 사용자 A와 B가 서로 다른 서버에 WebSocket으로 접속할 수 있다. A의 서버는 B의 연결을 직접 가지고 있지 않으므로 RDS에 메시지를 저장하는 것만으로는 B의 서버에 새 메시지를 즉시 알릴 수 없다.

메시지 저장을 확정한 서버가 방 ID,메시지,ID,수신자 ID에 이벤트를 발행하고 두 채팅 서버가 이를 구독한다. 각 서버는 자신의 로컬 WebSocket 연결에 수신자가 있는지 확인해 전달한다. 메시지 본문과 조회 이력의 원본은 RDS에 둔다.

```mermaid
sequenceDiagram
    autonumber
    participant A as 사용자 A
    participant S1 as 채팅 서버 1
    participant R as RDS
    participant V as Valkey Pub/Sub
    participant S2 as 채팅 서버 2
    participant B as 사용자 B

    A->>S1: 메시지 전송
    S1->>R: 메시지 저장 및 commit
    R-->>S1: 저장 완료
    S1->>V: 방 ID·메시지 ID·수신자 ID 발행
    V-->>S1: 이벤트 전달
    V-->>S2: 이벤트 전달
    S1->>S1: 로컬 WebSocket 연결 확인
    S2->>S2: 로컬 WebSocket 연결 확인
    S2-->>B: 새 메시지 알림

    Note over V,S2: 구독이 끊기면 이벤트는 보관되지 않음
    S2->>V: 재구독
    S2->>R: 마지막 수신 메시지 이후 조회
    R-->>S2: 누락 메시지 반환
    S2-->>B: 누락 메시지 전달
```

## 메시지 전달 흐름

1. 사용자 A가 채팅 서버 1로 메시지를 전송한다.
2. 채팅 서버 1이 RDS에 메시지를 저장하고 트랜잭션을 커밋한다.
3. 저장이 확정되면 채팅 서버 1이 Valkey Pub/Sub에 방 ID,메시지,ID,수신자 ID 이벤트를 발행한다.
4. 두 채팅 서버가 이벤트를 수신하고 각자 자신의 로컬 WebSocket 연결을 확인한다.
5. 수신자 B가 채팅 서버 2에 연결되어 있으면 채팅 서버 2가 B에게 메시지를 전달한다.

## 전달 및 복구 정책

정상 상태에서는 온라인 알림을 즉시 전달한다. 다만 Valkey Pub/Sub은 구독이 끊긴 동안 이벤트를 보관하거나 재전송하지 않는다. 따라서 다음 시점에 RDS를 조회해 누락 메시지를 보정한다.

- Valkey 구독이 재연결되거나 재구독된 직후
- 사용자 WebSocket이 재연결된 직후
- 사용자가 백그라운드에서 앱으로 복귀한 직후
- 사용자가 채팅방을 다시 연 직후

각 조회는 사용자의 마지막 수신 메시지 ID 또는 방별 마지막 메시지 순번 이후를 기준으로 수행한다. 이미 전달된 메시지는 메시지 ID로 중복 제거한다.

WebSocket과 Valkey 구독이 모두 계속 연결된 상태에서 발생한 누락까지 일정 시간 안에 복구해야 한다면 별도의 주기적 동기화를 추가해야 한다. 동기화 주기는 RDS 조회 부하를 측정한 뒤 정한다. [Valkey Pub/Sub 전달 특성](https://valkey.io/topics/pubsub/)
