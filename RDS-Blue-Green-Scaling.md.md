# Blue-Green 확장 동작
<img width="574" height="381" alt="스크린샷 2026-09-16 오후 10 15 05 복사본 2" src="https://github.com/user-attachments/assets/4bb87e84-9224-4925-83f9-51e1d103320f" />


## 동작 방식

1. 기존(Blue) 인스턴스를 복제해 더 큰 사양의 Green 환경을 생성한다.
2. Green이 Blue를 복제하며 동기화되는 동안 Blue는 정상 서비스한다.
3. 검증 후 전환 시 Blue의 쓰기를 잠깐 멈추고 Green이 최신 상태를 따라잡으면, Green이 Blue의 엔드포인트를 넘겨받는다. 애플리케이션은 엔드포인트를 바꾸지 않아도 된다.

전환 시 Read는 중단 없이 계속되고 Write만 약 30초 중단되며 전체 전환은 1~2분 내에 끝난다.



## 채택 근거

- **일회성·예측 가능한 확장**: 단일 인스턴스가 이미 피크를 감당하므로 확장은 트래픽이 사이징을 넘어서는 시점의 일회성 작업이다. 피크가 오후 8~10시로 명확해 트래픽이 바닥인 새벽에 예약 전환할 수 있어 전환 다운타임의 영향 사용자를 0에 가깝게 줄일 수 있다.
- **낮은 전환 비용**: Read는 중단 없이 유지되고 Write만 약 30초 중단되며, Green이 Blue의 엔드포인트를 넘겨받아 애플리케이션 설정 변경이 필요 없다.
- **안전한 전환**: Green 환경을 미리 띄워 검증한 뒤 전환하므로, 문제가 확인되면 전환 전에 중단할 수 있다.
- **관리형 운영**: RDS가 복제·동기화·엔드포인트 전환을 관리형으로 처리해 직접 운영 부담이 적다.

## 참고 자료

- [[AWS RDS Blue-Green Deployments — 전환(Switchover) 공식 문서](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-switching.html#blue-green-deployments-switching-actions)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-switching.html#blue-green-deployments-switching-actions)
- [[LG ThinQ 적용 사례 (영상)](https://www.youtube.com/watch?v=H0kJvLAEcrQ&t=433s)](https://www.youtube.com/watch?v=H0kJvLAEcrQ&t=433s) — Read는 중단 없이 계속되고 Write만 약 30초 중단, 전체 전환 1~2분 (위 "동작 방식"의 다운타임 근거)
- [[CRED의 Amazon RDS Blue-Green 대규모 활용 사례 (AWS 블로그)](https://aws.amazon.com/ko/blogs/database/how-cred-uses-amazon-rds-blue-green-deployments-at-scale/)](https://aws.amazon.com/ko/blogs/database/how-cred-uses-amazon-rds-blue-green-deployments-at-scale/)
- [[Lambda + EventBridge로 예약 기동/종료 구현 사례](https://wikidocs.net/397337)](https://wikidocs.net/397337) — 새벽 예약 전환 스케줄링 참고