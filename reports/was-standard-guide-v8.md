# WAS 표준 설정 적용 가이드

> **적용 대상**: Apache Tomcat 9.x(독립형) / Spring Boot 내장 Tomcat(Boot 1.x~4.x) / IBM WebSphere Liberty 23.x
> **적용 원칙**: STEP 1(OS 커널)은 무중단으로 즉시 적용합니다. STEP 2~3의 설정 파일 수정도 서비스 동작에 영향이 없습니다. **설정 반영을 위한 WAS 재시작은 직접 실행하지 말고 IT운영실에 IT ONE으로 요청**하세요(표시: [IT ONE]). 인스턴스가 2대 이상이면 1대씩 순차 재시작으로 무중단 진행이 가능하고, 단일 인스턴스는 재시작이 곧 서비스 중단입니다(요청 시점 협의 필요).
> **전제**: STEP 0에서 호스트 RAM, vCPU, 인스턴스(프로세스) 수, Java 버전을 확인한 뒤, STEP 2 매트릭스에서 해당하는 행의 값을 사용합니다.

```mermaid
graph LR
    A[STEP 0<br/>사전 확인] --> B[STEP 1<br/>OS 커널 설정]
    B --> C[STEP 2<br/>표준값 선택]
    C --> D[STEP 3<br/>엔진별 설정 적용]
    D --> E[STEP 4<br/>타임아웃 정렬 확인]
    E --> F[STEP 5<br/>재시작 IT ONE + 확인]
```

---

## STEP 0. 사전 확인

```bash
free -h                                            # 호스트 RAM → STEP 2.1 매트릭스 행 선택
nproc                                              # vCPU 수 → STEP 2.3 maxThreads 산정
ps -ef | grep -E '[j]ava|[t]omcat|[w]lp'           # WAS 프로세스(인스턴스) 수 확인
java -version 2>&1                                 # Java 버전 → STEP 2.2 GC 선택, STEP 3 JVM 옵션 분기(Java 8 여부)
```

엔진을 확인하고 STEP 3에서 해당 항목만 적용합니다.

- **A. Apache Tomcat 9.x(독립형)** -- `conf/server.xml` + `bin/setenv.sh`
- **B. Spring Boot 내장 Tomcat** -- `application.yml` + JVM 옵션
- **C. IBM WebSphere Liberty 23.x** -- `server.xml` + `jvm.options`

DB 연동 방식(직접 연결 / PgPool-II 경유 / MongoDB)은 STEP 4 타임아웃 정렬 확인에 사용합니다.

---

## STEP 1. OS 커널 설정 (무중단 -- 즉시 적용)

**파일**: `/etc/sysctl.d/99-infra-common.conf` (전사 공통 -- Web/DB 정본과 동일값. 이미 적용된 서버는 확인만)

```ini
fs.file-max = 2097152                # (효과) 시스템 전체 파일 핸들 상한
net.core.somaxconn = 4096            # (효과) 커널 accept 대기열 상한. 실제 큐 = min(somaxconn, acceptCount 1,024).
                                     #        커널을 4,096으로 여유 있게 두고 STEP 2.3의 acceptCount(1,024)가
                                     #        애플리케이션 측 상한이 되도록 세트로 운영
net.ipv4.tcp_max_syn_backlog = 4096  # (효과) somaxconn과 세트 -- SYN 단계 접속 누락 방지
net.ipv4.tcp_keepalive_time = 300    # (효과) 죽은 연결을 기본 2시간(7,200초)이 아닌 약 7분 30초(450초) 만에 정리
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 5
```

**파일**: `/etc/sysctl.d/99-was-tuning.conf` (WAS 서버 전용)

```ini
vm.swappiness = 10                   # (효과) JVM Heap이 디스크로 밀려나며 GC Pause가 빈발하는 것을 억제.
                                     #        DB(1)보다 높은 10 -- JVM이 Heap을 스스로 관리하므로 커널 페이지 캐시에 더 내어줌
net.ipv4.tcp_fin_timeout = 15        # (효과) TIME_WAIT 소켓 정리 단축 -- WAS의 짧은 사이클 커넥션 누적 방지
net.ipv4.tcp_tw_reuse = 1            # (효과) DB 방향 아웃바운드 TIME_WAIT 포트 재사용 -- 포트 고갈 방지
net.ipv4.ip_local_port_range = 32768 65535   # (효과) 아웃바운드 임시 포트 약 33,000개 확보
```

**파일**: `/etc/systemd/system/{서비스명}.service.d/override.conf` (서비스 데몬 fd/스레드 상한. 서비스명은 tomcat9.service, springboot-app.service 등 설치 방식에 따름)

```ini
[Service]
LimitNOFILE=1048576   # (효과) 데몬의 FD 상한. limits.conf는 PAM 세션에만 적용되어 systemd 데몬에는 무시됨(미설정 시 기본 1,024로
                      #        동작해 대량 접속에서 too many open files 발생). infinity 지정 금지 -- 커널이 약 8.6GB 할당(Red Hat Bug 2394600)
LimitNPROC=65536      # (효과) 프로세스/스레드 수 상한 -- unlimited 시 fork 폭주에 무방비
```

적용:

```bash
sudo sysctl --load /etc/sysctl.d/99-infra-common.conf   # 즉시 반영
sudo sysctl --load /etc/sysctl.d/99-was-tuning.conf     # 즉시 반영
sudo systemctl daemon-reload                            # override.conf 등록. 상한 반영은 STEP 5의 서비스 재시작 때
```

PAM 세션(수동 기동 스크립트 등)용으로 `/etc/security/limits.d/99-infra-common.conf`에 nofile 1048576 / nproc 65536를 함께 두되, systemd 서비스가 본체입니다.

---

## STEP 2. 표준값 선택

### 2.1 Heap -- 인스턴스 수와 호스트 RAM

**표준 구성** (다중 인스턴스 -- 1대씩 순차 재시작으로 무중단 운영이 가능한 표준 조합):

| 호스트 RAM | 인스턴스 수 | 인스턴스당 Heap (Xms=Xmx) | GC (기본) | 인스턴스당 maxPoolSize |
|:---:|:---:|:---|:---|:---:|
| 4 GB | 1 | 2,048m | Parallel GC | 20 |
| 8 GB | 2 | 2,560m | Parallel GC | 20 |
| 16 GB | 3 | 3,413m | Parallel GC | 20 |
| 32 GB | 4 | 5,120m | G1 GC | 20 |

**단일 인스턴스 구성** (8 GB 이상 호스트를 인스턴스 1개로 운영할 때. 재시작이 곧 서비스 중단이므로 표준 구성은 아니지만, 부득이 단일로 운영하는 경우 아래 값을 그대로 사용합니다):

| 호스트 RAM | 인스턴스 수 | Heap (Xms=Xmx) | GC (기본) | maxPoolSize |
|:---:|:---:|:---|:---|:---:|
| 8 GB | 1 | 5,120m | G1 GC | 20 |
| 16 GB | 1 | 10,240m | G1 GC | 20 |
| 32 GB | 1 | 20,480m | G1 GC | 20 |

공통 규칙:

- Heap 산정: `floor(호스트_RAM * 0.625) / 인스턴스_수` -- 전체 RAM의 62.5%를 WAS에 배정하고 인스턴스 수로 균등 분할. 나머지 37.5%는 OS, Metaspace, 스레드 스택, Native 영역이 사용합니다. 4 GB 단일만 예외로 50%(2,048m) -- 소형 호스트는 OS 가용량 확보가 우선입니다.
- Metaspace: `MetaspaceSize=256m` / `MaxMetaspaceSize=512m` 고정(모든 스펙 공통). Max < Min 역전 금지.
- 신규 호스트에 인스턴스 수를 직접 정한다면 표준 구성 표의 조합(2/3/4인스턴스)에서 선택합니다.

### 2.2 GC 선택

기본은 Heap 크기로 결정합니다.

| Heap 크기 | GC | 옵션 |
|:---|:---|:---|
| 4,096m 이하 | Parallel GC | `-XX:+UseParallelGC` |
| 4,096m 초과 | G1 GC | `-XX:+UseG1GC` |
| 4,096m 초과 + Java 21+ | ZGC (필요 시 검토) | `-XX:+UseZGC` |

선택 사유: 소형 힙(4,096m 이하)에서는 Parallel이 처리량(TPS)이 가장 높고 G1의 Region 메타데이터 오버헤드를 회피할 수 있습니다. 힙이 커지면(5 GB+) G1의 STW 시간 제어가 이점이 됩니다. ZGC는 대형 Heap에서 STW 1ms 이하가 필요한 경우입니다.

서비스 성격이 분명하면 기본과 다르게 선택할 수 있습니다.

- 배치/처리량 위주 서비스(야간 ETL 등): Heap이 4,096m를 넘어도 Parallel GC 유지 가능 -- 일시 정지 수 초를 감수하고 처리량을 우선하는 경우
- 지연 민감 온라인 서비스: Heap이 4,096m 이하여도 G1 GC 선택 가능 -- 소형 힙의 Region 오버헤드를 감수하고 STW 단축을 우선하는 경우
- 기본과 다르게 선택했다면 GC 로그로 Full GC 빈도와 STW 시간을 확인한 뒤 확정합니다(부록 B).

### 2.3 스레드 풀 · 커넥션 풀

| vCPU | maxThreads | minSpareThreads | acceptCount | maxConnections | maxPoolSize (인스턴스당) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 4 | 200 | 25 | 1,024 | 8,192 | 20 |
| 8 | 400 | 50 | 1,024 | 8,192 | 20 |
| 10 이상 | 500 (상한) | 62 | 1,024 | 8,192 | 20 |

- maxThreads = min(vCPU * 50, 500), minSpareThreads = maxThreads / 8. acceptCount(1,024)와 maxConnections(8,192)는 코어 수와 무관하게 고정입니다.
- 실제 OS 대기 큐는 `min(somaxconn 4,096, acceptCount 1,024) = 1,024` -- STEP 1의 somaxconn과 세트로 유지합니다.
- maxPoolSize는 인스턴스당 20이 상한입니다. 여러 서비스가 DB를 공유한다면 전 인스턴스의 합이 `DB max_connections * 0.7` 이하여야 합니다(70% Ceiling). 초과 시 각 서비스의 풀을 20 이하로 낮춰 분배합니다.

---

## STEP 3. 엔진별 설정 적용 (파일 수정 -- 반영은 STEP 5 재시작 [IT ONE] 때)

JVM 옵션 공통 규칙 (A · B · C 전체에 적용):

- 예시는 8 GB 호스트 / 2인스턴스 기준(2,560m + Parallel GC)입니다. `-Xms`/`-Xmx`는 STEP 2.1 매트릭스의 값으로, GC 플래그는 STEP 2.2의 선택으로 교체합니다.
- Xms = Xmx 고정이 원칙입니다 -- 운전 중 Heap 리사이즈에 따른 GC Pause를 방지합니다.
- GC 로그 파일명에는 반드시 `%p`(PID)를 넣습니다 -- 다중 인스턴스가 같은 파일에 쓰는 충돌을 방지합니다.
- `HeapDumpPath`는 디렉터리로만 지정합니다 -- `java_pid{PID}.hprof` 파일이 자동 생성되어 다중 인스턴스 충돌과 "기존 덤프 파일이 존재해 새 덤프 실패" 문제를 방지합니다.
- GC 로그와 HeapDump는 전 인스턴스 필수입니다.
- **Java 8(JDK 1.8)에서는 `-Xlog:gc*`를 인식하지 못해 JVM 기동이 실패합니다.** Java 8 환경은 아래 옵션으로 대체합니다:

```bash
# Java 8 전용 GC 로그 옵션 (-Xlog:gc* 블록 전체를 아래로 교체.
# 경로는 엔진별 절 기준으로 변경: A /var/log/tomcat · B /var/log/app · C /var/log/wlp)
-XX:+PrintGCDetails -XX:+PrintGCDateStamps \
-Xloggc:/var/log/tomcat/gc-%p.log \
-XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=50M
```

### 공통. HikariCP 커넥션 풀 (A · B 공통, 모든 DB 연동)

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20             # (효과) 인스턴스당 DB 커넥션 상한
      minimum-idle: 20                  # (효과) 풀 크기 고정 -- 축소/확장 오버헤드 제거
      max-lifetime: 1620000             # (효과) 커넥션 수명 27분 -- DB 유휴 세션(30분)과 방화벽(30분)보다 3분 먼저 폐기해
                                         #        Connection reset 원천 차단(STEP 4)
      connection-timeout: 30000         # (효과) 풀 획득 대기 30초 상한 -- 무한 대기 방지(Fail-Fast)
      keepalive-time: 60000             # (효과) 유휴 커넥션 1분 주기 ping -- 방화벽 Silent Drop 예방
                                         # (주의) Boot 2.5+ (HikariCP 4.0+) 전용 옵션. Boot 2.4 이하(내장 HikariCP 3.x)에서는
                                         #        이 줄을 제외하세요 -- 미지원 키 바인딩 오류로 WAS 기동이 실패합니다
      leak-detection-threshold: 60000   # (효과) 커넥션 점유 60초 초과 시 스택 트레이스 출력 -- 누수 감지
```

독립형 Tomcat 애플리케이션이 HikariCP를 사용하는 경우에도 동일 값을 적용합니다(HikariCP 4.0 미만 버전에서는 keepaliveTime을 제외). 프레임워크별 설정 위치는 애플리케이션에 따름.

### A. Apache Tomcat 9.x (독립형)

`conf/server.xml` -- Connector:

```xml
<Connector port="8080" protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="200"
           minSpareThreads="25"
           acceptCount="1024"
           maxConnections="8192"
           connectionTimeout="20000"
           keepAliveTimeout="15000"
           maxKeepAliveRequests="100"
           enableLookups="false"
           compression="on"
           compressionMinSize="2048" />
```

- maxThreads/minSpareThreads: STEP 2.3 표의 vCPU 행 값으로 교체
- keepAliveTimeout 15000(15s): Web 프록시의 keepalive(10s)보다 길어야 합니다(STEP 4)
- NIO 프로토콜(`Http11NioProtocol`) 지정 -- Keep-Alive 유휴 소켓을 스레드 없이 대기시켜 스레드 소모를 줄입니다

`bin/setenv.sh` -- JVM 옵션:

```bash
JAVA_OPTS="-Xms2560m -Xmx2560m \
           -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
           -XX:+UseParallelGC \
           -XX:+HeapDumpOnOutOfMemoryError \
           -XX:HeapDumpPath=/var/log/tomcat \
           -Xlog:gc*:file=/var/log/tomcat/gc-%p.log:time,uptime,level,tags:filecount=10,filesize=50M"
```

### B. Spring Boot 내장 Tomcat

`application.yml`:

```yaml
server:
  tomcat:
    threads:
      max: 200                     # (효과) vCPU*50, 상한 500 -- STEP 2.3
      min-spare: 25
    max-connections: 8192
    accept-count: 1024
    connection-timeout: 20s
    keep-alive-timeout: 15s        # (효과) Web 프록시 keepalive(10s)보다 길게 -- STEP 4
    max-keep-alive-requests: 100
```

JVM 옵션 (기동 스크립트 또는 `JAVA_TOOL_OPTIONS`):

```bash
JAVA_OPTS="-Xms2560m -Xmx2560m \
           -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
           -XX:+UseParallelGC \
           -XX:+HeapDumpOnOutOfMemoryError \
           -XX:HeapDumpPath=/var/log/app \
           -Xlog:gc*:file=/var/log/app/gc-%p.log:time,uptime,level,tags:filecount=10,filesize=50M"
```

**버전 호환** -- 위 `application.yml`의 키는 Boot 버전에 따라 아래처럼 대체합니다.

| Boot 3.x / 4.x 키 (위 설정) | 사용 가능 버전 | 그 이전 버전에서는 |
|:---|:---|:---|
| `threads.max` / `threads.min-spare` | 2.3.0+ | `server.tomcat.max-threads` / `server.tomcat.min-spare-threads` (Boot 1.x~2.2. 구 키는 Boot 3.0에서 제거) |
| `tomcat.connection-timeout: 20s` | 2.2.0+ | `server.connection-timeout = 20000` (ms 정수, Boot 1.x~2.1. 2.3에서 제거) |
| `tomcat.keep-alive-timeout: 15s` | 2.5.0+ | `WebServerFactoryCustomizer` Bean 오버라이드 (아래 예시) |
| `tomcat.max-keep-alive-requests: 100` | 2.5.0+ | `WebServerFactoryCustomizer` Bean 오버라이드 (아래 예시) |

Boot 2.4 이하에서 keep-alive-timeout / max-keep-alive-requests를 설정하는 Bean 예시 (`@Configuration` 클래스에 추가):

```java
@Bean
public WebServerFactoryCustomizer<TomcatServletWebServerFactory> keepAliveCustomizer() {
    return factory -> factory.addConnectorCustomizers(connector -> {
        connector.setKeepAliveTimeout(15000);      // keep-alive-timeout 15s
        connector.setMaxKeepAliveRequests(100);
    });
}
```

- Boot 4.x(2025-11 GA): 위 키를 그대로 사용합니다. 번들 버전은 상승했지만(내장 Tomcat 11, HikariCP 7, Java 17+ baseline) 튜닝 프로퍼티 키와 HikariCP 설정에는 변경이 없습니다.
- Spring(Non-Boot) / 전자정부프레임워크: `application.yml` 대신 `server.xml` 또는 `TomcatServletWebServerFactory` Bean으로 직접 제어합니다. 값은 A 항목을 따릅니다.

### C. IBM WebSphere Liberty 23.x

`server.xml`:

```xml
<httpEndpoint id="defaultHttpEndpoint" host="*" httpPort="9080" httpsPort="9443">
  <httpOptions keepAliveTimeout="15s" />
</httpEndpoint>

<executor id="defaultExecutor" coreThreads="8" maxThreads="200" />

<connectionManager id="defaultConnectionManager"
                   maxPoolSize="20"
                   minPoolSize="20"
                   connectionTimeout="30s"
                   maxIdleTime="900s"
                   agedTimeout="1620s"
                   reapTime="60s"
                   purgePolicy="FailingConnectionOnly" />
```

- executor maxThreads: A와 동일 산정(vCPU * 50, 상한 500)
- connectionManager 값의 근거:
  - **고정 풀(minPoolSize = maxPoolSize = 20)에서 방화벽(1,800s)·DB 유휴 세션(1,800s)보다 먼저 커넥션을 교체하는 핵심은 `agedTimeout 1,620s`입니다.** 수명이 다한 커넥션은 minPoolSize와 무관하게 만료됩니다.
  - `maxIdleTime 900s`는 minPoolSize를 maxPoolSize보다 낮게 설정한 **가변 풀에서만** 유휴 커넥션 축소용으로 동작합니다. 고정 풀에서는 커넥션 수가 minPoolSize 이하로 줄지 않으므로 이 설정은 동작하지 않습니다(설정값은 가변 풀 전환 시의 대비로 유지).
  - reapTime 60s는 만료 커넥션 신속 회수. purgePolicy는 기본값(EntirePool)에서 반드시 FailingConnectionOnly로 변경 -- 기본값은 장애 커넥션 1개에 풀 전체를 재생성합니다.

`jvm.options` -- JVM 옵션:

```text
-Xms2560m
-Xmx2560m
-XX:MetaspaceSize=256m
-XX:MaxMetaspaceSize=512m
-XX:+UseParallelGC
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/wlp
-Xlog:gc*:file=/var/log/wlp/gc-%p.log:time,uptime,level,tags:filecount=10,filesize=50M
```

IBM Semeru(OpenJ9) 런타임에서는 HotSpot GC 옵션이 인식되지 않으므로 아래로 변환합니다.

| 항목 | HotSpot (Temurin 등) | OpenJ9 (IBM Semeru) |
|:---|:---|:---|
| GC 정책 | -XX:+UseParallelGC | -Xgcpolicy:gencon (gencon 권장) |
| GC 로그 | -Xlog:gc*:file=... | -Xverbosegclog:/var/log/wlp/gc.%Y%m%d.%H%M%S.%pid.log,10,10000 (10파일 롤링, 파일당 10,000 GC 사이클) |
| Heap Dump | -XX:+HeapDumpOnOutOfMemoryError | 동일 옵션 사용 가능 (호환) |

---

## STEP 4. 타임아웃 정렬 확인 (Web · DB 연동)

**Web -> WAS** (Web이 먼저 연결을 정리해야, 'WAS가 방금 끊은 연결을 재사용'하는 레이스로 인한 간헐적 502/503가 발생하지 않습니다. 엄격한 부등호 필수):

| Web 측 | WAS 표준값 | 관계 |
|:---|:---|:---|
| Apache ProxyPass ttl / nginx upstream keepalive_timeout | keepAliveTimeout 15s | 10s < 15s |
| nginx keepalive_requests | maxKeepAliveRequests 100 | 90 < 100 |

**WAS -> DB** (사내 방화벽 TCP Established Timeout 30분이 최상위 -- 모든 값은 이보다 짧아야 합니다):

```
PgPool-II 경유:  HikariCP maxLifetime 27min < PgPool child_life_time 28min < DB 유휴 세션 30min < 방화벽 30min
직접 연결/MongoDB: HikariCP maxLifetime 27min < DB 유휴 세션 30min < 방화벽 30min
                 (PostgreSQL: idle_session_timeout / MongoDB: localLogicalSessionTimeoutMinutes)
```

keepaliveTime(60s)이 유휴 커넥션을 1분 주기로 ping해 방화벽 유휴 타이머를 리셋합니다(Boot 2.4 이하에서 keepaliveTime 미적용 환경은 방화벽·DB 유휴 시간과의 마진이 줄어드므로 버전 상향을 검토). 세부 캐스케이드는 `reports/final/pgpool-ii.md` STEP 4 참조.

---

## STEP 5. 재시작 [IT ONE] + 적용 후 확인

아래 재시작은 **직접 실행하지 말고 IT운영실에 IT ONE으로 요청**하세요.

- 인스턴스 2대 이상: 1대씩 순차 재시작 -- 남은 인스턴스가 트래픽을 받아 무중단으로 진행합니다
- 단일 인스턴스: 재시작이 곧 서비스 중단입니다 -- 점검 시간대를 지정해 요청합니다

**IT ONE 요청서 작성 예시**:

> 수신: IT운영실
> 제목: {서비스명} WAS 표준 설정 적용을 위한 재시작 요청
> 내용: 표준 설정 적용을 위해 WAS 재시작이 필요합니다. 인스턴스 {N}대를 1대씩 순차 재시작 요청드립니다(무중단). (단일 인스턴스인 경우: 재시작 시 서비스가 중단되므로 {희망 시간대} 지정 요청드립니다.)

재시작 후 적용 확인 (다중 인스턴스 전체를 대상으로):

```bash
for pid in $(pgrep -f java); do
  echo "===== PID $pid ====="
  grep 'open files' /proc/$pid/limits                          # Max open files 1048576 -- 전 인스턴스 확인
  jcmd $pid VM.flags | tr ' ' '\n' \
    | grep -E 'UseParallelGC|UseG1GC|UseZGC|InitialHeapSize'   # Heap 크기, GC 플래그 -- 전 인스턴스 확인
done
ls -l /var/log/tomcat/gc-*.log                                 # 인스턴스별 GC 로그 생성 확인 (파일 수 = 인스턴스 수).
                                                                # 경로는 엔진별 절 기준: A /var/log/tomcat · B /var/log/app · C /var/log/wlp
journalctl -u tomcat9 -n 50 --no-pager                         # 기동 에러, HikariCP "Start completed" 확인
curl -sI http://localhost:8080/                                # 서비스 응답 확인
```

| 확인 항목 | 정상 기준 |
|:---|:---|
| java 프로세스 수 | STEP 2.1 매트릭스의 인스턴스 수와 일치 |
| Max open files (전 인스턴스) | 1,048,576 |
| VM.flags (전 인스턴스) | InitialHeapSize = 매트릭스 값, 선택한 GC 플래그 |
| GC 로그 | 인스턴스 수만큼 `gc-{PID}.log` 생성 + 순환(10개 x 50MB) |
| HikariCP | 기동 로그에 "Start completed" |
| 서비스 응답 | curl 정상(200) |

---

## 부록 A. 검증 체크리스트

- [ ] `Xms` = `Xmx` -- 프로덕션 고정 할당 (미준수 시: 운전 중 Heap 리사이즈 GC Pause)
- [ ] Heap < 호스트 RAM * 0.7 -- OOM 방지 (미준수 시: Metaspace, 스레드 스택, Native 부족)
- [ ] 인스턴스당 Heap = STEP 2.1 매트릭스 값 -- 8 GB+ 단일 인스턴스는 단일 구성 표 값 (미준수 시: 단일 인스턴스 과점유)
- [ ] maxPoolSize = 20 -- 인스턴스당 상한 (미준수 시: DB 리소스 고갈, Lock 경합)
- [ ] Sum(전 인스턴스 maxPoolSize) <= DB max_connections * 0.7 -- 공유 DB 70% Ceiling (미준수 시: 타 서비스 커넥션 고갈)
- [ ] minimumIdle = maxPoolSize -- Fixed-size pool (미준수 시: 풀 축소/확장 오버헤드)
- [ ] Web keepalive < WAS keepAliveTimeout (10s < 15s, 90 < 100) -- 엄격 부등호 (미준수 시: 간헐적 502/503)
- [ ] maxLifetime 27min < DB 유휴 세션 30min < 방화벽 30min (PgPool 경유 시 28min 포함) (미준수 시: Connection reset)
- [ ] GC 로그 활성화 -- 전 인스턴스 필수, 파일명에 %p(PID) 포함 (미설정 시: 장애 원인 분석 불가, 다중 인스턴스 충돌)
- [ ] HeapDumpPath는 디렉터리 지정 -- java_pid{PID}.hprof 자동 생성 (파일명 고정 시: 다중 인스턴스 충돌, 기존 파일로 덤프 실패)
- [ ] Metaspace 256m/512m, Max >= Min -- 역전 금지 (미준수 시: 메모리 설정 오류)
- [ ] maxThreads > 0 -- -1(무제한) 금지 (미준수 시: Backpressure 부재, 리소스 고갈)
- [ ] leakDetectionThreshold = 60,000ms (미설정 시: 커넥션 누수 무감지)
- [ ] HikariCP keepaliveTime는 Boot 2.5+ (HikariCP 4.0+) 전용 -- 2.4 이하에서는 제외 (미준수 시: 기동 실패)
- [ ] vm.swappiness = 10, ip_local_port_range = 32768~65535 (미준수 시: GC Pause 빈발, 포트 고갈)
- [ ] systemd LimitNOFILE/LimitNPROC override 설정 (미적용 시: limits.conf 무시되고 기본 1,024로 동작)
- [ ] acceptCount = 1,024, somaxconn = 4,096 세트 -- 실제 큐 = min(둘) = 1,024 (미준수 시: 급증 트래픽에서 Connection Refused)

## 부록 B. 모니터링

| 모니터링 항목 | 조회 방법 | 경고(Warning) | 위험(Critical) | 조치 |
|:---|:---|:---|:---|:---|
| Heap 사용률 | GC 로그 / APM (JMX) | Old Gen > 70% | Old Gen > 85% | Heap 덤프 분석, 메모리 누수 의심 |
| GC Pause Time | GC 로그 (-Xlog:gc*) | STW > 500ms 빈발 | STW > 2s | GC 전략 재검토(STEP 2.2) |
| Active Thread 수 | APM / JMX | maxThreads 70% | maxThreads 85% | 스레드 덤프 분석, 병목 구간 식별 |
| 커넥션 풀 대기 | HikariCP 메트릭 (JMX / Micrometer) | 대기 발생 | 대기 > 5s | DB 병목 확인, 70% Ceiling 재검토 |
| 에러율 (5xx) | APM / Access Log | > 1% | > 5% | 원인 분석 (DB 타임아웃 / 스레드 고갈) |
| 커넥션 누수 | leakDetectionThreshold | 감지 시 | -- | 누수 지점(스택 트레이스) 분석 |

구축 순서:

| 단계 | 구축 항목 | 완료 기준 |
|:---:|:---|:---|
| 1 | GC 로그 활성화 (-Xlog:gc*) | 로그 파일 생성 및 정상 순환 확인 |
| 2 | HikariCP 메트릭 노출 (JMX / Micrometer) | 풀 사용률 및 대기 시간 그래프 출력 |
| 3 | 에러율(5xx) 추이 모니터링 | > 1% 시 알림 수신 확인 |
| 4 | 커넥션 누수 감지 (leakDetectionThreshold=60000) | 감지 시 알림 수신 확인 |

## 부록 C. Java 버전 정책

| 구분 | 정책 |
|:---|:---|
| 신규 프로젝트 | Java 25 LTS + Spring Boot 4.x |
| 기존 운영 서비스 | 현행(8 / 11 / 17 / 21 / 25) 유지 -- 강제 마이그레이션 금지 |
| 버전 상향 | 각 팀 재량 (Java 8 환경은 STEP 3의 GC 로그 옵션 분기 필수) |
| JDK 변경 시 | 전체 회귀 테스트 + GC 재튜닝 필수(STEP 2.2 기준으로 재검증) |
