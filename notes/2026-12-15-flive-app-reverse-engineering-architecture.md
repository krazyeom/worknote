---
layout: default
title: "flive.app(플라이브) 아키텍처·최저가 탐색·여행 가이드 역공학 분석"
date: 2026-12-15
tags: [flive, reverse-engineering, rea, webgl, flight-search, architecture]
---

# 2026-12-15 작업 노트: flive.app(플라이브) 아키텍처·최저가 탐색·여행 가이드 역공학 분석

* **작업 대상**: `https://www.flive.app` (플라이브 / Flights Live)
* **핵심 주제**: REA 기반 웹 아키텍처 역공학, 순수 WebGL 3D 지구본, 3단계 최저가 탐색·검증 메커니즘, 여행 가이드 데이터 구조
* **작성 일자**: 2026-12-15
* **작업자**: krazyeom

---

## 1. 작업 개요

`https://www.flive.app`의 프론트엔드 번들 구성, 네트워크 API 통신, 직항 주말 최저가 산출·검증 흐름, 여행 가이드 구현 방식을 REA(Reverse Engineer Anything)로 분석해 기록했다. 브라우저 시나리오 캡처(`capture_browser_scenario`), 스크립트 추출(`export_web_scripts`), 정적 AST 분석(`analyze_javascript_application`)으로 실제 런타임 패킷과 번들 코드를 대조해 확인했다.

---

## 2. 아키텍처 및 프론트엔드 구성

### A. 전송 계층과 하이브리드 렌더링
* **도메인 및 프로토콜**: `www.flive.app` 접속 시 `https://flive.app/`으로 301 리다이렉트된다. HTTP/3(`alt-svc: h3=":443"`), `zstd`·`gzip` 압축, `Content-Security-Policy`, `HSTS`, `X-Frame-Options: DENY`를 적용했다.
* **SEO + SPA 결합**: 서버가 초기 HTML에 `application/ld+json`(`WebSite` 및 113개 여행지 `ItemList`)과 메타 태그를 직접 삽입해 내려주고, 화면 제어는 **React**(`createRoot`, `flushSync`) + **Vite** SPA가 맡는다.
* **공통 플랫폼 인프라**: 번들 내부에 `tooja-sans` 폰트, `/api/tura`(투라 AI), `/api/rr/on`(세션 리플레이, `data-rr-block`), 도메인 분기(`플라이브` / `여행라이브` / `투자라이브`)가 포함되어 있어 인증·AI·세션 리플레이 인프라를 형제 서비스들과 공유한다.

### B. 번들 모듈 구성 (총 5개 파일, 688,155 bytes)

| 파일 | 크기 | 역할 |
| :--- | :--- | :--- |
| `assets/index-t7cqfPrg.js` | 약 300KB | React 런타임 및 앱 진입점(`blocking="render"`) |
| `assets/HlSite-C_zCDNru.js` | 약 300KB | 메인 UI, 목적지·주말 시트, 가격 비교, 여행 가이드, OAuth(카카오/네이버/구글), 투라 AI |
| `assets/HlGlobe-D-d-qU-7.js` | 37KB | Three.js 없이 **순수 WebGL**(`createShader`, `getContext('webgl')`)로 구현한 3D 지구본 및 비행 아크 캔버스 |
| `assets/pull-DHJe0Rd6.js` | 28KB | `/api/hl/*`·`/api/hl/me/*` API 클라이언트, 내 여행(`/trips`), 알림(`/alerts`), 탑승권·바코드(`/read`, `/barcode`) |
| `phone.v1.js` | 9.5KB | 모바일 뷰포트·제스처 제어 및 PWA(`hl.webmanifest`) 보조 |

---

## 3. 최저가격 탐색 및 검증 메커니즘

네트워크 응답과 클라이언트 코드를 분석한 결과, 플라이브는 **사전 캐시 보드 + 온디맨드 보충 수집 + 실시간 검증/메타서치 딥링크**의 3단계 구조로 최저가를 제공한다.

1. **사전 수집 캐시 보드 (`/api/hl/board`, `/api/hl/dest/{id}`, `/api/hl/pairs/{id}/{wk}`)**:
   * 첫 화면 진입 시 `/api/hl/board?cabin=economy&leave=-1&span=12&v=1`을 호출해 향후 12개월·연차 조건별 전 세계 직항 최저가를 한꺼번에 불러온다.
   * 응답에는 현재 최저가(`price`) 외에 평소 가격(`usual`), 할인율(`disc`), 백분위(`pctl`), 가성비 점수(`score`), 등급(`grade`), 수집 시각(`ts`)이 포함된다.
   * 상세 여정(`/api/hl/trip/{id}/{wk}`)에는 과거 시계열 가격(`history`)과 가격 예측 모델(`fc`: 상승·하락 확률, 1~14일 `lo`/`mid`/`hi` 예측 곡선, 시뮬레이션 경로 수 `paths`, `advice`)이 함께 내려온다.
2. **온디맨드 보충 수집 (`POST /api/hl/fill`) 및 실시간 검증 (`/api/hl/check/{id}`)**:
   * 선택한 목적지·날짜 조합의 데이터가 부족하면 클라이언트가 `POST /api/hl/fill`(`{dest, cabin, dep, ret}`)로 백그라운드 수집을 요청한 뒤 1.3~6초 간격으로 폴링한다.
   * 여정 상세를 열면 서버가 실시간 검증 작업(`check: {id, state: "checking"}`)을 시작하며, 클라이언트는 `/api/hl/check/{id}`를 폴링해 가격 차이가 1,000원 이상이면 화면 가격을 즉시 갱신한다.
3. **메타서치 예약 딥링크 (`sellers`)**:
   * 플라이브는 항공권을 직접 판매하지 않고, `sellers` 배열에 구글 항공권(`tfs=` 직항·편명 지정 파라미터), 항공사 공식 사이트, 네이버 항공권, 스카이스캐너, 트립닷컴, 카약 딥링크를 담아 연결한다.

---

## 4. 여행 가이드 구현 방식 (`/api/hl/guide/{id}`)

웨이하이(`WEH`) 여행 가이드를 열어 `GET /api/hl/guide/WEH`(5,253 bytes) 응답을 확인한 결과, **큐레이션 콘텐츠와 실시간 항공권 집계 데이터를 단일 JSON으로 결합**해 렌더링한다.

* **실시간·집계 항공권 데이터**: `low`(최저가), `months`(12개월 월별 최저가), `cheap_m`/`dear_m`(가장 싼·비싼 달), `leave`(연차 0~6일별 최저가), `weekends`(추천 주말 일정), `flights`(가는편·오는편 직항 편명·시각), `airlines`(국적 FSC/외국 FSC/LCC 분류), `near`(주변 여행지 및 최저가)
* **도시별 큐레이션 및 일정**: `tagline`, `intro`, `stats`(비행시간·가장 싼 달·직항 항공사·시차), `days`(3일차 추천 일정), `info`(공항 이동·계절·음식·현지 팁)
* **이미지 및 저작권 표기**: `/gp/{id}.webp`, `/gp/{id}-s.webp`로 자체 호스팅하며, `credits` 필드에 **Wikimedia Commons** 원저작자·라이선스·원본 URL을 포함해 하단에 출처를 표시한다.
* **라우팅**: 지도 위 바텀 시트(`?d=WEH&n=CN&gd=1`)와 독립 페이지(`/guide/weihai`)를 모두 지원한다.

---

## 5. 검증 및 Evidence 기록

* **REA Evidence IDs**:
  * 초기 페이지·네트워크 캡처: `ev_c694e9a99cd1ff9c98042a0a013855bafc7bfd7f4cb6550244d25c0d4c0f01f1`
  * 목적지 핀·여행 가이드 시나리오 캡처: `ev_4878d7d73b0c5ba0dd535509bfc76cf510ff330a853bd5a6394b013143cb604a`
  * 스크립트 추출: `ev_84ca493a985f934e722b53c2bcdb6efc0989c7c3d413d114d710ea0587738657`
  * 정적 JS AST 분석: `ev_c1d97854dd1f1120752615f82689bf1fc2be02e5a8d4953b9d38b0acca44e375`
* **보안 검증**: 공개 클라이언트 설정에 노출된 외부 지도 API 키 및 개인 식별 정보는 본 문서에 기록하지 않았다.
