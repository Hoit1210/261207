# 참조 아키텍처 도식

```mermaid
flowchart LR
    User["사용자"]
    Route53["Route 53"]
    CloudFront["CloudFront"]
    S3["S3 버킷"]

    subgraph VPC["VPC"]
        subgraph PublicSubnet["퍼블릭 서브넷"]
            ALB["Application Load Balancer (ALB)"]
        end

        subgraph PrivateWebSubnet["프라이빗 웹 서브넷"]
            EC2A["EC2 웹 서버 A"]
            EC2B["EC2 웹 서버 B"]
        end

        subgraph PrivateDBSubnet["프라이빗 DB 서브넷"]
            Primary["RDS 주 DB"]
            Standby["RDS 대기 DB"]
        end
    end

    User -->|DNS 조회| Route53
    User -->|정적 파일 요청| CloudFront
    CloudFront -->|정적 파일 조회| S3
    User -->|HTTPS 요청| ALB
    ALB -->|HTTPS 요청 전달| EC2A
    ALB -->|HTTPS 요청 전달| EC2B
    EC2A -->|읽기·쓰기| Primary
    EC2B -->|읽기·쓰기| Primary
    Primary -. 동기 복제 .-> Standby
```
