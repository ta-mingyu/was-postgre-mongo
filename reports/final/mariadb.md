# MariaDB 표준 설정 적용 가이드

> **적용 대상**: MariaDB 10.4.12 / 10.4.21 / 10.5.27 (표준값은 10.5 기준 — 10.4 서버는 STEP 6 추가 확인)
> **적용 원칙**: 재시작 없이 가능한 항목은 직접 적용합니다. **서버 재시작이 필요한 항목은 직접 실행하지 말고 IT운영실에 IT ONE으로 요청**하세요 (표시: [IT ONE])

```mermaid
graph LR
    A[STEP 0<br/>사전 확인] --> B[STEP 1<br/>my.cnf 수정]
    B --> C[STEP 2<br/>커널 설정]
    C --> D[STEP 3<br/>즉시 적용]
    D --> E[STEP 4<br/>IT ONE 요청]
    E --> F[STEP 5<br/>적용 확인]
    style E fill:#fff3cd,stroke:#856404
```

---

## STEP 0. 사전 확인

서버에 접속해 아래 3가지를 확인합니다.

```bash
free -h                                                          # 서버 RAM 확인 → STEP 1 매트릭스에서 해당 행 선택
mysql -e "SELECT VERSION();"                                     # 버전 확인 → 10.4.12라면 STEP 6 버전 경고 필독
mysql -e "SHOW VARIABLES WHERE Variable_name IN
 ('innodb_buffer_pool_size','character_set_server','slow_query_log',
  'wait_timeout','max_connections');"                            # 현재값 확인 (배포판에 따라 기본값이 다름)
```

---

## STEP 1. my.cnf 수정

**파일 위치** (존재하는 첫 번째 파일): `/etc/my.cnf.d/mariadb-server.cnf` → `/etc/mysql/mariadb.conf.d/50-server.cnf` → `/etc/my.cnf`

`[mysqld]` 섹션에 아래 항목을 추가/수정합니다. **아래는 RAM 8GB 예시** — `innodb_buffer_pool_size`만 매트릭스에서 본인 서버 값으로 바꿔 넣으면 됩니다.

```ini
[mysqld]
# ───────────── 메모리 ─────────────
innodb_buffer_pool_size = 4G
# (효과) InnoDB 데이터 캐시 크기. 기본 128M은 데이터가 조금만 커져도 매 쿼리가 디스크를 직접 읽게 만들어
#        응답 지연의 1순위 원인. RAM의 60~70%까지 올리면 반복 조회가 메모리에서 처리됨
key_buffer_size = 16M
# (효과) MyISAM 전용 캐시를 최소화해 메모리를 InnoDB 쪽으로 집중

# ───────── 커넥션 / 타임아웃 ─────────
max_connections = 151
# (효과) 동시 접속 상한. WAS 5인스턴스 이하(커넥션 풀 20/인스턴스 합산 100 이하)면 151 유지,
#        6인스턴스부터 180 이상으로 상향
wait_timeout = 1800
interactive_timeout = 1800
# (효과) 유휴 커넥션을 30분 만에 정리. 기본 8시간은 방화벽(유휴 30분 절단)이 끊은 뒤에도
#        죽은 연결이 DB에 남아 커넥션을 잠식하는 원인이 됨. WAS 풀 갱신 주기(27분)보다 길게 30분으로 설정

# ───────── InnoDB ─────────
innodb_flush_log_at_trx_commit = 1
# (효과) 커밋 즉시 디스크 기록 — 장애 순간까지 커밋된 트랜잭션 보장 (기본값 유지, 절대 0/2로 바꾸지 말 것)
innodb_flush_method = O_DIRECT
# (효과) OS 페이지 캐시와 InnoDB 버퍼의 이중 기록 제거 → 쓰기 I/O 감소
innodb_io_capacity = 2000
innodb_io_capacity_max = 4000
# (효과) SSD 속도에 맞춘 백그라운드 플러시 속도. 기본 200은 HDD 기준이라 SSD에서 쓰기가 밀림
innodb_log_file_size = 96M
# (효과) 쓰기가 몰릴 때 체크포인트 강제 플러시 방지 (MariaDB 10.5 표준 기본값)

# ───────── 진단 ─────────
slow_query_log = ON
long_query_time = 5
# (효과) 5초 초과 쿼리를 로그로 남김 → 느린 화면의 원인 쿼리 식별 가능. 기본 OFF는 원인 불명 장애의 온상
performance_schema = ON
# (효과) 서버 내부 지표(대기·잠금·테이블 I/O) 수집 — 장애 분석 데이터 확보. 도입 검토 후 활성화
```

> **문자셋(`character_set_server` / `collation_server`)은 전사 표준에서 제외합니다.** 서비스·팀마다 기존 인코딩(euckr 등)이 다를 수 있어 일괄 지정 시 데이터 정합성 위험이 있습니다. 신규 서비스는 테이블 생성 시 `utf8mb4`를 직접 명시하는 것을 권장합니다.

**RAM별 `innodb_buffer_pool_size` 값**:

| 서버 RAM | 설정값 |
|:---:|:---:|
| 4 GB | 2G |
| 8 GB | 4G |
| 16 GB | 9G |
| 32 GB | 19G |

---

## STEP 2. OS 커널 설정

**파일**: `/etc/sysctl.d/99-mariadb.conf` (신규 생성)

```ini
vm.swappiness = 1                    # (효과) DB 메모리가 디스크로 밀려나는 것 최소화. 0은 OOM 위험이 있어 1이 권장값
fs.aio-max-nr = 1048576              # (효과) InnoDB 비동기 I/O 상한 확보 — 부족 시 "io_setup returned -11" 오류 발생
fs.file-max = 2097152                # (효과) 시스템 전체 파일 핸들 상한 (전사 공통값)
net.core.somaxconn = 4096            # (효과) 동시 접속 폭증 시 커널 접속 대기열 확대
net.ipv4.tcp_max_syn_backlog = 4096  # (효과) somaxconn과 세트 — SYN 단계에서 접속이 버려지는 것 방지
net.ipv4.tcp_keepalive_time = 300    # (효과) 아래 3줄 세트: 죽은 연결을 기본 2시간(7,200초)이 아닌 약 7분 30초(450초) 만에 정리
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 5
```

적용 (재시작 불필요):

```bash
sudo sysctl --system
```

**THP 비활성화 [IT ONE — OS 변경]**: Transparent Huge Pages 비활성화가 필요합니다(전사 DB 공통). 즉시 적용은 가능하지만 영구 적용(재부팅 후 유지)이 필요하므로 **IT운영실에 IT ONE으로 요청**하세요.

> 요청 문구 예시: "DB 표준 적용을 위한 THP(Transparent Huge Pages) never 설정 및 영구 적용 요청. 대상: {서버명}"

---

## STEP 3. 즉시 적용 (재시작 불필요)

my.cnf 저장 후 아래를 실행하면 **재시작 없이 바로 반영**됩니다. (my.cnf에도 저장해 두어야 다음 재시작 때 유지됩니다 — STEP 1에서 이미 저장함)

```sql
SET GLOBAL innodb_buffer_pool_size = 4294967296;   -- 본인 서버 매트릭스 값(바이트 단위). 4G=4294967296, 2G=2147483648, 9G=9663676416, 19G=20401094656
SET GLOBAL wait_timeout = 1800;
SET GLOBAL interactive_timeout = 1800;
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 5;
```

> `max_connections`는 기본 151에서 바꾸는 경우에만 `SET GLOBAL max_connections = {값};`을 추가하세요.

---

## STEP 4. 재시작 필요 항목 → [IT ONE]

아래 항목은 MariaDB 재시작이 필요합니다. **직접 재시작하지 말고 IT운영실에 IT ONE으로 요청**하세요.

| 항목 | 적용 값 | 재시작이 필요한 이유 |
|:---|:---|:---|
| innodb_flush_method | O_DIRECT | 구동 시 고정되는 값 |
| innodb_log_file_size | 96M | redo log 파일을 다시 생성해야 함 |
| performance_schema | ON | 구동 시 활성화되는 기능 |

**IT ONE 요청서 작성 예시**:

> 수신: IT운영실
> MariaDB 표준 설정 적용을 위한 재시작 요청
> - 대상 서버: {서버명} / 포트: {3306 등}
> - 희망 시간: {점검 시간대}
> - 사유: my.cnf 표준값 적용 완료 — 구동 시 고정 항목(flush_method, charset, performance_schema, log_file_size) 반영을 위한 재시작
> - 소요: 약 1~2분 (서비스 영향: 커넥션 순단 {유무})

**10.4.12 / 10.4.21 사용 서버 추가 점검 [IT ONE]**:

```bash
systemctl cat mariadb | grep -i tasksmax    # 값이 4915(기본)인지 infinity인지 확인
```

값이 4915이면 이 버전들은 커넥션·스레드가 상한에서 차단될 수 있는 알려진 문제(MDEV-30236 패치 이전)가 있어, systemd 유닛에 `TasksMax=infinity` 추가 후 재기동을 함께 요청하세요.

---

## STEP 5. 적용 후 확인

재시작 완료 통보 후(또는 STEP 3 즉시 적용 직후) 아래를 실행해 정상 반영을 확인합니다.

```bash
mysql -e "SHOW VARIABLES WHERE Variable_name IN
 ('innodb_buffer_pool_size','innodb_flush_method',
  'wait_timeout','slow_query_log','performance_schema');"

journalctl -u mariadb | grep -i "max_open_files"    # 아무것도 출력되지 않으면 정상 (출력되면 fd 한도 부족 → IT운영실 문의)
```

| 확인 항목 | 정상 기준 |
|:---|:---|
| innodb_buffer_pool_size | 설정한 값 (예: 4294967296) |
| innodb_flush_method | O_DIRECT (재시작 후) |
| max_open_files 경고 | 없음 |

---

## STEP 6. 버전 경고 (10.4.12 / 10.4.21 / 10.5.27 공통)

위 설정 적용과 별개로, 세 버전은 모두 **공식 지원이 종료(EOL)된 시리즈**입니다.

- 10.4 시리즈: 2024-06-18 지원 종료 / 10.5 시리즈: 2025-06-24 지원 종료 → 이후 보안 취약점 패치를 받을 수 없음
- **10.4.12는 원격 코드 실행(RCE) 취약점 2건을 포함해 미수정 취약점 78건 노출** 상태입니다
- 권장: 패치 버전 상향은 **각 서비스에서 자체 진행** (10.4.12는 10.4.16 결함 구간을 건너뛰어 **10.4.17 이상으로 직상향**). 중장기적으로는 지원 중인 LTS(10.11/11.4/11.8/12.3) 이행 검토
- 10.4 → 10.5 업그레이드 시 my.cnf에서 제거해야 할 변수: `innodb_buffer_pool_instances`, `innodb_log_files_in_group`, `innodb_checksums`, `thread_concurrency` 등
