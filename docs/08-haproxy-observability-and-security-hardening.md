---
layout: default
title: "홈 서버 HAProxy 통합 관측 파이프라인 및 L7 보안 강화 아키텍처"
date: 2026-12-19
---

# 문서 08: 홈 서버 HAProxy 통합 관측 파이프라인 및 L7 보안 강화 아키텍처

이 문서는 `network-plan-2026-12-18` 설계 스냅샷과 `service-observability` 실구축 구성을 바탕으로 홈 서버의 트래픽 라우팅, 통합 로그 파이프라인, 그리고 Cloudflare 앞단 보안 규칙을 보완하는 HAProxy 계층 방어 전략을 정리한다.

> **보안 마스킹 안내**: 이 문서는 공개 저장소 보안 원칙에 따라 실제 내부 포트 번호, 사설 LAN IP, 관리자 비밀번호 및 인증 토큰을 포함하지 않는다. 모든 포트와 내부 주소는 `${HAPROXY_PORT}`, `${APP_PORT}`, `<PRIVATE_LAN_IP>` 같은 환경 변수·플레이스홀더로 표기한다.

---

## 1. 전체 네트워크 및 관측 아키텍처

기존에는 40여 개 PM2 서비스가 각자 개별 포트로 직접 연결되어 통합 접속 로그나 중앙 보안 필터링을 적용하기 어려웠다. `network-plan-2026-12-18`에서 사전 현황을 조사한 뒤, `service-observability`에서 기존 앱 포트를 유지한 채 앞단에 HAProxy와 관측 스택을 배치했다.

```mermaid
flowchart LR
    Client["외부 클라이언트"] --> CF["Cloudflare WAF / 국가·ASN 차단 / Access"]
    CF --> Tunnel["cloudflared Tunnel"]
    Tunnel -->|"127.0.0.1:${HAPROXY_PORT}"| HAProxy["HAProxy 3.2.29 (L7 프록시 + 보안 필터)"]
    HAProxy -->|"Host 기반 라우팅"| Apps["PM2 앱 (${APP_PORT})"]
    HAProxy -->|"svc_grafana"| Grafana["Grafana 13.4.0 (${GRAFANA_PORT})"]
    HAProxy -->|"JSONL 접속 로그"| Alloy["Grafana Alloy 1.23.0 (${ALLOY_PORT})"]
    Apps -->|"PM2 stdout / stderr"| Alloy
    Alloy -->|"Push"| Loki["Loki 3.7.11 (${LOKI_PORT})"]
    Loki -->|"LogQL 조회"| Grafana
```

### A. 사전 서비스 현황 (`network-plan-2026-12-18`)
* **PM2 프로세스**: 총 41개(실행 중 `online` 36개, 중지 `stopped` 5개).
* **도메인·라우팅 스냅샷**: 중복 항목 1건을 포함한 36개 기존 HTTP 라우트(고유 도메인 35개: `krazyeom.com` 서브도메인 다수 및 `sangtech.kr`, `www.sangtech.kr`)와 관리용 `grafana.krazyeom.com`이 식별되었다.
* **구조적 취약 지점**: 다수의 앱이 wildcard(`0.0.0.0` / `::`) 주소에서 리스닝하고 있어, 공유기 포트포워딩이나 방화벽 설정이 느슨하면 Cloudflare와 HAProxy를 우회해 앱 포트에 직접 접근할 여지가 있다.

### B. 통합 관측 스택 (`service-observability`)
모든 구성요소는 관리자 권한 없이 사용자 `systemd` 서비스로 동작하며, 사용자 `linger` 활성화로 재부팅 후 자동 기동한다.

| 구성요소 | 버전 | 바인딩 주소 | 역할 |
| :--- | :--- | :--- | :--- |
| HAProxy | `3.2.29` | `127.0.0.1:${HAPROXY_PORT}`, `127.0.0.1:${HAPROXY_STATS_PORT}` | Host 헤더 기반 36개 이상 백엔드 분배, JSONL 접속 로그 생성, Prometheus 메트릭 노출 |
| Grafana Alloy | `1.23.0` | `127.0.0.1:${ALLOY_PORT}` | HAProxy JSONL 로그 및 PM2 41개 서비스(82개 stdout/stderr 파일) 수집 |
| Loki | `3.7.11` | `127.0.0.1:${LOKI_PORT}`, `127.0.0.1:${LOKI_GRPC_PORT}` | TSDB(v13) 기반 로그 저장·인덱싱, 168시간(7일) 보관 |
| Grafana | `13.4.0` | `127.0.0.1:${GRAFANA_PORT}` | **서버 접속 · PM2 로그 · 보안 분석** 대시보드 및 LogQL 조회 |

### C. 로그 수집 및 개인정보·비밀값 보호 설계
* **HAProxy JSONL 로그**: `ts`, `client_ip`, `peer_ip`, `host`, `backend`, `backend_port`, `service`, `method`, `path`(최대 1024바이트), `status`, `bytes`, `duration_ms`, `connect_ms`, `response_ms`, `termination_state`, `cf_ray`, `user_agent`(최대 256바이트)를 기록한다.
* **민감값 배제**: 쿼리 문자열, 쿠키, `Authorization` 헤더, 요청 본문은 HAProxy 로그에 남기지 않는다. PM2 로그 수집 단계에서도 Alloy의 `stage.replace` 파이프라인이 `Bearer` 토큰 패턴을 `Bearer [REDACTED]`로 마스킹한다.
* **로그 회전**: `logs/haproxy-access.jsonl`은 5분 주기 타이머로 점검하며 일 단위 또는 25MiB 초과 시 `copytruncate` 방식으로 최대 7개 백업을 유지한다.

---

## 2. 현재 HAProxy 설정의 보안 공백 진단

`service-observability/config/haproxy.cfg`를 기준으로 현재 방어 수준을 점검하면 다음 네 가지 보완 지점이 드러난다.

1. **신뢰 헤더(`CF-Connecting-IP`) 조건 검증 부재**:
   현재 `frontend tunnel_http`는 `req.hdr_ip(cf-connecting-ip)`가 존재하면 발신지 IP(`src`)를 묻지 않고 `txn.client_ip`로 덮어쓴다. `127.0.0.1`에서 `cloudflared`가 넘기는 경로만 열려 있다면 문제가 없으나, 외부에서 공유기 포트포워딩으로 `${HAPROXY_PORT}`에 직접 도달할 수 있는 경로가 살아 있다면 공격자가 임의의 `CF-Connecting-IP`를 위조해 로그 분석을 교란할 수 있다.
2. **레이트 리미팅 및 자동 차단(Stick-Table) 미적용**:
   현재 `haproxy.cfg`에는 Host 헤더 중복(`req.hdr_cnt(host) gt 1`) 시 `400`을 반환하는 규칙과 미매칭 도메인(`unknown_host`) `404` 반환만 있다. 한국 IP/ASN을 경유하는 국내 감염 PC, 클라우드 프록시, 크롤러의 무차별 대입 공격이나 404 스캔을 막을 수 없다.
3. **취약점 스캔 경로 및 비정상 요청 필터링 부재**:
   `.env`, `.git`, `wp-login.php`, `phpmyadmin`, Path Traversal(`../`) 요청이 그대로 각 PM2 백엔드로 전달된다.
4. **Slowloris 대비 타임아웃 및 보안 응답 헤더 일괄 주입 미비**:
   `timeout http-request 30s`는 느린 HTTP 헤더 전송 공격에 다소 길다. 각 PM2 앱마다 보안 응답 헤더(`X-Content-Type-Options`, `X-Frame-Options` 등)를 개별 구현하지 않고 HAProxy에서 공통 주입할 필요가 있다.

---

## 3. HAProxy 3.2.29 계층 L7 보안 강화 대책

Cloudflare 앞단에서 특정 국가 및 비한국 ASN을 차단하더라도, 한국 내 봇넷·공유기 감염 IP·클라우드 대역이나 Origin 직접 접근(Bypass) 시도는 남는다. 아래 여섯 가지 설정을 단계적으로 HAProxy에 적용하면 백엔드 앱 수정 없이 2차 방어선을 구축할 수 있다.

### A. Origin 우회(Direct-to-Origin) 및 헤더 스푸핑 원천 차단
* **공유기 포트포워딩 최소화**: `cloudflared` 터널을 사용한다면 공유기에서 `${HAPROXY_PORT}` 및 개별 앱 포트의 외부 포트포워딩을 제거한다.
* **신뢰 발신지 조건부 IP 추출**: 만약 공유기 포트포워딩 경로를 병행해야 한다면, Cloudflare 공식 IP 대역 목록(`cf_ips.lst`)과 `127.0.0.1`에서만 `CF-Connecting-IP`를 신뢰하고 그 외 직접 접근은 거부하거나 `X-Origin-Verify` 같은 비밀 헤더를 검증한다.

```haproxy
frontend tunnel_http
    bind 127.0.0.1:${HAPROXY_PORT}

    # 신뢰 경로(127.0.0.1)에서 온 경우에만 CF-Connecting-IP 신뢰
    acl from_trusted_proxy src 127.0.0.1
    http-request set-var(txn.client_ip) src
    http-request set-var(txn.client_ip) req.hdr_ip(cf-connecting-ip) if from_trusted_proxy { req.hdr_ip(cf-connecting-ip) -m found }
```

### B. Stick-Table 기반 IP별 Rate Limiting 및 4xx 스캐너 Tarpit
`txn.client_ip`를 키로 삼는 `stick-table`을 두어, 짧은 시간 동안 과도한 요청이나 반복적인 4xx 오류를 유발하는 클라이언트를 자동 차단한다. `tarpit`은 즉시 거절하지 않고 연결을 붙잡아 스캐너의 동시 연결 자원을 소모시킨다.

```haproxy
frontend tunnel_http
    # IP별 10초 요청 빈도 및 HTTP 오류 빈도 추적 (최대 10만 IP, 5분 만료)
    stick-table type ip size 100k expire 5m store http_req_rate(10s),http_err_rate(10s)
    http-request track-sc0 var(txn.client_ip)

    # 10초당 요청 120회 초과 또는 10초당 4xx 오류 20회 초과 시 차단
    acl abuse_req_rate sc_http_req_rate(0) gt 120
    acl abuse_err_rate sc_http_err_rate(0) gt 20

    http-request set-var(txn.block_reason) str("rate_limit") if abuse_req_rate
    http-request deny deny_status 429 if abuse_req_rate

    http-request set-var(txn.block_reason) str("error_scan_tarpit") if abuse_err_rate
    timeout tarpit 5s
    http-request tarpit deny_status 403 if abuse_err_rate
```

> **주의**: 정적 자산(JS/CSS/이미지)을 한 번에 많이 불러오는 SPA 서비스가 있다면 `http_req_rate(10s)` 임계값을 실제 대시보드 트래픽 추이를 보며 여유 있게 조정한다.

### C. 악성 스캔 경로·Path Traversal·불필요 메서드 차단
자동화 스캐너가 자주 노리는 경로와 상위 디렉토리 탈출 패턴을 백엔드에 넘기기 전에 즉시 차단한다.

```haproxy
    # 1. Host 헤더 중복 차단 (기존 유지)
    http-request deny deny_status 400 if { req.hdr_cnt(host) gt 1 }

    # 2. 불필요한 HTTP 메서드 차단 (TRACE, TRACK, CONNECT 등)
    acl allowed_methods method GET HEAD POST PUT PATCH DELETE OPTIONS
    http-request set-var(txn.block_reason) str("bad_method") if !allowed_methods
    http-request deny deny_status 405 if !allowed_methods

    # 3. Path Traversal 및 널 바이트 차단
    acl path_traversal path_sub -i .. %2e%2e %00
    http-request set-var(txn.block_reason) str("path_traversal") if path_traversal
    http-request deny deny_status 403 if path_traversal

    # 4. 민감 파일 및 대표 취약점 스캔 경로 차단 (정규 운영 경로 충돌 여부 사전 확인 필수)
    acl scan_paths path_beg -i /.env /.git /.aws /.ssh /wp-admin /wp-login.php /xmlrpc.php /phpmyadmin /pma /cgi-bin /actuator
    acl scan_ext path_end -i .bak .sql .tar.gz .swp .old
    http-request set-var(txn.block_reason) str("scan_probe") if scan_paths or scan_ext
    http-request deny deny_status 403 if scan_paths or scan_ext
```

### D. 스캐너 User-Agent 필터링 및 Slowloris 완화
* **알려진 공격 도구 User-Agent 차단**: `sqlmap`, `nikto`, `nuclei`, `masscan`, `zgrab`, `gobuster`, `dirbuster` 등이 포함된 요청은 즉시 거부한다.
* **Empty User-Agent 주의**: API 클라이언트나 헬스체크 스크립트가 빈 User-Agent를 쓸 수 있으므로, 전체 차단 대신 별도 경로 예외를 두거나 로그 가중치로 먼저 관찰한다.
* **Slowloris 방어**: `defaults`의 `timeout http-request`를 기존 `30s`에서 `10s`로 낮춰 헤더를 천천히 보내며 워커 슬롯을 점유하는 공격을 완화한다.

```haproxy
    acl scanner_ua req.hdr(user-agent) -i -m sub sqlmap nikto nuclei masscan zgrab gobuster dirbuster
    http-request set-var(txn.block_reason) str("scanner_ua") if scanner_ua
    http-request deny deny_status 403 if scanner_ua
```

### E. 보안 응답 헤더 일괄 주입 및 서버 정보 은닉
개별 Node.js/Python 앱 코드를 일일이 고치지 않고 HAProxy에서 표준 보안 헤더를 내려보내고 내부 기술 스택 노출 헤더를 지운다.

```haproxy
    http-response del-header Server
    http-response del-header X-Powered-By
    http-response set-header X-Content-Type-Options "nosniff"
    http-response set-header X-Frame-Options "SAMEORIGIN"
    http-response set-header Referrer-Policy "strict-origin-when-cross-origin"
    http-response set-header Permissions-Policy "geolocation=(), microphone=(), camera=()"
```

> **참고**: 다른 사이트에 `iframe` 임베드가 필요한 서비스가 있다면 해당 백엔드에서만 `X-Frame-Options`를 예외 처리한다.

### F. Grafana + Loki 보안 로그 연계 확장
기존 `log-format` JSON에 `"blocked_reason":"%[var(txn.block_reason),json(utf8s)]"` 필드를 추가하면, Cloudflare를 통과해 들어왔으나 HAProxy가 2차로 차단한 공격 시도를 Grafana 대시보드(`{job="haproxy"} | json | blocked_reason != ""`)에서 즉시 집계하고 IP·경로 패턴을 추적할 수 있다.

---

## 4. 운영 및 반영 절차 요약

1. 설정 변경 전 `config/haproxy.cfg`를 `backups/` 아래에 백업한다.
2. 새 ACL이나 `stick-table` 규칙을 넣은 뒤 `./bin/haproxy -c -f config/haproxy.cfg`로 문법을 검증한다.
3. `systemctl --user reload observability-haproxy`로 무중단 재적용한다.
4. `scripts/configure.py`는 초기 스냅샷 기준으로 설정을 재생성하므로 수동 추가한 보안 규칙을 덮어쓸 수 있다. 운영 중에는 `haproxy.cfg`를 직접 편집하고 문법 검사 후 reload하는 절차를 유지한다.
