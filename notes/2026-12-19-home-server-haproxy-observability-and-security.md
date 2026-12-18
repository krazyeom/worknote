---
layout: default
title: "홈 서버 HAProxy 통합 관측 스택 분석 및 L7 보안 강화 설계"
date: 2026-12-19
tags: [haproxy, cloudflare, grafana, loki, alloy, security, observability]
---

# 2026-12-19 작업 노트: 홈 서버 HAProxy 통합 관측 스택 분석 및 L7 보안 강화 설계

* **작업 대상**: `network-plan-2026-12-18/`, `service-observability/`
* **핵심 주제**: PM2 41개 서비스 네트워크 스냅샷 분석, HAProxy + Alloy + Loki + Grafana 통합 관측 아키텍처 정리, Cloudflare 앞단 차단을 보완하는 HAProxy L7 보안 강화 방안 수립
* **작성 일자**: 2026-12-19
* **작업자**: krazyeom

---

## 1. 작업 개요

홈 서버에 운영 중인 41개 PM2 서비스의 네트워크 구성 계획(`network-plan-2026-12-18/`)과 실제 구축된 통합 로그·프록시 스택(`service-observability/`)을 분석했다. 아울러 Cloudflare Security Rule(특정 국가 및 비한국 ASN 차단) 뒤단에 위치한 HAProxy 계층에서 추가 해킹·스캔·우회 시도를 걸러낼 수 있는 L7 방어 대책을 설계하고 기술 문서로 정리했다.

---

## 2. 분석 결과 및 시스템 구성 현황

### A. 사전 네트워크 스냅샷 (`network-plan-2026-12-18/`)
* **서비스 인벤토리**: PM2 전체 41개 중 `online` 36개, `stopped` 5개로 집계되었다.
* **도식 및 산출물**: `build_diagrams.py`, `services.json`, `index.html`, `network-current.svg`, `network-proposed.svg`로 HAProxy 도입 전후 토폴로지를 문서화해 두었다.
* **보안 점검 포인트**: 다수의 앱이 wildcard 주소에서 리스닝하고 있어, 공유기 포트포워딩이나 방화벽에서 외부 직접 접근을 차단하지 않으면 Cloudflare 및 HAProxy를 우회할 위험이 존재한다.

### B. 통합 관측 및 리버스 프록시 스택 (`service-observability/`)
* **실행 상태**: 사용자 `systemd` 서비스 4종(`observability-haproxy`, `observability-loki`, `observability-alloy`, `observability-grafana`)이 모두 `active` 상태로 가동 중이다.
* **설치 버전**: HAProxy `3.2.29`, Grafana `13.4.0`, Loki `3.7.11`, Grafana Alloy `1.23.0`.
* **라우팅 및 로그 범위**:
  * 중복 1건을 포함한 36개 기존 HTTP 라우트(고유 도메인 35개)와 관리용 `grafana.krazyeom.com`을 HAProxy 단일 프론트엔드(`127.0.0.1:${HAPROXY_PORT}`)에서 Host 헤더 기반으로 분배한다.
  * HAProxy는 쿼리 문자열·쿠키·`Authorization`·요청 본문을 제외한 JSONL 접속 로그(`logs/haproxy-access.jsonl`)를 남기고, Alloy가 PM2 41개 서비스의 stdout/stderr 파일 82개와 함께 Loki(168시간 보관)로 전송한다.
  * Grafana 외부 접속은 `CLOUDFLARE-ACCESS.md`에 따라 Cloudflare Zero Trust Access(본인 이메일 One-time PIN 허용)로 보호하는 절차까지 문서화되어 있다.

---

## 3. HAProxy 보안 강화 설계 (해킹·스캔 2차 방어)

현재 `config/haproxy.cfg`를 점검한 결과, Host 헤더 중복 차단(`req.hdr_cnt(host) gt 1` → 400)과 미매칭 도메인 404 반환 외에 L7 공격 필터링 규칙은 아직 적용되지 않은 상태다. 다음 여섯 가지 방어 계층을 [문서 08](docs/08-haproxy-observability-and-security-hardening.md)에 상세 설계했다.

1. **Origin 우회 및 `CF-Connecting-IP` 스푸핑 차단**: 공유기 포트포워딩 경로를 닫아 `cloudflared` 로컬 루프백(`127.0.0.1`) 유입만 허용하고, `from_trusted_proxy` 조건을 만족할 때만 `CF-Connecting-IP` 헤더를 신뢰하도록 강화한다.
2. **Stick-Table 기반 Rate Limiting 및 Tarpit**: `txn.client_ip` 기준으로 10초당 요청 빈도(`http_req_rate`)와 4xx 오류 빈도(`http_err_rate`)를 추적해 과다 요청은 `429`, 반복 스캔은 `tarpit`(연결 지연 후 `403`)으로 스캐너 자원을 소모시킨다.
3. **악성 스캔 경로·Path Traversal·메서드 차단**: `/.env`, `/.git`, `/wp-login.php`, `/phpmyadmin`, `..`·`%00` 패턴, `.bak`/`.sql` 확장자 및 `TRACE`/`TRACK`/`CONNECT` 메서드를 백엔드 전달 전 차단한다.
4. **스캐너 User-Agent 차단 및 Slowloris 완화**: `sqlmap`, `nikto`, `nuclei`, `masscan`, `gobuster` 등 스캐너 시그니처를 차단하고 `timeout http-request`를 `30s`에서 `10s`로 단축한다.
5. **보안 응답 헤더 일괄 주입**: `Server`, `X-Powered-By` 헤더를 제거하고 `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`를 프록시 단에서 일괄 부여한다.
6. **Grafana 차단 로그 연계**: `txn.block_reason` 변수를 JSONL 로그에 추가해 Cloudflare를 통과한 뒤 HAProxy에서 걸러진 공격을 대시보드에서 추적한다.

---

## 4. 아키텍처 결정 사항 (ADR 요약)

* **결정 항목**: 기존 앱 포트 유지 + HAProxy 앞단 집중 및 L7 방어 위임
* **채택한 방안**: 40여 개 PM2 앱의 내부 포트와 실행 설정을 건드리지 않고, `cloudflared` → HAProxy 단일 진입점 구조에서 보안 필터링·헤더 주입·접속 로그를 일괄 처리한다.
* **기각된 대안 및 이유**: 각 앱 프레임워크(Next.js, Express, FastAPI 등)마다 미들웨어로 Rate Limit과 보안 헤더를 개별 구현하는 방안은 서비스 수가 많아 유지보수 비용과 누락 위험이 크므로 제외했다.

---

## 5. 검증 및 보안 준수 결과

* **서비스 가동 확인**: `systemctl --user is-active observability-haproxy observability-loki observability-alloy observability-grafana` 실행 결과 4개 서비스 모두 `active` 확인.
* **HAProxy L7 보안 규칙 실적용 및 동작 검증**:
  * 기존 설정을 `backups/20261219-084203/`에 백업한 뒤 `config/haproxy.cfg`에 Stick-Table Rate Limit/Tarpit, 스캔 경로·Path Traversal·메서드 차단, 스캐너 UA 차단 및 `timeout http-request 10s` 단축, 보안 응답 헤더 주입, `blocked_reason` JSONL 로깅을 적용하고 `haproxy -c` 문법 검사 및 무중단 `reload`를 완료했다.
  * 로컬 검증 요청 결과 정상 요청 `200`(보안 헤더 4종 주입 및 `Server`/`X-Powered-By` 제거), `/.env` `403`(`scan_probe`), `/foo%2e%2e/bar` `403`(`path_traversal`), `TRACE /` `405`(`bad_method`), `sqlmap/1.0` `403`(`scanner_ua`) 응답과 `logs/haproxy-access.jsonl`의 유효한 JSON 기록을 확인했다.
* **Grafana 대시보드 IP 조사 편의성 및 차단 패널 반영**:
  * `config/grafana/dashboards/security-overview.json`의 **요청이 많은 클라이언트 IP** 테이블(`client_ip` 컬럼)에 Data Links 4종(이 IP로 대시보드 필터링, `ipinfo.io`, `AbuseIPDB`, `bgp.he.net`)을 추가하고, 하단에 **HAProxy 2차 차단 내역 (`blocked_reason`)** 로그 패널을 신설한 뒤 `observability-grafana` 재시작 및 `/api/health` 정상 응답(`database: ok`)을 확인했다.
* **보안 제로-리크(Zero-Leak) 검증**: `worknote` 저장소 커밋 대상 문서(`docs/08-...`, `notes/2026-12-19-...`, `index.md`)에서 실제 내부 포트 번호, 사설 LAN IP, 비밀번호, 토큰을 모두 배제하고 플레이스홀더로 치환했다.
