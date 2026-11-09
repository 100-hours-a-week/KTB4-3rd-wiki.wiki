# CLOUD

- [1. EC2 + Docker Compose 기반 초기 배포 설계](Home#1-v1-인프라-설계와-컨테이너-환경-구축)

  <details open>
  <summary>1단계 상세 문서</summary>

  - [1. 요구사항 및 목표](001-팀-운영-구조와-실행-제약-가정)
  - [1.1. RPS 산정 과정](004-사용자-상황과-행동-기반-RPS-가정)
  - [2. CSP 및 서버 구성 요소](101-서버-구성)
  - [3. 배포 전략 및 컨테이너 구성](102-Docker-Compose-운영)
  - [4. Docker Compose 기반 배포 구조 설계](103-V1-아키텍쳐-설계)
  - [5. 예상 비용 및 현재 구조 한계](V1-Docker-Compose-구조의-한계-분석)

  </details>

- [2. CI(지속적 통합) 파이프라인 설계](2단계-CI%28지속적-통합%29-파이프라인-설계)

- [3. CD(지속적 배포) 파이프라인 설계](3단계-CD%28지속적-배포%29-파이프라인-설계)

- [4. 컨테이너 기반 서비스 확장 및 운영 자동화 설계](V2-서비스-확장-가정-및-V1의-한계-지점)

  <details>
  <summary>4단계 상세 문서</summary>

  - [V2 서비스 확장 가정 및 V1의 한계 지점](V2-서비스-확장-가정-및-V1의-한계-지점)
  - [V2 ECS 기반 전체 아키텍처 설계](V2-ECS-기반-전체-아키텍처-설계)
  - [V2 WebSocket 메시지 버스와 Redis 도입 설계](V2-WebSocket-메시지-버스와-Redis-도입-설계)
  - [ECS Task Auto Scaling 정책](ECS-Task-Auto-Scaling-정책)
  - [V2 DB 무중단 마이그레이션 설계](V2-DB-무중단-마이그레이션-설계)

  </details>

- [5. Kubernetes 기반 운영 플랫폼 설계](V3-Kubernetes-기반-운영-플랫폼-설계)

  <details open>
  <summary>5단계 상세 문서</summary>

  - [1. 서비스 및 조직 성장 규모 가정](V3-Kubernetes-기반-운영-플랫폼-설계#11-v3-mau-dau-성장)
  - [2. Kubernetes 도입 여부](V3-Kubernetes-기반-운영-플랫폼-설계#14-결론-v3-쿠버네티스-도입-결정)
  - [3. Kubernetes 아키텍처 설계](V3-Kubernetes-기반-운영-플랫폼-설계#3-amazon-eks-설계-클러스터-아키텍쳐)
  - [4. 네트워크 설계](V3-Kubernetes-기반-운영-플랫폼-설계#34-vpc서브넷-설계)
  - 5. 노드 설계 _(작성 예정)_
  - 6. 워크로드 운영 설계 _(작성 예정)_
  - 7. 트래픽 설계 _(작성 예정)_
  - 8. 배포 설계 _(작성 예정)_
  - 11. V3 RPS 산정 _(작성 예정)_

  </details>