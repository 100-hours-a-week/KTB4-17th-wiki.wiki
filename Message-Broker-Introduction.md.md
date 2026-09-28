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
2. 채팅 서버 1이 RDS에 메시지를 저장한다.
3. 저장이 확정되면 채팅 서버 1이 Valkey Pub/Sub에 방 ID,메시지,ID,수신자 ID 이벤트를 발행한다.
4. 두 채팅 서버가 이벤트를 수신하고 각자 자신의 로컬 WebSocket 연결을 확인한다.
5. 수신자 B가 채팅 서버 2에 연결되어 있으면 채팅 서버 2가 B에게 메시지를 전달한다.

## 전달 정책

정상 상태에서는 온라인 알림을 즉시 전달한다. 다만 Valkey Pub/Sub은 구독이 끊긴 동안 이벤트를 보관하거나 재전송하지 않고 RDS를 조회해 한다.

- Valkey 구독이 재연결되거나 재구독된 직후
- 사용자 WebSocket이 재연결된 직후
- 사용자가 채팅방을 다시 연 직후

각 조회는 사용자의 마지막 수신 메시지 ID 또는 방별 마지막 메시지 순번 이후를 기준으로 수행한다. 이미 전달된 메시지는 메시지 ID로 중복 제거한다.
메세지 브로커에 채팅의 본문을 담지 않는 이유는 채팅 메세지는 유실되면 안되는데 pub/sub은 구독이 없어지면 데이터가 버려지기 때문에 데이터 유실이 발생할 수 있어서 RDS에 저장합니다. 
 [Valkey Pub/Sub 전달 특성](https://valkey.io/topics/pubsub/)



## Transactional Outbox 문제 발생 

등장 배경 ) 하나의 업무 요청에서 DB변경과 메세지 브로커 발행 둘다 성공 해야하는데 둘 중 하나만 성공 가능할때 
문제 )DB와 메시지 브로커는 서로 다른 시스템이므로 일반적인 DB 트랜잭션 하나로 두 작업을 함께 커밋하거나 롤백할 수 없음.
```
Application
   ├─ Database에 UPDATE
   └─ Message Broker에 PUBLISH
   
   - 메세지브로커와 DB는 서로 독립적으로 실행됨.
   - DB를 먼저 update 경우
   - 메세지를 먼저 보내는 경우 , 두 작업을 동시에 실행해도 원자성은 생기지 않음
```

## Transactional Outbox도입
원본 테이블과 Outbox 테이블에 같은 트랜잭션으로 저장한 뒤 Relay가 Outbox 데이터를 읽어 이미 존재하는 메시지 브로커에 이벤트를 발행.
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/782fddcc-cd1a-47fc-8107-00b83209e20d" />

채팅 서버에 위에 내용을 적용 하면 
1. 사용자가 메세지 전송 
2. DB 트랜잭션 →원본테이블에 채팅 메세지 저장 →Outbox 테이블에 이벤트 저장 (원본 = 채팅 이력 , outbox = 이벤트 정보)
3. relay가 oubox를 읽어서 이벤트 조회
4. 기존 메세지 브로커에 publish
5. 채팅 서버가 채팅방에 연결된 사용자에세 websocket으로 전송
