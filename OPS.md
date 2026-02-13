# OPS (운영자용) - 아주 자세한 실행/관리 가이드

이 문서는 **실제로 서버를 켜고, 점검하고, 고치는 사람**을 위한 문서예요.

---

## 0. 준비물

필수:
- Mac (또는 Docker 가능한 컴퓨터)
- Docker Desktop 설치
- 터미널 열기 가능

확인 명령어:
```bash
docker --version
docker-compose --version
```

둘 다 버전이 나오면 준비 완료.

---

## 1. 처음 1회 설정

프로젝트 폴더로 이동:
```bash
cd ~/Documents/private/nas
```

환경파일 만들기:
```bash
cp .env.example .env
```

`.env`를 열어서 아래 항목 꼭 채우기:
- `APP_SECURITY_BOOTSTRAP_ADMIN_PASSWORD` (초기 관리자 비번)
- `JWT_SECRET` (보안 키)
- `NAS_USER`, `NAS_PASSWORD`, `NAS_DB` (DB 계정)
- `WG_HOST`, `WG_PASSWORD_HASH`, `WG_EASY_VERSION`
- `TRUSTED_PROXY_SUBNETS`

JWT_SECRET 만들기:
```bash
openssl rand -base64 32
```

---

## 2. 서버 켜기

가장 안전한 방법:
```bash
./start.sh
```

또는:
```bash
docker-compose up -d --build
```

---

## 3. 정상 동작 확인 (매우 중요)

```bash
docker-compose ps
```

아래 3개가 healthy면 성공:
- nas-db
- nas-backend
- nas-frontend

로그 확인:
```bash
docker-compose logs --tail=100 nas-db nas-backend nas-frontend
```

---

## 4. 스모크 테스트 (기본 기능 자동 점검)

```bash
bash scripts/smoke_e2e.sh
```

마지막에 `SMOKE_E2E_OK`가 나오면 합격.

이 테스트가 하는 일:
1) 컨테이너 빌드/실행
2) health 체크
3) 로그인 실패/성공 체크
4) 보호 API 접근 체크
5) API 라우트 safe-method(GET) 점검

---

## 5. 배포 업데이트 방법

```bash
cd ~/Documents/private/nas
git pull
docker-compose up -d --build
docker-compose ps
```

업데이트 후 반드시:
```bash
bash scripts/smoke_e2e.sh
```

---

## 6. 장애 대응 순서 (그대로 따라하기)

### 1단계: 상태 확인
```bash
docker-compose ps
```

### 2단계: 문제 컨테이너 로그 확인
```bash
docker-compose logs --tail=200 nas-backend
# 필요시 nas-db, nas-frontend도 확인
```

### 3단계: 설정 확인
- `.env` 오타 확인
- 특히 DB/JWT/VPN 관련 값 확인

### 4단계: stale image 의심 시 재빌드
```bash
docker-compose up -d --build
```

### 5단계: 다시 스모크 실행
```bash
bash scripts/smoke_e2e.sh
```

---

## 7. 자주 나는 실수

1. `.env` 안 만들고 실행함
2. DB 계정 바꿨는데 기존 데이터 볼륨과 안 맞음
3. `--build` 없이 오래된 이미지로 실행함
4. 로그 안 보고 감으로 고치려 함

---

## 8. 운영 체크리스트 (매주 1회 추천)

- [ ] `docker-compose ps` 모두 healthy
- [ ] `bash scripts/smoke_e2e.sh` 성공
- [ ] `npm audit`/dependency 점검
- [ ] trusted proxy/subnet 범위 과하지 않은지 확인

---

## 9. 감사로그 조회 (관리자)

예시:
```bash
curl -H "Authorization: Bearer <token>" \
  "http://127.0.0.1/api/admin/system/audit-logs?offset=0&limit=100"
```

주의:
- `limit` 최대 500
- 페이지 넘길 때 offset 증가

---

이 문서대로 하면 운영은 충분히 가능합니다.
막히면 로그부터 보는 습관이 가장 중요해요.
