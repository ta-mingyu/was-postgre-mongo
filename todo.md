# WAS/DB 표준 가이드라인 작성 로드맵 (Todo)

> 프로젝트 확장: Web Server 튜닝 가이드(Apache) 분석 -> WAS Server 표준 가이드라인 -> DB 설정 표준 가이드라인
> 본 파일은 전체 작업 항목과 진행 상태를 관리한다.
> **에이전트는 작업 완료 후 반드시 본 파일의 체크박스를 갱신해야 한다.**

---

## Phase 1: Web Server 튜닝 가이드 분석 [Completed]

- [x] `source/apache-tuning-guide.md` 분석
- [x] 핵심 원칙, 공식, 전략 분기 로직, 매트릭스 구조 추출
- [x] `harness/webserver-standard-guide.md` 분석 결과 기록
- [x] WAS 가이드 설계 청사(Blueprint) 작성

## Phase 2: Harness 파일 구조 개선 [Completed]

- [x] `harness/ppt-structure-spec.md` (480행) 파트별 분할
  - [x] `harness/ppt-outline.md` -- PPT 아웃라인 + 발표 스크립트 (후속 PPT 제거 시 함께 삭제)
  - [x] `harness/vendor-research.md` -- 벤더 리서치 + 표준값
- [x] 원본 `harness/ppt-structure-spec.md` 삭제
- [x] `harness/agent-context.md` 업데이트 (프로젝트 확장 반영) -- 이후 Phase 6 재구성 시 분산/삭제
- [x] `AGENTS.md` 업데이트 (신규 소스, 확장 로드맵, harness 분할 인덱스)

## Phase 6: 지시체계 init-project 규격 재구성 [Completed]

- [x] `AGENTS.md` 본문 -> `harness/` 이전, 목차(Index) 전용화
- [x] harness/ 표준 핵심 파일 6종 생성 (overview/structure/commands/conventions/workflow/gotchas)
- [x] `harness/team-profiles.md` 신규 (팀 메타데이터 정규화, agent-context §2 이관)
- [x] `harness/agent-context.md` 내용 분산(overview/team-profiles/workflow/gotchas) 후 삭제
- [x] 도메인 rules(was/postgresql/mongodb) + vendor-research + webserver-standard-guide 보존
- [x] 프로젝트 스킬 2종 생성: `.opencode/skills/{update-guide,gap-analysis}/SKILL.md`
- [x] 프로젝트 스킬 추가: `.opencode/skills/verify-standards/SKILL.md` (reports 변화 시 최신 자료 리서치 기반 표준값 시효성 검증)

## Phase 3: WAS Server 표준 가이드라인 작성 [In Progress]

- [x] 가이드라인 문서 구조 설계 (Apache 가이드 구조 차용)
- [x] Anti-Pattern 분석: 선형 비례 1/4 규칙의 실패 메커니즘 정리
- [x] Thread 설정: CPU 코어 수 기반 산정 (maxThreads = min(CPU_cores * 50, 500))
- [x] DB Connection Pool: HikariCP 공식 기반 산정 (인스턴스당 20)
- [x] 스케일 아웃 전략: 단일 호스트 RAM 분할 원칙 (4/8/16/32GB 매트릭스)
- [x] 공유 DB 환경 커넥션 풀 분할 원칙 (70% Ceiling Rule, Tier별 쿼터 할당)
- [x] JVM 메모리 설정: 인스턴스당 Heap 분할 매트릭스
- [x] WAS 종류별 설정 예시 (Tomcat / Spring Boot / Liberty)
- [x] Timeout 캐스케이드 (ProxyPass ttl < keepAliveTimeout, maxLifetime < wait_timeout)
- [x] 검증 체크리스트 작성
- [x] 기존 4개 팀 설정 vs 표준값 Gap 매핑
- [x] 컨설팅사(데이타뱅크) 리뷰 요청 및 피드백 수령
- [x] 컨설팅사 피드백 반영 답변 메일 발송 (`email/re-was-guide-review.md`)
- [x] 컨설팅사 최종 답변 수령 후 가이드라인 최종 확정 (코어 배정 비율, 기준선 프로세스, 현금정보계 105 커넥션)
  - [x] 1차 답변 수령: 1/4 공격적/1/10 안정적 검증, 코어 정렬 사례별 상이, 105 커넥션 안정 범위 확인
  - [x] 2차 질의 발송: G1GC 임계점(Heap 6GB), ParallelGC vs G1HC 전환 기준, Region 크기 조정 방안
  - [ ] 2차 답변 수령 후 GC 권장 섹션 최종 확정

## Phase 4: DB 설정 표준 가이드라인 작성 [Completed]

- [x] DB 가이드 뼈대 설계 (WAS 가이드 구조 차용)
- [x] Anti-Pattern 분석 (과대 shared_buffers, COLLSCAN, 커넥션 과부하)
- [x] PostgreSQL 표준 튜닝 가이드라인
  - [x] shared_buffers, work_mem, effective_cache_size, maintenance_work_mem 산출 원칙 및 RAM별 매트릭스
  - [x] WAL 설정 (wal_buffers, checkpoint_completion_target, max_wal_size)
  - [x] autovacuum 설정
  - [x] 커넥션 설정 (max_connections, superuser_reserved)
  - [x] RAM/코어별 매트릭스 테이블
- [x] MongoDB 표준 튜닝 가이드라인
  - [x] WiredTiger 캐시 설정 (cacheSizeGB = RAM * 25%)
  - [x] Replica Set 설정 (writeConcern, readPreference)
  - [x] 인덱스 전략 (ESR 규칙, COLLSCAN 방지)
  - [x] MongoDB 8.0/8.3 전면 갱신 (defaultMaxTimeMS, cacheSizePct, TCMalloc, Write Concern 변경, Deprecated 기능 안내)
- [x] PgPool-II 설정 표준
  - [x] num_init_children, max_pool, child_life_time
  - [x] WAS -> PgPool -> PostgreSQL 타임아웃 캐스케이드
  - [x] 로드 밸런싱 설정 (load_balance_mode, backend_weight)
- [x] WAS-DB 간 타임아웃 캐스케이드 표준 (WAS maxLifetime -> PgPool -> DB wait_timeout)
  - [x] 기본 캐스케이드 구조 설계
- [x] DB 모니터링 최소 체계 (Slow Query, COLLSCAN, Lock Wait, Active Sessions)
  - [x] 7개 항목 모니터링 매트릭스 작성
- [x] 기존 팀 설정 vs 표준값 Gap 매핑 (플랫폼개발팀 PostgreSQL + MongoDB)
- [x] 검증 체크리스트 작성 (8개 항목)

## Phase 5: MongoDB RAM/코어별 매트릭스 테이블 상세 수치 보완 [Pending]

- [ ] MongoDB RAM/코어별 매트릭스 테이블 상세 수치 보완

## Phase 7: TA 기본 소양 학습 문서 작성 [Completed]

- [x] `study/` 폴더 신설 + README(커리큘럼 인덱스 + 학습 경로 + 불변량 지도)
- [x] 01 Linux 커널/ulimit (page cache/fd/overcommit/THP/TCP, 서버 역할별 차이)
- [x] 02 WAS/JVM (GC 분기 Parallel/G1/ZGC, Heap 분할, 스레드/풀 경제학)
- [x] 03 PostgreSQL 내부 (MVCC/WAL/double buffering/4종 타임아웃/플래너)
- [x] 04 PgPool-II (다중화 모델/로드밸런싱/Watchdog 합의/failover)
- [x] 05 MongoDB 8.0 (PSS/PSA 합의/WiredTiger/Write Concern/ESR)
- [x] 외부 리서치 기반 정확성 보정 (G1 공식 분기 6GB, swappiness=0 위험, tcp_tw_recycle 제거, Mongo 8.0 THP 전환)
- [x] AGENTS.md·structure.md study 섹션 추가

## Phase 8: Linux OS 심화 학습서 작성 [Completed]

- [x] 기존 `study/01-linux-kernel-and-ulimit.md` -> `study/_archive/` 이관(히스토리 보존)
- [x] `study/linux/` 하위 6장 심화 시리즈(OS 기초 -> 튜닝) + README 인덱스
- [x] linux/01 시스템 아키텍처/실행 모델 (부팅·systemd·시스템 콜·인터럽트·cgroup)
- [x] linux/02 프로세스/스케줄링 (fork+CoW·EEVDF 6.6+ 전환·시그널·System V 세마포어·cgroup v2)
- [x] linux/03 메모리 관리 (page cache·double buffering·OOM·overcommit·THP 전환·NUMA) -- 핵심 장
- [x] linux/04 파일시스템/I/O (VFS·fd 3계층 함정·ext4 저널링 3모드·fsync)
- [x] linux/05 네트워킹 스택 (TCP 상태머신·SYN/accept 큐·TIME_WAIT 포트 고갈·keepalive vs 방화벽 30min·NAPI)
- [x] linux/06 통합 튜닝 매트릭스/체크리스트 (역할별 차이·도메인 불변량 다리)
- [x] 외부 리서치 반영 (Oracle 커리큘럼 컨설팅 + librarian kernel.org 문서: EEVDF/mTHP/somaxconn 기본 4096/tcp_tw_recycle 4.12 제거)
- [x] AGENTS.md·study/README.md Linux 심화(프리퀄) 섹션 갱신

## Phase 9: reports/final 표준값 검수 + 가독성 개편 + V4 버저닝 [Completed]

- [x] 외부 리서치 기반 시효성 검증 (Oracle 가독성 진단 + librarian PostgreSQL/PgPool/MongoDB/WAS 최신값 검증)
- [x] P0 사고위험: MongoDB 8.0.4 미만 + Kernel 6.19 사용 금지 경고 추가 (mongodb.md, final-standard-guide.md)
- [x] 가독성 구조 통일: 4개 파일 0장(적용 전제) 신설, 검증(4)↔모니터링(5) 순서 교환, 3장 제목 "타임아웃 & 커넥션 캐스케이드" 통일, postgresql h4→h3, PG 매트릭스 분할, MongoDB limits 중복 제거, defaultMaxTimeMS cluster parameter 예시, pgpool 나이스M 사례 부록 이동, WAS 캐스케이드 3단계 확장
- [x] TA 결정 4건 반영: backend_weight 1:3(harness 올림) / maintenance_work_mem 상한 0.0625(PGTune 정합) / num_init_children 120 유지+모니터링 강화 / work_mem 공식 *3 통일+매트릭스 표준화(8/16/32/64MB)
- [x] P1 사실 오류 정정: Spring Boot "2.4 Breaking Change" -> 3.0 (was.md, final-standard-guide.md)
- [x] verify-standards: harness/vendor-research.md 에 변경 이력 3건 기록 (2026-07-02)
- [x] V4 버저닝: was-standard-guide-v4.md, db-standard-guide-v4.md 생성 + final-standard-guide.md 갱신 + AGENTS.md 링크 V3->V4

## Phase 10: PostgreSQL 롤링 restart 운영 Runbook 추가 [Completed]

- [x] `reports/final/postgresql.md` §6 "유지보수: 무중단 롤링 restart 절차" 추가 (PostgreSQL 18 기준, PG 14~17 동일)
  - [x] restart 시 서비스 영향 시퀀스 다이어그램 (SIGTERM → 백엔드 종료 → 커넥션 단절)
  - [x] 파라미터 context 분류 표 (pg_settings.context: postmaster=restart / sighup,user=reload)
  - [x] 절차 A: Reload / B: Replica detach-restart-attach / C: Primary switchover / D: backend_flag 방어
  - [x] PgPool-II 보조 설정 (failover_on_backend_shutdown, backend_flag)
- [x] `harness/postgresql-rules.md` §7 검증 체크리스트 3건 추가 (항목 11/12/13: 롤링 절차 준수 / Primary restart 전 failover 억제 / reload 우선)

## Phase 11: PgPool-II 운영서버 적용 가이드 + 이중화 정책 추가 [Completed]

- [x] `reports/final/pgpool-ii.md` §0 에 이중화 의무 정책 추가 (1대 운영 시 2대 증설 필수, 오버엔지니어링 우려 시 IT기획실 문의)
- [x] `reports/final/pgpool-ii.md` §6 "운영서버 적용 가이드: 무중단 롤링 restart 절차" 추가 (PostgreSQL §6와 대칭)
  - [x] 파라미터 reload vs restart 분류 표 (num_init_children/max_pool/watchdog = restart)
  - [x] 절차 A: pcp_reload_config / B: 단일 restart (downtime 수용) / C: 이중화 VIP 페일오버 롤링
  - [x] 이중화 운영 정책 (§6.7): 2대 표준, 1대->2대 증설 의무, IT기획실 예외 승인
- [x] `reports/final/postgresql.md` §6 제목을 "운영서버 적용 가이드: 무중단 롤링 restart 절차"로 변경 (PgPool 문서와 대칭)
- [x] `harness/postgresql-rules.md` §3.3 + §7 체크리스트 항목 14: PgPool-II 2대 이중화 의무 추가 (1대->2대 증설, IT기획실 예외 승인)

## Phase 12: MongoDB 운영서버 적용 가이드 추가 [Completed]

- [x] `reports/final/mongodb.md` §6 "운영서버 적용 가이드: 무중단 롤링 restart 절차" 추가 (MongoDB 8.0 LTS 기준)
  - [x] 파라미터 적용 경로 4종 분류 표 (setParameter / setClusterParameter / setProfilingLevel / mongod.conf)
  - [x] 절차 A: 런타임 명령 (setParameter 등) / B: Replica Set 롤링 (Secondary -> stepDown -> Primary) / C: Standalone restart
  - [x] Replica Set 구성 정책 (PSS 의무, PSA 금지, 2노드 롤링 불가)
  - [x] 버전 업그레이드 시 동일 롤링 패턴 적용 (8.0->8.3)

## Phase 13: Spring Boot 4.x 호환성 명시 [Completed]

- [x] Spring Boot 4.0(2025-11-20 GA) 외부 리서치 (Release Notes, Configuration Changelog, HikariCP 7.0 CHANGES 교차 검증)
  - [x] 확인: `server.tomcat.*` 튜닝 프로퍼티 키 3.x와 동일 (threads.max/min-spare, max-connections, accept-count, connection-timeout, keep-alive-timeout, max-keep-alive-requests)
  - [x] 확인: HikariCP 7.0 메이저 상승 사유는 API 추가 (HikariCredentialsProvider), config key 동일
  - [x] 확인: 번들 버전 상승만 — 내장 Tomcat 10.1->11.0, HikariCP->7.0, Java 17+ baseline
- [x] V5 버저닝: was-standard-guide-v5.md 생성 + final/was.md 정본 동기화
- [x] final-standard-guide.md 통합 정본 Spring Boot 섹션 + 헤더 동기화
- [x] AGENTS.md 버전 히스토리 링크 V4 -> V5 + 권위 계층 갱신

## Phase 14: Web 서버(Apache) 정본 가이드 작성 [Completed]

- [x] `reports/final/web.md` 신규 작성 (사내 Apache 튜닝 가이드 V3.1 기반, was.md 정본 포맷 차용)
  - [x] §0 적용 전제: Web→WAS→DB mermaid + 방화벽 30min 타임아웃 캐스케이드 정렬
  - [x] §1 OS 커널 설정: WAS/DB 정본과 정렬(fs.file-max 2097152, somaxconn 4096) + systemd LimitNOFILE/LimitNPROC drop-in
  - [x] §2 MPM 선택 & 핵심 원칙: Event 기본, 전략 A/B 분기, Scoreboard/Thrashing Guard 검증
  - [x] §3 Event 표준 매트릭스: 전략 A/B × RAM 4/8/16/32GB
  - [x] §4 Worker/Prefork 매트릭스(참고용)
  - [x] §5 공통 설정(ThreadStackSize, KeepAliveTimeout, ListenBacklog, MaxConnectionsPerChild)
  - [x] §6 다중 인스턴스 환경: Port Exhaustion + IP Aliasing + 충돌 방지 체크리스트
  - [x] §7 reload vs restart
  - [x] §8 주의사항: 원본 V3.1 정정 8건 + 혼합 용도 서버(Web+WAS, Web+DB, Web+캐시, L4 NAT) + 역방향 프록시 타임아웃 정렬 + 보안 기본
  - [x] §9 검증 체크리스트 (18건)
  - [x] §10 모니터링 체크리스트
- [x] AGENTS.md "서버별 실무 배포 가이드" 섹션에 web.md 링크 추가(WAS 직전)

## Phase 15: MongoDB internalQuery 파라미터 정정 + 출처 신뢰 계층 강화 [Completed]

- [x] `reports/final/mongodb.md`: `internalQueryExecMaxBlockingSortBytes` -> `internalQueryMaxBlockingSortMemoryUsageBytes` (신이름, [SERVER-44053](https://jira.mongodb.org/browse/SERVER-44053)) + RAM별 차등 32/64/128/256MB -> 8.0 기본값 100MB 고정 + allowDiskUse(6.0+) 자동 disk spill note (9곳 정정)
- [x] `reports/final-standard-guide.md` 동일 정정 동기화 (파라미터 설명/PSS 매트릭스/mongod.conf/Standalone 매트릭스/Standalone mongod.conf 5곳)
- [x] `reports/db-standard-guide-v4.md` 동일 정정 동기화 (5곳)
- [x] `study/05-mongodb-wiredtiger.md` 라인 160 정정
- [x] `harness/vendor-research.md` §4.5 변경 이력 추가 (SERVER-44053 + query_knobs.idl + cursor.allowDiskUse 공식 문서 출처)
- [x] `harness/gotchas.md` 절대 금지 #10 추가: 일반 블로그/커뮤니티 글 출처 인용 금지 (공식 문서/소스/JIRA/release notes/context7만 허용)
- [x] `.opencode/skills/verify-standards/SKILL.md`: 신뢰 계층 3->4단계 확장(벤더 소스 코드 계층 2 신설) + 블로그 금지 명문화 + 산출 규칙·완료 조건 강화

## Phase 16: PgPool-II Watchdog VIP/trusted_servers 가이드 추가 [Completed]

- [x] `reports/final/pgpool-ii.md` §0: VIP(Floating IP) 구조 및 WAS 연결 방식 명확화
- [x] `reports/final/pgpool-ii.md` §2.1: delegate_ip, trusted_servers, trusted_server_command 파라미터 행 추가
- [x] `reports/final/pgpool-ii.md` §2.2: pgpool.conf 전문 Watchdog 섹션 갱신 (v4.2+ hostname0/1, delegate_ip, trusted_servers 블록)
- [x] `reports/final/pgpool-ii.md` §2.3 신규: Watchdog VIP 페일오버 메커니즘 + trusted_servers 상세 가이드 (K8s/베어메탈 환경, Split-Brain 방지, PostgreSQL IP 지정 금지)
- [x] `reports/final/pgpool-ii.md` §4: 검증 체크리스트 2건 추가 (delegate_ip 설정, trusted_servers 2개 이상)
- [x] `harness/postgresql-rules.md` §3.3: delegate_ip, trusted_servers 참조 추가
- [x] `harness/postgresql-rules.md` §7: 검증 체크리스트 항목 15/16 추가

## Phase 17: Claude 하네스 전환 (OpenCode -> Claude Code) [Completed]

- [x] 기존 하네스 감사: AGENTS.md(인덱스) + harness/ 12종 + .opencode/skills 3종, 에이전트 정의 부재 확인
- [x] `.claude/agents/` 전문 에이전트 6종 생성: was-jvm-tuner, postgresql-pgpool-tuner, mongodb-tuner, webserver-tuner(신규 도메인), linux-kernel-tuner(신규 도메인), cross-domain-verifier(경계면 검증/QA)
- [x] `.claude/skills/` 스킬 9종 생성: ta-infra-orchestrator(진입점) + 도메인 5종(was/postgresql-pgpool/mongodb/webserver/linux-kernel-tuning) + 프로세스 3종(gap-analysis, update-guide, verify-standards -- .opencode 마이그레이션)
- [x] CLAUDE.md 신설(하네스 포인터 + 인덱스 + 변경 이력), AGENTS.md/.opencode/ 삭제(완전 전환)
- [x] harness/·study/ 기존 문서 참조 갱신(AGENTS.md->CLAUDE.md, .opencode->.claude, ralph/ulw 루프 정책 재작성, context7 언거 정리)
- [x] harness/ 지식 파일은 제자리 유지(reports/study 기존 링크 보존), 스킬이 경로 참조

## Phase 18: MariaDB 10.4/10.5 튜닝 리서치 (신규 도메인) [In Progress]

- [x] `research/mariadb/mariadb-10.4-10.5-tuning-research.md` 신규 작성 (공식 문서·소스 코드 기준, 2026-09-16)
  - [x] 버전/EOL: 10.4.12/10.4.21/10.5.27 실재 확인 + 시리즈 EOL(10.4 2024-06-18 / 10.5 2025-06-24) + CVE 격차(78/56/5개, RCE 2건 포함) + 10.4→10.5 설정 차이표·업그레이드 절차
  - [x] 서버 config: 파라미터 매트릭스(10.4/10.5 기본값 + 공식 권장) + 커넥션당 메모리 곱 구조 + 공식 튜닝 문서 지도 + 기본값 방치 문제 포인트 9건
  - [x] 커널/OS: 공식 권장 항목(vm.swappiness=1, I/O 스케줄러 none/mq-deadline, noatime, LimitNOFILE+fs.nr_open, fs.aio-max-nr) + open_files_limit/back_log 자동 산정식(소스 검증) + "공식 문서에 명시 없음" 항목 분리
  - [x] 리서치 트랙 간 상충 1건(innodb_log_file_size 10.5 기본값) 소스 코드 원문(ha_innodb.cc)으로 확정 판정: 48MB→96MB
  - [x] CLAUDE.md 리서치 섹션 링크 추가
- [x] TA 결정 완료(2026-09-17): MariaDB 표준 가이드 스코프 편입 — 서버 튜닝·config 최적화 작업 진행
- [x] TA 결정 완료(2026-09-17): 표준값은 10.5 기준 + 10.4 호환 노트 — LTS 이행은 별도 로드맵
- [x] MariaDB 표준값 산정(2026-09-17): `harness/mariadb-rules.md`(산정 공식) + `reports/final/mariadb.md`(정본, RAM 매트릭스·10.5 기준 my.cnf·10.4 호환 노트) 작성
- [ ] MariaDB 도메인 하네스 구축 (스코프 편입에 따름)
  - [x] `harness/mariadb-rules.md` 작성
  - [ ] mariadb-tuner 에이전트 + mariadb-tuning 스킬 신설

## Phase 19: Caddy 2.10.2 웹서버 도메인 추가 [Completed]

- [x] `research/caddy/caddy-2.10-tuning-research.md` 공식 문서 리서치 (caddyserver.com/docs + v2.10.2 태그 소스 코드 검증)
  - [x] config/튜닝: global options 매트릭스(14종), reverse_proxy 기본값, 운영·보안, 성능 관련(공식 튜닝 페이지 부재 확인)
  - [x] 커널/OS·systemd: 공식 caddy.service(별도 dist 저장소), LimitNOFILE 1048576 포함, GOMAXPROCS/GOMEMLIMIT 소스 자동 설정 확인
  - [x] 버전/보안: 2.10.2는 공식 보안 지원 대상 외("2.latest" 단독) — 2.11.4 상향 권고 도출. 문서-소스 불일치 2건 기록
- [x] TA 결정 완료(2026-09-17): Caddy 용도 미상 — 프록시/정적/TLS 각 패턴별 "최소 필수 튜닝" 가이드로 작성(과도한 파라미터 다이얼 지양)
- [x] Caddy 표준 가이드 작성: `reports/final/caddy.md` (step-by-step 적용서, 무중단 reload 원칙, 버전 업그레이드만 IT ONE, 업스트림 keepalive 10s < WAS keepAliveTimeout 15s 캐스케이드 정렬)
- [ ] Caddy 도메인 하네스 구축: 전용 에이전트/스킬 또는 webserver-tuner 확장 (후속)

## Phase 20: nginx 1.22.1 웹서버 도메인 추가 [In Progress]

- [x] `research/nginx/nginx-1.22-tuning-research.md` 공식 문서·1.22.1 소스 tarball 기반 리서치 (2026-09-22)
  - [x] 버전/EOL: 1.22.1(2022-10-19, 브랜치 마지막 릴리스) → 2023-04-11 지원 종료. 미수정 CVE 19건(major 1건, 기본 빌드 도달 10건) 전수 확인
  - [x] config: 디렉티브 기본값 매트릭스 + 1.22.1↔현재 문서 기본값 차이 4건(proxy_http_version/keepalive 기본 활성/ssl_protocols/http2 방식) + upstream keepalive 3종 세트 필수 조건 확인
  - [x] reload/restart 매트릭스: listen backlog reload 반영(1.22.1 소스 "change backlog via listen()" 확정, 공식 문서 미명시) — 재시작 항목 없음 확정
  - [x] 커널/OS·systemd: 공식 유닛 전 패키징(nginx.org/RHEL/Debian/Ubuntu) LimitNOFILE 부재 → worker_rlimit_nofile(reload 반영) 표준 채택
  - [x] CLAUDE.md 리서치 섹션 링크 추가
- [x] TA 결정 완료(2026-09-22): nginx 전사 표준 편입 — web-nginx.md 패턴형(역방향 프록시 중심), 62GB/16vCPU WAS 병설 서버 산정 예시 반영
- [x] nginx 표준 가이드 작성: `reports/final/web-nginx.md` (step-by-step 적용서, 전 항목 무중단 reload — IT ONE 항목 없음, Web→WAS 캐스케이드 10s<15s/90<100 정렬, WAS 병설 원칙·모니터링 포함)
- [ ] nginx 도메인 하네스 구축: 전용 에이전트/스킬 또는 webserver-tuner 확장 (후속 — MariaDB·Caddy와 동시 검토)

## Phase 21: WAS 단일 인스턴스 Heap 준용값 + GC 기준선 예외 규칙 (V6) [Completed]

- [x] TA 결정 완료(2026-11-09): 8 GB+ 단일 인스턴스 표준 누락 보완 — 비표준 구성 명시 후 공식 준용값 각주화 (8 GB=5,120m / 16 GB=10,240m / 32 GB=20,480m)
- [x] TA 결정 완료(2026-11-09): GC 기준선(4,096m 분기)은 범용 웹 기본값으로 유지, 워크로드 특성별 예외 허용 — 배치/처리량 위주 Parallel 허용 / 지연 민감 온라인 G1 허용 (GC 로그 검증 조건부)
- [x] V6 버저닝: `reports/was-standard-guide-v6.md` 생성 + 검증 체크리스트(#2 Heap<70% 전 통과) 실행
- [x] 정본 동기화: `reports/final/was.md` + `reports/final-standard-guide.md` 해당 섹션 갱신
- [x] `harness/was-rules.md` §2.2/§2.3 기준선 갱신(TA 결정 사유 기록)
- [x] CLAUDE.md 권위 계층·버전 히스토리 링크 V5 -> V6

## Phase 22: WAS 정본 런북형 전환 — 단일 인스턴스 매트릭스 일반화 + 문체 정비 (V7) [Completed]

- [x] TA 지시(2026-11-10): 단일 인스턴스 기준이 적용 절차에 반영되지 않음 + AI스멜 제거 — 문서만 보고 바로 적용 가능해야 함
- [x] `reports/final/was.md` STEP 0~5 런북형 재작성(web-nginx.md 정본 형식 차용, (효과) 주석 병기, 재시작 항목 IT ONE 표기)
- [x] 단일 인스턴스(8/16/32 GB)를 §2.2 각주에서 STEP 2.1 매트릭스 정식 표로 승격 — 표준값은 v6와 동일
- [x] 문체 정비: 결정 이력 표기("TA 결정" 날짜)·변경 이력 각주("정정" 노트) 본문 제거, 볼드 남용 축소, 명령 블록 예시 기준(8GB/2인스턴스)+값 교체 규칙 명시
- [x] V7 버저닝: was-standard-guide-v7.md 생성 + CLAUDE.md 링크 V6 -> V7
- [x] 표준값 변경 없음 확인(매트릭스 4행+단일 3행, GC/스레드/풀/타임아웃/커널 값 v6과 동일) — cross-domain-verifier 검증

## Phase 23: WAS 정본 TA 기술 검증 7건 반영 (V8) [Completed]

- [x] TA 기술 검증(2026-11-10) 7건: ① acceptCount 100→1,024(somaxconn 모순 해소) ② HikariCP keepaliveTime 버전 제약(4.0+/Boot 2.5+ 전용, 2.4 이하 기동 실패) ③ Spring Boot 프로퍼티 도입 버전 교정 ④ Liberty maxIdleTime 동작 조건 교정(고정 풀에서 미동작, agedTimeout이 핵심) ⑤ HeapDumpPath 디렉터리 지정 + GC 로그 %p + OpenJ9 롤링 ⑥ Java 버전 8/11/17/21/25 교정 + Java 8 GC 로그 분기 ⑦ STEP 5 전 인스턴스 루프 확인
- [x] 팩트 교차 검증(공식 문서): threads.* = 2.3.0, connection-timeout = 2.2.0(지시값 2.3.0과 상이 — 이슈 #18473로 2.2 확정), keep-alive 2종 = 2.5.0, HikariCP keepaliveTime = 4.0.0 → harness/vendor-research.md §4.6 기록
- [x] `reports/final/was.md` 전문 재작성(V8) + was-standard-guide-v8.md 생성 + CLAUDE.md V8 링크
- [x] 동기화: final-standard-guide.md(acceptCount 3곳·Boot 표·keepaliveTime 노트·연동 노트) + harness/was-rules.md(acceptCount·Java 버전)
- [x] cross-domain-verifier 검증(CONDITIONAL PASS) 후속 조치: WARN 1 통합본 JVM 블록 동기화(HeapDumpPath 디렉터리·gc-%p.log·OpenJ9 롤링 4곳), WARN 2 OpenJ9 %pid 토큰+롤링 파라미터(x=파일 수, y=GC 사이클 수) 공식 문서 확정(vendor-research §4.6), WARN 3 was-rules §6 커널값 정본 STEP 1 정합화, INFO 엔진별 경로 단서 2건 + CLAUDE.md 변경 이력 등재

## Phase 24: WAS 정본 IT ONE 표기 제거 (V9) [Completed]

- [x] TA 지시(2026-11-10): was.md·was-standard-guide에서 IT ONE 관련 내용 제거 — WAS 재시작 안내는 순차 재시작/시간대 협의 중심으로 전환
- [x] 제거 6곳: 헤더 적용 원칙, mermaid STEP 5 노드, STEP 3 절 제목, STEP 5 절 제목, STEP 5 직접 금지 문구, IT ONE 요청서 예시 블록 전체
- [x] 재시작 절차는 유지(1대씩 순차 재시작 무중단 / 단일 인스턴스 시간대 협의) + systemctl restart 명령 추가
- [x] V9 버저닝 + CLAUDE.md 링크 V8 -> V9, 잔여 IT ONE 0건 확인(grep)
- [x] 타 도메인 정본(mariadb/caddy/web-nginx)·통합본 타 섹션의 IT ONE 표기는 미변경(WAS 범위 한정)
