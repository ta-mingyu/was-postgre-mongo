# nginx 1.22.1 튜닝 리서치 — 버전 시효성 · 서버 config · OS/systemd

> 리서치 일자: 2026-09-22
> 목적: nginx 1.22.1 + JVM WAS(jar) 동일 호스트 병설 서버(62 GB RAM / 16 vCPU)의 (1) OS 커널 파라미터·(2) nginx.conf 튜닝 기준 도출 — 전사 표준 정본 `reports/final/web-nginx.md`의 원천 근거. 역방향 프록시(WAS 연결) 중심, 정적 서빙·TLS 종단 패턴 병기
> 출처 정책: nginx.org 공식 문서·CHANGES·security advisories·공식 저장소(github.com/nginx/{nginx,pkg-oss})·배포판 공식 패키징 저장소만 인용. 일반 블로그·커뮤니티 글 인용 금지(프로젝트 규칙, `harness/gotchas.md` #10)

---

## 1. 버전 검증·보안 지원 상태

### 1.1 현재 버전 체계 (2026-09-22 기준)

| 구분 | 버전 | 릴리스 날짜 | 출처 |
|---|---|---|---|
| Mainline | 1.31.6 | 2026-09-15 | https://nginx.org/en/download.html, https://nginx.org/en/CHANGES |
| Stable | 1.30.5 | 2026-09-15 | https://nginx.org/en/download.html, https://nginx.org/en/CHANGES-1.30 |
| Legacy | 1.28.3 / 1.26.3 / 1.24.0 / **1.22.1** / 1.20.2 … | — | https://nginx.org/en/download.html |

- 1.31.6과 1.30.5는 같은 날 릴리스 — CVE-2026-90439(HTTP/3 + OpenSSL 3.5.0 이하 힙 오버플로) 동시 수정. **현행 mainline + stable 두 계열만 패치하는 정책의 실증**
- stable 브랜치 흐름: 1.22.0(2022-05-24) → 1.24.0(2023-04-11) → 1.26.0(2024-04-23) → 1.28.0(2025-04-23) → 1.30.0(2026-04-14), 통상 1년 주기 (각 CHANGES-1.x)

### 1.2 nginx 1.22.1 상태

| 항목 | 값 | 출처 |
|---|---|---|
| 1.22.0(stable 브랜치 시작) | 2022-05-24 | https://nginx.org/en/CHANGES-1.22 |
| 1.22.1(**브랜치 최종 릴리스**) | 2022-10-19 | https://nginx.org/en/CHANGES-1.22 |
| 1.22 브랜치 지원 종료 | 2023-04-11 (1.24.0 출시로 대체) | https://nginx.org/en/CHANGES-1.24 |
| 이후 브랜치 패치 | **전무** — download 페이지 Legacy 분류 | https://nginx.org/en/download.html |

- 1.22.1 자체는 CVE-2022-41741/41742(mp4 모듈)의 **수정 릴리스**였음 — 이 두 건은 1.22.1 미해당 (CHANGES-1.22, security_advisories "Not vulnerable: 1.23.2+, 1.22.1+")

### 1.3 1.22.1 노출 CVE — 19건 (2022-10-19 이후 공개)

심각도는 nginx 권고 페이지 표기(major가 최상). "기본 빌드" 여부는 모듈 문서의 "not built by default" 원문 기준.

**기본 빌드·흔한 설정으로 도달 가능 — 10건:**

| CVE | 설명 | 수정 버전 | 심각도 | 조건 |
|---|---|---|---|---|
| CVE-2026-42533 | map+regex 사용 시 버퍼 오버플로 | 1.31.3+ / 1.30.4+ | **major** | map에 regex 사용 시 |
| CVE-2026-9256 | rewrite 모듈 버퍼 오버플로 | 1.31.1+ / 1.30.2+ | medium | 트리거 조건 권고문 미명시 |
| CVE-2026-42945 | rewrite 모듈 버퍼 오버플로 | 1.31.0+ / 1.30.1+ | medium | 위와 동일 |
| CVE-2026-56434 | SSI 모듈 use-after-free | 1.31.3+ / 1.30.4+ | medium | `ssi on` 필요 |
| CVE-2026-42946 | scgi/uwsgi 모듈 버퍼 오버리드 | 1.31.0+ / 1.30.1+ | medium | scgi_pass/uwsgi_pass 사용 시 |
| CVE-2026-42055 | proxy_v2/grpc 모듈 버퍼 오버플로 | 1.31.2+ / 1.30.3+ | medium | PROXY protocol v2 또는 gRPC 사용 시 |
| CVE-2026-40701 | OCSP 내 resolver use-after-free | 1.31.0+ / 1.30.1+ | medium | `resolver` + OCSP 사용 시 |
| CVE-2026-42934 | charset 모듈 버퍼 오버리드 | 1.31.0+ / 1.30.1+ | low | `charset` 지시어 사용 시 |
| CVE-2026-48142 | charset 모듈 버퍼 오버리드 | 1.31.2+ / 1.30.3+ | low | 위와 동일 |
| CVE-2025-23419 | SSL 세션 재사용 취약점 | 1.27.4+ / 1.26.3+ | medium | 공유 세션 캐시·세션 티켓 + 멀티 server 블록 |

**비기본 모듈 조건부 — 8건 + HTTPS upstream 조건부 1건:**

| CVE | 설명 | 수정 버전 | 심각도 | 조건 |
|---|---|---|---|---|
| CVE-2026-27784 / CVE-2026-32647 | mp4 모듈 버퍼 오버플로 | 1.29.7+ / 1.28.3+ | medium | `--with-http_mp4_module` |
| CVE-2024-7347 | mp4 모듈 버퍼 오버리드 | 1.27.1+ / 1.26.2+ | low | 위와 동일(개별 패치 존재: https://nginx.org/download/patch.2024.mp4.txt) |
| CVE-2026-27654 | dav 모듈 버퍼 오버플로 | 1.29.7+ / 1.28.3+ | medium | `--with-http_dav_module` |
| CVE-2026-60005 | slice 모듈 메모리 유출 | 1.31.3+ / 1.30.4+ | medium | `--with-http_slice_module` |
| CVE-2026-27651 / CVE-2026-28753 / CVE-2025-53859 | mail 모듈(NULL 역참조·인젝션·오버리드) | 1.29.7+ / 1.28.3+ 등 | low~medium | `--with-mail` |
| CVE-2026-1642 | SSL upstream 인젝션 | 1.29.5+ / 1.28.2+ | medium | `proxy_pass https://` 업스트림 사용 시 |

(전 행 출처: https://nginx.org/en/security_advisories.html 원문 표)

- HTTP/3 전용 9건은 취약 범위가 모두 1.25.0+ — 1.22.1 비해당
- **CVE-2023-44487(HTTP/2 Rapid Reset)은 nginx.org 권고 페이지에 미등재** — nginx는 이 건을 nginx CVE로 분류하지 않았고, 1.25.3의 "improved detection of misbehaving clients when using HTTP/2" hardening만 존재(1.22 백포트 없음) (https://nginx.org/en/CHANGES)
- 권고 페이지는 어떤 CVE에도 설정 기반 완화법을 제시하지 않음 — 업그레이드 또는 개별 패치만 제시

**결론: 1.22.1은 현행 공식 지원 대상이 아니다. 미수정 CVE 19건 노출(기본 빌드 도달 가능 10건, 그중 major 1건).**

### 1.4 지원 정책 원문 근거

- 공식 SECURITY.md: *"Security fixes will be applied to all supported stable releases, as well as the mainline version, as applicable. We recommend using the most recent mainline or stable release of nginx."* (https://raw.githubusercontent.com/nginx/nginx/master/SECURITY.md)
- F5 admin guide: mainline = 1~2개월 갱신·최신 기능 포함, stable = 1년 1회 갱신·mainline 백포트 중심, *"Mainline is recommended for production unless your organization has strict requirements for stability"* (https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/)
- 전사 표준 관점: 연 1회 브랜치 + 백포트 중심의 **stable 라인(현재 1.30.5)을 권장 기준**으로 채택

---

## 2. 서버 config 튜닝 — 공식 문서 기준 매트릭스

> 검증 방법: nginx.org/en/docs/ 현재 문서 + 지시어별 "since 버전" 표기 + **nginx 1.22.1 공식 소스 tarball**(nginx-1.22.1.tar.gz) 기본값 코드 교차 검증. 근거 등급: 문서 원문 > CHANGES > 공식 소스 코드.

### 2.1 1.22.1과 현재 문서 기본값이 다른 지시어 — 4건 (표준값 작성 시 필수 반영)

| 지시어 | 1.22.1 기본 | 현재(1.31.x) 기본 | 변경 시점 | 출처 |
|---|---|---|---|---|
| `proxy_http_version` | **1.0** | 1.1 | 1.29.7 | https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_http_version |
| upstream `keepalive` | **없음(비활성)** | 32 local(기본 활성) | 1.29.7 | https://nginx.org/en/docs/http/ngx_http_upstream_module.html#keepalive |
| `ssl_protocols` | **TLSv1 TLSv1.1 TLSv1.2** | TLSv1.2 TLSv1.3 | TLSv1.3 추가 1.23.4 / TLSv1·1.1 제외 1.27.3 | https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_protocols |
| http2 활성 | `listen ... http2` 파라미터 | `http2 on;` 지시어(파라미터 deprecated) | 1.25.1 | https://nginx.org/en/docs/http/ngx_http_v2_module.html#http2 |

- **1.22.1에서 upstream keepalive를 쓰려면 3종 명시 필수**: `keepalive N` + `proxy_http_version 1.1` + `proxy_set_header Connection ""` — 1.22.1 소스의 기본 프록시 헤더 테이블에 `Connection: close`가 내장(ngx_http_proxy_module.c)이므로 헤더 덮어쓰기 없이는 커넥션 재사용 불가. 공식 예시 원문: *"For HTTP, the `proxy_http_version` directive should be '1.1' … and the 'Connection' header field should be cleared."* (ngx_http_upstream_module.html#keepalive)
- upstream `keepalive`는 **유휴 커넥션 캐시 수만 제한** — 총 업스트림 연결 수 제한 아님 (동일 문서 원문)

### 2.2 core / events — 기본값 매트릭스

| 지시어 | 기본값 | 원문 요지 | 출처 |
|---|---|---|---|
| `worker_processes` | 1 | "auto" = 가용 CPU 코어 수 자동 탐지 | docs/ngx_core_module.html#worker_processes |
| `worker_rlimit_nofile` | 없음(미설정) | *"Changes the limit on the maximum number of open files (RLIMIT_NOFILE) **for worker processes**. Used to increase the limit **without restarting the main process**."* — reload로 반영 | docs/ngx_core_module.html#worker_rlimit_nofile |
| `worker_connections` | **512** | 클라이언트 연결만이 아니라 **프록시 업스트림 연결 포함 전체 수**. 실제 한도는 worker_rlimit_nofile 이하로 제한됨 | docs/ngx_core_module.html#worker_connections |
| `use epoll` | 미지정 = 자동 선택 | *"There is normally no need to specify it explicitly, because nginx will by default use the most efficient method."* — Linux 2.6+에서 epoll 자동 선택. **명시 불필요** | docs/ngx_core_module.html#use, docs/events.html |
| `multi_accept` | off | on 시 한 번에 모든 신규 커넥션 accept — 공식 권장 없음(기본 유지) | docs/ngx_core_module.html#multi_accept |
| `accept_mutex` | off (1.11.3부터) | *"There is no need to enable `accept_mutex` on systems that support the EPOLLEXCLUSIVE flag (1.11.3) or when using reuseport."* — 현대 커널+nginx 조합에서는 기본 off가 정상 | docs/ngx_core_module.html#accept_mutex |
| `worker_cpu_affinity auto` | 없음 | 1.9.10+ — 표준에서 미사용(기본 그대로) | docs/ngx_core_module.html#worker_cpu_affinity |

### 2.3 http core / proxy / upstream — 기본값 매트릭스

| 지시어 | 기본값 | 원문 요지 | 출처 |
|---|---|---|---|
| `sendfile` | off | sendfile() 시스템콜 사용 — 정적 서빙·프록시 응답 전송 효율 | docs/http/ngx_http_core_module.html#sendfile |
| `tcp_nopush` | off | FreeBSD TCP_NOPUSH/Linux TCP_CORK — **sendfile on일 때만 동작**, 공식 예시도 세트로 구성 | docs/http/ngx_http_core_module.html#tcp_nopush |
| `tcp_nodelay` | on | keep-alive·SSL·비버퍼 프록시에서 활성 — 기본 on 유지 | docs/http/ngx_http_core_module.html#tcp_nodelay |
| `keepalive_timeout` | **75s** | 클라이언트 측 keep-alive 유휴 유지 시간 | docs/http/ngx_http_core_module.html#keepalive_timeout |
| `keepalive_requests` | 1000 (1.19.10+) | 1.22.1 기준 1000 (소스 확정) | docs/http/ngx_http_core_module.html#keepalive_requests |
| `reset_timedout_connection` | off | on 시 타임아웃 커넥션을 RST(SO_LINGER 0)로 종료 — FIN_WAIT1 누적 방지 | docs/http/ngx_http_core_module.html#reset_timedout_connection |
| `client_body_buffer_size` | 8k\|16k | *"two memory pages"* — 플랫폼별 자동, 명시 불필요 | docs/http/ngx_http_core_module.html#client_body_buffer_size |
| `large_client_header_buffers` | 4 8k | 기본 유지 | docs/http/ngx_http_core_module.html#large_client_header_buffers |
| `listen ... backlog` | **511** | *"By default, backlog is set to … 511 on other platforms."* — 1.22.1 소스 `NGX_LISTEN_BACKLOG 511` 확정. somaxconn(4,096)과 정렬하려면 명시 필요 | docs/http/ngx_http_core_module.html#listen |
| `server_tokens` | on | on이면 Server 헤더·에러 페이지에 버전 노출 → off 표준 | docs/http/ngx_http_core_module.html#server_tokens |
| `proxy_buffering` | on | 응답을 버퍼링해 클라이언트 속도와 WAS 분리 — 기본 유지 | docs/http/ngx_http_proxy_module.html#proxy_buffering |
| `proxy_buffers` / `proxy_buffer_size` / `proxy_busy_buffers_size` | 8 4k\|8 8k / 4k\|8k / 8k\|16k | 메모리 페이지 단위 자동 산정 — *"By default, the buffer size is equal to one memory page"* — 명시 불필요 | docs/http/ngx_http_proxy_module.html |
| `proxy_max_temp_file_size` | 1024m | 대형 응답의 임시 파일 상한 — 기본 유지 | docs/http/ngx_http_proxy_module.html#proxy_max_temp_file_size |
| `proxy_connect/send/read_timeout` | 60s 각각 | connect는 *"cannot usually exceed 75 seconds"* | docs/http/ngx_http_proxy_module.html |
| upstream `keepalive_timeout` | 60s | 1.15.3+ (1.22.1 소스 60000ms 확정) | docs/http/ngx_http_upstream_module.html#keepalive_timeout |
| upstream `keepalive_requests` | 1000 | 1.15.3+ (1.22.1 소스 1000 확정) | docs/http/ngx_http_upstream_module.html#keepalive_requests |
| `server` max_fails / fail_timeout | 1 / 10s | **단일 server 그룹에서는 무시됨**(공식) — WAS 1대 구성에서 수동 페일오버 효과 없음 | docs/http/ngx_http_upstream_module.html#server |

### 2.4 gzip / ssl / open_file_cache — 기본값 매트릭스

| 지시어 | 기본값 | 원문 요지 | 출처 |
|---|---|---|---|
| `gzip` | off | text/css·JS·JSON 압축은 types 명시 필요(기본 text/html만) | docs/http/ngx_http_gzip_module.html |
| `gzip_min_length` / `gzip_comp_level` | 20 / 1 | 기본값은 압축 효율 관점 미흡 — 표준값은 가이드에서 산정 | 위와 동일 |
| `ssl_session_cache` | **none**(off가 아님) | none = "재사용 가능이라 알리되 캐싱 안 함". TLS 종단에서 shared 캐시 명시 필요 | docs/http/ngx_http_ssl_module.html#ssl_session_cache |
| `ssl_session_timeout` | 5m | 1.22.1 소스 300s 확정 | docs/http/ngx_http_ssl_module.html#ssl_session_timeout |
| `ssl_prefer_server_ciphers` | off | **1.22.1에서 이미 off**(소스 확정) — 버전 업그레이드와 무관하게 기본 off | docs/http/ngx_http_ssl_module.html#ssl_prefer_server_ciphers |
| `open_file_cache` | off | max/inactive(기본 60s) — 정적 서빙에서 fd 캐싱 | docs/http/ngx_http_core_module.html#open_file_cache |
| `open_file_cache_valid` / `min_uses` / `errors` | 60s / 1 / off | 캐시 재검증 주기·최소 사용 수·오류 캐싱 | 위와 동일 |

### 2.5 재적용 매트릭스 — reload(HUP) vs 재시작

근거 원문(control.html): *"The master process first checks the syntax validity, then tries to apply new configuration… If this succeeds, it starts new worker processes, and sends messages to old worker processes requesting them to shut down gracefully."*

| 항목 | reload(HUP) 반영 | 근거 |
|---|---|---|
| http/server/location 지시어 전부(타임아웃·버퍼·gzip·proxy 등) | **반영** | control.html "starting new worker processes with a new configuration" |
| `worker_processes` 수 변경 | **반영** (새 worker 수로 재구성) | 위와 동일 |
| `worker_rlimit_nofile` 변경 | **반영** — master 재기동 불필요 | ngx_core_module.html "without restarting the main process" |
| `listen` backlog 변경 | **반영(1.22.1 소스 확정)** — 기존 FD에 listen() 재호출, 주석 "change backlog via listen()". 단 **공식 문서에는 미명시** → 적용 후 `ss -ltn` Recv-Q로 확인 절차 필수 | 1.22.1 src/core/ngx_connection.c, ngx_cycle.c |
| 로그 파일 경로 변경 | **반영** (재오픈) | control.html "to open log files" |
| shared memory zone 크기 변경 | **가능하나 캐시 리셋**(세션 미이관). 동일 이름 zone 크기 충돌 시 reload 자체 실패 | 1.22.1 src/core/ngx_cycle.c (문서 미명시) |
| 실행 파일 교체(버전 업그레이드) | **재시작 필요** (USR2 온더플라이 업그레이드 절차는 control.html 공식 기술) | control.html "Upgrading Executable on the Fly" |

**결론: 표준 config 변경 전 항목은 reload로 무중단 반영 가능. 재시작은 버전 업그레이드뿐.**

---

## 3. 커널/OS·systemd

### 3.1 공식 systemd 유닛의 LimitNOFILE — 전 패키징 부재

| 패키지 소스 | LimitNOFILE | 출처 |
|---|---|---|
| nginx.org 공식 rpm | **없음** (rpm/SOURCES/nginx.service — Limit* 계열 미설정) | https://raw.githubusercontent.com/nginx/pkg-oss/master/rpm/SOURCES/nginx.service |
| nginx.org 공식 deb | **없음** (debian/debian/nginx.service) | https://raw.githubusercontent.com/nginx/pkg-oss/master/debian/debian/nginx.service |
| RHEL/CentOS Stream/Fedora | **없음** | https://gitlab.com/redhat/centos-stream/rpms/nginx/-/raw/c10s/nginx.service |
| Debian (Salsa) | **없음** | https://salsa.debian.org/nginx-team/nginx/-/raw/debian/latest/debian/nginx-common.nginx.service |
| Ubuntu (Launchpad) | **없음** (Debian 동일 단위 파일) | https://git.launchpad.net/ubuntu/+source/nginx/plain/debian/nginx-common.nginx.service |

- Caddy(공식 유닛에 LimitNOFILE=1048576 내장)와 달리 **nginx는 어느 공식 패키지도 fd 상한을 올려주지 않음** — systemd 기본(통상 1,024)으로 동작
- 해법: (a) systemd drop-in `LimitNOFILE`(daemon-reload + **재시작** 필요) 또는 (b) nginx.conf의 `worker_rlimit_nofile` 지시어(**reload(HUP)로 반영** — 공식 문서 "used for worker connections without restarting")
- 전사 표준: 무중단 적용이 가능한 (b) `worker_rlimit_nofile`을 표준으로 채택. drop-in은 재시작을 감수할 때의 대안

### 3.2 공식 튜닝 페이지 부재 확인

- nginx.org/en/docs/ 및 docs.nginx.com admin guide 모두 "performance tuning" 단독 페이지 없음(구 admin guide 튜닝 URL은 404 폐지). 성능 관련 공식 정보는 개별 지시어 레퍼런스 + 이벤트 처리 문서(events.html)로 편성
- → 표준값은 모듈 레퍼넌스의 기본값·설명 문구를 조합해 도출해야 함 (Caddy 리서치와 동일한 방법론. `harness/webserver-standard-guide.md`의 Apache 대비 접근과 구분)

### 3.3 전사 공통 커널값 정렬 (reports/final/web.md §1 기준)

nginx도 Web 계열이므로 Apache 정본과 동일 값 적용 — 신규 항목 없음:

| 파일 | 파라미터 | 값 | 비고 |
|---|---|---|---|
| 99-infra-common.conf (전사 공통) | fs.file-max | 2,097,152 | 시스템 전체 FD 상한 |
| | net.core.somaxconn | 4,096 | `min(somaxconn, listen backlog)`이 실제 accept 큐 |
| | net.ipv4.tcp_max_syn_backlog | 4,096 | somaxconn과 세트 |
| | net.ipv4.tcp_keepalive_time/intvl/probes | 300 / 30 / 5 | 죽은 연결 ~7분 정리 |
| 99-web-tuning.conf (Web 전용) | vm.swappiness | 1 | **병설 JVM GC 보호** — page cache 우선(MariaDB와 동일 논리) |
| | net.ipv4.tcp_fin_timeout | 15 | TIME_WAIT 단축 |
| | net.ipv4.tcp_tw_reuse | 1 | **loopback(WAS) 포트 재사용** — 병설 핵심 |
| | net.ipv4.ip_local_port_range | 32768~65535 **유지** | 확장(1024~) 금지 — WAS 8080/9080 포트 충돌 방지(web.md §8.2) |

### 3.4 병설(nginx + JVM WAS) 자원 예산

- **CPU**: `worker_processes auto` = vCPU 수(이 서버 16). nginx worker는 epoll 이벤트 루프 방식이라 유휴 CPU 점유가 작아, Apache의 `ServerLimit × 0.7` 같은 인위적 축소 대상이 아님. WAS 스레드(maxThreads 500 표준)와 CFS 스케줄링으로 병행. CPU 경합 징후(top의 java 독점) 시에만 worker 축소 검토
- **메모리**: nginx 프로세스·버퍼 합계는 수백 MB 수준(커넥션당 client/proxy 버퍼 8k~수백 KB). RAM 예산은 **WAS Heap·Metaspace·Native(was.md §2.2)가 지배** — nginx를 위해 별도 파티셔닝 불필요. 62 GB 서버 기준 여유 충분
- **FD**: worker당 상한 `worker_connections × 2` = 8,192(여유 계수 — worker_connections는 업스트림 포함 전체 연결 수이므로 실소요는 그 이하 + 파일 fd). rlimit 합 16 worker × 8,192 = 131,072개 ≪ fs.file-max 2,097,152. JVM 쪽 fd(HikariCP + 소켓)와 합산해도 여유

---

## 4. 결론 — 가이드 반영 사항

1. **버전**: 1.22.1은 지원 종료 브랜치(2023-04-11) — 미수정 CVE 19건(major 1건). 가이드에 버전 경고 STEP 포함, 상향 권장은 **stable 1.30.5**(연 1회 브랜치·백포트 중심 — 전사 표준 관점). 업그레이드 시 설정 호환 4건(§2.1) 사전 점검
2. **무중단 원칙 확립**: 표준 config 전 항목이 reload(HUP)로 반영 — `worker_rlimit_nofile`은 공식 문서 명시, `listen backlog`는 소스 확정(문서 미명시 → 적용 후 확인 절차 수반). 재시작은 버전 업그레이드뿐
3. **fd 상한**: 공식 유닛 전패키징 LimitNOFILE 미설정 → `worker_rlimit_nofile`(무중단)을 전사 표준으로 채택. 산정: `worker_connections × 2`(여유 계수 — worker_connections 자체가 업스트림 포함 전체 연결 수라 실소요는 그 이하, §2.2)
4. **worker 계열**: `worker_processes auto`(vCPU 수), `worker_connections 4,096`(기본 512 상향), `use epoll` 명시 불필요(자동 선택 — 공식), `multi_accept`/`accept_mutex` 기본값 유지
5. **Web→WAS 캐스케이드(엄격 부등호)**: upstream `keepalive_timeout 10s` < WAS `keepAliveTimeout 15s`, upstream `keepalive_requests 90` < WAS `maxKeepAliveRequests 100`, `proxy_read_timeout 60s` = Apache `timeout=60` 정렬, `proxy_connect_timeout 3s` = Apache `acquire=3000` 정렬(Fail-Fast). loopback이라 방화벽 30min 미경유(web.md §8.2 정렬)
6. **1.22.1 전제 3종 세트**: upstream keepalive는 `keepalive N` + `proxy_http_version 1.1` + `proxy_set_header Connection ""` 명시 없이는 동작하지 않음(§2.1)
7. **버퍼 계열 기본값 유지**: proxy_buffers·client_body_buffer_size 등은 공식 "메모리 페이지 단위 자동" — 명시 다이얼 금지(Caddy 리서치와 동일 원칙: 근거 없는 값은 설정하지 않는다)
8. **보안 기본**: `server_tokens off`(버전 노출 차단, Apache `ServerTokens Prod` 정렬), TLS 종단은 `ssl_protocols TLSv1.2 TLSv1.3` **명시 필수**(1.22.1 기본에 TLSv1/1.1 포함·TLSv1.3 누락 — §2.1)
9. **커널**: 신규 항목 없음 — web.md §1 전사 공통+Web 전용값 그대로 적용. 병설(WAS) 관점 `swappiness=1`(JVM GC 보호), `tcp_tw_reuse=1`(loopback), `ip_local_port_range 32768~65535 유지`(WAS 8080 충돌 방지)
