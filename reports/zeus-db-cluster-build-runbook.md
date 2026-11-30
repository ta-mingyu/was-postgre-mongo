# PostgreSQL 18 + PgPool-II 4.7.3 클러스터 신규 구축 런북 (범용)

> **문서 버전**: v2.0 (2026-10-15) — v1.1(프로젝트 Test 존 특화)을 범용 구축 문서로 전환: 예시 IP(RFC 5737)·준비물 체크리스트·방화벽/VIP 신청 절차 포함
> **문서 성격**: 신규 서버 4대(PG 2대 + PgPool 2대)에 스트리밍 복제 + PgPool 이중화 + VIP를 처음부터 끝까지 구축하는 step-by-step 절차서. 환경 무관 — **본문의 예시 IP를 §0-1 치환표대로 실제 환경 값으로 바꿔 사용한다.**
> **검증 이력**: 2026-10-02~05 운영 환경 실구축, 2026-10-13~14 Test 환경 구축으로 전 절차 검증. 구축 중 발견된 함정 19종을 절차에 선반영 (부록 A).
> **표준값 관계**: 커널·타임아웃·메모리 표준값은 정본 `reports/final/postgresql.md`, `reports/final/pgpool-ii.md`를 따른다. 정본과 충돌하는 사항은 부록 C 참조.
> **기준 버전**: Rocky Linux 9 / RHEL 9 계열 / PostgreSQL 18 (PGDG) / PgPool-II 4.7.3 (pgpool.net 공식 저장소)

---

## 0. 개요와 준비물

### 0-0. 아키텍처

```mermaid
graph LR
    subgraph WAS["WAS 존 (앱/K8s 노드)"]
        W[WAS<br/>198.51.100.0/24 예시]
    end
    subgraph PgPool["PgPool Layer (DB 존 서브넷)"]
        PP1[PgPool-1 Active<br/>192.0.2.11]
        PP2[PgPool-2 Standby<br/>192.0.2.12]
    end
    subgraph PG["PostgreSQL Layer"]
        PG1[(PG-1 Primary<br/>192.0.2.21)]
        PG2[(PG-2 Replica<br/>192.0.2.22)]
    end

    W -->|"TCP/9999"| VIP(VIP 192.0.2.100)
    VIP --- PP1
    VIP -.->|장애 시 인계| PP2
    PP1 & PP2 -->|"TCP/5432"| PG1 & PG2
    PG1 -->|"WAL 스트리밍 복제"| PG2
    PP1 <-->|"Watchdog<br/>TCP/9000 쿼리"| PP2
```

### 0-1. 환경 치환표 — 본문 예시를 실제 환경 값으로

본문의 명령·설정은 아래 예시 값을 그대로 사용한다. 적용 전 이 표 기준으로 전부 치환한다 (문서 복사본에서 일괄 치환 추천 — 표 아래 sed 참조).

| 자리표시자(본문 예시) | 의미 | 실제 환경에서 정할 값 |
|:---|:---|:---|
| `192.0.2.11` | PgPool-1 물리 IP | - |
| `192.0.2.12` | PgPool-2 물리 IP | - |
| `192.0.2.21` | PG-1 (Primary) 물리 IP | - |
| `192.0.2.22` | PG-2 (Replica) 물리 IP | - |
| `192.0.2.100` | **VIP** — PgPool 2대와 **동일 서브넷** 필수 | - |
| `192.0.2.0/24` | DB 존 서브넷 | - |
| `198.51.100.0/24` | WAS 대역 (방화벽·pool_hba용) | - |
| `198.51.100.11`, `198.51.100.12` | trusted_servers 후보(WAS 노드) | - |
| `203.0.113.10` | 관리서버 (SSH·PCP·DBA 접속 원점) | - |
| `ens3` | NIC명 — 반드시 실측으로 확인 (부록 A-18) | - |
| `edge` | 앱 전용 데이터베이스명 | - |
| `pgpool`, `replicator`, `zeus_user` | 계정명 예시 | - |

```bash
# 복사본 일괄 치환 예 (값 쌍따옴표 주의)
sed -i -e 's/192\.0\.2\.11/실제_PGPOOL1_IP/g' \
       -e 's/192\.0\.2\.12/실제_PGPOOL2_IP/g' \
       -e 's/192\.0\.2\.21/실제_PG1_IP/g' \
       -e 's/192\.0\.2\.22/실제_PG2_IP/g' \
       -e 's/192\.0\.2\.100/실제_VIP/g' \
       -e 's/192\.0\.2\.0\/24/실제_DB존서브넷/g' \
       -e 's/198\.51\.100\.0\/24/실제_WAS대역/g' \
       -e 's/203\.0\.113\.10/실제_관리서버IP/g' \
       -e 's/ens3/실제_NIC명/g' \
       복사본.md
```

### 0-2. 준비물 체크리스트 (착수 전 전부 확보)

| # | 준비물 | 요건 |
|:---|:---|:---|
| 1 | **서버 4대** (VM/물리) | PgPool 2대: RAM 4GB 이상(§2-2 참고). PG 2대: DB 전용(병설 금지), RAM에 따라 §4-1 매트릭스 값 선택. **PgPool 2대는 서로 동일 서브넷(L2)에 배치** — VIP 인계(Gratuitous ARP)의 전제 |
| 2 | **VIP 1개** | PgPool 2대와 동일 서브넷에서 할당. **ARP 기반 floating**(서버 NIC 직접 부착, 노드 간 이동 가능) — 특정 서버 MAC 고정형·L4/LB 결합형은 불가. §1-2 신청 요건 참조 |
| 3 | **방화벽 허용** | §1-1 표. 처리 기간이 걸리므로 착수 전 접수. 존 내부(동일 서브넷)가 열려 있는 망 구조인지 인프라팀에 먼저 확인 — 열려 있지 않으면 표의 "존 내부 추가분"까지 신청 |
| 4 | **IT ONE 작업 1건** | THP 영구 비활성화(PG 2대, GRUB+리부팅) — §1-3. 처리 기간 감안 최초 접수 |
| 5 | **OS/접근** | Rocky/RHEL 9 계열, root(또는 sudo) 접속, 인터넷(PGDG·pgpool.net·EPEL) 또는 사내 미러 접근, NTP 시간동기화 |
| 6 | **비번 4종 설계** | §0-3. 환경별(Test/운영) 상이하게 |
| 7 | **앱 정보** | 앱 DB명·계정명(§10), WAS 대역(방화벽·pool_hba), trusted_servers 후보 IP |

### 0-3. 비번 정의 (문서에는 값 미기입)

| 자리표시자 | 용도 | 비고 |
|:---|:---|:---|
| `<PGPOOL계정비번>` | PG 롤 `pgpool` — 헬스체크·SR체크·pool_passwd·wd_lifecheck | PG에 CREATE하는 값과 동일 |
| `<PCP관리비번>` | pcp.conf — 관리 명령(pcp_watchdog_info 등) 인증 | PG와 무관, 신규 결정 |
| `<복제계정비번>` | PG 롤 `replicator` — pg_basebackup·WAL 스트리밍 | - |
| `<앱계정비번>` | 앱 접속 계정(예: `zeus_user`) | §10 |

> 비번에 `!`가 포함되면 bash 대화형 셸에서 히스토리 확장이 걸린다. 세션 시작 시 `set +H` 실행 또는 항상 작은따옴표 사용 (부록 A-11).

### 0-4. 사전 확인 (4대 전부, root)

```bash
ip -br addr            # NIC명 확인·기록 — 치환표의 ens3 자리 (부록 A-18)
cat /etc/os-release    # Rocky/RHEL 9 계열 확인
free -h                # RAM 확인 — §4-1 매트릭스에서 해당 행 선택
timedatectl            # 시간 동기화(NTP) 활성 확인 — 복제·로그 분석 전제
getenforce             # SELinux 상태 기록 (Enforcing이어도 본 절차는 동작 검증됨)
```

> **작업 방식**: 관리용 웹 터미널(HIware 등)은 다중 라인 붙여넣기가 도중에 쪼개질 수 있다(부록 A-16). 다중 라인 작업은 본 문서의 블록을 그대로 `.sh` 파일로 저장해 `bash <파일>` 로 실행한다. 한 줄 커맨드(검증류)는 직접 입력해도 무방하다.

---

## 1. 사전 접수 (구축 시작 전에 완료)

### 1-1. 방화벽 허용 신청

**존 간 통신** (환경에 따라 목적지/출발지 IP는 치환표 값):

| # | 출발지 | 목적지 | 포트/프로토콜 | 방향 | 용도 |
|:---|:---|:---|:---|:---|:---|
| 1 | WAS 대역 (`198.51.100.0/24`) | **VIP** (`192.0.2.100`) | TCP/9999 | 단방향 | 서비스 접속(JDBC). VIP가 float해도 목적지 IP가 같으므로 1건으로 충분 |
| 2 | 관리서버 (`203.0.113.10`) | PgPool 2대 (`192.0.2.11`, `.12`) | TCP/22 | 단방향 | 서버 관리(SSH) |
| 3 | 관리서버 | PG 2대 (`192.0.2.21`, `.22`) | TCP/22 | 단방향 | 서버 관리(SSH) |
| 4 | 관리서버 | PgPool 2대 | TCP/9898 | 단방향 | PCP 관리 (원격 관리 시 `pcp_listen_addresses='*'` 필요 — §8-4) |
| 5 | 관리서버 | PG 2대 | TCP/5432 | 단방향 | DBA 접속(psql) |
| 6 | PgPool 2대 | trusted_servers 후보 (WAS 노드 IP 2개) | TCP/10250 또는 인프라 상시 포트 | 단방향 | upstream 생존 확인 (§11) |

**존 내부(동일 서브넷)도 방화벽 정책 관리 대상인 망이면 추가로 신청** (열려 있는 망이면 불필요 — 먼저 인프라팀 확인):

| # | 출발지 | 목적지 | 포트/프로토콜 | 방향 | 용도 |
|:---|:---|:---|:---|:---|:---|
| 7 | PgPool-1 ↔ PgPool-2 | - | TCP/9000 | 양방향 | Watchdog 쿼리 |
| 8 | PG-1 ↔ PG-2 | - | TCP/5432 | 양방향 | WAL 스트리밍 복제 (역할 전환 대비 양방향) |
| 9 | PgPool 2대 | PG 2대 | TCP/5432 | 단방향 (2x2) | 쿼리·헬스체크 |
| 10 | PgPool 2대 | PG 2대 | TCP/22 | 단방향 (2x2) | **페일오버 승격(SSH pg_ctl promote)** — 미신청 시 VIP만 넘어가고 DB 승격 실패 |

> trusted_servers에 ping(ICMP)을 쓰는 구성이라면 포트 개념이 없는 ICMP 허용이 별도 필요하다 (양식이 TCP/UDP만 지원하면 §11의 TCP 체크 방식으로). PostgreSQL 서버 IP는 trusted_servers에 지정 금지.

### 1-2. VIP 신청 요건

신청서에 명시할 조건 — 어긋나면 watchdog VIP 인계가 동작하지 않는다:

- 수량 **1개** (PostgreSQL 자체에는 VIP 불필요 — PgPool이 라우팅·페일오버 담당)
- PgPool 2대와 **동일 서브넷(VLAN)에서 할당**
- **ARP 기반 floating IP** (서버 NIC에 직접 부착, 노드 간 이동 가능). 특정 서버 MAC 고정·L4 스위치/로드밸런서 결합형 불가
- 용도 예시 문구: "DB 접속 게이트웨이용 가상 IP — PgPool Active/Standby 이중화, ARP 기반 전환"

### 1-3. IT ONE 접수 — THP 영구 비활성화 (PG 2대)

GRUB 변경 + 리부팅이 필요한 운영실 작업. 처리 기간이 걸리므로 최초 접수 (임시 적용은 §2-1에 포함).

```
grubby --update-kernel=ALL --args="transparent_hugepage=never"
```

---

## 2. 커널 튜닝 (정본 postgresql.md §1, pgpool-ii.md §1)

### 2-1. PG 서버 2대 (`192.0.2.21`, `192.0.2.22`)

```bash
# 공통
cat > /etc/sysctl.d/99-infra-common.conf <<'EOF'
fs.file-max = 2097152
net.core.somaxconn = 4096
net.ipv4.tcp_max_syn_backlog = 4096
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 5
EOF

# PostgreSQL 전용
cat > /etc/sysctl.d/99-postgresql-tuning.conf <<'EOF'
vm.swappiness = 1
vm.overcommit_memory = 2
vm.overcommit_ratio = 90
vm.dirty_background_ratio = 5
vm.dirty_ratio = 10
vm.min_free_kbytes = 102400
vm.zone_reclaim_mode = 0
EOF

# THP 임시 비활성 (영구는 §1-3 IT ONE — 리부팅 시 초기화됨)
echo never > /sys/kernel/mm/transparent_hugepage/enabled

# ulimit (PAM 세션)
cat > /etc/security/limits.d/99-infra-common.conf <<'EOF'
*  soft  nofile  1048576
*  hard  nofile  1048576
*  soft  nproc   65536
*  hard  nproc   65536
EOF

# 적용 + 검증
sysctl --load /etc/sysctl.d/99-infra-common.conf
sysctl --load /etc/sysctl.d/99-postgresql-tuning.conf
sysctl vm.swappiness vm.overcommit_memory
cat /sys/kernel/mm/transparent_hugepage/enabled    # [never] 확인
```

### 2-2. PgPool 서버 2대 (`192.0.2.11`, `192.0.2.12`)

```bash
# 공통 파일(99-infra-common.conf)과 ulimit 파일은 2-1과 동일하게 생성

cat > /etc/sysctl.d/99-pgpool-tuning.conf <<'EOF'
vm.swappiness = 10
kernel.sem = 250 32000 250 128
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 32768 65535
EOF

sysctl --load /etc/sysctl.d/99-infra-common.conf
sysctl --load /etc/sysctl.d/99-pgpool-tuning.conf
sysctl kernel.sem    # 250 32000 250 128 확인 — 미설정 시 pgpool 기동 실패(부록 A)
```

> PG 서버 `swappiness=1`, PgPool 서버 `swappiness=10` — 값이 다른 게 정상(역할 차이).

---

## 3. PostgreSQL 설치

### 3-1. 패키지 설치 (PG 2대 공통)

```bash
dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
dnf -qy module disable postgresql
dnf install -y postgresql18-server postgresql18-contrib    # contrib: pgcrypto·btree_gist용(스키마 확장 전제)

# systemd ulimit drop-in (서비스 데몬 적용 — limits.conf는 systemd 서비스에 안 걸림)
mkdir -p /etc/systemd/system/postgresql-18.service.d
printf '[Service]\nLimitNOFILE=1048576\nLimitNPROC=65536\n' > /etc/systemd/system/postgresql-18.service.d/override.conf
systemctl daemon-reload
```

사내 미러 사용 환경이면baseurl을 미러 주소로 교체한다 (인터넷 불가 시 rpm 수반 업로드로 대체).

### 3-2. 초기화 — **PG1(`192.0.2.21`)만. PG2는 initdb 금지**

PG2는 §5에서 `pg_basebackup`으로 통째로 받아오므로 데이터 디렉터리가 비어 있어야 한다. **initdb를 먼저 실행해야 §4가 동작한다** — initdb 전에 §4-1의 `cat >>`를 돌리면 존재하지 않는 파일을 조용히 새로 만들어 "성공한 것처럼" 보이고 §4-2에서 `pg_hba.conf: 그런 파일이나 디렉터리가 없습니다`로 드러난다 (부록 A-15).

```bash
# PG1 만 실행
/usr/pgsql-18/bin/postgresql-18-setup initdb
ls /var/lib/pgsql/18/data/pg_hba.conf    # 파일이 보여야 initdb 성공
```

---

## 4. PG1 (Primary) 설정

### 4-1. postgresql.conf — RAM별 매트릭스

아래 conf 블록은 **8GB 기준 예시**다. 실제 RAM에 맞춰 Memory 섹션 5개 값(`shared_buffers`/`effective_cache_size`/`work_mem`/`maintenance_work_mem`/`max_wal_size`)을 매트릭스에서 교체한다.

| RAM | shared_buffers | effective_cache_size | work_mem | maintenance_work_mem | max_wal_size |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 4 GB* | 1 GB | 3 GB | 4 MB | 192 MB | 1 GB |
| 8 GB | 2 GB | 6 GB | 8 MB | 384 MB | 2 GB |
| 16 GB | 4 GB | 12 GB | 16 MB | 1 GB | 4 GB |
| 32 GB | 8 GB | 24 GB | 32 MB | 2 GB | 16 GB |
| 64 GB | 16 GB | 48 GB | 64 MB | 4 GB | 32 GB |

\* 4GB 행은 정본 매트릭스에 없는 본 프로젝트 산정값 (부록 C-5). 8GB 이상 행은 정본 §2.2.

```bash
cat >> /var/lib/pgsql/18/data/postgresql.conf <<'EOF'
# ---- 표준 설정 (정본 §2.2 매트릭스 — 위 표에서 해당 RAM 행으로 교체) ----
shared_buffers = 2GB
effective_cache_size = 6GB
work_mem = 8MB
maintenance_work_mem = 384MB
wal_buffers = 16MB
wal_level = replica
max_wal_size = 2GB
min_wal_size = 1GB
checkpoint_completion_target = 0.9
max_wal_senders = 5
max_connections = 100
superuser_reserved_connections = 3
hot_standby = on
hot_standby_feedback = on
archive_mode = always
listen_addresses = '*'
statement_timeout = 30000
lock_timeout = 10000
idle_in_transaction_session_timeout = 60000
idle_session_timeout = 1800000
autovacuum = on
autovacuum_max_workers = 3
autovacuum_naptime = 1min
autovacuum_vacuum_scale_factor = 0.1
autovacuum_vacuum_cost_limit = 2000
random_page_cost = 1.1
effective_io_concurrency = 200
EOF
```

> `archive_mode = always` + `archive_command` 미설정 시 PG가 경고 로그를 남긴다 — 백업 체계 확정 시 지정할 자리.

### 4-2. pg_hba.conf

```bash
cat >> /var/lib/pgsql/18/data/pg_hba.conf <<'EOF'
# ---- 표준 접근 정책 (치환표 IP 사용) ----
host  replication  replicator  192.0.2.22/32   scram-sha-256   # PG2 복제
host  all  all  192.0.2.11/32    scram-sha-256   # PgPool-1
host  all  all  192.0.2.12/32    scram-sha-256   # PgPool-2
host  all  all  203.0.113.10/32  scram-sha-256   # 관리서버 (DBA)
EOF
```

### 4-3. 기동 — **계정 생성(§4-4)보다 먼저** (psql은 서버 기동 후에만 동작)

```bash
chown -R postgres:postgres /var/lib/pgsql/18/data
systemctl enable --now postgresql-18
systemctl status postgresql-18 --no-pager | head -5    # active (running) 확인
```

### 4-4. 계정 생성 — **basebackup(§5) 실행 전에** (복제로 PG2에 전파됨)

```bash
set +H
su - postgres -c "psql -c \"CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD '<복제계정비번>';\""
su - postgres -c "psql -c \"CREATE ROLE pgpool WITH LOGIN PASSWORD '<PGPOOL계정비번>';\""
su - postgres -c "psql -c \"GRANT pg_monitor TO pgpool;\""
```

`pg_monitor`는 sr_check가 `pg_stat_replication`을 읽기 위해 필요. 앱 계정(`zeus_user` 등)은 §10에서 별도 등록.

> 비번을 잘못 입력한 채 넘어갔으면 §5 전에 재설정한다 — PG1에서 `ALTER ROLE replicator PASSWORD '<복제계정비번>';` (`pgpool` 계정도 동일 방식, `set +H` 후 실행). §5의 basebackup 인증 실패는 거의 이 경우다 (부록 A-17).

---

## 5. PG2 (Replica) 복제 구성

```bash
# PG2 (192.0.2.22) — 먼저 데이터 디렉터리가 비어 있는지 확인 (A-15 변형)
systemctl status postgresql-18 --no-pager | head -3   # inactive여야 정상
ls -A /var/lib/pgsql/18/data/
# 출력이 있으면(§4를 PG2에서 실행한 찌꺼기 등) 정리 후 재생성 — PG2에는 아직 원본이 없으므로 안전
rm -rf /var/lib/pgsql/18/data
mkdir -p /var/lib/pgsql/18/data
chown postgres:postgres /var/lib/pgsql/18/data && chmod 700 /var/lib/pgsql/18/data

# basebackup — 비번은 환경변수로 넘겨 타이포 방지 (su에 대시 없이 쓰면 전달됨)
PGPASSWORD='<복제계정비번>' su postgres -c 'pg_basebackup -h 192.0.2.21 -U replicator -D /var/lib/pgsql/18/data -Fp -Xs -R -P'

systemctl enable --now postgresql-18
```

`-R`이 `standby.signal`과 `primary_conninfo`를 자동 생성한다.

---

## 6. 복제 검증

```bash
# 1) PG1 — 복제 상태
su - postgres -c "psql -c \"SELECT application_name, client_addr, state, sync_state FROM pg_stat_replication;\""
# 기대: state = streaming (async는 정상 — 표준 아키텍처가 비동기 SR)

# 2) PG2 — 복구 모드
su - postgres -c "psql -c \"SELECT pg_is_in_recovery();\""     # t

# 3) 쓰기 전파 (PG1에서 CREATE DATABASE replaytest; → PG2에서 psql -lqt | grep replaytest → PG1에서 DROP)

# 4) 파라미터 적용 확인 (conf 오타 방지)
su - postgres -c "psql -c 'SHOW shared_buffers; SHOW statement_timeout; SHOW idle_session_timeout;'"
# 기대: §4-1 매트릭스 값 / 30s / 30min
```

---

## 7. PgPool 설치 (양쪽 서버)

저장소 3종을 조합한다 — 패키지 출처가 2곳이고 이름이 다르다는 게 함정이었다 (부록 A-1).

```bash
# ① PGDG (psql 클라이언트용)
dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
dnf -qy module disable postgresql
dnf install -y postgresql18

# ② pgpool.net 공식 저장소 (4.7.3 — watchdog CVE 7건 패치 포함 보안 릴리스)
dnf install -y https://www.pgpool.net/yum/rpms/4.7/redhat/rhel-9-x86_64/pgpool-II-release-4.7-1.noarch.rpm

# ③ 의존성 libmemcached.so.11 — Rocky 9 CRB의 libmemcached-awesome (EPEL이 아님)
dnf install -y epel-release
crb enable
dnf install -y libmemcached-awesome

# ④ 본체
dnf install -y pgpool-II-pg18

# ulimit drop-in
mkdir -p /etc/systemd/system/pgpool.service.d
printf '[Service]\nLimitNOFILE=1048576\nLimitNPROC=65536\n' > /etc/systemd/system/pgpool.service.d/override.conf
systemctl daemon-reload

pgpool --version    # pgpool-II version 4.7.3 (tasukiboshi) 확인
```

> `pgpool-II-pg18-extensions`는 PostgreSQL 서버 쪽 확장 모듈이라 **PgPool 노드에 불필요** (SSH 기반 failover.sh 설계에서는 생략 가능).
> 서비스 실행 계정은 `User=postgres`다 — 이후 모든 파일 소유권·SSH 키·sudoer가 이 계정 기준 (§8).

---

## 8. PgPool 설정 (양쪽 서버, 표시 없으면 동일하게)

### 8-1. 노드 번호 — 서버별로 다름

```bash
# PgPool-1 (192.0.2.11)
echo 0 > /etc/pgpool-II/pgpool_node_id
# PgPool-2 (192.0.2.12)
echo 1 > /etc/pgpool-II/pgpool_node_id
```

rpm 기본값은 양쪽 다 0 — 이 상태로 띄우면 두 노드가 같은 번호로 충돌한다.

### 8-2. sudoers + arping 권한

서비스가 postgres 계정으로 도므로 VIP 제어(`ip`)와 gratuitous ARP(`arping`)에 권한을 준다.

```bash
cat > /etc/sudoers.d/pgpool <<'EOF'
postgres ALL=(root) NOPASSWD: /usr/sbin/ip, /usr/sbin/arping
EOF
chmod 440 /etc/sudoers.d/pgpool
visudo -c                        # "parsed OK" 확인 — 이것이 VIP 동작의 필수 경로다

# (보험) arping 직접 실행 경로용 capability. /usr/sbin/arping이 심볼릭 링크면
# 링크에는 xattr을 못 붙여 setcap이 Invalid argument로 실패하므로 readlink -f로
# 실제 대상에 부여한다 (부록 A-16). 이 단계가 실패해도 skip 가능 — 본 구성의
# arping_cmd는 sudo 경유라 sudoers만으로 동작한다. 필요 여부는 §9 페일오버 시나리오 3으로 판정.
ARPING_REAL=$(readlink -f /usr/sbin/arping)
setcap cap_net_raw=ep "$ARPING_REAL" && getcap "$ARPING_REAL"   # cap_net_raw=ep 확인 (iputils 업데이트 시 재적용)
```

### 8-3. SSH 키 (페일오버 승격 명령용) — 스크립트 방식 (§0-4 작업 방식)

서비스가 postgres 계정으로 동작하므로 **postgres 계정의 키**를 만든다 (root 키 아님).

**1단계 — PgPool 각 서버에서** 키 생성 스크립트 실행. `NODE_NAME`은 서버별로 `pgpool-node1` / `pgpool-node2`:

```bash
cat > /root/pgpool-ssh-keygen.sh <<'EOF'
#!/bin/bash
set -euo pipefail
NODE_NAME="pgpool-node1"                      # PgPool-2에서는 pgpool-node2
mkdir -p ~postgres/.ssh && chmod 700 ~postgres/.ssh
if [ ! -f ~postgres/.ssh/id_ed25519 ]; then
    ssh-keygen -t ed25519 -N '' -f ~postgres/.ssh/id_ed25519 -C "$NODE_NAME"
fi
chown -R postgres:postgres ~postgres/.ssh
echo "== 이 공개키를 복사해 PG 서버용 스크립트(2단계)의 KEY 변수에 넣는다 =="
cat ~postgres/.ssh/id_ed25519.pub
EOF
bash /root/pgpool-ssh-keygen.sh
```

**2단계 — PG 서버(`192.0.2.21`, `192.0.2.22` 각각)에서** 공개키 등록 스크립트 실행. `KEY1`/`KEY2`에 1단계에서 복사한 PgPool 두 대의 공개키를 각각 한 줄로 채운다:

```bash
cat > /root/pgpool-add-keys.sh <<'EOF'
#!/bin/bash
set -euo pipefail
KEY1='ssh-ed25519 AAAA... pgpool-node1것'     # PgPool-1 공개키
KEY2='ssh-ed25519 AAAA... pgpool-node2것'     # PgPool-2 공개키
mkdir -p ~postgres/.ssh && chmod 700 ~postgres/.ssh
touch ~postgres/.ssh/authorized_keys
grep -qxF "$KEY1" ~postgres/.ssh/authorized_keys || echo "$KEY1" >> ~postgres/.ssh/authorized_keys
grep -qxF "$KEY2" ~postgres/.ssh/authorized_keys || echo "$KEY2" >> ~postgres/.ssh/authorized_keys
chmod 600 ~postgres/.ssh/authorized_keys
chown -R postgres:postgres ~postgres/.ssh
echo "등록 완료:"; cat ~postgres/.ssh/authorized_keys
EOF
vi /root/pgpool-add-keys.sh        # KEY1/KEY2 값 채우기
bash /root/pgpool-add-keys.sh
```

`grep -qxF ... ||` 가드로 재실행 시 중복 등록을 막는다 — 스크립트는 몇 번 돌려도 같은 상태가 된다.

**3단계 — 검증** (PgPool 각 서버에서. 키가 postgres 계정 홈에 있으므로 **postgres 계정으로 실행**한다 — root에서 그냥 `ssh`를 치면 root의 키(/root/.ssh)만 찾아 비번 프롬프트가 뜬다. `su -`의 대시 필수):

```bash
su - postgres -c 'ssh -o StrictHostKeyChecking=accept-new postgres@192.0.2.21 "/usr/pgsql-18/bin/pg_ctl status -D /var/lib/pgsql/18/data"'
su - postgres -c 'ssh -o StrictHostKeyChecking=accept-new postgres@192.0.2.22 "/usr/pgsql-18/bin/pg_ctl status -D /var/lib/pgsql/18/data"'
# 비번 없이 "pg_ctl: server is running" 이 나오면 통과
```

> 비번 프롬프트가 계속 뜨면: ① PG 서버에서 `cat ~postgres/.ssh/authorized_keys` — 정확히 2줄, 각 한 줄로 끝나는지(공개키가 쪼개져 들어가면 인증 실패) ② SELinux Enforcing이면 PG 서버에서 `restorecon -R -v ~postgres/.ssh` (sshd가 authorized_keys를 못 읽는 흔한 원인).

> 이 검증 통과 = 페일오버 전제 조건 확보다. `failover.sh`는 페일오버 시 이 SSH 경로로 `pg_ctl promote`를 실행한다 — 여기가 깨진 채 넘어가면 "VIP는 넘어가고 DB 승격만 실패"하는 상태가 된다.

### 8-4. pgpool.conf 전문

```bash
cd /etc/pgpool-II
cp -p pgpool.conf pgpool.conf.orig
cat > pgpool.conf <<'EOF'
# -------------------------------
# 리스닝
# -------------------------------
listen_addresses = '*'
port = 9999
pcp_port = 9898
pcp_listen_addresses = '*'          # 미설정 시 9898이 localhost에만 바인딩(원격 관리 불가)

# -------------------------------
# 백엔드 PostgreSQL
# -------------------------------
backend_hostname0 = '192.0.2.21'
backend_port0 = 5432
backend_weight0 = 1                 # Primary: 쓰기 전담 + 최소 읽기
backend_data_directory0 = '/var/lib/pgsql/18/data'
backend_flag0 = 'ALLOW_TO_FAILOVER'

backend_hostname1 = '192.0.2.22'
backend_port1 = 5432
backend_weight1 = 3                 # Replica: 읽기 부하 집중 (25%:75%)
backend_data_directory1 = '/var/lib/pgsql/18/data'
backend_flag1 = 'ALLOW_TO_FAILOVER'

# -------------------------------
# 커넥션 풀링 (정본 표준값)
# -------------------------------
num_init_children = 120
max_pool = 1
child_life_time = 1680              # 28min
connection_life_time = 1680         # 28min
client_idle_limit = 600             # 10min
reserved_connections = 1

# -------------------------------
# 로드밸런싱
# -------------------------------
load_balance_mode = on
backend_clustering_mode = 'streaming_replication'

# -------------------------------
# 헬스체크 / SR 체크
# -------------------------------
health_check_period = 30
health_check_timeout = 10
health_check_max_retries = 3
health_check_user = 'pgpool'
health_check_password = '<PGPOOL계정비번>'
health_check_database = 'postgres'
sr_check_period = 10
sr_check_user = 'pgpool'
sr_check_password = '<PGPOOL계정비번>'
sr_check_database = 'postgres'

# -------------------------------
# 프론트엔드 인증
# -------------------------------
enable_pool_hba = on

# -------------------------------
# 페일오버 — 치환자까지 그대로 (경로만 쓰면 인자가 전달되지 않는다)
# -------------------------------
failover_command = '/etc/pgpool-II/failover.sh %d %h %p %D %m %H %M %P %r %N'

# -------------------------------
# Watchdog
# -------------------------------
use_watchdog = on
hostname0 = '192.0.2.11'
wd_port0 = 9000
pgpool_port0 = 9999
hostname1 = '192.0.2.12'
wd_port1 = 9000
pgpool_port1 = 9999

delegate_ip = '192.0.2.100'
if_up_cmd = '/usr/bin/sudo /usr/sbin/ip addr add $_IP_$/24 dev ens3 label ens3:0'
if_down_cmd = '/usr/bin/sudo /usr/sbin/ip addr del $_IP_$/24 dev ens3'
arping_path = '/usr/sbin'
arping_cmd = '/usr/bin/sudo /usr/sbin/arping -U $_IP_$ -w 1 -I ens3'

# 2대 구성 필수 — 1표로 쿼럼 성립 (없으면 노드 1대 사망 시 VIP 미승계)
enable_consensus_with_half_votes = on

# 라이프체크: 쿼리 모드 (heartbeat는 heartbeat_destination/device 별도 정의 필요 — 부록 A-4)
wd_lifecheck_method = 'query'
wd_interval = 10
wd_lifecheck_user = 'pgpool'        # query 모드 필수 (미설정 시 lifecheck 기동 안 함)
wd_lifecheck_password = '<PGPOOL계정비번>'

# upstream 생존 확인 — 방화벽 개통 후 §11 검증해서 주석 해제
# trusted_servers = '198.51.100.11,198.51.100.12'
# trusted_server_command = 'ping -q -c3 %h'
EOF

# 비번 치환 (! 포함 시 set +H 먼저)
set +H
sed -i "s/<PGPOOL계정비번>/실제비번/g" pgpool.conf
chmod 600 pgpool.conf
grep -n password pgpool.conf        # 자리표시자 잔여 없는지 확인

# NIC명 치환 — §0-4에서 확인한 실제 NIC이 ens3이 아니면 반드시 교체 (부록 A-18: 미교체 시 VIP 미부착)
# sed -i 's/ens3/실제NIC명/g' pgpool.conf
grep -nE 'if_up_cmd|if_down_cmd|arping_cmd' pgpool.conf
```

> NIC명 치환은 **양쪽 PgPool 모두** 적용한다 — 한쪽만 고치면 VIP 인계 시 반대쪽에서 붙잡지 못한다.

### 8-5. 인증 파일 3종

```bash
cd /etc/pgpool-II

# ① PCP 관리 (md5 — pg_md5가 맞는 도구)
echo "pgpool:$(pg_md5 '<PCP관리비번>')" >> pcp.conf

# ② 프론트엔드 인증 — SCRAM은 평문 등록 (pg_md5 --scram 같은 옵션은 없다: 부록 A-6)
echo 'pgpool:<PGPOOL계정비번>' > pool_passwd

# ③ 프론트엔드 접근 정책 — loopback 포함(§9 로컬 검증 전제, A-19). WAS 대역·관리서버는 치환표 값으로
cat > pool_hba.conf <<'EOF'
host all all 127.0.0.1/32 scram-sha-256
host all all ::1/128 scram-sha-256
host all all 192.0.2.0/24 scram-sha-256
host all all 198.51.100.0/24 scram-sha-256
host all all 203.0.113.10/32 scram-sha-256
EOF
```

### 8-6. failover.sh

```bash
cat > /etc/pgpool-II/failover.sh <<'EOF'
#!/bin/sh
failed_node_id=$1
failed_host_name=$2
failed_port=$3
failed_db_cluster=$4
new_main_node_id=$5
new_main_host_name=$6
new_main_port=$7
new_main_db_cluster=$8
old_main_node_id=$9
old_main_host_name=${10}

if [ $failed_node_id = $old_main_node_id ]; then
    ssh -T -o StrictHostKeyChecking=accept-new postgres@$new_main_host_name \
        "/usr/pgsql-18/bin/pg_ctl promote -D $new_main_db_cluster"
fi
exit 0
EOF
chmod 755 /etc/pgpool-II/failover.sh
```

### 8-7. 소유권 정리 (서비스 계정 postgres가 읽게)

```bash
chown postgres:postgres /etc/pgpool-II/pgpool.conf /etc/pgpool-II/pcp.conf \
  /etc/pgpool-II/pool_passwd /etc/pgpool-II/pool_hba.conf \
  /etc/pgpool-II/failover.sh /etc/pgpool-II/pgpool_node_id
chmod 600 /etc/pgpool-II/pgpool.conf /etc/pgpool-II/pcp.conf /etc/pgpool-II/pool_passwd
ls -l /etc/pgpool-II/    # 전부 postgres 소유 확인
```

---

## 9. 기동과 검증

기동 순서가 리더를 결정한다 — **PgPool-1 먼저**(우선순위 동률 시 먼저 시작한 쪽이 리더가 되어 VIP를 보유).

```bash
# PgPool-1 (192.0.2.11)
systemctl enable --now pgpool
ss -tlnp | grep -E '9999|9898|9000'    # 세 포트 리슨 확인
ip addr | grep -w 192.0.2.100          # VIP 부착 확인 (NIC명 무관 — A-18)

# PgPool-2 (192.0.2.12)
systemctl enable --now pgpool
```

검증 (PgPool-1에서, PCP 비번은 `<PCP관리비번>`):

```bash
# 1) Watchdog — Total Nodes 2 / LEADER(PgPool-1) / STANDBY(PgPool-2) / VIP up YES
pcp_watchdog_info -h 192.0.2.11 -p 9898 -U pgpool

# 2) 백엔드 — node 0(PG-1) up/primary, node 1(PG-2) up/standby
#    (pool_hba의 loopback 라인(§8-5 ③)이 있어야 동작 — A-19)
PGPASSWORD='<PGPOOL계정비번>' psql -h 127.0.0.1 -p 9999 -U pgpool postgres -c "show pool_nodes;"

# 3) 읽기 분산 — 반복 실행 시 PG-1/PG-2가 1:3 비율로 섞여 나오면 정상
PGPASSWORD='<PGPOOL계정비번>' psql -h 127.0.0.1 -p 9999 -U pgpool postgres -c "SELECT inet_server_addr();"
```

에러 시: `journalctl -u pgpool --no-pager | tail -40` 의 FATAL/ERROR 라인 → 부록 A 대조.

### 페일오버 테스트 (구축 최종 관문 — 서비스 영향 있는 시나리오)

| # | 시나리오 | 기대 결과 |
|:---|:---|:---|
| 1 | PG1 postgresql-18 stop | Replica 승격(failover.sh SSH promote), 쓰기 가능 |
| 2 | 승격 상태에서 PG1 재기동 | 재합류(수동 재편입 절차 — 정본 postgresql.md §6) |
| 3 | PgPool-1 pgpool stop | **VIP가 PgPool-2로 인계**(half_votes 동작 확인), 복구 시 standby 합류 |

---

## 10. 앱 계정 등록 패턴

스키마 DDL은 **Primary에 직접**(PgPool 경유 금지 — 대형 DDL+COPY는 변수만 증가), `ON_ERROR_STOP` 필수, 전용 DB(예: `edge`)에 실행. 앱 계정이 늘 때마다 **3곳 동기화**:

```bash
# ① PG 롤 비번 (Primary에서 — WAL로 PG2 자동 적용)
set +H
su - postgres -c "psql -c \"ALTER ROLE zeus_user PASSWORD '<앱계정비번>';\""

# ② 양쪽 PgPool의 pool_passwd (평문)
echo 'zeus_user:<앱계정비번>' >> /etc/pgpool-II/pool_passwd
chown postgres:postgres /etc/pgpool-II/pool_passwd && chmod 600 /etc/pgpool-II/pool_passwd

# ③ 반영 후 검증 (VIP 경유)
pcp_reload_config -h 192.0.2.11 -p 9898 -U pgpool
PGPASSWORD='<앱계정비번>' psql -h 192.0.2.100 -p 9999 -U zeus_user -d edge -c "SELECT current_user, inet_server_addr();"
```

한 곳이라도 어긋나면 `SCRAM authentication failed: pool_passwd file does not contain an entry` 가 계정별로 재생산된다 (부록 A-7). 스키마가 만드는 모든 로그인 롤도 동일 패턴으로 등록.

---

## 11. trusted_servers 확정 (방화벽 개통 후)

미개통 상태에서 노드 IP를 지정하면 watchdog이 upstream 전멸로 오판해 VIP를 반납한다 — 반드시 개통·검증 후 주석 해제.

포트 선정 기준:

- **인프라 상시 포트여야 한다** (노드가 살아있는 항상 열린 포트). 앱 서비스 포트는 배포 중단 시 VIP를 잘못 반납한다. PostgreSQL 서버 IP는 지정 금지(공식 문서 경고)
- K8s 환경이면 워커 노드 kubelet **TCP/10250** (노드 생존과 1:1). 그 외 환경이면 내부 DNS TCP/53 또는 WAS 방향 게이트웨이

```bash
# PgPool 서버에서 응답 확인 (예: K8s worker kubelet)
nc -zv -w 3 198.51.100.11 10250
# 응답하면 §8-4의 trusted_servers 주석 해제 + 값 확정 후
pcp_reload_config -h 192.0.2.11 -p 9898 -U pgpool
```

---

## 부록 A. 구축 함정 사전 (에러 → 원인 → 조치, 누적 19종)

| # | 증상/에러 | 원인 | 조치 |
|:---|:---|:---|:---|
| A-1 | `일치하는 인수가 없습니다: pgpool-II-pg18` | 패키지 출처 2곳 — PGDG는 `pgpool-II`(접미사 없음, 4.7.2까지), `pgpool-II-pg18`은 pgpool.net 전용 | §7-② release RPM 등록 후 설치 |
| A-2 | `nothing provides libmemcached.so.11` | Rocky 9 기본/PGDG에 없음 | `crb enable` + `libmemcached-awesome` (EPEL이 아님) |
| A-3 | `일치하는 인수가 없습니다: postgresql18` (PgPool 노드) | PgPool 노드에 PGDG 미등록 | §7-① PGDG 등록 |
| A-4 | `FATAL: invalid life-check configuration. no heartbeat interfaces defined` | heartbeat 방식은 heartbeat_destination/heartbeat_device 명시 필요 | 본 런북은 query 방식 채택(`wd_lifecheck_method='query'`) |
| A-5 | `wd_lifecheck_user is empty` WARNING | query 라이프체크 필수 계정 미설정 | §8-4 `wd_lifecheck_user/password` |
| A-6 | `pg_md5: unrecognized option '--scram'` | pg_md5는 md5 전용 도구 | SCRAM pool_passwd은 **평문**(또는 pg_enc AES) — §8-5 |
| A-7 | `pool_passwd file does not contain an entry for "..."` | 앱 계정 미등록 | §10 3곳 동기화 |
| A-8 | PCP 9898 원격 접속 `Connection refused` | 9898이 localhost에만 바인딩 | `pcp_listen_addresses = '*'` |
| A-9 | VIP 미부착 / gratuitous ARP 실패 | postgres 계정에 ip·arping 권한 없음 | §8-2 sudoers(필수) + setcap(보험) |
| A-10 | Watchdog 노드 인식 이상 | pgpool_node_id 양쪽 모두 0(rpm 기본값) | §8-1 노드별 0/1 |
| A-11 | 비번 설정 명령이 깨져 동작 | `!` 히스토리 확장 | `set +H` 또는 작은따옴표 |
| A-12 | 페일오버 시 DB 미승격 | failover_command에 경로만 지정(인자 미전달) | `%d %h %p %D %m %H %M %P %r %N` 치환자 명시 |
| A-13 | 노드 1대 사망 시 VIP 안 넘어감 | 2대 과반수 쿼럼 미성립 | `enable_consensus_with_half_votes = on` |
| A-14 | `CREATE EXTENSION pgcrypto` 실패 | contrib 미설치 | §3-1 `postgresql18-contrib` 포함 |
| A-15 | §4-2에서 `pg_hba.conf: 그런 파일이나 디렉터리가 없습니다` | initdb 미실행 상태 진입 — `cat >>`는 대상 파일이 없어도 조용히 새로 만들어 §4-1이 "성공한 것처럼" 보임 | §3-2 initdb를 먼저: 데이터 디렉터리에 찌꺼기 postgresql.conf가 있으면 제거 후 initdb → §4-1부터 재실행 |
| A-16 | `setcap: Invalid argument` 또는 usage 배너 출력 | /usr/sbin/arping이 심볼릭 링크라 xattr 부여 불가 (+ 웹 터미널 붙여넣기 라인 쪼개짐) | `readlink -f`로 실제 대상에 setcap (§8-2). 실패 시 skip — sudoers 경유가 필수 경로, §9 시나리오 3으로 판정 |
| A-17 | §5 basebackup에서 `사용자 "replicator"의 password 인증을 실패했습니다` | §4-4 비번 입력 오타 | PG1에서 `ALTER ROLE replicator PASSWORD '...'` 재설정 후, basebackup은 `PGPASSWORD=... su postgres -c '...'` 형태로 타이포 여지 제거 (§5) |
| A-18 | `ip addr show ens3`: Device does not exist / VIP 미부착 | 환경(VM 템플릿)마다 NIC명 상이 — conf의 if_up/if_down/arping_cmd가 존재하지 않는 NIC를 지정 | §0-4 `ip -br addr`로 실제 이름 확인 → conf 3줄 치환 → **restart** (if_*/watchdog 계열은 reload 불가). 양쪽 PgPool 모두 적용 |
| A-19 | `no pool_hba.conf entry for host "127.0.0.1"` | pool_hba.conf에 loopback 라인 부재 — 로컬 검증(psql -h 127.0.0.1)이 걸릴 곳 없음 | §8-5 pool_hba에 `127.0.0.1/32`·`::1/128` 포함 후 `pcp_reload_config` |

## 부록 B. 환경 적용 체크리스트

새 환경에 적용할 때 §0-1 치환표 외에 확인할 항목:

| 항목 | 확인 |
|:---|:---|
| 존 내부 방화벽 | 동일 서브넷 통신이 개방된 망인가? 아니면 §1-1 7~10번(존 내부분)까지 신청 |
| VIP 유형 | ARP floating 가능 형태로 발급되는가 (§1-2) |
| RAM | §4-1 매트릭스에서 해당 행 선택, §6-4 검증 기대값도 그 값으로 |
| NIC | §0-4 실측 → §8-4 치환 |
| 저장소 접근 | PGDG·pgpool.net·EPEL 직접 접근 또는 사내 미러 |
| 비번 | 환경별 상이(운영/Test 동일 비번 금지), `!` 포함 시 `set +H` |
| 관리 도구 | 웹 터미널 다중 라인 쪼개짐 — §0-4 작업 방식(.sh 실행) |

## 부록 C. 정본 정정 대기 사항 (update-guide 대상)

본 런북이 정본(`reports/final/pgpool-ii.md`)에 앞서 반영하는 값 — 검증 완료 후 update-guide 절차로 정본에 반영한다:

1. `enable_consensus_with_half_votes = on` 누락 — 2대 구성에서 VIP 페일오버 불가
2. `failover_command` 경로만 기재 — 치환자(`%d %h ...`) 명시 필요
3. 기준 버전 4.7.2 → 4.7.3 (2026-09-29 보안 릴리스, watchdog CVE 7건)
4. (보강) watchdog 라이프체크 방식 문서화 — heartbeat 사용 시 heartbeat_destination/device 필수 또는 query 방식 + wd_lifecheck_user
5. 정본 §2.2 매트릭스 4GB 행 추가 — 산정값: shared_buffers 1GB / effective_cache_size 3GB / work_mem 4MB / maintenance_work_mem 192MB / wal_buffers 16MB / max_wal_size 1GB (구축 검증 후 확정)
