# Caddy 표준 설정 적용 가이드

> **적용 대상**: Caddy 2.10.2 / 설정 파일: `/etc/caddy/Caddyfile`
> **적용 원칙**: 모든 작업을 **각 서비스에서 자체 진행**합니다. 설정 변경은 **무중단 reload**로 반영하고(재시작 불필요), 버전 업그레이드는 긴급 차단 사항이 아니므로 **시간이 될 때 자체 일정**으로 진행합니다.

```mermaid
graph LR
    A[STEP 0<br/>사전 확인] --> B[STEP 1<br/>버전 점검 자체 일정]
    B --> C[STEP 2<br/>Caddyfile 수정]
    C --> D[STEP 3<br/>검증 + 무중단 reload]
    D --> E[STEP 4<br/>적용 확인]
```

---

## STEP 0. 사전 확인

```bash
caddy version                              # 버전 확인 (2.10.2이면 STEP 1 필수)
sudo systemctl status caddy                # 서비스 상태 — active(run) 확인
ls -l /etc/caddy/Caddyfile                 # 설정 파일 확인
```

용도를 확인하고 아래 패턴 중 해당하는 것을 STEP 2에 적용합니다: **A. 역방향 프록시**(WAS 연결) / **B. 정적 파일 서빙** / **C. TLS 종단(내부망 HTTPS)**

---

## STEP 1. 버전 점검 (시간이 될 때 자체 진행)

**2.10.2는 공식 보안 지원 대상이 아닙니다.** Caddy 공식 보안 정책은 최신 버전("2.latest")만 지원하며, 2.10.2 이후 출시된 2.11.1~2.11.4에서 수정된 보안 취약점(원격 인증 우회, 경로 매칭 우회, TLS 인증 fail-open 등 high 등급 포함)이 2.10.2에는 반영되지 않습니다(이전 버전 백포트 없음).

본 항목은 긴급 차단 사항이 아니므로 **시간이 될 때 자체 일정으로 진행**하세요. 버전 업그레이드(패키지 교체·서비스 재시작 포함)는 IT운영실 요청 대상이 아니라 **각 서비스에서 직접 수행**합니다.

**자체 진행 절차**:

```bash
sudo cp /etc/caddy/Caddyfile /etc/caddy/Caddyfile.bak.$(date +%Y%m%d)
# (효과) 업그레이드 전 설정 백업 — 문제 발생 시 롤백용

sudo systemctl restart caddy
# 배포판 패키지 명령(apt/yum 등)으로 2.11.4 상향 후 재시작. 설정 파일은 변경되지 않음

caddy version && sudo systemctl status caddy
# (확인) 2.11.4 표기 + active(run) 상태
```

> 본 가이드의 설정은 2.10.2와 2.11.4 모두 동일하게 적용됩니다.

---

## STEP 2. Caddyfile 수정

파일: `/etc/caddy/Caddyfile` — 아래에서 **해당하는 패턴 블록**만 적용합니다.

### 공통 — 접속 로그 활성 (모든 패턴 적용)

사이트 블록(`{주소} { ... }`) 안 첫 줄에 추가합니다.

```caddyfile
{주소} {
    log {
        output file /var/log/caddy/access.log {
            roll_size 100MiB
            roll_keep 10
        }
    }
    # (효과) 접속 로그 확보 — Caddy는 기본적으로 로그를 남기지 않아, 장애 시 원인 파악이 불가능함
    #        롤링(100MB x 10개)으로 디스크 폭주 방지
    ... (아래 패턴 내용)
}
```

### 공통 — L4/LB 뒤에서 운영하는 경우에만 (global 블록)

파일 **맨 앞**에 global 블록을 추가합니다. Caddy에 직접 접속하는 구성에서는 넣지 않습니다.

```caddyfile
{
    servers {
        trusted_proxies static {LB 대역(CIDR)}
    }
}
# (효과) 실제 클라이언트 IP 전달 — Caddy는 기본적으로 프록시를 신뢰하지 않아
#        LB를 거친 X-Forwarded-For 값을 무시하고 LB IP를 클라이언트 IP로 기록함
```

### 패턴 A. 역방향 프록시 (WAS 연결)

```caddyfile
    reverse_proxy {WAS 주소:포트 예: localhost:8080} {
        keepalive 10s
        # (효과) WAS 연결 재사용으로 응답 속도 향상. 기본 2m는 WAS가 유휴 연결을 15초에 끊기 때문에
        #        끊긴 연결을 재사용해 'connection reset by peer' 오류를 유발함(공식 경고) — WAS 기준(15s)보다 짧게
        health_uri /health
        # (효과) WAS 생존 확인 — 기본은 헬스체크가 없어 WAS 장애 시 오류가 그대로 사용자에게 전달됨
        #        ({WAS 헬스체크 경로}로 변경 필요 — 예: /actuator/health)
        # lb_policy round_robin
        # (효과) 업스트림(WAS)이 2대 이상일 때 순환 분산 — 기본은 random 분산
    }
```

### 패턴 B. 정적 파일 서빙

```caddyfile
    root * /var/www/html          # 서비스 디렉터리로 변경
    encode zstd gzip
    # (효과) 응답 압축으로 전송량 감소
    file_server
```

> 정적 서빙에는 공식 튜닝 항목이 없습니다(성능 상한 옵션 자체가 존재하지 않음). 기본값 사용이 공식 기준입니다.

### 패턴 C. TLS 종단 (내부망 HTTPS)

내부 도메인으로 HTTPS 서비스 시 — 둘 중 하나를 선택합니다.

```caddyfile
# 선택 1: 사내 전용 인증서 자동 발급 (발급·갱신 자동, 단 사내 클라이언트에 Caddy root CA 인증서 1회 배포 필요)
{내부 도메인} {
    tls internal
    # (효과) 공인 인증서 없이 내부망 HTTPS 자동 운영 — 미배포 클라이언트는 인증서 오류 발생
    ...
}

# 선택 2: HTTPS를 쓰지 않는 경우 — 주소에 http:// 를 명시
http://{내부 주소} {
    ...
}
```

> **on_demand TLS 사용 금지**(공식: 남용 방지를 위한 제한 장치가 필수). 공인 인증서 자동 발급이 필요한 경우 80/443 포트 외부 개방이 전제입니다.

---

## STEP 3. 검증 + 무중단 적용

```bash
caddy validate --config /etc/caddy/Caddyfile
# (효과) 적용 전 문법·구성 오류 검증 — 실패하면 적용하지 말 것

sudo systemctl reload caddy
# (효과) 무중단 반영 — Caddy 공식 문서: 운영 중 설정 변경에 재시작은 "잘못된 방법"
```

> `admin off` 설정이 있는 서버는 reload가 불가능합니다 — global 블록에서 제거했는지 확인하세요.

---

## STEP 4. 적용 후 확인

```bash
curl -I https://{도메인}                    # 200/301 응답 확인
sudo journalctl -u caddy -n 20 --no-pager   # 에러 메시지 없는지 확인
tail -5 /var/log/caddy/access.log           # 접속 로그 기록 확인
```

---

## 부록. OS/시스템 설정 (대부분 확인만 하면 됨)

> **왜 Caddy에는 별도의 OS 커널 튜닝 항목이 없는가**
> - OS 필수 요건(fd 상한, 저포트 바인딩)을 공식 systemd 유닛이 이미 포함 — 아래 확인만 하면 됨
> - Caddy 공식 문서가 어떤 커널 파라미터도 권장하지 않음 — 근거 없는 값은 설정하지 않는 원칙
> - Go 런타임이 동시처리를 자체 관리(Apache식 스레드 풀·동시접속 상한 개념 자체가 없음, 컨테이너 CPU·메모리 제한 자동 인식, TCP keepalive도 커널이 아닌 소켓 단위로 앱이 지정)
> - somaxconn 등 공통 커널 값은 전사 공통 설정으로 모든 서버에 일괄 적용 — Caddy 전용 항목은 존재하지 않음

```bash
systemctl cat caddy | grep -E "LimitNOFILE|AmbientCapabilities"
```

- 공식 systemd 유닛에 **LimitNOFILE=1048576, 저포트(80/443) 바인딩 capability가 이미 포함**되어 있습니다 — 별도 drop-in 불필요(값이 보이는지만 확인)
- 커널 파라미터(fs.file-max, somaxconn 등)는 전사 공통 설정(`web.md` STEP 참조)과 동일하게 적용 — 신규 서버만 해당
- **인증서·데이터 디렉터리(`/var/lib/caddy/.local/share/caddy`)는 삭제 금지** — 인증서가 저장되어 있어 삭제 시 전량 재발급됨
- CPU·메모리 제한(컨테이너)은 Caddy가 실행 시 자동 인식합니다 — 환경변수 설정 불필요
