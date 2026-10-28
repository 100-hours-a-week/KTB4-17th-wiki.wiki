# EKS 컴퓨팅 방식 선정

EKS에서 워크로드를 실행하는 방식으로 **일반 EKS(EC2 Worker Node)**, **EKS Fargate**, **EKS Auto Mode**를 비교하였다.

현재 서비스는 향후 **GPU 기반 LLM 추론 서버를 AWS 환경으로 이전할 계획**이 있으며,
기존에 사용하고 있는 **AWS Load Balancer Controller, VPC CNI 등의 네트워크 구성을 직접 설계·운영**할 필요가 있다.

이를 기준으로 각 방식을 비교하였다.

---

## 1. 일반 EKS (EC2 Worker Node)

### 사용 이유

- **EKS의 Managed Control Plane을 활용할 수 있다.**
  - Kubernetes Control Plane을 AWS에서 관리하므로 Control Plane의 설치, 운영, 고가용성 구성에 대한 부담을 줄일 수 있다.
  - 인프라 운영 시 Control Plane보다 실제 워크로드가 실행되는 Worker Node의 안정성 및 운영에 집중할 수 있다.

- **GPU 워크로드를 실행할 수 있다.**
  - GPU가 탑재된 EC2 Instance를 Worker Node로 구성할 수 있다.
  - 현재 RunPod에서 운영 중인 LLM 추론 서버를 향후 AWS GPU Instance로 이전할 수 있다.

- **Worker Node 및 Kubernetes 구성 요소에 대한 제어권을 유지할 수 있다.**
  - Node Group, Instance Type, Scaling 정책 등을 직접 설계할 수 있다.
  - AWS Load Balancer Controller, VPC CNI 등 현재 설계한 Kubernetes 구성 요소를 직접 운영하고 관찰할 수 있다.

### 선정

현재 서비스는 향후 **GPU 기반 LLM 추론 서버를 AWS로 이전할 가능성**이 있으며,
네트워크 및 Worker Node 구성에 대한 직접적인 제어와 관찰이 필요하다.

따라서 **EKS Managed Control Plane + EC2 Worker Node 방식**을 사용한다.

---

## 2. EKS Fargate

EKS Fargate는 EC2 Worker Node를 직접 구성하지 않고,
Pod마다 격리된 서버리스 컴퓨팅 환경을 자동으로 할당하여
Worker Node의 프로비저닝 및 운영 부담을 줄일 수 있는 방식이다.

### 미사용 이유 — GPU 워크로드 지원 불가

현재 LLM 추론 서버는 RunPod에서 운영하고 있으나 비용 부담이 존재하며,
보유하고 있는 AWS Credit을 활용하여 향후 AWS 환경으로 이전할 계획이 있다.

하지만 EKS Fargate는 GPU 워크로드를 지원하지 않는다.

따라서 GPU 기반 LLM 추론 서버를 운영하기 위해서는 결국 별도의 EC2 GPU Worker Node를 구성해야 한다.

즉,

EKS Fargate
→ 일반 애플리케이션 Pod 운영

EC2 GPU Worker Node
→ LLM 추론 Pod 운영

과 같이 두 종류의 컴퓨팅 환경을 함께 운영해야 한다.

이 경우 Worker Node 운영을 제거한다는 Fargate의 핵심 장점이 감소하며,
오히려 Fargate와 EC2 Node를 동시에 관리해야 하는 운영 복잡도가 추가된다.

따라서 현재 서비스에서는 **EKS Fargate를 사용하지 않는다.**

> 참고: AWS EKS Fargate 공식 문서  
> https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/fargate.html

---

## 3. EKS Auto Mode

EKS Auto Mode는 EKS의 Managed Control Plane뿐만 아니라
클러스터의 컴퓨팅, Auto Scaling, 로드 밸런싱, 스토리지 등
주요 Kubernetes 인프라 구성 요소의 운영 및 유지 관리까지 AWS가 자동화하는 방식이다.

예를 들어 기존 EKS 환경에서 직접 설치·운영해야 하는 일부 구성 요소의 역할을
EKS Auto Mode가 AWS 관리 영역에서 제공한다.

- Node Provisioning / Auto Scaling
- Load Balancing
- Pod Networking
- Block Storage

이를 통해 Kubernetes 인프라 구성 요소의 설치, 업그레이드 및 유지 관리 부담을 줄일 수 있다.

### 미사용 이유 — 현재 서비스에서 관리 부담 감소 효과가 크지 않음

현재 서비스에서 사용하고 있는 주요 구성 요소는 다음과 같다.

- AWS Load Balancer Controller
- AWS VPC CNI
- ALB
- EC2 Worker Node

Auto Mode를 사용하면 이러한 Kubernetes 인프라 구성 요소 중 일부를
AWS 관리 영역으로 이전하여 운영 부담을 줄일 수 있다.

하지만 AWS Load Balancer Controller나 VPC CNI는
초기 설치 및 버전 업그레이드를 제외하면 지속적으로 변경하거나 관리해야 하는 요소가 아니다.

또한 애플리케이션의 실제 트래픽 정책 및 Kubernetes Resource는 여전히 직접 관리해야 한다.

예:

- Service
- Gateway / Ingress
- HTTPRoute
- NetworkPolicy
- 애플리케이션별 Scaling 정책
- Namespace / ResourceQuota
- Pod Resource Request / Limit

따라서 Auto Mode를 도입하더라도
현재 서비스에서 실질적으로 제거되는 운영 부담이 크지 않다고 판단하였다.

### 장애 분석 및 관찰성 측면

EKS Auto Mode에서는 일부 핵심 구성 요소가 클러스터 외부의 AWS 관리 영역에서 실행된다.

따라서 직접 관리하는 EKS 환경과 비교하면
해당 구성 요소의 내부 로그나 동작을 동일한 수준으로 관찰하기 어렵다.

AWS 공식 Best Practices에서도 다음과 같이 설명한다.

> EKS Auto Mode를 사용하면 AWS Load Balancer Controller 및
> Karpenter와 같은 많은 구성 요소가 클러스터 외부에서 관리되므로
> 자체 관리 시 사용되는 로그를 동일하게 볼 수 없다.

현재 프로젝트에서는 Kubernetes 네트워크 및 인프라 구성 요소의
동작을 직접 관찰하고 장애 원인을 분석하는 것이 중요하므로,
이러한 추상화가 오히려 장애 분석 과정에서 제약이 될 수 있다고 판단하였다.

### Storage 측면

현재 서비스의 주요 데이터 저장소는 Kubernetes Cluster 외부에 존재한다.

따라서 EKS Auto Mode가 제공하는 Storage 관리 자동화 역시
현재 아키텍처에서는 큰 운영상 이점이 없다.

결과적으로 Auto Mode를 통해 감소하는 관리 포인트보다
직접 제어 및 관찰할 수 있는 범위가 줄어드는 단점이 더 크다고 판단하여
**EKS Auto Mode를 사용하지 않는다.**

> 참고: AWS EKS Auto Mode Best Practices  
> https://docs.aws.amazon.com/eks/latest/best-practices/automode.html

---

## 최종 선택

| 방식 | 장점 | 현재 서비스에서의 문제 | 선택 |
| --- | --- | --- | --- |
| **EKS + EC2 Worker Node** | GPU 지원, 높은 제어권, Managed Control Plane | Worker Node 직접 운영 필요 | **선택** |
| **EKS Fargate** | Worker Node 운영 부담 감소 | GPU 미지원으로 별도 EC2 GPU Node 필요 | 미선택 |
| **EKS Auto Mode** | Node/Network/LB/Storage 관리 자동화 | 현재 서비스에서 관리 부담 감소 효과가 제한적이며 관찰·제어 범위 감소 | 미선택 |

**최종적으로 EKS Managed Control Plane + EC2 Worker Node 방식을 선택한다.**

Control Plane의 운영 부담은 EKS를 통해 AWS에 위임하면서,
GPU Worker Node를 포함한 컴퓨팅 환경과 네트워크 구성 요소에 대한
직접적인 제어 및 관찰 가능성을 유지할 수 있기 때문이다.