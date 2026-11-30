# 벤더별 리서치 로그 및 표준화 연구 기록

> 각 벤더의 최신 권장 튜닝 파라미터 리서치 결과와 전사 표준값 도출 기록.
> WAS / PostgreSQL / MongoDB 3개 도메인에 걸친 공통 참조 자료.

---

## 1. 리서치 대상 벤더 및 항목

| 벤더 | 제품 | 핵심 리서치 항목 | 상태 |
| :--- | :--- | :--- | :--- |
| Apache | Tomcat (9.x) | maxThreads, acceptCount, connectionTimeout 권장값 | 완료 |
| Pivotal/VMware | Spring Boot (내장 Tomcat) | server.tomcat.* 기본값 및 권장 튜닝 | 완료 |
| IBM | WebSphere Liberty (23.x) | executor, connectionManager, JVM 권장 설정 | 완료 |
| MongoDB | Replica Set | 인덱스 전략, COLLSCAN 방지, 모니터링 | 완료 |
| Oracle/OpenJDK | JVM (15/17/21) | G1 GC vs Parallel GC 권장, Heap 사이징 공식 | 완료 |
| Brett Wooldridge | HikariCP | maximumPoolSize, maxLifetime, connectionTimeout | 완료 |

---

## 2. 리서치 결과 상세

### 2.1 Apache Tomcat 9.x 권장 설정

| 파라미터 | 기본값 | 권장 범위 | 출처 |
| :--- | :--- | :--- | :--- |
| **maxThreads** | 200 | 200 ~ 500 (CPU 코어 수 * 8~20) | Tomcat 공식 config |
| **minSpareThreads** | 25 | 25 (기본값 유지 권장) | Tomcat 공식 config |
| **acceptCount** | 100 | 100 (기본값 유지) | Tomcat 공식 config |
| **connectionTimeout** | 60000 ms | 20000~60000 ms | Tomcat 공식 config |
| **maxConnections** | 8192 (NIO) | 8192 (기본값 유지) | Tomcat 공식 config |

**참고:** Tomcat은 특정 워크로드에 대한 "정답"을 제공하지 않음. 기본값이 대부분의 웹 애플리케이션에 적합하며, 튜닝은 부하 테스트 후 수행 권장.

### 2.2 Spring Boot 내장 Tomcat 권장 설정

| 파라미터 | 기본값 | 비고 |
| :--- | :--- | :--- |
| **server.tomcat.threads.max** | 200 | Tomcat maxThreads와 동일 |
| **server.tomcat.threads.min-spare** | 10 | 독립 Tomcat(25)보다 낮음 |
| **server.tomcat.max-connections** | 8192 | NIO 기본값 |
| **server.tomcat.accept-count** | 100 | 기본값 |
| **server.tomcat.connection-timeout** | 20000 ms (20초) | 독립 Tomcat(60초)보다 짧음 |

### 2.3 IBM WebSphere Liberty 23.x 권장 설정

**Thread Pool (Executor):**

| 파라미터 | 기본값 | 권장 사항 | 출처 |
| :--- | :--- | :--- | :--- |
| **coreThreads** | CPUs * 2 | 기본값 권장. 컨테이너 환경에서는 명시적 설정 고려 | Open Liberty 공식 |
| **maxThreads** | -1 (무제한) | 대부분 기본값 권장 (자동 튜닝) | Open Liberty 블로그 |
| **자동 튜닝** | 1.5초 간격 | Throughput 기반 동적 조정. 수동 튜닝 불권장 | IBM Performance Cookbook |

**Connection Manager:**

| 파라미터 | 기본값 | 권장 사항 | 출처 |
| :--- | :--- | :--- | :--- |
| **maxPoolSize** | 50 | coreThreads와 1:1 매핑으로 시작 | Open Liberty 공식 |
| **minPoolSize** | 0 | 성능 극대화 시 maxPoolSize와 동일하게 설정 | IBM Performance Cookbook |
| **connectionTimeout** | 30s | 기본값 유지 | Open Liberty 공식 |
| **maxIdleTime** | - | 성능 극대화 시 -1 (비활성화) | IBM Performance Cookbook |
| **reapTime** | 3m (180s) | 성능 극대화 시 -1. 단, 방화벽 환경에서는 유지 | IBM Performance Cookbook |
| **purgePolicy** | EntirePool | **FailingConnectionOnly** 권장 | Open Liberty 공식 |

### 2.4 HikariCP 권장 설정

| 파라미터 | 기본값 | 권장 사항 | 출처 |
| :--- | :--- | :--- | :--- |
| **maximumPoolSize** | 10 | `(core_count * 2) + effective_spindle_count` | HikariCP Wiki |
| **minimumIdle** | maximumPoolSize와 동일 | **미설정 권장** (fixed-size pool) | HikariCP README |
| **maxLifetime** | 1,800,000 ms (30분) | DB wait_timeout보다 **몇 초 짧게** | HikariCP README |
| **connectionTimeout** | 30,000 ms (30초) | 기본값 유지 | HikariCP README |

### 2.5 JVM GC 및 메모리 권장 설정

**GC 알고리즘 선택 기준:**

| GC 유형 | 적합 워크로드 | 대상 Heap | 최대 Pause | 권장 여부 |
| :--- | :--- | :--- | :--- | :--- |
| **G1 GC** | 범용 웹/앱 서버 | 4GB ~ 256GB | 50~200 ms | **권장 (Java 9+ 기본)** |
| **Parallel GC** | 배치/ETP/오프라인 | 제한 없음 | 수초 (Heap 비례) | **웹 서비스 비권장** |
| **ZGC** | 초저지연 실시간 | 8MB ~ 16TB | <1 ms (Java 16+) | Java 17+ 고급 옵션 |

**Heap 사이징 권장:**

| 항목 | 권장 사항 | 출처 |
| :--- | :--- | :--- |
| **Xms = Xmx** | 프로덕션에서 반드시 동일 설정 | JVM 튜닝 가이드 전반 |
| **Heap 크기 기준** | 컨테이너/VM 메모리의 **50~70%** | jarviix.com, heaphero.io |
| **Old Gen 경고** | **70~80%** 경고, 90% 이상 즉각 조치 | JVM 모니터링 권고 |
| **Metaspace Min** | 256m ~ 512m (대규모/Spring Boot) | 실무 권장 |
| **Metaspace Max** | Min의 **2배** 이상 또는 미설정(무제한) | 실무 권장 |

**Java LTS 권장:**

| 버전 | LTS 여부 | EOL | 권장 |
| :--- | :--- | :--- | :--- |
| **Java 15** | 비LTS | 2021-03 EOL | **표준화 대상에서 제외 필요** |
| **Java 17** | LTS | 2029-09 | **최소 표준** |
| **Java 21** | LTS | 2031-09 | **권장 표준** |
| **Java 25** | 비LTS | 2025-09 예상 | 비LTS, 장기 운영 비권장 |

### 2.6 MongoDB Replica Set 권장 설정

| 항목 | 권장 사항 | 출처 |
| :--- | :--- | :--- |
| **COLLSCAN 감지** | `db.setProfilingLevel(1, { slowms: 100 })` | MongoDB 공식 |
| **인덱스 전략** | ESR 규칙 (Equality, Sort, Range) | MongoDB 공식 |
| **Read Preference** | `secondaryPreferred` (Read 비중 높을 시) | MongoDB 공식 |
| **Write Concern** | `w: majority` (강한 일관성 필요 시) | MongoDB 공식 |
| **Connection Pool** | maxPoolSize=100, minPoolSize=0 | MongoDB 공식 |

---

## 3. 전사 표준 권장값 (Phase 2 도출)

| 영역 | 파라미터 | 표준 권장값 | 근거 |
| :--- | :--- | :--- | :--- |
| **Java 버전** | 최소 LTS | Java 17 | 비LTS(15) EOL, 보안 패치 미제공 |
| **Java 버전** | 권장 LTS | Java 21 | 최신 LTS, ZGC 프로덕션 레디 |
| **GC** | 표준 알고리즘 | G1 GC (`-XX:+UseG1GC`) | 웹 서비스 표준, Java 9+ 기본 |
| **Heap** | Xms/Xmx | 동일하게 설정 (고정) | 리사이즈 pause 방지 |
| **Heap** | 크기 기준 | 컨테이너 메모리 50~70% | off-heap, thread stack 고려 |
| **Metaspace** | Min | 256m | Spring Boot/대규모 앱 기준 |
| **Metaspace** | Max | 512m 이상 (또는 미설정=무제한) | Min의 2배 이상 |
| **Conn Pool** | maxLifetime | 1,620,000 ms (27분) | DB wait_timeout(30분)보다 짧게 |
| **Conn Pool** | connectionTimeout | 30,000 ms (30초) | HikariCP 기본값 |
| **Conn Pool** | minimumIdle | maximumPoolSize와 동일 | Fixed-size pool 권장 |
| **Thread** | maxThreads (Tomcat) | 200 (기본값) | 대부분의 워크로드에 적합 |
| **Thread** | Liberty Executor | 기본값 (자동 튜닝) | Liberty 공식 불권장 |

---

## 4. 표준값 변경 이력 (verify-standards 검증 결과)

> 외부 리서치(벤더 공식 문서, 소스 코드, JIRA, release notes) 기반 검증으로 식별된 정합성 이슈 및 TA 확정 변경 사항. `verify-standards` 스킬 절차에 따라 기록.

### 4.1 [2026-07-02] PgPool backend_weight 표준화

| 항목 | 기존 | 변경 | 근거 |
| :--- | :--- | :--- | :--- |
| harness `backend_weight1` (Replica) | 1 | **3** | reports/final(pgpool-ii.md)과 정합. PgPool 스트리밍 복제 표준 패턴(Primary 쓰기 전담, Replica 읽기 집중). PGTune 비율 아님(운영 결정). 정산/결제는 앱 readPreference=primary 고정으로 weight 무관 |
| 비율 | 1:1 (50%:50%) | **1:3 (25%:75%)** | Primary 읽기 부하 감소, R:W=7:3 환경 정합 |

### 4.2 [2026-07-02] PostgreSQL maintenance_work_mem 상한 상향

| 항목 | 기존 | 변경 | 근거 |
| :--- | :--- | :--- | :--- |
| harness 상한 | RAM × 0.03 ~ 0.05 | **RAM × 0.03 ~ 0.0625** | PGTune 원본(gregs1104/pgtune) web/oltp = RAM/16 = 0.0625와 정합. reports/final PgPool+SR 매트릭스(0.0625)를 harness가 초과하던 정합성 버그 해소 |
| 64GB+ 보완 | (없음) | autovacuum_work_mem 분리 권장 | autovacuum_max_workers(3) 동시 실행 시 최대 3×maintenance_work_mem 메모리 소모 방지 |

> 출처: [PGTune 소스코드](https://github.com/gregs1104/pgtune), [PostgreSQL 17 공식 문서](https://www.postgresql.org/docs/17/runtime-config-resource.html)

### 4.3 [2026-07-02] PgPool num_init_children=120 유지 (공식 위험 수용)

| 항목 | 검증 결과 | 결정 |
| :--- | :--- | :--- |
| 공식 준수값 | max_pool×num_init_children ≤ 97 (쿼리 취소 시 ×2 → ≤48) | **120 유지** (TA 확정) |
| 현행 120 | 공식 위반(120 > 97). 쿼리 취소 시 240 >> 97 | 위험 수용 |
| 유지 조건 | (1) 피크 SHOW POOL_PROCESSES 모니터링 (2) 쿼리 취소 빈도 추적·가드레일로 최소화 (3) "too many clients already" → failover 위험 Runbook 명시 | reports/final/pgpool-ii.md §2.1·§5 반영 |
| 기각 대안 | 97 축소(클라이언트 대기 증가) / max_connections 200 상향(100 고정 원칙 훼손, OOM 위험) | 단점으로 인해 기각 |

> 출처: [PgPool-II 4.7.2 공식 매뉴얼 — runtime-config-connection](https://www.pgpool.net/docs/latest/en/html/runtime-config-connection.html) (공식 원문 인용)

### 4.4 [2026-07-02] work_mem 산정 공식 `*8` -> `*3` 통일 + 매트릭스 표준화

| 항목 | 기존 | 변경 | 근거 |
| :--- | :--- | :--- | :--- |
| 공식 | reports `*8` / harness `*3` (불일치) | **`*3` 단일화** (kofemann/pgtune) | PostgreSQL 17 공식 "complex query = multiple concurrent operations" 경고에 부합. `*8`(세션당 8개 동시 연산 가정)은 과도 보수적이고 출처 불명. `*3`은 업계 보편적 튜닝 가이드라인 |
| harness 매트릭스 | 10/32/64/128 MB | **8/16/32/64 MB** (reports와 정합) | 운영 단순화(RAM 2배마다 2배 패턴) + OLTP/PgPool 환경 최적화. 이론 상한(*3 결과 20/48/96/192MB)보다 보수적 |
| 공식 vs 매트릭스 관계 | — | 공식은 "이론 상한 참고치", 매트릭스는 "운영 적용 표준값"으로 명시 | PostgreSQL 공식 문서가 work_mem에 명시 산정 공식을 제공하지 않으므로, 워크로드 의존적 매트릭스 운영값이 우선. 둘이 달라도 정합성 위반 아님 |

> 출처: [PostgreSQL 17 Runtime Config — work_mem](https://www.postgresql.org/docs/17/runtime-config-resource.html#GUC-WORK-MEM) (명시 공식 없음, "concurrent operations" 경고만), [kofemann/pgtune](https://github.com/kofemann/pgtune)

### 4.5 [2026-07-27] MongoDB 8.0 internalQueryExecMaxBlockingSortBytes rename + 기본값 상향

| 항목 | 기존 | 변경 | 근거 |
| :--- | :--- | :--- | :--- |
| 파라미터명 | `internalQueryExecMaxBlockingSortBytes` | **`internalQueryMaxBlockingSortMemoryUsageBytes`** | [SERVER-44053](https://jira.mongodb.org/browse/SERVER-44053) rename. 구이름은 deprecated alias |
| 기본값 | 32MB (5.x 이하 기본) | **100MB** (6.0+ 기본, 8.0 동일) | [query_knobs.idl](https://github.com/mongodb/mongo/blob/master/src/mongo/db/query/query_knobs.idl) `default: 100 * 1024 * 1024` |
| 본 규정 권장값 | RAM별 차등 32/64/128/256MB | **8.0 기본값 100MB 고정** | MongoDB 6.0+ `allowDiskUse` 기본 true → 한계 초과 시 자동 disk spill(쿼리 실패 아님). RAM별 상향은 실효성 미미 |

> 출처: [MongoDB JIRA SERVER-44053](https://jira.mongodb.org/browse/SERVER-44053), [MongoDB 소스 query_knobs.idl (master)](https://github.com/mongodb/mongo/blob/master/src/mongo/db/query/query_knobs.idl), [cursor.allowDiskUse() 공식 문서](https://www.mongodb.com/docs/manual/reference/method/cursor.allowDiskUse/) (6.0+ 기본 100MB + 자동 disk spill). 본 정정은 공식 reference/parameters 문서에 누락된 internal 파라미터를 소스 코드와 JIRA로 회수한 사례 — verify-standards 신뢰 계층 1~2(공식 JIRA + 소스) 준수.

### 4.6 [2026-11-10] Spring Boot 프로퍼티 도입 버전 확정 + HikariCP keepaliveTime 버전 제약

| 항목 | 기존 | 변경 | 근거 |
| :--- | :--- | :--- | :--- |
| `server.tomcat.threads.*` 도입 | "Boot 2.0 도입"(v5~v7) | **Boot 2.3.0 도입** | [2.3 Configuration Changelog](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.3-Configuration-Changelog) relocation: `server.tomcat.max-threads` -> `server.tomcat.threads.max`. Boot 1.x~2.2는 구 키 사용 |
| `server.tomcat.connection-timeout` 도입 | 미명시 | **Boot 2.2.0 도입** (구 키 `server.connection-timeout`은 2.2 deprecated -> 2.3 제거) | [이슈 #18473](https://github.com/spring-projects/spring-boot/issues/18473) + 2.3 Changelog "server.connection-timeout removed (Each server behaves differently)". 2.3 체인지로그에 신규 키 등재 없음 -> 2.3.0 도입설과는 불일치(2.3.0=구키 제거 시점) |
| `max-keep-alive-requests` 도입 | "Boot 2.4.0"(v5~v7) | **Boot 2.5.0** (keep-alive-timeout과 동일) | [2.5 Configuration Changelog](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.5-Configuration-Changelog) "New in 2.5.0"에 두 키 모두 등재 |
| HikariCP `keepaliveTime` | 버전 제약 미명시 | **HikariCP 4.0.0에서 추가(PR #1699), Boot 2.5+ 내장. 2.4 이하(3.x 내장)에서는 미지원 키 바인딩 오류로 기동 실패 -- 해당 줄 제외** | [HikariCP CHANGES 4.0.0](https://github.com/brettwooldridge/HikariCP/blob/dev/CHANGES) |
| WAS acceptCount | 100 (고정) | **1,024 (고정, somaxconn 4,096과 세트)** | somaxconn 4,096 권장과 acceptCount 100 고정의 모순(실제 큐=min=100으로 커널 튜닝 무의미) 해소. TA 기술 검증(2026-11-10) |

> 본 항목은 TA 기술 검증 7건(2026-11-10) 반영 과정에서 공식 Configuration Changelog/이슈/CHANGES 원문으로 재확정한 사실. Boot 2.x 세부 버전 확인 절차는 WAS 정본(final/was.md V8) STEP 3.B 참조.

> **추가 확인(2026-11-10)**: OpenJ9 `-Xverbosegclog` 파일명 토큰/롤링 — [공식 문서](https://eclipse.dev/openj9/docs/xverbosegclog/)에서 "Dump agent tokens can be used in the filename"(기본 파일명 `verbosegc.%Y%m%d.%H%M%S.%pid.txt`)으로 `%pid`·`%Y%m%d.%H%M%S` 토큰 공식 지원 확인. 롤링 파라미터 `,x,y`는 **x=순환 파일 수, y=파일당 GC 사이클 수**(줄 수 아님) — 정본 V8 표기 "10,000 GC 사이클"의 근거.
