# Private NAS for Mac - Wiki

이 문서는 `private-nas-for-mac` 저장소의 빠른 온보딩/운영/개발 참고용 위키입니다.

## 프로젝트 개요
Private NAS for Mac은 macOS + 외장 스토리지를 개인 클라우드처럼 사용하기 위한 self-hosted NAS 프로젝트입니다.

핵심 목표:
- VPN 기반 접근 제어 (공개 인터넷 직접 노출 최소화)
- 파일 업로드/다운로드/미리보기/관리 기능 제공
- 운영 가시성(healthcheck, audit log, smoke/CI) 확보

## 아키텍처 요약
### Backend
- Java 25, Spring Boot 4.x
- 구조: Hexagonal (Ports & Adapters)
- 주요 컨텍스트: `auth`, `file`, `system`

### Frontend
- React + TypeScript + Vite
- React Query + Zustand
- 관리자 페이지/파일 브라우저/작업(Task Center) UI

### Infra
- Docker Compose
- PostgreSQL
- WireGuard(wg-easy)

## 실행 요약
```bash
cp .env.example .env
./start.sh
# 또는 docker-compose up -d --build
```

## 테스트 요약
```bash
cd backend && ./gradlew test
cd ../frontend && npm ci && npm run build
cd .. && bash scripts/smoke_e2e.sh
```

## 분리 문서
- [[OPS]]
- [[DEV]]
- [[SECURITY]]

## 추가 문서
- [[Release-Traceability-2026-02]]
