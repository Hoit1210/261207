# 참조 아키텍처 도식

## Amazon EKS 기반 Kubernetes 아키텍처

```mermaid
flowchart LR
    User["사용자"]
    Route53["Route 53"]
    CloudFront["CloudFront"]
    S3["S3 버킷"]

    subgraph EKSControl["Amazon EKS - AWS 관리형 Control Plane"]
        Ingress["Ingress (ALB / IP target)"]
        Service["Service (ClusterIP)"]
        Deployment["Deployment (replicas: 2)"]
    end

    subgraph VPC["VPC"]
        subgraph PublicSubnet["퍼블릭 서브넷 (AZ A/B)"]
            ALB["Application Load Balancer (ALB)"]
        end

        subgraph PrivateApp["프라이빗 애플리케이션 서브넷"]
            subgraph AZA["AZ A - 프라이빗 서브넷"]
                subgraph NodeA["EKS EC2 워커 노드 A"]
                    PodA["웹 애플리케이션 Pod A"]
                    Controller["AWS Load Balancer Controller"]
                end
            end

            subgraph AZB["AZ B - 프라이빗 서브넷"]
                subgraph NodeB["EKS EC2 워커 노드 B"]
                    PodB["웹 애플리케이션 Pod B"]
                end
            end
        end

        subgraph PrivateDB["프라이빗 DB 서브넷"]
            subgraph DBA["AZ A - DB 서브넷"]
                Primary["RDS 주 DB"]
            end
            subgraph DBB["AZ B - DB 서브넷"]
                Standby["RDS 대기 DB"]
            end
        end
    end

    User -->|DNS 조회| Route53
    User -->|정적 파일 요청| CloudFront
    CloudFront -->|정적 파일 조회| S3
    User -->|HTTPS 요청| ALB
    ALB -->|HTTPS 요청 전달 - Pod IP| PodA
    ALB -->|HTTPS 요청 전달 - Pod IP| PodB

    Controller -. Ingress 감시 .-> Ingress
    Controller -. ALB 생성 및 대상 등록 .-> ALB
    Ingress -. 백엔드 Service 지정 .-> Service
    Service -. 셀렉터로 연결 .-> PodA
    Service -. 셀렉터로 연결 .-> PodB
    Deployment -. Pod 관리 .-> PodA
    Deployment -. Pod 관리 .-> PodB

    PodA -->|읽기·쓰기| Primary
    PodB -->|읽기·쓰기| Primary
    Primary -. 동기 복제 .-> Standby
```

### 설계 설명

- Route 53, CloudFront, S3 및 RDS Multi-AZ 구성은 유지한다.
- 기존 EC2 웹 서버를 EKS의 EC2 워커 노드에서 실행되는 웹 애플리케이션 Pod로 변경한다. Deployment는 Pod 2개를 관리하며, Pod의 AZ 분산을 위해 topology spread constraints 등을 설정한다.
- Ingress와 ClusterIP Service는 Kubernetes의 논리적 리소스이며, AWS Load Balancer Controller가 ALB와 대상 그룹을 구성한다.
- ALB는 IP target 모드(`alb.ingress.kubernetes.io/target-type: ip`)를 사용하여 Pod IP로 직접 요청을 전달한다. 기존 HTTPS 경로를 유지하기 위해 백엔드 프로토콜도 HTTPS로 설정하고 Pod에서 TLS를 처리하도록 설계한다.
- 실선은 요청 및 DB 접근 경로, 점선은 Kubernetes 리소스 관리 관계 및 RDS 동기 복제를 나타낸다.
- [AWS EKS ALB Ingress 공식 문서](https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/alb-ingress.html)
