# 메시지 브로커 도입 근거

현재 채팅 서버가 두 대이기 때문에 사용자 A와 B가 서로 다른 서버에 WebSocket으로 접속할 수 있다. A의 서버는 B의 연결을 직접 가지고 있지 않으므로 RDS에 메시지를 저장하는 것만으로는 B의 서버에 새 메시지를 즉시 알릴 수 없다.

메시지 저장을 확정한 서버가 `방 ID·메시지 ID·수신자 ID` 이벤트를 발행하고 두 채팅 서버가 이를 구독한다. 각 서버는 자신의 로컬 WebSocket 연결에 수신자가 있는지 확인해 전달한다. 메시지 본문과 조회 이력의 원본은 RDS에 둔다.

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

1.사용자 A가 채팅 서버 1로 메시지 전송
2. RDS에 메시지 저장 및 커밋
3.Valkey Pub/Sub 이벤트 발행
4.두 채팅 서버가 이벤트 수신
5.수신자와 연결된 서버가 WebSocket으로 전달
6. 구독이 끊긴 경우 재구독 후 RDS에서 누락 메시지 재전송

**전달 즉시:** 온라인 알림은 정상 동작 시 즉시 전달을 목표로 한다. Pub/Sub은 구독이 끊긴 동안 이벤트를 보관하지 않으므로 Valkey 재구독 직후 해당 서버의 연결 사용자에 대해 누락 메시지를 RDS에서 확인한다. 사용자 WebSocket 재연결, 앱 복귀, 채팅방 진입 때도 마지막 수신 메시지 이후를 조회한다. 조회 결과는 메시지 ID로 중복 제거한다. 연결이 계속 유지된 상태에서 누락 복구 시간을 보장하려면 별도의 주기적 동기화 정책과 부하 검증이 필요하다. [Valkey Pub/Sub 전달 특성](https://valkey.io/topics/pubsub/)

유실시 복구 시점: 
- Valkey 구독이 재연결or 재구독된 직후: 해당 서버에 연결된 사용자들의 마지막 수신 메시지 이후를 RDS에서 조회합니다.
- 사용자 WebSocket 재연결 시
- 사용자가 채팅방을 다시 열 때

