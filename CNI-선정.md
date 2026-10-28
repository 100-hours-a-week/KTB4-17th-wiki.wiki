#### 네트워크 요구사항

| # | 네트워크 요구사항 | 이유 |
| --- | --- | --- |
| 1 | GPU LLM 접근 주체 제한 | 허가된 Workload만 GPU LLM에 접근하도록 제한하여 Pod 탈취 시 GPU 자원 악용 및 Lateral Movement 방지 |
| 2 | 민감정보 전송 구간 암호화 | 얼굴/영상 등 민감 데이터가 서비스 간 전달되는 과정에서 평문으로 노출되는 것을 방지 |
| 3 | Data Layer 접근 최소화 | DB, Redis 등 Data Layer에는 필요한 Workload만 접근하도록 제한하여 침해된 Pod의 Lateral Movement 방지 |
| 4 | Internet Egress 제한 | 침해된 Workload의 임의 외부 통신 및 데이터 유출 위험 감소 |
| 5 | 서비스 간 Default Deny + Allowlist | 기본적으로 서비스 간 통신을 차단하고 필요한 Dependency만 명시적으로 허용 |
| 6 | 실시간 트래픽 장애 격리 | Batch/AI Workload의 장애 및 부하가 Chat/API와 같은 실시간 서비스로 전파되는 것을 최소화 |
| 7 | GPU Inference 과부하 보호 | 특정 AI Workload가 과도한 요청을 발생시켜 제한된 GPU Capacity를 독점하는 상황 방지 |
| 8 | Network Flow 관측성 | NetworkPolicy 차단, 서비스 간 통신 실패 등 네트워크 장애 원인 추적 |

</aside>

# 4-1. CNI

## 1. Calico vs Cilium vs AWS VPC CNI

### 선택 기준

현재 EKS 환경의 CNI를 결정하기 위해 다음 세 가지 방식을 검토하였다.

- Calico
- Cilium
- AWS VPC CNI

AWS VPC CNI는 AWS VPC 및 EKS와 직접 통합된다는 명확한 장점이 존재한다.

따라서 먼저 범용 Kubernetes Networking Solution인 **Calico와 Cilium을 비교**하고,
그중 적합하다고 판단한 **Cilium과 AWS VPC CNI를 비교**하는 방식으로 검토하였다.

---

## Calico vs Cilium

Calico와 Cilium의 주요 차이 중 하나는
**Kubernetes Network를 처리하는 기술적 방식**이다.

### Calico

Calico는 Linux의 기존 Networking 기능을 적극적으로 활용한다.

대표적으로 다음과 같은 기술을 기반으로 네트워크를 구성한다.

- Linux Routing
- Netfilter
- iptables / nftables
- BGP
- VXLAN / IP-in-IP

Kubernetes의 Pod 및 NetworkPolicy 정보를
Linux Networking이 실제로 처리할 수 있는 Routing Rule 및 Packet Filtering Rule 등으로 구성하는 방식이다.

따라서 Linux Networking에 익숙하다면
장애 발생 시 기존 Linux Network 도구와 개념을 활용하여 문제를 추적할 수 있다는 장점이 있다.

### Cilium

Cilium은 Linux Kernel의 **eBPF**를 핵심 기술로 사용한다.

각 Node에서 실행되는 Cilium Agent가 Kernel에 eBPF Program을 로드하고,
BPF Map 등을 이용하여 Kubernetes의 네트워크 상태와 정책을 관리한다.

이를 통해 다음과 같은 기능을 제공한다.

- Pod Networking
- L3/L4 NetworkPolicy
- 일부 L7 Policy
- Service Load Balancing
- Network Observability

eBPF를 활용하기 때문에 기존 iptables 기반 Packet Processing을 줄이고
Kernel 수준에서 효율적으로 네트워크 처리를 수행할 수 있다는 장점이 있다.

또한 NetworkPolicy를 L3/L4뿐만 아니라
HTTP 등의 일부 L7 영역까지 확장할 수 있다는 장점이 있다.

### 장애 분석 측면

Calico는 기존 Linux Networking 기술을 활용하기 때문에
Routing, iptables, Netfilter 등에 익숙하다면 상대적으로 기존 Linux Network 지식을 활용하기 쉽다.

반면 Cilium은 장애 분석 과정에서 다음과 같은 추가적인 개념이 필요할 수 있다.

- eBPF
- BPF Map
- Cilium Agent
- Cilium Endpoint
- Hubble

따라서 Cilium은 상대적으로 추가적인 학습 곡선이 존재한다.

하지만 현재 팀에서는 Calico와 Cilium 모두 운영 경험이 없기 때문에
어느 방식을 선택하더라도 추가적인 학습이 필요한 상황이다.

따라서 학습 난이도만으로 Calico를 선택하기보다는
현재 요구사항을 더 폭넓게 충족할 수 있는지를 기준으로 판단하였다.

### 판단

| 비교 항목 | Calico | Cilium |
| --- | --- | --- |
| 주요 Network 처리 | Linux Routing / Netfilter | eBPF |
| L3/L4 NetworkPolicy | 지원 | 지원 |
| L7 Policy | 제한적 | 지원 |
| Network Observability | 제공 | Hubble 제공 |
| 기존 Linux Networking 활용 | 높음 | 상대적으로 낮음 |
| 추가 학습 요소 | BGP, Routing, iptables 등 | eBPF, BPF Map, Hubble 등 |

현재 필요한 세밀한 NetworkPolicy와 Observability까지 고려했을 때
**Calico보다 Cilium이 현재 요구사항에 더 적합하다고 판단하였다.**

따라서 이후 비교에서는 **Cilium과 AWS VPC CNI를 비교하였다.**

---

## 2. Cilium vs AWS VPC CNI

현재 서비스에서는 다음과 같은 네트워크 요구사항이 존재한다.

- Workload 간 접근 제어
- GPU Workload 접근 제한
- DB / Redis 접근 최소화
- Internet Egress 제한
- 서비스 간 Default Deny + Allowlist
- Network Flow Observability

이러한 요구사항만 고려하면
Cilium은 강력한 NetworkPolicy와 Hubble 기반 Observability를 함께 제공하기 때문에 장점이 있다.

특히 L3/L4뿐만 아니라 일부 L7 영역까지 Policy를 확장할 수 있어
Kubernetes 내부 네트워크 정책을 하나의 Networking Stack에서 관리할 수 있다.

### AWS VPC CNI

반면 현재 Kubernetes Cluster는 AWS EKS에서 운영되며,
다음과 같은 AWS Native Resource를 사용한다.

- RDS
- ElastiCache
- ALB
- 기타 VPC 내부 Resource

AWS VPC CNI는 Pod에 VPC의 IP Address를 직접 할당한다.

따라서 Pod가 별도의 Overlay Network 내부에 존재하는 것이 아니라
AWS VPC Network에 직접 연결되는 구조를 가져갈 수 있다.

이를 통해 다음과 같은 장점이 있다.

- Pod가 VPC IP를 직접 사용
- AWS VPC Routing 구조 활용
- RDS / ElastiCache 등 VPC Resource와 자연스럽게 통신
- AWS Networking 환경과 높은 통합성
- 별도의 Overlay Encapsulation 없이 통신 가능

현재 인프라 대부분이 AWS 환경에 존재하기 때문에
이러한 AWS Native Integration을 활용할 수 있다는 점을 큰 장점으로 판단하였다.

### 비교

| 비교 항목 | Cilium | AWS VPC CNI |
| --- | --- | --- |
| Pod Networking | eBPF 기반 | AWS VPC IP 직접 할당 |
| AWS VPC 통합 | 가능 | **Native** |
| Overlay 없이 VPC 통신 | 구성에 따라 가능 | **기본 구조** |
| L3/L4 NetworkPolicy | 지원 | 지원 가능 |
| L7 Policy | **지원** | CNI 자체 기능으로 제공하지 않음 |
| Network Observability | **Hubble** | 별도 Observability 구성 필요 |
| RDS / ElastiCache 연동 | 가능 | **VPC Network와 직접 통합** |
| EKS 운영 복잡도 | 추가 구성 요소 존재 | **EKS 기본 CNI로 운영 단순** |

Cilium은 NetworkPolicy 및 Observability 측면에서 강력하지만,
현재 서비스는 AWS 환경에 강하게 결합되어 있고
RDS, ElastiCache 등 VPC 내부 Resource를 적극적으로 사용하고 있다.

따라서 **Pod Networking 계층에서는 AWS VPC CNI를 사용하는 것이 현재 환경에 더 적합하다고 판단하였다.**

---

## 3. CNI만으로 모든 요구사항을 해결할 수 있는가?

네트워크 요구사항을 분석하면서
모든 요구사항을 CNI 하나에서 해결하려고 하는 것이 적절하지 않다고 판단하였다.

요구사항에는 서로 다른 계층의 문제가 포함되어 있기 때문이다.

예를 들어 다음 요구사항은 주로 **L3/L4 Network 접근 제어 문제**이다.

- GPU LLM 접근 주체 제한
- DB / Redis 접근 최소화
- Internet Egress 제한
- 서비스 간 Default Deny + Allowlist

반면 다음 요구사항은 단순한 Pod Network 연결 이상의 기능이 필요하다.

- 서비스 간 통신 암호화
- 요청 단위 제어
- Rate Limit
- Retry / Timeout
- Circuit Breaker
- 서비스 간 Traffic Observability

따라서 하나의 CNI에 모든 기능을 집중시키기보다
**CNI와 Service Mesh의 책임을 분리**하는 방향으로 설계하였다.

---

## 4. AWS VPC CNI + Service Mesh

최종적으로 다음과 같이 역할을 분리한다.

### AWS VPC CNI

Pod Network와 L3/L4 수준의 네트워크 연결 및 접근 제어를 담당한다.

- Pod VPC IP 할당
- VPC Routing
- AWS Resource와의 통신
- Kubernetes NetworkPolicy 기반 접근 제어
- GPU / DB / Redis 접근 주체 제한
- Default Deny + Allowlist
- Egress 접근 제어

### Istio

Service 간 L7 Traffic Policy와 보안 기능을 담당한다.

- Service-to-Service mTLS
- 서비스 간 통신 암호화
- 요청 단위 Traffic Policy
- Rate Limit 구성
- Retry
- Timeout
- Circuit Breaker
- 서비스 간 Traffic Observability

따라서 전체 네트워크 구조는 다음과 같이 구성한다.

                    EKS
                     │
          ┌──────────┴──────────┐
          │                     │
    AWS VPC CNI               Istio
          │                     │
    Pod VPC IP             Service mTLS
    VPC Routing            L7 Traffic Policy
    AWS Resource 통신       Rate Limit
    NetworkPolicy          Retry / Timeout
    L3/L4 접근 제어         Circuit Breaker
                           Traffic Observability

---

## 5. 네트워크 요구사항 매핑

각 네트워크 요구사항을 실제 구성 요소에 다음과 같이 매핑한다.

| # | 요구사항 | 주요 담당 |
| --- | --- | --- |
| 1 | GPU LLM 접근 주체 제한 | NetworkPolicy |
| 2 | 민감정보 전송 구간 암호화 | Istio mTLS |
| 3 | DB/Redis 접근 최소화 | NetworkPolicy + AWS Network Control |
| 4 | Internet Egress 제한 | NetworkPolicy / VPC Egress Control |
| 5 | 서비스 간 Default Deny + Allowlist | NetworkPolicy |
| 6 | 실시간 트래픽 장애 격리 | Istio Timeout / Circuit Breaker + Kubernetes Resource Isolation |
| 7 | GPU Inference 과부하 보호 | Istio Traffic Policy / Rate Limit + GPU Workload Scaling |
| 8 | Network Flow 관측성 | VPC / Kubernetes / Istio Observability |

---

## 최종 선택

**AWS VPC CNI + Istio Service Mesh를 사용한다.**

AWS VPC CNI를 통해 EKS와 AWS VPC가 제공하는 Native Networking 구조를 활용하고,
RDS, ElastiCache 등 기존 AWS Resource와의 연결성을 단순하게 유지한다.

동시에 CNI가 담당하기 어려운 L7 수준의 Traffic Policy,
서비스 간 암호화, Rate Limit, Timeout, Retry, Circuit Breaker 등의 기능은
Istio Service Mesh에서 담당하도록 역할을 분리한다.

최종적인 책임 범위는 다음과 같다.

AWS VPC CNI
→ "어떤 Workload가 어떤 Network Endpoint에 접근할 수 있는가"

Istio
→ "허용된 Service 간 요청을 어떤 정책으로 전달하고 보호할 것인가"

이를 통해 특정 Networking Solution 하나에 모든 요구사항을 집중시키지 않고,
**AWS VPC Networking과 Service Mesh의 역할을 분리하여 각 계층의 요구사항을 처리한다.**

# 4-2. Ingress vs Gateway

현재 외부 → 내부로 흐르는 네트워크 트래픽의 요구사항은 다음과 같다

- Path 기반 Routing
- 외부 Rate Limit
- 요청 크기 제한
- TLS 종료

위와 같은 요구사항은 Ingress로 충분히 처리가 가능하다.