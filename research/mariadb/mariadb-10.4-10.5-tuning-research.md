# MariaDB 10.4/10.5 튜닝 리서치 — 버전 시효성 · 서버 설정 · 커널/OS

> 리서치 일자: 2026-09-16
> 목적: MariaDB 10.4.12 / 10.4.21 / 10.5.27 사용 서비스의 (1) 서버 튜닝 필요 여부 파악, (2) 커널 튜닝 항목, (3) 버전별 config 설정 기준 도출
> 출처 정책: MariaDB 공식 문서(mariadb.com/docs), MariaDB 소스 코드(github.com/MariaDB/server), kernel.org만 인용. 일반 블로그·커뮤니티 인용 금지(프로젝트 규칙 8)
> 비고: 예전 KB URL(`mariadb.com/kb/en/...`)은 신규 공식 문서(`mariadb.com/docs/...`)로 통합·리다이렉트되었다. 본 문서의 출처 URL은 신규 경로 기준.

---

## 1. 버전 검증 및 EOL 상태

### 1.1 버전 검증·지원 상태

세 버전 모두 **실재하는 공식 Stable(GA) 릴리즈**로 확인된다. 단, 세 버전이 속한 10.4/10.5 시리즈는 **모두 공식 유지보수가 종료**된 상태다.

| 버전 | 존재 | 릴리즈일 | 시리즈 EOL | 2026-09-16 현재 상태 | 최종 패치 버전과의 격차 |
|---|---|---|---|---|---|
| 10.4.12 | 확인 | 2020-01-28 (Stable GA) | 10.4: 2024-06-18 | **EOL 경과 (약 2년 3개월)** | 최종 10.4.34 (2024-05-16) 대비 22패치 뒤짐. 10.4.13~10.4.34 수정 CVE 누적 **78개** 노출 |
| 10.4.21 | 확인 | 2021-08-06 (Stable GA) | 10.4: 2024-06-18 | **EOL 경과 (약 2년 3개월)** | 최종 10.4.34 대비 13패치 뒤짐. 10.4.22~10.4.34 수정 CVE **56개** 노출 |
| 10.5.27 | 확인 | 2024-11-01 (Stable GA) | 10.5: Community 2025-06-24 / Enterprise 2025-07-16 | **EOL 경과 (약 1년 3개월)** | 최종 10.5.29 (2025-05-08) 대비 2패치 뒤짐. CVE **5개** 노출 (CVE-2025-21490 외 4개) |

### 1.2 시리즈 및 정책 근거 (MariaDB Foundation 공식 Maintenance Policy)

- 10.4: GA 2019-06-18, Community/Enterprise/Extended 모두 2024-06-18 종료. "MariaDB 10.4.34 is the last release of the MariaDB 10.4 release series."(10.4.34 릴리즈 노트)
- 10.5: GA 2020-06-24, Community 2025-06-24 / Enterprise·Extended 2025-07-16 종료. 최종 릴리즈 10.5.29 (2025-05-08), 10.5.30은 존재하지 않음(404 확인)
- 10.4/10.5는 공식 문서상 LTS가 아님("a previous major stable version"으로만 기재)
- **2026-09 현재 지원 중인 시리즈 (Community 기준)**: 10.11 (LTS, 2028-02-16까지), 11.4 (LTS, 2029-05-29까지), 11.8 (LTS, 2028-06-04까지), 12.3 (LTS, 2029-06-12까지). **10.6 Community는 2026-07-06 종료(직전 만료)**
- 정책: 신규 LTS는 연 1회 공표, Community 바이너리는 GA 후 3년(11.4 이전 5년), 소스 코드 보안 수정은 추가 2년 제공 — 단 이 조항은 Community LTS 체계 대상으로 비LTS인 10.4/10.5에는 적용되지 않는다

### 1.3 10.4.12 → 10.4.21 변경 요약

**보안 수정(CVE): 10.4.13~10.4.21 구간 누적 22개** (버전별 공식 릴리즈 노트 기준):

| 수정 버전 | 날짜 | CVE |
|---|---|---|
| 10.4.13 | 2020-05-12 | CVE-2020-2752, CVE-2020-2812, CVE-2020-2814, CVE-2020-2760, CVE-2020-13249 (5개) |
| 10.4.14 | 2020-08-10 | CVE-2021-2022 (1개) |
| 10.4.15 | 2020-10-07 | **CVE-2020-15180** — wsrep_sst_method 입력 검증 부재로 인한 **원격 코드 실행(RCE)**. MariaDB 공식: "The only change in all releases is a fix for a vulnerability, CVE-2020-15180" |
| 10.4.16 | 2020-11-03 | CVE-2020-14812, CVE-2020-14765, CVE-2020-14776, CVE-2020-14789, CVE-2020-28912, CVE-2021-2194 (6개) |
| 10.4.17 | 2020-11-11 | 없음 (10.4.16 도입 데이터 손상 버그 MDEV-24096 회귀 수정 목적) |
| 10.4.18 | 2021-02-22 | **CVE-2021-27928** — wsrep_provider 관련 **RCE** (CVE 레코드/NVD 기준 분류) |
| 10.4.19 | 2021-05-07 | CVE-2021-2166, CVE-2021-2154, CVE-2022-21451 (3개) |
| 10.4.20 | 2021-06-23 | CVE-2021-46666, CVE-2021-46657 (2개) |
| 10.4.21 | 2021-08-06 | CVE-2021-2372, CVE-2021-2389, CVE-2021-46658 (3개) |

참고: 10.4.12 자체는 CVE-2020-2574, CVE-2020-7221 수정 포함.

**InnoDB 주요 버그 수정 (데이터 손상/크래시/복제):**
- 10.4.14: "Fixed corruption in delete-buffering" (MDEV-22497), "Doublewrite recovery can corrupt data pages" (MDEV-11799), "InnoDB data file extension is not crash-safe" (MDEV-23190)
- 10.4.16: **릴리즈 노트 도입부 경고 명시** — "This release introduced an InnoDB data corruption bug (MDEV-24096)" → 10.4.17에서 수정. 10.4.16 단독 사용은 위험했던 구간
- 10.4.18: "Corruption of system tablespace or last recovered page" (MDEV-24449)
- 10.4.20: "Change buffer entries for secondary indexes are lost on InnoDB restart" (MDEV-25869), truncate 중 double free (MDEV-25663), purge hang (MDEV-25664)
- 복제/Galera: 10.4.12의 parallel slave shutdown hang (MDEV-20821), 10.4.21의 wsrep 관련 assertion 다수, mariadb-backup SST/TLS 문제(MDEV-26019)

**설정(system variable)/동작 변화:**
- 10.4.13: `innodb_instant_alter_column_allowed` 신설 (MDEV-20590)
- 10.4.16: `innodb_log_optimize_ddl` 기본값 OFF로 변경 (MDEV-23720), InnoDB가 MySQL 5.7.32 코드베이스로 갱신(MDEV-23989)
- 10.4.19: `innodb_checksum_algorithm`의 `*innodb`/`*none` 옵션 폐기(deprecated) 시작 (MDEV-25106)
- 10.4.21: "InnoDB no longer acquires advisory file locks by default", FreeBSD/AIX에서 InnoDB 파일 손상 가능 경고 명시

### 1.4 10.4 → 10.5 설정 관점 차이

| 변수/항목 | 10.4 기본값 | 10.5 기본값/상태 | 비고 (근거) |
|---|---|---|---|
| `innodb_buffer_pool_instances` | 8 (buffer pool < 1GB 시 1) | **deprecated & ignored from 10.5.1** (단일 인스턴스), 10.6.0에서 제거 | MDEV-15058 |
| `innodb_checksum_algorithm` | crc32 | **full_crc32** | MDEV-19534. 하위 호환 읽기는 유지되나 신규 테이블스페이스는 full_crc32 |
| `innodb_checksums` | 존재 | **제거됨** | 업그레이드 문서 "Removed options" |
| `innodb_adaptive_hash_index` | ON | **OFF** | MDEV-20487 |
| `innodb_log_optimize_ddl` | ON (10.4.16부터) | **OFF** | MDEV-19747 |
| `innodb_log_files_in_group` | 2 | **deprecated & ignored** — 값 변경 시 경고 | MDEV-14425/MDEV-20907/MDEV-21990. 소스 원문 확정(본 세션 검증): 10.5 `deprecated::srv_n_log_files` + `innodb_deprecated_ignored` 핸들러 |
| `innodb_log_file_size` | **48MB** (`48 << 20`) | **96MB** (`96 << 20`) | **소스 코드 원문 확정(본 세션 검증)**: 10.4 `ha_innodb.cc:19589` `48 << 20`, 10.5 `ha_innodb.cc:19690` `96 << 20` + 허용 상한 확대. ※ 리서치 트랙 간 상충(변경 문서 부재로 "변경 없음" 판정했던 트랙)이 있었으나 소스 원문으로 48MB→96MB 확정. 섹션 2와 동일 결론 |
| `innodb_flush_method` | fsync (Unix) | **변경 없음 (fsync 유지)** — O_DIRECT 기본화는 10.6.0부터(11.0에서 deprecated) | InnoDB System Variables 문서 + 섹션 2·3 소스 검증 일치 |
| `slave_parallel_mode` | conservative | **optimistic** | MDEV-18648 (복제 사용 시) |
| `innodb_rollback_segments` / `innodb_undo_logs` / `innodb_stats_sample_pages` / `innodb_locks_unsafe_for_binlog` / `innodb_log_checksums` | 존재 | **제거/폐기** | MDEV-19570, MDEV-19551, MDEV-19544, MDEV-19543 |
| thread throttle 관련 (`innodb_thread_concurrency`, `innodb_commit_concurrency`, `innodb_concurrency_tickets`, `innodb_thread_sleep_delay`, `innodb_adaptive_max_sleep_delay`) | 존재 | 폐기 | MDEV-23379 |
| 서버 전역: `multi_range_count`, `thread_concurrency`, `timed_mutexes`, `max_long_data_size`, `innodb_idle_flush_pct` | 존재 | **제거됨** | MDEV-18650 "Numerous deprecated variables removed" + 업그레이드 문서 |
| `character_set_server` / `collation_server` | latin1 / latin1_swedish_ci | **변경 없음** (utf8mb4 전환은 11.6.0부터) | Server System Variables 문서. 섹션 2와 일치 |
| 인증 (unix_socket) | 10.4부터 "unix_socket authentication plugin is now default on Unix-like systems" (MDEV-12484) | 추가 변경 없음 | 10.4→10.5 업그레이드 시 root 인증 기본값 변화 없음. 섹션 2.5와 일치 |
| Aria 임시 테이블 | — | 관련 변경 없음 (10.5의 Aria 변경은 max key length 1000→2000 bytes뿐) | 10.5 changes 문서. 섹션 2.5(aria_used_for_temp_tables 무변경)와 일치 |

**10.4 my.cnf를 10.5에 그대로 쓸 때:**
- 제거되어 문제가 될 수 있는 변수(공식 "Removed options"): `innodb_checksums`, `innodb_locks_unsafe_for_binlog`, `innodb_rollback_segments`, `innodb_stats_sample_pages`, `max_long_data_size`, `multi_range_count`, `thread_concurrency`, `timed_mutexes`, `innodb_idle_flush_pct`
- 존재하지만 무시/경고되는 변수(deprecated): `innodb_buffer_pool_instances`(무시 — 단일 인스턴스화), `innodb_log_files_in_group`(변경 시 경고), `innodb_page_cleaners`, `innodb_undo_logs`, scrub 관련(`innodb_scrub_log` 등), thread throttling 관련 다수, `large_page_size`
- 실무 영향: 10.4에서 buffer pool 인스턴스 분할 전제로 잡은 값은 10.5에서 완전히 무시되므로 제거 후 단일 버퍼 풀 기준 재검증 필요. `innodb_checksum_algorithm` 기본 full_crc32는 물리 백업/하위 버전과의 테이블스페이스 호환에 영향 → 명시적 설정 검토

### 1.5 10.5 InnoDB 아키텍처 개선 중 운영 유의미 항목 (공식 문서 명시분)

- doublewrite buffer skip for newly-initialized pages (MDEV-19738, 쓰기 감소)
- change buffer merge 지연 (MDEV-19514, 읽기 시점 병합)
- InnoDB background thread pool (MDEV-16264) — 섹션 2.4의 read/write_io_threads 의미 변경과 연결
- 불필요한 freed page 기록 회피 (MDEV-15528), record lock 최적화 (MDEV-14479)
- connect speed 최대 25% 개선 (MDEV-19515)
- redo log record format 효율화 (MDEV-12353), redo group commit 성능 개선 (MDEV-21534), redo dummy tablespace 제거 (MDEV-18115)
- 버퍼 풀 덤프/복원 관련 10.5 변경은 공식 문서에서 확인되지 않음(미확인, 1.8 참조)

### 1.6 10.4 → 10.5 공식 업그레이드 절차

1. 사전 백업 권장 (mariadb-backup)
2. **클린 셧다운 필수** — "An upgrade will only be possible after a clean shutdown."(10.5 changes 문서)
3. 구버전 정지 → 10.5 바이너리 설치 → **"Run mysql_upgrade"(mariadb-upgrade) 실행 필수** — mysql 시스템 테이블 호환화 + 전체 테이블 빠른 검사/호환 마킹
4. 유의사항: 바이너리명 mysql → mariadb 변경(프로세스명 mariadbd — 모니터링/스크립트 점검), 10.5.2부터 SUPER 권한 분할(SHOW SLAVE STATUS 등이 REPLICATION SLAVE ADMIN 등으로 이동)로 "A number of GRANT commands might be needed after upgrade", mariadb-backup --prepare는 10.5.2 이전 백업과 호환 불가

### 1.7 위험·권장 방향

**세 버전 그대로 사용 시 위험 (공식 근거):**
- **보안 패치 영구 불가**: 10.4/10.5 시리즈는 유지보수 종료. EOL 이후 어떤 CVE 수정도 해당 시리즈에 배포되지 않는다. 미수정 CVE: 10.4.12 기준 78개(그중 **RCE 2건: CVE-2020-15180, CVE-2021-27928** — Galera/wsrep 사용 시 직접 영향), 10.4.21 기준 56개, 10.5.27 기준 5개(그중 CVE-2025-21490은 10.5.28에서 수정된 InnoDB 관련 가용성 취약)
- **시리즈 내 올리기(10.4.21→10.4.34 등)로도 EOL 상태는 해소되지 않음** — old-releases 아카이브행 버전 체계 유지일 뿐

**권장 방향:** 세 버전 모두 지원 종료 상태이므로 "시리즈 내 패치업"은 임시 방편이다. 지원 중인 LTS(10.11/11.4/11.8/12.3)로의 업그레이드 계획 수립이 원칙이며, 그 전 단계로:
1. 10.4.12 → 10.4.21 구간이라도 즉시 올려 **RCE 2건 노출 제거** (단, 10.4.16을 거치지 않도록 10.4.17+ 직져 상향 — MDEV-24096 데이터 손상 버그 구간 회피)
2. 10.5.27 → 최종 10.5.29 패치업은 미적용 CVE 5건을 해소하지만 EOL 상태는 불변이므로 LTS 이행 일정에 포함하는 것이 합리적
3. LTS 이행 시 1.6 절차(클린 셧다운, mysql_upgrade, 권한 재검토, 모니터링 변경)와 1.4 제거 변수 정리를 선행
4. **서버 튜닝 값 산정은 버전 표준화 전제를 확정한 후가 순서** — 현재 버전 기준으로 산정한 값을 LTS 이행 후 재검증하는 이중 작업 비용이 발생하기 때문

### 1.8 출처 URL 목록

| 항목 | URL |
|---|---|
| Maintenance Policy (EOL 표, LTS 정책) | https://mariadb.org/about/maintenance-policy/ |
| 10.4.12 릴리즈 노트 | https://mariadb.com/docs/release-notes/community-server/old-releases/10.4/10.4.12 |
| 10.4.12 Changelog | https://mariadb.com/docs/release-notes/community-server/changelogs/changelogs-mariadb-10-4-series/mariadb-10412-changelog.md |
| 10.4.13~10.4.21 릴리즈 노트 | https://mariadb.com/docs/release-notes/community-server/old-releases/10.4/10.4.13 ~ .../10.4.21 (각 버전 동일 경로) |
| 10.4 시리즈 개요 + CVE 목록 | https://mariadb.com/docs/release-notes/community-server/old-releases/10.4/what-is-mariadb-104 |
| 10.4.34 (시리즈 최종) | https://mariadb.com/docs/release-notes/community-server/old-releases/10.4/10.4.34 |
| 10.5 시리즈 개요 (changes) | https://mariadb.com/docs/release-notes/community-server/old-releases/10.5/what-is-mariadb-105 |
| 10.5.27 / 10.5.28 / 10.5.29 릴리즈 노트 | https://mariadb.com/docs/release-notes/community-server/old-releases/10.5/10.5.27 , .../10.5.28 , .../10.5.29 |
| CVE-2020-15180 발표 (mariadb.org) | https://mariadb.org/mariadb-10-5-6-10-4-15-10-3-25-10-2-34-and-10-1-47-now-available/ |
| 10.4→10.5 업그레이드 가이드 | https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/upgrading/mariadb-community-server-upgrade-paths/upgrading-to-unmaintained-mariadb-releases/upgrading-from-mariadb-10-4-to-mariadb-10-5 |
| 10.11 LTS 확인 | https://mariadb.com/docs/release-notes/community-server/10.11/what-is-mariadb-1011 |
| CVE 전체 인덱스 | https://mariadb.com/docs/server/security/cve.md |
| 소스 원문(본 세션 직접 검증) | https://raw.githubusercontent.com/MariaDB/server/10.4/storage/innobase/handler/ha_innodb.cc (L19586-19594), https://raw.githubusercontent.com/MariaDB/server/10.5/storage/innobase/handler/ha_innodb.cc (L19687-19695) |

**미확인 항목(추측 금지 표기):** 10.5의 버퍼 풀 덤프/복원 관련 변경(공식 changes 문서에 해당 항목 없음). CVE-2021-27928/CVE-2025-21490의 취약 상세 분류는 CVE 레코드(NVD) 기준이며, MariaDB 공식 문서는 수정 사실과 버전만 제공한다.

---

## 2. 서버 설정(config) 튜닝 — 공식 문서 기준 매트릭스

**대상 버전: 10.4.12 / 10.4.21 / 10.5.27 | 기본값은 공식 문서 + 소스 코드(10.4/10.5 브랜치) 양쪽 교차 검증**

### 2.0 출처 코드 범례

| 코드 | 문서 | URL |
|---|---|---|
| D1 | Server System Variables | https://mariadb.com/docs/server/server-management/variables-and-modes/server-system-variables |
| D2 | InnoDB System Variables | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables |
| D3 | MariaDB Memory Allocation | https://mariadb.com/docs/server/ha-and-performance/mariadb-memory-allocation |
| D4 | InnoDB Buffer Pool | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-buffer-pool |
| D5 | InnoDB Redo Log | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-redo-log |
| D6 | InnoDB Flush Method | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-flush-method |
| D7 | InnoDB Page Flushing | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-page-flushing |
| D8 | Aria System Variables | https://mariadb.com/docs/server/server-usage/storage-engines/aria/aria-system-variables |
| D9 | Performance Schema System Variables | https://mariadb.com/docs/server/reference/system-tables/performance-schema/performance-schema-system-variables |
| D10 | What is MariaDB 10.5 (릴리스 변경사항) | https://mariadb.com/docs/release-notes/community-server/old-releases/10.5/what-is-mariadb-105 |
| D11 | What is MariaDB 10.4 | https://mariadb.com/docs/release-notes/community-server/old-releases/10.4/what-is-mariadb-104 |
| D12 | Authentication from MariaDB 10.4 | https://mariadb.com/docs/server/security/user-account-management/authentication-from-mariadb-10-4 |
| D13 | unix_socket 인증 플러그인 | https://mariadb.com/docs/server/reference/plugins/authentication-plugins/authentication-plugin-unix-socket |
| D14 | Slow Query Log Overview | https://mariadb.com/docs/server/server-management/server-monitoring-logs/slow-query-log/slow-query-log-overview |
| D15 | Optimizing table_open_cache | https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/system-variables/optimizing-table_open_cache |
| G1 | 소스 ha_innodb.cc (10.4/10.5 브랜치) | https://github.com/MariaDB/server/blob/10.5/storage/innobase/handler/ha_innodb.cc |
| G2 | 소스 sys_vars.cc / sql_const.h | https://github.com/MariaDB/server/blob/10.5/sql/sys_vars.cc , https://github.com/MariaDB/server/blob/10.5/sql/sql_const.h |

### 2.1 메모리 — 글로벌

| 구분 | 변수 | 10.4 기본값 | 10.5 기본값 | 공식 권장/산정 기준 (원문 요지) | 출처 |
|---|---|---|---|---|---|
| InnoDB | `innodb_buffer_pool_size` | `134217728` (128MiB) | 동일 | "InnoDB 테이블 위주 서버에서 조정할 **최우선 변수**. 이런 환경에서는 전체 메모리의 **최대 80%**까지 설정 가능"(D2). Memory Allocation 문서: "대부분 InnoDB라면 **가용 RAM의 60~70%**"(D3). Buffer Pool 문서: active data set 대부분을 담을 것, warm-up 후 `innodb_buffer_pool_reads`가 `read_requests` 증가분의 1% 미만이면 적정, swap 유발 금지(D4) | D2, D3, D4, G1 |
| InnoDB | `innodb_buffer_pool_instances` | `8` (단, pool < 1GB면 `1`, 10.2.2+) | **10.5.1부터 deprecated & ignored — 크기와 무관하게 항상 단일 인스턴스로 동작**, 10.6에서 제거 | 10.3의 context-switch 오버헤드 감소 개선으로 "권장 인스턴스 수는 128GB당 1개"로 변경되었다가 10.5.1부터 다중 인스턴스 자체가 폐지(MDEV-15058) | D2, D10 |
| InnoDB | `innodb_log_file_size` | `50331648` (48MB) | `100663296` (96MB) | "값이 클수록 체크포인트 플러시 감소 → 디스크 I/O 절감, 단 크래시 복구 시간 증가. 10.5에서 크래시 복구가 개선되어 기본값이 상향됐고, buffer pool 크기보다 크게 잡아도 안전함"(D2). 소스: 10.4 `48 << 20`, 10.5 `96 << 20` (G1) | D2, G1 |
| InnoDB | `innodb_log_files_in_group` | `2` | **10.5.2부터 deprecated & ignored (표기상 기본 `1`)**, 10.6에서 제거 | 10.5부터 redo log는 **단일 파일(ib_logfile0)**. 10.4의 총 용량 = `innodb_log_file_size × innodb_log_files_in_group`(D5). 10.5에서 이 변수를 설정해도 무시되고 변경 시 경고 발생(MDEV-21990) | D2, D5, D10 |
| InnoDB | `innodb_log_buffer_size` | `16777216` (16MB) | 동일 | "값을 늘리면 커밋 전 디스크 I/O 없이 더 큰 트랜잭션 실행 가능". 권장 산정 공식은 없음(기본값만 존재) | D2, G1 |
| InnoDB | `innodb_adaptive_hash_index` | `ON` | **`OFF`** (10.5 변경, MDEV-20487) | 주로 읽기 전용 워크로드에서만 도움, DROP/ALTER/TRUNCATE 등에서 성능 저하 가능해 기본값이 OFF로 변경됨 | D2, D10 |
| 기타 | `key_buffer_size` | 128M | — | MyISAM 전용. "InnoDB 위주라면 16M~64M으로 작게"(D3) | D3 |

### 2.2 메모리 — 커넥션당(per-connection/per-thread) 버퍼

| 구분 | 변수 | 10.4 기본값 | 10.5 기본값 | 공식 권장/산정 기준 (원문 요지) | 출처 |
|---|---|---|---|---|---|
| 정렬 | `sort_buffer_size` | `2097152` (2M) | 동일 | "정렬을 수행하는 **각 세션**이 이 크기의 버퍼를 할당". OLTP처럼 소규모 정렬이 많으면 감소 검토, 16K는 최소 권장선. 일부 배포판은 기본값을 올려 둠 — 배포판 확인 필요 | D1, G2 (`MAX_SORT_MEMORY 2048*1024`) |
| 조인 | `join_buffer_size` | `262144` (256KB) | 동일 | "인덱스를 못 쓰는 쿼리(풀 스캔)용 버퍼의 **최소 크기** — 조인은 항상 이 최소 크기를 할당함. **전역은 낮게, 필요한 세션만 높게** 두는 것이 최선" | D1 |
| 순차읽기 | `read_buffer_size` | `131072` (128KB) | 동일 | "순차 스캔을 수행하는 **각 스레드**가 **스캔하는 테이블마다** 이 크기의 버퍼를 할당"(MyISAM/Aria/MERGE 대상) | D1 |
| 랜덤읽기 | `read_rnd_buffer_size` | `262144` (256KB) | 동일 | "키 정렬 후 정렬된 순서로 행을 읽을 때 사용. 과도한 메모리 사용을 피하려면 **필요한 세션에서만** 늘리라" | D1 |
| 임시테이블 | `tmp_table_size` | `16777216` (16MB) | 동일 | 메모리 내부 임시 테이블 최대 크기. `max_heap_table_size`가 더 작으면 **둘 중 작은 값**이 적용. `Created_tmp_disk_tables/Created_tmp_tables` 비율로 판단 | D1 |
| 임시테이블 | `max_heap_table_size` | `16777216` (16MB) | 동일 | MEMORY 테이블 및 내부 in-memory 임시 테이블 상한(위와 동일한 min 로직) | D1 |
| 관측 | `performance_schema` | `OFF` | `OFF` | 기본 OFF이므로 메모리 할당 없음. 활성 시 하위 크기 변수들은 기본 `-1`(자동 산정). 총량 산정 공식은 공식 문서에 없음 | D9 |

### 2.3 커넥션/스레드

| 구분 | 변수 | 10.4 기본값 | 10.5 기본값 | 공식 권장/산정 기준 (원문 요지) | 출처 |
|---|---|---|---|---|---|
| 커넥션 | `max_connections` | `151` | `151` | 동시 클라이언트 연결 최대 수. SUPER(또는 CONNECTION_ADMIN)용 1개 예약. 산정 가이드: `max_used_connections` 모니터링 + "too many connections은 슬로우 쿼리 등 병목의 증상일 수 있음". systemd 기본 TasksMax(약 4,915)가 상한을 제한할 수 있음(10.4.33+는 `TasksMax=infinity` 유닛 기본 탑재, MDEV-30236). 범위 10~100000 | D1, D15, G2 (`MAX_CONNECTIONS_DEFAULT 151`) |
| 스레드 | `thread_cache_size` | `256` | `256` | 초당 연결 수가 많은 서버에서 효과. miss rate = `threads_created/connections`. **max_connections보다 크면 max_connections 값으로 자동 제한**. thread pool 활성 시 무시됨 | D1, G2 |
| 테이블캐시 | `table_open_cache` | `2000` | `2000` | 인스턴스당 캐시 오픈 테이블 최대 수(하드 리밋 아님). `Opened_tables/Uptime` 증가율로 판단 — 급증하면 증가, 정체면 감소 검토. fd 소모 증가에 유의(MyISAM은 테이블당 fd 2개) | D1, D15 |
| 테이블캐시 | `table_open_cache_instances` | `8` (10.2.2+) | `8` | 초기 1개 인스턴스로 시작, 경합 감지 시 자동 증가(다시 감소하지 않음). "기본 8은 100 CPU 코어까지 감당 가능, 그 이상 시스템이면 증가 검토" | D1, D15 |
| 테이블정의 | `table_definition_cache` | `400` | `400` | .frm 테이블 정의 캐시 수. fd를 쓰지 않고 table_open_cache보다 훨씬 작아 부담 적음. 테이블 수가 많으면 증가 검토 | D1 |
| 타임아웃 | `wait_timeout` | `28800` (8h) | 동일 | 비인터랙티브 연결 유휴 종료 시간(초) | D1, G2 (`NET_WAIT_TIMEOUT 8*60*60`) |
| 타임아웃 | `interactive_timeout` | `28800` (8h) | 동일 | CLIENT_INTERACTIVE 연결의 유휴 종료 시간 | D1 |
| fd | `open_files_limit` | **autosized** | 동일 | **공식 자동 산정식: `MAX(max_connections×5, max_connections + table_open_cache×2)`**. OS hard limit을 초과할 수 없어 systemd/limits.conf 병행 필요 | D1 |

### 2.4 InnoDB 영속성/플러시

| 구분 | 변수 | 10.4 기본값 | 10.5 기본값 | 공식 권장/산정 기준 (원문 요지) | 출처 |
|---|---|---|---|---|---|
| 영속성 | `innodb_flush_log_at_trx_commit` | `1` | `1` | `1`=커밋마다 로그 버퍼 기록+플러시(완전한 ACID). `0`=매초 기록·플러시(서버 크래시 시 최대 1초 유실). `2`=커밋마다 기록, 플러시는 매초(OS/정전 유실 가능). binlog와 함께 `1`(+`sync_binlog=1`)이 최고 내결함성 | D2 |
| 플러시 | `innodb_flush_method` | `fsync` (Unix) | `fsync` (Unix) — **10.6에서 `O_DIRECT`로 변경** | "기본은 fsync였으나 MariaDB 10.6에서 O_DIRECT로 변경. 이중 기록(파일시스템 캐시+디스크) 페널티 제거"(D6). 10.4/10.5 소스 모두 Unix 기본 `SRV_FSYNC`로 확정(G1). 통합 변수 문서(D2)의 "fsync (only in MariaDB < 10.5)" 표기는 개별 문서·소스와 모순되는 문서 오류로 판단(2.9 미확인 목록 참조) | D6, G1 |
| I/O | `innodb_io_capacity` | `200` | `200` | 단위는 **초당 페이지 수**(`innodb_page_size` 기준). "사용 중인 드라이브의 IOPS에 맞출 것". 공식 표: SATA HDD 100–200 / SATA SSD 2,000–20,000 / NVMe 20,000–80,000+. 단 **체크포인트 플러시만 스로틀**하고 `innodb_flush_sync=ON`(기본)이면 긴급 시 무시됨 | D2, D7, G1 |
| I/O | `innodb_io_capacity_max` | `2000` 또는 `innodb_io_capacity`의 2배 중 큰 값 | 동일 | 비상 시 팽창 상한 | D2, D7 |
| 테이블스페이스 | `innodb_file_per_table` | `ON` | `ON` | 테이블별 개별 테이블스페이스. page compression은 file-per-table에서만 사용 가능 | D2 |
| I/O 스레드 | `innodb_read_io_threads` | `4` | `4` — 단 **의미 변경**: 10.5부터 값×256 = 동시 async 읽기 요청 상한(기본 4×256=1024) | 10.5의 InnoDB Background Thread Pool이 구형 I/O 스레드를 대체(MDEV-16264). 다중 인스턴스 서버에서 시스템 한계 초과 시 감소 검토 | D2, D10, G1 |
| I/O 스레드 | `innodb_write_io_threads` | `4` | `4` (위와 동일하게 의미 변경) | 동일 | D2, G1 |

### 2.5 기타 운영 항목

| 구분 | 변수 | 10.4 기본값 | 10.5 기본값 | 공식 권장/산정 기준 (원문 요지) | 출처 |
|---|---|---|---|---|---|
| DNS | `skip_name_resolve` | `OFF` | `OFF` | ON이면 IP만 사용(호스트명 미해석, GRANT의 host는 IP/localhost여야 함). **성능 관련 공식 권장 문구는 없음** — "일부 컨테이너 설정이 명시적으로 ON"이라는 언급만 존재 | D1 |
| 슬로우로그 | `slow_query_log` | `0` (OFF) | 동일 | 기본 비활성. 활성 시 `${hostname}-slow.log`를 datadir에 기록 | D1, D14 |
| 슬로우로그 | `long_query_time` | `10.000000` (초, 마이크로초 지정 가능) | 동일 | 공식 문서 예시는 5.0초 설정 방식 제시(권장값 아닌 예시) | D1, D14 |
| 슬로우로그 | `log_queries_not_using_indexes` | `OFF` | `OFF` | 인덱스 미사용 쿼리를 실행시간과 무관하게 기록. 10.3.1+에서 `log_slow_filter='not_using_index'`로 매핑. `min_examined_row_limit` 병용 안내 | D1, D14 |
| 패킷 | `max_allowed_packet` | `16777216` (16M) | 동일 | "최대 BLOB 크기에 맞추고 1024 배수로. 변경 시 클라이언트 측도 변경할 것(클라이언트 기본 1GB)" | D1, G2 |
| 캐릭터셋 | `character_set_server` | `latin1` | `latin1` — **차이 없음. `utf8mb4`는 11.6.0부터 기본** | Debian/Ubuntu 일부 배포판은 기본이 다를 수 있음(공식 주의 문구) | D1 |
| 콜레이션 | `collation_server` | `latin1_swedish_ci` | `latin1_swedish_ci` | charset 변경 시 해당 charset 기본 콜레이션이 자동 지정 | D1 |
| MariaDB 고유 | `aria_used_for_temp_tables` | `ON` | `ON` — **10.5에서도 변경 없음** | **read-only 표시 변수**. on-disk 내부 임시 테이블에 Aria 사용(OFF 시 MyISAM). 기본 변경은 빌드 시 `--with-aria-tmp-tables` 옵션으로만 가능. 런타임 설정 불가 → config 튜닝 대상 아님 | D8 |
| MariaDB 고유 | `default_tmp_storage_engine` | `NULL` (=`default_storage_engine` 값 따름) | 동일 | CREATE TEMPORARY TABLE의 기본 엔진(내부 임시 테이블 아님) | D1 |
| 인증 | `unix_socket` 플러그인 | **10.4부터 기본 설치 + `root@localhost`에 기본 적용** (MDEV-12484) | 동일 | `root@localhost`는 `unix_socket OR mysql_native_password USING 'invalid'`로 생성 — OS root가 `sudo mariadb`로 **비밀번호 없이** 로그인 가능. 비밀번호 로그인은 SET PASSWORD로 활성화 필요. **원격 TCP 접속에는 무관**(계정이 localhost 전용). 비활성화: `[mariadb] unix_socket=OFF` | D11, D12, D13 |

### 2.6 커넥션당 메모리 곱 구조 (공식 문서 근거)

MariaDB Memory Allocation 문서(D3)의 3계층 분류:

1. **Fixed global**: `innodb_buffer_pool_size`, `key_buffer_size`, `aria_pagecache_buffer_size` 등
2. **Dynamic global**: `table_open_cache`, `table_definition_cache`, `thread_cache_size` 등
3. **Per-connection/per-query**: `join_buffer_size`, `read_buffer_size`, `sort_buffer_size`, `mrr_buffer_size`, `max_heap_table_size`/`tmp_table_size` 임시 테이블

**곱의 발생 원리(D1)**:
- `sort_buffer_size`: "정렬을 수행하는 **각 세션**이 이만큼 할당" → 세션(커넥션)마다 발생
- `read_buffer_size`: "순차 스캔하는 **각 스레드**가 **테이블마다** 할당" → 커넥션 × 스캔 테이블 수 이중 곱
- `join_buffer_size`: "**조인은 항상 최소 크기를 할당**" → 인덱스 없는 조인 단계마다 버퍼 발생
- 최악의 경우 소요: `연결 수 × (sort + read×스캔테이블 + join×조인단계 + tmp)` 형태로 증가

**공식 경고 문구(D3)**:
- "메모리 문제의 원인은 둘 중 하나: 글로벌 캐시가 너무 크거나, **현재 동시성 대비 per-connection 버퍼가 너무 크거나**"
- "**큰 per-connection 버퍼는 동시에 사용하는 세션이 적을 때만 안전하다**"
- "`max_connections` 같은 한계 변수는 스스로 메모리를 할당하지 않지만 **최악 경우 피크 메모리 상한을 끌어올린다**"
- "max_connections를 실제 트래픽에 충분하되, **최악의 per-connection 버퍼 합이 RAM을 소진하지 않을 만큼만** 유지하라"
- 스레드 자체 비용: "각 스레드는 약 200KB 수준을 사용했다. max_connections > 1000이면 대략 200MB 이상"(thread_stack 예시 299,008 bytes)
- MySQLTuner류 툴의 "Maximum possible memory usage: 266% of RAM"은 **상한이지 예측이 아니다** — "모든 커넥션이 활성이고 모두 큰 per-query 버퍼를 동시 사용한다고 가정한 값"

**산정 지침(D3)**: 총 RAM이 아니라 **가용 RAM**(OS·다른 서비스 제외, 컨테이너면 cgroup limit) 기준으로 산정. InnoDB 위주면 buffer pool을 가용 RAM의 60~70%로 시작하고 per-connection 버퍼는 "전역은 낮게, 필요한 세션만 SET SESSION으로 높게" 운영.

### 2.7 기본값 그대로 운영 시 문제 되는 포인트 (공식 근거만)

1. **`innodb_buffer_pool_size` 128MiB** — "InnoDB 테이블 위주 DB 서버에서 조정할 최우선(primary) 값"(D2). 데이터 셋이 수 GB 이상이면 기본값으로는 버퍼 풀이 거의 무의미. 적정 판정 기준 제공(D4 히트율 1% 룰)
2. **`innodb_log_file_size` 48MB (10.4)** — "값이 클수록 체크포인트 플러시 활동 감소로 디스크 I/O 절감"(D2). MariaDB 스스로 10.5에서 기본을 48MB→96MB로 상향한 사실이 작은 로그의 비용을 공식 시인하는 근거. 쓰기 많은 10.4 서버는 명시 설정 검토 대상
3. **`character_set_server` latin1** — 10.4/10.5 기본이 latin1(콜레이션 latin1_swedish_ci). utf8mb4가 필요한 서비스는 명시 설정 필요. 표 사용 DB에서 신규 객체가 latin1으로 생성될 수 있음(11.6부터 utf8mb4 기본). Debian/Ubuntu 배포판 빌드는 기본이 다를 수 있어 실제 서버에서 `SHOW VARIABLES` 확인 필수
4. **`slow_query_log` OFF + `long_query_time` 10초** — 슬로우 쿼리 가시성 0인 상태로 운영. 튜닝·진단의 전제 조건이므로 활성화가 우선 검토 대상
5. **`unix_socket` root 기본 적용 (10.4+)** — OS root 권한 확보 시 비밀번호 없이 MariaDB root 로그인 가능(D12/D13). 원격 TCP 접속 자체는 root@localhost 계정이라 불가능. OS root 접근 통제가 약한 서버는 `unix_socket=OFF` 또는 `SET PASSWORD` 검토. 보안 정책 사항이며 성능 튜닝은 아님
6. **`max_connections` 151 + systemd TasksMax** — 연결을 늘려도 systemd 기본 TasksMax(약 4,915)가 실질 상한이 될 수 있음. 커뮤니티 서버는 10.4.33+ 유닛부터 `TasksMax=infinity`인데 **10.4.12/10.4.21은 해당 패치 이전**이므로 systemd 유닛 수동 확인 필요
7. **`innodb_adaptive_hash_index` ON (10.4만)** — DROP/ALTER/TRUNCATE 등에서 성능 저하 가능해 10.5에서 기본 OFF로 변경됨(MDEV-17492/20487). 10.4에서 DDL 잦은 시스템은 OFF 검토 근거
8. **`aria_used_for_temp_tables`은 config 튜닝 대상 아님** — read-only 변수로 빌드 타임 결정. "10.5에서 InnoDB로 바뀌었다"는 통설은 공식 문서상 근거 없음
9. **`skip_name_resolve`는 성능 관련 공식 권장 없음** — DNS 지연 방지 목적의 ON 설정은 컨테이너 사례 언급만 존재, 공식 권장값 없음

### 2.8 공식 튜닝 문서 지도

| 문서명 | URL | 다루는 범위 |
|---|---|---|
| Server System Variables | https://mariadb.com/docs/server/server-management/variables-and-modes/server-system-variables | 전체 서버 시스템 변수 통합 레퍼런스(기본값/범위/Dynamic 여부) |
| InnoDB System Variables | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables | InnoDB 변수 전체: buffer pool, redo log, flush, io_capacity, io_threads |
| MariaDB Memory Allocation | https://mariadb.com/docs/server/ha-and-performance/mariadb-memory-allocation | 메모리 3계층 구조, buffer pool/key_buffer 산정, per-connection 버퍼 경고, query cache·NUMA·swappiness 운영 가이드 |
| InnoDB Buffer Pool | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-buffer-pool | buffer pool 개념, 사이징(히트율 1% 룰), 동적 변경 |
| Setting InnoDB Buffer Pool Size Dynamically | https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/system-variables/setting-innodb-buffer-pool-size-dynamically | 재시작 없는 buffer pool 크기 변경 절차 |
| InnoDB Redo Log | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-redo-log | redo log 구조, log_file_size/logs_in_group, log group capacity 공식, 10.5 단일 파일화 |
| InnoDB Flush Method | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-flush-method | fsync/O_DSYNC/O_DIRECT/O_DIRECT_NO_FSYNC 의미, 10.6 기본값 변경 배경 |
| InnoDB Page Flushing | https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-page-flushing | io_capacity/io_capacity_max 스로틀 범위, 스토리지별 IOPS 권장 표, 10.5 아키텍처 변경 |
| Aria System Variables | https://mariadb.com/docs/server/server-usage/storage-engines/aria/aria-system-variables | aria_used_for_temp_tables, aria_pagecache 등 |
| Performance Schema System Variables | https://mariadb.com/docs/server/reference/system-tables/performance-schema/performance-schema-system-variables | performance_schema ON/OFF 및 자동 사이징(-1) 변수 |
| Optimizing table_open_cache | https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/system-variables/optimizing-table_open_cache | table_open_cache 산정 로직(Opened_tables 비율), 인스턴스 자동 확장 |
| Handling Too Many Connections | https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/system-variables/handling-too-many-connections | too many_connections 대응, max_used_connections 모니터링 |
| Optimization and Tuning (섹션 인덱스) | https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning | 튜닝 문서 총람: Buffers/Caches/Threads, OS 최적화, 인덱스, Optimizer Hints |
| Slow Query Log (Overview) | https://mariadb.com/docs/server/server-management/server-monitoring-logs/slow-query-log/slow-query-log-overview | slow_query_log 관련 변수 운용 |
| Authentication from MariaDB 10.4 | https://mariadb.com/docs/server/security/user-account-management/authentication-from-mariadb-10-4 | 10.4 인증 구조 변경: unix_socket root 기본, 다중 인증 플러그인 |
| What is MariaDB 10.4 / 10.5 | https://mariadb.com/docs/release-notes/community-server/old-releases/10.4/what-is-mariadb-104 , https://mariadb.com/docs/release-notes/community-server/old-releases/10.5/what-is-mariadb-105 | 버전별 전체 변경사항(변수 기본값 변경/deprecated 목록 포함) |
| Differences in MariaDB in Debian (and Ubuntu) | https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/installing-mariadb/troubleshooting-installation-issues/installation-issues-on-debian-and-ubuntu/differences-in-mariadb-in-debian-and-ubuntu.md | 배포판별 기본값 차이(charset, socket 등) — 실서버 값 확인 시 참조 |

### 2.9 미확인 목록 (문서 간 불일치 포함)

1. **"System Variables Changed in MariaDB 10.5" 단독 페이지**: 예전 KB 슬러그가 새 docs에서 검색 페이지로 리다이렉트되어 단독 문서 확보 불가. 대신 10.5 릴리스 변경 문서(D10)의 "InnoDB New Defaults / Removed or Deprecated Variables" 섹션 + 개별 변수 문서 + 소스 코드로 대체 검증
2. **D2(innodb_flush_method 기본값 표기) 내부 불일치**: 통합 문서는 "fsync (only in MariaDB < 10.5)"로 적고 있으나, 개별 문서(D6: "changed to O_DIRECT in MariaDB 10.6")와 소스 코드(10.4·10.5 모두 Unix 기본 `SRV_FSYNC`)는 **10.4/10.5 모두 fsync**로 일치. 통합 문서 표기를 오류로 판단했으나 MariaDB측 정정 여부는 미확인
3. **10.4.12 vs 10.4.21 간 기본값 차이**: 조사한 전체 변수에서 두 패치 버전 사이 기본값 변경 근거 없음. 단 `innodb_buffer_pool_size`의 최소값이 10.4.23에서 페이지 크기별 세분화되는 변경이 있었음(기본값과 무관)
4. **배포판(Debian/Ubuntu) 빌드 기본값 상세 대조**: 공식 문서가 차이 존재를 명시하나(sort_buffer_size, charset 등) 실제 배포판별 수치 대조는 미실시 — 서버 패키지 출처 확인 후 `SHOW VARIABLES` 실측 필요
5. **performance_schema 활성 시 총 메모리 소요량 산정 공식**: 공식 문서에 자동 사이징(-1) 방식만 기술, 총량 공식 미상
6. **커넥션당 고정 메모리의 정밀 공식**: D3이 "스레드당 약 200KB(과거 기준), thread_stack 예시 299,008 bytes"까지만 제공. 버전별 정밀 값은 공식 산정식 부재(실측 권장)
7. **key_buffer_size 등 MyISAM/Aria 캐시의 정밀 기본값**: 조사 우선순위(InnoDB/커넥션) 밖. D3의 권장 문구(16M~64M)만 확보

**섹션 2 종합**: 10.4와 10.5는 대부분 기본값이 동일하나, 10.5에서 구조적으로 달라진 것이 3가지다 — (1) `innodb_buffer_pool_instances` 폐지(단일 인스턴스), (2) `innodb_log_files_in_group` 폐지(단일 redo log 파일)와 `innodb_log_file_size` 기본 48MB→96MB, (3) `innodb_adaptive_hash_index` ON→OFF 및 read/write_io_threads 의미 변경(값×256 async). 하나의 config를 두 버전에 공통 적용할 수 있으나, 10.4에서 `innodb_buffer_pool_instances`/`innodb_log_files_in_group`을 명시 설정한 값은 10.5에서 무시되고(경고 로그), redo log 총용량 산정식이 버전별로 다르다는 점을 표준 문서에 반영해야 한다. `innodb_flush_method`는 두 버전 모두 기본 fsync로 동일(O_DIRECT는 10.6+ 기본).

---

## 3. 커널/OS 튜닝 — 공식 문서 기준

**대상 버전: 10.4.12 / 10.4.21 / 10.5.27 | 스펙 미확정 전제 — 파라미터별 기본값/권장 방향/판정 기준만 정리**

### 3.1 핵심 결론

1. **MariaDB에는 "공식 OS 튜닝 문서"가 존재한다.** MySQL과 달리 분산되어 있으나, 다음 4개 문서가 사실상 공식 OS 레벨 가이드다.
   - `Configuring Linux for MariaDB` — I/O 스케줄러(none/mq-deadline), nofile/core ulimit
   - `Configuring Swappiness` — vm.swappiness = 1 권장
   - `Filesystem Optimizations` — noatime, ext4/XFS/Btrfs, NFS 비권장
   - `Configuring MariaDB for systemd` — LimitNOFILE, fs.nr_open, LimitMEMLOCK, fs.aio-max-nr=1048576
2. **고객 버전(10.4/10.5)은 THP 자체 비활성화 기능이 없다.** MDEV-33279(서버가 `prctl(PR_SET_THP_DISABLE)`로 자체 비활성화)는 10.6.17/10.11.7 이상에만 적용, 10.4/10.5 백포트 없음(태그 소스 확인).
3. **고객 버전(10.4/10.5)은 libaio 방식만 사용**한다. io_uring은 10.6.5+ 도입이므로 `fs.aio-max-nr`가 AIO 상한의 실질 관리 대상이다.
4. 네트워크 세부 파라미터(somaxconn, ip_local_port_range, tcp_tw_reuse)와 vm.overcommit_memory는 **MariaDB Server(InnoDB) 공식 문서에 명시 없음** — ColumnStore/MaxScale 문서에만 존재(구분 필요).

### 3.2 커널/OS 파라미터 표

| 영역 | 파라미터 | 기본 동작 | MariaDB 공식 권장 | kernel.org 일반 권장 (구분) | 출처 URL |
|---|---|---|---|---|---|
| FD | `ulimit -n` (nofile, RLIMIT_NOFILE) | 많은 시스템에서 soft/hard 모두 1024 | "On an active database server, it is very easy to exceed 1024 open file descriptors. Therefore, you may need to increase the soft and hard limits." — limits.conf에 `mysql soft/hard nofile 65535` 예시 제공 | 해당 없음 (rlimit는 OS/POSIX 영역) | https://mariadb.com/kb/en/configuring-linux-for-mariadb/ |
| FD | systemd `LimitNOFILE` | mariadb.service 기본값 별도 지정 없음 | drop-in(`/etc/systemd/system/mariadb.service.d/*.conf`, `systemctl edit mariadb.service`)으로 설정. 주의: "In systemd 234 and later, setting LimitNOFILE=infinity actually sets the open file limit to the value of the kernel's fs.nr_open parameter" / systemd 233 이하는 65536 고정 → "it is generally better to set LimitNOFILE to a very large integer" (예: `LimitNOFILE=1048576`) | systemd 공식 문서 기준 (kernel.org 아님) | https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/systemd/configuring |
| FD | `fs.nr_open` | kernel 기본 1,048,576 (1024*1024) | "The value of the fs.nr_open parameter can be changed permanently by setting the value in /etc/sysctl.conf" — LimitNOFILE 상한과 연동 | kernel.org fs.rst: "maximum number of file-handles a process can allocate. Default value is 1024*1024 (1048576)... Actual limit depends on RLIMIT_NOFILE" | https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/systemd/configuring , https://docs.kernel.org/admin-guide/sysctl/fs.html |
| FD | `fs.file-max` | 시스템 전체 file-handle 상한 (동적 할당) | **MariaDB 문서에 명시 없음** — MariaDB는 프로세스 단위 setrlimit만 사용 | kernel.org fs.rst: "file-max denotes the maximum number of file-handles that the Linux kernel will allocate". 근래 커널은 메모리 여유 시 동적 증가하므로 단일 DB 서버에서 조정 필요성은 낮음 | https://docs.kernel.org/admin-guide/sysctl/fs.html |
| 메모리 | `vm.swappiness` | 기본 60 (kernel.org 기준) | **공식 권장 존재**: "For MariaDB databases, it is recommended to set swappiness to a value of 1." 단 "Since RHEL 6.4, setting swappiness=0 more aggressively avoids swapping out, which increases the risk of OOM killing" — 0이 아니라 1 권장. 완전 swap 비활성화는 "prudent to leave some swap space"로 완권 권장 안 함 | kernel.org vm.rst: 0-200 범위, 기본 60, "An optimal value will require experimentation and will also be workload-dependent" | https://mariadb.com/kb/en/configuring-swappiness/ , https://docs.kernel.org/admin-guide/sysctl/vm.html |
| 메모리 | THP (`/sys/kernel/mm/transparent_hugepage/enabled`) | RHEL 9, openSUSE 15.4+ 등은 `always` 기본 (MDEV-33279 보고 배경) | **직접 지시 문서 없음, 간접 입장 존재**: (a) Memory Allocation 문서 — "Transparent huge pages are often less predictable and can hurt latency, so review your OS defaults and current MariaDB release behavior"; (b) MDEV-33279로 10.6.17+/10.11.7+에서는 서버가 버퍼 풀 할당 후 스스로 THP 비활성화(THP가 OOM 유발 사례 보고). **MySQL(Oracle)과 달리 "THP 비활성화 안내" 전용 KB 문서는 없음** | kernel.org transhuge.rst: `always`/`madvise`/`never` 제어, madvise는 "avoid the risk of consuming more memory resources". DB 부하 직접 권장은 없음 | https://mariadb.com/docs/server/ha-and-performance/mariadb-memory-allocation , https://jira.mariadb.org/browse/MDEV-33279 , https://docs.kernel.org/admin-guide/mm/transhuge.html |
| 메모리 | `vm.overcommit_memory` | 기본 0 (heuristic) | **MariaDB Server(InnoDB) 문서에 명시 없음.** 오직 ColumnStore 문서(권장값 1 — 컬럼 분석 엔진 전용)와 MaxScale 설치 문서/PAM 플러그인 workaround에만 언급 — InnoDB 서버에는 적용 근거 아님 | kernel.org vm.rst: 0=heuristic, 1=always overcommit(OOM 위험 이관), 2=never overcommit. DB 서버 일반 권장은 kernel.org에도 없음 — 인프라 표준(overcommit=2 허용 도메인 판정)과 충돌 시 MariaDB 측 근거는 없으므로 인프라 표준 우선 | https://docs.kernel.org/admin-guide/sysctl/vm.html , https://mariadb.com/docs/analytics/mariadb-columnstore/management/optimizing-linux-kernel-parameters-for-mariadb-columnstore |
| 메모리 | NUMA (`numactl`, `NUMAPolicy`) | 기본 BIOS/커널 정책 | 공식 언급 존재(간접): (a) systemd 문서 변환표 — mariadbd-safe의 `--numa-interleave` 옵션을 systemd에서는 `NUMAPolicy=interleave`(v243+) 또는 `ExecStart=/usr/bin/numactl --interleave=all /usr/sbin/mariadbd ...`로 변환 권장; (b) Memory Allocation 문서 — "Only tune NUMA after you confirm it is part of the problem"(섣부른 NUMA 튜닝 경계) | kernel.org에 NUMA 정책 일반 동작 문서 존재(numactl은 OS 도구) — DB 특화 권장은 MariaDB 문서 기준 | https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/systemd/configuring , https://mariadb.com/docs/server/ha-and-performance/mariadb-memory-allocation |
| 디스크 I/O | I/O 스케줄러 (`/sys/block/DEV/queue/scheduler`) | 최신 커널: NVMe 다수 `none`, SATA/SD `mq-deadline` 등 배포판별 상이 | **공식 권장 존재**: "For optimal IO performance running a database on modern hardware we recommend using the none (previously called noop) scheduler. Recommended schedulers are none, for SSDs and NVMes, and mq-deadline (previously called deadline) for hard disks." 검증 도구로 biolatency(bcc) 권장 — "aim to keep the mean as low as possible" | kernel.org block/switching-sched.rst: mq-deadline/none/bfq/kyber 중 선택, `echo SCHEDNAME > /sys/block/DEV/queue/scheduler`. kernel.org 자체는 장치 유형별 DB 권장 미규정(위 MariaDB 값이 1차 근거) | https://mariadb.com/kb/en/configuring-linux-for-mariadb/ , https://docs.kernel.org/block/switching-sched.html |
| 디스크 I/O | `fs.aio-max-nr` | kernel 기본 65,536 | **공식 언급 존재**: systemd 문서에 `/etc/sysctl.d/50-aio.conf`로 `fs.aio-max-nr=1048576` 권장 — 원문 주석: 'Fix "io_setup(1024) returned Unknown error -11 when running mtr tests"' | kernel.org fs.rst: "aio-nr shows the current system-wide number of asynchronous io requests. aio-max-nr allows you to change the maximum value aio-nr can grow to. If aio-nr reaches aio-nr-max then io_setup will fail with EAGAIN" | https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/systemd/configuring , https://docs.kernel.org/admin-guide/sysctl/fs.html |
| 디스크 I/O | systemd `LimitMEMLOCK` | mariadb.service 기본 지정 없음 | 공식 언급: io_uring 사용 시 필요 — "For io_uring use by innodb on < 5.12 kernels, LimitMEMLOCK=1M". **10.4/10.5는 libaio만 사용하므로 해당 없음, 10.6.5+ io_uring 환경 고려 항목** | systemd 공식 문서 (kernel.org 아님) | https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/systemd/configuring |
| 파일시스템 | 마운트 옵션 `noatime` | 배포판 기본 relatime 다수 | **공식 권장 존재**: "It's unlikely you'll need to record file access time on a database server, and mounting your filesystem with this disabled can give an easy improvement in performance." (로그 파일 atime 보존 필요 시 별도 파일시스템 권장). 파일시스템은 ext4/XFS/Btrfs 권장, NFS는 비권장 | kernel.org는 noatime 일반 동작만 문서화 | https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/operating-system-optimizations/filesystem-optimizations |
| 네트워크 | `net.core.somaxconn` | kernel 기본 4096 (5.4 미만은 128) | **MariaDB Server 문서에 somaxconn 명시 없음.** 단 `back_log` 변수 문서에 "Cannot be set higher than the operating system limit (see the Unix listen() man page)" — listen backlog 상한이 곧 somaxconn이라는 구조적 관계. somaxconn 직접 권장은 MaxScale 25.01 문서와 ColumnStore 문서에만 존재 — 서버(mariadbd)가 아니므로 구분 필요 | kernel.org ip-sysctl.rst: "Limit of socket listen() backlog, known in userspace as SOMAXCONN. Defaults to 4096. (Was 128 before linux-5.4)" | https://mariadb.com/kb/en/server-system-variables/ , https://docs.kernel.org/networking/ip-sysctl.html |
| 네트워크 | `net.ipv4.ip_local_port_range` | kernel 기본 32768-60999 | **MariaDB 공식 문서에 명시 없음** (Server/ColumnStore/MaxScale 모두) | kernel.org ip-sysctl.rst: TCP/UDP local port 선택 범위. WAS/클라이언트 측 아웃바운드 소진(ephemeral port exhaustion) 시 확대 검토 — MariaDB 서버(인바운드 리슨)에는 직접 영향 없음 | https://docs.kernel.org/networking/ip-sysctl.html |
| 네트워크 | `net.ipv4.tcp_tw_reuse` | kernel 기본 2 (loopback만) | **MariaDB 공식 문서에 명시 없음** | kernel.org ip-sysctl.rst: 0=disable, 1=global, 2=loopback only. "It should not be changed without advice/request of technical experts" — 커널 문서 스스로 변경 보수적 접근 권고 | https://docs.kernel.org/networking/ip-sysctl.html |

### 3.3 MariaDB 자동 산정 항목과 커널 튜닝의 상호작용

**open_files_limit (자동 산정)**

KB 원문(Server System Variables): "If set to 0, then MariaDB will calculate a limit based on the following: `MAX(max_connections*5, max_connections + table_open_cache*2)`". "MariaDB sets the limit with setrlimit. MariaDB cannot set this to exceed the hard limit imposed by the operating system."

소스 정확식(MariaDB 10.4/10.5 `sql/mysqld.cc` `adjust_related_options`, 태그별 확인):

```
extra_files = 30
wanted_files = 30 + max_connections + extra_max_connections
              + table_open_cache * 2 * table_open_cache_instances
요청값 = MAX(wanted_files, (max_connections + extra_max_connections) * 5, 명시된 open_files_limit)
files = my_set_max_open_files(요청값)   // setrlimit(RLIMIT_NOFILE) 시도
```

- 기본값 기준 예시(10.4/10.5): `max_connections=151`, `table_open_cache=2000`, `table_open_cache_instances=8` → KB 단순식: MAX(755, 4,151) = 4,151 / 소스 정확식: 30+151+2000×2×8 = 32,181 수준 요청
- 실패 시 경고: "Could not increase number of max_open_files to more than %u (request: %u)" — 이 경고가 커널/OS 한도(nofile hard limit) 부족의 공식 판정 신호
- **상호작용**: (1) systemd 배포 시 `LimitNOFILE`(hard limit)이 autoset값 이상이어야 자동 산정이 관철됨. (2) `LimitNOFILE=infinity`는 systemd 234+에서 `fs.nr_open` 값을 실제로 쓰므로, 100만 수준이 필요하면 `fs.nr_open` sysctl과 `LimitNOFILE` 양쪽을 명시 값으로 맞추는 것이 MariaDB 공식 권장. (3) `fs.file-max`는 시스템 전체 상한(프로세스별 아님)이므로 다중 인스턴스 확장 시에만 검토
- mariadbd-safe 배포 시: `--open-files-limit` 옵션이 `ulimit -n`으로 전달(root 실행 필요, `unlimited` 불가 — MDEV-18410)

**back_log (자동 산정)**

KB 원문: "If not set, set to 0, or the --autoset-back-log option is used, will be autoset to the lower of 900 and (50 + max_connections/5)." 소스(10.4/10.5): `SYSVAR_AUTOSIZE(back_log, MY_MIN(900, (50 + max_connections / 5)))` — 기본 151 커넥션 시 `min(900, 50+30) = 80`.

- **상호작용**: back_log는 OS의 listen() backlog 상한(somaxconn)을 초과할 수 없고, 초과분은 커널이 somaxconn으로 절삭(listen(2) 동작). 즉 `max_connections`를 크게 키워 back_log를 900까지 올리려면 somaxconn도 900 이상이어야 유효 — MariaDB 문서는 somaxconn 이름을 직접 언급하지 않으므로, 인프라 표준의 somaxconn 산정 규칙을 이 지점에 적용해야 한다

**기타 자동 조정 동작 (참고)**

- `table_open_cache_instances`는 open_files_limit 요청량 부족 시 자동 축소 대상 — nofile 한도가 부족하면 테이블 캐시까지 위축된다
- `innodb_use_native_aio`: 10.4/10.5에서 기본 ON(소스 `MYSQL_SYSVAR_BOOL(use_native_aio,... TRUE)` 확인). 시작 시 `io_setup(1, ...)` probe로 커널 AIO 지원 검사 후 문제 감지 시 OFF로 강전환. **AIO 이점의 전제는 `innodb_flush_method=O_DIRECT`인데, 10.4/10.5 기본값은 `fsync`**(10.5 소스 `SRV_FSYNC` 확인, O_DIRECT 기본화는 10.6+) — libaio 사용 여부와 별개로 flush_method 검토가 선행 과제
- libaio 상한 소진 증상: `io_setup(1024) returned Unknown error -11`(-EAGAIN) — MariaDB 공식 systemd 문서가 `fs.aio-max-nr=1048576` 권장의 직접 근거

**`innodb_numa_interleave` 문서-소스 불일치 발견**: 태그 `mariadb-10.4.12`/`mariadb-10.4.21`/`mariadb-10.5.27` 소스 모두 `#ifdef HAVE_LIBNUMA` 하에 변수가 존재(기본 OFF)하나, KB innodb-system-variables 문서는 "Removed: MariaDB 10.2.23, 10.3.14, 10.4.4"로 표기. 공식 패키지에서 libnuma 미포함 빌드로 "Unknown variable" 장애 사례 존재(MDEV-21399, MDEV-18860, MDEV-12924). 실서버 적용 전 `mariadbd --verbose --help | grep numa`로 해당 바이너리 포함 여부 확인 필수.

### 3.4 MariaDB 공식 문서에 명시 없는 항목 (추측 배제 — 구분 목록)

| 항목 | 근거 상태 | 참고 (MariaDB 생태계 내 유사 언급) |
|---|---|---|
| `vm.overcommit_memory` (InnoDB 서버 기준) | MariaDB Server 문서에 명시 없음 | ColumnStore 문서(값 1, 컬럼 엔진 전용), MaxScale 설치 문서, PAM 플러그인 workaround에만 존재. PostgreSQL(값 2 권장)과 달리 MariaDB는 공식 입장 없음 → 병설 판정 시 MariaDB 측 근거 공백 유의 |
| `net.core.somaxconn` 직접 권장 | MariaDB Server(mariadbd) 문서에 명시 없음 | back_log 문서의 "OS limit(listen() man page)" 간접 언급만 존재. MaxScale 25.01/ColumnStore 문서는 somaxconn 명시하나 서버 아님 |
| `net.ipv4.ip_local_port_range` | MariaDB 문서 전체에서 언급 없음 | 해당 없음 |
| `net.ipv4.tcp_tw_reuse` | MariaDB 문서 전체에서 언급 없음 | 해당 없음 (kernel.org도 "전문가 조언 없이 변경 금지" 명시) |
| `fs.file-max` | MariaDB 문서에 명시 없음 | open_files_limit은 프로세스 rlimit 기반 |
| THP 비활성화 직접 지시 | "disable THP"를 지시하는 MariaDB 전용 문서 없음 | Memory Allocation 문서의 주의 문구 + MDEV-33279(10.6.17+ 자체 비활성화)가 간접 입장. MySQL(Oracle)에는 전용 안내 문서가 있는데 MariaDB에는 없음 |
| dirty_ratio / dirty_background_ratio (InnoDB 서버 기준) | MariaDB Server 문서에 명시 없음 | ColumnStore 문서에만 값 존재(5/10) |
| NUMA 적극 활성화 권장 | "NUMA를 켜라"는 문서 없음 | 오히려 "Only tune NUMA after you confirm it is part of the problem"(경계 권고) |

### 3.5 공식 OS 튜닝 문서 지도 (분산 구조)

MariaDB KB의 OS 레벨 최적화 문서는 단일 통합 문서가 아니라 3개 영역에 분산:

1. **HA & Performance > Optimization and Tuning > Operating System Optimizations** 섹션
   - Filesystem Optimizations (noatime/ext4/XFS/Btrfs, NFS 비권장): https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/operating-system-optimizations/filesystem-optimizations
   - Storage I/O: Buffering and Persistence (OS 비휘발성 보장 개념 정의)
2. **Server Management > Deployment > Configuring MariaDB > Advanced Configuration**
   - Configuring Linux for MariaDB (I/O 스케줄러 none/mq-deadline, nofile/core ulimit): https://mariadb.com/kb/en/configuring-linux-for-mariadb/
   - Configuring Swappiness (vm.swappiness = 1): https://mariadb.com/kb/en/configuring-swappiness/
3. **Server Management > Starting and Stopping > systemd (Linux)**
   - Configuring MariaDB for systemd (LimitNOFILE/fs.nr_open/LimitMEMLOCK/fs.aio-max-nr=1048576, numactl/NUMAPolicy): https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/systemd/configuring
   - mariadbd-safe (ulimit -n/-c 전달): https://mariadb.com/docs/server/server-management/starting-and-stopping-mariadb/mariadbd-safe

별도로 **MariaDB ColumnStore 전용 커널 파라미터 문서**가 존재하나(overcommit_memory=1, dirty_ratio=10, tcp_max_syn_backlog=8192 등 표 형식 권장값 — https://mariadb.com/docs/analytics/mariadb-columnstore/management/optimizing-linux-kernel-parameters-for-mariadb-columnstore) 이는 컬럼형 분석 엔진 전용으로 InnoDB 기반 구성(10.4/10.5)에는 적용 근거가 아니다. PostgreSQL+MongoDB 병설 금지류의 불변량에 준하는 MariaDB 측 병설 규정은 공식 문서에 없다.

### 3.6 고객 버전(10.4.12/10.4.21/10.5.27) 특화 판정 기준

| 항목 | 10.4/10.5 현황 | 판정 |
|---|---|---|
| THP | MDEV-33279 미적용(10.6.17+/10.11.7+ 전용) | OS 레벨 `never`/`madvise` 검토 필요 — 단 "MariaDB 직접 지시 문서 없음" 표기 유지. Memory Allocation 문서가 방향성 근거 |
| AIO | libaio 고정(io_uring은 10.6.5+) | `fs.aio-max-nr` 검토 근거 명확(공식 문서 1048576 예시). LimitMEMLOCK은 불필요(libaio는 mlock 안 씀) |
| innodb_flush_method | 기본 fsync(소스 확인) | native AIO 이점은 O_DIRECT 병행 시 — 튜닝 안건으로 분리 |
| open_files_limit | KB 공식 + 소스 정확식 동일 구조(10.4/10.5 태그 확인) | autoset 관철을 위한 LimitNOFILE/fs.nr_open 세트 검토 |
| swappiness | 버전 무관 | 공식 권장 1 적용 가능 |

---

## 4. 종합 — 서버 튜닝 필요 여부 판정

### 4.1 원천 질문에 대한 답변

**Q1. "원활한 사용을 위한 서버 튜닝이 필요한가?"**

**판정: 필요하며, 그 이전에 버전 문제가 선결 과제다.** 근거:

| 레이어 | 판정 | 근거 |
|---|---|---|
| 버전/EOL | **선결 과제** | 세 버전 모두 시리즈 EOL 경과(10.4: 2024-06-18, 10.5: 2025-06-24). 10.4.12는 RCE 2건 포함 미수정 CVE 78개 노출(섹션 1.7). 튜닝으로 해소되지 않는 위험이다 |
| 서버 config | **필요** | 기본값 방치 시 문제 포인트 확인: `innodb_buffer_pool_size` 128MiB(공식 "최우선 조정 변수"), `slow_query_log` OFF(진단 가시성 0), 10.4 `innodb_log_file_size` 48MB, charset latin1 기본(섹션 2.7). 데이터 셋이 수 GB 이상이면 기본값 운영 자체가 병목 상태 |
| 커널/OS | **필요(항목 한정)** | 공식 권장 존재: `vm.swappiness=1`, I/O 스케줄러 none(SSD/NVMe)·mq-deadline(HDD), `noatime`, LimitNOFILE+`fs.nr_open`, `fs.aio-max-nr=1048576`. 10.4/10.5는 THP 자체 비활성화 기능 없어 OS 레벨 점검 필요(섹션 3.1, 3.6) |

**Q2. "버전에 맞는 MariaDB config 설정이 가능한가?"**

**판정: 가능하다.** 10.4와 10.5의 기본값 매트릭스(섹션 2.1~2.5)와 구조 차이 3건(`innodb_buffer_pool_instances` 폐지, redo log 단일 파일화+기본 96MB, `innodb_adaptive_hash_index` OFF)가 소스 코드까지 검증돼 있다. 공통 config 1본 + 버전별 차등 블록 구성이 가능하며, 10.4→10.5 이행 시 무시/제거되는 변수 목록(섹션 1.4)도 확보됐다. **단, 최종 수치는 서버 스펙(RAM/코어/인스턴스)과 워크로드 확인 전에는 산정하지 않는다**(공식 산정 기준: buffer pool = 가용 RAM의 60~70%, 커넥션당 버퍼는 "전역 낮게 + 세션만 높게" — 섹션 2.6).

**Q3. "서버 커널 튜닝은?"**

**판정: 가능하며 공식 문서 기준 항목이 특정돼 있다.** 반면 somaxconn·overcommit·ip_local_port_range 등은 MariaDB Server 공식 문서에 근거가 없어(섹션 3.4) 인프라 표준 측 근거로만 접근해야 한다. 특히 `vm.overcommit_memory`는 PostgreSQL(값 2 권장)과 달리 MariaDB 공식 입장이 없어, 기존 도메인과 병설 판정 시 근거 공백을 유의한다.

### 4.2 권장 실행 순서

```mermaid
graph TD
    A["1단계: 응급 조치 (즉시)<br/>10.4.12→10.4.21 이상 패치업<br/>RCE 2건 노출 제거"] --> B["2단계: 현황 데이터 수집<br/>스펙·SHOW VARIABLES/STATUS·<br/>systemd 유닛·디스크/스케줄러"]
    B --> C["3단계: 튜닝 값 산정<br/>buffer pool 60~70%·커널 파라미터<br/>버전별 config 차등 블록"]
    C --> D["4단계: LTS 이행 계획<br/>10.11/11.4/11.8/12.3<br/>클린 셧다운+mysql_upgrade"]
    style A fill:#f8d7da,stroke:#dc3545
    style C fill:#d4edda,stroke:#28a745
    style D fill:#e2e3e5,stroke:#6c757d
```

### 4.3 튜닝 필요 여부 판정용 데이터 수집 체크리스트 (현장 확인 항목)

| 구분 | 수집 항목 | 확인 명령/위치 | 판정 용도 |
|---|---|---|---|
| 스펙 | RAM/코어/인스턴스 수, 전용 vs 공용 | 서버 사양 | buffer pool·커넥션 산정 |
| 설정 | 현재 my.cnf + 실측값 | `SHOW VARIABLES` (배포판 기본값 차이 — 섹션 2.9) | 기본값 방치 여부 판정 |
| 버퍼 풀 | 히트율 | `SHOW GLOBAL STATUS` — `Innodb_buffer_pool_reads` vs `read_requests` (D4 1% 룰) | buffer pool 증량 필요성 |
| 임시 테이블 | 디스크 유출 비율 | `Created_tmp_disk_tables / Created_tmp_tables` | `tmp_table_size` 조정 |
| 커넥션 | 실사용 피크 | `max_used_connections`, `threads_created/connections` | `max_connections`·`thread_cache_size` |
| 테이블 캐시 | 오픈 율 | `Opened_tables / Uptime` | `table_open_cache` |
| systemd | TasksMax·LimitNOFILE | `systemctl cat mariadb.service` — **10.4.12/10.4.21은 TasksMax 패치(MDEV-30236) 이전이라 필수 확인** | 커넥션·fd 상한 |
| 커널 | THP/스케줄러/swappiness/aio | `/sys/kernel/mm/transparent_hugepage/enabled`, `/sys/block/*/queue/scheduler`, `sysctl vm.swappiness fs.aio-nr` | 섹션 3 항목 점검 |
| AIO | libaio 사용 현황 | `fs.aio-nr` vs `fs.aio-max-nr` (소진 시 io_setup EAGAIN) | aio-max-nr 조정 |
| 복제 | Galera/wsrep 사용 여부 | `SHOW VARIABLES LIKE 'wsrep%'` | RCE 2건 직결 노출 판정 |
| 로그 | 슬로우 쿼리 로그 상태 | `slow_query_log`, `long_query_time` | 진단 전제 확보 |

### 4.4 TA 결정 필요 사항 (HITL)

1. **MariaDB 표준 가이드 스코프 편입 여부** — 현재 프로젝트 스코프는 Web/WAS/PostgreSQL/PgPool/MongoDB/Linux. MariaDB 편입은 스코프 확장(구조적 결정)으로 TA 승인 필요. 본 문서는 편입 여부와 무관하게 리서치 근거로 유지된다
2. **버전 표준화 방향** — (a) 현 시리즈 유지 + 튜닝만, (b) 10.4→10.5 통일 후 튜닝, (c) LTS(10.11 등) 직접 이행. 튜닝 값 산정 기준 버전이 결정되어야 표준값 작업 착수 가능
3. **서버 스펙·워크로드 전달** — 표준값 산정(buffer pool, max_connections, 커널 매트릭스)의 필수 입력

---

> 본 문서의 리서치 트랙 구성: 섹션 1(버전/EOL), 섹션 2(서버 config), 섹션 3(커널/OS)은 각각 독립 리서치 에이전트가 공식 문서·소스 코드 기준으로 조사했고, 트랙 간 상충 1건(`innodb_log_file_size` 기본값)은 소스 코드 원문(10.4/10.5 브랜치 `ha_innodb.cc`)으로 확정 판정했다. 출처 정책(공식 문서·소스·JIRA·릴리즈 노트만 인용) 준수.
