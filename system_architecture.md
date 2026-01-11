# 시스템 아키텍처 (System Architecture)

## 1. 개요 (Overview)
본 문서는 프로젝트의 전체 시스템 아키텍처를 기술합니다. 클라이언트(Client)와 프론트엔드(Next.js), 그리고 백엔드(Nest.js) 및 데이터베이스 간의 상호작용과 인프라 구성을 다룹니다.
초기 개발 단계에서는 단일 Nest.js 서버로 시작하여 성능 측정 후 2개의 Active-Active 구성을 목표로 합니다.

## 2. 아키텍처 다이어그램 (Architecture Diagram)

![System Architecture](./assets/system_architecture.png)

## 3. 상세 구성 요소 (Component Details)

### 3.1. Frontend Layer
- **Client**: 웹 브라우저를 통한 사용자 접근.
- **Vercel (Next.js)**:
  - 프론트엔드 애플리케이션 호스팅 및 배포.
  - SSR(Server-Side Rendering) 및 정적 파일 서빙.
  - 클라이언트의 요청을 받아 백엔드 API로 전달.

### 3.2. Backend Infrastructure (VPC)
백엔드 시스템은 VPC(Virtual Private Cloud) 내부에 구성되어 보안성을 강화합니다.

#### **Network Structure**
- **Public Subnet**: 외부(Vercel)와 통신 가능한 영역.
  - **Docker on Server**: 모든 백엔드 서비스가 컨테이너 기반으로 실행됩니다.
  - **Server Spec**:
    - **CPU**: 2 Cores
    - **Memory**: 4GB
- **Private Subnet**: 외부 접근이 차단된 내부 네트워크 영역.
  - **Database**: Nest.js 서버에서만 접근 가능하도록 격리.

### 3.3. Application Server (Docker)
서버 리소스(2 Core, 4GB RAM)를 효율적으로 활용하기 위해 Docker 컨테이너로 서비스를 구성합니다.

- **Nginx (Load Balancer & Reverse Proxy)**
  - 외부(Vercel)의 요청을 수신하는 진입점.
  - **Load Balancing**: 두 개의 Nest.js 인스턴스로 트래픽 분산 (Round Robin 등).
  - SSL/TLS Termination 및 보안 설정 담당.

- **Nest.js Server (Active-Active)**
  - **구성**: Nest.js 1, Nest.js 2 (총 2개 인스턴스).
  - **역할**: 비즈니스 로직 처리 및 DB 접근.
  - **확장 전략 (Scaling Strategy)**:
    1.  **Phase 1 (초기 개발)**: 단일 Nest.js 인스턴스로 개발 및 기능 구현.
    2.  **Phase 2 (성능 최적화)**: `Artillery` 등을 활용한 부하 테스트 및 병목 구간 개선.
    3.  **Phase 3 (Scale-out)**: 최적화 완료 후 2개의 인스턴스로 확장하여 Active-Active 구성, 고가용성 및 처리량 증대.

### 3.4. Data Layer
- **Database**:
  - Private Subnet에 위치하여 외부 공격으로부터 보호.
  - Nest.js 인스턴스들의 데이터 저장소 역할.

## 4. 인프라 및 배포 전략 (Deployment Strategy)
- **Containerization**: Docker Compose를 활용하여 Nginx 및 Nest.js 인스턴스 오케스트레이션.
- **CI/CD**: GitHub Actions 등을 통해 Vercel(Frontend) 및 NCP/AWS Server(Backend)로 자동 배포 파이프라인 구축 예정.
- **Monitoring**: 제한된 리소스(4GB RAM) 내에서 운영되므로, 메모리 누수 및 CPU 점유율에 대한 지속적인 모니터링 필수 (PM2, Docker Stats 등 활용 보완).
