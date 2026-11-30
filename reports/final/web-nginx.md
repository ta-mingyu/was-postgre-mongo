# nginx 표준 설정 적용 가이드

> **적용 대상**: nginx 1.22.1 / 설정 파일: `/etc/nginx/nginx.conf` (+ `/etc/nginx/conf.d/{서비스명}.conf`)
> **적용 원칙**: 모든 설정 변경·커널 적용은 **무중단**으로 진행합니다(재시작 항목 없음 — IT ONE 요청 불필요). 버전 업그레이드는 재시작이 수반되므로 **각 서비스에서 자체 일정**으로 진행합니다(STEP 5).
> **전제**: nginx와 WAS(jar)가 동일 호스트에서 함께 운영되는 구성을 기준으로 합니다(부록 참조). WAS 단독 호스트 구성에도 동일 적용.

```mermaid
graph LR
    A[STEP 0<br/>사전 확인] --> B[STEP 1<br/>OS 커널 설정]
    B --> C[STEP 2<br/>nginx.conf 수정]
    C --> D[STEP 3<br/>검증 + 무중단 reload]
    D --> E[STEP 4<br/>적용 확인]
    E --> F[STEP 5<br/>버전 점검 자체 일정]
```

---

## STEP 0. 사전 확인

```bash
nginx -v                                     # 버전 확인 (1.22.1이면 STEP 5 필수)
nginx -V 2>&1 | tr ' ' '\n' | grep module    # 빌드 포함 모듈 확인
sudo systemctl status nginx                  # active 상태 확인
free -h && nproc                             # RAM / vCPU 확인 → STEP 2 매트릭스 행 선택
```

용도를 확인하고 아래 패턴 중 해당하는 것을 STEP 2에 적용합니다: **A. 역방향 프록시**(WAS 연결 — 기본) / **B. 정적 파일 서빙 병행** / **C. TLS 종단(HTTPS)**

---

## STEP 1. OS 커널 설정 (무중단 — 즉시 적용)

**파일**: `/etc/sysctl.d/99-infra-common.conf` (전사 공통 — WAS/DB/Apache 정본과 동일값. 이미 적용된 서버는 확인만)

```ini
fs.file-max = 2097152                # (효과) 시스템 전체 파일 핸들 상한
net.core.somaxconn = 4096            # (효과) 커널 accept 대기열 상한 — STEP 2의 listen backlog(4,096)와 정렬
net.ipv4.tcp_max_syn_backlog = 4096  # (효과) somaxconn과 세트 — SYN 단계 접속 누락 방지
net.ipv4.tcp_keepalive_time = 300    # (효과) 죽은 연결을 기본 2시간(7,200초)이 아닌 약 7분 30초(450초) 만에 정리
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 5
```

**파일**: `/etc/sysctl.d/99-web-tuning.conf` (Web 전용 — Apache 정본 `web.md` §1.2와 동일값)

```ini
vm.swappiness = 1                    # (효과) 병설 JVM(jar) 보호 — 메모리가 디스크로 밀려나 GC 지연 유발 방지(MariaDB 정본과 동일 논리)
net.ipv4.tcp_fin_timeout = 15        # (효과) TIME_WAIT 정리 단축
net.ipv4.tcp_tw_reuse = 1            # (효과) WAS(127.0.0.1) 방향 아웃바운드 포트 재사용 — loopback 포트 고갈 방지
# net.ipv4.ip_local_port_range 는 기본(32768~65535) 유지 — 확장 금지, WAS 포트(8080 등)와 충돌 방지(web.md §8.2)
```

적용 (재시작 불필요):

```bash
sudo sysctl --load /etc/sysctl.d/99-infra-common.conf
sudo sysctl --load /etc/sysctl.d/99-web-tuning.conf
```

> **systemd LimitNOFILE 불필요**: nginx 공식 패키지(nginx.org/RHEL/Debian/Ubuntu 전부)는 systemd 유닛에 fd 상한을 설정하지 않습니다. fd 상한은 STEP 2의 `worker_rlimit_nofile` 지시어로 올립니다 — 이 방식은 **reload만으로 반영**됩니다(공식 문서: "without restarting the main process"). systemd drop-in(재시작 필요)은 사용하지 않습니다.

---

## STEP 2. nginx.conf 수정

**공통 항목**(`/etc/nginx/nginx.conf`)과 **패턴 블록**(`/etc/nginx/conf.d/{서비스명}.conf`)으로 나누어 적용합니다.

### 공통 — worker / 커넥션 / 전송 / 보안 (모든 패턴)

```nginx
# ───────── worker / 커넥션 (nginx.conf 최상위) ─────────
worker_processes auto;
# (효과) vCPU 수만큼 worker 기동(이 서버 16). nginx worker는 epoll 이벤트 방식이라 유휴 부담이 작아
#        WAS(jar)와 동일 호스트여도 별도 감축 불필요 — Apache의 '전용 기준 × 0.7'에 해당하는 조정이 없음
worker_rlimit_nofile 8192;
# (효과) worker당 fd 상한 = worker_connections(4,096) × 2. worker_connections 자체가 업스트림 포함
#        전체 연결 수이므로 실소요는 그 이하 + 로그·정적 파일 fd 수준 — 여유 계수 2를 적용한 보수값.
#        미설정 시 systemd 기본(통상 1,024)에 걸려 동시 접속이 'too many open files'로 차단됨.
#        reload만으로 반영 — 공식 유닛에 LimitNOFILE이 없는 nginx의 표준 해법

events {
    worker_connections 4096;
    # (효과) worker당 동시 연결 512(기본) → 4,096. 프록시 업스트림 연결을 포함한 수치
    #        use epoll 은 명시 불필요 — Linux에서 가장 효율적인 메소드를 nginx가 자동 선택(공식 문서)
}

http {
    # ───────── 전송 ─────────
    sendfile on;
    tcp_nopush on;
    # (효과) 응답 전송을 커널 직행(sendfile) 경로로 전환. tcp_nopush는 sendfile on일 때만 동작(공식 문서).
    #        tcp_nodelay는 기본 on — 유지(명시 불필요)

    # ───────── 타임아웃 / 커넥션 정리 ─────────
    keepalive_timeout 3;
    # (효과) 클라이언트 keep-alive 유휴 유지 75s(기본) → 3s. Apache KeepAliveTimeout 3 전사 정렬
    reset_timedout_connection on;
    # (효과) 타임아웃 커넥션을 FIN 대기 없이 즉시 정리(RST) — FIN_WAIT 상태 누적 방지

    # ───────── 압축 ─────────
    gzip on;
    gzip_types text/css application/json application/javascript text/xml application/xml;
    # (효과) 응답 압축으로 전송량 감소 — 기본(text/html만)에서 CSS/JS/JSON/XML 확장.
    #        gzip_comp_level은 기본 1 유지(공식 권장값 없음 — CPU 민감 시에만 조정)

    # ───────── 보안 ─────────
    server_tokens off;
    # (효과) Server 응답 헤더·에러 페이지에서 버전 번호 제거 — Apache ServerTokens Prod 정렬

    # ───────── 로그 ─────────
    access_log /var/log/nginx/access.log main buffer=32k flush=1m;
    # (효과) 로그를 버퍼에 모아 쓰기(32KB 적립 또는 1분 주기) — 병설 WAS와의 디스크 I/O 경합 완화.
    #        기존 access_log 행이 있으면 그 행에 buffer=32k flush=1m 옵션만 추가.
    #        로그 롤링은 배포판 logrotate(/etc/logrotate.d/nginx) 사용 — 별도 설정 불필요

    include /etc/nginx/conf.d/*.conf;
}
```

**vCPU별 매트릭스**:


| vCPU           | worker\_processes(auto) | worker\_connections | 총 연결 한계(클라이언트+업스트림 합) | worker\_rlimit\_nofile |
| :--------------: | :-----------------------: | :-------------------: | :---------------------: | :----------------------: |
| 4              | 4                       | 4,096               | 16,384                | 8,192                  |
| 8              | 8                       | 4,096               | 32,768                | 8,192                  |
| **16 (기준 서버)** | **16**                  | **4,096**           | **65,536**            | **8,192**              |


> RAM은 산정 변수가 아닙니다 — nginx는 활성 요청 처리 중인 연결에만 버퍼(수십\~수백 KB/요청)를 할당하며 상시 메모리는 수백 MB 수준. WAS Heap·Metaspace는 `reports/final/was.md` §2.2 기준으로 별도 산정하며, nginx가 차지하는 몫은 무시 가능합니다(부록 참조).

### 공통 — L4/LB 뒤에서 운영하는 경우에만

```nginx
    set_real_ip_from  {LB 대역(CIDR)};
    real_ip_header    X-Forwarded-For;
    # (효과) 실제 클라이언트 IP 인식 — 미설정 시 WAS/로그에 LB IP가 클라이언트로 기록됨
```

### 패턴 A. 역방향 프록시 (WAS 연결) — 기본

**파일**: `/etc/nginx/conf.d/was-proxy.conf`

```nginx
upstream was_backend {
    server 127.0.0.1:8080;          # WAS(jar) 실제 주소:포트로 변경
    keepalive 32;
    # (효과) worker당 WAS 연결 32개를 유휴 캐시해 재사용 — 매 요청마다 TCP 재수립하는 오버헤드 제거.
    #        1.22.1은 기본 비활성(1.29.7부터 기본값 존재) — 반드시 명시
    keepalive_timeout 10s;
    # (효과) 캐시된 WAS 연결의 유휴 유지를 60s(기본) → 10s로 단축.
    #        WAS keepAliveTimeout(15s)보다 짧게 — nginx가 먼저 연결을 정리해야
    #        'WAS가 방금 끊은 연결을 재사용'하는 레이스(간헐적 502)가 발생하지 않음 (10s < 15s 엄격)
    keepalive_requests 90;
    # (효과) 연결당 최대 요청 수 1000(기본) → 90. WAS maxKeepAliveRequests(100)보다 작게 — 같은 레이스 방지
}

server {
    listen 80 backlog=4096;
    # (효과) accept 대기열 511(기본) → 4,096. 커널 somaxconn(4,096)과 정렬 — 둘 중 작은 값이 실제 큐
    server_name {도메인};

    location / {
        proxy_pass http://was_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        # (효과) 위 2줄은 upstream keepalive의 필수 세트(공식 문서 예시) — 1.22.1은 기본이
        #        HTTP/1.0 + 'Connection: close'라 이를 덮어쓰지 않으면 연결 재사용이 아예 동작하지 않음
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        # (효과) WAS에 실제 클라이언트 IP·스킴 전달 — 미설정 시 WAS 로그에 127.0.0.1만 남아 추적 불가

        proxy_connect_timeout 3s;
        # (효과) WAS 연결 수립 실패를 3초에 Fail-Fast(기본 60s) — Apache acquire=3000 정렬.
        #        WAS 1대 구성에서는 페일오버 대상이 없으므로 이 값이 장애 인지 속도를 결정
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        # (효과) WAS 응답 대기 60s(기본 유지) — Apache timeout=60 정렬(WAS connectionTimeout 20s + 여유)

        # client_max_body_size 20m;   # 파일 업로드 필요 시 주석 해제 후 크기 지정(기본 1m 초과 요청은 413 반환)
    }
}
```

**Web→WAS 타임아웃 캐스케이드** (엄격 부등호 — Apache/Caddy 정본과 동일 체계):


| nginx                            | WAS(Tomcat 표준값)            | 관계                                   |
| :-------------------------------- | :-------------------------- | :------------------------------------ |
| upstream `keepalive_timeout 10s` | `keepAliveTimeout 15s`     | **10s &lt; 15s** — 프록시 연결 재사용 레이스 방지 |
| upstream `keepalive_requests 90` | `maxKeepAliveRequests 100` | **90 &lt; 100** — 동일 레이스 방지          |
| `proxy_connect_timeout 3s`       | `connectionTimeout 20s`    | 연결 수립 실패 조기 차단(Fail-Fast)            |
| `proxy_read_timeout 60s`         | —                          | Apache `timeout=60` 정렬               |


> 동일 호스트 loopback 연결은 사내 방화벽을 경유하지 않으므로 방화벽 30min 상한과 무관합니다(`web.md` §8.2와 동일 판정).

### 패턴 B. 정적 파일 서빙 병행

```nginx
    location /static/ {
        root /var/www/html;          # 서비스 정적 디렉터리로 변경
        open_file_cache max=1000 inactive=20s;
        open_file_cache_valid 30s;
        open_file_cache_min_uses 2;
        open_file_cache_errors on;
        # (효과) 파일 메타데이터·fd 캐싱 — 매 요청별 open/stat 시스템콜 제거.
        #        20초 내 2회 미접근 파일은 캐시에서 제거되어 변경 파일 즉시 반영
    }
```

### 패턴 C. TLS 종단 (HTTPS)

```nginx
server {
    listen 443 ssl http2 backlog=4096;
    # (주의) http2 를 listen에 지정하는 방식은 1.25.1+에서 deprecated — 버전 상향 시 'http2 on;' 지시어로 변경(STEP 5)
    server_name {도메인};
    ssl_certificate     /etc/nginx/ssl/{인증서}.pem;
    ssl_certificate_key /etc/nginx/ssl/{키}.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    # (효과) 프로토콜 고정 — 1.22.1 기본값은 TLSv1/1.1 포함 + TLSv1.3 누락이므로 반드시 명시
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 5m;
    # (효과) TLS 세션 재사용 캐시(기본 none = 캐싱 안 함) — 재핸드셰이크 제거로 CPU 절감, worker 간 공유.
    #        10MB ≈ 세션 4만 개. 크기 변경은 reload 시 캐시가 리셋되므로 초기에 여유 있게 설정

    location / { ... }               # 패턴 A의 location 블록과 동일
}
```

### 패턴 공통 — 버퍼는 기본값 유지

`client_body_buffer_size`·`proxy_buffers`·`proxy_buffer_size` 등 버퍼 계열은 nginx가 메모리 페이지 크기 기준으로 자동 산정합니다(공식 문서). 근거 없는 상향은 메모리만 소모하므로 **명시하지 않는 것이 표준**입니다.

---

## STEP 3. 검증 + 무중단 적용

```bash
sudo nginx -t
# (효과) 적용 전 문법·구성 오류 검증 — 실패하면 적용하지 말 것

sudo systemctl reload nginx
# (효과) 무중단 반영 — 본 가이드의 전 항목(타임아웃·keepalive·gzip·worker_rlimit_nofile 등)이 reload로 적용됨.
#        listen backlog 변경도 reload로 반영되나(1.22.1 소스 확인) 공식 문서에 명시가 없어 STEP 4에서 확인 필수
```

---

## STEP 4. 적용 후 확인

```bash
ps -ef | grep 'nginx: worker' | grep -v grep | wc -l   # worker 수 = nproc(기준 서버 16) 확인
grep 'open files' /proc/$(pgrep -f 'nginx: worker' | head -1)/limits
# → Max open files 8192 확인 (worker_rlimit_nofile 반영)
ss -ltn | grep -E ':80 |:443 '                          # Send-Q 열 = 4096 확인 (backlog 반영)
curl -sI http://localhost/ | grep -i '^server'          # 'Server: nginx' — 버전 숫자 없으면 server_tokens off 반영
sudo nginx -T 2>/dev/null | grep -E 'keepalive|proxy_(read|connect)_timeout'
# → upstream keepalive_timeout 10s / keepalive_requests 90 / proxy_read_timeout 60s 반영 확인
sudo journalctl -u nginx -n 20 --no-pager               # 에러 메시지 없는지 확인
```


| 확인 항목                                  | 정상 기준                |
| :-------------------------------------- | :-------------------- |
| worker 프로세스 수                          | nproc와 일치 (기준 서버 16) |
| worker `Max open files`                | 8,192                |
| `ss -ltn` Send-Q (:80/:443)            | 4,096                |
| `Server` 응답 헤더                         | 버전 번호 미표기            |
| upstream keepalive\_timeout / requests | 10s / 90             |
| 서비스 응답                                 | `curl -I` 200/301    |


---

## STEP 5. 버전 점검 (시간이 될 때 자체 진행)

**1.22.1은 공식 지원이 종료된 브랜치입니다.** 1.22 브랜치의 마지막 릴리스(2022-10-19) 이후 패치가 전무하며, 2023-04-11(1.24.0 출시)부터 지원 대상에서 제외되었습니다. 이후 공개된 취약점 **19건이 미수정 상태로 노출**되어 있습니다(2026-09 기준, nginx 공식 보안 권고 페이지).

- 기본 빌드·흔한 설정 도달 10건(내에 심각도 major 1건 포함 — CVE-2026-42533 map+regex 버퍼 오버플로, 그 외 rewrite/SSI/charset/SSL 세션 재사용 등) + 비기본 모듈(mp4/dav/slice/mail) 조건부 8건 + HTTPS upstream(`proxy_pass https://`) 조건부 1건
- 공식 지원 대상은 현행 mainline(1.31.x)과 stable(1.30.x)뿐 — 권장 상향: **stable 1.30.5** (연 1회 브랜치, 보안 백포트 중심)

본 항목은 긴급 차단 사항은 아니므로 **각 서비스에서 자체 일정으로 진행**하세요. 패키지 교체·서비스 재시작이 수반됩니다.

```bash
sudo cp -r /etc/nginx /etc/nginx.bak.$(date +%Y%m%d)    # 설정 백업
# 배포판/리포지토리 패키지 명령으로 1.30.5 상향 후:
sudo nginx -t && sudo systemctl restart nginx           # 재시작 수반 — 점검 시간대에 진행
nginx -v                                                 # 1.30.5 확인
```

**버전 상향 시 설정 호환 4건** (본 가이드 설정은 명시값이라 모두 무해 — 아래는 참고):


| 항목                   | 1.22.1             | 1.30.x                           | 조치                                   |
| :-------------------- | :------------------ | :-------------------------------- | :------------------------------------ |
| `proxy_http_version` | 기본 1.0             | 기본 1.1 (1.29.7\~)                | 명시 유지(무해)                            |
| upstream `keepalive` | 기본 비활성             | 기본 32 활성 (1.29.7\~)              | 명시 유지(무해)                            |
| `ssl_protocols` 기본   | TLSv1/1.1/1.2      | TLSv1.2/1.3                      | 명시 유지 권장                             |
| http2 활성             | `listen ... http2` | `http2 on;` 지시어(파라미터 deprecated) | `listen`에서 http2 제거 후 `http2 on;` 변경 |


---

## 부록. Web + WAS 동일 호스트 병설 원칙

nginx는 WAS(jar)와 같은 서버에서 운영할 때 다른 Web 서버보다 제약이 적습니다 — 이벤트 방식 worker라 자원 점유가 작고, 스레드 풀 개념 자체가 없습니다.


| 자원  | 원칙                                                                                                                                                      |
| :--- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CPU | `worker_processes auto` 유지. nginx worker는 유휴 시 CPU를 거의 쓰지 않아 WAS 스레드와 병행 가능. `top`에서 java가 CPU를 독점하는 징후가 있을 때만 worker 수 축소 또는 코어 분리(cpuset) 검토          |
| 메모리 | RAM 예산은 **WAS Heap·Metaspace·Native(`was.md` §2.2)가 지배**. nginx 프로세스·버퍼 합계는 수백 MB 수준으로 별도 파티셔닝 불필요. 버퍼 계열 기본값 유지                                        |
| fd  | `fs.file-max`(2,097,152)를 WAS와 공유 — nginx 최대 16 worker × 8,192 = 131,072개 + WAS(커넥션 풀·스레드 소켓) 합산해도 여유. WAS 쪽 fd는 `was.md` 기준 systemd LimitNOFILE로 별도 관리 |
| 포트  | `ip_local_port_range` 기본(32768~~65535) 유지 — 확장(1024~~) 시 WAS 8080/9080과 충돌 위험(`web.md` §8.2 정렬)                                                         |
| I/O | access\_log 버퍼링(buffer/flush) + logrotate로 WAS와의 디스크 경합 완화                                                                                              |


**모니터링 최소 항목** (worker\_connections 상향 판단 근거):


| 항목           | 조회                                 | 조치 기준                                                           |
| :------------ | :---------------------------------- | :--------------------------------------------------------------- |
| 동시 연결        | `ss -tan | grep -c ESTAB`          | 총 연결 한계(workers × 4,096)의 70% 초과 지속 시 worker\_connections 상향 검토 |
| accept 대기열   | `ss -ltn` Recv-Q                   | 0 아닌 값 지속 시 backlog/somaxconn 점검                                |
| TIME\_WAIT   | `ss -tan | grep TIME-WAIT | wc -l` | &gt; 10,000 시 tcp\_tw\_reuse·keepalive 점검                       |
| worker fd 사용 | `/proc/{worker pid}/fd` 개수         | open files(8,192)의 70% 초과 시 worker\_rlimit\_nofile 상향 검토        |


