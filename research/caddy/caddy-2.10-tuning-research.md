# Caddy 2.10.2 튜닝 리서치 — 버전 시효성 · 서버 config · OS/systemd

> 리서치 일자: 2026-09-17
> 목적: Caddy 2.10.2 사용 서비스의 (1) 서버 튜닝 필요 여부 파악, (2) 패턴별(역방향 프록시/정적/TLS 종단) config 설정 기준 도출 — TA 지시: 패턴별 최소 필수 튜닝 중심, 과도한 파라미터 다이얼 지양
> 출처 정책: Caddy 공식 문서(caddyserver.com/docs)·공식 저장소(github.com/caddyserver — 본체/dist/docker)·GitHub Security Advisories·kernel.org·systemd 공식 문서만 인용. Caddy 포럼·일반 블로그·Stack Overflow 인용 금지(프로젝트 규칙 8)

---

## 1. 버전 검증·보안 지원 상태

### 1.1 버전 검증 (config 트랙 확정분)

| 항목 | 내용 | 출처 |
|---|---|---|
| v2.10.2 존재 | 존재. 2025-08-23 릴리즈. "a hotfix release to fix a couple critical issues from v2.10.1" — 수정 3건: http logger 순서(#7198), acme_dns regression(#7199), Caddyfile block import(#7189) | github.com/caddyserver/caddy/releases/tag/v2.10.2 |
| 2.10.0 (2025-04-18) | ECH 지원, post-quantum 키 교환 x25519mlkem768 기본, 와일드카드 인증서 기본 사용, reverse_proxy Via 헤더, **cmd: automatically set GOMEMLIMIT(#6809)** | releases/tag/v2.10.0 |
| 2.10.1 (2025-08-22) | Go v1.25.0+ 요구, quic-go v0.54.0, keepalive_interval accepted socket 전달(#7151). **trusted_proxies 기본 동작 변경 없음** | releases/tag/v2.10.1 |
| 2.10 시리즈 breaking | Go 지원 정책 변경, libdns 1.0 beta(모듈 개발자 영향), 와일드카드 인증서 우선(운영 동작 변경). timeouts/trusted_proxies 기본값 변경은 2.10 전체에 없음 | 위 3개 릴리즈 노트 |
| 최신 2.x (2026-09-17 기준) | **v2.11.4 (2026-06-03)**. 2.10.2 이후 안정 릴리즈 4개(2.11.1~2.11.4) | github.com/caddyserver/caddy/releases |
| 보안 격차 | 2.11.1: CVE 6건(CVE-2026-27585~27590 — file matcher glob 우회, TLS client auth fail-open, Path/Host matcher 우회 계열, fastcgi, admin no-cors). 2.11.2~2.11.4: GHSA 다수(forward_auth identity injection, admin 원격 인증 우회, path matcher 백슬래시 등). **2.10.2가 2.10 시리즈 마지막 릴리즈라 백포트 없음** | 각 태그 릴리즈 노트 |
| 2.11 신규(2.10.2에 없음) | keepalive_idle/keepalive_count(#7298), trusted_proxies_unix, 0rtt off, observe_catchall_hosts, renewal_window_ratio, SIGUSR1 reload, tls_resolvers | releases/tag/v2.11.1 |

### 1.2 보안 지원 상태 (OS/systemd 트랙 확정분)

**핵심 소견: 2.10.2는 공식 보안 지원 대상 외 버전이다.**

- Caddy 공식 보안 정책(.github/SECURITY.md): 지원 버전은 **"2.latest" 단독**. 2.10.2는 지원 종료
- GitHub Security Advisories 공식 등록 건 중 **v2.10.2에 영향하는 것** (전부 수정 버전 v2.11.x 이미 출시):
  - GHSA-hffm-g8v7-wrv7 (**high**) — mTLS 클라이언트 인증이 CA 인증서 파일 누락/불량 시 조용히 fail-open. 영향 버전이 v2.10.2와 정확히 일치
  - GHSA-m675-2p33-xv9g (**high**, >= 2.7.0 <= 2.10.2)
  - GHSA-7r4p-vjf4-gxv4 (**high**, >= 2.10.0 < v2.11.2), GHSA-5r3v-vc8m-m96g (**high**, < v2.11.0), GHSA-wwhq-w58m-w29c (**high**, <= v2.11.2)
  - GHSA-g7pc-pc7g-h8jh (medium) — MatchPath %xx 브랜치 대소문자 정규화 누락, 경로 기반 라우팅/인증 바이패스. 영향 v2.10.2
  - GHSA-x76f-jf84-rqj8 (medium) — MatchHost 대형 리스트(>100) 대소문자 구분 전환. 영향 v2.10.2
  - GHSA-4xrr-hq4w-6vf4 / GHSA-m2w3-8f23-hxxf / GHSA-vcc4-2c75-vc9v / GHSA-gx7w-56w6-g48x / GHSA-x5w9-xh9r-mvfc (medium, v2.10.2 영향 포함)
- v2.10.2 release notes 자체는 hotfix 3건(Caddyfile block import, logger/TLS provisioning 순서, acme_dns regression)으로 무해
- 보고 채널: GitHub Security Advisories(비공개 보고)

---

## 2. 서버 config 튜닝 — 공식 문서 기준 매트릭스

**중요 전제**: caddyserver.com/docs는 항상 최신 버전(현재 2.11.4) 기준이다. 문서 옵션 중 일부는 2.10.2에 존재하지 않는다(아래 "2.11 추가" 구분 — v2.10.2 소스 `caddyconfig/httpcaddyfile/serveroptions.go`로 실재 여부 검증).

### 2.1 Global options — servers 블록

v2.10.2 소스가 파싱하는 전체 옵션(14종): `name`, `listener_wrappers`, `timeouts{read_body, read_header, write, idle}`, `keepalive_interval`, `max_header_size`, `enable_full_duplex`, `log_credentials`, `protocols`, `strict_sni_host`, `trusted_proxies`, `trusted_proxies_strict`, `client_ip_headers`, `metrics{per_host}`, `trace` (출처: serveroptions.go v2.10.2)

| 옵션 | 기본값 | 공식 권장/설명 (원문 요지) | 출처 |
|---|---|---|---|
| `timeouts.read_body` | 무제한 ("Defaults to no timeout.") | 짧은 양수 값은 slowloris 완화 가능하나 정상 느린 클라이언트 영향 가능 | docs/caddyfile/options |
| `timeouts.read_header` | **소스 기준 60s**(`defaultReadHeaderTimeout = time.Minute`, slowloris 대응) — **공식 문서는 "no timeout"으로 기술(문서·소스 불일치)** | 헤더는 통상 작으므로 길게 필요 없음(코드 주석) | 소스 app.go v2.10.2 / docs |
| `timeouts.write` | 무제한 | 대용량 파일 서비스 시 작은 값은 정상 느린 클라이언트 부정 영향 | docs |
| `timeouts.idle` | 300s (5min, `defaultIdleTimeout`) | "to help avoid resource exhaustion" — 리소스 고갈 방지 목적 기본값 | 소스 app.go / docs |
| `keepalive_interval` | 15s (필드 주석 "The default is 15s.") | TCP keepalive 패킷 주기 | docs / 소스 server.go |
| `keepalive_idle` / `keepalive_count` | **2.10.2에 옵션 없음**(2.11.0 추가 #7298) | — | releases/tag/v2.11.1 |
| `max_header_size` | **1MB**(문서 "the limit is 1MB", 초과 시 HTTP 431. 소스는 Go stdlib 기본 1MB 위임) | go-humanize 형식 지원(`10MB` 등) | docs / 소스 server.go |
| `max_header_names` | **존재하지 않음**(2.10.2 소스·문서 모두 없음) | — | 소스 server.go |
| `protocols` | `h1 h2 h3`(소스 명시) | "We recommend against enabling H2C unless it is absolutely necessary" | 소스 app.go / docs |
| `strict_sni_host` | TLS client auth 구성 시 자동 on. Host/SNI 불일치 → 421 | "a safe default". `insecure_off`은 domain fronting 필요한 특수 프록시만 | docs / 소스 |
| `enforce_origin` | **admin 블록 하위 옵션**(servers 아님). CORS 헤더 존재 시 암묵 적용 | "Only use this if you're running Caddy on your development machine" | docs |
| `trusted_proxies` | **기본 신뢰 없음**("By default, no proxies are trusted.") 표준 배포 모듈은 `static`뿐, `private_ranges` shortcut 지원. 2.10 시리즈에서 이 기본 동작 변경 없음 | 신뢰 프록시 범위 명시 필요 | docs / 릴리즈 노트 |
| `trusted_proxies_strict` | 기본 비활성("disabled for backwards compatibility") | HAProxy/CloudFlare/AWS ALB/CloudFront 뒤에서는 활성 권장 — "the left-most IP address may be spoofed by the client" | docs / 소스 |
| `client_ip_headers` | 기본 `X-Forwarded-For`만 고려 | — | 소스 app.go |
| `listener_wrappers` | 기본값 없음(선언 순서 적용) | proxy_protocol: timeout 기본 5s, fallback ignore. tls 래퍼보다 앞에 위치 | docs |
| `enable_full_duplex` | 기본 off | "EXPERIMENTAL feature"(소스 TODO) | 소스 server.go |
| 글로벌 `admin` | `localhost:2019`(`CADDY_ADMIN` env) | `off` 시 재시작 없이는 config 변경 불가. 공개 노출 금지 | docs/options, docs/api |
| 글로벌 `metrics` | HTTP 서버 metrics 기본 off | admin API에는 기본 `/metrics` 존재 | docs/metrics |

### 2.2 reverse_proxy

| 옵션/설정 | 기본값 | 공식 권장/설명 | 출처 |
|---|---|---|---|
| 업스트림 프로토콜 | 평문 HTTP("By default, connections are made to the upstream over plaintext HTTP.") `https://`/`h2c://`는 shorthand | docs |
| `dial_timeout` | 3s(소스 명시) | — | docs / 소스 httptransport.go |
| `versions` | `1.1`, `2` | 업스트림 HTTP/3는 단독 지정 | 소스 |
| TLS 검증 | 기본 on(`InsecureSkipVerify` false), renegotiation `never` | — | 소스 |
| `lb_policy` | **`random`**(소스: SelectionPolicy nil → RandomSelection{}) | 문서 "Default: random" (round_robin 아님) | 소스 reverseproxy.go |
| `lb_retries` / `lb_try_duration` | 각각 0(재시도 비활성 — "By default, retries are disabled (zero)") | 재시도 활성 시 기본적으로 GET만 재시도 | 소스 |
| `lb_try_interval` | 250ms(try_duration 활성 시) | — | 소스 |
| 활성 헬스체크 | **기본 off**(`health_uri`/`health_port` 필요). 활성 시 interval 30s, timeout 5s, passes 1, fails 1, status 200. 동적 upstream에는 미실행 | docs |
| 수동 헬스체크 | 기본 off. `max_fails` 기본 1 | — | docs / 소스 |
| `flush_interval` | 기본 무주기 플러시(버퍼링). `-1`=버퍼링 완전 해제(low-latency), 양수=주기 플러시. `text/event-stream`·Content-Length 미상은 자동 즉시 flush | docs / 소스 |
| `keepalive` (업스트림 풀 유지) | **2m**(`IdleConnTimeout: 2*time.Minute`) | 공식 경고: "Requests to HTTP/1.1 upstreams may fail due to 'connection reset by peer' errors if the keepalive duration exceeds the upstream server's keepalive timeout." | docs / 소스 httptransport.go |
| `keepalive_interval`(transport) | 30s(`ProbeInterval`) | — | 소스 |
| `keepalive_idle_conns` | 무제한(0) | — | 소스 |
| `keepalive_idle_conns_per_host` | **32**(소스 주석 "seems about optimal, see #2805" — 유일한 근거) | — | 소스 |
| `max_conns_per_host` | 0(무제한) | — | 소스 |
| `read_buffer`/`write_buffer` | 4KiB 각각(Go 기본) | — | 소스 |
| `max_response_header_size` | 10MiB | — | 소스 |
| `compression` | true(upstream로 Accept-Encoding 전송) | `compression off`로 비활성 | docs / 소스 |
| `X-Forwarded-*` 헤더 | X-Forwarded-For/Proto/Host 자동 설정. 수신값은 기본 무시("to prevent spoofing") — 신뢰된 프록시(trusted_proxies 매칭)일 때만 기존값 보존·체인 | trusted_proxies와 직접 연관 | 소스 reverseproxy.go / docs |
| `Via` 헤더 | 2.10.0부터 설정 | — | releases/tag/v2.10.0 |
| `headers_up`/`headers_down` | 기본 설정 없음(X-Forwarded-* 3종·Via 제외 무수정 전달, Host 포함) | — | docs |

### 2.3 운영·보안

| 항목 | 기본값/동작 | 공식 권장 | 출처 |
|---|---|---|---|
| admin endpoint | `localhost:2019` | 공개 노출 금지("anyone could control the server"). `admin off`는 재시작 전제 config 변경 | docs/api |
| 무중단 설정 변경 | `POST /load` — "zero downtime", 실패 시 "the old config is rolled back into place without downtime" | "Do not stop the server to change configuration while running in production!" | docs/api, docs/command-line |
| automatic HTTPS | host/IP 인지 시 자동: 발급·갱신 + HTTP→HTTPS 리다이렉트(80). "never overrides explicit configuration, it only augments it". 비활성 `auto_https off`, 리다이렉트만 `disable_redirects` | docs/automatic-https |
| 내부망 TLS | 공개 도메인 아니면 로컬 CA 자체 서명(data dir `pki/authorities/local`). 클라이언트 root 인증서 설치 필요. 공개 발급 조건: 80/443 외부 개방(HTTP challenge 80, TLS-ALPN 443), DNS challenge는 개방 불요 | `tls internal` | docs/automatic-https |
| on_demand TLS | 첫 핸드셰이크 시 동적 발급 | **"must be both enabled and restricted to prevent abuse"** — `ask` 엔드포인트 또는 permission module 필수 | docs/automatic-https |
| reload | `caddy reload` = admin API POST /load와 동등. **"the admin endpoint must not be disabled"** | 설정 변경의 "correct, semantic way" | docs/command-line |
| 시그널 | SIGINT(2회 강제)/SIGTERM graceful, SIGQUIT 즉시. **SIGUSR2/SIGHUP 무시. SIGUSR1 reload는 2.11.0 추가** | graceful 종료 시 신규 연결 거부·기존 drain | docs/command-line, releases/tag/v2.11.1 |
| adapt/validate | `caddy adapt`는 JSON 변환만 — "validation is a stronger error check than adaptation" | 배포 전 `caddy validate` 병행 | docs/command-line |
| systemd | 공식 `caddy.service`(Caddyfile) / `caddy-api.service`(--resume, API 전용). "Use the reload command instead" | 비권한 사용자(`caddy`) 실행 | docs/running |
| access log | **기본 비활성**. 활성 시 output 기본 stderr, 민감 헤더(Cookie/Authorization 등) 기본 `REDACTED`. 파일 롤링 기본: 100MiB, 10개, 2160h(90일), gzip | `log` 지시어 | docs/caddyfile/directives/log |
| metrics | HTTP 서버 metrics 기본 off. admin `localhost:2019/metrics`는 기본 존재. `caddy_http_*`, `caddy_reverse_proxy_upstreams_healthy`(0/1) | `metrics` 핸들러 | docs/metrics |
| pprof | `localhost:2019/debug/pprof/` 기본 제공. "Profiles are lightweight and can be collected in production" | goroutine/heap 증가 추적 = leak 점검 | docs/profiling |

### 2.4 성능 관련 공식 언급

| 항목 | 내용 | 출처 |
|---|---|---|
| 전용 성능 튜닝 페이지 | **없음.** 문서 인덱스 전수 확인 결과 performance/tuning/benchmark 페이지 부재. pprof·metrics가 실질 전부 | caddyserver.com/docs |
| GOMEMLIMIT | **2.10.0부터 자동 설정** — setResourceLimits(): cgroup 메모리 한도, 없으면 시스템 총량(#6809) | cmd/main.go v2.10.2, releases/tag/v2.10.0 |
| GOMAXPROCS | 자동 설정 — automaxprocs로 컨테이너 CPU 쿼터 매칭 | cmd/main.go |
| GOGC | 공식 문서·소스에 언급 없음 | — |
| 커넥션당 fd/고루틴 | 정량 공식 없음 — pprof 계측만 공식 | docs/profiling |
| 동시접속·스레드 풀 상한 | **설정 공간에 존재하지 않음**(servers 전체 옵션에 상한 개념 없음). 이벤트 기반 Go 런타임이 스케줄링 — Apache MaxRequestWorkers 유사 옵션 부재 | 소스 serveroptions.go |

### 2.5 기본값 그대로 운영 시 고려 포인트 (공식 근거만)

1. **trusted_proxies 미설정 시 클라이언트 IP 왜곡** — LB 뒤에서 X-Forwarded-For 수신값이 무시되고 직접 연결 주소로 대체. 실 클라이언트 IP 필요 시 `trusted_proxies static <LB CIDR>` + (ALB/CloudFront/HAProxy/CloudFlare) `trusted_proxies_strict` 활성이 공식 권장
2. **read_body/write 무제한 타임아웃** — 기본 방어는 read_header 60s(소스 기준)와 idle 300s뿐
3. **헬스체크 전무 기본** — 업스트림 장애 시 즉시 사용자 오류 노출
4. **재시도 비활성** — lb_retries/lb_try_duration 기본 0
5. **keepalive_idle_conns 무제한(전체), per-host 32** — 다수 업스트림·고트래픽에서 fd 사용 관찰 필요(공식 수치 근거 없음)
6. **admin endpoint 끄면 reload 불가** — `admin off`는 재시작 전제. localhost:2019 유지가 표준
7. **access log 기본 off** — 표준화·감사 관점에서 `log` 활성이 전제 필요
8. **내부망 host 자동 로컬 CA 발급** — 사내 클라이언트 root 인증서 배포 없으면 인증서 오류. root CA 배포 절차 또는 `http://` 명시 필요
9. **on_demand TLS 제한 장치 필수** — "must be both enabled and restricted to prevent abuse"
10. **lb_policy 기본 random** — round_robin 순환 분산을 기대한 설계와 다를 수 있음
11. **h2c 비권장** — "We recommend against enabling H2C unless it is absolutely necessary"
12. **GOMEMLIMIT/GOMAXPROCS 자동 설정** — Go 환경변수 수동 표준값 불필요
13. **보안 패치 수명 종료** — 2.10.2는 2.10 시리즈 마지막이며 2.11.1~2.11.4의 CVE 6건+GHSA 다수 미적용. 2.11.4 상향 검토가 공식 근거상 타당

### 2.6 미확인 목록 (추측 배제)

| 항목 | 상태 |
|---|---|
| `read_header` 기본값 문서·소스 불일치 | 소스는 60s, 문서는 "no timeout". 공식 확정 자료 없음 — **표준값은 소스 기준(60s) 채택, 불일치는 본 로그에 기록** |
| `keepalive_interval` 15s의 코드상 할당 위치 | 문서+필드 주석 근거(명시적 할당 코드는 미확인) |
| 2.10.2에서 TCP keepalive idle/count 실제값 | 옵션 자체가 2.11 추가 — 2.10.2는 제어 불가, OS 기본값은 Caddy 문서 범위 밖 |
| 커넥션당 fd/고루틴 수치 | 공식 정량 문서 없음 — pprof 계측만 |
| 동시 접속·메모리 상한 표준값 | 공식 권장 자체가 존재하지 않음(옵션 부재) |
| fd limit 공식 권장치(systemd 문서) | 공식 systemd 문서에 LimitNOFILE 가이드 없음(유닛 파일 본문에 1048576 포함 — OS/systemd 트랙 §3 확인) |
| 2.10.2의 2.11 패치 백포트 여부 | 2.10.2가 시리즈 마지막이므로 "백포트 없음"이 사실이나 공식 EOL 공표문은 미확인 |

### 2.7 OS/systemd 트랙에서 확보한 config 관련 공식 기본값

- 서버 측 `timeouts`: read_body / read_header / write 기본 **무제한**, `idle` 기본 **5m** — "Defaults to 5 minutes to help avoid resource exhaustion"(공식 문서 명시 사유)
- TCP keepalive: Caddy는 **소켓 레벨에서 우선 설정** — `servers > keepalive_idle`(기본 15s), `keepalive_interval`(기본 15s), `keepalive_count`(기본 9). Go `net.KeepAliveConfig`로 accept된 커넥션에 per-socket 적용(v2.10.2 소스 listen.go 확인) → 커널 전역 tcp_keepalive_*보다 우선 동작
- 역방향 프록시 업스트림: `keepalive` 기본 **2m** — 공식 경고: "Requests to HTTP/1.1 upstreams may fail due to 'connection reset by peer' errors if the keepalive duration exceeds the upstream server's keepalive timeout." → **프로젝트 타임아웃 캐스케이드 표준과 직접 연결되는 유일한 공식 경고**
- 업스트림 커넥션 풀: `keepalive_idle_conns_per_host` 기본 32, `keepalive_idle_conns` 무제한, `max_conns_per_host` 무제한, `dial_timeout` 기본 3s

---

## 3. OS/커널/systemd — 공식 문서 기준

### 3.1 핵심 결론

1. **공식 systemd 유닛이 OS 레벨 요건을 자체 완결하고 있다** — LimitNOFILE=1048576, AmbientCapabilities(CAP_NET_ADMIN + CAP_NET_BIND_SERVICE), User=caddy, ProtectSystem=full, PrivateTmp=true. 기존 Apache 표준의 "systemd LimitNOFILE drop-in" 항목은 Caddy에서 "공식 유닛 값 유지 확인"으로 치환된다
2. **공식 유닛은 별도 저장소에서 관리** — Caddy 본체 저장소에서 `dist/`가 제거되어, 공식 배포 유닛은 **github.com/caddyserver/dist**의 `init/`에서 관리(v2.10.2 태그 확인)
3. **GOMAXPROCS/GOMEMLIMIT은 환경변수 설정이 아니라 소스 코드 수준 자동 인식이 공식 동작** — automaxprocs(컨테이너 CPU quota)/automemlimit(cgroup 메모리, FromCgroup→FromSystem 폴백)가 `caddy run` 시작 시 적용(cmd/main.go setResourceLimits)
4. fs.file-max·somaxconn·ip_local_port_range·tcp_tw_reuse 등 sysctl은 **Caddy 공식 문서에 근거 없음** — "kernel.org 일반 권장 + 사내 표준 정렬" 등급으로 분리 기술해야 함

### 3.2 공식 caddy.service 전문 (github.com/caddyserver/dist, tag v2.10.2)

```ini
[Unit]
Description=Caddy
Documentation=https://caddyserver.com/docs/
After=network.target network-online.target
Requires=network-online.target

[Service]
Type=notify
User=caddy
Group=caddy
ExecStart=/usr/bin/caddy run --environ --config /etc/caddy/Caddyfile
ExecReload=/usr/bin/caddy reload --config /etc/caddy/Caddyfile --force
TimeoutStopSec=5s
LimitNOFILE=1048576
PrivateTmp=true
ProtectSystem=full
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

`caddy-api.service`는 ExecStart가 `--resume`, ExecReload 없음 외 동일. `caddy.sysusers`: `u caddy - "Caddy web server" /var/lib/caddy /sbin/nologin`.

### 3.3 지시어별 공식 근거 (init/README.md)

| 지시어 | 공식 설명(원문 요지) |
|---|---|
| LimitNOFILE=1048576 | "raises the file descriptor limit for the caddy process (ulimit -n). This is very important for busy sites, or for servers which need to keep connections open longer. This is the maximum allowed value for some popular Linux distros." — kernel.org fs.nr_open 기본 상한(1048576)과 정확히 일치하므로 상향 여지 없음 |
| AmbientCapabilities | "allows caddy to modify socket options and bind to low ports (< 1024) without running as root." CAP_NET_ADMIN은 저포트가 아니라 소켓 옵션(SO_REUSEPORT 등) 수정용 |
| TimeoutStopSec=5s | 우아한 종료 실패 시 강제 종료 |
| Type=notify | Go 네이티브 sd_notify. ExecReload가 무중단 reload — 공식: "stopping and starting the server is the wrong way to do this" |
| After/Requires=network-online.target | 인증서 발급·TLS 서비스 위해 인터페이스 온라인 이후 기동 |

### 3.4 80/443 바인딩 — 공식 채택 방식

| 배포 형태 | 공식 방식 | 근거 |
|---|---|---|
| systemd | AmbientCapabilities=CAP_NET_BIND_SERVICE (+ CAP_NET_ADMIN) | 공식 유닛 |
| Docker 공식 이미지 | `setcap cap_net_bind_service=+ep /usr/bin/caddy` | 공식 Dockerfile.tmpl(caddy-docker 저장소) |
| root 실행 | 공식 채택 없음(User=caddy 고정) | — |

### 3.5 커널/OS 파라미터 표 (Caddy 공식 언급 vs kernel.org 일반 구분)

| 영역 | 파라미터 | 기본 동작 | Caddy 공식 언급/권장 | kernel.org 일반 설명 (구분) | 출처 |
|---|---|---|---|---|---|
| systemd | LimitNOFILE | systemd 미지정 시 hard limit 기본 524288 | **공식 명시: 1048576** "very important for busy sites" | 해당 없음 | caddyserver/dist 유닛, systemd.exec |
| kernel/fs | fs.nr_open | 프로세스당 fd 상한 기본 1048576 | 간접 일치(유닛값 = nr_open 기본 상한). 문서 언급 자체는 없음 | "Default value is 1024*1024" | kernel.org fs.rst |
| kernel/fs | fs.file-max | 커널 전체 file-handle 상한 | **공식 문서에 명시 없음** | 초과 시 "VFS: file-max limit reached" | kernel.org fs.rst |
| kernel/net | net.core.somaxconn | listen() backlog 상한, 기본 4096 (kernel 5.4 이전 128) | **공식 문서에 명시 없음** | "Limit of socket listen() backlog" | kernel.org ip-sysctl |
| kernel/net | net.ipv4.ip_local_port_range | 발신 포트 풀 기본 32768-60999 (역방향 프록시 업스트림 연결 시 소비) | **공식 문서에 명시 없음** | local port 선택 범위 | kernel.org ip-sysctl |
| kernel/net | net.ipv4.tcp_tw_reuse | 기본 2 (loopback 전용) | **공식 문서에 명시 없음** | "should not be changed without advice/request of technical experts" | kernel.org ip-sysctl |
| kernel/net | tcp_keepalive_* | 전역 기본 7200s/75s/9 | **Caddy는 소켓 레벨 우선 설정**(keepalive_idle 15s / interval 15s / count 9, v2.10.2 소스) | 커널 기본은 미설정 소켓에만 적용 | caddyserver.com/docs/caddyfile/options, listen.go |
| 소켓 옵션 | SO_REUSEPORT | — | **소스에서 모든 TCP 리스너에 적용**(listen_unix.go reusePort()) | — | listen_unix.go |
| 런타임 | GOMAXPROCS | Go 기본: 가용 CPU 전체 | **소스 코드 자동 설정**(automaxprocs, 컨테이너 CPU quota 인식) | — | cmd/main.go |
| 런타임 | GOMEMLIMIT | Go 기본: 무제한 | **소스 코드 자동 설정**(automemlimit, cgroup 메모리 인식) | — | cmd/main.go |
| 런타임 | GOGC | Go 기본 100 | **공식 문서·소스에 언급 없음** | — | 코드 검색 0건 |

### 3.6 표준 적용 시 체크포인트

1. **LimitNOFILE drop-in 불필요** — 공식 유닛이 이미 1048576(nr_open 기본 상한과 일치). "유지 확인" 항목으로 치환
2. **README-유닛 불일치 발견**: init/README.md는 `LimitNPROC=512`를 설명하나 v2.10.2 실제 유닛 파일에는 `LimitNPROC` 지시어가 **없음** — 표준 문서에 불일치 사실 기록
3. 수동 설치 시 유저/그룹 사전 생성 필수: `useradd --system --gid caddy --create-home --home-dir /var/lib/caddy --shell /usr/sbin/nologin caddy` (docs/running)
4. ExecStart 교체는 drop-in에서 `ExecStart=`(공백 초기화) 후 재정의(docs/running 공식 예시)
5. 크래시 재시작 공식 예시: `RestartPreventExitStatus=1`, `Restart=on-failure`, `RestartSec=5s`
6. 데이터/인증서 경로: `$HOME=/var/lib/caddy` → 데이터(인증서/PKI) `/var/lib/caddy/.local/share/caddy`, 자동저장 설정 `/var/lib/caddy/.config/caddy`. 데이터 디렉터리 퍼지 금지(conventions 원문). Docker는 XDG_CONFIG_HOME=/config, XDG_DATA_HOME=/data
7. 패키지: Debian/Ubuntu Cloudsmith 저장소, RHEL계 COPR(@caddy/caddy). deb는 caddy.service 자동 기동(존재하지 않는 dist 경로 아님 — 별도 dist 저장소)

### 3.7 "Caddy 공식 문서에 명시 없는 항목" (추측 배제)

| 항목 | 근거 상태 |
|---|---|
| fs.file-max | 공식 언급 없음 — kernel.org 일반 동작만 |
| somaxconn/backlog 튜닝 | 공식 언급 없음. Go stdlib의 backlog 동작은 Caddy 공식 문서 범위 밖 |
| ip_local_port_range 확장, tcp_tw_reuse=1 | 공식 언급 없음 — kernel.org 경고 문구만 근거 가능 |
| Go fd 사용 특성(커넥션당 fd 수) | 공식 명시 없음 — "busy sites에 LimitNOFILE 상향 중요" 공식 서술만 존재 |
| GOGC | 공식 문서·소스 어디에도 없음 |
| 프로세스 메모리 사이징 공식 | 공식 없음 — 자동 GOMEMLIMIT(소스상 사실) 외 산정 근거 없음 |
| vm.swappiness / overcommit / THP | Caddy 공식 문서에 전혀 언급 없음 |

### 3.8 출처 URL 목록

**Caddy 공식**: https://caddyserver.com/docs/install , /running , /conventions , /caddyfile/options , /caddyfile/directives/reverse_proxy | https://github.com/caddyserver/dist/blob/v2.10.2/init/caddy.service , /init/caddy-api.service , /init/README.md | https://github.com/caddyserver/caddy/blob/v2.10.2/cmd/main.go , /listen.go , /listen_unix.go | https://github.com/caddyserver/caddy/releases/tag/v2.10.2 , /security/advisories | https://github.com/caddyserver/caddy-docker

**kernel.org / systemd**: https://docs.kernel.org/admin-guide/sysctl/fs.html , https://docs.kernel.org/networking/ip-sysctl.html , https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html

---

## 4. 종합 — 서버 튜닝 필요 여부 판정

**Q1. "서버 튜닝이 필요한가?"**

Caddy는 Apache류의 worker/fd 튜닝 모델 자체가 없다(동시접속 상한·스레드 풀 옵션 부재, GOMAXPROCS/GOMEMLIMIT 자동, OS 요건은 공식 systemd 유닛에 자체 완결). 따라서 "튜닝"의 실체는 3가지다:

| 레이어 | 판정 | 내용 |
|---|---|---|
| 버전 | **선결 과제** | 2.10.2는 공식 보안 지원 대상 외("2.latest"만 지원). CVE 6건+GHSA 다수 미적용, 백포트 없음 → 2.11.4 상향이 최우선 |
| config | **운영 안전 설정이 최소 필수** | access log ON(기본 off), trusted_proxies(LB 뒤 필수), reverse_proxy 헬스체크(기본 off), 업스트림 keepalive < WAS keepAliveTimeout(기본 2m는 위반 — 공식 경고) |
| 커널/OS | **별도 튜닝 불필요** | 공식 유닛에 LimitNOFILE/capability 완결. sysctl은 Caddy 공식 근거 없음 — 전사 공통(infra-common) 정렬만 |

**Q2. "패턴별 최소 필수 튜닝" (TA 지시: 과도한 파라미터 다이얼 지양)**

- **역방향 프록시**: `keepalive`(WAS keepAliveTimeout 15s보다 짧은 10s — 기본 2m는 'connection reset' 유발), `health_uri`, 업스트림 2대 이상 시 `lb_policy`, LB 뒤면 global `trusted_proxies`
- **정적 서빙**: 공식 튜닝 대상 없음 — `log` 활성과 `encode zstd gzip` 정도가 전부
- **TLS 종단(내부망)**: `tls internal` + 사내 root CA 배포 절차, 또는 `http://` 명시. on_demand TLS 금지(제한 장치 필수)

**Q3. 적용 방식**

설정 변경은 `caddy validate` → `caddy reload`(또는 `systemctl reload caddy`)로 **무중단 반영 — 재시작 불필요**. 재시작이 필요한 것은 바이너리 버전 업그레이드뿐이며, 업그레이드는 각 서비스 자체 진행(2026-09-17 TA 지시 — IT운영실 요청 대상 아님).

> 리서치 트랙 구성: config 트랙(§1.1, §2.1~2.6)과 OS/systemd 트랙(§1.2, §3)이 공식 문서·v2.10.2 태그 소스로 교차 검증. 문서-소스 불일치 2건(read_header 기본값, init/README LimitNPROC)은 본문에 기록.
