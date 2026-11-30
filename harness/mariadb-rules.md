# MariaDB Domain Rules

> MariaDB 표준 설정 가이드라인 작업 시 에이전트가 반드시 준수해야 할 구동 규칙.
> 기준 산출물: `reports/final/mariadb.md` (정본) / 리서치 근거: `research/mariadb/mariadb-10.4-10.5-tuning-research.md`

---

## 1. 도메인 스코프

### 대상 시스템

| 시스템 | 대상 | 설정 파일 | 비고 |
| :--- | :--- | :--- | :--- |
| **MariaDB** | MariaDB 10.4.12 / 10.4.21 / 10.5.27 사용 서비스 | `my.cnf` (`/etc/my.cnf.d/` 또는 `/etc/mysql/`) | 팀 특정 없음 — 전사 표준 |

### 아키텍처 기준

```
WAS (HikariCP) --> MariaDB   (중간 프록시 없음, 직접 연결)
```

### 기준 버전 (2026-09-17 TA 확정)

- **표준값은 10.5 기준**으로 산정. 10.4 차이는 §6 호환 노트로 별첨
- **LTS 이행(10.11/11.4/11.8/12.3)은 별도 로드맵** — 표준 적용과 독립적으로 진행
- **버전 위험 상시 고지**: 10.4/10.5 시리즈 모두 EOL 경과. 10.4.12는 RCE 2건 포함 미수정 CVE 78건 노출. 튜닝 표준 적용이 버전 위험을 해소하지는 않음. 패치업 시 10.4.16(데이터 손상 버그 MDEV-24096 도입 구간)을 건너뛰어 **10.4.17+로 직상향**할 것

### 스코프 내 (IN Scope)

- MariaDB 메모리 파라미터 (innodb_buffer_pool_size, per-connection 버퍼)
- 커넥션/타임아웃 설정 (max_connections, wait_timeout)
- InnoDB 영속성/플러시 (flush_log_at_trx_commit, flush_method, io_capacity)
- 문자셋/콜레이션, 슬로우 쿼리 로그
- OS 커널/systemd (MariaDB 공식 근거 항목 + 인프라 공통 정렬)

### 스코프 외 (OUT of Scope)

- WAS/JVM 설정 (was-rules.md 참조)
- Galera Cluster/wsrep 내부 파라미터 (도입 시 별도 확장)
- MariaDB MaxScale/ColumnStore (별도 제품 — 커널 문서 근거 혼동 금지)

---

## 2. 핵심 산정 공식 (절대 준수)

### 2.1 메모리 산정 (DB 전용 서버 기준)

```
가용 RAM = 총 RAM - OS 예약(약 1~2GB, 컨테이너는 cgroup limit 기준)
innodb_buffer_pool_size = 가용 RAM * 0.6 ~ 0.7   (MariaDB 공식, 상한 0.8)
key_buffer_size = 16M   (InnoDB 위주 서버, MariaDB 공식 "16M~64M 작게")
```

**RAM별 매트릭스 (DB 전용 서버)**:

| DB 서버 RAM | innodb_buffer_pool_size | 가용 RAM 대비 | tmp_table_size / max_heap_table_size | thread_cache_size | table_open_cache |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 4 GB | 2 GB | 약 67% | 16M (기본) | 256 (기본) | 2,000 (기본) |
| 8 GB | 4 GB | 약 62% | 16M (기본) | 256 (기본) | 2,000 (기본) |
| 16 GB | 9 GB | 약 64% | 16M (기본) | 256 (기본) | 2,000 (기본) |
| 32 GB | 19 GB | 약 63% | 32M (디스크 임시테이블 유출 시) | 256 (기본) | 2,000 (기본) |

> tmp_table_size는 기본 16M에서 시작해 `Created_tmp_disk_tables / Created_tmp_tables` 비율로 판정 후 단계 증량(16M→32M→64M). 무단 대형화 금지.

### 2.2 per-connection 버퍼 원칙 (전역 상향 금지)

```
최악 메모리 = max_connections × (sort_buffer + read_buffer×스캔테이블 + join_buffer×조인단계 + tmp_table)
```

- sort_buffer_size 2M / join_buffer_size 256K / read_buffer_size 128K / read_rnd_buffer_size 256K — **전역 기본값 유지**
- 필요한 세션만 `SET SESSION`으로 상향 (MariaDB 공식 권장)
- `max_connections`는 스스로 메모리를 할당하지 않지만 최악 피크 상한을 끌어올림 — 무단 상향 금지

### 2.3 커넥션 산정

```
max_connections >= ceil(Sum(모든 WAS 인스턴스 maxPoolSize) * 1.5)   (기존 DB 표준 정합)
절대 제약: Sum(maxPoolSize) <= max_connections * 0.7               (70% Ceiling — 자동 충족)
최소값 = 151 (기본). 관리용 1커넥션은 SUPER(CONNECTION_ADMIN) 예약.
```

> ×1.5 역산이 70% Ceiling(÷0.7 = ×1.43)보다 항상 크므로 단일 공식으로 운영. **산출 예시**: WAS 4인스턴스 × 20 = 80 → ceil(80×1.5) = 120 → 151(기본 유지). WAS 7인스턴스 = 140 → ceil(140×1.5) = **210**.
> **151 유지 유효 조건**: maxPoolSize 20 기준 WAS 5인스턴스 이하(풀 합산 ≤ 105). 6인스턴스(합산 120)부터 ceil(120×1.5) = 180 이상 상향.

### 2.4 redo log

- 10.5 기본 `innodb_log_file_size = 96M`에서 시작 (10.4는 48M)
- **공식 산정 공식 없음** — `Innodb_log_waits` 상태값 모니터링 기반 증량만 허용 (0 유지가 목표)
- 10.5는 단일 redo log 파일(`innodb_log_files_in_group` deprecated & ignored). **10.4의 총용량 = innodb_log_file_size × innodb_log_files_in_group** — 버전별 산정식 혼동 금지

### 2.5 영속성/플러시

| 파라미터 | 표준값 | 근거 |
| :--- | :--- | :--- |
| `innodb_flush_log_at_trx_commit` | **1** | 완전한 ACID. 정산/결제 도메인 절대 기본. 0/2는 유실 허용 서비스만 |
| `innodb_flush_method` | **O_DIRECT** (명시) | 10.4/10.5 기본 fsync이나 MariaDB 10.6부터 O_DIRECT 기본화 — 이중 기록 회피 방향 채택. native AIO(기본 ON) 이점의 전제 |
| `innodb_io_capacity` | SATA HDD 100~200 / SATA SSD 2,000 / NVMe 20,000+ | MariaDB 공식 스토리지별 표 |
| `innodb_io_capacity_max` | max(2000, io_capacity×2) | MariaDB 공식 기본 로직. SSD(2000) 기준 4000, HDD(100~200)는 하한 2000 적용 |
| `innodb_file_per_table` | ON (기본) | 유지 |

### 2.6 문자셋/인증/로그

| 파라미터 | 표준값 | 근거 |
| :--- | :--- | :--- |
| `character_set_server` / `collation_server` | **전사 표준 제외 (2026-09-17 TA 결정)** | 서비스·팀별 기존 인코딩(euckr 등) 상이 가능 — 일괄 지정 시 데이터 정합성 위험. 신규 서비스는 DDL에서 utf8mb4 명시 권장, 기존 서비스는 현재 인코딩 유지 |
| `slow_query_log` | **ON** | 진단 가시성 전제 (기본 OFF 방치 금지) |
| `long_query_time` | 5 (시작값) | 공식 문서 예시값. 운영 성숙 후 1~2s 하향 |
| `performance_schema` | **ON** (검토 후) | 기본 OFF. 활성 시 하위 크기는 -1 자동 산정 (총량 공식 없음 — 실측 후 판정) |
| `skip_name_resolve` | 미설정 | MariaDB 공식 권장 없음 — DNS 문제 확인 시 개별 판단 |
| unix_socket (root) | 보안 정책 항목 | OS root 접근 통제 약한 서버는 `unix_socket=OFF` 또는 SET PASSWORD. 원격 TCP와 무관 |

---

## 3. 타임아웃 캐스케이드 (MariaDB 계층)

엄격한 부등호(`<`)로 계층 간 타임아웃을 격리. 등호(`<=`) 사용 금지.

```
WAS HikariCP maxLifetime (27min = 1,620s)
    |  maxLifetime < wait_timeout
    v
MariaDB wait_timeout (30min = 1,800s)   ← 방화벽 TCP 30min과 정렬
```

| 파라미터 | 표준값 | 비고 |
| :--- | :--- | :--- |
| `wait_timeout` | 1,800s (30min) | 기본 28,800s(8h)는 방화벽 30min 단절 후 좀비 커넥션 유발 → 하향 |
| `interactive_timeout` | 1,800s | wait_timeout과 동기 |

---

## 4. OS 커널/systemd 매트릭스 (MariaDB)

**근거 구분 원칙**: "MariaDB 공식"과 "인프라 공통(기존 정본 정렬)"을 반드시 구분 기술.

### 4.1 MariaDB 공식 근거 항목

| 항목 | 표준값 | 출처 |
| :--- | :--- | :--- |
| vm.swappiness | **1** (0 금지 — OOM 위험) | Configuring Swappiness (KB) |
| fs.aio-max-nr | **1,048,576** | 공식 systemd 문서 |
| I/O 스케줄러 | **none** (SSD/NVMe) / **mq-deadline** (HDD) | Configuring Linux for MariaDB |
| 파일시스템 마운트 | **noatime** (ext4/XFS, NFS 비권장) | Filesystem Optimizations |
| systemd LimitNOFILE | **1048576** (명시 정수, infinity 지양) | 공식 systemd 문서 — infinity는 systemd 234+에서 fs.nr_open 값 사용 |
| fs.nr_open | LimitNOFILE과 정합 | 공식 systemd 문서 |

### 4.2 인프라 공통 정렬 항목 (MariaDB 공식 근거 없음)

| 항목 | 표준값 | 비고 |
| :--- | :--- | :--- |
| fs.file-max | 2,097,152 | 기존 정본(web/was/db)과 정렬 |
| net.core.somaxconn | 4,096 | MariaDB 문서 미언급. back_log 자동산정 min(900, 50+max_conn/5)의 절삭 방지 |
| tcp_keepalive | 300/30/5 | 기존 정본 정렬 |
| THP | never/madvise 검토 | MariaDB **직접 지시 문서 없음**(간접 근거: Memory Allocation 경고문구 + MDEV-33279). 10.4/10.5는 자체 비활성화 없음(10.6.17+ 전용) |

### 4.3 MariaDB 자동 산정과의 상호작용

```
open_files_limit 자동 산정식(소스):
  30 + max_connections + extra_max_connections + table_open_cache × 2 × table_open_cache_instances
  (기본값 기준 약 32,181 요청 → LimitNOFILE이 이 이상이어야 관철)
back_log 자동 산정: min(900, 50 + max_connections/5) — somaxconn이 상한 절삭
```

- open_files_limit 실패 경고("Could not increase number of max_open_files") = OS fd 한도 부족의 판정 신호
- **10.4.12/10.4.21 전용**: systemd TasksMax 패치(MDEV-30236, TasksMax=infinity) 이전 → `systemctl cat mariadb.service` 수동 확인 필수
- `vm.overcommit_memory`는 MariaDB 공식 입장 없음(PostgreSQL은 2 권장) → **병설 판정 시 PostgreSQL 규칙이 지배적이며 MariaDB 측 근거는 공백임을 명시**
- **MongoDB 8.0과 동일 호스트 병설 금지**: MariaDB는 THP never/madvise 검토인 반면 MongoDB 8.0 정본은 THP always 요구 — PostgreSQL+MongoDB 병설 금지(절대 금지 9)와 동일 구조의 THP 충돌

---

## 5. 모니터링 최소 체계 (MariaDB)

| 우선순위 | 항목 | 조회 방법 | 임계치 | 조치 |
| :---: | :--- | :--- | :--- | :--- |
| 높음 | Buffer Pool 히트율 | `SHOW GLOBAL STATUS` — Innodb_buffer_pool_reads / read_requests | read 증가분 중 reads 1% 초과 | buffer pool 증량 검토 |
| 높음 | 커넥션 피크 | max_used_connections | max_connections 70% 경고 / 85% 위험 | WAS 풀 재검토 |
| 높음 | Slow Query | slow log (long_query_time) | 5s 초과 기록 | 쿼리/인덱스 튜닝 |
| 중간 | 임시테이블 디스크 유출 | Created_tmp_disk_tables / Created_tmp_tables | 25% 초과 | tmp_table_size 단계 증량 |
| 중간 | 스레드 캐시 | threads_created / connections | miss rate 상승 | thread_cache_size 점검 |
| 중간 | 테이블 캐시 | Opened_tables / Uptime | 급증 | table_open_cache 증량 |
| 중간 | redo log 대기 | Innodb_log_waits | 0 초과 | innodb_log_file_size 증량 |
| 높음 | fd 한도 | 에러 로그 "Could not increase number of max_open_files" | 발생 시 | LimitNOFILE/fs.nr_open 정합 |

---

## 6. 10.4 호환 노트 (10.5 기준 표준 적용 시)

### 6.1 무시/제거 변수 (10.4 my.cnf를 10.5에 그대로 쓰면 안 됨)

- **무시(deprecated & ignored)**: `innodb_buffer_pool_instances`(항상 단일 인스턴스), `innodb_log_files_in_group`(항상 단일 파일)
- **무시/폐기(기타)**: `innodb_page_cleaners`, `innodb_undo_logs`, scrub 관련(`innodb_scrub_log` 등), thread throttling 관련(`innodb_thread_concurrency` 등), `large_page_size`
- **제거됨(설정 시 오류/경고)**: `innodb_checksums`, `innodb_locks_unsafe_for_binlog`, `innodb_rollback_segments`, `innodb_stats_sample_pages`, `max_long_data_size`, `multi_range_count`, `thread_concurrency`, `timed_mutexes`, `innodb_idle_flush_pct`

### 6.2 10.4 전용 차이

| 항목 | 10.4 | 10.5 |
| :--- | :--- | :--- |
| innodb_log_file_size 기본 | 48M | 96M |
| redo log 총용량 | size × files_in_group(기본 2) | size (단일 파일) |
| innodb_adaptive_hash_index | ON (DDL 잦으면 OFF 검토) | OFF (기본) |
| innodb_checksum_algorithm | crc32 | full_crc32 (물리 백업 호환 유의) |
| systemd TasksMax | **수동 확인 필수** (10.4.33+만 패치) | mariadb.service 기본 대응 |

### 6.3 업그레이드 절차 (10.4 → 10.5)

클린 셧다운 필수 → 10.5 바이너리 설치 → **mariadb-upgrade 실행 필수** → 권한 재검토(10.5.2+ SUPER 분할) → 모니터링 프로세스명 변경(mysql → mariadb) 확인

---

## 7. 검증 체크리스트

에이전트는 MariaDB 설정 변경 후 반드시 아래 항목을 검증.

| # | 검증 항목 | 충족 조건 |
| :---: | :--- | :--- |
| 1 | `innodb_buffer_pool_size` = 가용 RAM의 60~70% (상한 80%) | MariaDB 공식 |
| 2 | `Sum(WAS maxPoolSize)` <= `max_connections` × 0.7 | 70% Ceiling |
| 3 | WAS maxLifetime(27min) < `wait_timeout`(30min) | 엄격 부등호 |
| 4 | `innodb_flush_log_at_trx_commit` = 1 | 정산/결제 필수 포함 |
| 5 | 문자셋 전사 표준 제외 준수 — my.cnf에 character_set_server/collation_server 일괄 설정 없음 | 서비스별 인코딩 확인 사항 (2026-09-17 TA 결정) |
| 6 | `slow_query_log` = ON | 진단 전제 |
| 7 | systemd LimitNOFILE(1048576) >= open_files_limit 자동산정 요청값 | fs.nr_open 정합 |
| 8 | 10.4.12/10.4.21: systemd TasksMax 수동 확인 | MDEV-30236 이전 버전 |
| 9 | THP never/madvise 확인 | 10.4/10.5 자체 비활성화 없음 |
| 10 | vm.swappiness=1, fs.aio-max-nr=1048576 | MariaDB 공식 |
| 11 | 10.5 대상 config에 무시/제거 변수 미포함 | §6.1 |
| 12 | 배포판 기본값 실측(`SHOW VARIABLES`) 후 표준 적용 | Debian/Ubuntu 빌드 차이 |
| 13 | per-connection 버퍼 전역 상향 없음 | 세션별 SET SESSION 원칙 |
| 14 | 버전 전략 안내(EOL/RCE 노출) 병행 | 10.4.12 RCE 2건 — 튜닝과 별개 |

---

## 8. 에이전트 작업 규칙

1. **기준 버전 10.5**: 표준값 산정·Gap 분석 모두 10.5 기준. 10.4는 §6 호환 노트로만 다룬다
2. **DB 전용 서버 기준**: 공유 환경/컨테이너는 cgroup limit를 "가용 RAM"으로 대체해 명시
3. **출처 정책**: MariaDB Server 공식 문서/소스만. ColumnStore·MaxScale 문서는 mariadbd 근거로 사용 금지
4. **방화벽 제약**: 사내망 TCP Established Timeout 30분. 타임아웃 산정의 최상위 기준
5. **Cross-domain 참조**: WAS 커넥션 풀 변경이 수반되는 작업은 was-rules.md 추가 로드, 변경 후 cross-domain-verifier 실행
6. **버저닝**: 가이드 갱신 시 `update-guide` 스킬 절차 준수
