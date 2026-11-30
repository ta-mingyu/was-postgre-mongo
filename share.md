# Technical Architect (TA) 업무 정리 및 육아휴직 인수인계 명세서

## 기본 정보
* **육아휴직 기간**: 2027. 01. 11 ~ 2027. 12. 31
* **문서 목적**: 기구축 아키텍처 및 수행 업무(As-Is) 정리, 2027년 대체 인력 수행 과업(To-Be) 정의

---

## Part 1. 기구축 및 수행 완료 업무 (2026년 수행 내역)

### 1. 통합 DevOps K8s 클러스터 및 GitOps 배포 환경 구축
* **클러스터 및 배포 파이프라인 구축**
  * Kubernetes 클러스터 기반 **GitLab**(단일 진실 공급원 및 중앙 CI/CD 템플릿), **GitLab Runner**, **Harbor**(프라이빗 컨테이너 레지스트리), **ArgoCD**(선언적 GitOps 배포)를 연계한 전사 표준 CI/CD 환경 구축
* **영구 스토리지 구성 및 마이그레이션**
  * 클러스터 내 주요 애플리케이션 및 DB 데이터를 `pg_dump` 등을 활용해 K8s 영구 볼륨(PVC) 환경으로 무손실 마이그레이션 완료
* **Keycloak 기반 통합 인증(SSO) 구축**
  * OIDC 프로토콜 기반으로 통합 DevOps 도구(GitLab, Harbor, ArgoCD 등)의 계정 및 접근 권한을 일원화하는 SSO 인증 체계 구축

### 2. Zeus DB (PostgreSQL + PgPool-II) 이중화(HA) 아키텍처 구축
* **PgPool-II 및 PostgreSQL 계층별 이중화 구성**
  * **PgPool-II 계층**: Active(Leader)-Standby 2노드 구성 및 **Watchdog** 기반 가상 IP(VIP) 바인딩으로 단일 장애점(SPOF) 제거, 쿼럼(Quorum) 제어를 통한 Split-Brain 방지
  * **PostgreSQL 계층**: Primary-Standby 스트리밍 복제(Streaming Replication) 구성 및 PgPool 헬스체크 연동을 통한 자동 Failover 구현
* **연결 무결성 및 배포 자동화**
  * 상위 WAS - 미들웨어(PgPool-II) - 하위 DB(PostgreSQL) 구간 타임아웃 캐스케이드(Timeout Cascade) 정밀 튜닝
  * DB 권한/인증 연동 표준화 및 Helm 차트 기반 K8s `initContainer` 스키마 초기화 로직 설계

### 3. 클라우드-엣지(KubeEdge + EdgeMesh) 하이브리드 인프라 구축
* **KubeEdge 클러스터 연동**
  * 중앙 클라우드(**CloudCore**)와 현장 엣지 노드/데스크톱(**EdgeCore**) 간 웹소켓 보안 터널링(`CloudStream` 포트 10003 등) 구성
  * 엣지 노드의 물리적 리소스 제약을 고려한 Kubelet 이미지 GC(Garbage Collection) 임계치 최적화
* **EdgeMesh 기반 네트워크 및 DNS 통합**
  * 클라우드-엣지 간 사설망 통신을 위해 EdgeMesh Agent(`subNet` ClusterIP 대역 매핑, `relayNodes` 사설 IP 바인딩) 및 **edgeDNS**(`svc.cluster.local` 도메인 통신) 구성
  * **Istio** 서비스 메시와 연계한 트래픽 라우팅 및 ArgoCD 기반 엣지 Fleet 배포 체계 마련

### 4. 실시간 CDC 파이프라인 구축 및 데이터 레이크하우스 사전 설계
* **이기종 DB 실시간 CDC 연동**
  * **Debezium** 및 **Kafka Connect**를 이용해 **IBM DB2**(전용 C UDF 확장 모듈 `asncdc.c` 직접 컴파일 및 적용), **PostgreSQL**, **MongoDB**, **MariaDB**의 실시간 변경 데이터 캡처(CDC) 파이프라인 구축
* **데이터 레이크하우스 아키텍처 사전 설계**
  * 캐시(현금), 주차, EV(전기차), 키오스크 등 사업부별 데이터를 통합하기 위한 **S3 호환 하이브리드 NAS + Apache Iceberg** 기반 하드웨어 사이징 및 소프트웨어 스택 정의

### 5. 전사 인프라 성능 튜닝 및 기술 거버넌스 수립
* **전사 Web/WAS/DB 성능 튜닝 표준화**
  * **Apache HTTPD**(MPM Event 파라미터, `ServerLimit` 등), **Apache Tomcat**(Thread Pool, JVM Heap), **PostgreSQL/MongoDB** 최적화 가이드를 수립하여 전사 배포
* **개발·배포 표준 프로세스 정립 및 ITGC 감사 대응 자동화**
  * 전사 IT 개발·형상관리 표준 업무 프로세스 정립 및 프로젝트 통합 관리 체계 설계
  * 프로젝트 통합 관리 시스템 내 **GitLab API**를 활용한 프로젝트 변경 이력 관리 및 계정 접속 기록 자동화 구현(ITGC 감사 대응용)

---

## Part 2. 2027년 예정 업무 (휴직 기간 중 대체자 수행 과업)

### A. 2027년 메인 구축 및 고도화 과제 (Project)

#### 1. [메인] 전사 데이터 레이크하우스(Data Lakehouse) 상세 설계 및 본 구축
* 2026년에 사전 설계 및 사이징해 둔 **S3 호환 하이브리드 NAS 스토리지**와 **Apache Iceberg** 테이블 포맷 아키텍처를 바탕으로 물리/논리 인프라 본 구축 수행
* **연구소 공통 Kafka 클러스터**와 연동하여 각 사업부(캐시, 주차, EV, 키오스크 등)의 원천 데이터를 실시간 수집·적재·카탈로그화하는 ELT 파이프라인 확장 및 전사 데이터 분석(Data Lakehouse) 기반 완성

#### 2. [메인] 연구소 공통 Kafka 클러스터(Multi-Tenancy) 및 CDC 기반 In-House DR 구축
* **연구소 공통 멀티테넌시(Multi-Tenancy) Kafka 클러스터 설계 및 구축**: 각 사업부 및 도메인(캐시, 주차, EV, 키오스크 등)이 단일 클러스터를 안전하게 공유할 수 있도록 Topic 네이밍 표준화, 테넌트별 접근 제어(ACL/인증), 리소스 쿼터(Throughput/Request Quota) 격리 아키텍처 구현
* **CDC 기반 실시간 In-House DR(재해복구) 확장 구축**: 공통 Kafka 클러스터와 **Debezium + Kafka Connect** 기반 CDC 파이프라인(DB2, PostgreSQL, MongoDB, MariaDB 등)을 연동하여 전사 표준 **In-House DR 아키텍처** 완성
* **DR 운영 및 복구 체계 확립**: 테넌트 간 트래픽 간섭(Noisy Neighbor) 방지 및 복제 지연(Lag) 최소화, 데이터 정합성 검증, 운영 DB 장애 시 DR DB로의 전환(Switchover/Failover) 및 복구(Failback) 절차 수립·모의 훈련

#### 3. Non-Kubernetes 환경을 위한 표준 CD 파이프라인(GoCD) 구축
* **GoCD 기반 배포 아키텍처 설계 및 구축**: ArgoCD로 커버할 수 없는 Non-K8s 환경(On-Premise 베어메탈, 일반 VM, 레거시 Web/WAS 서버 등)을 목적지로 하는 배포 자동화를 위해 **GoCD**(Server/Agent) 도입 및 구축
* **통합 DevOps 생태계 연동 (Two-Track 배포 체계 완성)**: 기구축된 **GitLab**(CI 빌드 및 아티팩트 생성), **Keycloak**(OIDC 기반 SSO 인증)과 GoCD를 연동하여, **K8s 환경(ArgoCD)**과 **Non-K8s 환경(GoCD)**을 아우르는 전사 표준 CD 체계 완성
* **배포 파이프라인 표준화**: 복잡한 의존성을 가진 레거시/일반 서버군의 순차·병렬 배포 워크플로우(Value Stream Map) 구성, 배포 승인 절차 및 장애 시 롤백(Rollback) 자동화 구현

#### 4. 클라우드/엣지 통합 모니터링 고도화 및 ITGC 자동화 안착
* **통합 모니터링 대시보드 구축**: 통합 DevOps 클러스터 및 엣지 노드의 리소스/트래픽 지표를 수집하기 위한 **Prometheus + Grafana** 기반 모니터링 체계 완성
* **표준 프로세스 및 ITGC 자동화 유지관리**: 기수립된 전사 개발·배포 표준 프로세스와 프로젝트 통합 관리 시스템(GitLab API 기반 변경 이력 및 접속 기록 자동화)의 현업 안착 및 유지보수

---

### B. 기구축 인프라 운영·유지보수 및 관리 과업 (Operation)

#### 1. 통합 DevOps K8s 클러스터 운영 및 유지보수
* **데브옵스 툴체인 상시 관리**: 클러스터 내 구동 중인 **GitLab, GitLab Runner, Harbor, ArgoCD**의 Pod 상태, PVC 스토리지 용량, 네트워크(Istio/Ingress) 모니터링 및 트러블슈팅
* **CI/CD 표준 템플릿 기술 지원**: 각 개발팀이 GitLab 중앙 CI/CD 템플릿과 ArgoCD GitOps 파이프라인을 통해 원활하게 빌드·배포할 수 있도록 지원
* **KubeEdge & EdgeMesh 엣지 환경 유지보수**: 현장 엣지 노드(EdgeCore)와 CloudCore 간 터널링 및 EdgeMesh 통신 상태 점검, 네트워크 순단 시 자율 복구 확인 및 엣지 배포 관리

#### 2. Zeus DB (PostgreSQL + PgPool-II 이중화) 운영 및 관리
* **고가용성(HA) 상태 감시 및 장애 대응**
  * PgPool-II Active-Standby 노드 상태 및 Watchdog **VIP 정상 바인딩** 여부 상시 점검
  * Primary DB 장애로 인한 Failover 발생 시, 원인 분석 후 구 Primary 노드를 Standby로 재투입(`pcp_recovery_node` 등)하고 스트리밍 복제 정상화
* **DB 상시 운영 관리**
  * DB 계정/권한 및 PgPool 인증 설정 관리, WAS-PgPool-DB 구간 커넥션 풀링 모니터링, 정기 백업(`pg_dump` 등) 및 복구 점검

#### 3. 통합 DevOps 계정 및 인증(Keycloak) 관리
* **통합 SSO 운영**: Keycloak(OIDC)을 통한 전사 개발자 및 운영자 계정 라이프사이클(생성, 권한 변경, 퇴사자 회수) 및 그룹/Role 정책 관리
* **연동 유지보수**: GitLab, Harbor, ArgoCD 등 기존 연동 시스템의 인증 토큰/세션 이슈 대응 및 신규 도입 도구에 대한 SSO 추가 연동

#### 4. Software 버전 관리 및 업그레이드
* **코어 솔루션 버전 호환성 관리**: GitLab, Harbor, ArgoCD, Keycloak, Kubernetes/KubeEdge, PostgreSQL/PgPool-II, Debezium/Kafka 등 핵심 인프라 소프트웨어의 버전 매트릭스 관리
* **정기 패치 및 업그레이드 수행**: 보안 취약점 패치 및 마이너/메이저 버전 업그레이드 시, 사전 데이터 백업 → 테스트 검증 → 본 작업 → 롤백 플랜 준비 절차 수행

#### 5. 전사 서버 튜닝 가이드 및 아키텍처 기술 지원
* 기배포된 **Web(Apache HTTPD) / WAS(Tomcat) / DB(PostgreSQL, MongoDB) 튜닝 가이드라인**을 바탕으로, 2027년 신규 구축 및 증설 서버의 리소스 사이징 및 성능 트러블슈팅 지원

---

## Part 3. 한눈에 보는 요약표 (보고 및 공유용)

| 구분 | 카테고리 | 핵심 대상 시스템 / 기술 스택 | 2026년 수행 상태 (As-Is) | 2027년 대체자 과업 (To-Be) |
| :--- | :--- | :--- | :--- | :--- |
| **구축 (Project)** | **데이터 레이크하우스** | S3 하이브리드 NAS, Apache Iceberg | 하드웨어 사이징 및 아키텍처 사전 설계 | 상세 설계 및 전사 도메인 데이터 통합 본 구축 |
| **구축 (Project)** | **In-House DR 구축** | Debezium, Kafka Connect, DB2(UDF) 등 | 이기종 DB 실시간 CDC 파이프라인 구축 | CDC 기반 실시간 In-House DR 구축 및 전환 체계 확립 |
| **구축 (Project)** | **Non-K8s CD 구축** | GoCD, GitLab, VM/Bare-metal | K8s 환경 전용 배포(ArgoCD) 체계 구축 완료 | Non-K8s(일반 서버/VM) 목적지 배포를 위한 GoCD 구축 및 표준화 |
| **운영 (Ops)** | **통합 DevOps & 엣지** | K8s, GitLab, Harbor, ArgoCD, KubeEdge, EdgeMesh | 클러스터, GitOps 파이프라인, 엣지 메시 구축 완료 | 클러스터/툴체인 운영, CI/CD 지원, 엣지 네트워크 관리 |
| **운영 (Ops)** | **Zeus DB 운영** | PostgreSQL, PgPool-II (Watchdog VIP) | 프록시 및 DB 계층 각각 이중화(HA) 구축 완료 | HA 클러스터 감시, Failover/Recovery 대응, 백업·권한 관리 |
| **운영 (Ops)** | **통합 계정 관리** | Keycloak (OIDC SSO) | DevOps 도구 통합 SSO 연동 완료 | 전사 계정/권한 라이프사이클 관리 및 신규 툴 SSO 연동 |
| **운영 (Ops)** | **SW 버전 및 거버넌스** | 전사 인프라 SW, Web/WAS/DB, GitLab API | 버전 표준화, 서버 튜닝 가이드 배포, ITGC 자동화 구현 | SW 정기 업그레이드/패치, 튜닝 지원, 모니터링(Grafana) 고도화 |